---
title: Properness and projectivity
nodes: []
sources: [BHLLX21, LXZ22, CP21, XZ20, ABHLX20, AHLH23, Xu25]
reads_with: []
requires: [14.1, 14.4, 12.2, P3.13]
level: research
kind: theorem
status: drafted
drafted_by: writer@claude-opus-5-5
reviewed_by: []
---
## Properness and projectivity

### Statement

The good moduli space $M^{\mathrm{Kps}}_{n, V}$ of Section 2 is a separated algebraic space of finite type. This section states that it is proper, by the work of Blum, Halpern-Leistner, Liu and Xu together with the finite generation of Liu, Xu and Zhuang, and that it is projective, because the Chow-Mumford line bundle descends to an ample line bundle on it, by the work of Codogni and Patakfalvi, Xu and Zhuang, and Liu, Xu and Zhuang. The degree of the Chow-Mumford line bundle is computed for families of points on the line, and the filling of a family with colliding points shows properness in the smallest case. Notation is that of Section 2.

**Theorem 14.5.21 (properness; Blum, Halpern-Leistner, Liu and Xu; Liu, Xu and Zhuang; cited).** The good moduli space $M^{\mathrm{Kps}}_{n, V}$ is proper over $k$. Equivalently: let $R$ be a discrete valuation ring essentially of finite type over $k$ with fraction field $K$, and $X_K$ a K-semistable Fano variety over $K$. Then there is a finite extension $R \subseteq R'$ of discrete valuation rings, with fraction field $K'$, and a family $X_{R'} \to \operatorname{Spec} R'$ in $\mathcal{M}^{\mathrm{Kss}}_{n, V}(R')$ with generic fibre $X_K \otimes_K K'$, and the special fibre can be chosen K-polystable. BHLLX21 proves this assuming that the minimizer of the H-invariant gives a finitely generated graded ring, and LXZ22 proves that, as in Theorem 14.4.20.

Lean: not yet in Lean.

**Definition 14.5.22 (the Chow-Mumford line bundle).** Let $f \colon (X, \Delta) \to B$ be a $\mathbb{Q}$-Gorenstein family of log Fano pairs of relative dimension $n$ over a normal proper variety $B$. The *Chow-Mumford line bundle*, or CM line bundle, is the $\mathbb{Q}$-line bundle
$$\lambda_{\mathrm{CM}} = -f_* \big( (-(K_{X/B} + \Delta))^{n + 1} \big)$$
on $B$, the pushforward of the intersection of $n + 1$ copies of $-(K_{X/B} + \Delta)$, defined through the Knudsen-Mumford expansion of $\det f_* \mathcal{O}(-m r(K_{X/B} + \Delta))$, or through the Deligne pairing. Its formation commutes with base change. If $B$ is a smooth projective curve, then $\deg \lambda_{\mathrm{CM}} = -(-(K_{X/B} + \Delta))^{n + 1}$. The same construction on the stack $\mathcal{M}^{\mathrm{Kss}}_{n, V}$ gives a $\mathbb{Q}$-line bundle $\lambda_{\mathrm{CM}}$ on the stack.

**Theorem 14.5.23 (projectivity; Codogni and Patakfalvi; Xu and Zhuang; Liu, Xu and Zhuang; cited).** The $\mathbb{Q}$-line bundle $\lambda_{\mathrm{CM}}$ on $\mathcal{M}^{\mathrm{Kss}}_{n, V}$ descends to a $\mathbb{Q}$-line bundle $\Lambda_{\mathrm{CM}}$ on $M^{\mathrm{Kps}}_{n, V}$, and $\Lambda_{\mathrm{CM}}$ is ample. So $M^{\mathrm{Kps}}_{n, V}$ is a projective scheme. In particular, for a family of K-semistable log Fano pairs over a smooth projective curve $B$, $\deg \lambda_{\mathrm{CM}} \ge 0$, with equality if and only if the K-polystable degenerations of the fibres are all isomorphic. Positivity is CP21 and XZ20, ampleness on the K-moduli space is XZ20 given properness, and properness is Theorem 14.5.21.

Lean: not yet in Lean.

**Lemma 14.5.24 (the CM degree of a family of points on the line).** Let $B$ be a smooth projective curve, $X = \mathbb{P}^1 \times B$ with projection $f$ to $B$, $s$ the class of $\{\infty\} \times B$ and $F$ the class of a fibre $\mathbb{P}^1 \times \{b\}$. For $i = 1, \dots, m$ let $D_i$ be the graph of a morphism $\varphi_i \colon B \to \mathbb{P}^1$ of degree $e_i \ge 0$, and let $\Delta = \sum_i c_i D_i$ with $c_i \in (0, 1)$ and $c = \sum_i c_i < 2$. Then $D_i \equiv s + e_i F$, and
$$-(-(K_{X/B} + \Delta))^2 = 2(2 - c) \sum_i c_i e_i.$$
If every fibre $(\mathbb{P}^1, \Delta_b)$ is klt, then $(X, \Delta) \to B$ is a $\mathbb{Q}$-Gorenstein family of log Fano pairs, and this number is $\deg \lambda_{\mathrm{CM}}$.

Lean: not yet in Lean.

### Proof in words

Properness is a Langton type argument. Given $X_K$, the minimal model program gives some family over $R$ with a Fano special fibre, after a finite base change. If the special fibre is K-unstable, its optimal degeneration of Theorem 14.4.20 tells how to modify the family: one replaces the special fibre by a degeneration along the minimizer of the H-invariant, through an elementary modification of the family along the corresponding valuation. Blum, Halpern-Leistner, Liu and Xu show that a numerical invariant of the special fibre improves at each step and that the process stops, provided that the minimizer has a finitely generated graded ring. This is the theory of $\Theta$-stratifications of Halpern-Leistner, and the finite generation is the theorem of Liu, Xu and Zhuang. Once a K-semistable filling exists, the K-polystable degeneration of Theorem 14.4.28 of its special fibre gives a K-polystable filling, and separatedness from Section 2 makes its image in $M^{\mathrm{Kps}}_{n, V}$ unique.

Projectivity has two parts. First, $\lambda_{\mathrm{CM}}$ descends. A $\mathbb{Q}$-line bundle on a stack with a good moduli space descends if the stabilizer of every closed point acts trivially on its fibre, and at a K-polystable point the weight of a one-parameter subgroup on the fibre of $\lambda_{\mathrm{CM}}$ is a positive multiple of the Futaki invariant of the product test configuration, which is zero by Theorem 14.4.27. Second, $\Lambda_{\mathrm{CM}}$ is ample. Codogni and Patakfalvi prove that the degree of $\lambda_{\mathrm{CM}}$ on a curve is nonnegative for families of K-semistable pairs and positive for families of uniformly K-stable pairs with maximal variation, with a lower bound in terms of $\delta$. Xu and Zhuang extend the positivity to the whole K-moduli space through the K-polystable degenerations and a careful analysis of the boundary, and ampleness follows by the Nakai-Moishezon criterion on the proper space.

On the projective line everything is explicit. The CM degree of a product family with moving sections is the intersection number of Lemma 14.5.24, and it is positive as soon as one section with positive weight moves.

### Examples

**Example 14.5.25 (the CM line bundle of four points on the line).** Fix $c \in (0, \frac12)$. Let $B = \mathbb{P}^1$ with coordinate $\mu$, and on $X = \mathbb{P}^1 \times B$ let $D_1$, $D_2$, $D_3$ be the constant sections $0$, $1$, $\infty$, with $e_i = 0$, and $D_4$ the graph of the identity, with $e_4 = 1$. Put $\Delta = c(D_1 + D_2 + D_3 + D_4)$. Over $\mu \notin \{0, 1, \infty\}$ the four points are distinct, and over $\mu \in \{0, 1, \infty\}$ two points collide to a point of multiplicity $2$. So every fibre is K-semistable by Example 14.5.19, and $(X, \Delta) \to B$ is a family in the stack of that example. By Lemma 14.5.24,
$$\deg \lambda_{\mathrm{CM}} = 2(2 - 4c) \cdot c \cdot 1 = 4c(1 - 2c) > 0.$$
The fibre over $\mu$ is the pair $(\mathbb{P}^1, c(0 + 1 + \infty + \mu))$, whose $j$-invariant is
$$j(\mu) = 256 \frac{(\mu^2 - \mu + 1)^3}{\mu^2 (\mu - 1)^2},$$
a rational function of degree $6$. So the classifying map $B \to M = \mathbb{P}(2, 3) \cong \mathbb{P}^1_j$ has degree $6$, and $\deg \Lambda_{\mathrm{CM}} = \frac{4c(1 - 2c)}{6} = \frac{2c(1 - 2c)}{3} > 0$ on $\mathbb{P}^1_j$, in the normalization where $\Lambda_{\mathrm{CM}}$ pulls back to $\lambda_{\mathrm{CM}}$. A $\mathbb{Q}$-line bundle of positive degree on a curve is ample, as Theorem 14.5.23 predicts. The three fibres over $\mu \in \{0, 1, \infty\}$ are K-semistable and not K-polystable, and they all map to the point $j = \infty$.

**Example 14.5.26 (a filling after a collision).** Fix $c \in (0, \frac12)$, let $R = k[\pi]_{(\pi)}$, and consider the divisor $D = [0] + [\pi] + [2\pi] + [1]$ on $\mathbb{P}^1_R$. Its generic fibre has four distinct points, so $(\mathbb{P}^1_K, cD_K)$ is K-stable. Its special fibre is $3 \cdot 0 + 1$, and $(\mathbb{P}^1, c(3 \cdot 0 + 1))$ is K-unstable by Example 14.5.19. The change of coordinate $z \mapsto z/\pi$ over $K$ sends $D_K$ to $[0] + [1] + [2] + [1/\pi]$, which extends over $R$ with special fibre $0 + 1 + 2 + \infty$. This is a K-stable filling, the one that Theorem 14.5.21 provides; here no base change is needed. In the language of the proof in words, the destabilizing point $0$ of weight $3c > 2c$ is blown up in the total space $\mathbb{P}^1_R$, and the strict transform of the special fibre is contracted, which is the elementary modification along $\operatorname{ord}_0$. The $j$-invariant of the generic fibre tends to $j(2)$, the value at the cross-ratio of the limit points $0$, $1$, $\infty$, $2$, so the filling is the limit in $\mathbb{P}^1_j$.

### Proof

*Proof of Theorem 14.5.21 (outline).* This is the argument of the proof in words; see BHLLX21 for the reduction to finite generation, LXZ22 for the finite generation, and Xu25 for the assembly. $\square$

*Proof of Theorem 14.5.23 (outline).* This is the argument of the proof in words; see CP21, XZ20 and Xu25. $\square$

*Proof of Lemma 14.5.24.* On $X = \mathbb{P}^1 \times B$, $s^2 = 0$, $F^2 = 0$ and $s \cdot F = 1$, and the numerical classes of divisors are spanned by $s$ and $F$ together with pullbacks from $B$, which are multiples of $F$ numerically. The graph $D_i$ meets a fibre in one point, so $D_i \cdot F = 1$, and it meets $\{\infty\} \times B$ in the $e_i$ points of $\varphi_i^{-1}(\infty)$, counted with multiplicity, so $D_i \cdot s = e_i$. Writing $D_i \equiv a s + b F$ gives $a = 1$ and $b = e_i$. The relative canonical divisor is the pullback of $K_{\mathbb{P}^1}$, so $-K_{X/B} \equiv 2s$. Then
$$L = -(K_{X/B} + \Delta) \equiv (2 - c) s - \Big( \sum_i c_i e_i \Big) F, \qquad L^2 = -2 (2 - c) \sum_i c_i e_i.$$
If the fibres are klt, then $X \to B$ is smooth and projective with fibres $\mathbb{P}^1$, $K_{X/B} + \Delta$ is $\mathbb{Q}$-Cartier as $X$ is smooth, no $D_i$ contains a fibre, and $-(K_{X_b} + \Delta_b)$ has degree $2 - c > 0$, so the family is a $\mathbb{Q}$-Gorenstein family of log Fano pairs. By Definition 14.5.22, $\deg \lambda_{\mathrm{CM}} = -L^2$. $\square$

### Exercises

1. (A) In Lemma 14.5.24, show that $\deg \lambda_{\mathrm{CM}} = 0$ if all sections are constant, and that $\deg \lambda_{\mathrm{CM}}$ does not change if a constant automorphism of $\mathbb{P}^1$ is applied to all sections.
2. (A) Show that the $j$-function of Example 14.5.25 is invariant under the six maps $\mu \mapsto \mu, 1 - \mu, 1/\mu, 1/(1 - \mu), \mu/(\mu - 1), (\mu - 1)/\mu$, and that its fibre over a general point has six elements.
3. (B) In Example 14.5.25, replace $B$ by a smooth projective curve $B'$ and $D_4$ by the graph of a morphism $B' \to \mathbb{P}^1$ of degree $e \ge 1$. Compute $\deg \lambda_{\mathrm{CM}}$, the degree of the classifying map to $\mathbb{P}^1_j$, and check that $\deg \Lambda_{\mathrm{CM}}$ is the same as in the example.
4. (B) On $\mathbb{P}^1 \times \mathbb{P}^1 \to B = \mathbb{P}^1$ let $D_0$ and $D_\infty$ be the constant sections $0$ and $\infty$ and $D_1$ the diagonal, and put $\Delta = \frac13 (D_0 + D_\infty + D_1)$. Show that all fibres over $b \ne 0, \infty$ are isomorphic and K-stable, that the fibres over $0$ and $\infty$ are K-unstable, and that $\deg \lambda_{\mathrm{CM}} > 0$. Explain why this does not contradict Theorem 14.5.23.
5. (B) In Example 14.5.26, replace $D$ by $[0] + [\pi] + [\pi^2] + [1]$. Find a K-semistable filling, decide whether a base change is needed, and decide whether the special fibre of the filling is K-polystable.
6. (C) Let $c \in (0, \frac12)$. Show directly that every family of four distinct points over $\operatorname{Spec} K$ extends, after a finite base change, to a family over $R$ whose special fibre is K-semistable for the weight $c$, and that the K-polystable special fibre is unique. Compare with the properness of the $j$-line.

### Lean

The statements of this section are not in Lean, and the map of the project has no node for the K-moduli space or the CM line bundle.

### Notes and history

The CM line bundle was introduced by Paul and Tian, after Tian's definition of K-stability, as the line bundle whose weight is the Donaldson-Futaki invariant. Properness of the K-moduli space was reduced by Blum, Halpern-Leistner, Liu and Xu (BHLLX21) to a finite generation statement for the minimizer of the H-invariant, and the theorem of Liu, Xu and Zhuang (LXZ22) completed the proof. Positivity of the CM line bundle was proved by Codogni and Patakfalvi (CP21) for families of uniformly K-stable Fano varieties, and by Xu and Zhuang (XZ20) on the K-moduli space, with ampleness on the proper K-moduli space; with properness this gives projectivity. For smoothable Fano varieties the proper K-moduli space was first built by Li, Wang and Xu, and Odaka, with analytic methods. Earlier, Fujiki and Schumacher, and Phong, Ross and Sturm, had studied the positivity of the CM line bundle over moduli of Kähler-Einstein manifolds.
