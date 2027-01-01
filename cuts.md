# What would a counterexample look like?

Imagine a graph that violates weighted KGW and uses as few vertices as possible. A cut with proportional rows would then have to meet the graph in a surprisingly specific way.

**1 January 2027 · Project research note · Reviewed necessary conditions**

## A cut between the marks

Remove the two marked labels. Place the ends of *e* on side A and the ends of *f* on side B. Suppose the total weight joining vertex i of A to vertex j of B factors as uᵢvⱼ with nonnegative factors. At least one edge crosses. This is a rank-one cut. A **contact** is a vertex incident to a positive-weight crossing edge. Each internal graph can be arbitrary.

In a counterexample of minimum vertex count, every such cut obeys the following rules.

1. Both sides have at least three contacts.
2. If one side has exactly three contacts, none is an endpoint of the mark on that side. The other side then has at least four contacts.
3. On the side with three contacts, look at its own weighted forest, ignoring the other side. Forcing its mark must strictly **decrease** the probability that the three contacts lie in a single tree.

Forcing a mark means identifying its endpoints, discarding loops and keeping the remaining labels. The probability in the third rule compares two laws on the same side of the cut. In particular it asks for more than knowing how each pair of contacts behaves.

## Counting the vertices

The [determinant order](order.md#read-the-order-from-the-graph) *j* counts groups separated by consecutive rank-one cuts. Suppose *j* ≥ 2. Each end group must contain at least four vertices. With only three, all three would be contacts and the mark would meet them. Each interior group needs at least three vertices. Two neighbouring interior groups cannot both have size three, since their common cut would have three contacts on each side.

This gives a necessary size bound by summing the group sizes.

> n ≥ 8 + 3(j − 2) + ⌊(j − 2)/2⌋ = 1 + ⌊7j/2⌋.

| j | Order bound | Bound for a smallest failure |
|---|---|---|
| 2 | 4 | 8 |
| 3 | 6 | 11 |
| 4 | 8 | 15 |
| 5 | 10 | 18 |

These are lower bounds. They make no assertion that a failure exists. For *j* = 1 there is no intervening rank-one cut, so this counting argument has nothing to count.

## Why the smallest graph matters

If KGW holds on every smaller graph, one can test a side after adding a small number of new vertices or contracting some of its contacts. With two contacts these comparisons suffice. With three contacts on each side one can condition on the internal forests, contract their trees, and count the ways to join them across the cut. The resulting comparison uses a graph with one fewer vertex.

That last step is what excludes a three-against-three cut from a smallest failure. It does not settle every graph containing such a cut without a hypothesis on smaller comparisons.

## A remaining test with three contacts

**Further derivation · Awaiting separate review**

Normalize the three positive contact weights v₁, v₂, v₃ on one side to sum to one. Let T be the drop in the probability of connecting all three when the mark is forced. Let δᵢ be the gain in probability of connecting the other two. In a smallest failure the ordinary smaller comparisons make these gains nonnegative.

The proposed refinement requires

> 2T > Σᵢ (1/vᵢ − 1) δᵢ.

This is a way to look for an obstruction using a single actual graph. Choosing hypothetical pair and triple probabilities separately would miss the requirement that the same graph realize all of them.

[Cut records](records.md#c-1666) · [From components to currents](components.md) · [Campaigns](campaigns.md)
