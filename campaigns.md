# Campaigns

## Research notes for 1 January 2027

Two questions connect the latest results. When the first derivative vanishes, can a graph tell us which derivative to try next? When a variance bound holds for every score, what does it tell us about two distinct edges?

- [How many derivatives before the sign appears?](order.md) Find the exact order by grouping vertices. [Check a six-vertex example](examples.md).
- [What would a counterexample look like?](cuts.md) A rank-one cut in a smallest failure needs at least three contacts on each side and at least four on one.
- [From random components to electrical currents](components.md) A one-edge graph explains the sharp factor two. A triangle shows how cycle periods control fluctuations in energy.

[Browse 21 claims and 14 exclusions](records.md) · [Review status](records.md#january-research-records)

These project notes describe work in progress. The two earlier preprints and their formalizations are listed under [Papers](papers.md).

## The December preprints

Two preprints from 14 December 2026 approach the same question from different directions. One changes what we observe in the forest. The other changes how likely a large forest is.

[Three vertices](#three-vertices) · [One scale](#one-scale) · [What remains open](#what-remains-open)

## Three vertices

**14 December 2026 · Connectivity**

Mark three vertices *a*, *b* and *c*. There are just five possibilities for the way a forest partitions them. The vertices can all be separate, exactly two can be together in any of three ways, or all three can be together.

Write *D* for the total weight of the first case, *X*, *Y*, *Z* for the three ways to join exactly two, and *T* for the last case. The first paper establishes

> DT ≥ XY + XZ + YZ.

The difference between the sides is the three-point excess. Compare two graphs with unit weights. In the star the three marked vertices are the leaves.

| Graph | D | X, Y, Z | T | Excess |
|---|---|---|---|---|
| Triangle | 1 | 1, 1, 1 | 3 | 0 |
| Three-leaf star | 4 | 1, 1, 1 | 1 | 1 |

On the triangle, all three marks are together in each of the three spanning trees. On the star, they are together only when all three spokes are present. The empty forest and each single spoke leave the marks separate.

Both graphs have strictly positive covariance for the events *a* ↔ *b* and *a* ↔ *c*. The excess distinguishes the graphs even though the signs agree. It is positive exactly when some connected component left after deleting the three marks has positive-weight connections to all three, using only positive edges to define the components.

[Theorem 1.3](https://hexagonmath.org/pdf/2612.02026v1#page=2) · [Example 1.4 and Figure 1](https://hexagonmath.org/pdf/2612.02026v1#page=3)

### From connections to edges

After contracting an edge, connection probabilities help control the chance of including a second edge. The paper obtains a uniform factor of 1 + ε, where ε is the unique positive solution of

> 53ε + 13ε² + 7ε³ = 1.

The resulting factor is approximately 1.018781. Later reports bring it closer to one. Can it reach one?

[Connectivity · Theorem 1.2](https://hexagonmath.org/pdf/2612.02026v1#page=2) · [Compare the factors](results.md#bounds)

## One scale

**14 December 2026 · Large fugacity**

Keep the graph and its positive edge weights fixed. Multiply every weight by λ. A forest with *k* edges gains a factor of λ<sup>k</sup>, so larger forests become more likely relative to smaller ones as λ grows.

On a connected graph the limiting law is a weighted spanning tree. Sometimes the limiting covariance is zero. Then the first nonzero term in the expansion matters.

For two edges on a common cycle, the paper shows that the first such term is negative. The distance between their endpoint sets bounds how far one needs to look. A [chain of pairs](approaches.md#leading-terms) attains that bound.

[Large fugacity · Theorems 1.1 and 1.2](https://hexagonmath.org/pdf/2612.02155v1#page=1) · [Sharp examples](https://hexagonmath.org/pdf/2612.02155v1#page=4)

## What remains open

For each fixed graph and each fixed positive weight vector, sufficiently large λ works for every pair. The threshold may change when the graph changes.

A second theorem explains the difficulty. Fix any minimum girth of at least three. Proving the sign for all simple, cubic, bipartite, 3-vertex-connected graphs of at least that girth at every common weight in a single unbounded set would settle the full weighted conjecture.

[Theorem 1.3](https://hexagonmath.org/pdf/2612.02155v1#page=3) · [Read the equivalence](results.md#reduction) · [Both preprints](papers.md#project-preprints)
