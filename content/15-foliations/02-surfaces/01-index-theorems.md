---
title: Index theorems and negative curves
nodes: []
sources: [CS82, BB72, Bru15]
reads_with: [Bru15:2]
requires: [P5.5, P5.6]
level: research
kind: theorem
status: drafted
drafted_by: writer@claude-opus-5-5
reviewed_by: []
---
## Index theorems and negative curves

### Statement

Let $\mathcal{F}$ be a foliation on a smooth projective surface $X$. Let $C$ be an $\mathcal{F}$-invariant curve and $p \in C$ a point where $C$ is smooth. Choose local coordinates with $C = \{y = 0\}$ near $p = (0, 0)$. Invariance means that a local generator has the form $v = a \partial_x + y c \, \partial_y$, and $a(x, 0) \neq 0$ as in the previous chapter.

**Definition 15.2.1 (the Camacho-Sad index).** The *Camacho-Sad index* of $\mathcal{F}$ along $C$ at $p$ is
$$\operatorname{CS}(\mathcal{F}, C, p) = \operatorname{Res}_{x = 0} \frac{c(x, 0)}{a(x, 0)} \, dx .$$

By Bru15, Chapter 2, the residue does not depend on the coordinates and on the generator. At a point where $a(0, 0) \neq 0$, that is a regular point of $\mathcal{F}$ on $C$, the form has no pole and the index is $0$.

**Lemma 15.2.2 (computing the index).** Let $C$ be invariant and smooth at $p$.

1. If $p$ is singular and the linear part $Dv(p)$ has eigenvalue $\lambda_C \neq 0$ on the tangent line $T_p C$ and other eigenvalue $\lambda_N$, then $\operatorname{CS}(\mathcal{F}, C, p) = \lambda_N / \lambda_C$.
2. Let $\pi \colon \tilde X \to X$ be the blow-up of $p$ with exceptional curve $E$, let $\tilde C$ be the strict transform of $C$ and $q = \tilde C \cap E$. Then $\tilde C$ is $\pi^* \mathcal{F}$-invariant and $\operatorname{CS}(\pi^* \mathcal{F}, \tilde C, q) = \operatorname{CS}(\mathcal{F}, C, p) - 1$.

Lean: not yet in Lean.

**Theorem 15.2.3 (Camacho-Sad formula).** Let $C$ be a smooth compact $\mathcal{F}$-invariant curve. Then
$$\sum_{p \in C \cap \operatorname{Sing}(\mathcal{F})} \operatorname{CS}(\mathcal{F}, C, p) = C^2 .$$

Lean: not yet in Lean.

This theorem is cited from CS82; see Bru15, Chapter 2, which also extends it to singular invariant curves with a corrected index at the singular points of $C$.

**Theorem 15.2.4 (the separatrix theorem).** Every singular point of a foliation on a smooth surface has a separatrix: an irreducible germ of analytic curve through the point that is invariant.

Lean: not yet in Lean.

This theorem is cited from CS82.

**Definition 15.2.5 (the Baum-Bott index).** Let $p$ be a singular point and $v = a \partial_x + b \partial_y$ a local generator. The *Baum-Bott index* is the Grothendieck residue
$$\operatorname{BB}(\mathcal{F}, p) = \operatorname{Res}_p \left[ \frac{(\operatorname{tr} Dv)^2 \, dx \wedge dy}{a \; b} \right],$$
where $\operatorname{tr} Dv = a_x + b_y$. If $\det Dv(p) \neq 0$, then $\operatorname{BB}(\mathcal{F}, p) = (\operatorname{tr} Dv(p))^2 / \det Dv(p)$.

**Theorem 15.2.6 (Baum-Bott formula).** $\sum_{p \in \operatorname{Sing}(\mathcal{F})} \operatorname{BB}(\mathcal{F}, p) = N_{\mathcal{F}}^2$.

Lean: not yet in Lean.

This theorem is cited from BB72; see Bru15, Chapter 2.

**Proposition 15.2.7 (curves that are negative for $K_{\mathcal{F}}$ and for the intersection form).** Let $C$ be an integral curve with $K_{\mathcal{F}} \cdot C < 0$ and $C^2 < 0$. Then $C$ is $\mathcal{F}$-invariant. If $C$ is also smooth, then $C \cong \mathbb{P}^1$, $C$ contains exactly one singular point $p$ of $\mathcal{F}$, $Z(\mathcal{F}, C) = 1$, $K_{\mathcal{F}} \cdot C = -1$ and $\operatorname{CS}(\mathcal{F}, C, p) = C^2$.

Lean: not yet in Lean.

### Proof in words

The Camacho-Sad index is a residue of the ratio of the normal and the tangential parts of the vector field along the invariant curve. At a nondegenerate point this ratio has a simple pole with residue the ratio of eigenvalues, and a blow-up subtracts $1$ because the normal coordinate $y$ becomes $t x$. The two index theorems are cited. The proposition on negative curves needs only the tangency formula and the Camacho-Sad formula: a curve that is not invariant has $\operatorname{tang} = K_{\mathcal{F}} \cdot C + C^2 \geq 0$, and a smooth invariant curve has $K_{\mathcal{F}} \cdot C = Z(\mathcal{F}, C) - \chi(C)$, which is negative only for a rational curve with at most one zero, and zero singular points would give $C^2 = 0$.

### Examples

**Example 15.2.8 (a linear foliation of the plane).** Let $\lambda \in \mathbb{C} \setminus \{0, 1\}$ and let $\mathcal{F}$ be the degree $1$ foliation of $\mathbb{P}^2$ given by $v = x \partial_x + \lambda y \partial_y$. Its singular points are the origin, $[1 : 0 : 0]$ and $[0 : 1 : 0]$; in the charts $(u, w) = (1/x, y/x)$ and $(s, t) = (x/y, 1/y)$ the generator is $-u \partial_u + (\lambda - 1) w \partial_w$ and $(1 - \lambda) s \partial_s - \lambda t \partial_t$. The line $\{y = 0\}$ passes through the origin, with $\operatorname{CS} = \lambda / 1$, and through $[1 : 0 : 0]$, where it is $\{w = 0\}$ and $\operatorname{CS} = (\lambda - 1)/(-1)$. The sum is $1 = L^2$. The line at infinity passes through $[1 : 0 : 0]$, where it is $\{u = 0\}$ and $\operatorname{CS} = -1/(\lambda - 1)$, and through $[0 : 1 : 0]$, where it is $\{t = 0\}$ and $\operatorname{CS} = -\lambda / (1 - \lambda)$; the sum is $(1 - \lambda)/(1 - \lambda) = 1$. The Baum-Bott indices are $(1 + \lambda)^2 / \lambda$, $(\lambda - 2)^2 / (1 - \lambda)$ and $(1 - 2\lambda)^2 / (\lambda (\lambda - 1))$. Over the common denominator $\lambda(1 - \lambda)$ their sum has numerator $(1 + \lambda)^2(1 - \lambda) + \lambda(\lambda - 2)^2 - (1 - 2\lambda)^2 = 9 \lambda (1 - \lambda)$, so the sum is $9 = N_{\mathcal{F}}^2$, as Theorem 15.2.6 and $N_{\mathcal{F}} = 3H$ require.

**Example 15.2.9 (the Riccati foliation of the previous chapter).** Let $v = x(x^2 - 1)\partial_x + \mu y \partial_y$ on $\mathbb{P}^1 \times \mathbb{P}^1$ with $\mu \notin \mathbb{Q}$, with the six singular points computed in the previous chapter. Along $C = \{y = 0\}$ the indices are $\mu / (-1)$, $\mu / 2$ and $\mu / 2$ at $x = 0, 1, -1$, with sum $0 = C^2$. Along the fibre $F_0 = \{x = 0\}$ the indices are $-1/\mu$ at $(0, 0)$ and $(-1)/(-\mu) = 1/\mu$ at $(0, \infty)$, with sum $0 = F_0^2$. The Baum-Bott indices add up to
$$\frac{(\mu - 1)^2}{-\mu} + \frac{(\mu + 1)^2}{\mu} + 2 \frac{(\mu + 2)^2}{2 \mu} + 2 \frac{(2 - \mu)^2}{-2\mu} = 4 + 8 = 12,$$
and $N_{\mathcal{F}} \sim 3f + 2h$ has $N_{\mathcal{F}}^2 = 12$.

**Example 15.2.10 (the exceptional curve of a regular point).** Blow up a regular point $p$ of $\mathcal{F}$. By Example 15.1.25, $E$ is invariant with one singular point $q$, with linear part $x \partial_x - t \partial_t$, and $E = \{x = 0\}$ there. The eigenvalue along $E$ is $-1$ and the normal one is $1$, so $\operatorname{CS}(\tilde{\mathcal{F}}, E, q) = -1 = E^2$. Here $N_{\tilde{\mathcal{F}}} \sim K_{\tilde{\mathcal{F}}} - K_{\tilde X} \sim \pi^* N_{\mathcal{F}}$, so $N^2$ does not change, and indeed $\operatorname{BB}(\tilde{\mathcal{F}}, q) = 0^2 / (-1) = 0$. The curve $E$ is an example of Proposition 15.2.7: $K_{\tilde{\mathcal{F}}} \cdot E = -1$ and $E^2 = -1$.

### Proof

*Proof of Lemma 15.2.2.* Item 1. With $v = a \partial_x + y c \partial_y$, the linear part at $p$ is the matrix with rows $(a_x(0), a_y(0))$ and $(0, c(0))$, since $b = y c$ has $b_x(0) = 0$ and $b_y(0) = c(0)$. Its eigenvalues are $a_x(0)$, with eigenvector $\partial_x$ tangent to $C$, and $c(0)$. So $\lambda_C = a_x(0) \neq 0$ and $\lambda_N = c(0)$. Then $a(x, 0) = \lambda_C x (1 + O(x))$, and the residue of $c(x, 0)/a(x, 0)$ at $0$ is $c(0)/\lambda_C$.

Item 2. Use the chart $y = t x$ with $E = \{x = 0\}$, where $\tilde C = \{t = 0\}$ and $q = (0, 0)$. By the proof of Lemma 15.1.22, $\pi^* v = a(x, t x) \partial_x + x^{-1}(b(x, t x) - t a(x, t x)) \partial_t$, and $\pi^* v = x^e w$ near $q$, where $w$ generates $\pi^* \mathcal{F}$ and $e$ is $\nu - 1$ or $\nu$. Since $b(x, t x) = t x \, c(x, t x)$,
$$\pi^* v = a(x, t x) \partial_x + t \big(c(x, t x) - x^{-1} a(x, t x)\big) \partial_t .$$
The $\partial_t$ coefficient is divisible by $t$, so $\tilde C$ is invariant, and $w = \tilde a \partial_x + t \tilde c \partial_t$ with $\tilde a = x^{-e} a(x, t x)$ and $\tilde c = x^{-e}(c(x, t x) - x^{-1} a(x, t x))$. The factor $x^{-e}$ cancels in the ratio of Definition 15.2.1, so
$$\frac{\tilde c(x, 0)}{\tilde a(x, 0)} = \frac{c(x, 0) - x^{-1} a(x, 0)}{a(x, 0)} = \frac{c(x, 0)}{a(x, 0)} - \frac{1}{x}.$$
Its residue at $x = 0$ is $\operatorname{CS}(\mathcal{F}, C, p) - 1$. $\square$

*Proof of Proposition 15.2.7.* If $C$ were not invariant, Proposition 15.1.6 would give $0 \leq \operatorname{tang}(\mathcal{F}, C) = K_{\mathcal{F}} \cdot C + C^2 < 0$. So $C$ is invariant. Let $C$ be smooth of genus $g$. Proposition 15.1.12 gives $K_{\mathcal{F}} \cdot C = Z(\mathcal{F}, C) - 2 + 2g < 0$ with $Z(\mathcal{F}, C) \geq 0$, so $g = 0$ and $Z(\mathcal{F}, C) \leq 1$. If $Z(\mathcal{F}, C) = 0$, then $C$ contains no singular point, and Theorem 15.2.3 gives $C^2 = 0$, a contradiction. So $Z(\mathcal{F}, C) = 1$: there is exactly one singular point $p$ on $C$, $K_{\mathcal{F}} \cdot C = -1$, and Theorem 15.2.3 gives $\operatorname{CS}(\mathcal{F}, C, p) = C^2$. $\square$

### Exercises

1. (A) For the linear foliation $x \partial_x + \lambda y \partial_y$ on $\mathbb{P}^1 \times \mathbb{P}^1$, compute the Camacho-Sad indices along the four invariant curves $\{x = 0\}$, $\{x = \infty\}$, $\{y = 0\}$, $\{y = \infty\}$, and check Theorem 15.2.3 on each.
2. (A) Let $k \geq 1$, $\mu \in \mathbb{C}$ and $v = x^{k + 1} \partial_x + y(1 + \mu x^k) \partial_y$, a saddle-node. Show that $\operatorname{CS}(\mathcal{F}, \{y = 0\}, 0) = \mu$ and $\operatorname{CS}(\mathcal{F}, \{x = 0\}, 0) = 0$.
3. (A) Let $\mathcal{F}$ be a foliation of degree $d$ on $\mathbb{P}^2$. Use Theorem 15.2.3 to show again that every invariant line contains a singular point, and use Theorem 15.2.6 to compute $\sum_p \operatorname{BB}(\mathcal{F}, p)$.
4. (B) Let $p$ be a nondegenerate reduced singular point with eigenvalues $\lambda_1, \lambda_2$, and let $q_1, q_2$ be the two singular points on $E$ after the blow-up of $p$ (Proposition 15.1.23). Show that $\operatorname{BB}(q_1) + \operatorname{BB}(q_2) = \operatorname{BB}(p) - 1$, and explain this with $N_{\tilde{\mathcal{F}}} \sim \pi^* N_{\mathcal{F}} - E$.
5. (B) In the situation of item 2 of Lemma 15.2.2, let $p$ be a nondegenerate reduced point and $C$ one of its two smooth separatrices. Compute the Camacho-Sad indices of $\pi^* \mathcal{F}$ along $E$ at the two singular points of $E$ and check that their sum is $-1$.
6. (C) Let $\mathcal{F}$ be a foliation of degree $d$ on $\mathbb{P}^2$ all of whose singular points have invertible linear part. Show that not all of them are radial unless $d = 0$. Hint: compare $4(d^2 + d + 1)$ with $(d + 2)^2$.

### Lean

None of the statements of this section is in Lean.

### Notes and history

The index theorem of Camacho and Sad was proved in CS82 as a step in the proof of the separatrix theorem, Theorem 15.2.4. The Baum-Bott theorem (BB72) is a residue formula for characteristic classes of singular foliations in any dimension, and on a surface it reduces to Theorem 15.2.6. Brunella's book (Bru15) puts the tangency formula, the formulas along invariant curves and the two index theorems together; they replace, for foliations, the use of the vanishing theorems in the classical theory of surfaces. Proposition 15.2.7 is the first step of the foliated cone theorem of the next section.
