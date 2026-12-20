# How it began

My interest in algorithms dates back to my high school years in the late 1990s. Over the past two decades, I have taught algorithms and related courses to students at different educational levels, from high school to graduate school. The foundation of this book was developed through my teaching of Algorithm Concepts (CSCI 651), a graduate-level course I offered sixteen times over six years at New York Institute of Technology.

I began compiling the manuscript in 2019, initially bringing together my lecture slides, speaker notes, course materials, quizzes, and examinations. Over approximately seven years, the manuscript evolved alongside my teaching. Each term provided opportunities to refine explanations, introduce new examples, address recurring difficulties, and expand the coverage.

The availability of increasingly capable generative AI tools accelerated the later stages of development, helping me organize, expand, illustrate, and review the manuscript in preparation for its first public release. 

The sections below describe the sources, development process, use of AI, and quality checks in greater detail.

## From the classroom to the manuscript

I began with my lecture slides, speaker notes, course notes, quizzes, and exams. Over several years, I developed those materials into an early manuscript. The order of topics, most of the examples, and many of the exercises reflect how I taught the course.

I compared each part with standard algorithms textbooks and university lecture notes. Among the textbooks I consulted were *Introduction to Algorithms* by Cormen, Leiserson, Rivest, and Stein and *Algorithm Design* by Kleinberg and Tardos. I also drew on works by Dasgupta, Papadimitriou, and Vazirani, as well as Roughgarden, Skiena, and Erickson. I consulted lecture notes from ETH Zürich, Carnegie Mellon, Stanford, and Duke.

The comparison helped me decide where the manuscript needed a fuller treatment. I drew on the cited sources to extend the coverage beyond my original slides, including linear programming, parallel and distributed algorithms, machine learning, quantum algorithms, and game theory.

## How I used AI

I used AI tools to turn slides and notes into prose, help draft additional material from sources I selected, redraw figures as vector illustrations, and review successive drafts. Some illustrations were adapted from figures in other instructors’ teaching materials.

I used Claude, ChatGPT, and Gemini during drafting and revision, and also consulted NotebookLM and Copilot during review. I decided which topics to include and how to organize them, reviewed suggested changes, and chose which to incorporate. I take responsibility for the published text, figures, and any remaining errors.

## How I checked the book

I wrote the early draft in Google Docs and later moved to LaTeX in Overleaf. I tracked changes in source comments and kept written notes on revisions and open questions.

The manuscript went through more than 100 revision batches and 18 rounds of review. These included AI-assisted critiques, a separate pass over the mathematics, and my own proofreading of printed copies. I grouped comments by whether they identified an error, a missing assumption, an unclear explanation, or a possible addition.

Some small edits changed what a reader could learn from an example. In the binary search discussion, for instance, I distinguished a visit to the midpoint from the individual comparisons made there. That distinction matters when you try to reproduce the running-time argument by hand.

I also compiled the manuscript and checked for broken cross-references, missing citations, and layout problems. The [changelog](CHANGELOG.md) records the main stages of development.

## How you can help

For the public review edition, I especially welcome reports of a proof that skips a step, an algorithm that fails on a small input, or a term used before it is explained. Please also flag any missing or unclear source credit, including in figure captions.

[Open an issue](https://github.com/aminmf/algorithm-concepts-book/issues/new) with the version, printed page, and a short description. I will record confirmed corrections in the [errata](ERRATA.md) and credit contributors in the next edition.

*Amin Milani Fard*
