# Sequence Models Capture Promoters but Mostly Ignore Distal Enhancers

**Paper:** Karollus, A., Mauermeier, T. & Gagneur, J. "Current sequence-based models capture gene expression determinants in promoters but mostly ignore distal enhancers." *Genome Biology* 24, 56 (2023). [doi:10.1186/s13059-023-02899-9](https://doi.org/10.1186/s13059-023-02899-9)
**Lecture link:** L5, after-lecture paper. **A model answer for "observational vs interventional evaluation" questions.**
**Keywords:** Enformer, Basenji1, Basenji2, ExPecto, Xpresso, receptive field, observational data, interventional data, CRISPRi, MPRA, TRIP-seq, GTEx, ridge regression, shift averaging, class imbalance, distal enhancers, causality

**Recent (2025–26):** [Decima](papers/decima.md).


**See also:** [the ABC model and CRISPRi screens](papers/abc-crispri.md).


> **TL;DR.** The authors test five sequence-to-expression models on **observational** data (GTEx, developmental time series) and on **five perturbation assays** (promoter MPRAs, promoter × enhancer MPRA, saturation mutagenesis, CRISPRi enhancer screens, TRIP-seq). Enformer captures **causal promoter determinants** well. All models **underestimate distal enhancer effects**, and Enformer draws most of its signal from about a third of its window. The likely cause is class imbalance between the few true distal regulators and the many candidates.

> **🧭 EXAM USE.** This is the course's reference answer for **observational versus interventional evaluation**. Memorise the two numbers: in the Bergman MPRA the promoter explains **54%** and enhancers **36%** of measured variance, yet **90%** of Enformer's prediction variance comes from the promoter; and Enformer draws most of its signal from about **a third** of its window.

## 1. Models compared

| Model | Receptive field / input | Architecture |
|---|---|---|
| Xpresso | Small window around the TSS (≈10 kb), cell-type agnostic | CNN |
| ExPecto | Linear model on DeepSEA chromatin features (±20 kb around the TSS) | CNN + linear |
| Basenji1 / Basenji2 | ≈40 kb receptive field | Dilated CNN |
| Enformer | 196 kb input, elements up to ~98 kb from the TSS | CNN + transformer |

## 2. Data

- **Observational:** GTEx (49 tissues), Cardoso-Moreira (7 tissues × 23 developmental stages).
- **Interventional (5 assays):** Weingarten-Gabbay (promoter MPRA), Bergman (promoter × enhancer MPRA), Kircher (saturation mutagenesis), Fulco + Gasperini (CRISPRi enhancer knockdown), Hong (TRIP-seq / Patch-MPRA).

## 3. Making the comparison fair (Q2-style details)

- **Enformer → GTEx tissues:** Enformer has no GTEx tracks, so **ridge regression** maps its CAGE predictions to each tissue. Most perturbation experiments used the K562 CAGE track directly.
- **Leakage control:** genes fully inside Enformer's test regions → test set; genes never touching test regions → training (for the ridge model); partly overlapping genes excluded. Tissue means were computed on training data and removed from both sets.
- **Shift sensitivity:** each prediction averaged over 6 runs (both strands, small offsets) and summed over 3 neighbouring bins.
- **Xpresso:** strand-specific and expects the TSS at a fixed position. It was placed correctly where known; otherwise several offsets were tried and the best kept.

## 4. Key findings

1. **Promoters:** Enformer predicts promoter MPRA and mutagenesis effects well. Promoter variants are captured causally.
2. **Enhancers:** predicted effects of CRISPRi-validated enhancers are much smaller than measured, especially for **distal** ones (Fig. 5). In the Bergman MPRA, the promoter explains 54% and enhancers 36% of measured variance, yet **90% of Enformer's prediction variance is driven by the promoter alone**.
3. **Effective receptive field:** most explained variance comes from the sequence immediately around the TSS; the distal two-thirds contribute little (Fig. 3a). No systematic decay with distance for distal eQTLs (Fig. 6).
4. **Bigger receptive field ≠ better:** the gains of newer models are not explained by window size alone. Parameter count, multi-task data and architecture (attention) may matter more.
5. **Explanation:** **class imbalance**. Bona fide regulators lie close to the TSS while candidate elements are uniformly spread (Fig. 3b), so distal positive examples are vanishingly rare.

## 5. Why observational accuracy ≠ causal rules

Held-out genes differ in many correlated features (GC content, CpG islands, gene family, chromatin context). A model can predict expression *between* genes using correlates that are not causal. Only intervening on sequence while holding context fixed (MPRA, CRISPRi, mutagenesis) tests whether the model's sequence→expression mapping is causal.

## 6. Limitations

- Several assays are **plasmid-based** (MPRA), unlike chromatinised genomic context.
- Calibration differs between loci.
- Only expression was analysed (not chromatin effects).
- Enformer cannot pinpoint exact TSS positions or promoter direction, and it is GPU-heavy.

## 7. Exam-style questions

**Q1 (1.5 pts).** Why isn't high accuracy on held-out endogenous genes enough to conclude causality?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Endogenous genes differ in many correlated sequence and context features, so the model may exploit correlates rather than causal elements. Evolution-generated variation is confounded. Causal claims need interventions that change sequence while holding everything else constant (MPRA, CRISPRi, saturation mutagenesis). **Keywords:** confounded / correlated features (0.5), observational = between-gene variation (0.5), interventions needed (0.5).

</details>

**Q2 (2 pts).** Which results contradict "newer models win because they see more sequence"?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Enformer's signal comes mostly from the TSS-proximal ~⅓ of its input; distal enhancer and eQTL effects are underweighted with no distance trend; promoter-only variance dominates predictions (90%). Alternative explanations: more parameters, attention architecture, multi-task/multi-species training data. **Keywords:** proximal signal (0.5), distal underestimation (0.5), alternative explanations (1).

</details>

**Q3.** Name the five perturbation assays and say what each tests.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The promoter massively parallel reporter assay of Weingarten-Gabbay tests whether a model predicts the activity that a promoter sequence drives when placed in a reporter construct, which isolates the promoter's intrinsic sequence determinants. The promoter-by-enhancer assay of Bergman pairs promoters with enhancers combinatorially, which separates how much of measured activity is attributable to the promoter and how much to the enhancer and therefore makes it possible to ask whether a model apportions them correctly. The saturation mutagenesis data of Kircher introduce every single-nucleotide change across selected regulatory elements and measure the effect, which tests whether the model's base-level sensitivity matches the real one. The CRISPR interference enhancer screens of Fulco and of Gasperini silence candidate enhancers in their native chromatin context and measure the change in target-gene expression, which is the only assay among these that tests distal enhancer effects in the genome rather than in a construct. TRIP-seq, or Patch-MPRA, from Hong integrates the same reporter at many genomic positions, which separates the contribution of the sequence from that of the position it occupies.

**Grading keywords:** promoter MPRA for intrinsic promoter determinants (0.5); promoter-by-enhancer MPRA apportioning promoter versus enhancer variance (0.5); saturation mutagenesis for base-level sensitivity (0.5); CRISPRi screens for distal enhancers in native chromatin (0.5); TRIP-seq separating sequence from genomic position (0.25).

</details>

**Q4.** What is the class-imbalance explanation for the distal failure?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** True regulatory elements are concentrated near the transcription start site, whereas candidate elements, meaning the positions a model must consider, are spread roughly uniformly across its whole window, so the ratio of genuine regulators to candidates falls steeply with distance. A model trained to predict expression therefore encounters a great many proximal positive examples and very few distal ones, and the optimal strategy under that distribution is to rely on proximal sequence and largely ignore distal sequence, because doing so costs little in loss while attempting to learn distal rules from a handful of examples would risk fitting noise. The failure is consequently a property of the training distribution rather than of the architecture, which is why simply enlarging the receptive field does not fix it: giving the model more window to look at does not change the fact that almost none of that window contains a learnable positive example. The practical implication is that fixing it requires changing the data rather than the model, for instance by training on or fine-tuning with interventional data such as CRISPRi screens in which distal effects are directly measured, or by reweighting or augmenting so that distal positives are not swamped.

**Grading keywords:** regulators are concentrated proximally while candidates are uniform, so the positive-to-candidate ratio falls with distance (0.75); the loss-optimal strategy is to ignore distal sequence, since distal learning risks fitting noise (0.75); hence enlarging the receptive field does not help, it is a data problem (0.5); fix by interventional training data, reweighting or augmentation (0.5).

</details>

**Q5.** Why did the authors need ridge regression to evaluate Enformer on GTEx?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Enformer predicts a fixed panel of tracks, mostly CAGE and epigenomic assays in particular cell lines and tissues, and GTEx expression in forty-nine tissues is not among them, so its outputs cannot be compared with GTEx values directly; a mapping from the model's predicted track vector to each GTEx tissue's expression is required. The authors fit that mapping with ridge regression, which is appropriate because the predicted tracks are numerous and highly correlated so an unregularised least-squares fit would be unstable. The arrangement creates its own evaluation hazards, which the paper handles explicitly: the ridge model is itself fitted on data and could leak, so genes falling entirely inside Enformer's test regions were used for testing, genes never touching those regions were used to fit the ridge model, and genes partly overlapping were excluded; and because a large part of between-gene expression variance is explained by tissue means, those means were computed on the training set and removed from both sets so that the reported performance reflects gene-specific prediction rather than the ability to reproduce an average. The broader point is that the measured quantity is then the performance of Enformer plus a fitted linear head, not of Enformer alone.

**Grading keywords:** GTEx tissues are not among Enformer's output tracks, so a mapping is needed (0.75); ridge because the tracks are many and correlated, so least squares would be unstable (0.5); leakage control by partitioning genes relative to Enformer's test regions and excluding overlaps (0.75); tissue means removed, computed on training data; the evaluated object is model plus head (0.5).

</details>

**Q6.** Why average predictions over shifts and strands?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** These models are not exactly equivariant to small translations of the input or to reverse-complementation, although the underlying biology is: shifting a window by a few bases, or presenting the opposite strand, should not change what the sequence means, yet the prediction changes because pooling layers align the sequence to a fixed grid of bins and the network has no architectural guarantee of strand symmetry. Averaging each prediction over several runs with small offsets and over both strands, and summing over a few neighbouring output bins, therefore removes a source of variation that is an artefact of the implementation rather than a property of the sequence, which both reduces variance and prevents a model from being unfairly penalised or flattered by where its grid happens to fall. It is also a fairness requirement in a comparison, since models differ in how sensitive they are to these shifts, and reporting single-offset predictions would conflate that sensitivity with accuracy. The same instability is why attribution analyses in these models must be checked across offsets and seeds before any feature is interpreted.

**Grading keywords:** models are not exactly shift- or strand-equivariant although the biology is, because of binning grids and no symmetry constraint (0.75); averaging over offsets, strands and neighbouring bins removes an implementation artefact and reduces variance (0.75); fairness, since models differ in shift sensitivity (0.5); the same instability affects attributions (0.25).

</details>

**Q7.** If bigger receptive fields are not the reason newer models improve, what is?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The paper's evidence is that most of Enformer's explained variance comes from the sequence immediately around the transcription start site and that the distal two-thirds of its window contribute little, with no systematic decay of predicted effect with distance for distal expression quantitative trait loci, which means the nominal window is not what is delivering the gains. The alternative explanations are that newer models have far more parameters and therefore more capacity to fit promoter grammar in detail; that attention, even when used over a modest effective range, mixes information in a content-dependent way that dilated convolutions cannot, which may improve local modelling rather than extend range; and that the training data changed, with more tracks, more assay types and in Basenji2 multiple species, which both increases effective sample size and regularises against genome-specific memorisation. A fourth possibility is improved training procedure, including augmentation over shifts and strands and better optimisation. Distinguishing these requires ablations that vary one factor at a time at matched parameter count and training budget, which is the same methodological demand that recurs throughout the course, and in its absence the honest statement is that the source of the improvement is not established.

**Grading keywords:** states the evidence, proximal signal dominance and no distance trend (0.75); candidate causes, parameter count, content-dependent mixing by attention improving local modelling, and richer multi-track multi-species data (0.75); training procedure and augmentation (0.25); resolution requires one-factor-at-a-time ablations at matched budget (0.5).

</details>

**Q8.** A model reports strong GTEx performance. What do you conclude about its usefulness for variant interpretation?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Very little on its own, because predicting expression across genes and predicting the effect of a sequence change on one gene are different tasks. Performance across held-out genes is largely a between-gene comparison, and genes differ systematically in many correlated features such as GC content, CpG-island status, gene family, promoter architecture and chromatin context, so a model can rank genes well by exploiting correlates that are not causal and that are unchanged by any individual variant. Variant interpretation instead requires within-locus sensitivity, namely that changing a base changes the prediction by the right amount in the right direction, and the paper shows these can come apart: Enformer performs well on observational expression and on promoter interventions yet substantially underestimates measured distal enhancer effects. The appropriate evidence is therefore interventional, from saturation mutagenesis, reporter assays and CRISPR interference, reported separately for promoter-proximal and distal elements since performance differs sharply between them, and with calibration as well as correlation since underestimating effect sizes by a large factor matters for interpretation even when the ranking is right. My conclusion would be that strong GTEx performance is necessary but far from sufficient, and I would ask for the interventional results before using the model to prioritise variants.

**Grading keywords:** between-gene prediction can exploit non-causal correlates unchanged by any variant (0.75); variant interpretation needs within-locus sensitivity, and the two come apart in this paper (0.75); demand interventional evidence stratified by proximal versus distal (0.5); calibration as well as correlation, since effect sizes are underestimated (0.5).

</details>

**Q9.** Design the training scheme you would use to fix the distal problem.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Since the diagnosis is that distal positive examples are vanishingly rare in observational training data, the remedy must change the data or the objective rather than the receptive field. I would fine-tune or co-train on interventional measurements in which distal effects are directly observed, principally CRISPR interference enhancer screens, where each example is an element whose silencing changed a named gene's expression by a measured amount, together with enhancer-promoter reporter assays such as the Bergman design which explicitly apportion activity between the two components; those data supply distal positives that the genome's observational signal does not. I would reweight the objective so that distal examples are not swamped, and augment by constructing inputs in which a known enhancer is moved to a range of distances, which creates distal positives synthetically while holding the element constant. To prevent the model from satisfying the loss through the promoter alone I would add an auxiliary objective that predicts the measured enhancer contribution separately from the promoter contribution, so that apportioning variance correctly is itself rewarded. Evaluation must then be interventional and distance-stratified, reporting effect-size calibration and not only correlation, with held-out loci and held-out enhancer-gene pairs, and with the explicit check that the model's predicted effect no longer collapses with distance. I would also report, as a diagnostic throughout training, the fraction of prediction variance attributable to the promoter window, since that was the statistic that exposed the problem in the first place.

**Grading keywords:** co-train or fine-tune on CRISPRi screens and enhancer-promoter reporter data to supply distal positives (0.75); reweight and augment by relocating known enhancers to a range of distances (0.75); auxiliary objective apportioning promoter and enhancer contributions (0.5); interventional distance-stratified evaluation with calibration on held-out pairs (0.5); monitor the promoter share of prediction variance as a diagnostic (0.25).

</details>
