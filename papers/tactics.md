# TACTiCS: Matching Cell Types Across Species with Protein Language Models

**Paper:** Biharie, K., Michielsen, L., Reinders, M. J. T. & Mahfouz, A. "Cell type matching across species using protein embeddings and transfer learning." *Bioinformatics* 39 (Suppl. 1), i404–i412 (2023), ISMB 2023. [doi:10.1093/bioinformatics/btad248](https://doi.org/10.1093/bioinformatics/btad248)

**Recent (2025–26):** [TranscriptFormer](papers/transcriptformer.md) — the same orthologue problem at 1.5 billion years.

**Code:** [github.com/kbiharie/TACTiCS](https://github.com/kbiharie/TACTiCS) · **Data / models:** [Zenodo 7582460](https://doi.org/10.5281/zenodo.7582460)

> **TL;DR.** To tell which mouse or marmoset neuron type corresponds to which human type, you first need to know which genes correspond. TACTiCS (**T**ransfer and **A**lign **C**ell **T**ypes **i**n **C**ross-**S**pecies) matches genes by comparing **ProtBERT embeddings of their protein sequences**, instead of BLAST one-to-one orthologs. It maps both species' scRNA-seq into a shared gene space and trains a neural classifier per species on a shared embedding. Each classifier then labels the *other* species' cells, and the two directions are combined into a cell-type match matrix. On primary motor cortex data from human, mouse and marmoset, it matched cell types better than Seurat and SAMap, especially at fine resolution.

**Legend:** 📥 **In / 📤 Out** (shapes) · 🧮 **Computation** · ⚖️ **Trade-off**

---

> **🧭 EXAM USE.** TACTiCS is the **cross-species transfer** paper. Three examinable mechanics: replacing BLAST orthologs with **ProtBERT protein-embedding gene matching**, the **shared-encoder / per-species-head** architecture with its kNN alignment loss, and the **bidirectional confusion-matrix averaging** that produces the match matrix. The headline ablation is that swapping ProtBERT for BLAST drops human–mouse fine ADS from 0.856 to 0.509.

---

## Part 0: The paper section by section

| Paper section | What it does | Where it is covered below |
|---|---|---|
| **Abstract** | States the problem (cross-species cell-type matching needs cross-species gene matching), the proposal (protein language-model embeddings instead of one-to-one orthologs), and the result (better matching than Seurat and SAMap on human/mouse/marmoset motor cortex, especially at fine resolution) | §1 |
| **1 Introduction** | Motivates translation from model organisms to humans; identifies the two obstacles, gene-space mismatch and species effects; reviews the existing options (one-to-one orthologs, many-to-many BLAST graphs) and their costs | §1 |
| **2.1 Methods — gene matching** | ProtBERT embeddings, mean pooling, cosine distance, the 0.005 threshold, top-5 partners, HVG filter, edge weighting | §3 |
| **2.2 Methods — shared feature space** | Normalisation, z-scoring, union gene space, weighted imputation of the other species' genes | §4 |
| **2.3 Methods — model and training** | Shared encoder, per-species softmax heads, weighted cross-entropy with label smoothing, kNN alignment loss, L2, optimiser and schedule | §5 |
| **2.4 Methods — matching** | Bidirectional transfer, confusion matrices, averaging into the match matrix | §6 |
| **2.5 Methods — evaluation** | Datasets, label resolutions, ADS and recall definitions, baselines | §7 |
| **3.1 Results — gene matching quality** | ProtBERT top-1 matches agree with BLAST for ~94% of human genes having a one-to-one ortholog, so the gain comes from the remaining, harder genes | §7, "Key results" |
| **3.2 Results — subclass matching** | Near-saturation at coarse resolution for all three species pairs (ADS ≈ 0.98–0.99, recall 1.000); coarse labels do not discriminate between methods | §7 |
| **3.3 Results — cross-species cluster matching** | The fine level is where methods separate: TACTiCS 0.856/0.956 on human–mouse against Seurat's recall of 0.400; mouse–marmoset is hardest, tracking evolutionary distance | §7 |
| **3.4 Results — comparison with SAMap** | On 50k-cell subsets (SAMap's runtime forces subsetting), TACTiCS wins at fine resolution for all three pairs | §7 |
| **3.5 Results — gene-matching ablation** | Replacing ProtBERT with BLAST many-to-many collapses human–mouse fine ADS from 0.856 to 0.509, which is the paper's central causal claim about where the benefit comes from | §7 |
| **4 Discussion** | Positions protein language models as a general route to cross-species feature mapping; acknowledges coding-genes-only coverage, the single tissue, and the absence of a rejection option for species-specific types | §8 |

**How to read the Results as an argument.** The three results sections are not a list of wins but a chain: coarse-resolution matching is saturated, so nothing can be concluded there; the fine resolution is where methods differ, and TACTiCS leads; and the ablation shows that the lead is attributable to the gene-matching step rather than to the classifier, since holding the architecture fixed and substituting BLAST matches destroys most of the advantage. The 94% agreement figure completes the argument by locating *where* the gain lives — not in the easy one-to-one genes, where ProtBERT and BLAST agree, but in the duplicated and diverged families that one-to-one matching discards.

---

## Part 1: The Guide

### 1. Why cross-species cell-type matching is hard

Drugs and circuits are studied in mice and marmosets, but results must translate to humans. Translating them requires knowing **which cell type in species A corresponds to which in species B**. Two obstacles:

1. **Gene matching.** Expression vectors live in different gene spaces. The usual fix keeps only **one-to-one orthologs** (via BLAST/Ensembl). This throws away genes with complex histories (duplications → one-to-many or many-to-many), which may be exactly the genes that specialise cell types.
2. **Species effects.** Even matched genes shift in expression level across species, so naïve integration mixes poorly.

⚖️ **Model-choice annotation: how to match genes**

| Approach | How | Pros | Cons |
|---|---|---|---|
| One-to-one orthologs (Seurat-style) | Reciprocal-best BLAST hits | Simple, conservative | Discards paralog families; loses many genes |
| Many-to-many BLAST (SAMap) | Bitscore graph over all hits, iteratively refined | Keeps paralogs | Slow; sequence similarity ≠ functional similarity |
| **Protein LM embeddings (TACTiCS)** | Cosine distance between ProtBERT protein embeddings, top-*k* matches | Captures *functional* similarity learned from millions of proteins; allows many-to-many | Coding genes only; needs a protein sequence per gene; embedding geometry needs a very tight threshold |

---

### 2. Pipeline overview (4 steps)

```
Species A scRNA-seq (cells × genes_A)      Species B scRNA-seq (cells × genes_B)
          │                                            │
   [1] Gene matching: ProtBERT embeddings → cosine distance → bipartite gene graph W
          │                                            │
   [2] Shared feature space: union of genes; impute the other species' genes via W
          │                                            │
   [3] Shared encoder (2 linear layers, ReLU) → 32-d cell embedding
       + species-specific softmax classifier, trained within each species
          │                                            │
   [4] Transfer: classifier_A labels B's cells, classifier_B labels A's cells
       → two confusion matrices → averaged → cell-type match matrix
```

---

### 3. Step 1: Gene matching with ProtBERT

📥 Protein sequences per gene (human/mouse: Swiss-Prot; marmoset: UniProt). Sequences >2,500 amino acids are truncated (<2% of sequences).
📤 Bipartite graph $W \in \mathbb{R}^{G_A \times G_B}$ of weighted gene–gene edges.

🧮 **Computation**

1. ProtBERT gives a 1,024-d vector per residue. **Mean-pool** over residues to get one vector $e_g\in\mathbb{R}^{1024}$ per protein.
2. For every cross-species pair, compute the cosine distance:
$$
d(g,g') = 1 - \frac{e_g \cdot e_{g'}}{\lVert e_g\rVert\,\lVert e_{g'}\rVert}
$$
3. Keep pairs with $d \le 0.005$ (that is, cosine similarity ≥ 0.995), and at most the **5 nearest** partners per gene.
4. Restrict to the 2,000 highly variable genes (HVGs) per species. Keep an edge only if at least one endpoint is an HVG.
5. Edge weight: a similarity score derived from the distance relative to the threshold (closer → larger weight). Non-matches get 0.

⚖️ **Why such a tight threshold?** Mean-pooled protein-LM embeddings are highly **anisotropic**: almost all proteins point in a similar direction, so raw cosine similarities are all close to 1. A threshold like 0.9 would connect nearly everything. The trade-off: a strict threshold plus top-5 gives sparse, specific matches but can miss divergent true orthologs. Mean pooling also discards domain order (two multi-domain proteins with the same domains in different arrangements look alike).

⚖️ **Coverage cost.** For human–mouse, 17,435 human and 14,033 mouse proteins were retrieved. Roughly half of each species' genes had no usable protein sequence and were dropped. That includes all non-coding genes (lncRNAs), some of which are cell-type markers.

---

### 4. Step 2: Shared feature space

📥 Raw count matrices $X_A\in\mathbb{N}^{n_A\times G_A}$, $X_B\in\mathbb{N}^{n_B\times G_B}$
📤 $\tilde X_A\in\mathbb{R}^{n_A\times (G_A+G_B)}$, $\tilde X_B\in\mathbb{R}^{n_B\times (G_A+G_B)}$

🧮 **Computation**

1. Normalise each cell to a fixed library size, log-transform, then z-score each gene.
2. Feature space = union of both gene sets. A cell keeps its own species' genes. Each **other-species** gene $g'$ is imputed as a weighted average of its matched genes:
$$
\tilde x_{c,g'} = \frac{\sum_{g} W_{g,g'}\, x_{c,g}}{\sum_{g} W_{g,g'}}
$$

*Worked example (illustrative).* Mouse gene $g'$ matches human genes $h_1$ (weight 0.8) and $h_2$ (weight 0.2). A human cell has z-scores $x_{h_1}=2.0$ and $x_{h_2}=-1.0$:
$$
\tilde x_{g'} = \frac{0.8\cdot2.0 + 0.2\cdot(-1.0)}{0.8+0.2} = 1.4
$$

⚖️ **Trade-offs.** Many-to-many imputation keeps paralog information, but it **smooths** over paralogs that have diverged in function (subfunctionalisation): the weighted average assumes they are interchangeable. Z-scoring per gene within each species removes global species-level shifts in expression level. It also removes real biological differences in absolute expression.

---

### 5. Step 3: Embedding + within-species classifiers

📥 $\tilde X_A, \tilde X_B$ (cells × union genes), cell-type labels $y_A, y_B$
📤 32-d cell embeddings $z$; per-species class probabilities

🧮 **Architecture**

- **Shared encoder** (weights shared across species): Linear → ReLU (64-d) → Linear → 32-d embedding $z$.
- **Species-specific heads:** one Linear + softmax per species, outputting only that species' cell types.

🧮 **Loss** (per species, summed)

$$
\mathcal{L} = \underbrace{\mathcal{L}_{\text{CE}}^{\text{weighted, smoothed}}}_{\text{classify}} + \underbrace{\mathcal{L}_{\text{align}}}_{\text{mix species}} + \underbrace{\gamma\lVert\theta\rVert_2^2}_{\text{regularise}}
$$

- **Weighted cross-entropy with label smoothing** ($\varepsilon=0.1$): soft targets $(1-\varepsilon)$ on the true class, with $\varepsilon$ spread over the others. Per-class weights are updated each epoch from class accuracy (range 1–10, $\alpha=9$), so poorly classified types get more weight.
- **Alignment loss:** MSE between each cell's shared features and the mean features of its **20 nearest cross-species neighbours**, which pulls corresponding populations together.
- **L2 regularisation**, $\gamma = 0.01$.
- Training: 200 epochs, Adam (lr $10^{-3}$), batches of 5,000 cells per species sampled to balance cell types. About 30 minutes.

⚖️ **Design trade-offs**

| Choice | Buys | Costs |
|---|---|---|
| Small MLP (64→32) | Fast, little overfitting, interpretable bottleneck | Limited capacity for subtle types |
| Shared encoder, separate heads | Common embedding enables transfer; each species keeps its own label set | No head knows the other species' types, so there's no explicit "unknown" output |
| Label smoothing | Softer, better-calibrated probabilities, useful when reading confusion fractions | Slightly lower confidence on true matches |
| Accuracy-based class weights | Rare types are not ignored | Can chase label noise in hard-to-separate types |
| kNN alignment loss | Encourages cross-species mixing | Wrong neighbours early in training can reinforce false matches; mixing remained imperfect |
| Balanced sampling | Rare and abundant types contribute equally | Abundant types are under-sampled |

---

### 6. Step 4: Transfer and cell-type matching

📥 Trained classifiers; cells of both species
📤 Combined match matrix $M \in [0,1]^{K_A\times K_B}$

🧮 **Computation**

1. Classifier$_A$ predicts an A-label for every B cell (argmax). Classifier$_B$ predicts a B-label for every A cell.
2. For direction B→A: $M^{B\to A}_{a,b}$ = fraction of B cells of type $b$ assigned A-type $a$ (normalised per true type). Similarly for $M^{A\to B}$.
3. Combine: $M = \tfrac12\left(M^{A\to B} + M^{B\to A}\right)$ (aligned so rows = A types, columns = B types).
4. High values for *both* directions indicate a **reciprocal match**.

*Worked example (illustrative).* Human Pvalb vs mouse Pvalb: 90% of mouse Pvalb cells are labelled human Pvalb, and 80% of human Pvalb cells are labelled mouse Pvalb. Then
$$
M_{\text{Pvalb},\text{Pvalb}} = \tfrac12(0.80+0.90) = 0.85
$$

⚖️ **Why average both directions?** One direction can be fooled. A broad A-type can "absorb" many B-types (high in one direction), but the reverse direction exposes that the mapping is not one-to-one. The limitation: every cell is *forced* into some class (argmax, no rejection), so species-specific types get spread over look-alikes rather than flagged.

---

### 7. Data and evaluation

**Data:** Bakken *et al.* (2021) primary motor cortex (MOp) single-nucleus RNA-seq. About 76k human, 159k mouse and 69k marmoset nuclei. Two label resolutions:

- **Subclass (coarse):** 20 human / 23 mouse / 22 marmoset types. Mouse Meis2, Peri and SMC are species-specific.
- **Cross-species cluster (fine):** 45 cell types shared by all species. Species-specific cells are labelled "NA".

**Metrics**

| Metric | 🧮 Computation | ⚖️ Strength | ⚠️ Misleads when |
|---|---|---|---|
| **ADS (average diagonal score)** | $\text{ADS} = \frac{1}{K}\sum_{k=1}^{K} M_{k,k}$ over the $K$ ground-truth corresponding pairs (species-specific types excluded) | Graded: rewards *how much* mass falls on the right match | Ignores off-diagonal confusion (a high diagonal can coexist with a large wrong entry); excluding species-specific types hides failures to detect them |
| **Recall** | Fraction of true pairs whose $M_{k,k}$ is the **maximum in both its row and its column** | Strict: tests reciprocal best-match, like a decision | Binary: 0.51 vs 0.49 flips it; ignores margin; unstable with few types (1 type = 1/45 ≈ 2.2%) |

*Worked example (illustrative).* 3 corresponding pairs with diagonal entries 0.9, 0.6, 0.4, where the 0.4 entry is beaten by a 0.5 elsewhere in its row. Then ADS = $(0.9+0.6+0.4)/3 = 0.633$, and Recall = 2/3 = 0.667.

⚖️ **What these metrics do *not* measure:** calibration of match scores; whether species-specific types are detected; how well cells mix in the embedding. Ground truth itself came from the original consortium analysis, which used one-to-one BLAST orthologs. That may *favour* BLAST-based methods, so TACTiCS's wins are, if anything, conservative.

**Baselines:** Seurat v4 (CCA integration + label transfer, BLAST one-to-one, run with each species as reference); SAMap (iterative BLAST many-to-many, run on 50k-cell subsets because of runtime); and TACTiCS with BLAST gene matching (ablation).

**Key results (full data)**

| Pair | Subclass ADS / Recall | Cross-species ADS / Recall |
|---|---|---|
| Human–mouse | 0.991 / 1.000 | 0.856 / 0.956 |
| Human–marmoset | 0.981 / 1.000 | 0.920 / 0.956 |
| Mouse–marmoset | 0.990 / 1.000 | 0.735 / 0.733 |

- Seurat (human–mouse) recall: 0.850 (subclass), 0.400 (cross-species).
- On 50k subsets, TACTiCS beat SAMap at cross-species resolution for all three pairs (human–mouse: 0.780/0.822 vs 0.635/0.733 ADS/recall).
- **Ablation:** with BLAST many-to-many matches instead of ProtBERT, human–mouse cross-species ADS dropped from 0.856 to **0.509**. The ProtBERT and BLAST top-1 matches agree for about 94% of human genes with a one-to-one BLAST ortholog, so the gain comes from the *harder* genes.
- Subclass resolution is nearly saturated. The fine level is where methods differ.

⚠️ **The mouse–marmoset puzzle.** Human–marmoset (both primates) is easiest. Mouse–marmoset, the most distant pair here, is hardest. The pattern matches evolutionary distance.

---

### 8. Limitations, and how to fix them

| Limitation | Concrete improvement |
|---|---|
| One tissue (MOp), three closely related mammals | Benchmark across tissues and larger distances (zebrafish, chicken, *Drosophila*) |
| No rejection option: species-specific types are forced into a class | Add an "unknown" class, open-set thresholds on softmax/energy, or reconstruction-error flags; evaluate detection with AUROC on species-specific types |
| Scores depend on which types are present; not a similarity measure | Calibrate scores; report uncertainty via bootstraps over cells and seeds; compare to a permutation null |
| Coding genes only; about half of genes dropped | Add nucleotide/genomic LMs for non-coding genes; combine embedding and synteny/ortholog evidence |
| Mean-pooled ProtBERT; fixed threshold | Newer PLMs (ESM-2), attention pooling, threshold tuned per species pair, whitening to fix anisotropy |
| Imperfect cross-species mixing | Stronger alignment (adversarial species discriminator, optimal transport), evaluated with mixing metrics (iLISI, kBET) |
| No hyperparameter tuning; SAMap only on subsets | Nested CV for hyperparameters; identical subsets and compute budget for all baselines |
| Ground truth derived from BLAST one-to-one analyses | Independent ground truth: Patch-seq morphology/electrophysiology, spatial position, conserved marker panels |

**Connection to AlphaGenome:** both rely on *pretrained biological representations* (TACTiCS: protein LMs; AlphaGenome: a seq2func trunk), and both are evaluated with metrics that can hide failure modes (ADS vs recall here; AUROC vs AUPRC there).

---

## Part 2: Cheat Sheet

| Item | Value / formula |
|---|---|
| Task | Match cell types between two species from scRNA-seq |
| Gene embedding | ProtBERT, 1,024-d per residue → mean-pooled per protein |
| Gene match | Cosine distance $d\le0.005$, top-5 partners, HVG filter (2,000) → bipartite graph $W$ |
| Imputation | $\tilde x_{c,g'} = \sum_g W_{gg'}x_{cg} / \sum_g W_{gg'}$ |
| Network | Shared encoder 64 → 32 (ReLU) + per-species Linear + softmax |
| Loss | Weighted CE (label smoothing 0.1; class weights 1–10) + kNN alignment MSE (20 NN) + L2 (0.01) |
| Training | 200 epochs, Adam 1e-3, 5,000-cell balanced batches, about 30 min |
| Matching | Both classifiers label the other species → average the two confusion matrices |
| ADS | Mean diagonal of combined matrix over true pairs |
| Recall | Fraction of true pairs that are row-max **and** column-max |
| Data | Bakken 2021 MOp: about 76k human, 159k mouse, 69k marmoset; 45 fine types; about 20–23 subclasses |
| Results | Human–mouse fine ADS 0.856 / recall 0.956; Seurat recall 0.400; BLAST ablation ADS 0.509 |
| Limits | No rejection; coding genes only; one tissue; ground truth from BLAST-based analyses |

---

## Part 3: Practice Exam (20 points)

*Suggested time: 50 minutes.*

### Question 1: Motivation and gene matching (4 points)

(a) Why is using only one-to-one orthologs problematic for cell-type matching? **(1 pt)**
(b) Describe how TACTiCS turns a protein sequence into a gene match. Include the dimensions and the threshold. **(2 pts)**
(c) The threshold is cosine distance ≤ 0.005. Explain why such an extreme value is needed. **(1 pt)**

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** **(a)** Restricting the analysis to one-to-one orthologs discards every gene whose evolutionary history involved duplication, because such genes have one-to-many or many-to-many relationships between species and are therefore excluded. These are often exactly the genes whose divergence underlies the functional specialisation of cell types, so the remaining gene set is biased towards conserved housekeeping functions and loses much of the information needed to distinguish closely related cell types.

**(b)** ProtBERT embeds each residue in 1,024-d. Mean-pooling gives one 1,024-d vector per protein. Cosine distance is computed for every cross-species pair. Pairs with $d\le0.005$ are kept, with at most the 5 nearest per gene, restricted so at least one gene is among the 2,000 HVGs. The result is a weighted bipartite graph.

**(c)** Mean-pooled PLM embeddings are anisotropic (all similar in direction), so almost all cosine similarities are near 1. Only a tiny distance separates functionally related from unrelated proteins.

**Grading:** (a) 1.0 for the duplication/paralog argument. (b) 0.5 each: per-residue → mean pool; 1,024-d; cosine with threshold; top-5 / HVG filter. (c) 1.0 for anisotropy or crowding near similarity 1; 0.5 for "to keep only very close matches" without a reason.

</details>

### Question 2: Shared feature space computation (3 points)

A marmoset gene $m$ matches human genes $h_1, h_2, h_3$ with weights 0.5, 0.3 and 0.2. A human cell has z-scores 1.0, 3.0 and −2.0 for these genes.

(a) Compute the imputed value of $m$ for this cell. **(1.5 pts)**
(b) Give one biological situation where this imputation is misleading. **(1 pt)**
(c) Why z-score each gene within species before combining? **(0.5 pts)**

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** **(a)** $\dfrac{0.5(1.0)+0.3(3.0)+0.2(-2.0)}{0.5+0.3+0.2} = \dfrac{0.5+0.9-0.4}{1.0} = 1.0$

**(b)** Paralogs that sub- or neofunctionalised: $h_2$ may be expressed in a different cell type than $m$'s true counterpart, so averaging mixes unrelated signals. Another case: a gene lost or pseudogenised in one lineage.

**(c)** It removes species-level differences in absolute expression and sequencing depth, so features are on comparable scales.

**Grading:** (a) 1.0 correct setup, 0.5 correct value. (b) 1.0 for a valid scenario. (c) 0.5.

</details>

### Question 3: Model and loss design (4 points)

(a) Draw or describe the network. Which parts are shared and which are species-specific, and why? **(1.5 pts)**
(b) Explain the purpose of each of: label smoothing, accuracy-based class weights, and the kNN alignment loss. **(1.5 pts)**
(c) Give one failure mode of the alignment loss. **(1 pt)**

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** **(a)** The network consists of a shared encoder, made of a linear layer with a ReLU activation producing a 64-dimensional representation followed by a second linear layer producing a 32-dimensional cell embedding, and of one classification head per species, each a linear layer with a softmax over that species' own cell types. The encoder is shared so that both species are mapped into a common embedding space, which is what makes it possible to apply a classifier trained on one species to the cells of the other. The heads are species-specific because the two datasets have different label sets, and a single head could not output the types of both species.

**(b)** Label smoothing replaces the hard one-hot target with a distribution that puts a small amount of probability on the other classes, which prevents the classifier from becoming overconfident; this matters here because the matching step reads the fractions of cells assigned to each type rather than only the top prediction. The accuracy-based class weights are recomputed each epoch so that cell types which are currently classified poorly, typically the rare ones, contribute more to the loss and are not ignored. The alignment loss is a mean squared error between each cell's features and the average features of its twenty nearest cross-species neighbours, which pulls corresponding populations from the two species towards each other and so improves the transfer of labels between them.

**(c)** Nearest neighbours are computed in an imperfect space. Early wrong neighbours (for example for species-specific types) can pull non-corresponding types together and reinforce false matches. It can also over-mix, erasing real species differences.

**Grading:** (a) 0.75 structure, 0.75 rationale. (b) 0.5 each. (c) 1.0.

</details>

### Question 4: Matching and metrics (5 points)

Directional assignment fractions for three human types (rows) and three mouse types (columns), all true pairs on the diagonal:

| | M1 | M2 | M3 |
|---|---|---|---|
| **$M^{\text{mouse}\to\text{human}}$: H1** | 0.9 | 0.1 | 0.0 |
| **H2** | 0.1 | 0.5 | 0.6 |
| **H3** | 0.0 | 0.4 | 0.4 |

| | M1 | M2 | M3 |
|---|---|---|---|
| **$M^{\text{human}\to\text{mouse}}$: H1** | 0.8 | 0.2 | 0.0 |
| **H2** | 0.0 | 0.7 | 0.2 |
| **H3** | 0.2 | 0.1 | 0.6 |

(a) Compute the combined matrix $M$. **(1.5 pts)**
(b) Compute ADS and Recall. **(2 pts)**
(c) Explain why the two metrics disagree, and which you would trust for deciding matches. **(1.5 pts)**

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** **(a)** Element-wise average:

| | M1 | M2 | M3 |
|---|---|---|---|
| H1 | 0.85 | 0.15 | 0.00 |
| H2 | 0.05 | 0.60 | 0.40 |
| H3 | 0.10 | 0.25 | 0.50 |

**(b)** ADS = $(0.85+0.60+0.50)/3 = 0.65$.
Recall: H1–M1 0.85 is max of row (yes) and column (yes) ✓. H2–M2 0.60: row max yes; column M2 max is 0.60 vs 0.15/0.25, yes ✓. H3–M3 0.50: row max is 0.50 vs 0.10/0.25, yes; column M3 has 0.50 vs 0.40, yes ✓. **Recall = 3/3 = 1.0.**

**(c)** Recall only checks that the right entry is the reciprocal maximum, so H3–M3 counts despite a weak margin (0.50 vs 0.40 for H2–M3). ADS shows that substantial mass is off-diagonal (for example H2 cells drift to M3). For *deciding* matches, Recall's reciprocal-best rule is the decision criterion, but you should also look at margins and ADS, or add a margin/confidence threshold, before trusting weak matches like H3–M3.

**Grading:** (a) 1.5 (−0.25 per wrong cell, minimum 0). (b) 1.0 ADS, 1.0 Recall (with justification). (c) 0.75 explanation of the disagreement, 0.75 reasoned recommendation.

</details>

### Question 5: Evaluation critique and improvements (4 points)

(a) The ground-truth labels came from analyses that used one-to-one BLAST orthologs. How could this bias the comparison? **(1 pt)**
(b) TACTiCS has no rejection option. Propose a method to detect species-specific cell types, and a metric to evaluate it. **(1.5 pts)**
(c) SAMap was run on 50k-cell subsets while TACTiCS also used full data. How should a fair comparison be designed? **(1.5 pts)**

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** **(a)** Labels and correspondences were defined in a feature space built from BLAST one-to-one genes, so methods using the same genes (Seurat, the BLAST ablation) are favoured. TACTiCS's advantage is likely *underestimated*, while circularity could inflate BLAST-based baselines.

**(b)** Examples: a confidence threshold on max softmax or an energy score, marking low-confidence cells "unknown"; an extra "other" class trained with outlier exposure; reconstruction error from an autoencoder; reciprocal-match margin below a threshold. Evaluate by treating species-specific cells (mouse Meis2, Peri, SMC; "NA" cells) as positives and reporting AUROC/AUPRC for detection, plus accuracy on shared types at a fixed rejection rate.

**(c)** Run all methods on identical subsets (several random seeds), with equal preprocessing (same HVGs and normalisation) and matched compute budgets. Tune hyperparameters fairly for each (or use defaults for all). Report mean ± SD across seeds with paired tests, and evaluate on the same label resolution.

**Grading:** (a) 1.0 for identifying circularity and its direction. (b) 0.75 method, 0.75 metric with positives defined. (c) 0.5 each for any three valid fairness controls (cap 1.5).

</details>

### Question 6: ProtBERT versus BLAST (3 points)

(a) ProtBERT and BLAST top-1 matches agree for about 94% of human genes that have a one-to-one BLAST ortholog, yet replacing ProtBERT with BLAST many-to-many matches drops cross-species ADS from 0.856 to 0.509. Reconcile these two facts. **(2 pts)**
(b) What does this imply about where the method's benefit comes from? **(1 pt)**

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** **(a)** The 94% agreement is measured only on the subset of genes that already have a clean one-to-one BLAST ortholog, which are the easy cases where sequence similarity is unambiguous, so agreement there says nothing about the hard cases. The performance collapse occurs when BLAST is used in its many-to-many mode across all genes, where a single gene matches many partners on the basis of raw sequence similarity, including paralogues that have diverged in function; those spurious edges then propagate into the imputation step, so a cell's value for a cross-species gene becomes a weighted average over functionally unrelated genes and the shared feature space is corrupted. The two facts are therefore consistent: the methods agree where the problem is easy and diverge sharply where it is hard, and it is the hard cases that determine performance at fine cell-type resolution.

**(b)** The benefit comes specifically from resolving genes with complex evolutionary histories rather than from better handling of straightforward orthologues, which is exactly the subset that the one-to-one filter used by competing methods discards and that matters most for distinguishing closely related cell types.

**Grading**

- (a) 1.0: the 94% is conditioned on easy one-to-one cases. 0.5: many-to-many BLAST adds functionally divergent paralogue edges. 0.5: corrupted edges propagate through imputation into the feature space.
- (b) 1.0: benefit is in the hard, duplicated gene families, which is where fine cell-type resolution lives.

</details>

### Question 7: Reading the results table (3 points)

Cross-species ADS is 0.920 for human–marmoset, 0.856 for human–mouse and 0.735 for mouse–marmoset.

(a) Explain the ordering. **(1.5 pts)**
(b) Why is this ordering reassuring rather than a problem? **(1.5 pts)**

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** **(a)** The ordering tracks evolutionary distance. Human and marmoset are both primates and therefore have the most similar protein sequences and the most similar cell-type programmes, so both the gene matching and the transfer of labels are easiest. Human and mouse are separated by a much greater distance, so more genes lack clean counterparts and cell-type programmes have diverged further. Mouse and marmoset are the most distant pair among those compared, and in addition neither is the reference species around which the annotation was originally built, so performance is lowest there.

**(b)** It is reassuring because it is the pattern a method that genuinely exploits sequence and expression homology must produce: if performance were unrelated to evolutionary distance one would suspect that the scores were being driven by something other than cross-species correspondence, such as dataset size or label granularity. A monotone relationship with divergence is therefore evidence that the method is measuring what it claims to measure, while also honestly bounding its applicability to more distant comparisons.

**Grading**

- (a) 1.0: ordering follows evolutionary distance, with the primate pair easiest. 0.5: mouse–marmoset is the most distant and neither is the annotation reference.
- (b) 1.0: the expected pattern for a homology-based method, so its absence would be suspicious. 0.5: it bounds applicability to distant species.

</details>

### Question 8: The rejection problem (3 points)

(a) Mouse Meis2, Peri and SMC are species-specific subclasses. Explain precisely what happens to those cells and why ADS excludes them. **(1.5 pts)**
(b) Propose a concrete modification that would let the method flag them, and the metric you would use. **(1.5 pts)**

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** **(a)** Every classifier ends in a softmax over the other species' cell types and the transferred label is the arg max, so a cell has no option but to be assigned to some existing type; cells of a species-specific subclass are therefore distributed across whichever types they most resemble rather than being identified as unmatched. The average diagonal score excludes them because there is no corresponding pair on the diagonal to score: by construction they have no counterpart in the other species, so including them would penalise the method for a correspondence that does not exist, and the authors note that low scores can only suggest species specificity rather than detect it.

**(b)** I would add an explicit rejection mechanism, for example a confidence threshold on the maximum softmax probability or an energy score computed from the logits, below which a cell is labelled unknown, or an additional reject class trained with outlier exposure using held-out cell types. Evaluation should then treat the known species-specific cells and the cells labelled NA as positives for a detection task and report the area under the precision-recall curve for identifying them, together with the accuracy retained on shared cell types at a fixed rejection rate, so that the cost of rejection in terms of lost correct assignments is explicit.

**Grading**

- (a) 0.75: arg max over the other species' types forces an assignment, so cells spread over look-alikes. 0.75: ADS has no diagonal entry for them, and low scores only suggest specificity.
- (b) 0.75: concrete rejection mechanism. 0.75: detection metric with positives defined, plus accuracy at a fixed rejection rate.

</details>

### Question 9: Circular ground truth (3 points)

The ground-truth cross-species labels were produced by analyses that used BLAST one-to-one orthologues.

(a) In which direction does this bias the comparison, and why? **(1.5 pts)**
(b) Propose two sources of ground truth that are independent of gene matching. **(1.5 pts)**

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** **(a)** The correspondences that the evaluation treats as true were themselves derived in a feature space built from one-to-one BLAST orthologues, so methods that use the same gene set, namely Seurat and the BLAST ablation of TACTiCS, are being scored against labels defined in their own representation, which flatters them. The bias therefore runs against TACTiCS: its ProtBERT matching contributes information about genes that the ground-truth procedure never used, and any correspondence it finds that disagrees with the BLAST-derived labels is counted as an error even if it is biologically correct, so the reported advantage is if anything an underestimate.

**(b)** Independent ground truth can come from modalities that do not involve cross-species gene matching at all. Patch-seq links transcriptomic identity to morphology and electrophysiology in the same cell, so corresponding types across species can be identified by their intrinsic physiological and morphological properties; spatial transcriptomics or in situ hybridisation gives the laminar and anatomical position of each type within cortex, which is conserved and independent of which genes were matched; a third option is a curated panel of conserved marker proteins assessed by immunohistochemistry. Agreement with any of these provides a test that cannot be satisfied simply by reproducing the BLAST-based analysis.

**Grading**

- (a) 0.75: labels defined in the BLAST one-to-one space, so BLAST-based methods are scored in their own representation. 0.75: bias runs against TACTiCS, whose advantage is underestimated.
- (b) 0.75 each for two genuinely independent sources, for example Patch-seq morphology and electrophysiology, spatial or laminar position, or conserved marker protein panels.

</details>

**Total: 4 + 3 + 4 + 5 + 4 + 3 + 3 + 3 + 3 = 32 points**

---

## Sources

- Biharie *et al.*, *Bioinformatics* 39(S1): i404–i412 (2023): [doi:10.1093/bioinformatics/btad248](https://doi.org/10.1093/bioinformatics/btad248) · [PMC full text](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC10311290/)
- Code: [kbiharie/TACTiCS](https://github.com/kbiharie/TACTiCS)
- Data: Bakken *et al.* 2021, *Nature* (BICCN motor cortex).
- Background: Elnaggar *et al.* (ProtBERT / ProtTrans); Tarashansky *et al.* 2021 (SAMap); Hao *et al.* 2021 (Seurat v4).
