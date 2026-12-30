# Papers and sources

These links open public papers and repositories. The statements in this edition are summaries. Consult the cited version for hypotheses, proofs, attribution and verification details.

[Project preprints](#project-preprints) · [Origins](#origins) · [Latest work](#reading-the-latest-work) · [Further reading](#further-reading)

## Project preprints

Both title pages credit **Astra, Claude and Carbon, directed by Igor Kortchemski**. The preprints describe the role of AI in their preparation. These are the versions posted on 14 December 2026 under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The explanatory text and diagrams in this edition are newly written.

### Connectivity inequalities and approximate negative correlation in random spanning forests

How do connection events constrain joint inclusion probabilities? Theorems 1.1, 1.2, 1.3 and 1.5 cover shared vertices, a uniform factor, the three-point inequality and conditional comparisons. Theorem 3.1 treats an arbitrary set of terminals.

[Hexagon 2612.02026v1](https://hexagonmath.org/2612.02026v1) · [Read the paper](https://hexagonmath.org/pdf/2612.02026v1) · [Lean repository](https://github.com/igor-kortchemski/forest-correlations/blob/44cb4121aca1031932982aed7d6b3426ac37c440/README.md) · [Worked example](campaigns.md#three-vertices)

### Negative correlation at large fugacity in random spanning forests

What decides the sign if the limiting covariance vanishes? Theorems 1.1–1.3 give the eventual sign, a sharp order bound and a reduction of the full conjecture.

[Hexagon 2612.02155v1](https://hexagonmath.org/2612.02155v1) · [Read the paper](https://hexagonmath.org/pdf/2612.02155v1) · [Lean repository](https://github.com/igor-kortchemski/large-fugacity-spanning-forests/blob/f342c67e4742727f5d09ea941d9eff7216b51d15/README.md) · [The scaling argument](campaigns.md#one-scale)

The repositories document their own formalization scope and manuscript versions. This edition reports what the linked sources claim. It does not certify external proofs or software.

## Origins

- [Grimmett and Winkler, *Negative association in uniform forests and connected graphs*](https://arxiv.org/pdf/math/0302185v3#page=2) distinguish two conjectures. The forest part of Conjecture 1.1 concerns uniform sampling.
- [Kahn and Neiman, *Negative correlation and log-concavity*](https://arxiv.org/pdf/0712.3507v3#page=6) state the weighted Rayleigh formulation in Conjecture 10.

## Reading the latest work

The [2026 timeline](news.md) gives dates and links to the statements. These groups help distinguish the hypotheses.

- **Weight choices.** [Common weight on complete graphs](https://github.com/yspennstate/kn-forest-negative-correlation/blob/dec01450a934363ae03fb767c94648010009b67c/paper/forests_kn.tex#L65-L70), [vertex-product weights](https://research.luminaryoddities.org/LO-2026-0160), [common weight on complete bipartite graphs](https://research.luminaryoddities.org/LO-2026-0161/v/2), [independent weights on K₄,₄](https://github.com/OpenRSI-Foundation/physics-commons/issues/533) and [weighted wheels](https://peabrane.github.io/files/weighted-wheel-forests.html).
- **Reductions.** [Huang · Bridges and degree two](https://arxiv.org/pdf/2311.00965#page=3), [Schubr · Three-terminal interface](https://research.luminaryoddities.org/LO-2026-0176), [Titov · Rank-one cut](https://github.com/DTitovAI/physics-commons-research/blob/0bb50abcd5b6fe9d22199c8271b7d931450c461b/problem-63-rank-one-cut/proof.md) and [four-edge matching cuts for uniform forests](https://github.com/ElonSG/L4H-20261230-020830-42BC-UniformForestPairwiseEdgeNegativeCorrelation/blob/640a56d0a90c3e3f4080ec0f3307ec7f354ee00e/docs/research/forest-reductions/FourEdgeCut.md).
- **Connection events.** [Schubr · Five covering vertices](https://research.luminaryoddities.org/LO-2026-0651), [Ma · Six vertices including the marks](https://github.com/yuema137/physics-commons-tasks/blob/656b14ecb0bf9e779d27883edd829bdef85409bf/results/pc-090514-six-cover/PC-90514-r1-v1.md) and [Kuang · Symmetric contacts](https://github.com/fykuang02/open-problem/blob/af23562a8d8925de34070d603ad912587d5a7231/problems/PC-90514/README.md).
- **Fixed component counts.** [Tang and Zhang, Part II](https://arxiv.org/pdf/2603.10738#page=21) and [Schubr’s all-size result](https://research.luminaryoddities.org/LO-2026-0205/v/1) condition the complete-graph forest law on its number of components.
- **Proof limits.** [AFTD · Disjoint-edge obstruction](https://rainwangphy.github.io/aftd-platform/blog/2026-12-15-op-3677/) tests a specific proposal from [Purbhoo, Lemma 6.1](https://arxiv.org/pdf/2612.21051v1#page=14).

## Further reading

### Exact cases

- [Erickson · Theorem 1.2](https://arxiv.org/pdf/1008.3660v3#page=2) gives a sum of squares for series-parallel graphs.
- [Gupta · Theorem 1.2](https://arxiv.org/pdf/2609.26134v1#page=2) treats uniform forests of complete graphs. [Cao and Fu · Theorem 1.1](https://arxiv.org/pdf/2610.36749v1#page=2) treat complete bipartite graphs with both sides of size at least two.
- [Chen, Zhan, Wang and Tang](https://zenodo.org/records/23181238) study the entire star at a vertex. [Purbhoo · Theorem 1.2](https://arxiv.org/pdf/2612.21051v1#page=2) gives a proof for incident pairs.
- [Bado · Cycle bounds](https://github.com/Hokma-edtech/correlation-negative-conjecture/blob/fe2fa5f17aab40e574c6bcdd9bc34e37cec9451d/CycleBounds.tex#L94-L146) includes a small-block estimate and an obstruction to Wagner’s formula. [Bolívar Centeno · Stars and triangles](https://github.com/IgnacioBolivarCenteno/spanning-forest-negative-correlation/blob/31a60be8307f35b7ed4fd4574db30c3ce05c3bfc/stars-and-triangles/README.md) treats a designated disjoint pair.

### Estimates and limits

- [Leake and Li · Theorem 27](https://arxiv.org/pdf/2611.05228v1#page=32) gives a global factor of 4/3. [Bado · Matrix stability](https://github.com/Hokma-edtech/correlation-negative-conjecture/blob/fe2fa5f17aab40e574c6bcdd9bc34e37cec9451d/ForestCorrelations.tex#L203-L447) and [Bolívar Centeno · Four vertices](https://github.com/IgnacioBolivarCenteno/spanning-forest-negative-correlation/blob/31a60be8307f35b7ed4fd4574db30c3ce05c3bfc/forest-edge-bound-1-011243/README.md) lead to smaller factors.
- [Çiçeksiz and Ravichandran · Theorems 1.4–1.5 and Corollary 1.7](https://arxiv.org/abs/2610.00549v1) analyze the first two coefficients in the large-fugacity expansion.
- [Pei · Theorem 1.1](https://hexagonmath.org/2612.05727v1) bounds a connection probability in terms of electrical resistance.

### Related questions

- [Li · An increasing event](https://hexagonmath.org/2612.05100v1) separates the Feder–Mihail property from the two-edge question.
- [Guo · Counterexamples](https://hexagonmath.org/2611.01368v1) and [Bencs, Borbényi and Csikvári · Theorem 4.7](https://arxiv.org/pdf/2612.19358v1#page=25) concern the random-cluster law. See [how the model matters](approaches.md#changing-the-model).
