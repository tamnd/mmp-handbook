---
title: The minimal model program for algebraically integrable foliations
nodes: [MMRWTZFN7D]
sources: [ACSS22, CS21, CS25b, CHLX23, LMX25, CP19, CHL24, CHL25, CS26, KM98]
reads_with: []
requires: [15.3, 4.2, 7.6, 8.4, P5.12]
level: research
kind: theorem
status: drafted
drafted_by: writer@claude-opus-5-5
reviewed_by: []
---
## The minimal model program for algebraically integrable foliations

### Statement

The ground field is $\mathbb{C}$. Foliated discrepancies, log canonical foliated pairs and the invariance factor $\epsilon(E)$ are as in the chapter on foliated singularities and adjunction. For an algebraically integrable foliation, the minimal model program is now known in every dimension under mild hypotheses on the ambient variety. This section states the main theorems and proves the comparison with the classical program over the base.

**Definition 15.5.9 (foliated triples and Property $(*)$).** A *foliated triple* $(X, \mathcal{F}, B)$ consists of a normal variety $X$, an algebraically integrable foliation $\mathcal{F}$ on $X$ and a $\mathbb{Q}$-divisor $B \ge 0$ such that $K_{\mathcal{F}} + B$ is $\mathbb{Q}$-Cartier. Let $f \colon X \to Z$ be an equidimensional contraction onto a smooth variety inducing $\mathcal{F}$, and $\Sigma_Z$ a reduced divisor on $Z$. The triple satisfies *Property $(*)$ with respect to $f$ and $\Sigma_Z$* if $(Z, \Sigma_Z)$ is log smooth, $B^v = (f^* \Sigma_Z)_{\mathrm{red}}$, and for every closed point $z \in Z$ and every reduced divisor $\Sigma \ge \Sigma_Z$ with $(Z, \Sigma)$ log smooth near $z$, the pair $(X, B + f^*(\Sigma - \Sigma_Z))$ is log canonical over a neighbourhood of $z$ (ACSS22, Definition 2.13). A foliated triple is *F-dlt* if it is log canonical in the foliated sense, and there is a foliated log resolution, with exceptional divisors of foliated discrepancy bigger than $-\epsilon(E)$, which is an isomorphism over the generic point of every log canonical centre (CS21, Definition 3.6, in rank 2; CHLX23, for algebraically integrable foliations of any rank).

**Lemma 15.5.10 (tangent curves of an equidimensional fibration).** Let $f \colon X \to Z$ be an equidimensional contraction of normal varieties inducing $\mathcal{F}$, and $C \subset X$ an irreducible curve not contained in $\operatorname{Sing} X \cup \operatorname{Sing} \mathcal{F}$. Then $C$ is tangent to $\mathcal{F}$ if and only if $f(C)$ is a point.

Lean: not yet in Lean.

**Proposition 15.5.11 (the foliated divisor over the base).** Let $f \colon X \to Z$ be an equidimensional contraction from a normal variety onto a smooth variety inducing $\mathcal{F}$. Let $\Sigma^{nr}$ be the sum of the prime divisors $P$ of $Z$ such that $f^* P$ is not reduced, and $G = (f^* \Sigma^{nr})_{\mathrm{red}}$. Then
$$K_{\mathcal{F}} = K_X + G - f^*(K_Z + \Sigma^{nr}),$$
so $K_{\mathcal{F}} \sim_Z K_X + G$. If $(X, \mathcal{F}, B)$ satisfies Property $(*)$ with respect to $f$ and $\Sigma_Z$, then $K_{\mathcal{F}} + B^h = K_X + B - f^*(K_Z + \Sigma_Z)$, so $K_{\mathcal{F}} + B^h \sim_Z K_X + B$.

Lean: not yet in Lean.

So, over $Z$, the foliated canonical class is the log canonical class of the classical pair $(X, G)$, whose boundary is the reduced support of the non-reduced fibres over divisors. Under Property $(*)$, a step of the $(K_{\mathcal{F}} + B^h)$-program over $Z$ is a step of the $(K_X + B)$-program over $Z$, and Property $(*)$ survives such steps (ACSS22, Section 3). The difficulty of the foliated program is in the rays that are not over $Z$, and in reaching a model with Property $(*)$.

**Theorem 15.5.12 (the cone theorem; Ambro, Cascini, Shokurov and Spicer; cited).** Let $X$ be a normal projective variety of dimension $n$, $\mathcal{F}$ an algebraically integrable foliation on $X$, and $\Delta \ge 0$ a $\mathbb{Q}$-divisor with $K_{\mathcal{F}} + \Delta$ $\mathbb{Q}$-Cartier. Then there are countably many rational curves $\xi_i$ tangent to $\mathcal{F}$, with $0 < -(K_{\mathcal{F}} + \Delta) \cdot \xi_i \le 2n$, such that
$$\overline{NE}(X) = \overline{NE}(X)_{K_{\mathcal{F}} + \Delta \ge 0} + Z_{-\infty} + \sum_i \mathbb{R}_{\ge 0} [\xi_i],$$
where $Z_{-\infty}$ is the image of the cones of curves of the non-log canonical locus of $(X, \mathcal{F}, \Delta)$ (ACSS22, Theorem 3.9). If $(X, \mathcal{F}, \Delta)$ is log canonical, $Z_{-\infty} = 0$.

Lean: not yet in Lean.

**Theorem 15.5.13 (the program conditional on classical termination; Cascini and Spicer; cited).** Assume the termination of $\mathbb{Q}$-factorial klt flips in dimension $r$. Let $X$ be a $\mathbb{Q}$-factorial projective klt variety, $\mathcal{F}$ an algebraically integrable foliation of rank $r$ on $X$, and $\Delta \ge 0$ with $(\mathcal{F}, \Delta)$ log canonical and $(X, \Delta)$ klt. Then a $(K_{\mathcal{F}} + \Delta)$-MMP exists and terminates, in a minimal model or a Mori fibre space (CS25b, Theorem 1.1).

Lean: not yet in Lean.

Since the termination of klt flips is known in dimension $3$ (Theorem 8.4.21), Theorem 15.5.13 gives the program unconditionally for algebraically integrable foliations of rank at most $3$ on klt varieties of any dimension.

**Theorem 15.5.14 (F-dlt triples; Chen, Han, Liu and Xie; cited).** Let $(X, \mathcal{F}, B)$ be a $\mathbb{Q}$-factorial F-dlt foliated triple with $X$ projective and $\mathcal{F}$ algebraically integrable. Then the cone theorem, the contraction theorem and the existence of flips hold for $K_{\mathcal{F}} + B$. If $A$ is an ample $\mathbb{R}$-divisor and $K_{\mathcal{F}} + B + A$ is nef, then it is semi-ample. If $B \ge A \ge 0$ for an ample $A$, then $(X, \mathcal{F}, B)$ has a good minimal model or a Mori fibre space (CHLX23, Theorem B).

Lean: not yet in Lean.

**Theorem 15.5.15 (log canonical foliations on klt varieties; Liu, Meng and Xie; cited).** Let $X$ be a normal projective variety, $\mathcal{F}$ an algebraically integrable foliation on $X$, and $B \ge 0$ with $(X, \mathcal{F}, B)$ log canonical.

1. If $X$ is smooth and $B = 0$, a $K_{\mathcal{F}}$-MMP exists (LMX25, Theorem 1.1).
2. If $(X, \Delta)$ is klt for some $\mathbb{R}$-divisor $B \ge \Delta \ge 0$, then the cone theorem, the contraction theorem and the existence of flips hold for $K_{\mathcal{F}} + B$ (LMX25, Theorem 1.2).
3. Under the hypothesis of (2), the $(K_{\mathcal{F}} + B)$-MMP can be run, and every model $X^+$ it produces carries a klt pair $(X^+, \Delta^+)$ with $B^+ \ge \Delta^+$ (LMX25, Theorem 1.3).
4. Under the hypothesis of (2), if $K_{\mathcal{F}} + B$ is not pseudo-effective, a $(K_{\mathcal{F}} + B)$-MMP with scaling of an ample divisor terminates in a Mori fibre space (LMX25, Theorem 1.4).

Node: MMRWTZFN7D · Lean: `MinimalModel.AlgIntFoliationMMP`

**Theorem 15.5.16 (non-pseudo-effective foliations; cited).** Let $X$ be a projective klt variety, $\mathcal{F}$ an algebraically integrable foliation on $X$ and $\Delta \ge 0$ with $(X, \Delta)$ log canonical. If $K_{\mathcal{F}} + \Delta$ is not pseudo-effective, then $K_X + \Delta$ is not pseudo-effective, and $X$ is covered by rational curves tangent to $\mathcal{F}$ which are $(K_{\mathcal{F}} + \Delta)$-negative (ACSS22, Theorem 1.2). For an arbitrary foliation $\mathcal{F}$ on a projective klt variety, $K_{\mathcal{F}}$ not pseudo-effective implies $K_X$ not pseudo-effective (CP19, Theorem 1.2).

Lean: not yet in Lean.

**Remark 15.5.17 (adjoint foliated structures).** Cascini, Han, Liu, Meng, Spicer, Svaldi and Xie study the divisors $t(K_{\mathcal{F}} + B) + (1 - t)(K_X + B)$ for $0 \le t \le 1$, the *adjoint foliated structures*, which interpolate between the foliated and the classical log canonical divisors and behave better than either in families (CHL24, arXiv:2408.14258, a preprint). They claim finite generation of the corresponding adjoint rings and boundedness results for algebraically integrable adjoint foliated structures (CHL25, arXiv:2504.10737, claimed). Volume 17 names these authors CHLMSSX.

### Proof in words

Lemma 15.5.10 is local: near a general point of $C$ the foliation is a product, and $f$ factors through the leaf space of the product chart, which is discrete in the fibres of $f$ because $f$ is equidimensional. Proposition 15.5.11 is Proposition 15.5.2 of the previous section rewritten: the ramification divisor is $f^* \Sigma^{nr} - G$.

The examples show the difference between the two programs in the simplest case, a rational surface over $\mathbb{P}^1$ with a fibre of multiplicity two in a component. The classical program contracts the $(-1)$-curve of the fibre, the foliated program contracts the two $(-2)$-curves, and they end at different Mori fibre spaces.

### Examples

**Example 15.5.18 (a fibre with a double component).** Let $f_0 \colon \mathbb{P}^1 \times \mathbb{P}^1 \to Z = \mathbb{P}^1$ be the first projection and $\Phi$ the fibre over $z$. Blow up a point of $\Phi$, with exceptional curve $E_1$, and then the point $\Phi' \cap E_1$, with exceptional curve $E_2$. The resulting surface $S$ has a fibration $f \colon S \to Z$ with
$$f^* z = \Phi'' + E_1' + 2 E_2, \qquad \Phi''^2 = E_1'^2 = -2, \quad E_2^2 = -1.$$
Here $\Sigma^{nr} = z$ and $G = \Phi'' + E_1' + E_2$, and Proposition 15.5.11 gives $K_{\mathcal{F}} \cdot \Phi'' = K_S \cdot \Phi'' + G \cdot \Phi'' = 0 + (-2 + 1) = -1$, likewise $K_{\mathcal{F}} \cdot E_1' = -1$, and $K_{\mathcal{F}} \cdot E_2 = -1 + (1 + 1 - 1) = 0$. At the two points of $E_2 \cap (\Phi'' + E_1')$ the function $f$ is $x y^2$ in local coordinates, and the foliation is given by the vector field $2x \partial_x - y \partial_y$, a reduced singularity. So $\mathcal{F}$ is canonical.

The $K_{\mathcal{F}}$-negative curves in the fibre are $\Phi''$ and $E_1'$. Each is $(K_S + G)$-negative, and $(S, G)$ is log canonical since $G$ is a chain of smooth rational curves meeting transversally (Corollary 4.2.13). By Lemma P5.12.11 each spans an extremal ray, which is contracted by Theorem 7.6.11. Contracting $E_1'$ gives a surface $S'$ with an $A_1$ point on the image $E_2'$ of $E_2$. If $\pi \colon S \to S'$ is the contraction, then $K_{\mathcal{F}} = \pi^* K_{\mathcal{F}'} + a E_1'$ with $-1 = K_{\mathcal{F}} \cdot E_1' = -2a$, so the invariant curve $E_1'$ has foliated discrepancy $a = \frac12 > 0$, and
$$E_2'^2 = \left(E_2 + \tfrac12 E_1'\right) \cdot E_2 = -\tfrac12.$$
Contracting the image of $\Phi''$ gives a surface $S''$ with two $A_1$ points, on which the fibre over $z$ is $2 E_2''$ with $E_2''^2 = 0$ and $K_{\mathcal{F}''} \cdot E_2'' = \frac12 K_{\mathcal{F}''} \cdot f^* z = -1$. Then $S'' \to Z$ is a $K_{\mathcal{F}''}$-Mori fibre space with $\rho(S'') = 2$. The classical $K_S$-program over $Z$ instead contracts $E_2$, the only $K_S$-negative curve of the fibre, and then $E_1$, and returns to a $\mathbb{P}^1$-bundle over $Z$.

**Example 15.5.19 (a reduced fibre).** After the first blow-up only, the fibre $\Phi' + E_1$ over $z$ is reduced, so $\Sigma^{nr} = 0$ and $K_{\mathcal{F}} \sim_Z K_S$ by Proposition 15.5.11. The foliated program over $Z$ is the classical one: it contracts $E_1$ or $\Phi'$, each a $(-1)$-curve with $K_{\mathcal{F}} \cdot E_1 = K_S \cdot E_1 = -1$.

### Proof

*Lemma 15.5.10.* Let $x \in C$ be a general point. Then $X$ is smooth at $x$ and $\mathcal{F}$ is regular at $x$, so by the Frobenius theorem there are analytic coordinates $(u, v) \in U \times V$ near $x$, with $U$ of dimension $r = \operatorname{rank} \mathcal{F}$, whose leaves are the slices $U \times \{v\}$. The fibres of $f$ near $x$ are unions of leaves, so $f$ is constant on the slices, and $f = g \circ \mathrm{pr}_V$ for a holomorphic map $g$ on $V$. The fibre $f^{-1}(f(x))$ has dimension $r$ at $x$, because $f$ is equidimensional, and it contains $U \times g^{-1}(g(v_0))$. So $g^{-1}(g(v_0))$ is discrete near $v_0 = \mathrm{pr}_V(x)$. If $C$ is tangent to $\mathcal{F}$, then near $x$ it lies in a leaf $U \times \{v_0\}$, and $f$ is constant on $C$. If $f(C)$ is a point, then $\mathrm{pr}_V(C)$ is a connected analytic set in the discrete set $g^{-1}(g(v_0))$, so it is the point $v_0$, and $C$ lies in a leaf.

*Proposition 15.5.11.* For a prime divisor $P$ of $Z$ not in $\Sigma^{nr}$, $f^* P - (f^*P)_{\mathrm{red}} = 0$. So $R(f) = f^* \Sigma^{nr} - G$, and Proposition 15.5.2 gives
$$K_{\mathcal{F}} = K_X - f^* K_Z - f^* \Sigma^{nr} + G.$$
Under Property $(*)$, $f^* P$ is reduced for every prime divisor $P \not\subseteq \Sigma_Z$: take $z \in P$ general and $\Sigma = \Sigma_Z + P$, so $(X, B + f^* P)$ is log canonical near $f^{-1}(z)$, and the coefficients of $f^* P$ are at most one. So $\Sigma^{nr} \le \Sigma_Z$ and $R(f) = f^* \Sigma_Z - (f^* \Sigma_Z)_{\mathrm{red}} = f^* \Sigma_Z - B^v$, which gives the second formula as in the proof of Proposition 15.5.3.

### Exercises

1. (A) In Example 15.5.18, compute $K_{\mathcal{F}}$ on $S$ as a combination of $f^* z$, the components of the fibre and the class of a section, and check $K_{\mathcal{F}} \cdot f^* z = -2$.
2. (A) Show that the foliation by the fibres of a $\mathbb{P}^1$-bundle over a curve is a $K_{\mathcal{F}}$-Mori fibre space, and that the extremal ray of Theorem 15.5.12 is spanned by a fibre $\xi$ with $-K_{\mathcal{F}} \cdot \xi = 2$.
3. (B) Show that in Example 15.5.18 the surface $S''$ is not a $\mathbb{P}^1$-bundle, and that the foliation $\mathcal{F}''$ is log canonical but not induced by a smooth morphism. Compute the foliated discrepancies of the two exceptional curves of the minimal resolution of $S''$.
4. (B) Blow up $\mathbb{P}^1 \times \mathbb{P}^1$ three times, each time at the intersection of the last exceptional curve with the strict transform of the fibre $\Phi$, and show that the fibre over $z$ is $\Phi''' + E_1' + 2 E_2' + 3 E_3$. Compute $\Sigma^{nr}$ and $G$, and run the $K_{\mathcal{F}}$-MMP over $Z$.
5. (B) Let $f \colon X \to Z$ be an equidimensional contraction with all fibres over divisors reduced. Show that every step of the $K_{\mathcal{F}}$-MMP over $Z$ is a step of the $K_X$-MMP over $Z$, and give an example where the $K_{\mathcal{F}}$-MMP on $X$ contracts a ray not over $Z$.
6. (C) Let $X = C_1 \times C_2$ for smooth projective curves of genus $g_1, g_2$, with the foliation by the fibres of the second projection. Compute $K_{\mathcal{F}}$, decide for which $(g_1, g_2)$ it is pseudo-effective, and compare with Theorem 15.5.16 and with the $K_X$-program.

### Lean

Theorem 15.5.15 is the content of the map node MMRWTZFN7D, the minimal model program for algebraically integrable foliations. Its Lean statement is `MinimalModel.AlgIntFoliationMMP` (statement S60), at the pinned commit of mmp-lean. The statement is part (4) of the theorem over $U = \operatorname{Spec} k$, for an algebraically closed field $k$ of characteristic 0. It says that every MMP with scaling ends, and the existence of one such MMP follows from it. The Lean vocabulary gives a foliation by its field of first integrals, a subfield $L$ of $k(X)$ that is algebraically closed in $k(X)$, and not by a subsheaf of $T_X$. In characteristic 0 the two data determine each other, but the library does not prove this. The statement is not proved. None of the other statements of this section is in Lean.

### Notes and history

The cone theorem for algebraically integrable foliations in every dimension, Theorem 15.5.12, and the theorem on non-pseudo-effective foliations, Theorem 15.5.16, are due to Ambro, Cascini, Shokurov and Spicer (ACSS22). Campana and Păun proved that $K_X$ is not pseudo-effective when $K_{\mathcal{F}}$ is not, for any foliation (CP19). Cascini and Spicer ran the program for algebraically integrable foliations assuming classical termination (CS25b). Chen, Han, Liu and Xie proved the program for F-dlt triples (CHLX23), and Liu, Meng and Xie removed the F-dlt hypothesis when the ambient variety is klt (LMX25), which is the statement recorded in Volume 17 as Theorem 17.6.1. The survey of Cascini and Spicer (CS26) gives the history and the relation with the moduli part of Volume 12.
