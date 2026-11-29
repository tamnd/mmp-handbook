---
title: Foliated adjunction
nodes: []
sources: [Spi20, CS21, CS26, Bru15]
reads_with: [Bru15:2]
requires: [P5.5, 4.5]
level: research
kind: theorem
status: drafted
drafted_by: writer@claude-opus-5-5
reviewed_by: []
---
## Foliated adjunction

### Statement

The adjunction formula $(K_X + C)|_C = K_C$ of Theorem P5.5.14 compares the canonical divisor of a surface with that of a curve on it. Its foliated version compares $K_{\mathcal{F}}$ with the canonical divisor of the foliation that $\mathcal{F}$ induces on the curve, and the weight $\epsilon(C)$ of the previous section decides whether $C$ is added.

Let $\mathcal{F}$ be a foliation on a smooth surface $X$ and $C \subset X$ a smooth irreducible curve.

**Definition 15.3.10 (the restricted foliation and the different).** If $C$ is invariant, the *restricted foliation* is $\mathcal{F}_C = T_C$, and the *different* is the effective divisor $\operatorname{Diff}_C(\mathcal{F}) = \sum_{p \in C} Z(\mathcal{F}, C, p)\, p$. If $C$ is not invariant, the restricted foliation is the foliation $\mathcal{F}_C = 0$ by points, with $K_{\mathcal{F}_C} = 0$, and the different is $\operatorname{Diff}_C(\mathcal{F}) = \sum_{p \in C} \operatorname{tang}(\mathcal{F}, C, p)\, p$.

**Theorem 15.3.11 (foliated adjunction on a surface).** In this setting,
$$(K_{\mathcal{F}} + \epsilon(C) C)|_C \sim K_{\mathcal{F}_C} + \operatorname{Diff}_C(\mathcal{F})$$
as divisors on $C$, and $\operatorname{Diff}_C(\mathcal{F})$ is effective. So, if $C$ is invariant, $K_{\mathcal{F}}|_C \sim K_C + \operatorname{Diff}_C(\mathcal{F})$, and if $C$ is not invariant, $(K_{\mathcal{F}} + C)|_C \sim \operatorname{Diff}_C(\mathcal{F})$.

Lean: not yet in Lean.

When $C$ is projective, the degrees of the two sides are the formulas $K_{\mathcal{F}} \cdot C = Z(\mathcal{F}, C) - \chi(C)$ of Proposition 15.1.12 and $\operatorname{tang}(\mathcal{F}, C) = (K_{\mathcal{F}} + C) \cdot C$ of Proposition 15.1.6.

**Corollary 15.3.12 (curves with $K_{\mathcal{F}} \cdot C < 0$).** Let $X$ be projective and let $C$ be a smooth irreducible projective curve with $K_{\mathcal{F}} \cdot C < 0$.

1. If $C$ is not invariant, then $C^2 \geq -K_{\mathcal{F}} \cdot C > 0$.
2. If $C$ is invariant, then $C \cong \mathbb{P}^1$ and $Z(\mathcal{F}, C) \leq 1$. Either $Z(\mathcal{F}, C) = 0$, $K_{\mathcal{F}} \cdot C = -2$ and $C^2 = 0$, or $Z(\mathcal{F}, C) = 1$ and $K_{\mathcal{F}} \cdot C = -1$.

In particular, a smooth curve with $K_{\mathcal{F}} \cdot C < 0$ and $C^2 \leq 0$ is an invariant rational curve.

Lean: not yet in Lean.

**Theorem 15.3.13 (foliated adjunction in higher dimension).** Let $X$ be a normal variety, $\mathcal{F}$ a foliation of rank $r$ on $X$, $S$ a prime divisor with normalization $n \colon S^n \to S$, and $\Delta \geq 0$ an $\mathbb{R}$-divisor with no component equal to $S$, such that $K_{\mathcal{F}} + \epsilon(S) S + \Delta$ is $\mathbb{R}$-Cartier. Then there are a foliation $\mathcal{F}_{S}$ on $S^n$, of rank $r$ if $S$ is invariant and of rank $r - 1$ if not, and an effective $\mathbb{R}$-divisor $\operatorname{Diff}_S(\mathcal{F}, \Delta)$ on $S^n$, such that
$$n^*(K_{\mathcal{F}} + \epsilon(S) S + \Delta) \sim_{\mathbb{R}} K_{\mathcal{F}_S} + \operatorname{Diff}_S(\mathcal{F}, \Delta).$$

Lean: not yet in Lean.

This theorem is cited: Spicer (Spi20) and Cascini and Spicer (CS21) prove it for foliations of co-rank $1$, and the survey CS26 states it in general. In the cited works the different is computed on a resolution, as in Definition 4.5.5, and it is compared with the singularities of the pair near $S$.

### Proof in words

A local generator of $T_{\mathcal{F}}$ restricts to $C$. If $C$ is invariant, the restriction is a vector field on $C$, that is a section of $T_C \otimes \mathcal{O}(K_{\mathcal{F}})|_C$, and its zeros are the different. If $C$ is not invariant, its image in the normal bundle $\mathcal{O}_C(C)$ is a section of $\mathcal{O}_C(C) \otimes \mathcal{O}(K_{\mathcal{F}})|_C$, and its zeros are the tangency points. The corollary compares the degrees with the genus.

### Examples

**Example 15.3.14 (lines in the plane).** Let $\mathcal{F}$ be a foliation of degree $d$ on $\mathbb{P}^2$, so $K_{\mathcal{F}} = (d - 1) H$, and $L$ a line. If $L$ is invariant, Theorem 15.3.11 gives $\deg \operatorname{Diff}_L(\mathcal{F}) = (d - 1) + 2 = d + 1$: there are $d + 1$ singular points on $L$, counted with multiplicity. If $L$ is not invariant, $\deg \operatorname{Diff}_L(\mathcal{F}) = (d - 1) + 1 = d$: the line is tangent to $\mathcal{F}$ at $d$ points, counted with multiplicity. For the radial foliation, $d = 0$: the lines through the centre are invariant with one singular point, and the other lines are transverse to $\mathcal{F}$.

**Example 15.3.15 (a multisection of a fibration).** Let $\pi \colon X \to B$ be a fibration of a smooth projective surface with no multiple fibres, $\mathcal{F}$ the foliation by its fibres, so $K_{\mathcal{F}} = K_X - \pi^* K_B$ by Proposition 15.1.15, and $C$ a smooth curve that is not contained in a fibre. Then $C$ is not invariant, and $(K_{\mathcal{F}} + C)|_C = (K_X + C)|_C - (\pi|_C)^* K_B \sim K_C - (\pi|_C)^* K_B$ by Theorem P5.5.14. By the Riemann-Hurwitz formula this is the ramification divisor of $\pi|_C \colon C \to B$, and Theorem 15.3.11 identifies it with $\operatorname{Diff}_C(\mathcal{F})$: the tangency points of $C$ with the fibres are the ramification points of $\pi|_C$, with multiplicity.

**Example 15.3.16 (the classical case).** For $\mathcal{F} = T_X$ the curve $C$ is not invariant in the sense of Example 15.3.9, and the restricted foliation $T_X|_C \cap T_C$ is $T_C$, of rank $1 = r - 1$. Theorem 15.3.13 then reads $(K_X + C)|_C \sim K_C + \operatorname{Diff}$, and for $C$ smooth in a smooth surface the different is $0$: this is Theorem P5.5.14. For a curve through a singular point of a normal surface the different is the one of Definition 4.5.1, as in Theorem 4.5.3.

**Example 15.3.17 (a fibre of a rational fibration).** Let $\mathcal{F}$ be the foliation of $\mathbb{P}^1 \times \mathbb{P}^1$ by the fibres $f$ of the first projection. A fibre $C$ is invariant with no singular points, so $\operatorname{Diff}_C(\mathcal{F}) = 0$ and $K_{\mathcal{F}} \cdot C = \deg K_C = -2$, with $C^2 = 0$. This is the first case of item 2 of Corollary 15.3.12. The curve $E_1 \subset X_1$ of Example 15.2.16, before the second blow-up, is the second case: it is invariant with one singular point, $K_{\mathcal{F}_1} \cdot E_1 = -1$ and $E_1^2 = -1$.

### Proof

*Proof of Theorem 15.3.11.* Let $v$ be a local generator of $T_{\mathcal{F}} = \mathcal{O}_X(-K_{\mathcal{F}})$ near a point $p \in C$, and $f$ a local equation of $C$. The inclusion $T_{\mathcal{F}} \to T_X$ restricts to a map $\mathcal{O}_X(-K_{\mathcal{F}})|_C \to T_X|_C$.

Let $C$ be invariant. Then $v(f) \in (f)$, so $v$ induces a derivation of $\mathcal{O}_C = \mathcal{O}_X/(f)$, that is a section $v|_C$ of $T_C$, and the map above factors through $T_C$. This gives a map of line bundles $\mathcal{O}_X(-K_{\mathcal{F}})|_C \to T_C$ on $C$. It is not zero, and its zero divisor is $\sum_p Z(\mathcal{F}, C, p)\, p$ by the definition of $Z(\mathcal{F}, C, p)$ before Proposition 15.1.12. So $T_C \cong \mathcal{O}_X(-K_{\mathcal{F}})|_C \otimes \mathcal{O}_C(\operatorname{Diff}_C(\mathcal{F}))$, that is $-K_C \sim -K_{\mathcal{F}}|_C + \operatorname{Diff}_C(\mathcal{F})$, which is the formula.

Let $C$ not be invariant. Compose with $T_X|_C \to N_C = \mathcal{O}_C(C)$, the map $\partial \mapsto \partial(f) \bmod f$ in the trivialization given by $f$. The composite sends $v$ to the class of $v(f)$ in $\mathcal{O}_C$, which is not zero, and its order of vanishing at $p$ is $\dim_{\mathbb{C}} \mathcal{O}_{C,p}/(v(f)) = \dim_{\mathbb{C}} \mathcal{O}_{X,p}/(f, v(f)) = \operatorname{tang}(\mathcal{F}, C, p)$ (Definition 15.1.5). So $\mathcal{O}_C(C) \cong \mathcal{O}_X(-K_{\mathcal{F}})|_C \otimes \mathcal{O}_C(\operatorname{Diff}_C(\mathcal{F}))$, that is $(K_{\mathcal{F}} + C)|_C \sim \operatorname{Diff}_C(\mathcal{F})$. In both cases the different is effective by construction. $\square$

*Proof of Corollary 15.3.12.* If $C$ is not invariant, Theorem 15.3.11 gives $(K_{\mathcal{F}} + C) \cdot C = \deg \operatorname{Diff}_C(\mathcal{F}) \geq 0$, so $C^2 \geq -K_{\mathcal{F}} \cdot C > 0$. If $C$ is invariant, of genus $g$, then $0 > K_{\mathcal{F}} \cdot C = 2g - 2 + Z(\mathcal{F}, C)$ with $Z(\mathcal{F}, C) \geq 0$, so $g = 0$ and $Z(\mathcal{F}, C) \leq 1$. If $Z(\mathcal{F}, C) = 0$, there is no singular point on $C$, and Theorem 15.2.3 gives $C^2 = 0$, the sum of the indices over the empty set. The last statement follows from item 1. $\square$

### Exercises

1. (A) Let $\mathcal{F}$ be a Riccati foliation on $\mathbb{P}^1 \times \mathbb{P}^1$ with $K_{\mathcal{F}} \sim m f$, and $C$ a section of the first projection that is not invariant. Use Theorem 15.3.11 to compute $\operatorname{tang}(\mathcal{F}, C)$ in terms of $m$ and the bidegree of $C$.
2. (A) Let $C$ be a smooth invariant curve of genus $g$ for a foliation with $K_{\mathcal{F}}$ nef. Show that $C$ contains at least $2 - 2g$ singular points, counted with multiplicity, and interpret the case $g \geq 1$.
3. (B) Let $\mathcal{F}$ be a foliation of degree $d$ on $\mathbb{P}^2$ and $C$ a smooth conic. Compute $\deg \operatorname{Diff}_C(\mathcal{F})$ when $C$ is invariant and when it is not. Deduce that a foliation of degree $0$ has no invariant smooth conic.
4. (B) In Example 15.3.15, let $\pi$ have a fibre of multiplicity $l$ along a smooth curve $C_0$, and let $C$ meet $C_0$ transversally at one point. Use Proposition 15.1.15 and Theorem 15.3.11 to compare $\operatorname{tang}(\mathcal{F}, C)$ with the ramification of $\pi|_C$ at that point.
5. (B) Let $C$ be a smooth invariant curve and $p \in C$ a nondegenerate singular point with eigenvalue $\lambda_C$ along $C$ and $\lambda_N$ in the normal direction. Show that $Z(\mathcal{F}, C, p) = 1$, and that the normal bundle formula $N_{\mathcal{F}} \cdot C = C^2 + Z(\mathcal{F}, C)$ of Proposition 15.1.12 is consistent with Theorem 15.3.11.
6. (C) Let $X$ be a normal surface with a point $q$ of type $\frac1n(1, 1)$, obtained by contracting a smooth rational curve $C_1$ with $C_1^2 = -n$ in a smooth surface $Y$, and let $\mathcal{F}_Y$ be a foliation for which $C_1$ is invariant with $K_{\mathcal{F}_Y} \cdot C_1 = -1$. Write $K_{\mathcal{F}_Y} = \psi^* K_{\mathcal{F}} + a C_1$, compute $a$, and for an invariant curve $C \subset Y$ meeting $C_1$ transversally at the singular point of $C_1$, compute $K_{\mathcal{F}} \cdot \psi(C)$ in terms of $K_{\mathcal{F}_Y} \cdot C$. Interpret the correction as a fractional different at $q$.

### Lean

None of the statements of this section is in Lean.

### Notes and history

Foliated adjunction on surfaces goes back to the formulas of Brunella (Bru15) for $K_{\mathcal{F}} \cdot C$ and $N_{\mathcal{F}} \cdot C$ along invariant and non-invariant curves. The form with the weight $\epsilon(S)$ and the different was set up by Spicer (Spi20) and by Cascini and Spicer (CS21) for co-rank $1$ foliations on 3-folds, where it is the tool that replaces the vanishing theorems in the proofs of the cone theorem and of the existence of flips. The survey CS26 explains the general case and the comparison of singularities through adjunction. Corollary 15.3.12 is the surface case of the statement that $K_{\mathcal{F}}$-negative extremal rays are spanned by invariant rational curves.
