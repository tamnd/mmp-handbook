---
title: The foliated cone theorem and the contraction of an invariant (-1)-curve
nodes: []
sources: [Bru15, McQ08, Bru99]
reads_with: [Bru15:5]
requires: [P5.7, P5.8, P5.12, 4.3]
level: research
kind: theorem
status: drafted
drafted_by: writer@claude-opus-5-5
reviewed_by: []
---
## The foliated cone theorem and the contraction of an invariant (-1)-curve

### Statement

Let $\mathcal{F}$ be a foliation on a smooth projective surface $X$. The cones $\overline{NE}(X)$ and $\overline{NE}(X)_{K_{\mathcal{F}} \geq 0}$ are those of Definition P5.12.1, with $K_{\mathcal{F}}$ in place of $K_X$. A $K_{\mathcal{F}}$-negative extremal ray is an extremal ray $R$ of $\overline{NE}(X)$ with $K_{\mathcal{F}} \cdot R < 0$.

**Theorem 15.2.11 (the foliated cone theorem on surfaces).** Let $\mathcal{F}$ be a foliation on a smooth projective surface $X$.

1. There are countably many rational curves $C_i$ with $K_{\mathcal{F}} \cdot C_i < 0$ such that
$$\overline{NE}(X) = \overline{NE}(X)_{K_{\mathcal{F}} \geq 0} + \sum_i \mathbb{R}_{\geq 0} [C_i],$$
and the rays $\mathbb{R}_{\geq 0}[C_i]$ are locally discrete in the half space $K_{\mathcal{F}} < 0$.
2. Let $R$ be a $K_{\mathcal{F}}$-negative extremal ray. If $R^2 < 0$, then $R = \mathbb{R}_{\geq 0}[C]$ for an $\mathcal{F}$-invariant curve $C$. If $R^2 = 0$, then $R$ is spanned by the class of a fibre of a fibration $X \to B$ with general fibre $\mathbb{P}^1$, and $\mathcal{F}$ is the foliation by its fibres. If $R^2 > 0$, then $X \cong \mathbb{P}^2$ and $\mathcal{F}$ has degree $0$.
3. If $K_{\mathcal{F}}$ is pseudo-effective with Zariski decomposition $K_{\mathcal{F}} = P + N$, every $K_{\mathcal{F}}$-negative extremal ray is spanned by a component of $N$, so there are finitely many of them.

Lean: not yet in Lean.

This theorem is cited from Bru15, Chapter 5, and McQ08. Items 2 and 3 are proved below from the cited inputs; item 1 is outlined.

**Theorem 15.2.12 (the contraction of an invariant $(-1)$-curve).** Let $C \subset X$ be an $\mathcal{F}$-invariant $(-1)$-curve, $\pi \colon X \to X_0$ its contraction (Theorem P5.7.4), $q = \pi(C)$, and $\mathcal{F}_0$ the foliation on $X_0$ that agrees with $\mathcal{F}$ off $q$. Let $\nu = \nu(\mathcal{F}_0, q)$. Then:

1. $\mathcal{F} = \pi^* \mathcal{F}_0$, the point $q$ is not dicritical, $K_{\mathcal{F}} \sim \pi^* K_{\mathcal{F}_0} + (1 - \nu) C$ and $K_{\mathcal{F}} \cdot C = \nu - 1$;
2. the following are equivalent: $K_{\mathcal{F}} \cdot C < 0$; $q$ is a regular point of $\mathcal{F}_0$; $Z(\mathcal{F}, C) = 1$;
3. in that case $K_{\mathcal{F}} \sim \pi^* K_{\mathcal{F}_0} + C$, $\mathcal{F}$ has exactly one singular point $p$ on $C$, it is nondegenerate with eigenvalue ratio $-1$, its two separatrices are $C$ and the strict transform of the leaf of $\mathcal{F}_0$ through $q$, and $\operatorname{CS}(\mathcal{F}, C, p) = -1$;
4. in that case $\mathcal{F}$ has reduced singularities if and only if $\mathcal{F}_0$ has.

Lean: not yet in Lean.

Following Bru15, a $(-1)$-curve $C$ on a surface with a foliation $\mathcal{F}$ with reduced singularities is *$\mathcal{F}$-exceptional* if $C$ is invariant and $\mathcal{F}_0$ has reduced singularities. By item 1 and Definition 15.1.21, such a curve has $\nu \leq 1$, so $K_{\mathcal{F}} \cdot C \in \{-1, 0\}$: the value $-1$ occurs when $q$ is a regular point and the value $0$ when $q$ is a reduced singular point. By Proposition 15.2.7, a $(-1)$-curve $C$ with $K_{\mathcal{F}} \cdot C < 0$ is invariant, and by items 2 and 4 it is $\mathcal{F}$-exceptional when $\mathcal{F}$ has reduced singularities.

**Corollary 15.2.13 (sections under the contraction).** In the situation of Theorem 15.2.12, let $D$ be a divisor on $X_0$ and $k \geq 0$. Then $H^0(X, \pi^* D + k C) = H^0(X_0, D)$. The first statement holds for the blow-up $\pi$ of any point of a smooth surface. If $C$ is $\mathcal{F}$-exceptional, then $h^0(X, m K_{\mathcal{F}}) = h^0(X_0, m K_{\mathcal{F}_0})$ for every $m \geq 0$.

Lean: not yet in Lean.

### Proof in words

The cone theorem is cited. Its second and third items reduce to three facts already in hand: an extremal ray of negative square is spanned by a curve (Lemma P5.12.12), a $K_{\mathcal{F}}$-negative curve of negative square is invariant (Proposition 15.2.7), and a $K_{\mathcal{F}}$-negative class meets the negative part of the Zariski decomposition negatively. The contraction theorem is the blow-up formula of Lemma 15.1.22 read backwards. Since $C$ is invariant, the blow-up of $q$ is not dicritical, so $K_{\mathcal{F}} = \pi^* K_{\mathcal{F}_0} + (1 - \nu) C$ and $K_{\mathcal{F}} \cdot C = \nu - 1$. This is negative exactly when $\nu = 0$, that is when $q$ is a regular point, and then the local picture is the one of Example 15.1.25.

### Examples

**Example 15.2.14 (the first Hirzebruch surface).** Let $\mathcal{F}_0$ be the radial foliation of degree $0$ on $\mathbb{P}^2$ with centre $q$, and $\pi \colon X \to \mathbb{P}^2$ the blow-up of $q$, so $X$ is the Hirzebruch surface with the ruling $X \to \mathbb{P}^1$ by the strict transforms of the lines through $q$. The point $q$ is radial, so the blow-up is dicritical with $\nu = 1$, and Lemma 15.1.22 gives $K_{\mathcal{F}} \sim -\pi^* H - E$. The foliation $\mathcal{F}$ is the foliation by the fibres of the ruling, and Proposition 15.1.15 gives the same answer: $K_{X/B} = (-3\pi^* H + E) + 2(\pi^* H - E) = -\pi^* H - E$, with no multiple fibres. The cone $\overline{NE}(X)$ is spanned by $E$ and by the fibre class $f = \pi^* H - E$. Here $K_{\mathcal{F}} \cdot E = 1$ and $K_{\mathcal{F}} \cdot f = -1 + 0 + 0 - 1 = -2$, so the only $K_{\mathcal{F}}$-negative ray is the ray of $f$, with $f^2 = 0$, as in item 2 of Theorem 15.2.11. The $(-1)$-curve $E$ is not invariant, and it is not $K_{\mathcal{F}}$-negative.

**Example 15.2.15 ($\mathcal{F}$-exceptional curves with $K_{\mathcal{F}} \cdot C = 0$).** Let $q$ be a nondegenerate reduced singular point of $\mathcal{F}_0$ and $X$ the blow-up of $q$. By Proposition 15.1.23, $K_{\mathcal{F}} \sim \pi^* K_{\mathcal{F}_0}$, the curve $E$ is invariant with two singular points, $Z(\mathcal{F}, E) = 2$, and $K_{\mathcal{F}} \cdot E = 0$. So $E$ is an invariant $(-1)$-curve with $\nu = 1$ in Theorem 15.2.12. It is $\mathcal{F}$-exceptional, since its contraction gives back the reduced point $q$, but it does not span a $K_{\mathcal{F}}$-negative ray.

**Example 15.2.16 (a $K_{\mathcal{F}}$-negative curve of square $-2$).** Let $p$ be a regular point of a foliation $\mathcal{F}$ on $X$, let $\pi_1 \colon X_1 \to X$ be its blow-up with exceptional curve $E_1$, and let $q \in E_1$ be the singular point of $\mathcal{F}_1 = \pi_1^* \mathcal{F}$, with linear part $x \partial_x - t \partial_t$ and $E_1 = \{x = 0\}$ (Example 15.1.25). Let $\pi_2 \colon X_2 \to X_1$ be the blow-up of $q$, with exceptional curve $E_2$, and $\tilde E_1$ the strict transform of $E_1$, so $\tilde E_1^2 = -2$, $E_2^2 = -1$ and $\tilde E_1 \cdot E_2 = 1$. By Proposition 15.1.23, $K_{\mathcal{F}_2} \sim \pi_2^* K_{\mathcal{F}_1}$, and $E_2$ carries two singular points, with eigenvalues $(1, -2)$ at the direction of the leaf $\{t = 0\}$ and $(-1, 2)$ at the direction of $E_1$. So
$$K_{\mathcal{F}_2} \sim (\pi_1 \pi_2)^* K_{\mathcal{F}} + \tilde E_1 + E_2, \qquad K_{\mathcal{F}_2} \cdot \tilde E_1 = -2 + 1 = -1, \qquad K_{\mathcal{F}_2} \cdot E_2 = 1 - 1 = 0 .$$
The curve $\tilde E_1$ is invariant, smooth and rational, with one singular point, where the eigenvalue along $\tilde E_1$ is $-1$ and the normal one is $2$; so $\operatorname{CS}(\mathcal{F}_2, \tilde E_1) = -2 = \tilde E_1^2$, as Proposition 15.2.7 requires. By Lemma P5.12.11 the ray of $\tilde E_1$ is extremal, and it is $K_{\mathcal{F}_2}$-negative. Its contraction is not a smooth surface: by Grauert's criterion (Theorem P5.8.11) $\tilde E_1$ contracts to a point of type $\frac12(1, 1)$ (Example 4.3.7). Writing $K_{\mathcal{F}_2} = \phi^* K_{\mathcal{F}'} + a \tilde E_1$ for the contraction $\phi$, intersecting with $\tilde E_1$ gives $-1 = -2a$, so $a = \frac12$, and the image $E_2'$ of $E_2$ has $K_{\mathcal{F}'} \cdot E_2' = 0 - \frac12 = -\frac12$. The foliated program on surfaces of McQuillan contracts such curves and works on surfaces with cyclic quotient singularities; Theorem 15.2.12 is the smooth case.

**Example 15.2.17 (a nef canonical divisor).** For the Riccati foliation $x(x^2 - 1)\partial_x + \mu y \partial_y$ on $\mathbb{P}^1 \times \mathbb{P}^1$ of the previous chapter, $K_{\mathcal{F}} \sim f$ is nef, $\overline{NE}(X)$ is spanned by $f$ and $h$, and $K_{\mathcal{F}} \cdot f = 0$, $K_{\mathcal{F}} \cdot h = 1$. There is no $K_{\mathcal{F}}$-negative ray. For a foliation of degree $d \geq 1$ on $\mathbb{P}^2$, $K_{\mathcal{F}} = (d - 1) H$ is nef, and after the blow-up of a regular point $K_{\tilde{\mathcal{F}}} = (d - 1)\pi^* H + E$ has $K_{\tilde{\mathcal{F}}} \cdot E = -1$ and $K_{\tilde{\mathcal{F}}} \cdot (\pi^* H - E) = d$: the exceptional curve spans the only $K_{\tilde{\mathcal{F}}}$-negative ray, and Theorem 15.2.12 contracts it back.

### Proof

*Proof of items 2 and 3 of Theorem 15.2.11, and outline of item 1.* Let $R = \mathbb{R}_{\geq 0} x$ be a $K_{\mathcal{F}}$-negative extremal ray. If $x^2 < 0$, Lemma P5.12.12 gives an integral curve $C$ with $R = \mathbb{R}_{\geq 0}[C]$ and $C^2 < 0$, and $C$ is invariant by Proposition 15.2.7. If $x^2 > 0$, Lemma P5.12.12 gives $\rho(X) = 1$, so $-K_{\mathcal{F}}$ is ample. Then $K_{\mathcal{F}}$ is not pseudo-effective, and the theorem of Miyaoka and of Bogomolov and McQuillan, stated in the chapter on characteristic $p$ of this volume, shows that the leaves of $\mathcal{F}$ are rational curves; so $X$ is a rational surface with $\rho = 1$, that is $\mathbb{P}^2$, and $-K_{\mathcal{F}} = (1 - d) H$ ample gives $d = 0$ by Theorem 15.1.8. If $x^2 = 0$, the cited theorem gives a fibration $X \to B$ whose fibre class $f$ spans $R$ (Bru15, Chapter 5). Then $K_{\mathcal{F}} \cdot f < 0$. If a general fibre were not invariant, Proposition 15.1.6 would give $0 \leq \operatorname{tang}(\mathcal{F}, f) = K_{\mathcal{F}} \cdot f + f^2 < 0$. So $\mathcal{F}$ is the foliation by the fibres, and $K_{\mathcal{F}} \cdot f = K_{X/B} \cdot f = 2 g(f) - 2 < 0$ by Proposition 15.1.15 and Theorem P5.5.14, so the general fibre is $\mathbb{P}^1$. This is item 2.

For item 3, let $K_{\mathcal{F}} = P + N$ be the Zariski decomposition of Theorem P5.8.24 and $R = \mathbb{R}_{\geq 0} x$ a $K_{\mathcal{F}}$-negative extremal ray. Since $P$ is nef, $P \cdot x \geq 0$, so $N \cdot x < 0$ and there is a component $N_j$ of $N$ with $N_j \cdot x < 0$. By Lemma P5.12.11, $x = a[N_j] + y$ with $a \geq 0$ and $y \in \overline{NE}(X)_{N_j \geq 0}$, and $a > 0$ since $N_j \cdot x < 0$. Since $R$ is extremal, $a[N_j] \in R$, so $R = \mathbb{R}_{\geq 0}[N_j]$. There are finitely many components of $N$.

Outline of item 1 (cited from Bru15 and McQ08). If $K_{\mathcal{F}}$ is pseudo-effective, item 3 shows that the $K_{\mathcal{F}}$-negative part of the cone is spanned by finitely many invariant curves of negative square, and the formula $K_{\mathcal{F}} \cdot C = Z(\mathcal{F}, C) - \chi(C)$ of Proposition 15.1.12, with its version for singular invariant curves in Bru15, shows that these curves are rational. If $K_{\mathcal{F}}$ is not pseudo-effective, the cited theorem of Miyaoka and of Bogomolov and McQuillan shows that $\mathcal{F}$ is, after a birational map, the foliation by the fibres of a $\mathbb{P}^1$-fibration, and the cone of such a foliation is computed from the fibration: the $K_{\mathcal{F}}$-negative rays are spanned by the general fibre and by invariant rational components of special fibres. $\square$

*Proof of Theorem 15.2.12.* By item 2 of Theorem P5.7.4, $X$ is the blow-up of $X_0$ at $q$ with exceptional curve $C$, and $\pi^* \mathcal{F}_0$ is a foliation that agrees with $\mathcal{F}$ off $C$; two saturated subsheaves of $T_X$ that agree on a dense open set are equal, so $\mathcal{F} = \pi^* \mathcal{F}_0$. Since $C$ is invariant, item 2 of Lemma 15.1.22 does not apply, so $q$ is not dicritical, and item 1 of Lemma 15.1.22 gives $K_{\mathcal{F}} \sim \pi^* K_{\mathcal{F}_0} + (1 - \nu) C$ and $Z(\mathcal{F}, C) = \nu + 1$. With $C^2 = -1$ and $\pi^* K_{\mathcal{F}_0} \cdot C = 0$ (Theorem P5.6.3), $K_{\mathcal{F}} \cdot C = \nu - 1$. This is item 1, and item 2 follows: $\nu - 1 < 0$ if and only if $\nu = 0$, if and only if $Z(\mathcal{F}, C) = 1$.

For item 3, let $\nu = 0$. By the holomorphic flow box theorem there are local analytic coordinates at $q$ in which $\mathcal{F}_0$ is generated by $\partial_x$. Example 15.1.25 computes the blow-up in these coordinates: there is one singular point $p$ on $C$, with linear part $x \partial_x - t \partial_t$, the curve $C = \{x = 0\}$ and the strict transform $\{t = 0\}$ of the leaf $\{y = 0\}$ are its separatrices, and the ratio is $-1$. By item 1 of Lemma 15.2.2, $\operatorname{CS}(\mathcal{F}, C, p) = 1/(-1) = -1$. For item 4, $\pi$ is an isomorphism off $C$ and $q$, the point $q$ is regular, and the only singular point of $\mathcal{F}$ on $C$ is reduced by item 3. $\square$

*Proof of Corollary 15.2.13.* A section of $\mathcal{O}_X(\pi^* D + kC)$ is a rational function $g$ with $\operatorname{div}(g) + \pi^* D + k C \geq 0$. Off $C$ this says that $g$, viewed on $X_0 \setminus q$, is a section of $\mathcal{O}_{X_0}(D)$ there. Since $X_0$ is smooth and $q$ has codimension $2$, the section extends to $X_0$, so $\operatorname{div}(g) + D \geq 0$ on $X_0$ and $g \in H^0(X_0, D)$. Conversely $\pi^*$ maps $H^0(X_0, D)$ into $H^0(X, \pi^* D) \subset H^0(X, \pi^* D + kC)$. The argument uses only that $\pi$ is the blow-up of a point of a smooth surface. If $C$ is $\mathcal{F}$-exceptional, then $\nu \leq 1$ and $m K_{\mathcal{F}} \sim \pi^*(m K_{\mathcal{F}_0}) + m (1 - \nu) C$ with $m(1 - \nu) \geq 0$, by item 1 of Theorem 15.2.12. $\square$

### Exercises

1. (A) Let $\mathcal{F}$ be the foliation by the fibres of the first projection of $\mathbb{P}^1 \times \mathbb{P}^1$. Describe $\overline{NE}(X)$, compute $K_{\mathcal{F}}$ on its two rays, and check item 2 of Theorem 15.2.11.
2. (A) In Theorem 15.2.12, show directly from Proposition 15.1.12 that $K_{\mathcal{F}} \cdot C = Z(\mathcal{F}, C) - 2$, and compare with item 1.
3. (B) Let $\mathcal{F}$ be a foliation of degree $d \geq 1$ on $\mathbb{P}^2$ and $X$ the blow-up of $\mathbb{P}^2$ at $k$ distinct regular points. Compute $K_{\tilde{\mathcal{F}}}$, show that the $k$ exceptional curves span $K_{\tilde{\mathcal{F}}}$-negative extremal rays, and show that the strict transform of a line through two of the points is not $K_{\tilde{\mathcal{F}}}$-negative when it is not invariant.
4. (B) In Example 15.2.16, continue the program: contract $\tilde E_1$, then show that the image of $E_2$ is $K$-negative, and compute what its contraction gives. Compare with the single contraction of $E_1$ in the surface $X_1$.
5. (B) Let $K_{\mathcal{F}}$ be pseudo-effective, and let $C$ be a smooth curve that spans a $K_{\mathcal{F}}$-negative extremal ray. Use item 3 of Theorem 15.2.11, Proposition 15.2.7 and Proposition 15.1.12 to show that $C$ is an invariant component of $N$, that $C \cong \mathbb{P}^1$ with $Z(\mathcal{F}, C) = 1$, and that the Camacho-Sad index at the singular point on $C$ is $C^2$.
6. (C) Let $C$ be an invariant smooth rational curve with $C^2 = -n$, $n \geq 2$, and $K_{\mathcal{F}} \cdot C = -1$. Show that $\mathcal{F}$ has one singular point $p$ on $C$, and that if $p$ is nondegenerate, the ratio of the normal eigenvalue to the tangential eigenvalue is $-n$. Then let $\mu_n$ act on $\mathbb{C}^2$ by $\zeta \cdot (a, b) = (\zeta a, \zeta b)$. Show that the foliation generated by $\partial_a$ descends to the quotient $\frac1n(1, 1)$, and that on the minimal resolution the exceptional curve is invariant, with one singular point of ratio $-n$. Compare with Example 15.2.16 for $n = 2$.

### Lean

None of the statements of this section is in Lean.

### Notes and history

The contraction of $\mathcal{F}$-exceptional curves goes back to Brunella's minimal models of foliated surfaces (Bru99), where a foliation with reduced singularities and no $\mathcal{F}$-exceptional curve is called relatively minimal. McQuillan (McQ08) proved the cone theorem for foliated surfaces and set up the program with contractions of $K_{\mathcal{F}}$-negative invariant curves, which leads to surfaces with cyclic quotient singularities, as in Example 15.2.16. The proof of item 1 of Theorem 15.2.11 in Bru15 and McQ08 rests on the Zariski decomposition of $K_{\mathcal{F}}$ and on the theorem of Miyaoka on foliations with $K_{\mathcal{F}}$ not pseudo-effective. The argument does not use the vanishing theorems of the classical program.
