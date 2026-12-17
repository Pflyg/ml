# Machine Learning for RNA Secondary Structure Prediction

**Paper:** Sacco, Bussi & Sanguinetti, "Machine learning for RNA secondary structure prediction: a review of current methods and challenges", *RNA* 32(4):443–456 (2026). Read with Flamm et al., "Caveats to deep learning approaches to RNA secondary structure prediction" (*Front. Bioinform.*) and Szikszai et al., "Deep learning models for RNA secondary structure prediction (probably) do not generalize across families" (*Bioinformatics*).
**Lecture link:** L14 Structure prediction — the RNA counterpart of [AlphaFold 2](papers/alphafold2.md). Compare [trRosettaRNA2](papers/trrosettarna2.md) for 3D; [DNA language models](papers/dna-language-models.md) and [Evo 2](papers/evo2.md) for the foundation-model analogy; [ML pitfalls](papers/ml-pitfalls.md) for the splitting argument.
**Keywords:** RNA secondary structure, base pairing, thermodynamic model, nearest-neighbour model, Zuker algorithm, minimum free energy, ab initio, evolutionary methods, hybrid methods, RNA foundation models, family generalisation, Rfam, SincFold, UFold, homology leakage, chemical probing, SHAPE

> **🔑 INPUT → OUTPUT**
>
> | | Specification |
> |---|---|
> | **Input** | An RNA sequence (ab initio), optionally with an **MSA** (evolutionary) or **chemical probing data** (hybrid) |
> | **Output** | The **base-pairing pattern**: which nucleotides pair with which — equivalently a binary contact matrix over sequence positions |
> | **Classical baseline** | **Thermodynamic folding**: minimise free energy under the nearest-neighbour model, by dynamic programming |
> | **The three families** | **Ab initio** (sequence only), **evolutionary** (MSA covariation), **hybrid** (deep learning + thermodynamics or experimental data) |

> **TL;DR.** RNA structure prediction looks like protein structure prediction and has had none of its success. Deep models report excellent accuracy on standard benchmarks and then **fail on RNA families they were not trained on**, which is the regime that matters, because the benchmarks share homologous sequences between training and test. The honest summary of the field is that **a 40-year-old thermodynamic model is still competitive out of distribution**.

> **🧭 HOW TO USE THIS.** The clearest case on the site of **benchmark success without generalisation**, and the sharpest contrast with [AlphaFold](papers/alphafold2.md) — same problem shape, same tools, opposite outcome. Be ready to (i) explain the family-generalisation failure as a splitting problem, (ii) say why RNA lacks what made protein folding work, (iii) place the three method families, and (iv) say what would constitute real progress.

---

## 1. The problem, and the classical answer

🧮 **What is predicted.** RNA is single-stranded and folds back on itself, with A pairing to U and G to C (plus the wobble G–U). The secondary structure is the set of such pairs, forming stems, loops, hairpins and bulges. It is a **contact matrix over positions in a 1D chain** — the same object as a protein contact map and as a Hi-C matrix ([C.Origami](papers/corigami.md)), which is why the architectures rhyme.

🧮 **The thermodynamic baseline.** The **nearest-neighbour model** assigns a free energy to each stacked base-pair step and to each loop type, measured experimentally, and the structure is the one minimising total free energy. Because the energy decomposes over nested substructures, the minimum can be found exactly by **dynamic programming** (the Zuker algorithm), in cubic time. This is a *physical* model with experimentally determined parameters, which is the key fact about it.

⚖️ **Why that matters for the comparison.** A thermodynamic model does not have a training distribution. It cannot overfit to a sequence family because it never saw one, so its accuracy on a novel family is the same as on a familiar one. **Every comparison between a learned model and the thermodynamic baseline is therefore a comparison between something that can degrade out of distribution and something that cannot.**

---

## 2. The three families of method

| Family | Input beyond the sequence | Logic |
|---|---|---|
| **Ab initio** | None | Predict pairing from the single sequence directly — e.g. UFold, SincFold |
| **Evolutionary** | A **multiple sequence alignment** | Covarying positions indicate pairs, as in protein contact prediction |
| **Hybrid** | Thermodynamic terms or **experimental probing** (SHAPE, DMS) | Constrain or correct a learned prediction with physics or measurement |

🧮 **RNA foundation models** follow the DNA and protein pattern: pre-train a backbone by masked-nucleotide prediction over large unlabelled sequence collections, then fine-tune on the small labelled structure sets. RiNALMo and relatives report that general-purpose RNA language models generalise reasonably on structure tasks.

⚖️ **The evolutionary family is where the protein analogy breaks.** Protein contact prediction works because millions of homologous sequences are available, so covariation between contacting residues is measurable. **RNA alignments are far smaller and much harder to build**, because RNA sequence diverges fast while structure is conserved, so the alignment itself depends on knowing the structure — which is the circularity at the heart of the evolutionary approach. Homology search for structured RNA is an open problem in its own right.

---

## 3. The generalisation failure

🧮 **The finding.** Deep models report high accuracy on standard test sets and much lower accuracy on RNA families absent from training. Szikszai et al. put it in their title: such models *probably do not generalize across families*.

🧮 **Why the benchmarks hide it.** Structure databases are organised by **family** (Rfam), and families contain many homologous sequences. A random train/test split therefore places near-identical sequences on both sides, so the test measures **recall of memorised family structures** rather than prediction. The correct split is by family, and performance drops sharply under it.

⚖️ **This is exactly the whole-chromosome hold-out argument** from [week 3](course/week03.md), transposed from genomic position to sequence homology. In both cases the unit of near-duplication is larger than the unit being split, and in both cases the field's standard benchmark was optimistic for years before anyone enforced grouped splitting. **The general rule: split by whatever the near-duplicates share, not by example.**

🧮 **What actually improved it.** Langeberg et al. (*RNA* 2026) built a larger and more diverse paired sequence–structure dataset and **retrained SincFold unchanged**, finding improved performance on previously unseen families. The architecture was not the bottleneck; the **training data's family coverage** was.

⚖️ **That result is the most useful thing in this literature**, and it generalises: when a model fails out of distribution, the first question is whether the training set spans the distribution, not whether the architecture is expressive enough. The same conclusion appears in [Hi-TPH](papers/hi-tph.md) for TCR binding and in [expanded training data](papers/abc-crispri.md) arguments for enhancer–gene prediction.

---

## 4. Why RNA has not had its AlphaFold moment

| Ingredient AlphaFold had | RNA's position |
|---|---|
| **~200,000 experimental structures** (PDB) | A few thousand RNA structures, dominated by ribosomal and tRNA |
| **Deep MSAs** from millions of homologues | Small, hard-to-build alignments; homology search unsolved for structured RNA |
| **A rigid, well-defined fold** | RNA is **conformationally flexible** and often populates several structures |
| **A community benchmark with blind assessment** (CASP) | RNA-Puzzles exists but is far smaller |

⚖️ **The flexibility point deserves emphasis** because it changes what "correct" means. A protein usually has one native fold; many RNAs — riboswitches above all — **function by switching between conformations**, so a single predicted structure can be wrong in principle, not just in practice. [trRosettaRNA2](papers/trrosettarna2.md) explicitly targets conformer generation for this reason.

---

## Limitations

- **Family-level generalisation remains the open problem**; within-family accuracy is not the quantity of interest.
- **Training data is small and taxonomically skewed** toward ribosomal RNA and tRNA.
- **Pseudoknots** are excluded by the dynamic-programming formulation and handled poorly by most methods, though they are functionally important.
- **Alignment circularity** in evolutionary methods: good alignments need structure, which is what is being predicted.
- **A single predicted structure misrepresents flexible RNAs** that populate ensembles.
- **Chemical probing data is itself a model output**, not a direct read of pairing, so hybrid methods inherit its assumptions.

---

## Understanding questions

**Q1.** Explain the family-generalisation failure and why standard benchmarks concealed it.

<details>
<summary>Show answer & key points</summary>

**Answer.** Deep learning models for RNA secondary structure report high accuracy on the standard test sets and substantially lower accuracy on RNA families that were absent from their training data, which is the setting of practical interest since a method is wanted precisely for sequences whose structure is not already known. The benchmarks concealed this because RNA structure databases are organised by family, with Rfam the canonical resource, and a family consists of many homologous sequences that share both sequence and structure. A random split of sequences into training and test sets therefore places near-identical relatives of each test sequence into training, so what the test measures is whether the model can reproduce a structure it has effectively already seen, which is recall of memorised family structures rather than prediction. Splitting by family instead of by sequence removes that leakage, and performance falls sharply under it, which is the finding that the generalisation paper states in its title. The structural lesson is the same one that produced whole-chromosome hold-out in regulatory genomics: the unit of near-duplication in the data is larger than the unit the split operates on, so the split must be performed at the level of whatever the near-duplicates share, which is genomic position in one case and sequence homology in the other. The practical corollaries are that any reported accuracy must state its splitting scheme before it can be interpreted, that comparisons against thermodynamic baselines are especially informative because a physical model has no training distribution and therefore cannot degrade out of distribution, and that progress should be measured on held-out families rather than on pooled test sets.

**Key points:** models score highly on standard tests and much worse on families absent from training, which is the setting of interest since structures are wanted for unknown sequences; databases are family-organised as in Rfam and families contain homologous sequences sharing sequence and structure, so random splits leak near-identical relatives into training and measure recall of memorised family structures; family-level splitting removes the leakage and performance drops sharply; the lesson matches whole-chromosome hold-out, since the near-duplication unit exceeds the split unit, homology here and genomic position there, so splits must occur at the level the duplicates share; corollaries are that accuracy is uninterpretable without its splitting scheme, that thermodynamic baselines are especially informative since a physical model has no training distribution and cannot degrade out of distribution, and that progress belongs on held-out families.

</details>

**Q2.** Why has RNA structure prediction not matched protein structure prediction, given the same problem shape and tools?

<details>
<summary>Show answer & key points</summary>

**Answer.** Because the ingredients that made protein structure prediction work are largely absent. The decisive one is evolutionary signal: protein contact prediction and subsequently end-to-end structure prediction rest on deep multiple sequence alignments assembled from millions of homologues, within which residues in physical contact covary because a disruptive mutation at one is tolerated only when compensated at the other. RNA alignments are far smaller and much harder to construct, because RNA sequence diverges rapidly while structure is conserved, so building a good alignment presupposes knowing the structure, which is the quantity being predicted; homology search for structured RNA remains an open problem in its own right, and this circularity limits the evolutionary family of methods at its foundation. The second missing ingredient is data: the Protein Data Bank holds on the order of two hundred thousand experimental protein structures while experimentally determined RNA structures number in the low thousands and are dominated by ribosomal RNA and transfer RNA, so both the quantity and the diversity of supervision are an order of magnitude short. The third is that the target itself is less well defined, since many functional RNAs, riboswitches most obviously, work by switching between alternative conformations, so a single predicted structure may be wrong in principle rather than merely inaccurate, which is why recent work explicitly targets conformer ensembles. A fourth, smaller factor is the absence of a community blind assessment on the scale of the protein one, which was instrumental in exposing overstated performance and driving genuine progress. The consequence is that a forty-year-old thermodynamic model with experimentally measured parameters remains competitive out of distribution, which is not a statement anyone makes about protein folding.

**Key points:** the decisive gap is evolutionary signal, since protein methods rest on deep alignments of millions of homologues where contacting residues covary, whereas RNA alignments are small and hard to build because sequence diverges while structure is conserved, making good alignment presuppose the structure being predicted, with homology search for structured RNA itself unsolved; data is the second gap, with about two hundred thousand protein structures against a few thousand RNA structures dominated by ribosomal and transfer RNA, short in both quantity and diversity; the target is less well defined since riboswitches and similar RNAs function by switching conformations, so one predicted structure can be wrong in principle, motivating conformer-ensemble methods; the absence of a large blind community assessment is a further factor; consequently a forty-year-old thermodynamic model stays competitive out of distribution.

</details>

**Q3.** Why is the thermodynamic baseline unusually informative in this field?

<details>
<summary>Show answer & key points</summary>

**Answer.** Because it has no training distribution. The nearest-neighbour model assigns free energies to stacked base-pair steps and to loop types from experimental measurement, and the predicted structure is the one minimising total free energy, found exactly by dynamic programming because the energy decomposes over nested substructures. Nothing in this procedure is fitted to a corpus of known structures, so the model cannot have memorised a family and its accuracy on a novel family is the same as on a familiar one. That property makes it the natural control for the generalisation question, since any learned model that beats it on a random split but not on a family-held-out split has demonstrated memorisation rather than prediction, and the comparison localises the failure precisely. It also makes the baseline a floor that genuinely must be cleared: a learned method that does not exceed thermodynamic folding on unseen families has added nothing for the use case that matters, however large its margin on standard benchmarks. A complete answer should note the baseline's own limits, since it is not an oracle. Its parameters were measured under particular conditions and do not capture every context, it excludes pseudoknots by the same nesting assumption that makes exact optimisation possible, it predicts the minimum-free-energy structure rather than the physiologically relevant one, which may be a different member of the ensemble or kinetically trapped, and its accuracy is in absolute terms modest. The point is not that it is good but that it is unbiased with respect to the test set, which is exactly the property under examination.

**Key points:** it has no training distribution, since the nearest-neighbour model takes experimentally measured free energies for stacked pairs and loops and finds the minimum exactly by dynamic programming over nested substructures, with nothing fitted to known structures; so it cannot have memorised a family and performs the same on novel and familiar families, making it the natural control for generalisation, since beating it on random splits but not family-held-out splits demonstrates memorisation and localises the failure; it is also a floor that must genuinely be cleared, since not exceeding it on unseen families adds nothing for the real use case; its own limits are condition-specific parameters, exclusion of pseudoknots by the nesting assumption enabling exact optimisation, prediction of the minimum-free-energy rather than the physiologically relevant or kinetically trapped structure, and modest absolute accuracy; the point is unbiasedness with respect to the test set, not quality.

</details>

**Q4.** Langeberg et al. improved generalisation by expanding the training data and retraining an existing model unchanged. What does that establish?

<details>
<summary>Show answer & key points</summary>

**Answer.** That the limiting factor was the coverage of the training data rather than the expressiveness of the architecture. They assembled a large and diverse dataset of paired RNA sequences and secondary structures, retrained SincFold on it without modifying the model, and observed improved performance on RNA families the model had not previously seen, which is precisely the axis on which deep methods had been failing. Since the architecture was held fixed, the improvement cannot be attributed to modelling capacity, and since the evaluation was on unseen families, it cannot be attributed to additional memorisation of the old families. The conclusion is that the models were already capable of representing the mapping and were limited by the diversity of supervision available for it. The result matters beyond RNA because it supplies a diagnostic rule: when a model fails out of distribution, the first question is whether the training set spans the distribution, not whether the network is deep enough, and the architectural response is the more fashionable but less often correct one. The same pattern appears elsewhere on this site, where a hierarchical dataset with better negative sampling produced a nineteen per cent gain in T cell receptor binding prediction over state-of-the-art tools without architectural novelty, and where enhancer-gene prediction improved chiefly through better ground truth. The caveat to attach is that data expansion has a ceiling set by what experiments exist: RNA structures remain dominated by ribosomal and transfer RNA, so coverage can be improved but not made representative of RNA diversity, and the families still absent will continue to be the ones on which methods fail.

**Key points:** that training-data coverage rather than architectural expressiveness was limiting, since a large diverse paired sequence-structure dataset retrained SincFold unchanged and improved performance on previously unseen families; holding the architecture fixed excludes capacity as the explanation, and evaluating on unseen families excludes additional memorisation of old ones, so the models could already represent the mapping and were limited by supervision diversity; the diagnostic rule generalises, that out-of-distribution failure should prompt asking whether the training set spans the distribution before asking whether the network is deep enough, with the architectural response more fashionable but less often correct; the same pattern appears in TCR binding, where better data and negative sampling gave a nineteen per cent gain without architectural novelty, and in enhancer-gene prediction via better ground truth; the caveat is that expansion is capped by existing experiments, with structures still dominated by ribosomal and transfer RNA, so the absent families remain the failure cases.

</details>

**Q5.** What is the alignment circularity in evolutionary methods?

<details>
<summary>Show answer & key points</summary>

**Answer.** Evolutionary methods infer base pairs from covariation between columns of a multiple sequence alignment, on the reasoning that two positions which pair physically must change together across evolution, since a mutation disrupting the pair is tolerated only with a compensating mutation at its partner. This requires a correct alignment, and that is where the circularity arises: aligning homologous RNA sequences correctly is itself difficult, because RNA sequence diverges much faster than RNA structure, so homologous RNAs may share a fold while sharing little sequence identity. Aligning them by sequence similarity alone therefore misaligns them, and the standard remedy is to align with the structure taken into account, which means the alignment presupposes knowledge of the structure that the alignment is being used to infer. The problem compounds because homology detection, which precedes alignment, has the same difficulty: finding the homologues of a structured RNA requires searching on structure as well as sequence, and automated homology search with structural assessment is an active research problem rather than a solved preprocessing step. The practical consequences are threefold. Reported performance of evolutionary methods depends heavily on the quality of the alignments supplied, so a benchmark using curated family alignments from a structure-aware database is measuring something easier than the realistic task of starting from a single sequence. Performance degrades for RNAs with few detectable homologues, which includes many of the novel RNAs of interest. And the apparent success of an evolutionary method can partly reflect structural information that entered through the alignment rather than being inferred from covariation, which is an evaluation confound rather than merely a limitation.

**Key points:** evolutionary methods infer pairs from column covariation, since a mutation disrupting a pair is tolerated only with a compensating one at its partner, which requires a correct alignment; the circularity is that aligning homologous RNAs is hard because sequence diverges far faster than structure, so sequence-similarity alignment misaligns them and the remedy is structure-aware alignment, making the alignment presuppose the structure being inferred; homology detection beforehand has the same difficulty, needing structural search, and remains an active problem rather than solved preprocessing; consequences are that performance depends on supplied alignment quality so benchmarks using curated structure-aware family alignments measure an easier task than starting from one sequence, that performance degrades for RNAs with few detectable homologues including the novel ones of interest, and that apparent success can reflect structural information entering through the alignment rather than inferred covariation, which is an evaluation confound.

</details>

**Q6.** Why does conformational flexibility change what counts as a correct prediction?

<details>
<summary>Show answer & key points</summary>

**Answer.** Because a single structure is not always the right kind of answer. Most proteins adopt one native fold under physiological conditions, so predicting that fold is a well-posed task with a unique correct output. Many functional RNAs are different: riboswitches are the clearest case, since their biological function is to adopt one conformation in the absence of a ligand and another in its presence, and the switching is the mechanism rather than an imperfection. For such molecules, reporting a single predicted structure is wrong in principle, not merely inaccurate, because no single structure describes the molecule, and a method scored against one reference conformation will be penalised for correctly predicting the other. More generally, RNAs populate ensembles whose members have comparable free energies, so the minimum-free-energy structure may not be the dominant one in the cell, and folding kinetics can trap an RNA in a structure that is not the thermodynamic minimum, particularly for long RNAs that begin folding co-transcriptionally while still being synthesised. The implications for evaluation are that the target should sometimes be a distribution over structures rather than one structure, that base-pair probabilities are a more honest output than a single pairing, and that accuracy metrics computed against a single reference will systematically misjudge flexible molecules. This is why recent 3D work explicitly aims at generating conformers rather than a single model, using flexible secondary structure inputs to explore the ensemble, and it is a respect in which the RNA problem is genuinely harder than the protein one rather than merely less well resourced.

**Key points:** a single structure is not always the right kind of answer, since most proteins have one native fold making prediction well-posed with a unique output, whereas many functional RNAs such as riboswitches adopt one conformation without ligand and another with it, the switching being the mechanism; for these, one predicted structure is wrong in principle since none describes the molecule, and scoring against one reference penalises correct prediction of the other; more generally RNAs populate ensembles of comparable free energy so the minimum need not dominate in the cell, and kinetics can trap long RNAs folding co-transcriptionally in non-minimum structures; evaluation should therefore sometimes target a distribution, base-pair probabilities are more honest than a single pairing, and single-reference metrics systematically misjudge flexible molecules; hence explicit conformer generation in recent 3D work, and a respect in which RNA is genuinely harder rather than merely less resourced.

</details>

**Q7.** What would constitute real progress in this field?

<details>
<summary>Show answer & key points</summary>

**Answer.** Chiefly, performance on held-out families that exceeds the thermodynamic baseline by a margin that survives when the split is done properly, since that is the only claim the field has consistently failed to support. Concretely this means reporting accuracy under family-level or clan-level splitting as the headline number rather than as a supplementary robustness check, always alongside a thermodynamic baseline computed on the same sequences, since the baseline has no training distribution and therefore calibrates how much of a learned model's margin is memorisation. Several further things would count. Expanding the experimental structure set in breadth rather than depth, since the demonstrated gain from retraining an unchanged architecture on more diverse data suggests coverage is the binding constraint, and since the families currently absent are the ones on which methods fail. Solving, or substantially improving, structure-aware homology search and alignment, which would remove the circularity that limits the evolutionary family and would let RNA benefit from the covariation signal that transformed protein prediction. Treating the output as an ensemble where the molecule is an ensemble, reporting base-pair probabilities or conformer sets rather than one structure, and evaluating against ensemble references for flexible RNAs. Extending methods to pseudoknots, which the dynamic-programming formulation excludes and which are functionally important. And establishing a blind community assessment of sufficient scale, since blind evaluation was decisive in the protein field both for exposing overstatement and for driving genuine advance. The common thread is that most of these are matters of data and evaluation rather than architecture, which is itself the field's central lesson.

**Key points:** above all, beating the thermodynamic baseline on held-out families by a margin surviving proper splitting, reporting family- or clan-level splits as the headline with the baseline on the same sequences since it has no training distribution and calibrates how much margin is memorisation; expanding structural data in breadth rather than depth, given the demonstrated gain from retraining an unchanged architecture on more diverse data and given that absent families are the failure cases; improving structure-aware homology search and alignment to remove the circularity limiting evolutionary methods and unlock the covariation signal that transformed protein prediction; reporting ensembles, base-pair probabilities or conformer sets where the molecule is an ensemble, and evaluating against ensemble references; extending to pseudoknots excluded by the nesting assumption; establishing a large blind community assessment, decisive in proteins for exposing overstatement and driving progress; the thread is that these are data and evaluation matters rather than architecture, which is the field's lesson.

</details>

**Q8.** Compare the RNA secondary structure task to Hi-C contact prediction as modelling problems.

<details>
<summary>Show answer & key points</summary>

**Answer.** They are the same shape of problem and differ in the evidence available and the nature of the target. In both, the input is a one-dimensional chain, nucleotides within one RNA molecule in one case and genomic bins along a chromosome in the other, and the output is a matrix over pairs of positions stating which pairs are in contact, so both are naturally handled by a one-dimensional encoder feeding a two-dimensional output head, which is why the architectures resemble one another and resemble protein contact prediction. Both targets are sparse and both carry a strong distance structure, since nearby positions contact trivially, which means that in both fields a pooled correlation against the measured matrix is dominated by easy short-range contacts and distance-stratified evaluation is required, the point made for chromatin by the distance-stratified panel in C.Origami. The differences are instructive. RNA pairing is chemically specific and local in its rule, with A pairing to U and G to C, so a physical model with measured energies can be written down and solved exactly, which has no counterpart in chromatin, where no comparable physical theory of contact exists. Conversely, chromatin prediction has abundant measured input data, since accessibility and architectural protein binding can be supplied as features for the cell type of interest, whereas RNA structure prediction has only the sequence and, where obtainable, an alignment or chemical probing. The ground-truth situation also differs: Hi-C gives genome-wide matrices for many cell types, so data volume is not the constraint, while RNA has a few thousand structures, so it is. The shared failure is evaluation, with homology leakage in RNA and random-window leakage in chromatin both producing years of optimistic benchmarks.

**Key points:** the same shape, with a 1D chain input, nucleotides or genomic bins, and a matrix output over position pairs, handled by a 1D encoder and 2D head as in protein contact prediction; both targets are sparse with strong distance structure so pooled correlation is dominated by easy short-range contacts and distance stratification is required, as in C.Origami; differences are that RNA pairing is chemically specific and local so an exactly solvable physical model with measured energies exists, with no chromatin counterpart since no comparable theory of contact exists, while chromatin has abundant measured inputs such as accessibility and architectural protein binding for the cell type of interest whereas RNA has only sequence plus alignments or probing where obtainable; ground truth differs too, with genome-wide Hi-C for many cell types versus a few thousand RNA structures, so data is the constraint only in RNA; the shared failure is evaluation, homology leakage and random-window leakage both yielding years of optimistic benchmarks.

</details>

**Q9.** What is the general rule this literature establishes about data splitting?

<details>
<summary>Show answer & key points</summary>

**Answer.** That the split must be performed at the level of whatever the near-duplicates in the data share, not at the level of the individual example. The RNA case makes this concrete: structure databases are organised into families of homologous sequences sharing both sequence and structure, so the near-duplication unit is the family, and splitting by sequence leaves relatives of every test sequence in training, with the result that the test measures recall rather than prediction and reported accuracy is optimistic by a wide margin. The same error recurs across this site under different names. In regulatory genomics, neighbouring genomic windows share repeats, composition and often the same elements, so the duplication unit is the locus or the chromosome and splits are made by chromosome. In perturbation prediction, related perturbations and related cell lines are near-duplicates, so splits must hold out whole perturbations or whole cell lines rather than measurements. In drug response, the duplication unit is the cell line and the compound, which is why cell-blind and drug-blind cross-validation exist. In T cell receptor specificity, repositories are dominated by a handful of antigens, so splitting by receptor leaves the same epitopes on both sides and the model is scored on epitopes it has memorised. In clinical prediction, patients from the same centre or batch are the unit. The operational form of the rule is to ask what the most similar example to a given test example is, and then to ensure that whatever makes those two similar is not split across the boundary. A corollary is that any reported accuracy is uninterpretable without its splitting scheme, so the scheme belongs in the headline rather than the supplement.

**Key points:** split at the level of whatever near-duplicates share, not at the individual example; in RNA the unit is the homologous family, so sequence-level splitting leaves relatives of every test sequence in training and measures recall rather than prediction, inflating accuracy widely; the same error recurs as neighbouring windows sharing repeats, composition and elements in regulatory genomics, hence chromosome-level splits; as related perturbations and cell lines in perturbation prediction, hence holding out whole perturbations or lines; as cell line and compound in drug response, hence cell-blind and drug-blind cross-validation; as antigen dominance in TCR repositories, where receptor-level splitting leaves memorised epitopes on both sides; and as centre or batch in clinical prediction; operationally, ask what the most similar example to a test example is and keep whatever makes them similar on one side; the corollary is that accuracy is uninterpretable without its splitting scheme, which belongs in the headline not the supplement.

</details>
