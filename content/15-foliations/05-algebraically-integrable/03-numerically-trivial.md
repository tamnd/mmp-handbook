---
title: Foliations with numerically trivial canonical class
nodes: []
sources: [Tou08, LPT18, Dru21, CS21, CS25c, BHPV04a, McQ08, Bru15]
reads_with: []
requires: [15.1, 2.1, 2.5, 12.1]
level: research
kind: theorem
status: drafted
drafted_by: writer@claude-opus-5-5
reviewed_by: []
---
## Foliations with numerically trivial canonical class

### Statement

The ground field is $\mathbb{C}$. A foliation with $K_{\mathcal{F}} \equiv 0$ is the foliated analogue of a variety with numerically trivial canonical class, and it is the end point of a foliated program that reaches a minimal model with $\kappa(K_{\mathcal{F}}) = 0$. This section works out the algebraically integrable case on surfaces, then states the structure theorems of Touzet and of Loray, Pereira and Touzet, and checks them on linear foliations.

**Proposition 15.5.20 (elliptic fibrations with $K_{\mathcal{F}} \equiv 0$).** Let $f \colon S \to C$ be a relatively minimal elliptic surface, and $\mathcal{F}$ the foliation by the fibres. For a point $P \in C$ such that $f^* P$ is non-reduced and not a multiple of a reduced curve, let $N_P = f^* P - (f^* P)_{\mathrm{red}}$, and $N = \sum_P N_P$. Then
$$K_{\mathcal{F}} \sim f^* L - N, \qquad \deg L = \chi(\mathcal{O}_S),$$
and the following are equivalent:

1. $K_{\mathcal{F}} \equiv 0$;
2. every fibre of $f$ is of type $m I_0$ for some $m \ge 1$, that is, a smooth elliptic curve or a multiple of one;
3. $\chi(\mathcal{O}_S) = 0$.

Lean: not yet in Lean.

The fibres with $N_P \ne 0$ are those of types $I_n^*$, $II^*$, $III^*$ and $IV^*$ in Kodaira's list, which are the fibres with a component of multiplicity at least two whose fibre is not a multiple fibre (BHPV04a, Section V.7).

**Remark 15.5.21 (Touzet).** Touzet studied the codimension one foliations $\mathcal{F}$ with $c_1(K_{\mathcal{F}}) = 0$ on compact Kähler manifolds and described them, up to finite étale covers, in terms of closed holomorphic $1$-forms and of the uniruled case (Tou08); the precise statements are in that paper. The projective version, with singularities allowed, is Theorem 15.5.23.

**Theorem 15.5.22 (Loray, Pereira and Touzet; cited).** Let $X$ be a projective manifold and $L$ a pseudo-effective line bundle on $X$. If a nonzero section $v \in H^0(X, \bigwedge^p T_X \otimes L^*)$ vanishes at some point of $X$, then $X$ is uniruled (LPT18, Theorem 1). In particular, if $\mathcal{F}$ is a foliation of rank $p$ on $X$ with $\det T_{\mathcal{F}}$ pseudo-effective and $\operatorname{Sing} \mathcal{F} \ne \emptyset$, then $X$ is uniruled.

Lean: not yet in Lean.

**Theorem 15.5.23 (codimension one foliations with numerically trivial canonical class; Loray, Pereira and Touzet; cited).** Let $\mathcal{F}$ be a codimension one foliation with $K_{\mathcal{F}} \equiv 0$ on a projective manifold $X$ of dimension at least $2$.

1. If $\mathcal{F}$ is not canonical, then $\mathcal{F}$ is uniruled: through a general point of $X$ there is a rational curve tangent to $\mathcal{F}$.
2. If $\mathcal{F}$ is canonical, then there is a finite étale cover $X' \to X$ with $X' = Y \times Z$, where $K_Y$ is trivial, and the pullback of $\mathcal{F}$ is the pullback under the projection of a foliation $\mathcal{G}$ on $Z$ with trivial tangent sheaf.
3. In case (2), if the general leaf of $\mathcal{F}$ is not algebraic, then $\dim Z \ge 2$, $Z$ is an equivariant compactification of a commutative complex Lie group, and $\mathcal{G}$ is induced by a codimension one subgroup.

Lean: not yet in Lean.

This is (LPT18, Theorem 2), in the form of the introduction of that paper.

**Remark 15.5.24 (singular spaces and abundance).** Druel extended the structure theory of codimension one foliations with $K_{\mathcal{F}} \equiv 0$ to foliations with canonical singularities on klt projective varieties, where the product decomposition holds after a quasi-étale cover (Dru21); the precise hypotheses are in that paper. On a projective 3-fold, a log canonical co-rank one foliated pair with $c_1(K_{\mathcal{F}} + \Delta) = 0$ has $\kappa(K_{\mathcal{F}} + \Delta) = 0$ (Theorem 15.4.18, from CS21, Theorem 1.7). For rank one foliated pairs on klt varieties, $K_{\mathcal{F}} + \Delta \equiv 0$ is claimed to imply $K_{\mathcal{F}} + \Delta \sim_{\mathbb{Q}} 0$ (Theorem 15.4.31, CS25c, arXiv:2509.03109, claimed).

**Proposition 15.5.25 (linear foliations of an abelian variety).** Let $A = V / \Lambda$ be an abelian variety, $\pi \colon V \to A$ the quotient, $W \subseteq V$ a complex linear subspace of dimension $r$, and $\mathcal{F}_W$ the foliation with $T_{\mathcal{F}_W} = W \otimes \mathcal{O}_A \subseteq V \otimes \mathcal{O}_A = T_A$. Then $\mathcal{F}_W$ is a regular foliation with $T_{\mathcal{F}_W} \cong \mathcal{O}_A^{\oplus r}$, so $K_{\mathcal{F}_W} = 0$, and its leaves are the translates of $\pi(W)$. The following are equivalent:

1. the leaf $\pi(W)$ is algebraic, that is, its Zariski closure has dimension $r$;
2. $W = T_0 B$ for an abelian subvariety $B \subseteq A$;
3. $\mathcal{F}_W$ is induced by the quotient $A \to A / B$ for an abelian subvariety $B$.

Lean: not yet in Lean.

### Proof in words

On an elliptic surface, $K_{\mathcal{F}}$ is the pullback of the Hodge bundle minus the non-reduced parts of the non-multiple fibres. These parts have negative square by Zariski's lemma, so they obstruct numerical triviality. What remains is $\deg L = \chi(\mathcal{O}_S)$, which is $\frac{1}{12}$ of the Euler number by Noether's formula, and the Euler number is the sum of the Euler numbers of the singular fibres, each positive except for multiples of smooth fibres.

For the abelian variety, the leaf through $0$ is the subgroup $\pi(W)$. Its Zariski closure is an algebraic subgroup, and the identity component of the closure is an abelian subvariety containing $\pi(W)$. The leaf is algebraic exactly when this abelian subvariety has the dimension of $W$.

### Examples

**Example 15.5.26 (lines on a product of elliptic curves).** Let $E = \mathbb{C} / \Lambda_E$ be an elliptic curve without complex multiplication, $A = E \times E$, and $W \subset \mathbb{C}^2$ the line spanned by $(1, \alpha)$, or by $(0, 1)$ for $\alpha = \infty$. An elliptic curve $B \subset E \times E$ is the image of an isogeny $\psi \colon E' \to E$ composed with $(a, b) \colon E \to E \times E$ for integers $a, b$, since $\operatorname{Hom}(E', E)$ has rank one when $E$ has no complex multiplication. So $T_0 B$ is spanned by $(a, b)$, and by Proposition 15.5.25 the leaves of $\mathcal{F}_W$ are algebraic if and only if $\alpha \in \mathbb{Q} \cup \{\infty\}$. For irrational $\alpha$, the Zariski closure of a leaf is an abelian subvariety of dimension $2$, so it is $A$. This agrees with Theorem 15.5.23(3) with $Y$ a point and $Z = A$.

**Example 15.5.27 (a suspension over an elliptic curve).** Let $E = \mathbb{C} / (\mathbb{Z} + \tau \mathbb{Z})$ and $a, b \in \mathbb{C}^*$. The group $\mathbb{Z} + \tau \mathbb{Z}$ acts on $\mathbb{C} \times \mathbb{P}^1$ by $1 \cdot (u, z) = (u + 1, a z)$ and $\tau \cdot (u, z) = (u + \tau, b z)$, and the quotient $X$ is a $\mathbb{P}^1$-bundle $p \colon X \to E$. The horizontal foliation by the images of $\mathbb{C} \times \{z\}$ descends to a regular foliation $\mathcal{F}$ of rank one on $X$, transverse to the fibres of $p$, so $T_{\mathcal{F}} \cong p^* T_E \cong \mathcal{O}_X$ and $K_{\mathcal{F}} = 0$. The images of $\mathbb{C} \times \{0\}$ and $\mathbb{C} \times \{\infty\}$ are two sections of $p$, which are leaves. The leaf through a point with $z \ne 0, \infty$ is algebraic if and only if the subgroup of $\mathbb{C}^*$ generated by $a$ and $b$ is finite, so for general $a, b$ the other leaves are not algebraic. The foliation is regular, hence canonical, and $X$ is an equivariant compactification of the commutative group $(\mathbb{C} \times \mathbb{C}^*) / (\mathbb{Z} + \tau \mathbb{Z})$, an extension of $E$ by $\mathbb{C}^*$, with $\mathcal{F}$ induced by the image of $\mathbb{C} \times \{1\}$, as in Theorem 15.5.23(3). By contrast, on $E \times \mathbb{P}^1$ the foliation by the curves $E \times \{t\}$ has $K_{\mathcal{F}} = \mathrm{pr}_1^* K_E = 0$ and algebraic leaves: it is case (2) of Theorem 15.5.23 with $Y = E$ and $Z = \mathbb{P}^1$, with $\mathcal{G}$ the foliation by points.

**Example 15.5.28 (degree one foliations of the plane).** A foliation of degree $d$ on $\mathbb{P}^2$ has $K_{\mathcal{F}} = (d - 1) H$ (Proposition 15.4.32 of the previous chapter, in dimension $2$), so the degree one foliations have $K_{\mathcal{F}} = 0$. Let $\mathcal{F}_\mu$ be the foliation given in the chart $X_0 \ne 0$ by $v = \mu_1 x \partial_x + \mu_2 y \partial_y$, with $\mu_1 \mu_2 \ne 0$. Its singular points are the three coordinate points, with eigenvalue ratios $\mu_1 : \mu_2$, $-\mu_1 : \mu_2 - \mu_1$ and $-\mu_2 : \mu_1 - \mu_2$.

If $\mu_1 / \mu_2 \notin \mathbb{Q}$, none of these ratios is a positive rational number, so the three singularities are reduced in the sense of Seidenberg, and $\mathcal{F}_\mu$ is canonical (McQ08). The leaves $y = c x^{\mu_2 / \mu_1}$ are not algebraic, and $\mathbb{P}^2$ is an equivariant compactification of $(\mathbb{C}^*)^2$ with $\mathcal{F}_\mu$ induced by the subgroup $t \mapsto (e^{\mu_1 t}, e^{\mu_2 t})$, as Theorem 15.5.23(3) predicts.

If $\mu = (1, 2)$, blow up the origin. In the chart $y = x t$, the pullback of $v$ is $x \partial_x + t \partial_t$, which is not divisible by $x$, so the exceptional curve $E_1 = \{x = 0\}$ is invariant and $K_{\mathcal{G}_1} = \sigma_1^* K_{\mathcal{F}}$ near $E_1$. The point $x = t = 0$ is radial. Blow it up, in the chart $t = x s$: the pullback is $x \partial_x$, which vanishes to order one along $E_2 = \{x = 0\}$ and whose saturation $\partial_x$ is transverse to $E_2$. So $E_2$ is not invariant and $K_{\mathcal{G}_2} = \sigma^* K_{\mathcal{F}} - E_2$, with discrepancy $a(E_2) = -1 = -\epsilon(E_2)$. So $\mathcal{F}_{(1,2)}$ is not canonical, and Theorem 15.5.23(1) says it is uniruled: its leaves $y = c x^2$ are conics.

### Proof

*Proposition 15.5.20.* By Proposition 15.5.2, $K_{\mathcal{F}} = K_S - f^* K_C - R(f)$. Kodaira's canonical bundle formula, Theorem 2.5.6, gives $K_S \sim f^*(K_C + L) + \sum_i (m_i - 1) F_i$ with $\deg L = \chi(\mathcal{O}_S)$, the sum over the multiple fibres $m_i F_i$. A multiple fibre of a relatively minimal elliptic surface is of type $m I_n$, with $F_i$ reduced, so it contributes $(m_i - 1) F_i$ to $R(f)$, and these terms cancel. The other contributions to $R(f)$ are the $N_P$. So $K_{\mathcal{F}} \sim f^* L - N$.

Suppose $N_P \ne 0$. The divisor $N_P$ is supported on the fibre $f^* P$ and is not a rational multiple of it: if $N_P = c f^* P$, then $(f^* P)_{\mathrm{red}} = (1 - c) f^* P$, and since $f^* P$ is not a multiple of a reduced curve, $1 - c = 1$, so $N_P = 0$. By Zariski's lemma, Lemma 2.1.3, $N_P^2 < 0$, and
$$K_{\mathcal{F}} \cdot N_P = f^* L \cdot N_P - N_P^2 = -N_P^2 > 0.$$
So (1) implies $N = 0$, and then $K_{\mathcal{F}} \sim f^* L$ is numerically trivial if and only if $\deg L = 0$. So (1) is equivalent to $N = 0$ and $\chi(\mathcal{O}_S) = 0$.

For a relatively minimal elliptic surface $K_S^2 = 0$, so Noether's formula gives $12 \chi(\mathcal{O}_S) = e(S)$. The Euler number of the smooth fibre is $0$, so $e(S) = \sum_P e(f^* P)$, the sum over the singular fibres, and $e(f^* P) > 0$ unless $f^* P$ is of type $m I_0$ (BHPV04a, Proposition III.11.4 and Section V.7). So $\chi(\mathcal{O}_S) = 0$ if and only if every fibre is of type $m I_0$, which shows that (2) and (3) are equivalent. Fibres of type $m I_0$ have $N_P = 0$, so (2) gives $N = 0$ and, with (3), gives (1). Conversely (1) gives (3).

*Proposition 15.5.25.* The subbundle $W \otimes \mathcal{O}_A$ of $T_A = V \otimes \mathcal{O}_A$ is spanned by constant vector fields, which commute, so it is involutive and a regular foliation, with trivial tangent bundle. The leaf through $x = \pi(v)$ is the image of $v + W$, which is $x + \pi(W)$.

Let $H$ be the Zariski closure of $\pi(W)$. It is a closed algebraic subgroup of $A$, since the closure of a subgroup is a subgroup, and it is irreducible since $\pi(W)$ is connected. So $H = B$ is an abelian subvariety, $\pi(W) \subseteq B$, and $W \subseteq T_0 B$. If (1) holds, then $\dim B = r$ and $W = T_0 B$, which is (2). If (2) holds, then $\pi(W) = \pi(T_0 B) = B$, since the exponential map of the compact connected group $B$ is onto, and the leaves $x + B$ are the fibres of $A \to A / B$, which is (3). If (3) holds, the leaf $\pi(W)$ is the fibre $B$, which is algebraic of dimension $r$.

### Exercises

1. (A) Show that the foliation of $E_1 \times E_2$ by the fibres of the first projection, for elliptic curves $E_1$ and $E_2$, is a linear foliation in the sense of Proposition 15.5.25, and identify $B$.
2. (A) Let $f \colon S \to \mathbb{P}^1$ be a rational elliptic surface. Compute $\deg L$ and show that $K_{\mathcal{F}}$ is not numerically trivial.
3. (B) Let $f \colon S \to C$ be a relatively minimal elliptic surface with a fibre of type $I_0^*$ over $P$. Write down $N_P$ and compute $K_{\mathcal{F}} \cdot \Theta$ for each component $\Theta$ of the fibre.
4. (B) Show that a linear foliation $\mathcal{F}_W$ of rank $r$ on a simple abelian variety of dimension $g$ has algebraic leaves only if $r = 0$ or $r = g$.
5. (B) In Example 15.5.28 with $\mu = (1, -1)$, show that the foliation is induced by the pencil of conics $x y = c$, and decide whether it is canonical.
6. (C) Let $\mathcal{F}$ be the linear foliation of $E \times E$ by lines of irrational slope $\alpha$, and $X \to E \times E$ the blow-up of a point. Compute $K_{\mathcal{G}}$ for the transformed foliation and show that it is not nef. Run the $K_{\mathcal{G}}$-MMP.

### Lean

None of the statements of this section is in Lean. Proposition 15.5.25 needs abelian varieties as complex Lie groups and the Zariski closure of a subgroup.

### Notes and history

Touzet's classification is in (Tou08). Loray, Pereira and Touzet proved Theorems 15.5.22 and 15.5.23 (LPT18), and Druel extended the theory to singular spaces (Dru21). The fact that reduced singularities of foliations on surfaces are canonical is due to McQuillan (McQ08). The fibres of elliptic surfaces and their Euler numbers are in (BHPV04a, Chapter V), and the foliations of the plane of degree one are discussed in Brunella's book (Bru15).
