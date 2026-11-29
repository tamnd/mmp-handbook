---
title: Minimal models and Mori fibre spaces for p > 5
nodes: []
sources: [Bir16, BW17, HX15, CTX15, Mor82]
reads_with: [Bir16:main, BW17:main]
requires: [P8.2, 7.4, 8.4, 8.5, 9.1]
level: advanced
kind: theorem
status: drafted
drafted_by: writer@claude-opus-5-5
reviewed_by: []
---
## Minimal models and Mori fibre spaces for p > 5

### Statement

Let $k$ be an algebraically closed field of characteristic $p > 0$, and use the conventions of Definition 11.3.1. Flips are one of the three parts of the program. The others are the cone and contraction theorems, which give the steps, and termination, which ends the program. This section states the theorems for $p > 5$ and proves the part that holds in every characteristic.

**Theorem 11.3.11 (Birkar; cited).** Let $p > 5$ and let $(X, \Delta)$ be a $\mathbb{Q}$-factorial projective klt 3-fold pair, with $\Delta$ an $\mathbb{R}$-divisor.

1. The flip of every flipping contraction of $(X, \Delta)$ exists, and also for dlt pairs.
2. If $K_X + \Delta$ is pseudo-effective, then $(X, \Delta)$ has a log minimal model, obtained by a program with scaling of an ample divisor.

Lean: not yet in Lean.

**Theorem 11.3.12 (Birkar and Waldron; cited).** Let $p > 5$ and let $(X, \Delta)$ be a $\mathbb{Q}$-factorial projective klt 3-fold pair. If $K_X + \Delta$ is not pseudo-effective, then a program with scaling of an ample divisor ends with a Mori fibre space $X_N \to Y$, with $\dim Y \leq 2$ (BW17).

Lean: not yet in Lean.

**Theorem 11.3.13 (the cone theorem for klt 3-folds; Birkar and Waldron; cited).** Let $p > 5$ and let $(X, \Delta)$ be a projective klt 3-fold pair. There are countably many rational curves $C_i$ with $0 < -(K_X + \Delta) \cdot C_i \leq 6$ such that
$$\overline{NE}(X) = \overline{NE}(X)_{K_X + \Delta \geq 0} + \sum_i \mathbb{R}_{\geq 0} [C_i],$$
and the rays $\mathbb{R}_{\geq 0}[C_i]$ are discrete in the half-space where $K_X + \Delta$ is negative (BW17). Every $(K_X + \Delta)$-negative extremal ray has a contraction, by Corollary 11.3.22 of Section 3.

Lean: not yet in Lean.

For smooth projective varieties of any dimension and any characteristic the cone theorem holds with $\Delta = 0$ and the bound $n + 1$, by Mori's bend and break, Theorem P8.2.13 (Mor82). For singular 3-folds Mori's method needs a resolution and does not control the discrepancies, and Birkar and Waldron prove Theorem 11.3.13 with the program itself.

**Proposition 11.3.14 (termination of terminal 3-fold flips in every characteristic).** Let $X_0$ be a terminal 3-fold over $k$, of any characteristic, and $X_0 \dashrightarrow X_1 \dashrightarrow \cdots$ a sequence of flips of $K$-negative extremal flipping contractions. Then the sequence is finite.

Lean: not yet in Lean.

**Theorem 11.3.15 (the 3-fold program for $p > 5$).** Let $p > 5$ and let $(X, \Delta)$ be a $\mathbb{Q}$-factorial projective klt 3-fold pair. Then the program with scaling of an ample divisor runs from $(X, \Delta)$. Each step is a divisorial contraction or a flip, each $(X_i, \Delta_i)$ is a $\mathbb{Q}$-factorial projective klt 3-fold pair, and the program ends at a log minimal model or at a Mori fibre space.

Lean: not yet in Lean.

**Corollary 11.3.16 (smooth 3-folds for $p > 5$).** Let $p > 5$ and let $X$ be a smooth projective 3-fold. If $K_X$ is pseudo-effective, then $X$ has a minimal model with $\mathbb{Q}$-factorial terminal singularities. Otherwise $X$ is birational to a Mori fibre space with $\mathbb{Q}$-factorial terminal singularities.

Lean: not yet in Lean.

Over $\mathbb{C}$ this is Corollary 8.5.5.

### Proof in words

Birkar's proof of Theorem 11.3.11 starts from Theorem 11.3.4 and removes the condition on the coefficients. He runs programs with scaling for auxiliary pairs and uses the special termination of Proposition 11.3.3, part 3, together with ACC-type statements for lc thresholds on surfaces. These statements hold in characteristic $p$ because they reduce to the classification of surface singularities. Part 2 follows the characteristic $0$ proof of the existence of log minimal models from termination with scaling for pseudo-effective pairs, in the form of Volume 9.

For Theorem 11.3.12 the difficulty is the opposite case. If $K_X + \Delta$ is not pseudo-effective, a program with scaling has to end with a Mori fibre space, and this needs the contractions of extremal rays and the cone theorem. In characteristic $0$ the cone theorem is a consequence of the base point free theorem through the rationality theorem. Birkar and Waldron prove a base point free theorem for big divisors, extend Theorem 11.3.20 of Section 3, and derive the cone theorem and the existence of Mori fibre spaces.

Proposition 11.3.14 is the proof of Theorem 8.4.11 read in characteristic $p$. The difficulty of a terminal 3-fold counts the exceptional divisors of discrepancy less than $1$. It is finite because a resolution exists, by Theorem 11.3.2, and it drops under each flip because discrepancies do not decrease, by the negativity lemma. Neither step uses the characteristic.

Theorem 11.3.15 is the assembly of these results, as in Theorem 8.5.3. Corollary 11.3.16 is the case $\Delta = 0$, with the observation that the program preserves terminal singularities.

### Examples

**Example 11.3.17 (the blow-up of $\mathbb{P}^3$ at a point).** Let $X$ be the blow-up of $\mathbb{P}^3$ at a point, with exceptional divisor $E \cong \mathbb{P}^2$ and $H$ the pullback of a plane. The computation of Example 8.5.6 uses only intersection numbers. A line $\ell \subset E$ has $K_X \cdot \ell = -2$ and spans a $K_X$-negative extremal ray whose contraction is $X \to \mathbb{P}^3$. The strict transform of a line through the point spans the other ray, with $K_X \cdot \ell' = -4 + 2 = -2$, and its contraction is the $\mathbb{P}^1$-bundle $X \to \mathbb{P}^2$. Both are Mori's contractions for smooth 3-folds, which exist in every characteristic. So the program from $X$ has two runs, ending at $\mathbb{P}^3 \to \operatorname{Spec} k$ or at $X \to \mathbb{P}^2$, in every characteristic.

**Example 11.3.18 (toric programs).** For a $\mathbb{Q}$-factorial projective toric 3-fold with its toric boundary, every step of the program is toric: the contractions and flips are given by fans, and the program of Example 8.5.9 runs over every field. In the terminal case the program terminates by Proposition 11.3.14. In general, the termination of toric flips is a statement about fans, and its proof does not use the field. So the toric program is a test case for Theorem 11.3.15 that does not need $p > 5$.

**Example 11.3.19 (a product with a curve).** Let $Y$ be a smooth projective surface, $C$ a smooth projective curve of genus $g \geq 2$, and $X = Y \times C$, with $K_X = \mathrm{pr}_1^* K_Y + \mathrm{pr}_2^* K_C$. For a $(-1)$-curve $E \subset Y$ the divisor $E \times C$ is $K_X$-negative on the curves $E \times \{ c \}$, and the contraction of their ray is $X \to Y' \times C$, with $Y \to Y'$ the contraction of $E$. So one run of the program from $X$ is the program of Theorem 11.2.4 for $Y$, times $C$. If $\kappa(Y) \geq 0$ it ends at $Y_{\min} \times C$ with $K$ nef. If $Y$ is ruled over a curve $B$, it ends at a Mori fibre space $Y' \times C \to B \times C$ or $\mathbb{P}^2 \times C \to C$. No flips occur. This holds for every $p$, also when $Y$ is a quasi-elliptic surface of Chapter 2 or Raynaud's surface of Chapter 1.

### Proof

*Proposition 11.3.14.* Let $f \colon Y \to X_0$ be a resolution, by Theorem 11.3.2. The difficulty $d(X_i)$ of Lemma 8.4.9 is the number of exceptional divisors $E$ over $X_i$ with $a(E, X_i) < 1$, counted as in Section 8.4. By Lemma 8.4.9, every such $E$ over $X_0$ is one of the exceptional divisors of $f$, so $d(X_0) < \infty$. The proof of Lemma 8.4.9 uses only the formula for discrepancies on a resolution and the fact that terminal singularities have discrepancies greater than $0$, so it holds over $k$. Let $X_i \dashrightarrow X_{i + 1}$ be a flip. By the negativity lemma, Proposition 11.3.3, part 1, $a(E, X_i) \leq a(E, X_{i + 1})$ for every divisor $E$, with strict inequality for the divisors whose centre on $X_i$ lies in the flipping locus. So $X_{i + 1}$ is terminal. The argument of Theorem 8.4.11 then gives $d(X_{i + 1}) \leq d(X_i) - 1$. It uses only these inequalities and the existence of a divisor over a flipped curve with discrepancy $1$, obtained by blowing up the flipped curve at a general point, which is characteristic free. So there are at most $d(X_0)$ flips. $\square$

*Theorem 11.3.15.* By Theorem 11.3.13 and Corollary 11.3.22 the extremal rays of a program with scaling have contractions. By Theorem 11.3.11, part 1, the flips exist. Each divisorial contraction drops $\rho$ by one, and the classes of pairs are preserved by Proposition 11.3.3, part 1. If $K_X + \Delta$ is pseudo-effective, then Theorem 11.3.11, part 2, says that the program ends at a log minimal model. Otherwise Theorem 11.3.12 says that it ends at a Mori fibre space. $\square$

*Corollary 11.3.16.* Apply Theorem 11.3.15 with $\Delta = 0$. A smooth 3-fold is $\mathbb{Q}$-factorial and terminal. The proof of Lemma 8.5.2 uses only the negativity lemma and the formula $K_X = \varphi^* K_Y + cE$, so each step preserves $\mathbb{Q}$-factorial terminal singularities in every characteristic. If $K_X$ is pseudo-effective, the end is a minimal model. Otherwise it is a Mori fibre space. $\square$

### Exercises

1. (A) In Example 11.3.17 compute $K_X^3$ and check that $-K_X$ is ample.
2. (A) In Example 11.3.19 with $Y = \mathbb{P}^2$ blown up at one point, list the two runs of the program from $X$ and their outputs.
3. (B) Let $X$ be the blow-up of $\mathbb{P}^3$ along a line, as in Example 8.5.7. Show that the computation of the two extremal contractions holds over every field.
4. (B) Show that Theorem P8.2.13 gives, for a smooth projective 3-fold $X$ with $K_X$ not nef, a rational curve $\Gamma$ with $0 < -K_X \cdot \Gamma \leq 4$, and compare with the bound of Theorem 11.3.13.
5. (B) Let $X_0$ be a terminal 3-fold with $d(X_0) = 2$. What is the largest number of flips in a sequence starting at $X_0$, by Proposition 11.3.14?
6. (C) Show that a Mori fibre space $X \to Y$ of a $\mathbb{Q}$-factorial terminal 3-fold onto a curve has a generic fibre that is a regular del Pezzo surface over the function field $k(Y)$, which is not perfect. Explain why the theory of Chapter 2 for excellent surfaces, not the theory of Volume 2, applies to it.

### Lean

None of the statements of this section is in Lean.

### Notes and history

Birkar proved the existence of flips for klt and dlt 3-folds in characteristic $p > 5$ with arbitrary coefficients and the existence of log minimal models (Bir16). Birkar and Waldron proved the existence of Mori fibre spaces, the cone theorem and a base point free theorem for big divisors (BW17). Hacon and Xu had proved the existence of minimal models for terminal 3-folds (HX15). Mori proved the cone theorem for smooth projective varieties in every characteristic with bend and break (Mor82). Shokurov's difficulty argument for terminal flips is in Volume 8, and it does not use the characteristic.
