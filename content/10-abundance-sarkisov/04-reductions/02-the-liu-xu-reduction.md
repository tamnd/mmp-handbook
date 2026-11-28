---
title: The Liu-Xu reduction
nodes: [MMM6KF309B]
sources: [Nak04, KM98, Laz04]
reads_with: [Nak04:V, KM98:3]
requires: [1.4, 2.5, P7.3, P7.5]
level: advanced
kind: theorem
status: drafted
drafted_by: writer@claude-opus-5-5
reviewed_by: []
---
## The Liu-Xu reduction

### Statement

Let $X$ be a normal projective variety of dimension $n$. For an $\mathbb{R}$-Cartier divisor $D$ the expression $D^k \cdot V$, for a closed subvariety $V$ of dimension $k$, is the intersection number of Definition P7.3.8 restricted to $V$.

**Definition 10.4.8 (numerical dimension of a nef divisor, Kawamata).** Let $D$ be a nef $\mathbb{R}$-Cartier divisor on $X$. Its *numerical dimension* is
$$\nu(D) = \max \{ k \in \{0, \ldots, n\} : D^k \cdot V > 0 \text{ for some closed subvariety } V \subseteq X \text{ of dimension } k \}.$$

By Theorem P7.3.11 every $D^k \cdot V$ is non-negative, so the condition is $D^k \cdot V \ne 0$. For $k = 0$ the number $D^0 \cdot V$ is the degree of a point, so $\nu(D) \ge 0$. For a nef divisor this numerical dimension agrees with Nakayama's $\kappa_\sigma(D)$ of Definition 1.4.22 and with $\max \{ k : D^k \cdot H^{n-k} \ne 0 \}$ for an ample $H$ (Nak04, Chapter V); on a surface it is the $\nu$ of Definition 2.5.21. By definition, $\nu(D) = 0$ if and only if $D \cdot C = 0$ for every curve $C$, that is $D \equiv 0$.

**Lemma 10.4.9 (an effective numerically trivial divisor is zero).** Let $D = \sum_i d_i D_i$ be an effective $\mathbb{R}$-divisor on $X$, $\mathbb{R}$-Cartier, with $D \equiv 0$. Then $D = 0$.

Lean: not yet in Lean.

**Theorem 10.4.10 (the Liu-Xu reduction).** Fix $d \ge 1$, and assume the nonvanishing conjecture in dimension $d$: for every projective lc pair $(X, \Delta)$ of dimension $d$ with $K_X + \Delta$ pseudo-effective, there is an effective $\mathbb{R}$-divisor $D$ with $K_X + \Delta \sim_{\mathbb{R}} D$. Then every projective lc pair $(X, \Delta)$ of dimension $d$ with $K_X + \Delta$ nef and $\nu(K_X + \Delta) \le 1$ has $K_X + \Delta$ semiample.

Node: MMM6KF309B · Lean: `MinimalModel.LiuXuReduction`

The nonvanishing conjecture is open in dimension $4$ and above, and so is abundance; the theorem is a reduction between two open statements. It is due to Liu and Xu (arXiv:2505.05250), a preprint.

**Proposition 10.4.11 (nonvanishing gives abundance for $\nu = 0$).** Assume the nonvanishing conjecture in dimension $d$. Let $(X, \Delta)$ be a projective lc pair of dimension $d$ with $K_X + \Delta$ nef and $\nu(K_X + \Delta) = 0$. Then $K_X + \Delta \sim_{\mathbb{R}} 0$; in particular $K_X + \Delta$ is semiample. If $\Delta$ is a $\mathbb{Q}$-divisor, then $K_X + \Delta \sim_{\mathbb{Q}} 0$.

Lean: not yet in Lean.

### Proof in words

For numerical dimension $0$ the argument is two lines. A nef divisor is pseudo-effective, so nonvanishing gives an effective $D$ with $K_X + \Delta \sim_{\mathbb{R}} D$. Then $D \equiv K_X + \Delta \equiv 0$, and an effective divisor that is numerically trivial is zero, because its degree against an ample complete intersection curve is a sum of positive multiples of its coefficients. So $K_X + \Delta \sim_{\mathbb{R}} 0$. The theorem of Nakayama and Gongyo proved earlier in this volume removes the nonvanishing hypothesis in this case.

For numerical dimension $1$ the effective divisor $D$ given by nonvanishing is again the starting point, but it need not be zero, and Liu and Xu analyse its support and the program run with it to produce the fibration that makes $K_X + \Delta$ semiample. Their proof is cited and not outlined here.

### Examples

**Example 10.4.12 (four lines in the plane).** Let $L_1, \ldots, L_4 \subseteq \mathbb{P}^2$ be four lines, no three through a point, and $\Delta = \frac34 (L_1 + L_2 + L_3 + L_4)$. The support is snc, since the lines meet in six distinct double points, and the coefficients are less than $1$, so $(\mathbb{P}^2, \Delta)$ is klt; by Theorem 4.6.18 its mld at a double point is $2 - \frac34 - \frac34 = \frac12$. With $\ell$ the class of a line, $K + \Delta \equiv -3\ell + 3\ell = 0$, so $K + \Delta$ is nef with $\nu = 0$. Here nonvanishing is visible: $\operatorname{Pic} \mathbb{P}^2 = \mathbb{Z} \ell$, so $4(K + \Delta) = 4K + 3 \sum L_i \sim -12 \ell + 12 \ell = 0$, and $K + \Delta \sim_{\mathbb{Q}} 0$, as Proposition 10.4.11 predicts.

**Example 10.4.13 (a product with a curve of genus 2).** Let $C$ be a smooth projective curve of genus $2$, $E$ an elliptic curve, $X = C \times E$ and $p \colon X \to C$ the projection. Then $K_X = p^* K_C$, since $K_E \sim 0$. For a fibre $\{c\} \times E$ of $p$, $K_X \cdot (\{c\} \times E) = 0$, and for a horizontal curve $C \times \{e\}$, $K_X \cdot (C \times \{e\}) = \deg K_C = 2$. So $K_X$ is nef and not numerically trivial. Its square is $p^* K_C \cdot p^* K_C = p^*(K_C \cdot K_C) = 0$, the pullback of the self-intersection of a divisor on a curve, so $\nu(K_X) = 1$. The linear system $|K_C|$ of a curve of genus $2$ is base point free, of degree $2$, so $K_X = p^* K_C$ is base point free and semiample, with Iitaka fibration $p$. So abundance holds, with $\kappa(K_X) = \nu(K_X) = 1$.

**Example 10.4.14 (a klt pair on the quadric with $\nu = 1$).** Let $X = \mathbb{P}^1 \times \mathbb{P}^1$, with $f_1$ the class of a fibre of the first projection $\mathrm{pr}_1$ and $f_2$ that of the second, so $K_X \equiv -2 f_1 - 2 f_2$. Choose four distinct fibres $F_1, \ldots, F_4$ of $\mathrm{pr}_1$ and four distinct fibres $G_1, \ldots, G_4$ of $\mathrm{pr}_2$, and put
$$\Delta = \frac34 \sum_{i=1}^4 F_i + \frac12 \sum_{j=1}^4 G_j \equiv 3 f_1 + 2 f_2.$$
The support is snc and every coefficient is less than $1$, so $(X, \Delta)$ is klt. Then $K_X + \Delta \equiv f_1$, which is nef with $f_1^2 = 0$ and $f_1 \cdot f_2 = 1$, so $\nu(K_X + \Delta) = 1$. Since $\operatorname{Pic} X = \mathbb{Z} f_1 \oplus \mathbb{Z} f_2$ has no torsion and $H^1(\mathcal{O}_X) = 0$, numerical and linear equivalence of $\mathbb{Q}$-divisors agree, and $4(K_X + \Delta) \sim 4 F_1 = \mathrm{pr}_1^* \mathcal{O}(4)$ is base point free. So $K_X + \Delta$ is semiample, with ample model $\mathrm{pr}_1 \colon X \to \mathbb{P}^1$, as Theorem 10.4.10 predicts.

### Proof

*Proof of Lemma 10.4.9.* Let $H$ be a very ample divisor on $X$ and $n = \dim X$. If $n = 1$, then $D \cdot \mathrm{pt}$ is the degree $\sum_i d_i \deg D_i$, which vanishes, so every $d_i = 0$. Let $n \ge 2$. By Bertini's theorem, the intersection $\Gamma = H_1 \cap \cdots \cap H_{n-1}$ of $n - 1$ general members of $|H|$ is a curve that avoids the singular locus of $X$, which has codimension at least $2$, and meets each $D_i$ in finitely many points, at least one, since $D_i \cdot H^{n-1} = \deg_H D_i > 0$. Near $\Gamma$ the variety $X$ is smooth and the divisors $D_i$ are Cartier, so
$$D \cdot \Gamma = \sum_i d_i \, (D_i \cdot \Gamma) = \sum_i d_i \deg_H D_i .$$
Since $D \equiv 0$ the left side is $0$, and since every $d_i \ge 0$ and every $\deg_H D_i > 0$, every $d_i$ is $0$. $\square$

*Proof of Theorem 10.4.10.* This is the main reduction of Liu and Xu (arXiv:2505.05250). It is cited. $\square$

*Proof of Proposition 10.4.11.* A nef class is a limit of ample classes by Theorem P7.3.11, part 2, so it lies in $\overline{\operatorname{Eff}}(X)$, and $K_X + \Delta$ is pseudo-effective. By the nonvanishing conjecture in dimension $d$ there is an effective $\mathbb{R}$-divisor $D$ with $K_X + \Delta \sim_{\mathbb{R}} D$. Since $\nu(K_X + \Delta) = 0$, $K_X + \Delta \equiv 0$ by Definition 10.4.8, so $D \equiv 0$, and $D$ is $\mathbb{R}$-Cartier because $K_X + \Delta$ is. By Lemma 10.4.9, $D = 0$, so $K_X + \Delta \sim_{\mathbb{R}} 0$. An $\mathbb{R}$-divisor that is $\mathbb{R}$-linearly trivial is semiample.

Let $\Delta$ be a $\mathbb{Q}$-divisor and write $K_X + \Delta = \sum_j r_j \operatorname{div}(f_j)$ with $r_j \in \mathbb{R}$ and rational functions $f_j$, which is possible because $K_X + \Delta \sim_{\mathbb{R}} 0$. Fix the $f_j$. The equations in the unknowns $(s_j)$ saying that $\sum_j s_j \operatorname{div}(f_j)$ has the same coefficient as $K_X + \Delta$ along each of the finitely many prime divisors involved form a linear system with rational coefficients and rational right side, since the coefficients of $\operatorname{div}(f_j)$ are integers and those of $K_X + \Delta$ are rational. It has the real solution $(r_j)$, so it has a rational solution $(s_j)$, and then $K_X + \Delta = \sum_j s_j \operatorname{div}(f_j) \sim_{\mathbb{Q}} 0$. $\square$

### Exercises

1. (A) Show that for a nef $\mathbb{R}$-Cartier divisor $D$ on a normal projective surface, Definition 10.4.8 agrees with Definition 2.5.21.
2. (A) Let $X = \mathbb{P}^1 \times \mathbb{P}^1 \times \mathbb{P}^1$ and $D = \mathrm{pr}_1^* \mathcal{O}(1) + \mathrm{pr}_2^* \mathcal{O}(1)$. Compute $\nu(D)$ from Definition 10.4.8 and from the formula $\max \{ k : D^k \cdot H^{3 - k} \ne 0 \}$ with $H = \mathcal{O}(1, 1, 1)$.
3. (B) Show that the effective hypothesis in Lemma 10.4.9 is needed: on the blow-up of $\mathbb{P}^2$ at a point give a nonzero $\mathbb{R}$-divisor $D = D_1 - D_2$ with $D_1, D_2 \ge 0$ and $D \equiv 0$, and explain where the proof fails.
4. (B) Let $(X, \Delta)$ be a projective klt surface pair with $K_X + \Delta$ nef and $\nu(K_X + \Delta) = 0$. Without using any conjecture, prove that $K_X + \Delta \sim_{\mathbb{R}} 0$ when $X$ is rational, using $H^1(\mathcal{O}_X) = 0$ on a resolution and the equality of numerical and linear equivalence there.
5. (B) In Example 10.4.14 replace the coefficients $\frac34$ and $\frac12$ by $a$ and $b$ in $[0, 1)$. Determine all $(a, b)$ for which $K_X + \Delta$ is nef, compute $\nu(K_X + \Delta)$ on each region, and give the ample model in each case.
6. (C) Let $S \to \mathbb{P}^1$ be a rational elliptic surface with a section, $F$ a fibre, so that $-K_S \sim F$. For $\Delta = \frac12 (F_1 + F_2 + F_3 + F_4) + \frac12 F_5$ with $F_i$ distinct smooth fibres, compute $K_S + \Delta$, show that it is nef with $\nu = 1$, and show that it is semiample with ample model the elliptic fibration.

### Lean

`MinimalModel.LiuXuReduction` in the project library states Theorem 10.4.10: for each $d$, the nonvanishing conjecture `NonVanishing d` implies that a projective lc pair of dimension $d$ with $K_X + \Delta$ nef and numerical dimension at most $1$ has $K_X + \Delta$ semiample. The numerical dimension there is Nakayama's $\kappa_\sigma$, which agrees with Definition 10.4.8 for a nef divisor. The statement is an implication between two open conjectures of the map. Lemma 10.4.9 and Proposition 10.4.11 are not formalised.

### Notes and history

The numerical dimension of a nef divisor is due to Kawamata, and Nakayama's $\kappa_\sigma$ extends it to pseudo-effective divisors (Nak04). Abundance for $\nu = 0$ was proved by Nakayama for klt pairs with rational coefficients and by Gongyo for lc pairs with real coefficients, unconditionally; Proposition 10.4.11 shows how little is needed once nonvanishing is assumed. Liu and Xu (arXiv:2505.05250, a preprint) prove the reduction for $\nu \le 1$, and in the same preprint abundance for smooth varieties of dimension at most $5$ with $\kappa \ge 0$ and $\nu \le 1$. The general expectation that nonvanishing implies abundance in all numerical dimensions is the subject of later preprints, recorded in the survey of the next section.
