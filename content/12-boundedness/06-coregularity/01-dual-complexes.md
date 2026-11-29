---
title: Dual complexes and coregularity
nodes: []
sources: [Kol13, dFKX17, Mor24, FFMP22]
reads_with: []
requires: [3.1, 3.2, 3.3, 4.1, 4.2, 4.6]
level: advanced
kind: theorem
status: drafted
drafted_by: writer@claude-opus-5-5
reviewed_by: []
---
## Dual complexes and coregularity

### Statement

Work over an algebraically closed field $k$ of characteristic $0$. Discrepancies $a(E, X, B)$ and the classes lc, klt and dlt are those of Volume 4, and $A(E, X, B) = 1 + a(E, X, B)$ is the log discrepancy.

**Definition 12.6.1 (log Calabi-Yau pairs and complements).** A *log Calabi-Yau pair* is a pair $(X, B)$ with $X$ a normal projective variety and $B \ge 0$ an $\mathbb{R}$-divisor such that $(X, B)$ is lc and $K_X + B \sim_{\mathbb{R}} 0$. A *complement* of a normal projective variety $X$ is an $\mathbb{R}$-divisor $B \ge 0$ such that $(X, B)$ is a log Calabi-Yau pair. An $N$-complement in the sense of Definition 8.3.11, for the pair $(X, 0)$, is a complement $B$ with $N(K_X + B) \sim 0$.

**Definition 12.6.2 (dlt modification).** Let $(X, B)$ be an lc pair. A *dlt modification* of $(X, B)$ is a projective birational morphism $f \colon Y \to X$ from a $\mathbb{Q}$-factorial variety $Y$ such that, with $B_Y = f^{-1}_* B + \sum_i E_i$, where the $E_i$ are the $f$-exceptional prime divisors, $K_Y + B_Y = f^*(K_X + B)$ and $(Y, B_Y)$ is dlt.

So every $f$-exceptional divisor has log discrepancy $0$ with respect to $(X, B)$, and $(Y, B_Y)$ is the crepant pullback of $(X, B)$.

**Theorem 12.6.3 (existence of dlt modifications; cited).** Every lc pair $(X, B)$ with $X$ quasi-projective has a dlt modification (Kol13, Chapter 1).

Lean: not yet in Lean.

For a dlt pair $(Y, B_Y)$ write $\lfloor B_Y \rfloor = \sum_{i \in I} D_i$. A *stratum* of $\lfloor B_Y \rfloor$ is an irreducible component of $\bigcap_{i \in J} D_i$ for a nonempty subset $J \subset I$. Since $(Y, B_Y)$ is snc at the generic point of every lc centre, each such component has codimension $|J|$, the strata are exactly the lc centres of $(Y, B_Y)$, and each stratum of codimension $j + 1$ lies in exactly $j + 1$ of the $D_i$ (Kol13, Chapter 4).

**Definition 12.6.4 (dual complex).** Let $(Y, B_Y)$ be a dlt pair. The *dual complex* $\mathcal{D}(Y, B_Y)$ is the regular cell complex with one vertex for each $D_i$ and one cell of dimension $j$ for each stratum $W$ of codimension $j + 1$, whose boundary is the union of the cells of the strata of codimension $j$ that contain $W$. It is empty if $\lfloor B_Y \rfloor = 0$, and then its dimension is $-1$ by convention.

**Theorem 12.6.5 (the dual complex is well defined; de Fernex, Kollár and Xu; cited).** Let $(X, B)$ be an lc pair. The dual complexes of any two dlt modifications of $(X, B)$ are PL homeomorphic (dFKX17). Write $\mathcal{D}(X, B)$ for this PL homeomorphism class.

Lean: not yet in Lean.

**Definition 12.6.6 (coregularity).** Let $(X, B)$ be a log Calabi-Yau pair of dimension $n$. Its *coregularity* is
$$\operatorname{coreg}(X, B) = n - 1 - \dim \mathcal{D}(X, B).$$
The *absolute coregularity* $\operatorname{coreg}(X)$ of a normal projective variety $X$ that has a complement is the minimum of $\operatorname{coreg}(X, B)$ over all complements $B$ of $X$.

Since a cell of dimension $j$ comes from a stratum of codimension $j + 1$, $\operatorname{coreg}(X, B)$ is the smallest dimension of a stratum of $\lfloor B_Y \rfloor$ on a dlt modification, and it is $n$ if there is no stratum. The minimum in the definition of $\operatorname{coreg}(X)$ exists because the values are integers in $[0, n]$, by the next lemma.

**Lemma 12.6.7 (the range of the coregularity).** Let $(X, B)$ be a log Calabi-Yau pair of dimension $n$. Then $0 \le \operatorname{coreg}(X, B) \le n$, and $\operatorname{coreg}(X, B) = n$ if and only if $(X, B)$ is klt.

Lean: not yet in Lean.

**Proposition 12.6.8 (toric pairs).** Let $X = X_\Sigma$ be a projective toric variety of dimension $n$ and $B = \sum_\rho D_\rho$ the sum of its torus-invariant prime divisors. Then $K_X + B \sim 0$, $(X, B)$ is a log Calabi-Yau pair, and $\mathcal{D}(X, B)$ is PL homeomorphic to the sphere $S^{n-1}$. In particular $\operatorname{coreg}(X, B) = 0$ and $\operatorname{coreg}(X) = 0$.

Lean: not yet in Lean.

**Lemma 12.6.9 (log Calabi-Yau curves).** Let $(C, B)$ be a log Calabi-Yau pair of dimension $1$. Then one of the following holds.

1. $C$ is an elliptic curve, $B = 0$ and $\operatorname{coreg}(C, B) = 1$.
2. $C \cong \mathbb{P}^1$, $\deg B = 2$, and $\operatorname{coreg}(C, B) = 0$ if some coefficient of $B$ is $1$ and $\operatorname{coreg}(C, B) = 1$ otherwise. If $\operatorname{coreg}(C, B) = 0$, then $\mathcal{D}(C, B)$ is one point or two points, and it is two points exactly when $B = p + q$ with $p \ne q$.

Lean: not yet in Lean.

### Proof in words

A dlt pair is snc at the generic point of each lc centre, so near such a point the boundary looks like a union of coordinate hyperplanes, and the combinatorics of their intersections form a cell complex. The dual complex depends on the dlt modification, but only up to PL homeomorphism, which is the theorem of de Fernex, Kollár and Xu. A stratum of a dlt pair of dimension $n$ has codimension at most $n$, so the dual complex has dimension at most $n - 1$, and it is empty exactly when no divisor over $X$ has log discrepancy $0$, which for a pair with coefficients at most $1$ means klt.

For a toric variety, a smooth refinement of the fan is a dlt modification of the toric pair. The strata of the toric boundary of a smooth toric variety are the orbit closures, one for each cone, so the dual complex is the complex of cones of the refined fan. A complete simplicial fan cut by the unit sphere is a triangulation of the sphere $S^{n-1}$.

On a curve every pair with coefficients at most $1$ is snc and so dlt, and the dual complex is the set of points with coefficient $1$.

### Examples

**Example 12.6.10 (plane cubics).** Let $B \subset \mathbb{P}^2$ be a reduced cubic curve, so $K_{\mathbb{P}^2} + B \sim 0$.

1. Three lines with no common point form the toric boundary. By Proposition 12.6.8, $\operatorname{coreg} = 0$ and $\mathcal{D}$ is a triangle, a circle.
2. A smooth conic $Q$ and a line $L$ meeting it at two points $p \ne q$. Here $Q \cdot L = 2$ and the two intersections are transversal, so $B$ is snc. By Corollary 4.2.13 the pair is lc, and it is dlt since it is snc. The strata are $Q$, $L$, $p$ and $q$, so $\mathcal{D}$ has two vertices joined by two edges, a circle, and $\operatorname{coreg} = 0$.
3. A nodal cubic $C$ with node $p$. Near $p$ the curve has two smooth branches meeting transversally, so $C$ is normal crossing but not snc, and $(\mathbb{P}^2, C)$ is not dlt: the blow-up of $p$ gives a divisor $E$ with $a(E, \mathbb{P}^2, C) = 1 - 2 = -1$ and centre the non-snc point $p$. Let $f \colon Y \to \mathbb{P}^2$ be this blow-up and $C'$ the strict transform. Then $f^* C = C' + 2E$ and $K_Y = f^* K_{\mathbb{P}^2} + E$, so $K_Y + C' + E = f^*(K_{\mathbb{P}^2} + C)$. The curve $C'$ is smooth, it meets $E$ transversally at the two points of the tangent directions of the branches, and $C' \cdot E = 2$. So $(Y, C' + E)$ is snc, $f$ is a dlt modification, $\mathcal{D}$ is two vertices joined by two edges, and $\operatorname{coreg} = 0$.
4. A cuspidal cubic $C$ is not a complement: near the cusp $C$ is analytically $\{y^2 = x^3\}$, whose lc threshold is $\frac56$ by Example 4.6.7, so $(\mathbb{P}^2, C)$ is not lc.
5. A smooth cubic $C$. The pair is snc with one component, so $\mathcal{D}$ is one point and $\operatorname{coreg} = 2 - 1 - 0 = 1$.

So $\operatorname{coreg}(\mathbb{P}^2) = 0$, and the five cases give coregularity $0$, $0$, $0$, undefined and $1$.

**Example 12.6.11 (six lines).** Let $L_1, \dots, L_6 \subset \mathbb{P}^2$ be lines with no three through a point and $B = \frac12 (L_1 + \dots + L_6)$. Then $\deg B = 3$, so $K_{\mathbb{P}^2} + B \sim_{\mathbb{Q}} 0$. The support of $B$ is snc, since two lines meet transversally at one point and no point lies on three lines. All coefficients are $\frac12 < 1$, so $(\mathbb{P}^2, B)$ is klt by Corollary 4.2.13, and $\operatorname{coreg}(\mathbb{P}^2, B) = 2$ by Lemma 12.6.7. The same variety has complements of coregularity $0$, $1$ and $2$.

**Example 12.6.12 (four half points).** Let $p_1, \dots, p_4 \in \mathbb{P}^1$ be distinct and $B = \frac12 (p_1 + p_2 + p_3 + p_4)$. Then $\deg (K_{\mathbb{P}^1} + B) = -2 + 2 = 0$, so $(\mathbb{P}^1, B)$ is log Calabi-Yau, klt, of coregularity $1$, and $\mathcal{D}$ is empty. The pair $(\mathbb{P}^1, p_1 + \frac12 p_2 + \frac12 p_3)$ has coregularity $0$ and $\mathcal{D}$ is one point, and $(\mathbb{P}^1, p_1 + p_2)$ has $\mathcal{D}$ two points, the sphere $S^0$ of Proposition 12.6.8.

### Proof

*Lemma 12.6.7.* Let $f \colon Y \to X$ be a dlt modification, which exists by Theorem 12.6.3. A stratum of $\lfloor B_Y \rfloor$ is a nonempty subvariety of codimension at most $n$, so its dimension is at least $0$, and $\dim \mathcal{D}(Y, B_Y) \le n - 1$. So $\operatorname{coreg}(X, B) \ge 0$. Since $\dim \mathcal{D} \ge -1$, $\operatorname{coreg}(X, B) \le n$.

Suppose $\operatorname{coreg}(X, B) = n$, that is, $\lfloor B_Y \rfloor = 0$. Then $f$ has no exceptional divisor, since exceptional divisors appear in $B_Y$ with coefficient $1$, and every coefficient of $B = f_* B_Y$ is less than $1$. Let $E$ be a divisor over $Y$. If its centre lies in the closed subset $Z$ of Definition 4.2.2, then $a(E, Y, B_Y) > -1$ by that definition. Otherwise its centre meets the open set where $(Y, B_Y)$ is snc, and there $a(E, Y, B_Y) > -1$ by Corollary 4.2.13, part 1, since all coefficients are less than $1$. So $(Y, B_Y)$ is klt, and $(X, B)$ is klt by Proposition 4.1.14. Conversely, if $(X, B)$ is klt, then every divisor over $X$ has log discrepancy greater than $0$, so $f$ has no exceptional divisor and $B_Y = f^{-1}_* B$ has all coefficients less than $1$. So $\lfloor B_Y \rfloor = 0$ and $\operatorname{coreg}(X, B) = n$. $\square$

*Proposition 12.6.8.* By Theorem 3.3.26 there is a rational $n$-form $\omega$ on $X$ with $\operatorname{div}(\omega) = -\sum_\rho D_\rho$. So $K_X + B \sim 0$, and with the choice $K_X = \operatorname{div}(\omega)$, $K_X + B = 0$ as a divisor. Let $\Sigma'$ be a smooth refinement of $\Sigma$, which exists by Theorem 3.1.29, and $f \colon Y = X_{\Sigma'} \to X$ the toric resolution of Corollary 3.2.39. The form $\omega$ is the same rational form on the common torus of $Y$ and $X$, so Theorem 3.3.26 on $Y$ gives $K_Y + B_Y = 0$ with $K_Y = \operatorname{div}_Y(\omega)$ and $B_Y$ the sum of all torus-invariant prime divisors of $Y$. Since $f_* K_Y = K_X$, the pair $(Y, B_Y)$ is the crepant pullback of $(X, B)$, and $B_Y$ is $f^{-1}_* B$ plus every $f$-exceptional prime divisor, each with coefficient $1$.

The variety $Y$ is smooth, and each chart $U_\sigma$ with $\sigma \in \Sigma'$ smooth of dimension $j$ is isomorphic to $\mathbb{A}^j \times (k^*)^{n-j}$, with the invariant divisors the coordinate hyperplanes of $\mathbb{A}^j$. So $B_Y$ is an snc divisor with coefficients $1$, $(Y, B_Y)$ is lc by Corollary 4.2.13 and dlt because it is snc, and $Y$ is $\mathbb{Q}$-factorial because it is smooth. So $f$ is a dlt modification, and $(X, B)$ is lc by Proposition 4.1.14. It is log Calabi-Yau since $X$ is projective and $K_X + B \sim 0$.

Let $\rho_1, \dots, \rho_j$ be distinct rays of $\Sigma'$. By Theorem 3.2.29, part 4, $D_{\rho_1} \cap \dots \cap D_{\rho_j}$ is the union of the orbits $O(\sigma)$ for the cones $\sigma$ that contain all $\rho_i$. If the $\rho_i$ lie in a common cone, they span a face $\tau$ of it, since $\Sigma'$ is simplicial, and then the intersection is $V(\tau)$, irreducible of codimension $j$ by Theorem 3.2.29, parts 2 and 5. Otherwise the intersection is empty. So the strata of $B_Y$ correspond to the cones of $\Sigma'$ of dimension at least $1$, and a stratum lies in another exactly when the cone of the second is a face of the cone of the first. So $\mathcal{D}(Y, B_Y)$ is the simplicial complex with one $(j - 1)$-simplex for each $j$-dimensional cone of $\Sigma'$. Radial projection identifies it with the intersection of the support $|\Sigma'|$ with the unit sphere for a choice of inner product on $N_{\mathbb{R}}$, and $|\Sigma'| = N_{\mathbb{R}}$ because $X$ is complete. So $\mathcal{D}(Y, B_Y)$ is a triangulation of $S^{n-1}$, of dimension $n - 1$, and $\operatorname{coreg}(X, B) = n - 1 - (n - 1) = 0$. Since the coregularity is never negative, $\operatorname{coreg}(X) = 0$. $\square$

*Lemma 12.6.9.* A normal curve is smooth, so $C$ is a smooth projective curve of genus $g$. Since $K_C + B \sim_{\mathbb{R}} 0$, $2g - 2 + \deg B = 0$, so $g \le 1$. If $g = 1$, then $\deg B = 0$, so $B = 0$. If $g = 0$, then $C \cong \mathbb{P}^1$ and $\deg B = 2$. Every divisor on a smooth curve has snc support, and the lc condition says that the coefficients are at most $1$, so $(C, B)$ is dlt and the identity is a dlt modification. The strata are the points with coefficient $1$, and two of them never meet, so $\mathcal{D}(C, B)$ is a finite set of points. If it is empty, the coregularity is $1 - 1 - (-1) = 1$. Otherwise it is $1 - 1 - 0 = 0$. Since $\deg B = 2$, there are at most two points with coefficient $1$, and if there are two, then $B = p + q$. $\square$

### Exercises

1. (A) Let $Q \subset \mathbb{P}^2$ be a smooth conic and $L$ a line tangent to $Q$. Use Example 4.6.34 to show that $(\mathbb{P}^2, Q + L)$ is not lc, so $Q + L$ is not a complement, although $K_{\mathbb{P}^2} + Q + L \sim 0$.
2. (A) Let $X = \mathbb{P}^1 \times \mathbb{P}^1$ and $B = F_0 + F_\infty + G_0 + G_\infty$, two fibres of each projection. Compute $\mathcal{D}(X, B)$ directly from the strata, and check that it is a cycle of four vertices, as Proposition 12.6.8 predicts.
3. (B) In Example 12.6.10, part 3, verify that the strict transform $C'$ of the nodal cubic is smooth and meets $E$ transversally at two points. Compute $C'^2$ and the genus of $C'$, and check that $(K_Y + C') \cdot C' = -2$.
4. (B) Let $X_n = \mathbb{P}(1,1,n)$ with $n \ge 2$ and $B$ its toric boundary, the three curves $\{ x = 0 \}$, $\{ y = 0 \}$ and $\{ z = 0 \}$. Show that $(X_n, B)$ is not dlt at the vertex. Show that the minimal resolution $\mathbb{F}_n \to X_n$ is a dlt modification of $(X_n, B)$, and that the dual complex is a cycle of four vertices.
5. (B) Let $B$ be three lines in $\mathbb{P}^2$ with no common point, $p$ one of the three intersection points and $f \colon Y \to \mathbb{P}^2$ the blow-up of $p$. Show that the crepant pullback $(Y, B_Y)$ has $B_Y$ equal to the strict transform of $B$ plus the exceptional curve, that $(Y, B_Y)$ is snc, and that its dual complex is a cycle of four vertices. Check that it is PL homeomorphic to the triangle of $(\mathbb{P}^2, B)$, as Theorem 12.6.5 predicts.
6. (C) Let $S \subset \mathbb{P}^3$ be a smooth cubic surface and $\ell \subset S$ a line. Show that a general plane $H$ through $\ell$ cuts $S$ in $\ell + Q$ with $Q$ a smooth conic that meets $\ell$ transversally at two points. Deduce that $\ell + Q$ is a $1$-complement of $S$ of coregularity $0$ whose dual complex is a circle, and that $\operatorname{coreg}(S) = 0$.

### Lean

None of the statements of this section is in Lean. Mathlib has simplicial complexes but not the dual complexes of divisors, and the toric part needs toric varieties, which Mathlib does not yet have.

### Notes and history

Dual complexes of degenerations go back to the Clemens complex of a semistable degeneration. De Fernex, Kollár and Xu proved that the dual complex of a dlt modification is well defined up to PL homeomorphism (dFKX17). Kollár and Xu later studied the dual complexes of log Calabi-Yau pairs of coregularity $0$, and in low dimension they showed that these are finite quotients of spheres. The name coregularity is due to Moraga, after the regularity of Shokurov, which is the dimension of the dual complex (Mor24). The coregularity of Fano type varieties and its relation to complements is the subject of FFMP22 and Mor24.
