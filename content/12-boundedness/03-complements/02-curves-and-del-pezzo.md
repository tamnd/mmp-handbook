---
title: Complements on curves and del Pezzo surfaces
nodes: []
sources: [Sho92, Sho00, Pro01, KM98]
reads_with: [Pro01:4, KM98:5]
requires: [4.2, 4.6, P5.5, P5.9, P5.10, P7.8, 12.2]
level: advanced
kind: theorem
status: drafted
drafted_by: writer@claude-opus-5-5
reviewed_by: []
---
## Complements on curves and del Pezzo surfaces

### Statement

On $\mathbb{P}^1$ a $\mathbb{Q}$-divisor $B = \sum_i b_i q_i$ with distinct points $q_i$ and $b_i \in [0, 1]$ is lc, and $K + B$ is determined up to linear equivalence by $\deg(K + B) = \deg B - 2$. So complements on $\mathbb{P}^1$ are a question about rounding.

**Lemma 12.3.11 (complements on the line).** Let $B = \sum_{i=1}^r b_i q_i$ on $\mathbb{P}^1$ with distinct points $q_i$ and $b_i \in [0, 1]$, and let $n \geq 1$. Then $K + B$ has an $n$-complement $K + B^+$ with $B^+ \geq B$ if and only if
$$\sum_{i=1}^r \lceil n b_i \rceil \leq 2n.$$

Lean: not yet in Lean.

**Theorem 12.3.12 (standard coefficients on the line).** Let $B$ be a divisor on $\mathbb{P}^1$ with standard coefficients and $\deg B \leq 2$. Then $K + B$ has an $n$-complement with $B^+ \geq B$ for some $n \in \{1, 2, 3, 4, 6\}$.

Lean: not yet in Lean.

**Corollary 12.3.13 (the uniform index on the line).** Let $N \geq 1$. Every divisor $B$ on $\mathbb{P}^1$ with standard coefficients and $\deg B \leq 2$ has an $N$-complement with $B^+ \geq B$ if and only if $12 \mid N$.

Lean: not yet in Lean.

**Theorem 12.3.14 ($1$-complements of del Pezzo surfaces).** Let $X$ be a del Pezzo surface (Definition P5.9.24). Then $|-K_X|$ contains a smooth curve $G$, and $K_X + G$ is a $1$-complement of $K_X$.

Lean: not yet in Lean.

### Proof in words

On the line a complement exists as soon as the rounded up coefficients have total degree at most $2n$, because the missing degree can be put on new points. For standard coefficients $1 - \frac1{m_i}$ the condition reads $\sum_i \lfloor n / m_i \rfloor \geq (r - 2) n$, and the bound $\deg B \leq 2$ leaves only the platonic triples $(2, 2, c)$, $(2, 3, 3)$, $(2, 3, 4)$, $(2, 3, 5)$, the triples $(2, 3, 6)$, $(2, 4, 4)$, $(3, 3, 3)$ of degree $2$, and the quadruple $(2, 2, 2, 2)$. Each has a complement of index dividing $4$ or $6$. On a del Pezzo surface of degree $d \geq 3$ a general anticanonical curve is a smooth hyperplane section. In degree $2$ the surface is a cubic surface blown up at one point, and the hyperplane sections through that point give a free linear system in $|-K|$. In degree $1$ the anticanonical pencil has one base point, and blowing it up makes the pencil free.

### Examples

**Example 12.3.15 (four half lines).** Let $L_1, \dots, L_4 \subseteq \mathbb{P}^2$ be lines with no three concurrent and $B = \frac12 (L_1 + L_2 + L_3 + L_4)$, so $K + B \equiv -H$. A $1$-complement must satisfy $B^+ \geq \lfloor 2 \cdot \frac12 \rfloor (L_1 + \dots + L_4) = L_1 + \dots + L_4$, which has degree $4 > 3$. So there is no $1$-complement. Since $\frac12$ is standard, a $2$-complement is a divisor $B^+ \geq B$ with $2B^+$ integral of degree $6$, and $B^+ = L_1 + L_2 + \frac12 (L_3 + L_4)$ works: it is snc with coefficients at most $1$, so $(\mathbb{P}^2, B^+)$ is lc by Corollary 4.2.13, and $2(K + B^+) \sim 0$.

**Example 12.3.16 (a cuspidal cubic).** Let $C \subseteq \mathbb{P}^2$ be a cuspidal cubic and $B = \frac23 C$. For $n = 1$ and $n = 2$, condition 3 of Definition 12.3.2 asks for a coefficient at least $\lfloor 2 \cdot \frac23 \rfloor = 1$, respectively $\frac12 \lfloor 3 \cdot \frac23 \rfloor = 1$, on $C$. So $B^+ \geq C$, and since $\deg B^+ = 3$, $B^+ = C$, which is not lc at the cusp by Theorem 12.2.6. So there is no $1$- or $2$-complement. For $n = 3$ let $G$ be a general line and $B^+ = \frac23 C + \frac13 G$. Then $3B^+ = 2C + G$ has degree $9$, so $3(K + B^+) \sim 0$. Near the cusp $G$ is absent and $\frac23 < \frac56 = \operatorname{lct}$ (Example 12.2.9), and elsewhere $B^+$ is snc with coefficients less than $1$. So $K + B^+$ is a $3$-complement, and it is klt.

**Example 12.3.17 (a pair of type $(2, 3, 5)$).** Let $B = \frac12 q_1 + \frac23 q_2 + \frac45 q_3$ on $\mathbb{P}^1$, with $\deg B = \frac{59}{30}$. By Lemma 12.3.11 and Lemma 12.3.3, $K + B$ has an $n$-complement if and only if $\lfloor \frac n2 \rfloor + \lfloor \frac n3 \rfloor + \lfloor \frac n5 \rfloor \geq n$. For $n = 1, \dots, 5$ the left side is $0, 1, 2, 3, 4$, and for $n = 6$ it is $3 + 2 + 1 = 6$. So the smallest $n$ is $6$, and the only $6$-complement is $B^+ = \frac12 q_1 + \frac23 q_2 + \frac56 q_3$, the pair of Example 12.3.9. The complement raises the coefficient $\frac45$ to $\frac56$.

### Proof

*Proof of Lemma 12.3.11.* If $K + B^+$ is such a complement, then $nB^+$ is integral and $nB^+ \geq nB$, so its coefficient at $q_i$ is at least $\lceil n b_i \rceil$. Since $n(K + B^+) \sim 0$ and $\deg K = -2$, $\deg nB^+ = 2n$, and the inequality follows. Conversely, put $c_i = \lceil n b_i \rceil \leq n$ and $s = 2n - \sum_i c_i \geq 0$, and write $s = an + t$ with $0 \leq t < n$. Choose distinct points $p_1, \dots, p_{a+1}$ outside $\{q_1, \dots, q_r\}$ and put
$$nB^+ = \sum_i c_i q_i + n (p_1 + \dots + p_a) + t \, p_{a+1}.$$
Then $B^+ \geq B$, the coefficients of $B^+$ lie in $[0, 1]$, so $(\mathbb{P}^1, B^+)$ is lc, and $\deg nB^+ = 2n$, so $n(K + B^+)$ has degree $0$ and is linearly equivalent to $0$. By Lemma 12.3.3, part 1, condition 3 of Definition 12.3.2 holds. $\square$

*Proof of Theorem 12.3.12.* Let $q_1, \dots, q_r$ be the points where $B$ has a positive coefficient, and write $b_i = 1 - \frac{1}{m_i}$ with $2 \leq m_i \leq \infty$, where $m_i = \infty$ means $b_i = 1$ and $\frac{1}{\infty} = 0$. Since $\lceil n - \frac{n}{m} \rceil = n - \lfloor \frac nm \rfloor$, the condition of Lemma 12.3.11 reads
$$\sum_{i=1}^r \Big\lfloor \frac{n}{m_i} \Big\rfloor \geq (r - 2) n. \tag{1}$$
Every $b_i \geq \frac12$, so $\frac r2 \leq \deg B \leq 2$ and $r \leq 4$.

If $r \leq 2$, then (1) holds for $n = 1$. If $r = 4$, then $\deg B \geq 2$ with equality only if every $m_i = 2$, and (1) holds for $n = 2$ since $4 \cdot 1 \geq 2 \cdot 2$.

Let $r = 3$, with $m_1 \leq m_2 \leq m_3$. The condition $\deg B \leq 2$ is $\frac1{m_1} + \frac1{m_2} + \frac1{m_3} \geq 1$. If $m_1 \geq 3$, this forces $(3, 3, 3)$. If $m_1 = 2$ and $m_2 = 2$, $m_3$ is arbitrary. If $m_1 = 2$ and $m_2 \geq 3$, then $\frac1{m_2} + \frac1{m_3} \geq \frac12$ forces $(2, 3, 3)$, $(2, 3, 4)$, $(2, 3, 5)$, $(2, 3, 6)$ or $(2, 4, 4)$. The left side of (1) for the following values of $n$ is

| type | $n$ | $\sum_i \lfloor n / m_i \rfloor$ |
| --- | --- | --- |
| $(2, 2, m_3)$ | $2$ | $1 + 1 + \lfloor 2 / m_3 \rfloor \geq 2$ |
| $(2, 3, 3)$ | $3$ | $1 + 1 + 1 = 3$ |
| $(3, 3, 3)$ | $3$ | $1 + 1 + 1 = 3$ |
| $(2, 3, 4)$ | $4$ | $2 + 1 + 1 = 4$ |
| $(2, 4, 4)$ | $4$ | $2 + 1 + 1 = 4$ |
| $(2, 3, 5)$ | $6$ | $3 + 2 + 1 = 6$ |
| $(2, 3, 6)$ | $6$ | $3 + 2 + 1 = 6$ |

and in every case it is at least $n = (r - 2)n$. So (1) holds, and Lemma 12.3.11 gives the complement. $\square$

*Proof of Corollary 12.3.13.* If $12 \mid N$, every $n \in \{1, 2, 3, 4, 6\}$ divides $N$. The $n$-complement of Theorem 12.3.12 satisfies $B^+ \geq B$, so by Lemma 12.3.3 it is an $N$-complement. Conversely, let $B_1 = \frac12 q_1 + \frac23 q_2 + \frac56 q_3$ and $B_2 = \frac12 q_1 + \frac34 q_2 + \frac34 q_3$. Both have degree $2$, so a complement $B^+ \geq B_j$ of degree $2$ equals $B_j$, and $N B_j$ must be integral. This gives $6 \mid N$ and $4 \mid N$, so $12 \mid N$. $\square$

*Proof of Theorem 12.3.14.* Once a smooth $G \in |-K_X|$ is found, $G$ is an snc divisor with coefficient $1$, so $(X, G)$ is lc by Corollary 4.2.13, and $K_X + G \sim 0$. Since $\lfloor 0 \rfloor = 0$, condition 3 of Definition 12.3.2 is $G \geq 0$. So $K_X + G$ is a $1$-complement. Let $d = K_X^2$, so $1 \leq d \leq 9$ by Theorem P5.9.27.

*Degree $d \geq 3$.* By Theorem P5.9.28, $|-K_X|$ embeds $X$ in $\mathbb{P}^d$ with $\mathcal{O}_X(1) = \mathcal{O}_X(-K_X)$. By Lemma P5.5.2 a general hyperplane section $G = X \cap H$ is smooth, and $G \in |-K_X|$.

*Degree $d = 2$.* By Theorem P5.9.27, $X = S_7$ is the blow-up of $\mathbb{P}^2$ at points $p_1, \dots, p_7$ in general position. The points $p_1, \dots, p_6$ are in general position, so $Y = S_6$ is a del Pezzo surface of degree $3$, and by Theorem P5.10.3 the system $|-K_Y|$ embeds $Y$ as a smooth cubic surface in $\mathbb{P}^3$. The point $p_7$ gives a point $x \in Y$, and $\pi \colon X = \operatorname{Bl}_x Y \to Y$ has exceptional curve $E$ and $-K_X = \pi^*(-K_Y) - E$. For a plane $H \ni x$, $\pi^*(H \cap Y) - E$ is an effective member of $|-K_X|$, and these members form a linear system $V \subseteq |-K_X|$. It has no base points. A point $y \in X \setminus E$ is avoided by a plane through $x$ and not through $\pi(y)$. A point $v \in E$ is a tangent direction of $Y$ at $x$; choose a plane $H \ni x$ that is not the tangent plane $T_x Y$ and with $H \cap T_x Y$ a line different from $v$. Then $H \cap Y$ is smooth at $x$ with tangent line $H \cap T_x Y$, so $\pi^*(H \cap Y) - E$ is its strict transform, which meets $E$ only at the point $H \cap T_x Y \neq v$. By Lemma P7.8.8, applied to $V$ with the empty snc divisor, a general member $G$ of $V$ is smooth.

*Degree $d = 1$.* By Proposition P5.10.18, $|-K_X|$ is a pencil of integral curves of arithmetic genus $1$, two distinct members meet only at $x_0$, transversally, and $x_0$ is the only base point. Every member $G$ is smooth at $x_0$: for another member $G'$, $1 = K_X^2 = G \cdot G' \geq \operatorname{mult}_{x_0} G \cdot \operatorname{mult}_{x_0} G'$. Let $\sigma \colon X' \to X$ be the blow-up of $x_0$ with exceptional curve $F$. The strict transforms $\sigma^* G - F$ of the members form a pencil $V$ on $X'$, and two of them have intersection number $(\sigma^* G - F) \cdot (\sigma^* G' - F) = 1 - 1 = 0$. Distinct strict transforms are distinct integral curves, so they are disjoint, and $V$ has no base points. By Lemma P7.8.8 a general member $\tilde G = \sigma^* G - F$ is smooth. Then $\sigma$ maps $\tilde G \setminus F$ isomorphically onto $G \setminus \{x_0\}$, so $G$ is smooth away from $x_0$, and it is smooth at $x_0$. $\square$

### Exercises

1. (A) Show that the values of $n$ in the table of the proof of Theorem 12.3.12 are the smallest possible for each type, and that the type $(2, 2, 2, 2)$ has an $n$-complement with $B^+ \geq B$ if and only if $n$ is even. Show that the type $(2, 3, 4)$ also has a $6$-complement.
2. (A) Let $X \subseteq \mathbb{P}^3$ be a smooth cubic surface and $H$ a plane with $H \cap X = L_1 + L_2 + L_3$ a union of three lines. Show that $K_X + L_1 + L_2 + L_3$ is a $1$-complement if the three lines are not concurrent, and that $(X, L_1 + L_2 + L_3)$ is not lc if they meet at one point (an Eckardt point).
3. (B) Let $L_1, \dots, L_k \subseteq \mathbb{P}^2$ be lines with no three concurrent and $B = \frac12 (L_1 + \dots + L_k)$. For $k = 3, 4, 5, 6$ show that the smallest $n$ such that $K + B$ has an $n$-complement is $1, 2, 2, 2$.
4. (B) Let $C \subseteq \mathbb{P}^2$ be a cuspidal cubic and $B = (1 - \frac1m) C$. Show that for $2 \leq m \leq 6$ the smallest $n$ such that $K + B$ has an $n$-complement is $n = m$, and that for $m \geq 7$ there is no complement. Use that a complement has the form $cC + D$ with $D$ not containing $C$, and that it is lc at the cusp only if $c \leq \frac56$.
5. (B) Let $X$ be a del Pezzo surface of degree $1$ and $G \in |-K_X|$. Using Proposition P5.10.18 and Theorem 12.2.6, show that $K_X + G$ is a $1$-complement if and only if $G$ is smooth or has a node, and that an integral curve of arithmetic genus $1$ with a singular point that is neither a node nor a cusp does not occur in $|-K_X|$.
6. (C) Let $X$ be a del Pezzo surface of degree $1$ over $\mathbb{C}$ and $X'$ the blow-up of the base point of $|-K_X|$. Show that the topological Euler numbers are $e(X) = 11$ and $e(X') = 12$. Assuming that $e(X')$ is the sum of the Euler numbers of the singular members of the pencil on $X'$, each $1$ for a nodal and $2$ for a cuspidal curve, show that $|-K_X|$ has a singular member. If $G$ is a cuspidal member, show that $K_X + \frac56 G + \frac16 G'$, with $G'$ another member, is a $6$-complement of $K_X + \frac56 G$, and that $K_X + \frac56 G$ has no $n$-complement for $n$ not divisible by $6$.

### Lean

None of the statements of this section is in Lean.

### Notes and history

Theorem 12.3.12 is the first case of Shokurov's boundedness of complements (Sho92, Sho00), and the indices $1, 2, 3, 4, 6$ are the same numbers as the orders of the automorphisms of an elliptic curve that fix a point. Prokhorov (Pro01) gives the surface case in detail, with the list of indices for non-exceptional surface pairs. Theorem 12.3.14 is classical: on a del Pezzo surface of degree $1$, a general anticanonical curve is a smooth elliptic curve.
