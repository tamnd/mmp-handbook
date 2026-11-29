---
title: Kollár's condition and hulls
nodes: []
sources: [Kol23, Kol08, Con00, Laz04, KSB88, Vie95]
reads_with: []
requires: [4.2, P1.11, P3.13, P4.5, P8.7, P8.9]
level: research
kind: theorem
status: drafted
drafted_by: writer@claude-opus-5-5
reviewed_by: []
---
## Kollár's condition and hulls

### Statement

Throughout, $f \colon X \to S$ is a flat morphism of finite type whose fibres are demi-normal of pure dimension $n$, and $U \subseteq X$ is an open set as in Definition 13.4.2, with inclusion $j \colon U \to X$.

**Definition 13.4.11 (hulls).** Let $F$ be a coherent sheaf on $X$ whose restriction to $U$ is invertible. The *hull* of $F$ is $F^{[**]} = j_*(F|_U)$. By Lemma 13.4.4 it does not depend on $U$. For every integer $m$ the sheaf $\omega^{[m]}_{X/S}$ of Definition 13.4.3 is the hull of $\omega_{U/S}^{\otimes m}$, and on a single demi-normal scheme $X_s$ the sheaf $\omega^{[m]}_{X_s}$ is the hull of $\omega_{X_s}^{\otimes m}$, the reflexive power of Chapter 1 (slc pairs).

**Definition 13.4.12 (Kollár's condition).** Let $\Delta$ be a relative Mumford $\mathbb{Q}$-divisor and $m$ an integer with $m\Delta$ integral. The family $f \colon (X, \Delta) \to S$ satisfies *Kollár's condition for $m$* if $\omega^{[m]}_{X/S}(m\Delta)$ is flat over $S$ and for every $s \in S$ the natural map
$$\omega^{[m]}_{X/S}(m\Delta)|_{X_s} \longrightarrow \omega^{[m]}_{X_s}(m\Delta_s)$$
is an isomorphism. It satisfies *Kollár's condition* if this holds for every such $m$. *Viehweg's condition* asks only that $\omega^{[r]}_{X/S}(r\Delta)$ be invertible for some $r > 0$, that is, that $K_{X/S} + \Delta$ be $\mathbb{Q}$-Cartier. Kollár shows that a family satisfies Kollár's condition if and only if the sheaves $\omega^{[m]}_{X/S}(m\Delta)$ commute with every base change $S' \to S$ (Kol23).

**Lemma 13.4.13 (hulls over a discrete valuation ring).** Let $S = \operatorname{Spec} R$ with $R$ a discrete valuation ring with uniformizer $t$ and closed point $0$. Let $L$ be an invertible sheaf on $U$ and $G = j_* L$, and assume that $G$ is coherent. Let $j_0 \colon U_0 \to X_0$ be the inclusion.

1. The sheaf $G$ is flat over $S$.
2. The natural map $G|_{X_0} = G/tG \to j_{0*}(L|_{U_0})$ is injective.
3. This map is an isomorphism if and only if $G/tG$ is $S_2$ as a sheaf on $X_0$.

Lean: not yet in Lean.

**Proposition 13.4.14 (quotients of Gorenstein families).** Let $g \colon Y \to S$ be a flat quasi-projective morphism with Gorenstein demi-normal fibres, and let a finite group $H$ act on $Y$ over $S$. Assume that for every $s \in S$ the fixed locus in $Y_s$ of every element $h \neq 1$ has codimension at least $2$ in $Y_s$. Let $\pi \colon Y \to X = Y/H$ be the quotient, and assume that the fibres of $X \to S$ are demi-normal. Then $X \to S$ is flat, $X_s = Y_s/H$ for every $s$, and $X \to S$ satisfies Kollár's condition with $\Delta = 0$.

Lean: not yet in Lean.

**Lemma 13.4.15 (finitely many powers suffice).** Assume $\Delta = 0$, that $\omega^{[r]}_{X/S}$ is invertible for some $r > 0$, and that Kollár's condition holds for $m = 0, 1, \dots, r - 1$. Then Kollár's condition holds for every integer $m$.

Lean: not yet in Lean.

**Theorem 13.4.16 (Kollár's condition over reduced bases; Kollár; cited).** Let $S$ be reduced and $f \colon X \to S$ a locally stable family with $\Delta = 0$. Then for every integer $m$ the sheaf $\omega^{[m]}_{X/S}$ is flat over $S$ and commutes with every base change $S' \to S$. In particular a locally stable family over a reduced base satisfies Kollár's condition. This is in Kol23, in the chapter on locally stable families; over a smooth curve it rests on the fact that the special fibre of an slc pair $(X, X_0)$ with $X_0$ Cartier is $S_2$ in a strong sense, so that Lemma 13.4.13 applies to every $\omega^{[m]}_X$.

Lean: not yet in Lean.

**Theorem 13.4.17 (the universal hull and local closedness; Kollár; cited).** Let $f \colon X \to S$ be flat and projective with demi-normal fibres, $\Delta$ a relative Mumford $\mathbb{Q}$-divisor and $m$ an integer with $m\Delta$ integral. There is a monomorphism $S^{m} \to S$, which is a disjoint union of locally closed subschemes of $S$ and is injective on points, such that a morphism $T \to S$ factors through $S^m$ if and only if the pullback family $(X_T, \Delta_T) \to T$ satisfies Kollár's condition for $m$. This is the theorem on hulls of Kol08, in the form of Kol23.

Lean: not yet in Lean.

**Theorem 13.4.18 (openness of slc and of ampleness; cited).** Let $f \colon (X, \Delta) \to S$ be flat and projective with demi-normal fibres and $K_{X/S} + \Delta$ $\mathbb{Q}$-Cartier, with $S$ reduced.

1. The set of $s \in S$ such that $(X_s, \Delta_s)$ is slc is open (Kol23).
2. The set of $s \in S$ such that $(K_{X/S} + \Delta)|_{X_s}$ is ample is open (Laz04, Theorem 1.2.17).

Lean: not yet in Lean.

### Proof in words

Pushforward is left exact. Applied to multiplication by the uniformizer, it shows that the hull is torsion free, hence flat over a discrete valuation ring, and that its restriction to the special fibre injects into the hull on the special fibre. The two agree on the open set $U_0$, so the map is an isomorphism exactly when the restriction has no sections supported in codimension $2$ to add, that is, when it is $S_2$. For a quotient of a Gorenstein family by a finite group, the invariant part of the pushforward of $\omega^{\otimes m}$ is a direct summand of a flat sheaf that commutes with base change, and taking invariants commutes with base change in characteristic $0$. For the general statement, an invertible $\omega^{[r]}$ lets one twist any power into the range $0 \leq m < r$.

### Examples

**Example 13.4.19 (the smoothing of $\frac14(1,1)$ satisfies Kollár's condition).** In Example 13.4.8 the family is $\mathcal{X} = Y/\mu_2$ with $Y = \{uv = w^2 + t\} \subseteq \mathbb{A}^4$ and $\mu_2$ acting by $-1$ on $u, v, w$. The morphism $Y \to \mathbb{A}^1$ is flat, its fibres are hypersurfaces, hence Gorenstein, and they are smooth for $t \neq 0$ and the $A_1$ singularity for $t = 0$. The only fixed point of $-1$ on any fibre is the origin of $Y_0$, which has codimension $2$. By Proposition 13.4.14 the family satisfies Kollár's condition. Concretely, $\omega_{Y/\mathbb{A}^1}$ is generated by the residue form $\eta = du \wedge dv \wedge dw / d(uv - w^2 - t)$ restricted to the fibres, on which $\mu_2$ acts by $-1$. So $\omega^{[m]}_{\mathcal{X}/\mathbb{A}^1}$ is the module of invariants of $\mathcal{O}_Y \cdot \eta^{m}$: for $m$ even it is free with generator $\eta^m$, and for $m$ odd it is generated by $u\eta^m, v\eta^m, w\eta^m$. Both descriptions are compatible with setting $t = 0$.

**Example 13.4.20 (the degeneration of $\mathbb{P}^1 \times \mathbb{P}^1$ fails for $m = 2$).** Let $\mathcal{Y} \to \mathbb{A}^1$ be the family of Example 13.4.10, with $\Delta = 0$. Every fibre is Cohen-Macaulay: $\mathbb{P}^1 \times \mathbb{P}^1$ is smooth, and the cone over a rational normal curve is Cohen-Macaulay. So $\mathcal{Y} \to \mathbb{A}^1$ is a flat Cohen-Macaulay morphism, and its relative dualizing sheaf $\omega_{\mathcal{Y}/\mathbb{A}^1}$ is flat and commutes with base change (Con00). It is $S_2$ on every fibre, so it equals its hull and Kollár's condition holds for $m = 1$. Suppose that it holds for $m = 2$. The surface $\mathbb{P}(1,1,4)$ has $\omega^{[2]} = \mathcal{O}(-12)$, which is invertible by Example P8.7.16, because $4$ divides $12$. So $\omega^{[2]}_{\mathcal{Y}/\mathbb{A}^1}$ is a coherent sheaf, flat over $\mathbb{A}^1$, whose restriction to $\mathcal{Y}_0$ is invertible. By the local criterion of flatness it is invertible near $\mathcal{Y}_0$, and it is invertible over $t \neq 0$ because $\mathcal{Y}$ is smooth there. Proposition 13.4.7 then gives $K_{\mathbb{P}^1 \times \mathbb{P}^1}^2 = K_{\mathbb{P}(1,1,4)}^2$, that is $8 = 9$, a contradiction. So Kollár's condition fails for $m = 2$. By Lemma 13.4.13, the restriction of $\omega^{[2]}_{\mathcal{Y}/\mathbb{A}^1}$ to $\mathcal{Y}_0$ is a subsheaf of $\mathcal{O}_{\mathbb{P}(1,1,4)}(-12)$ that agrees with it away from the vertex and is not $S_2$ at the vertex.

### Proof

*Proof of Lemma 13.4.13.* Part 1. The morphism $U \to S$ is flat, so $t$ is a nonzerodivisor on $\mathcal{O}_U$ and on the invertible sheaf $L$. The sequence $0 \to L \xrightarrow{t} L \to L|_{U_0} \to 0$ is exact on $U$, and $j_*$ is left exact, so
$$0 \to G \xrightarrow{t} G \to j_*(L|_{U_0})$$
is exact. In particular $G$ has no $t$-torsion. A finite module over a discrete valuation ring without torsion is flat, and flatness over $R$ is checked on stalks, so $G$ is flat over $S$.

Part 2. The exact sequence of part 1 shows that $G/tG$ injects into $j_*(L|_{U_0})$, and $j_*(L|_{U_0}) = j_{0*}(L|_{U_0})$ as sheaves supported on $X_0$.

Part 3. Let $Z_0 = X_0 \setminus U_0$, of codimension at least $2$ in $X_0$. Put $M = j_{0*}(L|_{U_0})$. Sections of $M$ over an open set $W$ are sections of $L$ over $W \cap U_0$, so a section of $M$ supported on $Z_0$ vanishes and every section of $M$ over $W \setminus Z_0$ extends uniquely to $W$. In local cohomology this says $\mathcal{H}^0_{Z_0}(M) = \mathcal{H}^1_{Z_0}(M) = 0$, so $M$ has depth at least $2$ at the points of $Z_0$. At the points of $U_0$ the sheaf $M$ is invertible on the $S_2$ scheme $X_0$. So $M$ is $S_2$, and if $G/tG \to M$ is an isomorphism then $G/tG$ is $S_2$. Conversely, let $G/tG$ be $S_2$. At every point $x \in Z_0$ the ring $\mathcal{O}_{X_0, x}$ has dimension at least $2$, so $G/tG$ has depth at least $2$ at $x$, and the module form of Proposition P1.11.4 (a finite module of depth at least $2$ along $Z_0$ has the extension property across $Z_0$) gives $G/tG = j_{0*}((G/tG)|_{U_0})$. On $U_0$ the sheaf $G/tG$ equals $L|_{U_0}$, so $G/tG = M$. $\square$

*Proof of Proposition 13.4.14.* Put $A = \pi_* \mathcal{O}_Y$, a coherent sheaf of $\mathcal{O}_X$-algebras with an action of $H$, so that $\mathcal{O}_X = A^H$. The Reynolds operator $\rho = \frac{1}{|H|} \sum_{h \in H} h$ of Lemma P8.9.2 is $\mathcal{O}_X$-linear and is a projection of $A$ onto $A^H$. So $\mathcal{O}_X$ is a direct summand of $A$, and $A$ is flat over $S$ because $Y$ is, so $X$ is flat over $S$. For any $H$-equivariant sheaf $N$ on $Y$ and any $s \in S$, the projection $\rho$ commutes with $- \otimes \kappa(s)$, so $(\pi_* N)^H \otimes \kappa(s) = (\pi_* N \otimes \kappa(s))^H$. With $N = \mathcal{O}_Y$ this gives $X_s = Y_s / H$.

Let $B \subseteq Y$ be the union of the fixed loci of the elements $h \neq 1$, a closed subset, and $V = X \setminus \pi(B)$. The morphism $\pi$ is finite, so $\pi(B)_s = \pi(B_s)$ has codimension at least $2$ in $X_s$. Over $V$ the morphism $\pi$ is étale, so $V \to S$ is flat with Gorenstein fibres and $\pi^* \omega_{V/S} = \omega_{\pi^{-1}V/S}$. Shrinking, assume that $V \subseteq U$. For an integer $m$ put
$$F_m = (\pi_* \omega_{Y/S}^{\otimes m})^H.$$
The sheaf $\omega_{Y/S}^{\otimes m}$ is invertible, flat over $S$, and commutes with base change because $g$ is Gorenstein (Con00). So $F_m$ is a direct summand of the flat sheaf $\pi_* \omega_{Y/S}^{\otimes m}$, hence flat, and by the previous paragraph $F_m|_{X_s} = (\pi_{s*} \omega_{Y_s}^{\otimes m})^H$. On $V$, Galois descent along the étale cover $\pi^{-1}V \to V$ gives $F_m|_V = \omega_{V/S}^{\otimes m}$. By Lemma 13.4.4 applied to $Y \to S$ and the closed set $\pi^{-1}(X \setminus V)$, the sheaf $\omega_{Y/S}^{\otimes m}$ is the pushforward of its restriction to $\pi^{-1}V$. Pushforward commutes with taking invariants, so $F_m = j_{V*}(\omega_{V/S}^{\otimes m}) = \omega^{[m]}_{X/S}$. The same argument over the point $s$ gives $(\pi_{s*} \omega_{Y_s}^{\otimes m})^H = \omega^{[m]}_{X_s}$. Hence $\omega^{[m]}_{X/S}$ is flat and $\omega^{[m]}_{X/S}|_{X_s} = \omega^{[m]}_{X_s}$ for every $m$. $\square$

*Proof of Lemma 13.4.15.* Write $m = m_0 + qr$ with $0 \leq m_0 < r$ and $q \in \mathbb{Z}$, and let $P = \omega^{[r]}_{X/S}$, invertible. Tensor product with an invertible sheaf commutes with $j_*$, so
$$\omega^{[m_0]}_{X/S} \otimes P^{\otimes q} = j_*\big(\omega_{U/S}^{\otimes m_0} \otimes \omega_{U/S}^{\otimes qr}\big) = \omega^{[m]}_{X/S}.$$
The left side is flat over $S$, as a flat sheaf twisted by an invertible one. By Proposition 13.4.7, $P|_{X_s} = \omega^{[r]}_{X_s}$, which is invertible, and the same computation on $X_s$ gives $\omega^{[m_0]}_{X_s} \otimes (\omega^{[r]}_{X_s})^{\otimes q} = \omega^{[m]}_{X_s}$. Hence
$$\omega^{[m]}_{X/S}|_{X_s} = \omega^{[m_0]}_{X/S}|_{X_s} \otimes P^{\otimes q}|_{X_s} = \omega^{[m_0]}_{X_s} \otimes (\omega^{[r]}_{X_s})^{\otimes q} = \omega^{[m]}_{X_s},$$
using Kollár's condition for $m_0$. $\square$

### Exercises

1. (A) Let $X$ be a normal surface and $F$ a torsion-free coherent sheaf of rank $1$. Show that the hull $F^{[**]}$ is the double dual $F^{**}$, using Theorem P1.11.22.
2. (A) In Example 13.4.19 check that $u\eta, v\eta, w\eta$ generate the invariants of $\mathcal{O}_Y \cdot \eta$ and that the module they generate over the invariant ring is not free at the origin of $\mathcal{X}_0$.
3. (B) Let $R$ be a discrete valuation ring and $X \to \operatorname{Spec} R$ flat with $S_2$ fibres. Show that if $L$ is an invertible sheaf on $X$, then Lemma 13.4.13 applies to $L|_U$ and the map of part 2 is an isomorphism.
4. (B) Let $\mathcal{X} \to \mathbb{A}^1$ be the family of Example 13.4.9. Use Proposition 13.4.14 on the chart $\sigma = 1$ and the smoothness of the other charts to show that the family satisfies Kollár's condition.
5. (B) Let $Y = \mathbb{A}^2 \times \mathbb{A}^1_t$ with $\mu_3$ acting by $(x, y) \mapsto (\zeta x, \zeta y)$. Show that $X = Y/\mu_3$ is the trivial family of the cone over the twisted cubic, compute that $\omega^{[3]}_X$ is invertible and $\omega_X$ is not, and verify Kollár's condition directly.
6. (C) In Example 13.4.20 compute the length of the cokernel of $\omega^{[2]}_{\mathcal{Y}/\mathbb{A}^1}|_{\mathcal{Y}_0} \to \mathcal{O}_{\mathbb{P}(1,1,4)}(-12)$ at the vertex, using the difference of the Euler characteristics of the fibres of $\omega^{[2]}$.

### Lean

None of the statements of this section is in Lean. Mathlib has local cohomology and depth only in a basic form, and no relative dualizing sheaves.

### Notes and history

The condition that all reflexive powers of the relative canonical sheaf commute with base change was proposed by Kollár in the early 1990s, after Kollár and Shepherd-Barron had used $\mathbb{Q}$-Gorenstein smoothings of surfaces in KSB88. Viehweg used the condition that some reflexive power is invertible in his construction of quasi-projective moduli spaces (Vie95). Over reduced bases the two conditions agree for locally stable families by Theorem 13.4.16; over Artinian bases they differ, and Kollár's book Kol23 explains why Kollár's condition is the right one for the moduli functor. The theory of hulls and husks, and the local closedness of Theorem 13.4.17, are in Kol08 and in Kol23.
