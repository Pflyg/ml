# OptiPrime: Mechanistic Machine Learning for Prime Editing Outcomes

**Paper:** "Mechanistic machine learning for prediction of prime editing outcomes", *Nature Biotechnology* (2026) — Liu lab. Compares against PRIDICT / PRIDICT2.0, DeepPrime / DeepPrime-FT and OPED.
**Lecture link:** L4/L12 Editing and perturbation. Compare [ABC and CRISPRi](papers/abc-crispri.md) for CRISPR ground truth, [low-rank bottleneck](papers/low-rank-bottleneck.md) and [BiPert](papers/bipert.md) for mechanism-versus-fit arguments, [week 4](course/week04.md).
**Keywords:** prime editing, pegRNA design, mechanistic machine learning, pseudo-rates, ordinary differential equations, generator matrix, mass balance, mismatch repair, MutS, HetFormer, EvoFormer, heteroduplex, PE3, twinPE, flap synthesis, ablation, rank correlation

> **🔑 INPUT → OUTPUT**
>
> | | Specification |
> |---|---|
> | **Input** | A **pegRNA** design and its target site |
> | **Output** | Prime editing **efficiency**, plus **PE3** (nicking guide) and **twinPE** (dual pegRNA) outcomes |
> | **Architecture** | Separate ML models predict **pseudo-rates** for mechanistic steps; those rates drive a system of **ODEs integrated through time** to give the final editing level |
> | **Steps modelled** | $k_{\text{on,PE}}$ (binding and nicking), $k_{\text{syn}}$ (flap synthesis), reversible **MutSα/MutSβ** binding of heteroduplexes via $k_{\text{off,MutS}}$, and MMR-independent repair $k_{\text{rep,u}}$, $k_{\text{rep,e}}$ |
> | **HetFormer** | A network **inspired by AlphaFold's EvoFormer**, pre-trained on **64 million simulated heteroduplexes**, supplying $k_{\text{off,MutS}}$, $k_{\text{rep,u}}$ and $k_{\text{rep,e}}$ |
> | **State space** | **Six genomic states**, evolving under a generator matrix with negative row sums maintaining **mass balance** |
> | **Training data** | **297,962** PE experiments across 40 contexts, including **74,769 new** measurements (1,290 target sites, HEK293T and HeLa, PE2 and PE4) |

> **TL;DR.** Nearly every model on this site maps input to output with a general-purpose network. OptiPrime instead **writes down the mechanism** — binding, nicking, flap synthesis, mismatch repair — lets a learned model predict only the *rate* of each step from features that are biologically relevant to that step, and obtains the prediction by **integrating the resulting kinetics**. The result is both more accurate and, unusually, **interpretable by construction** rather than by post-hoc attribution.

> **🧭 HOW TO USE THIS.** The site's one clear example of **mechanism-structured ML beating black-box fitting**, and the best counterweight to the attribution-is-not-function argument made everywhere else. Be ready to (i) explain the pseudo-rate-plus-ODE design, (ii) say why clean feature separation matters, (iii) read the competitors' negative rank correlations correctly, and (iv) distinguish the two negative correlations reported.

---

## 1. The architecture

🧮 **The decomposition.** Prime editing proceeds through identifiable physical steps, and the model mirrors them:

| Rate | Step | Source |
|---|---|---|
| $k_{\text{on,PE}}$ | Binding and nicking by the prime editor | ML model on **hand-picked features** |
| $k_{\text{syn}}$ | **Flap synthesis** by the reverse transcriptase | ML model on hand-picked features |
| $k_{\text{off,MutS}}$ | Off-rate of **MutSα/MutSβ** from the heteroduplex; on-rate assumed **diffusion-limited**, so affinity varies only through the off-rate | **HetFormer** |
| $k_{\text{rep,u}}$, $k_{\text{rep,e}}$ | **MMR-independent** heteroduplex repair, unedited and edited | HetFormer |

🧮 **The dynamics.** Each of six genomic states has a concentration evolving under a **generator matrix**: predicted and constant rates occupy off-diagonal positions, and **negative row sums maintain mass balance**. Integrating the system through time gives the editing level at the final timepoint — so the output is not a regression on the target but **the consequence of a simulated process**.

⚖️ **Why mass balance is not a detail.** A generator matrix with negative row sums guarantees that probability is conserved: states exchange, nothing is created or destroyed. A free-form network predicting efficiency directly has no such guarantee and can produce outputs inconsistent with any physical process. **Constraints like this are how a model is prevented from being wrong in ways the data cannot reveal.**

🧮 **Clean separation of tasks.** Each pseudo-rate model uses only features biologically relevant to its own process. So the flap-synthesis model sees features bearing on reverse transcription, not on mismatch repair.

⚖️ **This separation is where the interpretability comes from, and it is structural rather than inferred.** Elsewhere on this site, interpretability means attributing a trained network's output to inputs after the fact, which describes correlations in the model rather than its function ([C.Origami](papers/corigami.md), [ML pitfalls](papers/ml-pitfalls.md)). Here, a learned quantity **is** a rate constant for a named step, so reading it is reading a parameter with mechanistic meaning, and a claim about mismatch repair can be checked against the rate that is *by construction* the mismatch repair rate. **The model is interpretable because of what it was built to compute, not because something was inferred about it afterwards.**

---

## 2. Results

🧮 **Five-fold cross-validation on the new datasets (Spearman ρ):**

| Model | ρ |
|---|---|
| **OptiPrime** | **0.745** (mean r = 0.693) |
| PRIDICT2.0-K562 | 0.590 |
| PRIDICT2.0-HEK | 0.538 |
| DeepPrime-FT | 0.399 |

All differences significant (Steiger's p < 10⁻³²³). On held-out test sets, OptiPrime reached mean ρ = 0.775.

🧮 **Ablations.** Removing the **time-evolution layer**, the **HetFormer pre-training**, or the **mechanistic assignment** of features to steps each significantly reduced performance.

⚖️ **The ablations are what make the mechanistic claim credible.** It would otherwise be possible that the mechanism was decorative and the performance came from scale — 297,962 experiments is a large dataset. That removing the ODE integration, or scrambling which features go to which rate, costs performance is evidence that **the structure is doing work**, and this is precisely the test that mechanism-flavoured models usually omit.

---

## 3. The two negative correlations, which must not be conflated

### 3a. Competitors' negative ρ — a failure

🧮 On the ATP1A3 test sites, **PRIDICT2.0 and DeepPrime-FT produced negative rank correlations at one site**. The authors' reading: following their top predictions could do **worse than choosing pegRNAs at random**.

🧮 OptiPrime's ATP1A3 correlations were positive but variable, 0.196 to 0.604, reaching about 0.79 after removing two protospacers that the Rule Set 3 nuclease score mispredicted.

⚖️ **Why a negative correlation is worse than a low one.** A ρ near zero means the model is uninformative; a negative ρ means it is **anti-informative** at that site, so acting on it is harmful. For a design tool whose entire purpose is prioritising which few guides to test, this is the failure that matters, and it is invisible in a pooled average across sites. **Per-site reporting is therefore not optional**, and OptiPrime's own honesty about its variability across the same sites is the right standard.

### 3b. $k_{\text{off,MutS}}$ with ρ = −0.42 — a validation

🧮 A **lower predicted off-rate means tighter MutS binding**, and tighter binding tracks with a **higher PE4:PE2 ratio**, i.e. more MMR-driven reversion of the edit. The negative correlation is therefore the **expected direction** and supports the model's learned mismatch-repair biology.

⚖️ **The distinction is the point.** The first negative correlation is a competitor's predictions failing; the second is OptiPrime's internal parameter behaving as mechanism predicts. **Only a mechanistic model can produce evidence of the second kind** — a black-box efficiency predictor has no internal quantity whose sign can be checked against theory. That is the strongest argument in the paper and the reason it is worth reading even outside editing.

---

## Limitations

- **Mechanistic structure is only as good as the mechanism assumed**; a step omitted or wrongly ordered is a bias no amount of data corrects.
- The **diffusion-limited on-rate** for MutS is an assumption, making affinity vary only through the off-rate.
- **HetFormer is pre-trained on simulated heteroduplexes**, so it inherits the simulator's assumptions.
- **Hand-picked features** encode prior belief about which factors matter for which step.
- **Variable per-site performance** persists, including for OptiPrime, and depends partly on an external nuclease score.
- **Cell-line-specific training** (HEK293T, HeLa) with the usual question of transfer to primary cells and in vivo contexts.

---

## Understanding questions

**Q1.** Explain the pseudo-rate-plus-ODE design and how it differs from predicting efficiency directly.

<details>
<summary>Show answer & key points</summary>

**Answer.** Instead of training one network to map a pegRNA design to an editing efficiency, the mechanism of prime editing is written down as a set of physical steps and a separate machine learning model predicts a rate for each. Binding and nicking by the prime editor gets one rate, flap synthesis by the reverse transcriptase another, reversible binding of the resulting heteroduplex by the mismatch repair proteins another, and mismatch-repair-independent repair of the heteroduplex two more, one for the unedited and one for the edited species. These predicted rates then populate the off-diagonal entries of a generator matrix describing six genomic states, with negative row sums so that mass is conserved, and the resulting system of ordinary differential equations is integrated through time to give the editing level at the final timepoint. The difference from direct prediction is that the output is not a regression on the target but the consequence of a simulated process: the model predicts how fast each step proceeds, and the efficiency is whatever those kinetics imply. Three consequences follow. The learned quantities are rate constants for named steps rather than uninterpreted intermediate activations, so they have mechanistic meaning and can be checked against theory. Conservation is guaranteed by the matrix structure, so the model cannot produce outputs inconsistent with any physical process, which a free-form network can. And extensions to related protocols such as nicking-guide and dual-pegRNA variants are natural, since those alter which states and transitions exist rather than requiring a new mapping to be learned from scratch.

**Key points:** rather than one network mapping design to efficiency, the mechanism is written as physical steps with a separate model predicting each rate, covering prime editor binding and nicking, reverse-transcriptase flap synthesis, reversible mismatch-repair protein binding of the heteroduplex, and mismatch-repair-independent repair of unedited and edited species; the rates fill a generator matrix over six genomic states with negative row sums conserving mass, and the ODE system is integrated through time to the final editing level; the output is thus the consequence of a simulated process rather than a regression on the target; consequences are that learned quantities are rate constants for named steps with mechanistic meaning checkable against theory, that conservation is structurally guaranteed so outputs cannot be physically inconsistent as a free-form network's can, and that extensions to nicking-guide and dual-pegRNA protocols are natural since they alter states and transitions rather than requiring a new learned mapping.

</details>

**Q2.** Why does assigning each pseudo-rate model only biologically relevant features matter?

<details>
<summary>Show answer & key points</summary>

**Answer.** Because it is what makes the learned quantities mean what they are called. If the flap-synthesis model were allowed to see features bearing on mismatch repair, it could compensate for errors in the repair rates by distorting the synthesis rate, and the resulting parameter would no longer be a synthesis rate but an uninterpretable mixture that happens to make the overall fit come out right. Restricting each model to features relevant to its own process removes that route, so a rate estimated as the mismatch repair off-rate is constrained to be determined by the things that could physically affect mismatch repair, and a claim about mismatch repair can therefore be checked against the quantity that is by construction the mismatch repair rate. This is the source of the model's interpretability, and it differs in kind from the interpretability claimed elsewhere in this literature. Normally interpretability means attributing a trained network's output to its inputs after the fact, which describes correlations present in the trained model rather than the function it computes, and a feature can receive high attribution without the network depending on it in the way the attribution suggests. Here the interpretation is structural: the model was built so that a particular learned number is a particular rate constant, so reading it is reading a parameter rather than inferring one. The cost of the separation should be acknowledged, since it encodes prior belief about which factors affect which step, and if that belief is wrong the restriction prevents the model from compensating; the ablation showing that scrambling the mechanistic assignment degrades performance is evidence that the assignment used is at least better than arbitrary.

**Key points:** it makes the learned quantities mean what they are called, since allowing a flap-synthesis model to see mismatch-repair features would let it compensate for repair-rate errors by distorting the synthesis rate, yielding an uninterpretable mixture that merely fits; restricting features constrains each rate to be determined by what could physically affect its step, so mismatch-repair claims can be checked against the quantity that is by construction the repair rate; this differs in kind from post-hoc attribution, which describes correlations in a trained model rather than the computed function and can assign high importance without corresponding dependence, whereas here interpretation is structural, with a learned number built to be a rate constant so reading it is reading a parameter; the cost is encoding prior belief about which factors affect which step, with no compensation available if that belief is wrong, and the ablation showing degraded performance when the mechanistic assignment is scrambled is evidence the assignment beats arbitrary.

</details>

**Q3.** Distinguish the two negative correlations reported and explain why conflating them would be a serious error.

<details>
<summary>Show answer & key points</summary>

**Answer.** The first is a competitor failure. On the ATP1A3 test sites, PRIDICT2.0 and DeepPrime-FT produced negative rank correlations at one site, meaning their predicted ordering of pegRNAs was inversely related to the measured efficiency there, so following their top recommendations at that site would have performed worse than selecting guides at random. The second is an internal validation of OptiPrime itself: the predicted mismatch-repair off-rate correlates at minus zero point four two with the ratio of editing under the mismatch-repair-deficient and mismatch-repair-proficient conditions, and this is the direction mechanism predicts, because a lower off-rate means tighter binding by the repair proteins and therefore more repair-driven reversion of the edit, which raises that ratio. Conflating them would be serious because they are opposite kinds of evidence. The first is a measurement of a model's unreliability at a site and the second is a confirmation that a learned parameter behaves as theory requires, so reading the second as a failure would discard the paper's strongest argument while reading the first as a technicality would understate a practical hazard. The deeper point is about what the second kind of evidence requires: only a model with internal quantities that correspond to named physical processes can be validated by checking the sign of one against mechanism, because a black-box efficiency predictor has no such quantity to check. That is why the mechanistic design yields a form of evidence unavailable to the alternatives, and it is the most transferable idea in the work.

**Key points:** the first is competitor failure, with PRIDICT2.0 and DeepPrime-FT giving negative rank correlations at an ATP1A3 site so their pegRNA ordering was inverse to measured efficiency and following their top picks would beat random selection in the wrong direction; the second is internal validation, with OptiPrime's predicted mismatch-repair off-rate correlating at minus zero point four two with the repair-deficient to repair-proficient editing ratio, the direction mechanism requires since a lower off-rate means tighter repair-protein binding and more repair-driven reversion raising that ratio; conflating them is serious because they are opposite kinds of evidence, one measuring unreliability at a site and the other confirming a parameter behaves as theory requires, so misreading the second discards the strongest argument and misreading the first understates a practical hazard; more deeply, only a model whose internal quantities correspond to named physical processes can be validated by checking a sign against mechanism, which a black-box predictor cannot, making this the most transferable idea.

</details>

**Q4.** Why is a negative rank correlation worse than a low one for a design tool, and what reporting does it imply?

<details>
<summary>Show answer & key points</summary>

**Answer.** Because the two correspond to different decisions. A correlation near zero means the predictions carry no information about efficiency at that site, so a user who follows them does no better than guessing but also no worse, and the cost is the wasted opportunity of having had a tool. A negative correlation means the predictions are anti-informative, so the guides ranked highest are systematically the worse ones and a user who follows the tool does worse than a user who ignores it, which converts the tool from useless into harmful. This matters especially for a design tool, because its entire function is to prioritise the small number of guides that will be synthesised and tested experimentally, so the top of the ranking is the only part that is ever used, and a tool that inverts the ordering directs resources precisely to the guides that will fail. The reporting implication is that per-site results are mandatory rather than supplementary, since a pooled correlation computed across many sites can be comfortably positive while concealing sites at which the ordering is reversed, and the user cannot know in advance which site they are at. Reporting should therefore include the distribution of per-site correlations, not only their mean, with attention to the lower tail, and should state how often the correlation falls below zero. OptiPrime's own reporting meets that standard by acknowledging variability across the same sites, with correlations ranging from about zero point two to zero point six and improving to roughly zero point eight only after removing two protospacers mispredicted by an external nuclease score, which is the honest form of the claim.

**Key points:** they correspond to different decisions, since a near-zero correlation means uninformative predictions where following them matches guessing at the cost of a wasted tool, whereas a negative correlation means anti-informative predictions where the highest-ranked guides are systematically worse so following the tool is worse than ignoring it, making it harmful rather than useless; this matters most for a design tool whose function is prioritising the few guides actually synthesised and tested, so only the ranking's top is used and an inverted ordering directs resources to the guides that will fail; reporting must therefore be per-site rather than supplementary, since a pooled correlation can be comfortably positive while concealing reversed sites the user cannot identify in advance; report the distribution of per-site correlations with attention to the lower tail and how often it falls below zero; OptiPrime meets this by acknowledging variability from about 0.2 to 0.6, improving to roughly 0.8 only after removing two protospacers mispredicted by an external nuclease score.

</details>

**Q5.** What do the ablations establish, and why are they the paper's most important control?

<details>
<summary>Show answer & key points</summary>

**Answer.** They establish that the mechanistic structure contributes to performance rather than being decorative. Removing the time-evolution layer, removing the HetFormer pre-training, or scrambling the mechanistic assignment of features to rates each significantly reduced accuracy, which means the model is not simply a large regression that happens to be described in kinetic language. This is the most important control because the alternative explanation is otherwise entirely plausible: the training set comprises nearly three hundred thousand editing experiments across forty contexts, including nearly seventy-five thousand newly generated measurements over more than a thousand target sites, and a dataset of that size can support a flexible model that reaches high accuracy with no mechanistic content whatsoever. Without the ablations, a reader could reasonably conclude that the mechanism was an interpretive framing applied to a conventional fit, and that the gain over competitors came from the data rather than the design. The ablation on the mechanistic assignment is the most pointed of the three, because scrambling which features feed which rate preserves the architecture, the parameter count and the data while removing only the correspondence between learned quantities and physical steps; a performance drop under that manipulation is direct evidence that the correspondence is load-bearing. This is also the test that mechanism-flavoured models usually omit, since it is the one that can embarrass them, which is why its presence should raise confidence in the claim and its absence elsewhere should lower confidence in similar claims.

**Key points:** they establish that mechanistic structure contributes to performance rather than decorating it, since removing the time-evolution layer, removing HetFormer pre-training, or scrambling the feature-to-rate assignment each significantly reduced accuracy, so the model is not a large regression described in kinetic language; it is the most important control because the alternative is plausible, with nearly three hundred thousand experiments across forty contexts including nearly seventy-five thousand new measurements over a thousand-plus sites being enough to support a flexible high-accuracy model with no mechanistic content, so without ablations a reader could conclude the mechanism was interpretive framing and the gain came from data; the mechanistic-assignment ablation is most pointed since scrambling feature routing preserves architecture, parameter count and data while removing only the learned-quantity-to-step correspondence, so a drop is direct evidence that correspondence is load-bearing; it is also the test such models usually omit because it can embarrass them, so its presence raises confidence and its absence elsewhere lowers it.

</details>

**Q6.** What does mechanistic structure cost?

<details>
<summary>Show answer & key points</summary>

**Answer.** It costs flexibility, and specifically it introduces a class of error that data cannot correct. A free-form model that is given enough data can in principle learn any mapping from design to efficiency, including dependencies its designers did not anticipate, whereas a mechanistic model can only represent processes that were written into it, so a step omitted from the scheme, a step placed in the wrong order, or a dependency that falls outside the assumed structure produces a bias that persists however many experiments are added. Several specific commitments are visible here. The on-rate of the mismatch repair proteins is assumed diffusion-limited, so affinity is permitted to vary only through the off-rate, which is a reasonable simplification but a simplification. The features supplied to each rate model are hand-picked, which encodes prior belief about what affects what and prevents compensation if that belief is wrong. The network supplying the repair-related rates is pre-trained on sixty-four million simulated heteroduplexes, so it inherits whatever the simulator assumes about heteroduplex behaviour, and errors there propagate into rates that are then interpreted as physical. The state space is fixed at six states, which is a modelling choice about granularity. The compensating argument is that these commitments are explicit and therefore checkable, whereas a black-box model's implicit assumptions are not, and that the ablations give evidence the assumed structure is better than arbitrary alternatives. The general trade is the standard one between inductive bias and flexibility: bias helps when it is approximately right and hurts when it is wrong, and its value depends on how much is actually known about the mechanism, which in prime editing is a great deal.

**Key points:** it costs flexibility and introduces error that data cannot correct, since a free-form model can in principle learn any mapping including unanticipated dependencies whereas a mechanistic model represents only what was written in, so an omitted or misordered step or a dependency outside the structure biases results however many experiments are added; specific commitments include the diffusion-limited mismatch-repair on-rate letting affinity vary only through the off-rate, hand-picked per-rate features encoding prior belief and preventing compensation if wrong, pre-training on sixty-four million simulated heteroduplexes inheriting the simulator's assumptions which propagate into physically interpreted rates, and a fixed six-state space as a granularity choice; the compensating argument is that these are explicit and checkable while a black box's are not, and the ablations evidence that the assumed structure beats arbitrary alternatives; the general trade is inductive bias against flexibility, bias helping when approximately right and hurting when wrong, with value set by how much is known about the mechanism, which for prime editing is a great deal.

</details>

**Q7.** How does this page complicate the attribution-is-not-function argument made elsewhere on this site?

<details>
<summary>Show answer & key points</summary>

**Answer.** It does not refute it but shows that it applies to a particular route to interpretability rather than to interpretability as such. The argument made repeatedly across this site is that attributing a trained network's output to its inputs describes correlations present in the trained model rather than the function it computes, so a feature can be assigned high importance without the model depending on it in the way the attribution implies, and a motif recovered from a first convolutional layer says nothing about what deeper layers do. That argument is about inference performed on a model after training. The design here obtains interpretability by a different route, namely construction: a learned quantity is a rate constant for a named physical step because the architecture was built so that it occupies that position in a kinetic scheme, and the features it may depend on are restricted to those relevant to that step. There is consequently nothing to infer, and a claim about mismatch repair can be checked against the quantity that is by definition the mismatch repair rate, which is what permits the validation by sign that a black-box predictor cannot produce. The complication is therefore constructive rather than contradictory: interpretability obtained by post-hoc attribution remains weak for the reasons given elsewhere, while interpretability obtained by structuring the model after a known mechanism is stronger, and the price is the loss of flexibility described above. The practical rule is that interpretability claims should be classified by their route, and that where a mechanism is well understood, building it in is preferable to fitting freely and interpreting afterwards.

**Key points:** it refines rather than refutes the argument, which concerns a particular route to interpretability; the standard argument is that attribution describes correlations in a trained model rather than its computed function, so high importance need not reflect corresponding dependence and a first-layer motif says nothing about deeper layers, and this concerns inference performed after training; here interpretability comes by construction, with a learned quantity being a rate constant for a named step because the architecture places it there in a kinetic scheme and restricts its features to relevant ones, so nothing need be inferred and a mismatch-repair claim is checkable against the definitionally mismatch-repair rate, enabling the sign validation a black box cannot produce; the complication is constructive, with post-hoc attribution still weak and mechanism-structured interpretability stronger at the price of flexibility; practically, classify interpretability claims by route and prefer building in a well-understood mechanism to fitting freely and interpreting afterwards.

</details>
