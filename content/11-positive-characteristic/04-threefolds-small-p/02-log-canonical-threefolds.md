---
title: Log canonical 3-folds
nodes: []
sources: [Wal18, HNT20, Xu24, BWX26, HX15, KM98, Kol13]
reads_with: []
requires: [4.2, 5.6, 9.3, 10.1]
level: advanced
kind: theorem
status: drafted
drafted_by: writer@claude-opus-5-5
reviewed_by: []
---
## Log canonical 3-folds

### Statement

The program of the previous section is for klt pairs. In characteristic $0$ the program for lc pairs is reduced to the klt and dlt cases by dlt modifications and special termination (Volume 9). In characteristic $p > 5$ the same reduction works for 3-folds, by results of Waldron and of Hashizume, Nakamura and Tanaka, and the nonvanishing theorem extends to lc 3-folds for $p > 3$ by a theorem of Zheng Xu. As before $k$ is an algebraically closed field of characteristic $p > 0$.

**Definition 11.4.11 (dlt modifications).** Let $(X, \Delta)$ be an lc pair. A *dlt modification* of $(X, \Delta)$ is a projective birational morphism $g \colon Y \to X$ such that $Y$ is $\mathbb{Q}$-factorial, every $g$-exceptional divisor is a prime divisor $E_i$ with $a(E_i, X, \Delta) = -1$, and, with $\Delta_Y = g^{-1}_* \Delta + \sum_i E_i$, the pair $(Y, \Delta_Y)$ is dlt in the sense of Definition 4.2.2 and
$$K_Y + \Delta_Y = g^*(K_X + \Delta).$$

**Theorem 11.4.12 (the lc 3-fold program for $p > 5$, black box).** Let $p > 5$ and let $(X, \Delta)$ be a projective lc 3-fold pair over $k$ with $\Delta$ an $\mathbb{R}$-divisor.

1. $(X, \Delta)$ has a dlt modification.
2. There is a $(K_X + \Delta)$-program that terminates after finitely many steps, with a log minimal model or a Mori fibre space.

Part 1 and the lc flips on which part 2 rests are due to Waldron (Wal18), and part 2 in this form is due to Hashizume, Nakamura and Tanaka (HNT20), who work over any perfect field of characteristic $p > 5$.

Lean: not yet in Lean.

**Theorem 11.4.13 (Zheng Xu, nonvanishing for lc 3-folds, black box).** Let $p > 3$ and let $(X, \Delta)$ be a projective lc 3-fold pair over $k$ with $\Delta$ a $\mathbb{Q}$-divisor.

1. If $K_X + \Delta$ is pseudo-effective, then $\kappa(K_X + \Delta) \ge 0$.
2. If $K_X + \Delta$ is nef and $\kappa(K_X + \Delta) \ge 1$, then $K_X + \Delta$ is semiample.
3. The log canonical ring $R(X, K_X + \Delta)$ is finitely generated.
4. Abundance for projective klt 3-fold pairs over $k$ implies abundance for projective lc 3-fold pairs over $k$.

These are the main results of Xu24.

Lean: not yet in Lean.

After Theorem 11.4.13, abundance for 3-folds with $p > 3$ is reduced to nef divisors $K_X + \Delta$ with $\kappa = 0$ and numerical dimension $1$ or $2$; the cases $\nu = 0$ and $\nu = 3$ are known. A preprint of Bernasconi, Witaszek and Xu (BWX26) claims abundance for 3-folds in every characteristic $p > 42$; the claim is recent, its argument has not been checked by the community, and the handbook does not rely on it.

**Lemma 11.4.14 (crepant models).** Let $g \colon Y \to X$ be a proper birational morphism of normal projective varieties over $k$, $D$ a $\mathbb{Q}$-Cartier $\mathbb{Q}$-divisor on $X$ and $F \ge 0$ a $g$-exceptional $\mathbb{Q}$-divisor with $g^* D + F$ $\mathbb{Q}$-Cartier.

1. For every $m \ge 1$ with $mD$ Cartier and $mF$ integral, $H^0(Y, m(g^* D + F)) = H^0(X, mD)$, and $\kappa(g^* D + F) = \kappa(D)$.
2. $D$ is pseudo-effective if and only if $g^* D$ is pseudo-effective.

Lean: not yet in Lean.

Applied to a dlt modification, with $D = K_X + \Delta$ and $F = 0$, the lemma says that pseudo-effectivity, the Kodaira dimension and the log canonical ring of an lc pair are those of any of its dlt modifications. Every statement of Theorem 11.4.13 can therefore be proved on a $\mathbb{Q}$-factorial dlt model.

### Proof in words

The lc program reduces to the dlt program in three moves. A dlt modification replaces $(X, \Delta)$ by a $\mathbb{Q}$-factorial dlt pair with the same log canonical divisor up to pullback, and it is constructed by running a program over $X$ on a log resolution, which is where the klt program of the previous section and of the chapter before it enters. The flips of a dlt pair whose flipping locus meets the reduced boundary are controlled by special termination: on the components of $\lfloor \Delta_Y \rfloor$ the program induces a program of surfaces, which terminates by the surface theory of the second chapter of this volume. The remaining flips are klt flips. The new difficulty in characteristic $p$ is that lc centres need not be normal and adjunction to them is weaker, and Waldron's work handles this for $p > 5$ using the normality of plt centres in that range.

Xu's nonvanishing theorem works on a dlt model and splits along the lc centres: if $\lfloor \Delta \rfloor \ne 0$ the problem passes to a surface by adjunction, and if the pair is klt the known nonvanishing for klt 3-folds for $p > 3$ applies. The bound $p > 3$ is the range where the klt program, Theorem 11.4.5, is available.

### Examples

**Example 11.4.15 (the cone over a plane cubic).** Let $C \subseteq \mathbb{P}^2$ be a smooth plane cubic over $k$, in any characteristic, and $X = \operatorname{Spec} k[x, y, z]/(h)$ the affine cone, with $h$ the cubic form. The blow-up $g \colon Y \to X$ of the vertex is the total space of $\mathcal{O}_C(-1)$, with exceptional divisor $E$ the zero section, $E \cong C$, and $\mathcal{O}_E(E) \cong \mathcal{O}_C(-1)$, of degree $-3$. The surface $X$ is Gorenstein, a hypersurface, so $K_X$ is Cartier and $K_Y = g^* K_X + aE$ for an integer $a$. Adjunction on the smooth surface $Y$ gives
$$0 = \deg K_E = (K_Y + E) \cdot E = (a + 1) E^2 = -3(a + 1),$$
since $g^* K_X \cdot E = 0$. So $a = -1$: the cone is lc and not klt, by Theorem 4.2.19, and $g \colon (Y, E) \to X$ is a dlt modification, with $(Y, E)$ smooth with a smooth boundary. Nothing in the computation depends on the characteristic. The F-splitting of the cone does depend on it: by Example 5.6.18 it is F-split exactly when $C$ is ordinary.

**Example 11.4.16 (a non-klt boundary in $\mathbb{A}^3$).** Let $S = \{h = 0\} \subseteq \mathbb{A}^3$ be the cone of Example 11.4.15, now as a divisor, and $c \ge 0$. The blow-up $\pi \colon V \to \mathbb{A}^3$ of the origin has exceptional divisor $E \cong \mathbb{P}^2$, the strict transform $S'$ meets $E$ in the smooth cubic $C$ transversally, and $\pi^* S = S' + 3E$, $K_V = \pi^* K_{\mathbb{A}^3} + 2E$. So $\pi$ is a log resolution of $(\mathbb{A}^3, cS)$ in every characteristic, and
$$K_V + cS' + (3c - 2)E = \pi^*(K_{\mathbb{A}^3} + cS).$$
The pair is lc if and only if $c \le 1$ and $3c - 2 \le 1$, that is $c \le 1$, and klt if and only if $c < 1$. For $c = 1$ the discrepancy of $E$ is $-1$, so $(\mathbb{A}^3, S)$ is lc and not plt, and the lc centres are $S$ and the origin. Adjunction to $S$ gives back the lc surface of Example 11.4.15, as part 1 of Theorem 4.5.17 predicts.

**Example 11.4.17 (an lc 3-fold with $\kappa = 0$).** Let $X = \mathbb{P}^3$ and $\Delta = H_0 + H_1 + H_2 + H_3$ the four coordinate planes. Then $(X, \Delta)$ is lc, toric with its toric boundary, and $K_X + \Delta \sim 0$. So $\kappa(K_X + \Delta) = 0$, $K_X + \Delta$ is semiample, and the log canonical ring is $k[t]$. The pair is already dlt, so it is its own dlt modification; no program is needed. Replacing $\Delta$ by $\Delta' = H_0 + H_1 + H_2 + Q$ with $Q$ a smooth quadric gives $K_X + \Delta' \sim \mathcal{O}(1)$, which is ample; the pair is lc wherever the four surfaces meet transversally, and it is a log canonical model of itself in that case.

### Proof

*Proof of Lemma 11.4.14.* Part 1. Put $L = \mathcal{O}_X(mD)$, a line bundle, and $G = mF$, an effective $g$-exceptional integral divisor. Since $X$ is normal and $g$ is birational and proper, $g_* \mathcal{O}_Y = \mathcal{O}_X$, and $g_* \mathcal{O}_Y(G) = \mathcal{O}_X$: a rational function $s$ with $\operatorname{div}(s) + G \ge 0$ near $g^{-1}(U)$, for $U \subseteq X$ open, has $\operatorname{div}(s) \ge 0$ on $U$ outside the image of $\operatorname{Supp} G$, which has codimension at least $2$, so $s$ is regular on $U$ by normality. The projection formula gives
$$H^0(Y, g^* L \otimes \mathcal{O}_Y(G)) = H^0(X, L \otimes g_* \mathcal{O}_Y(G)) = H^0(X, L).$$
Applying this to all multiples $m$ in the semigroup of $m$ with $mD$ Cartier and $mF$ integral gives the equality of Kodaira dimensions, since the Kodaira dimension can be computed on any such arithmetic progression.

Part 2. Fix an ample divisor $A$ on $X$ and an ample divisor $A_Y$ on $Y$. If $D$ is pseudo-effective, then $D + \epsilon A$ is big for every $\epsilon > 0$, and by part 1 with $F = 0$, $h^0(Y, mg^*(D + \epsilon A)) = h^0(X, m(D + \epsilon A))$ grows like $m^{\dim X}$, so $g^*(D + \epsilon A)$ is big; letting $\epsilon \to 0$, $g^* D$ is a limit of big classes and so pseudo-effective. Conversely, let $g^* D$ be pseudo-effective and $\epsilon > 0$. The divisor $g^* A$ is big, so $g^* A \sim_\mathbb{Q} \delta A_Y + E'$ for some $\delta > 0$ and $E' \ge 0$, and
$$g^*(D + \epsilon A) \sim_\mathbb{Q} (g^* D + \epsilon \delta A_Y) + \epsilon E'$$
is a big divisor plus an effective one, hence big. By part 1, $D + \epsilon A$ is big. As $\epsilon$ is arbitrary, $D$ is pseudo-effective. $\square$

The computations of Examples 11.4.15 and 11.4.16 are complete as given. For Example 11.4.16 the two facts used are that the strict transform of a cone with vertex at the origin meets $E = \mathbb{P}(T_0 \mathbb{A}^3)$ in the projectivized tangent cone, which is $C$, and that $\pi^* S$ has multiplicity $3$ along $E$ because $h$ is homogeneous of degree $3$.

### Exercises

1. (A) Let $C \subseteq \mathbb{P}^2$ be a smooth plane curve of degree $d$ and $X$ its affine cone. Compute the discrepancy of the exceptional divisor of the blow-up of the vertex, and show that $X$ is klt if and only if $d \le 2$ and lc if and only if $d \le 3$, in every characteristic.
2. (A) In Example 11.4.16, replace $h$ by a homogeneous polynomial of degree $d$ defining a smooth plane curve, and show that the log canonical threshold of $\{h = 0\}$ at the origin is $\min(1, \frac3d)$ in every characteristic.
3. (B) Let $(X, \Delta)$ be an lc pair with a dlt modification $g \colon (Y, \Delta_Y) \to X$. Show that $R(X, K_X + \Delta) \cong R(Y, K_Y + \Delta_Y)$ as graded rings, using Lemma 11.4.14, and explain why this needs $F = 0$ only for part 2 of the lemma.
4. (B) Give an example showing that part 2 of Lemma 11.4.14 fails if $g^* D$ is replaced by $g^* D - E$ with $E$ effective exceptional: find a surface $X$, a divisor $D$ that is pseudo-effective, and a blow-up with $g^* D - E$ not pseudo-effective.
5. (B) In Example 11.4.17, check that $(\mathbb{P}^3, H_0 + H_1 + H_2 + Q)$ is lc when $Q$ is a smooth quadric that meets the coordinate planes and their intersections transversally, and that it is not dlt if $Q$ contains a coordinate point.
6. (C) Let $X$ be the cone over a smooth cubic surface $T \subseteq \mathbb{P}^3$. Compute the discrepancy of the exceptional divisor of the blow-up of the vertex, decide whether $X$ is klt, and compare with the cone over a smooth quartic surface, which is lc and not klt; check that both computations hold in every characteristic.

### Lean

The statements of this section are not in Lean. Lemma 11.4.14 is characteristic free and belongs with the comparison of section rings under birational maps.

### Notes and history

Waldron established the lc program for 3-folds in characteristic $p > 5$ (Wal18), and Hashizume, Nakamura and Tanaka proved the termination of a program for every projective lc 3-fold pair over a perfect field of characteristic $p > 5$, together with relative versions (HNT20). Zheng Xu proved nonvanishing and the case $\kappa \ge 1$ of abundance for lc 3-folds in characteristic $p > 3$, and reduced lc abundance to klt abundance (Xu24). The preprint BWX26 claims abundance for 3-folds in characteristic $p > 42$; it is recorded here as a claim. The dlt modification in characteristic $0$ is in Kol13, Section 1.4, and the cone computations are those of KM98, Section 3.1.
