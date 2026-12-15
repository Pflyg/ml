# DeepSEA: Predicting Effects of Non-coding Variants from Sequence

**Paper:** Zhou, J. & Troyanskaya, O. G. "Predicting effects of noncoding variants with deep learning-based sequence model." *Nature Methods* 12, 931–934 (2015). [doi:10.1038/nmeth.3547](https://doi.org/10.1038/nmeth.3547)
**Lecture link:** L4 ("DeepSEA (2015): alternative solution also based on CNNs — uses both"). It begins the timeline the lecture draws: DeepSEA/Basset → ExPecto → Basenji → Enformer → GraphReg → Borzoi → AlphaGenome. Successor: [Sei](papers/sei.md).
**Keywords:** multi-task CNN, 1,000 bp input, 919 chromatin features, TF ChIP-seq, DNase hypersensitivity, histone marks, ENCODE, Roadmap, functional significance score, e-value, chromatin effect, evolutionary conservation, eQTL, GWAS prioritisation, HGMD, class imbalance, AUROC, AUPRC

> **TL;DR.** DeepSEA predicts **919 chromatin features** (690 TF ChIP-seq, 125 DNase hypersensitivity and 104 histone-mark profiles across many cell types) from a **1,000 bp** window of DNA, with a **single multi-task CNN**. A variant is scored by predicting the reference and alternative sequences and taking the difference in every feature; those 919 differences are then combined with conservation scores into a **functional significance score** used to prioritise non-coding disease and GWAS variants. It introduced the template that essentially every later sequence-to-function model follows.

---

## 1. Background and the problem

Genome-wide association studies place most trait-associated variants in **non-coding** DNA, where there is no genetic code to read off a consequence. Before DeepSEA the standard approaches were (i) **annotation overlap**, asking whether a variant falls inside an experimentally measured peak, and (ii) **conservation**, asking whether the position is evolutionarily constrained. Both are coarse: overlap gives a yes/no at the resolution of a peak hundreds of base pairs wide and cannot say whether a particular base matters, and conservation says nothing about which cell type or which molecular process is affected.

DeepSEA's proposal is to learn the mapping **sequence → chromatin state** so precisely that the model can be queried with two sequences differing by a single base and report the predicted change in each of 919 molecular read-outs.

## 2. Inputs → outputs

| | Content |
|---|---|
| Input | One-hot DNA, **1,000 bp** × 4, centred on the region of interest |
| Output | **919** probabilities, one per chromatin feature: 690 TF ChIP-seq, 125 DNase-seq, 104 histone-mark profiles, from ENCODE and Roadmap Epigenomics |
| Loss | Sum of binary cross-entropies over the 919 labels, with L1/L2 regularisation |
| Architecture | Three convolution + max-pooling layers (increasing filter counts) → fully connected layer → 919 sigmoid outputs |
| Split | By chromosome (chromosomes 8 and 9 held out for testing) |

**Label construction.** A window is labelled positive for a feature if its centre (a 200 bp bin) overlaps a called peak for that feature. The surrounding sequence (±400 bp) is given as context, so the model sees 1 kb but predicts for the central 200 bp. This asymmetry between prediction target and context window is a design pattern reused by every later model.

## 3. Why multi-task matters

Any single TF ChIP-seq experiment provides a modest number of positives and is noisy. Training one network for all 919 features forces the shared convolutional trunk to learn motif detectors that are useful across many factors and cell types, which both regularises the model and means that a rare feature benefits from the data of common ones. It also makes variant scoring coherent: a single forward pass yields the predicted change in all features at once, on a common scale.

## 4. Variant scoring, step by step

1. Build the 1 kb reference window centred on the variant and the matching alternative window.
2. Predict all 919 probabilities for both, giving $p^{\text{ref}}$ and $p^{\text{alt}}$.
3. The **chromatin effect** for feature $f$ is the pair $\big(|p^{\text{alt}}_f - p^{\text{ref}}_f|,\ \log(p^{\text{alt}}_f/p^{\text{ref}}_f)\big)$: an absolute difference and a relative (log fold) change, because the same absolute change means more at a low baseline.
4. Convert each effect to an **e-value**, the empirical proportion of common genomic variants with a larger predicted effect for that feature. This calibrates features against each other: an e-value of 0.01 means only 1% of background variants move this feature more.
5. Train a **boosted-tree classifier** on the 919 chromatin effects plus evolutionary conservation scores to produce the **functional significance score**, using known regulatory variants (HGMD regulatory mutations, eQTLs, GWAS lead SNPs) as positives.

🧮 **Why both absolute and relative change?** Suppose a feature's reference probability is 0.02 and alternative probability 0.06. The absolute change (0.04) looks negligible next to a change from 0.50 to 0.54, but the log ratio is $\log 3$, a tripling, which for a weakly-marked region can be the difference between no binding and binding. Using only one of the two systematically favours either strong or weak baseline regions.

## 5. Results

- High discrimination for TF binding and DNase features on held-out chromosomes (AUROC around 0.95 for many TF tasks, lower for broad histone marks, which are diffuse and less sequence-determined).
- Predicted chromatin effects are **larger for known functional variants**: HGMD regulatory mutations, fine-mapped eQTLs and GWAS variants show enrichment relative to matched common variants.
- The functional significance score outperforms conservation-only and annotation-overlap approaches at prioritising non-coding variants.
- Single-base resolution: the model distinguishes a variant that disrupts a core motif base from a neighbouring variant that does not, which peak-overlap annotation cannot.

## 6. Limitations

- **1 kb window** means only promoter-proximal and locally acting variants are modelled; distal enhancer effects and the question of which gene is affected are both outside the model. This is the limitation the whole later timeline attacks.
- **Binarised peak labels** discard quantitative signal and the shape of the profile within a region, addressed later by base-resolution models ([BPNet](papers/bpnet.md), [ChromBPNet](papers/chrombpnet.md)) and coverage models ([Basenji](papers/basenji.md), [Borzoi](papers/borzoi.md)).
- Severe **class imbalance** per feature, so AUROC alone flatters the model; precision at the top of the ranking is the operationally relevant quantity.
- **919 correlated outputs** are hard to interpret for a single variant, which is exactly the problem [Sei](papers/sei.md) later solved with sequence classes.
- Training labels come from a biased compendium of cell lines; features are not available for most primary tissues.
- The functional significance score is **supervised on known variants**, so it inherits the ascertainment bias of those catalogues: variants resembling previously discovered ones score best.

## 7. Exam-style questions

**Q1.** What does DeepSEA take as input and what exactly does it predict?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The input is a one-thousand-base-pair window of DNA in one-hot encoding, four channels wide, centred on the region of interest. The output is a vector of nine hundred and nineteen probabilities, one for each chromatin feature in the training compendium, comprising six hundred and ninety transcription-factor ChIP-seq profiles, one hundred and twenty-five DNase hypersensitivity profiles and one hundred and four histone-mark profiles, measured across many cell types by ENCODE and Roadmap Epigenomics. Each probability is the model's estimate that the central two-hundred-base-pair bin of the window overlaps a called peak for that feature, so the surrounding sequence serves as context for a prediction about the centre.

**Grading keywords:** 1 kb one-hot input (0.5); 919 features with the three categories (0.5); probability that the central bin overlaps a peak, context versus target (0.5).

</details>

**Q2.** Describe how DeepSEA scores a single-nucleotide variant.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The variant is placed at the centre of a one-kilobase window, and two sequences are constructed, one carrying the reference allele and one carrying the alternative allele. Both are passed through the network, giving two vectors of nine hundred and nineteen predicted probabilities, and the chromatin effect of the variant on each feature is summarised by both the absolute difference and the logarithm of the ratio between the alternative and reference probabilities. These effects are then calibrated against a background distribution of common variants, so that each feature's effect can be expressed as the proportion of background variants with a larger effect, and the calibrated effects are combined with evolutionary conservation scores by a boosted-tree classifier into a single functional significance score.

**Grading keywords:** two sequences differing at the centre, forward pass each (0.5); absolute difference and log ratio per feature (0.5); e-value calibration plus conservation into one score (0.5).

</details>

**Q3.** Why is a single multi-task network preferred over 919 separate networks?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Individual chromatin-feature experiments provide limited numbers of positive examples and are noisy, so a separate network for each would overfit and would learn each motif independently from a small sample. A shared convolutional trunk trained on all features at once is forced to learn motif detectors that are useful across many factors and cell types, which acts as a strong regulariser and lets poorly sampled features benefit from the data of well sampled ones. Multi-task training also makes variant interpretation coherent, because one forward pass yields the predicted change in every feature on a common scale, instead of requiring hundreds of separately tuned models whose outputs would have to be combined in an ad hoc way.

**Grading keywords:** few positives per feature, regularisation through sharing (0.75); transfer to rare features (0.25); coherent, single-pass variant scoring (0.5).

</details>

**Q4.** DeepSEA reports AUROC near 0.95 for many transcription-factor tasks. Why is this number optimistic, and what should be reported instead?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** For any one chromatin feature the positive class is a tiny fraction of genomic windows, so the negative set is enormous and the false-positive rate is divided by a very large number; a model can therefore rank most positives above most negatives, giving a high area under the receiver operating characteristic curve, while still producing mostly false positives among its highest-scoring predictions. The quantity that matters operationally is precision at the top of the ranking, so the area under the precision–recall curve should be reported together with the positive rate, since the random baseline for that curve equals the prevalence rather than one half. Reporting both makes clear whether a feature is genuinely predictable or merely rare.

**Grading keywords:** extreme imbalance inflates AUROC (0.75); AUPRC with prevalence as the baseline (0.75).

</details>

**Q5.** Explain why DeepSEA computes both an absolute difference and a log ratio of predicted probabilities, with a numerical illustration.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The two summaries answer different questions and each is misleading alone. Consider a feature whose predicted probability rises from 0.02 with the reference allele to 0.06 with the alternative allele, and a second feature that rises from 0.50 to 0.54. The absolute differences are identical at 0.04, which suggests equal importance, but the first case is a tripling of a near-zero baseline, with a log ratio of about 1.1 in base two, whereas the second is a change of eight per cent with a log ratio of about 0.11. In a weakly marked region a tripling can be the difference between an element being inactive and active, so the relative change captures biologically meaningful events at low baselines, while the absolute change prevents tiny, noise-dominated probabilities from producing enormous ratios. Reporting both therefore avoids systematically favouring either strongly or weakly marked regions.

**Grading keywords:** worked example with matched absolute differences (0.75); relative change matters at low baseline, absolute change guards against noise amplification (0.75).

</details>

**Q6.** The functional significance score is trained on known regulatory variants. What bias does this introduce?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The positive examples are variants that have already been discovered and curated, which means they were found by the methods and in the contexts that previous studies could interrogate, typically promoter-proximal variants in well-studied genes, well-powered tissues and common-disease association studies. A classifier trained to recognise such variants therefore learns the signature of previously discoverable variants rather than of functional variants in general, and will rank novel mechanisms, rare-variant effects and variants acting in poorly profiled cell types below their true importance. The practical consequences are that reported performance is an optimistic estimate of prospective performance and that validation requires independent, prospectively collected functional data such as reporter assays rather than further curated catalogues.

**Grading keywords:** ascertainment bias of curated catalogues (0.75); under-ranks novel mechanisms and unprofiled cell types (0.5); needs prospective functional validation (0.25).

</details>

**Q7.** A colleague proposes extending DeepSEA by simply increasing the input window from 1 kb to 100 kb while keeping the architecture. Explain what will and will not improve.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Widening the window does make distal sequence formally visible, but with a stack of convolutions and poolings followed by a fully connected layer it mostly adds parameters and noise rather than usable long-range information: the receptive field of a given output unit grows only slowly with depth, the fully connected layer over a hundred-fold longer sequence has far more weights to fit from the same number of labelled windows, and the proportion of genuinely informative distal positions among all distal positions is small, so the class imbalance between real and candidate regulatory elements worsens with distance. What is needed instead is an architecture whose interactions are both long-range and content-dependent, which is why the field moved to dilated convolutions in Basenji and then to self-attention in Enformer; even then, Karollus and colleagues showed empirically that the effective use of distal sequence lags far behind the nominal receptive field.

**Grading keywords:** receptive field and parameter blow-up, not more usable signal (0.75); worsening imbalance of true versus candidate distal elements (0.5); dilated convolutions and attention as the real fixes, with the Karollus caveat (0.75).

</details>

**Q8.** Compare DeepSEA's output representation with Sei's sequence classes and with Borzoi's coverage tracks, and say what each buys.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** DeepSEA outputs a long vector of independent binary probabilities, one per experimental profile, which is faithful to the training data but is highly redundant and leaves the analyst to decide how to summarise hundreds of correlated changes for a single variant. Sei keeps that style of output but adds an interpretable layer on top, clustering the predicted profiles of tens of millions of genomic windows into forty named sequence classes and scoring a variant by its projection onto those class directions, which denoises by averaging over correlated tracks and yields an answer phrased in terms of regulatory programmes. Borzoi changes the output type altogether, predicting quantitative coverage along the sequence at thirty-two-base-pair resolution rather than binary peak membership, which preserves where within a region the signal lies and how much of it there is, and therefore supports scores for splicing, polyadenylation and gene-level expression that a binary peak label cannot express.

**Grading keywords:** DeepSEA redundant binary vector, aggregation left open (0.5); Sei adds interpretable class projection that denoises (0.5); Borzoi quantitative positional coverage enables process-specific scores (0.5).

</details>

**Q9.** Design an evaluation that would test whether DeepSEA's predicted chromatin effects are causal rather than correlational, and state what result would falsify the causal claim.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The evaluation must intervene on sequence while holding context fixed, so I would use saturation mutagenesis of a set of regulatory elements in a massively parallel reporter assay, measuring the activity of every single-base variant in each element, and compare the measured activity change with DeepSEA's predicted chromatin effect for the matching cell type, computing the correlation within each element rather than pooling across elements so that between-element differences cannot carry the result. I would complement this with allele-specific chromatin data from heterozygous individuals, where the two alleles sit in the same nucleus and therefore share trans context, and with CRISPR interference or base editing of predicted-critical bases in their native locus. The causal claim is falsified if, within elements, predicted effects are uncorrelated with measured effects while still correlating across elements, because that pattern shows the model is ranking elements by their general regulatory character rather than recognising which specific bases matter.

**Grading keywords:** intervention with context held fixed, saturation MPRA (0.75); within-element rather than pooled correlation (0.5); allele-specific and CRISPR complements (0.25); explicit falsification criterion (0.5).

</details>
