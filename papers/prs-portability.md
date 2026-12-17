# Polygenic Risk Scores and the Portability Problem

**Paper:** Levi et al., "PRANA: A Deep Learning Method for Adapting Polygenic Risk Scores to Diverse Ethnic Groups", medRxiv (2026), read alongside PRS-CSx, PROSPER, CT-SLEB and MUSSEL as the multi-ancestry baselines, and the polygenic transcriptome risk score (PTRS) as an alternative framing.
**Lecture link:** L2 Genomic variation — the clinical endpoint of [GWAS](course/week02.md). Compare [Brain enhancer caQTLs](papers/brain-caqtl.md) and [EpiMap](papers/epimap.md) for variant-to-function; [stable Cox](papers/stable-cox.md) and [SurvBoard](papers/survboard.md) for clinical prediction; [week 12](course/week12.md).
**Keywords:** polygenic risk score, PRS, portability, ancestry, genetic distance, linkage disequilibrium, allele frequency, GWAS bias, PRS-CSx, PROSPER, CT-SLEB, PRANA, transfer learning, health equity, PTRS, local ancestry, clinical translation

> **🔑 INPUT → OUTPUT**
>
> | | Specification |
> |---|---|
> | **Input** | An individual's genotype, plus **GWAS summary statistics** for a trait |
> | **Output** | A single number: the **weighted sum of risk alleles**, used to stratify individuals by genetic liability |
> | **The problem** | A score trained in one ancestry **performs worse in others**, with performance declining as **genetic distance** from the training population increases |
> | **The scale of it** | Around **78 %** of individuals in GWAS catalogues are of European ancestry; roughly 11 % Asian; about 4 % all other ancestries combined |
> | **PRANA's approach** | Learn **ancestry-specific transformations of an existing PRS** rather than fitting a separate optimised model per ancestry |

> **TL;DR.** A polygenic score is the simplest possible genomic predictor — a weighted sum — and it is the one that has come closest to clinical deployment. It is also the clearest case on this site of a model that **fails systematically on the populations least represented in its training data**, and the failure is not fixable by better modelling alone, because its causes include the allele frequencies and linkage structure of the target population itself.

> **🧭 HOW TO USE THIS.** The bridge from [week 2's GWAS material](course/week02.md) to clinical prediction, and the site's canonical **distribution-shift-with-equity-consequences** case. Be ready to (i) decompose the causes of non-portability, (ii) say why it is not only a sample-size problem, (iii) place the multi-ancestry methods, and (iv) say what a transformation-learning approach can and cannot fix.

---

## 1. What a PRS is, and why it is fragile

🧮 **Construction.** From a GWAS, take each variant's effect estimate; adjust for the fact that nearby variants are correlated (linkage disequilibrium); then score an individual as $\sum_j \hat\beta_j g_{ij}$ over variants $j$, where $g_{ij}$ is their genotype. Methods differ chiefly in how they shrink and how they handle LD.

⚖️ **The fragility is structural, not incidental.** A GWAS almost never identifies the causal variant: variants are inherited in LD blocks, so the associated variant is typically a **tag** for a haplotype containing the causal base ([week 2](course/week02.md)). A score built on tags therefore depends on the **tagging relationship holding in the target population** — and LD structure differs between populations. **The score's weights encode the correlation structure of the population it was trained in.**

---

## 2. Decomposing non-portability

| Cause | Mechanism | Fixable by more data? |
|---|---|---|
| **LD differences** | The tag–causal correlation differs, so a tag's effect size does not transfer even when the causal effect is identical | Partly — fine-mapping to causal variants would remove it |
| **Allele frequency differences** | A variant common in one population may be rare or absent in another, so its contribution to variance differs or vanishes | No — this is a property of the population |
| **Causal effect heterogeneity** | The true effect may genuinely differ, through gene–gene or gene–environment interaction | No |
| **Environmental and social differences** | Exposures, healthcare access and measurement differ between cohorts, so the same genetic liability maps to different observed risk | No — not a genetic problem at all |
| **Discovery sample size** | Non-European GWAS are smaller, so effect estimates are noisier | **Yes** |
| **Phenotype definition differences** | The trait is ascertained differently across cohorts | Partly |

⚖️ **The decomposition is the point.** Only the last two shrink with more data. The first four are properties of populations and environments, which is why a recent review concludes that **reduced portability is a multidimensional problem that cannot be solved by ancestry-aware modelling alone** — and why "just collect more diverse data", while necessary, is not sufficient.

🧮 **The empirical shape.** Performance declines **continuously with genetic distance** between training and target population, rather than dropping in discrete steps at ancestry-group boundaries. That matters methodologically: it means ancestry labels are a coarse proxy for the underlying quantity, and that individuals of admixed ancestry are poorly served by any method that assigns them to a category.

---

## 3. The methods

| Method | Approach |
|---|---|
| **PRS-CSx** | Integrates **summary statistics across ancestries** jointly, sharing information while allowing ancestry-specific effects — the landmark demonstration that cross-ancestry integration improves portability. Does not explicitly model **local ancestry** |
| **PROSPER** | Ensemble of penalised regressions trained across ancestries |
| **CT-SLEB** | Clumping-and-thresholding plus empirical Bayes plus **super learning** — scalable, improves non-European prediction, but still depends on ancestry-specific discovery data |
| **PTRS** | Scores on **predicted transcript levels** rather than SNPs, on the hypothesis that gene-level effects are more conserved across populations than tag-SNP effects |
| **PRANA** | Learns **ancestry-specific transformations of an existing PRS**, adapting one score rather than fitting a separate optimised model per ancestry |

⚖️ **PTRS is the conceptually interesting one** because it attacks the LD cause directly: if the score is computed on predicted expression rather than on tag SNPs, then the quantity being summed is one step closer to the mechanism, and mechanisms are more conserved than correlation structures. The cost is that it depends on expression-prediction models which are themselves trained in a specific population — so the portability problem is displaced rather than removed.

⚖️ **PRANA's framing is an admission as much as a method.** Adapting an existing European-derived score is the right engineering response to the fact that the European GWAS is the only one large enough to estimate effects well. But **it inherits whatever the source score got wrong**, and it cannot recover signal from variants that are absent or rare in the source population — which is exactly where ancestry-specific biology would show up. It raises the floor; it does not change which population the score is fundamentally about.

---

## 4. Why deep learning has struggled here

🧮 The PRANA authors name the conditions plainly: **datasets are high-dimensional and sparse, signals are polygenic, and training cohorts are small** compared with domains where deep learning succeeds. Millions of variants, hundreds of thousands of individuals at best, and effect sizes so small that the signal is spread almost uniformly across the genome.

⚖️ **This is the regime where a linear model is hard to beat**, and the same conclusion appears in [survival analysis](course/week12.md), where regularised Cox models frequently match deep ones because events are few relative to features. The honest summary: **the polygenic signal is close to additive, so there is little non-linearity for a network to find**, and what gains exist come from handling ancestry structure rather than from modelling interactions.

---

## Limitations

- **Portability is multi-causal**, and most causes are not statistical.
- **Ancestry labels are a coarse proxy** for genetic distance, and admixed individuals are poorly served by categorical approaches.
- **Environmental and healthcare confounding** is inseparable from genetic effects in cohort comparisons.
- **Adapting a European score cannot recover ancestry-specific signal** absent from the source.
- **Clinical use raises equity concerns directly**: deploying a score that performs worse in some populations can widen rather than narrow health disparities.
- **Fine-mapping would help most** but requires large, diverse cohorts and functional data — the expensive route.

---

## Understanding questions

**Q1.** Decompose the causes of PRS non-portability, and say which more data would fix.

<details>
<summary>Show answer & key points</summary>

**Answer.** Six causes can be distinguished. Linkage disequilibrium differences: a genome-wide association study almost never identifies the causal variant, since variants are inherited in correlated blocks and the associated variant is usually a tag for a haplotype containing the causal base, so a score built on tags depends on the tag-to-causal correlation holding in the target population, and that correlation structure differs between populations. Allele frequency differences: a variant that is common in the discovery population may be rare or absent in the target, so its contribution to variance differs or disappears entirely. Causal effect heterogeneity: the true effect may genuinely differ between populations through interaction with other variants or with environment. Environmental and social differences: exposures, healthcare access and measurement practice differ between cohorts, so the same genetic liability maps to different observed risk, which is not a genetic phenomenon at all. Discovery sample size: non-European association studies are smaller, so the effect estimates themselves are noisier. Phenotype definition: traits are ascertained differently across cohorts. Of these, only sample size shrinks reliably with more data, and phenotype harmonisation partly so. Linkage structure, allele frequencies and effect heterogeneity are properties of populations and would persist however many individuals were sequenced, while environmental differences are not addressable by genetics at all. Fine-mapping to causal variants would remove the linkage cause specifically, because a causal variant's effect should transfer where the mechanism is shared, but fine-mapping requires large diverse cohorts and functional data and is therefore the expensive route. The summary that follows, and that recent reviews state, is that reduced portability is multidimensional and cannot be solved by ancestry-aware modelling alone.

**Key points:** linkage disequilibrium differences, since GWAS identifies tags rather than causal variants and the tag-to-causal correlation differs between populations; allele frequency differences making variants rare or absent in the target so contributions change or vanish; genuine causal effect heterogeneity through gene-gene or gene-environment interaction; environmental and social differences in exposure, healthcare access and measurement mapping the same liability to different observed risk, which is not genetic; smaller non-European discovery samples giving noisier estimates; and differing phenotype definitions; only sample size reliably shrinks with more data, with phenotype harmonisation partly so, while linkage structure, frequencies and heterogeneity are population properties persisting at any sample size and environmental differences are outside genetics; fine-mapping to causal variants would remove the linkage cause since mechanism should transfer, but needs large diverse cohorts and functional data; hence portability being multidimensional and unsolvable by ancestry-aware modelling alone.

</details>

**Q2.** Why does performance decline continuously with genetic distance rather than in steps at ancestry boundaries, and why does that matter?

<details>
<summary>Show answer & key points</summary>

**Answer.** Because the quantity that actually governs transfer is the similarity of allele frequencies and linkage structure between the discovery and target populations, and that similarity varies continuously across human genetic variation rather than partitioning into discrete groups. Human populations are related by continuous demographic history with gene flow, so allele frequencies and haplotype structures change gradually with geographic and genealogical distance, and ancestry categories are administrative summaries imposed on that continuum rather than natural divisions within it. Empirically, score performance declines in proportion to the genetic distance between training and target populations, which is what one would expect if the mechanism is the degradation of tagging relationships and the shifting of frequencies. This matters for three reasons. First, methodologically, it means ancestry labels are a coarse proxy for the quantity of interest, so conditioning a method on a label discards information that a continuous measure such as a principal component position or a genetic distance would retain. Second, it means individuals of admixed ancestry are poorly served by any approach that assigns each person to one category, since their genome is a mosaic whose segments have different ancestral origins and therefore different tagging relationships, which is precisely the local-ancestry information that a prominent multi-ancestry method is noted as not explicitly modelling. Third, it means that reporting performance by ancestry group conceals within-group variation, so a score reported as working in a group may work poorly for individuals at that group's genetic periphery, and the honest reporting unit is performance as a function of genetic distance rather than a table of group-wise figures.

**Key points:** transfer is governed by similarity of allele frequencies and linkage structure, which varies continuously since populations are related by continuous demographic history with gene flow, making ancestry categories administrative summaries imposed on a continuum; performance declines in proportion to genetic distance, as expected if tagging degradation and frequency shift are the mechanism; it matters methodologically because labels are a coarse proxy and conditioning on them discards information a continuous measure such as principal component position would retain; it matters for admixed individuals, whose genomes are mosaics with segment-specific ancestral origins and therefore tagging relationships, which is the local-ancestry information a prominent multi-ancestry method does not explicitly model; and it matters for reporting, since group-wise performance conceals within-group variation so scores may fail at a group's genetic periphery, making performance as a function of genetic distance the honest unit.

</details>

**Q3.** What is the conceptual appeal of scoring on predicted transcript levels rather than SNPs, and what does it cost?

<details>
<summary>Show answer & key points</summary>

**Answer.** The appeal is that it attacks the linkage cause of non-portability directly. A conventional score sums over tag variants, and a tag's effect is a product of the causal effect and the correlation between tag and causal variant, so it transfers only where that correlation is preserved. A transcriptome-based score instead sums over predicted expression levels of genes, which moves the summed quantity one step along the causal chain, from a correlate of a causal variant to an estimate of the mechanism through which the variant acts. The underlying hypothesis is explicit in that literature, namely that the role of genes on traits is conserved across populations even where the variants tagging them are not, so a score defined on gene-level quantities should travel better than one defined on haplotype correlations. The cost is that the gene-level quantities are not measured but predicted, and the models that predict expression from genotype are themselves trained in a particular population, so they inherit exactly the same linkage and frequency dependencies the approach was meant to escape. A prediction model fitted in European cohorts estimates expression from variants that tag regulatory effects in European linkage structure, and applying it to another population reintroduces the problem at the prediction step rather than the scoring step. The portability problem is therefore displaced rather than removed, and whether the displacement helps is an empirical question about whether expression prediction transfers better than trait association does. Two further costs are that prediction accuracy for expression is modest for most genes, which adds noise, and that restricting to genes with usable prediction models discards variants acting through mechanisms other than steady-state transcript abundance.

**Key points:** the appeal is attacking the linkage cause directly, since a conventional score sums tag variants whose effects are the product of causal effect and tag-causal correlation and so transfer only where that correlation holds, whereas summing predicted gene expression moves the quantity a step along the causal chain from correlate to mechanism; the explicit hypothesis is that genes' roles on traits are conserved across populations even where tagging variants are not, so gene-level scores should travel better; the cost is that expression is predicted not measured, and prediction models are themselves trained in one population so they inherit the same linkage and frequency dependencies, with a European-fitted model estimating expression from variants tagging regulatory effects in European linkage structure, reintroducing the problem at the prediction step; portability is displaced rather than removed, and whether that helps is empirical; further costs are modest expression-prediction accuracy for most genes, adding noise, and exclusion of variants acting other than through steady-state transcript abundance.

</details>

**Q4.** What can an approach that learns ancestry-specific transformations of an existing score fix, and what can it not?

<details>
<summary>Show answer & key points</summary>

**Answer.** It can fix miscalibration and systematic distortion of an existing score in a new population. If a European-derived score ranks individuals of another ancestry in roughly the correct order but with a compressed spread, a shifted mean, or a non-linear relationship between score and risk, then a learned transformation can correct those, restoring calibration and recovering some of the lost discrimination without requiring a new association study. It is also the right engineering response to the field's actual situation, since the European study is for many traits the only one large enough to estimate effects precisely, so adapting that score uses the best available estimates rather than discarding them for noisier ancestry-specific ones, and it avoids fitting one optimised model per ancestry, which multiplies data requirements across groups that are already underpowered. What it cannot do is recover information that is not in the source score. A variant that is rare or absent in the discovery population contributes nothing to the source score, so no transformation of that score can represent its effect in a population where it is common, and that is exactly where ancestry-specific biology would be visible. Likewise, where the tagging relationship has broken down so that a tag carries no information about the causal variant in the target population, the corresponding contribution is noise rather than signal and transformation cannot restore it, nor can it correct genuine heterogeneity in causal effects. The honest characterisation is that the method raises the floor while leaving the score fundamentally about the population it was derived in, which is why it is as much an acknowledgement of the data situation as a solution to it.

**Key points:** it can fix miscalibration and systematic distortion, correcting compressed spread, shifted mean or non-linear score-to-risk relationships to restore calibration and recover some discrimination without a new association study; it is the right engineering response since the European study is often the only one powered to estimate effects precisely, so adapting it uses the best estimates rather than noisier ancestry-specific ones and avoids per-ancestry models that multiply data requirements across already-underpowered groups; it cannot recover information absent from the source, since variants rare or absent in discovery contribute nothing and no transformation can represent their effect where they are common, which is exactly where ancestry-specific biology appears; it cannot restore contributions whose tagging relationship has broken down, which are noise rather than signal, nor correct genuine causal effect heterogeneity; honestly it raises the floor while leaving the score about its source population, making it as much an acknowledgement of the data situation as a solution.

</details>

**Q5.** Why has deep learning added relatively little here?

<details>
<summary>Show answer & key points</summary>

**Answer.** Because the regime is almost the opposite of the one in which deep learning excels, and because the signal appears to be close to additive. The data is high-dimensional and sparse, with millions of variants per individual; the cohorts are small by the standards of domains where deep learning succeeded, with hundreds of thousands of individuals at best against the millions of examples used elsewhere; and the signal is polygenic, meaning that effect sizes are individually tiny and spread almost uniformly across the genome rather than concentrated in a few learnable features. In that setting a flexible model has enormous capacity relative to the information available and overfits, while a linear model with appropriate shrinkage is close to the correct inductive bias, because the quantity being estimated genuinely is approximately a weighted sum. The deeper point is that the non-linearity a network would exploit may largely not be there: for most complex traits, additive models capture the bulk of heritability attributable to common variants, and interaction effects, though real, have been hard to detect reliably at the scale of available cohorts. Where learned models have helped is not in modelling interactions between variants but in handling population structure, which is a different problem with a different shape. The same pattern recurs in survival analysis on this site, where regularised linear Cox models frequently match or beat deep survival models because events are few relative to features, and benchmarking studies find added modalities and added capacity failing to improve concordance over simpler baselines. The general lesson is that model capacity should be chosen from the ratio of information to parameters and from whether the target function is plausibly non-linear, not from what is available.

**Key points:** the regime inverts deep learning's conditions, with millions of variants per individual, cohorts of at most hundreds of thousands against millions of examples elsewhere, and polygenic signal of individually tiny effects spread almost uniformly rather than concentrated in learnable features; flexible models therefore have capacity far exceeding available information and overfit while shrunk linear models hold nearly the correct inductive bias, since the estimand genuinely is approximately a weighted sum; more deeply, the non-linearity may largely be absent, since additive models capture most common-variant heritability for complex traits and interactions, though real, are hard to detect reliably at available cohort sizes; learned models have helped with population structure rather than variant interactions, a differently shaped problem; the pattern recurs in survival analysis where regularised Cox matches deep models given few events relative to features and added capacity fails to improve concordance; the lesson is to choose capacity from the information-to-parameter ratio and the plausibility of non-linearity rather than from availability.

</details>

**Q6.** Why is this an equity problem and not only a technical one?

<details>
<summary>Show answer & key points</summary>

**Answer.** Because the failure is systematically aligned with who is least represented in the data, and because deployment converts that statistical failure into unequal clinical benefit. Roughly three-quarters of individuals in association study catalogues are of European ancestry, with about a tenth Asian and only a few per cent from all other ancestries combined, so the populations for which scores work best are the populations already best served by research infrastructure, and those for which they work worst are populations with existing disparities in healthcare access and outcomes. If a score is used to prioritise screening, to set treatment thresholds or to allocate preventive intervention, then a score that discriminates risk well in one group and poorly in another delivers the benefit of precision medicine unequally, which can widen rather than narrow existing disparities even though no component of the system is intended to discriminate. The problem is sharpened by the fact that a score's reduced performance is often not visible at the point of use, since an individual's score is a number without an attached confidence that reflects their genetic distance from the discovery population, so clinicians may apply it with unwarranted uniform confidence. This is why the literature frames diversity in genomic datasets as a requirement for equitable precision medicine rather than as a methodological nicety, and why reporting performance as a function of genetic distance matters practically: it would make the limitation visible where decisions are taken. It also explains why adapting an existing European-derived score, while the correct engineering response to current data, is not an adequate long-term answer, since it leaves the underlying asymmetry in whose biology the score represents.

**Key points:** the failure aligns with who is least represented, since about three-quarters of catalogue participants are European, a tenth Asian and a few per cent all others, so scores work best for populations already best served by research infrastructure and worst for those with existing healthcare disparities; deployment converts statistical failure into unequal clinical benefit, since using scores to prioritise screening, set thresholds or allocate prevention delivers precision unevenly and can widen disparities though nothing is intended to discriminate; the problem sharpens because reduced performance is invisible at the point of use, a score being a number without confidence reflecting genetic distance from discovery, so clinicians may apply it with unwarranted uniform confidence; hence diversity framed as a requirement for equitable precision medicine rather than a methodological nicety, and hence the practical value of reporting performance against genetic distance to make the limitation visible where decisions are made; and hence adapting a European score being correct engineering but an inadequate long-term answer, leaving the asymmetry in whose biology is represented.

</details>

**Q7.** How does the tag-versus-causal distinction connect this page to the sequence-model pages?

<details>
<summary>Show answer & key points</summary>

**Answer.** Through the shared recognition that an association signal localises a haplotype rather than a base, and that most of the work in going from association to mechanism consists of resolving which variant within the block actually acts and through what. A polygenic score sidesteps that question deliberately: it sums over tags without caring which is causal, which is what makes it buildable from summary statistics alone and also what makes it population-specific, since the tagging correlations it implicitly relies on do not transfer. The sequence-model literature attacks the same gap from the other side, by predicting the molecular consequence of a specific variant, whether on transcription factor binding, chromatin accessibility, three-dimensional contact or expression, which is in effect a computational approach to fine-mapping: a model that scores each variant in a block for functional effect can nominate the causal one, and because its prediction depends on the sequence rather than on population correlation structure, a correctly identified causal effect should transfer across populations where the mechanism is shared. That is the strongest practical argument for the whole sequence-to-function programme and the clearest link between the two literatures. Two cautions attach. Sequence models are trained on measurements from particular cell types and particular reference genomes, and their own generalisation to variants far from the training distribution is exactly what the variant-effect evaluation pages question, so they are not an oracle for fine-mapping. And fine-mapping fixes only the linkage cause of non-portability; allele frequency differences, genuine effect heterogeneity and environmental differences would remain even with perfect causal resolution.

**Key points:** both recognise that association localises a haplotype rather than a base, and that association-to-mechanism work is resolving which variant acts and how; polygenic scores deliberately sidestep it by summing tags without identifying causal variants, which makes them buildable from summary statistics alone and simultaneously population-specific since the implicit tagging correlations do not transfer; sequence models attack the same gap from the other side by predicting a specific variant's molecular consequence on binding, accessibility, contact or expression, which is computational fine-mapping, nominating the causal variant and, because prediction depends on sequence rather than population correlation, transferring where the mechanism is shared; this is the strongest practical argument for the sequence-to-function programme and the clearest link between the literatures; cautions are that sequence models are trained on particular cell types and reference genomes with their own out-of-distribution generalisation under question, so they are no oracle, and that fine-mapping fixes only the linkage cause, leaving frequency differences, effect heterogeneity and environment.

</details>
