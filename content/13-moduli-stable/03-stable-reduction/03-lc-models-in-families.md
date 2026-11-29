---
title: Log canonical models in families and uniqueness of limits
nodes: []
sources: [HX13, Kol23, Kol13, KSB88, BCHM10, Kov09]
reads_with: [Kol23:2, HX13:1, Kov09:6]
requires: [8.1, 8.6, 9.5, 13.1, 13.2]
level: research
kind: theorem
status: drafted
drafted_by: writer@claude-opus-5-5
reviewed_by: []
---
## Log canonical models in families and uniqueness of limits

### Statement

The conventions of Section 1 stay in force. Theorem 13.3.8 covers families whose general fibre is smooth with ample canonical class. For pairs, and for general fibres that are only slc, the total space of a semistable model with its special fibre is an lc pair that is not klt, and Theorem 9.5.3 does not apply. The missing input is the theorem of Hacon and Xu.

**Theorem 13.3.12 (stable reduction for stable pairs; Hacon and Xu; cited).** Let $(X^*, \Delta^*) \to T^*$ be a flat projective morphism with $X^*$ demi-normal, $\Delta^*$ an effective $\mathbb{Q}$-divisor with no component in a fibre or in the conductor, $K_{X^*} + \Delta^*$ $\mathbb{Q}$-Cartier and ample over $T^*$, and every fibre a stable pair. Then there are a finite base change $T' \to T$ and a flat projective morphism $(X', \Delta') \to T'$ with the same properties over all of $T'$, whose restriction to $T'^*$ is the pullback of $(X^*, \Delta^*)$. If $X^*$ is normal, then $X'$ is normal, and for any log resolution $Y \to X'$ that is semistable over $T'$ in the sense of Definition 8.6.1 and has horizontal boundary $\Delta_Y$, the strict transform of $\Delta'$ plus the reduced horizontal exceptional divisor,
$$X' = \operatorname{Proj}_{T'} \bigoplus_{m \geq 0} \pi_* \mathcal{O}_Y\big(\lfloor m (K_Y + \Delta_Y + Y_0) \rfloor\big)$$
is the log canonical model of $(Y, \Delta_Y + Y_0)$ over $T'$ (HX13; Kol23, Chapter 2, cited).

Lean: not yet in Lean.

**Theorem 13.3.13 (uniqueness of stable limits).** Let $(X, \Delta) \to T$ and $(X', \Delta') \to T$ be stable families in the sense of Definition 13.3.1, and let $\varphi^* \colon X^* \to X'^*$ be an isomorphism over $T^*$ with $\varphi^*_* \Delta^* = \Delta'^*$. Then $\varphi^*$ extends to an isomorphism $\varphi \colon X \to X'$ over $T$ with $\varphi_* \Delta = \Delta'$.

Lean: not yet in Lean.

**Corollary 13.3.14 (the valuative criterion for stable families).** Every family of stable pairs over $T^*$ as in Theorem 13.3.12 extends, after a finite base change $T' \to T$, to a family of stable pairs over $T'$, and the extension is unique up to unique isomorphism. If $X^*$ is normal the extension is a stable family, and its special fibre is the stable limit of Definition 13.3.1, which is independent of the base change up to isomorphism.

Lean: not yet in Lean.

### Proof in words

Existence is the hard part, and is the theorem of Hacon and Xu: the pair formed by a semistable log resolution and its reduced special fibre is lc, its log canonical class is big over the base, and over the punctured base it already has a log canonical model, namely the given family; Hacon and Xu show that such a pair has a log canonical model over the whole base. For non-normal general fibres the normalization reduces the problem to normal pairs with the conductor in the boundary, and Kollár's gluing theory puts the limits of the components back together. Uniqueness is easier and uses only the definitions. On a common resolution $W$ of two stable families, the divisor $K_W$ plus the boundary, the reduced special fibre and the reduced horizontal exceptional divisors is the pullback of the log canonical class from either side plus an effective exceptional divisor, because both pairs are lc and have reduced special fibres. So both families are the relative Proj of the same section ring on $W$. The ampleness of $K + \Delta$ is essential: models on which $K$ is only nef need not be unique, as flops show.

### Examples

**Example 13.3.15 (Atiyah flops: minimal models of a family are not unique).** In Example 13.3.10, the relative canonical model $\phi \colon Y \to X^c$ contracts $20$ curves $\widetilde\ell_i$ with normal bundle $\mathcal{O}(-1) \oplus \mathcal{O}(-1)$. The divisor $\widetilde X_0$ is negative on each of them, $\widetilde X_0 \cdot \widetilde\ell_i = -1$, and $\phi$ is a small contraction, so the flop
$$Y^+ = \operatorname{Proj}_{X^c} \bigoplus_{m \geq 0} \mathcal{O}_{X^c}(m \phi_* \widetilde X_0)$$
exists, is projective over $T'$, and replaces each $\widetilde\ell_i$ by a curve $\ell_i^+$ as in Proposition 8.1.11. The threefold $Y^+$ is smooth, $K_{Y^+}$ is nef over $T'$ and not ample, and $Y^+ \cong Y$ over $T'^*$. In the flop the divisor $\widetilde X_0$, which contains $\widetilde\ell_i$ as a $(-1)$-curve, loses it: its strict transform is $\widetilde X_0$ with the $20$ curves contracted, which is $\mathbb{P}^2$. The divisor $S$, which met $\widetilde\ell_i$ transversally in one point, gains $\ell_i^+$: its strict transform is the blow-up of $S$ at the $20$ points of $C$ over the $20$ points of $\bar C$ with $F_5 = 0$. So
$$Y_0 = \operatorname{Bl}_{20} \mathbb{P}^2 \cup_C S, \qquad Y^+_0 = \mathbb{P}^2 \cup_{\bar C} \operatorname{Bl}_{20} S.$$
Both $Y$ and $Y^+$ are semistable models of the same family, both have relative canonical class nef over $T'$, and their special fibres are not isomorphic: $\operatorname{Bl}_{20} \mathbb{P}^2$ is not a component of $Y^+_0$. Choosing for each of the $20$ curves whether to flop gives more models, some of them only proper and not projective over $T'$. All of them have the same relative canonical model $X^c$. So Theorem 13.3.13 fails if $K + \Delta$ is only required to be nef over $T$, and the stable limit is the canonical model and not a minimal model.

**Example 13.3.16 (a non-normal limit without base change).** Let $\ell_1, \dots, \ell_5$ be general linear forms and $G$ a general quintic form on $\mathbb{P}^3$, and $X = \{\ell_1 \cdots \ell_5 + t G = 0\} \subseteq \mathbb{P}^3 \times T$. The special fibre $X_0$ is the union of the five planes $P_i = \{\ell_i = 0\}$, meeting pairwise in $10$ lines, three at a time in $10$ points. The total space is singular exactly at the $50$ points where $G = 0$ meets the $10$ double lines, and at such a point, on $P_1 \cap P_2$ say, the local equation is $xy + t z = 0$ in suitable coordinates, an ordinary double point. Near a triple point the total space is smooth and $X_0$ is three transversal planes. So $X_0$ is reduced, its singularities are double normal crossings along the lines and the degenerate cusps of Definition 13.1.21 at the triple points, which are slc by Proposition 13.1.22. Since $X$ is Gorenstein with $K_X = \mathcal{O}(1)$, ample over $T$, the family is stable without any base change, and by Theorem 13.3.13 the union of five planes is the stable limit of the general quintic surfaces $X_t$. On the normalization $\bigsqcup P_i$, the conductor on $P_i$ is the union of the four lines $P_i \cap P_j$, so $K_{P_i} + D_i = \mathcal{O}_{P_i}(1)$ and
$$K_{X_0}^2 = 5 \cdot 1 = 5,$$
as Proposition 13.3.9 requires. The blow-up of $P_1$, then of the strict transforms of $P_2$, $P_3$ and $P_4$, resolves the $20$, $15$, $10$ and $5$ double points on these planes and gives a semistable model $Y \to T$; other orders of blow-ups give other semistable models, all with the same relative canonical model $X$.

### Proof

*About Theorem 13.3.12.* This is an outline. For $X^*$ normal, let $X$ be a projective flat closure of $X^*$ over $T$, as in the proof of Theorem 13.3.8, and $\Delta$ the closure of $\Delta^*$. Theorem 8.6.2, applied to a log resolution, gives a finite base change $T' \to T$ and a semistable model $\pi \colon Y \to T'$ on which the special fibre, the exceptional divisors and the strict transform of $\Delta$ form a divisor with simple normal crossings. The pair $(Y, \Delta_Y + Y_0)$ is lc, its log canonical class is big over $T'$, and its restriction to $T'^*$ has the log canonical model $(X^*, \Delta^*) \times_{T^*} T'^*$, because the reduced horizontal exceptional divisors have log discrepancy $0$ on a log resolution and the pair $(X^*, \Delta^*)$ is lc. Hacon and Xu prove that an lc pair, projective over $T'$, with these properties, and such that every lc centre that meets the special fibre is controlled by its restriction to $T'^*$ in the sense of HX13, has a log canonical model over $T'$; in the present situation this is the existence of the lc closure of $(X^*, \Delta^*)$ (HX13, cited). The argument after that is the second half of the proof of Theorem 13.3.8: discrepancies increase on the lc model, so $(X', \Delta' + X'_0)$ is lc, the special fibre $X'_0$ is reduced, and Theorem 13.3.2 makes it slc.

For $X^*$ demi-normal, let $\nu \colon (X^{*n}, \Delta^{*n} + D^{*n}) \to (X^*, \Delta^*)$ be the normalization with conductor $D^{*n}$. By Proposition 13.1.13 and Theorem 13.1.15, its components are families of stable pairs with normal total space over $T^*$, and the involution $\tau^*$ of the normalization $D^{*\nu}$ of $D^{*n}$ preserves the different. The normal case gives stable limits $(X'^n, \Delta'^n + D'^n)$ over a common base change $T'$. The normalization of $D'^n$ with the different is a family of stable pairs over $T'$ by adjunction to the lc centre $D'^n$ (Kol23, Chapter 2, cited), so $\tau^*$ extends to an involution $\tau$ of it by Theorem 13.3.13, which still preserves the different. Kollár's gluing theorem, Theorem 13.1.16, applied over $T'$, glues $X'^n$ along $\tau$ to the family $(X', \Delta')$; this step needs Kollár's gluing theory in families, which is in Kol23, Chapter 2, and is cited. $\square$

*Proof of Theorem 13.3.13.* Let $W$ be a smooth variety with projective birational morphisms $p \colon W \to X$ and $q \colon W \to X'$ with $q = \varphi^* \circ p$ over $T^*$, for instance a resolution of the closure of the graph of $\varphi^*$, chosen so that the special fibre $W_0$, the exceptional divisors of $p$ and of $q$ and the strict transform $\Delta_W$ of $\Delta$ form a divisor with simple normal crossings. Since $\Delta$ and $\Delta'$ have no components in the special fibre, they are the closures of $\Delta^*$ and $\Delta'^*$, and $\Delta_W$ is also the strict transform of $\Delta'$. Over $T^*$ the morphisms $p$ and $q$ differ by an isomorphism, so the horizontal $p$-exceptional prime divisors are the horizontal $q$-exceptional ones; let $E_{\mathrm{hor}}$ be their reduced sum, and put
$$D = K_W + \Delta_W + (W_0)_{\mathrm{red}} + E_{\mathrm{hor}}.$$
This divisor does not depend on whether $W$ is viewed over $X$ or over $X'$.

Compare $D$ with $p^*(K_X + \Delta + X_0)$, which is $\mathbb{Q}$-Cartier because $K_X + \Delta$ is and $X_0 = \operatorname{div}(t)$. The two divisors agree outside the $p$-exceptional divisors: on horizontal non-exceptional components both have the coefficients of $\Delta$, and every non-exceptional component of $W_0$ is the strict transform of a component of $X_0$, which has multiplicity $1$ in $X_0$ because $X_0$ is reduced, and coefficient $1$ in $(W_0)_{\mathrm{red}}$. Every $p$-exceptional prime divisor $G$ has coefficient $1$ in $(W_0)_{\mathrm{red}} + E_{\mathrm{hor}}$, so
$$D = p^*(K_X + \Delta + X_0) + \sum_{G \ p\text{-exceptional}} \big( a(G, X, \Delta + X_0) + 1 \big) G.$$
By Theorem 13.3.2 the pair $(X, \Delta + X_0)$ is lc, so all coefficients of $F = \sum_G (a(G, X, \Delta + X_0) + 1) G$ are nonnegative, and $F$ is $p$-exceptional.

Let $m \geq 1$ be such that $L = m(K_X + \Delta + X_0)$ is Cartier and $mF$ is integral. Then $p_* \mathcal{O}_W(p^* L + m F) = \mathcal{O}_X(L)$: a rational function $\psi$ with $\operatorname{div}(\psi) + p^* L + m F \geq 0$ over $p^{-1}(U)$ satisfies $\operatorname{div}(\psi) + L \geq 0$ on $U$, because $p_*$ of the divisor is $\operatorname{div}(\psi) + L$ and $F$ is exceptional, and the converse holds because $F \geq 0$. With $f \colon X \to T$ and $h \colon W \to T$, this gives
$$\bigoplus_{k \geq 0} h_* \mathcal{O}_W(k m D) = \bigoplus_{k \geq 0} f_* \mathcal{O}_X(k L).$$
Since $X_0$ is principal, $L$ is linearly equivalent to $m(K_X + \Delta)$ over $T$, which is ample over $T$, so $X = \operatorname{Proj}_T \bigoplus_k h_* \mathcal{O}_W(kmD)$. The same argument for $(X', \Delta')$, with the same $W$ and the same $D$, gives $X' = \operatorname{Proj}_T \bigoplus_k h_* \mathcal{O}_W(kmD)$ for $m$ divisible enough. The resulting isomorphism $\varphi \colon X \to X'$ is induced by the identity of $W$, so it agrees with $\varphi^*$ over $T^*$, and $\varphi_* \Delta = \Delta'$ because both are the push-forwards of $\Delta_W$. $\square$

*Proof of Corollary 13.3.14.* Existence after a finite base change is Theorem 13.3.12. For normal $X^*$, two extensions over $T'$ are stable families that agree over $T'^*$, so they are isomorphic by Theorem 13.3.13, and the isomorphism is unique because it is determined on the dense open set over $T'^*$ and $X'$ is separated and reduced. For two base changes $T'$ and $T''$, both extensions pulled back to a common further base change $T'''$ are stable families by Corollary 13.3.5, so they agree; this is the independence of the stable limit from the base change. For demi-normal $X^*$, uniqueness follows from the normal case applied to the normalization, together with the uniqueness of the extension of the involution $\tau$, and Theorem 13.1.16. $\square$

### Exercises

1. (A) In Example 13.3.15, show that $Y^+_0$ is a reduced divisor with simple normal crossings, so that $Y^+ \to T'$ is semistable, and compute $K^2$ of each component of $Y_0$ and of $Y^+_0$.
2. (A) Let $(X, \Delta) \to T$ be a stable family. Show that every automorphism of $(X^*, \Delta^*)$ over $T^*$ extends uniquely to an automorphism of $(X, \Delta)$ over $T$, and deduce that a group of automorphisms of the family over $T^*$ acts faithfully on the stable limit.
3. (B) In Example 13.3.16, show that the blow-up of $P_1$ is a small resolution of the $20$ double points on $P_1$ whose exceptional curves lie in the strict transform of $P_1$, and deduce that the components of the special fibre of the semistable model $Y$ are the planes $P_1, \dots, P_5$ blown up at $20$, $15$, $10$, $5$ and $0$ points.
4. (B) Let $C^* \to T^*$ be a family of smooth curves of genus $g \geq 2$. Deduce Theorem 13.2.22 from Theorem 13.3.13, and check that the proof of Theorem 13.3.13 in this case is the argument through the relative canonical model of Proposition 13.2.24.
5. (B) Show that in Theorem 13.3.13 the condition that $K_X + \Delta$ be ample over $T$ can be replaced by: $K_X + \Delta$ is $\mathbb{Q}$-Cartier, the family is lc with reduced special fibre, and the restriction of $K_X + \Delta$ to $X_0$ is ample. Use the fact that ampleness over a curve germ can be tested on the special fibre.
6. (C) Let $(X, \Delta) \to T$ be a family of stable curves with $\Delta$ a sum of $n$ disjoint sections with coefficient $1$. Show that Theorem 13.3.13 gives the separatedness of the moduli space of stable $n$-pointed curves, and that it fails if two sections are allowed to meet in the special fibre, by producing two families over $T$ that agree over $T^*$ and have non-isomorphic special fibres.

### Lean

None of these statements is in Lean. The proof of Theorem 13.3.13 uses only divisors, discrepancies and relative Proj, and is a possible first target once lc pairs and relative section rings are available in Mathlib.

### Notes and history

Kollár and Shepherd-Barron (KSB88) proved stable reduction for surfaces, where the existence of the relative log canonical model came from the minimal model program for threefolds. Uniqueness of stable limits is the separatedness of the moduli functor and goes back to the same paper; the argument through a common resolution is in Kol23, Chapter 2, and in Kov09. Theorem 13.3.12 in arbitrary dimension needed the existence of log canonical models for lc pairs in families, which Hacon and Xu proved in HX13, building on Birkar, Cascini, Hacon and McKernan (BCHM10). With boundedness, which is the subject of the Chapter on boundedness, properness and projectivity, Corollary 13.3.14 is the valuative criterion that makes the moduli space of stable pairs proper. The flops of Example 13.3.15 are the reason the moduli space parametrizes canonical models rather than minimal models.
