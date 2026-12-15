# GraphReg: Chromatin-Interaction-Aware Gene Regulation with Graph Attention

**Paper:** Karbalayghareh, A., Sahin, M. & Leslie, C. S. "Chromatin interaction–aware gene regulatory modeling with graph attention networks." *Genome Research* 32, 930–944 (2022). [doi:10.1101/gr.275870.121](https://doi.org/10.1101/gr.275870.121)
**Lecture link:** L4 ("2022: Using graph attention networks to exploit the connectivity of distal elements up to 2 Mb away in the genome, GraphReg models gene regulation from DNA or/and chromatin features"). Compare [Enformer](papers/enformer.md) (attention over sequence positions) and [UniversalEPI](papers/universalepi.md) (predicts the contacts themselves).
**Keywords:** graph attention network, GAT, graph neural network, Hi-C, HiChIP, Micro-C, adjacency graph, 5 kb bins, 6 Mb region, Epi-GraphReg, Seq-GraphReg, CAGE, negative log-likelihood, Poisson, multi-task auxiliary epigenomic prediction, feature attribution, CRISPRi-FlowFISH, TAP-seq, in silico motif ablation, TF knockout, cross-cell-type generalisation

> **TL;DR.** Enformer lets the model *learn* which distant positions matter. GraphReg instead **tells** it, by building a graph whose edges are **measured 3D contacts** (Hi-C, HiChIP or Micro-C) between 5 kb bins and propagating information along that graph with **graph attention layers**. Two variants: **Epi-GraphReg** takes 1D epigenomic tracks as input (and so transfers to new cell types), while **Seq-GraphReg** takes DNA sequence and predicts epigenomic tracks as an auxiliary task before the graph layers. Both beat their CNN counterparts at predicting CAGE expression, and their feature attributions rank functional enhancers better, as validated by **CRISPRi-FlowFISH** and **TAP-seq**.

---

## 1. Background: the enhancer-assignment problem

Two long-standing problems motivate the paper: **linking distal enhancers to their target genes**, and **modelling how much each enhancer contributes to expression**. Sequence-only models must infer both from sequence; the class-imbalance analysis in [Karollus *et al.*](papers/karollus-enhancers.md) shows why that is hard, since genuine distal regulators are vastly outnumbered by candidate elements as distance grows.

GraphReg's premise is that contact assays already measure which regions communicate, so a model should be given that structure as an **inductive bias** rather than being asked to rediscover it.

## 2. Inputs → outputs

| | Epi-GraphReg | Seq-GraphReg |
|---|---|---|
| 1D input | Epigenomic tracks (H3K4me3, H3K27ac, DNase/ATAC) over a **6 Mb** region in **5 kb bins** | One-hot **DNA sequence** over the same region |
| 3D input | Adjacency matrix from Hi-C, H3K27ac HiChIP or Micro-C at 5 kb resolution; for a 6 Mb region this is $N = 1200$ bins, so a $1200\times1200$ graph | Same |
| Intermediate | — | Auxiliary prediction of the epigenomic tracks from sequence (CNN + dilated convolutions), which forces a useful latent representation |
| Architecture | CNN layers for local 1D representations → **graph attention (GAT) layers** propagating over the contact graph | Same graph stage, applied to the sequence-derived representation |
| Output | **CAGE** expression at each bin (hence per gene) | Same |
| Contacts used | Hi-C (FDR 0.001) for GM12878, H3K27ac HiChIP (FDR 0.01) for K562, Micro-C (FDR 0.1) for hESC, H3K27ac HiChIP (FDR 0.1) for mESC | H3K27ac HiChIP (FDR 0.1) for GM12878, K562, mESC; Micro-C (FDR 0.1) for hESC |

**Why 2 Mb.** Edges are kept between bins within about 2 Mb, which covers essentially all intra-TAD enhancer–promoter communication while keeping the graph sparse.

## 3. Method: what graph attention adds

A **graph attention layer** updates each node's representation as a weighted average of its graph neighbours' representations, where the weights are **learned attention coefficients** computed from the pair of node features. Compared with a plain graph convolution, which averages neighbours with fixed (degree-based) weights, attention lets the model decide that *this* contacted enhancer matters and *that* one does not, even though both are edges in the graph.

Compared with **Enformer's self-attention**, the difference is where the structure comes from: Enformer can attend between any pair of positions in its window and must learn which pairs matter from data, whereas GraphReg can only propagate along measured contacts but gets that restriction for free. The exam-relevant framing is **inductive bias versus flexibility**: GraphReg injects true 3D information and so needs less data to find the right partners, but it can never recover a regulatory link that the contact assay missed, and it inherits every false positive and false negative of the contact map and of its FDR threshold.

**Loss.** Expression counts are modelled with a count likelihood, and performance is reported as **negative log-likelihood** on held-out genes, broken down for all genes, expressed genes (CAGE ≥ 5) and expressed genes with at least one 3D interaction — a sensible stratification, because the graph can only help for genes that actually have contacts.

## 4. Results

- **GraphReg beats its CNN counterparts** on expression prediction, with the margin largest in the "interacting" gene subset, which is the appropriate place to look.
- Epi-GraphReg **transfers across cell types**: because its inputs are cell-type-specific epigenomic tracks and contacts, a model trained in one cell type can be applied to another by supplying that cell type's data.
- **Enhancer ranking:** feature attribution on trained models ranks functional enhancers better than CNN baselines, validated against **CRISPRi-FlowFISH** (Fulco *et al.*) and **TAP-seq** (Schraivogel *et al.*) — that is, against perturbation data rather than correlation.
- **Seq-GraphReg + in silico motif ablation** accurately predicts direct TF targets, validated against CRISPRi TF-knockout experiments.

## 5. Limitations

- Requires a **contact map** for the cell type of interest, which is expensive; the quality of the graph and the FDR threshold used to define edges directly shape the result.
- Contacts are **not function**: a measured contact does not imply regulation, and a regulatory link can exist without a strong called contact.
- **5 kb bins** blur individual elements, so attributions point to a bin rather than a base.
- Predicts **CAGE** at bins, which measures transcription initiation rather than mature mRNA, and no splicing or stability.
- Graph construction, thresholds and normalisation differ between assays, so cross-assay comparisons are confounded.
- Shares the general caveat that attribution-based enhancer ranking reflects the model, so perturbation validation is essential — which, to the paper's credit, it provides.

## 6. Exam-style questions

**Q1.** What are the two inputs to Epi-GraphReg and what does it predict?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The first input is a set of one-dimensional epigenomic tracks for the cell type of interest, such as H3K4me3, H3K27ac and chromatin accessibility, binned at five kilobases across a six-megabase genomic region. The second input is a three-dimensional contact graph for the same region, derived from Hi-C, H3K27ac HiChIP or Micro-C, in which nodes are the five-kilobase bins and edges connect bins with significant contacts up to about two megabases apart. The model predicts CAGE expression in each bin, which gives the transcription-initiation level of the genes located in those bins.

**Grading keywords:** 1D epigenomic tracks in 5 kb bins over a 6 Mb region (0.5); contact graph over the same bins, edges up to about 2 Mb (0.5); CAGE expression per bin (0.5).

</details>

**Q2.** How does a graph attention layer differ from a plain graph convolution?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Both update a node's representation from the representations of its neighbours in the graph, but a plain graph convolution uses fixed weights determined only by the graph structure, typically a normalisation by node degree, so every neighbour contributes in proportion to a purely topological quantity. A graph attention layer instead computes a learned attention coefficient for each edge from the features of the two nodes it connects and normalises these coefficients over each node's neighbourhood, so the model can weight an individual contacted region strongly or ignore it depending on what that region looks like. In this setting that is the difference between treating all contacted bins as equally relevant and learning that a contacted bin carrying strong H3K27ac matters while a contacted bin without regulatory marks does not.

**Grading keywords:** both aggregate over neighbours (0.25); convolution uses fixed degree-based weights (0.5); attention computes learned per-edge weights from node features, with the biological consequence (0.75).

</details>

**Q3.** Why does the paper report results separately for "expressed genes with at least one 3D interaction"?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The graph layers can only contribute where there are edges to propagate along, so genes in bins with no significant called contacts are predicted essentially as the convolutional baseline predicts them, and including them dilutes any genuine improvement from the three-dimensional information. Reporting the interacting subset separately isolates the population where the method's central claim applies and shows the largest and most interpretable margin there, while reporting all genes and all expressed genes as well prevents the stratification from looking like cherry-picking. It also makes clear how much of the overall performance is attributable to the contact graph as opposed to the local epigenomic or sequence signal.

**Grading keywords:** graph helps only where edges exist (0.75); isolates the relevant population and prevents dilution (0.5); honest reporting of all strata (0.25).

</details>

**Q4.** Contrast how GraphReg and Enformer obtain long-range information, and state the trade-off.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Enformer uses self-attention over the positions of its own input window, so any pair of positions can in principle exchange information and the model must learn from training data which pairs matter, with relative positional encodings giving it only a notion of distance. GraphReg restricts communication to pairs of bins that are connected in a measured contact graph derived from Hi-C, HiChIP or Micro-C, and learns attention weights only over those edges. The trade-off is inductive bias against flexibility: GraphReg is given true three-dimensional information and therefore needs far less data to identify the correct regulatory partners, which is a real advantage given how rare genuine distal regulators are among candidate elements, but it can never recover a regulatory relationship that the contact assay failed to call, it inherits the false positives of the contact map and the arbitrariness of the significance threshold, and it needs an expensive contact experiment for every cell type, whereas Enformer needs only sequence.

**Grading keywords:** learned attention over all positions versus attention restricted to measured contacts (0.75); bias helps with rarity of true distal links (0.5); dependence on assay quality, thresholds and cost (0.75).

</details>

**Q5.** Explain the role of the auxiliary epigenomic prediction task in Seq-GraphReg.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Seq-GraphReg starts from DNA sequence, which must first be converted into a representation of regulatory activity before propagating anything along the contact graph, and the number of genes available as expression labels is far too small to learn such a representation from scratch. The model therefore first predicts the epigenomic tracks themselves from sequence with convolutional and dilated convolutional layers, a task with dense genome-wide labels, and the latent representation learned for that purpose is what the graph attention layers then integrate over the contact graph to predict expression. The auxiliary task thus acts as a form of supervision-rich pretraining within the same model, ensuring the sequence encoder learns features corresponding to regulatory state rather than overfitting the small expression target.

**Grading keywords:** sequence must become a regulatory representation first (0.5); expression labels are too few, epigenomic labels are dense (0.75); auxiliary task shapes the latent representation fed to the graph (0.25).

</details>

**Q6.** The paper validates enhancer rankings with CRISPRi-FlowFISH and TAP-seq rather than with correlation. Why is this the right choice?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Correlational evidence, such as showing that highly attributed regions carry active chromatin marks or contact the promoter, is circular here, because the model's inputs are exactly those marks and contacts, so agreement is guaranteed by construction rather than informative about whether the element actually regulates the gene. CRISPRi-FlowFISH and TAP-seq instead perturb candidate elements directly and measure the resulting change in target-gene expression, providing a ground truth that is independent of the model's inputs and that answers the causal question the attributions are claimed to answer. This makes the comparison a genuine test: a method can only rank functional enhancers above non-functional ones if its attributions track the measured perturbation effect rather than the general regulatory appearance of the region.

**Grading keywords:** mark and contact correlation is circular given the inputs (0.75); perturbation measures the causal quantity independently (0.75).

</details>

**Q7.** GraphReg uses different contact assays and FDR thresholds for different cell types. What problem does that create and how would you address it?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The graph is the model's inductive bias, and its density and reliability depend on both the assay and the significance threshold, so a cell type analysed with H3K27ac HiChIP at a lenient threshold receives a graph that is both denser and biased toward acetylation-marked contacts, while one analysed with Hi-C at a stringent threshold receives a sparser and more conservative graph. Any comparison of performance across those cell types therefore confounds the biology with the input graph, and a reported improvement could reflect a more permissive threshold rather than better modelling. The remedy is to hold the graph construction fixed when comparing, by processing all cell types with the same assay type where possible, by sweeping the threshold and reporting performance as a function of graph density, and by including control graphs such as distance-matched random edges or a purely distance-based graph, so that the contribution of real contacts can be separated from the contribution of simply having more edges.

**Grading keywords:** graph density and assay bias confound cross-cell-type comparison (0.75); sweep thresholds and report versus density (0.5); random or distance-matched control graphs (0.5).

</details>

**Q8.** A gene's expression is predicted well by Epi-GraphReg but the model's attributions place all the weight on the promoter bin. What are the possible explanations?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The simplest explanation is biological: many genes, particularly housekeeping genes with CpG-island promoters, are largely determined by promoter activity, so concentrated attribution is correct. A second explanation is that the contact graph for that locus is uninformative, either because no significant distal contacts were called at the chosen threshold or because the assay had insufficient depth there, leaving the graph layers nothing to propagate. A third is a modelling artefact: the promoter bin's own marks, such as H3K4me3 and accessibility, are by far the strongest predictors available, so a model minimising overall loss may rely on them and effectively ignore weaker distal contributions, which is the same promoter-dominance phenomenon that Karollus and colleagues documented for sequence models. Distinguishing these requires checking the number and strength of called contacts at the locus, testing whether removing the distal bins changes the prediction, and comparing against perturbation data for the candidate enhancers.

**Grading keywords:** genuinely promoter-driven gene (0.5); sparse or low-quality graph at that locus (0.5); promoter marks dominate the loss, echoing Karollus (0.5); diagnostic checks (0.25).

</details>

**Q9.** Design an experiment to determine whether GraphReg's advantage comes from real 3D information or merely from having a second input modality.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The decisive comparison is against graphs that preserve everything except the biological specificity of the contacts. I would retrain the identical architecture with, first, a distance-only graph in which every pair of bins within two megabases is connected with a weight that is a smooth function of genomic separation, second, a degree-preserving randomised graph in which the real edges are rewired at random while keeping each node's number of edges and the distribution of edge lengths, and third, a graph taken from a different, unrelated cell type. If the advantage is due to genuine three-dimensional information, performance should fall markedly with all three controls, most sharply for the mismatched cell type on genes whose contacts differ between the two cell types, and the gap should be concentrated in the subset of genes with called interactions. If instead performance is largely preserved, the gain is attributable to having an additional smoothing mechanism over neighbouring bins rather than to the contacts themselves. I would report results stratified by the number of contacts per gene and with several random seeds, since graph randomisation introduces variance.

**Grading keywords:** distance-only graph control (0.5); degree- and length-preserving rewiring (0.75); mismatched cell-type graph (0.5); stratified reporting and explicit expected outcome under each hypothesis (0.5).

</details>
