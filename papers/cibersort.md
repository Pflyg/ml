# CIBERSORT: Robust Enumeration of Cell Subsets from Bulk Expression

**Paper:** Newman, A. M. *et al.* "Robust enumeration of cell subsets from tissue expression profiles." *Nature Methods* 12, 453–457 (2015). [doi:10.1038/nmeth.3337](https://doi.org/10.1038/nmeth.3337)
**Lecture link:** L6 (deconvolution, "Zoom in on CIBERSORT").
**Keywords:** deconvolution, bulk RNA-seq, microarray, signature matrix, LM22, ν-SVR, support vector regression, linear mixture model, cell-type proportions, RMSE, Pearson, permutation p-value, unknown content, collinearity

> **TL;DR.** A bulk expression profile is modelled as a **linear mixture** of cell-type signatures, $m = B f$. CIBERSORT estimates the fractions $f$ with **ν-support vector regression** on a curated signature matrix (**LM22**: 547 genes × 22 leukocyte subsets). The SVR loss makes it robust to noise, to unknown cell types in the mixture and to collinear signatures, where least-squares methods fail.

## 1. Inputs → outputs

| | Shape |
|---|---|
| Mixture $m$ | Genes × 1 (bulk sample, **non-log linear space**) |
| Signature $B$ | Genes × cell types (e.g. LM22: 547 × 22) |
| Output $f$ | Cell types × 1, non-negative, normalised to sum 1; empirical p-value per sample |

## 2. Method

$$
m = B f + \varepsilon
$$

- **ν-SVR:** fits a hyperplane with an ε-insensitive linear loss plus an $L_2$ penalty on the coefficients. ν bounds the fraction of support vectors (here *genes* selected as support vectors), which controls sparsity and robustness to outlier genes.
- Run with ν ∈ {0.25, 0.5, 0.75} and keep the model with the **lowest RMSE** between $m$ and $B\hat f$.
- Negative coefficients are set to 0 and the rest normalised to sum 1.
- **Significance:** empirical p-value via Monte Carlo sampling of random mixtures (null distribution of correlation).
- Inputs are z-scored; data **must be in linear space** (a mixture is linear in counts, not in logs).

⚖️ **Why SVR, not least squares?** Linear least squares (LLSR) or quadratic programming fit all genes equally. Outlier genes and genes from **unknown cell types** (tumour cells) bias them. The ε-insensitive linear loss down-weights large residuals, and the $L_2$ penalty stabilises **collinear** signatures (e.g. closely related T-cell subsets).

## 3. Evaluation

- **Benchmarks:** in silico mixtures with added noise and unknown content (tumour), cell-line mixtures, and blood with **flow cytometry** ground truth. Also frozen vs FFPE samples (18 pairs).
- **Metrics:** Pearson r and RMSE between estimated and true fractions.
- **Baselines:** LLSR, QP, PERT, RLR (robust linear regression), MMAD, DSA. CIBERSORT was most accurate, especially with noise, unknown content and closely related cell types.

## 4. Limitations

- **Reference-based:** it can only find cell types in $B$. Missing types bias the estimates.
- Signatures come from purified (often blood) cells; tissue context and platform differences shift profiles.
- Assumes linear mixing and the same per-cell RNA content across types (otherwise fractions are RNA fractions, not cell fractions; EPIC corrects for this).
- Collinearity between very similar subsets remains a challenge.

## 5. Exam-style questions

**Q1 (1.5 pts).** Why should deconvolution be done on non-log-transformed data?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Mixing is additive in linear expression space: bulk = Σ fraction × signature. The log of a sum is not the sum of logs, so log space breaks the linear model and biases fractions. **Keywords:** linear mixing (0.75), log breaks additivity (0.75).

</details>

**Q2 (2 pts).** Give one advantage and one limitation of reference-based vs blind (NMF/ICA) deconvolution.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Reference-based: identifiable, interpretable, accurate for known types; but it cannot discover new types and depends on reference quality and matching. Blind: needs no reference and can find new sources; but it is non-unique (rotation/scaling), $k$ is unknown and sources need post-hoc annotation. **Keywords:** one advantage + one limitation each (0.5 × 4).

</details>
