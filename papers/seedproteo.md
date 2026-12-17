# SeedProteo: All-Atom De Novo Binder Design from a Folding Architecture

**Paper:** "SeedProteo: Accurate De Novo All-Atom Design of Protein Binders", arXiv 2512.24192 (December 2026). Very recent — check the preprint for full benchmark detail before quoting figures.
**Lecture link:** Protein design. Compare [Genie 3](papers/genie3.md), [PIDiff](papers/pidiff.md), and the prediction side, [AlphaFold 2](papers/alphafold2.md) and [AlphaFold 3 / Boltz-2](papers/alphafold3-boltz2.md).
**Keywords:** protein binder design, all-atom diffusion, folding architecture repurposing, self-conditioning, unconditional generation, length generalisation, structural diversity, novelty, in silico success rate, PD-L1, SARS-CoV-2 RBD, expression rate, dissociation constant, open-source baselines

> **🔑 INPUT → OUTPUT**
>
> | | Specification |
> |---|---|
> | **Task** | **De novo all-atom protein design**: unconditional generation and **target-conditioned binder design** |
> | **Method** | A **diffusion model** learning the manifold of proteins **at the all-atom level** |
> | **Key architectural move** | **Repurpose a folding architecture into a generative design framework**, by integrating **self-conditioning** features |
> | **Unconditional results** | Superior **length generalisation** and **structural diversity**; robust for long sequences and complex topologies |
> | **Binder results** | State of the art **among open-source methods** on in silico design success rate, structural diversity and novelty |
> | **Wet lab — PD-L1** | **10/10 expressed**, **8/10 binding**, best **K_D = 56.9 pM** |
> | **Wet lab — SARS-CoV-2 RBD** | **10/10 expressed**, **7/10 binding** |

> **TL;DR.** The field's two best-developed capabilities — **predicting** a structure from a sequence and **designing** a sequence for a structure — have largely used different architectures. SeedProteo's claim is that the prediction architecture, which already encodes enormous knowledge about what real protein structure looks like, can be **turned into a generator**, and that **self-conditioning** is the mechanism. The wet-lab numbers are the most striking on the site: **8 of 10 and 7 of 10 designs binding, with a picomolar best binder** — an order of magnitude better hit rate than typical reported figures.

> **🧭 HOW TO USE THIS.** The page for **repurposing a predictor as a generator**, and for what a strong wet-lab validation looks like. Be ready to (i) explain why a folding architecture is a plausible generator, (ii) say what self-conditioning is and why it matters, (iii) read 8/10 and 56.9 pM against Genie 3's 1/8 and 92 nM, and (iv) state why "among open-source methods" is doing work in that sentence.

---

## 0. Prediction and generation as two sides of one problem

🧮 **What a folding model has learned.** AlphaFold-class models map sequence to structure, and to do so they must internally represent an enormous amount about **what real protein structure looks like** — which backbone geometries are possible, how secondary structure packs, which residue environments are plausible. **That knowledge is not specific to prediction.** A generator needs exactly the same thing: a notion of which structures are real.

🧮 **Why they have nonetheless used different architectures.** The tasks differ in direction and in output:

| | Folding | Design |
|---|---|---|
| **Given** | Sequence (and MSA / templates) | A target, a motif, or nothing |
| **Produce** | One structure, as confidently as possible | **Many** structures, **diverse**, all plausible |
| **Objective** | Accuracy against a known answer | **Coverage of a distribution** — there is no single right answer |

⚖️ **So the challenge in repurposing is turning a model trained to be *confidently right* into one that samples *diversely plausible***. A predictor collapses onto its best guess; a generator must not. **This is the same tension that separates regression from generative modelling throughout the course** — a regression model trained with a squared-error loss predicts the conditional mean, which is why [HiCDiffusion](papers/hicdiffusion.md) and [PerturbDiff](papers/perturbdiff.md) replace regression with diffusion. **Here the move is the reverse: take the architecture, change the objective.**

---

## 1. Self-conditioning as the bridge

🧮 **What self-conditioning is.** In a standard diffusion model, each denoising step sees only the current noisy state. **With self-conditioning, the step also sees the model's own prediction from the previous step.** The model is conditioned on its own prior output, so successive steps refine a developing hypothesis rather than re-deriving one each time.

🧮 **Why this is the natural bridge from a folding architecture.** Folding models are **iterative refiners** — AlphaFold's recycling passes its own output back as input, repeatedly sharpening a structure. **Self-conditioning in diffusion is structurally the same operation**: carry the current best estimate forward and improve it. **So the architecture already has the machinery; what changes is that the iteration now runs inside a noise schedule, which supplies the diversity a predictor lacks.**

⚖️ **The trade-off to state.** Self-conditioning accelerates convergence and improves quality, but it also means the model can **commit early**: a mistaken hypothesis at an early step is fed forward and reinforced. For a generator this risks **reduced diversity**, since the sampler may funnel toward whatever the first steps suggested. **That makes the paper's diversity claims the ones to scrutinise**, because they are exactly what the mechanism puts at risk — and the fact that the paper reports structural diversity and novelty alongside success rate indicates the authors knew this.

---

## 2. The results

🧮 **Unconditional generation: length generalisation and diversity.** Robustness for long sequences and complex topologies. **As with [Genie 3](papers/genie3.md), length generalisation is evidence about what was learned** — a model that extrapolates beyond its training lengths has learned local, compositional rules of chain geometry rather than memorised whole folds.

🧮 **Binder design: the wet-lab numbers, which are the heart of the paper.**

| Target | Expressed | Binding | Best affinity |
|---|---|---|---|
| **PD-L1** | **10/10** | **8/10** | **K_D = 56.9 pM** |
| **SARS-CoV-2 RBD** | **10/10** | **7/10** | — |

⚖️ **How to read these against Genie 3's Nipah result (8 expressed, 1 bound, 92 nM).** Three things differ, and only one favours SeedProteo unambiguously:

1. **The binding rates are genuinely much higher** — 8/10 and 7/10 against 1/8. Even with small samples, that gap is large.
2. **The targets are not comparable.** PD-L1 and the SARS-CoV-2 RBD are **among the most-studied protein surfaces in existence**, with abundant structures, known binders and well-characterised epitopes — whereas Nipah NiV-G was chosen by an external competition precisely because it is **minimally characterised**. **A well-studied target is easier, and may be represented in training data.**
3. **Picomolar affinity is a strong result on any reading** — 56.9 pM is roughly a thousandfold tighter than 92 nM — though affinity and hit rate are separate claims.

🧮 **So the honest comparison is: much better numbers on much easier targets.** **The experiment that would settle it is both methods on the same targets, run by the same group** — which is exactly what the field lacks and what makes cross-paper hit-rate comparison unreliable, as Genie 3's authors themselves warn.

---

## 3. "State of the art among open-source methods"

⚖️ **That qualifier is doing real work and should be noticed.** It concedes that closed or proprietary systems may do better, and it restricts the comparison set to methods the authors could run. **This is not a criticism — it is an honest scoping** — but it means the claim is about a *reproducible* subset of the field rather than the frontier. **For a reader deciding what to use, "best open-source" is arguably the more useful claim**, since a method you cannot run is not an option; for a reader assessing the state of the science, it leaves the frontier unmeasured.

---

## Limitations

- **Well-characterised targets.** PD-L1 and SARS-CoV-2 RBD are heavily represented in structural databases, so performance may not transfer to novel or poorly characterised surfaces.
- **n = 10 per target**, so hit rates have wide confidence intervals despite looking impressive.
- **Binding is not function** — neither target's result establishes epitope, specificity or biological activity.
- **Self-conditioning risks early commitment**, putting diversity at risk; the diversity claims deserve scrutiny.
- **"Among open-source methods"** scopes the comparison.
- **Cross-paper hit-rate comparison is unreliable**, since operator expertise, filters and targets all differ.
- **Very recent preprint**, not peer reviewed.

---

## Understanding questions

**Q1.** Why is a folding architecture a plausible generator, and what has to change?

<details>
<summary>Show answer & key points</summary>

**Answer.** Because a model that maps sequence to structure must internally represent a great deal about what real protein structure looks like, including which backbone geometries are achievable, how secondary structure elements pack together and which residue environments are plausible, and that knowledge is not specific to the prediction direction. A generator needs exactly the same thing, namely a notion of which structures are real, so the representational content learned during folding is directly relevant. What has to change is the objective, because the two tasks differ in what counts as success. Folding is given a sequence and must produce one structure as confidently as possible, judged against a known correct answer, so the model is rewarded for collapsing onto its best estimate. Design is given a target, a motif or nothing at all and must produce many structures that are diverse and all plausible, where there is no single right answer and the quantity being approximated is a distribution rather than a point. The challenge in repurposing is therefore to turn a model trained to be confidently right into one that samples diversely plausible, since a predictor's characteristic behaviour, concentrating probability on one answer, is exactly what a generator must avoid. This is the same tension that recurs elsewhere in the course, where a regression model trained under a squared-error loss provably predicts the conditional mean and is replaced by diffusion when the distribution rather than the mean is wanted; the move here runs in the opposite direction, keeping the architecture and changing the objective to a diffusion one.

**Key points:** folding models must represent what real structure looks like, naming achievable backbone geometries, packing and plausible residue environments, which is direction-independent knowledge; generators need the same notion of realness; the objective must change, since folding produces one confident answer judged against truth while design produces many diverse plausible structures approximating a distribution; the challenge is converting confident rightness into diverse plausibility; parallels the regression-to-diffusion move elsewhere, run in reverse by keeping the architecture and changing the objective.

</details>

**Q2.** What is self-conditioning and why is it the natural bridge?

<details>
<summary>Show answer & key points</summary>

**Answer.** In a standard diffusion model each denoising step sees only the current noisy state, whereas with self-conditioning the step additionally sees the model's own prediction from the previous step, so the model is conditioned on its prior output and successive steps refine a developing hypothesis rather than re-deriving one from scratch each time. It is the natural bridge from a folding architecture because folding models are themselves iterative refiners: recycling in AlphaFold feeds the model's own output back as input and repeatedly sharpens the structure, which is structurally the same operation as carrying a current best estimate forward and improving it. The architecture therefore already contains the machinery for this kind of iteration, and what changes in the generative setting is that the iteration now runs inside a noise schedule, which is what supplies the diversity a predictor lacks, since different noise draws lead to different trajectories and hence different outputs. The trade-off that must be stated is that self-conditioning accelerates convergence and improves quality while also allowing the model to commit early, because a mistaken hypothesis formed at an early step is fed forward and reinforced rather than reconsidered. For a generator this specifically risks reduced diversity, since the sampler may funnel toward whatever the first few steps suggested, collapsing the variety that is the point of generation. That makes the paper's diversity and novelty claims the ones most worth scrutinising, because they are precisely what the mechanism puts at risk, and the fact that the authors report structural diversity and novelty alongside success rate suggests they recognised this.

**Key points:** standard diffusion steps see only the noisy state while self-conditioning adds the model's previous prediction, so steps refine a developing hypothesis; folding models are iterative refiners via recycling, which is the same carry-forward operation, so the machinery exists; the noise schedule supplies diversity a predictor lacks, since different draws give different trajectories; the trade-off is early commitment, where an early mistake is reinforced; this specifically risks diversity collapse, making the diversity and novelty claims the ones to scrutinise.

</details>

**Q3.** Compare these wet-lab results with Genie 3's honestly.

<details>
<summary>Show answer & key points</summary>

**Answer.** Three things differ and only one favours this work unambiguously. The binding rates are genuinely much higher, with eight of ten designs binding for one target and seven of ten for another, against one of eight in the comparison, and even allowing for small samples that gap is large enough to be meaningful. The best affinity is also far stronger, at about fifty-seven picomolar against ninety-two nanomolar, which is roughly a thousandfold tighter, though affinity and hit rate are separate claims and a single tight binder does not imply a high rate. What does not favour it is target difficulty. PD-L1 and the SARS-CoV-2 receptor-binding domain are among the most intensively studied protein surfaces in existence, with abundant deposited structures, many known binders and well-characterised epitopes, so they are easier targets and may well be represented in training data, whereas the comparison target was selected by an external competition precisely because it had minimal structural or biophysical characterisation. The honest summary is therefore much better numbers on much easier targets, which is not nothing, since producing picomolar binders reliably is valuable, but it does not establish superiority on the hard case that matters for novel biology. The experiment that would settle it is both methods applied to the same targets and validated by the same group, which is exactly what the field lacks and why cross-paper hit-rate comparisons are unreliable, a point the comparison paper's own authors make when noting that reported rates come from groups with differing expertise.

**Key points:** binding rates of 8/10 and 7/10 against 1/8 is a large gap even with small samples; best affinity ~57 pM against ~92 nM, roughly a thousandfold, but affinity and rate are separate claims; target difficulty differs sharply, with PD-L1 and the RBD heavily studied and possibly in training data versus a minimally characterised competition target; the summary is better numbers on easier targets, valuable but not establishing superiority on hard cases; the settling experiment is same targets, same group, which the field lacks.

</details>

**Q4.** Why does "among open-source methods" matter?

<details>
<summary>Show answer & key points</summary>

**Answer.** Because it scopes the claim to a reproducible subset of the field rather than to the frontier, and noticing it is part of reading the paper accurately. The qualifier concedes that closed or proprietary systems may perform better and restricts the comparison to methods the authors could actually obtain and run, which is honest scoping rather than a weakness, since claiming superiority over systems one cannot access would be unsupportable. The consequence depends on the reader's purpose. For someone deciding what to use, best among open-source is arguably the more useful claim, because a method that cannot be run is not an available option, and reproducibility matters for scientific work where a result must be repeatable by others. For someone assessing the state of the science, it leaves the frontier unmeasured, so the paper cannot be read as establishing where the field's capability currently stands. There is a further consideration specific to this area: protein design has substantial industrial activity, and the best-performing systems may be unavailable and unpublished, so the published open-source literature may systematically lag the actual state of the art in a way that is invisible from the literature itself. That argues for weighting wet-lab results heavily, since experimental outcomes are comparable across papers in a way that in silico benchmarks run on different filters are not, while remembering that even wet-lab comparisons confound method with target difficulty and operator expertise, which is why same-target, same-group comparisons remain the only clean evidence.

**Key points:** it scopes to a reproducible subset, conceding closed systems may do better, which is honest rather than weak; usefulness depends on purpose, with best-open-source being the practical claim since unavailable methods are not options and reproducibility matters; it leaves the frontier unmeasured for assessing the science; industrial activity means the published literature may systematically lag invisibly; this argues for weighting wet-lab results, while remembering they still confound target difficulty and operator expertise.

</details>

**Q5.** Why does length generalisation matter for a generator specifically?

<details>
<summary>Show answer & key points</summary>

**Answer.** Because it distinguishes a model that has learned the rules of protein geometry from one that has memorised the folds it was shown, and for a generator that distinction determines whether it can produce anything genuinely new. A model performing well only at lengths it was trained on is consistent with reproducing variations of training structures, which would make its outputs derivative and would show up as low novelty even if in silico success rates looked fine. Extrapolating to longer chains and more complex topologies requires something local and compositional, such as how a chain continues, how elements pack and how local geometry constrains its neighbours, and those rules are length-invariant, so success beyond the training range is evidence that such rules were learned rather than that folds were memorised. That matters more for design than for prediction because a predictor is usually asked about natural proteins resembling its training distribution, whereas a generator is valuable precisely to the extent that it can produce structures nature has not, so its behaviour outside the training distribution is the operative question rather than an edge case. The result also connects to the diversity concern raised by self-conditioning: a model that generalises in length while maintaining structural diversity and novelty is showing that its early commitment does not collapse it onto familiar solutions. The caveat is that assessment of long and unusual generated structures relies on structure-prediction-based metrics whose reliability in exactly that regime is uncertain, so the claim would be stronger with experimental confirmation on a long or topologically unusual design.

**Key points:** it distinguishes learned geometric rules from memorised folds, which for a generator determines whether anything new can be produced; training-range-only performance is consistent with derivative outputs and low novelty; extrapolation requires local compositional length-invariant rules, so success beyond range evidences them; it matters more for design than prediction since generators are valuable outside the natural distribution; it also speaks to the self-conditioning diversity concern; the caveat that long-structure metrics rely on predictors uncertain in that regime.

</details>

**Q6.** What do 10/10 expression rates tell you?

<details>
<summary>Show answer & key points</summary>

**Answer.** That the designs fold and are soluble, which is a real and often-overlooked achievement, since a substantial fraction of designed proteins fail at this first step by misfolding, aggregating or failing to be produced at all. Expression is therefore a genuine measure of design quality that is independent of whether the design achieves its binding goal, and a perfect rate across two targets indicates the generator is producing physically realistic proteins rather than structures that merely satisfy a scoring function. It is worth noting what it does not tell you. Expression says nothing about binding, since a well-folded protein with the wrong surface will express perfectly and bind nothing, and indeed the gap between ten of ten expressing and eight of ten binding is exactly that distinction. It also says nothing about stability under conditions of use, since expression in a laboratory system at a convenient temperature does not establish thermal or serum stability. And a perfect rate on twenty designs across two targets, while encouraging, has wide uncertainty and may reflect targets and design lengths that are favourable. For evaluating design methods generally, expression rate deserves to be reported as a separate headline number rather than folded into a success rate, because it isolates the question of whether the model has learned what a real protein is, which is the generative modelling question, from whether it has learned to complement a specific surface, which is the conditioning question, and methods may differ in where they fail.

**Key points:** it shows designs fold and are soluble, a real achievement given frequent misfolding, aggregation or failure to produce; it is independent of binding success and indicates physically realistic rather than score-satisfying structures; it does not imply binding, as the 10/10 versus 8/10 gap shows, nor stability under use conditions; twenty designs across two targets carries wide uncertainty and may reflect favourable targets and lengths; it should be reported separately since it isolates the generative question of what a real protein is from the conditioning question of complementing a surface.

</details>

**Q7.** Why could self-conditioning hurt diversity, and how would you test it?

<details>
<summary>Show answer & key points</summary>

**Answer.** Because conditioning each denoising step on the model's own previous prediction means an early hypothesis is carried forward and reinforced rather than reconsidered, so the trajectory can commit before the noise has been substantially removed, and the sampler may funnel toward whatever the first few steps suggested. For a predictor this is desirable, since early commitment to the right answer speeds convergence, but for a generator diversity is the point, and a mechanism that reduces the influence of later stochasticity directly threatens it. The concrete risk is mode collapse in structure space, where many samples resemble one another or resemble common training folds, which would appear as high in silico success rates alongside low novelty, since the easiest way to produce a plausible structure is to produce a familiar one. Testing it requires measuring diversity explicitly rather than inferring it. I would sample many structures under identical conditions and compute pairwise structural similarity to characterise the spread, compare that spread against a model trained without self-conditioning while holding everything else fixed, and measure novelty as similarity to the nearest training structure, since a diverse set of near-copies is not novel. I would also vary the strength or starting step of self-conditioning and plot diversity and success rate against it, since the mechanism predicts a trade-off curve and demonstrating that curve would both confirm the concern and show where the authors chose to sit on it. Finally I would check whether diversity holds at long lengths, since early commitment should bite hardest where the structure space is largest.

**Key points:** conditioning on the previous prediction carries an early hypothesis forward and reinforces it, reducing the influence of later stochasticity; desirable for prediction, threatening for generation where diversity is the point; the concrete risk is mode collapse toward familiar folds, showing as high success with low novelty; test by sampling many structures and measuring pairwise similarity, comparing against a no-self-conditioning ablation with all else fixed; measure novelty against nearest training structures; sweep self-conditioning strength to plot the diversity-success trade-off; check diversity at long lengths where structure space is largest.

</details>

**Q8.** What would it take to show a design method works on hard targets?

<details>
<summary>Show answer & key points</summary>

**Answer.** Targets selected by someone else, characterised poorly, and validated experimentally in sufficient number. Selection by an external party, ideally a competition or a collaborator with a real need, removes the concern that targets were chosen because they were tractable, which is the main confound in any self-reported success rate; the comparison work's Nipah target is a good example precisely because an external competition set it. Poor characterisation is what makes a target hard in the relevant sense, meaning few or no deposited structures, no known binders and an uncertain or flexible epitope, since a well-studied surface may be represented in training data and in any case offers abundant prior information that a method can exploit without generalising. Sufficient number means enough designs tested that a hit rate carries a usable confidence interval, which eight or ten does not; a rate of one in eight is consistent with anything from under one per cent to over half, so small-sample rates should be reported as outcomes rather than rates. Beyond those three, the validation should separate the stages, reporting expression, affinity, epitope confirmed by a structural or competition assay, specificity against a counter-screen, and functional activity, because methods may fail at different stages and a single binder count conflates them. Targets should span a deliberate difficulty range including flexible ones where induced fit is expected, since that is the limitation current methods share and avoiding it misrepresents the state of the field. And the whole exercise is most informative when two or more methods are run on the same targets by the same group, which removes the operator-expertise confound that makes cross-paper comparison unreliable.

**Key points:** externally selected targets to remove tractability-driven selection, as with a competition target; poor characterisation defines hardness, since well-studied surfaces may be in training data and supply exploitable prior information; enough designs for usable confidence intervals, since one in eight spans under one per cent to over half; separate validation stages, expression, affinity, epitope, specificity and function, since methods fail differently; include flexible targets where induced fit is expected rather than avoiding the shared limitation; same targets and same group across methods to remove the operator confound.

</details>

**Q9.** Prediction architectures becoming generators — what does that suggest about the field?

<details>
<summary>Show answer & key points</summary>

**Answer.** That the hard-won representational knowledge is more valuable than the task it was built for, and that the field's main asset is a learned model of what real protein structure looks like rather than any particular input-output mapping. Folding models absorbed enormous structural data to learn that notion of realness, and the observation that the same architecture can be turned into a generator by changing the objective and adding self-conditioning suggests the knowledge was never specific to prediction. The practical implications are several. Advances in folding should transfer to design roughly automatically, so the two subfields are more coupled than their separate literatures suggest, and a better predictor is also a better potential generator. Effort may be better spent improving the shared representation than on task-specific architectures, which is the same lesson the sequence-to-function area learned when fine-tuning a pretrained predictor into a network-inference model outperformed training one from scratch. And evaluation becomes more entangled, because if the same architecture family both generates designs and scores them in silico, then the generator and its oracle share inductive biases and failure modes, so a design that satisfies the oracle may do so partly because both models make the same mistakes, which strengthens the argument for wet-lab validation and for scoring with an architecturally different oracle. The broader pattern recurs across the course: large models trained on one objective turn out to encode transferable structure, and the subsequent engineering problem is finding the minimal modification that redirects them, which here is a noise schedule and a self-conditioning path.

**Key points:** the representational knowledge of what real structure looks like outlasts the task it was built for, and is the field's main asset; folding advances should transfer to design, coupling the subfields more than their literatures suggest; effort may be better spent on the shared representation than task-specific architectures, paralleling fine-tuned sequence-to-function models beating from-scratch ones; evaluation becomes entangled when generator and oracle share an architecture family and therefore failure modes, strengthening the case for wet-lab and architecturally different oracles; the general pattern of minimal modifications redirecting large pretrained models.

</details>
