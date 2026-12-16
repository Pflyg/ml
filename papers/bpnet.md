# BPNet: Base-Resolution Models of TF Binding Reveal Motif Syntax

**Paper:** Avsec, Ž., Weilert, M., Shrikumar, A., Krueger, S., Alexandari, A., Dalal, K., Fropf, R., McAnany, C., Gagneur, J., Kundaje, A. & Zeitlinger, J. "Base-resolution models of transcription-factor binding reveal soft motif syntax." *Nature Genetics* 53, 354–366 (2021). [doi:10.1038/s41588-021-00782-6](https://doi.org/10.1038/s41588-021-00782-6)
**Lecture link:** L2–L3 (DNA, TF binding). Direct ancestor of [ChromBPNet](papers/chrombpnet.md); the shape-plus-count loss reappears in [Borzoi](papers/borzoi.md).
**Keywords:** ChIP-nexus, ChIP-exo, base resolution, footprint, profile head, count head, multinomial negative log-likelihood, dilated convolutions, residual connections, DeepLIFT, DeepSHAP, TF-MoDISco, seqlets, motif syntax, soft syntax, cooperativity, helical periodicity, 10.5 bp, Oct4, Sox2, Nanog, Klf4, mouse embryonic stem cells, CRISPR validation

> **TL;DR.** BPNet predicts **strand-specific, base-resolution ChIP-nexus profiles** for the pluripotency factors **Oct4, Sox2, Nanog and Klf4** in mouse embryonic stem cells from 1 kb of DNA. Two output heads separate the **shape** of the binding footprint (multinomial over positions) from its **total magnitude** (log counts). Interpreting the trained model with **DeepLIFT** and **TF-MoDISco** recovers known and novel motifs, and using the model as an *in silico laboratory* (inserting motif pairs at controlled distances and orientations) reveals **soft motif syntax**, most famously a **~10.5 bp helical periodicity** in Nanog cooperativity. Several predictions were confirmed by CRISPR editing.

> **🧭 EXAM USE.** BPNet is the origin of the **shape + count** loss and of the **in silico laboratory** idea. The single most quotable finding in the course is the **~10.5 bp helical periodicity** of Nanog cooperativity — know what it means physically.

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

**Q4.** Why does ChIP-nexus rather than ChIP-seq make this work possible?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Conventional ChIP-seq fragments chromatin and sequences the ends of the immunoprecipitated fragments, so the reads pile up over a region a few hundred base pairs wide and locate binding only to within that width, which is far too coarse to resolve the geometry of a binding event. ChIP-nexus, like ChIP-exo, adds an exonuclease digestion step that trims the DNA up to the point of the protein-DNA crosslink, so reads terminate at a precise position on each strand and the resulting pile-up is a strand-asymmetric footprint whose edges mark the bound element at near-base resolution. This matters for BPNet because the model's entire contribution rests on predicting where within the window the reads fall rather than merely whether a peak exists: a base-resolution strand-specific profile is what makes it meaningful to ask how a factor binds and with what, and it is what allows contribution scores and motif-syntax experiments to be interpreted at the level of individual bases. With a few-hundred-base-pair peak as the target, the profile head would have nothing informative to predict and the model would reduce to a peak classifier.

**Grading keywords:** ChIP-seq gives broad few-hundred-bp peaks, too coarse for geometry (0.5); exonuclease trims to the crosslink, giving strand-asymmetric base-resolution footprints (0.75); BPNet's profile head and base-level interpretation depend on that resolution (0.75); with peak targets the model reduces to a classifier (0.25).

</details>

**Q5.** Explain the 10.5 bp periodicity physically and why it is evidence of direct cooperativity.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** B-form DNA completes one turn of the double helix roughly every ten and a half base pairs, so two positions separated by a multiple of that distance lie on the same face of the helix, while positions separated by an odd multiple of half a turn lie on opposite faces. BPNet's in silico insertion experiments showed that Nanog's cooperative enhancement of binding oscillates with that period as the spacing between motifs is varied, which means the effect depends not on the distance as such but on the rotational phase of the two sites. That is strong evidence for a direct physical interaction between the bound proteins: a mechanism acting through local chromatin state, nucleosome displacement or general accessibility would depend on separation smoothly and would not care which face of the helix each site is on, whereas two proteins that must touch each other can only do so if they are presented on the same side. The finding also illustrates why the model was needed, since the periodic signal is a continuous modulation of binding strength rather than a fixed spacer requirement, and would be invisible to motif scanning, which scores each site independently.

**Grading keywords:** 10.5 bp is the helical repeat, so multiples place sites on the same face (0.75); the effect oscillates with spacing, so it depends on rotational phase (0.5); phase dependence implies direct protein-protein contact, unlike accessibility-mediated effects which vary smoothly (0.75); soft, continuous modulation invisible to PWM scanning (0.25).

</details>

**Q6.** What does DeepLIFT add over a plain gradient, and what remains unreliable?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** A plain input gradient reports the local slope of the output with respect to each input base, which is unreliable for a saturated nonlinear network: where a feature is already fully detected the gradient is near zero even though the feature is essential, and gradients are noisy from base to base. DeepLIFT instead compares the activations produced by the actual input with those produced by a reference input, such as a shuffled sequence, and distributes the difference in output between them back over the input positions, which gives scores that are additive by construction, sum to the total difference from the reference, and do not vanish under saturation. What remains unreliable is more fundamental. The scores describe what the model uses, not what the cell uses, so they are informative about biology only to the extent that the model is correct. They depend on the choice of reference, since a different background distribution changes the comparison. Attributions in sequence models are also known to shift with window offsets and random seeds, so any feature interpreted should first be shown to be stable across offsets, seeds and repeated runs, and ideally confirmed by explicit in silico mutagenesis, which measures the output change directly rather than estimating it; BPNet's authors went further and validated a subset by CRISPR editing.

**Grading keywords:** gradients vanish under saturation and are noisy base to base (0.75); DeepLIFT compares against a reference and distributes the output difference, giving additive non-vanishing scores (0.75); limits, describes the model not the cell, reference-dependent, unstable to offsets and seeds (0.75); confirm by in silico mutagenesis and ultimately CRISPR (0.25).

</details>

**Q7.** Why is inserting motifs into shuffled background both the strength and the weakness of the method?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** It is the strength because it is an intervention rather than an observation: by holding the background fixed and varying only the spacing and orientation of two inserted motifs, every other feature that would confound a comparison between real genomic loci, such as GC content, chromatin context, nearby elements and evolutionary history, is held constant, so a change in predicted binding is attributable to the manipulated variable alone. That is precisely the design that allows a continuous, phase-dependent rule to be read off, and it is the same logic that makes MPRA and CRISPRi the appropriate tests of causality in the Karollus evaluation. It is the weakness because the manipulated object is the model's input, not a cell: a shuffled background has no chromatin, no nucleosomes and no cofactors, the constructed sequence is unlike anything in the training data and the model's behaviour off its training distribution carries no guarantee, and the quantity reported is the model's predicted binding rather than measured binding. The inferred rule is therefore a property of the learned sequence-to-profile mapping, which is a hypothesis about the biology, and this is exactly why the authors confirmed a subset of the predictions by CRISPR mutation of real motif instances in the genome.

**Grading keywords:** it is an intervention holding the background fixed, removing the confounders that plague genomic comparisons (0.75); that design is what exposes a continuous phase-dependent rule, as in MPRA and CRISPRi logic (0.5); the weakness, shuffled background has no chromatin or cofactors and is out of distribution (0.75); the output is predicted not measured binding, hence CRISPR validation (0.5).

</details>

**Q8.** How did ChromBPNet extend BPNet, and why was that extension necessary?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** ChromBPNet applies the same base-resolution profile-plus-count architecture to chromatin accessibility, predicting ATAC-seq or DNase-seq coverage rather than ChIP-nexus profiles, and its essential addition is an explicit model of the enzyme's own sequence bias. The extension was necessary because the Tn5 transposase used in ATAC-seq and the DNase I enzyme both have sequence preferences for where they cut, so a base-resolution accessibility profile contains a strong signal that reflects the enzyme rather than the biology; a model trained naively would learn the enzyme's motif preference and its contribution scores would be dominated by it, so motif discovery would recover the bias motif and any downstream interpretation would be corrupted. ChromBPNet therefore first fits a bias model on background regions where the signal is attributable to the enzyme rather than to regulatory activity, and then trains the main model with that bias component held fixed, so that what the main model learns is the biological signal remaining after the enzymatic preference is accounted for. The general lesson is the one that recurs through the interpretation pipeline in this course: at base resolution, assay artefacts live at the same scale as the signal of interest, so they must be modelled explicitly rather than assumed to average out.

**Grading keywords:** same profile-plus-count architecture applied to ATAC or DNase accessibility (0.5); Tn5 and DNase have sequence cutting preferences that dominate base-resolution profiles (0.75); without correction the model learns the bias motif and attributions are corrupted (0.5); fit the bias on background regions and hold it fixed while training (0.5); the general lesson about artefacts at the resolution of the signal (0.25).

</details>

**Q9.** Design an experiment to test a BPNet-predicted syntax rule in cells.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The prediction is that the cooperative effect between two factors depends on the rotational phase of their motifs, so the experiment must vary spacing in single-base increments while holding motif content constant, and measure binding and activity in a chromatin context. I would design a synthetic library in which a pair of motifs is placed in a fixed neutral backbone at spacings covering at least two full helical turns in one-base steps, together with control constructs carrying a point-mutated version of each motif and constructs with a single motif alone, and I would integrate the library into the genome at a defined locus rather than leaving it on a plasmid, for instance by a site-specific integration system, since the claim concerns cooperativity in chromatin and a plasmid lacks nucleosomes. For each construct I would measure factor occupancy by ChIP-nexus, so that the read-out is the same quantity the model predicts and at the same resolution, and separately measure reporter activity so that binding and function can be distinguished. The expected signature is an oscillation of occupancy with a period of about ten and a half bases that is abolished when either motif is mutated and absent for single motifs, and the control series establishes that the oscillation is not an artefact of the backbone. I would complement the synthetic approach with the endogenous one the authors used, namely CRISPR mutation of predicted-critical motif instances at real loci with ChIP-nexus read-out, including mutations at positions the model predicts to be inconsequential as negative controls. Finally I would state the interpretation limits: a confirmed oscillation demonstrates phase-dependent cooperativity in the tested context and cell type, and generalisation to other factors or loci requires repetition.

**Grading keywords:** synthetic spacing series in single-base steps over two helical turns with mutated-motif and single-motif controls (0.75); genomic integration rather than plasmid, because the claim concerns chromatin (0.75); ChIP-nexus occupancy read-out matching the predicted quantity, plus separate activity measurement (0.5); predicted signature and its abolition by motif mutation (0.5); endogenous CRISPR validation with negative-control positions; scope caveat (0.5).

</details>
