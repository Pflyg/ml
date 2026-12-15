# Optimised CNN Architectures for Genomics: Architecture Search and Design Choices

**Papers (this page covers the family):**
- Zeng, H., Edwards, M. D., Liu, G. & Gifford, D. K. "Convolutional neural network architectures for predicting DNA–protein binding." *Bioinformatics* 32(12), i121–i127 (2016). [doi:10.1093/bioinformatics/btw255](https://doi.org/10.1093/bioinformatics/btw255)
- Zhang, Z. *et al.* / Troyanskaya lab. "An automated framework for efficiently designing deep convolutional neural networks in genomics" (**AMBER**), *Nature Machine Intelligence* (2021); [bioRxiv](https://www.biorxiv.org/content/10.1101/2020.08.18.251561)
- Münch, P. *et al.* "Optimized model architectures for deep learning on genomic data" (**GenomeNet-Architect**), *Communications Biology* 7 (2024). [doi:10.1038/s42003-024-06161-1](https://doi.org/10.1038/s42003-024-06161-1)
- See also [ASAP](papers/asap.md), which shows that the **early feature extractor** dominates architecture choice for accessibility prediction.

**Lecture link:** L2–L3 (CNNs for DNA). Use this page for "how would you improve a DeepBind-style CNN?" questions.
**Keywords:** CNN architecture, kernel width, depth, pooling, motif detection, hyperparameter search, neural architecture search, NAS, AMBER, reinforcement learning controller, GenomeNet-Architect, model-based optimisation, DeepBind, ChIP-seq, 690 datasets, multi-task

> **TL;DR.** Early CNNs for DNA (DeepBind) were hand-designed, and performance depends strongly on architecture: Zeng *et al.* showed systematically that **more convolutional kernels matter most for motif-based tasks**, while depth and pooling choices matter in a task-dependent way, and a poorly chosen CNN can underperform simpler models. Later work **automates** the search: **AMBER** uses a reinforcement-learning controller to design multi-task genomic CNNs, and **GenomeNet-Architect** uses model-based optimisation over a genomics-specific search space covering layer layout, hyperparameters and training settings.

## 1. What the systematic study found (Zeng 2016)

- **Setup:** 690 ChIP-seq datasets; CNN variants differing in **width** (number of kernels), **depth** (number of convolutional layers) and **pooling** (max vs average, global vs local), on two tasks: *motif discovery* (classification of bound vs unbound sequence) and *motif occupancy*.
- **Findings:** adding kernels is the most reliable improvement for motif-based tasks; deeper is not automatically better; local max pooling preserves footprint information that global pooling discards; training-data size determines how much capacity is useful.
- ⚖️ The architecture must match the task: a motif-detection task benefits from many first-layer filters (a filter ≈ a PWM), whereas a task requiring combinatorial syntax benefits from depth or attention.

## 2. How to improve a DeepBind-style CNN (exam answer material)

| Improvement | Why it helps |
|---|---|
| More first-layer kernels, wider kernels (≈ motif length) | Each kernel is a learnable PWM; TFs bind variable-length motifs |
| **Initialise kernels from known motifs** (JASPAR/HOCOMOCO PWMs) | Better optimisation start, interpretable filters |
| **Reverse-complement equivariance** (RC-parameter sharing or scoring both strands and taking the max) | A TF motif can occur on either strand; this halves the effective data requirement |
| **Dilated convolutions** | Larger receptive field without losing resolution (Basenji) |
| **Recurrent (LSTM/GRU) or attention layers** on top | Model the spacing and combination of motifs (motif syntax), which a shallow CNN cannot |
| **Multi-task output** over many TFs/cell types | Shared representation acts as regularisation; more data per parameter |
| **Profile + count heads** (BPNet-style) with a multinomial loss | Learn footprint shape, not just binary binding |
| **Explicit bias model** (ChromBPNet-style) | Remove enzyme sequence bias |
| **Architecture search** (AMBER, GenomeNet-Architect) | Removes manual trial and error; but each search needs a validation protocol that avoids leakage |

## 3. Automated search: what to say about it

- **AMBER:** a controller proposes architectures, which are trained and scored; the controller is updated by reinforcement learning towards better-scoring designs. Weight sharing between candidate models makes the search affordable.
- **GenomeNet-Architect:** model-based optimisation (Bayesian-style surrogate) over a search space designed for genomic sequences, jointly tuning layout, per-layer hyperparameters and training procedure.
- ⚖️ **Risk:** architecture search optimises a validation metric, so with dependent examples (overlapping windows) or a reused validation set, it will overfit the search objective. Use chromosome-level splits and hold out a final test set that the search never touches.

## 4. Exam-style questions

**Q1 (2 pts).** Name three concrete modifications to a classic DeepBind-style CNN for predicting TF binding, and justify each.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** First, I would make the network reverse-complement equivariant, either by sharing parameters between a filter and its reverse complement or by scoring both strands and taking the maximum, because a transcription factor motif can occur on either strand and the model should not have to learn each orientation separately. Second, I would initialise the first convolutional layer with known position weight matrices from a motif database, since each first-layer filter effectively acts as a PWM and this gives both a better optimisation starting point and more interpretable filters. Third, I would add a recurrent or self-attention layer after the convolutions so that the model can represent the spacing and combination of several motifs, which a shallow convolution followed by global pooling cannot capture. Additional valid options include dilated convolutions for a larger receptive field, multi-task training across many transcription factors, and a base-resolution profile head with a multinomial loss instead of a single binary output.

**Grading keywords:** any three valid modifications (0.5 each) with a correct justification (0.5 total for quality of reasoning); unjustified lists score at most half.

</details>

**Q2 (1.5 pts).** What is the main evaluation risk when using automated architecture search in genomics, and how do you control it?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Architecture search evaluates many candidate models on a validation set and selects the best, so the reported validation performance is an optimistically biased estimate, and the bias is amplified in genomics because neighbouring sequence windows are highly correlated, which makes the validation set effectively smaller than it appears. The control is to split the data by chromosome so that training, validation and test sequences cannot overlap, to run the entire search using only the training and validation chromosomes, and to evaluate the single selected architecture once on a held-out test chromosome set that was never used during the search.

**Grading keywords:** selection bias from repeated validation (0.75); chromosome-level split plus untouched final test set (0.75).

</details>
