# sparsesurv: Sparse Survival Models via Knowledge Distillation

**Paper:** Wissel, D., Janakarajan, N., Schulte, J., Rowson, D., Yuan, X. & Boeva, V. "sparsesurv: a Python package for fitting sparse survival models via knowledge distillation." *Bioinformatics* 40(9), btae521 (2024). [doi:10.1093/bioinformatics/btae521](https://doi.org/10.1093/bioinformatics/btae521) · [GitHub](https://github.com/BoevaLab/sparsesurv)
**Lecture link:** Methods for high-dimensional omics; pairs with [SurvBoard](papers/survboard.md).
**Keywords:** survival analysis, right censoring, sparse models, L1 / elastic net, Cox proportional hazards, accelerated failure time, extended hazards, knowledge distillation, preconditioning, teacher–student, regularisation hyperparameter, interpretability, transportability, glmnet

> **TL;DR.** Sparse survival models (L1-penalised Cox) are interpretable and transportable, but their performance is very sensitive to the **regularisation strength**. sparsesurv applies **knowledge distillation** (known in statistics as **preconditioning**): fit a flexible, well-performing **teacher** (e.g. a semi-parametric accelerated failure time or extended hazards model) on all features, then fit a **sparse linear student** to reproduce the teacher's *predictions* rather than the noisy censored outcomes. Because the student regresses on a smooth target instead of censored event times, it is far less sensitive to the penalty choice.

## 1. Why distillation helps here

- Censored survival data give a weak, noisy signal: each patient contributes either an event time or a censoring time.
- A teacher trained on the full feature set produces a **continuous risk score** for every patient, with no censoring.
- The student then solves an ordinary penalised regression against that score, which is statistically easier and more stable across penalty values.
- ⚖️ The student cannot exceed the teacher. Teacher bias propagates, and a sparse student is a *summary* of the teacher, so selected features reflect the teacher's view of the data.

## 2. What the package provides

Teacher–student pairs including **semi-parametric AFT** and **extended hazards** teachers (which lacked Python implementations), sparse linear students, in-house survival-function estimators (so no external packages are needed), and a scikit-learn-style API. It is validated against R's glmnet elastic-net Cox models.

## 3. Exam-style question

**Q1 (2 pts).** Explain how knowledge distillation is used to fit sparse survival models and why it reduces sensitivity to the regularisation hyperparameter.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** A flexible teacher model, such as a semi-parametric accelerated failure time or extended hazards model, is first fitted on all features and used to produce a continuous risk prediction for every patient. A sparse linear student model is then fitted with an L1 or elastic-net penalty to predict these teacher outputs instead of the original right-censored survival outcomes. Because the teacher's predictions are a dense, noise-reduced and uncensored target, the student solves a standard penalised regression problem whose solution path varies smoothly with the penalty, so the choice of regularisation strength has much less influence on performance than when fitting directly to censored event times.

**Grading keywords:** teacher on all features, student on teacher predictions (1); censored noisy target replaced by smooth target (0.5); hence stability across penalties (0.5).

</details>
