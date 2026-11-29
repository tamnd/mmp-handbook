---
title: +-regularity and +-test ideals
nodes: []
sources: [BMP23, BST15, Bha20, Har98, HX15]
reads_with: []
requires: [4.5, 5.3, 5.6]
level: advanced
kind: theorem
status: drafted
drafted_by: writer@claude-opus-5-5
reviewed_by: []
---
## +-regularity and +-test ideals

### Statement

The previous section replaced the Frobenius by finite covers at the level of rings. This section does the same for pairs, following BMP23. The resulting notions, +-regular pairs and +-test ideals, play the parts of strongly F-regular pairs and test ideals in characteristic $p$, and of klt pairs and multiplier ideals in characteristic $0$. Throughout, $X$ is a normal integral scheme, excellent, with a dualizing complex, and every closed point of $X$ has a residue field of characteristic $p > 0$; for instance $X$ is of finite type over $\mathbb{Z}_p$ or over a field of characteristic $p$. A boundary $\Delta$ is an effective $\mathbb{Q}$-divisor.

**Definition 11.5.10 (+-regular pairs).** The pair $(X, \Delta)$ is *+-regular* if for every finite surjective morphism $f \colon Y \to X$ from a normal integral scheme $Y$, the map
$$\mathcal{O}_X \to f_* \mathcal{O}_Y(\lfloor f^* \Delta \rfloor)$$
splits locally on $X$ as a map of $\mathcal{O}_X$-modules. If $X$ is proper over a complete local ring and the maps split globally, $(X, \Delta)$ is *globally +-regular*.

For $\Delta = 0$ and $X = \operatorname{Spec} R$ affine, +-regularity is the splinter condition of Definition 11.5.1, restricted to normal covers, which by the proof of Proposition 11.5.2 is no restriction for a normal $R$. The definition follows the definition of strongly F-regular pairs in the toolkit chapter of this volume, with the Frobenius $F^e$ replaced by an arbitrary finite cover. In characteristic $0$ the definition would give only normality for $\Delta = 0$, which is why the residue characteristic is positive throughout.

**Definition 11.5.11 (the +-test ideal).** Suppose that $K_X + \Delta$ is $\mathbb{Q}$-Cartier. For a finite surjective $f \colon Y \to X$ from a normal integral scheme with $f^*(K_X + \Delta)$ Cartier, the trace of $f$ gives a map
$$\operatorname{Tr}_f \colon f_* \mathcal{O}_Y\big(K_Y - f^*(K_X + \Delta)\big) \to \mathcal{O}_X,$$
with the canonical divisors chosen compatibly, so that $f_* K_Y = K_X$ on the locus where $f$ is étale. The *+-test ideal* $\tau_+(X, \Delta)$ is the intersection over all such $f$ of the images of $\operatorname{Tr}_f$.

In characteristic $p$ the analogous intersection over all alterations computes the test ideal $\tau(X, \Delta)$, by a theorem of Blickle, Schwede and Tucker (BST15), and in characteristic $0$ the same formula over all alterations computes the multiplier ideal. BMP23 works with this ideal and with the variants obtained by small perturbations of $\Delta$; the definition here is the simplest form, and the source fixes the normalizations.

**Theorem 11.5.12 (properties of +-regularity, black box).** In the setting above, with $K_X + \Delta$ $\mathbb{Q}$-Cartier:

1. $(X, \Delta)$ is +-regular if and only if $\tau_+(X, \Delta) = \mathcal{O}_X$.
2. If $(X, \Delta)$ is +-regular, then it is klt.
3. If $X$ is regular and $\Delta = 0$, then $(X, 0)$ is +-regular.
4. *Inversion of adjunction.* Let $S$ be a prime divisor with normalization $S^\nu$, and $B \ge 0$ with no component in common with $S$. If $(S^\nu, \operatorname{Diff}_{S^\nu}(B))$ is +-regular, then $(X, S + B)$ is purely +-regular near $S$, and $S$ is normal near the points where this holds.

These are results of BMP23; part 3 is the direct summand theorem, Theorem 11.5.5.

Lean: not yet in Lean.

**Theorem 11.5.13 (the surface input, black box).** Let $(S, B)$ be a klt surface pair with standard coefficients, in the setting above, and suppose that every closed point of $S$ has residue characteristic $p > 5$. Then $(S, B)$ is +-regular. More generally, for a projective birational morphism $g \colon S \to T$ with $-(K_S + B)$ $g$-ample, $(S, B)$ is globally +-regular over a neighbourhood of every closed point of $T$ (BMP23).

Lean: not yet in Lean.

This is the mixed characteristic form of Hara's theorem, Theorem 11.4.2 of the previous chapter, and its bound $p > 5$ has the same origin: the singularities of type $E_8$ and the log del Pezzo germs that are not F-split for $p \le 5$.

**Proposition 11.5.14 (root covers of a regular parameter).** Let $(R, \mathfrak{m})$ be a regular local ring, $\varpi \in \mathfrak{m} \setminus \mathfrak{m}^2$ a regular parameter, and $c \ge 0$ rational. If $c \ge 1$, the pair $(\operatorname{Spec} R, c \operatorname{div}(\varpi))$ is not +-regular. If $c < 1$, then for every $n \ge 1$ with $\varpi$ having a $p^n$-th root $\pi$ in a finite extension $R_n = R[\pi]/(\pi^{p^n} - \varpi)$, the map $R \to R_n(\lfloor c \operatorname{div}(\varpi) \rfloor)$ along $f_n \colon \operatorname{Spec} R_n \to \operatorname{Spec} R$ splits.

Lean: not yet in Lean.

The proposition is the mixed characteristic form of the statement that the F-pure threshold of a smooth divisor is $1$. Its first half is a direct computation; its second half is the check on the tower of root covers, which are the covers that replace the Frobenius in the direction of $\varpi$. That the pair is +-regular for every $c < 1$ is part of the theory of BMP23, since $(\operatorname{Spec} R, c \operatorname{div}(\varpi))$ is then an snc pair with coefficient less than $1$.

### Proof in words

The theorem is proved in BMP23 by running the arguments of the characteristic $p$ theory with $R^+$ in place of the perfection $R^{1/p^\infty}$. The key inputs are Bhatt's Theorem 11.5.6 and its global version: local cohomology of $R^+$ below the top degree vanishes after $p$-adic completion, and Kodaira vanishing holds up to finite covers. Part 1 is the duality between splittings and trace images, as for test ideals. Part 2 follows by testing the splitting against a cover that ramifies along a divisor of discrepancy at most $-1$. Part 4 is the lifting of splittings from $S$ to $X$, using the vanishing of local cohomology of $R^+$; this is the mixed characteristic replacement of the lifting of sections from the plt centre in the construction of flips.

The surface input, Theorem 11.5.13, reduces to the case of characteristic $p$. On a surface over a mixed characteristic base the relevant germs and contractions sit over closed points of positive residue characteristic. The characteristic $p$ statement of Hara for $p > 5$, combined with the lifting of splittings, gives the mixed characteristic statement.

Proposition 11.5.14 is elementary and is proved in full below.

### Examples

**Example 11.5.15 (the special fibre over $\mathbb{Z}_p$).** Let $R = \mathbb{Z}_p$, $\varpi = p$ and $\pi = p^{1/p^n}$. The extension $R_n = \mathbb{Z}_p[\pi]$ is the ring of integers of a totally ramified extension of degree $p^n$, since $X^{p^n} - p$ is Eisenstein, and $f_n^* \operatorname{div}(p) = p^n \operatorname{div}(\pi)$. For $c = \frac12$ and $p^n = 4$ the divisor $\lfloor f_n^* c \operatorname{div}(p) \rfloor = 2 \operatorname{div}(\pi)$, and $R_n(2 \operatorname{div}(\pi)) = \pi^{-2} R_n$ is free over $\mathbb{Z}_2$ with basis $\pi^{-2}, \pi^{-1}, 1, \pi$. The projection onto the coefficient of $1$ is a splitting. For $c = 1$ the module is $\pi^{-4} R_n = p^{-1} R_n$, and $1 = p \cdot p^{-1}$ is divisible by $p$ in it, so no splitting can send $1$ to $1$.

**Example 11.5.16 (a reduced boundary).** Let $(R, \mathfrak{m})$ be regular local and $D = \operatorname{div}(\varpi)$ as in Proposition 11.5.14. The pair $(\operatorname{Spec} R, D)$ is plt and not klt in the sense of Volume 4, and Proposition 11.5.14 shows that it is not +-regular, in agreement with part 2 of Theorem 11.5.12. It is the model for the pairs $(X, S + B)$ of part 4: the divisor $S$ itself is never +-regular as a boundary component, and the correct notion along $S$ is pure +-regularity, which only tests covers that are compatible with $S$.

**Example 11.5.17 (the cusp in mixed characteristic).** Let $R = \mathbb{Z}_p[[x, y]]$ and $C = \operatorname{div}(y^2 - x^3)$. The ring $R/(y^2 - x^3)$ is not normal, so by Lemma 11.5.3 it is not a splinter. Its normalization is $\nu \colon \operatorname{Spec} \mathbb{Z}_p[[t]] \to C$, with $x = t^2$ and $y = t^3$, and since $C$ is a Cartier divisor on a regular scheme, $(K + C)|_{C^\nu} = K_{C^\nu} + \mathfrak{c}$ with $\mathfrak{c}$ the conductor divisor. The conductor of $\mathbb{Z}_p[[t^2, t^3]] \subseteq \mathbb{Z}_p[[t]]$ is $t^2 \mathbb{Z}_p[[t]]$, so $\operatorname{Diff}_{C^\nu}(0) = 2 \operatorname{div}(t)$. By Proposition 11.5.14 with $c = 2$, the pair $(C^\nu, \operatorname{Diff}_{C^\nu}(0))$ is not +-regular, so part 4 of Theorem 11.5.12 does not apply, as it must not. In characteristic $0$ the same different has coefficient $2 > 1$, in agreement with the log canonical threshold $\frac56 < 1$ of the cusp computed in Example P7.10.7.

### Proof

*Proof of Proposition 11.5.14.* Let $c \ge 1$, and take $f = \operatorname{id}$. Then $\lfloor c \operatorname{div}(\varpi) \rfloor = m \operatorname{div}(\varpi)$ with $m \ge 1$, and $\mathcal{O}(m \operatorname{div}(\varpi)) = \varpi^{-m} R$. Suppose $\sigma \colon \varpi^{-m} R \to R$ is $R$-linear with $\sigma(1) = 1$. Then
$$1 = \sigma(1) = \sigma(\varpi^m \cdot \varpi^{-m}) = \varpi^m \sigma(\varpi^{-m}) \in \mathfrak{m},$$
a contradiction. So the map does not split, even locally at the closed point, and the pair is not +-regular.

Let $c < 1$ and $n \ge 1$. The ring $R_n = R[\pi]/(\pi^{p^n} - \varpi)$ is free over $R$ with basis $1, \pi, \dots, \pi^{p^n - 1}$. It is regular local: its maximal ideal is generated by $\pi$ and by the other members of a regular system of parameters of $R$ that, with $\varpi$, generate $\mathfrak{m}$, and their number is $\dim R = \dim R_n$. So $R_n$ is a normal domain, $f_n$ is finite and surjective, and $f_n^* \operatorname{div}(\varpi) = p^n \operatorname{div}(\pi)$. Put $a = \lfloor c p^n \rfloor$, so $0 \le a \le p^n - 1$ since $c < 1$. Then $\lfloor f_n^* c \operatorname{div}(\varpi) \rfloor = a \operatorname{div}(\pi)$, and
$$\pi^{-a} R_n = \bigoplus_{i = -a}^{p^n - 1 - a} R\, \pi^i,$$
because $\pi^{p^n} = \varpi \in R$ shifts the exponent range by $p^n$. Since $-a \le 0 \le p^n - 1 - a$, the element $1 = \pi^0$ is a member of this basis, and the projection onto its coefficient is an $R$-linear map $\sigma \colon \pi^{-a} R_n \to R$ with $\sigma(1) = 1$. $\square$

The computations of Example 11.5.15 are the case $R = \mathbb{Z}_p$ of this proof.

### Exercises

1. (A) In Proposition 11.5.14, show that the projection splitting for $c < 1$ is not unique, and describe all $R$-linear maps $\pi^{-a} R_n \to R$ that send $1$ to $1$.
2. (A) Show that the condition of Definition 11.5.10 for $\Delta \le \Delta'$ is weaker for $\Delta$ than for $\Delta'$: if $(X, \Delta')$ is +-regular, then so is $(X, \Delta)$.
3. (B) Let $R = \mathbb{Z}_p[[x]]$ and $D = \operatorname{div}(x) + \operatorname{div}(p)$. Using the root covers in both directions, show that $R \to R_{n}(\lfloor f^*(cD) \rfloor)$ splits for $c < 1$ along the cover that adjoins $p^n$-th roots of $x$ and of $p$, and does not split for $c = 1$.
4. (B) Show that, for an F-finite regular ring of characteristic $p$, the Frobenius $F^n$ is a root cover in the sense of Proposition 11.5.14 in every coordinate direction at once, and deduce that the F-pure threshold of a coordinate hyperplane is $1$ (compare Example 5.6.28).
5. (B) Let $X = \operatorname{Spec} \mathbb{Z}_p[[x, y, z]]/(z^2 + x^3 + y^5)$ with $p > 5$. Using Theorem 11.5.13 and the statement of the previous chapter for the special fibre, explain why $X$ is expected to be +-regular, and why the argument says nothing for $p = 5$.
6. (C) Prove part 1 of Theorem 11.5.12 for $X = \operatorname{Spec} R$ with $R$ Gorenstein and $\Delta = 0$, given that for a finite $f$ the module $\operatorname{Hom}_R(f_* \mathcal{O}_Y, R)$ is $f_* \mathcal{O}_Y(K_Y - f^* K_X)$ with evaluation at $1$ corresponding to $\operatorname{Tr}_f$.

### Lean

The statements of this section are not in Lean.

### Notes and history

+-regularity, global +-regularity and the +-test ideal in mixed characteristic are from BMP23, where they are compared with the earlier BCM-regularity of Ma and Schwede, defined through big Cohen-Macaulay algebras. In characteristic $p$ the description of test ideals through alterations and finite covers is due to Blickle, Schwede and Tucker (BST15), and the comparison of splinters with strongly F-regular rings is a theorem of the tight closure theory. The surface input in characteristic $p$ is Hara's classification (Har98) in the form used by Hacon and Xu (HX15). The exact hypotheses of Theorem 11.5.12 and Theorem 11.5.13 are those of BMP23, and the reader should take them from there.
