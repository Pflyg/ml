# DeepC: Predicting 3D Genome Folding with Megabase-Scale Transfer Learning

**Paper:** Schwessinger, R., Gosden, M., Downes, D., Brown, R. C., Oudelaar, A. M., Telenius, J., Teh, Y. W., Lunter, G. & Hughes, J. R. "DeepC: predicting 3D genome folding using megabase-scale transfer learning." *Nature Methods* 17, 1118–1124 (2020). [doi:10.1038/s41592-020-0960-3](https://doi.org/10.1038/s41592-020-0960-3)
**Lecture link:** L5 ("Prediction of 3D interactions from DNA sequence alone with DeepC"; the lecture asks "What is the major drawback of DeepC?"). Contemporaneous with [Akita](papers/akita.md); superseded for cell-type specificity by [C.Origami](papers/corigami.md) and [UniversalEPI](papers/universalepi.md).
**Keywords:** transfer learning, megabase-scale, Hi-C, 5 kb bins, skewed vector encoding, dilated convolutional module, chromatin interaction profile, domain boundaries, in silico mutagenesis, genome-wide screen, structural variants, single base-pair variants, CTCF, tissue-specific Hi-C, IMR90, GM12878, K562

> **TL;DR.** DeepC predicts chromatin folding from **megabase windows of DNA sequence**, in a **two-stage transfer-learning** design: first train a convolutional network to predict **chromatin features** (the Basset/DeepSEA-style task, which has abundant labels), then **transfer those weights** and train a **dilated convolutional module plus a dense layer** to predict Hi-C interaction profiles, for which labels are far scarcer. Hi-C is encoded not as a 2D matrix but as a **vector of pairwise interaction values at 5 kb resolution** (a "skewed" diagonal-centred representation). It predicts domain boundaries, learns sequence determinants of folding and scores both structural variants and single base-pair changes genome-wide.

---

## 1. Background and the two problems DeepC solves

**Problem 1: scale.** Regulatory elements interact across megabases and intervening boundary elements change contacts substantially, so a useful model needs megabase context while still resolving base-pair-level sequence determinants.

**Problem 2: data scarcity.** All-versus-all contact mapping is expensive, so there are far fewer high-quality Hi-C datasets than chromatin-feature datasets, and the number of effectively independent training examples (genomic windows) is small relative to the size of a network that can see a megabase.

**The solution: transfer learning.** Chromatin-feature prediction from sequence has abundant labels (hundreds of tracks genome-wide). Training on that task first forces the convolutional layers to learn motif and regulatory-element detectors; those weights are then reused, and only the long-range integration layers are trained on Hi-C. This is the same logic as [EPCOT](papers/epcot.md)'s pretraining and [Chiron3D](papers/chiron3d.md)'s use of foundation-model embeddings, arrived at independently.

## 2. Inputs → outputs

| | Content |
|---|---|
| Input | One-hot DNA, **megabase-scale window** |
| Target encoding | Hi-C represented as a **vector of pairwise interaction values between 5 kb bins**, that is the diagonal-centred ("skewed") set of contacts for the central bin against its neighbours out to the window edge, rather than a full 2D matrix |
| Architecture | Convolutional module (weights transferred from the chromatin-feature task) → **dilated convolutional module** for large-scale context at preserved resolution → fully connected layer integrating over the megabase → interaction-profile output |
| Training | Tissue-specific Hi-C; evaluated on held-out chromosomes not used in training or validation |

⚖️ **Why a vector rather than a matrix?** Predicting the full $N\times N$ matrix multiplies the output dimension and forces the model to spend capacity on the strongly distance-dependent bulk of the map. Predicting the diagonal-centred interaction profile for each position keeps the output small, makes the per-window task well-posed, and still allows a full map to be assembled by sliding the window. The cost is that the model is never trained to make the assembled map globally self-consistent, and symmetry is not enforced architecturally the way [Akita](papers/akita.md) enforces it.

## 3. The lecture's question: what is DeepC's major drawback?

**The input is DNA sequence only, so a DeepC model cannot be extended to a different cell type.** Sequence is identical in every cell type, so a model trained on one tissue's Hi-C predicts that tissue's folding and nothing else; capturing another cell type requires new Hi-C data and retraining. This is the same structural limitation as Akita and Orca, and it is precisely what [C.Origami](papers/corigami.md) (DNA + CTCF ChIP + ATAC) and [UniversalEPI](papers/universalepi.md) (DNA + ATAC) were designed to remove.

A second, related drawback is that transfer learning fixes the features to those useful for chromatin-feature prediction, so anything relevant to folding but not to chromatin features must be learned by the later layers alone.

## 4. What DeepC was used for

- **Domain boundaries at high resolution**, predicted from sequence, including boundaries not obviously explained by a single CTCF site.
- **Sequence determinants of folding**, probed by in silico mutagenesis, recovering CTCF and its orientation dependence.
- **Genome-wide in silico screens**, estimating the change in chromatin interactions for mutations across the genome, which is only feasible because the output is a compact vector.
- **Variant effects at two scales**: large structural variations (deletions, inversions) and **single base-pair** changes, the latter being the headline claim relative to polymer-modelling approaches, which cannot operate at base resolution.

## 5. Limitations

- **Sequence only** → no new cell types (the major drawback above).
- **5 kb bins** blur individual loop anchors.
- The diagonal-centred vector encoding does not enforce global consistency or symmetry of the assembled map.
- Transferred features were optimised for a different task.
- Hi-C targets are noisy and depth-dependent; distance normalisation choices strongly affect what the model is asked to predict.
- Predicted contact changes are not demonstrated regulatory consequences; linking a predicted boundary loss to a gene requires separate evidence.

## 6. Exam-style questions

**Q1.** What is DeepC's input, and in what form is its Hi-C target encoded?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The input is a one-hot encoded DNA sequence spanning a megabase-scale window, so that distal elements and intervening boundary elements fall inside the model's view. The target is not a full two-dimensional contact matrix but a vector of pairwise interaction values between five-kilobase genomic bins, that is the diagonal-centred profile of contacts between a central bin and the bins around it out to the edge of the window, so each training example pairs one long sequence with one compact interaction profile and full maps are assembled by sliding the window along the genome.

**Grading keywords:** megabase one-hot sequence window (0.5); vector of pairwise values between 5 kb bins rather than a 2D matrix (0.75); diagonal-centred profile, maps assembled by sliding (0.25).

</details>

**Q2.** State DeepC's major drawback as the lecture asks it, and name two models that remove it.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Its major drawback is that it takes DNA sequence as its only input, and because the genome sequence is identical in every cell type, a trained DeepC model produces the same prediction for every cell type and therefore cannot be extended to a cell type it was not trained on; capturing a new tissue requires new Hi-C data and retraining the model. C.Origami removes this by additionally taking cell-type-specific CTCF ChIP-seq and ATAC-seq tracks as inputs, and UniversalEPI removes it by taking DNA together with ATAC-seq, so in both cases supplying the new cell type's measurements changes the prediction without retraining.

**Grading keywords:** sequence identical across cell types, so no generalisation and retraining required (0.75); C.Origami with CTCF and ATAC (0.5); UniversalEPI with ATAC (0.25).

</details>

**Q3.** Why does DeepC use transfer learning rather than training on Hi-C from scratch?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** High-quality Hi-C datasets are expensive and few, and because each training example consumes a megabase of sequence the number of effectively independent examples in a genome is small relative to the capacity needed to see that much context, so training the whole network on Hi-C alone would overfit. Chromatin-feature prediction from sequence, by contrast, has abundant genome-wide labels across hundreds of tracks, and a network trained on it must learn motif and regulatory-element detectors. DeepC therefore trains the convolutional layers on that task first and transfers their weights, so that only the long-range integration layers have to be fitted on the scarce Hi-C labels.

**Grading keywords:** few Hi-C datasets, few independent megabase windows, overfitting risk (0.75); chromatin-feature task has abundant labels and teaches motif detectors (0.5); only long-range layers fitted on Hi-C (0.25).

</details>

**Q4.** Explain why a dilated convolutional module is used for the long-range stage.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Reaching megabase context with ordinary convolutions requires either very many layers or aggressive pooling, and pooling discards the positional resolution needed to localise boundary elements. Dilated convolutions insert gaps between the positions a kernel reads, so stacking layers with geometrically increasing dilation expands the receptive field exponentially with depth while the parameter count grows only linearly and the output resolution is preserved. That combination, a very large field of view together with retained resolution, is exactly what a model that must integrate a megabase yet pinpoint base-pair determinants requires.

**Grading keywords:** pooling loses resolution, plain convolutions need excessive depth (0.5); dilation gives exponential receptive-field growth with linear parameters (0.75); resolution preserved, matching the task (0.25).

</details>

**Q5.** DeepC claims to predict effects of single base-pair variants on folding. Why is that notable, and what should make you cautious?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** It is notable because the alternative approaches at the time were polymer and physical models, which operate on coarse-grained representations driven by annotated binding sites and therefore cannot in principle respond to a single nucleotide change, so a sequence-based neural network is the only kind of model that can score every possible substitution and be used in a genome-wide in silico screen. Caution is warranted on three grounds: the target data are binned at five kilobases, so the model is being asked for a fine-grained cause of a coarse-grained effect; predicted differences for single substitutions are small relative to the noise of Hi-C and to the model's own variability across window placements and random seeds, which is a documented instability for attribution in three-dimensional models; and a predicted change in contact is not evidence of a regulatory or phenotypic consequence without separate validation such as targeted editing followed by Capture-C or HiChIP.

**Grading keywords:** polymer models cannot act at base resolution, enables genome-wide screens (0.75); 5 kb target versus single-base query, noise and instability across shifts and seeds (0.75); contact change is not function, needs editing plus contact validation (0.5).

</details>

**Q6.** Compare the output representations of DeepC and Akita and state one consequence of each choice.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** DeepC predicts a compact vector of pairwise interaction values for a central bin against its surroundings at five-kilobase resolution, whereas Akita predicts the upper triangle of a full contact matrix in two-kilobase bins and explicitly symmetrises its output by averaging the matrix with its transpose. The consequence of DeepC's choice is efficiency: the output is small, so genome-wide in silico mutagenesis screens are computationally feasible, but the assembled map is a collage of independently predicted profiles with no architectural guarantee of symmetry or global self-consistency. The consequence of Akita's choice is coherence: the predicted map is symmetric and internally consistent by construction and can be compared with a measured map directly with insulation and distance-stratified metrics, but the larger output and the two-dimensional trunk make exhaustive mutagenesis far more expensive.

**Grading keywords:** vector profile versus symmetrised upper-triangular matrix (0.75); DeepC cheap screens but no global consistency (0.5); Akita coherent map but costly (0.5).

</details>

**Q7.** The chromatin-feature pretraining fixes DeepC's convolutional features. Describe a folding-relevant signal those features might miss.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The pretraining task rewards features that predict where transcription factors bind and where marks are deposited, so it will represent CTCF motifs and active regulatory elements well. It need not represent signals that matter for folding but not for chromatin features, for example the **orientation** of a CTCF motif, which is critical for loop extrusion blocking but largely irrelevant to whether a peak is called, or longer-range sequence properties such as repeat content, GC isochore structure and nucleosome-positioning sequence that influence compartmentalisation and polymer stiffness without producing distinctive peaks. Because only the later layers are trained on Hi-C, any such signal has to be reconstructed from the fixed representation, which may have discarded it; a straightforward diagnostic is to test whether the model's predictions change when a CTCF motif is reversed in place, and a straightforward remedy is to fine-tune the transferred layers on the Hi-C objective rather than freezing them.

**Grading keywords:** motif orientation is crucial for extrusion but not for peak calling (0.75); compartment-relevant sequence properties without peaks (0.5); diagnostic by motif inversion and remedy by fine-tuning (0.5).

</details>

**Q8.** You have Hi-C in one cell type and want predictions in a related cell type where only ATAC-seq exists. Explain why DeepC cannot help directly and what you would do.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** DeepC's only input is sequence, which is the same in both cell types, so the trained model will return the first cell type's folding for the second cell type and cannot respond to the difference between them; retraining is impossible because the second cell type has no Hi-C labels. I would instead use a model that conditions on a cell-type-specific input, giving it the available ATAC track: UniversalEPI is designed for exactly this situation, predicting interactions between accessible regions from sequence and ATAC alone and generalising to unseen cell types with reported Spearman correlations above nine tenths, while EPCOT can also be fine-tuned for contact prediction from sequence plus accessibility, and C.Origami would be preferable if CTCF ChIP-seq could also be obtained. I would validate transfer by checking predictions at loci where the two cell types are known to differ, for example differentially accessible enhancers, rather than only at conserved boundaries, since conserved structure would look correct even for a model that ignored the new input.

**Grading keywords:** sequence identical so DeepC returns the trained cell type, no labels to retrain (0.75); UniversalEPI, EPCOT or C.Origami conditioned on available tracks (0.75); validate at differential loci rather than conserved ones (0.5).

</details>

**Q9.** DeepC, Akita, C.Origami, UniversalEPI and Chiron3D all predict contacts. Organise them by input and by output and state which you would choose for in silico mutagenesis of a CTCF site, and why.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** By input, DeepC, Akita, Orca and Chiron3D take DNA sequence only and are therefore cell-type specific through their training data rather than their inputs, whereas C.Origami adds CTCF ChIP-seq and ATAC-seq and UniversalEPI adds ATAC-seq, which lets both generalise to unseen cell types. By output, Akita and C.Origami predict contact matrices over a window, Orca predicts a hierarchy of matrices from kilobase to chromosome scale, DeepC predicts a diagonal-centred interaction vector, UniversalEPI predicts interaction strengths only between pairs of accessible regions together with an uncertainty, and Chiron3D predicts CTCF HiChIP maps. For in silico mutagenesis of a CTCF site I would choose a sequence-only model, and specifically Chiron3D if the relevant cell type is available, because editing a base in a model that also receives measured CTCF and accessibility tracks leaves those tracks unchanged and therefore evaluates an internally inconsistent input, so part of the predicted effect reflects the stale measurements rather than the edit; Chiron3D additionally targets CTCF HiChIP, which is the assay most directly reporting the loops a CTCF site creates, and provides nucleotide-level attribution. I would still validate with base editing followed by HiChIP or Capture-C and check attribution stability across window shifts and seeds.

**Grading keywords:** correct grouping by input, sequence-only versus track-conditioned (0.75); correct grouping by output type (0.5); choose sequence-only because edited sequence with stale tracks is inconsistent (0.75); Chiron3D justified by assay match and attribution, plus validation (0.5).

</details>
