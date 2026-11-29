---
title: The abundance conjecture
nodes: [MMPTP8SV13, MMMSGVFVJH]
sources: [Kaw85, Kol92, Fuj17d, Nak04, Laz04]
reads_with: [Kaw85:1, Fuj17d:4]
requires: [1.1, 1.4, 2.5, 7.2]
level: advanced
kind: theorem
status: drafted
drafted_by: writer@claude-opus-5-5
reviewed_by: []
---
## The abundance conjecture

### Statement

Throughout, $X$ is a normal projective variety of dimension $n$ over an algebraically closed field of characteristic $0$, and divisors are $\mathbb{R}$-Cartier unless said otherwise. The Kodaira dimension $\kappa(X, D)$ of a $\mathbb{Q}$-Cartier divisor is the Iitaka dimension of Definition 1.4.2, and for $D = K_X + \Delta$ it is written $\kappa(X, \Delta)$.

**Definition 10.1.1 (semiample divisors, numerical dimension).** A $\mathbb{Q}$-Cartier divisor $D$ is *semiample* if $|mD|$ is base point free for some $m \ge 1$ with $mD$ Cartier. An $\mathbb{R}$-Cartier divisor is *semiample* if it is $\mathbb{R}$-linearly equivalent to a combination $\sum_j r_j D_j$ with $r_j > 0$ and $D_j$ semiample Cartier divisors. For a nef divisor $D$ and an ample divisor $H$, the *numerical dimension* of $D$ is
$$\nu(D) = \max\{ k \in \{0, \dots, n\} : D^k \cdot H^{n-k} \ne 0 \}.$$

The number $\nu(D)$ does not depend on $H$: for nef $D$ the numbers $D^k \cdot H^{n-k}$ are nonnegative, and $D^k \cdot H^{n-k} > 0$ for one ample $H$ if and only if $D^k \not\equiv 0$ as a cycle class, which does not involve $H$. For nef $D$ the number $\nu(D)$ agrees with the numerical dimension $\kappa_\sigma(D)$ of Definition 1.4.22 and with Definition 2.5.21 on surfaces (Nak04, Chapter V). A semiample divisor $D$ has $\kappa(X, D) = \nu(D)$, both being the dimension of the image of the morphism that $|mD|$ defines.

**Conjecture 10.1.2 (abundance).** Let $(X, \Delta)$ be a projective lc pair of dimension $n$ with $K_X + \Delta$ nef. Then $K_X + \Delta$ is semiample.

Node: MMPTP8SV13 · Lean: `MinimalModel.Abundance`

This is Conjecture 1.1.31 of Volume 1. It is open for $n \ge 4$. It holds for $n \le 3$, by Theorem 10.1.6 below and the theorem of Section 2, and in every dimension when $K_X + \Delta$ is big and $(X, \Delta)$ is klt, by the base point free theorem (Corollary 7.2.5), and when $\nu(K_X + \Delta) = 0$, by Section 4. The first two statements below turn the conjecture into an equality of two numbers.

**Lemma 10.1.3 (numerical dimension zero).** Let $D$ be a nef divisor on a projective variety $X$ with $\nu(D) = 0$. Then $D \equiv 0$.

Lean: not yet in Lean.

**Proposition 10.1.4 (the Kodaira dimension is at most the numerical dimension).** Let $D$ be a nef $\mathbb{Q}$-Cartier divisor on a normal projective variety $X$. Then $\kappa(X, D) \le \nu(D)$.

Lean: not yet in Lean.

**Theorem 10.1.5 (Kawamata).** Let $(X, \Delta)$ be a projective klt pair with $\Delta$ a $\mathbb{Q}$-divisor and $K_X + \Delta$ nef. If $\kappa(X, \Delta) = \nu(K_X + \Delta)$, then $K_X + \Delta$ is semiample.

Lean: not yet in Lean.

So for a klt pair with rational coefficients, Conjecture 10.1.2 is the equality $\kappa(X, \Delta) = \nu(K_X + \Delta)$, and by Proposition 10.1.4 it is the inequality $\kappa(X, \Delta) \ge \nu(K_X + \Delta)$. The case $\nu = 0$ of this inequality is the statement $\kappa \ge 0$, the nonvanishing conjecture (Conjecture 1.1.30).

**Theorem 10.1.6 (abundance for surfaces).** Let $(X, \Delta)$ be a projective lc surface pair with $K_X + \Delta$ nef. Then $K_X + \Delta$ is semiample, and $\kappa(X, K_X + \Delta) = \nu(K_X + \Delta)$ when $\Delta$ is a $\mathbb{Q}$-divisor.

Node: MMMSGVFVJH · Lean: `MinimalModel.SurfaceAbundance`

This is Theorem 2.5.22 of Volume 2, where it is proved; for smooth surfaces with $\Delta = 0$ the cases $\kappa = 0$ and $\kappa = 1$ are Theorem 2.5.4 and Theorem 2.5.5.

### Proof in words

A nef divisor with $D \cdot H^{n-1} = 0$ is zero on every curve: a curve lies on a member of $|H|$ for $H$ very ample enough, and the hypothesis restricts to each component of that member, so induction on the dimension reduces to curves, where nef of degree zero means degree zero. For the inequality $\kappa \le \nu$, a multiple $mD$ is, after resolving the base locus, a base point free part $M$ plus an effective fixed part $F$; the part $M$ is pulled back from the image of the Iitaka map, of dimension $\kappa$, so $M^\kappa$ is a positive multiple of a general fibre, and adding the effective $F$ only increases the intersection numbers against nef classes.

Kawamata's theorem is the hard direction: a nef divisor with as many sections as its numerical dimension allows is semiample. Its proof uses the Iitaka fibration to write $K_X + \Delta$ as a pullback of a nef and big divisor from the base, up to a divisor supported in the fibres, and the base point free theorem on the base with Kawamata's subadjunction for the fibration.

### Examples

**Example 10.1.7 (curves).** Let $X$ be a smooth projective curve of genus $g$ and $\Delta = \sum_j d_j p_j$ with $0 \le d_j \le 1$, so $(X, \Delta)$ is lc. The divisor $K_X + \Delta$ is nef if and only if $\deg(K_X + \Delta) = 2g - 2 + \sum_j d_j \ge 0$. If the degree is positive, $K_X + \Delta$ is ample. If it is zero, then either $g = 1$ and $\Delta = 0$, and $K_X \sim 0$, or $g = 0$ and $\sum_j d_j = 2$; in the second case every divisor of degree zero on $\mathbb{P}^1$ is linearly trivial, so $K_X + \Delta \sim_{\mathbb{R}} 0$, a combination of the trivial divisor, semiample. So abundance holds for curves, and $\kappa = \nu \in \{0, 1\}$.

**Example 10.1.8 (the lc hypothesis is needed).** Let $E$ be an elliptic curve, $L$ a line bundle of degree $0$ on $E$ that is not torsion, $X = \mathbb{P}_E(\mathcal{O}_E \oplus L)$ with projection $\pi \colon X \to E$, and $C_0, C_1$ the two disjoint sections given by the two summands. Since $\operatorname{Pic} X = \mathbb{Z} C_1 \oplus \pi^* \operatorname{Pic} E$, write $C_0 \sim C_1 + \pi^* M$. Restricting to $C_1$, which is disjoint from $C_0$, gives $\mathcal{O}_{C_1} \cong N_{C_1} \otimes M$, so $M \cong N_{C_1}^{-1}$, a line bundle of degree $0$ that is not torsion, because $N_{C_1} \cong L^{\pm 1}$. Adjunction on $C_1$ gives $(K_X + C_1)|_{C_1} = K_{C_1} = 0$, and writing $K_X = -2C_1 + \pi^* N'$ gives $N' = N_{C_1}$, so
$$K_X \sim -2C_1 + \pi^* N_{C_1} \sim -C_1 - C_0.$$
For $\Delta = C_0 + C_1$ the pair is lc (snc with coefficients $1$) and $K_X + \Delta \sim 0$, semiample. For $\Delta' = 2C_0$, which is not a boundary, $K_X + \Delta' \sim C_0 - C_1 \sim \pi^* M$ is numerically trivial, so nef with $\nu = 0$, but no multiple of $\pi^* M$ has a section, since $M$ is not torsion and $\pi_* \mathcal{O}_X = \mathcal{O}_E$. So $\kappa(X, K_X + \Delta') = -\infty < 0 = \nu$.

**Example 10.1.9 (the adjoint form is needed).** On the elliptic curve $E$ of Example 10.1.8, the divisor $D$ of degree $0$ with $\mathcal{O}_E(D) \cong L$ is nef with $\nu(D) = 0$ and $\kappa(E, D) = -\infty$. It is not of the form $K_E + \Delta$ with $(E, \Delta)$ lc: such a $\Delta$ would be effective of degree $0$, hence $0$, and $K_E \sim 0 \not\sim D$. So Conjecture 10.1.2 is a statement about adjoint divisors only.

**Example 10.1.10 (a product).** Let $X = C \times S$ with $C$ a curve of genus $g \ge 2$ and $S$ a K3 surface. Then $K_X = p^* K_C + q^* K_S \sim p^* K_C$, which is semiample, with $\kappa = \nu = 1$, and the Iitaka fibration is the projection $p \colon X \to C$, whose fibres $S$ have $K_S \sim 0$. For an ample $H$ on $X$, $K_X^2 \cdot H = (p^* K_C)^2 \cdot H = 0$ and $K_X \cdot H^2 = (2g - 2)\, (H|_{S})^2 > 0$, which gives $\nu(K_X) = 1$ directly.

### Proof

*Lemma 10.1.3.* Replace $H$ by a very ample multiple; this does not change the vanishing of $D \cdot H^{n-1}$. The proof is by induction on $n = \dim X$, for all projective varieties. For $n = 1$, $D \cdot H^0 = \deg D = 0$ and $D \equiv 0$. Let $n \ge 2$ and let $C \subset X$ be an irreducible curve. Replacing $H$ by $mH$ for $m$ large, there is a member $H' \in |H|$ that contains $C$, since $H^0(X, \mathcal{O}_X(mH) \otimes \mathcal{I}_C) \ne 0$ for $m$ large. Write $H' = \sum_j c_j H'_j$ with $c_j > 0$ and $H'_j$ prime divisors, which are projective varieties of dimension $n - 1$. Then
$$0 = D \cdot H^{n-1} = D \cdot H^{n-2} \cdot H' = \sum_j c_j \, (D|_{H'_j}) \cdot (H|_{H'_j})^{n-2},$$
and each term is nonnegative, because $D|_{H'_j}$ is nef and $H|_{H'_j}$ is very ample. So each term vanishes, and by induction $D|_{H'_j} \equiv 0$ for every $j$. The curve $C$ lies in some $H'_j$, so $D \cdot C = 0$. Since $C$ was arbitrary, $D \equiv 0$.

*Proposition 10.1.4.* If $\kappa(X, D) = -\infty$ there is nothing to prove. Otherwise let $k = \kappa(X, D)$ and choose $m$ with $mD$ Cartier such that the rational map defined by $|mD|$ has image of dimension $k$ (Definition 1.4.2 and Theorem 1.4.12). Let $\mu \colon X' \to X$ be a resolution of $X$ and of the base locus of $|mD|$, so that $\mu^*(mD) = M + F$ with $|M|$ base point free, defining a morphism $\varphi \colon X' \to \mathbb{P}^N$ with image $Y$ of dimension $k$, and $F \ge 0$. Let $H$ be ample on $X$ and $H' = \mu^* H$, which is nef. A general linear subspace $\Lambda \subset \mathbb{P}^N$ of codimension $k$ meets $Y$ in finitely many general points $y_1, \dots, y_s$, $s \ge 1$, so $M^k$ is represented by the cycle $\varphi^{-1}(\Lambda) = \sum_j G_j$, where $G_j$ is the fibre over $y_j$, a cycle of dimension $n - k$. A general fibre is not contained in the exceptional locus of $\mu$, so each component of $G_j$ maps birationally onto its image in $X$, and $H'^{n-k} \cdot G_j > 0$. So $M^k \cdot H'^{n-k} > 0$. Next,
$$(M + F)^k - M^k = \sum_{j=0}^{k-1} (M + F)^j \cdot M^{k-1-j} \cdot F,$$
and each term, multiplied by $H'^{n-k}$, is the intersection of the effective divisor $F$ with nef classes ($M$, $M + F = \mu^*(mD)$ and $H'$), so it is nonnegative. Hence
$$m^k \, D^k \cdot H^{n-k} = (\mu^* mD)^k \cdot H'^{n-k} \ge M^k \cdot H'^{n-k} > 0$$
by the projection formula, and $\nu(D) \ge k$.

*Theorem 10.1.5.* This is Kaw85, Theorem 1.1, where a nef divisor with $\kappa = \nu$ is called *abundant*. The proof is not reproduced here; Fuj17d, Chapter 4, gives it in the generality of lc pairs.

*Theorem 10.1.6.* This is Theorem 2.5.22. The equality $\kappa = \nu$ follows from semiampleness, as noted after Definition 10.1.1.

### Exercises

1. (A) Let $X = \mathbb{P}^1 \times \mathbb{P}^1$ and $D = aF_1 + bF_2$ with $a, b \ge 0$, where $F_1, F_2$ are the two rulings. Compute $\nu(D)$ and $\kappa(X, D)$, and check Proposition 10.1.4.
2. (A) In Example 10.1.8, compute $C_0^2$, $C_1^2$ and $K_X^2$, and check that $K_X + C_0 + C_1 \sim 0$ by adjunction on $C_0$ as well.
3. (B) Let $X$ be the blow-up of $\mathbb{P}^2$ at nine general points, so that $-K_X$ is nef with $K_X^2 = 0$. Show that $\nu(-K_X) = 1$ and $\kappa(X, -K_X) = 0$. Explain why this does not contradict Conjecture 10.1.2.
4. (B) Show that the conclusion of Lemma 10.1.3 fails without nefness: find a divisor $D$ on a surface with $D \cdot H = 0$ for an ample $H$ and $D \not\equiv 0$.
5. (B) Let $(X, \Delta)$ be a projective klt pair with $\Delta$ a $\mathbb{Q}$-divisor and $K_X + \Delta$ nef and big. Deduce from Theorem 10.1.5 and the equality $\kappa = n$ for big divisors that $K_X + \Delta$ is semiample, and compare with Corollary 7.2.5.
6. (C) Let $X = C_1 \times C_2 \times C_3$ with $C_1$ of genus $0$, $C_2$ of genus $1$ and $C_3$ of genus $2$, and $\Delta = \frac12 (p \times C_2 \times C_3) + \frac32 (q \times C_2 \times C_3)$ for two points $p \ne q$ of $C_1$. Show that $(X, \Delta)$ is not lc, that $K_X + \Delta$ is semiample anyway, and compute $\nu(K_X + \Delta)$.

### Lean

Conjecture 10.1.2 is `MinimalModel.Abundance`, a statement with the dimension as an argument: for every projective lc pair of dimension $n$ with $K_X + \Delta$ nef, $K_X + \Delta$ is semiample. Theorem 10.1.6 is `MinimalModel.SurfaceAbundance`. Both are definitions of propositions without proofs. Lemma 10.1.3, Proposition 10.1.4 and Theorem 10.1.5 are not in the library.

### Notes and history

The conjecture goes back to the classification of surfaces, where it is the theorem of Enriques and Kodaira that the canonical divisor of a minimal surface of nonnegative Kodaira dimension is semiample. The name abundance and the form with $\kappa = \nu$ are from Kawamata, whose theorem Kaw85 reduces the conjecture for klt pairs to the inequality $\kappa \ge \nu$; Fujino extended it to lc pairs (Fuj17d). Example 10.1.8 is the standard example of a ruled surface over an elliptic curve; with $\Delta = C_0 + C_1$ it is a log Calabi-Yau surface, and it reappears in Section 4. The conjecture is open from dimension 4 on, even for smooth varieties with $\Delta = 0$; the case $\nu = 0$ is known in every dimension (Section 4), and the generalized form of Lazić and Peternell is treated in later volumes.
