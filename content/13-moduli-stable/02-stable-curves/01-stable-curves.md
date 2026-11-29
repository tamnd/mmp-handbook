---
title: Stable curves
nodes: []
sources: [DM69, Kol23, Kov09]
reads_with: [DM69:1, Kol23:1]
requires: [13.1, P4.7, P4.9, P5.1, P5.3]
level: research
kind: theorem
status: drafted
drafted_by: writer@claude-opus-5-5
reviewed_by: []
---
## Stable curves

### Statement

Throughout, $k$ is an algebraically closed field and a curve is a proper scheme of pure dimension $1$ over $k$.

**Definition 13.2.1 (nodal and stable curves).** A *nodal curve* is a connected reduced curve whose singular points are nodes, that is, points $p$ with $\widehat{\mathcal{O}}_{C,p} \cong k[[x, y]]/(xy)$. Its *arithmetic genus* is $p_a(C) = 1 - \chi(\mathcal{O}_C)$. A nodal curve $C$ of arithmetic genus $g \geq 2$ is *stable* (Deligne and Mumford) if every irreducible component of $C$ that is a smooth rational curve meets the other components in at least $3$ points, and *semistable* if every such component meets the other components in at least $2$ points.

**Definition 13.2.2 (the dual graph and the local invariants).** Let $C$ be a nodal curve with irreducible components $C_1, \dots, C_c$ and $\delta$ nodes, and let $\nu \colon C^\nu = \bigsqcup C_i^\nu \to C$ be the normalization. Let $N = \nu^{-1}(\text{nodes})$, a set of $2 \delta$ points, and $N_i = N \cap C_i^\nu$. Put $g_i = g(C_i^\nu)$ and $n_i = |N_i|$. The *dual graph* $\Gamma_C$ has a vertex $v_i$ of weight $g_i$ for each component and an edge for each node, joining the vertices of the components through the two branches; a node of $C_i$ itself gives a loop at $v_i$. The degree of $v_i$ is $n_i$, and $\sum_i n_i = 2 \delta$.

**Proposition 13.2.3 (the genus of a nodal curve).** For a nodal curve $C$,
$$p_a(C) = \sum_{i=1}^{c} g_i + \delta - c + 1 = \sum_{i=1}^{c} g_i + b_1(\Gamma_C),$$
where $b_1(\Gamma_C) = \delta - c + 1$ is the first Betti number of the dual graph. For a line bundle $L$ on $C$, $\chi(C, L) = \deg L + 1 - p_a(C)$, where $\deg L = \sum_i \deg (\nu^* L)|_{C_i^\nu}$.

Lean: not yet in Lean.

**Proposition 13.2.4 (the dualizing sheaf of a nodal curve).** Let $C$ be a nodal curve. Then $\omega_C$ is invertible, $\nu^* \omega_C \cong \omega_{C^\nu}(N)$, and
$$\deg \omega_C|_{C_i} = 2 g_i - 2 + n_i, \qquad \deg \omega_C = 2 p_a(C) - 2.$$

Lean: not yet in Lean.

**Proposition 13.2.5 (stable curves are the stable pairs of dimension one).** Let $C$ be a connected reduced curve with $p_a(C) \geq 2$. The following are equivalent:

1. $C$ is a stable curve;
2. $C$ is nodal and $2 g_i - 2 + n_i > 0$ for every $i$;
3. $(C, 0)$ is a stable pair in the sense of Definition 13.1.12.

Similarly, $C$ is semistable if and only if $C$ is nodal and $\omega_C$ is nef, that is, $2 g_i - 2 + n_i \geq 0$ for every $i$.

Lean: not yet in Lean.

**Proposition 13.2.6 (components and nodes).** A stable curve of genus $g \geq 2$ has at most $2g - 2$ irreducible components and at most $3g - 3$ nodes. It has $3g - 3$ nodes if and only if every component is a smooth rational curve or a rational curve with one node and $n_i = 3$ for every $i$; then it has $2g - 2$ components and its dual graph is trivalent.

Lean: not yet in Lean.

**Proposition 13.2.7 (vector fields on a stable curve).** Let $C$ be a nodal curve and $T_C = \mathcal{H}om(\Omega_C, \mathcal{O}_C)$. Then $T_C \cong \nu_* \big( T_{C^\nu}(-N) \big)$. If $C$ is stable, then $H^0(C, T_C) = 0$.

Lean: not yet in Lean.

The space $H^0(C, T_C)$ is the tangent space at the identity of the automorphism group scheme of $C$, so a stable curve has no infinitesimal automorphisms. Deligne and Mumford prove that the automorphism group of a stable curve is finite (DM69, Section 1, cited), which is the reason that $\overline{\mathcal{M}}_g$ of Section 2 is a Deligne-Mumford stack.

### Proof in words

A nodal curve is glued from its normalization by identifying the two points over each node, so its invariants are those of the normalization corrected by the nodes. Each node lowers $\chi(\mathcal{O})$ by one, which gives the genus formula. The dualizing sheaf is generated at a node by the form $dx / x = -dy / y$, which has a simple pole on each branch with opposite residues; so its pullback to the normalization is $\omega_{C^\nu}(N)$, and its degree on a component counts the genus of the component and the number of branches through nodes. Stability is the positivity of this degree, which is the ampleness of $\omega_C$, and the slc condition is automatic for a nodal curve. The bounds on components and nodes follow from adding up the degrees, each at least $1$. A vector field on a nodal curve is a vector field on each branch that vanishes at the node, and on a stable curve every component carries too many such zeros for a nonzero field.

### Examples

**Example 13.2.8 (the stable curves of genus $2$).** By Proposition 13.2.6 a stable curve of genus $2$ has at most $2$ components and at most $3$ nodes. Using Proposition 13.2.3 and the condition $2 g_i - 2 + n_i > 0$ of Proposition 13.2.5, the possible types are:

1. a smooth curve of genus $2$ ($\delta = 0$);
2. an irreducible curve with one node whose normalization has genus $1$ ($\delta = 1$);
3. an irreducible rational curve with two nodes ($\delta = 2$);
4. two smooth curves of genus $1$ meeting in one point ($\delta = 1$);
5. a smooth curve of genus $1$ meeting a rational curve with one node in one point ($\delta = 2$);
6. two rational curves with one node each, meeting in one point ($\delta = 3$);
7. two smooth rational curves meeting in three points ($\delta = 3$).

For instance with $c = 2$ and $g_1 = g_2 = 0$ the formula gives $\delta = 3$, and the nodes are distributed so that $n_1, n_2 \geq 3$: either all three join the two components, which is type 7, or each component has one node of its own and one node joins them, which is type 6. The dual graphs of types 6 and 7 are the two trivalent graphs with two vertices.

**Example 13.2.9 (curves that are not stable).** Let $E_1$ and $E_2$ be smooth curves of genus $1$ and $R \cong \mathbb{P}^1$.

1. Let $C = E_1 \cup R$ with $R$ meeting $E_1$ in one point. Then $p_a(C) = 1$, and $\deg \omega_C|_R = -1$; the component $R$ is a *rational tail*.
2. Let $C = E_1 \cup R \cup E_2$, where $R$ meets $E_1$ and $E_2$ in one point each and $E_1 \cap E_2 = \emptyset$. Then $p_a(C) = 2$ and $\deg \omega_C|_R = 0$, so $C$ is semistable and not stable. The component $R$ is a *rational bridge*, and contracting it gives the stable curve of type 4 of Example 13.2.8.
3. A curve with a cusp $y^2 = x^3$ is not nodal, so it is not stable, although its dualizing sheaf is invertible and can be ample; it is not even demi-normal, so $(C, 0)$ is not slc.

**Example 13.2.10 (four lines in the plane).** Let $C = L_1 \cup L_2 \cup L_3 \cup L_4 \subseteq \mathbb{P}^2$ be four lines, no three through a point. Then $C$ is a plane quartic with $\delta = 6$ nodes and $c = 4$ components, each a line through three nodes, so $g_i = 0$ and $n_i = 3$. By Proposition 13.2.3, $p_a(C) = 0 + 6 - 4 + 1 = 3$, the genus of a plane quartic. By Proposition 13.2.5 $C$ is stable, with $\deg \omega_C|_{L_i} = 1$; this agrees with $\omega_C \cong \mathcal{O}_C(1)$, which follows from adjunction for the plane curve $C$. The curve has $2g - 2 = 4$ components and $3g - 3 = 6$ nodes, the maximum of Proposition 13.2.6, and its dual graph is the complete graph on four vertices.

### Proof

*Proof of Proposition 13.2.3.* Since $C$ is reduced, $\mathcal{O}_C \to \nu_* \mathcal{O}_{C^\nu}$ is injective. At a node, $\widehat{\mathcal{O}}_{C,p} = k[[x, y]]/(xy) \to k[[x]] \times k[[y]]$ has image the pairs $(f, g)$ with $f(0) = g(0)$, so the cokernel is $k$. This gives the exact sequence
$$0 \to \mathcal{O}_C \to \nu_* \mathcal{O}_{C^\nu} \to \bigoplus_{\text{nodes}} k_p \to 0.$$
Since $\nu$ is finite, $\chi(\nu_* \mathcal{O}_{C^\nu}) = \sum_i (1 - g_i)$, so $\chi(\mathcal{O}_C) = c - \sum_i g_i - \delta$, which is the first formula. For a line bundle $L$, tensoring the sequence with $L$ and using $\nu_* \mathcal{O}_{C^\nu} \otimes L = \nu_* \nu^* L$ gives $\chi(L) = \sum_i \chi(C_i^\nu, \nu^* L|_{C_i^\nu}) - \delta = \sum_i (\deg \nu^* L|_{C_i^\nu} + 1 - g_i) - \delta$ by Theorem P5.1.10, which is $\deg L + \chi(\mathcal{O}_C)$. $\square$

*Proof of Proposition 13.2.4.* A nodal curve is a local complete intersection, since the completed local rings are $k[[x]]$ or $k[[x, y]]/(xy)$, so $\omega_C$ is invertible by Theorem P4.7.20. By Proposition 13.1.7, $C$ is demi-normal with conductor $D^n = N$, and Proposition 13.1.6 gives $\nu^* K_C \sim K_{C^\nu} + N$; on a curve these are Cartier divisors, so $\nu^* \omega_C \cong \omega_{C^\nu}(N)$. Restricting to $C_i^\nu$ gives the degree $2 g_i - 2 + n_i$. Summing over $i$ and using $\sum n_i = 2 \delta$ and Proposition 13.2.3 gives $\deg \omega_C = 2 \sum g_i - 2c + 2 \delta = 2 p_a(C) - 2$. $\square$

*Proof of Proposition 13.2.5.* Suppose $C$ is nodal. A component with $g_i \geq 1$ has $2 g_i - 2 + n_i > 0$ unless $g_i = 1$ and $n_i = 0$, which means that $C = C_i$ is a smooth curve of genus $1$, excluded by $p_a(C) \geq 2$. A component with $g_i = 0$ needs $n_i \geq 3$. If it is a smooth rational curve, $n_i$ is the number of points where it meets the other components. If it has a node of its own, the node contributes $2$ to $n_i$, and since $C$ is connected with $p_a(C) \geq 2$, the component is not all of $C$ or has a second node, so $n_i \geq 3$ in any case. So 1 and 2 are equivalent.

For 2 and 3: by Proposition 13.1.7 a reduced curve is demi-normal if and only if it is nodal, and then $(C^\nu, N)$ is an lc pair, since on a smooth curve every reduced divisor is a boundary with coefficients at most $1$. So $(C, 0)$ is slc if and only if $C$ is nodal, and $K_C$ is Cartier by Proposition 13.2.4. The line bundle $\omega_C$ is ample if and only if $\nu^* \omega_C$ is ample, by Corollary P4.9.14 applied to the finite surjective morphism $\nu$, and a line bundle on the smooth curve $C_i^\nu$ is ample if and only if it has positive degree: a positive multiple of a bundle of positive degree is very ample by Corollary P5.1.20. By Proposition 13.2.4 this is condition 2. The semistable case is the same argument with nefness in place of ampleness. $\square$

*Proof of Proposition 13.2.6.* By Propositions 13.2.4 and 13.2.5, $2g - 2 = \sum_{i=1}^{c} (2 g_i - 2 + n_i)$ with each term a positive integer, so $c \leq 2g - 2$. By Proposition 13.2.3, $\delta = g - 1 + c - \sum g_i \leq g - 1 + c \leq 3g - 3$. Equality holds if and only if $\sum g_i = 0$ and $c = 2g - 2$, that is, every $g_i = 0$ and every term $2 g_i - 2 + n_i$ equals $1$, so $n_i = 3$. A rational component with $n_i = 3$ is smooth with three branch points or has one node and one further branch point. $\square$

*Proof of Proposition 13.2.7.* The statement is local, and at a smooth point it is clear. At a node, let $R = k[[x, y]]/(xy)$ and let $D$ be a derivation of $R$, with $D(x) = a$ and $D(y) = b$. Every element of $R$ is uniquely $c + x f(x) + y h(y)$ with $c \in k$, $f \in k[[x]]$ and $h \in k[[y]]$. Applying $D$ to $xy = 0$ gives $a y + b x = 0$ in $R$. Writing $a = a_0 + x a_1(x) + y a_2(y)$ and $b = b_0 + x b_1(x) + y b_2(y)$, one gets $a y + b x = a_0 y + y^2 a_2(y) + b_0 x + x^2 b_1(x)$, which vanishes if and only if $a_0 = b_0 = 0$ and $a_2 = b_1 = 0$. So $D = x a_1(x) \partial_x + y b_2(y) \partial_y$: a vector field on each branch that vanishes at the point over the node. Conversely each such pair defines a derivation. This proves $T_C \cong \nu_* (T_{C^\nu}(-N))$, compatibly with completion, since $\Omega_C$ is coherent and $\mathcal{H}om$ commutes with flat base change.

So $H^0(C, T_C) = \bigoplus_i H^0(C_i^\nu, T_{C_i^\nu}(-N_i))$, and $\deg T_{C_i^\nu}(-N_i) = 2 - 2 g_i - n_i$. If $C$ is stable this is negative for every $i$ by Proposition 13.2.5, and a line bundle of negative degree on a smooth projective curve has no nonzero sections. $\square$

### Exercises

1. (A) Let $C \subseteq \mathbb{P}^2$ be a reduced plane curve of degree $d \geq 4$ whose singular points are nodes. Show that $\omega_C \cong \mathcal{O}_C(d - 3)$ and deduce from Proposition 13.2.5 that $C$ is stable. Which reduced nodal plane cubics are semistable?
2. (A) Let $C$ be the union of $d \geq 3$ lines in $\mathbb{P}^2$, no three through a point. Compute $\delta$, $c$ and the dual graph, check Proposition 13.2.3 against the genus $\frac{(d-1)(d-2)}{2}$ of a plane curve of degree $d$, and determine for which $d$ the bound of Proposition 13.2.6 on the number of nodes is attained.
3. (B) Show that the stable curves of genus $g$ with $3g - 3$ nodes correspond, up to the choice of the points of attachment, which are determined up to isomorphism, to the connected trivalent graphs with $2g - 2$ vertices, where loops and multiple edges are allowed. List these graphs for $g = 2$ and $g = 3$, and check that there are $2$ and $5$ of them.
4. (B) Let $C$ be a semistable curve of genus $g \geq 2$. Show that the components on which $\omega_C$ has degree $0$ are smooth rational curves meeting the rest of $C$ in two points, that they form disjoint chains, and that contracting each chain to a node gives a stable curve of the same genus. Show that $C$ and the contracted curve have the same image under $|\omega^{\otimes 3}|$, using Proposition 13.2.4.
5. (B) Let $C$ be a nodal curve. Show with Proposition 13.2.4 that $H^0(C, \omega_C)$ is the space of rational $1$-forms $\eta$ on $C^\nu$ that are regular outside $N$, have at most simple poles on $N$, and satisfy $\operatorname{Res}_{p'} \eta + \operatorname{Res}_{p''} \eta = 0$ for the two points $p', p''$ over each node. Deduce that $h^0(\omega_C) = p_a(C)$ and compute a basis for the curve of type 7 of Example 13.2.8.
6. (C) Compute $h^0(C, T_C)$ for the two curves of Example 13.2.9 and for the rational curve with one node. Show that a nodal curve of arithmetic genus $g \geq 2$ has $H^0(C, T_C) = 0$ if and only if it is stable, and that the infinitesimal automorphisms of the semistable curve of Example 13.2.9 come from the action of $\mathbb{G}_m$ on the bridge $R$ that fixes its two special points.

### Lean

None of these statements is in Lean. Mathlib has smooth projective curves only in the form of function fields and of elliptic curves, and has no nodal curves and no dualizing sheaves.

### Notes and history

The definition is that of Deligne and Mumford (DM69, Definition 1.1), who introduced stable curves to prove the irreducibility of the moduli space of curves of genus $g$ in every characteristic. Mumford and Mayer had used stable curves earlier in characteristic $0$. The description of $\omega_C$ by forms with opposite residues is due to Rosenlicht. Kollár (Kol23, Chapter 1) and Kovács (Kov09) present stable curves as the one-dimensional case of stable pairs, which is the point of view of this volume: the slc condition replaces the condition that the singularities are nodes, and the ampleness of $K$ replaces the condition on rational components.
