---
title: Test configurations and the Donaldson-Futaki invariant
nodes: []
sources: [Don02, Tia97, Wan12, Oda13, BHJ17, Xu25, Har77, Ful98]
reads_with: [Don02:2, BHJ17:3, Oda13:3]
requires: [4.1, 4.2, P3.13, P7.1, P8.3]
level: research
kind: theorem
status: drafted
drafted_by: writer@claude-opus-5-5
reviewed_by: []
---
## Test configurations and the Donaldson-Futaki invariant

### Statement

The field $k$ is algebraically closed of characteristic $0$. A *variety* is an integral separated scheme of finite type over $k$. The group $\mathbb{G}_m$ acts on the affine line $\mathbb{A}^1 = \operatorname{Spec} k[t]$ by $s \cdot a = sa$. A $\mathbb{G}_m$-action on a variety $Y$ induces an action on functions by $(s \cdot f)(y) = f(s^{-1} y)$, so the coordinate $t$ of $\mathbb{A}^1$ has weight $-1$. A $\mathbb{G}_m$-linearized line bundle has an action on its sections by the same rule.

**Definition 14.1.1 (Fano varieties).** A *Fano variety* is a normal projective variety $X$ with klt singularities (Definition 4.2.1) such that $-K_X$ is an ample $\mathbb{Q}$-Cartier divisor. Its *index* is the smallest integer $r \geq 1$ with $-rK_X$ Cartier, and its *volume* is $V = (-K_X)^n$, where $n = \dim X$. A *log Fano pair* is a projective klt pair $(X, \Delta)$ with $-(K_X + \Delta)$ ample.

A smooth Fano variety is a Fano manifold in the sense of Definition P8.3.18. Every definition and theorem of this volume holds for log Fano pairs, with $K_X + \Delta$ in place of $K_X$, and the text says so only where the change is not formal. Throughout the section $X$ is a Fano variety of dimension $n$, of index $r$ and volume $V$, and $V_m = H^0(X, -mK_X)$ for integers $m$ divisible by $r$, of dimension $N_m$.

**Definition 14.1.2 (test configuration).** A *test configuration* of $(X, -K_X)$ is a pair $(\mathcal{X}, \mathcal{L})$ of the following data.

1. A variety $\mathcal{X}$ with a flat projective morphism $\pi \colon \mathcal{X} \to \mathbb{A}^1$.
2. A $\mathbb{G}_m$-action on $\mathcal{X}$ for which $\pi$ is equivariant.
3. A $\mathbb{Q}$-line bundle $\mathcal{L}$ on $\mathcal{X}$ such that, for some integer $r' \geq 1$ divisible by $r$, $r' \mathcal{L}$ is a $\mathbb{G}_m$-linearized line bundle that is ample over $\mathbb{A}^1$.
4. A $\mathbb{G}_m$-equivariant isomorphism $\mathcal{X} \setminus \mathcal{X}_0 \cong X \times \mathbb{G}_m$ over $\mathbb{G}_m$, where $\mathbb{G}_m$ acts on $X \times \mathbb{G}_m$ through the second factor only, under which $r' \mathcal{L}$ becomes $p_1^*(-r' K_X)$ with the trivial linearization.

The test configuration is *normal* if $\mathcal{X}$ is normal. The *trivial* test configuration is $X \times \mathbb{A}^1$ with $\mathbb{G}_m$ acting on the second factor and $\mathcal{L} = p_1^*(-K_X)$. For a one-parameter subgroup $\sigma \colon \mathbb{G}_m \to \operatorname{Aut}(X)$, the *product* test configuration $\mathcal{X}_\sigma$ is $X \times \mathbb{A}^1$ with the action $s \cdot (x, a) = (\sigma(s) x, sa)$ and $\mathcal{L} = p_1^*(-K_X)$ with its canonical linearization. The *compactification* $(\bar{\mathcal{X}}, \bar{\mathcal{L}})$ glues $\mathcal{X}$ and $X \times (\mathbb{P}^1 \setminus \{0\})$ along the isomorphism of part 4. It has a flat morphism $\bar\pi \colon \bar{\mathcal{X}} \to \mathbb{P}^1$, its fibre at $\infty$ is $X$, and $r' \bar{\mathcal{L}}$ is ample over $\mathbb{P}^1$, so $\bar{\mathcal{X}}$ is a projective variety of dimension $n + 1$.

**Definition 14.1.3 (weights and the Donaldson-Futaki invariant).** Let $(\mathcal{X}, \mathcal{L})$ be a test configuration and $m$ a positive integer divisible by $r'$. Restriction to $\mathcal{X} \setminus \mathcal{X}_0$ embeds $H^0(\mathcal{X}, m\mathcal{L})$ into $V_m \otimes k[t, t^{-1}]$, on which $\mathbb{G}_m$ acts with weight $0$ on $V_m$ and weight $-1$ on $t$. So
$$H^0(\mathcal{X}, m\mathcal{L}) = \bigoplus_{\lambda \in \mathbb{Z}} t^{-\lambda} F^\lambda V_m$$
for subspaces $F^\lambda V_m \subseteq V_m$, and $t^{-\lambda} F^\lambda V_m$ is the part of weight $\lambda$. The *weight* of the test configuration in degree $m$ is
$$w_m = \sum_{\lambda} \lambda \dim \operatorname{gr}^\lambda V_m, \qquad \operatorname{gr}^\lambda V_m = F^\lambda V_m / F^{\lambda + 1} V_m.$$
By Lemma 14.1.4 there are numbers $a_0, a_1, b_0, b_1$ with
$$N_m = a_0 m^n + a_1 m^{n-1} + O(m^{n-2}), \qquad w_m = b_0 m^{n+1} + b_1 m^n + O(m^{n-1})$$
for $m$ divisible by $r'$, and $a_0 = V / n! > 0$. The *Donaldson-Futaki invariant* is
$$\operatorname{DF}(\mathcal{X}, \mathcal{L}) = \frac{b_0 a_1 - b_1 a_0}{a_0^2}.$$
Equivalently, $\frac{w_m}{m N_m} = \frac{b_0}{a_0} - \operatorname{DF}(\mathcal{X}, \mathcal{L}) \, m^{-1} + O(m^{-2})$.

**Lemma 14.1.4 (the weight is a degree).** Let $(\mathcal{X}, \mathcal{L})$ be a test configuration. There is an integer $m_0$ such that for every $m \geq m_0$ divisible by $r'$ the following hold.

1. The filtration $F^\bullet V_m$ is decreasing, $F^\lambda V_m = V_m$ for $\lambda \ll 0$ and $F^\lambda V_m = 0$ for $\lambda \gg 0$, and $H^0(\mathcal{X}_0, m \mathcal{L}_0) \cong \bigoplus_\lambda \operatorname{gr}^\lambda V_m$, with $\mathbb{G}_m$ acting with weight $\lambda$ on $\operatorname{gr}^\lambda V_m$.
2. The sheaf $E_m = \bar\pi_* \mathcal{O}(m \bar{\mathcal{L}})$ is a vector bundle on $\mathbb{P}^1$, $R^i \bar\pi_* \mathcal{O}(m \bar{\mathcal{L}}) = 0$ for $i > 0$, and $E_m \cong \bigoplus_\lambda \mathcal{O}_{\mathbb{P}^1}(\lambda)^{\oplus \dim \operatorname{gr}^\lambda V_m}$.
3. $w_m = \deg E_m = \chi(\bar{\mathcal{X}}, m \bar{\mathcal{L}}) - N_m$.

In particular $N_m$ and $w_m$ agree, for $m$ divisible by $r'$ and large, with polynomials in $m$ of degree $n$ and at most $n + 1$.

Lean: not yet in Lean.

**Lemma 14.1.5 (Riemann-Roch on a normal variety).** Let $Y$ be a normal projective variety of dimension $d$ and $L$ a Cartier divisor on $Y$. Then
$$\chi(Y, mL) = \frac{L^d}{d!} m^d - \frac{K_Y \cdot L^{d-1}}{2 (d-1)!} m^{d-1} + O(m^{d-2}).$$

Lean: not yet in Lean.

**Theorem 14.1.6 (the intersection formula; Wang, Odaka).** Let $(\mathcal{X}, \mathcal{L})$ be a normal test configuration of $(X, -K_X)$, and let $K_{\bar{\mathcal{X}}/\mathbb{P}^1} = K_{\bar{\mathcal{X}}} - \bar\pi^* K_{\mathbb{P}^1}$. Then
$$a_0 = \frac{V}{n!}, \quad a_1 = \frac{V}{2 (n-1)!}, \quad b_0 = \frac{\bar{\mathcal{L}}^{n+1}}{(n+1)!}, \quad b_1 = -\frac{\bar{\mathcal{L}}^n \cdot K_{\bar{\mathcal{X}}/\mathbb{P}^1}}{2 \cdot n!},$$
and $2 \operatorname{DF}(\mathcal{X}, \mathcal{L}) = \operatorname{Fut}(\mathcal{X}, \mathcal{L})$, where the *generalized Futaki invariant* is
$$\operatorname{Fut}(\mathcal{X}, \mathcal{L}) = \frac{1}{V} \Big( \frac{n}{n+1} \bar{\mathcal{L}}^{n+1} + \bar{\mathcal{L}}^n \cdot K_{\bar{\mathcal{X}}/\mathbb{P}^1} \Big).$$

Lean: not yet in Lean.

The rest of the volume uses $\operatorname{Fut}$, which is the normalization of Xu25. For a normal test configuration the two invariants differ by the factor $2$, so they have the same sign.

**Lemma 14.1.7 (twists and rescaled weights).** Let $(\mathcal{X}, \mathcal{L})$ be a test configuration and $c \in \mathbb{Q}$ with $r' c \in \mathbb{Z}$.

1. $(\mathcal{X}, \mathcal{L} + c \mathcal{X}_0)$ is a test configuration, its filtration is $F^\lambda_{c} V_m = F^{\lambda - mc} V_m$, its weights are $w_m + c m N_m$, and its Donaldson-Futaki invariant is $\operatorname{DF}(\mathcal{X}, \mathcal{L})$.
2. The trivial test configuration has $w_m = 0$ and $\operatorname{DF} = 0$.

Lean: not yet in Lean.

### Proof in words

The sections of $m\mathcal{L}$ over $\mathcal{X}$ form a graded module over $k[t]$. It sits inside the sections over the trivial part $X \times \mathbb{G}_m$, and the $\mathbb{G}_m$-action splits it into weight spaces, which is the filtration $F^\bullet V_m$. A basis of $V_m$ adapted to the filtration gives a basis of the module, and the same basis glues with the constant sections near $\infty$ into a splitting of the pushforward bundle on $\mathbb{P}^1$ as a sum of line bundles $\mathcal{O}(\lambda)$. The weight is then the degree of this bundle, and Riemann-Roch on $\mathbb{P}^1$ turns it into $\chi(\bar{\mathcal{X}}, m\bar{\mathcal{L}}) - N_m$. For a normal $\bar{\mathcal{X}}$, Riemann-Roch on a resolution computes the first two coefficients of this Euler characteristic by intersection numbers, and the Donaldson-Futaki invariant becomes an intersection number. A twist by the central fibre shifts all weights in degree $m$ by $mc$, and the combination $b_0 a_1 - b_1 a_0$ does not see such a shift.

### Examples

**Example 14.1.8 (the twisted trivial test configuration).** Let $\mathcal{X} = X \times \mathbb{A}^1$ with $\mathcal{L} = p_1^*(-K_X) + c X_0$. Then $H^0(\mathcal{X}, m\mathcal{L}) = t^{-mc} V_m \otimes k[t]$, so $F^\lambda V_m = V_m$ for $\lambda \leq mc$ and $0$ otherwise, and $w_m = mc N_m$. Then $b_0 = c a_0$, $b_1 = c a_1$, and $\operatorname{DF} = 0$. On the intersection side, $\bar{\mathcal{X}} = X \times \mathbb{P}^1$, $\bar{\mathcal{L}} = p_1^*(-K_X) + cF$ with $F$ a fibre, and $K_{\bar{\mathcal{X}}/\mathbb{P}^1} = p_1^* K_X$. So $\bar{\mathcal{L}}^{n+1} = (n+1) c V$ and $\bar{\mathcal{L}}^n \cdot p_1^* K_X = n c (-K_X)^{n-1} \cdot K_X = -ncV$, and $\operatorname{Fut} = \frac{1}{V}(ncV - ncV) = 0$.

**Example 14.1.9 (a blow-up of $\mathbb{P}^1 \times \mathbb{A}^1$).** Let $X = \mathbb{P}^1$, so $-K_X = \mathcal{O}(2)$, $V = 2$ and $N_m = 2m + 1$. Fix a point $p \in \mathbb{P}^1$, let $\mathcal{X}$ be the blow-up of $\mathbb{P}^1 \times \mathbb{A}^1$ at $(p, 0)$ with exceptional curve $E$, and let $\mathcal{L} = \beta^* p_1^* \mathcal{O}(2) - cE$ for a rational number $0 < c < 2$, where $\beta$ is the blow-up. The point $(p, 0)$ is fixed by $\mathbb{G}_m$, so $\mathcal{X}$ carries the action, and $\mathcal{X}_0 = C_1 + E$, where $C_1$ is the strict transform of $\mathbb{P}^1 \times \{0\}$. The degrees of $\mathcal{L}$ on $C_1$ and $E$ are $2 - c$ and $c$, so $\mathcal{L}$ is ample over $\mathbb{A}^1$, and $\mathcal{X}$ is smooth, so the test configuration is normal.

The weights: for $m$ with $mc \in \mathbb{Z}$, a section of $m\mathcal{L}$ is a section of $\mathcal{O}(2m)$ on $\mathbb{P}^1 \times \mathbb{A}^1$ with multiplicity at least $mc$ at $(p, 0)$. The section $v t^j$, with $v \in V_m$ of order $\operatorname{ord}_p v$ at $p$, has multiplicity $\operatorname{ord}_p v + j$ there. So $F^\lambda V_m = \{v : \operatorname{ord}_p v \geq mc + \lambda\}$ for $\lambda \leq 0$ and $F^\lambda V_m = 0$ for $\lambda > 0$. Then $\dim \operatorname{gr}^\lambda V_m = 1$ for $-mc \leq \lambda \leq -1$, $\dim \operatorname{gr}^0 V_m = 2m + 1 - mc$, and
$$w_m = \sum_{\lambda = -mc}^{-1} \lambda = -\frac{c^2}{2} m^2 - \frac{c}{2} m.$$
So $a_0 = 2$, $a_1 = 1$, $b_0 = -\frac{c^2}{2}$, $b_1 = -\frac c2$, and $\operatorname{DF} = \frac{1}{4}\big(-\frac{c^2}{2} + c\big) = \frac{c(2 - c)}{8}$.

The intersection side: $\bar{\mathcal{X}}$ is the blow-up of $\mathbb{P}^1 \times \mathbb{P}^1$ at $(p, 0)$. Let $H$ be the class of $\{p\} \times \mathbb{P}^1$ pulled back and $F$ the class of a fibre over $\mathbb{P}^1$, so $H^2 = F^2 = 0$, $H \cdot F = 1$, $E^2 = -1$ and $E \cdot H = E \cdot F = 0$. Then $\bar{\mathcal{L}} = 2H - cE$ and $K_{\bar{\mathcal{X}}/\mathbb{P}^1} = (-2H - 2F + E) + 2F = -2H + E$. So $\bar{\mathcal{L}}^2 = -c^2$ and $\bar{\mathcal{L}} \cdot K_{\bar{\mathcal{X}}/\mathbb{P}^1} = c$, and
$$\operatorname{Fut}(\mathcal{X}, \mathcal{L}) = \frac12 \Big( \frac12 (-c^2) + c \Big) = \frac{c(2-c)}{4} = 2 \operatorname{DF}(\mathcal{X}, \mathcal{L}) > 0.$$
The coefficients agree with Theorem 14.1.6: $b_0 = \bar{\mathcal{L}}^2 / 2$ and $b_1 = -\bar{\mathcal{L}} \cdot K_{\bar{\mathcal{X}}/\mathbb{P}^1} / 2$.

**Example 14.1.10 (the quadric surface degenerates to the quadric cone).** Let $X = Q = \{xy - z^2 - w^2 = 0\} \subseteq \mathbb{P}^3$, a smooth quadric surface, so $-K_Q = \mathcal{O}(2)|_Q$ and $V = 8$. Let
$$\mathcal{X} = \{xy - z^2 - t^2 W^2 = 0\} \subseteq \mathbb{P}^3_{x,y,z,W} \times \mathbb{A}^1_t,$$
with $s \cdot ([x : y : z : W], t) = ([x : y : z : s^{-1} W], st)$. The map $(q, t) \mapsto ([x : y : z : w/t], t)$ is an equivariant isomorphism $Q \times \mathbb{G}_m \cong \mathcal{X} \setminus \mathcal{X}_0$. The central fibre $X_0 = \{xy = z^2\}$ is the quadric cone, which is the weighted projective plane $\mathbb{P}(1,1,2)$. The threefold $\mathcal{X}$ is a hypersurface with one singular point $([0:0:0:1], 0)$, so it is normal. Take $\mathcal{L} = \mathcal{O}(2)|_{\mathcal{X}}$, with the linearization for which part 4 of Definition 14.1.2 holds.

Since $\mathcal{X}$ is a hypersurface, $H^0(\mathcal{X}, \mathcal{O}(k)) = (k[t][x, y, z, W]/(xy - z^2 - t^2 W^2))_k$. The monomial $x^a y^b z^c W^d t^j$ restricts to $t^{j - d} x^a y^b z^c w^d$, of weight $d - j$. So $F^\lambda V_m$ is spanned by the sections of $\mathcal{O}(2m)|_Q$ given by monomials of degree at least $\lambda$ in $w$, and $\operatorname{gr}^\bullet V_m$ is the degree $2m$ part of $k[x,y,z,W]/(xy - z^2)$ with $W$ of weight $1$. With $R = k[x, y, z]/(xy - z^2)$, $\dim R_j = 2j + 1$, and for $k = 2m$,
$$N_m = \sum_{d = 0}^{k} (2(k - d) + 1) = (k+1)^2, \qquad w_m = \sum_{d=0}^{k} d \, (2(k-d) + 1) = \frac{k (k+1)(2k+1)}{6}.$$
In terms of $m$: $N_m = 4m^2 + 4m + 1$ and $w_m = \frac83 m^3 + 2m^2 + \frac13 m$. So $a_0 = 4$, $a_1 = 4$, $b_0 = \frac83$, $b_1 = 2$, and
$$\operatorname{DF}(\mathcal{X}, \mathcal{L}) = \frac{\frac{32}{3} - 8}{16} = \frac16, \qquad \operatorname{Fut}(\mathcal{X}, \mathcal{L}) = \frac13.$$
By Theorem 14.1.6, $\bar{\mathcal{L}}^3 = 16$ and $\bar{\mathcal{L}}^2 \cdot K_{\bar{\mathcal{X}}/\mathbb{P}^1} = -8$ for this linearization. The values $a_0 = 4 = V/2!$ and $a_1 = 4 = V/2$ agree with the theorem. Section 2 shows that this test configuration is special, and Chapter 2 identifies $\frac13$ with the invariant $\beta$ of a conic on $Q$.

### Proof

*Proof of Lemma 14.1.4.* Let $m$ be divisible by $r'$ and put $M_m = H^0(\mathcal{X}, m\mathcal{L})$, a finitely generated $k[t]$-module because $\pi$ is projective. The variety $\mathcal{X}$ is integral, so restriction to the dense open set $\mathcal{X} \setminus \mathcal{X}_0$ is injective on sections of a line bundle. By flat base change $M_m \otimes_{k[t]} k[t, t^{-1}] = H^0(X \times \mathbb{G}_m, p_1^*(-mK_X)) = V_m \otimes k[t, t^{-1}]$. The image of $M_m$ is $\mathbb{G}_m$-stable, and a $\mathbb{G}_m$-stable subspace of a rational representation is the sum of its intersections with the weight spaces, which gives the decomposition of Definition 14.1.3. Since $t M_m \subseteq M_m$ and $t \cdot t^{-\lambda} v = t^{-(\lambda - 1)} v$, the filtration is decreasing. Every element of $V_m \otimes k[t, t^{-1}]$ becomes a section of $M_m$ after multiplication by a power of $t$, so $\bigcup_\lambda F^\lambda V_m = V_m$, and since $V_m$ is finite dimensional, $F^\lambda V_m = V_m$ for $\lambda \ll 0$. If $g_1, \dots, g_s$ are homogeneous generators of $M_m$, an element of weight $\lambda$ is a combination $\sum c_i t^{j_i} g_i$ with $\operatorname{wt}(g_i) - j_i = \lambda$ and $j_i \geq 0$, so $F^\lambda V_m = 0$ for $\lambda > \max_i \operatorname{wt}(g_i)$.

Choose a basis $e_1, \dots, e_N$ of $V_m$ and integers $\lambda_i$ such that, for every $\lambda$, the $e_i$ with $\lambda_i \geq \lambda$ form a basis of $F^\lambda V_m$. This is possible because the filtration is finite: take a basis of the smallest nonzero step and extend it step by step. The elements $t^{-\lambda_i} e_i$ lie in $M_m$. They generate it: if $v \in F^\lambda V_m$, then $v = \sum_{\lambda_i \geq \lambda} c_i e_i$, and $t^{-\lambda} v = \sum c_i t^{\lambda_i - \lambda} (t^{-\lambda_i} e_i)$ with $\lambda_i - \lambda \geq 0$. They are independent over $k[t]$, since the $e_i$ are independent over $k(t)$. So $M_m$ is free with basis $t^{-\lambda_i} e_i$, and $M_m / t M_m$ has a basis of weight vectors with exactly $\dim \operatorname{gr}^\lambda V_m$ of weight $\lambda$.

The bundle $r'\bar{\mathcal{L}}$ is ample over $\mathbb{P}^1$, because it is so over $\mathbb{A}^1$ by assumption and over $\mathbb{P}^1 \setminus \{0\}$ as the pullback of the ample $-r'K_X$. By Serre vanishing for the projective morphism $\bar\pi$ (Har77, Theorem III.8.8 and Proposition III.5.3) there is $m_0$ with $R^i \bar\pi_* \mathcal{O}(m\bar{\mathcal{L}}) = 0$ for $i > 0$ and $m \geq m_0$ divisible by $r'$. Since $\bar\pi$ is flat, cohomology and base change (Har77, Theorem III.12.11), applied by descending induction on $i$, gives $H^i(\bar{\mathcal{X}}_y, m\bar{\mathcal{L}}_y) = 0$ for $i > 0$ and all $y \in \mathbb{P}^1$, shows that $E_m$ is locally free, and gives $E_m \otimes k(y) = H^0(\bar{\mathcal{X}}_y, m\bar{\mathcal{L}}_y)$. At $y = 0$ this is $M_m / t M_m$, equivariantly, which proves part 1. The rank of $E_m$ is $h^0(X, -mK_X) = N_m$.

On $\mathbb{A}^1$ the bundle $E_m$ has the frame $f_i = t^{-\lambda_i} e_i$, and on $\mathbb{P}^1 \setminus \{0\} = \operatorname{Spec} k[t^{-1}]$ it has the frame of constant sections $e_i$ of $V_m \otimes k[t^{-1}]$. On the overlap $f_i = t^{-\lambda_i} e_i$, so $E_m$ is the sum of the line bundles $L_i$ with these transition functions. A global section of $L_i$ is $g(t) f_i$ with $g \in k[t]$ and $g(t) t^{-\lambda_i} \in k[t^{-1}]$, that is, $g$ a polynomial of degree at most $\lambda_i$. So $h^0(L_i) = \lambda_i + 1$ for $\lambda_i \geq 0$ and $0$ for $\lambda_i < 0$, and the same count for the twists $L_i(j)$ shows that $L_i \cong \mathcal{O}(\lambda_i)$. This proves part 2.

For part 3, $\deg E_m = \sum_i \lambda_i = w_m$. By the Leray spectral sequence and the vanishing of the higher direct images, $\chi(\bar{\mathcal{X}}, m\bar{\mathcal{L}}) = \chi(\mathbb{P}^1, E_m) = \sum_i (\lambda_i + 1) = w_m + N_m$. Finally, $N_m = \chi(X, -mK_X)$ for $m \geq m_0$ by the vanishing on the fibre at $\infty$, and by Snapper's theorem P7.1.4 the functions $q \mapsto \chi(\bar{\mathcal{X}}, q r' \bar{\mathcal{L}})$ and $q \mapsto \chi(X, -q r' K_X)$ are polynomials of degree at most $n + 1$ and $n$. The leading coefficient of $N_m$ is $V / n!$ by Theorem P7.1.17. $\square$

*Proof of Lemma 14.1.5.* Let $\mu \colon Y' \to Y$ be a resolution that is an isomorphism over the smooth locus $Y_{\mathrm{reg}}$ (Theorem 4.2.10). Since $Y$ is normal, $\mu_* \mathcal{O}_{Y'} = \mathcal{O}_Y$, and the sheaves $R^i \mu_* \mathcal{O}_{Y'}$ for $i > 0$ are supported on $Y \setminus Y_{\mathrm{reg}}$, which has codimension at least $2$. By the Leray spectral sequence and the projection formula,
$$\chi(Y', m\mu^*L) = \chi(Y, mL) + \sum_{i \geq 1} (-1)^i \chi(Y, R^i \mu_* \mathcal{O}_{Y'} \otimes \mathcal{O}(mL)),$$
and each term of the sum is a polynomial in $m$ of degree at most $d - 2$ by Theorem P7.1.4. By the Hirzebruch-Riemann-Roch theorem on the smooth variety $Y'$ (Har77, Appendix A, Theorem 4.1), $\chi(Y', m\mu^*L) = \int e^{m \mu^* L} \operatorname{td}(Y')$, and since $\operatorname{td}(Y') = 1 + \frac12 c_1(Y') + \dots$ with $c_1(Y') = -K_{Y'}$, its coefficients of $m^d$ and $m^{d-1}$ are $\frac{(\mu^*L)^d}{d!}$ and $-\frac{K_{Y'} \cdot (\mu^*L)^{d-1}}{2(d-1)!}$. Here $(\mu^*L)^d = L^d$, and by the projection formula (Ful98, Proposition 2.5) $K_{Y'} \cdot (\mu^*L)^{d-1} = \mu_* K_{Y'} \cdot L^{d-1} = K_Y \cdot L^{d-1}$, since $\mu$ is an isomorphism over $Y_{\mathrm{reg}}$ and so $\mu_* K_{Y'} = K_Y$ as Weil divisor classes. $\square$

*Proof of Theorem 14.1.6.* Apply Lemma 14.1.5 to $X$ and $L = -r'K_X$, and write $m = q r'$. By homogeneity of the intersection numbers,
$$N_m = \chi(X, -mK_X) = \frac{V}{n!} m^n - \frac{K_X \cdot (-K_X)^{n-1}}{2 (n-1)!} m^{n-1} + O(m^{n-2}),$$
and $-K_X \cdot (-K_X)^{n-1} = V$, which gives $a_0$ and $a_1$. Apply Lemma 14.1.5 to the normal projective variety $\bar{\mathcal{X}}$ of dimension $n + 1$ and $L = r'\bar{\mathcal{L}}$:
$$\chi(\bar{\mathcal{X}}, m\bar{\mathcal{L}}) = \frac{\bar{\mathcal{L}}^{n+1}}{(n+1)!} m^{n+1} - \frac{K_{\bar{\mathcal{X}}} \cdot \bar{\mathcal{L}}^n}{2 \cdot n!} m^n + O(m^{n-1}).$$
Now $K_{\bar{\mathcal{X}}} = K_{\bar{\mathcal{X}}/\mathbb{P}^1} + \bar\pi^* K_{\mathbb{P}^1}$ and $\bar\pi^* K_{\mathbb{P}^1}$ is $-2$ times the class of a fibre, whose intersection with $\bar{\mathcal{L}}^n$ is $(-K_X)^n = V$, computed on the fibre at $\infty$. So $-K_{\bar{\mathcal{X}}} \cdot \bar{\mathcal{L}}^n = -K_{\bar{\mathcal{X}}/\mathbb{P}^1} \cdot \bar{\mathcal{L}}^n + 2V$. By Lemma 14.1.4, $w_m = \chi(\bar{\mathcal{X}}, m\bar{\mathcal{L}}) - N_m$, so $b_0 = \bar{\mathcal{L}}^{n+1} / (n+1)!$ and
$$b_1 = \frac{-K_{\bar{\mathcal{X}}/\mathbb{P}^1} \cdot \bar{\mathcal{L}}^n + 2V}{2 \cdot n!} - \frac{V}{n!} = -\frac{K_{\bar{\mathcal{X}}/\mathbb{P}^1} \cdot \bar{\mathcal{L}}^n}{2 \cdot n!}.$$
Then
$$b_0 a_1 - b_1 a_0 = \frac{V}{2 (n!)^2} \Big( \frac{n}{n+1} \bar{\mathcal{L}}^{n+1} + \bar{\mathcal{L}}^n \cdot K_{\bar{\mathcal{X}}/\mathbb{P}^1} \Big),$$
using $\frac{1}{(n+1)! \, (n-1)!} = \frac{n}{n+1} \cdot \frac{1}{(n!)^2}$. Dividing by $a_0^2 = V^2 / (n!)^2$ gives $\operatorname{DF} = \frac{1}{2V} \big( \frac{n}{n+1} \bar{\mathcal{L}}^{n+1} + \bar{\mathcal{L}}^n \cdot K_{\bar{\mathcal{X}}/\mathbb{P}^1} \big) = \frac12 \operatorname{Fut}$. $\square$

*Proof of Lemma 14.1.7.* The divisor $\mathcal{X}_0 = \operatorname{div}(t)$ is $\mathbb{G}_m$-invariant, so $r'(\mathcal{L} + c\mathcal{X}_0)$ is linearized, it is ample over $\mathbb{A}^1$ because $\mathcal{X}_0$ is trivial over $\mathbb{A}^1$, and it agrees with $r'\mathcal{L}$ away from $\mathcal{X}_0$. A section of $m(\mathcal{L} + c\mathcal{X}_0)$ is a section of $m\mathcal{L}$ with a pole of order at most $mc$ along $\mathcal{X}_0$, so $H^0(\mathcal{X}, m(\mathcal{L} + c\mathcal{X}_0)) = t^{-mc} H^0(\mathcal{X}, m\mathcal{L}) = \bigoplus_\lambda t^{-(\lambda + mc)} F^\lambda V_m$. This is the filtration $F^{\lambda - mc} V_m$, and every weight moves up by $mc$, so the weight becomes $w_m + c m N_m$. The new coefficients are $b_0 + c a_0$ and $b_1 + c a_1$, and $(b_0 + c a_0) a_1 - (b_1 + c a_1) a_0 = b_0 a_1 - b_1 a_0$. For part 2, $H^0(X \times \mathbb{A}^1, p_1^*(-mK_X)) = V_m \otimes k[t]$, so $F^\lambda V_m = V_m$ for $\lambda \leq 0$ and $0$ for $\lambda > 0$, all weights are $0$, and $\operatorname{DF} = 0$. $\square$

### Exercises

1. (A) For the twisted trivial test configuration of Example 14.1.8 with $X = \mathbb{P}^1$ and $c = 1$, list the spaces $F^\lambda V_m$ and check $w_m = m(2m + 1)$ and $\operatorname{DF} = 0$ directly from Definition 14.1.3.
2. (A) In Example 14.1.9 take $c = 1$ and $m = 2$. Write down $F^\lambda V_2$ for all $\lambda$, check that $w_2 = -3$ and $N_2 = 5$, and check $w_2 = \chi(\bar{\mathcal{X}}, 2\bar{\mathcal{L}}) - N_2$ with the Riemann-Roch theorem P5.5.13 on the blown-up surface.
3. (A) Show that $\operatorname{DF}$ does not change when $w_m$ is replaced by $w_m + c m N_m$, that it is multiplied by $d$ when $w_m$ is replaced by $d w_m$, and that it changes sign when every weight changes sign.
4. (B) Let $\mathcal{X} = \{xy = t^2 z^2\} \subseteq \mathbb{P}^2 \times \mathbb{A}^1$, with $s \cdot ([x:y:z], t) = ([x : y : s^{-1} z], st)$ and $\mathcal{L} = \mathcal{O}(1)|_{\mathcal{X}}$. Show that this is a normal test configuration of the conic $\{xy = z^2\} \cong \mathbb{P}^1$ with $-K = \mathcal{O}(1)|$, whose central fibre is a pair of lines. Show that $N_m = 2m + 1$ and $w_m = m^2$, and deduce $\operatorname{Fut}(\mathcal{X}, \mathcal{L}) = \frac12$.
5. (B) Show that the filtration of a test configuration is multiplicative: $F^\lambda V_m \cdot F^\mu V_{m'} \subseteq F^{\lambda + \mu} V_{m + m'}$, and that $\bigoplus_{m, \lambda} t^{-\lambda} F^\lambda V_m$ is a finitely generated $k[t]$-algebra whose relative Proj over $\mathbb{A}^1$ is $\mathcal{X}$ when $r'\mathcal{L}$ is very ample over $\mathbb{A}^1$ and projectively normal.
6. (C) Let $E \subseteq X$ be a prime divisor that is Cartier, $\mathcal{X}$ the blow-up of $X \times \mathbb{A}^1$ along $E \times \{0\}$ with exceptional divisor $E'$, and $\mathcal{L} = \beta^* p_1^*(-K_X) - cE'$ for a rational $c > 0$ small enough that $\mathcal{L}$ is ample over $\mathbb{A}^1$. Show that $F^\lambda V_m = H^0(X, -mK_X - (mc + \lambda) E)$ for $-mc \leq \lambda \leq 0$, and deduce $w_m = -mcN_m + \sum_{j = 1}^{mc} h^0(X, -mK_X - jE)$. Check the formula against Example 14.1.9.

### Lean

None of the statements of this section is in Lean.

### Notes and history

Tian defined K-stability in 1997 for Fano manifolds, with special degenerations and the generalized Futaki invariant of Ding and Tian (Tia97). Donaldson gave the algebraic definition with test configurations and the weights $w_m$ (Don02), in a form that makes sense for every polarized variety. The intersection formula is due to Wang (Wan12) and Odaka (Oda13), and the proof with the vector bundle $E_m$ follows Boucksom, Hisamoto and Jonsson (BHJ17), who also study the filtrations $F^\bullet V_m$ in general. Conventions differ: some authors give $t$ weight $+1$, which changes the sign of $w_m$, and some normalize the invariant without the factor $2$; the sign of the invariant in Theorem 14.1.6 is the one of Xu25.
