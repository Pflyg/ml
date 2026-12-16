# CHROMATIX: Many-Body Chromatin Interactions from Deconvolved Single-Cell Structures

**Paper:** Perez-Rathke, A., Sun, Q., Wang, B., Boeva, V., Shao, Z. & Liang, J. "CHROMATIX: computing the functional landscape of many-body chromatin interactions in transcriptionally active loci from deconvolved single cells." *Genome Biology* 21, 13 (2020). [doi:10.1186/s13059-019-1904-z](https://doi.org/10.1186/s13059-019-1904-z)
**Lecture link:** L5 (3D genome). Also used downstream as a Hi-C contact filter. Compare the *predictive* 3D models [Akita](papers/akita.md), [Orca](papers/orca.md), [C.Origami](papers/corigami.md), [Chiron3D](papers/chiron3d.md). [Droplet Hi-C](papers/droplet-hi-c.md) *measures* single cells where CHROMATIX must infer them.
**Keywords:** polymer model, self-avoiding chain, fractal Monte Carlo, null model, specific contacts, Bayesian inference, sequential Monte Carlo, Gibbs sampling, deconvolution of population Hi-C, single-cell structures, many-body interactions, three-body, super-enhancers, Dip-C, DNase accessibility, POLR2A, H3K27me3, underdetermined inverse problem

> **🧭 EXAM USE.** Two examinable ideas. **(1) Hi-C cannot show many-body contacts** because it is pairwise *and* population-averaged — both halves are needed for full marks. **(2) A polymer null defines "specific"**, so specificity is model-dependent. Also know that the deconvolution is underdetermined.

---

## 1. Why Hi-C cannot answer the question

Hi-C ligates pairs of loci that are in proximity and counts the ligation products. Two separate limitations follow:

| Limitation | Consequence |
|---|---|
| **Pairwise** | A ligation event joins exactly two fragments, so the read-out is a matrix of pairwise frequencies. Three loci meeting simultaneously leaves no distinctive signature |
| **Population-averaged** | Each entry is summed over millions of cells, so three high pairwise frequencies AB, BC and AC are equally consistent with (i) all three meeting together in every cell and (ii) each pair meeting separately in a different third of the cells |

🧮 **Worked illustration.** Suppose A–B, B–C and A–C each have a contact frequency of 0.3. Under the "independent pairs" reading, no cell contains all three at once. Under the "hub" reading, 30% of cells contain all three and 70% contain none. Hi-C gives the same matrix for both, and the biological interpretation — a single transcriptional hub versus three separate loops — is completely different. **Resolving it requires inferring single-cell structures.**

## 2. The CHROMATIX pipeline

### Step 1 — a polymer null model
Generate an ensemble of **random self-avoiding polymer chains** (fractal Monte Carlo) for the locus. Two loci on a polymer are in contact with some probability simply because the chain is a chain: nearby loci are almost always close, and distant loci are occasionally close by chance. The ensemble gives the **expected contact frequency under no specific interaction**.

⚖️ **Why this matters, and why it is a weakness.** A "specific" contact is then defined as one whose Hi-C frequency significantly exceeds this expectation — which is the right way to avoid calling the generic polymer background a biological interaction. But *which contacts count as specific is a property of the chosen null*: a different polymer model (different persistence length, confinement, excluded volume) would shift the baseline and change the list. Specificity is therefore model-relative, and any downstream conclusion inherits that.

### Step 2 — deconvolution into single-cell folds
Use Bayesian inference with Monte Carlo sampling (sequential Monte Carlo and Gibbs sampling) to generate an ensemble of **3D single-cell folds**, each a self-avoiding chain, such that the ensemble is jointly consistent with the specific contacts and with the measured Hi-C.

**~25,000 simulated folds per locus.**

⚖️ **Underdetermination.** Many different single-cell ensembles average to the same population Hi-C map — the inverse problem has no unique solution. The output is therefore *an* ensemble consistent with the data, not *the* ensemble, and statements about it are statements about what is consistent with the data plus the polymer prior.

### Step 3 — detect many-body interactions
Within individual simulated folds, find groups of 3, 4, 5 and 6 regions that are simultaneously in contact, and test whether such groups occur more often than in the random-polymer ensemble.

### Step 4 — functional annotation
In **39 loci with ≥2 super-enhancers**, interaction-enriched regions are predicted by **DNase accessibility**, **POLR2A binding** and **low H3K27me3** — i.e. many-body hubs occur at open, polymerase-occupied, non-Polycomb-repressed chromatin.

## 3. Inputs → outputs

| | |
|---|---|
| **Input** | Population Hi-C for a locus, 5 kb bins |
| **Null** | Ensemble of random self-avoiding polymers → expected contact frequencies |
| **Intermediate** | Specific contacts = Hi-C contacts significantly above the polymer null |
| **Output** | ≈25,000 single-cell folds per locus; specific 3- to 6-body interactions; their functional annotation |

## 4. Validation

- **Aggregated simulated folds reproduce measured Hi-C**: mean Pearson ≈ **0.96** after removing the first two diagonals. (Removing those diagonals is essential — they are dominated by the trivial proximity of adjacent bins, and including them would inflate any correlation.)
- **Single-cell folds overlap Dip-C single-cell contacts**: median maximal overlap ≈ **65%** — an independent single-cell measurement, which is the stronger of the two checks because reproducing the input Hi-C is partly guaranteed by construction.

## 5. Limitations

- **Physics-based modelling needs no training labels and yields interpretable 3D structures**, but it is computationally heavy and is applied to **selected loci**, not genome-wide.
- The **polymer null defines specificity** (above).
- **Deconvolution is underdetermined** (above).
- Hi-C input inherits its own biases: restriction-site density, mappability, copy number and normalisation choices.
- The functional annotation is a **correlation** between hub occurrence and chromatin marks, not a demonstration that hubs cause transcription or vice versa.
- 5 kb bins limit resolution; an "interaction" is between bins, not between elements.
- Validation against Dip-C compares different cell populations and different assays, so 65% overlap is encouraging rather than decisive.

## 6. Exam-style questions

**Q1.** Why can't many-body interactions be read from Hi-C?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** There are two independent reasons. The first is that Hi-C is intrinsically pairwise: a ligation event joins exactly two fragments, so the measurement is a matrix of pairwise contact frequencies and a simultaneous meeting of three or more loci leaves no distinctive signature in it. The second is that every entry is an average over millions of cells, so even high pairwise frequencies among three loci cannot distinguish a situation in which all three meet together in the same cells from one in which each pair meets separately in different subsets of cells. Concretely, if the A-B, B-C and A-C frequencies are each zero point three, that is equally consistent with thirty per cent of cells containing a three-way hub and seventy per cent containing nothing, or with no cell containing all three and each pair occurring independently in a different third of the population; the biological interpretations, a single transcriptional hub versus three separate loops, are entirely different, yet the data are identical. Resolving the ambiguity therefore requires inferring structures at the level of individual cells.

**Grading keywords:** pairwise ligation, so three-way contacts leave no signature (0.75); population averaging, so co-occurrence is unidentifiable (0.75); worked illustration with the two readings and their different biology (0.5).

</details>

**Q2.** What is the role of the polymer null model?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Chromatin is a polymer, and loci on a polymer come into contact to some extent for purely physical reasons: adjacent regions are almost always close, and distant regions touch occasionally by chance as the chain explores conformations. An observed Hi-C contact is therefore not by itself evidence of a biological interaction, and a baseline is needed. CHROMATIX generates an ensemble of random self-avoiding chains by fractal Monte Carlo sampling, which gives the expected contact frequency between any two bins under the hypothesis that nothing specific is happening, and a contact is then called specific when its measured frequency significantly exceeds that expectation. The null serves the same purpose as a background model in any enrichment analysis, namely to prevent the generic behaviour of the system being reported as a finding, and it is also used again at the end, since many-body groups are called specific by comparison with how often such groups arise in the same random ensemble.

**Grading keywords:** chromatin is a polymer, so contacts arise physically without biology (0.75); random self-avoiding chains by fractal Monte Carlo give expected frequencies (0.5); specific means significantly above that expectation (0.5); the null is reused for many-body calls (0.25).

</details>

**Q3.** Why is specificity model-relative, and why does that matter?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The set of contacts called specific is defined as those exceeding the expectation under a particular polymer ensemble, and that ensemble embodies choices: the persistence length or stiffness of the chain, the excluded volume, whether and how the chain is confined, and the sampling scheme used. A stiffer chain or a tighter confinement raises the baseline contact probability at a given genomic separation, so contacts that were specific under one null cease to be so under another, and the list of specific contacts is therefore a function of the model as much as of the data. This matters because everything downstream is conditioned on that list: the deconvolution is constrained to reproduce those contacts, the many-body interactions are detected within structures built under that constraint, and the functional annotation describes regions identified in that way, so a different null would in principle yield a different landscape. The honest consequence is that the results should be read as what is specific relative to a stated physical null, that the sensitivity of the main conclusions to the null's parameters should be examined, and that independent evidence, such as agreement with single-cell contact data, carries more weight than internal consistency.

**Grading keywords:** the null embodies physical choices, naming at least persistence length, excluded volume and confinement (0.75); those choices move the baseline and hence the specific list (0.5); everything downstream is conditioned on that list (0.75); report relative to a stated null, test sensitivity, prefer independent evidence (0.5).

</details>

**Q4.** How does the deconvolution work and in what sense is it underdetermined?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The deconvolution treats the single-cell folds as unknowns and uses Bayesian inference with Monte Carlo sampling, specifically sequential Monte Carlo to build chains and Gibbs sampling to refine them, to draw an ensemble of around twenty-five thousand three-dimensional self-avoiding conformations per locus such that the ensemble as a whole is consistent with the specific contacts and reproduces the measured population Hi-C when averaged. It is underdetermined because the mapping from an ensemble of structures to an average contact map is many-to-one: a great many different ensembles average to the same matrix, as the three-locus example shows, where a hub present in a minority of cells and independent pairs spread across the population produce identical pairwise frequencies. Consequently the output is an ensemble consistent with the data and with the polymer prior rather than the ensemble that exists in the cells, and any statement about the frequency of a particular many-body structure is a statement about what is consistent with the data under that prior. This is why the comparison with Dip-C single-cell contacts matters more than the agreement with the input Hi-C, since the latter is partly guaranteed by construction while the former is an independent test of the inferred single-cell structure.

**Grading keywords:** Bayesian inference with sequential Monte Carlo and Gibbs sampling producing ~25,000 folds consistent with specific contacts and the Hi-C average (0.75); many-to-one mapping from ensembles to average maps, with a concrete illustration (0.75); output is an ensemble consistent with data plus prior, not the true one (0.5); hence the primacy of independent single-cell validation (0.25).

</details>

**Q5.** Why remove the first two diagonals when correlating with Hi-C?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The entries nearest the diagonal of a Hi-C matrix are the contacts between bins that are adjacent or nearly adjacent along the sequence, and those are extremely frequent for the trivial reason that such bins are physically joined by the chain itself; they are also by far the largest values in the matrix. A correlation computed including them would therefore be dominated by the model's reproduction of a fact it cannot avoid reproducing, since any self-avoiding chain places consecutive bins next to each other, and a high correlation would carry essentially no information about whether the inferred structures are right. Excluding the first two diagonals restricts the comparison to contacts that are not forced by chain connectivity, so that the reported mean Pearson correlation of about zero point nine six speaks to the non-trivial part of the map. The same reasoning applies generally to Hi-C evaluation, which is why distance-stratified correlations rather than raw whole-matrix correlations are the appropriate measure, and it is the same kind of concern as scoring within-peak shape separately from peak location in accessibility models.

**Grading keywords:** near-diagonal entries reflect chain connectivity and are the largest values (0.75); including them makes the correlation measure something unavoidable, carrying no information (0.75); exclusion makes the 0.96 figure meaningful (0.25); generalises to distance-stratified Hi-C evaluation (0.25).

</details>

**Q6.** What does the Dip-C comparison establish and what are its limits?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Dip-C measures contacts in individual cells, so comparing the inferred single-cell folds with Dip-C contacts tests the part of the output that the population Hi-C cannot constrain, namely whether the individual structures resemble real individual structures rather than merely averaging correctly; the reported median maximal overlap of roughly sixty-five per cent is therefore the stronger of the two validations, since reproducing the input Hi-C is partly guaranteed by the fitting procedure. Its limits are that the comparison is between different experiments and often different cell populations, so a mismatch could reflect biological difference rather than model error, and that Dip-C itself is sparse, recovering only a small fraction of the contacts present in any one cell, so the overlap statistic is computed against an incomplete reference and its absolute value is hard to interpret. The maximal-overlap formulation, which matches each observed single cell to the best-fitting simulated fold, is also favourable by construction when the simulated ensemble is large, since with twenty-five thousand folds some will match any given sparse observation reasonably well; a more demanding test would compare the distribution of structures rather than best matches, for instance by asking whether the frequency of specific many-body groups agrees between the inferred ensemble and the Dip-C cells.

**Grading keywords:** Dip-C is single-cell, so it tests what population Hi-C cannot constrain, making it the stronger check (0.75); different experiments and populations, so mismatch may be biological (0.5); Dip-C sparsity makes the absolute overlap hard to interpret (0.5); best-match scoring is favourable with a large ensemble, so distributional comparison would be more demanding (0.75).

</details>

**Q7.** Contrast CHROMATIX with the predictive 3D models in the course.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** They answer different questions with different machinery. Akita, Orca, C.Origami and Chiron3D are supervised sequence-to-structure models: they are trained on measured contact maps and learn a function from DNA sequence, optionally together with inputs such as CTCF or accessibility, to a predicted contact map, so they generalise to sequences and, when given cell-type inputs, to cell types, and they permit in silico mutagenesis of the sequence. What they predict, however, is a population-average pairwise map, which is the very object whose ambiguity CHROMATIX exists to resolve, so they cannot address many-body structure at all. CHROMATIX is not predictive and not trained: it is a physics-based inverse model that takes a measured Hi-C map for one locus and infers an ensemble of single-cell three-dimensional conformations consistent with it, from which simultaneous multi-way contacts can be read off. The trade-offs follow directly: CHROMATIX requires no training labels and produces interpretable structures with explicit physics, but it is computationally heavy, locus-restricted and dependent on a polymer prior and an underdetermined inversion; the learned models are fast and genome-wide and can be queried with novel sequence, but they inherit their training data's biases, do not represent single cells, and give no structural object to inspect.

**Grading keywords:** learned models are supervised sequence-to-contact-map predictors, generalising to sequence and permitting in silico mutagenesis (0.75); they predict the population-average pairwise map, the ambiguous object itself (0.5); CHROMATIX is an untrained physics-based inverse model yielding single-cell ensembles (0.75); trade-offs of interpretability and no labels against cost, locus restriction, prior dependence and underdetermination (0.5).

</details>

**Q8.** Interpret the finding that hubs are predicted by DNase, POLR2A and low H3K27me3.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Taken at face value the three features describe chromatin that is open, occupied by RNA polymerase II and not Polycomb-repressed, so the many-body hubs inferred in these super-enhancer loci coincide with transcriptionally active, accessible, non-silenced regions, which is consistent with the idea that multiple regulatory elements converge on shared transcriptional hubs rather than contacting a promoter one at a time. The interpretation must be qualified in several ways. The relationship is a correlation between inferred hub occurrence and measured marks, so it does not establish direction: hubs may bring polymerase and accessibility, accessibility and polymerase may promote hub formation, or both may follow from a third factor such as the local concentration of activators. There is also a potential circularity, since accessible and active regions are over-represented among the contacts called specific in the first place, so the features that predict hubs may partly be the features that made those contacts enter the analysis. The analysis moreover covers thirty-nine selected loci chosen for containing at least two super-enhancers, which is a strong selection and limits generalisation, and the resolution of five-kilobase bins means that a hub is a relationship between bins rather than between identified elements. Testing causality would require perturbing the implicated elements or polymerase activity and asking whether the multi-way structure changes.

**Grading keywords:** reads the three features as open, polymerase-occupied, non-Polycomb chromatin, consistent with convergent regulatory hubs (0.75); correlation with no direction, listing the alternative directions (0.75); circularity, since active regions are over-represented among specific contacts (0.5); selection of 39 super-enhancer loci and 5 kb resolution limit generality; perturbation needed for causality (0.5).

</details>

**Q9.** Design an experiment to test a predicted three-body interaction.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The prediction is that three specified regions are simultaneously in proximity within the same nucleus, so the test must measure co-occurrence in single cells rather than pairwise frequencies in a population. The most direct approach is multiplexed imaging: fluorescence in situ hybridisation with three distinguishable probes, one per region, or chromatin tracing in which many loci are imaged sequentially, scoring in each nucleus whether all three are mutually within the relevant distance and comparing the observed triple co-occurrence rate against the product of the pairwise rates, which is what independence would predict; a significant excess over that product is the signature of a genuine hub, and comparing the same quantity in the random-polymer ensemble provides the physical baseline. A complementary molecular approach uses a multi-contact assay such as a ligation method preserving more than two fragments, for instance multi-contact Hi-C or Pore-C, or a single-cell contact method such as Dip-C, which read out multi-way contacts directly, though sparsely. Controls are essential: a triple of regions matched for genomic separation and for chromatin state but not predicted to form a hub, since any three nearby loci co-occur sometimes; and the same measurement in a cell type where the elements are inactive, which tests whether the structure tracks activity. Finally, to connect structure with function I would perturb one element, by CRISPR interference or deletion, and ask both whether the remaining two still co-occur and whether the target gene's expression changes, which distinguishes a hub whose elements are mutually dependent from one that is merely a coincidence of proximity.

**Grading keywords:** single-cell co-occurrence measurement by multiplexed FISH or chromatin tracing, scoring all three in the same nucleus (0.75); compare the triple rate against the product of pairwise rates and against the polymer baseline (0.75); multi-contact or single-cell ligation assays as complementary evidence (0.5); controls, matched non-hub triple and an inactive cell type (0.5); perturbation of one element to test dependence and function (0.5).

</details>
