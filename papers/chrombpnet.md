# ChromBPNet: Bias-Factorised, Base-Resolution Models of Chromatin Accessibility

**Paper:** Pampari, A., Shcherbina, A., Kvon, E. Z. *et al.* (Kundaje lab). "ChromBPNet: bias factorized, base-resolution deep learning models of chromatin accessibility reveal cis-regulatory sequence syntax, transcription factor footprints and regulatory variants." *bioRxiv* (2024/2025). [doi:10.1101/2024.12.25.630221](https://doi.org/10.1101/2024.12.25.630221) · [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC11741299/)
**Lecture link:** L2 (working with DNA), after-lecture paper.
**Keywords:** ATAC-seq, DNase-seq, Tn5 bias, DNase bias, BPNet, dilated CNN, profile head, count head, multinomial loss, DeepLIFT, DeepSHAP, TF-MoDISco, motif, footprint, logFC, JSD, AAQ, IES, IPS, caQTL, dsQTL, bQTL

**2026:** [the brain enhancer caQTL cohort](papers/brain-caqtl.md).


**Recent (2025–26):** [GET](papers/get.md).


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

**Q4.** Which algorithm computes per-base contribution scores in ChromBPNet, which tool clusters them into motifs, and how are motifs linked to transcription factors?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Per-base contribution scores are computed with DeepLIFT in its DeepSHAP formulation, which attributes the model's output to each input base by comparing activations against reference sequences, giving additive and relatively low-noise attributions for both the profile and the count head. These scores are then clustered by TF-MoDISco, which extracts the high-contribution stretches of sequence known as seqlets, aligns them and groups them into a small set of non-redundant motifs with contribution-weighted logos. The resulting motifs are linked to transcription factors by comparison against curated motif databases, and individual instances in the genome are located by scanning with a position weight matrix scanner, in this paper MOODS at a p-value threshold.

**Grading keywords:** DeepLIFT/DeepSHAP for contributions (0.5); TF-MoDISco clusters seqlets into motifs (0.5); database comparison plus PWM scanning for instances (0.5).

</details>

**Q5.** On which genomic regions is the bias model trained, why does that make it learn enzyme preference rather than transcription-factor motifs, and give one piece of evidence that the corrected model is bias-free.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The bias model is trained on non-peak background regions, that is parts of the genome where no accessibility peak was called, using a deliberately small architecture with a receptive field of about one hundred base pairs. In those regions there is essentially no transcription-factor-driven accessibility, so whatever structure remains in the read distribution is attributable to the enzyme's own sequence preference, namely where Tn5 or DNase I prefers to cut, and a low-capacity model with a short receptive field can represent that local preference but cannot represent the longer-range regulatory syntax a transcription-factor model would need. As evidence that correction works, uncorrected models show the Tn5 insertion motif among their profile contribution scores whereas corrected models do not, and spurious footprints at GATA1 motifs disappear after correction in GM12878, a cell line in which GATA1 is not expressed and therefore cannot genuinely footprint.

**Grading keywords:** non-peak background regions, small receptive field (0.75); no TF-driven signal there so remaining structure is enzyme preference (0.5); Tn5 motif disappears and GATA1 negative-control footprints vanish (0.75).

</details>

**Q6.** Name a composite ChromBPNet variant score and state whether combining measures is justified.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The integrated effect score multiplies the signed log fold change of predicted total coverage by the Jensen-Shannon divergence between the allele profiles, and the integrated prioritisation score multiplies those two by the active-allele quantile, which is the percentile of the stronger allele's predicted accessibility. Combining measures is justified in principle because the three capture different and complementary aspects of a variant: how much total accessibility changes, how much the shape of the footprint changes at constant total, and whether the region is accessible enough for either change to matter, so a variant must score on all three to be a convincing candidate. It is problematic in practice because a product is sensitive to the scaling of each factor and has no probabilistic interpretation, a single near-zero factor silently vetoes the score, and the particular combination was chosen by the authors on the same benchmarks on which it is reported, so its advantage over the individual scores should be read as a tuned result rather than a principled one.

**Grading keywords:** IES as logFC times JSD, IPS adding the active-allele quantile (0.75); complementary aspects, all three required (0.5); product has no calibration, is scale-sensitive and was chosen on the same benchmark (0.5).

</details>

**Q7.** ChromBPNet's headline dsQTL result uses 572 million reads and performance falls to an average precision of about 0.29 at 5 million reads. What does this imply for using the model?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** It implies that the published performance describes an unusually favourable data regime rather than typical practice, since a great many ATAC-seq experiments, particularly from primary tissue or from pseudobulked single-cell data, fall far closer to five million reads than to five hundred and seventy-two million. Because the model learns base-resolution profile shape, it needs enough reads per position to constrain that shape, and at low depth the footprints that carry the variant signal are simply not measured, so both the learned motifs and the variant scores degrade. Practically this means read depth should be reported alongside any ChromBPNet result, that a depth-matched comparison is necessary when comparing to other methods, and that for shallow datasets the model should either be trained on pooled data across replicates or samples, or the analysis should be restricted to total-coverage changes rather than profile-shape changes, which require less depth.

**Grading keywords:** published regime is atypical, most experiments are far shallower (0.75); shape learning requires reads per position, footprints unmeasured at low depth (0.5); report depth, depth-matched comparison, pool data or restrict to count-based scores (0.5).

</details>

**Q8.** Explain why the authors recomputed Enformer's variant scores over a 2 kb window and whether this strengthens or weakens the comparison.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Enformer's standard variant score aggregates predicted changes over its full receptive field of roughly one hundred kilobases, which is appropriate for a question about gene expression but is mismatched to a benchmark of local chromatin-accessibility QTLs, where the relevant signal is confined to the immediate neighbourhood of the variant and summing over a huge window dilutes it with noise. Recomputing Enformer's scores over about two kilobases around the variant therefore asks the fairer question of what Enformer predicts about local accessibility, and it raised Enformer's performance substantially, bringing it close to ChromBPNet. This strengthens rather than weakens the comparison, because the authors improved their competitor rather than using its least favourable configuration, which is the opposite of the usual benchmarking failure; the residual concern is only that the window size was itself chosen by the authors, so the fairest presentation would show performance as a function of window size for both methods.

**Grading keywords:** default aggregation over 100 kb mismatched to a local task, dilution by noise (0.75); recomputation over 2 kb improved Enformer substantially (0.5); strengthens the comparison because the competitor was improved, with the residual caveat about window choice (0.75).

</details>

**Q9.** Design an experiment to test whether ChromBPNet's bias model transfers between protocols.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** I would obtain accessibility data for the same cell type generated under several protocol variants, for example ATAC-seq with different Tn5 lots or transposition conditions, Omni-ATAC, and DNase-seq, and fit a separate bias model on the non-peak background of each. I would then compare the bias models directly, by correlating their predicted cleavage profiles on identical held-out background sequence and by comparing the motifs recovered from their contribution scores, which quantifies how much the enzyme preference itself differs. The functional test is to train the main model on one protocol while substituting a bias model fitted on another, and to check whether the known artefacts reappear: whether the Tn5 or DNase insertion motif resurfaces in the profile contributions, whether spurious footprints appear at motifs of factors not expressed in the cell type, and how variant-score performance on a QTL benchmark changes relative to using the matched bias model. A clean conclusion requires the comparison to be depth-matched and repeated across seeds, since both motif recovery and variant ranking vary with those factors.

**Grading keywords:** same cell type across protocol variants, bias model fitted per protocol (0.75); direct comparison of predicted cleavage and recovered motifs (0.5); swap test with negative-control footprints and QTL performance as read-outs (0.75); depth matching and seeds (0.25).

</details>
