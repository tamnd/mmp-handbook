---
title: The minimal model program for rank one foliations
nodes: []
sources: [CS25a, CS25d, CS25c, McQ24, BM16, CS26, Kol92]
reads_with: []
requires: [15.1, 15.3, 7.4, 8.1, P3.12]
level: research
kind: theorem
status: drafted
drafted_by: writer@claude-opus-5-5
reviewed_by: []
---
## The minimal model program for rank one foliations

### Statement

A *rank one foliation*, or *foliation by curves*, on a normal variety $X$ is a foliation $\mathcal{F}$ with $T_{\mathcal{F}}$ of rank one. On a smooth variety $T_{\mathcal{F}}$ is reflexive of rank one, so it is a line bundle, and $\mathcal{F}$ is given near each point by a vector field whose zeros have codimension at least two. A curve $C$ is *invariant* if it is tangent to $\mathcal{F}$ at its general point or contained in $\operatorname{Sing} \mathcal{F}$. The foliated discrepancies, $\epsilon(E)$, and the classes terminal, canonical and log canonical are those of the first section of this chapter.

**Definition 15.4.25 (the degree of a foliation by curves on projective space).** Let $\mathcal{F}$ be a rank one foliation on $\mathbb{P}^n$, $n \ge 2$. Then $T_{\mathcal{F}} \cong \mathcal{O}(1 - d)$ for an integer $d$, the *degree* of $\mathcal{F}$. On $\mathbb{P}^2$ this is the degree of the foliation in the chapter on foliations and $K_{\mathcal{F}}$.

**Theorem 15.4.26 (the cone theorem for rank one foliations; Cascini and Spicer; cited).** Let $X$ be a normal projective variety, $\mathcal{F}$ a rank one foliation and $\Delta \ge 0$ such that $K_{\mathcal{F}}$ and $\Delta$ are $\mathbb{Q}$-Cartier and $(\mathcal{F}, \Delta)$ is log canonical. Then there are $\mathcal{F}$-invariant rational curves $C_1, C_2, \dots$ with
$$0 < -(K_{\mathcal{F}} + \Delta) \cdot C_i \le 2 \dim X \quad \text{and} \quad \overline{NE}(X) = \overline{NE}(X)_{K_{\mathcal{F}} + \Delta \ge 0} + \sum_i \mathbb{R}_+ [C_i]$$
(CS25a, Theorem 1.2). For canonical foliations by curves this goes back to Bogomolov and McQuillan (BM16, Corollary IV.2.1) and McQuillan (McQ24).

Lean: not yet in Lean.

**Theorem 15.4.27 (Reeb stability; Cascini and Spicer; cited).** Let $X$ be a normal variety, $\mathcal{F}$ a rank one foliation on $X$ and $C \subset X$ an invariant curve. Suppose that $\mathcal{F}$ is terminal at every closed point of $C$ and that $K_{\mathcal{F}} \cdot C < 0$. Then $C$ moves in a family of invariant curves that covers $X$ (CS25d, Proposition 3.3; CS26, Theorem 6.1).

Lean: not yet in Lean.

**Theorem 15.4.28 (flips for rank one foliations on 3-folds; Cascini and Spicer; cited).** Let $X$ be a $\mathbb{Q}$-factorial klt projective 3-fold and $(\mathcal{F}, \Delta)$ a rank one foliated pair on $X$ with log canonical singularities. Let $R$ be a $(K_{\mathcal{F}} + \Delta)$-negative extremal ray whose locus has dimension one. Then the flipping contraction $\varphi \colon X \to Z$ of $R$ and the $(K_{\mathcal{F}} + \Delta)$-flip exist (CS25d, Theorem 1.1).

Lean: not yet in Lean.

**Theorem 15.4.29 (minimal models for rank one foliations on 3-folds; cited).** Let $X$ be a $\mathbb{Q}$-factorial klt projective 3-fold and $(\mathcal{F}, \Delta)$ a log canonical foliated pair of rank one on $X$. If $K_{\mathcal{F}} + \Delta$ is pseudo-effective, then $(\mathcal{F}, \Delta)$ has a minimal model (CS25d, Theorem 1.2). Earlier, McQuillan proved that a log canonical rank one foliation on a projective variety with quotient singularities has a minimal model (McQ24).

Lean: not yet in Lean.

**Theorem 15.4.30 (canonical foliations live on log canonical germs; Cascini and Spicer; cited).** Let $X$ be a normal 3-fold, $\mathcal{F}$ a rank one foliation on $X$ with canonical singularities, and $0 \in X$ an isolated singular point. Then $X$ has log canonical singularities at $0$ (CS25d, Theorem 1.3). Without the hypothesis that the singular point is isolated, there is no such bound (CS25d, Example 4.5).

Lean: not yet in Lean.

**Theorem 15.4.31 (base point freeness and abundance for $K_{\mathcal{F}} + \Delta \equiv 0$; Cascini and Spicer; claimed, arXiv:2509.03109).** Let $X$ be a $\mathbb{Q}$-factorial klt projective variety and $(\mathcal{F}, \Delta)$ a rank one foliated pair on $X$ with log canonical singularities.

1. If $\dim X = 3$, $\Delta = A + B$ with $A$ an ample $\mathbb{Q}$-divisor and $B \ge 0$, and $K_{\mathcal{F}} + \Delta$ is nef, then $K_{\mathcal{F}} + \Delta$ is semi-ample.
2. If $K_{\mathcal{F}} + \Delta \equiv 0$, then $K_{\mathcal{F}} + \Delta \sim_{\mathbb{Q}} 0$, in every dimension.

These are Theorems 1.1 and 1.2 of a preprint of 2025 (CS25c). They are claimed and not yet refereed. The authors note that a different proof of the second part is in another preprint.

Lean: not yet in Lean.

**Proposition 15.4.32 (foliations by curves on projective space).** Let $\mathcal{F}$ be a rank one foliation of degree $d$ on $\mathbb{P}^n$, $n \ge 2$, with homogeneous coordinates $x_0, \dots, x_n$ and $R = \sum_i x_i \partial_{x_i}$.

1. $d \ge 0$ and $K_{\mathcal{F}} = (d - 1) H$.
2. $\mathcal{F}$ is given by a vector field $v = \sum_i F_i \partial_{x_i}$ on $\mathbb{C}^{n+1}$ with $F_i$ homogeneous of degree $d$, unique up to a scalar and up to adding $g R$ with $g$ homogeneous of degree $d - 1$.
3. If $d = 0$, then $v = \sum_i a_i \partial_{x_i}$ for a vector $a \ne 0$, the leaves of $\mathcal{F}$ are the lines through $p = [a]$, and $\operatorname{Sing} \mathcal{F} = \{p\}$. This is the *radial foliation* centred at $p$. If $d = 1$, then $v$ is a linear vector field, $v = \sum_{i,j} a_{ij} x_j \partial_{x_i}$, and $K_{\mathcal{F}} = 0$.

Lean: not yet in Lean.

**Proposition 15.4.33 (the radial foliation).** Let $\mathcal{F}$ be the radial foliation of $\mathbb{P}^n$ centred at $p$, $n \ge 2$. Let $\sigma \colon Y \to \mathbb{P}^n$ be the blow-up of $p$ with exceptional divisor $E \cong \mathbb{P}^{n-1}$, $\pi \colon Y \to \mathbb{P}^{n-1}$ the projection from $p$, and $\mathcal{G} = \sigma^{-1} \mathcal{F}$. Let $\gamma$ be the strict transform of a line through $p$ and $\lambda$ a line in $E$.

1. $\pi$ is a $\mathbb{P}^1$-bundle, $\mathcal{G}$ is the foliation induced by $\pi$, and $T_{\mathcal{G}} = \sigma^* T_{\mathcal{F}} \otimes \mathcal{O}_Y(E)$. So $K_{\mathcal{G}} = \sigma^* K_{\mathcal{F}} - E$.
2. $E$ is transverse to $\mathcal{G}$, and $a(E, \mathcal{F}) = -1 = -\epsilon(E)$. So $\mathcal{F}$ is not canonical at $p$.
3. $\overline{NE}(Y) = \mathbb{R}_+ [\gamma] + \mathbb{R}_+ [\lambda]$, with $K_{\mathcal{G}} \cdot \gamma = -2$, $K_{\mathcal{G}} \cdot \lambda = 1$ and $K_Y \cdot \lambda = -(n - 1)$.
4. $\mathcal{G}$ is regular, and $\pi$ is the contraction of the unique $K_{\mathcal{G}}$-negative extremal ray, a foliated Mori fibre space.

Lean: not yet in Lean.

**Remark 15.4.34 (how the flip of Theorem 15.4.28 is built; outline).** The following outline follows the survey of Cascini and Spicer (CS26, Section 6.1). Let $X$ be a projective $\mathbb{Q}$-factorial klt 3-fold, $\mathcal{F}$ a rank one foliation with simple singularities in the sense of CS25d, and $f \colon X \to Z$ the contraction of a $K_{\mathcal{F}}$-negative extremal ray with exceptional locus of dimension one.

1. By Theorem 15.4.26, $\operatorname{Exc} f$ is a union of invariant rational curves.
2. By Theorem 15.4.27 and foliated adjunction, each component $C$ of $\operatorname{Exc} f$ has exactly one closed point where $\mathcal{F}$ is not terminal: otherwise $C$ would move and cover $X$.
3. Near $f(C)$, there is a reduced divisor $T$ with $(\mathcal{F}, T)$ log canonical and $K_{\mathcal{F}} + T \sim_{\mathbb{Q}} f^* M$ for a Cartier divisor $M$ on $Z$ (CS26, Proposition 6.2).
4. In an analytic neighbourhood of $C$, $\mathcal{F}$ has a meromorphic first integral (CS26, Proposition 6.3).
5. The first integral gives an invariant $\mathbb{Q}$-divisor $G \ge 0$ such that $(X, G)$ is log canonical, $C$ is a log canonical centre of $(X, G)$, and $(K_X + G) \cdot C < 0$. The $K_{\mathcal{F}}$-flip is the $(K_X + G)$-flip, which exists by the classical theory of log canonical 3-fold flips (Kol92).

The divisor $G$ depends on the flipping ray. Whether one $G$ works for a whole sequence of flips is open: this is Question 6.5 of CS26, and it is open even for algebraically integrable foliations.

### Proof in words

The theorems are cited. The cone theorem of CS25a is proved by foliated adjunction: on a log canonical pair of rank one, an invariant curve through a non-terminal point has an adjunction formula that bounds $-(K_{\mathcal{F}} + \Delta) \cdot C$, and bend and break along the leaves produces the rational curves. The flips of CS25d are built as in Remark 15.4.34, by a reduction to a classical flip.

Proposition 15.4.32 is the Euler sequence of $\mathbb{P}^n$ twisted by $\mathcal{O}(d - 1)$. A rank one foliation of degree $d$ is a section of $T_{\mathbb{P}^n}(d - 1)$ with zeros in codimension at least two, and these sections are the vector fields with coefficients of degree $d$ modulo multiples of $R$. Proposition 15.4.33 is a computation on the blow-up, as in Proposition 15.4.8 for the pencil of planes.

### Examples

**Example 15.4.35 (linear vector fields).** Let $v = \sum_{i=1}^n \mu_i y_i \partial_{y_i}$ on the affine chart $\{x_0 \ne 0\}$ of $\mathbb{P}^n$, with $\mu_i = \lambda_i - \lambda_0$ for the diagonal vector field $\sum_{i=0}^n \lambda_i x_i \partial_{x_i}$, and $\lambda_0, \dots, \lambda_n$ distinct. It is a foliation of degree $1$, with $K_{\mathcal{F}} = 0$ by Proposition 15.4.32. The singular points are the $n + 1$ coordinate points, and the coordinate lines are invariant, with $K_{\mathcal{F}} \cdot C = 0$. The cone theorem has no $K_{\mathcal{F}}$-negative ray to produce, and $K_{\mathcal{F}}$ is nef. The leaves are the orbits of the one-parameter group $t \mapsto \operatorname{diag}(e^{\lambda_0 t}, \dots, e^{\lambda_n t})$. If the $\mu_i$ are proportional to integers, the orbits are algebraic curves: for $n = 2$ and $(\mu_1, \mu_2) = (1, 2)$ they are the conics $y_2 = c y_1^2$, and the foliation is algebraically integrable in the sense of the next chapter. If $\mu_1 / \mu_2 \notin \mathbb{Q}$, the general leaf is not algebraic.

**Example 15.4.36 (the radial foliation of $\mathbb{P}^3$).** Let $\mathcal{F}$ be the radial foliation of $\mathbb{P}^3$ centred at $p$. Here $\rho = 1$ and $K_{\mathcal{F}} = -H$, so the cone of curves is the single ray of a line, which is spanned by an invariant line through $p$ with $-K_{\mathcal{F}} \cdot C = 1 \le 6$, as in Theorem 15.4.26. The foliation is not terminal at $p$, and the invariant lines all pass through $p$, in line with Theorem 15.4.27, which needs terminality along the curve. On the blow-up $Y$ the foliation is regular, and $\gamma$ has $K_{\mathcal{G}} \cdot \gamma = -2$. Theorem 15.4.27 applies to $\gamma$: it moves in the family of fibres of $\pi$, which covers $Y$. Both rays of $Y$ are $K_Y$-negative, with $K_Y \cdot \lambda = -2$ and $K_Y \cdot \gamma = -2$, so the classical program may contract either of them. The foliated program contracts only the ray of $\gamma$.

### Proof

*Proposition 15.4.32.* A rank one foliation on the smooth variety $\mathbb{P}^n$ has $T_{\mathcal{F}}$ a line bundle, so $T_{\mathcal{F}} \cong \mathcal{O}(1 - d)$ for some $d$, and $K_{\mathcal{F}} = -c_1(T_{\mathcal{F}}) = (d - 1) H$. The inclusion $T_{\mathcal{F}} \subseteq T_{\mathbb{P}^n}$ is a nonzero section $s$ of $T_{\mathbb{P}^n}(d - 1)$, and $T_{\mathcal{F}}$ is saturated exactly when the zeros of $s$ have codimension at least two. The Euler sequence (Theorem P3.12.20), twisted by $\mathcal{O}(k)$, is
$$0 \to \mathcal{O}(k) \to \mathcal{O}(k + 1)^{n+1} \to T_{\mathbb{P}^n}(k) \to 0.$$
Since $n \ge 2$, $H^1(\mathbb{P}^n, \mathcal{O}(k)) = 0$ for every $k$, and $H^0(T_{\mathbb{P}^n}(k)) = H^0(\mathcal{O}(k + 1))^{n+1} / R \cdot H^0(\mathcal{O}(k))$. For $k \le -2$ this is zero, so $d - 1 \ge -1$ and $d \ge 0$. For $k = d - 1$ it gives (2): the images of the $\partial_{x_i}$ span $T_{\mathbb{P}^n}(-1)$, the section $s$ is the image of $v = \sum_i F_i \partial_{x_i}$, and $R$ maps to zero.

For $d = 0$, $H^0(\mathcal{O}(-1)) = 0$ and $v = \sum_i a_i \partial_{x_i}$ with $a \in \mathbb{C}^{n+1} \setminus \{0\}$. At a point $[x]$, the kernel of $\mathbb{C}^{n+1} \to T_{[x]} \mathbb{P}^n \otimes \mathcal{O}(-1)$ is the line spanned by $x$, so $s$ vanishes exactly at $p = [a]$, which has codimension $n \ge 2$. The integral curves of $v$ are $t \mapsto x + t a$, and their images are the lines through $p$. For $d = 1$, the $F_i$ are linear forms, and $K_{\mathcal{F}} = 0$ by (1).

*Proposition 15.4.33.* For (1), $Y \subset \mathbb{P}^n \times \mathbb{P}^{n-1}$ is the closure of the graph of the projection from $p$, and $\pi$ is a $\mathbb{P}^1$-bundle whose fibres are the strict transforms of the lines through $p$. These are the closures of the leaves of $\mathcal{G}$ away from $E$, so $\mathcal{G}$ is induced by $\pi$, and since $\pi$ is smooth, $T_{\mathcal{G}} = T_{Y / \mathbb{P}^{n-1}}$ and $K_{\mathcal{G}} = K_Y - \pi^* K_{\mathbb{P}^{n-1}}$. In affine coordinates centred at $p$ the foliation is spanned by $\sum_i x_i \partial_{x_i}$. In the chart $x_1 = u$, $x_i = u w_i$ for $i \ge 2$ of the blow-up, this vector field lifts to $u \partial_u$, since it maps $u$ to $u$ and each $w_i = x_i / x_1$ to $0$. So $\mathcal{G}$ is spanned by $\partial_u = u^{-1} \sigma^* v$, and $T_{\mathcal{G}} = \sigma^* T_{\mathcal{F}} \otimes \mathcal{O}_Y(E)$, which gives $K_{\mathcal{G}} = \sigma^* K_{\mathcal{F}} - E$. As a check, $K_Y = \sigma^* K_{\mathbb{P}^n} + (n - 1) E$ by Theorem P3.12.32 and $\pi^* \mathcal{O}(1) = \sigma^* H - E$, so
$$K_Y - \pi^* K_{\mathbb{P}^{n-1}} = -(n + 1) \sigma^* H + (n - 1) E + n (\sigma^* H - E) = -\sigma^* H - E = \sigma^* K_{\mathcal{F}} - E.$$

For (2), $E$ is a section of $\pi$, so each fibre of $\pi$ meets $E$ transversally in one point, and $E$ is not invariant. The coefficient of $E$ in $K_{\mathcal{G}} - \sigma^* K_{\mathcal{F}}$ is $-1$.

For (3), $\sigma^* H \cdot \gamma = 1$ and $E \cdot \gamma = 1$, so $K_{\mathcal{G}} \cdot \gamma = -2$. For the line $\lambda \subset E$, $\sigma^* H \cdot \lambda = 0$ and $E \cdot \lambda = -1$, since $\mathcal{O}_E(E) \cong \mathcal{O}_{\mathbb{P}^{n-1}}(-1)$. So $K_{\mathcal{G}} \cdot \lambda = 1$ and $K_Y \cdot \lambda = -(n - 1)$. The Picard number of $Y$ is $2$, the curves $\lambda$ and $\gamma$ are contracted by $\sigma$ and by $\pi$, and they span the two extremal rays.

For (4), $\mathcal{G} = T_{Y / \mathbb{P}^{n-1}}$ is a subbundle of $T_Y$, so it is regular. By (3) the ray of $\gamma$ is the only $K_{\mathcal{G}}$-negative extremal ray, and $\pi$ contracts it.

### Exercises

1. (A) Compute $K_{\mathcal{F}}$ and $\operatorname{Sing} \mathcal{F}$ for the foliation of $\mathbb{P}^3$ given by $v = x_1 \partial_{x_0} + x_2 \partial_{x_1} + x_3 \partial_{x_2}$, and describe its leaves.
2. (A) Show that the foliation of $\mathbb{P}^n$ given by $v$ in Proposition 15.4.32 is unchanged when $v$ is replaced by $v + g R$, by showing that $R$ is tangent to the fibres of $\mathbb{C}^{n+1} \setminus \{0\} \to \mathbb{P}^n$.
3. (B) For a foliation of degree $d$ on $\mathbb{P}^2$, show that $\operatorname{Sing} \mathcal{F}$ has $d^2 + d + 1$ points counted with multiplicity, by computing $c_2(T_{\mathbb{P}^2}(d - 1))$.
4. (B) Show that the radial foliation of $\mathbb{P}^n$ is log canonical, using Proposition 15.4.33 and a computation of the discrepancies of a regular rank one foliation with a smooth transverse boundary.
5. (B) In Example 15.4.35 with $n = 2$ and $\mu = (1, -1)$, find the leaves and show that the general leaf closure is a conic through two of the singular points. What changes for $\mu = (1, 1)$?
6. (C) Let $\mathcal{F}$ be a foliation of degree $d \ge 2$ on $\mathbb{P}^3$. Show that $K_{\mathcal{F}}$ is ample, so the cone theorem gives no negative ray. Find a foliation of degree $2$ on $\mathbb{P}^3$ with an invariant line, and compute $K_{\mathcal{F}}$ on it.

### Lean

None of the statements of this section is in Lean. Proposition 15.4.32 needs the Euler sequence and the cohomology of line bundles on projective space, which are not in mmp-lean at the pinned commit.

### Notes and history

McQuillan developed the minimal model program for foliations by curves on varieties with quotient singularities (McQ24, the published version of a 2004 preprint). Cascini and Spicer reproved and extended it on $\mathbb{Q}$-factorial klt 3-folds by reduction to classical log canonical flips, and they say their approach is independent of McQuillan's proof (CS25d). The cone theorem for rank one foliations with log canonical singularities in all dimensions is a consequence of foliated adjunction (CS25a). The base point free theorem is the most recent piece and is claimed in a preprint of 2025 (CS25c, arXiv:2509.03109). The foliations of degree $d$ on $\mathbb{P}^n$ are the classical examples, and the computation of $K_{\mathcal{F}}$ through the Euler sequence is standard.
