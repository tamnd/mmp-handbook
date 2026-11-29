---
title: Wall crossing
nodes: []
sources: [ABIP23, MZ23, Has03, Kol23, Kol13]
reads_with: []
requires: [4.2, P5.5, P7.3]
level: research
kind: theorem
status: drafted
drafted_by: writer@claude-opus-5-5
reviewed_by: []
---
## Wall crossing

### Statement

Fix $n$ and $r$. A *weight vector* is $\mathbf{a} = (a_1, \dots, a_r) \in (\mathbb{Q} \cap (0, 1])^r$. Let $T$ be a reduced scheme of finite type and $(X, D_1 + \dots + D_r) \to T$ a family of snc pairs of dimension $n$, and let $P$ be a rational polytope of weight vectors such that $K_{X_t} + \sum a_i D_{i,t}$ is ample for all $t \in T$ and $\mathbf{a} \in P$. For $\mathbf{a} \in P$ let $M_{\mathbf{a}}$ be the closure of the image of $T$ in the coarse space of stable pairs with weights $\mathbf{a}$, a projective scheme by Chapter 5, and let $\mathcal{U}_{\mathbf{a}} \to M_{\mathbf{a}}$ be the family of stable limits over it.

**Definition 13.6.1 (walls and chambers).** A *wall and chamber decomposition* of $P$ is a finite decomposition of $P$ into relatively open rational polytopes, the *chambers*, such that for $\mathbf{a}$ and $\mathbf{a}'$ in the same chamber the stable limits with weights $\mathbf{a}$ and $\mathbf{a}'$ of every family over a discrete valuation ring whose generic fibre comes from $T$ have the same underlying scheme and the same divisors $D_i$. The *walls* are the chambers of dimension less than $\dim P$.

**Lemma 13.6.2 (moving the coefficients).** Let $(X, \Delta)$ be a projective slc pair with $\Delta = \sum a_i D_i$.

1. If $0 \leq b_i \leq a_i$ for every $i$ and $K_X + \sum b_i D_i$ is $\mathbb{Q}$-Cartier, then $(X, \sum b_i D_i)$ is slc.
2. If every $D_i$ is $\mathbb{Q}$-Cartier and $K_X + \Delta$ is ample, then $K_X + \sum b_i D_i$ is ample for all $(b_i)$ in a neighbourhood of $(a_i)$.

Lean: not yet in Lean.

**Theorem 13.6.3 (wall crossing; Ascher, Bejleri, Inchiostro and Patakfalvi; cited).** In the setting above, assume that the divisors $D_i$ of the stable limits are $\mathbb{Q}$-Cartier, as happens for instance when the boundary components are ample or the surfaces are $\mathbb{Q}$-factorial. Then $P$ has a wall and chamber decomposition. If $\mathbf{b} \leq \mathbf{a}$ componentwise, there is a reduction morphism $M_{\mathbf{a}} \to M_{\mathbf{b}}$ that maps the stable limit with weights $\mathbf{a}$ to the stable limit with weights $\mathbf{b}$, and it is an isomorphism when $\mathbf{a}$ and $\mathbf{b}$ lie in the same chamber. On the universal families, the reduction is given by running a relative minimal model program for $K + \sum b_i D_i$ over $M_{\mathbf{a}}$ and taking the log canonical model. This is in ABIP23; the exact hypotheses there should be consulted.

Lean: not yet in Lean.

**Theorem 13.6.4 (wall crossing in general; Meng and Zhuang; cited).** Meng and Zhuang prove the existence of the minimal model program for locally stable families and deduce the wall crossing structure of Theorem 13.6.3 for moduli of stable pairs without the $\mathbb{Q}$-Cartier assumption on the boundary (MZ23).

Lean: not yet in Lean.

**Theorem 13.6.5 (Hassett's reduction morphisms; cited).** Let $g \geq 0$ and let $\mathbf{a}, \mathbf{b}$ be weight vectors with $2g - 2 + \sum b_i > 0$ and $b_i \leq a_i$ for all $i$. There is a birational reduction morphism $\rho_{\mathbf{a}, \mathbf{b}} \colon \overline{M}_{g, \mathbf{a}} \to \overline{M}_{g, \mathbf{b}}$. On a curve $(C, \sum a_i p_i)$ it contracts successively the components on which $\omega_C + \sum b_i p_i$ has nonpositive degree. For $g = 0$ the walls are the hyperplanes $\sum_{i \in S} a_i = 1$ for subsets $S$ with $2 \leq |S| \leq r - 2$ (Has03).

Lean: not yet in Lean.

### Proof in words

Decreasing a coefficient increases every log discrepancy, so the slc condition is preserved. Ampleness is an open condition on the numerical class, and the class depends linearly on the coefficients. For weighted pointed curves the wall structure is a count: a component of the stable limit survives as long as its degree for $\omega + \sum b_i p_i$ is positive, and the degree of a component is an affine function of the weights.

### Examples

**Example 13.6.6 (five points with symmetric weights).** Let $r = 5$, $g = 0$ and $\mathbf{a} = (a, a, a, a, a)$ with $\frac25 < a \leq 1$. The condition $\sum a_i > 2$ holds. A component $E$ of a stable curve of genus $0$ with $\nu$ nodes and $w$ of the points has degree $-2 + \nu + wa$. The walls of Theorem 13.6.5 in this range are $2a = 1$ and $3a = 1$, and only $a = \frac12$ lies in $(\frac25, 1]$.

For $\frac12 < a \leq 1$ no two points coincide, and $M_{\mathbf{a}} = \overline{M}_{0,5}$. For $\frac25 < a \leq \frac12$ two points may coincide, since $2a \leq 1$, but three may not, since $3a > 1$. A leaf of the tree, with $\nu = 1$, would need $wa > 1$, so $w \geq 3$; two leaves would need six points. So every stable curve is irreducible: it is $\mathbb{P}^1$ with five points of which at most two coincide at any point. The reduction morphism $\rho \colon \overline{M}_{0,5} \to M_{\mathbf{a}}$ maps the boundary divisor $D_{ij}$, where $p_i, p_j$ lie on a bubble, to the locus $p_i = p_j$. Both are isomorphic to $\overline{M}_{0,4} \cong \mathbb{P}^1$, through the cross-ratio of the node and the other three points, and $\rho$ is bijective on points. A bijective birational morphism of normal varieties is an isomorphism (Zariski's main theorem), so the spaces agree. The universal families differ over $D_{ij}$: a bubble with $p_i, p_j$ for $a > \frac12$, and the line with $p_i = p_j$ for $a \leq \frac12$. The wall $a = \frac12$ changes the family and not the space.

**Example 13.6.7 (weights $(1, 1, b, b, b)$ and the Losev-Manin surface).** Let $\mathbf{a} = (1, 1, b, b, b)$ with $0 < b \leq 1$. Then $\sum a_i = 2 + 3b > 2$. A set $S$ that contains $1$ or $2$ and another index has $\sum_S a_i > 1$, so the walls are $2b = 1$ and $3b = 1$, from $S \subseteq \{3, 4, 5\}$.

At $b = \frac12$ the analysis of Example 13.6.6 applies to the pairs among $p_3, p_4, p_5$: the divisors $D_{34}, D_{35}, D_{45}$ map isomorphically, and the space does not change.

At $b = \frac13$ consider the boundary divisor $D_{12} = D_{345}$ of $\overline{M}_{0,5}$, whose general point is a curve $C_1 \cup C_2$ with $p_1, p_2$ on $C_1$ and $p_3, p_4, p_5$ on $C_2$. On $C_2$ the degree is $-2 + 1 + 3b$, which is positive for $b > \frac13$ and zero for $b = \frac13$. So for $b \leq \frac13$ the component $C_2$ is contracted, the three points $p_3, p_4, p_5$ come together, and the result is $(\mathbb{P}^1, p_1 + p_2 + 3b \cdot q)$ with $p_1, p_2, q$ distinct, a single pair up to isomorphism. The curve $D_{12} \cong \overline{M}_{0,4}$, which records the positions of $p_3, p_4, p_5$ and the node on $C_2$, maps to a point. The surface $\overline{M}_{0,5}$ is the blow-up of $\mathbb{P}^2$ at four general points, its ten boundary divisors are its ten $(-1)$-curves, and contracting the $(-1)$-curve $D_{12}$ gives a smooth surface with $K^2 = 5 + 1 = 6$: the blow-up of $\mathbb{P}^2$ at three points, the toric del Pezzo surface of degree $6$. For $b \leq \frac13$ this is the Losev-Manin space of the points $p_3, p_4, p_5$ on chains of lines between $p_1$ and $p_2$.

### Proof

*Proof of Lemma 13.6.2.* Part 1. Let $\nu \colon X^\nu \to X$ be the normalization with conductor $\bar{D}$. By the definition of slc in Chapter 1 (slc pairs), $(X, \sum b_i D_i)$ is slc if and only if $(X^\nu, \bar{D} + \nu^* \sum b_i D_i)$ is lc, where $\nu^*$ denotes the pullback of a $\mathbb{Q}$-Cartier divisor of $X$, defined because $K_X + \sum b_i D_i$ and $K_X$ are compared on the normalization through $K_{X^\nu} + \bar{D} = \nu^* K_X$. Let $\Gamma = \bar{D} + \nu^{-1}_* \Delta$ and $\Gamma' = \bar{D} + \nu^{-1}_* \sum b_i D_i$. Then $0 \leq \Gamma' \leq \Gamma$, and $K_{X^\nu} + \Gamma'$ is $\mathbb{Q}$-Cartier. For a log resolution $\mu \colon Y \to X^\nu$ and a prime divisor $E$ on $Y$,
$$a(E, X^\nu, \Gamma') = a(E, X^\nu, \Gamma) + \operatorname{mult}_E \mu^*(\Gamma - \Gamma'),$$
by the definition of discrepancies, because $\mu^*(K + \Gamma) - \mu^*(K + \Gamma') = \mu^*(\Gamma - \Gamma')$ and $\Gamma - \Gamma' = \nu^{-1}_* \sum (a_i - b_i) D_i$ is $\mathbb{Q}$-Cartier as the difference of two $\mathbb{Q}$-Cartier divisors. The last term is nonnegative because $\Gamma - \Gamma'$ is effective. So every log discrepancy of $(X^\nu, \Gamma')$ is at least the corresponding one of $(X^\nu, \Gamma)$, which is nonnegative, and $(X^\nu, \Gamma')$ is lc.

Part 2. The class of $K_X + \sum b_i D_i$ in $N^1(X)_\mathbb{R}$ is an affine function of $(b_i)$, since each $D_i$ is $\mathbb{Q}$-Cartier. The ample cone is open in $N^1(X)_\mathbb{R}$ (Theorem P7.3.12, which applies to projective schemes through the Kleiman criterion), and it contains the class at $(a_i)$. Its preimage is an open neighbourhood of $(a_i)$, and for rational $(b_i)$ in it the $\mathbb{Q}$-divisor $K_X + \sum b_i D_i$ is ample. $\square$

The statements of Examples 13.6.6 and 13.6.7 are proved where they are made.

### Exercises

1. (A) For $r = 6$ and symmetric weights $a$, list the walls of Theorem 13.6.5 in the range $\frac13 < a \leq 1$, and show that for $\frac13 < a \leq \frac12$ the stable curves can have two components.
2. (A) In Example 13.6.7 check that the stable pair $(\mathbb{P}^1, p_1 + p_2 + 3b \cdot q)$ with $b \leq \frac13$ is slc and has $K + \Delta$ ample.
3. (B) Show that $\overline{M}_{0,(1,1,b,b,b)}$ for $0 < b \leq \frac13$ has six boundary curves forming a hexagon, and identify them with the loci where $p_i = p_j$ for $i, j \in \{3, 4, 5\}$ and where one of the light points lies on a bubble with $p_1$ or $p_2$.
4. (B) For $\mathbf{a} = (1, 1, b, b)$ with $0 < b \leq 1$, show that the moduli space is $\mathbb{P}^1$ for every $b$, and describe the fibre of the universal family over the point $p_3 = p_4$ for $b \leq \frac12$ and over the corresponding boundary point for $b > \frac12$.
5. (B) Let $X = \mathbb{P}^2$ and $\Delta = a(L_1 + L_2 + L_3 + L_4)$ with four general lines. Find the interval of $a$ for which $(X, \Delta)$ is lc with $K + \Delta$ ample, and show that Lemma 13.6.2 gives the lc condition for all smaller $a$.
6. (C) Prove the contraction step of Theorem 13.6.5 for $g = 0$: if $(C, \sum a_i p_i)$ is stable and a component $E$ has nonpositive degree for $\omega_C + \sum b_i p_i$, show that $E$ meets the rest of $C$ in at most two points, and that contracting $E$ gives a nodal curve on which the images of the points have total weight at most $1$ at each point.

### Lean

None of the statements of this section is in Lean. Mathlib has no moduli spaces of pointed curves.

### Notes and history

Hassett introduced moduli spaces of weighted pointed curves and their reduction morphisms in Has03, and observed that the spaces change only across the walls $\sum_{i \in S} a_i = 1$. Losev and Manin studied the space with two heavy points and light points. For surfaces and higher-dimensional pairs, the wall crossing for moduli of stable pairs is due to Ascher, Bejleri, Inchiostro and Patakfalvi (ABIP23), under a $\mathbb{Q}$-Cartier assumption on the boundary, and Meng and Zhuang proved a general version by running the minimal model program for locally stable families (MZ23). Kollár's book Kol23 contains the foundations on which both rely.
