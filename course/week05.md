# Week 5 — Chromatin Folding and Protein Folding

**Course week:** ML4Genomics, ETH Zürich — Week 5.
**Source:** structure and self-check questions from [julencw/ml4genomics-eth](https://github.com/julencw/ml4genomics-eth) (Autumn 2024 course notes), expanded here.
**Related pages:** [C.Origami](papers/corigami.md), [Akita](papers/akita.md), [Orca](papers/orca.md), [Chiron3D](papers/chiron3d.md), [ChromaFold](papers/chromafold.md), [HiCDiffusion](papers/hicdiffusion.md), [GraphReg](papers/graphreg.md), [ABC and CRISPRi](papers/abc-crispri.md), [AlphaFold 2](papers/alphafold2.md), [AlphaFold 3 / Boltz-2](papers/alphafold3-boltz2.md).
**Keywords:** CTCF, TADs, cohesin, loop extrusion, Hi-C, Hi-ChIP, ChIA-PET, enhancer-promoter interaction, DeepC, DeepTACT, TransEPI, C.Origami, receptive field, contact map, protein structure prediction, RaptorX, MSA, coevolution, PDB, angstrom, CNS

> **🔑 WHAT → WHY → HOW**
>
> | | |
> |---|---|
> | **What** | Part I: the 3D structure of chromatin — CTCF loops and enhancer–promoter contacts. Part II: the 3D structure of proteins |
> | **Why** | To understand the outcome of non-coding mutations and contribute to "decoding the human genome"; and to understand protein structure and function |
> | **How** | CNN, LSTM, self-attention — the same three tools, applied to a 2D output |

> **TL;DR.** Both halves predict a **contact map**: which pairs of positions in a 1D chain are close in 3D. For chromatin the chain is DNA and the map is Hi-C; for proteins the chain is amino acids and the map is residue contacts. The methods therefore rhyme — 1D encoder, then a 2D output head — but the **evidence** differs completely: protein folding has coevolution from MSAs, and chromatin has nothing equivalent.

> **🧭 HOW TO USE THIS.** The anchor for the whole 3D-genome group of papers. Be ready to (i) define enhancer, promoter, chromatin, (ii) say what is conserved across cell types and why, (iii) justify a receptive field of 1–2 Mb, (iv) name what to add besides sequence, and (v) explain what an MSA contributes to folding.

---

## 1. CTCF, TADs and why they matter

🧮 **CTCF** binds DNA and organises the genome, forming loops that bring distant regions into proximity so that enhancers can reach promoters. CTCF binding determines the large loops called **Topologically Associating Domains (TADs)**. **Enhancers and promoters within the same TAD are far more likely to interact**; the TAD boundary acts as an insulator.

⚖️ **The disease argument.** Mutations in TF and **CTCF binding sites** change the looping structure, which changes which enhancers reach which promoters, which changes expression. A mutation that destroys a boundary can let an enhancer activate a gene it should never reach — enhancer hijacking. This is the mechanism [C.Origami](papers/corigami.md) demonstrates with a 500 bp deletion and a translocation.

---

## 2. Profiling 3D structure

### Hi-C

🧮 Fix the cells to freeze the 3D conformation → cut the DNA with enzymes → **ligate**, so that fragments physically close to each other get joined → sequence the junctions → count how often each pair of regions is joined. The result is a **contact matrix**. Loops on the map mark regulated regions and are typically anchored by **CTCF** or by cohesin components **RAD21 / SMC3**.

### Hi-ChIP and ChIA-PET

Both add an immunoprecipitation step so that only interactions involving a chosen protein are captured.

| | Mechanism | Character |
|---|---|---|
| **Hi-ChIP** | Fix, fragment, **pull down with an antibody** to the protein of interest, then process as Hi-C | **Streamlined; much less sequencing** than Hi-C for the same protein-mediated signal |
| **ChIA-PET** | Fix, fragment, pull down, **add linkers** to DNA ends to create paired-end tags, sequence and map the PETs | **Extremely high resolution**; ideal for **distant** interactions |

⚖️ **Why this matters for model evaluation.** Hi-C measures all contacts including the dominant **distance-decay** background; Hi-ChIP and ChIA-PET measure only contacts mediated by one protein. A model trained on Hi-C is largely predicting distance decay unless evaluated in a distance-stratified way — the point made by [C.Origami](papers/corigami.md)'s Fig 2g and by every page here that insists on insulation score over raw matrix correlation.

---

## 3. Predicting 3D interactions

### DeepC

🧮 **Dilated CNN** predicting chromatin interaction scores for pairs of regions from **DNA sequence only**, trained in **two phases**: upstream layers first learn to predict chromatin features, then downstream dilated layers learn interactions while the pre-trained upstream weights are refined — i.e. transfer learning within one model. Hi-C is the ground truth.

⚖️ **Its biggest drawback:** the model **cannot be moved to a new tissue or cell type without retraining phase II** with that cell type's Hi-C. So the thing one most wants — a prediction for an unprofiled cell type — is exactly what it cannot give.

### DeepTACT

🧮 LSTMs, CNNs and attention over **sequence plus epigenomic** features to predict contacts.

⚖️ **Controversial, and instructively so.** The negative set of interactions was selected in a way that **altered the evaluation**, and the model **does not account for the genomic distance between the two regions** — which, given that contact frequency is dominated by distance decay, means a negative set differing in distance distribution from the positives makes the task partly trivial, or partly impossible, depending on direction. It also ignores global DNA and chromatin context around the elements. **This is the canonical cautionary example for negative-set construction** in the whole course.

### TransEPI

🧮 Input is a **2.5 Mb** region centred on the enhancer–promoter pair, with chromatin features **binned at 500 bp**: CTCF binding, DNase signal and five histone marks. Architecture is CNN + max-pool → **Transformer encoder** → fully connected prediction.

⚖️ Note what the design concedes: a 2.5 Mb window is chosen because that is the scale at which the relevant context lives, and seven feature tracks are supplied because sequence alone is not enough. Both concessions recur everywhere in this literature.

### C.Origami — the state of the art in the course

🧮 Multimodal network predicting **cell-type-specific** chromatin organisation from DNA sequence **plus CTCF binding and chromatin accessibility**. Two-stage **encoder–decoder**: residual CNN blocks extract features from the one-hot sequence and the epigenomic tracks → **Transformer encoder** captures long-range dependence → **2D CNN decoder with a large receptive field** outputs the Hi-C contact matrix. Window **2 Mb**, to cover typical TAD sizes; output bin size **8,192 bp**.

⚖️ Full treatment, including the figure-by-figure argument and the circularity objection to feeding in CTCF, is on [the C.Origami page](papers/corigami.md).

---

## 4. Part II: protein structure prediction

🧮 **Data.** The **Protein Data Bank** holds experimentally determined structures from X-ray crystallography, NMR and cryo-EM.

🧮 **Input and output.** Input is the primary amino-acid sequence. Output is either a **contact map** — a matrix saying whether two residues are spatially close, conventionally within **8 Å** between Cβ atoms (1 Å = 10⁻¹⁰ m) — or the **3D coordinates** of the residues directly.

| Approach | Route |
|---|---|
| **RaptorX** (older) | CNN predicts the **contact map**, which is then handed to the **CNS** (Crystallography and NMR System) software to produce 3D coordinates |
| **[AlphaFold](papers/alphafold2.md)** (modern) | Predicts **3D atomic coordinates directly**, bypassing the contact-map intermediate |

🧮 **RaptorX's inputs** are (i) the 1D amino-acid sequence and (ii) a **pairwise 2D input encoding coevolutionary information** between residue pairs, built from mutual information and pairwise contact potential derived from a multiple sequence alignment.

🧮 **Sparsity.** **Fewer than 2 % of residue pairs in a protein form contacts** — so contact prediction is a severely imbalanced problem, and precision at the top-L predictions is the standard metric rather than overall accuracy.

### What an MSA contributes

🧮 A **multiple sequence alignment** aligns homologous sequences across species. Two residues that are in physical contact are **evolutionarily coupled**: a mutation at one is tolerated only if compensated at the other, so the two positions **covary** across the alignment. Covariation is therefore an *observable proxy for spatial proximity*.

⚖️ **This is the asymmetry between the two halves of the week, and the most important point on the page.** Protein folding has an independent evidence channel — millions of homologous sequences shaped by selection, from which contacts can be read almost directly. **Chromatin folding has no equivalent.** There is no alignment of homologous loci across species from which TAD boundaries covary out. That is why AlphaFold 2 achieved near-experimental accuracy while 3D-genome prediction remains at the level of "the predicted map correlates with the measured one", and why 3D-genome models lean so heavily on measured epigenomic inputs instead.

---

## Understanding questions

**Q1.** What is an enhancer, a promoter, and chromatin?

<details>
<summary>Show answer & key points</summary>

**Answer.** A promoter is a region of DNA at or immediately around the transcription start site of a gene, where RNA polymerase and the general transcription machinery assemble to initiate transcription; it determines where transcription begins and contributes to how readily it begins. An enhancer is a DNA sequence that increases transcription of a target gene, and its defining features are that it can act from a considerable distance, often tens or hundreds of kilobases away, that it can act irrespective of its orientation, and that it typically acts by being brought into physical proximity with the promoter through looping of the intervening DNA. Enhancers carry clusters of transcription factor binding sites, and because the factors available differ between cell types, enhancer activity is strongly cell-type-specific, which is the main reason regulatory programmes differ between tissues that share an identical genome. Chromatin is the complex of DNA with proteins, principally histones, that packages and compacts the genome within the nucleus; roughly one hundred and forty-seven base pairs wrap around each histone octamer to form a nucleosome, and nucleosomes are further compacted into higher-order structure. The packaging is functionally decisive because a transcription factor cannot reach DNA that is wrapped in a nucleosome, so accessibility of chromatin gates which regulatory elements are usable in a given cell, and histone modifications mark regions as active or repressed and recruit the machinery that reads them. These three definitions connect directly to the week's subject: whether a given enhancer can act on a given promoter depends on whether the chromatin at both is accessible and on whether the three-dimensional folding of the chromatin brings them together, which is the quantity the week's models predict.

**Key points:** a promoter sits at the transcription start site where RNA polymerase and general machinery assemble, setting where and how readily transcription begins; an enhancer raises transcription of a target gene from a distance and in either orientation, acting by looping to the promoter, and carries clusters of TF binding sites making it strongly cell-type-specific, the main reason tissues sharing a genome differ; chromatin is DNA plus histones packaging the genome, about 147 bp per nucleosome with higher-order compaction, and it gates access since factors cannot reach nucleosome-wrapped DNA, with modifications marking active or repressed regions; the three connect because enhancer action requires accessibility at both ends and 3D proximity, which is what the week's models predict.

</details>

**Q2.** Is chromatin folding the same across cell types?

<details>
<summary>Show answer & key points</summary>

**Answer.** No, but the answer must be given at two levels because the structure is hierarchical and the levels behave differently. At the level of large domains, folding is substantially conserved: topologically associating domains and their boundaries are largely established by the binding of architectural proteins, principally CTCF together with the cohesin complex, and because CTCF binding is itself largely determined by sequence and is comparatively stable across cell types, the domain structure recurs to a considerable extent from one cell type to another and even between species at syntenic regions. At the level of individual contacts within domains, folding is markedly cell-type-specific: which enhancer contacts which promoter depends on which elements are active, which in turn depends on which transcription factors are present and which regions are accessible, and all of those differ between cell types. So the correct formulation is that the scaffold is conserved while the wiring within it varies, which is why the three-dimensional structure is described as reflecting cell-type-specific gene regulatory programmes even though some of its features are shared. This distinction has a direct methodological consequence that is worth adding. Because the conserved component is large and the variable component small, a model that simply predicts the average structure across cell types will score well on any pooled evaluation, and will do so without having learned anything cell-type-specific at all. Demonstrating cell-type specificity therefore requires an evaluation designed for it, such as a matrix of correlations between predictions for one cell type and measurements in another, where the quantity of interest is the margin between the diagonal and the off-diagonal entries rather than the diagonal alone.

**Key points:** no, but the hierarchy matters; TADs and their boundaries are largely set by CTCF and cohesin, CTCF binding is largely sequence-determined and stable, so domain structure is substantially conserved across cell types and even at syntenic regions between species; contacts within domains are markedly cell-type-specific since which enhancer reaches which promoter depends on element activity, factor availability and accessibility; the scaffold is conserved while the wiring varies; methodologically, the conserved component dominates so a cell-type-agnostic average scores well on pooled evaluation, and demonstrating specificity needs a cross-cell-type correlation matrix judged by the diagonal-minus-off-diagonal margin.

</details>

**Q3.** What is more conserved across cell types: TAD structure determined by CTCF binding, or enhancer–promoter interactions? Why?

<details>
<summary>Show answer & key points</summary>

**Answer.** TAD structure is the more conserved, and the reason lies in what determines each. Domains are established by architectural proteins, chiefly CTCF acting with cohesin, and the prevailing mechanistic account is loop extrusion, in which cohesin extrudes a loop of chromatin until it is halted by CTCF bound in the appropriate orientation. The positions at which CTCF binds are determined predominantly by the DNA sequence of its binding motif, including its orientation, and the genome is identical across the cell types of one organism, so the anchors are largely in the same places regardless of cell type, and the domains they delimit recur. The resulting structure is a stable scaffold, which is also why boundary positions are conserved between related species at syntenic loci. Enhancer-promoter interactions are a different matter, because whether an enhancer is active depends on whether the transcription factors it binds are expressed in that cell, whether the element is accessible, and whether the relevant coactivators are present, and all three differ between cell types by design, since that difference is what makes a liver cell a liver cell. Contacts within a domain are therefore dynamic and regulatory rather than structural, and they change with differentiation and with signalling. Two refinements are worth adding. First, conservation of TADs is substantial rather than complete, and boundaries do differ between cell types at a minority of loci, sometimes consequentially. Second, the asymmetry is exactly why the two tasks have different difficulty: predicting domain structure is comparatively tractable because its determinants are sequence-encoded, whereas predicting which enhancer contacts which promoter in a specific cell type requires knowing that cell's trans environment, which sequence alone does not supply.

**Key points:** TAD structure is more conserved because it is set by CTCF with cohesin under loop extrusion, with CTCF positions determined predominantly by sequence motif and orientation, and the genome is identical across cell types so anchors and domains recur, giving a stable scaffold conserved even between species at syntenic loci; enhancer-promoter contacts depend on factor expression, element accessibility and coactivator presence, all of which differ between cell types by design and change with differentiation and signalling, making them dynamic and regulatory; refinements are that TAD conservation is substantial not complete, with consequential boundary differences at a minority of loci, and that the asymmetry explains the difference in task difficulty, since domain determinants are sequence-encoded whereas cell-type-specific contacts require the trans environment.

</details>

**Q4.** How does knowing or predicting enhancer–promoter interactions for wild-type and mutated genomes help in understanding genomic variants?

<details>
<summary>Show answer & key points</summary>

**Answer.** Because it supplies the missing step between a non-coding variant and a phenotype. A variant outside coding sequence has no effect that can be read from the genetic code; its effect, if any, is to change regulation, and the regulatory question is which gene it affects and in which direction. Predicting interactions for the wild-type sequence and again for the mutated sequence, and comparing the two, answers precisely that: it names the gene whose enhancer contact is gained or lost and quantifies the change, converting an uninterpretable coordinate into a mechanistic hypothesis with a named target. Several concrete variant mechanisms become visible only in this framing. A variant in an enhancer may weaken or strengthen transcription factor binding and so modulate contact with its usual target. A variant in a CTCF binding site may remove or create a domain boundary, which rewires the enhancer landscape wholesale: removing a boundary allows an enhancer to reach a gene it was previously insulated from, the mechanism known as enhancer hijacking and a recognised cause of oncogene activation. Structural variants such as deletions, inversions and translocations rearrange the linear order of elements and so require a model that predicts structure from sequence rather than one that looks up contacts in a reference. The comparison also serves as the strongest available validation of such models, since changing the sequence while holding measured inputs fixed and observing that the prediction changes in the direction an experiment confirms, as with the five hundred base pair deletion and the translocation on the C.Origami page, demonstrates that the model is reading sequence rather than transcribing its epigenomic inputs. The caveat is that a predicted change in contact is a hypothesis about expression, not a measurement of it, and expression change should be confirmed independently.

**Key points:** it supplies the step from non-coding variant to phenotype by naming the affected gene and the direction of change, since the genetic code gives nothing for non-coding variants; comparing wild-type and mutant predictions converts a coordinate into a mechanistic hypothesis with a named target; mechanisms made visible include enhancer variants modulating binding and contact, CTCF-site variants removing or creating boundaries and causing enhancer hijacking of oncogenes, and structural variants rearranging element order which demand sequence-based prediction rather than reference lookup; it is also the strongest validation of such models, since changing sequence with inputs fixed and matching an experiment shows the model reads sequence rather than transcribing epigenomic inputs; the caveat is that predicted contact change is a hypothesis about expression needing independent confirmation.

</details>

**Q5.** What receptive field should one use for predicting enhancer–promoter interactions, and why?

<details>
<summary>Show answer & key points</summary>

**Answer.** On the order of one to two megabases. The reasoning is biological: the great majority of enhancer-promoter interactions occur within this range, because they occur within topologically associating domains and typical domain sizes fall in the hundreds of kilobases to roughly a megabase, with the boundary acting as an insulator that makes contacts across it comparatively rare. A window of one to two megabases centred on the pair of interest therefore contains the domain that constrains the interaction together with its boundaries, which is the context that actually determines whether the two elements can meet. Choosing too small a window loses distal interactions outright and, more subtly, loses the boundary elements whose presence is the reason a nearby element does not interact, so the model cannot represent insulation at all. Choosing a much larger window increases computational cost without a commensurate biological return, and for attention-based architectures the cost is quadratic in length, while the additional sequence mostly contributes noise and dilutes the training signal. The concrete design choices in the literature match this reasoning: C.Origami uses a two megabase window explicitly to cover typical domain sizes, TransEPI uses two and a half megabases centred on the pair, and sequence-to-expression models in the same lineage settled at a hundred to two hundred kilobases for expression before later work extended to a megabase. Two refinements belong in a full answer. First, the right figure depends on output resolution as well, since a larger window at a fixed computational budget forces coarser bins, and insulation is a feature of boundaries that coarse bins blur. Second, a minority of genuine interactions are considerably longer-range, so a one to two megabase model has a known and acknowledged blind spot rather than a complete field of view.

**Key points:** one to two megabases, because most enhancer-promoter interactions fall in that range as they occur within TADs of hundreds of kilobases to about a megabase, whose boundaries insulate against contacts across them; the window must contain the constraining domain and its boundaries, since too small a window loses distal interactions and, more subtly, the boundary elements that explain non-interaction, making insulation unrepresentable; much larger windows cost more, quadratically for attention, while adding mostly noise; the literature matches, with C.Origami at 2 Mb for TAD coverage and TransEPI at 2.5 Mb centred on the pair; refinements are the trade-off against output resolution since coarse bins blur boundaries, and the acknowledged blind spot for the minority of genuinely longer-range interactions.

</details>

**Q6.** What information besides DNA sequence helps predict enhancer–promoter interactions, and why?

<details>
<summary>Show answer & key points</summary>

**Answer.** Chromatin accessibility from ATAC-seq or DNase-seq, histone modifications marking active promoters and enhancers, CTCF binding, cohesin subunit occupancy, and measured three-dimensional contact data itself. The reason they help is that they supply the cell-type-specific state that the sequence cannot, since the genome is identical across cell types while the interactions are not. Accessibility indicates which candidate elements are usable at all in this cell; histone marks distinguish active from poised or repressed elements and distinguish enhancers from promoters; CTCF and cohesin occupancy indicate where boundaries and loop anchors actually are, as opposed to where motifs suggest they might be, which matters because only a fraction of CTCF motifs are bound in any given cell; and measured contact data supplies the structural scaffold directly. Supplying these turns an under-determined problem into a better-posed one, and it is why TransEPI uses CTCF, DNase and five histone marks, and why C.Origami's inputs are sequence together with CTCF binding and accessibility. The trade-off must be stated alongside the benefit, because it is the recurring critique on this site. A model given measured state can only be applied to cell types for which that state has been measured, which excludes the unprofiled cell types one most wants predictions for, and it forfeits the claim to have learned the sequence determinants of the state it was handed. Worse, when the supplied input is mechanistically close to the output, as CTCF occupancy is to boundary position, the model may be transcribing its input rather than predicting, which is why such models must be tested with sequence perturbations holding the measured inputs fixed. The honest formulation is that these inputs raise accuracy and narrow applicability at the same time.

**Key points:** accessibility from ATAC-seq or DNase-seq, histone modifications, CTCF binding, cohesin occupancy and measured contact data; they supply cell-type-specific state the identical genome cannot, with accessibility marking usable elements, marks distinguishing active from poised and enhancer from promoter, CTCF and cohesin showing where boundaries actually are since only a fraction of motifs are bound, and contact data giving the scaffold directly; this is why TransEPI uses CTCF, DNase and five marks and C.Origami uses sequence plus CTCF and accessibility; the trade-off is restriction to profiled cell types, excluding those most wanted, loss of the claim to have learned sequence determinants of the supplied state, and the risk of transcribing a mechanistically close input such as CTCF occupancy for boundaries, requiring sequence-perturbation tests with inputs fixed; accuracy rises as applicability narrows.

</details>

**Q7.** Which deep learning architectures suit enhancer–promoter interaction prediction?

<details>
<summary>Show answer & key points</summary>

**Answer.** Convolutional networks for the sequence itself, since the local patterns to be detected are motifs and convolution is the natural operator for them, with dilation used to extend the receptive field across the necessary hundreds of kilobases without a proportional parameter cost, as DeepC does. Recurrent layers, particularly bidirectional long short-term memory, to model the arrangement of detected features along the sequence where order matters, as DeepTACT does in combination with convolution and attention. Transformers for long-range dependence, since attention makes the relationship between two distant positions a single hop and so suits a problem defined by the relationship between two elements that may be a megabase apart; TransEPI places a Transformer encoder over convolutional features and C.Origami does the same before a two-dimensional decoder. Graph neural networks are the natural choice when measured interaction data are available, because the contacts form a graph over genomic regions and the quantity to be predicted is a property of that graph; GraphReg integrates graph structure derived from contact data with sequence features and is the course's example. Two architectural points are worth adding. The output is two-dimensional, being a matrix over pairs of positions, so the decoder is typically a two-dimensional convolutional stack with a large receptive field, which is how both the chromatin and the protein contact-map models are built, and the symmetry and distance structure of that matrix is itself information the architecture can exploit. And the choice should follow the biology rather than fashion, which is the week's own stated principle: convolution for local motifs, recurrence or attention for long-range arrangement, graph methods where a measured graph exists, with reverse-complement equivariance and multi-task output heads as standard refinements.

**Key points:** CNNs for motif detection with dilation to reach hundreds of kilobases, as in DeepC; bidirectional LSTMs for the arrangement of features where order matters, as in DeepTACT with convolution and attention; Transformers for long-range dependence making distant relationships one hop, as in TransEPI and C.Origami; GNNs where measured contacts supply a graph over regions and the target is a graph property, as in GraphReg; the output is a matrix over position pairs so decoders are 2D convolutional stacks with large receptive fields, shared with protein contact-map models, and the matrix's symmetry and distance structure is exploitable; the principle is to choose from the biology, with reverse-complement equivariance and multi-task heads as standard refinements.

</details>

**Q8.** What information does an MSA provide for protein folding?

<details>
<summary>Show answer & key points</summary>

**Answer.** It provides evolutionary constraint, and specifically covariation between positions, which acts as an observable proxy for spatial proximity. A multiple sequence alignment collects homologous sequences of the protein from many organisms and aligns them, and two kinds of signal can then be read from the columns. The first is per-position conservation: a column that varies little across the alignment indicates a position under strong selection, typically because it is structurally or functionally critical. The second, and the one that matters most for structure, is coupling between columns: if two residues are in physical contact in the folded structure, a mutation at one that would disrupt the interaction is tolerated only when accompanied by a compensating mutation at the other, so the two positions change together across evolution. Detecting such covariation therefore identifies pairs of positions likely to be in contact, which is exactly the information a contact map encodes, and it is derived from sequences alone without any structural measurement. This is why RaptorX takes as its pairwise two-dimensional input a representation of coevolutionary information between residue pairs, built from mutual information and pairwise contact potentials derived from the alignment, and why AlphaFold processes the alignment itself as a primary input rather than a summary of it. A complete answer should note the limitation and the asymmetry. Covariation can arise indirectly, since if position A couples to B and B to C then A and C appear coupled without contacting, which is why methods apply global statistical models to disentangle direct from indirect coupling, and the signal weakens badly for proteins with few known homologues, which is where structure prediction remains hardest. The asymmetry is that chromatin folding has no comparable evidence channel, which is a principal reason protein structure prediction reached near-experimental accuracy while three-dimensional genome prediction has not.

**Key points:** evolutionary constraint, chiefly covariation between positions as an observable proxy for spatial proximity; per-position conservation marks structurally or functionally critical residues, while coupling between columns arises because a disruptive mutation at a contacting residue is tolerated only with a compensating one at its partner, so contacting pairs covary; this identifies likely contacts from sequence alone without structural measurement, hence RaptorX's pairwise input from mutual information and contact potentials, and AlphaFold's use of the alignment itself; limitations are indirect coupling through chains of contacts, requiring global models to separate direct from indirect, and signal loss for proteins with few homologues; the asymmetry is that chromatin has no comparable channel, a principal reason protein prediction reached near-experimental accuracy and 3D genome prediction has not.

</details>

**Q9.** What is a contact map for protein folding?

<details>
<summary>Show answer & key points</summary>

**Answer.** It is a matrix representation of which pairs of residues in a protein are spatially close in the folded structure, indexed by residue position along the chain in both dimensions, with each entry stating whether, or with what probability, that pair is in contact. The conventional definition of contact is that the beta carbon atoms of the two residues lie within eight angstroms of one another, an angstrom being ten to the minus ten metres, a unit used for bond lengths and interatomic distances. The map is symmetric by construction, carries a trivially predictable band along the diagonal from residues adjacent in the chain, and is extremely sparse away from it, with fewer than two per cent of residue pairs in contact, which makes contact prediction a severely imbalanced problem and is why it is evaluated by precision among the top L predicted contacts for a protein of length L rather than by overall accuracy. Its role is as a simplified and interpretable abstraction of the three-dimensional conformation: it discards absolute coordinates and orientation while retaining the topology, and because it is invariant to rotation and translation it is a far easier prediction target than coordinates. Older pipelines such as RaptorX exploited this by predicting the map with a convolutional network and then handing it to structure-determination software, the Crystallography and NMR System, to produce coordinates satisfying the predicted constraints. Modern methods such as AlphaFold predict atomic coordinates directly and bypass the intermediate, which removes the information lost in thresholding distances into binary contacts. The concept is worth holding onto beyond proteins because it is the same object the chromatin half of the week predicts, with genomic bins in place of residues and ligation frequency in place of atomic distance, which is why the two halves share an architecture of a one-dimensional encoder feeding a two-dimensional output head.

**Key points:** a symmetric matrix over residue pairs stating whether each pair is spatially close, conventionally Cβ atoms within 8 Å, an angstrom being 10⁻¹⁰ m; a trivially predictable diagonal band from chain-adjacent residues and extreme sparsity elsewhere, under 2 % of pairs, making it severely imbalanced and evaluated by precision among the top L contacts rather than accuracy; it abstracts the conformation by discarding coordinates and orientation while keeping topology, and is rotation- and translation-invariant so far easier to predict than coordinates; RaptorX predicted it with a CNN and passed it to CNS for coordinates, while AlphaFold predicts coordinates directly and avoids the information lost in thresholding; it is the same object as the chromatin contact map with bins for residues and ligation frequency for distance, which is why both halves share a 1D-encoder, 2D-head architecture.

</details>
