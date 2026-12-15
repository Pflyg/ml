# ASAP: High-Resolution Chromatin Accessibility Prediction with ConvNeXt V2

**Paper:** Boeva lab, ETH Zürich (corresponding authors E. Krymova and V. Boeva). "Early feature extraction drives model performance in high-resolution chromatin accessibility prediction." *Genome Research* 36(3), 619 (2026). [Article](https://genome.cshlp.org/content/36/3/619) · Package: `atac-asap` (**ASAP**: Allele-Specific ATAC-seq Prediction).
**Lecture link:** L2–L4 (accessibility); compare [ChromBPNet](papers/chrombpnet.md), [BPNet](papers/bpnet.md).
**Keywords:** ATAC-seq, 4 bp resolution, ConvNeXt V2, feature extractor, CNN, LSTM, dilated CNN, transformer, systematic evaluation, signal shape, robustness, allele-specific accessibility, SNV effect, cancer

> **TL;DR.** The authors systematically compare architectures (CNNs, LSTMs, dilated CNNs, transformers) for predicting **ATAC-seq at 4 bp resolution** from DNA sequence. Their key finding: **early feature extraction, not the downstream architecture, mainly determines accuracy.** Adding **ConvNeXt V2 blocks** (from computer vision) as the first feature extractor improves every architecture. A ConvNeXt-based dilated CNN is the most robust and best preserves **signal shape**. The ASAP package also predicts the effects of SNVs on accessibility (allele-specific prediction), with cancer applications.

## Key points

- **Task:** cell-type-specific ATAC signal at 4 bp (between base-resolution ChromBPNet and binned 32–128 bp models).
- **Controlled comparison:** swapping only the feature extractor or only the backbone isolates which component matters, a model-design "ablation" across families.
- **ConvNeXt V2 block:** depthwise convolution with a large kernel, LayerNorm, an inverted-bottleneck MLP and global response normalisation (GRN). It is a richer local feature extractor than a single wide convolution.
- **Evaluation:** correlation of predicted vs observed signal, shape preservation, and robustness (e.g. to perturbations), on peak and whole-genome sets with chromosome hold-outs.
- ⚖️ Takeaway for exams: architecture claims ("transformers are better") can be confounded by differences in the input stem. Fair comparisons should hold the feature extractor fixed.

## Exam-style question

**Q1 (1.5 pts).** What experimental design shows that "early feature extraction drives performance", and why does this matter for benchmark fairness?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The authors trained several model families, namely CNNs, LSTMs, dilated CNNs and transformers, with and without ConvNeXt V2 blocks as the first feature-extraction stage, keeping the rest of each architecture comparable. Adding the stronger early feature extractor consistently improved all families and made their performance more similar, which shows that the input stem explains more of the variation than the choice of downstream backbone. This matters for fairness because published comparisons often change the input stem and the backbone at the same time, so a reported advantage of a new architecture may really be an advantage of its feature extractor.

**Grading keywords:** factorial swap of extractor vs backbone (0.75); fairness: confounded comparisons (0.75).

</details>
