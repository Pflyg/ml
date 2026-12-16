# CDState: Malignant Cell States from Bulk Tumour RNA-seq Without References

**Paper:** Kraft, A., Yates, J. & Boeva, V. "Resolving malignant cell heterogeneity from bulk tumor RNA-seq data with CDState" (earlier title: "CDState: an unsupervised approach to predict malignant cell heterogeneity in tumor bulk RNA-sequencing data"). *bioRxiv* 2025.03.01.641017; published version reported as *Cancer Research* (2026). [bioRxiv](https://doi.org/10.1101/2025.03.01.641017)
**Lecture link:** L6 (deconvolution; Boeva lab). Compare [CIBERSORT](papers/cibersort.md), [BayesPrism](papers/bayesprism.md), [deconvolution benchmark](papers/deconvolution-benchmark.md).
**Keywords:** unsupervised deconvolution, NMF, constrained NMF, sum-to-one, cosine similarity regularisation, simulated annealing, malignant cell states, intratumour transcriptional heterogeneity, tumour purity, ABSOLUTE, TCGA, 33 cancer types, EMT, hypoxia, MYC targets, TP53, KRAS, survival

> **TL;DR.** Reference-based deconvolution can only find predefined cell types, and generic unsupervised methods focus on broad cell types. **CDState** is an **NMF**-based unsupervised method that recovers **malignant cell states** and their proportions from bulk RNA-seq. It adds **sum-to-one constraints** on proportions and a **cosine-similarity penalty** that pushes source profiles apart, so similar malignant states can be disentangled. Applied to **33 TCGA cancer types (9,669 samples, 193 states)**, it identifies recurrent programmes (EMT, MYC targets, oxidative phosphorylation) and links state composition to mutations, mostly **TP53**, and to survival.

> **🧭 EXAM USE.** CDState is the **unsupervised, reference-free** deconvolution method. Two examinable mechanics: the **cosine-similarity penalty** against NMF's tendency to merge similar states, and the **annealing** schedule; plus the dependence on external **tumour purity** to decide which components are malignant.

## 1. Model (computation)

$$
\min_{W\ge0,\,H\ge0}\ \alpha\,\lVert X - W H^\top\rVert_F^2 + \beta\,\text{MeanCosine}(W)\quad \text{s.t. proportions sum to 1 per sample}
$$

- $X$: genes × samples (bulk); $W$: genes × K (state/cell-type profiles); $H$: samples × K (proportions).
- **MeanCosine(W):** mean pairwise cosine similarity of source profiles. Penalising it encourages **distinct** sources (it counters NMF's tendency to merge similar states).
- **Two steps:** (1) constrained NMF with β = 0 (reconstruction only); (2) β is gradually increased to separate sources, then reduced back to 0 for a final reconstruction pass (inspired by **simulated annealing**).

⚖️ The sum-to-one constraint gives directly interpretable proportions and removes NMF's scaling ambiguity. The cosine term trades a little reconstruction accuracy for better separation of similar states.

## 2. Which components are malignant? Choosing K

- **Malignant vs microenvironment:** a greedy search over components (ranked by correlation with tumour purity) picks the subset whose summed proportions best correlate with **purity** (from ABSOLUTE).
- **Choosing K:** pick the K that maximises the correlation between inferred malignant proportion and purity, using runs whose number of malignant states matches the mode across runs; check for a plateau in the number of malignant states.

## 3. Validation

- **Bulkified (pseudo-bulk) scRNA-seq** from five cancer types (glioblastoma, lung adenocarcinoma, breast cancer, high-grade serous ovarian carcinoma, squamous cell carcinoma), so true state proportions and profiles are known.
- **Baselines:** unsupervised methods (Archetype Analysis, debCAM, Linseed, CellDistinguisher) and, for proportions, the supervised InstaPrism.
- **Metrics:** Pearson correlation, RMSE/relative RMSE and the Bray–Curtis index for proportions and profiles; overall score = Σ(1 − rRMSE) + Σ(1 − BC) across datasets.

## 4. TCGA findings

EMT ("the key driver" of malignant heterogeneity), MYC targets and oxidative phosphorylation were the most frequently enriched hallmarks. Higher heterogeneity was associated with worse survival in KIRC, HNSC and BRCA and with better survival in LIHC and UCEC. **TP53** mutations were most often associated with state proportions, consistent with TP53 loss driving transcriptional plasticity.

## 5. Limitations

Dependence on purity estimates (ABSOLUTE purity is measured on different tumour pieces); choosing the number of components is hard; associations with genetic drivers need experimental validation; pseudo-bulk validation may not reflect real bulk biases.

## 6. Exam-style questions

**Q1 (2 pts).** Why does CDState add a cosine-similarity penalty to NMF, and why is it annealed?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Malignant cell states within a tumour often have very similar expression profiles, and plain NMF tends to merge such similar sources or split variation arbitrarily, because many factorisations reconstruct the data almost equally well. Penalising the mean pairwise cosine similarity between source profiles pushes the solution towards distinct, separable states. The penalty is first increased gradually and then reduced back to zero, in the spirit of simulated annealing: the increase moves the solution towards well-separated sources, and the final unpenalised phase restores an accurate reconstruction of the bulk data without the bias introduced by the penalty.

**Grading keywords:** similar states merge / non-uniqueness (0.75); cosine penalty separates sources (0.5); annealing: separate then refit reconstruction (0.75).

</details>

**Q2 (1.5 pts).** How does CDState decide which components represent malignant cells, and what is the weakness of this approach?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** CDState ranks components by the correlation of their proportions with tumour purity and greedily selects the subset whose summed proportions best correlate with purity, labelling these components as malignant. The weakness is that the approach depends entirely on external purity estimates, which are noisy and, in TCGA, are derived from different pieces of tumour tissue than the RNA, so errors in purity can cause malignant and non-malignant components to be misassigned.

**Grading keywords:** correlation with purity, greedy subset (0.75); dependence on noisy purity from other pieces (0.75).

</details>

**Q3.** Why is plain NMF insufficient, and what is the non-uniqueness problem?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Non-negative matrix factorisation seeks non-negative matrices whose product reconstructs the data, but that factorisation is not unique: for many invertible non-negative transformations one can rescale or rotate the factors and obtain a different pair that reconstructs the data equally well, so the objective alone does not identify a particular set of sources. Two concrete consequences arise for this application. There is a scaling ambiguity, since multiplying a source profile by a constant and dividing its loadings by the same constant changes nothing, which means the loadings are not interpretable as proportions until a normalisation is imposed; CDState's sum-to-one constraint resolves exactly this. And there is a mixing ambiguity, which matters most when the true sources are similar, since a combination of two similar states reconstructs the data almost as well as the states themselves, so the optimiser has little incentive to separate them and will typically merge them or split the variation arbitrarily. Malignant cell states within a tumour are precisely such similar sources, which is why an additional criterion beyond reconstruction is needed, and CDState supplies it by penalising the mean pairwise cosine similarity of the source profiles.

**Grading keywords:** NMF is non-unique, many factorisations reconstruct equally well (0.75); scaling ambiguity makes loadings uninterpretable without normalisation, resolved by the sum-to-one constraint (0.75); mixing ambiguity merges similar sources, which malignant states are (0.75).

</details>

**Q4.** Write CDState's objective and explain each term.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The objective minimises, over non-negative matrices W and H, a weighted sum of the squared Frobenius norm of the difference between the data matrix X and the product of W with the transpose of H, which is the reconstruction term, and the mean pairwise cosine similarity of the columns of W, which is the separation term, subject to the constraint that each sample's proportions sum to one. Here X has genes as rows and samples as columns and holds the bulk expression; W has genes as rows and K columns, each a state or cell-type expression profile; and H has samples as rows and K columns, giving the proportion of each state in each sample. The reconstruction term asks that the inferred states and proportions explain the measured bulk, which is the usual deconvolution requirement. The cosine term penalises source profiles that point in similar directions in gene space, which pushes the solution toward distinct, separable states and counteracts the mixing ambiguity that would otherwise merge similar malignant states. The sum-to-one constraint removes the scaling ambiguity and makes the entries of H directly interpretable as proportions without any post-hoc normalisation.

**Grading keywords:** correct objective with reconstruction, cosine penalty and the simplex constraint, with their weights (0.75); all symbols defined with dimensions and meaning (0.75); role of the cosine term against mixing (0.5); role of the constraint against scaling ambiguity (0.25).

</details>

**Q5.** Why anneal the penalty rather than keep it fixed?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The separation penalty and the reconstruction term pull in different directions, because forcing source profiles apart necessarily degrades the fit relative to the unconstrained optimum, so a fixed penalty leaves the solution permanently biased by an amount that depends on an arbitrary weight. The annealing schedule treats the penalty as a device for escaping the merged solutions rather than as part of the objective: the weight is raised gradually, which moves the optimiser out of the basin where similar states are combined and into one where they are distinct, and is then reduced back to zero for a final pass so that the profiles and proportions are refitted to the data alone from that starting point. The analogy with simulated annealing is to raising and lowering a temperature in order to escape local optima rather than to change the landscape permanently. The practical consequence is that the final solution satisfies the reconstruction objective without carrying the penalty's bias, while still being a separated solution, and the schedule, rather than a single weight, becomes the thing to report and to check for sensitivity.

**Grading keywords:** the penalty conflicts with reconstruction, so a fixed weight leaves a permanent bias (0.75); raising it escapes the merged basin, lowering it refits to the data alone (0.75); the simulated-annealing analogy of escaping local optima (0.5); the schedule is what must be reported and checked (0.25).

</details>

**Q6.** How is K chosen, and why is that difficult?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** CDState chooses the number of components by running the factorisation at several values of K and selecting the one that maximises the correlation between the inferred malignant proportion, obtained by summing the components identified as malignant, and an external tumour-purity estimate from ABSOLUTE, restricting attention to runs whose number of malignant states matches the modal number across runs and checking for a plateau in that number. The difficulty is generic to unsupervised factorisation: reconstruction error decreases monotonically with K, so the data provide no internal criterion for stopping, and because the factorisation is non-unique the components themselves change identity as K changes rather than simply subdividing, so there is no nested structure to exploit. The particular criterion used here has the further weakness that it is external and indirect, since it optimises agreement with a purity estimate measured on a different piece of tumour tissue, so noise in purity propagates directly into the choice of K and the criterion rewards whatever K happens to produce a malignant compartment correlating with that noisy quantity. The plateau and modal-count checks are stability heuristics that partially compensate, and the appropriate reporting is to show results across a range of K and to confirm that the biological conclusions do not depend on the exact choice.

**Grading keywords:** K chosen to maximise correlation of inferred malignant proportion with ABSOLUTE purity, with modal-count and plateau checks (0.75); reconstruction error falls monotonically so there is no internal criterion, and components change identity rather than nesting (0.75); the criterion is external and indirect, so purity noise propagates (0.5); report across K and check conclusion stability (0.5).

</details>

**Q7.** Why does the dependence on ABSOLUTE purity matter so much?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Purity enters at two of the method's most consequential decisions: which components are labelled malignant, by greedily selecting the subset whose summed proportions best correlate with purity, and how many components to use, by choosing the K that maximises that same correlation. Errors in purity therefore do not merely add noise to a result, they can change which components are called malignant at all and hence what the method reports as malignant states, and because the same quantity is used for both decisions the errors are not independent. The specific concern in TCGA is that ABSOLUTE purity is estimated from DNA-based copy-number and allele-frequency data derived from a different piece of the tumour than the RNA, and tumours are spatially heterogeneous in composition, so the purity value and the expression profile do not necessarily describe the same tissue; this introduces a discrepancy that is biological rather than technical and cannot be reduced by better estimation. The method's own validation on pseudo-bulk data does not test this, since there purity is known exactly. Appropriate responses are to report sensitivity of the component assignment to perturbation of the purity values, to check agreement with an expression-independent purity estimate or with pathology, and to treat the malignant-versus-microenvironment assignment as provisional where purity is uncertain.

**Grading keywords:** purity determines both which components are malignant and the choice of K, and the two uses are coupled (0.75); errors change what is reported as a malignant state, not merely its value (0.5); ABSOLUTE purity comes from a different tumour piece, so the mismatch is biological and irreducible (0.75); pseudo-bulk validation does not test it; perturbation analysis and independent purity checks (0.5).

</details>

**Q8.** What are the limits of pseudo-bulk validation for this method?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Pseudo-bulk is constructed by summing single-cell profiles in known proportions, so the state profiles and their mixing are known exactly and the measurement process is pure arithmetic, which makes it an appropriate test of whether the optimisation can recover sources given clean data but not of whether the method works on real bulk. Several of the factors that dominate real performance are absent: there is no platform difference between the cells that defined the states and the mixture, no contribution from cells that dissociate poorly and are therefore missing from the single-cell data while present in bulk RNA, no library-preparation or batch effects of the bulk assay, and no purity-estimation problem, since purity is known rather than taken from a different tumour piece. The states themselves are also defined by clustering the single-cell data, so recovering them demonstrates agreement with that clustering rather than with a biological ground truth, and the granularity of the clustering determines what counts as success. The consequences for interpretation are that strong pseudo-bulk performance establishes that the constrained factorisation is sound, that comparison with other unsupervised methods on the same pseudo-bulk is fair, but that neither establishes accuracy on TCGA, for which independent evidence such as agreement with single-cell data from the same specimens would be required.

**Grading keywords:** pseudo-bulk has exact labels and a purely arithmetic measurement, testing the optimiser not the application (0.75); absent factors, platform mismatch, dissociation-depleted cells, bulk batch effects, purity estimation (0.75); states defined by clustering, so success means agreement with that clustering at its granularity (0.5); conclusion, soundness and fair comparison but not accuracy on real bulk (0.5).

</details>

**Q9.** How would you validate a CDState malignant state and its clinical association?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The claim has two parts, that a recovered component corresponds to a real transcriptional state of malignant cells and that its abundance relates to a clinical outcome, and each needs separate evidence. For the state itself, the decisive test uses matched data: for a subset of tumours obtain single-cell or single-nucleus RNA sequencing of the same specimen, identify the malignant cells directly, for instance by inferred copy-number alterations, cluster them, and ask whether the recovered profile matches an observed malignant programme and whether its inferred proportion matches the observed fraction of cells in that programme; spatial transcriptomics or immunostaining for marker genes of the state provides an orthogonal check that does not require dissociation. I would also test robustness internally, by confirming the state recurs across random restarts, annealing schedules, choices of K and subsamples of the cohort, since an unstable component cannot support any claim, and by checking it is not driven by a technical covariate such as batch, sequencing centre or purity itself. For the clinical association, the median split used for the published survival analysis discards information and creates an arbitrary boundary, so I would re-analyse with the state proportion as a continuous covariate in a proper survival model, adjusted for stage, age and the other established prognostic variables, and would require replication in an independent cohort rather than within TCGA alone, reporting both discrimination and calibration. Finally I would be explicit that an association between a state's abundance and outcome is not evidence that the state causes the outcome, and that linking a state to a driver mutation such as TP53 requires perturbation experiments rather than cohort correlation.

**Grading keywords:** matched single-cell with malignant cells identified by CNV, comparing profile and proportion; spatial or staining as a dissociation-free orthogonal check (0.75); internal robustness across restarts, schedules, K and subsamples, plus technical-covariate checks (0.75); continuous covariate in an adjusted survival model with independent replication, discrimination and calibration (0.75); association is not causation, and driver links need perturbation (0.25).

</details>
