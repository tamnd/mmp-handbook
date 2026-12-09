---
title: Tori, characters and one-parameter subgroups
nodes: []
sources: [CLS11, Ful93]
reads_with: [CLS11:ch1, Ful93:1.1]
requires: [P8.6, 3.1]
level: core
kind: background
status: drafted
drafted_by: writer@claude-opus-5-5
reviewed_by: []
---
## Tori, characters and one-parameter subgroups

A toric variety contains a torus as a dense open set, and the torus acts on it. This section answers the question: how do the two lattices of a torus, its characters and its one-parameter subgroups, describe the torus and the simplest toric varieties, the closures of a torus in affine space?

### A worked example

Let $N = M = \mathbb{Z}^2$ and $\mathcal{A} = \{(2,0), (1,1), (0,2)\}$. In the coordinates $(s, t)$ of $T_N = (k^*)^2$, the map of Definition 3.2.4 is

$$\Phi_{\mathcal{A}}(s, t) = (s^2, st, t^2).$$

*The equation.* Write $x, y, z$ for the coordinates of $\mathbb{A}^3$. The relation $(2,0) + (0,2) = 2 \cdot (1,1)$ puts $xz - y^2$ into the ideal of $Y_{\mathcal{A}}$. The ring $k[x, y, z]/(xz - y^2)$ is a domain of dimension 2, and it maps onto $k[\mathbb{N}\mathcal{A}]$, a domain of dimension 2 by part 1 of Proposition 3.2.5. A surjection of domains of the same finite dimension is an isomorphism, so the ideal is $(xz - y^2)$, and $Y_{\mathcal{A}}$ is again the quadric cone of Example 3.2.7.

*The semigroup and the group.* A point $(a, b) \in \mathbb{N}^2$ with $a + b$ even lies in $\mathbb{N}\mathcal{A}$: if $a$ and $b$ are even it is $\frac a2 (2,0) + \frac b2 (0,2)$, and if both are odd it is $(1,1) + \frac{a-1}2 (2,0) + \frac{b-1}2 (0,2)$. So $\mathbb{N}\mathcal{A} = \{(a,b) \in \mathbb{N}^2 : a + b \text{ even}\}$, and $\mathbb{Z}\mathcal{A} = \{(a, b) \in \mathbb{Z}^2 : a + b \text{ even}\}$, a sublattice of index 2 with the basis $(1,1), (2,0)$: indeed $(a, b) = b (1,1) + \frac{a - b}2 (2,0)$.

*The torus.* By Proposition 3.2.5 the torus of $Y_{\mathcal{A}}$ is $T' = \operatorname{Spec} k[\mathbb{Z}\mathcal{A}]$, the open set $\{xz \neq 0\}$, on which also $y \neq 0$ since $y^2 = xz$. The map $\Phi_{\mathcal{A}} \colon T_N \to T'$ is onto: for $(x, y, z)$ with $xz = y^2 \neq 0$, take $s$ with $s^2 = x$ and $t = y/s$, and then $t^2 = y^2/x = z$. If $\operatorname{char} k \neq 2$, its kernel is $\{(s,t) : s^2 = st = t^2 = 1\} = \{(1,1), (-1,-1)\}$. So $\Phi_{\mathcal{A}}$ is the quotient by $\pm 1$, and it is the map of Example 3.2.15 for $n = 2$: the functions on $\mathbb{A}^2$ that are invariant under $(s, t) \mapsto (-s, -t)$ are spanned by the monomials of even degree, which $s^2$, $st$ and $t^2$ generate.

*One-parameter subgroups.* The one-parameter subgroups of $T'$ form the lattice $N'$ dual to $\mathbb{Z}\mathcal{A}$: the $u = (p, q) \in \mathbb{Q}^2$ with $\langle (2, 0), u \rangle = 2p$ and $\langle (1,1), u \rangle = p + q$ in $\mathbb{Z}$. So $N' = \mathbb{Z}^2 + \mathbb{Z} (\frac12, \frac12)$, and it contains $N$ with index 2. For $u = (\frac12, \frac12)$ the three coordinates of $\lambda^u(t)$ are $t^{\langle m, u \rangle} = t$ for $m \in \mathcal{A}$, so $\lambda^u(t) = (t, t, t)$, and its limit at $t = 0$ is the vertex. It is not the image of a one-parameter subgroup of $T_N$, which would be $(t^{2a}, t^{a+b}, t^{2b})$ with $a, b \in \mathbb{Z}$. For $u = (\frac12, -\frac12)$, $\lambda^u(t) = (t, 1, t^{-1})$ has no limit in $Y_{\mathcal{A}}$, since its last coordinate is unbounded. Section 3 explains which $u$ have a limit: those in a cone.

### Statement

**Definition 3.2.1 (torus, characters, one-parameter subgroups).** Let $N \cong \mathbb{Z}^n$ be a lattice and $M = \operatorname{Hom}(N, \mathbb{Z})$. The *torus* of $N$ is the affine group variety $T_N = \operatorname{Spec} k[M]$, where $k[M] = \bigoplus_{m \in M} k \chi^m$ is the group algebra with $\chi^m \chi^{m'} = \chi^{m + m'}$. A choice of basis gives $k[M] = k[x_1^{\pm 1}, \dots, x_n^{\pm 1}]$ and $T_N \cong (k^*)^n$. A *character* of $T_N$ is a morphism of algebraic groups $T_N \to k^*$, and a *one-parameter subgroup* is a morphism of algebraic groups $k^* \to T_N$. For $m \in M$ the function $\chi^m$ is a character. For $u \in N$ let $\lambda^u \colon k^* \to T_N$ be the morphism with $\chi^m(\lambda^u(t)) = t^{\langle m, u \rangle}$.

**Proposition 3.2.2 (the two lattices).** The maps $m \mapsto \chi^m$ and $u \mapsto \lambda^u$ are isomorphisms of groups from $M$ to the characters of $T_N$ and from $N$ to the one-parameter subgroups of $T_N$. For $m \in M$ and $u \in N$ the composite $\chi^m \circ \lambda^u$ is the character $t \mapsto t^{\langle m, u \rangle}$ of $k^*$. Also $T_N = N \otimes_{\mathbb{Z}} k^*$, with $u \otimes t = \lambda^u(t)$.

Lean: not yet in Lean.

**Definition 3.2.3 (toric variety).** A *toric variety* is a variety $X$ with an open subset isomorphic to a torus $T_N$, such that the action of $T_N$ on itself by multiplication extends to an algebraic action $T_N \times X \to X$. It is *affine* when $X$ is affine.

**Definition 3.2.4 (the variety of a set of characters).** Let $\mathcal{A} = \{m_1, \dots, m_s\} \subset M$ be a finite set. Let $\Phi_{\mathcal{A}} \colon T_N \to k^s$ be the morphism $t \mapsto (\chi^{m_1}(t), \dots, \chi^{m_s}(t))$. The variety $Y_{\mathcal{A}}$ is the Zariski closure of the image of $\Phi_{\mathcal{A}}$ in $\mathbb{A}^s$.

**Proposition 3.2.5 (affine toric varieties from semigroups).** Let $\mathcal{A} \subset M$ be finite, let $\mathbb{N}\mathcal{A}$ be the semigroup that it generates and $\mathbb{Z}\mathcal{A}$ the group that it generates.

1. $Y_{\mathcal{A}}$ is an affine toric variety. Its coordinate ring is the semigroup algebra $k[\mathbb{N}\mathcal{A}] \subset k[M]$, its torus is the torus with character lattice $\mathbb{Z}\mathcal{A}$, and its dimension is the rank of $\mathbb{Z}\mathcal{A}$.
2. The ideal of $Y_{\mathcal{A}}$ in $k[x_1, \dots, x_s]$ is spanned by the binomials $x^\alpha - x^\beta$ with $\alpha, \beta \in \mathbb{N}^s$ and $\sum_i \alpha_i m_i = \sum_i \beta_i m_i$.
3. Every affine toric variety is isomorphic to some $Y_{\mathcal{A}}$, and so to $\operatorname{Spec} k[S]$ for a finitely generated semigroup $S$ in a lattice that $S$ generates as a group.

Lean: not yet in Lean.

### Proof in words

A character is a unit of $k[M]$ that is compatible with the group law. The units of a Laurent polynomial ring are the monomials $c \chi^m$ with $c \in k^*$, because the product of two Laurent polynomials has as leading and trailing terms the products of the leading and trailing terms, for any monomial order. Compatibility with the group law means $\chi(1) = 1$, so $c = 1$. The same argument for $k[t^{\pm 1}]$ shows that a one-parameter subgroup is given by $n$ integers, which form a vector $u \in N$.

For Proposition 3.2.5, the map $k[x_1, \dots, x_s] \to k[M]$, $x_i \mapsto \chi^{m_i}$, is the comorphism of $\Phi_{\mathcal{A}}$. Its image is $k[\mathbb{N}\mathcal{A}]$, and its kernel is the ideal of the closure of the image, which is $Y_{\mathcal{A}}$. The kernel is spanned by binomials because $k[M]$ is graded by $M$ with one-dimensional pieces: a polynomial maps to zero exactly when the coefficients of the monomials of each degree $m \in M$ sum to zero. The torus $T' = \operatorname{Spec} k[\mathbb{Z}\mathcal{A}]$ is the image of $\Phi_{\mathcal{A}}$, it is the open set of $Y_{\mathcal{A}}$ where all $x_i$ are nonzero, and its multiplication extends to $Y_{\mathcal{A}}$ through the comorphism $\chi^m \mapsto \chi^m \otimes \chi^m$. Part 3 is cited without proof (Cox-Little-Schenck, Chapter 1): a finite set of eigenfunctions of the torus that generates the coordinate ring gives the embedding.

### Examples

**Example 3.2.6 (affine space and the torus).** For $\mathcal{A} = \{e_1^*, \dots, e_n^*\}$ the semigroup is $\mathbb{N}^n$ and $Y_{\mathcal{A}} = \mathbb{A}^n$. For $\mathcal{A} = \{\pm e_1^*, \dots, \pm e_n^*\}$, $Y_{\mathcal{A}}$ is the closed subvariety $x_i y_i = 1$ of $\mathbb{A}^{2n}$, which is the torus $(k^*)^n$ itself. For $u = (a_1, \dots, a_n) \in N$ the one-parameter subgroup is $\lambda^u(t) = (t^{a_1}, \dots, t^{a_n})$.

**Example 3.2.7 (the quadric cone).** Let $M = \mathbb{Z}^2$ and $\mathcal{A} = \{(1,0), (1,1), (1,2)\}$. Then $\Phi_{\mathcal{A}}(s, t) = (s, st, st^2)$, and the only relation is $(1,0) + (1,2) = 2 \cdot (1,1)$. So $Y_{\mathcal{A}}$ is the quadric cone $xz = y^2$ in $\mathbb{A}^3$. The group $\mathbb{Z}\mathcal{A}$ is all of $\mathbb{Z}^2$, so the torus is $(k^*)^2$, embedded as the set $xyz \neq 0$. More generally, $\mathcal{A} = \{(1, j) : 0 \le j \le n\}$ gives the cone over the rational normal curve of degree $n$ in $\mathbb{A}^{n+1}$. Its ideal is generated by the $2 \times 2$ minors of the matrix with rows $(x_0, \dots, x_{n-1})$ and $(x_1, \dots, x_n)$. Section 2 shows that this is the affine toric variety of the cone $\sigma_n$ of Example 3.1.6.

**Example 3.2.8 (the cuspidal cubic is toric and not normal).** Let $M = \mathbb{Z}$ and $\mathcal{A} = \{2, 3\}$. Then $\Phi_{\mathcal{A}}(t) = (t^2, t^3)$ and $Y_{\mathcal{A}}$ is the cuspidal cubic $y^2 = x^3$. Its coordinate ring is $k[t^2, t^3]$, and $\mathbb{N}\mathcal{A} = \{0, 2, 3, 4, \dots\}$. The element $t = t^3 / t^2$ of the fraction field is integral over $k[t^2, t^3]$, as a root of $T^2 - t^2$, and it is not in the ring. So $Y_{\mathcal{A}}$ is a toric variety that is not normal. The failure is that $\mathbb{N}\mathcal{A}$ is not saturated in $\mathbb{Z}\mathcal{A} = \mathbb{Z}$: the element $1$ has the multiple $2 \in \mathbb{N}\mathcal{A}$ but is not in $\mathbb{N}\mathcal{A}$. The toric varieties of fans are normal, and they never have this kind of singularity.

**Example 3.2.9 (the lattice of the torus can change).** Let $M = \mathbb{Z}$ and $\mathcal{A} = \{2\}$. Then $Y_{\mathcal{A}} = \mathbb{A}^1$, but its torus has character lattice $2\mathbb{Z}$, not $\mathbb{Z}$. The map $\Phi_{\mathcal{A}} \colon k^* \to k^*$ is $t \mapsto t^2$, which is not an isomorphism: in characteristic not 2 it has kernel $\{\pm 1\}$, and in characteristic 2 it is bijective on points but its comorphism $k[s^{\pm 1}] \to k[t^{\pm 1}]$, $s \mapsto t^2$, is not surjective. This is why part 1 of Proposition 3.2.5 names the lattice $\mathbb{Z}\mathcal{A}$.

### Exercises

1. (A) Find the binomial ideal of $Y_{\mathcal{A}}$ for $\mathcal{A} = \{(1,0), (1,1), (1,2), (1,3)\}$, and check that it is generated by three quadrics.
2. (A) Show that $\chi^m \circ \lambda^u$ is $t \mapsto t^{\langle m, u \rangle}$, and that $\lambda^u$ is injective if and only if $u$ is primitive or, in characteristic $p > 0$, $u$ is $p^e$ times a primitive vector.
3. (B) Prove that the units of $k[x_1^{\pm 1}, \dots, x_n^{\pm 1}]$ are the elements $c x^a$ with $c \in k^*$ and $a \in \mathbb{Z}^n$.
4. (B) Let $\mathcal{A} = \{3, 5\} \subset \mathbb{Z}$. Find the equation of $Y_{\mathcal{A}}$, show that it is not normal, and show that its normalization is $\mathbb{A}^1 = \operatorname{Spec} k[t]$.
5. (A) Let $\mathcal{A} = \{(1,0), (0,1), (1,1)\} \subset \mathbb{Z}^2$. Show that $Y_{\mathcal{A}}$ is the surface $z = xy$ in $\mathbb{A}^3$ and that the projection $(x, y, z) \mapsto (x, y)$ is an isomorphism $Y_{\mathcal{A}} \to \mathbb{A}^2$. Hint: use the relation $(1,0) + (0,1) = (1,1)$ and the argument of the worked example. Answer: the ideal is $(z - xy)$, and the inverse of the projection is $(x, y) \mapsto (x, y, xy)$. So two different sets $\mathcal{A}$ can give the same variety.
6. (B) Let $\mathcal{A}' = \{(1,0), (1,1), (1,2)\}$ be the set of Example 3.2.7 and $\mathcal{A}$ the set of the worked example. Find the linear map $L \colon \mathbb{Z}^2 \to \mathbb{Z}^2$ with $L(1,0) = (2,0)$, $L(1,1) = (1,1)$ and $L(1,2) = (0,2)$, and show that it is an isomorphism of $\mathbb{Z}^2$ onto $\mathbb{Z}\mathcal{A}$. Hint: the first two conditions fix $L$. Answer: $L(a, b) = (2a - b, b)$, of determinant 2. Its image consists of the $(c, d)$ with $c + d = 2a$ even, and $(c, d)$ comes from $a = \frac{c+d}2$, $b = d$. So $Y_{\mathcal{A}'} = Y_{\mathcal{A}}$ is the quadric cone, with the tori $T_{N}$ for $\mathcal{A}'$ and $T'$ for $\mathcal{A}$ identified by $L$.

### Lean

- Status: the Lean library works with the lattice $\mathbb{Z}^n$ inside $\mathbb{R}^n$ (`MinimalModel.Toric.NR`, `MinimalModel.Toric.toNR`, in `MinimalModel/Toric/Fan.lean`). The ring $k[M]$ is the Mathlib monoid algebra `AddMonoidAlgebra k (Fin n → ℤ)` (`AddMonoidAlgebra` is in `Mathlib/Algebra/MonoidAlgebra/Defs.lean`), and the torus $T_N = \operatorname{Spec} k[M]$ is the chart `MinimalModel.Toric.affineToric k ⊥` of the zero cone (in `MinimalModel/Toric/Chart.lean`), named `MinimalModel.Toric.Fan.torusCone` inside a fan (in `MinimalModel/Toric/ToricVarietyIntegral.lean`). That $k[M]$ is the polynomial ring with the product of the variables inverted is `MinimalModel.Toric.isLocalization_away_natToDualMonoidBot`, and that the torus has dimension $n$ is `MinimalModel.Toric.trdeg_fractionRing_dualMonoid_bot` (both in `MinimalModel/Toric/ToricVarietyDimension.lean`). The one-parameter subgroup $\lambda^u$ appears as a point over the field of Laurent series: `MinimalModel.Toric.oneParamHom` is the map $\chi^m \mapsto t^{\langle m, u \rangle}$ into $k((t))$, and `MinimalModel.Toric.Fan.oneParamPoint` is the point $\lambda^u(t)$ of $X_\Sigma$ (both in `MinimalModel/Toric/Complete.lean`). Proposition 3.2.2, Proposition 3.2.5 and the varieties $Y_{\mathcal{A}}$ are not yet in Lean.
- Fidelity: in Lean the lattice $N$ is $\mathbb{Z}^n$ with its standard basis, and $M$ is the same $\mathbb{Z}^n$ with the pairing $\langle m, u \rangle = \sum_i m_i u_i$. A change of lattice as in Example 3.2.9 or in the worked example has to be written as a change of coordinates. The torus is a scheme, and its group law is not yet formalized.
- No node of the map covers this section.

### Notes and history

The name "toric variety" comes from the torus $T_N$, which is called an algebraic torus because $(\mathbb{C}^*)^n$ retracts onto the compact torus $(S^1)^n$. The first systematic treatments are Demazure (1970), who used fans to study the Cremona group, and Kempf, Knudsen, Mumford and Saint-Donat (1973), who used them for toroidal embeddings and semistable reduction. The varieties $Y_{\mathcal{A}}$ and their binomial ideals are the subject of Sturmfels, *Gröbner bases and convex polytopes*, and of Cox-Little-Schenck, Chapter 1. Some authors require a toric variety to be normal; this handbook does not, so that the cuspidal cubic of Example 3.2.8 is an example.
