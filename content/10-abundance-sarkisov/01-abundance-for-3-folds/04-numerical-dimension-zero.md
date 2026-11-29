---
title: Numerical dimension zero
nodes: [MM5QPM66FR]
sources: [Kaw85, Nak04, Gon11, Laz04, BHPV04a]
reads_with: [Gon11:1, Nak04:5]
requires: [1.4, 2.5, 9.3]
level: advanced
kind: theorem
status: drafted
drafted_by: writer@claude-opus-5-5
reviewed_by: []
---
## Numerical dimension zero

### Statement

By Lemma 10.1.3, a nef divisor of numerical dimension $0$ is numerically trivial. Abundance in this case says that a numerically trivial log canonical divisor is $\mathbb{R}$-linearly trivial. It is known in every dimension.

**Theorem 10.1.27 (abundance for numerical dimension zero; Kawamata, Nakayama, Gongyo).** Let $(X, \Delta)$ be a projective lc pair with $K_X + \Delta$ nef and $\nu(K_X + \Delta) = 0$. Then $K_X + \Delta \sim_{\mathbb{R}} 0$. If $\Delta$ is a $\mathbb{Q}$-divisor, then $m(K_X + \Delta) \sim 0$ for some integer $m \ge 1$.

Node: MM5QPM66FR · Lean: `MinimalModel.AbundanceNuZero`

The same statement is Theorem 17.2.7 of Volume 17, where it is used for log Calabi-Yau pairs. The difficulty is entirely in the group $\operatorname{Pic}^0(X)$: a numerically trivial line bundle has a power in $\operatorname{Pic}^0(X)$, and the theorem says that $\mathcal{O}_X(m(K_X + \Delta))$ is a torsion point there. When $\operatorname{Pic}^0(X)$ is trivial there is nothing to prove, and this case is proved in full below.

**Proposition 10.1.28 (the case $H^1(X, \mathcal{O}_X) = 0$).** Let $X$ be a normal projective variety over $\mathbb{C}$ with $H^1(X, \mathcal{O}_X) = 0$, and let $D$ be a $\mathbb{Q}$-Cartier $\mathbb{Q}$-divisor with $D \equiv 0$. Then $D \sim_{\mathbb{Q}} 0$.

Lean: not yet in Lean.

**Corollary 10.1.29 (real coefficients).** Let $(X, \Delta)$ be a projective lc pair over $\mathbb{C}$ with $H^1(X, \mathcal{O}_X) = 0$ and $K_X + \Delta \equiv 0$, where $\Delta$ is an $\mathbb{R}$-divisor and $K_X$ is $\mathbb{Q}$-Cartier. Then $K_X + \Delta \sim_{\mathbb{R}} 0$.

Lean: not yet in Lean.

### Proof in words

A Cartier divisor that is numerically trivial defines a line bundle whose class in the Néron-Severi group is torsion, so a power of it lies in $\operatorname{Pic}^0(X)$. That group is a connected algebraic group with tangent space $H^1(X, \mathcal{O}_X)$; if the tangent space vanishes, the group is a point, and the line bundle is torsion. Real coefficients reduce to rational ones because the conditions lc and numerically trivial cut out a rational polytope of boundaries, and a real point of a rational polytope is a convex combination of rational points of it.

When $H^1(X, \mathcal{O}_X) \ne 0$, the Albanese map is nonconstant and the argument must show that the specific class $K_X + \Delta$ is torsion, although $\operatorname{Pic}^0(X)$ has non-torsion points. Kawamata does this for klt pairs by studying the Albanese map with the semipositivity of direct images of relative canonical sheaves; Nakayama gives a proof for klt pairs in which $K_X + \Delta$ is only assumed pseudo-effective with $\kappa_\sigma = 0$, through the $\sigma$-decomposition. Gongyo treats dlt pairs by induction on the dimension: $K + \Delta$ restricted to $\lfloor \Delta \rfloor$ is a numerically trivial log canonical divisor of a semi-dlt pair of smaller dimension, which is torsion by induction, and the sections on the components glue by the finiteness of the pluricanonical representations. The lc case follows by passing to a dlt model.

### Examples

**Example 10.1.30 (four points on a line).** Let $X = \mathbb{P}^1$ and $\Delta = \frac12 (p_1 + p_2 + p_3 + p_4)$ for four distinct points. Then $(X, \Delta)$ is klt, $\deg(K_X + \Delta) = -2 + 2 = 0$, and $2(K_X + \Delta) = 2K_X + p_1 + p_2 + p_3 + p_4$ is an integral divisor of degree $0$ on $\mathbb{P}^1$, so $2(K_X + \Delta) \sim 0$. This is the base of the double cover $E \to \mathbb{P}^1$ branched at the four points, with $K_E = \pi^*(K_X + \Delta) \sim 0$. If the coefficients are irrational, for example $\Delta = a p_1 + (1 - a) p_2 + p_3$ with $a \in (0, 1)$ irrational, then $K_X + \Delta \sim_{\mathbb{R}} 0$ but no multiple is an integral divisor, and the decomposition $\Delta = a(p_1 + p_3) + (1 - a)(p_2 + p_3)$ writes $K_X + \Delta$ as $a(K_X + p_1 + p_3) + (1 - a)(K_X + p_2 + p_3)$, a combination of two linearly trivial divisors, as in the proof of Corollary 10.1.29.

**Example 10.1.31 (a pair with $H^1(X, \mathcal{O}_X) \ne 0$).** In Example 10.1.8, the ruled surface $X$ over the elliptic curve $E$ has $H^1(X, \mathcal{O}_X) \cong H^1(E, \mathcal{O}_E) \cong \mathbb{C}$, and $\operatorname{Pic}^0(X) = \pi^* \operatorname{Pic}^0(E)$ is an elliptic curve with non-torsion points. For the lc pair $(X, C_0 + C_1)$, $K_X + C_0 + C_1 \sim 0$, as Theorem 10.1.27 predicts, while $K_X + 2C_0 \equiv 0$ is not torsion. Proposition 10.1.28 does not apply to $X$, and the second divisor shows that the lc hypothesis of Theorem 10.1.27 cannot be removed.

**Example 10.1.32 (bielliptic surfaces).** A bielliptic surface $S = (E \times F)/G$, with $G$ a finite group of translations of $E$ acting faithfully on $F$ with $F/G \cong \mathbb{P}^1$, has $K_S \equiv 0$, $q(S) = 1$ and $p_g(S) = 0$, so $K_S \not\sim 0$, but $K_S$ is torsion, of order $2$, $3$, $4$ or $6$ according to the type of $G$ (BHPV04a, the list of bielliptic surfaces). This is a case of Theorem 10.1.27 with $\operatorname{Pic}^0(S) \ne 0$, and it is also part of Theorem 2.5.4. For the order $2$ type, $G = \mathbb{Z}/2$ acting on $F$ by $z \mapsto -z$ and on $E$ by a translation of order $2$; the $2$-form $dz \wedge dw$ on $E \times F$ is anti-invariant, so it does not descend, while its square does, and $2K_S \sim 0$.

### Proof

*Proposition 10.1.28.* Choose $m \ge 1$ with $mD$ an integral Cartier divisor, and let $\mathcal{L} = \mathcal{O}_X(mD)$, a numerically trivial line bundle. The numerically trivial line bundles form the subgroup $\operatorname{Pic}^\tau(X)$, and $\operatorname{Pic}^\tau(X)/\operatorname{Pic}^0(X)$ is finite (Laz04, Section 1.1, after Kleiman), so $\mathcal{L}^{\otimes k} \in \operatorname{Pic}^0(X)$ for some $k \ge 1$. The identity component $\operatorname{Pic}^0_X$ of the Picard scheme of the projective variety $X$ is a connected group scheme of finite type over $\mathbb{C}$, hence reduced and smooth (Cartier's theorem in characteristic $0$), and its tangent space at the origin is $H^1(X, \mathcal{O}_X) = 0$. So $\operatorname{Pic}^0_X$ is a point, $\mathcal{L}^{\otimes k} \cong \mathcal{O}_X$, and $kmD \sim 0$.

*Corollary 10.1.29.* Write $\Delta = \sum_{j=1}^s d_j \Delta_j$ with distinct prime divisors $\Delta_j$, and consider the real vector space $\mathbb{R}^s$ of coefficient vectors. Let $\mu \colon Y \to X$ be a log resolution of $(X, \sum_j \Delta_j)$. For $t \in \mathbb{R}^s$ put $\Delta_t = \sum_j t_j \Delta_j$. The set
$$P = \{ t \in [0, 1]^s : \Delta_t \text{ is } \mathbb{R}\text{-Cartier}, \ (X, \Delta_t) \text{ is lc}, \ K_X + \Delta_t \equiv 0 \}$$
is a rational polytope. Indeed, the condition that $\Delta_t$ be $\mathbb{R}$-Cartier with $K_X + \Delta_t \equiv 0$ is the condition that $\sum_j t_j \Delta_j$ lie in the subspace of $\mathbb{R}$-Cartier classes and that $K_X + \Delta_t$ have degree $0$ on finitely many curves spanning $N_1(X)$; both are linear conditions with rational coefficients in $t$, because $K_X$ and the $\Delta_j$ are defined over $\mathbb{Q}$ in $N^1$ and the Cartier condition is cut out by the integral relations among the Weil divisors. On that subspace the discrepancies $a(E, X, \Delta_t)$ of the exceptional divisors $E$ of $\mu$ are affine functions of $t$ with rational coefficients, and $(X, \Delta_t)$ is lc if and only if $t_j \le 1$ and $a(E, X, \Delta_t) \ge -1$ for these finitely many $E$, since $\mu$ is a log resolution of every $(X, \Delta_t)$. So $P$ is cut out by finitely many rational affine inequalities and equations, and it contains the given vector $d$. A rational polytope is the convex hull of finitely many rational points, so $d = \sum_l r_l t^{(l)}$ with $r_l > 0$, $\sum_l r_l = 1$ and $t^{(l)} \in P \cap \mathbb{Q}^s$. Each $K_X + \Delta_{t^{(l)}}$ is a numerically trivial $\mathbb{Q}$-Cartier $\mathbb{Q}$-divisor, so $K_X + \Delta_{t^{(l)}} \sim_{\mathbb{Q}} 0$ by Proposition 10.1.28, and
$$K_X + \Delta = \sum_l r_l (K_X + \Delta_{t^{(l)}}) \sim_{\mathbb{R}} 0.$$

*Theorem 10.1.27.* For a klt pair with $\Delta$ a $\mathbb{Q}$-divisor, this is Kaw85, Theorem 8.2; Nakayama proves the klt case with real coefficients, and more generally the statement that $\kappa_\sigma(K_X + \Delta) = 0$ (Definition 1.4.22) implies $\kappa(X, K_X + \Delta) = 0$, in Nak04, Chapter V. For a dlt pair it is the main theorem of Gon11. For an lc pair $(X, \Delta)$, let $\pi \colon (Y, \Delta_Y) \to (X, \Delta)$ be a $\mathbb{Q}$-factorial dlt model (Theorem 9.3.2), so that $K_Y + \Delta_Y = \pi^*(K_X + \Delta)$ is numerically trivial. By the dlt case $K_Y + \Delta_Y \sim_{\mathbb{R}} 0$, so $\pi^*(K_X + \Delta) = \sum_l r_l (f_l)$ for rational functions $f_l$ on $Y$, which are rational functions on $X$, and pushing forward by $\pi$ gives $K_X + \Delta = \sum_l r_l (f_l)$ as divisors on $X$. The statement for $\mathbb{Q}$-divisors follows in the same way, the rational case of each step giving $m(K_X + \Delta) \sim 0$. These proofs are not reproduced, except the case $H^1(X, \mathcal{O}_X) = 0$, which is Proposition 10.1.28 and Corollary 10.1.29.

### Exercises

1. (A) Let $X = \mathbb{P}^2$ and $\Delta = \frac13 (L_1 + \cdots + L_9)$ for nine general lines. Check that $(X, \Delta)$ is klt and $K_X + \Delta \equiv 0$, and find the least $m$ with $m(K_X + \Delta) \sim 0$.
2. (A) Let $X$ be a smooth projective variety with $H^1(X, \mathcal{O}_X) = 0$. Show that $\operatorname{Pic}(X) \to \operatorname{NS}(X)$ is an isomorphism and that a numerically trivial line bundle is torsion of order dividing the order of the torsion subgroup of $H^2(X, \mathbb{Z})$.
3. (B) Let $S$ be an Enriques surface. Show that $K_S$ is a nonzero element of order $2$ in $\operatorname{Pic}(S)$, using $\chi(\mathcal{O}_S) = 1$, $q = p_g = 0$ and Riemann-Roch for $2K_S$.
4. (B) For the bielliptic surface of order $2$ in Example 10.1.32, compute $h^0(S, mK_S)$ for all $m \ge 1$.
5. (B) Give an example of a projective klt pair $(X, \Delta)$ with $\Delta$ a $\mathbb{Q}$-divisor, $K_X + \Delta \equiv 0$, $H^1(X, \mathcal{O}_X) \ne 0$ and $K_X + \Delta \not\sim 0$, and compute the order of $K_X + \Delta$.
6. (C) On the ruled surface $X$ of Example 10.1.8 put $\Delta_t = t C_0 + (2 - t) C_1$ for $t \in [0, 2]$. Show that $K_X + \Delta_t \sim (t - 1)(C_0 - C_1)$ is numerically trivial for every $t$, that $(X, \Delta_t)$ is lc only for $t = 1$, and that $K_X + \Delta_t$ is $\mathbb{R}$-linearly trivial only for $t = 1$. Describe the polytope $P$ of the proof of Corollary 10.1.29 for the two curves $C_0, C_1$.

### Lean

Theorem 10.1.27 is `MinimalModel.AbundanceNuZero`, stated for lc pairs with no rationality hypothesis on the boundary, as a statement without proof. Proposition 10.1.28 and Corollary 10.1.29 are not in the library.

### Notes and history

Kawamata proved that a numerically trivial log canonical divisor of a klt pair is torsion (Kaw85), and Nakayama extended this to klt pairs with $\kappa_\sigma = 0$ in his book on Zariski decomposition (Nak04). For lc pairs the statement is harder because the lc centres carry their own Albanese varieties, and it was proved by Gongyo, first for dlt pairs (Gon11) and then for semi-log canonical pairs, with Campana, Koziarz and Păun and with Kawamata independently treating related cases. Corollary 10.1.29 is the standard reduction from real to rational coefficients through a rational polytope of boundaries, the same device as Shokurov's polytope in Volume 9. In the minimal model program the theorem is used to show that a minimal model with $\nu = 0$ is a good minimal model, and it is the starting point of the inductive approach to abundance through log Calabi-Yau fibrations.
