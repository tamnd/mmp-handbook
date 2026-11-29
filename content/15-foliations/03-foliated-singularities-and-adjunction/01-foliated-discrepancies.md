---
title: Foliated discrepancies
nodes: []
sources: [McQ08, CS21, Bru15, CS26]
reads_with: [Bru15:1]
requires: [4.1, 4.2, P5.6, P5.7]
level: research
kind: theorem
status: drafted
drafted_by: writer@claude-opus-5-5
reviewed_by: []
---
## Foliated discrepancies

### Statement

Let $X$ be a normal variety and $\mathcal{F}$ a foliation on $X$. For a birational morphism $\pi \colon Y \to X$ from a normal variety, the *pullback foliation* $\pi^{-1} \mathcal{F}$ is the saturation in $T_Y$ of the subsheaf that agrees with $\mathcal{F}$ on the open set where $\pi$ is an isomorphism. A prime divisor $E$ on $Y$ is *invariant* if $\pi^{-1}\mathcal{F}$ is tangent to $E$ at a general point of $E$, and $\epsilon(E) = 0$ if $E$ is invariant and $\epsilon(E) = 1$ if it is not. On a smooth surface this is Definition 15.1.5.

**Definition 15.3.1 (foliated pairs and discrepancies).** A *foliated pair* $(\mathcal{F}, \Delta)$ on $X$ is a foliation $\mathcal{F}$ with an effective $\mathbb{R}$-divisor $\Delta$ such that $K_{\mathcal{F}} + \Delta$ is $\mathbb{R}$-Cartier. Let $\pi \colon Y \to X$ be a birational morphism from a normal variety and $\mathcal{F}_Y = \pi^{-1} \mathcal{F}$. Write
$$K_{\mathcal{F}_Y} + \pi^{-1}_* \Delta = \pi^*(K_{\mathcal{F}} + \Delta) + \sum_E a(E, \mathcal{F}, \Delta) E,$$
where $E$ runs over the exceptional prime divisors of $\pi$ and $K_{\mathcal{F}_Y}$ is chosen so that $\pi_* K_{\mathcal{F}_Y} = K_{\mathcal{F}}$. The number $a(E, \mathcal{F}, \Delta)$ is the *discrepancy* of $E$. For a prime divisor $D$ on $X$, put $a(D, \mathcal{F}, \Delta) = -\operatorname{mult}_D \Delta$.

The number $a(E, \mathcal{F}, \Delta)$ depends only on the divisor $E$ over $X$ in the sense of Definition 4.1.11: if $Y' \to Y$ is a further birational morphism, the pullback foliations agree off the exceptional set of $Y' \to Y$, so the pushforward of $K_{\mathcal{F}_{Y'}}$ to $Y$ is $K_{\mathcal{F}_Y}$, and the coefficient of $E$ is the same on both models. This is the argument of Theorem 4.1.12.

**Definition 15.3.2 (F-terminal, F-canonical and F-lc singularities).** A foliated pair $(\mathcal{F}, \Delta)$ is *F-terminal*, *F-canonical* or *F-klt* if, for every exceptional divisor $E$ over $X$, one has $a(E, \mathcal{F}, \Delta) > 0$, $a(E, \mathcal{F}, \Delta) \geq 0$ or $a(E, \mathcal{F}, \Delta) > -\epsilon(E)$. It is *F-lc* if $a(E, \mathcal{F}, \Delta) \geq -\epsilon(E)$ for every divisor $E$ over $X$, exceptional or not. The pair has one of these properties *at a point* $p$ if it has it on some neighbourhood of $p$. A foliation $\mathcal{F}$ has one of these properties if the pair $(\mathcal{F}, 0)$ has it.

For the rest of the section, $X$ is a smooth surface, $\mathcal{F}$ a foliation on $X$ and $p \in X$; the notation $\nu$, $Q_p$ is that of Definition 15.1.21 and Lemma 15.1.22.

**Lemma 15.3.3 (the discrepancy of a blow-up).** Let $\pi \colon Y \to X$ be a birational morphism of smooth surfaces with $K_{\mathcal{F}_Y} = \pi^* K_{\mathcal{F}} + \sum_i a_i E_i$, let $r \in Y$ be a point with $\nu_r = \nu(\mathcal{F}_Y, r)$, and let $\sigma \colon Y' \to Y$ be the blow-up of $r$ with exceptional curve $E'$. Then
$$a(E', \mathcal{F}, 0) = \sum_i a_i \operatorname{mult}_r(E_i) + 1 - \nu_r - \epsilon(E').$$
In particular, for the blow-up of $p$ itself, $a(E, \mathcal{F}, 0) = 1 - \nu - \epsilon(E)$: it is $1 - \nu$ if $Q_p \neq 0$, and $-\nu$ if $Q_p = 0$.

Lean: not yet in Lean.

**Theorem 15.3.4 (foliated singularities on a smooth surface).** Let $\mathcal{F}$ be a foliation on a smooth surface $X$ and $p \in X$.

1. $\mathcal{F}$ is F-terminal at $p$ if and only if $p$ is a regular point.
2. If $p$ is a regular point or a reduced singular point, $\mathcal{F}$ is F-canonical at $p$.
3. If $\mathcal{F}$ is F-canonical at $p$ and $p$ is singular, then $\nu(\mathcal{F}, p) = 1$, the blow-up of $p$ is not dicritical, and its exceptional curve has discrepancy $0$.
4. If $\mathcal{F}$ is F-lc at $p$, then $\nu(\mathcal{F}, p) \leq 1$.

Lean: not yet in Lean.

The converse of item 2 is false (Example 15.3.8), and so is the converse of item 4 (Exercise 6). McQuillan describes the F-canonical singularities on smooth surfaces completely (McQ08).

### Proof in words

The blow-up formula of Lemma 15.1.22 says that the blow-up of a point of order $\nu$ changes $K_{\mathcal{F}}$ by $(1 - \nu - \epsilon(E)) E$, and a composition of blow-ups adds the multiplicities of the earlier exceptional curves. At a reduced point every later blow-up is at a regular or reduced point, so every step adds $0$ or $1$ times the new curve, and all discrepancies stay nonnegative. At a regular point the first step adds $1$, and every later centre lies on a curve of positive coefficient, so all discrepancies are at least $1$. At a singular point the first blow-up already gives a discrepancy at most $0$.

### Examples

**Example 15.3.5 (saddles and saddle-nodes).** Let $p$ be a reduced singular point, for example $x \partial_x - \lambda y \partial_y$ with $\lambda > 0$ or the saddle-node of Example 15.1.27. By item 2 of Theorem 15.3.4, $\mathcal{F}$ is F-canonical at $p$, and by Lemma 15.3.3 the blow-up of $p$ has $a(E, \mathcal{F}, 0) = 1 - 1 - 0 = 0$, so $\mathcal{F}$ is not F-terminal at $p$.

**Example 15.3.6 (the radial point).** Let $v = x \partial_x + y \partial_y$. Here $\nu = 1$ and $Q_p = x y - y x = 0$, so the blow-up is dicritical and $a(E, \mathcal{F}, 0) = -1 = -\epsilon(E)$. So $\mathcal{F}$ is not F-canonical at the origin, and $E$ satisfies the inequality of F-lc with equality. In the chart $y = x u$ the pullback is $x \partial_x$, so the transformed foliation is regular near $E$ and transverse to $E$.

**Example 15.3.7 (a dicritical node).** Let $v = x \partial_x + 2 y \partial_y$, with leaves $y = c x^2$. Here $\nu = 1$ and $Q_p = 2 x y - x y = x y \neq 0$, so the first blow-up has $a(E_1, \mathcal{F}, 0) = 0$ and $K_{\mathcal{F}_1} = \pi_1^* K_{\mathcal{F}}$. By Proposition 15.1.23 applied to the eigenvalues $(1, 2)$, the transformed foliation has two singular points on $E_1$, with eigenvalues $(1, 1)$ and $(2, -1)$. In the chart $y = x u$ the pullback is $x \partial_x + u \partial_u$, so the first point is radial. Its blow-up $E_2$ is dicritical with $\nu = 1$, and Lemma 15.3.3 with $a_1 = 0$ gives $a(E_2, \mathcal{F}, 0) = 0 + 1 - 1 - 1 = -1$. So $\mathcal{F}$ is not F-canonical at the origin, although the first blow-up does not detect it.

**Example 15.3.8 (an F-canonical point that is not reduced).** Let $v = x \partial_x + (2 y + x^2) \partial_y$. The linear part has eigenvalues $1$ and $2$, with ratio $2 \in \mathbb{Q}_{> 0}$, so the origin is not reduced. The linear part gives $Q_p = x \cdot 2y - y \cdot x = x y \neq 0$, so the first blow-up is not dicritical, $\nu = 1$ and $a(E_1, \mathcal{F}, 0) = 0$. In the chart $x = s y$ one gets $\dot y = 2 y + s^2 y^2$ and $\dot s = (\dot x y - x \dot y)/y^2 = -s - s^3 y$, so the point $s = y = 0$ has eigenvalues $2$ and $-1$ and is reduced. In the chart $y = x u$ one gets $\dot x = x$ and $\dot u = (\dot y x - y \dot x)/x^2 = u + x$, so the point $r = \{x = u = 0\}$ has linear part $x \partial_x + (u + x) \partial_u$, a Jordan block with eigenvalue $1$. At $r$ one has $\nu_r = 1$ and $Q_r = x(u + x) - u x = x^2 \neq 0$, so the blow-up $E_2$ of $r$ is not dicritical, and Lemma 15.3.3 gives $a(E_2, \mathcal{F}, 0) = 0 + 1 - 1 - 0 = 0$. By Lemma 15.1.22 the only singular point on $E_2$ is the root of $Q_r$, the direction $x = 0$. In the chart $x = u w$ one gets $\dot u = u (1 + w)$ and $\dot w = (\dot x u - x \dot u)/u^2 = w - w(1 + w) = -w^2$, so the vector field is $u(1 + w)\partial_u - w^2 \partial_w$, with linear part $u \partial_u$: a saddle-node, which is reduced. After these two blow-ups, $K_{\mathcal{F}_2} = (\pi_1 \pi_2)^* K_{\mathcal{F}}$ and every point over the origin is regular or reduced. The induction in the proof of item 2 of Theorem 15.3.4 then shows $a(E, \mathcal{F}, 0) \geq 0$ for every divisor $E$ over the origin. So $\mathcal{F}$ is F-canonical and not reduced at the origin, and it is not F-terminal.

**Example 15.3.9 (the foliation $T_X$).** Let $\mathcal{F} = T_X$ on a normal variety $X$. No prime divisor is invariant, since $T_X$ is not tangent to any divisor, so $\epsilon(E) = 1$ for every $E$ over $X$. Also $K_{\mathcal{F}} = K_X$ and $\pi^{-1} T_X = T_Y$. So $a(E, T_X, \Delta)$ is the discrepancy of Definition 4.1.13, and the classes of Definition 15.3.2 are the classes of terminal, canonical, klt and lc pairs of Definition 4.2.1. The weight $\epsilon$ is the only change that the foliated definition makes.

### Proof

*Proof of Lemma 15.3.3.* By Lemma 15.1.22 applied at $r$, $K_{\mathcal{F}_{Y'}} \sim \sigma^* K_{\mathcal{F}_Y} + c E'$, with $c = 1 - \nu_r$ if $E'$ is invariant and $c = -\nu_r$ if not; in both cases $c = 1 - \nu_r - \epsilon(E')$. By Proposition P5.6.4, $\sigma^* E_i = \tilde E_i + \operatorname{mult}_r(E_i) E'$. So
$$K_{\mathcal{F}_{Y'}} = (\pi \sigma)^* K_{\mathcal{F}} + \sum_i a_i \tilde E_i + \Big(\sum_i a_i \operatorname{mult}_r(E_i) + c\Big) E',$$
and the coefficient of $E'$ is the discrepancy. For $\pi = \mathrm{id}$ the sum is empty. $\square$

*Proof of Theorem 15.3.4.* Every exceptional divisor over $X$ with centre $p$ appears on a smooth surface obtained from $X$ by a finite sequence of blow-ups of points over $p$: a resolution of a model on which it appears (Theorem 4.2.10) is a birational morphism of smooth surfaces, which factors into blow-ups of points by Theorem P5.7.12. So it is enough to control the discrepancies along such sequences, with Lemma 15.3.3.

Item 2. Let $p$ be regular or reduced. By Example 15.1.25 and Proposition 15.1.23, the blow-up of a regular or reduced point gives a foliation whose points on the exceptional curve are regular or reduced, and the blow-up of a reduced singular point is not dicritical with $\nu = 1$. So along any sequence of blow-ups over $p$, every centre $r$ is regular or reduced, and $1 - \nu_r - \epsilon(E') \in \{0, 1\}$. By induction on the number of blow-ups, using Lemma 15.3.3, all $a_i \geq 0$, so every discrepancy is nonnegative.

Item 1. Let $p$ be regular. The first blow-up gives $a(E_1, \mathcal{F}, 0) = 1$ by Lemma 15.3.3. Assume that all exceptional curves over $p$ on $Y$ have $a_i \geq 1$, and let $r$ lie over $p$. Then $r$ lies on some $E_i$, so $\sum_i a_i \operatorname{mult}_r(E_i) \geq 1$, and $1 - \nu_r - \epsilon(E') \geq 0$ as in item 2. So $a(E', \mathcal{F}, 0) \geq 1$, and by induction every discrepancy over $p$ is at least $1$. Conversely, if $p$ is singular, then $\nu \geq 1$ and the blow-up of $p$ has $a(E, \mathcal{F}, 0) = 1 - \nu - \epsilon(E) \leq 0$.

Items 3 and 4. Let $p$ be singular, so $\nu \geq 1$, and let $E$ be the exceptional curve of the blow-up of $p$. If $\mathcal{F}$ is F-canonical at $p$, then $0 \leq 1 - \nu - \epsilon(E)$ forces $\nu = 1$ and $\epsilon(E) = 0$, that is $Q_p \neq 0$, and then $a(E, \mathcal{F}, 0) = 0$. If $\mathcal{F}$ is F-lc at $p$, then $-\epsilon(E) \leq 1 - \nu - \epsilon(E)$ gives $\nu \leq 1$. $\square$

### Exercises

1. (A) For $v = x \partial_x + \lambda y \partial_y$ with $\lambda \in \mathbb{C}$, compute the discrepancy of the blow-up of the origin, and find the values of $\lambda$ for which it is negative.
2. (A) Let $\mathcal{F}$ be given near the origin by $x^2 \partial_x + y^2 \partial_y$. Compute $\nu$, $Q_p$ and the discrepancy of the blow-up of the origin, and show that $\mathcal{F}$ is not F-lc there.
3. (B) For an integer $n \geq 2$, let $v = x \partial_x + n y \partial_y$. Show that after $n - 1$ blow-ups, each at the point of the last exceptional curve in the direction of the $x$-axis, the transformed foliation has a radial point, and that the next blow-up gives a divisor of discrepancy $-1$. Show that the foliation is not F-canonical at the origin.
4. (B) In Example 15.3.6, let $q \in E$ and blow up $q$, and then blow up the singular point of the new foliation on the new exceptional curve. Compute the discrepancies of the two new curves and check that they are at least $-\epsilon$.
5. (B) In Example 15.3.8, check the claim that every point of $E_1 \cup E_2$ other than the two computed points is regular, and compute the discrepancies of the two curves obtained by blowing up the saddle-node on $E_2$ and then the saddle-node on the newest curve.
6. (C) Let $\mathcal{F}$ be the foliation of $\mathbb{C}^2$ by the fibres of $f = y^2 - x^3$, generated by $2 y \partial_x + 3 x^2 \partial_y$. Show that $\nu(\mathcal{F}, 0) = 1$. Use the embedded resolution of the cusp (Example P5.6.19), with exceptional curves $E_1, E_2, E_3$ of multiplicities $2, 3, 6$ in the total transform of the curve $f = 0$ and discrepancies $1, 2, 4$ for $K_X$, and Proposition 15.1.15 locally, to show that $K_{\mathcal{F}_Y} = \pi^* K_{\mathcal{F}} - E_3$. Conclude that $E_3$ is invariant with discrepancy $-1$, so $\mathcal{F}$ is not F-lc at the origin although $\nu = 1$.

### Lean

None of the statements of this section is in Lean.

### Notes and history

Foliated discrepancies with the weight $\epsilon(E)$ were introduced by McQuillan (McQ08), who classified the F-canonical singularities of foliations on surfaces and showed that they include the reduced singularities and some resonant nodes, as in Example 15.3.8. The definitions in higher dimension and their use in the program are due to Spicer and to Cascini and Spicer (CS21); the survey CS26 compares the different notions. Example 15.3.9 shows that the definitions reduce to the classical ones of Volume 4 for $\mathcal{F} = T_X$.
