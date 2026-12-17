# Week 7 — Single-Cell Transcriptomics and Dropout Imputation

**Course week:** ML4Genomics, ETH Zürich — Week 7.
**Source:** structure and self-check questions from [julencw/ml4genomics-eth](https://github.com/julencw/ml4genomics-eth) (Autumn 2024 course notes), expanded here.
**Related pages:** [MAGIC](papers/magic.md), [scVI](papers/scvi.md), [GraphPathology](papers/graphpathology.md) (the spatial analogue of MAGIC), [ML pitfalls](papers/ml-pitfalls.md), [scFoundation](papers/scfoundation.md).
**Keywords:** scRNA-seq, UMI, library size, normalisation, CPM, dropout, zero inflation, negative binomial, overdispersion, autoencoder, variational autoencoder, KL divergence, conditional VAE, MMD, HSIC, MAGIC, Markov transition matrix, diffusion, t-SNE, UMAP, PCA, hierarchical clustering, bulkification

> **🔑 WHAT → WHY → HOW**
>
> | | |
> |---|---|
> | **What** | The basics of single-cell transcriptomics and the **dropout** problem |
> | **Why** | scRNA-seq addresses heterogeneity of normal and tumour tissue — and is "a great playground for ML methods" |
> | **How** | Autoencoder-based imputation; **MAGIC** (Markov Affinity-based Graph Imputation of Cells) |

> **TL;DR.** Single-cell counts are sparse, and a zero is ambiguous: the gene may be off, or it may be on but undetected. Imputation fills in the zeros using **similar cells** — an autoencoder does it through a bottleneck, MAGIC does it by **diffusing over a cell–cell graph**. Both work by assuming neighbours are alike, which is exactly what makes them dangerous for any downstream analysis that then measures similarity between cells.

> **🧭 HOW TO USE THIS.** The reference for the single-cell preprocessing stack. Be ready to (i) explain UMIs and PCR duplicates, (ii) define library size and normalise, (iii) define dropout and correct it, (iv) give the count distribution and its parameters, and (v) say what MMD and HSIC penalties are for.

---

## 1. From molecules to a matrix

🧮 **UMIs.** To quantify per cell, a cell barcode is attached during library prep, and each original mRNA molecule gets a **Unique Molecular Identifier** — a random tag attached *before* amplification. PCR copies inherit the tag, so counting **distinct UMIs** rather than reads counts original molecules and removes amplification bias.

🧮 **Cleaning.** (i) count reads with unique UMIs, (ii) filter low-quality cells, (iii) filter low-expression genes. Output: a 2D matrix, **cells × genes**.

🧮 **Library size** is the total number of reads or UMIs captured from a cell. It varies enormously between cells for purely technical reasons, so counts are divided by library size and rescaled to a common total — **CPM** (counts per million) or **CP10K** — usually followed by $\log(x+1)$.

⚖️ **Why CP10K rather than CPM for single cells.** A cell contains far fewer than a million molecules, so scaling to a million inflates small counts into large numbers and exaggerates the variance of lowly expressed genes. CP10K keeps the scale closer to the data.

---

## 2. Visualisation

| Method | Nature | What it preserves |
|---|---|---|
| **PCA** | Linear | The main axes of variance; used as the preprocessing step before everything else |
| **t-SNE** | Non-linear | **Local** structure — tight clusters, at the cost of global geometry and between-cluster distances |
| **UMAP** | Non-linear | Local structure with **better global structure** and faster computation; now the default |
| **Hierarchical clustering** | Tree | A dendrogram of relationships, useful for seeing nested structure |

⚖️ **The standard caution, which [ML pitfalls](papers/ml-pitfalls.md) develops.** Distances between clusters in a t-SNE or UMAP plot are not meaningful, cluster sizes are not meaningful, and both are sensitive to perplexity or neighbour count. They are tools for looking, not for measuring.

---

## 3. Dropout

🧮 **What it is.** A gene's expression goes undetected in a cell because of technical limitations of the protocol — low capture efficiency, low depth — producing a zero. The matrix is sparse and **zero-inflated**: there are more zeros than a simple count model predicts.

🧮 **The count distribution.** The **negative binomial**, with **two parameters**: a mean (expected expression level) and a **dispersion** (variability across cells). It is used because counts are **overdispersed** relative to the Poisson, whose single parameter forces variance to equal the mean.

⚖️ **The critical ambiguity.** A zero may be a **biological** zero (the gene is genuinely off in that cell) or a **technical** zero (dropout). No amount of modelling distinguishes them from the count alone; a zero-inflated model only assigns a probability to each explanation. Whether single-cell data is truly zero-inflated *beyond* the negative binomial is itself contested for UMI-based protocols, where much of the apparent excess is explained by the sampling alone.

🧮 **How imputation accuracy is assessed in the course:** correlate **bulk RNA-seq** against **"bulkified" scRNA-seq** (the average expression of each gene across all cells) from the same tissue.

⚖️ **And why that metric is weak.** Averaging over all cells destroys exactly the cell-level resolution that imputation is supposed to recover, so a method could smooth every cell toward the population mean, score perfectly on this metric, and have made the data worse for every single-cell purpose. A bulk correlation tests calibration of the average, not recovery of per-cell values.

---

## 4. Imputation methods

### Autoencoders

🧮 An autoencoder encodes to a low-dimensional representation and decodes back; trained on observed values, it reconstructs the matrix, and the reconstruction supplies values where the input had zeros. The bottleneck forces it to capture shared structure rather than copy the input, which is why the reconstruction is smoother than the input. Common uses: anomaly detection, denoising, imputation.

🧮 **Why VAEs.** A plain autoencoder's latent space is **not suited to a generative process** — a point sampled from it can decode to meaningless data, because nothing constrains the space between training points. A **Variational Autoencoder** encodes each input to a *distribution* over the latent space and samples from it, with the latent distribution **regularised by KL divergence** toward a prior (usually Gaussian), which makes the space continuous and interpolation meaningful.

🧮 **Conditional VAEs.** Condition on an extra input — cell type, or batch. A **Maximum Mean Discrepancy (MMD)** penalty is added so the latent space does **not** carry information about the conditioning variable, which is how the same architecture serves both imputation and batch correction ([Week 8](course/week08.md), and [scVI](papers/scvi.md)).

### MAGIC

🧮 **Markov Affinity-based Graph Imputation of Cells, step by step:**

| Step | Operation |
|---|---|
| **0** | Input: the count matrix with dropouts |
| **1** | Normalise counts to CPM / CP10K to remove library-size bias |
| **2** | **PCA** to reduce dimensionality |
| **3** | Compute cell–cell distances in PCA space and convert them to affinities with a **Gaussian kernel**, $K(x,y) = \exp(-\lVert x-y\rVert^2 / 2\sigma^2)$; **row-normalise** to get a **Markov transition matrix** $M$ |
| **4** | Raise $M$ to a power $t$ — **diffusion** — so $M^t$ gives the probability of reaching each cell in $t$ steps |
| **5** | Impute: $X_{\text{imputed}} = M^t X$, a weighted average over neighbours with diffusion probabilities as weights |

⚖️ **$t$ is the whole method.** It sets how far information spreads: $t$ too small leaves the data noisy, $t$ too large averages every cell toward the global mean and erases real heterogeneity. There is no setting correct independent of the question, so $t$ should be reported with a sensitivity analysis — the identical argument made for neighbourhood size in [GraphPathology](papers/graphpathology.md), which is MAGIC's spatial analogue.

⚖️ **The circularity.** MAGIC imputes a cell's expression from its neighbours in expression space, then downstream analysis asks whether cells cluster, whether genes correlate, whether trajectories are smooth. **All three are properties that diffusion imposes.** Imputation is known to inflate gene–gene correlations and manufacture apparent co-expression, which is why correlation-based inference on imputed data is unreliable — see [GraphPathology](papers/graphpathology.md), which makes the same argument spatially.

---

## Understanding questions

**Q1.** How does UMI information remove PCR duplicates?

<details>
<summary>Show answer & key points</summary>

**Answer.** A unique molecular identifier is a short random sequence attached to each individual RNA or complementary DNA molecule during library preparation, crucially before any amplification takes place. Because the tag is attached first, every copy produced by the polymerase chain reaction from a given original molecule inherits the same identifier, while two distinct original molecules of the same gene, even with identical sequence, carry different identifiers because the tags are drawn at random from a large space. Counting therefore changes from counting reads to counting distinct identifiers per gene per cell: all reads sharing an identifier and a gene are collapsed to one, so the count reflects the number of original molecules captured rather than how many times each was copied. This removes amplification bias, which matters because the polymerase chain reaction amplifies unevenly, so that a molecule which happened to be copied efficiently in early cycles can end up contributing many times more reads than an equally abundant molecule that did not, and without identifiers that purely technical difference is indistinguishable from a real difference in expression. Two caveats complete the picture. The tag space must be large enough relative to the number of molecules per gene, otherwise two distinct molecules receive the same tag by chance, a collision that causes undercounting of highly expressed genes and is corrected by saturation adjustments. And sequencing errors within the tag create spurious identifiers that inflate counts, which is why identifiers within a small edit distance of one another are usually merged before counting.

**Key points:** a random tag attached to each molecule before amplification, so PCR copies inherit it while distinct original molecules of the same gene get different tags; counting distinct identifiers per gene per cell collapses all reads sharing one, giving original molecules captured rather than copy number; this removes PCR amplification bias, where unevenly amplified molecules contribute disproportionate reads indistinguishably from real expression differences; caveats are tag collisions when the space is small relative to molecule number, causing undercounting of high expressors and requiring saturation correction, and sequencing errors in tags creating spurious identifiers, requiring edit-distance merging.

</details>

**Q2.** Define library size and explain how to normalise for differences in it.

<details>
<summary>Show answer & key points</summary>

**Answer.** The library size of a cell is the total number of reads, or with unique molecular identifiers the total number of distinct molecules, captured from that cell, obtained by summing its counts across all genes. It varies greatly between cells for reasons that are largely technical rather than biological, including differences in capture efficiency, in the efficiency of reverse transcription and amplification, in sequencing depth allocated to each barcode, and in cell quality, so two cells with identical underlying expression can yield totals differing several-fold. Without correction, every gene's count would correlate with its cell's total and the dominant axis of variation in the data would be depth rather than biology. Normalisation divides each cell's counts by its total and multiplies by a common scaling factor, giving counts per million or, more usually for single-cell data, counts per ten thousand, and this is typically followed by a logarithmic transformation of one plus the normalised value to stabilise variance and reduce the dominance of highly expressed genes. The smaller scaling constant is preferred for single-cell data because a cell contains far fewer than a million molecules, so scaling to a million inflates small counts into large numbers and exaggerates the apparent variance of lowly expressed genes. Two refinements are worth adding. Simple total-count scaling assumes that the total reflects only technical depth, whereas cells genuinely differ in RNA content, so for comparisons across cell types that differ in size the correction partly removes real signal. And more sophisticated alternatives exist, including pooling-based size factors that are more robust when many genes are zero, and model-based approaches such as variational autoencoders that include library size as an explicit latent variable rather than dividing it out beforehand.

**Key points:** the total reads or distinct molecules from a cell, summed across genes; it varies for technical reasons including capture, reverse transcription and amplification efficiency, depth allocation and cell quality, so identical expression gives several-fold different totals, and without correction depth becomes the dominant axis of variation; normalise by dividing by the total and rescaling to a common value, counts per million or more usually per ten thousand for single cells, then log of one plus the value to stabilise variance; the smaller constant suits single cells since a cell holds far fewer than a million molecules and scaling to a million exaggerates variance of low expressors; refinements are that cells genuinely differ in RNA content so the correction removes some real signal, and that pooling-based size factors and models treating library size as a latent variable are more robust.

</details>

**Q3.** What is the dropout effect and how can it be corrected?

<details>
<summary>Show answer & key points</summary>

**Answer.** Dropout is the failure to detect a gene that is actually expressed in a cell, producing a zero in the count matrix for purely technical reasons. It arises because only a small fraction of a cell's messenger RNA is captured and converted to sequenceable material, so a transcript present at low copy number may be missed entirely by chance, and it affects lowly expressed genes most strongly since their chance of being missed is highest. The consequence is a sparse, apparently zero-inflated matrix in which a zero is ambiguous between the gene being genuinely off in that cell and the gene being on but undetected, an ambiguity that no amount of modelling can resolve from the count alone, since a zero-inflated model can only assign a probability to each explanation. Correction takes two broad forms. Probabilistic modelling accommodates the zeros rather than replacing them, by modelling counts with a negative binomial to capture overdispersion, optionally with an additional zero-inflation component, so that downstream inference accounts for uncertainty at the zeros without inventing values; this is what variational-autoencoder-based count models do. Imputation instead replaces the zeros with estimated values, either through an autoencoder whose bottleneck reconstructs each cell from shared structure, or through diffusion over a cell-cell similarity graph, which is what MAGIC does by raising a Markov transition matrix to a power and averaging each cell with its neighbours. The caveat belongs in the answer: imputation borrows information from similar cells, so it imposes similarity between neighbours and is known to inflate gene-gene correlations and manufacture apparent co-expression, which makes it unsafe for any downstream analysis that measures similarity, correlation or cluster structure, and it is also noted that apparent excess zeros in identifier-based protocols may be explained by sampling alone, so the premise of zero inflation is itself contested.

**Key points:** failure to detect a genuinely expressed gene, giving technical zeros because only a small fraction of mRNA is captured, worst for lowly expressed genes; the matrix becomes sparse and apparently zero-inflated and a zero is ambiguous between biologically off and undetected, irresolvable from the count alone; correction is either probabilistic modelling that accommodates zeros with a negative binomial, optionally zero-inflated, preserving uncertainty, as count-based VAEs do, or imputation replacing zeros via an autoencoder bottleneck or diffusion over a cell-cell graph as in MAGIC; the caveat is that imputation imposes neighbour similarity, inflates gene-gene correlations and manufactures co-expression, making it unsafe for similarity, correlation or cluster analyses, and that zero inflation beyond sampling is itself contested for UMI protocols.

</details>

**Q4.** What distribution models scRNA-seq raw counts, how many parameters does it have, and what are they?

<details>
<summary>Show answer & key points</summary>

**Answer.** The negative binomial, with two parameters: a mean, which is the expected expression level of the gene in the cell, and a dispersion, which quantifies the variability of that gene's counts across cells beyond what the mean alone implies. It is chosen because the data are overdispersed relative to the Poisson distribution that pure sampling would produce. If the only source of variation were the random capture of molecules from a fixed underlying concentration, counts would be Poisson, which has a single parameter and therefore forces the variance to equal the mean; empirically the variance of single-cell counts exceeds the mean substantially, particularly for highly expressed genes, because real biological variation between cells in the underlying expression level adds to the sampling variation. The negative binomial accommodates this exactly, since it arises as a Poisson distribution whose rate is itself gamma-distributed across cells, so it can be read as sampling noise layered on genuine cell-to-cell variation, with the dispersion parameter measuring the latter. Two further points complete the answer. A zero-inflated negative binomial is often used, adding a third parameter giving the probability of a structural zero and so modelling dropout explicitly, though whether that extra component is needed for identifier-based protocols is contested, with evidence that the negative binomial alone fits such data adequately and that apparent excess zeros reflect sampling at low means. And the dispersion is usually estimated per gene rather than globally, often with shrinkage toward a trend fitted across genes, because per-gene estimates from few cells are noisy, which is the same empirical-Bayes strategy used in bulk differential-expression methods.

**Key points:** the negative binomial with two parameters, the mean as expected expression and the dispersion as across-cell variability beyond the mean; chosen because counts are overdispersed relative to Poisson, whose single parameter forces variance to equal the mean, while real biological variation adds to sampling variation; it arises as a Poisson with gamma-distributed rate, so it reads as sampling noise on genuine cell-to-cell variation with dispersion measuring the latter; a zero-inflated version adds a structural-zero probability to model dropout, though its necessity is contested for UMI protocols where the plain negative binomial fits and excess zeros reflect low-mean sampling; dispersion is estimated per gene with shrinkage toward a cross-gene trend since few-cell estimates are noisy, as in bulk empirical-Bayes methods.

</details>

**Q5.** What is the purpose of adding HSIC and MMD penalties to a CVAE's loss when seeking a biologically interpretable latent space?

<details>
<summary>Show answer & key points</summary>

**Answer.** To force the latent representation to be free of a nuisance variable, so that what remains in it is biological. A conditional variational autoencoder is given an auxiliary input such as batch identity or cell type, and the intention is that the model should account for that variable through the conditioning pathway while the latent space encodes only the variation that is not explained by it. Nothing in the standard objective enforces this, however, since the model can perfectly well encode the nuisance variable in the latent space as well, in which case the representation remains contaminated and any clustering or comparison performed on it partly reflects the nuisance. The two penalties supply the missing constraint in different ways. Maximum mean discrepancy compares the distributions of latent codes across groups defined by the nuisance variable by embedding them in a reproducing-kernel Hilbert space and measuring the distance between their mean embeddings, so driving it to zero makes the latent distributions of the groups coincide, which is alignment: the batches overlap in latent space. The Hilbert-Schmidt independence criterion instead measures statistical dependence between the latent codes and the nuisance variable using cross-covariance in kernel space, so driving it to zero enforces independence rather than merely equal distributions, which is the stronger and more general requirement and applies naturally to continuous nuisance variables. Together they yield a disentangled representation aligned across the nuisance and independent of it, which is what makes clustering reflect cell identity rather than batch. The trade-off that must be stated is the one running through the integration literature: if the nuisance variable is confounded with the biology, for example when one batch is predominantly tumour and another predominantly normal, then removing dependence on the nuisance necessarily removes the biological distinction too, since they are the same direction in the data.

**Key points:** to force the latent space to exclude a nuisance variable so that what remains is biological, since the standard objective does not prevent the model encoding the conditioning variable in the latent space as well, leaving the representation contaminated; MMD embeds the latent distributions of nuisance-defined groups in a kernel Hilbert space and matches their mean embeddings, giving alignment so batches overlap; HSIC measures dependence via kernel cross-covariance and enforces independence rather than merely equal distributions, which is stronger, more general and suits continuous nuisances; together they give a disentangled representation so clustering reflects identity not batch; the trade-off is that where the nuisance is confounded with biology, such as one batch mostly tumour and another mostly normal, removing dependence necessarily removes the biological distinction since they share a direction.

</details>
