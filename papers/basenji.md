# Basenji: Sequential Regulatory Activity Predictions Across Chromosomes

**Paper:** Kelley, D. R. *et al.* "Sequential regulatory activity prediction across chromosomes with convolutional neural networks." *Genome Research* 28, 739–750 (2018). [doi:10.1101/gr.227819.117](https://doi.org/10.1101/gr.227819.117) · Follow-up **Basenji2**: Kelley, *PLoS Comput Biol* (2020), human + mouse multi-task.
**Lecture link:** L4 (chromatin), paper presentation 1.
**Keywords:** dilated convolutions, receptive field, CAGE, DNase, ChIP-seq, 128 bp bins, Poisson loss, multi-task, SAD score, eQTL, GTEx, sequence-to-function

> **TL;DR.** Basenji predicts thousands of genome-wide coverage tracks (DNase, histone ChIP, CAGE) from about 131 kb of one-hot DNA at 128 bp resolution. Standard convolutions plus pooling are followed by **dilated convolutions**, which expand the receptive field to tens of kb. Variant effects are scored as differences in predicted coverage (SAD), linking sequence to eQTLs. It is the direct ancestor of Enformer, Borzoi and AlphaGenome.

## 1. Inputs → outputs

| | Content |
|---|---|
| Input | One-hot DNA, ≈131 kb ($2^{17}$ bp) × 4 |
| Output | 128 bp bins × ≈4,000+ human tracks (ENCODE, Roadmap, FANTOM5 CAGE); Basenji2 adds mouse tracks with a shared trunk |
| Receptive field | ≈32–40 kb per output bin (dilations double each layer) |

## 2. Method

- Conv + max-pool blocks reduce 1 bp → 128 bp.
- **Dilated residual convolutions** with dilation rates $1,2,4,\dots$: the receptive field grows **exponentially with depth** while parameters grow linearly.
- Linear + softplus head per track.
- **Loss:** Poisson NLL on binned counts: $\mathcal L=\sum (\hat y - y\log\hat y)$.
- **Data split:** held-out genomic regions (contiguous blocks or chromosomes) to avoid overlap leakage.

⚖️ **Model-choice trade-off:** dilated CNNs are cheap and keep translation equivariance. But each bin sees ≈40 kb at most; enhancers 50–100 kb away are invisible, which motivated Enformer's attention.

## 3. Variant scoring and evaluation

- **SAD (SNP activity difference):** sum over bins of predicted (alt − ref) coverage per track. Signed; used as features for eQTL prioritisation.
- **Track prediction:** Pearson r between predicted and observed coverage on held-out sequences (CAGE is hardest, DNase easiest).
- **Variant tasks:** GTEx eQTL enrichment / classification (causal vs matched controls).
- **Results:** good accuracy for accessibility; CAGE gene-level correlation is moderate and limited by distal regulation. Basenji2's multi-species training improved human predictions.

## 4. Limitations

- Limited receptive field (distal enhancers missed).
- Bin-level (128 bp) resolution: no splicing, no footprints.
- Observational training only, so eQTL predictions are correlative.
- CAGE ≠ full transcript abundance (RNA-seq added later in Borzoi).

## 5. Exam-style questions

**Q1 (1.5 pts).** Why do dilated convolutions help, and what is their limit?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Dilated convolutions space out the positions that each kernel reads, so stacking layers with doubling dilation rates makes the receptive field grow exponentially with depth while the number of parameters grows only linearly, and unlike repeated pooling this does not reduce the output resolution. Their limit is that the receptive field is still finite, roughly forty kilobases in Basenji, and that the interactions they encode are fixed by the architecture rather than by the input, so every position combines information from its neighbours in the same way. Self-attention, as used in Enformer, instead computes interaction weights from the content of the sequence itself, which is what allows a specific enhancer to act on a specific distant promoter. **Keywords:** exponential receptive field (0.5), cheap / resolution preserved (0.5), limit (0.5).

</details>

**Q2 (1 pt).** Why use a Poisson loss rather than MSE?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The targets are read counts (non-negative, variance ∝ mean). Poisson NLL matches that noise model and doesn't over-penalise errors on high-coverage bins the way MSE does. **Keywords:** counts (0.5), mean–variance relationship (0.5).

</details>
