---
title: The minimal model program for excellent surfaces
nodes: []
sources: [Tan18, Tan14, Kee99, Lip69, Lip78, Art66, Mum61, Kol13]
reads_with: [Tan18:main, Kee99:main, Tan14:main]
requires: [P5.8, P5.12, P7.6, 2.3, 2.4, 4.3, 7.2]
level: advanced
kind: theorem
status: drafted
drafted_by: writer@claude-opus-5-5
reviewed_by: []
---
## The minimal model program for excellent surfaces

### Statement

The surfaces of this section are more general than in Volume 2. The base field can be imperfect, and the base can be a scheme such as the spectrum of a discrete valuation ring. Both cases occur in Chapter 3. The plt centre of a 3-fold flip is a surface projective over an affine base, and the generic fibre of a 3-fold over a curve is a surface over the function field of the curve.

**Definition 11.2.1 (excellent surfaces and their pairs).** An *excellent surface* is a normal integral excellent noetherian scheme $X$ of dimension $2$ with a dualizing complex, together with a projective morphism $\pi \colon X \to T$ to an excellent noetherian scheme $T$. The dualizing complex defines a canonical divisor $K_X$, up to linear equivalence and to the choice of a normalization of the complex. A *pair* $(X, \Delta)$ is an excellent surface with an effective $\mathbb{R}$-divisor $\Delta$ such that $K_X + \Delta$ is $\mathbb{R}$-Cartier. The cone $\overline{NE}(X/T)$, the relative Picard number $\rho(X/T)$, nef divisors over $T$, extremal rays and the classes klt and lc are defined as in Volume 2, with curves contracted by $\pi$ in place of all curves, and with discrepancies computed on a log resolution as in Theorem 11.2.2.

A curve $C$ contracted by $\pi$ is proper over a field $k(t)$ with $t \in T$, and its intersection numbers are degrees over $k(t)$. When $T = \operatorname{Spec} k$ for a field $k$, an excellent surface is a normal projective surface over $k$, and $k$ need not be perfect.

**Theorem 11.2.2 (Lipman; cited).** Let $X$ be a reduced excellent noetherian scheme of dimension $2$.

1. $X$ has a resolution: a projective birational morphism $f \colon Y \to X$ with $Y$ regular, which is an isomorphism over the regular locus of $X$. For a curve $D \subset X$ the resolution can be chosen so that $f^{-1}(D) \cup \operatorname{Exc}(f)$ is a divisor with simple normal crossings (Lip78).
2. If $(X, x)$ is a rational singularity, then the class group of $\mathcal{O}_{X, x}$ is finite (Lip69). In particular $X$ is $\mathbb{Q}$-factorial at $x$.

Lean: not yet in Lean.

A klt excellent surface singularity is rational (Kol13, Chapter 2; Tan18). So klt excellent surfaces are $\mathbb{Q}$-factorial by part 2.

**Theorem 11.2.3 (the cone and contraction theorems for excellent surfaces; Tanaka; cited).** Let $(X, \Delta)$ be a pair over $T$ as in Definition 11.2.1, with $\Delta$ of coefficients in $[0, 1]$.

1. There are countably many curves $C_i$ contracted by $\pi$, with $(K_X + \Delta) \cdot C_i < 0$, such that $\overline{NE}(X/T) = \overline{NE}(X/T)_{K_X + \Delta \geq 0} + \sum_i \mathbb{R}_{\geq 0}[C_i]$, and the rays $\mathbb{R}_{\geq 0}[C_i]$ are discrete in the half-space where $K_X + \Delta$ is negative.
2. If $X$ is $\mathbb{Q}$-factorial, then every $(K_X + \Delta)$-negative extremal ray $R$ has a contraction: a projective morphism $\varphi_R \colon X \to Y$ over $T$, with $\varphi_{R*} \mathcal{O}_X = \mathcal{O}_Y$, which contracts a curve exactly when its class lies in $R$. If $\varphi_R$ is birational, then $Y$ is a $\mathbb{Q}$-factorial excellent surface and $\rho(Y/T) = \rho(X/T) - 1$.

Lean: not yet in Lean.

**Theorem 11.2.4 (the minimal model program for excellent surfaces; Tanaka; cited).** Let $(X, \Delta)$ be a pair over $T$ with $X$ $\mathbb{Q}$-factorial and $\Delta$ of coefficients in $[0, 1]$. Then every sequence of contractions of $(K + \Delta)$-negative extremal rays, $X = X_0 \to X_1 \to \cdots$, with $\Delta_{i + 1}$ the pushforward of $\Delta_i$, stops after at most $\rho(X/T)$ steps. It stops at a pair $(X_N, \Delta_N)$ with $K_{X_N} + \Delta_N$ nef over $T$, or at a Mori fibre space $X_N \to Y$ over $T$ with $\dim Y \leq 1$. If $(X, \Delta)$ is klt or lc, so is every $(X_i, \Delta_i)$.

Lean: not yet in Lean.

Over a field of characteristic $0$ this is Theorem 2.4.17 and its lc version. Over $\overline{\mathbb{F}}_p$ more is true, because the Picard groups of curves are torsion in degree $0$.

**Lemma 11.2.5 (numerically trivial line bundles on curves over $\overline{\mathbb{F}}_p$).** Let $C$ be a projective scheme of dimension $1$ over $k = \overline{\mathbb{F}}_p$, possibly reducible and non-reduced, and let $L$ be a line bundle on $C$ of degree $0$ on every irreducible component of $C$. Then $L^{\otimes a} \cong \mathcal{O}_C$ for some $a \geq 1$.

Lean: not yet in Lean.

**Theorem 11.2.6 (Keel; cited).** Let $X$ be a projective scheme over a field of characteristic $p > 0$ and $L$ a nef line bundle on $X$. The *exceptional locus* $E(L)$ is the union of the closed integral subschemes $V \subseteq X$ of positive dimension with $L^{\dim V} \cdot V = 0$, with the reduced structure. Then $L$ is semiample if and only if $L|_{E(L)}$ is semiample (Kee99).

Lean: not yet in Lean.

**Corollary 11.2.7 (Artin; nef and big line bundles over $\overline{\mathbb{F}}_p$).** Let $X$ be an integral projective surface over $\overline{\mathbb{F}}_p$ and $L$ a nef and big line bundle on $X$. Then $L$ is semiample.

Lean: not yet in Lean.

**Proposition 11.2.8 (normal surfaces over $\overline{\mathbb{F}}_p$ are $\mathbb{Q}$-factorial; Tanaka).** Let $X$ be a normal projective surface over $\overline{\mathbb{F}}_p$. Then every Weil divisor on $X$ is $\mathbb{Q}$-Cartier.

Lean: not yet in Lean.

The singularities of $X$ can be arbitrary. Over $\mathbb{C}$ the statement is false, by Example 11.2.9.

### Proof in words

Theorems 11.2.3 and 11.2.4 follow the plan of Volume 2. Tanaka proves the cone theorem with Mori's bend and break replaced by a Riemann-Roch argument on the surface, and he proves the contraction theorem without the base point free theorem. He shows that a negative definite configuration of $(K + \Delta)$-negative curves is contractible, with Artin's criterion (Theorem P5.8.16) and its extension to excellent surfaces. The program stops because $\rho$ drops at each birational step.

Lemma 11.2.5 is a statement about Picard groups. On a smooth curve over $\overline{\mathbb{F}}_p$ a line bundle of degree $0$ is a point of the Jacobian. This point is defined over a finite field, and the group of points of the Jacobian over a finite field is finite. Singular points and nilpotents change the Picard group by groups of units of finite dimensional algebras and by vector spaces over $k$, and these are torsion groups over $\overline{\mathbb{F}}_p$.

Corollary 11.2.7 follows. The curves on which $L$ has degree $0$ form the exceptional locus. $L$ is numerically trivial on it, so torsion by Lemma 11.2.5, so semiample, and Keel's theorem gives the result.

For Proposition 11.2.8, take a resolution $f \colon Y \to X$ and a Weil divisor $D$. Mumford's pullback of $D$ plus a large multiple of an ample divisor gives a nef and big line bundle $M$ on $Y$ that is trivial on the exceptional curves of $f$ and positive on all other curves. By Corollary 11.2.7, $M$ is semiample, and the morphism defined by $M$ is $f$ itself. So $M$ is the pullback of an ample Cartier divisor on $X$, and a multiple of $D$ is Cartier.

### Examples

**Example 11.2.9 (the cone over a plane cubic).** Let $E \subset \mathbb{P}^2$ be a smooth cubic over an algebraically closed field $k$ and $X \subset \mathbb{A}^3$ the affine cone over $E$, with vertex $0$. The class group of $X$ is $\operatorname{Pic}(E) / \mathbb{Z} \cdot \mathcal{O}_E(1)$. The degree gives an exact sequence
$$0 \to \operatorname{Pic}^0(E) \to \operatorname{Cl}(X) \to \mathbb{Z}/3 \to 0,$$
since $\mathcal{O}_E(1)$ has degree $3$ and no nonzero multiple of it has degree $0$. A Weil divisor on $X$ is $\mathbb{Q}$-Cartier at $0$ exactly when its class is torsion, because the local Picard group at $0$ of the cone is trivial. If $k = \overline{\mathbb{F}}_p$, then $\operatorname{Pic}^0(E) = E(k)$ is a torsion group by Lemma 11.2.5. So $\operatorname{Cl}(X)$ is torsion and $X$ is $\mathbb{Q}$-factorial, as Proposition 11.2.8 says for the projective cone. The group $\operatorname{Cl}(X)$ is infinite, so $X$ is not a rational singularity, by Theorem 11.2.2. This agrees with Theorem 4.3.20: $X$ is a simple elliptic singularity, lc and not klt. If $k = \mathbb{C}$, then $E(\mathbb{C})$ has points of infinite order, and the line through $0$ over such a point is not $\mathbb{Q}$-Cartier.

**Example 11.2.10 (Zariski's example over $\overline{\mathbb{F}}_p$).** Let $X$ be the blow-up of $\mathbb{P}^2$ at twelve distinct points $p_1, \ldots, p_{12}$ of a smooth cubic $C$, with exceptional curves $E_i$, and let $L = 4H - \sum_i E_i$, as in Example 7.2.3. The strict transform $C' \cong C$ has $C'^2 = 9 - 12 = -3$ and $L \cdot C' = 12 - 12 = 0$, and $L$ is nef and big. The restriction $L|_{C'}$ is the line bundle $\mathcal{O}_C(4H - p_1 - \cdots - p_{12})$ of degree $0$. Over $\mathbb{C}$, for general points it has infinite order, and Example 7.2.3 shows that $C'$ is in the base locus of every $|mL|$. Over $\overline{\mathbb{F}}_p$ it is torsion by Lemma 11.2.5, of some order $a$. So $L|_{C'}$ is semiample, and $L$ is semiample by Corollary 11.2.7. The morphism defined by $|maL|$ for large $m$ contracts $C'$ to a simple elliptic singularity, and the image is a normal projective surface. The vanishing theorem of Volume 7 cannot give this, because $(aL - K_X) \cdot C' = -3$ for every $a$.

**Example 11.2.11 (a regular surface that is not smooth).** Let $k$ be a field of characteristic $3$ with an element $t \notin k^3$, for example $k = \mathbb{F}_3(t)$. Let $C \subset \mathbb{P}^2_k$ be the cubic $y^2 z = x^3 + t z^3$. On the chart $z = 1$ the partial derivatives of $y^2 - x^3 - t$ are $-3x^2 = 0$ and $2y$, so the only point where $C$ is not smooth over $k$ is the closed point $P$ with ideal $(y, x^3 + t)$. Its residue field $k(t^{1/3})$ has degree $3$ over $k$. In the local ring of $C$ at $P$ the element $x^3 + t$ equals $y^2$, so the maximal ideal is generated by $y$ and $C$ is regular at $P$. On the chart $y = 1$ the equation is $z - x^3 - t z^3 = 0$, smooth at $[0 : 1 : 0]$. So $C$ is a regular projective curve with $\omega_C \cong \mathcal{O}_C$, by adjunction for a plane cubic. Over $k(t^{1/3})$ the equation becomes $y^2 = (x + t^{1/3})^3$, a cuspidal cubic, and the normalization of $C \otimes_k \bar k$ is $\mathbb{P}^1$. Section 3 studies this curve as the generic fibre of a fibration.

Let $X = C \times_k \mathbb{P}^1_k$. It is a regular excellent surface over $T = \operatorname{Spec} k$, and $X \otimes_k \bar k$ is not normal, because it is singular along a curve. $\operatorname{Pic}(X) = \operatorname{Pic}(C) \oplus \mathbb{Z}$, so $\rho(X) = 2$. The cone $\overline{NE}(X)$ is spanned by the class $f$ of the fibre over a $k$-point of $C$ and the class $s$ of $C \times \{0\}$. Here $K_X \cdot f = -2$ and $K_X \cdot s = \deg K_C = 0$. So the projection $X \to C$ is the contraction of the only $K_X$-negative extremal ray, and $X$ is a Mori fibre space over a regular curve with trivial canonical class. Theorem 11.2.4 applies to $X$ over $k$. The base change to $\bar k$ leaves the class of normal surfaces.

### Proof

*Lemma 11.2.5.* The degrees of $L$ are computed on the reduced irreducible components, so the hypothesis holds for $L|_{C_{\mathrm{red}}}$. The proof has three steps.

First let $C$ be smooth and irreducible. Then $L$ is a point of $\operatorname{Pic}^0(C)$, the group of $k$-points of the Jacobian $J$ of $C$. The curve $C$, its Jacobian and $L$ are defined over a finite field $\mathbb{F}_q$, and $L$ is in $J(\mathbb{F}_{q^r})$ for some $r$. This group is finite, because $J$ is of finite type over $\mathbb{F}_q$. So $L$ is torsion.

Next let $C$ be reduced, with normalization $\nu \colon \tilde C \to C$. Then $\tilde C$ is a disjoint union of smooth projective curves $\tilde C_i$, and $\nu^* L$ has degree $0$ on each of them, because $\nu$ is birational on every component. By the first step $(\nu^* L)^{\otimes b} \cong \mathcal{O}_{\tilde C}$ for some $b \geq 1$. The exact sequence $1 \to \mathcal{O}_C^* \to \nu_* \mathcal{O}_{\tilde C}^* \to Q \to 1$, with $Q$ supported on the finite set of singular points, gives the exact sequence
$$H^0(C, Q) \to \operatorname{Pic}(C) \to \operatorname{Pic}(\tilde C).$$
So $L^{\otimes b}$ is in the image of $H^0(C, Q) = \bigoplus_x \tilde{\mathcal{O}}_x^* / \mathcal{O}_x^*$, where $\tilde{\mathcal{O}}_x$ is the semilocal ring of $\tilde C$ over $x$. Let $\mathfrak{c}$ be the conductor of $\mathcal{O}_x \subseteq \tilde{\mathcal{O}}_x$. It is an ideal of both rings and is contained in every maximal ideal of $\tilde{\mathcal{O}}_x$, so $\tilde{\mathcal{O}}_x^* \to (\tilde{\mathcal{O}}_x / \mathfrak{c})^*$ is surjective, and its kernel $1 + \mathfrak{c}$ lies in $\mathcal{O}_x^*$. So $\tilde{\mathcal{O}}_x^* / \mathcal{O}_x^*$ is a quotient of $A^*$ for the finite dimensional $k$-algebra $A = \tilde{\mathcal{O}}_x / \mathfrak{c}$. Let $N$ be the nilradical of $A$. Then $A/N \cong k^r$, and $(A/N)^* = (k^*)^r$ is torsion, because every element of $\overline{\mathbb{F}}_p^*$ is a root of unity. The kernel $1 + N$ is torsion, because $(1 + n)^{p^s} = 1 + n^{p^s} = 1$ for $s$ large. So $A^*$ is torsion, and $L$ is torsion.

Finally let $C$ be arbitrary, with nilradical $\mathcal{N}$ and $\mathcal{N}^s = 0$. Let $C_j$ be the closed subscheme defined by $\mathcal{N}^j$, so $C_1 = C_{\mathrm{red}}$ and $C_s = C$. For $j \geq 1$ the map $a \mapsto 1 + a$ gives an exact sequence of sheaves of groups
$$0 \to \mathcal{N}^j / \mathcal{N}^{j + 1} \to \mathcal{O}_{C_{j + 1}}^* \to \mathcal{O}_{C_j}^* \to 1,$$
because $(1 + a)(1 + b) = 1 + a + b + ab$ and $ab \in \mathcal{N}^{2j} \subseteq \mathcal{N}^{j + 1}$. So the kernel of $\operatorname{Pic}(C_{j + 1}) \to \operatorname{Pic}(C_j)$ is a quotient of $H^1(C, \mathcal{N}^j / \mathcal{N}^{j + 1})$. This is a vector space over $k$, so it is killed by $p$. If $L|_{C_{\mathrm{red}}}^{\otimes a} \cong \mathcal{O}$, then by induction on $j$, $L^{\otimes a p^{s - 1}} \cong \mathcal{O}_C$. $\square$

*Corollary 11.2.7.* Since $L$ is big, $L^2 > 0$, so the only integral subschemes in $E(L)$ are curves $C$ with $L \cdot C = 0$. By Kodaira's lemma, $mL \sim A + G$ for some $m \geq 1$, an ample divisor $A$ and an effective divisor $G$. A curve with $L \cdot C = 0$ has $G \cdot C = -A \cdot C < 0$, so $C$ is a component of $G$. So $E(L)$ is a union of finitely many curves, a projective scheme of dimension at most $1$. The restriction $L|_{E(L)}$ has degree $0$ on every component, so $L|_{E(L)}^{\otimes a} \cong \mathcal{O}$ for some $a \geq 1$ by Lemma 11.2.5. A trivial line bundle is generated by global sections, so $L|_{E(L)}$ is semiample. By Theorem 11.2.6, $L$ is semiample. If $E(L)$ is empty, then $L$ is ample by the Nakai-Moishezon criterion, and semiample. $\square$

*Proposition 11.2.8.* Let $D$ be a Weil divisor on $X$ and $H$ a very ample divisor. Let $f \colon Y \to X$ be a resolution, with exceptional curves $E_1, \ldots, E_r$. Their intersection matrix is negative definite (Theorem P5.8.16 and the facts before it). Mumford's pullback $f^* D$ of Definition 2.3.1 is the $\mathbb{Q}$-divisor $f^{-1}_* D + \sum_i a_i E_i$ with $f^* D \cdot E_j = 0$ for all $j$. The pullback of an effective divisor is effective, by negative definiteness, and $f^* D \cdot C = D \cdot f_* C$ for every curve $C$ on $Y$, by Theorem 2.3.4.

By Serre's theorem, the reflexive sheaf $\mathcal{O}_X(D + nH)$ is generated by global sections for some $n \geq 1$. For a curve $C \subset Y$ that is not exceptional, choose a section whose divisor $G \sim D + nH$ does not contain $f(C)$. Then $f^* G$ is effective and does not contain $C$, so $(D + nH) \cdot f_* C = f^* G \cdot C \geq 0$. Let $m \geq 1$ be such that $M = m f^*(D + (n + 1)H)$ has integral coefficients. Then $M$ is a Cartier divisor on the regular surface $Y$, and

1. $M \cdot E_j = 0$ for every $j$;
2. $M \cdot C \geq m H \cdot f_* C > 0$ for every curve $C$ that is not exceptional;
3. $M^2 \geq m^2 (f^* H)^2 = m^2 H^2 > 0$, because $M$ is the sum of the nef divisors $m f^*(D + nH)$ and $m f^* H$.

So $M$ is nef and big, and by Corollary 11.2.7 some multiple $kM$ is base point free. Let $g \colon Y \to Z$ be the Stein factorization of the morphism defined by $|kM|$. Then $Z$ is a normal projective surface, $kM \sim g^* A$ with $A$ ample on $Z$, and by parts 1 and 2 the curves contracted by $g$ are exactly $E_1, \ldots, E_r$.

The rational map $h = g \circ f^{-1} \colon X \dashrightarrow Z$ is an isomorphism. Let $\Gamma \subset X \times Z$ be the image of $(f, g) \colon Y \to X \times Z$. A fibre of $f$ is a point or a connected union of exceptional curves, and $g$ maps it to a point. So the projection $\Gamma \to X$ is finite and birational, hence an isomorphism by Zariski's main theorem, because $X$ is normal. So $h$ is a morphism, and by the same argument with $f$ and $g$ exchanged, $h^{-1}$ is a morphism. Identify $Z$ with $X$. Then $g = f$, and $kM \sim f^* A$ as divisors on $Y$. Pushing forward, $km(D + (n + 1)H) \sim A$ as Weil divisors on $X$. So $kmD \sim A - km(n + 1)H$ is Cartier. $\square$

### Exercises

1. (A) In Example 11.2.9 show that $\operatorname{Cl}(X) \cong \operatorname{Pic}(E) / \mathbb{Z} \cdot \mathcal{O}_E(1)$, with the line over $e \in E$ mapping to $\mathcal{O}_E(e)$, and find the order of the class of the line over a flex.
2. (A) Let $C$ be a nodal plane cubic over an algebraically closed field $k$. Show that the line bundles of degree $0$ on $C$ form a group isomorphic to $k^*$. Deduce that Lemma 11.2.5 holds for $C$ exactly when every element of $k^*$ is a root of unity.
3. (B) Let $C$ be a cuspidal plane cubic over an algebraically closed field $k$ of characteristic $p$. Show that the line bundles of degree $0$ on $C$ form a group isomorphic to $(k, +)$, so that each of them is killed by $p$, over every such $k$.
4. (B) Show that a torsion line bundle on a projective scheme is semiample, and that a semiample line bundle of degree $0$ on every component of a curve is torsion. Conclude that Lemma 11.2.5 says that numerically trivial line bundles on curves over $\overline{\mathbb{F}}_p$ are semiample.
5. (B) In Example 11.2.10 assume that $\mathcal{O}_C(4H - \sum_i p_i)$ has order exactly $a$. Show that $C'$ is not in the base locus of $|aL|$. Check that $K_X = -C'$, use the exact sequence $0 \to \mathcal{O}_X(K_X + aL) \to \mathcal{O}_X(aL) \to \mathcal{O}_{C'} \to 0$, and assume the vanishing of $H^1(X, \mathcal{O}_X(K_X + aL))$, which holds on rational surfaces for nef and big $L$.
6. (C) Let $X$ be the projective cone over a smooth plane cubic over $\mathbb{C}$ and $f \colon Y \to X$ the blow-up of the vertex. Follow the proof of Proposition 11.2.8 for a line $D$ through the vertex over a point of infinite order, and find the first step that fails.

### Lean

None of the statements of this section is in Lean.

### Notes and history

Mumford defined the intersection pairing on a normal surface and proved the negative definiteness of the exceptional curves of a resolution (Mum61). Artin proved the contractibility criterion and the rationality criterion for surface singularities, and he showed that a nef and big line bundle on a surface over a finite field is semiample (Art66 and its predecessor). Lipman proved resolution for excellent surfaces and the finiteness of the class group of a rational singularity (Lip69, Lip78). Keel proved Theorem 11.2.6 and drew the consequences over $\overline{\mathbb{F}}_p$ (Kee99). Tanaka proved the minimal model program for log surfaces in positive characteristic, with Proposition 11.2.8 (Tan14), and extended the cone theorem, the contraction theorem and the program to excellent surfaces (Tan18). Kollár's book treats the singularities of excellent surfaces (Kol13, Chapter 2).
