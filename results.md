# Results ledger

[Browse all 1,677 claims](archive.html#claims) · [Earlier results](archive.html#earlier) · [Reader’s guide](guide.html)

How far does the evidence reach? These entries distinguish theorems for particular graphs, estimates for every graph and equivalent questions whose answers are still open.

[Exact cases](#exact-cases) · [Bounds](#bounds) · [Connections](#connections) · [Large weights](#large-weights) · [Reduction](#reduction) · [January notes](#january-notes)

## The sign test

Let *Z* be the sum of the weights of all spanning forests. Subscripts denote ordinary derivatives in the indicated labelled edge weights. For distinct edges *e* and *f*, define

> Δ<sub>ef</sub> = Z<sub>e</sub> Z<sub>f</sub> − Z Z<sub>ef</sub>.

The inclusion covariance is −*w*<sub>e</sub> *w*<sub>f</sub> Δ<sub>ef</sub> / Z². At positive weights, KGW is equivalent to Δ<sub>ef</sub> ≥ 0. The polynomial inequality extends to zero weights by continuity.

[Weighted formulation · Kahn and Neiman, Conjecture 10](https://arxiv.org/pdf/0712.3507v3#page=6)

## Exact cases

### Edges in different blocks

**Independence · Positive weights**

Every cycle lies in a single block. Choosing a forest therefore amounts to making independent choices within the blocks. Edges in different blocks have zero covariance. For two marks in the same block, their covariance can be computed in that block alone.

[Large fugacity · Lemma 2.1](https://hexagonmath.org/pdf/2612.02155v1#page=4)

### Edges meeting at one vertex

**Nonpositive covariance · Arbitrary nonnegative weights**

For two distinct labels sharing an endpoint the desired sign holds on every graph. Chen, Zhan, Wang and Tang obtain a stronger property for the whole star of edges incident to one vertex. Purbhoo gives a proof of the pair result. At positive weights on simple graphs, [Schubr’s strictness criterion](https://research.luminaryoddities.org/LO-2026-0064) gives strict negativity exactly when some simple cycle contains both marks.

[Star theorem](https://zenodo.org/records/23181238) · [Purbhoo · Theorem 1.2](https://arxiv.org/pdf/2612.21051v1#page=2) · [Connectivity · §4](https://hexagonmath.org/pdf/2612.02026v1#page=14)

### Series-parallel graphs

**All pairs · Weighted forests**

Erickson represents the difference as a sum of squares multiplied by nonnegative monomials. Each summand is nonnegative on the whole weight domain. The particular choice of terms has [a known obstruction on a different graph](approaches.md#cycle-squares).

[Erickson · Theorem 1.2](https://arxiv.org/pdf/1008.3660v3#page=2)

### Complete and complete bipartite graphs

**Strict sign · Unit weights**

For the uniform forest on a complete graph, any two distinct edges have negative covariance. The same holds for a complete bipartite graph when both sides have at least two vertices. These statements concern the uniform measure.

[Gupta · Theorem 1.2](https://arxiv.org/pdf/2609.26134v1#page=2) · [Cao and Fu · Theorem 1.1](https://arxiv.org/pdf/2610.36749v1#page=2)

### Which weighted versions are known?

**Complete and complete bipartite graphs**

A common positive weight gives a forest with *k* edges a weight proportional to *t*<sup>k</sup>. Shmalo treats complete graphs at every *t* > 0. Schubr also allows weights of the form *w*<sub>ij</sub> = *t*<sub>i</sub>*t*<sub>j</sub> on a complete graph, with each vertex parameter positive.

On complete bipartite graphs with both parts of size at least two, Schubr gives an independent proof for every common positive weight and credits Chen, Zhan, Wang and Tang with the earlier result. A separate certificate covers every positive assignment of all sixteen weights on K₄,₄. A review extends the common-cycle strictness criterion to its minors.

[Shmalo](https://github.com/yspennstate/kn-forest-negative-correlation/blob/dec01450a934363ae03fb767c94648010009b67c/paper/forests_kn.tex#L65-L70) · [Vertex products](https://research.luminaryoddities.org/LO-2026-0160) · [Common bipartite weight](https://research.luminaryoddities.org/LO-2026-0161/v/2) · [K₄,₄](https://github.com/OpenRSI-Foundation/physics-commons/issues/533) · [Minor criterion](https://github.com/OpenRSI-Foundation/physics-commons/issues/1716)

### Wheels

**Strict sign · Independent positive weights**

A rim cycle and a hub joined to every rim vertex form a wheel. Pei reports strict negativity for every pair, including a spoke and a nonincident rim edge. A separate analysis fixes the rim weights and optimizes the Rayleigh difference over the spoke weights.

[Pei · Weighted wheels](https://peabrane.github.io/files/weighted-wheel-forests.html) · [Rayleigh bounds](https://github.com/OpenRSI-Foundation/physics-commons/issues/150) · [Bado · Uniform wheels](https://www.sciencedirect.com/science/article/abs/pii/S016771522600324X)

### Three-edge cuts

**Nonpositive covariance · Two edges of one cut**

In a finite simple graph, suppose exactly three edges go from one side of a vertex partition to the other. The 30 December note reports the sign for any two of those edges with nonnegative weights. When both marks have positive weight, strictness is equivalent to their lying on a common cycle in the positive support. The argument combines a written decomposition with Lean checks of the cut algebra.

[Three-edge cut](https://github.com/ElonSG/L4H-20261230-020830-42BC-UniformForestPairwiseEdgeNegativeCorrelation/blob/640a56d0a90c3e3f4080ec0f3307ec7f354ee00e/docs/research/forest-reductions/ThreeEdgeCut.md) · [Four-edge reduction](news.md#three-edges-give-a-theorem-four-give-a-reduction)

### Deleting the endpoints of one edge

**One marked edge against every other edge · Positive weights**

After deleting the two endpoints of a marked edge, suppose the remaining graph has no matching of size three. Grenfell reports a weighted sum of squares for the Rayleigh difference of the marked edge with any other edge. A separate inequality extends the sign through repeated two-terminal substitutions.

[Theorem 1](https://hexagonmath.org/pdf/2701.00100v1#page=1) · [Scope of the extension](news.md#a-matching-test-for-one-marked-edge)

### A block on at most nine vertices

**All pairs in the block · Nonnegative weights**

Bado gives a lower bound for Δ using cycles through the marked edges when their common block has at most nine vertices. At positive weights, the sign is strict if a cycle contains both marks.

[Bado · Cycle bounds, Theorem 1.2](https://github.com/Hokma-edtech/correlation-negative-conjecture/blob/fe2fa5f17aab40e574c6bcdd9bc34e37cec9451d/CycleBounds.tex#L121-L146)

### Four vertices covering every edge

**All pairs · Nonnegative weights**

Bolívar Centeno reports the inequality whenever a set of at most four vertices touches every edge. The graph may have arbitrarily many other vertices.

[Vertex cover · Theorem 1](https://github.com/IgnacioBolivarCenteno/spanning-forest-negative-correlation/blob/31a60be8307f35b7ed4fd4574db30c3ce05c3bfc/vertex-cover-of-size-four/README.md)

### Stars and triangles

**A test for one disjoint pair · Nonnegative weights**

Delete the four endpoints of the marks. Inspect only the remaining components that were adjacent to all four endpoints. If each is a star, a single vertex or a triangle, the inequality holds for the chosen pair. The other components are unrestricted.

[Bolívar Centeno · Statement and verification](https://github.com/IgnacioBolivarCenteno/spanning-forest-negative-correlation/blob/31a60be8307f35b7ed4fd4574db30c3ce05c3bfc/stars-and-triangles/README.md)

[A later computation](news.md#four-vertex-components-beyond-the-marked-endpoints) also permits four-vertex components with unit internal and attachment weights.

### Large graphs with many common neighbours

**All pairs · Positive weights in a fixed interval**

Fix δ > 0 and two constants 0 < *m* ≤ *M*. Bolívar Centeno reports strict negativity for all pairs at weights in [*m*, *M*] on sufficiently large graphs where every two vertices have at least δ*n* common neighbours. The threshold may depend on all three constants.

[Dense and random graph statements](https://github.com/IgnacioBolivarCenteno/spanning-forest-negative-correlation/blob/31a60be8307f35b7ed4fd4574db30c3ce05c3bfc/dense-and-random-graphs/README.md)

## Bounds

### Joint inclusion on every graph

**Upper bounds · The target is 1**

How large a constant *C* suffices in *p*<sub>ef</sub> ≤ *C p*<sub>e</sub> *p*<sub>f</sub>? A value above one limits the size of a possible violation. It leaves open whether any violation exists.

| Factor | Source |
|---|---|
| 4/3 | [Leake and Li · Theorem 27](https://arxiv.org/pdf/2611.05228v1#page=32) |
| 9/8 | [Basdekis · Announcement credited in the connectivity paper](https://hexagonmath.org/2612.02026v1) |
| 1.018780536… | [Connectivity · Theorem 1.2](https://hexagonmath.org/pdf/2612.02026v1#page=2) |
| 1.0149413952 | [Eriksson · Theorem 1](https://airr.science/papers/ARR-2026-6YA1XVKYQ394VVBB/ARR-2026-6YA1XVKYQ394VVBB-v1.pdf#page=1) |
| 76/75 | [Bolívar Centeno · First certificate](https://github.com/IgnacioBolivarCenteno/spanning-forest-negative-correlation/blob/31a60be8307f35b7ed4fd4574db30c3ce05c3bfc/forest-edge-bound-76-75/README.md) |
| 81/80 | [Bado · §§2–3](https://github.com/Hokma-edtech/correlation-negative-conjecture/blob/fe2fa5f17aab40e574c6bcdd9bc34e37cec9451d/ForestCorrelations.tex#L203-L447) |
| 1.011243021 | [Bolívar Centeno · 28 December, Theorem 1.1](https://github.com/IgnacioBolivarCenteno/spanning-forest-negative-correlation/blob/31a60be8307f35b7ed4fd4574db30c3ce05c3bfc/forest-edge-bound-1-011243/note.tex#L42-L60) |

The last entry covers nonnegative weights. The author reports a Lean proof and an exact certificate using 7,253 boxes. The [verification record](https://github.com/IgnacioBolivarCenteno/spanning-forest-negative-correlation/blob/31a60be8307f35b7ed4fd4574db30c3ce05c3bfc/forest-edge-bound-1-011243/README.md) says the argument had received no human expert review at that revision.

## Connections

### Two connections with a shared vertex

**Nonnegative covariance · Nonnegative weights**

Write *a* ↔ *b* when the two vertices are in the same tree. The events *a* ↔ *b* and *a* ↔ *c* have nonnegative covariance. For three distinct vertices, the covariance is positive exactly when deleting *a* leaves *b* and *c* in a common positive-weight component with a positive-weight edge back to *a*.

[Connectivity · Theorem 1.1](https://hexagonmath.org/pdf/2612.02026v1#page=2) · [A worked example](campaigns.md#three-vertices)

### Pairing four vertices

**Conditional result · Four distinct vertices**

Suppose no tree meets both {a,b} and {c,d}. Under this conditioning, the events *a* ↔ *b* and *c* ↔ *d* have nonpositive covariance. Under the different condition that *d* stays separate from *a,b,c*, the events *a* ↔ *b* and *a* ↔ *c* retain nonnegative covariance.

[Connectivity · Theorem 1.5](https://hexagonmath.org/pdf/2612.02026v1#page=3) · [General terminal partitions · Theorem 3.1](https://hexagonmath.org/pdf/2612.02026v1#page=10)

### Four vertices without conditioning

**Nonnegative connection covariance · Restricted classes**

Write *A* for *a* ↔ *b* and *B* for *c* ↔ *d*. The numerator of their covariance is the total forest weight squared times Cov(*A*, *B*). Schubr reports that every coefficient is nonnegative when a cover of at most five vertices meets every edge. The marks may lie outside the cover.

Ma allows a cover of size six when it contains all four distinct marks. Kuang instead allows an arbitrary weighted interior with specified symmetries in the contacts. This last result concerns the evaluated covariance. All three compare connections in the original forest law. The preceding conditional comparison uses a different law.

[Five vertices](https://research.luminaryoddities.org/LO-2026-0651) · [Six vertices including the marks](https://github.com/yuema137/physics-commons-tasks/blob/656b14ecb0bf9e779d27883edd829bdef85409bf/results/pc-090514-six-cover/PC-90514-r1-v1.md) · [Paired contacts](https://github.com/fykuang02/open-problem/blob/af23562a8d8925de34070d603ad912587d5a7231/problems/PC-90514/README.md)

[Peng’s result for series-parallel graphs](news.md#connection-inequalities-on-series-parallel-graphs) also gives nonnegative coefficients for this numerator.

### Electrical resistance

**Upper bound · A single connection**

Treat the nonnegative edge weights as electrical conductances. Pei bounds the probability that two distinct vertices share a tree by 1/(1 + *R*), with *R* their effective resistance. This controls the probability at a given weight profile. Monotonicity under a change of weight is a separate question.

[Pei · Theorem 1.1](https://hexagonmath.org/2612.05727v1)

## Large weights

### A threshold for every pair

**Exact sign · Fixed graph and positive weight ratios**

Multiply all weights by the same positive number λ. For each fixed graph and initial weight vector there is a finite threshold above which the inequality holds for all pairs. It is strict exactly when some simple cycle contains both marks. With no common cycle the two events are independent for every λ.

[Large fugacity · Theorem 1.1](https://hexagonmath.org/pdf/2612.02155v1#page=1) · [How the scaling works](campaigns.md#one-scale)

### Two uniform estimates

**Varying weight ratios · Two sufficient conditions**

Eriksson gives an explicit threshold for weights between λ and *R*λ on a connected graph. For edges on a common cycle, the covariance is at most −*c*λ<sup>−d</sup> above the threshold, where *d* is the distance between their endpoint sets. For each integer *R* ≥ 1 the positive constant *c* and the threshold depend only on *R* and the numbers of vertices and edges.

Nie considers nonnegative weights on *n* vertices. He reports the sign for all pairs if every nontrivial cut has weight at least *C* *n*² for an absolute constant *C*. Strict negativity is equivalent to sharing a cycle of positive-weight edges. The threshold grows with the graph size.

[Eriksson · Theorem 1.1](https://airr.science/papers/ARR-2026-1EGT5SAHAA8X79FA/ARR-2026-1EGT5SAHAA8X79FA-v1.pdf#page=1) · [Nie · Theorem 1.1](https://github.com/GhoulRabbit/minimum-cut-forest-correlation/blob/8bdfbf27140caf6c71b086ca21399bf810599364/paper.tex#L54-L80) · [Example with a heavy spanning tree](news.md#a-minimum-cut-that-works-for-every-pair)

### The first nonzero term

**Sharp bound · Pairs on a common cycle**

The covariance has leading term −*c* λ<sup>−m</sup> with *c* positive and *m* a nonnegative integer. The exponent is at most the graph distance between the endpoint sets. In a common block with *n* vertices, that distance is at most ⌊*n*/2⌋ − 1. Both bounds can be equalities even with unit initial weights.

[Theorem 1.2](https://hexagonmath.org/pdf/2612.02155v1#page=2) · [Sharp examples](https://hexagonmath.org/pdf/2612.02155v1#page=4) · [Recursion and threshold](https://hexagonmath.org/pdf/2612.02155v1#page=12)

### When the order at infinity controls every scale

**All positive scales · A size condition**

Let *n* count vertices of the common block and *m* be the exponent in the preceding expansion. Bado reports the sign at every positive scale when *n* ≤ 2*m* + 6. This gives a size restriction on any possible violation.

[Bado · Layered networks, Theorem 1.3](https://github.com/Hokma-edtech/correlation-negative-conjecture/blob/fe2fa5f17aab40e574c6bcdd9bc34e37cec9451d/HighFugacity.tex)

## Reduction

### One class of cubic graphs

**Proved equivalence · Open sign question**

Fix any integer *g* ≥ 3 and any unbounded set of positive common weights. The full conjecture is equivalent to the following requirement. On every simple cubic bipartite 3-vertex-connected graph of girth at least *g*, all distinct edge pairs must have nonpositive covariance at **every** common weight in the chosen set.

The [large-weight theorem](#large-weights) lets the threshold depend on the graph. That dependence is exactly why the two results together leave KGW open.

[Large fugacity · Theorem 1.3](https://hexagonmath.org/pdf/2612.02155v1#page=3) · [Proof in §6](https://hexagonmath.org/pdf/2612.02155v1#page=13)

## January notes

**1 January 2027 · Project results**

[The determinant interpolation](order.md) has a positive first nonzero coefficient whenever the added labels share a cycle. On n vertices its order j is at most ⌊n/2⌋. This gives a sign near exponent zero. The ordinary forest model sits at exponent one.

[The cut argument](cuts.md) applies directly at exponent one. A smallest strict failure with j ≥ 2 would require at least 1 + ⌊7j/2⌋ vertices. The case j = 1 remains unrestricted by this argument.

[The variance theorem](components.md) bounds fluctuations of sums over forest components by twice the optimal mean squared error of a vertex fit. A second bound controls induced energies through fourth powers of cycle periods. The corresponding sign for two different scores is open.

[All new records and review status](records.md) · [Exact calculation on six vertices](examples.md)
