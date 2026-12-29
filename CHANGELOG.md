# Changelog

[Book website](https://aminmf.github.io/algorithm-concepts-book/) · [Book releases](https://github.com/aminmf/algorithm-concepts-book/releases) · [Errata](ERRATA.md) · [How this book was made](HISTORY.md)

## v0.9 · Public Review Draft (released)

### Translations update

- Published the Persian (Farsi) edition of version 0.9 on 28 Dec 2026.
- Added Persian PDF downloads and separate citation metadata.
- Assigned Zenodo DOI: 10.5281/zenodo.25737891.
- Updated the book website to support multiple language editions.

**Manuscript dated 21 December 2026.** This is the first version of *Algorithm Concepts* prepared for public review. It has 759 pages, 34 chapters in five parts, four appendices, and 594 exercises. The manuscript went through 117 numbered revision batches and 18 rounds of review.

**Help shape the first edition, v1.0.** Which explanation made you stop and reread a paragraph? Did you find a counterexample or a missing assumption? [Report an issue](https://github.com/aminmf/algorithm-concepts-book/issues/new) with the version, printed page, and section or exercise number. See the [contribution guide](CONTRIBUTING.md) for an example.

### Finding your way through the book

- Added a dedication and rewrote the preface to explain how the book grew out of the classroom and how readers can help improve it.
- Added reading paths for a first course, graduate study, interviews, professional use, and current research. An asterisk marks optional extensions in Parts I–IV.
- All 34 chapters open with learning outcomes and a level of **Core**, **Intermediate**, or **Advanced survey**. The survey chapters identify what to focus on and what they leave out. Chapter 34 closes with open problems and recent results.
- Gave the cover knot its own puzzle page before Part I. The three questions lead to shortest paths (§8.3.3) and maximum cuts (Example 25.21).
- The alphabetical *Index of Algorithms* links to all 95 numbered pseudocode blocks. Each of the 66 selected answers in Appendix D links back to its exercise, and each exercise links to its answer.
- Lightened the accent color, gave chapter level boxes a light purple background, and improved page breaks around headings, figures, and examples.

### Learning to design algorithms

- Added a one-page introduction to pseudocode on p. 2. A running maximum illustrates variables, array indices, and loops. A greatest common divisor example shows how simultaneous assignment works. Expanded explanations of terms and acronyms at first use.
- Chapters 9–14 close with “When to reach for…” summaries. Knapsack, subset sum, and scheduling recur across chapters so readers can compare approaches on familiar problems.
- Added questions before worked solutions. What must we remember to find a longest increasing subsequence (§11.6.1)? How can we check a set of shortest-path distances (§17.1)? How can a residual path repair a proctor assignment (Example 18.20)? Which problem should we reduce from (§23.5)?
- Added 30 exercises from course quizzes and exams, plus counterexample exercises on greedy rules, dynamic programming recurrences, minimum spanning trees, randomized algorithms, approximation, and reductions.
- Added *Using This Book in the Age of AI*, with guidance on attempting hand traces, proofs, and counterexamples independently before using an assistant.

### Organization and coverage

- Reorganized Chapter 3. The Towers of Hanoi now follows the first look at merge sort. Linear recursion (§3.2) and binary and multiple recursion (§3.3) have separate sections. The discussion of recursion pitfalls follows the Fibonacci example (§3.3.2).
- Moved searching and sorting to Chapter 4. Chapter 5 introduces trees before graphs. Chapter 6, *Trees, Priority Queues, and Heaps*, presents the priority queue interface and compares four implementations before developing binary heaps.
- Gave *Maps, Sets, and Hash Tables* its own chapter (Chapter 7). A table compares lists, sorted arrays, balanced search trees, and hash tables for lookups, updates, and ordered queries. Added direct addressing, tree-based buckets, insertion order, a least-recently-used (LRU) cache with pseudocode and a trace, an optional section on weak-key and concurrent tables, and seven exercises.
- Expanded divide and conquer with quickselect and round-robin scheduling. Added a database join-order example and the limitations of its cost model (§11.11.1). Renamed Chapter 12 *Backtracking* and added Hamiltonian cycle search. Expanded the applications of branch and bound in Chapter 13. Randomized algorithms now close Part II.
- Retitled Chapter 15 *Graph Ordering, Connectivity, and Coloring*. Topological sorting now precedes reachability and strongly connected components. Linear programming follows network flows in Chapters 18–19. Part IV now includes separate chapters on integer programming and randomization for hard problems.

### Worked examples and figures

- Traced the same requests through two cache policies in Table 2.5. A follow-up question asks how changing one request can reverse the result. Added a decision tree for troubleshooting a computer in Chapter 6.
- Used matching colors for repeated calls in the two trees for `Fib(5)` (§§3.3.2 and 11.1) and aligned the Fibonacci base cases. The edit-distance and longest-common-subsequence tables now show full grids. Each caption explains one cell in terms of prefixes and identifies the final answer.
- Placed a map of Australia beside its constraint graph. Example 12.4 traces the search on partially colored maps, shows a dead end, and gives the final coloring on the graph. Cryptarithmetic follows the map-coloring examples.
- Replaced the small Sudoku example with a 9×9 puzzle and its solution (§12.5.1). For four empty cells the pruned search tree shows 12 individual digit placements and two completed boxes. Without constraints there are 6,561 possible fillings. A question asks why one of the two completed boxes fails.
- Used the same 0/1 knapsack instance in §12.7 and Example 13.1. Backtracking with a capacity check generates 29 of 31 nodes. Branch and bound generates 9. Table 13.1 explains how both methods can optimize and what each prunes.
- Added a seven-course prerequisite graph (Figure 8.3) and an 11-task house-building example (Figure 15.1). The latter illustrates tie-breaking in Kahn’s algorithm and a seven-round parallel schedule.
- Illustrated subgraphs, spanning subgraphs, and spanning trees together in Figure 16.1. Figure 25.1 shows the chosen matching and the returned vertex cover for both runs of the 2-approximation in Example 25.1.

### Technical clarifications

- Extended the Towers of Hanoi lower-bound proof to every legal solution. Distinguished midpoint probes from individual comparisons in binary search (§4.2.2) and explained the probe lower bound (§4.4.6).
- Clarified the order of keys in a binary search tree, the partial order on positions in a complete binary heap, and how bottom-up heap construction works. Revised the definitions of rooted trees and cycles.
- Explained how to preserve key uniqueness after a deletion in open addressing, distinguished expected lookup costs from amortized update costs, and restored the explanation of long collision chains and the answer to Exercise 7.2(d).
- Stated the assumptions for three-way quicksort (§9.3) and the pivot rule, input order, and target ranks behind the quadratic quickselect example (§9.4.2). Corrected the count of nonempty contiguous subarrays to $n(n+1)/2$.
- Distinguished a successful skip-list search from the longer path used in the analysis (§14.6.1). Clarified the probe rule in Example 14.26 and the randomness assumptions in Exercise 14.38.
- Distinguished the optimal value from the possibly many solutions that attain it, including edit sequences, longest common subsequences, shortest paths, and minimum spanning trees.
- Clarified how noise affects the smoothed analysis of the simplex method (§2.4.3) and why the argument ruling out a fully polynomial-time approximation scheme requires integer objective values for all feasible solutions and a suitable polynomial bound (§23.4.1).
- Clarified in Appendix B that a `repeat–until` loop tests its condition after the body runs.

### Attribution, references, and citation

- Expanded credit for earlier and independent discoveries, including Jarník alongside Prim and Dijkstra, Serdyukov alongside Christofides, Bellman alongside Held and Karp, Roy alongside Floyd and Warshall, Levin alongside Cook, Sharir alongside Kosaraju, and Clarke and Groves alongside Vickrey.
- Distinguished David S. Johnson’s deterministic MAX-SAT method from random sampling for MAX-3SAT. Separate index entries distinguish his work from Donald B. Johnson’s shortest-path algorithm.
- Added original sources for heapsort, edit distance, universal hashing, and AlphaDev. Added citations for recent matrix multiplication preprints and put references closer to the results they support.
- Expanded Appendix C and moved web addresses from the main text, *Further Reading*, and Appendix C to the bibliography. The final draft has 616 cited references.
- Added a suggested citation and the Zenodo DOI `10.5281/zenodo.25502465` to the copyright page. Feedback now goes through the GitHub issue tracker or the contact links on the book website.

## Pre-release history

These dates refer to selected working manuscripts. Public distribution begins with v0.9.

| Draft | Milestone |
| --- | --- |
| v0.3 · 20 December 2026 | Reorganized Chapter 2 and added the pseudocode primer, new figures, and 30 exercises from course quizzes and exams. Expanded the coverage of quickselect, round-robin scheduling, Hamiltonian cycles, and branch and bound. |
| v0.2 · 18 December 2026 | Expanded to 33 chapters. Moved searching and sorting to Chapter 4, closed Part II with randomized algorithms, and placed linear programming after network flows. Added chapters on integer programming and randomization for hard problems. Adopted [CC BY-SA 4.0](LICENSE). |
| v0.1 · 16 December 2026 | Organized 31 chapters into five parts, with recursion and graph traversal in Part I and domain-specific algorithms in Part III. Established common conventions for pseudocode and figures. |
| First complete draft · 15 December 2026 | Brought the earlier course manuscript and additional chapters together with the front matter, appendices, reading paths, and prerequisite map. |
| Early manuscript and classroom development · 2019–2026 | Developed the manuscript over seven years from lecture slides, speaker notes, course notes, quizzes, and exams. Students’ questions and feedback across 16 offerings of CSCI 651 at New York Institute of Technology helped shape the explanations, worked examples, and exercises. |

For the origins of the material, the role of AI tools, and the review process, see [How this book was made](HISTORY.md).

<details>
<summary>Detailed manuscript history and page counts, 2019–2026</summary>

Chapter numbers in these notes refer to the 21 December manuscript. Page counts describe working drafts.

#### Final organization, teaching examples, and release checks · 21 December 2026

*7 batches · 736 → 759 pages*

- Reordered Part I, expanded the material on maps and hash tables into Chapter 7, and renumbered the chapters that follow. Reviewed open addressing, expected and amortized costs, cycle and tree definitions, search-tree and heap order, and the LRU example and index entry.
- Revised the dedication, preface, general reading list, and accent color. Grouped sources in the preface, introduced notation before use, placed two Chapter 4 comparisons together, and introduced the LP bound where it is first needed in §24.1.
- Refined the accounts of the elementary sorts, randomized search, the direction of the convex hull reduction, and LP relaxations. Added an opening question to Example 14.27 and adjusted page breaks.
- Checked the direction of the gradient-boosting update and the cost of mini-batch stochastic gradient descent. Cited Håstad’s threshold at the point of use, separated the two Johnsons, and added four original sources. The bibliography reached 497 entries during this review.
- Updated the copyright page and feedback instructions, removed the public email address, and moved online resources to the bibliography. Reordered Chapters 3 and 15 and revised figures in Chapters 8, 11, 12, 15, and 16. Reviewed the distinction between an optimum value and a solution.
- In Batch 117, added two matrix multiplication preprints, checked web references and author credits, restored missing hash-table material, and revised explanations in Chapters 3, 4, 11, 12, and 15–17. Added the two vertex-cover outcomes in Figure 25.1.

#### Attribution review · 21 December 2026

*1 batch · 733 → 736 pages*

- Addressed 19 attribution comments. Added original papers for named results and linked prose citations in *Further Reading* to the bibliography.

#### Release preparation and author revisions · 20 December 2026

*6 batches · 729 → 733 pages*

- Set the version to v0.9, Public Review Draft, and added the author’s account of the book’s origins.
- Reviewed four annotated copies. Restored four sentences, repaired a cross-reference, defined total variation distance, distinguished the 2026 matrix multiplication preprints, and strengthened the reachability argument using repeated random walks.
- Renamed the backtracking chapter, replaced the Sudoku example, and introduced the shared knapsack instance for comparing two search techniques.

#### Teaching review and textbook comparisons · 20 December 2026

*2 batches · 718 → 729 pages*

- Added chapter levels and learning outcomes, summaries of when to use each technique, limitations of the database join-order model, and counterexample exercises.
- A comparison with Jeff Erickson’s *Algorithms* prompted the “before reading on” questions and the alphabetical *Index of Algorithms*.

#### Course materials and annotated proofs · 20 December 2026

*9 batches · 707 → 718 pages*

- Worked through the author’s checklist. Added three introductory examples, the pseudocode primer, figures based on course slides, additional topics, and 30 exercises from quizzes and exams. Reorganized Chapter 2.
- Reviewed three annotated copies for accuracy, first use of terms, and layout.

#### Review rounds and restructuring · 16–18 December 2026

*40 batches · 647 → 707 pages*

- Reviewed comments from GPT, Gemini, and Copilot alongside a separate mathematics review. Distinguished errors and missing assumptions from requests for clearer explanations and optional additions.
- Expanded the manuscript to 33 chapters in five parts at this stage and adopted CC BY-SA 4.0. Added the title page, the author’s guidance on AI use, and topics suggested by readers.

#### Reorganization and house style · 16 December 2026

*11 batches · 617 → 647 pages*

- Moved recursion and graph traversal into Part I and created Part III, *Domain-Specific Algorithms*.
- Established a common sequence from problem and idea through pseudocode, example, correctness, and cost. Standardized pseudocode and figure colors, expanded short sections and exercise sets, and proofread the manuscript.

#### Checking against the literature · 15–16 December 2026

*About 30 batches · 479 → 617 pages*

- Compared the material with the author’s early Word draft, textbooks by Cormen and coauthors, Kleinberg and Tardos, Dasgupta and coauthors, Roughgarden, Skiena, and Erickson, and course notes from ETH Zürich, Carnegie Mellon, Stanford, and Duke.
- Filled gaps with new explanations and examples and cited the relevant sources.

#### First complete draft · 15 December 2026

*221 pages for Part I → 479 pages for the complete draft*

- Consolidated Chapters 1–19 from the author’s LaTeX manuscript, lecture slides, speaker notes, and course notes. Wrote chapters on linear programming, parallel and distributed algorithms, large-scale computation, machine learning, quantum algorithms, and game theory.
- Completed the front matter, appendices, reading paths, and prerequisite map. Redrew figures where the lecture slides had used images from other sources.

#### Compiling the manuscript · 2019–2026

- Began in 2019 with lecture slides and notes for the graduate course *Algorithm Concepts* (CSCI 651) at New York Institute of Technology. The author taught the course 16 times over six years.
- Students’ questions and feedback guided revisions after each offering. The early Word manuscript grew into LaTeX chapters, and course quizzes and exams supplied exercises.

</details>

## Reuse

The book is available under [Creative Commons Attribution-ShareAlike 4.0 International](LICENSE).
