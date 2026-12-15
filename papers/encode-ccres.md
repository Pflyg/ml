# ENCODE Phase III and the Registry of Candidate cis-Regulatory Elements (cCREs)

**Paper:** The ENCODE Project Consortium *et al.* "Expanded encyclopaedias of DNA elements in the human and mouse genomes." *Nature* 583, 699–710 (2020). [doi:10.1038/s41586-020-2493-4](https://doi.org/10.1038/s41586-020-2493-4) · SCREEN web portal.
**Lecture link:** L4 (chromatin); the source of training data for most models on this site (Basenji, Enformer, Borzoi, AlphaGenome).
**Keywords:** ENCODE, cCRE, registry, DNase-seq, H3K4me3, H3K27ac, CTCF, promoter-like signature, PLS, proximal enhancer-like, pELS, distal enhancer-like, dELS, CTCF-only, DNase-H3K4me3, SCREEN, rDHS

> **TL;DR.** ENCODE phase III generated thousands of new experiments and built a **Registry of candidate cis-regulatory elements**: about **926,535 human** and **339,815 mouse** cCREs. Each cCRE is a representative DNase hypersensitive site (rDHS) supported by high **H3K4me3**, **H3K27ac** and/or **CTCF** signal, and is classified by its signal combination and distance to a TSS.

## How cCREs are defined (computation)

1. Call DHSs in all DNase-seq experiments; merge them into **representative DHSs (rDHSs)**.
2. For each rDHS, compute max Z-scores of DNase, H3K4me3, H3K27ac and CTCF signal across biosamples.
3. Keep rDHSs with high DNase plus high signal of at least one other mark → cCREs.
4. **Classify:**

| Class | Rule (simplified) |
|---|---|
| **PLS** (promoter-like signature) | High H3K4me3, within ±200 bp of an annotated TSS |
| **pELS** (proximal enhancer-like) | High H3K27ac, within 2 kb of a TSS, low H3K4me3 |
| **dELS** (distal enhancer-like) | High H3K27ac, >2 kb from a TSS |
| **CTCF-only** | High CTCF, low H3K4me3 and H3K27ac |
| **DNase-H3K4me3** | High H3K4me3 but not near a TSS |

Biosample-specific activity is annotated separately (a cCRE is "candidate" because activity depends on cell type).

## Trade-offs and limitations

- ⚖️ A uniform registry enables comparisons across studies, but "candidate" means biochemical signal, not proven function. Validation by reporter assays and CRISPR is partial.
- Biosample coverage is uneven; low-abundance cell types are under-represented; mark thresholds are somewhat arbitrary.

## Exam-style question

**Q1 (1.5 pts).** Why are ENCODE elements called "candidate" cis-regulatory elements, and how would you test their function?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** cCREs are defined from biochemical signals, namely chromatin accessibility together with H3K4me3, H3K27ac or CTCF binding, which are correlated with regulatory activity but do not prove that an element actually regulates a gene in a given cell type. They are therefore candidates whose function must be tested. Function can be tested with massively parallel reporter assays that measure an element's enhancer or promoter activity, and with CRISPR interference or deletion screens that perturb the element in its native context and measure the effect on nearby gene expression.

**Grading keywords:** biochemical signal ≠ function (0.75); MPRA / CRISPRi validation (0.75).

</details>
