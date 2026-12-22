# Algorithm Concepts

**From Basics to Advanced Made Simple**  
An open textbook by [Amin Milani Fard](https://aminmf.github.io/) · v0.9 · Public Review Draft · 20 December 2026

📘 **[Download the Latest Edition of the Book](https://github.com/aminmf/algorithm-concepts-book/releases/latest/download/algorithm-concepts.pdf)**

**[Book website](https://aminmf.github.io/algorithm-concepts-book/)** · [Book releases](https://github.com/aminmf/algorithm-concepts-book/releases) · [Errata](ERRATA.md) · [Changelog](CHANGELOG.md) · [History](HISTORY.md) · [Report an issue](https://github.com/aminmf/algorithm-concepts-book/issues/new) · [Cite the book](#cite-the-book)


## About the book


<a href="assets/cover.png"><img align="right" width="235" src="assets/cover.png" alt="The cover knot forms a cycle of five dots. One red edge joins the two red dots. The other four edges are navy."></a>

*Algorithm Concepts* is a free and openly licensed textbook that introduces algorithms from the fundamentals to advanced and emerging topics, emphasizing intuition, worked examples, visual explanations, and mathematical reasoning.

The book grew out of more than two decades of teaching algorithms and related subjects, including sixteen offerings of the graduate-level *Algorithm Concepts* course (CSCI 651) at New York Institute of Technology. I began developing the manuscript in 2019 and refined it over approximately seven years through classroom experience, student feedback, and successive revisions.

Learn more about [how this book was made](HISTORY.md), including its origins, development, and the role of AI.

The book starts with instructions you can follow by hand and builds toward proofs, performance analysis, and open problems. Its 33 chapters include 587 exercises, with answers to 65 selected exercises in Appendix D.

## Try the puzzle on the cover

Ignore the two straight tails. Each dot is a vertex. Follow the strand from one dot to the next to trace an edge. At a crossing without a dot, stay on the same strand.

1. What is the shortest path between the two red dots if every edge costs one?
2. Can you split the dots into two groups so that each navy edge connects different groups?
3. What happens if the red edge must also connect different groups?

See §7.3.3 for shortest paths and Example 24.21 on p. 521 for the maximum cut.

<br clear="right">

## Where to start

Check [Releases](https://github.com/aminmf/algorithm-concepts-book/releases) for available PDFs. Open a release and look under **Assets**. To hear about new versions, select **Watch → Custom → Releases** on GitHub.

| If you are… | Start here |
| --- | --- |
| New to programming | Work through **How to read pseudocode** on p. 2 with a pencil. Appendix A covers the math and Appendix B explains the notation. |
| Taking a first course | Read Chapters 1–12, selections from Chapter 13, then Chapters 14–16 and 22. Save sections marked with an asterisk (\*) for a second pass. |
| Taking a graduate course | Review Chapters 2, 3, and 10. Study randomization, flows, and linear programming in Chapters 13, 17, and 18. Review branch and bound in Chapter 12 before tackling Part IV. |
| Working with data streams | For “Have I seen this key?” see §13.7.3. For “How often?” see §26.6.3. For “How many distinct keys?” see §26.6.4. |

**Teaching a class?** Use two versions of knapsack to compare four approaches. If you can take part of an item, a greedy rule solves the knapsack problem (§9.2). What fails when each item must be taken whole or left behind? Compare dynamic programming (§10.8), branch and bound (§12.3), and approximation (§24.7).

<details>
<summary><strong>Browse all 33 chapters and four appendices by printed page number in v0.9</strong></summary>

| **Part I · Foundations** | **Page** |
| :--- | ---: |
| 1. Introduction to Algorithms | 3 |
| 2. Mathematical Background and Complexity Analysis | 19 |
| 3. Recursion and Recurrences | 50 |
| 4. Searching and Sorting | 75 |
| 5. Basic Data Structures | 95 |
| 6. Trees, Heaps, and Priority Queues | 132 |
| 7. Graphs and Graph Traversal | 171 |

| **Part II · Algorithm Design Techniques** | **Page** |
| :--- | ---: |
| 8. Divide and Conquer | 188 |
| 9. Greedy Algorithms | 219 |
| 10. Dynamic Programming | 238 |
| 11. Combinatorial Search and Backtracking | 272 |
| 12. Branch and Bound | 294 |
| 13. Randomized Algorithms | 308 |

| **Part III · Domain-Specific Algorithms** | **Page** |
| :--- | ---: |
| 14. Graph Connectivity, Ordering, and Coloring | 349 |
| 15. Minimum Spanning Trees | 361 |
| 16. Shortest Paths | 375 |
| 17. Network Flows | 393 |
| 18. Linear Programming | 413 |
| 19. String Algorithms | 426 |
| 20. Number-Theoretic and Numerical Algorithms | 440 |
| 21. Geometric Algorithms | 454 |

| **Part IV · Coping with Computational Hardness** | **Page** |
| :--- | ---: |
| 22. NP-Completeness | 467 |
| 23. Integer Programming and LP Relaxations | 496 |
| 24. Approximation Algorithms and Heuristics | 502 |
| 25. Randomization and Hard Problems | 531 |

| **Part V · Advanced and Emerging Topics** | **Page** |
| :--- | ---: |
| 26. Online and Streaming Algorithms | 544 |
| 27. Parallel Algorithms | 560 |
| 28. Distributed Algorithms | 580 |
| 29. Algorithms for Large-Scale Graphs and Data | 593 |
| 30. Algorithms in Machine Learning and AI | 610 |
| 31. Quantum Algorithms | 631 |
| 32. Algorithmic Game Theory | 640 |
| 33. Open Problems and Future Trends | 654 |

| **Appendices** | **Page** |
| :--- | ---: |
| A. Mathematical Reference | 660 |
| B. Pseudocode Conventions | 667 |
| C. Further Resources | 669 |
| D. Answers to Selected Exercises | 671 |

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
