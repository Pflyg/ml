# OmicsTweezer: Distribution-Independent Deconvolution with Optimal Transport

**Paper:** Yang, X. *et al.* (Xia lab, OHSU Knight Cancer Institute). "OmicsTweezer: a distribution-independent cell deconvolution model for multi-omics data." *Cell Genomics* (2025). [doi:10.1016/j.xgen.2025.100950](https://doi.org/10.1016/j.xgen.2025.100950) — check the author list and figures before quoting.
**Lecture link:** L6 (deconvolution). Compare [DOT](papers/dot.md) (OT as the assignment), [BayesPrism](papers/bayesprism.md) (reference as prior), [GLUE](papers/glue.md) (adversarial alignment), [deconvolution benchmark](papers/deconvolution-benchmark.md).
**Keywords:** deep learning deconvolution, optimal transport, entropic Wasserstein, unsupervised domain adaptation, source and target domain, pseudo-bulk training, simulated mixtures, batch effect, latent alignment, MMD, adversarial alignment, multi-omics, proteomics, spatial transcriptomics, prostate cancer, colon cancer

> **🧭 EXAM USE.** The structure to memorise: **supervised training on simulated mixtures + unsupervised alignment of the real data's latent distribution**. Know why pseudo-bulk-trained models fail on real bulk, why OT rather than MMD or an adversary, and the over-correction caveat that applies to every alignment method.

---

## 1. The problem: a train/test distribution shift

A deep deconvolution model is trained by **simulation**: sample cells from a labelled scRNA-seq reference, sum them in known proportions, and you have an unlimited supply of (mixture, proportions) pairs with exact labels. That is why deep models are attractive here — deconvolution has no large labelled real dataset, but it has a perfect simulator.

**The failure:** the simulator's output does not look like real bulk RNA-seq. Pseudo-bulk built from single-cell data carries 3′ bias, single-cell dropout structure, different gene-length behaviour and different dynamic range; real bulk carries its own library preparation, its own batch effects, and cells (notably those that dissociate badly) that the single-cell reference under-represents. The model therefore learns a mapping that is accurate on the **source** distribution and wrong on the **target** distribution — a textbook **covariate shift**.

🧮 **Why this is worse than ordinary batch effect.** A regression method such as CIBERSORT compares the bulk with a signature matrix and is biased by platform differences, but the bias is a shift in a linear system. A deep network learns an arbitrary nonlinear function of the input, so it can exploit features of the simulated data that do not exist in real data at all; nothing constrains its behaviour off the training distribution, and the resulting proportions can be not merely biased but arbitrary.

## 2. The method

| Step | What happens |
|---|---|
| **1. Simulate** | Sample cells from the labelled scRNA-seq reference into pseudo-bulk mixtures with known proportions — the **source** domain, with labels |
| **2. Encoder + regressor** | A network maps a mixture to latent features, then to proportions, with a softmax so the output lies on the simplex |
| **3. OT alignment** | Add a loss equal to the **entropic Wasserstein distance** between the latent features of the pseudo-bulk (source) and the real bulk (target) samples. The encoder is thereby trained to produce features on which the two distributions coincide — **unsupervised domain adaptation**, since the target has no labels |
| **4. Inference** | Apply the trained encoder and regressor to real bulk samples |

**Total loss** ≈ supervised proportion loss on the source + $\lambda \times$ Wasserstein distance between source and target latent distributions.

### ⚖️ Why optimal transport rather than the alternatives

| Alternative | Limitation |
|---|---|
| **MMD with a simple kernel** | Essentially matches moments in a kernel feature space; two very different distributions can share the moments the kernel sees, so alignment can be declared when it has not happened |
| **Adversarial alignment** (as in GLUE, or DAR in scGPT) | A min–max game: unstable, sensitive to the balance of learning rates, and the discriminator's success is not a calibrated measure of remaining mismatch |
| **Optimal transport** | Uses the **geometry** of the feature space — the cost of moving mass, not just summary statistics — and provides a well-defined, differentiable distance between distributions with a single scalar value to monitor. **Entropic regularisation** (Sinkhorn) makes it fast and differentiable at the price of a blurred, less sparse transport plan |

### The shared caveat of all alignment methods

Aligning the latent distributions assumes the **composition** of the simulated and real data is comparable. If the real samples genuinely differ in composition — a tumour cohort with far more malignant cells than the simulator produced — then the encoder cannot distinguish "platform difference" from "different cells present", and genuine compositional differences are removed as if they were technical. This is exactly the same caveat as GLUE's adversary, DOT's smoothness term and CIBERSORTx's S-mode correction, and it is the single most reliable exam point about alignment.

**Mitigation:** simulate mixtures spanning a wide range of compositions, including the extremes expected in the target, so that composition differences lie *within* the source distribution rather than between the domains.

## 3. Scope

- Bulk **RNA-seq**, **proteomics** and **spatial** data — the "multi-omics" claim.
- Evaluated on simulations and on **prostate** and **colon cancer** samples.

## 4. Limitations

- The reference must contain the relevant cell types; a missing type is absorbed by the others (the universal deconvolution limitation).
- **Over-correction** when real composition differs systematically from the simulated range.
- Simulated mixtures inherit the reference's dissociation bias, so the "known" proportions are proportions of cells that survived dissociation.
- Outputs are **RNA fractions**, not cell fractions, unless mRNA content is corrected.
- A deep model with an alignment term has several hyperparameters, including $\lambda$, whose value controls how much real signal is erased.
- Validation against independent ground truth (flow cytometry, immunohistochemistry) is essential and harder to obtain than simulation performance.

## 5. Exam-style questions

**Q1.** Why do deep deconvolution models trained on pseudo-bulk fail on real bulk?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** They are trained on data from a different distribution from the data they are applied to, which is a covariate shift. Pseudo-bulk mixtures are built by summing single-cell profiles, so they carry the characteristics of the single-cell protocol, including three-prime bias, the dropout structure of droplet capture, different gene-length behaviour and a different dynamic range, whereas real bulk RNA sequencing carries its own library preparation and batch effects and contains cells, in particular those that dissociate poorly, that the single-cell reference under-represents. A model trained on the simulated distribution learns a mapping that is accurate there and need not be accurate anywhere else, and because a deep network learns an arbitrary nonlinear function it can rely on features of the simulated data that have no counterpart in real data at all, so the resulting proportions may be not merely biased but essentially arbitrary. This is worse than the corresponding problem for a regression-based method, where a platform difference shifts a linear system in a way that is at least constrained.

**Grading keywords:** covariate shift, trained and applied on different distributions (0.75); concrete sources, 3-prime bias, dropout, gene length, dynamic range, dissociation-depleted cells (0.75); nonlinear models can exploit non-existent features, so behaviour off-distribution is unconstrained (0.5).

</details>

**Q2.** Describe OmicsTweezer's four steps.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** First, training data are simulated by repeatedly sampling cells from a labelled single-cell reference and summing them into pseudo-bulk mixtures whose proportions are known exactly, which constitutes a labelled source domain. Second, a neural network encoder maps a mixture to latent features and a regressor maps those features to cell-type proportions, with a softmax output so that the predictions are non-negative and sum to one. Third, an additional loss term is added equal to the entropic Wasserstein distance between the latent features of the simulated mixtures and those of the real bulk samples, so that the encoder is trained not only to support accurate prediction on the labelled source but also to produce a representation in which the source and target distributions coincide; since the real bulk samples have no labels this constitutes unsupervised domain adaptation. Fourth, at inference the trained encoder and regressor are applied to the real bulk samples to obtain their proportions.

**Grading keywords:** simulate labelled pseudo-bulk as the source domain (0.5); encoder plus regressor with softmax onto the simplex (0.5); entropic Wasserstein loss between source and target latent features, unsupervised because the target is unlabelled (0.75); inference on real bulk (0.25).

</details>

**Q3.** Why optimal transport rather than MMD or an adversarial discriminator?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Maximum mean discrepancy with a simple kernel essentially compares moments of the two distributions in a kernel feature space, so two distributions that differ in ways the kernel cannot see can be declared aligned when they are not, and its sensitivity depends entirely on a kernel and bandwidth that have to be chosen. An adversarial discriminator sets up a min-max game, which is unstable in practice, sensitive to the relative learning rates of the two players, and whose success does not provide a calibrated measure of the remaining mismatch, since a weak discriminator reports alignment that has not occurred. Optimal transport instead uses the geometry of the feature space, measuring the minimum cost of moving the mass of one distribution onto the other rather than comparing summary statistics, so it is a genuine metric between distributions, it is differentiable and can be optimised directly, and it yields a single scalar whose value can be monitored during training. Entropic regularisation, computed with the Sinkhorn algorithm, is what makes it fast and smoothly differentiable, at the price of a blurred and less sparse transport plan than the exact solution would give.

**Grading keywords:** MMD compares moments in a kernel space, kernel-dependent and can miss real differences (0.5); adversarial training is unstable and gives no calibrated mismatch measure (0.75); OT uses geometry, is a true differentiable metric with a monitorable scalar (0.75); entropic regularisation buys speed and smoothness at the cost of a blurred plan (0.25).

</details>

**Q4.** What does latent alignment assume, and when does it over-correct?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** It assumes that the difference between the source and target distributions is technical, so that after removing it the two domains contain comparable biology; concretely it assumes that the composition of the simulated mixtures and of the real samples is similar enough that forcing their latent distributions to coincide does not destroy anything real. It over-corrects whenever that is false, which is common: if the real samples are tumours containing a far higher malignant fraction than the simulator produced, the encoder has no way to distinguish a platform difference from the presence of different cells in different amounts, and the alignment loss is minimised by removing the compositional difference along with the technical one. The symptoms are insidious, because the result is that estimated proportions are pulled toward the simulated range, so the method looks well behaved and consistent while systematically understating exactly the compositional extremes that are usually the biological finding. The principal mitigation is to simulate mixtures covering a wide range of compositions, including the extremes expected in the target, so that genuine compositional variation lies within the source distribution rather than between the two domains; beyond that one should sweep and report the weight on the alignment term and validate against an independent measurement.

**Grading keywords:** assumes the domain difference is technical and the compositions are comparable (0.75); over-corrects when real composition differs, since the loss cannot distinguish platform from cells (0.75); symptom is estimates pulled toward the simulated range, hiding the biological extremes (0.5); mitigation, simulate wide compositional ranges, sweep the weight, validate independently (0.5).

</details>

**Q5.** Why is simulation an attractive training strategy for deconvolution specifically?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Supervised learning needs labelled examples, and for deconvolution a labelled example is a bulk profile together with the true proportions of its constituent cell types, which is extremely expensive to obtain for real samples because it requires an orthogonal compositional measurement such as flow cytometry or imaging on the very same specimen; consequently there is no large labelled real dataset. Deconvolution is unusual, however, in possessing an essentially perfect simulator, because the forward process is known: a bulk profile is a sum of cellular profiles, so summing annotated single cells in chosen proportions generates as many exactly labelled examples as one wants, at any composition one specifies and with no annotation cost. That combination, no real labels but a faithful forward model, is precisely the situation in which training on simulation is the natural approach, and it is why deep deconvolution methods exist at all. The weakness is the one this paper addresses, namely that the simulator reproduces the mixture arithmetic faithfully but not the measurement process of real bulk sequencing, so the labels are perfect while the inputs are systematically wrong.

**Grading keywords:** labelled real examples require orthogonal composition measurement on the same specimen and are therefore scarce (0.75); the forward model is known, so summing annotated cells gives unlimited exact labels at chosen compositions (0.75); this combination motivates simulation training (0.25); the weakness is faithful arithmetic but unfaithful measurement process (0.5).

</details>

**Q6.** Dissociation bias affects the reference. What does that do here?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Single-cell protocols require tissue to be dissociated into a suspension, and cell types survive that process very unequally: neurons, adipocytes and some epithelial and tumour cells are lost or damaged disproportionately, while immune cells survive well. The reference therefore under-represents the fragile types, and since the simulated mixtures are built by sampling from that reference, their composition is the composition of cells that survived dissociation rather than the composition of the tissue, so the supposedly exact training labels are exact only with respect to a distorted population. The consequences compound through the method. The model never sees mixtures containing realistic amounts of the fragile types, so it is being asked to extrapolate when applied to real bulk, where those cells' RNA is present in full; and the alignment term makes this worse rather than better, because the genuine abundance of those cells in the target is one of the differences it will try to remove. The expected failure is systematic underestimation of the dissociation-sensitive populations and compensating overestimation of the robust ones, which is not detectable from simulation performance and requires validation against an in situ measurement such as immunohistochemistry or imaging that never dissociates the tissue.

**Grading keywords:** dissociation depletes fragile types unequally, naming examples (0.5); simulated labels are exact only for the surviving population, so training composition is distorted (0.75); the model extrapolates on real bulk, and alignment removes the real abundance difference (0.75); systematic under- and over-estimation, undetectable from simulation, needs in situ validation (0.5).

</details>

**Q7.** How does OmicsTweezer differ from DOT in its use of transport?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** In OmicsTweezer transport is a regulariser: a supervised network is trained on simulated mixtures and an entropic Wasserstein distance between the latent representations of the simulated and the real data is added to the loss so that the encoder learns features whose distributions coincide across the two domains, which is unsupervised domain adaptation and produces no transport plan that anyone interprets. In DOT transport is the answer: the object being optimised is a coupling between reference cells or populations and spatial spots, so the transport plan itself constitutes the assignment of cell types to locations, and the several objective terms, covering spot-level expression fit, population structure, per-gene maps, spatial smoothness and prior abundances, shape which plan is selected. The transported objects accordingly differ, being latent feature distributions across domains in one case and cells onto spatial positions in the other. Both share the same hazard, which is that coupling or aligning distributions can erase genuine differences between the two sides, in OmicsTweezer the real compositional difference between simulated and actual samples and in DOT the real spatial heterogeneity suppressed by the smoothness term.

**Grading keywords:** OmicsTweezer uses OT as a latent-distribution regulariser for domain adaptation, no interpreted plan (0.75); DOT's transport plan is the assignment of cells to spots, shaped by its objective terms (0.75); different transported objects (0.25); shared hazard of erasing genuine differences, with the specific instance in each (0.5).

</details>

**Q8.** How would you check whether alignment has destroyed biological signal?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The question is whether estimated compositions have been pulled toward the simulated range, so the checks must look for exactly that compression. First I would sweep the weight on the alignment term from zero upward and plot the estimated proportions and their variance across samples against it: a healthy correction improves agreement with independent measurements while leaving between-sample variation intact, whereas over-correction shows as a steady shrinkage of the spread toward the simulated mean, and the shape of that curve is more informative than any single setting. Second I would include positive controls with known compositional extremes, for instance samples whose tumour content is known from pathology or from copy-number estimation, and verify that the method still places them at the extremes rather than near the centre. Third I would compare against a method that performs no alignment, such as a regression-based deconvolution, and check whether the between-group differences that matter biologically survive in both; a difference present without alignment and absent with it is a strong indication of over-correction rather than of denoising. Fourth I would validate against an independent in situ measurement on a subset, such as immunohistochemistry or flow cytometry, since no internal diagnostic can establish that the absolute values are right. Finally I would confirm that the simulated compositional range actually covers the target, because if it does not then over-correction is not a risk but a certainty.

**Grading keywords:** sweep the alignment weight and watch between-sample variance shrink toward the simulated mean (0.75); positive controls with independently known extremes (0.5); comparison with a no-alignment method, checking whether real group differences survive (0.75); independent in situ validation on a subset (0.5); verify the simulated range covers the target (0.25).

</details>

**Q9.** Design a benchmark comparing OmicsTweezer with regression-based deconvolution.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The benchmark must make the comparison on data where the deep model's advantage, robustness to distribution shift, can actually be tested, which means that performance on simulated mixtures is almost worthless as the primary criterion since the deep model is trained on that distribution and the regression method is not. I would therefore evaluate chiefly on real bulk samples with an independent compositional ground truth obtained on the same specimens by flow cytometry or imaging, and secondarily on in vitro mixtures of sorted populations, which have realistic measurement noise and exactly known ratios. The reference would be held fixed and identical for every method, since the benchmarking literature finds that the reference matters more than the algorithm, and I would include both matched and unmatched reference arms because robustness to reference mismatch is the quantity of interest. Deliberate stress tests would vary the factors expected to break each method: samples whose composition lies outside the simulated range, a deliberately omitted cell type, and a cross-platform reference. All data would be in linear space with consistent normalisation, and results reported per cell type rather than pooled, with Pearson across samples for tracking, root mean squared error for calibration and rank correlation for ordering, plus explicit reporting of whether RNA or cell fractions are being compared and of the mRNA-content correction applied. Every method would receive the same tuning budget on a validation set disjoint from the test specimens, with several seeds, and I would report variability rather than point estimates; the decisive comparison is whether the deep model's advantage on real samples exceeds that variability, and whether it survives the stress tests.

**Grading keywords:** evaluate on real samples with independent ground truth, not simulations, with the reason (0.75); fixed identical reference, matched and unmatched arms (0.5); stress tests for out-of-range composition, missing cell type, cross-platform reference (0.75); per-cell-type multi-metric reporting in linear space with RNA-versus-cell fractions stated (0.5); equal tuning budget, seeds, variability, explicit decision criterion (0.5).

</details>
