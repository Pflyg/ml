# GraphPathology: Geometry-Aware Reconstruction of Spatial Transcriptomics

**Paper:** "GraphPathology enables geometry-aware reconstruction of spatial transcriptomics from sparse molecular measurements", arXiv 2611.34999 (2026). Not yet peer reviewed.
**Lecture link:** Spatial transcriptomics, GNNs. Read with [the GNN primer](papers/gnn-primer.md); compare [DeepSpot-M](papers/deepspot-m.md), [STORM](papers/storm.md), [PAST](papers/past.md) (histology → expression), [Laminar](papers/laminar.md), [spaGCN](papers/spagcn.md), [MAGIC](papers/magic.md) (imputation), [CellPlex](papers/cellplex.md).
**Keywords:** spatial transcriptomics reconstruction, sparse measurements, geometry-aware, graph neural network, imputation, tissue geometry, dropout, resolution enhancement, smoothing versus recovery, measurement sparsity, histology-informed, graph construction

> **🔑 INPUT → OUTPUT**
>
> | | Specification |
> |---|---|
> | **Input** | **Sparse** spatial molecular measurements — few transcripts detected per location, or few locations measured |
> | **The geometry** | Tissue **structure** supplied as a graph, so that reconstruction is informed by where things are, not only by what was measured |
> | **Output** | A **denser, reconstructed** spatial expression map |
> | **Why a graph** | Tissue is **locally organised**, so a location's true expression is constrained by its neighbours — which is information a per-location model cannot use |

> **TL;DR.** Spatial transcriptomics is sparse in two different ways — few molecules detected per cell, and limited spatial coverage — and both make downstream analysis noisy. The attractive fact is that **tissue is not random**: neighbouring locations are similar, so neighbours carry information about each location. The hazard is that **the same assumption that makes reconstruction possible makes it circular**: if you reconstruct by smoothing over neighbours, you will find that neighbours are similar, and any spatial structure you then detect may be the smoothing rather than the tissue.

> **🧭 HOW TO USE THIS.** The page for **imputation circularity** in spatial data — the sharpest instance of a theme running through [EpiMap](papers/epimap.md), [MAGIC](papers/magic.md) and [VirTues](papers/virtues.md). Be ready to (i) distinguish the two kinds of sparsity, (ii) state the circularity precisely, (iii) say what "geometry-aware" buys over plain smoothing, and (iv) design the evaluation that avoids rewarding smoothing.

---

## 0. Two kinds of sparsity, which need different treatment

| Sparsity | What is missing | Consequence |
|---|---|---|
| **Molecular (depth)** | Few transcripts detected at a measured location; most genes read zero | A zero conflates "not expressed" with "not detected" — the same ambiguity as in [scATAC](papers/scatac-foundation-models.md), though less extreme |
| **Spatial (coverage)** | Locations between measured spots are unmeasured, or the panel covers few genes | The map has gaps; resolution is limited by the platform's spot spacing |

⚖️ **These need different justification.** Filling in **depth** sparsity is interpolation within a measurement, justified by counting statistics: the true rate is estimated from a small sample. Filling in **coverage** sparsity is extrapolation to places never measured, justified only by the assumption that tissue is spatially smooth. **The second is a much stronger claim and should be labelled as such**, yet papers often report both as "reconstruction".

---

## 1. The circularity, stated precisely

🧮 **The mechanism.** Reconstruction uses neighbours to inform each location. Downstream analysis then asks spatial questions — are there spatial domains, is this gene spatially variable, do these cells form a niche. **But the reconstruction has already imposed spatial smoothness**, so:

| Question asked after reconstruction | Why the answer is suspect |
|---|---|
| "Is this gene **spatially variable**?" | Smoothing **creates** spatial autocorrelation; a gene with none may acquire some |
| "Are there **spatial domains**?" | Smoothed data clusters into contiguous regions more readily than raw data |
| "Is **Moran's I** high?" | Moran's I measures spatial autocorrelation — **exactly what the reconstruction added** |

⚖️ **Why this is worse than ordinary imputation circularity.** In general imputation, the risk is that imputed values resemble their predictors. Here, **the quantity imputed from and the quantity measured afterwards are the same thing**: spatial relatedness. **A method that smooths and a tissue that is organised are indistinguishable by any spatially-aware metric computed on the output.**

🧮 **The controls that address it, in order of strength:**

1. **Hold out measured locations entirely** and reconstruct them, scoring against the real measurement — the only direct check.
2. **Report on a null tissue** — permuted locations, or a gene with no true spatial pattern — and verify the method does **not** manufacture structure.
3. **Compare against a plain smoothing baseline** (local average over neighbours). **If smoothing matches the method, "geometry-aware" is doing nothing**, and this is the baseline most likely to be omitted.
4. **Evaluate downstream conclusions on raw and reconstructed data**, reporting which survive.

---

## 2. What "geometry-aware" should buy over smoothing

🧮 **Plain smoothing** averages over a neighbourhood with weights depending only on distance. It assumes **isotropy** — that tissue is equally similar in all directions — which is wrong wherever structure is directional.

| Geometry a method could use | Why it beats isotropic smoothing |
|---|---|
| **Tissue boundaries** | A vessel wall or compartment edge means neighbours across it should *not* inform each other — smoothing across a boundary blurs it away |
| **Anisotropy** | Layered tissue (cortex, epithelium) is similar *along* a layer and different *across* it, so direction matters |
| **Histology** | Morphology indicates structure at finer resolution than the molecular measurement, so an image can tell the model where boundaries are |
| **Learned, non-isotropic neighbourhoods** | A graph whose edges are learned or weighted can encode which neighbours are actually informative |

⚖️ **So the claim "geometry-aware" is meaningful exactly to the extent that the method behaves differently at boundaries than a smoother does.** **That is also the test**: evaluate reconstruction error stratified into interior and boundary regions. In interiors, smoothing is near-optimal and any method will match it; **the entire value proposition lives at boundaries**, and a paper reporting only pooled error has not demonstrated it.

🧮 **The homophily connection.** Smoothing is the homophily assumption in continuous form, and the [primer](papers/gnn-primer.md)'s warning applies exactly: **GNN aggregation helps where neighbours are similar and hurts where they are not.** A geometry-aware method is, in effect, a method that knows when not to aggregate.

---

## 3. Limitations

- **Circularity** with any downstream spatial analysis, requiring held-out and null-tissue controls.
- **Coverage reconstruction is extrapolation**, justified only by a smoothness assumption that fails at boundaries.
- **Rare and localised signals are lost first**: a gene expressed in a few scattered cells is exactly what smoothing erases, and those are often the interesting cells — the same "reliable where least needed" structure as [EpiMap](papers/epimap.md) imputation and [VirTues](papers/virtues.md) virtual staining.
- **Graph construction** sets the neighbourhood and therefore the result.
- **A plain-smoothing baseline** is the essential control and the one most often missing.
- **Not peer reviewed** at the time of writing.

---

## Understanding questions

**Q1.** Distinguish the two kinds of sparsity and say why they need different justification.

<details>
<summary>Show answer & key points</summary>

**Answer.** Molecular or depth sparsity means that at a location which was measured, few transcripts were detected, so most genes read zero and a zero conflates genuine absence of expression with failure of detection, which is the same ambiguity that afflicts single-cell chromatin data though less extreme since a transcript can be present in many copies. Spatial or coverage sparsity means that locations between measured spots were not measured at all, or that the gene panel covers few genes, so the map has gaps and its resolution is limited by the platform's spot spacing. They need different justification because they are different inferential operations. Filling in depth sparsity is interpolation within a measurement that was actually taken: the true expression rate at that location is estimated from a small sample of molecules, and counting statistics justify the estimate, with the uncertainty quantifiable from the number of counts observed. Filling in coverage sparsity is extrapolation to places where nothing was measured, and the only justification available is the assumption that tissue varies smoothly in space, which is an assumption about biology rather than about sampling and which fails precisely at boundaries, where tissue changes abruptly. The second is therefore a materially stronger claim than the first, and papers that report both under the single heading of reconstruction obscure the difference. The practical consequence is that uncertainty should be reported differently for the two: depth reconstruction can carry a statistically grounded interval, while coverage reconstruction carries an assumption-dependent one that should be large at boundaries and small in homogeneous interiors.

**Key points:** depth sparsity is few detected transcripts at measured locations, with zeros conflating absence and non-detection, paralleling scATAC though less extreme; coverage sparsity is unmeasured locations or few panel genes, limiting resolution to spot spacing; depth filling is interpolation within a taken measurement justified by counting statistics with quantifiable uncertainty; coverage filling is extrapolation justified only by a biological smoothness assumption that fails at boundaries; the second is a stronger claim and the two should not share one label; uncertainty should be reported differently, statistically grounded versus assumption-dependent and boundary-sensitive.

</details>

**Q2.** State the circularity precisely and why it is worse than ordinary imputation circularity.

<details>
<summary>Show answer & key points</summary>

**Answer.** Reconstruction uses each location's neighbours to inform its estimate, which imposes spatial smoothness on the output. Downstream analyses then ask spatial questions of that output: whether a gene is spatially variable, whether spatial domains exist, whether cells form niches, or what the value of a spatial autocorrelation statistic is. But smoothing creates spatial autocorrelation, so a gene with no true spatial pattern can acquire one, smoothed data clusters into contiguous regions more readily than raw data, and a spatial autocorrelation statistic measures precisely the quantity the reconstruction added. The result is that a method which smooths and a tissue which is genuinely organised produce outputs that no spatially-aware metric computed on those outputs can distinguish. This is worse than ordinary imputation circularity because of what is being conflated. In general imputation the risk is that imputed values resemble whatever predicted them, which is a bias in the values; here the quantity imputed from and the quantity subsequently measured are the same thing, namely spatial relatedness, so the circularity is exact rather than approximate. The controls that address it, in increasing order of strength, are comparing against a plain smoothing baseline, since if local averaging matches the method then the sophistication is contributing nothing; evaluating on null tissue such as permuted locations or a gene with no true spatial pattern, and verifying that no structure is manufactured; holding out measured locations entirely and reconstructing them for scoring against the real measurement, which is the only direct check; and repeating downstream conclusions on raw and reconstructed data and reporting which survive.

**Key points:** reconstruction imposes smoothness, and downstream spatial questions then measure what was imposed, with spatial variability, domain contiguity and autocorrelation statistics all affected; smoothing and genuine organisation are indistinguishable by spatially-aware metrics on the output; worse than ordinary imputation because the quantity imputed from and the quantity measured are the same, spatial relatedness, making the circularity exact; the controls in order, smoothing baseline, null tissue, held-out measured locations, and raw-versus-reconstructed downstream comparison.

</details>

**Q3.** What should "geometry-aware" buy over plain smoothing, and how would you test it?

<details>
<summary>Show answer & key points</summary>

**Answer.** Plain smoothing averages over a neighbourhood with weights depending only on distance, which assumes isotropy, meaning that tissue is equally similar in every direction, and that assumption is wrong wherever structure is directional. A genuinely geometry-aware method should use structure that isotropic smoothing cannot. Tissue boundaries matter because a vessel wall or compartment edge means that neighbours across it should not inform one another, and smoothing across such a boundary blurs it away, destroying the feature of interest. Anisotropy matters because layered tissues such as cortex or epithelium are similar along a layer and different across it, so the direction of a neighbour determines how informative it is. Histology can supply structure at finer resolution than the molecular measurement, so an image can indicate where boundaries lie even when the molecular data cannot resolve them. And learned or weighted edges can encode which neighbours are actually informative rather than assuming all equidistant neighbours are equal. It follows that the claim is meaningful exactly to the extent that the method behaves differently at boundaries than a smoother does, which supplies the test: reconstruction error should be reported stratified into interior and boundary regions. In interiors, smoothing is close to optimal and any reasonable method will match it, so a pooled error is dominated by the easy case and will look good regardless. The entire value proposition lives at boundaries, and a paper reporting only pooled error has not demonstrated it; the informative figure is the boundary-region comparison against a plain smoothing baseline.

**Key points:** plain smoothing is distance-weighted averaging assuming isotropy, wrong wherever structure is directional; geometry could use boundaries where cross-boundary neighbours should not inform, anisotropy in layered tissue, histology resolving structure the molecular data cannot, and learned or weighted edges; the claim is meaningful only insofar as behaviour differs from a smoother at boundaries; test by stratifying reconstruction error into interior and boundary; interiors are easy and dominate pooled error, so the value lives at boundaries and pooled error demonstrates nothing.

</details>

**Q4.** Why are rare and localised signals lost first?

<details>
<summary>Show answer & key points</summary>

**Answer.** Because smoothing averages a location's value with its neighbours', and a signal confined to a few scattered cells is, by construction, surrounded by locations that lack it, so averaging dilutes it toward the surrounding background. A gene expressed strongly in a handful of dispersed cells and absent elsewhere will after reconstruction appear as weak expression over a broader area, which both reduces its apparent magnitude and misplaces it spatially. The same mechanism removes small structures entirely when they are smaller than the smoothing neighbourhood, so a rare cell type occupying single scattered positions can disappear into its surroundings. This matters because such signals are frequently the ones of interest: a rare resistant subpopulation in a tumour, a small focus of invasion, or a sparse immune infiltrate are all localised and rare by nature, and they are exactly what a method designed to improve data quality will erase. The structure is the same one that recurs across the site, where epigenomic imputation predicts that a biosample resembles its neighbours and so under-represents whatever is unique about an unusual one, and where virtual staining predicts markers correlated with the measured panel and fails on independent ones: in each case the method is most reliable where it is least needed and least reliable where it would be most valuable. The practical consequence is that any analysis concerning rare or localised phenomena should be performed on raw rather than reconstructed data, or at minimum repeated on both with discrepancies reported, and that a method should demonstrate explicitly, using seeded rare signals at known locations and magnitudes, how much of them survives reconstruction.

**Key points:** smoothing averages a location with neighbours that lack the signal, diluting it toward background and both reducing magnitude and misplacing it spatially; structures smaller than the neighbourhood vanish entirely; the affected signals are the interesting ones, naming resistant subpopulations, invasion foci and sparse infiltrate; the recurring structure of imputation and virtual staining being reliable where least needed; analyses of rare phenomena should use raw data or report both; methods should seed rare signals at known locations and magnitudes and report survival.

</details>

**Q5.** Design the evaluation that avoids rewarding smoothing.

<details>
<summary>Show answer & key points</summary>

**Answer.** It must test the method where smoothing fails and must include smoothing as an explicit competitor. The primary evaluation is held-out measured locations: remove locations that were genuinely measured, reconstruct them, and score against the real values, which is the only direct check and avoids the circularity of evaluating spatial structure on data whose spatial structure was imposed. Results should be stratified into interior and boundary regions, since interiors are easy and dominate any pooled figure while boundaries are where the claim lives, and additionally stratified by local expression level, since dilution of rare signals is a specific predicted failure. A plain smoothing baseline, meaning a local distance-weighted average with its neighbourhood size tuned on validation data, must appear on every comparison, because it is the hypothesis the method must displace and a tuned version of it is surprisingly strong. Null controls establish that structure is not manufactured: reconstruct a gene with no true spatial pattern, or permute locations, and verify that spatial autocorrelation statistics on the output remain at their null values rather than rising. Seeded rare signals at known positions and magnitudes measure how much localised information survives. And downstream conclusions, such as which genes are called spatially variable or which domains are detected, should be computed on raw and reconstructed data with the difference reported, since the practical question is whether reconstruction changes conclusions and in which direction. Finally, sensitivity to the graph construction should be reported, since the neighbourhood definition determines the amount of smoothing and therefore every result.

**Key points:** held-out measured locations scored against real values as the primary non-circular check; stratify by interior versus boundary since interiors dominate pooled figures, and by expression level given predicted dilution; a tuned plain-smoothing baseline on every comparison as the hypothesis to displace; null controls with pattern-free genes or permuted locations verifying autocorrelation statistics stay at null; seeded rare signals at known positions measuring survival; downstream conclusions compared on raw versus reconstructed; graph-construction sensitivity since neighbourhood size sets the smoothing.

</details>

**Q6.** How does this relate to expression imputation methods like MAGIC?

<details>
<summary>Show answer & key points</summary>

**Answer.** They are the same operation on different graphs, and the same critique applies to both. Expression imputation for dissociated single-cell data shares information between cells that are neighbours in a molecular similarity graph, on the reasoning that similar cells should have similar expression and that observed zeros are largely technical. Spatial reconstruction shares information between locations that are neighbours in a spatial graph, on the reasoning that nearby tissue is similar. In both cases the method averages over a constructed neighbourhood, in both cases the justification is a homophily assumption, and in both cases the characteristic hazard is circularity: imputing from neighbours and then discovering that neighbours are similar, or that gene-gene correlations are strong, since averaging over shared neighbours induces correlation between genes that was not in the data. The best-known concrete manifestation in the dissociated case is that imputation inflates gene-gene correlations and can create apparent co-expression, which is why downstream correlation-based analyses on imputed data are unreliable. The spatial case has the sharper version of the problem because the induced quantity, spatial autocorrelation, is precisely what spatial analyses measure. The differences are also worth stating: a spatial graph is derived from coordinates and is therefore observed rather than inferred from the data being imputed, which makes it less circular in construction than a molecular similarity graph built from the expression values themselves, though the smoothing it drives is no less circular in consequence. In both settings the recommendation is the same, namely to perform inference on raw data wherever possible and to treat imputed or reconstructed values as a visualisation aid rather than as measurements.

**Key points:** the same averaging operation on different graphs, molecular similarity versus spatial proximity, both justified by homophily; both face circularity, with dissociated imputation inflating gene-gene correlations and creating apparent co-expression; the spatial case is sharper since induced spatial autocorrelation is exactly what spatial analyses measure; a difference is that spatial graphs come from observed coordinates rather than from the data being imputed, making construction less circular though consequences equally so; the shared recommendation to infer on raw data and treat reconstruction as visualisation.

</details>

**Q7.** When is reconstruction legitimate?

<details>
<summary>Show answer & key points</summary>

**Answer.** When the downstream use does not depend on the structure the reconstruction imposed, and when the reconstruction is treated as a hypothesis rather than as data. Visualisation is the clearest legitimate case: a smoothed map is easier to look at and can guide where to examine the raw data, provided the figure is labelled as reconstructed and conclusions are not drawn from its apparent smoothness. Improving the power of an analysis that is not itself spatial can be legitimate, for instance using reconstructed values to estimate a per-cell-type average, since the quantity being estimated does not depend on spatial autocorrelation. Reconstructing depth sparsity specifically is better justified than reconstructing coverage, because it is interpolation within a measurement that was taken and rests on counting statistics rather than on an assumption about tissue organisation. And reconstruction is legitimate as hypothesis generation, where a reconstructed map suggests where to look and the claim is then confirmed on raw measurements or by an orthogonal assay. It is not legitimate to compute spatial statistics on reconstructed data and report them as properties of the tissue, to call genes spatially variable from reconstructed values, to identify domains from smoothed data without checking them against raw data, or to make claims about rare or localised populations, which smoothing erases first. The operative question is always whether the conclusion could have been produced by the reconstruction itself, and where it could, the conclusion must be re-derived on raw data before being believed.

**Key points:** legitimate when the use does not depend on imposed structure and when outputs are treated as hypotheses; visualisation with clear labelling and no conclusions from apparent smoothness; non-spatial downstream estimates such as per-cell-type averages; depth rather than coverage reconstruction, resting on counting statistics not tissue assumptions; hypothesis generation confirmed on raw data or orthogonal assays; illegitimate for spatial statistics reported as tissue properties, spatially variable gene calls, unchecked domain identification and rare-population claims; the operative test is whether the reconstruction could have produced the conclusion.

</details>

**Q8.** Why does graph construction matter especially here?

<details>
<summary>Show answer & key points</summary>

**Answer.** Because the graph defines the neighbourhood over which information is shared, so it directly sets the amount and the shape of the smoothing, which is the method's entire mechanism. A larger neighbour count or distance threshold means more averaging, which denoises more and erases more, so the parameter trades noise reduction against loss of localised signal and there is no setting that is correct independent of the question: an analysis of broad tissue domains tolerates heavy smoothing while an analysis of rare dispersed cells does not. The shape matters as much as the size, since an isotropic neighbourhood averages across boundaries, which is the failure a geometry-aware method exists to avoid, so whether edges are cut at boundaries, weighted by similarity, or informed by histology determines whether the method is genuinely geometry-aware or a smoother with extra steps. There is a further consideration specific to spatial platforms, which is that the natural neighbourhood differs between technologies with different spot spacings and resolutions, so a parameter tuned on one platform does not transfer, and results should be reported with the neighbourhood expressed in physical units rather than in neighbour counts to make comparison possible. The practical requirements follow: report sensitivity across a range of neighbourhood sizes and show which conclusions persist; report the neighbourhood in micrometres; and, since the parameter controls the strength of the very assumption under scrutiny, present results as a curve across it rather than at a single chosen value, in the same way that integration methods should present a correction-strength trade-off curve rather than one operating point.

**Key points:** the graph defines the sharing neighbourhood and therefore sets the amount and shape of smoothing, which is the whole mechanism; size trades denoising against erasure with no question-independent correct value, broad domains tolerating what rare cells do not; shape determines whether boundaries are crossed, so edge cutting, similarity weighting or histology informing decides whether geometry-awareness is real; neighbourhoods differ between platforms by spot spacing so parameters do not transfer and should be reported in physical units; report sensitivity curves across neighbourhood size rather than a single value, as with correction-strength curves in integration.

</details>

**Q9.** What is the general lesson across the site's imputation methods?

<details>
<summary>Show answer & key points</summary>

**Answer.** That every method filling in unmeasured values does so by assuming the unmeasured resembles something measured, and that this assumption determines both where the method works and where it fails, in a consistent and predictable direction. Epigenomic imputation predicts a biosample's unmeasured assays from its measured ones and from similar biosamples, so it predicts that a biosample resembles its neighbours and systematically under-represents whatever is unique about a poorly profiled one. Virtual staining predicts an unmeasured protein marker from the measured panel, so it works for markers correlated with the panel and fails for independent ones, which includes therapeutic targets whose expression is the question precisely because it is not implied by anything else. Spatial reconstruction predicts a location's expression from its neighbours, so it works in homogeneous interiors and fails at boundaries and for rare localised signals. Virtual populations reproduce the training distribution, so they are faithful in the bulk and unreliable in rare subgroups. In every case the method is most reliable where it is least needed and least reliable where it would be most valuable, because what is predictable is what is already implied by what was measured. The practical consequences are uniform: state the assumption explicitly, evaluate where it should fail rather than on aggregate, report performance stratified by distance from the measured regime, treat filled values as hypotheses rather than measurements, and never compute a statistic on filled data that measures the quantity the filling imposed.

**Key points:** all such methods assume the unmeasured resembles something measured, which determines success and failure in a consistent direction; epigenomic imputation under-represents what is unique about poorly profiled biosamples; virtual staining fails on markers independent of the panel, including the therapeutic targets of interest; spatial reconstruction fails at boundaries and on rare localised signals; virtual populations fail in rare subgroups; the uniform principle that reliability is inverse to need, since what is predictable is already implied; the uniform remedies of stating assumptions, evaluating where they fail, stratifying by distance from the measured regime, treating values as hypotheses, and never measuring the imposed quantity.

</details>
