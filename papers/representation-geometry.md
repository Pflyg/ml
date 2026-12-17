# Where the Biology Lives: Layer Depth and Dimensionality in Single-Cell Foundation Models

**Papers:** "Intermediate Layers Encode Optimal Biological Representations in Single-Cell Foundation Models" ([arXiv:2604.14838](https://arxiv.org/abs/2604.14838), 2026) · "Do single-cell foundation models need 512 dimensions for one number?" ([arXiv:2611.40040](https://arxiv.org/abs/2611.40040), 2026). **2026 preprints — verify details before quoting.**
**Lecture link:** L7–L8 — two 2026 papers asking **where** inside a foundation model the biology sits, rather than whether it is there at all. Read with [the zero-shot scFM critique](papers/scfm-zeroshot.md), [scGPT](papers/scgpt.md), [Geneformer](papers/geneformer.md), [scPRINT](papers/scprint.md), [the low-rank bottleneck](papers/low-rank-bottleneck.md), [sparse autoencoders](papers/sae-scfms.md).
**Keywords:** layer selection, intermediate layers, final-layer default, linear probing, representation geometry, embedding dimensionality, 512 dimensions, trajectory inference, perturbation modelling, context dependence, probe depth, benchmark convention, effective dimensionality

> **🔑 WHAT THEY STUDY (not new models)**
>
> | | Finding |
> |---|---|
> | **The convention they attack** | (cite index="120-1">All current benchmarks extract features from final layers by default.</cite> |
> | **Finding 1 — depth** | (cite index="120-1">This assumption fails: optimal representations exist at 60% depth for trajectory inference and shift dramatically (0–96%) across cellular contexts for perturbation modeling.</cite> |
> | **Finding 2 — width** | (cite index="116-1">"Do single-cell foundation models need 512 dimensions for one number?"</cite> — the title is the argument: a gene's expression is one scalar, yet it is embedded in hundreds of dimensions |
> | **Why it matters** | Every published scFM benchmark number is conditional on a layer choice nobody justified |

> **TL;DR.** The scFM literature has spent three years arguing about *whether* foundation models beat simple baselines. These two papers ask a prior question: **are we even reading the model correctly?** The first shows that the universal convention of taking features from the **final layer** is wrong — the best representation sits around **60% depth** for trajectory inference, and for perturbation modelling the optimal depth swings across essentially the whole network (0–96%) depending on the cellular context. The second asks why a single number per gene needs hundreds of dimensions to represent. Together they imply that **published benchmark numbers are conditional on an unexamined choice**, so some of the field's negative results may be measurements of bad layer selection rather than of bad models.

> **🧭 EXAM USE.** Four things. (1) **Why final layers are the wrong default** — the mechanistic reason, which is the same one that explains it in NLP and vision. (2) **Why context-dependent optimal depth is the more damaging finding** than a fixed wrong default. (3) **What this does and does not rescue** from the zero-shot critique. (4) **Dimensionality versus information content** — the second paper's point.

---

## 1. Why final layers are the wrong place to look

🧮 **The mechanistic reason, which generalises well beyond single-cell.** A network trained with an objective is optimised so that its **final** representation serves **that objective**. For a masked-token or reconstruction objective, the final layer is shaped to reconstruct masked gene values — so it is specialised toward the pretraining task, and specialisation means discarding whatever the pretraining task does not need. Intermediate layers have not yet been specialised: they hold a more general representation, built up from the input but not yet collapsed onto the training objective's requirements.

**This is a well-established pattern elsewhere.** In language models, middle layers consistently give the best features for transfer tasks, with the last layers devoted to next-token prediction specifics; in vision, the penultimate block generalises better than the output. **There was never a reason to expect single-cell models to differ**, and the fact that the whole field defaulted to final layers anyway is the kind of inherited convention that persists because nobody checks it.

⚖️ **Why the "60% depth for trajectory inference" number is informative.** Trajectory inference needs a representation in which **continuous, graded transitions** between cell states are faithfully laid out — the geometry of the embedding has to reflect developmental ordering. A reconstruction objective has no reason to preserve that geometry at the output: it needs enough information to reconstruct counts, and it can hold that information in a representation whose geometry is distorted relative to biological similarity. **Intermediate layers retain more of the geometry and less of the task specialisation**, which is exactly the trade-off trajectory inference is sensitive to.

---

## 2. The context-dependence is the damaging finding

(cite index="120-1">Optimal representations ... shift dramatically (0–96%) across cellular contexts for perturbation modeling.</cite>

🧮 **Why this is much worse than "use layer 60% instead of the last".** A fixed wrong default is easy to fix: measure once, publish the number, everyone updates. But if the optimal depth **varies from the very first layer to almost the last depending on cellular context**, then there is no layer that can be recommended, and three serious consequences follow.

1. **Layer choice becomes a hyperparameter that must be tuned per task and per dataset** — which means it must be tuned on a validation split, and any paper that tuned it on test data has inflated its result. Since nobody was tuning it at all, the papers are not guilty of that, but it does mean a tuned method could now beat an untuned one for reasons unrelated to the method.
2. **Published comparisons may be unfair in unpredictable directions.** If model A's useful representation happens to sit near its final layer and model B's does not, the standard protocol favours A for reasons that have nothing to do with representation quality. **This could partly explain why scFM benchmark results have been so inconsistent across studies** — a possibility worth raising but not yet demonstrated.
3. **It suggests the information is distributed, not localised.** A range spanning nearly the whole network implies different contexts are encoded at different stages, which argues for reading several layers rather than choosing one — and indeed concatenating or learning a weighted combination across layers is the obvious response, standard practice in NLP probing.

⚖️ **The honest caveat.** A reported optimum spanning 0–96% could also indicate that depth barely matters and the measured optimum is noise — if the performance-versus-depth curve is nearly flat, the argmax wanders. **The decisive thing to check in the paper is whether the curves are peaked or flat**, and whether the optimum is stable across seeds and resampling. A flat curve would support a weaker but still useful conclusion: layer choice is not important, so the final-layer default is harmless.

---

## 3. What this rescues from the zero-shot critique — and what it does not

[The zero-shot evaluation](papers/scfm-zeroshot.md) found frozen scGPT and Geneformer embeddings frequently beaten by selecting 2,000 highly variable genes, with scVI and Harmony leading on batch metrics and corpus scaling failing to help.

🧮 **The rescue argument, stated fairly.** If those evaluations read the final layer, and the final layer is not where the biology is, then the negative results measured **final-layer representations** rather than **what the model knows**. A fair re-evaluation would sweep layer depth for every model and report each at its best, which is the standard the first paper's finding implies. That is a legitimate and important correction, and it should be applied.

⚠️ **Why it does not rescue much, and this is the part to get right.** Three reasons.

- **The baselines are not layer-dependent.** Highly variable gene selection, scVI and Harmony have no layers to sweep, so sweeping only the foundation models' layers grants them a free optimisation the baselines do not receive. **A fair comparison must give the baselines a comparable degree of freedom** — for example tuning the number of HVGs, or scVI's latent dimension — otherwise the sweep manufactures an advantage.
- **Sweeping requires labels.** Choosing the best layer requires evaluating layers against the task, which needs labelled validation data — so a "zero-shot" claim with a swept layer is no longer zero-shot. The strongest form of the scFM claim was that the representation is useful *without* task-specific adaptation, and layer selection is task-specific adaptation.
- **The low-rank bottleneck points elsewhere.** [The decoder-bottleneck paper](papers/low-rank-bottleneck.md) swapped encoders — scGPT, SE-600M, Tahoe-x1 — and found performance unchanged, locating the limitation in the decoder. If the encoder is not the constraint for perturbation prediction, then which encoder layer is read cannot be the constraint either.

**So the honest conclusion is: layer selection is a real methodological error that should be corrected, and correcting it is unlikely to overturn the main negative findings** — though it may change individual rankings, which is reason enough to do it.

---

## 4. Dimensionality: one number, 512 dimensions

(cite index="116-1">"Do single-cell foundation models need 512 dimensions for one number?"</cite>

🧮 **The question behind the title.** In these architectures a gene is a token, and a token carries an embedding of several hundred dimensions. But the *measured* content of a gene in a cell is a single scalar — a count, or in rank-based schemes like [Geneformer](papers/geneformer.md)'s and [Nicheformer](papers/nicheformer.md)'s, an ordinal position. So the representation is enormously wider than the data it encodes, and the question is what the extra dimensions are doing.

**Three possible answers, and they have different implications.**

| Answer | Implication |
|---|---|
| They encode **gene identity**, not just its value — which gene this token is, its learned functional character | Legitimate and probably the main answer: the dimensions carry a learned gene embedding, which is the part that could transfer ([the gene-embedding hub](papers/gene-embedding-hub.md) catalogues 67 such embeddings) |
| They encode **context** — how this gene's value should be read given the rest of the cell | Legitimate, and is what attention needs width for |
| They are **mostly unused**, with the effective dimensionality far below the nominal one | The damaging answer: it would mean the models are substantially over-parameterised in width, and that much smaller models would do as well |

⚖️ **How you would tell, and why it connects to the bottleneck paper.** Measure the **effective rank** of the embeddings — the number of principal components needed to capture most variance — and compare it with the nominal dimension. [The low-rank decoder bottleneck](papers/low-rank-bottleneck.md) did exactly this one component further on and found the decoder's first attention layer passes perturbations through a low-rank output confined to a training-fixed subspace. **If a similar gap exists at the token-embedding level, then "low effective rank despite high nominal width" is a property of the whole architecture family rather than of one decoder**, which would be the more important finding and is the obvious experiment to run next.

🧮 **Why this matters practically and not just aesthetically.** Width drives parameter count, memory and compute quadratically in attention, so an unnecessary factor of several in embedding dimension is a large waste. More importantly, it bears on the field's central question: [Caduceus](papers/dna-language-models.md) beat a 500 M-parameter model with 7.7 M parameters by imposing correct inductive biases, and [Zo-1](papers/zo1.md) matches a 100 M-cell model with 0.52 M parameters. **A third demonstration that these models are far larger than their task requires would make a pattern** — and the pattern's lesson is that scale has been substituting for understanding.

---

## 5. Limitations

- **Both are 2026 preprints**, not peer-reviewed.
- **A 0–96% optimum range may indicate a flat curve** rather than genuine context-dependence; whether the performance-versus-depth curves are peaked, and stable across seeds, is the thing to check (§2).
- **Sweeping layers needs labels**, so it is not compatible with a strict zero-shot claim (§3).
- **Baselines have no layers to sweep**, so any re-evaluation must grant them comparable degrees of freedom or the comparison is unfair in the opposite direction (§3).
- **Does not address whether the models are useful** — only where to read them; the encoder-swap result suggests the bottleneck lies elsewhere for perturbation prediction (§3).
- **"Needs 512 dimensions" is a question, not a demonstrated redundancy** — the dimensions plausibly encode gene identity and context, and a low effective rank has to be measured rather than assumed (§4).
- **Findings are per architecture family**, and whether they transfer to other designs — rank-based tokenizers, mixture-of-experts decoders, diffusion models — is untested.

---

## 6. Exam-style questions

**Q1.** Why are final layers the wrong default, and why should this have been expected?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Because a network trained with an objective is optimised so that its final representation serves that objective, and for a masked-token or reconstruction objective the final layer is shaped specifically to reconstruct masked gene values. Specialisation entails discarding whatever the pretraining task does not require, so the final layer is the most task-specific and therefore the least general representation in the network. Intermediate layers have not yet undergone that specialisation: they hold a representation built up from the input but not yet collapsed onto the training objective's requirements, and so retain information and geometric structure that the output layer has dispensed with. This should have been expected because it is a well-established pattern in other domains, with middle layers of language models consistently providing the best features for transfer tasks while the final layers are devoted to the specifics of next-token prediction, and with the penultimate block in vision models generalising better than the output. There was never a principled reason to expect single-cell models to behave differently, and the fact that the entire field nonetheless defaulted to final-layer extraction is an example of an inherited convention persisting because nobody checked it. The specific finding that trajectory inference is best served at around sixty per cent depth is intelligible on the same reasoning: trajectory inference requires an embedding whose geometry faithfully reflects continuous graded transitions between cell states, and a reconstruction objective has no reason to preserve that geometry at the output, since it needs only sufficient information to reconstruct counts and may hold that information in a geometrically distorted form.

**Grading keywords:** the final layer is optimised for the pretraining objective, and specialisation means discarding what that objective does not need (0.75); intermediate layers are less specialised and retain more general structure (0.5); the established NLP and vision pattern, so this was predictable, and the convention was inherited unchecked (0.75); the trajectory-specific reason, geometry of graded transitions is not preserved by a reconstruction objective (0.5).

</details>

**Q2.** Why is context-dependent optimal depth worse than a fixed wrong default?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Because a fixed wrong default is trivially fixable while a varying optimum is not. If the best layer were always at sixty per cent depth, one measurement would suffice and the whole field could update its protocol. The reported finding for perturbation modelling is instead that the optimum shifts across essentially the entire network, from zero to ninety-six per cent of depth, depending on cellular context, which means no single layer can be recommended. Three consequences follow. Layer choice becomes a hyperparameter requiring tuning per task and per dataset, which means it must be selected on a validation split, and any future paper tuning it on test data would inflate its result; past papers are not guilty of this since nobody tuned it at all, but it does mean a tuned method could now beat an untuned one for reasons unrelated to the method itself. Published comparisons may be unfair in unpredictable directions, because if one model's useful representation happens to sit near its final layer while another's does not, the standard protocol favours the first for reasons unconnected to representation quality, and this could partly explain the notorious inconsistency of single-cell foundation model benchmark results across studies, although that remains a hypothesis rather than a demonstrated explanation. And a range spanning nearly the whole network suggests the information is distributed rather than localised, with different contexts encoded at different stages, which argues for reading several layers rather than choosing one, whether by concatenation or by a learned weighted combination, as is standard practice in language-model probing. The honest caveat is that an optimum spanning zero to ninety-six per cent could equally indicate that depth barely matters and the measured argmax is wandering over a nearly flat curve, so whether the performance-versus-depth curves are peaked and stable across seeds is the decisive thing to check.

**Grading keywords:** a fixed default needs one measurement while a varying optimum admits no recommendation (0.5); layer choice becomes a tunable hyperparameter requiring validation splits, with the inflation risk (0.75); comparisons become unfair in unpredictable directions, possibly explaining benchmark inconsistency, flagged as a hypothesis (0.75); distributed information argues for multi-layer reading as in NLP probing (0.5); the flat-curve caveat and the check for peakedness and seed stability (0.75).

</details>

**Q3.** Does this rescue single-cell foundation models from the zero-shot critique?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Only partially, and much less than it first appears. The rescue argument is legitimate as far as it goes: the zero-shot evaluation found frozen scGPT and Geneformer embeddings frequently beaten by selecting two thousand highly variable genes, with scVI and Harmony leading on batch metrics, and if those evaluations read the final layer while the biology sits elsewhere, then they measured final-layer representations rather than what the models know, so a fair re-evaluation sweeping depth and reporting each model at its best is a correction that should be made. Three considerations limit how much it changes. First, the baselines have no layers to sweep: highly variable gene selection, scVI and Harmony offer no analogous choice, so sweeping only the foundation models' layers grants them a free optimisation the baselines do not receive, and a fair comparison must give baselines comparable degrees of freedom, such as tuning the number of highly variable genes or scVI's latent dimensionality, or the sweep simply manufactures an advantage. Second, selecting the best layer requires evaluating layers against the task, which requires labelled validation data, so a zero-shot claim made with a swept layer is no longer zero-shot; the strongest version of the foundation-model claim was that the representation is useful without task-specific adaptation, and layer selection is precisely task-specific adaptation. Third, the low-rank decoder bottleneck paper swapped encoders, pairing the same decoder with scGPT, SE-600M and Tahoe-x1, and found performance essentially unchanged, locating the limitation in the decoder; if the encoder is not the constraint for perturbation prediction then which encoder layer is read cannot be the constraint either. The honest conclusion is that layer selection is a real methodological error worth correcting, that correcting it may change individual rankings, and that it is unlikely to overturn the main negative findings.

**Grading keywords:** states the rescue argument fairly and that the correction should be made (0.5); baselines have no layers, so sweeping grants a free optimisation unless baselines get comparable freedom, with examples (0.75); sweeping needs labels, so it is no longer zero-shot, defeating the strongest form of the claim (0.75); the encoder-swap result locates the bottleneck in the decoder, so layer choice cannot be the constraint (0.75); balanced conclusion (0.25).

</details>

**Q4.** What could 512 dimensions per gene be doing?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** In these architectures a gene is a token carrying an embedding of several hundred dimensions, while the measured content of a gene in a cell is a single scalar, either a count or, under rank-based tokenisation as in Geneformer and Nicheformer, an ordinal position, so the representation is far wider than the data it encodes. There are three candidate explanations with different implications. The dimensions may encode gene identity rather than merely the gene's value in this cell, that is which gene the token is and its learned functional character, which is legitimate and is probably the principal answer, since that learned gene embedding is the component that could transfer across tasks and is precisely the kind of object the gene-embedding hub catalogues across sixty-seven embeddings from eleven modalities. They may encode context, meaning how this gene's value should be interpreted given the rest of the cell, which is also legitimate and is what attention requires width to compute. Or they may be largely unused, with the effective dimensionality far below the nominal one, which is the damaging possibility because it would mean the models are substantially over-parameterised in width and that much smaller models would perform as well. Distinguishing these is an empirical question answered by measuring the effective rank of the embeddings, that is the number of principal components required to capture most of the variance, and comparing it with the nominal dimension. This connects directly to the low-rank decoder bottleneck paper, which performed the analogous analysis one component downstream and found the decoder's first attention layer passing perturbations through a low-rank output confined to a training-fixed subspace; if a comparable gap exists at the token-embedding level then low effective rank despite high nominal width is a property of the whole architecture family rather than of one decoder, which would be the more important finding.

**Grading keywords:** a token's embedding is hundreds of dimensions while the measured content is one scalar, or an ordinal under rank tokenisation (0.75); gene identity and learned functional character as the likely main answer, linking to the gene-embedding hub (0.75); context as a second legitimate use requiring width for attention (0.5); largely unused as the damaging possibility, tested by effective rank versus nominal dimension (0.75); the connection to the decoder bottleneck and the family-wide implication (0.5).

</details>

**Q5.** Why does model size relative to task requirements keep recurring in this course?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Because three independent results now point the same way, and together they suggest that scale has been substituting for understanding. Caduceus surpassed Nucleotide Transformer version two on non-coding variant effect prediction using seven point seven million parameters against five hundred million, achieving this by imposing two correct inductive biases, namely bidirectionality, because DNA regulation has no reading direction, and reverse-complement equivariance, because which strand the reference records is arbitrary. Zo-1 matches or beats a model trained on over one hundred million perturbed cells using about half a million parameters fitted in closed form on a central processing unit in roughly six seconds, by retrieving measured responses and rescaling them. And the dimensionality question asks whether hundreds of embedding dimensions per gene are warranted when the measured content of a gene in a cell is a single number, with the low-rank decoder bottleneck having already demonstrated that a decoder's effective rank is far below its nominal capacity. The common lesson is that where a correct inductive bias, an explicit mechanism or a simpler representation is available, it substitutes for a great deal of scale, and conversely that large models in this field appear to be using their capacity inefficiently. The practical significance is not primarily computational cost, although width drives parameters and memory and enters attention quadratically, but epistemic: if a small model with the right structure matches a large one, then the large one has not demonstrated that it learned anything the small one lacks, and the field's claims about emergent biological understanding from scale are correspondingly weaker. The constructive reading is that effort is better directed at identifying the right inductive biases and representations than at adding parameters.

**Grading keywords:** Caduceus's 7.7 M versus 500 M via bidirectionality and reverse-complement equivariance, with the reasons for each (0.75); Zo-1's 0.52 M parameters fitted in seconds beating a 100 M-cell model (0.75); the dimensionality question plus the decoder's demonstrated low effective rank (0.5); the shared lesson that correct structure substitutes for scale, and large models use capacity inefficiently (0.5); the epistemic rather than merely computational significance, weakening emergence-from-scale claims (0.5).

</details>

**Q6.** How would you re-run the zero-shot scFM evaluation given these findings?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** I would keep the original design, which compared frozen foundation-model embeddings against highly variable gene selection, scVI and Harmony across several datasets and tasks, and change three things. First, sweep layer depth for every foundation model and report both the best layer and the full performance-versus-depth curve, since the curve rather than the argmax is what reveals whether depth matters at all, and report whether the optimum is stable across seeds and resampled datasets; a flat curve would support the weaker conclusion that the final-layer convention was harmless. Second, grant the baselines comparable degrees of freedom, tuning the number of highly variable genes, scVI's latent dimensionality and Harmony's parameters over equivalently sized grids, because sweeping only one side manufactures an advantage, and report every method at its best under an identical selection protocol. Third, be explicit about what is no longer zero-shot: layer selection requires labelled validation data, so I would report two settings, a strict zero-shot setting with the layer fixed in advance by a rule stated before seeing results, and a tuned setting where every method including the baselines selects hyperparameters on a validation split, with test data touched once. I would additionally report multi-layer readouts, concatenation and a learned weighted combination, since the finding that the optimum spans nearly the whole network suggests the information is distributed and that choosing one layer is the wrong framing. Finally I would include the ablation that the whole debate needs and that layer sweeping does not address, namely each architecture randomly initialised and read at the same swept layers, because if a random network's best layer performs comparably then the question of which layer to read is moot and pretraining is contributing nothing.

**Grading keywords:** sweep depth and report full curves plus seed and resampling stability, since the curve not the argmax is informative (0.75); grant baselines equivalent tuning freedom under an identical protocol (0.75); separate strict zero-shot with a pre-stated layer rule from a tuned setting, touching test data once (0.75); multi-layer readouts given distributed information (0.5); the random-initialisation control read at the same layers (0.5).

</details>

**Q7.** Why might a 0–96% optimal range be uninformative?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Because an argmax over a nearly flat function is dominated by noise. If performance varies only slightly with depth, then the layer achieving the maximum in any particular run is determined largely by sampling variation rather than by any property of that layer, and reporting the range of argmaxes across contexts will then span almost the whole network regardless of whether depth matters. The reported range of zero to ninety-six per cent is consistent with two opposite situations: genuine strong context dependence, in which each context has a sharply peaked optimum at a different depth, or near-irrelevance of depth, in which every context has a flat curve and the argmax wanders. These have opposite practical implications, since the first means layer selection is a critical hyperparameter requiring careful tuning while the second means the final-layer convention was harmless all along, so distinguishing them is essential rather than a technicality. The diagnostics are straightforward and should be demanded: report the full performance-versus-depth curve rather than only its argmax, so peakedness is visible; report the performance gap between the best and the worst layer, since a small gap settles the matter immediately; report the gap between the best layer and the final layer specifically, because that is the quantity the field's convention bears on; and report stability of the argmax across random seeds and across resampled subsets of each dataset, because an argmax that moves under resampling is noise. If the curves prove peaked and the optima reproducible, the finding is important; if flat, the paper's contribution reduces to reassurance that an unexamined convention was not costly, which is still worth knowing but is a much weaker claim.

**Grading keywords:** an argmax over a flat function is noise-dominated, so the range spans the network regardless (0.75); two opposite situations are consistent with the same reported range, with opposite practical implications (0.75); the diagnostics, full curves, best-minus-worst gap, best-minus-final gap, and argmax stability across seeds and resampling (0.75); states what follows under each outcome (0.5).

</details>

**Q8.** What should a practitioner actually do?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Treat the layer as a hyperparameter rather than accepting the final-layer default, but keep it in proportion. Concretely, if labelled validation data are available for the task, sweep depth on that split and select the best layer, reporting that this was done, since the finding establishes that the default is not justified and that the cost of checking is a single sweep. If no labels are available, the sweep cannot be performed honestly, and I would then read an intermediate layer around sixty per cent depth as a better-motivated default than the final layer for geometry-sensitive tasks such as trajectory inference, while noting the choice explicitly as an assumption. Where the task permits, read several layers rather than one, by concatenating or learning a weighted combination, since the evidence that the optimum spans nearly the entire network suggests the information is distributed and that selecting a single layer is the wrong framing in the first place. More important than any of this, however, is to keep the comparison honest: always run the cheap baselines on the same data, meaning highly variable gene selection with a simple probe, and scVI or Harmony where integration matters, because the central finding of this literature remains that those baselines are competitive, and layer selection does not change that, particularly since the baselines receive no analogous tuning. And for perturbation prediction specifically, the encoder-swap evidence indicates the bottleneck is in the decoder rather than the representation, so effort spent optimising which encoder layer to read is effort spent on the component that is not limiting, and would be better directed at the decoder or at the coverage of the perturbation data.

**Grading keywords:** treat layer as a hyperparameter and sweep it where validation labels exist, reporting that it was done (0.75); without labels, prefer a ~60% intermediate layer for geometry-sensitive tasks and state the assumption (0.5); read multiple layers given distributed information (0.5); always run the cheap baselines, which remain competitive and receive no analogous tuning (0.75); for perturbation, the decoder is the bottleneck so encoder-layer tuning is misdirected (0.5).

</details>

**Q9.** How do these papers relate to the sparse-autoencoder work?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** All three ask where and how information is represented inside a model rather than how accurate the model is, so they belong to the same interpretability programme, but they operate at different granularities and are complementary. The layer-depth work asks at which stage of the network a usable representation exists, which is a question about depth; the dimensionality work asks how much of the nominal width is doing anything, which is a question about the representation's effective size; and the sparse-autoencoder work asks what the individual directions mean, learning an overcomplete dictionary under a sparsity constraint so that superposition is undone and each dictionary element can correspond to one interpretable concept. The natural composition is to use the first to decide which layer to analyse, the second to establish how many directions are actually in use there, and the third to interpret those directions, and notably the Evo 2 analysis did exactly this implicitly by training its BatchTopK sparse autoencoder on a specific layer's residual stream rather than on the final output, which presupposes that layer choice matters. They also share an important virtue relative to the accuracy literature: an interpretability claim does not depend on beating a baseline, so whereas every accuracy result in this field has been undermined by someone finding a cheaper method that matches it, a finding that a particular dictionary element corresponds to exon boundaries, or that the effective rank is far below the nominal dimension, stands independently of any comparison. Together they also point toward the same conclusion as the low-rank decoder bottleneck, namely that these architectures use far less of their capacity than their size suggests, which is the strongest available explanation for why small models and explicit mechanisms keep matching large ones.

**Grading keywords:** all three ask where and how information is represented rather than how accurate the model is, at three granularities, depth, effective width, and direction meaning (0.75); the natural composition, choose the layer, measure the rank, interpret the directions (0.75); Evo 2's SAE was trained on a specific layer's residual stream, presupposing layer choice matters (0.5); interpretability claims do not depend on beating a baseline, unlike accuracy claims (0.75); they converge with the decoder bottleneck on capacity under-use (0.5).

</details>
