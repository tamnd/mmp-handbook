---
title: The homotopy category and triangles
nodes: []
sources: [Wei94, Ver96, Stacks]
reads_with: [Wei94:ch10]
requires: [P2.2, P2.3]
level: prereq
kind: theorem
status: drafted
drafted_by: writer@claude-opus-5-5
reviewed_by: []
---
## The homotopy category and triangles

This section answers the question: how are complexes built from simpler ones by cones, and how does a triangle compute the cohomology of what it builds? It starts with the Koszul complex of $x$ and $y$, a free resolution of the origin of the plane, built as a cone of a cone.

### A worked example

Let $A = k[x, y]$ for a field $k$, and let $C = \operatorname{Cone}(x: A \to A)$, the cone (Definition P2.8.2 below) of multiplication by $x$ on the complex $A$ in degree $0$. Its terms are $C^{-1} = A$ and $C^0 = A$, with differential $d(a) = x a$. So $H^{-1}(C) = 0$, since $x$ is a nonzerodivisor, and $H^0(C) = A/(x) \cong k[y]$. Multiplication by $y$ commutes with $d$, so it is a map of complexes $y: C \to C$. Its cone $K = \operatorname{Cone}(y: C \to C)$ has $K^n = C^{n+1} \oplus C^n$, that is,
$$K^{-2} = A, \qquad K^{-1} = A \oplus A, \qquad K^0 = A,$$
and the rule $d(c, c') = (-d c, \ y c + d c')$ gives
$$d^{-2}(a) = (-x a, \ y a), \qquad d^{-1}(a, b) = y a + x b.$$
Indeed $d^{-1} d^{-2}(a) = -y x a + x y a = 0$. This is the Koszul complex of $x$ and $y$.

The standard triangle $C \xrightarrow{y} C \to K \to C[1]$ gives, by Proposition P2.8.4 below, the exact sequence
$$H^{-1}(C) \to H^{-1}(K) \to H^0(C) \xrightarrow{y} H^0(C) \to H^0(K) \to H^1(C).$$
The two outer terms are $0$. On $H^0(C) = k[y]$ the middle map is multiplication by $y$, which is injective with cokernel $k[y]/(y) = k$. So $H^{-1}(K) = 0$ and $H^0(K) = k$. In degree $-2$ the sequence $H^{-2}(C) \to H^{-2}(K) \to H^{-1}(C)$ has both ends $0$, so $H^{-2}(K) = 0$. So $K$ is a free resolution of $k = A/(x, y)$, the ring of functions on the origin of $\mathbb{A}^2$. No kernel in $K$ itself was computed: the triangle reduced everything to the facts that $x$ is a nonzerodivisor on $A$ and $y$ is a nonzerodivisor on $A/(x)$. The same complex resolves $k$ in Exercise 3 of Section 8.3 and computes $R\operatorname{Hom}_A(k, A)$ in the worked example of Section 8.3. Exercise 8 shows what goes wrong when the second element is $x$ again.

### Statement

Let $\mathcal{A}$ be an abelian category and $\mathsf{C}(\mathcal{A})$ its category of complexes, indexed by $\mathbb{Z}$, with cohomological differentials. Homotopic maps induce the same maps on cohomology (Proposition P2.3.4). So the first step is to identify them.

**Definition P2.8.1 (homotopy category).** The *homotopy category* $K(\mathcal{A})$ has the complexes in $\mathcal{A}$ as objects, and
$$\operatorname{Hom}_{K(\mathcal{A})}(K^\bullet, L^\bullet) = \operatorname{Hom}_{\mathsf{C}(\mathcal{A})}(K^\bullet, L^\bullet)/\{\text{maps homotopic to } 0\}.$$
The full subcategories $K^+(\mathcal{A})$, $K^-(\mathcal{A})$ and $K^b(\mathcal{A})$ consist of the complexes with $K^n = 0$ for $n \ll 0$, for $n \gg 0$, and for $|n| \gg 0$. The *shift* of a complex is $K[1]^n = K^{n+1}$, with differential $-d_K$, and $K[m]$ is the $m$-fold shift. For an object $A$, $A[m]$ is the complex with $A$ in degree $-m$ and $0$ elsewhere.

Lean: Mathlib `HomotopyCategory`, with the quotient functor `HomotopyCategory.quotient` and the cohomology functors `HomotopyCategory.homologyFunctor`.

**Definition P2.8.2 (mapping cone and triangles).** Let $f: K^\bullet \to L^\bullet$ be a map of complexes. The *mapping cone* of $f$ is the complex
$$\operatorname{Cone}(f)^n = K^{n+1} \oplus L^n, \qquad d(k, l) = (-d k, \ f(k) + d l),$$
as in Exercise 4 of Section 3.1. It comes with the maps $\iota: L \to \operatorname{Cone}(f)$, $\iota(l) = (0, l)$, and $\pi: \operatorname{Cone}(f) \to K[1]$, $\pi(k, l) = k$. A *triangle* in $K(\mathcal{A})$ is a diagram $X \to Y \to Z \to X[1]$. The *standard triangle* of $f$ is $K \xrightarrow{f} L \xrightarrow{\iota} \operatorname{Cone}(f) \xrightarrow{\pi} K[1]$. A triangle is *distinguished* if it is isomorphic in $K(\mathcal{A})$ to a standard triangle.

Lean: Mathlib `CochainComplex.mappingCone`, with the standard triangles `CochainComplex.mappingCone.triangle` and `CochainComplex.mappingCone.triangleh`; triangles are `CategoryTheory.Pretriangulated.Triangle`.

**Theorem P2.8.3 ($K(\mathcal{A})$ is triangulated).** The category $K(\mathcal{A})$ is additive, the shift is an additive automorphism, and the distinguished triangles satisfy:

1. (TR1) Every map $f: X \to Y$ lies in a distinguished triangle $X \to Y \to Z \to X[1]$. The triangle $X \xrightarrow{1} X \to 0 \to X[1]$ is distinguished, and a triangle isomorphic to a distinguished triangle is distinguished.
2. (TR2) A triangle $X \xrightarrow{f} Y \xrightarrow{g} Z \xrightarrow{h} X[1]$ is distinguished if and only if its rotation $Y \xrightarrow{g} Z \xrightarrow{h} X[1] \xrightarrow{-f[1]} Y[1]$ is distinguished.
3. (TR3) A commutative square between the first two terms of two distinguished triangles extends, not uniquely, to a map of triangles.
4. (TR4) The octahedral axiom: for maps $X \xrightarrow{f} Y \xrightarrow{g} Z$, the cones of $f$, $g f$ and $g$ fit in a distinguished triangle $\operatorname{Cone}(f) \to \operatorname{Cone}(g f) \to \operatorname{Cone}(g) \to \operatorname{Cone}(f)[1]$, compatible with the given maps.

An additive category with a shift and a class of triangles with these properties is a *triangulated category*. The subcategories $K^+$, $K^-$ and $K^b$ are triangulated in the same way.

Lean: Mathlib `CategoryTheory.Pretriangulated` for TR1 to TR3 and `CategoryTheory.IsTriangulated` for TR4, with instances for `HomotopyCategory` on cochain complexes indexed by $\mathbb{Z}$.

**Proposition P2.8.4 (the long exact sequence of a triangle).** Let $X \xrightarrow{f} Y \xrightarrow{g} Z \xrightarrow{h} X[1]$ be a distinguished triangle in $K(\mathcal{A})$. Then the sequence
$$\cdots \to H^n(X) \xrightarrow{H^n(f)} H^n(Y) \xrightarrow{H^n(g)} H^n(Z) \xrightarrow{H^n(h)} H^{n+1}(X) \xrightarrow{H^{n+1}(f)} H^{n+1}(Y) \to \cdots$$
is exact. In particular a map $f$ is a quasi-isomorphism if and only if $\operatorname{Cone}(f)$ is exact. Also, for every object $W$ the sequences of abelian groups obtained by applying $\operatorname{Hom}_{K(\mathcal{A})}(W, -)$ and $\operatorname{Hom}_{K(\mathcal{A})}(-, W)$ to the triangle and its rotations are exact.

Lean: Mathlib proves the long exact sequence of cohomology for triangles in the derived category through `DerivedCategory.homologyFunctor`; the statement for $K(\mathcal{A})$ in this form is not in Lean as stated.

### Proof in words

Homotopy is compatible with sums and composition, so $K(\mathcal{A})$ is additive. The standard triangle sits in a short exact sequence of complexes $0 \to L \to \operatorname{Cone}(f) \to K[1] \to 0$ that splits in each degree. Its long exact sequence of cohomology has connecting map $H(f)$, which gives the long exact sequence of the triangle. The rotation axiom comes from an explicit homotopy equivalence between the cone of $\iota$ and $K[1]$. The extension axiom TR3 is a matrix formula, and the octahedral axiom is a longer computation with cones of the same kind.

### Examples

**Example P2.8.5 (contractible complexes are zero).** The complex $0 \to A \xrightarrow{1} A \to 0$, with $A$ in degrees $0$ and $1$, is contractible: the homotopy $h^1 = 1: A \to A$ gives $1 = d h + h d$. So it is isomorphic to $0$ in $K(\mathcal{A})$. More generally, $\operatorname{Cone}(1_K)$ is contractible for every complex $K$, which is the statement that $K \xrightarrow{1} K \to 0 \to K[1]$ is distinguished.

**Example P2.8.6 (the cone of multiplication by $n$).** Let $f = n: \mathbb{Z} \to \mathbb{Z}$, a map of complexes concentrated in degree $0$. Then $\operatorname{Cone}(f)$ is the complex $\mathbb{Z} \xrightarrow{n} \mathbb{Z}$ in degrees $-1$ and $0$. Its cohomology is $\mathbb{Z}/n$ in degree $0$, and the long exact sequence of the triangle is $0 \to \mathbb{Z} \xrightarrow{n} \mathbb{Z} \to \mathbb{Z}/n \to 0$. The cone is the complex $K$ of Example P2.3.6, shifted by one, and it is not isomorphic in $K(\mathsf{Ab})$ to $\mathbb{Z}/n$ in degree $0$, since a map of complexes from $\mathbb{Z}/n$ to $\mathbb{Z}$ is $0$. Section 8.2 inverts the quasi-isomorphism $\operatorname{Cone}(f) \to \mathbb{Z}/n$.

**Example P2.8.7 (short exact sequences need not give triangles in $K(\mathcal{A})$).** The sequence $0 \to \mathbb{Z} \xrightarrow{2} \mathbb{Z} \to \mathbb{Z}/2 \to 0$, with each term a complex in degree $0$, does not come from a distinguished triangle $\mathbb{Z} \to \mathbb{Z} \to \mathbb{Z}/2 \to \mathbb{Z}[1]$ in $K(\mathsf{Ab})$. The only map $\mathbb{Z}/2 \to \mathbb{Z}[1]$ of complexes is $0$, and a distinguished triangle with third map $0$ splits (Exercise 4), while $\mathbb{Z}$ is not $\mathbb{Z} \oplus \mathbb{Z}/2$. A short exact sequence that splits in each degree does give a triangle (Exercise 5). In the derived category every short exact sequence gives a triangle, and the third map is the extension class (Section 8.2).

### Proof

*Theorem P2.8.3.* If $f \simeq f'$ by $h$ and $g: L \to M$, then $g f \simeq g f'$ by $g h$, and similarly on the other side. Sums of null homotopic maps are null homotopic. So composition is well defined on homotopy classes, and $K(\mathcal{A})$ is additive with the direct sum of complexes. The shift is a functor, since a homotopy $h$ for $f$ gives the homotopy $-h$ for $f[1]$ with the shifted differentials, and $[1]$ has inverse $[-1]$.

TR1. The standard triangle of $f$ contains $f$. The cone of $1_X$ is contractible: $h(k, l) = (l, 0)$, from $\operatorname{Cone}(1_X)^n$ to $\operatorname{Cone}(1_X)^{n-1}$, satisfies $d h + h d = 1$, since $d h(k, l) = (-d l, l)$ and $h d(k, l) = (k + d l, 0)$. So $X \to X \to 0 \to X[1]$ is isomorphic to the standard triangle of $1_X$. The last claim is part of the definition.

TR2. It suffices to treat a standard triangle and to show one direction. The other direction follows by rotating three times, since the triple rotation is the triangle shifted by $[1]$ with all signs changed, which is isomorphic to it through the map $-1$ on one term. Let $f: K \to L$ and consider $\iota: L \to C = \operatorname{Cone}(f)$. Then $\operatorname{Cone}(\iota)^n = L^{n+1} \oplus K^{n+1} \oplus L^n$ with $d(l', k, l) = (-d l', -d k, f(k) + d l + l')$. Define
$$\alpha: \operatorname{Cone}(\iota) \to K[1], \ \alpha(l', k, l) = k, \qquad \beta: K[1] \to \operatorname{Cone}(\iota), \ \beta(k) = (-f(k), k, 0).$$
Both are maps of complexes: $\alpha d(l', k, l) = -d k = d_{K[1]} \alpha(l', k, l)$, and $d \beta(k) = (f(d k), -d k, 0) = \beta(-d k)$. Then $\alpha \beta = 1$, and $1 - \beta \alpha$ sends $(l', k, l)$ to $(l' + f(k), 0, l)$. With $h(l', k, l) = (l, 0, 0)$,
$$d h(l', k, l) + h d(l', k, l) = (-d l, 0, l) + (f(k) + d l + l', 0, 0) = (l' + f(k), 0, l).$$
So $\beta \alpha \simeq 1$, and $\alpha$ is an isomorphism in $K(\mathcal{A})$. Under $\alpha$, the map $C \to \operatorname{Cone}(\iota)$, $(k, l) \mapsto (0, k, l)$, becomes $\pi$, and the map $\operatorname{Cone}(\iota) \to L[1]$, $(l', k, l) \mapsto l'$, composed with $\beta$, becomes $-f$. So the standard triangle of $\iota$ is isomorphic to $L \xrightarrow{\iota} C \xrightarrow{\pi} K[1] \xrightarrow{-f[1]} L[1]$, which is therefore distinguished.

TR3 and TR4. For TR3, given standard triangles of $f: K \to L$ and $f': K' \to L'$ and maps $a: K \to K'$, $b: L \to L'$ with a homotopy $s$ from $f' a$ to $b f$, the map $(k, l) \mapsto (a(k), b(l) + s(k))$ from $\operatorname{Cone}(f)$ to $\operatorname{Cone}(f')$ completes the map of triangles, by a direct check. The octahedral axiom is a similar but longer computation with the cones of $f$, $g f$ and $g$; see Weibel, Chapter 10, or the Stacks project, chapter Derived categories. $\square$

*Proposition P2.8.4.* Isomorphic triangles give isomorphic sequences, so take the standard triangle of $f: K \to L$. The sequence $0 \to L \xrightarrow{\iota} \operatorname{Cone}(f) \xrightarrow{\pi} K[1] \to 0$ is exact in each degree. By Theorem P2.3.5 it gives a long exact sequence. Its connecting map $H^n(K[1]) = H^{n+1}(K) \to H^{n+1}(L)$ is computed by lifting a cocycle $k$ to $(k, 0)$ and applying $d$, which gives $(0, f(k))$, the image of $f(k)$. So the connecting map is $H^{n+1}(f)$, and the long exact sequence is the sequence of the proposition. If $\operatorname{Cone}(f)$ is exact, the sequence makes every $H^n(f)$ an isomorphism, and conversely.

For the functor $\operatorname{Hom}(W, -)$, it suffices by TR2 to show exactness at $\operatorname{Hom}(W, L)$ for the standard triangle. The composite $\iota f$ is null homotopic by $h(k) = (k, 0)$. If $\iota u \simeq 0$ for $u: W \to L$, say $\iota u = d s + s d$ with $s(w) = (s_1(w), s_2(w))$, then the first component gives $0 = -d s_1 + s_1 d$, so $s_1: W \to K$ is a map of complexes, and the second component gives $u = f s_1 + d s_2 + s_2 d$. So $u \simeq f s_1$, which is exactness. The case of $\operatorname{Hom}(-, W)$ is dual. $\square$

### Exercises

1. (A) Show that a map of complexes that is homotopic to $0$ induces $0$ on cohomology, and deduce that $H^n$ is a functor on $K(\mathcal{A})$.
2. (A) Show that $\operatorname{Cone}(f)[1]$ is not $\operatorname{Cone}(f[1])$ on the nose, and write down an isomorphism of complexes between them.
3. (A) Show that the composite of two consecutive maps in a distinguished triangle is $0$ in $K(\mathcal{A})$.
4. (B) Let $X \xrightarrow{f} Y \xrightarrow{g} Z \xrightarrow{0} X[1]$ be distinguished in a triangulated category. Using Proposition P2.8.4 for $\operatorname{Hom}(Z, -)$, show that $g$ has a right inverse and that $Y \cong X \oplus Z$.
5. (B) Let $0 \to K \xrightarrow{f} L \xrightarrow{g} M \to 0$ be an exact sequence of complexes that splits in each degree, with $L^n = K^n \oplus M^n$. Write $d_L(k, m) = (d k + \tau(m), d m)$. Show that $\tau: M \to K[1]$ is a map of complexes and that $K \to L \to M \xrightarrow{\tau} K[1]$ is distinguished, possibly after a sign.
6. (B) Show that in a triangulated category, a monomorphism is a split monomorphism. Deduce that $K(\mathsf{Ab})$ is not abelian.
7. (C) Let $\mathcal{A} = \mathsf{Ab}$ and let $P$ be a bounded above complex of projective modules. Show that every exact complex $E$ satisfies $\operatorname{Hom}_{K(\mathcal{A})}(P, E) = 0$, by constructing a null homotopy degree by degree, from the top. This is the dual of the key lemma of Section 8.2.
8. (B) Let $A = k[x, y]$ and $C = \operatorname{Cone}(x: A \to A)$, as in the worked example. Show that multiplication by $x$ on $C$ is homotopic to $0$, with homotopy the identity $C^0 \to C^{-1}$. Deduce that $\operatorname{Cone}(x: C \to C)$ is isomorphic in $K(A)$ to $\operatorname{Cone}(0: C \to C) = C[1] \oplus C$, and that its cohomology is $A/(x)$ in degrees $-1$ and $0$. Compare with the worked example, where $y$ is a nonzerodivisor on $A/(x)$.

### Lean

Mathlib has the homotopy category `HomotopyCategory` with its quotient functor `HomotopyCategory.quotient` and cohomology functors `HomotopyCategory.homologyFunctor`. The mapping cone is `CochainComplex.mappingCone`, with the standard triangles `CochainComplex.mappingCone.triangle` and `CochainComplex.mappingCone.triangleh`. Triangles are `CategoryTheory.Pretriangulated.Triangle`, pretriangulated categories are `CategoryTheory.Pretriangulated`, and the octahedral axiom is `CategoryTheory.IsTriangulated`. Mathlib proves that the homotopy category of cochain complexes indexed by $\mathbb{Z}$ is triangulated. `HomotopyCategory.mappingCone_triangleh_distinguished` says that the standard triangle of a map of complexes is distinguished, which is the triangle used in the worked example, and `CochainComplex.mappingCone.inr` is the map $\iota: L \to \operatorname{Cone}(f)$. In any pretriangulated category, `CategoryTheory.Pretriangulated.Triangle.coyoneda_exact₂` and `CategoryTheory.Pretriangulated.Triangle.yoneda_exact₂` give the exactness of the sequences of Proposition P2.8.4 for $\operatorname{Hom}(W, -)$ and $\operatorname{Hom}(-, W)$ at the middle term. `CategoryTheory.Pretriangulated.Triangle.isZero₃_iff_isIso₁` says that the third term of a distinguished triangle is $0$ exactly when the first map is an isomorphism, the analogue of the statement that $f$ is a quasi-isomorphism if and only if its cone is exact. `CategoryTheory.Pretriangulated.exists_iso_binaryBiproduct_of_distTriang` is Exercise 4, and `CategoryTheory.Pretriangulated.binaryProductTriangle_distinguished` says that $X \to X \oplus Y \to Y \xrightarrow{0} X[1]$ is distinguished, the triangle of $\operatorname{Cone}(0)$ in Exercise 8. The handbook adds no `MinimalModel` node here.

### Notes and history

Triangulated categories were introduced by Verdier in his thesis, written under Grothendieck around 1963 and published in full only in 1996, and at the same time by Puppe in stable homotopy theory. The axiom TR3 does not give a unique map, and this lack of functoriality of the cone is the main technical defect of the theory. Enhancements by differential graded or stable infinity categories repair it. The handbook needs only the triangulated structure.
