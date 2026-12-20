# Changelog

[Book releases](https://github.com/aminmf/algorithm-concepts-book/releases) · [Errata](ERRATA.md) · [How this book was made](HISTORY.md)

## v0.9 · Public review edition (unreleased)

This draft of *Algorithm Concepts* is being prepared for public review. It has 729 pages, 33 chapters in five parts, four appendices, and 587 exercises.

**Help shape the first edition, v1.0.** Which explanation made you stop and reread a paragraph? Did you find a counterexample or a missing assumption? [Report an issue](https://github.com/aminmf/algorithm-concepts-book/issues/new) with the version, printed page, and section or exercise number. See the [contribution guide](CONTRIBUTING.md) for an example.

### Finding your way through the book

- Each chapter opens with learning outcomes and a level of **Core**, **Intermediate**, or **Advanced survey**. The survey chapters in Part V explain what they cover, what they leave out, and which ideas to take away.
- Reading paths support a first course, graduate study, interview preparation, and professional use. An asterisk marks optional extensions in Parts I–IV.
- The alphabetical *Index of Algorithms* links to all 94 numbered pseudocode blocks. Appendix D links 65 selected answers back to their exercises.

### Learning to design algorithms

- The one-page pseudocode introduction on p. 2 uses a running maximum to explain arrays and loops. A greatest common divisor example illustrates simultaneous assignment.
- Chapters 8–13 end with “When to reach for…” summaries. Recurring problems such as knapsack and scheduling let readers compare techniques on familiar ground.
- Questions invite readers to pause before seeing a solution. What must we remember to find a longest increasing subsequence (§10.6.1)? How can you check a set of shortest-path distances (§16.1)? Which problem should you reduce from (§22.5)?
- A database example explores how to choose a join order and where the cost model breaks down (§10.11.1). A proctor assignment illustrates how to use a residual path to repair a schedule (Example 17.20).
- The cover knot connects shortest paths (§7.3.3) with maximum cuts (Example 24.21).
- New exercises ask readers to disprove plausible greedy rules, recurrences, and reductions. *Using This Book in the Age of AI* explains how to practice hand traces, proofs, and counterexamples before consulting an assistant.

### Technical clarifications

- Clarified the difference between a midpoint probe and a comparison in binary search (§4.4.2) and the running-time assumptions for three-way quicksort (§8.3).
- Explained why the argument ruling out a fully polynomial-time approximation scheme needs both integer objective values for all feasible solutions and a suitable polynomial bound (§22.4.1). Clarified how the noise scale affects the smoothed analysis of the simplex method (§2.4.3).
- Specified the pivot rule, input order, and target ranks that make the quickselect example quadratic. Explained why the skip-list analysis follows a longer path than a successful search may need. Clarified the randomness assumptions in Exercise 13.38.
- Added a follow-up question to Table 2.5 showing how changing one request can reverse the comparison between two cache policies. Clarified in Appendix B when a `repeat–until` loop tests its condition.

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
