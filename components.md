# From random components to electrical currents

A forest can have many trees. Give each tree a score that depends on its vertex set, and add up those scores. How much can the total fluctuate? A sharp answer starts with a surprisingly simple way to predict the score of a tree.

**1 January 2027 · Project research note · Reviewed variance inequalities**

## A single fit across all forests

Write h(B) for the score of a component with vertex set B. Choose a number zᵢ for each vertex before sampling the forest. Predict h(B) by z(B), the sum of those numbers over B. Add the squared prediction errors over the trees, take the expectation, and minimize over z. Call that minimum R(h).

> Var(Σ<sub>B</sub> h(B)) ≤ 2 R(h).

The same vertex values must work across all possible forests. This matters because the sum of the predicted scores is always the fixed number Σᵢ zᵢ. Only the residuals can contribute to the variance.

The inequality holds for every finite weighted graph, including graphs with parallel edges and arbitrary positive weights. It also holds with a positive weight q per component, since this simply divides every edge weight by q after normalization.

## Why the factor is two

Take two vertices with just one edge. Give the two-vertex tree score one and each singleton score zero. Let p be the probability that the edge is present. The total score is a Bernoulli variable of variance p(1 − p).

By symmetry the best vertex values are equal. For a common value z the error is

> p(1 − 2z)² + 2(1 − p)z².

Minimizing gives z = p/(1 + p) and R = p(1 − p)/(1 + p). The ratio of variance to R is **1 + p**. It approaches two as the weight grows.

| Edge weight | Inclusion probability p | Variance divided by R |
|---|---|---|
| 1 | 1/2 | 3/2 |
| 3 | 3/4 | 7/4 |
| 99 | 99/100 | 199/100 |

## A second way to control fluctuations

Choose a direction for every edge and assign it a real increment. Traversing an edge backwards reverses its increment. For each forest component, take **all** graph edges between its vertices, including unused edges. Choose vertex potentials to minimize the sum of the edge weights times the squared differences between the increments and the potential drops. Let D be the sum of these minimum energies over the components.

Potentials can fit any increments on a tree. Around a cycle, however, potential drops must sum to zero. Call the signed sum of the prescribed increments around the cycle its *period*.

> Twice the variance of D is at most the sum, over edge sets with exactly one cycle, of the edge-set weight times the fourth power of the cycle period, divided by the forest sum Z.

The cycle can be in any component. Reversing its orientation preserves the fourth power. The proof first compares the energy before and after splitting a component into two. A determinant expansion tracks the periods. A variance inequality for resampling the forest then converts the split estimate to the displayed bound.

## A triangle you can check by hand

Give every edge of a triangle weight one and orient them cyclically. Prescribe increment one on a single edge and zero on the others. In each of the three connected forests the induced graph is the full triangle. The residuals sum to one around it, so their squared sum is at least 1/3, attained by equal residuals. Every disconnected forest has energy zero.

Thus D is 1/3 with probability 3/7 and zero otherwise. Its variance is 4/147. The only edge set with a cycle is the whole triangle. Its period is one, giving **8/147 ≤ 1/7**.

## Why this leaves a mixed sign open

Remove the marks and let Xₑ indicate that the ends of *e* are connected. This is a sum over components of the indicator that a component contains both endpoints. Fit each such indicator by vertex values as above. Write R(e,f) for the expected sum of the products of the two residuals over the components.

Applying the variance theorem to all linear combinations shows that the matrix with entries

> A(e,f) = 2 R(e,f) − Cov(Xₑ, X<sub>f</sub>)

is positive semidefinite. A separate [series reduction](records.md#c-1670) would give KGW if every mixed entry A(e,f) were nonnegative on every graph. That reduction awaits separate review. Matrix positivity alone leaves a real gap. For instance the matrix with diagonal entries 1 and both off-diagonal entries −1 has quadratic form (x − y)².

For four distinct endpoints the normalized Rayleigh difference itself equals the probability of the two crossed pairings in separate trees minus Cov(Xₑ, X<sub>f</sub>). This identity follows by inserting the two labels. Both insertions are possible separately, but impossible together, precisely in the two crossed configurations. It explains why a comparison for two different scores is central.

[Variance and energy records](records.md#c-1658) · [Resampling spectral gap](records.md#c-1674) · [Campaigns](campaigns.md)
