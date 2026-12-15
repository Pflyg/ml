# Sparse Autoencoders Reveal Interpretable Features in Single-Cell Foundation Models

**Paper:** Pedrocchi, F., Barkmann, F., Joudaki, A. & Boeva, V. "Sparse Autoencoders Reveal Interpretable Features in Single-Cell Foundation Models." *bioRxiv* 2025.10.22.681631 / ICLR 2026. [doi:10.1101/2025.10.22.681631](https://doi.org/10.1101/2025.10.22.681631)
**Code:** sae-for-scFMs (Boeva lab GitHub).
**Lecture link:** L7–L8 (foundation models), interpretability. It reads naturally alongside the zero-shot scFM evaluation and the perturbation-baseline paper.
**Keywords:** sparse autoencoder, SAE, BatchTopK, mechanistic interpretability, superposition, polysemanticity, monosemantic features, residual stream, scGPT, scFoundation, Geneformer, Embedding Recovery Score, AMI, F1, GO enrichment, PanglaoDB, batch features, steering, feature clamping, Tahoe-100M, drug perturbation, dose, CELLxGENE Census, Luecken benchmark

> **TL;DR.** The authors train **sparse autoencoders (SAEs)** on the internal activations (residual stream) of three single-cell foundation models: **scGPT, scFoundation and Geneformer**. The goal is to decompose dense, entangled hidden vectors into a dictionary of **sparse, human-interpretable features**. Many features correspond to biology (cell types, marker programs, gene families, disease). Many others encode **technical artefacts** (batch, protocol, gene length/GC, expression level, token position). Because the features are causal handles on the model, the authors **steer** it: clamping batch features improves batch integration of fine-tuned scGPT, and activating a **drug-dose feature** pushes control cells towards the drug-perturbed state in a concentration-dependent way.

---

## 1. Why this paper matters

Foundation models such as scGPT are evaluated mainly through downstream performance, and they often lose to simple baselines (see [zero-shot scFM evaluation](papers/scfm-zeroshot.md) and [perturbation baselines](papers/perturbation-baselines.md)). Downstream scores do not show **what the model has learned**. A model might encode real biology, or it might mostly encode sequencing depth, batch and gene identity. Mechanistic interpretability asks what is represented inside the network and whether it can be manipulated. SAEs were developed for large language models, where they separate superposed concepts into individual features. This paper is one of the first systematic applications to single-cell foundation models.

**Key concept: superposition.** A transformer layer with $d$ dimensions can represent many more than $d$ concepts by encoding them as nearly orthogonal directions that overlap. Individual neurons are therefore **polysemantic** (one neuron responds to many unrelated concepts). An SAE learns an **overcomplete** dictionary ($m > d$ directions) with a sparsity constraint, so each input activates only a few dictionary directions. The hope is that each is **monosemantic** (one concept).

## 2. Inputs and outputs

| Stage | Content |
|---|---|
| scFM input | A cell as a set of gene tokens plus expression information (scGPT: binned values; scFoundation: continuous value embedding; Geneformer: rank-ordered genes) |
| SAE input | Residual-stream activation vectors $h \in \mathbb{R}^{d}$ for individual **gene tokens**, taken from a chosen transformer layer (all 12 layers were studied; layer 6 used for steering, layer 10 for interpretability) |
| SAE latent | Sparse code $f \in \mathbb{R}^{m}$, $m > d$, with only $k$ non-zero entries per token (BatchTopK) |
| SAE output | Reconstruction $\hat h \approx h$ |
| Cell-level feature activation | Max-pooling of a feature's activation over all gene tokens of a cell |

**Training data for the SAEs:** CELLxGENE Census (about 37M cells), a COVID-19 cohort, immune / lung / pancreas datasets from the Luecken *et al.* integration benchmark, and a Tahoe-100M subset (about 925k cells) for the drug experiments. Per training batch, 250 tokens are sampled per cell and batches of 8,192 tokens are drawn from diverse cellular contexts.

## 3. The SAE (computation)

A standard SAE is a one-hidden-layer autoencoder:
$$
f = \text{TopK}\big(W_{\text{enc}}(h - b_{\text{dec}}) + b_{\text{enc}}\big),\qquad \hat h = W_{\text{dec}} f + b_{\text{dec}}
$$
and it is trained to minimise the reconstruction error $\lVert h-\hat h\rVert_2^2$.

- **TopK / BatchTopK sparsity:** instead of an $L_1$ penalty, only the $k$ largest pre-activations are kept. **BatchTopK** keeps the top $k\times B$ activations across a whole batch of $B$ tokens, so different tokens can use different numbers of features while the average sparsity is fixed. The authors chose BatchTopK because it outperformed other SAE variants in preliminary experiments.
- **Dictionary columns** of $W_{\text{dec}}$ are the feature directions in model space. A feature's activation $f_j$ tells how strongly that direction is present for a token.
- The authors deliberately **kept dictionaries small** to avoid splitting concepts into overly fine-grained features (an explicit trade-off between interpretability and resolution).

⚖️ **Trade-offs in SAE design**

| Choice | Benefit | Cost |
|---|---|---|
| Larger dictionary $m$ | Finer, more specific features | Feature splitting, more dead features, harder manual interpretation |
| Smaller $k$ (sparser) | More interpretable features | Worse reconstruction; downstream behaviour changes when the SAE is spliced in |
| TopK vs $L_1$ | Exact control of sparsity, no shrinkage of active values | Hard threshold; needs auxiliary tricks against dead features |
| Token-level SAE | Features per gene token, gene-specific concepts | Cell-level concepts must be aggregated (max-pooling) |

## 4. How do you know the SAE is faithful? The Embedding Recovery Score

In language models, faithfulness is measured as **loss recovered**: how much of the model's original training loss is preserved when activations are replaced by SAE reconstructions. This failed here, because the scFMs' own training loss is consistently high (they reconstruct expression poorly), so the ratio is uninformative. The authors introduce an **Embedding Recovery Score**: splice SAE reconstructions into the layer, recompute the **cell embeddings**, and measure how close they remain to the original embeddings. This checks that the SAE preserves the information downstream users actually rely on.

## 5. Interpreting features

| Analysis | Computation | Purpose |
|---|---|---|
| Cell-level association | Max-pool feature activation per cell; threshold; compare to labels with **AMI** and **F1** across thresholds | Find cell-type, disease or batch features |
| Gene-set enrichment | Over-representation analysis of top-activating genes against **GO** and **PanglaoDB** marker sets | Biological process / marker features |
| Expression correlation | Spearman correlation between feature activation and gene expression | Detect "expression level" features |
| Gene-family fraction | Fraction of top genes from one family (e.g. ribosomal) | Detect gene-family features |

**Feature taxonomy found.** *Gene-specific features* track expression level, gene family or biological process. *Cell-specific features* track cell type, disease or **batch**. Cell-type features come in different flavours: generalised, marker-based, ribosomal and low-expression.

**Illustrative features (from the paper):**
- **Feature 363** activates on B-cell marker genes (a marker feature).
- **Feature 151** encodes B cells through *negative encoding*, i.e. by the absence of other cell types' signatures.
- **Feature 270** is a proxy feature that identifies a cell type via ribosomal genes.
- **Feature 236** tracks gene length and GC content linked to the **SMARTer** protocol (a purely technical feature).

## 6. Main findings

1. **The three models encode expression differently.** scFoundation's features mostly capture *low* expression. scGPT's value binning gives features that correlate more strongly with expression. Geneformer's features track **token position** (in a rank encoding, position is the expression signal).
2. **scGPT has more diverse cell-type features.** The authors link this to its higher masking ratio during pretraining (25–75%, vs 15% for Geneformer and 30% for scFoundation): harder reconstruction may force richer cell-context representations.
3. **Layer trends.** Middle layers (about 5–8) work best for steering and contain many batch features. Later layers (about 9–11) reconstruct better and contain more structured biology.
4. **Study-specificity.** Many cell-type features are specific to one study: AMI on a single-study subset is typically higher than on the full Census. Representations are entangled with dataset of origin.
5. **Fine-tuning increases batch features in scGPT.** The model internalises batch effects to minimise its training loss.
6. **Model choice:** pre-trained Geneformer gave poorly defined features with high reconstruction loss, so only the fine-tuned Geneformer was analysed. scFoundation was analysed pre-trained only (no public fine-tuning code).

## 7. Steering experiments

**(a) Batch suppression.** The top AMI-ranked batch features are clamped to a negative value (−2) whenever they are active (50 features for fine-tuned and 20 for pre-trained models). The resulting cell embeddings are scored with the Luecken *et al.* (scIB) metrics: batch mixing, bio conservation and total score, against PCA, scVI and scGPT's built-in DAR batch correction.
- Steering **improved batch correction for fine-tuned models without large losses in bio conservation**. For pre-trained models it worked consistently only on pancreas.
- The total score **peaks** at an intermediate number of deactivated features (about 25 for pancreas, 30 for lung, 60 for immune) and then declines, because removing too many features starts to remove biology.

**(b) Drug induction.** In Tahoe-100M, the authors find features that encode exposure to dinaciclib, panobinostat and bortezomib. They clamp a **dose feature** to its maximum activation on a random fraction of tokens in **control** cells from **six held-out cell lines**. The steered control cells move towards the drug-perturbed clusters: Mean Cluster Merging Score > 0.9 across drugs and Directional Alignment Score about 0.7–1.05. For panobinostat, the shift scales with concentration.

## 8. Limitations

- Interpretation needs substantial **manual effort**; automated labelling had limited success, and standard GO enrichment fails for many features (heuristic co-expression patterns).
- Polysemanticity is not directly quantified.
- Steering is **not yet robust** enough to replace dedicated batch-correction tools, particularly for pre-trained models.
- The Embedding Recovery Score is new and not yet standardised.
- Steering effects are shown in embedding space. Whether steered states correspond to real biological states would need experimental validation.

## 9. How it connects to other papers

| Paper | Connection |
|---|---|
| [Zero-shot scFM evaluation](papers/scfm-zeroshot.md) | Explains *why* zero-shot embeddings integrate poorly: batch and dataset features are explicitly encoded |
| [scGPT](papers/scgpt.md) / [scFoundation](papers/scfoundation.md) | Shows how value binning, continuous values and rank encoding shape the internal features |
| [Perturbation baselines](papers/perturbation-baselines.md) | Drug-dose features suggest perturbation information *is* represented, even if the decoders predict poorly |
| [ML pitfalls](papers/ml-pitfalls.md) | Batch features are confounders encoded inside the model |

## 10. Exam-style questions

**Q1 (2 pts).** What problem do sparse autoencoders solve when interpreting foundation models, and how is sparsity enforced in this paper?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Individual neurons in transformer layers are usually polysemantic because models store more concepts than they have dimensions by superimposing them as overlapping directions (superposition). This makes single neurons hard to interpret. A sparse autoencoder learns an overcomplete dictionary of directions and represents each activation vector as a sparse combination of only a few of these directions, so that each dictionary feature ideally corresponds to a single interpretable concept. In this paper, sparsity is enforced with a BatchTopK constraint: only the largest pre-activations across a batch of tokens are kept and all others are set to zero, which fixes the average number of active features without the shrinkage introduced by an L1 penalty.

**Grading keywords:** polysemantic neurons / superposition (0.5); overcomplete dictionary with sparse codes (0.5); monosemantic, interpretable features (0.5); BatchTopK instead of L1 (0.5).

</details>

**Q2 (2 pts).** Why did the authors introduce the Embedding Recovery Score instead of the standard "loss recovered" metric?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** In language models, SAE faithfulness is usually measured by how much of the model's original next-token loss is preserved when the layer's activations are replaced by the SAE reconstruction. For single-cell foundation models this metric was uninformative, because the models' own pretraining loss is consistently high, so comparing losses does not distinguish a faithful SAE from a poor one. The Embedding Recovery Score instead splices the reconstructed activations into the model and measures how closely the resulting cell embeddings match the original embeddings. This directly tests whether the SAE preserves the information used in downstream tasks such as clustering and integration.

**Grading keywords:** loss recovered defined (0.5); fails because scFM loss is high (0.75); embedding-based comparison after splicing (0.75).

</details>

**Q3 (2.5 pts).** Describe the batch-steering experiment, its evaluation and its main result. Why does the total score decline when too many features are clamped?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The authors ranked SAE features by how well their activations align with batch labels (adjusted mutual information) and clamped the top-ranked batch features to a negative value whenever they were active, then recomputed the cell embeddings. They evaluated these embeddings with the scIB metrics of Luecken *et al.* (batch mixing, biological conservation and a combined total score) and compared them with PCA, scVI and scGPT's built-in domain-adaptation (DAR) correction. For fine-tuned models, steering improved batch correction without a large loss of biological conservation, whereas for pre-trained models it helped consistently only on the pancreas data. The total score peaked at an intermediate number of clamped features and then declined, because features are not perfectly separated: beyond a certain point the clamped features also carry cell-type information, so removing them starts to destroy biological signal.

**Grading keywords:** AMI-ranked batch features clamped (0.5); scIB metrics and baselines (0.5); improvement for fine-tuned, inconsistent for pre-trained (0.75); decline because features mix batch and biology (0.75).

</details>

**Q4 (1.5 pts).** Give two limitations of this study and one experiment that would strengthen its conclusions.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** First, interpreting features required substantial manual work, and standard Gene Ontology enrichment failed to explain many features, so the claimed interpretability is partly subjective. Second, the steering results are demonstrated only in embedding space, so it is not shown that a steered cell state corresponds to a real biological state, and steering was not robust for pre-trained models. A stronger test would be to steer control cells with the drug-dose feature and compare the predicted expression changes gene by gene with held-out measured perturbation profiles, using a simple linear or additive baseline as a reference.

**Grading keywords:** two valid limitations (0.5 each); concrete validation experiment with baseline (0.5).

</details>
