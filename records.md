# January research records

The project added 21 claim records and 14 exclusions on 1 January 2027. The weighted conjecture remains open. The numbers identify records. Some records describe reductions or failed proposals.

[Determinant order](order.md) · [Smallest failures](cuts.md) · [Variance and energy](components.md) · [Worked example](examples.md)

**Reading the labels.** Reviewed arguments received a separate mathematical check within the project using AI systems from the same model family. The readers had access to the claims and proofs. These summaries have no peer review or formal verification attached. A reviewed reduction can still have an open hypothesis. Items awaiting further review record the original derivation. An exclusion concerns only the test named in it.

[Claims](#claims) · [Exclusions](#exclusions) · [Search all records](archive.html)

## Claims

### C-1657

**Three directions suffice at three terminals**

Reviewed reduction · [Archive entry](archive.html#C-1657)

For the joint vertex and edge score comparison of [C-0971](archive.html#C-0971), there is an equivalent universal test on the plane of three terminal coordinates whose sum is zero. Testing the three differences of coordinate vectors suffices when all graphs and scores are allowed. The converse adds private leaves to vary the terminal scores. The sign of the comparison is open.

### C-1658

**A sharp bound for sums over forest components**

Reviewed result · [Archive entry](archive.html#C-1658)

Give each nonempty connected vertex set B a real score h(B). The variance of the sum of the scores over the random trees is at most twice the minimum expected sum of squared residuals when each h(B) is fitted by a sum of fixed vertex scores over B. The best universal factor is two. The covariance operator in the component intensity inner product has spectrum in [0,2), with kernel precisely the additive vertex scores. See [C-1670](#c-1670) for the remaining mixed sign.

### C-1659

**Cycle periods control the variance of electrical energies**

Reviewed result · [Archive entry](archive.html#C-1659)

Put a real increment on each oriented edge, changing sign on reversal. On each induced component minimize the weighted sum of squared errors in fitting potential differences to these increments. Twice the variance of the sum of these minima is bounded by the sum over edge sets with exactly one cycle of their weights times the fourth power of the increment around the cycle, divided by the forest sum. A decomposition into nonnegative terms also works for vector increments tested by the square of a real symmetric quadratic form of either signature.

### C-1660

**Comparing a global fit with separate fits on cuts**

Reduction · further review pending · [Archive entry](archive.html#C-1660)

For the fit of [C-1658](#c-1658), consider each connected set U separately. Fit a vector on U with total h(U), minimizing the two squared errors on each connected bipartition, weighted by the product of the two tree sums divided by the tree sum on U. At ordinary forest weights the conjectured bound on the global error is the expected sum of these local minima over the random components. At universal scope this is equivalent to a quadratic inequality involving only two-tree and three-tree partitions. The sign remains open. See [E-1102](#e-1102).

### C-1661

**Three-forest inequality with signed vertex weights**

Derivation · further review pending · [Archive entry](archive.html#C-1661)

On a connected network with at least two vertices let rₑ be effective resistance across e and set xᵢ = 1 − ½ Σ wₑrₑ over edges incident to i. Let Φⱼ be the sum over j-tree forests of the forest weight times the sum over components B of the squared sum of the xᵢ in B, divided by the spanning tree sum. Then Φ₁ = 1 and Φ₂² > Φ₃. This covers the directions with exact local fits in the three-part test of [C-1660](#c-1660).

### C-1662

**Price derivatives when the leading coefficient vanishes**

Derivation · further review pending · [Archive entry](archive.html#C-1662)

Fix a connected weighted support and use prices w/q with q tending to zero from above. For two inverse matrices, one built from vertex connectivity and one from joint vertex and label scores, the leading price derivatives are positive semidefinite. On the nullspace of each leading derivative the next coefficient is also positive semidefinite. For the label matrix it is a squared norm of a commutator on the cycle space. Further simultaneous zeros and the sign at arbitrary positive prices remain open. See [E-1103](#e-1103).

### C-1663

**Four limits on strengthening the component arguments**

Exclusions · [Archive entry](archive.html#C-1663)

[E-1100](#e-1100) through [E-1103](#e-1103) test voltage compensation, a finite projection iteration, a local discount and an extension from diagonal tests to general currents. Each rules out the stated strengthening only. The original edge comparison remains open.

### C-1664

**First nonzero term in the determinant exponent**

Reviewed result · [Archive entry](archive.html#C-1664)

Compare two positive labelled additions by the log ratio of the two singly increased sums to the base and doubly increased sums. The determinant exponent is θ − ½ with normalization giving the forest sum at θ = 1. Without a common cycle in the augmented support the comparison vanishes for θ > −½. Otherwise it starts with cθʲ with c > 0 and 1 ≤ j ≤ ⌊n/2⌋ on n vertices. Parallel labels form a two-edge cycle. The bound is sharp. This extends [C-0567](archive.html#C-0567) to all vanishing lower orders. The interval of positivity near zero depends on the input.

### C-1665

**The derivative order counts successive rank-one cuts**

Reviewed result · [Archive entry](archive.html#C-1665)

In the common-cycle case of [C-1664](#c-1664), j is the largest possible number of ordered nonempty vertex parts. Put both ends of the first mark in the first part and both ends of the second mark in the last. No edge may skip a part. Between each two consecutive parts the matrix of aggregate crossing weights must have rank one. One part is allowed. Only the background weights matter for this order, once the two added labels are specified.

### C-1666

**Restrictions on a smallest counterexample across a rank-one cut**

Reviewed necessary conditions · [Archive entry](archive.html#C-1666)

Suppose a strict failure has as few vertices as possible. On every nonzero rank-one cut separating the two marks, each side needs at least three vertices incident to a crossing edge. If one side has exactly three, they avoid both ends of its mark and the probability that all three are connected on that side must decrease when the mark is forced. The other side then needs at least four contacts. For the order j in [C-1665](#c-1665) this gives n ≥ 1 + ⌊7j/2⌋ when j ≥ 2. It gives no bound at j = 1.

### C-1667

**A finite chi-square mixture at a rank-one cut**

Reviewed identity and reduction · [Archive entry](archive.html#C-1667)

Give the vertices of one side nonnegative masses summing to one, positive at m sites. The reciprocal of the scalar in the cut integral has a mixture of chi-square laws with 3 + 2j degrees of freedom, 0 ≤ j < m. To obtain the mixing weights, add weight r times the product of the endpoint masses on each pair. Sum over forests the forest weight times the sum of cubed component masses. Multiply its coefficient of rʲ by (2j+1)!! and divide by the original forest sum. Comparing successive tails after forcing a mark gives open sufficient tests. See [E-1107](#e-1107).

### C-1668

**Exact weights for successive tail comparisons**

Reduction · further review pending · [Archive entry](archive.html#C-1668)

Suppose crossing weights are uᵢvⱼ and one mark lies within each side. On side A assume the ordinary sign for its mark against each added edge of weights r uᵢuⱼ at every r ≥ 0. Then the full Rayleigh difference divided by the squared unmarked sum is a nonnegative weighted sum of successive drops in the ratios of forced to original unnormalized tails on B from [C-1667](#c-1667). The weights are positive if the ratio of forced to original forest sums on A varies with r. A negative total would require an adverse comparison on each side under the smaller-graph hypotheses.

### C-1669

**Varying two sets of incident weights**

Reduction · further review pending · [Archive entry](archive.html#C-1669)

Treat the endpoints of one mark as poles. On complete positive backgrounds after removing the direct pole bundle, a calibrated comparison with a fixed hidden diagonal is separately concave in two arm displacements along a signed two-site direction. Its four corner values give a sufficient averaged bound for disjoint marks. Each corner omits at least two classes of connecting edges. The averaged inequality is open. See [E-1110](#e-1110) for a different proposed extension.

### C-1670

**One mixed component comparison would suffice**

Reduction · further review pending · [Archive entry](archive.html#C-1670)

Remove the marked labels. For each prospective pair fit the indicator that a component contains both endpoints as in [C-1658](#c-1658). Write R for the Gram matrix of the residuals and X for the pair connectivity indicators. The matrix A = 2R − Cov(X) is positive semidefinite. Nonnegativity of its individual entries on every graph would imply KGW by series replacement. If K is the normalized Rayleigh difference and B = K − A, even K ≥ −cₙ times the absolute value of B entry by entry would suffice for finite nonnegative constants with the lower limit of their nth roots below two. The required entrywise comparison remains open.

### C-1671

**A weighted sum of edge differences along a star**

Derivation · further review pending · [Archive entry](archive.html#C-1671)

Add a new vertex with arm weights t cᵢ, where t > 0 and cᵢ ≥ 0, to an arbitrary weighted graph. For a fixed arm, sum the ordinary Rayleigh differences against all horizontal pairs ij with multipliers cᵢcⱼ. This sum is nonnegative, and positive if every cᵢ is positive and there are at least two original vertices. The same vector specifies the arm weights and horizontal multipliers. Individual horizontal comparisons remain open.

### C-1672

**Correlation at a first failing support size**

Reviewed estimate · [Archive entry](archive.html#C-1672)

If a first failure occurs by number of labels, the uniform asymptotic upper estimate on the positive Pearson correlation of the two inclusion indicators is (441/5000 + o(1))/m with m unmarked labels. This concerns a size-minimal failure. It gives neither a finite-size sign nor a uniform multiplicative factor for joint inclusion on arbitrary graphs.

### C-1673

**Strict derivatives at a perturbed maximum**

Reviewed necessary conditions · [Archive entry](archive.html#C-1673)

Minimize the number of labels including the marks, or first the cycle rank including them and then the label count. For a failing support of that kind a small positive perturbation by squared insertion probabilities has an interior maximizing failure. At such a maximum both ratios of the singly forced forest sums to the free sum decrease strictly in each ordinary price. The strict curvature assertion uses the perturbation.

### C-1674

**Sharp spectral gap for resampling parallel classes**

Reviewed result · [Archive entry](archive.html#C-1674)

For a finite nonempty loopless matroid with positive weights, assign rate one to each cell consisting of an independent set F and its extensions by one element from a single parallel class after contraction of F. Resample within that cell proportionally to weight. The positive generator has spectral gap one with multiplicity equal to the number of elements. For graphs each class joins one pair of adjacent forest components. This gives a variance bound for arbitrary functions of the forest. See [E-1113](#e-1113).

### C-1675

**Observing several trees attached to a graph**

Reviewed result · [Archive entry](archive.html#C-1675)

Attach finite weighted trees to any host by placing their leaves at prescribed sites, with repetitions allowed. Observe the roots in the ordinary unrooted forest law. Let D be the matrix indicating which roots are connected. For each tree put on the diagonal of C its probability of missing the leaves when all its leaves are identified in that tree alone. The expected determinant of Y + D − C is real stable in the symmetric matrix variable Y and strictly positive for positive definite Y.

### C-1676

**Path length and near-critical boundary trees**

Reviewed result · [Archive entry](archive.html#C-1676)

Let P be the vertex list of the forest path from a to b, empty if disconnected. For a set U, its expected number of visits is at most Pr(a ∼ b)^(1/3) times the two-thirds power of the sum over v in U of √(1+dᵥ) Pr(a ∼ v), where dᵥ is weighted degree. For finitely many disjoint forward (D−1)-ary trees of depth R at weight (1+δ)/(D−2), D ≥ 3, δ decreasing to zero and δR tending to infinity, one random array represents the subsequential limits of all exact root partition probabilities without singletons after division by δ to the number of observed roots. The needed fourth-order error bound remains open.

### C-1677

**Ten obstructions to stronger inequalities**

Exclusions · [Archive entry](archive.html#C-1677)

[E-1104](#e-1104) through [E-1113](#e-1113) concern deletion, single-edge changes, survival, mixture coefficients, polynomial tests, covariance projections, calibration, exponent ranges, mass perturbations and observation times. None gives a negative Rayleigh difference for the original labelled forest problem.

## Exclusions

### E-1100

**Dropping part of the induced voltage correction**

Disproved strengthening · [Archive entry](archive.html#E-1100)

On nine vertices use weights 4, 2, 2, 1, 1, 1, 1 on 05, 52, 57, 12, 17, 04, 14 and the same list on 86, 62, 67, 32, 37, 84, 34. Multiply all by a common positive scale. For probes 01 and 83, omitting any fixed positive fraction of the voltage correction when merging the induced components fails at sufficiently large scale, in either order. The original Rayleigh difference stays positive at every scale.

### E-1101

**Stopping the projection iteration after a fixed number of steps**

Disproved strengthening · [Archive entry](archive.html#E-1101)

Let N be the component covariance operator of [C-1658](#c-1658), D = I − N and T = D(I + D)/2. In approximating A of [C-1670](#c-1670) by testing (I + D)(I − Tʲ) on the component pair indicators, every fixed j ≥ 1 gives a negative mixed entry for marks 01 and 23 on one nine-vertex family at sufficiently large scale. The threshold may depend on j. This test leaves the limit at fixed prices open.

### E-1102

**A two-vertex discount on a triangle**

Disproved strengthening · [Archive entry](archive.html#E-1102)

Consider the local error comparison in [C-1660](#c-1660). For two forest blocks with crossing weight c, discount their contribution by 2c/(1 + 2c). On a triangle with weights 1, 1, 2 the matrix of twice the resulting slack on the three pair indicators has determinant −2/67528125. This rules out the discount even though it is exact on two vertices.

### E-1103

**Extending a diagonal calculation to all pairs of currents**

Disproved strengthening · [Archive entry](archive.html#E-1103)

On the unit complete graph on vertices 0 through 5 let v and z be unit currents around triangles 235 and 345. For the symmetric matrix vzᵀ + zvᵀ, doubling weight 01 gives a decrease of −1/324 in the uncorrected cut expression in the derivation of [C-1662](#c-1662). The omitted product contributes +1/324. On disjoint cycles 023 and 145 this matrix pairs to one, impossible for an edge diagonal. The original label tests retain the nonnegative sign.

### E-1104

**Adding a fixed multiple of the edge comparison to the deletion term**

Disproved strengthening · [Archive entry](archive.html#E-1104)

For the component covariance operator N, the mixed entry of N(2I − N) on two pair indicators can be negative even after adding any fixed multiple of the normalized ordinary Rayleigh difference. A six-vertex family has strictly positive ordinary difference throughout the scaling range. The matrix A of [C-1670](#c-1670) is a different test.

### E-1105

**Convex order under a single horizontal weight change**

Disproved strengthening · [Archive entry](archive.html#E-1105)

On three vertices with equal unit masses give edges 02 and 12 weight one. Increasing the weight of 01 from zero lowers the spectral expectation at vertex 2 of the positive part of y − 11/20 for small positive increments. This leaves intact the simultaneous change along the prescribed profile in [C-1671](#c-1671).

### E-1106

**Survival from a fixed starting site**

Disproved strengthening · [Archive entry](archive.html#E-1106)

On the path a, b, v with positive scores 100000, 1/1000000, 1 start at b. Keep the first edge at weight one and increase the second weight from one to four. At time three the survival probability in the auxiliary walk decreases by more than 0.000805. This excludes a comparison at every starting site and time.

### E-1107

**Ordering individual mixture coefficients**

Disproved strengthening · [Archive entry](archive.html#E-1107)

Give three isolated vertices masses in the proportions 1, 1, 10. Forcing the pair of equal masses increases the forced to original coefficient ratio between indices zero and one in [C-1667](#c-1667). This contradicts the proposed order on individual coefficients. The comparisons of cumulative tails remain open.

### E-1108

**Coefficient signs in two Hermite comparisons**

Disproved strengthening · [Archive entry](archive.html#E-1108)

On the path 0–1–2–3 give successive edges weights 3, 1, 3 and vertices masses 1, 0, 0, 1. Observe vertex 1 and probe 02. The two polynomials obtained by clearing denominators in the Hermite tests have coefficients −4 at degree one and −8 at degree two, respectively. Both polynomials are positive on the nonnegative axis.

### E-1109

**A negative diagonal in a projected inverse covariance**

Disproved strengthening · [Archive entry](archive.html#E-1109)

On vertices 0 to 6 give 13, 15, 25, 34, 45 weights 20, 60, 20, 20, 20. The weights from 0 to vertices 1 through 5 are 1950, 1950, 98, 18, 20 and those from 6 are 50, 50, 2, 2, 0. Give 06 weight 10¹². For probe 12 the proposed projected inverse covariance at coordinate 6 lies strictly between −617 and −616 after multiplication by 10⁴². The ordinary difference for 06 and 12 is positive.

### E-1110

**A whole-line test with one shifted diagonal**

Disproved strengthening · [Archive entry](archive.html#E-1110)

On the path i–b–j with edge weights 1 and 1/16, masses 0, 1/4, 1/4 and shift 15/8 at b, the calibrated expression is −16/5265. Retaining the proposed square still fails. All three original coordinate gaps are positive. The corresponding restriction to the negative half-line remains open. See [C-1669](#c-1669) for a separate calibration.

### E-1111

**Extending gamma averaging to arbitrary exponents**

Disproved outside the target interval · [Archive entry](archive.html#E-1111)

For independent unit-rate gamma weights on a five-vertex example, the mixed log derivative becomes positive at sufficiently large scales λ with exponent θ = λ + 1/2. The ordinary forest difference is strictly positive on the same ray. This example does not test the interval from zero to one in [C-1664](#c-1664).

### E-1112

**Monotonicity in a single contact mass**

Disproved strengthening · [Archive entry](archive.html#E-1112)

Start with edge 12 of weight 1/2, probe 01, observer 2 and profile (1/2, 3, t). Add all pair weights given by products of the masses and weight each forest by the squared mass of the observer’s tree. The right derivative at zero of the ratio of forced to original sums is 154/5329 > 0. The proposed decrease fails. The integrated comparison remains open.

### E-1113

**Every exponential observation rate for the resampling chain**

Derivation · further review pending · [Archive entry](archive.html#E-1113)

For every fixed rate above two there are simple bipartite graphs with unit weights on which the inclusion probability for two marks observed at an independent exponential time lag is strictly below the simultaneous inclusion probability. Both are below the product of the marginals. The spectral gap in [C-1674](#c-1674) survives this obstruction.

[Back to claims](#claims) · [Back to exclusions](#exclusions) · [Campaigns](campaigns.md)
