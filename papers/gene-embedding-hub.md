# Gene Embedding Hub: A Standardised Resource for Human Gene Representations

**Paper:** Tabares, D., Bohl, M. & Boeva, V. "Gene Embedding Hub: a standardized resource for human gene representations." *bioRxiv* 2026.10.29.762818 (2026). [doi:10.64898/2026.10.29.762818](https://doi.org/10.64898/2026.10.29.762818) · [github.com/BoevaLab/Gene-Embedding-Hub](https://github.com/BoevaLab/Gene-Embedding-Hub) — **preprint, not peer reviewed**.
**Lecture link:** Foundation models and gene representations. **Boeva lab**, so a strong exam candidate. Directly relevant to [GeneICL](papers/geneicl.md) (same first-author group), [Geneformer](papers/geneformer.md), [scGPT](papers/scgpt.md), [scFoundation](papers/scfoundation.md), [GLUE](papers/glue.md) (guidance graph), [TACTiCS](papers/tactics.md) (protein embeddings for gene matching), and the [perturbation baselines](papers/perturbation-baselines.md) critique, whose central finding is that *gene embeddings plugged into a linear model match deep models*.
**Keywords:** gene embeddings, gene representations, standardisation, Ensembl identifiers, master gene table, 67 embeddings, 11 modalities, DNA sequence, protein sequence, expression, literature, knowledge graphs, metadata, global similarity, local similarity, cross-embedding consensus, cross-embedding predictability, community contribution, benchmark resource, FAIR data

**2026:** [DeepSpot-M](papers/deepspot-m.md) — the downstream consumer that makes the catalogue operational.


**See also:** [GEARS](papers/gears.md) — a GO-derived gene graph put to work, and the circularity that follows.


> **TL;DR.** Dozens of papers represent a gene as a vector — from DNA sequence, protein sequence, co-expression, text, knowledge graphs, protein interaction networks — and dozens of downstream models consume those vectors. But they use **inconsistent identifiers, formats and preprocessing**, so they cannot be compared or swapped. Gene Embedding Hub standardises **67 gene embeddings across 11 modalities** onto a common human gene reference: each set ships as an embedding matrix with **Ensembl gene identifiers**, machine-readable metadata and processing documentation. The paper then validates the collection by measuring **global and local similarity, cross-embedding consensus and cross-embedding predictability**, and defines a contribution process so the community can add embeddings that meet stated technical and documentation requirements.

> **🧭 EXAM USE.** This is an **infrastructure / resource** paper, so the examinable content is not an architecture but a methodology: (1) *why standardisation is a scientific problem and not a clerical one* — identifier mismatch silently changes results; (2) the **four validation analyses** and what each can and cannot establish; (3) how a resource like this makes the **"is the embedding or the architecture doing the work?"** question answerable, which is the question the perturbation-baselines paper left open.

---

## 0. The paper section by section

| Paper section | What it does | Covered in |
|---|---|---|
| **Abstract / Introduction** | Gene embeddings supply machine-learning models with information from diverse biological sources, but their use is hindered by a lack of standardisation: inconsistent identifiers, formats and preprocessing conventions | §1 |
| **Resource construction** | A harmonised **master human gene table**; each embedding set reprocessed onto Ensembl identifiers; folder-per-set layout with matrix, identifiers, machine-readable metadata and processing documentation | §2 |
| **Collection statistics** | 67 core embeddings across 11 modalities; distributions of gene coverage and dimensionality per embedding | §3 |
| **Validation 1 — global similarity** | How similar are two embedding spaces overall? | §4 |
| **Validation 2 — local similarity** | Do they agree on each gene's neighbours? | §4 |
| **Validation 3 — cross-embedding consensus** | Which embeddings agree with the collection as a whole, and which are outliers? | §4 |
| **Validation 4 — cross-embedding predictability** | Can one embedding be predicted from another, i.e. is it redundant? | §4 |
| **Contribution framework** | Predefined technical and documentation requirements, submission validation, a contribution registry, publication workflow and an interactive catalogue | §5 |
| **Discussion** | Enables comparison of gene representations across modalities and provides standardised embeddings for training and downstream applications | §6 |

---

## 1. The problem: standardisation is not clerical (Introduction)

A **gene embedding** is a vector representation of gene identity. Its purpose is to inject prior knowledge about a gene into a model that would otherwise treat gene identity as an arbitrary index. They are used in:

- **Gene-identity embeddings inside foundation models** — scGPT, scFoundation and Geneformer all learn or consume one;
- **Priors and graphs** — GLUE's guidance graph is a structured form of the same idea, linking features across modalities by prior knowledge;
- **Cross-species feature mapping** — TACTiCS matches genes by **ProtBERT protein embeddings** rather than BLAST orthologs;
- **Downstream predictors** — the perturbation-baselines paper's most damaging finding was that a **linear model given a deep model's gene embeddings performs as well as that model's own decoder**, which makes "which embedding?" a more consequential question than "which architecture?".

🧮 **Why inconsistent identifiers are a scientific rather than an administrative problem.** Gene nomenclature is unstable: symbols are renamed, merged and deprecated; the same symbol can refer to different loci across annotation releases; Ensembl, Entrez, HGNC and UniProt identifiers map many-to-many rather than one-to-one. When an embedding indexed by gene symbol is joined to a dataset indexed by Ensembl identifier, some fraction of genes silently fails to match, and — worse — some fraction matches **incorrectly**. The consequence is not a visible error but a quiet degradation: a model receives the embedding of the wrong gene for some entries, performance drops for reasons invisible in any log, and a comparison between two embeddings partly measures how well each happened to join rather than what it encodes. Standardising onto a single reference with documented processing is what makes a comparison between embeddings a comparison **of the embeddings**.

⚖️ **The second problem is preprocessing.** Embeddings differ in dimensionality, in whether they are normalised or whitened, in whether they cover 5,000 or 20,000 genes, and in how missing genes are handled. Any of these can dominate a downstream comparison: a 1,024-dimensional embedding and a 50-dimensional one are not competing on equal terms, and an embedding covering fewer genes looks better or worse depending on whether the uncovered genes were the hard ones.

---

## 2. What the resource contains

| | |
|---|---|
| **Scale** | **67 core embeddings** across **11 modalities** |
| **Modalities** | DNA sequence, RNA, protein sequence, gene expression, biomedical literature, knowledge graphs, and others |
| **Per-set contents** | the embedding matrix; the **Ensembl gene identifiers**; **machine-readable metadata**; **processing documentation** |
| **Harmonisation** | a constructed and harmonised **master human gene reference table** onto which every set is mapped |
| **Reported statistics** | distribution of embeddings across the 11 modalities; **gene coverage and dimensionality** per embedding |
| **Code** | `Gene-Embeddings/` (processing pipelines, master table construction, comparative analyses) and `Gene-Embeddings-contributions/` (submission validation, registry, publication workflow, interactive catalogue) |

⚖️ **Why "modality" is the organising axis.** Grouping by the *source of information* rather than by the method that produced the vector is the choice that makes the collection scientifically useful, because the practical question a user faces is "what kind of prior knowledge do I want to inject?" — sequence, expression correlation, curated interactions or literature co-mention. It also sets up the validation: embeddings from the same modality should agree more with each other than with those from a different modality, and whether they actually do is an empirical question the consensus analysis answers.

---

## 3. The four validation analyses

These are the examinable content, because each answers a different question and has a different blind spot.

| Analysis | Question | What it establishes | Blind spot |
|---|---|---|---|
| **Global similarity** | How similar are two embedding spaces as a whole? | Whether two sets place genes in broadly the same configuration — typically compared via the correlation of pairwise gene–gene distances | Insensitive to local detail: two spaces can agree globally while disagreeing about every gene's immediate neighbours, which is what most downstream uses depend on |
| **Local similarity** | Do two embeddings agree on each gene's nearest neighbours? | The property that actually matters for most uses, since a model consuming a gene embedding usually exploits proximity | Depends on the neighbourhood size $k$; and agreement can be driven by a few dense, well-studied gene families |
| **Cross-embedding consensus** | Which embeddings agree with the collection as a whole? | Identifies consensus embeddings and **outliers** — an embedding far from all others either encodes something unique or is broken | Consensus is **not correctness**: if most embeddings derive from co-expression, they will agree with each other and a genuinely novel modality will look like an outlier precisely because it is informative |
| **Cross-embedding predictability** | Can embedding A be predicted from embedding B? | **Redundancy**: if A is accurately predictable from B, A adds no information beyond B, which is the question a practitioner choosing one actually has | Predictability is asymmetric and depends on the regressor's capacity; and a low-dimensional embedding may be predictable from a high-dimensional one simply because it has less to predict |

🧮 **Why predictability is the most useful of the four.** The practical decision is not "are these two embeddings similar?" but "if I already have B, is it worth adding A?". A high predictability of A from B answers that directly: A is redundant. This is the same logic as the linear-probe argument in the perturbation-baselines critique — if a simple model recovers one representation from another, the second contributes nothing beyond the first — and it is why a standardised collection is a prerequisite for ever asking it, since the regression requires both embeddings on a common gene set.

⚖️ **What none of the four establish.** All four are **intrinsic**: they describe relationships among the embeddings themselves. None measures whether an embedding is *useful* for any task. An embedding could be a consensus member, locally consistent and non-redundant, and still carry no information that improves prediction of expression, perturbation response or survival. The resource makes extrinsic benchmarking possible by putting everything on a common footing, but it does not perform it — and an exam answer should distinguish the two claims.

---

## 4. The contribution framework

The collection is designed to accept **community-contributed embeddings that meet predefined technical and documentation requirements**, with submission validation, a contribution registry, a publication workflow and an interactive catalogue.

⚖️ **Why this is a substantive design decision.** A static collection of 67 embeddings is a snapshot that ages immediately, since new embeddings appear continuously. Making contribution possible, but **gated by stated requirements**, is what distinguishes a maintained resource from a supplementary table. The trade-off is the familiar one for community resources: strict requirements keep quality high and keep comparisons valid, but raise the barrier and risk the collection stagnating; loose requirements grow the collection but reintroduce exactly the heterogeneity the resource exists to remove. The validation analyses partly mitigate this, since a contributed embedding that is a consensus outlier or trivially predictable from an existing one can be flagged automatically.

---

## 5. Limitations

- **Preprint**, not peer reviewed.
- **Human only** — no cross-species representations, which is what TACTiCS needed; a cross-species hub would be a different and harder construction problem.
- The validation is **intrinsic, not extrinsic**: it measures relationships among embeddings, not usefulness for any task. No downstream benchmark establishes which embedding to choose for which problem.
- **Consensus is not correctness.** Because many embeddings derive from overlapping sources — co-expression appears in several guises — agreement among them partly reflects shared provenance rather than shared truth, and a genuinely novel modality is penalised by the consensus measure.
- **Coverage and dimensionality vary** across sets, so comparisons remain confounded unless controlled; the resource reports these but does not equalise them.
- Standardisation **cannot repair** an embedding's underlying biases: an embedding built from literature inherits the field's attention bias toward well-studied genes, which is precisely the bias that matters when one hopes to predict something about an understudied gene (the same gap identified for perturbation prediction).
- A resource is only as current as its **maintenance**, and the gated contribution workflow is a commitment rather than a guarantee.

---

## 6. Exam-style questions

**Q1.** What is a gene embedding, and where are they used in the models on this course?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** A gene embedding is a vector representation of gene identity whose purpose is to supply a machine-learning model with prior information about a gene, so that gene identity is more than an arbitrary index. They appear throughout the course in several guises. Single-cell foundation models learn or consume gene-identity embeddings as part of their input representation, which is the case for scGPT, scFoundation and Geneformer. GLUE's guidance graph is a structured form of the same idea, encoding prior relationships between features across modalities so that unpaired integration becomes possible at all. TACTiCS matches genes between species by comparing mean-pooled ProtBERT protein-sequence embeddings rather than by BLAST orthology, which is a gene embedding used as a correspondence. And downstream predictors consume them directly, which is where they matter most, because the perturbation-baselines critique found that a linear model given a deep model's gene embeddings performed as well as that model's own decoder, making the choice of embedding more consequential than the choice of architecture for that task.

**Grading keywords:** definition as a vector representation of gene identity supplying prior information instead of an arbitrary index (0.5); foundation models' gene-identity embeddings, naming examples (0.5); GLUE's guidance graph as a structured instance, TACTiCS's protein embeddings as a correspondence (0.5); the linear-probe finding that makes the embedding more consequential than the architecture (0.5).

</details>

**Q2.** Why is inconsistent gene identifier use a scientific problem rather than an administrative one?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Gene nomenclature is unstable: symbols are renamed, merged and deprecated, the same symbol can refer to different loci in different annotation releases, and the major identifier systems such as Ensembl, Entrez, HGNC and UniProt map to one another many-to-many rather than one-to-one. When an embedding indexed by one system is joined to a dataset indexed by another, a fraction of genes silently fails to match and, more damagingly, a fraction matches incorrectly, so the model receives the vector belonging to a different gene for some entries. The problem is scientific because the failure is invisible: there is no error message, performance simply degrades for reasons that appear nowhere in any log, and a comparison between two embeddings then partly measures how successfully each happened to join to the dataset rather than what each encodes. Standardising every set onto one harmonised reference with documented processing is therefore a precondition for a comparison between embeddings to be a comparison of the embeddings, and the same reasoning extends to preprocessing conventions, since differences in normalisation, dimensionality and gene coverage can likewise dominate a downstream result.

**Grading keywords:** nomenclature instability and many-to-many identifier mapping (0.75); joins fail silently and, worse, match incorrectly (0.75); the failure is invisible, degrading performance and confounding comparisons with join success (0.75); the same argument extends to preprocessing conventions (0.25).

</details>

**Q3.** Describe the four validation analyses and what each establishes.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Global similarity asks how similar two embedding spaces are as a whole, typically by comparing the pairwise gene-to-gene distances they induce, and establishes whether two sets place genes in broadly the same configuration. Local similarity asks whether two embeddings agree on each gene's nearest neighbours, which establishes the property most downstream uses actually depend on, since a model consuming a gene embedding generally exploits proximity rather than global geometry. Cross-embedding consensus asks which embeddings agree with the collection as a whole, which identifies consensus members and flags outliers, an outlier being either uniquely informative or broken. Cross-embedding predictability asks whether one embedding can be predicted from another, which establishes redundancy and is the most directly useful of the four, because the practical decision a user faces is not whether two embeddings are similar but whether, given one, the other adds anything. Taken together they characterise the relationships among the embeddings, and the essential caveat is that all four are intrinsic measures and none of them establishes that any embedding is useful for any task.

**Grading keywords:** global similarity via pairwise distances, overall configuration (0.5); local similarity on nearest neighbours, the property downstream uses rely on (0.5); consensus identifying agreement and outliers, which are either novel or broken (0.5); predictability establishing redundancy and answering the practical choice (0.5); all four intrinsic, none establishing usefulness (0.25).

</details>

**Q4.** Why is cross-embedding predictability the most practically useful analysis?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Because it answers the question a practitioner actually has, which is not whether two embeddings resemble one another but whether, having already obtained one of them, it is worth adding the other. If embedding A can be predicted accurately from embedding B, then A contains no information beyond B for any model capable of performing that prediction, so A is redundant and the cost of obtaining and maintaining it is not repaid; if it cannot, A carries something genuinely additional and combining the two may help. The reasoning is identical to the linear-probe argument in the perturbation-baselines critique, where fitting a linear model on a deep model's own representations and finding that it matched the deep decoder showed that the architecture contributed nothing beyond the representation. Two qualifications belong in the answer: predictability is asymmetric, so A being predictable from B does not imply the converse, and it depends on the capacity of the regressor used, since a sufficiently flexible model can recover more than a linear one; and a low-dimensional embedding may be predictable from a high-dimensional one simply because it has less structure to recover, so dimensionality must be controlled before the result is interpreted.

**Grading keywords:** answers the incremental-value question rather than the similarity question (0.75); accurate prediction implies redundancy and no return on the cost (0.5); same logic as the linear-probe argument in the perturbation critique (0.5); asymmetry, regressor-capacity dependence and the dimensionality confound (0.75).

</details>

**Q5.** Why is consensus not correctness?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The consensus measure asks how closely an embedding agrees with the collection as a whole, so it inherits whatever the collection happens to contain. Many gene embeddings ultimately derive from overlapping sources — co-expression structure appears in several different guises, and literature-based and knowledge-graph embeddings both encode what has been written about well-studied genes — so agreement among them substantially reflects shared provenance rather than shared truth. The consequence is that an embedding built from a genuinely novel modality will be identified as an outlier precisely because it contributes information the others lack, which is the opposite of the conclusion a naive reading of the consensus score would draw, while a redundant embedding derived from the same source as many existing ones will score as a reassuring consensus member. The measure is therefore useful as a diagnostic, since a far outlier is worth examining and may be broken, but it must not be used as a quality criterion, and an answer should add that distinguishing the two cases requires extrinsic evidence, namely whether the outlier improves performance on some downstream task that the consensus embeddings do not.

**Grading keywords:** consensus inherits the collection's composition (0.5); many embeddings share provenance, notably co-expression and literature or knowledge-graph attention bias, so agreement reflects source not truth (0.75); a novel modality is flagged as an outlier precisely because it is informative, redundancy scores well (0.75); useful as a diagnostic, not a quality criterion; extrinsic evidence is needed to distinguish (0.5).

</details>

**Q6.** How does this resource bear on the perturbation-baselines critique?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The perturbation-baselines paper found that deep models for perturbation prediction did not beat simple baselines and, most pointedly, that a plain linear model fitted on a deep model's own gene embeddings performed as well as that model's decoder, which located whatever value those models have in their embeddings rather than in their architectures. That finding immediately raises the question the critique could not answer, namely *which* embedding is best and whether a better one would change the conclusion, and that question could not be asked rigorously because embeddings were not comparable: they used different identifiers, dimensionalities, gene coverage and preprocessing, so any comparison between them partly measured those differences. A standardised collection on a common gene reference is exactly the infrastructure needed to ask it, since a fair comparison requires every candidate embedding on the same gene set under the same preprocessing, evaluated with the same linear probe and the same splits. The important qualification is that the Hub makes the experiment possible but does not perform it: its validations are intrinsic, so establishing which embedding is useful for perturbation prediction, or for any other task, still requires an extrinsic benchmark with held-out data and appropriate baselines, which remains to be done.

**Grading keywords:** states the critique's linear-probe finding and that it locates the value in embeddings not architectures (0.75); that raises the which-embedding question, previously unanswerable because embeddings were incomparable (0.75); a common reference and preprocessing is the infrastructure a fair comparison needs (0.5); the Hub enables but does not perform the extrinsic benchmark (0.5).

</details>

**Q7.** What biases does standardisation fail to remove?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Standardisation makes embeddings comparable; it does not make them good, and it leaves every bias in the underlying source untouched. An embedding derived from biomedical literature or from a curated knowledge graph encodes the field's attention, so well-studied genes have rich, informative representations and understudied genes have sparse or essentially uninformative ones; this matters most in exactly the setting where a prior is most needed, since the genes one would most like to predict something about are the poorly characterised ones, which is the same gap the perturbation literature identifies when noting that random held-out genes are mostly well-characterised ones. An embedding derived from co-expression inherits the tissue and cell-type composition of the data it was computed on, so relationships specific to under-represented tissues are absent. Protein-sequence embeddings cover only coding genes, so non-coding genes including long non-coding RNAs are missing entirely, which is the same coverage limitation TACTiCS reported when roughly half of each species' genes had no usable protein sequence. Finally the collection is human only, so cross-species applications are not served. The resource does help indirectly, because documenting coverage, dimensionality and processing makes these biases visible and auditable rather than hidden, but visibility is not correction.

**Grading keywords:** literature and knowledge-graph embeddings encode attention bias, worst for the understudied genes one most wants to predict (0.75); co-expression embeddings inherit the tissue composition of their source (0.5); protein-sequence embeddings cover coding genes only, as in TACTiCS's halved coverage (0.5); human only (0.25); documentation makes biases visible but does not correct them (0.5).

</details>

**Q8.** What are the trade-offs in gating community contributions?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** A fixed collection ages the moment it is published, since new embeddings appear continuously, so accepting contributions is what distinguishes a maintained resource from a supplementary table; but accepting them without conditions would reintroduce precisely the heterogeneity of identifiers, formats and preprocessing that the resource exists to remove, making the collection internally incomparable again. Gating contributions on predefined technical and documentation requirements is the compromise, and its cost is the familiar one for community resources: a high barrier keeps quality and comparability high but discourages contribution and risks stagnation, whereas a low barrier grows the collection at the expense of the property that makes it valuable. Two features partly mitigate the tension. The validation analyses can be run automatically on a submission, so an embedding that is a consensus outlier or that is trivially predictable from an existing one can be flagged for review rather than silently absorbed, which converts a subjective quality judgement into a reproducible check. And requiring machine-readable metadata and processing documentation means that even a contributed embedding with unusual properties is at least auditable, so a user can decide for themselves. The remaining risk is simply maintenance, since a gated workflow is a commitment of effort rather than a guarantee of it.

**Grading keywords:** a static collection ages, so contribution is necessary to remain a maintained resource (0.5); ungated contribution reintroduces the heterogeneity the resource removes (0.75); the barrier trade-off between quality and stagnation (0.5); automated validation flags outliers and redundancy, and metadata keeps submissions auditable (0.75); maintenance is a commitment not a guarantee (0.25).

</details>

**Q9.** Design the extrinsic benchmark this resource makes possible.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The question to answer is which gene embedding, or which combination, is most useful for which task, and the resource supplies the precondition by putting every candidate on a common gene reference with documented processing. I would fix a small set of tasks that span the ways embeddings are actually consumed — predicting perturbation response, predicting cell-type-specific expression, prioritising variants, and a survival or clinical-outcome prediction — and for each define held-out splits that are honest for that task, meaning held-out perturbations and genes rather than random rows, with held-out genes characterised by how well studied they are so that performance on understudied genes is visible separately. Every embedding would then be evaluated through the **same** fixed downstream model, and I would use a linear probe as the primary one, since the perturbation critique showed a linear model on good embeddings matches deep decoders and since a simple probe isolates the embedding's contribution from the consumer's capacity; a stronger model would be reported as a secondary arm to check that the ranking is not an artefact of linearity. Critically, confounds must be controlled rather than ignored: gene coverage and dimensionality differ across sets, so I would restrict every comparison to the intersection of covered genes, and additionally report results after reducing all embeddings to a common dimensionality, since otherwise a high-dimensional set wins partly by capacity. The baselines that matter are a random embedding of the same dimensionality, a one-hot gene identity, and the best single existing embedding, since an addition is only worth making if it beats what is already free. I would also test combinations, because the predictability analysis predicts which pairs are redundant and that prediction should be checked against whether combining them helps. Everything would be run over several seeds and splits with variability reported, and the predictions released so the benchmark can be rescored.

**Grading keywords:** several tasks spanning real uses, with task-appropriate held-out splits and held-out genes stratified by how well studied they are (0.75); the same fixed downstream model for every embedding, a linear probe primarily, with a stronger secondary arm (0.75); control coverage and dimensionality by intersecting genes and equalising dimension (0.75); baselines of random embedding, one-hot identity and the best existing set (0.5); test combinations against the predictability prediction; seeds, variability and released predictions (0.5).

</details>
