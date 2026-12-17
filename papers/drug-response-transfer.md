# Cell Line to Patient: Transfer and Domain Shift in Drug Response Prediction

**Paper:** THERAPI ("Deep learning for predicting patient drug response by transferring gene-level and cell-level knowledge to tumors", *npj Precision Oncology*, 2026), read with "Foundation models and deep learning for cancer drug response prediction: a framework for data, metrics, and validation" (*Brief. Bioinform.* 27(3), 2026), and with CODE-AE, PANCDR and FourierDrug as the domain-adaptation lineage.
**Lecture link:** L12 Perturbation and clinical prediction. Compare [GEARS](papers/gears.md), [State](papers/state.md), [BiPert](papers/bipert.md), [SystemA](papers/systema.md), [the virtual cell challenge](papers/virtual-cell-challenge.md); [SurvBoard](papers/survboard.md) and [week 12](course/week12.md) for clinical endpoints.
**Keywords:** drug response prediction, GDSC, CCLE, LINCS, domain adaptation, distribution shift, cell line to patient, cell-blind validation, drug-blind validation, tumour heterogeneity, perturbation-aware representation, transfer learning, clinical translation, patient-derived xenograft

> **🔑 INPUT → OUTPUT**
>
> | | Specification |
> |---|---|
> | **Training data** | Large **cancer cell line** pharmacogenomic screens — GDSC, CCLE, LINCS — where thousands of lines × hundreds of drugs have measured response |
> | **Target** | **Patient tumours**, where response data is scarce, coarse (responder / non-responder) and confounded by treatment history and combination therapy |
> | **The gap** | Cell lines differ from tumours in the absence of a microenvironment, immune context, stroma, three-dimensional structure and clonal heterogeneity — formalised as a **distribution shift** |
> | **The approach** | **Domain adaptation**: learn representations whose shift between cell lines and tumours is removed, then apply the cell-line-trained predictor to patients **without fine-tuning on patient data** |
> | **Validation that matters** | **Cell-blind and drug-blind cross-validation** — generalisation to unseen cell lines and unseen compounds |

> **TL;DR.** The data that exists (cell line screens) and the data that is wanted (patient response) are not the same distribution, and the field's standard move is to treat that as a distribution shift to be removed by domain adaptation. The honest reading is that **the shift is not only technical**: cell lines lack the microenvironment, immune system and heterogeneity that determine much of real response, so part of the gap is **missing biology, not misaligned features** — and no alignment can supply what was never measured.

> **🧭 HOW TO USE THIS.** The clinical counterpart of the perturbation-prediction pages, and the site's clearest **"is this shift technical or biological?"** case. Be ready to (i) decompose the cell-line/tumour gap, (ii) say what cell-blind and drug-blind validation test, (iii) say what domain adaptation can and cannot fix, and (iv) name the baseline that must be beaten.

---

## 1. Decomposing the gap

| Difference | Technical or biological? | Can alignment fix it? |
|---|---|---|
| **Batch, platform and normalisation** between screen and clinical transcriptomes | Technical | **Yes** — this is what domain adaptation is for |
| **Absence of microenvironment and stroma** in a cell line | **Biological** | No — the signal is absent from the source |
| **No immune system**, so immunotherapy response is unmodellable from lines | **Biological** | No |
| **Clonal heterogeneity** within a tumour versus a clonal line | **Biological** | No — the line has no within-sample heterogeneity to learn from |
| **Culture adaptation**: lines evolve in plastic, losing and gaining dependencies | **Biological** | No |
| **Endpoint mismatch**: IC50 / AUC in vitro versus RECIST response or survival in patients | **Definitional** | Partly — by learning a monotone map, but the two measure different things |
| **Treatment context**: patients receive combinations, prior lines of therapy, dose reductions | **Biological / clinical** | No |

⚖️ **The distinction is the whole argument.** The literature formalises tumour-versus-cell-line heterogeneity "**into the data distribution shift**" and then designs transfer models "**to eliminate the distribution shift**". That framing is correct for the first row and wrong for the rest: **a shift caused by a missing variable is not an alignment problem**. Aligning the marginal distributions of two datasets does not create information about the immune contexture in a dataset that contains no immune cells. The reasonable claim is that domain adaptation removes the technical component and *also* reduces an unknown part of the biological component by regularisation, which is worth doing but is not elimination.

---

## 2. The validation that matters

🧮 **Cell-blind and drug-blind cross-validation.** The benchmarking framework states the requirement plainly: models must generalise to **unseen cell lines** or **unseen compounds**, which is critical for clinical applicability where predictions must extend to new patients and new treatments.

| Split | Held out | What it tests |
|---|---|---|
| **Random (measurement-level)** | Individual drug–line measurements | Almost nothing: the same line and the same drug appear in training, so the model interpolates within a well-sampled matrix |
| **Cell-blind** | Whole **cell lines** | Generalisation to a new biological context — the clinical analogue of a new patient |
| **Drug-blind** | Whole **compounds** | Generalisation to a new chemical — required for prioritising untested drugs |
| **Both** | Lines and drugs simultaneously | The hardest and most honest setting |

⚖️ **This is the same argument as whole-chromosome hold-out** ([week 3](course/week03.md)) and **family-level splits** in [RNA structure](papers/rna-structure-ml.md): the near-duplication unit is the cell line and the compound, not the measurement, so splitting by measurement leaks. The effect is large, because the response matrix is dense and a given line's responses across drugs are highly correlated — so knowing a line's response to several drugs nearly determines its response to another.

🧮 **The baseline that must be reported.** Much of the variance in a drug–line response matrix is explained by **drug mean effect** (some drugs are broadly cytotoxic) and **line mean sensitivity** (some lines die easily). A model predicting $\hat y_{ij} = \mu + a_i + b_j$ — two vectors and a constant — is therefore strong.

⚖️ **If that baseline is not reported, the result is uninterpretable**, which is precisely the [BiPert](papers/bipert.md) and [low-rank bottleneck](papers/low-rank-bottleneck.md) argument transposed to drug response: the dominant axis of variation is captured trivially, so a model's claim rests entirely on the margin above it, and that margin is usually small.

---

## 3. What the methods do

| Method | Mechanism |
|---|---|
| **CODE-AE** | Domain separation network: shared and private encoders separate transferable from domain-specific signal |
| **PANCDR** | Adversarial domain adaptation for cell-line-to-patient generalisation |
| **THERAPI** | Combines **perturbation-aware representations** (from LINCS) with modelling of tumour-intrinsic transcriptomic heterogeneity; trained on cell-line response and applied to patients **without further fine-tuning**; reported to generalise to external breast and colon cohorts |
| **FourierDrug** | Domain generalisation without access to target-domain data |

⚖️ **"Without further fine-tuning" is a strength and a tell.** It is a strength because fine-tuning on patient data would require patient response labels, which are scarce, so a method that does not need them is deployable. It is a tell because it means **no patient-specific biology entered the model at all** — the model is a cell-line model with an aligned input space, so whatever determines response in patients but not in lines remains outside it.

🧮 **Using LINCS perturbation signatures** is the more interesting ingredient: instead of representing a drug only by its chemical structure, represent it by **the transcriptional change it causes**, which is closer to mechanism. The cost is that LINCS signatures were measured in a small set of lines at particular doses and times, so the representation is itself a cell-line measurement.

---

## Limitations

- **Part of the shift is missing biology** and cannot be aligned away.
- **Patient response labels are coarse and confounded** by combination therapy, prior treatment and dose modification.
- **Cell-blind and drug-blind results are frequently much worse** than random-split results, and the random split is still commonly reported.
- **Additive baselines are often omitted.**
- **Immunotherapy is essentially out of scope** for any cell-line-trained model.
- **External validation cohorts are small**, so "generalises to breast and colon cohorts" rests on few patients.
- **Patient-derived xenografts**, an intermediate model, undergo mouse-specific tumour evolution, so they are not a clean bridge either.

---

## Understanding questions

**Q1.** Decompose the cell-line-to-patient gap and say which parts domain adaptation can address.

<details>
<summary>Show answer & key points</summary>

**Answer.** Several distinct differences are bundled under the single label of distribution shift. Technical differences between screen and clinical transcriptomes, including platform, batch and normalisation, are genuinely alignment problems and are what domain adaptation was designed for, since the same underlying quantity is measured differently in the two settings. The remaining differences are biological and of a different kind. A cell line has no microenvironment and no stroma, so signals arising from the interaction between tumour and surrounding tissue are absent from the source data entirely. It has no immune system, which makes immunotherapy response unmodellable from lines in principle rather than in practice. It is effectively clonal, so within-tumour heterogeneity, which drives resistance and relapse, has no counterpart to learn from. And it has adapted to culture over many passages, gaining and losing dependencies relative to the tumour it derived from. Two further differences are definitional or clinical: the endpoint differs, since in vitro potency measures are not the same quantity as radiological response criteria or survival, and the treatment context differs, since patients receive combinations, prior lines of therapy and dose modifications that no screen reproduces. Domain adaptation can address the first group and, by learning a monotone relationship, partially address the endpoint mismatch. It cannot address the biological group, because a shift produced by a missing variable is not an alignment problem: matching the marginal distributions of two datasets creates no information about immune contexture in a dataset containing no immune cells. The reasonable claim is that adaptation removes the technical component and may reduce some of the biological component incidentally through regularisation, which is worth doing but is not elimination.

**Key points:** technical differences in platform, batch and normalisation between screen and clinical transcriptomes are genuine alignment problems measuring the same quantity differently, and are what domain adaptation addresses; biological differences are of another kind, with no microenvironment or stroma so tumour-tissue interaction signals are absent from the source, no immune system making immunotherapy response unmodellable in principle, effective clonality leaving no within-tumour heterogeneity to learn from though it drives resistance and relapse, and culture adaptation over passages changing dependencies; endpoint mismatch between in vitro potency and radiological response or survival is definitional, and treatment context with combinations, prior lines and dose modification is clinical; adaptation addresses the technical group and partly the endpoint via a monotone map but not the biological group, since a shift from a missing variable is not an alignment problem and matching marginals creates no information about immune contexture where no immune cells exist; reasonably, it removes the technical component and may incidentally reduce some biological component by regularisation, which is not elimination.

</details>

**Q2.** What do cell-blind and drug-blind validation test, and why is a random split nearly uninformative?

<details>
<summary>Show answer & key points</summary>

**Answer.** Cell-blind validation holds out entire cell lines, so no measurement from a test line appears in training, and it therefore tests generalisation to a new biological context, which is the analogue of a new patient. Drug-blind validation holds out entire compounds, so it tests generalisation to a new chemical, which is what prioritising untested drugs requires. Holding out both simultaneously is the hardest and most honest setting, and the benchmarking literature names these as critical for clinical applicability because predictions must extend to new patients and new treatments. A random split at the level of individual drug-line measurements tests almost nothing by comparison, because the same cell line and the same drug both appear elsewhere in training, so the model needs only to interpolate within a densely sampled matrix. The leakage is severe rather than marginal because the response matrix has strong low-rank structure: a given line's responses across drugs are highly correlated, since some lines are broadly sensitive and some broadly resistant, and a given drug's responses across lines are correlated too, so knowing a line's response to several compounds nearly determines its response to another. A model can exploit that structure without representing any biology, which is why random-split performance is high and uninformative. The general form of the error is the one that recurs throughout this site: the unit of near-duplication in the data is the cell line and the compound rather than the measurement, so a split must be made at the level of whatever the near-duplicates share, exactly as whole chromosomes are held out in regulatory genomics and whole families in RNA structure prediction.

**Key points:** cell-blind holds out entire lines so no test-line measurement appears in training, testing generalisation to a new biological context analogous to a new patient; drug-blind holds out whole compounds, testing generalisation to a new chemical as required for prioritising untested drugs; both together is the hardest and most honest setting, and benchmarking literature names them critical since predictions must extend to new patients and treatments; a random measurement-level split tests almost nothing since the same line and drug appear elsewhere in training so the model interpolates within a dense matrix; leakage is severe because the matrix is strongly low-rank, with a line's responses correlated across drugs as some lines are broadly sensitive or resistant and a drug's responses correlated across lines, so several responses nearly determine another; a model exploits this without representing biology, making random-split performance high and uninformative; the general error is that the near-duplication unit is the line and compound rather than the measurement, as with whole chromosomes and whole RNA families.

</details>

**Q3.** State the additive baseline and explain why omitting it makes a result uninterpretable.

<details>
<summary>Show answer & key points</summary>

**Answer.** The baseline predicts the response of a line to a drug as a global constant plus a drug-specific term plus a line-specific term, so the entire model consists of two vectors and a scalar and contains no interaction between line and drug at all. It is strong because most of the variance in a drug-by-line response matrix is explained by exactly those two main effects: some compounds are broadly cytotoxic and kill nearly everything, while others are narrowly targeted and kill almost nothing, and some lines are intrinsically fragile while others are intrinsically robust. A model that captures only this already reproduces the dominant structure of the data, and it does so without representing any biology about why a particular line responds to a particular drug, which is the only thing a precision-medicine application needs. Omitting the baseline makes a reported result uninterpretable because the quantity of interest is not the absolute performance but the margin above what the main effects alone deliver, and without the baseline that margin is unknown; a correlation that sounds impressive may lie entirely within it. The same argument appears repeatedly on this site, where bilinear and other trivial baselines match elaborate perturbation models because the mean response across perturbations dominates, and where a low-rank structure explains most of what sophisticated models appear to capture. Two refinements strengthen the point. The baseline should be evaluated under the same cell-blind and drug-blind splits, since under those splits one of its two terms is unavailable for held-out entities and its performance drops, which is itself informative about where the leakage was. And the comparison should be made on the interaction-relevant subset, since the clinically interesting predictions are the ones that deviate from the main effects.

**Key points:** the baseline predicts response as a global constant plus drug-specific and line-specific terms, being two vectors and a scalar with no line-drug interaction; it is strong because main effects explain most variance, with some compounds broadly cytotoxic and others narrowly targeted and some lines intrinsically fragile and others robust, so it reproduces the dominant structure without representing why a particular line responds to a particular drug, which is all a precision application needs; omitting it makes results uninterpretable since the quantity of interest is the margin above main effects, unknown without it, and an impressive-sounding correlation may lie entirely within it; the argument recurs where bilinear baselines match elaborate perturbation models because mean response dominates and where low-rank structure explains apparent sophistication; refinements are evaluating the baseline under the same cell-blind and drug-blind splits, where one term is unavailable for held-out entities so its drop locates the leakage, and comparing on the interaction-relevant subset since clinically interesting predictions deviate from main effects.

</details>

**Q4.** Why is "applied to patients without further fine-tuning" both a strength and a tell?

<details>
<summary>Show answer & key points</summary>

**Answer.** It is a strength because fine-tuning on patient data requires patient response labels, and those are scarce, coarse and expensive: response is recorded as a categorical clinical assessment rather than a continuous potency measure, it is confounded by combination therapy and prior lines of treatment, and assembling a cohort with matched molecular profiles and outcomes takes years. A method that transfers without needing them is therefore deployable in settings where a fine-tuned method is not, and avoids overfitting to the small patient cohorts that do exist. It is a tell because it means no patient-specific biology entered the model at any point. The model was trained on cell-line response and its input space was aligned so that patient transcriptomes could be presented to it, which makes it a cell-line model reading patient data rather than a model of patient response. Whatever determines response in patients but not in lines, including the microenvironment, immune involvement, stromal contribution, clonal heterogeneity and the effect of prior therapy, is therefore outside the model by construction, and the alignment cannot introduce it because the source data never contained it. The honest reading is that such a method predicts the tumour-cell-intrinsic component of response, which is a real and useful component but not the whole of it, and that its performance ceiling is set by how much of clinical response is cell-intrinsic for the drug class in question. That fraction is high for some targeted agents acting on a dependency the tumour cells carry and low for immunotherapy, where it is close to zero, which is why the applicability of this whole family of methods is drug-class-dependent rather than uniform.

**Key points:** a strength because fine-tuning needs patient response labels that are scarce, coarse and expensive, being categorical clinical assessments rather than continuous potency, confounded by combinations and prior therapy, and slow to assemble with matched profiles, so transfer without them is deployable where fine-tuning is not and avoids overfitting small cohorts; a tell because no patient-specific biology entered the model, which was trained on cell-line response with an aligned input space so patient transcriptomes could be presented, making it a cell-line model reading patient data rather than a model of patient response; whatever determines patient but not line response, including microenvironment, immune involvement, stroma, clonal heterogeneity and prior therapy, is outside by construction and alignment cannot introduce what the source never held; honestly it predicts the tumour-cell-intrinsic component, real and useful but partial, with a ceiling set by how much clinical response is cell-intrinsic for the drug class, high for targeted agents acting on a carried dependency and near zero for immunotherapy, making applicability drug-class-dependent.

</details>

**Q5.** What is the appeal and the cost of representing a drug by its LINCS perturbation signature rather than its chemical structure?

<details>
<summary>Show answer & key points</summary>

**Answer.** The appeal is that it is closer to mechanism. A chemical structure representation encodes what the molecule is, and a model must then learn the mapping from structure to biological effect, which is the hard part of the problem and requires inferring target engagement, pathway consequence and cellular response from atoms and bonds. A perturbation signature encodes what the molecule does, namely the transcriptional change it produces when applied to cells, so the representation already contains the downstream consequence that determines response, and two structurally unrelated compounds that act on the same pathway receive similar representations while two structurally similar compounds with different activity do not. That is the correct notion of similarity for predicting response and it is not recoverable from structure alone without solving the harder problem. The cost is that the signature is itself a cell-line measurement, taken in a limited set of lines at particular doses and exposure times, so the representation inherits the biases of those conditions: a compound whose effect depends on a cell type absent from the panel, or appears only at doses or times not sampled, is misrepresented, and signatures are noisy at the level of individual experiments. There is also a coverage limitation, since only profiled compounds have signatures, which excludes the novel chemicals that prioritisation is most wanted for, and a circularity concern, since using cell-line-derived representations to predict patient response means the drug representation shares the source domain whose shift is the problem. The practical compromise, used in several methods, is to combine both representations, letting structure extend coverage while signatures carry mechanism for profiled compounds.

**Key points:** the appeal is proximity to mechanism, since structure encodes what the molecule is and leaves the model to infer target engagement, pathway consequence and cellular response from atoms and bonds, whereas a signature encodes what it does so the representation already contains the response-determining consequence, giving similar representations to structurally unrelated compounds acting on one pathway and different ones to similar compounds with different activity, which is the right similarity notion and unrecoverable from structure without solving the harder problem; the cost is that the signature is itself a cell-line measurement in limited lines at particular doses and times, inheriting those biases so compounds depending on absent cell types or unsampled doses and times are misrepresented, with noise at the individual-experiment level; coverage is limited to profiled compounds, excluding the novel chemicals prioritisation most needs, and there is circularity since cell-line-derived drug representations share the source domain whose shift is the problem; the practical compromise combines both, structure extending coverage while signatures carry mechanism.

</details>

**Q6.** Patient-derived xenografts sit between cell lines and patients. Why are they not a clean bridge?

<details>
<summary>Show answer & key points</summary>

**Answer.** Because they evolve in their new host. A xenograft is established by implanting patient tumour tissue into an immunodeficient mouse, which preserves more of the original tumour than a cell line does, including some stromal architecture and three-dimensional structure and a degree of clonal heterogeneity, and it permits in vivo drug testing with a clinically relevant endpoint, so it is genuinely closer to the patient than a plated line. But the tumour continues to be subject to selection in the mouse, and the selection pressures differ from those in the patient: the mouse stroma gradually replaces the human stroma, the host immune system is absent or severely impaired by construction, and the engrafted population is selected for the ability to grow in that environment, so the model undergoes mouse-specific tumour evolution and diverges from the tumour it came from, with the divergence increasing over passages. Two further limitations matter. The absence of an immune system means immunotherapy response remains unmodellable, which is the same ceiling that applies to cell lines and is a large fraction of modern oncology. And the throughput is far lower and the cost far higher than a cell-line screen, so the data available for training is orders of magnitude smaller, which is why the large pharmacogenomic resources that these methods train on are line-based rather than xenograft-based. The consequence for this page's argument is that the intermediate model does not resolve the gap but relocates it: it reduces the technical and some biological distance to the patient while introducing a new, host-specific distortion, and it does not restore the immune component at all, so the decomposition of the gap given above still applies with a different set of terms.

**Key points:** they evolve in the host, since implanting patient tissue into an immunodeficient mouse preserves more than a line does, including some stromal architecture, three-dimensional structure and clonal heterogeneity, and permits in vivo testing with a clinically relevant endpoint, making it genuinely closer to the patient; but selection continues under different pressures, with mouse stroma gradually replacing human stroma, the host immune system absent or impaired by construction, and the population selected for growth in that environment, producing mouse-specific tumour evolution that diverges from the source tumour and increases over passages; further, absent immunity leaves immunotherapy unmodellable, the same ceiling as cell lines and a large fraction of modern oncology, and throughput is far lower and cost far higher so training data is orders of magnitude smaller, which is why the large pharmacogenomic resources are line-based; consequently the intermediate relocates rather than resolves the gap, reducing technical and some biological distance while adding host-specific distortion and restoring no immune component, so the decomposition still applies with different terms.

</details>

**Q7.** Design the evaluation you would require before believing a cell-line-trained model predicts patient response.

<details>
<summary>Show answer & key points</summary>

**Answer.** Report cell-blind and drug-blind performance, and both simultaneously, as the headline rather than as a robustness appendix, since random measurement-level splits leak through the strong low-rank structure of the response matrix and tell us almost nothing. Include the additive baseline of a global constant plus drug and line main effects under every split, so the margin attributable to modelling the interaction is visible, and evaluate on the subset where the main effects are uninformative, since that is where clinically useful predictions live. State and justify the endpoint mapping explicitly, since in vitro potency and clinical response are different quantities, and report whether the model's output is being thresholded, rank-ordered or calibrated against outcomes. For the patient evaluation itself, report cohort sizes per drug, since generalisation claims across tumour types frequently rest on tens of patients, and stratify by drug class, separating targeted agents whose action is largely tumour-cell-intrinsic from chemotherapy and especially from immunotherapy, where a cell-line-trained model has no mechanism to represent the determining biology. Handle the clinical confounders by reporting how many patients received combination therapy or had prior lines of treatment and whether performance differs in treatment-naive subsets. Compare against the clinically available alternatives, meaning the standard biomarker for that indication and a model using clinical variables alone, since a genomic model that does not beat those adds nothing in practice. Finally, require prospective or at least fully external validation in a cohort not used in any model development step, and report calibration rather than discrimination alone if the intended use is treatment selection, since a decision threshold needs calibrated probabilities.

**Key points:** report cell-blind, drug-blind and combined splits as the headline rather than an appendix, since random measurement-level splits leak through low-rank structure; include the additive constant-plus-main-effects baseline under every split so the interaction margin is visible, and evaluate where main effects are uninformative since useful predictions live there; state and justify the endpoint mapping since in vitro potency and clinical response differ, reporting whether output is thresholded, ranked or calibrated; for patient evaluation report per-drug cohort sizes, since claims often rest on tens of patients, and stratify by drug class separating tumour-cell-intrinsic targeted agents from chemotherapy and especially immunotherapy, which the model cannot represent; report how many patients had combinations or prior therapy and whether performance differs in treatment-naive subsets; compare against the standard biomarker for the indication and a clinical-variables-only model, since failing to beat those adds nothing; and require prospective or fully external validation outside all development steps, reporting calibration rather than discrimination alone where the use is treatment selection.

</details>
