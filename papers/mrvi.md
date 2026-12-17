# MrVI: Sample-Level Heterogeneity at Single-Cell Resolution

**Paper:** Boyeau, P., Hong, J., Gayoso, A., Kim, M., McFaline-Figueroa, J. L., Jordan, M. I., Azizi, E., Ergen, C. & Yosef, N. "Deep generative modeling of sample-level heterogeneity in single-cell genomics." *Nature Methods* 22(11), 2264–2274 (2025). [doi:10.1038/s41592-025-02808-x](https://doi.org/10.1038/s41592-025-02808-x) · preprint [bioRxiv 2022.10.04.510898](https://doi.org/10.1101/2022.10.04.510898) · docs: [scvi-tools MrVI](https://docs.scvi-tools.org/en/stable/user_guide/models/mrvi.html)
**⚠️ Version warning:** the **v1 preprint (2022) is a different model** — a unimodal Gaussian prior and *linear* per-sample matrices, no attention, no sci-Plex, no COVID. <cite index="14-1">The revision replaced the generative model, relying on cross-attention to model sample effects as well as a mixture-of-Gaussians prior.</cite> Quote only the published version.
**Lecture link:** L11 (single-cell integration) / L12 — the **cohort-level** extension of the VAE line. Direct successor to [scVI](papers/scvi.md); compare [Harmony](papers/harmony.md) (integration only), [Milo](papers/spatialglue.md)-style DA testing, [GEARS](papers/gears.md) (perturbation prediction), [CPA](papers/perturbation-baselines.md).
**Keywords:** MrVI, multi-resolution variational inference, sample-level heterogeneity, cohort study, two latent spaces, sample-unaware, sample-aware, counterfactual, cross-attention, multi-head attention, mixture-of-Gaussians prior, ELBO, KL divergence, regularization, negative binomial, differential abundance, differential expression, aggregated posterior, admissibility, sci-Plex, Connectivity Map, COVID-19, IBD, days since symptom onset

> **TL;DR.** Cohort single-cell studies have hundreds of samples, and <cite index="3-1">current analyses are often based on simplified representations of these data by averaging information across cells</cite> — pseudobulk, or per-cluster proportions. Both throw away the thing the data were collected for. MrVI keeps single-cell resolution by giving every cell **two** latent variables: $u_n$, a **sample-unaware** state invariant to both sample and batch, and $z_n$, a **sample-aware** state that adds the sample's effect while remaining invariant to batch. The sample enters through **multi-head attention**, which is what lets the sample's effect differ by cell state instead of being one global shift. Then the key move: for each cell, decode $z$ under *every* sample to get **counterfactual** states, and the Euclidean distances between them form a **per-cell sample–sample distance matrix**. Cluster the cells by those matrices and you get **local stratifications** — groups of samples that differ only within particular cellular subsets, with no cell typing required in advance.

> **🧭 HOW TO USE THIS.** This paper rewards knowing *where things sit*. Five things: (1) **$u$ versus $z$** and which analysis uses which, including why; (2) the **counterfactual** definition of a distance — the single idea the whole paper rests on; (3) **two attention blocks in the decoder**, one for sample, one for nuisance — people get the order wrong; (4) the loss is **ELBO minus a regularizer**, not ELBO alone; (5) the sci-Plex evaluation, because it is where ground truth exists and therefore where the metric questions live.

---

## 0. The paper section by section

| Section | What it does | Where covered |
|---|---|---|
| **Abstract / Intro** | Cohort studies are analysed by averaging across cells; MrVI is <cite index="6-1">a unified framework for integrative, exploratory and comparative analyses of large-scale (multi-sample) single-cell RNA-seq datasets</cite> | §1 |
| **Model** | Two-level hierarchy, MoG prior, two attention blocks, NB likelihood | §2 |
| **Counterfactuals** | <cite index="13-1">Counterfactual embeddings to estimate a sample distance matrix for each cell</cite> | §3 |
| **Exploratory analysis** | Leiden on per-cell distance matrices → cell clusters; hierarchical clustering within each → sample groups | §3 |
| **Comparative analysis** | DA in $u$ via aggregated posteriors; DE from counterfactual decoding | §4 |
| **Benchmarks** | Semi-synthetic PBMC, symsim, liver; against composition-based PCA/scVI, Milo, miloDE | §5 |
| **sci-Plex** | Perturbation screen, sample = drug × dose, Connectivity Map as reference | §6 |
| **COVID-19 / IBD** | <cite index="7-1">Clinically relevant stratifications of patients in COVID-19 and inflammatory bowel disease (IBD) cohorts</cite> | §7 |
| **Discussion** | Covariate modelling, other modalities | §8 |

**How the Results work as an argument.** Semi-synthetic data establish that the estimator recovers *known* planted structure, which nothing else can establish; the liver and integration benchmarks establish that the price of the extra latent space is not paid in integration quality; sci-Plex establishes correctness against an *external* reference (Connectivity Map), which is the only arm with real ground truth; and COVID-19 and IBD establish that the stratifications it finds are clinically meaningful — the payoff, but the weakest evidence, because there the "truth" is a clinical variable that was **not given to the model** and matches only statistically.

---

## 1. The problem

A cohort study has $S$ samples (patients, drugs, timepoints) and $B$ nuisance covariates (site, plate, chemistry). The question is which samples resemble which, and in which cells.

⚖️ **Why the two standard answers are both inadequate.**

| Approach | What it does | What it loses |
|---|---|---|
| **Pseudobulk** | Average expression per sample (optionally per cell type) | Everything within a cell type; an effect confined to a subset is diluted by the cells it does not touch. Also requires cell typing *first*, so it can only find effects in the types you already defined |
| **Composition** (PCA or scVI + Leiden, then per-cluster proportions) | Represent each sample by its cell-type proportions | All expression change. A sample where a cell type is *present but altered* looks identical to one where it is normal |

🧮 **Why "which cells" is the question, not a refinement of it.** A drug may change only the cycling cells; a severe infection may alter only the myeloid compartment. If the analysis averages over all cells, the signal is divided by the fraction of cells that carry it, so an effect in 5% of cells is attenuated twentyfold before any test is run. Worse, clustering first makes the finding conditional on a clustering chosen without reference to the samples — so an effect that cuts across clusters, or sits inside one, cannot be found at all. MrVI's design follows from this: **the per-cell distance matrix is computed before any cell grouping, and the cell grouping is then derived from the distance matrices themselves.**

---

## 2. The generative model

**Level 1 — the sample-unaware state.** <cite index="15-1">$u_n \in \mathbb{R}^L$, the "sample-unaware" representation of a cell, invariant to both sample and nuisance covariates</cite>, with a mixture-of-Gaussians prior:

$$
c_n \sim \text{Categorical}(\pi_1,\dots,\pi_K), \qquad u_n \mid c_n = c \;\sim\; \mathcal{N}(\mu_c, \Sigma_c)
$$

<cite index="13-1">A mixture of Gaussians (MoG) prior or a unimodal Gaussian prior ($K=1$) is assumed on $u_n$, depending on the application and available prior knowledge about cell-state variation.</cite>

🧮 **Why a mixture and not a single Gaussian — the design question most likely to be asked.** A unimodal standard normal prior says *a priori* that cell states are one blob centred at the origin. But cell states are not one blob; they are **discrete-ish types with continuous variation inside each**, which is exactly what a mixture of Gaussians describes: $K$ modes, each with its own spread. <cite index="15-1">Cell-type labels can optionally be supplied for guided integration across samples, via a mixture of Gaussians prior where each mixture component serves as the mode of a cell type.</cite> Two consequences follow. **First**, the prior no longer pulls distinct cell types toward a common centre, which a unimodal prior does and which blurs exactly the distinctions the sample analysis then depends on. **Second**, the mixture gives a clustering *for free* as a by-product of the latent variable $c_n$, so no separate clustering step is needed — which matters because the whole point is to avoid committing to a cell grouping up front. The cost is $K$: one more hyperparameter, and the usual non-identifiability of mixtures (component labels can permute, and a type can be split across components).

**Level 2 — the sample-aware state.** <cite index="15-1">$z_n \in \mathbb{R}^L$, the "sample-aware" representation of a cell, invariant to nuisance covariates</cite>:

$$
z_n \mid u_n, s_n \;=\; g^{(u \to z)}_\theta(u_n, s_n)
$$

<cite index="20-2">This is a multi-head attention layer; the introduction calls it cross-attention.</cite>

**Level 3 — the decoder, with the nuisance covariate.**

$$
h_n = \mathrm{softmax}\Big( A_{zh}\big[\, z_n + g^{(z\to h)}_\theta(z_n, b_n) \,\big] + \gamma_{zh} \Big), \qquad
x_{ng} \mid h_{ng} \sim \mathrm{NB}\big(\ell_n \cdot h_{ng},\; r_{ng}\big)
$$

<cite index="20-2">where $g^{(z\to h)}$ is also multi-head attention, $\ell_n$ is the total count per cell, and the decoder has two attention blocks, one using sample IDs and one using batch IDs.</cite>

⚖️ **Get the placement right, because it is a standard trap.** Both attention blocks are in the **decoder**. The first takes $(u_n, s_n)$ and produces $z_n$ — the sample enters *here*, between the two latent spaces. The second takes $(z_n, b_n)$ and produces a **residual added to $z_n$** before the log-linear/softmax map to normalised expression — the batch enters *here*, after $z$ and before reconstruction. So the order along the generative path is: prior → $u$ → [attention: sample] → $z$ → [attention: batch] → $h$ → negative binomial counts. The nuisance covariate deliberately enters **last and outside $z$**, which is what makes $z$ invariant to it: anything explained by $b$ is explained downstream of $z$, so $z$ has no reason to encode it.

🧮 **Why attention rather than a per-sample linear map.** The v1 preprint used <cite index="10-2">a linear function of $u_n$ with per-sample parameters: a sample-specific $L\times L$ matrix $A_s$ and an $L$-vector $a_s$</cite>. That has two defects. **Parameter count**: one matrix per sample means parameters grow linearly in $S$, so with hundreds of samples each matrix is fitted from few cells — and a sample seen rarely gets a badly estimated matrix. **No sharing**: two similar samples learn independent matrices and cannot borrow strength. Attention replaces per-sample parameters with a per-sample *embedding* attended over by the cell state, so the number of parameters is fixed in $S$, similar samples obtain similar embeddings automatically, and — the biological point — the **effect of a sample is allowed to depend on the cell state**, because attention computes a state-dependent combination rather than applying one fixed transformation. That is precisely the "cell-state-specific sample effect" the paper is named for.

**Why a negative binomial.** Counts are overdispersed relative to Poisson; the NB has a separate inverse-dispersion $r_{ng}$, so biological variability is not forced into the mean. Same reasoning as [scVI](papers/scvi.md) and [cell2location](papers/cell2location.md). The size factor $\ell_n$ is the cell's total count, so depth is handled in the likelihood rather than by pre-normalising.

---

## 3. Counterfactuals — the central idea

For a cell $n$ actually observed in sample $s_n$, infer $u_n$ from the encoder, then ask what $z$ **would have been** had the same cell come from another sample:

$$
z_n^{s'} = g^{(u\to z)}_\theta(u_n, s')\quad\text{for every } s' \neq s_n
$$

<cite index="12-1">$z^{s'}_n$ captures the counterfactual state of cell $n$ had it been collected from sample $s'$.</cite> The distance between two samples *for that cell* is the Euclidean distance between their counterfactual states, giving a matrix $D^{(n)} \in \mathbb{R}^{S\times S}$ per cell.

🧮 **Why this is the right construction, and why it needs the two-space split.** The naive way to compare samples is to compare the cells observed in each — but those are different cells, so any difference confounds *which cells were sampled* with *what the sample did to them*. The counterfactual holds the cell fixed (through $u_n$) and varies only the sample label, which is exactly the contrast one wants: it is a **within-cell**, between-sample comparison. This is only possible because $u$ is sample-unaware: if the cell's state representation already contained its sample, substituting a different sample label would be incoherent.

**Then: exploratory analysis without cell typing.** <cite index="21-1">Cells are clustered on flattened, PCA-embedded $D^{(n)}$ matrices with Leiden; within each cluster, the average sample distance matrix is hierarchically clustered to group samples.</cite> So cells are grouped **by how they discriminate samples**, not by expression — two cells belong together if the samples look the same to one as to the other. That is a genuinely different clustering criterion, and it is what makes local stratification possible.

⚖️ **The uncertainty correction, which is easy to miss and worth a mark.** <cite index="21-2">Because the inferred cell state $u_n$ is uncertain, two draws from the same posterior still differ; MrVI samples pairs of $u$ values, estimates the mean and standard deviation of their L2 distance, and reports $(D^{(n)} - \hat\mu)/\hat\sigma$. This is optional.</cite> Without it, **two samples with identical distributions have non-zero estimated distance**, purely from posterior noise, so raw distances have a floor that varies with how well each cell's state is determined — and cells with poorly determined states would appear to discriminate samples most. The z-scoring expresses each distance relative to that noise floor. Note it is optional, so a reported distance may or may not carry it.

⚖️ **Admissibility — refusing to answer.** <cite index="21-5">$A_s(u)$ is the maximum variational posterior density over cells in sample $s$ at state $u$; sample $s$ is discarded for a cell when $A_s(u) \le \tau_s$, where $\tau_s$ is the 5% quantile of leave-one-out reference scores from that sample. Cells with very few admissible samples are also filtered out, since their counterfactuals may be unreliable.</cite> This is the model declining to extrapolate: a counterfactual "what if this cell came from sample $s$" is meaningless if sample $s$ contains no cells anywhere near that state. **A method that silently extrapolates there would invent differences**, so the filter is doing real work — and it means the effective sample set differs cell by cell, which must be remembered when reading a distance matrix.

---

## 4. Comparative analysis: DA in $u$, DE in $z$

**Differential abundance.** <cite index="21-3">Each sample's aggregated posterior $q_s(u)$ averages the variational posteriors of its cells. For sample groups A and B, the log density ratio $\log(q_A(u)/q_B(u))$ is computed in the $u$ latent space, so it is meant to be orthogonal to the DE effects. For clusters, log-ratios for in-cluster and out-of-cluster cells are compared with a two-sided $t$-test against a composite null with threshold $\delta = 0.1$.</cite>

**Differential expression.** <cite index="21-4">A per-cell linear model regresses counterfactual states on covariates. For a binary covariate, the model decodes $z_1 = \beta_1 + u$ and $z_0 = u$, yielding expression vectors $h_1$ and $h_0$; the log fold change between them gives the per-gene effect.</cite>

🧮 **Why DA must be in $u$ and DE must be in $z$ — the question this paper is always asked.** Abundance is about **how many cells of a given state each sample has**. To count cells of "the same state" across samples you need a coordinate in which a state means the same thing regardless of which sample the cell came from — otherwise the sample's own effect would move cells in state-space and be miscounted as a change in abundance. That coordinate is $u$, which is sample-unaware by construction, and the paper is explicit that computing the ratio there is <cite index="21-3">meant to be orthogonal to the DE effects</cite>. Expression differences are the opposite case: the quantity of interest **is** the sample's effect on expression, which lives precisely in the map from $u$ to $z$ and is read out by decoding counterfactual $z$ values. So the division is not a convention — **putting DA in $z$ would conflate composition with expression, which is the exact confound the two-space design exists to break.**

⚠️ **Note what $z$ is *not*.** $z$ is <cite index="15-1">invariant to nuisance covariates</cite>. It is **not** "the space where batch effects live" — the batch is handled *downstream* of $z$, in the second attention block. Both $u$ and $z$ are batch-corrected; they differ in whether the **sample** effect is included.

---

## 5. Training: ELBO, KL and the regularizer

<cite index="20-7">The ELBO is maximised over $\theta$ and $\phi$ with mini-batch stochastic gradient descent; the encoder $q_\phi(u \mid x)$ is a diagonal Gaussian from MLPs.</cite> <cite index="20-8">Training data are gene counts $x$, sample IDs $s$, and nuisance covariates $b$ for each cell</cite> — note that the sample and batch labels are **inputs**, not things to be inferred.

**The ELBO.** For a latent $u$ with prior $p(u)$ and approximate posterior $q_\phi(u\mid x)$,

$$
\log p_\theta(x) \;\ge\; \mathcal{L} \;=\; \mathbb{E}_{q_\phi(u\mid x)}\big[\log p_\theta(x \mid u)\big] \;-\; \mathrm{KL}\big(q_\phi(u \mid x)\,\|\,p(u)\big)
$$

🧮 **Where the ELBO comes from, in one line.** $\log p(x) = \mathcal{L} + \mathrm{KL}(q(u\mid x)\,\|\,p(u\mid x))$. Since a KL divergence is non-negative, $\mathcal{L}$ is a **lower bound** on the evidence, and the gap is exactly how wrong the approximate posterior is. Maximising $\mathcal{L}$ therefore does two things at once: it pushes up the evidence and pushes $q$ toward the true posterior. The two terms read as **reconstruction** (how well the decoded NB explains the observed counts) minus **KL** (how far the per-cell posterior strays from the prior) — so the KL is the regulariser that stops the latent space from becoming an arbitrary lookup table, and with the MoG prior it is what pulls each cell toward one of the $K$ modes.

### The two objectives, term by term

🧮 **The ELBO as written in the paper.** It is useful to read it in the paper's exact form, because every symbol is doing a job:

$$\mathrm{ELBO}(\theta,\phi) \;:=\; \mathbb{E}_{x,s,b}\,\mathbb{E}_{q_\phi(u\mid x)}\!\left[\log \frac{p_\theta(x\mid z,b)\;p_\theta(z\mid u,s)\;p_\theta(u)}{q_\phi(u\mid x)}\right]$$

| Term | Name | What it is |
|---|---|---|
| $p_\theta(x \mid z, b)$ | **Likelihood / decoder** | Negative-binomial counts given the *sample-aware* state and the **nuisance covariate** $b$ — note $b$ enters here, downstream of $z$, which is exactly why $z$ is invariant to it |
| $p_\theta(z \mid u, s)$ | **Sample-conditioned transition** | The first attention block: how the **sample** $s$ moves the cell from $u$ to $z$. This is where the sample effect lives |
| $p_\theta(u)$ | **Prior on the latent space** | The **mixture-of-Gaussians** prior, whose $K$ components correspond to broad cell states |
| $q_\phi(u \mid x)$ | **Encoder / approximate posterior** | A diagonal Gaussian from MLPs, mapping counts to the sample-unaware state |
| $\theta$ | **Generative parameters** | Decoder *and* both attention blocks |
| $\phi$ | **Encoder parameters** | The inference network only |
| $\mathbb{E}_{x,s,b}$ | Outer expectation | Over the data: counts, sample IDs and nuisance covariates — all three are **inputs** |

⚖️ **Why writing it as one log-ratio is clearer than "reconstruction minus KL".** The numerator is the full generative path $u \to z \to x$, and the denominator is the inference path $x \to u$. The ratio asks: *how well does the generative story explain this cell, relative to how confidently the encoder placed it?* Splitting it into reconstruction and KL is the same quantity rearranged, but the ratio form shows at a glance **which conditional each covariate enters** — $s$ in the $u \to z$ step, $b$ in the $z \to x$ step — which is the single structural fact the paper rests on.

**The extra regularizer.** <cite index="20-7">The final objective is $\mathcal{L} = \text{ELBO} - c\cdot\mathbb{E}\big[\lVert z - u\rVert_2^2\big]$, where $c$ matches an isotropic Gaussian's log-probability.</cite>

🧮 **The final objective, term by term.**

$$\mathcal{L}(\theta,\phi) \;:=\; \mathrm{ELBO}(\theta,\phi) \;-\; c\,\mathbb{E}_{q_\phi(u\mid x)\,p_\theta(z\mid u,s)}\big[\lVert z-u\rVert_2^2\big]$$

| Symbol | What it controls |
|---|---|
| $\theta$ | Generative parameters — **including the attention blocks**, so the sample's effect is learned here |
| $\phi$ | Encoder parameters |
| $c$ | The **strength of the L2 penalty**; set so the term matches the log-probability of $z$ under an isotropic Gaussian centred at $u$, rather than tuned |
| $\lVert z-u\rVert_2^2$ | Pulls **$z$ toward $u$** — that is, keeps the *sample-aware* state close to the *sample-unaware* one |
| $\mathbb{E}_{q_\phi(u\mid x)\,p_\theta(z\mid u,s)}$ | The expectation is over both the encoder and the sample-conditioned transition, so the penalty is applied along the same path the sample effect travels |

⚠️ **One thing worth getting exactly right**, because it is easy to misread: the penalty brings **$z$ and $u$** closer together, **not $z$ and $s$**. $s$ is a sample *identifier*, a label, and it does not live in the latent space at all, so there is no distance between $z$ and $s$ to shrink. The statement the penalty encodes is *"a priori, the sample changes the cell's state only slightly"* — it constrains how far the sample is allowed to move a cell, which is a constraint relating the two latent coordinates to each other.

⚖️ **Why this penalty is necessary, and what it trades off.** Nothing in the ELBO stops the sample-conditioned map from moving $z$ arbitrarily far from $u$: the decoder could route *all* the structure through $z$, letting the sample effect absorb genuine cell-state variation, and the reconstruction would be just as good. The penalty makes the sample's effect a **small perturbation of the cell state** by default, so $z$ departs from $u$ only where the data demand it. Written as a squared L2 penalty with a coefficient matching an isotropic Gaussian's log-density, it is equivalent to putting a Gaussian prior on $z$ centred at $u$ — that is, a statement that *a priori* the sample changes nothing. The trade-off is direct and is a legitimate criticism: **too large a $c$ shrinks real sample effects toward zero** (false negatives, and attenuated log fold changes), too small and the two spaces stop being distinct, collapsing the design. The paper fixes $c$ by the Gaussian correspondence rather than tuning it per dataset, which is principled but not validated by a sensitivity analysis.

---

## 6. sci-Plex: the arm with ground truth

**The assay.** sci-Plex (Srivatsan *et al.*, *Science* 2020) uses nuclear hashing to multiplex a chemical screen into one single-cell experiment: nuclei from each drug–dose well are labelled with a well-specific oligo, pooled, and sequenced together, so hundreds of conditions are profiled in a single run and the hash read identifies the condition. <cite index="20-5">The source study covers three cell lines — A549, MCF-7, K562 — with 188 drugs, four doses and two replicates.</cite>

**What a sample is here.** <cite index="20-4">Sample = drug name plus dose: 752 per cell line, reduced to 368 (92 drugs × 4 doses) after a differential-expression gene filter. Plate is the nuisance covariate.</cite>

🧮 **Why this dataset is the strongest test in the paper, which is the point of asking about it.** A patient cohort has no ground truth: you cannot know which patients *should* be close. A drug screen does, in three ways. **(i) External reference** — drugs have known mechanisms, so an independent similarity from the Connectivity Map says which drugs ought to group. **(ii) A built-in positive control** — the same drug at four doses *must* be more similar to itself than to unrelated drugs, so intra-drug distance is a check requiring no external data. **(iii) A dose–response direction** — effects should grow with dose, giving an ordering the model never saw. On top of that, the design tests that MrVI's notion of a "sample" is general: it is any categorical condition, not specifically a subject, which is why the same architecture handles drug × dose and patient identity unchanged.

**The two metrics.** <cite index="20-4">Average percentile of intra-drug distances (same drug, different dose), lower is better; silhouette score of clusters against Connectivity Map DEG-based similarities, higher is better. K562 lacked Connectivity Map data, so this was not computed for it. A "Random" baseline was built from 100 permutations.</cite>

⚖️ **Do the absolute values mean anything?** Only partly, and in different ways for the two metrics.
- The **average percentile** is defined *relative to the distribution of all distances*, so it has a fixed reference point: **0.5 is chance**, and the number is interpretable as "where in the overall distance distribution do same-drug pairs fall". It is comparable across methods on the same data; it is **not** comparable across datasets, because the distance distribution differs.
- The **silhouette** is computed against an external grouping, so its absolute value confounds the model's quality with **how well Connectivity Map similarity defines separable clusters at all**. If the reference grouping is itself fuzzy, no method can score highly, so a low value is not evidence of a bad embedding. Only the *ordering* across methods is safe to read.
- This is why the **100-permutation Random baseline** is reported: it converts both metrics from absolute numbers into statements relative to what the design alone produces, which is the only reading that survives.

⚖️ **And are they appropriate for every drug?** No, and in two separable ways. **A drug with no effect on a given cell line** produces counterfactual states that differ only by noise, so its intra-drug distances are drawn from the noise distribution and the percentile metric measures nothing about the method — an inert compound can look "well grouped" or badly grouped at random. Such drugs should be excluded or analysed separately, and the paper's DE-gene filter reducing 752 samples to 368 is partly doing this. **Separately, coverage of the reference is uneven**: the silhouette could not be computed for K562 at all, because Connectivity Map lacks data for it, so the external validation rests on two of the three cell lines. A drug absent from Connectivity Map is likewise unscorable even if it has a large effect.

---

## 7. The clinical analyses

**COVID-19.** <cite index="20-5">419,000 PBMCs, with participants as samples.</cite> <cite index="20-6">Clustering of the myeloid cells — monocytes and dendritic cells, cluster A — split COVID-19 patients into two groups by days since first symptoms (DSS): group 1 had lower DSS, group 3 had longer duration (Mann–Whitney, $P < 0.05$). Clinically, the stratification tracked time since infection, which was not given to the model. Differential abundance showed fewer non-classical CD16+ monocytes and dendritic cells in patients.</cite>

🧮 **Why this is the paper's headline and also its softest evidence.** It is the headline because the stratification is **local**: the split appears when cells are grouped by their distance matrices and the myeloid cluster is examined, not in a global sample embedding — so it is a finding a pseudobulk or composition analysis would have missed, which is the whole thesis. And the clinical variable was **not an input**, so recovering it is a genuine out-of-model validation. It is the softest because recovering a correlate of time since infection is a statistical association at $P<0.05$ on a cohort, with the grouping chosen from the same data; the paper itself concedes that <cite index="20-9">sample-level grouping may not match infection timelines exactly</cite>.

⚠️ **Confounders — ask this of yourself first.** The stratification tracks **days since symptom onset, which is self-reported**, so it is measured with error and with a bias that may correlate with severity or health-literacy. Beyond that: **severity** is the obvious alternative explanation, since sicker patients present earlier or later and severity also changes myeloid composition; **age and sex** are known to restructure the myeloid compartment independently of infection; **collection site and protocol** differ across a multi-centre cohort; and **treatment** received before sampling alters myeloid state directly. MrVI addresses only one of these structurally — technical factors enter as the nuisance covariate $b$ and are removed from both latent spaces — and the rest are handled, if at all, by post-hoc association testing rather than by the model. The paper's own discussion concedes the general form of this: <cite index="20-9">covariates may need explicit modelling in some cases.</cite> **That is the honest answer: the design removes technical confounders by construction and biological confounders not at all.**

**IBD.** <cite index="21-6">Data from the Broad Single Cell Portal (SCP1884): 46 individuals with the disease and 25 controls, across tissue regions and preparation protocols, about 463,000 cells, with the top 10,000 variable genes kept using Seurat v3.</cite>

---

## 8. Benchmarks and dataset construction

**The semi-synthetic PBMC benchmark** — the construction is worth knowing, because it is what licenses every accuracy claim. <cite index="20-4">About 68,000 PBMCs from a published 10x dataset, with 3,000 highly variable genes and five clusters labelled A–E; cells were assigned to 32 synthetic subjects. Subset A carried differential expression across covariate 1 (hierarchical); subsets B and C carried differential abundance across covariate 2 (four categories); the rest were assigned randomly.</cite>

🧮 **Why the planted structure is designed the way it is.** The planted effects are **local by construction** — DE in one cluster, DA in two others, nothing in the rest — which is the exact situation the method claims to detect and that averaging methods cannot. A method that works only globally will miss them; a method that hallucinates structure will find effects in the untouched clusters, so the null clusters are a built-in **false-positive control**. Making covariate 1's effect *hierarchical* also tests whether the recovered sample grouping reproduces a known tree rather than merely separating two groups.

⚖️ **And what it cannot establish.** The data are generated by perturbing real counts in a way broadly compatible with the model's own assumptions, so this arm tests the **inference procedure** rather than the **model's adequacy**; it cannot reveal a failure caused by something the model does not represent. That is why the sci-Plex arm, with its external reference, carries more weight, and why the honest reading of the benchmark set is: semi-synthetic for correctness, sci-Plex for validity, clinical cohorts for usefulness.

**The comparison methods.** <cite index="20-7">Composition-based methods — PCA and scVI for sample stratification, grouped as "standard (composition-based)"; Milo for differential abundance; miloDE plus pseudobulk differential expression for differential expression; Connectivity Map similarities for benchmarking.</cite> <cite index="10-7">The composition baselines (CompositionPCA, CompositionSCVI) cluster cells with Leiden on PCA or scVI embeddings and compute distances from sample proportions within clusters.</cite>

⚖️ **Is the comparison fair?** Both answers are available and a good answer gives one of each.
**Fair:** the baselines are the methods actually used for these tasks, each is applied to the task it was designed for (Milo for DA, miloDE for DE, composition methods for stratification) rather than being forced into a foreign one; the composition baselines are built on the *same* scVI latent space MrVI's encoder family comes from, so the comparison isolates the two-space counterfactual design rather than the representation; and a permutation-based Random baseline bounds what the design alone yields.
**Unfair:** the composition baselines are **constructed by the authors** rather than taken from a published pipeline, and each depends on a Leiden clustering whose resolution is a free parameter that strongly determines the result — a point estimate at one resolution can be made to look arbitrarily weak; the planted effects in the semi-synthetic data are of a form MrVI is built to find and the composition methods structurally cannot (expression change at constant proportion), so that arm is close to a definitional win; and Milo and miloDE **require a cell grouping or neighbourhood scale**, so they are being judged partly on a choice made for them.

**What would make it fairer.** Three things, in increasing order of value: sweep the Leiden resolution and neighbourhood size for every baseline and report each at its *best* setting rather than one; plant effects of a form the baselines *can* detect (pure composition shifts, global expression shifts) alongside the local ones, so the comparison covers regimes where MrVI has no structural advantage; and — the decisive one — run **ablations of MrVI itself**, removing the MoG prior for a unimodal one, the attention for a per-sample linear map, and the $\lVert z-u\rVert^2$ regulariser, so the gain is attributed to a component rather than to the architecture as a whole.

⚖️ **Note the paper does ablate, partly.** <cite index="20-8">Ablations validate the attention design (Supplementary Fig. 22); the mixture-of-Gaussians prior is claimed to outperform a unimodal prior for integration; and a cell-type-supervised prior separated annotations better than the unsupervised one (Supplementary Fig. 21).</cite> So the common criticism "they never compared against a plain Gaussian" is **not quite right** — the comparison exists. What is missing is an ablation of the **regulariser coefficient $c$**, and an ablation evaluated on the *downstream* sample-stratification task rather than on integration quality, which is what the method is for.

---

## 9. Relation to scVI

| | [scVI](papers/scvi.md) | MrVI |
|---|---|---|
| **Latent spaces** | One, $z$ | Two, $u$ (sample-unaware) and $z$ (sample-aware) |
| **Prior** | Standard normal | Mixture of Gaussians (or $K=1$) |
| **Batch** | One-hot into the decoder | Nuisance covariate $b$ via a second attention block |
| **Sample** | Treated as batch, i.e. removed | Modelled, cell-state-dependently, via attention |
| **Likelihood** | NB / ZINB | NB |
| **Objective** | ELBO | ELBO $-\,c\,\mathbb{E}\lVert z-u\rVert^2$ |
| **Unit of analysis** | Cell | Cell **and** sample |
| **Answers** | What is this cell, corrected for batch? | Which samples differ, and in which cells? |

🧮 **The one-sentence difference.** scVI treats the sample as a nuisance to be removed; MrVI treats it as a **variable of interest to be modelled** — and a single latent space cannot do both, because a representation that is invariant to the sample cannot also tell you what the sample did. Hence two spaces, with the sample effect living in the map between them.

---

## 10. Limitations

- **Biological confounders are not modelled** — only technical ones enter as $b$ (§7); <cite index="20-9">covariates may need explicit modelling in some cases.</cite>
- **RNA only**; <cite index="20-9">other measurement modalities, such as chromatin, are future work.</cite>
- **Clinical validation is associational** — <cite index="20-9">sample-level grouping may not match infection timelines exactly</cite>, and the matched variable (days since symptom onset) is self-reported.
- **$K$ must be chosen**, and mixtures are non-identifiable (§2).
- **The regulariser coefficient $c$ is fixed, not tuned or ablated**, and it directly trades false negatives against collapse of the two-space design (§5).
- **Admissibility filtering makes the sample set cell-dependent** (§3), so distance matrices are not strictly comparable across cells.
- **Euclidean distance in $z$** is justified by decoder linearity in the preprint; with the attention decoder that justification is weaker, and the preprint itself flagged that <cite index="10-8">whether nonlinear decoders are needed or how distances should be defined for them is left for future work.</cite>
- **The z-scoring of distances is optional**, so published distances may or may not be noise-corrected (§3).
- **Semi-synthetic benchmarks match the model's assumptions** (§8).
- **Baseline clustering resolution is a free parameter** that strongly affects the comparison (§8).

---

## 11. Understanding questions

> These follow the 2024-style format (multi-part, points marked). Answers are written in full sentences to be copied.

**Q1. The sci-Plex dataset.** (a) What does a sci-Plex experiment measure, and how are many drug and dose conditions profiled in a single experiment? (b) When MrVI is applied to sci-Plex, what counts as a "sample"? How is this different from a patient cohort, and what can the authors check here that a patient cohort wouldn't let them check?

<details>
<summary>Show answer & key points</summary>

**Answer (a).** A sci-Plex experiment measures the single-cell transcriptomic response of cultured cells to chemical perturbation, that is, the gene expression profile of individual nuclei after treatment with a compound at a given dose. Many conditions are profiled together by nuclear hashing: nuclei from each drug-and-dose well are labelled with a well-specific oligonucleotide barcode, the wells are then pooled and sequenced in a single run, and the hash barcode read alongside the transcriptome identifies which condition each nucleus came from. This multiplexing is what makes a screen of this scale affordable, and in the source study it covers three cell lines, namely A549, MCF-7 and K562, with one hundred and eighty-eight drugs at four doses and two replicates.

**(b)** A sample is a drug-and-dose combination rather than an individual: there are seven hundred and fifty-two such samples per cell line, reduced to three hundred and sixty-eight, being ninety-two drugs at four doses, after a differential-expression gene filter, with the plate used as the nuisance covariate. This differs from a patient cohort, where a sample is a subject identifier, in that the samples are deliberately constructed and structured rather than observed, which has three consequences the authors exploit. First, external ground truth exists: drugs have known mechanisms of action, so Connectivity Map similarities provide an independent statement of which drugs ought to be grouped together, whereas no comparable reference says which patients ought to be similar. Second, the dose series is a built-in positive control requiring no external data at all, since the same drug at four doses must be more similar to itself than to unrelated drugs, which gives the average-intra-drug-distance metric. Third, the design demonstrates that MrVI's notion of a sample is fully general, being any categorical condition rather than specifically a subject, so the same architecture applies unchanged to drug-by-dose and to patient identity.

**Key points (a):** single-cell transcriptome after chemical perturbation; nuclear hashing with well-specific barcodes, pooling and sequencing in one run; the hash identifies the condition, with scale figures.
**Key points (b):** sample = drug + dose, with 752 → 368 after filtering and plate as nuisance covariate; contrast with subject ID in a cohort; external ground truth from Connectivity Map, absent for patients; the dose series as a built-in positive control; generality of "sample" as any categorical condition.

</details>

**Q2. Evaluation metrics for sample distances.** (a) Which metrics do the authors use to evaluate the sample–sample distances on sci-Plex? Name them and explain how each is calculated and what it aims to evaluate. (b) Do the absolute values of these metrics carry a specific interpretation? (c) Are these metrics equally appropriate for every drug, for example a drug that has no effect on a given cell line?

<details>
<summary>Show answer & key points</summary>

**Answer (a).** Two metrics are used, together with a permutation baseline. The first is the average percentile of intra-drug distances: for each pair of samples that share a drug but differ in dose, the distance between them is located within the distribution of all sample-sample distances and expressed as a percentile, and these percentiles are averaged, so a lower value is better. It evaluates whether conditions that are known to be related, because they are the same compound, are in fact placed close together, and it requires no external data. The second is a silhouette score computed against groupings derived from Connectivity Map differential-expression similarities: the inferred clusters are scored by how much tighter within-cluster distances are than between-cluster distances with respect to that external reference grouping, and a higher value is better. It evaluates agreement with independent knowledge of drug mechanism. Because Connectivity Map lacks data for K562, the silhouette could not be computed for that cell line. A Random baseline obtained from one hundred permutations is reported alongside both.

**(b)** Only partly, and differently for each. The average percentile has a fixed and meaningful reference point, because it is defined relative to the distribution of all distances, so a value of one half corresponds to chance and the number can be read directly as where same-drug pairs sit in the overall distance distribution; it is comparable across methods on the same data but not across datasets, since the underlying distance distribution differs. The silhouette score's absolute value is not interpretable on its own, because it is computed against an external grouping and therefore confounds the quality of the embedding with how well Connectivity Map similarity separates drugs into clusters at all; if the reference grouping is itself fuzzy then no method can score highly, so a low value is not evidence of a poor embedding and only the ordering across methods can safely be read. This is precisely why the hundred-permutation Random baseline is reported, since it converts both numbers from absolute scores into statements relative to what the experimental design alone would produce.

**(c)** No, for two separable reasons. A drug with no effect on a given cell line produces counterfactual cell states that differ only by posterior noise, so its intra-drug distances are drawn from the noise distribution and the percentile metric measures nothing about the method, meaning an inert compound may appear well or badly grouped purely at random; such compounds should be excluded or analysed separately, and the differential-expression gene filter that reduces seven hundred and fifty-two samples to three hundred and sixty-eight is partly performing that exclusion. Separately, coverage of the external reference is uneven: the silhouette could not be computed for K562 at all because Connectivity Map lacks data for it, so the external validation rests on only two of the three cell lines, and any drug absent from Connectivity Map is unscorable by that metric regardless of how large its effect is.

**Key points (a):** average percentile of intra-drug distances, how computed, lower is better, needs no external data; silhouette against Connectivity Map DEG similarities, higher is better; the Random baseline from 100 permutations; notes K562 lacks CMap data.
**Key points (b):** percentile has a fixed reference, 0.5 is chance, comparable across methods but not datasets; silhouette confounds embedding quality with reference separability, so only ordering is safe.
**Key points (c):** an inert drug gives noise-only distances, so the percentile is uninformative, and the DE filter partly removes these; uneven reference coverage, with K562 excluded from the silhouette.

</details>

**Q3. The two latent spaces u and z.** (a) What do u and z represent? (b) Why would a single latent space, as in scVI, not be enough for comparing samples? (c) Which latent space is used for differential abundance, and which for sample distances and differential expression? Explain why.

<details>
<summary>Show answer & key points</summary>

**Answer (a).** Both are L-dimensional latent representations of a single cell. The variable u is the sample-unaware representation, invariant to both the sample of origin and the nuisance covariates, and it carries a mixture-of-Gaussians prior whose components correspond to broad cell states or, when labels are supplied, to cell types. The variable z is the sample-aware representation: it augments u with the effect of that cell's sample while remaining invariant to the nuisance covariates, and it is produced from u and the sample identity by a multi-head attention layer.

**(b)** Because a single latent space cannot simultaneously be invariant to the sample and informative about it, and comparing samples requires both. In scVI the sample would be supplied as a batch covariate and therefore removed, so the representation is deliberately stripped of exactly the signal a sample comparison needs; conversely, if the sample's effect were left in a single space, that space would confound cell state with sample identity, so cells could no longer be matched across samples and any difference observed would mix which cells happened to be sampled with what the sample did to them. The two-space design resolves this by keeping a sample-invariant coordinate in which cells are comparable across samples and placing the sample's effect in the mapping from that coordinate to the sample-aware one, so composition and expression effects can be separated rather than conflated.

**(c)** Differential abundance is computed in u, and sample distances and differential expression in z. Abundance is a statement about how many cells of a given state each sample contains, so counting cells of the same state across samples requires a coordinate in which a state means the same thing irrespective of sample of origin; otherwise the sample's own effect would displace cells within the latent space and be miscounted as a change in abundance. Accordingly each sample's aggregated posterior is formed by averaging the variational posteriors of its cells and the log density ratio between sample groups is evaluated in u, which the authors note is intended to be orthogonal to the differential-expression effects. Sample distances and differential expression concern the sample's effect itself, which lives in the mapping from u to z, so they are obtained by decoding counterfactual z values for the same cell under different samples and comparing them. It is worth stating explicitly that z is not the space in which batch effects reside: both latent spaces are invariant to the nuisance covariates, which enter downstream of z in a second attention block, and the two spaces differ only in whether the sample effect is included.

**Key points (a):** u sample-unaware, invariant to sample and nuisance, MoG prior over cell states; z sample-aware, nuisance-invariant, from u and sample via attention.
**Key points (b):** cannot be both invariant to and informative about the sample; either the signal is removed, or state and sample are confounded so cells cannot be matched.
**Key points (c):** DA in u with the reason that states must mean the same thing across samples, via aggregated posteriors and a log density ratio; distances and DE in z because the effect lives in the u-to-z map, via counterfactual decoding; bonus for noting z is nuisance-invariant and batch enters downstream.

</details>

**Q4. Benchmark design and fairness.** (a) Which methods was MrVI compared against? List all of them, sort them into two main groups, and explain how their parameters were chosen. (b) Give one reason the comparison is fair and one reason it isn't. (c) Propose an experiment that would make the comparison fairer, and say which shortcoming it addresses.

<details>
<summary>Show answer & key points</summary>

**Answer (a).** The comparators divide into two groups according to the task. The first group is the composition-based methods used for sample stratification, namely CompositionPCA and CompositionSCVI, which the authors describe collectively as the standard composition-based approach: in each, cells are clustered with Leiden on a principal-component or scVI embedding respectively, and the distance between two samples is computed from their proportions of cells within those clusters. The second group is the task-specific comparative methods: Milo for differential abundance, which operates on a k-nearest-neighbour graph built from a latent embedding, and miloDE for differential expression, with pseudobulk differential expression reported as an additional reference. Connectivity Map similarities serve as the external reference for the sci-Plex evaluation, and a Random baseline from one hundred permutations is reported alongside. Regarding parameter choice, the composition baselines depend on a Leiden clustering whose resolution is a free parameter, and Milo and miloDE require a neighbourhood scale or cell grouping, so in each case a setting must be fixed by the authors rather than being determined by the data, which is the main reason the comparison is sensitive to configuration.

**(b)** One reason it is fair is that the composition baselines are constructed on the same scVI latent space from which MrVI's encoder family derives, so the comparison isolates the contribution of the two-space counterfactual design rather than of the underlying representation, and each comparator is applied to the task it was designed for rather than being forced into a foreign one. One reason it is not fair is that the planted effects in the semi-synthetic benchmark include expression changes at constant cell-type proportion, which the composition-based methods structurally cannot detect at all because they represent a sample only by its proportions, so that arm of the comparison is close to a definitional win rather than an empirical one.

**(c)** The most informative additional experiment is a set of ablations of MrVI itself, in which one component is removed at a time while everything else is held fixed: the mixture-of-Gaussians prior replaced by a unimodal Gaussian, the attention-based sample mapping replaced by the per-sample linear map used in the earlier preprint, and the squared-L2 regulariser between z and u removed or its coefficient varied. This addresses the shortcoming that the comparison as published contrasts the whole architecture with other methods, so a performance gain cannot be attributed to any particular design choice; with ablations the benefit can be traced to a component rather than to the two-latent-space setting as a whole. Two further experiments would address the fairness of the baselines specifically: sweeping the Leiden resolution and the neighbourhood size for every comparator and reporting each at its best setting, which addresses the dependence of the result on parameters chosen on the baselines' behalf; and planting effects of a form the baselines can detect, such as pure composition shifts and global expression shifts, alongside the local ones, which addresses the concern that the benchmark is constructed in a regime where MrVI has a structural advantage.

**Key points (a):** CompositionPCA and CompositionSCVI as the composition-based group, with Leiden clustering and sample proportions explained; Milo for DA and miloDE for DE as the task-specific group, plus pseudobulk as reference; CMap reference and Random permutation baseline; parameters, Leiden resolution and neighbourhood scale, fixed by the authors.
**Key points (b):** one valid fairness point, such as the shared scVI latent space or each method on its own task; one valid unfairness point, such as the planted effects being undetectable by composition methods in principle, or baseline-resolution dependence.
**Key points (c):** ablations naming at least two components, MoG prior, attention, regulariser; states the shortcoming addressed, namely attribution of the gain to a component; a second experiment such as sweeping baseline parameters or planting baseline-detectable effects.

</details>

**Q5. Attention and cell-state-specific sample effects.** (a) How does the sample enter the model? Explain it intuitively first. Then write the mathematical form of the two mappings that bring in the target covariate *s* and the nuisance covariate *b*: where each one sits in the model and what it takes as input. (b) In the COVID-19 analysis, how strongly do the different cell types stratify the patients, and what does the stratification correspond to clinically? (c) Name a possible confounder of this stratification, and discuss whether and how the authors address it.

<details>
<summary>Show answer & key points</summary>

**Answer (a).** Intuitively, the sample does not act as a single global shift applied to every cell; it acts through an attention mechanism that lets the size and direction of its effect depend on the cell's own state, so the same drug or the same patient can alter one cell population strongly and leave another untouched. Both mappings sit in the decoder, and they sit in sequence. The first brings in the target covariate: the sample-aware state is obtained from the sample-unaware state and the sample identity by a multi-head attention layer, written as z_n given u_n and s_n equals g_theta^(u→z) of u_n and s_n, so its inputs are the cell's sample-unaware latent state and the sample identifier of that cell, and it sits between the two latent spaces. The second brings in the nuisance covariate and sits after z, immediately before reconstruction: the normalised expression is h_n equals the softmax of A_zh times the quantity z_n plus g_theta^(z→h) of z_n and b_n, plus gamma_zh, where g^(z→h) is also a multi-head attention layer, so its inputs are the sample-aware state and the batch identifier, and its output is a residual added to z_n rather than a replacement for it. Observed counts are then negative-binomial with mean the cell's size factor times h_ng and inverse dispersion r_ng. The order along the generative path is therefore prior, then u, then sample attention, then z, then batch attention, then normalised expression, then counts, and the fact that the nuisance covariate enters last and outside z is precisely what makes z invariant to it, since anything explainable by b is explained downstream of z.

**(b)** The stratification is cell-type-specific rather than global, which is the point of the analysis: in a cohort of about four hundred and nineteen thousand peripheral blood mononuclear cells with participants as samples, it is the clustering of the myeloid cells, namely the monocytes and dendritic cells forming cluster A, that splits the COVID-19 patients into groups, whereas other cell populations do not separate the patients in the same way. Clinically, the split corresponds to time since infection: the groups differ significantly in days since first symptoms, with one group having a lower value and another a longer duration, at a Mann-Whitney p-value below zero point zero five. The accompanying differential-abundance analysis shows fewer non-classical CD16-positive monocytes and dendritic cells in patients. The result matters because days since symptom onset was never provided to the model, so recovering it is an out-of-model validation, and because the signal is confined to one compartment it is exactly the kind of local effect that a pseudobulk or composition-based analysis would dilute or miss.

**(c)** The most immediate confounder is that days since symptom onset is self-reported, so the variable the stratification is validated against is measured with error and possibly with a bias correlated with severity or with how readily a patient seeks care. Beyond measurement error, severity is the obvious alternative explanation, since more severely ill patients may present at systematically different times and severity independently restructures the myeloid compartment; age and sex likewise alter myeloid composition independently of infection; collection site and protocol differ across a multi-centre cohort; and treatment received before sampling changes myeloid state directly. MrVI addresses only the technical part of this structurally, in that site, protocol and chemistry can be supplied as the nuisance covariate b and are thereby removed from both latent spaces, whereas the biological confounders are not modelled and are handled, if at all, by post-hoc association testing. The authors concede the general form of the problem, noting both that covariates may need explicit modelling in some cases and that sample-level grouping may not match infection timelines exactly, so the honest summary is that the design removes technical confounders by construction and biological confounders not at all.

**Key points (a):** intuitive account, the sample effect depends on cell state rather than being a global shift; first mapping, z from u and s by multi-head attention, sitting between the latent spaces; second mapping, the softmax decoder with g^(z→h) of z and b added as a residual to z, before NB counts; correct ordering and the reason the nuisance entering last makes z invariant to it.
**Key points (b):** the stratification is local, driven by the myeloid cluster of monocytes and dendritic cells, not global; ~419,000 PBMCs with participants as samples; corresponds to days since symptom onset, Mann-Whitney p below 0.05; DSS was not an input, and the locality is what averaging methods would miss.
**Key points (c):** names a specific confounder, self-reported DSS, severity, age or sex, site, or treatment; technical covariates are handled structurally via b, biological ones are not, with the authors' own concessions.

</details>

**Q6. Training and loss function.** (a) What data is the model trained on, and what loss does it optimise? Describe the components first mathematically, then intuitively. (b) Did the authors test how much the design choices (the mixture-of-Gaussians prior, the attention-based mappings) contribute to performance? If yes, describe how. If not, propose a test.

<details>
<summary>Show answer & key points</summary>

**Answer (a).** The model is trained on three things per cell: the raw gene counts, the sample identifier, and the nuisance covariates, with the latter two supplied as inputs rather than inferred. The objective is the evidence lower bound, maximised over the generative parameters theta and the variational parameters phi by mini-batch stochastic gradient descent, with an additional penalty: the final objective is the ELBO minus a constant c times the expected squared L2 norm of the difference between z and u, where c is chosen to match an isotropic Gaussian's log-probability. Mathematically the ELBO is the expectation under the approximate posterior of the log-likelihood of the counts given the latent state, minus the Kullback-Leibler divergence between the approximate posterior of u given the data and the mixture-of-Gaussians prior on u; it is a lower bound because the log evidence equals the bound plus the Kullback-Leibler divergence between the approximate and true posteriors, and that divergence is non-negative, so maximising the bound simultaneously raises the evidence and drives the approximate posterior toward the true one. Intuitively, the first term is reconstruction, asking how well the decoded negative-binomial distribution explains the observed counts; the Kullback-Leibler term is a regulariser preventing the latent space from becoming an arbitrary per-cell lookup table, and under the mixture prior it is what pulls each cell toward one of the K modes; and the additional squared-L2 penalty keeps z close to u, which encodes the prior belief that a sample perturbs the cell state only slightly. That last term is necessary because nothing in the ELBO alone prevents the sample-conditioned mapping from moving z arbitrarily far from u and thereby absorbing genuine cell-state variation into the sample effect, with no loss of reconstruction quality; its trade-off is that too large a coefficient shrinks real sample effects toward zero, producing false negatives and attenuated log fold changes, while too small a coefficient collapses the distinction between the two spaces.

**(b)** Yes, partly. The authors report ablations validating the attention-based design in a supplementary figure, state that the mixture-of-Gaussians prior outperforms a unimodal prior for integration, and show in a further supplementary figure that a cell-type-supervised prior separates annotations better than the unsupervised version, so the frequent criticism that no comparison against a plain Gaussian was made is not quite correct. What is missing is twofold. First, there is no ablation of the additional regulariser's coefficient c, even though that coefficient directly trades false negatives against collapse of the two-space design and is fixed by a theoretical correspondence rather than validated empirically; a sensitivity analysis varying c over several orders of magnitude and reporting both integration quality and recovered sample stratifications would address this. Second, the existing ablations are evaluated chiefly on integration quality, which is not what the method is for; the more informative test would hold the architecture fixed, vary one component at a time, and evaluate on the downstream sample-stratification task where ground truth exists, namely the semi-synthetic benchmark with its planted local effects and the sci-Plex data with its Connectivity Map reference and intra-drug controls, so that each component's contribution is measured on the quantity the paper claims to improve.

**Key points (a):** trained on counts, sample IDs and nuisance covariates, the latter two as inputs; objective is ELBO minus c times expected squared L2 of z minus u, with c matching an isotropic Gaussian; ELBO written as reconstruction minus KL to the prior, with the lower-bound derivation; intuitive reading of all three terms, and why the extra penalty is needed and what it trades off.
**Key points (b):** yes, attention ablation, MoG versus unimodal for integration, supervised versus unsupervised prior; identifies the gap, no ablation of c and evaluation on integration rather than on stratification; proposes the specific test, one component at a time evaluated on semi-synthetic and sci-Plex ground truth.

</details>

**Q7.** Why does the counterfactual construction require two latent spaces, and what would go wrong with one?

<details>
<summary>Show answer & key points</summary>

**Answer.** A counterfactual asks what a particular cell's state would have been had that same cell come from a different sample, so it requires a representation of the cell that is meaningful independently of its actual sample, together with a mapping that applies a sample's effect to such a representation. The sample-unaware variable u supplies the first and the attention-based mapping from u and the sample identifier to z supplies the second; substituting a different sample identifier into that mapping while holding u fixed yields the counterfactual state, and the Euclidean distance between the counterfactual states under two samples is that cell's distance between those samples. With a single latent space the construction is incoherent in either configuration. If the single space were sample-invariant, as in scVI with the sample treated as a batch covariate, there would be no mapping carrying the sample's effect and therefore nothing to vary, so no counterfactual could be formed at all. If the single space retained the sample's effect, then the cell's representation would already encode its actual sample and substituting a different label would be internally contradictory, because the state being held fixed is partly constituted by the sample one is pretending to change. The deeper reason the construction is desirable is that it makes the comparison within-cell rather than between-cells: comparing the cells actually observed in two samples confounds which cells happened to be present with what each sample did to them, whereas holding u fixed and varying only the sample label isolates the latter, which is exactly the contrast the scientific question asks for.

**Key points:** a counterfactual needs a sample-independent cell representation plus a mapping that applies a sample's effect, supplied by u and the attention map; a sample-invariant single space has nothing to vary; a sample-dependent single space makes substitution self-contradictory; the construction makes the comparison within-cell, removing the confound between which cells were sampled and what the sample did.

</details>

**Q8.** Explain the Monte Carlo z-scoring of distances and the admissibility filter, and why each is needed.

<details>
<summary>Show answer & key points</summary>

**Answer.** The z-scoring addresses the fact that the inferred cell state u is uncertain, being a variational posterior rather than a point, so two draws from the same posterior differ and consequently two samples with identical underlying distributions still receive a non-zero estimated distance. MrVI therefore samples pairs of u values, estimates the mean and standard deviation of the L2 distance between them, and reports the original distance matrix minus that mean divided by that standard deviation, which expresses each distance relative to the noise floor instead of in absolute terms. This matters because the floor is not constant across cells: a cell whose state is poorly determined has a wider posterior and hence a larger floor, so without the correction such cells would appear to discriminate samples most strongly, which is the opposite of the truth. It is worth noting that the correction is optional, so a published distance may or may not carry it. The admissibility filter addresses a different problem, namely extrapolation. The score A_s of a latent state under sample s is the maximum variational posterior density over the cells of that sample at that state, and sample s is discarded for a given cell when that score falls below a threshold set at the five per cent quantile of leave-one-out reference scores from the sample; cells for which very few samples remain admissible are dropped altogether. The justification is that asking what a cell would look like had it come from a sample containing no cells anywhere near that state is a question the data cannot answer, and a model that answered it anyway would be extrapolating and would invent differences. The consequence to keep in mind when reading results is that the admissible sample set differs from cell to cell, so distance matrices are not strictly comparable across cells.

**Key points:** posterior uncertainty means identical samples get non-zero distances, corrected by subtracting the sampled mean and dividing by the sampled s.d.; the floor varies by cell, so uncorrected distances favour poorly determined cells; optional, so published distances vary; admissibility as max posterior density with a 5% leave-one-out threshold, dropping cells with few admissible samples; the rationale is refusing to extrapolate where a sample has no nearby cells; the sample set is cell-dependent, so matrices are not strictly comparable.

</details>

**Q9.** How does MrVI differ from scVI, and why can a single latent space not serve both purposes?

<details>
<summary>Show answer & key points</summary>

**Answer.** scVI is a single-latent-space variational autoencoder for single cells: it posits one latent state per cell with a standard normal prior, supplies the batch as a one-hot covariate to the decoder, models counts with a negative binomial or zero-inflated negative binomial, and optimises the evidence lower bound; its unit of analysis is the cell and the question it answers is what a cell is, corrected for batch. MrVI keeps that skeleton and makes four changes. It uses two latent spaces, u being sample-unaware and z sample-aware; it replaces the standard normal prior on u with a mixture of Gaussians whose components correspond to cell states or, optionally, to supplied cell types; it brings both the sample and the nuisance covariate in through multi-head attention blocks in the decoder rather than as one-hot inputs, so that the sample's effect may depend on the cell's state; and it adds to the objective a squared-L2 penalty keeping z close to u. Its unit of analysis is the cell and the sample jointly, and the question it answers is which samples differ and in which cells. The reason one latent space cannot serve both purposes is that the two tasks make contradictory demands on it: comparing cells across samples requires a representation from which the sample's effect has been removed, so that a given state means the same thing in every sample, whereas quantifying what a sample did requires that effect to be represented somewhere. A single space must either discard the signal, in which case sample comparison is impossible, or retain it, in which case cell state and sample identity are confounded and cells can no longer be matched across samples. MrVI's resolution is to keep both: a sample-invariant coordinate in which cells are comparable, and the sample's effect located in the mapping between that coordinate and the sample-aware one, which is also what makes the counterfactual construction possible.

**Key points:** correct description of scVI, one latent space, standard normal prior, one-hot batch, NB or ZINB, ELBO, cell-level question; the four changes, two spaces, MoG prior, attention for sample and nuisance, extra regulariser; the contradictory demands, invariance for comparison versus representation for quantification; a single space either discards the signal or confounds state with sample; the resolution locates the effect in the mapping, enabling counterfactuals.

</details>
