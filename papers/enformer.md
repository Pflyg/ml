# Enformer: Long-Range Interactions for Gene Expression Prediction

**Paper:** Avsec, Ž. *et al.* "Effective gene expression prediction from sequence by integrating long-range interactions." *Nature Methods* 18, 1196–1203 (2021). [doi:10.1038/s41592-021-01252-x](https://doi.org/10.1038/s41592-021-01252-x)
**Lecture link:** L4–L5. **This was the 2022 exam paper.** Background for Borzoi, AlphaGenome and the Karollus benchmark.
**Keywords:** transformer, self-attention, relative positional encoding, 196 kb, 128 bp, CAGE, receptive field 100 kb, Basenji2, enhancer–promoter, CRISPRi, ABC model, eQTL, attention weights, contribution scores

**2026:** [HERMES](papers/hermes.md) — an Enformer-like backbone distilled into a rulebook.


**See also:** [the ABC model and CRISPRi screens](papers/abc-crispri.md) · [DNA language models](papers/dna-language-models.md) — the self-supervised alternative branch.


> **TL;DR.** Enformer replaces Basenji2's dilated convolutions with **transformer layers**, so every 128 bp bin can attend to any other bin in a ~200 kb window. The effective receptive field reaches about 100 kb. It predicts 5,313 human and 1,643 mouse tracks, improves CAGE/expression correlation over Basenji2, and prioritises CRISPRi-validated enhancers competitively with the ABC model, using only sequence.

> **🧭 EXAM USE.** Enformer's improvement over Basenji is **one change**: the upper dilated convolutional layers are replaced by **transformer blocks with relative positional encodings**. Be able to say why that matters — dilation mixes neighbours in a *fixed* pattern regardless of what the sequence contains, whereas attention computes the interaction weights *from the content*, which is what "this enhancer talks to that promoter" requires.

---

## 0. The paper section by section

| Paper section | What it does | Covered in |
|---|---|---|
| **Abstract / Introduction** | Dilated convolutions reach a finite receptive field and combine positions in a content-independent way, so distal enhancer–promoter relationships are poorly captured | §1 |
| **Results 1 — the architecture** | Convolutional stem to 128 bp, then transformer blocks with relative positional encodings over 196,608 bp | §2 |
| **Results 2 — track prediction** | Improved accuracy over Basenji on CAGE and other assays | §3 |
| **Results 3 — variant effects and eQTLs** | Better eQTL prediction, and attribution identifying the enhancers responsible | §3–§4 |
| **Results 4 — interpretation** | Attention maps and attribution used to read out enhancer–promoter relationships | §4 |
| **Discussion** | Attention as the route to long-range regulatory modelling | §5 |

**How the Results work as an argument.** (1) The architectural change is motivated by a specific deficiency of dilation, not by novelty; (2) the change improves prediction; (3) the improvement is largest on the tasks that depend on distal sequence, which is the claim that the mechanism did what it was introduced to do. The critical literature attacks step (3): [Karollus *et al.*](papers/karollus-enhancers.md) found that Enformer draws most of its signal from about a third of its window and that the promoter accounts for roughly 90% of its prediction variance, against measured promoter and enhancer contributions of 54% and 36% — so the long-range mechanism exists but is under-used, and **nominal receptive field is not context used**.

---

## 1. Inputs → outputs

| | Content |
|---|---|
| Input | One-hot DNA **196,608 bp** × 4 (human or mouse head) |
| Trunk | 7 conv + pooling blocks → 1,536 bins of 128 bp → **11 transformer blocks** (multi-head attention, relative positional encodings) |
| Output | Central **896 bins × 128 bp = 114,688 bp**; 5,313 human tracks (CAGE, DNase/ATAC, histone and TF ChIP) / 1,643 mouse |
| Loss | Poisson NLL, multi-task across all tracks and both species |

🧮 Attention on 1,536 tokens: $1536^2\approx2.4$M pairs per head per layer. That is feasible, while 196k tokens at 1 bp would not be.

## 2. Why attention?

- Dilated CNN (Basenji2): fixed, content-independent receptive field of about 20–40 kb.
- Attention: **content-dependent** weights between any pair of positions. An enhancer can directly influence a TSS bin about 100 kb away.
- **Relative positional encodings** (exponential, gamma and central-mask basis functions) encode distance between positions, so the model can learn distance-dependent effects.

## 3. Evaluation

| Task | Metric | Result (vs Basenji2) |
|---|---|---|
| CAGE at TSS, across genes | Pearson r | ≈0.85 vs 0.81 |
| CAGE across cell types (tissue specificity) | Pearson r after removing the gene mean | Improved |
| Enhancer–gene pairs (CRISPRi: Fulco, Gasperini) | AUPRC of contribution scores / attention | Competitive with **ABC** (which uses experimental Hi-C + H3K27ac) |
| eQTL (GTEx, SLDP; fine-mapped classification) | Correlation of signed effects; AUROC | Improved |
| MPRA saturation mutagenesis (CAGI5) | Pearson | Improved, zero-shot |

## 4. Interpretation

Gradient × input, attention weights, and in silico mutagenesis (ISM) highlight enhancers and **insulators (CTCF)**. The model learns that elements beyond a TAD boundary contribute less.

## 5. Limitations (known and from follow-ups)

- **Karollus *et al.* 2023:** in practice Enformer uses mostly the proximal ~⅓ of its window; distal enhancer effects are underestimated.
- **Personal genomes** (Sasse *et al.* / Huang *et al.* 2023): it often gets the *direction* of cross-individual variation wrong.
- 128 bp resolution: no splicing or base-level detail (fixed by Borzoi and AlphaGenome).
- Observational training: predictions are correlational.

## 6. Exam-style questions

**Q1 (2 pts).** Enformer's receptive field is ~100 kb, but Karollus shows little distal influence. Reconcile.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The architecture *can* use distal sequence, but training on observational genome-wide data gives few distal regulatory examples among many candidate elements (class imbalance grows with distance). The loss is dominated by promoter-proximal signal, so learned attention to distal elements is weak. The receptive field is an upper bound, not the effective use. **Keywords:** capacity ≠ use (0.5), class imbalance / few examples (1), promoter-dominated signal (0.5).

</details>

**Q2 (1.5 pts).** Why is comparison with the ABC model notable, and is it fair?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** ABC uses measured H3K27ac/DNase plus Hi-C contact in the cell type, while Enformer uses only sequence, so matching it is impressive. Fairness: Enformer was trained on tracks from K562-type cells used in the CRISPRi screens (cell-type match), and the evaluation set is small and biased toward proximal enhancers. **Keywords:** sequence-only vs experimental inputs (0.5), small biased set / cell-type overlap (1).

</details>

**Q3.** State Enformer's input length, output bins and track counts.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The input is a one-hot encoded DNA sequence of one hundred and ninety-six thousand six hundred and eight base pairs. Internally the sequence is reduced by convolution and pooling to bins of one hundred and twenty-eight base pairs, giving one thousand five hundred and thirty-six bins, of which the central eight hundred and ninety-six are predicted, covering one hundred and fourteen thousand six hundred and eighty-eight base pairs. The model has two output heads, one predicting five thousand three hundred and thirteen human tracks and one predicting one thousand six hundred and forty-three mouse tracks, spanning CAGE, DNase and ATAC accessibility, histone-mark ChIP-seq and transcription-factor ChIP-seq.

**Grading keywords:** 196,608 bp input (0.5); 128 bp bins with 896 predicted bins (0.5); 5,313 human and 1,643 mouse tracks across the named assay types (0.5).

</details>

**Q4.** What do relative positional encodings contribute, and why not absolute positions?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Regulatory biology depends on the distance and direction between two elements, for instance how far an enhancer lies from a transcription start site and on which side, but not on where in a chromosome that pair happens to sit, so the useful inductive bias is translation invariance with distance awareness. Relative positional encodings supply exactly that by making the attention score between two bins depend on their separation through a set of basis functions, in Enformer's case exponential, gamma and central-mask bases, which together allow the model to represent both sharply local and broadly decaying distance dependence. Absolute encodings would instead tie learned behaviour to specific coordinates within the window, so a pattern learned near the window centre would not transfer to the same configuration near the edge, which both wastes capacity and makes predictions sensitive to how the window happens to be placed around a locus.

**Grading keywords:** biology depends on separation and direction, not absolute coordinate (0.75); relative encodings make attention a function of distance, with the basis functions (0.5); absolute encodings break translation invariance and window-placement robustness (0.75).

</details>

**Q5.** How is Enformer evaluated against the ABC model, and what does that comparison show?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Both are evaluated on their ability to identify which enhancer–gene pairs are functional, using CRISPR interference screens, principally those of Fulco and Gasperini, as ground truth, with performance reported as the area under the precision-recall curve for ranking validated pairs. The comparison is notable because the activity-by-contact model is given experimental measurements for the cell type, namely H3K27ac or accessibility to estimate activity and Hi-C to estimate contact, whereas Enformer receives only DNA sequence and derives its ranking from contribution scores or attention. That a sequence-only model is competitive with a model built from the relevant experimental measurements indicates that much of the information in those measurements is predictable from sequence; the comparison should nevertheless be read with care, because Enformer was trained on tracks from the same cell types in which the screens were performed and the validated-pair sets are small and skewed toward promoter-proximal enhancers.

**Grading keywords:** CRISPRi-validated enhancer–gene pairs, AUPRC ranking (0.5); ABC uses measured activity and contact, Enformer only sequence (0.75); competitive performance is notable, with the cell-type overlap and set-size caveats (0.75).

</details>

**Q6.** Enformer is sensitive to small shifts of the input sequence. Why does this matter and how is it handled?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The same locus can be presented in many ways, since the window can be centred anywhere around it, and because the network's pooling imposes a fixed bin grid a shift of a few tens of base pairs changes which bin each regulatory element falls into and can change the prediction appreciably. This matters because an apparent variant effect, or an apparent difference between two loci, can then be an artefact of window placement rather than of biology, and it undermines reproducibility between analyses that happen to tile the genome differently. The standard handling, used in the Karollus benchmark, is to average predictions over several presentations of the same locus, specifically over both strands and over small offsets, and to sum the prediction over a few neighbouring bins rather than reading a single bin, which smooths the grid artefact; reporting the spread across presentations alongside the mean is good practice, since a variant whose predicted effect is smaller than that spread should not be called.

**Grading keywords:** fixed bin grid plus pooling makes placement matter (0.75); artefactual variant effects and poor reproducibility (0.5); average over strands and offsets, sum neighbouring bins, report spread (0.75).

</details>

**Q7.** Enformer improves on Basenji2 at CAGE prediction. Which architectural change is responsible, and what is the evidence that it is not simply the larger receptive field?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The change is the replacement of the upper dilated-convolution layers by transformer blocks with relative positional encodings, so that interactions between bins are computed from their content rather than fixed by the architecture, which in principle lets a specific enhancer act on a specific promoter rather than letting every bin aggregate its neighbourhood in the same way. The evidence that the receptive field alone is not responsible comes from the independent benchmark of Karollus and colleagues, who showed that most of Enformer's explanatory power derives from the sequence immediately around the transcription start site, with the distal two thirds of the input contributing very little, and that the predicted impact of validated distal enhancers is far smaller than the measured impact; they therefore attribute the gains to parameter count, to the multi-task and multi-species training data and to the attention architecture rather than to the nominal window size.

**Grading keywords:** transformer blocks with relative encodings give content-dependent interactions (0.75); Karollus shows proximal dominance and underestimated distal effects (0.75); gains attributed to parameters, data and architecture rather than window size (0.5).

</details>

**Q8.** Enformer predicts human and mouse tracks with a shared trunk. What is gained, and what must be checked?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** A shared trunk trained on both species roughly doubles the effective training data for the sequence representation and forces it to capture regulatory grammar that holds across species rather than species-specific idiosyncrasies, which acts as a strong regulariser and was already shown to help in Basenji 2. What must be checked is that the shared representation is not achieved at the cost of species-specific detail, so one should verify that human performance with the shared trunk exceeds human performance when trained alone, and that improvements are not confined to conserved regions; one should also check that evaluation is not leaking through homology, since orthologous regions in the two genomes are similar, so a held-out human region whose mouse orthologue was in training is not fully held out. The right control is to exclude orthologous regions from the training set of both species when constructing the human test set.

**Grading keywords:** doubles data, forces cross-species grammar, regularises (0.75); check single-species versus joint and whether gains are confined to conserved regions (0.5); homology leakage through orthologous regions, with the exclusion control (0.75).

</details>

**Q9.** Enformer has been reported to predict cross-individual expression differences poorly while predicting cross-gene differences well. Explain this gap and its practical consequence.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The two tasks differ in both the variation being predicted and the training signal. Across genes, expression differs by orders of magnitude and is largely determined by promoter class, CpG content and the general regulatory character of the locus, features that are abundantly represented in the training data because every gene is an example; across individuals, the sequence differences are a handful of common variants against an otherwise identical background, the expression differences are small, and the model was never trained on any example in which the same locus appears with two genotypes and two measured expression values. The model therefore has no mechanism for calibrating the effect of a single variant against a fixed background and tends to predict the locus's average behaviour, which is why reported performance on personal genomes is poor and the direction of effect is often wrong. The practical consequence is that these models should be used to rank candidate variants and to generate mechanistic hypotheses rather than to predict an individual's expression, and that any clinical use requires calibration against measured eQTL effect directions in the relevant tissue plus independent evidence such as allele-specific expression.

**Grading keywords:** between-gene variance is large and well represented, between-individual variance is small and never trained on (0.75); no example of one locus with two genotypes, so predictions revert to locus average (0.75); use for ranking and hypotheses, not individual prediction, with calibration and allele-specific validation (0.5).

</details>

## What Enformer improved, and what improved on it

**Over [Basenji](papers/basenji.md):** the upper dilated residual layers become **transformer blocks with relative positional encodings**, and the context grows from ~131 kb to **196,608 bp** at the same 128 bp resolution.

🧮 **Why attention rather than more dilation.** A dilated convolution mixes each position with its neighbours according to a pattern fixed by the architecture, identical everywhere in the genome and independent of what the sequence contains. Self-attention instead computes the interaction weights from the content itself, so the model can learn "attend to the nearest strong enhancer in this direction" rather than "attend to positions 8,192 bp away". Since an enhancer acts on a *specific* promoter and not on whatever happens to sit at a fixed offset, a content-dependent interaction is what the biology requires. Relative positional encodings keep the mechanism translation-equivariant, which matters because a regulatory relationship depends on the distance between two elements rather than on their absolute coordinates.

**What improved on Enformer:** [Borzoi](papers/borzoi.md) (RNA-seq target, 524 kb, 32 bp, shape + count loss), then [AlphaGenome](papers/alphagenome.md) (1 Mb, 1 bp, 11 modalities, distillation), [Cerberus](papers/cerberus.md) (state-space blocks replacing attention) and [AlphaGenome 2](papers/alphagenome2.md) (conditioning on cell state). See [the lineage page](papers/seq2func-lineage.md).

