# The Sequence-to-Function Lineage: What Each Paper Improved

**This page is a genealogy, not a paper.** It traces the line from DeepBind (2015) to AlphaGenome 2 (2026) and states, for each step, **what changed and why**. Use it to answer "what is the improvement of X?" for any model in the chain, and to avoid the commonest exam error — describing a model's features without saying what problem they solved.
**Lecture link:** L4 (sequence-to-function), L5 (3D genome). Every model here has its own page; this page only connects them.
**Keywords:** DeepBind, DeepSEA, Basset, Basenji, Basenji2, Enformer, Borzoi, Cerberus, AlphaGenome, AlphaGenome 2, scooby, Scooby-2, Sei, ExPecto, BPNet, ChromBPNet, SpliceAI, context versus resolution, receptive field, dilated convolutions, attention, U-Net, state space models, conditioning, distillation, lineage

**See also:** [DNA language models](papers/dna-language-models.md) — the self-supervised branch running parallel to this genealogy · [the ABC model and CRISPRi screens](papers/abc-crispri.md).


> **🧭 EXAM USE.** Memorise the **four axes** along which this field has moved — context, resolution, output modality, and cell-type conditioning — and which paper moved which. Almost every "what is the improvement of X?" question is answered by naming the axis and the constraint that forced the trade.

---

## 1. The four axes

Almost every advance in this field is a move along one of four axes, and the moves are **not** independent — each is bought by relieving a specific computational constraint.

| Axis | From → to | The constraint that had to be relieved |
|---|---|---|
| **Context** | 1 kb → 1 Mb | Attention costs $O(N^2)$ in tokens, so context can only grow if tokens are coarsened, the attention is replaced, or compute is thrown at it |
| **Resolution** | 128 bp bins → 1 bp | Output size grows with resolution, and fine targets are dominated by counting noise |
| **Output modality** | One assay → eleven | Multi-task training needs shared structure across assays, and each needs a loss suited to its data type |
| **Cell-type conditioning** | Fixed output heads → condition as input | Heads store identity in parameters; inputs store it in data |

🧮 **Why context and resolution trade against each other.** A model attending over $N$ tokens costs $O(N^2)$; $N$ is the window divided by the bin size. Doubling context *or* halving the bin size each double $N$ and so quadruple the cost. Every architecture in this list is a different answer to "how do I get both?", and the answers are: **dilate** (Basenji), **attend coarsely** (Enformer), **attend coarsely and upsample** (Borzoi, AlphaGenome), or **replace attention with something sub-quadratic** (Cerberus).

---

## 2. The main line, step by step

| Model | Year | Context | Resolution | **What it improved, in one sentence** |
|---|---|---|---|---|
| [**DeepBind**](papers/deepbind.md) | 2015 | ~tens of bp | — (binary) | Showed a CNN's first layer **is** a learnable PWM, so motif detection can be learned rather than curated |
| [**DeepSEA**](papers/deepsea.md) | 2015 | 1 kb | — (per-window) | Showed chromatin state is **predictable from local sequence**, and that a variant can be scored by the predicted difference between alleles |
| [**Basset**](papers/basset.md) | 2016 | ~600 bp | — | Accessibility across many cell types as a multi-task CNN |
| [**Basenji**](papers/basenji.md) | 2018 | **131 kb** | 128 bp | **Dilated convolutions** → exponential receptive field for linear parameters, *without* losing output resolution; **Poisson loss** for counts; the **SAD** variant score |
| **Basenji2** | 2020 | 131 kb | 128 bp | **Multi-species** training (human + mouse, shared trunk) improved *human* predictions — evolution as data augmentation |
| [**Enformer**](papers/enformer.md) | 2021 | **196 kb** | 128 bp | Replaced upper dilated layers with **transformer blocks** → *content-dependent* long-range interaction, which dilation (a fixed pattern) cannot express |
| [**Borzoi**](papers/borzoi.md) | 2024 | **524 kb** | **32 bp** | **RNA-seq coverage** as the target instead of CAGE → splicing, polyadenylation and stability in one model; **U-Net upsampling** recovers 32 bp after coarse attention; **Poisson + multinomial** loss separates total from shape |
| [**AlphaGenome**](papers/alphagenome.md) | 2025 | **1 Mb** | **1 bp** | **Eleven modalities at once** including contact maps and splice junctions, at native per-modality resolution; **distillation** of an ensemble into one student trained on *mutated* sequences, which stabilises small variant-effect differences |
| [**Cerberus**](papers/cerberus.md) | 2026 | **786 kb** | 32 bp | Replaced Borzoi's transformer with **bidirectional state-space (Hydra/Mamba-2) blocks** → long-range modelling at **linear** cost; more accurate *and* cheaper; established by a **controlled one-component swap** |
| [**AlphaGenome 2**](papers/alphagenome2.md) | 2026 | 1 Mb | 1 bp | Made the model **conditional on cell state** instead of emitting a fixed catalogue → resolves related cell types and **generalises to unseen ones without retraining** |

### Side branches

| Model | What it does differently |
|---|---|
| [**ExPecto**](papers/expecto.md) | Two-stage: predict chromatin, then regress expression on it — modular and interpretable, but errors compound |
| [**Sei**](papers/sei.md) | Scales *outputs* to 21,907 profiles and then solves the resulting **interpretation** problem with 40 named **sequence classes** |
| [**BPNet**](papers/bpnet.md) / [**ChromBPNet**](papers/chrombpnet.md) | Abandons context for **base resolution**: profile + count loss, explicit **enzyme-bias** correction, in silico motif syntax |
| [**SpliceAI**](papers/spliceai.md) | Base resolution for one task done extremely well |
| [**scooby**](papers/scooby.md) / [**Scooby-2**](papers/scooby2.md) | Bolts a **cell-specific decoder** onto Borzoi, then onto AlphaGenome, for single-cell tracks |

---

## 3. The same four lessons, repeated

**(a) A known symmetry belongs in the architecture.** Reverse-complement equivariance in motif models; output **symmetrisation** in [Akita](papers/akita.md) because contact is a symmetric relation; **invariant point attention** in [AlphaFold 2](papers/alphafold2.md) because a fold has no preferred orientation; **bidirectional** state-space blocks in Cerberus because regulation has no reading direction. In every case, learning the symmetry wastes capacity and still leaves violations.

**(b) The loss determines the character of the output.** A **Poisson** loss because counts have mean-dependent variance ([Basenji](papers/basenji.md)); **shape separated from total** because a single term lets a few large peaks dominate ([Borzoi](papers/borzoi.md)); **log(observed/expected)** so the model need not relearn polymer physics ([Akita](papers/akita.md)); and most sharply, a regression loss predicts the **conditional mean**, which is why every encoder–decoder Hi-C model produces blurred maps and why [HiCDiffusion](papers/hicdiffusion.md) needed a generative component.

**(c) Information in parameters does not generalise; information in inputs does.** [Akita](papers/akita.md)'s per-cell-type heads versus [C.Origami](papers/corigami.md)'s cell-type *inputs*; AlphaGenome 1's fixed catalogue versus **AlphaGenome 2's condition input**; scooby's decoder (still parameters) versus AlphaGenome 2's conditioning (input). A head is a lookup table over observed values; an input makes the model a *function* of that variable.

**(d) Capacity is not use, and benchmarks hide the difference.** [Karollus *et al.*](papers/karollus-enhancers.md) showed Enformer draws most of its signal from about a third of its window, that the promoter accounts for ~90% of its prediction variance where measured promoter and enhancer contributions are 54% and 36%, and that distal enhancer effects are systematically underpredicted. An independent 2026 CRISPRi benchmark of Enformer, Borzoi, Cerberus, NTv3, AlphaGenome and AlphaGenome 2 found that **all six underpredict knockdown magnitude, with the gap widening with enhancer-to-TSS distance**. Nominal receptive field is not context used.

---

## 4. What has *not* improved

This is the most useful section for an exam, because it is where a critical answer comes from.

| Unsolved | Evidence |
|---|---|
| **Distal enhancer effects** | All six models in the 2026 CRISPRi benchmark underpredict knockdown magnitude, worsening with distance; AlphaGenome 2's gains stop at ~100 kb; Cerberus does not beat Borzoi here at all |
| **Personal genomes** | AlphaGenome improves over Borzoi and Enformer on personal expression prediction yet remains **far below heritability-matched genotype baselines**; the variants distinguishing individuals are sparse and small against a strong reference signal |
| **Causation** | Every model is trained observationally and predicts *molecular* read-outs, not traits or mechanisms |
| **The diagnosis** | Distal failure is shared by *every* architecture trained on the same observational data, which points to the **training data** rather than the architecture — exactly Karollus's rarity-of-distal-positives argument. Fixing it needs interventional data (CRISPRi screens), reweighting, or augmentation |

---

## 5. Exam-style questions

**Q1.** Name the four axes of improvement and the constraint behind each.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The first is context, which grew from about a kilobase to a megabase, and the constraint is that self-attention costs on the order of the square of the number of tokens, so context can only be extended by coarsening the tokens, replacing the attention mechanism with something sub-quadratic, or spending far more compute. The second is output resolution, which improved from one-hundred-and-twenty-eight base pair bins to single bases, and the constraint is that the output size grows as resolution increases while fine-grained targets become dominated by counting noise, since the reads attributable to any individual base are few. The third is output modality, which expanded from a single assay to eleven simultaneously, and the constraint is that multi-task training requires genuinely shared structure across the assays and a loss appropriate to each data type, since counts, probabilities and contact matrices cannot share one objective. The fourth is cell-type conditioning, which moved from fixed output heads to supplying the condition as an input, and the constraint there is conceptual rather than computational: a head stores cell identity in the parameters, so a new cell type needs new parameters and hence new data, whereas an input stores it in the data and a new cell type is simply a new input value.

**Grading keywords:** context, 1 kb to 1 Mb, limited by quadratic attention cost (0.5); resolution, 128 bp to 1 bp, limited by output size and counting noise (0.5); modality, one to eleven, needing shared structure and per-type losses (0.5); conditioning, heads to inputs, parameters versus data (0.5).

</details>

**Q2.** Why do context and resolution trade against each other, with arithmetic?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The number of tokens a model attends over is the window length divided by the bin size, and self-attention compares every token with every other, so its cost grows as the square of that number. Doubling the context length or halving the bin size each double the token count and therefore quadruple the attention cost, which means the two desiderata compete for the same budget. Concretely, five hundred and twenty-four kilobases at thirty-two base pair bins gives sixteen thousand three hundred and eighty-four tokens and roughly two hundred and seventy million token pairs per head per layer, which exceeds available memory, whereas the same window at one hundred and twenty-eight base pairs gives four thousand and ninety-six tokens and about sixteen times fewer pairs. The architectures in this lineage are four different answers to obtaining both: Basenji dilates its convolutions so the receptive field grows exponentially with depth at linear parameter cost; Enformer attends at a coarse resolution; Borzoi and AlphaGenome attend coarsely and then recover resolution with U-Net upsampling and skip connections; and Cerberus replaces attention altogether with bidirectional state-space blocks whose cost is linear rather than quadratic in sequence length.

**Grading keywords:** tokens equal window over bin size, attention is quadratic in tokens, so both desiderata compete (0.75); correct arithmetic for 524 kb at 32 bp versus 128 bp (0.75); the four answers, dilate, attend coarsely, upsample, replace attention (0.75).

</details>

**Q3.** What did Borzoi improve over Enformer, and how was it afforded?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Borzoi changed the target, the context, the resolution and the loss. The target moved from CAGE, which measures only the five-prime cap and therefore reports transcription start site activity, to full RNA-seq coverage, which additionally informs exon usage, splice sites, three-prime ends and gene-level abundance, so a single model can score variants on transcription, splicing, polyadenylation and stability rather than on initiation alone. The context grew from one hundred and ninety-six thousand to five hundred and twenty-four thousand base pairs, which is what allows whole gene bodies to fit in the window, and the resolution improved from one hundred and twenty-eight to thirty-two base pairs, which is what makes exon boundaries visible. The loss was split into a Poisson term on summed coverage and a multinomial term on the shape of the profile, with shape weighted five times more heavily, so that where the signal lies is rewarded separately from how much of it there is. The finer resolution was afforded not by attending more finely, which would have been infeasible, but by keeping attention at one hundred and twenty-eight base pairs and adding two U-Net upsampling stages with skip connections to recover thirty-two base pairs afterwards. The gains were substantial on variant effects, with eQTL classification area under the curve of zero point seven nine four against zero point seven four seven and effect-size correlation of zero point three three four against zero point two two seven, though it was worse than Enformer on average DNase correlation.

**Grading keywords:** CAGE to RNA-seq coverage, adding splicing, polyadenylation, stability and gene abundance (0.75); context to 524 kb and resolution to 32 bp with their purposes (0.5); Poisson plus multinomial shape loss with shape weighted (0.5); resolution afforded by coarse attention plus U-Net upsampling, not finer attention (0.75); the eQTL numbers and the DNase regression (0.25).

</details>

**Q4.** Why is Cerberus's experimental design more important than its numbers?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Because the numbers only mean something given the design. Cerberus replaced Borzoi's transformer blocks with Hydra, a bidirectional state-space block built on Mamba-2, while holding the rest of the architecture and the training data fixed, so any difference is attributable to the long-range block rather than to the many other things that usually change at the same time. That matters because ASAP demonstrated empirically that this confound is real: for high-resolution accessibility prediction the input stem accounted for more of the variation between model families than the backbone did, so published claims that one backbone family is superior for genomics were measuring the wrong component. Everything Cerberus does afterwards — the seven-hundred-and-eighty-six-kilobase context, the enlarged track collection and the eight-member ensemble — is the scaling of an already-validated choice and should not be cited as evidence for the architecture, and indeed the ensemble is a reason to treat the headline comparison against a single Borzoi model cautiously. The general lesson is that an architecture comparison which varies more than one component at a time produces numbers that cannot be attributed, however large they are.

**Grading keywords:** one component swapped with architecture and data held fixed, so the difference is attributable (0.75); the ASAP precedent showing the stem dominated the backbone, making the confound real (0.75); subsequent scaling is not evidence for the architecture, and the ensemble complicates the comparison (0.75).

</details>

**Q5.** State the head-versus-input principle and give three instances.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The principle is that information held in a model's parameters requires new parameters, and therefore new data and training, for every new value it must cover, whereas information supplied as an input requires only a new input value; the first amounts to a lookup table over the values observed during training and the second makes the model a function of that variable, and only the second can be evaluated where no data exist. Three instances: Akita stores cell type in five separate output heads and therefore cannot predict folding in an unseen cell type, while C.Origami supplies CTCF ChIP-seq and accessibility as inputs so that changing the cell type changes the input and an unseen cell type becomes predictable; AlphaGenome 1 emits a fixed catalogue of mostly bulk tracks and so cannot be asked about a cell type without a head, while AlphaGenome 2 takes the cell state as a joint input and generalises to states never seen without retraining; and scooby and Scooby-2 occupy an intermediate position, since attaching a cell-specific decoder is a sophisticated head and still stores identity in parameters, which is precisely why their ceiling is set by what the backbone represents. A fourth instance outside the sequence models is SpaRank's context embedding, which lets one pretrained deconvolution model serve several tissues.

**Grading keywords:** states the principle, parameters need data per value while inputs need only a value, lookup table versus function (0.75); Akita heads versus C.Origami inputs (0.5); AlphaGenome 1 catalogue versus AlphaGenome 2 conditioning (0.5); scooby's decoder as an intermediate case bounded by the backbone (0.5); SpaRank as a fourth instance (0.25).

</details>

**Q6.** Why is distal enhancer prediction still unsolved after five architectural generations?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Because the limitation is in the training data rather than in the architecture, and five generations of architectural change do not touch it. Karollus and colleagues showed that genuine regulators are concentrated near the transcription start site while candidate positions are spread roughly uniformly across the window, so the ratio of positives to candidates falls steeply with distance; under that distribution the loss-optimal strategy is to rely on proximal sequence and largely ignore distal sequence, because attempting to learn distal rules from very few examples risks fitting noise for little gain in loss. Enlarging the receptive field therefore does not help, since more window does not create more learnable distal positives, and the evidence bears this out: an independent benchmark of Enformer, Borzoi, Cerberus, NTv3, AlphaGenome and AlphaGenome 2 on two K562 CRISPR interference screens found that all six systematically underpredict knockdown magnitude with the gap widening as enhancer-to-gene distance increases, AlphaGenome 2's gains stop at about one hundred kilobases, and Cerberus does not improve on Borzoi here at all. That the failure is shared across every architecture trained on the same observational data is itself the diagnosis. Fixing it requires changing the data or the objective, by training or fine-tuning on interventional measurements such as CRISPR interference screens, by reweighting so distal positives are not swamped, or by augmenting with enhancers relocated to a range of distances.

**Grading keywords:** positives concentrate proximally while candidates are uniform, so the positive ratio falls with distance (0.75); the loss-optimal strategy is to ignore distal sequence, so a larger window does not help (0.75); the six-model CRISPRi evidence, with AlphaGenome 2's ~100 kb limit and Cerberus's lack of gain (0.75); the shared failure implicates data; fixes are interventional data, reweighting or augmentation (0.5).

</details>

**Q7.** How does the blurring problem connect the 1D and 3D branches?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Both branches ran into the same consequence of using a regression objective, namely that a model trained with squared error converges to the conditional mean of the target given the input, and when many outputs are plausible for one input the mean of them is smoother than any of them. In the three-dimensional branch this shows up as blur: every encoder-decoder contact-map predictor produces smooth maps because the plausible maps for a sequence differ in where their sharp features sit, and averaging smears those features across all of those positions, which is why HiCDiffusion added a generative component that predicts the residual rather than trying to fit a sharper mean. In the one-dimensional branch the same issue appears as a loss-design problem and was solved differently: Borzoi split its objective into a Poisson term on the summed coverage and a multinomial term on the shape of the profile, weighting shape five times more heavily, so that getting the distribution of signal right is rewarded separately from getting its magnitude right. The same pattern also appears outside sequence models in MAGIC, where neighbourhood averaging recovers gene-gene relationships but erases rare populations and invalidates downstream testing. The unifying lesson is that when the quantity of interest is the fine structure of a prediction, an objective that scores only agreement with the mean produces a model that gets the mean right and the structure wrong, and the remedies are to decompose the objective or to model the distribution rather than its expectation.

**Grading keywords:** regression converges to the conditional mean, which is smoother than any plausible output (0.75); the 3D manifestation is blur, addressed by HiCDiffusion's residual generative component (0.75); the 1D manifestation is loss design, addressed by Borzoi's shape-plus-count split (0.75); MAGIC as a further instance; the unifying lesson and its two remedies (0.5).

</details>

**Q8.** A new model claims a longer context. What do you ask?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** First, whether the extra context is used rather than merely available, because Karollus and colleagues showed that Enformer drew most of its explained variance from about a third of its window and that roughly ninety per cent of its prediction variance came from the promoter where the measured promoter and enhancer contributions were fifty-four and thirty-six per cent; a nominal receptive field is not the context actually exploited. The test is a distance-resolved ablation, replacing sequence at increasing distances with dinucleotide-preserving shuffles and measuring how the prediction responds as a function of distance, rather than simply comparing two window sizes. Second, what else changed, since a longer context is usually introduced alongside a new long-range block, more tracks, a different resolution and a different read-out, and a comparison that varies all of them cannot attribute the gain to context, which is the lesson of both ASAP and Cerberus. Third, how the gain is distributed, since performance should be reported stratified by distance to the transcription start site rather than aggregated, as Cerberus's own breakdown showed its advantage confined to the three to one hundred kilobase band. Fourth, whether the gain survives interventional evaluation, because observational benchmarks and CRISPR interference screens have been shown to come apart and distal effects remain systematically underpredicted by every model tested. Fifth, the cost, in parameters, compute and inference time, and whether a parameter-matched shorter-context model would do as well.

**Grading keywords:** is the context used, citing Karollus's window and promoter-variance findings, tested by distance-resolved shuffle ablation (0.75); what else changed, per ASAP and Cerberus (0.5); distance-stratified reporting, per Cerberus's 3–100 kb breakdown (0.5); does it survive interventional CRISPRi evaluation (0.5); cost and a parameter-matched control (0.25).

</details>

**Q9.** Write the three-sentence summary of this field you would give in an exam.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Sequence-to-function models have advanced along four axes — context from about a kilobase to a megabase, resolution from one-hundred-and-twenty-eight base pair bins to single bases, output from one assay to eleven simultaneously, and cell-type handling from fixed output heads to conditioning on cell state as an input — with each advance bought by relieving a specific computational constraint, principally the quadratic cost of attention, which was addressed successively by dilated convolutions, by attending at coarse resolution, by coarse attention with U-Net upsampling, and finally by replacing attention with sub-quadratic bidirectional state-space blocks. The accompanying methodological lessons recur across the whole field and are as examinable as the models: known symmetries belong in the architecture rather than being learned, the loss determines the character of the output so that regression objectives blur and must be decomposed or replaced, information held in parameters does not generalise while information supplied as input does, and a model's nominal receptive field is not the context it actually uses. What has not improved is as important as what has: distal enhancer effects are systematically underpredicted by every model tested on interventional CRISPR interference screens with the gap widening with distance, personal-genome prediction remains far below genotype-based baselines, and because the failure is shared by every architecture trained on the same observational data the diagnosis is that the limitation lies in the training data rather than in the architecture, so progress there requires interventional data rather than a better backbone.

**Grading keywords:** the four axes with the constraint and the four successive answers to attention cost (0.75); the four recurring methodological lessons (0.75); the unsolved problems, distal effects and personal genomes, with the evidence (0.5); the data-not-architecture diagnosis and what follows from it (0.5).

</details>
