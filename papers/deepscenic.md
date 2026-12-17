# DeepSCENIC: Transfer Learning from Sequence-to-Function Models for Causal GRN Inference

**Paper:** "DeepSCENIC: transfer learning from sequence-to-function models enables causal gene regulatory network inference", bioRxiv 2026.09.18.752607. Not yet peer reviewed.
**Lecture link:** GRN inference × sequence-to-function. This page **joins two blocks of the course**: compare [Enformer](papers/enformer.md), [Borzoi](papers/borzoi.md), [AlphaGenome](papers/alphagenome.md) on one side and [SCENIC+](papers/scfm-grn-benchmark.md), [ABC/CRISPRi](papers/abc-crispri.md), [GET](papers/get.md), [the scFM GRN benchmark](papers/scfm-grn-benchmark.md) on the other.
**Keywords:** gene regulatory network, sequence-to-function, transfer learning, fine-tuning, TF-region binding potential, enhancer activity, variational GRN module, cisTopic, topic-denoised accessibility, in silico perturbation, SOX10 knockdown, CRISPRi validation, causal inference, simulator

> **🔑 INPUT → OUTPUT**
>
> | | Specification |
> |---|---|
> | **Input 1** | Per-cell **TF expression vectors** from scRNA-seq |
> | **Input 2** | **One-hot DNA sequence**, fixed width (**500 bp** in the ENCODE setup), centred on **scATAC consensus peaks** |
> | **Training targets** | **Gene expression** and **chromatin accessibility** — the latter **topic-denoised via cisTopic**, not raw fragments |
> | **Backbones** | **Enformer** and **Borzoi** (main); also tested **HyenaDNA**, **CREsted**, and a **CNN trained from scratch** as baseline. Pretrained Enformer and Borzoi performed best |
> | **Outputs** | TF→region **binding potentials ($\theta$)**, **enhancer activities**, predicted accessibility and expression, and **region→gene weights ($\beta$)** — together a **TF–RE–TG network at single-cell resolution** |
> | **Also supports** | **In silico perturbation** and **nucleotide-level sequence explanations** |

> **TL;DR.** GRN inference from expression alone is badly under-determined: correlation between a TF and a target is compatible with direct regulation, indirect regulation, or shared upstream drivers. Sequence-to-function models know something correlation does not — **which TF motifs a given piece of DNA actually contains, and in what context** — but they are trained to predict tracks, not networks. DeepSCENIC **fine-tunes an S2F model into a GRN model**, so the network's edges are grounded in sequence rather than in co-variation. Its claim to be "causal" rests not on interventional training data but on the fact that **the fitted network is itself a simulator** that can be perturbed and checked against real knockdowns.

> **🧭 HOW TO USE THIS.** The page that connects the sequence block to the network block. Be ready to (i) say exactly why expression-only GRN inference is under-determined, (ii) describe the two-stage fitting procedure, (iii) state precisely what "causal" does and does not mean here, and (iv) read the validation numbers against the right baselines.

---

## 0. The problem, in plain terms

🧮 **Why correlation cannot give you a regulatory network.** If a transcription factor's expression correlates with a target gene's across cells, at least four explanations fit equally well:

| Explanation | Why correlation cannot distinguish it |
|---|---|
| **TF directly regulates target** | The hypothesis of interest |
| **Indirect regulation** through an intermediate | Produces the same correlation |
| **Shared upstream driver** | Both respond to a third factor |
| **Cell type** | Both are markers of the same type, co-varying because the cell type varies — the dominant confounder in practice |

**The fourth is the killer in single-cell data**, because cell type is the largest axis of variation, so any two genes expressed in the same cell type correlate whether or not one regulates the other. Methods add priors — motif enrichment, accessibility, distance — to break the tie, which is what SCENIC-family methods do.

🧮 **What a sequence-to-function model knows that none of this captures.** A model such as Enformer or Borzoi has learned, from large-scale data, **how DNA sequence determines regulatory output** — not merely whether a motif's consensus string is present, but how the surrounding sequence context, motif affinity, spacing and co-occurring motifs modulate its effect. **That is exactly the information required to decide whether a TF can act on a region**, and it is unavailable to any method that reasons over expression tables.

⚖️ **But the S2F model is the wrong shape for the job.** It maps sequence to tracks; it does not have TFs as objects, does not know which TFs are expressed in which cell, and emits no network. **DeepSCENIC's contribution is the surgery that turns one into the other**, which is why the methods below matter more than the headline.

---

## 1. The method in full

🧮 **The architecture, component by component.**

| Component | What it computes | Role |
|---|---|---|
| **Pretrained backbone** (Enformer / Borzoi) | Sequence representation of a 500 bp peak-centred window | Supplies learned *cis*-regulatory grammar |
| **TF–RE head** | **Binding potential $\theta$**: for each TF, how strongly it can act on this region, **derived from sequence** | The sequence-grounded part of an edge |
| **Enhancer activity** | Combines **TF activity** — sequence-derived binding potential **times encoded TF expression** — **across peaks** | Makes a region's activity *cell-specific*, since TF expression varies by cell |
| **Variational GRN module** | **Region→gene weights $\beta$** | Links active regions to the genes they drive |
| **Outputs** | Predicted accessibility and expression | The training targets that supervise everything above |

🧮 **The crucial multiplication, which is where cell specificity enters.** Binding potential $\theta$ depends only on **sequence**, so it is the same in every cell. TF expression depends only on the **cell**. Their **product** is TF activity in that cell at that region:

$$\text{activity}_{\text{TF},\,\text{region},\,\text{cell}} \;\propto\; \underbrace{\theta_{\text{TF},\,\text{region}}}_{\text{sequence: can it bind here?}} \times \underbrace{e_{\text{TF},\,\text{cell}}}_{\text{expression: is it present?}}$$

**This factorisation is the heart of the method.** It encodes a real biological statement — a TF regulates a region only if the region *can* be bound and the TF *is* present — and it is what lets one sequence model serve every cell type without a per-cell-type output head. **It is the same conditioning-as-input move seen throughout the course**, here with sequence supplying the "where" and expression supplying the "when".

🧮 **Two-stage fitting.**
1. **Joint fine-tuning**: the pretrained backbone is fine-tuned **together with** the TF–RE head and the variational GRN module, against expression and accessibility targets.
2. **Freeze and re-optimise**: the backbone is frozen, binding potentials are **recomputed**, and the region→gene weights $\beta$ are **re-optimised**.

⚖️ **Why stage 2 exists.** During joint training, $\theta$ and $\beta$ can trade against each other — an error in binding potential can be compensated by an adjusted region-gene weight, leaving the loss unchanged while both parameters are wrong. Freezing the sequence side and re-solving the linear-ish part **pins down $\beta$ given a fixed $\theta$**, which improves identifiability. This is the same identifiability concern as the main-effect/interaction trade in [BiPert](papers/bipert.md), and the same remedy: fix one part, re-solve the other.

🧮 **Topic-denoised accessibility, not raw fragments.** scATAC is binary and ~99% zero per cell, so raw fragments are a very noisy target. cisTopic factorises the cell × region matrix into topics, and using the denoised reconstruction as the target gives the model something learnable. **The trade:** denoising imposes the topic model's structure on the target, so the network is fitted to a smoothed version of the data, and anything cisTopic treats as noise is invisible downstream.

---

## 2. What "causal" means here — and what it does not

🧮 **The paper's argument, stated precisely.** The fitted network **is itself a simulator**. A TF knockdown is simulated by **zeroing that TF's expression** and **propagating the change through the fixed learned weights for several iterations**, letting effects cascade. The resulting predicted changes are compared against real perturbation data, for example a **SOX10 knockdown**.

⚖️ **So the causal framing rests on design plus validation, not on interventional training data** — the model never saw a perturbation during training. That matters, and the correct reading is:

| What is supported | What is not |
|---|---|
| The network supports **mechanistic simulation**, and its simulated knockdowns agree to some degree with real ones | That the edges are **causal in the interventional sense** — agreement on held-out knockdowns is evidence, not proof |
| Edges are **sequence-grounded**, so they encode a mechanism (this TF can bind here) rather than mere co-variation | That every edge is real; sequence says *can bind*, not *does bind in this cell* |
| Iterative propagation captures **indirect** effects a one-step model misses | That the dynamics are right; iteration count is a free parameter with no time units |

**The honest statement: this is a mechanistic, sequence-grounded, perturbable model whose causal claims are supported by prediction of unseen interventions — which is the strongest evidence available short of training on interventions, and weaker than CRISPRi.**

---

## 3. Datasets, evaluation and baselines

| Dataset | Scale |
|---|---|
| **Eight ENCODE cell lines** | Simulated single-cell profiles, **4,000** total |
| **Nine melanoma lines** | **936** profiles |
| **Motor cortex** (BICCN/BICAN), human and mouse | ~**32,000** and ~**39,000** cells |

**Evaluation and the numbers to remember:**

| Test | Result |
|---|---|
| Held-out **expression / accessibility** correlation | **~0.41** and **~0.46** (dS-Enformer) |
| **TF–RE** scores against ChIP-seq | **~0.85** correlation, versus **0.58** for the from-scratch CNN |
| **RE–TG** ranking on **K562 CRISPRi** | **AUC 0.83**; a **supervised** model reached **0.96** |
| **TF–TG** ranking against **63 TF knockdown** experiments | Average AUCs ~**0.6** |
| **Sequence-variant** predictions | **IRF4 r = 0.74**; three synthetic enhancers **r = 0.81–0.97** |

**Baselines:** SCENIC+, correlation-based RE–TG scores with and without a distance prior, a from-scratch CNN, DeepMEL, and Enformer gradient×input attributions.

⚖️ **How to read these honestly, and this is where the page earns its keep.**

- **The TF–RE result is the strongest** (0.85 vs 0.58 for a from-scratch CNN), and it is the one that directly supports the paper's thesis, because it isolates the **value of pretraining**: same task, same data, with and without a pretrained sequence model.
- **The RE–TG result is the most revealing** — **0.83 against a supervised model's 0.96**. The supervised model was trained on CRISPRi data; DeepSCENIC was not. **So the gap quantifies the cost of not using interventional supervision**, and stating it as the authors do is good practice.
- **TF–TG AUCs around 0.6 are modest**, and this should be said plainly: ranking targets of a TF genome-wide remains hard, and 0.6 is far from usable for confident single-edge claims, however useful it may be for aggregate enrichment.
- **The variant results are the most interesting scientifically**, because predicting the effect of changing a sequence is a genuinely interventional test *on the input side*, and strong agreement on synthetic enhancers (0.81–0.97) shows the sequence grounding is real.

---

## 4. Limitations

Stated by the authors or evident from the design:

- **Overlapping binding is not resolved** — TFs with similar motifs such as **HNF1A and HNF4A** are hard to separate, which is a motif-identifiability limit no amount of training data on expression fixes.
- **RE–TG predictions trail supervised CRISPRi-trained models**, by a margin the paper reports.
- **Perturbations are limited to TFs**: signalling, post-translational regulation and protein–protein interactions are not modelled, so a knockdown acting through a kinase cascade is outside the model.
- **The accessibility target is topic-denoised**, so the network is fitted to a smoothed version of the data.
- **500 bp windows** around peaks are far narrower than the backbones' native context, so most of the long-range capability that makes Enformer and Borzoi valuable is **not used** — a tension worth raising.
- **Simulated single-cell profiles** for the ENCODE arm are not real single cells.
- **Iteration count** in perturbation propagation is a free parameter without time units.

---

## Understanding questions

**Q1.** Why is expression-only GRN inference under-determined, and what does a sequence model add?

<details>
<summary>Show answer & key points</summary>

**Answer.** Because a correlation between a transcription factor's expression and a target gene's is equally compatible with several distinct explanations. The TF may regulate the target directly, which is the hypothesis of interest; it may regulate it indirectly through an intermediate, producing the same correlation; both may respond to a shared upstream driver; or both may simply be markers of the same cell type, co-varying because the cell type varies. The last is the dominant confounder in single-cell data, since cell type is the largest axis of expression variation, so any two genes expressed in the same type will correlate whether or not any regulatory relationship exists between them. Methods in the SCENIC family therefore add priors such as motif enrichment, chromatin accessibility and genomic distance to break the tie, but those priors are coarse, since motif presence is usually assessed by matching a consensus string. A sequence-to-function model knows something none of this captures: trained at scale on how DNA determines regulatory output, it has learned not merely whether a motif's consensus is present but how surrounding sequence context, motif affinity, spacing and co-occurring motifs modulate the effect, which is exactly the information needed to decide whether a given TF can act on a given region. That information is unavailable in principle to any method reasoning over expression tables. The difficulty is that the sequence model is the wrong shape for the task, since it maps sequence to tracks, has no notion of TFs as objects, does not know which TFs are expressed in which cell, and emits no network, so the contribution is the surgery that converts one into the other.

**Key points:** names the four competing explanations of a TF-target correlation; identifies cell type as the dominant confounder since it is the largest variation axis; SCENIC-family priors are coarse, typically consensus matching; S2F models learn context, affinity, spacing and motif co-occurrence, which is precisely the can-it-bind question; that information is unavailable to expression-table methods; the S2F model is the wrong shape, so the conversion is the contribution.

</details>

**Q2.** Write down the factorisation of TF activity and explain why it matters.

<details>
<summary>Show answer & key points</summary>

**Answer.** TF activity at a region in a cell is proportional to the product of a sequence-derived binding potential for that TF at that region and that TF's expression in that cell. The binding potential depends only on sequence, so it is identical across all cells, and the expression term depends only on the cell, so the product is the only cell-specific quantity. The factorisation encodes a real biological statement, namely that a transcription factor regulates a region only if the region can be bound, which sequence determines, and the factor is actually present, which expression determines, and either condition failing abolishes the activity. Its practical importance is that one sequence model serves every cell type without needing a per-cell-type output head, because cell identity enters through the expression vector rather than through an index into a trained output layer, which is exactly the conditioning-as-input pattern that recurs throughout the course in contrast to output indexing. The consequence is that a cell type never seen in training is handled by supplying its TF expression vector, so generalisation across cell types is structural rather than requiring retraining. Enhancer activity is then formed by combining these TF activities across peaks, and a separate variational module maps active regions to the genes they drive through region-to-gene weights. The limitation implicit in the factorisation is that it treats binding as independent of chromatin state beyond what the sequence model infers and ignores post-translational regulation, so a factor that is expressed but inactive because it is unphosphorylated or sequestered will be treated as active.

**Key points:** activity is binding potential times TF expression, with the first sequence-only and invariant across cells and the second cell-only; the biological statement that both can-bind and is-present are required; one model serves all cell types since identity enters as input not index, the conditioning-as-input pattern; unseen cell types need only an expression vector; activities combine across peaks and a variational module gives region-to-gene weights; the limitation of ignoring post-translational state.

</details>

**Q3.** Describe the two-stage fitting and why stage two is needed.

<details>
<summary>Show answer & key points</summary>

**Answer.** In the first stage the pretrained sequence backbone is fine-tuned jointly with the TF-to-region head and the variational network module, supervised by the two targets of gene expression and chromatin accessibility. In the second stage the backbone is frozen, the binding potentials are recomputed with that frozen backbone, and the region-to-gene weights are re-optimised against the targets. The second stage exists because of an identifiability problem in the first. Binding potentials and region-to-gene weights multiply together along the path from sequence to predicted expression, so an error in a binding potential can be compensated exactly by a corresponding adjustment in a region-to-gene weight, leaving the training loss unchanged while both parameters are individually wrong. Joint optimisation therefore has a continuum of equally good solutions, and nothing in the loss selects the one in which each parameter means what it is supposed to mean, which matters here because the parameters are the scientific output rather than internal machinery. Freezing the sequence side and re-solving the downstream weights given fixed binding potentials removes that freedom and pins the weights down conditional on a fixed sequence-side solution, improving identifiability of the quantities that will be interpreted. This is the same concern that arises when main effects and interaction terms trade against each other in a bilinear perturbation model, and the remedy is the same in kind: fix one component and re-solve the other, rather than trusting a joint optimum to allocate credit correctly. The residual caveat is that identifiability is improved rather than guaranteed, since the frozen binding potentials are themselves one of many solutions from stage one.

**Key points:** stage one jointly fine-tunes backbone, TF-region head and variational module against expression and accessibility; stage two freezes the backbone, recomputes binding potentials and re-optimises region-to-gene weights; the reason is multiplicative trade-off between the two parameter sets leaving loss unchanged while both are wrong; this matters because the parameters are the scientific output; freezing and re-solving pins one conditional on the other; parallels the main-effect/interaction identifiability issue; identifiability improved, not guaranteed.

</details>

**Q4.** What exactly does "causal" mean here?

<details>
<summary>Show answer & key points</summary>

**Answer.** It means that the fitted network functions as a simulator which can be intervened upon, and that its simulated interventions have been checked against real ones, not that the model was trained on interventional data or that its edges are guaranteed causal. The mechanism is that a transcription factor knockdown is simulated by zeroing that factor's expression and propagating the change through the fixed learned weights for several iterations, so that effects cascade through the network and indirect consequences appear, with the resulting predictions compared against experimental perturbation data such as a SOX10 knockdown. Three things are genuinely supported by this. The network supports mechanistic simulation rather than only scoring associations, and its simulated knockdowns agree to some degree with real ones. Its edges are sequence-grounded, meaning they encode the mechanistic claim that a factor can bind a region rather than merely that two genes co-vary. And the iterative propagation captures indirect effects that a one-step model would miss. Three things are not supported. Agreement on held-out knockdowns is evidence for causal structure, not proof, since a model can predict intervention outcomes correctly while misattributing them among edges. Sequence establishes that a factor can bind, not that it does bind in a particular cell, so individual edges may not be realised. And the dynamics are not validated, since the number of propagation iterations is a free parameter with no correspondence to physical time. The defensible summary is that this is a mechanistic, sequence-grounded, perturbable model whose causal claims rest on predicting unseen interventions, which is the strongest evidence available short of training on interventions and remains weaker than direct CRISPR interference.

**Key points:** causal means simulatable and validated against real interventions, not trained on them; the mechanism of zeroing TF expression and iterating propagation through fixed weights, validated against a named knockdown; supported, mechanistic simulation, sequence-grounded edges, indirect effects; unsupported, edge-level causality since prediction can be right with misattributed edges, can-bind versus does-bind, and unvalidated dynamics with iteration as a free parameter; the defensible summary and its ranking against CRISPRi.

</details>

**Q5.** Read the evaluation numbers critically.

<details>
<summary>Show answer & key points</summary>

**Answer.** The TF-to-region result is the strongest and the most directly supportive of the thesis: a correlation of about zero point eight five against ChIP-seq, compared with zero point five eight for a convolutional network trained from scratch, isolates the value of pretraining because the task, the data and the architecture surrounding it are otherwise matched, so the difference is attributable to the pretrained sequence representation. The region-to-gene result is the most revealing: an area under the curve of zero point eight three on K562 CRISPR interference data against zero point nine six for a supervised model trained on such data. That gap quantifies the cost of not using interventional supervision, and reporting it is good practice, since many papers would have omitted the supervised comparator. The TF-to-target ranking, with average areas under the curve around zero point six across sixty-three knockdown experiments, is modest and should be described as such: that level is far from usable for confident claims about individual edges, though it may support aggregate enrichment analyses. Held-out expression and accessibility correlations around zero point four one and zero point four six are unremarkable in absolute terms and need calibration against what is achievable, since prediction of these targets is noisy. The sequence-variant results are the most scientifically interesting, with a correlation of zero point seven four for IRF4 and zero point eight one to zero point nine seven for three synthetic enhancers, because changing the sequence and predicting the consequence is a genuinely interventional test on the input side, and strong agreement on synthetic enhancers, which cannot have been memorised, shows the sequence grounding is real rather than an artefact of the training distribution.

**Key points:** the TF-RE comparison against a from-scratch CNN isolates pretraining value, 0.85 versus 0.58; the RE-TG gap, 0.83 versus a supervised 0.96, quantifies the cost of lacking interventional supervision and is creditably reported; TF-TG around 0.6 is modest and unusable for single-edge claims; held-out correlations need calibration against achievable ceilings; variant results are interventional on the input side, with synthetic enhancers ruling out memorisation.

</details>

**Q6.** Why use 500 bp windows with Enformer and Borzoi backbones?

<details>
<summary>Show answer & key points</summary>

**Answer.** It is a tension in the design worth raising directly. Enformer and Borzoi are valuable primarily because of their range, roughly two hundred kilobases and half a megabase respectively, which is what allows distal enhancers to reach a promoter and is the whole reason those models superseded earlier short-context predictors. Restricting input to five hundred base pairs centred on a peak discards essentially all of that capability and uses the backbones only as local motif-grammar encoders. There are defensible reasons. The quantity being computed is a TF-to-region binding potential, which is genuinely local, since whether a factor can bind a region depends on sequence at and immediately around the site rather than on what lies a hundred kilobases away; long-range information is handled elsewhere in the architecture, by the region-to-gene weights that link regions to genes; and training is far cheaper with short windows, which matters when fine-tuning a large backbone jointly with other modules. The cost is that pretrained weights optimised for long-range aggregation are being applied to a regime far from the one they were trained for, so part of the pretrained representation may be unused or actively mismatched, and a smaller local-context model pretrained appropriately might perform as well, which would weaken the specific claim that transfer from these models is what helps. The resolving experiment is an ablation over window width, holding everything else fixed, to see whether performance improves with context; if it is flat, the backbones are being used as motif encoders and the paper's framing should be adjusted accordingly.

**Key points:** the backbones' value is range, ~200 kb and ~500 kb, which a 500 bp window discards; defensible because binding potential is local, long-range is handled by region-to-gene weights, and training is cheaper; the cost is a regime mismatch, with pretrained long-range machinery possibly unused; a smaller appropriately pretrained local model might match it, weakening the transfer claim; the resolving ablation is a window-width sweep, with a flat curve implying motif-encoder use.

</details>

**Q7.** Why is accessibility topic-denoised, and what does that cost?

<details>
<summary>Show answer & key points</summary>

**Answer.** Because raw single-cell ATAC is an extremely poor regression target. Each cell carries at most two copies of a locus, so a region is observed as present or absent rather than quantitatively, and profiles are roughly ninety-nine per cent zero, which means a zero conflates a closed region with an open region that simply was not captured. Fitting a model to predict raw fragments therefore asks it to predict a largely stochastic binary outcome, and the achievable correlation is bounded by sampling noise rather than by the model. Topic modelling with cisTopic factorises the cell-by-region matrix into a small number of topics and reconstructs a denoised, continuous accessibility estimate, which gives the model a learnable target whose variation is dominated by signal rather than by capture chance. The cost is that the target is now the output of another model, so the network is fitted to a smoothed version of the data and inherits the topic model's assumptions: the number of topics is a user choice, structure that cisTopic treats as noise is invisible to everything downstream, and any bias in the factorisation propagates into the inferred network. There is also a subtler circularity risk, since topics are derived from co-accessibility across cells and the network being learned is partly about co-regulation, so the target may already encode some of the structure the model is credited with discovering. The appropriate controls are a sensitivity analysis over the number of topics, evaluation against raw fragments as well as denoised values so the reader can see both, and a check that key conclusions survive a different denoising method.

**Key points:** scATAC is near-binary and ~99% zero, so a zero conflates closed with uncaptured and raw fragments are a noise-bounded target; cisTopic gives a continuous denoised target dominated by signal; the cost is fitting to another model's output, with topic number a user choice and discarded structure invisible; the circularity risk that topics encode co-accessibility, which is part of what the network should discover; controls are topic-number sensitivity, dual evaluation against raw and denoised, and an alternative denoiser.

</details>

**Q8.** HNF1A and HNF4A cannot be separated. What kind of limit is that?

<details>
<summary>Show answer & key points</summary>

**Answer.** It is an identifiability limit rooted in the input rather than a capacity limit of the model, and the distinction matters because the remedies differ entirely. Two factors whose recognition sequences are similar will produce similar binding potentials at the same regions, because the binding potential is computed from sequence alone, so no amount of additional training data or model capacity can separate them when the discriminating information is not present in the sequence being read. The situation worsens when the two are co-expressed, since the expression term that normally supplies cell specificity then fails to distinguish them either, and both components of the factorisation are degenerate simultaneously. The consequence for interpretation is that an edge attributed to one of them should be read as attributed to the family, and any downstream biological claim naming a specific factor is unsupported in such cases, which should be reported rather than left to the reader to discover. The remedies all involve adding information the sequence does not contain. Factor-specific ChIP-seq distinguishes them empirically where it exists. Cell types or conditions in which only one of the pair is expressed break the degeneracy through the expression term. Perturbation experiments knocking down one and not the other give direct discrimination. And fine differences in flanking preference or co-factor requirements can sometimes be learned if training includes contexts where the two factors' targets diverge. The general lesson is that model-based attribution is bounded by what the input can distinguish, which is the same reason attribution maps on sequence models cannot assign an effect between two overlapping motifs.

**Key points:** an identifiability limit in the input, not a capacity limit, so more data or parameters do not help; similar motifs give similar sequence-derived binding potentials; co-expression makes the expression term degenerate too, so both factorisation components fail together; edges should be attributed to the family and specific-factor claims flagged as unsupported; remedies add information, naming factor-specific ChIP-seq, discordant-expression contexts, perturbation, and divergent-target training; the general bound on model-based attribution.

</details>

**Q9.** Where does DeepSCENIC sit on the evidence scale for enhancer–gene links?

<details>
<summary>Show answer & key points</summary>

**Answer.** Between correlation-based resources and interventional data, closer to the mechanistic end than most predictive methods. Purely correlative links, such as those from imputed epigenomic compendia, are derived from co-variation of element activity with gene expression across biosamples, which is the weakest evidence because both quantities are downstream of cell identity and any element open where a gene is expressed will correlate regardless of causal relationship. Activity-by-contact models are a step up, since they are predictive but mechanistic, combining an element's activity with its contact frequency with the promoter, which encodes an actual hypothesis about how enhancers work. DeepSCENIC adds a different kind of mechanism on the upstream side, grounding the transcription-factor-to-region edge in sequence so that an edge asserts that a factor can bind a region, and making the whole network perturbable so that predictions about interventions can be generated and tested. CRISPR interference remains the only interventional evidence, silencing one element and measuring the effect on one gene, and it is the standard against which the others are calibrated, which is exactly what the reported region-to-gene comparison does when it places this method at an area under the curve of zero point eight three against a CRISPRi-supervised model's zero point nine six. The practical reading is that these form a pipeline rather than a competition: registries supply candidate elements, correlative resources and activity-by-contact generate and rank hypotheses, sequence-grounded perturbable networks add mechanism and simulate interventions, and CRISPR interference tests the links that matter. The appropriate claim for any method in the middle of that chain is prioritisation, not establishment.

**Key points:** places correlative links lowest, confounded by cell identity since both sides are downstream of it; ABC is predictive but mechanistic via activity and contact; DeepSCENIC grounds the TF-region edge in sequence and makes the network perturbable; CRISPRi is the only interventional standard and is what calibrates the others, as the 0.83 versus 0.96 comparison shows; the pipeline reading from registries through hypothesis generation to testing; methods in the middle claim prioritisation, not establishment.

</details>
