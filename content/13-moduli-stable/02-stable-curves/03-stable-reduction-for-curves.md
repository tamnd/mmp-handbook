---
title: Stable reduction for curves
nodes: []
sources: [DM69, KKMS73, Liu02, KM98, Kol23]
reads_with: [Liu02:10, KM98:3, Kol23:2]
requires: [2.1, 4.3, 8.6, 9.5, 13.1, P3.13, P5.7]
level: research
kind: theorem
status: drafted
drafted_by: writer@claude-opus-5-5
reviewed_by: []
---
## Stable reduction for curves

### Statement

In this section $k$ is an algebraically closed field of characteristic $0$, $T$ is a smooth curve over $k$ with a closed point $0$ and a local parameter $t$ at $0$, and $T^* = T \setminus \{0\}$. Statements about $T$ are local at $0$: $T$ may be shrunk around $0$. A finite base change means a finite morphism $T' \to T$ from a smooth curve, totally ramified over $0$, given near $0$ by $t = s^e$. For a family $X \to T$, $X_0$ is the fibre over $0$ and $X^* = X \times_T T^*$.

**Theorem 13.2.21 (stable reduction for curves; Deligne and Mumford).** Let $f^* \colon X^* \to T^*$ be a smooth projective morphism whose fibres are connected curves of genus $g \geq 2$. There are a finite base change $T' \to T$ and a stable curve $X' \to T'$ in the sense of Definition 13.2.11 whose restriction to $T'^* = T' \setminus \{0'\}$ is isomorphic to $X^* \times_{T^*} T'^*$.

Lean: not yet in Lean.

**Theorem 13.2.22 (uniqueness of the stable limit).** Let $C \to T$ and $C' \to T$ be stable curves of genus $g \geq 2$ and $\varphi^* \colon C^* \to C'^*$ an isomorphism over $T^*$. Then $\varphi^*$ extends uniquely to an isomorphism $C \to C'$ over $T$.

Lean: not yet in Lean.

The two theorems together are the valuative criterion of properness for $\overline{\mathcal{M}}_g$ over $k$, in the form used for stacks: a family over the punctured germ extends after a finite base change, and the extension is unique. The fibre $X'_0$ of Theorem 13.2.21 is the *stable limit* of the family; by Theorem 13.2.22 it depends only on $X^*$ and not on the choices in the construction.

**Lemma 13.2.23 (numerics on a reduced nodal fibre).** Let $X$ be a regular surface and $f \colon X \to T$ a projective morphism whose general fibre is a smooth connected curve of genus $g$ and whose fibre $X_0$ is a reduced nodal curve. For an irreducible component $E$ of $X_0$, let $g_E$ be the genus of its normalization, $n_E$ the number of points of the normalization over nodes of $X_0$, and $m_E$ the number of points of $E \cap \overline{X_0 \setminus E}$. Then
$$E^2 = - m_E, \qquad K_X \cdot E = 2 g_E - 2 + n_E.$$

Lean: not yet in Lean.

**Proposition 13.2.24 (the relative canonical model of a nodal family).** Let $f \colon X \to T$ be as in Lemma 13.2.23 with $g \geq 2$.

1. If a component $E$ of $X_0$ is a smooth rational curve with $m_E = 1$, then $E$ is a $(-1)$-curve, its contraction $X \to X_1$ is a regular surface over $T$, and the fibre of $X_1$ over $0$ is a reduced nodal curve. After finitely many such contractions one reaches $X_1$ with $K_{X_1}$ nef over $T$, which is to say that $X_{1, 0}$ is a semistable curve.
2. Suppose that $K_X$ is nef over $T$. Then $K_X$ is semiample over $T$, and the morphism $\varphi \colon X \to X^c = \operatorname{Proj}_T \bigoplus_{m \geq 0} f_* \mathcal{O}_X(m K_X)$ is the log canonical model of $(X, 0)$ over $T$. It contracts exactly the components $E$ of $X_0$ with $K_X \cdot E = 0$, which are smooth rational curves with $m_E = 2$ and form disjoint chains. The morphism $X^c \to T$ is a stable curve, the image of each maximal chain is a node of $X^c_0$, and $X^c$ is regular outside the images of the chains.

Lean: not yet in Lean.

At the image of a chain of $k$ curves the surface $X^c$ has a rational double point with local equation $xy = t^{k+1}$, as in Example 13.2.19 (Liu02, Chapter 10, cited). Only the nodal fibre is used below.

### Proof in words

Semistable reduction gives, after a finite base change, a regular model whose special fibre is a reduced curve with normal crossings. On such a model the intersection numbers of the fibre components are read off from the dual graph: the fibre is numerically trivial, so each component has self-intersection minus the number of points where it meets the rest, and adjunction gives the degree of $K$. A component on which $K$ is negative is a rational tail, a $(-1)$-curve, and is contracted by Castelnuovo's criterion. When $K$ is nef over the base the relative canonical model contracts exactly the components on which $K$ is zero, the rational bridges, and the fibre of the canonical model is a stable curve because $K$ of the total space restricts to the dualizing sheaf of the fibre. The genus of the fibre does not change in a flat family, and this forces the image of each chain of bridges to be a node. Uniqueness holds because the total space of a stable family has canonical singularities with relatively ample $K$, so it is the relative canonical model of any resolution, and two stable families with the same general fibre have a common resolution.

### Examples

**Example 13.2.25 (two branch points that collide).** Let $g(x)$ be a polynomial of degree $4$ with distinct roots and $g(0) \neq 0$, and let $X \to T = \mathbb{A}^1_t$ be the family of curves of genus $2$ given by
$$y^2 = (x^2 - t) g(x),$$
the double covers of $\mathbb{P}^1$ branched at $\pm \sqrt t$ and at the roots of $g$. Near the special fibre the total space is regular: at a point with $y = 0$ and $x = 0$ the partial derivative of $y^2 - (x^2 - t) g(x)$ in $t$ is $g(0) \neq 0$, and at a point with $y = 0$, $g(x) = 0$ the partial derivative in $x$ is $-x^2 g'(x) \neq 0$; the points over $x = \infty$ are handled in the same way in the coordinate $1/x$. The fibre $X_0 = \{y^2 = x^2 g(x)\}$ is irreducible with one singular point at the origin, where $y^2 = x^2 g(0)(1 + \dots)$ is a node. Its normalization is $w^2 = g(x)$ with $w = y/x$, a curve of genus $1$. So $X_0$ is a stable curve of type 2 of Example 13.2.8, $X \to T$ is already a stable curve, and no base change is needed. Near the node the total space has the equation $y^2 - g(0) x^2 \cdot (\text{unit}) = - g(0) t \cdot (\text{unit})$, which is of the form $x' y' = t$, as in Theorem 13.2.15.

**Example 13.2.26 (three branch points that collide).** Let $X \to T$ be the family of curves of genus $2$ given by
$$y^2 = (x^3 - t)(x^3 - 1).$$
The fibre $X_0 = \{y^2 = x^3 (x^3 - 1)\}$ has a cusp at the origin, so it is not stable, and it stays a cusp after any base change.

*Base change.* Put $t = s^6$. Consider the family $X' = \{y^2 = (x^3 - s^6)(x^3 - 1)\}$ over the $s$-line and give $(x, y, s)$ the weights $(2, 3, 1)$. The part of lowest weighted degree, which is $6$, of $y^2 - (x^3 - s^6)(x^3 - 1) = y^2 + x^3 - s^6 - x^6 + x^3 s^6$ is $y^2 + x^3 - s^6$.

*The weighted blow-up.* Let $Y$ be the strict transform of $X'$ in the weighted blow-up of $\mathbb{A}^3_{x, y, s}$ with weights $(2, 3, 1)$ at the origin. The exceptional divisor of the blow-up is the weighted projective plane $\mathbb{P}(2, 3, 1)$, and $Y$ meets it in the curve $E_2 = \{y^2 + x^3 = s^6\} \subseteq \mathbb{P}(2, 3, 1)$. In the chart of the blow-up where $x = s^2 u$ and $y = s^3 v$, which is an affine space $\mathbb{A}^3_{u, v, s}$, the strict transform is
$$v^2 = (u^3 - 1)(s^6 u^3 - 1),$$
and its fibre over $s = 0$ is the affine curve $v^2 = 1 - u^3$. The gradient of $v^2 - (u^3 - 1)(s^6 u^3 - 1)$ at a point with $s = 0$ is $(3u^2, 2v, 0)$ in $(u, v, s)$, which vanishes only at $u = v = 0$, a point not on the surface. So $Y$ is regular along $E_2$ in this chart and $s$ vanishes to order $1$ on $E_2$. The only point of $E_2$ outside the chart is the point with $s = 0$, $y^2 = -x^3$; Exercise 3 shows that $Y$ is regular there and that $Y_0$ has a node there.

*The limit.* So $Y_0 = E_1 + E_2$, where $E_1$ is the strict transform of the cuspidal curve $X_0$. The curve $E_1$ is the normalization of $X_0$: with $y = x w$ it is $w^2 = x^4 - x = x(x^3 - 1)$, a smooth curve of genus $1$. The curve $E_2$ is the smooth curve $v^2 = 1 - u^3$ of genus $1$, completed by one point at infinity. They meet in one point. So the stable limit is $E_1 \cup E_2$, two elliptic curves meeting in a point, which is type 4 of Example 13.2.8 and a point of $\Delta_1$. Both curves have an automorphism of order $3$ with a fixed point, $(x, w) \mapsto (\zeta x, \zeta^2 w)$ and $(u, v) \mapsto (\zeta u, v)$, so both have $j = 0$. This is the stable limit of every family in which three branch points of a genus $2$ curve come together along $x^3 = t$ and the other three stay at the cube roots of $1$.

**Example 13.2.27 (plane quartics that degenerate to a double conic).** Let $Q = \{F = 0\} \subseteq \mathbb{P}^2$ be a smooth conic and $G$ a quartic form such that $\{G = 0\}$ meets $Q$ transversally in $8$ points. Let $X = \{F^2 + t G = 0\} \subseteq \mathbb{P}^2 \times T$. For $t \neq 0$ near $0$ the fibre is a smooth plane quartic, a curve of genus $3$ that is not hyperelliptic, and $X_0 = 2Q$ is not reduced.

*Base change and normalization.* Put $t = -s^2$, so that $X' = \{F^2 = s^2 G\}$. Let $\widetilde X \subseteq \mathbb{V}(\mathcal{O}_{\mathbb{P}^2}(2)) \times T'$ be the surface given by the two equations
$$w^2 = G, \qquad s w = F,$$
where $w$ is the fibre coordinate of the total space of $\mathcal{O}(2)$. For $s \neq 0$ the second equation gives $w = F/s$, and the first becomes $F^2 = s^2 G$; so $\widetilde X \to X'$ is an isomorphism over $s \neq 0$, and it is finite. The fibre $\widetilde X_0$ is $\{F = 0, w^2 = G\}$, the double cover of $Q \cong \mathbb{P}^1$ branched at the $8$ points of $Q \cap \{G = 0\}$.

*Smoothness.* In local coordinates $(a, b)$ on $\mathbb{P}^2$, the Jacobian matrix of $(w^2 - G, \, s w - F)$ with respect to $(a, b, s, w)$ is
$$\begin{pmatrix} -G_a & -G_b & 0 & 2w \\ -F_a & -F_b & w & s \end{pmatrix}.$$
At a point of $\widetilde X_0$ with $w \neq 0$ the minor in the columns $s, w$ is $-2 w^2 \neq 0$. At a point with $w = 0$ one has $F = G = 0$, and the first two columns have rank $2$ because $Q$ and $\{G = 0\}$ meet transversally. So $\widetilde X$ is smooth along $\widetilde X_0$, it is the normalization of $X'$, and $\widetilde X_0$ is a smooth hyperelliptic curve of genus $3$ by the Hurwitz formula, Theorem P5.2.2.

*The limit.* The family $\widetilde X \to T'$ is smooth near $0$, so it is a stable curve, and by Theorem 13.2.22 the stable limit of the quartics $F^2 + t G$ is the hyperelliptic curve $w^2 = G|_Q$. The canonical map of the limit is the double cover of the conic $Q$, which is the limit of the canonical embeddings of the quartics counted with multiplicity: this is why the limit in the space of plane curves is $2Q$. Every hyperelliptic curve of genus $3$ is a double cover of a conic branched at $8$ points, so every point of the hyperelliptic locus of $M_3$ arises.

### Proof

*Proof of Lemma 13.2.23.* Near $X_0$ the divisor $X_0 = \operatorname{div}(t)$ is principal, so $X_0 \cdot E = 0$. At a point $p \in E \cap \overline{X_0 \setminus E}$ the fibre has a node with one branch in $E$ and one in another component $F$. Since $X$ is regular of dimension $2$ and $X_0$ has embedding dimension $2$ at $p$, the two branches are smooth curves with distinct tangents, and the local intersection number of $E$ with $X_0 - E$ at $p$ is $1$. So $E \cdot (X_0 - E) = m_E$ and $E^2 = E \cdot X_0 - E \cdot (X_0 - E) = - m_E$. Since $X$ is regular, $X_0$ is a Cartier divisor on a Gorenstein scheme and $\omega_{X_0} \cong \omega_X(X_0)|_{X_0} \cong \omega_X|_{X_0}$, using $\mathcal{O}_X(X_0) \cong \mathcal{O}_X$ near $X_0$. So $K_X \cdot E = \deg \omega_{X_0}|_E = 2 g_E - 2 + n_E$ by Proposition 13.2.4. $\square$

*Proof of Proposition 13.2.24.* For part 1, a smooth rational $E$ with $m_E = 1$ has no node of its own, so $n_E = 1$, and Lemma 13.2.23 gives $E^2 = -1$ and $K_X \cdot E = -1$. By Castelnuovo's criterion for regular surfaces (Theorem P5.7.4, whose proof only uses a neighbourhood of $E$; for the relative statement see Liu02, Chapter 9, cited), $E$ contracts to a regular point of a surface $X_1$ over $T$. Near the image point, $X_{1, 0}$ is the image of the unique component $F$ that meets $E$, with its branch through $E \cap F$; this branch maps isomorphically, and the fibre stays reduced and nodal. The number of components drops by one, so after finitely many steps no component with $g_E = 0$, $m_E = 1$ is left. Then $2 g_E - 2 + n_E \geq 0$ for every component: the only case with a negative value is $g_E = 0$, $n_E \leq 1$, and $n_E = 0$ would mean that $X_0 = E \cong \mathbb{P}^1$, contradicting $g \geq 2$. So $K_{X_1}$ is nef over $T$ by Lemma 13.2.23.

For part 2, $X$ is regular, so $(X, 0)$ is klt, and $K_X$ is big over $T$ since it is ample on the general fibre. By the relative base point free theorem (KM98, Theorem 3.3, the relative form of Theorem 7.2.1, cited) applied to $D = K_X$ and $a = 2$, $K_X$ is semiample over $T$. By Theorem 9.5.3 the sheaf of algebras $\bigoplus_m f_* \mathcal{O}_X(m K_X)$ is finitely generated, and $\varphi$ is the morphism defined by $|b K_X|$ over $T$ for $b$ large and divisible. It is birational and contracts exactly the curves $\Gamma$ in fibres with $K_X \cdot \Gamma = 0$; since the other fibres are smooth of genus $g \geq 2$, these are components of $X_0$. A component with $2 g_E - 2 + n_E = 0$ has $g_E = 0$ and $n_E = 2$, or $g_E = 1$ and $n_E = 0$. The second case and the case of a rational $E$ with a node of its own both force $E = X_0$ by connectedness, which is excluded since $p_a(X_0) = g \geq 2$ by Theorem P3.13.16. So the contracted components are smooth rational curves with $m_E = 2$. If they formed a cycle, the cycle would be a connected component of $X_0$, hence all of $X_0$ by Theorem P4.6.7, and $\deg \omega_{X_0} = 0 \neq 2g - 2$. So they form disjoint chains $E_1 + \dots + E_k$, where $E_1$ meets a non-contracted component $A$, $E_k$ meets a non-contracted component $B$, and possibly $A = B$.

Now $K_X = \varphi^* K_{X^c}$ and $K_{X^c}$ is ample over $T$. The surface $X^c$ is normal of dimension $2$, hence Cohen-Macaulay, and $X^c_0 = \operatorname{div}(t)$ is a Cartier divisor with $\varphi^* X^c_0 = X_0$. So $X^c_0$ is Cohen-Macaulay, and it is generically reduced because $X_0$ is; hence it is reduced. It is connected by Theorem P4.6.7, and $X^c \to T$ is flat by Theorem P3.13.4. Away from the images $P$ of the chains, $\varphi$ is an isomorphism, so $X^c$ is regular there and $X^c_0$ is nodal. At the image $P$ of a chain, the branches of $X^c_0$ correspond to the points of the normalization of $X^c_0$ over $P$, which are the two points of $A^\nu \sqcup B^\nu$ over $A \cap E_1$ and $B \cap E_k$. So $X^c_0$ has two branches at $P$ and its $\delta$-invariant satisfies $\delta_P \geq 1$.

Compare the Euler characteristics. The normalization of $X^c_0$ is the disjoint union of the normalizations of the non-contracted components of $X_0$. The chain contributes $k$ components with $\chi(\mathcal{O}) = 1$ and $k + 1$ nodes to $X_0$, and $\delta_P$ to $X^c_0$. The exact sequence of the proof of Proposition 13.2.3, with $\delta$-invariants in place of nodes, gives
$$\chi(\mathcal{O}_{X^c_0}) - \chi(\mathcal{O}_{X_0}) = \sum_P \big( -k_P + (k_P + 1) - \delta_P \big) = \sum_P (1 - \delta_P).$$
Both fibres have $\chi(\mathcal{O}) = 1 - g$ by Theorem P3.13.16, so $\delta_P = 1$ for every $P$. A curve germ with two branches and $\delta = 1$ is a node: its normalization is $k[[u]] \times k[[v]]$, its local ring is contained in the subring $\{(a, b) : a(0) = b(0)\} \cong k[[u, v]]/(uv)$ of codimension $1$, and $\delta_P = 1$ forces equality. So $X^c_0$ is nodal.

Finally $X^c$ is Gorenstein, so $\omega_{X^c_0} \cong \omega_{X^c}(X^c_0)|_{X^c_0} \cong \omega_{X^c}|_{X^c_0}$, which is ample. By Proposition 13.2.5, $X^c_0$ is a stable curve of genus $g$, and $X^c \to T$ is a stable curve. Here $X^c$ is Gorenstein because it is normal with $K_{X^c}$ Cartier: $K_X$ is Cartier and $\varphi^* K_{X^c} = K_X$, and $X^c$ has rational singularities, being the contraction of chains of $(-2)$-curves (Theorem P8.11.10), hence is Cohen-Macaulay with $\omega_{X^c} = \mathcal{O}_{X^c}(K_{X^c})$. $\square$

*Proof of Theorem 13.2.21.* Embed $X^*$ in $\mathbb{P}^N \times T^*$ by $\omega_{X^*/T^*}^{\otimes 3}$ and let $X$ be its closure in $\mathbb{P}^N \times T$. Then $X \to T$ is projective and flat by Proposition P3.13.5, with smooth general fibre. By Theorem 8.6.2 there are a finite base change $T' \to T$ and a projective birational morphism $X'' \to X \times_T T'$, an isomorphism over $T'^*$, such that $X'' \to T'$ is semistable: $X''$ is smooth and $X''_0$ is a reduced curve with simple normal crossings. In particular $X''_0$ is a reduced nodal curve and Lemma 13.2.23 applies. Part 1 of Proposition 13.2.24 gives a regular model with $K$ nef over $T'$, and part 2 gives a stable curve $X' \to T'$. All the operations are isomorphisms over $T'^*$. $\square$

*Proof of Theorem 13.2.22.* First, the total space $C$ is normal. It is flat over $T$ with Cohen-Macaulay fibres, so it is Cohen-Macaulay. At the generic point $\xi$ of a component of $C_0$, the local ring $\mathcal{O}_{C, \xi}$ has dimension $1$ and $\mathcal{O}_{C, \xi}/(t)$ is a field because $C_0$ is reduced, so it is a discrete valuation ring; the points of $C^*$ are regular. So $C$ is regular in codimension $1$ and $S_2$, hence normal. By Theorem 13.2.15, at a node of $C_0$ the completed local ring of $C$ is $k[[x, y, t]]/(xy - h(t))$ with $h \neq 0$, since the general fibre is smooth; so $h = (\text{unit}) \cdot t^k$, and after rescaling $x$ the equation is $xy = t^k$. This is smooth for $k = 1$ and an $A_{k - 1}$ singularity for $k \geq 2$, and in both cases canonical: the minimal resolution is a chain of $(-2)$-curves by Example 13.2.19, the canonical class of the resolution has degree $0$ on each of them by adjunction, and since the intersection matrix of the chain is negative definite, the resolution is crepant. So $C$ has canonical singularities, $K_C$ is Cartier with $\mathcal{O}_C(K_C) \cong \omega_{C/T}$ near $C_0$, and $K_C$ is ample over $T$ by Proposition 13.2.5.

Let $Y$ be a resolution of the closure of the graph of $\varphi^*$ in $C \times_T C'$, with projective birational morphisms $p \colon Y \to C$ and $p' \colon Y \to C'$ that are isomorphisms over $T^*$ and agree with $\varphi^*$ there. Since $C$ has canonical singularities, $K_Y = p^* K_C + E$ with $E \geq 0$ exceptional over $C$. For every $m \geq 0$, $p_* \mathcal{O}_Y(m K_Y) = p_* \mathcal{O}_Y(p^*(m K_C) + m E) = \mathcal{O}_C(m K_C)$ by the projection formula and $p_* \mathcal{O}_Y(m E) = \mathcal{O}_C$, which holds because $C$ is normal and $E$ is effective and exceptional. So
$$\bigoplus_m (f \circ p)_* \mathcal{O}_Y(m K_Y) \cong \bigoplus_m f_* \mathcal{O}_C(m K_C),$$
and since $K_C$ is ample over $T$, $C = \operatorname{Proj}_T$ of the right-hand side. The same holds for $C'$. So $C$ and $C'$ are both $\operatorname{Proj}_T$ of the relative canonical ring of $Y$, compatibly with $\varphi^*$ over $T^*$, and $\varphi^*$ extends to an isomorphism. The extension is unique because $C^*$ is dense in $C$ and $C'$ is separated over $T$. $\square$

### Exercises

1. (A) Let $k \geq 2$ and consider the family $y^2 = (x^2 - t^k) g(x)$ with $g$ as in Example 13.2.25. Show that the total space has an $A_{k-1}$ singularity at the node of the special fibre, that the minimal resolution has a semistable but not stable special fibre, and that Proposition 13.2.24 returns the original family.
2. (A) Let $C \to T$ be a smooth family of curves of genus $g \geq 2$ and $X \to C$ the blow-up of a point of $C_0$. Compute $E^2$, $m_E$ and $K_X \cdot E$ for the exceptional curve $E$ and for the strict transform of $C_0$, and check that part 1 of Proposition 13.2.24 recovers $C$.
3. (B) Complete Example 13.2.26. Show that the point $q$ of $E_2$ with $s = 0$ and $y^2 = -x^3$ has trivial stabilizer in $\mathbb{P}(2, 3, 1)$, so that the weighted blow-up is smooth at $q$, and compute in a chart of the weighted blow-up at $q$ that $Y$ is regular at $q$ and that $E_1$ and $E_2$ meet transversally there.
4. (B) Find the stable limit of the family $y^2 = (x^4 - t)(x^2 - 1)$ of curves of genus $2$. Use the base change $t = s^4$ and the substitution $x = s u$, $y = s^2 v$, construct a regular model whose special fibre consists of the curve $v^2 = 1 - u^4$ of genus $1$ and a rational bridge, and show that the stable limit is an irreducible curve with one node whose normalization is the curve $v^2 = 1 - u^4$.
5. (B) In Example 13.2.27, show that the stable limit depends only on the $8$ points of $Q \cap \{G = 0\}$ on $Q \cong \mathbb{P}^1$ up to automorphisms of $\mathbb{P}^1$, Show that the involution $s \mapsto -s$ of $T'$ lifts to $\widetilde X$ by $(w, s) \mapsto (-w, -s)$ and acts on $\widetilde X_0$ as the hyperelliptic involution, and deduce from Theorem 13.2.22 that $X^*$ does not extend to a stable curve over $T$ itself.
6. (C) Consider the family $y^2 = x^5 - t$ of curves of genus $2$. Show that all fibres over $t \neq 0$ are isomorphic, that the base change $t = s^{10}$ and the substitution $x = s^2 u$, $y = s^5 v$ give the constant family $v^2 = u^5 - 1$, and deduce from Theorem 13.2.22 that the stable limit is the smooth curve $v^2 = u^5 - 1$, although $X_0 = \{y^2 = x^5\}$ is singular. Find the automorphism of order $10$ of this curve that is the monodromy of the family.

### Lean

None of these statements is in Lean. The ingredients missing from Mathlib are semistable reduction, the contraction of curves on surfaces and relative canonical models.

### Notes and history

Stable reduction for curves was proved by Deligne and Mumford (DM69, Corollary 2.7) from the semistable reduction of abelian varieties of Grothendieck, which holds in all characteristics; the proof given here, through semistable reduction and the relative canonical model, is the one in characteristic $0$ that generalizes to higher dimension and is the subject of Chapter 3. Artin and Winters gave a proof using only the theory of surfaces. Liu (Liu02, Chapter 10) gives a full treatment for curves over discrete valuation rings, including the minimal regular model and the stable model. Example 13.2.26 is in the book of Harris and Morrison on moduli of curves, where it illustrates the use of admissible covers for hyperelliptic curves.
