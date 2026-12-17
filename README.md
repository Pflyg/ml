# CompBio × ML Paper Notes

A fast, zero-build knowledge base for computational biology and machine learning papers. It is plain Markdown, rendered in the browser by [Docsify](https://docsify.js.org). There's no build step and no dependencies.

- 📖 **Live site:** <https://luisaellamueller.github.io/ml/>
- 💾 **Repository:** <https://github.com/luisaellamueller/ml>

Each paper page has three parts:

1. **Guide**: a walkthrough of the paper. Every section notes **what goes into the model and what comes out (with shapes)**, **how each number is computed**, and **the trade-offs behind each model choice and metric**.
2. **Cheat sheet**: one screen of formulas, numbers and "gotchas" for quick reference.
3. **Understanding questions**: questions that test whether you can actually explain the paper, each with a collapsible answer. Every answer is written as **complete, self-contained prose**, followed by a **Key points** line listing the specific claims it makes, so you can check your own explanation against it.

## What the questions cover

The questions are the ones a reviewer, collaborator or interviewer would ask:

- **Why this design?** Context vs. resolution, inductive biases, what was given up.
- **What exactly is computed?** Shapes, scores (for example log2 fold change), losses and metrics. Worked numbers are included.
- **Do the metrics measure what we care about?** When Pearson, AUROC or "relative improvement" mislead, and how benchmarks can be unfair.
- **What would you change?** Limitations, calibration and better evaluation.

Try to answer each question yourself first, then open **Show answer & key points** to compare.

## Start here

- **[All papers (searchable overview)](papers/index.md)**: 152 papers with their lecture links, keywords and every understanding question, 1,391 in total.
- **[Course notes: the 12 lecture weeks](course/index.md)**: a lecture-by-lecture spine — what each week covered, the classical methods the paper pages assume, and the course's own self-check questions answered (75 in total).
- **[Playbook + metrics glossary](playbook.md)**: the six questions worth asking of any method paper, an answer template, a reading workflow, a metrics glossary and a benchmark fairness checklist.
- **[Glossary: biology, assays, methods, metrics](glossary.md)**: 358 entries / ~773 searchable names across 22 sections — molecules, genome anatomy, regulation, chromatin, cells and signalling, assays, tracks, normalisation, variants, 3D genome, single cell, deconvolution, spatial, development, cancer and the clinic, survival, ML architectures, ML training and causality, evaluation pitfalls, metrics, datasets, abbreviations. Each entry gives its technical definition *and* a plain-words explanation. Terms defined there are underlined across the whole site and show their definition on hover.
- **Full reference pages:** [AlphaGenome](papers/alphagenome.md) and [TACTiCS](papers/tactics.md) (guide + cheat sheet + the full set of questions).

## Searching

- **Sidebar filter:** the box at the top of the sidebar narrows the alphabetical paper list as you type. It matches the paper name, that page's keywords, its **published title, authors and journal**, its lecture link and its TL;DR — so a page titled *MrVI* is also found by searching `Deep generative modeling of sample-level heterogeneity` or by its authors. It shows how many pages match, Enter opens the first hit, Esc clears it.
- **Across all papers:** the search box below it indexes every page, down to every heading level.
- **Within a page:** the **Find on page** bar at the top of each page highlights all matches. Enter / Shift+Enter jumps between them, and collapsed answers open automatically when they contain a hit. Esc clears the search.
- Each page starts with a **Keywords** line, so searching an acronym (e.g. `FOSCTTM`, `Moran`, `ZINB`) lands on the right paper.
- **In the glossary:** Find on page also *filters the table rows*, so typing `censoring` leaves only the rows that mention it.

## Glossary and hover definitions

`glossary.md` is the single source of terms. A plugin in `index.html` fetches it once, parses the term rows, and then:

- **underlines every defined term** on each paper page (at most twice per term per page) with a dotted green underline, showing the definition — maths rendered with KaTeX — in a hover card with a link into the glossary. Each term is an `<a>`, so **Ctrl/Cmd-click (or middle-click) opens its glossary entry in a new tab**; a plain click just opens the card;
- does the same **inside the glossary itself**, in the definition cells only, never linking a row to its own term, because the entries cross-reference each other constantly;
- skips headings, links, code, maths and already-tagged spans, so it never breaks existing markup.

**To add a term, add one row to `glossary.md` — nothing else.** The row format is:

```markdown
| **Term** (alias, second alias) | Technical definition. *Plain words:* the same thing without jargon. |
```

`**Term / Synonym**` registers both names; a parenthesised phrase becomes an alias; the four-column metrics table in §16 works too (its columns are joined with em dashes in the hover card). All-caps names of four characters or fewer are matched case-sensitively, so `ABC` does not fire on the word "abc" inside other text. The abbreviations paragraph in §18 is parsed as well, one term per `·`-separated chunk.

## Adding a new paper

1. Copy an existing file in `papers/` to `papers/<short-name>.md`.
2. Keep the same skeleton: `Guide → Cheat sheet → Self-test questions → Sources`.
3. Wrap every answer in:

   ```html
   <details>
   <summary>Show answer & key points</summary>

   ...answer in Markdown (leave the blank lines above and below)...

   </details>
   ```

4. Add one line to `_sidebar.md` under the matching lecture group, e.g.
   `  - [Paper name (Venue Year)](papers/<short-name>.md)`. Add one row to `papers/index.md`. The site search only indexes pages linked from the sidebar.
5. Commit. GitHub Pages redeploys in about a minute.

## Writing conventions

- Math: `$inline$` and `$$display$$` on their own lines. Inside Markdown tables, avoid writing a literal pipe character in formulas.
- Every number from a paper should be traceable to the paper or its official model card. Your own illustrative numbers should be labelled *"worked example"*.
- **Medium export:** Medium does not render LaTeX or `<details>`. Paste the Guide section, turn display equations into images or code blocks, and leave out the question blocks (or link back to this site).

## Deploying on GitHub Pages (one time)

1. Push `index.html`, `README.md`, `_sidebar.md`, `playbook.md`, `.nojekyll` and the `papers/` folder to the repo.
2. Go to **[Settings → Pages](https://github.com/luisaellamueller/ml/settings/pages) → Build and deployment → Deploy from a branch**, then choose `main` and `/ (root)`.
3. Open <https://luisaellamueller.github.io/ml/>. The first deploy takes a few minutes; later pushes go live in about a minute.

Deep links work too, so you can bookmark a single paper, e.g.
<https://luisaellamueller.github.io/ml/#/papers/mrvi> or <https://luisaellamueller.github.io/ml/#/papers/alphagenome>.

`.nojekyll` is required. Without it, GitHub's Jekyll step hides files that start with `_`, such as `_sidebar.md`.
