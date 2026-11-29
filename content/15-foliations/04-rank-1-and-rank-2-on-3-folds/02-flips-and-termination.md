---
title: Foliated flips, termination and minimal models for rank 2 foliations
nodes: []
sources: [CS21, SS22, Spi20, CS26, KM98]
reads_with: []
requires: [15.3, 1.5, 4.2, 8.1, 8.3, 8.4, 8.6]
level: research
kind: theorem
status: drafted
drafted_by: writer@claude-opus-5-5
reviewed_by: []
---
## Foliated flips, termination and minimal models for rank 2 foliations

### Statement

The notation is that of the previous section: $(\mathcal{F}, \Delta)$ is a foliated pair on a normal projective variety, and $a(E, \mathcal{F}, \Delta)$ and $\epsilon(E)$ are the foliated discrepancy and the invariance index of a divisor $E$ over $X$. If $\phi \colon X \dashrightarrow X'$ is a birational map, the *transformed pair* $(\mathcal{F}', \Delta')$ has $\mathcal{F}'$ the foliation that agrees with $\mathcal{F}$ where $\phi$ is an isomorphism, and $\Delta' = \phi_* \Delta$.

**Definition 15.4.13 (foliated flips and the foliated MMP).** Let $(\mathcal{F}, \Delta)$ be a foliated pair on a $\mathbb{Q}$-factorial projective variety $X$.

1. A *$(K_{\mathcal{F}} + \Delta)$-flipping contraction* is a small birational contraction $\varphi \colon X \to Z$ of an extremal ray $R$ with $(K_{\mathcal{F}} + \Delta) \cdot R < 0$, as in Definition 8.1.1 with $K_X + \Delta$ replaced by $K_{\mathcal{F}} + \Delta$. Its *flip* is a small birational morphism $\varphi^+ \colon X^+ \to Z$ from a normal variety such that, for the transformed pair $(\mathcal{F}^+, \Delta^+)$ on $X^+$, the divisor $K_{\mathcal{F}^+} + \Delta^+$ is $\mathbb{Q}$-Cartier and $\varphi^+$-ample, as in Definition 8.1.2.
2. A *step* of the $(K_{\mathcal{F}} + \Delta)$-MMP is the contraction of a $(K_{\mathcal{F}} + \Delta)$-negative extremal ray when it is divisorial, its flip when it is small, and the end of the program when it is of fibre type, in which case the contraction is a *foliated Mori fibre space*.
3. A *minimal model* is the output of a finite sequence of steps on which the transformed divisor $K_{\mathcal{F}'} + \Delta'$ is nef.

**Theorem 15.4.14 (existence of foliated flips; Cascini and Spicer; cited).** Let $\mathcal{F}$ be a co-rank one foliation on a $\mathbb{Q}$-factorial projective 3-fold $X$ and $\Delta \ge 0$ such that $(\mathcal{F}, \Delta)$ is F-dlt. Let $\varphi \colon X \to Z$ be a $(K_{\mathcal{F}} + \Delta)$-flipping contraction. Then the $(K_{\mathcal{F}} + \Delta)$-flip exists (CS21, Theorem 1.1). If $X$ is klt and $\mathcal{F}$ is terminal, the flip exists by the earlier theorem of Spicer (Spi20, Theorem 1.5).

Lean: not yet in Lean.

**Theorem 15.4.15 (minimal models of foliated pairs of general type; Cascini and Spicer; cited).** Let $\mathcal{F}$ be a co-rank one foliation on a $\mathbb{Q}$-factorial projective 3-fold $X$, and $\Delta = A + B$ with $(\mathcal{F}, \Delta)$ F-dlt, $A \ge 0$ an ample $\mathbb{Q}$-divisor and $B \ge 0$. If $K_{\mathcal{F}} + \Delta \sim_{\mathbb{Q}} D$ for some $\mathbb{Q}$-divisor $D \ge 0$, then $(\mathcal{F}, \Delta)$ has a minimal model (CS21, Theorem 1.2). The varieties produced by the program are $\mathbb{Q}$-factorial and klt, even though $X$ is only assumed $\mathbb{Q}$-factorial (CS21, Theorem 11.3).

Lean: not yet in Lean.

**Theorem 15.4.16 (termination of F-dlt flips; Spicer and Svaldi; cited).** Let $X$ be a $\mathbb{Q}$-factorial quasi-projective 3-fold and $(\mathcal{F}, \Delta)$ an F-dlt pair of co-rank one on $X$. Then there is no infinite sequence of $(K_{\mathcal{F}} + \Delta)$-flips starting from $(\mathcal{F}, \Delta)$ (SS22, Theorem 0.5).

Lean: not yet in Lean.

**Theorem 15.4.17 (base point freeness and non-vanishing; cited).** Let $\mathcal{F}$ be a co-rank one foliation on a $\mathbb{Q}$-factorial projective variety $X$ of dimension at most three, and $\Delta = A + B$ with $(\mathcal{F}, \Delta)$ F-dlt, $A \ge 0$ an ample $\mathbb{Q}$-divisor and $B \ge 0$.

1. If $K_{\mathcal{F}} + \Delta$ is nef, then it is semi-ample (CS21, Theorem 1.3).
2. If $\dim X = 3$ and $K_{\mathcal{F}} + \Delta$ is pseudo-effective, then $K_{\mathcal{F}} + \Delta \sim_{\mathbb{Q}} D$ for some $D \ge 0$ (SS22, Theorem 0.6).

Lean: not yet in Lean.

The ample part $A$ cannot be omitted. A foliation with $K_{\mathcal{F}}$ nef and big need not have $K_{\mathcal{F}}$ semi-ample, already on surfaces (McQ08, Corollary IV.2.3), and $\epsilon K_{\mathcal{F}}$ need not be $\mathbb{Q}$-linearly equivalent to a boundary $\Delta$ with $(\mathcal{F}, \Delta)$ F-dlt, since the components of such a divisor may be invariant.

**Theorem 15.4.18 (abundance for numerically trivial pairs; Cascini and Spicer; cited).** Let $\mathcal{F}$ be a co-rank one foliation on a projective 3-fold $X$ and $(\mathcal{F}, \Delta)$ a log canonical foliated pair with $c_1(K_{\mathcal{F}} + \Delta) = 0$. Then $\kappa(K_{\mathcal{F}} + \Delta) = 0$ (CS21, Theorem 1.7).

Lean: not yet in Lean.

**Theorem 15.4.19 (F-dlt modifications and F-terminalisations; Cascini and Spicer; cited).** Let $\mathcal{F}$ be a co-rank one foliation on a normal projective variety $X$ of dimension at most three.

1. For a foliated pair $(\mathcal{F}, \Delta)$ there is a birational morphism $\pi \colon Y \to X$ from a $\mathbb{Q}$-factorial klt variety such that, for the transformed foliation $\mathcal{G}$ and the $\pi$-exceptional prime divisors $E_i$, the pair $(\mathcal{G}, \pi^{-1}_* \Delta + \sum_i \epsilon(E_i) E_i)$ is F-dlt and
$$K_{\mathcal{G}} + \pi^{-1}_* \Delta + \sum_i \epsilon(E_i) E_i + G = \pi^*(K_{\mathcal{F}} + \Delta), \quad G \ge 0.$$
If $(\mathcal{F}, \Delta)$ is log canonical, $\pi$ extracts only divisors with $a(E_i, \mathcal{F}, \Delta) = -\epsilon(E_i)$ (CS21, Theorem 1.4).
2. There is a birational morphism $\pi \colon Y \to X$ from a $\mathbb{Q}$-factorial klt variety such that the transformed foliation $\mathcal{G}$ is F-dlt, canonical and terminal along $\operatorname{Sing} Y$, and $K_{\mathcal{G}} + E = \pi^* K_{\mathcal{F}}$ with $E \ge 0$ (CS21, Theorem 1.5).

Lean: not yet in Lean.

**Lemma 15.4.20 (discrepancies do not decrease under a foliated flip).** Let $\varphi \colon X \to Z$ be a $(K_{\mathcal{F}} + \Delta)$-flipping contraction with flip $\varphi^+ \colon X^+ \to Z$, and $(\mathcal{F}^+, \Delta^+)$ the transformed pair. For every divisor $E$ over $X$,
$$a(E, \mathcal{F}, \Delta) \le a(E, \mathcal{F}^+, \Delta^+),$$
and the inequality is strict if the centre of $E$ on $X$ lies in $\operatorname{Exc} \varphi$ or the centre of $E$ on $X^+$ lies in $\operatorname{Exc} \varphi^+$.

Lean: not yet in Lean.

**Corollary 15.4.21 (flips preserve the foliated singularities).** In Lemma 15.4.20, if $(\mathcal{F}, \Delta)$ is terminal, canonical or log canonical, then so is $(\mathcal{F}^+, \Delta^+)$. If $(\mathcal{F}, \Delta)$ is F-dlt and $X$ is a 3-fold, then $(\mathcal{F}^+, \Delta^+)$ is F-dlt (CS21, Lemma 3.11).

Lean: not yet in Lean.

**Proposition 15.4.22 (the foliation of a fibration over a curve).** Let $X$ be a normal $\mathbb{Q}$-factorial projective 3-fold, $f \colon X \to B$ a surjective morphism with connected fibres to a smooth projective curve, and $\mathcal{F}$ the induced foliation.

1. A curve $C \subset X$ not contained in $\operatorname{Sing} X$ is tangent to $\mathcal{F}$ if and only if $f(C)$ is a point.
2. For every $b \in B$ there is an open neighbourhood $U$ of $b$ with $K_{\mathcal{F}} \sim K_X + (f^* b)_{\mathrm{red}}$ on $f^{-1}(U)$.
3. If every fibre of $f$ is reduced, then $K_{\mathcal{F}} = K_X - f^* K_B$. The $K_{\mathcal{F}}$-MMP over $B$ and the $K_X$-MMP over $B$ are the same program: they have the same negative extremal rays, the same contractions and the same flips, and every fibre stays reduced. If $X$ is klt, each flip exists by Theorem 8.3.10.

Lean: not yet in Lean.

### Proof in words

The existence of flips is the main theorem of CS21, and it is cited. Its proof reduces the existence of a $(K_{\mathcal{F}} + \Delta)$-flip to the existence of a classical flip. Near the flipping locus the flipping curves are tangent to $\mathcal{F}$, and the invariant surfaces through them, the separatrices, give a divisor $\Theta$ such that the flipping contraction is a $(K_X + \Theta)$-flipping contraction for a log canonical pair. The classical flip of Volume 8 then is the foliated flip. The construction of the separatrices along the whole flipping locus uses formal methods (CS21, Section 3.2). Termination in Theorem 15.4.16 is proved by special termination along the non-klt locus and a difficulty function, as in the classical case of Theorem 8.4.21.

Lemma 15.4.20 is the argument of Lemma 8.4.2 with $K_X$ replaced by $K_{\mathcal{F}}$. The two pairs have the same transform on a common resolution, so the difference of the two pullbacks is an exceptional divisor, and the negativity lemma gives its sign. Corollary 15.4.21 follows, since a flip is an isomorphism in codimension one and does not change the invariance of a divisor.

Proposition 15.4.22 is Lemma 15.4.7 of the previous section, applied over a small open subset of $B$ on which $K_B$ and the point $b$ are principal.

### Examples

**Example 15.4.23 (the blow-up of a point in a product).** Let $B$ be a smooth projective curve, $X_0 = \mathbb{P}^2 \times B$ with the foliation $\mathcal{F}_0$ induced by the projection, and $\sigma \colon X \to X_0$ the blow-up of a point $q$ in the fibre $S_0$ over $0 \in B$, with exceptional divisor $E \cong \mathbb{P}^2$. A local parameter at $0$ pulls back to a function vanishing to order one at $q$, so the fibre of $X$ over $0$ is $S_0' + E$, which is reduced. By Proposition 15.4.22, $K_{\mathcal{F}} = K_X - f^* K_B$, and with $K_X = \sigma^* K_{X_0} + 2E$ (Theorem P3.12.32 in dimension three),
$$K_{\mathcal{F}} = \sigma^* K_{\mathcal{F}_0} + 2E.$$
So $a(E, \mathcal{F}_0) = 2$. For a line $\lambda \subset E$, $K_{\mathcal{F}} \cdot \lambda = 2 E \cdot \lambda = -2$. The ray of $\lambda$ is $K_{\mathcal{F}}$-negative, its contraction is $\sigma$, a divisorial contraction, and the next step is the foliated Mori fibre space $X_0 \to B$, with $K_{\mathcal{F}_0} \cdot \ell = -3$ for a line $\ell$ in a fibre. The foliated program and the classical program of $X$ over $B$ coincide, as Proposition 15.4.22 says.

**Example 15.4.24 (a non-reduced fibre).** Let $S$ be the surface obtained from $\mathbb{P}^1 \times \mathbb{P}^1$ by blowing up a point $q$ of a fibre $\Phi$ of the first projection, and then the point where the strict transform of $\Phi$ meets the first exceptional curve. The fibre of $g \colon S \to \mathbb{P}^1$ over $g(q)$ is $\Phi'' + E_1' + 2E_2$, with $\Phi''^2 = E_1'^2 = -2$, $E_2^2 = -1$, $\Phi'' \cdot E_1' = 0$ and $\Phi'' \cdot E_2 = E_1' \cdot E_2 = 1$. Let $X = S \times \mathbb{P}^1$ and $f = g \circ \operatorname{pr}_1$, so the fibre of $f$ over $g(q)$ has the component $E_2 \times \mathbb{P}^1$ of multiplicity $2$. By Lemma 15.4.7,
$$K_{\mathcal{F}} = K_X - f^* K_{\mathbb{P}^1} - E_2 \times \mathbb{P}^1.$$
For $C = E_1' \times \{t\}$, $K_X \cdot C = K_S \cdot E_1' = 0$ and $(E_2 \times \mathbb{P}^1) \cdot C = E_2 \cdot E_1' = 1$, so $K_{\mathcal{F}} \cdot C = -1$. For $C' = E_2 \times \{t\}$, $K_X \cdot C' = -1$ and $(E_2 \times \mathbb{P}^1) \cdot C' = -1$, so $K_{\mathcal{F}} \cdot C' = 0$. The foliated program contracts the divisor $E_1' \times \mathbb{P}^1$, a step that is $K_X$-trivial, while the classical program contracts $E_2 \times \mathbb{P}^1$, which is $K_{\mathcal{F}}$-trivial. The two programs differ, as Proposition 15.4.22 allows when a fibre is not reduced. The surface version of this computation is worked out in the next chapter.

### Proof

*Lemma 15.4.20.* Fix $E$ and choose a normal variety $W$ with proper birational morphisms $p \colon W \to X$ and $q \colon W \to X^+$ with $\varphi \circ p = \varphi^+ \circ q =: h$, such that the centre of $E$ on $W$ is a divisor. The transforms of $\mathcal{F}$ and of $\mathcal{F}^+$ on $W$ are the same foliation $\mathcal{H}$, since $\mathcal{F}$ and $\mathcal{F}^+$ agree on the open set where the flip is an isomorphism. The strict transforms of $\Delta$ and of $\Delta^+$ on $W$ are the same divisor $\Delta_W$. So
$$K_{\mathcal{H}} + \Delta_W = p^*(K_{\mathcal{F}} + \Delta) + \sum_F a(F, \mathcal{F}, \Delta) F = q^*(K_{\mathcal{F}^+} + \Delta^+) + \sum_F a(F, \mathcal{F}^+, \Delta^+) F,$$
the sums over the prime divisors $F$ of $W$ exceptional over $X$. These are also the divisors exceptional over $X^+$, since $\varphi$ and $\varphi^+$ are small. Put
$$\Theta = p^*(K_{\mathcal{F}} + \Delta) - q^*(K_{\mathcal{F}^+} + \Delta^+) = \sum_F \left( a(F, \mathcal{F}^+, \Delta^+) - a(F, \mathcal{F}, \Delta) \right) F.$$
Then $h_* \Theta = 0$. The divisor $-\Theta = q^*(K_{\mathcal{F}^+} + \Delta^+) - p^*(K_{\mathcal{F}} + \Delta)$ is $h$-nef, since $K_{\mathcal{F}^+} + \Delta^+$ is $\varphi^+$-ample and $-(K_{\mathcal{F}} + \Delta)$ is $\varphi$-ample. The negativity lemma, Theorem 1.5.22, gives $\Theta \ge 0$, which is the inequality.

For strictness, let $z \in \varphi(\operatorname{Exc} \varphi)$. By the dichotomy in the negativity lemma (KM98, Lemma 3.39), either $h^{-1}(z) \subseteq \operatorname{Supp} \Theta$ or $h^{-1}(z) \cap \operatorname{Supp} \Theta = \emptyset$. Suppose the second holds. Then $p^*(K_{\mathcal{F}} + \Delta) \equiv q^*(K_{\mathcal{F}^+} + \Delta^+)$ on curves in $h^{-1}(z)$. Take a curve $C_W \subseteq h^{-1}(z)$ mapping onto a flipping curve $C \subseteq \varphi^{-1}(z)$. Then $p^*(K_{\mathcal{F}} + \Delta) \cdot C_W = \deg(C_W / C) (K_{\mathcal{F}} + \Delta) \cdot C < 0$, while $q^*(K_{\mathcal{F}^+} + \Delta^+) \cdot C_W \ge 0$, since $q(C_W)$ is a point or a curve contracted by $\varphi^+$. This is a contradiction. So $h^{-1}(z) \subseteq \operatorname{Supp} \Theta$ for every $z \in \varphi(\operatorname{Exc} \varphi) = \varphi^+(\operatorname{Exc} \varphi^+)$. If the centre of $E$ on $X$ lies in $\operatorname{Exc} \varphi$, or its centre on $X^+$ lies in $\operatorname{Exc} \varphi^+$, then $E \subseteq h^{-1}(\varphi(\operatorname{Exc} \varphi)) \subseteq \operatorname{Supp} \Theta$, and the coefficient of $E$ in $\Theta$ is positive.

*Corollary 15.4.21.* A divisor $E$ exceptional over $X^+$ is exceptional over $X$, since $\varphi^+$ and $\varphi$ are small. Its invariance index $\epsilon(E)$ is computed by the foliation $\mathcal{H}$ on a model where $E$ is a divisor, so it is the same for $\mathcal{F}$ and $\mathcal{F}^+$. The components of $\Delta^+$ are the strict transforms of the components of $\Delta$, with the same coefficients and the same invariance. Lemma 15.4.20 gives $a(E, \mathcal{F}^+, \Delta^+) \ge a(E, \mathcal{F}, \Delta)$, so each of the three inequalities $a > 0$, $a \ge 0$ and $a \ge -\epsilon(E)$ passes from $(\mathcal{F}, \Delta)$ to $(\mathcal{F}^+, \Delta^+)$. The statement on F-dlt pairs is cited.

*Proposition 15.4.22.* For (1), suppose $f(C)$ is a point $b$, and let $x$ be a general point of $C$. If $x \in \operatorname{Sing} \mathcal{F}$, then $C \subseteq \operatorname{Sing} \mathcal{F}$ and $C$ is tangent. Otherwise $\mathcal{F}$ is regular at $x$, and the component $D$ of $f^{-1}(b)$ through $x$ is an invariant divisor by Lemma 15.4.7, smooth at $x$ for general $x$, so it is the leaf through $x$ and $T_x C \subseteq T_x D = T_{\mathcal{F}, x}$. Conversely, $df$ kills $T_{X/B}$, and $f^* T_B$ is torsion-free, so $df$ kills its saturation $T_{\mathcal{F}}$. If $C$ is tangent and not contained in $\operatorname{Sing} \mathcal{F}$, then $d(f|_C) = 0$ at a general point of $C$, and $f(C)$ is a point. The foliation is regular where $f$ is smooth and $X$ is smooth, and by generic smoothness (Theorem P3.12.12) this holds outside finitely many fibres. So a curve in $\operatorname{Sing} \mathcal{F} \setminus \operatorname{Sing} X$ lies in a finite union of fibres and, being irreducible, in one fibre.

For (2), choose an affine open $U \ni b$ such that $f^{-1}(b)$ is the only non-reduced fibre over $U$, $K_U \sim 0$, and $b$ is a principal divisor on $U$, say $b = \operatorname{div}(t)$. Then $f^* K_B \sim 0$ and $f^* b = \operatorname{div}(t \circ f) \sim 0$ on $f^{-1}(U)$, and Lemma 15.4.7 gives $K_{\mathcal{F}} = K_X - f^* K_B - f^* b + (f^* b)_{\mathrm{red}} \sim K_X + (f^* b)_{\mathrm{red}}$ there.

For (3), the formula is Lemma 15.4.7 with all the correction terms zero. The divisor $f^* K_B$ is zero on every curve contracted by $f$, so $K_{\mathcal{F}}$ and $K_X$ are numerically equal over $B$, and they define the same negative extremal rays of $\overline{NE}(X / B)$ and the same contractions (Corollary 7.5.4 for $K_X$). If $\varphi \colon X \to Z$ is a flipping contraction over $B$ and $X^+ \to Z$ is the $K_X$-flip, then $K_{\mathcal{F}^+} = K_{X^+} - f^{+*} K_B$ is ample over $Z$, so it is the $K_{\mathcal{F}}$-flip. A flip is an isomorphism in codimension one, so the multiplicities of the fibre components of $X^+$ are those of $X$. A divisorial contraction over $B$ removes one vertical or horizontal prime divisor and keeps the multiplicities of the others. So every fibre stays reduced, and the formula holds at every step. By Corollary 8.1.20 each model of the $K_X$-MMP of a $\mathbb{Q}$-factorial klt $X$ is again $\mathbb{Q}$-factorial and klt, and Theorem 8.3.10 gives the flips.

### Exercises

1. (A) Show that the statement of Lemma 15.4.20 holds also for a divisorial contraction $X \to X'$ of a $(K_{\mathcal{F}} + \Delta)$-negative extremal ray, with strict inequality for the contracted divisor.
2. (A) In Example 15.4.23, compute $K_{\mathcal{F}} \cdot \ell'$ for the strict transform $\ell'$ of a line in $S_0$ through $q$, and show that the ray of $\ell'$ is not extremal in $\overline{NE}(X)$.
3. (B) Let $f \colon X \to T$ be a semistable family of surfaces over a curve, as in Definition 8.6.1. Show that $K_{\mathcal{F}} = K_{X/T}$ for the induced foliation, and deduce that the program of Theorem 8.6.4 is a $K_{\mathcal{F}}$-MMP over $T$.
4. (B) In Example 15.4.24, describe the 3-fold obtained by the contraction of $E_1' \times \mathbb{P}^1$ and its singular locus, and compute $K_{\mathcal{F}}$ on the image of $E_2 \times \{t\}$.
5. (B) Let $(\mathcal{F}, \Delta)$ be a canonical foliated pair and $\varphi$ a flipping contraction. Using Lemma 15.4.20, show that $(\mathcal{F}^+, \Delta^+)$ is terminal at every point of $\operatorname{Exc} \varphi^+$ outside the centres of divisors with discrepancy $0$ over $X$ that do not meet $\operatorname{Exc} \varphi$.
6. (C) Let $f \colon X \to B$ be as in Proposition 15.4.22 with all fibres reduced and $X$ klt. Show that a minimal model of $\mathcal{F}$ over $B$ exists, using Theorem 8.4.21 for termination, and identify its general fibre with the minimal model of the general fibre of $f$.

### Lean

None of the statements of this section is in Lean. Lemma 15.4.20 would follow the formal proof of the classical lemma once foliated discrepancies are defined, since its only input is the negativity lemma.

### Notes and history

The existence of flips for F-dlt pairs (CS21, Theorem 1.1) completed the program begun by Spicer (Spi20), who had proved the cone and contraction theorems and the existence of flips for terminal foliations. The F-dlt condition is the foliated analogue of dlt. Spicer and Svaldi proved termination and deduced non-vanishing, connectedness of the non-klt locus and a foliated Mori hyperbolicity theorem (SS22, Theorems 0.5 to 0.8). The survey CS26 describes the construction of flips through separatrices and through the meromorphic first integrals of the rank one case. For the comparison of the foliated and classical programs on fibrations see also the next chapter, where the foliation is induced by a morphism of arbitrary relative dimension.
