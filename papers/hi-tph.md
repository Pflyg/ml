# Hi-TPH: A Hierarchical Dataset for TCR–pHLA Binding Prediction

**Paper:** Zhu, Lu, Lu, Zhang & Feng, "Machine learning dataset and benchmark for accurate T cell receptor–pHLA binding prediction", *Nature Computational Science* (2026). See also the accompanying research-briefing, "Richer data improve predictions of T cell receptor binding to specific antigens".
**Lecture link:** L12/L14 Immune recognition. Read with [the generalisation critique](papers/tcr-generalization.md); compare [the RNA structure data result](papers/rna-structure-ml.md), [BiPert](papers/bipert.md) and [SystemA](papers/systema.md) for "data and evaluation, not architecture".
**Keywords:** Hi-TPH, TCR-pHLA, hierarchical dataset, negative sampling, on-the-fly negatives, protein language models, fine-tuning, external wet-lab benchmark, full-length sequences, data completeness, evaluation design, molecular components

> **🔑 INPUT → OUTPUT**
>
> | | Specification |
> |---|---|
> | **The stated problem** | Existing tools are hindered by **incomplete sequence data** and **biased non-binding examples** |
> | **The dataset** | **Hi-TPH**, large-scale and **hierarchical**, with more complete molecular sequences, and an **on-the-fly selection method for generating non-binding data** |
> | **The models** | **Hi-TPH-PLMs** — a collection of protein language models of varied architectures and scales, fine-tuned on Hi-TPH |
> | **Headline result** | **19.2 % gain** over state-of-the-art tools on an **external wet-lab test set** |
> | **Secondary result** | An analysis of **how the molecular components jointly contribute** to prediction |

> **TL;DR.** This is the constructive counterpart to [the critique page](papers/tcr-generalization.md): it names the same two defects — incomplete sequences and biased negatives — and fixes them with data and sampling rather than architecture. The gain is reported on an **external wet-lab set**, not a held-out slice of the same repository, which is what makes the number worth reading.

> **🧭 HOW TO USE THIS.** The site's cleanest demonstration that **negative sampling is a modelling decision, not preprocessing**. Be ready to (i) say what "hierarchical" buys, (ii) explain on-the-fly negative generation and why fixed negatives fail, (iii) say why an external wet-lab benchmark changes the interpretation, and (iv) read the component analysis correctly.

---

## 1. The two defects it targets

### 1a. Incomplete sequences

🧮 Most repositories store the **CDR3β** sequence and little else, because that is what bulk repertoire sequencing yields. But recognition involves the **paired α and β chains**, their other complementarity-determining regions, the **peptide**, and the **HLA allele** presenting it. A dataset holding only CDR3β is withholding most of the interacting surface.

⚖️ **Why this is a data problem and not a model problem.** There are information-theoretic limits on inferring specificity from CDR3β alone ([see the critique page](papers/tcr-generalization.md)), so a model given only that input is bounded regardless of its capacity. **Supplying the rest of the molecule raises a ceiling that no architecture could have raised.**

### 1b. Biased non-binding examples

🧮 **The structural problem.** Binding assays produce positives; a receptor that does not bind simply gives no signal, so non-binders are essentially never measured and must be **generated**. The standard approach shuffles receptors against peptides they were not observed to bind, and fixes that set before training.

⚖️ **Why fixed, shuffled negatives fail.** They differ from positives in ways unrelated to binding — repertoire source, peptide composition, length, allele distribution — so the classifier separates the classes on whichever nuisance difference is easiest. And because the negative set is fixed, the model can **memorise it**, learning which specific pairs were labelled negative rather than what non-binding looks like.

🧮 **The fix: on-the-fly selection.** Negatives are generated **during training** rather than fixed in advance, so each epoch presents different non-binding pairs. The model cannot memorise a particular negative set, and the sampling distribution becomes an explicit, tunable part of the method instead of a buried preprocessing choice.

⚖️ **This is the same reasoning as data augmentation and as negative sampling in contrastive learning**: the thing being learned is the *decision boundary*, and a fixed negative set defines a boundary against a finite sample of the negative space rather than against the space.

---

## 2. What "hierarchical" buys

🧮 The dataset is organised hierarchically over the molecular components — receptor chains, peptide, HLA — rather than as a flat list of pairs with labels. That structure is what makes two things possible: **evaluation at the level of each component**, so one can ask how performance degrades for unseen peptides versus unseen alleles versus unseen receptors; and **negative generation that respects the hierarchy**, so a negative can be drawn to match a positive on allele while differing on peptide, or vice versa.

⚖️ **The evaluation point is the important one.** A flat dataset supports only a flat split, which is exactly the confound [the critique](papers/tcr-generalization.md) identifies: split by receptor and the epitopes are memorised. A hierarchy makes component-wise held-out evaluation natural, which is the evaluation the field needs.

---

## 3. Why the external wet-lab benchmark matters

⚖️ A **19.2 % gain on an external wet-lab test set** is a different claim from a gain on a held-out partition of the same repository. The repository shares collation conventions, epitope distribution, donor cohorts and negative-generation procedure with the training data; an independently measured set shares none of those, so a gain that survives it is unlikely to be a shortcut on any of them. **This is the single most informative design choice in the paper**, and the reason to take the number more seriously than the usual benchmark improvement — though the external set's own epitope coverage still bounds what it can establish about genuinely novel antigens.

---

## 4. The component analysis

🧮 The models reveal "how molecular components jointly contribute to prediction" — that is, how much each of receptor chains, peptide and allele carries, and how they interact.

⚖️ **Read it as an ablation, not as biology.** What such an analysis measures is how much each input contributes *to this model trained on this data*, which is a statement about the information available in the dataset as much as about the physics of recognition. A component can appear uninformative because it is poorly covered in the data rather than because it does not matter — the allele is the obvious candidate, since HLA coverage is skewed. The honest claim is about **informativeness given the data**, and it is useful chiefly for deciding what to measure next.

---

## Limitations

- **Coverage is still bounded by the experiments**: more complete sequences for the pairs that exist does not add epitopes that were never assayed.
- **Generated negatives remain generated**, with false negatives at an unknown rate given real cross-reactivity; on-the-fly sampling reduces memorisation but does not create measured non-binders.
- **Protein language model fine-tuning inherits the pre-training distribution**, which for TCRs and peptides is not obviously well matched.
- The **component analysis conflates informativeness with coverage**.
- **A single external benchmark** is still one benchmark, with its own epitope and allele distribution.

---

## Understanding questions

**Q1.** Why are non-binding examples essentially never measured, and what follows?

<details>
<summary>Show answer & key points</summary>

**Answer.** Because the assays that establish recognition detect binding rather than its absence. A receptor is identified as specific for a peptide-MHC complex by being captured on a multimer of that complex, or by mounting a functional response when the complex is presented, and in both cases a receptor that does not bind produces no signal at all, so non-binding leaves no positive evidence and no experiment is run at scale to certify it for arbitrary receptor-peptide pairs. What follows is that negatives must be generated computationally, which turns a question of fact into a modelling decision. Two consequences are immediate. First, generated negatives contain false negatives at an unknown rate, because a receptor may genuinely bind a peptide it was never tested against, and T cell recognition is substantially cross-reactive so this is not a marginal concern; the labels are therefore noisy in one direction only, which biases both training and evaluation in the same direction. Second, the generated negatives can differ systematically from the positives in respects unrelated to binding, such as the repertoire or donor cohort they were drawn from, peptide amino-acid composition, sequence length and allele distribution, and a flexible classifier will separate the classes on whichever of those differences is easiest to detect rather than on binding, which inflates apparent performance without conferring any ability to predict recognition. The deeper consequence is methodological: because the negative set is constructed, it is part of the method and belongs in the description of the model rather than in preprocessing, so the generation scheme must be stated, varied, and reported with sensitivity analysis, exactly as a hyperparameter would be.

**Key points:** assays detect binding not its absence, since a receptor is identified by multimer capture or functional response while a non-binder gives no signal, so non-binding leaves no positive evidence and is never certified at scale for arbitrary pairs; negatives must therefore be generated, turning a question of fact into a modelling decision; this creates false negatives at unknown rate because receptors may bind untested peptides and recognition is substantially cross-reactive, giving one-directionally noisy labels that bias training and evaluation alike; generated negatives may also differ from positives in donor cohort, peptide composition, length and allele distribution, and a flexible classifier separates on the easiest such difference rather than on binding, inflating performance without predictive ability; methodologically the constructed negative set is part of the method, belonging in the model description with its scheme stated, varied and reported with sensitivity analysis like a hyperparameter.

</details>

**Q2.** Explain on-the-fly negative generation and what it fixes.

<details>
<summary>Show answer & key points</summary>

**Answer.** Rather than assembling a fixed set of non-binding pairs before training and reusing it every epoch, negatives are drawn during training, so each epoch presents the model with different non-binding pairs sampled from the space of possible pairings. This fixes two distinct problems. The first is memorisation: a fixed negative set is a finite collection of specific pairs, and a model with sufficient capacity can learn which particular pairs were labelled negative rather than what non-binding looks like in general, which produces excellent training and validation performance with no transferable capability; resampling each epoch makes memorisation useless because the particular pairs change, so the only thing that reduces the loss consistently is a property of the pairing. The second is that it makes the negative distribution explicit. Under the fixed-set regime the sampling choice is buried in a preprocessing script and rarely reported, whereas a sampler specified as part of the training procedure is a visible, tunable component whose distribution can be matched to the positives on nuisance properties such as allele, peptide composition and length, and whose influence on results can be measured by varying it. The conceptual framing is the one used in contrastive learning and in data augmentation more generally: what is being learned is a decision boundary, and a fixed negative set defines the boundary against a finite sample of the negative space rather than against the space itself, so the boundary is tighter and more arbitrary than intended. The limitation to state is that on-the-fly sampling does not create measured non-binders, so false negatives remain at an unknown rate and the sampler's distribution is still an assumption about where negatives lie.

**Key points:** negatives are drawn during training rather than fixed beforehand, so each epoch presents different non-binding pairs; this prevents memorisation, since a fixed set is a finite collection of specific pairs that a high-capacity model can learn by identity rather than by property, giving strong training and validation performance with no transferable capability, whereas resampling makes only genuine pairing properties reduce the loss consistently; it also makes the negative distribution explicit, moving it from an unreported preprocessing script to a visible tunable component that can be matched to positives on allele, composition and length and whose influence can be measured by variation; the framing matches contrastive learning and augmentation, where a fixed negative set defines the boundary against a finite sample rather than the negative space, making it tighter and more arbitrary; the limitation is that sampling creates no measured non-binders, leaving unknown false negatives and an assumed negative distribution.

</details>

**Q3.** What does the hierarchical organisation buy over a flat list of labelled pairs?

<details>
<summary>Show answer & key points</summary>

**Answer.** Two things, of which the second is the more consequential. The first is principled negative generation: with the data organised over its molecular components, namely the receptor chains, the peptide and the presenting allele, a negative can be drawn so as to match a positive on one component while differing on another, for instance holding the allele fixed while substituting the peptide, which makes it possible to generate negatives that differ from positives in the respect of interest and not in nuisance respects. A flat list of pairs supports only undifferentiated shuffling, which is what produces the composition and allele-distribution confounds. The second is component-wise evaluation. A flat dataset supports only a flat split, typically by pair or by receptor, and splitting by receptor leaves the same epitopes on both sides so the model is scored on peptides it has memorised, which is the central evaluation confound in this field. A hierarchy makes it natural to hold out whole peptides, whole alleles or whole receptors separately and to report performance for each, which distinguishes capabilities that are commonly conflated: generalising to an unseen receptor for a known antigen is a different and much easier task than generalising to an unseen antigen, and generalising to an unseen HLA allele is different again because recognition is MHC-restricted. Reporting the three separately is what the field's applications actually require, since repertoire annotation needs the first while vaccine and therapeutic design need the second and third. The organisation therefore supports the evaluation design that the critique literature has been asking for, which is arguably a larger contribution than the accuracy gain.

**Key points:** principled negative generation, since organising over receptor chains, peptide and allele allows a negative to match a positive on one component while differing on another, such as fixing the allele and substituting the peptide, so negatives differ in the respect of interest and not in nuisance respects, whereas a flat list permits only undifferentiated shuffling producing composition and allele confounds; and component-wise evaluation, since a flat dataset supports only flat splits, typically by pair or receptor, and receptor splits leave memorised epitopes on both sides, the field's central confound, whereas a hierarchy naturally holds out whole peptides, alleles or receptors separately; this distinguishes conflated capabilities, since unseen-receptor generalisation for a known antigen is far easier than unseen-antigen generalisation, and unseen-allele generalisation differs again given MHC restriction; applications need them separately, repertoire annotation needing the first and therapeutic design the second and third; the organisation thus supports the evaluation design the critique literature demands, arguably a larger contribution than the accuracy gain.

</details>

**Q4.** Why does an external wet-lab benchmark change how the 19.2 % gain should be read?

<details>
<summary>Show answer & key points</summary>

**Answer.** Because it does not share the training data's confounds. A held-out partition of the same repository shares its collation conventions, its epitope and allele distribution, its donor cohorts, its error patterns and, critically, its negative-generation procedure, so a model can post a gain on it by exploiting any of those regularities rather than by predicting recognition, and the field's history suggests that is frequently what happens. An independently generated experimental set shares none of them: the peptides were chosen by another group, the measurements were made with other reagents and protocols, and the non-binders, where present, were observed rather than constructed. A gain that survives that transfer is therefore unlikely to be an artefact of collation, of the negative sampler, or of the epitope distribution, which is why the external evaluation is the single most informative design choice in the work and why the number deserves more weight than an ordinary benchmark improvement. Two qualifications keep the reading honest. The external set has its own epitope and allele coverage, which is presumably also skewed toward well-studied antigens, so surviving it demonstrates robustness across datasets but not necessarily generalisation to genuinely novel antigens, and the latter still requires epitope-held-out reporting. And a single external benchmark is one benchmark: a gain measured on it is a point estimate whose uncertainty depends on how many peptides and receptors it contains, so the per-epitope breakdown and some measure of spread matter before the margin can be treated as established rather than suggestive.

**Key points:** it does not share the training data's confounds, since a held-out partition of the same repository shares collation conventions, epitope and allele distribution, donor cohorts, error patterns and above all the negative-generation procedure, any of which can produce a gain without predicting recognition; an independent experimental set shares none, with peptides chosen elsewhere, other reagents and protocols, and observed rather than constructed non-binders, so a surviving gain is unlikely to be an artefact of collation, sampler or epitope distribution, making it the most informative design choice and worth more weight than an ordinary benchmark gain; qualifications are that the external set's own coverage is presumably also skewed toward well-studied antigens, so it shows cross-dataset robustness rather than novel-antigen generalisation, which still needs epitope-held-out reporting, and that one benchmark gives a point estimate whose uncertainty depends on its peptide and receptor count, so per-epitope breakdown and spread are needed before treating the margin as established.

</details>

**Q5.** How should the component analysis be interpreted?

<details>
<summary>Show answer & key points</summary>

**Answer.** As an ablation of this model trained on this dataset, which is a statement about the information available in the data at least as much as about the physics of recognition. Removing or degrading an input and measuring the change in performance tells us how much that input contributed to these predictions, and an input can appear uninformative for either of two quite different reasons: because it genuinely does not constrain binding, or because the dataset covers it too narrowly for the model to have learned anything from it. The presenting allele is the obvious candidate for the second explanation, since HLA coverage in public data is heavily skewed toward a few common alleles, so a model may show little dependence on allele while recognition is in fact strongly MHC-restricted, which is a known biological fact rather than an open question. The same caution applies to any component whose variation in the training set is limited relative to its variation in reality. The analysis is nonetheless useful, and most useful for a purpose other than mechanism: it indicates where additional measurement would change predictions, so a component that contributes little because it is poorly covered is precisely the component to assay next, while one that contributes a great deal is the one whose completeness matters most in future data collection. The general principle, which recurs throughout this site in connection with attribution and feature importance, is that an attribution describes the model's behaviour and not the system's causal structure, and that where the data is unrepresentative it describes the data's limitations as well.

**Key points:** as an ablation of this model on this dataset, speaking about available information at least as much as about recognition physics; an input can appear uninformative either because it genuinely does not constrain binding or because the dataset covers it too narrowly for anything to be learned; the presenting allele is the obvious case of the latter, since public HLA coverage is skewed to a few common alleles so a model may show little allele dependence while recognition is strongly MHC-restricted, a known fact rather than an open question, and the caution extends to any component whose training variation is limited relative to reality; it remains useful for a different purpose, indicating where additional measurement would change predictions, so a poorly covered low-contribution component is the one to assay next and a high-contribution one is where completeness matters most in future collection; the general principle, recurring in attribution discussions, is that an attribution describes model behaviour rather than causal structure, and under unrepresentative data also describes the data's limitations.

</details>

**Q6.** This paper and the critique paper agree on the diagnosis. What does their pairing establish?

<details>
<summary>Show answer & key points</summary>

**Answer.** That the diagnosis is actionable, which is more than a critique alone can show. The critique identifies three barriers, namely unrepresentative and error-prone data, evaluations that reward confounds rather than discrimination, and metrics that do not match the downstream application, and argues that a decade of architectural sophistication did not address any of them. The dataset paper names two of the same defects in its own framing, incomplete sequence data and biased non-binding examples, fixes them by supplying fuller molecular sequences and by generating negatives during training rather than fixing them in advance, and reports a substantial gain on an independently measured test set with models that are standard protein language models of varied architectures and scales rather than a novel architecture. The pairing therefore converts a methodological complaint into a demonstrated result: the claim that data and evaluation rather than architecture were limiting is supported by having improved performance through data and sampling while holding architectural novelty at zero, and the improvement transferring to an external experimental set is what rules out the alternative explanation that the gain is another artefact. This is the same shape of evidence as the RNA structure case, where retraining an unchanged model on a more diverse structure dataset improved performance on previously unseen families, and as the perturbation-prediction case, where trivial baselines matching elaborate models showed that benchmark design rather than capacity was at issue. What the pairing does not establish is how much remains: neither paper quantifies the fraction of current reported performance that is shortcut, and the epitope-held-out comparisons needed to answer that are still the field's missing measurement.

**Key points:** that the diagnosis is actionable, which a critique alone cannot show; the critique names unrepresentative error-prone data, confound-rewarding evaluation and application-mismatched metrics, arguing a decade of architectural work addressed none; the dataset paper names incomplete sequences and biased non-binding examples, fixes them with fuller sequences and training-time negative generation, and reports a substantial gain on an independent experimental set using standard protein language models of varied architectures rather than novel ones; the pairing converts a methodological complaint into a demonstrated result, supporting the claim that data and evaluation were limiting by improving performance with architectural novelty held at zero, with external transfer ruling out the artefact explanation; the evidence has the same shape as retraining an unchanged RNA model on more diverse structures and as trivial perturbation baselines matching elaborate models; it does not establish how much remains, since neither quantifies the shortcut fraction, and epitope-held-out comparisons remain the missing measurement.

</details>

**Q7.** What has not been fixed?

<details>
<summary>Show answer & key points</summary>

**Answer.** Coverage, which is the barrier that matters most and the one no computational work can remove. Supplying more complete molecular sequences improves the description of the receptor-peptide-allele pairs that exist in the data, but it does not add peptides that were never assayed or alleles for which no cohort was collected, so the distribution remains skewed toward immunodominant epitopes from common viruses and toward frequent HLA types, and performance on genuinely novel antigens remains the open question. Negatives remain generated rather than measured: sampling them during training removes the memorisation problem and makes the sampling distribution explicit and tunable, but it does not produce experimentally certified non-binders, so false negatives persist at an unknown rate, aggravated by the real cross-reactivity of T cell recognition, and the sampler's distribution is still an assumption about where negatives lie rather than an observation of where they are. The protein language models inherit their pre-training distributions, which for immune receptor and short peptide sequences are not obviously well matched, since such models are typically pre-trained on globular protein domains while the determining regions here are short, hypervariable and generated by somatic recombination rather than by descent, so transfer is plausible but not established. The component analysis conflates informativeness with coverage, as noted. And a single external benchmark, however valuable, is one benchmark with its own epitope and allele distribution, so robustness across datasets has been shown while generalisation to unseen antigens has not, which is the capability the applications require.

**Key points:** coverage, the barrier that matters most and that no computational work removes, since fuller sequences improve the description of existing pairs without adding unassayed peptides or uncollected alleles, leaving the distribution skewed to immunodominant viral epitopes and frequent HLA types with novel-antigen performance still open; negatives remain generated not measured, since training-time sampling removes memorisation and makes the distribution explicit and tunable without producing certified non-binders, so false negatives persist at unknown rate given real cross-reactivity and the sampler remains an assumption about where negatives lie; the protein language models inherit pre-training distributions poorly matched to immune receptors and short peptides, since such models are pre-trained on globular domains while the determining regions are short, hypervariable and somatically recombined rather than descended, so transfer is plausible not established; the component analysis conflates informativeness with coverage; and one external benchmark with its own distribution shows cross-dataset robustness rather than the unseen-antigen generalisation applications require.

</details>

**Q8.** State the general principle about negative sets that this page establishes.

<details>
<summary>Show answer & key points</summary>

**Answer.** That when negatives are not measured but constructed, the construction is part of the model and must be treated with the same scrutiny as the architecture. Three specific rules follow. First, the construction must be reported, since a classifier separates classes on whichever difference between them is easiest to detect, and a negative set that differs from the positives in repertoire source, composition, length or allele distribution lets the model succeed on a nuisance property, which means reported performance cannot be interpreted without knowing how the negatives were made. Second, negatives should be matched to positives on every property that is not the target of prediction, and where matching is impossible the mismatch should be stated and its effect measured by re-running under an alternative scheme, so that sensitivity to the construction is visible rather than concealed. Third, negatives should be resampled during training rather than fixed, because a fixed set is a finite collection of particular examples that a high-capacity model can memorise by identity rather than learn by property, so resampling ensures that only genuine properties of the pairing reduce the loss. A fourth, weaker rule is to prefer biologically grounded negatives where any exist, such as receptors from donors lacking the relevant allele, and to validate on experimentally measured non-binders wherever they are available, since a constructed negative always encodes an assumption about where the negative space lies. The same principle governs other fields on this site, having discredited the evaluation of a chromatin interaction model whose negatives differed from its positives in genomic distance, and it applies wherever absence of evidence stands in for evidence of absence.

**Key points:** when negatives are constructed rather than measured, the construction is part of the model and needs the same scrutiny as the architecture; report it, since a classifier separates on the easiest available difference and negatives differing in repertoire source, composition, length or allele let the model succeed on a nuisance property, making performance uninterpretable without the generation scheme; match negatives to positives on every non-target property and, where matching is impossible, state the mismatch and measure its effect under an alternative scheme so sensitivity is visible; resample during training rather than fixing, since a fixed finite set can be memorised by identity rather than learned by property; prefer biologically grounded negatives such as receptors from donors lacking the allele, and validate on measured non-binders where available, since any construction encodes an assumption about the negative space; the principle discredited a chromatin interaction model whose negatives differed in genomic distance, and applies wherever absence of evidence substitutes for evidence of absence.

</details>
