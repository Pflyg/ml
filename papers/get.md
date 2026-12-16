# GET: A Foundation Model of Transcription from Chromatin Accessibility

**Paper:** Fu, X., Mo, S., Buendia, A., Laurent, A. P., Shao, A., Alvarez-Torres, M. del M., Yu, T., Tan, J., Su, J., Sagatelian, R., Ferrando, A. A., Ciccia, A., Lan, Y., Owens, D. M., Palomero, T., Xing, E. P. & Rabadan, R. "A foundation model of transcription across human cell types." *Nature* 637(8047), 965–973 (23 January 2025). [doi:10.1038/s41586-024-08391-z](https://doi.org/10.1038/s41586-024-08391-z) · preprint [bioRxiv 2023.09.24.559168](https://doi.org/10.1101/2023.09.24.559168) · commentary: "A chromatin-based model for deciphering gene interactions," *Nature Biotechnology* (2025)
**Lecture link:** L4/L5 — the **accessibility-based** alternative to sequence-only prediction. Compare [Decima](papers/decima.md) and [Borzoi](papers/borzoi.md) (sequence only), [EPCOT](papers/epcot.md) and [ChromBPNet](papers/chrombpnet.md) (also use accessibility), [BPNet](papers/bpnet.md) (motif syntax), [ChromHMM](papers/chromhmm.md), [UniversalEPI](papers/universalepi.md).
**Keywords:** GET, general expression transformer, chromatin accessibility, scATAC-seq, pseudobulk, motif binding score, position weight matrix, masked pretraining, regulatory syntax, transcription factor interaction, LiNGAM, causal discovery, STRING, unseen cell type, lentiMPRA, glioblastoma, interpretability, 213 cell types

> **🔑 INPUT → OUTPUT**
>
> | | Specification |
> |---|---|
> | **Input** | (cite index="72-1">A region-by-feature matrix per sample. Rows are accessible peaks from scATAC across a genomic locus spanning more than 2 Mbp. Columns are transcription factor motif binding scores from known position weight matrices, grouped by sequence similarity to reduce redundancy. Accessibility can optionally be added as a feature.</cite> |
> | **Output** | (cite index="72-2">During fine-tuning, strand-specific expression for each region, assigned by overlap with an expressed gene's promoter, reported as log₁₀ TPM. During pretraining, masked motif scores and optionally accessibility.</cite> |
> | **Shape** | (regions × motif features) over a >2 Mb locus → (expression per region) |
> | **Crucially NOT an input** | **Raw DNA sequence.** (cite index="72-1">The motif-only version is the main input and raw DNA sequence is not a model input.</cite> Sequence enters only indirectly, pre-digested into motif scores. |

> **TL;DR.** Every model in the Borzoi/AlphaGenome line reads **DNA sequence** and must learn motif grammar from scratch. GET does the opposite: it hands the model **motif scores over accessible peaks** and asks it to learn the *syntax* — how regulatory elements combine to produce expression. Pretraining is masked prediction of regulatory elements across (cite index="63-1">213 human fetal and adult cell types</cite>, then fine-tuning on paired accessibility and RNA. (cite index="66-1">Relying exclusively on chromatin accessibility data and sequence information, GET achieves experimental-level accuracy in predicting gene expression even in previously unseen cell types.</cite> The payoff is interpretability: because features *are* transcription factors, the model's internals can be read as **TF–TF interactions**, two of which were validated experimentally.

> **🧭 EXAM USE.** Four things. (1) **Accessibility-as-input versus sequence-as-input** — the central trade-off in this part of the course, and GET is the clean example of one side. (2) **Why motif scores rather than DNA** buys interpretability and costs variant scoring. (3) The **unseen-cell-type result** and why the baselines it beats matter more than the number. (4) The **LiNGAM causal step**, because "foundation model that outputs a causal graph" is unusual and the precision figure is quotable.

---

## 0. The paper section by section

| Section | What it does | Where |
|---|---|---|
| **Intro** | (cite index="66-1">Computational models of transcription lack generalizability to accurately extrapolate to unseen cell types and conditions</cite> | §1 |
| **Model** | Region × motif input; masked pretraining; fine-tuning head | §2–3 |
| **Results 1** | Expression prediction, including left-out cell types | §4 |
| **Results 2** | Transfer: fetal → adult, zero-shot MPRA, tumour cells | §4 |
| **Results 3** | TF interaction inference via LiNGAM, STRING comparison | §5 |
| **Results 4** | Experimental validation of two predicted interactions | §5 |
| **Discussion** | Accessibility reliance, homolog resolution, no variant effects | §6 |

**How the Results work as an argument.** Accuracy on seen cell types would prove little, so the argument is built on **generalisation**: a left-out cell type, then a different developmental stage, then a different assay entirely, then tumour cells from individual patients. Each step moves further from the training distribution. The interaction inference is then a separate claim — not that the model predicts well, but that its internals contain extractable biology — and it is the only part supported by new wet-lab experiments, which is why it carries disproportionate weight.

---

## 1. The central design choice

🧮 **Sequence-as-input versus accessibility-as-input: the trade-off to be able to argue both ways.**

| | Sequence-only ([Borzoi](papers/borzoi.md), [Decima](papers/decima.md), [AlphaGenome](papers/alphagenome.md)) | Accessibility-based (**GET**, [EPCOT](papers/epcot.md), [UniversalEPI](papers/universalepi.md)) |
|---|---|---|
| **What is given** | The genome, raw | Which elements are open, in this cell type |
| **What must be learned** | Motif grammar *and* syntax *and* cell-type specificity | Syntax only |
| **Cell-type specificity comes from** | Learned output heads / conditioning | **The input itself** — accessibility differs by cell type |
| **Can score a variant** | Yes — change a base, re-predict | **No** — a base change does not change a motif-score-over-peaks input in any principled way |
| **Needs an assay at inference** | No | **Yes** — scATAC in the cell type of interest |
| **Generalises to a new cell type** | Only to trained output classes | **Yes, natively** — supply that cell type's accessibility |

**The decisive asymmetry.** A sequence-only model has a fixed input (the genome is the same in every cell) and must therefore encode cell-type specificity in its *parameters*, which is why it can only predict for cell types it was trained on. GET's input **already differs by cell type**, so a new cell type is simply a new input matrix. That is why (cite index="66-1">GET achieves experimental-level accuracy even in previously unseen cell types</cite> — the generalisation is structural, not learned. The price is that you must run scATAC-seq on any cell type you want a prediction for, and that **you cannot ask what a mutation would do**, because the input representation has no nucleotides in it.

⚖️ **Why "accessibility is cheating" is a bad objection, and what the good objection is.** The cheap criticism is that accessibility is downstream of the thing being predicted, so the task is easier. But the relevant baseline is reported and is weak: (cite index="72-6">TSS accessibility alone gives r = 0.47 on the left-out fetal astrocyte, against GET's r = 0.94</cite>, so accessibility by itself does not answer the question — the syntax the model learns over the accessible elements is doing most of the work. **The good objection is circularity of a different kind**: accessibility and expression are both read out from the same cell population, so study-level technical effects are shared between input and target, and a held-out *cell type* from the same atlas is not a held-out *experiment*. The adult-from-fetal and glioblastoma-patient results partly address this, which is presumably why they are there.

---

## 2. The input representation

(cite index="72-1">Rows are accessible peaks across a locus spanning more than 2 Mbp; columns are motif binding scores from known position weight matrices, grouped by sequence similarity to reduce redundancy.</cite>

🧮 **Three things this encoding decides.**

**(i) Grouping motifs by similarity is a necessity, not a tidying step.** Position weight matrices in the standard databases are massively redundant — many TFs in a family bind near-identical motifs, so their scores are near-collinear. Feeding collinear features to an attention model means any attribution is split arbitrarily between them, which would destroy exactly the interpretability the paper is built on. Grouping makes each feature a *motif family*, which is identifiable. The cost is stated honestly: (cite index="72-8">limited resolution to separate TF homologs with similar motifs</cite> — so GET can say "a GATA-family factor acts here" but not reliably which GATA.

**(ii) Peaks as rows makes the model's unit a regulatory element.** Attention is then over elements rather than over positions, so an attention weight has a direct reading — "this element matters for that promoter" — which is what makes the model interpretable at all. A sequence model's attention is over 128 bp bins and means much less.

**(iii) >2 Mbp of context, with no quadratic-cost problem.** Because the sequence is pre-reduced to a few hundred or thousand peaks, a transformer over elements spans megabases cheaply. **This sidesteps the entire context-length arms race** ([Enformer](papers/enformer.md)'s attention, [Cerberus](papers/cerberus.md)'s Mamba, [HyenaDNA](papers/dna-language-models.md)'s long convolutions) — the length problem was created by working at base resolution, and it dissolves once the input is a peak list.

---

## 3. Pretraining and fine-tuning

(cite index="72-3">Pretraining is self-supervised, using random masking of regulatory elements across 213 human fetal and adult cell types with pseudobulk scATAC data; 153 of these cell types also have expression data. Fine-tuning uses the same architecture with a different output head, trained on paired scATAC and RNA data, and both leave-cell-type-out and single-sample fine-tuning are tested.</cite> (cite index="70-1">Pretraining used an atlas of chromatin accessibility encompassing 1.3 million nuclei.</cite>

🧮 **What masked pretraining over regulatory elements actually teaches.** Masking a peak and asking the model to reconstruct its motif content from the surrounding peaks forces the model to learn **which elements co-occur in a regulatory neighbourhood** — that a GATA-bearing enhancer tends to sit near particular other elements in erythroid contexts, for instance. That is regulatory syntax, and it is learnable from accessibility alone, which matters because (cite index="62-1">accessibility data without paired expression measurement</cite> is far more abundant than paired data. The division of labour is clean: pretraining learns syntax from 213 cell types, fine-tuning learns the syntax-to-expression map from the 153 with RNA.

---

## 4. Results

| Test | GET | Baseline |
|---|---|---|
| **Left-out fetal astrocyte** | (cite index="72-6">r = 0.94 (R² = 0.88)</cite> | (cite index="72-6">r = 0.83 for the top correlated cell type; r = 0.47 for TSS accessibility; replicate correlations 0.92–0.99</cite> |
| **Adult cell types from fetal training** | (cite index="72-6">average R² = 0.53</cite> | (cite index="72-6">0.33 for the fetal baseline</cite> |
| **Zero-shot lentiMPRA** | (cite index="72-6">r = 0.56</cite> | (cite index="72-6">0.44 for Enformer</cite> |
| **Glioblastoma tumour cells** | (cite index="72-6">zero-shot r = 0.68, rising above 0.90 with single-patient fine-tuning</cite> | — |

⚖️ **How to read the astrocyte result, which is the headline.** The number to anchor on is not 0.94 but the two baselines beside it. **Replicate correlations are 0.92–0.99**, so 0.94 is inside the range of experimental reproducibility — that is what "experimental-level accuracy" means and it is a legitimate way to state a ceiling. More importantly, **the top correlated cell type gives 0.83**: that baseline simply copies the expression profile of the most similar cell type in training, and beating it by 0.11 is the real claim, because it shows the model is doing something beyond nearest-neighbour retrieval. **Always look for that baseline in a cell-type-generalisation paper** — a model can score very well on a held-out cell type purely because a similar one was in training, which is the same retrieval-versus-prediction confound that the 2026 perturbation literature has raised against [STATE](papers/state.md) and foundation models generally.

🧮 **Why the zero-shot MPRA comparison is the most surprising result.** A massively parallel reporter assay measures the activity of synthesised sequences outside their genomic context — so it is a different assay, a different readout and sequences GET never saw as peaks. That GET transfers at all is notable; that it beats Enformer, a sequence model, at r = 0.56 against 0.44 is odd, since Enformer takes sequence and MPRA is a sequence assay. The likely explanation is that MPRA activity is substantially driven by motif content, which is GET's native representation, whereas Enformer must additionally decide how the sequence would behave in a genomic context it does not have. **Do not over-read it**: one comparison, one assay, and Enformer was not designed for this.

---

## 5. Interpretability and the causal step

(cite index="72-5">Interpretability comes from region and motif contribution scores computed from the model. For causal discovery, a cell-type-agnostic gene-by-motif matrix is analysed with LiNGAM to produce a directed graph. Predicted pairs are compared to STRING physical interactions, with precision at the top 1% of 25.2% for the causal approach, versus 5.6% by chance. Structural follow-up uses AlphaFold predictions.</cite>

(cite index="72-7">Experimental validation: co-immunoprecipitation supports a TFAP2A–ZFX interaction; BioID shows PAX5 interacts with NR2C2, and the G183S mutation increases that interaction.</cite>

🧮 **Why LiNGAM and not correlation.** Correlating motif contributions would give an undirected association, and TF pairs co-occur for many reasons — shared accessibility, shared cell-type specificity — so the association is confounded. LiNGAM (linear non-Gaussian acyclic model) exploits **non-Gaussianity** to orient edges: in a linear structural model with non-Gaussian noise, the direction of causation is identifiable from the data, which it is not under Gaussian noise. So the method extracts a *directed* graph where a correlation-based analysis could only give a network. The assumptions — linearity, acyclicity, non-Gaussian noise — are strong, and acyclicity in particular is biologically dubious for transcription factors, which routinely form feedback loops.

⚖️ **What the 25.2% versus 5.6% actually establishes.** A 4.5-fold enrichment over chance in the top 1% is a real signal, and comparing against STRING physical interactions is the right external reference. But three cautions belong in any answer. **First**, 25.2% precision means roughly three-quarters of the top predictions are not in STRING, and while some may be novel, most are probably wrong. **Second**, STRING is itself incomplete and biased toward well-studied proteins, so both the numerator and the denominator are uncertain — a predicted interaction between two obscure factors cannot be scored. **Third**, the two experimentally validated pairs were selected after the fact from the predictions, so they demonstrate that the method *can* find real interactions, not the rate at which it does. **The honest summary: GET generates a prioritised, enriched hypothesis list, which is a genuinely useful thing, and is not a map of TF interactions.**

---

## 6. Limitations

(cite index="72-8">Reliance mainly on chromatin accessibility data. Limited resolution to separate TF homologs with similar motifs. Training on coarse cell states and region-level sequence information only. Variant effects are not yet modeled, and the authors note that nucleotide-level perturbation data would help calibrate it.</cite>

Add to the authors' list:
- **An assay is required at inference** — scATAC in the cell type of interest, which is the standing cost of the whole accessibility-based approach, and the reason sequence-only models remain necessary (§1).
- **No variant scoring, structurally** — a single-base change does not alter a motif-score-over-peaks input in any principled way, so the most important current application of sequence models is simply outside GET's reach. (cite index="70-1">Future iterations could incorporate 3D chromatin architecture and histone modifications.</cite>
- **Accessibility and expression share technical structure**, so a held-out cell type from the same atlas is not a held-out experiment (§1).
- **LiNGAM assumes acyclicity**, which transcription-factor networks violate by design (§5).
- **Interaction precision is 25.2%**, with validated pairs selected post hoc (§5).
- **Pseudobulk, coarse cell states** — the same collapse of continuous state discussed on [Decima](papers/decima.md) and [MrVI](papers/mrvi.md).

---

## 7. Exam-style questions

**Q1.** State GET's input and output exactly, and say what is conspicuously absent from the input.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The input is a region-by-feature matrix for each sample, in which the rows are accessible peaks called from single-cell ATAC data across a genomic locus spanning more than two megabases, and the columns are transcription factor motif binding scores computed from known position weight matrices, grouped by sequence similarity so as to reduce redundancy between near-identical motifs; chromatin accessibility itself may optionally be supplied as an additional feature. The output during fine-tuning is strand-specific expression for each region, assigned by overlap with the promoter of an expressed gene and reported as the logarithm base ten of transcripts per million, while during self-supervised pretraining the model predicts masked motif scores and, optionally, accessibility. What is conspicuously absent from the input is raw DNA sequence: the motif-only formulation is the principal version of the model, and sequence enters only indirectly, having been pre-digested into motif scores before the model sees anything. This single fact explains most of GET's properties, both the interpretability, since the features are named transcription factors rather than learned filters, and the central limitation, since without nucleotides in the input there is no principled way to ask what a single-base substitution would do.

**Grading keywords:** rows are scATAC peaks over a >2 Mb locus; columns are PWM motif binding scores grouped by similarity; accessibility optional (0.75); output is strand-specific per-region expression as log10 TPM, assigned by promoter overlap (0.5); pretraining predicts masked motif scores (0.25); raw DNA sequence is not an input, entering only pre-digested as motif scores (0.5); links this to both interpretability and the inability to score variants (0.25).

</details>

**Q2.** Compare accessibility-as-input with sequence-as-input. Which generalises to a new cell type, and why?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** A sequence-only model such as Borzoi, Decima or AlphaGenome receives the genome, which is essentially identical in every cell of an organism, so its input carries no information about which cell type is being asked about; cell-type specificity must therefore be encoded in the model's parameters, whether as per-cell-type output heads or as a learned conditioning, and consequently the model can only predict for cell types that were in its training set. An accessibility-based model such as GET receives which regulatory elements are open in this particular cell type, so the input itself already differs between cell types; a new cell type is then simply a new input matrix rather than a new parameter, and generalisation to an unseen cell type is structural rather than learned. That is why GET is reported to achieve experimental-level accuracy even in previously unseen cell types. The price is twofold. An assay is required at inference time, namely single-cell ATAC data in whatever cell type a prediction is wanted for, whereas a sequence model needs nothing. And variant effect prediction becomes impossible in principle, because changing one base does not change a matrix of motif scores over called peaks in any principled way, so the application that currently dominates the sequence-model literature lies outside GET's reach entirely. The two approaches are therefore complementary, and the right summary is that cell-type generalisation and variant scoring trade off against each other depending on where the cell-type information enters.

**Grading keywords:** the genome is identical across cells, so a sequence model must encode specificity in parameters and is limited to trained cell types (0.75); accessibility input differs by cell type, so a new cell type is a new input, giving structural generalisation (0.75); costs are an assay at inference and no variant scoring, the latter because a base change does not alter a motif-score-over-peaks input (0.75); the two are complementary, with the trade-off named (0.25).

</details>

**Q3.** Why are motifs grouped by sequence similarity, and what does that cost?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Because position weight matrices in the standard motif databases are heavily redundant: many transcription factors within a family bind nearly identical sequences, so their computed binding scores across a set of peaks are nearly collinear. Supplying collinear features to an attention-based model has a specific and damaging consequence for this paper, namely that any attribution or contribution score is divided arbitrarily between the collinear features, since the model can place weight on any of them with equivalent effect on the prediction; that would destroy precisely the interpretability on which GET's central claims about transcription factor interactions rest. Grouping by similarity makes each feature correspond to a motif family, which is identifiable, so a contribution score can be attributed to a family with confidence. The cost is stated plainly by the authors as limited resolution to separate transcription factor homologs with similar motifs, which means GET can establish that a factor of the GATA family acts at a given element but cannot reliably say which GATA family member, and the same applies to other large families. For the interaction inference this matters because a predicted interaction is really between motif families rather than between specific proteins, so moving from the prediction to an experiment requires choosing a representative member, which is an additional assumption the validation experiments necessarily make.

**Grading keywords:** PWM databases are redundant, so family members' scores are near-collinear (0.5); collinear features split attributions arbitrarily, destroying the interpretability the paper depends on (0.75); grouping makes each feature an identifiable motif family (0.5); the cost is inability to resolve homologs, so predictions are between families and the validation must pick a representative (0.75).

</details>

**Q4.** GET achieves r = 0.94 on a left-out cell type. Why are the baselines beside that number more important than the number?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Because the number alone cannot distinguish prediction from retrieval. Two baselines are reported with it and each bounds the claim in a different direction. Replicate correlations for the assay are between zero point nine two and zero point nine nine, so a correlation of zero point nine four lies within the range of experimental reproducibility; this is what the phrase experimental-level accuracy means, and it is a legitimate way to state a ceiling, since no model can be expected to exceed the agreement between repeated measurements of the same thing. The more important baseline is the top correlated cell type, which achieves zero point eight three: that baseline simply copies the expression profile of the most similar cell type present in training, so it establishes how much of the held-out cell type's expression is obtainable by nearest-neighbour retrieval with no modelling at all. GET's real claim is the gap of about zero point one one above it, which is what demonstrates that the model does something beyond retrieving a similar training example. A third baseline, transcription start site accessibility alone, gives zero point four seven and shows that the accessibility input does not by itself answer the question, so the learned syntax over accessible elements is carrying most of the work. The general lesson, which applies well beyond this paper, is that any claim of generalisation to a held-out cell type must be accompanied by a nearest-training-cell-type baseline, because otherwise a high score is compatible with pure retrieval; the same confound underlies the recent criticism of perturbation foundation models, where retrieval-based approaches have matched or beaten trained models.

**Grading keywords:** replicate correlations 0.92–0.99 bound the achievable ceiling and define "experimental-level" (0.5); top correlated cell type at 0.83 is a nearest-neighbour retrieval baseline, so the real claim is the gap above it (0.75); TSS accessibility at 0.47 shows accessibility alone is insufficient, so syntax does the work (0.5); the general lesson that cell-type generalisation claims need a retrieval baseline, with the perturbation-model parallel (0.5).

</details>

**Q5.** How does GET span more than 2 Mb without the context-length problem that drives Enformer and Cerberus?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Because the context-length problem is a consequence of working at base-pair resolution, and GET does not. Self-attention costs time and memory quadratic in the number of tokens, so a model whose tokens are nucleotides or small sequence bins faces a hard limit on how much genomic distance it can cover, which is what produced the sequence of architectural responses in that literature: Enformer replacing dilated convolutions with attention to reach about two hundred kilobases, Borzoi extending to over five hundred kilobases, Cerberus substituting bidirectional Mamba blocks for the transformer to obtain linear scaling, and HyenaDNA and Caduceus using long implicit convolutions and state-space models respectively to reach very long contexts. GET's tokens are not sequence positions but accessible peaks, of which there are at most a few hundred or a few thousand within a locus, so a transformer over elements spans several megabases at trivial cost. The length problem dissolves rather than being solved. There is a further benefit beyond efficiency: because attention operates over regulatory elements rather than over fixed-width bins, an attention weight has a direct interpretation as the relevance of one element to a particular promoter, which is a large part of why GET is interpretable at all, whereas attention between one hundred and twenty-eight base pair bins in a sequence model corresponds to no biological object. The cost of the reduction is that everything inside a peak and everything outside the called peaks is discarded before the model begins.

**Grading keywords:** quadratic cost arises from base-resolution tokens, with the Enformer, Borzoi, Cerberus and Hyena/Caduceus responses named (0.75); GET's tokens are peaks, a few hundred to a few thousand, so megabases are cheap and the problem dissolves (0.75); attention over elements is interpretable where attention over bins is not (0.5); the cost is discarding within-peak and non-peak sequence (0.25).

</details>

**Q6.** Explain the LiNGAM step and what the 25.2% precision does and does not establish.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** A cell-type-agnostic gene-by-motif matrix derived from the model's contribution scores is analysed with LiNGAM, a linear non-Gaussian acyclic model, to produce a directed graph of transcription factor relationships. LiNGAM is used rather than correlation because correlating motif contributions would yield only undirected associations, and transcription factor pairs co-occur for many reasons that have nothing to do with interaction, including shared accessibility and shared cell-type specificity, so the association is confounded and carries no direction. LiNGAM exploits non-Gaussianity of the noise: in a linear structural equation model with non-Gaussian noise the orientation of each edge is identifiable from observational data, which it is not when the noise is Gaussian. Its assumptions are correspondingly strong, namely linearity, acyclicity and non-Gaussian noise, and acyclicity is biologically questionable for transcription factors, which routinely participate in feedback loops. The reported precision of twenty-five point two per cent in the top one per cent of predictions, against five point six per cent expected by chance, is a genuine four-and-a-half-fold enrichment and is evaluated against STRING physical interactions, which is an appropriate external reference. What it establishes is that the model's internals contain extractable, enriched information about protein interactions. What it does not establish is a map of transcription factor interactions, for three reasons: roughly three-quarters of the top predictions are absent from STRING and most of those are probably wrong rather than novel; STRING is itself incomplete and biased toward well-studied proteins, so both numerator and denominator are uncertain and a predicted interaction between two obscure factors cannot be scored at all; and the two experimentally validated pairs, the TFAP2A–ZFX interaction supported by co-immunoprecipitation and the PAX5–NR2C2 interaction shown by BioID, were selected from the predictions after the fact, so they show the method can find real interactions but say nothing about the rate at which it does.

**Grading keywords:** LiNGAM on a gene-by-motif matrix gives a directed graph; correlation would be undirected and confounded by shared accessibility and specificity (0.75); non-Gaussianity makes edge orientation identifiable, with linearity and acyclicity as strong assumptions, acyclicity dubious for TFs (0.75); 25.2% versus 5.6% is a 4.5-fold enrichment against STRING (0.25); the three cautions, most top calls likely wrong, STRING incomplete and biased, validated pairs chosen post hoc (0.75).

</details>

**Q7.** Why is the zero-shot lentiMPRA result surprising, and how much should it be trusted?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** It is surprising for two reasons. First, a massively parallel reporter assay measures the regulatory activity of synthesised sequences placed outside their genomic context, so it is a different assay with a different readout from the paired accessibility and expression data GET was fine-tuned on, and the sequences were never seen by the model as called peaks; transferring at all is therefore notable. Second, and more pointedly, GET reaches a correlation of zero point five six against Enformer's zero point four four, and Enformer is a sequence model being evaluated on what is fundamentally a sequence assay, which is the regime one would expect it to own. The most plausible explanation is that reporter activity is substantially determined by the motif content of the tested fragment, which is exactly GET's native input representation, whereas Enformer receives raw sequence and must additionally infer how that sequence would behave within a genomic context that the assay has removed, so part of its capacity is spent modelling something the assay does not contain. How much to trust it is limited: this is a single comparison on a single assay, Enformer was not designed or calibrated for reporter prediction, and no confidence intervals or multiple-assay replication are reported, so the right reading is that GET's representation transfers surprisingly well to a motif-driven readout rather than that GET is generally superior to sequence models. A stronger version of the experiment would compare against sequence models trained or fine-tuned for reporter prediction, would cover several reporter datasets, and would stratify by whether the tested fragment overlaps an accessible region in the relevant cell type.

**Grading keywords:** different assay, different readout, sequences unseen as peaks, so transfer is notable (0.5); beating a sequence model on a sequence assay is the odd part (0.5); explanation is that MPRA activity is motif-driven, GET's native representation, while Enformer must model absent genomic context (0.75); limited trust, one comparison, Enformer not designed for it, no replication, with a stronger design proposed (0.5).

</details>

**Q8.** What is the strongest objection to GET's evaluation, and which results address it?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The weak objection, which should be dismissed, is that chromatin accessibility is downstream of expression so the task is made too easy; this is answered directly by the reported baseline in which transcription start site accessibility alone achieves a correlation of only zero point four seven against GET's zero point nine four, showing that accessibility by itself does not answer the question and that the learned syntax over accessible elements is doing most of the work. The strong objection is a different kind of circularity: accessibility and expression are measured from the same cell populations in the same studies, so study-level technical structure, including dissociation protocol, sequencing platform and peak-calling choices, is shared between the input and the target, and a cell type held out from the same atlas is therefore not a held-out experiment at all but a held-out label within a shared technical regime. A model could exploit that shared structure and appear to generalise across cell types while failing on data from a new source. Three results partly address it. Predicting adult cell types from fetal training moves across developmental stage and therefore across datasets, with an average coefficient of determination of zero point five three against zero point three three for the fetal baseline, and the much lower absolute value is itself informative about how much of the within-atlas performance was atlas-specific. The zero-shot lentiMPRA transfer moves to an entirely different assay. And the glioblastoma analysis moves to individual patients' tumour cells, with zero-shot correlation of zero point six eight rising above zero point nine with single-patient fine-tuning, which is the most convincing of the three because the data are clinical and from a different source. The remaining gap is that no evaluation uses accessibility and expression generated by an independent laboratory for the same cell type, which would isolate the shared-technical-structure concern cleanly.

**Grading keywords:** dismisses the weak objection using the TSS-accessibility baseline of 0.47 versus 0.94 (0.5); states the strong objection, shared study-level technical structure between input and target, so a held-out cell type is not a held-out experiment (0.75); fetal-to-adult transfer with 0.53 versus 0.33, and the low absolute value as evidence of atlas-specificity (0.5); MPRA as a different assay and glioblastoma patients as independent clinical data (0.5); the remaining gap, no independent-laboratory replication for the same cell type (0.25).

</details>

**Q9.** When would you use GET rather than Decima or AlphaGenome, and when not?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** I would use GET when I have single-cell ATAC data in the cell type of interest and the question is about that cell type's expression or its regulatory logic, particularly when the cell type is not represented in any sequence model's training set, since GET generalises there structurally while a sequence model cannot predict for an output class it does not have; when the cell type is a patient's tumour or another clinical sample, where the glioblastoma result shows single-sample fine-tuning lifts correlation above zero point nine; and when the goal is to generate hypotheses about which transcription factors act together, because the input features are named motif families and the LiNGAM step yields a directed, STRING-enriched candidate list, which no sequence model provides in comparable form. I would not use GET when the question concerns a genetic variant, which is the single most common application in this field, because a base substitution does not alter a matrix of motif scores over called peaks and so variant effects lie outside the model in principle, as the authors acknowledge; when no accessibility assay is available for the cell type, since the input cannot be constructed at all, whereas Decima or AlphaGenome need only the genome; when positional resolution within a locus is needed, for instance to distinguish a splicing from a promoter effect, which requires Borzoi-style track outputs; or when the distinction between specific members of a transcription factor family matters, since motifs are grouped and homologs are not resolved. In practice the two families answer different questions and a complete analysis uses both, with GET supplying cell-type-resolved regulatory logic where an assay exists and the sequence models supplying variant effects and positional detail where it does not.

**Grading keywords:** use GET with available scATAC for an untrained cell type, for clinical samples with single-sample fine-tuning, and for TF interaction hypotheses from named motif features (0.75); avoid for variants, since a base change does not alter the input, as the authors state (0.75); avoid without an accessibility assay, when positional resolution is needed, or when homolog resolution matters (0.75); the families are complementary and answer different questions (0.25).

</details>
