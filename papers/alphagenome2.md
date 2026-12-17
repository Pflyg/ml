# AlphaGenome 2: Conditioning on Cell State

**Model:** Google DeepMind, released **11 November 2026**. [DeepMind announcement](https://deepmind.google/blog/alphagenome-2-deciphering-how-cells-read-dna-to-better-understand-disease/) · served through the AlphaGenome API for non-commercial research. Check the accompanying paper for exact architecture and benchmark details before quoting them.
**Lecture link:** L4 (sequence-to-function) — the current state of the art. Read after [AlphaGenome](papers/alphagenome.md); compare [Cerberus](papers/cerberus.md) (Borzoi's successor, same generation), [Scooby](papers/scooby.md) / [Scooby-2](papers/scooby2.md) (single-cell conditioning), [Borzoi](papers/borzoi.md), [Enformer](papers/enformer.md).
**Keywords:** conditional model, cell state conditioning, cell type, 1 Mb context, U-Net, convolutional encoder, 11-block transformer, decoder, one condition per call, unseen cell types, zero-shot, single-cell eQTL, TenK10K, OneK1K, GTEx v11, recall at 90% precision, post-training, window normalisation, enhancer-gene benchmarks, API

**See also:** [Evo 2](papers/evo2.md) — the self-supervised contrast.


> **TL;DR.** AlphaGenome 1 emits a **fixed catalogue** of thousands of tracks for predefined, mostly **bulk** tissues and cell lines — so closely related cell types are blurred together and a cell type outside the catalogue cannot be predicted at all. AlphaGenome 2 **inverts the design**: it is a **conditional** model taking DNA sequence **and a specified biological condition** (a tissue, cell type or cell state) as joint inputs, returning the predicted read-outs for **that one condition per call**. It resolves closely related cell types, **generalises to entirely new cell types without retraining**, and adapts to unseen single-cell datasets without fine-tuning. On causal single-cell eQTLs in TenK10K it lifts **recall at 90% precision from 16% to 30%**, and it beats fine-tuned AlphaGenome 1, Borzoi and Scooby on single-cell eQTL and enhancer–gene benchmarks.

> **🧭 EXAM USE.** The one conceptual thing to understand is **fixed parallel outputs versus conditional outputs**, and why that single change is what buys generalisation to unseen cell types. This is the same architectural question as Akita's per-cell-type output heads versus C.Origami's cell-type *inputs* — and AlphaGenome 2 is that lesson applied at scale. Know the 16% → 30% figure and the "nearly twice as many variants" headline.

---

## 0a. In plain terms: the problem AlphaGenome 2 solves

🧮 **Start with what goes wrong in practice.** You have a non-coding variant from a GWAS — say a risk variant for Parkinson's disease. You want to know what it does. You run [AlphaGenome](papers/alphagenome.md) and it gives you predicted changes in accessibility, expression, splicing and contacts **for the cell types it was trained on**. But the variant probably acts in microglia, or in a dopaminergic neuron subtype, and if that cell type is not among AlphaGenome's output heads, the model has **nothing to say about it** — not an uncertain answer, but no answer at all, because there is no output unit for the prediction to appear in.

**That is the whole problem.** AlphaGenome's outputs are a **fixed list**. The list is long and useful, but it is finite and set at training time, and the cell types in which disease variants actually act are frequently not on it.

🧮 **The fix, stated as simply as possible.** Stop treating the cell type as *which output slot to read* and start treating it as *part of the question you ask*. Instead of one call producing thousands of outputs, you make **one call per condition**, supplying a description of that condition alongside the DNA. The model then answers: "given this sequence and this cellular condition, what happens?"

**Why this changes what is possible.** A new cell type is now a new **input value**, not a new parameter. If you can describe a condition in the same representation the model was trained to accept, you can ask about it — including conditions never seen during training. The output vocabulary is no longer closed.

⚖️ **The cost, in plain terms too.** You now need one forward pass per condition rather than getting all conditions at once, which is slower when you want many. And the model's ability to generalise to an unseen condition depends entirely on whether the **condition representation** places that condition sensibly relative to the ones it learned — if the description of microglia is uninformative, nothing is gained. **The hard part moves from the output layer to the condition encoding**, which is a real transfer of difficulty rather than an elimination of it.

## 0b. The comparison with AlphaGenome 1, and with the line

| | [AlphaGenome](papers/alphagenome.md) (2025) | **AlphaGenome 2** (Nov 2026) |
|---|---|---|
| **Cell type / condition** | A **fixed output vocabulary** — one head per trained track | **A joint input at every layer**, one condition per call |
| **Calls needed for N conditions** | One | **N** |
| **Unseen condition** | Impossible — no output unit | Possible in principle, if describable |
| **Window normalisation** | Present | **Dropped** |
| **Post-training stage** | — | **Added** |
| **Architecture** | U-Net: convolutional encoder, transformer at 128 bp, convolutional decoder to 1 bp | Same family: convolutional encoder, 11-block transformer, decoder |
| **MSA-style dependence** | None (sequence model) | None |
| **What it inherits** | Context–resolution escape, 11 modalities, distillation | All of it |

🧮 **Place it on the one axis that organises this whole course.** Where the varying quantity lives determines what can be generalised to:

| Varying quantity in the **output** | Varying quantity in the **input** |
|---|---|
| AlphaGenome: cell types as output heads | **AlphaGenome 2: condition as input** |
| [Decima](papers/decima.md): ~8,850 pseudobulk contexts indexed in the output layer | [DeepSpot-M](papers/deepspot-m.md): the **gene** supplied as a query embedding |
| [EpiAgent](papers/scatac-foundation-models.md): a fixed cCRE vocabulary | [ChromFound](papers/scatac-foundation-models.md): genome-aware tokenisation of arbitrary regions |
| [State](papers/state.md): cellular context in learned parameters | [Stack](papers/xcell-stack.md): context supplied as **prompt cells** at inference |
| Standard histology→expression: one output per panel gene | [GET](papers/get.md): cell type supplied as **measured accessibility** |

⚖️ **Note that the input-side solutions differ in what they require of you.** AlphaGenome 2 needs a *description* of the condition; GET needs a *measurement* (scATAC in that cell type, which is why GET generalises to any cell type but requires an assay); Stack needs *example cells*; DeepSpot-M needs an *embedding*. **The trade is always between how much you must supply and how far you can generalise** — and GET sits at the far end, generalising to anything at the cost of requiring an experiment each time, while AlphaGenome 2 requires nothing experimental but is bounded by how well its condition space is learned.

## 0. What changed, section by section

| Aspect | AlphaGenome 1 (2025) | AlphaGenome 2 (Nov 2026) |
|---|---|---|
| **Output design** | **Fixed parallel outputs**: thousands of tracks emitted simultaneously for a predefined catalogue of bulk tissues and cell lines | **Conditional**: sequence **plus a target condition** as joint inputs; **one condition per call** |
| **Cell-type resolution** | Bulk and pseudo-bulk averages, so closely related cell types are blurred | Resolves closely related cell types and cell states |
| **Unseen cell types** | Not possible — no output head exists for them | **Generalises without retraining**; adapts to unseen single-cell datasets without fine-tuning |
| **Context** | ~1 Mb | ~1 Mb (unchanged) |
| **Architecture** | U-Net: convolutional encoder → transformer → decoder, with skip connections | Still a U-Net close to AlphaGenome 1, with a convolutional encoder, an **11-block transformer** that pools local and distal sequence, and a decoder |
| **Normalisation** | Window normalisation used | **Window normalisation dropped** |
| **Training** | Pre-training on experimental tracks, then distillation | Includes a **post-training** stage |
| **Access** | API | API, non-commercial research |

**Reported performance:**
- **Causal single-cell eQTL recall at 90% precision (TenK10K): 16% → 30%**, without fine-tuning on the new cohort.
- GTEx v11 eQTL causality evaluated as recall at 90% precision across 49 tissues and 33,837 gene–tissue combinations.
- Beats **fine-tuned AlphaGenome 1, Borzoi and Scooby** on single-cell eQTL and enhancer–gene benchmarks.
- DeepMind's framing: identifies **nearly twice as many** expression-altering variants as its predecessor.
- In an independent CRISPRi benchmark it **leads on the larger screen** (Gasperini, Pearson *r* = 0.54 against 0.45 for AlphaGenome 1), a clear but incremental improvement holding out to about **100 kb** from the TSS, with **no gain beyond**.

---

## 1. The problem with fixed parallel outputs

AlphaGenome 1 predicts a catalogue of tracks: RNA-seq in *these* tissues, ATAC in *those* cell lines, and so on. Three consequences follow, and they are structural rather than incidental.

**(a) A cell type without a track cannot be predicted.** The output layer has one head per track, so there is no mechanism for requesting a cell type that has no head. This is exactly Akita's problem with per-cell-type output heads, and it has the same character: the model is not *wrong* about the missing cell type, it has no way to be asked about it.

**(b) Bulk tracks blur closely related cell types.** A bulk tissue track is an average over the cell types in that tissue, so a variant acting in one small population is diluted by every other population in the average. If the effect of interest is specific to, say, one T-cell subset, a whole-blood track represents it only in proportion to that subset's abundance — which can be a few per cent.

🧮 **Why that dilution is severe, with numbers.** Suppose a variant doubles expression of a gene in a cell type making up 5% of a tissue and does nothing elsewhere. The bulk expression changes from $1.0$ to $0.95 \times 1.0 + 0.05 \times 2.0 = 1.05$, a 5% change — against measurement noise comfortably larger than that. The signal is not merely reduced, it is pushed below the noise floor, so a bulk-trained model has little opportunity to learn such effects and little ability to score them. **This is the quantitative reason single-cell conditioning matters**, and it is the same arithmetic that makes bulk deconvolution necessary in the first place.

**(c) The catalogue is a fixed cost.** Adding a cell type means adding a head and retraining or fine-tuning, so the model's coverage is frozen at training time while single-cell atlases keep growing.

---

## 2. The conditional design and why it fixes all three

Instead of emitting everything at once, AlphaGenome 2 takes **the condition as an input**, either chosen from a reference catalogue of cell types or supplied from the user's own single-cell data, and returns predictions for that condition alone.

⚖️ **Why conditioning generalises where heads do not.** With output heads, cell-type identity lives in the **parameters** — a separate set of weights per track — so a new cell type requires new parameters, which requires data and training. With conditioning, cell-type identity lives in the **input**, so a new cell type is a new input value, and if the model has learned the general relationship between a cell state and the regulatory consequences of sequence, it can be evaluated at a state it never saw. The model has learned a *function of* cell state rather than a lookup table *over* cell states.

🧮 **This is the single most reusable idea in the 3D-genome and sequence-to-function blocks**, and it recurs constantly:

| Problem | Head-based (no generalisation) | Input-based (generalises) |
|---|---|---|
| Contact maps across cell types | [Akita](papers/akita.md): five output heads | [C.Origami](papers/corigami.md): CTCF + ATAC as **inputs** |
| Single-cell tracks | — | [Scooby](papers/scooby.md): cell embedding as input |
| Species | — | [AlphaGenome](papers/alphagenome.md) 1: organism ID as input |
| Regulatory read-outs by cell type | AlphaGenome 1: fixed track catalogue | **AlphaGenome 2: condition as input** |
| Spatial deconvolution across tissues | one model per dataset | [SpaRank](papers/sparank.md): context embedding as input |

**The cost of conditioning**, which should be stated: one condition per call means scoring a variant across many cell types requires many forward passes, whereas AlphaGenome 1 produced all tracks in one. For a genome-wide screen across hundreds of cell types that is a real multiplier, and it trades inference cost for coverage.

⚖️ **Dropping window normalisation** is a smaller but telling change. Window normalisation rescales predictions relative to the window, which stabilises training but makes absolute levels across windows less comparable; removing it suggests the conditional formulation made the normalisation unnecessary or actively harmful for comparing conditions, since a correction applied per window would interfere with comparing the same window across conditions — which is now the model's main use.

---

## 3. What "recall at 90% precision, 16% → 30%" means

This is the headline number and it is worth unpacking, because it is a more honest metric than AUROC for this task.

🧮 **The computation.** Rank all candidate variants by predicted effect. Walk down the list and find the longest prefix in which at least 90% of the variants called are genuinely causal. **Recall** is the fraction of all causal variants captured in that prefix. So "30% recall at 90% precision" means: *if you are willing to accept one wrong call in ten, you can recover three in ten of the real causal variants.*

⚖️ **Why this beats AUROC here.** Causal variants are rare among candidates, so AUROC is insensitive to performance at the top of the ranking — a model can score 0.9 while almost all of its top predictions are wrong. Precision-constrained recall asks the question a user actually has: *at a working error rate, how much do I find?* It is also directly actionable, since the 90% precision point corresponds to a decision threshold someone would really use. Doubling recall from 16% to 30% at fixed precision is therefore a substantive improvement rather than a cosmetic one — and note that it is still **70% of causal variants missed**, which is the honest framing.

---

## 4. The independent counter-evidence

The same CRISPRi benchmark that tested Cerberus found AlphaGenome 2 **leading on the larger Gasperini screen** (*r* = 0.54 vs 0.45 for AlphaGenome 1) — but described the gain as **clear but incremental**, holding out to roughly **100 kb from the TSS with no gain beyond**, and reported that **all six models systematically underpredict knockdown magnitude, with the gap widening as enhancer-to-TSS distance increases**. On the smaller Fulco screen, AlphaGenome 2 (0.75), Cerberus (0.70) and AlphaGenome 1 (0.67) were **statistically tied**.

⚖️ **How to read this against the headline claims.** Conditioning on cell state improves the *cell-type-specificity* problem, which is what the single-cell eQTL numbers measure, and it does so substantially. It does not solve the *distal* problem, which is what the CRISPRi screens measure: the gain stops at about 100 kb and the systematic under-prediction of knockdown magnitude persists. Those are different limitations with different causes — the first was an output-design problem and was fixed by redesigning the output; the second is, on the evidence, a **training-data problem**, since every architecture trained on observational reference-genome data shares it, which is precisely Karollus *et al.*'s diagnosis that distal positives are too rare in observational data for the loss to reward learning them. **Architectural progress on one axis does not transfer to the other.**

---

## 5. Limitations

- **One condition per call**, so multi-cell-type screening costs many forward passes.
- **Distal enhancer effects remain unsolved**: gains stop at ~100 kb, and knockdown magnitude is systematically underpredicted (§4).
- Still **70% of causal variants missed** at the 90% precision operating point.
- Still trained on **reference-genome** sequence, so the personal-genome gap documented for this family persists — independent benchmarks find AlphaGenome improves over Borzoi and Enformer on personal expression prediction while remaining far below heritability-matched genotype baselines.
- Conditioning depends on a **cell-state representation**: generalisation to an unseen cell type is only as good as that state's representation, and a state unlike anything in training has no guarantee.
- **Correlation, not causation**: the outputs are predicted molecular read-outs, not traits or mechanisms.
- **Closed model served by API**, with weights not fully open, which limits ablation, retraining and independent architectural analysis — a real constraint for the kind of controlled comparison Cerberus was able to run on Borzoi.
- Published very recently; exact architecture, training details and benchmark constructions should be read in the accompanying paper rather than from announcements.

---

## 6. Exam-style questions

**Q1.** What is the difference between fixed parallel outputs and conditional outputs, and why does it matter?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** A model with fixed parallel outputs emits a predefined catalogue of tracks simultaneously, with one output head per track, so cell-type identity is stored in the parameters: there is a distinct set of weights for each cell type, and a cell type without a head cannot be requested at all, since nothing in the input selects one. A conditional model instead takes the target condition as an input alongside the sequence and returns predictions for that condition alone, so cell-type identity lives in the input rather than in the parameters. The consequence is generalisation: a new cell type is simply a new input value, and provided the model has learned the general relationship between a cell state and the regulatory consequences of sequence, it can be evaluated at a state it never saw during training, which is why AlphaGenome 2 can adapt to unseen single-cell datasets without fine-tuning. The underlying distinction is between having learned a function of cell state and having learned a lookup table over cell states, and it is the same architectural question that separates Akita's per-cell-type output heads from C.Origami's use of CTCF and accessibility as cell-type inputs.

**Grading keywords:** fixed heads store cell type in parameters, so an absent cell type cannot be requested (0.75); conditioning puts cell type in the input, so a new type is a new input value (0.75); generalisation follows if the model learned a function of state rather than a lookup table (0.5); the same question as Akita's heads versus C.Origami's inputs (0.5).

</details>

**Q2.** Why does bulk averaging dilute a cell-type-specific variant effect? Give numbers.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** A bulk tissue track is an average over the cell types present, weighted by their abundance, so an effect confined to one population is diluted in proportion to how much of the tissue that population constitutes. Suppose a variant doubles the expression of a gene in a cell type making up five per cent of a tissue and has no effect elsewhere: the bulk expression changes from one to zero point nine five times one plus zero point zero five times two, which is one point zero five, a five per cent change. Measurement noise in bulk RNA sequencing is comfortably larger than that, so the signal is not merely attenuated but pushed below the noise floor, which means a model trained on bulk tracks has little opportunity to learn such effects and correspondingly little ability to score them. This is the quantitative reason cell-state conditioning matters rather than being a refinement, and it is the same arithmetic that makes deconvolution necessary for bulk expression data in the first place; it also explains why the improvement shows up most clearly on single-cell eQTL benchmarks, where the effect is measured in the cell type it occurs in rather than averaged away.

**Grading keywords:** bulk is an abundance-weighted average, so effects dilute in proportion to abundance (0.5); correct worked arithmetic giving a 5 per cent bulk change from a doubling in a 5 per cent population (0.75); the signal falls below the noise floor, so the model cannot learn or score it (0.75); same arithmetic as motivates deconvolution; explains where the gains appear (0.5).

</details>

**Q3.** Define "recall at 90% precision" and say why it is preferable to AUROC here.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Candidate variants are ranked by predicted effect, one walks down the ranking to find the longest prefix within which at least ninety per cent of the variants called are genuinely causal, and recall is the fraction of all causal variants captured within that prefix; so thirty per cent recall at ninety per cent precision means that if one accepts one wrong call in ten, three in ten of the real causal variants are recovered. It is preferable to the area under the receiver operating characteristic here because causal variants are rare among candidates, and in that regime the area under the curve is insensitive to performance at the top of the ranking, so a model can score around zero point nine while almost all of its highest-ranked predictions are false. Precision-constrained recall instead asks the question a user actually has, namely how much is found at a tolerable error rate, and the ninety per cent precision point corresponds to a threshold someone would really adopt, which makes the number directly actionable. Doubling recall from sixteen to thirty per cent at fixed precision is therefore substantive rather than cosmetic, though the honest framing is that seventy per cent of causal variants are still missed at that operating point.

**Grading keywords:** correct definition via ranking, longest prefix at the precision constraint, and recall within it, with the plain-language reading (0.75); causal variants are rare so AUROC is insensitive at the top of the ranking (0.75); precision-constrained recall matches a real decision threshold and is actionable (0.5); 16 to 30 per cent is substantive, but 70 per cent are still missed (0.5).

</details>

**Q4.** Why does conditioning not fix the distal-enhancer problem?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Because the two limitations have different causes. The cell-type problem was an output-design problem: the model emitted a fixed catalogue of bulk tracks, so cell-type-specific effects were diluted and unseen cell types could not be requested, and redesigning the output to take the condition as an input addresses that directly, which is why the single-cell eQTL numbers improve substantially. The distal problem is not about the output at all. On the independent CRISPRi evidence, AlphaGenome 2's gains hold out to roughly one hundred kilobases from the transcription start site with no gain beyond, and all six models benchmarked systematically under-predict knockdown magnitude with the gap widening as enhancer-to-gene distance increases, which is a pattern shared across architectures. That shared character points to the training data rather than the architecture, and matches Karollus and colleagues' diagnosis: genuine distal regulators are rare relative to the number of candidate positions at distance, so the loss-optimal strategy on observational reference-genome data is to rely on proximal sequence, and enlarging the receptive field or improving the long-range block does not change that incentive. Fixing it requires interventional training data, such as CRISPR interference screens, or reweighting so that distal positives are not swamped.

**Grading keywords:** the cell-type limitation was an output-design problem, fixed by conditioning (0.75); the distal limitation is not about outputs, with the evidence that gains stop at ~100 kb and all models under-predict knockdown with distance (0.75); the shared pattern implicates the training data, per Karollus's rarity-of-distal-positives argument (0.75); the fix requires interventional data or reweighting (0.5).

</details>

**Q5.** List four problems in this course that were solved by moving information from parameters to inputs.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** First, contact-map prediction across cell types: Akita stored cell type in five separate output heads and therefore could not predict an unseen cell type, whereas C.Origami supplies CTCF ChIP-seq and accessibility as inputs, so changing cell type changes the input and prediction in an unseen cell type becomes possible. Second, single-cell resolution in track prediction: Scooby conditions a Borzoi-based model on a cell embedding supplied as input rather than training a head per cell. Third, species: AlphaGenome 1 takes an organism identifier as an input so that one shared trunk serves human and mouse, with organism-specific heads only at the output. Fourth, cell state in regulatory prediction: AlphaGenome 2 takes the condition as a joint input rather than emitting a fixed catalogue, which is what lets it generalise to cell types never seen. A fifth instance outside the sequence block is SpaRank's context embedding, which lets one pretrained deconvolution model serve many tissues. The common principle is that information held in parameters requires new parameters, and hence new data and training, for every new value, whereas information held in the input requires only a new input value, so the model has learned a function of that variable rather than a lookup table over its observed values.

**Grading keywords:** Akita heads versus C.Origami inputs for cell type (0.5); Scooby's cell embedding (0.5); AlphaGenome's organism ID (0.5); AlphaGenome 2's condition input (0.5); the general principle, parameters need new data per value while inputs need only a new value, function versus lookup table (0.5).

</details>

**Q6.** What does one-condition-per-call cost?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** It trades inference cost for coverage. AlphaGenome 1 produced its whole catalogue of tracks in a single forward pass, so scoring a variant across every tissue it covered cost one pass per allele; AlphaGenome 2 returns one condition per call, so the same breadth requires one call per condition per allele, and the cost scales linearly with the number of cell types examined. That matters most for exactly the applications these models are valuable for: a genome-wide or locus-wide screen over hundreds of cell types becomes hundreds of times more expensive, and in-silico mutagenesis, which already requires one prediction per mutated position per allele, is multiplied again by the number of conditions. The trade is nonetheless usually favourable, because the alternative is not cheaper coverage but no coverage at all for cell types outside the catalogue, and because in practice one often cares about a small number of relevant conditions rather than all of them. Two mitigations are worth noting in an answer: the reference sequence's representation can be computed once and reused across alleles, and the analysis can be staged, screening broadly in a few representative conditions and then examining candidates across many, which is the standard response to a per-query cost multiplier.

**Grading keywords:** AlphaGenome 1 gave all tracks per pass, AlphaGenome 2 costs one call per condition, scaling linearly (0.75); worst for genome-wide screens and mutagenesis, which multiply again (0.75); the trade is usually favourable since the alternative is no coverage, and few conditions are usually relevant (0.5); mitigations, cache the reference pass and stage the analysis (0.5).

</details>

**Q7.** Why is the closed, API-only release a methodological limitation?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Because it prevents exactly the kind of analysis that establishes why a model works. The Cerberus paper's contribution was a controlled comparison in which one architectural component was replaced while the rest of the architecture and the training data were held fixed, which is only possible with full access to weights, code and training data; the same applies to parameter-matched capacity controls, to distance-resolved ablations testing whether the nominal context is actually used, and to retraining a baseline under identical conditions so that a comparison is like for like. With API-only access, independent researchers can evaluate predictions but cannot ablate, retrain or inspect, so claims about the source of an improvement rest on the developers' own reporting. It also affects reproducibility in a practical sense, since a served model can change without notice and results obtained at different times may not be comparable, and it limits the fine-tuning and adaptation that made earlier open models useful as backbones, as Scooby did with Borzoi. The honest position is that the empirical claims remain testable, because predictions can be benchmarked independently as the CRISPRi evaluation did, but the mechanistic ones are not independently checkable, and an exam answer should distinguish those two.

**Grading keywords:** controlled component swaps, capacity matching, context ablations and baseline retraining all need weights, code and data (0.75); API access permits evaluation but not ablation, so mechanism rests on developer reporting (0.75); served models can change, harming reproducibility, and adaptation as a backbone is limited, as Scooby did with Borzoi (0.5); empirical claims stay testable while mechanistic ones do not (0.5).

</details>

**Q8.** AlphaGenome 2 "identifies nearly twice as many variants." What should you check?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** First, twice as many at what precision: a doubling of recall is only meaningful at a stated error rate, and the underlying figure here is recall at ninety per cent precision rising from sixteen to thirty per cent on causal single-cell eQTLs in TenK10K, so the claim is about a specific operating point on a specific benchmark rather than about discovery in general. Second, against which comparator and under what conditions, since the relevant comparison is with AlphaGenome 1 and the reported single-cell results are against fine-tuned AlphaGenome 1, Borzoi and Scooby, so one should ask whether each baseline received comparable adaptation. Third, how the negatives were constructed, because a benchmark whose non-causal variants differ from causal ones in allele frequency, nearby expression or position allows a model to score well by exploiting those properties, which is why Cerberus's evaluation matched negatives explicitly. Fourth, whether the gain is uniform or confined to a regime, since the independent CRISPRi benchmark found the advantage holding only to about one hundred kilobases from the transcription start site with no gain beyond, and found the two models statistically tied on the smaller screen. Fifth, what is still missed, since even at the improved operating point seventy per cent of causal variants are not recovered. The summary is that the doubling is real but is a doubling of a low number at one threshold on one benchmark.

**Grading keywords:** at what precision, naming the 16 to 30 per cent recall at 90 per cent precision on TenK10K (0.75); against which comparator and with what adaptation of baselines (0.5); how negatives were constructed, with the matched-negative principle (0.75); whether the gain is uniform, with the ~100 kb limit and the tie on the smaller screen (0.5); 70 per cent still missed (0.25).

</details>

**Q9.** Design an evaluation of the claim that it generalises to unseen cell types.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The claim is that conditioning lets the model predict in a cell type absent from training, so the evaluation must hold out cell types rather than only sequence, and must establish that the prediction is specific to the held-out cell type rather than a generic average. I would obtain single-cell data for cell types verifiably absent from the training corpus, which requires that corpus to be documented at the level of individual datasets, and evaluate the frozen model conditioned on those states, reporting performance as a function of how dissimilar each held-out state is from the nearest training state so that a degradation curve rather than a single number is the result. The decisive baseline is not another model but a trivial one: predicting the held-out cell type with the predictions for the most similar *training* cell type, since regulatory programmes are substantially shared and that baseline is often strong; the model earns the generalisation claim only by beating it, and specifically by doing better on the positions where the held-out cell type differs most from that neighbour, which is where cell-type specificity actually lives. I would also test the conditioning mechanism directly by permuting or corrupting the supplied cell state and confirming that predictions change appropriately, since a model that ignores its condition input would score well on average while having learned nothing conditional. Evaluation should be stratified by distance to the transcription start site, given that the advantage is known to stop at around one hundred kilobases, and should include both observational single-cell eQTL benchmarks with matched negatives and interventional CRISPRi data, because those have been shown to come apart. Finally, because the model is served by API, I would record the model version with every result and repeat key measurements to check stability over time.

**Grading keywords:** hold out whole cell types verified absent from a documented corpus, with a degradation curve against similarity (0.75); nearest-training-cell-type prediction as the key baseline, judged on the positions where the held-out type differs most (0.75); corrupt or permute the condition input to verify the model uses it (0.75); stratify by TSS distance and test both observational matched-negative and interventional benchmarks (0.5); record API model version and recheck stability (0.25).

</details>

**Q10.** Explain AlphaGenome 2's problem and fix to someone who has not read the paper.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Suppose you have a non-coding variant from a genome-wide association study, say a Parkinson's disease risk variant, and you want to know what it does. AlphaGenome will give you predicted changes in accessibility, expression, splicing and contacts for the cell types it was trained on, but that variant probably acts in microglia or in a dopaminergic neuron subtype, and if that cell type is not among AlphaGenome's output heads then the model has nothing to say about it at all: not an uncertain answer, but no answer, because there is no output unit in which a prediction could appear. That is the entire problem, and stated plainly it is that AlphaGenome's outputs are a fixed list, long and useful but finite and set at training time, while the cell types in which disease variants actually act are frequently not on it. The fix is to stop treating the cell type as which output slot to read and instead treat it as part of the question being asked: rather than one forward pass producing thousands of outputs, one makes a single call per condition, supplying a description of that condition alongside the DNA sequence, and the model answers what happens given this sequence in this cellular condition. What this changes is that a new cell type becomes a new input value rather than a new parameter, so if a condition can be described in the representation the model accepts then it can be queried, including conditions absent from training, and the output vocabulary is no longer closed. The costs are that one now needs a forward pass per condition rather than obtaining all at once, which is slower when many are wanted, and that generalisation to an unseen condition depends entirely on whether the condition representation places it sensibly relative to the learned ones, so the difficulty moves from the output layer to the condition encoding rather than disappearing.

**Grading keywords:** the concrete failure, a variant acting in an untrained cell type yields no answer because there is no output unit (0.75); the problem restated as a fixed, finite, training-time output list (0.5); the fix, condition as part of the question, one call per condition (0.75); a new condition is a new input value, so unseen conditions become possible (0.5); the costs, N forward passes and reliance on the condition representation, so difficulty moves rather than vanishes (0.5).

</details>

**Q11.** Give the AlphaGenome 1 to AlphaGenome 2 comparison.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The decisive difference is where the cell type or condition lives. In AlphaGenome it is a fixed output vocabulary, with one head per trained track, so predicting for N conditions takes a single forward pass but an unseen condition is impossible because it has no output unit. In AlphaGenome 2 the condition is supplied as a joint input at every layer, with one condition per call, so N conditions require N forward passes but an unseen condition is possible in principle provided it can be described in the model's condition representation. Two further changes are reported: window normalisation was dropped, and a post-training stage was added. The architecture remains in the same family, a convolutional encoder feeding a transformer, in AlphaGenome 2 an eleven-block transformer, and then a decoder returning to base resolution, so the fundamental mechanism by which the context-resolution trade-off is escaped is inherited rather than replaced, as are the eleven modalities and the distillation approach. Neither model uses multiple sequence alignments, since both are sequence-to-function models trained on measured assays rather than on evolutionary likelihood. The honest summary is therefore that AlphaGenome 2 is not a new architecture but a re-siting of the conditioning information, which is a smaller change than the AlphaFold 2 to AlphaFold 3 transition but addresses the limitation that most constrained the predecessor's usefulness, namely that the cell types where disease variants act are often absent from any fixed output vocabulary.

**Grading keywords:** condition as fixed output heads versus joint input at every layer, with the one-call versus N-calls consequence (0.75); unseen conditions impossible versus possible if describable (0.5); window normalisation dropped and a post-training stage added (0.5); architecture family inherited, encoder plus 11-block transformer plus decoder, with modalities and distillation (0.5); summarises it as a re-siting of conditioning rather than a new architecture (0.25).

</details>

**Q12.** Place AlphaGenome 2 on the output-index versus input-conditioning axis, with examples.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The axis concerns where the quantity one wants to vary is represented, and it determines what a model can generalise to. On the output-index side, AlphaGenome places cell types as output heads; Decima indexes roughly eight thousand eight hundred and fifty pseudobulk contexts, each a combination of cell type, tissue, disease and study, in its output layer; EpiAgent uses a fixed vocabulary of candidate cis-regulatory elements; State encodes cellular context in learned parameters; and a standard histology-to-expression model has one output unit per gene in its training panel. In each case a value absent from training has nowhere to appear and is therefore unpredictable in principle rather than merely predicted poorly. On the input-conditioning side, AlphaGenome 2 supplies the condition as a joint input at every layer; DeepSpot-M supplies the gene as a query embedding drawn from foundation models spanning DNA, RNA, protein, single-cell and text modalities; ChromFound uses genome-aware tokenisation so that arbitrary regions are representable; Stack supplies cellular context as prompt cells at inference; and GET supplies the cell type as measured chromatin accessibility. An important refinement is that these input-side solutions differ in what they demand of the user: AlphaGenome 2 needs a description of the condition, GET needs an actual assay in that cell type, Stack needs example cells, and DeepSpot-M needs an embedding. The trade is therefore always between how much must be supplied and how far one can generalise, with GET at the far end, able to generalise to any cell type at the cost of requiring an experiment each time, while AlphaGenome 2 requires nothing experimental but is bounded by how well its condition space was learned.

**Grading keywords:** states the axis and that it determines generalisation (0.25); at least four output-index examples with the consequence that absent values are unpredictable in principle (0.75); at least four input-conditioning examples (0.75); the refinement that input-side solutions differ in what they demand, description versus assay versus example cells versus embedding (0.75); the trade between what must be supplied and how far one generalises, with GET and AlphaGenome 2 as the endpoints (0.5).

</details>

**Q13.** Why is the condition representation now the hard part, and how would you test it?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Because moving the conditioning from the output to the input relocates the difficulty rather than removing it. In the output-index design, the limitation is explicit and visible: a cell type either has a head or it does not, and the failure is an obvious absence. In the input design, the model will return a prediction for any condition that can be encoded, so the failure becomes silent: if the representation of a novel condition is uninformative or misplaced relative to the conditions seen in training, the model still produces a confident-looking answer that is simply wrong, with nothing in the output indicating this. Generalisation to an unseen condition therefore depends entirely on whether the condition space is learned well enough that a new condition's representation sits sensibly among the old ones, which is an empirical property that must be demonstrated rather than assumed. The test is a held-out-condition evaluation that mirrors the structure of the claim. I would hold out entire conditions, not random examples within conditions, and report performance as a function of the distance in condition space between each held-out condition and its nearest training condition, since the prediction is that accuracy should degrade with that distance and the decisive stratum is conditions with no close neighbour; this is the same distance-to-training-data analysis that bounds reliability in the low-rank decoder work and explains why retrieval matches pretrained perturbation models. I would additionally verify that the model is genuinely sensitive to its condition input by permuting conditions and confirming that predictions change appropriately, since a model that largely ignores the condition would appear to generalise while in fact predicting a condition-averaged response, and I would compare against the trivial baseline of predicting the nearest training condition's output directly, because if that matches the model then the conditioning mechanism has added nothing.

**Grading keywords:** relocation not removal, with the output design failing visibly and the input design failing silently with a confident wrong answer (0.75); generalisation depends on the learned condition space, an empirical property to demonstrate (0.5); hold out whole conditions and stratify by distance in condition space, with the no-close-neighbour stratum decisive, citing the distance-to-training argument (0.75); permute conditions to test sensitivity, since an ignored condition mimics generalisation (0.5); the nearest-training-condition baseline (0.5).

</details>
