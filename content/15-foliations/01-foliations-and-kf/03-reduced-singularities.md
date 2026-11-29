---
title: Reduced singularities and blow-ups
nodes: []
sources: [Sei68, Bru15, McQ08]
reads_with: [Bru15:1]
requires: [P3.12, P5.6]
level: research
kind: theorem
status: drafted
drafted_by: writer@claude-opus-5-5
reviewed_by: []
---
## Reduced singularities and blow-ups

### Statement

Let $\mathcal{F}$ be a foliation on a smooth surface $X$, $p \in X$, and $v = a \partial_x + b \partial_y$ a local generator of $T_{\mathcal{F}}$ in local coordinates $x, y$ centred at $p$ (Lemma 15.1.3).

**Definition 15.1.21 (order, linear part, reduced singularities).**

1. The *order* of $\mathcal{F}$ at $p$ is $\nu(\mathcal{F}, p) = \min(\operatorname{ord}_p a, \operatorname{ord}_p b)$. So $\nu = 0$ if and only if $p$ is a regular point. Write $a_\nu$, $b_\nu$ for the homogeneous parts of degree $\nu$ of $a$, $b$, and $Q_p = x b_\nu - y a_\nu$, a homogeneous polynomial of degree $\nu + 1$.
2. If $p$ is singular, the *linear part* of $\mathcal{F}$ at $p$ is the Jacobian matrix $Dv(p)$ of $(a, b)$ at $p$, with eigenvalues $\lambda_1, \lambda_2$.
3. A singular point $p$ is *reduced* if $Dv(p)$ has an eigenvalue $\lambda_2 \neq 0$ and the ratio $\lambda_1 / \lambda_2$ is not a positive rational number. It is *nondegenerate* if also $\lambda_1 \neq 0$, and a *saddle-node* if $\lambda_1 = 0$.
4. A singular point is *radial* if $Dv(p)$ is a nonzero multiple of the identity. The foliation $\mathcal{F}$ has *reduced singularities* if all its singular points are reduced.

Changing $v$ by a unit $u$ and the coordinates by an automorphism of $\widehat{\mathcal{O}}_{X,p}$ multiplies $Dv(p)$ by $u(p)$ and conjugates it by the linear part of the coordinate change, since $a$ and $b$ vanish at $p$. So $\nu$, the conditions of item 3 and the ratio $\lambda_1/\lambda_2$ up to inversion do not depend on the choices; the polynomial $Q_p$ changes by a nonzero scalar and a linear substitution.

Let $\pi \colon \tilde X \to X$ be the blow-up of $p$ with exceptional curve $E \cong \mathbb{P}^1$ (Theorem P5.6.2). Since $\pi$ is an isomorphism off $E$, there is a unique foliation $\tilde{\mathcal{F}} = \pi^* \mathcal{F}$ on $\tilde X$ that agrees with $\mathcal{F}$ off $E$: the saturation in $T_{\tilde X}$ of the extension of $T_{\mathcal{F}}|_{X \setminus p}$. The points of $E$ are the lines through $p$, that is the points of $\mathbb{P}^1$ on which $Q_p$ can vanish.

**Lemma 15.1.22 (the blow-up of a point).** Let $\nu = \nu(\mathcal{F}, p)$.

1. If $Q_p \neq 0$, then $E$ is $\tilde{\mathcal{F}}$-invariant, $K_{\tilde{\mathcal{F}}} \sim \pi^* K_{\mathcal{F}} + (1 - \nu) E$, and the zeros of $\tilde{\mathcal{F}}$ along $E$ are the roots of $Q_p$ on $E$, with $Z(\tilde{\mathcal{F}}, E, q)$ the multiplicity of the root $q$; so $Z(\tilde{\mathcal{F}}, E) = \nu + 1$.
2. If $Q_p = 0$, then $\nu \geq 1$, $E$ is not $\tilde{\mathcal{F}}$-invariant, $K_{\tilde{\mathcal{F}}} \sim \pi^* K_{\mathcal{F}} - \nu E$ and $\operatorname{tang}(\tilde{\mathcal{F}}, E) = \nu - 1$.

In case 2 the point $p$ is *dicritical* for the blow-up. A regular point has $\nu = 0$ and $Q_p = x b_0 - y a_0 \neq 0$, so its blow-up has $K_{\tilde{\mathcal{F}}} \sim \pi^* K_{\mathcal{F}} + E$.

Lean: not yet in Lean.

**Proposition 15.1.23 (the blow-up of a reduced singularity).** Let $p$ be a reduced singular point with eigenvalues $\lambda_1, \lambda_2$, $\lambda_2 \neq 0$. Then $\nu = 1$, $Q_p \neq 0$, $K_{\tilde{\mathcal{F}}} \sim \pi^* K_{\mathcal{F}}$, and $\tilde{\mathcal{F}}$ has exactly two singular points on $E$, at the two eigendirections, with eigenvalues $(\lambda_1, \lambda_2 - \lambda_1)$ and $(\lambda_2, \lambda_1 - \lambda_2)$. Both are reduced. If $p$ is a saddle-node, one of them is a saddle-node and the other is nondegenerate with ratio $-1$; if $p$ is nondegenerate, both are nondegenerate.

Lean: not yet in Lean.

**Theorem 15.1.24 (Seidenberg's reduction of singularities).** Let $\mathcal{F}$ be a foliation on a smooth surface $X$ and $p \in X$. There is a finite sequence of blow-ups, each at a singular point of the transformed foliation lying over $p$, after which every singular point of the transformed foliation over $p$ is reduced. In particular, for $X$ projective there is a composite of point blow-ups $\pi \colon \tilde X \to X$ such that $\pi^* \mathcal{F}$ has reduced singularities.

Lean: not yet in Lean.

This theorem is cited from Sei68; see also Bru15, Chapter 1. The proof below is an outline.

### Proof in words

In the chart $y = t x$ of the blow-up the vector field $a \partial_x + b \partial_y$ becomes $a \partial_x + x^{-1}(b - t a)\partial_t$. The coefficients pick up the factor $x^\nu$ from the homogeneous parts of degree $\nu$, except that $b - t a$ starts with $Q_p(1, t)$, of degree $\nu + 1$. So the pulled back vector field is $x^{\nu - 1}$ times a generator when $Q_p \neq 0$, and $x^{\nu}$ times a generator when $Q_p = 0$, and Proposition 15.1.4 turns this into the formula for $K_{\tilde{\mathcal{F}}}$. For a reduced point, $\nu = 1$ and the linear part on each chart is triangular with the eigenvalues of the proposition, and a short computation with ratios shows that no positive rational ratio appears. Seidenberg's theorem is proved by following the order and the linear part under blow-ups.

### Examples

**Example 15.1.25 (the blow-up of a regular point).** Let $v = \partial_x$, so $\nu = 0$ and $Q_p = -y$. In the chart $y = t x$, $\dot x = 1$ and $\dot t = (0 - t)/x$, so $\pi^* v = x^{-1}(x \partial_x - t \partial_t)$. The bracket is a generator near $E = \{x = 0\}$, so $K_{\tilde{\mathcal{F}}} \sim \pi^* K_{\mathcal{F}} + E$. There is one singular point on $E$, at the direction of the leaf, and it is the nondegenerate reduced point $x \partial_x - t \partial_t$ with ratio $-1$. In the other chart $x = s y$, $\dot s = 1/y$ and $\pi^* v = y^{-1} \partial_s$, which has no zero. So $Z(\tilde{\mathcal{F}}, E) = 1 = \nu + 1$, and the strict transform of the leaf through $p$ is the curve $t = 0$.

**Example 15.1.26 (a non-reduced node).** Let $v = x \partial_x + 2 y \partial_y$, with leaves the parabolas $y = c x^2$ and the axis $x = 0$. The ratio of eigenvalues is $1/2$, so $p$ is not reduced. Here $\nu = 1$ and $Q_p = x y$, so the blow-up is not dicritical and $K_{\tilde{\mathcal{F}}} \sim \pi^* K_{\mathcal{F}}$. In the chart $y = t x$, $\dot t = (2 t x - t x)/x = t$ and $\pi^* v = x \partial_x + t \partial_t$, a radial point. In the chart $x = s y$, $\dot s = (s y - 2 s y)/y = -s$ and $\pi^* v = -s \partial_s + 2 y \partial_y$, a reduced point with ratio $-1/2$; this agrees with Proposition 15.1.23 formally, with eigenvalues $(1, 1)$ and $(2, -1)$. Blow up the radial point $q$: there $Q_q = x t - t x = 0$, so this blow-up is dicritical with $\nu = 1$. In the chart $t = w x$, $\dot w = (t - w x)/x = 0$, so the pullback is $x \partial_x$, with generator $\partial_x$, and the second exceptional curve $E_2$ is transverse to the foliation. So $K \sim \pi_2^* K_{\tilde{\mathcal{F}}} - E_2$, and after two blow-ups the foliation has the single singular point $-s \partial_s + 2 y \partial_y$ over $p$, which is reduced. The parabolas $y = c x^2$ become the lines $t = c x$ and then the curves $w = c$, which cross $E_2$ at distinct points.

**Example 15.1.27 (a saddle-node).** Let $v = x^2 \partial_x + y \partial_y$, with eigenvalues $(0, 1)$, a saddle-node. Here $Q_p = x y$. In the chart $y = t x$, $\dot t = (t x - t x^2)/x = t(1 - x)$ and $\pi^* v = x^2 \partial_x + t(1 - x)\partial_t$, again a saddle-node, with eigenvalues $(0, 1)$. In the chart $x = s y$, $\dot s = (s^2 y^2 - s y)/y = s^2 y - s$ and $\pi^* v = (s^2 y - s)\partial_s + y \partial_y$, with eigenvalues $(-1, 1)$. This is Proposition 15.1.23 with $(\lambda_1, \lambda_2) = (0, 1)$.

### Proof

*Proof of Lemma 15.1.22.* Use the chart $\tilde U$ of $\tilde X$ with coordinates $(x, t)$ and $y = t x$, so $E = \{x = 0\}$ there. The vector field $v$ acts on $x$ by $a$ and on $t = y/x$ by $(x b - y a)/x^2$, so on $\tilde U$
$$\pi^* v = a(x, t x) \partial_x + \frac{b(x, t x) - t \, a(x, t x)}{x} \partial_t .$$
Write $a(x, t x) = x^\nu A(x, t)$ and $b(x, t x) - t a(x, t x) = x^\nu B(x, t)$ with $A, B$ regular, $A(0, t) = a_\nu(1, t)$ and $B(0, t) = Q_p(1, t)$.

If $Q_p \neq 0$, then $\pi^* v = x^{\nu - 1} w$ with $w = x A \partial_x + B \partial_t$. The vector field $w$ is regular and $w|_E = Q_p(1, t)\partial_t$ is not identically zero. A common factor of $x A$ and $B$ other than $x$ would cut out a curve in $\tilde U$, not $E$, along which $a(x, t x)$ and $b(x, t x)$ both vanish; its image would be a curve in $X$ along which $a$ and $b$ vanish, which is impossible since they have no common factor. So $w$ generates $T_{\tilde{\mathcal{F}}}$ near $E \cap \tilde U$ (by the remark after Lemma 15.1.3, $w$ generates a saturated sheaf that agrees with $\tilde{\mathcal{F}}$ off $E$). The coefficient $x A$ of $\partial_x$ vanishes on $E$, so $E$ is invariant, and $Z(\tilde{\mathcal{F}}, E, q)$ is the order of $Q_p(1, t)$ at $q$. The other chart $x = s y$ gives the same with the roles of $x$ and $y$ exchanged, and $Q_p(s, 1)$ in place of $Q_p(1, t)$ up to sign. So the zeros along $E$ are the roots of $Q_p$ on $\mathbb{P}^1$ with their multiplicities, and $Z(\tilde{\mathcal{F}}, E) = \deg Q_p = \nu + 1$.

Now let $\theta$ be a nonzero rational vector field tangent to $\mathcal{F}$. Near $p$, $\theta = g v$ with $g$ rational, so $\pi^* \theta = (\pi^* g) x^{\nu - 1} w$, and
$$\operatorname{div}(\pi^* \theta) = \pi^* \operatorname{div}(\theta) + (\nu - 1) E ,$$
since the two sides agree off $E$ and the coefficient of $E$ is read at the generic point of $E$. Proposition 15.1.4 gives $K_{\tilde{\mathcal{F}}} \sim \pi^* K_{\mathcal{F}} + (1 - \nu) E$.

If $Q_p = 0$, then $x b_\nu = y a_\nu$, so $a_\nu = x h$ and $b_\nu = y h$ with $h \neq 0$ homogeneous of degree $\nu - 1$; in particular $\nu \geq 1$. Then $B$ is divisible by $x$, say $B = x B'$, and $\pi^* v = x^\nu (A \partial_x + B' \partial_t)$ with $A(0, t) = h(1, t)$, not identically zero. As before $A \partial_x + B' \partial_t$ generates $T_{\tilde{\mathcal{F}}}$ near the generic point of $E$, and it is transverse to $E$ where $h(1, t) \neq 0$, so $E$ is not invariant. The same argument with $\theta$ gives $\operatorname{div}(\pi^* \theta) = \pi^* \operatorname{div}(\theta) + \nu E$ and $K_{\tilde{\mathcal{F}}} \sim \pi^* K_{\mathcal{F}} - \nu E$. Finally, $E^2 = -1$ and $\pi^* K_{\mathcal{F}} \cdot E = 0$ by Theorem P5.6.3, so Proposition 15.1.6 gives $\operatorname{tang}(\tilde{\mathcal{F}}, E) = K_{\tilde{\mathcal{F}}} \cdot E + E^2 = \nu - 1$. $\square$

*Proof of Proposition 15.1.23.* Since $\lambda_2 \neq 0$ and $\lambda_1 / \lambda_2 \neq 1$, the eigenvalues are distinct and $Dv(p)$ is diagonalizable. Choose linear coordinates with $Dv(p) = \operatorname{diag}(\lambda_1, \lambda_2)$, so $a = \lambda_1 x + a'$ and $b = \lambda_2 y + b'$ with $a', b'$ of order at least $2$. Then $\nu = 1$ and $Q_p = (\lambda_2 - \lambda_1) x y \neq 0$, so Lemma 15.1.22 gives $K_{\tilde{\mathcal{F}}} \sim \pi^* K_{\mathcal{F}}$, and the singular points on $E$ are the two simple roots $t = 0$ and $s = 0$ of $Q_p$, which are the directions of the $x$-axis and of the $y$-axis. In the chart $(x, t)$ the generator is $w = x A \partial_x + B \partial_t$ with $A = \lambda_1 + x \alpha$ and $B = (\lambda_2 - \lambda_1) t + x \beta$, where $\alpha, \beta$ are regular, since $a'(x, t x)$ and $b'(x, t x)$ are divisible by $x^2$. The linear part of $w$ at $(0, 0)$ is the triangular matrix with diagonal $(\lambda_1, \lambda_2 - \lambda_1)$. By the symmetry $x \leftrightarrow y$, the linear part at the other point has eigenvalues $(\lambda_2, \lambda_1 - \lambda_2)$.

If $\lambda_1 = 0$, the eigenvalues are $(0, \lambda_2)$, a saddle-node, and $(\lambda_2, -\lambda_2)$, nondegenerate with ratio $-1$; both are reduced. If $\lambda_1 \neq 0$, put $r = \lambda_1 / \lambda_2$, not a positive rational and not $1$. The first point has eigenvalues $\lambda_2 (r, 1 - r)$, both nonzero, with ratio $r/(1 - r)$; if this were a positive rational $q$, then $r = q/(1 + q)$ would be a positive rational. The second point has eigenvalues $\lambda_2(1, r - 1)$, both nonzero, with ratio $1/(r - 1)$; if this were a positive rational, then $r$ would be a rational number greater than $1$. So both points are reduced and nondegenerate. $\square$

*Proof of Theorem 15.1.24 (outline).* The theorem is cited from Sei68; this outline follows Bru15, Chapter 1. If $\nu(\mathcal{F}, p) \geq 2$, Lemma 15.1.22 bounds the orders of the points of $E$: the sum of the orders of the singular points on $E$ is controlled by $\nu$, and a standard argument on the tangent cone $Q_p$ shows that after finitely many blow-ups all orders are at most $1$. If $\nu = 1$ and $Dv(p)$ is nilpotent and nonzero, a computation with the Newton polygon of $(a, b)$ shows that finitely many blow-ups give points with a nonzero eigenvalue. If $\nu = 1$ and $\lambda_1 / \lambda_2 = n/m$ is a positive rational with $n, m$ coprime, the formula of Proposition 15.1.23 for the eigenvalues, which holds whenever $\lambda_1 \neq \lambda_2$, replaces the pair $(n, m)$ by $(n, m - n)$ at one point and by $(m, n - m)$ at the other; only a pair of positive numbers gives a non-reduced point, and these pairs run through the Euclidean algorithm until $n = m$. A point with equal nonzero eigenvalues is either radial, and then its blow-up is dicritical and the transformed foliation is regular along $E$, or it has a Jordan block, and then $Q_p$ has a double root and one blow-up gives a saddle-node at that root. Reduced points stay reduced by Proposition 15.1.23, so the process stops. $\square$

### Exercises

1. (A) Blow up the saddle $v = x \partial_x - y \partial_y$ at the origin. Find the two singular points on $E$ and their eigenvalues, and check that $K_{\tilde{\mathcal{F}}} \sim \pi^* K_{\mathcal{F}}$.
2. (A) Show that $\nu(\mathcal{F}, p)$ and the property of being reduced do not depend on the local generator and the coordinates, by writing out the effect of a unit and of a change of coordinates on $(a, b)$.
3. (A) Blow up the radial point $x \partial_x + y \partial_y$. Show that the blow-up is dicritical, that $K_{\tilde{\mathcal{F}}} \sim \pi^* K_{\mathcal{F}} - E$, and that $\tilde{\mathcal{F}}$ is regular and transverse to $E$ at every point of $E$.
4. (B) Let $n \geq 2$ and $v = x \partial_x + n y \partial_y$. Show that $n - 1$ non-dicritical blow-ups, each at the point on the strict transform of the $x$-axis, followed by one dicritical blow-up, give a foliation with reduced singularities over the origin. Compute the canonical divisor at each step and generalize Example 15.1.26.
5. (B) Let $p$ be a dicritical point of order $\nu$, with $a_\nu = x h$ and $b_\nu = y h$ as in the proof of Lemma 15.1.22. Show that $\operatorname{tang}(\tilde{\mathcal{F}}, E, q)$ is the multiplicity of $q$ as a root of $h$ on $E = \mathbb{P}^1$, and deduce $\operatorname{tang}(\tilde{\mathcal{F}}, E) = \nu - 1$ without Proposition 15.1.6. Explain why $h$ cannot divide both $a$ and $b$.
6. (C) Let $v = 2 y \partial_x + 3 x^2 \partial_y$, tangent to the curves $y^2 - x^3 = c$. Show that the origin has order $1$ and a nonzero nilpotent linear part. Follow the blow-ups at the non-reduced points over the origin until all singular points are reduced, and compute the canonical divisor of the foliation at each step with Lemma 15.1.22.

### Lean

None of the statements of this section is in Lean.

### Notes and history

The reduction of singularities of plane vector fields is due to Seidenberg (Sei68), after earlier work of Bendixson; the definition of a reduced singularity and the role of the ratio of eigenvalues come from that paper. Brunella's book (Bru15) starts with this theorem, and McQuillan (McQ08) uses it to set up the minimal model program for foliated surfaces. The reduced singularities are the ones for which the theory of Chapter 2 works: they are stable under blow-ups by Proposition 15.1.23, and Chapter 3 shows that they are F-canonical. A blow-up of a reduced point does not change $K_{\mathcal{F}}$, while the blow-up of a regular point adds $E$ and the blow-up of a dicritical point subtracts $\nu E$.
