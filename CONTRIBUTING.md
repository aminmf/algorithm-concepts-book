# Contributing to *Algorithm Concepts*

If a proof skipped a step you needed, please tell me where. If an algorithm failed on a small input, I would like to see that input. You are welcome to report a problem even if you are unsure how to fix it.

## Report a problem

1. Check the [errata](ERRATA.md) and [existing issues](https://github.com/aminmf/algorithm-concepts-book/issues). If someone has reported the same problem, add any new details there.
2. [Open an issue](https://github.com/aminmf/algorithm-concepts-book/issues/new) with a short, specific title. Include the book version and date from the cover, the printed page number, and a section or item number. Those numbers help locate the passage when the pagination changes.
3. Describe what you read and what you expected. For a typo, the original and corrected words are enough.

Copy any lines that help you write your report.

```text
Book version and date:
Printed page and section:
Algorithm, theorem, figure, example, or exercise number:
What seems wrong or unclear:
Small example or counterexample, if useful:
Suggested wording or reference, if available:
```

### Example of a clarification request

This example comes from a working manuscript. Version 0.9 clarifies the distinction on pp. 81 and 88.

> **Chapter 4, Algorithm 4.3 — What counts as a comparison?**
>
> In version 0.3 (20 December 2026), p. 81, I searched for 7 in [2, 5, 8]. At the first midpoint, I tested whether 7 equals 5 and then whether 7 is less than 5. I counted two tests before discarding half the range. Does the running-time argument count those tests separately or count one visit to the midpoint?

## Suggest an improvement

- **Explanations and proofs.** Identify the first unfamiliar symbol, missing assumption, or inference you could not justify.
- **Figures and accessibility.** Say which labels, colors, or reading order caused trouble. For a PDF display problem, include the viewer and device you used.
- **Classroom use.** Describe a question students asked or an example that helped. Leave out student names, grades, and identifiable work.
- **New material.** Explain what the addition would help a reader do, where it would fit, and whether a short example or exercise could teach it. A reference to the original result is especially helpful.

Some exercises are used for assessment. If you spot a problem with one, please describe the ambiguity or give a small counterexample without posting a complete solution.

## Propose an edit

For a change to the book PDF, an issue with the proposed wording is sufficient. For editable files in this repository, you can also submit a focused pull request. Explain the change, link any relevant issue, and check the affected links or examples.

Please submit original material or material you have permission to share under the book’s [CC BY-SA 4.0 license](LICENSE). Credit sources and identify any adaptations. For a figure or passage from another work, a link to the source is useful even when you cannot reproduce it here.

Thank you for helping the next reader.
