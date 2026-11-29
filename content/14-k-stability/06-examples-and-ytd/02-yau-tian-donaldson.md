---
title: The Yau-Tian-Donaldson theorem
nodes: []
sources: [CDS15, Tia15, Ber16, LTW21, Li22, LXZ22, Mat57, Tia90, Tia97, WZ04, Tro91, LT92]
reads_with: []
requires: [14.1, 14.2, 14.4, 14.5]
level: research
kind: theorem
status: drafted
drafted_by: writer@claude-opus-5-5
reviewed_by: []
---
## The Yau-Tian-Donaldson theorem

### Statement

K-stability was introduced as the algebraic condition for the existence of a Kähler-Einstein metric on a Fano manifold. This section states the Yau-Tian-Donaldson theorem, which says that the two conditions agree, first for smooth Fano manifolds after Chen, Donaldson and Sun and Tian, then for log Fano pairs. The theorem is a black box in this volume: its proof is analytic. The section uses it to translate the algebraic results of the volume into statements about metrics, and checks the translation on the projective line, where spherical metrics with cone points are classical, and on del Pezzo surfaces, where Matsushima's theorem gives an obstruction. The ground field is $\mathbb{C}$.

**Definition 14.6.9 (Kähler-Einstein metrics).** Let $X$ be a Fano manifold. A *Kähler-Einstein metric* on $X$ is a Kähler form $\omega$ in the class $2\pi c_1(X)$ with $\operatorname{Ric}(\omega) = \omega$. Let $(X, \Delta)$ be a log Fano pair. A *Kähler-Einstein metric* on $(X, \Delta)$ is a closed positive $(1, 1)$-current $\omega$ in $2\pi c_1(-(K_X + \Delta))$ with continuous local potentials that is a smooth Kähler form on $X_{\mathrm{reg}} \setminus \operatorname{Supp} \Delta$ with $\operatorname{Ric}(\omega) = \omega$ there, and with $\operatorname{Ric}(\omega) = \omega + 2\pi [\Delta]$ as currents on $X_{\mathrm{reg}}$. Along a smooth point of a component of $\Delta$ with coefficient $c$, such a metric has a cone singularity of angle $2\pi(1 - c)$.

**Theorem 14.6.10 (Yau-Tian-Donaldson; Chen, Donaldson and Sun; Tian; cited).** A Fano manifold $X$ has a Kähler-Einstein metric if and only if $X$ is K-polystable. The implication from K-polystability to the metric is CDS15 and Tia15, and the converse is Ber16, after Tian (Tia97) and Donaldson.

Lean: not yet in Lean.

**Theorem 14.6.11 (the Yau-Tian-Donaldson theorem for log Fano pairs; cited).** A log Fano pair $(X, \Delta)$ over $\mathbb{C}$ has a Kähler-Einstein metric if and only if it is K-polystable. The implication from the metric to K-polystability is Ber16. The converse is Li22, and Li, Tian and Wang (LTW21), for pairs that are reduced uniformly K-stable, and LXZ22 proves that K-polystable pairs are reduced uniformly K-stable, which is the higher rank analogue of Corollary 14.4.12.

Lean: not yet in Lean.

**Theorem 14.6.12 (Matsushima; cited).** If a Fano manifold $X$ has a Kähler-Einstein metric, then $\operatorname{Aut}(X)$ is a reductive linear algebraic group: it is the complexification of the isometry group of the metric (Mat57).

Lean: not yet in Lean.

**Proposition 14.6.13 (the plane blown up at two points).** Let $X = \operatorname{Bl}_{p, q} \mathbb{P}^2$ with $p = [1 : 0 : 0]$ and $q = [0 : 1 : 0]$. Then $\operatorname{Aut}^0(X)$ is the image in $\operatorname{PGL}_3$ of the group of matrices
$$\begin{pmatrix} a & 0 & u \\ 0 & b & v \\ 0 & 0 & c \end{pmatrix}, \qquad abc \ne 0,$$
and its unipotent radical is the image of the subgroup $a = b = c = 1$, isomorphic to $\mathbb{G}_a^2$. So $X$ is not K-polystable and has no Kähler-Einstein metric.

Lean: not yet in Lean.

**Theorem 14.6.14 (Kähler-Einstein del Pezzo surfaces; Tian; cited).** A smooth del Pezzo surface has a Kähler-Einstein metric if and only if it is not $\operatorname{Bl}_p \mathbb{P}^2$ or $\operatorname{Bl}_{p, q} \mathbb{P}^2$ (Tia90). By Theorem 14.6.10, these two surfaces are the only K-unstable smooth del Pezzo surfaces, in agreement with the computations of $\delta$ in Chapter 2.

Lean: not yet in Lean.

**Theorem 14.6.15 (spherical metrics with cone points; Troyanov; Luo and Tian; cited).** Let $p_1, \dots, p_m$ be distinct points of $\mathbb{P}^1$ with $m \ge 3$ and $c_i \in (0, 1)$. There is a metric of constant curvature $1$ on $\mathbb{P}^1$ with cone angle $2\pi(1 - c_i)$ at $p_i$, smooth elsewhere and compatible with the complex structure, if and only if $c_i < \sum_{j \ne i} c_j$ for every $i$ and $\sum_i c_i < 2$, and it is then unique (Tro91; LT92). For $m = 2$ such a metric exists if and only if $c_1 = c_2$, and for $m = 1$ it does not exist.

Lean: not yet in Lean.

**Corollary 14.6.16 (the theorem on the line).** Let $\Delta = \sum_i c_i p_i$ on $\mathbb{P}^1$ with distinct points, $c_i \in (0, 1)$ and $c = \sum_i c_i < 2$. Then $(\mathbb{P}^1, \Delta)$ has a Kähler-Einstein metric if and only if it is K-polystable, in agreement with Theorem 14.6.11.

Lean: not yet in Lean.

### Proof in words

The direction from metrics to stability is the older one. A Kähler-Einstein metric is a critical point of the Ding functional on the space of Kähler potentials, which is convex along geodesics, and a test configuration gives a geodesic ray whose slope at infinity is the Ding invariant, a lower bound of the Donaldson-Futaki invariant. Convexity forces the slope to be nonnegative, and zero only for product test configurations. Berman proved this in the singular setting.

The direction from stability to metrics was proved by Chen, Donaldson and Sun through metrics with cone singularities along a smooth anticanonical divisor: one deforms the cone angle from a small value, where a metric exists, to $2\pi$, and K-stability rules out the Gromov-Hausdorff limits that could stop the deformation. Tian gave an independent proof. For singular pairs, the variational approach of Berman, Boucksom and Jonsson and its extension by Li reduce existence to uniform K-stability modulo the automorphism group, and Liu, Xu and Zhuang show that K-polystability implies it, by finite generation. In this form the algebraic theorems of the volume, finite generation above all, are part of the proof of the analytic theorem.

The two examples of the theory are the projective line and the del Pezzo surfaces. On the line, a Kähler-Einstein metric on $(\mathbb{P}^1, \Delta)$ is a spherical metric with cone angles $2\pi(1 - c_i)$, and the classical condition of Troyanov and of Luo and Tian is the inequality $c_i < c/2$ of Proposition 14.4.29. For surfaces, the automorphism groups of the planes blown up at one or two points are not reductive, and Matsushima's theorem excludes a metric.

### Examples

**Example 14.6.17 (the Fubini-Study metric).** On $\mathbb{P}^n$ let $\omega_{\mathrm{FS}} = i \partial \bar\partial \log(|z_0|^2 + \dots + |z_n|^2)$, a Kähler form in $2\pi c_1(\mathcal{O}(1))$. It is invariant under $\operatorname{U}(n + 1)$, which acts transitively on $\mathbb{P}^n$ with stabilizer $\operatorname{U}(1) \times \operatorname{U}(n)$ acting irreducibly on the tangent space, so its Ricci form is a constant multiple of $\omega_{\mathrm{FS}}$, and the multiple is $n + 1$ since $\operatorname{Ric}(\omega_{\mathrm{FS}}) \in 2\pi c_1(X) = 2\pi(n + 1) c_1(\mathcal{O}(1))$. The Ricci form does not change when the metric is scaled, so $\omega = (n + 1) \omega_{\mathrm{FS}} \in 2\pi c_1(X)$ has $\operatorname{Ric}(\omega) = \omega$. By Theorem 14.6.10, $\mathbb{P}^n$ is K-polystable; for $n = 2$ this is the K-stability of $\mathbb{P}^2$ of Chapter 2 seen from the metric side, as $\operatorname{Aut}(\mathbb{P}^2) = \operatorname{PGL}_3$ is reductive.

**Example 14.6.18 (the plane blown up at a point).** By Proposition 14.5.18, $\operatorname{Aut}(\operatorname{Bl}_p \mathbb{P}^2)$ is not reductive, so $\operatorname{Bl}_p \mathbb{P}^2$ has no Kähler-Einstein metric by Theorem 14.6.12. It does have a Kähler-Ricci soliton, a Kähler form $\omega$ with $\operatorname{Ric}(\omega) - \omega = L_{\xi} \omega$ for a holomorphic vector field $\xi$, by the theorem of Wang and Zhu for toric Fano manifolds (WZ04). This is the metric that Theorem 14.4.20 predicts. The degeneration of Example 14.4.23 is a product one, so the soliton lives on $\operatorname{Bl}_p \mathbb{P}^2$ itself, and $\xi$ generates the one-parameter subgroup of the torus that fixes $E$ pointwise, scaled by the minimizer $s_0$ of the H-invariant.

**Example 14.6.19 (footballs and teardrops).** Let $q \ge 2$ be an integer, $b = 1 - \frac1q$, and $\Delta = b(0 + \infty)$. The map $z \mapsto z^q$ identifies $\mathbb{P}^1 / \mu_q$ with $\mathbb{P}^1$, branched at $0$ and $\infty$ with ramification index $q$, and the round metric of curvature $1$ on the source is invariant under the rotations $z \mapsto \zeta z$, so it descends to a metric of curvature $1$ on the target with cone angle $2\pi/q = 2\pi(1 - b)$ at $0$ and $\infty$. This is the football, a Kähler-Einstein metric on $(\mathbb{P}^1, b(0 + \infty))$, which is K-polystable by Proposition 14.4.29. Its area is $4\pi/q = 2\pi(2 - 2b)$, as Gauss-Bonnet requires. The teardrop $(\mathbb{P}^1, a \cdot 0)$ has no such metric by Theorem 14.6.15, and it is K-unstable by Example 14.4.32; its canonical metric is the soliton of Example 14.4.22.

### Proof

*Proof of Proposition 14.6.13.* The surface $X$ has exactly three $(-1)$-curves: the exceptional curves $E_p$ and $E_q$ and the strict transform of the line through $p$ and $q$. The connected group $\operatorname{Aut}^0(X)$ permutes this finite set, so it fixes each of them, and it descends to a connected group of automorphisms of $\mathbb{P}^2$ that fix $p$ and $q$. Conversely an automorphism of $\mathbb{P}^2$ that fixes $p$ and $q$ lifts to $X$. A matrix $g$ fixes $p$ and $q$ if and only if its first two columns are multiples of $e_1$ and $e_2$, which is the stated form; this group is connected, as an open subset of an affine space, and so it maps onto $\operatorname{Aut}^0(X)$. Its product rule shows that $g \mapsto (a, b, c)$ is a homomorphism onto the diagonal torus with kernel $U = \{a = b = c = 1\} \cong \mathbb{G}_a^2$, a connected unipotent normal subgroup that meets the scalars trivially. The quotient is a torus, so the image of $U$ is the unipotent radical, and it is nontrivial. So $\operatorname{Aut}^0(X)$ is not reductive. By Theorem 14.5.17, $X$ is not K-polystable, and by Theorem 14.6.12 it has no Kähler-Einstein metric. $\square$

*Proof of Corollary 14.6.16.* If $\Delta = 0$, then $\mathbb{P}^1$ has the round metric and is K-polystable, by Example 14.6.17 with $n = 1$. Let $\Delta \ne 0$ with $m$ points. A Kähler-Einstein metric on $(\mathbb{P}^1, \Delta)$ is, by Definition 14.6.9 in dimension one, a metric of constant curvature $1$ with cone angle $2\pi(1 - c_i)$ at $p_i$, since on a curve the Ricci form is the curvature times the area form. For $m \ge 3$, the condition $c_i < \sum_{j \ne i} c_j$ of Theorem 14.6.15 is $c_i < c - c_i$, that is $c_i < c/2$, and by Proposition 14.4.29 this is K-stability, which for $m \ge 3$ is K-polystability: a K-polystable pair with some $c_p = c/2$ has the form $\frac c2 (p + q)$, with two points. For $m = 2$, the metric exists if and only if $c_1 = c_2$, which is K-polystability by Proposition 14.4.29 (4). For $m = 1$, there is no metric, and $c_1 > c/2$ shows that the pair is K-unstable. $\square$

### Exercises

1. (A) Use Gauss-Bonnet for metrics with cone points to show that a Kähler-Einstein metric on $(\mathbb{P}^1, \Delta)$ has area $2\pi(2 - c)$, and check this for the round metric of curvature $1$, of area $4\pi$.
2. (A) Show that $\operatorname{Bl}_{p, q} \mathbb{P}^2$ has exactly three $(-1)$-curves and compute their intersection matrix.
3. (B) Let $m = 3$. Show that the condition of Theorem 14.6.15 is the triangle inequality for the numbers $c_1, c_2, c_3$, and that the metric is obtained by gluing two copies of a spherical triangle with angles $\pi(1 - c_i)$ along its boundary.
4. (B) Show that the plane blown up at three points in general position has $\operatorname{Aut}^0$ equal to a torus of dimension $2$, and that the plane blown up at four points in general position has finite automorphism group. Check that this agrees with Theorem 14.6.14 and Theorem 14.6.12.
5. (B) Let $X$ be a Fano manifold with a Kähler-Einstein metric and $\rho$ a one-parameter subgroup of $\operatorname{Aut}(X)$. Show, with Theorem 14.6.10 and the character property of the Futaki invariant used in the proof of Theorem 14.4.27, that $\operatorname{Fut}(\rho) = 0$. Deduce again that $\operatorname{Bl}_p \mathbb{P}^2$ has no Kähler-Einstein metric, with the Futaki invariant of Chapter 1.
6. (C) Let $S_0 = \{xyz = w^3\}$ as in Example 14.6.6. Show that the Fubini-Study metric of $\mathbb{P}^2$ descends to an orbifold Kähler-Einstein metric on $S_0 = \mathbb{P}^2/\mu_3$, and that this metric is a Kähler-Einstein metric on $S_0$ in the sense of Definition 14.6.9 with $\Delta = 0$. Conclude again that $S_0$ is K-polystable.

### Lean

The statements of this section are not in Lean, and the map of the project has no node for Kähler-Einstein metrics.

### Notes and history

Calabi asked which compact Kähler manifolds carry Kähler-Einstein metrics. Aubin and Yau answered the question for $c_1 < 0$, and Yau for $c_1 = 0$. For Fano manifolds Matsushima (Mat57) and Futaki found obstructions, Tian (Tia90) settled the case of surfaces, and Yau conjectured that the existence should be equivalent to a stability condition. Tian (Tia97) defined K-stability, and Donaldson gave the algebraic definition of the Donaldson-Futaki invariant through test configurations. The theorem was proved by Chen, Donaldson and Sun (CDS15) and by Tian (Tia15). Berman (Ber16) proved that Kähler-Einstein pairs are K-polystable, and the existence for singular pairs is due to Li, Tian and Wang (LTW21) and Li (Li22), with the reduction of K-polystability to reduced uniform K-stability in LXZ22. The classification of spherical metrics with cone points on the sphere is due to Troyanov (Tro91) and to Luo and Tian (LT92), and the Kähler-Ricci solitons on toric Fano manifolds to Wang and Zhu (WZ04).
