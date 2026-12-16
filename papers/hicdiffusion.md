# HiCDiffusion: Diffusion-Enhanced Prediction of Hi-C Maps from Sequence

**Paper:** Chiliński, M. & Plewczynski, D. "HiCDiffusion — diffusion-enhanced, transformer-based prediction of chromatin interactions from DNA sequences." *BMC Genomics* 25, 964 (2024). [doi:10.1186/s12864-024-10885-z](https://doi.org/10.1186/s12864-024-10885-z) · preprint bioRxiv 2024.02.01.578389 · [github.com/SFGLab/HiCDiffusion](https://github.com/SFGLab/HiCDiffusion)
**Lecture link:** L5 (3D genome). Compare [Akita](papers/akita.md), [Orca](papers/orca.md), [DeepC](papers/deepc.md) (all encoder–decoder, all blurry), and [C.Origami](papers/corigami.md), which it is benchmarked against despite receiving less input.
**Keywords:** diffusion model, denoising diffusion, generative model, residual prediction, encoder-decoder, transformer encoder, 2,097,152 bp input, blurring, Fréchet Inception Distance, FID, perceptual realism, sequence-only, personalised genomes, transfer learning, high-resolution Hi-C

**Recent (2025–26):** [AlphaFold 3 and Boltz-2](papers/alphafold3-boltz2.md) — the same diffusion trade-off in structure.


> **TL;DR.** Every encoder–decoder Hi-C predictor — Akita, Orca, DeepC, C.Origami — produces maps that score well on correlation but **look wrong**: they are smooth and blurred, because a model trained with a regression loss predicts the *conditional mean* of the target and the mean of many plausible sharp maps is a blurry one. HiCDiffusion keeps a conventional encoder–decoder but adds a **diffusion model that generates the residual**, guided by the encoder–decoder's latent representation. The result is a sharp, realistic-looking map at the same correlation, measured with a **generative** metric — **Fréchet Inception Distance** — rather than only with correlation.

> **🧭 EXAM USE.** This paper is the course's clearest example of **the loss function determining the output's character**. Be able to explain (1) *why regression losses blur*, which is a statement about conditional means and not about capacity; (2) what a diffusion model adds and why it predicts the **residual**; (3) why **FID** is the metric the claim requires and what FID does *not* tell you. It is also a good "is this improvement real?" discussion case.

---

## 0. The paper section by section

| Paper section | What it does | Covered in |
|---|---|---|
| **Abstract / Introduction** | Most sequence-to-Hi-C models share an encoder–decoder design: a 1D sequence is convolved, encoded to a latent representation, then decoded by 2D convolutions into the contact matrix. They obtain high correlations yet produce **artificial, blurred** matrices. The paper's envisioned use case is an *in silico* workflow on **personalised** genomes — variant calling from DNA-seq, mapping to the reference, then predicting structure | §1 |
| **Results 1 — architecture** | An encoder–decoder (residual convolutions + transformer encoders, pre-trained by transfer learning) whose latent representation **guides** a diffusion model that predicts the residual matrix | §2–§3 |
| **Results 2 — three-way comparison** | Full HiCDiffusion vs. the encoder–decoder alone vs. C.Origami, shown as example output maps — the ablation that isolates what diffusion contributes | §4 |
| **Results 3 — metrics** | Correlation comparable to existing models, with the improvement located in **FID** | §4 |
| **Discussion** | Sharper maps better resemble experimental data; sequence-only input is a deliberate choice for personal-genome applications | §5 |

**How the Results work as an argument.** The chain is: (1) existing models blur, which is a *qualitative* defect invisible to the metric everyone reports; (2) therefore a metric sensitive to it is needed, which is FID; (3) a generative component fixes the defect under that metric; (4) the three-way comparison establishes that the fix comes from the diffusion module rather than from the encoder–decoder. The vulnerability is step (3) → "is a sharper map a *better* map?" — correlation does not improve, so the entire claim rests on FID being the right thing to optimise, which is a question an exam answer should raise rather than assume.

---

## 1. Why encoder–decoder models blur (Introduction)

This is the conceptual core and is worth getting exactly right, because it is a property of the **objective**, not of the architecture or of insufficient capacity.

🧮 **The argument.** A model trained with a squared-error (or similar regression) loss converges to the **conditional mean** of the target given the input: $\hat{y}(x) = \mathbb{E}[y \mid x]$. Now consider what that means for a contact map. Given one sequence, there are many plausible maps consistent with it — the measurement itself is noisy, loop positions vary by a bin or two between replicates, and the model is genuinely uncertain about fine detail. The squared-error-optimal prediction is the **average over all of them**, and averaging a set of sharp maps whose features sit at slightly different positions produces a map whose features are **smeared across all those positions**. Blur is therefore not a failure to fit; it is the correct answer to the question the loss asked.

⚖️ **Why this matters beyond aesthetics.**

| Consequence | Why |
|---|---|
| Fine structure is unrecoverable | Individual loops, corner dots and sharp boundaries are precisely the features that averaging destroys, and they are what a user reads off the map |
| Correlation does not notice | A blurred map retains the large-scale pattern, so Pearson correlation — especially computed over a whole matrix dominated by near-diagonal entries — stays high while the readable detail is gone |
| Downstream analysis inherits it | Loop calling and boundary detection applied to a blurred predicted map will find fewer, fuzzier features than the same tools applied to a real one, so comparisons between predicted and measured maps are not like for like |

This is the same structural problem as MAGIC's oversmoothing in single-cell data, and the same reason Borzoi separates a **shape** term from a **count** term in its loss: when a regression objective averages, something other than the mean must be modelled.

---

## 2. Inputs → outputs

| | Content |
|---|---|
| **Input** | One-hot DNA, **2,097,152 bp** (2 Mb) — **sequence only**, no accessibility and no CTCF ChIP-seq |
| **Stage 1** | Encoder–decoder: residual convolutions + **transformer encoders**, pre-trained by transfer learning; produces a first-pass contact map and a latent representation |
| **Stage 2** | A **diffusion model** that predicts the **residual** Hi-C matrix, *guided* by the encoder–decoder's latent representation |
| **Output** | Encoder–decoder prediction + generated residual = a sharp, high-resolution contact map |
| **Inference** | Two checkpoints are loaded (`hicdiffusion_model.ckpt` and `encoder_decoder_model.ckpt`) and run on a 2 Mb sequence |

🧮 **Why predict the residual rather than the map itself.** Two reasons. First, the easy part of the problem — the distance-decay structure and the large-scale domain pattern — is already solved by the encoder–decoder, and a diffusion model asked to generate the whole map from scratch would have to rediscover it, spending capacity and sampling steps on what is already known. Restricting the generative model to the **difference** concentrates it on exactly the high-frequency detail that regression cannot produce. Second, it keeps the correlation-level accuracy of the deterministic model: the mean behaviour is anchored by stage 1, so the diffusion stage adds sharpness without being free to move the map somewhere else entirely. This is the same decomposition logic as separating shape from total in Borzoi's loss, or as Akita predicting observed-over-expected so the model need not relearn polymer physics — **let a cheap component handle the predictable part, and spend the expensive component on the residual**.

⚖️ **Why the guidance is necessary.** An unguided diffusion model would generate *a* realistic Hi-C map, not *this sequence's* map. Conditioning on the encoder–decoder's latent representation is what ties the generated detail to the input sequence; without it the output would be realistic and irrelevant, which is the generic failure mode of generative models used for prediction.

---

## 3. FID — and why the metric is the argument

**Fréchet Inception Distance** compares the *distributions* of real and generated outputs — rather than matching each prediction to its target — by embedding both sets in a feature space and comparing the two distributions' means and covariances, assuming them Gaussian in that space. A low FID means the generated maps are, as a population, statistically indistinguishable from real maps.

⚖️ **Why FID is the metric this claim requires.** Correlation asks "is each prediction close to its own target?", which a blurred map can satisfy. FID asks "do these outputs look like real Hi-C?", which a blurred map cannot, because real maps contain sharp features and blurred ones do not — the distributions differ in exactly the respect that correlation ignores. Choosing a metric sensitive to the defect being fixed is legitimate and necessary; it is also, unavoidably, **choosing the metric on which your method wins**, which is the thing to flag.

⚠️ **What FID does not tell you.**

| Limitation | Consequence |
|---|---|
| It is a **distributional**, not a per-example, measure | A model could produce realistic maps that are each assigned to the wrong locus and still score well; FID must be read alongside per-example correlation, which the paper does report |
| It rewards realism, not correctness | Sharp features in the *wrong places* improve FID relative to blur, because they make the output distribution look right |
| The feature space is borrowed | FID was designed for natural images with an Inception network; what its features mean for contact matrices is not established, so absolute values are hard to interpret and are comparable only within a study |
| Independent evaluation found intermediate FID | A 2026 benchmark of chromatin-contact predictors reports HiCDiffusion at an FID of around 10, describing its performance as intermediate and attributing it to the generative process — so the improvement is real but not dominant |

🧮 **The question an exam answer should put.** Is a sharper map a *better* map? If the extra detail is accurate, yes, and downstream loop calling becomes comparable to that on real data. If it is plausible but invented, the map is **more convincing and no more correct**, which is worse than an honestly blurry one because it invites over-interpretation. Distinguishing these requires evaluating the *called features* — do loops called from the generated map match loops called from the measured map, by position, better than those called from the blurred one? — rather than evaluating realism. That experiment is the one the paper's design most clearly calls for.

---

## 4. Evaluation

- **Three-way comparison** of example outputs: full HiCDiffusion, the encoder–decoder alone, and **C.Origami** — the last receiving sequence *plus* bulk ATAC and CTCF ChIP-seq, so HiCDiffusion is being compared against a model with strictly more information.
- Correlation metrics comparable to existing models; the claimed gain is in **FID**.
- An independent benchmark of deep-learning tools for chromatin-contact prediction reports that HiCDiffusion, despite using only DNA sequence, **generalised well, with stable correlations above 0.8** across datasets, and notes that it was excluded from part of that comparison *because* it relies solely on DNA sequence.

⚖️ **The sequence-only choice is deliberate, and it is about personalised genomes.** The paper's framing is an end-to-end in silico workflow: sequence an individual, call variants, map them onto the reference, and predict that individual's chromatin structure. That pipeline requires a model needing nothing but sequence, since no individual has their own ATAC or CTCF ChIP-seq. The honest counterpoint, from the personal-genome literature, is that this is the regime in which sequence-to-function models are known to be weakest — the variants distinguishing individuals are sparse and small in effect, and easily lost against the much stronger reference signal the model is trained to reproduce — so the motivating application is also the hardest one, and the paper does not demonstrate it.

---

## 5. Limitations

- **Sequence-only**, so the usual consequence: the sequence is identical in every cell type, and the model cannot predict a cell type it was not trained on.
- **FID is the metric on which the gain is claimed**, and FID rewards realism rather than correctness (§3).
- **Sharper is not demonstrably more accurate**: correlation is comparable, not improved, so the extra detail's accuracy is untested at the level of called loops and boundaries.
- Diffusion inference requires **many denoising steps**, so it is substantially slower than a single forward pass — a real cost for genome-wide application or for in silico mutagenesis, which needs thousands of predictions.
- **Stochastic output**: repeated runs give different maps, so any downstream analysis must either fix the seed or aggregate over samples, and the variability itself should be reported.
- Trained on **population-average** Hi-C, so no single-cell or many-body statements.
- The motivating **personal-genome** application is not demonstrated, and is the regime where this model class is weakest.
- A preprint-to-journal path means architecture details should be checked in the BMC Genomics version before quoting.

---

## 6. Exam-style questions

**Q1.** Why do encoder–decoder Hi-C predictors produce blurred maps?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Because of the loss function rather than the architecture or any shortage of capacity. A model trained with a squared-error or similar regression objective converges to the conditional mean of the target given the input, and for a given sequence there are many plausible contact maps consistent with it: the measurement is noisy, loop positions shift by a bin or two between replicates, and the model is genuinely uncertain about fine detail. The squared-error-optimal prediction is the average over all those plausible maps, and averaging sharp features that sit at slightly different positions smears them across all of those positions, which is what blur is. Blur is therefore the correct answer to the question the loss asked, not a failure to fit it, which is why adding parameters or training longer does not remove it; removing it requires changing what is being optimised, either by modelling the distribution rather than its mean, as a diffusion model does, or by decomposing the objective so that shape is handled separately from magnitude, as Borzoi does.

**Grading keywords:** regression losses converge to the conditional mean (0.75); many plausible maps per sequence, from noise, positional jitter and genuine uncertainty (0.75); averaging smears features, so blur is the loss-optimal answer, not a fitting failure (0.75); fixing it requires changing the objective, by modelling the distribution or decomposing shape from magnitude (0.5).

</details>

**Q2.** Why does the diffusion model predict the residual rather than the whole map?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** There are two reasons, one about efficiency and one about safety. The easy part of the problem, namely the distance-decay structure and the large-scale domain pattern, is already solved well by the deterministic encoder–decoder, so a diffusion model asked to generate the entire map from scratch would have to rediscover it and would spend its capacity and its sampling steps on structure that is already known; restricting the generative component to the difference concentrates it on exactly the high-frequency detail that a regression loss cannot produce. Second, anchoring the mean behaviour in stage one preserves the correlation-level accuracy of the deterministic model, since the diffusion stage can only add detail rather than being free to relocate the map entirely, which matters because a generative model unconstrained in that way would produce realistic output that need not correspond to the input. The design is an instance of a pattern that recurs through the course, namely letting a cheap component handle the predictable part and spending the expensive component on the residual, as when Akita predicts observed over expected so that polymer physics need not be relearned.

**Grading keywords:** the encoder-decoder already solves distance decay and large-scale structure, so generating from scratch wastes capacity and steps (0.75); residual focuses the generative model on high-frequency detail regression cannot give (0.5); anchoring the mean preserves correlation and prevents the generator relocating the map (0.75); the general cheap-part/expensive-residual pattern, as in Akita's target (0.25).

</details>

**Q3.** What is FID, why is it the right metric here, and what does it not tell you?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The Fréchet Inception Distance compares the distributions of real and generated outputs rather than matching each prediction to its own target: both sets are embedded in a feature space and the two distributions' means and covariances are compared under a Gaussian assumption, so a low value means the generated maps are as a population statistically indistinguishable from real ones. It is the right metric for this claim because correlation asks whether each prediction is close to its target, which a blurred map can satisfy, whereas FID asks whether the outputs look like real Hi-C, which a blurred map cannot, since real maps contain sharp features and blurred ones do not; the distributions differ in precisely the respect correlation ignores. What it does not tell you is correctness: because it is distributional rather than per-example, a model producing realistic maps assigned to the wrong loci could score well, so FID must be read alongside per-example correlation; because it rewards realism, sharp features in the wrong places improve it relative to blur; and because the feature space was designed for natural images, what its features mean for contact matrices is unestablished, so absolute values are comparable only within a study. An independent benchmark places HiCDiffusion at an FID of around ten and calls its performance intermediate, so the gain is real but not dominant.

**Grading keywords:** distributional comparison via embedded means and covariances under a Gaussian assumption (0.75); correlation tolerates blur while FID does not, which is why the metric fits the claim (0.75); distributional not per-example, rewards realism over correctness, borrowed feature space (0.75); the independent benchmark's intermediate FID around 10 (0.25).

</details>

**Q4.** Is a sharper map a better map? Argue both sides.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** In favour: the features that blur destroys — individual loops, corner dots, sharp boundaries — are exactly the features a user reads off a contact map, so a model that cannot produce them cannot support the analyses people actually perform, and loop calling or boundary detection applied to a blurred predicted map will recover fewer and fuzzier features than the same tools applied to a real map, meaning predicted and measured maps are not comparable like for like. If the restored detail is accurate, sharpening therefore restores the map's usability. Against: correlation does not improve, so the accuracy of that detail is untested, and if the features are plausible but invented the map is more convincing without being more correct, which is worse than an honestly blurry one because it invites over-interpretation and because a confident artefact is harder to detect than an obvious smear. The resolution is empirical and specific: the right test is not realism but whether the features *called* from the generated map match those called from the measured map by position, better than features called from the blurred map do, and whether that holds across random seeds given that diffusion output is stochastic. Until that is shown, the honest statement is that HiCDiffusion produces maps that resemble experimental ones more closely, not that it predicts chromatin architecture more accurately.

**Grading keywords:** for: blur destroys the readable features, making predicted and measured maps incomparable for loop and boundary calling (0.75); against: correlation unchanged, so detail may be invented, and a convincing artefact invites over-interpretation (0.75); resolution, compare called features by position against measured maps, across seeds (0.75); the honest formulation of the claim (0.5).

</details>

**Q5.** Why is sequence-only input a deliberate choice here, and what is the counterpoint?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The paper's framing is an end-to-end in silico workflow on personalised genomes: sequence an individual, call their variants, map them onto the reference, and predict that individual's chromatin structure. That pipeline can only use a model requiring nothing but sequence, because no individual has their own ATAC-seq or CTCF ChIP-seq, so accepting the loss of cell-type specificity is the price of the intended application rather than an oversight — and it is why HiCDiffusion is compared against C.Origami despite C.Origami receiving strictly more information. The counterpoint is that personal-genome prediction is precisely the regime in which sequence-to-function models are documented to be weakest: the variants distinguishing one individual from the reference are sparse and individually small in effect, and are easily lost against the much stronger reference signal the model was trained to reproduce, which is why benchmarks of personal expression prediction find even the strongest current models far below genotype-based baselines. So the motivating application is also the hardest one, and the paper demonstrates the model on reference sequence rather than on personal genomes, which leaves the central motivation untested.

**Grading keywords:** the personal-genome workflow requires sequence-only input since individuals lack their own ATAC or ChIP (0.75); hence the loss of cell-type specificity is a deliberate price, and the C.Origami comparison is against more information (0.5); counterpoint, personal-genome prediction is the documented weak spot, with sparse small-effect variants against a strong reference signal (0.75); the motivating application is not demonstrated (0.5).

</details>

**Q6.** What practical costs does diffusion introduce?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The first is speed: generating a sample requires many sequential denoising steps rather than a single forward pass, so inference is substantially slower than for a deterministic model. That cost falls hardest on exactly the applications that make these models valuable, since in silico mutagenesis requires thousands of predictions to sweep a locus, a genome-wide screen of the C.Origami kind requires one prediction per deleted element, and both become orders of magnitude more expensive when each prediction is a sampling procedure. The second is stochasticity: repeated runs on the same input produce different maps, so a downstream analysis must either fix a seed, which hides the variability, or aggregate over several samples, which partly reintroduces the averaging that caused blur in the first place and which must be done carefully if sharpness is to be preserved. The variability should in any case be reported, because a feature appearing in one sample and not another is not a prediction. A third, more subtle cost is that comparing two predictions — reference against variant, which is how variant effects are scored — becomes a comparison between two stochastic draws, so the difference between them conflates the variant's effect with sampling noise, and a meaningful effect size requires averaging over samples for each allele.

**Grading keywords:** many sequential denoising steps make inference much slower than one forward pass (0.75); the cost falls on mutagenesis and genome-wide screens needing thousands of predictions (0.75); stochastic output forces seed-fixing or aggregation, the latter partly reintroducing blur, and variability must be reported (0.75); variant scoring compares two stochastic draws, conflating effect with sampling noise (0.5).

</details>

**Q7.** How does the three-way comparison function as an ablation?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Showing the full HiCDiffusion, the encoder–decoder alone and C.Origami side by side separates two different questions. Comparing the full model against its own encoder–decoder holds the architecture, the training data and the input fixed and varies only the presence of the diffusion module, so any difference in sharpness is attributable to that module and not to the convolutional or transformer components beneath it; this is the controlled comparison the paper's claim requires, and it follows the same one-component-at-a-time principle that ASAP applied to input stems and that Cerberus applied to long-range blocks. Comparing against C.Origami answers a different and weaker question, namely how the sequence-only model stands against an established model receiving additional cell-type tracks, which is informative about practical competitiveness but confounds the architecture, the input and the training data all at once. An exam answer should add what the comparison as presented does not establish: example output maps demonstrate the qualitative difference but are not a quantitative ablation, so the appropriate strengthening is to report FID and correlation for all three arms over the full test set, with variability across seeds, rather than illustrating the effect on selected loci.

**Grading keywords:** full-versus-encoder-decoder holds everything fixed except the diffusion module, attributing sharpness to it (0.75); it is the one-component-at-a-time principle, as in ASAP and Cerberus (0.5); the C.Origami comparison is confounded across architecture, input and data, so it speaks only to practical competitiveness (0.75); example maps are illustrative, not quantitative, so report metrics for all arms with seed variability (0.5).

</details>

**Q8.** Relate the blur problem to MAGIC and to Borzoi's loss.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** All three concern what happens when an averaging operation is applied to data whose value lies in its fine structure. MAGIC replaces each cell's expression with a diffusion-weighted average over its manifold neighbourhood, which recovers gene-gene relationships but oversmooths: rare populations are averaged into their neighbours and disappear, and the variance reduction is what makes downstream statistical testing invalid. HiCDiffusion's blur arises from a different mechanism with the same character, since a regression loss makes the model output the conditional mean over the plausible maps for a sequence, so sharp features are smeared across the positions they might have occupied; in both cases the averaging is not a bug in the implementation but the defined behaviour of the procedure, and in both cases the features destroyed are the ones a user most wants. Borzoi shows the constructive response: rather than accept a single regression objective, it splits the loss into a Poisson term on the summed coverage and a multinomial term on the shape of the profile, weighting the shape term more heavily, so that getting the distribution of signal right is rewarded separately from getting its total right. The general lesson for an exam is that when the quantity of interest is the fine structure of a prediction, a loss that scores only agreement with the mean will produce a model that gets the mean right and the structure wrong, and the remedy is either to decompose the objective or to model the distribution rather than its expectation.

**Grading keywords:** MAGIC's neighbourhood averaging oversmooths, erasing rare populations and invalidating inference (0.75); HiCDiffusion's blur is the conditional mean over plausible maps, same character by a different mechanism, and in both the averaging is defined behaviour (0.75); Borzoi decomposes into Poisson count plus multinomial shape, weighting shape (0.75); the general lesson about losses that score only the mean (0.5).

</details>

**Q9.** Design the experiment that would show the generated detail is accurate rather than merely plausible.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The claim to test is that the restored high-frequency structure corresponds to real structure, so the evaluation must score the features themselves rather than the realism of the image. I would run the same loop caller and the same boundary caller on three sets of maps over held-out chromosomes — the measured map, the blurred encoder-decoder prediction and the HiCDiffusion prediction — and compare the called feature sets by position, reporting precision and recall of called loops and the displacement distribution of called boundaries relative to the measured ones; a genuine improvement appears as calls that match the measured positions better, whereas invented detail appears as more calls with no better positional agreement, which is the discriminating signature. Because the output is stochastic, every quantity must be computed over several samples per locus and the between-sample variability reported, with features that appear in only some samples identified as unreliable rather than averaged into the result. I would add a negative control by generating maps conditioned on a shuffled or unrelated latent representation, which establishes how much apparently realistic detail the diffusion module manufactures independently of the input, and a positive control on deeply sequenced replicate experiments, which bounds how much agreement is achievable given measurement noise. For the variant application specifically I would check that a predicted change survives sampling, by scoring reference and alternative alleles over many samples each and asking whether the difference exceeds the sampling variability. Finally, since the paper's motivation is personal genomes, the decisive test would be whether predicted individual-specific differences match measured Hi-C in the same individuals, which is the claim the design implies and the one no result currently supports.

**Grading keywords:** run the same callers on measured, blurred and generated maps and compare called features by position with precision, recall and displacement (0.75); the discriminating signature, more calls without better positional agreement means invention (0.5); stochasticity requires multi-sample aggregation with variability and unreliable-feature flagging (0.75); shuffled-latent negative control and replicate-experiment positive control (0.75); variant differences must exceed sampling noise; the personal-genome test the motivation implies (0.5).

</details>
