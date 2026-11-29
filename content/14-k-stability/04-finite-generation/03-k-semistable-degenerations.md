---
title: K-semistable degenerations and K-polystable limits
nodes: []
sources: [LWX21, BX19, LWX19, BHJ17, Fuj19, Li17, LXZ22, Xu25]
reads_with: []
requires: [14.1, 14.2, P3.13]
level: research
kind: theorem
status: drafted
drafted_by: writer@claude-opus-5-5
reviewed_by: []
---
## K-semistable degenerations and K-polystable limits

### Statement

A K-semistable pair can degenerate to other K-semistable pairs, and the moduli theory of Chapter 5 must identify a pair with its degenerations. This section states the two results that make this work. A special test configuration with Futaki invariant zero has a K-semistable central fibre, and every K-semistable pair has a unique K-polystable degeneration. The second result defines S-equivalence, the equivalence relation that the K-moduli space parametrizes. On the projective line every statement is checked by hand. Notation is that of Section 1, and test configurations and the Futaki invariant $\operatorname{Fut}$ are those of Chapter 1.

**Definition 14.4.24 (special test configurations).** Let $(X, \Delta)$ be a log Fano pair. A *special test configuration* of $(X, \Delta)$ is a test configuration $(\mathcal{X}, \Delta_{\mathcal{X}}) \to \mathbb{A}^1$, with $\mathcal{X}$ normal and $\Delta_{\mathcal{X}}$ the closure of $\Delta \times (\mathbb{A}^1 \setminus 0)$, such that $-(K_{\mathcal{X}} + \Delta_{\mathcal{X}})$ is $\mathbb{Q}$-Cartier and ample over $\mathbb{A}^1$ and the central fibre $(X_0, \Delta_0)$ is a log Fano pair; the polarization is a multiple of $-(K_{\mathcal{X}} + \Delta_{\mathcal{X}})$. It is a *product* test configuration if it is $\mathbb{G}_m$-equivariantly isomorphic to $(X, \Delta) \times \mathbb{A}^1$ with $\mathbb{G}_m$ acting on $X$ through a one-parameter subgroup of $\operatorname{Aut}(X, \Delta)$, and *trivial* if that subgroup is trivial. As $X_0$ is integral, $\operatorname{ord}_{X_0}$ is a valuation of $k(\mathcal{X}) = k(X)(t)$, and its restriction to $k(X)$ is a valuation $v_{\mathcal{X}}$ of $k(X)$.

**Theorem 14.4.25 (the Futaki invariant of a special test configuration; cited).** Let $\mathcal{X}$ be a special test configuration of $(X, \Delta)$.

1. The valuation $v_{\mathcal{X}}$ is trivial if $\mathcal{X}$ is trivial, and $v_{\mathcal{X}} = c \operatorname{ord}_E$ for a prime divisor $E$ over $X$ and $c \in \mathbb{Z}_{> 0}$ otherwise.
2. The filtration of $R$ defined by $\mathcal{X}$ is $\mathcal{F}_{v_{\mathcal{X}}}$ up to a shift of the index. So $\operatorname{gr}_{v_{\mathcal{X}}} R$ is finitely generated, $\mathcal{X}$ is the test configuration of Lemma 14.4.5 for $v_{\mathcal{X}}$, and $X_0 = \operatorname{Proj} \operatorname{gr}_{v_{\mathcal{X}}} R$.
3. $\operatorname{Fut}(\mathcal{X})$ is a positive multiple of $\beta(v_{\mathcal{X}}) = A_{X, \Delta}(v_{\mathcal{X}}) - S(v_{\mathcal{X}})$.

Conversely, a prime divisor $E$ over $X$ is *special* if $\operatorname{gr}_E R$ is finitely generated and $\operatorname{Proj} \operatorname{gr}_E R$ with the degeneration of $\Delta$ is a log Fano pair, and then the test configuration of Lemma 14.4.5 is special. This is BHJ17, Fuj19, Li17 and BX19, Section 2.

Lean: not yet in Lean.

**Definition 14.4.26 (S-equivalence).** Two K-semistable log Fano pairs $(X, \Delta)$ and $(X', \Delta')$ of the same dimension are *S-equivalent* if they have special test configurations with Futaki invariant zero whose central fibres are isomorphic pairs.

**Theorem 14.4.27 (K-semistable degenerations).** Let $(X, \Delta)$ be a K-semistable log Fano pair and $\mathcal{X}$ a special test configuration of it with central fibre $(X_0, \Delta_0)$. Then $\operatorname{Fut}(\mathcal{X}) \ge 0$, and $(X_0, \Delta_0)$ is K-semistable if and only if $\operatorname{Fut}(\mathcal{X}) = 0$. This is due to LWX21, and in this generality to BX19.

Lean: not yet in Lean.

**Theorem 14.4.28 (K-polystable degenerations; Li, Wang and Xu; Blum and Xu; cited).** Let $(X, \Delta)$ be a K-semistable log Fano pair.

1. There is a special test configuration of $(X, \Delta)$ with Futaki invariant zero whose central fibre is K-polystable.
2. The central fibre in (1) is unique up to isomorphism: if $(X_0, \Delta_0)$ and $(X'_0, \Delta'_0)$ are K-polystable central fibres of special test configurations of $(X, \Delta)$ with Futaki invariant zero, then $(X_0, \Delta_0) \cong (X'_0, \Delta'_0)$.
3. S-equivalence is an equivalence relation, and two K-semistable pairs are S-equivalent if and only if their K-polystable degenerations are isomorphic. Each S-equivalence class contains exactly one K-polystable pair up to isomorphism.

Existence is LWX19 for smoothable pairs and LWX21 in general, and uniqueness is BX19.

Lean: not yet in Lean.

**Proposition 14.4.29 (pairs on the projective line).** Let $\Delta = \sum_i c_i p_i$ on $\mathbb{P}^1$ with distinct points $p_i$, $c_i \in (0, 1)$ and $c = \sum_i c_i < 2$, and put $c_p = 0$ for the other points $p$. Choose coordinates with $0 = [0 : 1]$, $\infty = [1 : 0]$ and $z = x/y$.

1. $\beta(s \operatorname{ord}_p) = s(c/2 - c_p)$ for $s > 0$.
2. $(\mathbb{P}^1, \Delta)$ is K-semistable if and only if $c_p \le c/2$ for every point $p$, and K-stable if and only if $c_p < c/2$ for every point $p$.
3. The test configuration of Lemma 14.4.5 for $\operatorname{ord}_0$ is $\mathbb{P}^1 \times \mathbb{A}^1$ with the coordinate $z/t$ on the general fibre, and its central fibre is $(\mathbb{P}^1, c_0 \cdot 0 + (c - c_0) \cdot \infty)$. It is special if $c - c_0 < 1$, and product if and only if $\Delta$ is supported in $\{0, \infty\}$.
4. Let $\Delta \ne 0$. If $c_p = c/2$ for some $p$, then $(\mathbb{P}^1, \Delta)$ is K-polystable if and only if $\Delta = \frac{c}{2}(p + q)$ for a point $q$. Otherwise its K-polystable degeneration is $(\mathbb{P}^1, \frac{c}{2}(0 + \infty))$.

Lean: not yet in Lean.

### Proof in words

The Futaki invariant of a special test configuration is a value of $\beta$, by Theorem 14.4.25. If $(X, \Delta)$ is K-semistable and $\operatorname{Fut}(\mathcal{X}) = 0$, then $v_{\mathcal{X}}$ is a valuation with $\beta = 0$, so it computes $\delta = 1$. Theorem 14.4.11 then says that the central fibre is a log Fano pair with $\delta = 1$, that is, a K-semistable pair. Conversely, a K-semistable central fibre has a $\mathbb{G}_m$-action, and the two product test configurations of this action have opposite Futaki invariants, both nonnegative. Both are zero, and the Futaki invariant of $\mathcal{X}$ is one of them.

Theorem 14.4.28 is harder, and here it is only outlined. Existence is by induction. If $(X, \Delta)$ is not K-polystable, there is a nonproduct special test configuration with Futaki invariant zero, and its central fibre is K-semistable with a larger torus in its automorphism group. One repeats the step, equivariantly for the torus already found, and the dimension of a maximal torus bounds the number of steps. Equivariant K-stability, the result of LWX21 that $T$-equivariant special test configurations suffice to test K-polystability, makes the equivariant steps possible. Uniqueness is the theorem of Blum and Xu. Given two degenerations $\mathcal{X}$ and $\mathcal{X}'$ of $(X, \Delta)$ with Futaki invariant zero, they glue to a family over $\mathbb{A}^2 \setminus \{0\}$ with an action of $\mathbb{G}_m^2$. The filtrations of $R$ defined by $v_{\mathcal{X}}$ and $v_{\mathcal{X}'}$ give a ring graded by $\mathbb{Z}^2$, and its finite generation, which uses the fact that both valuations compute $\delta = 1$, extends the family over $\mathbb{A}^2$. The restriction of the extended family to one of the two axes through the origin is a special test configuration of $(X_0, \Delta_0)$ with Futaki invariant zero and central fibre a common degeneration of $(X_0, \Delta_0)$ and $(X'_0, \Delta'_0)$. When both are K-polystable, these test configurations are product ones, so $(X_0, \Delta_0) \cong (X'_0, \Delta'_0)$. This is the property that Chapter 5 calls S-completeness.

On the projective line, $\beta$ is a linear function of the coefficients, and the only nontrivial degenerations move all points but one to a second point. A pair with a point of weight exactly $c/2$ is K-semistable and degenerates to the pair with two points of weight $c/2$, and that pair is the unique K-polystable pair in its class.

### Examples

**Example 14.4.30 (a K-semistable pair that is not K-polystable).** Let $\Delta = \frac12 \cdot 0 + \frac14 \cdot 1 + \frac14 \cdot \infty$. Then $c = 1$, $c_0 = \frac12 = c/2$ and $c_1 = c_\infty = \frac14 < \frac12$, so $(\mathbb{P}^1, \Delta)$ is K-semistable and not K-stable by Proposition 14.4.29. In the coordinate $z/t$ the points $0$, $1$ and $\infty$ are $0$, $1/t$ and $\infty$, so the family of pairs is $(\mathbb{P}^1, \frac12 \cdot 0 + \frac14 \cdot \frac1t + \frac14 \cdot \infty)$, with central fibre $(\mathbb{P}^1, \frac12 \cdot 0 + \frac12 \cdot \infty)$. The Futaki invariant is a positive multiple of $\beta(\operatorname{ord}_0) = 0$. The group $\operatorname{PGL}_2$ acts simply transitively on ordered triples of distinct points, so all pairs $(\mathbb{P}^1, \frac12 p + \frac14 q + \frac14 r)$ with distinct $p, q, r$ are isomorphic to $(\mathbb{P}^1, \Delta)$, and the S-equivalence class of $(\mathbb{P}^1, \Delta)$ consists of two isomorphism classes: $(\mathbb{P}^1, \Delta)$ and $(\mathbb{P}^1, \frac12 (0 + \infty))$.

**Example 14.4.31 (a degeneration to an unstable pair).** Let $\Delta = \frac13 (0 + 1 + \infty)$. Then $c = 1$ and $c_p \le \frac13 < \frac12$ for every $p$, so $(\mathbb{P}^1, \Delta)$ is K-stable. The test configuration of $\operatorname{ord}_0$ has central fibre $(\mathbb{P}^1, \frac13 \cdot 0 + \frac23 \cdot \infty)$, which is special since $\frac23 < 1$, and K-unstable since $\frac23 > \frac12$. Its Futaki invariant is a positive multiple of $\beta(\operatorname{ord}_0) = \frac12 - \frac13 = \frac16 > 0$, as Theorem 14.4.27 requires.

**Example 14.4.32 (the Futaki invariant of the teardrop).** Let $\Delta = a \cdot 0$ with $0 < a < 1$, and let $\mathbb{G}_m$ act by $z \mapsto \lambda z$. By Proposition 14.4.29 (3), the test configuration of $\operatorname{ord}_0$ is the product test configuration of this action, and the test configuration of $\operatorname{ord}_\infty$ is the product test configuration of the inverse action. Their Futaki invariants are positive multiples of $\beta(\operatorname{ord}_0) = \frac a2 - a = -\frac a2$ and $\beta(\operatorname{ord}_\infty) = \frac a2$. They have opposite signs, as the Futaki invariants of a one-parameter subgroup and its inverse must, and the first is negative. So the classical Futaki obstruction already shows that the teardrop is K-unstable, and the optimal destabilization of Section 2 is the first of these product test configurations.

### Proof

*Proof of Theorem 14.4.27.* By Theorem 14.4.25, $\operatorname{Fut}(\mathcal{X})$ is a positive multiple of $\beta(v_{\mathcal{X}})$. As $(X, \Delta)$ is K-semistable, $\delta(X, \Delta) \ge 1$ by the valuative criterion of Chapter 2, so $\beta \ge 0$ on divisorial valuations and $\operatorname{Fut}(\mathcal{X}) \ge 0$.

Suppose $\operatorname{Fut}(\mathcal{X}) = 0$. If $\mathcal{X}$ is trivial, then $(X_0, \Delta_0) \cong (X, \Delta)$. Otherwise $v_{\mathcal{X}} = c \operatorname{ord}_E$ with $\beta(E) = 0$, so $A(E)/S(E) = 1 \le \delta(X, \Delta) \le A(E)/S(E)$. Thus $\delta(X, \Delta) = 1$ and $E$ computes it. By Theorem 14.4.11, $\operatorname{Proj} \operatorname{gr}_E R$ with the degeneration of $\Delta$ is a log Fano pair with $\delta = 1$. By Theorem 14.4.25 (2), this pair is $(X_0, \Delta_0)$, since $\operatorname{gr}_{cv} R$ and $\operatorname{gr}_v R$ differ by a rescaling of the grading. So $\delta(X_0, \Delta_0) = 1$, and $(X_0, \Delta_0)$ is K-semistable.

Conversely, suppose $(X_0, \Delta_0)$ is K-semistable. The $\mathbb{G}_m$-action of $\mathcal{X}$ on $X_0$ preserves $\Delta_0$ and defines a one-parameter subgroup $\rho$ of $\operatorname{Aut}(X_0, \Delta_0)$. The Futaki invariant of a test configuration depends only on its central fibre with its $\mathbb{G}_m$-action and polarization, so $\operatorname{Fut}(\mathcal{X})$ equals the Futaki invariant $\operatorname{Fut}(\rho)$ of the product test configuration of $(X_0, \Delta_0)$ defined by $\rho$. The Futaki invariant of product test configurations is a character of the group of one-parameter subgroups of a torus (Chapter 1), so $\operatorname{Fut}(\rho^{-1}) = -\operatorname{Fut}(\rho)$. Both are nonnegative, as $(X_0, \Delta_0)$ is K-semistable, so $\operatorname{Fut}(\mathcal{X}) = \operatorname{Fut}(\rho) = 0$. $\square$

*Proof of Theorem 14.4.28 (outline).* This is the argument of the proof in words; the details are in LWX19, LWX21, BX19 and Xu25. $\square$

*Proof of Proposition 14.4.29.* (1) By the proof of Proposition 14.4.21, $A(s \operatorname{ord}_p) = s(1 - c_p)$ and $\mathrm{DH}_{\operatorname{ord}_p}$ is uniform on $[0, d]$ with $d = 2 - c$, so $S(s \operatorname{ord}_p) = sd/2$ and $\beta(s \operatorname{ord}_p) = s(1 - c_p - 1 + c/2) = s(c/2 - c_p)$.

(2) Every birational model of $\mathbb{P}^1$ is $\mathbb{P}^1$, so the prime divisors over $\mathbb{P}^1$ are the closed points, with valuations $\operatorname{ord}_p$. The valuative criterion of Chapter 2 says that $(\mathbb{P}^1, \Delta)$ is K-semistable if and only if $\beta(\operatorname{ord}_p) \ge 0$ for all $p$, and K-stable if and only if $\beta(\operatorname{ord}_p) > 0$ for all $p$. By (1) these are the stated conditions.

(3) Let $N = r d$ with $r$ such that $r\Delta$ is integral, so that $R_m = k[x, y]_{mN}$, and $\operatorname{ord}_0(x^i y^j) = i$. So $\mathcal{F}^{\lambda}_{\operatorname{ord}_0} R_m = x^{\lambda} k[x, y]_{mN - \lambda}$ for $0 \le \lambda \le mN$, and the Rees algebra of Lemma 14.4.5 is
$$\mathcal{R} = \bigoplus_{m, \lambda} x^{\lambda} k[x, y]_{mN - \lambda} \, t^{-\lambda} = \bigoplus_m k[t][x', y]_{mN}, \qquad x' = x t^{-1}.$$
So $\mathcal{X} = \mathbb{P}^1_{[x' : y]} \times \mathbb{A}^1$, and on the fibre over $t \ne 0$ the coordinate $x'/y$ is $z/t$. A point $p_i = [a_i : 1]$ with $a_i \ne 0$ has coordinate $a_i / t$, which tends to $\infty$ as $t \to 0$; the points $0$ and $\infty$ stay fixed. So $\Delta_{\mathcal{X}}$ is the closure of the family and its central fibre is $\Delta_0 = c_0 \cdot 0 + (c - c_0) \cdot \infty$. The total space is smooth, $-(K_{\mathcal{X}} + \Delta_{\mathcal{X}})$ has degree $2 - c > 0$ on each fibre, and $(\mathbb{P}^1, \Delta_0)$ is klt if and only if $c - c_0 < 1$ (the coefficient $c_0 < 1$ by hypothesis). This proves the special case. If $\Delta$ is supported in $\{0, \infty\}$, the family is constant, and $\mathcal{X}$ is the product test configuration of $z \mapsto \lambda z$, which preserves $\Delta$. If some $a_i \ne 0, \infty$, the general fibre has a boundary point outside $\{0, \infty\}$ and the central fibre does not, so $\mathcal{X}$ is not a product.

(4) Suppose $c_p = c/2$, and choose coordinates with $p = 0$. Then $c - c_0 = c/2 < 1$, so the test configuration of (3) is special, and its Futaki invariant is a positive multiple of $\beta(\operatorname{ord}_0) = 0$. As $\Delta \ne 0$, the support of $\Delta$ has a point other than $0$, and after a change of coordinates fixing $0$ this point is $\infty$. If $\Delta$ is not of the form $\frac c2 (0 + q)$, then the support of $\Delta$ is not in $\{0, \infty\}$, so by (3) the test configuration is not a product, and $(\mathbb{P}^1, \Delta)$ is not K-polystable. Its central fibre $(\mathbb{P}^1, \frac c2 (0 + \infty))$ is K-semistable by (2).

Now let $\Delta = \frac c2 (0 + \infty)$, which is K-semistable by (2), and let $\mathcal{X}$ be a nontrivial special test configuration with $\operatorname{Fut}(\mathcal{X}) = 0$. By Theorem 14.4.25, $v_{\mathcal{X}} = s \operatorname{ord}_q$ for a point $q$ and $\beta(\operatorname{ord}_q) = 0$, so $c_q = c/2$ by (1) and $q \in \{0, \infty\}$. By Theorem 14.4.25 (2), $\mathcal{X}$ is the test configuration of Lemma 14.4.5 for $s \operatorname{ord}_q$, which is that of $\operatorname{ord}_q$ with the grading multiplied by $s$, the base change by $t \mapsto t^s$. By (3) and the symmetry $z \mapsto 1/z$ it is a product test configuration. So $(\mathbb{P}^1, \frac c2 (0 + \infty))$ is K-polystable. In the first case, it is the K-polystable degeneration of $(\mathbb{P}^1, \Delta)$, which is unique by Theorem 14.4.28. $\square$

### Exercises

1. (A) Check the claim of Example 14.4.30 that the S-equivalence class of $(\mathbb{P}^1, \frac12 \cdot 0 + \frac14 \cdot 1 + \frac14 \cdot \infty)$ has exactly two isomorphism classes.
2. (A) Let $\Delta = \frac35 \cdot 0 + \frac25 \cdot 1 + \frac15 \cdot \infty$. Decide whether $(\mathbb{P}^1, \Delta)$ is K-stable, K-polystable or K-semistable, and find the central fibre of the test configuration of $\operatorname{ord}_p$ for each point $p$ of the support.
3. (B) Let $\Delta = b \cdot 0 + \sum_i c_i q_i$ with $q_i \ne 0$, $c_i \le b$ and $\sum_i c_i = b < 1$. Show that $(\mathbb{P}^1, \Delta)$ is K-semistable, find its K-polystable degeneration, and show that it is K-polystable if and only if there is one point $q_i$.
4. (B) Let $\Delta = \frac13 (0 + 1 + \infty)$. Show that $\operatorname{Aut}(\mathbb{P}^1, \Delta)$ is the symmetric group $S_3$, and find the special test configurations of $(\mathbb{P}^1, \Delta)$ with Futaki invariant zero.
5. (B) Let $X = \mathbb{P}^1 \times \mathbb{P}^1$ and $F$ a fibre of the first projection. Show that $\operatorname{vol}(-K_X - tF) = 4(2 - t)$ on $[0, 2]$, that $\beta(F) = 0$, and that the test configuration of Lemma 14.4.5 for $\operatorname{ord}_F$ is a product test configuration.
6. (C) Show, with Theorem 14.4.28 (2), that S-equivalence is transitive. Show also that two K-stable pairs are S-equivalent if and only if they are isomorphic.

### Lean

The statements of this section are not in Lean, and the map of the project has no node for K-semistable degenerations.

### Notes and history

The lemma that a special test configuration of a K-semistable Fano variety with Futaki invariant zero has a K-semistable central fibre is due to Li, Wang and Xu (LWX21), who proved it with analytic input; the algebraic proof through valuations is in BX19 and LXZ22. The existence of K-polystable degenerations is due to Li, Wang and Xu for smoothable Fano varieties (LWX19), with analytic methods, and in general it follows from equivariant K-stability (LWX21). The uniqueness of the K-polystable degeneration is the theorem of Blum and Xu (BX19), and their argument was the model for the S-completeness of the K-moduli stack in Chapter 5. The identification of the Futaki invariant of a special test configuration with $\beta$ of its valuation is due to Fujita (Fuj19) and Li (Li17), and the dictionary between filtrations and test configurations to Boucksom, Hisamoto and Jonsson (BHJ17). Xu25 treats the material of this section.
