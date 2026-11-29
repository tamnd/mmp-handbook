---
title: Invariant curves, fibrations and Riccati foliations
nodes: []
sources: [Bru15, Bru99, Ful98]
reads_with: [Bru15:2]
requires: [P3.12, P5.5, P5.9]
level: research
kind: theorem
status: drafted
drafted_by: writer@claude-opus-5-5
reviewed_by: []
---
## Invariant curves, fibrations and Riccati foliations

### Statement

Let $\mathcal{F}$ be a foliation on a smooth projective surface $X$, with singular scheme $Z$ (Lemma 15.1.3). Let $C$ be a smooth invariant curve and $p \in C$. Near $p$ a local generator $v$ of $T_{\mathcal{F}}$ is tangent to $C$, so its restriction $v|_C$ is a vector field on $C$. It is not identically zero: in coordinates with $C = \{y = 0\}$, invariance means $v = a \partial_x + y c \, \partial_y$, and if $a(x, 0) = 0$ then $y$ divides both coefficients, which Lemma 15.1.3 forbids. The order of vanishing of $v|_C$ at $p$ is written $Z(\mathcal{F}, C, p) = \operatorname{ord}_{x = 0} a(x, 0)$, and $Z(\mathcal{F}, C) = \sum_{p \in C} Z(\mathcal{F}, C, p)$. It is positive exactly at the points of $C \cap \operatorname{Sing}(\mathcal{F})$.

**Proposition 15.1.12 (smooth invariant curves).** Let $C$ be a smooth irreducible $\mathcal{F}$-invariant curve. Then
$$K_{\mathcal{F}} \cdot C = Z(\mathcal{F}, C) - \chi(C), \qquad N_{\mathcal{F}} \cdot C = C^2 + Z(\mathcal{F}, C).$$

Lean: not yet in Lean.

**Proposition 15.1.13 (the length of the singular scheme).** The singular scheme $Z$ has length $c_2(X) + K_{\mathcal{F}} \cdot N_{\mathcal{F}}$, where $c_2(X)$ is the topological Euler number of $X$.

Lean: not yet in Lean.

**Definition 15.1.14 (fibrations and Riccati foliations).** A *fibration* is a surjective morphism $\pi \colon X \to B$ with connected fibres from a smooth projective surface to a smooth projective curve. For a component $C$ of a fibre, $l_C$ is the multiplicity of $C$ in that fibre, and $f$ is the class of a fibre.

1. The *foliation by the fibres* $\mathcal{F}_\pi$ is the saturation of the kernel of $d\pi \colon T_X \to \pi^* T_B$.
2. A foliation $\mathcal{F}$ is *transverse to $\pi$* if a general fibre is not $\mathcal{F}$-invariant.
3. $\mathcal{F}$ is a *Riccati foliation* if the general fibre of $\pi$ is $\mathbb{P}^1$ and $\operatorname{tang}(\mathcal{F}, f) = 0$ for a general fibre. It is a *turbulent foliation* if the general fibre is an elliptic curve and $\operatorname{tang}(\mathcal{F}, f) = 0$ for a general fibre.

**Proposition 15.1.15 (the canonical divisor and fibrations).** Let $\pi \colon X \to B$ be a fibration and $K_{X/B} = K_X - \pi^* K_B$.

1. $K_{\mathcal{F}_\pi} \sim K_{X/B} - \sum_C (l_C - 1) C$, the sum over the components of the fibres.
2. Let $\mathcal{F}$ be transverse to $\pi$. Then $K_{\mathcal{F}} \sim \pi^* K_B + \Delta$, where $\Delta$ is the effective divisor of zeros of the composite $T_{\mathcal{F}} \to T_X \to \pi^* T_B$. One has $\Delta \cdot f = \operatorname{tang}(\mathcal{F}, f) = K_{\mathcal{F}} \cdot f$ for a general fibre $f$. If $C$ is a fibre component with $l_C = 1$, then $\operatorname{mult}_C \Delta > 0$ if and only if $C$ is invariant.
3. If $\mathcal{F}$ is Riccati or turbulent, then $K_{\mathcal{F}} \cdot f = 0$ and $\Delta$ is supported on fibres.

Lean: not yet in Lean.

**Proposition 15.1.16 (Riccati foliations on $\mathbb{P}^1 \times \mathbb{P}^1$).** Let $X = \mathbb{P}^1_x \times \mathbb{P}^1_y$, $\pi$ the first projection, $f$ and $h$ the classes of $\{x = \text{const}\}$ and $\{y = \text{const}\}$. Let $p, a, b, c \in \mathbb{C}[x]$ with $p \neq 0$, such that no root of $p$ is a common root of $a$, $b$ and $c$. Put $n = \deg p$, $\deg 0 = -\infty$ and
$$v = p(x) \partial_x + \big(a(x) y^2 + b(x) y + c(x)\big) \partial_y, \qquad m = \max(n - 2, \deg a, \deg b, \deg c).$$
Then $v$ defines a Riccati foliation $\mathcal{F}$ for $\pi$, and:

1. $K_{\mathcal{F}} \sim m f$;
2. the invariant fibres are the fibres $F_{x_0}$ over the roots $x_0$ of $p$, and the fibre $F_\infty$ over $x = \infty$ when $m > n - 2$; the divisor of Proposition 15.1.15 is $\Delta = \sum_{p(x_0) = 0} \operatorname{ord}_{x_0}(p) F_{x_0} + (m + 2 - n) F_\infty$;
3. the singular scheme has length $4 + 2m$.

Lean: not yet in Lean.

### Proof in words

Along an invariant curve the vector field of the foliation restricts to a vector field on the curve, so $T_{\mathcal{F}}|_C$ is $T_C$ twisted down by the zeros, and the normal sheaf follows from $K_X = K_{\mathcal{F}} - N_{\mathcal{F}}$ and adjunction. The length of the singular scheme is a second Chern class, as in Theorem 15.1.8. For a fibration, the pullback of a 1-form on the base is a 1-form that defines the foliation by fibres and vanishes to order $l_C - 1$ along $C$; for a transverse foliation, the differential of $\pi$ restricted to $T_{\mathcal{F}}$ is a nonzero map of line bundles whose zeros measure the tangency with the fibres. For the Riccati vector field of Proposition 15.1.16 everything is read off from the chart at $x = \infty$.

### Examples

**Example 15.1.17 (a Riccati foliation with six reduced singular points).** Let $\mu \in \mathbb{C} \setminus \mathbb{Q}$ and $v = x(x^2 - 1) \partial_x + \mu y \partial_y$ on $\mathbb{P}^1 \times \mathbb{P}^1$. Here $p = x^3 - x$, $n = 3$, $a = c = 0$, $b = \mu$, so $m = \max(1, 0) = 1$ and $K_{\mathcal{F}} \sim f$. Since $m = n - 2$, the fibre $F_\infty$ is not invariant, and $\Delta = F_0 + F_1 + F_{-1} \sim 3f$, so $\pi^* K_B + \Delta \sim -2f + 3f = f$, as it must be. At $x = \infty$, with $s = 1/x$, one has $v(s) = -s^2 p(1/s) = -s^{-1}(1 - s^2)$ and $v = s^{-1}\big[-(1 - s^2)\partial_s + \mu s y \partial_y\big]$, and the bracket does not vanish on $s = 0$. With $z = 1/y$ one has $v = x(x^2 - 1)\partial_x - \mu z \partial_z$. So the singular points are $(x_0, 0)$ and $(x_0, \infty)$ with $x_0 \in \{0, 1, -1\}$. The linear parts are $\operatorname{diag}(-1, \mu)$ at $(0, 0)$, $\operatorname{diag}(2, \mu)$ at $(\pm 1, 0)$, $\operatorname{diag}(-1, -\mu)$ at $(0, \infty)$ and $\operatorname{diag}(2, -\mu)$ at $(\pm 1, \infty)$, with eigenvalue ratios $-\mu$, $\mu/2$, $\mu$ and $-\mu/2$. Each point is a simple zero, so the singular scheme has length $6 = 4 + 2m$. The curve $C = \{y = 0\}$ is invariant, $v|_C = x(x^2 - 1)\partial_x$ has three simple zeros, and Proposition 15.1.12 gives $K_{\mathcal{F}} \cdot h = 3 - 2 = 1 = f \cdot h$. A curve $\{y = \gamma\}$ with $\gamma \neq 0, \infty$ is not invariant, since $v(y - \gamma) = \mu y$ restricts to $\mu \gamma$. Its only tangency is at $s = 0$, where the bracket gives $\mu s y$, of order $1$; this agrees with $K_{\mathcal{F}} \cdot h + h^2 = 1$ of Proposition 15.1.6.

**Example 15.1.18 (a linear foliation).** Let $\lambda \in \mathbb{C}^*$ and $v = x \partial_x + \lambda y \partial_y$ on $\mathbb{P}^1 \times \mathbb{P}^1$. Here $n = 1$, $b = \lambda$, $m = 0$, so $K_{\mathcal{F}} \sim 0$, and the four fibres and sections $x, y \in \{0, \infty\}$ are invariant. The charts $s = 1/x$ and $z = 1/y$ give $v = -s \partial_s + \lambda y \partial_y$ and $v = x \partial_x - \lambda z \partial_z$, so the four singular points $(0, 0)$, $(0, \infty)$, $(\infty, 0)$, $(\infty, \infty)$ have eigenvalue ratios $\lambda$, $-\lambda$, $-\lambda$, $\lambda$, and the singular scheme has length $4 = 4 + 2m$. For $\lambda = -1$ the point $(0, \infty)$ has linear part $x \partial_x + z \partial_z$, a radial point. The foliation is also Riccati for the second projection, by the symmetry $x \leftrightarrow y$.

**Example 15.1.19 (the Airy equation).** Let $v = \partial_x + (y^2 + x)\partial_y$, from the Riccati equation $y' = y^2 + x$. Here $p = 1$, $n = 0$, $a = 1$, $b = 0$, $c = x$, so $m = 1$ and $K_{\mathcal{F}} \sim f$; since $m > n - 2$, the fibre $F_\infty$ is invariant and $\Delta = 3 F_\infty$. In the affine charts the coefficient of $\partial_x$ is $1$, so there are no singular points there. With $s = 1/x$ and $z = 1/y$ one gets $v(s) = -s^2$ and $v(z) = -z^2(y^2 + 1/s) = -(1 + z^2/s)$, so $v = s^{-1}\big[-s^3 \partial_s - (s + z^2) \partial_z\big]$. The bracket vanishes only at $(s, z) = (0, 0)$, with linear part $-s \partial_z$, which is nilpotent and nonzero. The singular scheme is defined by $(s^3, s + z^2) = (s + z^2, z^6)$ and has length $6 = 4 + 2m$. In the chart $(s, y)$ the bracket is $-s^3 \partial_s + (s y^2 + 1)\partial_y$, which does not vanish.

**Example 15.1.20 (an invariant line).** In Example 15.1.10 the line at infinity $L_\infty$ is invariant and $K_{\mathcal{F}} \cdot L_\infty = d - 1$. Proposition 15.1.12 gives $Z(\mathcal{F}, L_\infty) = d - 1 + 2 = d + 1$ and $N_{\mathcal{F}} \cdot L_\infty = 1 + d + 1 = d + 2$, in agreement with Theorem 15.1.8. On the chart $(u, w)$ the restriction of the bracket to $L_\infty$ is $p_d(1, w)\partial_w$, so the zeros of $v|_{L_\infty}$ in that chart are the roots of $p_d(1, w)$. The singular scheme on $L_\infty$ has length $d^2 + d + 1$, larger than $Z(\mathcal{F}, L_\infty)$ when $d \geq 1$: the number $Z(\mathcal{F}, C, p)$ counts the zeros along $C$ only.

### Proof

*Proof of Proposition 15.1.12.* Since $C$ is invariant, the map $T_{\mathcal{F}}|_C \to \mathcal{O}_C(C)$ of the proof of Proposition 15.1.6 is zero, so $T_{\mathcal{F}}|_C \to T_X|_C$ factors through the kernel $T_C$ of $T_X|_C \to N_{C/X} = \mathcal{O}_C(C)$. The map $T_{\mathcal{F}}|_C \to T_C$ sends a local generator $v$ to $v|_C$, so it is injective with cokernel of length $Z(\mathcal{F}, C)$. Taking degrees, $-K_{\mathcal{F}} \cdot C = \deg T_C - Z(\mathcal{F}, C) = \chi(C) - Z(\mathcal{F}, C)$. By Lemma 15.1.3 and Theorem P5.5.14, $N_{\mathcal{F}} \cdot C = K_{\mathcal{F}} \cdot C - K_X \cdot C = Z(\mathcal{F}, C) - \chi(C) + \chi(C) + C^2$. $\square$

*Proof of Proposition 15.1.13.* As in the proof of Theorem 15.1.8, $Z$ is the zero scheme of the section of $T_X \otimes T_{\mathcal{F}}^{*} = T_X(K_{\mathcal{F}})$ given by the inclusion, and it has length $c_2(T_X(K_{\mathcal{F}})) = c_2(T_X) + c_1(T_X) \cdot K_{\mathcal{F}} + K_{\mathcal{F}}^2$ (Ful98). With $c_1(T_X) = -K_X$ this is $c_2(X) + K_{\mathcal{F}} \cdot (K_{\mathcal{F}} - K_X) = c_2(X) + K_{\mathcal{F}} \cdot N_{\mathcal{F}}$ by Lemma 15.1.3. $\square$

*Proof of Proposition 15.1.15.* Item 1. Let $\eta$ be a nonzero rational 1-form on $B$. Then $\pi^* \eta$ kills $\ker d\pi$, so it is a rational section of $N^*_{\mathcal{F}_\pi}$, and $N_{\mathcal{F}_\pi} \sim -\operatorname{div}(\pi^* \eta)$ by Proposition 15.1.4. Let $C$ be a fibre component over $b \in B$, $t$ a local coordinate at $b$ and $x$ a local equation of $C$ near a general point of $C$, where no other fibre component passes. Then $\pi^* t = u x^{l_C}$ with $u$ a unit, and $\pi^* dt = x^{l_C - 1}(l_C u \, dx + x \, du)$. The form $l_C u \, dx + x \, du$ kills $\ker d\pi$ and does not vanish at any point of $C$ near there, so it generates $N^*_{\mathcal{F}_\pi}$, and $\pi^* dt$ vanishes to order $l_C - 1$ along $C$. Writing $\eta = g \, dt$ near $b$, one gets $\operatorname{div}(\pi^* \eta) = \pi^* \operatorname{div}(\eta) + \sum_C (l_C - 1) C$, since the divisor is determined at the generic points of curves. So $N_{\mathcal{F}_\pi} \sim -\pi^* K_B - \sum_C (l_C - 1) C$ and $K_{\mathcal{F}_\pi} \sim K_X + N_{\mathcal{F}_\pi}$ by Lemma 15.1.3.

Item 2. At a general point of $X$ choose coordinates with $\pi = x$, and write a local generator as $v = p \partial_x + q \partial_y$. The composite $T_{\mathcal{F}} \to \pi^* T_B$ sends $v$ to $p \, \pi^* \partial_t$. The fibre $\{x = x_0\}$ is invariant if and only if $p \in (x - x_0)$, so if the composite were zero every fibre would be invariant. So it is a nonzero map $\mathcal{O}_X(-K_{\mathcal{F}}) \to \pi^* \mathcal{O}_B(-K_B)$ with divisor of zeros $\Delta \geq 0$, and $\mathcal{O}_X(-K_{\mathcal{F}}) \cong \pi^* \mathcal{O}_B(-K_B) \otimes \mathcal{O}_X(-\Delta)$. For a general fibre, $f^2 = 0$ and $\pi^* K_B \cdot f = 0$, so Proposition 15.1.6 gives $\Delta \cdot f = K_{\mathcal{F}} \cdot f = \operatorname{tang}(\mathcal{F}, f)$. If $l_C = 1$, then at a general point of $C$ the morphism $\pi$ is smooth, the coordinates above exist with $C = \{x = 0\}$, and $\operatorname{mult}_C \Delta = \operatorname{ord}_C(p)$, which is positive if and only if $C$ is invariant.

Item 3. If $\operatorname{tang}(\mathcal{F}, f) = 0$, then $\Delta \cdot f = 0$. A component of $\Delta$ that is not contained in a fibre meets $f$ in a positive number of points, so all components of the effective divisor $\Delta$ lie in fibres. $\square$

*Proof of Proposition 15.1.16.* On $U = \mathbb{A}^1_x \times \mathbb{P}^1_y$ the vector field $v$ is regular: in the chart $z = 1/y$, $v(z) = -z^2 v(y) = -(a + b z + c z^2)$, so $v = p \partial_x - (a + b z + c z^2)\partial_z$. A common non-unit factor of the two coefficients at a point $(x_0, y_0)$ would give a curve in $\{p = 0\}$, so the fibre $F_{x_0}$ with $p(x_0) = 0$, along which $a y^2 + b y + c$ (or $a + b z + c z^2$) vanishes identically; this means $a(x_0) = b(x_0) = c(x_0) = 0$, which is excluded. So $v$ generates $T_{\mathcal{F}}$ on $U$ and $\operatorname{div}(v)$ is a multiple of $F_\infty$. At $x = \infty$ put $s = 1/x$, so $v(s) = -s^2 p(1/s)$. Write $p(1/s) = s^{-n}\tilde p(s)$, $a(1/s) = s^{-\deg a}\tilde a(s)$ and so on, with $\tilde p(0), \tilde a(0), \dots$ nonzero. Then
$$v = s^{-m}\Big[-s^{m + 2 - n}\tilde p \, \partial_s + \big(s^{m - \deg a}\tilde a \, y^2 + s^{m - \deg b}\tilde b \, y + s^{m - \deg c}\tilde c\big)\partial_y\Big],$$
where the exponents are nonnegative by the choice of $m$, and at least one of them is $0$. So the bracket is regular near the generic point of $F_\infty$ and does not vanish identically on $s = 0$: either its $\partial_s$ coefficient is $-\tilde p(0) \neq 0$ there, or its $\partial_y$ coefficient restricts to a nonzero polynomial in $y$. Hence $\operatorname{div}(v) = -m F_\infty$ and $K_{\mathcal{F}} \sim m f$ by Proposition 15.1.4, which is item 1. Since $p \neq 0$, a general fibre $F_{x_0}$ has $p(x_0) \neq 0$; the coefficient of $\partial_x$ does not vanish on $F_{x_0}$, so $F_{x_0}$ is transverse to $\mathcal{F}$ at every point and $\operatorname{tang}(\mathcal{F}, F_{x_0}) = 0$. So $\mathcal{F}$ is Riccati. Item 2 follows from item 2 of Proposition 15.1.15: for a finite $x_0$, $\operatorname{mult}_{F_{x_0}} \Delta = \operatorname{ord}_{x_0} p$, and at $F_\infty$ the $\partial_s$ coefficient of the bracket vanishes to order $m + 2 - n$ on $s = 0$. For item 3, $c(T_X) = (1 + 2f)(1 + 2h)$, so $c_1(X) = 2f + 2h$ and $c_2(X) = 4$, and $N_{\mathcal{F}} \sim K_{\mathcal{F}} - K_X \sim (m + 2) f + 2h$. Proposition 15.1.13 gives length $4 + m f \cdot ((m + 2) f + 2h) = 4 + 2m$. $\square$

### Exercises

1. (A) In Example 15.1.17, check Proposition 15.1.12 on the invariant fibre $F_0$: compute $Z(\mathcal{F}, F_0)$ from $v|_{F_0} = \mu y \partial_y$ in both charts, and compare $N_{\mathcal{F}} \cdot f$ with the class $N_{\mathcal{F}} \sim 3f + 2h$.
2. (A) Let $\pi \colon \mathbb{P}^1 \times \mathbb{P}^1 \to \mathbb{P}^1$ be the first projection. Show that $K_{\mathcal{F}_\pi} \sim -2h$, that $N_{\mathcal{F}_\pi} \sim 2f$, and that Proposition 15.1.13 gives an empty singular scheme.
3. (A) Let $C$ be a smooth invariant curve that contains no singular point of $\mathcal{F}$. Show that $K_{\mathcal{F}} \cdot C = -\chi(C)$ and $N_{\mathcal{F}} \cdot C = C^2$. Deduce that an invariant line of a foliation of degree $d$ on $\mathbb{P}^2$ contains a singular point of the foliation.
4. (B) Take $p = x$, $a = b = 0$ and $c = 1$ in Proposition 15.1.16, so $v = x \partial_x + \partial_y$. Show that $K_{\mathcal{F}} \sim 0$, that $F_0$ and $F_\infty$ are invariant, and that the singular points are $(0, \infty)$ and $(\infty, \infty)$, each with linear part of rank $1$ and with singular scheme of length $2$.
5. (B) Let $X$ be the blow-up of $\mathbb{P}^2$ at the nine base points of a general pencil of cubics and $\pi \colon X \to \mathbb{P}^1$ the induced elliptic fibration, whose singular fibres are twelve nodal cubics. Show that $K_{\mathcal{F}_\pi} \sim f$ and $N_{\mathcal{F}_\pi} \sim 2f$, and check with Proposition 15.1.13 that $\mathcal{F}_\pi$ has twelve singular points, the nodes.
6. (C) Let $\mathcal{F}$ be a Riccati foliation on $\mathbb{P}^1 \times \mathbb{P}^1$ for the first projection. Show that $\mathcal{F}$ is defined by a rational vector field $\partial_x + R(x, y)\partial_y$ with $R$ a polynomial of degree at most $2$ in $y$ with coefficients in $\mathbb{C}(x)$, and deduce that $\mathcal{F}$ is given by a vector field as in Proposition 15.1.16. Hint: on a general fibre the vector field is regular and transverse at $y = \infty$ too.

### Lean

None of the statements of this section is in Lean.

### Notes and history

The formulas of Propositions 15.1.12 and 15.1.15 are in Chapter 2 of Bru15, and they are the starting point of Brunella's classification (Bru99). The name Riccati foliation comes from the Riccati equation $y' = a(x) y^2 + b(x) y + c(x)$, whose solutions define such a foliation on $\mathbb{P}^1 \times \mathbb{P}^1$; Exercise 6 is the converse. Riccati and turbulent foliations are the foliations of Kodaira dimension $1$ that are not fibrations and are transverse to a fibration, and Chapter 2 meets them again in the classification. The Airy equation of Example 15.1.19 has no singular point in the affine plane, and all its singular scheme sits at one nilpotent point at infinity.
