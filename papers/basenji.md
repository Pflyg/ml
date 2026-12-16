# Basenji: Sequential Regulatory Activity Predictions Across Chromosomes

**Paper:** Kelley, D. R., Reshef, Y. A., Bileschi, M., Belanger, D., McLean, C. Y. & Snoek, J. "Sequential regulatory activity prediction across chromosomes with convolutional neural networks." *Genome Research* 28, 739–750 (2018). [doi:10.1101/gr.227819.117](https://doi.org/10.1101/gr.227819.117) · Follow-up **Basenji2**: Kelley, *PLoS Comput Biol* (2020), human + mouse multi-task.
**Lecture link:** L4 (chromatin), paper presentation 1. The direct ancestor of [Enformer](papers/enformer.md), [Borzoi](papers/borzoi.md) and [AlphaGenome](papers/alphagenome.md); trunk reused by [Akita](papers/akita.md). Criticised by [Karollus](papers/karollus-enhancers.md).
**Keywords:** dilated convolutions, exponential receptive field, residual blocks, CAGE, DNase, histone ChIP-seq, 128 bp bins, Poisson loss, softplus, multi-task, SAD score, SNP activity difference, eQTL, GTEx, sequence-to-function, chromosome hold-out, multi-species training

> **🧭 EXAM USE.** Basenji is where the modern sequence-to-function recipe starts. The four things to be able to write down: **dilated convolutions** (and why), the **Poisson loss** (and why not MSE), the **SAD score**, and the **receptive-field limit** that motivated Enformer.

---

## 1. Inputs → outputs

| | Content |
|---|---|
| **Input** | One-hot DNA, ≈ **131 kb** ($2^{17}$ bp) × 4 |
| **Output** | **128 bp bins** × ≈ **4,000+** human tracks (ENCODE, Roadmap, FANTOM5 CAGE); Basenji2 adds mouse tracks on a shared trunk |
| **Receptive field** | ≈ **32–40 kb** per output bin |
| **Target** | Binned read coverage (counts) |

🧮 **Why 128 bp bins rather than base resolution.** The output is a coverage track over 131 kb; at base resolution that is $1.3\times10^5$ values per track times 4,000 tracks, which is both infeasible and mostly noise, since the read count attributable to any individual base is tiny. Binning at 128 bp aggregates counts so each target is better determined, and matches the resolution at which the assays themselves are informative — a DNase peak is hundreds of base pairs wide. The cost is that footprints (6–20 bp) and splice sites are below resolution, which is exactly what ChromBPNet and SpliceAI need base resolution for.

## 2. Architecture

1. **Convolution + max-pool blocks** reduce the sequence from 1 bp to 128 bp per position.
2. **Dilated residual convolutions** with dilation rates $1, 2, 4, 8, \ldots$
3. **Linear head per track with softplus**, which keeps the predicted rate non-negative — required because the target is a count.

### Dilated convolutions, precisely

A dilated convolution spaces out the positions each kernel reads: with dilation $d$, taps are $d$ apart. Stacking layers with doubling dilation makes the receptive field grow **exponentially with depth** while parameters grow only **linearly**, and — unlike repeated pooling — **without reducing output resolution**.

⚖️ **The trade-off and its limit.** Dilated CNNs are cheap, translation-equivariant and resolution-preserving. But the interaction pattern is **fixed by the architecture**: every position combines information from its neighbours in the same way, whatever the sequence says. An enhancer acting on a specific promoter 80 kb away requires a *content-dependent*, long-range interaction, which is precisely what self-attention provides — hence Enformer. And Basenji's receptive field is finite at ~40 kb, so enhancers 50–100 kb away are invisible in principle, not merely in practice.

## 3. Loss

$$
\mathcal{L} \;=\; \sum_{\text{bins, tracks}} \left(\hat{y} - y\log\hat{y}\right)
$$

the Poisson negative log-likelihood (up to a constant).

⚖️ **Why Poisson rather than MSE.** The targets are read counts, which are non-negative and whose variance grows with the mean — a bin with mean 1,000 reads naturally fluctuates by ~30, one with mean 10 by ~3. Squared error assumes constant variance, so it would treat a deviation of 30 as equally serious in both bins, and the loss would be dominated almost entirely by a few very high-coverage bins (promoters, ribosomal loci), with the rest of the genome contributing nothing. Poisson weights each bin by its own expected variance, which is what makes the model learn across the whole dynamic range. (Borzoi later combines a multinomial shape term with a count term for the same reason, separating *where* the signal is from *how much* there is.)

## 4. Data splits

Held-out **contiguous genomic blocks or whole chromosomes**, not random windows.

⚖️ **Why this matters.** Adjacent windows overlap, so a random split would place near-identical sequences in train and test and the reported performance would be inflated — the "dependent examples" pitfall from the [ML pitfalls](papers/ml-pitfalls.md) review. Chromosome hold-out reduces but does not eliminate the problem, since paralogues, segmental duplications and repeat families recur across chromosomes.

## 5. Variant scoring and evaluation

**SAD (SNP activity difference):** predict coverage for the reference and alternative sequences and sum the difference over bins, per track:
$$
\mathrm{SAD}_t \;=\; \sum_{\text{bins}} \left(\hat{y}^{\text{alt}}_{t} - \hat{y}^{\text{ref}}_{t}\right)
$$
It is **signed**, so it distinguishes gain from loss of activity, and it is used as a feature for eQTL prioritisation.

| Evaluation | Result |
|---|---|
| Track prediction (Pearson r on held-out sequence) | Good for accessibility; **CAGE is hardest** |
| Gene-level CAGE correlation | Moderate, limited by distal regulation |
| GTEx eQTL classification (causal vs matched controls) | SAD features are informative |
| Basenji2 multi-species | Training on human + mouse with a shared trunk **improved human predictions** — the data augmentation of evolution |

## 6. Limitations

- **Receptive field ~40 kb**: distal enhancers missed (quantified later by Karollus *et al.*, who showed even larger models under-use their nominal context).
- **128 bp bins**: no footprints, no splicing.
- Observational training only, so eQTL predictions are **correlative**; linkage disequilibrium is not resolved.
- **CAGE is not transcript abundance** — Borzoi later adds RNA-seq coverage.
- Trained on the reference genome, so predictions for personal genomes extrapolate.
- Multi-task across thousands of tracks means a single reported correlation hides enormous per-track variation; performance must be reported per assay type.

## 7. Exam-style questions

**Q1.** Why do dilated convolutions help, and what is their limit?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** A dilated convolution spaces out the positions that each kernel reads, so stacking layers with doubling dilation rates makes the receptive field grow exponentially with depth while the number of parameters grows only linearly, and unlike repeated pooling it achieves this without reducing the resolution of the output, which matters because the output is itself a track over positions. Their limit is twofold. The receptive field remains finite, roughly forty kilobases in Basenji, so enhancers acting from fifty to a hundred kilobases away are outside it in principle rather than merely in practice. And the interaction pattern is fixed by the architecture, since every position combines information from its neighbours in the same way regardless of what the sequence contains, whereas an enhancer acting on one particular distant promoter requires a content-dependent long-range interaction; self-attention computes interaction weights from the sequence itself, which is precisely why Enformer replaced the upper dilated layers with a transformer.

**Grading keywords:** dilation spaces kernel taps, giving exponential receptive field for linear parameters (0.5); resolution preserved unlike pooling (0.5); finite receptive field of ~40 kb excludes distal enhancers (0.5); fixed, content-independent interaction pattern, motivating attention (0.5).

</details>

**Q2.** Why a Poisson loss rather than mean squared error?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The targets are read counts, which are non-negative and whose variance grows with the mean, so a bin whose expected coverage is a thousand reads fluctuates by around thirty purely from sampling while a bin expecting ten fluctuates by around three. Squared error assumes a constant variance, so it would treat an absolute deviation of thirty as equally serious in both cases and would consequently be dominated almost entirely by a small number of very high-coverage bins such as active promoters, with the remainder of the genome contributing almost nothing to the gradient. The Poisson negative log-likelihood instead weights each bin according to its own expected variance, which is the correct noise model for counts and allows the model to learn across the whole dynamic range; the softplus output activation accompanies it to guarantee that the predicted rate is positive, as a Poisson rate must be. The same reasoning explains why later models such as Borzoi separate a multinomial term describing the shape of the signal from a count term describing its total.

**Grading keywords:** counts are non-negative with variance growing with the mean, with the worked magnitudes (0.75); MSE assumes constant variance, so high-coverage bins dominate the gradient (0.75); Poisson weights by expected variance, softplus keeps the rate positive (0.5); link to Borzoi's shape-plus-count decomposition (0.25).

</details>

**Q3.** Define the SAD score and say what it can and cannot establish.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The SNP activity difference is computed by predicting the coverage track for the reference sequence and for the sequence carrying the alternative allele and summing the difference over output bins, separately for each track, which yields a signed quantity per assay indicating whether the variant is predicted to increase or decrease that activity. It can establish that the model considers the variant to change predicted regulatory signal, and because it is signed and per-track it indicates the direction and the assay affected, which makes it a useful feature for prioritising candidate variants, as demonstrated by its performance in classifying GTEx eQTL variants against matched controls. It cannot establish that the variant has that effect in a cell, since the model is trained observationally on reference-genome sequence and its prediction is an extrapolation to a sequence it never saw; it cannot resolve causality within a linkage-disequilibrium block, because two variants in tight linkage may both score highly while only one is causal; and because the score is a sum over bins, large opposing changes can cancel, so a near-zero SAD does not imply no effect. It is therefore a hypothesis-ranking statistic that requires experimental confirmation by reporter assay or perturbation.

**Grading keywords:** definition as summed signed alt-minus-ref predicted coverage per track (0.75); informative as a prioritisation feature, validated on GTEx eQTLs (0.5); correlative, extrapolates to unseen sequence, cannot resolve LD (0.75); summation can cancel opposing changes; needs experimental confirmation (0.5).

</details>

**Q4.** Why are the data split by chromosome rather than randomly?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The training examples are overlapping or adjacent windows of the genome, so two windows a short distance apart share most of their sequence and are very nearly the same example; a random split would therefore place near-identical sequences in both training and test sets, and the model could achieve high test performance by effectively recalling training examples rather than by generalising, which is the dependent-examples form of data leakage. Splitting by contiguous blocks or whole chromosomes ensures that no test sequence overlaps a training sequence, so the evaluation measures generalisation to genuinely unseen sequence. It does not remove the problem entirely, because paralogous genes, segmental duplications and repeat families recur across chromosomes, so a test region may still have a close homologue in training; a stricter evaluation would additionally exclude test regions with high sequence similarity to any training region, and would report performance separately for regions with and without such homologues.

**Grading keywords:** adjacent windows overlap, so a random split puts near-identical sequences in train and test, which is dependent-example leakage (0.75); chromosome or block hold-out removes overlap and measures generalisation (0.5); paralogues, duplications and repeats still leak across chromosomes (0.5); stricter remedy, homology filtering with stratified reporting (0.25).

</details>

**Q5.** Why did multi-species training improve human predictions?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Training on human and mouse data with a shared convolutional trunk and species-specific output heads lets the model see many more examples of the relationship between sequence and regulatory activity, and the features that are useful in both species, namely transcription-factor motifs and the local grammar of promoters and enhancers, are learned from the union of the data while species-specific aspects are absorbed by the separate heads. In effect evolution supplies a form of data augmentation: orthologous regulatory elements present the same underlying grammar in diverged sequence contexts, so a feature that the model might otherwise fit to incidental human-specific sequence is constrained to be the feature that works in both. This both increases effective sample size for the shared trunk and acts as a regulariser against memorising genome-specific idiosyncrasies, which is why the human predictions improved rather than merely the mouse ones. The limits of the argument are that it works only for functions that are genuinely conserved, so species-specific regulation is not helped and may be slightly harmed, and that orthologous regions are not independent examples, so the gain in effective sample size is smaller than the raw increase in data.

**Grading keywords:** shared trunk with species-specific heads learns conserved motif grammar from the union of data (0.75); evolution as data augmentation, constraining features to those that work in diverged contexts (0.75); increases effective sample size and regularises against genome-specific memorisation (0.5); limits, only conserved function benefits and orthologues are not independent (0.5).

</details>

**Q6.** Why is CAGE the hardest target?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** CAGE measures transcription start site usage, so predicting it well requires knowing not only that a promoter is present but how much it is being used, and promoter usage is controlled substantially by distal enhancers which lie outside Basenji's forty-kilobase receptive field; the model therefore lacks the information that determines much of the variation it is being asked to predict. Accessibility and histone marks, by contrast, are largely local properties of the sequence under the window, so a model with a local receptive field can do well on them. CAGE data are also sparser and spikier than coverage tracks, being concentrated at a few bases per promoter, so at one-hundred-and-twenty-eight-base-pair bins much of the signal sits in a small number of bins with correspondingly high relative noise, and the dynamic range across promoters is enormous. Finally the biologically relevant quantity is expression per gene, which requires aggregating across the promoters of that gene and is therefore sensitive to errors in any of them, which is why gene-level CAGE correlation is reported as only moderate and why Borzoi later moved to RNA-seq coverage as a target that describes transcript abundance more directly.

**Grading keywords:** CAGE reflects promoter usage, which depends on distal enhancers outside the receptive field (0.75); accessibility and histone marks are local and therefore easier (0.5); CAGE is sparse, spiky and of huge dynamic range, so bin-level noise is high (0.5); gene-level aggregation compounds errors; Borzoi's move to RNA-seq (0.5).

</details>

**Q7.** Trace the lineage from Basenji to AlphaGenome.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Basenji established the recipe: one-hot DNA through convolutions and pooling to a binned representation, then dilated residual convolutions to widen the receptive field, then per-track heads with a count-appropriate loss, trained with chromosome hold-outs and used to score variants by the difference between alleles. Enformer kept the convolutional stem but replaced the upper dilated layers with transformer blocks using relative positional encodings, which allows content-dependent long-range interaction and extends the context to roughly one hundred and ninety-six kilobases at the same one-hundred-and-twenty-eight-base-pair resolution. Borzoi extended the context further to about half a megabase and improved the resolution to thirty-two base pairs by adding a U-Net-style decoder that restores resolution after the transformer operates at a coarser scale, and changed the target to RNA-seq coverage, which describes transcript abundance including splicing and polyadenylation rather than only start-site usage. AlphaGenome pushes to roughly a megabase of context with base resolution and many output modalities, using knowledge distillation among other techniques to make that tractable. The through-line is a steady advance along the context-versus-resolution frontier, accompanied by a recurring caution from Karollus and colleagues that a model's nominal receptive field is not the context it actually uses, so increases in nominal context must be demonstrated rather than assumed.

**Grading keywords:** Basenji's recipe stated, conv plus dilation plus per-track count loss plus allele-difference scoring (0.5); Enformer adds transformer attention with relative positions for content-dependent long range (0.5); Borzoi adds U-Net resolution recovery, 32 bp, RNA-seq targets (0.75); AlphaGenome, megabase context at base resolution with distillation (0.5); the through-line and the capacity-is-not-use caution (0.25).

</details>

**Q8.** A single reported correlation across 4,000 tracks is given. What do you ask?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** I would ask for the breakdown, because an average over thousands of heterogeneous tracks conceals almost everything that matters. Specifically I would ask for performance per assay type, since accessibility, histone marks and CAGE differ enormously in difficulty, and an average dominated by the many easy DNase tracks can look impressive while the hard targets are poorly predicted. I would ask whether the correlation was computed across positions within a track or across tracks at a position, since the former is dominated by the distinction between peaks and background, which is the easy part, and performance restricted to peaks or within peaks is the informative quantity. I would ask how the tracks were weighted and whether highly correlated replicate tracks of the same assay in the same cell type were counted separately, because that inflates the apparent breadth of the evaluation. I would ask for the distribution rather than the mean, since a median with quartiles reveals how many tracks are predicted essentially not at all. And I would ask for a baseline on the same metric, for instance the correlation achieved by predicting each track's average profile or by a simple mappability-and-GC regression, since without one the number cannot be interpreted at all.

**Grading keywords:** breakdown per assay type, since difficulty differs and easy tracks dominate (0.75); which correlation, across positions is dominated by peak-versus-background, so within-peak performance is needed (0.75); replicate tracks inflate breadth; report distributions not means (0.5); a baseline on the same metric is required for interpretation (0.5).

</details>

**Q9.** Design an evaluation of whether Basenji has learned distal regulation at all.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The claim to test is that the model's prediction at a promoter depends on sequence far from it, so the design must manipulate distal sequence and measure the response. The direct experiment is an in silico ablation series: for a set of promoters whose expression is known to depend on characterised distal enhancers, replace the sequence at increasing distances with shuffled sequence that preserves dinucleotide composition, and measure how much the predicted signal at the promoter changes as a function of the distance ablated; a model using distal information will show a response extending to the limit of its receptive field, while one relying on local sequence will show a response that decays within a few kilobases. The complementary experiment inserts a known strong enhancer at a series of distances from a promoter and asks whether the predicted increase decays with distance in a manner resembling measured enhancer-promoter behaviour, and whether inserting an insulator between them reduces it. I would also compare performance on genes stratified by how much of their regulation is known to be distal, for instance using enhancer-gene links or CRISPRi screens, expecting a model that ignores distal input to underperform specifically on the distal-dependent genes. Controls are essential: ablating sequence changes the input distribution, so I would include ablations at positions with no annotated regulatory element as a null, and would repeat everything across window offsets and model seeds, since attribution-style analyses in these models are known to be unstable. This is in substance the analysis Karollus and colleagues carried out, and its conclusion, that such models capture promoters well but make limited use of distal enhancers, is the expected outcome.

**Grading keywords:** distance-resolved in silico ablation with dinucleotide-preserving shuffles, measuring the response profile (0.75); enhancer insertion at varying distances and insulator interposition (0.5); stratify genes by known distal dependence from enhancer-gene links or CRISPRi (0.75); null ablations at non-regulatory positions, repeated across offsets and seeds (0.5); identifies this as the Karollus analysis and its conclusion (0.25).

</details>
