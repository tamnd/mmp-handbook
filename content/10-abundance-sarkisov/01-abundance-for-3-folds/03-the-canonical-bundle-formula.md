---
title: The canonical bundle formula
nodes: []
sources: [FM00, BHPV04a, Kaw85b, Fuj17d]
reads_with: [FM00:2]
requires: [2.5, 4.6]
level: advanced
kind: theorem
status: drafted
drafted_by: writer@claude-opus-5-5
reviewed_by: []
---
## The canonical bundle formula

### Statement

The proof of Theorem 10.1.13 runs through the Iitaka fibration $f \colon X \to Y$, on whose general fibre the canonical divisor is torsion, and it needs a formula for $K_X$ as the pullback of a divisor on $Y$. For an elliptic surface that formula is Kodaira's, Theorem 2.5.6. This section writes it in the form used in higher dimensions, with a discriminant part measuring the singular fibres and a moduli part measuring the variation of the fibres, and proves abundance for elliptic surfaces from it.

Throughout, $k = \mathbb{C}$ and $f \colon S \to B$ is a relatively minimal elliptic fibration, as in Theorem 2.5.6: $S$ is a smooth projective surface, $B$ a smooth projective curve of genus $g$, $f_* \mathcal{O}_S = \mathcal{O}_B$, the general fibre is a smooth curve of genus $1$ and no fibre contains a $(-1)$-curve. Let $L = (R^1 f_* \mathcal{O}_S)^\vee$, a line bundle of degree $\chi(\mathcal{O}_S)$, and let $J \colon B \to \mathbb{P}^1$ be the map that sends $b$ to the $j$-invariant of $f^{-1}(b)$ for $b$ with smooth fibre.

**Definition 10.1.21 (discriminant and moduli parts).** For $b \in B$, let $c_b$ be the log canonical threshold of $f^* b$ over a neighbourhood of $b$ (Definition 4.6.1): the largest $t$ such that $(S, t f^* b)$ is lc over a neighbourhood of $b$. The *discriminant part* is $B_B = \sum_{b \in B} (1 - c_b)\, b$, a finite sum, since $c_b = 1$ when $f^{-1}(b)$ is smooth. The *moduli part* is the $\mathbb{Q}$-divisor class $M_B = L - \sum_{b} (1 - c_b) b + \sum_i (1 - 1/m_i) b_i$, the sum over $i$ being over the multiple fibres $f^* b_i = m_i F_i$ of Theorem 2.5.6.

**Theorem 10.1.22 (the canonical bundle formula).** In this situation
$$K_S \sim_{\mathbb{Q}} f^*(K_B + B_B + M_B), \qquad 12\, M_B \sim_{\mathbb{Q}} J^* \mathcal{O}_{\mathbb{P}^1}(1), \qquad \deg M_B = \frac{\deg J}{12} \ge 0.$$
If $f^{-1}(b)$ is a multiple fibre $m I_n$ then $1 - c_b = 1 - 1/m$, and for a fibre that is not multiple the coefficient $1 - c_b$ depends only on its Kodaira type:

| type | $I_n$ | $I_n^*$ | $II$ | $III$ | $IV$ | $IV^*$ | $III^*$ | $II^*$ |
|---|---|---|---|---|---|---|---|---|
| $1 - c_b$ | $0$ | $1/2$ | $1/6$ | $1/4$ | $1/3$ | $2/3$ | $3/4$ | $5/6$ |
| $e(F_b)$ | $n$ | $n + 6$ | $2$ | $3$ | $4$ | $8$ | $9$ | $10$ |

Lean: not yet in Lean.

**Proposition 10.1.23 (abundance for elliptic surfaces).** Put $\delta = \deg(K_B + B_B + M_B) = 2g - 2 + \chi(\mathcal{O}_S) + \sum_i (1 - 1/m_i)$. Then $K_S$ is nef if and only if $\delta \ge 0$, and in that case $K_S$ is semiample and $\kappa(S) = \nu(K_S)$, which is $1$ if $\delta > 0$ and $0$ if $\delta = 0$.

Lean: not yet in Lean.

### Proof in words

Kodaira's formula already writes $K_S$ as a pullback up to the multiple fibres, and a multiple fibre $m_i F_i$ contributes $(m_i - 1) F_i \sim_{\mathbb{Q}} f^*((1 - 1/m_i) b_i)$; this is the discriminant coefficient $1 - c_b$ at a multiple fibre. At the other singular fibres the discriminant is a local invariant, and subtracting it from $L$ leaves the moduli part, whose degree is read off from the Euler numbers. Noether's formula $e(S) = 12\chi(\mathcal{O}_S)$ for an elliptic surface, with $e(S) = \sum_b e(F_b)$, and the table show that $12 \deg M_B$ is the number of poles of $J$ counted with multiplicity, the degree of $J$. In the form $12 M_B \sim_{\mathbb{Q}} J^* \mathcal{O}(1)$ this is a statement about the Hodge bundle and the modular form $\Delta$ of weight $12$. Abundance for elliptic surfaces then reduces to abundance for a $\mathbb{Q}$-divisor on a curve, plus one case, $g = 1$ with $\delta = 0$, where the moduli part must be shown torsion, and there $J$ is constant.

### Examples

**Example 10.1.24 (a Dolgachev surface).** Let $f \colon S \to \mathbb{P}^1$ be obtained from a rational elliptic surface by two logarithmic transformations, of multiplicities $2$ and $3$, so that $\chi(\mathcal{O}_S) = 1$, $g = 0$ and the multiple fibres are $f^* b_1 = 2F_1$ and $f^* b_2 = 3F_2$. Then
$$\delta = -2 + 1 + \frac12 + \frac23 = \frac16 > 0.$$
By Theorem 2.5.6, $K_S \sim f^*(K_B + L) + F_1 + 2F_2$ with $\deg(K_B + L) = -1$. Since $2F_1 = f^* b_1$ and $3F_2 = f^* b_2$, $6K_S \sim f^*(6(K_B + L)) + 3 f^* b_1 + 4 f^* b_2 = f^* \mathcal{O}_{\mathbb{P}^1}(-6 + 3 + 4) = f^* \mathcal{O}_{\mathbb{P}^1}(1)$. So $6K_S$ is base point free and $\kappa(S) = \nu(K_S) = 1$. By Corollary 2.5.8,
$$P_m(S) = h^0\Big(\mathbb{P}^1, \mathcal{O}\big(-m + \lfloor m/2 \rfloor + \lfloor 2m/3 \rfloor\big)\Big) = \max\big(0, -m + \lfloor m/2 \rfloor + \lfloor 2m/3 \rfloor + 1\big),$$
so $P_1 = 0$, $P_2 = 1$, $P_3 = 1$, $P_4 = 1$, $P_5 = 1$ and $P_6 = 2$. The surface has $p_g = q = 0$ and is not rational, because $P_2 \ne 0$. The small multiples are not base point free: $2K_S \sim f^* \mathcal{O}(-2) + 2F_1 + 4F_2 \sim f^* \mathcal{O}(-2 + 1 + 1) + F_2 = F_2$, so $|2K_S| = \{F_2\}$, and similarly $3K_S \sim f^* \mathcal{O}(-3 + 1 + 2) + F_1 = F_1$, so $|3K_S| = \{F_1\}$. Neither is a pullback from $\mathbb{P}^1$, and $|6K_S|$ is the first pluricanonical system that defines the fibration.

**Example 10.1.25 (a rational elliptic surface).** Let $S$ be the blow-up of $\mathbb{P}^2$ at the nine base points of a general pencil of cubics, with $f \colon S \to \mathbb{P}^1$ the pencil. It has $\chi(\mathcal{O}_S) = 1$, twelve fibres of type $I_1$ and no multiple fibres, so $e(S) = 12$ as Noether's formula requires. Here $B_B = 0$, $\deg M_B = 12/12 = 1$, and $K_B + B_B + M_B$ has degree $-1$, so $K_S \sim -F$ is not nef, $\delta = -1$ and $\kappa(S) = -\infty$. The function $J$ has a simple pole at each $I_1$ fibre, so $\deg J = 12$.

**Example 10.1.26 (two elliptic K3 surfaces).** Let $f \colon S \to \mathbb{P}^1$ be an elliptic K3 surface, so $\chi(\mathcal{O}_S) = 2$, $e(S) = 24$ and $K_S \sim 0$. If all singular fibres are of type $I_1$, there are $24$ of them, $B_B = 0$, $\deg J = 24$ and $\deg M_B = 2$, and $K_B + M_B$ has degree $-2 + 2 = 0$. If instead $S$ has one fibre of type $II^*$ and $14$ fibres of type $I_1$, then $e(S) = 10 + 14 = 24$, $B_B = \frac56 b_0$, $\deg J = 14$ and $\deg M_B = \frac{14}{12} = \frac76$, and again $\deg(K_B + B_B + M_B) = -2 + \frac56 + \frac76 = 0$. In both cases $M_B$ is not an integral divisor class in general, and only the combination $K_B + B_B + M_B$ is linearly trivial.

### Proof

*Theorem 10.1.22.* First the table. If $f^{-1}(b)$ is of type $I_n$, it is a reduced nodal curve or a cycle of smooth rational curves, which is a reduced divisor with normal crossings, so $(S, f^* b)$ is lc and $c_b = 1$. A fibre of type $I_n^*$, $IV^*$, $III^*$ or $II^*$ has simple normal crossing support, a tree of smooth rational curves, with largest multiplicity $2$, $3$, $4$ and $6$ respectively; for a divisor $\sum_j a_j E_j$ with simple normal crossing support the lc threshold is $\min_j 1/a_j$, which gives $c_b = 1/2, 1/3, 1/4, 1/6$. A fibre of type $II$ is a cuspidal curve, locally $y^2 = x^3$, with threshold $\frac12 + \frac13 = \frac56$. A fibre of type $III$ is two smooth curves with a tangency of order $2$, locally $y(y - x^2) = 0$, with threshold $\frac34$, and a fibre of type $IV$ is three smooth curves through one point with distinct tangents, with threshold $\frac23$. These local thresholds are computed on the minimal log resolution, as in Volume 4. A multiple fibre $m I_n$ has $f^* b = m F$ with $F$ of type $I_n$, so $c_b = 1/m$. The Euler numbers of the fibres are those of Kodaira's list (BHPV04a).

Now the formula. By Theorem 2.5.6, $K_S \sim f^*(K_B + L) + \sum_i (m_i - 1) F_i$, and $(m_i - 1) F_i = \frac{m_i - 1}{m_i} f^* b_i$ as $\mathbb{Q}$-divisors. So
$$K_S \sim_{\mathbb{Q}} f^*\Big(K_B + L + \sum_i \big(1 - \tfrac{1}{m_i}\big) b_i\Big) = f^*(K_B + B_B + M_B)$$
by the definition of $M_B$. For the degree, $\deg L = \chi(\mathcal{O}_S)$ and $e(S) = 12\chi(\mathcal{O}_S)$ by Noether's formula, since $K_S^2 = 0$ (Corollary 2.5.8). The topological Euler number of $S$ is $e(S) = e(B) e(F) + \sum_b e(F_b) = \sum_b e(F_b)$, because a smooth fibre has $e = 0$. A multiple fibre $m I_n$ has $e = n$ and contributes $1 - 1/m$ both to $B_B$ and to the last sum in $M_B$, so it contributes nothing to $\deg M_B$ except through $L$. Hence
$$12 \deg M_B = \sum_b \big(e(F_b) - 12 (1 - c_b^{\mathrm{red}})\big),$$
where $c_b^{\mathrm{red}}$ is the threshold of the reduced type of the fibre. By the table, $e - 12(1 - c)$ is $n$ for types $I_n$ and $I_n^*$ (and for $m I_n$), and $0$ for types $II$, $III$, $IV$, $IV^*$, $III^*$, $II^*$: for example $10 - 12 \cdot \frac56 = 0$ and $n + 6 - 12 \cdot \frac12 = n$. On the other hand the $j$-function has a pole of order $n$ at a fibre of type $I_n$ or $I_n^*$ and is finite at the other types, so $\deg J = \sum_{I_n, I_n^*} n = 12 \deg M_B \ge 0$. The finer statement $12 M_B \sim_{\mathbb{Q}} J^* \mathcal{O}_{\mathbb{P}^1}(1)$ is the identification of $L^{12}$ with the pullback of the line bundle of modular forms of weight $12$, twisted by the local contributions; it is FM00, Section 2, after Kodaira, and is not reproved here.

*Proposition 10.1.23.* The divisor $D = K_B + B_B + M_B$ has degree $\delta$, the degree of the right side computed above. Since $K_S \sim_{\mathbb{Q}} f^* D$ and $f$ is surjective, $K_S$ is nef if and only if $\deg D \ge 0$. If $\delta > 0$, then $D$ is an ample $\mathbb{Q}$-divisor on a curve and $K_S$ is the pullback of a semiample class, so it is semiample with $\nu(K_S) = \kappa(S) = 1$. Let $\delta = 0$, so $K_S \equiv 0$ and $\nu(K_S) = 0$. If $g \ge 2$, then $\delta \ge 2g - 2 > 0$, so $g \le 1$. If $g = 0$, some multiple $ND$ is an integral divisor of degree $0$ on $\mathbb{P}^1$, hence $ND \sim 0$ and $NK_S \sim 0$. If $g = 1$, then $\chi(\mathcal{O}_S) + \sum_i (1 - 1/m_i) = 0$ with $\chi(\mathcal{O}_S) \ge 0$, so $\chi(\mathcal{O}_S) = 0$ and there are no multiple fibres. Then $e(S) = 0$, every fibre has $e(F_b) = 0$, so every fibre is smooth, $B_B = 0$, and $\deg J = 12 \deg M_B = 0$, so $J$ is constant and $12 M_B \sim_{\mathbb{Q}} 0$ by Theorem 10.1.22. With $K_B \sim 0$ this gives $D \sim_{\mathbb{Q}} 0$, and $K_S \sim_{\mathbb{Q}} 0$. In both cases $K_S$ is semiample and $\kappa(S) = 0 = \nu(K_S)$. The same conclusion follows from part 3 of Corollary 2.5.8: $\delta = 0$ gives $\kappa(S) = 0$, so some $NK_S$ is linearly equivalent to an effective divisor that is numerically trivial, hence to $0$.

### Exercises

1. (A) Let $S = E \times C$ with $E$ elliptic and $C$ of genus $g$, fibred over $C$. Compute $B_B$, $M_B$ and $\delta$, and check Proposition 10.1.23.
2. (A) Compute the plurigenera $P_1, \dots, P_{12}$ of an elliptic surface over $\mathbb{P}^1$ with $\chi(\mathcal{O}_S) = 1$ and multiple fibres of multiplicities $2$ and $5$. Find the smallest $N$ with $|NK_S|$ base point free.
3. (B) Show that an elliptic surface over $\mathbb{P}^1$ with $\chi(\mathcal{O}_S) = 1$ and two multiple fibres of multiplicities $2$ and $2$ has $\delta = 0$, and find the order of $K_S$ in $\operatorname{Pic} S$.
4. (B) Verify the threshold $c_b = \frac34$ for a fibre of type $III$ by blowing up the tangency point of $y(y - x^2) = 0$ twice and computing the discrepancies.
5. (B) A Weierstrass fibration $y^2 = x^3 + a(t) x + b(t)$ over $\mathbb{P}^1$ with $\deg a \le 8$ and $\deg b \le 12$ defines an elliptic K3 surface after resolution. For $a = 0$ and $b = t^{10} - 1$, with the fibre at infinity read off from $\deg b = 10 < 12$, find the singular fibres, $B_B$ and $\deg M_B$, and check that $\deg(K_B + B_B + M_B) = 0$.
6. (C) Show that the coefficients of $B_B$ for all relatively minimal elliptic fibrations form the set $\{0, \frac16, \frac14, \frac13, \frac12, \frac23, \frac34, \frac56\} \cup \{1 - \frac1m : m \ge 2\}$, and that this set satisfies the descending chain condition and has $1$ as its only accumulation point.

### Lean

The canonical bundle formula and elliptic fibrations are not in the library.

### Notes and history

Kodaira proved the formula of Theorem 2.5.6 and computed the singular fibres of elliptic surfaces. The form with a discriminant part given by lc thresholds and a moduli part is due to Kawamata for fibrations with fibres of Kodaira dimension zero, as used in Kaw85b, and to Fujino and Mori in general (FM00), where the moduli part of an elliptic fibration is identified with $J^* \mathcal{O}(1)/12$. Ambro proved that the moduli part is nef and, for fibrations of the kind arising from lc pairs, the pullback of a nef divisor on a birational model of the base; whether it is semiample, the b-semiampleness conjecture of Prokhorov and Shokurov, is open in general and is the obstruction to proving abundance by induction on the dimension through the Iitaka fibration. The table of thresholds is in Fuj17d and many other places; the Euler numbers are Kodaira's.
