---
title: The toric variety of a fan
nodes: []
sources: [CLS11, Ful93, Sum74]
reads_with: [CLS11:ch3, Ful93:1.4, Ful93:2.4]
requires: [P8.6, 3.1]
level: core
kind: theorem
status: drafted
drafted_by: writer@claude-opus-5-5
reviewed_by: []
---
## The toric variety of a fan

A fan is a list of cones that fit together, and each cone gives an affine toric variety. This section answers the question: how do these affine pieces glue to one variety $X_\Sigma$, and which properties of $X_\Sigma$ can be read off from the fan?

### A worked example

Take the fan of the worked example of Section 1.3, with the five rays

$$u_1 = (1,0), \quad u_2 = (1,1), \quad u_3 = (0,1), \quad u_4 = (-1,0), \quad u_5 = (0,-1)$$

and the five cones $\sigma_i = \operatorname{Cone}(u_i, u_{i+1})$, indices mod 5. Put $x = \chi^{(1,0)}$ and $y = \chi^{(0,1)}$. Each $\sigma_i$ is smooth, so $\sigma_i^\vee$ is spanned by the dual basis of $u_i, u_{i+1}$, and each chart is a plane $\mathbb{A}^2$:

| cone | dual basis | chart |
| --- | --- | --- |
| $\sigma_1 = \operatorname{Cone}(u_1, u_2)$ | $(1,-1), (0,1)$ | $\operatorname{Spec} k[x y^{-1}, y]$ |
| $\sigma_2 = \operatorname{Cone}(u_2, u_3)$ | $(1,0), (-1,1)$ | $\operatorname{Spec} k[x, x^{-1} y]$ |
| $\sigma_3 = \operatorname{Cone}(u_3, u_4)$ | $(0,1), (-1,0)$ | $\operatorname{Spec} k[y, x^{-1}]$ |
| $\sigma_4 = \operatorname{Cone}(u_4, u_5)$ | $(-1,0), (0,-1)$ | $\operatorname{Spec} k[x^{-1}, y^{-1}]$ |
| $\sigma_5 = \operatorname{Cone}(u_5, u_1)$ | $(0,-1), (1,0)$ | $\operatorname{Spec} k[y^{-1}, x]$ |

For instance $(1,-1)$ takes the values $1, 0$ on $u_1, u_2$, and $(0,1)$ takes the values $0, 1$.

Now glue $U_{\sigma_1}$ and $U_{\sigma_2}$. They meet in the ray $\tau = \operatorname{Cone}(u_2)$. The form $m = (1,-1)$ is $\ge 0$ on $\sigma_1$, $\le 0$ on $\sigma_2$ (it takes the value $-1$ on $u_3$), and vanishes on $u_2$, so it cuts out $\tau$ in both cones. With the coordinates $(a, b) = (x/y, y)$ on $U_{\sigma_1}$ and $(c, d) = (x, y/x)$ on $U_{\sigma_2}$, the overlap $U_\tau$ is $\{a \neq 0\}$ in the first chart and $\{d \neq 0\}$ in the second, and the gluing map is

$$c = ab, \qquad d = a^{-1}.$$

On semigroups, $S_\tau = \tau^\vee \cap M$ is spanned by $\pm (1,-1)$ and $(0,1)$, so $k[S_\tau] = k[(x/y)^{\pm 1}, y]$. This is $k[S_{\sigma_1} + S_{\sigma_2}]$, since $S_{\sigma_2}$ contains $(-1,1) = -m$, as Theorem 3.2.19 says.

These two charts are the two charts of the blow-up of $\mathbb{A}^2 = \operatorname{Spec} k[x,y]$ at the origin, the one with the coordinates $x, y/x$ and the one with the coordinates $x/y, y$. Without $u_2$ the fan is the fan of $\mathbb{P}^1 \times \mathbb{P}^1$, and $\operatorname{Cone}(u_1, u_3)$ has the chart $\operatorname{Spec} k[x, y]$. So $X_\Sigma$ is the blow-up of $\mathbb{P}^1 \times \mathbb{P}^1$ at the fixed point of $\operatorname{Cone}(u_1, u_3)$ (Section 2.5 makes this precise). The exceptional curve is $\{b = 0\}$ in the first chart and $\{c = 0\}$ in the second: the coordinates that vanish there are the dual basis vectors that take the value $1$ on $u_2$.

Lemma 3.2.21 can be seen in the coordinates. The lattice point $u = (2,1) = u_1 + u_2$ lies in the interior of $\sigma_1$, and $\lambda^u(t) = (t^2, t)$ has $(a, b) = (t, t)$, which tends to the origin of $U_{\sigma_1}$. The point $u = (1,1) = u_2$ gives $\lambda^u(t) = (t, t)$, so $(a, b) = (1, t)$, which tends to the point $(1, 0)$ of the exceptional curve. The point $u = (1,-1)$ lies in no cone of $\Sigma$ other than $\sigma_5$, and indeed $\lambda^u(t) = (t, t^{-1})$ has the coordinates $(y^{-1}, x) = (t, t)$ in $U_{\sigma_5}$, which tend to $(0,0)$, while in $U_{\sigma_1}$ the coordinate $b = t^{-1}$ has no limit.

### Statement

**Definition 3.2.18 (the toric variety $X_\Sigma$).** Let $\Sigma$ be a fan in $N_{\mathbb{R}}$. For $\sigma, \sigma' \in \Sigma$ the cone $\tau = \sigma \cap \sigma'$ is a face of both, so by Proposition 3.2.12 $U_\tau$ is an open subset of $U_\sigma$ and of $U_{\sigma'}$. The variety $X_\Sigma$ is obtained by gluing the $U_\sigma$, $\sigma \in \Sigma$, along these open subsets, by the identity of $U_\tau$. All the gluing maps are the identity on the torus $T_N = U_{\{0\}}$, so the cocycle condition holds.

**Theorem 3.2.19 (the toric variety of a fan).** $X_\Sigma$ is a normal separated toric variety of dimension $n$ with torus $T_N$. For $\sigma, \sigma' \in \Sigma$,

$$U_\sigma \cap U_{\sigma'} = U_{\sigma \cap \sigma'}, \qquad S_{\sigma \cap \sigma'} = S_\sigma + S_{\sigma'}.$$

Lean: $X_\Sigma$ is `MinimalModel.Toric.Fan.toricVariety` and its charts are `MinimalModel.Toric.Fan.toricChart` (in `MinimalModel/Toric/ToricVariety.lean`). Separatedness is `MinimalModel.Toric.Fan.isSeparated_toricVariety`, and the first formula is `MinimalModel.Toric.Fan.range_toricChart_inf` (in `MinimalModel/Toric/ToricVarietySeparated.lean`). The second formula is `MinimalModel.Toric.Fan.dualMonoid_inf` (in `MinimalModel/Toric/Separation.lean`). Integrality, normality and dimension are `MinimalModel.Toric.Fan.isIntegral_toricVariety` (in `MinimalModel/Toric/ToricVarietyIntegral.lean`), `MinimalModel.Toric.Fan.isNormalScheme_toricVariety` (in `MinimalModel/Toric/ToricVarietyNormal.lean`) and `MinimalModel.Toric.Fan.topologicalKrullDim_toricVariety` (in `MinimalModel/Toric/ToricVarietyDimension.lean`). The action of $T_N$ on $X_\Sigma$ is not yet in Lean.

**Theorem 3.2.20 (Sumihiro).** Every normal separated toric variety with torus $T_N$ is isomorphic to $X_\Sigma$ for a unique fan $\Sigma$ in $N_{\mathbb{R}}$, by an isomorphism that is the identity on $T_N$.

Lean: not yet in Lean.

**Lemma 3.2.21 (limits of one-parameter subgroups).** Let $\sigma$ be a strongly convex rational polyhedral cone and $u \in N$. Then $\lim_{t \to 0} \lambda^u(t)$ exists in $U_\sigma$ if and only if $u \in \sigma$. Here the limit exists means that $\lambda^u \colon k^* \to T_N \subset U_\sigma$ extends to a morphism $\mathbb{A}^1 \to U_\sigma$.

Lean: the curve $\lambda^u$ is `MinimalModel.Toric.Fan.oneParamPoint`, a point of $X_\Sigma$ over the field $k((t))$ of Laurent series, and `MinimalModel.Toric.Fan.not_exists_lift` says that it does not extend to $\operatorname{Spec} k[[t]]$ when $u$ lies in no cone of $\Sigma$ (both in `MinimalModel/Toric/Complete.lean`). The key step, a point $m \in S_\sigma$ with $\langle m, u \rangle < 0$ for $u \notin \sigma$, is `MinimalModel.Toric.exists_mem_dualMonoid_dotProduct_neg` (same file). The direction "if $u \in \sigma$ then the limit exists" is not yet in Lean.

**Theorem 3.2.22 (smooth and complete).** Let $\Sigma$ be a fan.

1. $X_\Sigma$ is smooth if and only if every cone of $\Sigma$ is smooth.
2. $X_\Sigma$ is complete if and only if $\Sigma$ is complete.

Lean: part 1 is not yet in Lean. In part 2, "complete variety implies complete fan" is `MinimalModel.Toric.Fan.isComplete_of_universallyClosed` (in `MinimalModel/Toric/Complete.lean`). The converse is the statement `MinimalModel.Toric.CompleteToricProper` (in `MinimalModel/Statements/ToricProper.lean`). It is proved for projective fans by `MinimalModel.Toric.completeToricProper_of_isProjectiveFan` (in `MinimalModel/Toric/CompleteProper.lean`), and the general case is open in Lean.

### Proof in words

The gluing is separated because of the separation lemma. A variety covered by affine open sets $U_i$ is separated when each $U_i \cap U_j$ is affine and the restriction maps $\mathcal{O}(U_i) \otimes \mathcal{O}(U_j) \to \mathcal{O}(U_i \cap U_j)$ are onto. For two cones, the form $m$ of Lemma 3.1.21 cuts out $\tau = \sigma \cap \sigma'$ in both, so $S_\tau = S_\sigma + \mathbb{Z}_{\ge 0}(-m)$, and $-m$ lies in $S_{\sigma'}$. So $S_\tau = S_\sigma + S_{\sigma'}$, and the map on rings is onto.

The criterion for completeness rests on Lemma 3.2.21. A point $\lambda^u(t)$ has the coordinates $t^{\langle m, u \rangle}$, $m \in S_\sigma$, and these have a limit at $t = 0$ exactly when all the exponents are nonnegative, which means $u \in (\sigma^\vee)^\vee = \sigma$. If $X_\Sigma$ is complete, every curve $\lambda^u$ has a limit, so every lattice point is in $|\Sigma|$. The converse uses the valuative criterion, which for a toric variety may be tested on curves whose generic point lies in the torus; it is cited.

### Examples

**Example 3.2.23 (the projective line).** The fan of $\mathbb{P}^1$ (Example 3.1.23) has the cones $\mathbb{R}_{\ge 0}$, $\mathbb{R}_{\le 0}$ and $\{0\}$. The charts are $\operatorname{Spec} k[x]$ and $\operatorname{Spec} k[x^{-1}]$, glued along $\operatorname{Spec} k[x^{\pm 1}]$. This is $\mathbb{P}^1$ with $x = x_1 / x_0$. The limits of $\lambda^{1}(t) = t$ and $\lambda^{-1}(t) = t^{-1}$ at $t = 0$ are the points $0$ and $\infty$.

**Example 3.2.24 (the projective plane).** The fan of $\mathbb{P}^2$ (Example 3.1.24) has rays $u_0 = -e_1 - e_2$, $u_1 = e_1$, $u_2 = e_2$. Put $x = \chi^{e_1^*}$ and $y = \chi^{e_2^*}$. The cone $\operatorname{Cone}(u_1, u_2)$ has the dual generators $e_1^*, e_2^*$ and the chart $\operatorname{Spec} k[x, y]$. The cone $\operatorname{Cone}(u_2, u_0)$ has the dual generators $(-1, 0)$ and $(-1, 1)$, which form a basis of $M$, and the chart $\operatorname{Spec} k[x^{-1}, x^{-1} y]$. The cone $\operatorname{Cone}(u_0, u_1)$ has the chart $\operatorname{Spec} k[y^{-1}, x y^{-1}]$. With $x = x_1/x_0$ and $y = x_2/x_0$ these are the three standard charts $\{x_0 \neq 0\}$, $\{x_1 \neq 0\}$, $\{x_2 \neq 0\}$ of $\mathbb{P}^2$, and the gluing is the usual one. The torus is $\{x_0 x_1 x_2 \neq 0\}$. The same computation with the fan of Example 3.1.24 in $\mathbb{R}^n$ gives $\mathbb{P}^n$.

**Example 3.2.25 (the Hirzebruch surface).** The fan of $\mathbb{F}_n$ (Example 3.1.25) has four smooth cones, so $X_\Sigma$ is a smooth complete surface covered by four copies of $\mathbb{A}^2$. The cones $\operatorname{Cone}(u_1, u_2)$ and $\operatorname{Cone}(u_2, u_3)$ give the charts $\operatorname{Spec} k[x, y]$ and $\operatorname{Spec} k[x^{-1}, x^n y]$, since $(-1, 0), (n, 1)$ is the dual basis of $u_3 = (-1, n), u_2 = (0, 1)$. Section 5 shows that the projection to the first coordinate makes $X_\Sigma$ a $\mathbb{P}^1$-bundle over $\mathbb{P}^1$, and it is the Hirzebruch surface $\mathbb{P}(\mathcal{O} \oplus \mathcal{O}(n))$ (Cox-Little-Schenck, Chapter 3).

**Example 3.2.26 (the line with a doubled origin).** Take two copies of $\mathbb{A}^1 = U_{\mathbb{R}_{\ge 0}}$ and glue them along $k^* = U_{\{0\}}$. The result is a toric variety with torus $k^*$, and it is not separated. It does not come from a fan, because the two cones are the same cone $\mathbb{R}_{\ge 0}$, and their intersection is not the face $\{0\}$ along which they are glued. On rings, $S_{\{0\}} = \mathbb{Z}$, but $S_{\mathbb{R}_{\ge 0}} + S_{\mathbb{R}_{\ge 0}} = \mathbb{Z}_{\ge 0}$, so the map $k[x] \otimes k[x] \to k[x^{\pm 1}]$ is not onto. The two curves $t \mapsto t$ into the two copies have two different limits at $t = 0$.

**Example 3.2.27 (a fan that is not complete).** Remove the cone $\operatorname{Cone}(u_0, u_1)$ from the fan of $\mathbb{P}^2$, but keep its rays. The new fan gives $\mathbb{P}^2$ minus the point $(0 : 0 : 1)$. The lattice point $u = (1, -1) = 2 u_1 + u_0$ is not in its support, and by Lemma 3.2.21 the curve $\lambda^u(t) = (1 : t : t^{-1})$ has no limit in it: in $\mathbb{P}^2$ the limit is $(0 : 0 : 1)$, which was removed.

### Proof

*Proof of Theorem 3.2.19.* The torus $T_N$ is an open subset of each $U_\sigma$, and the gluing maps are the identity on it. So $T_N$ is an open dense subset of the irreducible scheme $X_\Sigma$, and the actions of $T_N$ on the $U_\sigma$ (Theorem 3.2.11) agree on the overlaps, so they glue. Normality is local, so it holds by Theorem 3.2.11. By construction $U_\sigma \cap U_{\sigma'} = U_\tau$ with $\tau = \sigma \cap \sigma'$. By Lemma 3.1.21 there is $m \in \sigma^\vee \cap (-\sigma')^\vee \cap M$ with $\tau = \sigma \cap m^\perp = \sigma' \cap m^\perp$. By Proposition 3.2.12, $S_\tau = S_\sigma + \mathbb{Z}_{\ge 0}(-m)$, and $-m \in S_{\sigma'}$. So $S_\tau \subset S_\sigma + S_{\sigma'}$. The other inclusion holds because $\tau \subset \sigma$ and $\tau \subset \sigma'$. So the map $k[S_\sigma] \otimes k[S_{\sigma'}] \to k[S_\tau]$, $\chi^a \otimes \chi^b \mapsto \chi^{a + b}$, is onto. This map is the comorphism of the diagonal $U_\tau \to U_\sigma \times U_{\sigma'}$, so the diagonal is a closed immersion on each $U_\sigma \times U_{\sigma'}$, and $X_\Sigma$ is separated. $\square$

*Proof of Theorem 3.2.20.* This is cited without proof (Sumihiro 1974; Cox-Little-Schenck, Chapter 3). The key step is Sumihiro's theorem: every point of a normal variety with a torus action has an affine open neighbourhood that is invariant under the torus. Each invariant affine open set is $U_\sigma$ by Theorem 3.2.11, and the cones that arise form a fan. $\square$

*Proof of Lemma 3.2.21.* For $m \in S_\sigma$, the function $\chi^m \circ \lambda^u$ on $k^*$ is $t^{\langle m, u \rangle}$. The morphism $\lambda^u$ extends to $\mathbb{A}^1 \to U_\sigma$ exactly when the comorphism $k[S_\sigma] \to k[t^{\pm 1}]$ lands in $k[t]$, that is, when $\langle m, u \rangle \ge 0$ for all $m \in S_\sigma$. Since $S_\sigma$ spans the cone $\sigma^\vee$, this means $u \in (\sigma^\vee)^\vee = \sigma$ (Theorem 3.1.3). $\square$

*Proof of Theorem 3.2.22.* Part 1 follows from Theorem 3.2.13, since the $U_\sigma$ form an open cover and smoothness is local. For part 2, suppose that $X_\Sigma$ is complete and let $u \in N$. A morphism from $k^*$ to a complete variety extends to $\mathbb{A}^1$, by the valuative criterion of properness. The extension maps $0$ into some $U_\sigma$, and so it maps an open neighbourhood $V$ of $0$ into $U_\sigma$. Its comorphism sends each $\chi^m$, $m \in S_\sigma$, to $t^{\langle m, u \rangle}$, and this function is regular at $0$. So $\langle m, u \rangle \ge 0$ for all $m \in S_\sigma$, and $u \in \sigma$ as in the proof of Lemma 3.2.21. So $N \subset |\Sigma|$. Since $|\Sigma|$ is a finite union of closed cones, it is closed and stable under positive scaling, so $N_{\mathbb{Q}} \subset |\Sigma|$ and then $|\Sigma| = N_{\mathbb{R}}$. The converse is cited without proof (Cox-Little-Schenck, Chapter 3): when $|\Sigma| = N_{\mathbb{R}}$, the valuative criterion reduces to the existence of limits of one-parameter subgroups, and each such limit exists by Lemma 3.2.21. $\square$

### Exercises

1. (A) Write down the four charts of $\mathbb{F}_n$ and the gluing maps between them.
2. (A) Show that the fan of $\mathbb{P}^1 \times \mathbb{P}^1$ gives the product variety, and more generally that $X_{\Sigma_1 \times \Sigma_2} \cong X_{\Sigma_1} \times X_{\Sigma_2}$.
3. (B) Find a toric variety with torus $(k^*)^2$ that is glued from the charts of the cones $\operatorname{Cone}(e_1, e_2)$ and $\operatorname{Cone}(e_1 + e_2, -e_1 + e_2)$ of Example 3.1.27 along the torus, and show that it is not separated.
4. (B) In the proof of Theorem 3.2.19, why is the diagonal a closed immersion once each map $k[S_\sigma] \otimes k[S_{\sigma'}] \to k[S_\tau]$ is onto? State the criterion that is used.
5. (B) Let $\Sigma$ be the fan in $\mathbb{R}^2$ with the rays $e_1$, $e_2$, $-e_1$, $-e_2$ and only the three cones $\operatorname{Cone}(e_1, e_2)$, $\operatorname{Cone}(e_2, -e_1)$, $\operatorname{Cone}(-e_1, -e_2)$ of dimension 2. Identify $X_\Sigma$ as an open subset of $\mathbb{P}^1 \times \mathbb{P}^1$, and find a one-parameter subgroup with no limit.
6. (A) In the worked example, compute $\lambda^u(t)$ for $u = (-1,-1)$ in the coordinates $(x^{-1}, y^{-1})$ of $U_{\sigma_4}$, and find its limit at $t = 0$. Which cone contains $u$ in its interior? (Answer: $(t, t)$, with limit the origin of $U_{\sigma_4}$, the fixed point of $\sigma_4 = \operatorname{Cone}(u_4, u_5)$; indeed $u = u_4 + u_5$.)
7. (B) In the worked example, show that $\sigma_1 \cap \sigma_3 = \{0\}$ and that $S_{\sigma_1} + S_{\sigma_3} = M$, by writing $x$ and $y^{-1}$ as products of the coordinates $x/y$, $y$ of $U_{\sigma_1}$ and $y$, $x^{-1}$ of $U_{\sigma_3}$. Find all $m = (a, b) \in M$ that separate $\sigma_1$ and $\sigma_3$ as in Lemma 3.1.21, that is, $m \ge 0$ on $\sigma_1$, $m \le 0$ on $\sigma_3$, and $\sigma_1 \cap m^\perp = \sigma_3 \cap m^\perp = \{0\}$. (Hint: test $m$ on $u_1, u_2, u_3, u_4$. Answer: $x = (x/y) \cdot y$ and $y^{-1} = (x/y) \cdot x^{-1}$; the separating forms are those with $b < 0 < a + b$, for example $m = (2,-1)$, with the values $2, 1, -1, -2$ on $u_1, u_2, u_3, u_4$.)

### Lean

The Lean library has fans, `MinimalModel.Toric.Fan` (in `MinimalModel/Toric/Fan.lean`), with the condition that two cones meet in a common face (the field `MinimalModel.Toric.Fan.inter_face`). It has complete fans, `MinimalModel.Toric.Fan.IsComplete` (same file), and the fans of $\mathbb{P}^1$ and $\mathbb{P}^2$ are complete, `MinimalModel.Toric.P1.isComplete` and `MinimalModel.Toric.P2.isComplete` (in `MinimalModel/Toric/Examples.lean`). The variety of a fan is built as follows.

- Status, the gluing: `MinimalModel.Toric.Fan.chartFunctor` (in `MinimalModel/Toric/Chart.lean`) sends each cone $\sigma$ to $U_\sigma$ and each face inclusion to the open immersion of Proposition 3.2.12. `MinimalModel.Toric.Fan.toricVariety` (in `MinimalModel/Toric/ToricVariety.lean`) is its colimit, and `MinimalModel.Toric.Fan.toricChart`, `MinimalModel.Toric.Fan.isOpenImmersion_toricChart` and `MinimalModel.Toric.Fan.exists_toricChart_eq` (same file) say that the charts are open and cover $X_\Sigma$. `MinimalModel.Toric.Fan.compactSpace_toricVariety` (same file) says that $X_\Sigma$ is quasi-compact.
- Status, Theorem 3.2.19: `MinimalModel.Toric.Fan.dualMonoid_inf` (in `MinimalModel/Toric/Separation.lean`) is $S_{\sigma \cap \sigma'} = S_\sigma + S_{\sigma'}$, and `MinimalModel.Toric.Fan.interTensorMap_surjective` (in `MinimalModel/Toric/InterTensor.lean`) is the surjectivity of $k[S_\sigma] \otimes k[S_{\sigma'}] \to k[S_{\sigma \cap \sigma'}]$. Then `MinimalModel.Toric.isClosedImmersion_interToProd`, `MinimalModel.Toric.Fan.range_toricChart_inf`, `MinimalModel.Toric.Fan.isSeparated_toricVarietyHom` and `MinimalModel.Toric.Fan.isSeparated_toricVariety` (in `MinimalModel/Toric/ToricVarietySeparated.lean`) give the separatedness. The structure morphism $X_\Sigma \to \operatorname{Spec} k$ is `MinimalModel.Toric.Fan.toricVarietyHom`, and `MinimalModel.Toric.Fan.locallyOfFiniteType_toricVarietyHom`, `MinimalModel.Toric.Fan.irreducibleSpace_toricVariety` and `MinimalModel.Toric.Fan.isIntegral_toricVariety` (in `MinimalModel/Toric/ToricVarietyIntegral.lean`) say that $X_\Sigma$ is of finite type and integral. `MinimalModel.Toric.Fan.isNormalScheme_toricVariety` (in `MinimalModel/Toric/ToricVarietyNormal.lean`) gives normality, `MinimalModel.Toric.Fan.topologicalKrullDim_toricVariety` (in `MinimalModel/Toric/ToricVarietyDimension.lean`) gives dimension $n$, and `MinimalModel.Toric.Fan.toNormalVariety` (in `MinimalModel/Toric/ToricNormalVariety.lean`) packages $X_\Sigma$ as a normal variety.
- Status, Lemma 3.2.21 and Theorem 3.2.22: as stated after them, only the direction "complete variety implies complete fan" is proved in general, by `MinimalModel.Toric.Fan.isComplete_of_universallyClosed`. Theorem 3.2.20 (Sumihiro) and part 1 of Theorem 3.2.22 are not yet in Lean.
- Mathlib: separatedness is `AlgebraicGeometry.Scheme.IsSeparated` and `AlgebraicGeometry.IsSeparated` (in `Mathlib/AlgebraicGeometry/Morphisms/Separated.lean`), closed immersions are `AlgebraicGeometry.IsClosedImmersion` (in `Mathlib/AlgebraicGeometry/Morphisms/ClosedImmersion.lean`), integral schemes are `AlgebraicGeometry.IsIntegral` (in `Mathlib/AlgebraicGeometry/Properties.lean`), and completeness is `AlgebraicGeometry.UniversallyClosed` and `AlgebraicGeometry.IsProper` (in `Mathlib/AlgebraicGeometry/Morphisms/UniversallyClosed.lean` and `Mathlib/AlgebraicGeometry/Morphisms/Proper.lean`). The valuative criterion is `AlgebraicGeometry.UniversallyClosed.eq_valuativeCriterion` (in `Mathlib/AlgebraicGeometry/ValuativeCriterion.lean`).
- Fidelity: Lean builds $X_\Sigma$ as the colimit of the charts over the poset of cones, over any commutative ring $k$. This diagram of open immersions is locally directed, `MinimalModel.Toric.Fan.isLocallyDirected_chartFunctor` (in `MinimalModel/Toric/ToricVariety.lean`), so Mathlib's gluing of locally directed diagrams applies, and the colimit is the gluing of Definition 3.2.18. `MinimalModel.Toric.Fan.IsComplete` is the condition $|\Sigma| = N_{\mathbb{R}}$ on the fan, and "complete variety" is read as "universally closed over $k$" in Lean. Lemma 3.2.21 is used over $k((t))$ and $k[[t]]$ instead of $k^*$ and $\mathbb{A}^1$, which is the form the valuative criterion needs.
- No node of the map covers this section.

### Notes and history

The construction of $X_\Sigma$ by gluing is due to Demazure (1970), for smooth fans, and to Kempf, Knudsen, Mumford and Saint-Donat (1973) in general. Sumihiro (1974) proved the theorem on invariant affine neighbourhoods. Without normality it fails: the nodal cubic curve has an action of $k^*$, and its node has no invariant affine neighbourhood other than the whole curve, which is not affine. A complete toric variety need not be projective. Fulton's book and Oda's book give examples in dimension 3, and Cox-Little-Schenck, Chapter 6, gives the criterion for projectivity by support functions.
