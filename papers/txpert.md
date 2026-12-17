# TxPert: Multiple Knowledge Graphs for Perturbation Prediction

**Paper:** Wenkel, F. *et al.* (Valence Labs / Recursion). "TxPert: using multiple knowledge graphs for prediction of transcriptomic perturbation effects." *Nature Biotechnology* (online 1 May 2026). [doi:10.1038/s41587-026-03113-4](https://doi.org/10.1038/s41587-026-03113-4) · earlier version: "TxPert: Leveraging Biochemical Relationships for Out-of-Distribution Transcriptomic Perturbation Prediction" ([arXiv:2505.14919](https://arxiv.org/abs/2505.14919), 2025).
**Lecture link:** L12 — the **knowledge-graph** branch done properly, and the direct successor to [GEARS](papers/gears.md). Compare [State](papers/state.md) and [X-Cell](papers/xcell-stack.md) (scale instead of priors), [Zo-1](papers/zo1.md) (retrieval), [the linear-baselines paper](papers/perturbation-baselines.md), [the Virtual Cell Challenge](papers/virtual-cell-challenge.md), [the gene-embedding hub](papers/gene-embedding-hub.md).
**Keywords:** TxPert, multiple knowledge graphs, latent transfer, Exphormer, graph transformer, STRINGdb, PxMap, perturbation-effect map, out-of-distribution, unseen single perturbation, double perturbation, cross-cell-line, split-half reproducibility, Pearson delta, batch-matched controls, complementary graphs

> **🔑 INPUT → OUTPUT**
>
> | | Specification |
> |---|---|
> | **Input** | A perturbation (one or more genes) + an optional **basal state** encoding of the cell. (cite index="174-1">The basal-state module can use raw gene expression counts, pretrained embeddings from foundation models such as scGPT, or operate without explicit basal state encoding.</cite> Plus **several knowledge graphs** of gene–gene relationships. |
> | **Mechanism** | (cite index="171-1">A latent-transfer-based deep learning method that uses multiple knowledge graphs of gene (product)–gene (product) relationships to predict transcriptomic perturbation effects.</cite> (cite index="175-1">An Exphormer model variant uses multiple knowledge graphs simultaneously.</cite> |
> | **Combination** | (cite index="174-1">The final prediction combines the basal state embedding with the summed perturbation embeddings additively.</cite> |
> | **Output** | Predicted post-perturbation transcriptome (evaluated as Pearson Δ) |
> | **Regimes** | Unseen single perturbations; **double** unseen perturbations; single perturbations **in a different cell line** |

> **TL;DR.** [GEARS](papers/gears.md) used **one** knowledge graph — Gene Ontology — and inherited its biases: performance was best where annotation was dense, and failures followed annotation structure. TxPert's thesis is that **different graphs know different things**, so use several at once. (cite index="173-1">Different knowledge graphs encode complementary information and a combination of graphs derived from biological databases and high-throughput perturbation screens yields the best performance.</cite> The headline result is the most meaningful kind available in this field: (cite index="171-1">TxPert predicts unseen single transcriptomic perturbations with accuracy approaching split-half experimental reproducibility</cite> — i.e. approaching the ceiling set by the experiment itself. (cite index="173-1">For double unseen perturbations and single perturbations in a different cell line, its predictions increase Pearson Δ for unseen single perturbations by 8–25% over existing methods.</cite>

> **🧭 EXAM USE.** Four things. (1) **Why multiple graphs beat one** — the complementarity argument, which is the paper's thesis. (2) **Split-half reproducibility as the right ceiling** — the single most useful evaluation idea in this block. (3) **The honest failure mode**, which the authors state and which is diagnostic. (4) **Batch-matched controls**, a mundane experimental-design point that changes results and is a likely exam question.

---

## 1. Why multiple graphs, and what each knows

🧮 **The argument, and why it is a real improvement rather than an ensemble trick.** A knowledge graph supplies the inductive bias that lets a model say anything at all about a gene it has never perturbed: the gene inherits a representation from its graph neighbours ([see GEARS](papers/gears.md) §2). But every graph is a *projection* of biology through a particular measurement or curation process, and each therefore has a characteristic blind spot:

| Graph source | What it encodes | Blind spot |
|---|---|---|
| **Gene Ontology** (GEARS's choice) | Curated shared biological process | Literature bias — dense for well-studied genes, empty for the rest; and co-annotation does not imply similar perturbation effect (a TF and its target share annotations but perturbing them has opposite effects) |
| **STRINGdb** / protein interaction | Physical and functional association | Biased to detectable, stable interactions; interaction ≠ regulation |
| **PxMap** / perturbation-effect maps | Similarity of *measured* perturbation responses | Only covers perturbations already screened — but it is the only graph derived from the quantity being predicted |
| **Co-expression** | Statistical association | Dominated by cell-type composition, as on [scPRINT](papers/scprint.md) §1 |

**The key empirical claim:** (cite index="175-1">a hybrid graph where PxMap was added to the STRINGdb graph showed consistent improvement across all knowledge levels.</cite> So the gain is not from averaging many similar graphs but from combining a **curated** graph with an **experimentally derived** one — which are informative about different things, and whose errors are therefore uncorrelated.

⚖️ **The architectural point: Exphormer.** (cite index="175-1">The design allows the Exphormer model variant to use multiple knowledge graphs simultaneously.</cite> A graph transformer with sparse attention patterns can attend over several graph structures at once rather than requiring one fixed adjacency, so the model learns *which graph to trust for which gene* rather than having that fixed in advance. **This is the right way to combine graphs**: not concatenating embeddings from separate GNNs, but letting attention weight the sources per query.

⚠️ **And the circularity to notice.** PxMap is built from measured perturbation responses, and the task is predicting perturbation responses, so including it moves the model toward **retrieval** — a gene's response is predicted from the responses of genes whose responses resemble it. That is legitimate and clearly useful, but it means part of TxPert's advantage is of the same kind as [Zo-1](papers/zo1.md)'s, and any evaluation must verify that the test perturbations' responses were excluded from the graph's construction. **This is the first question to ask about the PxMap result.**

---

## 2. Split-half reproducibility: the right ceiling

(cite index="171-1">TxPert predicts unseen single transcriptomic perturbations with accuracy approaching split-half experimental reproducibility.</cite>

🧮 **What split-half reproducibility is and why it is the correct reference.** Take the cells measured for one perturbation, split them into two halves, and use the mean expression of one half to predict the mean of the other. That number is **how well the experiment predicts itself** — the agreement achievable between two measurements of the same thing. It bounds every model: no predictor can exceed the reliability of its target, because the remaining disagreement is measurement noise and fitting it would be overfitting.

**Why this reframes every other number in the field.** A reported Pearson Δ of 0.5 is uninterpretable alone; against a split-half ceiling of 0.55 it is near-perfect, and against a ceiling of 0.9 it is poor. **So the honest way to report performance is as a fraction of achievable**, and the honest way to describe a benchmark is to publish its own reliability — which, as noted on [the Virtual Cell Challenge page](papers/virtual-cell-challenge.md), the Challenge does not do. TxPert's claim is strong precisely because it is expressed in these terms: approaching the ceiling means the remaining headroom on that task is small, so **effort should move to the tasks where headroom remains** — double perturbations and cross-cell-line transfer, which is exactly where the paper reports its 8–25% gains.

⚖️ **Read the 8–25% carefully.** (cite index="173-1">For double unseen perturbations and single perturbations in a different cell line, its predictions increase Pearson Δ for unseen single perturbations by 8–25% over existing methods.</cite> That is a **relative** improvement over prior methods, not a fraction of the ceiling, and the phrasing in the abstract is slightly tangled about which regime the percentage applies to. **Check the paper's own tables before quoting a number against a specific regime** — and note that a relative gain over methods that themselves sat well below the ceiling can still leave a large absolute gap.

---

## 3. The honest failure mode

(cite index="175-1">The authors identify a specific failure mode of their model for unseen predictions, namely that the architecture and training strategy do not allow the model to learn the typical downregulation of the unseen perturbation target itself.</cite>

🧮 **Why this is both embarrassing and diagnostic.** When you knock down gene *X*, the most reliable thing that happens is that **gene *X*'s own expression goes down** — it is the point of the experiment and the strongest, most consistent signal in the data. A model that cannot predict this for an unseen target is failing on the easiest component of the answer.

**But the reason is structural and worth understanding.** The perturbation embedding for an unseen gene is built from its graph neighbours, and the neighbours' responses say what happens *downstream* of perturbing that kind of gene; nothing in a neighbour's response indicates "and the target itself goes down", because in each neighbour's experiment the gene that went down was the *neighbour*, not this gene. The self-knockdown effect is **indexed to the identity of the perturbed gene**, which is precisely the information the graph abstraction discards in order to generalise.

⚖️ **Three consequences.** First, it is trivially patchable — one can simply add the expected self-downregulation as a prior — and whether a paper does so affects its metrics noticeably, since the target gene is usually among the top differentially expressed genes and hence inside the evaluation set. **So this failure mode is a reason to check how each method handles the target gene before comparing numbers.** Second, it illustrates the general cost of abstraction: a representation built to generalise across genes cannot encode gene-specific facts. Third, it is a credit to the authors that they report it, since it would be easy to hide.

---

## 4. Batch-matched controls

(cite index="174-1">The authors emphasise the critical importance of using controls from the same experimental batch to mitigate confounding effects, and averaging across multiple matching controls for stability.</cite>

🧮 **Why this unglamorous point can decide a benchmark.** The quantity predicted is a *difference*: perturbed expression minus control expression. If the control cells come from a different batch than the perturbed cells, the difference contains the batch effect as well as the perturbation effect, and batch effects in single-cell data are frequently larger than perturbation effects. Two consequences follow. **(i) The target is corrupted**, so a model fitting it is partly fitting batch structure, and apparent accuracy can reflect learning which batch a perturbation came from. **(ii) Comparisons become incomparable**, because two papers using different control-matching conventions are predicting different quantities, and the one with sloppier matching has an easier, noisier target.

**Averaging over multiple matched controls** reduces variance in the reference, which matters because the control mean is a noisy estimate from finitely many cells and that noise propagates directly into every predicted difference. **This is the same class of concern as the DE-gene-set definition in [GEARS](papers/gears.md) and the aggregation scheme in [DNA language model benchmarks](papers/dna-language-models.md): a preprocessing choice that silently determines what is being measured.**

---

## 5. Limitations

- **Graph coverage still bounds it**: a gene absent from all the graphs gets no useful embedding, so the GEARS problem is reduced, not removed, and performance remains best where biology is documented.
- **PxMap introduces a retrieval-like component** that must be checked for leakage against the test perturbations (§1).
- **Cannot predict self-downregulation of an unseen target** (§3).
- **Single-perturbation headroom is nearly exhausted** on the evaluated cell lines, per the split-half comparison, so the remaining questions are doubles and cross-cell-line transfer, where absolute performance is lower.
- **Cell lines only**, as throughout this block; no primary cells or tissue.
- **Relative improvements are quoted** (8–25%) over methods that were themselves well below ceiling (§2).
- **Competitive simple baselines**: concurrent 2026 work reports graph-neighbour models coming close to TxPert, and tabular foundation models being competitive, so the margin over cheap methods should be checked rather than assumed.
- **Transcriptome, not phenotype.**

---

## 6. Exam-style questions

**Q1.** Why use multiple knowledge graphs rather than one, and which combination worked?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Because every knowledge graph is a projection of biology through a particular curation or measurement process and therefore carries a characteristic blind spot, so no single graph supplies a complete inductive bias. Gene Ontology, which GEARS used, encodes curated shared biological process and is consequently dense for well-studied genes and empty for the rest, and co-annotation does not imply a similar perturbation effect, since a transcription factor and its target share annotations while perturbing them has opposite effects on that target. Protein interaction graphs such as STRINGdb encode physical and functional association but are biased toward stable, detectable interactions, and interaction is not regulation. Perturbation-effect maps encode similarity of measured responses and are the only graph derived from the quantity actually being predicted, but they cover only perturbations already screened. Co-expression graphs are dominated by cell-type composition. TxPert's claim is that these encode complementary information and that a combination of graphs derived from biological databases and high-throughput perturbation screens yields the best performance, with the specific reported result that adding a perturbation-effect map to the STRINGdb graph gave consistent improvement across all knowledge levels. The important point is that the gain comes from combining a curated graph with an experimentally derived one, which are informative about different things and whose errors are therefore uncorrelated, rather than from averaging several similar graphs. Architecturally this is enabled by an Exphormer variant that attends over multiple graph structures simultaneously, so the model learns which graph to trust for which gene instead of having a single adjacency fixed in advance.

**Grading keywords:** each graph is a projection with a characteristic blind spot, naming at least three with their specific defects (0.75); the complementarity claim and that databases plus screens work best (0.5); the PxMap-plus-STRINGdb hybrid improving across knowledge levels (0.5); the gain comes from uncorrelated error sources, curated plus experimental, not from averaging similar graphs (0.75); Exphormer attends over several graphs so trust is learned per gene (0.5).

</details>

**Q2.** What is split-half reproducibility and why is it the right reference?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Split-half reproducibility is obtained by taking the cells measured for a single perturbation, dividing them into two halves, and using the mean expression of one half as the prediction of the mean of the other. It therefore measures how well the experiment predicts itself, that is the agreement achievable between two measurements of the same thing. It is the right reference because it bounds every model: no predictor can exceed the reliability of its target, since the residual disagreement is measurement noise and fitting it would constitute overfitting rather than improvement. This reframes every other number in the field, because a reported Pearson delta of zero point five is uninterpretable in isolation, being near-perfect against a split-half ceiling of zero point five five and poor against a ceiling of zero point nine. The honest way to report performance is consequently as a fraction of what is achievable, and the honest way to present a benchmark is to publish its own reliability, which the Virtual Cell Challenge notably does not do despite competitors needing exactly that figure to know how much headroom remains. TxPert's claim is strong precisely because it is expressed in these terms: approaching the ceiling on unseen single perturbations means the remaining headroom on that task is small, which is also an argument that effort should move to the regimes where headroom remains, namely double perturbations and cross-cell-line transfer, and indeed that is where the paper reports its gains of eight to twenty-five per cent over existing methods.

**Grading keywords:** split the cells for one perturbation and predict one half's mean from the other (0.75); it measures how well the experiment predicts itself and bounds any model, since residual disagreement is noise (0.75); the same raw score means opposite things against different ceilings, so report fractions of achievable (0.5); the VCC does not publish its reliability; approaching the ceiling redirects effort to doubles and cross-line transfer (0.5).

</details>

**Q3.** Explain TxPert's self-downregulation failure and why it occurs.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The authors report that their architecture and training strategy do not allow the model to learn the typical downregulation of the unseen perturbation target itself. This is striking because when a gene is knocked down the most reliable consequence is that that gene's own expression falls, which is the point of the experiment and the strongest and most consistent signal in the data, so a model failing to predict it is failing on the easiest component of the answer. The reason is structural rather than a bug. The perturbation embedding for an unseen gene is constructed from its graph neighbours, and the neighbours' measured responses describe what happens downstream of perturbing that kind of gene; nothing in a neighbour's response indicates that the target itself goes down, because in each neighbour's experiment the gene that fell was the neighbour, not the gene now being queried. The self-knockdown effect is indexed to the identity of the perturbed gene, and gene identity is precisely what the graph abstraction discards in order to generalise across genes. Three consequences follow. The failure is trivially patchable by adding the expected self-downregulation as a prior, and whether a method does so materially affects its metrics, since the target gene is usually among the top differentially expressed genes and therefore inside the evaluation set, which means one should check how each compared method handles the target gene before trusting a comparison. It illustrates the general cost of abstraction, namely that a representation built to generalise across genes cannot encode gene-specific facts. And reporting it is to the authors' credit, since it would have been easy to omit.

**Grading keywords:** states the failure and why it is striking, self-knockdown being the strongest and most reliable signal (0.75); the structural reason, neighbours' responses describe downstream effects and the self-effect is indexed to gene identity, which abstraction discards (0.75); patchable, and affects metrics because the target is usually in the DE evaluation set, so comparisons need checking (0.75); the general cost-of-abstraction point and credit for disclosure (0.25).

</details>

**Q4.** Why do batch-matched controls matter so much?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Because the quantity being predicted is a difference, namely perturbed expression minus control expression, so the definition of the control determines what the target actually is. If the control cells come from a different experimental batch than the perturbed cells, the difference contains the batch effect in addition to the perturbation effect, and in single-cell data batch effects are frequently larger than perturbation effects. Two consequences follow. First, the target is corrupted, so a model fitted to it is partly fitting batch structure, and apparent accuracy may partly reflect the model learning which batch a perturbation came from rather than what the perturbation does. Second, comparisons across papers become incomparable, because two studies using different control-matching conventions are predicting different quantities, and the study with looser matching has a target that is both easier in some respects and noisier. The authors accordingly emphasise using controls from the same experimental batch, and additionally averaging across multiple matching controls for stability, which matters because the control mean is estimated from finitely many cells and that estimation noise propagates directly into every predicted difference, inflating the apparent error of every method equally but reducing the resolution with which methods can be distinguished. This belongs to the same class of concern as the definition of the differentially expressed gene set in GEARS and the score-aggregation scheme in DNA language model benchmarks: an unglamorous preprocessing choice that silently determines what is being measured and must therefore be stated in any comparison.

**Grading keywords:** the target is a difference, so the control defines it; cross-batch controls inject batch effects that often exceed perturbation effects (0.75); the target is corrupted so models partly fit batch structure (0.5); conventions differ across papers so comparisons measure different quantities (0.5); averaging controls reduces reference noise that propagates into every difference (0.5); the same class as DE-set definition and score aggregation, a silent preprocessing choice (0.25).

</details>

**Q5.** How does TxPert relate to GEARS, and what did it fix?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** TxPert is the direct successor to GEARS in the knowledge-graph branch, keeping the central idea while addressing its principal weakness. GEARS represents each gene in a Gene Ontology-derived graph and uses a graph neural network to produce a perturbation embedding, so a gene never perturbed in training inherits a representation from its annotated neighbours; its weakness is that Gene Ontology is curated from published experiments, so it is sparse for poorly studied genes and performance is therefore highest exactly where biology is already known, with failures following annotation structure systematically rather than at random. TxPert fixes this in two ways. It uses several knowledge graphs simultaneously rather than one, including protein interaction graphs and perturbation-effect maps alongside curated databases, so a gene poorly covered by one graph may be well covered by another and the model can learn which graph to trust per gene through an Exphormer architecture that attends over multiple structures. And it includes at least one graph derived from measured perturbation responses rather than from literature, which breaks the dependence on curation specifically. It also tightened the evaluation, reporting against split-half experimental reproducibility rather than only against other methods, and separating the regimes of unseen single perturbations, double perturbations and cross-cell-line transfer rather than pooling them. What it does not fix is the underlying dependence on graph coverage, since a gene absent from all graphs still receives no useful embedding, nor the fact that an association graph of any kind encodes correlation rather than causation.

**Grading keywords:** GEARS's single GO graph with GNN-derived embeddings from annotated neighbours (0.5); GO's literature bias making performance best where biology is known, with systematic failures (0.5); TxPert uses multiple graphs including experimentally derived maps, learning per-gene trust via Exphormer (0.75); tightened evaluation, split-half ceiling and separated regimes (0.5); what remains unfixed, graph coverage and correlation versus causation (0.5).

</details>

**Q6.** What is circular about the perturbation-effect map, and how would you check it?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The perturbation-effect map is constructed from measured perturbation responses, and the task is to predict perturbation responses, so including it moves the model toward retrieval: a gene's response is predicted using the responses of genes whose responses resemble it. That is legitimate and evidently useful, and it is also the reported source of the best performance when combined with STRINGdb, but it means part of TxPert's advantage is of the same kind as Zo-1's retrieval-and-rescaling, rather than reflecting learned perturbation biology. The circularity becomes outright leakage if the responses of the test perturbations were themselves used in building the graph, because the model would then have access to the answer through its inductive bias. The checks are therefore specific. First, verify that the graph was constructed only from training-split perturbations and rebuilt for every split, rather than once over all data, which is the single most important thing to confirm. Second, report performance separately for test perturbations having close neighbours in the perturbation-effect map and for those having none, since the latter is where the graph cannot help and where any genuine generalisation would show. Third, ablate the perturbation-effect map entirely and report how much of the gain it carries, which the paper partly does by reporting the hybrid against STRINGdb alone. Fourth, compare against an explicit retrieval baseline that simply returns the measured response of the nearest perturbation in that map, since if the full model does not beat that baseline then the graph is doing the work rather than the network.

**Grading keywords:** the map is built from measured responses and the task is predicting responses, so it is retrieval-like, as in Zo-1 (0.75); leakage if test responses entered the graph (0.5); rebuild the graph per split as the key check (0.75); stratify by neighbour availability in the map (0.5); ablate the map, and compare against an explicit nearest-perturbation retrieval baseline (0.75).

</details>

**Q7.** TxPert approaches the ceiling on unseen singles. What follows for the field?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** That the task is effectively finished on the cell lines evaluated, and that continuing to compete on it is no longer informative. If a method's accuracy approaches split-half experimental reproducibility, the remaining gap is mostly measurement noise, so further gains on that benchmark cannot be distinguished from fitting noise and a new method reporting a small improvement there has demonstrated very little. Three things follow. First, effort and benchmarking should move to the regimes where headroom remains, namely double and higher-order perturbations, where the quantity of interest is the non-additive interaction that constitutes the small residual after the large additive component is removed, and cross-cell-line or cross-context transfer, which is precisely the direction the Virtual Cell Challenge took in redesigning its 2026 task around zero-shot generalisation across cellular contexts. Second, every benchmark in this area should publish its own reliability, because without it readers cannot tell whether a reported score is near the ceiling or far from it, and the same number can mean opposite things; this is a concrete, cheap reform that would improve the literature immediately. Third, the result bears on the retrieval debate, because near-ceiling performance on densely measured single perturbations is exactly the regime where retrieval also excels, so TxPert's success is not evidence against Zo-1's argument and may partly instantiate it through the perturbation-effect map. The honest summary is that dense, well-measured single perturbations in cell lines are solved, and nothing has yet been shown to work where measurement is sparse.

**Grading keywords:** the task is finished on those lines, since further gains are indistinguishable from fitting noise (0.75); move to doubles, where interaction is the small residual, and to cross-context transfer, as VCC 2026 did (0.75); benchmarks should publish their own reliability, a cheap reform, since the same score means opposite things (0.5); the result does not contradict the retrieval argument and may instantiate it via PxMap (0.5).

</details>

**Q8.** Design the evaluation you would demand of TxPert.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** I would organise it around the two things the paper's own claims make decisive, namely the ceiling and the graphs. For every test perturbation I would report split-half experimental reproducibility alongside the model's score, so performance is expressed as a fraction of achievable rather than as a raw correlation, and I would report it per perturbation rather than pooled, since a pooled correlation is dominated by between-perturbation variance and can be high while per-perturbation accuracy is near zero, which is the Delta Gap argument. On graphs, I would require each graph to be ablated individually and in combination, with the perturbation-effect map rebuilt from the training split alone for every data split, and results stratified by whether a test perturbation has close neighbours in that map, since the no-neighbour stratum is where genuine generalisation would show and where retrieval must fail. The mandatory baselines are a train-mean predictor, a strong linear or ridge model, an explicit nearest-perturbation retrieval baseline over the perturbation-effect map, and a graph-neighbour average with no learning, the last of these because concurrent 2026 work reports graph-neighbour models coming close to TxPert and tabular foundation models being competitive. All methods must use identically batch-matched controls averaged over the same number of matched wells, since that choice defines the target, and the handling of the perturbed gene's own expression must be stated and made uniform, because the self-downregulation failure mode affects metrics through the differentially expressed gene set. Finally I would report the three generalisation regimes separately rather than pooled, require paired per-perturbation bootstrapped comparisons with multiple-testing correction as Zo-1 does, and include at least one evaluation outside immortalised cell lines, since transfer to primary cells is the untested claim that matters most for any biological application.

**Grading keywords:** report split-half reliability per perturbation alongside scores, as a fraction of achievable, paired not pooled (0.75); ablate graphs individually, rebuild PxMap per split, stratify by neighbour availability (0.75); four baselines including explicit retrieval and a no-learning graph-neighbour average, citing competitive 2026 work (0.75); uniform batch-matched controls and uniform handling of the target gene (0.5); separate regimes, paired bootstrapped tests with correction, and a non-cell-line evaluation (0.5).

</details>

**Q9.** Where does the knowledge-graph branch sit against the scale and retrieval branches?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The three branches differ in where the information enabling generalisation comes from. The knowledge-graph branch, comprising GEARS and TxPert, takes it from curated and experimentally derived relationships between genes, so a gene never perturbed inherits from its neighbours and the model's reach is set by graph coverage; its strength is sample efficiency, since a graph encodes a great deal of prior biology at no training cost, and its weakness is that coverage follows what has been documented or screened. The scale branch, comprising State and X-Cell, takes it from large perturbation corpora, with State trained on over one hundred million perturbed cells and X-Cell on twenty-five point six million across sixteen contexts; its strength is that it needs no curation, and its weakness is that context lives in parameters so it cannot extrapolate to untrained contexts, and Arc itself concedes that observational data cannot establish causation. The retrieval branch, represented by Zo-1, takes it from a corpus of measured responses accessed at inference, achieving state-of-the-art results with half a million parameters fitted in seconds and no pretraining; its strength is that it needs no training and is cheap and reproducible, and its weakness is that it fails outright for perturbations with no measured relatives. The striking observation is that these are converging: TxPert's perturbation-effect map is retrieval expressed as a graph, Stack's prompt cells are retrieval expressed as attention, and all three now outperform the parameter-based scale approach on the benchmarks where they have been compared. The open question common to all of them is the sparse regime, where there is nothing to retrieve, no graph neighbour and no training context, and no branch has yet demonstrated it works there.

**Grading keywords:** the three branches characterised by where generalisation information comes from, with strengths and weaknesses of each (0.75); correct figures for State and X-Cell, and Zo-1's parameter count and fitting time (0.5); the convergence observation, PxMap as retrieval-as-graph and prompts as retrieval-as-attention (0.75); the shared open question of the sparse regime (0.5).

</details>
