# Optimised CNN Architectures for Genomics: Architecture Search and Design Choices

**Papers (this page covers the family):**
- Zeng, H., Edwards, M. D., Liu, G. & Gifford, D. K. "Convolutional neural network architectures for predicting DNA–protein binding." *Bioinformatics* 32(12), i121–i127 (2016). [doi:10.1093/bioinformatics/btw255](https://doi.org/10.1093/bioinformatics/btw255)
- Zhang, Z. *et al.* / Troyanskaya lab. "An automated framework for efficiently designing deep convolutional neural networks in genomics" (**AMBER**), *Nature Machine Intelligence* (2021); [bioRxiv](https://www.biorxiv.org/content/10.1101/2020.08.18.251561)
- Münch, P. *et al.* "Optimized model architectures for deep learning on genomic data" (**GenomeNet-Architect**), *Communications Biology* 7 (2024). [doi:10.1038/s42003-024-06161-1](https://doi.org/10.1038/s42003-024-06161-1)
- See also [ASAP](papers/asap.md), which shows that the **early feature extractor** dominates architecture choice for accessibility prediction.

**Lecture link:** L2–L3 (CNNs for DNA). Use this page for "how would you improve a DeepBind-style CNN?" questions.
**Keywords:** CNN architecture, kernel width, depth, pooling, motif detection, hyperparameter search, neural architecture search, NAS, AMBER, reinforcement learning controller, GenomeNet-Architect, model-based optimisation, DeepBind, ChIP-seq, 690 datasets, multi-task

> **TL;DR.** Early CNNs for DNA (DeepBind) were hand-designed, and performance depends strongly on architecture: Zeng *et al.* showed systematically that **more convolutional kernels matter most for motif-based tasks**, while depth and pooling choices matter in a task-dependent way, and a poorly chosen CNN can underperform simpler models. Later work **automates** the search: **AMBER** uses a reinforcement-learning controller to design multi-task genomic CNNs, and **GenomeNet-Architect** uses model-based optimisation over a genomics-specific search space covering layer layout, hyperparameters and training settings.

> **🧭 EXAM USE.** This page is the answer bank for **"how would you improve a DeepBind-style CNN?"**. Learn the improvement table, and the evaluation hazard of architecture search (selection bias amplified by dependent examples).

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

**Q3.** Why is reverse-complement equivariance worth building in rather than learning?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** A transcription-factor binding site is a property of the double-stranded molecule, so the same site reads as one motif on the forward strand and as its reverse complement on the other, and which strand the reference genome happens to record is arbitrary; the biology is therefore exactly symmetric under reverse-complementation. A network without that symmetry must learn each motif twice, once in each orientation, which doubles the effective data requirement for every filter, and it will still only approximate the symmetry, so predictions for a sequence and for its reverse complement will differ, which is an obvious inconsistency and a source of variance that must be averaged away at inference. Building it in, either by sharing parameters between a filter and its reverse complement or by scoring both strands and taking the maximum, makes the symmetry exact, halves the number of filters needed for the same coverage and removes the inconsistency. The general principle recurs throughout the course: a known invariance of the target should be an architectural constraint rather than something the optimiser is asked to discover, as with symmetrising a contact map because contact is symmetric, or using invariant point attention because a fold has no preferred orientation.

**Grading keywords:** the site is a property of double-stranded DNA and the recorded strand is arbitrary, so the biology is symmetric (0.75); without the constraint each motif is learned twice and predictions for a sequence and its reverse complement disagree (0.75); implementation by parameter sharing or two-strand max, making it exact and halving filters (0.5); the general invariance principle with cross-references (0.25).

</details>

**Q4.** Why does the number of first-layer kernels matter most for motif tasks?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** A first-layer convolution over one-hot DNA computes, at each position, a weighted sum of the bases in its window, which is formally the same operation as scoring that window against a position weight matrix, so each kernel acts as a learnable motif detector and the number of kernels is essentially the number of motifs the network can represent at all. For a task whose signal is the presence of particular motifs, capacity in that layer is therefore the binding constraint, and Zeng and colleagues found across six hundred and ninety ChIP-seq datasets that adding kernels was the most reliable improvement, whereas adding depth was not automatically beneficial. Depth and attention buy something different, namely the ability to represent relationships between motifs such as spacing, orientation and combination, which is what BPNet's syntax results are about, so they help on tasks where the answer depends on grammar rather than on detection. The practical conclusion is that architecture must match the task: many wide first-layer filters, ideally about the length of real motifs, for detection problems, and depth or attention on top when combinatorial syntax matters, with the amount of training data determining how much capacity of either kind can be used without overfitting.

**Grading keywords:** a first-layer kernel is formally a learnable PWM, so kernel count is the number of representable motifs (0.75); for detection tasks that layer is the binding constraint, as found across 690 datasets, while depth is not automatically better (0.75); depth and attention instead represent spacing and combination, that is syntax (0.5); match architecture to task, with data size bounding usable capacity (0.25).

</details>

**Q5.** Why does local max pooling preserve information that global pooling discards?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Global pooling reduces each filter's activation across the entire window to a single number, typically its maximum, so what survives is whether the motif occurs somewhere in the window and how strongly, and all positional information is destroyed; any question whose answer depends on where motifs are, how far apart they are or in what order, cannot be answered from that representation. Local max pooling reduces resolution by a fixed factor instead, so the output remains a sequence of positions at a coarser scale, and the relative positions of several motifs are retained and can be used by later layers. The choice therefore corresponds directly to what the task requires: a binary bound-or-unbound classification can be served by global pooling, whereas a base-resolution profile, a footprint shape, or any syntax rule involving spacing requires that positional structure be preserved, which is why BPNet keeps resolution throughout and why Basenji uses dilated convolutions, which widen the receptive field without any further pooling. The cost of preserving resolution is memory and compute, which is precisely the trade that the resolution-versus-context frontier in the sequence-to-function models describes.

**Grading keywords:** global pooling keeps only presence and strength, destroying all positional information (0.75); local pooling keeps a coarser sequence, so relative positions survive for later layers (0.75); the choice follows the task, classification versus profile shape or spacing rules, with BPNet and Basenji as examples (0.5); the cost is memory and compute, the resolution-context trade (0.25).

</details>

**Q6.** Describe AMBER and GenomeNet-Architect and how their search strategies differ.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** AMBER treats architecture design as a sequential decision problem: a controller network proposes an architecture, that architecture is trained and scored on a validation set, and the controller is then updated by reinforcement learning so that it becomes more likely to propose designs resembling the ones that scored well; weight sharing between candidate architectures, so that a newly proposed model inherits parameters rather than training from scratch, is what makes the search affordable, and the method was applied to designing multi-task genomic convolutional networks. GenomeNet-Architect instead uses model-based optimisation, fitting a surrogate model that predicts validation performance as a function of the architecture and training hyperparameters and using it to decide which configuration to evaluate next, over a search space designed specifically for genomic sequence data and covering layer layout, per-layer hyperparameters and training settings jointly. The difference is between learning a generative policy over architectures, which suits a large structured space and benefits from weight sharing, and fitting a response surface over a parameterised space, which is more sample-efficient when the number of evaluations is small and makes the search space explicit and auditable. Both share the same evaluation hazard, namely that whatever metric guides the search will be optimised, so the protocol matters more than the search method.

**Grading keywords:** AMBER, controller proposes architectures scored on validation, updated by reinforcement learning, with weight sharing for affordability (0.75); GenomeNet-Architect, surrogate-based model-based optimisation over a genomics-specific space including training settings (0.75); the difference, generative policy versus response surface, with their respective advantages (0.5); both share the search-metric hazard (0.25).

</details>

**Q7.** Explain the selection-bias problem in architecture search and why genomics makes it worse.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** A search evaluates many candidate architectures on a validation set and reports the best, so the reported value is the maximum of many noisy estimates and is optimistically biased even if every candidate is equally good; the more candidates, the larger the bias, and the selected architecture is partly selected for having been lucky on that particular validation set. Genomics amplifies this because the examples are not independent: neighbouring sequence windows overlap and paralogues, repeats and segmental duplications recur, so the effective number of independent validation examples is far smaller than the nominal count, which makes the noise in each estimate larger and therefore the maximum more biased. There is a second, subtler amplification, which is that if the validation split shares homologous sequence with the training split then the search may select architectures that are good at exploiting that leakage rather than at generalising. The controls are to split by chromosome so that no validation sequence overlaps or closely resembles a training sequence, to run the entire search using only training and validation chromosomes, and to evaluate the single selected architecture exactly once on a test chromosome set that the search never touched, reporting that number rather than the validation score, with variability across seeds so that the margin over the baseline can be judged.

**Grading keywords:** the reported best is the maximum of many noisy estimates, so it is optimistically biased, growing with the number of candidates (0.75); dependent examples from overlap, paralogues and repeats shrink the effective validation size and inflate the noise (0.75); leakage between splits lets the search select for exploiting it (0.5); chromosome splits, search confined to train and validation, one-shot untouched test set, seeds reported (0.5).

</details>

**Q8.** How does ASAP's finding change how you read architecture comparisons?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** ASAP showed, for high-resolution accessibility prediction, that the early feature extractor rather than the downstream backbone accounts for most of the variation between models, since adding ConvNeXt V2 blocks as the input stem improved convolutional, recurrent, dilated and transformer architectures alike and brought their performances closer together. The consequence for reading the literature is that a comparison which changes the backbone and the stem at the same time, as most papers introducing a new architecture do, cannot attribute its improvement to the architectural idea it is about, and claims of the form that one family is superior for genomics should be treated as unestablished unless the stem was held fixed. It also reframes what an architecture search should search over, since a search that explores backbones while holding a weak stem fixed may be optimising the less important dimension. Practically, I would ask of any architecture comparison what the input stem was in each arm, whether parameter count and compute were matched so that capacity is not confounded with design, and whether the baselines received the same stem as the proposed model; and I would expect the strongest available stem to be used in every arm, so that the comparison is of backbones at their best rather than of one tuned model against several handicapped ones.

**Grading keywords:** states ASAP's finding, stem dominates and improves all families, converging their performance (0.75); comparisons varying stem and backbone together are unattributable, so family-superiority claims are unestablished (0.75); it also reframes what a search should explore (0.5); practical questions, stem per arm, matched parameters and compute, same stem for baselines (0.5).

</details>

**Q9.** Design a protocol for choosing an architecture for a new genomic prediction task.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** I would begin by characterising the task, because the architecture must match it: whether the signal is the presence of motifs, which calls for many wide first-layer filters, or their arrangement, which calls for depth or attention; what output resolution the biology requires, since footprints need base or near-base resolution while peak-level labels do not; and how much context is needed, which determines whether dilations or attention are required at all. I would then fix the data protocol before any modelling: chromosome-level train, validation and test splits with homologous regions excluded or at least flagged, a defined preprocessing pipeline, and a loss appropriate to the target, meaning a count likelihood for coverage and a shape-plus-count decomposition if profile geometry matters. Next I would establish the floor and the threshold with cheap baselines, namely a shuffled-sequence control, a simple position-weight-matrix or k-mer model, and a plain convolutional network, since no architecture is worth adopting that does not clear these. Only then would I search, varying one component at a time, starting with the input stem given ASAP's finding, at matched parameter count and compute and with an equal tuning budget for every arm, using only the training and validation chromosomes and several random seeds so that differences can be judged against seed variability. The single selected architecture would be evaluated once on the untouched test chromosomes, with metrics decomposed rather than aggregated, reporting performance within peaks and on profile shape as well as genome-wide. Finally I would check that the chosen model's interpretation behaves sensibly, by confirming that attributions are stable across window offsets and seeds and that in silico mutagenesis recovers known motifs, since a model that scores well but cannot be interpreted reliably is of limited use.

**Grading keywords:** characterise the task, detection versus syntax, required resolution and context (0.75); fix splits with homology control, preprocessing and an appropriate count or shape-plus-count loss before modelling (0.75); cheap baselines, shuffled control, PWM or k-mer, plain CNN, as floor and threshold (0.5); search one component at a time starting with the stem, matched capacity and budget, seeds, train and validation only (0.75); one-shot test evaluation with decomposed metrics; check attribution stability and motif recovery (0.5).

</details>
