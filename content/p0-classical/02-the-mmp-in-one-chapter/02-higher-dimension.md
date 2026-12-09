---
title: The program in higher dimension
nodes: [MMDZBZY2BV, MMP51FQ005, MMH0CM56AA, MMTJ3YNHTG, MMBTDMD2XP, MM193HWD2S, MMY4HT1Q8M, MMPTP8SV13]
sources: [KM98, Mat02, Kol87, Mor88, Sho92, Kaw92, BCHM10, Mor25]
reads_with: [KM98:ch1, Mat02:ch1, Kol87:lecture1]
requires: []
level: guide
status: drafted
drafted_by: writer@claude-opus-5-5
reviewed_by: []
---
## The program in higher dimension

In dimension 3 and higher, a smooth projective variety $X$ has no simple analogue of a $(-1)$-curve. Mori's idea is to look at the curves on which $K_X$ is negative. This section first contracts one surface in a 3-fold by hand, and then describes the steps of the program and what is known about them.

### An example: a plane with normal bundle $\mathcal{O}(-2)$

Let $X$ be a smooth 3-fold that contains a surface $E \cong \mathbb{P}^2$ with normal bundle $\mathcal{O}_E(E) = \mathcal{O}_{\mathbb{P}^2}(-2)$. Such an $X$ exists (Exercise 6).

**The canonical divisor on $E$.** The adjunction formula says $K_E = (K_X + E)|_E$. Here $K_E = \mathcal{O}(-3)$ and $E|_E = \mathcal{O}(-2)$, so
$$K_X|_E = \mathcal{O}(-3) \otimes \mathcal{O}(-2)^{-1} = \mathcal{O}(-1).$$
For a line $\ell \subset E$ this gives $K_X \cdot \ell = -1$ and $E \cdot \ell = -2$. So $K_X$ is negative on the lines of $E$, and the program can contract $E$.

**The contraction.** The contraction $f \colon X \to Z$ maps $E$ to one point $z$. Near $z$, the variety $Z$ is the quotient $\mathbb{A}^3 / \{\pm 1\}$ of $\mathbb{A}^3$ by $x \mapsto -x$, the point of type $\frac12(1,1,1)$. So $Z$ is singular, although $X$ is smooth.

**The discrepancy.** A multiple of $K_Z$ is Cartier (Exercise 7), so we can write $K_X = f^* K_Z + aE$ with $a \in \mathbb{Q}$. The pull-back $f^* K_Z$ is trivial on $E$, because $f$ maps $E$ to a point. Restrict to $E$:
$$\mathcal{O}(-1) = K_X|_E = a \cdot E|_E = a \cdot \mathcal{O}(-2),$$
so $a = \frac12$. The discrepancy of $E$ is $\frac12 > 0$, and $z$ is a *terminal* singularity. The check on a line: $K_X \cdot \ell = \frac12 E \cdot \ell = \frac12 \cdot (-2) = -1$.

So the program must work with singular varieties from the start. The classes of singularities (terminal, canonical, klt, lc) are in Volume 0 Chapter 3 and in Volume 4.

### One step of the program

The program runs a finite sequence of steps. Each step makes $X$ simpler, and the program ends at a variety $X'$ birational to $X$ of one of two kinds:

- a *minimal model*: $K_{X'}$ is nef;
- a *Mori fibre space*: a morphism $X' \to Z$ with connected fibres, $\dim Z < \dim X'$, and $-K_{X'}$ ample on the fibres.

Suppose that $K_X$ is not nef. The *cone theorem* says that the curves $C$ with $K_X \cdot C < 0$ lie in a small part of the cone of curves, spanned by countably many *extremal rays*, each spanned by a rational curve. The *contraction theorem* gives, for each such ray $R$, a morphism $\varphi_R \colon X \to Z$ that contracts exactly the curves in $R$. Both theorems hold for klt pairs, a class of mildly singular varieties with a boundary divisor that Volume 4 defines.

Node: MMDZBZY2BV · Lean: `MinimalModel.ConeTheoremKlt`

The contraction $\varphi_R$ is of one of three types.

1. *Fibre type*: $\dim Z < \dim X$. Then $X \to Z$ is a Mori fibre space, and the program stops.
2. *Divisorial*: $\varphi_R$ is birational and contracts a divisor. Then $Z$ replaces $X$, and the program goes on. The example above is of this type.
3. *Small*: $\varphi_R$ is birational and contracts only a set of codimension at least 2. Then $K_Z$ is not $\mathbb{Q}$-Cartier, and $Z$ is a bad place to go on. The program replaces $X$ by the *flip* $X^+$ of $\varphi_R$: a variety with a small contraction $X^+ \to Z$ such that $K_{X^+}$ is positive on the curves that it contracts. The map $X \dashrightarrow X^+$ is an isomorphism outside a set of codimension at least 2.

The reason that $K_Z$ is not $\mathbb{Q}$-Cartier in the small case is short. Suppose that $mK_Z$ is Cartier for some $m \ge 1$. Then $\varphi_R^*(mK_Z)$ and $mK_X$ are equal outside the exceptional set. That set has codimension at least 2, and a divisor class is fixed by its restriction to the complement of such a set. So $\varphi_R^*(mK_Z)$ is linearly equivalent to $mK_X$. Let $C$ be a curve in $R$. Then $\varphi_R$ maps $C$ to a point, and
$$m K_X \cdot C = \varphi_R^*(mK_Z) \cdot C = 0.$$
But $K_X \cdot C < 0$, so this is impossible.

The flips of klt pairs exist in all dimensions. This is a theorem of Birkar, Cascini, Hacon and McKernan (BCHM10). Before it, Mori proved the existence of flips for terminal 3-folds (Mor88), Shokurov for log flips of 3-folds (Sho92), and Shokurov for 4-folds.

Node: MMP51FQ005 · Lean: `MinimalModel.KltFlips`

### Termination

The program stops if no infinite sequence of flips exists. Divisorial contractions lower the Picard number, so they cannot go on for ever, but a flip does not change the Picard number. Termination of flips is a theorem for 3-folds (Shokurov for terminal flips; Kawamata for lc flips, Kaw92):

Node: MMH0CM56AA · Lean: `MinimalModel.ThreefoldTermination`

In dimension 4 and higher, termination is an open conjecture in general:

Node: MMTJ3YNHTG · Lean: `MinimalModel.Termination`

For lc 4-folds with rational boundary, a proof of termination was claimed in 2026. No referee has checked the claim, so the handbook calls it claimed:

Node: MMBTDMD2XP · Lean: `MinimalModel.TerminationLc4Rational`

BCHM10 avoids the general question. It runs the program *with scaling*, a careful choice of the ray at each step, and shows that this program stops when the boundary is big. One result is the finite generation of the canonical ring of a smooth projective variety:

Node: MM193HWD2S · Lean: `MinimalModel.FiniteGenerationCanonical`

### What is open

Two conjectures remain. The *minimal model conjecture* says that each klt pair $(X, \Delta)$ with $K_X + \Delta$ pseudo-effective has a minimal model. *Abundance* says that on a minimal model, $K_X + \Delta$ is semiample: a multiple of it is the pull-back of an ample divisor under a morphism.

- The minimal model conjecture is a theorem for surfaces and 3-folds. It is also a theorem for 4-folds, through Moraga's termination of flips for lc 4-folds with $K + \Delta$ pseudo-effective (Mor25). For 5-folds only special cases are known. In all dimensions BCHM10 proves it when $\Delta$ is big or $K_X + \Delta$ is big. The general conjecture is open.
- Abundance is a theorem for surfaces and 3-folds. It is open from dimension 4 on.

Node: MMY4HT1Q8M · Lean: `MinimalModel.MinimalModelConj`

Node: MMPTP8SV13 · Lean: `MinimalModel.Abundance`

Volume 0 Section 2.4 gives the full table by dimension, with the references.

### Exercises

1. (A) Explain why a divisorial contraction lowers the Picard number by 1, and why a flip does not change it. Use only the facts in this section and the rule that $\rho(X) = \rho(Z) + 1$ for the contraction of one extremal ray.
2. (A) The quotient $\frac12(1,1,1)$ is the cone over the Veronese surface. Its ring of invariants is generated by the six monomials of degree 2 in $x, y, z$. List them.
3. (A) In the example, let $C \subset E$ be a conic. Find $K_X \cdot C$ and $E \cdot C$, and check that $K_X \cdot C = \frac12 E \cdot C$.
4. (B) Let $X$ be the blow-up of a smooth 3-fold at a point, with exceptional divisor $E \cong \mathbb{P}^2$ and normal bundle $\mathcal{O}(-1)$. Use the method of the example to show that $K_X = f^* K_Z + 2E$.
5. (B) Let $E \cong \mathbb{P}^1 \times \mathbb{P}^1$ be a surface in a smooth 3-fold $X$ with normal bundle $\mathcal{O}(-1, -1)$, and let $f \colon X \to Z$ contract $E$ to a point. Find $K_X|_E$, and show that $K_X = f^* K_Z + E$, given that $K_Z$ is Cartier. (Hint: $K_E = \mathcal{O}(-2, -2)$.)
6. (B) Let $\pi \colon Y \to \mathbb{A}^3$ be the blow-up of the origin, with exceptional divisor $F \cong \mathbb{P}^2$. The map $x \mapsto -x$ lifts to $Y$ and fixes each point of $F$. Show that $X = Y / \{\pm 1\}$ is smooth, and that the image $E$ of $F$ has normal bundle $\mathcal{O}(-2)$. (Hint: in the chart $x = x_1$, $y = x_1 y_1$, $z = x_1 z_1$ the map is $(x_1, y_1, z_1) \mapsto (-x_1, y_1, z_1)$.)
7. (C) Let $Z = \mathbb{A}^3 / \{\pm 1\}$. Show that $2K_Z$ is Cartier. (Hint: the form $dx \wedge dy \wedge dz$ changes sign under $x \mapsto -x$, and its square does not.) Then show that $K_Z$ is not Cartier.
