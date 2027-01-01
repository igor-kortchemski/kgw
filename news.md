# News

**Literature review · 30 December 2026**

[Project update · 1 January 2027](campaigns.md#research-notes-for-1-january-2027) · [35 new records](records.md)

The weighted conjecture remains open in the sources reviewed. The smallest general factor in this review is [1.011243021](#a-tighter-factor-for-every-graph). The target is 1.

[Latest developments](#three-edges-give-a-theorem-four-give-a-reduction) · [Mid-December](#a-factor-of-76-over-75) · [Early December](#six-rows-with-column-weights) · [Earlier in 2026](#one-graph-two-different-signs)

Dates refer to a public submission, revision or repository change. A new proof or formalization can postdate the theorem. Individual entries distinguish edge inclusion from connectivity and related probability models. [How to read the sources](#about-this-review)

## Three edges give a theorem, four give a reduction

**30 December · Lean4Human research notes**

Divide a simple graph into two parts. If exactly three edges cross between them, the new note reports nonpositive covariance for any two crossing edges at nonnegative weights. With positive weights on both marks, the sign is strict precisely when a cycle of positive-weight edges contains both.

A second note reduces the uniform conjecture to four crossing edges with eight distinct endpoints. One side consists of two disjoint edges on four vertices. The marks cross the cut and touch different edges on that side. The sign for this restricted family remains open.

[Three-edge cut](https://github.com/ElonSG/L4H-20261230-020830-42BC-UniformForestPairwiseEdgeNegativeCorrelation/blob/640a56d0a90c3e3f4080ec0f3307ec7f354ee00e/docs/research/forest-reductions/ThreeEdgeCut.md#L3-L5) · [Four-edge reduction](https://github.com/ElonSG/L4H-20261230-020830-42BC-UniformForestPairwiseEdgeNegativeCorrelation/blob/640a56d0a90c3e3f4080ec0f3307ec7f354ee00e/docs/research/forest-reductions/FourEdgeCut.md#L3-L7) · [Limit of local tests](https://github.com/ElonSG/L4H-20261230-020830-42BC-UniformForestPairwiseEdgeNegativeCorrelation/blob/640a56d0a90c3e3f4080ec0f3307ec7f354ee00e/docs/research/forest-reductions/FourPortBoundary.md) · [Composition bound](https://github.com/ElonSG/L4H-20261230-020830-42BC-UniformForestPairwiseEdgeNegativeCorrelation/blob/640a56d0a90c3e3f4080ec0f3307ec7f354ee00e/docs/research/forest-reductions/FourPortComposition.md)

## Bridges and two-terminal reductions

**30 December · GitHub**

The same contribution formalizes bridge reductions and a determinant identity for two pieces meeting in two vertices. The notes explain how to apply the algebra to forests. The weighted extension uses path bundles to represent weights by simple unweighted graphs. Parts of these arguments remain written proofs.

[Bridge and two-terminal notes](https://github.com/ElonSG/L4H-20261230-020830-42BC-UniformForestPairwiseEdgeNegativeCorrelation/blob/640a56d0a90c3e3f4080ec0f3307ec7f354ee00e/docs/research/forest-reductions/README.md) · [Weighted transfer](https://github.com/ElonSG/L4H-20261230-020830-42BC-UniformForestPairwiseEdgeNegativeCorrelation/blob/640a56d0a90c3e3f4080ec0f3307ec7f354ee00e/docs/research/forest-reductions/WeightedReduction.md) · [Earlier reductions in Huang](https://arxiv.org/pdf/2311.00965#page=3) · [Earlier revision](https://github.com/ElonSG/L4H-20261230-020830-42BC-UniformForestPairwiseEdgeNegativeCorrelation/blob/46c344f27f7d695a7e53b2b64bc9eeda6516bc59/docs/research/forest-reductions/README.md)

## Two ways to make connections reinforce each other

**29 December · Physics Commons submissions**

Do the events *a* ↔ *b* and *c* ↔ *d* have nonnegative covariance? For four distinct vertices, Yue Ma reports that every coefficient of the covariance numerator is nonnegative when a vertex cover of size at most six contains all four.

Feng-Yuan Kuang permits an arbitrary interior graph. Each outside vertex must give equal weights to *a* and *c*, and equal weights to *b* and *d*. The weights of *ad* and *bc* must also agree. Both results concern connections between vertices.

[Ma · Six-vertex cover](https://github.com/yuema137/physics-commons-tasks/blob/656b14ecb0bf9e779d27883edd829bdef85409bf/results/pc-090514-six-cover/PC-90514-r1-v1.md) · [Kuang · Paired contacts](https://github.com/fykuang02/open-problem/blob/af23562a8d8925de34070d603ad912587d5a7231/problems/PC-90514/README.md) · [Earlier five-vertex result](#a-cover-can-miss-all-four-vertices)

## Another route to four thirds

**29 December · GitHub**

Sebastian Sonntag reports an exact certificate for the factor 4/3 within Purbhoo’s framework. Leake and Li had already obtained that numerical factor. The interest here is how the proof gets there.

[Certificate argument](https://github.com/sebthedoc/purbhoo-four-thirds/blob/5a7a30b854ea0b44147ae9c458a95b746c2a31f9/PROOF.md) · [Leake and Li · Theorem 27](https://arxiv.org/pdf/2611.05228v1#page=32)

## A tighter factor for every graph

**28 December · GitHub**

Ignacio Bolívar Centeno reports a factor of **1.011243021** for every distinct pair at nonnegative weights. The proof uses Bado’s method and a new four-vertex inequality. The author reports a Lean proof and a computer certificate, with no human expert review at the cited revision.

[Theorem 1.1](https://github.com/IgnacioBolivarCenteno/spanning-forest-negative-correlation/blob/31a60be8307f35b7ed4fd4574db30c3ce05c3bfc/forest-edge-bound-1-011243/note.tex#L42-L60) · [Verification record](https://github.com/IgnacioBolivarCenteno/spanning-forest-negative-correlation/blob/31a60be8307f35b7ed4fd4574db30c3ce05c3bfc/forest-edge-bound-1-011243/README.md) · [Compare the bounds](results.md#bounds)

## Formal checks for two uniform cases

**26 December · Lean repositories**

Hong Haomiao’s repositories give Lean statements and proofs for a factor of two on finite simple graphs and for the exact sign on sufficiently large complete graphs. Both use uniform forests. The written results on complete graphs already cover every size.

[Factor two](https://github.com/dumbjack/uniform-forests-factor-two-lean/blob/7ea435dadd69af53a38a0d361f828d4d673b299e/Solution.lean#L2734-L2741) · [Large complete graphs](https://github.com/dumbjack/uniform-forests-complete-lean/blob/69e04a3459aee70e52fdba75e7e2f240687392e9/Solution.lean#L4717-L4726) · [Gupta’s all-size result](#uniform-forests-on-complete-graphs)

## A cover can miss all four vertices

**25 December · Revised preprint**

In edition 5, Scott Schubr reports coefficientwise nonnegativity for the covariance numerator of two connections on graphs with a vertex cover of at most five. The four marked vertices can lie anywhere, even entirely outside the cover. The proof uses a finite reduction and exact computation.

[Schubr · Edition 5](https://research.luminaryoddities.org/LO-2026-0651) · [Compare the six-vertex hypothesis](#two-ways-to-make-connections-reinforce-each-other)

## Product weights and three-terminal attachments

**25 December · Revised preprints**

For complete graphs, Schubr gives strict negative correlation for all pairs when the weight on *ij* is the product of two positive vertex parameters. A [separate revision on stars](https://research.luminaryoddities.org/LO-2026-0064) gives a strictness criterion for incident edges at positive weights. They have negative covariance exactly when a common cycle contains them.

A companion paper allows three distinguished vertices in an arbitrary background. Add new vertices joined only to those three, and allow edges between the three. The comparison holds for two added edges.

[Stable stars · Edition 3](https://research.luminaryoddities.org/LO-2026-0160) · [Three-terminal interface · Edition 22](https://research.luminaryoddities.org/LO-2026-0176)

## Stars and triangles beyond the four endpoints

**24 December · Research note**

Bolívar Centeno gives a test for a pair of disjoint edges. Delete their endpoints and consider components adjacent to all four deleted vertices. It suffices that each of those components is a star, a single vertex or a triangle.

[Statement and scope](https://github.com/IgnacioBolivarCenteno/spanning-forest-negative-correlation/blob/31a60be8307f35b7ed4fd4574db30c3ce05c3bfc/stars-and-triangles/README.md) · [More exact cases](results.md#exact-cases)

## The sum over three pairings

**24 December · Research note**

Four vertices admit three ways of pairing them. Bolívar Centeno proves a nonnegative sum of the three normalized gaps. For positive marked weights, each summand is the product of the inclusion probabilities minus the joint probability, divided by the product of the two weights. The sign of a chosen summand remains a separate question.

[Definitions and theorem](https://github.com/IgnacioBolivarCenteno/spanning-forest-negative-correlation/blob/31a60be8307f35b7ed4fd4574db30c3ce05c3bfc/four-vertices-three-pairings/README.md)

## Four vertices can cover an arbitrarily large graph

**23 December · Research note**

When some four vertices meet every edge, Bolívar Centeno reports that the inequality holds for all pairs at arbitrary nonnegative weights.

[Vertex cover · Theorem 1](https://github.com/IgnacioBolivarCenteno/spanning-forest-negative-correlation/blob/31a60be8307f35b7ed4fd4574db30c3ce05c3bfc/vertex-cover-of-size-four/README.md)

## Large dense graphs and random graphs

**23 December · Research note**

Fix positive lower and upper bounds on all weights. Bolívar Centeno reports strict negativity for all pairs in sufficiently large graphs where every two vertices have at least δ*n* common neighbours, for fixed δ > 0. For *G(n,p)* with *p* ≥ *n*<sup>α−1</sup> and fixed α > 0, the conclusion holds with probability tending to one, simultaneously for all admissible weights. The author describes a partial Lean formalization.

[Dense and random graph theorems](https://github.com/IgnacioBolivarCenteno/spanning-forest-negative-correlation/blob/31a60be8307f35b7ed4fd4574db30c3ce05c3bfc/dense-and-random-graphs/README.md)

## A rank-one cut and small exterior components

**22 December · Two research notes**

Denis Titov gives a determinant argument when the matrix of weights joining the marked endpoints to the remaining vertices has rank at most one. Edges within each side are unrestricted. Separately, Bolívar Centeno treats disjoint marks when every exterior component touching all four endpoints has at most three vertices. The [24 December extension](#stars-and-triangles-beyond-the-four-endpoints) allows larger stars.

[Titov · Cut condition](https://github.com/DTitovAI/physics-commons-research/blob/0bb50abcd5b6fe9d22199c8271b7d931450c461b/problem-63-rank-one-cut/proof.md) · [Bolívar Centeno · Small components](https://github.com/IgnacioBolivarCenteno/spanning-forest-negative-correlation/blob/31a60be8307f35b7ed4fd4574db30c3ce05c3bfc/components-of-at-most-three-vertices/README.md)

## Resistance bounds a connection probability

**22 December · Hexagon posting**

Yan Ru Pei uses the edge weights as conductances. The probability of two distinct vertices sharing a tree is at most 1/(1 + R), where R is the effective resistance between them. On a fixed connected graph, the corresponding bound on connection odds becomes sharp as all positive weights grow in fixed proportion.

[Pei · Theorem 1.1](https://hexagonmath.org/2612.05727v1) · [Proposition 1.2](https://hexagonmath.org/pdf/2612.05727v1) · [Connections in the ledger](results.md#connections)

## Nine-vertex blocks and a failed sum of squares

**21 December · GitHub manuscripts**

Idriss Olivier Bado reports the weighted sign for pairs in a common block of at most nine vertices. He also shows that a prescribed sum of squares fails on the eight-vertex Möbius ladder, even though the inequality holds there. A separate theorem gives the sign at every scale when the common block has *n* ≤ 2*k* + 6 vertices and *k* is the order of vanishing of the covariance at infinite fugacity.

[Cycle bounds](https://github.com/Hokma-edtech/correlation-negative-conjecture/blob/fe2fa5f17aab40e574c6bcdd9bc34e37cec9451d/CycleBounds.tex#L94-L146) · [Layered networks](https://github.com/Hokma-edtech/correlation-negative-conjecture/blob/fe2fa5f17aab40e574c6bcdd9bc34e37cec9451d/HighFugacity.tex) · [The obstruction](approaches.md#cycle-squares)

## Connection coefficients beyond small graphs

**21 December · Physics Commons submission**

Titov reports that the four-vertex connection covariance numerator has nonnegative coefficients if every component left after deleting the four marks has at most four vertices. The number of components is unrestricted. A second condition permits a vertex cover of at most five containing the marks.

[Statement and materials](https://github.com/OpenRSI-Foundation/physics-commons/issues/4507) · [Community review](https://github.com/OpenRSI-Foundation/physics-commons/issues/4589) · [Later extension](#a-cover-can-miss-all-four-vertices)

## An increasing event makes every edge less likely

**21 December · Hexagon**

Siyuan Li’s example on K₃,₂₀ disproves the Feder–Mihail property for uniform forests in general. The covariance with each edge is exactly −1/181548. The event involves every edge. The two-edge question remains open on general graphs.

[Li’s preprint](https://hexagonmath.org/2612.05100v1) · [What the example rules out](approaches.md#increasing-events)

## Matrix stability brings the factor to 81/80

**20 December · GitHub manuscript**

Bado’s computer-assisted argument bounds joint edge inclusion by 81/80 times the product of the individual probabilities. It improves 76/75 and supplies the method later used in the [28 December estimate](#a-tighter-factor-for-every-graph).

[Technical companion](https://github.com/Hokma-edtech/correlation-negative-conjecture/blob/fe2fa5f17aab40e574c6bcdd9bc34e37cec9451d/ForestCorrelations.tex#L203-L447) · [Comparison table](results.md#bounds)

## A quantitative bound from common cycles

**18 December · Community review**

For a pair of edges whose endpoints meet every edge of the graph, Zhang and Cui give a lower bound for the Rayleigh difference using cycles through the pair. They also identify the first small-weight term on arbitrary graphs.

[Review and derivation](https://github.com/OpenRSI-Foundation/physics-commons/issues/2660) · [Covered pairs](#when-the-marked-endpoints-cover-every-edge)

## A factor of 76 over 75

**17 December · Research note**

Bolívar Centeno reports a computer-assisted bound of 76/75 for every pair. Bado’s later 81/80 and the [28 December estimate](#a-tighter-factor-for-every-graph) improve this factor.

[First certificate](https://github.com/IgnacioBolivarCenteno/spanning-forest-negative-correlation/blob/31a60be8307f35b7ed4fd4574db30c3ce05c3bfc/forest-edge-bound-76-75/README.md) · [Bado’s argument](https://github.com/Hokma-edtech/correlation-negative-conjecture/blob/fe2fa5f17aab40e574c6bcdd9bc34e37cec9451d/ForestCorrelations.tex#L203-L447)

## Why the disjoint-edge construction fails

**16 December · AFTD research note**

AFTD reports a Lean proof that no rank-one positive semidefinite Hermitian pencil and real-linear map can satisfy both requirements of Purbhoo’s Lemma 6.1 for disjoint edges. This rules out that exact construction. Other uses of stability remain possible.

[AFTD · Statement and proof](https://rainwangphy.github.io/aftd-platform/blog/2026-12-15-op-3677/) · [The original criterion](https://arxiv.org/pdf/2612.21051v1#page=14)

## Every pair on a positively weighted wheel

**16 December · Preprint**

Yan Ru Pei gives a transfer-matrix proof of strict negative correlation between any two edges of a wheel. Every rim edge and spoke can have its own positive weight. An earlier Physics Commons note gives sharp bounds as spoke weights vary.

[Pei · Weighted wheels](https://peabrane.github.io/files/weighted-wheel-forests.html) · [Earlier bounds](https://github.com/OpenRSI-Foundation/physics-commons/issues/150) · [Bado · Uniform wheels](https://www.sciencedirect.com/science/article/abs/pii/S016771522600324X)

## A common weight on complete bipartite graphs

**16 December · Revised preprint**

For both parts of size at least two, Schubr gives an independent proof of strict negativity for every edge pair at every common positive weight. The paper credits Chen, Zhan, Wang and Tang with the earlier result. Allowing an independent weight on every edge would be a stronger statement.

[Schubr · Edition 2](https://research.luminaryoddities.org/LO-2026-0161/v/2) · [Cao and Fu · Unit weights](https://arxiv.org/pdf/2610.36749v1#page=2)

## When the marked endpoints cover every edge

**15 December · Lean formalization**

Bo Chen formalizes a covered-pair theorem. Delete the endpoints of the two marks. If the remaining vertices form an independent set, the marked covariance is nonpositive at positive weights. The [later four-vertex cover theorem](#four-vertices-can-cover-an-arbitrarily-large-graph) allows a cover unrelated to the chosen marks.

[Written argument, 13 December](https://github.com/OpenRSI-Foundation/physics-commons/issues/782) · [Lean declarations](https://github.com/bochencs/p63-arboreal-gas-rayleigh-lean4/blob/26bb5168e508828b360108d5e9bb32913ebc2992/P63/Graph.lean#L71-L91) · [Scope comparison](https://github.com/OpenRSI-Foundation/physics-commons/issues/1954)

## Joining networks across four endpoints

**15 December · Physics Commons submissions**

Titov treats disjoint marks with a separator in each exterior component touching all four endpoints. A second argument permits parallel mixtures of specified networks, including trees joining the four endpoints with two-terminal networks substituted for their edges. At positive weights a common cycle gives strict negativity under those hypotheses.

[Separating vertices](https://github.com/OpenRSI-Foundation/physics-commons/issues/1032) · [Linked paths and mixtures](https://github.com/OpenRSI-Foundation/physics-commons/issues/1068) · [Review](https://github.com/OpenRSI-Foundation/physics-commons/issues/2143)

## Two preprints on random spanning forests

**14 December · Project preprints**

One paper studies how connection events reinforce one another and gives a general edge factor of about 1.018781. The other proves the exact sign for all pairs once the weights grow sufficiently large in fixed proportion.

[Connectivity](https://hexagonmath.org/2612.02026v1) · [Large fugacity](https://hexagonmath.org/2612.02155v1) · [Read the campaigns](campaigns.md)

## When the two edges meet

**13 December · arXiv**

Kevin Purbhoo gives a proof of the sign for edges sharing a vertex at arbitrary nonnegative weights. The earlier star theorem of Chen, Zhan, Wang and Tang also gives this conclusion. Purbhoo’s stable-polynomial method also gives a factor of about 1.6952 for all pairs. The earlier 4/3 bound is tighter.

[Purbhoo · Theorem 1.2](https://arxiv.org/pdf/2612.21051v1#page=2) · [Theorem 1.3](https://arxiv.org/pdf/2612.21051v1#page=3) · [Star theorem](https://zenodo.org/records/23181238) · [Disjoint-edge obstruction](#why-the-disjoint-edge-construction-fails)

## A three-vertex inequality and a factor of 9/8

**11 December · Independent announcement**

J. Basdekis announced a covariance inequality for two connections sharing a vertex and a stronger three-terminal inequality. The [14 December connectivity paper](https://hexagonmath.org/2612.02026v1) credits both announcements and records the resulting bound of 9/8. This entry follows that attribution.

[Figshare record cited there](https://doi.org/10.6084/m9.figshare.35281558.v1) · [Subsequent bounds](results.md#bounds)

## Sixteen independently weighted edges

**11 December · Physics Commons submission**

Danilo Hernandez reports a certificate for every pair in the complete bipartite graph K₄,₄. All sixteen weights may vary independently and must be positive. The result is strict. A community review reports a correction to the reproduction log and gives a strictness criterion for minors.

[Certificate and argument](https://github.com/OpenRSI-Foundation/physics-commons/issues/533) · [Review](https://github.com/OpenRSI-Foundation/physics-commons/issues/1716)

## A sign in the random-cluster model

**11 December · arXiv**

Ferenc Bencs, Márton Borbényi and Péter Csikvári prove the incident-edge sign for the random-cluster law with 0 < *q* < 1 and one common positive edge weight. In a plane graph they also cover two edges on the boundary of the same face. The paper discusses the uniform forest and uniform connected-subgraph limits.

[Theorem 1.3 and discussion](https://arxiv.org/pdf/2612.19358#page=5) · [Theorem 4.7](https://arxiv.org/pdf/2612.19358v1#page=25) · [Why the model matters](approaches.md#changing-the-model)

## Six rows with column weights

**9–10 December · Physics Commons**

On a complete bipartite graph with two to six rows and at least two columns, Titov reports strict negativity when each column has its own positive weight. The marked weights can vary separately. A follow-up for four rows allows products of row and column factors, again with free marked weights.

[Column weights](https://github.com/OpenRSI-Foundation/physics-commons/issues/377) · [Four-row supplement](https://github.com/OpenRSI-Foundation/physics-commons/issues/150#issuecomment-7586051210)

## Sharp bounds on wheels

**3–5 December · Physics Commons**

One note fixes the positive rim weights and optimizes the forest Rayleigh difference over spoke weights. A supplement reports strict negative correlation for wheel edges in the random-cluster law with 0 < *q* < 1 and arbitrary positive activities. This wheel result is compatible with failures on other graphs.

[Forest bounds](https://github.com/OpenRSI-Foundation/physics-commons/issues/150) · [Random-cluster supplement](https://github.com/OpenRSI-Foundation/physics-commons/issues/150#issuecomment-7430303651)

## One graph, two different signs

**29 November · Hexagon**

Heng Guo exhibits positive edge covariance in a random-cluster model at small positive *q* and in uniform connected spanning subgraphs. On the same graph, the marked pair has strictly negative covariance under the forest measure throughout a specified two-level family of positive weights. The counterexample leaves the forest conjecture open.

[Guo · Preprint](https://hexagonmath.org/2611.01368v1) · [Forest calculation, Proposition 5.1](https://hexagonmath.org/pdf/2611.01368v1#page=19) · [Compare the laws](approaches.md#changing-the-model)

## Fixing the number of components

**26 November · Preprint**

Choose a uniform forest of the complete graph with exactly *k* components. Schubr reports nonpositive edge covariance for every admissible *n* and *k*, with strict negativity for 2 ≤ *k* ≤ *n* − 1. Tang and Zhang had obtained the sign for fixed *k* ≥ 2 and sufficiently large *n*. Conditioning on the component count changes the measure.

[Schubr · All sizes](https://research.luminaryoddities.org/LO-2026-0205/v/1) · [Tang and Zhang · Part II](https://arxiv.org/pdf/2603.10738#page=21)

## A factor of four thirds for all graphs

**3 November · arXiv**

Jonathan Leake and Anqi Li prove an upper bound of 4/3 times the product of the inclusion probabilities for two distinct edges. The forest application is Theorem 27 in a paper about spectral gaps.

[Theorem 27](https://arxiv.org/pdf/2611.05228v1#page=32) · [Later estimates](results.md#bounds)

## A common weight on complete graphs

**2 November · GitHub manuscript**

Yitzchak Shmalo gives a strict inequality for every pair in the complete graph on at least three vertices, with each forest weighted by *t* raised to its number of edges. The same positive *t* applies to all edges. Schubr also [credits an earlier result by Chen, Zhan, Wang and Tang](https://research.luminaryoddities.org/LO-2026-0064). The December update to Shmalo’s repository added a PDF link.

[Original theorem](https://github.com/yspennstate/kn-forest-negative-correlation/blob/dec01450a934363ae03fb767c94648010009b67c/paper/forests_kn.tex#L65-L70) · [Later vertex-product weights](#product-weights-and-three-terminal-attachments)

## Uniform forests on complete bipartite graphs

**27 October · arXiv**

Ying Cao and Houshan Fu prove strict pairwise negative correlation for uniform forests of complete bipartite graphs when both sides have at least two vertices. They also treat the distinct law on connected spanning subgraphs.

[Theorem 1.1](https://arxiv.org/pdf/2610.36749v1#page=2)

## A theorem for the whole star

**October · Preprint**

Chen, Zhan, Wang and Tang establish the strongly Rayleigh property for edges incident to a common vertex. It implies the pairwise comparison at that vertex. Schubr’s revised paper credits their earlier proof.

[Chen, Zhan, Wang and Tang](https://zenodo.org/records/23181238) · [Attribution in Schubr, edition 3](https://research.luminaryoddities.org/LO-2026-0160)

## A crossing probability and a covariance

**30 September · arXiv**

Recep Altar Çiçeksiz and Mohan Ravichandran delete the two marked edges. The normalized gap becomes the chance that both marks would join the same two different trees, minus the covariance of the two endpoint-connection events. They analyze the first two large-weight coefficients. The later [large-fugacity theorem](campaigns.md#one-scale) also covers simultaneous vanishing.

[Corollary 3.3](https://arxiv.org/pdf/2610.00549v1#page=9) · [Preprint](https://arxiv.org/abs/2610.00549v1)

## Uniform forests on complete graphs

**10 August · arXiv submission**

Anish Gupta proves the strict sign for every pair of distinct edges on every complete graph under uniform sampling, removing the earlier large-size restriction.

[Gupta · Theorem 1.2](https://arxiv.org/pdf/2609.26134v1#page=2) · [Submission history](https://arxiv.org/abs/2609.26134)

## About this review

This timeline covers direct progress on weighted and uniform forests, important obstructions and closely related connection questions. It draws on arXiv, Hexagon, GitHub, Physics Commons and public manuscript archives. Each entry links to the relevant statement or to a source that credits an earlier result.

A repository can contain a manuscript, checked algebra or a full formal proof. The descriptions follow the cited versions. This review did not rerun external code or independently certify the proofs. Unindexed work and later corrections may be missing.

[Return to the latest news](#news) · [Papers and sources](papers.md) · [Project archive](archive.html)
