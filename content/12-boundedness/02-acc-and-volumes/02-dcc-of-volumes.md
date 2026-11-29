---
title: DCC of volumes and automorphism groups
nodes: []
sources: [HMX14, HMX13, HMX18, Ale94, BCHM10, KM98]
reads_with: [HMX14:1, HMX13:1, KM98:5]
requires: [1.3, 4.2, P5.1, P5.2, P7.7]
level: advanced
kind: theorem
status: drafted
drafted_by: writer@claude-opus-5-5
reviewed_by: []
---
## DCC of volumes and automorphism groups

### Statement

The volume of a $\mathbb{Q}$-divisor is that of Definition P7.7.1. For a projective lc pair $(X, \Delta)$ with $\Delta$ a $\mathbb{Q}$-divisor, the volume of the pair is $\operatorname{vol}(K_X + \Delta)$. The *standard coefficients* are the numbers $1 - \frac1m$ for integers $m \geq 1$, together with $1$.

**Definition 12.2.10 (the set of volumes).** Fix $n \geq 1$ and a set $I \subseteq [0, 1] \cap \mathbb{Q}$. Let $\mathcal{V}_n(I)$ be the set of the numbers $\operatorname{vol}(K_X + \Delta)$, where $(X, \Delta)$ is a projective lc pair of dimension $n$ with coefficients in $I$.

**Theorem 12.2.11 (DCC of volumes; Hacon, McKernan and Xu; cited).** If $I \subseteq [0, 1] \cap \mathbb{Q}$ satisfies the DCC, then $\mathcal{V}_n(I)$ satisfies the DCC. In particular the positive elements of $\mathcal{V}_n(I)$ have a smallest element.

Lean: not yet in Lean.

This is HMX14, Theorem 1.3, where real coefficients are also allowed; the second sentence follows from Lemma 12.2.3.

**Proposition 12.2.12 (DCC of volumes on curves).** If $I \subseteq [0, 1] \cap \mathbb{Q}$ satisfies the DCC, then $\mathcal{V}_1(I)$ satisfies the DCC.

Lean: not yet in Lean.

**Theorem 12.2.13 (the smallest volume of a curve pair).** Let $(X, \Delta)$ be a projective lc pair of dimension $1$ with standard coefficients and $\deg(K_X + \Delta) > 0$. Then $\operatorname{vol}(K_X + \Delta) \geq \frac{1}{42}$, with equality if and only if $X \cong \mathbb{P}^1$ and $\Delta = \frac12 q_1 + \frac23 q_2 + \frac67 q_3$ for distinct points $q_1, q_2, q_3$.

Lean: not yet in Lean.

**Corollary 12.2.14 (the Hurwitz bound).** Let $C$ be a smooth projective curve of genus $g \geq 2$ and $G$ a finite group acting faithfully on $C$. Then $|G| \leq 84(g - 1)$. Equality holds if and only if $C/G \cong \mathbb{P}^1$ and the quotient map $C \to C/G$ is branched over three points with ramification indices $2$, $3$ and $7$.

Lean: not yet in Lean.

The next theorem is the higher dimensional form of Corollary 12.2.14. A variety of general type has a finite group $\operatorname{Bir}(X)$ of birational automorphisms, and its order is bounded linearly by the volume.

**Theorem 12.2.15 (birational automorphisms; Hacon, McKernan and Xu; cited).** For every $n$ there is a constant $c_n$ such that every smooth projective variety $X$ of general type and dimension $n$ satisfies $|\operatorname{Bir}(X)| \leq c_n \operatorname{vol}(K_X)$.

Lean: not yet in Lean.

This is HMX13, Theorem 1.1. For $n = 1$, $\operatorname{Bir}(X) = \operatorname{Aut}(X)$ and Corollary 12.2.14 gives $c_1 = 42$, since $\operatorname{vol}(K_X) = 2g - 2$.

### Proof in words

On a curve the volume of $K + \Delta$ is its degree when the degree is positive, so the DCC of volumes in dimension $1$ is the same subsequence argument as the global ACC: the genus and the number of points are bounded, and along a subsequence every coefficient is non-decreasing, so the volume is too. With standard coefficients the degree on $\mathbb{P}^1$ is $r - 2 - \sum 1/m_i$, and a finite case analysis on the smallest $m_i$ shows that the smallest positive value is $1 - \frac12 - \frac13 - \frac17 = \frac{1}{42}$. A group acting on a curve gives a quotient pair with standard coefficients, and the Hurwitz formula says that $2g - 2$ is $|G|$ times its volume, so the bound on the volume is a bound on the group. In higher dimensions the same quotient argument, with the DCC of volumes in place of the case analysis, is the starting point of Theorem 12.2.15.

### Examples

**Example 12.2.16 (the Klein quartic).** The curve $C = \{x^3 y + y^3 z + z^3 x = 0\} \subseteq \mathbb{P}^2$ is a smooth plane quartic, of genus $3$, and its automorphism group is the simple group $\mathrm{PSL}_2(\mathbb{F}_7)$ of order $168 = 84 \cdot 2$ (a classical fact due to Klein). So $C$ reaches the Hurwitz bound, and by Corollary 12.2.14 the quotient is $(\mathbb{P}^1, \frac12 q_1 + \frac23 q_2 + \frac67 q_3)$. The Hurwitz formula reads
$$2 \cdot 3 - 2 = 4 = 168 \cdot \tfrac{1}{42}.$$
Over $q_1$, $q_2$ and $q_3$ there are $168/2 = 84$, $168/3 = 56$ and $168/7 = 24$ points of $C$, with stabilizers of orders $2$, $3$ and $7$.

**Example 12.2.17 (volumes accumulate from below).** For $c \geq 7$ the pair $(\mathbb{P}^1, \frac12 q_1 + \frac23 q_2 + (1 - \frac1c) q_3)$ has volume $1 - \frac12 - \frac13 - \frac1c = \frac16 - \frac1c$. These volumes $\frac{1}{42}, \frac{1}{24}, \frac{1}{18}, \frac{1}{15}, \dots$ increase strictly to $\frac16$, which is the volume of $(\mathbb{P}^1, \frac12 q_1 + \frac23 q_2 + q_3)$. So $\mathcal{V}_1$ with standard coefficients satisfies the DCC but not the ACC, and $\frac16$ is an accumulation point that is itself a volume.

**Example 12.2.18 (the DCC hypothesis is needed).** Let $I = \{\frac12 + \frac1l : l \geq 3\}$, which does not satisfy the DCC. For four distinct points of $\mathbb{P}^1$ the pair $(\mathbb{P}^1, (\frac12 + \frac1l)(q_1 + q_2 + q_3 + q_4))$ is klt with volume $-2 + 4(\frac12 + \frac1l) = \frac4l$. These volumes decrease strictly to $0$, so $\mathcal{V}_1(I)$ fails the DCC and its positive elements have no smallest element.

### Proof

*Proof of Proposition 12.2.12.* Let $(X, \Delta)$ be a projective lc pair of dimension $1$ with coefficients in $I$, and write $\Delta = \sum_{i=1}^r d_i p_i$ with $d_i > 0$. By Example P7.7.9 the volume of the $\mathbb{Q}$-divisor $K_X + \Delta$ is $\max\{0, 2g - 2 + \sum_i d_i\}$, with $g = g(X)$. Suppose that $(X_l, \Delta_l)$ is a sequence of such pairs with strictly decreasing volumes $v_l$. Then $v_l > 0$ for $l \geq 2$, so after dropping one term $v_l = 2g_l - 2 + \sum_i d_{l, i}$ and $0 < v_l \leq v_1$. So $2 g_l - 2 \leq v_1$, and the genus is bounded. If $I \cap (0, 1]$ is empty then $\Delta_l = 0$ and $v_l = 2g_l - 2$ takes finitely many values, a contradiction. Otherwise let $\delta > 0$ be its smallest element (Lemma 12.2.3). Then $r_l \delta \leq v_1 + 2$, so the number $r_l$ of points is bounded. Pass to a subsequence with $g_l$ and $r_l$ constant, and by Lemma 12.2.3, applied $r$ times, to a further subsequence along which every $(d_{l, i})_l$ is non-decreasing. Then $v_l$ is non-decreasing, which contradicts the strict decrease. $\square$

*Proof of Theorem 12.2.13.* By Example P7.7.9 the volume is $v = \deg(K_X + \Delta) > 0$. Write $g = g(X)$.

If $g \geq 2$ then $v \geq 2g - 2 \geq 2$. If $g = 1$ then $v = \deg \Delta > 0$, so $\Delta$ has a nonzero coefficient, which is at least $\frac12$, and $v \geq \frac12$.

Let $g = 0$, so $X = \mathbb{P}^1$. Suppose first that every coefficient is less than $1$, and write $\Delta = \sum_{i=1}^r (1 - \frac{1}{m_i}) q_i$ with $m_i \geq 2$ and distinct $q_i$. Then $v = r - 2 - \sum_i \frac{1}{m_i}$, and $\frac{1}{m_i} \leq \frac12$.

- If $r \leq 2$, then $v < r - 2 \leq 0$, which is excluded.
- If $r \geq 5$, then $v \geq r - 2 - \frac r2 = \frac r2 - 2 \geq \frac12$.
- If $r = 4$, then $v = 2 - \sum_i \frac{1}{m_i} > 0$ forces some $m_i \geq 3$, so $\sum_i \frac{1}{m_i} \leq \frac32 + \frac13$ and $v \geq \frac16$.
- If $r = 3$, order the indices so that $a = m_1 \leq b = m_2 \leq c = m_3$, and put $s = \frac1a + \frac1b + \frac1c$, so $v = 1 - s > 0$. If $a \geq 4$ then $s \leq \frac34$ and $v \geq \frac14$. If $a = 3$ and $b = 3$, then $c \geq 4$ and $v \geq 1 - \frac23 - \frac14 = \frac{1}{12}$. If $a = 3$ and $b \geq 4$, then $v \geq 1 - \frac13 - \frac12 = \frac16$. If $a = 2$ and $b \geq 5$, then $v \geq 1 - \frac12 - \frac25 = \frac{1}{10}$. If $a = 2$ and $b = 4$, then $c \geq 5$ and $v \geq 1 - \frac12 - \frac14 - \frac15 = \frac{1}{20}$. If $a = 2$ and $b = 3$, then $v = \frac16 - \frac1c > 0$ forces $c \geq 7$, and $v \geq \frac16 - \frac17 = \frac{1}{42}$, with equality if and only if $c = 7$.

So $v \geq \frac{1}{42}$, with equality exactly for $(a, b, c) = (2, 3, 7)$, and in every other case of this paragraph $v \geq \frac{1}{24}$.

Suppose now that some coefficients equal $1$. Replace each coefficient $1$ by $1 - \frac1N$ for a large integer $N$. This lowers $v$ by a positive amount that tends to $0$ as $N$ grows, so for $N$ large the new pair still has positive degree, and by the previous paragraph its degree is at least $\frac{1}{42}$. So the original $v$ is strictly greater than $\frac{1}{42}$. $\square$

*Proof of Corollary 12.2.14.* The group $G$ is finite, so the quotient $D = C/G$ is a smooth projective curve and $\pi \colon C \to D$ is a finite separable morphism of degree $|G|$. For $P \in C$ the stabilizer $G_P$ is the inertia group of $P$, so $e_P = |G_P|$, and since $G$ acts transitively on the fibres of $\pi$, all points over a point $q \in D$ have the same ramification index $m_q$, and there are $|G| / m_q$ of them. The characteristic is $0$, so the ramification is tame, and Theorem P5.2.2 gives
$$2g - 2 = |G| (2g(D) - 2) + \sum_{q} \frac{|G|}{m_q} (m_q - 1) = |G| \deg(K_D + \Delta_D), \qquad \Delta_D = \sum_q \Big(1 - \frac{1}{m_q}\Big) q.$$
The pair $(D, \Delta_D)$ has standard coefficients, and $\deg(K_D + \Delta_D) = (2g - 2) / |G| > 0$. By Theorem 12.2.13 this degree is at least $\frac{1}{42}$, so $|G| \leq 42(2g - 2) = 84(g - 1)$. Equality holds if and only if the degree is $\frac{1}{42}$, which by Theorem 12.2.13 means that $D \cong \mathbb{P}^1$ and the branch data are $(2, 3, 7)$. $\square$

*Outline of the proof of Theorem 12.2.15 (HMX13).* The group $\operatorname{Bir}(X)$ acts by automorphisms on the canonical model $X_c$ of $X$, which exists by the finite generation of the canonical ring (BCHM10), and $\operatorname{vol}(K_X) = \operatorname{vol}(K_{X_c})$. Let $G = \operatorname{Bir}(X)$, a finite group, and $Y = X_c / G$. Then $K_{X_c} = \rho^*(K_Y + \Delta_Y)$ for the quotient map $\rho$, with $\Delta_Y$ of standard coefficients along the branch divisors, exactly as in the proof of Corollary 12.2.14, and $(Y, \Delta_Y)$ is lc with $K_Y + \Delta_Y$ ample. So
$$\operatorname{vol}(K_X) = |G| \operatorname{vol}(K_Y + \Delta_Y).$$
By Theorem 12.2.11 for the standard coefficients the positive volumes $\operatorname{vol}(K_Y + \Delta_Y)$ in dimension $n$ have a smallest element $v_n > 0$, and $c_n = 1 / v_n$ works. In HMX13 the order of the argument is reversed: the boundedness results of that paper give the DCC of volumes for pairs with standard coefficients, and the bound on $\operatorname{Bir}(X)$ follows. $\square$

### Exercises

1. (A) Compute the volumes of the pairs $(\mathbb{P}^1, \sum_{i=1}^3 (1 - \frac{1}{m_i}) q_i)$ for $(m_1, m_2, m_3) = (2, 3, 8)$, $(2, 4, 5)$ and $(3, 3, 4)$, and check that they are $\frac{1}{24}$, $\frac{1}{20}$ and $\frac{1}{12}$.
2. (A) Compute the volume of $(\mathbb{P}^1, \frac23 (q_1 + q_2 + q_3 + q_4))$ and of $(E, \frac12 q)$ for an elliptic curve $E$ and a point $q$.
3. (B) Show that the accumulation points of the set of volumes of curve pairs with standard coefficients that lie in $[0, \frac14]$ are exactly $\frac16$ and $\frac14$.
4. (B) Let $G$ act on a smooth projective curve $C$ of genus $g \geq 2$ with $C/G \cong \mathbb{P}^1$ and branch data $(2, 3, 7)$. Show that $|G| = 84(g - 1)$, that $|G|$ is divisible by $42$, and that the number of points of $C$ with a nontrivial stabilizer is $\frac{41}{42} |G|$. Check this for the Klein quartic of Example 12.2.16.
5. (B) Let $G$ be a cyclic group of order $p$, a prime, acting on a curve $C$ of genus $g \geq 2$ with quotient $\mathbb{P}^1$ and $r$ branch points. Show that $2g - 2 = (p - 1) r - 2p$, and deduce that $p \leq 2g + 1$.
6. (C) Let $C_1$ and $C_2$ be smooth projective curves of genera $g_1, g_2 \geq 2$ and $X = C_1 \times C_2$. Compute $\operatorname{vol}(K_X) = 8 (g_1 - 1)(g_2 - 1)$. For finite groups $G_i$ acting on $C_i$, show that $G_1 \times G_2$ acts on $X$ with $|G_1 \times G_2| \leq 882 \operatorname{vol}(K_X)$, and describe the quotient pair $(X / (G_1 \times G_2), \Delta)$ and its volume when both actions reach the Hurwitz bound.

### Lean

None of the statements of this section is in Lean.

### Notes and history

Hurwitz proved the bound $84(g - 1)$ in 1893, and Klein had found the quartic with $168$ automorphisms. Alexeev proved the DCC of volumes for surfaces (Ale94), and Hacon, McKernan and Xu proved it in all dimensions, first for standard coefficients together with the bound on birational automorphisms (HMX13) and then for DCC coefficients (HMX14). Section 3 uses the DCC of volumes to bound the stable pairs with fixed volume (HMX18).
