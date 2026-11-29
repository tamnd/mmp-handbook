---
title: b-divisors and lc-trivial fibrations
nodes: []
sources: [Amb04, Kaw98, FM00, Kol13]
reads_with: [Amb04:1, Amb04:2, FM00:2]
requires: [4.1, 4.2, 4.6, 10.1, P8.5]
level: advanced
kind: theorem
status: drafted
drafted_by: writer@claude-opus-5-5
reviewed_by: []
---
## b-divisors and lc-trivial fibrations

### Statement

Throughout the volume $k$ is an algebraically closed field of characteristic $0$, and a variety is an integral separated scheme of finite type over $k$. A *contraction* is a projective morphism $f \colon X \to Z$ of normal varieties with $f_* \mathcal{O}_X = \mathcal{O}_Z$. Sub-pairs and their discrepancies are as in Definition 4.1.3 and Definition 4.1.4: a sub-pair $(X, B)$ is a normal variety with a $\mathbb{Q}$-divisor $B$, possibly with negative coefficients, such that $K_X + B$ is $\mathbb{Q}$-Cartier. It is *sub-lc* (*sub-klt*) if $a(E, X, B) \geq -1$ (respectively $> -1$) for every divisor $E$ over $X$. A *model* of a normal variety $X$ is a normal variety $Y$ with a proper birational morphism $Y \to X$; a morphism of models is a morphism over $X$.

**Definition 12.1.1 (b-divisors).** Let $X$ be a normal variety. A *b-divisor* $\mathbf{D}$ on $X$ is a family of $\mathbb{Q}$-Weil divisors $\mathbf{D}_Y$, one on every model $Y$ of $X$, such that $g_* \mathbf{D}_{Y'} = \mathbf{D}_Y$ for every morphism of models $g \colon Y' \to Y$. The divisor $\mathbf{D}_Y$ is the *trace* of $\mathbf{D}$ on $Y$. Equivalently, $\mathbf{D}$ assigns a coefficient $\operatorname{mult}_E \mathbf{D}$ to every divisor $E$ over $X$ (Definition 4.1.11), only finitely many of them nonzero on each model.

1. If $D$ is a $\mathbb{Q}$-Cartier divisor on a model $Y$, its *Cartier closure* $\overline{D}$ is the b-divisor with trace $h^* D$ on every model $h \colon Y' \to Y$ over $Y$, and with trace $p_* h^* D$ on a model $Y''$ dominated by such a $Y'$ through $p \colon Y' \to Y''$.
2. $\mathbf{D}$ *descends* to $Y$ if $\mathbf{D}_Y$ is $\mathbb{Q}$-Cartier and $\mathbf{D} = \overline{\mathbf{D}_Y}$. It is *b-$\mathbb{Q}$-Cartier* if it descends to some model.
3. If $X$ is projective over a variety $S$, then $\mathbf{D}$ is *b-nef* over $S$ if it descends to a model $Y$ with $\mathbf{D}_Y$ nef over $S$, and *b-semiample* over $S$ if it descends to a model $Y$ with $\mathbf{D}_Y$ semiample over $S$.

Two examples are used all the time. Fix a nonzero rational top form $\omega$ on $X$. The *canonical b-divisor* $\mathbf{K}$ has trace $\mathbf{K}_Y = \operatorname{div}_Y(\omega)$. For a sub-pair $(X, B)$, the *crepant b-divisor* $\mathbf{B}^X$ has trace $\mathbf{B}^X_Y$ defined by $K_Y + \mathbf{B}^X_Y = g^*(K_X + B)$ and $g_* \mathbf{B}^X_Y = B$, with $K_Y$ and $K_X$ given by $\omega$, so that $\operatorname{mult}_E \mathbf{B}^X = -a(E, X, B)$. Then $\mathbf{K} + \mathbf{B}^X = \overline{K_X + B}$ descends to $X$.

**Definition 12.1.2 (lc-trivial fibration).** An *lc-trivial fibration* $f \colon (X, B) \to Z$ is a contraction $f \colon X \to Z$ with a sub-pair $(X, B)$ such that:

1. $(X, B)$ is sub-lc over the generic point of $Z$: $a(E, X, B) \geq -1$ for every divisor $E$ over $X$ whose centre on $X$ dominates $Z$;
2. there is a $\mathbb{Q}$-Cartier $\mathbb{Q}$-divisor $L$ on $Z$ with $K_X + B \sim_{\mathbb{Q}} f^* L$;
3. for a log resolution $\mu \colon W \to X$ of $(X, B)$, with $K_W + B_W = \mu^*(K_X + B)$ and $B_W^{< 1}$ the part of $B_W$ with coefficients less than $1$, the sheaf $(f \mu)_* \mathcal{O}_W(\lceil - B_W^{< 1} \rceil)$ has rank $1$.

The divisor $L$ is part of the data. Condition 3 does not depend on the log resolution (Amb04, Section 2), and the next lemma shows that it holds in the cases of interest.

**Lemma 12.1.3 (the rank condition).** Let $f \colon X \to Z$ be a contraction and $(X, B)$ a sub-pair that is sub-lc over the generic point of $Z$. If every component of $B$ that dominates $Z$ has a nonnegative coefficient, then condition 3 of Definition 12.1.2 holds.

Lean: not yet in Lean.

**Definition 12.1.4 (discriminant and moduli parts).** Let $f \colon (X, B) \to Z$ be an lc-trivial fibration and $P$ a prime divisor on $Z$. The generic point of $P$ is a regular point of $Z$, so $P$ is Cartier over a neighbourhood of it and $f^* P$ is defined there. Put
$$t_P = \sup\{ t \in \mathbb{R} : (X, B + t f^* P) \text{ is sub-lc over a neighbourhood of the generic point of } P \},$$
where sub-lc over an open set $U \subseteq Z$ means sub-lc on $f^{-1}(U)$. The *discriminant* of $f$ is $B_Z = \sum_P (1 - t_P) P$. With $K_Z$ given by a fixed rational top form, the *moduli part* is the $\mathbb{Q}$-divisor $M_Z = L - K_Z - B_Z$. By construction,
$$K_X + B \sim_{\mathbb{Q}} f^*(K_Z + B_Z + M_Z).$$

**Lemma 12.1.5 (the discriminant is well defined).** Let $f \colon (X, B) \to Z$ be an lc-trivial fibration.

1. For every prime divisor $P$ on $Z$, $t_P$ is a rational number. If $\mu \colon W \to X$ is a log resolution of $(X, B + f^* P)$ over a neighbourhood of the generic point of $P$, then $t_P = \min_E (1 - b_E) / m_E$, the minimum over the prime divisors $E$ on $W$ that lie over $P$, where $b_E$ is the coefficient of $E$ in $B_W$ and $m_E > 0$ is its coefficient in $\mu^* f^* P$.
2. $t_P = 1$ for all but finitely many $P$, so $B_Z$ is a $\mathbb{Q}$-divisor and $M_Z$ is a $\mathbb{Q}$-divisor.
3. If $B$ is effective and $(X, B)$ is lc over a neighbourhood of the generic point of $P$, then $0 \leq 1 - t_P \leq 1$. In particular $B_Z$ is a boundary when $B$ is effective and $(X, B)$ is lc.

Lean: not yet in Lean.

**Lemma 12.1.6 (the discriminant and moduli b-divisors).** Let $f \colon (X, B) \to Z$ be an lc-trivial fibration. For a model $\sigma \colon Z' \to Z$, let $X'$ be a resolution of the main component of $X \times_Z Z'$, with $\nu \colon X' \to X$ and $f' \colon X' \to Z'$, and define $B_{X'}$ by $K_{X'} + B_{X'} = \nu^*(K_X + B)$.

1. $f' \colon (X', B_{X'}) \to Z'$ is an lc-trivial fibration with $L' = \sigma^* L$.
2. Its discriminant $B_{Z'}$ does not depend on the choice of $X'$.
3. The divisors $B_{Z'}$ are the traces of a b-divisor $\mathbf{B}$ on $Z$, the *discriminant b-divisor*, and the divisors $M_{Z'} = \sigma^* L - K_{Z'} - B_{Z'}$, with $K_{Z'}$ given by the fixed top form, are the traces of a b-divisor $\mathbf{M}$, the *moduli b-divisor*.
4. $\mathbf{K} + \mathbf{B} + \mathbf{M} = \overline{L}$.

Lean: not yet in Lean.

### Proof in words

The discriminant is a log canonical threshold computed over the generic point of each prime divisor of the base, so it is read off a log resolution as in Theorem 4.6.3. Over a dense open subset of the base the log resolution is smooth and its boundary is relatively snc, so a general fibre divisor has threshold $1$, and only the finitely many divisors outside this open set contribute. The moduli part is whatever is left over when $L$ is compared with $K_Z + B_Z$. On a higher model of the base, the threshold of a divisor $P'$ that is not exceptional is computed over the same open set as before, where nothing has changed but a crepant modification of $X$; crepant modifications do not change discrepancies (Proposition 4.1.14). So the discriminants on all models fit together into a b-divisor, and so do the moduli parts, because $L$ is pulled back.

### Examples

**Example 12.1.7 (a product).** Let $Z$ be a normal variety, $D$ a $\mathbb{Q}$-divisor on $Z$ with $K_Z + D$ $\mathbb{Q}$-Cartier, $X = \mathbb{P}^1 \times Z$ with $f$ the second projection, $H_c = \{c\} \times Z$, and $B = H_0 + H_\infty + f^* D$. Since $K_X = \operatorname{pr}_1^* K_{\mathbb{P}^1} + f^* K_Z$ and $H_0 + H_\infty = \operatorname{pr}_1^*([0] + [\infty]) \sim - \operatorname{pr}_1^* K_{\mathbb{P}^1}$, one gets $K_X + B \sim_{\mathbb{Q}} f^*(K_Z + D)$, with $L = K_Z + D$. Let $P$ be a prime divisor on $Z$ with coefficient $d_P$ in $D$. Over a neighbourhood of the generic point of $P$, $Z$ is smooth and $P$ is the only component of $D$, so $H_0 + H_\infty + f^* P$ is snc there and the coefficients of $B + t f^* P$ are $1$, $1$ and $d_P + t$. By Theorem 4.2.12 and Corollary 4.2.13 the pair is sub-lc there exactly when $d_P + t \leq 1$. So $t_P = 1 - d_P$, $B_Z = D$ and $M_Z = 0$. On a model $\sigma \colon Z' \to Z$ take $X' = \mathbb{P}^1 \times Z'$; then $B_{X'} = H_0 + H_\infty + f'^* D'$ with $K_{Z'} + D' = \sigma^*(K_Z + D)$, so $\mathbf{B}_{Z'} = D'$ and $\mathbf{M} = 0$. The discriminant b-divisor is the crepant b-divisor of $(Z, D)$, and $\mathbf{K} + \mathbf{B}$ descends to $Z$.

**Example 12.1.8 (four points with a moving cross-ratio).** Let $X = \mathbb{P}^1_x \times \mathbb{P}^1_z$, with $f$ the projection to the coordinate $z$, let $H_c = \{x = c\}$ and $\Gamma = \{x = z\}$, the diagonal, and
$$B = \tfrac12 (H_0 + H_1 + H_\infty + \Gamma).$$
Write $h$ for the class of $H_c$ and $\varphi$ for the class of a fibre $f^*[c]$. Then $K_X \sim -2h - 2\varphi$, $\Gamma \sim h + \varphi$, and $B \sim_{\mathbb{Q}} 2h + \frac12 \varphi$, so $2(K_X + B) \sim -3\varphi = f^* \mathcal{O}(-3)$, because linear and numerical equivalence agree on $\mathbb{P}^1 \times \mathbb{P}^1$. So $L$ has degree $-\frac32$. Over $z \notin \{0, 1, \infty\}$ the four curves meet the fibre in the four distinct points $0, 1, \infty, z$, with coefficients $\frac12$, so $(X, B)$ is lc over the generic point of $Z$, and Lemma 12.1.3 gives condition 3: this is an lc-trivial fibration. The four curves meet each other only at $(0, 0)$, $(1, 1)$ and $(\infty, \infty)$, where $\Gamma$ meets $H_0$, $H_1$ and $H_\infty$. Away from these points, $B + t f^*[c]$ has snc support with coefficients $\frac12$ and $t$. At $(0, 0)$, in the coordinates $x, z$, the three curves $H_0 = \{x = 0\}$, $\Gamma = \{x = z\}$ and $f^*[0] = \{z = 0\}$ are three distinct lines through the origin, with coefficients $\frac12$, $\frac12$ and $t$. The blow-up of the origin separates them, and its exceptional curve $E$ has log discrepancy $2 - \frac12 - \frac12 - t = 1 - t$, that is, coefficient $t$ in the crepant pullback. So the pair is sub-lc near the fibre over $0$ exactly when $t \leq 1$, and the same holds at $1$ and $\infty$. Hence $t_P = 1$ for every point $P$, $B_Z = 0$ and
$$\deg M_Z = \deg L - \deg K_Z = -\tfrac32 + 2 = \tfrac12.$$
The moduli part is not trivial, although no fibre is special for the discriminant. It sees the variation of the cross-ratio $(0, 1; \infty, z) = z$ of the four points in the fibre. The double cover of the fibre branched at the four points is the Legendre elliptic curve $y^2 = x(x - 1)(x - z)$, whose $j$-invariant is a rational function of degree $6$ in $z$, and $\frac{6}{12} = \frac12$ is the degree of the moduli part of Theorem 10.1.22 for that family.

**Example 12.1.9 (a crepant blow-up).** In Example 12.1.8, let $\pi \colon X_1 \to X$ be the blow-up of $(0, 0)$ with exceptional curve $E$. The log discrepancy of $E$ for $(X, B)$ is $2 - \frac12 - \frac12 = 1$, so the crepant pullback $B_1$ is the strict transform of $B$, with coefficient $0$ on $E$. The fibre of $f \pi$ over $0$ is now $F' + E$, with $F'$ the strict transform of $f^*[0]$. Near $E$, the divisor $B_1 + t(F' + E)$ has snc support: $E$ meets the strict transforms of $H_0$, $\Gamma$ and $F'$ transversally at three distinct points. Its coefficients are $\frac12$, $\frac12$ and $t$, so the threshold is again $t_0 = 1$, as Lemma 12.1.6 predicts. This is the identity of discriminants under a crepant change of $X$ that the lemma uses.

### Proof

*Lemma 12.1.3.* Let $\mu \colon W \to X$ be a log resolution of $(X, B)$. The components of $B_W$ that dominate $Z$ are the strict transforms of the components of $B$ that dominate $Z$, with nonnegative coefficients, and $\mu$-exceptional divisors. So there is a dense open set $U \subseteq Z$ over which $\lceil - B_W^{< 1} \rceil$ is a $\mu$-exceptional effective divisor $G$: a coefficient $b < 1$ gives $\lceil -b \rceil = 0$ when $b \geq 0$ and a positive integer when $b < 0$, and only exceptional components have $b < 0$ over $U$. A rational function $\phi$ with $\operatorname{div}(\phi) + G \geq 0$ over an open set $V \subseteq X$ is regular on $V$ outside $\mu(\operatorname{Exc}(\mu))$, a closed set of codimension at least $2$, hence regular on $V$ since $X$ is normal. So $\mu_* \mathcal{O}_W(G) = \mathcal{O}_X$ over $f^{-1}(U)$, and $(f \mu)_* \mathcal{O}_W(\lceil - B_W^{< 1} \rceil) = f_* \mathcal{O}_X = \mathcal{O}_Z$ over $U$, which has rank $1$.

*Lemma 12.1.5.* Part 1. Shrink $Z$ to a neighbourhood $U$ of the generic point of $P$ such that $U$ is smooth, $P \cap U$ is smooth and is the only prime divisor of $U$ that contains the image of a component of $B_W$ or of $\operatorname{Exc}(\mu)$ not dominating $Z$. This is possible because there are finitely many such components, each with a closed image. Then every component of $B_W + \mu^* f^* P$ over $U$ either dominates $Z$ or lies over $P$, and the support is snc. By Theorem 4.2.12 and Corollary 4.2.13 applied on $W$, and by the independence of the model (Theorem 4.1.12), $(X, B + t f^* P)$ is sub-lc over $U$ if and only if every coefficient of $B_W + t \mu^* f^* P$ is at most $1$. For the components that dominate $Z$ this is condition 1 of Definition 12.1.2, which does not involve $t$. For a component $E$ over $P$ it is $b_E + t m_E \leq 1$. The set of these $E$ is finite and nonempty, since $\mu^* f^* P \neq 0$, so $t_P = \min_E (1 - b_E)/m_E \in \mathbb{Q}$.

Part 2. Let $\mu \colon W \to X$ be a log resolution of $(X, B)$, and $\Sigma$ the snc divisor $\operatorname{Supp} B_W \cup \operatorname{Exc}(\mu)$. By generic smoothness in characteristic $0$, applied to $W$ and to every stratum of $\Sigma$ (an intersection of components of $\Sigma$), there is a dense open set $U \subseteq Z$ such that $U$ is smooth, each stratum is smooth over $U$ or does not meet $(f\mu)^{-1}(U)$, and the components of $\Sigma$ that do not dominate $Z$ do not meet $(f \mu)^{-1}(U)$. Let $P$ be a prime divisor with $P \cap U \neq \emptyset$, and $V \subseteq U$ an open set where $P \cap V$ is smooth and nonempty. Over $V$, $(f\mu)^* P$ is smooth, because $f\mu$ is smooth, and it meets every stratum of $\Sigma$ transversally, because the strata are smooth over $V$. So $W$ is a log resolution of $(X, B + f^* P)$ over $V$, the components of $\mu^* f^* P$ over $V$ have $m_E = 1$ and $b_E = 0$, and part 1 gives $t_P = 1$. The prime divisors with $P \cap U = \emptyset$ are components of $Z \setminus U$, which are finitely many.

Part 3. Since $(X, B)$ is lc over a neighbourhood of the generic point of $P$, the value $t = 0$ is allowed, so $t_P \geq 0$. Let $D$ be a component of $f^* P$, with coefficient $r \geq 1$ in $f^* P$, an integer because $P$ is Cartier near its generic point, and coefficient $d \geq 0$ in $B$. If $(X, B + t f^* P)$ is sub-lc, then $a(D, X, B + t f^* P) = -(d + tr) \geq -1$, so $t \leq (1 - d)/r \leq 1$. Hence $0 \leq 1 - t_P \leq 1$.

*Lemma 12.1.6.* Part 1. Since $\sigma$ is an isomorphism over a dense open set of $Z$, the generic fibre of $f'$ is that of $f$. The algebra $f'_* \mathcal{O}_{X'}$ is a finite $\mathcal{O}_{Z'}$-algebra contained in $k(X') = k(X)$. Its elements are algebraic over $k(Z') = k(Z)$, and $k(Z)$ is algebraically closed in $k(X)$ because $f_* \mathcal{O}_X = \mathcal{O}_Z$. So $f'_* \mathcal{O}_{X'}$ is finite and birational over the normal variety $Z'$, hence equal to $\mathcal{O}_{Z'}$, and $f'$ is a contraction. By Proposition 4.1.14 the discrepancies of $(X', B_{X'})$ are those of $(X, B)$, and a divisor over $X'$ dominates $Z'$ if and only if it dominates $Z$, which gives condition 1. Condition 2 holds since $\nu^*(K_X + B) \sim_{\mathbb{Q}} \nu^* f^* L = f'^* \sigma^* L$. Condition 3 is a condition over the generic point of $Z$, where $(X', B_{X'})$ is a crepant model of $(X, B)$, and it holds by the independence of the log resolution.

Part 2. Two choices $X'_1$ and $X'_2$ have a common resolution $W$, and the crepant pullbacks of $(X'_1, B_{X'_1} + t f_1'^* P')$ and $(X'_2, B_{X'_2} + t f_2'^* P')$ to $W$ are equal, since both are the crepant pullback of $(X, B)$ plus $t$ times the pullback of $P'$. By Proposition 4.1.14 the two pairs have the same discrepancies, so the same thresholds.

Part 3. Let $\tau \colon Z'' \to Z'$ be a morphism of models and $P''$ a prime divisor on $Z''$ that is not $\tau$-exceptional, with image $P'$. Since $Z'$ is normal, the inverse of $\tau$ is defined in codimension $1$, so $\tau$ is an isomorphism over a neighbourhood $U'$ of the generic point of $P'$. Choose $X''$ over $X'$. Over $U'$, the fibrations $(X'', B_{X''}) \to Z''$ and $(X', B_{X'}) \to Z'$ differ by the crepant morphism $X'' \to X'$, so part 2 and Proposition 4.1.14 give $t_{P''} = t_{P'}$. Hence $\tau_* B_{Z''} = B_{Z'}$. Also $\tau_* K_{Z''} = K_{Z'}$ for the same top form and $\tau_* \tau^* \sigma'^* L = \sigma'^* L$, where $\sigma' \colon Z' \to Z$, so $\tau_* M_{Z''} = M_{Z'}$.

Part 4. On every model, $\mathbf{K}_{Z'} + \mathbf{B}_{Z'} + \mathbf{M}_{Z'} = \sigma^* L$, which is the trace of $\overline{L}$.

### Exercises

1. (A) In Example 12.1.7, take $Z = \mathbb{P}^1$ and $D = \frac12 [0] + \frac23 [1]$. Compute $B_Z$, $M_Z$ and $\deg(K_Z + B_Z + M_Z)$, and check that $K_X + B \sim_{\mathbb{Q}} f^* L$ with the same degree.
2. (A) Show that a b-divisor that descends to $Y$ descends to every model over $Y$, and that the Cartier closure of Definition 12.1.1 is a b-divisor.
3. (B) In Example 12.1.8, replace $\Gamma$ by the curve $\{x = z^2\}$, of class $h + 2\varphi$. Show that the fibration is still lc-trivial with $\deg L = -1$, that $B_Z = 0$ and that $\deg M_Z = 1$. Hint: at $(0, 0)$ and at $(\infty, \infty)$ the new curve is tangent to $H_0$ and to $H_\infty$, and two blow-ups separate the three curves through each of these points. Compare $\deg M_Z$ with the degree of the $j$-invariant of $y^2 = x(x - 1)(x - z^2)$.
4. (B) Let $f \colon X \to Z$ be a smooth morphism with connected fibres, $B = 0$ and $K_X \sim_{\mathbb{Q}} f^* L$. Show that $B_Z = 0$ and $M_Z \sim_{\mathbb{Q}} L - K_Z$.
5. (B) Let $f \colon (X, B) \to Z$ be lc-trivial and $P$ a prime divisor on $Z$ such that $f^* P$ has a component of coefficient $m \geq 2$ with coefficient $0$ in $B$. Show that $1 - t_P \geq 1 - \frac1m$. Compare with the multiple fibres of Definition 10.1.21.
6. (C) Let $X$ be a smooth surface and $f \colon X \to Z$ a $\mathbb{P}^1$-fibration over a smooth curve whose fibres are irreducible except one, $f^* P = F_1 + 2 F_2 + F_3$, a chain of smooth rational curves with self-intersections $-2, -1, -2$. Let $S_1$ and $S_2$ be disjoint sections meeting $F_1$ and $F_3$. Find the number $c$ with $(K_X + S_1 + S_2 + c F_2) \cdot F_i = 0$ for $i = 1, 2, 3$, and compute $t_P$ for $B = S_1 + S_2 + c F_2$ with Lemma 12.1.5, part 1. Explain the answer with Example 12.1.7 and Lemma 12.1.6.

### Lean

None of the statements of this section is in Lean. Mathlib has Weil divisors only in special cases and has no b-divisors.

### Notes and history

The discriminant of a fibration was introduced by Kawamata (Kaw98) in the study of subadjunction, after the case of elliptic fibrations of Kodaira; the decomposition of $L$ into discriminant and moduli parts, with these names, is due to Fujino and Mori (FM00). b-divisors are Shokurov's; the language of lc-trivial fibrations and of the discriminant and moduli b-divisors is Ambro's (Amb04), whose Section 2 proves that the rank condition does not depend on the resolution. The treatment of b-divisors in Kollár's book (Kol13) is a good second reference. For the elliptic case, Definition 10.1.21 is the same construction with $B = 0$.
