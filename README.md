# Common Independent Sets in Graphs with Different Forbidden Cliques

[Article summary and original problem](https://littleproposition.github.io/01-manuscripts-in-preparation/mixed-off-diagonal-ramsey/) · [Direct PDF](https://littleproposition.github.io/01-manuscripts-in-preparation/mixed-off-diagonal-ramsey/common_independent_sets_mixed_cliques.pdf) · [Project notes](https://github.com/LittleProposition/01-manuscripts-in-preparation/blob/main/mixed-off-diagonal-ramsey/README.md)

**Manuscript:** *Common independent sets in $K_{s_1}$-free, $\ldots$, $K_{s_k}$-free graphs.*

[Read the PDF](./common_independent_sets_mixed_cliques.pdf) · [Read the LaTeX manuscript](./common_independent_sets_mixed_cliques.tex)

## Overview

This is a preliminary research manuscript on **multicolour off-diagonal Ramsey numbers**
$r(s_1,\ldots,s_k,t)$ for fixed integers $k\ge 1$ and
$s_1,\ldots,s_k\ge 3$.

The equivalent graph problem is to construct graphs
$G_1,\ldots,G_k$ on a common vertex set, where each $G_i$ is
$K_{s_i}$-free, while the union $G_1\cup\cdots\cup G_k$ has
a small independence number.

## Main result

Put $S=\sum_{i=1}^k(s_i-2)$.
The manuscript claims that for every fixed $k$, fixed
$s_1,\ldots,s_k\ge3$, and every $\varepsilon>0$, there is a
constant $c_{\boldsymbol{s},\varepsilon}>0$ such that
for all sufficiently large $t$,

$$
r(s_1,\ldots,s_k,t)\ge
c_{\boldsymbol{s},\varepsilon}
\frac{t^{S+1}}{(\log t)^{S+\varepsilon}}.
$$

Combined with the cited upper bound of He and Wigderson,
this gives the proposed logarithmic-exponent asymptotic

$$
r(s_1,\ldots,s_k,t)=
\frac{t^{S+1}}{(\log t)^{S+o(1)}}.
$$

Examples of the general formula include:

- The mixed three-colour Ramsey number
  $r(3,4,t)=t^4/(\log t)^{3+o(1)}$.
- The three-colour Ramsey number
  $r(4,4,t)=t^5/(\log t)^{4+o(1)}$.
- The four-colour Ramsey number
  $r(3,4,5,t)=t^7/(\log t)^{6+o(1)}$.

All the small clique sizes and the number of colours are **fixed**;
the statement does not address parameters growing with $t$.

## Relation to previous work

For each forbidden clique size $s_i\ge4$, the manuscript
uses Bradač's ordered flag digraph $D^*(s_i-1,q)$.
The external one-colour compression input is taken from
OpenAI's formalized *SharpLogRamsey* source, with the
corresponding dimension specialization.

The quoted compression theorem requires an orthogonal-rectangle
occupancy condition. The manuscript uses a rectangle-peeling
argument to remove that condition for the needed finite-cover
reduction. It then introduces projection-closed covering families
to carry the reduction through several colours.

For forbidden clique sizes $s_i=3$, the manuscript uses a
triangle-free independent-set counting result of
Andrades, Campos and Morris. The final upper bound
is attributed to He and Wigderson.

## Outline of the argument

1. **Ordered flag graphs.** Encode each $K_{s_i}$-free graph by
   a labelling into the projective flag digraph. Common independent
   sets become simultaneous forward independent tuples.
2. **Entropy upper bound.** Bound the entropy of a forward independent
   tuple in terms of $(s_i-1)m\log q$ and its covering complexity.
3. **External compression theorem.** Quote the selected-step theorem
   with its full occupancy and excess-cost hypotheses; specialize it
   to finite covering families.
4. **Rectangle occupancy removal.** Split inputs between
   concentrated rectangle lists and dispersed tuples, controlling
   entropy under adaptive subsequence selection.
5. **Triangle-free colours.** Use independent-set counts uniform
   over the lengths encountered during the induction.
6. **Multicolour induction.** Lower the covering-complexity level
   one colour at a time using projection-closed covers, ending
   in an entropy contradiction.

## External compression input

The manuscript cites a fixed version of the OpenAI formal source,
revision
[adc7f1241b42e322a6451854ab7e4b4c146bf78a](https://github.com/openai/math/tree/adc7f1241b42e322a6451854ab7e4b4c146bf78a/lean/OAI/Combinatorics/SharpRamsey).

The principal cited declaration is
[SelectedStep.lean: eventually_selected_step](https://github.com/openai/math/blob/adc7f1241b42e322a6451854ab7e4b4c146bf78a/lean/OAI/Combinatorics/SharpRamsey/Marking/SelectedStep.lean).
Related entropy-cost bounds are cited from
[ExcessCost.lean](https://github.com/openai/math/blob/adc7f1241b42e322a6451854ab7e4b4c146bf78a/lean/OAI/Combinatorics/SharpRamsey/Marking/ExcessCost.lean).

## Keywords and related searches

Mixed off-diagonal Ramsey numbers; multicolour Ramsey numbers; multicolor Ramsey numbers; generalized Ramsey numbers; multicolour off-diagonal Ramsey theory; Ramsey numbers with different forbidden cliques; asymmetric Ramsey numbers; common independent sets in graphs with different forbidden cliques; common independent sets in K_s-free graphs; union of clique-free graphs; independence number of the union of K_s-free graphs; fixed small cliques; triangle-free graphs; K4-free graphs; K_r-free graphs; r(s1,...,sk,t); r(s1,s2,t); r(3,t); r(4,t); r(3,3,t); r(3,4,t); r(4,4,t); r(3,4,5,t); mixed three-colour Ramsey numbers; logarithmic exponent; sharp logarithmic Ramsey bounds; t^(S+1)/(log t)^(S+o(1)); He–Wigderson (He and Wigderson); *Multicolor Ramsey numbers via pseudorandom graphs* (arXiv:1910.06287); Bradač (Bradac), *Off-diagonal Ramsey numbers* (arXiv:2605.28793); ordered flag digraphs D*(s-1,q); projective flag graphs; pseudorandom graphs; projective geometry; Andrades–Campos–Morris; independent set counting; OpenAI SharpLogRamsey; selected-step theorem; orthogonal rectangles; rectangle occupancy; rectangle peeling; entropy compression; Shannon entropy; projection-closed covering families; SYnThesis-416 Off-Diagonal-Ramsey-Bounds; probabilistic combinatorics; extremal graph theory.

## AI assistance

This manuscript was produced using models in the GPT-6 series.
The author is currently working to understand the proof in detail
and aims to prepare a formal research paper. Since our proof relies
on a black-box result from OpenAI, the author also plans to rewrite
the proof of that result in a human-readable form. As a result,
the preparation of the formal paper may take some time.

## Related work

Shortly after the initial release of this manuscript,
[SYnThesis-416](https://github.com/SYnThesis-416/Off-Diagonal-Ramsey-Bounds)
independently obtained a similar result and further improved our
lower bound by replacing the additional factor $(\log t)^\varepsilon$
in the denominator with $(\log\log t)^S$.

Moreover, when $s_i\in\{3,4\}$ for every $i\in[k]$,
SYnThesis-416 determined the Ramsey numbers up to a constant factor,
providing an elegant unification and extension of the recent results of
[Andrades, Campos and Morris](https://arxiv.org/abs/2609.28455),
[Shangguan](https://arxiv.org/abs/2612.25127),
and [Chen](https://arxiv.org/abs/2612.25670).
