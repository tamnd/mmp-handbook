---
title: Higher rank finite generation
nodes: []
sources: [LXZ22, Xu25, BLX22, BJ20, Xu20, BHJ17, Fuj19, Li17]
reads_with: []
requires: [14.1, 14.2, 4.1, 9.5, P1.7, P1.13, P7.7]
level: research
kind: theorem
status: drafted
drafted_by: writer@claude-opus-5-5
reviewed_by: []
---
## Higher rank finite generation

### Statement

This section sets up filtrations of the anticanonical ring, their associated graded rings and their Rees algebras, and states the finite generation theorem of Liu, Xu and Zhuang for quasi-monomial valuations of any rational rank. The Rees algebra lemma is proved in full. The theorem of Liu, Xu and Zhuang is a black box from LXZ22, and its main consequence for this volume, that K-stability is the same as uniform K-stability, is deduced from it. The notation follows Chapters 1 and 2.

Throughout, $k$ is an algebraically closed field of characteristic $0$, and all varieties are over $k$.

**Definition 14.4.1 (log Fano pairs and the anticanonical ring).** A *log Fano pair* $(X, \Delta)$ is a normal projective variety $X$ of dimension $n$ with an effective $\mathbb{Q}$-divisor $\Delta$ such that $K_X + \Delta$ is $\mathbb{Q}$-Cartier, $-(K_X + \Delta)$ is ample and $(X, \Delta)$ is klt. Fix an integer $r \ge 1$ with $r(K_X + \Delta)$ Cartier. The *anticanonical ring* is
$$R = R(X, \Delta) = \bigoplus_{m \ge 0} R_m, \qquad R_m = H^0(X, -mr(K_X + \Delta)),$$
a finitely generated graded $k$-algebra and a domain. Write $N_m = \dim R_m$ and $V = (-(K_X + \Delta))^n$. For a valuation $v$ of $k(X)$ with centre on $X$, write $A_{X, \Delta}(v)$ for its log discrepancy, and
$$S_m(v) = \frac{1}{rmN_m} \sum_{\lambda} \lambda \dim \frac{\mathcal{F}_v^{\lambda} R_m}{\mathcal{F}_v^{> \lambda} R_m}, \qquad S(v) = \lim_{m \to \infty} S_m(v), \qquad \beta(v) = A_{X, \Delta}(v) - S(v),$$
with $\mathcal{F}_v$ the filtration of Definition 14.4.2. The *stability threshold* is $\delta(X, \Delta) = \inf_v A_{X, \Delta}(v) / S(v)$, over the nontrivial valuations with $A_{X, \Delta}(v) < \infty$. By the Fujita-Li criterion of Chapter 2, $(X, \Delta)$ is K-semistable if and only if $\delta(X, \Delta) \ge 1$, and K-stable if and only if $\beta(E) > 0$ for every prime divisor $E$ over $X$. It is *uniformly K-stable* if $\delta(X, \Delta) > 1$.

**Definition 14.4.2 (filtrations).** A *filtration* $\mathcal{F}$ of $R$ is a family of subspaces $\mathcal{F}^{\lambda} R_m \subseteq R_m$, for $m \ge 0$ and $\lambda \in \mathbb{R}$, such that:

1. it is decreasing, $\mathcal{F}^{\lambda'} R_m \subseteq \mathcal{F}^{\lambda} R_m$ for $\lambda \le \lambda'$, and left continuous, $\mathcal{F}^{\lambda} R_m = \bigcap_{\lambda' < \lambda} \mathcal{F}^{\lambda'} R_m$;
2. it is multiplicative, $\mathcal{F}^{\lambda} R_m \cdot \mathcal{F}^{\lambda'} R_{m'} \subseteq \mathcal{F}^{\lambda + \lambda'} R_{m + m'}$;
3. it is linearly bounded: $\mathcal{F}^0 R_m = R_m$, and there is $C > 0$ with $\mathcal{F}^{\lambda} R_m = 0$ for all $m$ and all $\lambda > Cm$.

It is a *$\mathbb{Z}$-filtration* if $\mathcal{F}^{\lambda} R_m = \mathcal{F}^{\lceil \lambda \rceil} R_m$ for all $\lambda$. Write $\mathcal{F}^{> \lambda} R_m = \bigcup_{\lambda' > \lambda} \mathcal{F}^{\lambda'} R_m$. For a valuation $v$ with centre on $X$ and $A_{X, \Delta}(v) < \infty$, the filtration $\mathcal{F}_v^{\lambda} R_m = \{ s \in R_m : v(s) \ge \lambda \}$ is a filtration in this sense, by Chapter 2; it is a $\mathbb{Z}$-filtration when $v = \operatorname{ord}_E$ for a prime divisor $E$ over $X$.

**Definition 14.4.3 (quasi-monomial valuations and rational rank).** Let $\pi \colon Y \to X$ be a proper birational morphism with $Y$ smooth, $E = E_1 + \dots + E_s$ a reduced divisor with simple normal crossings on $Y$, and $\eta$ the generic point of a component of $E_1 \cap \dots \cap E_s$. Choose local equations $y_1, \dots, y_s$ of $E_1, \dots, E_s$ at $\eta$. For $\alpha \in \mathbb{R}_{\ge 0}^s$, the *quasi-monomial valuation* $v_\alpha$ is
$$v_\alpha(f) = \min \{ \langle \alpha, \gamma \rangle : c_\gamma \ne 0 \}, \qquad f = \sum_{\gamma \in \mathbb{Z}_{\ge 0}^s} c_\gamma y^\gamma \in \widehat{\mathcal{O}}_{Y, \eta},$$
where the $c_\gamma$ are units or zero in a coefficient field of the completion. The set of the $v_\alpha$ is the cone $\operatorname{QM}_\eta(Y, E) \cong \mathbb{R}_{\ge 0}^s$. The *value group* of $v_\alpha$ is $\Gamma_\alpha = \mathbb{Z} \alpha_1 + \dots + \mathbb{Z} \alpha_s \subseteq \mathbb{R}$, and its *rational rank* $\operatorname{rk}(v_\alpha)$ is the rank of $\Gamma_\alpha$, the dimension of the $\mathbb{Q}$-span of $\alpha_1, \dots, \alpha_s$. The log discrepancy is linear on the cone:
$$A_{X, \Delta}(v_\alpha) = \sum_{i = 1}^s \alpha_i A_{X, \Delta}(E_i).$$
For $\alpha$ a primitive integer vector, $v_\alpha$ is the valuation of a prime divisor over $X$, the exceptional divisor of the weighted blow-up of Example 4.1.17 at $\eta$, and for $\alpha$ a rational vector $v_\alpha$ is a positive rational multiple of such a divisorial valuation.

**Definition 14.4.4 (the associated graded ring).** For a filtration $\mathcal{F}$ of $R$, the *associated graded ring* is
$$\operatorname{gr}_{\mathcal{F}} R = \bigoplus_{m \ge 0} \bigoplus_{\lambda \in \mathbb{R}} \operatorname{gr}^{\lambda}_{\mathcal{F}} R_m, \qquad \operatorname{gr}^{\lambda}_{\mathcal{F}} R_m = \mathcal{F}^{\lambda} R_m / \mathcal{F}^{> \lambda} R_m,$$
with the product induced by that of $R$, which is well defined by multiplicativity. For $\mathcal{F} = \mathcal{F}_v$ write $\operatorname{gr}_v R$. When $v$ is quasi-monomial, $v(s) \in \Gamma_v$ for $s \neq 0$, so $\operatorname{gr}_v R$ is graded by $\mathbb{Z}_{\ge 0} \times \Gamma_v$, a group of rank $1 + \operatorname{rk}(v)$. The valuation $v$ is *dreamy*, or has finitely generated associated graded ring, if $\operatorname{gr}_v R$ is a finitely generated $k$-algebra.

**Lemma 14.4.5 (the Rees algebra).** Let $\mathcal{F}$ be a $\mathbb{Z}$-filtration of $R$ and
$$\mathcal{R} = \bigoplus_{m \ge 0} \bigoplus_{\lambda \in \mathbb{Z}} \mathcal{F}^{\lambda} R_m \, t^{-\lambda} \subseteq R[t, t^{-1}]$$
its *Rees algebra*, a $k[t]$-algebra.

1. $\mathcal{R}$ is flat over $k[t]$, $\mathcal{R}[t^{-1}] = R[t, t^{-1}]$, and $\mathcal{R} / t \mathcal{R} \cong \operatorname{gr}_{\mathcal{F}} R$.
2. $\mathcal{R}$ is a finitely generated $k$-algebra if and only if $\operatorname{gr}_{\mathcal{F}} R$ is.
3. If they are finitely generated, then $\mathcal{X} = \operatorname{Proj}_{\mathbb{A}^1} \mathcal{R}$, for the grading by $m$, is projective and flat over $\mathbb{A}^1 = \operatorname{Spec} k[t]$, the grading by $\lambda$ gives an action of $\mathbb{G}_m$ on $\mathcal{X}$ over the scaling action on $\mathbb{A}^1$, the fibre over $1$ is $X$, and the fibre over $0$ is $\operatorname{Proj} \operatorname{gr}_{\mathcal{F}} R$. With $\mathcal{O}_{\mathcal{X}}(1)$ as polarization, $\mathcal{X}$ is a test configuration of $(X, -r(K_X + \Delta))$ in the sense of Chapter 1.

Lean: not yet in Lean.

**Definition 14.4.6 (lc places of special complements).** Let $(X, \Delta)$ be a log Fano pair. A *$\mathbb{Q}$-complement* of $(X, \Delta)$ is an effective $\mathbb{Q}$-divisor $\Gamma$ with $(X, \Delta + \Gamma)$ lc and $K_X + \Delta + \Gamma \sim_{\mathbb{Q}} 0$. A valuation $v$ is an *lc place* of $\Gamma$ if $A_{X, \Delta + \Gamma}(v) = 0$. Let $\pi \colon (Y, E) \to X$ be a log smooth model as in Definition 14.4.3, with $E$ the reduced divisor. The complement $\Gamma$ is *special* with respect to $(Y, E)$ if $\pi^{-1}_* \Gamma \ge G$ for an effective ample $\mathbb{Q}$-divisor $G$ on $Y$ whose support contains no stratum of $E$. A valuation is an *lc place of a special complement* if it lies in $\operatorname{QM}_\eta(Y, E)$ for such a $(Y, E)$ and a stratum $\eta$, and is an lc place of a $\mathbb{Q}$-complement that is special with respect to $(Y, E)$.

**Theorem 14.4.7 (higher rank finite generation; Liu, Xu and Zhuang; cited).** Let $(X, \Delta)$ be a log Fano pair and $v$ a quasi-monomial valuation that is an lc place of a special $\mathbb{Q}$-complement. Then $\operatorname{gr}_v R$ is a finitely generated $k$-algebra (LXZ22, Theorem 4.2; Xu25).

Lean: not yet in Lean.

**Theorem 14.4.8 (valuations computing the stability threshold; cited).** Let $(X, \Delta)$ be a log Fano pair of dimension $n$.

1. There is a valuation $v$ with $A_{X, \Delta}(v) = \delta(X, \Delta) S(v)$, that is, a valuation that *computes* $\delta(X, \Delta)$ (BJ20).
2. If $\delta(X, \Delta) < \frac{n + 1}{n}$, then every valuation that computes $\delta(X, \Delta)$ is quasi-monomial and is an lc place of a $\mathbb{Q}$-complement (BLX22, Xu20), and in fact of a special $\mathbb{Q}$-complement (LXZ22).

Lean: not yet in Lean.

**Corollary 14.4.9 (finite generation for minimizers).** Let $(X, \Delta)$ be a log Fano pair of dimension $n$ with $\delta(X, \Delta) < \frac{n + 1}{n}$, and $v$ a valuation that computes $\delta(X, \Delta)$. Then $\operatorname{gr}_v R$ is finitely generated.

Lean: not yet in Lean.

**Lemma 14.4.10 (a cone with a constant graded ring; cited).** Let $v = v_\alpha \in \operatorname{QM}_\eta(Y, E)$ with $\alpha \in \mathbb{R}_{> 0}^s$, and let $W \subseteq \mathbb{R}^s$ be the smallest linear subspace defined over $\mathbb{Q}$ that contains $\alpha$, so that $\dim W = \operatorname{rk}(v)$. If $\operatorname{gr}_v R$ is finitely generated, there is an open convex neighbourhood $\sigma$ of $\alpha$ in $W \cap \mathbb{R}_{> 0}^s$ such that for every $\alpha' \in \sigma$:

1. there are homogeneous $f_1, \dots, f_N \in R$ whose initial forms generate both $\operatorname{gr}_v R$ and $\operatorname{gr}_{v_{\alpha'}} R$, and $\operatorname{gr}_{v_{\alpha'}} R \cong \operatorname{gr}_v R$ as $k$-algebras, by an isomorphism that matches the $m$-gradings and sends the initial form of each $f_i$ for $v$ to its initial form for $v_{\alpha'}$;
2. $S(v_{\alpha'})$ is the restriction to $\sigma$ of a linear function of $\alpha'$.

In particular $\beta$ is linear on $\sigma$ (LXZ22, Section 2; Xu25).

Lean: not yet in Lean.

**Theorem 14.4.11 (the degeneration of a minimizer; Liu, Xu and Zhuang; cited).** Let $(X, \Delta)$ be a log Fano pair with $\delta = \delta(X, \Delta) \le 1$, and $v$ a valuation that computes $\delta$. Then $\operatorname{gr}_v R$ is finitely generated, $X_0 = \operatorname{Proj} \operatorname{gr}_v R$ with the degeneration $\Delta_0$ of $\Delta$ is a log Fano pair with an action of a torus of dimension $\operatorname{rk}(v)$, and $\delta(X_0, \Delta_0) = \delta$. If $\delta < 1$, then $\delta$ is also computed by a divisorial valuation, and $\delta \in \mathbb{Q}$ (LXZ22; Xu25).

Lean: not yet in Lean.

**Corollary 14.4.12 (K-stability is uniform K-stability; Liu, Xu and Zhuang).** A log Fano pair is K-stable if and only if it is uniformly K-stable.

Lean: not yet in Lean.

### Proof in words

Finite generation is the bridge between valuations and degenerations. A valuation $v$ gives a filtration of $R$; when $v$ is divisorial and the filtration has a finitely generated graded ring, the Rees algebra of Lemma 14.4.5 is a test configuration whose central fibre is $\operatorname{Proj} \operatorname{gr}_v R$. When $v$ is quasi-monomial of higher rank, the same ring is graded by a group of rank $1 + \operatorname{rk}(v)$, and the central fibre carries a torus action; the divisorial valuations near $v$ in the cone of Lemma 14.4.10 give one-parameter subgroups of that torus and test configurations with the same central fibre.

The proof of Theorem 14.4.7 in LXZ22 is long, and here it is only outlined. The lc places of a special complement $\Gamma$ in $\operatorname{QM}_\eta(Y, E)$ form a simplex of valuations. For a rational point of the simplex, the valuation is divisorial, and the extraction of its divisor by the minimal model program of Volume 9 together with the ampleness of $G$ shows that its associated graded ring is finitely generated. The difficulty is that the irrational points are not limits of a single finitely generated situation. Liu, Xu and Zhuang show that the graded ring of an irrational point $v$ is the graded ring of a divisorial valuation on a degeneration, after a sequence of degenerations of $(X, \Delta + \Gamma)$ along rational points of the simplex. Each step keeps a special complement, and the ampleness of $G$ makes the relevant adjoint rings finitely generated by Theorem 9.5.6. The boundedness of complements of Theorem 12.3.18 bounds the denominators that appear. Theorem 14.4.8 supplies the input: a minimizer of $A/S$ below $\frac{n + 1}{n}$ is an lc place of a complement, and the special property is gained by a perturbation of the complement that the inequality $\delta < \frac{n + 1}{n}$ allows.

Corollary 14.4.12 follows from these results with a convexity argument. A K-stable pair with $\delta = 1$ would have a minimizer $v$ with $\beta(v) = 0$. On the cone of Lemma 14.4.10 the function $\beta$ is linear, nonnegative and zero at an interior point, so it is zero on the cone, and a rational point of the cone is a divisor $F$ with $\beta(F) = 0$, which K-stability forbids.

### Examples

**Example 14.4.13 (a valuation of rational rank two on $\mathbb{P}^2$).** Let $X = \mathbb{P}^2$, $\Delta = 0$, $r = 1$, so $R_m = k[x, y, z]_{3m}$. Let $p = [0 : 0 : 1]$ with affine coordinates $u = x/z$, $w = y/z$, and let $v$ be the monomial valuation with weights $(1, \sqrt{2})$ in $(u, w)$, so $v(F) = \min \{ i + \sqrt{2} j \}$ over the monomials $x^i y^j z^{3m - i - j}$ of a form $F$ of degree $3m$. Its value group is $\mathbb{Z} + \mathbb{Z} \sqrt{2}$, of rank $2$. As $1$ and $\sqrt{2}$ are linearly independent over $\mathbb{Q}$, distinct pairs $(i, j)$ have distinct values $i + \sqrt{2} j$. So every nonzero form has a unique monomial of smallest value, its initial form, and each $\operatorname{gr}^{\lambda}_v R_m$ is zero or one-dimensional, spanned by the class of a monomial. The initial form of a product is the product of the initial forms (Example P1.7.9). So the map that sends the class of $x^i y^j z^{3m - i - j}$ to the monomial itself is an isomorphism of rings from $\operatorname{gr}_v R$ to the Veronese ring $\bigoplus_m k[x, y, z]_{3m}$. Hence $\operatorname{gr}_v R$ is finitely generated, $X_0 = \mathbb{P}^2$, and the grading by $\Gamma_v \cong \mathbb{Z}^2$ is the action of the torus $\mathbb{G}_m^2$ of $\mathbb{P}^2$. The valuation $v$ is an lc place of the complement $\Gamma = \{xyz = 0\}$, since $A_{\mathbb{P}^2}(v) = 1 + \sqrt{2} = v(u) + v(w)$ is the order of $\Gamma$ along $v$.

**Example 14.4.14 (the blow-up of a point gives a product test configuration).** In Example 14.4.13 take the weights $(1, 1)$, so $v = \operatorname{ord}_p = \operatorname{ord}_E$ with $E$ the exceptional curve of $\operatorname{Bl}_p \mathbb{P}^2$. Then $\mathcal{F}^{\lambda} R_m$ is the space of forms of degree $3m$ in the ideal $(x, y)^{\lambda}$, spanned by the monomials with $i + j \ge \lambda$. Put $X' = x t^{-1}$ and $Y' = y t^{-1}$. A monomial $x^i y^j z^k t^{-\lambda}$ with $\lambda \le i + j$ is $X'^i Y'^j z^k t^{i + j - \lambda}$, so the Rees algebra is
$$\mathcal{R} = \Big( \bigoplus_m k[X', Y', z]_{3m} \Big) [t],$$
and $\mathcal{X} = \mathbb{P}^2 \times \mathbb{A}^1$ with $\mathbb{G}_m$ acting on $\mathbb{P}^2$ by $s \cdot [X' : Y' : z] = [s X' : s Y' : z]$. This is a product test configuration. Its valuation has $A_{\mathbb{P}^2}(E) = 2$, and on $\operatorname{Bl}_p \mathbb{P}^2$ the class $3H - tE = (3 - t) H + t (H - E)$ is nef for $0 \le t \le 3$, while $(3H - tE) \cdot (H - E) = 3 - t < 0$ with $H - E$ nef shows that it is not pseudo-effective for $t > 3$. By Theorem P7.7.7,
$$S(E) = \frac{1}{9} \int_0^3 (9 - t^2) \, dt = \frac{1}{9} (27 - 9) = 2,$$
so $\beta(E) = 0$, as it must be for a product test configuration of the K-polystable plane.

**Example 14.4.15 (the toric valuations of $\mathbb{P}^2$).** In Example 14.4.13 take any weights $(a, b) \in \mathbb{R}_{\ge 0}^2 \setminus \{0\}$. The monomials of degree $3m$ form a basis of $R_m$ adapted to $\mathcal{F}_v$, since $F \in \mathcal{F}_v^{\lambda} R_m$ if and only if every monomial of $F$ has value at least $\lambda$. So $\sum_{\lambda} \lambda \dim \operatorname{gr}^{\lambda}_v R_m = \sum (a i + b j)$, over $i + j \le 3m$. With $N = 3m$,
$$\sum_{i + j \le N} i = \sum_{i = 0}^{N} i (N + 1 - i) = \binom{N + 2}{3}, \qquad N_m = \binom{N + 2}{2},$$
so the mean of $i$ is $N/3 = m$, and the same holds for $j$. Hence $S_m(v) = (am + bm)/m = a + b$ for every $m$, and $S(v) = a + b = A_{\mathbb{P}^2}(v)$. The function $\beta$ is identically zero on the cone $\operatorname{QM}_p(\mathbb{P}^2, \{x = 0\} + \{y = 0\})$, in agreement with Lemma 14.4.10, and with $(a, b) = (1, 1)$ it recovers Example 14.4.14.

### Proof

*Proof of Lemma 14.4.5.* (1) The ring $R[t, t^{-1}]$ is a domain, so its subring $\mathcal{R}$ is torsion free over the principal ideal domain $k[t]$, hence flat. For $s \in R_m$ and $j \in \mathbb{Z}$, $s \in \mathcal{F}^0 R_m$ gives $s t^0 \in \mathcal{R}$ and $s t^j = t^j \cdot s t^0 \in \mathcal{R}[t^{-1}]$, so $\mathcal{R}[t^{-1}] = R[t, t^{-1}]$. Write $\mathcal{R}_{m, \lambda} = \mathcal{F}^{\lambda} R_m t^{-\lambda}$. Multiplication by $t$ maps $\mathcal{R}_{m, \lambda + 1}$ onto $\mathcal{F}^{\lambda + 1} R_m t^{-\lambda} \subseteq \mathcal{R}_{m, \lambda}$, so
$$(\mathcal{R} / t \mathcal{R})_{m, \lambda} = \mathcal{F}^{\lambda} R_m / \mathcal{F}^{\lambda + 1} R_m = \operatorname{gr}^{\lambda}_{\mathcal{F}} R_m,$$
since $\mathcal{F}^{> \lambda} = \mathcal{F}^{\lambda + 1}$ for a $\mathbb{Z}$-filtration. The products agree, so $\mathcal{R} / t \mathcal{R} \cong \operatorname{gr}_{\mathcal{F}} R$.

(2) If $\mathcal{R}$ is finitely generated, so is its quotient $\operatorname{gr}_{\mathcal{F}} R$. Conversely, let $\bar g_1, \dots, \bar g_N$ be bihomogeneous generators of $\operatorname{gr}_{\mathcal{F}} R$, with lifts $g_i \in \mathcal{R}_{m_i, \lambda_i}$, and let $S \subseteq \mathcal{R}$ be the subalgebra generated by $t, g_1, \dots, g_N$. Fix $m$. By linear boundedness $\mathcal{R}_{m, \lambda} = 0$ for $\lambda > Cm$. Suppose $\mathcal{R}_{m, \lambda + 1} \subseteq S$, and let $f \in \mathcal{R}_{m, \lambda}$ with $\lambda \ge 0$. Its class in $\operatorname{gr}$ is $P(\bar g_1, \dots, \bar g_N)$ for a polynomial $P$ whose monomials have bidegree $(m, \lambda)$. Then $f - P(g_1, \dots, g_N) \in (t \mathcal{R})_{m, \lambda} = t \mathcal{R}_{m, \lambda + 1} \subseteq S$, so $f \in S$. Descending induction gives $\mathcal{R}_{m, \lambda} \subseteq S$ for $\lambda \ge 0$. For $\lambda < 0$, $\mathcal{F}^{\lambda} R_m = R_m$ and $\mathcal{R}_{m, \lambda} = t^{-\lambda} \mathcal{R}_{m, 0} \subseteq S$. So $S = \mathcal{R}$.

(3) The degree zero part for the $m$-grading is $\bigoplus_{\lambda} \mathcal{F}^{\lambda} R_0 t^{-\lambda} = k[t]$, since $R_0 = k$, $\mathcal{F}^{\lambda} R_0 = k$ for $\lambda \le 0$ and $\mathcal{F}^{\lambda} R_0 = 0$ for $\lambda > C \cdot 0$. So $\mathcal{X}$ is projective over $\mathbb{A}^1$. For a homogeneous $f$ of positive degree, the ring $\mathcal{R}_{(f)}$ is a direct summand of the flat $k[t]$-module $\mathcal{R}_f$, so it is flat, and $\mathcal{X}$ is flat over $\mathbb{A}^1$. The $\lambda$-grading is a $\mathbb{G}_m$-action on $\mathcal{R}$ for which $t$ is homogeneous, so it acts on $\mathcal{X}$ over a scaling action on $\mathbb{A}^1$. Since $\operatorname{Proj}$ commutes with base change, the fibre over $1$ is $\operatorname{Proj} \mathcal{R} / (t - 1) = \operatorname{Proj} R[t, t^{-1}] / (t - 1) = \operatorname{Proj} R = X$, and the fibre over $0$ is $\operatorname{Proj} \operatorname{gr}_{\mathcal{F}} R$ by (1). The sheaf $\mathcal{O}_{\mathcal{X}}(1)$ restricts to $\mathcal{O}_X(1) = -r(K_X + \Delta)$ on the fibre over $1$, as a $\mathbb{Q}$-line bundle when $\mathcal{R}$ is not generated in degree $1$. $\square$

*Proof of Corollary 14.4.9.* By Theorem 14.4.8(2), $v$ is quasi-monomial and an lc place of a special $\mathbb{Q}$-complement, and Theorem 14.4.7 applies. $\square$

*Outline of the proof of Lemma 14.4.10.* The linearity of $A_{X, \Delta}$ is Definition 14.4.3. Let $f_1, \dots, f_N$ be homogeneous elements of $R$ whose initial forms generate $\operatorname{gr}_v R$. The initial form of $f_i$ for $v_{\alpha'}$ is the sum of the terms of $f_i$ in the coordinates $y$ of smallest $\alpha'$-value. Only finitely many exponents $\gamma$ have $\langle \alpha, \gamma \rangle$ below a given bound, since $\alpha \in \mathbb{R}_{> 0}^s$. If $\langle \alpha, \gamma \rangle = \langle \alpha, \gamma' \rangle$, then $\alpha$ lies in the rational hyperplane orthogonal to $\gamma - \gamma'$, which then contains $W$, so $\langle \alpha', \gamma \rangle = \langle \alpha', \gamma' \rangle$ for all $\alpha' \in W$. Strict inequalities persist near $\alpha$. So for $\alpha'$ near $\alpha$ in $W$ the initial forms of the $f_i$ for $v_{\alpha'}$ and for $v$ are the same. So the $f_i$ have the same initial forms for $v_{\alpha'}$, and LXZ22 shows that they generate $\operatorname{gr}_{v_{\alpha'}} R$ with the same relations, after shrinking the neighbourhood. A basis of $R_m$ whose initial forms are weight vectors for the torus of $\operatorname{gr}_v R$ is then adapted to every $v_{\alpha'}$, with $v_{\alpha'}(s) = \langle \alpha', \gamma(s) \rangle$ for a fixed exponent $\gamma(s)$. Hence $S_m(v_{\alpha'})$ is linear in $\alpha'$, and so is the limit $S$. The complete argument is LXZ22, Section 2. $\square$

*Proof of Corollary 14.4.12.* If $\delta(X, \Delta) > 1$, then $A(E) > S(E)$ for every divisor $E$ over $X$, so $(X, \Delta)$ is K-stable by the Fujita-Li criterion. Conversely let $(X, \Delta)$ be K-stable. It is K-semistable, so $\delta(X, \Delta) \ge 1$ and $\beta(w) \ge 0$ for every valuation $w$ with $A(w) < \infty$. Suppose $\delta(X, \Delta) = 1$. By Theorem 14.4.8 there is a valuation $v$ that computes $\delta$, and as $1 < \frac{n + 1}{n}$ it is quasi-monomial, $v = v_\alpha$, with $\beta(v) = 0$; after removing the components $E_i$ with $\alpha_i = 0$, $\alpha \in \mathbb{R}_{> 0}^s$. By Corollary 14.4.9, $\operatorname{gr}_v R$ is finitely generated, and Lemma 14.4.10 gives a neighbourhood $\sigma$ of $\alpha$ in $W$ on which $\beta$ is linear. A linear function that is nonnegative on the open convex set $\sigma$ and zero at the point $\alpha$ of $\sigma$ is zero on $\sigma$. As $W$ is defined over $\mathbb{Q}$, the rational points are dense in $W$, so $\sigma$ contains a rational vector $\alpha'$. By Definition 14.4.3, $v_{\alpha'} = c \operatorname{ord}_F$ for a prime divisor $F$ over $X$ and $c \in \mathbb{Q}_{> 0}$, and $\beta(F) = c^{-1} \beta(v_{\alpha'}) = 0$, since $A$ and $S$ are homogeneous of degree one. This contradicts K-stability. So $\delta(X, \Delta) > 1$. $\square$

The rationality in Theorem 14.4.11 has an elementary part. If $\delta$ is computed by a divisor $E$ with $\operatorname{gr}_E R$ finitely generated, then the Rees algebra is finitely generated by Lemma 14.4.5, and $m \mapsto \sum_{\lambda} \lambda \dim \operatorname{gr}^{\lambda}_E R_m$ and $m \mapsto N_m$ are quasi-polynomials of degrees $n + 1$ and $n$ for large $m$, from the Hilbert functions of the bigraded algebra. Their leading coefficients are rational, so $S(E) \in \mathbb{Q}$, and $\delta = A(E)/S(E) \in \mathbb{Q}$.

### Exercises

1. (A) Let $X = \mathbb{P}^1$, $\Delta = 0$, $r = 1$, and $v = \operatorname{ord}_0$ for $0 = [0 : 1]$. Write down $\mathcal{F}_v^{\lambda} R_m \subseteq k[x, y]_{2m}$, the ring $\operatorname{gr}_v R$ and the Rees algebra, and identify the test configuration of Lemma 14.4.5.
2. (A) In Example 14.4.13, show that $\operatorname{gr}^{\lambda}_v R_m \ne 0$ if and only if $\lambda = i + \sqrt{2} j$ with $i, j \ge 0$ and $i + j \le 3m$, and count the nonzero pieces of $\operatorname{gr}_v R_m$.
3. (B) Let $X = \mathbb{P}^1 \times \mathbb{P}^1$ and $v$ the monomial valuation with weights $(a, b)$ at a torus fixed point. Show that $S_m(v) = a + b$ for every $m$, and conclude that $\beta(v) = 0$.
4. (B) Let $\mathcal{F}$ be a $\mathbb{Z}$-filtration of $R$ whose graded ring is generated by its pieces of degree $m = 1$. Show that the Rees algebra is generated over $k[t]$ by $\mathcal{R}_{1, \lambda}$ for $0 \le \lambda \le C$.
5. (B) Let $X = \mathbb{P}^2$ and $E$ a line. Compute $\mathcal{F}_E$, show that $\operatorname{gr}_E R$ is finitely generated, find the central fibre of the test configuration of Lemma 14.4.5, and check that $\beta(E) = 0$.
6. (C) In Example 14.4.13, let $q \in \mathbb{Q}_{> 0}$ and $v_q$ the valuation with weights $(1, q)$. Show that $\operatorname{gr}_{v_q} R$ and $\operatorname{gr}_v R$ are isomorphic rings, and find a form $F$ whose initial forms for $v$ and for $v_q$ are not matched by this isomorphism. Explain why this agrees with Lemma 14.4.10, which only matches the initial forms of generators. Hint: compute $W$ for $\alpha = (1, \sqrt{2})$.

### Lean

The statements of this section are not in Lean, and the map of the project has no node for finite generation in K-stability.

### Notes and history

Filtrations of the section ring and their relation to test configurations are due to Witt Nyström and to Székelyhidi, and the dictionary between finitely generated $\mathbb{Z}$-filtrations and test configurations used here is in BHJ17. The valuative description of K-stability is due to Fujita (Fuj19) and Li (Li17), and the existence of minimizers of $A/S$ to Blum and Jonsson (BJ20). Blum, Liu and Xu (BLX22) and Xu (Xu20) proved that minimizers below $\frac{n + 1}{n}$ are lc places of complements and so quasi-monomial. The finite generation of Theorem 14.4.7 is the main theorem of Liu, Xu and Zhuang (LXZ22), which also gives Corollary 14.4.12 and the properness and projectivity of K-moduli of Chapter 5. Xu25 gives a full account.
