# cell2location: Bayesian Spatial Deconvolution with Explicit Nuisance Modelling

**Paper:** Kleshchevnikov, V., Shmatko, A., Dann, E., Aivazidis, A., King, H. W., Li, T., Elmentaite, R., Lomakin, A., Kedlian, V., Gayoso, A., Jain, M. S., Park, J. S., Ramona, L., Tuck, E., Arutyunyan, A., Vento-Tormo, R., Prete, M., Huang, N., Bayraktar, O. A. "Cell2location maps fine-grained cell types in spatial transcriptomics." *Nature Biotechnology* 40, 661–671 (2022). doi:10.1038/s41587-021-01139-4 · code: github.com/BayraktarLab/cell2location
**Lecture link:** L6/L11 — the **reference method** for spatial deconvolution, and a baseline in [DOT](papers/dot.md), [SpaRank](papers/sparank.md), [SPACEL]-style comparisons and most of the spatial literature. Compare [BayesPrism](papers/bayesprism.md) (bulk, same Bayesian logic), [StateScope](papers/statescope.md) (bulk + states), [Tangram](papers/dot.md) (mapping rather than regression), [SpatialGlue](papers/spatialglue.md).
**Keywords:** spatial transcriptomics, deconvolution, Visium, negative binomial, hierarchical Bayesian model, variational inference, reference signatures, technology sensitivity, per-location detection efficiency, expected cells per location, informative prior, overdispersion, additive background, NMF co-location, posterior quantiles, 5% quantile

**Recent (2025–26):** [Nicheformer](papers/nicheformer.md).


> **TL;DR.** A Visium spot contains several cells of several types, so the measured expression is a mixture. Deconvolution asks for the per-type abundances. cell2location's contribution is **not** a new estimator for the mixture itself — it is a **full generative model of the measurement**, in which the biological mixture and the technical nuisances are separate latent variables inferred jointly. Specifically it models negative-binomial counts with (i) reference cell-type signatures estimated from scRNA-seq, (ii) a **technology-sensitivity** factor accounting for the fact that spatial and single-cell platforms do not scale alike, (iii) a **per-location detection efficiency**, (iv) an **additive, location-independent background** absorbing ambient RNA and non-specific binding, and (v) a hierarchical prior on the **expected number of cells per location**, which the user supplies from histology. Inference is variational, on GPU. The practical consequence is that cell2location reports **absolute cell abundances with a posterior**, rather than proportions as a point estimate — and the recommended summary is the conservative **5% posterior quantile**, not the mean.

> **🧭 EXAM USE.** Three things. (1) **Why modelling nuisances explicitly beats regressing them out** — the central methodological argument, and the same one as [scVI](papers/scvi.md)'s. (2) **Absolute abundance versus proportion**, and why the distinction matters biologically. (3) **The expected-cells-per-location prior**: a user-supplied number from histology doing real statistical work, which is the clearest example on the site of a prior as a channel for external information.

---

## 0. The paper section by section

| Section | What it does | Where covered |
|---|---|---|
| **Abstract / Intro** | Frames the problem: spot-level mixtures and the failure of existing methods on fine-grained, closely related cell types | §1 |
| **Model (Methods)** | The two-step hierarchical negative-binomial model with the five components above | §2, §3 |
| **Results 1 — Simulation** | Recovers abundances across a range of cell numbers per spot and reference quality; compares with Stereoscope, SPOTlight, RCTD | §4 |
| **Results 2 — Mouse brain** | Fine-grained neuronal subtypes in known laminar positions, the hard test because subtypes are transcriptionally close | §4 |
| **Results 3 — Human lymph node** | Finds immune microenvironments; the germinal-centre structure is the biological validation | §4 |
| **Results 4 — Co-location NMF** | Factorises the inferred abundances to recover recurring **cellular compartments**, i.e. groups of types that co-occur | §5 |
| **Discussion** | Reference dependence, the cells-per-location prior, the shift to absolute abundance | §6 |

**How the Results work as an argument.** Simulation shows the estimator is correct where truth is known; mouse brain shows it resolves types that are *transcriptionally similar but spatially separated*, so a wrong answer would be visible as a wrong laminar pattern — this is the strongest test, because anatomy supplies ground truth independent of transcriptomics; lymph node shows it recovers structure in a tissue with no such layered prior; and the NMF step shows the output is useful for a downstream biological question rather than being an end in itself. Each step licenses a stronger claim than the last.

---

## 1. The problem, and why fine-grained types are the hard case

A Visium spot is 55 µm across and captures on the order of 1–10 cells; the measured count vector is a sum over those cells plus technical noise. Writing $d_{s,g}$ for the count of gene $g$ at location $s$, the naive model is

$$
\mathbb{E}[d_{s,g}] = \sum_{f} w_{s,f}\, g_{f,g}
$$

with $w_{s,f}$ the abundance of cell type $f$ at location $s$ and $g_{f,g}$ the reference signature. Every deconvolution method is a variation on solving this.

⚖️ **Why it is hard specifically for closely related types.** The signatures $g_{f,\cdot}$ of two transcriptionally similar subtypes are nearly collinear, so the linear system is **ill-conditioned**: a large change in the split between them produces a small change in the fit, and noise therefore translates into large errors in the split. This is the same non-identifiability that makes [NMF](papers/cdstate.md) solutions non-unique and that [StateScope](papers/statescope.md) confronts when separating malignant states. Three responses are possible — regularise, add information, or model the noise properly so that the likelihood correctly reflects how little evidence there is. cell2location does the third and, via the cells-per-location prior, the second.

🧮 **Why technical factors are not a nuisance to be ignored.** If the spatial platform's capture efficiency differs from the single-cell platform's — which it does, by a large factor — then $g_{f,g}$ estimated from scRNA-seq is on the wrong scale, and because the scaling is **gene-dependent** (capture depends on transcript length, 3′ bias, GC content) it is not fixed by a single normalisation constant. Likewise, if one spot captured more material than another, its counts are uniformly higher for reasons having nothing to do with cell abundance. A method that normalises and then regresses is implicitly assuming these effects are multiplicative, gene-independent and known — none of which holds.

---

## 2. The model

**Step 1 — reference signatures.** Estimate $g_{f,g}$ from annotated scRNA-seq by a negative-binomial regression that includes batch or technology covariates, so the signature is an inferred parameter with its own uncertainty rather than a cluster mean. (Using a cluster mean would propagate no uncertainty and would carry the reference's own batch effects into the spatial fit.)

**Step 2 — spatial decomposition.** Counts are negative-binomial with mean

$$
\mu_{s,g} = m_g \cdot y_s \cdot \Big( \sum_f w_{s,f}\, g_{f,g} \Big) + \; b_{g}
$$

| Term | Meaning | Why it is needed |
|---|---|---|
| $w_{s,f}$ | **Absolute abundance** of type $f$ at location $s$ | The quantity of interest |
| $g_{f,g}$ | Reference signature from Step 1 | The mixture basis |
| $m_g$ | **Technology sensitivity**, per gene | Spatial and single-cell platforms capture genes differently, and gene-dependently (§1) |
| $y_s$ | **Per-location detection efficiency** | Spots differ in captured material for technical reasons |
| $b_g$ | **Additive background**, per gene | Ambient RNA and non-specific probe binding add signal that is *not* proportional to any cell type, so it cannot be absorbed into $w$ |
| NB overdispersion | Per-gene | Counts are far more variable than Poisson; forcing Poisson makes the likelihood overconfident and the posterior too narrow |

🧮 **Why the background term must be additive and the others multiplicative — a question worth being able to answer.** Detection efficiency and technology sensitivity act on molecules that *were* produced by the cells present, so they scale the mixture: more efficient capture multiplies everything. Ambient RNA is contamination that arrives regardless of which cells are in the spot, so it adds a floor. Putting contamination inside the multiplicative term would force the model to explain it by inventing cells — which is exactly the failure mode in which deconvolution methods report small amounts of every type everywhere. The structure of the model therefore encodes a claim about the structure of the error, and the claim is checkable.

**The cells-per-location prior.** The user supplies $N$, the expected number of cells per location, read off a paired histology image (nuclei counted or estimated). This enters as a hierarchical prior on $\sum_f w_{s,f}$, with a second hyperparameter controlling how strongly the prior is enforced.

⚖️ **Why this single number does so much work.** Without it, the total abundance at a location is only weakly identified: scaling all $w_{s,\cdot}$ up while scaling $y_s$ down leaves the mean almost unchanged, so the likelihood is nearly flat along that direction. The prior breaks that degeneracy using information the data genuinely do not contain, obtained from an orthogonal measurement (an image). **That is the ideal use of a prior — supplying information from outside the likelihood rather than shrinking toward an arbitrary default** — and it is the cleanest instance on this site of the principle. The cost is that a badly wrong $N$ will bias every abundance at once, systematically and silently, and the paper's own guidance is to treat $N$ as a setting to check rather than a constant.

**Inference.** Stochastic variational inference in Pyro on GPU, giving a posterior over all latent variables.

---

## 3. Absolute abundance, and the 5% quantile

Most methods return **proportions**, which sum to one per spot. cell2location returns **absolute abundances**, because $y_s$ and $N$ together let total material and total cells be separated.

🧮 **Why the distinction is biological, not cosmetic.** Consider two spots: one with 10 T cells and 10 fibroblasts, one with 1 T cell and 1 fibroblast. Their proportions are identical (50/50) and a proportion-based method reports them as the same microenvironment, which they are not — one is a dense infiltrate and one is sparse tissue. Any question about *recruitment* ("are T cells more abundant at the tumour margin?") is about counts and cannot be answered from proportions at all, because a proportion rises either when the numerator grows or when the denominator shrinks. Conversely, proportions are the right quantity for composition questions and are what bulk deconvolution ([BayesPrism](papers/bayesprism.md), [StateScope](papers/statescope.md)) necessarily reports, since bulk has no per-location normalisation to exploit.

⚖️ **Why the recommended summary is the 5% posterior quantile rather than the mean.** For a rare or absent cell type the posterior is wide and skewed, with mass pushed toward zero but a long right tail; its mean is therefore well above zero even when the data give no evidence of presence, so thresholding means produces false positives for every type in every spot. The 5% quantile asks instead "what abundance is the model confident is at least present?" and is near zero unless the evidence is real. **This is a conservative reading of a posterior and it is only available because the method produces a posterior at all** — a point estimate offers no such option, which is the practical payoff of the Bayesian treatment and the same argument as [UniversalEPI](papers/universalepi.md)'s predicted variance.

---

## 4. What the evaluation showed, and its weaknesses

The simulations establish correctness where truth is known; the mouse brain establishes resolution of fine-grained neuronal subtypes whose laminar positions are known anatomically; the lymph node establishes recovery of germinal-centre structure in a tissue without a layered prior.

⚖️ **The weaknesses to be able to name.**

- **Simulations are generated under assumptions close to the model's own**, so they test the inference procedure rather than the model's adequacy; a simulation that includes a nuisance the model omits would be more informative.
- **Anatomical validation is qualitative**: "the subtype appears in the expected layer" is strong evidence of not being wrong, but does not quantify abundance accuracy.
- **No orthogonal quantitative ground truth** in the tissue experiments — the honest comparator would be imaging-based single-cell counts of the same section, which is what later work such as [SpaRank](papers/sparank.md) uses by evaluating against Xenium or MERFISH.
- **Comparisons are sensitive to reference choice and preprocessing**, and in the broader literature method rankings move substantially with them; later benchmarks find no uniform winner, with [Tangram](papers/dot.md) best on unperturbed simulated data in some comparisons.

---

## 5. The co-location NMF step

The inferred abundance matrix $W$ (locations × types) is factorised by NMF into a small number of **cellular compartments**: groups of cell types that recur together across locations, with per-location loadings.

🧮 **Why this is the right second step, and its hazard.** The abundance map is high-dimensional and per-type, but tissue biology is organised into recurring multicellular units (a germinal centre, a crypt, a tumour margin), so the interesting structure is in which types co-occur rather than in each type alone. NMF is suited to it because abundances are non-negative and compartments are additive. The hazard is the one from [the NMF discussion](papers/cdstate.md): the factorisation is **not unique**, the rank is chosen by the user, and factors are interpreted post hoc — so a compartment is a hypothesis about tissue organisation, not a discovered object, and should be validated by showing that its member types are physically adjacent in the image rather than merely co-loading in the factorisation.

---

## 6. Limitations

- **Reference dependence**: a cell type absent from the reference cannot be found, and will be mis-assigned to whichever included type is closest — the general failure of all reference-based deconvolution, as on [BayesPrism/CIBERSORTx](papers/bayesprism.md).
- **The cells-per-location prior must be supplied**, and a wrong value biases all abundances systematically (§2).
- **Closely related subtypes remain ill-conditioned** (§1); the model quantifies the resulting uncertainty honestly but cannot remove it.
- **Spot-level, not cell-level**: it reports how much of each type is in a spot, not which cell is which, so it is superseded for that question by imaging-based platforms.
- **Computationally heavy**: variational inference over a large hierarchical model, GPU-dependent — a real consideration against simpler regression methods, and runtime comparisons in the literature are often not like-for-like.
- **Validation is largely qualitative** against anatomy (§4).
- **The NMF compartments are not identifiable** (§5).

---

## 7. Exam-style questions

**Q1.** State the deconvolution problem and explain why closely related cell types are the hard case.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** A spatial transcriptomics location such as a Visium spot is about fifty-five micrometres across and captures roughly one to ten cells, so the measured count vector is a sum over the cells present plus technical noise; the deconvolution problem is to recover the abundance of each cell type at each location given reference expression signatures for the types, with the expected count modelled as the sum over types of abundance times signature. Closely related types are the hard case because their reference signatures are nearly collinear, so the linear system is ill-conditioned: a large change in how abundance is split between two similar subtypes produces only a small change in the fit, which means noise in the data translates into large errors in the split. This is the same non-identifiability that makes non-negative matrix factorisation solutions non-unique and that StateScope confronts when separating malignant states. There are three possible responses — regularise the solution, add information from outside the likelihood, or model the noise properly so that the likelihood correctly represents how weak the evidence is — and cell2location does the third, and through its expected-cells-per-location prior also the second.

**Grading keywords:** spot size, cells per spot, and the mixture equation with abundance times signature (0.75); near-collinear signatures make the system ill-conditioned, so noise inflates the split (0.75); the parallel with NMF non-uniqueness and StateScope (0.25); the three responses, with cell2location doing two of them (0.5).

</details>

**Q2.** List the five components of the spatial model and say why each is needed.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The abundance of each cell type at each location is the quantity of interest. The reference signature for each cell type and gene, estimated in a first step by negative-binomial regression over annotated single-cell data with batch and technology covariates, supplies the mixture basis; estimating it rather than using a cluster mean matters because it propagates uncertainty and keeps the reference's own batch effects out of the spatial fit. A per-gene technology sensitivity factor is needed because spatial and single-cell platforms capture genes with different and gene-dependent efficiency, which depends on transcript length, three-prime bias and composition, so a single normalisation constant cannot correct it. A per-location detection efficiency is needed because spots differ in how much material was captured for purely technical reasons, which would otherwise be read as differences in cell abundance. A per-gene additive background absorbs ambient RNA and non-specific probe binding, which contribute signal that is not proportional to any cell type present. Finally the counts are negative-binomial with per-gene overdispersion rather than Poisson, because expression counts are far more variable than Poisson allows, and forcing Poisson would make the likelihood overconfident and the resulting posterior too narrow, which matters because the posterior width is what the method's conservative summary relies on.

**Grading keywords:** abundances and estimated reference signatures, with the reason for estimating rather than averaging (0.75); technology sensitivity, gene-dependent so not a single constant (0.5); per-location detection efficiency (0.5); additive background for ambient RNA (0.5); negative-binomial overdispersion and why Poisson would be overconfident (0.5).

</details>

**Q3.** Why must the background be additive while the other technical terms are multiplicative?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Because they describe different physical processes. Detection efficiency and technology sensitivity act upon molecules that were genuinely produced by the cells present in the location, so their effect is to scale whatever the mixture generated: more efficient capture multiplies every gene's count by a factor, and the mixture term is the right thing for them to multiply. Ambient RNA and non-specific probe binding, by contrast, arrive at a location regardless of which cells are in it, since they come from the dissociated or lysed material suspended in the reaction and from probes binding where they should not, so they contribute a floor that is independent of the local composition and must be added rather than multiplied. The consequence of getting this wrong is specific and recognisable: if contamination were placed inside the multiplicative mixture term, the model could only explain it by inventing cells, and the result is the familiar failure mode in which a deconvolution method reports small amounts of every cell type in every location. The structure of the model therefore encodes a claim about the structure of the error, and because the claim is explicit it can be checked, for example by verifying that the inferred background resembles the ambient profile estimated from empty droplets or low-count spots.

**Grading keywords:** multiplicative terms scale molecules the cells actually produced (0.75); ambient RNA and non-specific binding arrive regardless of composition, hence a floor (0.75); the failure mode of small amounts of every type everywhere if misplaced (0.5); the claim is explicit and therefore checkable, with a suggested check (0.25).

</details>

**Q4.** Explain the expected-cells-per-location prior and why it is the ideal use of a prior.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The user supplies the expected number of cells per location, read off a paired histology image by counting or estimating nuclei, and this enters as a hierarchical prior on the sum of abundances at each location, with a further hyperparameter controlling how strongly it is enforced. It does a great deal of work because without it the total abundance at a location is only weakly identified: scaling all of a location's abundances up while scaling its detection efficiency down leaves the predicted mean almost unchanged, so the likelihood is nearly flat along that direction and the data alone cannot determine where on it the truth lies. The prior breaks that degeneracy using information the data genuinely do not contain, obtained from an orthogonal measurement, namely an image rather than a sequencing read-out, which is precisely what a prior ought to do — supply information from outside the likelihood rather than shrink an estimate toward an arbitrary default chosen for convenience. The cost is equally clear and must be stated: a badly wrong value biases every abundance at the location simultaneously and silently, since the model has no way to detect that the supplied number is wrong, which is why the appropriate practice is to treat it as a setting whose influence is checked by refitting across a range of values and verifying that the conclusions do not depend on the choice.

**Grading keywords:** user supplies N from histology as a hierarchical prior on summed abundance, with a strength hyperparameter (0.5); the scaling degeneracy between abundance and detection efficiency that it breaks (0.75); information from an orthogonal measurement outside the likelihood, which is the ideal use of a prior (0.75); a wrong N biases everything silently, so check across values (0.5).

</details>

**Q5.** Why does absolute abundance rather than proportion matter?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Because proportions destroy the information needed for any question about recruitment or density. Consider two locations, one containing ten T cells and ten fibroblasts, the other one T cell and one fibroblast: their proportions are identical at fifty per cent each, so a proportion-based method reports them as the same microenvironment, whereas one is a dense infiltrate and the other sparse tissue. More generally, a proportion can rise either because the numerator grew or because the denominator shrank, so a statement such as "T cells are more abundant at the tumour margin" simply cannot be evaluated from proportions; it is a statement about counts. cell2location can report absolute abundance because its per-location detection efficiency and the expected-cells-per-location prior together allow the total amount of captured material to be separated from the total number of cells, which is what fixes the scale. Proportions remain the right quantity for genuinely compositional questions, and they are what bulk deconvolution methods such as BayesPrism and StateScope necessarily report, because bulk has no per-location structure to exploit and therefore no way to establish an absolute scale at all.

**Grading keywords:** the ten-and-ten versus one-and-one example showing identical proportions for different microenvironments (0.75); a proportion changes with either numerator or denominator, so recruitment questions are unanswerable (0.75); detection efficiency plus the cells prior fix the absolute scale (0.5); proportions are correct for compositional questions and are all bulk can give (0.5).

</details>

**Q6.** Why is the 5% posterior quantile recommended over the posterior mean?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Because for a rare or absent cell type the posterior is wide and strongly skewed: abundance is non-negative, so mass piles up near zero while a long right tail persists, and the mean of such a distribution sits well above zero even when the data provide no evidence that the type is present at all. Thresholding the mean therefore produces false positives for essentially every type in every location, which is the familiar complaint that deconvolution finds a little of everything everywhere. The fifth percentile of the posterior asks a different and more useful question — what abundance is the model confident is at least present — and remains near zero unless the evidence is genuinely strong, so it is a conservative reading appropriate when the downstream use is to declare a type present in a region. The deeper point is that this option exists only because the method returns a posterior rather than a point estimate: a maximum-likelihood or regression-based method offers nothing analogous, and must instead rely on an arbitrary threshold with no statement of confidence attached. That is the practical payoff of the Bayesian treatment and the same argument as UniversalEPI's predicted variance, which likewise converts a point prediction into a statement that can be acted on conservatively.

**Grading keywords:** non-negativity makes the posterior for rare types skewed with a long tail, so the mean is above zero without evidence (0.75); thresholding means yields a little of everything everywhere (0.5); the 5% quantile asks what is confidently at least present (0.5); only available because a posterior exists, unlike a point estimate, as with UniversalEPI (0.75).

</details>

**Q7.** Assess the validation, and say what would strengthen it.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The validation has a sensible escalating structure: simulations establish that the inference recovers known abundances, the mouse brain establishes that fine-grained neuronal subtypes are placed in their anatomically known laminar positions, and the human lymph node establishes that structure is recovered in a tissue lacking any such layered prior, with the germinal centre as the recognisable feature. The mouse brain result is the strongest because anatomy supplies ground truth from outside transcriptomics, so a wrong answer would be visible as a wrong spatial pattern rather than merely as a different number. The weaknesses are three. The simulations are generated under assumptions close to the model's own, so they test the inference procedure rather than the model's adequacy, and a simulation including a nuisance the model omits — a spatially correlated background, say, or a cell type missing from the reference — would be far more informative. The anatomical validation is qualitative: showing that a subtype appears in the expected layer is strong evidence of not being grossly wrong but does not quantify abundance accuracy. And there is no orthogonal quantitative ground truth in the tissue experiments, where the appropriate comparator would be imaging-based single-cell counts of the same or an adjacent section, which is precisely what later work such as SpaRank uses by evaluating against Xenium or MERFISH. I would add such an imaging comparison, a model-misspecification simulation, and a reference-perturbation experiment in which a type is withheld, since that is the failure mode all reference-based methods share.

**Grading keywords:** describes the escalating structure and why anatomy is the strongest arm (0.75); simulations match the model's assumptions, so they test inference not adequacy (0.75); anatomical validation is qualitative, not quantitative (0.5); no orthogonal quantitative truth; proposes imaging counts, misspecification simulation and a withheld-type test (0.75).

</details>

**Q8.** What does the co-location NMF step add, and what is its hazard?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** It factorises the inferred abundance matrix of locations by cell types into a small number of cellular compartments, each being a group of cell types that recurs together across locations, together with per-location loadings saying where each compartment is found. This is the right second step because tissue biology is organised into recurring multicellular units — a germinal centre, an intestinal crypt, a tumour margin — so the interesting structure lies in which cell types co-occur rather than in the map of each type considered alone, and non-negative matrix factorisation suits the data because abundances are non-negative and compartments combine additively. The hazard is the one that attaches to every application of NMF: the factorisation is not unique, since the product of the two factors is unchanged by any invertible transformation that preserves non-negativity, so a different run or a different initialisation can give different factors that fit equally well; the rank is chosen by the user and determines how many compartments are found; and the factors are interpreted after the fact by inspecting which cell types load on them. A compartment is therefore a hypothesis about tissue organisation rather than a discovered object, and it should be validated by showing that its member cell types are physically adjacent in the image and that the compartment recurs across independent sections or donors, not merely by observing that they co-load within one factorisation.

**Grading keywords:** factorises locations-by-types into recurring compartments with loadings (0.5); justified because tissue is organised into multicellular units and abundances are non-negative and additive (0.75); non-uniqueness, user-chosen rank, post-hoc interpretation (0.75); validate by physical adjacency and recurrence across sections or donors (0.5).

</details>

**Q9.** When would you choose cell2location over a simpler regression method, and when not?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** I would choose it when the question requires absolute abundances rather than proportions, since density and recruitment questions cannot be answered from proportions at all; when the cell types to be distinguished are closely related, because the ill-conditioning means a point estimate is actively misleading and what is needed is an honest posterior whose width reflects the weak evidence; when a conservative presence call is required, since the fifth-percentile summary is only available from a posterior; when ambient contamination is expected to be substantial, because the additive background is the component that prevents it being explained away as a little of every cell type everywhere; and when a paired histology image is available to supply the expected number of cells per location, since that prior is what makes the absolute scale identifiable. I would not choose it when the reference is poor or incomplete, because no amount of careful noise modelling repairs a missing cell type and the error will be a confident misassignment rather than a wide posterior; when only coarse proportions are needed and a simple constrained regression will answer the question far faster, given that variational inference over a large hierarchical model is GPU-dependent and computationally heavy; when the platform is imaging-based at single-cell resolution, where segmentation rather than deconvolution is the problem; or when there is no histology to inform the cells-per-location prior and the absolute scale would therefore rest on a guess. In practice I would also run at least one simpler method alongside it, because benchmarks find no uniform winner and agreement between a careful generative model and a simple regression is itself evidence.

**Grading keywords:** absolute abundance, closely related types needing an honest posterior, conservative presence calls, substantial ambient RNA, and available histology (0.75); poor or incomplete reference, since careful noise modelling cannot fix a missing type (0.5); coarse proportions with a cheaper method, given the computational cost (0.5); single-cell imaging platforms need segmentation not deconvolution; no histology means a guessed scale (0.5); run a simpler method alongside, since no uniform winner (0.25).

</details>
