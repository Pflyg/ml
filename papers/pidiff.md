# PIDiff: Joint Discrete and SE(3) Diffusion for Protein Interface Design

**Paper:** "Joint Discrete and SE(3) Diffusion for Protein Interface Design" (PIDiff), arXiv 2610.14699v2 (December 2026). Built on PIFormer.
**Lecture link:** Protein design. Compare [Genie 3](papers/genie3.md) (structure generation), [SeedProteo](papers/seedproteo.md) (all-atom binders), [AlphaFold 3 / Boltz-2](papers/alphafold3-boltz2.md) (complex prediction).
**Keywords:** protein-protein complex design, binder co-design, sequence and structure jointly, discrete diffusion, SE(3) diffusion, multimodal diffusion, physicochemical features, PIFormer, mini-binder, antigen-antibody design, interface, fine-tuning

> **🔑 INPUT → OUTPUT**
>
> | | Specification |
> |---|---|
> | **Task** | Design a **binder protein** — **sequence and structure together** — for an **arbitrary target** |
> | **The two modalities** | **Sequence** is **discrete** (20 amino acids); **structure** is **continuous** in SE(3). A single diffusion process cannot handle both |
> | **Method** | **Joint discrete + SE(3) diffusion**, denoising both modalities together, **physicochemically enhanced** |
> | **Backbone** | Built on **PIFormer** |
> | **Applications fine-tuned for** | **Target–mini-binder** complex design, and **antigen–antibody** complex design |

> **TL;DR.** Most design pipelines are **two-stage**: generate a backbone, then choose a sequence that folds into it (ProteinMPNN and relatives). That works, but it is a **factorisation** — it assumes the best sequence for a backbone can be chosen after the backbone is fixed, when in reality the two constrain each other. PIDiff **co-designs**: sequence and structure are denoised jointly. The technical obstacle is that they live in **different kinds of space**, one discrete and one continuous, which is what "joint discrete and SE(3) diffusion" names.

> **🧭 HOW TO USE THIS.** The page for **co-design versus two-stage design**, and for diffusion over mixed data types. Be ready to (i) say why the two-stage factorisation is lossy, (ii) explain why discrete and continuous diffusion differ and how they are combined, (iii) say what "physicochemically enhanced" would have to mean to be more than decoration, and (iv) explain why antibodies are a distinct problem.

---

## 0. Two-stage design and why co-design might beat it

🧮 **The standard pipeline.**

$$\text{target} \;\to\; \underbrace{\text{generate backbone}}_{\text{e.g. RFdiffusion, Genie}} \;\to\; \underbrace{\text{design sequence for that backbone}}_{\text{e.g. ProteinMPNN}} \;\to\; \text{filter by a predictor}$$

**This works, and most wet-lab successes in the field came from it.** The question is what it gives up.

🧮 **What the factorisation assumes.** Writing the joint distribution over sequence $s$ and structure $x$ given target $t$:

$$p(s, x \mid t) \;=\; p(x \mid t)\; p(s \mid x, t)$$

**That decomposition is exact** — any joint factorises this way. The loss comes from how each factor is *modelled*: the backbone generator samples $x$ **without reference to whether a good sequence exists for it**, so it can produce structures that are geometrically excellent and **not designable**. The sequence designer is then handed a backbone it must do its best with.

⚖️ **So the cost is not a mathematical error but a *search* problem**: the first stage explores structure space using a criterion (plausibility, target complementarity) that **omits designability**, and the second stage cannot repair a bad choice. **Co-design lets information flow both ways** — a developing sequence can pull the structure toward designable regions while the structure constrains the sequence.

🧮 **And the honest counter-argument.** The two-stage pipeline's modularity is a real virtue: each component can be improved independently, each is separately benchmarkable, and the sequence designer is a mature, well-validated tool. **Co-design buys joint optimisation and pays in modularity, debuggability, and the ability to swap in a better component.** Whether the trade pays is empirical, and should be judged on wet-lab outcomes rather than on in silico scores, for the reasons set out on the [Genie 3](papers/genie3.md) page.

---

## 1. Why the two modalities need different diffusion

🧮 **Continuous diffusion (structure).** Atom positions live in a continuous space with a group structure, SE(3). Noise is Gaussian; denoising moves points. **Equivariance matters**, so the model's output must rotate when the input does.

🧮 **Discrete diffusion (sequence).** An amino acid is one of twenty symbols. **"Adding Gaussian noise" to a symbol is meaningless.** Discrete diffusion instead corrupts by **transition between states** — a residue is replaced by another, or by a mask token, according to a transition matrix — and the model learns to reverse that process, predicting the distribution over symbols at each position.

| | Structure | Sequence |
|---|---|---|
| **Space** | Continuous, SE(3) | Discrete, 20 states |
| **Corruption** | Gaussian noise on coordinates | Transition to another state or a mask |
| **Denoiser output** | Updated coordinates | A **distribution over amino acids** per position |
| **Symmetry to respect** | SE(3)-equivariance | Permutation of nothing — but sequence order matters |

⚖️ **Combining them is the technical content, and the difficulty is coupling.** Running two independent diffusion processes would not be co-design — it would be two models sharing a clock. **The processes must be coupled so that the current sequence estimate informs structure denoising and vice versa at every step.** That coupling is what makes the model a joint one, and it is the thing to look for in the architecture: **where, concretely, does sequence information enter the structure update?**

🧮 **A subtlety worth raising: the two processes may need different schedules.** Sequence and structure are not equally hard to denoise, and committing to a sequence too early would re-create the two-stage problem in reverse. **How the two noise schedules are aligned is therefore a real design decision**, not a detail.

---

## 2. "Physicochemically enhanced"

⚖️ **This phrase could mean something substantial or very little, and distinguishing is the reader's job.** Substantial versions:

| Possible meaning | Why it would matter |
|---|---|
| Residues represented by **physicochemical features** (charge, hydrophobicity, size) rather than one-hot identity | Makes the 20 amino acids **related** rather than arbitrary symbols, so a model can generalise across chemically similar substitutions — the same argument as gene embeddings in [DeepSpot-M](papers/deepspot-m.md) |
| An explicit **interface energy or complementarity term** in the objective | Injects physics the model would otherwise have to learn from data |
| **Burial / solvation** terms shaping which residues go where | Encodes the single strongest rule of protein sequence design — hydrophobic in, polar out |

**Weak versions** would be appending a few features to an embedding with no architectural consequence. **The test is an ablation**: does removing the physicochemical component degrade performance, and specifically on interfaces rather than everywhere?

---

## 3. Antibodies as a distinct problem

🧮 **Why antigen–antibody design is fine-tuned separately rather than treated as a special case of binder design.** Antibodies differ structurally and statistically:

- **The scaffold is nearly fixed.** An antibody is an immunoglobulin fold; the design freedom lives almost entirely in the **CDR loops**, especially CDR-H3.
- **Loops are the hard part of structure prediction**, being flexible and poorly constrained — so the region that matters most is where predictors are weakest.
- **CDR-H3 has no germline template**, being formed by junctional diversity, so it is the least predictable segment of the most important region.
- **Enormous training data exists** for antibodies specifically, which is why dedicated antibody models exist at all.

⚖️ **So a general binder designer applied to antibodies wastes its freedom** — it would redesign a scaffold that must not change — **while under-serving the part that matters**. Fine-tuning for this application separately is therefore the right call, and the fact that the paper does so is evidence of a realistic view of the problem rather than a generic claim to universality.

---

## Limitations

- **Co-design sacrifices modularity**: a two-stage pipeline lets you swap in a better sequence designer; a joint model does not.
- **In silico evaluation shares failure modes with the filters** used to select designs, so benchmark success rates are inflated relative to wet-lab outcomes ([Genie 3](papers/genie3.md)).
- **Schedule alignment** between the two diffusion processes is a design choice whose sensitivity should be reported.
- **"Physicochemically enhanced" needs an ablation** to be more than a label.
- **Mature two-stage pipelines are a strong baseline** with many wet-lab successes; beating them in silico is not the same as beating them experimentally.
- **No wet-lab validation reported** in the material reviewed here, which is the decisive evidence in this field.

---

## Understanding questions

**Q1.** Write the factorisation and say precisely what two-stage design gives up.

<details>
<summary>Show answer & key points</summary>

**Answer.** The joint distribution over a binder's sequence and structure given a target factorises exactly as the probability of the structure given the target multiplied by the probability of the sequence given that structure and the target, and the standard pipeline mirrors this by generating a backbone first and then designing a sequence for it. The factorisation itself is mathematically exact, since any joint distribution decomposes this way, so the loss is not an error in the decomposition but in how each factor is modelled. The backbone generator samples a structure using criteria such as plausibility and complementarity to the target, without reference to whether any good sequence exists that folds into that structure, so it can produce backbones that are geometrically excellent and simply not designable. The sequence designer is then handed that backbone and must do its best, with no ability to signal back that a different structure would have been far easier to realise. The cost is therefore a search problem rather than a modelling error: the first stage explores structure space under a criterion that omits designability, and the second cannot repair a poor choice. Co-design addresses this by letting information flow both ways, so that a developing sequence can pull the structure toward designable regions while the structure constrains the sequence. The honest counter-argument is that modularity is a real virtue, since each component can be improved and benchmarked independently and the sequence designer in particular is a mature, well-validated tool, so co-design buys joint optimisation and pays in modularity, debuggability and the ability to swap components.

**Key points:** writes the exact factorisation into structure-given-target and sequence-given-structure, mirroring the two-stage pipeline; the decomposition is exact so the loss lies in the modelling of each factor; the backbone generator ignores designability and can produce excellent undesignable structures; the sequence stage cannot signal back, making it a search problem not a modelling error; co-design lets information flow both ways; the counter-argument that modularity gives independent improvement, benchmarking and component swapping.

</details>

**Q2.** Why do sequence and structure need different diffusion processes?

<details>
<summary>Show answer & key points</summary>

**Answer.** Because they live in different kinds of space and the corruption process that defines a diffusion model must match the space. Structure consists of atom positions in a continuous three-dimensional space with a group structure, namely rotations and translations, so corruption is naturally Gaussian noise added to coordinates and denoising moves points; equivariance matters here, so that rotating the input rotates the output correspondingly. Sequence consists of discrete symbols, each residue being one of twenty amino acids, and adding Gaussian noise to a symbol is meaningless because there is no metric in which one amino acid is slightly perturbed into another. Discrete diffusion therefore corrupts by transition between states, replacing a residue with a different one or with a mask token according to a transition matrix, and the reverse process predicts a distribution over amino acids at each position rather than a continuous update. The denoiser outputs differ accordingly, continuous coordinates in one case and categorical distributions in the other. Combining them is the technical content of the work, and the difficulty is coupling rather than concatenation: running two independent diffusion processes side by side would not be co-design but two models sharing a clock, so the processes must be coupled such that the current sequence estimate informs the structure update and the current structure informs the sequence update at every step. A further real design decision is schedule alignment, since the two modalities are not equally hard to denoise and committing to a sequence too early would recreate the two-stage problem in reverse.

**Key points:** the corruption process must match the space; structure is continuous in SE(3) with Gaussian coordinate noise, requiring equivariance; sequence is twenty discrete symbols where Gaussian noise is meaningless, so corruption is state transition to another residue or a mask via a transition matrix; denoiser outputs differ, coordinates versus categorical distributions; the difficulty is coupling not concatenation, since independent processes are two models sharing a clock; schedule alignment is a real decision since early sequence commitment recreates two-stage design in reverse.

</details>

**Q3.** What would make "physicochemically enhanced" substantial?

<details>
<summary>Show answer & key points</summary>

**Answer.** Three possible meanings would be substantial and one would not. Representing residues by physicochemical features such as charge, hydrophobicity and size rather than by one-hot identity would be substantial, because it makes the twenty amino acids related rather than arbitrary symbols, so the model can generalise across chemically similar substitutions and a mistake becomes a near miss rather than an unrelated residue; this is the same argument that makes gene embeddings useful in place of output indices elsewhere. Including an explicit interface energy or shape-complementarity term in the objective would be substantial, because it injects physics the model would otherwise have to infer from data, and interfaces are exactly where data is scarcest. Including burial or solvation terms that shape which residues are placed where would be substantial, because it encodes the single strongest empirical rule of protein sequence design, that hydrophobic residues face inward and polar residues outward, which a model must otherwise learn from examples. The weak version would be appending a few descriptor values to an embedding vector with no architectural or objective consequence, which would change little. The test that distinguishes them is an ablation: remove the physicochemical component and measure the degradation, and critically check whether that degradation is concentrated at interfaces rather than spread uniformly, since the claim is specifically about interface design. A further useful check is whether the component helps more when training data is scarce, which is what injected physics should do.

**Key points:** feature-based residue representation makes amino acids related rather than arbitrary, so errors become near misses, paralleling gene embeddings replacing indices; an explicit interface energy or complementarity term injects physics where data is scarcest; burial and solvation terms encode the strongest sequence-design rule, hydrophobic in and polar out; the weak version is appending descriptors with no architectural or objective consequence; the test is an ablation with degradation concentrated at interfaces, plus greater benefit in low-data regimes.

</details>

**Q4.** Why are antibodies a distinct problem?

<details>
<summary>Show answer & key points</summary>

**Answer.** Because almost all of the design freedom sits in a small, unusual region while the rest of the molecule must not change. An antibody is built on an immunoglobulin fold that is essentially fixed, so a general binder designer applied naively would waste its capacity redesigning a scaffold that has to be preserved for the molecule to function, fold and be manufacturable. The variation that matters lives in the complementarity-determining loops, especially the third heavy-chain loop, and those loops are precisely where structure prediction is weakest, since loops are flexible and poorly constrained by their surroundings, so the region of greatest design importance coincides with the region of greatest predictive uncertainty. That third loop is additionally the hardest case because it has no germline template, being formed by junctional diversity during recombination, so it cannot be predicted by homology from a reference and is the least predictable segment of the most important region. Set against these difficulties, antibodies have an advantage no other target class shares, which is an enormous quantity of sequence and structure data arising from their therapeutic importance, and that is why dedicated antibody models exist at all. The combination of a fixed scaffold, a concentrated and hard design region and abundant specialised data means fine-tuning separately for this application is the right decision rather than claiming a general method covers it, and a paper that does so is showing a realistic view of the problem rather than overstating universality.

**Key points:** the immunoglobulin scaffold is essentially fixed, so a general designer wastes capacity on a region that must be preserved for function, folding and manufacturability; design freedom concentrates in CDR loops, especially CDR-H3; loops are where structure prediction is weakest, so importance and uncertainty coincide; CDR-H3 has no germline template due to junctional diversity, making it least predictable; abundant antibody-specific data exists due to therapeutic importance; hence separate fine-tuning is realistic rather than claiming universality.

</details>

**Q5.** Why would schedule alignment matter?

<details>
<summary>Show answer & key points</summary>

**Answer.** Because the relative rates at which the two modalities are denoised determine whether the model genuinely co-designs or effectively reverts to a staged procedure. If the sequence is resolved quickly while the structure is still largely noise, the model has in effect chosen a sequence first and is then finding a structure for it, which is the two-stage pipeline reversed and carries the mirror-image problem, namely that the sequence was selected without knowing what structure it must realise. If the structure resolves first, the model reproduces the conventional two-stage behaviour inside a single architecture, gaining nothing from the joint formulation. Genuine co-design requires the two to resolve at comparable rates so that each can influence the other while both remain uncommitted, which means the schedules must be deliberately aligned rather than chosen independently for each modality. The difficulty is that the two are not equally hard to denoise, since a categorical variable over twenty states carries far less information than a set of continuous coordinates, so identical nominal schedules will not produce comparable rates of actual resolution. The practical consequence is that schedule alignment is a hyperparameter with substantive meaning, and its sensitivity should be reported: sweeping the relative rate and showing performance as a function of it would reveal whether the joint formulation is contributing, with a flat curve indicating that the coupling does not matter and a curve peaking at balanced rates supporting the co-design thesis. A useful diagnostic is to measure when each modality effectively commits during sampling, which makes the behaviour visible rather than assumed.

**Key points:** relative denoising rates determine whether co-design happens or a staged procedure returns; sequence-first is the two-stage pipeline reversed, choosing a sequence without knowing the structure to realise; structure-first reproduces conventional staging inside one architecture, gaining nothing; genuine co-design needs comparable resolution rates with both uncommitted; identical nominal schedules do not give comparable rates since categorical and continuous variables carry different information; sensitivity should be swept and reported, with a flat curve falsifying the coupling; measure when each modality commits during sampling.

</details>

**Q6.** Co-design versus two-stage: how would you decide?

<details>
<summary>Show answer & key points</summary>

**Answer.** On wet-lab outcomes on shared targets, with compute matched, because in silico comparison in this field is unreliable for a specific reason: designs are selected by structure-prediction-based filters, and both approaches are evaluated by oracles that share failure modes with the models producing the designs, so benchmark success rates are inflated and not necessarily inflated equally. The decisive experiment is to run both pipelines against the same externally chosen targets, with the same compute budget rather than the same number of designs, select by the same pre-specified filter, and test the same number of designs experimentally, performed by one group to remove the operator-expertise confound that makes published hit rates incomparable. Reporting should separate validation stages, since the two approaches might fail differently: co-design's claimed advantage is producing designable structures, so its benefit should appear as a higher proportion of designs that express and fold, whereas target complementarity might be comparable. That prediction is specific and testable, and confirming it would explain any advantage mechanistically rather than merely demonstrating one. Secondary considerations matter for practice even if co-design wins: the two-stage pipeline's modularity allows a better sequence designer to be dropped in, lets each stage be benchmarked and debugged separately, and benefits from a mature and heavily validated sequence design tool, so a small co-design advantage might not justify abandoning it. The sensible conclusion is likely to be conditional, with co-design preferred where designability is the binding constraint and staged design preferred where mature components and modular improvement matter more.

**Key points:** decide on wet-lab outcomes on shared externally chosen targets with matched compute, since in silico oracles share failure modes with the design models and inflate rates unequally; same pre-specified filter, same number tested, one group to remove the operator confound; separate validation stages, since co-design's predicted advantage is expression and folding rather than complementarity, which is specific and testable; modularity, debuggability and mature components may outweigh a small advantage; expect a conditional conclusion by whether designability is the binding constraint.

</details>

**Q7.** Why does representing residues by features rather than identity help?

<details>
<summary>Show answer & key points</summary>

**Answer.** Because it makes the amino acids related to one another instead of arbitrary symbols, which changes how errors and generalisation behave. Under one-hot identity encoding, the twenty residues are equidistant and mutually unrelated as far as the model is concerned, so predicting leucine where isoleucine was correct is exactly as wrong as predicting aspartate, despite leucine and isoleucine being nearly interchangeable in most structural contexts while aspartate is chemically opposite. A feature-based representation encoding charge, hydrophobicity, size and related properties makes similar residues nearby in representation space, so the model's uncertainty can be expressed as a chemically sensible distribution and a mistake becomes a near miss rather than an unrelated substitution. It also improves data efficiency, because what the model learns about one hydrophobic residue in a buried position partially transfers to other hydrophobic residues, rather than each of the twenty needing to be learned independently in every context. The structural parallel runs throughout the course: representing a gene by an embedding rather than an output index lets a model handle genes it never saw, representing a cellular condition as an input vector rather than an output head allows unseen conditions, and representing a protein marker by a description rather than a channel position makes panels interchangeable. In each case the arbitrary index is replaced by a description, converting an enumeration into a space with structure. The caveat is that the chosen features must capture what matters for the task, so a feature set omitting a property that determines interface behaviour would mislead the model into treating genuinely different residues as similar.

**Key points:** one-hot makes residues equidistant and unrelated, so a near-interchangeable substitution scores as badly as a chemically opposite one; feature encoding places similar residues nearby so uncertainty is chemically sensible and errors become near misses; data efficiency improves since learning transfers across chemically similar residues rather than being learned twenty times per context; parallels gene embeddings, condition-as-input and marker descriptions, replacing enumeration with a structured space; the caveat that omitted features make genuinely different residues look similar.

</details>

**Q8.** No wet-lab validation. How much does that limit the claim?

<details>
<summary>Show answer & key points</summary>

**Answer.** Substantially, because in this field experimental validation is the only evidence that is comparable across papers and the only evidence not contaminated by oracle circularity. In silico success rates are computed by asking a structure predictor whether a designed complex looks right, and designs are typically also selected using such a predictor, so the measurement and the selection share assumptions and failure modes; a design that satisfies the oracle may do so partly because both the generator and the oracle make the same mistakes about what a good interface looks like. Methods that optimise directly against such an oracle are advantaged when judged by one, and even methods that do not still inherit the predictor's blind spots regarding complex scoring and alternate conformations. Experimental results escape this because nature is not a structure predictor: a protein either expresses or does not, and either binds or does not. That said, the limitation should be stated proportionately. A methodological contribution, such as showing how discrete and continuous diffusion can be coupled, is a real contribution evaluable on its own terms, and demanding wet-lab validation of every architectural idea would stop the field from developing methods at all. The appropriate reading is therefore that the architecture and its in silico behaviour are established while its practical value is not, and that the claim to beat alternatives should be treated as provisional until tested experimentally on shared targets. Readers should also note that wet-lab numbers from different papers are themselves not comparable, since targets, filters and operator expertise differ, so the absence of such numbers is less damaging than their presence would be informative.

**Key points:** experimental validation is the only cross-paper comparable and oracle-independent evidence; in silico rates use predictors that also select designs, so measurement and selection share failure modes and inflate results; methods optimising against an oracle are advantaged and all inherit blind spots on complexes and alternate conformations; nature is not a predictor, so expression and binding escape circularity; proportionate reading, since methodological contributions are evaluable on their own terms and demanding wet-lab for every idea would halt method development; the claim is provisional, and cross-paper wet-lab numbers are themselves incomparable.

</details>

**Q9.** Design the study that would establish co-design's advantage mechanistically.

<details>
<summary>Show answer & key points</summary>

**Answer.** The aim is not only to show that co-design wins but to show it wins for the reason claimed, which is that joint denoising produces structures for which good sequences exist. The central measurement is therefore designability, computed independently of the design pipeline: take structures from a two-stage generator and from the co-design model, run an independent sequence designer on both, fold the resulting sequences with an independent predictor, and measure how often the prediction matches the intended structure. The prediction is that co-designed structures are more designable, and confirming that would establish the mechanism, whereas equal designability with better final performance would indicate the advantage comes from somewhere else and the stated explanation is wrong. Alongside this, the schedule sweep described earlier tests whether coupling is operating, since the mechanism predicts a peak at balanced resolution rates and a flat curve would falsify it, and an ablation removing the physicochemical component should degrade interface performance specifically rather than uniformly. For end-to-end comparison I would use externally chosen targets spanning rigid and flexible cases, matched compute rather than matched design counts, a pre-specified filter identical across methods and different from any oracle optimised against, and experimental validation by one group with enough designs for usable confidence intervals, reporting expression, affinity, epitope and specificity separately since the mechanistic prediction concerns expression and folding specifically. A diagnostic worth adding is measuring when each modality commits during sampling, which makes the claimed joint behaviour visible rather than assumed, and comparing that against the schedule-sweep results.

**Key points:** test the mechanism, not just the outcome, via independently computed designability using an external sequence designer and folding predictor on both pipelines' structures; co-designed structures should be more designable, and equal designability with better performance would falsify the stated explanation; schedule sweep predicting a peak at balanced rates, and a physicochemical ablation degrading interfaces specifically; end-to-end comparison with external targets spanning rigidity, matched compute, a pre-specified shared filter, one group, adequate n, and stage-separated reporting focused on expression and folding; measure commitment timing during sampling.

</details>
