# Failed approaches

[Browse all 1,113 failed approaches](archive.html#exclusions) · [Earlier results](archive.html#earlier) · [Reader’s guide](guide.html)

A counterexample to a proposed proof can tell us exactly what a better argument needs to do. Each example here concerns a specific claim. The two-edge question remains open.

[Increasing events](#increasing-events) · [Cycle squares](#cycle-squares) · [Leading terms](#leading-terms) · [Changing the model](#changing-the-model) · [Disjoint edges](#one-stability-construction-for-disjoint-edges)

## January examples

**1 January 2027 · Two limits of matrix arguments**

A factor that works exactly on two vertices can fail on a weighted triangle. The [local fit discount](records.md#e-1102) gives a negative determinant at weights 1, 1, 2. The undiscounted question is open.

On a complete six-vertex graph, [a pair of triangle currents](records.md#e-1103) gives the wrong sign if one drops a term that vanishes for diagonal tests. Restoring it gives equality. The example explains why extending the class of tests changes the calculation.

[All fourteen January exclusions](records.md#exclusions) · [What the variance theorem controls](components.md)

## Increasing events

**Disproved · The Feder–Mihail property for all uniform forests**

If an event remains true when more edges are added, must some edge be at least as likely when the event occurs?

Siyuan Li considers the complete bipartite graph K₃,₂₀. Choose a forest uniformly. Ask whether any of the twenty vertices on the larger side has all three of its incident edges present. This is an increasing event.

> The event has covariance −1/181548 with each of the sixty edge indicators.

**What survives** · The event involves every edge. Negative association tests events on disjoint sets of edges. KGW tests two individual edges. In fact, Cao and Fu prove the strict two-edge inequality for this very graph at unit weights.

[Li · Theorem 1](https://hexagonmath.org/2612.05100v1) · [Exact calculation](https://github.com/SatoriYoukai/feder-mihail-uniform-forests/blob/340b4065ebb17156558432041f5741ce3b74c8b0/main.tex#L44-L60) · [Cao and Fu · Theorem 1.1](https://arxiv.org/pdf/2610.36749v1#page=2)

## Cycle squares

**Disproved · Wagner’s prescribed formula**

One promising way to prove a polynomial nonnegative is to write it as a sum of squares multiplied by nonnegative monomials. A proposed formula for the Rayleigh difference specifies which terms may appear in each square.

Take a cycle with eight vertices. Join each vertex to the opposite one to form the Möbius ladder. Mark two opposite edges of the original cycle. Bado reports that the formula would force a certain coefficient to be at least **78**. Its actual value is **74**. Allowing vector coefficients on the same terms still fails.

**What survives** · A different choice of terms gives a weighted sum of squares for this pair. Erickson’s result for series-parallel graphs also stands.

[Bado · Coefficient comparison](https://github.com/Hokma-edtech/correlation-negative-conjecture/blob/fe2fa5f17aab40e574c6bcdd9bc34e37cec9451d/CycleBounds.tex#L39-L45) · [Theorem 1.1](https://github.com/Hokma-edtech/correlation-negative-conjecture/blob/fe2fa5f17aab40e574c6bcdd9bc34e37cec9451d/CycleBounds.tex#L94-L113) · [Erickson · Theorem 1.2](https://arxiv.org/pdf/1008.3660v3#page=2)

## Leading terms

**Insufficient · Stopping at a fixed order**

As the edge weights grow together, the covariance can tend to zero. Can the first few terms of its expansion always reveal the sign?

Arrange *k* pairs of vertices in a chain. Join each pair to the next by all four possible edges. Add a marked edge inside the first pair and another inside the last pair. Start with unit weights, then multiply them all by λ.

> The first nonzero term has order λ<sup>−(k−1)</sup>.

Choosing a longer chain pushes that term beyond any fixed cutoff. A vanishing initial segment cannot distinguish independence from a strictly negative covariance at large λ.

**What survives** · The distance between the marked endpoint sets gives a graph-dependent stopping bound. The paper gives a recursion to find the first nonzero coefficient.

[Large fugacity · Example 2.2](https://hexagonmath.org/pdf/2612.02155v1#page=4) · [Corollary 5.3](https://hexagonmath.org/pdf/2612.02155v1#page=12) · [The distance bound](results.md#the-first-nonzero-term)

## One stability construction for disjoint edges

**Obstruction · A particular matrix representation**

Purbhoo proves the incident-edge case using a matrix construction. Could a single construction of the same kind meet the requirements for two disjoint edges? An AFTD note reports a Lean proof that no rank-one positive semidefinite Hermitian pencil and real-linear map meet both requirements of Lemma 6.1 in this case.

**What survives** · The incident-edge theorem stands. The obstruction leaves other stability arguments and the sign for disjoint edges open.

[Purbhoo · Lemma 6.1](https://arxiv.org/pdf/2612.21051v1#page=14) · [AFTD · The obstruction](https://rainwangphy.github.io/aftd-platform/blog/2026-12-15-op-3677/)

## Changing the model

**Scope warning · Connected spanning subgraphs**

Heng Guo exhibits positive correlation in the random-cluster model for sufficiently small positive cluster weight and in uniform connected spanning subgraphs. Why does this leave the forest problem open?

A connected spanning subgraph must join all vertices and may contain cycles. A forest must avoid cycles and may be disconnected. The two laws sample different families of edge sets.

**What survives** · A counterexample to KGW would need positive covariance under the unrooted forest law itself. Guo’s [Proposition 5.1](https://hexagonmath.org/pdf/2611.01368v1#page=19) gives the opposite sign for the marked pair in a two-level family of forest weights.

[Guo · Hexagon preprint](https://hexagonmath.org/2611.01368v1) · [Grimmett and Winkler · Conjecture 1.1](https://arxiv.org/pdf/math/0302185v3#page=2)
