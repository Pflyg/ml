# ExPecto: Ab Initio Prediction of Variant Effects on Expression and Disease Risk

**Paper:** Zhou, J., Theesfeld, C. L., Yao, K., Chen, K. M., Wong, A. K. & Troyanskaya, O. G. "Deep learning sequence-based ab initio prediction of variant effects on expression and disease risk." *Nature Genetics* 50, 1171–1179 (2018). [doi:10.1038/s41588-018-0160-6](https://doi.org/10.1038/s41588-018-0160-6)
**Lecture link:** L4 ("ExPecto (2018)" in the methods timeline). Benchmarked against Enformer and Basenji in [Karollus *et al.*](papers/karollus-enhancers.md). Built on [DeepSEA](papers/deepsea.md).
**Keywords:** two-stage model, DeepSEA features, spatial feature transformation, exponential basis functions, L2-regularised linear model, gradient boosting, 40 kb promoter-proximal window, 200 bp bins, tissue-specific expression, GTEx, log RPKM, directional variant effect, variation potential, directionality score, disease risk, ab initio

> **TL;DR.** ExPecto predicts **tissue-specific gene expression from sequence alone** for over 200 tissues and cell types, using a deliberately **two-stage** design: a frozen **DeepSEA-style CNN** converts 40 kb of promoter-proximal sequence into chromatin-feature predictions in 200 bp bins, then a **spatial transformation with exponential basis functions** compresses position along the window, and finally a **regularised linear model per tissue** maps the transformed features to log expression. Because the final stage is linear, variant effects are **directional and cheap to compute for every possible mutation**, which is what enabled genome-wide "variation potential" analyses and disease-risk prediction.

---

## 1. Background and the design question

By 2018 two things were known: DeepSEA-style CNNs predict chromatin features from sequence well, and expression is determined by regulatory elements near the transcription start site plus distal elements. The open question was how to get from chromatin-feature predictions to **quantitative, tissue-specific expression**, while keeping the model small enough to apply to millions of hypothetical variants.

ExPecto's answer is to **not** train one large end-to-end network. Instead it reuses an existing chromatin model as a fixed feature extractor and spends its modelling effort on how features at different **distances** from the TSS combine.

## 2. Inputs → outputs

| Stage | Input | Output |
|---|---|---|
| 1. Chromatin model | One-hot DNA in **200 bp bins tiling ±20 kb around the TSS** (a 40 kb window) | DeepSEA-style predicted chromatin features per bin (≈2,002 features per bin in the released model) |
| 2. Spatial transformation | Features × bins | A reduced set of **distance-weighted** feature summaries |
| 3. Tissue models | Transformed features | **log RPKM expression** for each of >200 tissues/cell types (GTEx and other compendia) |

**Variant score:** predicted expression for the alternative allele minus the reference allele, per tissue. It is **signed**, so the model says *up* or *down*, not merely *changed*.

## 3. The spatial feature transformation (the part exams ask about)

Each of the ~200 bins around the TSS has its own vector of predicted chromatin features. Treating every (bin, feature) pair as a separate predictor would give hundreds of thousands of coefficients per tissue and overfit badly. ExPecto instead assumes that the **influence of a feature decays smoothly with distance** from the TSS, and encodes that with **exponential basis functions**.

For a bin at signed distance $t_d$ from the TSS (negative upstream, positive downstream) and decay constants $a_k$, the contribution of feature $i$ is
$$
\sum_{d}\, p_{id}\left[\sum_k \mathbb 1(t_d<0)\,\beta^{\text{up}}_{ik}\, e^{-a_k \lfloor t_d/200\,\text{bp}\rfloor} \;+\; \sum_k \mathbb 1(t_d>0)\,\beta^{\text{down}}_{ik}\, e^{-a_k \lfloor t_d/200\,\text{bp}\rfloor}\right]
$$
where $p_{id}$ is the predicted value of feature $i$ in bin $d$. The coefficients $\beta$ are **shared across bins** and separate for upstream and downstream, so the model learns, for each chromatin feature, a smooth profile of how its influence falls off with distance in each direction. The authors note this reduces the number of fitted parameters by roughly twentyfold relative to a per-bin parameterisation.

🧮 **Why several decay constants?** A single exponential forces one characteristic length scale. Using a basis of several $a_k$ lets the fitted combination approximate any smooth monotone-ish decay, in the same way that a sum of exponentials can approximate a broad class of kernels. This is a *smoothness prior on distance*, not a biological claim that influence is exponential.

⚖️ **Why separate upstream and downstream?** Promoters are directional: the gene body lies on one side, carrying transcription-associated marks, while the upstream region carries promoter and upstream-enhancer signal. Forcing symmetry would average two different biological profiles.

**Final stage.** The transformed features are fed to **L2-regularised linear models**, fitted per tissue with gradient boosting, predicting log RPKM. Keeping this stage linear is the deliberate trade: expressive power is given up in exchange for stability on a small number of genes (roughly 20,000 training examples per tissue) and for cheap, signed, additive variant effects.

## 4. Applications

- **Variant effect prediction:** signed, tissue-specific expression effects for any substitution, including rare and never-observed variants, published for all single substitutions within 1 kb of representative TSSs and for 1000 Genomes variants exceeding an effect threshold.
- **Variation potential:** for a gene in a tissue, sum the directional effects of all mutations near the TSS. A negative total indicates that most mutations would *lower* expression, which the authors interpret as evolutionary constraint toward high expression; the sum of absolute effects reflects how tissue-specific a gene's regulation is.
- **Disease risk:** predicted expression effects of GWAS and rare variants are combined into gene-level disease-risk predictions, connecting non-coding variation to candidate genes.

## 5. Evaluation

Held-out genes and chromosomes for expression prediction, correlation between predicted and measured tissue expression, agreement of predicted directional effects with eQTL effect directions and sizes, and enrichment analyses on disease variant sets. The later independent benchmark by Karollus and colleagues compared ExPecto with Xpresso, Basenji 1 and 2 and Enformer on observational and perturbation data; in that comparison ExPecto is a strong promoter-centric model whose limitations are shared with the others, namely weak handling of distal enhancers.

## 6. Limitations

- **40 kb window** centred on the TSS: distal enhancers beyond ±20 kb are invisible by construction, so the model is explicitly promoter-proximal.
- **Frozen first stage:** the chromatin model is not fine-tuned for expression, so errors in it propagate, and the expression objective cannot shape the features.
- **Linear final stage:** no interaction terms between features or positions, so saturation, cooperativity and enhancer–promoter compatibility cannot be represented.
- **Exponential-decay prior** imposes smooth distance dependence, which cannot express a sharp effect at one specific distal element.
- Predicts **steady-state mRNA** from promoter-proximal sequence only, ignoring splicing, stability and post-transcriptional regulation (later addressed by Borzoi's RNA-seq coverage).
- Trained and evaluated on the reference genome across genes, so between-gene variation is the signal; cross-individual prediction is a different and harder problem.

## 7. Exam-style questions

**Q1.** Describe ExPecto's three stages and state which are trained.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The first stage is a convolutional chromatin model of the DeepSEA family, which takes two-hundred-base-pair bins of DNA tiling a forty-kilobase window around the transcription start site and predicts chromatin features for each bin; this stage is pretrained and kept frozen. The second stage is a spatial feature transformation, which combines the per-bin feature predictions into distance-weighted summaries using exponential basis functions with separate coefficients upstream and downstream of the start site. The third stage is a set of L2-regularised linear models, one per tissue, which map the transformed features to the logarithm of expression; the coefficients of the second and third stages are the parameters that are fitted, while the convolutional network is not retrained.

**Grading keywords:** frozen DeepSEA-style CNN over 200 bp bins in a 40 kb window (0.5); spatial transformation with exponential bases, up and down separately (0.5); per-tissue regularised linear models on log expression, only stages two and three fitted (0.5).

</details>

**Q2.** What is the purpose of the spatial feature transformation?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Without it, every combination of genomic bin and chromatin feature would be a separate predictor, giving hundreds of thousands of coefficients per tissue to be fitted from only about twenty thousand genes, which would overfit severely. The transformation imposes the prior that a feature's influence on expression varies smoothly with its distance from the transcription start site, representing that dependence as a weighted sum of exponential basis functions whose coefficients are shared across all bins, with separate sets for upstream and downstream positions. This reduces the number of fitted parameters by roughly twentyfold while still allowing the model to learn, for each feature, a flexible profile of how its influence decays with distance in each direction.

**Grading keywords:** avoids one coefficient per bin-by-feature pair, overfitting (0.75); smooth distance dependence via shared exponential-basis coefficients (0.5); separate upstream and downstream, large parameter reduction (0.25).

</details>

**Q3.** Why does ExPecto give signed variant effects, and why does that matter?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The final stage predicts a real-valued quantity, the logarithm of expression, so the predicted effect of a variant is simply the predicted expression for the alternative allele minus that for the reference allele, which is a signed number whose sign states whether expression is predicted to increase or decrease and whose magnitude states by how much. This matters because the biologically and clinically relevant question is usually directional: an eQTL has a direction of effect that can be compared with the prediction, a loss-of-function regulatory variant in a haploinsufficient gene is interpreted differently from a gain-of-expression variant in an oncogene, and summing signed effects across many hypothetical mutations gives the variation-potential analysis, which would be meaningless with unsigned scores.

**Grading keywords:** regression on log expression so alt minus ref is signed (0.5); directional comparison with eQTL effects, different clinical interpretation (0.75); enables summed directional analyses (0.25).

</details>

**Q4.** Define "variation potential" and its directionality score, and give the authors' interpretation.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Variation potential summarises, for one gene in one tissue, the predicted consequences of all possible nearby mutations rather than of a single observed variant. The directionality score is computed as the sum of the signed predicted effects of all mutations within one kilobase of the representative transcription start site, so a strongly negative score means that the great majority of possible mutations would reduce expression. The authors interpret a negative score as evidence that the gene is actively expressed and under evolutionary constraint toward maintaining a high expression level, since almost any change to its promoter would lower it, while the sum of the absolute magnitudes of the effects, independently of sign, reflects how much the gene's regulation depends on specific sequence and is predictive of tissue or condition specificity.

**Grading keywords:** sum of signed effects of all mutations within 1 kb of the TSS (0.75); negative implies constraint toward high expression (0.5); summed magnitudes relate to tissue specificity (0.25).

</details>

**Q5.** Compare ExPecto's two-stage design with an end-to-end model such as Enformer. Give one advantage of each.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** ExPecto's advantage is statistical and computational economy: by freezing a chromatin model that was trained on a very large number of labelled windows and fitting only a compact, regularised, largely linear model on top, it can be fitted reliably for more than two hundred tissues from only about twenty thousand genes each, and it is cheap enough to score every possible substitution around every promoter, producing signed and additive effects. Enformer's advantage is that training end to end lets the expression objective shape the internal representation, so the model can learn features and long-range interactions that a frozen chromatin model never had to represent, and its attention mechanism can in principle couple a specific distal element to a specific promoter rather than imposing a smooth decay with distance; the price is a far larger model, much greater compute, and effects that are not decomposable into interpretable additive contributions.

**Grading keywords:** frozen features plus small regularised model, fittable for many tissues, exhaustive cheap scoring (0.75); end-to-end learns task-shaped features and specific long-range couplings (0.75).

</details>

**Q6.** ExPecto uses a 40 kb window. Relate this to the findings of Karollus *et al.*

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** ExPecto's window makes its promoter-centric scope explicit: anything beyond roughly twenty kilobases either side of the transcription start site cannot influence the prediction at all, so distal enhancers are outside the model by construction. Karollus and colleagues benchmarked ExPecto alongside Xpresso, the Basenji models and Enformer against observational data and five perturbation assays, and found that even Enformer, whose receptive field extends to about ninety-eight kilobases, derives most of its signal from the sequence immediately around the start site and substantially underestimates the measured effects of validated distal enhancers. The implication is that ExPecto's narrow window is an honest statement of a limitation that the larger models share in practice, and that the gains of later models therefore cannot be attributed to receptive field alone.

**Grading keywords:** window makes the promoter-proximal scope explicit (0.5); Karollus shows larger models also rely on proximal sequence and underweight distal enhancers (0.75); so receptive field alone does not explain gains (0.5).

</details>

**Q7.** The exponential-basis transformation is a prior. Describe a biological situation it cannot represent and how you would extend the model.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The transformation assumes that the influence of a chromatin feature on expression varies smoothly and monotonically with distance from the transcription start site, so it cannot represent a sharp, position-specific effect, for example a single strong enhancer located thirty kilobases upstream whose contribution is large while the regions immediately around it contribute nothing, nor the effect of an intervening CTCF-bound insulator that abruptly blocks communication beyond a boundary so that influence drops to zero rather than decaying gradually. To extend the model I would add features that encode the locus's three-dimensional organisation, for instance contact strength between each bin and the promoter taken from Hi-C or HiChIP, or predicted by a model such as UniversalEPI, and weight each bin's features by that contact rather than by a smooth function of linear distance, which is essentially the step GraphReg takes by replacing distance with a graph derived from contact data.

**Grading keywords:** cannot express sharp position-specific contribution or an insulator boundary (0.75); replace distance decay with measured or predicted contacts (0.5); explicit link to GraphReg's graph formulation (0.25).

</details>

**Q8.** A reviewer says ExPecto's good correlation with measured tissue expression does not show it understands regulation. Explain the reviewer's point and what evidence would answer it.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The reviewer's point is that most of the variance in expression across genes is explained by broad, easily learned correlates, such as CpG-island promoters, promoter GC content, gene class and generic activity marks, so a model can achieve a high correlation across genes while being blind to which specific sequence elements control a given gene; the evaluation is also between genes, which differ in countless correlated ways, rather than within a gene where only the sequence has changed. Answering the point requires interventional evidence: saturation mutagenesis or reporter assays that change promoter sequence while holding the locus and trans environment fixed, CRISPR interference of individual enhancers with measurement of the target gene, and comparison of predicted and measured directional effects within each element rather than pooled across elements. A model that correlates well across genes but has no within-element correlation with measured perturbation effects would be confirmed as capturing gene-level correlates rather than regulatory logic.

**Grading keywords:** between-gene variance explained by broad correlates, confounded comparison (0.75); interventional tests: saturation mutagenesis, reporters, CRISPRi (0.5); within-element rather than pooled correlation as the decisive analysis (0.5).

</details>

**Q9.** You want to predict, for a patient, how a promoter variant changes expression of a gene in their liver. Set out what ExPecto can and cannot tell you, and what you would use alongside it.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** ExPecto can give a signed, liver-specific predicted change in log expression for that substitution, computed cheaply, and because its training covers more than two hundred tissues it can also say whether the predicted effect is liver-specific or shared, which is useful for judging plausibility. It cannot tell you the effect in that individual, because it was trained on between-gene variation in reference sequence and has no representation of the rest of the patient's genotype, their haplotype background or trans-acting variation, and published work shows that sequence models generally predict cross-individual differences poorly; nor can it account for any distal enhancer outside its forty-kilobase window, for splicing or transcript-stability consequences, or for interactions between the variant and other variants on the same haplotype. Alongside it I would use a model with longer context and richer outputs, such as Borzoi or AlphaGenome, for distal and post-transcriptional effects, check whether the variant falls in a liver-accessible element with a recognisable motif for a factor expressed in liver, look for liver eQTL evidence at the locus with attention to linkage disequilibrium, and treat the whole analysis as hypothesis generation pending an allele-specific expression measurement or a reporter assay.

**Grading keywords:** signed tissue-specific effect plus cross-tissue context as strengths (0.5); cannot do individual genotypes, distal elements, splicing or stability (0.75); complementary models, motif and accessibility checks, eQTL with LD caveat, experimental validation (0.75).

</details>
