---
title: The discrepancy box
nodes: []
sources: [KM98, Kol13]
reads_with: [KM98:2.3]
requires: []
level: guide
status: drafted
drafted_by: writer@claude-opus-5-5
reviewed_by: []
---
## The discrepancy box

Two conventions are in use for discrepancies: the discrepancy $a$ and the log discrepancy $A = a + 1$. Students mix them, and the signs change from book to book. This section computes three examples first, and then gives the box that the handbook prints on the first page of Volumes 4 to 17.

### Three examples

**The blow-up of a smooth point.** Let $X$ be a smooth surface, $\Delta = 0$, and $f \colon Y \to X$ the blow-up of a point $x$, with exceptional curve $E$. In local coordinates $u, v$ at $x$, the chart $u = s$, $v = st$ of the blow-up gives

$$du \wedge dv = ds \wedge (t \, ds + s \, dt) = s \, ds \wedge dt.$$

The form $du \wedge dv$ vanishes to order 1 along $E = \{s = 0\}$. So $K_Y = f^* K_X + E$, the discrepancy is $a(E, X, 0) = 1$, and the log discrepancy is $A(E, X, 0) = 2$. In dimension $n$ the same computation gives $s^{n-1}$, so $a = n - 1$ and $A = n$.

**A line in the plane.** Let $X = \mathbb{A}^2$ and $\Delta = L$, a line through the origin. Blow up the origin. Then $f^* L = L' + E$, with $L'$ the strict transform. With $K_Y = f^* K_X + E$ this gives

$$K_Y + L' = f^*(K_X + L).$$

So the coefficient of $E$ in $\Delta_Y$ is 0, and $a(E, X, L) = 0$. The divisor $L$ itself has $a(L, X, L) = -1$, minus its coefficient. So $(\mathbb{A}^2, L)$ is not klt. It is lc by Volume 4, Theorem 4.2.14, because the pair is already snc and the identity of $\mathbb{A}^2$ is a log resolution.

**The cone over the twisted cubic.** Let $X$ be the cone over the twisted cubic, that is the quotient $\frac13(1,1)$ of Section 3.3. Blow up the vertex. The result $Y$ is smooth, and the exceptional curve $E$ is a smooth rational curve with $E^2 = -3$. Adjunction on $Y$ gives $K_Y \cdot E = -2 - E^2 = 1$. Write $K_Y = f^* K_X + aE$. The divisor $f^* K_X$ has degree 0 on $E$, so $1 = K_Y \cdot E = a E^2 = -3a$, and $a = -\frac13$. So $X$ is klt and not canonical (Volume 4, Example 4.2.8). For the cone over the rational normal curve of degree $d$ the same computation gives $a = -1 + \frac{2}{d}$ (Exercise 3).

### The box

> For a proper birational morphism $f \colon Y \to X$ from a normal variety and a pair $(X, \Delta)$, write $K_Y + \Delta_Y = f^*(K_X + \Delta)$ with $f_*\Delta_Y = \Delta$. For a prime divisor $E$ on $Y$, the *discrepancy* is $a(E, X, \Delta) = -\operatorname{mult}_E \Delta_Y$, and the *log discrepancy* is $A(E, X, \Delta) = a(E, X, \Delta) + 1$. The pair is terminal or canonical if $a > 0$ or $a \ge 0$ for every exceptional $E$ over $X$. It is klt or lc if $a > -1$ or $a \ge -1$ for every prime divisor $E$ over $X$, exceptional or not. For a divisor $E$ on $X$ itself, $a(E, X, \Delta)$ is minus the coefficient of $E$ in $\Delta$, so klt asks for coefficients less than 1 and lc for coefficients at most 1. The Lean code states the same conditions with the log discrepancy, over all divisorial valuations.

The box is Volume 4, Definitions 4.1.4 and 4.2.1, and it follows KM98, Definition 2.34. In the language of log discrepancies the four classes read: terminal $A > 1$, canonical $A \ge 1$ on the exceptional divisors, and klt $A > 0$, lc $A \ge 0$ on all divisors over $X$. A table to keep in mind:

| Class | Discrepancy $a$ | Log discrepancy $A$ | Which divisors |
|---|---|---|---|
| terminal | $a > 0$ | $A > 1$ | exceptional |
| canonical | $a \ge 0$ | $A \ge 1$ | exceptional |
| klt | $a > -1$ | $A > 0$ | all |
| lc | $a \ge -1$ | $A \ge 0$ | all |

The three examples fit the table. A smooth variety of dimension $n \ge 2$ is terminal: $\operatorname{discrep}(X, 0) = 1$ by Volume 4, Theorem 4.2.12 with $\Delta_Y = 0$. The blow-up of a point gives $a = n - 1$, and the blow-up of a smooth centre of codimension 2 gives the minimum $a = 1$ (Volume 4, Lemma 4.1.20). The pair $(\mathbb{A}^2, L)$ has $A(L) = 0$, so it is lc and not klt. The cone over the twisted cubic has $A(E) = \frac23$, so it is klt and not canonical.

### The box in Lean

In Lean the log discrepancy is the predicate `MinimalModel.LogDiscrepancyIs P v A`: the valuation $v$ of the function field has the log discrepancy $A$ for the pair $P$. The valuation $v$ ranges over the divisorial valuations (`MinimalModel.IsDivisorial`). By a theorem of Zariski these are the valuations of the prime divisors on the birational models of $X$ (KM98, Lemma 2.45). So the Lean code needs no fixed model $Y$.

- `MinimalModel.IsKlt` asks that every coefficient of $\Delta$ is less than 1 and that every log discrepancy over a divisorial valuation is positive.
- `MinimalModel.IsLc` asks that every coefficient is at most 1 and that every log discrepancy is at least 0.
- `MinimalModel.IsTerminal` and `MinimalModel.IsCanonical` ask that $A > 1$ and $A \ge 1$ for every exceptional valuation (`MinimalModel.IsExceptional`: its centre on $X$ is not a prime divisor).

The valuation of a prime divisor $D$ of $X$ has $A(D, X, \Delta) = 1 - \operatorname{mult}_D \Delta$. So the test over all divisorial valuations already contains the condition on the coefficients, and the Lean definitions also write it out as a separate condition. A reader who compares the Lean code with KM98 must check two things: the sign convention ($A$ in Lean, $a$ in KM98), and the set of divisors (all of them for klt and lc, the exceptional ones for terminal and canonical).

### Exercises

1. (A) Let $X = \mathbb{A}^n$, $H$ a hyperplane through the origin, $c \ge 0$, and $E$ the exceptional divisor of the blow-up of the origin. Show that $a(E, X, cH) = n - 1 - c$ and $A(E, X, cH) = n - c$.
2. (A) Let $L_1$ and $L_2$ be two lines through the origin of $\mathbb{A}^2$. Show that $a(E, \mathbb{A}^2, L_1 + L_2) = -1$ for the blow-up $E$ of the origin. Is $(\mathbb{A}^2, L_1 + L_2)$ klt? Is it lc?
3. (B) Let $X$ be the cone over the rational normal curve of degree $d \ge 2$. Its blow-up at the vertex is smooth, with an exceptional curve $E \cong \mathbb{P}^1$ and $E^2 = -d$. Show that $a(E, X, 0) = -1 + \frac{2}{d}$. For which $d$ is $X$ terminal, canonical, klt or lc? Compare with Volume 4, Example 4.2.24, which computes the same number from the cone construction.
4. (C) Let $C = \{y^2 = x^3\} \subset \mathbb{A}^2$ be the cuspidal cubic. Show that $(\mathbb{A}^2, tC)$ is lc if and only if $t \le \frac56$. (Hint: three blow-ups give a log resolution. The third exceptional divisor $E_3$ has $a(E_3, \mathbb{A}^2, 0) = 4$ and $\operatorname{mult}_{E_3} f^* C = 6$.)
