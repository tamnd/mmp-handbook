---
title: Plane curves and their singular points
nodes: []
sources: [Ful69, Rei88, Har77]
reads_with: [Ful69:ch3, Rei88:ch1, Har77:I.5]
requires: [P0.3, P0.4, P0.6]
level: prereq
kind: theorem
status: drafted
drafted_by: writer@claude-opus-5-5
reviewed_by: []
---
## Plane curves and their singular points

This section finds the singular points of a plane curve. It first does this by hand for one quartic curve, in the affine plane and at infinity. Then it gives the definitions, the Jacobian criterion and the proof that an irreducible curve has finitely many singular points.

### A worked example

Let $\operatorname{char} k \neq 2$, and let $C$ be the *lemniscate*
$$f = (x^2 + y^2)^2 - (x^2 - y^2).$$
Over $\mathbb{R}$ its real points form a figure eight through the origin. We find all singular points of $C$ in $\mathbb{P}^2$.

**In the affine plane.** The partial derivatives are
$$f_x = 2x\bigl(2(x^2 + y^2) - 1\bigr), \qquad f_y = 2y\bigl(2(x^2 + y^2) + 1\bigr).$$
A common zero has $x = 0$ or $2(x^2 + y^2) = 1$, and $y = 0$ or $2(x^2 + y^2) = -1$. The two conditions on $x^2 + y^2$ cannot both hold, so there are three cases. If $x = y = 0$, we get the origin, which lies on $C$. If $x = 0$ and $y^2 = -\frac12$, then $f = y^4 + y^2 = \frac14 - \frac12 \neq 0$. If $y = 0$ and $x^2 = \frac12$, then $f = x^4 - x^2 = -\frac14 \neq 0$. So the origin is the only singular point in $\mathbb{A}^2$. The lowest form of $f$ at the origin is $f_2 = -(x^2 - y^2) = -(x - y)(x + y)$. So the origin is a double point with the two tangent lines $y = x$ and $y = -x$: it is a node.

**At infinity.** The projective curve is $F = (X^2 + Y^2)^2 - (X^2 - Y^2) Z^2$. On the line $Z = 0$ it gives $(X^2 + Y^2)^2 = 0$, so $C$ meets the line at infinity only at the two points $[1 : i : 0]$ and $[1 : -i : 0]$, with $i^2 = -1$. Take the chart $X = 1$, where the curve is $(1 + y^2)^2 - (1 - y^2) z^2$, and move the point $[1 : i : 0]$ to the origin with $y = i + v$. Then $1 + y^2 = 2iv + v^2$ and $1 - y^2 = 2 - 2iv - v^2$, and the equation becomes
$$-4v^2 - 2z^2 + 4iv^3 + v^4 + 2ivz^2 + v^2 z^2.$$
The lowest form is $-2(2v^2 + z^2)$, a product of two distinct linear forms since $\operatorname{char} k \neq 2$. So $[1 : i : 0]$ is also a node, and so is $[1 : -i : 0]$ by the same computation with $-i$.

So the lemniscate has exactly three singular points, all nodes, and two of them are at infinity. An affine computation alone misses them. The lemniscate is irreducible. A repeated factor of $F$ would make every point of a curve singular, so if $F = GH$ with $G$ and $H$ of positive degree, then $G$ and $H$ have no common component. Each common point of $G$ and $H$ is a singular point of $F$, so it is one of the three nodes. At a node $F$ has two distinct tangent lines, so $G$ and $H$ are smooth there with different tangent lines, and they meet there with multiplicity 1. Bézout's theorem (Section 7.2) then says that $\deg G \cdot \deg H \le 3$, so one factor is a line through all three nodes. But the line through $[1 : i : 0]$ and $[1 : -i : 0]$ is $Z = 0$, which does not pass through the origin. Exercise 4 of Section 7.2 shows that an irreducible quartic has at most three singular points, so the lemniscate has as many as possible. Exercise 8 of Section 7.3 shows that such a quartic is rational, and Exercise 7 there gives a parametrization of the lemniscate.

### Statement

**Definition P0.7.1.** An *affine plane curve* is a nonconstant polynomial $f \in k[x, y]$, up to multiplication by a nonzero constant. Its *degree* is the degree of $f$, and its set of points is $V(f) \subset \mathbb{A}^2$. A *projective plane curve* of degree $d \ge 1$ is a nonzero homogeneous polynomial $F \in k[X, Y, Z]$ of degree $d$, up to a nonzero constant, with the set of points $V(F) \subset \mathbb{P}^2$. The curve is *irreducible* when the polynomial is irreducible. If $f = \prod f_i^{e_i}$ with distinct irreducible factors $f_i$, the curves $f_i$ are the *components* of $f$ and $e_i$ is the multiplicity of $f_i$.

Lean: not in Lean; Mathlib has `MvPolynomial.zeroLocus` for the set $V(f)$.

**Example P0.7.2.** The line $y = ax + b$ is the curve $y - ax - b$ of degree 1. The conic $XZ - Y^2$ is an irreducible projective curve of degree 2. The curve $f = (y - x^2)^2$ has the same points as the parabola $y = x^2$, but it is a different curve: its only component is the parabola, with multiplicity 2.

**Definition P0.7.3.** Let $P = (0, 0)$ and write $f = f_m + f_{m+1} + \dots + f_d$ with $f_j$ homogeneous of degree $j$ and $f_m \neq 0$. The integer $m = m_P(f)$ is the *multiplicity* of $f$ at $P$. The form $f_m$ is the *tangent cone* of $f$ at $P$. For another point $P$, move $P$ to the origin by a translation. The point $P$ is *smooth* on $f$ if $m_P(f) = 1$ and *singular* if $m_P(f) \ge 2$. A point with $m_P(f) = 2$ is a *double point*.

Lean: not in Lean.

Over the algebraically closed field $k$, a homogeneous form in two variables is a product of linear forms. So $f_m = \prod L_i^{r_i}$ with distinct lines $L_i$ through $P$, and $\sum r_i = m$. The lines $L_i$ are the *tangent lines* of $f$ at $P$.

**Definition P0.7.4.** A double point $P$ of $f$ is a *node* if $f_2$ has two distinct tangent lines, and a *cusp* if $f_2 = L^2$ for one line $L$.

Lean: not in Lean.

Many authors call a double point with $f_2 = L^2$ an *ordinary cusp* only when $L$ does not divide $f_3$, as for $y^2 - x^3$. The tacnode $y^2 - x^4 - x^5$ of Section 6.4 is a cusp in the sense of this definition, but not an ordinary cusp.

**Example P0.7.5.** The nodal cubic $f = y^2 - x^2 - x^3$ has $f_2 = y^2 - x^2 = (y - x)(y + x)$ at the origin. If $\operatorname{char} k \neq 2$, the two tangent lines $y = x$ and $y = -x$ are distinct, and the origin is a node. The cuspidal cubic $f = y^2 - x^3$ has $f_2 = y^2$, so the origin is a cusp with the tangent line $y = 0$.

**Proposition P0.7.6 (Jacobian criterion for plane curves).** Let $P \in V(f)$. Then $P$ is singular on $f$ if and only if $\frac{\partial f}{\partial x}(P) = \frac{\partial f}{\partial y}(P) = 0$.

Lean: not in Lean; Mathlib has the partial derivative `MvPolynomial.pderiv`.

*Proof.* Move $P$ to the origin by a translation. A translation does not change the vanishing of the partial derivatives at $P$, by the chain rule. Write $f = f_1 + f_2 + \dots$ with $f_0 = f(P) = 0$. The linear part is $f_1 = \frac{\partial f}{\partial x}(0, 0)\, x + \frac{\partial f}{\partial y}(0, 0)\, y$, because every term of degree at least 2 has partial derivatives that vanish at the origin. So $m_P(f) \ge 2$ if and only if $f_1 = 0$, that is, if and only if both partial derivatives vanish at $P$. $\square$

**Lemma P0.7.7.** Let $f, g \in k[x, y]$ have no common factor. Then $V(f) \cap V(g)$ is finite.

Lean: not in Lean.

*Proof.* The ring $k(x)[y]$ is a principal ideal domain. By Gauss's lemma, $f$ and $g$ have no common factor in $k(x)[y]$, so $af + bg = 1$ for some $a, b \in k(x)[y]$. Multiply by a common denominator $d(x) \neq 0$ of $a$ and $b$. This gives $a' f + b' g = d(x)$ with $a', b' \in k[x, y]$. A common zero $(x_0, y_0)$ of $f$ and $g$ has $d(x_0) = 0$, so $x_0$ is one of the finitely many roots of $d$. The same argument with $x$ and $y$ exchanged gives finitely many values of $y_0$. $\square$

**Theorem P0.7.8 (finiteness of singular points).** Let $f \in k[x, y]$ be irreducible. Then $f$ has only finitely many singular points.

Lean: not in Lean.

*Proof.* Suppose first that $\frac{\partial f}{\partial x} \neq 0$. Its degree in $x$ is smaller than the degree of $f$ in $x$, so $f$ does not divide it. As $f$ is irreducible, $f$ and $\frac{\partial f}{\partial x}$ have no common factor. By the Lemma, $V(f, \frac{\partial f}{\partial x})$ is finite, and by the Proposition it contains every singular point. The case $\frac{\partial f}{\partial y} \neq 0$ is the same. Suppose now that both partial derivatives are 0. Then $f$ is a polynomial in $x^p$ and $y^p$, where $p = \operatorname{char} k > 0$. Each coefficient of $f$ has a $p$-th root in $k$, so $f = g^p$ for some $g \in k[x, y]$. This contradicts the irreducibility of $f$. $\square$

### Proof in words

A point is singular when the linear part of the Taylor expansion vanishes, and the linear part is the gradient. So the singular points are the common zeros of $f$ and its two partial derivatives. A partial derivative has smaller degree, so it cannot share a factor with an irreducible $f$, and two curves with no common factor meet in finitely many points. The only difficulty is characteristic $p$, where both partial derivatives can be 0; then $f$ is a $p$-th power and is not irreducible.

### Examples

The folium of Descartes $f = x^3 + y^3 - xy$, with $\operatorname{char} k = 0$. The partial derivatives are $f_x = 3x^2 - y$ and $f_y = 3y^2 - x$. A common zero has $y = 3x^2$ and $x = 3y^2 = 27x^4$, so $x = 0$ or $x^3 = \frac{1}{27}$. If $x = 0$, then $y = 0$, and $(0, 0)$ lies on the curve. If $x = \frac{\omega}{3}$ with $\omega^3 = 1$, then $y = \frac{\omega^2}{3}$ and $f(x, y) = \frac{1}{27} + \frac{1}{27} - \frac{\omega^3}{9} = -\frac{1}{27} \neq 0$, so the point is not on the curve. The only singular point in $\mathbb{A}^2$ is the origin. There $f_2 = -xy$, with the two tangent lines $x = 0$ and $y = 0$, so the origin is a node.

A curve that is not reduced. Let $f = (y - x^2)^2$. Then $\frac{\partial f}{\partial x} = -4x(y - x^2)$ and $\frac{\partial f}{\partial y} = 2(y - x^2)$. Both vanish on all of $V(f)$, so every point of the parabola is a singular point of $f$. The Theorem fails because $f$ is not irreducible. This is why a plane curve is a polynomial and not only a set of points.

### Exercises

1. (A) Show that every point of a line is smooth.
2. (A) Find the multiplicity and the tangent cone at the origin of $y^2 = x^5$, of $y^3 = x^4$ and of $x^4 + y^4 = x^2 y$.
3. (A) Let $\operatorname{char} k \neq 3$. Show that the folium $X^3 + Y^3 - XYZ$ meets the line $Z = 0$ in three points, and that it is smooth at each of them.
4. (B) Let $F$ be homogeneous of degree $d$ and let $\operatorname{char} k$ not divide $d$. Prove Euler's formula $X F_X + Y F_Y + Z F_Z = d F$, and deduce that a point of $\mathbb{P}^2$ where $F_X$, $F_Y$ and $F_Z$ vanish lies on $V(F)$.
5. (B) Show that a curve of degree $d$ with a point of multiplicity $d$ is a union of $d$ lines through that point, counted with multiplicity.
6. (B) Let $\operatorname{char} k = 2$. Show that every point of the conic $y = x^2$ is smooth, and that the tangent lines at all its points meet in one point of $\mathbb{P}^2$.
7. (A) Let $n \ge 1$. Show that the Fermat curve $X^n + Y^n + Z^n$ is smooth when $\operatorname{char} k$ does not divide $n$. Let $\operatorname{char} k = p$ and $n = pm$. Show that $X^n + Y^n + Z^n = (X^m + Y^m + Z^m)^p$, and that every point of this curve is singular.
8. (B) Let $\operatorname{char} k \neq 2$. Show that the quartic $X^2 Y^2 + Y^2 Z^2 + Z^2 X^2$ has exactly three singular points, the points $[1 : 0 : 0]$, $[0 : 1 : 0]$ and $[0 : 0 : 1]$, and that each of them is a node.

### Lean

Mathlib has polynomials in several variables, their zero sets (`MvPolynomial.zeroLocus`) and partial derivatives (`MvPolynomial.pderiv`). It has no notion of the multiplicity of a plane curve at a point.

mmp-lean has the projective plane as a normal variety, `MinimalModel.projectivePlane`, built as $\operatorname{Proj} k[X_0, X_1, X_2]$. A curve of $\mathbb{P}^2$ in mmp-lean is a prime divisor, and `MinimalModel.primeDegree` is its degree: the total degree of a generator of its prime ideal on the chart $X_0 \neq 0$, and 1 for the line $X_0 = 0$. So an irreducible plane curve of Definition P0.7.1 with its degree is a prime divisor of `MinimalModel.projectivePlane` with its `primeDegree`. mmp-lean has no multiplicity at a point and no singular points of a plane curve. The handbook does not need them as nodes of the map.

### Notes and history

The tangent cone and the multiplicity are classical. Fulton treats a curve as a polynomial up to a constant, as here, so that a curve can have multiple components (Fulton, Ch. 3). The Jacobian criterion in all dimensions is Theorem I.5.1 of Hartshorne, and Chapter 6 of this volume proves it. The statements of this section are theorems in the literature. In characteristic $p$ a curve can have strange behaviour, as in Exercises 6 and 7: all tangent lines of a smooth conic in characteristic 2 pass through one point, and a Fermat curve can be singular at every point. The lemniscate is named after Jacob Bernoulli, who studied it in 1694.
