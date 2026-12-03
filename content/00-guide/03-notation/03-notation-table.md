---
title: The notation table
nodes: []
sources: [KM98, Laz04, Nak04]
reads_with: [KM98:ch1, Laz04:ch1]
requires: []
level: guide
status: drafted
drafted_by: writer@claude-opus-5-5
reviewed_by: []
---
## The notation table

### The notation on one surface

Most of the notation of the handbook appears on the surface $X = \mathrm{Bl}_p \mathbb{P}^2$ of Sections 2.3 and 3.1. Let $H$ be the pullback of a line, $E$ the exceptional curve and $\ell$ the strict transform of a line through $p$, so that $H \sim \ell + E$.

- **Numerical classes.** The classes of $H$ and $E$ are a basis of $N^1(X)$, and the classes of $\ell$ and $E$ are a basis of $N_1(X)$. The pairing is $H \cdot \ell = 1$, $H \cdot E = 0$, $E \cdot \ell = 1$ and $E \cdot E = -1$. So $\rho(X) = 2$.
- **The cone of curves.** $\overline{NE}(X)$ is the cone spanned by $[\ell]$ and $[E]$ (Section 2.3, Exercise 3).
- **The relative case.** Over $Z = \mathbb{P}^2$ the only contracted curve is $E$. So $N_1(X/\mathbb{P}^2)$ is the line spanned by $[E]$, $\rho(X/\mathbb{P}^2) = 1$, and $\overline{NE}(X/\mathbb{P}^2) = \mathbb{R}_{\ge 0}[E]$.
- **Kodaira dimension.** $K_X = -3H + E$. No multiple $mK_X$ with $m > 0$ has a section, since $mK_X \cdot \ell = -2m < 0$ and the curves $\ell$ cover $X$. So $\kappa(X) = -\infty$.
- **Linear and numerical equivalence.** On $X$ the two agree: $\operatorname{Pic}(X) \cong \mathbb{Z}^2$, with the basis $H, E$, and the pairing above is nondegenerate. So $D \equiv D'$ implies $D \sim D'$ for Cartier divisors $D$ and $D'$. On an elliptic curve the two differ: two points $P \neq Q$ have $P \equiv Q$ and $P \not\sim Q$.
- **The Hirzebruch surface.** $X$ is the Hirzebruch surface $\mathbb{F}_1$, and $E$ is its section of self-intersection $-1$. The Lean file `MinimalModel/Fidelity/BlowUpPlane.lean` builds this surface as `MinimalModel.blowUpPlane`.

### The table

The column "Lean" gives the Lean name of the notion in tamnd/mmp-lean, when it exists. Most Lean notions are absolute, over $\operatorname{Spec} k$. The relative versions are named separately, for example `MinimalModel.IsNefOver`.

| Notation | Meaning | Lean |
|---|---|---|
| $D \equiv D'$ | numerical equivalence: $D \cdot C = D' \cdot C$ for every curve $C$ (over $Z$, for every curve that $f$ contracts) | `MinimalModel.NumEquiv` |
| $D \sim D'$, $D \sim_{\mathbb{Q}} D'$, $D \sim_{\mathbb{R}} D'$ | linear equivalence; $\mathbb{Q}$-linear equivalence, that is $mD \sim mD'$ for some integer $m > 0$; $\mathbb{R}$-linear equivalence, that is $D - D'$ is a real combination of principal divisors | `MinimalModel.QLinEquiv`, `MinimalModel.RLinEquiv` |
| $\lfloor D \rfloor$ | the round down: each coefficient of $D$ is replaced by its integer part | `MinimalModel.Divisor.roundDown` |
| $N^1(X/Z)$, $N_1(X/Z)$ | the real vector spaces of $\mathbb{R}$-Cartier divisors and of 1-cycles over $Z$, modulo numerical equivalence; they are dual by the intersection pairing | `MinimalModel.IntersectionData.N₁` (absolute) |
| $\rho(X/Z)$ | the relative Picard number, $\dim N^1(X/Z)$ | |
| $\overline{NE}(X/Z)$ | the closed cone in $N_1(X/Z)$ spanned by the classes of the curves that $f$ contracts | `MinimalModel.IntersectionData.coneOfCurves` (absolute) |
| $\kappa(D)$ | the Iitaka dimension of $D$; $\kappa(X) = \kappa(K_X)$ is the Kodaira dimension | `MinimalModel.iitakaDim`, `MinimalModel.kodairaDim` |
| $\kappa_\sigma(D)$, also $\nu(D)$ | the numerical dimension of $D$ (Nakayama, Nak04) | `MinimalModel.numericalDim` |
| $X^- \dashrightarrow X^+$ | a flip: $K_{X^-}$ (or $K + \Delta$) is negative on the flipping curves and $K_{X^+}$ is positive on the flipped curves | `MinimalModel.IsFlip` |
| $\frac1r(a_1, \dots, a_n)$ | the quotient of $\mathbb{A}^n$ by $\zeta \cdot (x_1, \dots, x_n) = (\zeta^{a_1} x_1, \dots, \zeta^{a_n} x_n)$, with $\zeta$ a primitive $r$-th root of unity | |
| $\mathbb{F}_n$ | the Hirzebruch surface $\mathbb{P}(\mathcal{O}_{\mathbb{P}^1} \oplus \mathcal{O}_{\mathbb{P}^1}(-n))$, with a section of self-intersection $-n$ | `MinimalModel.blowUpPlane` ($n = 1$) |
| $\mathrm{Bl}_p X$ | the blow-up of $X$ at the point $p$ | |
| $\operatorname{mld}(x, X, \Delta)$ | the minimal log discrepancy at $x$: the infimum of the log discrepancies of the prime divisors over $X$ with centre $x$ | `MinimalModel.mld` |
| $\operatorname{lct}(X, \Delta; D)$ | the log canonical threshold: the largest $t$ such that $(X, \Delta + tD)$ is lc | `MinimalModel.lct` |

Some Lean conventions differ in form from the text. The Lean `MinimalModel.mld` takes values in $\mathbb{R} \cup \{-\infty\}$, and it is $-\infty$ when one log discrepancy is negative, as in KM98, Corollary 2.31. The Lean `MinimalModel.iitakaDim` is $-\infty$ when no multiple $\lfloor mD \rfloor$ has a section. The Lean `MinimalModel.IsFlip` is one step of a program whose contraction is small, so it includes the conditions of a flip on both sides.

### An example: the quotient $\frac12(1,1)$

The quotient $\frac12(1,1)$ is the quotient of $\mathbb{A}^2$ by $(x, y) \mapsto (-x, -y)$. Its invariant ring is $k[x^2, xy, y^2] \cong k[u, v, w]/(uw - v^2)$ when the characteristic of $k$ is not 2. It is the quadric cone of P0 Section 6.3, the $A_1$ singularity, and Section 3.1 uses it as an example of a pair. Its minimal log discrepancy at the vertex is 1, from the one exceptional curve with $a = 0$ (Section 3.2, Exercise 3 with $d = 2$).

### Exercises

1. (A) Show that the quotient $\frac13(1,1)$ has invariant ring $k[x^3, x^2y, xy^2, y^3]$ when $k$ is algebraically closed of characteristic not 3, and that it is the cone over the twisted cubic curve.
2. (A) On $X = \mathrm{Bl}_p \mathbb{P}^2$, write $D = aH - bE$. Show that $D$ is nef if and only if $a \ge b \ge 0$. (Hint: test $D$ on the two rays $[\ell]$ and $[E]$ of $\overline{NE}(X)$.)
3. (B) Let $X$ be a smooth variety and $x \in X$ a closed point. Show that $\operatorname{mld}(x, X, 0) = \dim X$. (Hint: the blow-up of $x$ gives the value $\dim X$. For the lower bound, use the logarithmic bound of Volume 4, Lemma 4.2.11, with $\Delta_Y = 0$ and $c = \dim X$.)
4. (A) Let $C = \{y^2 = x^3\} \subset \mathbb{A}^2$. Use Exercise 4 of Section 3.2 to show that $\operatorname{lct}(\mathbb{A}^2, 0; C) = \frac56$.
5. (C) Show that $\kappa(D)$ and $\kappa_\sigma(D)$ differ for some divisor $D$ on some surface. (Hint: find a nef divisor $D$ with $D^2 = 0$ such that no multiple of $D$ moves. Look at $D = -K_X$ on the blow-up $X$ of $\mathbb{P}^2$ at nine very general points.)
