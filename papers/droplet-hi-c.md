# Droplet Hi-C: Scalable Single-Cell Chromatin Architecture

**Paper:** Chang, L., Xie, Y., Taylor, B., Wang, Z., Sun, J., Armand, E. J., Mishra, S., Xu, J., Tastemel, M., Lie, A., Gibbs, Z. A., Indralingam, H. S., Tan, T. M., Bejar, R., Chen, C. C., Furnari, F. B., Hu, M. & Ren, B. "Droplet Hi-C enables scalable, single-cell profiling of chromatin architecture in heterogeneous tissues." *Nature Biotechnology* 43(10), 1694–1707 (2025); published online 18 October 2024. [doi:10.1038/s41587-024-02447-1](https://doi.org/10.1038/s41587-024-02447-1) · preprint bioRxiv 2024.04.18.590148 (there is also an author correction, doi:10.1038/s41587-025-02697-7).
**Lecture link:** L5 (3D genome) — the **experimental** counterpart to the predictive models. Compare [ChromaFold](papers/chromafold.md) (predicts contacts to avoid needing this assay), [CHROMATIX](papers/chromatix.md) (infers single-cell ensembles from bulk Hi-C), Dip-C (the high-resolution, low-throughput alternative), and [C.Origami](papers/corigami.md) / [Akita](papers/akita.md), whose training targets are bulk maps.
**Keywords:** single-cell Hi-C, droplet microfluidics, 10x Genomics, in situ 3C, Tn5 transposition, throughput, tens of thousands of cells, sparsity, imputation, mouse cortex, cell-type-specific loops, copy number, structural variants, ecDNA, extrachromosomal DNA, glioblastoma, Paired Hi-C, dscHi-C-multiome, cell-cycle phasing

> **TL;DR.** Bulk Hi-C averages over millions of cells, and existing single-cell Hi-C methods — sci-Hi-C, snHi-C, Dip-C, scNanoHi-C — are limited in **throughput**. Droplet Hi-C combines an **in situ 3C reaction** with **commercial droplet microfluidics** (10x), so tens of thousands of single cells are barcoded in one experiment, at lower cost and in less preparation time than plate-based methods. The paper maps cell-type-specific architecture in **mouse cortex**, detects **copy number, structural variants and extrachromosomal DNA (ecDNA)** in tumour cells — mapping the ecDNA interactome at single-cell resolution — and extends the protocol to **Paired Hi-C**, capturing chromatin conformation and transcriptome from the same cell.

> **🧭 EXAM USE.** This is the **measurement** that most of the 3D block's models are trying to predict, impute or avoid. Know (1) what *throughput* buys that resolution does not, and the trade against Dip-C; (2) why it answers the question [CHROMATIX](papers/chromatix.md) has to infer; (3) the **ecDNA** application, which is a genuinely new capability rather than a cheaper version of an old one; (4) the multi-omic extension.

---

## 0. The paper section by section

| Paper section | What it does | Covered in |
|---|---|---|
| **Abstract / Introduction** | Methods for analysing chromatin architecture are not readily scalable to heterogeneous tissues; existing single-cell 3D methods (sci-Hi-C, single-nucleus Hi-C, Dip-C, scNanoHi-C) are limited in throughput or in per-cell genomic coverage | §1 |
| **Results 1 — development of Droplet Hi-C** | In situ 3C followed by Tn5 transposition and loading onto a commercial droplet platform for barcoding; comparison of throughput, preparation time and cost against other single-cell Hi-C methods | §2 |
| **Results 2 — mouse cortex** | Chromatin architecture of major cortical cell types; multi-scale structure correlated with cell-type-specific gene activity; cell-type-specific loops and boundary probabilities (example at 25 kb resolution) | §3 |
| **Results 3 — cancer cells** | Copy number, structural variants and **ecDNA** illuminated in tumour cells; the ecDNA chromatin interactome mapped at single-cell resolution | §4 |
| **Results 4 — multi-omic extension** | **Paired Hi-C**, simultaneously profiling RNA and chromatin conformation in the same cells | §5 |
| **Discussion** | Addresses the gap in chromatin analysis of heterogeneous tissues; remaining limitations of single-cell Hi-C | §6 |

**How the Results work as an argument.** (1) The method is cheaper, faster and higher-throughput than the alternatives — a technical claim, established by direct comparison; (2) throughput is then shown to *buy biology that was previously inaccessible*, because resolving cell types inside a tissue requires enough cells per type, which is what the mouse-cortex result demonstrates; (3) the cancer application shows a capability no bulk assay has, since ecDNA is heterogeneous between cells and averaging destroys it; and (4) the multi-omic extension removes the need to match chromatin and expression across separate experiments. Step (3) is the strongest, because it is the one where single-cell resolution is not merely better but *necessary*.

---

## 1. The problem: throughput, not resolution (Introduction)

| Method | Strength | Limitation |
|---|---|---|
| **Bulk Hi-C / Micro-C** | Deep, high-resolution maps | An average over millions of cells; cannot resolve a cell type inside a tissue without sorting, and cannot see cell-to-cell variability at all |
| **Dip-C** | Very high resolution per cell (≈20 kb / ~100 nm), enabling 3D structure determination | Low throughput; the 3C step is performed in bulk and nuclei are then flow-sorted and amplified individually |
| **sci-Hi-C** | Thousands of cells by combinatorial indexing | Limited genomic coverage per cell |
| **Droplet Hi-C** | **Tens of thousands of cells per experiment**, commercial device, lower cost and preparation time | Sparse per cell; needs aggregation or imputation |

🧮 **Why throughput is the binding constraint for tissues specifically.** Suppose a tissue contains a cell type at 2% abundance and you need ~500 cells of that type to assemble a usable aggregate map. A method profiling 1,000 cells yields ~20 — useless. A method profiling 50,000 yields ~1,000 — enough. The quantity that decides whether a cell type is analysable is therefore **cells profiled × abundance**, and for anything but the dominant population it is throughput, not per-cell resolution, that determines whether the question can be asked at all. This is why the mouse cortex is the demonstration: it is heterogeneous, the interesting populations are not the most abundant, and no amount of per-cell depth substitutes for having enough cells of each type.

⚖️ **The trade against Dip-C, stated precisely.** Dip-C resolves the three-dimensional structure of an individual cell; Droplet Hi-C resolves the *average* structure of a cell **type** within a heterogeneous sample. These answer different questions, and neither dominates: a question about cell-to-cell structural variability within one population needs Dip-C's depth, while a question about which cell type in a tissue has which loops needs Droplet Hi-C's throughput.

---

## 2. How it works

1. **In situ 3C** — crosslink, digest and ligate **inside intact nuclei**, so proximity ligation happens before any single-cell separation.
2. **Tn5 transposition** of the ligated chromatin in bulk.
3. **Droplet barcoding** — nuclei are loaded onto a commercial droplet platform (10x Chromium), which encapsulates them individually and attaches a cell barcode.
4. Sequencing and demultiplexing by barcode give one contact list per cell.

🧮 **Why doing the 3C step in situ and in bulk is the enabling trick.** The ligation defines which loci were in proximity, and it must happen while the nucleus is intact or the spatial information is lost. Performing it in bulk, before encapsulation, means the expensive and finicky chemistry is done once for all cells rather than once per well — which is exactly what makes plate-based methods low-throughput. The droplet step then only has to do something comparatively easy: attach a distinct barcode to the molecules from each nucleus. Decoupling "capture the conformation" from "label which cell it came from" is what allows a commercial single-cell platform, built for transcriptomics, to be repurposed for conformation. (The paper notes that a similar droplet-based Hi-C assay was reported concurrently, and a related approach, dscHi-C, uses the same logic.)

⚖️ **The cost of the trick.** Every cell's library is built from whatever ligation products happen to be captured and barcoded from that nucleus, which is a small fraction of its contacts, so **per-cell sparsity is severe**. A single cell's contact map is almost empty; what is analysed is an aggregate over cells assigned to the same type, or an imputed map. The consequence for interpretation is that "single-cell Hi-C" here means single-cell *assignment* with population-level *maps*, and claims about any individual cell's architecture need care.

---

## 3. Mouse cortex — cell-type-specific architecture

Droplet Hi-C data from adult mouse cortex cluster into the major cortical cell types (shown by UMAP in the paper), and the cell-type-specific contact maps show multi-scale structure correlating with cell-type-specific gene activity, with example loops and boundary probabilities reported at **25 kb** resolution.

🧮 **Why cells can be typed from Hi-C at all, given the sparsity.** Even a sparse contact profile carries cell-type information through several channels: the large-scale A/B compartment pattern differs between cell types and is detectable from relatively few contacts because it is a genome-scale property; the short-range contact-frequency decay differs with chromatin state; and Droplet Hi-C also acts as a **low-depth whole-genome sequencing** read-out, which supplies copy-number information. Clustering therefore works on features that are robust to sparsity, and the fine structure — loops and boundaries — is recovered only after cells are grouped and aggregated. The order matters and is worth stating: **cluster on coarse features, then aggregate to see fine ones**.

---

## 4. Cancer, structural variants and ecDNA — the strongest result

Droplet Hi-C illuminates **copy number**, **structural variation** and **extrachromosomal DNA (ecDNA)** in cancer cells, and maps the **ecDNA chromatin interactome** at single-cell resolution.

**Why ecDNA matters here.** ecDNA are circular, highly amplified extrachromosomal elements carrying oncogenes. Two of their defining properties make them a bulk-assay blind spot:

| Property | Consequence for bulk Hi-C |
|---|---|
| **Copy number varies enormously between cells** | A bulk map mixes cells carrying many copies with cells carrying none, so the measured contacts are an average over a population that is genuinely different cell to cell |
| **They segregate randomly at mitosis** | Heterogeneity is continually regenerated, and the distribution across cells — not its mean — is what drives resistance and evolution under therapy |

🧮 **So this is the case where single-cell resolution is necessary rather than merely better.** Bulk Hi-C can *detect* ecDNA, as the paper notes, but cannot resolve tumour heterogeneity or track evolution during therapy, because the quantity of interest is the distribution of ecDNA content across cells and which other loci each cell's ecDNA contacts. That is structurally the same argument as [CHROMATIX](papers/chromatix.md)'s: a population-average pairwise map is consistent with many different single-cell populations. The difference is the route taken — CHROMATIX *infers* an ensemble consistent with bulk data, under a polymer prior and an underdetermined inversion, whereas Droplet Hi-C *measures* individual cells. Measurement beats inference where it is available, which is exactly why this assay matters for the modelling side of the course.

---

## 5. Paired Hi-C — the multi-omic extension

The protocol was modified to capture **RNA and chromatin conformation from the same cells** (reported as Paired Hi-C; the related dscHi-C-multiome does the same).

⚖️ **Why joint capture is worth the protocol complexity.** Without it, chromatin architecture and expression are measured in separate experiments and must be matched *across* them by cell type, which requires the cell-type definitions to agree between modalities and makes any claim about the relationship between a loop and a gene's expression a statement about population averages. With joint capture the correspondence is exact, so the question "do cells with this loop express this gene more?" becomes answerable within cells rather than between populations — which is the same reason [Seurat WNN](papers/seurat-wnn.md)'s paired CITE-seq data makes weighting possible and unpaired integration ([GLUE](papers/glue.md)) needs a guidance graph instead. The cost is sparsity in both modalities at once, so the joint analysis is the most data-hungry thing in the paper.

---

## 6. Limitations

- **Severe per-cell sparsity**: individual cells' maps are nearly empty, so fine structure requires aggregation or imputation and claims about single cells need care.
- **Resolution is coarser than Dip-C's**, and no single-cell 3D structure determination is attempted; the example analyses are at 25 kb.
- **Cell typing depends on coarse features** (compartments, decay, copy number), so closely related cell types may not separate, and the aggregate maps are then mixtures.
- **Imputation is required** for many analyses, with all the usual risks — imputed contacts are regressed toward what is typical, so cell-specific structure is the part most likely to be smoothed away.
- **In situ 3C inherits Hi-C's biases**: restriction-site density, mappability, crosslinking efficiency and, in cancer, copy number itself, which confounds contact frequency with amplification.
- **Throughput is bought with a commercial platform**, so the method is tied to a vendor's device and its cell-loading characteristics, including doublet rates.
- **Paired Hi-C compounds sparsity** across both modalities.
- Nuclei must survive the protocol, so the usual dissociation bias applies: fragile cell types are under-represented, which matters because composition is part of what the assay reports.

---

## 7. Exam-style questions

**Q1.** Why is throughput rather than per-cell resolution the binding constraint for heterogeneous tissues?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Because whether a cell type can be analysed at all is determined by how many cells of that type are captured, which is the product of the number of cells profiled and that type's abundance, and because per-cell sparsity means fine structure is read from aggregates rather than from individual cells. Concretely, if a tissue contains a population at two per cent abundance and roughly five hundred cells of it are needed for a usable aggregate map, a method profiling a thousand cells yields about twenty, which is useless, whereas one profiling fifty thousand yields about a thousand, which suffices; no amount of additional depth per cell closes that gap, because the missing quantity is cells of that type rather than contacts per cell. This is why the mouse cortex is the chosen demonstration: it is heterogeneous, the biologically interesting populations are not the most abundant, and the alternative of sorting each type before a bulk assay is precisely what one is trying to avoid. The trade against Dip-C follows directly — Dip-C resolves the three-dimensional structure of an individual cell, Droplet Hi-C resolves the average structure of a cell type within a mixture, and these answer different questions.

**Grading keywords:** analysability depends on cells profiled times abundance, and fine structure comes from aggregates (0.75); worked arithmetic showing depth cannot substitute for cell count (0.75); why a heterogeneous cortex is the right demonstration, and that sorting is what is being avoided (0.5); the Dip-C trade, individual cell structure versus cell-type average (0.5).

</details>

**Q2.** Describe the protocol and explain why performing 3C in bulk is the enabling step.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Chromatin is crosslinked, digested and ligated in situ inside intact nuclei, the ligated chromatin is then transposed with Tn5 in bulk, and the nuclei are loaded onto a commercial droplet platform that encapsulates them individually and attaches a cell barcode, after which sequencing and demultiplexing give a contact list per cell. Performing the conformation capture in bulk and in situ is the enabling step for two reasons. The ligation is what records which loci were in proximity and it must occur while the nucleus is intact, or the spatial information is destroyed, so it cannot be deferred until after separation. And doing it once for all cells rather than once per well removes the expensive, finicky chemistry that makes plate-based single-cell Hi-C low-throughput, leaving the droplet step to perform only the comparatively easy task of attaching a distinct barcode per nucleus. Decoupling capturing the conformation from labelling which cell it came from is what allows a commercial platform built for transcriptomics to be repurposed for conformation, and it is the general design insight of the method.

**Grading keywords:** in situ crosslink, digest and ligate in intact nuclei, then bulk Tn5, then droplet barcoding and demultiplexing (0.75); ligation must happen in intact nuclei or spatial information is lost (0.5); doing the chemistry once rather than per well removes the throughput bottleneck (0.75); decoupling capture from labelling enables reuse of a transcriptomics platform (0.5).

</details>

**Q3.** How can cells be clustered from such sparse contact data?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Clustering does not use the fine structure, which is unavailable per cell, but features that are robust to sparsity. The A and B compartment pattern differs between cell types and is a genome-scale property, so it is detectable from relatively few contacts; the short-range decay of contact frequency differs with chromatin state; and because the assay also functions as low-depth whole-genome sequencing, copy-number information is available as an additional feature, which is especially informative in cancer. Cells are therefore grouped on these coarse signals, and only afterwards are the cells in each group aggregated to produce maps in which loops and boundaries become visible, in the paper's examples at twenty-five kilobase resolution. The order is the important point and should be stated explicitly: cluster on coarse features, then aggregate to see fine ones. The corresponding limitation is that closely related cell types may not separate on coarse features, in which case the aggregate map is a mixture of them and any cell-type-specific claim drawn from it is correspondingly blurred.

**Grading keywords:** clustering uses sparsity-robust features, naming compartments as a genome-scale property, contact decay and copy number from low-depth WGS (0.75); aggregation after clustering is what reveals loops and boundaries, at ~25 kb (0.75); the explicit coarse-then-fine order (0.5); related types may not separate, making aggregates mixtures (0.5).

</details>

**Q4.** Why is ecDNA the case where single-cell resolution is necessary rather than merely better?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Because the quantity of interest is a distribution across cells, not its mean. Extrachromosomal DNA elements are circular, highly amplified and carry oncogenes, and two of their properties defeat a bulk assay: their copy number varies enormously between cells, so a bulk map averages cells carrying many copies with cells carrying none and the measured contacts describe a population that is genuinely different cell to cell; and because they segregate randomly at mitosis, that heterogeneity is continually regenerated, and it is the spread across cells rather than the average that drives resistance and tumour evolution under therapy. Bulk Hi-C can detect that ecDNA is present, as the paper notes, but cannot resolve the heterogeneity or follow its evolution, and it cannot say which other loci any particular cell's ecDNA contacts. That is structurally the same argument CHROMATIX makes about many-body contacts, namely that a population-average pairwise map is consistent with many different single-cell populations, and the two papers differ only in the route taken: CHROMATIX infers an ensemble consistent with bulk data under a polymer prior and an underdetermined inversion, whereas Droplet Hi-C measures individual cells directly. Measurement is preferable where it is available, which is why this assay matters to the modelling side of the course.

**Grading keywords:** the quantity of interest is a distribution across cells, not a mean (0.5); copy number varies greatly between cells so the bulk average describes no cell (0.75); random mitotic segregation regenerates the heterogeneity, which drives resistance and evolution (0.5); bulk can detect but not resolve or track, and cannot assign an interactome to a cell (0.5); the CHROMATIX parallel, inference versus measurement (0.5).

</details>

**Q5.** What does Paired Hi-C add, and what does it cost?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** It captures RNA and chromatin conformation from the same cells, so the correspondence between the two modalities is exact rather than inferred. Without joint capture, architecture and expression are measured in separate experiments and must be matched across them by cell type, which requires the cell-type definitions to agree between modalities and reduces any statement about the relationship between a loop and a gene to a comparison of population averages; with joint capture the question of whether cells carrying a given loop express a given gene more becomes answerable within cells. That is the same reason paired CITE-seq data make Seurat's weighted nearest neighbour approach possible, whereas unpaired integration has to supply the correspondence externally, as GLUE does with its guidance graph. The cost is that both modalities are sparse in the same cells at once, so the joint analysis is the most data-hungry part of the work and requires either many cells or aggregation that partly gives back the single-cell correspondence it was designed to obtain; the protocol is also more complex, and any additional loss of nuclei during it compounds the dissociation bias that already affects which cell types are represented.

**Grading keywords:** same-cell capture makes the modality correspondence exact rather than matched by cell type (0.75); without it, loop-to-expression claims are population averages, and definitions must agree across modalities (0.5); the WNN-versus-GLUE parallel for paired versus unpaired correspondence (0.5); cost is compounded sparsity, protocol complexity and added dissociation bias (0.75).

</details>

**Q6.** How does Droplet Hi-C change what ChromaFold and similar models are for?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** ChromaFold exists because cell-type-specific contact maps were hard to measure in heterogeneous tissues with limited material, so it predicts them from single-cell accessibility instead. A scalable measurement narrows that justification: where Droplet Hi-C can be run, the maps can be measured rather than inferred, and measurements are preferable because a prediction's accuracy is bounded by what accessibility and sequence can imply and requires validation against exactly this kind of data. The relationship is nonetheless complementary in two directions rather than competitive. Measurements of this kind are the training and validation data that predictive models require, so cheaper assays strengthen the models as much as they substitute for them; and prediction answers questions measurement cannot, in particular counterfactual ones — what a sequence variant or a designed deletion would do to the architecture — which no assay can address because the genome in question does not exist. The honest summary is that the case for prediction narrows toward two settings: samples from which no material can be obtained at all, and in silico perturbation. An answer should also note the asymmetry that ChromaFold's targets are population-average maps even though its input is single-cell, whereas Droplet Hi-C is single-cell throughout.

**Grading keywords:** the justification for prediction was measurement difficulty, which a scalable assay narrows (0.75); measurement preferred since prediction is bounded by its inputs and needs validation against such data (0.5); complementary, assays supply training and validation data (0.5); prediction uniquely answers counterfactual and design questions (0.75); ChromaFold's targets are averages despite single-cell input (0.25).

</details>

**Q7.** Why does imputation of single-cell Hi-C need care?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Because imputation predicts what is typical, and typicality is the opposite of what a single-cell experiment is for. An imputed contact for a given cell is inferred from that cell's neighbours or from a model of what cells like it look like, so the result is regressed toward the consensus and the component most likely to be smoothed away is the cell-specific structure that motivated the single-cell measurement in the first place. That is exactly the argument that applies to MAGIC in expression data, where neighbourhood averaging recovers gene-gene relationships but erases rare populations, and to EpiMap's track imputation, where sample-specific activity is the least predictable and therefore the most readily lost; the structure of the problem is the same here. There are two further consequences specific to this setting. Any statistical comparison performed on imputed contacts is invalid in the way MAGIC's output is invalid for differential expression, because imputed cells are no longer independent observations and the variance has been artificially reduced. And in cancer, where the interesting quantity is heterogeneity between cells in ecDNA content or structural variants, imputation that borrows across cells will tend to homogenise precisely the distribution being studied. The appropriate practice is to establish conclusions on aggregated raw contacts where possible, to treat imputed maps as visualisation rather than evidence, and to confirm that any cell-to-cell variability survives when imputation is omitted.

**Grading keywords:** imputation regresses toward the consensus, erasing the cell-specific structure that motivated the experiment (0.75); the same argument as MAGIC's oversmoothing and EpiMap's track imputation (0.5); statistical tests on imputed data are invalid through lost independence and reduced variance (0.75); in cancer it homogenises exactly the heterogeneity under study; use raw aggregates for conclusions (0.75).

</details>

**Q8.** Copy number confounds contact frequency in cancer. Why, and what follows?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** A Hi-C contact count between two loci depends on how many copies of those loci are present as well as on how often they are in proximity, because a region present at ten copies contributes roughly ten times as many ligation products as the same region at one copy, all else equal. In cancer, and especially around extrachromosomal DNA which is highly amplified, copy number varies by orders of magnitude between regions and between cells, so raw contact frequency conflates amplification with architecture and an amplified region will appear to contact everything strongly. What follows is first that copy number must be estimated and normalised out before architectural claims are made, which is feasible here because the assay doubles as low-depth whole-genome sequencing and therefore supplies the copy-number estimate from the same data; second that the normalisation is itself uncertain, particularly at single-cell sparsity, so residual confounding should be expected and apparent interactions involving highly amplified regions treated with caution; and third that this interacts with the method's strength, since the very heterogeneity in ecDNA copy number that makes single-cell measurement necessary is also what makes the normalisation cell-specific and hence noisy. A practical check is whether a reported interaction survives when cells are stratified by their copy number at that locus.

**Grading keywords:** contact counts scale with copy number because more copies give more ligation products (0.75); in cancer and especially ecDNA this varies by orders of magnitude, so amplification masquerades as architecture (0.5); normalise using the copy number the assay itself supplies as low-depth WGS (0.75); the normalisation is uncertain at single-cell sparsity and is cell-specific; stratify by copy number as a check (0.75).

</details>

**Q9.** Design a study combining Droplet Hi-C with a predictive model.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The productive combination uses the measurement for what only measurement can give and the model for what only a model can give. I would use Droplet Hi-C on the tissue of interest to obtain cell-type-specific aggregate maps and, crucially, the distribution of architecture across cells within each type, then use those maps as held-out evaluation data for a predictive model such as ChromaFold or C.Origami applied to the same sample with its matched accessibility, reporting agreement distance-stratified and per cell type and, importantly, separately for abundant and rare populations, since rare types are where both the assay and the model are weakest. That comparison establishes whether the model can be trusted on this tissue. Having established that, the model is then used for the questions the assay cannot answer: predicting the architectural consequences of sequence variants present in the sample, or performing an in silico deletion screen over the locus of interest, with the predictions ranked and the top candidates taken forward. I would also exploit the pairing in the other direction, using Paired Hi-C's joint RNA and conformation read-out to test whether cells that carry a predicted loop actually express the predicted target gene more, which is a within-cell test of the model's regulatory claim rather than a population-average one. Throughout, conclusions would be drawn from aggregated raw contacts rather than imputed maps, copy number would be normalised using the assay's own low-depth whole-genome signal, and any claim about cell-to-cell variability would be checked for survival without imputation. The decisive validation of a model-nominated element remains a real perturbation, by CRISPR deletion or motif inversion, with a capture-based contact read-out and expression of the candidate gene.

**Grading keywords:** measure cell-type aggregates and within-type distributions, use as held-out evaluation for the model on the same sample (0.75); score distance-stratified, per cell type, separately for rare and abundant populations (0.5); then use the model for counterfactuals, variant effects and in silico deletion screens (0.75); use Paired Hi-C for a within-cell test of the loop-to-expression claim (0.5); raw aggregates not imputed maps, copy-number normalisation, variability checked without imputation; real perturbation as final validation (0.5).

</details>
