# AlphaGenome: One Megabase In, Base-Pair Biology Out

**Paper:** Avsec, Ž., Latysheva, N., Cheng, J. *et al.* "Advancing regulatory variant effect prediction with AlphaGenome." *Nature* 649, 1206–1218 (2026). [doi:10.1038/s41586-025-10014-0](https://doi.org/10.1038/s41586-025-10014-0)

**See also:** [the ABC model and CRISPRi screens](papers/abc-crispri.md) — the interventional benchmark · [DNA language models](papers/dna-language-models.md) — the self-supervised branch.

**Model and code:** [AlphaGenome on Hugging Face](https://huggingface.co/google/alphagenome-all-folds) · [DeepMind blog](https://deepmind.google/blog/alphagenome-ai-for-better-understanding-the-genome/)

> **TL;DR.** AlphaGenome reads about 1 Mb of DNA plus an organism label (human or mouse). It predicts thousands of functional-genomics tracks across 11 modalities (RNA-seq, CAGE, PRO-cap, DNase, ATAC, histone and TF ChIP-seq, splicing, 3D contacts), at resolutions down to **1 bp**. It scores a variant by predicting the reference and alternate sequences and comparing the outputs. A U-Net (convolutions plus a Transformer at the coarse level) gives it Enformer-scale context *and* SpliceAI/ChromBPNet-scale resolution. Distilling several models into one makes it fast and robust. It matched or beat the strongest external model in **22/24 track** and **25/26 variant-effect** evaluations.

**Legend used throughout**

- 📥 **In / 📤 Out**: what enters and leaves a component, with tensor shapes
- 🧮 **Computation**: how a number is actually calculated (with worked examples)
- ⚖️ **Trade-off**: what a design or metric choice buys, and what it costs

---

## Part 0: The paper section by section

| Paper section | What it does | Covered in |
|---|---|---|
| **Abstract / Introduction** | 98% of variation is non-coding; existing seq2func models force a choice between long context and base resolution; AlphaGenome unifies them and covers 11 modalities in one model | §1 |
| **Results 1 — a unified model** | The architecture: U-Net with a transformer at the coarse level, per-modality heads, one trunk for human and mouse; what it takes in and emits | §2–§3 |
| **Results 2 — genome-track benchmarks** | Per-modality accuracy against the strongest specialist for each: RNA-seq, CAGE, PRO-cap, DNase/ATAC at 1 bp, ChIP at 128 bp, splicing, contact maps — 22 of 24 matched or beaten | §7, §8.1 |
| **Results 3 — variant-effect benchmarks** | eQTL, sQTL, paQTL, caQTL and bQTL prediction; reporter assays (CAGI5 MPRA, MFASS); ClinVar splicing — 25 of 26 matched or beaten | §5, §7, §8.2 |
| **Results 4 — splicing in depth** | Splice sites, splice-site usage and junctions as three coupled outputs, which is what lets the model say *which* junction changes rather than only that splicing changes | §2, §8.3 |
| **Results 5 — 3D contacts** | Contact maps at 2,048 bp from the pairwise branch, evaluated against Orca | §3.2, §8.4 |
| **Results 6 — GWAS interpretation** | Credible-set coverage: how often the model nominates a confident variant, gene and direction for a trait-associated locus | §7, §8.5 |
| **Results 7 — mechanistic case study** | Non-coding mutations near **TAL1** in T-ALL, where the model recapitulates a known mechanism: a created MYB site forming a de novo enhancer | §6, §8.6 |
| **Results 8 — ablations** | Sequence length, output resolution and distillation ablated, which is what distinguishes "the architecture works" from "the data are good" | §8.7 |
| **Discussion** | A generalist that is not best at every niche; correlation not causation; cell-type coverage and personal genomes as the open problems | §8, §9 |
| **Methods** | Folds and held-out intervals, losses per modality, sequence parallelism, distillation on augmented and mutated sequences, scorer definitions | §3–§5 |

**How the Results work as an argument.** The chain is: (1) one model matches or beats the specialist in nearly every modality, so unification costs little — this is the claim that a generalist need not be a compromise; (2) it also wins on variant effects, which is the task the model exists for and which track accuracy does not guarantee, since a model can predict tracks well and respond wrongly to a single-base change; (3) the ablations attribute the gains to the architecture rather than to the data, which is the step that distinguishes a genuine advance from a bigger training set; and (4) the TAL1 case study shows the output is mechanistically readable, not merely a score. The weakest link is (2) → (3): the baselines differ in training data and folds, which is why the benchmark-fairness row in §8 matters.

---

## Part 0b: The lineage — eleven years in one table

🧮 **AlphaGenome is the ninth model in a direct line, and almost every design choice it makes was forced by a limitation of the one before.** Reading the genealogy is the fastest route to understanding why it looks the way it does.

| Year | Model | Input | Output resolution | What it added | What forced the next step |
|---|---|---|---|---|---|
| 2015 | **DeepBind** | ~100 bp | One score per sequence | A CNN learns motifs from data instead of using a PWM library | Only binding, one factor, no genomic context |
| 2015 | **DeepSEA** | 1 kb | 200 bp bin | Many chromatin features at once from one sequence; variant scoring by reference-vs-alternate | 1 kb cannot see an enhancer |
| 2016 | **Basset** | 600 bp | One accessibility call | Accessibility specifically, with interpretable filters | Same context limit |
| 2018 | **Basenji** | 131 kb | 128 bp | **Dilated convolutions** — receptive field grows exponentially with depth, so long context becomes affordable | Dilation reaches far but mixes information diffusely |
| 2020 | **Basenji2** | 131 kb | 128 bp | More tracks, better training | Context still ~131 kb |
| 2021 | **Enformer** | 196 kb | 128 bp | **Attention** replaces the deepest dilations, so distant positions are related directly rather than through a chain of convolutions | $O(N^2)$ attention caps context; 128 bp blurs splice sites |
| 2023 | **Borzoi** | 524 kb | 32 bp | **RNA-seq coverage** as the target, so splicing and polyadenylation become visible; U-Net decoder | Still 32 bp, not 1 bp; still bulk-ish cell types |
| 2025 | **AlphaGenome** | **1,048,576 bp** | **1 bp** | U-Net decoder with skip connections restores base resolution *while* attention runs at 128 bp — **escaping the trade-off rather than trading within it**; 11 modalities; distillation | Fixed output vocabulary of cell types; no cell-state conditioning |
| 2026 | **[AlphaGenome 2](papers/alphagenome2.md)** | 1 Mb + a **condition** | 1 bp | Condition supplied as **input** rather than indexed in the output | — |

⚖️ **The three things this table teaches, which matter more than any individual row.**

**(1) Context and resolution were a genuine trade-off, and AlphaGenome's contribution is escaping it rather than winning it.** Every model from Basenji to Borzoi bought context by coarsening output, because attention and memory scale with token count. The U-Net move is clever precisely because it **decouples where attention runs from where predictions are made**: attention operates on 8,192 tokens of 128 bp each, which is affordable, and a convolutional decoder with skip connections then upsamples to 1 bp, reinjecting the encoder's fine-scale features that the coarse pathway discarded. Nothing is traded; the two requirements are met at different places in the network.

**(2) The output modality determines what the model can be asked.** Basenji and Enformer predict coverage-like chromatin tracks and CAGE, so they can be asked about accessibility and transcription initiation. Borzoi predicts RNA-seq coverage, and that single change makes **splicing and polyadenylation** askable, because those are visible as the shape of coverage along a transcript. AlphaGenome adds splice-site classification and contact maps explicitly. **The lesson generalises: what a model can answer is set by what it was trained to emit, not by how large it is.**

**(3) Architectural changes track one constraint each.** Dilated convolutions, attention, U-Net skips and state-space blocks ([Cerberus](papers/cerberus.md)'s Hydra, [Caduceus](papers/dna-language-models.md)'s Mamba) are four answers to the same question — how to relate distant positions affordably — and each was adopted when the previous answer hit its ceiling. **Being able to name the constraint each one solves is worth more in an exam than remembering which year each appeared.**

⚠️ **And the one thing the table does not show: whether the context is used.** Nominal receptive field is a capacity claim. [Karollus and colleagues](papers/karollus-enhancers.md) showed that Enformer's explained variance came largely from promoter-proximal sequence, with no systematic distance decay for distal eQTLs — so a model can have 1 Mb of nominal context and behave like a 10 kb model. **Every row of the "input" column should be read as an upper bound, not a description of behaviour**, and this is the single most useful critical point to make about the whole line.

## Part 1: The Guide

### 1. The problem: 98% of the genome and a context-vs-resolution dilemma

About 98% of human genetic variation falls in **non-coding** DNA. These variants do not change proteins. They change *how much, where and when* genes are used: promoter and enhancer activity, chromatin accessibility, splicing, polyadenylation and 3D folding. AlphaMissense covers the coding 2%. AlphaGenome targets the regulatory 98%.

Sequence-to-function (seq2func) models predict experimental read-outs straight from DNA. Before AlphaGenome you had to choose one of two kinds:

| Family | Example | Input context | Output resolution | Good at | Bad at |
|---|---|---|---|---|---|
| Local, high-resolution | SpliceAI, ChromBPNet, BPNet | about 1–10 kb | 1 bp | Motifs, splice sites, footprints | Distal enhancers, gene-level expression |
| Long-context, binned | Enformer | 196,608 bp | 128 bp bins (896 output bins = 114,688 bp) | Enhancer–promoter effects, CAGE | Base-level detail, splicing |
| Long-context, finer | Borzoi | 524,288 bp | 32 bp bins (6,144 bins = 196,608 bp) | RNA-seq coverage, splicing via coverage | Still not 1 bp; no contact maps |
| **Unified** | **AlphaGenome** | **1,048,576 bp ($2^{20}$)** | **1 bp** (most 1D tracks), 128 bp (ChIP), 2,048 bp (contact maps) | All of the above in one forward pass | Compute, >100 kb effects, cell-type coverage |

⚖️ **Why the dilemma exists.** Self-attention costs $O(N^2)$ in the number of tokens $N$. At 1 bp per token, a 1 Mb window has $N = 2^{20}$ tokens:

$$
N^2 = (2^{20})^2 \approx 1.1 \times 10^{12} \text{ token pairs per head per layer}
$$

That is infeasible. Binning to 128 bp gives $N = 2^{20}/2^{7} = 8{,}192$ tokens and $N^2 \approx 6.7\times10^{7}$, which is $128^2 = 16{,}384\times$ cheaper. Earlier models therefore attended at a coarse level **and predicted** at that coarse level too. AlphaGenome's idea is to attend coarsely but **decode back to 1 bp**.

⚖️ **Model-choice annotation: why not some other architecture?**

| Option | Pros | Cons, and why it was not chosen |
|---|---|---|
| Pure dilated CNN (SpliceAI-style) | Cheap, strong local motif bias, 1 bp output | Receptive field grows slowly; reaching 1 Mb needs very deep or very dilated stacks; weak at "this enhancer talks to that promoter" |
| Pure Transformer at 1 bp | Global context | $O(N^2)$ memory and time make it infeasible at 1 Mb |
| Long-conv / SSM DNA language models (Hyena, Caduceus, Evo) | Sub-quadratic, self-supervised, no labels needed | Trained on likelihoods, not assays; zero-shot variant effects for regulatory read-outs are weaker than supervised seq2func |
| **U-Net: CNN encoder → Transformer at 128 bp → CNN decoder with skips** | CNNs handle motifs at 1 bp; attention handles 1 Mb at 128 bp; skips restore detail | Architectural complexity; needs sequence parallelism across devices; 2D contact head adds memory |

---

### 2. Inputs and outputs

📥 **Inputs**

| Input | Shape / type | Notes |
|---|---|---|
| DNA sequence | $X \in \{0,1\}^{L\times 4}$, $L = 1{,}048{,}576$ | One-hot A/C/G/T (N is all zeros). That is $4{,}194{,}304$ binary entries. Training intervals were extended by 2,048 bp on each side to allow random shifting. |
| Organism ID | Categorical: human or mouse | Selects organism-specific output heads and track sets. One trunk is shared by both species. |

🧮 **Why exactly $2^{20}$?** Seven downsampling stages each halve the length ($2^7 = 128$), and the contact-map level pools a further 16× ($128 \times 16 = 2{,}048$). A power of two divides cleanly at every level:

$$
\frac{2^{20}}{2^{7}} = 8{,}192 \text{ tokens}, \qquad \frac{2^{20}}{2^{11}} = 512 \text{ pair-bins} \;\Rightarrow\; 512 \times 512 \text{ contact map}
$$

📤 **Outputs** (5,930 human / 1,128 mouse tracks across 11 modalities)

| Modality group | Assays | Output resolution | Output type |
|---|---|---|---|
| Gene expression | RNA-seq (stranded/unstranded), CAGE, PRO-cap | 1 bp | Non-negative coverage per track |
| Accessibility | DNase-seq, ATAC-seq | 1 bp | Coverage |
| Chromatin marks / TFs | Histone ChIP-seq, TF ChIP-seq | 128 bp | Coverage |
| Splicing | Splice sites, splice-site usage, splice junctions | 1 bp / junction pairs | Class probabilities; usage fraction in [0, 1]; junction read counts |
| 3D genome | Contact maps (Hi-C/Micro-C-like) | 2,048 bp | $512\times512$ pairwise matrix |

⚖️ **Trade-off of per-modality resolution.** ChIP peaks are hundreds of bp wide and noisy, so 128 bp loses little and saves memory. Splice sites and TF footprints need single-base precision. Contacts are only measured robustly at kb scale. Predicting each modality at its *native* resolution avoids spending capacity on detail the data cannot support.

---

### 3. Architecture walk-through

```
one-hot DNA (1,048,576 × 4)  + organism ID
        │
  ┌─────▼──────────────── ENCODER (convolutions) ─────────────┐
  │  1 bp → 2 → 4 → … → 128 bp   (7 × [conv block + pool/2])   │──┐ skip connections
  └─────┬─────────────────────────────────────────────────────┘  │ (one per resolution)
        │ 8,192 tokens @128 bp
  ┌─────▼──────── TRANSFORMER TOWER (global attention) ───────┐  │
  │  1D tokens attend over the full 1 Mb                       │  │
  │  ─► pairwise branch: pool to 2,048 bp → 512×512 2D embedding│  │
  └─────┬─────────────────────────────────────────────────────┘  │
  ┌─────▼──────────────── DECODER (convolutions) ─────────────┐  │
  │  128 bp → 64 → … → 1 bp, adding encoder features (U-Net)   │◄─┘
  └─────┬─────────────────────────────────────────────────────┘
        ▼
  Modality- and organism-specific HEADS
  (1 bp tracks · 128 bp tracks · splice sites/usage/junctions · 2D contact maps)
```

**3.1 Convolutional encoder**
📥 $1{,}048{,}576 \times 4$ → 📤 $8{,}192 \times C$ (channel width grows with depth; summaries of the paper's Extended Data report about 768 channels at 1 bp rising to about 1,536 at 128 bp).
Convolutions learn **motif detectors** (PWM-like filters). Pooling compresses the sequence while widening each unit's receptive field.
⚖️ Convolutions are translation-equivariant and data-efficient for motifs. Pooling discards exact position, which the skips later recover.

**3.2 Transformer tower**
📥 $8{,}192$ tokens → 📤 $8{,}192$ tokens (contextualised) **plus** a $512\times512$ pairwise representation.
Attention lets an enhancer token 300 kb away directly change a promoter token. The pairwise ("2D") branch represents *relationships between* loci. Contact maps are read from it, and it can feed back into the 1D stream.
🧮 Compute is spread across devices with **sequence parallelism**: the 8,192 tokens are sharded across groups of 4 interconnected TPUv3 chips, which exchange information inside attention.
⚖️ Global attention gives full-window context but is the memory bottleneck. Sharding makes 1 Mb trainable, at the cost of communication overhead and hardware coupling.

**3.3 Decoder with U-Net skip connections**
📥 $8{,}192 \times C$ (+ encoder features at each scale) → 📤 $1{,}048{,}576 \times C'$.
Upsampling alone would give blurry, 128 bp-blocky tracks. The **skip connections** reinject the encoder's high-resolution features at each scale, so the output combines *global context* (from the Transformer) with *local sequence detail* (from the skips).
⚖️ Skips are cheap and very effective for localisation. The risk is that the model leans on local features and under-uses long-range context. The authors' ablations of resolution and sequence length probe this.

**3.4 Modality-specific heads**
Small output layers per modality **and per organism** map shared embeddings to tracks. Coverage heads need non-negative outputs (for example a softplus). Splice-site heads output class probabilities. Junction heads score *pairs* of donor/acceptor positions. The contact head reads the 2D embedding.
⚖️ A shared trunk means multi-task learning: modalities regularise each other (for example accessibility helps expression). Separate heads keep assay-specific scales and noise models apart. The cost is that adding a new assay means at least fine-tuning a head.

---

### 4. Training: pre-training, then distillation

**Stage 1: pre-training ("teachers").** The genome is split into folds of held-out intervals for cross-validation. One model is trained per fold on experimental tracks from both organisms. All modalities are trained jointly, with likelihood-style losses suited to each read-out: count/coverage losses for tracks, classification losses for splice sites, and a regression loss for contact maps. Pre-training ran on 256 TPUv3 chips. DeepMind reports that one model (without distillation) took **about 4 hours**, using **about half the compute** of the original Enformer.

**Stage 2: distillation ("student").** A single student network learns to reproduce the **predictions of an ensemble of teachers**. Because labels now come from teachers, the student can be trained on **sequences that have no experimental measurement**, such as shifted, reverse-complemented and *perturbed/mutated* sequences. These are exactly the kinds of inputs variant scoring will feed it. Distillation ran on 64 NVIDIA H100 GPUs, without sequence parallelism.

🧮 **Why distillation helps variant scoring.** A variant effect is a *difference* between two nearly identical inputs:

$$
\Delta = f(x_{\text{alt}}) - f(x_{\text{ref}})
$$

If each model has independent noise $\varepsilon$ around the true function, an ensemble of $K$ models cuts noise variance by about $1/K$. The student approximates the ensemble in **one** forward pass, which is $K\times$ cheaper at inference. Training on mutated inputs teaches the student to be smooth and consistent in exactly the region where $x_{\text{ref}}$ and $x_{\text{alt}}$ live.

⚖️ **Trade-offs of distillation**

| Gain | Cost / risk |
|---|---|
| Ensemble-level accuracy and robustness in one pass | Inherits the teachers' biases; cannot exceed what the teachers know |
| Unlimited "labels" on augmented and mutated sequences | Extra training stage and compute |
| More stable small $\Delta$s (variant effects) | Teacher agreement ≠ truth; can make predictions confidently wrong in a consistent way |

---

### 5. Variant-effect scoring

🧮 **Generic recipe**

1. Centre a 1 Mb window on the variant. Build $x_{\text{ref}}$ and $x_{\text{alt}}$ (substitution or indel).
2. Run both through the model: $\hat{Y}_{\text{ref}}, \hat{Y}_{\text{alt}} \in \mathbb{R}^{L'\times T}$ (positions × tracks).
3. **Aggregate** each prediction over a modality-specific region $R$ (a gene's exons, a window around the variant, a splice junction, a contact row).
4. **Compare** ref vs alt (difference or log ratio).
5. Optionally **normalise** against a background distribution of scores (for example common variants) to get quantiles that are comparable across tracks.

**Log2 fold change (expression-like scores)**

$$
\text{LFC} = \log_2\!\left(\frac{\sum_{i\in R}\hat{y}^{\text{alt}}_i + \epsilon}{\sum_{i\in R}\hat{y}^{\text{ref}}_i + \epsilon}\right)
$$

*Worked example (illustrative numbers).* Summed predicted RNA-seq coverage over gene exons: ref = 200, alt = 150, $\epsilon = 1$.

$$
\text{LFC} = \log_2\frac{151}{201} = \log_2(0.751) \approx -0.41
$$

So the alt allele lowers predicted expression by about 25%. The **sign** (−) is the predicted direction of the eQTL, and $|\text{LFC}|$ is its strength.

⚖️ **Why log ratios?** They are scale-free: a 2× change scores the same in a lowly and a highly expressed gene. They are symmetric (2× up = +1, 2× down = −1) and comparable to eQTL effect sizes (often reported as allelic fold change). The pseudocount $\epsilon$ prevents division by zero, but it shrinks LFCs for weakly expressed genes. That is a deliberate bias toward ignoring noise, but it can hide real effects on low-expression genes.

**Scorer menu by modality**

| Modality | Region $R$ / aggregation | Comparison | Trade-off |
|---|---|---|---|
| RNA-seq / CAGE / PRO-cap | Gene exons or TSS window, summed | LFC | Gene-level and interpretable; misses isoform shifts that leave the total unchanged |
| DNase / ATAC / ChIP | Window centred on variant (a few hundred bp), summed | LFC or difference | Captures local chromatin; misses distal knock-on effects |
| Splice sites / usage | Max over positions in gene | Max $\lvert\Delta p\rvert$ / $\lvert\Delta \text{usage}\rvert$ | Sensitive to new or lost sites; max-pooling is noisy |
| Splice junctions | Junctions overlapping the gene | Max $\lvert\Delta\log(\text{count})\rvert$ | Shows *which* junction changes; needs a sensible junction set |
| Contact maps | Rows/bins around variant | Mean $\lvert\Delta\rvert$ | Detects TAD-boundary disruption; coarse (2 kb) |

**Signed vs unsigned scores.** Signed scores (LFC) are needed for *direction* tasks (does the alt allele raise or lower expression?). Unsigned scores ($\lvert\text{LFC}\rvert$, max $\lvert\Delta\rvert$) are used for *causality / prioritisation* tasks (is this variant functional at all?).

---

### 6. Datasets

- **Training tracks:** large public consortia, including **ENCODE** (accessibility, ChIP, RNA-seq), **GTEx** (tissue RNA-seq), **FANTOM5** (CAGE) and **4D Nucleome** (contact maps), covering hundreds of human and mouse cell types and tissues.
- **Held-out evaluation:** test intervals from held-out folds (track prediction), plus external variant sets:
  - **QTLs:** eQTLs (GTEx: fine-mapped causal vs non-causal, and effect direction), sQTLs, paQTLs (polyadenylation), caQTLs and bQTLs (accessibility / TF binding).
  - **Reporter assays:** MPRA / saturation mutagenesis (for example the CAGI5 challenge), MFASS (splicing).
  - **Clinical / disease:** ClinVar splicing variants; **GWAS credible sets**.
  - **Case study:** non-coding mutations near the **TAL1** oncogene in T-ALL, where predictions recapitulate a known mechanism (a new MYB binding site creating an enhancer).

---

### 7. Metrics: computation, trade-offs, and when they mislead

| Metric | 🧮 Computation | Used for | ⚖️ Strength | ⚠️ Fails / misleads when |
|---|---|---|---|---|
| **Pearson r** | $\dfrac{\operatorname{cov}(\hat y,y)}{\sigma_{\hat y}\sigma_y}$ | Track correlation, contact maps | Measures linear agreement, including scale | Dominated by a few huge peaks; high r can coexist with poor peak *shape*; depends on resolution and log-transform |
| **Spearman ρ** | Pearson on ranks | eQTL effect-size agreement | Robust to outliers and monotone distortions | Ignores magnitude; ties and many near-zero effects add noise |
| **AUROC** | $P(\text{score}_{+} > \text{score}_{-})$ | Causal vs non-causal variant classification | Threshold-free; 0.5 = random | Insensitive to rare positives: with 1% positives a model can have high AUROC yet mostly false hits at the top |
| **AUPRC** | Area under precision–recall | Splice sites, rare positives | Focuses on the positives you'd act on | Baseline = positive rate (not 0.5), so values aren't comparable across datasets with different imbalance |
| **Sign accuracy** | Fraction of variants where $\operatorname{sign}(\hat\Delta) = \operatorname{sign}(\Delta_{\text{obs}})$ | eQTL / caQTL direction | Directly answers "up or down?" | Tiny, noisy effects are coin flips; easy to inflate by scoring only large-effect variants |
| **Recall at sign accuracy** | Rank variants by $\lvert\hat\Delta\rvert$; find the largest set whose sign accuracy is ≥ a target (for example 80%); report the fraction of variants in it | Confident direction calls | Explicit precision-coverage trade-off ("how many can I call at 80% correctness?") | Depends on the chosen target; unstable when few variants pass |
| **GWAS credible-set coverage** | Fraction of GWAS credible sets where the model nominates a confident variant → gene/direction | Disease interpretation | Measures real downstream usefulness; complements colocalisation (COLOC) | No ground truth for most sets: "coverage" ≠ correctness; LD makes the causal variant ambiguous |
| **Profile JSD** | Jensen–Shannon divergence between normalised predicted and observed base-level profiles (lower = better) | 1 bp ATAC/DNase shape (vs ChromBPNet) | Tests *shape*, independent of total counts | Undefined/noisy at low coverage; needs a sign flip in "relative improvement" |
| **Relative improvement** | $\dfrac{M_{\text{AG}} - M_{\text{base}}}{M_{\text{base}}}\times100\%$ (sign flipped if lower is better) | Headline comparison bars | One number across very different tasks | Small baselines exaggerate gains; near-ceiling metrics shrink them; often vs the *best* model per task (different baselines per bar) |

🧮 **Worked example: relative improvement can mislead (illustrative)**
Task A: baseline AUROC 0.60 → 0.66 gives **+10%**, but on the *above-chance* scale $(0.66-0.5)/(0.60-0.5)$ = **+60%**.
Task B: baseline Pearson 0.90 → 0.92 gives only **+2.2%**, yet the remaining error $1-r$ falls from 0.10 to 0.08, which is **−20%**.
The same "%" means very different things depending on the metric's floor and ceiling. A fairer alternative is to report absolute deltas with confidence intervals, or improvement over a chance-level baseline.

🧮 **Worked example: AUROC vs AUPRC (illustrative)**
10,000 candidate variants, 100 truly causal (1%). A model ranks most causal variants in the top 20%, so AUROC ≈ 0.9. Among the top 200 predictions, only 40 are causal, so precision = 0.20. AUPRC is about 0.2–0.3, while the random baseline is **0.01**. Report both, and state the positive rate.

**Headline results (from the paper / official model card)**

- Matched or beat the best external model on **22 of 24** track-prediction and **25 of 26** variant-effect evaluations.
- RNA-seq coverage at 1 bp: Pearson r = 0.59, **+28.2%** vs Borzoi.
- eQTL direction (distilled model): Spearman r = 0.49, **+25.5%** vs Borzoi. *(This implies a Borzoi value of about 0.49/1.255 ≈ 0.39.)*
- Contact maps at 4 kb: Pearson r = 0.79, **+6.3%** vs Orca.
- Splice-site classification: auPRC = 0.79, **+1.0%** vs DeltaSplice.
- A few rows are slightly **negative**, for example CAGE at 128 bp vs Enformer and MFASS vs Pangolin. A generalist is not best at every niche.

---

### 8. Results, section by section

**8.1 Genome-track prediction.** Each modality is benchmarked against the strongest specialist model for that modality rather than against one global competitor — Borzoi for RNA-seq coverage, Enformer for CAGE, ChromBPNet for base-resolution accessibility profiles, DeltaSplice/Pangolin for splicing, Orca for contacts. AlphaGenome matched or beat the best external model in **22 of 24** track evaluations.

⚖️ **How to read "best external model per task".** Each bar has a *different* baseline, so the comparison is "is the generalist as good as the best specialist, task by task" — which is the right question for a unified model, but it means the percentages are not on a common scale and cannot be averaged. A few rows are slightly negative, notably CAGE at 128 bp against Enformer and MFASS against Pangolin, which is the honest signature of a generalist: parity almost everywhere, occasional small losses in a niche where a specialist is tuned.

**8.2 Variant-effect prediction.** This is the task the model exists for, and it is **not** implied by track accuracy: a model can reproduce a coverage track well while responding incorrectly to a single-base substitution, because the track is dominated by features the variant does not touch. The evaluation therefore spans QTL classes (eQTL, sQTL, paQTL, caQTL, bQTL), reporter assays with ground-truth effect sizes (CAGI5 saturation mutagenesis, MFASS for splicing) and clinical splicing variants from ClinVar, scored for *causality* (unsigned, AUROC/AUPRC) and for *direction* (signed, Spearman and sign accuracy). **25 of 26** evaluations matched or beat the best external model; eQTL direction reached Spearman 0.49, about +25.5% over Borzoi.

🧮 **Why direction is the harder half.** Classifying a variant as functional only requires that the model notice something changed, which a large $|\Delta|$ supplies. Getting the sign right requires the model to have learned the *polarity* of the element — that disrupting this motif lowers rather than raises activity — which is a much stronger claim about mechanism. That is why sign accuracy and "recall at sign accuracy" are reported separately, and why they are the numbers to quote when asked whether the model understands regulation rather than merely detects disruption.

**8.3 Splicing.** Three coupled outputs — splice-site probabilities, splice-site usage fractions, and junction counts — rather than one. The reason matters: a site-level score says a site was created or destroyed, a usage score says by how much it is used, and a junction score says *which* exon-exon connection changes. Only the third distinguishes exon skipping from intron retention from an alternative donor, which is what a clinician or a geneticist actually needs from a predicted splicing variant.

**8.4 Contact maps.** Read from the transformer's pairwise branch at 2,048 bp (a 512 × 512 matrix over the 1 Mb window), evaluated against Orca at 4 kb with Pearson r = 0.79, about +6.3%. Note that this places the contact head at the *coarse* end of the model's resolution range: contacts are the one modality where the data themselves do not support finer prediction, so the 2,048 bp choice is a property of Hi-C rather than a limitation of the architecture.

**8.5 GWAS credible sets.** The downstream test: for a trait-associated locus, does the model nominate a confident variant, a target gene and a direction? Coverage measures how often it does. ⚖️ The caveat, which belongs in any answer, is that there is **no ground truth for most credible sets**, so coverage measures the model's willingness and confidence, not its correctness; and linkage disequilibrium means the nominated variant may merely be in LD with the causal one. Coverage should be read alongside colocalisation evidence, not instead of it.

**8.6 The TAL1 case study.** In T-cell acute lymphoblastic leukaemia, somatic non-coding mutations upstream of the **TAL1** oncogene create a binding site for MYB, which nucleates a de novo enhancer and drives TAL1 expression. AlphaGenome's predictions recapitulate this: the mutated sequence is predicted to gain accessibility and enhancer-like marks at the mutated site, and to increase TAL1 expression. This matters because it is a case where the mechanism is *independently known*, so the model's output can be checked not just for a score but for the right story — gain of a site, local chromatin change, and a specific gene affected.

⚖️ A known case study is a demonstration, not a validation: it was selected because the answer is known, so it shows the model *can* produce the right mechanism in at least one instance, not how often it does. The systematic claim rests on the benchmarks in §8.1–8.3.

**8.7 Ablations — the part that carries the architectural claim.** The paper ablates **sequence length**, **output resolution** and **distillation**. These matter more than the headline bars, because they are what separate "this architecture works" from "this model had more data". Shortening the input tests whether the 1 Mb context is used; coarsening the output tests whether base resolution contributes beyond the binned prediction; removing distillation tests whether the student's robustness on variant scoring comes from the ensemble rather than from scale.

⚖️ **What to ask of the length ablation specifically.** Karollus and colleagues showed for Enformer that a model's *nominal* receptive field is not the context it actually uses — most of its explained variance came from the promoter-proximal region, with no systematic distance decay for distal eQTLs. Any claim that 1 Mb of context is being exploited therefore needs a distance-resolved ablation (replace sequence at increasing distances with dinucleotide-preserving shuffles and measure the response profile), not merely a comparison of two window sizes. This is the single most useful critical question to put to AlphaGenome in an exam.

---

### 9. Limitations, and how to fix them

| Limitation | Why it matters | Concrete improvement |
|---|---|---|
| **Correlation ≠ causation** | Trained on observational tracks; predicts *molecular* consequences, not traits or disease mechanisms | Train/evaluate on perturbation data (CRISPRi/a screens, MPRA, base-editing); use interventional benchmarks; report as "predicted molecular effect" |
| **Cell-type / tissue coverage** | Only cell types with measured tracks can be predicted; rare or disease states are missing | Condition on cell-state embeddings instead of fixed track heads; add single-cell atlases; few-shot heads |
| **No native single-cell conditioning** | Tracks are bulk/pseudo-bulk averages; *scooby* (a Borzoi-based model) predicts single-cell coverage conditioned on a cell embedding | Add a cell-embedding input (scooby-style) or a single-cell decoder; evaluate on single-cell eQTLs |
| **1 Mb window; distal effects >100 kb still hard** | Some enhancers act >1 Mb away; attention may under-use far tokens | Longer context via sparse/linear attention or SSM layers; explicit 3D priors from contacts; targeted distal-enhancer benchmarks (CRISPRi-FlowFISH) |
| **Compute** | 1 Mb × 2 alleles per variant; training needs TPU pods | Distillation (done), quantisation, caching reference embeddings, scoring only affected outputs |
| **Reference-genome training; personal genomes** | Not designed or validated for an individual's full genome; cross-individual variation is poorly captured by seq2func models generally | Train on personal genomes + matched expression (for example GTEx/GEUVADIS individuals); evaluate per-individual prediction |
| **Calibration** | Raw $\Delta$ scales differ by track; "how confident?" is unclear | Quantile-normalise against background variants (done); temperature/isotonic calibration on held-out QTLs; ensemble or MC-dropout uncertainty; report expected calibration error for sign calls |
| **Benchmark fairness** | Baselines differ in context, training data and folds; leakage via overlapping intervals or shared GTEx data; "best per task" picks a different baseline each time | Same held-out chromosomes/folds for all models; retrain baselines on identical data where feasible; deduplicate by LD and gene; bootstrap CIs and paired tests; report absolute metrics alongside % |

---

## Part 2: Cheat Sheet

| Item | Value / formula |
|---|---|
| Input | One-hot DNA $1{,}048{,}576\times4$ ($2^{20}$ bp) + organism ID (human / mouse) |
| Output | 5,930 human / 1,128 mouse tracks, 11 modalities |
| Resolutions | 1 bp (RNA, CAGE, PRO-cap, DNase, ATAC, splicing) · 128 bp (ChIP) · 2,048 bp (contacts, $512\times512$) |
| Architecture | Conv encoder (1→128 bp, 7 × /2) → Transformer tower (8,192 tokens) + 2D pairwise branch → conv decoder (128→1 bp) with U-Net skips → modality/organism heads |
| Attention saving | $(2^{20})^2 / (2^{13})^2 = 128^2 = 16{,}384\times$ |
| Training | Fold-wise pre-training (256 TPUv3, sequence parallelism over 4 chips) → distil ensemble into one student (64 H100), trained on augmented/mutated sequences |
| Variant score | $\Delta = \text{agg}_R f(x_\text{alt}) \text{ vs } \text{agg}_R f(x_\text{ref})$; LFC $= \log_2\frac{\sum \hat y^{alt}+\epsilon}{\sum \hat y^{ref}+\epsilon}$ |
| Signed vs unsigned | Sign → direction tasks; $\lvert\cdot\rvert$ → causality/prioritisation |
| Context predecessors | Enformer 196 kb → 128 bp · Borzoi 524 kb → 32 bp · AlphaGenome 1 Mb → 1 bp |
| Headline | ≥ SOTA in 22/24 track and 25/26 VEP evaluations |
| Metric gotchas | Pearson ← peaks; AUROC hides rare positives; AUPRC baseline = prevalence; relative % depends on baseline and ceiling |
| Key limitations | Not causal; limited cell types; no single-cell conditioning; >100 kb effects; compute; not for personal genomes |

---

## Part 3: Practice Exam (22 points)

*Suggested time: 60 minutes. Show calculations.*

### Question 1: Context vs resolution (3 points)

(a) Explain the context-vs-resolution trade-off faced by Enformer and Borzoi. Give each model's input length and output bin size. **(1.5 pts)**
(b) How does AlphaGenome escape this trade-off architecturally? Name the two components responsible. **(1.5 pts)**

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** **(a)** Attention cost grows as $O(N^2)$ in tokens, so long inputs must be binned. Coarse bins blur base-level features such as splice sites and TF footprints. Enformer uses about 196 kb input with 128 bp output bins. Borzoi uses about 524 kb input with 32 bp bins. Local models (SpliceAI, ChromBPNet) reach 1 bp but see only about 10 kb.

**(b)** Attention runs only at 128 bp (8,192 tokens). A **convolutional decoder with U-Net skip connections** upsamples back to 1 bp and reinjects the encoder's high-resolution features. A pairwise branch at 2,048 bp handles contacts.

**Grading**

- (a) 0.5: identifies quadratic cost / binning as the cause. 0.5: names a consequence (blurred fine-scale features). 0.5: gives both lengths and bin sizes (lose 0.25 per wrong number).
- (b) 0.75: attention at a coarse level. 0.75: decoder with skip connections restores 1 bp. "Bigger GPU" alone = 0.

</details>

### Question 2: Inputs, shapes and architecture (4 points)

(a) State the input tensor shape and why $L = 1{,}048{,}576$ is a convenient length. **(1 pt)**
(b) Compute the number of tokens entering the Transformer and the size of the contact map. **(1 pt)**
(c) By what factor does attending at 128 bp reduce the number of attention pairs compared with 1 bp? **(1 pt)**
(d) Why use separate modality- and organism-specific heads on a shared trunk? Give one advantage and one drawback. **(1 pt)**

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** **(a)** $X\in\{0,1\}^{1{,}048{,}576\times4}$ (one-hot A/C/G/T) plus organism ID. $L=2^{20}$ divides cleanly through 7 halvings (128 bp) and further pooling (2,048 bp).

**(b)** $2^{20}/128 = 8{,}192$ tokens. $2^{20}/2{,}048 = 512$, so the contact map is $512\times512 = 262{,}144$ entries.

**(c)** $(2^{20})^2/(2^{13})^2 = 2^{14} = 16{,}384\times$ fewer pairs.

**(d)** The advantage is multi-task learning: a single shared trunk is trained on all modalities and both species at once, so the modalities act as mutual regularisers and the trunk learns representations that generalise, while each head can keep the scale and noise model appropriate to its own assay. The drawback is that the set of output tracks is fixed by the heads, so a new assay or a new cell type requires training or fine-tuning an additional head, and it is also possible for modalities to interfere with one another through negative transfer.

**Grading:** 1 point each. (a) 0.5 shape, 0.5 reason. (b) 0.5 each number. (c) full marks for 16,384 or $128^2$; 0.5 for correct setup with an arithmetic slip. (d) 0.5 advantage, 0.5 drawback.

</details>

### Question 3: Training and distillation (4 points)

(a) Describe the two training stages. **(1 pt)**
(b) Explain why distillation particularly benefits *variant-effect* prediction. Use the expression $\Delta = f(x_\text{alt}) - f(x_\text{ref})$. **(2 pts)**
(c) Give one risk or limitation of distillation. **(1 pt)**

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** **(a)** (1) Pre-training: fold-specific "teacher" models are trained on experimental tracks from human and mouse, with all modalities jointly. (2) Distillation: one student learns to reproduce the teacher ensemble's predictions, including on augmented and mutated sequences that have no experimental labels.

**(b)** $\Delta$ is a small difference between two near-identical inputs, so model noise is a large fraction of it. Ensembling averages out independent model noise (variance ≈ $1/K$). The student gives ensemble quality in **one** pass ($K\times$ cheaper). Because it is trained on perturbed sequences, it learns smooth, consistent behaviour in the neighbourhood of reference sequences, which is exactly where $x_\text{alt}$ lies.

**(c)** The student can only reproduce what the ensemble already represents, so it inherits the teachers' systematic biases and cannot exceed their knowledge. Because distillation makes the student agree with the ensemble everywhere, including where the ensemble is confidently wrong, errors become smooth and consistent rather than visibly noisy, which can make them harder to detect. Distillation also adds a second training stage and its own compute cost, and agreement among teachers is not evidence of correctness.

**Grading**

- (a) 0.5 per stage.
- (b) 1.0: noise in small differences / variance reduction. 0.5: single-pass efficiency. 0.5: mutated-sequence training matches the inference distribution.
- (c) 1.0 for any valid, explained risk.

</details>

### Question 4: Variant scoring computation (4 points)

A variant lies in an exon of gene G. Summed predicted RNA-seq coverage over G's exons is 320 (ref) and 80 (alt). Use pseudocount $\epsilon = 0$.

(a) Compute the log2 fold change and interpret it. **(1.5 pts)**
(b) For a *causality* benchmark (is this eQTL causal?) versus a *direction* benchmark, which form of the score would you use, and why? **(1 pt)**
(c) Why is a pseudocount usually added, and what bias does it introduce? **(1 pt)**
(d) Why is quantile normalisation of scores across tracks useful? **(0.5 pts)**

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** **(a)** $\text{LFC}=\log_2(80/320)=\log_2(0.25) = -2$. The alt allele is predicted to reduce G's expression 4-fold (a strong down-regulating effect).

**(b)** Causality uses the unsigned score $\lvert\text{LFC}\rvert$ (any functional effect counts). Direction uses the signed LFC, compared against the sign of the observed eQTL effect.

**(c)** It avoids $\log(0)$ and division by zero when predicted coverage is about 0. It shrinks LFCs toward 0 for lowly expressed genes, which suppresses noise but can hide real effects there.

**(d)** Raw $\Delta$s have different scales per assay and track. Converting each to a quantile against a background of (for example common) variants makes scores comparable and interpretable ("top 1% effect").

**Grading:** (a) 1.0 correct value, 0.5 interpretation (fold and direction). (b) 0.5 per correct pairing with reason. (c) 0.5 purpose, 0.5 bias. (d) 0.5.

</details>

### Question 5: Metrics and where they mislead (4 points)

(a) A causal-eQTL benchmark has 0.5% positives. Model A has AUROC 0.88 and AUPRC 0.06. Is Model A good? Discuss. **(1.5 pts)**
(b) Define *recall at sign accuracy* and explain why it can be more useful than plain sign accuracy. **(1 pt)**
(c) Model X improves Pearson from 0.90 to 0.92 (+2.2%), while Model Y improves AUROC from 0.55 to 0.60 (+9.1%). Which improvement is larger? Argue with an appropriate reformulation. **(1.5 pts)**

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** **(a)** The AUPRC random baseline equals prevalence (0.005), so 0.06 is about 12× random. That is a real signal, but it still means about 94% false positives at typical operating points. AUROC 0.88 looks excellent only because the huge negative set makes FPR small. Conclusion: useful for *ranking or prioritisation*, not for confident individual calls. Report both metrics and the prevalence.

**(b)** Sort variants by $\lvert\hat\Delta\rvert$. Recall at sign accuracy is the largest fraction of variants you can call while keeping sign accuracy ≥ a target (for example 80%). It is better because plain sign accuracy over *all* variants is dragged to about 50% by tiny effects. This metric captures the useful operating point: how many direction calls you can trust.

**(c)** In relative-error terms, X's error $1-r$ falls 0.10 → 0.08 (−20%). Y's above-chance AUROC goes 0.05 → 0.10 (+100%), from a weak base. Neither "%" is directly comparable. The better answer reformulates (error reduction or improvement above chance), adds CIs, and notes that each metric's floor and ceiling distorts relative improvement.

**Grading**

- (a) 0.5: prevalence baseline. 0.5: AUROC inflation with imbalance. 0.5: nuanced conclusion.
- (b) 0.5 definition, 0.5 why better.
- (c) 1.0 for a valid reformulation with numbers. 0.5 for noting relative % is misleading.

</details>

### Question 6: Limitations and improvements (3 points)

(a) Name two limitations of AlphaGenome and propose a concrete fix for each. **(2 pts)**
(b) Propose one change that would make the benchmark comparison against Borzoi and Enformer fairer. **(1 pt)**

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** **(a)** One limitation is that the model is trained only on observational data, so its predictions describe statistical associations between sequence and molecular measurements rather than causal effects; this could be addressed by evaluating and fine-tuning the model on interventional data such as CRISPRi enhancer screens and massively parallel reporter assays, which change sequence while holding the rest of the context fixed. A second limitation is that the model can only predict cell types for which training tracks exist and has no native single-cell conditioning, so rare or disease-specific states are inaccessible; this could be addressed by conditioning the model on a cell-state embedding in the manner of scooby and training on single-cell atlases, then evaluating on single-cell eQTLs. Other acceptable pairs include the 1 Mb window and weak effects beyond 100 kb, addressed by longer context through sparse attention or state-space layers together with distal-enhancer CRISPRi benchmarks; poor calibration, addressed by isotonic or temperature calibration on held-out QTLs and by reporting uncertainty; compute cost, addressed by quantisation and caching reference activations; and the lack of validation on personal genomes, addressed by training and testing on individuals with matched genotype and expression data.

**(b)** The comparison would be fairer if every model were evaluated on identical held-out chromosomes or folds, with the baselines retrained on the same data and splits rather than used as published, so that differences in training data cannot be mistaken for differences in method. Further improvements would be to remove leakage by excluding variants that fall inside any model's training intervals and by accounting for shared GTEx samples, to evaluate all models at a matched resolution and context length, to deduplicate variant sets by linkage disequilibrium and by gene so that correlated variants do not inflate apparent performance, to report bootstrap confidence intervals with paired statistical tests, and to compare against a single fixed baseline rather than the best-performing model per task, since the latter changes the reference point from row to row.

**Grading:** (a) 0.5 per limitation, 0.5 per matching concrete fix (vague fixes like "more data" = 0.25). (b) 1.0 for a specific, justified change.

</details>

### Question 7: Knowledge distillation in depth (4 points)

(a) Explain why the student can be trained on sequences that have no experimental measurement. **(1.5 pts)**
(b) Why does training on mutated sequences specifically help variant-effect prediction? **(1.5 pts)**
(c) Give one way distillation could make the model confidently wrong. **(1 pt)**

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** **(a)** During distillation the training targets are no longer experimental measurements but the predictions of the teacher ensemble, and a teacher can be evaluated on any sequence whatsoever. The supply of labelled training data is therefore no longer limited to genomic regions where assays were performed, and the student can be trained on shifted, reverse-complemented, perturbed and otherwise synthetic sequences for which no measurement exists or could exist.

**(b)** Variant-effect prediction asks for the difference between the predictions for two sequences that differ at a single position, so what matters is the model's behaviour in the immediate neighbourhood of a reference sequence rather than its accuracy at the reference itself. Training on deliberately mutated sequences places training examples exactly in that neighbourhood, so the student learns a smooth and consistent response to small sequence changes instead of extrapolating there, and the inference distribution matches the training distribution.

**(c)** Because the student is trained to agree with the ensemble everywhere, including wherever the ensemble is systematically mistaken, its errors become smooth, confident and consistent rather than noisy and visibly uncertain, so disagreement between replicates can no longer be used as a warning signal and a shared bias of the teachers is reproduced faithfully.

**Grading**

- (a) 1.0: targets come from teachers, not measurements. 0.5: therefore any sequence can be labelled.
- (b) 1.0: effects are local differences, so the neighbourhood of the reference is what matters. 0.5: training and inference distributions match.
- (c) 1.0 for identifying the loss of ensemble disagreement as a warning signal, or an equivalent explanation of confident shared bias.

</details>

### Question 8: Reading the benchmark table (4 points)

The model card reports eQTL direction with Spearman r = 0.49 for AlphaGenome against Borzoi, stated as +25.5%.

(a) What was Borzoi's value, and show the calculation. **(1 pt)**
(b) A different row reports CAGE at 128 bp as slightly *negative* against Enformer. How should that be interpreted? **(1.5 pts)**
(c) Each row compares against a different "best external model". What problem does that create, and what would you report instead? **(1.5 pts)**

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** **(a)** Relative improvement is the new value minus the baseline, divided by the baseline. Writing the baseline as b, we have (0.49 − b)/b = 0.255, so b = 0.49/1.255 ≈ 0.39. Borzoi's Spearman correlation was therefore about 0.39.

**(b)** It means that on that specific task and resolution the specialist predecessor remains slightly better, and the honest reading is that a generalist trained across eleven modalities pays a small tax on individual tasks that a predecessor was optimised for. It should not be hidden: a model claiming to unify modalities is credible precisely because it reports where unification costs something, and a reader should check whether the deficit is larger than the variation between training replicates before treating it as meaningful.

**(c)** Comparing each row against whichever external model happens to be best for that task means the reference point changes from row to row, so the percentages are not commensurable and cannot be averaged, and the comparison is also biased because the best-of-several baselines is itself an optimistic selection. I would instead report absolute metric values for every model on every task in a full matrix, with confidence intervals from bootstrapping and paired tests on the same evaluation examples, and additionally report improvement relative to one fixed, pre-specified baseline so that the numbers can be compared across rows.

**Grading**

- (a) 0.5 for the correct formula, 0.5 for ≈0.39.
- (b) 0.75: generalist tax on a specialist's task. 0.75: should be reported, and compared against replicate variation.
- (c) 0.75: shifting reference point, non-commensurable and optimistically selected. 0.75: full matrix of absolute values with CIs, paired tests and one fixed baseline.

</details>

### Question 9: Designing the missing experiment (4 points)

AlphaGenome lists lack of single-cell conditioning and difficulty with effects beyond 100 kb among its limitations.

(a) Describe concretely how you would add single-cell conditioning, naming an existing model that does this. **(2 pts)**
(b) Design an evaluation that would reveal whether a longer-context model genuinely uses distal sequence. **(2 pts)**

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** **(a)** I would add a conditioning input that places each prediction in a cell state, following scooby: take a precomputed single-cell embedding of the target dataset, pass a cell's coordinates in that embedding to a decoder that sits on top of the shared sequence trunk, and fine-tune the trunk with low-rank adapters so that the pretrained bulk representation is retained while being adapted to sparse single-cell targets. Training targets would be single-cell RNA coverage and ATAC insertions rather than bulk tracks, and the genomic splits would be inherited from pretraining so that no region leaks. Conditioning on a continuous embedding rather than on discrete cell-type labels is important because it allows queries for intermediate states and for cells whose type was never annotated.

**(b)** The evaluation must distinguish nominal receptive field from effective use, which means intervening at distance rather than correlating. I would take enhancer–gene pairs validated by CRISPR interference, stratify them by genomic distance, and compare the model's predicted effect of deleting or shuffling each enhancer in silico against the measured effect, computing the correlation within each distance stratum rather than pooling, since pooling lets proximal pairs carry the result. In parallel I would measure how much of the prediction's variance survives when the distal portion of the input is replaced by shuffled sequence, as Karollus and colleagues did, and I would include a promoter-only control model, so that any claimed benefit of long context must exceed what a promoter-only model achieves. The decisive outcome is whether, for pairs beyond one hundred kilobases, predicted and measured effects correlate at all once the proximal contribution is removed.

**Grading**

- (a) 1.0: cell embedding conditioning on a decoder, scooby named. 0.5: parameter-efficient fine-tuning and single-cell targets. 0.5: continuous embedding rather than labels, splits preserved.
- (b) 0.75: distance-stratified comparison with perturbation data, within-stratum correlation. 0.75: shuffling the distal input to measure variance contribution. 0.5: promoter-only control and the explicit decisive outcome.

</details>

**Total: 3 + 4 + 4 + 4 + 4 + 3 + 4 + 4 + 4 = 34 points**

---

### Question 10: The lineage (4 points)

(a) Name the four architectural answers to the "relate distant positions affordably" problem and the model that introduced each. **(1.5 pts)**
(b) Why is AlphaGenome described as *escaping* the context-resolution trade-off rather than winning it? **(1.5 pts)**
(c) Borzoi's key change was its output, not its architecture. Explain what that bought. **(1 pt)**

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** **(a)** Dilated convolutions, introduced by Basenji in 2018, which make the receptive field grow exponentially with depth so that long context becomes affordable; attention, introduced by Enformer in 2021, which relates distant positions directly rather than through a chain of convolutions; U-Net skip connections, used by Borzoi and made central by AlphaGenome, which carry fine-scale encoder features past the coarse pathway; and state-space or structured-convolution blocks, namely the Hydra blocks of Cerberus and the Mamba layers of Caduceus, which restore linear rather than quadratic scaling in sequence length. Each was adopted when the previous answer reached its ceiling.

**(b)** Because the two requirements are met at different places in the network rather than being balanced against each other. Every model from Basenji to Borzoi bought context by coarsening its output, since attention cost and memory scale with the number of tokens, so longer inputs forced larger bins. AlphaGenome instead runs attention at 128 bp, which is 8,192 tokens over a megabase and therefore affordable, and then uses a convolutional decoder with skip connections to upsample back to 1 bp, reinjecting the high-resolution features that the coarse pathway discarded. Nothing is traded away: attention gets its coarse tokens and the output gets its base resolution, because they happen in different components.

**(c)** Predicting RNA-seq coverage rather than chromatin tracks or CAGE makes splicing and polyadenylation askable, because those processes are visible as the shape of coverage along a transcript — exon-level steps for splicing, three-prime-end position for polyadenylation — whereas an accessibility or initiation track contains no information about them. The general lesson is that what a model can be asked is set by what it was trained to emit rather than by how large it is.

**Grading**
- (a) 0.375 each for dilated convolutions/Basenji, attention/Enformer, U-Net skips/Borzoi–AlphaGenome, SSM blocks/Cerberus–Caduceus.
- (b) 0.75: identifies that attention runs coarse and the decoder restores resolution, so the requirements are met in different components. 0.75: explains why earlier models had to trade, namely that cost scales with token count.
- (c) 0.5: RNA-seq coverage makes splicing and polyadenylation visible as coverage shape. 0.5: states the general lesson about output modality determining answerable questions.

</details>

### Question 11: What the lineage table does not show (3 points)

(a) Why should the "input length" column be read as an upper bound? **(1.5 pts)**
(b) Design the experiment that would test whether AlphaGenome uses its megabase. **(1.5 pts)**

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** **(a)** Because nominal receptive field is a statement about what the architecture *can* see, not about what the trained model actually uses. Karollus and colleagues demonstrated for Enformer that most of its explained variance came from promoter-proximal sequence and that there was no systematic distance decay for distal expression quantitative trait loci, which is the signature of a model that is not exploiting its long range. A model can therefore possess a megabase of nominal context and behave substantially like a ten-kilobase model, so every entry in the input column is an upper bound on behaviour rather than a description of it.

**(b)** A distance-resolved ablation. Take a set of loci with measured read-outs, and replace the input sequence at increasing distances from the transcription start site with dinucleotide-preserving shuffles, which destroy motif content while leaving base composition and local statistics intact so that the perturbation is not detectable as a composition shift. Measure how much the prediction changes as a function of the distance of the shuffled window, producing a response profile rather than a single number. A model genuinely using distal sequence will show a response that decays gradually over hundreds of kilobases; a model that is not will show a response confined to the first few kilobases regardless of its nominal window. Report the profile for several modalities separately, since splicing predictions should be local while enhancer-driven expression should not, and compare against an interventional anchor such as CRISPR interference effect sizes stratified by distance, since the question is ultimately whether distal regulation is captured.

**Grading**
- (a) 0.75: distinguishes nominal capacity from used context. 0.75: cites the Karollus finding, promoter-proximal variance and no distance decay for distal eQTLs.
- (b) 0.5: shuffle sequence at increasing distances, dinucleotide-preserving. 0.5: measure a response profile, not a single comparison, and state the expected contrast. 0.5: stratify by modality and anchor against distance-stratified CRISPRi.

</details>

### Question 12: Generalist versus specialist (3 points)

(a) AlphaGenome is benchmarked against a *different* baseline for each modality. Why is that the right design, and what does it prevent you from doing? **(1.5 pts)**
(b) A few comparisons are slightly negative. Why is that the expected signature of a generalist rather than a failure? **(1.5 pts)**

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** **(a)** It is right because the question a unified model must answer is whether it matches the best available specialist on each task, not whether it beats some single global competitor, so each modality is compared against the strongest model for that modality: Borzoi for RNA-seq coverage, Enformer for CAGE, ChromBPNet for base-resolution accessibility profiles, DeltaSplice or Pangolin for splicing, and Orca for contacts. What it prevents is aggregation: because every bar has a different baseline, the reported percentages are not on a common scale and cannot be averaged into a single headline figure, and any summary statistic across modalities would be meaningless. The honest presentation is therefore a count, namely that AlphaGenome matched or beat the best external model in twenty-two of twenty-four track evaluations and twenty-five of twenty-six variant-effect evaluations.

**(b)** Because a specialist is tuned for one read-out and can exploit assumptions specific to it, whereas a generalist shares capacity and representations across eleven modalities, so small losses in individual niches are the price of breadth. The reported negatives, CAGE at 128 bp against Enformer and MFASS against Pangolin, are exactly that pattern: parity almost everywhere with occasional small deficits where a dedicated model is optimised. Reporting them is a mark of honesty rather than weakness, and the correct reading is that the generalist's value lies in answering many questions with one model and one set of variant scores, which a collection of specialists cannot do coherently because their scores are not comparable to one another.

**Grading**
- (a) 0.75: the right question for a unified model is per-task parity with the best specialist, naming at least three baselines. 0.75: percentages are not on a common scale and cannot be averaged, so a count is the honest summary.
- (b) 0.75: specialists are tuned and can exploit task-specific assumptions while a generalist shares capacity. 0.75: names the specific negatives and reads them as the expected signature, with the coherence argument for a single model.

</details>

### Question 13: Where AlphaGenome sits now (3 points)

(a) What limitation of AlphaGenome does AlphaGenome 2 address, and how? **(1.5 pts)**
(b) Name two 2026 results that bear on whether this line has solved distal regulation. **(1.5 pts)**

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** **(a)** The fixed output vocabulary. AlphaGenome has a set of output heads corresponding to the cell types and assays present in its training data, so a cell type absent from training has no output unit and cannot be predicted at all, and the resolution of the question that can be asked is bounded by the output index. AlphaGenome 2 addresses this by supplying the condition as a joint input at every layer, with one condition per call, so that a new condition is a new input vector rather than a new parameter and the model can in principle be queried for a context it never saw, provided that context can be described in the same representation. This is the same design principle that separates Decima, which indexes about eight thousand eight hundred and fifty pseudobulk contexts in its output, from DeepSpot-M, which supplies the gene as a query, and from ChromFound's genome-aware tokenisation as against EpiAgent's fixed element vocabulary.

**(b)** First, the CRISPR interference evidence: AlphaGenome 2 leads on the Gasperini screen with a correlation of about zero point five four against zero point four five but is tied with Cerberus and AlphaGenome 1 on the Fulco screen at around zero point seven, and reports no gain beyond roughly one hundred kilobases, while an independent benchmark found Cerberus gave no improvement on distal enhancers despite improving on expression quantitative trait loci. Second, the activity-by-contact model, a formula with no machine learning at all whose activity term is the geometric mean of accessibility and H3K27ac and whose contact term can be a distance power law, remains competitive with these models on distal enhancer–gene assignment. Together these indicate that the line has substantially solved promoter-proximal prediction while distal regulation remains open, and that the consistency of this across attention, state-space and diffusion architectures suggests the limitation is not architectural.

**Grading**
- (a) 0.75: the fixed output vocabulary, so unseen cell types have no output unit. 0.75: condition-as-input at every layer makes a new condition a new input vector, with at least one parallel such as Decima versus DeepSpot-M.
- (b) 0.75: the CRISPRi picture with at least two specific figures and the no-gain-beyond-100 kb point. 0.75: ABC's continued competitiveness, and the architecture-independence argument.

</details>

## Sources

- Avsec *et al.*, *Nature* 649, 1206–1218 (2026): [doi:10.1038/s41586-025-10014-0](https://doi.org/10.1038/s41586-025-10014-0) · [PubMed](https://pubmed.ncbi.nlm.nih.gov/41606153/)
- Google DeepMind blog: [AlphaGenome: AI for better understanding the genome](https://deepmind.google/blog/alphagenome-ai-for-better-understanding-the-genome/)
- Official model card: [google/alphagenome on Hugging Face](https://huggingface.co/google/alphagenome-fold-3/blob/main/README.md)
- Background: Avsec *et al.* 2021 (Enformer, *Nat. Methods*); Linder *et al.* 2025 (Borzoi, *Nat. Genet.*); Hingerl *et al.* (scooby, single-cell seq2func).

*Architecture channel widths and per-modality loss details are summarised from secondary write-ups of the paper's Methods. Check the Methods and Extended Data before quoting them in an exam.*
