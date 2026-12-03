---
title: Varieties and the base
nodes: []
sources: [KM98, Har77, Kol13]
reads_with: [KM98:ch0]
requires: []
level: guide
status: drafted
drafted_by: writer@claude-opus-5-5
reviewed_by: []
---
## Varieties and the base

### An example: one surface over three bases

The program always runs over a base. One surface shows why. Let $\pi \colon X = \mathrm{Bl}_p \mathbb{P}^2 \to \mathbb{P}^2$ be the blow-up of a point, with exceptional curve $E$, and let $\ell$ be the strict transform of a line through $p$. Section 2.3 computes $K_X \cdot E = -1$ and $K_X \cdot \ell = -2$. The surface $X$ has three natural projective morphisms $f \colon X \to Z$.

- Over $Z = \operatorname{Spec} k$, every curve of $X$ counts. The curves $E$ and $\ell$ have $K_X \cdot E < 0$ and $K_X \cdot \ell < 0$, so $K_X$ is not nef.
- Over $Z = \mathbb{P}^2$, with $f = \pi$, the only curve that $f$ contracts is $E$. So $K_X$ is not nef over $\mathbb{P}^2$, and $-K_X$ is positive on every contracted curve.
- Over $Z = \mathbb{P}^1$, with $f$ the ruling by the lines through $p$, the contracted curves are the fibres. Each fibre is the strict transform of a line through $p$, so it is a curve $\ell$, and $K_X \cdot \ell = -2 < 0$.

So the same divisor $K_X$ has different positivity over different bases. In the program over $Z$, a step only contracts curves that $f$ contracts. Over $\mathbb{P}^1$ the surface $X$ is already a Mori fibre space, and the program over $\mathbb{P}^1$ stops at once. Over $\operatorname{Spec} k$ the program can also contract $E$.

### The conventions

- **The field.** P0 works over an algebraically closed field $k$, and says so at the start of each chapter. From P3 on, $k$ is a field, and the text says when it must be algebraically closed or of characteristic 0. The program volumes work over an algebraically closed field of characteristic 0, with two exceptions: Volume 11 treats characteristic $p$, and Volume 15 Chapter 6 treats foliations in characteristic $p$. Volume 16 also works with complex analytic spaces. The Lean statements follow the same rule. The statements of families A to G assume `[IsAlgClosed k] [CharZero k]`, and the statement of family H assumes a perfect field of characteristic $p$.
- **Varieties.** In P0 a variety is a classical object: an irreducible closed subset of $\mathbb{A}^n$ or $\mathbb{P}^n$, or an open subset of one, with its regular functions. From P3 on, a *variety* over $k$ is an integral separated scheme of finite type over $k$. A *curve* is a variety of dimension 1 and a *surface* is a variety of dimension 2. The program needs normal varieties, and the Lean structure `MinimalModel.NormalVariety` is an integral, separated, quasi-compact scheme of finite type over $k$ whose local rings are integrally closed.
- **The base.** Every statement of the program is relative. A projective morphism $f \colon X \to Z$ is fixed, and positivity is measured on the curves that $f$ contracts. The absolute case is $Z = \operatorname{Spec} k$. From P3 on, a statement is written over a base $Z$ when the program needs the relative version. In Lean, `MinimalModel.IsNefOver` is nefness over a morphism $f$: the divisor is nonnegative on each curve that $f$ contracts.
- **Divisors.** A divisor is a Weil divisor, a finite formal sum of prime divisors. A $\mathbb{Q}$-divisor or an $\mathbb{R}$-divisor has rational or real coefficients. In Lean, `MinimalModel.Divisor R X` is a finitely supported function from the prime divisors of $X$ to $R$, with $R = \mathbb{Z}$, $\mathbb{Q}$ or $\mathbb{R}$.
- **The canonical divisor.** $K_X$ is a canonical divisor of a normal variety $X$, the divisor of a nonzero rational top form $\omega$. It is defined up to linear equivalence, because two such forms differ by a rational function. The Lean structure `MinimalModel.CanonicalDivisor` keeps the divisor and the form $\omega$ together, and the discrepancies of Section 3.2 use the form.
- **Pairs.** A *pair* $(X, \Delta)$ is a normal variety $X$ and an effective $\mathbb{R}$-divisor $\Delta$ such that $K_X + \Delta$ is $\mathbb{R}$-Cartier. This is the convention of KM98 for log pairs (KM98, Chapter 2). The Lean structure `MinimalModel.Pair` has the same four parts: $K$, $\Delta$, $\Delta \ge 0$, and $K + \Delta$ $\mathbb{R}$-Cartier. Volume 4, Definition 4.1.3 also allows a *sub-pair*, where $\Delta$ need not be effective.

### Examples of pairs

The condition that $K_X + \Delta$ is $\mathbb{R}$-Cartier is the only hard part of the definition. Three examples show when it holds.

- Let $X$ be smooth. Then every Weil divisor is Cartier, so $(X, \Delta)$ is a pair for every effective $\mathbb{R}$-divisor $\Delta$.
- Let $X = \{xy = z^2\} \subset \mathbb{A}^3$ be the quadric cone, and let $L = \{x = z = 0\}$, a line through the vertex. On $X$ the function $x$ vanishes on $L$ to order 2 and nowhere else, so $2L = \operatorname{div}(x)$ is Cartier. The divisor $L$ itself is not Cartier at the vertex (Exercise 2). Volume 4, Example 4.1.8 shows that $K_X = 0$. So $(X, cL)$ is a pair for every $c \ge 0$.
- Let $V = \mathbb{P}^1 \times \mathbb{P}^1$ and $L = \mathcal{O}(1, 2)$, and let $X = C(V, L)$ be the cone. Then $K_V = \mathcal{O}(-2, -2)$ is not $\mathbb{Q}$-linearly equivalent to a rational multiple of $L$. By Volume 4, Theorem 4.2.19, part 1, the divisor $K_X$ is not $\mathbb{Q}$-Cartier, so $(X, 0)$ is not a pair. Exercise 4 finds a boundary $\Delta$ such that $(X, \Delta)$ is a pair.

### Exercises

1. (A) Let $X = \mathrm{Bl}_p \mathbb{P}^2$ and let $f \colon X \to \mathbb{P}^1$ be the ruling. Show that $E$ is not contracted by $f$, and that $K_X$ is not nef over $\mathbb{P}^1$.
2. (A) On the quadric cone $X = \{xy = z^2\}$, let $L = \{x = z = 0\}$. Show that $L$ is not Cartier at the vertex. (Hint: a local equation of $L$ at the vertex would generate the ideal $(x, z)$ of $L$ in the local ring, and this ideal needs two generators, since $x$ and $z$ are linearly independent in $\mathfrak{m}/\mathfrak{m}^2$.)
3. (B) On the quadric cone $X = \{xy = z^2\}$, let $L' = \{y = z = 0\}$ be a second line. Show that $L + L' = \operatorname{div}(z)$. Then use the computation $\operatorname{Cl}(X) \cong \mathbb{Z}/2$ (Har77, Example II.6.5.2) to show that $2D$ is Cartier for every Weil divisor $D$ on $X$. Conclude that $(X, \Delta)$ is a pair for every effective $\mathbb{R}$-divisor $\Delta$ on $X$.
4. (C) Let $X = C(V, L)$ be the cone of the third example, with $V = \mathbb{P}^1 \times \mathbb{P}^1$ and $L = \mathcal{O}(1, 2)$. Let $B \subset V$ be a curve of class $(1, 0)$ and $\Delta = C(B)$ the cone over $B$. Show that $(X, \Delta)$ is a pair, although $(X, 0)$ is not. (Hint: use two facts on cones from Kol13, Chapter 3. The cone $C(D)$ over a divisor $D$ of $V$ is $\mathbb{Q}$-Cartier when $D$ is $\mathbb{Q}$-linearly equivalent to a rational multiple of $L$. The divisor $K_X + C(B)$ is the cone over $K_V + B$.)
