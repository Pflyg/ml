# Borzoi: Predicting RNA-seq Coverage from DNA Sequence

**Paper:** Linder, J., Srivastava, D., Yuan, H., Agarwal, V. & Kelley, D. R. "Predicting RNA-seq coverage from DNA sequence as a unifying model of gene regulation." *Nature Genetics* 57, 949–961 (2025). [doi:10.1038/s41588-024-02053-6](https://doi.org/10.1038/s41588-024-02053-6)
**Lecture link:** L4, after-lecture paper. Predecessor of AlphaGenome; base model for *scooby*.
**Keywords:** RNA-seq coverage, 524 kb, 32 bp, U-Net, transformer at 128 bp, squashed scale, Poisson + multinomial loss, splicing, polyadenylation, eQTL, sQTL, paQTL, gradient saliency, in silico mutagenesis, ISM, ensemble

**Recent (2025–26):** [Decima](papers/decima.md) — Borzoi re-pointed at single-cell contexts.


**See also:** [the ABC model and CRISPRi screens](papers/abc-crispri.md) — the interventional benchmark Borzoi and its successors are scored against.


> **TL;DR.** Borzoi extends Enformer to predict **full RNA-seq coverage** (plus CAGE, DNase, ChIP, ATAC) from **524 kb** of DNA at **32 bp** resolution. Attention runs at 128 bp; **U-Net upsampling** with skip connections reaches 32 bp. Because RNA-seq integrates transcription, splicing, polyadenylation and stability, one model can score variants on all these layers.

> **🧭 EXAM USE.** Borzoi's improvement over Enformer is **four simultaneous changes**: RNA-seq coverage instead of CAGE, 524 kb instead of 196 kb, 32 bp instead of 128 bp, and a **shape + count** loss instead of a single Poisson term. The one to be able to derive is *how* 32 bp was afforded — attention stays at 128 bp and **U-Net upsampling** recovers the resolution, because 16,384 tokens is unaffordable.

---

## 0. The paper section by section

| Paper section | What it does | Covered in |
|---|---|---|
| **Abstract / Introduction** | CAGE reports only transcription start site activity, so a model trained on it cannot speak to splicing, polyadenylation or transcript abundance; RNA-seq coverage integrates all of them, but is harder to predict — it spans whole gene bodies and has enormous dynamic range | §1 |
| **Results 1 — the model** | Conv tower → transformer at 128 bp → two U-Net upsampling stages to 32 bp, over 524 kb; ~866 human and 279 mouse RNA-seq tracks, 89 GTEx tracks, plus Enformer-style CAGE/DNase/ChIP/ATAC | §2 |
| **Results 2 — the squashed scale and the loss** | Coverage$^{3/4}$ with an extra square root above 384 to tame the dynamic range; Poisson on summed coverage plus multinomial on shape, shape weighted 5× | §1–§2 |
| **Results 3 — track prediction** | Accuracy against Enformer on overlapping assays; better on CAGE, worse on average DNase Pearson r | §4 |
| **Results 4 — variant effects across layers** | eQTL, sQTL and paQTL scored from one model, with modality-specific scorers | §3–§4 |
| **Results 5 — enhancer–gene linking** | Up to 262 kb, which the longer context is what makes possible | §4 |
| **Results 6 — attribution** | Gradient × input versus in silico mutagenesis, and why the cheap one is noisier | §5 |
| **Discussion** | RNA-seq coverage as a *unifying* read-out of gene regulation — the paper's title claim | §1 |

**How the Results work as an argument.** The title says "a unifying model of gene regulation", and the Results are arranged to earn that word: (1) RNA-seq is a harder target than CAGE but it is the one that *contains* several regulatory layers at once; (2) the architecture makes it predictable at a resolution where exon boundaries are visible; (3) therefore one model scores eQTLs, sQTLs and paQTLs — which is the unification, and is the thing Enformer structurally could not do, since CAGE contains no splicing information whatever. The honest counterpoint is that unification was not free: DNase prediction got slightly worse, which is the generalist's usual signature.

---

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

**Q3.** Why is predicting RNA-seq coverage harder than predicting CAGE or accessibility, and what extra information does it give?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** RNA-seq coverage is harder because it is the combined output of several distinct regulatory processes rather than of one: the coverage profile along a gene reflects transcription initiation, splicing, which creates sharp exon-to-intron transitions, termination and polyadenylation, which determine where coverage ends, and RNA stability, which scales the whole profile; it also spans entire gene bodies of tens to hundreds of kilobases, so the model needs both long context and fine resolution, and it has an enormous dynamic range between highly and weakly expressed genes. The compensating benefit is that a single model trained on this one read-out can answer questions about all of those processes, so variants can be scored for their effect on expression level, on splice-site usage through exon-to-intron coverage ratios, and on three-prime end choice through coverage ratios across cleavage sites, whereas CAGE reports only transcription initiation at the five-prime end and accessibility reports only which elements are open.

**Grading keywords:** integrates initiation, splicing, termination/polyA and stability (0.75); long gene bodies plus fine resolution plus huge dynamic range (0.5); one read-out yields expression, splicing and polyadenylation scores, unlike CAGE (0.75).

</details>

**Q4.** On which tasks does Borzoi beat Enformer and where does it lag?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Borzoi is better at expression quantitative trait locus classification, with a mean area under the receiver operating characteristic curve of 0.794 against Enformer's 0.747, and at predicting eQTL effect sizes, with a correlation of 0.334 against 0.227; it also links distal enhancers to genes at distances up to two hundred and sixty-two kilobases and is more accurate for CAGE. It lags Enformer in average Pearson correlation for DNase accessibility, and on the other assays that both models cover the two are roughly comparable. The pattern is consistent with the design: Borzoi's longer window and finer bins plus its RNA-seq training help most where transcript-level and distal information matter, while for a purely local chromatin read-out such as DNase the additional context brings nothing and the reallocation of capacity costs a little accuracy.

**Grading keywords:** better on eQTL classification and effect size with the numbers (0.75); better distal enhancer linking and CAGE (0.5); worse on DNase average Pearson, similar elsewhere, with the explanation (0.75).

</details>

**Q5.** Explain the squashed scale transformation and why it is needed.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** RNA-seq coverage spans an enormous dynamic range, because a handful of extremely highly expressed genes produce bin values orders of magnitude above the rest, so an untransformed loss would be dominated almost entirely by those few loci and the model would learn little about the vast majority of genes. Borzoi therefore raises each bin value to the power of three quarters, which compresses large values while leaving small ones nearly unchanged, and applies an additional square-root transformation to values still above three hundred and eighty-four, further compressing the extreme tail. The effect is that the contribution of each locus to the loss becomes comparable, so the model is trained to get the shape and level right across the expression range rather than only at the top, at the cost that predictions must be back-transformed for interpretation and that errors on very highly expressed genes are under-penalised relative to their biological magnitude.

**Grading keywords:** huge dynamic range would let few loci dominate the loss (0.75); power of three quarters plus extra square root above 384 (0.5); comparable contributions across loci, with the back-transformation caveat (0.5).

</details>

**Q6.** Borzoi trains an ensemble of four replicates for a small gain. When is ensembling worth it?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The reported gain is modest, raising bin-level correlation from 0.74 to 0.75 and gene-level correlation from 0.86 to 0.87, so for predicting tracks the ensemble is barely worth four times the training cost. It becomes worthwhile when the quantity of interest is a small difference between two nearly identical inputs, as in variant-effect prediction, because there the independent noise of a single model is a large fraction of the signal and averaging several models reduces that noise roughly in proportion to the number of replicates, which is exactly the reasoning behind AlphaGenome's decision to distil an ensemble of teachers into a single student. Ensembling is also valuable when an estimate of uncertainty is needed, since the disagreement between replicates provides an epistemic uncertainty, as UniversalEPI uses to decide which differential interactions are statistically supported.

**Grading keywords:** small gain on tracks, poor value for the compute (0.5); valuable for small differences such as variant effects, noise averaging (0.75); also for uncertainty estimation, with AlphaGenome and UniversalEPI as examples (0.75).

</details>

**Q7.** Why can attention not be run at 32 bp resolution, with the numbers?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Self-attention compares every pair of tokens, so its memory and compute cost grow with the square of the sequence length. At thirty-two base pair resolution a five hundred and twenty-four thousand base pair input becomes sixteen thousand three hundred and eighty-four tokens, giving on the order of two hundred and seventy million token pairs for every attention head in every layer, which exceeds the memory of current accelerators once activations for the backward pass are included. Borzoi therefore runs attention at one hundred and twenty-eight base pair resolution, where the sequence is four thousand and ninety-six tokens and the number of pairs is sixteen times smaller, and recovers thirty-two base pair resolution afterwards with two U-net upsampling stages whose skip connections reinject the higher-resolution features from the convolutional encoder.

**Grading keywords:** quadratic cost of attention (0.5); 16,384 tokens and about 2.7 times ten to the eighth pairs, exceeding memory (0.75); attention at 128 bp with 4,096 tokens, U-net upsampling with skips (0.75).

</details>

**Q8.** How do gradient-based attributions compare with in silico mutagenesis in Borzoi, and what explains disagreements?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Gradient times input requires a single backward pass per output and is therefore cheap enough to apply across a five hundred kilobase window, but it is noisier because it is a local linear approximation evaluated off the one-hot simplex, that is at non-physical inputs that are infinitesimal perturbations of a discrete encoding. In silico mutagenesis instead substitutes each base and re-predicts, so it measures an actual discrete change and gives better-calibrated attributions across outputs, but its cost scales with sequence length times the number of alternatives and is prohibitive for long sequences. Disagreements arise where the model's response is non-linear: redundant or buffered motifs show a small mutagenesis effect, because removing one copy changes little, while still receiving a non-zero gradient, and saturated responses likewise flatten the measured effect without flattening the gradient; the authors found that shuffling whole windows rather than single bases worked better for three-prime untranslated regions precisely because of such buffering.

**Grading keywords:** one backward pass versus re-prediction per substitution, cost contrast (0.5); gradients are local and off-simplex, hence noisier (0.5); redundancy, buffering and saturation explain disagreement, window shuffling for 3' UTRs (0.75).

</details>

**Q9.** Borzoi reports that most tissue-specific alternative splicing is not captured. Diagnose why and propose a fix.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Several factors conspire. The model predicts coverage in thirty-two base pair bins, whereas a splice site is a single position, so the sharp exon-to-intron transition that encodes splicing is represented only as a step between bins and small shifts in inclusion produce changes below the resolution of the representation. The loss is dominated by overall coverage level rather than by the relatively small differences in exon inclusion between tissues, so the model minimises error by predicting something close to the average RNA-seq shape across tissues, which is what the authors observed. Tissue-specific splicing is additionally driven by the concentrations of trans-acting splicing factors, which sequence alone does not determine, and read biases such as three-prime and GC bias introduce artefacts that the authors note caused false positives in splice-site analyses. A reasonable fix is to add an explicit splicing head trained on measured inclusion levels with a loss defined on inclusion ratios rather than on coverage, to supply a cell-state conditioning input as scooby does so that trans factor availability can be represented, and to evaluate specifically on tissue-differential exons rather than on average coverage so that the metric rewards what is being claimed.

**Grading keywords:** 32 bp bins blur a single-nucleotide event (0.75); coverage-dominated loss drives predictions toward the average shape (0.75); trans factor concentrations not determined by sequence, plus read biases (0.5); splicing head on inclusion ratios, cell-state conditioning, differential-exon evaluation (0.5).

</details>

## 6. What Borzoi improved, and what improved on Borzoi

**Over [Enformer](papers/enformer.md):**

| | Enformer (2021) | Borzoi (2024) | Why it mattered |
|---|---|---|---|
| Target | CAGE (5′ cap only) | **RNA-seq coverage** | CAGE reports initiation; RNA-seq additionally reports exon usage, splice sites, 3′ ends and abundance, so sQTLs and paQTLs become scorable at all |
| Context | 196,608 bp | **524,288 bp** | Whole gene bodies fit in the window; enhancer–gene linking out to 262 kb |
| Resolution | 128 bp | **32 bp** | Exon boundaries become visible, which is what splicing read-outs require |
| Loss | Poisson | **Poisson (total) + multinomial (shape), shape ×5** | A single term lets a few large peaks dominate; separating shape from total rewards getting the *distribution* of signal right |

**What has since improved on Borzoi:**

| Model | The change |
|---|---|
| [**AlphaGenome**](papers/alphagenome.md) (2025) | 1 Mb context, 1 bp resolution, 11 modalities including contact maps and splice junctions, plus distillation of an ensemble into one student trained on mutated sequences |
| [**Cerberus**](papers/cerberus.md) (2026) | Same lab: replaces Borzoi's transformer with **bidirectional state-space (Hydra/Mamba-2)** blocks, established by a controlled one-component swap; 786 kb, eight-model ensemble; **more accurate and cheaper** (eQTL AUPRC 0.692 vs 0.668; effect-size Spearman 0.379 vs 0.321) — but an independent CRISPRi benchmark finds it does **not** beat Borzoi on distal enhancer effects |
| [**scooby**](papers/scooby.md) / [**Scooby-2**](papers/scooby2.md) | Attaches a cell-specific decoder for **single-cell** tracks, first to Borzoi, then to AlphaGenome |
| [**AlphaGenome 2**](papers/alphagenome2.md) (2026) | Makes the model **conditional on cell state**, so it resolves related cell types and generalises to unseen ones |

See [the lineage page](papers/seq2func-lineage.md) for the full genealogy and the four axes along which this field has moved.

