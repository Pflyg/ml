# GEARS: Predicting Transcriptional Outcomes of Novel Multigene Perturbations

**Paper:** Roohani, Y., Huang, K. & Leskovec, J. "Predicting transcriptional outcomes of novel multigene perturbations with GEARS." *Nature Biotechnology* 42, 927–935 (2024). doi:10.1038/s41587-023-01905-6 · code: github.com/snap-stanford/GEARS
**Lecture link:** L7–L8 (gene representations) / L12 (perturbation modelling) — the method that makes the **combinatorial** perturbation problem tractable, and the target of the "is it better than a mean predictor?" critique. Compare [the perturbation-prediction baselines critique](papers/perturbation-baselines.md), [scGPT](papers/scgpt.md) and [scFoundation](papers/scfoundation.md) (which report perturbation prediction as a downstream task), [the gene-embedding hub](papers/gene-embedding-hub.md) (where GEARS's GO graph sits among 67 alternatives), CPA.
**Keywords:** Perturb-seq, CRISPR screen, combinatorial perturbation, gene–gene knowledge graph, Gene Ontology, graph neural network, perturbation embedding, unseen perturbation, genetic interaction, synergy, suppression, GI score, magnitude score, top-20 differentially expressed genes, mean-expression baseline

**2026:** [TxPert](papers/txpert.md) — the multi-graph successor.


**Recent (2025–26):** [State](papers/state.md) — the scale answer · [the Virtual Cell Challenge](papers/virtual-cell-challenge.md) — how these models are judged.


> **TL;DR.** Perturb-seq measures the transcriptome after CRISPR perturbation of a gene or a pair of genes. The combinatorial space is the problem: with ~20,000 genes there are ~2×10⁸ pairs, so almost every pair of interest has never been measured. GEARS predicts the **post-perturbation expression profile** for a perturbation — including **genes never perturbed in training** and **pairs never co-perturbed** — by representing each gene in two graphs: a **gene co-expression graph** over the expression state, and a **gene–gene knowledge graph derived from Gene Ontology** over the perturbations. A perturbation's embedding is produced by a graph neural network over the GO graph, so an unperturbed gene inherits an embedding from its annotated neighbours; combining two perturbations' embeddings gives a prediction for an unseen pair. GEARS then scores **genetic interaction** — synergy, suppression, additivity — by comparing the predicted double-perturbation profile with what the two singles would predict.

> **🧭 EXAM USE.** Three things. (1) **Why a knowledge graph is the mechanism that allows generalisation to unperturbed genes** — no amount of training data on other genes helps unless there is a structure connecting them. (2) **The GI score formalism** and why "synergy" needs a quantitative definition. (3) **The baseline critique**: later work showed that on standard metrics a model predicting the *mean perturbed profile* is competitive, which is the single most important thing to know about this literature.

---

## 0. The paper section by section

| Section | What it does | Where covered |
|---|---|---|
| **Abstract / Intro** | States the combinatorial explosion and the two prediction regimes: unseen single genes, and unseen combinations of seen genes | §1 |
| **Model** | The two graphs, the GNN over GO, the perturbation-combination operation, the decoder | §2 |
| **Results 1 — unseen single perturbations** | Held-out genes never perturbed in training | §3 |
| **Results 2 — unseen combinations** | Pairs where zero, one or both genes were seen singly | §3 |
| **Results 3 — genetic interaction** | Predicting synergy and suppression, with the GI and magnitude scores | §4 |
| **Results 4 — experimental validation** | Prospective selection of candidate pairs, then measurement | §5 |
| **Discussion** | Dependence on the knowledge graph; what cannot be predicted | §6 |

**How the Results work as an argument.** The order matters: predicting a held-out *single* perturbation shows the GO graph carries transferable information at all; predicting *combinations* shows the combination operation is more than an average; predicting *interaction* shows the model captures the non-additive part, which is the only part that is scientifically interesting since additivity needs no model; and prospective experimental validation shows the predictions survive contact with new data rather than only with a held-out split. **A paper that stopped at step one would have shown very little**, because a held-out single perturbation in a well-annotated pathway can be predicted largely from its neighbours' average.

---

## 1. The problem

Perturb-seq pairs CRISPR perturbation with single-cell RNA-seq, giving, for each perturbation, the transcriptome of cells carrying it. The scientific interest is largely in **combinations**, because genetic interaction — whether two perturbations together do more, less or something different from the sum of their parts — is what reveals pathway structure.

🧮 **The arithmetic that defines the field.** With $n \approx 20{,}000$ genes there are $\binom{n}{2} \approx 2 \times 10^8$ pairs; the largest published screens measure on the order of $10^3$–$10^5$ perturbations. So the measured fraction is roughly $10^{-3}$ to $10^{-5}$, and **triples are hopeless** at $\sim 10^{12}$. Prediction is not a convenience here; it is the only way the space can be explored, and the practical use is **prioritisation** — choose which few hundred pairs to measure next.

⚖️ **Why this is harder than it looks.** The model must predict in two distinct regimes and they require different things:

| Regime | What must generalise |
|---|---|
| **Unseen combination of seen genes** | How two perturbations compose. Both single effects are known from training, so the task is the interaction term |
| **Unseen single gene** | What perturbing a gene does *at all*, from no perturbation data for it. This is impossible from expression data alone and requires external structure |

---

## 2. The model

**Two graphs.**

| Graph | Nodes | Edges | Role |
|---|---|---|---|
| **Gene co-expression graph** | Genes | Co-expression in the unperturbed data | Propagates information across the *expression state* being predicted, so that a predicted change in one gene informs its co-expressed partners |
| **Gene–gene knowledge graph** | Genes | Shared Gene Ontology annotations (pathway/process membership) | Produces the **perturbation embedding**, so a gene never perturbed inherits a representation from annotated neighbours |

**The pipeline.** The unperturbed expression of a cell is encoded per gene; the perturbation is encoded by a graph neural network over the GO graph, which aggregates over each perturbed gene's GO neighbourhood; for a multi-gene perturbation the individual embeddings are combined into one perturbation representation; this is combined with the gene-level state and decoded to a predicted post-perturbation expression value per gene.

🧮 **Why the GO graph is the load-bearing component, and the argument to make.** For a gene never perturbed in training, the expression data contain *no* information about what perturbing it does — the training set has no example. Generalisation therefore cannot come from the data; it must come from a **structure asserting that this gene resembles genes that were perturbed**. The GO graph is that structure, and the implied inductive bias is explicit and strong: **genes sharing biological-process annotations have similar perturbation effects**. That is often true and sometimes badly false — a transcription factor and its target share annotations but perturbing them does opposite things to the target — and the failure mode is systematic rather than random, because it follows the annotation structure.

⚖️ **The consequence for evaluation, which is the exam-grade point.** If the embedding for an unperturbed gene is essentially an aggregate over its annotated neighbours, then performance on held-out single perturbations measures **how predictable a gene's effect is from its pathway's average effect**. That is a real and useful quantity, but it is not the same as having learned perturbation biology, and it inflates apparent performance in densely annotated, functionally coherent pathways while collapsing in sparsely annotated ones. The honest evaluation therefore stratifies by annotation density and by how well-studied the gene is — and the same concern applies to every method on [the gene-embedding hub](papers/gene-embedding-hub.md) page, where GO-derived embeddings are one of 67 and share this circularity: they encode what is already known, so predicting known biology with them is partly a tautology.

---

## 3. The two regimes, evaluated

Performance is reported as mean squared error on post-perturbation expression, usually restricted to the **top-20 differentially expressed genes** for the perturbation, and separately across combination subsets: pairs where both genes were seen singly, where one was, and where neither was.

🧮 **Why the top-20 restriction is both necessary and dangerous.** Necessary because most of the ~5,000 measured genes do not respond to a given perturbation, so an error computed over all genes is dominated by genes whose correct prediction is "unchanged" — a model that predicts no change anywhere scores well. Dangerous because **the top-20 set is defined using the ground-truth data**, so the evaluation conditions on the answer: the model is scored only where something happened, which is selected post hoc. Two models can be ranked differently depending on whether the differentially expressed set is chosen per perturbation from truth, fixed in advance, or chosen from the prediction. **Any comparison must state which**, and this is one of the specific ways perturbation benchmarks have been shown to be fragile.

---

## 4. The genetic interaction formalism

A double perturbation of genes $a$ and $b$ is **additive** if its effect is the sum of the singles. Deviation from additivity is genetic interaction.

🧮 **Why a quantitative definition is required.** "Synergy" used loosely means "more than I expected", which is not a measurement. GEARS fits the double-perturbation profile against the two single profiles and uses the fitted coefficients to place the pair in an interaction taxonomy, and reports two complementary quantities: a **magnitude score**, how large the deviation from additivity is, and a **GI score** describing its character — synergy (the double does more than the sum), suppression or buffering (less), neomorphism (something qualitatively different), or epistasis (one gene's effect masks the other's). Both are needed: a large magnitude with no characterisation says only that something happened, and a character with no magnitude may describe noise. **The prediction task is then to predict the interaction, not the profile**, which is strictly harder because the interaction is the small residual after the large additive part is removed — and a model can predict profiles well while predicting interactions no better than chance, precisely because the additive part dominates the profile error.

⚖️ **Why this is the part that matters scientifically.** Additive pairs tell you the genes act independently, which is the null hypothesis and needs no model. Non-additive pairs are where pathway structure is revealed. So a method's value for discovery rests on the interaction prediction, and a paper reporting only profile accuracy has not demonstrated what the method is for.

---

## 5. The baseline critique

This is the most important thing to know, and it arrived after publication.

⚖️ **The finding.** Subsequent benchmark work showed that on the standard metrics and splits, **simple baselines are competitive with GEARS and with the foundation-model approaches**: notably a predictor that outputs the **mean post-perturbation profile across all training perturbations**, ignoring which gene was perturbed entirely, and a predictor that outputs the unperturbed profile. The explanation is structural: perturbations share a large common response — stress, proliferation, and the shared downstream consequences of knocking something out — so the mean perturbed profile captures most of the variance in the target, and a metric averaged over perturbations rewards getting that common component right.

🧮 **How to think about this correctly, which is what an exam answer needs.** The critique does not show GEARS is useless; it shows the **metric does not measure what the method is for**. The quantity of interest is the *perturbation-specific* deviation, and the standard evaluation does not isolate it. Three fixes follow, and they are the same three that recur across this site:

1. **Always report the trivial baselines.** The mean perturbed profile and the unperturbed profile are each a line in a table; their absence is now a reason to distrust a paper. ([scFM zero-shot](papers/scfm-zeroshot.md) made the identical point with highly variable gene selection.)
2. **Evaluate the residual after the common response is removed**, so the score reflects perturbation-specific signal rather than the shared component.
3. **Evaluate on the task the method is sold for** — prospective prioritisation. Rank unmeasured pairs, measure the top ranked, and report the hit rate against a random or annotation-based ranking. That is a prediction about the future and cannot be gamed by a metric choice, and it is why GEARS's own prospective validation step is the most valuable part of the paper.

---

## 6. Limitations

- **Knowledge-graph dependence**: a gene with sparse or no GO annotation gets a weak embedding, so performance is highest exactly where biology is already known (§2) — and the resulting bias follows annotation structure rather than being random.
- **Annotation circularity**: GO is curated from published experiments, so predicting known biology from it is partly tautological; the same critique applies across [the gene-embedding hub](papers/gene-embedding-hub.md).
- **Metric fragility**: the top-20 differentially expressed set is chosen using ground truth, and rankings depend on how it is chosen (§3).
- **Trivial baselines are competitive** on the standard evaluation (§5).
- **Single cell line**: trained and evaluated largely within one Perturb-seq dataset and cell type, so transfer across cell types is not established — and perturbation effects are strongly cell-type-dependent.
- **CRISPRi knockdown is partial and variable**, so the target is itself noisy, bounding any method's achievable correlation.
- **Pairs only in practice**: the combination operation extends formally to more genes but triples are essentially unvalidated.
- **Transcriptome, not phenotype**: an expression profile is not fitness, morphology or function, so a predicted interaction is a transcriptional interaction.

---

## 7. Exam-style questions

**Q1.** Why is perturbation prediction necessary rather than merely convenient?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Because the space cannot be measured. With roughly twenty thousand genes there are about two hundred million pairs, while the largest published screens measure on the order of a thousand to a hundred thousand perturbations, so the measured fraction of pair space is between about a thousandth and a hundred-thousandth, and triples, at around a trillion combinations, are entirely out of reach. Since the scientific interest lies largely in combinations — genetic interaction, meaning whether two perturbations together do more, less or something qualitatively different from the sum of their parts, is what reveals pathway structure — an exhaustive experimental approach is impossible in principle rather than merely expensive. Prediction is therefore the only way the space can be explored, and the practical use is prioritisation: choosing which few hundred pairs to measure next out of the hundreds of millions available. This framing matters for evaluation too, because it means the method should ultimately be judged by whether its top-ranked untested predictions are enriched for real interactions when measured, not by an error averaged over a held-out split.

**Grading keywords:** ~20,000 genes giving ~2×10⁸ pairs against 10³–10⁵ measured, so a 10⁻³–10⁻⁵ fraction, and triples at ~10¹² (0.75); interest is in combinations because interaction reveals pathway structure (0.5); prediction is for prioritisation, not replacement of experiment (0.5); implies evaluation should be prospective (0.25).

</details>

**Q2.** Describe the two graphs and the role of each.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The first is a gene co-expression graph, whose nodes are genes and whose edges come from co-expression in the unperturbed data; it operates on the expression state being predicted, propagating information so that a predicted change in one gene informs predictions for genes co-expressed with it, which imposes the reasonable constraint that co-regulated genes should respond coherently. The second is a gene–gene knowledge graph whose edges come from shared Gene Ontology annotations, that is, shared pathway or biological-process membership; it operates on the perturbation rather than on the state, and a graph neural network over it produces the embedding of each perturbed gene by aggregating over that gene's annotated neighbourhood. The division of labour is the point: the co-expression graph says how the transcriptome behaves, while the knowledge graph says what one perturbation has in common with another, and it is the latter that allows a gene never perturbed in training to receive a meaningful perturbation embedding inherited from its annotated neighbours. For a multi-gene perturbation the individual gene embeddings are combined into a single perturbation representation, which is then combined with the gene-level expression state and decoded to a predicted post-perturbation expression value for every gene.

**Grading keywords:** co-expression graph over the expression state, enforcing coherent responses among co-regulated genes (0.75); GO knowledge graph over perturbations, with a GNN aggregating the annotated neighbourhood (0.75); the division of labour, state versus perturbation similarity (0.5); combination of embeddings then decoding to per-gene predictions (0.5).

</details>

**Q3.** Why is the GO graph the load-bearing component, and what inductive bias does it impose?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Because for a gene that was never perturbed in training the expression data contain no information whatever about what perturbing it does: there is no example of it in the training set, so generalisation cannot come from the data and must come from some structure asserting that this gene resembles genes that were perturbed. The Gene Ontology graph is that structure, and the inductive bias it imposes is explicit and strong, namely that genes sharing biological-process annotations have similar perturbation effects. This is often approximately true, since genes in a pathway frequently do produce related downstream consequences when disrupted, but it is sometimes badly false — a transcription factor and one of its targets share annotations, yet perturbing them has opposite effects on that target, and a gene with an activating and an inhibiting role in the same process will be grouped with both. Critically, the resulting failure is systematic rather than random, because it follows the annotation structure: the model will be confidently wrong in a coherent way across a whole pathway rather than making scattered errors, which makes the failure harder to detect by inspecting aggregate error and is why stratifying performance by annotation density and by how well studied each gene is matters so much.

**Grading keywords:** no training example means the data carry no information, so generalisation must come from external structure (0.75); the bias is that shared GO process implies similar perturbation effect (0.5); counterexamples, such as a TF and its target having opposite effects (0.75); the failure is systematic along annotation structure, hence stratified evaluation (0.5).

</details>

**Q4.** Why is the top-20 differentially expressed restriction both necessary and dangerous?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** It is necessary because most of the several thousand measured genes do not respond to any given perturbation, so an error computed over all genes is dominated by genes whose correct prediction is simply that nothing changed; under such a metric a model that predicts no change anywhere scores well, and genuine differences between methods on the genes that actually responded are diluted to invisibility. It is dangerous because the set of top differentially expressed genes is defined using the ground-truth measurements, so the evaluation conditions on the answer: the model is scored only at positions selected post hoc because something happened there, which is a form of selecting the test set using the test labels. The practical consequence is that two models can be ranked differently depending on whether the differentially expressed set is chosen per perturbation from the truth, fixed in advance from independent data, or chosen from each model's own prediction, and any comparison must therefore state which convention it used. This is one of the specific mechanisms by which perturbation benchmarks have been shown to be fragile, and a reasonable practice is to report the metric under at least two of the three conventions so that the conclusion can be seen not to depend on the choice.

**Grading keywords:** most genes do not respond, so an all-gene error rewards predicting no change (0.75); the set is defined from ground truth, so the evaluation conditions on the answer (0.75); rankings depend on the convention, which must be stated (0.5); report under more than one convention (0.25).

</details>

**Q5.** Explain the GI and magnitude scores and why predicting interaction is harder than predicting profiles.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** A double perturbation is additive if its effect equals the sum of the two single effects, and genetic interaction is deviation from additivity; because "synergy" used loosely means only "more than I expected", a quantitative definition is required. GEARS fits the predicted double-perturbation profile against the two single profiles and uses the fitted coefficients to place the pair in an interaction taxonomy, reporting a magnitude score for how large the deviation from additivity is and a genetic-interaction score describing its character — synergy when the double does more than the sum, suppression or buffering when it does less, neomorphism when the response is qualitatively different from either single, and epistasis when one gene's effect masks the other's. Both quantities are needed, since a large magnitude without a characterisation says only that something happened, while a character without a magnitude may be describing noise. Predicting the interaction is strictly harder than predicting the profile because the interaction is the small residual left after the large additive component has been removed, so a model can predict profiles accurately while predicting interactions no better than chance simply because the additive part dominates the profile error. That matters because the additive pairs are the null hypothesis and need no model at all, so the method's scientific value rests entirely on the interaction predictions, and a paper that reports only profile accuracy has not demonstrated what the method is for.

**Grading keywords:** additivity as the null and interaction as deviation, with a quantitative definition required (0.5); magnitude score plus GI score, naming at least three interaction categories (0.75); interaction is the residual after the dominant additive part, so good profiles can coexist with chance-level interaction (0.75); additive pairs need no model, so value rests on interaction (0.5).

</details>

**Q6.** State the baseline critique and how it should be interpreted.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Subsequent benchmark work showed that on the standard metrics and data splits, simple baselines are competitive with GEARS and with foundation-model approaches to the same task: in particular a predictor that outputs the mean post-perturbation profile averaged over all training perturbations, ignoring entirely which gene was perturbed, and a predictor that simply outputs the unperturbed profile. The explanation is structural rather than a matter of implementation: perturbations share a large common response, comprising stress and proliferation programmes and the shared downstream consequences of disrupting almost anything, so the mean perturbed profile captures much of the variance in the target, and a metric averaged across perturbations rewards getting that common component right regardless of whether any perturbation-specific signal was captured. The correct interpretation is not that the method is useless but that the metric does not measure what the method is for: the quantity of scientific interest is the perturbation-specific deviation, and the standard evaluation does not isolate it. Three fixes follow — always report the trivial baselines, since each is one line in a table and their absence is now a reason to distrust a paper; evaluate the residual after the common response has been removed so that the score reflects perturbation-specific signal; and evaluate on the task the method is actually sold for, namely prospective prioritisation, by ranking unmeasured pairs, measuring the top-ranked ones and reporting the hit rate against a random or annotation-based ranking, which is a prediction about the future and cannot be gamed by a metric choice.

**Grading keywords:** mean perturbed profile and unperturbed profile are competitive on standard metrics (0.75); explained by a large shared response that an averaged metric rewards (0.75); the metric does not measure what the method is for, rather than the method being useless (0.5); the three fixes, baselines, residual evaluation, prospective prioritisation (0.75).

</details>

**Q7.** Why is GEARS's prospective experimental validation the most valuable part of the paper?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Because it is the only part that cannot be affected by the choices that make the retrospective evaluation fragile. In the prospective setting the model ranks pairs that have not been measured, a subset is selected on the basis of that ranking, and the measurement is then performed, so the ground truth is generated after the prediction is fixed; no differentially expressed gene set can be chosen using the answer, no split can be constructed favourably, and no metric can be selected after seeing the results. It also tests the quantity the method is actually for: given the arithmetic of the combinatorial space, the method's purpose is to decide which few hundred pairs to measure next, so the appropriate figure of merit is the enrichment of real interactions among the top-ranked predictions relative to a random or annotation-based ranking, and that is exactly what a prospective experiment measures. The argument generalises beyond this paper and is the same one made for CRISPR interference screens as a benchmark for sequence models: an interventional test performed after the prediction is committed is a different and stronger kind of evidence than any held-out correlation, because the held-out data already existed and every analytic choice was made with knowledge of it. For the same reason, a prospective validation should report how many candidates were selected and by what rule, since selecting the top few from a long ranking and reporting only those confirmed is not a hit rate.

**Grading keywords:** truth is generated after the prediction is fixed, so no post-hoc DE sets, splits or metric choices (0.75); tests the actual purpose, prioritisation, with enrichment over a random or annotation baseline as the figure of merit (0.75); generalises to CRISPRi as interventional evidence versus held-out correlation (0.5); must state the selection rule and number tested (0.25).

</details>

**Q8.** How would you evaluate whether GEARS has learned anything beyond Gene Ontology?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The question is whether performance exceeds what the annotation structure alone supplies, so the comparison must hold everything else fixed and vary only the graph. The first arm is a prediction made directly from the Gene Ontology graph with no learning at all — for an unperturbed gene, the average measured profile of its annotated neighbours — since if GEARS does not beat that, its contribution is the aggregation and not the model. The second is GEARS with the knowledge graph replaced by a randomly rewired graph preserving degree, which establishes how much of the performance depends on the annotations being correct rather than on there merely being a graph. The third is GEARS with the graph replaced by alternative gene representations from a different modality — a co-expression-derived or protein-interaction-derived or sequence-derived embedding, of the kind catalogued on the gene-embedding hub page — which tests whether Gene Ontology specifically matters or any reasonable gene similarity would do. Throughout, performance must be stratified by annotation density and by how well studied each gene is, since the circularity concern is that Gene Ontology is curated from published experiments and therefore encodes what is already known; the decisive evidence would be strong performance on genes with sparse annotation, where the graph supplies little, because that is where a genuine model of perturbation biology would show itself. Finally I would check the interaction predictions separately rather than profile accuracy, since the additive component is largely recoverable from pathway membership while the non-additive residual is not.

**Grading keywords:** a no-learning GO-neighbour-average arm as the decisive baseline (0.75); degree-preserving rewired graph to test whether annotation correctness matters (0.75); alternative-modality embeddings to test whether GO specifically matters (0.5); stratify by annotation density, with sparsely annotated genes as the decisive case given GO's circularity (0.75); evaluate interactions rather than profiles (0.5).

</details>

**Q9.** Design the benchmark that would settle whether perturbation prediction works.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The claim is that a model predicts the perturbation-specific transcriptional response, so the benchmark must isolate that quantity and must be prospective where possible. I would fix a held-out evaluation in which the splits are defined explicitly along the three regimes that differ in difficulty — unseen single genes, pairs with one gene seen singly, and pairs with neither seen — and report them separately rather than pooled, because a pooled figure is dominated by the easiest regime. Every arm would be scored against three mandatory baselines: the unperturbed profile, the mean perturbed profile over training perturbations, and a knowledge-graph-neighbour average with no learning, since the recent literature shows the first two are competitive and the third isolates the contribution of the model over the annotation. The primary metric would be computed on the residual after subtracting the common perturbation response, so that the shared stress and proliferation programme cannot carry the score, and the differentially expressed gene set would be fixed in advance from independent data rather than chosen from the truth, with a sensitivity analysis under the alternative conventions. Interaction prediction would be evaluated separately from profile prediction, since the additive component is largely recoverable from pathway membership while the non-additive residual is the object of interest, and would be scored by whether the predicted interaction category and magnitude match the measured ones. The decisive arm is prospective: rank a large set of unmeasured pairs, commit the ranking publicly, measure a fixed number from the top and a matched number sampled at random and from an annotation-based ranking, and report the enrichment of genuine interactions in each, stating the selection rule and the number tested. I would additionally require evaluation in a second cell type, since perturbation effects are strongly cell-type-dependent and transfer is the main unestablished claim, and I would report the reproducibility of the measurements themselves between replicates, since that bounds the correlation any method could attain.

**Grading keywords:** separate reporting of the three generalisation regimes rather than a pooled figure (0.75); three mandatory baselines, unperturbed, mean perturbed, and no-learning graph neighbour average (0.75); score the residual after the common response, with the DE set fixed in advance plus a sensitivity analysis (0.75); interactions evaluated separately by category and magnitude (0.5); a committed prospective ranking with matched random and annotation controls and a stated selection rule (0.75); a second cell type, and replicate reproducibility bounding the ceiling (0.5).

</details>
