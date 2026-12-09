---
title: The sheaves O(n) and graded modules
nodes: []
sources: [Vak25, Har77, GW20, EGA1, Stacks]
reads_with: [Vak25:ch15, Har77:II.5, GW20:ch13]
requires: [P2.5, P2.6, P3.2, P3.5, P3.6]
level: prereq
kind: theorem
status: drafted
drafted_by: writer@claude-opus-5-5
reviewed_by: []
---
## The sheaves O(n) and graded modules

This section answers the question of how a graded module gives a sheaf on $\operatorname{Proj} S$, and which sheaves arise in this way. Every quasi-coherent sheaf arises (Theorem P3.6.14), and on projective space the twists $\mathcal{O}(m)$ of the structure sheaf have the forms of degree $m$ as global sections (Theorem P3.6.12).

### A worked example

Let $k$ be a field, $S = k[x_0, x_1, x_2]$, $X = \mathbb{P}^2_k$, and let $I = (x_0, x_1)$, the homogeneous ideal of the point $p = [0 : 0 : 1]$. We compute the sheaf $\widetilde{I}$, a resolution of it by twisting sheaves, and its twisted global sections.

On the charts, with $c_i = x_i/x_2$, the module $I_{(x_0)}$ contains $x_0/x_0 = 1$, so $\widetilde{I} = \mathcal{O}$ on $D_+(x_0)$, and in the same way on $D_+(x_1)$. On $D_+(x_2) = \operatorname{Spec} k[c_0, c_1]$ it is the ideal $I_{(x_2)} = (c_0, c_1)$ of the origin. So $\widetilde{I}$ is the ideal sheaf $\mathcal{I}_p$ of the reduced point $p$, as part 1 of Corollary P3.6.15 says. It is not invertible: its stalk at $p$ is the maximal ideal of $k[c_0, c_1]_{(c_0, c_1)}$, which needs two generators.

The ideal $I$ has a resolution by graded modules,
$$0 \to S(-2) \xrightarrow{\ \beta\ } S(-1)^{\oplus 2} \xrightarrow{\ \alpha\ } I \to 0, \qquad \alpha(u, v) = u x_0 + v x_1, \quad \beta(w) = (x_1 w, -x_0 w).$$
The map $\alpha$ preserves degrees, because $u, v \in S(-1)_d = S_{d-1}$, and it is surjective by the definition of $I$. If $u x_0 + v x_1 = 0$, then $x_0$ divides $v x_1$, so $v = -x_0 w$ and then $u = x_1 w$ for some $w$. So the kernel of $\alpha$ is the image of $\beta$, and $\beta$ is injective. Since $M \mapsto \widetilde{M}$ is exact (part 3 of Proposition P3.6.11), this gives an exact sequence of sheaves
$$0 \to \mathcal{O}(-2) \to \mathcal{O}(-1)^{\oplus 2} \to \mathcal{I}_p \to 0.$$

The twisted global sections are the forms that vanish at $p$. The ideal $I$ is prime and does not contain $x_2$, so it is saturated, and part 1 of Corollary P3.6.15 gives $\Gamma(X, \mathcal{I}_p(m)) = I_m$ inside $\Gamma(X, \mathcal{O}(m)) = S_m$. Directly: a form $F \in S_m$ is a section of $\mathcal{I}_p(m)$ exactly when $F/x_2^m = F(c_0, c_1, 1)$ lies in $(c_0, c_1)$, that is, when $F(0, 0, 1) = 0$. So $\dim_k \Gamma(X, \mathcal{I}_p(m)) = \binom{m + 2}{2} - 1$ for $m \geq 0$. For $m = 1$ the sections are spanned by $x_0$ and $x_1$, the lines through $p$, and for $m = 2$ they form the $5$-dimensional space of conics through $p$.

Another ideal gives the same sheaf. Let $J = I \cdot (x_0, x_1, x_2) = (x_0^2, x_0 x_1, x_0 x_2, x_1^2, x_1 x_2)$. Since $x_i I \subseteq J \subseteq I$ for every $i$, the two ideals agree after inverting any $x_i$, so $\widetilde{J} = \widetilde{I} = \mathcal{I}_p$, and $J^{\mathrm{sat}} = I$. The two modules differ only in degree $1$: $J_1 = 0$, while $\Gamma(X, \widetilde{J}(1)) = \Gamma(X, \mathcal{I}_p(1)) = k x_0 \oplus k x_1$, and $J_m = I_m$ for $m \geq 2$, because $S_{m - 1}$ is spanned by multiples of the $x_i$. So the map $J_m \to \Gamma(X, \widetilde{J}(m))$ is an isomorphism for $m \geq 2$ but not for $m = 1$, as Exercise 7 predicts for large $m$.

### Statement

Let $S$ be a graded ring and $X = \operatorname{Proj} S$. A *graded $S$-module* is an $S$-module $M = \bigoplus_{n \in \mathbb{Z}} M_n$ with $S_d M_n \subseteq M_{d + n}$. For an integer $l$, the *twist* $M(l)$ is the same module with $M(l)_n = M_{l + n}$. For $f \in S_d$ with $d > 0$, the localization $M_f$ is graded by $\deg(m/f^k) = \deg m - kd$, and $M_{(f)} = (M_f)_0$ is an $S_{(f)}$-module.

**Definition P3.6.10 (the sheaf of a graded module).** The sheaf $\widetilde{M}$ on $X$ is the $\mathcal{O}_X$-module glued from the sheaves $(M_{(f)})^\sim$ on $D_+(f) = \operatorname{Spec} S_{(f)}$, for $f$ homogeneous of positive degree, along the isomorphisms of Proposition P3.6.11. The *twisting sheaves* are $\mathcal{O}_X(l) = S(l)^\sim$, and for an $\mathcal{O}_X$-module $\mathcal{F}$ write $\mathcal{F}(l) = \mathcal{F} \otimes_{\mathcal{O}_X} \mathcal{O}_X(l)$.

Lean: not in Lean as stated. Mathlib has the degree $0$ part of a homogeneous localization, `HomogeneousLocalization.Away`, for rings, and no sheaf of a graded module.

**Proposition P3.6.11 (the sheaf of a graded module).** Let $M$ be a graded $S$-module.

1. For $f \in S_d$ and $g \in S_e$ with $d, e > 0$ and $h = g^d/f^e$, the natural map $(M_{(f)})_h \to M_{(fg)}$ is an isomorphism. So $\widetilde{M}$ is well defined, it is quasi-coherent, and $\widetilde{M}|_{D_+(f)} \cong (M_{(f)})^\sim$.
2. The stalk of $\widetilde{M}$ at $\mathfrak{p}$ is $M_{(\mathfrak{p})}$, the degree $0$ part of the localization of $M$ at the homogeneous elements of $S$ outside $\mathfrak{p}$.
3. The functor $M \mapsto \widetilde{M}$ is exact and commutes with direct sums. $\widetilde{S} = \mathcal{O}_X$.
4. Assume that $S$ is generated by $S_1$ as an $S_0$-algebra. Then $\mathcal{O}_X(l)$ is invertible for every $l$, $(M \otimes_S N)^\sim \cong \widetilde{M} \otimes_{\mathcal{O}_X} \widetilde{N}$ for graded modules $M, N$, and so $\mathcal{O}_X(l) \otimes \mathcal{O}_X(m) \cong \mathcal{O}_X(l + m)$ and $\widetilde{M}(l) \cong M(l)^\sim$.

Lean: not in Lean as stated.

**Theorem P3.6.12 (sections of $\mathcal{O}(m)$ on projective space).** Let $A$ be a ring, $S = A[x_0, \dots, x_n]$ with $n \geq 1$, and $X = \mathbb{P}^n_A$. For every $m \in \mathbb{Z}$ the map $S_m \to \Gamma(X, \mathcal{O}_X(m))$ is an isomorphism. In particular $\Gamma(X, \mathcal{O}_X(m)) = 0$ for $m < 0$, and $\Gamma_*(\mathcal{O}_X) = \bigoplus_m \Gamma(X, \mathcal{O}_X(m)) \cong S$ as graded rings.

Lean: not in Lean in this generality. For $\mathbb{P}^2_k$ over a field $k$, in the language of divisors, mmp-lean proves the dimension count as `MinimalModel.h0_planeLine` and the vanishing for $m < 0$ as `MinimalModel.sections_planeLine_eq_bot`, in `MinimalModel/Fidelity/ProjectivePlaneSections.lean`; see the Lean part of this section.

For an invertible sheaf $\mathcal{L}$ on a scheme $X$ and $s \in \Gamma(X, \mathcal{L})$, let $X_s$ be the set of points $x$ where $s_x \notin \mathfrak{m}_x \mathcal{L}_x$, that is, where $s$ generates $\mathcal{L}_x$. If $e$ generates $\mathcal{L}$ on an open $U$ and $s|_U = g e$, then $X_s \cap U = U_g$, so $X_s$ is open.

**Lemma P3.6.13 (sections over $X_s$).** Let $X$ be a scheme with a finite cover by affine open sets whose pairwise intersections are quasi-compact. Let $\mathcal{L}$ be invertible, $s \in \Gamma(X, \mathcal{L})$ and $\mathcal{F}$ quasi-coherent.

1. If $t \in \Gamma(X, \mathcal{F})$ has $t|_{X_s} = 0$, then $s^n t = 0$ in $\Gamma(X, \mathcal{F} \otimes \mathcal{L}^n)$ for some $n \geq 0$.
2. For every $t \in \Gamma(X_s, \mathcal{F})$ there is $n \geq 0$ such that $s^n t \in \Gamma(X_s, \mathcal{F} \otimes \mathcal{L}^n)$ extends to a global section of $\mathcal{F} \otimes \mathcal{L}^n$.

The hypothesis holds if $X$ is Noetherian, and for $X = \operatorname{Proj} S$ with $S$ generated by finitely many elements of $S_1$ over $S_0$.

Lean: not in Lean as stated.

For an $\mathcal{O}_X$-module $\mathcal{F}$ on $X = \operatorname{Proj} S$ put $\Gamma_*(\mathcal{F}) = \bigoplus_{l \in \mathbb{Z}} \Gamma(X, \mathcal{F}(l))$. An element $a \in S_d$ defines a section of $\mathcal{O}_X(d)$, equal to $a/1 \in S(d)_{(f)}$ on every $D_+(f)$, and the maps $\mathcal{F}(l) \otimes \mathcal{O}_X(d) \to \mathcal{F}(l + d)$ of part 4 of Proposition P3.6.11 make $\Gamma_*(\mathcal{F})$ a graded $S$-module.

**Theorem P3.6.14 (quasi-coherent sheaves on Proj).** Let $S$ be generated as an $S_0$-algebra by finitely many elements of $S_1$, and $X = \operatorname{Proj} S$. For every quasi-coherent $\mathcal{F}$ on $X$ there is a natural isomorphism $\beta \colon \Gamma_*(\mathcal{F})^\sim \to \mathcal{F}$.

Lean: not in Lean as stated.

**Corollary P3.6.15 (closed subschemes of projective space).** Let $A$ be a ring and $S = A[x_0, \dots, x_n]$.

1. For a homogeneous ideal $I$, the ideal sheaf $\widetilde{I}$ is the ideal sheaf of the closed subscheme $\operatorname{Proj} S/I$ of $\mathbb{P}^n_A$, and $\Gamma_*(\widetilde{I}) = I^{\mathrm{sat}} = \{a \in S : x_i^k a \in I \text{ for all } i \text{ and some } k\}$.
2. Every closed subscheme $Z$ of $\mathbb{P}^n_A$ is $\operatorname{Proj} S/I$ for the saturated homogeneous ideal $I = \Gamma_*(\mathcal{I}_Z)$. Two homogeneous ideals give the same closed subscheme if and only if they have the same saturation.
3. A scheme projective over $A$ in the sense of Definition P3.4.29 is isomorphic to $\operatorname{Proj} T$ for a graded ring $T$ generated over $T_0 = A$ by finitely many elements of $T_1$.

Lean: not in Lean as stated.

### Proof in words

The sheaf of a graded module is built like the structure sheaf of Proj: on $D_+(f)$ it is the sheaf of the degree $0$ part of $M_f$. When $S$ is generated in degree $1$, the twist $S(l)$ becomes free on $D_+(x)$, $x \in S_1$, with generator $x^l$, so $\mathcal{O}(l)$ is a line bundle. A section of $\mathcal{O}(m)$ on projective space is a family of Laurent polynomials of degree $m$, one on each chart, that agree. As in Theorem P3.2.11 this forces a polynomial. Lemma P3.6.13 is Lemma P3.5.11 with a section of a line bundle in place of a function. It says that a section over $X_s$ is a global section divided by a power of $s$, and Theorem P3.6.14 is this statement read for all charts $D_+(x_i)$ at once. Applied to an ideal sheaf, it shows that every closed subscheme of projective space is cut out by homogeneous polynomials.

### Examples

**Example P3.6.16 (the line bundles on the projective line).** On $\mathbb{P}^1_k = \operatorname{Proj} k[x_0, x_1]$ put $t = x_1/x_0$ on $D_+(x_0)$ and $s = x_0/x_1$ on $D_+(x_1)$. The sheaf $\mathcal{O}(n)$ is free on $D_+(x_0)$ with generator $x_0^n$ and on $D_+(x_1)$ with generator $x_1^n$, and $x_1^n = t^n x_0^n$ on the overlap. A section is a pair $f(t) x_0^n = g(s) x_1^n$, that is, $f = t^n g(t^{-1})$. This is the line bundle $\mathcal{O}(n)$ of Example P2.6.9, and Theorem P3.6.12 recovers $\Gamma(\mathbb{P}^1, \mathcal{O}(n)) = k[x_0, x_1]_n$, of dimension $n + 1$ for $n \geq 0$.

**Example P3.6.17 (the sheaf $\mathcal{O}(1)$ on a weighted projective plane).** Let $S = k[x, y, z]$ with degrees $1, 1, 2$, as in Example P3.6.7. Here $S$ is not generated by $S_1$, and part 4 of Proposition P3.6.11 fails. On $D_+(z) = \operatorname{Spec} R$, $R = S_{(z)} = k[u, v, w]/(uw - v^2)$ with $u = x^2/z$, $v = xy/z$, $w = y^2/z$, the module $S(1)_{(z)}$ consists of the $a/z^k$ with $a$ of degree $2k + 1$. It is generated over $R$ by $x$ and $y$. Multiplication by $x$ maps it injectively into $S(2)_{(z)} = z R \cong R$, with image the ideal $(x^2/z, xy/z) = (u, v)$. The ideal $(u, v)$ needs two generators at the vertex, since $(u, v)/\mathfrak{m}(u, v)$ has dimension $2$ for $\mathfrak{m} = (u, v, w)$. So $\mathcal{O}(1)$ is not invertible at the vertex, while $\mathcal{O}(2)$ is invertible, being free on $D_+(z)$ with generator $z$ and on $D_+(x)$ and $D_+(y)$ with generators $x^2$ and $y^2$. The ideal $(u, v)$ is the ideal of the line $u = v = 0$ through the vertex of the cone, a Weil divisor that is not Cartier, as Chapter 8 explains.

**Example P3.6.18 (different modules, same sheaf).** Let $S = k[x_0, \dots, x_n]$. A graded module with $M_d = 0$ for $d \gg 0$, such as $k = S/S_+$, has $\widetilde{M} = 0$: every element of $M_{(x_i)}$ is $m/x_i^k$, and $m/x_i^k = x_i^l m / x_i^{k + l} = 0$ for large $l$. So $\widetilde{M}$ depends only on the $M_d$ for large $d$. For $I = (x_0^2, x_0 x_1)$ in $k[x_0, x_1]$, the sheaf $\widetilde{I}$ is $(x_0)^\sim$: on $D_+(x_1)$ it is the ideal $(t^2, t) = (t)$ of $k[t]$, $t = x_0/x_1$, and on $D_+(x_0)$ it is the unit ideal for both. The saturation is $I^{\mathrm{sat}} = (x_0)$, and the embedded point of $\operatorname{Spec} S/I$ at the origin of the cone does not show in $\operatorname{Proj}$.

**Example P3.6.19 (global sections of a subscheme).** Let $Z = V_+(x_0 x_1) \subseteq \mathbb{P}^1_k$, two reduced points by Example P3.6.6. Then $\Gamma(Z, \mathcal{O}_Z) = k \times k$, while the degree $0$ part of $T = k[x_0, x_1]/(x_0 x_1)$ is $k$. So the map $T \to \Gamma_*(\mathcal{O}_Z)$ is not surjective in degree $0$, although $Z = \operatorname{Proj} T$. In degrees $l \geq 1$ it is an isomorphism, since $T_l$ is spanned by $x_0^l$ and $x_1^l$ and $\Gamma(Z, \mathcal{O}_Z(l)) = k^2$.

### Proof

*Proof of Proposition P3.6.11.* (1) Let $T = S_f$ and $T' = M_f$, a graded $T$-module. As in the proof of part 2 of Theorem P3.6.3, $M_{fg} = (T')_h$ since $f$ is a unit of $T$ and $g^d = h f^e$, and localization at the degree $0$ element $h$ is computed degree by degree. So $M_{(fg)} = ((T')_h)_0 = (T'_0)_h = (M_{(f)})_h$. By part 1 of Proposition P3.5.3, $(M_{(f)})^\sim$ restricted to $D(h) = D_+(fg)$ is $((M_{(f)})_h)^\sim = (M_{(fg)})^\sim$. These isomorphisms come from the identity of $M_{(fg)}$, so they satisfy the cocycle condition on triple overlaps, and the sheaves glue (Theorem P2.5.35). The result is quasi-coherent by Proposition P3.5.10, with the stated restrictions.

(2) This is the argument of part 4 of Theorem P3.6.3 with $M$ in place of $S$ in the numerators.

(3) Localization is exact (Theorem P1.2.5), taking the degree $0$ part of a graded module is exact, and $N \mapsto \widetilde{N}$ is exact (Proposition P3.5.1). So the sequence of sheaves is exact on every $D_+(f)$, and exactness is local. Direct sums are preserved for the same reasons. $\widetilde{S} = \mathcal{O}_X$ by the construction of Theorem P3.6.3.

(4) Since $S$ is generated by $S_1$, the $D_+(x)$, $x \in S_1$, cover $X$ by part 1 of Proposition P3.6.4. Fix $x \in S_1$. Then $S_x = S_{(x)}[x, x^{-1}]$, a Laurent polynomial ring over $S_{(x)}$: every homogeneous $a/x^k$ of degree $l$ is $(a / x^{k + l}) \cdot x^l$ with $a/x^{k+l} \in S_{(x)}$. In the same way $M_x = \bigoplus_l M_{(x)} x^l$, so $M_x \cong M_{(x)} \otimes_{S_{(x)}} S_x$. In particular $S(l)_{(x)} = (S_x)_l = S_{(x)} \cdot x^l$ is free of rank one, and $\mathcal{O}_X(l)$ is free on $D_+(x)$. For graded $M, N$, the map
$$M_{(x)} \otimes_{S_{(x)}} N_{(x)} \to (M \otimes_S N)_{(x)}, \quad \frac{m}{x^a} \otimes \frac{n}{x^b} \mapsto \frac{m \otimes n}{x^{a + b}},$$
is an isomorphism: $(M \otimes_S N)_x = M_x \otimes_{S_x} N_x = (M_{(x)} \otimes_{S_{(x)}} N_{(x)}) \otimes_{S_{(x)}} S_x$, and its degree $0$ part is $M_{(x)} \otimes_{S_{(x)}} N_{(x)}$. These maps are compatible on overlaps, so they glue to $\widetilde{M} \otimes \widetilde{N} \cong (M \otimes_S N)^\sim$, by part 2 of Theorem P3.5.2 on each chart. With $S(l) \otimes_S S(m) = S(l + m)$ and $M \otimes_S S(l) = M(l)$ the rest follows. $\square$

*Proof of Theorem P3.6.12.* Let $L = S_{x_0 x_1 \cdots x_n}$, the Laurent polynomial ring. The elements $x_i$ are nonzerodivisors of $S$, so $S$, every $S_{x_i}$ and every $S_{x_i x_j}$ are subrings of $L$. By the construction of $\mathcal{O}_X(m)$, a global section is a family $(t_i)$ with $t_i \in (S_{x_i})_m = S(m)_{(x_i)}$ whose images in $(S_{x_i x_j})_m$ agree. Inside $L$ this is a single element $t \in L_m$ that lies in every $S_{x_i}$. A Laurent monomial $x^\alpha$ lies in $S_{x_i}$ if and only if $\alpha_j \geq 0$ for $j \neq i$. As $n \geq 1$, every index $j$ differs from some $i$, so every monomial of $t$ has all exponents $\geq 0$. So $t \in S_m$, and $S_m \to \Gamma(X, \mathcal{O}_X(m))$, which is the inclusion $S_m \subseteq L_m$ on each chart, is bijective. For $m < 0$, $S_m = 0$. The maps are compatible with products, which gives the ring isomorphism. $\square$

*Proof of Lemma P3.6.13.* First refine the cover. Each affine $U_i$ of the given cover is covered by finitely many basic open sets $D(g) \subseteq U_i$ on which $\mathcal{L}$ is trivial, since the basic open sets form a basis and $U_i$ is quasi-compact. The intersection of $D(g) \subseteq U_i$ and $D(g') \subseteq U_j$ is the locus in $U_i \cap U_j$ where $g$ and $g'$ do not vanish. It is quasi-compact, since $U_i \cap U_j$ is a finite union of affine open sets $W$ and $D(g) \cap D(g') \cap W$ is a basic open set of $W$. So assume that $\mathcal{L}|_{U_i}$ is free with generator $e_i$, and write $s|_{U_i} = g_i e_i$ with $g_i \in \mathcal{O}(U_i)$. Then $X_s \cap U_i = D(g_i)$.

(1) On the affine $U_i$, $t|_{D(g_i)} = 0$, so $g_i^{n_i} t|_{U_i} = 0$ by part 1 of Lemma P3.5.11. Then $s^{n_i} t = g_i^{n_i} t \otimes e_i^{n_i} = 0$ on $U_i$. Take $n = \max_i n_i$.

(2) On $U_i$, $t|_{D(g_i)} \in \mathcal{F}(D(g_i)) = \mathcal{F}(U_i)_{g_i}$ (Corollary P3.5.13), so $t|_{D(g_i)} = u_i / g_i^{n}$ for some $u_i \in \mathcal{F}(U_i)$ and one $n$ for all $i$. So $s^n t$ extends over $U_i$ to $v_i = u_i \otimes e_i^n \in (\mathcal{F} \otimes \mathcal{L}^n)(U_i)$. On $U_i \cap U_j$, the section $v_i - v_j$ vanishes on $X_s \cap U_i \cap U_j$. The open set $U_i \cap U_j$ of the affine scheme $U_i$ is quasi-compact, so it is covered by finitely many basic open sets $D(a)$ of $U_i$. On these $\mathcal{L}$ is trivial, and their pairwise intersections $D(a) \cap D(a') = D(aa')$ are affine. By part 1 applied on $U_i \cap U_j$, $s^m(v_i - v_j) = 0$ there for some $m$, one for all pairs. Then the sections $s^m v_i$ agree on the overlaps and glue to a global section of $\mathcal{F} \otimes \mathcal{L}^{n + m}$ that extends $s^{n + m} t$.

For the last claim: a Noetherian scheme has a Noetherian underlying space, every open subset of a Noetherian space is quasi-compact, and $X$ is a finite union of affine open sets. For $X = \operatorname{Proj} S$ the cover $D_+(x_0), \dots, D_+(x_r)$ by generators in $S_1$ has affine pairwise intersections $D_+(x_i x_j)$. $\square$

*Proof of Theorem P3.6.14.* Let $x_0, \dots, x_r \in S_1$ generate $S$ over $S_0$, so $X = \bigcup_i D_+(x_i)$, and $\mathcal{O}_X(1)$ is invertible by part 4 of Proposition P3.6.11. As a section of $\mathcal{O}_X(1)$, $x_i$ generates $\mathcal{O}_X(1)$ exactly on $D_+(x_i)$: on $D_+(x_j)$ the generator is $x_j$, $x_i = (x_i/x_j) x_j$, and $x_i/x_j$ is a unit at $\mathfrak{p}$ if and only if $\mathfrak{p} \in D_+(x_i x_j)$. So $X_{x_i} = D_+(x_i)$.

Define $\beta$ on $D_+(x_i)$. An element of $\Gamma_*(\mathcal{F})_{(x_i)}$ is $t/x_i^l$ with $t \in \Gamma(X, \mathcal{F}(l))$. Send it to $t|_{D_+(x_i)} \otimes x_i^{-l}$, where $x_i^{-l}$ is the section of $\mathcal{O}_X(-l)$ on $D_+(x_i)$ inverse to $x_i^l$, and $\mathcal{F}(l) \otimes \mathcal{O}(-l) = \mathcal{F}$. This is well defined and $S_{(x_i)}$-linear, and the maps agree on the overlaps $D_+(x_i x_j)$, since there both are restriction followed by division by $x_i^l$ or $x_j^l$, and $t/x_i^l = (x_j/x_i)^l \cdot t/x_j^l$. Theorem P3.5.2 turns these module maps into morphisms of sheaves on each chart, and they glue to $\beta$. It is natural in $\mathcal{F}$.

To see that $\beta$ is an isomorphism, it suffices to show that $\Gamma_*(\mathcal{F})_{(x_i)} \to \mathcal{F}(D_+(x_i))$ is bijective, by Theorem P3.5.12 on the affine $D_+(x_i)$. Lemma P3.6.13 applies to $X$, $\mathcal{L} = \mathcal{O}_X(1)$ and $s = x_i$. Surjective: for $u \in \mathcal{F}(D_+(x_i))$, by part 2 of the lemma $x_i^l u$ extends to some $t \in \Gamma(X, \mathcal{F}(l))$, and then $u = \beta(t/x_i^l)$. Injective: if $\beta(t/x_i^l) = 0$, then $t|_{D_+(x_i)} = 0$, so $x_i^m t = 0$ in $\Gamma(X, \mathcal{F}(l + m))$ by part 1, and $t/x_i^l = x_i^m t / x_i^{l + m} = 0$. $\square$

*Proof of Corollary P3.6.15.* (1) By part 3 of Proposition P3.6.11, $\widetilde{I} \to \widetilde{S} = \mathcal{O}$ is injective with cokernel $(S/I)^\sim$. On $D_+(x_i)$ the ideal is $I_{(x_i)}$, the kernel of $S_{(x_i)} \to (S/I)_{(x_i)}$, which is the ideal of the chart of $\operatorname{Proj} S/I$ by the proof of part 4 of Proposition P3.6.4. For the saturation, $\Gamma(X, \widetilde{I}(m)) \subseteq \Gamma(X, \mathcal{O}(m)) = S_m$ by left exactness of $\Gamma$ and Theorem P3.6.12. An element $a \in S_m$ lies in it if and only if $a \in I S_{x_i}$ for every $i$, that is, $x_i^k a \in I$ for every $i$ and some $k$.

(2) Let $\mathcal{I} = \mathcal{I}_Z$ and $I = \Gamma_*(\mathcal{I}) \subseteq \Gamma_*(\mathcal{O}_X) = S$, a homogeneous ideal by Theorem P3.6.12. By Theorem P3.6.14, $\beta \colon \widetilde{I} \to \mathcal{I}$ is an isomorphism, compatible with the isomorphism $\beta \colon \widetilde{S} \to \mathcal{O}_X$, which is the identity on each chart. So $\mathcal{I} = \widetilde{I}$, and $Z = \operatorname{Proj} S/I$ by part 1 and Proposition P3.5.23. Since $\Gamma_*(\widetilde{I}) = I$, the ideal $I$ is saturated. If $\widetilde{I} = \widetilde{J}$, then $I^{\mathrm{sat}} = \Gamma_*(\widetilde{I}) = \Gamma_*(\widetilde{J}) = J^{\mathrm{sat}}$ by part 1, and the converse follows from $\widetilde{I} = (I^{\mathrm{sat}})^\sim$, which holds since both have the same localizations at each $x_i$.

(3) A closed subscheme of $\mathbb{P}^n_A$ is $\operatorname{Proj} S/I$ by part 2, and $T = S/I$ is generated by the images of the $x_i$, of degree $1$. $\square$

### Exercises

1. (A) Show that $\dim_k \Gamma(\mathbb{P}^n_k, \mathcal{O}(m)) = \binom{n + m}{n}$ for $m \geq 0$, and that the sections $x_0, \dots, x_n$ of $\mathcal{O}(1)$ generate $\mathcal{O}(1)$ at every point.
2. (A) Compute the saturation of $(x_0^2, x_0 x_1, x_0 x_2)$ and of $(x_0 x_1, x_0 x_2, x_1 x_2)$ in $k[x_0, x_1, x_2]$, and describe the closed subschemes of $\mathbb{P}^2_k$ they define.
3. (A) Let $S = k[x_0, \dots, x_n]$ and $M$ a finitely generated graded $S$-module. Show that $\widetilde{M} = 0$ if and only if $M_d = 0$ for all $d \gg 0$.
4. (B) Show that $\mathcal{O}_{\mathbb{P}^n_A}(l) \cong \mathcal{O}_{\mathbb{P}^n_A}(m)$ only if $l = m$, for $n \geq 1$ and $A \neq 0$. (Compare the global sections of the twists by $-l$.)
5. (B) For $S = k[x, y, z]$ with degrees $1, 1, 2$, show that the map $\mathcal{O}(1) \otimes \mathcal{O}(1) \to \mathcal{O}(2)$ is not an isomorphism at the vertex, and that $\mathcal{O}(2)$ is the pullback of $\mathcal{O}_{\mathbb{P}^3}(1)$ under the embedding of Example P3.6.7.
6. (B) Let $Z = \operatorname{Proj} S/I \subseteq \mathbb{P}^n_A$. Show that the kernel of $S \to \Gamma_*(\mathcal{O}_Z)$ is $I^{\mathrm{sat}}$. For the twisted cubic, the image of $[s : t] \mapsto [s^3 : s^2 t : s t^2 : t^3]$, find three quadrics that generate its saturated ideal.
7. (C) (Serre.) Let $A$ be Noetherian, $S = A[x_0, \dots, x_n]$ and $M$ a finitely generated graded $S$-module. Show that the natural map $M_d \to \Gamma(X, \widetilde{M}(d))$ is an isomorphism for $d \gg 0$ (Hartshorne, Exercise II.5.9), and deduce that two such modules $M, N$ have $\widetilde{M} \cong \widetilde{N}$ if and only if $M_{\geq d} \cong N_{\geq d}$ as graded modules for some $d$.
8. (B) Let $k$ be a field, $p = [0 : 0 : 1]$ and $q = [0 : 1 : 0]$ in $\mathbb{P}^2_k$, and $I = (x_0, x_1) \cap (x_0, x_2)$. Show that $I = (x_0, x_1 x_2)$ and that $I$ is saturated. Show that $\Gamma(\mathbb{P}^2_k, \widetilde{I}(1))$ is spanned by $x_0$ and that $\Gamma(\mathbb{P}^2_k, \widetilde{I}(2))$ has dimension $4$. Show that $\widetilde{I}(2)$ is generated by global sections and that $\widetilde{I}(1)$ is not.

### Lean

Mathlib has the degree $0$ part of homogeneous localizations, `HomogeneousLocalization.Away`, and the scheme `AlgebraicGeometry.Proj`. The sheaf of a graded module, the twisting sheaves $\mathcal{O}(l)$, the computation of their sections and the equivalence $\Gamma_*(\mathcal{F})^\sim \cong \mathcal{F}$ are not in Lean as stated.

mmp-lean works with divisors instead of sheaves, in the language of Chapter 9. On $\mathbb{P}^2_k$ the sheaf $\mathcal{O}(d)$ corresponds to the divisor $dL$ of the line $L = V_+(x_0)$, and a section of $dL$ is a rational function $\varphi$ with $dL + \operatorname{div} \varphi \geq 0$ (`MinimalModel.sections` and `MinimalModel.h0`, Statements/Basic.lean). In these terms Theorem P3.6.12 for $\mathbb{P}^2_k$ is proved in Fidelity/ProjectivePlaneSections.lean. For $d \geq 0$ the sections of $dL$ are the polynomials of degree at most $d$ in the coordinates of the chart $D_+(x_0)$ (`MinimalModel.sections_planeLine_eq_map`), which are the functions $F/x_0^d$ with $F \in S_d$. There are none for $d < 0$ (`MinimalModel.sections_planeLine_eq_bot`), and the dimension is $\binom{d + 2}{2}$ (`MinimalModel.h0_planeLine`). `MinimalModel.h0_projectivePlane` extends the count to every divisor of $\mathbb{P}^2_k$ by its degree.

### Notes and history

The sheaves $\mathcal{O}(n)$ and the functor $M \mapsto \widetilde{M}$ on projective space are due to Serre, FAC, Chapter III, where he proves that coherent sheaves on projective space correspond to finitely generated graded modules up to modules of finite length (Exercise 7). Hartshorne proves Theorem P3.6.12 as Proposition II.5.13, Lemma P3.6.13 as Lemma II.5.14, Theorem P3.6.14 as Proposition II.5.15, and Corollary P3.6.15 as Corollary II.5.16. Part 4 of Proposition P3.6.11 is Proposition II.5.12. The literature state is theorem. In the minimal model program the sheaves $\mathcal{O}(n)$ give the ample line bundles that the cone and contraction theorems test against, and Example P3.6.17 is the first case of a reflexive sheaf of rank one that is not invertible, the situation of $\mathcal{O}_X(K_X)$ on a singular variety.
