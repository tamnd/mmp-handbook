---
title: Product test configurations and the Futaki invariant
nodes: []
sources: [Fut83, Mat57, Tia97, Don02, WZ04, CLS11, Xu25]
reads_with: [Don02:2, WZ04:1, Xu25:2]
requires: [4.2, 4.5, P5.9]
level: research
kind: theorem
status: drafted
drafted_by: writer@claude-opus-5-5
reviewed_by: []
---
## Product test configurations and the Futaki invariant

### Statement

Throughout, $X$ is a Fano variety of dimension $n$ and volume $V$. Every automorphism $g$ of $X$ acts on the reflexive sheaves $\mathcal{O}_X(-mK_X)$, by the action on top forms, and so on $V_m = H^0(X, -mK_X)$, by $g_* v = (g^{-1})^* v$. For a one-parameter subgroup $\sigma \colon \mathbb{G}_m \to \operatorname{Aut}(X)$ the space $V_m$ splits as $V_m = \bigoplus_{\mu} V_{m, \mu}$, where $V_{m, \mu} = \{ v : \sigma(s)^* v = s^{-\mu} v \text{ for all } s \}$.

**Definition 14.1.23 (the Futaki invariant of a one-parameter subgroup).** Let $\sigma$ be a one-parameter subgroup of $\operatorname{Aut}(X)$ and $\mathcal{X}_\sigma$ the product test configuration of Definition 14.1.2. The *Futaki invariant* of $\sigma$ is $\operatorname{Fut}_X(\sigma) = \operatorname{Fut}(\mathcal{X}_\sigma)$. The filtration of $\mathcal{X}_\sigma$ is $F^\lambda V_m = \bigoplus_{\mu \geq \lambda} V_{m, \mu}$, so its weight is
$$w_m(\sigma) = \sum_\mu \mu \dim V_{m, \mu},$$
the trace of the infinitesimal generator of $\sigma$ on $V_m$.

The formula for the filtration is checked in the proof of Proposition 14.1.24.

**Proposition 14.1.24 (the Futaki invariant is a character).** Let $\sigma$ be a one-parameter subgroup of $\operatorname{Aut}(X)$.

1. $\operatorname{Fut}_X(\sigma^k) = k \operatorname{Fut}_X(\sigma)$ for every $k \in \mathbb{Z}$; in particular $\operatorname{Fut}_X(\sigma^{-1}) = -\operatorname{Fut}_X(\sigma)$.
2. $\operatorname{Fut}_X(g \sigma g^{-1}) = \operatorname{Fut}_X(\sigma)$ for every $g \in \operatorname{Aut}(X)$.
3. Let $T \subseteq \operatorname{Aut}(X)$ be a torus with cocharacter lattice $N(T)$, and $\sigma_\xi$ the one-parameter subgroup of $\xi \in N(T)$. Then $\xi \mapsto \operatorname{Fut}_X(\sigma_\xi)$ is the restriction to $N(T)$ of a linear form on $N(T)_{\mathbb{R}}$ with rational coefficients.

Lean: not yet in Lean.

**Corollary 14.1.25 (the Futaki obstruction).**

1. If $\operatorname{Fut}_X(\sigma) \neq 0$ for some one-parameter subgroup $\sigma$, then $X$ is K-unstable.
2. If $X$ is K-stable, then $\operatorname{Aut}(X)$ contains no subgroup isomorphic to $\mathbb{G}_m$.
3. Let $(\mathcal{X}, \mathcal{L})$ be a special test configuration of $X$, and $\sigma_0$ the one-parameter subgroup of $\operatorname{Aut}(\mathcal{X}_0)$ given by the $\mathbb{G}_m$-action on the central fibre. Then $\operatorname{Fut}(\mathcal{X}, \mathcal{L}) = \operatorname{Fut}_{\mathcal{X}_0}(\sigma_0)$.

Lean: not yet in Lean.

**Theorem 14.1.26 (Futaki, Matsushima).** Let $X$ be a Fano manifold that admits a Kähler-Einstein metric. Then $\operatorname{Aut}(X)$ is reductive (Mat57), and $\operatorname{Fut}_X(\sigma) = 0$ for every one-parameter subgroup $\sigma$ (Fut83). This is cited. The analytic Futaki invariant of the vector field generating $\sigma$ is a positive multiple of $\operatorname{Fut}_X(\sigma)$ (Don02, Section 2).

Lean: not yet in Lean.

Let $X$ be a toric Fano variety: a normal projective toric variety with torus $T$, cocharacter lattice $N$, character lattice $M$ and fan $\Sigma$ in $N_{\mathbb{R}}$, with $-K_X$ $\mathbb{Q}$-Cartier and ample. Such an $X$ is klt (CLS11, Section 11.4), so it is a Fano variety. Let $v_\rho \in N$ be the primitive generators of the rays of $\Sigma$. The *anticanonical polytope* is
$$P = \{ u \in M_{\mathbb{R}} : \langle u, v_\rho \rangle \geq -1 \text{ for all } \rho \},$$
and its *barycentre* is $b_P = \frac{1}{\operatorname{vol}(P)} \int_P u \, du \in M_{\mathbb{R}}$, where $du$ is the Lebesgue measure for which $M$ has covolume $1$.

**Proposition 14.1.27 (the toric Futaki invariant).** Let $X$ be a toric Fano variety with anticanonical polytope $P$. For every $\xi \in N$,
$$\operatorname{Fut}_X(\sigma_\xi) = \langle b_P, \xi \rangle.$$
In particular $\operatorname{Fut}_X$ vanishes on $T$ if and only if $b_P = 0$.

Lean: not yet in Lean.

**Theorem 14.1.28 (Wang, Zhu).** A smooth toric Fano variety admits a Kähler-Einstein metric if and only if $b_P = 0$. This is cited from WZ04. Chapter 2 proves the algebraic counterpart for K-semistability: a toric Fano variety is K-semistable if and only if $b_P = 0$.

Lean: not yet in Lean.

### Proof in words

On a product test configuration the filtration is the weight decomposition of the subgroup, so the weight $w_m$ is a trace. Traces add over a torus and are invariant under conjugation, and these properties survive the passage to the leading coefficients. Since $\sigma$ and $\sigma^{-1}$ have opposite invariants, a nonzero value gives a destabilizing product test configuration. For a toric variety the weight vectors are the lattice points of $mP$, the weight is a sum of a linear function over these points, and Ehrhart theory gives the two leading coefficients. Each facet of $P$ lies at lattice distance $1$ from the origin, and this turns the boundary term into a multiple of the interior term, which leaves only the barycentre.

### Examples

**Example 14.1.29 (the plane blown up in a point).** Let $X = \operatorname{Bl}_p \mathbb{P}^2$, the del Pezzo surface of degree $8$ (Definition P5.9.24). It is toric, with rays $(1,0), (0,1), (-1,-1)$ of $\mathbb{P}^2$ and the ray $(1,1)$ of the exceptional curve $E$. So
$$P = \{ (x, y) : x \geq -1, \ y \geq -1, \ -1 \leq x + y \leq 1 \},$$
the quadrilateral with vertices $(-1, 0), (0, -1), (2, -1), (-1, 2)$. It is the triangle $\Delta$ with vertices $(-1,-1), (2,-1), (-1,2)$, of area $\frac92$ and centroid $0$, minus the triangle with vertices $(-1,-1), (0,-1), (-1,0)$, of area $\frac12$ and centroid $(-\frac23, -\frac23)$. So $\operatorname{vol}(P) = 4$, $V = 2! \cdot 4 = 8$, and
$$b_P = \frac{0 - \frac12 \cdot (-\frac23, -\frac23)}{4} = \Big( \frac1{12}, \frac1{12} \Big).$$
For $\xi = (-1, -1)$ Proposition 14.1.27 gives $\operatorname{Fut}_X(\sigma_\xi) = -\frac16$. Directly: by the proof of Proposition 14.1.27 the basis vector of $V_m$ attached to $u \in mP \cap M$ has weight $-\langle u, \xi \rangle = x + y$. The lattice points of $m\Delta$ are permuted by the linear maps $(x, y) \mapsto (y, x)$ and $(x, y) \mapsto (-x-y, x)$, whose only common fixed vector is $0$, so $x + y$ sums to $0$ over them. The points removed are those with $x + y = s$ for $-2m \leq s \leq -m-1$, and there are $s + 2m + 1$ of them for each $s$. With $s = -2m + i$,
$$w_m = -\sum_{i=0}^{m-1} (i - 2m)(i+1) = \frac{m(m+1)(2m+1)}{3} = \frac23 m^3 + m^2 + \frac13 m, \qquad N_m = (2m+1)^2.$$
So $a_0 = a_1 = 4$, $b_0 = \frac23$, $b_1 = 1$, $\operatorname{DF} = \frac{\frac83 - 4}{16} = -\frac1{12}$ and $\operatorname{Fut} = -\frac16$. By Corollary 14.1.25, $\operatorname{Bl}_p \mathbb{P}^2$ is K-unstable. The subgroup $\sigma_{(-1,-1)}$ acts on the affine chart $\mathbb{A}^2 \subseteq \mathbb{P}^2$ centred at $p$ by homotheties. This also follows from Theorem 14.1.26 in the smooth case: $\operatorname{Aut}(X)$ is the stabilizer of $p$ in $\operatorname{PGL}_3$, which has a nontrivial unipotent radical, so $X$ has no Kähler-Einstein metric.

**Example 14.1.30 (symmetric polytopes).** For $\mathbb{P}^2$ the polytope is the triangle $\{x \geq -1, y \geq -1, x + y \leq 1\}$, invariant under the linear maps of Example 14.1.29, so $b_P = 0$. For $\mathbb{P}^1 \times \mathbb{P}^1$ the polytope is the square $[-1,1]^2$, and for the del Pezzo surface of degree $6$ (the blow-up of $\mathbb{P}^2$ in the three torus-fixed points, rays $\pm(1,0), \pm(0,1), \pm(1,1)$) it is the hexagon $\{ |x| \leq 1, |y| \leq 1, |x + y| \leq 1 \}$. Both are invariant under $u \mapsto -u$, so $b_P = 0$. In all three cases $\operatorname{Fut}_X$ vanishes on $T$, and by Proposition 14.1.24 it vanishes on every one-parameter subgroup conjugate into $T$.

**Example 14.1.31 (the plane blown up in two points).** Blow up $\mathbb{P}^2$ in the torus-fixed points of the cones spanned by $(1,0), (0,1)$ and by $(1,0), (-1,-1)$. The rays are $(1,0), (1,1), (0,1), (-1,-1), (0,-1)$, and
$$P = \{ x \geq -1, \ -1 \leq y \leq 1, \ -1 \leq x + y \leq 1 \},$$
the pentagon with vertices $(-1,0), (0,-1), (2,-1), (0,1), (-1,1)$. It is the triangle $\Delta$ of Example 14.1.29 minus two triangles of area $\frac12$ with centroids $(-\frac23, -\frac23)$ and $(-\frac23, \frac43)$, so $\operatorname{vol}(P) = \frac72$, $V = 7$ and
$$b_P = \frac27 \Big( \frac23, -\frac13 \Big) = \Big( \frac4{21}, -\frac2{21} \Big).$$
So $\operatorname{Fut}_X(\sigma_{(1,0)}) = \frac4{21}$, the surface is K-unstable, and Theorem 14.1.28 shows that it has no Kähler-Einstein metric.

**Example 14.1.32 (the quadric cone).** The weighted projective plane $\mathbb{P}(1,1,2)$, which is the quadric cone $\{xy = z^2\} \subseteq \mathbb{P}^3$, has rays $(1,0), (-1,-2), (0,1)$, with $(1,0) + (-1,-2) + 2(0,1) = 0$. Its polytope is the triangle with vertices $(-1,-1), (3,-1), (-1,1)$, of area $4$, so $V = 8$, and $b_P = (\frac13, -\frac13)$, its centroid. So $\mathbb{P}(1,1,2)$ is K-unstable. The conic $\{W = 0\}$ is the toric divisor $D_{(0,1)}$, so the degree in $W$ of the section of $V_m$ attached to $u$ is its order along $D_{(0,1)}$, which is $\langle u, (0,1) \rangle + m$. The $\mathbb{G}_m$-action on the central fibre of Example 14.1.10 gives $W^d$ the weight $d$, so it is $\sigma_\xi$ with $\xi = (0, -1)$, up to the twist by $m$ of Lemma 14.1.7. Corollary 14.1.25 and Proposition 14.1.27 give $\operatorname{Fut} = \langle b_P, (0,-1) \rangle = \frac13$, the value of Example 14.1.10. So the special test configuration of the smooth quadric has positive invariant, and the induced subgroup of its central fibre has the same positive invariant, while its inverse destabilizes the central fibre.

### Proof

*Proof of Definition 14.1.23 and Proposition 14.1.24.* The isomorphism of part 4 of Definition 14.1.2 for $\mathcal{X}_\sigma = X \times \mathbb{A}^1$ is $\Psi(x, t) = (\sigma(t) x, t)$, which is equivariant because $\Psi(x, st) = (\sigma(s)\sigma(t) x, st) = s \cdot \Psi(x, t)$. A section $v \otimes t^j$ of $p_1^*(-mK_X)$ on $X \times \mathbb{A}^1$ with $v \in V_{m, \mu}$ pulls back under $\Psi$ to $t^j \sigma(t)^* v = t^{j - \mu} v$, of weight $\mu - j$. So the image of $H^0(\mathcal{X}_\sigma, m\mathcal{L})$ in $V_m \otimes k[t, t^{-1}]$ is $\bigoplus_{\mu} V_{m, \mu} \otimes t^{-\mu} k[t]$, and $t^{-\lambda} v$ with $v \in V_{m, \mu}$ lies in it if and only if $\mu \geq \lambda$. This is the filtration of Definition 14.1.23, and $\dim \operatorname{gr}^\mu V_m = \dim V_{m, \mu}$.

For part 1 of the proposition, $V_{m, \mu}(\sigma^k) = V_{m, \mu / k}(\sigma)$, with $V_{m, \mu/k} = 0$ if $k \nmid \mu$, so $w_m(\sigma^k) = k w_m(\sigma)$ for $k \neq 0$, while $N_m$ does not change. Then $b_0$ and $b_1$ are multiplied by $k$, and so is $\operatorname{DF}$. For $k = 0$ both sides vanish by Lemma 14.1.7. For part 2, $g_*$ maps $V_{m, \mu}(\sigma)$ isomorphically onto $V_{m, \mu}(g \sigma g^{-1})$, so the weights agree. For part 3, $T$ acts on $V_m$ through a diagonalizable representation, $V_m = \bigoplus_{u} V_{m, u}$ over characters $u$ of $T$, where $V_{m, u} = \{ v : \tau^* v = u(\tau) v \text{ for all } \tau \in T \}$. Since $u(\sigma_\xi(s)) = s^{\langle u, \xi \rangle}$, $V_{m, u} \subseteq V_{m, \mu}(\sigma_\xi)$ with $\mu = -\langle u, \xi \rangle$. So $w_m(\sigma_\xi) = -\sum_u \langle u, \xi \rangle \dim V_{m, u}$, which is linear in $\xi$ for each fixed $m$. Let $\xi_1, \dots, \xi_r$ be a basis of $N(T)$ and $\xi = \sum c_i \xi_i$ with $c_i \in \mathbb{Z}$. For $m$ large and divisible by $r'$, $w_m(\sigma_\xi) = \sum_i c_i w_m(\sigma_{\xi_i})$, and both sides agree with polynomials in $m$, so the coefficients agree: $b_j(\xi) = \sum c_i b_j(\xi_i)$ for $j = 0, 1$. Since $a_0, a_1$ do not depend on $\xi$, $\operatorname{Fut}_X(\sigma_\xi) = 2(b_0(\xi) a_1 - b_1(\xi) a_0)/a_0^2$ is linear in $\xi$, with rational coefficients. $\square$

*Proof of Corollary 14.1.25.* The product test configuration $\mathcal{X}_\sigma = X \times \mathbb{A}^1$ is normal. If $\operatorname{Fut}_X(\sigma) \neq 0$, then one of $\operatorname{Fut}_X(\sigma)$ and $\operatorname{Fut}_X(\sigma^{-1}) = -\operatorname{Fut}_X(\sigma)$ is negative, which proves part 1. For part 2, let $\sigma$ be an injective one-parameter subgroup. Then $\mathcal{X}_\sigma$ and $\mathcal{X}_{\sigma^{-1}}$ are not trivial: an equivalence with $X \times \mathbb{A}^1$ would make the action on the central fibre trivial, up to the twist, which only changes the linearization. So K-stability would give $\operatorname{Fut}_X(\sigma) > 0$ and $-\operatorname{Fut}_X(\sigma) > 0$, which is impossible. For part 3, Lemma 14.1.4 shows that $N_m$ and $w_m$ depend only on $H^0(\mathcal{X}_0, m\mathcal{L}_0)$ with its $\mathbb{G}_m$-action. The central fibre of the product test configuration of $(\mathcal{X}_0, \sigma_0)$ is $\mathcal{X}_0$ with the action $\sigma_0$ and the canonical linearization of $-K_{\mathcal{X}_0}$. Since $(\mathcal{X}, \mathcal{L})$ is special, $\mathcal{L}_0 \sim_{\mathbb{Q}} -K_{\mathcal{X}/\mathbb{A}^1}|_{\mathcal{X}_0} = -K_{\mathcal{X}_0}$, because $\mathcal{X}_0$ is Cartier with different $0$ (Definition 4.5.5). Two linearizations of the same line bundle on the connected projective variety $\mathcal{X}_0$ differ by a character of $\mathbb{G}_m$, so the weights in degree $m$ differ by $em$ for a constant $e$. Such a shift leaves $\operatorname{DF}$ unchanged by the computation in the proof of Lemma 14.1.7, and both test configurations are normal, so the two invariants $\operatorname{Fut} = 2\operatorname{DF}$ agree. $\square$

*Proof of Proposition 14.1.27.* Let $\omega = \frac{dz_1}{z_1} \wedge \dots \wedge \frac{dz_n}{z_n}$ on the torus. It is $T$-invariant and $K_X = \operatorname{div}(\omega) = -\sum_\rho D_\rho$ (CLS11, Theorem 8.2.3). For $m$ divisible by the index, $-mK_X$ is Cartier, $mP$ is a lattice polytope, and $V_m$ has the basis $s_u = \chi^u \omega^{-m}$ for $u \in mP \cap M$ (CLS11, Proposition 4.3.3). Since $\omega$ is invariant and $\chi^u(\sigma_\xi(t) x) = t^{\langle u, \xi \rangle} \chi^u(x)$, the vector $s_u$ satisfies $\sigma_\xi(t)^* s_u = t^{\langle u, \xi \rangle} s_u$, so it lies in $V_{m, \mu}$ with $\mu = -\langle u, \xi \rangle$. Put $f(u) = -\langle u, \xi \rangle$, a linear form with integer values on $M$. Then
$$N_m = \# (mP \cap M), \qquad w_m = \sum_{u \in mP \cap M} f(u).$$
For a lattice polytope $Q$ of dimension $d$, the Ehrhart function $\#(mQ \cap M)$ is a polynomial $\operatorname{vol}(Q) m^d + \frac12 \operatorname{vol}_\sigma(\partial Q) m^{d-1} + O(m^{d-2})$, where $\operatorname{vol}_\sigma$ is the sum of the volumes of the facets, each normalized by the lattice of its affine span (CLS11, Section 9.4; the coefficient of $m^{d-1}$ also follows from Lemma 14.1.5 on the toric variety of $Q$). Choose an integer $c$ with $f + c > 0$ on $P$ and apply this to the lattice polytope $Q = \{(u, h) : u \in P, \ 0 \leq h \leq f(u) + c\}$ in $M_{\mathbb{R}} \times \mathbb{R}$. Its facets are the bottom $P \times \{0\}$, the top, which projects onto $P$ by a lattice isomorphism, and one side over each facet $F$ of $P$, of normalized volume $\int_F (f + c) \, d\sigma$. Counting lattice points in $mQ$ fibre by fibre,
$$\sum_{u \in mP \cap M} \big(f(u) + mc + 1\big) = \Big(\int_P (f + c)\Big) m^{n+1} + \frac12 \Big( 2\operatorname{vol}(P) + \int_{\partial P} (f + c) \, d\sigma \Big) m^n + O(m^{n-1}).$$
Subtracting $(mc + 1) N_m$, with $N_m = \operatorname{vol}(P) m^n + \frac12 \operatorname{vol}_\sigma(\partial P) m^{n-1} + O(m^{n-2})$, gives
$$w_m = \Big( \int_P f \Big) m^{n+1} + \frac12 \Big( \int_{\partial P} f \, d\sigma \Big) m^n + O(m^{n-1}).$$
Now each facet $F_\rho$ of $P$ lies in the hyperplane $\langle u, v_\rho \rangle = -1$, at lattice distance $1$ from $0$ because $v_\rho$ is primitive, and $P$ is the union of the cones $C_\rho$ over the facets with apex $0$. Writing points of $C_\rho$ as $s y$ with $y \in F_\rho$ and $0 \leq s \leq 1$, the measure is $du = s^{n-1} \, ds \, d\sigma(y)$, so for $g$ linear $\int_{C_\rho} g = \int_0^1 s^n \, ds \int_{F_\rho} g \, d\sigma = \frac1{n+1} \int_{F_\rho} g \, d\sigma$, and for $g = 1$ the same computation gives $\int_{C_\rho} 1 = \frac1n \operatorname{vol}_\sigma(F_\rho)$. So
$$a_0 = \operatorname{vol}(P), \quad a_1 = \frac n2 \operatorname{vol}(P), \quad b_0 = \int_P f, \quad b_1 = \frac{n+1}2 \int_P f,$$
and $\operatorname{DF} = \frac{b_0 (a_1 - \frac{n+1}{2} a_0)}{a_0^2} = -\frac{1}{2 \operatorname{vol}(P)} \int_P f = \frac12 \langle b_P, \xi \rangle$. The test configuration is normal, so $\operatorname{Fut}_X(\sigma_\xi) = 2\operatorname{DF} = \langle b_P, \xi \rangle$. $\square$

### Exercises

1. (A) For $X = \mathbb{P}^1$ with torus $\mathbb{G}_m$, show that $P = [-1, 1]$, list the weights of $\sigma_1$ on $V_m$, and check $w_m = 0$ directly.
2. (A) For $X = \mathbb{P}^1 \times \mathbb{P}^1$ and $\xi = (1, 0)$, compute $N_m$ and $w_m$ from the lattice points of $m[-1,1]^2$ and check $\operatorname{Fut}_X(\sigma_\xi) = 0$.
3. (B) Show that every one-parameter subgroup of $\operatorname{PGL}_3$ is conjugate into the diagonal torus, and deduce from Example 14.1.30 and Proposition 14.1.24 that $\operatorname{Fut}_{\mathbb{P}^2}$ vanishes identically.
4. (B) For $X = \operatorname{Bl}_p \mathbb{P}^2$ and $\xi = (a, b)$, compute $\operatorname{Fut}_X(\sigma_\xi) = \frac{a+b}{12}$, and find the primitive $\xi$ on which it vanishes.
5. (B) For $\mathbb{P}(1,1,2)$ with the rays of Example 14.1.32, compute $w_m(\sigma_{(1,0)})$ by summing over the lattice points of $mP$ for $m = 1, 2, 3$, fit the coefficients $b_0, b_1$, and check $\operatorname{Fut} = \frac13$.
6. (C) Let $G$ be the identity component of $\operatorname{Aut}(X)$ and suppose that $G$ is semisimple. Using Proposition 14.1.24 and the fact that the Weyl group of a maximal torus $T \subseteq G$ fixes no nonzero vector of $N(T)_{\mathbb{R}}$, show that $\operatorname{Fut}_X$ vanishes on every one-parameter subgroup of $G$.

### Lean

None of the statements of this section is in Lean.

### Notes and history

Matsushima proved the reductivity of the automorphism group of a Kähler-Einstein Fano manifold in 1957 (Mat57), and Futaki defined his invariant in 1983 as an obstruction to Kähler-Einstein metrics (Fut83). The plane blown up in one or two points was the first example of a Fano manifold without such a metric. Ding and Tian extended the invariant to the central fibres of special degenerations, and Donaldson's weight formula of Section 1 makes it algebraic (Don02). The barycentre formula and the theorem of Wang and Zhu (WZ04) on toric Fano manifolds are the toric model case of the whole theory: Chapter 2 recovers the barycentre as the invariant $\beta$ of toric valuations, and the theorem of Wang and Zhu is the toric case of the Yau-Tian-Donaldson theorem of Chapter 6.
