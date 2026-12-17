# STORIES: Cell-Fate Landscapes from Spatial Transcriptomics with Fused Gromov-Wasserstein

**Paper:** Huizing, G.-J., Peyré, G. & Cantini, L. "Learning cell fate landscapes from spatial transcriptomics using Fused Gromov-Wasserstein." *Nature Methods* (2025). [doi:10.1038/s41592-025-02855-4](https://doi.org/10.1038/s41592-025-02855-4) · preprint [bioRxiv 2024.07.26.605241](https://doi.org/10.1101/2024.07.26.605241) · code: [cantinilab/stories](https://github.com/cantinilab/stories) (`pip install stories-jax`)
**Lecture link:** **L10 (spatial) — the after-lecture paper, graded.** The optimal-transport thread of L10 continues from [scDOT](papers/scdot.md); for the non-spatial ancestors see [Waddington-OT and moscot](papers/waddington-ot.md) and PRESCIENT, and for trajectory inference generally [RNA velocity](papers/rna-velocity.md), [GeneTrajectory](papers/genetrajectory.md), [Benchmarking trajectory inference](papers/trajectory-benchmark.md). For the spatial-domain thread see [SpaGCN](papers/spagcn.md).
**⚠️ Version note.** The published *Nature Methods* article is paywalled; the detail on this page is verified against **bioRxiv v1**. The **zebrafish adaxial-cell analysis asked about in the lecture questionnaire is not in v1** and was added for publication, so treat the figure numbers for that analysis as unverified here and read them off the published PDF. Everything else below — the model, the loss, the training protocol, the datasets, the metrics — is from v1 and should be checked against the published Methods before being quoted verbatim.
**Keywords:** STORIES, spatial transcriptomics, trajectory inference, cell fate, differentiation potential, Wasserstein gradient flow, continuity equation, optimal transport, Sinkhorn divergence, Gromov-Wasserstein, fused Gromov-Wasserstein, alpha, entropic regularisation, debiasing, teacher forcing, forward Euler, Stereo-seq, axolotl, zebrafish, mouse organogenesis, PRESCIENT, CellRank, Isomap, gene trends, TRRUST, spatial coherence, gene expression prediction score

> **TL;DR.** Potential-based trajectory methods (Hashimoto, PRESCIENT, Bunne) learn a scalar **potential** $J_\theta(x)$ over gene expression whose negative gradient pushes cells downhill through differentiation, fitted by matching predicted and observed snapshots with optimal transport. STORIES keeps that model and changes the **loss**: instead of matching only expression, it matches expression *and tissue geometry* with a **fused Gromov-Wasserstein** divergence — a linear Sinkhorn term on gene expression plus a quadratic Gromov-Wasserstein term on spatial coordinates, mixed by a weight $\alpha$. Spatial information therefore enters only through the objective. The potential itself still takes **gene expression alone**, which is what lets STORIES do what earlier spatial-OT methods could not: predict future states of *new* cells.

> **🧭 EXAM USE.** The questionnaire asks three things and this page is organised around them: (1) **where spatial information enters** and the consequence for two identically-expressing cells in different places — §3; (2) the **two metrics**, which methods each is applied to, why the setup favours STORIES and which baseline is missing — §6; (3) the **zebrafish adaxial-cell claim** and whether the evidence is quantitative and fair — §7.

---

## 1. The problem

Spatial transcriptomics with several time points (Stereo-seq atlases of development and regeneration) contains the information needed to say how cells differentiate *and where*. But the assays are destructive: a cell measured at $t_k$ is gone, so there are no trajectories, only **snapshots** — unmatched point clouds at successive times. Recovering dynamics from snapshots is exactly what optimal transport was brought into genomics for.

The potential-based family models differentiation as a **Wasserstein gradient flow** of an energy $F(\mu)=\int J \,d\mu$: the population $\mu_t$ evolves by the continuity equation driven by $-\nabla J_\theta$. Learn $J_\theta$ and you get a landscape — Waddington's, literally — whose height is a differentiation potential and whose gradient is a velocity.

The gap STORIES fills: existing potential methods ignore space, and existing spatial-OT methods align or map but cannot **predict** a future state for a cell they have not seen.

---

## 2. Inputs → outputs

| | Object | Shape / detail |
|---|---|---|
| **In** | Slices at times $t_1<\dots<t_K$ | Each slice: cells with expression $x_i \in \mathbb{R}^d$, 2-D coordinates $r_i \in \mathbb{R}^2$, weights $a_i$ summing to 1 |
| **Preproc** | QC and normalisation | Drop cells with < 200 genes and the top 0.1% by gene count; drop genes in < 3 cells; **Pearson residuals** (Scanpy); top 10,000 HVGs, selected per batch then merged; PCA to 50; **Harmony** on the PCs |
| **Preproc** | Linear OT term | $d=20$ Harmony-corrected PCs, normalised so the linear and quadratic terms are comparable |
| **Preproc** | Spatial term | Coordinates centred and scaled to unit variance **per slice** |
| **Out** | Potential $J_\theta : \mathbb{R}^d \to \mathbb{R}$ | MLP, 2 hidden layers × 128 units, **GeLU**, no bias in the output layer (only $\nabla J$ matters) |
| **Out** | Velocity | $-\nabla J_\theta(x)$ |
| **Out** | Downstream | Isomap 2-D potential landscape, CellRank transition matrices, gene trends along the potential, TF enrichment (TRRUST) |

**Why GeLU and not ReLU:** the model is trained through $\nabla J_\theta$, so the *derivative* of the activation appears in the forward pass. ReLU's derivative is a discontinuous step, which makes the velocity field piecewise constant and the optimisation badly behaved; GeLU is smooth.

**Why no output bias:** adding a constant to $J$ leaves $\nabla J$ unchanged, so the bias is unidentifiable — the same kind of argument as scSurv's additive shift in $\beta$.

---

## 3. Where the spatial information enters — the key question

**It enters only through the loss, never through the model.**

$J_\theta$ takes gene expression and nothing else. The spatial coordinates appear in the **quadratic Gromov-Wasserstein term** of the training objective, which compares the *internal distance structure* of the predicted and observed point clouds. So the coordinates shape which potential is learned, and then disappear.

The direct consequence, and the answer the questionnaire wants: **two cells with identical gene expression at different locations in the tissue receive identical potential, identical velocity and identical predicted future state.** The model is a function of expression, so it cannot distinguish them. Space acts as a *training signal* — it biases the fitted potential towards dynamics that are consistent with the tissue's organisation, so that predicted descendants land in spatially plausible places on average — but it is not a *conditioning input*. A niche effect that acts on identical cells in different positions is outside the model class.

Two further points worth making:

- Because Gromov-Wasserstein compares distance matrices rather than coordinates, the spatial term is invariant to **rotation and translation** of a slice. This is necessary: slices are mounted independently and have no common frame.
- The authors state in the Discussion that the model **cannot predict future cell positions or migration**, and propose adding a spatial component to the energy as future work. That is the same limitation seen from the other side.

---

## 4. The loss

For each consecutive pair of time points, predict $\rho_k$ from the observed snapshot at $t_k$ and compare it with the observed $\mu_{k+1}$:

$$\mathcal{L}(\theta) \;=\; \sum_{k} \mathrm{FGW}_{\alpha,\varepsilon}\big(\rho_k,\ \mu_{k+1}\big)$$

The **fused Gromov-Wasserstein** divergence interpolates two terms with weight $\alpha \in [0,1)$:

- a **linear** term on gene expression, computed as a **debiased Sinkhorn divergence** (entropic OT, debiased so that it vanishes when the two distributions coincide);
- a **quadratic** Gromov-Wasserstein term on the spatial coordinates.

$\alpha = 0$ gives the pure Sinkhorn divergence — this is the **"linear method"**, the authors' re-implementation of the existing potential-based state of the art. $\alpha = 1$ would ignore gene expression entirely and is not usable. Entropic regularisation $\varepsilon = 0.01$ during training (OTT-JAX solvers). The loss is optimised on **minibatches**.

**Dynamics.** One **forward Euler** step per interval, $x_{t+\tau} = x_t - \tau\,\nabla J_\theta(x_t)$ with $\tau = t_{k+1}-t_k$, under **teacher forcing**: every step starts from the *observed* snapshot at $t_k$, not from the model's own previous prediction. Spatial coordinates are never moved. These three choices — single step, teacher forcing, forward over backward Euler — were selected on **validation loss on the zebrafish atlas** against the choices made by the earlier methods (Supplementary Fig. 1): multiple steps did not help, teacher forcing did, forward Euler beat backward Euler.

**Optional growth weighting.** Cell weights $a_i$ can come from proliferation and apoptosis scores, following moscot. Uniform weights were used in the benchmark, because the required gene sets were unavailable for zebrafish and axolotl; growth weights were used in the biological analyses.

---

## 5. Training protocol

- Per time point: **75% train / 25% validation**.
- Each iteration samples **1,000 cells per time point** without replacement; one iteration in four is a validation step.
- **AdamW** ($\beta_1=0.9$, $\beta_2=0.999$, $\epsilon=10^{-8}$, weight decay $10^{-4}$), cosine learning-rate schedule from $10^{-2}$ over 10,000 decay steps.
- At most 15,000 iterations; **early stopping** after 150 iterations without validation improvement; the lowest-validation-loss weights are kept.
- **Ten seeds** in the benchmark; one fixed seed for the biological analyses.

---

## 6. Metrics and benchmark — the second questionnaire question

Both metrics are read off the **same** fused Gromov-Wasserstein transport plan $P$ between the predicted and the observed snapshot, evaluated with $\alpha = 10^{-3}$ and $\varepsilon = 10^{-3}$:

| Metric | What it is | What it measures |
|---|---|---|
| **Gene expression prediction score** | the **linear** term $L(P)$ of the plan | whether predicted cells have the right transcriptomes |
| **Spatial coherence score** | the **quadratic** term $Q(P)$ of the same plan | whether the predicted cells are matched to observed cells that are spatially consistent |

**Applied to:** STORIES at seven values of $\alpha$ ($10^{-5}$, $10^{-4}$, $10^{-3}$, $5\times10^{-3}$, $10^{-2}$, $10^{-1}$) plus $\alpha = 0$, which *is* the linear method; on three atlases; on an **early** test set (held-out time points inside the training range) and a **late** test set (beyond it); with ten seeds.

**Datasets** (all Stereo-seq): mouse organogenesis (MOSTA, E9.5–E15.5 training, ~794,000 cells), zebrafish (ZESTA, 3.3–18 hpf training, ~17,900 cells), axolotl brain regeneration (ARTISTA, 2–20 DPI training, ~22,100 cells in the benchmark).

**Results:** STORIES ($\alpha = 5\times10^{-3}$) beats the linear method on **spatial coherence on every dataset and both test sets**, but on **gene expression prediction only on the mouse and zebrafish early test sets**. Smaller $\alpha$ is better for expression, larger $\alpha$ better for spatial coherence; $5\times10^{-3}$ is offered as the compromise. Qualitatively (transport-plan pushforwards), STORIES maps axolotl IMN → NptxEX and rIPC2 → dpEX where the linear method maps rIPC2 → microglia, and maps zebrafish optic vesicle to cells around the eye and polster to head cells where the linear method sends polster to tail cells.

### Why the setup favours STORIES, and the missing baseline

This is where the marks are:

1. **The metrics are the two terms of the training loss.** STORIES trains on a weighted sum of exactly $L$ and $Q$; the linear method trains on $L$ alone. That the method which optimises $Q$ scores better on $Q$ is close to tautological, and it is the clearest possible example of a metric aligned with a method's inductive bias. The honest reading is the mirror image: the interesting result is that adding the spatial term does *not* destroy the expression score, and sometimes improves it.
2. **The only comparator is the authors' own re-implementation.** The "linear method" is STORIES with $\alpha=0$ — same architecture, same optimiser, same preprocessing, same single-step teacher-forced forward Euler. It is a clean ablation, which is a genuine strength, but it is not PRESCIENT, moscot or any published implementation, so no published method is actually run.
3. **The design choices were tuned on one of the evaluation datasets.** Steps, teacher forcing and the integrator were chosen by validation loss on the zebrafish atlas, which then appears in the benchmark.
4. **$\alpha$ is chosen after seeing the trade-off curve**, and a single compromise value is then reported as the method.
5. **Evaluation is at the distribution level.** Both scores compare point clouds; neither checks per-cell correctness, which a transport plan cannot establish without ground-truth lineage.

**The missing baseline is a non-dynamical one.** Nothing establishes what either score looks like for a model that predicts no change at all — the identity map, $\rho_k = \mu_k$ — or for a nearest-neighbour or random-matching plan. Developmental snapshots a few hours apart overlap heavily, so "predict that nothing moves" can score well on both terms, and without it the reader cannot tell how much of either score reflects learned dynamics. A second obvious omission is a method that *does* use coordinates as model input, which would separate "space helps as a training signal" from "space helps at all". Published spatial-OT or trajectory methods (moscot, PRESCIENT as released, a CellRank/RNA-velocity pipeline) are the third gap.

---

## 7. Biological analyses

**Axolotl brain regeneration** (6 slices, ~5,900 cells, $\alpha=10^{-3}$). The potential orders progenitors (wntEGC, reaEGC — high), intermediates (rIPC1, rIPC2, IMN — medium) and mature neurons (NptxEX, dpEX, mpEX — low). CellRank transitions on the potential recover the three published trajectories (wntEGC→mpEX; reaEGC→rIPC2→dpEX; reaEGC→rIPC1→IMN→NptxEX) **without** manually isolating regions or setting start points, which is the methodological claim. Vim falls and Nptx1 rises along the trajectory; early genes Hes5, Cdc25b; late genes Map1a, L1cam; Nsg2 proposed as a candidate; top TRRUST TFs CTNNB1, SP1, MYC, SOX6, MYCN, REST.

**Mouse gliogenesis** (3 slices, 4,581 cells, $\alpha=10^{-3}$). The potential separates radial glial cells from neuroblasts and glioblasts, and the branching is recovered **without** setting RGC as the root, where the original study used Monocle 3 with a manual start. Mki67 falls, Aldh1l1 rises; early Gmnn, Rrm2, Hmgb2, Tuba1b; late Glul; Glis3 increases; top TFs SOX4, NOTCH2, MYC, MYCN, MAX.

**Zebrafish adaxial cells** — *in the published version only.* Adaxial cells are the slow-muscle precursors of the zebrafish embryo: a bilateral column of cells flanking the notochord that becomes the **slow/red muscle fibres**, migrating radially outward to the lateral surface of the myotome. The claim to check in the published PDF is that STORIES assigns these cells a trajectory towards slow-muscle identity where PRESCIENT does not. When you read it, apply the standard checks: is the comparison a **figure panel** (a UMAP or a transport-plan pushforward coloured by cell type) or a **number** with a spread over seeds; was PRESCIENT run as published or as the $\alpha=0$ re-implementation; and were both methods given the same preprocessing, the same cells and the same number of tuning decisions. On the evidence available in v1 the comparisons of this kind are **qualitative panels on a single seed**, which supports a claim of the form "the trajectories look more plausible" but not "method A is more accurate than method B", and a fair version would need a quantitative score against an annotation held out from both methods, over seeds.

---

## 8. Limitations

**Stated by the authors**

- A potential energy cannot represent gene regulatory networks, cell–cell communication, or oscillations within a cell state; interaction energies are proposed as a future extension.
- The potential acts on expression only, so **cell positions and migration cannot be predicted** (§3).
- Low-resolution spot data (Visium) would need deconvolution first; imaging-based data (MERFISH) are proposed but untested.
- Separate network weights are needed per dataset; growth-rate gene sets were unavailable for zebrafish and axolotl.

**Worth adding yourself**

- The evaluation metrics are the training loss terms (§6).
- One Euler step per interval means the model never represents the *path* between snapshots, only the endpoints; with teacher forcing it never sees its own errors, so the train/test regime differs from any multi-step use.
- Minibatch OT is a biased estimator of the full OT cost, and the bias depends on batch size; 1,000 cells per time point is small relative to 794,000 mouse cells.
- The whole pipeline sits on top of HVG selection, PCA to 50 dimensions and **Harmony**, so the "cell state" the potential is defined over is whatever that pipeline produced, and over-correction across time points would be invisible to the model.
- The biological conclusions rest on a single seed, and the validation that the trajectories are right is concordance with the original papers' annotations.

---

## 9. Cheat sheet

| | |
|---|---|
| **Task** | Learn a differentiation potential from time-course **spatial** transcriptomics, and predict future cell states |
| **Model** | $J_\theta:\mathbb{R}^{20}\to\mathbb{R}$, MLP 2×128, GeLU, no output bias; velocity $=-\nabla J_\theta$ |
| **Dynamics** | one **forward Euler** step, $x_{t+\tau}=x_t-\tau\nabla J_\theta(x_t)$, **teacher forcing**, coordinates never moved |
| **Loss** | $\sum_k \mathrm{FGW}_{\alpha,\varepsilon}(\rho_k,\mu_{k+1})$ = debiased Sinkhorn on expression $+$ GW on coordinates, weight $\alpha$; $\varepsilon=0.01$ |
| **$\alpha$** | 0 = linear method (= prior state of the art); default $5\times10^{-3}$; 1 would ignore expression |
| **Where space enters** | **loss only** — the model never sees coordinates; GW is rotation/translation invariant |
| **Preproc** | ≥200 genes/cell, ≥3 cells/gene, Pearson residuals, 10k HVGs, PCA 50 → 20 PCs, Harmony; coordinates z-scored per slice |
| **Training** | 75/25 split, 1,000 cells/time point per iteration, AdamW + cosine from $10^{-2}$, ≤15,000 iters, early stop 150, 10 seeds |
| **Metrics** | linear term $L(P)$ = gene expression prediction; quadratic term $Q(P)$ = spatial coherence; both at $\alpha=\varepsilon=10^{-3}$ |
| **Data** | Stereo-seq: mouse MOSTA (~794k cells), zebrafish ZESTA (~17.9k), axolotl ARTISTA (~22.1k); early + late test sets |
| **Result** | wins spatial coherence everywhere; wins expression only on mouse and zebrafish **early** test sets |
| **Baseline** | its own $\alpha=0$ ablation; **no published method is run, and no identity/no-change baseline** |
| **Downstream** | Isomap landscape, CellRank, gene trends, TRRUST |

---

## 10. Exam-style questions

**Q1. Where spatial information enters (3 pts).** The potential $J_\theta(x)$ takes only gene expression as input, yet the authors call it "spatially informed". (a) Where does spatial information enter STORIES? (1.5 pts) (b) What does this imply for two cells with identical expression at different locations in the tissue? (1.5 pts)

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Spatial information enters only through the training objective, never through the model. The loss is a fused Gromov-Wasserstein divergence between the predicted and the observed snapshot, which is a weighted combination of a linear optimal-transport term computed on gene expression, implemented as a debiased Sinkhorn divergence, and a quadratic Gromov-Wasserstein term computed on the spatial coordinates, with the mixing weight $\alpha$; the quadratic term compares the internal distance structures of the two point clouds rather than their coordinates directly, which also makes it invariant to rotation and translation of a slice, as it must be, since slices are mounted independently and share no coordinate frame. The coordinates therefore influence which potential is selected during fitting, and then play no further role: at inference the network is evaluated on expression alone. The implication is that two cells with identical gene expression but different positions in the tissue are indistinguishable to the model. They receive the same potential, the same velocity $-\nabla J_\theta(x)$ and the same predicted future state. Spatial information acts as a training signal that biases the learned dynamics towards being consistent with the tissue's organisation on average, not as a conditioning variable, so any process in which the same transcriptional state has different fates in different niches lies outside the model class. This is also why the authors state in the Discussion that STORIES cannot predict future cell positions or migration, and propose adding a spatial component to the energy itself as future work: that extension would be exactly the step from "space in the loss" to "space in the model".

**Grading keywords:** loss only, fused Gromov-Wasserstein with linear expression term and quadratic coordinate term, weight $\alpha$ (1.0); GW compares distance structures, invariant to rotation and translation (0.5); identical expression gives identical potential, velocity and prediction (0.75); space is a training signal not a conditioning input, so niche-dependent fate is out of scope, consistent with the stated inability to predict position (0.75).

</details>

**Q2. The metrics (4 pts).** (a) Which metrics measure gene expression accuracy and spatial coherence, and how is each computed? (1.5 pts) (b) To which methods is each applied? (0.5 pts) (c) Why might this setup favour STORIES? (1 pt) (d) What simple baseline is missing? (1 pt)

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Both scores are read off the same fused Gromov-Wasserstein transport plan between the predicted and the observed snapshot, computed with a small mixing weight and a small entropic regularisation. The gene expression prediction score is the linear term of that plan, the transport cost accumulated on gene expression, and it measures whether the predicted cells have the right transcriptomes; the spatial coherence score is the quadratic Gromov-Wasserstein term of the same plan, computed on the coordinates, and it measures whether predicted cells are matched to observed cells whose spatial relationships are consistent. Both are reported as lower-is-better transport costs rather than on an interpretable absolute scale. They are applied to STORIES across a sweep of seven values of $\alpha$ and to the linear method, which is STORIES with $\alpha=0$ and is the authors' stand-in for the prior potential-based state of the art, on three Stereo-seq atlases, for an early test set inside the training time range and a late test set beyond it, with ten seeds. The setup favours STORIES because the two evaluation metrics are precisely the two terms of the loss that STORIES minimises, whereas the comparator minimises only the first of them; a method that optimises the quadratic term scoring better on the quadratic term is close to tautological, and it is a textbook case of a metric aligned with a method's inductive bias. Three further asymmetries point the same way: the only comparator is the authors' own re-implementation rather than any published method, so the published tools are never actually run; the design decisions about the number of integration steps, teacher forcing and the choice of integrator were made by validation loss on the zebrafish atlas, which then appears in the benchmark; and the reported value of $\alpha$ is chosen after inspecting the trade-off curve. The missing baseline is a non-dynamical one, in particular the identity map that predicts no change between consecutive time points, and alongside it a random or nearest-neighbour matching. Consecutive developmental snapshots overlap heavily, so predicting that nothing happens may score well on both terms, and without that reference point the reader cannot tell how much of either score reflects learned dynamics rather than the similarity of adjacent time points. A second useful missing comparator would be a model that takes coordinates as input, which would separate the claim that space helps as a training signal from the weaker claim that space helps at all.

**Grading keywords:** both are terms of the same FGW plan, linear = expression, quadratic = spatial coherence, lower is better, no absolute interpretation (1.5); applied to STORIES across the $\alpha$ sweep and to the $\alpha=0$ linear method, three atlases, early and late test sets, ten seeds (0.5); metrics are the loss terms, so the comparison is near-tautological on the spatial term (0.5); plus the comparator being the authors' own re-implementation, tuning on an evaluation dataset, and post-hoc $\alpha$ (0.5); missing identity / no-change baseline with the reason that adjacent snapshots overlap (0.75); or a coordinate-conditioned model as a second missing comparator (0.25).

</details>

**Q3. The zebrafish claim (3.5 pts).** (a) What do adaxial cells become? (1 pt) (b) Which evidence do the authors use to argue that STORIES captures this better than PRESCIENT, is that evidence quantitative, and is the comparison fair? (2.5 pts)

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Adaxial cells are the slow-muscle precursors of the zebrafish embryo. They form a bilateral column of cells directly flanking the notochord in the presomitic mesoderm and early somites, and they give rise to the slow, or red, muscle fibres, migrating radially outward through the myotome to form the superficial slow-muscle layer at the lateral surface, with a subset remaining as muscle pioneers at the horizontal myoseptum; their specification depends on Hedgehog signalling from the notochord, which is also why their fate is so tightly tied to their position. The authors' evidence for capturing this better than PRESCIENT is of the qualitative kind used throughout the paper: a figure showing where the predicted descendants of the adaxial population land, either as a transport-plan pushforward or as the trajectory on the potential landscape, coloured by cell-type annotation, with the competing method shown alongside producing a less plausible destination. That evidence is not quantitative. It is a visual comparison on a single seed, with no score, no spread across the ten seeds the benchmark otherwise uses, and no statistical comparison; what it can support is a claim of the form that the inferred trajectories are more biologically plausible, not a claim that one method is measurably more accurate than the other. On fairness, there are arguments both ways. In favour: the comparator shares the architecture, preprocessing, optimiser and integration scheme with STORIES and differs only in $\alpha$, so the comparison isolates the contribution of the spatial term cleanly, which is more than most benchmarks achieve, and the biological reference used to judge plausibility comes from the original atlas publication rather than from the authors. Against: the comparator is a re-implementation rather than PRESCIENT as released, so what is being compared is an ablation rather than a published method; the integration and teacher-forcing choices were selected on the zebrafish atlas itself, which is the very dataset at issue; the judgement of which destination is plausible is made by the authors after the fact and no criterion is fixed in advance; and a single seed hides the variability that the paper's own benchmark shows to exist. A fair version would score both methods against a held-out annotation of adaxial descendants, for example the fraction of predicted descendants annotated as slow muscle, with a mean and spread over the ten seeds and with the competing method run in its published form.

**Grading keywords:** adaxial cells are slow/red muscle precursors flanking the notochord, migrate outward through the myotome, Hedgehog-dependent (1.0); evidence is a figure panel showing predicted destinations with the comparator alongside (0.5); not quantitative: one seed, no score, no spread, supports plausibility not accuracy (0.75); fair because the ablation isolates $\alpha$ with everything else shared (0.25); unfair because it is a re-implementation not published PRESCIENT, choices tuned on this dataset, post-hoc plausibility judgement, single seed (0.75); concrete fairer experiment with a held-out annotation and seeds (0.25).

</details>

**Q4. The model and the dynamics (3 pts).** (a) Write the update rule and state what $\tau$ is. (1 pt) (b) What is teacher forcing here, and what does it buy and cost? (1 pt) (c) Why does the output layer have no bias, and why GeLU rather than ReLU? (1 pt)

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The update is a single forward Euler step of the gradient flow, $x_{t+\tau} = x_t - \tau\,\nabla J_\theta(x_t)$, where $\tau = t_{k+1} - t_k$ is the length of the interval between the two consecutive snapshots being matched, measured in the experiment's own time units such as hours post fertilisation or days post injury. The spatial coordinates are not updated at all. Teacher forcing means that each prediction starts from the observed snapshot at $t_k$ rather than from the model's own prediction of that snapshot; with one step per interval and teacher forcing, the model is only ever asked to make one-step-ahead predictions from real data. This buys stability and avoids compounding error across intervals, and the authors report that it improved validation loss over the alternative; what it costs is that the model never sees its own mistakes during training, so the training regime differs from any use in which predictions are iterated, and the model never has to represent the path between snapshots, only their endpoints. The output layer has no bias because only the gradient of $J_\theta$ enters the dynamics, so adding a constant to the potential changes nothing observable; the bias would be an unidentifiable parameter and omitting it removes a flat direction from the optimisation. GeLU is used instead of ReLU because the training signal passes through $\nabla J_\theta$, so the derivative of the activation function appears in the quantity being fitted; the derivative of a ReLU is a discontinuous step function, which makes the velocity field piecewise constant and its own derivatives ill-behaved, whereas GeLU is smooth and yields a smooth velocity field.

**Grading keywords:** $x_{t+\tau}=x_t-\tau\nabla J_\theta(x_t)$, $\tau$ = gap between consecutive time points, coordinates not moved (1.0); teacher forcing defined, buys stability and no compounding error, costs train/inference mismatch and no path modelling (1.0); no output bias because only $\nabla J$ matters, so the constant is unidentifiable (0.5); GeLU because the activation's derivative enters through $\nabla J$ and ReLU's is a discontinuous step (0.5).

</details>

**Q5. Loss design (3 pts).** (a) Write the loss and explain the role of $\alpha$, including both endpoints. (1.5 pts) (b) What does "debiased" mean for the Sinkhorn divergence, and why does it matter here? (1 pt) (c) Why is minibatch optimal transport a concern? (0.5 pts)

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The loss is a sum over consecutive time points of a fused Gromov-Wasserstein divergence between the predicted distribution and the observed one, $\mathcal{L}(\theta)=\sum_k \mathrm{FGW}_{\alpha,\varepsilon}(\rho_k,\mu_{k+1})$, where the fused divergence combines a linear optimal-transport term on gene expression with a quadratic Gromov-Wasserstein term on spatial coordinates, with the weight $\alpha$ controlling the mixture. At $\alpha=0$ the quadratic term vanishes and the loss reduces to a pure debiased Sinkhorn divergence on expression, which is exactly the objective of the earlier potential-based methods and is what the paper calls the linear method; as $\alpha$ increases the spatial term takes over, and at $\alpha=1$ gene expression would be ignored entirely, which is unusable, so $\alpha$ is restricted to $[0,1)$. Empirically smaller $\alpha$ gives better expression prediction and larger $\alpha$ better spatial coherence, and a small value of about $5\times10^{-3}$ is reported as the compromise. Debiasing refers to subtracting the self-transport terms so that the divergence is zero when the two distributions coincide: entropic regularisation makes the plain Sinkhorn cost strictly positive even between a distribution and itself, and that offset biases the solution towards over-smoothed, blurred predictions, so without debiasing the model would be pulled away from the correct answer in a way that depends on the regularisation strength. Since the entire training signal is the value of this divergence, a systematic offset in it translates directly into a systematic bias in the learned potential. Minibatch optimal transport is a concern because the transport cost between two subsamples is not an unbiased estimator of the cost between the full distributions: the optimal plan on a subsample must match mass within that subsample, which inflates the cost and does so by an amount that depends on the batch size. With 1,000 cells sampled per time point out of hundreds of thousands in the mouse atlas, the estimate is based on a very small fraction of the data, so the effective objective differs from the stated one in a batch-size-dependent way.

**Grading keywords:** loss written as a sum of FGW over consecutive time points, linear expression term plus quadratic coordinate term (0.75); $\alpha=0$ is the Sinkhorn-only linear method / prior art, $\alpha\to1$ ignores expression, trade-off and the default (0.75); debiasing subtracts self-terms so the divergence vanishes at equality, prevents entropic blurring bias, matters because the divergence is the whole training signal (1.0); minibatch OT is a biased estimator, bias depends on batch size, 1,000 cells against ~794,000 (0.5).

</details>

**Q6. Limitations (2.5 pts).** Name three limitations of STORIES, at least one not stated by the authors, and say which claim each weakens.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The first, stated by the authors, is that a potential energy is a restricted model class: it can represent a landscape down which a population flows, but not gene regulatory interactions, not communication between cells, and not oscillations within a cell state, since a gradient flow cannot produce cycles. This weakens any claim that the learned landscape is a model of the regulatory process rather than a smooth summary of how the population moved. The second, also stated, is that the potential acts on expression alone, so the model cannot predict future positions or migration; combined with the fact that the only spatial input is in the loss, this weakens the framing of the method as a spatial model, since what it delivers is a non-spatial dynamical model fitted with a spatially aware objective. The third, which the authors do not raise, is that the evaluation metrics are the two terms of the training loss, so the benchmark is substantially a check that the method optimises what it optimises, and there is no non-dynamical reference point such as predicting no change between adjacent snapshots; this weakens the quantitative claim of superiority, which is the paper's main empirical argument. A fourth, also unstated, is that the whole analysis rests on a preprocessing pipeline of highly variable gene selection, fifty principal components and Harmony batch correction applied across time points: the cell state the potential is defined over is whatever that pipeline produced, and if Harmony has removed genuine differences between time points, which is precisely what it is designed to remove between batches, the dynamics being fitted are partly an artefact of the correction and nothing downstream could reveal it.

**Grading keywords:** potential energy cannot model GRNs, cell–cell communication or oscillations, weakens mechanistic interpretation (0.75); expression-only potential cannot predict position or migration, weakens the spatial framing (0.75); unstated: metrics are the loss terms and no no-change baseline, weakens the superiority claim (0.5); unstated: HVG/PCA/Harmony pipeline defines the state space and may remove real temporal differences (0.5).

</details>

---

## Sources

- Huizing, G.-J., Peyré, G. & Cantini, L., bioRxiv 2024.07.26.605241 **v1** — the version from which the model, loss, training protocol, datasets and metrics on this page were taken. The published *Nature Methods* (2025) version was not accessible; check it for the zebrafish adaxial analysis and for any changed numbers or figure references.
- [cantinilab/stories](https://github.com/cantinilab/stories) and `stories_reproducibility` for the implementation.
- ML4G lecture 10 (spatial) for optimal transport, transport plans, entropic regularisation and the after-lecture questions; see also [scDOT](papers/scdot.md).
