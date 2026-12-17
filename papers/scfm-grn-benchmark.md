# Benchmarking GRN Reconstruction in Single-Cell Foundation Models

**Paper:** "Benchmarking Static Gene Regulatory Network Reconstruction and Dynamic Transition Probing in Single-Cell Foundation Models." bioRxiv [10.64898/2026.05.17.725083](https://doi.org/10.64898/2026.05.17.725083) (May 2026). **A 2026 preprint — verify author list before quoting.**
**Lecture link:** L7–L8 — the benchmark that tests [scPRINT](papers/scprint.md)'s central claim, and the GRN counterpart to [the zero-shot scFM critique](papers/scfm-zeroshot.md). Compare [scGPT](papers/scgpt.md), [Geneformer](papers/geneformer.md), [GEARS](papers/gears.md) and [TxPert](papers/txpert.md) (which consume networks), [the gene-embedding hub](papers/gene-embedding-hub.md), [representation geometry](papers/representation-geometry.md).
**Keywords:** GRN reconstruction, gene regulatory network, dynamic transition probing, single-cell foundation model, attention as network, classical baselines, four reference networks, unified protocol, preprocessing, graph construction, which model components, static versus dynamic

> **🔑 WHAT IT DOES**
>
> | | Specification |
> |---|---|
> | **Question** | (cite index="113-1">Single-cell foundation models may encode gene regulatory information, but it remains unclear which model components capture this signal and how it compares with conventional inference methods.</cite> |
> | **Design** | (cite index="113-1">A unified benchmark that evaluates gene regulatory network reconstruction from six single-cell foundation models and three classical baselines across six datasets and four reference network types.</cite> |
> | **Control** | (cite index="113-1">Using the same preprocessing, graph-construction, and evaluation protocol</cite> for every method |
> | **Two tasks** | (cite index="113-1">Static GRN reconstruction and dynamic transition probing</cite> |

> **TL;DR.** [scPRINT](papers/scprint.md) claims that a pretrained single-cell model can be read as a **gene regulatory network**, extracted from its attention. This benchmark asks the two questions that claim requires: **which part of the model carries the signal**, and **does it beat classical GRN inference**? The design is the part to learn from — six foundation models, three classical baselines, six datasets, **four different reference networks**, and crucially **one identical preprocessing, graph-construction and evaluation protocol applied to all of them**. In a field where rankings have repeatedly turned out to be artefacts of those choices, holding them fixed is the contribution.

> **🧭 EXAM USE.** Four things. (1) **Why four reference networks, not one** — the no-gold-standard problem, which is the deepest issue in GRN evaluation. (2) **Why a unified protocol is the contribution**, not the ranking. (3) **"Which components" as the right question** — a locating experiment rather than a scoring one. (4) **Static versus dynamic** as two genuinely different claims.

---

## 1. Four reference networks, because there is no gold standard

🧮 **The problem, which is the hardest in this area.** There is no ground-truth gene regulatory network. Every available reference is a proxy with a distinct defect, so a method's apparent quality depends on which proxy it is scored against:

| Reference | Defect |
|---|---|
| **Curated TF–target databases** | Literature bias — dense for well-studied factors, empty elsewhere; usually not cell-type-specific; incomplete, so a correct novel edge scores as a false positive |
| **TF ChIP-seq binding** | Binding is not regulation; most binding events have no functional consequence, the same gap as [Hi-C contact versus a functional link](papers/abc-crispri.md) |
| **Perturbation data** (Perturb-seq) | The best reference because interventional, but sparse, cell-line-specific, and it measures effects including indirect ones rather than direct edges |
| **Co-expression** | Circular — essentially what most methods compute |

⚖️ **Why using four is the right response, and what it buys.** A method ranking first against curated databases and differently against perturbation data is telling you something: it is good at recovering documented biology and less good at predicting intervention outcomes, or vice versa. **Agreement across references with uncorrelated defects is evidence; agreement with one is not.** So the benchmark's output should be read as a *profile* across references rather than a single rank, and the most informative result would be a method that leads against the interventional reference specifically, since that is the only one measuring regulation rather than association. **This is the same convergent-evidence logic as [the brain caQTL study](papers/brain-caqtl.md)'s three evidence types and [TxPert](papers/txpert.md)'s multiple graphs.**

⚠️ **And the trap to name.** Including co-expression among the references creates a circularity: a model whose attention largely reflects co-expression will score well against it, and that score is not evidence of regulatory understanding. The benchmark presumably includes it for exactly this diagnostic purpose — **a large gap between a method's co-expression score and its interventional score is the signature of a method that has learned correlation** — but it must not be averaged into an overall rank.

---

## 2. The unified protocol is the contribution

(cite index="113-1">Using the same preprocessing, graph-construction, and evaluation protocol.</cite>

🧮 **Why this matters more than the leaderboard.** Three choices sit between a model and a GRN score, and each can change the answer:

- **Preprocessing** — normalisation, gene filtering, how many highly variable genes are retained. Restrict to 2,000 HVGs and the network is over a different, easier gene set than a genome-wide one.
- **Graph construction** — how a continuous attention matrix or correlation matrix becomes a set of edges. **The threshold is a free parameter and it determines precision and recall directly.** A genome-wide gene-by-gene matrix has ~2×10⁸ entries, so "the network" is entirely a function of where it is cut.
- **Evaluation** — whether precision is reported at a fixed top fraction or as an aggregate, and how the reference's incompleteness is handled.

**A method can be made to look better or worse by moving any of these**, which is why published GRN comparisons have been so inconsistent. Fixing all three across nine methods is the thing that makes the comparison mean something, and it is why **a benchmark paper can be a bigger contribution than a method paper** in an area like this — the same argument as [the Virtual Cell Challenge](papers/virtual-cell-challenge.md) being the most consequential artefact in perturbation prediction.

⚖️ **The residual worry.** A single fixed protocol is fair but may not be *optimal* for any method: a foundation model's attention and a classical method's regression output have different scales and sparsity, so one threshold rule can suit one and penalise another. **The stronger design sweeps the threshold for every method and reports each at its best**, or reports full precision–recall curves rather than points. Check which the paper does before reading its ranking.

---

## 3. "Which components" — a locating experiment

(cite index="113-1">It remains unclear which model components capture this signal.</cite>

🧮 **Why this is the right question and a better one than "does it work".** [scPRINT](papers/scprint.md) reads its network from attention, but a transformer has many heads across many layers, and **which attention constitutes "the network" is a choice, not a reading**. Different aggregations — averaging all heads, selecting particular layers, taking a maximum — give different networks. So "scPRINT infers networks well" is underdetermined until one knows *which* internal quantity was used and whether the choice was made before or after seeing the results.

**A locating experiment answers that.** Evaluating attention from different layers and heads separately shows where in the model, if anywhere, regulatory signal concentrates. Three possible outcomes, all informative:
1. **Signal concentrates in specific heads or layers** → the model has learned something localised, which supports the interpretability claim and tells you what to extract.
2. **Signal is diffuse** → aggregation choice matters and must be reported; no single "the network" exists.
3. **No configuration beats classical baselines** → the attention-as-network idea fails, regardless of aggregation.

⚖️ **This connects directly to [the layer-depth finding](papers/representation-geometry.md)**, which showed that the universal convention of reading final layers is unjustified and that optimal depth varies by task. If that holds for embeddings, it almost certainly holds for attention, so **a GRN benchmark that reads only one layer is subject to the same criticism** — and conversely, a benchmark that sweeps layers must grant classical baselines comparable degrees of freedom or the comparison tilts the other way, exactly as on the representation-geometry page §3.

---

## 4. Static versus dynamic

(cite index="113-1">Static GRN reconstruction and dynamic transition probing.</cite>

🧮 **Two different claims, and the second is much stronger.** Static reconstruction asks: does gene A regulate gene B in this cell type? Dynamic transition probing asks: does the model's representation capture how regulation *changes* as cells move between states — differentiation, activation, response?

**Why the dynamic claim is harder.** A static network can be recovered from co-expression structure averaged over cells, which, as [scPRINT](papers/scprint.md) §1 notes, is dominated by cell-type composition. Dynamics require the model to distinguish states *within* a trajectory and to represent that a regulatory relationship has different strength at different points — information that a composition-driven correlation cannot contain. So dynamic probing is a sharper test of whether the model encodes regulation rather than identity.

⚖️ **But it inherits the trajectory problem.** Evaluating dynamics requires an ordering of cells, and as [the trajectory benchmark](papers/trajectory-benchmark.md) and [RNA velocity](papers/rna-velocity.md) establish, orderings are themselves uncertain and direction must be supplied from outside. **So a dynamic GRN evaluation is conditional on a trajectory inference that is itself a modelling choice**, and two methods could be ranked differently under two defensible orderings. The honest version reports sensitivity to the ordering, or uses a system with externally known timing such as a sampled time course.

---

## 5. Limitations

- **No gold-standard network**, so all four references are proxies and the output is a profile rather than a rank (§1).
- **Co-expression as a reference is circular** and must not be averaged into an overall score (§1).
- **A single fixed protocol is fair but may not be optimal per method**; full precision–recall curves or per-method threshold sweeps would be stronger (§2).
- **Layer and head selection** is a free choice that interacts with [the layer-depth finding](papers/representation-geometry.md); sweeping it requires granting baselines equivalent freedom (§3).
- **Dynamic evaluation is conditional on a trajectory** that is itself inferred (§4).
- **Six datasets** is a reasonable but not comprehensive sample, and cell-type and tissue coverage bounds generality.
- **Association, not causation**: no benchmark built on observational references can distinguish regulation from co-regulation by a shared upstream factor, which is the standing limitation of the whole area and which only interventional references partly address.
- **A 2026 preprint.**

---

## 6. Exam-style questions

**Q1.** Why four reference networks rather than one?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Because there is no ground-truth gene regulatory network and every available reference is a proxy with a distinct defect, so a method's apparent quality depends on which proxy it is scored against. Curated transcription-factor-to-target databases are biased toward well-studied factors, are usually not cell-type-specific, and are incomplete, which means a correct novel edge is scored as a false positive. Chromatin immunoprecipitation data on transcription factor binding suffer because binding is not regulation, most binding events having no functional consequence, which is the same gap that separates a Hi-C contact from a functional enhancer–gene link. Perturbation data such as Perturb-seq are the best reference because they are interventional, but they are sparse, specific to the cell lines in which they were generated, and they measure effects including indirect ones rather than direct edges. Co-expression is circular, being essentially what most methods compute. Using four references with uncorrelated defects converts the output from a rank into a profile, and that profile is informative: a method ranking first against curated databases but differently against perturbation data is telling you it recovers documented biology better than it predicts intervention outcomes, or the reverse. The most informative possible result would be a method leading specifically against the interventional reference, since that is the only one measuring regulation rather than association. The trap to name is that including co-expression creates a circularity, because a model whose attention largely reflects co-expression will score well against it without that being evidence of regulatory understanding; its proper use is diagnostic, since a large gap between a method's co-expression score and its interventional score is the signature of a method that has learned correlation, and it must not be averaged into an overall rank.

**Grading keywords:** no gold standard, so each reference is a proxy with a distinct defect, naming all four correctly (0.75); four uncorrelated defects turn a rank into an informative profile (0.75); leading against the interventional reference would be most informative (0.5); the co-expression circularity, its diagnostic use via the score gap, and that it must not be averaged in (0.75).

</details>

**Q2.** Why is the unified protocol the paper's main contribution?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Because three choices sit between a model and a gene regulatory network score and each can change the answer, so without fixing them a comparison measures those choices rather than the methods. Preprocessing determines normalisation, gene filtering and how many highly variable genes are retained, and restricting to two thousand highly variable genes produces a network over a different and easier gene set than a genome-wide one. Graph construction determines how a continuous attention or correlation matrix becomes a discrete set of edges, and the threshold is a free parameter that directly sets precision and recall; since a genome-wide gene-by-gene matrix contains on the order of two hundred million entries, what counts as the network is entirely a function of where the matrix is cut. Evaluation determines whether precision is reported at a fixed small top fraction or as an aggregate, and how the reference's incompleteness is handled. Because a method can be made to look better or worse by moving any of these, published gene regulatory network comparisons have been notoriously inconsistent, and fixing all three identically across six foundation models and three classical baselines is what makes the comparison mean anything. This is why a benchmark paper can be a larger contribution than a method paper in an area like this, which is the same argument as the Virtual Cell Challenge being the most consequential artefact in perturbation prediction. The residual worry is that one fixed protocol is fair but need not be optimal for any method, since a foundation model's attention and a classical method's regression output differ in scale and sparsity, so a single threshold rule may suit one and penalise another; the stronger design sweeps the threshold per method and reports each at its best, or reports full precision–recall curves rather than points.

**Grading keywords:** names the three choices and how each changes the answer, with the HVG and threshold specifics and the ~2×10⁸ entry count (0.75); methods can be moved by any of them, explaining historical inconsistency (0.5); fixing them across nine methods is what makes the comparison meaningful, with the VCC parallel (0.75); the residual worry that one protocol is not optimal per method, and the curve-based remedy (0.75).

</details>

**Q3.** Why is "which components capture the signal" the right question?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Because the claim being tested is underdetermined without it. scPRINT reads its gene regulatory network from attention, but a transformer has many heads across many layers and which attention constitutes the network is a choice rather than a reading: averaging all heads, selecting particular layers, or taking a maximum each yield different networks. So the statement that a foundation model infers networks well is incomplete until one knows which internal quantity was used and, importantly, whether that choice was made before or after seeing the results, since choosing the best-performing aggregation post hoc is a form of selection on the test set. A locating experiment, evaluating attention from different layers and heads separately, resolves this and has three possible outcomes, each informative. If the signal concentrates in specific heads or layers, the model has learned something localised, which supports the interpretability claim and tells practitioners what to extract. If the signal is diffuse, then the aggregation choice matters materially and must be reported, and no single network exists to be read. If no configuration beats the classical baselines, the attention-as-network idea fails regardless of aggregation, which would be the cleanest negative result available. This connects directly to the finding that the universal convention of reading final layers is unjustified and that optimal depth varies by task and context; if that holds for embeddings it almost certainly holds for attention, so a benchmark reading only one layer is subject to the same criticism, while a benchmark that sweeps layers must grant the classical baselines comparable degrees of freedom or the comparison tilts the other way.

**Grading keywords:** many heads and layers mean the network is a choice, and different aggregations give different networks (0.75); the claim is underdetermined, with post-hoc aggregation selection as a test-set selection risk (0.5); the three outcomes, localised, diffuse, or failing throughout, each informative (0.75); the connection to the layer-depth finding and the symmetric fairness requirement for baselines (0.75).

</details>

**Q4.** Why is dynamic transition probing a stronger test than static reconstruction?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Because static reconstruction can be satisfied by information that is not regulatory. A static network asks whether gene A regulates gene B in a given cell type, and a plausible-looking answer can be recovered from co-expression structure averaged across cells; but co-expression across a heterogeneous population is dominated by cell-type composition, since two genes appear correlated merely because both are high in the same cell types, so a method can score respectably on static reconstruction while having learned cell identity rather than regulation. Dynamic transition probing instead asks whether the model's representation captures how regulation changes as cells move between states, through differentiation, activation or response, which requires the model to distinguish states within a trajectory and to represent that a regulatory relationship has different strength at different points along it. That is information a composition-driven correlation cannot contain, so the dynamic task is a sharper discriminator between encoding regulation and encoding identity. The complication is that the dynamic evaluation inherits the trajectory problem: assessing dynamics requires an ordering of cells, and orderings are themselves uncertain while direction must be supplied from outside, as the trajectory benchmark establishes and as the RNA velocity literature shows even for methods that attempt to recover direction from the data. A dynamic gene regulatory network evaluation is therefore conditional on a trajectory inference that is itself a modelling choice, and two methods could be ranked differently under two defensible orderings, so the honest version reports sensitivity of the ranking to the ordering, or uses a system with externally known timing such as a sampled time course where direction comes from measurement rather than inference.

**Grading keywords:** static reconstruction is satisfiable by composition-driven co-expression, so it cannot separate regulation from identity (0.75); dynamic probing requires within-trajectory state discrimination and state-dependent relationship strength (0.75); that information is absent from composition-driven correlation, making it a sharper test (0.5); it inherits trajectory uncertainty and external direction, so rankings are ordering-conditional, with the time-course remedy (0.75).

</details>

**Q5.** What would the benchmark have to show to vindicate scPRINT?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Several things, and the bar is specific. It would have to show that the network read from the model beats the classical baselines under the identical protocol, and beats them not only against curated databases, which reward recovering documented biology and which a model trained partly on curated cell labels might reproduce for circular reasons, but against the interventional reference derived from perturbation data, since that is the only reference measuring regulation rather than association. It would have to show that the advantage is not an artefact of aggregation, by demonstrating that the signal concentrates in identifiable components and that the extraction rule was fixed in advance rather than chosen after seeing results. It would have to show a large gap between performance on the interventional reference and on the co-expression reference in the right direction, because a method whose network matches co-expression closely has recovered correlation, which is precisely the composition confound that dominates co-expression across heterogeneous cells. For the dynamic task it would have to show that the ranking survives alternative cell orderings, since the evaluation is conditional on an inferred trajectory. And it would have to show that the result holds for genes with sparse annotation, because the general finding across this literature is that foundation models perform best where biology is already documented, which is also where the curated references are densest, so a performance profile that tracks annotation density is evidence of recall rather than inference. Failing most of these, the honest conclusion would be the one that has repeatedly emerged elsewhere, namely that the pretrained representation is competitive but not superior to cheaper conventional methods, and that the attention-as-network idea is appealing but unvalidated.

**Grading keywords:** beat classical baselines under the identical protocol, and specifically against the interventional reference not only curated databases (0.75); show the signal is localised and the extraction rule pre-specified, not chosen post hoc (0.75); a gap in the right direction relative to the co-expression reference, given the composition confound (0.5); dynamic rankings must survive alternative orderings (0.5); performance must hold for sparsely annotated genes, else it is recall tracking annotation density (0.75).

</details>

**Q6.** Why have GRN comparisons been so inconsistent historically?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Because almost every quantity that determines the result is a free choice, and different studies made different ones. The reference network is a choice among proxies with uncorrelated defects, so a method can rank first against curated databases and poorly against perturbation data; the gene set is a choice, since restricting to a few thousand highly variable genes defines an easier and quite different problem than a genome-wide one; the threshold converting a continuous matrix into discrete edges is a free parameter that sets precision and recall directly, and since a genome-wide matrix has on the order of two hundred million entries, what counts as the inferred network depends entirely on where it is cut; the metric is a choice between precision at a fixed small top fraction and an aggregate over the whole matrix, which behave very differently when the reference is incomplete; and preprocessing, including normalisation and imputation, alters the correlation structure the methods operate on. Because the references are incomplete, a correct novel edge is scored as a false positive, so methods that predict conservatively within documented territory are systematically favoured over methods that propose new edges, which means the metric partly rewards conformity to existing knowledge. Add to this that most methods expose hyperparameters that were tuned by their own authors on their own evaluations, and the result is that two studies comparing the same methods can reach opposite conclusions without either being wrong. That is exactly why a benchmark fixing preprocessing, graph construction and evaluation identically across nine methods is a contribution in its own right, and why its profile across four references is more informative than any single ranking it produces.

**Grading keywords:** names at least four free choices, reference, gene set, threshold, metric, preprocessing, with their effects (0.75); incomplete references penalise novel edges, rewarding conformity to existing knowledge (0.75); author-tuned hyperparameters compound this so studies can reach opposite conclusions (0.5); hence a fixed protocol is itself the contribution, and the multi-reference profile beats a single rank (0.5).

</details>

**Q7.** How does this relate to the zero-shot scFM critique?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** It is the same question asked about a different task. The zero-shot evaluation examined whether frozen single-cell foundation model embeddings beat cheap alternatives on cell-type annotation, integration and related tasks, and found that selecting two thousand highly variable genes frequently matched or beat scGPT and Geneformer embeddings, that scVI and Harmony led on batch-correction metrics for several datasets, and that scaling the pretraining corpus did not reliably help. This benchmark asks the analogous question for gene regulatory network reconstruction, comparing six foundation models against three classical inference baselines under one protocol. The structural similarity is that in both cases the claim is that a representation learned by self-supervised pretraining contains information useful for a task it was not trained on, and in both cases the decisive test is whether it beats methods that cost almost nothing. There is one important respect in which the network task is a better bet for the foundation models, which is worth stating: network inference is genuinely data-limited, since with roughly twenty thousand genes there are about two hundred million possible pairs while a single dataset has at most a few hundred thousand cells, so global pretraining converts an under-determined estimation problem into an adaptation problem, whereas cell-type annotation is already solved well by simple methods and leaves little headroom. That is scPRINT's strongest argument and it is a real one. Whether it survives is what this benchmark determines, and given the pattern established by the zero-shot work, the linear-baselines result in perturbation prediction and the retrieval result, the prior should be that the foundation models are competitive rather than superior.

**Grading keywords:** the same question for a different task, summarising the zero-shot findings accurately (0.75); the shared structure, pretrained representations tested on untrained tasks against near-free baselines (0.5); the network task is a better bet because it is genuinely data-limited, with the 2×10⁸ pairs versus available cells arithmetic, unlike annotation (0.75); the prior from three converging prior results (0.5).

</details>

**Q8.** Design the GRN benchmark you would want.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** I would keep this paper's core design, since fixing preprocessing, graph construction and evaluation identically across methods is the right foundation, and extend it in five ways. First, report full precision–recall curves rather than points, and sweep the edge threshold per method reporting each at its best, because a single threshold rule cannot suit methods whose outputs differ in scale and sparsity, and because the threshold otherwise determines the ranking. Second, report the profile across all four references separately and never average them, with the interventional perturbation-derived reference designated the primary outcome in advance, since it is the only one measuring regulation rather than association, and with the co-expression reference reported purely as a diagnostic, because a method scoring highly there has recovered correlation. Third, stratify every result by annotation density and by how well studied each gene is, since the recurring finding in this literature is that performance tracks documentation, and a profile that follows annotation density is evidence of recall rather than inference; the decisive stratum is sparsely annotated genes. Fourth, treat layer and head selection explicitly, sweeping it for the foundation models and reporting whether the signal is localised or diffuse, while granting the classical baselines comparable tuning freedom so that the extra degree of freedom does not manufacture an advantage, which is the symmetric fairness point that the layer-depth literature makes necessary. Fifth, include the baselines the field keeps forgetting: a plain co-expression network, a randomly initialised model of identical architecture read at the same components, and a shuffled-reference control establishing the chance level for each reference. For the dynamic task I would require a system with externally measured timing rather than an inferred trajectory, and would report sensitivity of the ranking to the ordering where inference is unavoidable.

**Grading keywords:** full PR curves with per-method threshold sweeps, since one rule cannot suit differing output scales (0.75); report references separately with the interventional one pre-designated primary and co-expression as diagnostic only (0.75); stratify by annotation density with sparsely annotated genes as the decisive stratum (0.75); sweep layers and heads with symmetric baseline freedom (0.5); co-expression, random-initialisation and shuffled-reference controls (0.5); externally timed systems for the dynamic task with ordering-sensitivity reporting (0.5).

</details>

**Q9.** Who consumes GRNs, and why does their quality matter beyond this benchmark?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Downstream methods consume them, and their quality propagates. GEARS takes a gene–gene network as given, specifically one derived from Gene Ontology annotations, and uses a graph neural network over it to produce perturbation embeddings so that a gene never perturbed in training inherits a representation from its annotated neighbours, which means the network's coverage determines where GEARS can generalise and its biases determine where GEARS fails; because Gene Ontology is curated from published experiments, GEARS performs best exactly where biology is already documented and its failures follow annotation structure systematically rather than at random. TxPert extends this by using several knowledge graphs simultaneously, including protein interaction graphs and perturbation-effect maps alongside curated databases, and reports that combining graphs derived from databases with those derived from high-throughput screens yields the best performance, which is direct evidence that network quality and network diversity translate into downstream accuracy. So an inferred network that genuinely improved on curated annotation would be valuable not as an end in itself but as a better input to those models, particularly because an inferred network could in principle cover unannotated genes and be cell-type-specific, which is precisely where curated graphs fail. That also sets the right evaluation for any claimed improvement: the test is not a better score against a reference network but whether substituting the inferred network into a downstream model improves its predictions, judged under that model's own mandatory baselines. The caution is that an inferred network derived from expression in the same cells used for a downstream perturbation evaluation would leak information, so the substitution must be done with the network rebuilt from training data only.

**Grading keywords:** GEARS consumes a GO network, so coverage sets generalisation and bias sets failure, documented-biology skew included (0.75); TxPert's multi-graph result is direct evidence that network quality and diversity translate downstream (0.75); an inferred network's value is as a better input, potentially covering unannotated genes and being cell-type-specific (0.5); the proper test is downstream improvement under that model's baselines, not reference agreement (0.5); the leakage caution requiring the network be rebuilt from training data only (0.25).

</details>
