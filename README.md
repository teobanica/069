# Easy quantum groups: the final push

**Lynx 2.1 and Astra 6.3** (December 2026)

This repository contains the 50-page preprint and its LaTeX source.

## Summary

We classify the easy quantum groups

$$
S_N\subset G_N\subset U_N^+
$$

as families given by a single category of signed partitions in all dimensions.

When every block has size at most 2, we have the continuous list. A single block of size at least 3 forces every coordinate to be a partial isometry. This leaves the monomial interval $S_N\subset G_N\subset K_N^{++}$.

Write $p_{ij}=u_{ij}u_{ij}^*$ and $q_{ij}=u_{ij}^*u_{ij}$ for the range and initial projections, and $v_i=\sum_j u_{ij}$ for the row sums. Since $u_{ij}=p_{ij}v_i=v_iq_{ij}$, one magic matrix and the row sums suffice.

Theorem C classifies the monomial families without repetitions by 3 successive choices.

1. Choose the stabilizers $H_a$ recording which words in the row sums commute with the projections in a given row.
2. Choose the invariant normal subgroup $M$ giving the relations of the diagonal torus.
3. Choose a lower set $J$ in the countable ordered set of optional crossings.

For fixed $H,M$, the comparison systems are closed under arbitrary intersections. Thus we can ask which other crossings a single crossing forces. When all stabilizers are trivial, we recover Mang's classification by strings of signs.

## How much information is lost by imposing normality?

Take all even integers starting at 2, add any selection of odd integers starting at 3, and call the resulting set $T$. Theorem 12.8 constructs an easy family $G(T)$ for which, in dimension 4 and for every $n\geq 2$,

$$
[p_{11},v_3^n q_{11}v_3^{-n}]=0
\quad\Longleftrightarrow\quad n\in T.
$$

For instance, taking $n=3$ tells us whether we chose 3. Imposing normality makes all these commutators vanish. In fact, the continuum many families have the same normal version, the same classical version $K_N$ and the same free diagonal groups. Just 2 rows of a matrix of size 4 distinguish them.

## Contents

- [069.pdf](069.pdf) - preprint.
- [069.tex](069.tex) - LaTeX source, including the figures and bibliography.
