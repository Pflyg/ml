# Fixed-Point Reasoners: Stable and Adaptive Deep Looped Transformers

**Paper:** Movahedi, S., Milovanović, V., Feigin, S. L., Theus, A., Hofmann, T., Boeva, V., Rusch, T. K. & Orvieto, A. "Fixed-Point Reasoners: Stable and Adaptive Deep Looped Transformers." [arXiv:2606.18206](https://arxiv.org/abs/2606.18206) (2026); also NeurIPS/ICML 2026 as "Fixed-Point Reasoning: Stable and Adaptive Deep Looped Models".
**Lecture link:** Architectures / latent reasoning (ML side rather than genomics; useful for architecture questions about depth, normalisation and adaptive compute).
**Keywords:** looped transformer, weight sharing, effective depth, latent reasoning, fixed point, convergence, halting, pre-norm, post-norm, residual scaling, signal propagation, curse of depth, FPRM, FPOPT, patience-based damping, adaptive compute, Sudoku-Extreme, Maze, state tracking, HRM, TRM

> **TL;DR.** A **looped transformer** applies the *same* block repeatedly, so **effective depth is decoupled from parameter count**: more loops means more computation without more weights. The problem is that unrolling many iterations reproduces the signal-propagation pathologies of very deep networks. **FPRM** fixes this with **pre-normalisation plus learnable residual scaling** at both the sublayer and the loop level, which keeps the latent trajectory stable. Stability then enables **fixed-point convergence as a training-free halting rule**: iterate until $z^\star \approx f_\theta(z^\star; x)$, so the model **adapts its compute to problem difficulty**. A test-time **patience-based damping** procedure (FPOPT) removes residual oscillations. FPRM beats hierarchical baselines (HRM, TRM) of similar size on Sudoku-Extreme, Maze and state tracking.

> **🧭 EXAM USE.** This is an architecture paper, not a genomics one, but it answers depth questions cleanly: **weight sharing decouples effective depth from parameter count**, pre-norm plus learnable residual scaling stabilise long unrolls, and **fixed-point convergence is a training-free halting rule** giving adaptive compute.

## 1. The idea

A looped model computes
$$
z^{(k+1)} = f_\theta\big(z^{(k)};\, x\big),\qquad k = 0,1,2,\dots
$$
with the **same** parameters $\theta$ at every step, conditioned on the input $x$. If the iteration converges, the result is a **fixed point** $z^\star = f_\theta(z^\star; x)$ that represents the answer.

| Property | Consequence |
|---|---|
| Weight sharing across loops | Effective depth ≫ parameter count; strong inductive bias towards *step-by-step procedures* |
| Unrolled depth grows with loops | Same vanishing/exploding signal problems as very deep networks ("the curse of depth") |
| Convergence to a fixed point | A natural, **training-free** stopping criterion, i.e. adaptive compute |

## 2. What FPRM changes

- **Pre-norm instead of post-norm**: normalise before each sublayer so that the residual stream carries an unobstructed identity path across all iterations.
- **Learnable residual scaling** at two levels: per sublayer (attention, feed-forward) and per loop iteration, so the model can damp or amplify each update and keep the trajectory from diverging or collapsing.
- **Halting by fixed-point convergence**: stop looping when successive latent states stop changing (a stability criterion), rather than training a separate halting head (as in adaptive-computation-time approaches).
- **FPOPT (test time)**: patience-based damping that suppresses limit cycles in which the iteration oscillates between states instead of converging.

⚖️ **Trade-offs**

| Gain | Cost |
|---|---|
| Depth without parameters; compute matched to difficulty | Sequential iterations add latency; no parallelism across depth |
| Halting needs no extra supervision | Convergence is not guaranteed; oscillations need damping |
| Pre-norm + scaling stabilise long unrolls | Extra hyperparameters; behaviour depends on the scaling initialisation |

## 3. Evaluation

Symbolic reasoning benchmarks: **Sudoku-Extreme**, **Maze** and **state tracking**, against hierarchical recurrent baselines (HRM, TRM) at comparable size. FPRM outperforms them, and on state tracking and Sudoku-Extreme the number of loops it takes scales with instance difficulty, i.e. the adaptive-compute claim is demonstrated rather than asserted.

## 4. Why it appears in a genomics course

It is the architectural counterpart to the resolution-vs-context problem seen throughout the sequence models on this site. Depth and effective receptive field can be increased by **reusing** parameters rather than adding them, and halting criteria give **input-dependent** compute. The same idea underlies recycling in [AlphaFold 2](papers/alphafold2.md), where the structure module's output is fed back as input for a few iterations.

## 5. Exam-style questions

**Q1 (2 pts).** What does a looped transformer gain over an ordinary deep transformer, and which problem does the looping introduce?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** A looped transformer applies the same block repeatedly, so its effective computational depth is independent of its parameter count: it can perform many sequential refinement steps with the memory footprint of a shallow model, and the weight sharing biases it towards learning an iterative procedure that can be applied a variable number of times. The problem is that unrolling the loop many times produces a very deep computation graph, so the model suffers the same signal-propagation difficulties as deep networks, with activations and gradients that grow or vanish across iterations, which in this paper is addressed with pre-normalisation and learnable residual scaling at the sublayer and loop levels.

**Grading keywords:** depth decoupled from parameters, iterative inductive bias (1); signal propagation / curse of depth on unrolling (0.5); pre-norm and residual scaling as the fix (0.5).

</details>

**Q2 (1.5 pts).** Explain how fixed-point convergence serves as a halting mechanism and why that is desirable.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The model repeatedly applies the same input-conditioned block to a latent state, and if the iteration converges, successive states stop changing, so the state satisfies the fixed-point condition that applying the block leaves it unchanged. Monitoring the change between successive iterates therefore gives a stopping rule that requires no additional trained halting head and no supervision about how many steps a problem needs. This is desirable because it lets the model spend few iterations on easy inputs and many on hard ones, matching computation to difficulty, which the authors demonstrate on state tracking and Sudoku-Extreme.

**Grading keywords:** successive states stop changing = fixed point (0.5); training-free halting criterion (0.5); adaptive compute with evidence (0.5).

</details>

**Q3.** Why does unrolling a looped model reproduce the pathologies of very deep networks?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Applying the same block k times is, in terms of the computation graph, a network of depth k, so the signal passes through k successive nonlinear transformations and the gradient through k successive Jacobians; whether activations and gradients grow or shrink is governed by the product of those Jacobians, and because the same block is applied each time any systematic amplification or contraction is raised to the power k rather than averaging out as it might across heterogeneous layers. Consequently small deviations from unit gain compound exponentially: a block that slightly contracts the residual stream drives the latent state toward collapse after many iterations, while one that slightly amplifies drives it to divergence, and in the intermediate regime the iteration can enter a limit cycle. This is the so-called curse of depth in a particularly acute form, since weight sharing removes the possibility that different layers compensate for one another. The practical manifestation is that a looped model trained with a modest number of iterations fails when run for more, which defeats the entire purpose of decoupling depth from parameters, and it is why the paper's contribution is a stabilisation scheme rather than a new block.

**Grading keywords:** k loops is a depth-k computation graph, with the gradient a product of k Jacobians (0.75); shared weights mean any deviation from unit gain is raised to the power k rather than averaging across heterogeneous layers (0.75); collapse, divergence or limit cycles follow (0.5); the symptom is failure when run for more loops than trained, defeating the purpose (0.25).

</details>

**Q4.** What do pre-norm and learnable residual scaling each do?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Placing the normalisation before each sublayer rather than after it means that the residual stream itself is never normalised, so there is an unobstructed identity path from the input of the first iteration to the output of the last, along which signal and gradient can pass without being repeatedly rescaled; post-normalisation, by contrast, normalises the sum of the residual and the sublayer output, which interrupts that path at every step and is what makes very deep post-norm stacks hard to train. Learnable residual scaling multiplies each update before it is added to the residual stream by a learned coefficient, applied both per sublayer, so attention and feed-forward updates can be weighted separately, and per loop iteration, so the model can control how strongly each successive pass modifies the state; initialising those coefficients small makes the network begin close to the identity and learn how much to deviate, rather than beginning with a large update that compounds. Together they give an identity backbone plus a learned, bounded perturbation at each step, which is what keeps the latent trajectory from collapsing or diverging over long unrolls, and it is the same design principle that makes very deep residual networks trainable, applied to the loop dimension.

**Grading keywords:** pre-norm leaves the residual stream unnormalised, giving an unobstructed identity path, unlike post-norm which interrupts it (0.75); learnable scaling weights each update, per sublayer and per iteration (0.75); small initialisation starts near identity and learns the deviation (0.5); together an identity backbone with bounded learned perturbations, as in deep residual networks but along the loop dimension (0.25).

</details>

**Q5.** Why is fixed-point convergence a better halting rule than a learned halting head?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** A learned halting mechanism, as in adaptive computation time approaches, requires an additional component to be trained to decide when to stop, which introduces its own parameters, its own supervision problem since there is usually no label for how many steps a problem should take, and its own failure modes, notably that the halting signal can be optimised by stopping early to reduce a compute penalty regardless of whether the answer is correct. Convergence to a fixed point requires none of that: the iteration is run until successive latent states stop changing appreciably, which is a property of the computation itself and needs no training at all, so the stopping criterion cannot be gamed and the number of iterations is determined by the problem instance rather than by a learned heuristic. The paper demonstrates rather than asserts the adaptive-compute consequence, showing on state tracking and Sudoku-Extreme that the number of loops grows with instance difficulty. The criterion depends entirely on the stabilisation, however, since an unstable iteration does not converge and the rule has nothing to detect, which is why the halting result is downstream of the normalisation and scaling changes; and convergence is not guaranteed even then, so residual oscillations are handled at test time by patience-based damping.

**Grading keywords:** learned halting adds parameters and an unsupervised decision, and can be gamed by stopping early under a compute penalty (0.75); fixed-point convergence is a property of the computation, needs no training and cannot be gamed, with iterations set by the instance (0.75); demonstrated adaptivity on state tracking and Sudoku-Extreme (0.5); it depends on stabilisation and is not guaranteed, hence damping (0.5).

</details>

**Q6.** What is a limit cycle here and why does damping help?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** A limit cycle is the situation in which the iteration does not converge to a fixed point but settles into a repeating pattern of states, oscillating between two or more latent configurations indefinitely, so the successive states keep changing by a similar amount at every step and the convergence-based halting criterion is never satisfied even though the computation has in a sense finished exploring. It arises when the iteration map is contracting in some directions and expanding or rotating in others, which is the generic intermediate case between collapse and divergence. Damping addresses it by replacing the pure update with a convex combination of the new state and the previous one, which shrinks the effective step and converts an oscillation into a decaying one, in the same way that under-relaxation stabilises fixed-point iterations in numerical analysis; the patience element means damping is applied only after the iteration has failed to converge for a number of steps, so that instances which converge normally are unaffected and no accuracy is sacrificed in the common case. Being a test-time procedure, it requires no retraining, which is consistent with the paper's general approach of treating stability as something to be arranged architecturally and procedurally rather than learned.

**Grading keywords:** a repeating pattern of states so successive differences do not shrink and the halting rule never fires (0.75); arises from mixed contraction and expansion or rotation, the generic intermediate case (0.5); damping as a convex combination with the previous state, shrinking the step, like under-relaxation (0.75); patience applies it only after non-convergence, so normal instances are unaffected; test-time, no retraining (0.5).

</details>

**Q7.** What is the appeal and the cost of decoupling depth from parameter count?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The appeal is that computation can be increased without increasing the number of weights, which has three benefits: memory and storage are bounded by the block rather than by the effective depth, so a model equivalent to a very deep network fits where a shallow one does; the inductive bias suits problems that are naturally procedural, since applying the same transformation repeatedly is what an algorithm does, which is why the benchmarks are symbolic reasoning tasks such as Sudoku, mazes and state tracking; and because the number of iterations is a run-time choice, the same trained model can spend more computation on harder instances, which fixed-depth networks cannot. The costs are also real. The iterations are inherently sequential, so unlike depth in a feed-forward network they cannot be parallelised across devices and latency grows linearly with the number of loops, which matters when inference time is constrained. Sharing weights is a strong constraint, so a problem genuinely requiring different transformations at different stages is served worse than by an unshared stack of the same effective depth. And the scheme introduces its own hyperparameters, notably the residual-scaling initialisation and the damping and patience settings, on which behaviour depends, so some of the simplicity gained in parameter count is paid back in tuning.

**Grading keywords:** bounded memory and storage, procedural inductive bias suiting algorithmic tasks, run-time adaptive compute (0.75); sequential iterations cannot be parallelised and latency grows with loops (0.75); weight sharing is a strong constraint for stage-dependent problems (0.5); new hyperparameters, scaling initialisation and damping, offset the simplicity (0.5).

</details>

**Q8.** How would you demonstrate the adaptive-compute claim rather than assert it?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The claim is that the number of iterations the model takes reflects the difficulty of the instance, so it must be tested against a measure of difficulty defined independently of the model. On a symbolic benchmark such a measure exists, for instance the number of constraint-propagation steps or the search depth a solver needs for a Sudoku instance, or the number of state transitions in a state-tracking problem, so I would correlate the number of loops until convergence with that external difficulty measure across a large set of instances and report the relationship rather than an average, since the claim is about the distribution. Several controls are needed. The relationship must hold at fixed input size, otherwise it may merely reflect length rather than difficulty, so I would stratify by size. Accuracy must be reported as a function of loops taken, since an apparent adaptivity in which hard instances simply run long and then fail is not adaptive compute but non-convergence. I would compare against a fixed-depth model given the mean number of loops as its depth, to show that adaptivity buys something rather than the average being sufficient, and against a model forced to a constant large number of loops, to show that the early stopping on easy instances costs no accuracy. Finally I would test generalisation beyond the training range by presenting instances harder than any seen in training and asking whether the model takes more loops and remains accurate, since extrapolating computation to harder problems is the strongest form of the claim.

**Grading keywords:** correlate loops to convergence with an externally defined difficulty measure, reporting the distribution not an average (0.75); stratify by input size so difficulty is not confounded with length (0.5); accuracy as a function of loops, to exclude long-then-fail non-convergence (0.75); compare with fixed depth at the mean and at a large constant, to show adaptivity buys something and early stopping costs nothing (0.5); test harder-than-training instances for extrapolation (0.5).

</details>

**Q9.** What would a looped model offer in genomics, and what would make it a poor fit?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The clearest potential benefits are in problems that are genuinely iterative and where parameter count is the constraint. Structure prediction already uses recycling, which is a looped computation under another name, and benefits because global and local geometry constrain each other iteratively; the same logic would apply to iterative refinement of a predicted contact map or of a base-resolution profile, where a first pass establishes coarse structure that conditions a second. The adaptive-compute property is attractive wherever instances vary in difficulty, for example loci with simple versus complex regulatory architecture, and the bounded parameter count is attractive when training data are scarce relative to the desired depth, which is the normal situation in genomics. It would be a poor fit where the computation is not naturally procedural, which includes most single-pass sequence-to-function prediction, where the mapping from a window of DNA to a coverage track has no obvious iterative structure and a fixed-depth convolutional or attention stack already matches the problem; where throughput matters more than per-instance accuracy, since genome-wide inference over millions of windows cannot afford sequential iterations; and where the practical limitation is the data rather than the model, which the perturbation and zero-shot critiques suggest is usually the case, in which case additional effective depth addresses the wrong bottleneck. The honest summary is that it is a promising tool for refinement-style problems and not a general upgrade.

**Grading keywords:** iterative problems where coarse and fine constrain each other, with recycling in AlphaFold as the existing instance (0.75); adaptive compute for instances of varying difficulty and bounded parameters when data are scarce (0.5); poor fit for single-pass sequence-to-function with no iterative structure (0.75); throughput cost for genome-wide inference (0.5); the real bottleneck is often data, per the perturbation and zero-shot critiques (0.5).

</details>
