# X-Cell and Stack: The 2026 Generative Turn in Perturbation Modelling

**Papers:** **X-Cell**, "Scaling causal perturbation prediction across diverse cellular contexts via diffusion language models," bioRxiv [10.64898/2026.03.18.712807](https://doi.org/10.64898/2026.03.18.712807) (March 2026) · **Stack**, "In-context learning of single-cell biology," bioRxiv [10.64898/2026.01.09.698608](https://doi.org/10.64898/2026.01.09.698608) (January 2026). **Both are 2026 preprints — verify details before quoting; X-Cell's weights were (cite index="144-1">unreleased as of 2026-11-30</cite>.**
**Lecture link:** L12 — the two architectural directions that followed [State](papers/state.md), and the models [Zo-1](papers/zo1.md) and [the Virtual Cell Challenge](papers/virtual-cell-challenge.md) are measured against. See also [GEARS](papers/gears.md), [the Virtual Cell Challenge](papers/virtual-cell-challenge.md).
**Keywords:** X-Cell, Stack, diffusion language model, discrete diffusion, in-context learning, prompt cells, cell-set foundation model, counterfactual generation, causal perturbation prediction, cellular context, 25.6 million perturbed cells, 16 cellular contexts, weights unreleased, licensing

**2026:** [TxPert](papers/txpert.md), [the low-rank decoder bottleneck](papers/low-rank-bottleneck.md).


> **🔑 INPUT → OUTPUT**
>
> | | X-Cell | Stack |
> |---|---|---|
> | **Framing** | (cite index="142-1">Frames causal perturbation prediction across diverse cellular contexts as a diffusion language modelling problem</cite> | (cite index="141-1">A cell-set foundation model that uses prompt cells for in-context, counterfactual expression generation across cellular conditions</cite> |
> | **Input** | A cellular context + a perturbation | A **set of prompt cells** (examples from the target condition) + a query |
> | **Output** | Generated post-perturbation expression, sampled by iterative denoising | Generated counterfactual expression, conditioned on the prompt set |
> | **Scale** | (cite index="142-1">A diffusion language model trained on 25.6 M perturbed cells across 16 cellular contexts</cite> | Not stated here — check the preprint |
> | **Adaptation to a new context** | Retrain or fine-tune | **None** — supply different prompt cells |
> | **Availability** | (cite index="144-1">Weights unreleased as of 2026-11-30</cite> | bioRxiv preprint |

> **TL;DR.** After [State](papers/state.md), 2026 split into two architectural bets, and essentially every new perturbation model is one or the other. **X-Cell** bets on **generative modelling at atlas scale**: treat the post-perturbation transcriptome as something to be *sampled* rather than regressed, using a discrete diffusion ("diffusion language") model over 25.6 M perturbed cells. **Stack** bets on **in-context learning**: rather than encoding a cellular context in weights, hand the model a set of **prompt cells** from that context at inference time and let attention do the adaptation — no retraining for a new context. The two bets differ on *where the context lives*, which is the organising question of this whole area, and the 2026 benchmark literature suggests **neither has yet beaten retrieval**.

> **🧭 EXAM USE.** Four things. (1) **Why diffusion for perturbation** — the same conditional-mean argument as [HiCDiffusion](papers/hicdiffusion.md) and [AlphaFold 3](papers/alphafold3-boltz2.md). (2) **In-context learning as an alternative to conditioning**, and the parameters-versus-prompt trade-off. (3) **"Where does the context live?"** — the axis that organises GEARS, State, X-Cell, Stack and Zo-1. (4) **Why unreleased weights are a scientific problem**, not just an inconvenience.

---

## 1. Why diffusion for perturbation prediction

🧮 **The conditional-mean argument, which recurs across this whole course.** Train a model with a squared-error objective to map (context, perturbation) → expression, and the optimum is the **conditional mean** of the post-perturbation expression. But cells responding to a perturbation do not all do the same thing: some are in a cell-cycle phase that blocks the response, some received a weaker knockdown, some sit in a different microenvironment. The conditional mean is therefore a blurred average over a multimodal distribution, and **no individual cell looks like it**. A diffusion model instead samples from the conditional distribution, so each sample resembles a real cell rather than an average of cells.

**This is exactly the same argument as three other places on the site**, and stating the pattern is worth more than the individual papers:

| Domain | Regression gives | Diffusion gives | Risk |
|---|---|---|---|
| [HiCDiffusion](papers/hicdiffusion.md) | Smooth contact maps, no sharp loops | Realistic maps with loops | Sharper ≠ more correct; FID measures realism, not accuracy |
| [AlphaFold 3](papers/alphafold3-boltz2.md) | Protein-only parameterisation | All-atom structures, any chemistry | Physically invalid structures that look like structures |
| **X-Cell** | A blurred mean response | Cell-like samples | Realistic cells that are not the right cells |

⚖️ **"Diffusion language model" specifically.** Expression data are counts over a discrete gene vocabulary, so the diffusion is over a **discrete** state space rather than continuous coordinates — the corruption process masks or resamples tokens and the model learns to denoise them, which is why the method is described as language modelling. The attraction over autoregressive generation is that genes have **no natural order**: an autoregressive model must impose one, and the ordering is arbitrary and affects the factorisation, whereas a diffusion model generates all positions jointly and is order-agnostic. **That is a genuine structural fit between the method and the data**, and it is the same "symmetry belongs in the architecture" argument as [Akita](papers/akita.md)'s symmetrisation and [Caduceus](papers/dna-language-models.md)'s reverse-complement equivariance.

⚠️ **The evaluation hazard specific to generative models here.** If the model emits samples rather than a mean, then comparing to a measured mean requires averaging many samples, and **sample count becomes a free parameter that affects the score**. Any comparison must fix it. Worse, a generative model can look good on distributional metrics (does the predicted population resemble the measured population?) while being wrong about *which* perturbation produced it — which is precisely the [perturbation-discrimination](papers/virtual-cell-challenge.md) problem.

---

## 2. In-context learning: Stack's bet

(cite index="141-1">A cell-set foundation model that uses prompt cells for in-context, counterfactual expression generation across cellular conditions.</cite>

🧮 **What "prompt cells" changes, and why it is the more radical idea.** In every prior design the cellular context enters through **parameters**: State learns an embedding per context, [Decima](papers/decima.md) has an output index per context, [GEARS](papers/gears.md) has a gene graph. A new context therefore needs new parameters, which needs training data for it. Stack instead supplies, at inference time, a **set of cells from the target context** as a prompt, and attention over that set performs the adaptation. The context is now **data at inference**, not weights.

Three consequences:

1. **No retraining for a new context.** Collect some unperturbed cells from a new cell type and the model can be queried about it immediately — which, given that the field's hardest task is now cross-context generalisation, is aimed at exactly the right target.
2. **The model's knowledge and its context are separated.** What the weights hold is *how perturbations work in general*; what the prompt holds is *what this cell is*. That separation is clean and testable: varying the prompt while holding weights fixed isolates context sensitivity.
3. **It is architecturally very close to retrieval.** Prompting with cells from the target context, and retrieving measured responses from related contexts, are both "supply relevant data at inference time rather than train on it". **So [Zo-1](papers/zo1.md)'s result is less of a refutation of Stack than of State** — and a fair reading is that the field is converging on inference-time data access from two directions, one learned (attention over prompts) and one explicit (kernel retrieval).

⚖️ **The limitation of prompting.** Attention over a prompt set is quadratic in set size, so the prompt is capped and is therefore a *subsample* of the context; results depend on which cells are sampled and how many, exactly as for [State](papers/state.md)'s set-level attention. And in-context learning only works if the pretraining distribution contained enough variety of contexts for the model to have learned *how to use* a prompt — a capability that itself requires broad pretraining, so prompting does not escape the data requirement, it relocates it.

---

## 3. The organising axis: where does the context live?

🧮 **This table is the most useful thing on the page**, because it organises the entire L12 block and generalises to L4.

| Model | Where cellular context lives | New context requires | Ceiling |
|---|---|---|---|
| **[GEARS](papers/gears.md)** | A GO-derived gene graph (and no cell context at all) | Annotation | Fails where annotation is sparse; systematically, along annotation structure |
| **[State](papers/state.md)** | Learned parameters (SE embedding + ST weights) | Training data for that context | Cannot extrapolate beyond trained contexts |
| **X-Cell** | Learned parameters, at atlas scale across (cite index="142-1">16 cellular contexts</cite> | Training data | Same ceiling, pushed further out |
| **Stack** | **Prompt cells at inference** | Unperturbed cells from the context | Prompt size; and having learned to use prompts |
| **[Zo-1](papers/zo1.md)** | **A retrieval corpus at inference** | Measured responses to related perturbations | Nothing to retrieve for a novel perturbation |

**The same axis runs through the sequence models**: [Decima](papers/decima.md) indexes cell context in the output (closed vocabulary), [AlphaGenome 2](papers/alphagenome2.md) supplies it as an input (open), [GET](papers/get.md) supplies it as *measured accessibility* (open, but needs an assay). **Where you put the conditioning determines what you can generalise to** — that one sentence answers a large fraction of possible exam questions in this course.

---

## 4. Unreleased weights

(cite index="144-1">X-Cell's model weights were unreleased as of 2026-11-30.</cite> (cite index="74-3">State and Stack have non-commercial terms and X-Cell's weights were unreleased, so most frontier models are hard to use in practice.</cite>

⚖️ **Why this is a scientific problem and not a grievance.** Three reasons. **(i) Claims become unfalsifiable in practice**: a model that cannot be run cannot be independently benchmarked, ablated or stress-tested, so every claim about it rests on the authors' own evaluation — and this literature has repeatedly shown that evaluation choices decide outcomes. **(ii) Comparisons become asymmetric**: [Zo-1](papers/zo1.md) can be re-run by anyone in six seconds on a CPU, X-Cell cannot be run at all, so comparative claims in either direction cannot be checked by a third party. **(iii) It blocks the ablations that matter**: the decisive question here is whether pretraining adds anything over retrieval, which requires running the pretrained model with its corpus access removed, and only the weight-holder can do that.

**Contrast [AlphaFold 3](papers/alphafold3-boltz2.md)**, where a non-commercial licence provoked a wave of fully open reproductions — Boltz, Chai-1, Protenix, OpenFold3 — that made comparative benchmarking possible and reset the baseline. **Structural biology solved this problem; perturbation prediction has not**, and the asymmetry is visible in how much more settled the structure benchmarks are.

---

## 5. Limitations

- **Both are 2026 preprints**, not peer-reviewed, with the authors' own evaluations.
- **X-Cell's weights are unreleased**; Stack has non-commercial terms (§4).
- **Neither is reported to beat retrieval**: [Zo-1](papers/zo1.md) claims to lead, and the [the Virtual Cell Challenge](papers/virtual-cell-challenge.md) find baselines competitive across the board.
- **Generative evaluation is unsettled**: sample count is a free parameter, and distributional realism can be high while perturbation specificity is low (§1).
- **16 cellular contexts** is broad for this field and narrow in absolute terms, and all are cultured lines.
- **Prompt size caps Stack's context**, so the prompt is a subsample whose composition affects results (§2).
- **In-context ability must itself be pretrained**, so prompting relocates rather than removes the data requirement (§2).
- **Transcriptome, not phenotype**, as throughout this block.

---

## 6. Exam-style questions

**Q1.** Why use diffusion for perturbation prediction, and what is the shared argument across the course?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Because a model trained with a squared-error objective to map a context and a perturbation to expression has as its optimum the conditional mean of the post-perturbation expression, and that mean is a blurred average over a multimodal distribution that no individual cell resembles. Cells responding to the same perturbation genuinely differ: some are in a cell-cycle phase that blocks the response, some received a weaker knockdown, some occupy a different microenvironment. A diffusion model instead samples from the conditional distribution, so each sample resembles a real cell rather than an average of cells. The identical argument appears in at least two other places in the course and the pattern is more valuable than any single instance. In Hi-C prediction, a regression produces smooth contact maps lacking the sharp loops that real maps contain, whereas HiCDiffusion samples realistic maps; and in structure prediction, AlphaFold 2's protein-specific parameterisation was replaced by a diffusion decoder generating all-atom coordinates for arbitrary chemistry. In every case the same risk accompanies the same benefit: realism is not correctness, so a sharp, plausible output is more convincing to a reader without being more accurate, manifesting as maps that look right but are unvalidated, structures that are physically invalid, and here as realistic cells that are not the right cells. The shared remedy is to evaluate realism and correctness separately rather than conflating them, which is why a Fréchet inception distance is not evidence of accuracy and why physical validity checks accompany root-mean-square deviation.

**Grading keywords:** MSE optimum is the conditional mean, a blurred average over a multimodal distribution no cell resembles, with named sources of heterogeneity (0.75); diffusion samples from the distribution so samples resemble real cells (0.5); the HiCDiffusion and AlphaFold 3 parallels (0.75); the shared risk that realism is not correctness, with the three manifestations, and the remedy of separate evaluation (0.75).

</details>

**Q2.** Why is a *discrete* diffusion ("language") model the right fit for expression data?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Because expression data are counts over a discrete gene vocabulary rather than continuous coordinates, so the diffusion operates on a discrete state space: the corruption process masks or resamples tokens and the model learns to denoise them, which is why the approach is described as diffusion language modelling and why X-Cell frames causal perturbation prediction across diverse cellular contexts as a diffusion language modelling problem. The more interesting justification concerns the alternative. An autoregressive generative model must factorise the joint distribution in some order, but genes have no natural ordering, so any order imposed is arbitrary, affects the factorisation and therefore affects what the model finds easy to represent; a diffusion model generates all positions jointly and is order-agnostic, so the arbitrariness disappears. That is a genuine structural fit between the method and the data rather than a fashion, and it instantiates a principle that recurs throughout the course, namely that a known symmetry or absence of structure should be built into the architecture rather than learned around it: Akita symmetrises its predicted contact maps because a contact matrix is symmetric by definition, and Caduceus imposes reverse-complement equivariance because the recorded strand is arbitrary, achieving with seven point seven million parameters what a five-hundred-million-parameter model achieved without it. The parallel observation for gene expression is that there is no reading direction over genes, so a model should not be forced to assume one.

**Grading keywords:** counts over a discrete gene vocabulary, so masking or resampling tokens and denoising, hence "language" (0.75); autoregressive factorisation requires an arbitrary gene order that affects the model, while diffusion is order-agnostic (0.75); the general principle of building in known symmetry, with the Akita and Caduceus instances including the parameter result (0.75).

</details>

**Q3.** Explain in-context learning with prompt cells and what it changes.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Stack is described as a cell-set foundation model that uses prompt cells for in-context, counterfactual expression generation across cellular conditions, meaning that instead of encoding a cellular context in parameters it is supplied at inference time with a set of cells from the target context, and attention over that set performs the adaptation. This is a departure from every prior design in the area, in all of which the context lives in parameters: State learns an embedding per context, Decima indexes contexts in its output layer, and GEARS relies on a gene ontology graph; in each case a new context requires new parameters and therefore training data for it. With prompting, the context becomes data at inference rather than weights, and three consequences follow. First, no retraining is needed for a new context, since collecting some cells from a new cell type suffices to query the model about it, which is aimed precisely at cross-context generalisation, the field's hardest current task. Second, the model's general knowledge and its contextual knowledge are cleanly separated, since the weights hold how perturbations work in general while the prompt holds what this cell is, and that separation is testable by varying the prompt while holding weights fixed to isolate context sensitivity. Third, and importantly for reading the 2026 literature, it is architecturally very close to retrieval, because prompting with cells from the target context and retrieving measured responses from related contexts are both instances of supplying relevant data at inference rather than training on it; on that reading Zo-1's result refutes State rather than Stack, and the field is converging on inference-time data access from two directions, one learned through attention over prompts and one explicit through kernel retrieval.

**Grading keywords:** prompt cells supplied at inference with attention performing adaptation (0.5); contrast with parameter-based context in State, Decima and GEARS, each needing training data per context (0.75); no retraining for a new context, aimed at cross-context generalisation (0.5); clean separation of general from contextual knowledge, testable by varying prompts (0.5); architectural proximity to retrieval, so Zo-1 refutes State more than Stack (0.75).

</details>

**Q4.** Give the "where does the context live" taxonomy.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** GEARS places its knowledge in a gene ontology-derived gene graph and has no representation of cellular context at all, so a new context is simply outside its scope and its failures follow annotation structure systematically wherever annotation is sparse. State places context in learned parameters, comprising a State Embedding representation and State Transition weights, so a new context requires training data for that context and the model cannot extrapolate beyond the contexts it was trained on. X-Cell is the same design pushed further, training a diffusion language model on twenty-five point six million perturbed cells across sixteen cellular contexts, which moves the ceiling outward without changing its nature. Stack places context in prompt cells supplied at inference, so a new context requires only some unperturbed cells from it, and the binding constraints become the prompt size, which is capped because attention is quadratic in set size, and whether the model learned how to use prompts at all. Zo-1 places context in a retrieval corpus at inference, so it requires measured responses to related perturbations and fails entirely when none exist. The same axis runs through the sequence-to-function block: Decima indexes cellular context in its output layer, giving a closed vocabulary that cannot represent an unseen context; AlphaGenome 2 supplies the condition as an input at every layer, so a new condition is a new input vector rather than a new parameter; and GET supplies context as measured chromatin accessibility, which is open-ended but requires an assay for every cell type queried. The single sentence worth carrying away is that where the conditioning is placed determines what can be generalised to.

**Grading keywords:** GEARS, a GO gene graph with no cell context, failing along annotation structure (0.5); State and X-Cell, context in parameters, requiring training data, with X-Cell's 25.6 M cells and 16 contexts (0.75); Stack, prompt cells at inference, limited by prompt size and learned prompt use (0.5); Zo-1, a retrieval corpus, failing without relatives (0.5); the sequence-model parallel across Decima, AlphaGenome 2 and GET, with the summarising principle (0.75).

</details>

**Q5.** What evaluation hazards are specific to generative perturbation models?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Two, and both can inflate apparent performance. First, because the model emits samples rather than a point prediction, comparing against a measured mean requires averaging over many samples, so the number of samples drawn becomes a free parameter that affects the score: averaging more samples reduces variance and improves agreement with a measured mean, so a comparison in which one method draws more samples than another is not a comparison of models. Any evaluation must therefore fix the sample count across arms and report it, and ideally report performance as a function of it. Second, and more fundamentally, a generative model can perform well on distributional metrics, which ask whether the predicted population of cells resembles the measured population, while being wrong about which perturbation produced that population; since perturbations share a large common response, a model that generates plausible perturbed-looking cells without perturbation-specific content can match the distribution closely. This is the perturbation-discrimination problem in a generative guise, and the remedy is the same: report a discrimination score, which asks whether the model can identify which perturbation produced a profile and on which a non-specific generator scores at chance by construction, alongside perturbation-referenced metrics that remove the predict-the-mean degeneracy. The general lesson, shared with HiCDiffusion's use of Fréchet inception distance, is that a metric of distributional realism is not a metric of accuracy and the two must be reported separately, because improving realism is both easier and more visually convincing than improving correctness.

**Grading keywords:** sample count is a free parameter affecting agreement with a measured mean, so it must be fixed and reported across arms (0.75); distributional realism can be high while perturbation specificity is low, because perturbations share a common response (0.75); the remedy, discrimination scores and perturbation-referenced metrics (0.5); the general lesson with the FID parallel, realism is not accuracy (0.5).

</details>

**Q6.** Why are unreleased weights a scientific problem?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** For three reasons that go beyond inconvenience. First, claims become unfalsifiable in practice: a model that cannot be run cannot be independently benchmarked, ablated or stress-tested, so every claim about it rests on its authors' own evaluation, and this is a literature that has repeatedly demonstrated that evaluation choices — which metric, which split, which baselines, which axis the correlation is pooled over — decide outcomes. Second, comparisons become asymmetric: Zo-1 can be re-run by anyone in about six seconds on a central processing unit, whereas X-Cell's weights were unreleased as of the end of November 2026, so neither a claim that Zo-1 beats X-Cell nor the reverse can be checked by a third party, and the record cannot be corrected. Third, it blocks precisely the ablations that the field's central question requires: whether pretraining adds anything beyond retrieval can only be settled by running the pretrained model with its corpus access removed and comparing, and only the holder of the weights can do that, so the question cannot be answered from outside. The instructive contrast is with structural biology, where AlphaFold 3's non-commercial licence provoked a wave of fully open reproductions including Boltz, Chai-1, Protenix and OpenFold3; several independent reimplementations reaching comparable performance both validated the published method and made comparative benchmarking possible, which reset the baseline so that new methods must now beat open models. Structural biology resolved this problem and perturbation prediction has not, and the difference is visible in how much more settled the structure benchmarks are.

**Grading keywords:** unfalsifiable in practice, since claims rest on the authors' evaluation in a literature where evaluation choices decide outcomes (0.75); asymmetric comparison, Zo-1 runnable in seconds against unreleased weights, so no third party can check either direction (0.75); blocks the corpus-removal ablation that only the weight-holder can run (0.75); the AlphaFold 3 contrast, open reproductions validating the method and resetting the baseline (0.5).

</details>

**Q7.** Is Stack refuted by Zo-1? Argue both ways.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Not straightforwardly, and the reason is that Stack and Zo-1 share their central idea. Both supply relevant data at inference time rather than relying on what was compressed into weights during training: Stack prompts with cells from the target context and lets attention adapt, while Zo-1 retrieves measured responses to related perturbations and rescales them. On that reading Zo-1's result is a refutation of the parameter-based designs, principally State and X-Cell, which encode context in weights and must therefore be retrained for a new context; Stack is on the same side of the argument, differing in whether the inference-time data access is learned or explicit. The argument that Zo-1 does refute Stack runs as follows: if a kernel with a half-million-parameter closed-form operator achieves what Stack's pretrained attention over prompts achieves, then the expensive pretraining required to teach a model how to use prompts bought nothing, since an explicit similarity function already does the adapting; and explicit retrieval has the practical advantages of being interpretable, refittable in seconds and free of training dynamics. The argument against is that in-context learning should degrade more gracefully where no close relative exists, because attention over prompt cells characterising a context does not require a measured response to a similar perturbation, whereas retrieval requires exactly that and fails outright without it. That is a testable prediction and it identifies the experiment that would settle the matter: stratify test perturbations by relatedness to all measured data and compare the two in the stratum with no close relatives, where retrieval must fail and in-context learning need not.

**Grading keywords:** both supply data at inference rather than relying on weights, so Zo-1 primarily refutes parameter-based designs (0.75); the case for refutation, pretraining to use prompts bought nothing if an explicit kernel suffices, with retrieval's practical advantages (0.75); the case against, in-context learning need not fail where no related response exists while retrieval must (0.75); the settling experiment, stratification by relatedness with the no-relatives stratum (0.5).

</details>

**Q8.** Why does prompting not escape the data requirement?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Because the ability to use a prompt is itself a learned capability that must be acquired during pretraining. In-context learning works only if the pretraining distribution contained enough variety of contexts and conditions that the model learned the general skill of conditioning its output on a supplied set of examples; a model that had seen only one context would have no reason to develop that skill and would ignore or misuse the prompt. So prompting relocates the data requirement rather than removing it: instead of needing training data for each new context, one needs sufficiently broad pretraining across contexts for the model to have learned how contexts differ and how to read a prompt describing one. A second and more mundane constraint reinforces this: attention over a prompt set is quadratic in set size, so the prompt must be capped, which means it is a subsample of the target context and the prediction depends on which cells happen to be sampled and how many — the same dependence that affects State's set-level attention and which must be fixed and reported in any evaluation. The consequence for assessment is that a claim of context generalisation needs two things demonstrated: that varying the prompt genuinely changes the prediction in the right direction, which isolates context sensitivity and rules out the model ignoring the prompt, and that performance holds for context types absent from pretraining, since otherwise in-context learning is interpolating among pretraining contexts rather than generalising beyond them.

**Grading keywords:** prompt use is a learned capability requiring broad pretraining across contexts, so a narrow pretraining distribution would not develop it (0.75); the requirement is relocated, not removed (0.5); prompt size is capped by quadratic attention, so it is a subsample whose composition matters, as for State (0.75); the two things to demonstrate, prompt sensitivity and performance on context types absent from pretraining (0.5).

</details>

**Q9.** Which of the two bets would you back, and what would change your mind?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** I would back in-context learning, for a structural reason rather than on current numbers. The field's binding constraint is cross-context generalisation, as both the redesign of the Virtual Cell Challenge toward zero-shot cross-context prediction and the shape of Zo-1's advantage, which is largest on cross-context transfer, indicate. A design that encodes context in parameters cannot in principle predict for a context it was not trained on, so scaling it, as X-Cell does with twenty-five point six million cells across sixteen contexts, moves the ceiling outward without changing its nature; a design that takes context as data at inference has no such ceiling, and the convergence of two independent lines, learned attention over prompts and explicit kernel retrieval, on inference-time data access is itself evidence that this is where the problem yields. The diffusion component I would treat as orthogonal and probably correct but secondary, since modelling the response as a distribution rather than a mean is clearly right, yet the distributional aspect is not what the field is failing at. What would change my mind is evidence on the regime that currently distinguishes the hypotheses: if, stratified by relatedness of test perturbations to all measured data, a parameter-based generative model degrades more slowly in the sparse stratum than both prompting and retrieval, that would show it had learned transferable perturbation biology rather than compressing a lookup table, and would be the first real evidence for pretraining in this area. I would also change my mind if prompting were shown to be insensitive to its prompt, meaning predictions barely change when the prompt is replaced, since that would reveal the mechanism as decorative. Pending either, the honest position is that no current model has been shown to beat retrieval and the question of sparse-regime behaviour is open.

**Grading keywords:** backs in-context learning for a structural reason, that cross-context generalisation is the binding constraint, evidenced by VCC 2026 and Zo-1's advantage profile (0.75); parameter-based designs have an in-principle ceiling that scaling only moves (0.75); diffusion is orthogonal and probably right but not where the field is failing (0.5); the falsifier, slower degradation in the sparse-relatedness stratum would be the first real evidence for pretraining (0.75); the second falsifier, prompt insensitivity would make the mechanism decorative (0.25).

</details>
