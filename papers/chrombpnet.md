# ChromBPNet: Bias-Factorised, Base-Resolution Models of Chromatin Accessibility

**Paper:** Pampari, A., Shcherbina, A., Kvon, E. Z. *et al.* (Kundaje lab). "ChromBPNet: bias factorized, base-resolution deep learning models of chromatin accessibility reveal cis-regulatory sequence syntax, transcription factor footprints and regulatory variants." *bioRxiv* (2024/2025). [doi:10.1101/2024.12.25.630221](https://doi.org/10.1101/2024.12.25.630221) · [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC11741299/)
**Lecture link:** L2 (working with DNA), after-lecture paper.
**Keywords:** ATAC-seq, DNase-seq, Tn5 bias, DNase bias, BPNet, dilated CNN, profile head, count head, multinomial loss, DeepLIFT, DeepSHAP, TF-MoDISco, motif, footprint, logFC, JSD, AAQ, IES, IPS, caQTL, dsQTL, bQTL

> **TL;DR.** ATAC and DNase signal mixes **TF/regulatory activity** with **enzyme sequence preference** (Tn5/DNase I bias). ChromBPNet trains a small **bias model** on background (non-peak) regions, freezes it, and trains a larger BPNet-style CNN to explain the **residual**. Removing the bias head leaves a bias-corrected model. Interpreting it gives clean TF motifs and footprints, and scoring variants with it ranks regulatory variants as well as Enformer at a fraction of the input length.

## 1. Inputs → outputs

| Component | Input | Output |
|---|---|---|
| Bias model | One-hot DNA (small receptive field ≈ 100 bp, 128 filters) | Base-resolution bias profile |
| Main (TF) model | One-hot DNA **2,114 bp** | **1,000 bp** base-resolution profile + log total counts |
| Combined | Sum of bias and TF contributions (in logit/log-count space) | Observed ATAC/DNase coverage |

## 2. Method and loss

- **Architecture:** expanded BPNet. Convolutions with growing filter numbers (64 → 512 per the paper), residual connections, large receptive field, two heads.
- **Loss** = multinomial NLL on the **profile shape** + MSE on **log total counts**:
$$
\mathcal L = -\sum_{j}\, y_j\log p_j \;+\; \lambda\,(\log \hat N - \log N)^2
$$
  ⚖️ Separating *shape* from *depth* lets the model learn footprints independently of how many reads a region has.
- **Bias factorisation (2 stages):** (1) train the bias model on **non-peak background**, where accessibility is low and signal is dominated by enzyme preference, *not* TF motifs. Freeze it and fit its scale to the data. (2) Train the TF model on peaks plus background to explain what the bias cannot.
- **Evidence the bias is gone:** uncorrected models learn Tn5 motifs in their contribution scores; after correction these disappear, and spurious "footprints" at GATA1 motifs (a negative control: GATA1 is not expressed in GM12878) vanish.

## 3. Interpretation pipeline

1. **DeepLIFT / DeepSHAP** gives per-base contribution scores (for counts and profile).
2. **TF-MoDISco** clusters high-contribution seqlets into motifs.
3. Motifs are matched to known TFs (motif databases, e.g. a TOMTOM-style comparison). Instances are scanned with a PWM scanner (MOODS).

## 4. Variant scoring

| Score | Definition | Signed? |
|---|---|---|
| **logFC** | $\log_2(\hat N_{\text{alt}}/\hat N_{\text{ref}})$ of predicted total counts | **Yes** |
| **JSD** | Jensen–Shannon divergence between normalised ref and alt profiles | No (shape change only; it can borrow the sign of logFC) |
| **AAQ** | Percentile of the stronger allele's predicted accessibility (active-allele quantile) | No |
| **IES** | logFC × JSD | Combined |
| **IPS** | logFC × JSD × AAQ | Combined |

## 5. Benchmarks and results

- **dsQTL (DNase QTL) classification, AP:** ChromBPNet-ATAC (572M reads) 0.54 with IPS; revised Enformer 0.53; ChromBPNet-DNase 0.43; gkm-SVM 0.19.
- **Read depth matters:** AP falls to about 0.29 at 5M reads.
- **bQTL (SPI1):** DNase 0.33, ATAC 0.37, revised Enformer 0.34.
- Fine-mapped red-blood-cell GWAS variants are strongly enriched among high scores (about 70× at PIP 0.4).
- ⚖️ The **Enformer comparison was "revised"**: Enformer's default scores over ±100 kb were recomputed locally (±1 kb), which *improved* Enformer. That is a fairness-positive choice.

## 6. Limitations and critique

- Bias models may not transfer across protocols or labs without checking.
- Strong dependence on sequencing depth.
- Local model (2 kb): it cannot capture distal enhancer–promoter effects.
- Contribution scores ≠ causality; TF-MoDISco motifs need TF identity matching, and paralogous TFs share motifs.
- It is a preprint (not peer-reviewed); benchmarks are partly defined by the authors.

## 7. Exam-style questions

**Q1 (2 pts).** Why train the bias model on non-peak regions, and how do you show the bias was removed?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** In background regions there is little regulatory signal, so the coverage pattern reflects the enzyme's sequence preference. A low-capacity model trained there learns bias, not TF motifs. Evidence: Tn5 motif disappears from the TF model's contributions after correction; no footprints at a non-expressed TF's motifs (GATA1 in GM12878). **Keywords:** background / non-peak (0.5), enzyme preference not TF (0.5), frozen + residual (0.5), evidence (0.5).

</details>

**Q2 (2 pts).** Define logFC and JSD for a variant. Which is signed?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** logFC = $\log_2$ ratio of predicted total counts alt/ref; signed by construction. JSD = divergence between normalised base-level profiles; ≥0, so unsigned. It captures shape changes (footprint loss) at constant total; it can be given logFC's sign. **Keywords:** both definitions (1), logFC signed (0.5), JSD gets sign from logFC / combined IES-IPS (0.5).

</details>

**Q3 (1.5 pts).** Name one weakness of the "ChromBPNet ≈ Enformer" claim.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The strongest objection is that Enformer's scores were recomputed by the authors over a local window rather than used as originally published, so the comparison depends on a scoring choice made by the people proposing the competing method, and a different window would change the ranking. Other valid objections are that the dsQTL benchmark comes from lymphoblastoid cell lines that match ChromBPNet's training cell type, that the headline result uses an unusually deep dataset of 572 million reads whereas performance falls substantially at realistic depths, that only local variants are tested so the evaluation ignores the distal effects Enformer was designed for, and that the number of benchmark sets is small. **Keywords:** specific confounder (1), which part of the claim it weakens (0.5).

</details>
