# Playbook: How to Read a Method Paper Critically

**Keywords:** how to read a paper, critical reading, question types, metrics glossary, benchmark fairness, evaluation checklist, answer template, methods appraisal

> **What this page is.** A reusable checklist for interrogating any computational-biology method paper: the six questions worth asking of every one, a metrics glossary, and a fairness checklist for benchmarks. It is framed as questions rather than answers because the questions transfer; the specifics of each paper do not.

## The six questions worth asking of any method paper

🧮 **Why these six.** They correspond to the six places a method paper can be wrong or oversold: what the data actually measures, whether the metrics mean anything, what preprocessing threw away, whether the comparison was fair, what the model internally does, and what it was trained on. Working through them is a reliable way to form your own judgement rather than inheriting the abstract's.


| # | Type | Typical wording | What a complete answer contains | Where to look in the paper |
|---|---|---|---|---|
| 1 | **Technology / biology** | "Which molecular features does assay X profile? Are they related?" | Name both features; state the causal link (e.g. open chromatin → promoters/enhancers → expression) | Intro, first Results figure, Methods "Data" |
| 2 | **Metrics** | "Which (unsupervised) metrics are used? How are they computed? Do absolute values mean anything? Are they appropriate for tissue X?" | Name + 2–3-sentence computation + range/interpretation + a context where the metric misleads | Methods "Evaluation", figure captions, Supplement |
| 3 | **Data dimensionality / preprocessing** | "Why do dimensions differ across modalities? Why is that a problem? What did the authors do?" | Technology-driven feature counts; the model constraint; the authors' fix **and** their evidence (ablation, Discussion quote) | Methods preprocessing, Discussion, Supplementary ablations |
| 4 | **Benchmark design & fairness** | "Which methods were compared? Categorise them. How were parameters chosen? One reason it's fair, one not. Design a fairer experiment." | Full list in two groups; "default parameters"; fair (users use defaults) vs unfair (different inputs, no tuning); concrete improved experiment | Results benchmark paragraph, Methods "Baselines", Supplementary tables |
| 5 | **Model internals with math** | "What do the attention weights represent? Intuition, then formal definition. Trends? Confounders?" | Intuition first; equations (score → softmax → weighted sum); figure references; a confounder plus whether the authors addressed it | Methods equations, main figures, Extended Data |
| 6 | **Training & loss** | "What data is the model trained on? Which loss? Components mathematically and intuitively? Did they ablate them?" | Training set (often *the same dataset*, unsupervised); each loss term written out; role of each; the ablation figure, with a critique and a better ablation | Methods "Loss", Extended Data ablation |

## How the answers on this site are structured

Every answer under **Show answer & key points** starts with `**Answer.**` and is written in complete sentences, so it stands on its own as an explanation rather than as notes. The `**Key points:**` line below it lists the specific claims the answer is making, so you can check your own account against it point by point.

## A template for structuring an answer

1. **One-line direct answer** — the claim itself, before any supporting detail.
2. **Mechanism / computation** in 2–3 sentences, or an equation.
3. **Evidence**: "Fig. 3e–i / Extended Data Fig. 5g–h / Methods eq. 11–17".
4. **Critique or nuance**: when it fails, a confounder, what's missing.
5. **Proposal** (if asked): a concrete experiment, what it controls for, and the metric you'd report.

## A workflow for reading a paper you have not seen before

- **First pass:** read the abstract, every figure title, the Methods headings and the Discussion. Build a one-page map: *task → inputs → model → loss → data → baselines → metrics → claims → limitations.* Most of what you need to judge a paper is in that map.
- **Second pass, per question:** search the PDF for the metric or method name, then read the corresponding Methods and Supplementary paragraphs. Record exact names — all baselines, all datasets — because vagueness here is where unfair comparisons hide.
- **Using this site:** the search box in the sidebar finds concepts across every page. The **Find on page** box at the top of each page highlights every hit, and Enter jumps to the next.
- **Write down what you could not determine.** The things a paper does not let you check are usually the most informative thing about it.

## Metrics glossary

| Metric | Computation | Range / reading | Misleads when |
|---|---|---|---|
| **Moran's I** | $I=\frac{N}{W}\frac{\sum_{ij}w_{ij}(x_i-\bar x)(x_j-\bar x)}{\sum_i (x_i-\bar x)^2}$ with spatial weights $w_{ij}$ | −1 (dispersed) … 0 (random) … 1 (compact domains) | Tissue is inherently disordered (tumour); rewards oversmoothing |
| **Jaccard (kNN overlap)** | $\lvert N_k^{\text{mod}}(i)\cap N_k^{\text{joint}}(i)\rvert / \lvert N_k^{\text{mod}}(i)\cup N_k^{\text{joint}}(i)\rvert$, averaged | 0–1; 1 = neighbourhoods fully preserved | A noisy modality's neighbours *should* not be preserved |
| **ARI** | Pair-counting agreement of two partitions, corrected for chance | ≈0 random, 1 perfect (can be <0) | Depends on number and size of clusters; favours balanced clusters |
| **NMI / AMI** | $\frac{I(U;V)}{\text{mean}(H(U),H(V))}$; AMI chance-corrected | 0–1 | NMI is inflated by many small clusters (use AMI) |
| **Homogeneity / completeness / V-measure** | Each cluster contains one class / each class lies in one cluster / their harmonic mean | 0–1 | Trivial solutions (one cluster per cell → homogeneity 1) |
| **ASW (silhouette)** | $s(i)=\frac{b(i)-a(i)}{\max(a,b)}$; cell-type ASW (high good), batch ASW (low/rescaled good) | −1…1 | Assumes convex, compact clusters; misleads for trajectories |
| **LISI (iLISI/cLISI)** | Inverse Simpson index of batch (or label) in a perplexity-weighted kNN neighbourhood | 1 … #batches | High iLISI is also reached by *over*-correction (mixing distinct types) |
| **kBET** | χ² test that local batch proportions equal global ones | Rejection rate 0–1 (low good) | Sensitive to unequal cell-type composition across batches |
| **Graph connectivity** | Per label, size of the largest connected component in the kNN graph / label size | 0–1 | Ignores within-label structure |
| **FOSCTTM** | Fraction of cells closer than the true match in the other modality (paired data) | 0 perfect, 0.5 random | Needs ground-truth pairs |
| **AUROC** | $P(s^+>s^-)$ | 0.5 random | Rare positives (looks great with mostly false hits) |
| **AUPRC / AP** | Area under precision–recall | Baseline = prevalence | Not comparable across datasets with different prevalence |
| **Pearson / Spearman** | Linear / rank correlation | −1…1 | Dominated by outliers (Pearson); ignores scale (both) |
| **RMSE / L2** | $\sqrt{\frac1n\sum(\hat y-y)^2}$ | ≥0 | "No change" baselines can be hard to beat when most genes don't move |
| **Pearson delta** | Correlation of predicted vs observed *change* from control | −1…1 | Inflated by systematic perturbed-vs-control shifts |
| **JSD (profile)** | Jensen–Shannon divergence of normalised base-level profiles | 0–1 (low good) | Noisy at low coverage |
| **Insulation score corr.** | Correlation of TAD-boundary strength tracks (Hi-C) | −1…1 | Ignores loops / long-range contacts |
| **GDT_TS / lDDT** | % residues under distance cut-offs (global / local, superposition-free for lDDT) | 0–100 | Multi-domain hinge motion penalises GDT |
| **ADS / reciprocal recall** | Mean diagonal of a cross-species match matrix / row- **and** column-max | 0–1 | No margin; excluded species-specific types |

## Generic fairness checklist for any benchmark

- Same **inputs and preprocessing** for all methods? (HVGs, PCA dims, normalisation)
- **Default vs tuned** hyperparameters? Did only the new method get tuned?
- **Train/test leakage**? Unsupervised methods trained *on* the evaluation data; foundation models pretrained on evaluation atlases; overlapping genomic intervals.
- **Ground truth** produced by one of the compared pipelines (circularity)?
- **Metric choice** favours the method's inductive bias (e.g. spatial smoothing → Moran's I)?
- **Variance**: seeds, CIs, paired tests; datasets per tissue type.
- **Fix proposal**: tune the top-1/2 competitors; equalise inputs; held-out data never seen in (pre)training; add supervised metrics where labels exist; systematic ablation over *all* datasets.
