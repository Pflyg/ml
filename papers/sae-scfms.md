# Sparse Autoencoders Reveal Interpretable Features in Single-Cell Foundation Models

**Paper:** Pedrocchi, F., Barkmann, F., Joudaki, A. & Boeva, V. "Sparse Autoencoders Reveal Interpretable Features in Single-Cell Foundation Models." *bioRxiv* 2025.10.22.681631 / ICLR 2026. [doi:10.1101/2025.10.22.681631](https://doi.org/10.1101/2025.10.22.681631)
**Code:** sae-for-scFMs (Boeva lab GitHub).
**Lecture link:** L7–L8 (foundation models), interpretability. It reads naturally alongside the zero-shot scFM evaluation and the perturbation-baseline paper.
**Keywords:** sparse autoencoder, SAE, BatchTopK, mechanistic interpretability, superposition, polysemanticity, monosemantic features, residual stream, scGPT, scFoundation, Geneformer, Embedding Recovery Score, AMI, F1, GO enrichment, PanglaoDB, batch features, steering, feature clamping, Tahoe-100M, drug perturbation, dose, CELLxGENE Census, Luecken benchmark

**2026:** [representation geometry](papers/representation-geometry.md).


**See also:** [Evo 2](papers/evo2.md) — the same sparse-autoencoder method applied to a DNA language model.


> **TL;DR.** The authors train **sparse autoencoders (SAEs)** on the internal activations (residual stream) of three single-cell foundation models: **scGPT, scFoundation and Geneformer**. The goal is to decompose dense, entangled hidden vectors into a dictionary of **sparse, human-interpretable features**. Many features correspond to biology (cell types, marker programs, gene families, disease). Many others encode **technical artefacts** (batch, protocol, gene length/GC, expression level, token position). Because the features are causal handles on the model, the authors **steer** it: clamping batch features improves batch integration of fine-tuned scGPT, and activating a **drug-dose feature** pushes control cells towards the drug-perturbed state in a concentration-dependent way.

> **🧭 EXAM USE.** The mechanistic-interpretability entry in the foundation-model block. Know **superposition** as the motivation, **BatchTopK** as the sparsity mechanism, the **Embedding Recovery Score** as the fidelity metric, and the **batch-feature clamping** result, which is the course's one piece of *mechanistic* evidence for why zero-shot integration is poor.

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

**Q5.** What is superposition and why does it make hidden units uninterpretable?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Superposition is the situation in which a network represents more distinct features than it has dimensions, by assigning each feature its own direction in activation space and allowing those directions to be non-orthogonal; this is possible without catastrophic interference when the features are sparse, meaning that only a few are active in any given input, so the overlaps rarely matter. The consequence is that an individual hidden unit is a projection onto one coordinate axis, which receives contributions from every feature whose direction has a component along it, so the unit responds to an apparently unrelated collection of inputs, which is polysemanticity; conversely a single feature is spread across many units, so no unit is the feature. Examining individual neurons therefore cannot recover the model's representation, and the appropriate unit of analysis is a direction rather than a coordinate. A sparse autoencoder addresses this by learning an overcomplete dictionary of directions together with a sparse code, so that each input's activation is reconstructed as a sparse combination of dictionary elements; if the dictionary recovers the features the model actually uses, each element is monosemantic even though no neuron was.

**Grading keywords:** more features than dimensions, represented as non-orthogonal directions, tolerable because features are sparse (0.75); hence polysemantic units and features spread across many units, so neurons are the wrong unit of analysis (0.75); the right unit is a direction (0.25); an SAE learns an overcomplete dictionary with a sparse code, recovering monosemantic elements (0.5).

</details>

**Q6.** How is sparsity enforced by BatchTopK, and why not an L1 penalty?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** A TopK autoencoder keeps only the k largest latent activations for each input and zeroes the rest, so sparsity is imposed exactly by construction rather than encouraged by a penalty. BatchTopK relaxes this across the batch, keeping the largest activations over the batch as a whole subject to an average of k per example, which allows the number of active features to vary between inputs, so a simple cell can be reconstructed with few features and a complex one with more, while the average sparsity is still controlled. The reason to prefer this to an L1 penalty is that an L1 term both sparsifies and shrinks: it penalises the magnitude of the activations it retains, so reconstructions are systematically attenuated and the trade-off between sparsity and fidelity is controlled by a coefficient whose relation to the actual number of active features is indirect and must be tuned, with the resulting sparsity varying across the data in an uncontrolled way. Fixing k instead makes sparsity an interpretable, directly set quantity, removes the shrinkage bias, and makes comparisons across models and layers meaningful because the same sparsity level is being enforced in each.

**Grading keywords:** TopK keeps the k largest activations exactly, sparsity by construction (0.5); BatchTopK applies it across the batch with an average of k, so active-feature counts vary per input (0.75); L1 shrinks what it retains, attenuating reconstructions, and its coefficient relates indirectly to the actual sparsity (0.75); fixed k is directly interpretable, bias-free and comparable across models and layers (0.5).

</details>

**Q7.** Why does the paper find technical features, and what does their presence imply?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The models were trained on real data in which batch, protocol, sequencing depth, gene length and GC content all influence the measured values, so representing those factors genuinely reduces the training loss: knowing which protocol produced a cell helps predict the expression level of a gene in that cell. Capacity is therefore allocated to them, and the sparse autoencoder makes this visible by recovering features whose activation aligns with batch labels, with protocol, with expression level and even with token position. Their presence implies, first, that the representation is not purely biological, which explains mechanistically why the frozen embeddings integrate batches poorly in the zero-shot evaluation, since batch information is explicitly present rather than merely residual; second, that interpretation of any feature must be checked against technical covariates before it is called biological, because a feature correlating with a cell type may be correlating with the study that contributed those cells; and third, that the features are usable as handles, since if batch is a direction it can be intervened upon, which is what the clamping experiment does. The number of such features increasing after fine-tuning is the sharpest form of the point, because fine-tuning is performed to improve task performance and nevertheless allocates more capacity to batch.

**Grading keywords:** batch, protocol, depth, gene length and GC genuinely reduce the training loss, so capacity is allocated to them (0.75); the SAE recovers them as features aligned with batch, protocol, expression level and position (0.5); implies the representation is not purely biological, explaining poor zero-shot integration (0.75); implies features must be checked against technical covariates, and that they are intervenable handles (0.5); fine-tuning increasing them is the sharpest form (0.25).

</details>

**Q8.** Explain the drug-dose steering result and what it does and does not show.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Having identified a feature whose activation tracks the dose of a drug perturbation in the Tahoe data, the authors clamp that feature to progressively larger values in control cells and observe that the model's representation of those cells moves toward the drug-perturbed state in a concentration-dependent manner. What this shows is causal with respect to the model: the feature is not merely correlated with dose but is a direction along which the model's internal computation encodes it, so intervening on it changes the model's output in a graded and predictable way, which is considerably stronger evidence of a genuine representational unit than a correlation between activation and label. It also demonstrates that the dictionary has recovered something with internal structure rather than an arbitrary basis, since a randomly chosen direction would not produce a dose-ordered trajectory. What it does not show is anything about cells. The intervention is on the model's activations, not on a biological system, so it establishes how the model represents dose and not how a cell responds to a drug, and the apparent realism of the generated profile is a statement about the model's learned manifold; using it to predict an unmeasured dose would require validating those predictions against measured perturbations, and the perturbation-baseline critique gives direct reason for caution, since models of this family do not beat additive baselines at predicting perturbation effects.

**Grading keywords:** clamping a dose-tracking feature in control cells moves them toward the perturbed state in a concentration-dependent way (0.75); this is causal with respect to the model, stronger than correlation, and shows recovered structure rather than an arbitrary basis (0.75); it says nothing about cells, only about the model's representation of dose (0.75); predicting unmeasured doses needs validation, with the perturbation critique as a reason for caution (0.5).

</details>

**Q9.** Design a study to test whether SAE features generalise across models and datasets.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** There are two distinct generalisation questions and they need separate designs. For generalisation across datasets, I would train a sparse autoencoder on one model's activations over one corpus and then apply it unchanged to activations from the same model on an independent corpus, measuring reconstruction fidelity by the embedding recovery score and asking whether the features retain their identity, that is whether a feature annotated as marking a cell type still activates on that cell type in the new data; features that do not transfer are properties of the corpus rather than of the model. For generalisation across models, I would train separate autoencoders on scGPT, scFoundation and Geneformer and ask whether comparable features are found in each, matching them by the sets of cells or genes on which they activate rather than by their vectors, since the activation spaces are not comparable; a biological feature such as a marker programme should recur in all three, whereas a feature tied to an architectural choice, for instance a token-position or a bin-boundary feature, should appear only where that choice was made, and the pattern of which features recur is itself the informative result. Controls are essential: autoencoders trained on shuffled activations and on a randomly initialised model of the same architecture establish how many apparently interpretable features arise from the method and the data rather than from the trained model, and repeated training with different seeds and dictionary sizes establishes which features are stable rather than artefacts of one fit. Finally I would test the features functionally rather than only descriptively, by checking that clamping a feature identified in one dataset produces the expected effect in another, since a feature that cannot be intervened upon consistently is not a reliable unit of analysis.

**Grading keywords:** apply a trained SAE unchanged to the same model on an independent corpus, scoring fidelity and feature identity retention (0.75); across models, match features by the cells or genes they activate on, since activation spaces differ, expecting biological features to recur and architecture-tied ones not to (0.75); controls, shuffled activations and a randomly initialised model to quantify method-induced features (0.75); seed and dictionary-size stability (0.25); functional test, consistent steering effects across datasets (0.5).

</details>
