---
title: Optimal destabilization and the H-invariant
nodes: []
sources: [BLZ22, LXZ22, BLXZ23, BHJ17, BC11, TZZZ13, DS20, HL14, BJ20, Xu25]
reads_with: []
requires: [14.1, 14.2, P7.7, P1.7]
level: research
kind: theorem
status: drafted
drafted_by: writer@claude-opus-5-5
reviewed_by: []
---
## Optimal destabilization and the H-invariant

### Statement

A K-unstable log Fano pair has many destabilizing test configurations. This section states two theorems that pick a canonical one. The first, conjectured by Blum, Liu and Zhou and proved by Liu, Xu and Zhuang, says that when $\delta < 1$ the stability threshold is computed by a divisor that induces a special degeneration with the same threshold. The second, of Blum, Liu, Xu and Zhuang, minimizes the H-invariant, a strictly convex modification of $\beta$, and gives a unique optimal degeneration: the algebraic form of the Kähler-Ricci soliton degeneration. Both theorems are black boxes. The H-invariant is then computed on the projective line, where the unique minimizer is found by hand. Notation is that of Section 1.

**Definition 14.4.16 (the Duistermaat-Heckman measure).** Let $(X, \Delta)$ be a log Fano pair of dimension $n$ and $v$ a valuation with $A_{X, \Delta}(v) < \infty$. For $t \ge 0$ put
$$\operatorname{vol}(-(K_X + \Delta) - t v) = \lim_{m \to \infty} \frac{n!}{(rm)^n} \dim \mathcal{F}_v^{rmt} R_m.$$
The limit exists, the function $t \mapsto \operatorname{vol}(-(K_X + \Delta) - tv)$ is continuous and nonincreasing, equal to $V$ at $t = 0$ and to $0$ for $t \ge T(v)$, where $T(v) = \sup \{ t : \operatorname{vol}(-(K_X + \Delta) - tv) > 0 \}$ is finite, and its $n$-th root is concave on $[0, T(v))$ (BC11; BHJ17). The *Duistermaat-Heckman measure* of $v$ is the probability measure
$$\mathrm{DH}_v = -\frac{1}{V} \, d \operatorname{vol}(-(K_X + \Delta) - t v)$$
on $[0, T(v)]$. Integration by parts gives $S(v) = \int t \, \mathrm{DH}_v(dt) = \frac{1}{V} \int_0^\infty \operatorname{vol}(-(K_X + \Delta) - tv) \, dt$.

**Definition 14.4.17 (the H-invariant).** For $v$ as in Definition 14.4.16 put
$$\tilde{S}(v) = -\log \int_0^{T(v)} e^{-t} \, \mathrm{DH}_v(dt), \qquad H(v) = A_{X, \Delta}(v) - \tilde{S}(v),$$
and $h(X, \Delta) = \inf_v H(v)$, over all valuations with $A_{X, \Delta}(v) < \infty$, the trivial valuation included. For the trivial valuation $\mathrm{DH}$ is the Dirac mass at $0$, so $H = 0$ and $h(X, \Delta) \le 0$.

**Lemma 14.4.18 (the H-invariant bounds $\beta$).** For every $v$ as in Definition 14.4.16, $\tilde{S}(v) \le S(v)$, so $H(v) \ge \beta(v)$, with equality if and only if $\mathrm{DH}_v$ is a Dirac mass. For $c > 0$, $\mathrm{DH}_{cv}$ is the image of $\mathrm{DH}_v$ under $t \mapsto ct$, and
$$\lim_{c \to 0^+} \frac{H(cv)}{c} = \beta(v).$$
In particular, if $(X, \Delta)$ is K-unstable then $h(X, \Delta) < 0$.

Lean: not yet in Lean.

**Theorem 14.4.19 (optimal destabilization; Blum, Liu and Zhou; Liu, Xu and Zhuang; cited).** Let $(X, \Delta)$ be a log Fano pair with $\delta(X, \Delta) < 1$. Then there is a prime divisor $E$ over $X$ that computes $\delta(X, \Delta)$, the ring $\operatorname{gr}_E R$ is finitely generated, and the test configuration of Lemma 14.4.5 for $\mathcal{F}_E$ is special, with central fibre a log Fano pair $(X_0, \Delta_0)$ such that $\delta(X_0, \Delta_0) = \delta(X, \Delta)$. On $(X_0, \Delta_0)$ the threshold is computed by the valuation induced by the $\mathbb{G}_m$-action. The conjecture is in BLZ22, and the proof is in LXZ22, with BLZ22.

Lean: not yet in Lean.

**Theorem 14.4.20 (the Kähler-Ricci soliton degeneration; Blum, Liu, Xu and Zhuang; cited).** Let $(X, \Delta)$ be a log Fano pair.

1. The function $H$ has a unique minimizer $v_0$, and $v_0$ is quasi-monomial with $\operatorname{gr}_{v_0} R$ finitely generated.
2. The pair $(X, \Delta)$ is K-semistable if and only if $v_0$ is the trivial valuation, if and only if $h(X, \Delta) = 0$.
3. The valuation $v_0$ induces a degeneration of $(X, \Delta)$ to a log Fano pair $(X_0, \Delta_0)$ with a torus action and a vector field $\xi_0$ in the Lie algebra of the torus, such that $(X_0, \Delta_0, \xi_0)$ is $\xi_0$-twisted K-semistable. It has a unique $\xi_0$-twisted K-polystable degeneration $(X'_0, \Delta'_0, \xi_0)$, which for $k = \mathbb{C}$ carries a Kähler-Ricci soliton with vector field $\xi_0$.

This is in BLXZ23.

Lean: not yet in Lean.

**Proposition 14.4.21 (the H-invariant on the projective line).** Let $\Delta = \sum_i c_i p_i$ on $\mathbb{P}^1$ with distinct points $p_i$, $c_i \in (0, 1)$ and $c = \sum_i c_i < 2$, and put $d = 2 - c$ and $c_p = 0$ for the other points.

1. The valuations of $k(\mathbb{P}^1)$ with centre on $\mathbb{P}^1$ are the trivial one and the $s \operatorname{ord}_p$ with $s > 0$ and $p$ a closed point.
2. With $u = sd$ and $\kappa_p = (1 - c_p)/d$,
$$H(s \operatorname{ord}_p) = \kappa_p u + \log \frac{1 - e^{-u}}{u}.$$
3. If $c_p \le c/2$ for every $p$, then $H(v) > 0$ for every nontrivial $v$ and $h(\mathbb{P}^1, \Delta) = 0$. Otherwise there is exactly one point $p$ with $c_p > c/2$, and $H$ has the unique minimizer $v_0 = (u_0/d) \operatorname{ord}_p$, where $u_0 > 0$ is the unique solution of
$$\frac{1}{u} - \frac{1}{e^u - 1} = \kappa_p,$$
and $h(\mathbb{P}^1, \Delta) = H(v_0) < 0$.

Lean: not yet in Lean.

### Proof in words

The threshold $\delta$ and the invariant $\beta$ are homogeneous: $\beta(cv) = c \beta(v)$. So $\beta$ has no minimizer unless it is nonnegative, and when $\delta < 1$ the minimizers of $A/S$ form rays. Theorem 14.4.19 picks a divisorial ray and shows that its degeneration does not make the pair more unstable: the threshold of the central fibre is the same. The proof combines the finite generation of Section 1 with the result of BLZ22 that, once the degeneration is special, the threshold of the central fibre equals $\delta(X, \Delta)$. One inequality is the lower semicontinuity of $\delta$ in families, which is the openness theorem of Chapter 5. The other inequality uses the $\mathbb{G}_m$-action on the central fibre.

The H-invariant breaks the homogeneity. By Lemma 14.4.18, $H(cv)$ behaves like $c \beta(v)$ for small $c$, but $\tilde{S}$ grows more slowly than $S$, and $H(cv) \to \infty$ as $c \to \infty$ when $A(v) > 0$. Along a destabilizing ray, $H$ first decreases and then increases, and its minimum on the ray is a definite point. Blum, Liu, Xu and Zhuang prove that $H$ is strictly convex along geodesics in the space of valuations, after a suitable interpolation, which gives uniqueness, and they use the finite generation of Theorem 14.4.7 to make the minimizer give a degeneration. The twisted stability of the central fibre is a first-order condition at the minimizer, and the second step of the degeneration is the twisted form of the uniqueness of K-polystable degenerations of Section 3.

On the projective line all of this is explicit. Every nontrivial valuation is a multiple of the order at a point, every Duistermaat-Heckman measure is uniform on an interval, and the minimization of $H$ is the minimization of a function of one variable. The answer shows the theorem in the smallest case: the minimizer is unique, it sits at the unique heavy point, and its scale is the solution of a transcendental equation.

### Examples

**Example 14.4.22 (the teardrop).** Let $\Delta = a \cdot 0$ on $\mathbb{P}^1$ with $0 < a < 1$. Then $c = a$, $d = 2 - a$ and $c_0 = a > a/2$, so $(\mathbb{P}^1, a \cdot 0)$ is K-unstable, with $\beta(\operatorname{ord}_0) = (1 - a) - d/2 = -a/2$. By Proposition 14.4.21 the minimizer of $H$ is $v_0 = (u_0/d) \operatorname{ord}_0$ with
$$\frac{1}{u_0} - \frac{1}{e^{u_0} - 1} = \frac{1 - a}{2 - a}.$$
For $a = \frac12$ the right side is $\frac13$. At $u = 2$ the left side is $0.5 - 0.1565 = 0.3435$, and at $u = 3$ it is $0.3333 - 0.0524 = 0.2810$. The left side decreases strictly, as the proof below shows, so $2 < u_0 < 3$. The valuation $\operatorname{ord}_0$ is induced by the $\mathbb{G}_m$-action that fixes $0$ and $\infty$, so $\mathcal{F}_{\operatorname{ord}_0}$ is the filtration by weights, $\operatorname{gr}_{\operatorname{ord}_0} R \cong R$, and the degeneration of Theorem 14.4.20 is the product one: $(X_0, \Delta_0) = (\mathbb{P}^1, a \cdot 0)$, with $\xi_0$ the multiple $u_0/d$ of the generator of the $\mathbb{G}_m$-action that fixes $0$ and $\infty$.

**Example 14.4.23 (the plane blown up at a point).** Let $X = \operatorname{Bl}_p \mathbb{P}^2$ with exceptional curve $E$ and $H$ the pullback of a line, so $-K_X = 3H - E$ and $V = 8$. For $0 \le t \le 2$ the class $-K_X - tE = 3H - (1 + t) E$ is nef, and $(3H - (1 + t)E) \cdot (H - E) = 2 - t$ shows it is not pseudo-effective for $t > 2$. So $\operatorname{vol}(-K_X - tE) = 9 - (1 + t)^2$ on $[0, 2]$, $\mathrm{DH}_E = \frac{1 + t}{4} dt$ on $[0, 2]$, and
$$S(E) = \frac18 \int_0^2 (9 - (1 + t)^2) \, dt = \frac18 \Big( 18 - \frac{26}{3} \Big) = \frac76, \qquad \beta(E) = 1 - \frac76 = -\frac16.$$
So $X$ is K-unstable, and $A(E)/S(E) = \frac67$, which is $\delta(X)$ by Chapter 2. The divisor $E$ is torus invariant, so $\operatorname{gr}_E R$ is finitely generated, as in Example 14.4.14, and the degeneration of Theorem 14.4.19 is a product one, with $X_0 = X$. For a line $L$ not through $p$, $\operatorname{vol}(-K_X - tL) = (3 - t)^2 - 1$ on $[0, 2]$, $S(L) = \frac18 (\frac{26}{3} - 2) = \frac56$ and $\beta(L) = \frac16 > 0$. By the uniqueness in Theorem 14.4.20, the minimizer $v_0$ of $H$ is invariant under $\operatorname{Aut}(X)$; so it is a torus invariant valuation fixed by the automorphism that exchanges the two lines through $p$ fixed by the torus, and it lies on the ray of $\operatorname{ord}_E$ or on the ray of $\operatorname{ord}_L$. On the second ray $H \ge \beta > 0$, so $v_0 = s_0 \operatorname{ord}_E$ with $s_0$ the minimizer of $s + \log \int_0^2 e^{-st} \frac{1 + t}{4} dt$.

### Proof

*Proof of Lemma 14.4.18.* The function $t \mapsto e^{-t}$ is strictly convex, so Jensen's inequality for the probability measure $\mathrm{DH}_v$ gives
$$\int e^{-t} \, \mathrm{DH}_v(dt) \ge \exp\Big( - \int t \, \mathrm{DH}_v(dt) \Big) = e^{-S(v)},$$
with equality if and only if $\mathrm{DH}_v$ is a Dirac mass. Taking $-\log$ gives $\tilde{S}(v) \le S(v)$, and $H(v) = A(v) - \tilde{S}(v) \ge A(v) - S(v) = \beta(v)$. Since $\mathcal{F}_{cv}^{\lambda} = \mathcal{F}_v^{\lambda / c}$, the function $\operatorname{vol}(-(K_X + \Delta) - t \cdot cv)$ is $\operatorname{vol}(-(K_X + \Delta) - (t/c) v)$, and $\mathrm{DH}_{cv}$ is the image of $\mathrm{DH}_v$ under $t \mapsto ct$. So
$$\tilde{S}(cv) = -\log \int e^{-ct} \, \mathrm{DH}_v(dt) = -\log \Big( 1 - c S(v) + O(c^2) \Big) = c S(v) + O(c^2),$$
where the expansion is uniform since $\mathrm{DH}_v$ is supported on the bounded interval $[0, T(v)]$. With $A(cv) = cA(v)$ this gives $H(cv) = c \beta(v) + O(c^2)$. If $(X, \Delta)$ is K-unstable, then $\beta(v) < 0$ for some divisorial $v$ by the Fujita-Li criterion, and $H(cv) < 0$ for small $c$. $\square$

*Proof of Proposition 14.4.21.* (1) Let $v$ be a valuation of $k(\mathbb{P}^1)$, trivial on $k$, with centre $\xi$ on $\mathbb{P}^1$. If $\xi$ is the generic point, then $v \ge 0$ on $\mathcal{O}_{\mathbb{P}^1, \xi} = k(\mathbb{P}^1)$, and $v(f^{-1}) = -v(f)$ forces $v = 0$. If $\xi = p$ is a closed point, then $v \ge 0$ on the discrete valuation ring $\mathcal{O}_p$ and $v > 0$ on its maximal ideal. Every $f \ne 0$ is $\varepsilon \pi^j$ with $\pi$ a uniformizer, $\varepsilon$ a unit and $j = \operatorname{ord}_p(f)$, so $v(f) = j v(\pi)$ and $v = s \operatorname{ord}_p$ with $s = v(\pi) > 0$ (Theorem P1.7.12).

(2) The log discrepancy of $\operatorname{ord}_p$ on the curve is $1 - c_p$, so $A(s \operatorname{ord}_p) = s(1 - c_p)$. The divisor $-r(K_X + \Delta)$ has degree $rd$, and $\mathcal{F}^{\lambda}_{\operatorname{ord}_p} R_m = H^0(\mathbb{P}^1, \mathcal{O}(mrd)(-\lceil \lambda \rceil p))$ has dimension $mrd - \lceil \lambda \rceil + 1$ for $0 \le \lambda \le mrd$. So $\operatorname{vol}(-(K + \Delta) - t \operatorname{ord}_p) = d - t$ on $[0, d]$, and $\mathrm{DH}_{\operatorname{ord}_p}$ is uniform on $[0, d]$. By Lemma 14.4.18, $\mathrm{DH}_{s \operatorname{ord}_p}$ is uniform on $[0, sd] = [0, u]$, and
$$\int_0^u e^{-t} \frac{dt}{u} = \frac{1 - e^{-u}}{u}, \qquad H(s \operatorname{ord}_p) = s(1 - c_p) + \log \frac{1 - e^{-u}}{u} = \kappa_p u + \log \frac{1 - e^{-u}}{u}.$$

(3) Put $g(u) = \frac1u - \frac{1}{e^u - 1}$ for $u > 0$. Then $\frac{d}{du} \log \frac{1 - e^{-u}}{u} = \frac{1}{e^u - 1} - \frac1u = -g(u)$, so $\frac{d}{du} H = \kappa_p - g(u)$. From $\frac{1}{e^u - 1} = \frac1u - \frac12 + \frac{u}{12} + O(u^3)$, $g(u) \to \frac12$ as $u \to 0$, and $g(u) \to 0$ as $u \to \infty$. Also $g'(u) = -\frac{1}{u^2} + \frac{e^u}{(e^u - 1)^2}$, which is negative because $u e^{u/2} < e^u - 1$, that is $u < 2 \sinh(u/2)$, for $u > 0$. So $g$ decreases strictly from $\frac12$ to $0$. Also $\log \frac{1 - e^{-u}}{u} \to 0$ as $u \to 0$, so $H(s \operatorname{ord}_p) \to 0$ as $s \to 0$.

If $\kappa_p \ge \frac12$, then $\frac{d}{du} H = \kappa_p - g(u) > 0$, and $H(s \operatorname{ord}_p) > 0$ for all $s > 0$. Now $\kappa_p \ge \frac12$ means $2(1 - c_p) \ge 2 - c$, that is $c_p \le c/2$. This proves the first case.

If $c_p > c/2$ for some $p$, then $p$ is unique, since two such points would have $c_p + c_q > c$. For this $p$, $0 < \kappa_p < \frac12$, as $c_p < 1$. The derivative $\kappa_p - g(u)$ is negative for $u < u_0$ and positive for $u > u_0$, where $u_0$ is the unique solution of $g(u_0) = \kappa_p$. So $H(s \operatorname{ord}_p)$ has a unique minimum on the ray, at $s_0 = u_0/d$, with value below the limit $0$ at $s = 0$. For every other point $q$, $c_q \le c - c_p < c/2$, and $H(s \operatorname{ord}_q) > 0$ by the first case. With (1), $v_0 = s_0 \operatorname{ord}_p$ is the unique minimizer of $H$, and $h = H(v_0) < 0$. $\square$

### Exercises

1. (A) Let $X = \mathbb{P}^2$ and $L$ a line. Compute $\mathrm{DH}_L$, $S(L)$ and $\tilde{S}(L)$, and check that $\tilde{S}(L) < S(L)$.
2. (A) For $(\mathbb{P}^1, \Delta)$ as in Proposition 14.4.21, show that $\frac{d}{ds} H(s \operatorname{ord}_p)$ at $s = 0$ is $\beta(\operatorname{ord}_p) = (1 - c_p) - d/2$, as Lemma 14.4.18 predicts.
3. (B) Let $0 < b < a < 1$. Find the minimizer of $H$ for $(\mathbb{P}^1, a \cdot 0 + b \cdot \infty)$, and show that it tends to the trivial valuation as $b \to a$.
4. (B) Compute $u_0$ in Example 14.4.22 for $a = \frac12$ to four decimal places, and compute $h(\mathbb{P}^1, \frac12 \cdot 0)$.
5. (B) In Example 14.4.23, show that $\mathrm{DH}_E$ is a probability measure, and write down the equation for $s_0$. Show that it has a unique positive solution.
6. (C) Let $(X, \Delta)$ be K-semistable and $v$ nontrivial with $\beta(v) = 0$. Show that $H(cv) > 0$ for all $c > 0$, so that $H$ does not see the difference between K-semistable and K-polystable pairs. Find such a $v$ for $(\mathbb{P}^1, \frac12 \cdot 0 + \frac12 \cdot \infty)$.

### Lean

The statements of this section are not in Lean, and the map of the project has no node for optimal destabilization.

### Notes and history

The H-invariant comes from Perelman's entropy along the Kähler-Ricci flow, through the work of Tian, Zhang, Zhang and Zhu (TZZZ13), and Dervan and Székelyhidi (DS20) showed that the flow selects an optimal degeneration that minimizes a related functional. The algebraic H-invariant and the existence and uniqueness of its minimizer are due to Blum, Liu, Xu and Zhuang (BLXZ23), who build on the theory of $\Theta$-stratifications of Halpern-Leistner (HL14) and on the finite generation of LXZ22. The optimal destabilization conjecture for $\delta < 1$ is due to Blum, Liu and Zhou (BLZ22), and its proof to Liu, Xu and Zhuang (LXZ22). The teardrop of Example 14.4.22 is the pair of a sphere with one cone point; for cone angle $2\pi/q$ Wu showed in 1991 that the normalized Ricci flow on it converges to a shrinking soliton, which is the metric that Theorem 14.4.20 predicts. Xu25 treats the material of this section.
