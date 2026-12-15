# Fixed-Point Reasoners: Stable and Adaptive Deep Looped Transformers

**Paper:** Movahedi, S., Milovanović, V., Feigin, S. L., Theus, A., Hofmann, T., Boeva, V., Rusch, T. K. & Orvieto, A. "Fixed-Point Reasoners: Stable and Adaptive Deep Looped Transformers." [arXiv:2606.18206](https://arxiv.org/abs/2606.18206) (2026); also NeurIPS/ICML 2026 as "Fixed-Point Reasoning: Stable and Adaptive Deep Looped Models".
**Lecture link:** Architectures / latent reasoning (ML side rather than genomics; useful for architecture questions about depth, normalisation and adaptive compute).
**Keywords:** looped transformer, weight sharing, effective depth, latent reasoning, fixed point, convergence, halting, pre-norm, post-norm, residual scaling, signal propagation, curse of depth, FPRM, FPOPT, patience-based damping, adaptive compute, Sudoku-Extreme, Maze, state tracking, HRM, TRM

> **TL;DR.** A **looped transformer** applies the *same* block repeatedly, so **effective depth is decoupled from parameter count**: more loops means more computation without more weights. The problem is that unrolling many iterations reproduces the signal-propagation pathologies of very deep networks. **FPRM** fixes this with **pre-normalisation plus learnable residual scaling** at both the sublayer and the loop level, which keeps the latent trajectory stable. Stability then enables **fixed-point convergence as a training-free halting rule**: iterate until $z^\star \approx f_\theta(z^\star; x)$, so the model **adapts its compute to problem difficulty**. A test-time **patience-based damping** procedure (FPOPT) removes residual oscillations. FPRM beats hierarchical baselines (HRM, TRM) of similar size on Sudoku-Extreme, Maze and state tracking.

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
