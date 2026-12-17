# Genie 3: Atomistic SE(3)-Equivariant Diffusion for Protein Design

**Paper:** "Fast and Ultra-Capable Protein Design: Advancing the Frontier Through Atomistic SE(3)-Equivariance with Genie 3", bioRxiv 2026.05.01.722168.
**Lecture link:** Protein structure and design — the generative counterpart to [AlphaFold 2](papers/alphafold2.md) and [AlphaFold 3 / Boltz-2](papers/alphafold3-boltz2.md). Compare [SeedProteo](papers/seedproteo.md), [PIDiff](papers/pidiff.md).
**Keywords:** protein design, diffusion model, SE(3)-equivariance, branched polymer, Frenet-Serret frames, Invariant Point Attention, motif scaffolding, binder design, unconditional generation, hallucination, BindCraft, in silico oracle, length generalisation, low-temperature sampling, Nipah glycoprotein

> **🔑 INPUT → OUTPUT**
>
> | | Specification |
> |---|---|
> | **Task** | Generate protein **structures**: unconditional, **motif scaffolding** (build a protein around a fixed functional motif), and **binder design** (build a protein that binds a given target) |
> | **Representation** | Protein as a **branched polymer** — backbone traced by Cα atoms, **sidechains get their own frames**; known segments such as motifs carry **full atomistic sidechains**, scaffold residues are **backbone-only**. Frames built by the **Frenet-Serret** construction |
> | **Forward process** | Gaussian noise added to **point clouds**, cosine schedule, **1,000 steps** |
> | **Denoiser** | **Input embedder** → **latent transformer** (single and pair representations updated **bidirectionally** every layer, plus **global tokens**) → **SE(3)-equivariant decoder** using **Invariant Point Attention** |
> | **Speed** | Low-temperature sampling cuts **1,000 → 100** steps, ~**10×** faster; the advantage holds after normalising for runtime |
> | **Wet-lab result** | **Nipah NiV-G**: 200 designs → 34 passed in silico filtering → top 8 by Boltz-2 ipSAE submitted → **8/8 expressed**, **1 bound at K_D ≈ 92 nM** (1/8 hit rate) |

> **TL;DR.** Two approaches to protein design have coexisted uneasily. **Hallucination** methods optimise a sequence against an in-silico oracle such as AlphaFold until the oracle is satisfied — they work, but are expensive. **Generative** models sample directly and are fast, but had lower success rates. Genie 3 closes that gap, and the mechanism is a **representation** choice: treat the protein as a branched polymer and keep **SE(3)-equivariance**, which means the model never has to learn that rotating a protein does not change it.

> **🧭 HOW TO USE THIS.** The page for **equivariance as an inductive bias** and for honest reading of design success rates. Be ready to (i) explain what SE(3)-equivariance buys and why it is a data-efficiency argument, (ii) describe the branched-polymer representation and why motifs get sidechains, (iii) define the generation-hallucination gap, and (iv) read the Nipah numbers with the right caveats — including the authors' own.

---

## 0. Equivariance, and why it is the central idea

🧮 **The symmetry.** A protein structure has no privileged position or orientation: rotate and translate it and it is the same protein. The group of rotations and translations in 3D is **SE(3)**.

🧮 **Two ways a model can respect this.**

| Approach | Mechanism | Cost |
|---|---|---|
| **Learn it** | Train with random rotation/translation **augmentation**, so the model sees each structure in many orientations and learns the invariance | Spends capacity and data on learning something already known; never exact |
| **Build it in** (equivariant architecture) | Architecture guarantees that rotating the input rotates the output correspondingly | Constrains the architecture; harder to design |

⚖️ **The paper's argument is a data-efficiency one, and that is what makes it interesting.** Because equivariance is built in, **no augmentation is needed**, so every training example teaches structure rather than teaching orientation. The authors frame this as making **atomistic reasoning compatible with data efficiency** — atomistic detail multiplies the number of coordinates, which would normally demand more data, and equivariance is what pays for it.

🧮 **Where the equivariance lives: Invariant Point Attention.** IPA, introduced in AlphaFold 2, attends in a way that depends only on **relative** geometry between residue frames, so the result is unchanged by a global rotation or translation. **Recognising IPA as the component that carries equivariance connects this page directly to the AlphaFold pages**, and is the kind of cross-link worth being able to make.

---

## 1. The branched-polymer representation

🧮 **The representation, and the reasoning behind each choice.**

| Element | Treatment | Why |
|---|---|---|
| **Backbone** | Traced by **Cα** atoms | The polymer's path; sufficient to define a fold |
| **Sidechains** | Get their **own frames**, hence "branched" polymer | Sidechains branch off the backbone, so a tree-like geometry matches the molecule |
| **Known segments (motifs)** | **Full atomistic sidechains** | A functional motif's chemistry *is* its sidechains — an enzyme active site or a binding epitope is defined by specific atoms in specific positions |
| **Scaffold residues** | **Backbone-only** | Their job is to hold the motif in place; their identity is decided later by sequence design |
| **Frames** | **Frenet-Serret** construction | Builds a local coordinate frame from the curve itself — tangent, normal, binormal — so frames come from geometry rather than from atom-naming conventions |

⚖️ **The asymmetric treatment is the clever part, and worth being able to defend.** Representing everything atomistically would be expensive and largely wasted, since scaffold sidechains are not yet determined. Representing nothing atomistically loses the chemistry that makes a motif functional. **Giving atomistic detail only where function lives puts the model's capacity where it matters** — which is the same principle as predicting only the genes you ask about ([DeepSpot-M](papers/deepspot-m.md)) or representing only the condition you need.

---

## 2. The generation–hallucination gap

🧮 **Hallucination**, as in BindCraft: start from a sequence, run a structure predictor, score how well it matches the design goal, and **optimise the sequence against that oracle**. It succeeds often — because it is **directly optimising the thing being measured** — but each design costs many oracle evaluations, making it expensive.

🧮 **Generation**: a diffusion model samples a structure in one pass (or a few hundred denoising steps). Fast, but historically lower success rates.

⚖️ **And the uncomfortable observation underneath both.** Success is usually measured by an **in silico filter** — does a structure predictor think this binds? Hallucination optimises *against* that filter, so it is **advantaged by construction** when evaluated by it. **A fair comparison must either use an oracle different from the one optimised against, or go to the wet lab**, which is why the Nipah experiment matters more than any benchmark number.

🧮 **The reported results:**

| Task | Result |
|---|---|
| **Binder design**, 10 problems, fixed budget of 200 designs | Genie 3 most successes on **7**; BindCraft leads on **3** |
| **Motif scaffolding** (MotifBench) | Solves as many problems as the best other method (Protpardelle-1c), with a **higher score** |
| **Unconditional generation** | Matches or beats Ambient and La-Proteina on short monomers; **exceeds them on long ones (300–800 residues)** despite training only on structures **up to 256 residues** |

⚖️ **The length-generalisation result is the most interesting of the three.** Training to 256 residues and performing well at 800 means the model learned something **local and compositional** about protein geometry rather than memorising global folds of a given size — which is what an equivariant, polymer-based representation would predict, since the local rules of chain geometry do not change with length. **This is the strongest evidence that the inductive bias is doing the work.**

---

## 3. The wet-lab result, read carefully

**Nipah NiV-G**: 200 designs → **34** passed the in silico filter → top **8** by Boltz-2 ipSAE submitted → **8/8 expressed**, **1 bound**, K_D ≈ **92 nM**. A **1/8 hit rate**.

🧮 **What is genuinely strong here.** All eight expressed, which is not trivial — designed proteins frequently fail to fold or are insoluble. A ~92 nM binder against a target with **minimal structural or biophysical characterisation** is a real result, and the target was chosen by an external competition rather than by the authors.

⚖️ **What to hold back, and the authors say this themselves.** They caution that comparison hit rates for other tools came from **groups with varying expertise**, so cross-tool hit-rate comparisons are unreliable. Add to that: **n = 8** is a very small sample, so 1/8 has enormous uncertainty — the 95% interval spans roughly 0.3% to 53%. And the 8 were selected by **Boltz-2 ipSAE**, so the pipeline's success depends on that filter as much as on the generator; a different filter over the same 200 designs might have yielded differently. **The honest claim is a working binder from a modern generative pipeline, not a calibrated hit rate.**

---

## Limitations

The authors list the first two:

- **Evaluation depends on structure predictors** that are imperfect at scoring complexes and alternate conformations — so both the in silico filter and the benchmark metrics inherit that imperfection.
- **Target structures are assumed to match the bound state**, ignoring **induced fit** — many targets change conformation on binding, and a binder designed against the unbound structure may not fit the bound one.
- **Small wet-lab n**, so hit rates are not calibrated.
- **Hit-rate comparisons across tools confound tool with operator expertise.**
- **Binding is not function**: a 92 nM binder may neutralise, do nothing, or bind the wrong epitope.
- The authors suggest future work on **experimental feedback** and on **designing against unknown conformations**.

---

## Understanding questions

**Q1.** What does SE(3)-equivariance buy, and why is it a data-efficiency argument?

<details>
<summary>Show answer & key points</summary>

**Answer.** A protein structure has no privileged position or orientation, since rotating and translating it leaves the same protein, and the group of rotations and translations in three dimensions is SE(3). A model can respect that symmetry in two ways. It can learn it, by training with random rotation and translation augmentation so that each structure is seen in many orientations, which works but spends capacity and training examples on learning something already known and never achieves the symmetry exactly. Or it can have the symmetry built into the architecture, so that rotating the input provably rotates the output correspondingly, which requires more careful design but makes augmentation unnecessary. The data-efficiency argument follows directly: with equivariance built in, every training example teaches something about structure rather than about orientation, so the effective amount of information extracted per example is higher. That matters here specifically because the paper moves to atomistic detail, which multiplies the number of coordinates the model must handle and would normally demand correspondingly more data; the authors' framing is that equivariance is what makes atomistic reasoning compatible with data efficiency, so the two choices are linked rather than independent. The component carrying the equivariance is Invariant Point Attention, introduced in AlphaFold 2, which attends using only relative geometry between residue frames so that the computation is unchanged by any global rotation or translation, which is a useful cross-link because it identifies the same machinery serving prediction and generation.

**Key points:** SE(3) is rotations and translations, under which a structure is unchanged; learning the symmetry via augmentation spends capacity and data and is never exact; building it in makes augmentation unnecessary; the efficiency argument is that each example then teaches structure rather than orientation; it is linked to the atomistic move, which multiplies coordinates and would otherwise demand more data; IPA carries the equivariance via relative geometry between frames, connecting to AlphaFold 2.

</details>

**Q2.** Describe the branched-polymer representation and defend the asymmetric treatment.

<details>
<summary>Show answer & key points</summary>

**Answer.** The protein is represented as a branched polymer: the backbone is traced by its alpha carbons, giving the chain's path, and sidechains receive their own frames, which is what makes the polymer branched rather than linear, since sidechains branch off the backbone and a tree-like geometry matches the molecule's actual topology. Local coordinate frames are constructed by the Frenet-Serret method, which builds a tangent, normal and binormal from the curve itself, so the frames derive from geometry rather than from atom-naming conventions. The asymmetry is that known segments such as functional motifs are represented with full atomistic sidechains while scaffold residues are backbone-only. The defence is that these two classes of residue have different jobs. A functional motif's chemistry is its sidechains: an enzyme active site or a binding epitope is defined by specific atoms held in specific relative positions, so representing it without sidechains discards exactly what makes it functional. Scaffold residues, by contrast, exist to hold the motif in the right geometry, and their identities are decided later by sequence design, so modelling their sidechains atomistically would spend capacity on coordinates that are not yet determined and will be chosen by a different method anyway. Representing everything atomistically would therefore be expensive and largely wasted, while representing nothing atomistically would lose the chemistry that matters, so allocating atomistic detail only where function lives puts capacity where it counts. That is the same principle as computing only the outputs that were asked for rather than a fixed exhaustive set.

**Key points:** backbone traced by Cα for the chain path; sidechains get their own frames, making it branched and matching molecular topology; Frenet-Serret frames derive from the curve rather than atom naming; motifs get full sidechains because a motif's chemistry is its sidechains, naming active sites and epitopes; scaffold residues are backbone-only since their job is geometry and their identity is set later by sequence design; full atomistic everywhere is wasteful and none loses function, so detail goes where function lives.

</details>

**Q3.** Define the generation-hallucination gap and the evaluation problem underneath it.

<details>
<summary>Show answer & key points</summary>

**Answer.** Hallucination methods start from a sequence, run a structure predictor on it, score how well the predicted structure matches the design goal, and optimise the sequence against that oracle, iterating until the oracle is satisfied. They succeed frequently, for the straightforward reason that they directly optimise the quantity being measured, but each design requires many oracle evaluations and is therefore computationally expensive. Generative models instead sample a structure directly, through a few hundred denoising steps, which is far faster but has historically achieved lower success rates, and closing that gap is the stated aim. The evaluation problem underneath is that success in this field is usually measured by an in silico filter, namely whether a structure predictor judges that the design binds its target. Hallucination methods optimise against exactly such a filter, so when evaluated by one they are advantaged by construction, and a reported success-rate comparison between a hallucination method and a generative model partly measures how closely the evaluation oracle resembles the optimisation oracle rather than how good the designs are. A fair comparison therefore requires either an oracle different from the one optimised against, which is only partially satisfactory since predictors share failure modes, or experimental validation in the wet lab, which is why a reported binding result carries more weight than any benchmark number. The same reasoning explains why the authors' caution about cross-tool hit rates matters, since those rates come from groups with differing expertise and differing filters.

**Key points:** hallucination optimises a sequence against a structure-predictor oracle, succeeding often because it optimises what is measured, at high computational cost; generation samples directly, faster but historically less successful; the evaluation problem is that success is measured by in silico filters, so hallucination is advantaged by construction when judged by one; fair comparison needs a different oracle, imperfect since predictors share failure modes, or wet-lab validation; this is why binding results outweigh benchmark numbers and why cross-tool hit-rate comparisons are unreliable.

</details>

**Q4.** Why is the length-generalisation result the most interesting?

<details>
<summary>Show answer & key points</summary>

**Answer.** Because it is evidence about what the model learned rather than about how well it scores. The model was trained only on structures up to two hundred and fifty-six residues, yet matches or beats competitors on short monomers and exceeds them on long ones in the three hundred to eight hundred residue range, which is well outside its training distribution. A model that had memorised global folds characteristic of particular sizes could not do this, because the folds at eight hundred residues are not present in training at any size; what transfers must therefore be something local and compositional about protein geometry, such as how a chain continues, how secondary structure elements pack and how frames relate to their neighbours, which are rules that do not change with chain length. That is precisely what an equivariant, polymer-based representation would predict, since equivariance means the model reasons about relative geometry rather than absolute position and the branched-polymer view treats the protein as a chain with local structure rather than as a global object of fixed extent. The result is therefore the strongest available evidence that the inductive bias is doing the work rather than scale or tuning, which is a stronger and more transferable claim than winning a benchmark, because an architectural advantage grounded in a correct symmetry should persist whereas a tuning advantage erodes. The appropriate caution is that performance at length was assessed by the same structure-predictor-based metrics whose reliability on large and unusual structures is itself uncertain, so the result would be stronger with experimental confirmation on a long design.

**Key points:** trained only to 256 residues yet strong at 300–800, far outside the training distribution; memorised global folds cannot explain it since those folds are absent from training; what transfers must be local and compositional geometry, chain continuation, packing and frame relations, which are length-invariant; this is what equivariance plus a polymer representation predicts, since reasoning is relative and local; evidence that the inductive bias rather than scale does the work, a more transferable claim; caution that the metrics rely on structure predictors uncertain at length.

</details>

**Q5.** Read the Nipah result honestly.

<details>
<summary>Show answer & key points</summary>

**Answer.** From two hundred designs, thirty-four passed an in silico filter, the top eight by a structure-predictor-based score were submitted, all eight expressed, and one bound with a dissociation constant of about ninety-two nanomolar, giving a one-in-eight hit rate. What is genuinely strong is that all eight expressed, which is not trivial since designed proteins frequently fail to fold or prove insoluble, and that a binder in the tens of nanomolar range was obtained against a target with minimal structural or biophysical characterisation, chosen by an external competition rather than by the authors, which removes the usual concern that an easy target was selected. What should be held back is equally specific. The authors themselves caution that comparison hit rates for other tools came from groups with varying expertise, so cross-tool hit-rate comparisons confound the tool with the operator. The sample is eight, so one success carries enormous uncertainty and the interval around a one-in-eight rate spans from under one per cent to above half, meaning the number should not be treated as a calibrated rate at all. And the eight were selected from thirty-four by a particular scoring function, so the pipeline's outcome depends on that filter as much as on the generator, and a different filter applied to the same two hundred designs might have produced a different result, which means the experiment validates the pipeline rather than isolating the generative model. The defensible claim is therefore that a modern generative pipeline produced a working binder against a poorly characterised target, not that its hit rate is known.

**Key points:** gives the funnel, 200 designs, 34 filtered, 8 submitted, 8 expressed, 1 bound at ~92 nM; strong because expression is non-trivial and the target was externally chosen and poorly characterised; the authors' own caution that cross-tool rates confound operator expertise; n = 8 makes the rate uncalibrated with a very wide interval; selection by a particular scoring function means the pipeline rather than the generator was validated; the defensible claim is a working binder, not a known hit rate.

</details>

**Q6.** Why does the induced-fit limitation matter?

<details>
<summary>Show answer & key points</summary>

**Answer.** Because the design procedure assumes the target's structure in the bound state is the structure it was given, and for many targets that is false. Proteins frequently change conformation on binding, with loops rearranging, side chains repacking and in some cases whole domains shifting, so a binder designed to complement the unbound structure may not complement the structure the target actually adopts when a partner approaches, and the design can fail despite being geometrically excellent against the input. The problem is worse for targets that are poorly characterised, which are precisely the interesting ones, since an experimentally determined structure may exist only in one state or may be a model rather than a measurement. It also interacts with the evaluation problem, because the in silico filters used to select designs are themselves structure predictors that are imperfect at scoring complexes and alternate conformations, so a design that would induce a conformational change is unlikely to be scored correctly either, meaning the pipeline is blind to the phenomenon at both the design and the selection stage. The authors identify designing against unknown conformations as future work, which is the right framing. Practical responses include designing against an ensemble of conformations rather than a single structure, where molecular dynamics or multiple experimental structures can supply one; prioritising rigid targets or rigid epitopes where induced fit is less likely; and incorporating experimental feedback so that failures inform the next round, which the authors also propose and which converts a one-shot design problem into an iterative one.

**Key points:** the method assumes the given structure is the bound state, which is false where binding induces conformational change in loops, side chains or domains; a geometrically excellent design against the unbound state may not fit the bound one; worse for poorly characterised targets with single-state or modelled structures, which are the interesting ones; it compounds the evaluation problem since filters are also poor at alternate conformations, leaving the pipeline blind at both stages; responses of ensemble design, rigid-target prioritisation and experimental feedback making design iterative.

</details>

**Q7.** Why does the speed result matter for a fair comparison?

<details>
<summary>Show answer & key points</summary>

**Answer.** Because the generation-versus-hallucination comparison has always had a cost dimension, and ignoring it misstates both sides. Hallucination methods succeed partly by spending computation, running many oracle evaluations per design, so comparing success rates at equal design counts flatters them by hiding that each of their designs cost far more. Conversely a generative model that is fast but less accurate may still be preferable in practice, because one can simply generate more candidates and filter, so raw success rate per design is the wrong figure of merit for a pipeline whose downstream stage is selection. The paper addresses this directly in two ways. It reports binder design at a fixed budget of two hundred designs rather than at unlimited budget, which makes the comparison a per-budget one. And it introduces a low-temperature sampling scheme that reduces the number of denoising steps from one thousand to one hundred, roughly a tenfold reduction in sampling time, and states that the advantage holds after normalising for runtime, which is the comparison that matters since it asks what each method achieves per unit of compute rather than per design. The general principle worth stating is that any method whose output is filtered downstream should be evaluated on yield per unit cost rather than on success per sample, because cheap-and-numerous can beat expensive-and-accurate once a filter is in the loop. The residual caveat is that the filter itself costs compute and has its own false-negative rate, so a complete accounting would include filtering cost and the designs it wrongly discards.

**Key points:** hallucination succeeds partly by spending computation, so equal-design-count comparisons hide its cost; a fast weaker generator can win in practice since more candidates can be generated and filtered; the paper uses a fixed 200-design budget and reports runtime-normalised comparisons; low-temperature sampling cuts 1,000 steps to 100 for roughly tenfold speedup with the advantage holding after normalisation; the principle that filtered pipelines should be judged on yield per unit cost, not success per sample; the caveat that filtering cost and false negatives belong in the accounting.

</details>

**Q8.** Binding is not function. What follows for how such results should be reported?

<details>
<summary>Show answer & key points</summary>

**Answer.** That a measured affinity is the beginning of a validation rather than its conclusion, and reporting should make clear which question has been answered. A binder with a dissociation constant in the tens of nanomolar has been shown to associate with its target in vitro, which demonstrates that the design procedure produced a molecule with real, specific-looking affinity, and that is a genuine achievement given how many designs fail even to fold. It does not establish where on the target the binder sits, which matters because binding the wrong epitope is common and a binder occupying a non-functional surface will have no biological effect; nor that the interaction is specific, since affinity for the intended target does not exclude affinity for others, and off-target binding is what makes many candidates useless; nor that binding produces any functional consequence, since for a viral glycoprotein the question is neutralisation, which requires blocking the receptor interaction or fusion machinery rather than merely adhering. Reporting should therefore distinguish these explicitly: affinity, epitope, specificity against a counter-screen, and functional activity in a relevant assay are four separate claims with four separate experiments, and a paper demonstrating the first should say so rather than letting a reader infer the rest. The same discipline applies to in silico results, where a predicted complex establishes a geometric hypothesis and nothing about function. For design methods specifically this matters because success rates quoted as binders found are not comparable across papers unless they all mean the same stage of validation.

**Key points:** affinity shows association in vitro and that the design folded, which is genuine given typical failure rates; it does not establish epitope, since wrong-epitope binders have no effect; nor specificity, since off-target binding undermines utility; nor function, which for a viral glycoprotein means neutralisation by blocking receptor engagement or fusion; report affinity, epitope, counter-screened specificity and functional activity as four separate claims with four experiments; in silico complexes are geometric hypotheses only; quoted success rates are incomparable unless the validation stage matches.

</details>

**Q9.** Design the evaluation that would settle generative versus hallucination design.

<details>
<summary>Show answer & key points</summary>

**Answer.** It must avoid the oracle circularity and must be budgeted in compute rather than in designs. I would fix a total compute budget per method rather than a design count, since hallucination spends far more per design and a per-design comparison hides that, and then let each method produce as many candidates as that budget allows. Selection would use a filter chosen in advance and different from any oracle a method optimised against, with the filter identical for all methods so that the selection stage does not advantage one; ideally several filters would be used and the sensitivity of the ranking to filter choice reported, since a result that flips between filters is a result about filters. Validation would be experimental and blinded where possible, with targets chosen externally rather than by the method developers, spanning a deliberate range of difficulty including rigid and flexible targets so that induced fit can be examined rather than avoided, and with enough designs tested per method that hit rates carry usable confidence intervals, which means far more than eight. All experimental work would be performed by a single group to remove the operator-expertise confound the authors themselves flag. Reporting would separate the four validation stages, expression, affinity, epitope and function, since methods may differ in where they fail. And a crucial control is the trivial baseline: existing natural binders or simple homology-based designs against the same targets, since a generative method must beat what is already obtainable without it. The outcome worth having is not a winner but a map of which method wins per target class and per compute budget.

**Key points:** budget compute rather than designs, since per-design comparison hides hallucination's cost; pre-specified filters different from any optimised oracle, identical across methods, with sensitivity across several filters reported; experimental, blinded, externally chosen targets spanning rigid and flexible to probe induced fit; enough designs for usable confidence intervals, far more than eight; single group performing wet-lab work to remove the operator confound; report expression, affinity, epitope and function separately; include natural or homology-based trivial baselines; the deliverable is a map by target class and budget.

</details>
