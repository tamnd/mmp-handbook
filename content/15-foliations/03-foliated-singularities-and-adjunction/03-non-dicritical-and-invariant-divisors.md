---
title: Non-dicritical singularities and invariant divisors
nodes: []
sources: [Bru15, McQ08, CS21, CS26]
reads_with: [Bru15:1]
requires: [4.2, P5.6, P5.7]
level: research
kind: theorem
status: drafted
drafted_by: writer@claude-opus-5-5
reviewed_by: []
---
## Non-dicritical singularities and invariant divisors

### Statement

A radial point has a non-invariant exceptional divisor and infinitely many invariant curves through it. This section shows that the two properties are equivalent on a smooth surface, that F-canonical singularities do not have them, and that the boundary of an F-lc pair has no invariant component.

Let $\mathcal{F}$ be a foliation on a smooth surface $X$ and $p \in X$. A *separatrix* at $p$ is an irreducible germ of analytic curve through $p$ that is invariant, as in Theorem 15.2.4.

**Definition 15.3.18 (dicritical points).** The point $p$ is *dicritical* for $\mathcal{F}$ if some exceptional divisor over $X$ with centre $p$ is not invariant. The foliation is *non-dicritical* if no point of $X$ is dicritical.

In higher dimension a foliation is non-dicritical if, for every point $q \in X$ and every birational morphism $\pi \colon Y \to X$, the fibre $\pi^{-1}(q)$ is tangent to $\pi^{-1} \mathcal{F}$ (CS21). By Lemma 15.1.22, a point $p$ with $Q_p = 0$ is dicritical; Example 15.3.7 shows that a dicritical point can have $Q_p \neq 0$.

**Theorem 15.3.19 (separatrices of reduced points).** A reduced singular point of a foliation on a smooth surface has at most two separatrices. A nondegenerate reduced point has exactly two, and they are smooth and tangent to the two eigendirections.

Lean: not yet in Lean.

This theorem is cited from Bru15, Chapter 1 (Briot and Bouquet for nondegenerate points, and the theory of saddle-nodes).

**Theorem 15.3.20 (dicritical points and separatrices).** The point $p$ is dicritical for $\mathcal{F}$ if and only if $\mathcal{F}$ has infinitely many separatrices at $p$.

Lean: not yet in Lean.

**Corollary 15.3.21 (reduced points are not dicritical).** A regular point or a reduced singular point is not dicritical. In particular, it has finitely many separatrices.

Lean: not yet in Lean.

**Theorem 15.3.22 (F-canonical singularities are not dicritical).** A foliation on a smooth surface is non-dicritical at every point where it is F-canonical. A foliation of co-rank $1$ on a normal 3-fold with F-canonical singularities is non-dicritical.

Lean: not yet in Lean.

This theorem is cited: the surface case is part of McQuillan's description of the F-canonical singularities (McQ08), and the case of 3-folds is in CS21.

**Lemma 15.3.23 (the boundary of an F-lc pair).** Let $(\mathcal{F}, \Delta)$ be an F-lc foliated pair on a normal variety. Then no component of $\Delta$ is invariant, and every coefficient of $\Delta$ is at most $1$.

Lean: not yet in Lean.

**Proposition 15.3.24 (a curve through a regular point).** Let $p$ be a regular point of $\mathcal{F}$ and $C$ a smooth curve through $p$ that is not invariant. Then $(\mathcal{F}, C)$ is F-lc at $p$ if and only if $\operatorname{tang}(\mathcal{F}, C, p) = 0$, and in that case it is also F-canonical at $p$.

Lean: not yet in Lean.

### Proof in words

If an exceptional divisor $E$ over $p$ is not invariant, the leaves through the general points of $E$ map to infinitely many separatrices at $p$. If every exceptional divisor is invariant, reduce the singularities with Theorem 15.1.24. A separatrix then lifts to a separatrix at a reduced point of the exceptional set, not contained in it, and each reduced point has room for at most one such lift. The lemma on the boundary is the inequality $a(D) \geq -\epsilon(D)$ for the components $D$ of $\Delta$. For the proposition, a transverse curve stays away from the singular points created by the blow-ups, and a tangent curve passes through the singular point of the first blow-up, where the second blow-up has discrepancy $-1$.

### Examples

**Example 15.3.25 (dicritical nodes).** For the radial point $x \partial_x + y \partial_y$ the separatrices are the lines through the origin, and the exceptional curve of the blow-up is not invariant (Example 15.3.6). For $x \partial_x + 2 y \partial_y$ the separatrices are the axis $x = 0$ and the parabolas $y = c x^2$ for $c \in \mathbb{C}$. After the first blow-up their strict transforms pass through the radial point of Example 15.3.7, and the second exceptional curve $E_2$ is not invariant.

**Example 15.3.26 (one separatrix).** Let $v = x \partial_x + (2 y + x^2) \partial_y$, the F-canonical point of Example 15.3.8. Off the axis $x = 0$, the leaves are the graphs of the solutions of $y' = (2 y + x^2)/x$, that is $y = x^2(\log x + c)$, and none of them extends to an analytic germ at the origin. So the axis $x = 0$ is the only separatrix. This agrees with the proof of Theorem 15.3.20: after the two blow-ups of Example 15.3.8 the strict transform of the axis passes through the reduced point with eigenvalues $(2, -1)$ on $E_1$, and the saddle-node lies at the corner $E_1 \cap E_2$, where both separatrices are exceptional.

**Example 15.3.27 (a tangent curve).** Let $\mathcal{F}$ be generated by $\partial_x$ and $C = \{y = x^2\}$, with $\operatorname{tang}(\mathcal{F}, C, 0) = \dim_{\mathbb{C}} \mathbb{C}\{x, y\}/(y - x^2, 2x) = 1$. Blow up the origin: in the chart $y = x t$, the foliation is generated by $x \partial_x - t \partial_t$ (Example 15.1.25), $E_1 = \{x = 0\}$, and $\tilde C = \{t = x\}$ passes through the singular point $s = (0, 0)$. Here $K_{\mathcal{F}_1} + \tilde C = \pi_1^*(K_{\mathcal{F}} + C) + (1 - 1) E_1$. The point $s$ is reduced with $\nu_s = 1$ and $Q_s = -2 x t \neq 0$, so the blow-up of $s$ gives $a(E_2, \mathcal{F}, C) = 0 - 1 + 1 - 1 - 0 = -1 < 0 = -\epsilon(E_2)$. So $(\mathcal{F}, C)$ is not F-lc at the origin, while $(X, C)$ is lc in the sense of Definition 4.2.1.

**Example 15.3.28 (an invariant line in the boundary).** Let $L$ be an invariant line of a foliation $\mathcal{F}$ on $\mathbb{P}^2$. Then $a(L, \mathcal{F}, tL) = -t < 0 = -\epsilon(L)$ for $t > 0$, so $(\mathcal{F}, tL)$ is not F-lc for any $t > 0$, by Lemma 15.3.23. In the classical setting $(\mathbb{P}^2, L)$ is lc. The invariant line enters the foliated theory through Theorem 15.3.11 instead: $K_{\mathcal{F}}|_L \sim K_L + \operatorname{Diff}_L(\mathcal{F})$, with $\epsilon(L) = 0$ and no $L$ added.

### Proof

*Proof of Theorem 15.3.20.* Let $p$ be dicritical. Every exceptional divisor over $X$ with centre $p$ appears on a smooth surface $\pi \colon Y \to X$ obtained by blow-ups of points over $p$, as in the proof of Theorem 15.3.4. Let $E \subset \pi^{-1}(p)$ be a non-invariant exceptional curve. The singular points of $\mathcal{F}_Y$ and the points where $E$ is tangent to $\mathcal{F}_Y$ are finite in number, so at a general point $y \in E$ the foliation is regular and its leaf $L_y$ is a smooth germ transverse to $E$. Its image $\pi(L_y)$ is an irreducible germ of analytic curve at $p$, invariant since $\pi$ is an isomorphism off $\pi^{-1}(p)$. Its strict transform is $L_y$, which meets $\pi^{-1}(p)$ only at $y$, so different points $y$ give different separatrices.

Let $p$ not be dicritical. By Theorem 15.1.24 there is $\pi \colon Y \to X$, a sequence of blow-ups over $p$, such that $\mathcal{F}_Y$ has reduced singularities along $D = \pi^{-1}(p)$. Every component of $D$ is invariant. Let $S$ be a separatrix at $p$ and $\tilde S$ its strict transform, an invariant irreducible germ not contained in $D$, meeting $D$ at one point $r$. If $r$ were a regular point, the only invariant germ through $r$ would be the leaf through $r$, by the holomorphic flow box theorem, and the component of $D$ through $r$ is invariant, so $\tilde S \subset D$, a contradiction. So $r$ is a reduced singular point. By Theorem 15.3.19 it has at most two separatrices; the components of $D$ through $r$ are separatrices, so $r$ lies on exactly one component of $D$ and $\tilde S$ is the other separatrix at $r$. Hence $S \mapsto r$ is injective into the finite set of singular points of $\mathcal{F}_Y$ on $D$, and there are finitely many separatrices. $\square$

*Proof of Corollary 15.3.21.* The proof of item 2 of Theorem 15.3.4 shows that along every sequence of blow-ups over $p$ each centre is a regular or reduced point, and its blow-up is not dicritical by Example 15.1.25 and Proposition 15.1.23. So every exceptional curve over $p$ is invariant. The last statement follows from Theorem 15.3.20. $\square$

*Proof of Lemma 15.3.23.* Let $D$ be a component of $\Delta$. By Definition 15.3.1, $a(D, \mathcal{F}, \Delta) = -\operatorname{mult}_D \Delta < 0$, and F-lc requires $a(D, \mathcal{F}, \Delta) \geq -\epsilon(D)$. So $\epsilon(D) = 1$, that is $D$ is not invariant, and $\operatorname{mult}_D \Delta \leq 1$. $\square$

*Proof of Proposition 15.3.24.* Choose coordinates at $p$ with $\mathcal{F}$ generated by $\partial_x$ (flow box theorem). Write $K_{\mathcal{F}_Y} + C_Y = \pi^*(K_{\mathcal{F}} + C) + A$ on a surface $Y$ obtained by blow-ups over $p$, with $C_Y$ the strict transform of $C$ and $A$ supported on the exceptional curves. For the blow-up $\sigma$ of a point $r$ with exceptional curve $E'$, the computation of Lemma 15.3.3 together with $\sigma^* C_Y = \tilde C_Y + \operatorname{mult}_r(C_Y) E'$ gives
$$a(E', \mathcal{F}, C) = \operatorname{mult}_r(A) - \operatorname{mult}_r(C_Y) + 1 - \nu_r - \epsilon(E').$$

Let $\operatorname{tang}(\mathcal{F}, C, p) = 0$, so $C$ is transverse to the leaf at $p$. Consider the condition: every point $r$ over $p$ is regular or reduced, $A \geq 0$, and if $r \in C_Y$, then $r$ is a regular point at which $C_Y$ is transverse to $\mathcal{F}_Y$. It holds on $X$. Assume it on $Y$ and blow up $r$. If $r \notin C_Y$, then $a(E') = \operatorname{mult}_r(A) + 1 - \nu_r - \epsilon(E') \geq 0$ as in the proof of Theorem 15.3.4, and $C_Y$ is unchanged near $E'$. If $r \in C_Y$, then $r$ is regular, so $\nu_r = 0$, $E'$ is invariant and $a(E') = \operatorname{mult}_r(A) - 1 + 1 \geq 0$. The only singular point on $E'$ is in the direction of the leaf through $r$ (Example 15.1.25), and $\tilde C_Y$ meets $E'$ in the direction of $C_Y$, which is a different direction. There $E'$ is the leaf and $\tilde C_Y$ is transverse to $E'$, so the condition holds on the blow-up. By induction, every exceptional divisor over $p$ has discrepancy at least $0$, and $C$ itself has $a(C, \mathcal{F}, C) = -1 = -\epsilon(C)$. The same argument applies at every point of $C$ near $p$, since $C$ stays transverse to $\mathcal{F}$ near $p$. So $(\mathcal{F}, C)$ is F-canonical and F-lc at $p$.

Let $\operatorname{tang}(\mathcal{F}, C, p) \geq 1$. Then $C$ is tangent to the leaf $\{y = 0\}$ at $p$, so $C = \{y = g(x)\}$ with $\operatorname{ord}_0 g \geq 2$. In the chart $y = x t$, the strict transform $\tilde C = \{t = g(x)/x\}$ passes through the singular point $s = (0, 0)$ of $\mathcal{F}_1$, which is reduced with $\nu_s = 1$ and $Q_s \neq 0$, as in Example 15.3.27. The first blow-up gives $A = (0 - 1 + 1 - 0) E_1 = 0$ near $s$, and the blow-up of $s$ gives $a(E_2, \mathcal{F}, C) = 0 - 1 + 1 - 1 - 0 = -1 < 0 = -\epsilon(E_2)$. So $(\mathcal{F}, C)$ is not F-lc at $p$. $\square$

### Exercises

1. (A) Let $v = x \partial_x + \lambda y \partial_y$. Find the values of $\lambda$ for which the origin is dicritical, and describe the separatrices in each case.
2. (A) Let $v = x^{k + 1} \partial_x + y \partial_y$ with $k \geq 1$, a saddle-node. Show that the two axes are separatrices, compute $Q_p$, and show that the blow-up of the origin is not dicritical.
3. (B) Let $\mathcal{F}$ be generated by $\partial_x$ and $C = \{y = x^k\}$ with $k \geq 2$. Compute $\operatorname{tang}(\mathcal{F}, C, 0)$ and find a divisor $E$ over the origin with $a(E, \mathcal{F}, C) < -\epsilon(E)$.
4. (B) Let $(\mathcal{F}, \Delta)$ be a foliated pair on a smooth surface with $\mathcal{F}$ regular, and let $\Delta = \sum_i b_i C_i$ with $C_i$ smooth, not invariant, pairwise transverse and transverse to $\mathcal{F}$, and $0 \leq b_i \leq 1$. Show that $(\mathcal{F}, \Delta)$ is F-lc at a point where only one $C_i$ passes, and compute the discrepancy of the blow-up of a point where two of the $C_i$ meet.
5. (B) Show that the foliation of $\mathbb{C}^2$ by the fibres of $x^p y^q$, with $p, q$ coprime positive integers, is non-dicritical at the origin, by computing its linear part, and find its two separatrices.
6. (C) Let $\mathcal{F}$ be generated by $2 y \partial_x + 3 x^2 \partial_y$, the foliation by the fibres of $y^2 - x^3$ of Exercise 6 of the first section. Show that it is non-dicritical at the origin, find all its separatrices, and check Theorem 15.3.20 on the resolution of the cusp. Conclude with Exercise 6 of the first section that a non-dicritical singularity need not be F-lc.

### Lean

None of the statements of this section is in Lean.

### Notes and history

The relation between dicritical points and separatrices on surfaces goes back to the theory of Seidenberg and to Camacho and Sad, and it is presented in Bru15. The definition of non-dicritical foliations in higher dimension and the theorem that F-canonical co-rank $1$ foliations on 3-folds are non-dicritical are in CS21, where non-dicritical singularities are used to control the invariant divisors under the steps of the program. Lemma 15.3.23 explains the role of the invariant divisors: they cannot enter the boundary of an F-lc pair, so in the foliated program they enter through the adjunction formula of Theorem 15.3.13 with $\epsilon(S) = 0$. The survey CS26 discusses these points in general.
