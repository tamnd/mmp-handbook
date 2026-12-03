---
title: Curves and surfaces
nodes: [MMRP5RX4JJ, MM861R2D6G]
sources: [Rei97, Bea96, Har77]
reads_with: [Rei97:ch1, Bea96:ch2, Har77:V.5]
requires: []
level: guide
status: drafted
drafted_by: writer@claude-opus-5-5
reviewed_by: []
---
## Curves and surfaces

Birational geometry asks when two varieties have the same field of rational functions. Such varieties are *birational*. Chapter 5 defines the words. This section first runs the program on one surface by hand, and then says what the program does for curves and for surfaces.

### An example: the plane blown up at two points

Let $p$ and $q$ be two points of $\mathbb{P}^2$, and let $\pi \colon X \to \mathbb{P}^2$ be the blow-up of both (Chapter 5). The surface $X$ has three classes of curves that we use:

- $H$, the pull-back of a line of $\mathbb{P}^2$;
- $E_1$ and $E_2$, the exceptional curves over $p$ and $q$.

They span the Picard group, and the intersection numbers are
$$H^2 = 1, \qquad E_1^2 = E_2^2 = -1, \qquad H \cdot E_i = 0, \qquad E_1 \cdot E_2 = 0.$$
The canonical divisor is $K_X = -3H + E_1 + E_2$.

Let $L$ be the strict transform of the line through $p$ and $q$. Its class is $L = H - E_1 - E_2$, because the line goes through each point once. Then
$$L^2 = 1 - 1 - 1 = -1, \qquad K_X \cdot L = -3 + 1 + 1 = -1.$$
A smooth rational curve with self-intersection $-1$ is a *$(-1)$-curve*. So $X$ has three $(-1)$-curves: $E_1$, $E_2$ and $L$. Also $E_1 \cdot L = E_2 \cdot L = 1$, and $E_1 \cdot E_2 = 0$.

The program contracts $(-1)$-curves, and here it has a choice.

1. Contract $E_1$ and $E_2$. The result is $\mathbb{P}^2$.
2. Contract $L$. Each line through $p$ gives a curve of class $H - E_1$ on $X$, and $(H - E_1) \cdot L = 1 - 0 - 0 - 1 = 0$. The pencils of lines through $p$ and through $q$ give a morphism $X \to \mathbb{P}^1 \times \mathbb{P}^1$ that sends a point $x$ to the line $px$ and the line $qx$. It contracts $L$ to one point, and it is the contraction of $L$ (P5, Example P5.7.7). The images of $E_1$ and $E_2$ are a fibre of each ruling.

So the program on $X$ can end at $\mathbb{P}^2$ or at $\mathbb{P}^1 \times \mathbb{P}^1$. Both ends are birational to $X$, but they are not isomorphic. Two curves on $\mathbb{P}^2$ always meet. On $\mathbb{P}^1 \times \mathbb{P}^1$, two different fibres $\{a\} \times \mathbb{P}^1$ and $\{b\} \times \mathbb{P}^1$ of one ruling do not meet. P5, Example P5.12.26, runs the program on this surface in full.

### Curves

For curves the question has a simple answer. Each birational class of curves contains exactly one smooth projective curve, up to isomorphism. The genus $g$ of this curve is the main invariant, and the degree of the canonical divisor $K$ is $2g - 2$. So there are three cases: $\mathbb{P}^1$, with $\deg K < 0$; the elliptic curves of Chapter 7, with $K = 0$; and the curves of genus at least 2, with $\deg K > 0$.

### Surfaces

For surfaces one birational class contains many smooth projective surfaces. If $X$ is one and $p$ is a point of $X$, the blow-up $\mathrm{Bl}_p X$ of Chapter 5 is another. It replaces $p$ by a $(-1)$-curve $E \cong \mathbb{P}^1$. Castelnuovo's theorem says that this is the only way a $(-1)$-curve appears: each $(-1)$-curve on a smooth projective surface is the exceptional curve of the blow-up of a smooth surface at a point.

Node: MMRP5RX4JJ · Lean: `MinimalModel.Castelnuovo`

So a smooth projective surface can be made smaller by the contraction of its $(-1)$-curves. Each contraction lowers the rank of the Néron-Severi group by 1, so the process stops. The result is a *minimal surface*: a surface with no $(-1)$-curve. The canonical divisor tells where the process ends. The program for surfaces, in the form of Mori, says that each smooth projective surface $X$ has a birational morphism to a surface $Y$ such that one of two things holds:

- $K_Y$ is nef, that is $K_Y \cdot C \ge 0$ for every curve $C$ on $Y$; then $Y$ is the unique minimal model of $X$;
- $Y$ is $\mathbb{P}^2$, or $Y$ maps to a curve and each fibre is $\mathbb{P}^1$; then $-K_Y$ is positive on the fibres, and $Y$ is a *Mori fibre space*.

Node: MM861R2D6G · Lean: `MinimalModel.SurfaceMMP`

In the second case $X$ is covered by rational curves, and the surface $Y$ is not unique. The example above shows this: $\mathbb{P}^2$ is a Mori fibre space over a point, and $\mathbb{P}^1 \times \mathbb{P}^1$ is a Mori fibre space over $\mathbb{P}^1$ by either projection.

### Exercises

1. (A) The blow-up $\pi \colon X \to \mathbb{P}^2$ at a point $p$ has $K_X = \pi^* K_{\mathbb{P}^2} + E$ and $K_{\mathbb{P}^2} = -3H$, with $H$ a line. Use $E^2 = -1$ and $\pi^*H \cdot E = 0$ to show that $K_X \cdot E = -1$.
2. (A) Let $\ell$ be the strict transform on $X$ of a line through $p$. Use $\pi^*H = \ell + E$ to show that $\ell^2 = 0$ and $K_X \cdot \ell = -2$.
3. (A) Show that $K$ of a smooth plane curve of degree $d$ has degree $d(d - 3)$, given the adjunction formula $K_C = (K_{\mathbb{P}^2} + C)|_C$. Which degrees give the three cases of the curves?
4. (A) Show that a smooth projective surface with $K$ nef has no $(-1)$-curve.
5. (B) In the example, show that $E_1$, $E_2$ and $L$ are the only $(-1)$-curves on $X$. (Hint: write a $(-1)$-curve $C \neq E_1, E_2$ as $aH - b_1 E_1 - b_2 E_2$ with $a \ge 1$ and $b_i = C \cdot E_i \ge 0$. The conditions $C^2 = -1$ and $K_X \cdot C = -1$ give $b_1 + b_2 = 3a - 1$ and $b_1^2 + b_2^2 = a^2 + 1$. Use $(b_1 + b_2)^2 \le 2(b_1^2 + b_2^2)$.)
6. (B) Let $\sigma \colon X \to Y$ be the contraction of a $(-1)$-curve $L$, and let $C \neq L$ be a curve on $X$ with $C \cdot L = m$. Use $\sigma^* \sigma_* C = C + mL$ to show that $(\sigma_* C)^2 = C^2 + m^2$. In the example, find $(\sigma_* E_1)^2$ and $\sigma_* E_1 \cdot \sigma_* E_2$.
7. (C) Let $X$ be the blow-up of $\mathbb{P}^2$ at three points that are not on a line. Show that $X$ has exactly six $(-1)$-curves, and that the strict transforms of the three lines through two of the points are disjoint. Their contraction gives $\mathbb{P}^2$ again. Which map of Chapter 5 is the composite $\mathbb{P}^2 \dashrightarrow \mathbb{P}^2$?
