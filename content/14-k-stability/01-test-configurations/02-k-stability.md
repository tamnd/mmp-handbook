---
title: K-stability, special test configurations and the Ding invariant
nodes: []
sources: [Tia97, Don02, LX14, Ber16, BHJ17, Fuj19, Xu25, KM98]
reads_with: [LX14:4, Ber16:3, Xu25:2]
requires: [4.1, 4.2, 4.5, 4.6]
level: research
kind: theorem
status: drafted
drafted_by: writer@claude-opus-5-5
reviewed_by: []
---
## K-stability, special test configurations and the Ding invariant

### Statement

Throughout, $X$ is a Fano variety of dimension $n$ and volume $V$ (Definition 14.1.1), and all test configurations are test configurations of $(X, -K_X)$ in the sense of Definition 14.1.2. Two test configurations are *equivalent* if they become isomorphic, compatibly with the data of Definition 14.1.2, after a twist $\mathcal{L} \mapsto \mathcal{L} + c\mathcal{X}_0$ of Lemma 14.1.7. A test configuration is *trivial* if it is equivalent to the trivial test configuration $X \times \mathbb{A}^1$ of Definition 14.1.2.

**Definition 14.1.11 (K-semistable, K-stable and K-polystable).** The Fano variety $X$ is

1. *K-semistable* if $\operatorname{Fut}(\mathcal{X}, \mathcal{L}) \geq 0$ for every normal test configuration $(\mathcal{X}, \mathcal{L})$;
2. *K-stable* if it is K-semistable and $\operatorname{Fut}(\mathcal{X}, \mathcal{L}) > 0$ for every normal test configuration that is not trivial;
3. *K-polystable* if it is K-semistable and every normal test configuration with $\operatorname{Fut}(\mathcal{X}, \mathcal{L}) = 0$ is equivalent to a product test configuration $\mathcal{X}_\sigma$ for a one-parameter subgroup $\sigma$ of $\operatorname{Aut}(X)$;
4. *K-unstable* if it is not K-semistable.

The invariant $\operatorname{Fut}$ is the one of Theorem 14.1.6, equal to $2\operatorname{DF}$. A K-stable Fano variety is K-polystable, since a trivial test configuration is the product test configuration of the trivial subgroup. Normality is part of the definition. Li and Xu showed that the normalization of a test configuration does not increase $\operatorname{DF}$, and that it can decrease it strictly (LX14, Section 3), so for K-stability the restriction to normal test configurations is needed, and for K-semistability it changes nothing.

**Definition 14.1.12 (special test configuration).** A normal test configuration $(\mathcal{X}, \mathcal{L})$ is *special* if its central fibre $\mathcal{X}_0$ is a normal variety with klt singularities and $\bar{\mathcal{L}} \sim_{\mathbb{Q}} -K_{\bar{\mathcal{X}}/\mathbb{P}^1} + c \bar{\mathcal{X}}_0$ for some $c \in \mathbb{Q}$. Then $\mathcal{X}_0$ is a Fano variety, since $-K_{\mathcal{X}_0} = -K_{\mathcal{X}/\mathbb{A}^1}|_{\mathcal{X}_0} \sim_{\mathbb{Q}} \mathcal{L}_0$ is ample.

**Lemma 14.1.13 (the Futaki invariant of a special test configuration).** Let $(\mathcal{X}, \mathcal{L})$ be a normal test configuration with $\bar{\mathcal{L}} \sim_{\mathbb{Q}} -K_{\bar{\mathcal{X}}/\mathbb{P}^1} + c\bar{\mathcal{X}}_0$ for some $c \in \mathbb{Q}$. Then $K_{\bar{\mathcal{X}}/\mathbb{P}^1}$ is $\mathbb{Q}$-Cartier and
$$\operatorname{Fut}(\mathcal{X}, \mathcal{L}) = -\frac{(-K_{\bar{\mathcal{X}}/\mathbb{P}^1})^{n+1}}{(n+1) V}.$$
This holds in particular for special test configurations.

Lean: not yet in Lean.

**Theorem 14.1.14 (special test configurations suffice; Li, Xu).** Let $(\mathcal{X}, \mathcal{L})$ be a normal test configuration of $X$. There are an integer $d \geq 1$ and a special test configuration $(\mathcal{X}^s, \mathcal{L}^s)$ with $\operatorname{Fut}(\mathcal{X}^s, \mathcal{L}^s) \leq d \operatorname{Fut}(\mathcal{X}, \mathcal{L})$. If equality holds, then $(\mathcal{X}, \mathcal{L})$ becomes special after the base change $t \mapsto t^d$ and normalization. Consequently, $X$ is K-semistable (resp. K-stable, K-polystable) if and only if the conditions of Definition 14.1.11 hold for all special test configurations. This is cited from LX14, Theorem 1; the proof runs the relative MMP on a semistable reduction of $\mathcal{X}$.

Lean: not yet in Lean.

**Lemma 14.1.15 (the divisor $D$).** Let $(\mathcal{X}, \mathcal{L})$ be a normal test configuration. There is a unique $\mathbb{Q}$-divisor $D_{(\mathcal{X}, \mathcal{L})}$ supported on $\bar{\mathcal{X}}_0$ with
$$\bar{\mathcal{L}} \sim_{\mathbb{Q}} -K_{\bar{\mathcal{X}}/\mathbb{P}^1} + D_{(\mathcal{X}, \mathcal{L})}.$$
In particular $K_{\mathcal{X}} - D_{(\mathcal{X}, \mathcal{L})}$ is $\mathbb{Q}$-Cartier, so $(\mathcal{X}, -D_{(\mathcal{X}, \mathcal{L})})$ is a sub-pair (Definition 4.1.3). For $c \in \mathbb{Q}$, $D_{(\mathcal{X}, \mathcal{L} + c\mathcal{X}_0)} = D_{(\mathcal{X}, \mathcal{L})} + c\mathcal{X}_0$.

Lean: not yet in Lean.

**Definition 14.1.16 (the Ding invariant).** Let $(\mathcal{X}, \mathcal{L})$ be a normal test configuration and $D = D_{(\mathcal{X}, \mathcal{L})}$. The *log canonical threshold* $\operatorname{lct}(\mathcal{X}, -D; \mathcal{X}_0)$ is the supremum of the $s \in \mathbb{R}$ such that the sub-pair $(\mathcal{X}, -D + s\mathcal{X}_0)$ is sub-lc over a neighbourhood of $0 \in \mathbb{A}^1$. The *Ding invariant* is
$$\operatorname{Ding}(\mathcal{X}, \mathcal{L}) = -\frac{\bar{\mathcal{L}}^{n+1}}{(n+1) V} - 1 + \operatorname{lct}(\mathcal{X}, -D; \mathcal{X}_0).$$
The variety $X$ is *Ding-semistable* if $\operatorname{Ding}(\mathcal{X}, \mathcal{L}) \geq 0$ for every normal test configuration.

The threshold is a real number. Away from $\mathcal{X}_0$ the sub-pair is $X \times \mathbb{G}_m$, which is klt, and on a log resolution of $(\mathcal{X}, \mathcal{X}_{0, \mathrm{red}})$ the threshold is a minimum over the finitely many components of the pullback of $\mathcal{X}_0$ (Definition 4.6.1 and Theorem 4.2.10).

**Proposition 14.1.17 (Ding and Fut).** Let $(\mathcal{X}, \mathcal{L})$ be a normal test configuration.

1. $\operatorname{Ding}(\mathcal{X}, \mathcal{L} + c\mathcal{X}_0) = \operatorname{Ding}(\mathcal{X}, \mathcal{L})$ for every $c \in \mathbb{Q}$.
2. If $(\mathcal{X}, \mathcal{L})$ is special, then $\operatorname{Ding}(\mathcal{X}, \mathcal{L}) = \operatorname{Fut}(\mathcal{X}, \mathcal{L})$.

Lean: not yet in Lean.

**Theorem 14.1.18 (Berman's inequality).** For every normal test configuration, $\operatorname{Ding}(\mathcal{X}, \mathcal{L}) \leq \operatorname{Fut}(\mathcal{X}, \mathcal{L})$. This is cited from Ber16, Section 3, where it is proved by comparing the two invariants on a log resolution; see also BHJ17, Section 7.

Lean: not yet in Lean.

**Theorem 14.1.19 (Ding-semistability).** The Fano variety $X$ is K-semistable if and only if it is Ding-semistable. The implication from Ding-semistable to K-semistable is Theorem 14.1.18. The converse is cited from Fuj19, where it is deduced from the valuative criterion of Chapter 2; see also Xu25, Chapter 2.

Lean: not yet in Lean.

### Proof in words

On a special test configuration the line bundle is, up to a twist, the anticanonical bundle of the total space relative to the base. Substituting $\bar{\mathcal{L}} = -K_{\bar{\mathcal{X}}/\mathbb{P}^1}$ into the intersection formula of Theorem 14.1.6 collapses the two terms into one. For a general normal test configuration the difference between $\bar{\mathcal{L}}$ and $-K_{\bar{\mathcal{X}}/\mathbb{P}^1}$ is a divisor $D$ supported on the central fibre, determined by the condition that the units on $X \times \mathbb{A}^1$ are constants. The Ding invariant replaces the canonical term of $\operatorname{Fut}$ by a log canonical threshold. On a special test configuration that threshold is $1$ by inversion of adjunction, so the two invariants agree.

### Examples

**Example 14.1.20 (the Ding invariant of the blow-up of $\mathbb{P}^1 \times \mathbb{A}^1$).** Return to Example 14.1.9: $\bar{\mathcal{L}} = 2H - cE$ with $0 < c < 2$, $K_{\bar{\mathcal{X}}/\mathbb{P}^1} = -2H + E$ and $\operatorname{Fut} = \frac{c(2-c)}{4}$. Then $D = \bar{\mathcal{L}} + K_{\bar{\mathcal{X}}/\mathbb{P}^1} = (1 - c)E$, which is supported on $\mathcal{X}_0 = C_1 + E$. The surface $\mathcal{X}$ is smooth and $C_1 + E$ is a simple normal crossing divisor, so $(\mathcal{X}, (c-1)E + s(C_1 + E))$ is sub-lc if and only if all its coefficients are at most $1$, that is, $s \leq 1$ and $s \leq 2 - c$. So $\operatorname{lct}(\mathcal{X}, -D; \mathcal{X}_0) = \min(1, 2 - c)$, and with $\bar{\mathcal{L}}^2 = -c^2$ and $V = 2$,
$$\operatorname{Ding}(\mathcal{X}, \mathcal{L}) = \frac{c^2}{4} + \min(0, 1 - c) = \begin{cases} \frac{c^2}{4}, & c \leq 1, \\ \big(1 - \frac c2\big)^2, & c \geq 1. \end{cases}$$
Then $\operatorname{Fut} - \operatorname{Ding} = \frac{c(1-c)}{2}$ for $c \leq 1$ and $\frac{(c-1)(2-c)}{2}$ for $c \geq 1$. Both are nonnegative, as Theorem 14.1.18 predicts, and they vanish only at $c = 1$. At $c = 1$ the line bundle is $-K_{\bar{\mathcal{X}}/\mathbb{P}^1}$ itself, but the test configuration is not special, because $\mathcal{X}_0 = C_1 + E$ is reducible.

**Example 14.1.21 (the quadric cone is a special degeneration).** Return to Example 14.1.10, the test configuration $\mathcal{X} = \{xy - z^2 - t^2W^2 = 0\}$ of the quadric surface $Q$, with central fibre the quadric cone $\mathcal{X}_0 = \{xy = z^2\}$. The cone is normal, and its only singular point $[0:0:0:1]$ is the quotient singularity $\frac12(1,1)$ of Example 4.2.24, which is klt. By adjunction on $\mathbb{P}^3 \times \mathbb{A}^1$, $K_{\mathcal{X}} \sim \mathcal{O}(-2)|_{\mathcal{X}}$, so $\bar{\mathcal{L}} + K_{\bar{\mathcal{X}}/\mathbb{P}^1}$ is trivial away from $\bar{\mathcal{X}}_0$ and $\bar{\mathcal{L}} \sim_{\mathbb{Q}} -K_{\bar{\mathcal{X}}/\mathbb{P}^1} + c\bar{\mathcal{X}}_0$ for some $c$, because $\mathcal{X}_0$ is a prime divisor. So the test configuration is special. Example 14.1.10 gives $\bar{\mathcal{L}}^3 = 16$ and $\bar{\mathcal{L}}^2 \cdot K_{\bar{\mathcal{X}}/\mathbb{P}^1} = -8$. Intersecting $\bar{\mathcal{L}} + K_{\bar{\mathcal{X}}/\mathbb{P}^1} \sim_{\mathbb{Q}} c F$ with $\bar{\mathcal{L}}^2$, where $F$ is a fibre and $F \cdot \bar{\mathcal{L}}^2 = V = 8$, gives $16 - 8 = 8c$, so $c = 1$ and $-K_{\bar{\mathcal{X}}/\mathbb{P}^1} \sim_{\mathbb{Q}} \bar{\mathcal{L}} - F$. Then
$$(-K_{\bar{\mathcal{X}}/\mathbb{P}^1})^3 = \bar{\mathcal{L}}^3 - 3\bar{\mathcal{L}}^2 \cdot F = 16 - 24 = -8, \qquad \operatorname{Fut}(\mathcal{X}, \mathcal{L}) = \frac{8}{3 \cdot 8} = \frac13,$$
by Lemma 14.1.13, in agreement with Example 14.1.10. By Proposition 14.1.17, $\operatorname{Ding}(\mathcal{X}, \mathcal{L}) = \frac13$ too. The positive sign is consistent with the K-polystability of $Q$, which Chapter 2 proves.

**Example 14.1.22 (a degeneration to a non-klt cone).** Let $f(x, y, z)$ define a smooth plane cubic $C$, let $S = \{f + w^3 = 0\} \subseteq \mathbb{P}^3$, a smooth cubic surface, and let $\mathcal{X} = \{f + t^3W^3 = 0\} \subseteq \mathbb{P}^3 \times \mathbb{A}^1$, with $W$ of weight $1$ as in Example 14.1.10. The partial derivatives of $f + t^3W^3$ vanish together only where $x = y = z = 0$ and $t = 0$, so $\mathcal{X}$ has one singular point and is normal, and $W \mapsto w/t$ identifies $\mathcal{X} \setminus \mathcal{X}_0$ with $S \times \mathbb{G}_m$. The central fibre $\{f = 0\} \subseteq \mathbb{P}^3$ is the projective cone over $C$. With $L = \mathcal{O}_C(1)$, $K_C \sim 0 = 0 \cdot L$, so $r = 0$ in Theorem 4.2.19, the discrepancy of the exceptional curve over the vertex is $a = -1 - r = -1$, and the cone is lc but not klt. So this normal test configuration is not special. Its Futaki invariant is $\frac23$ (Problem 7 of this chapter).

### Proof

*Proof of Lemma 14.1.13.* By Lemma 14.1.7, $\operatorname{Fut}(\mathcal{X}, \mathcal{L}) = \operatorname{Fut}(\mathcal{X}, \mathcal{L} - c\mathcal{X}_0)$, and the twisted test configuration has $\bar{\mathcal{L}} \sim_{\mathbb{Q}} -K_{\bar{\mathcal{X}}/\mathbb{P}^1}$, since $\bar{\mathcal{X}}_0$ is the divisor of $t$ near $\bar{\mathcal{X}}_0$ and so the twist by $-c\mathcal{X}_0$ subtracts $c\bar{\mathcal{X}}_0$. So assume $c = 0$. Then $K_{\bar{\mathcal{X}}/\mathbb{P}^1} \sim_{\mathbb{Q}} -\bar{\mathcal{L}}$ is $\mathbb{Q}$-Cartier, and Theorem 14.1.6 gives
$$\operatorname{Fut}(\mathcal{X}, \mathcal{L}) = \frac1V \Big( \frac{n}{n+1} \bar{\mathcal{L}}^{n+1} - \bar{\mathcal{L}}^{n+1} \Big) = -\frac{\bar{\mathcal{L}}^{n+1}}{(n+1)V} = -\frac{(-K_{\bar{\mathcal{X}}/\mathbb{P}^1})^{n+1}}{(n+1)V}. \qquad \square$$

*Proof of Lemma 14.1.15.* Let $r'$ be an integer with $r'\bar{\mathcal{L}}$ Cartier and $r'K_X$ Cartier, and let $U = \bar{\mathcal{X}} \setminus \bar{\mathcal{X}}_0 = X \times (\mathbb{P}^1 \setminus \{0\})$. On $U$ the bundle $r'\bar{\mathcal{L}}$ is $p_1^*(-r'K_X)$ by Definition 14.1.2, and $K_{\bar{\mathcal{X}}/\mathbb{P}^1}|_U = p_1^* K_X$. So $r'(\bar{\mathcal{L}} + K_{\bar{\mathcal{X}}/\mathbb{P}^1})|_U \sim 0$: there is a rational function $g$ on $\bar{\mathcal{X}}$ such that the Weil divisor $r'(\bar{\mathcal{L}} + K_{\bar{\mathcal{X}}/\mathbb{P}^1}) + \operatorname{div}(g)$ has no component meeting $U$. Put $D = \frac{1}{r'}\big(r'(\bar{\mathcal{L}} + K_{\bar{\mathcal{X}}/\mathbb{P}^1}) + \operatorname{div}(g)\big)$. It is supported on $\bar{\mathcal{X}}_0$ and satisfies the linear equivalence. For uniqueness, let $D'$ be another such divisor. Then $q(D - D') = \operatorname{div}(h)$ for some integer $q \geq 1$ and a rational function $h$ whose divisor is supported on $\bar{\mathcal{X}}_0$. So $h$ is a unit on $U' = X \times (\mathbb{P}^1 \setminus \{0\}) \cong X \times \mathbb{A}^1$. Since $X$ is normal, projective and connected, $\mathcal{O}(X \times \mathbb{A}^1) = k[u]$, whose units are the constants. So $\operatorname{div}(h) = 0$ and $D = D'$. Finally $K_{\mathcal{X}} - D \sim_{\mathbb{Q}} -\mathcal{L} + \pi^* K_{\mathbb{A}^1}$ is $\mathbb{Q}$-Cartier, and the twist formula follows from uniqueness, because $\bar{\mathcal{L}} + c\bar{\mathcal{X}}_0 \sim_{\mathbb{Q}} -K_{\bar{\mathcal{X}}/\mathbb{P}^1} + D + c\bar{\mathcal{X}}_0$. $\square$

*Proof of Proposition 14.1.17.* For part 1, replace $\mathcal{L}$ by $\mathcal{L} + c\mathcal{X}_0$. The fibre $\bar{\mathcal{X}}_0$ is numerically a fibre $F$, and $F \cdot \bar{\mathcal{L}}^n = V$, so $(\bar{\mathcal{L}} + cF)^{n+1} = \bar{\mathcal{L}}^{n+1} + (n+1) c V$ (the terms with $F^2$ vanish), and the first term of $\operatorname{Ding}$ decreases by $c$. By Lemma 14.1.15, $D$ becomes $D + c\mathcal{X}_0$, and $(\mathcal{X}, -D - c\mathcal{X}_0 + s\mathcal{X}_0)$ is sub-lc if and only if $s - c \leq \operatorname{lct}(\mathcal{X}, -D; \mathcal{X}_0)$. So the threshold increases by $c$, and the sum does not change.

For part 2, by part 1 and Lemma 14.1.7 it suffices to treat $c = 0$, so $\bar{\mathcal{L}} \sim_{\mathbb{Q}} -K_{\bar{\mathcal{X}}/\mathbb{P}^1}$ and $D = 0$ by uniqueness. The divisor $\mathcal{X}_0 = \operatorname{div}(t)$ is Cartier, so $K_{\mathcal{X}} + \mathcal{X}_0$ is $\mathbb{Q}$-Cartier. The central fibre $\mathcal{X}_0$ is normal and klt, and its different is $0$ because $\mathcal{X}_0$ is Cartier (Definition 4.5.5). By inversion of adjunction (Theorem 4.5.28), $(\mathcal{X}, \mathcal{X}_0)$ is plt near $\mathcal{X}_0$, in particular lc, so $\operatorname{lct}(\mathcal{X}, 0; \mathcal{X}_0) \geq 1$. For $s > 1$ the divisor $\mathcal{X}_0$ itself has coefficient $s > 1$, so the pair is not sub-lc, and the threshold is exactly $1$. Then $\operatorname{Ding}(\mathcal{X}, \mathcal{L}) = -\frac{\bar{\mathcal{L}}^{n+1}}{(n+1)V}$, which is $\operatorname{Fut}(\mathcal{X}, \mathcal{L})$ by Lemma 14.1.13. $\square$

### Exercises

1. (A) In Example 14.1.20 take $c = \frac12$ and $c = \frac32$. Compute $\operatorname{Fut}$ and $\operatorname{Ding}$ in both cases and check $\operatorname{Ding} \leq \operatorname{Fut}$.
2. (A) Show that if $X$ is K-stable then $\operatorname{Fut}(\mathcal{X}_\sigma) > 0$ for every nontrivial one-parameter subgroup $\sigma$ of $\operatorname{Aut}(X)$, and deduce from Exercise 3 of Section 1 and Proposition 14.1.24 that $\operatorname{Aut}(X)$ contains no copy of $\mathbb{G}_m$.
3. (A) Show that a K-polystable Fano variety with no nontrivial one-parameter subgroup in $\operatorname{Aut}(X)$ is K-stable.
4. (B) Let $(\mathcal{X}, \mathcal{L})$ be a normal test configuration whose central fibre is a prime divisor. Show that $D_{(\mathcal{X}, \mathcal{L})} = c\mathcal{X}_0$ for some $c$, that $\operatorname{lct}(\mathcal{X}, -D; \mathcal{X}_0) \leq 1 + c$, and deduce $\operatorname{Ding} \leq \operatorname{Fut}$ in this case without Theorem 14.1.18, with equality if and only if $(\mathcal{X}, \mathcal{X}_0)$ is lc near $\mathcal{X}_0$.
5. (B) For the conic degenerating to a line pair (Exercise 4 of Section 1), show that $\bar{\mathcal{L}} \sim_{\mathbb{Q}} -K_{\bar{\mathcal{X}}/\mathbb{P}^1} + c\bar{\mathcal{X}}_0$, that the test configuration is not special, and that $\operatorname{Ding} = \operatorname{Fut} = \frac12$. (Near the singular point, $\mathcal{X}$ is the toric surface $\{xy = t^2\}$ and $\mathcal{X}_0$ is its toric boundary.)
6. (C) Let $(\mathcal{X}, \mathcal{L})$ be the test configuration of Example 14.1.22. Show that $\bar{\mathcal{L}} \sim_{\mathbb{Q}} -K_{\bar{\mathcal{X}}/\mathbb{P}^1} + c\bar{\mathcal{X}}_0$, compute $c$ from the weights of Problem 7, and show that $(\mathcal{X}, \mathcal{X}_0)$ is lc but not plt near the vertex of the cone by computing on the blow-up of the singular point of $\mathcal{X}$.

### Lean

None of the statements of this section is in Lean.

### Notes and history

Tian (Tia97) defined K-stability with special degenerations, which are the special test configurations of Definition 14.1.12, and conjectured that it characterizes Fano manifolds with Kähler-Einstein metrics. Donaldson (Don02) allowed all test configurations. Li and Xu (LX14) proved Theorem 14.1.14 by the MMP and so returned the theory to Tian's special degenerations; their paper also isolated the role of normality. The Ding invariant comes from the Ding functional of Kähler geometry (Din88), and its algebraic form and Theorem 14.1.18 are due to Berman (Ber16). Theorem 14.1.19 is due to Fujita (Fuj19), and independently to Berman, Boucksom and Jonsson by a variational method. The book Xu25 takes Ding-semistability as a working definition in several places, because the Ding invariant behaves better under the operations of Chapter 2.
