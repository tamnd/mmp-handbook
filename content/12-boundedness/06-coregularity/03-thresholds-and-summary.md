---
title: Bounded lc thresholds and a summary of the volume
nodes: []
sources: [Bir21, Bir19, Bir18, Mor24, Keb20]
reads_with: []
requires: [2.4, 4.1, 4.5, 4.6, P5.6]
level: advanced
kind: theorem
status: drafted
drafted_by: writer@claude-opus-5-5
reviewed_by: []
---
## Bounded lc thresholds and a summary of the volume

### Statement

Work over an algebraically closed field $k$ of characteristic $0$. For an $\mathbb{R}$-Cartier divisor $L$, $|L|_{\mathbb{R}}$ is the set of effective $\mathbb{R}$-divisors $M \sim_{\mathbb{R}} L$, as in Chapter 4. For a point $p$ of a smooth surface and an effective $\mathbb{R}$-divisor $D = \sum_j d_j D_j$, $\operatorname{mult}_p D = \sum_j d_j \operatorname{mult}_p D_j$.

**Definition 12.6.23 (the alpha invariant).** Let $X$ be a klt projective variety with $-K_X$ ample. Its *alpha invariant* is
$$\alpha(X) = \operatorname{lct}(X; |-K_X|_{\mathbb{R}}) = \inf\{ \operatorname{lct}(X; D) : D \in |-K_X|_{\mathbb{R}} \}.$$

So $\alpha(X) \ge t$ if and only if $(X, tD)$ is lc for every $D \in |-K_X|_{\mathbb{R}}$, since the set of $s$ with $(X, sD)$ lc is a closed interval. Theorem 12.4.23 says that $\alpha(X) \ge t(d, \epsilon) > 0$ for every $\epsilon$-lc Fano variety of dimension $d$.

**Lemma 12.6.24 (interpolation).** Let $X$ be an $\epsilon$-lc variety, $D \ge 0$ an $\mathbb{R}$-Cartier divisor, $t > 0$ such that $(X, tD)$ is lc, and $0 \le s \le t$. Then $(X, sD)$ is $(1 - \frac{s}{t}) \epsilon$-lc.

Lean: not yet in Lean.

**Corollary 12.6.25 (large alpha invariant).** Let $X$ be a klt projective variety with $-K_X$ ample and $\alpha(X) > 1$. Then every complement of $X$ is klt, and $\operatorname{coreg}(X) = \dim X$.

Lean: not yet in Lean.

**Lemma 12.6.26 (multiplicity at most one).** Let $X$ be a smooth surface, $p \in X$ a closed point and $D \ge 0$ an $\mathbb{R}$-divisor with $\operatorname{mult}_p D \le 1$. Then $(X, D)$ is lc near $p$.

Lean: not yet in Lean.

**Proposition 12.6.27 (the alpha invariants of $\mathbb{P}^2$ and of the cones).** $\alpha(\mathbb{P}^2) = \frac13$, and $\alpha(\mathbb{P}(1,1,n)) = \frac{1}{n+2}$ for every $n \ge 2$.

Lean: not yet in Lean.

### Proof in words

The log discrepancy of a divisor $E$ over $X$ is affine in the boundary, $A(E, X, sD) = A(E, X, 0) - s \operatorname{ord}_E D$. Interpolating between $s = 0$, where it is at least $\epsilon$, and $s = t$, where it is at least $0$, gives Lemma 12.6.24. With $t > 1$ and $s = 1$ the same interpolation gives Corollary 12.6.25.

On a smooth surface the lc condition at a point can be tested on one curve. A general smooth curve $C$ through $p$ meets $D$ at $p$ with multiplicity $\operatorname{mult}_p D$, and inversion of adjunction, Theorem 4.5.25, says that $(X, C + D)$ is lc near $p$ when the different on $C$ has coefficient at most $1$.

For the alpha invariants, the upper bound comes from one divisor: $3$ times a line on $\mathbb{P}^2$, and $n + 2$ times a line through the vertex on $\mathbb{P}(1,1,n)$. For the lower bound on $\mathbb{P}^2$, a curve of degree $d$ has multiplicity at most $d$ at every point. For the cone, the computation moves to the minimal resolution $\mathbb{F}_n$. The pullback of a divisor $D \in |-K_X|_{\mathbb{R}}$ contains the negative section $E$ with a coefficient bounded by the intersection with a fibre. Near $E$, inversion of adjunction along $E$ applies, and away from $E$ the multiplicity is bounded by the intersection with a section disjoint from $E$.

### Examples

**Example 12.6.28 (the thresholds of the cones and Theorem 12.4.23).** The surface $X_n = \mathbb{P}(1,1,n)$ is $\epsilon$-lc exactly for $\epsilon \le \frac2n$, by Proposition 12.4.13. So the number $t(2, \epsilon)$ of Theorem 12.4.23 satisfies $t(2, \frac2n) \le \alpha(X_n) = \frac{1}{n+2}$, that is, $t(2, \epsilon) \le \frac{\epsilon}{2 + 2\epsilon}$ for $\epsilon = \frac2n$. So the lc threshold of Theorem 12.4.23 must tend to $0$ with $\epsilon$, at least linearly. The divisor that computes $\alpha(X_n)$ is $(n+2) L$ with $L$ a line through the vertex, and its threshold is attained along $L$ itself, not at the vertex.

**Example 12.6.29 (interpolation on $X_n$).** Apply Lemma 12.6.24 to $X_n$ with $\epsilon = \frac2n$, $t = \frac{1}{n+2}$ and $s = \frac{1}{2(n+2)}$. Every pair $(X_n, sD)$ with $D \in |-K_{X_n}|_{\mathbb{R}}$ is $\frac1n$-lc. For $D = (n+2) L$ the pair is $(X_n, \frac12 L)$. On $\mathbb{F}_n$, with the notation of the proof of Proposition 12.6.27, its crepant pullback is $(\mathbb{F}_n, (1 - \frac{3}{2n}) E + \frac12 f)$, where $f$ is the strict transform of $L$. This pair is snc. The log discrepancy of $E$ is $\frac{3}{2n}$, that of $f$ is $\frac12$, and by Theorem 4.6.18 the minimal log discrepancy at the point $E \cap f$ is $2 - (1 - \frac{3}{2n}) - \frac12 = \frac12 + \frac{3}{2n}$. So for $n \ge 3$ the pair is $\frac{3}{2n}$-lc and not better, which is consistent with the lower bound $\frac1n$ of the lemma.

**Remark 12.6.30 (a summary of the volume).** The table lists the main theorems of Volume 12 and where they are used.

| Chapter | Main results | Used for |
| --- | --- | --- |
| 1. The canonical bundle formula | lc-trivial fibrations, the canonical bundle formula of Kawamata and Ambro, generalized pairs | adjunction to lc centres in Chapters 3 to 6 |
| 2. ACC and volumes | ACC for lc thresholds (Theorem 4.6.27), DCC of volumes, boundedness of general type varieties with fixed volume | the boundedness of complements and of Fano varieties |
| 3. Complements | $n$-complements, their boundedness by Birkar | effective birationality and the proof of BAB |
| 4. BAB | Theorem 12.4.6 and the induction of Remark 12.4.26 | Theorem 12.5.22 and Proposition 12.5.21 |
| 5. The Jordan property of Cremona groups | Theorem 12.5.23 and Corollary 12.5.24 | applications outside the minimal model program |
| 6. Coregularity | Proposition 12.6.14, Theorems 12.6.16 and 12.6.17 | complements with constants independent of the dimension |

**Remark 12.6.31 (pointers to later volumes).** Volume 13 (moduli of stable varieties) needs the boundedness of stable varieties of fixed dimension and volume, which rests on the ACC and the boundedness results of Chapter 2 (ACC and volumes). Volume 14 (K-stability and K-moduli of Fano varieties) uses BAB, Theorem 12.4.6, and the lc thresholds of Theorem 12.4.23 to bound the K-semistable Fano varieties of fixed dimension and volume. The alpha invariant of Definition 12.6.23 appears there in Tian's criterion: a smooth Fano manifold $X$ of dimension $n$ with $\alpha(X) > \frac{n}{n+1}$ has a Kähler-Einstein metric. Volume 16 develops generalized pairs, Definition 16.1.1, and their minimal model program, Theorem 16.1.10, which Birkar's proofs of the boundedness of complements and of BAB need (Bir19, Bir21). Volume 17 lists BAB as Theorem 17.4.1 and the index conjecture as Conjecture 17.4.2, and the coregularity gives a finer version of the index conjecture, Conjecture 12.6.18.

### Proof

*Lemma 12.6.24.* Let $E$ be a divisor over $X$. Since $(X, tD)$ is lc, $A(E, X, tD) = A(E, X, 0) - t \operatorname{ord}_E D \ge 0$. Since $X$ is $\epsilon$-lc, $A(E, X, 0) \ge \epsilon$. With $\lambda = \frac{s}{t} \in [0, 1]$,
$$A(E, X, sD) = A(E, X, 0) - s \operatorname{ord}_E D = (1 - \lambda) A(E, X, 0) + \lambda \bigl( A(E, X, 0) - t \operatorname{ord}_E D \bigr) \ge (1 - \lambda) \epsilon.$$
This holds for every $E$, so $(X, sD)$ is $(1 - \lambda) \epsilon$-lc. $\square$

*Corollary 12.6.25.* Let $B$ be a complement of $X$. Then $B \in |-K_X|_{\mathbb{R}}$, and since $\alpha(X) > 1$ there is $t > 1$ with $(X, tB)$ lc. Since $X$ is klt, $A(E, X, 0) > 0$ for every divisor $E$ over $X$. The computation of Lemma 12.6.24 with $s = 1$ and $\lambda = \frac1t < 1$ gives $A(E, X, B) \ge (1 - \lambda) A(E, X, 0) > 0$. So $(X, B)$ is klt, and $\operatorname{coreg}(X, B) = \dim X$ by Lemma 12.6.7. Since this holds for every complement, $\operatorname{coreg}(X) = \dim X$. $\square$

*Lemma 12.6.26.* The question is local, so replace $X$ by an affine open neighbourhood $U$ of $p$ with functions $u, v \in \mathcal{O}(U)$ that form a regular system of parameters at $p$. Only finitely many components $D_j$ of $D$ pass through $p$, and each has finitely many tangent directions at $p$. Choose $(a, b) \ne (0, 0)$ such that the line $\{a u + b v = 0\}$ in the tangent plane at $p$ is not one of these directions. The function $a u + b v$ is not in $\mathfrak{m}_p^2$, so after shrinking $U$, its zero set $C$ is a smooth irreducible curve through $p$. Its tangent direction is not a tangent direction of any $D_j$, so $C$ is not a component of $D$, and by Proposition P5.6.6, $(C \cdot D_j)_p = \operatorname{mult}_p C \cdot \operatorname{mult}_p D_j = \operatorname{mult}_p D_j$: after the blow-up of $p$ the strict transforms of $C$ and $D_j$ meet the exceptional curve at different points, so there is no further term. So $(C \cdot D)_p = \operatorname{mult}_p D \le 1$. Since $X$ and $C$ are smooth at $p$, Proposition 4.5.4, part 3, says that the coefficient of $\operatorname{Diff}_C(D)$ at $p$ is $(C \cdot D)_p \le 1$. By Theorem 4.5.25, part 1, $(X, C + D)$ is lc near $p$. Since $D \le C + D$, every discrepancy of $(X, D)$ is at least the corresponding discrepancy of $(X, C + D)$, so $(X, D)$ is lc near $p$. $\square$

*Proposition 12.6.27 for $\mathbb{P}^2$.* Let $L$ be a line. Then $3L \in |-K_{\mathbb{P}^2}|$, and $(\mathbb{P}^2, t \cdot 3L)$ is lc only if $3t \le 1$, by Proposition 4.6.5, part 1. So $\alpha(\mathbb{P}^2) \le \frac13$. Let $D = \sum_j d_j D_j \in |-K_{\mathbb{P}^2}|_{\mathbb{R}}$, so $\sum_j d_j \deg D_j = 3$. Let $p \in \mathbb{P}^2$ and let $\ell$ be a line through $p$ that is not a component of $D$. Then $\operatorname{mult}_p D_j \le (\ell \cdot D_j)_p \le \ell \cdot D_j = \deg D_j$, by Proposition P5.6.6 and Bézout. So $\operatorname{mult}_p D \le 3$ and $\operatorname{mult}_p (\frac13 D) \le 1$. By Lemma 12.6.26, $(\mathbb{P}^2, \frac13 D)$ is lc near every point, so $\alpha(\mathbb{P}^2) \ge \frac13$. $\square$

*Proposition 12.6.27 for the cones.* Let $X = \mathbb{P}(1,1,n)$ with coordinates $x, y$ of weight $1$ and $z$ of weight $n$, and vertex $v = [0 : 0 : 1]$. Let $\pi \colon F = \mathbb{F}_n \to X$ be the minimal resolution, $E$ the exceptional curve, with $E^2 = -n$, and $f$ the class of a fibre of $F \to \mathbb{P}^1$, with $f^2 = 0$ and $E \cdot f = 1$, as in Example 2.4.21. Let $L$ be the class of the line $\{x = 0\}$ through $v$, whose strict transform is a fibre. Since $\pi^* L \cdot E = 0$, $\pi^* L = f + \frac1n E$. Then $L^2 = (f + \frac1n E)^2 = \frac1n$, and $-K_X \sim (n + 2) L$. By Example 2.4.21, $K_F = -2E - (n+2) f$, so
$$K_F = \pi^* K_X - \bigl(1 - \tfrac2n\bigr) E.$$

Upper bound. The divisor $(n+2) L_0$ with $L_0 = \{x = 0\}$ lies in $|-K_X|$. At a general point of $L_0$, where $X$ is smooth, the pair $(X, t(n+2) L_0)$ is lc only if $t(n+2) \le 1$, by Proposition 4.6.5, part 1. So $\alpha(X) \le \frac{1}{n+2}$.

Lower bound. Let $D \in |-K_X|_{\mathbb{R}}$ and $M = \frac{1}{n+2} D$, so $M \equiv L$. Write $\pi^* M = M' + c E$ with $M'$ the strict transform and $c \ge 0$. Then $M' \equiv f + (\frac1n - c) E$. Since $f$ is nef and $M'$ is effective, $0 \le M' \cdot f = \frac1n - c$, so $c \le \frac1n$. Since $\pi^* M \cdot E = 0$, $M' \cdot E = -c E^2 = n c \le 1$. The crepant pullback of $(X, M)$ is
$$K_F + b E + M' = \pi^*(K_X + M), \qquad b = 1 - \tfrac2n + c \le 1 - \tfrac1n,$$
with $b \ge 0$ since $n \ge 2$. By Proposition 4.1.14 it is enough to show that $(F, b E + M')$ is lc.

Near a point $p \in E$: $E$ and $F$ are smooth, $E$ is not a component of $M'$, and by Proposition 4.5.4, part 3, the coefficient of $\operatorname{Diff}_E(M')$ at $p$ is $(M' \cdot E)_p \le M' \cdot E \le 1$. By Theorem 4.5.25, part 1, $(F, E + M')$ is lc near $p$, and so is $(F, b E + M')$, since $b \le 1$.

Near a point $p \notin E$: let $p = \pi^{-1}(x_0)$ with $x_0 = [x_0 : y_0 : z_0] \ne v$. For a form $g$ of degree $n$ in $x, y$, the curve $\Gamma_g = \{ z = g(x, y) \} \subset X$ does not pass through $v$, and it is isomorphic to $\mathbb{P}^1$ by the projection $[x : y : z] \mapsto [x : y]$. It passes through $x_0$ when $g(x_0, y_0) = z_0$, which is one linear condition on the $n + 1$ coefficients of $g$, with $(x_0, y_0) \ne (0, 0)$. So infinitely many distinct curves $\Gamma_g$ pass through $x_0$, and one of them, $\Gamma$, is not a component of $D$. Its preimage $\sigma = \pi^{-1}(\Gamma)$ is disjoint from $E$, and $\sigma \equiv \pi^*(n L) = n f + E$. Since $\sigma$ is not a component of $M'$,
$$\operatorname{mult}_p M' \le (\sigma \cdot M')_p \le \sigma \cdot M' = (n f + E) \cdot \bigl(f + (\tfrac1n - c) E\bigr) = n (\tfrac1n - c) + 1 - n (\tfrac1n - c) = 1,$$
using Proposition P5.6.6 for the first inequality. Near $p$ the pair is $(F, M')$, since $p \notin E$, and it is lc near $p$ by Lemma 12.6.26.

So $(F, b E + M')$ is lc, $(X, \frac{1}{n+2} D)$ is lc for every $D \in |-K_X|_{\mathbb{R}}$, and $\alpha(X) \ge \frac{1}{n+2}$. $\square$

### Exercises

1. (A) Show that $\alpha(\mathbb{P}^1) = \frac12$.
2. (A) Use Lemma 12.6.24 and Proposition 12.6.27 to show that $(\mathbb{P}^2, \frac14 D)$ is $\frac14$-lc for every $D \in |-K_{\mathbb{P}^2}|_{\mathbb{R}}$, and find a $D$ for which it is not $\epsilon$-lc for any $\epsilon > \frac14$.
3. (B) Show that $\alpha(\mathbb{P}^1 \times \mathbb{P}^1) = \frac12$. For the lower bound, write $D = a F_p + D'$ with $F_p$ the fibre through $p$, bound $a$ with the other ruling, and apply Theorem 4.5.25 along $F_p$ as in the proof of Proposition 12.6.27.
4. (B) Show that the converse of Lemma 12.6.26 fails with the pair $(\mathbb{A}^2, \{ x y = 0 \})$, and that the bound $\operatorname{mult}_p D \le 2$ does not imply lc, with the cusp of Example 4.6.7. Compare with Proposition 4.6.5, part 2.
5. (B) Let $X_n = \mathbb{P}(1,1,n)$ with $n \ge 3$ and $D \in |-K_{X_n}|$ general, given by $z\, q(x, y) + h(x, y) = 0$ with $q$ a quadratic and $h$ a form of degree $n + 2$. Show that $\pi^* D = D' + \frac2n E$ with $D' \cdot E = 2$, that the crepant pullback of $(X_n, D)$ is $(\mathbb{F}_n, E + D')$, and that $\operatorname{lct}(X_n; D) = 1$, while $\alpha(X_n) = \frac{1}{n+2}$.
6. (C) Let $S = \mathbb{F}_1$, the blow-up of $\mathbb{P}^2$ at a point, with exceptional curve $E$ and fibre class $f$, so $-K_S = 2E + 3f$. Show that $\alpha(S) = \frac13$, by imitating the proof of Proposition 12.6.27 with the curves of class $E + f$ that are disjoint from $E$.

### Lean

None of the statements of this section is in Lean. Lemma 12.6.24 is a one-line inequality once log discrepancies are defined, and it is the natural first target.

### Notes and history

Tian introduced the alpha invariant for Kähler-Einstein metrics, and its algebraic description as a global lc threshold is due to Demailly. The lower bound of lc thresholds of anticanonical systems of $\epsilon$-lc Fano varieties, Theorem 12.4.23, was conjectured by Ambro and is a main step of Birkar's proof of BAB (Bir21). The ICM report of Birkar (Bir18) and the Bourbaki report of Kebekus (Keb20) present boundedness, complements and the Jordan property together, and Moraga's survey describes the role of the coregularity (Mor24).
