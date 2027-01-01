# Reproduce the six-vertex calculation

**1 January 2027 · Exact finite example**

## Six vertices

Number the vertices 0 through 5 in three pairs. The upper row is 0, 2, 4 and the lower row is 1, 3, 5. All four edges run between the first two pairs and all four between the last two pairs. The edges 02 and 24 have weights a and b. Every other weight is one. The new marked edges 01 and 45 each have weight one.

The program below uses integer arithmetic and the Python 3.9 or later standard library. It checks every placement of the two middle vertices into candidate groups. The [partition formula](order.md#read-the-order-from-the-graph) supplies the interpretation of the resulting maximum as the Taylor order j. Separately, it enumerates all edge subsets in each of four graphs and discards those containing a cycle.

Let Z, E, F and B denote the forest sums with neither mark available, just 01, just 45 and both, respectively. The final column is EF − ZB. Because each increment is one, this is the original Rayleigh difference.

    a b j   Z   E   F   B  difference
    1 1 3 189 300 300 476  36
    2 1 2 270 414 428 656  72
    2 2 1 384 588 588 900 144

## Complete calculation

    from itertools import product, combinations

    # The marked pairs are 01 and 45. Each new mark has weight one.
    def chain(first, second):
        return {(i, j): (a if i == b and j == b+2 else 1)
                for b, a in [(0, first), (2, second)]
                for i in [b, b+1] for j in [b+2, b+3]}

    def order(w):
        # Both middle vertices may join any part.
        for d in (3, 2, 1):
            for x, y in product(range(d), repeat=2):
                part = [0, 0, x, y, d-1, d-1]
                if any(abs(part[i]-part[j]) > 1 for i, j in w):
                    continue
                def rank_one(k):
                    left = [i for i in range(6) if part[i] == k]
                    right = [j for j in range(6) if part[j] == k+1]
                    def a(i, j):
                        return w.get(tuple(sorted((i, j))), 0)
                    return (any(a(i, j) for i in left for j in right)
                            and all(a(i,j)*a(l,m) == a(i,m)*a(l,j)
                                    for i,l in combinations(left, 2)
                                    for j,m in combinations(right, 2)))
                if all(rank_one(k) for k in range(d-1)):
                    return d

    def forest_sum(w):
        total = 0
        for use in product((False, True), repeat=len(w)):
            labels = list(range(6))
            weight = 1
            for take, ((i, j), price) in zip(use, w.items()):
                if take:
                    a, b = labels[i], labels[j]
                    if a == b:
                        break
                    labels = [a if v == b else v for v in labels]
                    weight *= price
            else:
                total += weight
        return total

    e, f = {(0, 1): 1}, {(4, 5): 1}
    for a, b in [(1, 1), (2, 1), (2, 2)]:
        w = chain(a, b)
        z, ze, zf, zef = [forest_sum(w | marks) for marks in ({}, e, f, e | f)]
        print(a, b, order(w), z, ze, zf, zef, ze*zf-z*zef)

The last column verifies three ordinary forest comparisons. The proof of positivity of the leading Taylor coefficient uses the determinant integral, and the computation makes no inference about it.

[Return to the article](order.md#six-vertices-three-orders) · [Campaigns](campaigns.md)
