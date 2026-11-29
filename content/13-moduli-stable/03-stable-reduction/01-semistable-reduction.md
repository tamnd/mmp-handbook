---
title: Semistable reduction and the special fibre
nodes: []
sources: [KKMS73, Kol13, Kol23, KM98, KSB88]
reads_with: [Kol23:2, Kol13:4, KM98:7]
requires: [4.2, 4.5, 8.6, 13.1]
level: research
kind: theorem
status: drafted
drafted_by: writer@claude-opus-5-5
reviewed_by: []
---
## Semistable reduction and the special fibre

### Statement

As in Chapter 2, $k$ is an algebraically closed field of characteristic $0$, $T$ is a smooth curve with a closed point $0$ and a local parameter $t$, $T^* = T \setminus \{0\}$, all statements are local at $0$, and a finite base change is a finite morphism $T' \to T$ from a smooth curve given near $0' \in T'$ by $t = s^e$. For $f \colon X \to T$ write $X^* = f^{-1}(T^*)$, and $X_0 = f^* (0)$ for the fibre as a divisor when $X$ is normal.

**Definition 13.3.1 (stable families over a curve and stable limits).** A *stable family* over $T$ is a flat projective morphism $f \colon X \to T$ together with an effective $\mathbb{Q}$-divisor $\Delta$ on $X$ such that $X$ is normal, no component of $\Delta$ lies in a fibre, every fibre $X_t$ is reduced, $K_X + \Delta$ is $\mathbb{Q}$-Cartier and $f$-ample, and every fibre $(X_t, \Delta_t)$, with $\Delta_t = \Delta|_{X_t}$, is a stable pair in the sense of Definition 13.1.12. Given a family $(X^*, \Delta^*) \to T^*$ of stable pairs, a *stable limit* is the fibre $(X'_0, \Delta'_0)$ of a stable family over some finite base change $T' \to T$ whose restriction to $T'^*$ is the pullback of $(X^*, \Delta^*)$.

Over a smooth curve this is the definition of Kollár and Shepherd-Barron. The Chapter on the KSBA functor explains how it extends to arbitrary bases; over a smooth curve both agree (Kol23, Chapter 2, cited). For $\Delta = 0$ and relative dimension $1$, a stable family is a stable curve over $T$ with normal total space.

**Theorem 13.3.2 (adjunction and inversion of adjunction for the special fibre; Kollár; cited).** Let $f \colon X \to T$ be a flat projective morphism with $X$ normal and $X_0$ reduced, and let $\Delta \geq 0$ be a $\mathbb{Q}$-divisor with no component in $X_0$ such that $K_X + \Delta$ is $\mathbb{Q}$-Cartier. Then $(X, \Delta + X_0)$ is lc near $X_0$ if and only if $X_0$ is demi-normal and $(X_0, \Delta_0)$ is slc. In this case $K_{X_0} + \Delta_0 \sim_{\mathbb{Q}} (K_X + \Delta + X_0)|_{X_0}$.

Lean: not yet in Lean.

When $X_0$ is normal, the equivalence is Theorem 4.5.26 together with Theorem 4.5.17. In general it is Kol13, Chapters 4 and 7: the hard part of the direction from lc to slc is that $X_0$ satisfies $S_2$, which is a theorem of Alexeev and Kollár, and the converse reduces to Theorem 4.5.26 on the normalization of $X_0$ through Theorem 13.1.15 (Kol23, Chapter 2, cited). By Theorem 13.3.2, a flat projective $f \colon (X, \Delta) \to T$ with $X$ normal and reduced fibres is a stable family if and only if $(X, \Delta + X_t)$ is lc for every $t$ and $K_X + \Delta$ is $\mathbb{Q}$-Cartier and $f$-ample.

**Proposition 13.3.3 (finite base change and log canonicity).** Let $f \colon X \to T$ be a flat morphism with $X$ normal, $\Delta \geq 0$ a $\mathbb{Q}$-divisor with no component in $X_0$, and suppose that $K_X + \Delta + (X_0)_{\mathrm{red}}$ is $\mathbb{Q}$-Cartier. Let $T' \to T$ be a finite base change of degree $e$, let $g \colon X' \to X$ be the normalization of $X \times_T T'$, composed with the projection, and $\Delta' = g^* \Delta$. Then
$$K_{X'} + \Delta' + (X'_0)_{\mathrm{red}} = g^* \big( K_X + \Delta + (X_0)_{\mathrm{red}} \big),$$
and $(X, \Delta + (X_0)_{\mathrm{red}})$ is lc near $X_0$ if and only if $(X', \Delta' + (X'_0)_{\mathrm{red}})$ is lc near $X'_0$.

Lean: not yet in Lean.

**Proposition 13.3.4 (reduced special fibres after base change).** In the situation of Proposition 13.3.3, write $X_0 = \sum_i m_i F_i$ with $F_i$ prime. If $e$ is divisible by every $m_i$, then $X'_0$ is reduced.

Lean: not yet in Lean.

**Corollary 13.3.5 (semistable models).** Let $f \colon X \to T$ be semistable in the sense of Definition 8.6.1. Then $(X, X_0)$ is dlt, in particular lc, and $K_X + X_0 \sim K_X$ near $X_0$. If $(X, \Delta) \to T$ is a stable family and $T' \to T$ a finite base change, then the normalization of the pullback is a stable family over $T'$.

Lean: not yet in Lean.

### Proof in words

The slc condition on the special fibre and the lc condition on the total space with the special fibre as boundary are the same, by adjunction in one direction and by inversion of adjunction in the other; this is what makes stable families accessible to the minimal model program. A base change of order $e$ is étale away from the special fibre and ramified along each component of the special fibre with index $e / m$ after normalization, where $m$ is the multiplicity; the Hurwitz formula then shows that $K + \Delta + (X_0)_{\mathrm{red}}$ pulls back to the same divisor upstairs, and log discrepancies are multiplied by the ramification indices, which preserves log canonicity. When $e$ is divisible by the multiplicities, a local computation of Eisenstein type shows that the new fibre has multiplicity one along each component.

### Examples

**Example 13.3.6 (a multiple fibre).** Let $S$ be a smooth projective surface with $K_S$ ample and a fixed point free involution $\iota$, for instance $S = C_1 \times C_2$ with $C_i$ of genus at least $2$ and $\iota = \iota_1 \times \iota_2$, where $\iota_1$ is a fixed point free involution of $C_1$. Let $\mu_2$ act on $S \times \mathbb{A}^1_s$ by $(x, s) \mapsto (\iota(x), -s)$. The action is free, so $X = (S \times \mathbb{A}^1_s)/\mu_2$ is smooth, and $X \to T = \mathbb{A}^1_t$ with $t = s^2$ is flat with fibres $X_t \cong S$ for $t \neq 0$. The function $t$ vanishes to order $2$ along $S \times \{0\}$ and the quotient map is étale, so $X_0 = 2 F$ with $F \cong S / \iota$, a smooth surface with $K_F$ ample. So $X \to T$ is not a stable family, although every fibre has an ample canonical class. The base change $t = s^2$ and normalization give back $S \times \mathbb{A}^1_s$, a constant family, in accordance with Proposition 13.3.4. The stable limit is $S$ and not $F$; Section 3 shows that the limit is unique.

**Example 13.3.7 (a quintic with a quadruple point, the semistable model).** Let $F_4$ and $F_5$ be general forms of degrees $4$ and $5$ in $x, y, z$, and consider the family of quintic surfaces
$$X_t = \{ w F_4(x, y, z) + F_5(x, y, z) + t w^5 = 0 \} \subseteq \mathbb{P}^3, \qquad X = \bigcup_t X_t \subseteq \mathbb{P}^3 \times \mathbb{A}^1_t.$$
Let $p = (0 : 0 : 0 : 1)$. The surface $X_0 = \{w F_4 + F_5 = 0\}$ has an ordinary quadruple point at $p$, with tangent cone the cone over the smooth plane quartic $C = \{F_4 = 0\} \subseteq \mathbb{P}^2$, and is smooth elsewhere (Exercise 1). Near $p$, with $w = 1$, the total space is $\{F_4 + F_5 + t = 0\}$, which is smooth because the derivative in $t$ is $1$; elsewhere along $X_0$ it is smooth because $X_0$ is. So $X$ is smooth near $X_0$, and the fibres $X_t$ near $0$, $t \neq 0$, are smooth quintic surfaces, with $K_{X_t} = \mathcal{O}(1)$ ample and $K_{X_t}^2 = 5$.

*The special fibre is not slc.* Let $\beta \colon \widetilde X_0 \to X_0$ be the blow-up of $p$. In the chart $y = x y'$, $z = x z'$ of the blow-up of $\mathbb{A}^3$, the equation $F_4 + F_5 = 0$ becomes $x^4 (F_4(1, y', z') + x F_5(1, y', z')) = 0$, and the strict transform is smooth along $x = 0$ because the affine curve $F_4(1, y', z') = 0$ is smooth. So $\widetilde X_0$ is smooth, with exceptional curve $C$. Since $p$ is a point of multiplicity $4$ of a surface in a smooth threefold, $K_{\widetilde X_0} = \beta^* K_{X_0} + (2 - 4) C = \beta^* K_{X_0} - 2 C$. So $(X_0, 0)$ has a divisor with discrepancy $-2$ and is not lc. By Theorem 13.3.2, equivalently, $(X, X_0)$ is not lc; directly, the blow-up of $p \in X$ has exceptional divisor with $a(E, X, X_0) = 2 - 4 = -2$.

*Base change.* Put $t = s^4$. Near $p$ the total space $X'$ is the hypersurface $\{F_4(x, y, z) + s^4 + F_5(x, y, z) = 0\} \subseteq \mathbb{A}^4_{x, y, z, s}$, which has an ordinary quadruple point at the origin with tangent cone the cone over
$$S = \{ F_4(x, y, z) + s^4 = 0 \} \subseteq \mathbb{P}^3_{x, y, z, s}.$$
The surface $S$ is smooth: a singular point would have $s^3 = 0$ and $\nabla F_4 = 0$, so $x = y = z = 0$ because $C$ is smooth. So $S$ is a smooth quartic surface, a K3 surface, and the cyclic cover of $\mathbb{P}^2$ of degree $4$ branched along $C$.

*The semistable model.* Let $Y \to X'$ be the blow-up of the quadruple point. In the chart $x = x$, $y = x y'$, $z = x z'$, $s = x s'$ the strict transform is $F_4(1, y', z') + s'^4 + x F_5(1, y', z') = 0$, and in the chart $s = s$, $x = s x'$, $y = s y'$, $z = s z'$ it is $F_4(x', y', z') + 1 + s F_5(x', y', z') = 0$. Both are smooth along the exceptional divisor, which is $S$, by the smoothness of $S$. The function $s$ is $x s'$ in the first chart, so
$$Y_0 = S + \widetilde X_0,$$
where $\widetilde X_0 = \{s' = 0\}$ is the strict transform of $X_0$, which is the blow-up of $X_0$ at $p$. At a point of $S \cap \widetilde X_0 = C$, the functions $x$, $s'$ and one of $y', z'$ are local coordinates on $Y$, because $C$ is smooth, and $S = \{x = 0\}$, $\widetilde X_0 = \{s' = 0\}$. So $Y \to T'$ is semistable near $0$: $Y$ is smooth and $Y_0$ is a reduced divisor with simple normal crossings, whose two components meet along the smooth plane quartic curve $C$.

*The numerical data.* The discrepancy of $S$ over $X'$ is $3 - 4 = -1$, so $K_Y = \pi^* K_{X'} - S$, where $\pi \colon Y \to X'$. With $\pi^* X'_0 = \pi^* \operatorname{div}(s) = Y_0$,
$$K_Y + Y_0 = \pi^*(K_{X'} + X'_0) - S.$$
Restricting to the components, with $h$ the pullback of the hyperplane class and $\mathcal{O}_S(-S) = \mathcal{O}_S(1)$:
$$(K_Y + Y_0)|_S = \mathcal{O}_S(1), \qquad (K_Y + Y_0)|_{\widetilde X_0} = h - C.$$
On $\widetilde X_0$ one has $h^2 = 5$, $h \cdot C = 0$ and $C^2 = -4$, since $C$ is the exceptional curve of the blow-up of a point of multiplicity $4$; and $K_{\widetilde X_0} = h - 2C$. Section 2 computes the relative canonical model of $Y$ from these data.

### Proof

*Proof of Proposition 13.3.3.* Over $T'^*$ the morphism $T'^* \to T^*$ is étale, so $X \times_T T'$ is normal over $T'^*$ and $g$ is étale over $X^*$. Let $F$ be a component of $X_0$ with multiplicity $m$, and $F'$ a component of $X'_0$ over $F$ with ramification index $r$, so that $g^* F = \sum r F'$ near the generic point of $F$, the sum over the components over $F$. The Hurwitz formula, Lemma 4.2.28, gives $K_{X'} = g^* K_X + R$ with $R = \sum (r - 1) F'$, the ramification being tame in characteristic $0$. Since $\Delta$ has no component in $X_0$ and $g$ is étale over the generic points of $\Delta$, $g^* \Delta = \Delta'$ has no component in $X'_0$. So
$$g^* \big( K_X + \Delta + (X_0)_{\mathrm{red}} \big) = K_{X'} - \sum (r - 1) F' + \Delta' + \sum r F' = K_{X'} + \Delta' + (X'_0)_{\mathrm{red}}.$$
By Theorem 4.2.29, for each divisor $E'$ over $X'$ with image $E$ over $X$ and ramification index $e_{E'}$, the log discrepancies satisfy $a(E', X', \Delta' + (X'_0)_{\mathrm{red}}) + 1 = e_{E'} \big( a(E, X, \Delta + (X_0)_{\mathrm{red}}) + 1 \big)$, and every $E$ arises. So one log discrepancy is nonnegative if and only if the other is, and the two pairs are lc together. $\square$

*Proof of Proposition 13.3.4.* The question is local at the generic point of a component $F$ of $X_0$ of multiplicity $m$. Let $A = \mathcal{O}_{X, F}$, a discrete valuation ring with uniformizer $\pi$ and residue field of characteristic $0$, and write $t = u \pi^m$ with $u \in A^\times$. Put $e = m d$. Over the function field, the normalization of $X \times_T T'$ is the integral closure of $A$ in the algebra $K(X)[s]/(s^e - t)$, or in each of its factors. The element $\sigma = s^d / \pi$ satisfies $\sigma^m = s^e / \pi^m = u$, so it is integral over $A$ and a unit. The ring $A' = A[\sigma]/(\sigma^m - u)$ is étale over $A$, because $u$ is a unit and $m$ is invertible in $k$, so every localization of $A'$ at a maximal ideal is a discrete valuation ring with uniformizer $\pi$. Over $A'$ the element $s$ satisfies $s^d = \sigma \pi$, an Eisenstein equation, since $\sigma \pi$ is a uniformizer of $A'$. So the integral closure is $A'[s]/(s^d - \sigma \pi)$ localized, a discrete valuation ring with uniformizer $s$. Hence $s$ vanishes to order $1$ along every component $F'$ over $F$, that is, $X'_0 = \operatorname{div}(s)$ has multiplicity $1$ along $F'$. Since $X'$ is normal, the Cartier divisor $X'_0$ satisfies $S_1$, and being generically reduced it is reduced. $\square$

*Proof of Corollary 13.3.5.* For $X$ semistable, $X$ is smooth and $X_0$ is a reduced simple normal crossings divisor, so $(X, X_0)$ is dlt by Definition 4.2.2 and Corollary 4.2.13, and $X_0 = \operatorname{div}(t)$ near $X_0$. For a stable family $(X, \Delta)$, Theorem 13.3.2 shows that $(X, \Delta + X_0)$ is lc. With $X_0$ reduced, Proposition 13.3.3 shows that $(X', \Delta' + (X'_0)_{\mathrm{red}})$ is lc and $K_{X'} + \Delta' + (X'_0)_{\mathrm{red}} = g^*(K_X + \Delta + X_0)$. Here $X'_0$ is reduced by Proposition 13.3.4 with all $m_i = 1$, and $g^* X_0 = X'_0$ is principal, so $K_{X'} + \Delta' = g^*(K_X + \Delta)$ up to a principal divisor near $X'_0$, and it is $\mathbb{Q}$-Cartier and ample over $T'$, since $g$ is finite. Theorem 13.3.2 then shows that $(X', \Delta') \to T'$ is a stable family. $\square$

### Exercises

1. (A) In Example 13.3.7, show that for general $F_4$ and $F_5$ the surface $X_0$ is smooth outside $p$, that the lines through $p$ contained in $X_0$ are the $20$ lines over the points of $\{F_4 = F_5 = 0\} \subseteq \mathbb{P}^2$, and that projection from $p$ is a birational map $X_0 \dashrightarrow \mathbb{P}^2$ with inverse $(x : y : z) \mapsto (x F_4 : y F_4 : z F_4 : -F_5)$.
2. (A) Show that the log canonical threshold of $X_0$ in the smooth threefold $X$ of Example 13.3.7 at $p$ is $\frac34$, using the blow-up of $p$ as a log resolution.
3. (B) Let $X$ be a smooth surface and $f \colon X \to T$ a morphism with $X_0 = a F_1 + b F_2$ near a point where the smooth curves $F_1$ and $F_2$ meet transversally. Let $e = \operatorname{lcm}(a, b)$ and $d = \gcd(a, b)$. Show that near the point the normalization of the base change of order $e$ is a disjoint union of $d$ smooth surfaces, each with reduced special fibre with two transversal components. Use the local equation $s^e = x^a y^b$ and the factorization of $s^e - (x^{a/d} y^{b/d})^d$.
4. (B) In Example 13.3.6, show that $X^*$ does not extend to a stable family over $T$ itself, using the action of $\mu_2$ on the special fibre of $S \times \mathbb{A}^1_s$ and the uniqueness of stable limits proved in Section 3.
5. (B) Let $\ell_1, \dots, \ell_5$ be general linear forms and $G$ a general quintic form on $\mathbb{P}^3$, and let $X = \{\ell_1 \cdots \ell_5 + t G = 0\} \subseteq \mathbb{P}^3 \times \mathbb{A}^1$. Show that $X$ is normal with $50$ ordinary double points on $X_0$, at the points where $G = 0$ meets the $10$ double lines, that $X_0$ is slc with semi-smooth points and the degenerate cusps of Definition 13.1.21 at the $10$ triple points, and that $X \to T$ is a stable family without base change.
6. (C) Let $X$ be a smooth threefold and $f \colon X \to T$ a morphism with $X_0 = F_1 + 2 F_2 + 3 F_3$ near a point where the three smooth components meet transversally. Show that the normalization of the base change of order $6$ is toric near the point, compute its cone and show that it is a cyclic quotient singularity of order $6$, and verify directly that $(X', X'_0)$ is lc, as Proposition 13.3.3 predicts.

### Lean

None of these statements is in Lean. Mathlib has no log canonical pairs and no semistable reduction.

### Notes and history

Kollár and Shepherd-Barron (KSB88) introduced stable families of surfaces over a curve and showed how semistable reduction and the minimal model program give their limits; this chapter follows their outline in all dimensions. Semistable reduction is due to Kempf, Knudsen, Mumford and Saint-Donat (KKMS73); its use here, through Theorem 8.6.2, is the reason for the restriction to characteristic $0$. Inversion of adjunction on log canonicity is due to Kawakita for normal divisors, and the $S_2$ property of the special fibre is due to Alexeev in a special case and to Kollár in general (Kol13, Chapter 7). The quintic of Example 13.3.7 is a standard example of a KSBA degeneration of quintic surfaces with a K3 component; Section 2 computes its limit.
