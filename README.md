# Algorithm Concepts

**From Basics to Advanced Made Simple**  
An open textbook by [Amin Milani Fard](https://aminmf.github.io/) · v0.9 · Public Review Draft · 21 December 2026

<!-- 
**[Download the Latest Edition of the Book](https://github.com/aminmf/algorithm-concepts-book/releases/latest/download/algorithm-concepts.pdf)**
 -->
**[Book website](https://aminmf.github.io/algorithm-concepts-book/)** · [Book releases](https://github.com/aminmf/algorithm-concepts-book/releases) · [Errata](ERRATA.md) · [Changelog](CHANGELOG.md) · [History](HISTORY.md) · [Report an issue](https://github.com/aminmf/algorithm-concepts-book/issues/new) · [Cite the book](#cite-the-book)

## 📘 Download the book

The book is freely available in the following languages:

- **English:** [Download PDF](https://github.com/aminmf/algorithm-concepts-book/releases/download/v0.9/algorithm-concepts.pdf) · [Zenodo](https://doi.org/10.5281/zenodo.25502465)
- **Persian (فارسی):** [دریافت کتاب](https://github.com/aminmf/algorithm-concepts-book/releases/download/v0.9/algorithm-concepts-fa.pdf) · [Zenodo](https://doi.org/10.5281/zenodo.25737891)

<!--See the [book website](https://aminmf.github.io/algorithm-concepts-book/)
for additional language editions as they become available.-->

## About the book


<a href="assets/cover.png"><img align="right" width="235" src="assets/cover.png" alt="The cover knot forms a cycle of five dots. One red edge joins the two red dots. The other four edges are navy."></a>

*Algorithm Concepts* is a free and openly licensed textbook that introduces algorithms from the fundamentals to advanced and emerging topics, emphasizing intuition, worked examples, visual explanations, and mathematical reasoning.

The book grew out of more than two decades of teaching algorithms and related subjects, including sixteen offerings of the graduate-level *Algorithm Concepts* course (CSCI 651) at New York Institute of Technology. I began developing the manuscript in 2019 and refined it over approximately seven years through classroom experience, student feedback, and successive revisions.

Learn more about [how this book was made](HISTORY.md), including its origins, development, and the role of AI.

The book starts with instructions you can follow by hand and builds toward proofs, performance analysis, and open problems. Its 34 chapters include 594 exercises, with answers to 66 selected exercises in Appendix D.

## Try the puzzle on the cover

Ignore the two straight tails. Each dot is a vertex. Follow the strand from one dot to the next to trace an edge. At a crossing without a dot, stay on the same strand.

1. What is the shortest path between the two red dots if every edge costs one?
2. Can you split the dots into two groups so that each navy edge connects different groups?
3. What happens if the red edge must also connect different groups?

See §8.3.3 for shortest paths and Example 25.21 on p. 540 for the maximum cut.

<br clear="right">

## Where to start

Check [Releases](https://github.com/aminmf/algorithm-concepts-book/releases) for available PDFs. Open a release and look under **Assets**. To hear about new versions, select **Watch → Custom → Releases** on GitHub.

| If you are… | Start here |
| --- | --- |
| New to programming | Work through **How to read pseudocode** on p. 2 with a pencil. Appendix A covers the math and Appendix B explains the notation. |
| Taking a first course | Read Chapters 1–13, selections from Chapter 14, then Chapters 15–17 and 23. Save sections marked with an asterisk (\*) for a second pass. |
| Taking a graduate course | Review Chapters 2, 3, and 11. Study randomization, flows, and linear programming in Chapters 14, 18, and 19. Review branch and bound in Chapter 13 before tackling Part IV. |
| Working with data streams | For “Have I seen this key?” see §14.7.3. For “How often?” see §27.6.3. For “How many distinct keys?” see §27.6.4. |

**Teaching a class?** Use two versions of knapsack to compare four approaches. If you can take part of an item, a greedy rule solves the knapsack problem (§10.2). What fails when each item must be taken whole or left behind? Compare dynamic programming (§11.8), branch and bound (§13.3), and approximation (§25.7).

<details>
<summary><strong>Browse all 34 chapters and four appendices by printed page number in v0.9</strong></summary>

| **Part I · Foundations** | **Page** |
| :--- | ---: |
| 1. Introduction to Algorithms | 3 |
| 2. Mathematical Background and Complexity Analysis | 19 |
| 3. Recursion and Recurrences | 50 |
| 4. Searching and Sorting | 76 |
| 5. Basic Data Structures | 97 |
| 6. Trees, Priority Queues, and Heaps | 128 |
| 7. Maps, Sets, and Hash Tables | 168 |
| 8. Graphs and Graph Traversal | 183 |

| **Part II · Algorithm Design Techniques** | **Page** |
| :--- | ---: |
| 9. Divide and Conquer | 200 |
| 10. Greedy Algorithms | 231 |
| 11. Dynamic Programming | 250 |
| 12. Backtracking | 286 |
| 13. Branch and Bound | 311 |
| 14. Randomized Algorithms | 326 |

| **Part III · Domain-Specific Algorithms** | **Page** |
| :--- | ---: |
| 15. Graph Ordering, Connectivity, and Coloring | 367 |
| 16. Minimum Spanning Trees | 380 |
| 17. Shortest Paths | 394 |
| 18. Network Flows | 413 |
| 19. Linear Programming | 432 |
| 20. String Algorithms | 445 |
| 21. Number-Theoretic and Numerical Algorithms | 459 |
| 22. Geometric Algorithms | 473 |

| **Part IV · Coping with Computational Hardness** | **Page** |
| :--- | ---: |
| 23. NP-Completeness | 486 |
| 24. Integer Programming and LP Relaxations | 515 |
| 25. Approximation Algorithms and Heuristics | 521 |
| 26. Randomization and Hard Problems | 550 |

| **Part V · Advanced and Emerging Topics** | **Page** |
| :--- | ---: |
| 27. Online and Streaming Algorithms | 564 |
| 28. Parallel Algorithms | 580 |
| 29. Distributed Algorithms | 600 |
| 30. Algorithms for Large-Scale Graphs and Data | 613 |
| 31. Algorithms in Machine Learning and AI | 630 |
| 32. Quantum Algorithms | 651 |
| 33. Algorithmic Game Theory | 660 |
| 34. Open Problems and Future Trends | 674 |

| **Appendices** | **Page** |
| :--- | ---: |
| A. Mathematical Reference | 680 |
| B. Pseudocode Conventions | 687 |
| C. Further Resources | 689 |
| D. Answers to Selected Exercises | 691 |

</details>

## Cite the book

Please cite the version you used. For a particular result, include its chapter and section or its theorem, algorithm, or exercise number.

> Milani Fard, A. (2026). *Algorithm Concepts: From Basics to Advanced Made Simple* (Version 0.9, Public review draft). [https://doi.org/10.5281/zenodo.25502465](https://doi.org/10.5281/zenodo.25502465)

<details>
<summary>BibTeX</summary>

```bibtex
@book{MilaniFard2026AlgorithmConcepts,
  author    = {Milani Fard, Amin},
  title     = {Algorithm Concepts: From Basics to Advanced Made Simple},
  year      = {2026},
  edition   = {Version 0.9, Public Review Draft},
  publisher = {Zenodo},
  doi       = {10.5281/zenodo.25502465},
  url       = {https://doi.org/10.5281/zenodo.25502465}
}
```

</details>

The [citation metadata](CITATION.cff) identifies the book as the preferred citation for this repository.

## Help improve the book

Found a counterexample, a missing definition, or a diagram that is hard to follow? Check the [errata](ERRATA.md) or [open an issue](https://github.com/aminmf/algorithm-concepts-book/issues/new). A page number and a note about where you got stuck are enough to start. The [contribution guide](CONTRIBUTING.md) includes a sample report.

## License

Copyright © 2026 Amin Milani Fard. Unless otherwise indicated, the book and its accompanying educational materials are licensed under [Creative Commons Attribution-ShareAlike 4.0 International](https://creativecommons.org/licenses/by-sa/4.0/) (CC BY-SA 4.0).

You may share and adapt the material, including for commercial use. Give appropriate credit, link to the license, and indicate any changes. If you share an adaptation, use CC BY-SA 4.0 or a compatible license permitted by its ShareAlike terms. See the [full license](LICENSE).
