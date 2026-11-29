---
title: Summary and pointers
nodes: []
sources: [Fuj18b, Liu18, LX19, SS17, XZ21, Xu25]
reads_with: []
requires: [14.2, 14.3, 14.4, 14.5, 4.3, 17.4]
level: research
kind: theorem
status: drafted
drafted_by: writer@claude-opus-5-5
reviewed_by: []
---
## Summary and pointers

### Statement

This section summarizes the volume, proves the volume bound for K-semistable Fano varieties from the local-global inequality, states the conjecture of Spotti and Sun on the normalized volume of singular points and its known cases, and points to the later volumes. The table lists the main results with the chapter where each is stated.

| chapter | main results |
|---|---|
| Chapter 1, test configurations | test configurations, the Donaldson-Futaki and Ding invariants, K-semistability, K-stability and K-polystability, the Futaki invariant of $\operatorname{Bl}_p \mathbb{P}^2$ |
| Chapter 2, the valuative criterion | the invariant $\beta$ and the Fujita-Li criterion, the thresholds $\delta$ and $\alpha$, $\mathbb{P}^2$ is K-stable and $\operatorname{Bl}_p \mathbb{P}^2$ is not, $\delta$ of del Pezzo surfaces |
| Chapter 3, the normalized volume | the normalized volume, its minimizer, the stable degeneration theorem, the local-global inequality, the normalized volume of $\frac1n(1, 1)$ |
| Chapter 4, finite generation | Theorem 14.4.7, Theorem 14.4.11, Corollary 14.4.12, Theorem 14.4.19, Theorem 14.4.20, Theorem 14.4.27, Theorem 14.4.28 |
| Chapter 5, K-moduli | Theorem 14.5.2, Corollary 14.5.6, Theorem 14.5.16, Theorem 14.5.17, Theorem 14.5.21, Theorem 14.5.23 |
| Chapter 6, examples and the Yau-Tian-Donaldson theorem | Theorem 14.6.3, Proposition 14.6.5, Theorem 14.6.10, Theorem 14.6.11, Corollary 14.6.16 |

The logic of the volume runs as follows. The valuative criterion of Chapter 2 turns K-stability, a condition on all test configurations, into the inequality $\delta \ge 1$ on valuations. The finite generation of Chapter 4 turns the valuations that compute $\delta$ back into test configurations, and gives the optimal and the K-polystable degenerations. Chapter 5 uses these degenerations, with the boundedness of complements of Volume 12, to build the projective K-moduli space. The normalized volume of Chapter 3 controls the singularities that appear in it, as in the proof of Proposition 14.6.5.

**Corollary 14.6.20 (the volume bound; Fujita; Liu).** Let $(X, \Delta)$ be a K-semistable log Fano pair of dimension $n$. Then $\operatorname{vol}(-(K_X + \Delta)) \le (n + 1)^n$. Equality holds if and only if $(X, \Delta) \cong (\mathbb{P}^n, 0)$ (Fuj18b for smooth $X$; Liu18 and LX19 in general; cited).

Lean: not yet in Lean.

**Conjecture 14.6.21 (the volume of singular points; Spotti and Sun).** Let $x \in X$ be a klt singularity of dimension $n \ge 2$ that is not smooth. Then $\widehat{\operatorname{vol}}(x, X) \le 2(n - 1)^n$, with equality if and only if $x \in X$ is an ordinary double point (SS17).

**Theorem 14.6.22 (the known cases; Liu and Xu; cited).** Conjecture 14.6.21 holds for $n \le 3$. Every smooth cubic threefold is K-stable, and the closure of the smooth cubic threefolds in the K-moduli space is the GIT quotient $\mathbb{P}(H^0(\mathbb{P}^4, \mathcal{O}(3))) /\!/ \operatorname{SL}_5$ (LX19).

Lean: not yet in Lean.

**Proposition 14.6.23 (the conjecture for surfaces).** Conjecture 14.6.21 holds for $n = 2$: a singular klt surface point has $\widehat{\operatorname{vol}}(x, X) \le 2$, with equality if and only if it is of type $A_1$.

Lean: not yet in Lean.

**Remark 14.6.24 (pointers to the later volumes).** Volume 15 develops the minimal model program for foliations. It does not depend on this volume. Volume 16, the dated report on the frontier of 2026, records the generalized pairs that Volume 12 introduced and that appear in the proofs of boundedness used here. Volume 17, Chapter 4, Section 3, lists the open problems of K-stability that the records of the project name: Remark 17.4.7 records the claim of a K-polystable polarized 5-fold with no constant scalar curvature Kähler metric, which shows that the Yau-Tian-Donaldson theorem of Section 2 does not extend in its naive form beyond the Fano case, and Remark 17.4.8 lists the cscK form of the conjecture among the open problems.

### Proof in words

The volume bound is the local-global inequality at a smooth point. Every K-semistable pair satisfies $\operatorname{vol}(-(K_X + \Delta)) \le (1 + \frac1n)^n \widehat{\operatorname{vol}}(x, X, \Delta)$ at every point $x$, and at a smooth point outside the boundary the normalized volume is $n^n$, its largest value. The product $(1 + \frac1n)^n n^n$ is $(n + 1)^n$, the volume of $\mathbb{P}^n$. The equality case needs more: a pair of volume $(n + 1)^n$ has equality at every smooth point, and Liu and Xu show that this forces $X \cong \mathbb{P}^n$.

The conjecture of Spotti and Sun says that singular points are uniformly smaller than smooth ones in the sense of the normalized volume, and that the ordinary double point is the largest singularity. With the local-global inequality, it bounds the volume of a K-semistable Fano variety with a singular point by $(1 + \frac1n)^n \cdot 2(n - 1)^n$. For surfaces it follows from the formula $4/|G|$ of Theorem 14.6.4. For threefolds Liu and Xu proved it, and used it to show that every K-semistable degeneration of smooth cubic threefolds is a cubic threefold, as Odaka, Spotti and Sun did for cubic surfaces.

### Examples

**Example 14.6.25 (weighted projective planes and the volume bound).** For $X = \mathbb{P}(1, 1, n)$, $\operatorname{vol}(-K_X) = (n + 2)^2/n$, as in Example 14.5.10. For $n \ge 5$ this is more than $9$: for $n = 5$ it is $\frac{49}{5}$. So Corollary 14.6.20 alone shows that $\mathbb{P}(1, 1, n)$ is K-unstable for $n \ge 5$. For $n = 4$ the volume is exactly $9$, and as $X \not\cong \mathbb{P}^2$ the equality case shows again that $X$ is K-unstable. For $n = 2$ and $n = 3$ the volume bound is not enough, and the local-global inequality at the singular point is needed, as in Example 14.5.10.

**Example 14.6.26 (ordinary double points in dimensions two and three).** In dimension $2$ the ordinary double point is $A_1 = \mathbb{C}^2 / \{\pm 1\}$, and Theorem 14.6.4 gives $\widehat{\operatorname{vol}} = 2 = 2(2 - 1)^2$, the value of Conjecture 14.6.21. In dimension $3$ the ordinary double point $x^2 + y^2 + z^2 + w^2 = 0$ has $\widehat{\operatorname{vol}} = 16 = 2 \cdot 2^3$, computed by the valuation $\operatorname{ord}_0$, as in the chapter on the normalized volume. A K-semistable Fano threefold with a singular point therefore has $\operatorname{vol}(-K_X) \le (\frac43)^3 \cdot 16 = \frac{1024}{27}$, by Theorem 14.6.22. A cubic threefold has $\operatorname{vol}(-K_X) = (2H)^3 = 24$, below this bound, and indeed cubic threefolds with ordinary double points appear in the K-moduli space of Theorem 14.6.22.

### Proof

*Proof of Corollary 14.6.20 (the bound).* The set of points of $X$ that are smooth and not in $\operatorname{Supp} \Delta$ is open and dense; let $x$ be such a point. Near $x$ the pair $(X, \Delta)$ is the smooth germ $(\mathbb{A}^n, 0)$ with no boundary, so $\widehat{\operatorname{vol}}(x, X, \Delta) = n^n$, by the chapter on the normalized volume. The local-global inequality of Liu (Liu18), from the same chapter, gives
$$\operatorname{vol}(-(K_X + \Delta)) \le \Big( 1 + \frac1n \Big)^n \widehat{\operatorname{vol}}(x, X, \Delta) = \Big( \frac{n + 1}{n} \Big)^n n^n = (n + 1)^n.$$
The equality case is cited. $\square$

*Proof of Proposition 14.6.23.* By Theorem 4.3.18, a klt surface singularity is $\mathbb{C}^2 / G$ with $G \subset \operatorname{GL}_2(\mathbb{C})$ finite without pseudo-reflections, and it is singular if and only if $G \ne 1$. By Theorem 14.6.4, $\widehat{\operatorname{vol}}(x, X) = 4/|G| \le 2$, with equality if and only if $|G| = 2$. Let $G = \{1, g\}$. The element $g$ has order $2$, so it is diagonalizable with eigenvalues $\pm 1$, and $g \ne 1$. If exactly one eigenvalue were $-1$, then $g$ would be a pseudo-reflection. So $g = -1$, and $x$ is $\frac12(1, 1)$, which is $A_1$ by Theorem 4.3.13. $\square$

### Exercises

1. (A) Check Corollary 14.6.20 for $\mathbb{P}^1 \times \mathbb{P}^1$, $\mathbb{P}^1 \times \mathbb{P}^1 \times \mathbb{P}^1$ and the quadric threefold, and for the pairs $(\mathbb{P}^1, \Delta)$ of Proposition 14.4.29.
2. (A) Show that $\mathbb{P}(1, 1, n)$ for $n \ge 5$ violates the volume bound, and that $\mathbb{P}(1, 2, 3)$, with $\operatorname{vol}(-K) = 6$, does not; decide whether $\mathbb{P}(1, 2, 3)$ is K-semistable with the local-global inequality at its singular point of type $\frac13(1, 2)$.
3. (B) Find the surface quotient singularities $x$ with $\frac94 \widehat{\operatorname{vol}}(x, X) \ge 3$, and show that the list contains a point that is not Gorenstein. Explain why Proposition 14.6.5 needs the hypothesis of canonical singularities.
4. (B) Let $X$ be a K-semistable del Pezzo surface of degree $d$ with a singular point. Show that $d \le \frac92$, so $d \le 4$, using Proposition 14.6.23 and the local-global inequality.
5. (B) Assuming Conjecture 14.6.21, show that a K-semistable Fano variety of dimension $n$ with $\operatorname{vol}(-K_X) > 2 (n + 1)^n (n - 1)^n / n^n$ is smooth, and compute this bound for $n = 2, 3, 4$.
6. (C) Show that $\mathbb{P}(1, 1, 2)$ is the quadric cone in $\mathbb{P}^3$ and that its singular point is of type $A_1$. Use Exercise 4 to show that every K-semistable del Pezzo surface of degree at least $5$ is smooth, and conclude with Theorem 14.6.14 and Theorem 14.6.10 that $\mathbb{P}^1 \times \mathbb{P}^1$ is the only K-semistable del Pezzo surface of degree $8$.

### Lean

The statements of this section are not in Lean, and the map of the project has no node for the volume bound or the normalized volume.

### Notes and history

The volume bound was proved by Fujita (Fuj18b) for smooth K-semistable Fano manifolds, after the bound of Kähler-Einstein Fano manifolds by Berman and Berndtsson in the toric case, and by Liu (Liu18) for singular ones through the local-global inequality. The conjecture on the volume of singular points is due to Spotti and Sun (SS17), who proved it in dimension $3$ for smoothable singularities with analytic methods; Liu and Xu (LX19) proved it in dimension $3$ in general, and applied it to the K-moduli of cubic threefolds. The finite degree formula of Xu and Zhuang (XZ21) is the input in dimension $2$. Xu25 treats all of these results in its last chapters, together with the further examples of K-moduli of del Pezzo surfaces of degrees $1$ to $4$ and of Fano threefolds.
