# Borzoi: Predicting RNA-seq Coverage from DNA Sequence

**Paper:** Linder, J., Srivastava, D., Yuan, H., Agarwal, V. & Kelley, D. R. "Predicting RNA-seq coverage from DNA sequence as a unifying model of gene regulation." *Nature Genetics* 57, 949–961 (2025). [doi:10.1038/s41588-024-02053-6](https://doi.org/10.1038/s41588-024-02053-6)
**Lecture link:** L4, after-lecture paper. Predecessor of AlphaGenome; base model for *scooby*.
**Keywords:** RNA-seq coverage, 524 kb, 32 bp, U-Net, transformer at 128 bp, squashed scale, Poisson + multinomial loss, splicing, polyadenylation, eQTL, sQTL, paQTL, gradient saliency, in silico mutagenesis, ISM, ensemble

> **TL;DR.** Borzoi extends Enformer to predict **full RNA-seq coverage** (plus CAGE, DNase, ChIP, ATAC) from **524 kb** of DNA at **32 bp** resolution. Attention runs at 128 bp; **U-Net upsampling** with skip connections reaches 32 bp. Because RNA-seq integrates transcription, splicing, polyadenylation and stability, one model can score variants on all these layers.

## 1. Why RNA-seq is hard, and what it adds

- RNA-seq coverage spans whole genes (introns/exons, 10–100s of kb). It mixes **transcription initiation, splicing, termination/polyA and RNA stability**, and has a huge dynamic range plus 3′/GC biases.
- CAGE measures only the 5′ cap (TSS activity). RNA-seq additionally informs **exon usage, splice sites, 3′ ends and gene-level abundance**.
- Borzoi's fixes: long window (covers gene bodies), 32 bp bins (exon boundaries), a **squashed scale** (coverage$^{3/4}$, extra √ above 384) to tame the dynamic range, and a loss that separates total and shape.

## 2. Inputs → outputs

| | Content |
|---|---|
| Input | One-hot DNA **524,288 bp** × 4 |
| Trunk | Conv tower → 128 bp → **8 transformer blocks** → **2 U-Net upsampling stages** with skip connections → 32 bp |
| Output | Central **6,144 bins × 32 bp = 196,608 bp**; ≈866 human / 279 mouse ENCODE RNA-seq, 89 GTEx tracks, plus Enformer-style CAGE/DNase/ChIP/ATAC |
| Loss | Poisson on summed coverage + multinomial on shape (shape weighted 5×) |

🧮 **Why not attention at 32 bp?** 524,288/32 = 16,384 tokens, so $16{,}384^2\approx2.7\times10^8$ pairs per head per layer. That exceeds GPU memory, so attention stays at 128 bp (4,096 tokens) and U-Net upsampling recovers 32 bp.

## 3. Variant scores

| Layer | Score |
|---|---|
| Expression | log fold change of summed exon coverage (logSUM / logSED), or L2 of log-coverage differences |
| Polyadenylation | Max change in coverage ratio across 3′ cleavage sites |
| Splicing | Change in exon/intron coverage ratio; max change in relative coverage across bins |

## 4. Results vs Enformer

| Better | Worse | Similar |
|---|---|---|
| eQTL classification (mean AUROC 0.794 vs 0.747), eQTL effect-size correlation (0.334 vs 0.227), enhancer–gene linking up to 262 kb, CAGE accuracy | DNase average Pearson r | Other overlapping assays |

An ensemble of 4 replicates gave small gains (bin-level r 0.74 → 0.75; gene-level r 0.86 → 0.87).

## 5. Attribution: gradients vs ISM

- **Gradient × input:** one backward pass per output, so it is cheap for long sequences. It is noisier because it evaluates off the one-hot simplex (non-physical inputs).
- **ISM:** mutate each base and re-predict. It is better calibrated, but very expensive at 524 kb.
- **Disagreements** come from saturation/buffering (redundant motifs: mutating one changes little, but the gradient is high), non-linearity and gradient noise. *Window-shuffled* ISM worked better for 3′UTR elements.

## 6. Limitations

- Most **tissue-specific alternative splicing** is not captured (it predicts average shape).
- No mRNA half-life elements were recovered.
- RNA-seq read biases (3′, GC) create false splice-site signals.
- Indels excluded from QTL analysis; still 32 bp, not 1 bp.

## 7. Exam-style questions

**Q1 (2 pts).** Explain the architecture choice that allows a long receptive field *and* 32 bp output.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Downsample with convolutions to 128 bp, run transformers there (4,096 tokens, feasible), then a U-Net decoder upsamples to 32 bp with skip connections that reinject high-resolution encoder features. Attention at 32 bp would be 16,384 tokens, quadratically too much memory. **Keywords:** attention at coarse level (0.5), U-Net upsampling + skips (0.5), quadratic memory argument with numbers (1).

</details>

**Q2 (1.5 pts).** Why might gradient attributions and ISM disagree?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Gradients are local linear approximations, evaluated off-simplex. ISM measures actual discrete changes. Redundant/buffered motifs show low ISM but non-zero gradients; non-linear saturation; gradient noise. **Keywords:** linear approximation (0.5), off-simplex (0.5), redundancy/saturation (0.5).

</details>
