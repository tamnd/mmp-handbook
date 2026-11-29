---
title: The Deligne-Mumford compactification
nodes: []
sources: [DM69, Knu83, Mum77, Gie82, Kol90, Kol23]
reads_with: [DM69:1, Kol23:1]
requires: [13.1, P3.13, P4.5, P4.7, P5.1]
level: research
kind: theorem
status: drafted
drafted_by: writer@claude-opus-5-5
reviewed_by: []
---
## The Deligne-Mumford compactification

### Statement

Let $g \geq 2$.

**Definition 13.2.11 (families of stable curves).** A *stable curve of genus $g$ over a scheme $S$* is a proper flat morphism $f \colon C \to S$ whose geometric fibres are stable curves of genus $g$ in the sense of Definition 13.2.1. The *moduli stack* $\overline{\mathcal{M}}_g$ is the category whose objects are the stable curves of genus $g$ over schemes, whose morphisms from $C' \to S'$ to $C \to S$ are the cartesian squares, and which is fibred in groupoids over the category of schemes by $(C \to S) \mapsto S$. The open substack $\mathcal{M}_g$ consists of the families with smooth fibres.

For a stable curve $f \colon C \to S$, the relative dualizing sheaf $\omega_{C/S}$ is invertible, since $f$ is flat with Gorenstein fibres, and its formation commutes with base change; on each fibre it restricts to $\omega_{C_s}$ (DM69, Section 1, cited).

**Proposition 13.2.12 (pluricanonical sections).** Let $C$ be a stable curve of genus $g$ and $m \geq 2$. Then $H^1(C, \omega_C^{\otimes m}) = 0$ and $h^0(C, \omega_C^{\otimes m}) = (2m - 1)(g - 1)$. For a stable curve $f \colon C \to S$ over a noetherian scheme, $f_* \omega_{C/S}^{\otimes m}$ is locally free of rank $(2m - 1)(g - 1)$ and its formation commutes with base change.

Lean: not yet in Lean.

The sheaf $\omega_C^{\otimes m}$ is very ample for $m \geq 3$ (DM69, Theorem 1.2, cited). So $|\omega_C^{\otimes 3}|$ embeds every stable curve of genus $g$ in $\mathbb{P}^{5g - 6}$ as a curve with Hilbert polynomial $P_g(m) = (6m - 1)(g - 1)$, and the embedding is determined up to the action of $\mathrm{PGL}(5g - 5)$.

**Theorem 13.2.13 (the Hilbert scheme construction; Deligne and Mumford; cited).** Let $N = 5g - 6$. There is a locally closed subscheme $H_g$ of the Hilbert scheme of $\mathbb{P}^N$ with Hilbert polynomial $P_g$ whose points are the tricanonically embedded stable curves, that is, the stable curves $C \subseteq \mathbb{P}^N$ with $\mathcal{O}_C(1) \cong \omega_C^{\otimes 3}$ that span $\mathbb{P}^N$. The scheme $H_g$ is smooth over $\operatorname{Spec} \mathbb{Z}$, the group $\mathrm{PGL}(N + 1)$ acts on it, and $\overline{\mathcal{M}}_g \cong [H_g / \mathrm{PGL}(N + 1)]$.

Lean: not yet in Lean.

**Proposition 13.2.14 (deformations of a stable curve).** Let $C$ be a stable curve of genus $g$ with nodes $p_1, \dots, p_\delta$. Then $\operatorname{Ext}^2(\Omega_C, \mathcal{O}_C) = 0$, there is an exact sequence
$$0 \to H^1(C, T_C) \to \operatorname{Ext}^1(\Omega_C, \mathcal{O}_C) \to \bigoplus_{j=1}^{\delta} \mathcal{E}xt^1(\Omega_C, \mathcal{O}_C)_{p_j} \to 0$$
in which each $\mathcal{E}xt^1(\Omega_C, \mathcal{O}_C)_{p_j}$ is one-dimensional, and $\dim \operatorname{Ext}^1(\Omega_C, \mathcal{O}_C) = 3g - 3$.

Lean: not yet in Lean.

The group $\operatorname{Ext}^1(\Omega_C, \mathcal{O}_C)$ is the tangent space of the deformation functor of $C$, the group $\operatorname{Ext}^2(\Omega_C, \mathcal{O}_C)$ contains the obstructions, and the local term at $p_j$ is the tangent space of the deformations $xy = \varepsilon$ of the node (DM69, Section 1, cited). So a stable curve has an unobstructed deformation space of dimension $3g - 3$, of which $H^1(C, T_C)$ is the part that keeps every node, that is, the deformations of the normalization with its marked points.

**Theorem 13.2.15 (Deligne and Mumford; cited).** For $g \geq 2$:

1. $\overline{\mathcal{M}}_g$ is a Deligne-Mumford stack, proper and smooth over $\operatorname{Spec} \mathbb{Z}$ of relative dimension $3g - 3$, and $\mathcal{M}_g$ is open and dense in every fibre;
2. the complement $\overline{\mathcal{M}}_g \setminus \mathcal{M}_g$ is a divisor with normal crossings relative to $\operatorname{Spec} \mathbb{Z}$: at a stable curve $C$ over $k$ with nodes $p_1, \dots, p_\delta$, the complete local ring of $\overline{\mathcal{M}}_g$ is $W(k)[[t_1, \dots, t_{3g-3}]]$, the universal curve near $p_j$ has the local equation $xy = t_j$, and the boundary is $\{t_1 \cdots t_\delta = 0\}$;
3. the geometric fibres of $\overline{\mathcal{M}}_g \to \operatorname{Spec} \mathbb{Z}$ are irreducible.

Lean: not yet in Lean.

This is in DM69, Sections 1 and 5. Properness is the valuative criterion, which is Theorem 13.2.21 and Theorem 13.2.22 of Section 3 over a field of characteristic $0$. Irreducibility in characteristic $p$ was the aim of the paper: $\overline{\mathcal{M}}_g$ is irreducible over $\mathbb{C}$ by the topology of Riemann surfaces, and properness and smoothness over $\mathbb{Z}$ give the irreducibility of every fibre.

**Proposition 13.2.16 (the boundary divisors).** A stable curve of genus $g$ with exactly one node is one of the following:

1. an irreducible curve whose normalization is a smooth curve of genus $g - 1$, with two points identified;
2. the union of smooth curves of genera $i$ and $g - i$, with $1 \leq i \leq g - 1$, meeting in one point.

Let $\Delta_0 \subseteq \overline{\mathcal{M}}_g$ be the closure of the curves of type 1 and, for $1 \leq i \leq \lfloor g/2 \rfloor$, let $\Delta_i$ be the closure of the curves of type 2 with genera $\{i, g - i\}$. Then $\overline{\mathcal{M}}_g \setminus \mathcal{M}_g = \Delta_0 \cup \Delta_1 \cup \dots \cup \Delta_{\lfloor g/2 \rfloor}$, and each $\Delta_i$ is irreducible of dimension $3g - 4$.

Lean: not yet in Lean.

**Theorem 13.2.17 (projectivity of the coarse space; Mumford, Gieseker, Knudsen and Kollár; cited).** The stack $\overline{\mathcal{M}}_g$ has a coarse moduli space $\overline{M}_g$, which is a projective variety over every algebraically closed field and contains the coarse space $M_g$ as a dense open subset. For $m \geq 2$ let $\lambda_m = \det f_* \omega_{\mathcal{C}/\overline{\mathcal{M}}_g}^{\otimes m}$ on the stack, where $f \colon \mathcal{C} \to \overline{\mathcal{M}}_g$ is the universal curve. A positive power of $\lambda_m$ is the pullback of a line bundle on $\overline{M}_g$, and this line bundle is ample for $m$ large enough.

Lean: not yet in Lean.

Mumford (Mum77) and Gieseker (Gie82) prove projectivity by geometric invariant theory: Mumford proves that the Chow points of $m$-canonically embedded stable curves are stable for $m \geq 5$, and Gieseker that their Hilbert points are stable for $m \geq 10$, and the quotient of the stable locus is projective. Knudsen (Knu83) constructs the line bundles $\lambda_m$ on the base of every family and proves projectivity by them. Kollár (Kol90) proves that $f_* \omega_{C/S}^{\otimes m}$ is nef for every stable curve over a smooth projective curve $S$, and deduces projectivity from a general ampleness lemma; this is the method that extends to higher dimension and is the subject of the Chapter on boundedness, properness and projectivity.

### Proof in words

The positivity of $\omega_C$ on every component of a stable curve kills $H^1$ of its powers by Serre duality, so their sections have the dimension given by Riemann-Roch, independent of the curve; this makes the tricanonical embedding uniform and gives the Hilbert scheme construction. The deformation space is computed by the local-to-global spectral sequence for $\operatorname{Ext}$. The global vector fields and the second cohomology vanish, the sheaf $\mathcal{E}xt^1(\Omega_C, \mathcal{O}_C)$ is a skyscraper of length one at each node, and the dimension $3g - 3$ comes out of Riemann-Roch on the components of the normalization. A curve with one node is either irreducible or separated by the node, and counting moduli of the pieces gives the dimension of the boundary divisors.

### Examples

**Example 13.2.18 (the strata of $\overline{M}_2$).** By Theorem 13.2.15, the curves with a given dual graph with $\delta$ edges form a locally closed subset of $\overline{M}_g$ of dimension $3g - 3 - \delta$, the locus $t_1 = \dots = t_\delta = 0$ near each of its points. For $g = 2$ the seven types of Example 13.2.8 give strata of dimensions $3, 2, 1, 2, 1, 0, 0$. The divisor $\Delta_0$ contains the types with a node that does not disconnect the curve, which are types 2, 3, 5, 6 and 7, and $\Delta_1$ contains the types with a node that disconnects the curve, which are types 4, 5 and 6. At a curve of type 7 three branches of $\Delta_0$ meet, one for each node. The stratum of type 4 is the set of unordered pairs of elliptic curves, isomorphic to the symmetric square of the $j$-line, of dimension $2 = 3g - 4$.

**Example 13.2.19 (the local equation of a node).** Let $C \to T$ be a family of curves over a germ of a smooth curve with local parameter $t$, and suppose that near a node $p$ of $C_0$ the total space has the equation $xy = t^k$ for some $k \geq 1$. For $k = 1$ the total space is regular at $p$. For $k \geq 2$ it has a surface singularity of type $A_{k-1}$ at $p$, the Du Val singularity $xy = z^k$. A base change $t = s^e$ turns $xy = t^k$ into $xy = s^{ke}$. So a family that is regular at a node becomes singular after base change. The minimal resolution of $xy = t^k$ is a chain of $k - 1$ smooth rational curves of self-intersection $-2$ in the fibre over $0$ (Theorem 4.3.19 with $\frac1k(1, k - 1)$), and the resolved fibre near $p$ is a chain of $k + 1$ curves: the two branches of $C_0$ and the $k - 1$ exceptional curves. This is how semistable but not stable fibres arise in Section 3.

**Example 13.2.20 (dimension counts).** Proposition 13.2.12 with $m = 2$ gives $h^0(\omega_C^{\otimes 2}) = 3g - 3$, which for smooth $C$ is $h^1(T_C)$ by Serre duality, the dimension of $M_g$. For $g = 2$ every smooth curve is a double cover of $\mathbb{P}^1$ branched at $6$ points, by Example P5.2.4, and the count $6 - \dim \mathrm{PGL}(2) = 3$ agrees. The dimension of $\Delta_0$ is the dimension $3(g - 1) - 3 + 2$ of the space of curves of genus $g - 1$ with two marked points, and that of $\Delta_i$ is $(3i - 3 + 1) + (3(g - i) - 3 + 1) = 3g - 4$.

### Proof

*Proof of Proposition 13.2.12.* By Theorem P4.7.18 on the Cohen-Macaulay curve $C$, $H^1(C, \omega_C^{\otimes m})$ is dual to $H^0(C, \omega_C^{\otimes (1 - m)})$. Since $\mathcal{O}_C \to \nu_* \mathcal{O}_{C^\nu}$ is injective, a section of a line bundle $L$ on $C$ is zero if its pullback to every $C_i^\nu$ is zero. For $m \geq 2$ the pullback of $\omega_C^{\otimes (1 - m)}$ to $C_i^\nu$ has degree $(1 - m)(2 g_i - 2 + n_i) < 0$ by Propositions 13.2.4 and 13.2.5, so it has no nonzero sections, and $H^1(\omega_C^{\otimes m}) = 0$. By Proposition 13.2.3, $h^0(\omega_C^{\otimes m}) = \chi(\omega_C^{\otimes m}) = m(2g - 2) + 1 - g = (2m - 1)(g - 1)$.

For a family, $\omega_{C/S}^{\otimes m}$ is invertible and flat over $S$, and its restriction to each fibre is $\omega_{C_s}^{\otimes m}$, whose $H^1$ vanishes. By Theorem P4.5.14, $R^1 f_* \omega_{C/S}^{\otimes m} = 0$ and $f_* \omega_{C/S}^{\otimes m}$ is locally free and commutes with base change, of rank $h^0(\omega_{C_s}^{\otimes m}) = (2m - 1)(g - 1)$. $\square$

*Proof of Proposition 13.2.14.* First the local computation at a node. Let $R = k[[x, y]]/(xy)$. Then $\Omega_R = (R \, dx \oplus R \, dy)/(y \, dx + x \, dy)$, and the map $R \to R^2$, $1 \mapsto (y, x)$, is injective, since an element killed by $x$ and by $y$ lies in $(y) \cap (x) = 0$. So $0 \to R \to R^2 \to \Omega_R \to 0$ is a free resolution, $\operatorname{Ext}^q_R(\Omega_R, R) = 0$ for $q \geq 2$, and
$$\operatorname{Ext}^1_R(\Omega_R, R) = \operatorname{coker}\big( R^2 \to R, \ (a, b) \mapsto a y + b x \big) = R/(x, y) = k.$$
At a smooth point $\Omega_C$ is invertible and the higher $\mathcal{E}xt$ sheaves vanish. So $\mathcal{E}xt^q(\Omega_C, \mathcal{O}_C) = 0$ for $q \geq 2$, and $\mathcal{E}xt^1(\Omega_C, \mathcal{O}_C)$ is a skyscraper sheaf with stalk $k$ at each node; here the stalks of the coherent sheaves $\mathcal{E}xt^q$ are computed after completion, which is faithfully flat.

The local-to-global spectral sequence $E_2^{p, q} = H^p(C, \mathcal{E}xt^q(\Omega_C, \mathcal{O}_C)) \Rightarrow \operatorname{Ext}^{p+q}(\Omega_C, \mathcal{O}_C)$ has $E_2^{p, q} = 0$ for $p \geq 2$, since $C$ is a curve, for $q \geq 2$, and for $p \geq 1$, $q = 1$, since $\mathcal{E}xt^1$ has finite support. So $\operatorname{Ext}^2 = 0$, and the five-term sequence gives
$$0 \to H^1(C, T_C) \to \operatorname{Ext}^1(\Omega_C, \mathcal{O}_C) \to H^0(C, \mathcal{E}xt^1(\Omega_C, \mathcal{O}_C)) \to H^2(C, T_C) = 0,$$
which is the exact sequence of the statement.

For the dimension, $H^0(C, T_C) = 0$ by Proposition 13.2.7, and $H^i(C, T_C) = \bigoplus_i H^i(C_i^\nu, T_{C_i^\nu}(-N_i))$ since $\nu$ is finite. Theorem P5.1.10 on each $C_i^\nu$ gives
$$h^1(C, T_C) = - \sum_{i} \chi\big( T_{C_i^\nu}(-N_i) \big) = - \sum_i (2 - 2 g_i - n_i + 1 - g_i) = \sum_i (3 g_i - 3 + n_i).$$
With $\sum_i n_i = 2 \delta$ and Proposition 13.2.3,
$$\dim \operatorname{Ext}^1(\Omega_C, \mathcal{O}_C) = 3 \sum_i g_i - 3c + 2 \delta + \delta = 3 \Big( \sum_i g_i + \delta - c \Big) = 3(g - 1). \qquad \square$$

*Proof of Proposition 13.2.16.* Let $C$ be stable with $\delta = 1$. By Proposition 13.2.3, $g = \sum g_i + 2 - c$, and since the single node lies on at most two components, $c \leq 2$. If $c = 1$, the component $C_1$ has the node as its only singular point, $g_1 = g - 1$, and $C$ is the normalization with the two preimages identified. If $c = 2$, the node is the only point of $C_1 \cap C_2$, both components are smooth, $n_1 = n_2 = 1$ and $g_1 + g_2 = g$, and stability $2 g_i - 2 + 1 > 0$ forces $g_i \geq 1$. This proves the first part. By Theorem 13.2.15, every point of the boundary lies on a branch $t_j = 0$, along which only the node $p_j$ is kept, and the general point of each branch is a curve with exactly one node of the same kind as $p_j$, non-separating or separating with the same genera. So the boundary is the union of the $\Delta_i$. Each $\Delta_i$ is the image of a product of moduli spaces of pointed smooth curves, which are irreducible (DM69 and Knu83, cited), so $\Delta_i$ is irreducible, and its dimension is computed in Example 13.2.20. $\square$

### Exercises

1. (A) For the stable curve $C$ of four lines of Example 13.2.10, compute $h^0(\omega_C^{\otimes m})$ for $m \geq 1$ directly from $\omega_C \cong \mathcal{O}_C(1)$ and the sequence $0 \to \mathcal{O}_{\mathbb{P}^2}(m - 4) \to \mathcal{O}_{\mathbb{P}^2}(m) \to \mathcal{O}_C(m) \to 0$, and compare with Proposition 13.2.12.
2. (A) Use Theorem 13.2.15 to show that the curves with a fixed dual graph with $\delta$ edges form a subset of $\overline{M}_g$ of pure dimension $3g - 3 - \delta$, and that the number of irreducible components of the boundary is $\lfloor g/2 \rfloor + 1$.
3. (B) Show that the automorphism group of the curve of type 7 of Example 13.2.8 is isomorphic to $S_3 \times \mathbb{Z}/2$, and compute the automorphism groups of the curves of types 3 and 6 when the components are general.
4. (B) Let $R = k[[x, y]]/(y^2 - x^3)$ with $k$ of characteristic $0$. Show that $\operatorname{Ext}^1_R(\Omega_R, R) \cong k[x]/(x^2)$ has dimension $2$, and identify it with the deformations $y^2 = x^3 + a x + b$. Explain why this does not contradict Theorem 13.2.15.
5. (B) Let $C \to T$ be the family $\{xy = t\}$ of Example 13.2.19 near a node. Show that every deformation of $\{xy = 0\}$ over $k[\varepsilon]/(\varepsilon^2)$ is isomorphic to $xy = c \varepsilon$ for a unique $c \in k$, and identify $c$ with the image of the first-order deformation in $\mathcal{E}xt^1(\Omega_C, \mathcal{O}_C)_p = k$.
6. (C) Determine the closure of each of the seven strata of $\overline{M}_2$ of Example 13.2.18. Show that the closure of the stratum of a dual graph $\Gamma$ is the union of the strata of the graphs $\Gamma'$ from which $\Gamma$ is obtained by contracting edges, where contracting a loop at a vertex raises its weight by one, and draw the resulting partially ordered set.

### Lean

None of these statements is in Lean. Mathlib has neither the Hilbert scheme nor algebraic stacks.

### Notes and history

Mumford constructed the coarse moduli space $M_g$ by geometric invariant theory in 1965. The compactification by stable curves, and the proof that it is a smooth proper stack over $\mathbb{Z}$, are due to Deligne and Mumford (DM69); the paper introduced algebraic stacks in the form now called Deligne-Mumford stacks. Knudsen (Knu83) proved the projectivity of the coarse space $\overline{M}_g$ over $\mathbb{Z}$ and constructed the moduli spaces of pointed stable curves. Mumford (Mum77) and Gieseker (Gie82) gave the proofs by geometric invariant theory, and Kollár (Kol90) gave the proof through semipositivity, which is the one that generalizes to stable varieties. Mumford computed $c_1(\lambda_m) = \lambda + \binom{m}{2} \kappa$ with $\kappa = 12 \lambda - \delta$, where $\lambda = c_1(\lambda_1)$ and $\delta$ is the class of the boundary.
