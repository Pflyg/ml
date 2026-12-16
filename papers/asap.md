# ASAP: High-Resolution Chromatin Accessibility Prediction with ConvNeXt V2

**Paper:** Boeva lab, ETH Zürich (corresponding authors E. Krymova and V. Boeva). "Early feature extraction drives model performance in high-resolution chromatin accessibility prediction." *Genome Research* 36(3), 619 (2026). [Article](https://genome.cshlp.org/content/36/3/619) · Package: `atac-asap` (**ASAP**: Allele-Specific ATAC-seq Prediction). Check the paper before quoting exact author lists or numbers.
**Lecture link:** L2–L4 (accessibility). Compare [ChromBPNet](papers/chrombpnet.md) (1 bp), [BPNet](papers/bpnet.md), [Basenji](papers/basenji.md) (128 bp) and [Borzoi](papers/borzoi.md) (32 bp).
**Keywords:** ATAC-seq, 4 bp resolution, ConvNeXt V2, feature extractor, input stem, CNN, LSTM, dilated CNN, transformer, controlled comparison, ablation, signal shape, robustness, allele-specific accessibility, SNV effect prediction, cancer variants, benchmark fairness

> **🧭 EXAM USE.** The transferable lesson, not the model: **architecture claims are confounded by the input stem**. Know the factorial design that establishes this, what a ConvNeXt V2 block contains, and why "shape preservation" is scored separately from correlation.

---

## 1. The question the paper asks

Sequence-to-accessibility models differ in two respects at once: the **early feature extractor** (the "stem" that turns one-hot DNA into feature maps) and the **backbone** (what processes those features — plain CNN, LSTM, dilated CNN, transformer). Published comparisons change both, so a reported advantage for, say, transformers may be an advantage of whatever stem that paper happened to use.

ASAP runs the **factorial design**: hold the backbone fixed and swap the stem; hold the stem fixed and swap the backbone. The finding is that the stem explains far more of the variation than the backbone, and that adding ConvNeXt V2 blocks as the stem **improves every family** and makes their performances converge.

⚖️ **Why this is an exam-grade point.** It is the model-architecture analogue of the "check your baseline" lesson from the [perturbation baselines](papers/perturbation-baselines.md) and the [zero-shot evaluation](papers/scfm-zeroshot.md): a comparison that varies two things cannot attribute the difference to either.

## 2. The task and where it sits

| | |
|---|---|
| **Input** | One-hot DNA sequence for a region |
| **Output** | Cell-type-specific ATAC-seq signal at **4 bp resolution** |
| **Position in the field** | Between base resolution (ChromBPNet, 1 bp, 2 kb context) and binned models (Borzoi 32 bp, Basenji/Enformer 128 bp) |
| **Secondary output** | Effect of a single-nucleotide variant on accessibility (allele-specific prediction), with cancer applications |

🧮 **Why 4 bp is a deliberate compromise.** At 1 bp the target is dominated by position-to-position counting noise, so the loss spends capacity on irreducible variance; at 128 bp a transcription-factor footprint (roughly 6–20 bp) is entirely inside one bin and its shape is unrecoverable. At 4 bp a footprint spans several bins, so shape is preserved, while the per-bin counts are four times larger and correspondingly less noisy than at 1 bp.

## 3. The ConvNeXt V2 block

Imported from computer vision. Its ingredients, each with a purpose:

| Component | What it does |
|---|---|
| **Depthwise convolution with a large kernel** | Mixes positions over a wide window per channel at low parameter cost — a wide receptive field in the stem itself, where a standard stem has a single narrow convolution |
| **LayerNorm** | Normalises per position across channels, which stabilises training without the batch-size dependence of BatchNorm |
| **Inverted-bottleneck MLP** | Expands channels, applies a nonlinearity, projects back — mixes channels (i.e. motif combinations) rather than positions |
| **Global response normalisation (GRN)** | Normalises each channel against the others globally, which discourages feature collapse where many channels learn the same thing |

The upshot is a stem that extracts **richer local features** than one wide convolution, so the backbone receives a better representation.

## 4. Evaluation

- Correlation of predicted with observed signal (within peaks and genome-wide).
- **Shape preservation** scored separately from overall correlation — a model can match total coverage per region while getting the profile within it wrong.
- **Robustness** checks, including to perturbations of the input.
- Chromosome hold-outs for train/validation/test splits.
- Variant-effect evaluation for allele-specific accessibility.

## 5. Limitations

- Evaluated for one task (ATAC at 4 bp); the stem conclusion may not transfer to every prediction task.
- ConvNeXt V2 blocks add parameters and compute, so part of the gain may be capacity rather than inductive bias — a parameter-matched control is the relevant check.
- Variant-effect predictions are correlational and need orthogonal validation (MPRA, CRISPR).
- Sequence-only models cannot predict accessibility in an unseen cell type without a cell-type input, and cannot represent trans effects or copy-number context.
- Chromosome hold-outs reduce but do not eliminate leakage through paralogues and repeats.

## 6. Exam-style questions

**Q1.** What experimental design establishes that early feature extraction drives performance?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The authors trained several model families, namely plain convolutional networks, LSTMs, dilated convolutional networks and transformers, each with and without ConvNeXt V2 blocks as the first feature-extraction stage, holding the remainder of each architecture comparable so that only one component changed at a time. This factorial arrangement isolates the contribution of the stem from that of the backbone: adding the stronger early feature extractor improved every family and brought their performances closer together, which shows that the input stem accounts for more of the variation between models than the choice of downstream backbone does. The design is in effect an ablation conducted across architecture families rather than within one, and it is the only way to attribute a difference when published models differ in both respects simultaneously.

**Grading keywords:** factorial swap of stem and backbone, one component varied at a time (0.75); every family improves and performances converge, so the stem explains more variance (0.75); it is a cross-family ablation (0.25).

</details>

**Q2.** Why does this matter for benchmark fairness?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Published comparisons typically introduce a new architecture together with a new input stem, new training schedule and often new preprocessing, so a reported advantage cannot be attributed to the architectural idea the paper is about; the difference may lie entirely in the feature extractor. Since this work shows that the stem is the more influential component for this task, such comparisons are likely to be measuring the wrong thing, and claims of the form that transformers or dilated convolutions are superior for genomics should be treated as unestablished unless the stem was held fixed. The practical requirement is that comparisons vary one component at a time, report parameter counts and compute so that capacity is not confounded with inductive bias, and include the strong stem in every arm so that baselines are not handicapped by an older input layer.

**Grading keywords:** papers change architecture and stem together, so the difference is unattributable (0.75); given the stem's dominance, such architecture claims are unestablished (0.5); vary one component, report parameters and compute, give baselines the same stem (0.75).

</details>

**Q3.** What is in a ConvNeXt V2 block and what does each part contribute?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The block begins with a depthwise convolution using a large kernel, which mixes information across a wide window of positions separately within each channel and therefore achieves a broad receptive field in the stem itself at a small parameter cost, in contrast to a conventional stem consisting of a single narrow convolution. It then applies layer normalisation, which normalises each position across its channels and stabilises training without the dependence on batch size that batch normalisation introduces. Next comes an inverted-bottleneck multilayer perceptron, which expands the number of channels, applies a nonlinearity and projects back down, and whose role is to mix channels rather than positions, that is to combine detected motifs rather than to extend the window. Finally global response normalisation rescales each channel relative to the others across the whole feature map, which discourages feature collapse in which many channels learn redundant features. Together these give a stem that extracts substantially richer local features than a single wide convolution, so the backbone receives a better representation to work from.

**Grading keywords:** large-kernel depthwise convolution for a wide cheap receptive field in the stem (0.5); LayerNorm, per-position normalisation without batch-size dependence (0.25); inverted-bottleneck MLP mixing channels rather than positions (0.5); GRN preventing feature collapse (0.5); overall effect on the representation handed to the backbone (0.25).

</details>

**Q4.** Why 4 bp rather than 1 bp or 128 bp?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The choice trades noise against shape. At single-base resolution the target is dominated by counting noise, since the number of insertions attributable to any individual base is tiny, so a large part of the loss is irreducible variance that the model cannot explain and may partly memorise. At coarse resolutions such as one hundred and twenty-eight base pairs an entire transcription-factor footprint, which spans roughly six to twenty bases, falls inside a single bin, so the shape of the profile within a peak is unrecoverable and only the total coverage of the region is predicted. Four base pairs sits between the two: a footprint spans several bins, so its shape is retained and can be scored, while each bin aggregates four positions and therefore has roughly four times the counts and correspondingly less relative noise than a single-base target. The choice is also what makes the separate evaluation of shape preservation meaningful, since at coarse resolution there would be no within-peak shape to preserve.

**Grading keywords:** 1 bp is dominated by counting noise, much of the loss irreducible (0.75); 128 bp hides footprints inside a bin, leaving only total coverage (0.75); 4 bp keeps footprint shape while aggregating counts to reduce noise (0.5); it makes shape scoring meaningful (0.25).

</details>

**Q5.** Why is shape preservation scored separately from correlation?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** A correlation computed over all positions genome-wide is dominated by the distinction between accessible and inaccessible regions, which is the easy part of the problem, so a model that places peaks in the right places but predicts a featureless plateau within each one can achieve a high correlation while getting the biologically informative part of the signal wrong. The within-peak profile is what carries the footprint information from which transcription-factor binding is inferred, and it is also what a variant-effect prediction depends on, since a substitution that disrupts a motif changes the shape of the local profile rather than the total coverage of the region. Scoring shape separately, for instance by correlating profiles within peaks after normalising away the total, therefore tests the capability the model is actually being built for, and it is the metric on which the authors report the ConvNeXt-based dilated convolutional network to be strongest. The general lesson is the same as elsewhere in the course: a metric dominated by an easy sub-problem must be decomposed, because the aggregate conceals failure on the hard part.

**Grading keywords:** genome-wide correlation is dominated by peak-versus-background, the easy part (0.75); within-peak shape carries footprints and underlies variant effects (0.75); normalise away total and score profiles within peaks (0.25); general lesson about decomposing aggregate metrics (0.25).

</details>

**Q6.** How would you test whether the gain is capacity rather than inductive bias?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The confound is that ConvNeXt V2 blocks add parameters and computation, so an improvement might simply reflect a larger model. The direct control is a parameter-matched and compute-matched comparison: increase the width or depth of the conventional stem until its parameter count and training cost match the ConvNeXt version, and ask whether the gap persists; if a plain stem with equal capacity performs equally well, the contribution is capacity rather than design. I would add ablations removing one ingredient at a time, since each has a specific claimed role: replace the large depthwise kernel with a narrow one at matched parameters to test the receptive-field claim, remove global response normalisation to test the feature-collapse claim, and substitute batch normalisation for layer normalisation. A scaling comparison is also informative, plotting performance against parameter count for both stems, because an inductive-bias advantage should appear as a better curve rather than as a single better point. Finally I would hold the training budget, data splits and hyperparameter search identical across arms and repeat over several seeds, since differences smaller than seed variability cannot be attributed to anything.

**Grading keywords:** parameter- and compute-matched conventional stem as the key control (0.75); single-ingredient ablations tied to each claimed role (0.75); performance-versus-parameters curves rather than single points (0.5); identical budget, splits and search, several seeds (0.5).

</details>

**Q7.** What can and cannot a sequence-only accessibility model predict?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** A sequence-only model can predict how accessibility depends on the local sequence within the cell types it was trained on, which includes locating peaks, reproducing footprint shape where the resolution permits, and predicting the effect of a substitution or small indel that creates or destroys a motif, since those are sequence changes whose consequences the model has had the opportunity to learn. It cannot predict accessibility in a cell type it has never seen unless a cell-type identity or a measured covariate such as a CTCF or ATAC track is supplied as input, because nothing in the sequence distinguishes one cell type from another; the same sequence is present in every cell of the organism, so cell-type specificity must enter from somewhere else. It likewise cannot represent trans effects, such as a change in the abundance or activity of a transcription factor encoded elsewhere in the genome, nor the consequences of copy-number changes, structural variation or epigenetic state inherited independently of sequence, and it cannot distinguish causation from the correlation structure of the training genomes, so two variants in linkage disequilibrium are not separable by the model. These boundaries are why variant-effect predictions from such a model are hypotheses requiring orthogonal validation such as reporter assays or CRISPR perturbation.

**Grading keywords:** can predict local sequence dependence, peak location, footprint shape and motif-disrupting variant effects within trained cell types (0.75); cannot predict unseen cell types without a cell-type input, because sequence is identical across cells (0.75); cannot represent trans effects, copy number, structural or sequence-independent epigenetic state (0.5); cannot resolve causation or linkage, hence the need for validation (0.5).

</details>

**Q8.** Place ASAP in the resolution-versus-context landscape.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The sequence-to-function models trade the length of sequence they can see against the fineness of the output, because both cost memory and compute. ChromBPNet sits at one extreme with single-base output over a context of about two kilobases, which captures footprints in exquisite detail but cannot see distal regulation at all. Basenji and Enformer sit at the other, binning output at one hundred and twenty-eight base pairs over tens to hundreds of kilobases, which captures distal context but discards within-peak shape entirely. Borzoi improves the resolution to thirty-two base pairs over about half a megabase, and AlphaGenome claims base resolution over a megabase. ASAP occupies the intermediate position of four-base-pair output, which is chosen so that footprint shape survives while per-bin counting noise is reduced relative to single-base targets, and its contribution is less about staking a new point on that frontier than about showing that, at a given point on it, the input stem rather than the backbone determines how well the model does. The general caution from Karollus and colleagues also applies here, namely that a model's nominal receptive field is not the same as the context it actually uses, so context claims should be tested rather than assumed.

**Grading keywords:** states the resolution-context trade-off and its cause (0.5); correctly places ChromBPNet, Basenji/Enformer, Borzoi, AlphaGenome and ASAP (0.75); explains why 4 bp was chosen (0.5); notes that ASAP's contribution is about the stem, and the capacity-is-not-use caution (0.5).

</details>

**Q9.** Design the benchmark you would run to compare architectures fairly.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** I would fix everything that is not under test and vary one component at a time. Concretely, I would define a single data pipeline with fixed preprocessing, a fixed target resolution and chromosome-level train, validation and test splits held constant across every arm, then construct the full grid of stems crossed with backbones so that each architecture is evaluated with each stem rather than only with its own. Every arm would receive the same training budget, the same hyperparameter search budget and the same number of seeds, and I would report parameter counts and wall-clock compute alongside performance, together with parameter-matched variants so that capacity is not confounded with design. Evaluation would be decomposed rather than aggregated: correlation genome-wide, correlation restricted to peaks, within-peak shape after normalising away total coverage, performance stratified by peak strength and by region class such as promoter versus distal, and variant-effect performance against an experimental benchmark, since a single global number is dominated by the easy peak-versus-background distinction. I would include a sequence-shuffled or dinucleotide-preserving control to establish the floor and a simple baseline such as a plain convolutional network to establish the threshold that any new architecture must exceed. Results would be reported with variability across seeds and splits, and all predictions released so that others can rescore them under different metrics without retraining.

**Grading keywords:** one pipeline, fixed splits, full stem-by-backbone grid (0.75); equal training and tuning budget, seeds, reported parameters and compute, parameter-matched arms (0.75); decomposed metrics including within-peak shape and stratification, plus variant-effect evaluation (0.75); shuffled-sequence floor and a simple baseline (0.25); variability reported and predictions released (0.25).

</details>
