# Errata for *Algorithm Concepts*

Match the version and date on your cover to the heading below. Page numbers refer to the printed pages. If your copy already includes a clarification, you can skip that entry.

## Version 0.9 · Public Review Draft · 20 December 2026

The four entries below describe the earlier working manuscript. In v0.9, see p. 45 for smoothed analysis, pp. 81 and 88 for midpoint probes, p. 198 for three-way quicksort, and pp. 477 and 503 for the approximation argument.

If you find an issue in the public review draft, [report it here](https://github.com/aminmf/algorithm-concepts-book/issues/new). Please include the version and the printed page number.

## Version 0.3 · Working manuscript · 20 December 2026

### Page 44 · §2.4.3 · Smoothed analysis of the simplex method

The preview describes a polynomial bound in the input length alone. The bound also depends on the perturbation size.

**Clarification.** Under Gaussian perturbations, for the particular pivot rule referenced in §18.2, the expected number of pivots is polynomial in the problem dimensions and in $1/\sigma$, where $\sigma$ is the noise scale. As the noise gets smaller, the bound can grow. See p. 413.

### Pages 81 and 88 · Algorithm 4.3 and the binary search lower bound

**Count midpoint probes in the halving argument.** A probe examines one array entry. Algorithm 4.3 may test both equality and order at that entry. A failed equality test alone does not tell us which half to discard.

For example, searching for 7 in `[2, 5, 8]` takes one probe at 5 and one at 8. The pseudocode performs two tests at each of those positions.

In comparison-based search on a sorted array of distinct keys, a probe can identify one key and leave two smaller search problems. A search tree with at most $h$ probes on any path can therefore identify at most $2^h-1$ keys. To find any of $n$ keys, the worst case requires at least $\lceil\log_2(n+1)\rceil$ probes. Binary search attains this bound.

### Page 199 · §§8.3.3–8.3.4 · Quicksort with repeated keys

**Median pivot.** A true median balances the two recursive calls for distinct keys. With duplicates, a three-way partition groups all keys equal to the pivot and recurses only on the two outer groups. Each outer group then contains at most half of the input.

**Three-way partitioning.** When each recursive call chooses a pivot uniformly at random from its subarray, the expected running time is $O(n(1+H))$, where $H$ is the entropy of the empirical key frequencies. The linear term matters. If every key is equal, $H=0$, yet the first partition still scans the entire array.

### Pages 470 and 494 · When an approximation scheme gives an exact answer

Assume $P \ne NP$. To rule out a fully polynomial-time approximation scheme (FPTAS) using the argument in §22.4.1 and the introduction to Chapter 24, check two conditions on the restricted instances that remain NP-hard.

1. Every feasible objective value is an integer. Knowing only that the optimum is an integer leaves open the possibility of a feasible value such as 10.25 when the optimum is 10.
2. There is a positive upper bound $B$ with $0 < \mathrm{OPT} \le B$. We must be able to compute $B$ efficiently, and its value must be polynomially bounded in the input length on these instances.

With $\varepsilon=1/(2B)$, the approximation error is at most $\varepsilon\,\mathrm{OPT} \le 1/2$. Integrality forces an exact answer. The bound on $B$ ensures that $1/\varepsilon=2B$ is polynomial, so the scheme would solve those hard instances in polynomial time. In bin packing, every feasible packing uses a whole number of bins and $B=n$ suffices for $n$ items that each fit in one bin.

## Report another issue

[Open an issue](https://github.com/aminmf/algorithm-concepts-book/issues/new) with the version, date, printed page, and a short explanation. The [contribution guide](CONTRIBUTING.md) includes an example. See the [changelog](CHANGELOG.md) for changes between manuscripts.
