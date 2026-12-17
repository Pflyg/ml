# Decima: Cell-Type-Specific Expression from Sequence, Trained on Single Cells

**Paper:** Lal, A., Garfield, D., Biancalani, T., Eraslan, G. *et al.* "Decoding sequence determinants of gene expression in diverse cellular and disease states." bioRxiv [2024.10.09.617507](https://doi.org/10.1101/2024.10.09.617507) (v3, 2025); Genentech. Companion framework: **gReLU**, "a comprehensive framework for DNA sequence modeling and design" (2025). Code: [github.com/Genentech/decima](https://github.com/Genentech/decima)
**Lecture link:** L4 — the **single-cell** turn in sequence-to-function. Direct descendant of [Borzoi](papers/borzoi.md) (initialised from it); compare [scooby](papers/scooby.md) and [Scooby-2](papers/scooby2.md) (also single-cell, but coverage-level), [AlphaGenome 2](papers/alphagenome2.md) (conditions on cell state as input), [GET](papers/get.md) (uses accessibility instead of sequence alone), [the lineage page](papers/seq2func-lineage.md).
**Keywords:** Decima, gReLU, sequence-to-expression, pseudobulk, cell type specific, disease state, Borzoi initialisation, gene mask channel, Poisson loss, multinomial loss, attribution, sc-eQTL, GWAS variant prioritisation, in silico design, cis-regulation, 524288 bp

**2026:** [HERMES](papers/hermes.md) — directly comparable per-gene correlations.


> **🔑 INPUT → OUTPUT**
>
> | | Specification |
> |---|---|
> | **Input** | <cite index="71-1">A 524,288 bp window per gene, encoded as a 5 × 524,288 matrix: one-hot DNA (4 rows) plus a binary gene-body mask (1 row). Negative-strand genes are reverse-complemented. The window starts at least 163,840 bp upstream of the TSS and extends through the gene body and downstream sequence.</cite> |
> | **Output** | <cite index="71-1">log(CPM+1) expression of that one gene across every pseudobulk, i.e. one column of the expression matrix.</cite> <cite index="71-2">The Results report 8,856 pseudobulks; the Methods give 8,848 outputs — a discrepancy in the paper.</cite> |
> | **Shape** | $(5 \times 524{,}288) \rightarrow (\approx 8{,}850,)$ — **one gene in, a vector over cellular contexts out** |
> | **Not an input** | Any assay data. Decima sees sequence only; the cell type is in the *output index*, not the input. |

> **TL;DR.** Borzoi and AlphaGenome predict **assay tracks in bulk-ish cell types** — whatever ENCODE measured. Decima flips the axis: it takes **one gene's sequence** and predicts that gene's expression across **thousands of (cell type, tissue, disease, study) contexts** assembled from single-cell data. <cite index="71-2">Each row is a unique combination of cell type, tissue, disease and study, with counts summed across the cells in that combination, drawn from over 22 million cells across four sources — SCimilarity, a human brain atlas, a skin atlas and a retina atlas — covering 201 cell types, 271 tissues and 82 diseases.</cite> So the model's output space is a *cell atlas* rather than an assay panel, which is what lets it answer "which cell type does this variant act in?" directly.

> **🧭 EXAM USE.** Four things. (1) **The axis flip** — gene-in, contexts-out, versus Borzoi's sequence-in, tracks-out; this is the whole idea. (2) **The gene mask channel**, a one-line architectural change that carries real weight. (3) **The two-part loss** (Poisson on total + multinomial across contexts) and why a multinomial is the right choice. (4) The honest numbers: <cite index="71-5">Pearson 0.80 per pseudobulk but only 0.58 per gene</cite> — know why those differ, it is the most examinable thing on this page.

---

## 0. The paper section by section

| Section | What it does | Where |
|---|---|---|
| **Intro** | <cite index="33-1">Existing models lack the ability to perform these tasks at the resolution of specific cell types or states, so Decima predicts cell-type- and condition-specific expression of a gene from its surrounding DNA sequence</cite> | §1 |
| **Model** | Pseudobulk matrix construction; Borzoi initialisation; gene mask; two-part loss | §2–3 |
| **Results 1** | Prediction accuracy on held-out genes | §4 |
| **Results 2** | Attributions and motif recovery — does it learn regulatory biology? | §5 |
| **Results 3** | sc-eQTLs and GWAS variants — does it transfer to variants? | §6 |
| **Results 4** | Disease-state changes and in silico element design | §7 |
| **Discussion** | Pseudobulking, cis-only, context coverage | §8 |

**How the Results work as an argument.** Accuracy first, because without it nothing follows; then attributions, to show the accuracy comes from regulatory sequence rather than from gene-identity shortcuts; then variants, because that is the application and requires the model to be right about *differences* rather than levels; then disease and design, which are the aspirational uses and are reported with appropriately weak numbers. **The attribution step is load-bearing**: a model predicting a gene's expression vector could score well by learning "this gene is a housekeeping gene" from promoter CpG content alone, so recovering lineage transcription factors at distal elements is what rules that out.

---

## 1. The axis flip

Borzoi takes a sequence window and predicts **tracks along it** — coverage at each position, for each assay and cell type. Decima takes a window centred on **one gene** and predicts **a single number per cellular context**.

🧮 **Why this reorganisation matters, which is the question to be ready for.** Three consequences follow, and they are the reason the paper exists.

**(i) The output space becomes a cell atlas.** Bulk assay panels cover whatever consortia measured — a few hundred cell lines and tissues, heavily biased to what is easy to culture. Single-cell atlases cover <cite index="71-2">201 cell types, 271 tissues and 82 diseases</cite>, including rare cell types and disease states no bulk assay exists for. The resolution of the question you can ask is set by the resolution of the output index.

**(ii) The prediction is directly interpretable as "where does this act?"** With a vector over cell types, a variant's effect is a vector over cell types, so the cell type in which a non-coding variant acts falls out of the prediction rather than requiring a separate analysis. That is exactly what GWAS interpretation needs.

**(iii) The cost: you lose positional resolution.** Borzoi predicts a profile along the sequence, so it can say *where* in the locus signal changes — which is how splicing, polyadenylation and promoter-versus-enhancer effects are distinguished. Decima pools along the length axis and emits one scalar per context, so it says *how much* and *in which cell*, never *where*. **Decima and Borzoi are therefore not competitors but complements**, and a serious analysis uses the pair.

⚖️ **The pseudobulking trade-off, stated honestly by the authors.** <cite index="71-8">Pooling cells into pseudobulks may hide batch effects, continuous cell states and donor-level variation.</cite> Summing counts across the cells of a (cell type, tissue, disease, study) combination means <cite index="71-2">cells from different donors in one study are merged</cite>, so donor-level genetic variation — the very thing an eQTL analysis is about — is averaged away in the training target. And a continuous state (activation, differentiation progress) collapses to whichever discrete label the atlas assigned, which is the same information loss [MrVI](papers/mrvi.md) was built to avoid.

---

## 2. The architecture: a two-line change to Borzoi

<cite index="71-3">Decima is initialised from Borzoi (the PyTorch version via gReLU). The terminal layer is replaced with pooling along the length axis plus a linear layer. One input channel is added to the first convolution to accept the gene mask. Four Decima models are trained, one per Borzoi replicate, and their predictions are averaged.</cite>

🧮 **Why the gene mask channel is not a detail.** The window is 524 kb and contains many genes. Without a marker, the model is given a sequence and asked to predict "the gene's" expression with no way to know which gene is meant — the task is ill-posed. The binary gene-body mask names the target. Making it an **input channel to the first convolution**, rather than, say, a positional crop, means the mask is available to every downstream layer and can modulate how sequence elsewhere in the window is read: the same enhancer can be interpreted differently depending on which gene is being asked about, which is biologically correct because an enhancer's effect is gene-specific. **A crop would instead have forced the model to assume the central gene, discarding the ability to ask about two genes in the same window.**

⚖️ **Why initialise from Borzoi rather than train from scratch.** Borzoi has already learned the generic grammar — motifs, promoter architecture, the distance decay of regulatory influence — from a far larger supervised corpus of coverage tracks than Decima's gene-level targets could provide. With only ~18,000 genes (and only 1,811 held out), the gene-level task is extremely data-poor in the dimension that matters: there are tens of thousands of output values per gene but very few independent genes. **Transfer is therefore not an optimisation convenience but a necessity**, and it means Decima's claims about sequence understanding are partly inherited from Borzoi rather than demonstrated independently — which also makes the test-set discipline essential: <cite index="71-5">the 1,811 held-out test genes do not overlap Borzoi's training or validation regions.</cite>

---

## 3. The loss

<cite index="71-4">Two components: a Poisson loss on the gene's total expression across pseudobulks (weighted 10⁻⁴), and a multinomial loss comparing the true and predicted expression distributions across pseudobulks. This adapts Borzoi's loss, which normally works across sequence positions, to work across pseudobulks for a single gene. Training: 15 epochs, Adam, learning rate 3×10⁻⁵, batch size 4 with gradient accumulation over 5 batches.</cite>

🧮 **Why split total magnitude from distribution — a genuinely elegant choice worth understanding.** A gene's expression vector carries two separable facts: *how much* the gene is expressed overall, and *how that total is distributed* across cell types. These are biologically distinct — a housekeeping gene is high everywhere, a lineage gene is high in one place — and they are predictable from different sequence features, the former largely from promoter strength and the latter from distal elements and motif composition. The multinomial term scores only the **shape** of the distribution, so it is invariant to the total and forces the model to get cell-type *specificity* right; the Poisson term scores the total. **Weighting the Poisson term at 10⁻⁴ says, explicitly, that specificity is what matters and absolute level is almost a nuisance** — which is the correct priority given that the application is "which cell type does this act in?" rather than "what is the TPM?".

⚖️ **The consequence, and the thing to say about the two correlations.** <cite index="71-5">Mean Pearson correlation per pseudobulk is 0.80; per gene it is 0.58.</cite> These measure different things and the gap is structural, not a flaw to be explained away:
- **Per pseudobulk (0.80)** correlates, within one cellular context, the predicted and measured expression *across genes*. It is dominated by the enormous dynamic range between highly and lowly expressed genes, much of which is predictable from promoter features — so it is partly a measure of "can you tell an active promoter from an inactive one", which is easy.
- **Per gene (0.58)** correlates, for one gene, predicted and measured expression *across contexts*. This is the hard and useful quantity: it asks whether the model knows in which cell types this particular gene is on, having removed the between-gene variation entirely.

**Always report and read the per-gene number** for a model of this kind; a per-pseudobulk correlation can look impressive while the model has learned almost nothing about cell-type specificity. The same distinction appears in [Enformer](papers/enformer.md)'s across-gene versus across-individual evaluations and in [Karollus](papers/karollus-enhancers.md)'s critique.

---

## 4–5. Does it learn regulatory biology?

<cite index="71-5">Attributions peak at promoters, and distal cis-regulatory elements also receive high attributions, even over 100 kb away.</cite> <cite index="71-6">Motif analysis recovers lineage transcription factors: RFX, TEAD, p63, GATA6, SOX2 and GRHL in lung epithelium; MYT1L and REST in brain; E2F in cycling regulatory T cells; GATA4/6 and TEAD1 in cardiac fibroblasts.</cite> <cite index="71-5">Cell-type-specific gene classification reaches a mean AUROC of 0.82.</cite>

⚖️ **How much weight this carries.** Recovering the *right* lineage factors in the *right* tissues is strong evidence that the specificity is learned from regulatory sequence rather than from a gene-identity shortcut, and E2F in cycling Tregs is a nice detail because proliferation is a state rather than a type. But attribution is not perturbation: a high attribution says the model uses that sequence, not that the element functions. The appropriate follow-up is the [CRISPRi benchmark](papers/abc-crispri.md), and Decima does not report one — which, given that the distal-enhancer CRISPRi set is precisely where [Cerberus](papers/cerberus.md) and [AlphaGenome 2](papers/alphagenome2.md) stall, is the gap a reviewer would press on.

---

## 6. Variants

| Evaluation | Result |
|---|---|
| **sc-eQTLs** | <cite index="71-6">Decima beats Borzoi in 19 of 21 cell types; effect direction correlates with measured beta at ρ = 0.42, rising to 0.58 after filtering, with 87% direction accuracy among filtered calls.</cite> |
| **GWAS variants** | <cite index="71-6">AUPRC 0.23 versus 0.14 for distance-to-TSS; about 40% of variants score significantly above matched controls.</cite> |

🧮 **Read these numbers carefully, because the framing matters.** Beating Borzoi in 19 of 21 cell types is the key comparison, since Borzoi is the model Decima was initialised from — so the gain is attributable to the single-cell output space rather than to architecture or pretraining, which is as close to a controlled ablation as the paper provides. The GWAS comparison is against **distance-to-TSS**, the trivial baseline, and 0.23 against 0.14 is a real but modest improvement on a baseline that costs nothing; quoting it as "AUPRC 0.23" without the baseline would overstate it. And "about 40% score significantly above matched controls" is the honest way to put it: **most GWAS variants are not explained by the model**, which is consistent with everything else in this part of the field.

---

## 7. Disease and design

<cite index="71-7">Average Pearson correlation of 0.24 between predicted and measured disease-versus-healthy changes across 565 pairs. An in silico fibroblast-targeted element showed 6.84-fold higher predicted expression in disease fibroblasts than other gut cells and 4.31-fold over healthy fibroblasts — these are computational predictions only.</cite>

⚖️ **0.24 is a small number and the paper says so.** <cite index="71-8">Disease signatures are inconsistent across studies, and disease-change prediction is modest.</cite> The reason is structural: a disease-versus-healthy change is a *difference between two contexts*, so it is the small residual after the large cell-type signal is removed, and it is measured in atlases with different patients, protocols and definitions of the disease. This is the same "the interesting quantity is the small residual" problem as [GEARS](papers/gears.md)'s genetic-interaction prediction. The design example is explicitly labelled as unvalidated, which is the correct presentation but means it supports no claim.

---

## 8. Limitations

<cite index="71-8">Pooling cells into pseudobulks may hide batch effects, continuous cell states and donor-level variation. The model captures cis-regulation only, not trans effects. Outputs are limited to the cell type, tissue and disease combinations seen in training, so it cannot transfer to unseen contexts. Disease signatures are inconsistent across studies and disease-change prediction is modest. GWAS and disease results are only moderately accurate, and design results are untested experimentally.</cite>

Add to the authors' list:
- **No positional resolution** — pooling along the length axis discards the profile (§1), so splicing and polyadenylation effects are invisible, which is exactly what Borzoi and AlphaGenome added.
- **The context-coverage limit is severe in practice**: because the output index is fixed, a variant acting in a cell type absent from the atlas cannot be scored at all. This is the same closed-vocabulary problem as [AlphaGenome](papers/alphagenome.md)'s trained cell types, and it is what [AlphaGenome 2](papers/alphagenome2.md)'s conditioning-as-input design exists to escape.
- **No CRISPRi evaluation** (§5).
- **Gains over Borzoi are not decomposed** — the single-cell output space, the gene mask, the new loss and the 4-model ensemble all change at once.
- **A reported inconsistency** in the number of outputs, 8,856 versus 8,848 (§INPUT→OUTPUT), so quote the figure with care.

---

## 9. Exam-style questions

**Q1.** State Decima's input and output precisely, and contrast them with Borzoi's.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Decima's input is a window of five hundred and twenty-four thousand two hundred and eighty-eight base pairs of DNA surrounding one gene, encoded as a five-by-524,288 matrix in which four rows are the one-hot encoded sequence and the fifth is a binary mask marking the gene body; genes on the negative strand are reverse-complemented, and the window begins at least one hundred and sixty-three thousand eight hundred and forty base pairs upstream of the transcription start site and continues through the gene body and downstream sequence. Its output is the expression of that single gene, as log of counts per million plus one, across every pseudobulk context, approximately eight thousand eight hundred and fifty values, which constitutes one column of the pseudobulk expression matrix. No assay data enter the model at any point: the cell type appears in the output index, not in the input. The contrast with Borzoi is an exchange of axes. Borzoi takes a sequence window and predicts coverage tracks along that window for many assays and cell types, so its output is resolved along the genome and it can localise where in a locus signal changes, which is how splicing and polyadenylation effects are detected. Decima pools along the length axis and emits one scalar per cellular context, so it has no positional resolution but far richer coverage of cell types, tissues and disease states. The two are therefore complements rather than competitors: Borzoi answers where in the locus something changes, Decima answers in which cell type and by how much.

**Grading keywords:** 524,288 bp window as a 5 × 524,288 matrix, four one-hot rows plus a gene-body mask, reverse-complemented for negative-strand genes, ≥163,840 bp upstream (0.75); output is one gene's log(CPM+1) across ~8,850 pseudobulks, one column of the matrix (0.5); no assay input, cell type is in the output index (0.25); Borzoi predicts tracks along the sequence, hence positional resolution; Decima pools, hence context breadth instead (0.75); the two are complementary (0.25).

</details>

**Q2.** How was the pseudobulk matrix constructed, and what does pseudobulking cost?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Single-cell and single-nucleus datasets were combined, filtered and aggregated so that each row of the matrix corresponds to a unique combination of cell type, tissue, disease and study, with counts summed across all the cells belonging to that combination; each column corresponds to one gene. The corpus comprises over twenty-two million cells drawn from four sources, namely SCimilarity, a human brain atlas, a skin atlas and a retina atlas, and spans two hundred and one cell types, two hundred and seventy-one tissues and eighty-two diseases. The costs are acknowledged by the authors and are three. Because study is part of the row definition but donor is not, cells from different donors within one study are merged, so donor-level genetic variation is averaged away in the training target, which is awkward given that a central application is expression quantitative trait loci, where donor variation is precisely the signal. Continuous cell states such as activation or differentiation progress collapse onto whichever discrete label the source atlas assigned, which is the same information loss that motivates methods like MrVI. And batch effects can be hidden rather than removed, since summing within a study conflates technical and biological contributions to that study's profile. The deeper structural point is that the resolution of the question the model can answer is set by the resolution of its output index, so anything the pseudobulk definition collapses is permanently outside the model's reach.

**Grading keywords:** rows are (cell type, tissue, disease, study) with counts summed, columns are genes (0.75); >22 million cells from four named sources, 201 cell types, 271 tissues, 82 diseases (0.5); donors merged within a study, awkward for eQTLs (0.5); continuous states collapsed to labels; batch effects hidden (0.5); the output index sets the answerable resolution (0.25).

</details>

**Q3.** Why is the gene-body mask necessary, and why is it an input channel rather than a crop?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** It is necessary because the input window is over half a megabase long and therefore contains many genes, so without a marker the model would be handed a sequence and asked to predict the expression of "the gene" with no means of knowing which gene is intended, making the task ill-posed. The binary mask over the gene body names the target. Implementing it as an additional channel to the first convolution, rather than by cropping the window around the gene, has a specific consequence: the mask is then available to every downstream layer and can modulate how sequence elsewhere in the window is interpreted, so the same distal enhancer can be read differently depending on which gene is being asked about. That is biologically correct, since an enhancer's effect is gene-specific and an element may regulate one gene and not its neighbour. A crop, by contrast, would have forced the assumption that the gene of interest is the central one and would have discarded the ability to query two different genes within the same genomic window, which also means the model could not represent competition between promoters for a shared enhancer. Architecturally the change is minimal, amounting to one extra input channel, which is what allows the model to be initialised from Borzoi with its learned convolutional filters almost entirely intact.

**Grading keywords:** the window contains many genes, so without a marker the task is ill-posed (0.5); the mask names the target gene (0.25); as an input channel it reaches every layer and lets the same enhancer be read gene-specifically, which is biologically right (0.75); a crop would assume the central gene and prevent querying two genes in one window (0.5); minimal change enables Borzoi initialisation (0.25).

</details>

**Q4.** Explain the two-part loss and why the Poisson term is down-weighted.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The loss has a Poisson component on the gene's total expression summed across pseudobulks, weighted by ten to the minus four, and a multinomial component comparing the true and predicted distributions of expression across pseudobulks; this adapts Borzoi's loss, which ordinarily operates across sequence positions, so that it operates across cellular contexts for a single gene instead. The rationale is that a gene's expression vector carries two separable facts, namely how much the gene is expressed in total and how that total is distributed across cell types, and these are biologically distinct, a housekeeping gene being high everywhere while a lineage gene is high in one place, and predictable from different sequence features, the total largely from promoter strength and the distribution from distal elements and motif composition. The multinomial term scores only the shape of the distribution and is therefore invariant to the total, which forces the model to get cell-type specificity right rather than being rewarded for predicting overall abundance. Down-weighting the Poisson term to ten to the minus four is an explicit statement of priority: specificity is what the model is for, and the absolute expression level is treated almost as a nuisance parameter. This is defensible because the intended applications ask in which cell type a variant acts rather than what the transcripts per million are, but it does mean absolute level predictions should not be relied upon, and it partly explains why the per-pseudobulk and per-gene correlations differ as they do.

**Grading keywords:** Poisson on the total at weight 1e-4 plus multinomial across pseudobulks, adapting Borzoi's loss from positions to contexts (0.75); total and distribution are separable biologically and predictable from different features (0.5); the multinomial is invariant to the total, forcing specificity (0.5); the weighting states that specificity matters and level is a nuisance, defensible given the application (0.5).

</details>

**Q5.** Decima reports Pearson 0.80 per pseudobulk and 0.58 per gene. Explain the difference and say which matters.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The two numbers correlate different things and the gap between them is structural rather than a defect. The per-pseudobulk correlation of zero point eight is computed within a single cellular context, correlating predicted against measured expression across genes; it is therefore dominated by the very large dynamic range between highly and lowly expressed genes, much of which is predictable from promoter features such as CpG content, core promoter elements and general accessibility, so the metric substantially measures whether the model can distinguish an active promoter from an inactive one, which is comparatively easy and was already largely solved by earlier models. The per-gene correlation of zero point five eight is computed for a single gene across cellular contexts, asking whether the model knows in which cell types that particular gene is expressed, with all between-gene variation removed by construction. That is the hard quantity and also the useful one, because every intended application — identifying the cell type in which a non-coding variant acts, predicting a disease-associated change, designing a cell-type-specific element — depends on the across-context axis and not on the across-gene axis. The per-gene number should therefore be the one reported and read for a model of this kind, since a strong per-pseudobulk correlation is compatible with the model having learned very little about cell-type specificity. The same distinction recurs elsewhere in the field, in Enformer's across-gene versus across-individual evaluations and in Karollus and colleagues' demonstration that apparently strong aggregate performance can rest on promoter-proximal signal.

**Grading keywords:** per-pseudobulk is across genes within a context, dominated by expressed-versus-unexpressed dynamic range and promoter features (0.75); per-gene is across contexts with between-gene variation removed (0.5); the per-gene axis is what every application needs, so it is the number to read (0.75); a high per-pseudobulk value is compatible with no specificity learned, with the Enformer and Karollus parallels (0.5).

</details>

**Q6.** What evidence is there that Decima learned regulatory biology rather than a shortcut, and what is missing?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The principal evidence is attribution and motif analysis. Attributions peak at promoters but distal cis-regulatory elements also receive high attributions, including elements more than one hundred kilobases away, and motif analysis over the attributed sequence recovers the correct lineage transcription factors in the correct tissues: RFX, TEAD, p63, GATA6, SOX2 and GRHL in lung epithelium, MYT1L and REST in brain, E2F in cycling regulatory T cells, and GATA4, GATA6 and TEAD1 in cardiac fibroblasts. This matters because a model predicting a gene's expression vector could in principle score well by learning gene identity from promoter composition alone, inferring for instance that a CpG-island promoter belongs to a broadly expressed gene, and recovering tissue-appropriate lineage factors at distal positions rules that shortcut out; the recovery of E2F specifically in cycling regulatory T cells is a useful detail because proliferation is a cell state rather than a cell type. What is missing is interventional evidence. An attribution establishes that the model uses a piece of sequence, not that the sequence functions in the cell, and the two can diverge. The appropriate test is a CRISPR interference enhancer screen, where silencing a candidate element gives a causal effect size, and Decima reports none; given that the distal-enhancer CRISPRi benchmark is precisely where Cerberus and AlphaGenome 2 fail to improve, this is the gap a reviewer would press on hardest. A second gap is that the improvement over Borzoi is not decomposed, since the single-cell output space, the gene mask, the new loss and the four-model ensemble all change together.

**Grading keywords:** attributions peak at promoters but include distal elements beyond 100 kb (0.5); correct lineage TFs in correct tissues, with examples, and E2F as a state rather than a type (0.75); the shortcut being ruled out is gene identity from promoter composition (0.5); attribution is not perturbation, so a CRISPRi benchmark is the missing test, as in Cerberus and AlphaGenome 2 (0.75); the Borzoi comparison is not decomposed (0.25).

</details>

**Q7.** Assess the variant results.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** There are two evaluations and they should be read differently. On single-cell expression quantitative trait loci, Decima outperforms Borzoi in nineteen of twenty-one cell types, with the predicted effect direction correlating with the measured effect size at a rank correlation of zero point four two, rising to zero point five eight after filtering, and eighty-seven per cent directional accuracy among the filtered calls. The nineteen-of-twenty-one comparison is the most informative result in the paper, because Borzoi is the model Decima was initialised from, so the improvement is attributable to the change in output space rather than to architecture or to pretraining, which makes it close to a controlled ablation; the reported correlations are modest in absolute terms, and the improvement from filtering should be read with care since filtering selects the calls the model is confident about and inflates apparent accuracy. On genome-wide association variants, the area under the precision–recall curve is zero point two three against zero point one four for distance to the transcription start site, and roughly forty per cent of variants score significantly above matched controls. Here the comparator is the trivial baseline, so the improvement is real but modest relative to something that costs nothing to compute, and quoting zero point two three without naming the baseline would overstate it substantially. The forty per cent figure is the honest summary and should be stated plainly: the majority of genome-wide association variants are not explained by the model, which is consistent with the rest of this literature and with the general finding that distal regulation remains unsolved.

**Grading keywords:** sc-eQTL, 19 of 21 cell types over Borzoi, ρ = 0.42 rising to 0.58, 87% direction accuracy (0.5); the Borzoi comparison is near-controlled because Decima is initialised from it (0.5); filtering selects confident calls and inflates accuracy (0.25); GWAS AUPRC 0.23 versus 0.14 for distance-to-TSS, a modest gain on a free baseline (0.5); ~40% above matched controls means most variants are unexplained (0.5).

</details>

**Q8.** Why can Decima not transfer to unseen cellular contexts, and which design escapes this?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Because the cellular context is represented as a position in the output vector rather than as an input to the model. Decima's final layer maps a pooled sequence representation to approximately eight thousand eight hundred and fifty outputs, each corresponding to one combination of cell type, tissue, disease and study that appeared in training; a context that was not in training has no output unit, so there is no place for a prediction about it to appear, and the authors state that outputs are limited to the combinations seen in training. The consequence in practice is severe, because a non-coding variant acting in a cell type absent from the atlas cannot be scored at all, and the atlas is biased toward tissues that have been profiled. This is the same closed-vocabulary limitation as AlphaGenome's trained cell types and, structurally, the same problem as any model with per-class output heads. The design that escapes it is conditioning on the cell state as an input rather than indexing it in the output, which is what AlphaGenome 2 does by supplying the condition as a joint input at every layer and making one call per condition: because the condition is an input, a new condition is a new input vector rather than a new parameter, so the model can in principle be queried for a context it has never seen provided that context can be described in the same representation. Scooby-2 illustrates the contrast from the other side, placing cell specificity in a decoder's parameters, and the comparison between the two is the clearest way to see that where you put the conditioning determines what you can generalise to.

**Grading keywords:** the context is an output index, not an input, so an unseen context has no output unit (0.75); the authors state this limit; variants in unprofiled cell types cannot be scored (0.5); the parallel with AlphaGenome's trained cell types and per-class heads generally (0.25); AlphaGenome 2's condition-as-input escapes it because a new condition is a new input, not a new parameter (0.75); the Scooby-2 contrast, conditioning in decoder parameters (0.25).

</details>

**Q9.** Design the evaluation that would establish Decima's value over Borzoi.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The claim to test is that reorganising the output space onto a single-cell atlas improves variant interpretation, so the design must hold the sequence model fixed and vary only what the output space is. The decisive arm is already partly present and should be extended: since Decima is initialised from Borzoi, a comparison against Borzoi on the same variants with the same evaluation isolates the output space, and this should be reported with all other factors matched, meaning the same ensemble size, since Decima averages four models, and the same window and preprocessing. I would then decompose the remaining changes one at a time, training variants without the gene mask, with the Poisson and multinomial terms separately, and with a single model rather than the four-model average, because at present those change together. Evaluation would centre on the across-context axis rather than the across-gene axis, reporting per-gene correlations stratified by expression breadth, since a gene expressed everywhere is trivially predictable across contexts and would inflate the average. For variants I would require matched negatives selected on allele frequency, distance to the transcription start site and local gene expression, since otherwise a model can score by exploiting those, and I would report performance stratified by distance to the transcription start site, because the open question is distal regulation and an aggregate is dominated by proximal variants. The arm the paper lacks and that would carry the most weight is a CRISPR interference enhancer screen, evaluated as the correlation between predicted and measured effect sizes among tested elements, with the activity-by-contact model as a baseline, because that is interventional evidence in a specific cell type and is exactly where comparable models have failed to improve. Finally I would verify that the single-cell atlases used for training do not overlap the donors or studies supplying the eQTL evaluation, since pseudobulks defined partly by study make that a live leakage risk.

**Grading keywords:** hold the sequence model fixed and vary only the output space, extending the Borzoi comparison with ensemble size and preprocessing matched (0.75); one-at-a-time ablation of mask, loss terms and ensembling (0.5); per-gene correlations stratified by expression breadth, not across-gene (0.5); matched negatives on frequency, distance and expression, with distance stratification (0.5); a CRISPRi arm with an ABC baseline as the decisive missing evidence (0.75); check atlas-versus-eQTL donor and study overlap for leakage (0.25).

</details>
