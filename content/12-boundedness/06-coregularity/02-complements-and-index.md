---
title: Complements and their index
nodes: []
sources: [FFMP22, Mor24, Bir19, Sho92]
reads_with: []
requires: [4.2, 4.5, 8.3]
level: advanced
kind: theorem
status: drafted
drafted_by: writer@claude-opus-5-5
reviewed_by: []
---
## Complements and their index

### Statement

Work over an algebraically closed field $k$ of characteristic $0$, with the definitions of Section 1. The *standard coefficients* are the numbers $1 - \frac1m$ with $m \ge 1$ an integer, together with $1$, as in Theorem 8.3.12.

**Definition 12.6.13 (index).** Let $(X, B)$ be a log Calabi-Yau pair with $B$ a $\mathbb{Q}$-divisor and $K_X + B \sim_{\mathbb{Q}} 0$. Its *index* is the least integer $N \ge 1$ with $N(K_X + B) \sim 0$.

If $r$ is the index and $N(K_X + B) \sim 0$, write $N = qr + s$ with $0 \le s < r$. Then $s(K_X + B) \sim 0$, so $s = 0$ and $r$ divides $N$. So a complement $B$ of $X$ is an $N$-complement in the sense of Definition 8.3.11 exactly when its index divides $N$.

**Proposition 12.6.14 (log Calabi-Yau curves with standard coefficients).** Let $(C, B)$ be a log Calabi-Yau pair of dimension $1$ with standard coefficients. Then, up to order, the nonzero coefficients of $B$ and the index of $(C, B)$ are given by the following list.

1. Coregularity $0$, so $C \cong \mathbb{P}^1$: $(1, 1)$ with index $1$, or $(1, \frac12, \frac12)$ with index $2$.
2. Coregularity $1$ with $C \cong \mathbb{P}^1$: $(\frac12, \frac12, \frac12, \frac12)$ with index $2$, $(\frac23, \frac23, \frac23)$ with index $3$, $(\frac12, \frac34, \frac34)$ with index $4$, or $(\frac12, \frac23, \frac56)$ with index $6$.
3. Coregularity $1$ with $C$ an elliptic curve: $B = 0$, with index $1$.

In particular the index is $1$ or $2$ in coregularity $0$, and it lies in $\{1, 2, 3, 4, 6\}$ in coregularity $1$.

Lean: not yet in Lean.

**Proposition 12.6.15 (product pairs on $\mathbb{P}^1 \times \mathbb{P}^1$).** Let $(\mathbb{P}^1, B_1)$ and $(\mathbb{P}^1, B_2)$ be log Calabi-Yau pairs with $\mathbb{Q}$-divisors $B_i$, let $X = \mathbb{P}^1 \times \mathbb{P}^1$ with projections $\operatorname{pr}_1, \operatorname{pr}_2$, and $B = \operatorname{pr}_1^* B_1 + \operatorname{pr}_2^* B_2$. Then $(X, B)$ is a log Calabi-Yau pair,
$$\operatorname{coreg}(X, B) = \operatorname{coreg}(\mathbb{P}^1, B_1) + \operatorname{coreg}(\mathbb{P}^1, B_2),$$
and the index of $(X, B)$ is the least common multiple of the indices of $(\mathbb{P}^1, B_1)$ and $(\mathbb{P}^1, B_2)$.

Lean: not yet in Lean.

**Theorem 12.6.16 (coregularity 0; Figueroa, Filipazzi, Moraga and Peng; cited).** Let $X$ be a variety of Fano type with $\operatorname{coreg}(X) = 0$. Then $X$ has a $1$-complement or a $2$-complement of coregularity $0$ (FFMP22).

Lean: not yet in Lean.

**Theorem 12.6.17 (coregularity 1; Figueroa, Filipazzi, Moraga and Peng; cited).** Let $X$ be a variety of Fano type with $\operatorname{coreg}(X) = 1$. Then $X$ has an $N$-complement for some $N \in \{1, 2, 3, 4, 6\}$ (FFMP22).

Lean: not yet in Lean.

**Conjecture 12.6.18 (complements bounded by the coregularity; Moraga).** For every integer $c \ge 0$ there is an integer $N(c)$ such that every variety $X$ of Fano type with $\operatorname{coreg}(X) = c$, of any dimension, has an $N$-complement for some $N \le N(c)$ (Mor24, FFMP22).

**Corollary 12.6.19 (toric varieties).** Every projective toric variety $X$ has a $1$-complement of coregularity $0$, the toric boundary.

Lean: not yet in Lean.

### Proof in words

On a curve a log Calabi-Yau pair is a finite list of coefficients with sum $2$, or an elliptic curve. With standard coefficients this is the Diophantine equation $\sum_i (1 - \frac{1}{m_i}) = 2$, whose solutions are the platonic and Euclidean triples, and the index of a divisor of degree $0$ on $\mathbb{P}^1$ is the least common denominator of its coefficients.

Products of curves give pairs on $\mathbb{P}^1 \times \mathbb{P}^1$ whose boundary is a grid of fibres. The grid is snc, the strata are fibres and their intersection points, and a divisor on $\mathbb{P}^1 \times \mathbb{P}^1$ is linearly equivalent to $0$ when its intersection numbers with the two rulings vanish. So the coregularities add and the index is a least common multiple.

The theorems of Figueroa, Filipazzi, Moraga and Peng say that the list of Proposition 12.6.14 controls every dimension. In their proof, a complement of small coregularity is lifted from a stratum of small dimension, by adjunction to the stratum and by the canonical bundle formula of Chapter 1 (The canonical bundle formula). The index on the stratum is controlled by the low dimensional classification, and the lifting does not change it. Birkar's theorem on the boundedness of complements, stated in Chapter 3 (Complements), gives a bound that depends on the dimension (Bir19), and Conjecture 12.6.18 asks to replace the dimension by the coregularity.

### Examples

**Example 12.6.20 (the indices on $\mathbb{P}^1 \times \mathbb{P}^1$).** Let $p, q, r, s \in \mathbb{P}^1$ be distinct points. Apply Proposition 12.6.15.

1. $B_1 = \frac12 p + \frac23 q + \frac56 r$ and $B_2 = p + q$ give a pair of coregularity $1 + 0 = 1$ and index $\operatorname{lcm}(6, 1) = 6$. Its dual complex is two points, the fibres $\operatorname{pr}_2^{-1}(p)$ and $\operatorname{pr}_2^{-1}(q)$, which are disjoint.
2. $B_1 = p + \frac12 q + \frac12 r$ and $B_2 = p + q$ give a pair of coregularity $0$ and index $2$. Its dual complex has three vertices, $\operatorname{pr}_1^{-1}(p)$, $\operatorname{pr}_2^{-1}(p)$ and $\operatorname{pr}_2^{-1}(q)$, and two edges from the first to the other two. It is a segment, which is contractible.
3. $B_1 = B_2 = \frac12 (p + q + r + s)$ give a klt pair of coregularity $2$ and index $2$.
4. $B_1 = B_2 = p + q$ give the toric boundary, of index $1$, whose dual complex is a cycle of four vertices.

So all the indices of Proposition 12.6.14 appear in coregularity $0$ and $1$ on one surface. The variety $\mathbb{P}^1 \times \mathbb{P}^1$ is toric, so its absolute coregularity is $0$, and it has a $1$-complement by Corollary 12.6.19. The bounds of Theorems 12.6.16 and 12.6.17 concern the best complement of $X$, not every complement.

**Example 12.6.21 (the cones).** Let $X_n = \mathbb{P}(1,1,n)$ with $n \ge 2$. By Corollary 12.6.19 the toric boundary $\{ x = 0 \} + \{ y = 0 \} + \{ z = 0 \}$ is a $1$-complement of coregularity $0$ for every $n$. The surfaces $X_n$ are $\frac2n$-lc and form an unbounded family by Corollary 12.4.14. So the index of the best complement does not see the singularities: it stays $1$ as $\epsilon = \frac2n$ tends to $0$. In contrast, the lc threshold of the anticanonical system tends to $0$, by Proposition 12.6.27 below.

**Example 12.6.22 (adjunction to a stratum).** Let $L_1, \dots, L_5 \subset \mathbb{P}^2$ be lines with no three through a point, and $B = L_5 + \frac12 (L_1 + L_2 + L_3 + L_4)$. Then $\deg B = 3$, the support is snc, the coefficients are at most $1$, and $\lfloor B \rfloor = L_5$. So $(\mathbb{P}^2, B)$ is log Calabi-Yau, dlt, of coregularity $1$, and its index is $2$, since $2B$ is integral and $2(K_{\mathbb{P}^2} + B)$ has degree $0$. By Proposition 4.5.4, part 3, the different of $B - L_5$ on $L_5$ is $\frac12 (q_1 + q_2 + q_3 + q_4)$ with $q_i = L_i \cap L_5$, and adjunction gives $(K_{\mathbb{P}^2} + B)|_{L_5} = K_{L_5} + \frac12 (q_1 + q_2 + q_3 + q_4)$. So the stratum $L_5$ carries the log Calabi-Yau curve of type $(\frac12, \frac12, \frac12, \frac12)$ of Proposition 12.6.14, of coregularity $1$ and index $2$, the same as the surface pair.

### Proof

*Proposition 12.6.14.* By Lemma 12.6.9, either $C$ is elliptic and $B = 0$, which is case 3, or $C \cong \mathbb{P}^1$ and $\deg B = 2$. On an elliptic curve $K_C \sim 0$, so the index is $1$.

Let $C \cong \mathbb{P}^1$. A divisor of degree $0$ on $\mathbb{P}^1$ is principal. So $N(K_C + B) \sim 0$ if and only if $N B$ is integral, and the index is the least common denominator of the coefficients of $B$.

Suppose first that some coefficient is $1$, the case of coregularity $0$ by Lemma 12.6.9. The other nonzero coefficients have sum $1$. If one of them is $1$, it is the only one, and $B = p + q$, of index $1$. Otherwise each of them is $1 - \frac{1}{m_i}$ with $m_i \ge 2$, so each is at least $\frac12$ and less than $1$. So there are exactly two of them. So there are two terms with $\frac{1}{m_1} + \frac{1}{m_2} = 1$, which forces $m_1 = m_2 = 2$, and $B = p + \frac12 q + \frac12 r$, of index $2$.

Suppose now that no coefficient is $1$, the case of coregularity $1$. Let the nonzero coefficients be $1 - \frac{1}{m_i}$ for $i = 1, \dots, s$ with $2 \le m_1 \le \dots \le m_s$. The condition $\deg B = 2$ is $\sum_i \frac{1}{m_i} = s - 2$. Each $\frac{1}{m_i} \le \frac12$, so $s - 2 \le \frac{s}{2}$ and $s \le 4$. Also $s - 2 > 0$, so $s \ge 3$. If $s = 4$, then $\sum_i \frac{1}{m_i} = 2$ with four terms at most $\frac12$, so all $m_i = 2$. If $s = 3$, then $\frac{1}{m_1} + \frac{1}{m_2} + \frac{1}{m_3} = 1$. Then $\frac{3}{m_1} \ge 1$, so $m_1 \in \{2, 3\}$. If $m_1 = 3$, all terms are at most $\frac13$, so all equal $\frac13$, giving $(3, 3, 3)$. If $m_1 = 2$, then $\frac{1}{m_2} + \frac{1}{m_3} = \frac12$ with $m_2 \le m_3$, so $\frac{2}{m_2} \ge \frac12$ and $m_2 \in \{3, 4\}$ (since $m_2 = 2$ would leave $\frac{1}{m_3} = 0$). This gives $(2, 3, 6)$ and $(2, 4, 4)$. The coefficients are $1 - \frac{1}{m_i}$, which gives the list of case 2, and the least common denominators are $2$, $3$, $4$ and $6$. $\square$

*Proposition 12.6.15.* Write $F_a = \operatorname{pr}_1^{-1}(a)$ and $G_b = \operatorname{pr}_2^{-1}(b)$. Two distinct fibres of the same projection are disjoint, and $F_a$ and $G_b$ meet transversally at the one point $(a, b)$. So $\operatorname{Supp} B$ is snc. Its coefficients are the coefficients of $B_1$ and $B_2$, which are at most $1$ since the $(\mathbb{P}^1, B_i)$ are lc. So $(X, B)$ is lc by Corollary 4.2.13, and dlt because it is snc. Since $K_X = \operatorname{pr}_1^* K_{\mathbb{P}^1} + \operatorname{pr}_2^* K_{\mathbb{P}^1}$, $K_X + B = \operatorname{pr}_1^*(K_{\mathbb{P}^1} + B_1) + \operatorname{pr}_2^*(K_{\mathbb{P}^1} + B_2) \sim_{\mathbb{Q}} 0$. So $(X, B)$ is a log Calabi-Yau pair, and the identity is a dlt modification.

The components of $\lfloor B \rfloor$ are the $F_a$ with $a \in \lfloor B_1 \rfloor$ and the $G_b$ with $b \in \lfloor B_2 \rfloor$. So the strata are these curves and the points $(a, b)$ with $a \in \lfloor B_1 \rfloor$ and $b \in \lfloor B_2 \rfloor$. By Lemma 12.6.9, $\operatorname{coreg}(\mathbb{P}^1, B_i)$ is $0$ if $\lfloor B_i \rfloor \ne 0$ and $1$ otherwise. If both $\lfloor B_i \rfloor$ are nonzero, there is a stratum of dimension $0$ and the coregularity is $0$. If exactly one is nonzero, the strata are curves and the coregularity is $1$. If both are zero, there is no stratum and the coregularity is $2$. In each case it is the sum of the two coregularities.

The Picard group of $X$ is $\mathbb{Z} F \oplus \mathbb{Z} G$, with $F \cdot G = 1$ and $F^2 = G^2 = 0$, so an integral divisor $D$ with $D \cdot F = D \cdot G = 0$ is linearly equivalent to $0$. Since $N(K_X + B)$ is numerically trivial, $N(K_X + B) \sim 0$ if and only if $N(K_X + B)$ is integral, that is, $N B_1$ and $N B_2$ are integral. By the proof of Proposition 12.6.14 this means that $N$ is a multiple of both indices. So the index of $(X, B)$ is their least common multiple. $\square$

*Corollary 12.6.19.* Let $B$ be the toric boundary. By Proposition 12.6.8, $K_X + B \sim 0$, $(X, B)$ is lc and $\operatorname{coreg}(X, B) = 0$. Conditions 1 and 2 of Definition 8.3.11 hold with $n = 1$ and $B^+ = B$, and condition 3 is empty for the pair $(X, 0)$. $\square$

### Exercises

1. (A) Let $B = \frac12 p + \frac34 q + \frac34 r$ on $\mathbb{P}^1$. Check that $(\mathbb{P}^1, B)$ is log Calabi-Yau, that $4(K_{\mathbb{P}^1} + B) \sim 0$ and that $2(K_{\mathbb{P}^1} + B)$ is not integral.
2. (A) Let $L_1, \dots, L_4 \subset \mathbb{P}^2$ be lines with no three through a point and $B = L_1 + L_2 + \frac12 (L_3 + L_4)$. Show that $(\mathbb{P}^2, B)$ is log Calabi-Yau of coregularity $0$ and index $2$, and that its dual complex is one edge.
3. (B) Let $p_1, \dots, p_{10} \in \mathbb{P}^1$ be distinct and $B = \frac15 (p_1 + \dots + p_{10})$. Show that $(\mathbb{P}^1, B)$ is log Calabi-Yau of coregularity $1$ and index $5$. Explain why this does not contradict Proposition 12.6.14.
4. (B) In Example 12.6.22, compute the different on $L_5$ directly from Proposition 4.5.4, part 3, and check the adjunction formula $(K_{\mathbb{P}^2} + B)|_{L_5} = K_{L_5} + \operatorname{Diff}_{L_5}(B - L_5)$ by comparing degrees.
5. (B) Find a complement of $\mathbb{P}^1 \times \mathbb{P}^1$ of coregularity $1$ and index $3$, and a complement of coregularity $0$ and index $2$ whose dual complex is one edge.
6. (C) For each $N \in \{2, 3, 4, 6\}$, find a line $S \subset \mathbb{P}^2$ and a divisor $B'$ with standard coefficients supported on lines such that $(\mathbb{P}^2, S + B')$ is log Calabi-Yau of coregularity $1$, its index is $N$, and the different of $B'$ on $S$ gives the curve of index $N$ in Proposition 12.6.14.

### Lean

None of the statements of this section is in Lean. Proposition 12.6.14 is a finite Diophantine computation with rational numbers, and it is a reasonable first target.

### Notes and history

Shokurov introduced complements to construct flips in dimension $3$ (Sho92), and the indices $1, 2, 3, 4, 6$ of Theorem 8.3.12 come from his and Prokhorov's work on surfaces. Birkar proved the boundedness of complements for Fano type varieties in every dimension (Bir19). Figueroa, Filipazzi, Moraga and Peng proved Theorems 12.6.16 and 12.6.17, and they also bound the index of log Calabi-Yau pairs of coregularity $0$ (FFMP22). Moraga formulated the program of controlling the constants of birational geometry by the coregularity instead of the dimension (Mor24). For klt pairs, Conjecture 17.4.2 asks for a bound on the index in terms of the dimension, and the coregularity is an invariant that measures how far a pair is from the klt case.
