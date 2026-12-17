# Cerberus: Bidirectional State-Space Blocks for Regulatory Sequence Models

**Paper:** Kelley, D. R., Yuan, H., Huang, X. & Linder, J. "Cerberus: bidirectional state space blocks improve accuracy and efficiency of regulatory sequence models." *bioRxiv* 2026.10.02.756377 (posted 9 October 2026). [doi:10.64898/2026.10.02.756377](https://doi.org/10.64898/2026.10.02.756377) · Calico Life Sciences · code: [github.com/calico/baskerville](https://github.com/calico/baskerville) — **preprint, not peer reviewed**.
**Lecture link:** L4 (sequence-to-function). **Borzoi's direct successor, from the same lab.** Read after [Borzoi](papers/borzoi.md) and alongside [AlphaGenome](papers/alphagenome.md) / [AlphaGenome 2](papers/alphagenome2.md); the controlled-comparison design is the same principle as [ASAP](papers/asap.md)'s.
**Keywords:** state space model, SSM, Mamba-2, Hydra, bidirectional, attention replacement, 786 kb context, 32 bp resolution, 8,361 human tracks, ensemble of eight, exon readout, GTEx v11, fine-mapped eQTL sQTL paQTL, matched negatives, AUPRC, efficiency, linear complexity, Borzoi successor

**See also:** [Evo 2](papers/evo2.md) — the same Hyena lineage, self-supervised.


**See also:** [the ABC model and CRISPRi screens](papers/abc-crispri.md) — the distal-enhancer benchmark where Cerberus does not improve · [DNA language models](papers/dna-language-models.md) (Caduceus uses the same Mamba family).


> **TL;DR.** Borzoi's long-range modelling is done by **transformer blocks**, whose cost grows quadratically with sequence length and which therefore force attention to run at coarse resolution. Cerberus asks what happens if you **swap only that component**: it replaces Borzoi's transformer blocks with **Hydra**, a bidirectional state-space block built on **Mamba-2**, holding the rest of the architecture and the training data fixed. The swap wins, so it is then scaled up — **786 kb of input**, **8,361 human and 3,102 mouse tracks at 32 bp**, an **ensemble of eight** — giving a model that is both **more accurate and cheaper to run than Borzoi**. On GTEx v11 fine-mapped eQTLs it reaches **0.692 mean AUPRC across 48 tissues against Borzoi's 0.668**, and estimates effect sizes better (**Spearman ρ 0.379 vs 0.321**).

> **🧭 EXAM USE.** Two examinable things. (1) **The experimental design**: this is a *controlled* architecture comparison — one component varied, everything else fixed — which is exactly what ASAP showed most architecture papers fail to do. (2) **Why a state-space model is attractive for genomics**: linear rather than quadratic scaling in sequence length, which is the binding constraint on the whole context-versus-resolution frontier. Also know the honest counter-result: an independent CRISPRi benchmark found Cerberus **does not improve on Borzoi for distal enhancer effects**.

---

## 0. The paper section by section

| Paper section | What it does | Covered in |
|---|---|---|
| **Abstract / Introduction** | Long-range blocks are the expensive component of sequence-to-function models and the one that forces the context-versus-resolution trade; state-space models offer sub-quadratic alternatives, but their value for genomics had not been isolated | §1 |
| **Results 1 — the controlled comparison** | Replace Borzoi's transformer blocks with Hydra, a bidirectional Mamba-2 block, **with the rest of the architecture and the training data held fixed**, and compare | §2 |
| **Results 2 — scaling up to Cerberus** | Scale the winning architecture on an augmented track collection: 786 kb input, 8,361 human / 3,102 mouse tracks at 32 bp, ensemble of eight | §3 |
| **Results 3 — variant-effect benchmarks** | GTEx v11 fine-mapped eQTL, sQTL and paQTL, with **negatives matched on allele frequency, gene expression and phenotype-specific positional annotations** to reduce confounding | §4 |
| **Results 4 — breakdown by region and distance** | Cerberus ahead 3–100 kb from the TSS; AlphaGenome ahead in coding sequence and within 3 kb | §4 |
| **Results 5 — efficiency** | More accurate *and* cheaper to run than Borzoi | §5 |
| **Discussion** | State-space blocks as a general replacement for attention in long-sequence genomics | §6 |

**How the Results work as an argument.** This is an unusually clean chain and the reason to teach the paper: (1) isolate the component, (2) show the swap wins under everything-else-fixed, (3) only then scale, (4) evaluate on benchmarks whose negatives are matched so the gain cannot come from confounding, (5) report that the gain is not paid for in compute. Step (1) is what most architecture papers skip — and skipping it is precisely the failure ASAP demonstrated, where the apparent superiority of one backbone family turned out to be an advantage of whatever input stem that paper happened to use.

---

## 1. The problem: long-range blocks are the bottleneck (Introduction)

Every model on the Basenji → Enformer → Borzoi → AlphaGenome line faces the same arithmetic. Self-attention costs $O(N^2)$ in the number of tokens $N$, so at 32 bp resolution over 524 kb you would have

$$
N = \frac{524{,}288}{32} = 16{,}384, \qquad N^2 \approx 2.7\times10^8
$$

token pairs per head per layer — which is why Borzoi runs attention at **128 bp** (4,096 tokens) and uses U-Net upsampling to recover 32 bp afterwards. The quadratic cost of the long-range component is therefore not an incidental inefficiency: it is what **forces the entire context-versus-resolution architecture**.

🧮 **Why a state-space model attacks exactly this.** An SSM processes a sequence through a linear recurrence,
$$
h_t = A h_{t-1} + B x_t, \qquad y_t = C h_t,
$$
so information propagates along the sequence through a hidden state rather than through all-pairs comparison. Cost is **linear in sequence length**, not quadratic, and memory does not grow with the square of the context. Mamba and Mamba-2 make the recurrence input-dependent — the matrices are functions of the input, so the model can decide what to retain and what to forget — which is what gives SSMs attention-like selectivity at linear cost.

⚖️ **Why *bidirectional* matters here specifically.** A recurrence is directional: $h_t$ depends on everything before position $t$ and nothing after it. That is right for language, where the task is to predict the next token, but wrong for genomics, where an element's effect does not respect a reading direction — an enhancer upstream and an enhancer downstream of a promoter act the same way, and DNA has no privileged 5′→3′ direction for regulation. **Hydra** is a bidirectional state-space block, so each position sees context on both sides, which is the genomic analogue of the reverse-complement equivariance argument: a known symmetry of the biology should be built into the architecture rather than learned.

---

## 2. Results 1 — the controlled comparison (the part to learn)

> The authors compared long-range blocks **with the rest of the architecture and the training data held fixed**, replacing Borzoi's transformer blocks with Hydra.

⚖️ **Why this design is the paper's real contribution.** An architecture comparison that changes the long-range block *and* the input stem *and* the training data *and* the output resolution cannot attribute any difference to any of them. ASAP demonstrated that this is not a hypothetical concern: for high-resolution accessibility prediction, the **input stem** rather than the backbone explained most of the variation between model families, so published claims that one backbone family is superior for genomics were measuring the wrong component. Cerberus avoids that by construction: one component varies, so the difference is attributable to it. Everything afterwards — the 786 kb context, the enlarged track collection, the eight-member ensemble — is **scaling a validated choice**, not part of the comparison, and should not be read as evidence for the architecture.

🧮 **What a careful reader should still check.** Parameter count and compute, since a Hydra block of different size is not a like-for-like swap, and an advantage from capacity is not an advantage from inductive bias; the authors' efficiency claim (more accurate *and* cheaper) partly addresses this, since a capacity explanation would predict the opposite. Also seeds, since differences smaller than run-to-run variability are not differences.

---

## 3. Results 2 — what Cerberus is

| | |
|---|---|
| **Input** | **786 kb** (vs Borzoi's 524 kb) |
| **Output** | **32 bp** resolution |
| **Tracks** | **8,361 human / 3,102 mouse**, covering RNA-seq, CAGE, DNase/ATAC, ChIP, **CLIP** and **3′ RNA-seq** |
| **Form** | A single model with human and mouse heads; released as an **ensemble of eight** replicates |
| **Gene scoring** | Read over the **target gene's exons** (as AlphaGenome and NTv3 do, and as Calico scores genes) |
| **Claim** | More accurate **and** cheaper to run than Borzoi |

⚖️ **Why the exon readout matters and is easy to overlook.** Scoring a variant's effect on a gene requires choosing *where* to read the predicted coverage. Reading a window on the TSS measures initiation; reading over the gene's **exons** measures the mature transcript, which is what an eQTL actually reports and which additionally captures effects on splicing and 3′ end usage. An independent benchmark found that switching Borzoi from a TSS window to an exon readout changed its measured performance appreciably — which means some published comparisons between these models were partly comparisons of read-out convention rather than of models. **Read-out choice is a confound in its own right.**

---

## 4. Results 3–4 — variant-effect evaluation

Evaluated on **GTEx v11 fine-mapped eQTL, sQTL and paQTL** benchmarks, with **negatives matched on allele frequency, gene expression and phenotype-specific positional annotations**.

🧮 **Why matched negatives are essential, not fussy.** A causal variant differs from a random non-causal one in many ways besides being causal: causal variants tend to be commoner or rarer in characteristic ways, to sit near genes that are expressed, and to lie at characteristic distances from features. A classifier can therefore separate causal from random negatives by exploiting allele frequency, expression level and position alone, **without any understanding of regulation**, and will post a flattering AUROC for doing so. Matching the negatives on those properties removes the shortcut, so what remains to be discriminated is the regulatory effect. This is the same design principle as the shuffled-sequence controls elsewhere, and a reported AUROC without a statement of how negatives were chosen is close to uninterpretable.

**Results:**
- Cerberus more accurate than Borzoi on **all three** phenotypes.
- eQTL: **0.692 vs 0.668** mean AUPRC across 48 tissues.
- eQTL effect sizes: **Spearman ρ 0.379 vs 0.321**.
- Broken down by region and distance: **Cerberus ahead 3–100 kb from the TSS; AlphaGenome ahead in coding sequence and within 3 kb.**

⚖️ **That last breakdown is the most informative line in the paper**, and it is the kind of result an aggregate number hides. The two models are good at different ranges — AlphaGenome close in and in coding sequence, where its base resolution pays; Cerberus in the 3–100 kb band, where long-range modelling pays. "Which model is better" is therefore the wrong question, and the right one is which range your variant sits in.

---

## 5. The independent counter-result

An independent zero-shot benchmark on two **K562 CRISPRi enhancer-knockdown screens** (Fulco 2019, Gasperini 2019), extending Karollus *et al.*'s in-silico CRISPRi setup, compared Enformer, Borzoi, Cerberus, NTv3, AlphaGenome and AlphaGenome 2. It reports that **Cerberus does not improve on Borzoi overall** for distal enhancer effects — worse than Borzoi for enhancers near the promoter on the larger screen, and level or slightly better further out — and that **all six models systematically underpredict knockdown magnitude, with the gap widening as enhancer-to-TSS distance increases**.

⚖️ **How to reconcile this with the paper's own results.** They are not contradictory, because they measure different things: the paper's gains are on *observational* QTL benchmarks, while the CRISPRi screens are *interventional* — the enhancer is actually silenced and the effect on the gene measured. The Karollus result established that these can come apart, since a model can predict expression across genes well while under-using distal sequence, and the systematic under-prediction of knockdown magnitude across all six models is a direct continuation of that finding. The lesson to carry into an exam: **architectural progress on observational benchmarks does not automatically transfer to interventional ones**, and distal enhancer effects remain the field's open problem regardless of which backbone is used.

---

## 6. Limitations

- **Preprint**, not peer reviewed; numbers may change.
- Does **not** improve on Borzoi for distal enhancer effects under independent interventional benchmarking (§5).
- **Competing interests**: three authors are Calico employees and one consults for Calico — Borzoi is also Calico's, so the comparison is in-house; the controlled design mitigates but does not remove this.
- An **ensemble of eight** is compared against Borzoi; ensembling itself improves performance, so like-for-like claims require a single-model comparison too.
- Still trained on the **reference genome** and on bulk/pseudo-bulk tracks, so the personal-genome and cell-type-coverage limitations of the whole family are unchanged.
- The 786 kb context is a *nominal* receptive field; per Karollus, nominal context is not the context actually used, and the paper does not establish by distance-resolved ablation that the extra sequence is exploited.
- State-space blocks are less interpretable than attention, which at least provides inspectable weights; attribution behaviour under an SSM is not characterised here.

---

## 7. Exam-style questions

**Q1.** Why are long-range blocks the bottleneck in sequence-to-function models, and how does a state-space model address it?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Self-attention costs on the order of the square of the number of tokens, so the long-range component's cost grows quadratically with the sequence length divided by the bin size; at thirty-two base pair resolution over five hundred and twenty-four kilobases that is about sixteen thousand tokens and roughly two hundred and seventy million token pairs per head per layer, which exceeds available memory. That is why Borzoi runs attention at one hundred and twenty-eight base pairs and recovers thirty-two base pairs afterwards with U-Net upsampling, and it is why the quadratic cost is not an incidental inefficiency but the thing that forces the whole context-versus-resolution architecture. A state-space model replaces all-pairs comparison with a linear recurrence in which information propagates along the sequence through a hidden state, so cost is linear rather than quadratic in sequence length and memory does not grow with the square of the context; Mamba and Mamba-2 make the recurrence input-dependent, so the matrices are functions of the input and the model can decide what to retain and forget, which gives attention-like selectivity at linear cost.

**Grading keywords:** attention is quadratic in tokens, with the worked arithmetic for 32 bp over 524 kb (0.75); this is why Borzoi attends at 128 bp and upsamples, so the cost forces the architecture (0.75); SSMs use a linear recurrence with a hidden state, linear cost and memory (0.5); input-dependent matrices in Mamba-2 give selectivity at linear cost (0.5).

</details>

**Q2.** Why must the state-space block be bidirectional?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** A recurrence is inherently directional, since the hidden state at a position depends on everything before it and nothing after it, which is appropriate for language modelling where the task is to predict the next token from its predecessors. Genomic regulation has no such direction: an enhancer acts on a promoter whether it lies upstream or downstream, and there is no privileged reading direction for regulatory effect, so a unidirectional model would be unable to use the sequence on one side of each position and would have to be run twice or would simply lose that information. Hydra is a bidirectional state-space block, so each position receives context from both sides. The underlying principle is the same one that motivates reverse-complement equivariance in motif models, output symmetrisation in contact-map models such as Akita, and invariant point attention in structure prediction: a known symmetry of the biology should be built into the architecture rather than left for the optimiser to approximate, because learning it consumes capacity and data and still leaves residual violations.

**Grading keywords:** recurrences are directional, suiting next-token prediction (0.5); regulation has no direction, so upstream and downstream enhancers act alike and a unidirectional model loses one side (0.75); Hydra provides both-sided context (0.5); the general build-in-known-symmetries principle with cross-references (0.5).

</details>

**Q3.** Why is the controlled comparison the paper's real contribution?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Because without it no difference could be attributed to the long-range block. Papers introducing a new architecture typically change several things at once — the long-range component, the input stem, the training data, the output resolution — so an improvement cannot be assigned to the idea the paper is about. ASAP demonstrated that this is a real rather than a theoretical problem: for high-resolution accessibility prediction the input stem accounted for more of the variation between model families than the backbone did, so published claims about the superiority of particular backbone families were in effect measuring the wrong component. Cerberus avoids this by replacing only Borzoi's transformer blocks with Hydra while holding the rest of the architecture and the training data fixed, so the observed difference is attributable to the block. Everything that follows — the seven-hundred-and-eighty-six-kilobase context, the enlarged track collection and the eight-member ensemble — is the scaling of an already-validated choice rather than part of the comparison, and should not be cited as evidence for the architecture. What a careful reader should still check is parameter count and compute, since a swap at different capacity is not like for like, although the claim that the model is simultaneously more accurate and cheaper argues against a capacity explanation, and variability across seeds.

**Grading keywords:** without it the difference is unattributable, since papers change several components at once (0.75); the ASAP precedent, where the stem dominated the backbone (0.75); the swap holds architecture and data fixed, so the difference is attributable (0.5); subsequent scaling is not part of the comparison (0.5); still check parameters, compute and seeds, with the efficiency claim arguing against capacity (0.25).

</details>

**Q4.** Why do the GTEx benchmarks use matched negatives?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Because a causal variant differs from a randomly chosen non-causal one in many respects besides being causal: causal variants have characteristic allele-frequency distributions, they sit near genes that are actually expressed, and they lie at characteristic distances from genomic features. A classifier can therefore separate causal from random negatives by exploiting allele frequency, expression level and position alone, with no understanding of regulation whatever, and will report a flattering area under the curve for having done so. Matching the negatives on allele frequency, gene expression and phenotype-specific positional annotations removes those shortcuts, so that what remains to be discriminated is the regulatory effect itself, which is the quantity the benchmark is supposed to measure. This is the same design logic as using dinucleotide-preserving shuffled sequences as controls in motif models, and it means that a reported area under the curve is close to uninterpretable unless the paper states how its negatives were chosen; comparisons between papers using differently constructed negatives are not comparable at all.

**Grading keywords:** causal variants differ in frequency, nearby expression and position as well as in causality (0.75); a classifier can exploit those shortcuts and post a flattering AUROC without understanding regulation (0.75); matching removes the shortcuts, leaving the regulatory effect (0.5); analogous to shuffled-sequence controls; AUROC is uninterpretable without the negative-selection scheme (0.5).

</details>

**Q5.** Interpret "Cerberus ahead 3–100 kb from the TSS; AlphaGenome ahead in coding sequence and within 3 kb."

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** It says the two models are good at different things and that asking which is better overall is the wrong question. AlphaGenome's advantage close to the transcription start site and within coding sequence is what its base-pair resolution would predict, since discriminating effects on splice sites, start-site usage and local motifs requires fine positional detail that a thirty-two base pair bin cannot represent. Cerberus's advantage in the three to one hundred kilobase band is what better long-range modelling would predict, since that is the range in which distal regulatory elements act and in which the efficiency of the long-range block determines how much context can be used. The practical consequence is that model choice should follow the question: a variant in or near a splice site or a promoter is better served by the higher-resolution model, and one in a distal regulatory region by the longer-range one. The methodological consequence is more general and worth stating: an aggregate performance figure averages over these regimes and conceals exactly this structure, which is why stratified reporting by region class and by distance to the transcription start site should be expected of any such comparison, just as distance-stratified correlation is expected in Hi-C evaluation.

**Grading keywords:** the two are good at different ranges, so overall superiority is the wrong question (0.5); AlphaGenome's close-in advantage follows from base resolution for splice sites and local motifs (0.75); Cerberus's 3–100 kb advantage follows from better long-range modelling (0.5); practical consequence for model choice by variant location (0.5); aggregates conceal this, so stratified reporting is required (0.5).

</details>

**Q6.** Why does the exon readout matter?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Scoring a variant's effect on a gene requires deciding where in the predicted coverage track to read, and that choice changes what is being measured. Reading a window centred on the transcription start site measures initiation, whereas reading over the target gene's exons measures the mature transcript, which is what an expression quantitative trait locus actually reports and which additionally reflects effects on splicing and on three-prime end usage. Cerberus uses the exon readout, as AlphaGenome and NTv3 do and as Calico scores genes generally. The reason this matters beyond bookkeeping is that an independent benchmark found Borzoi's measured performance changed appreciably when it was switched from a transcription-start-site window to an exon readout, which means that some published comparisons between these models were partly comparisons of read-out convention rather than of the models themselves. Read-out choice is therefore a confound in its own right, on the same footing as the choice of negatives or of metric, and a fair comparison must hold it fixed across all arms and state what it was.

**Grading keywords:** the read-out location determines what is measured, initiation versus mature transcript (0.75); exon readout matches what an eQTL reports and captures splicing and 3-prime effects (0.5); independent benchmarking showed Borzoi's performance changed with the read-out (0.75); therefore it is a confound to be held fixed and stated, like negatives or metrics (0.5).

</details>

**Q7.** Reconcile the paper's gains with the CRISPRi benchmark finding no improvement.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** They are not contradictory because they measure different kinds of evidence. The paper's gains are on observational benchmarks, namely fine-mapped expression, splicing and polyadenylation quantitative trait loci, where the model is asked to discriminate variants that are statistically associated with a molecular phenotype. The independent benchmark is interventional: enhancers are actually silenced by CRISPR interference in K562 cells and the effect on the target gene is measured, so the model is asked to predict the consequence of a perturbation. Karollus and colleagues established that these can come apart, since a model may predict expression across genes well while making little use of distal sequence, and the finding that all six models systematically under-predict knockdown magnitude with the gap widening as enhancer-to-transcription-start-site distance increases is a direct continuation of that result. The honest synthesis is that Cerberus is a better observational model than Borzoi and not a better interventional one, and more generally that architectural progress on observational benchmarks does not automatically transfer to interventional ones. Distal enhancer effects remain unsolved irrespective of which long-range block is used, which also suggests the limitation is in the training data rather than in the architecture, since every architecture trained on the same observational data shares it.

**Grading keywords:** observational QTL discrimination versus interventional CRISPRi perturbation (0.75); Karollus showed these come apart, and the systematic under-prediction widening with distance continues that finding (0.75); synthesis, better observational but not interventional model (0.5); the limitation is likely in the data rather than the architecture, since all architectures share it (0.5).

</details>

**Q8.** What should be made of the in-house comparison and the eight-member ensemble?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Both are reasons to read the headline numbers with a specific kind of care rather than to dismiss them. The comparison is in-house, since Borzoi is also Calico's and three authors are Calico employees with a fourth consulting for the company, so the authors control the configuration of both the new model and the baseline; the usual risk in that situation is that the baseline is run as published while the new model is tuned, and the mitigation here is the controlled swap, which fixes the architecture and the training data and therefore limits the room for such asymmetry, although it does not eliminate it for the scaled-up comparison. The ensemble is the more concrete issue: Cerberus is released and benchmarked as an ensemble of eight replicates, and ensembling alone improves accuracy and particularly improves variant scoring, since a variant effect is a small difference between two nearly identical inputs and averaging across members reduces its noise variance by roughly one over the number of members. A difference between an eight-member ensemble and a single baseline model therefore conflates the architecture with the ensembling, and the like-for-like comparisons needed are single model against single model and ensemble against ensemble, with compute reported, which also bears on the efficiency claim since an eight-member ensemble costs eight forward passes.

**Grading keywords:** in-house comparison risks an asymmetrically tuned baseline, mitigated but not removed by the controlled swap (0.75); ensembling alone improves accuracy, especially variant scoring, since averaging reduces noise on small differences (0.75); an ensemble-versus-single comparison conflates architecture with ensembling (0.5); require single-versus-single and ensemble-versus-ensemble with compute, which also bears on the efficiency claim (0.5).

</details>

**Q9.** Design the evaluation that would establish state-space blocks are better for genomics.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The claim concerns a component, so the design must isolate it and then test whether the isolated advantage generalises. I would fix one data pipeline, one set of chromosome-level splits, one output resolution and one read-out convention, then build the full grid of long-range blocks — transformer, unidirectional state space, bidirectional state space, and dilated convolutions as a floor — crossed with at least two input stems, since ASAP showed the stem can dominate and an advantage that exists only with one stem is not an advantage of the block. Every arm would receive the same training budget, the same hyperparameter search budget and several seeds, with parameter count and wall-clock compute reported and parameter-matched variants included, so that inductive bias is separated from capacity; a performance-versus-parameters curve is more informative than a single point. Evaluation must be decomposed rather than aggregated: stratified by distance to the transcription start site and by region class, since the paper's own breakdown shows the regimes differ, and reported on both observational benchmarks with matched negatives and interventional ones, specifically the CRISPRi enhancer screens, because the two have been shown to come apart. To test the claim that the block exploits its longer context I would run a distance-resolved ablation, replacing sequence at increasing distances with dinucleotide-preserving shuffles and measuring the response profile, since nominal receptive field is not the context used. Finally, because state-space blocks are less interpretable than attention, I would check that attribution and in silico mutagenesis behave stably under them across window offsets and seeds, as that determines whether the model can be used for the interpretive work these models are largely built for.

**Grading keywords:** fixed pipeline, splits, resolution and read-out, with a block-by-stem grid including a convolutional floor (0.75); equal budgets, seeds, reported and matched parameters and compute, performance-versus-parameters curves (0.75); decomposed evaluation stratified by distance and region, on both observational matched-negative and interventional CRISPRi benchmarks (0.75); distance-resolved shuffle ablation to test context use (0.5); attribution stability under SSMs across offsets and seeds (0.5).

</details>
