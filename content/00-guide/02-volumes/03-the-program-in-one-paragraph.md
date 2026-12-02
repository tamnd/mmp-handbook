---
title: The program in one paragraph
nodes: [MMDZBZY2BV, MMP51FQ005, MMTJ3YNHTG, MMY4HT1Q8M, MMPTP8SV13]
sources: [KM98, BCHM10, Mor25]
reads_with: [KM98:ch3]
requires: []
level: guide
status: drafted
drafted_by: writer@claude-opus-5-5
reviewed_by: []
---
## The program in one paragraph

### A first example

Before the general statement, here is the program on one surface. Let $\pi \colon X \to \mathbb{P}^2$ be the blow-up of a point $p$, with exceptional curve $E$. Let $H$ be a line, and let $\ell$ be the strict transform of a line through $p$, so that $\pi^* H = \ell + E$. The intersection numbers are

$$\ell^2 = 0, \qquad \ell \cdot E = 1, \qquad E^2 = -1.$$

The canonical divisor is $K_X = \pi^* K_{\mathbb{P}^2} + E = -3\ell - 2E$. So

$$K_X \cdot E = -3 + 2 = -1, \qquad K_X \cdot \ell = 0 - 2 = -2.$$

The closed cone of curves $\overline{NE}(X)$ is the cone in the plane $N_1(X)$ spanned by $[E]$ and $[\ell]$ (Exercise 3). Both rays are $K_X$-negative, and each ray has a contraction.

- The contraction of $\mathbb{R}_{\geq 0}[E]$ is the blow-down $\pi \colon X \to \mathbb{P}^2$. On $\mathbb{P}^2$ the divisor $-K = 3H$ is ample, so the next step is $\mathbb{P}^2 \to \mathrm{pt}$, a Mori fibre space.
- The contraction of $\mathbb{R}_{\geq 0}[\ell]$ is the ruling $X \to \mathbb{P}^1$ given by the lines through $p$. Its fibres are the curves $\ell$, and $-K_X \cdot \ell = 2 > 0$. So it is a Mori fibre space at once.

So the end of the program depends on the choice of the ray. The surface $X$ has no minimal model: $K_X \cdot \ell < 0$ for the curves $\ell$ that cover $X$, so $K_X$ is not pseudo-effective.

A second example ends at a minimal model. Let $S \subset \mathbb{P}^3$ be a smooth quartic surface, so $K_S = 0$, and let $X = \mathrm{Bl}_p S$. Then $K_X = E$ and $K_X \cdot E = E^2 = -1$. The program contracts $E$ and stops at $S$, where $K_S = 0$ is nef. Here the end does not depend on any choice: a smooth projective surface with a nef canonical divisor is the unique minimal model in its birational class (Corollary P5.12.23).

### The statement

Let $X$ be a normal $\mathbb{Q}$-factorial projective variety over an algebraically closed field of characteristic 0, and let $(X, \Delta)$ be a klt pair. Chapter 3 of this volume defines the words. A *$(K + \Delta)$-MMP* is a sequence of birational maps $X = X_0 \dashrightarrow X_1 \dashrightarrow \cdots$. Each map is the divisorial contraction or the flip of a $(K_{X_i} + \Delta_i)$-negative extremal ray, and $\Delta_{i+1}$ is the push-forward of $\Delta_i$. The *termination conjecture* says that every such sequence is finite. At the last pair $(X_m, \Delta_m)$ of a finite sequence, one of two things holds. Either $K_{X_m} + \Delta_m$ is nef, and $(X_m, \Delta_m)$ is a *minimal model*. Or there is a contraction $X_m \to Y$ of an extremal ray with $\dim Y < \dim X_m$, and $-(K_{X_m} + \Delta_m)$ is ample over $Y$: a *Mori fibre space*. The *abundance conjecture* adds that on a minimal model the divisor $K + \Delta$ is semiample: a multiple of it defines a morphism.

### What is known

Each step of the program exists. The cone and contraction theorems give the extremal rays and their contractions:

Node: MMDZBZY2BV · Lean: `MinimalModel.ConeTheoremKlt`

The flips of klt pairs exist in all dimensions (Birkar, Cascini, Hacon and McKernan, BCHM10):

Node: MMP51FQ005 · Lean: `MinimalModel.KltFlips`

What is not known is that the program stops. Termination of flips is a theorem in dimension at most 3. In dimension 4 it is a theorem in important cases, for example when $K + \Delta$ is pseudo-effective (Moraga, Mor25). In general it is an open conjecture from dimension 4 on (Section 2.4):

Node: MMTJ3YNHTG · Lean: `MinimalModel.Termination`

The existence of minimal models for lc pairs with $K + \Delta$ pseudo-effective is a theorem in dimension at most 3, and in dimension 4 it follows from Moraga's theorem (Volume 10, Chapter 3). It is open in general. Abundance is a theorem in dimension at most 3 and open from dimension 4 on:

Node: MMY4HT1Q8M · Lean: `MinimalModel.MinimalModelConj`

Node: MMPTP8SV13 · Lean: `MinimalModel.Abundance`

### Exercises

1. (A) Check $K_X \cdot E = -1$ and $K_X \cdot \ell = -2$ on $X = \mathrm{Bl}_p \mathbb{P}^2$ from $K_X = \pi^* K_{\mathbb{P}^2} + E$, $\pi^* H = \ell + E$ and $E^2 = -1$.
2. (A) Let $S$ be a smooth quartic surface and $X = \mathrm{Bl}_p S$. Show that $K_X$ is not nef and that $K_X$ is pseudo-effective.
3. (B) Let $X = \mathrm{Bl}_p \mathbb{P}^2$. Show that $\overline{NE}(X) = \mathbb{R}_{\geq 0}[\ell] + \mathbb{R}_{\geq 0}[E]$. (Hint: an irreducible curve $C \neq E$ has a class $d\,\pi^*H - mE$ in the basis $\pi^* H, E$ of $N_1(X)$, with $d = \deg \pi(C)$ and $m$ the multiplicity of $\pi(C)$ at $p$. Write it as $d\,\ell + (d - m)E$, and use a line through $p$ and another point of $\pi(C)$ to show $m \leq d$.)
4. (B) Let $X = \mathrm{Bl}_{p, q} \mathbb{P}^2$ be the blow-up at two points. Find three $(-1)$-curves on $X$. Run the program in two ways: one way ends at $\mathbb{P}^2 \to \mathrm{pt}$, and the other at $\mathbb{P}^1 \times \mathbb{P}^1 \to \mathbb{P}^1$. (Hint: the strict transform of the line through $p$ and $q$ is a $(-1)$-curve.)
