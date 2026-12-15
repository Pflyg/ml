# Deep-Learning Perturbation Prediction Does Not Yet Beat Simple Linear Baselines

**Paper:** Ahlmann-Eltze, C., Huber, W. & Anders, S. "Deep-learning-based gene perturbation effect prediction does not yet outperform simple linear baselines." *Nature Methods* 22, 1657–1661 (2025). [doi:10.1038/s41592-025-02772-6](https://doi.org/10.1038/s41592-025-02772-6) · [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC12328236/)
**Lecture link:** L9, after-lecture paper.
**Keywords:** perturbation prediction, Perturb-seq, CRISPRa, CRISPRi, double perturbation, genetic interaction, buffering, synergy, additive baseline, no-change baseline, linear model, gene embeddings, scGPT, scFoundation, Geneformer, UCE, scBERT, GEARS, CPA, Norman, Replogle, Adamson, L2 distance, Pearson delta

> **TL;DR.** Five foundation models (scGPT, scFoundation, scBERT, Geneformer, UCE) and two DL models (GEARS, CPA) are tested on predicting expression after **double** and **unseen single** perturbations. **None beat deliberately simple baselines.** The additive model wins on double perturbations; a linear model with embeddings matches or beats DL on single ones. Pretraining on *perturbation* data helps; pretraining on atlas data barely does.

## 1. Data

| Dataset | Perturbation | Task |
|---|---|---|
| Norman *et al.* | CRISPRa in K562: 100 single genes + 124 pairs | Double perturbation (62 held-out pairs) |
| Replogle *et al.* | CRISPRi in K562 and RPE1 | Unseen single perturbations |
| Adamson *et al.* | CRISPRi in K562 | Unseen single perturbations |

Phenotype: log-normalised pseudo-bulk expression per perturbation (19,264 genes).

## 2. Baselines

| Baseline | Prediction |
|---|---|
| **No change** | Control expression ($\hat y = y_{\text{ctrl}}$) |
| **Additive** | $\hat y_{AB} = y_A + y_B - y_{\text{ctrl}}$ (sum of single LFCs) |
| **Mean** | Average of training perturbations (single task) |
| **Linear model** | $Y_{\text{train}} \approx G\,W\,P^\top + b$; $G$ = gene embeddings, $P$ = perturbation embeddings (PCA or external, e.g. from scGPT/scFoundation/GEARS); $W$ by ridge least squares |

## 3. Metrics

- **Prediction error:** L2 (RMSE) over the 1,000 most highly expressed genes.
- **Pearson delta:** correlation of predicted vs observed **change** from control (direction rather than magnitude).
- **Interaction detection:** a double perturbation "interacts" if observed ≠ additive. Classes: **buffering** (combined effect smaller than additive), **synergistic** (larger), **opposite** (reverses direction). Pairs whose singles push the read-out in opposite directions go to "other". Evaluated with TPR vs false discovery proportion.

## 4. Key results (Fig. 1)

- **Fig. 1a (prediction error):** all models have higher error than the **additive** baseline. "No change" is among the worst here (it ignores the large single effects).
- **Fig. 1c (interaction detection):** no model beats **"no change"**, which is among the best here. Since most true interactions are *buffering* (the combined effect is smaller than additive), predicting "nothing extra happens" relative to control looks like buffering at every pair, giving decent TPR at low FDP.
- **Fig. 1f:** models mostly predict buffering and rarely synergy. **Geneformer predicts many more synergistic interactions, but these are mostly wrong**: predicting more interactions inflates recall without precision.
- **Linear model + pretrained embeddings:** scGPT/scFoundation gene embeddings or GEARS perturbation embeddings in the linear model match or beat the models' own decoders, but not consistently better than training-data PCA embeddings. **Pretraining on Replogle perturbation data** gave the best model; atlas pretraining ≈ random embeddings.

## 5. Opposite-direction pairs (graded Q2)

- If A downregulates and B upregulates a gene, "buffering vs synergy" is undefined, because the additive expectation partially cancels. These cases land in **"other"** and are excluded from the interaction classes.
- **Proposal:** classify by the deviation from additivity $\delta = y_{AB} - (y_A+y_B-y_c)$ and by **dominance**: A-dominant if $y_{AB}\approx y_A$, B-dominant if $\approx y_B$, neutral cancellation if ≈ additive, or novel. Evaluate with a confusion matrix / macro-F1 over classes, plus a correlation of predicted vs observed δ on held-out pairs, against an additive baseline.

## 6. Limitations

Four datasets, all cancer cell lines; original QC not re-done (some failed perturbations may remain); pseudo-bulk evaluation ignores single-cell heterogeneity; the metrics on highly expressed genes may miss specific targets.

## 7. Exam-style questions

**Q1 (2 pts).** Explain why "no change" ranks among the worst in Fig. 1a but among the best in Fig. 1c.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Fig. 1a measures expression error: double perturbations have large effects (≈ the sum of singles), and predicting control ignores them, so the error is large. Fig. 1c measures detection of deviations from additivity: most true interactions are buffering. "No change" implies an effect much smaller than additive for every pair, so it labels everything as a buffering interaction and recovers many true buffering pairs, while other models predict near-additive and miss them. **Keywords:** different targets (absolute vs deviation) (1), buffering prevalence (1).

</details>

**Q2 (1.5 pts).** What did plugging pretrained embeddings into a linear model show?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The pretrained embeddings carry some useful information (the linear model matches the models' own complex decoders), but atlas pretraining gives little benefit over random/PCA embeddings. Pretraining on related **perturbation** data (Replogle) helped most. The value is in task-relevant data, not atlas scale. **Keywords:** linear ≥ decoders (0.5), atlas ≈ random (0.5), perturbation pretraining helps (0.5).

</details>
