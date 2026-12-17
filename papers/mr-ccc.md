# MR-CCC: Mendelian Randomisation for Causal Cell–Cell Communication

**Paper:** "MR-CCC: Bayesian Mendelian Randomization for Causal Cell–Cell Communication", arXiv (2026).
**Lecture link:** L2/L10–L11 — connects [eQTLs](course/week02.md) to [cell–cell communication](papers/cellwhisper.md). Compare [Brain enhancer caQTLs](papers/brain-caqtl.md), [ABC and CRISPRi](papers/abc-crispri.md) for causal grounding; [NicheCompass](papers/nichecompass.md).
**Keywords:** Mendelian randomisation, instrumental variables, cis-eQTL, causal inference, cell-cell communication, ligand-receptor, confounding, Bayesian hierarchical model, interaction term, invalid instruments, pleiotropy, sensitivity analysis, association versus causation

> **🔑 INPUT → OUTPUT**
>
> | | Specification |
> |---|---|
> | **The diagnosis** | Communication is inferred from ligand–receptor **co-expression**, an **associational paradigm** that cannot distinguish causal signalling from **shared regulation or unmeasured confounding** |
> | **The instrument** | **cis-eQTLs** for ligand and receptor expression — genetic variants that perturb expression and are assigned at conception |
> | **The model** | A **Bayesian Mendelian randomisation** framework modelling **receptor-modulated ligand effects** through an **interaction term** |
> | **Scale reported** | ~20 cell-type pairs, 836 ligand–receptor–pathway triplets |
> | **Reported honestly** | A full sensitivity analysis of the representation choice, including a permutation test of whether selecting the representation against ligand expression inflates false positives |

> **TL;DR.** [CellWHISPER](papers/cellwhisper.md) fixes the *spatial* confound by building architecture into the null. MR-CCC attacks the *causal* confound instead: co-expression can arise from shared upstream regulation, so it uses **genetic variants as instruments** — nature's randomised experiment — to ask whether ligand expression *causes* a response rather than merely accompanying it.

> **🧭 HOW TO USE THIS.** The site's clearest application of **instrumental variables** to a genomics problem, and the complement to spatial-null approaches. Be ready to (i) state the three instrumental-variable assumptions, (ii) explain why a cis-eQTL is a plausible instrument, (iii) say what the interaction term encodes, and (iv) say where the assumptions break in this setting.

---

## 1. Why co-expression cannot establish causation

🧮 **The three explanations for ligand–receptor co-expression:**

| Explanation | Mechanism |
|---|---|
| **Causal signalling** | The ligand engages the receptor and produces a response — the hypothesis |
| **Shared regulation** | An upstream factor drives both the ligand in one cell and the receptor in another, so they co-vary without interacting |
| **Confounding** | An unmeasured common cause — tissue state, inflammation, hypoxia, proliferation — raises both |

⚖️ **Spatial methods cannot separate these**, however good their null. [CellWHISPER's permutation](papers/cellwhisper.md) removes the *architectural* explanation for co-localisation, which is a real and important achievement, but a co-localisation that survives it may still be shared regulation: two cell types responding to the same signal will co-express correlated programmes wherever they are adjacent, and no spatial null removes that. **Architecture and confounding are different confounds and need different remedies.**

---

## 2. Instrumental variables, and why a cis-eQTL qualifies

🧮 **The logic.** To establish that X causes Y when confounding is suspected, find a variable Z that affects X, is unrelated to the confounders, and affects Y only through X. Then the association between Z and Y can only arise via X, so the causal effect is identified.

🧮 **The three assumptions:**

| Assumption | Statement | Why a cis-eQTL is plausible |
|---|---|---|
| **Relevance** | Z genuinely affects X | A cis-eQTL is *defined* by its association with the gene's expression |
| **Independence** | Z is independent of confounders of X and Y | **Genotype is assigned at conception**, before any of the tissue states that confound expression — this is the whole appeal of Mendelian randomisation |
| **Exclusion restriction** | Z affects Y only through X | The weakest assumption: a variant may affect the outcome through **another gene** (pleiotropy) |

⚖️ **"Nature's randomised trial" is the standard phrase and is partly earned.** Meiosis randomises alleles within families, so genotype is not caused by tissue state, inflammation or disease, which eliminates reverse causation and most confounding by the environment at a stroke. What it does not eliminate is **pleiotropy** — a variant in a regulatory region may affect several genes, and if one of those others influences the outcome, the exclusion restriction fails and the estimated effect is biased. The paper's own analysis notes this directly: in its null row, **invalid instruments still act on the outcome, so its rejections are false positives caused by the violation.**

---

## 3. The interaction term

🧮 **What it encodes.** Signalling is not simply "more ligand, more response": a ligand can only act where the receptor is present. The model therefore represents **receptor-modulated ligand effects** through an interaction term, so the effect of ligand expression on the outcome depends on receptor expression in the receiving cell.

⚖️ **Why this is the right functional form, and why it raises the statistical bar.** It is right because the interaction *is* the biology — the hypothesis "this is signalling" is precisely the claim that the ligand's effect is conditional on the receptor, and a main-effects model would be consistent with the ligand acting through any route. It raises the bar because **interaction effects need far more data than main effects** to detect at the same power, and because an instrument for an interaction effectively requires instruments for both components. This is why the reported scale — around twenty cell-type pairs and several hundred triplets — is modest, and the modesty should be read as a consequence of the rigour rather than a shortcoming.

---

## 4. The sensitivity analysis is the exemplary part

⚖️ The work reports a full sensitivity analysis of how the ligand–receptor representation is chosen, **including a permutation test of whether selecting the representation against ligand expression inflates false positives**. That is a check on the method's own analyst degrees of freedom: a choice made by looking at the data can introduce selection bias, and rather than assert that the choice is innocuous, the authors test it. **This is the standard the [TCR](papers/tcr-generalization.md) and [deconvolution](papers/deconvolution-benchmark.md) literatures ask for and rarely get**, and it is worth citing for the practice as much as for the result.

---

## Limitations

- **Pleiotropy breaks the exclusion restriction**, and the paper shows invalid instruments producing false positives in the null.
- **Weak instruments bias toward the confounded association**, and eQTL effects on individual genes are often small.
- **Population-scale genotype plus expression data is required**, which restricts the method to cohorts with both — a much smaller set than the tissues where communication is of interest.
- **cis-eQTLs are cell-type-specific and context-specific**, so an instrument valid in one cell type may be irrelevant in another.
- **Interaction effects demand large samples**, limiting the number of testable triplets.
- **Linkage disequilibrium** means an instrument tags a haplotype, reintroducing the [fine-mapping problem](papers/prs-portability.md).
- **Not peer reviewed** at the time of writing.

---

## Understanding questions

**Q1.** Why can co-expression not establish causal communication, even with a perfect spatial null?

<details>
<summary>Show answer & key points</summary>

**Answer.** Because co-expression has three possible explanations and a spatial null only removes one of them. The hypothesis is causal signalling, in which the ligand engages the receptor and produces a response. The second explanation is shared regulation, in which some upstream factor drives expression of the ligand in one cell type and of the receptor in another, so the two co-vary without interacting at all. The third is confounding by an unmeasured common cause such as tissue state, inflammation, hypoxia or proliferation, which can raise both. A spatial permutation control of the kind that preserves cell-type expression and cell-type placement while randomising within-type arrangement removes the architectural explanation for co-localisation, which is a genuine and substantial achievement since architecture is the dominant source of false positives, but it does not touch the other two. Two cell types responding to the same systemic signal will co-express correlated programmes wherever they are adjacent, and that correlation survives any permutation that preserves each type's expression profile, because the correlation is in the profiles themselves rather than in the arrangement. The structural point is that architecture and confounding are distinct confounds operating at different levels, the first spatial and the second regulatory, so they require different remedies: the spatial confound is handled by the null's construction, while the regulatory confound requires either measurement of the confounder, which is generally impossible since the relevant states are unmeasured, or an instrument that is independent of it, which is the route taken here.

**Key points:** co-expression has three explanations and a spatial null removes only one; the hypothesis is causal signalling with ligand engaging receptor and producing a response; shared regulation has an upstream factor driving ligand in one type and receptor in another so they co-vary without interacting; confounding by unmeasured common causes such as tissue state, inflammation, hypoxia or proliferation raises both; a permutation preserving type expression and placement while randomising within-type arrangement removes the architectural explanation, the dominant false-positive source, but leaves the other two, since types responding to a shared systemic signal co-express correlated programmes wherever adjacent and that correlation lies in the profiles rather than the arrangement, surviving any profile-preserving permutation; architecture and confounding are distinct confounds at spatial and regulatory levels needing different remedies, the first handled by null construction and the second by measuring the confounder, generally impossible, or by an instrument independent of it.

</details>

**Q2.** State the three instrumental-variable assumptions and assess each for a cis-eQTL.

<details>
<summary>Show answer & key points</summary>

**Answer.** Relevance requires that the instrument genuinely affects the exposure, and it holds close to by definition for a cis-eQTL, since such a variant is identified precisely by its association with the expression of the nearby gene; the practical caveat is strength rather than validity, because effects on individual genes are often small and a weak instrument biases the estimate toward the confounded observational association while inflating its variance. Independence requires that the instrument is unrelated to the confounders of the exposure-outcome relationship, and this is where Mendelian randomisation earns its appeal, because genotype is assigned at conception by the random segregation of alleles at meiosis, long before any of the tissue states that confound expression, so the instrument cannot be caused by inflammation, hypoxia, disease status or treatment, which removes reverse causation and most environmental confounding at a stroke; the residual threat is population stratification, where ancestry correlates with both genotype and outcome, which is handled by adjustment or within-family designs. The exclusion restriction requires that the instrument affects the outcome only through the exposure, and this is the weakest of the three, because a regulatory variant frequently affects more than one gene, so if any other affected gene influences the outcome the restriction fails and the estimate is biased by that pleiotropic path. The paper does not conceal this, reporting that in its null condition invalid instruments still act on the outcome so that its rejections there are false positives caused by the violation. A further complication specific to genomics is linkage disequilibrium, which means an instrument tags a haplotype rather than being the causal base, so the exclusion restriction must hold for everything on that haplotype.

**Key points:** relevance, that the instrument affects the exposure, holds nearly by definition for a cis-eQTL identified by association with the gene's expression, with strength rather than validity the caveat since small effects make weak instruments that bias toward the confounded association and inflate variance; independence, that the instrument is unrelated to exposure-outcome confounders, is where Mendelian randomisation earns its appeal since genotype is assigned at conception by random meiotic segregation before any confounding tissue state, so it cannot be caused by inflammation, hypoxia, disease or treatment, removing reverse causation and most environmental confounding, with population stratification the residual threat handled by adjustment or within-family designs; the exclusion restriction, that the instrument affects the outcome only through the exposure, is weakest since regulatory variants often affect several genes and any other affecting the outcome biases the estimate pleiotropically, as the paper's null shows invalid instruments producing false positives; linkage disequilibrium compounds it since an instrument tags a haplotype so the restriction must hold for everything on it.

</details>

**Q3.** What does the interaction term encode, and why does it raise the statistical bar?

<details>
<summary>Show answer & key points</summary>

**Answer.** It encodes the conditionality that makes signalling signalling. The hypothesis is not that more ligand produces more response in general, but that the ligand acts through its receptor, so its effect should be present where the receptor is expressed and absent where it is not. Representing receptor-modulated ligand effects through an interaction term states exactly that: the effect of ligand expression on the outcome depends on receptor expression in the receiving cell. This is the right functional form because a main-effects model, in which ligand and receptor each contribute additively, would be consistent with the ligand influencing the outcome by some entirely different route, and would therefore fail to distinguish the hypothesis from its alternatives even if every causal assumption held. It raises the statistical bar for two reasons. First, interaction effects require substantially more data than main effects to detect at comparable power, because the quantity estimated is a difference between slopes rather than a slope, so its standard error is larger and the effective sample size is governed by the number of observations in the cells of the design where both components vary. Second, instrumenting an interaction is harder than instrumenting a main effect, since valid identification effectively requires instruments for both components and for their product, which multiplies the assumptions that must hold simultaneously. These two facts together explain why the reported scale is modest, around twenty cell-type pairs and several hundred ligand-receptor-pathway triplets, and that modesty should be read as a consequence of the rigour rather than as a shortcoming, since a method making weaker assumptions would report far more findings of far lower reliability.

**Key points:** it encodes the conditionality defining signalling, that the ligand acts through its receptor so its effect appears where the receptor is expressed and not otherwise, representing receptor-modulated ligand effects so the ligand's effect on the outcome depends on receptor expression in the receiver; it is the right form because an additive main-effects model would be consistent with the ligand acting by an entirely different route and could not distinguish the hypothesis from alternatives even under valid causal assumptions; it raises the bar because interaction effects need far more data than main effects at comparable power, estimating a difference between slopes rather than a slope with correspondingly larger standard error and effective sample size set by design cells where both components vary; and because instrumenting an interaction requires instruments for both components and their product, multiplying simultaneous assumptions; hence the modest reported scale of about twenty cell-type pairs and several hundred triplets, which reflects rigour rather than shortcoming since weaker assumptions would yield more and less reliable findings.

</details>

**Q4.** Why is the sensitivity analysis the exemplary part of this work?

<details>
<summary>Show answer & key points</summary>

**Answer.** Because it tests the method's own analyst degrees of freedom rather than asserting them away. Building the model requires choosing how to represent the ligand-receptor relationship, and that choice was made in part by examining the data, specifically by selecting the representation against ligand expression. Any choice made by looking at the data introduces the possibility of selection bias, because the analyst may, without intending to, choose the representation that produces the most findings. The disciplined response is to measure the consequence, and that is what the work does, reporting a full sensitivity analysis of the representation choice together with a permutation test of whether selecting the representation against ligand expression inflates false positives. This is exactly the practice that other literatures on this site are criticised for omitting: in receptor-antigen specificity prediction the negative-generation scheme is a buried preprocessing choice that determines the result, in deconvolution benchmarking the reference choice explains much of the apparent difference between methods, and in spatial communication inference the null's construction decides how many interactions are found. In each case a choice is made that shapes the findings and is then reported, if at all, as a methodological detail rather than examined. Reporting the sensitivity turns a potential criticism into a measured quantity, which means a reader can judge how much of the result depends on it, and it also sets a floor: a subsequent method that does not report the equivalent analysis is less interpretable than this one regardless of its headline numbers. The practice is worth citing independently of whether the findings hold up.

**Key points:** it tests the method's own analyst degrees of freedom rather than asserting them away, since building the model requires choosing a ligand-receptor representation and that choice was made partly by examining the data, specifically selecting against ligand expression, which permits selection bias because the analyst may unintentionally choose the representation yielding most findings; the disciplined response is to measure the consequence, done here through a full sensitivity analysis of the representation choice plus a permutation test of whether that selection inflates false positives; this is the practice other literatures are criticised for omitting, with negative-generation schemes buried in preprocessing in TCR prediction, reference choice explaining much between-method difference in deconvolution, and null construction deciding interaction counts in spatial communication inference, each shaping findings yet reported as a detail; reporting sensitivity converts a potential criticism into a measured quantity a reader can weigh, and sets a floor whereby later methods omitting the equivalent are less interpretable regardless of headline numbers.

</details>

**Q5.** Where do the assumptions break in this specific setting?

<details>
<summary>Show answer & key points</summary>

**Answer.** Principally at the exclusion restriction, through pleiotropy and through linkage disequilibrium. A cis-regulatory variant frequently influences more than one gene, since regulatory elements can contact several promoters and since variants altering chromatin structure can have broad local effects, so if any co-affected gene influences the outcome the variant acts on the outcome by a path that does not pass through the intended exposure and the estimate is biased, which the paper demonstrates in its null condition where invalid instruments still act on the outcome and the resulting rejections are false positives. Linkage disequilibrium compounds this, because the instrument is a tag for a haplotype rather than the causal base, so the exclusion restriction must hold for every variant on the haplotype, not merely for the one selected, which reintroduces the fine-mapping problem that pervades variant-to-function work. Beyond the exclusion restriction, instrument strength is a practical concern: effects of individual variants on individual genes are often small, and weak instruments bias estimates toward the confounded observational association precisely when that bias is least detectable. Context specificity is a further difficulty peculiar to this application, since expression quantitative trait loci are cell-type- and condition-specific, so a variant that instruments a gene's expression in one cell type may have no effect in the cell type where the signalling is hypothesised, and using an instrument discovered in bulk or in another tissue risks relevance failure. Finally, the design requires cohorts with both population-scale genotype and expression data in the relevant cell types, which is a far smaller set than the tissues and conditions where communication is biologically interesting, so the method's applicability is bounded by data availability rather than by its logic.

**Key points:** chiefly the exclusion restriction, through pleiotropy since cis-regulatory variants often affect several genes, with elements contacting multiple promoters and chromatin-altering variants acting broadly, so any co-affected gene influencing the outcome biases the estimate, as the null condition demonstrates with invalid instruments producing false positives; linkage disequilibrium compounds it since the instrument tags a haplotype so the restriction must hold for every variant on it, reintroducing fine-mapping; instrument strength is a practical concern since individual variant effects on individual genes are small and weak instruments bias toward the confounded association exactly when hardest to detect; context specificity is peculiar here since eQTLs are cell-type- and condition-specific so an instrument valid in one type may be irrelevant in the hypothesised signalling type, and bulk or cross-tissue discovery risks relevance failure; and the design needs cohorts with population-scale genotype and expression in the relevant cell types, far fewer than the tissues of interest, bounding applicability by data rather than logic.

</details>

**Q6.** How do MR-CCC and CellWHISPER complement each other?

<details>
<summary>Show answer & key points</summary>

**Answer.** They address different confounds with different instruments and are therefore complementary rather than competing. The spatial approach targets confounding by tissue architecture, which arises because cell types have characteristic expression programmes and occupy characteristic positions, so that ligand and receptor co-localise at interfaces whether or not signalling occurs; its remedy is to build the architecture into the null by permuting cell positions within cell type, preserving each type's expression and location while destroying only the specific co-localisation at issue. The causal approach targets confounding by shared regulation and unmeasured common causes, which produce correlated expression between cell types irrespective of arrangement and therefore survive any architecture-preserving permutation; its remedy is to use genetic variants as instruments, exploiting the fact that genotype is assigned at conception and cannot be caused by tissue state. Their requirements differ accordingly: the spatial method needs single-cell-resolution spatial data from one or a few tissues and can be applied wherever such data exists, while the causal method needs population-scale genotype together with expression and does not require spatial data at all, which means it cannot establish that the interacting cells were adjacent. That is the sharpest statement of the complementarity: the spatial method establishes co-localisation beyond architecture but not causation, while the causal method establishes an effect beyond confounding but not proximity. A claim supported by both is much stronger than one supported by either, and the natural programme is to use spatial inference to generate candidate quadruplets and genetic instruments to test the causal status of the most important ones, with experimental perturbation as the final arbiter.

**Key points:** they address different confounds with different instruments and are complementary; the spatial approach targets architectural confounding arising from type-characteristic expression and position putting ligand and receptor at interfaces regardless of signalling, remedied by building architecture into the null through within-type position permutation preserving expression and location while destroying only the co-localisation at issue; the causal approach targets shared regulation and unmeasured common causes producing correlated expression irrespective of arrangement and surviving architecture-preserving permutation, remedied by genetic instruments exploiting conception-time assignment that tissue state cannot cause; requirements differ, with the spatial method needing single-cell-resolution spatial data and the causal method needing population-scale genotype and expression but no spatial data, so it cannot establish adjacency; hence the sharpest complementarity, that one establishes co-localisation beyond architecture without causation and the other an effect beyond confounding without proximity; a doubly supported claim is far stronger, and the natural programme is spatial generation of candidates, genetic testing of the important ones, and experimental perturbation as arbiter.

</details>

**Q7.** What is the general lesson about association-based inference in genomics?

<details>
<summary>Show answer & key points</summary>

**Answer.** That an association is compatible with several causal structures and that identifying which one holds requires something beyond more or better association data, specifically either an intervention or a variable whose relationship to the system is known by design. The pattern recurs throughout the course. Association studies link variants to traits without naming a mechanism, and the gap is closed by expression studies, by functional prediction and ultimately by perturbation. Correlation between an enhancer's activity and a gene's expression does not establish regulation, and the ground truth that settles it comes from interference experiments that remove the element and measure the consequence. Co-expression between genes does not establish regulatory interaction, which is why network inference benchmarks find published methods performing near chance against perturbation-derived ground truth. Co-localisation of ligand and receptor does not establish signalling, for the reasons on this page. In each case the resolution is of the same two kinds: either intervene, which is the gold standard and is expensive, or find a variable that is randomised with respect to the confounders, which is what Mendelian randomisation provides by exploiting the assignment of genotype at conception. The important qualification is that the second route is not free, because it substitutes one set of assumptions for another, and the exclusion restriction in particular is untestable in general and demonstrably violated by pleiotropy in this setting. The practical conclusion is that causal claims should be labelled with the assumptions that support them, that sensitivity to those assumptions should be reported rather than asserted, and that convergent evidence from methods with non-overlapping assumptions is worth more than a stronger result from any one of them.

**Key points:** an association is compatible with several causal structures and distinguishing them needs something beyond more association data, namely an intervention or a variable whose relationship to the system is known by design; the pattern recurs with GWAS linking variants to traits without mechanism, closed by eQTLs, functional prediction and perturbation, with enhancer-gene correlation settled by interference experiments removing the element, with co-expression not establishing regulatory interaction as network benchmarks near chance against perturbation ground truth show, and with ligand-receptor co-localisation not establishing signalling; resolution is always either intervention, the expensive gold standard, or a variable randomised with respect to confounders, which Mendelian randomisation supplies through conception-time genotype assignment; the qualification is that the second substitutes one assumption set for another, with the exclusion restriction untestable in general and demonstrably violated by pleiotropy here; practically, label causal claims with their supporting assumptions, report rather than assert sensitivity to them, and value convergent evidence from methods with non-overlapping assumptions above a stronger result from one.

</details>
