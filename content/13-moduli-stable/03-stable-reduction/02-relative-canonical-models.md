---
title: Relative canonical models
nodes: []
sources: [KSB88, KKMS73, BCHM10, KM98, Kol13, Kol23]
reads_with: [KSB88:5, Kol23:2, KM98:7]
requires: [4.3, 4.5, 8.1, 8.6, 9.1, 9.5, 13.1, 13.2, P3.13]
level: research
kind: theorem
status: drafted
drafted_by: writer@claude-opus-5-5
reviewed_by: []
---
## Relative canonical models

### Statement

The conventions of Section 1 stay in force: $T$ is the germ of a smooth curve at $0$ with local parameter $t$, over an algebraically closed field of characteristic $0$.

**Theorem 13.3.8 (stable reduction with smooth general fibre; Kollár and Shepherd-Barron).** Let $f^* \colon X^* \to T^*$ be a smooth projective morphism whose fibres $X_t$ have ample canonical class. There are a finite base change $T' \to T$ and a stable family $X^c \to T'$, in the sense of Definition 13.3.1 with $\Delta = 0$, whose restriction to $T'^*$ is $X^* \times_{T^*} T'^*$. More precisely, if $Y \to T'$ is any semistable model of $X^* \times_{T^*} T'^*$, then
$$X^c = \operatorname{Proj}_{T'} \bigoplus_{m \geq 0} \pi_* \mathcal{O}_Y(m K_Y),$$
where $\pi \colon Y \to T'$, is the relative canonical model of $Y$ over $T'$, and it is a stable family.

Lean: not yet in Lean.

**Proposition 13.3.9 (the volume is constant).** Let $(X, \Delta) \to T$ be a stable family of relative dimension $n$. Then $(K_{X_t} + \Delta_t)^n$ is independent of $t \in T$. In particular a stable limit of a family of stable pairs has the same volume as the general fibre.

Lean: not yet in Lean.

### Proof in words

Semistable reduction gives a smooth total space $Y$ whose special fibre is a reduced simple normal crossings divisor, so $(Y, Y_0)$ is lc, and $K_Y + Y_0$ is linearly equivalent to $K_Y$ over the base because $Y_0$ is principal. The canonical class $K_Y$ is big over the base, because it is ample on the general fibre, and the theorem of Birkar, Cascini, Hacon and McKernan gives its relative canonical model $X^c$. Passing to the canonical model only raises discrepancies, so $(X^c, X^c_0)$ is still lc; the special fibre $X^c_0$ is the image of $Y_0$ and is still reduced. Adjunction and inversion of adjunction (Theorem 13.3.2) turn this into the statement that $X^c_0$ is slc, and $K_{X^c}$ is ample over the base by construction. The volume is constant because it is the leading coefficient of a Hilbert polynomial in a flat family.

### Examples

**Example 13.3.10 (a quintic with a quadruple point, the stable limit).** Continue Example 13.3.7. The semistable model $Y \to T'$, after the base change $t = s^4$, has special fibre $Y_0 = S + \widetilde X_0$, where $S$ is a smooth quartic K3 surface, $\widetilde X_0$ is the blow-up of the quintic $X_0$ at its quadruple point $p$, and the two meet along a smooth plane quartic $C$. Put $L = K_Y + Y_0$, which is linearly equivalent to $K_Y$ near $Y_0$. By Example 13.3.7,
$$L|_S = \mathcal{O}_S(1), \qquad L|_{\widetilde X_0} = h - C, \qquad (h - C)^2 = 5 - 4 = 1, \qquad (h - C) \cdot C = 4.$$

*The curves on which $L$ is trivial.* Let $\Gamma \subseteq \widetilde X_0$ be an irreducible curve other than $C$, with image $\bar\Gamma \subseteq X_0$ of degree $d$ and multiplicity $\mu$ at $p$. Then $h \cdot \Gamma = d$ and $C \cdot \Gamma = \mu$, so $L \cdot \Gamma = d - \mu \geq 0$, with equality exactly when $\bar\Gamma$ is a line through $p$, since projection from $p$ maps $\bar\Gamma$ onto a curve of degree $d - \mu$ unless $\bar\Gamma$ is such a line. A line through $p$ in the direction $(x : y : z)$ lies in $X_0$ if and only if $w F_4(x, y, z) + F_5(x, y, z)$ vanishes for all $w$, that is, $F_4 = F_5 = 0$. For general $F_4$ and $F_5$ these are $20$ distinct points of $\mathbb{P}^2$, and so $X_0$ contains exactly $20$ lines $\ell_1, \dots, \ell_{20}$ through $p$. With $\widetilde\ell_i$ the strict transforms, $L$ is nef on $Y_0$, ample on $S$, and $L \cdot \Gamma = 0$ for a curve $\Gamma \subseteq Y_0$ exactly when $\Gamma$ is one of the $\widetilde\ell_i$. Since $L$ is ample on the general fibre, $K_Y$ is nef and big over $T'$; by the relative base point free theorem (KM98, Theorem 3.3, cited) it is semiample over $T'$, and the relative canonical model is the morphism $\phi \colon Y \to X^c$ that contracts exactly the $20$ curves $\widetilde\ell_i$.

*The contracted curves.* On $\widetilde X_0$, $K_{\widetilde X_0} \cdot \widetilde\ell_i = (h - 2C) \cdot \widetilde\ell_i = 1 - 2 = -1$, so $\widetilde\ell_i^2 = -1$ on $\widetilde X_0$ by adjunction, and $\widetilde\ell_i \cong \mathbb{P}^1$. The normal bundle of $\widetilde X_0$ in $Y$ restricts to $\mathcal{O}_Y(Y_0 - S)|_{\widetilde\ell_i} = \mathcal{O}(-S \cdot \widetilde\ell_i) = \mathcal{O}(-1)$, because $Y_0$ is principal and $\widetilde\ell_i$ meets $S$ transversally in one point of $C$. So the normal bundle of $\widetilde\ell_i$ in $Y$ is an extension of $\mathcal{O}(-1)$ by $\mathcal{O}(-1)$, which splits because $H^1(\mathbb{P}^1, \mathcal{O}) = 0$:
$$N_{\widetilde\ell_i / Y} \cong \mathcal{O}(-1) \oplus \mathcal{O}(-1).$$
A smooth rational curve with this normal bundle in a smooth threefold has a formal neighbourhood isomorphic to that of the exceptional curve of Proposition 8.1.11, and its contraction is an ordinary double point $\{xy = zw\}$, a classical fact cited here without proof. So $X^c$ has exactly $20$ ordinary double points, all on $X^c_0$, and $K_{X^c}$ is Cartier.

*The plane component.* Projection from $p$ is a morphism $\rho \colon \widetilde X_0 \to \mathbb{P}^2$: the line through $p$ in a direction $q$ with $F_4(q) \neq 0$ or $F_5(q) \neq 0$ meets $X_0$ at $p$ with multiplicity $4$ and in exactly one further point, while for the $20$ directions with $F_4 = F_5 = 0$ the whole line $\ell_i$ lies over $q$. The inverse is $(x : y : z) \mapsto (x F_4 : y F_4 : z F_4 : -F_5)$. So $\rho$ is birational, it contracts exactly the $20$ disjoint $(-1)$-curves $\widetilde\ell_i$, and $\widetilde X_0 \cong \operatorname{Bl}_{20} \mathbb{P}^2$, consistently with $K_{\widetilde X_0}^2 = (h - 2C)^2 = 5 - 16 = -11 = 9 - 20$. The exceptional curve $C$ is the set of directions at $p$, so $\rho$ maps it isomorphically onto the quartic $\bar C = \{F_4 = 0\} \subseteq \mathbb{P}^2$, which passes through the $20$ points, and $C^2 = 16 - 20 = -4$. A general plane through $p$ pulls back to $h - C$, so $h - C = \rho^* \mathcal{O}_{\mathbb{P}^2}(1)$, and $\phi$ maps $\widetilde X_0$ onto $\mathbb{P}^2$ through $\rho$.

*The stable limit.* The curves $\widetilde\ell_i$ meet $S$ in one point each, and near each double point $X^c_0 = \{s = 0\}$ is the divisor $\{x = 0\} = \{x = z = 0\} \cup \{x = w = 0\}$ of $\{xy = zw\}$, two smooth planes meeting transversally along a line. So $\phi$ maps $S$ bijectively onto a smooth surface and is an isomorphism on $S$, and
$$X^c_0 = \mathbb{P}^2 \cup_{\bar C \cong C} S,$$
the plane and the quartic K3 surface glued along the plane quartic $\bar C$ and the hyperplane section $C = \{s = 0\} \cap S$, with normal crossings along the double curve and no other singularities. By Theorem 13.1.16 this is the slc surface given by $(\mathbb{P}^2, \bar C) \sqcup (S, C)$ and the isomorphism $\bar C \cong C$, and
$$K_{\mathbb{P}^2} + \bar C = \mathcal{O}_{\mathbb{P}^2}(1), \qquad K_S + C = \mathcal{O}_S(1), \qquad K_{X^c_0}^2 = 1 + 4 = 5,$$
which is $K_{X_t}^2$ for a smooth quintic, as Proposition 13.3.9 predicts. The plane quartic $\bar C$ and the K3 surface $S$ determine each other: $S$ is the cyclic cover of $\mathbb{P}^2$ of degree $4$ branched along $\bar C$.

**Example 13.3.11 (curves).** For a family of smooth curves of genus $g \geq 2$, Theorem 13.3.8 is Theorem 13.2.21. If $Y \to T'$ is a semistable model, the relative canonical model contracts the chains of smooth rational curves in $Y_0$ that meet the rest of $Y_0$ in two points, as in Proposition 13.2.24, and each chain of length $k$ becomes a singularity $xy = s^{k + 1}$ of the total space, an $A_k$ surface singularity. The special fibre is the stable curve of Definition 13.2.1, and the total space with its special fibre is lc by Theorem 4.3.20, as the proof of Theorem 13.3.8 shows in general.

### Proof

*Proof of Theorem 13.3.8.* Shrinking $T$, the line bundle $\omega_{X^*/T^*}^{\otimes m}$ is relatively very ample for some $m$ and embeds $X^*$ in $\mathbb{P}^N_{T^*}$. Let $X \subseteq \mathbb{P}^N_T$ be the flat closure of $X^*$, which is flat and projective over $T$ by Proposition P3.13.5. Theorem 8.6.2 gives a finite base change $T' \to T$ and a semistable model $\pi \colon Y \to T'$ of $X^* \times_{T^*} T'^*$.

The variety $Y$ is smooth, so $(Y, 0)$ is klt, and $K_Y$ is $\pi$-big because its restriction to the generic fibre is ample. Theorem 9.5.3 gives a log canonical model of $K_Y$ over $T'$, which is the variety $X^c$ of the statement, with a birational contraction $\phi \colon Y \dashrightarrow X^c$ such that $K_{X^c} = \phi_* K_Y$ is $\mathbb{Q}$-Cartier and ample over $T'$. Over $T'^*$ the canonical class of $Y$ is already ample over the base, so $\phi$ is an isomorphism there, and $X^c$ restricts to $X^* \times_{T^*} T'^*$ over $T'^*$. The variety $X^c$ is normal, and it is flat over $T'$ because it is integral and dominates a smooth curve.

Let $p \colon W \to Y$ and $q \colon W \to X^c$ be a common resolution. By Lemma 9.1.13,
$$p^* K_Y = q^* K_{X^c} + E$$
with $E \geq 0$ and $q$-exceptional. The divisor $Y_0 = \operatorname{div}(s)$ is principal, as is $X^c_0 = \operatorname{div}(s)$, and $p^* Y_0 = q^* X^c_0$. So $p^*(K_Y + Y_0) = q^*(K_{X^c} + X^c_0) + E$, and for every prime divisor $G$ on $W$,
$$a(G, X^c, X^c_0) = a(G, Y, Y_0) + \operatorname{mult}_G E \geq a(G, Y, Y_0) \geq -1,$$
the last inequality because $(Y, Y_0)$ is lc by Corollary 13.3.5. So $(X^c, X^c_0)$ is lc.

The components of $X^c_0$ are the images of the components of $Y_0$ that $\phi$ does not contract, and $s$ vanishes to order $1$ along each of them, since it does on $Y$ and $\phi$ is an isomorphism at the generic points of these components. So $X^c_0$ is generically reduced; being a Cartier divisor on the normal variety $X^c$, it satisfies $S_1$ and is reduced. Theorem 13.3.2 now shows that $X^c_0$ is demi-normal and slc, and with $K_{X^c}$ ample over $T'$ the family $X^c \to T'$ is stable. $\square$

*Proof of Proposition 13.3.9.* Since $K_X + \Delta$ is $\mathbb{Q}$-Cartier, after shrinking $T$ there is an $m \geq 1$ such that $M = \mathcal{O}_X(m(K_X + \Delta))$ is a line bundle, ample over $T$. By Theorem 13.3.2 and since each fibre $X_t$ is principal near $X_t$, the restriction $M|_{X_t}$ is the line bundle $\mathcal{O}_{X_t}(m(K_{X_t} + \Delta_t))$. The morphism $X \to T$ is flat, so the Hilbert polynomial $\chi(X_t, M^{\otimes k}|_{X_t})$ is independent of $t$ by Theorem P3.13.16. Its leading coefficient is $m^n (K_{X_t} + \Delta_t)^n / n!$. $\square$

### Exercises

1. (A) In Example 13.3.10, show directly that $\phi$ does not contract the curve $C$, by computing $L \cdot C$ on $S$ and on $\widetilde X_0$, and check that the two answers agree.
2. (A) Show that the smooth quartic $S = \{F_4(x, y, z) + s^4 = 0\}$ is a cyclic cover of $\mathbb{P}^2$ of degree $4$ branched along $\bar C$, and that its hyperplane section $\{s = 0\}$ maps isomorphically onto $\bar C$.
3. (B) Use the exact sequence of Exercise 2 of Section 2 of Chapter 1 to show that the stable limit $X^c_0$ of Example 13.3.10 has $\chi(\mathcal{O}) = 1 + 2 - (1 - 3) = 5$, and check this against $\chi(\mathcal{O}) = 5$ for a smooth quintic surface, as flatness predicts.
4. (B) Show that the threefold $X^c$ of Example 13.3.10 is not $\mathbb{Q}$-factorial: the plane $\mathbb{P}^2 \subseteq X^c_0$ is a Weil divisor that is not $\mathbb{Q}$-Cartier at the $20$ double points.
5. (B) Let $X \to T$ be a stable family and suppose that $X_0$ is normal. Show that $X$ is klt near $X_0$ if $X_0$ is klt, using Theorem 4.5.28 and the fact that $X_0$ is Cartier.
6. (C) Show that the stable limit of Example 13.3.10 depends only on $F_4$ and not on $F_5$, and that two general plane quartics give isomorphic limits if and only if they are projectively equivalent. Conclude that these limits form a family of dimension $6$ in the moduli space of stable surfaces with $K^2 = 5$ and $\chi(\mathcal{O}) = 5$, whose open part of smooth quintics has dimension $40$.

### Lean

None of these statements is in Lean. The relative canonical model rests on Theorem 9.5.3, which is far from Mathlib.

### Notes and history

Theorem 13.3.8 is the argument of Kollár and Shepherd-Barron (KSB88) for surfaces, where the existence of relative canonical models of semistable threefolds came from Mori's theorem on threefold flips. In higher dimension the same argument runs on the theorem of Birkar, Cascini, Hacon and McKernan, Theorem 9.5.3, and Kollár's adjunction theorem for the special fibre; Kol23, Chapter 2, has the details and the case of pairs. The degeneration of a quintic to a plane glued to a K3 surface is a standard example in the study of the KSBA compactification of the moduli space of quintic surfaces; the plane component comes from the quadruple point, and the K3 surface from its tangent cone.
