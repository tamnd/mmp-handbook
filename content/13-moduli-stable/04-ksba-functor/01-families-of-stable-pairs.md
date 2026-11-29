---
title: Families of stable pairs
nodes: []
sources: [Kol23, KSB88, Kov09, Kol13, Con00]
reads_with: []
requires: [4.2, 4.5, P1.11, P3.13, P4.5, P7.1, P8.7]
level: research
kind: theorem
status: drafted
drafted_by: writer@claude-opus-5-5
reviewed_by: []
---
## Families of stable pairs

### Statement

Throughout, $k$ is an algebraically closed field of characteristic $0$ and all schemes are Noetherian over $k$. Demi-normal schemes and slc pairs are those of Chapter 1 (slc pairs).

**Definition 13.4.1 (stable pairs).** A *stable pair* is a pair $(X, \Delta)$ such that $X$ is a connected projective demi-normal scheme of pure dimension $n$, $\Delta$ is an effective $\mathbb{Q}$-divisor whose support contains no irreducible component of the singular locus of $X$ in codimension $1$, the pair $(X, \Delta)$ is slc, and $K_X + \Delta$ is an ample $\mathbb{Q}$-Cartier $\mathbb{Q}$-divisor. Its *volume* is the intersection number $v = ((K_X + \Delta)^n)$. When $\Delta = 0$, $X$ is a *stable variety*.

**Definition 13.4.2 (relative Mumford divisors).** Let $f \colon X \to S$ be a flat morphism of finite type whose fibres are demi-normal of pure dimension $n$. A closed subscheme $D \subseteq X$ is a *relative Mumford divisor* if there is an open subset $U \subseteq X$ with the following properties for every $s \in S$:

1. the complement $X_s \setminus U_s$ has codimension at least $2$ in $X_s$, and $U_s$ is Gorenstein;
2. $D \cap U$ is a relative Cartier divisor over $S$, that is, an effective Cartier divisor on $U$ that is flat over $S$, and $D$ is the closure of $D \cap U$;
3. $D_s \cap U_s$ contains no generic point of the singular locus of $X_s$.

A *relative Mumford $\mathbb{Q}$-divisor* is a formal sum $\Delta = \sum a_i D_i$ with $a_i \in \mathbb{Q}_{> 0}$ and $D_i$ relative Mumford divisors, all for one open set $U$. Its fibre is $\Delta_s = \sum a_i D_{i, s}$.

**Definition 13.4.3 (reflexive powers in a family).** Let $f \colon X \to S$, $\Delta$ and $U$ be as in Definition 13.4.2, let $j \colon U \to X$ be the inclusion, and let $m$ be an integer such that $m\Delta$ has integer coefficients. The morphism $f|_U$ is flat with Gorenstein fibres, so its relative dualizing sheaf $\omega_{U/S}$ is invertible. Set
$$\omega^{[m]}_{X/S}(m\Delta) = j_* \big( \omega_{U/S}^{\otimes m}(m \Delta|_U) \big).$$
The relative canonical class $K_{X/S} + \Delta$ is *$\mathbb{Q}$-Cartier* if $\omega^{[m]}_{X/S}(m\Delta)$ is invertible for some $m > 0$ with $m\Delta$ integral.

**Lemma 13.4.4 (the reflexive powers do not depend on $U$).** Let $f \colon X \to S$ be flat of finite type with $S_2$ fibres of pure dimension $n$, and let $Z \subseteq X$ be closed with $\operatorname{codim}(Z_s, X_s) \geq 2$ for every $s \in S$. Let $j \colon X \setminus Z \to X$ be the inclusion.

1. For every invertible sheaf $L$ on $X$ the map $L \to j_* j^* L$ is an isomorphism.
2. The sheaf $\omega^{[m]}_{X/S}(m\Delta)$ of Definition 13.4.3 does not depend on the choice of $U$.

Lean: not yet in Lean.

**Definition 13.4.5 (locally stable and stable families).** Let $S$ be a reduced scheme. A *locally stable family* $f \colon (X, \Delta) \to S$ is a flat morphism of finite type with demi-normal fibres of pure dimension $n$, together with a relative Mumford $\mathbb{Q}$-divisor $\Delta$, such that $K_{X/S} + \Delta$ is $\mathbb{Q}$-Cartier and every fibre $(X_s, \Delta_s)$ is slc. It is a *stable family* if in addition $f$ is proper and $K_{X/S} + \Delta$ is $f$-ample. Then every fibre is a stable pair in the sense of Definition 13.4.1.

**Theorem 13.4.6 (local stability over a smooth curve; Kollár; cited).** Let $S$ be a smooth curve, $f \colon X \to S$ flat of finite type with demi-normal fibres, and $\Delta$ an effective $\mathbb{Q}$-divisor on $X$ that contains no irreducible component of a fibre, with $K_X + \Delta$ $\mathbb{Q}$-Cartier. Then $f \colon (X, \Delta) \to S$ is locally stable if and only if the pair $(X, X_s + \Delta)$ is slc for every closed point $s \in S$. This is in Kol23, in the chapter on locally stable families; for $X$ normal it follows from inversion of adjunction (Theorem 4.5.26).

Lean: not yet in Lean.

**Proposition 13.4.7 (the fibres of a $\mathbb{Q}$-Gorenstein family).** Let $f \colon X \to S$ be flat and projective with $S$ connected and with demi-normal fibres of pure dimension $n$. Let $\Delta$ be a relative Mumford $\mathbb{Q}$-divisor and $m > 0$ an integer such that $m\Delta$ is integral and $L = \omega^{[m]}_{X/S}(m\Delta)$ is invertible.

1. For every $s \in S$ the restriction $L|_{X_s}$ is isomorphic to $\omega^{[m]}_{X_s}(m\Delta_s)$. In particular $m(K_{X_s} + \Delta_s)$ is Cartier.
2. The intersection number $((K_{X_s} + \Delta_s)^n)$ does not depend on $s$.

Lean: not yet in Lean.

### Proof in words

A reflexive power is a pushforward from an open set whose complement is small in every fibre. Because the fibres are $S_2$ and the morphism is flat, the total space has depth at least $2$ along that complement, so sections extend and the pushforward does not depend on the open set. On the open set the relative dualizing sheaf commutes with base change, because the fibres are Gorenstein there. If the reflexive power is invertible on all of $X$, its restriction to a fibre is invertible, hence $S_2$, so it equals the reflexive power of the fibre. The volume is then the leading coefficient of the Euler characteristic of the powers of a flat line bundle, and Euler characteristics are locally constant in flat families.

### Examples

**Example 13.4.8 (the $\mathbb{Q}$-Gorenstein smoothing of $\frac14(1,1)$).** The singularity $\frac14(1,1)$ is $\mathbb{A}^2/\mu_4$ with $\zeta \cdot (x, y) = (\zeta x, \zeta y)$. The subgroup $\mu_2$ gives the $A_1$ singularity $\mathbb{A}^2/\mu_2 = \{uv = w^2\}$ with $u = x^2$, $v = y^2$, $w = xy$. A generator $i$ of $\mu_4$ maps $(u, v, w)$ to $(-u, -v, -w)$, so $\frac14(1,1) = \{uv = w^2\}/\mu_2$, with $\mu_2$ acting by $-1$ on all three coordinates. Let $\mu_2$ act on $\mathbb{A}^3 \times \mathbb{A}^1$ by $-1$ on $u, v, w$ and trivially on $t$, and set
$$\mathcal{X} = \{uv = w^2 + t\}/\mu_2 \longrightarrow \mathbb{A}^1_t.$$
The equation is invariant, so $t$ is a function on $\mathcal{X}$. The hypersurface $\{uv = w^2 + t\} \subseteq \mathbb{A}^4$ is the graph of $t = uv - w^2$, so it is isomorphic to $\mathbb{A}^3_{u,v,w}$, and $\mathcal{X} \cong \mathbb{A}^3/\mu_2 = \frac12(1,1,1)$, the singularity of Example 4.2.32. For $t \neq 0$ the fibre $\{uv = w^2 + t\}$ does not contain the origin, so $\mu_2$ acts freely on it and $\mathcal{X}_t$ is smooth. The fibre over $0$ is $\frac14(1,1)$. The total space is $\mathbb{Q}$-Gorenstein of index $2$: the form $(du \wedge dv \wedge dw)^{\otimes 2}$ is invariant and generates $\omega^{[2]}_{\mathcal{X}}$, while $du \wedge dv \wedge dw$ is anti-invariant. Since $\omega_{\mathbb{A}^1}$ is trivial, $\omega^{[2]}_{\mathcal{X}/\mathbb{A}^1}$ is invertible. The quotient $\frac12(1,1,1)$ is klt by Theorem 4.2.30, and the fibre $\mathcal{X}_0$ is a Cartier divisor with klt singularities, so $(\mathcal{X}, \mathcal{X}_0)$ is plt by inversion of adjunction (Theorem 4.5.26). By Theorem 13.4.6 the family is locally stable.

**Example 13.4.9 (a degeneration of $\mathbb{P}^2$ to $\mathbb{P}(1,1,4)$).** Let $\mathbb{P} = \mathbb{P}(1,1,1,2)$ with coordinates $x, y, w$ of degree $1$ and $\sigma$ of degree $2$, and let
$$\mathcal{X} = \{xy = w^2 + t\sigma\} \subseteq \mathbb{P} \times \mathbb{A}^1_t.$$
For $t \neq 0$ the equation gives $\sigma = (xy - w^2)/t$, so the projection to $(x : y : w)$ is an isomorphism $\mathcal{X}_t \cong \mathbb{P}^2$, and $\mathcal{O}_{\mathbb{P}}(1)$ restricts to $\mathcal{O}_{\mathbb{P}^2}(1)$. For $t = 0$ the map $\mathbb{P}(1,1,4) \to \mathcal{X}_0$, $(a : b : c) \mapsto (a^2 : b^2 : ab : c)$, is an isomorphism onto the quadric cone $\{xy = w^2\}$, and $\mathcal{O}_{\mathbb{P}}(1)$ pulls back to $\mathcal{O}_{\mathbb{P}(1,1,4)}(2)$. In the chart $\sigma = 1$, which is $\mathbb{A}^3/\mu_2$ with weights $(1,1,1)$, the family is the family of Example 13.4.8, so the vertex $(0 : 0 : 0 : 1)$ of $\mathcal{X}_0$ is a point $\frac14(1,1)$ and the total space has one point $\frac12(1,1,1)$. In the chart $x = 1$ of $\mathbb{P}$ the equation $y = w^2 + t\sigma$ is smooth. So $\mathcal{X} \to \mathbb{A}^1$ is locally stable, with $\omega^{[2]}_{\mathcal{X}/\mathbb{A}^1}$ invertible. On the fibres, $K_{\mathbb{P}^2} = \mathcal{O}(-3)$ and $K_{\mathbb{P}(1,1,4)} = \mathcal{O}(-6)$, and both are the restriction of $\mathcal{O}_{\mathbb{P}}(-3)$. The self-intersections agree, as Proposition 13.4.7 requires:
$$K_{\mathbb{P}^2}^2 = 9, \qquad K_{\mathbb{P}(1,1,4)}^2 = 36 \cdot (\mathcal{O}(1)^2) = 36 \cdot \tfrac14 = 9.$$
Here $(\mathcal{O}(1)^2) = \frac14$ on $\mathbb{P}(1,1,4)$ because $\mathcal{O}(4)$ embeds it as a surface of degree $4$. The family is not stable, since $-K$ is ample. It returns in Chapter 6 with a boundary that makes $K + \Delta$ ample.

**Example 13.4.10 (a flat degeneration that is not $\mathbb{Q}$-Gorenstein).** In $\mathbb{P}^5 \times \mathbb{A}^1_t$ with coordinates $z_0, \dots, z_5$, let $\mathcal{Y}$ be defined by the $2 \times 2$ minors of
$$M_t = \begin{pmatrix} z_0 & z_1 & z_2 & z_3 \\ z_1 & z_2 + t z_5 & z_3 & z_4 \end{pmatrix}.$$
For $t \neq 0$ put $x_0 = z_0$, $x_1 = z_1$, $x_2 = z_2 + t z_5$, $y_0 = z_2$, $y_1 = z_3$, $y_2 = z_4$, an invertible linear change of coordinates. The matrix has columns $(x_0, x_1), (x_1, x_2), (y_0, y_1), (y_1, y_2)$, so $\mathcal{Y}_t$ is the rational normal scroll $S(2,2)$, that is $\mathbb{P}^1 \times \mathbb{P}^1$ embedded by $\mathcal{O}(1, 2)$. For $t = 0$ the minors do not involve $z_5$ and define the rational normal quartic curve in $\{z_5 = 0\}$, so $\mathcal{Y}_0$ is the cone over it with vertex $(0 : \dots : 0 : 1)$, which is $\mathbb{P}(1,1,4)$ embedded by $\mathcal{O}(4)$. Both fibres have the Hilbert polynomial
$$\chi(\mathcal{O}_{\mathbb{P}^1 \times \mathbb{P}^1}(n, 2n)) = (n + 1)(2n + 1) = \sum_{k = 0}^{n} (4(n - k) + 1) = h^0(\mathcal{O}_{\mathbb{P}(1,1,4)}(4n)),$$
where the sum counts the monomials $a^i b^j c^k$ with $i + j + 4k = 4n$. The flat closure of $\mathcal{Y}|_{t \neq 0}$ (Proposition P3.13.5) has a fibre over $0$ that is contained in $\mathcal{Y}_0$ and has the same Hilbert polynomial (Theorem P3.13.16), so it equals $\mathcal{Y}_0$ and $\mathcal{Y} \to \mathbb{A}^1$ is flat. All fibres are normal klt surfaces with $-K$ ample. But $K_{\mathbb{P}^1 \times \mathbb{P}^1}^2 = 8$ and $K_{\mathbb{P}(1,1,4)}^2 = 9$, so by Proposition 13.4.7 the relative canonical class $K_{\mathcal{Y}/\mathbb{A}^1}$ is not $\mathbb{Q}$-Cartier. Section 2 locates the failure in the second reflexive power.

### Proof

*Proof of Lemma 13.4.4.* Part 1. Let $x \in Z$ and $s = f(x)$. The local homomorphism $\mathcal{O}_{S,s} \to \mathcal{O}_{X,x}$ is flat, so
$$\operatorname{depth} \mathcal{O}_{X,x} = \operatorname{depth} \mathcal{O}_{S,s} + \operatorname{depth} \mathcal{O}_{X_s, x} \geq \operatorname{depth} \mathcal{O}_{X_s, x}.$$
The point $x$ lies in $Z_s$, which has codimension at least $2$ in $X_s$, so $\dim \mathcal{O}_{X_s, x} \geq 2$, and the $S_2$ condition gives $\operatorname{depth} \mathcal{O}_{X_s,x} \geq 2$. Hence $\operatorname{depth} \mathcal{O}_{X,x} \geq 2$ at every point of $Z$. The question is local, so assume that $X = \operatorname{Spec} A$ is affine, $L = \mathcal{O}_X$ and $Z = V(I)$. Then $\operatorname{depth}_I A \geq 2$, and Proposition P1.11.4 together with the description $H^0(X \setminus Z, \mathcal{O}_X) = \varinjlim_r \operatorname{Hom}_A(I^r, A)$ (each $I^r$ has the same radical and the same depth condition) shows that every section of $\mathcal{O}_X$ over $X \setminus Z$ extends uniquely to $X$. So $\mathcal{O}_X \to j_* j^* \mathcal{O}_X$ is an isomorphism.

Part 2. Let $U$ and $U'$ be two open sets as in Definition 13.4.2. Then $V = U \cap U'$ again has complement of codimension at least $2$ in every fibre, and the sheaves $\omega_{U/S}^{\otimes m}(m\Delta|_U)$ and $\omega_{U'/S}^{\otimes m}(m\Delta|_{U'})$ restrict to the same invertible sheaf on $V$, because relative dualizing sheaves and Cartier divisors are compatible with restriction to open sets. Apply part 1 to the flat morphism $U \to S$ and the closed set $U \setminus V$: the invertible sheaf $M = \omega_{U/S}^{\otimes m}(m\Delta|_U)$ is the pushforward of $M|_V$. Hence $j_{U*} M = j_{V*}(M|_V)$, and the same holds for $U'$. $\square$

*Proof of Proposition 13.4.7.* Part 1. Fix $s \in S$ and let $U$ be as in Definition 13.4.2. The morphism $U \to S$ is flat with Gorenstein fibres, so its relative dualizing sheaf is invertible and commutes with base change: $\omega_{U/S}|_{U_s} \cong \omega_{U_s}$ (Con00). Each $D_i \cap U$ is a relative Cartier divisor, so $\mathcal{O}_U(D_i)|_{U_s} \cong \mathcal{O}_{U_s}(D_{i,s})$. Hence
$$L|_{U_s} \cong \omega_{U_s}^{\otimes m}(m\Delta_s|_{U_s}).$$
The sheaf $L|_{X_s}$ is invertible and $X_s$ is $S_2$, so part 1 of Lemma 13.4.4, applied with $S$ a point, gives $L|_{X_s} = j_{s*}(L|_{U_s}) = \omega^{[m]}_{X_s}(m\Delta_s)$. This sheaf is invertible, so $m(K_{X_s} + \Delta_s)$ is Cartier.

Part 2. Put $L_s = L|_{X_s}$. For every integer $r$ the sheaf $L^{\otimes r}$ is invertible on $X$, hence flat over $S$. By Theorem P4.5.13 the function $s \mapsto \chi(X_s, L_s^{\otimes r})$ is locally constant, hence constant because $S$ is connected. By Theorem P7.1.17,
$$\chi(X_s, L_s^{\otimes r}) = \frac{(L_s^n)}{n!} r^n + O(r^{n-1}),$$
so $(L_s^n)$ is independent of $s$. By part 1, $(L_s^n) = m^n ((K_{X_s} + \Delta_s)^n)$. $\square$

The statements of Examples 13.4.8 to 13.4.10 are proved where they are made.

### Exercises

1. (A) Show that the $A_1$ singularity $\{uv = w^2\}$ is a hypersurface, hence Gorenstein, and that $\frac14(1,1)$ is not Gorenstein: check that the generator $dx \wedge dy$ of $\omega_{\mathbb{A}^2}$ is multiplied by $\zeta^2$ under $\mu_4$, so that $\omega^{[m]}$ is invertible exactly when $m$ is even.
2. (A) In Example 13.4.9 compute $h^0(\mathcal{X}_t, \mathcal{O}_{\mathbb{P}}(2)|_{\mathcal{X}_t})$ for $t \neq 0$ and for $t = 0$ and check that both equal $6$.
3. (B) Let $C_t = \{y^2 = x^3 + t\} \subseteq \mathbb{A}^2$ over $\mathbb{A}^1_t$, with $\Delta = 0$. Show that the fibres over $t \neq 0$ are smooth and that the fibre over $0$ is not demi-normal, and explain why the family is not locally stable.
4. (B) Let $f \colon X \to S$ be a smooth projective morphism with connected base. Show that $K_{X/S}$ is Cartier, that $\omega_{X/S}|_{X_s} = \omega_{X_s}$, and deduce from Proposition 13.4.7 that $K_{X_s}^n$ is constant.
5. (B) Let $X = \{xy = t\} \subseteq \mathbb{A}^2 \times \mathbb{A}^1_t$ and $D = \{x = y\} \cap X$. Show that $D$ is a Cartier divisor on $X$ that is flat over $\mathbb{A}^1$, but that $D$ is not a relative Mumford divisor: its fibre over $0$ is supported at the node of $X_0$, a generic point of the singular locus of the fibre.
6. (C) Show that $\mathbb{P}(1,1,4)$ has a second smoothing, the family of Example 13.4.10, and that the two smoothings have different general fibres $\mathbb{P}^2$ and $\mathbb{P}^1 \times \mathbb{P}^1$. Explain with Proposition 13.4.7 why only the first one can be $\mathbb{Q}$-Gorenstein.

### Lean

None of the statements of this section is in Lean. Mathlib has no relative dualizing sheaves and no slc pairs.

### Notes and history

Kollár and Shepherd-Barron introduced stable surfaces and their $\mathbb{Q}$-Gorenstein families in KSB88, where the smoothings of the singularities $\frac{1}{dn^2}(1, dna - 1)$, the T-singularities, first appear; $\frac14(1,1)$ is the case $d = 1$, $n = 2$, $a = 1$. The term relative Mumford divisor and the treatment of families over arbitrary bases are from Kollár's book Kol23. Kovács gives an introduction in Kov09. The degenerations of $\mathbb{P}^2$ and $\mathbb{P}^1 \times \mathbb{P}^1$ to $\mathbb{P}(1,1,4)$ are standard examples for the role of the $\mathbb{Q}$-Gorenstein condition; they appear in the discussion of Kollár's condition in Kol23 and in the theory of the singularities in Kol13.
