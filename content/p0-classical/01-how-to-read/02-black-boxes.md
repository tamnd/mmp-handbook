---
title: The black boxes
nodes: []
sources: [Hir64, Kol07, Har66, Gro61, Huy05, Wel80, Ser56, SGA6, Kle66, BDPP13]
reads_with: [Kol07:ch1, Kol07:ch3]
requires: []
level: guide
status: drafted
drafted_by: writer@claude-opus-5-5
reviewed_by: []
---
## The black boxes

A result that a P volume states without proof is a *black box*. The proof is long and does not teach a method that the program uses. The handbook states each black box with care, gives its reference, and writes "black box" at each use. This section first shows the most used black box on one example, and then lists all of them.

### An example: the resolution of the cusp

Let $C \subset \mathbb{A}^2$ be the cusp $y^2 = x^3$. A *log resolution* of the pair $(\mathbb{A}^2, C)$ is a proper birational morphism $f \colon Y \to \mathbb{A}^2$ from a smooth surface such that the exceptional curves and the strict transform of $C$ are smooth and cross transversally, with at most two of them through each point. For the cusp, three blow-ups of points give one.

1. Blow up the origin. In the chart $y = x y_1$ the equation becomes $x^2 (y_1^2 - x) = 0$. The exceptional curve $E_1$ is $x = 0$, and the strict transform $C_1 \colon y_1^2 = x$ is smooth. But $C_1$ is tangent to $E_1$ at the point $x = y_1 = 0$.
2. Blow up that point. In the chart $x = y_1 x_2$ the strict transform of $C_1$ is $C_2 \colon y_1 = x_2$, the new exceptional curve $E_2$ is $y_1 = 0$, and the strict transform of $E_1$ is $x_2 = 0$. Now the three curves $C_2$, $E_1$ and $E_2$ go through one point, the origin of the chart.
3. Blow up that point. The new exceptional curve $E_3$ meets $C_3$, $E_1$ and $E_2$ at three different points, transversally, and no other two curves meet.

So $f \colon Y \to \mathbb{A}^2$, the composite of the three blow-ups, is a log resolution. Two rules give the coefficients. When we blow up a point $p$, the new curve has coefficient $\operatorname{mult}_p D$ in the pull-back of a divisor $D$, and coefficient $1 + \operatorname{mult}_p R$ in the canonical divisor, where $R$ is the part of the canonical divisor that the earlier blow-ups added. At the second and third centres all the curves are smooth, so $\operatorname{mult}_p$ is the sum of the coefficients of the curves through $p$. This gives
$$f^* C = C_3 + 2E_1 + 3E_2 + 6E_3, \qquad K_Y = f^* K_{\mathbb{A}^2} + E_1 + 2E_2 + 4E_3.$$
Volume 4 uses these two lines to compute the log canonical threshold $\operatorname{lct}(\mathbb{A}^2; C) = \min\bigl(1, \frac{1 + 1}{2}, \frac{1 + 2}{3}, \frac{1 + 4}{6}\bigr) = \frac56$.

For a curve on a smooth surface, a log resolution always exists, and P8 Chapter 4 proves this with the method above. In higher dimension the same statement is Hironaka's theorem. Its proof is long and the program does not use its method, so the handbook uses it as a black box.

### The list

| Black box | Statement in short | Reference | Stated in | Used in | In the Lean code |
|---|---|---|---|---|---|
| Hironaka's theorem | in characteristic 0, every variety has a resolution, and every pair a log resolution | Hir64; Kol07 | P8 Ch. 5 | Volumes 4, 5, 7, 9 and later | the predicate `MinimalModel.HasLogResolution` |
| Grothendieck duality | for a proper morphism $f$, the derived functor $Rf_*$ has a right adjoint $f^!$; for a projective variety over $k$, $f^!k$ is a dualizing complex | Har66 | P4 Ch. 9 | Volumes 4 and 5 | not used yet |
| Hilbert schemes | the Hilbert functor of a projective scheme is represented by a scheme, which is projective for each fixed Hilbert polynomial; the Hom functor is represented by an open subscheme of the Hilbert scheme of $X \times Y$ | Gro61 | P3 Ch. 13; P8 Ch. 1 | Volume 6, Volume 13 | not used yet |
| The Hodge theorem | on a compact Hermitian manifold, every Dolbeault class, and on a compact Riemannian manifold every de Rham class, has a unique harmonic representative, and the cohomology is finite dimensional | Huy05; Wel80 | P6 Ch. 4 | P6 Ch. 4 to 8, P7 | not used yet |
| GAGA | on a complex projective variety, analytic coherent sheaves are algebraic, with the same cohomology | Ser56 | P6 Ch. 7 | P7 Ch. 8, Volume 5 | not used yet |
| The theorem of the base | $N^1(X)$ is a finite dimensional real vector space for a projective variety $X$ | SGA6; Kle66 | P7 Ch. 2 | Volume 1, Volume 7 | the field `finiteDim` of `MinimalModel.IntersectionData` |
| BDPP | a divisor is pseudo-effective if and only if it is nonnegative on every movable curve | BDPP13 | P7 Ch. 5 | Volume 1, Volume 10 | not used yet |

The theorem of the base has an elementary proof over $\mathbb{C}$ from the first Chern class (P7, Proposition P7.2.14). The black box is the statement over any algebraically closed field. BDPP is stated in BDPP13 for complex projective manifolds, and the handbook uses it in that form.

### The black boxes in Lean

In the Lean code a black box is never an axiom: tamnd/mmp-lean has no `axiom` declaration. When a Lean statement needs a black box, it takes it as a hypothesis, or it takes a structure with a field that assumes it. So each use of a black box is visible in the type of the statement.

Two black boxes have a trace in the Lean code now.

- `MinimalModel.HasLogResolution P` says that the pair `P` has a log resolution. It is a predicate, not Hironaka's theorem. No statement of the map takes it as a hypothesis yet.
- The structure `MinimalModel.IntersectionData` gives the intersection numbers of divisors with curves. Its field `finiteDim` assumes that the classes of curves span a finite dimensional space. This is the theorem of the base in the form of $N_1(X)$.

A row with "not used yet" means that no Lean statement uses the result yet. The Lean name comes when a statement of the map needs it.

### Exercises

1. (A) In the example, find the multiplicity of $E_1$ in $f^* C$ from the equation $x^2 (y_1^2 - x) = 0$. Then check the first rule of the example for $E_2$ and $E_3$.
2. (A) Check the coefficients $1, 2, 4$ of $K_Y$ with the second rule of the example. The centre of the second blow-up lies on $E_1$ only, and the centre of the third lies on $E_1$ and $E_2$.
3. (A) Blow up the origin once for the node $y^2 = x^2(x + 1)$. Show that the strict transform meets $E_1$ at two points, transversally, so that one blow-up gives a log resolution.
4. (A) Use the table to list the black boxes that Volume 5 uses.
5. (B) Let $X$ be a complex projective variety. Use Proposition P7.2.14 and the fact that $H^2(X^{\mathrm{an}}, \mathbb{Z})$ is a finitely generated group to show that $N^1(X)$ is finite dimensional. (Hint: $N^1(X)$ is spanned by the classes of line bundles.)
6. (C) Find a log resolution of $(\mathbb{A}^2, C)$ for $C \colon y^2 = x^5$, and show that $\operatorname{lct}(\mathbb{A}^2; C) = \frac{7}{10}$.
