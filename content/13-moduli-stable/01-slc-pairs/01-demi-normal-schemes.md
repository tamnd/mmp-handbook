---
title: Demi-normal schemes and the conductor
nodes: []
sources: [Kol13, Kol23, KSB88]
reads_with: [Kol13:5.1]
requires: [4.1, P1.10, P1.11, P4.7, P4.9, P5.3]
level: research
kind: theorem
status: drafted
drafted_by: writer@claude-opus-5-5
reviewed_by: []
---
## Demi-normal schemes and the conductor

In this volume $k$ is an algebraically closed field of characteristic $0$, and a scheme is a separated scheme of finite type over $k$ unless something else is said. Such schemes are excellent, so the normalization of a reduced scheme is a finite morphism, and the completion of a reduced local ring is reduced.

### Statement

**Definition 13.1.1 (nodes).** Let $X$ be a reduced scheme and $x \in X$ a point of codimension $1$, so that $\mathcal{O}_{X,x}$ is a local ring of dimension $1$ with residue field $K = k(x)$. The point $x$ is a *node* of $X$ if there is an isomorphism
$$\widehat{\mathcal{O}}_{X,x} \cong K[[u, v]]/(q(u, v))$$
with $q$ a quadratic form over $K$ of rank $2$. The node is *split* if $q$ can be chosen to be $uv$; this holds when $K$ contains a square root of the discriminant of $q$, and always after a separable quadratic extension of $K$.

**Definition 13.1.2 (demi-normal schemes).** A scheme $X$ is *demi-normal* if it satisfies Serre's condition $S_2$ of Definition P1.11.1 and every point of codimension $1$ of $X$ is either a regular point or a node. A demi-normal scheme is reduced: it is $S_1$, and it is $R_0$ because its generic points are regular.

**Definition 13.1.3 (normalization and conductor).** Let $X$ be a reduced scheme and $\nu \colon X^n \to X$ its normalization. The *conductor ideal* is
$$\mathfrak{c} = \operatorname{Ann}_{\mathcal{O}_X}(\nu_* \mathcal{O}_{X^n} / \mathcal{O}_X) = \mathcal{H}om_{\mathcal{O}_X}(\nu_* \mathcal{O}_{X^n}, \mathcal{O}_X).$$
It is an ideal of $\mathcal{O}_X$ and of $\nu_* \mathcal{O}_{X^n}$, the largest ideal of $\nu_* \mathcal{O}_{X^n}$ contained in $\mathcal{O}_X$. The *conductor* of $X$ is the closed subscheme $D = V(\mathfrak{c}) \subseteq X$, and the conductor of the normalization is $D^n = V(\mathfrak{c} \mathcal{O}_{X^n}) \subseteq X^n$. The two descriptions of $\mathfrak{c}$ agree: a homomorphism $\varphi \colon \nu_* \mathcal{O}_{X^n} \to \mathcal{O}_X$ is multiplication by $\varphi(1)$, because both sheaves lie in the sheaf of total quotient rings, and $\varphi(1)$ multiplies $\nu_* \mathcal{O}_{X^n}$ into $\mathcal{O}_X$. This is the conductor of Definition P5.3.12 in dimension $1$.

**Lemma 13.1.4 (homomorphisms into a module of depth two).** Let $(A, \mathfrak{m})$ be a noetherian local ring with $\operatorname{depth} A \geq 2$ and $M$ a finitely generated $A$-module. Then $\operatorname{Hom}_A(M, A)$ is zero or has depth at least $2$.

Lean: not yet in Lean.

**Proposition 13.1.5 (the conductor of a demi-normal scheme).** Let $X$ be a demi-normal scheme with normalization $\nu \colon X^n \to X$, conductor $D$ and conductor $D^n$ of the normalization.

1. $D$ and $D^n$ are reduced, and each of them is empty or of pure codimension $1$. The generic points of $D$ are the nodes of $X$.
2. The finite morphism $D^n \to D$ is étale of degree $2$ over the generic points of $D$.
3. Let $\bar{D}$ and $\bar{D}^n$ be the normalizations of $D$ and $D^n$. The induced morphism $\bar{D}^n \to \bar{D}$ is finite of degree $2$ over each component of $\bar{D}$, and there is a unique involution $\tau$ of $\bar{D}^n$ over $\bar{D}$ that is nontrivial over each component of $\bar{D}$. It fixes no component of $\bar{D}^n$ pointwise, and $\bar{D} = \bar{D}^n / \tau$.

Lean: not yet in Lean.

The divisors of this volume avoid the double locus. A Weil divisor on a demi-normal scheme is called a *Mumford divisor* if no irreducible component of $D$ lies in its support. Near a generic point of $D$ a Mumford divisor is trivial, so its pullback $\nu^* B$ to $X^n$ is defined on the preimage of the open set where $X$ is regular or nodal, and it extends uniquely to a Weil divisor on $X^n$ because the complement has codimension at least $2$.

**Proposition 13.1.6 (the canonical class and the conductor).** Let $X$ be a demi-normal scheme. Then $X$ is Gorenstein at its points of codimension $1$, so $\omega_X$ is invertible on an open set $U$ whose complement has codimension at least $2$, and there is a Mumford divisor $K_X$ with $\omega_X \cong \mathcal{O}_X(K_X)$. For any such divisor,
$$\nu^* K_X \sim K_{X^n} + D^n.$$

Lean: not yet in Lean.

**Proposition 13.1.7 (demi-normal curves).** A curve is demi-normal if and only if it is reduced and has only nodes as singular points. For such a curve $C$, the conductor $D \subseteq C$ is the set of nodes with the reduced structure, $D^n$ is the set of the preimages of the nodes, two over each node, and $\tau$ exchanges the two preimages of each node.

Lean: not yet in Lean.

### Proof in words

All statements are local, and the proofs compare $X$ with $X^n$ at points of codimension $1$, where everything is an explicit computation with the ring $K[[u, v]]/(uv)$, and then use $S_2$ to push the information to the points of codimension at least $2$. The conductor ideal is a module of homomorphisms into $\mathcal{O}_X$, so it inherits depth $2$ from $\mathcal{O}_X$, and then the quotient $\mathcal{O}_X / \mathfrak{c}$ has no associated points of codimension $2$ or more. So the conductor is determined by its behaviour at the nodes, where it is the maximal ideal. The canonical class is the same kind of computation: by duality for the finite morphism $\nu$, the canonical sheaf of $X^n$ is $\mathfrak{c} \cdot \nu^* \omega_X$, and $\mathfrak{c}$ is the ideal of $D^n$.

### Examples

**Example 13.1.8 (two planes along a line).** Let $X = \{xy = 0\} \subseteq \mathbb{A}^3$ with coordinates $x, y, z$. It is a hypersurface, hence Cohen-Macaulay and $S_2$. Its points of codimension $1$ are the generic points of the planes $\{x = 0\}$ and $\{y = 0\}$, which are regular, and the generic point $\eta$ of the line $\{x = y = 0\}$. The completion of $\mathcal{O}_{X, \eta}$ is $K[[x, y]]/(xy)$ with $K = k(z)$, a split node. So $X$ is demi-normal. The normalization is the disjoint union of the two planes, $\mathcal{O}_{X^n} = k[y, z] \times k[x, z]$, and $f \in \mathcal{O}_X$ maps to $(f(0, y, z), f(x, 0, z))$. A pair $(g, h)$ lies in the image if and only if $g(0, z) = h(0, z)$. The conductor ideal is $(x, y)$: the pairs $(y g, x h)$ lie in the image for all $g$ and $h$, and a pair $(g, h)$ with $g(0, z) \neq 0$ times $(1, 0)$ does not. So $D$ is the line $\{x = y = 0\}$, $D^n$ is the union of the two lines $\{y = 0\}$ and $\{x = 0\}$ in the two planes, and $\tau$ exchanges them by $(0, z) \mapsto (0, z)$. Proposition 13.1.6 is the statement that the residue form $dx \wedge dz / x$ on the first plane, which is the restriction of the generator $\operatorname{Res}(dx \wedge dy \wedge dz / xy)$ of $\omega_X$, has a simple pole along $D^n$.

**Example 13.1.9 (the pinch point).** Let $X = \{x^2 = y^2 z\} \subseteq \mathbb{A}^3$, the Whitney umbrella of Example P1.11.16. The map $\mathbb{A}^2 \to X$, $(u, v) \mapsto (uv, u, v^2)$, is the normalization: it is finite and birational, and $\mathcal{O}_X = k[uv, u, v^2] \subseteq k[u, v]$. The ring $k[uv, u, v^2]$ contains every monomial $u^a v^b$ with $a \geq 1$, since $u v^{2j} = y z^j$, $u v^{2j+1} = x z^j$ and $u^a v^b = y^{a-1} \cdot u v^b$. So $u k[u, v] \subseteq \mathcal{O}_X$ and $u k[u, v] \subseteq \mathfrak{c}$. Conversely, $\mathcal{O}_X / u k[u, v] = k[v^2]$. If $a \in \mathfrak{c}$ had image $f(v^2) \neq 0$ in $k[v^2]$, then $a v \in \mathcal{O}_X$ would have image $f(v^2) v \notin k[v^2]$. So $\mathfrak{c} = u k[u, v] = (x, y) \mathcal{O}_X$, the conductor $D$ is the $z$-axis with $\mathcal{O}_D = k[z]$, and $D^n$ is the $v$-axis. The map $D^n \to D$ is $v \mapsto z = v^2$, of degree $2$ and branched at the origin, and $\tau(v) = -v$. At the generic point of the $z$-axis, $x^2 - z y^2$ is a quadratic form of rank $2$ over $K = k(z)$, so the point is a node; it is not split, since $z$ is not a square in $k(z)$. So $X$ is demi-normal, and $\tau$ has the fixed point $v = 0$, over the pinch point.

**Example 13.1.10 (two planes meeting in a point).** Let $X = \{x = y = 0\} \cup \{z = w = 0\} \subseteq \mathbb{A}^4$, the scheme of Example P1.11.8. Away from the origin it is the disjoint union of two smooth planes, so every point of codimension $1$ is regular. It is not $S_2$ at the origin, so it is not demi-normal. Its normalization is the disjoint union of two planes, and the conductor is the origin, of codimension $2$. So Proposition 13.1.5 fails without $S_2$.

**Example 13.1.11 (two planes glued along a quartic).** Let $F(x, y, z)$ be a quartic form whose zero set $C \subseteq \mathbb{P}^2$ is smooth, and let $X = \{w^2 = F^2\}$ in the weighted projective space $\mathbb{P}(1, 1, 1, 4)$ with coordinates $x, y, z, w$. The only singular point $(0 : 0 : 0 : 1)$ of $\mathbb{P}(1, 1, 1, 4)$ is not on $X$, so $X$ is a Cartier divisor in a smooth fourfold neighbourhood and is Gorenstein. It has two components $X_\pm = \{w = \pm F\}$, and the projection to $(x : y : z)$ maps each isomorphically to $\mathbb{P}^2$. They meet along $\{w = F = 0\} \cong C$. At a point of $C$, a local coordinate $f$ of $\mathbb{P}^2$ with $C = \{f = 0\}$ and the coordinate $w$ give the local equation $(w - f)(w + f) = 0$, so the generic point of $C$ is a split node. Hence $X$ is demi-normal, $X^n = X_+ \sqcup X_- = \mathbb{P}^2 \sqcup \mathbb{P}^2$, $D^n = C \sqcup C$, and $\tau$ exchanges the two copies of $C$ by the identity. By adjunction in $\mathbb{P}(1, 1, 1, 4)$, $\omega_X = \mathcal{O}_X(8 - 7) = \mathcal{O}_X(1)$, whose pullback to each component is $\mathcal{O}_{\mathbb{P}^2}(1)$. This agrees with Proposition 13.1.6: $K_{\mathbb{P}^2} + C \sim -3H + 4H = H$.

### Proof

*Proof of Lemma 13.1.4.* Choose a presentation $A^b \to A^a \to M \to 0$. Applying $\operatorname{Hom}_A(-, A)$ gives an exact sequence $0 \to \operatorname{Hom}_A(M, A) \to A^a \to A^b$. Let $N \subseteq A^b$ be the image of $A^a \to A^b$. If $N \neq 0$, then $\operatorname{depth} N \geq 1$, since an element of $\mathfrak{m}$ that is a nonzerodivisor on $A$ is a nonzerodivisor on the submodule $N$ of $A^b$. The depth lemma applied to $0 \to \operatorname{Hom}_A(M, A) \to A^a \to N \to 0$ gives $\operatorname{depth} \operatorname{Hom}_A(M, A) \geq \min(\operatorname{depth} A^a, \operatorname{depth} N + 1) \geq 2$ when $\operatorname{Hom}_A(M, A) \neq 0$ (the depth lemma, which follows from Rees's theorem P1.10.4 and the long exact sequence of Ext). If $N = 0$, then $\operatorname{Hom}_A(M, A) = A^a$. $\square$

*Proof of Proposition 13.1.5.* Step 1: the points of codimension $1$. Let $x \in X$ be a point of codimension $1$. If $x$ is regular, then $\mathcal{O}_{X,x}$ is a discrete valuation ring, hence normal, so $\nu$ is an isomorphism over a neighbourhood of $x$ and $x \notin D$. Let $x$ be a node. Normalization commutes with completion for the excellent reduced ring $\mathcal{O}_{X,x}$, and conductors commute with the flat base change to the completion, and with the faithfully flat base change to a separable quadratic extension $K'$ of $K$ that splits $q$. Over $K'$ the ring is $K'[[u, v]]/(uv)$, with normalization $K'[[u]] \times K'[[v]]$ and conductor $(u, v)$, which is the maximal ideal of $K'[[u, v]]/(uv)$ and the product $u K'[[u]] \times v K'[[v]]$ of the two maximal ideals of the normalization. Descending, $\mathfrak{c}_x$ is the maximal ideal of $\mathcal{O}_{X,x}$, the ideal $\mathfrak{c} \mathcal{O}_{X^n}$ at the points over $x$ is the Jacobson radical of the semilocal ring $(\nu_* \mathcal{O}_{X^n})_x$, and $L = (\nu_* \mathcal{O}_{X^n})_x / \mathfrak{c}_x$ is an étale $K$-algebra of degree $2$: it is $K \times K$ if the node is split, and a separable quadratic field extension of $K$ otherwise. So $x \in D$, and $D$ and $D^n$ are reduced at the points over $x$.

Step 2: no associated points of codimension at least $2$. Let $y \in X$ be a point with $\dim \mathcal{O}_{X,y} \geq 2$. Then $\operatorname{depth} \mathcal{O}_{X,y} \geq 2$ by $S_2$, and $\mathfrak{c}_y = \operatorname{Hom}(\nu_* \mathcal{O}_{X^n}, \mathcal{O}_X)_y$ has depth at least $2$ by Lemma 13.1.4. The depth lemma for $0 \to \mathfrak{c}_y \to \mathcal{O}_{X,y} \to \mathcal{O}_{D,y} \to 0$ gives $\operatorname{depth} \mathcal{O}_{D,y} \geq 1$ when $\mathcal{O}_{D,y} \neq 0$, so $y$ is not an associated point of $D$. For $D^n$, the scheme $X^n$ is normal, hence $S_2$, and every point of $X^n$ over $y$ has the same codimension as $y$, because $\nu$ is finite and birational on each component. So $(\nu_* \mathcal{O}_{X^n})_y$ has depth at least $2$ as an $\mathcal{O}_{X,y}$-module, and the same depth lemma for $0 \to \mathfrak{c}_y \to (\nu_* \mathcal{O}_{X^n})_y \to (\nu_* \mathcal{O}_{D^n})_y \to 0$ shows that $y$ is not an associated point of $\nu_* \mathcal{O}_{D^n}$. Since $\nu$ is finite, the associated points of $\nu_* \mathcal{O}_{D^n}$ are the images of the associated points of $D^n$.

So every associated point of $D$ is a node of $X$, and every associated point of $D^n$ lies over a node. By Step 1 the schemes $D$ and $D^n$ are reduced at these points, and a scheme without embedded points that is reduced at its generic points is reduced. This proves part 1, and part 2 is the statement about $L$ in Step 1.

Step 3: the involution. Let $D_i$ be a component of $D$ with generic point $x$. By part 2 the function field of the part of $\bar{D}^n$ over $\bar{D}_i$ is the étale $K$-algebra $L$ of degree $2$, a product of two copies of $K$ or a separable quadratic field. In both cases $L$ has a unique $K$-automorphism $\tau_i$ of order $2$, the swap or the Galois involution, and $L^{\tau_i} = K$. The part of $\bar{D}^n$ over $\bar{D}_i$ is the normalization of $\bar{D}_i$ in $L$, so $\tau_i$ extends uniquely to an involution of it over $\bar{D}_i$. Since $\bar{D}_i$ is normal, the invariants $\mathcal{O}_{\bar{D}^n}^{\tau}$ are integral over $\mathcal{O}_{\bar{D}_i}$ and lie in $L^{\tau_i} = K$, hence they equal $\mathcal{O}_{\bar{D}_i}$, and $\bar{D}_i = \bar{D}^n / \tau$ over $\bar{D}_i$. An involution over $\bar{D}$ that is nontrivial over each component restricts to $\tau_i$ on $L$, so $\tau$ is unique. It fixes no component pointwise because $\tau_i \neq \mathrm{id}$ on $L$. $\square$

*Proof of Proposition 13.1.6.* At a node $x$ the ring $\mathcal{O}_{X,x}$ has completion a hypersurface ring $K[[u, v]]/(q)$, which is Gorenstein, so $\mathcal{O}_{X,x}$ is Gorenstein (Definition P1.10.24 and Corollary P1.10.27). At a regular point of codimension $1$ the ring is regular. The Gorenstein locus is open, so it contains an open set $U$ with complement of codimension at least $2$, and $\omega_X|_U$ is invertible. Choose a rational section of $\omega_X$ that generates $\omega_X$ at the finitely many generic points of $D$; its divisor is a Mumford divisor $K_X$ with $\omega_X|_U \cong \mathcal{O}_U(K_X)$, and $\omega_X \cong \mathcal{O}_X(K_X)$ on $X$ because both sheaves are $S_2$ and agree on $U$, by the argument of Theorem P1.11.6.

Shrink $U$ so that it contains only regular points and nodes of $X$ and $D \cap U$ is the regular locus of $D$ near the nodes; the complement still has codimension at least $2$, and so has the complement of $\nu^{-1}(U)$ in $X^n$. Duality for the finite morphism $\nu$ (Corollary P4.9.14, which applies because the statement is local on $X$ and $\nu$ extends to the normalization of a projective closure; see also Kol13, Section 5.1) gives
$$\nu_* \omega_{X^n} \cong \mathcal{H}om_{\mathcal{O}_X}(\nu_* \mathcal{O}_{X^n}, \omega_X).$$
On $U$ the sheaf $\omega_X$ is invertible, so the right side is $\mathcal{H}om(\nu_* \mathcal{O}_{X^n}, \mathcal{O}_X) \otimes \omega_X = \mathfrak{c} \otimes \omega_X$. The ideal $\mathfrak{c} \mathcal{O}_{X^n} = \mathfrak{c}$ is the ideal of the reduced divisor $D^n$ by Proposition 13.1.5, and $X^n$ is regular in codimension $1$, so over $U$ the sheaf $\mathfrak{c}$ is the invertible sheaf $\mathcal{O}_{X^n}(-D^n)$. The projection formula $\nu_*(\mathcal{O}_{X^n}(-D^n)) \otimes \omega_X = \nu_*(\mathcal{O}_{X^n}(-D^n) \otimes \nu^* \omega_X)$ and the fact that a finite morphism is affine give $\omega_{X^n} \cong \nu^* \omega_X(-D^n)$ over $\nu^{-1}(U)$. Both $\mathcal{O}_{X^n}(K_{X^n} + D^n)$ and $\mathcal{O}_{X^n}(\nu^* K_X)$ are reflexive of rank $1$ on the normal scheme $X^n$ and agree outside codimension $2$, so $\nu^* K_X \sim K_{X^n} + D^n$. $\square$

*Proof of Proposition 13.1.7.* For a curve, the points of codimension $1$ are the closed points, and $S_2$ means depth at least $1$ at the closed points, which for a reduced curve holds. A demi-normal curve is reduced by Definition 13.1.2. So $C$ is demi-normal if and only if it is reduced and each closed point is regular or a node. Over the algebraically closed field $k$ every node of a curve is split, and the computation of Step 1 of the proof of Proposition 13.1.5 shows that $\mathfrak{c}$ is the maximal ideal at each node and that the two points over a node are the two points of $D^n$ over it. The involution $\tau$ is the swap of these two points. $\square$

### Exercises

1. (A) Let $C = \{y^2 = x^3\} \subseteq \mathbb{A}^2$. Compute the normalization $t \mapsto (t^2, t^3)$, show that the conductor ideal is $(x, y)$ in $\mathcal{O}_C$ and $t^2 k[t]$ in $k[t]$, and conclude that $D^n$ is not reduced. Explain why this does not contradict Proposition 13.1.5.
2. (A) Let $X = \{xyz = 0\} \subseteq \mathbb{A}^3$. Show that $X$ is demi-normal, that $D$ is the union of the three coordinate axes, and that $D^n$ is the union of six lines, two in each plane. Describe $\tau$.
3. (B) Let $X = \{x^2 = y^2 z\}$ be the pinch point of Example 13.1.9. Verify Proposition 13.1.6 directly: show that $\omega_X$ is generated by $\eta = \operatorname{Res}(dx \wedge dy \wedge dz / (x^2 - y^2 z))$ and that $\nu^* \eta = c \cdot du \wedge dv / u$ for a nonzero constant $c$.
4. (B) Let $X \subseteq \mathbb{A}^3$ be the union of the plane $\{z = 0\}$ and the line $\{x = y = 0\}$. Show that every point of codimension $1$ of $X$ is regular or a node, that $X$ is not $S_2$, and compute the conductor of $X$.
5. (B) Let $X$ be the cone over a nodal plane cubic, $X = \{y^2 z = x^2 (x + z)\} \subseteq \mathbb{A}^3$. Show that $X$ is demi-normal, that $D$ is the line $\{x = y = 0\}$, and that $D^n \to D$ is a double cover of a line by two lines, so that $\tau$ exchanges two components.
6. (C) Let $X$ be demi-normal and $V \subseteq X$ an open set. Show that a section $f \in \Gamma(V, \nu_* \mathcal{O}_{X^n})$ lies in $\Gamma(V, \mathcal{O}_X)$ if and only if its image in $(\nu_* \mathcal{O}_{X^n})_x / \mathfrak{c}_x$ lies in $k(x)$ for every node $x \in V$. Use $S_2$ in the form of Theorem P1.11.6.

### Lean

None of the statements of this section is in Lean. Mathlib has Serre's conditions only in special cases and has no conductor ideals of schemes.

### Notes and history

Demi-normal schemes were introduced by Kollár to give a name to the schemes on which slc pairs live; the class goes back to the semi-smooth and semi-normal surfaces of Kollár and Shepherd-Barron (KSB88). The treatment of the conductor and its involution follows Kol13, Section 5.1. In Kollár's later book (Kol23) the divisors that avoid the double locus are called Mumford divisors, after their role in Mumford's treatment of stable curves, and they are the only divisors that appear as boundaries of slc pairs.
