# CellWHISPER: Disentangling Direct Cell–Cell Communication from Structural Proximity

**Paper:** "CellWHISPER disentangles direct cell–cell communication from structural proximity", bioRxiv (2026). Read with CONCISE ("Spatial co-expression and cell-cell communication inference from spatially resolved transcriptomics", 2026), which makes the same argument via spatial autocorrelation.
**Lecture link:** L10–L11 Spatial transcriptomics. Read with [NicheCompass](papers/nichecompass.md), [the GNN primer](papers/gnn-primer.md), [GraphPathology](papers/graphpathology.md), [spaGCN](papers/spagcn.md), [week 10](course/week10.md); compare [MR-CCC](papers/mr-ccc.md) for the causal framing.
**Keywords:** cell-cell communication, ligand-receptor, contact-dependent signalling, gap junctions, cell-type confounding, spatial autocorrelation, false positives, permutation control, calibrated z-scores, quadruplets, CellChat, structural proximity, negative control

> **🔑 INPUT → OUTPUT**
>
> | | Specification |
> |---|---|
> | **Input** | **Single-cell-resolution** spatial transcriptomics |
> | **Output** | **Cell-type–signalling-gene quadruplets** — a sending cell type, a receiving cell type, and the genes mediating the interaction — covering both ligand–receptor and **gap-junction** mechanisms |
> | **Statistical form** | **Calibrated z-scores** against a null built from cell-type-specific expression profiles, giving improved false-positive control |
> | **Extra** | A **latent variable** component to surface salient communication patterns |
> | **The problem it targets** | Existing tools have **inflated false positives** for *direct* communication because **cell-type organisation and spatial structure confound** ligand–receptor co-expression |

> **TL;DR.** Inferring communication from ligand–receptor co-expression at close range has a confound built into it: **if a ligand is broadly expressed in cell type A and a receptor in cell type B, then wherever A and B are adjacent, co-expression appears at their interface — whether or not they are signalling.** The tissue's architecture generates the signal. CellWHISPER's contribution is as much the **permutation control that exposes this** as the method that avoids it.

> **🧭 HOW TO USE THIS.** The site's sharpest **confounding-by-structure** case, and a model of how to build a null for spatial data. Be ready to (i) state the cell-type confound precisely, (ii) describe the permutation control and what it must preserve, (iii) explain why spatial autocorrelation is the same problem in continuous form, and (iv) say what a quadruplet adds over a pair.

---

## 1. The confound, stated precisely

🧮 **The setup.** Suppose ligand L is expressed broadly across cell type CT1, and receptor R broadly across cell type CT2. These are facts about *cell identity*, not about signalling. Now suppose CT1 and CT2 are adjacent somewhere in the tissue, as cell types in structured tissue generally are.

🧮 **The consequence.** At the CT1–CT2 interface, cells expressing L sit next to cells expressing R. A method that scores communication by looking for spatially proximate ligand–receptor co-expression will therefore report an interaction — **and would report it identically if no signalling occurred at all**, because the pattern follows from (i) which cell types express what and (ii) where the cell types sit.

⚖️ **Why this is worse than an ordinary confound.** The two ingredients are exactly the two things that are *always* true of tissue: cell types have characteristic expression, and tissue is spatially organised. So the confound is not an occasional nuisance but the default state, which is why multiple independent groups report **severe inflation of false positives** and why error rates for direct-communication inference remain debated.

---

## 2. The control that exposes it

🧮 **The permutation.** Permute cell locations **within each cell type**. This:

| Preserved | Destroyed |
|---|---|
| Cell-type-specific **spatial organisation** (CT1 still sits where CT1 was) | **Proximity between the particular ligand-expressing and receptor-expressing cells** |
| Each cell type's **expression profile**, including ligand and receptor levels | — |

⚖️ **Why the within-cell-type restriction is the whole design.** A naive permutation that shuffles all cells destroys the tissue architecture as well, so a method would fail the control for the trivial reason that the tissue was dismantled. Permuting *within* type keeps the architecture and the expression and removes **only** the specific co-localisation that a communication claim rests on. **Anything still detected after this permutation is attributable to structure, not to signalling.** Under this control, methods are reported to infer large numbers of communicating cell-type pairs on randomised data.

🧮 **The same argument in continuous form.** CONCISE makes the point via **spatial autocorrelation**: expression varies smoothly in space for reasons including tissue structure, total-count variation and measurement error, so any two genes with spatial structure will appear co-expressed locally, which inflates ligand–receptor interaction calls. Its contribution is a **negative control built from biological prior knowledge** — a model-assumption-free benchmark for comparing false-positive control across methods.

⚖️ **Note the connection to [GraphPathology](papers/graphpathology.md).** There, smoothing *creates* spatial autocorrelation and so corrupts downstream spatial statistics. Here, pre-existing spatial autocorrelation *masquerades* as co-expression. Both are the same underlying fact — **spatial data is autocorrelated, so any statistic that rewards local agreement has an inflated null** — and both require a null that preserves the autocorrelation while removing the hypothesised effect.

---

## 3. What a quadruplet adds

🧮 Rather than reporting a ligand–receptor pair, the output is a **cell-type–signalling-gene quadruplet**: which cell type sends, which receives, and which genes mediate. The method covers **gap junctions** as well as ligand–receptor mechanisms, which is unusual — contact-mediated communication through junctions is genuinely direct in a way that diffusible signalling is not.

⚖️ **Why naming the cell types in the output matters statistically, not just descriptively.** Once the sending and receiving cell types are part of the hypothesis, the null can be built from **cell-type-specific expression profiles**, so the z-score asks "is this co-localisation more than expected given what these cell types express and where they are?" rather than "is there co-expression?" **The confound is absorbed into the null rather than left in the signal.** That is the general recipe: when a confound is structural, put it in the null model.

---

## Limitations

- **Requires single-cell-resolution spatial data**; spot-based data cannot support contact-level claims, since a spot averages over several cells.
- **Co-expression is still not signalling.** A calibrated score for proximity-plus-co-expression does not establish that the receptor was engaged or that a downstream response occurred — only that the configuration is more than architecture predicts.
- **Ligand–receptor databases are incomplete and biased** toward well-studied pathways; the vocabulary is closed.
- **Transcript abundance is a poor proxy for protein presence and localisation**, particularly for receptors.
- **Direction is assumed, not measured**: which partner sends is read from the database annotation.
- **Not peer reviewed** at the time of writing.

---

## Understanding questions

**Q1.** State the cell-type confound precisely and say why it is the default rather than an edge case.

<details>
<summary>Show answer & key points</summary>

**Answer.** Suppose a ligand is expressed broadly across one cell type and its receptor broadly across another. Those are facts about cell identity, since cell types are defined partly by their characteristic expression programmes, and they say nothing about whether signalling occurs. Now suppose the two cell types are adjacent somewhere in the tissue, as cell types in structured tissue generally are. At the interface between them, cells expressing the ligand necessarily sit next to cells expressing the receptor, so any method that scores communication by seeking spatially proximate ligand-receptor co-expression will report an interaction there, and would report exactly the same pattern if no signalling were taking place, because the pattern follows entirely from which cell types express what and from where those cell types sit. It is the default rather than an edge case because its two ingredients are the two things that are always true of tissue: cell types have characteristic expression profiles, which is what makes them identifiable at all, and tissue is spatially organised rather than randomly mixed, which is what makes it tissue. Any pair of cell types that are neighbours and that respectively express a ligand and a receptor therefore generates the signal, and in a typical tissue with many cell types and a database of thousands of annotated ligand-receptor pairs, a large number of such configurations exist by construction. This is why independent groups report severe inflation of false positives and why error rates for direct-communication inference remain contested, and it is why the problem cannot be addressed by a significance threshold: the signal is real, it is just not evidence of communication.

**Key points:** a ligand broad in one cell type and its receptor broad in another are facts about cell identity, not signalling, and when the types are adjacent the interface necessarily places ligand-expressing beside receptor-expressing cells, so proximity-plus-co-expression methods report an interaction that would appear identically without signalling, following only from type-specific expression and type placement; it is the default because both ingredients are always true of tissue, characteristic expression being what makes types identifiable and spatial organisation being what makes tissue tissue; with many cell types and thousands of annotated pairs, many such configurations exist by construction, explaining reported severe false-positive inflation and contested error rates; and it cannot be fixed by a threshold, since the signal is real but is not evidence of communication.

</details>

**Q2.** Describe the permutation control and explain why it permutes within cell type rather than globally.

<details>
<summary>Show answer & key points</summary>

**Answer.** The control permutes cell locations within each cell type, so that cells of a given type are reassigned among the positions that type occupied, while cells are never moved to positions held by another type. This preserves two things and destroys one. It preserves the cell-type-specific spatial organisation of the tissue, since each type still occupies the same region it did, and it preserves each type's expression profile, including the levels of every ligand and receptor. What it destroys is the proximity between the particular ligand-expressing cells and the particular receptor-expressing cells, which is the configuration a direct-communication claim rests on. The restriction to within-type permutation is the whole design, because the alternative of permuting all cells globally would dismantle the tissue architecture itself, and any method would then fail the control for the trivial reason that the spatial structure it relies on had been removed, which tests nothing about the inference. By keeping the architecture and the expression and removing only the specific co-localisation, the control isolates exactly the quantity in dispute, so anything a method still detects after permutation is attributable to structure rather than to signalling. This is the general recipe for a null in spatial data: preserve every feature of the data that is not the hypothesis, and remove only the hypothesis, so that the null has the same nuisance structure as the observation. Applied here, the result is that existing methods infer substantial numbers of communicating cell-type pairs on randomised data, which is what establishes the false-positive inflation quantitatively rather than as a concern.

**Key points:** permute cell locations within each cell type, reassigning cells among the positions their own type occupied and never across types; this preserves cell-type-specific spatial organisation, since each type keeps its region, and preserves each type's expression profile including ligand and receptor levels, while destroying proximity between the particular ligand-expressing and receptor-expressing cells, which is what a direct-communication claim rests on; the within-type restriction is the design because global permutation would dismantle the architecture so methods would fail trivially, testing nothing; keeping architecture and expression while removing only co-localisation isolates the disputed quantity, so residual detections are attributable to structure not signalling; the general recipe is to preserve everything that is not the hypothesis and remove only the hypothesis so the null shares the observation's nuisance structure; applied here it shows existing methods inferring many communicating pairs on randomised data, quantifying the inflation.

</details>

**Q3.** How is spatial autocorrelation the same problem in continuous form?

<details>
<summary>Show answer & key points</summary>

**Answer.** Because it produces local co-expression between genes for reasons that have nothing to do with interaction between them. Expression varies smoothly across a tissue, partly because neighbouring cells are of similar type or state, partly because of gradients in the local environment, and partly for technical reasons including variation in total molecular counts across the section and spatially structured measurement error. Any two genes whose expression has spatial structure will therefore tend to be high in the same regions and low in the same regions, so a statistic that rewards local agreement between a ligand and a receptor will register a signal for a large fraction of gene pairs regardless of biology. The continuous framing generalises the discrete cell-type version: the discrete version says that because types have characteristic expression and occupy characteristic regions, ligand and receptor co-locate at interfaces, while the continuous version says that because expression is autocorrelated for many reasons, any two spatially structured genes appear locally co-expressed. The remedy is the same in both cases, namely a null that reproduces the autocorrelation while removing the hypothesised interaction, which is why the method based on this framing jointly models spatial autocorrelation, total-count variation and measurement error, and why its companion contribution is a negative control constructed from biological prior knowledge that provides a model-assumption-free benchmark for comparing false-positive control between methods. The connection to spatial reconstruction on this site is direct: there, smoothing creates autocorrelation and corrupts downstream spatial statistics, while here pre-existing autocorrelation masquerades as co-expression, and both rest on the single fact that spatial data is autocorrelated so any locality-rewarding statistic has an inflated null.

**Key points:** it creates local co-expression between genes for reasons unrelated to their interaction, since expression varies smoothly because neighbouring cells share type or state, because of environmental gradients, and for technical reasons including total-count variation across the section and spatially structured measurement error; any two spatially structured genes are then high and low in the same regions, so a locality-rewarding ligand-receptor statistic registers signal for many pairs regardless of biology; the continuous framing generalises the discrete one, which says type-characteristic expression plus type-characteristic location puts ligand beside receptor at interfaces; the remedy is identical, a null reproducing the autocorrelation while removing the hypothesised interaction, hence joint modelling of autocorrelation, count variation and measurement error plus a prior-knowledge negative control giving an assumption-free false-positive benchmark; and it connects to spatial reconstruction, where smoothing creates autocorrelation while here pre-existing autocorrelation masquerades as co-expression, both resting on autocorrelated data inflating any locality-rewarding null.

</details>

**Q4.** What does reporting a cell-type–signalling-gene quadruplet buy over a ligand–receptor pair?

<details>
<summary>Show answer & key points</summary>

**Answer.** It makes the confound part of the hypothesis, which allows it to be absorbed into the null. A ligand-receptor pair as output states only that two genes appear co-expressed in proximity, and since the dominant alternative explanation is that two cell types with characteristic expression happen to be adjacent, the pair statement cannot be tested against that alternative because it does not mention cell types at all. A quadruplet names the sending cell type, the receiving cell type and the mediating genes, so the hypothesis becomes a statement about particular types, and the null can then be constructed from those types' own expression profiles and spatial arrangement. The score then answers the right question, namely whether this co-localisation exceeds what is expected given what these two cell types express and where they sit, rather than merely whether co-expression is present. That is the general recipe demonstrated here: where a confound is structural, it should be built into the null model rather than left in the signal and handled by thresholds afterwards. The quadruplet also has practical advantages. It yields a directly interpretable and testable claim, since an experiment can target a named sender, receiver and gene, whereas a pair statement leaves the cellular participants to be guessed. It supports coverage of mechanisms beyond diffusible ligands, including gap junctions, which are genuinely contact-dependent in a way that secreted signalling is not, and for which a pair-based vocabulary is awkward. And it makes the closed-vocabulary limitation explicit, since the genes come from a database while the cell types come from the annotation, so both sources of incompleteness are visible in the output.

**Key points:** it makes the confound part of the hypothesis so it can be absorbed into the null, since a pair output states only proximate co-expression and cannot be tested against the alternative that two characteristically expressing cell types are adjacent, because it never mentions cell types; a quadruplet names sender, receiver and mediating genes, letting the null be built from those types' expression and arrangement so the score asks whether co-localisation exceeds expectation given what these types express and where they sit; this is the general recipe of building structural confounds into the null rather than thresholding afterwards; practically it yields a directly testable claim targeting a named sender, receiver and gene instead of leaving participants to be guessed, supports mechanisms beyond diffusible ligands including genuinely contact-dependent gap junctions awkward for a pair vocabulary, and makes the closed-vocabulary limitation explicit since genes come from a database and types from the annotation.

</details>

**Q5.** Even with a calibrated score, why is co-expression still not signalling?

<details>
<summary>Show answer & key points</summary>

**Answer.** Because what is measured is the configuration rather than the event. A calibrated score establishes that a ligand-expressing cell of one type sits next to a receptor-expressing cell of another more often, or more strongly, than the tissue's architecture and the types' expression programmes would predict, which is a genuine and non-trivial finding. It does not establish that the ligand protein was present, since transcript abundance is an imperfect proxy for protein abundance and a worse one for localisation, and a receptor transcript says nothing about whether the protein reached the membrane. It does not establish that the receptor was engaged, since engagement depends on protein conformation, co-receptors, competing ligands, and the local biochemical environment. And it does not establish that a downstream response occurred, which is what signalling means: a bound receptor that triggers no transcriptional or functional change has not communicated anything. The methodological consequence is that these methods generate hypotheses rather than measure interactions, and the natural confirmation is evidence of downstream response in the receiving cell, which is why some approaches incorporate downstream target expression as part of the inference, modelling the ligand in the neighbourhood and the receptor together with its targets in the cell itself. Even that remains correlational, since downstream genes have many regulators. The honest formulation is that a well-calibrated communication score identifies configurations worth testing and, equally importantly, excludes the far larger number of configurations explained by architecture alone, which is a considerable improvement over the prior state without being a measurement of signalling.

**Key points:** the configuration is measured rather than the event, since a calibrated score shows ligand- and receptor-expressing cells of two types adjacent more than architecture and expression programmes predict, which is genuine but limited; it does not show the ligand protein was present, transcript abundance being an imperfect proxy for protein and worse for localisation, nor that a receptor transcript reached the membrane; it does not show the receptor was engaged, which depends on conformation, co-receptors, competing ligands and local biochemistry; and it does not show a downstream response occurred, which is what signalling means, since a bound receptor triggering no change has communicated nothing; methodologically these generate hypotheses rather than measure interactions, with downstream response in the receiver the natural confirmation, as in methods modelling ligand in the neighbourhood with receptor and targets in the cell, though that stays correlational given many regulators; honestly, a calibrated score identifies configurations worth testing and excludes the larger number explained by architecture alone.

</details>

**Q6.** Why can spot-resolution data not support these claims?

<details>
<summary>Show answer & key points</summary>

**Answer.** Because a spot aggregates the transcripts of several cells, so the measurement cannot establish which cell expressed what, and contact-dependent communication is a claim about particular adjacent cells. If a spot shows both a ligand and a receptor, that is consistent with one cell expressing both, with two adjacent cells each expressing one, or with two cells in the same spot that are not in contact at all, and nothing in the measurement distinguishes these. The problem is most acute precisely where communication inference is most interesting, namely at interfaces between cell types, since a spot straddling an interface reports a mixture that contains both types' programmes by construction, so ligand-receptor co-occurrence at interface spots is guaranteed whether or not signalling occurs. That makes spot data maximally confounded for exactly the configurations under study. Deconvolving spots into cell-type proportions does not repair this, because proportions do not restore which cell was adjacent to which within the spot, and because deconvolution outputs are themselves estimates that carry their own error. For diffusible signalling over longer ranges, spot data can still support weaker claims about regional co-occurrence of senders and receivers, since the spatial scale of the question then exceeds the spot size. But for direct, contact-mediated mechanisms, including gap junctions, the scale of the biological claim is smaller than the resolution of the measurement, which is a mismatch no statistical treatment can remove. The general principle is that the resolution of the data must be finer than the scale of the hypothesis, and where it is not, the right response is to weaken the claim rather than to strengthen the model.

**Key points:** a spot aggregates several cells' transcripts so it cannot establish which cell expressed what, while contact-dependent communication is a claim about particular adjacent cells; a spot containing ligand and receptor is consistent with one cell expressing both, two adjacent cells each expressing one, or two non-contacting cells, and the measurement cannot distinguish them; it is worst at interfaces, the most interesting configurations, since a straddling spot contains both programmes by construction so co-occurrence is guaranteed regardless of signalling, making spot data maximally confounded for the configurations studied; deconvolution does not repair it, since proportions do not restore within-spot adjacency and carry their own error; longer-range diffusible signalling can still support weaker regional co-occurrence claims where the question's scale exceeds the spot; for contact-mediated mechanisms including gap junctions the claim's scale is below the measurement's resolution, a mismatch no statistics removes; generally, resolution must be finer than the hypothesis's scale, and otherwise the claim should weaken rather than the model strengthen.

</details>

**Q7.** State the general lesson about nulls for spatially structured data.

<details>
<summary>Show answer & key points</summary>

**Answer.** That the null must reproduce every structural feature of the data except the one being tested, because spatial data is autocorrelated and any statistic that rewards local agreement has an inflated null under naive randomisation. The failure mode has two symmetrical forms. If the null is too weak, as when nothing is randomised and significance is assessed against an independence assumption, then ubiquitous spatial structure produces apparent signal everywhere, which is the false-positive inflation reported for communication inference. If the null is too strong, as when all cells are permuted globally and the tissue architecture is dismantled, then the comparison is uninformative because the randomised data no longer resembles tissue in any respect and any method will appear to detect something real. The correct construction sits between them and is obtained by asking what the hypothesis actually asserts and preserving everything else: here the hypothesis is that particular ligand-expressing and receptor-expressing cells are co-localised, so cell-type expression profiles and cell-type spatial organisation are preserved while only the within-type arrangement is randomised. The same logic appears across this site in different clothing. Spatial reconstruction methods must be checked against a null in which no true spatial pattern exists, to confirm that smoothing does not manufacture autocorrelation. Spatially variable gene calls must be compared against genes with matched expression level and sparsity, since both affect apparent spatial structure. And domain segmentation should be checked against permuted data to confirm the domains are not artefacts of the graph. The operational question in every case is: what would this statistic report if the effect were absent but the tissue were otherwise unchanged?

**Key points:** the null must reproduce every structural feature except the tested one, since spatial data is autocorrelated and locality-rewarding statistics have inflated nulls under naive randomisation; a too-weak null assuming independence makes ubiquitous structure produce signal everywhere, the reported false-positive inflation, while a too-strong null permuting all cells dismantles the architecture so the randomised data no longer resembles tissue and anything appears real; the correct construction preserves everything the hypothesis does not assert, here keeping type expression profiles and type spatial organisation while randomising only within-type arrangement; the logic recurs with spatial reconstruction checked against pattern-free nulls to confirm smoothing manufactures no autocorrelation, spatially variable gene calls compared against expression- and sparsity-matched genes since both affect apparent structure, and domain segmentation checked against permutation to confirm domains are not graph artefacts; operationally, ask what the statistic would report if the effect were absent but the tissue otherwise unchanged.

</details>
