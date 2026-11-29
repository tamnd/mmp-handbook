---
title: Properness
nodes: []
sources: [Kol23, HX13, KM97, Stacks, DM69, Has03, KSB88]
reads_with: []
requires: [8.6, 9.5, P3.13, P5.5]
level: research
kind: theorem
status: drafted
drafted_by: writer@claude-opus-5-5
reviewed_by: []
---
## Properness

### Statement

Throughout, $R$ is a discrete valuation ring that is essentially of finite type over $k$, with fraction field $K$ and residue field $\kappa$. For a finite extension $K' \supseteq K$, $R'$ denotes the localization of the integral closure of $R$ in $K'$ at a maximal ideal, again a discrete valuation ring.

**Theorem 13.5.7 (valuative criteria for stacks; cited).** Let $\mathcal{M}$ be an algebraic stack of finite type over $k$ with finite diagonal.

1. $\mathcal{M}$ is separated if and only if for every $R$ as above and any two objects $\xi, \xi'$ of $\mathcal{M}(R)$, every isomorphism $\xi_K \cong \xi'_K$ extends uniquely to an isomorphism $\xi \cong \xi'$.
2. $\mathcal{M}$ is universally closed if and only if for every $R$ and every object $\eta \in \mathcal{M}(K)$ there are a finite extension $K' \supseteq K$ and an object $\xi \in \mathcal{M}(R')$ with $\xi_{K'} \cong \eta_{K'}$.

This is in Stacks, in the chapter on more on morphisms of stacks; that it suffices to test discrete valuation rings essentially of finite type uses that $\mathcal{M}$ is of finite type over $k$.

Lean: not yet in Lean.

**Theorem 13.5.8 (existence and uniqueness of stable limits; cited).** Let $(X_K, \Delta_K)$ be a stable pair over $K$ in $\mathcal{SP}(n, \mathbf{a}, v)(K)$.

1. There are a finite extension $K' \supseteq K$ and a stable family $(X, \Delta) \to \operatorname{Spec} R'$ whose generic fibre is isomorphic to the base change of $(X_K, \Delta_K)$ to $K'$.
2. Two stable families over $\operatorname{Spec} R$ whose generic fibres are isomorphic are isomorphic over $R$, by a unique isomorphism that extends the given one.

This is the stable reduction of Chapter 3 (stable reduction). Part 1 uses semistable reduction (Theorem 8.6.2) and the existence of log canonical models in families of Hacon and Xu (HX13); part 2 holds because the total space of a stable family is the log canonical model of any log resolution, by Corollary 9.5.14 in the normal case. The non-normal case and the boundary with arbitrary coefficients are in Kol23.

Lean: not yet in Lean.

**Corollary 13.5.9 (properness).** The moduli stack $\mathcal{SP}(n, \mathbf{a}, v)$ is a proper Deligne-Mumford stack over $k$, and its coarse moduli space $SP(n, \mathbf{a}, v)$ is a proper algebraic space over $k$.

Lean: not yet in Lean.

### Proof in words

Valuative criteria turn properness into statements about families over a discrete valuation ring. Uniqueness of the stable limit gives separatedness, and its existence after a finite base change gives universal closedness. A proper stack with finite inertia has a proper coarse space, because the map to the coarse space is a universal homeomorphism onto a separated algebraic space.

### Examples

**Example 13.5.10 (the bubble of the four-pointed line).** Let $R = k[t]_{(t)}$ and consider the pair $(\mathbb{P}^1_K, p_1 + p_2 + p_3 + p_4)$ with $p_1 = 0$, $p_2 = t$, $p_3 = 1$, $p_4 = \infty$. It is a stable curve of genus $0$ with four marked points, since $\deg(K + \Delta) = -2 + 4 = 2 > 0$. The trivial family $\mathbb{P}^1 \times \operatorname{Spec} R$ with the four sections is not stable, because $p_1$ and $p_2$ meet over $t = 0$ and the coefficient of the point $0$ in $\Delta_0$ is $2 > 1$. Let $\mathcal{X} \to \mathbb{P}^1 \times \operatorname{Spec} R$ be the blow-up of the point $(0, 0)$, with exceptional curve $E$. In the chart with coordinates $(x, t)$ and $x = ut$, the strict transforms of $\{x = 0\}$ and $\{x = t\}$ are $\{u = 0\}$ and $\{u = 1\}$, which are disjoint. The special fibre is $\mathcal{X}_0 = C \cup E$, two lines meeting in a node, with $p_3, p_4$ on the strict transform $C$ of $\mathbb{P}^1 \times \{0\}$ and $p_1, p_2$ on $E$. On each component $\deg(\omega_{\mathcal{X}_0} + \sum p_i) = -2 + 1 + 2 = 1 > 0$. The total space is smooth, so $K_{\mathcal{X}/R} + \sum p_i$ is Cartier, and it is relatively ample because it has positive degree on both components of the special fibre. So $\mathcal{X} \to \operatorname{Spec} R$ is the stable limit, without a base change. On $\overline{M}_{0,4} \cong \mathbb{P}^1$ the cross-ratio of $(0, t, 1, \infty)$ tends to the boundary point at which $p_1, p_2$ lie on one component.

**Example 13.5.11 (separatedness fails when $K + \Delta$ is numerically trivial).** Take the same family of four points with coefficients $\frac12$: $\Delta_K = \frac12 (p_1 + p_2 + p_3 + p_4)$ with $(p_1, p_2, p_3, p_4) = (0, t, 1, \infty)$. Then $\deg(K + \Delta) = 0$, so the pair is lc with $K + \Delta \equiv 0$, not stable. A collision of two points has coefficient $\frac12 + \frac12 = 1$, which is allowed. The trivial family gives the limit
$$A = (\mathbb{P}^1, \tfrac12 (2 \cdot [0] + [1] + [\infty])), \quad p_1 = p_2 = 0.$$
The coordinate change $x \mapsto x / t$, an isomorphism over $K$, moves the points to $(0, 1, t^{-1}, \infty)$, and the trivial family in the new coordinate gives the limit
$$B = (\mathbb{P}^1, \tfrac12 ([0] + [1] + 2 \cdot [\infty])), \quad p_3 = p_4 = \infty.$$
Both $A$ and $B$ are lc, with $K + \Delta \equiv 0$. They are not isomorphic as labelled pairs: in $A$ the points $p_1, p_2$ coincide and in $B$ they are distinct. So the functor of lc pairs $(\mathbb{P}^1, \frac12 \sum p_i)$ with $K + \Delta \equiv 0$ fails the criterion of Theorem 13.5.7, part 1. With coefficients $\frac12 + \varepsilon$ for $0 < \varepsilon \leq \frac12$ the divisor $K + \Delta$ has degree $4\varepsilon > 0$, a collision has coefficient $1 + 2\varepsilon > 1$, neither $A$ nor $B$ is slc, and the unique stable limit is the bubble of Example 13.5.10.

**Example 13.5.12 (stable limits of curves).** For $n = 1$ and $\Delta = 0$, Theorem 13.5.8 is the stable reduction theorem of Deligne and Mumford (DM69), worked out in Chapter 2 (stable curves). For example the family $y^2 = x^5 + t$ of affine curves of genus $2$, completed by one point at infinity, has a cuspidal special fibre. After the base change $t = s^{10}$ and the substitution $x = s^2 x'$, $y = s^5 y'$, the equation becomes $y'^2 = x'^5 + 1$ after division by $s^{10}$, and the family becomes the constant family of the smooth genus $2$ curve $y^2 = x^5 + 1$. So the stable limit is that smooth curve, and Corollary 13.5.9 gives the properness of $\overline{M}_2$.

### Proof

*Proof of Corollary 13.5.9.* By Proposition 13.5.3 the stack $\mathcal{SP}(n, \mathbf{a}, v)$ is algebraic and of finite type, and by Theorem 13.4.25 it is Deligne-Mumford with finite and reduced automorphism groups. By Theorem 13.5.8, part 2, isomorphisms over $K$ between objects over $R$ extend uniquely. The diagonal of a Deligne-Mumford stack of finite type is unramified and of finite type, and the uniqueness of extensions says that it satisfies the valuative criterion of properness, so it is proper with finite fibres, hence finite. So the diagonal is finite and $\mathcal{SP}(n, \mathbf{a}, v)$ is separated, as Theorem 13.5.7, part 1, also states. Part 2 of Theorem 13.5.7 together with Theorem 13.5.8, part 1, shows that it is universally closed. The stack is separated, universally closed and of finite type, so it is proper.

The inertia of a separated Deligne-Mumford stack is finite. By the theorem of Keel and Mori (KM97) there is a coarse moduli space $\pi \colon \mathcal{SP}(n, \mathbf{a}, v) \to SP(n, \mathbf{a}, v)$, where $SP(n, \mathbf{a}, v)$ is a separated algebraic space of finite type and $\pi$ is proper, surjective and a universal homeomorphism. Let $Y \to SP(n, \mathbf{a}, v)$ be a morphism and $Z \subseteq SP(n, \mathbf{a}, v) \times Y$ closed. Its preimage in $\mathcal{SP}(n, \mathbf{a}, v) \times Y$ is closed, its image in $Y$ is closed because the stack is universally closed, and this image equals the image of $Z$ because $\pi$ is surjective after base change. So the coarse space is universally closed, separated and of finite type, hence proper. $\square$

### Exercises

1. (A) In Example 13.5.10, compute the self-intersections of $C$ and $E$ in $\mathcal{X}$ and check that $C + E$ is the class of a fibre.
2. (A) Find the stable limit of $(\mathbb{P}^1, p_1 + p_2 + p_3 + p_4)$ with $(p_1, p_2, p_3, p_4) = (0, t^2, 1, \infty)$, Show that two blow-ups of the trivial family separate the sections, that the first exceptional curve becomes a $(-2)$-curve without marked points, and that contracting it gives the stable limit, whose total space has an $A_1$ singularity at the node.
3. (B) Let $(p_1, \dots, p_5) = (0, t, 2t, 1, \infty)$ with all coefficients $1$. Show that the stable limit has two components, with $p_1, p_2, p_3$ on one of them, and that it arises from a single blow-up of the trivial family.
4. (B) In Example 13.5.11 let $P = (\mathbb{P}^1, \frac12(2 \cdot [0] + 2 \cdot [\infty]))$ with $p_1 = p_2 = 0$ and $p_3 = p_4 = \infty$. Show that $\operatorname{Aut}(P)$ contains $\mathbb{G}_m$, and that the scalings $x \mapsto cx$ give families over $\mathbb{A}^1$ that degenerate both $A$ and $B$ to $P$. Conclude that the lc pairs with $K + \Delta \equiv 0$ have infinite stabilizers.
5. (B) With weights $(1, 1, \frac13, \frac13, \frac13)$ on the points $(1, \infty, t, 2t, 3t)$, show that the trivial family is already stable, because the three light points may coincide.
6. (C) Prove Theorem 13.5.8, part 2, for stable curves: given two stable families over $R$ that are isomorphic over $K$, take a common resolution of the birational map between the total spaces and show that both are obtained from it by contracting the curves in the special fibre on which $\omega$ has degree $0$.

### Lean

None of the statements of this section is in Lean. Mathlib has no algebraic stacks and no valuative criteria for stacks.

### Notes and history

Deligne and Mumford proved the properness of $\overline{\mathcal{M}}_g$ through stable reduction for curves (DM69). For surfaces, Kollár and Shepherd-Barron proved the existence of stable limits from the minimal model program for threefolds (KSB88). In higher dimension the existence of stable limits follows from semistable reduction and the existence of log canonical models of Hacon and Xu (HX13); Kollár's book Kol23 gives the complete treatment for pairs with arbitrary coefficients and non-normal fibres. Keel and Mori constructed coarse spaces of stacks with finite inertia in KM97. Hassett's spaces of weighted pointed curves (Has03) give the examples of this section with coefficients below $1$.
