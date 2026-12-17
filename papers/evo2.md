# Evo 2: Genome Modelling and Design Across All Domains of Life

**Paper:** Brixi, G., Durrant, M. G., Ku, J., Poli, M., Brockman, G., Chang, D., Gonzalez, G. A., King, S. H., Li, D. B., Merchant, A. T., Naghipourfar, M., Nguyen, E., Ricci-Tam, C., Romero, D. W., Sun, G., Taghibakshi, A., Vorontsov, A., Yang, B., Deng, M., Gorton, L., Nguyen, N., Wang, N. K., Adams, E., Baccus, S. A., Dillmann, S., Ermon, S., Guo, D., Ilango, R., Janik, K., Lu, A. X., Mehta, R., Mofrad, M. R. K., Ng, M. Y., Pannu, J., Ré, C., Schmok, J. C., St. John, J., Sullivan, J., Zhu, K., Zynda, G., Balsam, D., Collison, P., Costa, A. B., Hernandez-Boussard, T., Ho, E., Liu, M.-Y., McGrath, T., Powell, K., Burke, D. P., Goodarzi, H., Hsu, P. D. & Hie, B. L. "Genome modelling and design across all domains of life with Evo 2." *Nature* (2026). [doi:10.1038/s41586-026-10176-5](https://doi.org/10.1038/s41586-026-10176-5) · preprint [bioRxiv 2025.02.18.638918](https://doi.org/10.1101/2025.02.18.638918) · code and weights: [github.com/ArcInstitute/evo2](https://github.com/ArcInstitute/evo2) · **check the author list against the published version before quoting.**
**Lecture link:** L4/L7–L8 — the largest **DNA language model**, and the clearest case study of the self-supervised branch. Read with [DNA language models](papers/dna-language-models.md) (the overview and the critiques), [AlphaGenome](papers/alphagenome.md) and [AlphaGenome 2](papers/alphagenome2.md) (supervised contrast), [Cerberus](papers/cerberus.md) (same Hyena/Mamba lineage, supervised), [sparse autoencoders for scFMs](papers/sae-scfms.md) (same interpretability method), [Chiron3D](papers/chiron3d.md) (uses DNA-FM embeddings).
**Keywords:** Evo 2, StripedHyena 2, multi-hybrid architecture, input-dependent convolutions, OpenGenome2, 9.3 trillion tokens, 1 million token context, single-nucleotide resolution, next-token prediction, byte tokenization, zero-shot variant effect, BRCA1, variants of unknown significance, sparse autoencoder, BatchTopK SAE, mechanistic interpretability, genome-scale generation, fully open, Savanna

> **🔑 INPUT → OUTPUT**
>
> | | Specification |
> |---|---|
> | **Input** | Raw DNA, **byte-tokenized** — one token per nucleotide, no k-mers, no BPE. (cite index="158-1">A 1 million token context window with single-nucleotide resolution.</cite> Optionally a **phylogenetic species tag** to condition generation. |
> | **Objective** | (cite index="157-1">Next-token prediction on the byte-tokenized OpenGenome2 dataset</cite> — autoregressive, i.e. each base predicted from those before it |
> | **Output** | A **probability distribution over the next nucleotide**. From that: (a) a **likelihood** for any sequence → zero-shot variant scoring by likelihood difference; (b) **embeddings** from the residual stream → features for supervised heads; (c) **generated DNA** by sampling, up to chromosome scale |
> | **Sizes** | (cite index="157-1">40.3 B / 6.5 B / 1.1 B parameters; 50 / 32 / 25 layers; hidden size 8,192 / 4,096 / 1,920; FFN size 22,528 / 11,264 / 5,120; 64 / 32 / 15 heads; 9.3 T / 2.4 T / 1 T total tokens</cite> |
> | **Training data** | (cite index="158-1">9 trillion DNA base pairs from a highly curated genomic atlas spanning all domains of life</cite>; (cite index="153-1">OpenGenome2, 8.8 trillion tokens</cite>; (cite index="150-1">8.8 trillion nucleotides from bacteria, archaea, eukarya and bacteriophage</cite> |
> | **Architecture** | (cite index="157-1">StripedHyena 2, the first multi-hybrid architecture based on input-dependent convolutions</cite> |
> | **Availability** | (cite index="151-1">Fully open, including model parameters, training code, inference code, and the OpenGenome2 dataset</cite> |

> **TL;DR.** Evo 2 is the DNA-language-model programme taken to its limit: **one token per base, a million bases of context, 9.3 trillion training tokens, every domain of life, 40 billion parameters, and everything released.** The objective is the simplest possible — predict the next nucleotide — and from that single objective three capabilities fall out: **likelihoods** (score any variant with no fine-tuning), **embeddings** (features for supervised tasks, reaching (cite index="156-1">state-of-the-art performance on classifying *BRCA1* variants of unknown significance in breast cancer</cite>), and **generation** (design sequences up to genome scale). The paper also does something unusual for a genomics model: it opens the box with **sparse autoencoders** and finds interpretable features.

> **🧭 EXAM USE.** Five things. (1) **Why byte tokenization matters** — a variant is one base, so any coarser token destroys the thing you want to score. (2) **One objective, three uses** (likelihood, embedding, generation) — the cleanest example of what a generative model buys. (3) **StripedHyena 2** and why a hybrid rather than pure attention or pure convolution. (4) **The honest weakness**: next-token prediction is directional, and the 2026 benchmarks name Evo 2 specifically. (5) **The SAE work**, because interpretability of a genomic model is rare and quotable.

---

## 0. The problem Evo 2 is trying to solve

🧮 **State the problem before the method.** Two distinct problems, and Evo 2 claims both.

**(i) Variant interpretation at genome scale.** Most of the genome is non-coding, most human variants are non-coding, and the overwhelming majority have no annotation and no measured effect. Clinically this is the **variant of unknown significance** problem: a patient's sequencing returns a variant nobody has seen before, and there is no assay, no family history and no functional data. What is needed is a score, for *any* variant, computed from sequence alone, that correlates with deleteriousness. Alignment-based conservation scores do this and are strong for coding variants; (cite index="154-1">the paper notes poor performance indicating gaps elsewhere</cite>, and the open question was whether a learned model could do better, particularly in non-coding regions where alignments are shallow and harder to interpret.

**(ii) Design.** The harder, more ambitious goal: to write DNA that does something. That requires a model of what sequences are *possible* — a distribution over genomes — rather than a classifier. (cite index="156-1">Creating a machine to design functions across the diversity of life would require it to learn a deep, generalist representation of biological complexity.</cite>

**Why one model for both.** An autoregressive model over DNA gives a probability for every sequence. A probability distribution can be **evaluated** (giving variant scores) and **sampled** (giving design), so a single density model serves both problems. That is the architectural thesis, and it is why the paper emphasises (cite index="151-1">generalist capabilities over task-specific optimization.</cite>

---

## 1. Byte tokenization: one token per base

(cite index="157-1">Evo 2 is trained using next-token prediction on the byte-tokenized OpenGenome2 dataset.</cite> (cite index="153-1">It models DNA sequences at single-nucleotide resolution at up to 1 million base pair context length.</cite>

🧮 **Why this is not a detail, and is the first thing to say about Evo 2.** Earlier DNA models tokenized coarsely: DNABERT used overlapping k-mers, DNABERT-2 and the Nucleotide Transformer use byte-pair encoding over multi-base units. That shrinks the sequence and so eases the quadratic cost of attention — but it is catastrophic for the main application. **A variant is a single base.** If the token is a 6-mer or a BPE unit, then substituting one base changes which token appears, and the model's representation of the change is a swap between two unrelated vocabulary items rather than a one-base perturbation; worse, the tokenization of the *entire downstream sequence* can shift, so a single substitution alters tokens far from the variant. Single-nucleotide tokens make the variant operation exactly what it is biologically: change one symbol, leave the rest alone.

⚖️ **What it costs, and how Evo 2 pays.** One token per base means a million-base context is a million tokens, which is impossible for quadratic attention — hence the architecture (§2). It also means the model must learn codon structure, motif grammar and repeat structure from scratch, with no help from a tokenizer that groups bases; the bet is that 9.3 trillion tokens is enough to learn them, which is a bet about scale that the smaller models could not make. **The trade-off, stated generally: coarse tokens buy context length and cost resolution; byte tokens buy resolution and demand an architecture that can afford the length.** This is the same resolution-versus-span trade-off as [Orca](papers/orca.md)'s cascading decoder and [Decima](papers/decima.md)'s pooling.

---

## 2. StripedHyena 2

(cite index="150-1">Evo 2 uses StripedHyena 2, the first convolutional multi-hybrid architecture.</cite> (cite index="157-1">The first multi-hybrid architecture based on input-dependent convolutions.</cite>

🧮 **Why a hybrid rather than pure attention or pure convolution — the design argument.**

| Mechanism | Cost in sequence length $N$ | What it is good at | What it cannot do |
|---|---|---|---|
| **Self-attention** | $O(N^2)$ | Arbitrary long-range, content-based lookup: "find the token matching this one, wherever it is" | Scale to $N = 10^6$ |
| **Convolution** (including Hyena's long implicit convolutions) | $O(N \log N)$ | Position-based, local-to-medium structure; cheap at enormous $N$ | A fixed filter applies the same operation regardless of content |
| **Input-dependent convolution** | Sub-quadratic | A filter whose behaviour **depends on what it is reading** — recovering some content-sensitivity of attention at convolution's cost | — |

**The hybrid ("striped") answer is to interleave both**: most layers are cheap convolutional operators carrying the long context, with attention layers placed at intervals to supply the content-based lookup that convolution cannot. The result is a model that spans a million tokens while retaining some of attention's selectivity. **"Input-dependent" is the key phrase**: a standard convolution's filter is a fixed parameter, so it performs the same transformation on every input, whereas making the filter a function of the input lets the operator behave differently depending on context — which is precisely attention's advantage, obtained more cheaply.

⚖️ **Place it in the lineage.** This is the same problem that generated [Enformer](papers/enformer.md)'s attention, [Cerberus](papers/cerberus.md)'s bidirectional Hydra blocks, and Caduceus's Mamba layers ([see the DNA-LM page](papers/dna-language-models.md)). Evo 2 is at the extreme end: the longest context, so the most aggressive departure from attention. **Note the irony worth stating**: [GET](papers/get.md) dissolves the same problem by tokenizing peaks instead of bases, spanning megabases with a plain transformer — the length problem only exists because of the commitment to single-base resolution, and that commitment is exactly what makes Evo 2 able to score variants and GET unable to.

---

## 3. One objective, three uses

**(a) Likelihood → zero-shot variant effect.** Compute $\log p(\text{reference})$ and $\log p(\text{alternative})$ and take the difference. No fine-tuning, no labels, no assay; the reasoning is evolutionary, since a model trained across all domains of life assigns high probability to patterns that recur, so a substitution that sharply lowers the likelihood is one evolution appears to have avoided. (cite index="150-1">The paper reports *BRCA1* variant results without task-specific finetuning.</cite>

**(b) Embeddings → supervised heads.** (cite index="156-1">A supervised model built on Evo 2 embeddings attains state-of-the-art performance on classifying *BRCA1* variants of unknown significance in breast cancer.</cite> The repository also demonstrates (cite index="155-1">exon classification using Evo 2 embeddings.</cite>

⚠️ **Note the distinction between (a) and (b), which is easy to blur and worth marks.** The zero-shot result and the *BRCA1* VUS result are **different claims**: the first uses only the likelihood and no labels, the second trains a supervised classifier on top of frozen embeddings and therefore needs labelled *BRCA1* variants. Both are legitimate; only the first is zero-shot. A paper reporting both is making a weaker claim about zero-shot ability than the headline suggests, and in an exam one should say which result rests on which.

**(c) Sampling → design.** (cite index="151-1">Evo 2 achieves robust prediction and generation performance from molecular to genome scale</cite>, with (cite index="155-1">DNA prompt-based generation and "DNA autocompletion", and prompting using phylogenetic species tags for generation.</cite>

🧮 **Why species tags are a clever conditioning trick.** A single density over all of life would generate an average genome, which belongs to no organism. Conditioning on a phylogenetic tag lets the same model be steered — "generate bacterial sequence", "generate human-like sequence" — turning one generalist density into many conditional ones without separate models. **This is the condition-as-input design again** ([AlphaGenome 2](papers/alphagenome2.md), [Nicheformer](papers/nicheformer.md)'s assay tokens): a new condition is a new input value rather than a new model.

⚖️ **And why genome-scale generation claims need care.** Generating a chromosome-length sequence that has plausible statistics is a far weaker claim than generating one that *functions*, and validity here is the structural analogue of [AlphaFold 3](papers/alphafold3-boltz2.md)'s PoseBusters problem: a realistic-looking output is not a working one, and nothing in a likelihood certifies function. Unless a generated sequence has been synthesised and tested, design results are hypotheses.

---

## 4. Sparse autoencoders: opening the box

(cite index="150-1">Using sparse autoencoders, the authors identified a diverse set of features.</cite> (cite index="157-1">A BatchTopK sparse autoencoder, a variant of the TopK sparse autoencoder, was trained on activations from the Evo 2 7B residual stream following layer 26 (a Hyena layer).</cite>

🧮 **Why an SAE, and why this matters here specifically.** The motivating problem is **superposition**: a network with far fewer neurons than concepts represents many concepts in overlapping directions, so an individual neuron is polysemantic and inspecting it reveals nothing clean. A sparse autoencoder learns an overcomplete dictionary with a sparsity constraint, so each input activates few dictionary elements and each element can correspond to one interpretable concept. The **TopK** variant enforces sparsity by keeping exactly the $k$ largest activations rather than via an L1 penalty, which removes the penalty-weight hyperparameter and the shrinkage it causes; **BatchTopK** applies the constraint across a batch rather than per example, allowing the number of active features to vary between inputs — some sequences genuinely contain more features than others. **Exactly the same machinery is applied to single-cell foundation models** on [the SAE page](papers/sae-scfms.md), so the two pages should be revised together.

⚖️ **Why this is the most important non-performance contribution.** Every other claim here is about accuracy, and accuracy claims in this field have repeatedly been undermined by baselines. Interpretability claims are different in kind: if a dictionary element reliably corresponds to, say, exon boundaries or a particular repeat class, that is a statement about what the model has represented which does not depend on beating a baseline. **It is also the only route to answering whether the model has learned biology or statistics**, which is the standing question for the whole DNA-LM programme. The caveat is that SAE features are validated by inspection, so there is a risk of reading meaning into whatever a feature happens to correlate with; the discipline required is to pre-specify the concepts being looked for and report how many features failed to map to anything.

---

## 5. Limitations

- **Next-token prediction is directional, and this is the central architectural criticism.** The model conditions only on sequence to the *left* of each position, whereas a variant's effect depends on context on both sides. The 2026 *Genome Biology* zero-shot benchmark discussed on [the DNA-LM page](papers/dna-language-models.md) names Evo 2 explicitly among models whose next-token objective gives limited contextual awareness and reduced ability to differentiate variant effects — the same critique that motivates Caduceus's bidirectionality and [Cerberus](papers/cerberus.md)'s Hydra blocks. **Evo 2's scale does not fix a structural property of its objective.**
- **No cell-type specificity, by construction.** A sequence likelihood is a property of the sequence, and the genome is the same in every cell, so Evo 2 cannot say that a variant acts in hepatocytes and not in neurons. Only a supervised model with cell-type outputs or conditioning can ([AlphaGenome](papers/alphagenome.md), [AlphaGenome 2](papers/alphagenome2.md)).
- **Likelihood is a proxy for constraint, not for function.** A variant may lower likelihood because it is unusual in composition or repeat context rather than because it is deleterious, and a functionally important but recently evolved element carries no conservation signal at all.
- **The strongest result is not zero-shot**: the *BRCA1* VUS performance comes from a supervised model on Evo 2 embeddings, needing labels (§3).
- **Generation is unvalidated as function**: realistic statistics are not demonstrated function (§3).
- **Nominal versus used context.** A million-token window is a capacity claim; whether the model uses distant context requires a distance-resolved test, which is exactly what [Karollus](papers/karollus-enhancers.md) showed Enformer failed.
- **Enormous compute** — 40 B parameters and 9.3 T tokens — so controlled ablations separating scale, architecture and corpus are infeasible for anyone else, even though the weights are open.
- **Evaluation leakage is hard to exclude** at this corpus size, though (cite index="151-1">releasing the OpenGenome2 dataset</cite> is what makes checking possible at all, and is a model for the field.
- **SAE features are validated by inspection** (§4).

---

## 6. Exam-style questions

**Q1.** What problem is Evo 2 built to solve, and why can one model address both halves of it?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Two problems. The first is variant interpretation at genome scale: most of the genome is non-coding, most human variants are non-coding, and the great majority have no annotation and no measured effect, which in a clinical setting is the variant of unknown significance problem, where a patient's sequencing returns a variant nobody has seen before and there is no assay, no family history and no functional data; what is needed is a score computable for any variant from sequence alone that correlates with deleteriousness. The second is design, meaning writing DNA that does something, which requires a model of which sequences are possible, that is a distribution over genomes, rather than a classifier. A single model addresses both because an autoregressive model over DNA defines a probability for every sequence, and a probability distribution can both be evaluated, which yields variant scores as likelihood differences, and sampled, which yields design. That is the architectural thesis and it is why the paper emphasises generalist capabilities over task-specific optimisation, stating that creating a machine to design functions across the diversity of life would require it to learn a deep, generalist representation of biological complexity. The practical consequence is that the same density model serves both prediction and generation with no task-specific training, which is the strongest argument for a generative rather than a discriminative formulation.

**Grading keywords:** variant interpretation, most variants non-coding and unannotated, the VUS problem with no assay or family history (0.75); design requires a distribution over sequences rather than a classifier (0.5); one autoregressive density can be both evaluated and sampled, hence both tasks (0.75); the paper's generalist-over-task-specific framing (0.25).

</details>

**Q2.** Why is byte tokenization essential, and what does it cost?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** It is essential because a variant is a single base, and any coarser tokenization destroys the operation one wants to perform. Earlier DNA models tokenized coarsely, DNABERT using overlapping k-mers and DNABERT-2 and the Nucleotide Transformer using byte-pair encoding over multi-base units, which shortens the sequence and so eases attention's quadratic cost. But if a token is a six-mer or a byte-pair unit, then substituting one base replaces one vocabulary item with another unrelated one, so the model represents the change as a swap between distinct symbols rather than as a one-base perturbation; worse, the tokenization of the entire downstream sequence can shift, so a single substitution alters tokens far from the variant itself. Evo 2 instead uses one token per nucleotide, with next-token prediction on the byte-tokenized OpenGenome2 dataset at single-nucleotide resolution, so the variant operation is exactly what it is biologically, namely changing one symbol and leaving the rest alone. The cost is twofold. A million bases of context becomes a million tokens, which is impossible for quadratic attention and therefore forces the architecture, StripedHyena 2. And the model must learn codon structure, motif grammar and repeat organisation from scratch with no help from a tokenizer that groups bases, which is a bet that nine point three trillion tokens suffice. Stated generally, coarse tokens buy context length and cost resolution, while byte tokens buy resolution and demand an architecture that can afford the length.

**Grading keywords:** a variant is one base, so coarse tokens make a substitution a swap of unrelated symbols (0.75); downstream retokenization means one substitution alters distant tokens (0.5); names the coarse-tokenizing predecessors (0.25); costs are a million-token context forcing the architecture, and learning codon and motif structure unaided (0.75); the general trade-off statement (0.25).

</details>

**Q3.** Explain StripedHyena 2 and why a hybrid.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** StripedHyena 2 is described as the first multi-hybrid architecture based on input-dependent convolutions, and the rationale is that the two available mechanisms have complementary strengths and costs. Self-attention scales quadratically in sequence length but performs arbitrary long-range, content-based lookup, finding the token that matches a query wherever it occurs; it cannot reach a million tokens. Convolutions, including the long implicit convolutions of the Hyena family, scale as roughly N log N and are cheap at enormous lengths, but a standard filter is a fixed parameter and therefore performs the same transformation regardless of what it is reading. The hybrid or striped design interleaves the two, using mostly cheap convolutional operators to carry the long context with attention layers placed at intervals to supply the content-based selectivity that convolution lacks. The phrase input-dependent is the crucial one: making a convolution's filter a function of the input allows the operator to behave differently depending on context, recovering part of attention's advantage at convolution's cost. This situates Evo 2 in a clear lineage, since the same quadratic-cost problem produced Enformer's attention, Cerberus's bidirectional Hydra blocks and Caduceus's Mamba layers, with Evo 2 at the extreme end because its context is longest and its departure from attention correspondingly most aggressive. It is worth adding the irony that GET dissolves the same problem entirely by tokenizing peaks rather than bases, spanning megabases with an ordinary transformer, which shows that the length problem exists only because of the commitment to single-base resolution, and that this commitment is exactly what lets Evo 2 score variants and prevents GET from doing so.

**Grading keywords:** attention is quadratic but content-based; convolution is cheap but content-independent, with correct complexities (0.75); the hybrid interleaves cheap long-context layers with periodic attention (0.5); input-dependent filters recover content-sensitivity at lower cost (0.75); the lineage through Enformer, Cerberus and Caduceus, with Evo 2 at the extreme (0.5); the GET contrast showing the problem stems from base resolution (0.25).

</details>

**Q4.** Name the three uses of the single objective and distinguish the two BRCA1 claims.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The objective is next-token prediction, from which three capabilities follow. First, likelihoods: computing the log probability of the reference and of the alternative sequence and taking the difference gives a zero-shot variant effect score requiring no fine-tuning, labels or assay, justified evolutionarily because a model trained across all domains of life assigns high probability to recurring patterns, so a substitution that sharply lowers likelihood is one evolution appears to have avoided. Second, embeddings: representations from the residual stream can serve as features for supervised heads, as demonstrated for exon classification. Third, generation: sampling from the distribution produces DNA, supporting prompt-based generation and DNA autocompletion, with phylogenetic species tags available as conditioning. The two BRCA1 claims must be distinguished because they are different in kind and the distinction is easy to blur. The paper reports BRCA1 variant results without task-specific fine-tuning, which is the genuinely zero-shot likelihood-based claim. Separately it reports that a supervised model built on Evo 2 embeddings attains state-of-the-art performance on classifying BRCA1 variants of unknown significance in breast cancer, and that result trains a classifier on top of frozen embeddings and therefore requires labelled BRCA1 variants, so it is not zero-shot. Both are legitimate, but the strongest headline number rests on the supervised version, which means the zero-shot claim is weaker than a casual reading suggests, and any answer should state which result rests on which.

**Grading keywords:** likelihood differences for zero-shot variant scoring with the evolutionary rationale (0.75); embeddings as features for supervised heads, with exon classification (0.5); sampling for generation, with species-tag conditioning (0.5); distinguishes zero-shot likelihood BRCA1 from supervised-on-embeddings BRCA1 VUS requiring labels, and notes the headline rests on the latter (0.75).

</details>

**Q5.** Why are sparse autoencoders used, and why is this the most important non-performance result?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** They are used to address superposition. A network with far fewer neurons than the concepts it must represent encodes many concepts in overlapping directions, so an individual neuron is polysemantic and inspecting it reveals nothing clean. A sparse autoencoder learns an overcomplete dictionary under a sparsity constraint, so each input activates only a few dictionary elements and each element can correspond to a single interpretable concept. The authors trained a BatchTopK sparse autoencoder, a variant of the TopK sparse autoencoder, on activations from the Evo 2 seven-billion-parameter model's residual stream following layer twenty-six, a Hyena layer, and identified a diverse set of interpretable features. The TopK variant enforces sparsity by retaining exactly the k largest activations rather than through an L1 penalty, which eliminates the penalty-weight hyperparameter and the shrinkage an L1 term induces; BatchTopK applies the constraint across a batch rather than per example, allowing the number of active features to vary between inputs, which is appropriate because some sequences genuinely contain more features than others. This is the most important non-performance contribution because every other claim in the paper is about accuracy, and accuracy claims in this field have repeatedly been undermined by simple baselines, whereas an interpretability claim is different in kind: if a dictionary element reliably corresponds to exon boundaries or a repeat class, that is a statement about what the model represents which does not depend on beating any baseline. It is also the only available route to answering whether the model has learned biology or merely sequence statistics, which is the standing question for the whole DNA language model programme. The caveat is that features are validated by inspection, so one risks reading meaning into whatever a feature happens to correlate with, and the discipline required is to pre-specify the concepts sought and report how many features mapped to nothing.

**Grading keywords:** superposition makes neurons polysemantic, so an overcomplete sparse dictionary separates concepts (0.75); correct SAE details, BatchTopK on the 7B residual stream after layer 26 (0.5); TopK avoids the L1 penalty weight and its shrinkage; BatchTopK lets feature count vary per input (0.75); interpretability claims do not depend on beating baselines and are the only route to the biology-versus-statistics question (0.75); validation-by-inspection caveat with the pre-specification remedy (0.25).

</details>

**Q6.** What is the central architectural criticism of Evo 2?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** That next-token prediction is directional. The model conditions each position only on the sequence to its left, whereas the effect of a variant depends on sequence context on both sides, since regulatory elements and structural features surround a position rather than preceding it. This is a property of the objective rather than of the implementation, so it is not remedied by scale, and that is the crucial point: Evo 2 is the largest model in this class, trained on nine point three trillion tokens with forty billion parameters, and the criticism still applies because adding data and parameters does not make a left-to-right factorisation bidirectional. The 2026 Genome Biology benchmark of zero-shot variant effect prediction names Evo 2 explicitly among models that, by relying on a next-token objective, exhibit limited contextual awareness and a reduced ability to differentiate variant effects, placing it alongside DNABERT and HyenaDNA on that axis despite their enormous differences in scale. The same observation motivated the alternatives: Caduceus is bidirectional and reverse-complement equivariant and surpassed Nucleotide Transformer version two on non-coding variant effects with seven point seven million parameters against five hundred million, and Cerberus replaces Borzoi's transformer with bidirectional Hydra blocks on the argument that DNA regulation has no reading direction. A fair answer should add that a mitigation exists, namely that aggregating zero-shot scores over several surrounding tokens improves discrimination because a variant alters the likelihood of its neighbours as well as its own, so part of the lost bidirectional information can be recovered at scoring time rather than in the architecture.

**Grading keywords:** next-token prediction conditions only on the left, while variant effects depend on both sides (0.75); it is a property of the objective, so scale cannot fix it, which is the crucial point given Evo 2's size (0.75); the 2026 benchmark names Evo 2 alongside DNABERT and HyenaDNA (0.5); Caduceus's bidirectionality with the 7.7 M versus 500 M result, and Cerberus's Hydra blocks (0.5); the aggregation-over-neighbours mitigation (0.25).

</details>

**Q7.** Why can Evo 2 not say which cell type a variant acts in?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Because what it computes is the likelihood of a DNA sequence, and a sequence likelihood is a property of the sequence alone. The genome is essentially identical in every cell of an organism, so a function of sequence can return only one value per locus, and nothing in the input names a cell type nor does the next-token objective provide any mechanism for conditioning on one. The consequence is that Evo 2 and the supervised sequence-to-function models answer different questions rather than competing: Evo 2 can answer whether a variant disrupts something evolution appears to protect, which is a cell-type-agnostic, conservation-like statement, whereas only a supervised model can answer whether a variant reduces a particular gene's expression in hepatocytes, because that model has per-cell-type output heads or, as in AlphaGenome 2, an explicit cell-state input supplied at every layer. It is worth noting that Evo 2 does possess a conditioning mechanism of a different sort, the phylogenetic species tag used to steer generation, which shows that the architecture can accept conditioning; what is absent is any training signal that would attach a cell type to a likelihood, since the corpus is genomes rather than assays. The natural synthesis, pursued elsewhere, is to use such a model as a pretrained representation and fine-tune it on measured assays, which is what Chiron3D does with DNA foundation-model embeddings, thereby combining unlimited unlabelled sequence with the supervision that ties a representation to cell-type-specific function.

**Grading keywords:** a likelihood is a property of sequence, which is identical across cells, and nothing names a cell type (0.75); the two model families answer different questions, conservation-like versus cell-type-specific regulatory effect (0.75); AlphaGenome 2's condition-as-input contrast, and the species tag showing conditioning is possible but no cell-type signal exists in a genome corpus (0.5); the fine-tuning synthesis as in Chiron3D (0.5).

</details>

**Q8.** Evo 2 is fully open. Why does that matter?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Because the paper releases model parameters, training code, inference code and the OpenGenome2 dataset, and each of those four enables something different. Open parameters allow anyone to reproduce the reported numbers, test the model on new benchmarks and probe it, so claims become falsifiable in practice rather than resting on the authors' own evaluation, which matters in a field where evaluation choices have repeatedly decided outcomes. Open inference code removes ambiguity about how a score was computed, which is important here because the aggregation scheme used to turn likelihoods into a variant score materially affects rankings and is one of the reasons genomic models have been hard to compare. Open training code allows the architecture to be examined and, in principle, retrained, although the compute involved makes that infeasible for most groups. Most unusually, releasing the training dataset is what makes evaluation-leakage checking possible at all: at nine trillion base pairs nobody could otherwise verify that benchmark regions were absent from pretraining, and undocumented corpora are precisely the problem identified for pathology and single-cell foundation models, where proprietary training data make both leakage and the diversity-versus-volume question unverifiable. The instructive comparison is with the perturbation field, where State and Stack carry non-commercial terms and X-Cell's weights were unreleased, so the decisive ablations cannot be run by third parties, and with structural biology, where AlphaFold 3's restricted licence provoked open reproductions that reset the baseline. Evo 2 is the example of a frontier model released in a form that permits the scrutiny its claims require.

**Grading keywords:** names the four released components and what each enables (0.75); open weights make claims falsifiable rather than author-dependent, given that evaluation choices decide outcomes (0.5); open inference code fixes the scoring and aggregation ambiguity that makes genomic models hard to compare (0.5); the released dataset uniquely enables leakage checking, contrasted with proprietary pathology and scFM corpora (0.75); contrasts with perturbation models' restricted weights and AlphaFold 3's licence (0.25).

</details>

**Q9.** Design the evaluation that would establish Evo 2's scale was worth it.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The claim is that scale in data, parameters and context produced a better model, so the design must vary each independently and hold the consumer fixed. Fortunately the paper supplies the parameter and token series needed, since models at roughly forty billion, six and a half billion and one point one billion parameters were trained on nine point three, two point four and one trillion tokens respectively; performance on every task should be reported against both axes rather than at a single point, which would show whether returns have saturated and whether parameters or tokens are binding. Against that, three baselines are decisive and must use identical scoring. A conservation score such as phyloP or GERP, since that is what a likelihood model ultimately approximates and it costs nothing; a bidirectional model of comparable or much smaller size, such as Caduceus, which tests whether the directional objective rather than the scale is limiting and where the published seven point seven million against five hundred million result suggests scale is not the operative variable; and a randomly initialised model of identical architecture under identical fine-tuning, which separates pretraining from architecture. Every variant score must use one aggregation scheme fixed in advance, including whether scores are aggregated over surrounding tokens, since that choice alone moves rankings, and variants must be reported stratified by class, by distance to the transcription start site and by alignment depth, because the interesting claim concerns non-coding regions with shallow alignments where conservation scores are weakest. The context claim needs a distance-resolved test of its own: performance as a function of how far the informative sequence lies from the variant, since a million-token window is a capacity claim and Karollus and colleagues showed that Enformer's nominal long range was not used. Finally, because the dataset is released, evaluation regions should be verified absent from OpenGenome2 and the check reported, and the interpretability work extended by pre-specifying the concepts sought and reporting how many dictionary features mapped to none.

**Grading keywords:** uses the existing parameter and token series to report performance against both axes rather than a single point (0.75); three decisive baselines, conservation scores, a bidirectional model such as Caduceus, and random initialisation (0.75); one pre-fixed aggregation scheme including neighbour aggregation, with stratification by variant class, TSS distance and alignment depth (0.75); a distance-resolved test of the context claim, citing Karollus (0.5); verify evaluation regions absent from the released OpenGenome2, and pre-specify SAE concepts (0.5).

</details>
