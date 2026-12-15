# BPNet: Base-Resolution Models of TF Binding Reveal Motif Syntax

**Paper:** Avsec, Ž., Weilert, M., Shrikumar, A., Krueger, S., Alexandari, A., Dalal, K., Fropf, R., McAnany, C., Gagneur, J., Kundaje, A. & Zeitlinger, J. "Base-resolution models of transcription-factor binding reveal soft motif syntax." *Nature Genetics* 53, 354–366 (2021). [doi:10.1038/s41588-021-00782-6](https://doi.org/10.1038/s41588-021-00782-6)
**Lecture link:** L2–L3 (DNA, TF binding). Direct ancestor of [ChromBPNet](papers/chrombpnet.md); the shape-plus-count loss reappears in [Borzoi](papers/borzoi.md).
**Keywords:** ChIP-nexus, ChIP-exo, base resolution, footprint, profile head, count head, multinomial negative log-likelihood, dilated convolutions, residual connections, DeepLIFT, DeepSHAP, TF-MoDISco, seqlets, motif syntax, soft syntax, cooperativity, helical periodicity, 10.5 bp, Oct4, Sox2, Nanog, Klf4, mouse embryonic stem cells, CRISPR validation

> **TL;DR.** BPNet predicts **strand-specific, base-resolution ChIP-nexus profiles** for the pluripotency factors **Oct4, Sox2, Nanog and Klf4** in mouse embryonic stem cells from 1 kb of DNA. Two output heads separate the **shape** of the binding footprint (multinomial over positions) from its **total magnitude** (log counts). Interpreting the trained model with **DeepLIFT** and **TF-MoDISco** recovers known and novel motifs, and using the model as an *in silico laboratory* (inserting motif pairs at controlled distances and orientations) reveals **soft motif syntax**, most famously a **~10.5 bp helical periodicity** in Nanog cooperativity. Several predictions were confirmed by CRISPR editing.

---

## 1. Problem and context

**What ChIP-nexus gives you.** Standard ChIP-seq produces broad peaks a few hundred base pairs wide, which locate binding but not the exact bound base. **ChIP-exo/ChIP-nexus** add an exonuclease digestion step that trims DNA up to the protein–DNA crosslink, so reads pile up at a precise, strand-asymmetric position: a **footprint**. This makes it possible to ask not just *where* a factor binds but *how* it binds and *with what*.

**The question.** Classical motif analysis treats each motif independently: scan with a position weight matrix, call a hit. But binding in vivo depends on **combinations** of motifs, their **spacing** and their **orientation** — the grammar, or *syntax*, of regulatory DNA. Hard-coded syntax rules (fixed spacers) were known for a few composite elements; BPNet asks whether a model trained purely to predict profiles will reveal **soft, probabilistic** syntax.

## 2. Inputs → outputs

| | Content |
|---|---|
| Input | One-hot DNA, about **1 kb** × 4 |
| Output, per TF and per strand | **Profile head:** a probability distribution over positions in the window (where the reads land) |
| Output, per TF | **Count head:** the log of the total read count in the window (how much binding) |
| Training data | ChIP-nexus for Oct4, Sox2, Nanog and Klf4 in mouse ESCs, plus control/bias tracks |
| Split | Held-out chromosomes |

## 3. Architecture

A convolutional body: a first wide convolution (motif scanning), then a stack of **dilated convolutions with residual connections**, which widens the receptive field exponentially so the model can see cooperating motifs hundreds of base pairs away. The profile head is a transposed/deconvolutional layer producing one logit per position and strand; the count head is a global pooling followed by a dense layer.

## 4. Loss: why separate shape from counts

$$
\mathcal L \;=\; \underbrace{-\sum_{j} y_j \log p_j}_{\text{multinomial NLL (shape)}} \;+\; \lambda\,\underbrace{\big(\log \hat N - \log N\big)^2}_{\text{MSE (total)}}
$$

- The **multinomial** term is computed on the *normalised* profile, so it only asks where reads are distributed within the window, not how many there are.
- The **count** term handles total magnitude on a log scale, which matches the multiplicative nature of read-depth variation.

⚖️ **Why this matters.** Total read count varies with sequencing depth, antibody efficiency and binding strength, and it has far larger dynamic range than the footprint shape. A single regression on raw counts would be dominated by it, and the model would learn "is there a peak" rather than "what does the footprint look like". Splitting the objective lets the model learn precise base-level geometry. The same decomposition is reused in ChromBPNet and, in a different form, in Borzoi.

## 5. Interpretation pipeline

1. **DeepLIFT / DeepSHAP** assign a contribution score to every base, separately for the profile and the count output. Unlike a saliency gradient, DeepLIFT compares the activation to a reference, which makes the scores additive and less noisy.
2. **TF-MoDISco** takes the high-contribution stretches (**seqlets**) genome-wide, aligns and clusters them, and returns a small set of non-redundant **motifs with contribution-weighted logos**. This recovers canonical Oct4-Sox2, Sox2, Nanog and Klf4 motifs and also **novel variants**, including a longer Nanog motif.
3. **In silico motif-insertion experiments.** Insert two motifs into neutral/shuffled background sequence, vary their **distance** and **relative orientation**, and record the model's predicted binding. This is the step that turns a predictive model into a tool for discovering rules.

## 6. The main finding: soft motif syntax

- **Directional cooperativity:** some factor pairs enhance each other's binding only in particular arrangements (for example Sox2 enhancing Oct4 binding).
- **Helical periodicity:** Nanog's cooperative effect oscillates with a period of about **10.5 bp**, which is the helical repeat of B-form DNA. Motifs separated by a multiple of 10.5 bp sit on the **same face** of the double helix and can be bound by proteins that contact each other; motifs offset by half a turn face away from each other.
- The syntax is **soft**: it is a continuous, distance-dependent preference rather than a fixed spacer requirement, which is why motif-scanning approaches had missed it.
- **Validation:** CRISPR mutation of model-predicted motif instances changed binding as predicted.

## 7. Limitations

- **Local model** (1 kb): no distal cooperativity or enhancer–promoter effects.
- One cell type and four factors, all pluripotency-associated; generalisation to other systems is untested here.
- Motif insertion uses **synthetic background** sequence, which has no chromatin context, so the predicted interaction is a property of the model's learned sequence rules rather than a measured in vivo effect.
- Contribution scores indicate what the **model** uses, not what the cell uses; causality requires the CRISPR-style validation the authors performed for a subset.
- Enzyme/assay bias is not factored out (that is precisely what ChromBPNet later added).

## 8. Exam-style questions

**Q1 (2 pts).** How did BPNet discover "soft motif syntax", and why could motif scanning not have found it?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** BPNet was first trained to predict base-resolution binding profiles from sequence, and the trained network was then used as an in silico laboratory: pairs of transcription-factor motifs were inserted into neutral background sequences at systematically varied distances and relative orientations, and the model's predicted binding for each factor was recorded for every configuration. This revealed that cooperativity depends continuously on spacing, including an oscillation with a period of about 10.5 base pairs for Nanog, which corresponds to the helical repeat of DNA and means that cooperating motifs sit on the same face of the double helix, as well as orientation-dependent effects between factors such as Sox2 and Oct4. Motif scanning with position weight matrices cannot find this because it scores each motif match independently against a fixed matrix and has no representation of how the presence, spacing and orientation of a second motif modulates binding at the first.

**Grading keywords:** model used for in silico insertion with varied spacing and orientation (0.75); helical periodicity of about 10.5 bp and its interpretation (0.75); PWM scanning treats motifs independently (0.5).

</details>

**Q2 (2 pts).** Write BPNet's loss and explain why the two terms are separated.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The loss is the sum of a multinomial negative log-likelihood on the normalised base-resolution profile, which measures how well the predicted distribution of reads across positions matches the observed one, and a mean squared error between the logarithm of the predicted and observed total read counts in the window, weighted by a coefficient. The two are separated because total read count and footprint shape carry different information and have very different dynamic ranges: the total depends on sequencing depth, antibody efficiency and overall binding strength and varies over orders of magnitude, so a single objective on raw counts would be dominated by it and the model would effectively learn only whether a peak is present. By normalising the profile before computing its likelihood, the shape term becomes independent of depth, so the model is forced to learn the precise base-level geometry of the footprint, which is what the downstream motif and syntax analyses depend on.

**Grading keywords:** multinomial NLL on normalised profile plus MSE on log counts (1); different dynamic ranges, depth dependence (0.5); shape learning would otherwise be swamped (0.5).

</details>

**Q3 (1.5 pts).** What is the difference between a TF-MoDISco motif and a position weight matrix from a database, and why does it matter?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** A database position weight matrix is derived from a set of sequences believed to be bound, typically from in vitro assays or from peak sequences, and summarises base frequencies at each position independently. A TF-MoDISco motif is derived from the trained model's own per-base contribution scores: stretches of sequence that contribute strongly to the prediction are extracted, aligned and clustered, so the resulting logo shows what the model actually relies on, weighted by its effect on the prediction rather than by frequency. This matters because the two can disagree in informative ways: a motif may be frequent but uninformative, in which case it appears in a database matrix but carries little contribution, and conversely the model may rely on an extended or variant motif, as was found for Nanog, that no database matrix describes.

**Grading keywords:** PWM from frequencies of bound sequences (0.5); MoDISco from contribution scores of the trained model (0.5); consequence: discovers variants and distinguishes frequency from importance (0.5).

</details>
