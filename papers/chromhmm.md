# ChromHMM: Chromatin-State Discovery with Hidden Markov Models

**Papers:** Ernst, J. & Kellis, M. "ChromHMM: automating chromatin-state discovery and characterization." *Nature Methods* 9, 215–216 (2012). [doi:10.1038/nmeth.1906](https://doi.org/10.1038/nmeth.1906) · Earlier model: Ernst & Kellis, *Nature Biotechnology* 28, 817–825 (2010) · Roadmap application: Ernst *et al.*, *Nature* 473, 43–49 (2011) · Protocol: Ernst & Kellis, *Nature Protocols* 12, 2478–2492 (2017)
**Lecture link:** L4 ("ChromHMM (2012) provided the first solution to this based on Hidden Markov Models"; "Hidden Markov Models (1966!)"). Used downstream by [EpiMap](papers/epimap.md); the unsupervised counterpart of [Sei](papers/sei.md)'s sequence classes.
**Keywords:** hidden Markov model, HMM, emission probabilities, transition probabilities, Baum-Welch, expectation maximisation, forward-backward, Viterbi, posterior decoding, binarisation, Poisson background, multivariate HMM, chromatin states, promoter, enhancer, transcription, Polycomb, heterochromatin, model selection, number of states, genome annotation, concatenated versus stacked models

**Recent (2025–26):** [GET](papers/get.md), [single-cell epigenome foundation models](papers/scatac-foundation-models.md).


> **TL;DR.** Dozens of histone marks per cell type are impossible to read track by track, but they recur in a small number of **combinations**. ChromHMM models the genome as a sequence of 200 bp bins emitted by a **multivariate hidden Markov model**: each hidden state has a characteristic probability of each mark being present, and states have transition probabilities between adjacent bins. Fitting it with **Baum-Welch** and decoding the genome gives a compact annotation — promoter, enhancer, transcribed, repressed, heterochromatin — that is learned without labels and is comparable across cell types.

---

## 1. Background: the combinatorial code

Individual histone modifications are suggestive rather than decisive: H3K4me3 marks active promoters, H3K4me1 marks enhancers, H3K36me3 marks transcribed gene bodies, H3K27ac marks active elements, H3K27me3 marks Polycomb repression, H3K9me3 marks heterochromatin. In practice these overlap and combine, and what defines an element is the **combination** present. With $M$ marks there are $2^M$ possible combinations, so the practical question is which handful actually occur and recur.

**Why an HMM is the right tool.** Two structural facts make this a sequence-labelling problem rather than a clustering problem. First, chromatin state is **spatially correlated**: adjacent bins usually share a state, and elements span many bins. Second, there is **grammar**: an active promoter state is typically flanked by a transcribed state downstream, so transitions are informative. An HMM encodes exactly these two things — emissions (which marks a state shows) and transitions (which state tends to follow which).

## 2. Inputs → outputs

| | Content |
|---|---|
| Input | Aligned ChIP-seq reads for $M$ marks in one or more cell types; the genome is divided into **200 bp bins** |
| Binarisation | Each mark in each bin is reduced to **present/absent** by comparing its read count to a **Poisson background** derived from the genome-wide rate (and from an input/control track where available), at a fixed p-value threshold |
| Model | A multivariate HMM with $K$ hidden states; emission parameter $p_{k,m}$ = probability that mark $m$ is present in state $k$; transition matrix $A$ over states |
| Output | For each bin, the most likely state (Viterbi) or posterior state probabilities; a browser-ready segmentation; emission and transition heat maps; enrichment of each state for genomic features |

🧮 **The emission model.** Conditional on being in state $k$, the marks in a bin are assumed **independent Bernoulli**: $P(\text{observation} \mid k) = \prod_{m=1}^{M} p_{k,m}^{x_m}(1-p_{k,m})^{1-x_m}$. This is the naive-Bayes assumption. It is wrong in detail, since marks co-occur for reasons beyond the state, but it keeps the parameter count linear in $M$ rather than exponential, which is what makes the model fittable and interpretable.

⚖️ **Why binarise?** Binarising discards quantitative signal and therefore some information about element strength. In exchange it removes the need to model each assay's dynamic range, depth and noise distribution, makes states comparable across experiments and laboratories, and keeps emissions to one parameter per mark per state. Quantitative extensions exist (for example ChromHMM's newer counts-based emissions, and models such as Segway that work on continuous signal), and the usual critique of a ChromHMM annotation is precisely that a weak enhancer and a strong one can receive the same label.

## 3. Learning and decoding

- **Learning:** parameters are fitted by **Baum-Welch**, the expectation-maximisation algorithm for HMMs. The E-step runs the **forward-backward** algorithm to compute posterior probabilities of each state at each bin and of each transition; the M-step re-estimates emissions and transitions as weighted frequencies. Initialisation is random with multiple restarts, since the likelihood is non-convex.
- **Decoding:** **Viterbi** gives the single most likely state path (used for the browser segmentation); **posterior decoding** gives per-bin state probabilities (used when uncertainty matters).
- **Multiple cell types:** in the *concatenated* approach the genomes of all cell types are concatenated and one model with shared parameters is learned, so state definitions are identical across cell types and segmentations are directly comparable. In the *stacked* approach marks from all cell types are treated as separate features of one genome, which captures cross-cell-type patterns but gives states that are not per-cell-type annotations.

## 4. Choosing the number of states

$K$ is a modelling choice, not an estimate. More states fit better in likelihood but fragment interpretable biology into near-duplicates. The paper's practical procedure is to train models over a range of $K$, measure how much each model's states can be recovered from a larger model's states (and the gain in likelihood on held-out data), and choose the smallest $K$ that captures the biologically distinguishable patterns — in the canonical Roadmap application this gave a core 15-state model, with larger models used for finer questions. The standard exam point is that **$K$ is selected for interpretability, so the resulting states are a convenient vocabulary rather than discovered biological truth.**

## 5. Validation: what makes a state believable

Because learning is unsupervised, states are validated by **external enrichment**: the promoter-like state should be enriched at annotated transcription start sites and CpG islands, the transcribed state over gene bodies and correlated with expression, enhancer states at distal conserved elements and at experimentally validated enhancers, and the Polycomb state at developmental regulator genes. States are also checked for enrichment of **GWAS variants** in trait-relevant cell types, which is the basis of the later use of chromatin states for variant interpretation.

## 6. Limitations

- **Binarisation** discards strength, so state labels do not distinguish weak from strong elements.
- **Independent-emission (naive Bayes)** assumption is biologically false; correlated marks are double counted as evidence.
- **Fixed 200 bp bins** and a first-order Markov chain impose a geometric length distribution on states, which fits broad domains poorly.
- **$K$ is arbitrary** and states are named by human inspection, so the vocabulary is not reproducible across studies without using the published model.
- **Annotation is not function:** a state label is a summary of correlated marks, not a demonstration that the element regulates anything, and no target gene is assigned.
- Missing marks are a practical problem; this is what motivated the imputation step in [EpiMap](papers/epimap.md).
- Results depend on peak-calling and background modelling choices upstream.

## 7. Exam-style questions

**Q1.** What are the hidden states, the observations, and the two parameter sets of a ChromHMM model?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The hidden states are chromatin states, that is unobserved categories such as active promoter, enhancer, transcribed region, Polycomb-repressed region or heterochromatin, assigned one per genomic bin. The observations are, for each two-hundred-base-pair bin, a binary vector recording for every profiled histone mark whether that mark is present or absent in that bin. The two parameter sets are the emission probabilities, one per state and mark, giving the probability that the mark is observed when the bin is in that state, and the transition probabilities, giving for each pair of states the probability that a bin in the first state is followed by a bin in the second.

**Grading keywords:** hidden states are chromatin states per bin (0.5); observations are binary mark vectors per 200 bp bin (0.5); emissions per state and mark, transitions between adjacent bins (0.5).

</details>

**Q2.** Why is an HMM used rather than simply clustering the mark vectors of each bin?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Clustering treats every bin as an independent observation, whereas chromatin state is strongly correlated along the genome: real elements span many consecutive bins, and the state of a bin is highly predictive of the state of its neighbour. A hidden Markov model captures this through its transition probabilities, which both smooths the segmentation, so that a single noisy bin does not break an element in two, and captures regulatory grammar, for example that an active promoter state is typically followed by a transcribed state downstream. The result is a segmentation into contiguous elements rather than a noisy per-bin label assignment.

**Grading keywords:** clustering assumes independent bins (0.5); spatial correlation and element length (0.5); transitions give smoothing and grammar (0.5).

</details>

**Q3.** State the emission likelihood of one bin given a state and name the assumption it makes.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Given that a bin is in state k, the probability of the observed binary mark vector is the product over marks of the emission probability raised to the power of the indicator that the mark is present, times one minus that probability raised to the power of the indicator that it is absent, that is a product of independent Bernoulli terms. The assumption is conditional independence of the marks given the state, the naive Bayes assumption, which is biologically false because marks co-occur for reasons beyond the state they define, but which keeps the number of parameters linear rather than exponential in the number of marks and makes the emission matrix directly interpretable as one probability per mark per state.

**Grading keywords:** product of Bernoulli terms over marks (0.75); conditional independence / naive Bayes (0.5); false but keeps parameters linear and interpretable (0.25).

</details>

**Q4.** Explain the role of Baum-Welch, forward-backward and Viterbi in a ChromHMM analysis.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Baum-Welch is the expectation-maximisation procedure that fits the model's parameters without labels: in the expectation step it uses the forward-backward algorithm to compute, for every bin, the posterior probability of each state and of each state-to-state transition given the whole observed sequence, and in the maximisation step it re-estimates the emission and transition parameters as the corresponding weighted frequencies, iterating until convergence. Forward-backward is therefore the inference engine inside learning, and it is also used afterwards for posterior decoding when per-bin state probabilities and their uncertainty are wanted. Viterbi is used at annotation time to compute the single most likely state path through the genome, which is what produces the contiguous browser segmentation.

**Grading keywords:** Baum-Welch is EM for HMMs, iterates to fit emissions and transitions (0.5); forward-backward computes posteriors in the E-step and for posterior decoding (0.5); Viterbi gives the single best path for the segmentation (0.5).

</details>

**Q5.** Binarisation is a central choice. Give the cost, the benefit, and one situation where the cost bites.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The cost is loss of quantitative information: reducing each mark in each bin to present or absent discards how strong the signal is, so a weak and a strong enhancer carrying the same marks receive the same state label. The benefit is robustness and comparability, because thresholding against a Poisson background removes the need to model each experiment's sequencing depth, dynamic range and noise distribution, and makes states transferable across datasets and laboratories, while keeping the emission model to a single parameter per mark per state. The cost bites whenever the question is about magnitude rather than category, for example comparing enhancer activity between two conditions, ranking candidate enhancers for follow-up, or detecting a quantitative loss of H3K27ac in disease, all of which require the underlying signal or a counts-based emission model rather than a categorical state label.

**Grading keywords:** loses strength, weak and strong elements share a label (0.75); robustness, cross-experiment comparability, few parameters (0.5); concrete failure case requiring magnitude (0.5).

</details>

**Q6.** How is the number of states chosen, and what follows for how a 15-state annotation should be interpreted?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The number of states is not estimated from the data as a true quantity but chosen by the analyst: models are trained across a range of state numbers, the gain in held-out likelihood and the extent to which the states of a smaller model can be recovered from those of a larger one are examined, and the smallest number that still separates the biologically distinguishable mark combinations is selected, with larger models retained for finer questions. It follows that a fifteen-state annotation is a deliberately coarse, interpretable vocabulary rather than a discovery that the genome contains exactly fifteen kinds of chromatin: the states are reproducible and useful summaries, but their number and boundaries would change with a different choice, and comparisons across studies are only meaningful if the same published model is applied.

**Grading keywords:** trained over a range, chosen for interpretability using likelihood and recoverability (0.75); states are a vocabulary, not a count of biological kinds (0.75).

</details>

**Q7.** Compare ChromHMM's chromatin states with Sei's sequence classes: what is each derived from, and what can each do that the other cannot?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** ChromHMM states are learned from measured histone-mark data in a specific cell type, so they describe what is actually happening at a locus in that sample and require those experiments to have been performed, whereas Sei's sequence classes are learned by clustering the predictions of a sequence-based neural network across tens of millions of genomic windows, so they describe what the sequence encodes and are available for any sequence, including mutated or synthetic sequence. ChromHMM can therefore reflect the cell's current state including influences that are not sequence-encoded, such as signalling-dependent marks, which Sei cannot, while Sei can be queried counterfactually with an alternative allele to predict how a variant shifts regulatory programmes, which ChromHMM cannot because it has no model of sequence at all and can only report the annotation of the reference locus as measured.

**Grading keywords:** states from measured marks in a sample versus classes from predicted profiles of sequence (0.75); ChromHMM captures non-sequence-encoded state, needs experiments (0.5); Sei supports counterfactual variant queries (0.5).

</details>

**Q8.** A first-order HMM over fixed 200 bp bins imposes a particular distribution on element lengths. State which, why, and what it means in practice.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** In a first-order Markov chain the probability of remaining in a state is constant at each step and independent of how long the state has already persisted, so the number of consecutive bins spent in a state follows a geometric distribution and the implied element length is a geometric number of two-hundred-base-pair bins. This is a poor description of real chromatin, where narrow features such as active promoters are tightly constrained in length while broad domains such as heterochromatin or H3K27me3 blocks extend over tens or hundreds of kilobases, so a single self-transition probability cannot match both. In practice the model compensates by splitting broad features across several similar states or by fragmenting long domains, which is one reason annotations of broad marks look noisier than annotations of narrow ones, and why models with explicit duration distributions or multi-resolution segmentations were later proposed.

**Grading keywords:** memoryless self-transition gives geometric lengths (0.75); mismatch between narrow peaks and broad domains (0.5); consequence: state splitting or fragmentation of domains (0.5).

</details>

**Q9.** Your collaborator segments a new cancer sample with a published 15-state model and reports that a gene is in an "active enhancer" state, concluding that the gene is driven by that enhancer. Give three separate objections and the experiment that resolves each.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The first objection is that a state label is a summary of correlated histone marks and is not evidence of regulation at all, so the element may be marked yet inactive; this is resolved by a reporter assay testing the element's ability to drive expression, or by CRISPR interference at the element with a measurement of the candidate gene's expression. The second objection is that chromatin states carry no information about which gene an element regulates, since enhancers frequently skip the nearest promoter and act over hundreds of kilobases within a domain; this is resolved by contact data such as HiChIP or Capture-C in the same sample, ideally combined with a CRISPR interference screen that links the element to its target by perturbation. The third objection concerns the segmentation itself: a published model trained on reference cell types may not transfer to a tumour with altered mark distributions, missing marks or poor data quality, and binarisation hides whether the signal is weak or strong; this is resolved by checking the input data quality and depth, verifying that the required marks were measured, and re-examining the quantitative signal at the locus rather than the categorical label, with posterior state probabilities rather than the Viterbi call to expose uncertainty.

**Grading keywords:** marks are not function, test by reporter or CRISPRi (0.75); no target-gene assignment, test by contacts plus perturbation (0.75); transfer, missing marks, binarisation and decoding uncertainty, test by data quality and posterior probabilities (0.75).

</details>
