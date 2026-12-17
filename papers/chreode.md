# Chreode: A World Model for the Cell

**Paper:** Chreode (arXiv 2605.28111, 2026) — a "cell world model": a learned dynamical model of cell state that can be rolled forward under actions, rather than a one-step predictor. Check the preprint for the state space, action encoding and rollout horizon before quoting specifics.
**Lecture link:** Perturbation and trajectory blocks. Compare [RNA velocity](papers/rna-velocity.md), [Waddington-OT / moscot](papers/waddington-ot.md), [GEARS](papers/gears.md), [State](papers/state.md), [CDState](papers/cdstate.md) and the critiques in [Systema](papers/systema.md) and [BiPert](papers/bipert.md).
**Keywords:** world model, latent dynamics, action-conditioned rollout, chreode, Waddington landscape, canalisation, trajectory, compounding error, one-step versus multi-step prediction, counterfactual simulation, identifiability of dynamics from snapshots, optimal transport, RNA velocity

> **🔑 INPUT → OUTPUT**
>
> | | Specification |
> |---|---|
> | **State** | A latent representation of a cell's state, learned from expression data |
> | **Action** | A perturbation, signal or condition applied at a point in time |
> | **Dynamics** | A learned transition model: next latent state given current state **and** action |
> | **Output** | A **rollout** — a trajectory of predicted states over multiple steps, decodable to expression at each step |
> | **Intended use** | Counterfactual simulation: "what happens to this cell if I do X, then Y?" — a question no one-step predictor can answer |
> | **Name** | A *chreode* is Waddington's term for a canalised developmental pathway: a valley in the epigenetic landscape that buffers a trajectory against perturbation |

> **TL;DR.** Perturbation models predict a single endpoint: cell plus perturbation gives perturbed cell. A **world model** instead learns a transition function, so states can be rolled forward step by step and actions can be **composed** — sequential perturbations, timed interventions, or an action followed by relaxation. The appeal is that this is the form a biologist's question actually takes. The difficulty is severe and should lead any answer: **single-cell data is destructive**, so each cell is observed once, and a dynamical model must be identified from **snapshots of different cells** rather than from trajectories of the same one.

> **🧭 EXAM USE.** This is the page for the **identifiability of dynamics from snapshot data** argument, which recurs in RNA velocity and Waddington-OT. Be ready to (i) state why snapshots under-determine dynamics, (ii) list the assumptions each method adds to close the gap, (iii) explain compounding error in rollouts and how to measure it, and (iv) say what the Waddington framing buys and what it only asserts.

---

## 0. The problem, in plain terms

🧮 **The fundamental obstacle, and it is not a modelling choice.** Measuring a cell's transcriptome destroys the cell. There is therefore **no measured trajectory of any single cell** — only a population of cells each observed at one instant. A dynamical model says how a state evolves, but the data contains no state transitions, only a cloud of states.

🧮 **What follows mathematically.** Many different dynamics produce the same distribution of states. A population could be a slow flow through a long path, or fast flow through a short one, or two separate processes whose endpoints happen to coincide. **Distributions of states do not determine the flow between them**, which is why every method in this family must add an assumption to pick one. The assumptions are the real content:

| Method | Assumption added |
|---|---|
| **[RNA velocity](papers/rna-velocity.md)** | Unspliced-to-spliced kinetics give each cell a local **direction** vector, so the flow is read off chemistry rather than inferred from the cloud |
| **[Waddington-OT / moscot](papers/waddington-ot.md)** | Cells move as little as possible between timepoints — **optimal transport** selects the minimal-cost coupling among all couplings consistent with the two distributions |
| **Chreode-style world models** | A **parametric transition function** plus whatever regularisation makes rollouts smooth; plus, in the naming, Waddington **canalisation** — that trajectories lie in valleys and are buffered |

⚖️ **So the honest framing of this paper.** It is not that a world model recovers dynamics the other methods miss; it is that it **encodes a different assumption**, namely that a single learned transition function explains the population, and gains in return the ability to **compose actions** — which optimal transport and velocity cannot do, because neither has a notion of an action at all. **That compositional capability is the contribution; the identifiability problem is unsolved by all three.**

---

## 1. Why composition is the point

🧮 **What a one-step model cannot express.** GEARS, State and similar models map (cell, perturbation) to a perturbed profile. They can answer "what does knocking out gene A do?" They cannot answer, even in principle:

- *"What happens if I knock out A, wait 48 hours, then add drug B?"* — this needs the state after A as the input to B, which requires a composable transition.
- *"Does the effect of A persist or relax?"* — requires time.
- *"Is there an order effect between A and B?"* — requires sequencing of actions, which is where real biology lives (differentiation protocols are ordered recipes).

⚖️ **And the price: compounding error.** A rollout applies the transition function repeatedly, so an error at step one becomes the input to step two. If the per-step error is $\epsilon$ and errors accumulate even sub-linearly, long rollouts drift off the data manifold entirely, at which point the model is extrapolating in a region where it was never trained and its outputs are unconstrained. **This is the central technical failure mode of all world models**, and the diagnostics are specific: report accuracy as a function of rollout length, not at one horizon; report whether rolled-out states remain within the support of the training data; and compare against a baseline that applies the one-step model independently rather than compositionally.

---

## 2. The Waddington framing

🧮 **What a chreode is.** Waddington pictured development as a ball rolling down a landscape of branching valleys. A **chreode** is one such valley: a canalised path, meaning the trajectory is **buffered** — small perturbations are corrected and the cell returns to the path, whereas a sufficiently large perturbation moves it into a neighbouring valley and it then proceeds down a different path.

🧮 **Why this is a substantive and testable claim rather than decoration.** Canalisation predicts specific, checkable behaviour from a dynamical model:

| Prediction | Test |
|---|---|
| **Attractor structure** | Small perturbations to a rolled-out state should decay back toward the trajectory, not accumulate |
| **Thresholds** | There should exist a perturbation magnitude beyond which the trajectory switches basin rather than returning — a discontinuity, not a gradient |
| **Hysteresis** | Returning the perturbation to zero after a switch should not return the cell to the original path |

⚖️ **And the warning.** Naming a model after the landscape does not establish that it has learned one. **The landscape must be demonstrated** — by perturbing latent states and measuring return, by locating thresholds, by showing basins — and if the paper only invokes the metaphor, the framing is rhetorical. This is a distinction worth making explicitly in an exam, because it generalises: a model named for a biological concept has not thereby implemented it.

---

## 3. Evaluation (Results)

| Task | What it shows | What to demand |
|---|---|---|
| **One-step prediction** | Basic competence | The same baselines as any perturbation model: mean delta, tuned simple model |
| **Multi-step rollout against time-course data** | The actual claim | Error versus horizon curve; on-manifold check; comparison with repeated one-step application |
| **Sequential / combinatorial perturbations** | Composition | Held-out *combinations*, with single perturbations seen — and an additivity baseline, since many combinations are simply additive |
| **Canalisation properties** | The framing | Perturb-and-return experiments in latent space; threshold localisation |

⚖️ **The additivity baseline deserves emphasis.** For a claim about combinations, the baseline that matters is "add the two single-perturbation deltas." Much genetic interaction is weak, so additivity is a strong predictor, and a model beating it only on the minority of genuinely epistatic pairs should report that subset separately rather than averaging it away.

---

## Limitations

- **Identifiability from snapshots is unsolved**, and the learned transition function is one of many consistent with the data; its particular choice is set by architecture and regularisation, not by evidence.
- **Compounding error** limits useful horizons, and horizon-dependent reporting is essential.
- **Time is not directly observed** in most single-cell data, so the step size of the transition has no fixed physical interpretation unless anchored to a time course.
- **The Waddington framing is a hypothesis**, testable but often untested.
- **Combination evaluation needs an additivity baseline**, absent which the claim is unsupported.
- **It inherits all benchmark critiques** — if one-step performance is already at the mean-baseline margin, multi-step claims rest on a shaky foundation.

---

## Exam-style questions

**Q1.** Why does snapshot data under-determine dynamics?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Because measuring a cell's transcriptome destroys the cell, so no single cell is ever observed twice and the data contains no state transitions at all, only a population of cells each captured at one instant. A dynamical model describes how a state evolves into the next state, but what is available is a cloud of states with no arrows between them. Mathematically, many different dynamics generate the same distribution of states: a population could reflect slow flow along a long path or fast flow along a short one, since only the occupancy of states is observed and not the rate at which they are traversed, and it could equally reflect two separate processes whose state distributions happen to overlap, or a single process traversed in either direction, since a distribution carries no arrow of time. The consequence is that no amount of data of this kind identifies the flow, and every method in this family must supply an additional assumption to select one dynamics among the many consistent with the observations. Those assumptions are the real scientific content of each method and should be named when comparing them. RNA velocity assumes that unspliced-to-spliced kinetics give each cell a local direction, so the flow is read off chemistry rather than inferred from the cloud. Waddington-OT and moscot assume that cells move as little as possible between timepoints, using optimal transport to select the minimal-cost coupling consistent with the two measured distributions. A world model assumes that one parametric transition function explains the population, with regularisation determining which. None of these solves identifiability; each trades it for a different assumption whose plausibility must be argued separately.

**Grading keywords:** measurement is destructive, so no trajectories exist, only a cloud of states (0.75); many dynamics generate the same distribution, with the slow-long versus fast-short and overlapping-processes examples and no arrow of time (0.75); every method must add an assumption, which is its real content (0.5); names velocity's splicing kinetics, OT's minimal movement, and the world model's parametric transition (0.75); none solves identifiability (0.25).

</details>

**Q2.** What can a world model express that a one-step perturbation model cannot?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Composition of actions over time, which is the form most biological questions actually take. A one-step model maps a cell and a perturbation to a perturbed profile and can therefore answer what a single knockout does, but it cannot in principle answer three kinds of question. It cannot answer what happens if gene A is knocked out, the cells are left for forty-eight hours, and then drug B is added, because that requires the state after A to serve as the input for B, which needs a transition function that can be applied repeatedly rather than a single mapping. It cannot answer whether an effect persists or relaxes, because relaxation is a property of the dynamics over time and the one-step model has no time variable. And it cannot answer whether there is an order effect between two interventions, that is whether A then B differs from B then A, which requires actions to be sequenced; order effects are where much real biology lives, since differentiation protocols are precisely ordered recipes of signals applied in sequence, and the reason a protocol works is frequently that an earlier signal makes a cell competent to respond to a later one. That competence relation is invisible to a model without state. The price for this capability is compounding error, since a rollout feeds each prediction into the next, so a per-step error propagates and long rollouts can drift off the data manifold entirely into regions where the model was never trained and its outputs are unconstrained; that is the central technical failure mode of world models generally.

**Grading keywords:** composition of actions over time as the core capability (0.5); the sequential-intervention case requiring the intermediate state as input (0.75); persistence and relaxation requiring time (0.5); order effects, with differentiation protocols as ordered recipes and competence as the mechanism (0.75); compounding error as the price, with drift off the manifold (0.5).

</details>

**Q3.** Explain compounding error and how to report it honestly.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** A rollout applies the learned transition function repeatedly, using each predicted state as the input for the next step, so an error introduced at one step is not corrected but becomes part of the input to the following step. Even if per-step error is small, repeated application moves the predicted state progressively away from the region of state space occupied by real cells, and once a state lies outside the support of the training data the model is extrapolating in a region where nothing constrained it, so its outputs there are arbitrary rather than merely inaccurate. The failure is often not graceful: predictions can remain superficially plausible, since the decoder still produces expression-like vectors, while being dynamically meaningless. Honest reporting therefore requires three things beyond a single accuracy number. First, accuracy as a function of rollout length rather than at one chosen horizon, since a result reported at a short horizon says nothing about the long-horizon behaviour that motivates the model, and the curve's shape is the informative object. Second, an on-manifold check at each step, for example the distance from a rolled-out state to its nearest real cells or its likelihood under a density model fitted to the data, which reveals whether the trajectory has left the region where predictions mean anything. Third, a comparison against the natural baseline of applying a one-step model independently rather than compositionally, because if composition does not beat independent application then the dynamical structure is contributing nothing. A fourth useful diagnostic is teacher forcing: rolling out from real intermediate states rather than from predicted ones separates one-step accuracy from error accumulation.

**Grading keywords:** errors feed forward as inputs, so they propagate rather than being corrected (0.75); states drift outside the training support where outputs are unconstrained (0.75); failure is not graceful, outputs stay plausible while becoming meaningless (0.5); report accuracy versus horizon as a curve (0.5); on-manifold checks and the independent-one-step baseline (0.75); teacher forcing to separate one-step error from accumulation (0.25).

</details>

**Q4.** What is a chreode, and what would show the model has learned one?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Waddington pictured development as a ball rolling down a landscape of branching valleys, and a chreode is one such valley: a canalised path along which a trajectory is buffered, so that small perturbations are corrected and the cell returns to the path, while a sufficiently large perturbation pushes it into a neighbouring valley after which it proceeds down a different path. The framing makes three specific and testable predictions about a dynamical model, and demonstrating them is what would show the model has learned a landscape rather than merely being named after one. First, attractor structure: perturbing a rolled-out latent state by a small amount should produce a trajectory that decays back toward the unperturbed one, so the perturbation's effect shrinks with time rather than persisting or growing, and this can be measured directly as the divergence between perturbed and unperturbed rollouts as a function of perturbation magnitude. Second, thresholds: there should exist a magnitude beyond which the trajectory switches basin and does not return, giving a discontinuity in that divergence curve rather than a smooth gradient, and locating that threshold is a positive result. Third, hysteresis: once a switch has occurred, returning the perturbation to zero should not return the cell to its original path, since the landscape's structure and not the current input determines where it goes. The warning that belongs with this is general: naming a model after a biological concept does not implement the concept, so if the paper invokes the metaphor without the perturb-and-return experiments, the threshold localisation and the basin structure, the framing is rhetorical rather than demonstrated.

**Grading keywords:** defines a chreode as a canalised buffered valley with basin switching under large perturbation (0.75); attractor structure, with decay of small perturbations measured as divergence versus magnitude (0.75); thresholds producing a discontinuity rather than a gradient (0.75); hysteresis after a switch (0.5); naming is not implementing, so the experiments must be shown (0.5).

</details>

**Q5.** Compare the assumptions of RNA velocity, Waddington-OT and a world model.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** All three confront the same gap, that state distributions do not determine flow, and each closes it differently. RNA velocity assumes a kinetic model of transcription and splicing, in which the ratio of unspliced to spliced transcript for a gene indicates whether that gene is being induced or repressed, so each cell receives a local direction vector derived from chemistry rather than from the shape of the population. Its strength is that the direction is local and per-cell and requires no timepoints; its weaknesses are that the kinetic model assumes constant rates that are known to vary between genes and conditions, that unspliced counts are sparse and noisy, and that the inferred direction is a rate in an abstract sense whose magnitude has no calibrated time units. Waddington-OT and moscot assume that between two measured timepoints cells move as little as possible, so among all couplings consistent with the two observed distributions the minimal-cost one is selected. Its strength is that it uses real temporal information and yields population-level couplings with a clear objective; its weaknesses are that minimal movement is an assumption rather than a fact, that it requires timepoints which many datasets lack, and that it describes transport between distributions rather than a mechanism, so it cannot be queried about an intervention. A world model assumes a single parametric transition function explains the population, with regularisation selecting among the many that fit. Its distinctive strength is that it is the only one of the three with a notion of an action, so it can compose interventions; its weakness is that its particular solution is determined by architecture and regularisation rather than by evidence, and it adds compounding error. None solves identifiability.

**Grading keywords:** velocity assumes splicing kinetics giving per-cell directions, with rate-constancy, sparsity and uncalibrated magnitude as weaknesses (0.75); OT assumes minimal movement between timepoints, with the assumption, timepoint requirement and lack of mechanism as weaknesses (0.75); the world model assumes one parametric transition, with architecture-determined solutions and compounding error (0.75); only the world model has actions and can compose interventions (0.5); none solves identifiability (0.25).

</details>

**Q6.** What baseline must a combination-perturbation claim beat?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Additivity: the prediction obtained by adding the two single-perturbation deltas. This is the baseline that matters because much genetic interaction is weak, so for the majority of pairs the combined effect is approximately the sum of the individual effects, and a model that captures nothing but additivity will score well on an aggregate metric over all pairs. A model claiming to predict combinations must therefore be evaluated against additivity on exactly the same split and, more importantly, must report performance separately on the subset of pairs that are genuinely epistatic, since averaging the epistatic minority into the additive majority hides whether the model captured interaction at all. Identifying that subset requires defining epistasis operationally, for instance as pairs whose measured combined delta differs from the additive prediction by more than the experimental reproducibility allows, which is itself estimated from replicate split-halves so that the designation is not noise-driven. The split must also be right: single perturbations should be seen in training and the combination held out, which tests composition, and a stronger version holds out combinations in which one member's singleton is also unseen, which tests composition and generalisation together. Two further baselines are worth including. A multiplicative or dominance model, in which the combined effect is the larger of the two singles, captures a different common pattern and is nearly as cheap. And nearest-neighbour retrieval over measured combinations tests whether the model generalises or merely interpolates among pairs it has seen, which is the same question that threatens perturbation models generally.

**Grading keywords:** additivity as the primary baseline, because most interactions are weak (0.75); separate reporting on the genuinely epistatic subset rather than averaging (0.75); operational definition of epistasis against the reproducibility ceiling from replicates (0.5); split design, singles seen with combinations held out, and the stronger unseen-singleton version (0.5); dominance and retrieval as additional baselines (0.5).

</details>

**Q7.** Why does the absence of observed time matter?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Because a transition function's step has no physical meaning unless it is anchored to measured time, so without that anchor the model's rollout is an ordering rather than a schedule. Three consequences follow. Predictions cannot be matched to experiments, since a biologist asking what the cells look like after forty-eight hours needs a mapping from model steps to hours, and without it a rollout of ten steps cannot be compared with any particular measurement. Rates become unidentifiable in the same way they are for RNA velocity, where the inferred direction has no calibrated magnitude, so a fast process and a slow one traversing the same path are indistinguishable. And the step size becomes a free parameter that interacts with compounding error, since the same predicted endpoint can be reached by few large steps or many small ones with very different accumulated error, meaning reported rollout accuracy depends on an arbitrary discretisation choice. The fix is to anchor the model to time-course data, training or validating against populations measured at known intervals so that steps acquire units, which is precisely what Waddington-OT requires by construction and what gives its couplings an interpretation. Where no time course is available, the honest presentation is to describe rollouts as ordered sequences of states rather than as predictions at particular times, and to avoid claims about persistence or relaxation rates, which are explicitly temporal. The general lesson is that a dynamical model without a clock is a model of a path, and claims about speed, duration or timing require data that contains time.

**Grading keywords:** without anchoring, a step has no physical meaning and a rollout is an ordering not a schedule (0.75); predictions cannot be matched to timed experiments (0.5); rates are unidentifiable, as with velocity's uncalibrated magnitudes (0.5); step size is a free parameter interacting with compounding error, making accuracy discretisation-dependent (0.75); the fix is time-course anchoring, as OT requires; otherwise claims must avoid timing (0.5).

</details>

**Q8.** Is the world-model framing worth its cost?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** It depends entirely on whether composition is demonstrated, because composition is the only thing the framing buys and it brings substantial costs. The costs are concrete: a transition function must be identified from data containing no transitions, which means its particular form is chosen by architecture and regularisation rather than determined by evidence; rollouts compound error, so useful horizons may be short; without observed time, steps have no units; and every one-step benchmark critique still applies, so if single-step performance sits near the mean-predictor margin then multi-step claims rest on a weak foundation. Against that, the benefit is real and unique, since neither optimal transport nor RNA velocity has any notion of an action and therefore neither can answer an interventional question at all, let alone a sequential one, while one-step perturbation models can answer single interventions but cannot compose them. Biological practice is full of composed interventions, most obviously differentiation protocols, so a method addressing them is attacking a question the field cannot currently ask. The verdict I would defend is conditional: the framing is worth its cost if the paper demonstrates held-out sequential or combinatorial prediction beating both an additivity baseline and independent application of a one-step model, reports accuracy against rollout horizon with on-manifold checks, and tests at least one canalisation prediction such as perturb-and-return. If it reports only one-step performance and invokes the landscape metaphor, then it has paid all the costs for a capability it has not shown, and should be read as a promising formulation rather than a result.

**Grading keywords:** names the costs, unidentified transition, compounding error, no time units, inherited one-step critiques (0.75); the unique benefit, since OT and velocity have no actions and one-step models cannot compose (0.75); biological practice composes interventions, so the question is otherwise unaskable (0.5); gives a conditional verdict with the specific evidence required (0.75).

</details>

**Q9.** Design the study that would validate a cell world model.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** I would make composition and horizon the primary endpoints rather than one-step accuracy. The data would be a time course with at least three timepoints under several interventions, including sequential ones applied in both orders, since order effects are the sharpest test of a state-dependent model and cannot be faked by a one-step predictor. The splits would hold out whole combinations with singles seen, a harder set with one singleton also unseen, and at least one intervention order never seen in training. Evaluation would report accuracy as a curve against rollout horizon, with an on-manifold measure at each step, teacher-forced rollouts alongside free-running ones to separate one-step error from accumulation, and comparisons against additivity, dominance, independent one-step application, and nearest-neighbour retrieval over measured combinations. Every number would carry the split-half reproducibility ceiling for the relevant perturbation so that scores are interpretable as fractions of the achievable. Separately, I would test the canalisation claims directly by perturbing latent states at controlled magnitudes and measuring divergence between perturbed and unperturbed rollouts, looking for decay at small magnitudes, a threshold at which divergence becomes permanent, and hysteresis after a switch; a located threshold would be the single most convincing result, because no competing method predicts one. Finally I would anchor steps to time using the time course and report whether predicted relaxation timescales match measured ones. The outcome that would convince me is correct prediction of an order effect in a held-out intervention pair, at a horizon where on-manifold checks still pass, with the additivity and independent-one-step baselines clearly beaten.

**Grading keywords:** time course with sequential interventions in both orders as the data design (0.75); splits holding out combinations, unseen singletons and unseen orders (0.75); horizon curves, on-manifold checks, teacher forcing, and the four baselines (0.75); reproducibility ceiling for interpretability (0.5); direct canalisation tests with decay, threshold and hysteresis, and time anchoring (0.75); states the convincing outcome, a held-out order effect (0.25).

</details>
