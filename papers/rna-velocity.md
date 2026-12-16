# RNA Velocity: velocyto, scVelo, and the Case Against Them

**Papers:** La Manno, G. *et al.* "RNA velocity of single cells." *Nature* 560, 494–498 (2018) — **velocyto** · Bergen, V., Lange, M., Peidli, S., Wolf, F. A. & Theis, F. J. "Generalizing RNA velocity to transient cell states through dynamical modeling." *Nature Biotechnology* 38, 1408–1414 (2020) — **scVelo** · Bergen, V., Soldatov, R. A., Kharchenko, P. V. & Theis, F. J. "RNA velocity — current challenges and future perspectives." *Molecular Systems Biology* 17, e10282 (2021) — the community's own review · **Critiques:** Gorin, G., Fang, M., Chari, T. & Pachter, L. "RNA velocity unraveled." *PLoS Computational Biology* 18, e1010492 (2022); Zheng, S. C. *et al.* "Pumping the brakes on RNA velocity — understanding and interpreting RNA velocity estimates." *Genome Biology* 24, 246 (2023) · **Successors:** CellRank, CellRank 2, veloVI, DeepVelo.
**Lecture link:** L9/L10 (trajectories) — the **directional** alternative to pseudotime. Compare the [trajectory benchmark](papers/trajectory-benchmark.md) (pseudotime has no direction), [Waddington-OT](papers/waddington-ot.md) (direction from measured time), [GeneTrajectory](papers/genetrajectory.md).
**Keywords:** unspliced, spliced, intronic reads, splicing kinetics, steady-state model, dynamical model, EM, phase portrait, almond shape, transcriptional boost, multiple kinetic regimes, time-constant rates, velocity projection, CellRank, fate probabilities, veloVI, cell-specific kinetics, direction of differentiation

> **TL;DR.** Pseudotime orders cells but has **no direction** — the root must be supplied from outside. RNA velocity claims to recover direction from a *single snapshot*, by exploiting a quirk of the data: standard scRNA-seq protocols capture **intronic** reads, so unspliced (new) and spliced (mature) transcripts can be counted separately. If a gene has more unspliced transcript than steady state would imply, it is being induced; if less, repressed. The imbalance is (cite index="110-1">"the time derivative of the gene expression state", a vector that "predicts the future state of individual cells on a timescale of hours."</cite> **velocyto** used a steady-state assumption; **scVelo** replaced it with a full dynamical model fitted by EM. Then the critiques arrived — and they are severe.

> **🧭 EXAM USE.** This is the course's best example of **a beautiful idea with fragile assumptions**. Know (1) the biological mechanism and why intronic reads make it possible at all; (2) the steady-state → dynamical-model progression; (3) **the four assumption failures** (multiple kinetic regimes, transcriptional boosts, high noise, time-constant rates); (4) that (cite index="114-1">scVelo has been shown to fail to identify, and even reverse, a trajectory</cite> — a reversed arrow is worse than no arrow.

---

## 0. The paper section by section

| Paper | What it established |
|---|---|
| **velocyto** (La Manno 2018) | The idea and the **steady-state estimator**: unspliced-versus-spliced imbalance gives a per-gene velocity, and the vectors assemble into a field that recovers known developmental direction |
| **scVelo** (Bergen 2020) | The **dynamical model**: drops the steady-state assumption, fits full transcription, splicing and degradation kinetics per gene by expectation-maximisation, and so extends velocity to **transient** states that never reach steady state |
| **Bergen 2021 review** | The community's own account of the limits: (cite index="110-1">it grants that velocity "has enabled the recovery of directed dynamic information from single-cell transcriptomics" while devoting itself to examples where the vector is not compatible with known biology</cite> |
| **Gorin 2022, "RNA velocity unraveled"** | Reframes the assumptions in terms of stochastic dynamics, and shows velocyto and scVelo emerge as **approximations**; reports a case where (cite index="114-1">scVelo fails to identify and even reverses the trajectory, suggesting totally different causal relationships between cell types</cite> |
| **Zheng 2023, "Pumping the brakes"** | (cite index="112-1">Systematic account of what the estimates mean and how to interpret them, noting that the limitations are still not well understood</cite> |
| **CellRank / CellRank 2 / veloVI / DeepVelo** | (cite index="110-1">CellRank turned velocity into probabilistic fate maps; the 2024 deep-learning turn — veloVI, CellRank 2 — added what the method most needed</cite>, and DeepVelo adds **cell-specific kinetics** |

---

## 1. The mechanism

RNA is transcribed with introns, then spliced. Standard droplet scRNA-seq protocols capture some **intronic** reads, so for each gene and each cell you can count **unspliced** ($u$) and **spliced** ($s$) molecules separately. A simple kinetic model:

$$
\frac{du}{dt} = \alpha(t) - \beta u, \qquad \frac{ds}{dt} = \beta u - \gamma s
$$

with $\alpha$ the transcription rate, $\beta$ the splicing rate and $\gamma$ the degradation rate. **Velocity** is $ds/dt = \beta u - \gamma s$.

🧮 **Why this gives direction from a snapshot, which pseudotime cannot.** Pseudotime places cells on a curve by similarity, and a curve has no intrinsic orientation — reversing it leaves every pairwise distance unchanged, which is exactly why the [trajectory benchmark](papers/trajectory-benchmark.md)'s cordist metric is direction-insensitive and why a root cell must be designated from outside. Velocity instead reads direction off a **within-cell** quantity: unspliced transcript is the *precursor* of spliced transcript, so an excess of unspliced relative to the steady-state ratio means the gene's spliced level is about to rise. Time's arrow is recovered from the **chemistry of the measurement**, not from the geometry of the data — which is why it is a genuinely different kind of evidence, and why the idea is so attractive.

**The steady-state estimator (velocyto).** Assume that in the extremes of expression the system is at steady state, where $ds/dt = 0$ and so $u = (\gamma/\beta)s$. Fit that ratio as a line through the upper and lower quantiles of the $(s,u)$ phase portrait; residuals above the line are induction, below it repression.

**The dynamical model (scVelo).** Fit $\alpha$, $\beta$, $\gamma$ and a latent time per gene by expectation-maximisation, with no steady-state requirement, which lets velocity be estimated for **transient** populations that never reach steady state — the point of the 2020 paper.

⚖️ **The diagnostic to remember.** (cite index="111-1">Velocity can only be inferred robustly if the underlying model assumptions approximately hold, and to check them the phase portraits should be studied to verify that they exhibit the expected almond shape.</cite> An almond-shaped $(s,u)$ portrait is the signature of a gene going up and coming back down under constant rates; a portrait that is not almond-shaped is telling you the model does not fit that gene.

---

## 2. The four assumption failures

The community review and the critiques converge on the same list. (cite index="108-1">Bergen and colleagues highlight examples where the RNA velocity vector is not compatible with the known biology of the system, and propose that this is due to assumptions of multiple kinetic regimes, transcriptional boosts, high noise, or time-constant rates of transcription, splicing and degradation.</cite>

| Assumption | What breaks it | Consequence |
|---|---|---|
| **A single kinetic regime per gene** | Genes with more than one induction/repression cycle, or different regimes in different lineages | The fitted model averages incompatible regimes and the inferred direction is a compromise between them |
| **No transcriptional boosts** | A sudden increase in transcription rate mid-trajectory | Looks like induction where the state is actually already mature, so the arrow points the wrong way |
| **Low noise** | scRNA-seq is extremely sparse, and unspliced counts are far sparser than spliced | The estimator divides small noisy numbers; (cite index="116-1">most approaches handle the high noise level by smoothing, which limits the time horizon over which velocity is meaningful</cite> |
| **Time-constant rates** | (cite index="116-1">Degradation rates vary across cell types and states, so time- and state-dependent kinetic parameters violate the assumptions of traditional models and lead to velocity trends inconsistent with prior knowledge</cite> | The ratio $\gamma/\beta$ fitted globally is wrong per cell type — which is exactly what DeepVelo's cell-specific kinetics addresses |

⚖️ **Two further problems that are not about the kinetics at all.**

**(a) Projection.** (cite index="111-1">Projecting the high-dimensional velocity vectors onto a low-dimensional representation of the data may be misleading.</cite> The arrows everyone looks at are a 2D projection of a 20,000-dimensional vector field onto a UMAP, and (cite index="114-1">scVelo implements a PCA velocity projection but disclaims the results of using it as unrepresentative of the high-dimensional dynamics.</cite> The picture is the part people trust most and the part the authors warn about.

**(b) Steady-state systems.** (cite index="111-1">RNA velocity analysis is not applicable to steady-state systems such as peripheral blood mononuclear cells lacking any transitions between mature cell types.</cite> Applied there it will still produce arrows, because the estimator always returns something — and they will be noise.

🧮 **Why a reversed arrow is worse than no arrow.** This is the point to make forcefully. A pseudotime without a root is *obviously* incomplete, so the analyst knows to supply direction and justify it. A velocity field hands the analyst an arrow that looks like evidence, and (cite index="114-1">scVelo has been shown to fail to identify and even reverse a trajectory, suggesting totally different causal relationships between cell types.</cite> A confidently wrong direction inverts every downstream conclusion — which population is the progenitor, which genes are switched on rather than off — and nothing in the output signals the error. **An honest absence of information is safer than a confident artefact**, which is the same argument made against HiCDiffusion's sharpened-but-unvalidated maps and against MAGIC's smoothed values.

---

## 3. The successors, and what each adds

| Method | The addition |
|---|---|
| **CellRank** | Converts the velocity field into a **Markov transition matrix** over cells and computes probabilistic **fate probabilities** and terminal states, rather than drawing arrows — so uncertainty is represented and the fragile projection step is bypassed |
| **CellRank 2** | Decouples fate mapping from velocity specifically, so the same machinery can run on other directional signals (time points, lineage barcodes) and velocity becomes one input among several |
| **veloVI** | A variational-inference treatment, which supplies **posterior uncertainty** on the velocity estimate — the thing the original methods most lacked |
| **DeepVelo** | (cite index="113-1">Cell-specific kinetics, enabling modelling of multi-lineage systems with heterogeneous cell populations</cite>, since (cite index="113-1">scVelo assumes a cyclic trajectory within four transcriptional states for all genes, an assumption that rarely holds in real datasets with complex trajectories and multifactorial kinetics</cite> |

⚖️ **The pattern across all four is the same**: move from a point estimate to a distribution, and from global to cell-specific parameters. That is the identical trajectory taken by [UniversalEPI](papers/universalepi.md) (predicted variance plus a deep ensemble, so differential calls become statistical) and by [scVI](papers/scvi.md) (a posterior rather than an imputed value). **When a method's failure mode is confident wrongness, the fix is uncertainty quantification.**

---

## 4. Limitations

- **Four assumption failures** (§2), any of which can reverse the inferred direction.
- **Not applicable to steady-state systems**, where it nonetheless produces arrows.
- **The projection to 2D is disclaimed by the authors of the software**, yet is what everyone looks at.
- **Unspliced counts are very sparse**, so smoothing is required, which limits the meaningful time horizon.
- **Rates vary by cell type and state**, violating the time-constant assumption that the global fit requires.
- Velocity predicts (cite index="110-1">the future state on a timescale of hours</cite> — so it is a statement about short-term dynamics, not about a whole differentiation trajectory, and extrapolating it further is unjustified.
- **Preprocessing matters**: the quantification of intronic reads, the choice of genes, the neighbourhood smoothing and the projection method all affect the result, and (cite index="115-1">reviews offer practical recommendations on model selection precisely because these choices are consequential.</cite>
- **No ground truth** without lineage tracing or metabolic labelling, which is why those assays are the appropriate validation.

---

## 5. Exam-style questions

**Q1.** How does RNA velocity recover direction from a single snapshot, and why can pseudotime not?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Pseudotime orders cells by similarity along a curve, and a curve has no intrinsic orientation: reversing it leaves every pairwise distance between cells unchanged, which is why the standard ordering metric is insensitive to direction and why a root cell or cluster must be designated from outside the data, typically from marker genes or sampling times. RNA velocity instead reads direction off a within-cell quantity made available by a quirk of the measurement, namely that standard droplet protocols capture some intronic reads, so unspliced and spliced molecules of each gene can be counted separately. Because unspliced transcript is the precursor of spliced transcript, an excess of unspliced relative to the steady-state ratio implies that the gene's spliced level is about to rise, and a deficit implies that it is about to fall; the imbalance is therefore an estimate of the time derivative of expression, described as predicting the future state of individual cells on a timescale of hours. Time's arrow is thus recovered from the chemistry of the measurement rather than from the geometry of the data, which is what makes it a genuinely different kind of evidence from pseudotime.

**Grading keywords:** a curve has no orientation, distances are unchanged by reversal, so a root must be supplied externally (0.75); intronic reads allow unspliced and spliced counting (0.5); unspliced is the precursor, so imbalance against steady state gives the derivative, on an hours timescale (0.75); direction comes from the measurement's chemistry, not the data's geometry (0.5).

</details>

**Q2.** Write the kinetic model and explain what the steady-state and dynamical estimators do.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The model states that the unspliced abundance changes as the transcription rate minus the splicing rate times the unspliced abundance, and the spliced abundance changes as the splicing rate times the unspliced abundance minus the degradation rate times the spliced abundance; velocity is defined as that second derivative, the splicing rate times unspliced minus the degradation rate times spliced. The steady-state estimator used by velocyto assumes that at the extremes of expression the system is at steady state, where the derivative of the spliced abundance is zero and therefore unspliced equals the ratio of degradation to splicing rate times spliced; that ratio is fitted as a line through the upper and lower quantiles of the spliced-versus-unspliced phase portrait, and residuals above the line are read as induction and below it as repression. The dynamical model in scVelo instead fits the transcription, splicing and degradation rates together with a latent time for each gene by expectation-maximisation and makes no steady-state requirement, which is what allows velocity to be estimated for transient populations that never reach steady state and was the contribution of the 2020 paper. The practical diagnostic in both cases is the shape of the phase portrait, which should be almond-shaped if a gene rises and falls under constant rates.

**Grading keywords:** correct differential equations with all three rates defined, and velocity as ds/dt (0.75); steady-state estimator fits gamma over beta as a line through quantile extremes, residuals give induction or repression (0.75); dynamical model fits all rates plus latent time by EM, enabling transient states (0.75); the almond-shaped phase portrait diagnostic (0.25).

</details>

**Q3.** Name the four assumption failures and their consequences.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The first is the assumption of a single kinetic regime per gene, which fails for genes with more than one induction and repression cycle or with different regimes in different lineages, so the fitted model averages incompatible regimes and the inferred direction becomes a compromise between them. The second is the absence of transcriptional boosts, which fails when transcription rate rises suddenly part-way along a trajectory, since that produces an unspliced excess that looks like induction in a state that is actually already mature, so the arrow can point the wrong way. The third is low noise, which fails badly because single-cell data are extremely sparse and unspliced counts are far sparser than spliced ones, so the estimator divides small noisy numbers and must be stabilised by neighbourhood smoothing, which in turn limits the time horizon over which the estimate is meaningful. The fourth is time-constant rates, which fails because degradation rates in particular vary across cell types and states, so a globally fitted ratio of degradation to splicing rate is wrong for individual cell types and produces velocity trends inconsistent with prior knowledge; that specific failure is what DeepVelo's cell-specific kinetics addresses. The community's own review assembles exactly this list when accounting for cases where the velocity vector is incompatible with known biology.

**Grading keywords:** multiple kinetic regimes averaged into a compromise (0.5); transcriptional boosts misread as induction, reversing the arrow (0.5); high noise with sparse unspliced counts requiring smoothing that limits the horizon (0.75); time-varying rates, notably degradation, making a global ratio wrong per cell type, addressed by DeepVelo (0.75).

</details>

**Q4.** Why is a reversed arrow worse than no arrow?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Because of what each does to the analyst. A pseudotime without a designated root is visibly incomplete, so the analyst knows that direction has not been established and must supply and justify it, and any reader can see that the justification is a separate assumption. A velocity field instead hands over an arrow that has the appearance of evidence derived from the data, and the critique literature shows that this appearance can be wrong in the strongest possible way: scVelo has been reported to fail to identify and even to reverse a trajectory, which suggests totally different causal relationships between cell types. A reversed direction inverts every downstream conclusion that depends on it — which population is the progenitor and which the product, whether a gene is being switched on or off, and therefore which regulators are nominated as drivers — and nothing in the output signals the error, since the estimator always returns a vector. The general principle, which recurs across the course, is that an honest absence of information is safer than a confident artefact: the same argument applies to HiCDiffusion's sharpened but unvalidated maps, which are more convincing without being more correct, and to MAGIC's smoothed values, which look like data and cannot support inference.

**Grading keywords:** missing root is visibly incomplete, so direction is an acknowledged assumption (0.75); velocity supplies an apparently data-derived arrow that can be reversed, per the reported failure (0.75); reversal inverts progenitor identity, gene direction and nominated regulators, with no signal of the error (0.75); the general principle, with the HiCDiffusion and MAGIC parallels (0.5).

</details>

**Q5.** Why is the 2D projection problematic?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The velocity estimate is a vector in the full gene space, with one component per gene, and what is displayed is that vector projected onto a two-dimensional embedding such as a UMAP, where the projection is computed from the embedding's neighbourhood structure rather than from any property of the dynamics. The published guidance is explicit that projecting high-dimensional velocity vectors onto a low-dimensional representation may be misleading, and scVelo itself implements a principal-component velocity projection while disclaiming the results as unrepresentative of the high-dimensional dynamics. The difficulty is compounded by the fact that the embedding is itself a nonlinear, non-distance-preserving transformation chosen for visual separation rather than for faithfulness, so arrows can point toward a cluster that is adjacent on the plot but distant in expression space. The practical consequence is that the figure everybody trusts is the part the method's own authors warn about, and the appropriate responses are to avoid drawing conclusions from the arrow picture alone, to work with quantities computed in the full space such as CellRank's transition matrix and fate probabilities, and to verify that any claimed transition is supported without reference to the projection.

**Grading keywords:** velocity is a full-gene-space vector, displayed via an embedding-derived projection (0.75); the authors' own disclaimer that projection may be misleading and is unrepresentative (0.75); the embedding is nonlinear and chosen for visual separation, so adjacency on the plot is not proximity in expression space (0.5); use full-space quantities such as CellRank's transition matrix instead (0.5).

</details>

**Q6.** What does CellRank add, and how does it relate to UniversalEPI and scVI?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** CellRank converts the velocity field into a Markov transition matrix over cells and from it computes probabilistic fate probabilities and terminal states, so instead of a drawn arrow per cell one obtains, for each cell, a distribution over the fates it is likely to reach. That has three benefits: uncertainty is represented rather than discarded, the fragile low-dimensional projection step is bypassed because the transition matrix is built in the full space, and the output is a quantity that can be compared against external evidence such as lineage tracing. CellRank 2 goes further by decoupling fate mapping from velocity specifically, so the same machinery can be driven by other directional signals such as sampling time points or lineage barcodes, which makes velocity one input among several rather than the sole basis. The pattern is the same as in two other parts of the course: UniversalEPI predicts a variance alongside each interaction and uses a ten-member deep ensemble so that differential calls between conditions become statistical rather than comparisons of point estimates, and scVI returns a posterior rather than an imputed value so that differential expression can be performed properly. In all three the diagnosis is identical — when a method's failure mode is confident wrongness, the remedy is to quantify uncertainty rather than to improve the point estimate.

**Grading keywords:** transition matrix over cells giving fate probabilities and terminal states instead of arrows (0.75); represents uncertainty, bypasses the projection, and is comparable with external evidence (0.75); CellRank 2 decouples from velocity so other directional signals can drive it (0.5); the shared pattern with UniversalEPI's variance-plus-ensemble and scVI's posterior, with the general diagnosis (0.5).

</details>

**Q7.** A collaborator applies velocity to PBMCs. What do you say?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** That the method is not applicable to that system, and that it will nonetheless produce a result. Peripheral blood mononuclear cells are a collection of mature cell types with essentially no transitions between them, so there is no differentiation process for a velocity field to describe; the published guidance states explicitly that RNA velocity analysis is not applicable to steady-state systems such as PBMCs lacking transitions between mature cell types. The danger is that the estimator always returns a vector, so arrows will be drawn and will appear to describe something, when in fact they are fitted to noise and to whatever residual structure the smoothing and projection introduce. I would ask first what transition is hypothesised and on what independent grounds, since if none can be named the analysis has no object; I would then check the phase portraits of the driver genes for the expected almond shape, which is the method's own diagnostic for whether the kinetic model fits at all, and examine whether the inferred arrows are reproducible across preprocessing choices, gene selections and seeds. If the actual question concerns activation states or a response to stimulation rather than differentiation, that is a legitimate dynamic process and a time course with sampling at several points would address it far more reliably, since direction would then come from measured time rather than from a kinetic model's assumptions.

**Grading keywords:** not applicable to steady-state systems such as PBMCs with no transitions between mature types (0.75); the estimator always returns arrows, which will be fitted to noise and projection artefacts (0.75); ask what transition is hypothesised, check phase portraits and reproducibility across choices (0.75); if the question is activation dynamics, use a measured time course instead (0.5).

</details>

**Q8.** Gorin et al. show velocyto and scVelo emerge as approximations. Why does that framing matter?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Because it changes the status of the failures from anomalies to be patched into consequences to be predicted. By reframing the assumptions in terms of stochastic dynamics and deriving the solutions properly, the authors show that the velocyto and scVelo procedures arise naturally as approximations to those solutions, which means the cases where they fail are not mysterious bugs but the regimes in which the approximations are poor, and those regimes can in principle be identified in advance rather than discovered after a wrong answer has been published. It also clarifies what the estimators are estimating: a deterministic kinetic model fitted to counts that are generated stochastically is approximating a quantity of the underlying stochastic process, and the gap between the two is a source of error that no amount of better optimisation removes. The practical force of the paper is strengthened by its demonstration that scVelo fails to identify and even reverses a trajectory in a case where the correct answer is known, which converts a theoretical concern into a demonstrated one. The general lesson worth stating is that when a widely used method is shown to be an approximation to a better-specified model, the right response is not to abandon it but to characterise its domain of validity and to report whether a given dataset lies inside it, which is what the phase-portrait diagnostic attempts.

**Grading keywords:** failures become predictable consequences of poor approximation rather than anomalies, identifiable in advance (0.75); clarifies that a deterministic fit to stochastic counts approximates a stochastic quantity, an irreducible gap (0.75); the demonstrated reversal converts theory into evidence (0.5); the general lesson about characterising a domain of validity (0.5).

</details>

**Q9.** Design a study that would validate a velocity-derived claim.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The claim is directional — that one population gives rise to another — so the validation must establish direction by means independent of the kinetic model. The decisive evidence is lineage tracing: introduce heritable barcodes before the process begins, so that cells sharing an ancestor can be identified at the end, and ask whether the clonal relationships match the inferred fate probabilities, scoring how often the inferred progenitor of a cell is its true one rather than reporting an overall correlation. Metabolic labelling, which distinguishes newly synthesised from pre-existing transcripts, provides a second and more direct check, since it measures the same quantity velocity infers rather than inferring it from splicing state. A measured time course is the third, converting direction from an inference into an observation and enabling an optimal-transport analysis as a comparison, and if an intermediate time point is withheld the coupling between its neighbours can be used to predict it and checked against the withheld data. Within the velocity analysis itself I would require the method's own diagnostics to be reported rather than assumed: phase portraits for the driver genes showing the expected almond shape, and stability of the conclusion across preprocessing of intronic reads, gene selection, neighbourhood smoothing, the choice of steady-state versus dynamical model, and random seeds, since a direction that flips under any of these cannot support a claim. I would work with full-space quantities such as CellRank's transition matrix and fate probabilities rather than the projected arrows, report posterior uncertainty using veloVI where possible, and confirm that the implied regulators actually change fate when perturbed, since an ordering is not a mechanism.

**Grading keywords:** lineage barcoding as decisive independent evidence of descent, scored per cell rather than by overall correlation (0.75); metabolic labelling as a direct measurement of the inferred quantity (0.5); a measured time course with a withheld intermediate point, enabling an OT comparison (0.5); report phase-portrait diagnostics and stability across preprocessing, model choice and seeds (0.75); use full-space fate probabilities with posterior uncertainty, and perturb the implied regulators (0.5).

</details>
