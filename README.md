# KGW · Random spanning forests

**The weighted Kahn–Grimmett–Winkler conjecture is open.** If one edge belongs to a random spanning forest, can a second edge become more likely?

[Read the illustrated introduction](index.html) · [News](news.md) · [Results](results.md) · [Failed approaches](approaches.md) · [Campaigns](campaigns.md) · [Papers](papers.md)

## Research notes for 1 January 2027

Two questions connect the latest results. When the first derivative vanishes, can a graph tell us which derivative to try next? When a variance bound holds for every score, what does it tell us about two distinct edges?

- [How many derivatives before the sign appears?](order.md) Find the exact order by grouping vertices. [Check a six-vertex example](examples.md).
- [What would a counterexample look like?](cuts.md) A rank-one cut in a smallest failure needs at least three contacts on each side and at least four on one.
- [From random components to electrical currents](components.md) A one-edge graph explains the sharp factor two. A triangle shows how cycle periods control fluctuations in energy.

[Browse 21 claims and 14 exclusions](records.md) · [Review status](records.md#january-research-records)

These project notes describe work in progress. The two earlier preprints and their formalizations are listed under [Papers](papers.md).

<a name="literature-through-30-december-2026"></a>

## Literature through 1 January 2027

[Grenfell’s matching test](news.md#a-matching-test-for-one-marked-edge) gives the sign for one edge against every other edge. [Nie’s minimum-cut condition](news.md#a-minimum-cut-that-works-for-every-pair) covers every pair. Both results are reported in preprints.

[Browse the 53 dated updates](news.md) or [compare the reported bounds](results.md#bounds). News distinguishes recent submissions, revised manuscripts and formalizations of earlier work.

## Search the project archive

[Open all 3,760 records](archive.html) · [Reader’s guide](guide.html) · [Numbered claims](archive.html#claims) · [Failed approaches](archive.html#exclusions) · [Earlier results and corrections](archive.html#earlier)

The archive includes research summaries, open questions and later corrections. Some records overlap. Earlier status labels may have changed. The numbers count entries, not theorems. Search and filters run locally. Without JavaScript, each entry can still be opened on the same page.

## A triangle in seven forests

Give the three edges of a triangle equal weight one. Its forests are the empty set, the three single edges and the three pairs. A chosen edge *f* appears in three of the seven forests. Of the three forests that contain a different edge *e*, only one contains *f*. Conditioning lowers the probability from **3/7** to **1/3**.

## The conjecture

Take a finite loopless multigraph. Give each labelled edge its own positive weight. A forest is any acyclic edge set on the full vertex set, including isolated vertices. The empty forest counts. Trees have no distinguished root. A pair of parallel edges forms a cycle of length two.

Give a forest weight equal to the product of its edge weights, then divide by the sum of these products over all forests. Write *p*<sub>e</sub> for the probability of including *e* and *p*<sub>ef</sub> for the probability of including both *e* and *f*. The conjecture says that for every distinct pair,

> *p*<sub>ef</sub> ≤ *p*<sub>e</sub> *p*<sub>f</sub>.

The inequality allows equality. On an acyclic graph the choices of distinct edges are independent. See [the precise polynomial form](results.md#the-sign-test) and [the original formulations](papers.md#origins).

## Two starting points

- [Connections between vertices](https://hexagonmath.org/2612.02026v1) can reinforce each other. The same paper uses that structure to bound the joint inclusion of two edges.
- [Scaling all weights together](https://hexagonmath.org/2612.02155v1) gives the exact sign above a threshold that can depend on the graph and on the initial weights.

## Reading this edition

This edition covers the project records and the literature survey through 1 January 2027. The new notes link to the project archive. The literature survey links to public sources. The archive includes research that has yet to appear in a paper. For local reading, extract the complete ZIP and open **index.html**. The articles work offline. Following references to papers and repositories requires a connection.

The two project preprints credit Astra, Claude and Carbon, directed by Igor Kortchemski. See [Papers](papers.md) for publication records, licences and formalizations.
