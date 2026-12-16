# DriverOmicsNet: Graph Convolutional Multi-omics Exploration of Cancer Driver Genes

**Paper:** Dai, Y.-H., Chang, C.-J., Shen, P.-C., Jheng, W.-L., Lee, D.-J. & Chen, Y.-G. "DriverOmicsNet: an integrated graph convolutional network for multi-omics exploration of cancer driver genes." *Briefings in Bioinformatics* 26(4), bbaf412 (2025). [doi:10.1093/bib/bbaf412](https://doi.org/10.1093/bib/bbaf412) · [PubMed 40692180](https://pubmed.ncbi.nlm.nih.gov/40692180/)
**Lecture link:** Multi-omics integration and graph neural networks (pairs with [SurvBoard](papers/survboard.md) for the evaluation critique).
**Keywords:** graph convolutional network, GCN, multi-omics, STRING PPI, WGCNA, co-expression, cancer driver genes, DriverDBv3, TopKPooling, GNNExplainer, HRD, stemness, immune cluster, tumour stage, survival, TCGA, GTEx, accuracy, F1, MCC, AUC

> **TL;DR.** Each patient is represented as a **graph whose nodes are cancer driver genes** carrying multi-omics node features (expression, CNV, mutation, methylation). Two graphs are used per cancer type: a **STRING protein–protein interaction** graph (prior knowledge) and a **WGCNA co-expression** graph (data-derived). Each is encoded by its own GCN, and the two latent vectors are concatenated to predict five binary phenotypes: **HRD, stemness, immune cluster, tumour stage and survival**. Combining both graphs beat either alone; **GNNExplainer** identified the most important nodes, edges and omics layers.

> **🧭 EXAM USE.** DriverOmicsNet is the course's example of **label circularity**: the immune-cluster label is itself derived by clustering expression signatures, so predicting it from expression is partly circular — which explains why those models score highest and survival fails. Also know why median-splitting survival is wrong.

## 1. Inputs → outputs

| | Content |
|---|---|
| Nodes | Cancer driver genes from DriverDBv3, 8 features each |
| Node features | mRNA expression, CNV (GISTIC2), binary somatic mutation (MC3), and methylation (probes grouped by region, compressed per gene with an autoencoder) |
| Edges | STRING PPI (combined score > 0.4) and WGCNA (distance correlation, thresholded to a comparable edge count) |
| Architecture | Per graph: 4 GCN layers (ReLU) + TopKPooling + global pooling + concatenation of layer outputs + MLPs; then the two graph embeddings are concatenated and passed through two MLPs |
| Targets | HRD (median split), stemness (median split), immune cluster (from hierarchical clustering of 68 immune signatures), stage (1–2 vs 3–4), survival (median split) |
| Data | TCGA via UCSC Xena: 15 cancer types, 5,555 tumours; GTEx healthy tissue (2,656 samples) as mRNA controls; 8:2 split with fivefold cross-validation |

## 2. Results and interpretation

- WGCNA-based models beat STRING-only models on all five labels; the **combined** model improved test accuracy by about 0.1% (HRD) up to 15.2% (survival).
- Best models: STAD for HRD (AUC 0.9604, MCC 0.8368, F1 0.9102); SKCM for immune cluster (AUC 0.9195, MCC 0.7745). Immune-cluster models were the most accurate overall (≈89–95%); **no survival model reached the top 30**.
- **GNNExplainer** node/edge masks: gene expression was the most important feature type, then CNV; mutation status least; methylation importance varied by cancer type.

⚖️ **Critique for exams.** The targets are **median splits of continuous quantities** (HRD, stemness, survival), which makes the task artificially balanced and discards information. Immune cluster is itself **derived by clustering expression signatures**, so predicting it from expression is partly circular, which plausibly explains why those models score highest while survival fails. MOGONET and similar methods are discussed but **not benchmarked directly**, so the comparisons are internal (STRING vs WGCNA vs combined). Any claim should be checked against a simple baseline such as penalised logistic regression on the same features.

## 3. Limitations (authors)

Dependence on data quality and completeness; no modelling of temporal change; high computational cost; untested on rare cancers and small cohorts; STRING has coverage gaps and possibly spurious interactions.

## 4. Exam-style questions

**Q1 (2 pts).** Why combine a STRING PPI graph with a WGCNA co-expression graph, and what does each contribute?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The STRING graph encodes prior knowledge of physical and functional protein interactions, which is independent of the dataset and therefore provides structure that is not fitted to the cohort, but it is incomplete and biased towards well-studied proteins. The WGCNA graph is built from correlations within the data, so it captures cancer-type-specific co-expression relationships that are missing from curated databases, but it risks encoding cohort-specific noise and confounders. Using both lets the two GCNs provide complementary views, and the paper reports that the combined model outperformed either graph alone, with the largest gain for the survival label.

**Grading keywords:** prior knowledge, dataset-independent but incomplete (0.75); data-driven, cancer-specific but noisy (0.75); complementarity and empirical gain (0.5).

</details>

**Q2 (2 pts).** The immune-cluster models perform best and the survival models worst. Give a methodological explanation for each and propose a fairer evaluation.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The immune-cluster label was itself produced by hierarchically clustering immune gene-expression signatures, so the model is being asked to recover a label that is a deterministic function of the very expression features it receives, which makes the task partly circular and inflates accuracy. Survival, by contrast, depends on treatment, comorbidity, stage and chance in addition to tumour biology, and dichotomising it at the median also discards information and creates an arbitrary boundary near the split point, so molecular features alone can explain only a small part of it. A fairer evaluation would keep survival on its original censored scale and score it with a concordance index and an integrated Brier score rather than as a median split, would compare against a clinical-variables-only baseline and a penalised linear model on the same features, and would exclude labels derived from the input features or at least report them separately as a sanity check.

**Grading keywords:** immune label derived from expression → circularity (0.75); survival is multifactorial and dichotomised (0.75); proper survival metrics and baselines (0.5).

</details>

**Q3.** Why are median splits of continuous outcomes a poor choice?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Dichotomising a continuous quantity at its median discards most of the information it carries, since a patient just above the median and one far above it are treated as identical while a patient just above and one just below, who are almost the same, are treated as opposites; statistical power is lost and the effect estimate depends on an arbitrary cut point that has no biological meaning and will fall elsewhere in another cohort, which harms transportability. It also creates a misleading appearance of a balanced classification problem, since a median split guarantees equal classes, so accuracy becomes interpretable against a fifty per cent baseline and looks respectable even when the underlying continuous prediction is poor. For survival the objection is stronger still, because dichotomising at a median requires handling censored patients, whose survival time is unknown, either by excluding them, which biases the sample, or by assuming something about them; the correct treatment keeps the outcome on its original censored time scale and uses a survival model scored by a concordance index together with an integrated Brier score for calibration. The appropriate alternative throughout is to model the continuous quantity directly, report correlation or explained variance together with calibration, and, if a clinical threshold is genuinely needed, apply it to the prediction afterwards rather than to the training label.

**Grading keywords:** discards information, arbitrary and non-transportable cut point, power loss, near-identical patients opposed (0.75); artificially balanced classes make accuracy look respectable against a 50 per cent baseline (0.5); for survival, censoring cannot be handled by a median split, so use a survival model with C-index and Brier score (0.75); model continuously and threshold the prediction, not the label (0.25).

</details>

**Q4.** Explain graph convolution and why a patient is represented as a graph here.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** A graph convolution updates each node's representation by aggregating the representations of its neighbours, typically as a normalised sum followed by a linear transformation and a nonlinearity, so stacking several layers lets information propagate over paths of increasing length and each node's final embedding summarises its neighbourhood in the graph rather than only its own features. Representing a patient as a graph whose nodes are cancer driver genes, each carrying that patient's expression, copy-number, mutation and methylation values, encodes the prior belief that genes do not act independently but through interactions, so that a mutation's consequence should be read in the context of its partners; it also gives a useful inductive bias with limited data, since parameters are shared across all nodes and the graph restricts which combinations of features the model can form, which is a far stronger constraint than a fully connected network over the same features. A pooling step, here TopKPooling followed by global pooling, then reduces the node embeddings to one vector per graph so that a patient-level prediction can be made. The accompanying cost is that the conclusion depends on the graph: a curated interaction network is incomplete and biased toward well-studied proteins, and a co-expression network is fitted to the cohort and can encode confounders, which is exactly why the paper uses both.

**Grading keywords:** aggregation over neighbours with shared parameters, depth propagating over longer paths (0.75); the graph encodes gene interaction as prior structure and acts as an inductive bias with limited data (0.75); pooling to a patient-level vector (0.25); the result depends on the graph, which is incomplete or cohort-fitted, motivating the use of both (0.5).

</details>

**Q5.** Set out the circularity in the immune-cluster label precisely.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The immune-cluster label was produced by hierarchically clustering sixty-eight immune gene-expression signatures, so it is a deterministic function of gene expression in the same tumours; the model then receives gene expression among its node features and is asked to predict that label. The task is therefore not prediction in the usual sense but recovery of a transformation of the input, and a model that performed it perfectly would have demonstrated only that it can reproduce a clustering, not that it has learned anything about tumour biology. That is the natural explanation for the pattern in the results, namely that immune-cluster models are the most accurate of the five at around eighty-nine to ninety-five per cent while no survival model reaches the top thirty, since survival depends on treatment, comorbidity, stage and chance in addition to tumour biology and is not a function of the input at all. The appropriate handling is either to exclude labels derived from the input features, or to report them separately and explicitly as a sanity check on the pipeline rather than as evidence of biological prediction, and in either case to compare against a trivial baseline such as penalised logistic regression on the same expression features, which would reveal how much of the accuracy is attributable to the graph architecture rather than to the circularity.

**Grading keywords:** the label is a deterministic function of expression, which is also an input feature (0.75); the task is recovery of a transformation of the input, not prediction (0.75); this explains immune highest and survival lowest, with survival depending on non-molecular factors (0.5); report such labels separately as sanity checks and compare with a penalised regression baseline (0.5).

</details>

**Q6.** What does GNNExplainer do and how far can its conclusions be trusted?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** GNNExplainer learns a mask over the nodes, edges and input features of a graph that retains the subgraph most responsible for the model's prediction, by optimising the mask to preserve the prediction while being sparse, so the output is an identification of which genes, which interactions and which omics layers the model relied on; here it indicated that expression was the most important feature type, followed by copy number, with mutation status least important and methylation varying by cancer type. Its conclusions are statements about the model rather than about biology, so they are informative only to the extent that the model is correct, and in this study the circularity of the immune-cluster label means that an explanation for those predictions may simply identify the signature genes that defined the label. The ranking of feature types is also partly an artefact of their statistical properties rather than their biological importance, since expression is continuous and dense while somatic mutation is sparse and binary, so mutation carries less variance per gene and will be down-weighted by any method that measures contribution to variance, regardless of its causal role. Like other attribution methods, the masks should additionally be checked for stability across random seeds, data subsamples and optimisation restarts before any individual gene or edge is interpreted, and any biological claim arising from them requires independent validation.

**Grading keywords:** learns a sparse node, edge and feature mask preserving the prediction, with the reported feature-type ranking (0.75); explains the model not the biology, and under circularity may merely recover the label's own signature genes (0.75); the feature-type ranking partly reflects density and variance, since mutation is sparse and binary (0.75); check stability across seeds and subsamples, and validate independently (0.25).

</details>

**Q7.** The combined model improved survival accuracy by 15.2%. How much weight should that carry?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Rather little as reported, for several reasons that should be addressed before the number is believed. The survival target is a median split, so the metric is classification accuracy on an artificially balanced problem rather than a survival measure; a fifteen-point gain on the task that was hardest and worst performed is also exactly where the largest gains appear by chance, since accuracy there is near the fifty per cent baseline and therefore has the most room and the most variance. The comparison is internal, between the STRING-only, WGCNA-only and combined variants of the authors' own model, with no external baseline such as penalised logistic regression on the same features or a clinical-variables-only model, and the benchmarking literature on multi-omics survival, SurvBoard in particular, finds that molecular models frequently fail to beat clinical variables alone, so without that comparison the gain cannot be placed. No variability is given, so it is not known whether fifteen points exceeds the spread across cross-validation folds and random seeds, and the paper's own statement that no survival model reached its top thirty suggests absolute performance remains poor whatever the relative gain. What would make it convincing is a proper survival analysis on the censored outcome with a concordance index and calibration, a clinical-only and a clinical-plus-molecular arm, an external baseline on identical features, variability across folds and seeds, and validation in an independent cohort.

**Grading keywords:** the target is a median split scored by accuracy on an artificially balanced problem (0.5); the largest relative gains appear where absolute performance is near baseline and variance is highest (0.75); internal comparison only, no external or clinical-only baseline, against SurvBoard's finding (0.75); no variability reported and absolute performance remains poor (0.25); what would convince, proper survival metrics, clinical arms, external baseline, seeds, independent cohort (0.5).

</details>

**Q8.** Design the baseline comparison this paper is missing.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The purpose is to establish how much of the performance is attributable to the graph architecture rather than to the features or to the labels, so the baselines must receive exactly the same inputs. The first is a penalised linear model, namely elastic-net logistic regression for the binary labels and a penalised Cox model for survival, fitted on the concatenated node features of all driver genes, which tests whether any nonlinearity or graph structure is needed at all; the second is a gradient-boosted tree model on the same features, which tests whether nonlinearity alone suffices without the graph. A third baseline is a graph-free neural network of comparable capacity, which isolates the contribution of the graph specifically rather than of depth. To test whether the particular graphs matter, I would add arms in which the STRING and WGCNA edges are randomly rewired while preserving the degree distribution, and an arm with only self-loops, since a model that performs as well on a randomised graph is not using the biology the graph was meant to encode. For the clinical labels, a clinical-variables-only model using stage, age and the other routine prognostic factors, and a clinical-plus-molecular model, are required, since the question is incremental value over information that is already free. Every arm would use the same folds, the same tuning budget and several seeds, with results reported per label and per cancer type and with variability shown, and labels derived from the input features would be reported separately as pipeline checks rather than as results.

**Grading keywords:** penalised linear models on identical concatenated features for each label type (0.75); boosted trees and a graph-free network of matched capacity to separate nonlinearity from graph structure (0.75); degree-preserving rewired-graph and self-loop-only arms to test whether the graphs matter (0.75); clinical-only and clinical-plus-molecular arms for incremental value (0.5); identical folds, budget and seeds, per-label reporting with variability, circular labels separated (0.25).

</details>

**Q9.** When is a graph neural network genuinely the right choice for multi-omics?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** It is the right choice when there is a trustworthy graph that encodes real constraints on how the features relate, and when the quantity to be predicted genuinely depends on those relations rather than on the features individually; in that situation the graph supplies an inductive bias that is more valuable than the flexibility it gives up, which matters most when samples are few relative to features, as they always are in multi-omics. It is also appropriate when the question itself is relational, for instance which pathway or module is perturbed, because the graph provides the vocabulary in which such an answer can be expressed, and when one wants interpretation in terms of subnetworks rather than individual features. It is the wrong choice when the graph is substantially wrong or incomplete, since a misleading structure constrains the model in the wrong direction and performs worse than no structure at all, and when the graph is derived from the same data as the features, as a co-expression network is, because the structure is then fitted rather than prior and can encode cohort-specific confounding. It is also unnecessary when a simple model on the same features performs as well, which must be checked rather than assumed and frequently turns out to be the case; and it is poorly suited to outcomes such as survival that depend heavily on non-molecular factors, where the limiting factor is the information content of the features rather than the model class. The decision should therefore be made empirically, against linear and graph-randomised baselines, rather than on the architecture's appeal.

**Grading keywords:** right when a trustworthy graph encodes real constraints and the target depends on relations, valuable as inductive bias with few samples (0.75); right when the question or the desired interpretation is relational (0.5); wrong when the graph is wrong, incomplete, or derived from the same data so the structure is fitted (0.75); unnecessary when simple models match, and poorly suited where the features lack the information, as for survival (0.5); decide empirically against linear and randomised-graph baselines (0.25).

</details>
