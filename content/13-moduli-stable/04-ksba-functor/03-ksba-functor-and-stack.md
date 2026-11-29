---
title: The KSBA functor and the moduli stack
nodes: []
sources: [Kol23, KSB88, KM97, DM69, Has03, HMX18, Kov09, Stacks]
reads_with: []
requires: [12.2, P4.5, P5.1, P8.1, P8.9]
level: research
kind: theorem
status: drafted
drafted_by: writer@claude-opus-5-5
reviewed_by: []
---
## The KSBA functor and the moduli stack

### Statement

Fix an integer $n \geq 1$, a tuple $\mathbf{a} = (a_1, \dots, a_r)$ of rational numbers in $(0, 1]$, and a rational number $v > 0$.

**Definition 13.4.21 (the KSBA functor over reduced bases).** For a reduced scheme $S$ let $\mathcal{SP}(n, \mathbf{a}, v)(S)$ be the groupoid of stable families $f \colon (X, \Delta) \to S$ in the sense of Definition 13.4.5 with $\Delta = \sum_{i=1}^r a_i D_i$, where the $D_i$ are relative Mumford divisors, the fibres have dimension $n$, and $((K_{X_s} + \Delta_s)^n) = v$ for every $s \in S$. Isomorphisms are isomorphisms $X \to X'$ over $S$ that map $D_i$ to $D'_i$ for every $i$. Pullback along morphisms of reduced schemes makes $\mathcal{SP}(n, \mathbf{a}, v)$ a category fibred in groupoids. The case $\Delta = 0$ is written $\mathcal{SP}(n, v)$.

**Theorem 13.4.22 (the KSBA functor over arbitrary bases; Kollár; cited).** There is a category $\mathcal{SP}(n, \mathbf{a}, v)$ fibred in groupoids over all schemes over $k$, whose restriction to reduced schemes is the functor of Definition 13.4.21. Over an arbitrary base, its objects are flat proper families $(X, \sum a_i D_i) \to S$ with slc fibres of dimension $n$ and volume $v$, such that the divisorial parts $D_i$ are K-flat families of divisors, Kollár's condition (Definition 13.4.12) holds for $\omega^{[m]}_{X/S}(m\Delta)$ for every $m$ with $m\Delta$ integral, and $K_{X/S} + \Delta$ is $\mathbb{Q}$-Cartier and $f$-ample. It is a stack for the fppf topology. This is the main construction of Kol23.

Lean: not yet in Lean.

**Lemma 13.4.23 (coefficients above $\frac12$).** Let $X$ be demi-normal, let $D_1, \dots, D_r$ be effective Weil divisors on $X$, not necessarily reduced, and let $\Delta = \sum a_i D_i$ with every $a_i > \frac12$. If $(X, \Delta)$ is slc, then every $D_i$ is reduced, and no two of $D_1, \dots, D_r$ have a common irreducible component.

Lean: not yet in Lean.

**Theorem 13.4.24 (the moduli stack is a quotient stack; outline).** Assume that there is an integer $r > 0$ such that for every stable pair $(X, \Delta)$ over $k$ in $\mathcal{SP}(n, \mathbf{a}, v)$ the divisor $r\Delta$ is integral, $r(K_X + \Delta)$ is a very ample Cartier divisor, and $H^i(X, \mathcal{O}_X(mr(K_X + \Delta))) = 0$ for $i > 0$ and $m \geq 1$. Such an $r$ exists by Theorem 13.5.2 of Chapter 5. Put $N + 1 = h^0(X, \mathcal{O}_X(r(K_X + \Delta)))$, which depends only on the pair through finitely many Hilbert polynomials. Then there is a scheme $H$ of finite type over $k$ with an action of $\mathrm{PGL}_{N+1}$ such that
$$\mathcal{SP}(n, \mathbf{a}, v) \cong [H/\mathrm{PGL}_{N+1}].$$
In particular $\mathcal{SP}(n, \mathbf{a}, v)$ is an algebraic stack of finite type over $k$.

Lean: not yet in Lean.

**Theorem 13.4.25 (the moduli stack is Deligne-Mumford with a coarse space; cited).** The automorphism group of a stable pair is finite, and in characteristic $0$ it is reduced. So $\mathcal{SP}(n, \mathbf{a}, v)$ is a Deligne-Mumford stack. It is separated (Chapter 5, Section 2), so its inertia is finite, and by the theorem of Keel and Mori (KM97) it has a coarse moduli space $SP(n, \mathbf{a}, v)$, a separated algebraic space of finite type over $k$ whose $k$-points are the isomorphism classes of stable pairs. The finiteness of automorphisms of slc pairs of log general type is in Kol23.

Lean: not yet in Lean.

### Proof in words

A stable pair is determined by its embedding by $r(K_X + \Delta)$, up to the choice of a basis of the sections. The embedded pairs form a locally closed subscheme of a product of Hilbert schemes, cut out by the conditions of Sections 1 and 2: demi-normal fibres, relative Mumford divisors, Kollár's condition, the slc condition and the identification of $\mathcal{O}(1)$ with $\omega^{[r]}(r\Delta)$. Changing the basis is the action of $\mathrm{PGL}_{N+1}$, and the stack is the quotient. The lemma on coefficients is a count of multiplicities: a coefficient above $\frac12$ counted twice exceeds $1$, which an slc pair does not allow.

### Examples

**Example 13.4.26 (the moduli stack of stable curves).** Take $n = 1$, $\Delta = 0$ and $v = 2g - 2$ with $g \geq 2$. A demi-normal curve is a reduced curve with at worst nodes, every such curve is slc, and $\omega_C$ is invertible because nodal curves are Gorenstein. So a stable pair of dimension $1$ is a stable curve of Chapter 2 (stable curves), and a stable family over a reduced base is a flat proper family of stable curves: the $\mathbb{Q}$-Cartier condition is automatic, since $\omega_{X/S}$ is invertible for a flat family of nodal curves. Take $r = 3$. On a stable curve $\deg \omega_C^{\otimes 3} = 6g - 6$, and $h^1(\omega_C^{\otimes 3}) = h^0(\omega_C^{\otimes (-2)}) = 0$ because $\omega_C$ has positive degree on every component. Riemann-Roch (Theorem P5.1.10 for smooth curves, and the same formula for nodal curves) gives
$$h^0(\omega_C^{\otimes 3}) = 6g - 6 + 1 - g = 5g - 5, \qquad P(m) = \chi(\omega_C^{\otimes 3m}) = (6g - 6)m + 1 - g.$$
The tricanonical map embeds $C$ in $\mathbb{P}^{5g - 6}$ (DM69). The scheme $H$ is the locally closed subscheme of the Hilbert scheme $\operatorname{Hilb}_P(\mathbb{P}^{5g-6})$ of tricanonically embedded stable curves, and $\overline{\mathcal{M}}_g = [H/\mathrm{PGL}_{5g-5}]$. Deformations of stable curves are unobstructed, so $H$ is smooth, of dimension $3g - 3 + (5g - 5)^2 - 1$.

**Example 13.4.27 (weighted pointed curves).** Take $n = 1$ and $\Delta = \sum a_i p_i$, where each $D_i = p_i$ is a section of a family of curves. A pair $(C, \sum a_i p_i)$ with $C$ a nodal curve is slc if and only if the points are smooth points of $C$ and, for every point $q$, the sum of the $a_i$ with $p_i = q$ is at most $1$. It is stable if in addition $\deg (\omega_C + \sum a_i p_i)|_E > 0$ for every component $E$. These are the weighted pointed curves of Hassett (Has03). For $C = \mathbb{P}^1$ the condition is $\sum a_i > 2$. If every $a_i > \frac12$, then two points never coincide, in agreement with Lemma 13.4.23, and the pairs are pointed stable curves in the usual sense. If $a_1 = a_2 = \frac12$, the points $p_1$ and $p_2$ may coincide. The divisors $D_i$ are still sections, so the limit of the labelled divisors is well defined.

**Example 13.4.28 (a double line in the limit).** On $X = \mathbb{P}^2 \times \mathbb{A}^1_s$ let $D = \{x^2 = s yz\}$ with coefficient $\frac12$. For $s \neq 0$ the fibre $D_s$ is a smooth conic, and $D_0 = \{x^2 = 0\}$ is the double line $2L$ with $L = \{x = 0\}$. The boundary of the limit pair is $\frac12 D_0 = L$, and $(\mathbb{P}^2, L)$ is lc. The family $L \times \mathbb{A}^1$ with coefficient $1$ has the same limit pair $(\mathbb{P}^2, L)$. So the pair $(X_0, \Delta_0)$ does not determine the limit of the divisorial part: one needs the subscheme $D_0 = 2L$. This is why the functor of Theorem 13.4.22 keeps the divisors $D_i$ as part of the data, and why their deformation theory over non-reduced bases needs the K-flatness of Kol23. By Lemma 13.4.23 this phenomenon does not occur when all coefficients exceed $\frac12$.

**Example 13.4.29 (a boundary that is not $\mathbb{Q}$-Cartier in the family).** Let $\mathcal{X} = \{xy = (z - sw)(z + sw)\} \subseteq \mathbb{P}^3 \times \mathbb{A}^1_s$ and $D = \{x = 0, z = sw\}$. For $s \neq 0$ the fibre $\mathcal{X}_s$ is a smooth quadric and $D_s$ is a line of one ruling. For $s = 0$ the fibre is the quadric cone $\{xy = z^2\}$ and $D_0 = \{x = z = 0\}$ is a line through the vertex. The divisor $D$ is isomorphic to $\mathbb{P}^1 \times \mathbb{A}^1$ by $(0 : y : sw : w) \mapsto ((y : w), s)$, so it is flat over $\mathbb{A}^1$, and the generic point of $D_0$ is a smooth point of $\mathcal{X}_0$. So $D$ is a relative Mumford divisor. On each fibre $D_s$ is $\mathbb{Q}$-Cartier: on the cone, $2D_0 = \{x = 0\}$ is a hyperplane section. In the chart $w = 1$ the total space near $x = y = z = s = 0$ is $xy = (z - s)(z + s)$, an ordinary double point of a threefold, and $D$ is the plane $\{x = 0, z = s\}$ through it. No multiple of this plane is Cartier at the double point (its class generates the local class group $\mathbb{Z}$). The total space is a hypersurface, so $K_{\mathcal{X}}$ is Cartier, and $K_{\mathcal{X}/\mathbb{A}^1} + aD$ is not $\mathbb{Q}$-Cartier for any $a \neq 0$. A family of pairs can fail to be locally stable although every fibre pair has a $\mathbb{Q}$-Cartier boundary.

### Proof

*Proof of Lemma 13.4.23.* Let $P$ be a prime divisor of $X$. The coefficient of $P$ in $\Delta$ is $\sum_i a_i \operatorname{mult}_P D_i$. An slc pair has boundary coefficients at most $1$ (Chapter 1 (slc pairs)). If $\operatorname{mult}_P D_i \geq 2$ for some $i$, the coefficient is at least $2a_i > 1$. If $P$ is a component of $D_i$ and of $D_j$ with $i \neq j$, the coefficient is at least $a_i + a_j > 1$. Both contradict the slc condition. $\square$

*Outline of the proof of Theorem 13.4.24.* The argument is written over reduced bases; over arbitrary bases the same steps work with the conditions of Theorem 13.4.22, see Kol23.

Step 1: the polarization. Let $f \colon (X, \Delta) \to S$ be a stable family in $\mathcal{SP}(n, \mathbf{a}, v)(S)$. By Kollár's condition (Theorem 13.4.16 for $\Delta = 0$, and Kol23 in general) the sheaf $L = \omega^{[r]}_{X/S}(r\Delta)$ is flat with restriction $\omega^{[r]}_{X_s}(r\Delta_s)$ to every fibre, which is invertible by assumption. A coherent sheaf that is flat over $S$ and invertible on every fibre is invertible. By the vanishing assumption and Theorems P4.5.14 and P4.5.16, the sheaf $f_* L^{\otimes m}$ is locally free of rank $\chi(X_s, L_s^{\otimes m})$ for $m \geq 1$ and commutes with base change. These ranks form a polynomial in $m$, and Proposition 13.5.3 of Chapter 5 shows that only finitely many polynomials occur, so $N$ is determined by the Hilbert polynomial.

Step 2: the embedding. Locally on $S$ choose an isomorphism $f_* L \cong \mathcal{O}_S^{N+1}$. Since $L_s$ is very ample and $f_*L$ commutes with base change, this gives a closed embedding $X \subseteq \mathbb{P}^N_S$ with $\mathcal{O}(1)|_X \cong L \otimes f^* M$ for a line bundle $M$ on $S$, and closed subschemes $D_i \subseteq \mathbb{P}^N_S$, flat over $S$. The choices of isomorphism form a torsor under $\mathrm{GL}_{N+1}$, and the induced embeddings form a torsor under $\mathrm{PGL}_{N+1}$.

Step 3: the scheme $H$. Let $\mathrm{Hilb}$ be the product of the Hilbert schemes of $\mathbb{P}^N$ (Theorem P8.1.2) for the finitely many Hilbert polynomials of $X$ and of the $D_i$, and let $H \subseteq \mathrm{Hilb}$ be the set of points $[X \subseteq \mathbb{P}^N, D_i \subseteq X]$ such that: the fibre $X$ is demi-normal and each $D_i$ is a relative Mumford divisor (an open condition on the reduced structure, Kol23); Kollár's condition holds for $m = 0, 1, \dots, r$ (a locally closed condition by Theorem 13.4.17, and enough by Lemma 13.4.15 for $\Delta = 0$); $\omega^{[r]}(r\Delta)$ is invertible and isomorphic to $\mathcal{O}(1)$ on every fibre (a closed condition, since the locus where a line bundle is trivial on the fibres of a flat projective family with $h^0(\mathcal{O}_{X_s}) = 1$ is closed); the fibre pairs are slc (open by Theorem 13.4.18); and $H^0(\mathbb{P}^N, \mathcal{O}(1)) \to H^0(X_s, \mathcal{O}(1))$ is an isomorphism (open by semicontinuity, Theorem P4.5.13). The volume is locally constant by Proposition 13.4.7, so it cuts out a union of connected components. Then $H$ is a locally closed subscheme of $\mathrm{Hilb}$, of finite type, and $\mathrm{PGL}_{N+1}$ acts on it.

Step 4: the quotient. By Steps 1 and 2 an object of $\mathcal{SP}(n, \mathbf{a}, v)(S)$ gives a $\mathrm{PGL}_{N+1}$-torsor $P \to S$ and an equivariant morphism $P \to H$. Conversely, such data descend to a stable family over $S$, by descent along the torsor $P \to S$. These constructions are inverse, so $\mathcal{SP}(n, \mathbf{a}, v) \cong [H/\mathrm{PGL}_{N+1}]$. A quotient of a scheme of finite type by a smooth affine group is an algebraic stack of finite type (Stacks). $\square$

### Exercises

1. (A) Show that the pair $(\mathbb{P}^1, \frac34(p_1 + p_2 + p_3))$ with distinct points is stable, and that the pair with $p_1 = p_2$ is not slc. Compare with Lemma 13.4.23.
2. (A) For $g = 2$ compute $N = 5g - 6$ and the Hilbert polynomial of a tricanonically embedded stable curve, and check that $\dim H - \dim \mathrm{PGL}_{N+1} = 3$.
3. (B) Show that a stable pair $(\mathbb{P}^1, \sum_{i=1}^5 \frac12 p_i)$ with labelled points has trivial automorphism group. Show that the unlabelled pair $(\mathbb{P}^1, \frac12 \sum_{\zeta^5 = 1} [\zeta])$ has automorphism group the dihedral group of order $10$.
4. (B) In Example 13.4.28, replace the coefficient $\frac12$ by $a \in (\frac12, 1]$. Show that the limit pair $(\mathbb{P}^2, 2aL)$ of the pairs $(\mathbb{P}^2, aD_s)$ is not lc.
5. (B) In Example 13.4.29, show that the line $D_0$ on the quadric cone is $\mathbb{Q}$-Cartier of index $2$, using Example P8.7.16 for the cone $\mathbb{P}(1,1,2)$.
6. (C) Let $(X, \Delta)$ be a stable pair. Show that $\operatorname{Aut}(X, \Delta)$ is a linear algebraic group by letting it act on $\mathbb{P}(H^0(X, \mathcal{O}_X(r(K_X + \Delta))))$, and show that it is finite for a stable curve of genus $g \geq 2$ by computing $H^0(C, T_C) = 0$ on the normalization with the nodes marked.

### Lean

None of the statements of this section is in Lean. Mathlib has no Hilbert schemes and no algebraic stacks.

### Notes and history

Kollár and Shepherd-Barron proposed the moduli functor of stable surfaces in KSB88, and the name KSBA records the later work of Alexeev on pairs and on boundedness. Deligne and Mumford constructed $\overline{\mathcal{M}}_g$ as a quotient of the Hilbert scheme of tricanonical curves in DM69, and Hassett introduced weighted pointed curves in Has03. The definition of the functor over arbitrary bases with rational coefficients, with K-flat divisors and Kollár's condition, is the main subject of Kol23. Kovács surveys the construction in Kov09. The boundedness used in Theorem 13.4.24 is that of Hacon, McKernan and Xu (HMX18), see Theorem 12.2.24 and Chapter 5. The coarse space exists by the theorem of Keel and Mori (KM97).
