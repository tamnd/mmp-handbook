---
title: Effective birationality and bounded families
nodes: []
sources: [HM06, Tak06, Tsu06, HMX13, HMX18, Kol96, Har92, Bom73]
reads_with: [HM06:1, HMX18:1, Kol96:I]
requires: [1.3, 2.5, P5.1, P7.7, P8.1]
level: advanced
kind: theorem
status: drafted
drafted_by: writer@claude-opus-5-5
reviewed_by: []
---
## Effective birationality and bounded families

### Statement

**Definition 12.2.19 (bounded families).** Let $\mathcal{X}$ be a set of projective varieties over $k$.

1. $\mathcal{X}$ is *bounded* if there are a scheme $T$ of finite type over $k$ and a projective morphism $Z \to T$ such that every $X \in \mathcal{X}$ is isomorphic to the fibre $Z_t$ over some closed point $t \in T$.
2. $\mathcal{X}$ is *birationally bounded* if there is such a $Z \to T$ such that every $X \in \mathcal{X}$ is birational to some fibre $Z_t$.
3. A set of pairs $(X, \Delta)$ is *log bounded* if there are $Z \to T$ as in part 1 and a reduced divisor $D$ on $Z$ such that for every pair there is a closed point $t$ and an isomorphism $X \cong Z_t$ that maps $\operatorname{Supp} \Delta$ onto $D_t$.

**Theorem 12.2.20 (subvarieties of bounded degree; cited).** Fix $N$ and $d$. The closed subvarieties of $\mathbb{P}^N$ of degree at most $d$ form a bounded family: there are a scheme $T$ of finite type and a closed subscheme $Z \subseteq \mathbb{P}^N \times T$ such that every such subvariety is a fibre $Z_t$.

Lean: not yet in Lean.

This is the existence of the Chow variety of $\mathbb{P}^N$ (Kol96, Section I.3); it can also be deduced from Theorem P8.1.2, since the subvarieties of degree at most $d$ have finitely many Hilbert polynomials.

**Lemma 12.2.21 (the degree of a nondegenerate variety; cited).** Let $Y \subseteq \mathbb{P}^N$ be an irreducible closed subvariety of dimension $n$ that is nondegenerate in the sense of Definition P3.10.11. Then $\deg Y \geq N - n + 1$.

Lean: not yet in Lean.

This is proved in Har92, Lecture 18. Exercise 6 proves it.

**Theorem 12.2.22 (effective birationality; Hacon and McKernan, Takayama, Tsuji; cited).** For every $n$ there is an integer $r_n$ such that for every smooth projective variety $X$ of general type and dimension $n$ and every integer $r \geq r_n$, the rational map $\varphi_{|rK_X|}$ is birational onto its image.

Lean: not yet in Lean.

This is HM06, Theorem 1.1, proved at the same time by Takayama (Tak06) and, by analytic methods, by Tsuji (Tsu06). For $n = 1$ one can take $r_1 = 3$ (Example 12.2.25), and for $n = 2$ one can take $r_2 = 5$ by Theorem 2.5.17.

**Proposition 12.2.23 (birational boundedness).** Fix $n$ and $v > 0$. The smooth projective varieties $X$ of general type and dimension $n$ with $\operatorname{vol}(K_X) \leq v$ form a birationally bounded set. More precisely, with $r = r_n$ of Theorem 12.2.22, the image $Y$ of $\varphi_{|rK_X|}$ lies in $\mathbb{P}^N$ with
$$\deg Y \leq r^n v, \qquad N \leq r^n v + n - 1.$$

Lean: not yet in Lean.

The boundedness of the varieties themselves, with their canonical models, needs more than effective birationality. It is the following theorem.

**Theorem 12.2.24 (boundedness of stable pairs; Hacon, McKernan and Xu; cited).** Fix $n$, a set $I \subseteq [0, 1]$ that satisfies the DCC, and $v > 0$. The projective slc pairs $(X, \Delta)$ of dimension $n$ with coefficients in $I$, with $K_X + \Delta$ ample and $\operatorname{vol}(K_X + \Delta) = v$, form a log bounded set. There is a finite set $I_0 \subseteq I$ that contains all their coefficients.

Lean: not yet in Lean.

This is HMX18, Theorem 1.1. It is the boundedness part of the construction of projective moduli spaces of stable pairs.

### Proof in words

When $|rK_X|$ is birational, its image $Y$ is a nondegenerate variety whose degree is the self-intersection of the moving part of $|rK_X|$ on a resolution. That moving part is nef and at most $rK_X$, so its top self-intersection is at most $\operatorname{vol}(rK_X) = r^n \operatorname{vol}(K_X)$. A nondegenerate variety of bounded degree lies in a projective space of bounded dimension, and varieties of bounded degree in a fixed projective space form a bounded family. So effective birationality with a bound on the volume gives birational boundedness. For stable pairs, Hacon, McKernan and Xu pass from a birationally bounded family to a bounded one, using the DCC of volumes to make the coefficients finite and to make a fixed multiple of $K + \Delta$ very ample.

### Examples

**Example 12.2.25 (curves).** Let $C$ be a smooth projective curve of genus $g \geq 2$. Then $\operatorname{vol}(K_C) = 2g - 2$, and $\deg 3K_C = 6g - 6 \geq 2g + 1$, so by Corollary P5.1.20 the divisor $3K_C$ is very ample and embeds $C$ in $\mathbb{P}^{5g - 6}$ as a curve of degree $6g - 6$. If $\operatorname{vol}(K_C) \leq v$ then $g \leq \frac v2 + 1$, so finitely many genera occur, and by Theorem 12.2.20 these curves form a bounded family. Proposition 12.2.23 with $r = 3$ gives $\deg Y \leq 3v$ and $N \leq 3v$, and here $N = 5g - 6 \leq 3(2g - 2) = 6g - 6$, as it must be.

**Example 12.2.26 (surfaces).** Let $S$ be a minimal surface of general type over $\mathbb{C}$ and $X$ its canonical model. By Theorem 2.5.17 the divisor $5K_X$ is very ample, so $X$ is a surface of degree $(5K_X)^2 = 25 K_X^2$ in $\mathbb{P}^N$ with $N + 1 = h^0(5K_X)$, and it is nondegenerate because it is embedded by a complete linear system. Lemma 12.2.21 gives $N \leq 25 K_X^2 + 1$. Since $\operatorname{vol}(K_S) = K_X^2$, the canonical models with $K_X^2 \leq v$ form a bounded family by Theorem 12.2.20, and the minimal surfaces form a birationally bounded one.

**Example 12.2.27 (the volume bound is needed).** In a bounded family $Z \to T$ there is a stratification of $T$ into finitely many locally closed subsets over which $Z$ is flat (generic flatness), and the Hilbert polynomial of the fibres is constant on each of them (Theorem P3.13.16). So the arithmetic genus of a bounded family of curves takes finitely many values. The set of all smooth projective curves of genus at least $2$ is therefore not bounded, and since a smooth projective curve birational to an integral curve $Z_t$ has genus at most the arithmetic genus of $Z_t$, it is not birationally bounded either. A bound on the volume is necessary in Proposition 12.2.23.

### Proof

*Proof of Proposition 12.2.23.* Let $X$ be as in the statement and $r = r_n$. Let $\mu \colon X' \to X$ be a resolution of the indeterminacy of $\varphi_{|rK_X|}$, with $X'$ smooth projective, and write $|\mu^*(rK_X)| = |M| + F$ with $F$ the fixed part and $|M|$ base point free. Then $\psi = \varphi_{|rK_X|} \circ \mu = \varphi_{|M|} \colon X' \to \mathbb{P}^N$ is a morphism, birational onto its image $Y$, with $\psi^* \mathcal{O}(1) = \mathcal{O}(M)$, and $N + 1 = h^0(X, rK_X)$. Since $\psi$ is birational onto $Y$,
$$\deg Y = (\mathcal{O}(1)^n \cdot Y) = (M^n)$$
by the projection formula. The divisor $M$ is nef, so $(M^n) = \operatorname{vol}(M)$ by Theorem P7.7.7. Since $\mu^*(rK_X) - M = F$ is effective, Proposition P7.7.3 (monotonicity, birational invariance and homogeneity) gives
$$\operatorname{vol}(M) \leq \operatorname{vol}(\mu^*(rK_X)) = \operatorname{vol}(rK_X) = r^n \operatorname{vol}(K_X) \leq r^n v.$$
So $\deg Y \leq r^n v$. The map $\varphi_{|rK_X|}$ is given by a basis of $H^0(X, rK_X)$, so no hyperplane contains $Y$, and $Y$ is nondegenerate of dimension $n$. Lemma 12.2.21 gives $N - n + 1 \leq \deg Y \leq r^n v$. So $Y$ is a subvariety of $\mathbb{P}^N$ of degree at most $r^n v$ for one of the finitely many $N \leq r^n v + n - 1$. Taking the disjoint union over these $N$ of the families of Theorem 12.2.20 gives a family $Z \to T$ of finite type that contains every $Y$ as a fibre, and $X$ is birational to $Y$. $\square$

*Outline of the proof of Theorem 12.2.24 (HMX18).* First, the normalization of an slc pair splits it into lc pairs with the conductor added to the boundary, and the coefficients stay in a DCC set, so it is enough to bound lc pairs with fixed volume. The DCC of volumes, Theorem 12.2.11, and an inductive argument with the global ACC, Theorem 12.2.2, show that the coefficients of such pairs lie in a finite set $I_0$. With finite coefficients, HMX13 and HMX14 give an integer $r$ such that $|r(K_X + \Delta)|$ is birational for all these pairs, and the argument of Proposition 12.2.23 makes them log birationally bounded. Finally, on a log birationally bounded family the lc models can be compared with the minimal model program in families, and the fixed volume forces the lc model of the family to recover each pair $(X, \Delta)$. So the pairs are log bounded. $\square$

### Exercises

1. (A) For a curve of genus $2$, show that $3K_C$ embeds $C$ in $\mathbb{P}^4$ as a curve of degree $6$, and check that Lemma 12.2.21 holds with room to spare.
2. (A) For a smooth quintic surface $X \subseteq \mathbb{P}^3$, show that $K_X = H|_X$, that $\operatorname{vol}(K_X) = 5$, and that the quintic surfaces form a bounded family parametrized by an open subset of $\mathbb{P}^{55}$.
3. (B) Show that the smooth plane curves of all degrees do not form a bounded family, and that those of degree at most $d$ do.
4. (B) Let $S_r$ be the blow-up of $\mathbb{P}^2$ at $r$ distinct points. Show that the set $\{S_r : r \geq 0\}$, for all choices of points, is birationally bounded. Assuming that the Picard number takes finitely many values in a bounded family of smooth surfaces, show that this set is not bounded.
5. (B) Let $\mathcal{P}_r$ be the set of pairs $(\mathbb{P}^1, \frac12 (q_1 + \dots + q_r))$ with distinct points. Show that $\mathcal{P}_r$ is log bounded for each $r$, compute $\operatorname{vol}(K + \Delta) = \frac r2 - 2$ for $r \geq 5$, and show that the pairs with volume at most $v$ form a log bounded set.
6. (C) Prove Lemma 12.2.21 for curves: if $Y \subseteq \mathbb{P}^N$ is a nondegenerate irreducible curve, choose $N$ points of $Y$ that span a hyperplane $H$ not containing $Y$, and show that $\deg Y \geq N$. Deduce the general case, assuming that a general linear section of codimension $n - 1$ of a nondegenerate irreducible variety of dimension $n$ is a nondegenerate irreducible curve in $\mathbb{P}^{N - n + 1}$.

### Lean

None of the statements of this section is in Lean. Mathlib has no Hilbert schemes or Chow varieties.

### Notes and history

Bombieri proved effective birationality for surfaces with $r = 5$ (Bom73). In higher dimensions Hacon and McKernan (HM06), Takayama (Tak06) and Tsuji (Tsu06) proved Theorem 12.2.22, using extension theorems for pluricanonical forms. Hacon, McKernan and Xu then proved the bound on birational automorphisms (HMX13), the DCC of volumes and the global ACC (HMX14), and the boundedness of stable pairs with fixed volume (HMX18). With Kollár's work on the moduli functor, this last result gives projective moduli spaces of stable pairs.
