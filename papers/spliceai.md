# SpliceAI: Predicting Splicing from Primary Sequence with Deep Learning

**Paper:** Jaganathan, K., Kyriazopoulou Panagiotopoulou, S., McRae, J. F. *et al.* "Predicting splicing from primary sequence with deep learning." *Cell* 176, 535–548 (2019). [doi:10.1016/j.cell.2018.12.015](https://doi.org/10.1016/j.cell.2018.12.015)
**Lecture link:** Splicing; the single-modality specialist that [AlphaGenome](papers/alphagenome.md) and [Borzoi](papers/borzoi.md) are benchmarked against. Architecturally a cousin of [Basenji](papers/basenji.md) (dilated residual convolutions).
**Keywords:** splicing, splice donor, splice acceptor, GT-AG, branch point, polypyrimidine tract, 10 kb context, dilated residual convolutions, per-nucleotide classification, top-k accuracy, delta score, acceptor gain, acceptor loss, donor gain, donor loss, cryptic splice site, exon skipping, intron retention, de novo variants, autism, intellectual disability, RNA-seq validation, GTEx

> **TL;DR.** SpliceAI predicts, **for every nucleotide**, the probability that it is a splice **acceptor**, a splice **donor**, or neither, from **10,000 nt of flanking sequence** processed by a stack of **dilated residual convolutions**. With that much context it reaches roughly **95% top-k accuracy** on held-out genes, far above earlier methods, because splicing depends on long-range context (exon and intron length, competing sites) and not only on the local consensus motif. Variants are scored by **four delta scores** — acceptor/donor gain and loss — computed as the maximum change in predicted probability within a window around the variant, which made it the standard tool for finding **cryptic splice variants** in rare disease.

---

## 1. Background: why splicing is hard to predict

Pre-mRNA splicing removes introns and joins exons. The core signals are weak: the donor site consensus is essentially **GT** plus a few degenerate positions, the acceptor is **AG** preceded by a polypyrimidine tract and a branch point. The genome contains millions of sequences matching these consensus patterns, yet only a small minority are used. What distinguishes a real splice site from a decoy is **context**: exon and intron lengths, the presence of competing sites, splicing enhancers and silencers bound by SR proteins and hnRNPs, nucleosome positioning and secondary structure, spread over kilobases.

Earlier predictors used short windows and hand-crafted features, and consequently could identify consensus motifs but not which ones are used. SpliceAI's bet is that the missing ingredient is simply **context length**, and the paper's clearest result is the monotone improvement in accuracy as the input window grows from 80 nt to 400 nt to 2,000 nt to 10,000 nt.

## 2. Inputs → outputs

| | Content |
|---|---|
| Input | One-hot pre-mRNA (genomic) sequence; **5,000 nt of flanking context on each side** of the position being annotated, i.e. a 10 kb receptive field |
| Output | For **each nucleotide**, a 3-way softmax: P(acceptor), P(donor), P(neither) |
| Architecture | 32 **dilated residual convolution** blocks, grouped so that dilation increases to cover 10 kb; no pooling, so resolution stays at 1 nt |
| Training labels | Canonical GENCODE transcripts: each annotated exon start is an acceptor, each exon end a donor |
| Split | Held-out **genes and chromosomes**, with paralogues excluded, so that a test gene's family cannot leak into training |

🧮 **Why 1 nt resolution with no pooling?** A splice site is a single phosphodiester bond. Shifting a predicted donor by two nucleotides changes the reading frame and therefore the protein. Pooling to 32 or 128 bp bins, as in coverage models, loses exactly the quantity of interest, which is why SpliceAI keeps full resolution throughout and pays for context with dilation instead of pooling.

## 3. Evaluation metric: top-k accuracy

With roughly one splice site every few thousand nucleotides, the positive class is about 0.1% of positions, so accuracy and AUROC are uninformative. SpliceAI reports **top-k accuracy**: if a test set contains $k$ true splice sites, take the model's $k$ highest-scoring positions and report the fraction of true sites among them. This is equivalent to **precision at a recall-matched threshold** and is the natural metric when the number of positives is known.

⚖️ **Why this metric and not AUPRC?** Top-k accuracy answers the operational question — if I accept exactly as many predictions as there are true sites, how many are right — in one number that is comparable across genes and models. It is less informative about the whole precision–recall trade-off, so AUPRC is the right complement, and both are preferable to AUROC here.

## 4. Variant scoring: the four delta scores

For a variant, the reference and alternative sequences are both scored, and within a window around the variant (default ±50 nt, extendable to 10 kb) the model reports:

| Score | Definition | Biological meaning |
|---|---|---|
| **DS_AG** (acceptor gain) | Largest increase in acceptor probability at any position | A new cryptic acceptor is created |
| **DS_AL** (acceptor loss) | Largest decrease in acceptor probability | An existing acceptor is weakened or abolished |
| **DS_DG** (donor gain) | Largest increase in donor probability | A new cryptic donor is created |
| **DS_DL** (donor loss) | Largest decrease in donor probability | An existing donor is weakened or abolished |

The headline delta score is the maximum of the four, and the accompanying positions say **where** the gained or lost site lies, which lets the predicted consequence (exon skipping, intron retention, use of a cryptic site shifting the frame) be worked out.

⚖️ **Why max within a window rather than the change at the variant position?** The variant usually does not sit on the splice site it affects: a deep-intronic change can create a new donor 30 nt away, or disrupt a silencer and thereby activate a site further off. Taking a maximum over a window captures this, at the price of multiple testing across positions, which is why a window must be specified and why larger windows raise background scores.

## 5. Validation

- **Held-out genes:** roughly 95% top-k accuracy for canonical sites, with accuracy rising steeply with context length.
- **RNA-seq validation:** predicted cryptic splice variants were checked against GTEx RNA-seq, where variant carriers show the predicted aberrant junctions, and a substantial fraction of high-scoring variants validated.
- **Rare disease:** applied to **de novo variants** in patients with autism spectrum disorder and intellectual disability, where predicted cryptic splice-disrupting variants are enriched in cases over controls, and the enrichment implies that cryptic splicing accounts for a meaningful share of previously unexplained cases.
- Tissue-specific splicing is **not** modelled: the predictions are of canonical splicing, one answer per sequence.

## 6. Limitations

- **No tissue or condition specificity:** one prediction per sequence, whereas real splicing is cell-type- and condition-dependent (the gap Borzoi's coverage model partially addresses).
- **Canonical-transcript labels:** alternative isoforms, weak sites and non-canonical splicing are under-represented in training, so predictions are biased toward the dominant isoform.
- Predicts **site usage probability**, not quantitative inclusion levels (PSI), so the magnitude of an effect on isoform ratios is not given directly.
- Delta scores depend on the chosen **window size**, and comparability across studies requires reporting it.
- Deep-intronic and long-range regulatory effects beyond the 10 kb receptive field are missed.
- Performance for indels and complex variants is weaker than for substitutions.
- A predicted splice change is still a prediction: for clinical use, RNA evidence from the patient remains the standard.

## 7. Exam-style questions

**Q1.** State SpliceAI's input, output and resolution.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The input is one-hot encoded genomic sequence with five thousand nucleotides of flanking context on each side of the region being annotated, giving a receptive field of ten thousand nucleotides. The output is, for every single nucleotide, a three-way probability distribution over the labels splice acceptor, splice donor and neither. The resolution is therefore one nucleotide throughout, with no pooling anywhere in the network, which is achieved by using dilated residual convolutions to reach the long context instead of downsampling.

**Grading keywords:** 10 kb context, 5 kb either side, one-hot (0.5); per-nucleotide three-way acceptor/donor/neither output (0.5); single-nucleotide resolution with no pooling, dilation for context (0.5).

</details>

**Q2.** Why does SpliceAI avoid pooling, unlike Basenji or Borzoi?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** A splice site is a single bond between two nucleotides, and the biological consequence of using a site two nucleotides away from the true one is a frameshift, so the quantity to be predicted is intrinsically defined at single-base resolution and any binning destroys it. Coverage models such as Basenji and Borzoi predict read density, which is a smooth quantity whose informative variation occurs over tens to hundreds of bases, so pooling to thirty-two or one hundred and twenty-eight base pair bins loses comparatively little while saving a great deal of computation. SpliceAI therefore obtains its long context from stacked dilated convolutions, whose receptive field grows exponentially with depth without any downsampling, and keeps a prediction for every nucleotide.

**Grading keywords:** splice site is a single position, frameshift consequence (0.75); coverage is smooth so binning is acceptable there (0.5); dilation gives context without pooling (0.25).

</details>

**Q3.** Define the four delta scores and say what each indicates.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The reference and alternative sequences are each scored, and within a window around the variant four quantities are extracted. Acceptor gain is the largest increase in predicted acceptor probability at any position, indicating that a new cryptic acceptor site has been created. Acceptor loss is the largest decrease in acceptor probability, indicating that an existing acceptor has been weakened or abolished. Donor gain and donor loss are the corresponding quantities for donor sites, indicating creation of a cryptic donor and weakening or loss of an existing donor respectively. Each score comes with the position at which the change occurs, so the predicted molecular consequence, such as exon skipping, intron retention or use of a frame-shifting cryptic site, can be inferred.

**Grading keywords:** all four defined as max increase or decrease in the respective probability (1); interpretation of gain as cryptic site and loss as disruption (0.5); positions reported alongside, enabling consequence inference (0.25).

</details>

**Q4.** Why is top-k accuracy used instead of accuracy or AUROC?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Splice sites occupy on the order of one in a few thousand nucleotide positions, so the negative class overwhelms the positive class and both plain accuracy and the area under the receiver operating characteristic curve are nearly saturated by correctly classifying negatives, which makes them unable to distinguish a useful model from a poor one. Top-k accuracy instead exploits the fact that the number of true sites in a test set is known: the model's k highest-scoring positions are taken, where k is that number, and the fraction of genuine splice sites among them is reported, which is precision at a recall-matched threshold and directly answers the operational question of how many of the predictions one would act on are correct. It is also comparable across genes and models, although it should be complemented by the area under the precision–recall curve to describe the full trade-off.

**Grading keywords:** extreme imbalance makes accuracy and AUROC uninformative (0.75); definition of top-k as precision at recall-matched threshold using known k (0.5); comparability, with AUPRC as complement (0.25).

</details>

**Q5.** The paper shows accuracy increasing with context from 80 nt to 10,000 nt. What does this tell us about splicing biology?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** It shows that the local consensus motif is far from sufficient to determine whether a site is used, since a model with only eighty nucleotides of context already sees the entire donor or acceptor consensus yet performs much worse than one with ten kilobases. The additional accuracy must come from longer-range determinants: exon and intron length, which strongly influence recognition, the presence and relative strength of competing sites that the spliceosome chooses among, and splicing enhancer and silencer elements bound by SR proteins and hnRNPs that lie tens to hundreds of nucleotides away. In other words the genome contains millions of consensus-matching decoys, and what separates a used site from a decoy is its context, which is why context length rather than architectural novelty was the decisive factor.

**Grading keywords:** consensus motif alone insufficient, decoys abundant (0.75); exon/intron length and competing sites (0.5); enhancers and silencers at distance (0.5).

</details>

**Q6.** Delta scores take a maximum over a window around the variant. Justify this and state the cost.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** A variant very often does not lie on the splice site whose use it changes: a deep-intronic substitution can create a new donor several tens of nucleotides away, and a variant in a splicing silencer can activate a site further still, so evaluating the change in predicted probability only at the variant's own position would miss most real effects. Taking the largest change at any position within a window around the variant captures these displaced consequences and additionally reports where the affected site lies. The cost is an implicit multiple-testing problem, because the maximum over many positions has a higher expected value than the change at a single position, so background scores rise as the window grows and scores computed with different window sizes are not comparable; the window must therefore be reported, and thresholds calibrated for it.

**Grading keywords:** variant is usually not at the affected site, cryptic sites and silencers (0.75); maximum captures displaced effects and localises them (0.25); multiple testing raises background, window-dependent and must be reported (0.75).

</details>

**Q7.** SpliceAI has no tissue specificity. Explain the consequence for interpreting a predicted cryptic splice variant, and how a coverage model such as Borzoi changes the picture.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Because the model outputs a single probability per position regardless of cellular context, a high delta score states that the sequence can support a changed splicing outcome but not whether that outcome occurs in the tissue relevant to the patient's phenotype, nor what fraction of transcripts is affected; a variant that strongly rewires splicing in one tissue and not in another receives the same score. Borzoi instead predicts RNA-seq coverage for each of many tissue-specific tracks, so it can in principle report a tissue-resolved, quantitative change in exon and intron coverage, from which splicing scores such as the exon-to-intron coverage ratio are derived. In practice the authors of Borzoi report that most tissue-specific alternative splicing is not captured and predictions tend toward the average RNA-seq shape, so the improvement is real but partial, and tissue-relevant RNA evidence from the patient remains the standard for clinical interpretation.

**Grading keywords:** one score regardless of tissue, no quantitative inclusion level (0.75); Borzoi's tissue-specific coverage and derived splicing scores (0.5); Borzoi's own admission of limited tissue-specific splicing, RNA evidence still needed (0.5).

</details>

**Q8.** A clinical variant has a high donor-loss score. Set out a complete reasoning chain from prediction to clinical interpretation, including what could invalidate it.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** I would first check that the lost donor is an annotated, used site in a transcript that matters for the gene's function, and inspect the reported position to determine the likely consequence, for example skipping of the downstream exon or retention of the intron, and whether that consequence shifts the reading frame and introduces a premature stop codon, which would make nonsense-mediated decay and loss of function likely. I would then confirm that the gene's loss of function is an established mechanism for the patient's phenotype, check the variant's frequency in population databases since a common variant with a dramatic predicted effect is usually a prediction error, and look for the same or equivalent variants in clinical databases. Validation requires RNA from a tissue in which the gene is expressed, ideally the patient's own, assayed by RNA sequencing or a reverse-transcription assay to demonstrate the predicted junction change, or failing that a minigene splicing assay. The interpretation would be invalidated if the affected donor is not used in the relevant tissue, if a nearby alternative donor rescues the splice with the frame preserved, if the window used for the delta score was large enough that the score reflects a distant unrelated site, or if RNA from the patient shows normal splicing.

**Grading keywords:** check site usage and predicted consequence including frame and NMD (0.75); gene-level mechanism, population frequency, databases (0.5); RNA or minigene validation (0.5); explicit invalidating scenarios including rescue and window artefacts (0.5).

</details>

**Q9.** AlphaGenome reports a splice-site classification auPRC of 0.79, about 1% better than DeltaSplice, while being a generalist model. Discuss what this comparison does and does not establish.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** It establishes that a single model trained jointly on eleven modalities over a megabase of context can match a dedicated splicing specialist on the specialist's own task, which is a meaningful claim about multi-task learning, since the usual expectation is that generalists pay a tax relative to specialists; it also means a user no longer needs to run separate models for separate questions about the same variant. It does not establish that AlphaGenome is better at splicing in any practically important sense, because a one per cent relative improvement on a metric already near its ceiling is within the range that could be produced by differences in the evaluation set, in how sites were defined, in which transcripts were treated as canonical, or by the fact that the authors of the new model chose the comparison; nor does it speak to the quantities users often care about, namely tissue-specific inclusion levels and performance on indels and deep-intronic variants. A fair assessment would require identical held-out genes and paralogue filtering for both models, confidence intervals from bootstrapping, a paired test on the same variants, and stratification by variant class and by distance from the annotated site.

**Grading keywords:** generalist matching a specialist is the real claim, single model for many questions (0.75); 1% near the ceiling is not practically decisive, evaluation choices and author bias (0.75); what fair comparison requires: identical splits, CIs, paired tests, stratification (0.5).

</details>
