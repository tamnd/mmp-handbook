---
title: The beta-invariant and the Fujita-Li criterion
nodes: []
sources: [Fuj19, Li17, BJ20, BHJ17, Xu25, Laz04, KM98]
reads_with: [Fuj19:1, Li17:3, Xu25:3]
requires: [4.1, 4.2, P1.7, P7.7, 14.1]
level: research
kind: theorem
status: drafted
drafted_by: writer@claude-opus-5-5
reviewed_by: []
---
## The beta-invariant and the Fujita-Li criterion

### Statement

Throughout, $X$ is a Fano variety of dimension $n$ and volume $V = (-K_X)^n$ (Definition 14.1.1). A *prime divisor over $X$* is a prime divisor $E$ on a normal projective variety $Y$ with a projective birational morphism $\mu \colon Y \to X$ (Definition 4.1.11). Replacing $Y$ by a resolution that is an isomorphism at the generic point of $E$ (Theorem 4.2.10), assume that $Y$ is smooth. The divisor $E$ defines the divisorial valuation $\operatorname{ord}_E$ of $k(X)$ (Example P1.7.19), and two prime divisors over $X$ are identified if they define the same valuation.

**Definition 14.2.1 (log discrepancy, expected vanishing order, $\beta$).** Let $E$ be a prime divisor over $X$, with $\mu \colon Y \to X$ as above.

1. The *log discrepancy* is $A_X(E) = 1 + \operatorname{ord}_E(K_Y - \mu^* K_X)$. Since $X$ is klt, $A_X(E) > 0$ (Definition 4.2.1).
2. For $t \in \mathbb{R}$ put $\operatorname{vol}(-K_X - tE) = \operatorname{vol}_Y(\mu^*(-K_X) - tE)$ (Definition P7.7.1). The *pseudo-effective threshold* is $T_X(E) = \sup\{ t \geq 0 : \mu^*(-K_X) - tE \text{ is big} \}$.
3. The *expected vanishing order* is $S_X(E) = \frac1V \int_0^\infty \operatorname{vol}(-K_X - tE) \, dt$.
4. The *$\beta$-invariant* is $\beta_X(E) = A_X(E) - S_X(E)$.

None of these depends on the choice of $Y$, because the volume and the order of vanishing along $E$ are unchanged under a further blow-up that is an isomorphism at the generic point of $E$.

**Lemma 14.2.2 (the volume function).** Let $E$ be a prime divisor over $X$.

1. $0 < T_X(E) < \infty$.
2. The function $t \mapsto \operatorname{vol}(-K_X - tE)$ is continuous and nonincreasing on $[0, \infty)$, equals $V$ at $t = 0$, is positive on $[0, T_X(E))$ and vanishes on $[T_X(E), \infty)$.
3. $0 < S_X(E) \leq T_X(E)$.

Lean: not yet in Lean.

**Proposition 14.2.3 (bounds for $S$).** For every prime divisor $E$ over $X$,
$$\frac{1}{n+1} T_X(E) \leq S_X(E) \leq \frac{n}{n+1} T_X(E).$$
The lower bound is proved below. The upper bound is cited from Fuj19, Proposition 2.1, see also BJ20, Section 3; its proof uses the concavity of the restricted volume along $E$.

Lean: not yet in Lean.

**Theorem 14.2.4 (the valuative criterion; Fujita, Li).** Let $X$ be a Fano variety.

1. $X$ is K-semistable if and only if $\beta_X(E) \geq 0$ for every prime divisor $E$ over $X$.
2. $X$ is K-stable if and only if $\beta_X(E) > 0$ for every prime divisor $E$ over $X$.

This is cited. Part 1 and the forward direction of part 2 are due to Fujita (Fuj19) and Li (Li17). The reverse direction of part 2 is due to Fujita for divisors with finitely generated filtrations, and the general case follows from Theorem 14.2.15 below, which rests on the finite generation theorem of Liu, Xu and Zhuang (LXZ22).

Lean: not yet in Lean.

**Definition 14.2.5 (the filtration of a divisor; dreamy divisors).** Let $E$ be a prime divisor over $X$ and $r$ the index of $X$. For $m$ divisible by $r$ and $\lambda \in \mathbb{Z}$, put
$$F_E^\lambda V_m = \{ s \in V_m : \operatorname{ord}_E(s) \geq \lambda \} = H^0(Y, \mu^*(-mK_X) - \lambda E) \text{ for } \lambda \geq 0, \qquad F_E^\lambda V_m = V_m \text{ for } \lambda \leq 0.$$
The divisor $E$ is *dreamy* if the bigraded algebra $\bigoplus_{m, \lambda \geq 0} F_E^\lambda V_m$, over $m$ divisible by $r$, is finitely generated. Then the Rees algebra $\bigoplus_{m} \bigoplus_{\lambda \in \mathbb{Z}} t^{-\lambda} F_E^\lambda V_m$ is a finitely generated $k[t]$-algebra, and its relative Proj over $\mathbb{A}^1$ is a test configuration $(\mathcal{X}_E, \mathcal{L}_E)$ whose filtration is $F_E^\bullet$. Its central fibre is $\operatorname{Proj} \bigoplus_{m, \lambda} \operatorname{gr}^\lambda_E V_m$, which is integral, because the associated graded ring of a valuation is a domain.

**Theorem 14.2.6 (divisors and test configurations).** Let $X$ be a Fano variety.

1. If $E$ is a dreamy prime divisor over $X$, then $\mathcal{X}_E$ is a normal test configuration with integral central fibre and $\operatorname{Fut}(\mathcal{X}_E, \mathcal{L}_E) = \beta_X(E)$.
2. If $(\mathcal{X}, \mathcal{L})$ is a normal test configuration with integral central fibre, then the restriction of $\operatorname{ord}_{\mathcal{X}_0}$ to $k(X) \subseteq k(\mathcal{X})$ is $c \operatorname{ord}_E$ for a prime divisor $E$ over $X$ and an integer $c \geq 0$. If $c \geq 1$, then $E$ is dreamy, and $(\mathcal{X}, \mathcal{L})$ is equivalent to the base change of $\mathcal{X}_E$ by $t \mapsto t^c$.
3. In particular, for a special test configuration with $c \geq 1$, $\operatorname{Fut}(\mathcal{X}, \mathcal{L}) = c \, \beta_X(E)$.

This is cited from Fuj19, Section 3 and Theorem 5.1, and BHJ17, Section 4; see also Xu25, Chapter 3. The case $c = 0$ is the trivial test configuration up to equivalence.

Lean: not yet in Lean.

### Proof in words

The volume of $\mu^*(-K_X) - tE$ starts at $V$ and decreases as $t$ grows, since more and more vanishing along $E$ is imposed. It reaches $0$ at the pseudo-effective threshold, which is finite because $E$ has positive degree against an ample class of $Y$. The $n$-th root of the volume is concave on the big cone, so the volume lies above the curve $V(1 - t/T)^n$, and integrating gives the lower bound for $S$. The invariant $S$ is the average order of vanishing along $E$ of the sections of $-mK_X$, in the limit $m \to \infty$, and $\beta$ compares this average with the log discrepancy. For a dreamy divisor the vanishing order filtration is a test configuration, and its weights are exactly the vanishing orders, which is why its Futaki invariant is $\beta$.

### Examples

**Example 14.2.7 (a hyperplane in projective space).** Let $X = \mathbb{P}^n$, so $-K_X = (n+1)H$ and $V = (n+1)^n$, and let $E = H$ be a hyperplane, so $A(E) = 1$. Then $-K_X - tE = (n+1-t)H$, with volume $(n+1-t)^n$ for $t \leq n+1$ and $0$ after, so $T(E) = n+1$ and
$$S(E) = \frac{1}{(n+1)^n} \int_0^{n+1} (n+1-t)^n \, dt = 1, \qquad \beta(E) = 0.$$
Here $S = \frac{T}{n+1}$, so the lower bound of Proposition 14.2.3 is attained.

**Example 14.2.8 (a hyperplane section of a quadric).** Let $X = Q^n \subseteq \mathbb{P}^{n+1}$ be a smooth quadric, $n \geq 2$, so $-K_X = nH$ and $V = 2n^n$, and let $E$ be a smooth hyperplane section. Then $\operatorname{vol}(-K_X - tE) = 2(n-t)^n$ for $t \leq n$, $T(E) = n$, and
$$S(E) = \frac{1}{2n^n} \int_0^n 2(n-t)^n \, dt = \frac{n}{n+1}, \qquad \beta(E) = \frac{1}{n+1}.$$
The filtration $F_E^\bullet$ is the filtration by the degree in the equation $w$ of $E$, so $E$ is dreamy and $\mathcal{X}_E$ is the degeneration to the cone over $Q^{n-1}$ of Example 14.1.10 and Problem 8 of Chapter 1. Theorem 14.2.6 recovers $\operatorname{Fut} = \frac1{n+1}$, which is $\frac13$ for $n = 2$.

**Example 14.2.9 (the exceptional curve of the plane blown up in a point).** Let $X = \operatorname{Bl}_p \mathbb{P}^2$ with exceptional curve $E$ and $H$ the pullback of a line, so $-K_X = 3H - E$, $V = 8$ and $A(E) = 1$. The cone of curves is spanned by $E$ and the class $H - E$ of a line through $p$ (Example P7.7.26), so $aH - bE$ is nef if and only if $0 \leq b \leq a$, and then its volume is $a^2 - b^2$ (Theorem P7.7.7). Now $-K_X - tE = 3H - (1+t)E$. It is nef for $0 \leq t \leq 2$, with volume $9 - (1+t)^2$. For $t > 2$ its intersection with the nef class $H - E$ is $2 - t < 0$, so it is not pseudo-effective. So $T(E) = 2$ and
$$S(E) = \frac18 \int_0^2 \big( 9 - (1+t)^2 \big) \, dt = \frac18 \Big( 18 - \frac{26}{3} \Big) = \frac76, \qquad \beta(E) = -\frac16.$$
By Theorem 14.2.4, $X$ is K-unstable, as Example 14.1.29 showed. The divisor $E$ is toric, $\mathcal{X}_E$ is the product test configuration of $\sigma_{(-1,-1)}$ in the notation of Example 14.1.29, and Theorem 14.2.6 recovers $\operatorname{Fut} = -\frac16$. For the pullback $H$ of a line not through $p$, $-K_X - tH = (3-t)H - E$ is nef for $t \leq 2$, with volume $(3-t)^2 - 1$, and $T(H) = 2$, so $S(H) = \frac18 (\frac{26}{3} - 2) = \frac56$ and $\beta(H) = \frac16$.

**Example 14.2.10 (a point of the plane).** Let $X = \mathbb{P}^2$ and $E$ the exceptional curve of the blow-up $\mu \colon Y = \operatorname{Bl}_p \mathbb{P}^2 \to \mathbb{P}^2$ of a point. Then $K_Y = \mu^* K_X + E$, so $A(E) = 2$. In the notation of Example 14.2.9, $\mu^*(-K_X) - tE = 3H - tE$ is nef for $0 \leq t \leq 3$, with volume $9 - t^2$, and is not pseudo-effective for $t > 3$. So $T(E) = 3$ and
$$S(E) = \frac19 \int_0^3 (9 - t^2) \, dt = \frac19 (27 - 9) = 2, \qquad \beta(E) = 0.$$
Together with Example 14.2.7 for $n = 2$, the two most natural divisors over $\mathbb{P}^2$ both have $\beta = 0$. This is no accident: Section 3 shows that $\mathbb{P}^2$ is K-semistable but not K-stable, and Theorem 14.2.4 then forces $\beta(E) = 0$ for some $E$.

### Proof

*Proof of Lemma 14.2.2.* Let $D_t = \mu^*(-K_X) - tE$ on $Y$. For $t = 0$, $D_0$ is nef and big, so $\operatorname{vol}(D_0) = V$ by Theorem P7.7.7. The set of $t$ for which $D_t$ is big is convex, since the big cone is a convex cone, and open, since it is open in $N^1(Y)_{\mathbb{R}}$, and it contains $0$. So it is an interval $(t_-, T)$ with $t_- < 0 < T$, and $T_X(E) = T > 0$. Let $H_Y$ be an ample divisor on $Y$. A pseudo-effective class has nonnegative intersection with $H_Y^{n-1}$, and $E \cdot H_Y^{n-1} > 0$, so $D_t$ is not pseudo-effective for $t > \mu^*(-K_X) \cdot H_Y^{n-1} / (E \cdot H_Y^{n-1})$. This proves part 1. For $t < t'$, $D_t = D_{t'} + (t' - t)E$ with $E$ effective, so $h^0(Y, mD_{t'}) \leq h^0(Y, mD_t)$ for $m$ clearing denominators, and the volume is nonincreasing. The volume is continuous on $N^1(Y)_{\mathbb{R}}$ (Theorem P7.7.6), it is positive exactly on the big cone, and so it is positive on $[0, T)$ and zero on $[T, \infty)$. For part 3, $\operatorname{vol}(D_t) \leq V$ for $t \geq 0$ and $\operatorname{vol}(D_t) = 0$ for $t \geq T$, so $S_X(E) \leq T$, and $S_X(E) > 0$ because the volume is positive and continuous near $t = 0$. $\square$

*Proof of the lower bound in Proposition 14.2.3.* Let $T = T_X(E)$ and $f(t) = \operatorname{vol}(D_t)^{1/n}$. By the log-concavity of the volume (Laz04, Theorem 11.4.9), $\operatorname{vol}(\xi + \xi')^{1/n} \geq \operatorname{vol}(\xi)^{1/n} + \operatorname{vol}(\xi')^{1/n}$ for big classes $\xi, \xi'$, and together with the homogeneity $\operatorname{vol}(c\xi) = c^n \operatorname{vol}(\xi)$ this shows that $f$ is concave on $[0, T)$. By Lemma 14.2.2, $f$ is continuous on $[0, T]$ with $f(0) = V^{1/n}$ and $f(T) = 0$. A concave function lies above its chords, so $f(t) \geq (1 - t/T) V^{1/n}$ for $0 \leq t \leq T$. Then
$$S_X(E) \geq \frac1V \int_0^T V \Big( 1 - \frac tT \Big)^n dt = \frac{T}{n+1}. \qquad \square$$

### Exercises

1. (A) Let $X = \mathbb{P}^1$ and $E$ a point. Show that $A(E) = 1$, $T(E) = 2$, $S(E) = 1$ and $\beta(E) = 0$, and that both bounds of Proposition 14.2.3 are equalities.
2. (A) Let $X = \mathbb{P}^n$ and $E$ the exceptional divisor of the blow-up of a point. Show that $A(E) = n$, $\operatorname{vol}(-K_X - tE) = (n+1)^n - t^n$ for $0 \leq t \leq n+1$, $T(E) = n+1$ and $S(E) = n$, so $\beta(E) = 0$.
3. (A) Show that $A_X$, $S_X$ and $T_X$ extend to positive multiples $c \operatorname{ord}_E$ by $A_X(c \operatorname{ord}_E) = c A_X(E)$, $S_X(c \operatorname{ord}_E) = c S_X(E)$ and $T_X(c \operatorname{ord}_E) = c T_X(E)$, using the substitution $t = cs$ in the integral. Deduce that the sign of $\beta$ and the ratio $A/S$ depend only on the valuation up to scaling.
4. (B) Let $X = \mathbb{P}^1 \times \mathbb{P}^1$ and $E$ the diagonal. Show that $\beta(E) = \frac13$ and compare with Example 14.2.8, using the isomorphism of $X$ with the smooth quadric surface.
5. (B) Let $X$ be the smooth cubic surface $\{f + w^3 = 0\}$ of Example 14.1.22 and $E = \{w = 0\}$, a smooth plane cubic. Show that $S(E) = \frac13$ and $\beta(E) = \frac23$, and deduce from Theorem 14.2.6 the value $\operatorname{Fut} = \frac23$ of Problem 7 of Chapter 1, even though the central fibre is not klt.
6. (C) Let $E$ be a dreamy prime divisor over $X$. Show that the weight $w_m$ of $\mathcal{X}_E$ is $\sum_{\lambda \geq 1} \dim F_E^\lambda V_m$, that $\lim_m \frac{w_m}{m N_m} = S_X(E)$, and explain why the twist of Lemma 14.1.7 that makes $\mathcal{L}_E \sim_{\mathbb{Q}} -K_{\mathcal{X}_E/\mathbb{A}^1} + c\mathcal{X}_0$ involves $A_X(E)$.

### Lean

None of the statements of this section is in Lean. The log discrepancy has the Lean name `MinimalModel.LogDiscrepancyIs`, as a predicate, but $S_X$ and $\beta_X$ are not defined there.

### Notes and history

The invariant $\beta$ was introduced by Fujita (Fuj19), who proved the valuative criterion for divisors with finitely generated filtrations, and Li (Li17) found the same criterion from the derivative of the normalized volume on the cone over $X$, which is the subject of Chapter 3. The notation $S_X(E)$ and the interpretation as an expected vanishing order are due to Blum and Jonsson (BJ20). The equality $\operatorname{Fut}(\mathcal{X}_E) = \beta_X(E)$ explains why the Futaki invariants of Chapter 1 always came out as differences of a log discrepancy and an average: the degenerations of the quadric and of the cubic surface are the filtrations of a hyperplane section, and the destabilizing subgroup of the plane blown up in a point is the filtration of the exceptional curve.
