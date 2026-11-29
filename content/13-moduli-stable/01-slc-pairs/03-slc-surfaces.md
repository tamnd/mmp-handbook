---
title: slc surfaces and a stable surface with a 1/4(1,1) point
nodes: []
sources: [KSB88, Kol13, KM98, Kol23]
reads_with: [KSB88:4, Kol13:5, KM98:4.1]
requires: [2.5, 4.2, 4.3, P3.13, P8.11]
level: research
kind: theorem
status: drafted
drafted_by: writer@claude-opus-5-5
reviewed_by: []
---
## slc surfaces and a stable surface with a 1/4(1,1) point

### Statement

**Definition 13.1.21 (semi-smooth points and degenerate cusps).** Let $X$ be a demi-normal surface and $x \in X$ a closed point.

1. The point $x$ is *semi-smooth* if the completion $\widehat{\mathcal{O}}_{X,x}$ is isomorphic to $k[[x, y]]$ (a smooth point), to $k[[x, y, z]]/(xy)$ (a *normal crossing point*), or to $k[[x, y, z]]/(x^2 - y^2 z)$ (a *pinch point*).
2. The point $x$ is a *degenerate cusp* if $X$ is not normal at $x$, $K_X$ is Cartier at $x$, $(X, 0)$ is slc near $x$, and $x$ is not semi-smooth. The basic examples are the cones over a cycle of $m \geq 3$ lines $L_1 \cup \dots \cup L_m \subseteq \mathbb{P}^{m-1}$, where $L_i$ is the line through the coordinate points $e_i$ and $e_{i+1}$ and $e_{m+1} = e_1$; for $m = 3$ this is $\{xyz = 0\} \subseteq \mathbb{A}^3$.

**Proposition 13.1.22 (semi-smooth points and the cone over a triangle).** The normal crossing point $\{xy = 0\}$, the pinch point $\{x^2 = y^2 z\}$ and the cone $\{xyz = 0\}$ in $\mathbb{A}^3$ are slc with Cartier canonical class. The first two are semi-log-terminal in the sense that $(X^n, D^n)$ is plt, and the third is not.

Lean: not yet in Lean.

**Theorem 13.1.23 (slc surface germs; Kollár and Shepherd-Barron; cited).** Let $k = \mathbb{C}$ and let $(X, x)$ be the germ of a demi-normal surface with $K_X$ $\mathbb{Q}$-Cartier.

1. If $X$ is normal at $x$, then $(X, 0)$ is slc at $x$ if and only if it is lc, and the lc germs are the quotient singularities of Theorem 4.3.18 and the germs of Theorem 4.3.20.
2. If $X$ is not normal at $x$ and $K_X$ is Cartier at $x$, then $(X, 0)$ is slc at $x$ if and only if $x$ is a normal crossing point, a pinch point or a degenerate cusp. A degenerate cusp is analytically the contraction of a cycle of smooth rational curves, or of one rational curve with a node, on a surface with normal crossings, in the same way as a cusp singularity of Theorem 4.3.20 is the contraction of such a cycle on a smooth surface.
3. In general, let $r$ be the index of $K_X$ at $x$. The index one cover $(\widetilde{X}, \tilde{x}) \to (X, x)$ is a cyclic cover of degree $r$, étale over the complement of $x$ and the double curve, and $(X, 0)$ is slc at $x$ if and only if $(\widetilde{X}, 0)$ is slc at $\tilde{x}$. So every slc germ is the quotient of a germ of part 1 or part 2 by a cyclic group.

Lean: not yet in Lean.

This is KSB88, Section 4; part 3 in all dimensions is in Kol13, Chapter 5. The non-normal slc germs with $K_X$ not Cartier are quotients of normal crossing points and of degenerate cusps by $\mu_r$, and KSB88 lists the possible actions.

**Proposition 13.1.24 (the singularity $\frac14(1,1)$).** Let $\mu_4$ act on $\mathbb{A}^2$ by $\zeta \cdot (x, y) = (\zeta x, \zeta y)$ and let $X = \mathbb{A}^2 / \mu_4$ with image $0$ of the origin.

1. $X = \operatorname{Spec} k[x^4, x^3 y, x^2 y^2, x y^3, y^4]$ is the affine cone over the rational normal quartic curve in $\mathbb{P}^4$.
2. The minimal resolution $f \colon Y \to X$ has one exceptional curve $E \cong \mathbb{P}^1$ with $E^2 = -4$, and $K_Y = f^* K_X - \frac12 E$.
3. $K_X$ is not Cartier at $0$, and $2 K_X$ is Cartier.
4. $(X, 0)$ is klt.

Lean: not yet in Lean.

**Proposition 13.1.25 (contracting a $(-4)$-curve).** Let $S$ be a smooth projective surface and $L \subseteq S$ a smooth rational curve with $L^2 = -4$. Suppose that $K_S + \frac12 L$ is big and that $(K_S + \frac12 L) \cdot \Gamma > 0$ for every irreducible curve $\Gamma \neq L$. Then there is a birational morphism $\pi \colon S \to X$ onto a normal projective surface that contracts $L$ to a point $x$ and is an isomorphism elsewhere, and:

1. the point $x$ is a singularity of type $\frac14(1,1)$ and $X$ is smooth elsewhere;
2. $K_X$ is ample, $\pi^* K_X = K_S + \frac12 L$, and $X$ is a stable surface;
3. $K_X^2 = K_S^2 + 1$ and $\chi(\mathcal{O}_X) = \chi(\mathcal{O}_S)$.

Lean: not yet in Lean.

### Proof in words

At a semi-smooth point or at the cone over a triangle the normalization is a union of smooth surfaces and the conductor is a union of smooth curves meeting transversally, so the lc condition on $(X^n, D^n)$ is the statement that a smooth curve, or two transversal smooth curves, with coefficient $1$ form an lc pair. The singularity $\frac14(1,1)$ is toric: it is the cone over a rational normal curve, its resolution is the total space of $\mathcal{O}_{\mathbb{P}^1}(-4)$, and the discrepancy $-\frac12$ follows from adjunction on the exceptional curve. A $(-4)$-curve on a surface is contracted by the log canonical model of the pair $(S, \frac12 L)$: the divisor $K_S + \frac12 L$ is zero on $L$ and positive on every other curve, so its ample model contracts exactly $L$, and the pushforward of $K_S + \frac12 L$ is $K_X$.

### Examples

**Example 13.1.26 (a sextic surface containing a line).** This is the stable surface with a $\frac14(1,1)$ point required by the volume. Let $L = \{x = y = 0\} \subseteq \mathbb{P}^3$ and let
$$S = \{x A + y B = 0\} \subseteq \mathbb{P}^3$$
with $A$ and $B$ general quintic forms. Then $S$ contains $L$.

*$S$ is smooth.* The surfaces $\{xA + yB = 0\}$ form the linear system $|\mathcal{I}_L(6)|$, whose base locus is $L$. By Bertini's theorem in characteristic $0$, a general member is smooth away from $L$. At a point $P = (0 : 0 : z : w) \in L$ the partial derivatives of $xA + yB$ are $A(P)$, $B(P)$, $0$ and $0$. The restrictions $A|_L$ and $B|_L$ are general binary quintics, which have no common zero, so $S$ is smooth along $L$.

*The line.* By adjunction $K_S = (K_{\mathbb{P}^3} + S)|_S = \mathcal{O}_S(2)$. Adjunction on $L$ gives $-2 = (K_S + L) \cdot L = 2 + L^2$, so $L^2 = -4$.

*The invariants of $S$.* $K_S^2 = (2H)^2 \cdot S = 4 \cdot 6 = 24$. Since $H^1(\mathcal{O}_{\mathbb{P}^3}(k)) = H^2(\mathcal{O}_{\mathbb{P}^3}(k)) = 0$ for all $k$, the sequence $0 \to \mathcal{O}_{\mathbb{P}^3}(-6) \to \mathcal{O}_{\mathbb{P}^3} \to \mathcal{O}_S \to 0$ gives $q(S) = 0$, and $p_g(S) = h^0(\mathcal{O}_S(2)) = h^0(\mathcal{O}_{\mathbb{P}^3}(2)) = 10$. So $\chi(\mathcal{O}_S) = 11$.

*The hypotheses of Proposition 13.1.25.* The divisor $K_S + \frac12 L = 2H + \frac12 L$ is big, since $H$ is ample and $L$ is effective. For an irreducible curve $\Gamma \neq L$, $(2H + \frac12 L) \cdot \Gamma \geq 2 H \cdot \Gamma > 0$. On $L$, $(2H + \frac12 L) \cdot L = 2 - 2 = 0$.

*The stable surface.* Proposition 13.1.25 gives a stable surface $X$, the contraction of $L$, with one singular point of type $\frac14(1,1)$, $K_X$ ample of index $2$, and
$$K_X^2 = (2H + \tfrac12 L)^2 = 4 \cdot 6 + 2 \cdot 2 \cdot \tfrac12 + \tfrac14 \cdot (-4) = 24 + 2 - 1 = 25, \qquad \chi(\mathcal{O}_X) = 11.$$
Since the singularity is rational, $p_g(X) = p_g(S) = 10$ and $q(X) = 0$.

**Example 13.1.27 (the invariants are not those of a smooth sextic).** Let $f \colon \mathcal{X} \to T$ be a flat projective morphism to a smooth connected curve whose fibres are normal surfaces, and suppose that $K_{\mathcal{X}}$ is $\mathbb{Q}$-Cartier, say $r K_{\mathcal{X}}$ Cartier. Then $K_{X_t}^2$ is independent of $t$. Indeed, shrinking $T$ to an affine open set with $K_T \sim 0$, put $\mathcal{M} = \mathcal{O}_{\mathcal{X}}(r K_{\mathcal{X}})$. Its restriction $\mathcal{M}|_{X_t}$ is invertible, and it agrees with $\omega_{X_t}^{[r]}$ on the smooth locus of $X_t$, where $f$ is smooth and $\omega_{\mathcal{X}} \cong \omega_{\mathcal{X}/T}$ restricts to $\omega_{X_t}$. Both are reflexive on the normal surface $X_t$ and agree outside finitely many points, so $\mathcal{M}|_{X_t} \cong \mathcal{O}_{X_t}(r K_{X_t})$. The sheaves $\mathcal{M}^{\otimes m}$ are flat over $T$, so $\chi(X_t, \mathcal{O}_{X_t}(m r K_{X_t}))$ is independent of $t$ by Theorem P3.13.16, and its coefficient of $m^2$ is $\frac12 r^2 K_{X_t}^2$. A smooth sextic surface has $K^2 = 24$, and the surface $X$ of Example 13.1.26 has $K_X^2 = 25$. So $X$ is not a fibre of such a family whose other fibres are smooth sextics. It has the invariants $K^2 = 25$, $\chi = 11$ of a different family; Chapter 4 explains why the condition that $K_{\mathcal{X}}$ be $\mathbb{Q}$-Cartier is the right one for families of stable surfaces.

**Example 13.1.28 (the pinch point as a quotient).** Let $\mu_2$ act on $N = \{xy = 0\} \subseteq \mathbb{A}^3$ by $(x, y, z) \mapsto (y, x, -z)$. The action is free outside the origin of $N$ and exchanges the two planes. Put $a = x + y$, $b = z(x - y)$ and $c = z^2$, which are invariant. In $k[x, y, z]/(xy)$ one has $(x - y)^2 = (x + y)^2$, so $b^2 = a^2 c$. A basis of $k[x, y, z]/(xy)$ is given by $z^j$, $x^i z^j$ and $y^i z^j$ for $i \geq 1$, $j \geq 0$, and the invariants are spanned by $z^{2j} = c^j$, $(x^i + y^i) z^{2j} = a^i c^j$ and $(x^i - y^i) z^{2j+1} = a^{i-1} b c^j$, using $x^i + y^i = (x + y)^i$ and $x^i - y^i = (x - y)(x + y)^{i-1}$ modulo $xy$. So $N / \mu_2 = \{b^2 = a^2 c\}$, the pinch point. This is part 3 of Theorem 13.1.23 for an action of index $1$: the generator $\operatorname{Res}(dx \wedge dy \wedge dz / xy)$ of $\omega_N$ is invariant, since the swap of $x$ and $y$ and the sign of $z$ each change its sign.

### Proof

*Proof of Proposition 13.1.22.* All three are hypersurfaces in $\mathbb{A}^3$, so they are Cohen-Macaulay, hence $S_2$, and Gorenstein, so $K_X$ is Cartier. The normal crossing point is demi-normal with $X^n$ two planes and $D^n$ a line in each plane by Example 13.1.8, and $(\mathbb{A}^2, \text{line})$ is plt. The pinch point is demi-normal with $X^n = \mathbb{A}^2$ and $D^n$ the line $\{u = 0\}$ by Example 13.1.9, and again $(\mathbb{A}^2, \text{line})$ is plt. For $X = \{xyz = 0\}$, the generic point of the $z$-axis has local equation $xy = 0$ over $k(z)$ with $z$ a unit, so it is a split node, and the same holds for the other axes; so $X$ is demi-normal. The normalization is three planes, and in the plane $\{x = 0\}$ the conductor is $\{yz = 0\}$, the union of the two axes, by the computation of Example 13.1.8 applied along each axis and Proposition 13.1.5. The pair $(\mathbb{A}^2, \{yz = 0\})$ is lc by Corollary 4.2.13, since its boundary is a reduced simple normal crossing divisor. It is not plt: the blow-up of the origin has exceptional divisor with discrepancy $1 - 2 = -1$. $\square$

*Proof of Proposition 13.1.24.* The invariants of $k[x, y]$ under $\mu_4$ are spanned by the monomials $x^a y^b$ with $a + b \equiv 0 \pmod 4$, which are products of the five monomials of degree $4$. This is the homogeneous coordinate ring of $\mathbb{P}^1$ embedded by $\mathcal{O}(4)$, so $X$ is the cone over the rational normal quartic. Part 2 is Theorem 4.3.19 with $n = 4$ and $q = 1$: here $\frac41 = [4]$, so the resolution is one curve $E$ with $E^2 = -4$, and the equation $-4 a = 4 - 2$ gives $a = -\frac12$. For part 3, $\omega_X$ is the sheaf of $\mu_4$-invariant $2$-forms $g \, dx \wedge dy$ on $\mathbb{A}^2 \setminus \{0\}$. Since $\zeta$ acts on $dx \wedge dy$ by $\zeta^2$, the form is invariant if and only if $g$ is a sum of monomials of degree $\equiv 2 \pmod 4$. The module of such $g$ over the invariant ring is minimally generated by $x^2$, $xy$ and $y^2$, since the invariant ring has no elements of positive degree less than $4$. So $\omega_X$ needs three generators and is not invertible. The form $(dx \wedge dy)^{\otimes 2}$ is invariant and generates $\omega_X^{[2]}$, so $2 K_X$ is Cartier. Part 4 is Theorem 4.2.30, or the discrepancy $-\frac12 > -1$ of part 2. $\square$

*Proof of Proposition 13.1.25.* Put $M = K_S + \frac12 L$. Adjunction on $L$ gives $K_S \cdot L = -2 - L^2 = 2$, so $M \cdot L = 2 - 2 = 0$, and $M$ is nef by hypothesis. The pair $(S, \frac12 L)$ is klt, since $S$ is smooth and $L$ is a smooth curve with coefficient $\frac12$. By Theorem 2.5.22 some multiple $mM$ is a base point free Cartier divisor. Let $\pi \colon S \to X$ be the Stein factorization of the morphism defined by $|mM|$. Since $M$ is big, $\pi$ is birational, and it contracts exactly the curves $\Gamma$ with $M \cdot \Gamma = 0$, which is $L$ alone. So $X$ is a normal projective surface, $\pi$ contracts $L$ to a point $x$, and $\pi$ is an isomorphism elsewhere. There is an ample $\mathbb{Q}$-Cartier divisor $A$ on $X$ with $M \sim_{\mathbb{Q}} \pi^* A$, and $A \sim_{\mathbb{Q}} \pi_* M = \pi_* K_S = K_X$. So $K_X$ is $\mathbb{Q}$-Cartier and ample, and $\pi^* K_X = M$.

The relation $K_S = \pi^* K_X - \frac12 L$ shows that the discrepancy of $L$ is $-\frac12$, so $(X, 0)$ is klt and $X$ is a stable surface, smooth outside $x$. The germ $(X, x)$ is a klt surface germ whose minimal resolution has exceptional set one smooth rational curve with self-intersection $-4$; the resolution is minimal because $L$ is not a $(-1)$-curve. By the classification of klt surface germs through their resolution graphs (KM98, Section 4.1, with Theorem 4.3.18), a chain of smooth rational curves is the graph of a cyclic quotient singularity, determined by the continued fraction, and $[4]$ gives $\frac14(1,1)$ by Theorem 4.3.19. This proves parts 1 and 2.

For part 3, $K_X^2 = M^2 = K_S^2 + K_S \cdot L + \frac14 L^2 = K_S^2 + 2 - 1$. The fundamental cycle of the singularity is $L$ and $p_a(L) = 0$, so the singularity is rational by Artin's criterion, Theorem P8.11.10. Hence $R^1 \pi_* \mathcal{O}_S = 0$ and $\pi_* \mathcal{O}_S = \mathcal{O}_X$, and the Leray spectral sequence gives $H^i(X, \mathcal{O}_X) = H^i(S, \mathcal{O}_S)$ for all $i$. So $\chi(\mathcal{O}_X) = \chi(\mathcal{O}_S)$. $\square$

### Exercises

1. (A) Show that the pinch point $\{x^2 = y^2 z\}$ and the normal crossing point $\{xy = 0\}$ are not analytically isomorphic, by comparing the conductors $D \subseteq X$ near the origin and the maps $D^n \to D$.
2. (A) Let $\frac1n(1,1)$ be the quotient of $\mathbb{A}^2$ by $\mu_n$ acting with weights $(1,1)$. Show that its resolution is one curve $E$ with $E^2 = -n$, that $K_Y = f^* K_X - \frac{n-2}{n} E$, and that the index of $K_X$ is $n$ for $n$ odd and $\frac n2$ for $n$ even.
3. (B) Let $S \subseteq \mathbb{P}^3$ be a smooth surface of degree $d \geq 5$ that contains a line $L$. Show that $L^2 = 2 - d$, and that the contraction of $L$ is a stable surface with a singularity of type $\frac{1}{d-2}(1,1)$ and $K_X^2 = d(d-4)^2 + \frac{(d-4)^2}{d-2}$. Check that $d = 6$ gives $25$, as in Example 13.1.26.
4. (B) Let $S$ be a smooth quintic surface containing a line $L$. Compute $L^2$ and show that the contraction of $L$ gives a stable surface with a $\frac13(1,1)$ point and $K_X^2 = \frac{16}{3}$. Show with Example 13.1.27 that it is not a limit of smooth quintics in a family with $K_{\mathcal{X}}$ $\mathbb{Q}$-Cartier.
5. (B) Let $\mu_2$ act on $\{xyz = 0\} \subseteq \mathbb{A}^3$ by $(x, y, z) \mapsto (-x, -y, -z)$. Decide whether the action is free outside the origin and whether it preserves a generator of $\omega$, and describe the quotient by its invariant ring.
6. (C) Let $S$ be a smooth projective surface and $L_1, L_2 \subseteq S$ disjoint smooth rational curves with $L_i^2 = -4$, such that $K_S + \frac12 (L_1 + L_2)$ is big and positive on every other curve. Show that the contraction $X$ has two $\frac14(1,1)$ points and $K_X^2 = K_S^2 + 2$. Find such an $S$ among the smooth sextic surfaces in $\mathbb{P}^3$ that contain two skew lines.

### Lean

None of the statements of this section is in Lean. Mathlib has no quotient singularities and no minimal resolutions of surfaces.

### Notes and history

Kollár and Shepherd-Barron (KSB88) introduced slc surface singularities as the singularities that appear on the stable limits of surfaces of general type, classified them, and determined which quotient singularities admit a smoothing over which $K$ stays $\mathbb{Q}$-Cartier: these are the T-singularities, the Du Val singularities and the cyclic quotients $\frac{1}{d n^2}(1, d n a - 1)$ with $\gcd(n, a) = 1$. The singularity $\frac14(1,1)$ is the smallest of these with $n = 2$, $d = 1$, $a = 1$, and it has a smoothing whose Milnor fibre is a rational homology ball; Lee and Park used such singularities to construct surfaces of general type with $p_g = 0$. Example 13.1.27 is the basic reason why Kollár's moduli functor of Chapter 4 imposes a condition on $K$ of the total space and not only on the fibres.
