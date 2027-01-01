# How many derivatives before the sign appears?

On six vertices, changing just two weights can move the first nonzero term of a comparison from degree three to degree one. The graph looks the same. The change comes from the ranks of two small matrices.

**1 January 2027 · Project research note · Reviewed argument**

## The question at two exponents

Start with any finite loopless weighted graph. Add a labelled edge *e* of weight *h* and a labelled edge *f* of weight *k*, both positive. The labels can be parallel. Write Z for the ordinary sum of forest weights. A superscript +e means that the new edge is available, so Z<sup>+e</sup> counts forests with or without it.

Compare the four sums by taking a logarithm. In a family of sums Z<sub>θ</sub>, write

> D(θ) = log [ Z<sub>θ</sub><sup>+e</sup> Z<sub>θ</sub><sup>+f</sup> / (Z<sub>θ</sub> Z<sub>θ</sub><sup>+e+f</sup>) ].

At **θ = 0** all four sums are one. At **θ = 1** they are the ordinary forest sums. Expanding the cross product at one gives *hk* times the [Rayleigh difference](results.md#the-sign-test). Thus KGW asks whether D(1) ≥ 0.

## A sharp order bound

If no simple cycle contains both added labels, D is identically zero throughout the range θ > −½. Two parallel labels count as a cycle. Otherwise, on *n* vertices,

> D(θ) = c θ<sup>j</sup> + O(θ<sup>j+1</sup>), with c > 0 and 1 ≤ j ≤ ⌊n/2⌋.

In particular the sign is right for sufficiently small positive θ on every fixed input. The first derivative can vanish. The new result reaches the first nonzero derivative even when several earlier derivatives vanish.

## Read the order from the graph

Arrange the vertices in a row of nonempty groups. Put both ends of *e* in the first group and both ends of *f* in the last. One group is allowed. No edge may skip a group. For every neighbouring pair of groups form the matrix whose entries are the sums of the weights of edges between the corresponding vertices.

Every one of these matrices must have **rank one**. Equivalently, it is nonzero and each row is a nonnegative multiple of a single common row. The largest possible number of groups is exactly *j*.

A common cycle gives two disjoint routes across the groups. Each group therefore contains at least two vertices. This proves the size bound once the order formula is known. A chain of pairs with all four unit edges between successive pairs attains it.

## Six vertices, three orders

Use vertex pairs 01, 23 and 45, with a complete two-by-two set of links between successive pairs. Give the top links 02 and 24 weights *a* and *b*. All other links have weight one. Add the two marks 01 and 45 at weight one each.

[Explore the six-vertex calculation](examples.md#six-vertices)

The column j counts the groups. Δ is the forest difference at θ = 1.

| a | b | j | First term | Δ |
|---|---|---|---|---|
| 1 | 1 | 3 | cubic | 36 |
| 2 | 1 | 2 | quadratic | 72 |
| 2 | 2 | 1 | linear | 144 |

For the first gap the rows are (*a*, 1) and (1, 1). Its determinant is *a* − 1. The second determinant is *b* − 1. Doubling a top weight breaks the corresponding rank-one cut. To check for other cuts, place vertices 2 and 3 on opposite sides. A row from the first marked pair reaches the middle vertex on the other side, while the middle vertex on its side also reaches the last pair. These rows are independent. So no extra rank-one cut appears.

The last column comes from enumerating the forests at θ = 1. The Taylor coefficient describes behaviour near zero. [Reproduce the calculation](examples.md).

## Where the determinant enters

Let W be the symmetric matrix of aggregate edge weights, with zero diagonal. Let s be the sum of weights over unordered pairs. For x in real n-dimensional space write M = diag(x) − W. The precise interpolation for θ > −½ is

> Z<sub>θ</sub>(W) = exp(s) (2π)<sup>−n/2</sup> ∫<sub>M positive definite</sub> det(M)<sup>θ−½</sup> exp(−Σ xᵢ/2) dx.

The normalization uses the corresponding s after **each** addition. Eliminating one vertex by a Schur complement shows why the same integral gives both endpoint values. If the incident weights are wᵢ with total d, the eliminated diagonal y has density exp(d − (y + d²/y)/2) / √(2πy) for y > 0. Elimination multiplies the remaining integrand by y<sup>θ</sup> and adds wᵢwⱼ/y to each remaining pair. At zero this iterates a probability integral. At one it gives the forest recursion.

When the two marks have four distinct endpoints, the proof first studies the two-by-two matrix between the marked pairs after eliminating everything else. If its determinant is not identically zero, the linear coefficient is positive. In the exceptional common-cycle case a rank-one cut separates the marks. An integral across that cut combines the first nonzero terms from the two sides. Their orders add and the coefficient stays positive. Maximizing over the successive cuts gives the group rule above.

## What remains open

The interval of positivity may depend on all the weights. We have no argument that extends it to θ = 1. The [large-weight theorem](campaigns.md#one-scale) changes a different parameter, multiplying all edge weights while keeping the forest model fixed.

[What would a counterexample look like?](cuts.md) · [Research records](records.md#c-1664) · [Campaigns](campaigns.md)
