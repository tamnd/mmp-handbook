---
title: Projectivity
nodes: []
sources: [Kol90, Fuj18, KP17, Kol23, Vie95, KM97, Mum77, Knu83]
reads_with: []
requires: [P4.5, P5.5, P7.1, P7.3]
level: research
kind: theorem
status: drafted
drafted_by: writer@claude-opus-5-5
reviewed_by: []
---
## Projectivity

### Statement

Fix $n$, $\mathbf{a}$ and $v$, and let $r$ be as in Theorem 13.5.2.

**Definition 13.5.13 (determinant bundles).** Let $f \colon (X, \Delta) \to S$ be a stable family in $\mathcal{SP}(n, \mathbf{a}, v)(S)$ and $L = \omega^{[r]}_{X/S}(r\Delta)$, invertible by the proof of Theorem 13.4.24. For $m \geq 1$ the sheaf $f_* L^{\otimes m}$ is locally free and commutes with base change, and
$$\lambda_m = \det f_* L^{\otimes m}$$
is a line bundle on $S$. Its formation commutes with base change, so $\lambda_m$ is a line bundle on the stack $\mathcal{SP}(n, \mathbf{a}, v)$. For curves with $\Delta = 0$ write $\lambda = \det f_* \omega_{X/S}$, $\kappa = f_*(c_1(\omega_{X/S})^2)$ and $\delta$ for the class of the singular fibres.

**Theorem 13.5.14 (semipositivity; Fujino, Kovács and Patakfalvi; cited).** Let $C$ be a smooth projective curve and $f \colon (X, \Delta) \to C$ a stable family. Then for every $m \geq 1$ with $m\Delta$ integral and $m(K_{X/C} + \Delta)$ Cartier, the vector bundle $f_* \mathcal{O}_X(m(K_{X/C} + \Delta))$ is nef. For $\Delta = 0$ and slc fibres this is in Fuj18; for pairs it is in KP17 and Fuj18.

Lean: not yet in Lean.

**Theorem 13.5.15 (the ampleness lemma; Kollár; cited, in a simplified form).** Let $Y$ be a proper algebraic space over $k$, $W$ a nef vector bundle of rank $w$ on $Y$ whose structure group reduces to a reductive group $G \subseteq \mathrm{GL}_w$, and $W \to Q$ a surjection onto a vector bundle of rank $q$. At each point $y$ the kernel gives a point of the Grassmannian $\mathrm{Gr}$ of codimension $q$ subspaces of $k^w$, well defined up to the action of $G$. Assume that the $G$-orbits of these points are closed with finite stabilizers, and that the classifying map from the closed points of $Y$ to the set of $G$-orbits has finite fibres. Then $\det Q$ is ample. The exact hypotheses are in Kol90, Section 3, and in Kol23.

Lean: not yet in Lean.

**Theorem 13.5.16 (projectivity of the moduli space of stable pairs; Kollár, Fujino, Kovács and Patakfalvi; outline).** The coarse moduli space $SP(n, \mathbf{a}, v)$ is a projective scheme over $k$. For $m$ large and divisible, a power of $\lambda_m$ descends to an ample line bundle on $SP(n, \mathbf{a}, v)$.

Lean: not yet in Lean.

### Proof in words

A family over a curve has a nef pushforward of every pluricanonical sheaf: this is the semipositivity theorem, a consequence of Hodge theory. The embedding of a fibre by $L$ is described by the kernel of the multiplication map from a symmetric power of $H^0(L)$ to $H^0(L^{\otimes d})$. This kernel is a point of a Grassmannian, determined by the pair up to the action of $\mathrm{GL}_{N+1}$, and the stabilizers are finite because the automorphism groups are finite. Kollár's ampleness lemma turns these two facts into the ampleness of the determinant of the quotient, which is a combination of the $\lambda_m$. Properness from Section 2 and an ample line bundle give projectivity.

### Examples

**Example 13.5.17 (a pencil of plane quartics).** Let $\{F_b\}_{b \in \mathbb{P}^1}$ be a general pencil of plane quartics, with $16$ distinct base points, and let $X$ be the blow-up of $\mathbb{P}^2$ at the base points, with exceptional curves $E_1, \dots, E_{16}$ and $f \colon X \to B = \mathbb{P}^1$ the induced fibration. For a general pencil every fibre is irreducible with at most one node, so $f$ is a stable family of curves of genus $3$. With $H$ the pullback of a line,
$$K_X = -3H + \sum E_i, \qquad F = 4H - \sum E_i, \qquad K_X^2 = 9 - 16 = -7, \qquad K_X \cdot F = -12 + 16 = 4.$$
The relative canonical class is $K_{X/B} = K_X - f^* K_B = K_X + 2F$, so
$$\kappa = K_{X/B}^2 = K_X^2 + 4 K_X \cdot F + 4F^2 = -7 + 16 = 9.$$
The topological Euler characteristic of $X$ is $3 + 16 = 19$, and each nodal fibre has Euler characteristic one more than a smooth fibre, so the number of singular fibres is $\delta = 19 - 2 \cdot (2 - 6) = 27$. By Leray, $\chi(\mathcal{O}_X) = \chi(B, f_* \mathcal{O}_X) - \chi(B, R^1 f_* \mathcal{O}_X)$, with $f_* \mathcal{O}_X = \mathcal{O}_B$ and $R^1 f_* \mathcal{O}_X \cong (f_* \omega_{X/B})^\vee$ by relative duality, a bundle of rank $3$ and degree $-\deg f_* \omega_{X/B}$. Riemann-Roch on $B$ gives $\chi(\mathcal{O}_X) = 1 - (3 - \deg f_* \omega_{X/B})$, and $\chi(\mathcal{O}_X) = 1$ because $X$ is rational, so $\deg f_* \omega_{X/B} = 3$. So $\lambda = 3$, and Mumford's relation $\kappa = 12\lambda - \delta$ holds: $9 = 36 - 27$.

For $m \geq 2$ the sheaf $R^1 f_* \omega_{X/B}^{\otimes m}$ vanishes, $f_* \omega_{X/B}^{\otimes m}$ has rank $(2m - 1)(g - 1) = 4m - 2$, and $\chi(X, mK_{X/B}) = \deg f_* \omega_{X/B}^{\otimes m} + 4m - 2$. Riemann-Roch on $X$ (Theorem P5.5.13) with $K_X = K_{X/B} - 2F$ and $K_{X/B} \cdot F = 4$ gives
$$\chi(X, mK_{X/B}) = 1 + \tfrac12 m K_{X/B} \cdot ((m - 1) K_{X/B} + 2F) = 1 + \tfrac{9 m(m-1)}{2} + 4m,$$
so
$$\deg \lambda_m = \deg f_* \omega_{X/B}^{\otimes m} = 3 + \frac{9m(m-1)}{2}, \qquad \deg \lambda_2 = 12 = 13\lambda - \delta.$$
All these degrees are positive, as the semipositivity theorem and the ampleness of $\lambda_m$ on $\overline{M}_3$ for $m \geq 2$ predict for a non-isotrivial family.

**Example 13.5.18 (the universal curve over $\overline{M}_{0,4}$).** Let $Y = \mathbb{P}^1_x \times \mathbb{P}^1_\mu$, with the projection to $B = \mathbb{P}^1_\mu$, and the four sections $x = 0$, $x = 1$, $x = \infty$ and $x = \mu$. The diagonal section meets the other three at $(0, 0)$, $(1, 1)$ and $(\infty, \infty)$. Let $X$ be the blow-up of $Y$ at these three points, with exceptional curves $e_1, e_2, e_3$. Let $h$ be the class of $\{x = \text{const}\}$ and $F$ the class of a fibre $\{\mu = \text{const}\}$, so $h^2 = F^2 = 0$ and $h \cdot F = 1$. The strict transforms of the sections are
$$\sigma_i = h - e_i \ (i = 1, 2, 3), \qquad \sigma_4 = h + F - e_1 - e_2 - e_3,$$
with $\sigma_i^2 = -1$ for all $i$ and $\sigma_i \cdot \sigma_j = 0$ for $i \neq j$; for example $\sigma_1 \cdot \sigma_4 = h \cdot F - 1 = 0$. Over $\mu = 0, 1, \infty$ the fibre splits as $(F - e_i) + e_i$, a bubble with two of the points on each component, as in Example 13.5.10. So $(X, \sum \sigma_i) \to B$ is the universal stable four-pointed curve of genus $0$. With $K_Y = -2h - 2F$,
$$K_{X/B} = K_X + 2F = -2h + \sum e_i, \qquad K_{X/B} + \sum \sigma_i = 2h + F - \sum e_i.$$
This class $L$ has degree $2$ on a smooth fibre and degree $1$ on each of $e_i$ and $F - e_i$, so it is relatively ample, and $(L^2) = 4 - 3 = 1$. Here $r = 1$. Riemann-Roch on $X$ with $L \cdot K_X = (2h + F - \sum e_i) \cdot (-2h - 2F + \sum e_i) = -4 - 2 + 3 = -3$ gives $\chi(X, mL) = 1 + \frac12 (m^2 + 3m)$, and $f_* \mathcal{O}(mL)$ has rank $2m + 1$ with vanishing $R^1$, so
$$\deg \lambda_m = 1 + \frac{m^2 + 3m}{2} - (2m + 1) = \frac{m(m-1)}{2}.$$
This is positive for $m \geq 2$, so $\lambda_m$ is ample on $\overline{M}_{0,4} \cong \mathbb{P}^1$ for $m \geq 2$, while $\lambda_1$ is trivial. The leading coefficient $\frac12 = \frac{(L^2)}{2!}$ is the one predicted by the expansion of Knudsen and Mumford.

### Proof

*Outline of the proof of Theorem 13.5.16.* Write $\mathcal{M} = \mathcal{SP}(n, \mathbf{a}, v)$ and $M = SP(n, \mathbf{a}, v)$, a proper algebraic space by Corollary 13.5.9.

Step 1: a finite cover by a scheme. There are a normal projective scheme $Z$, a finite surjective morphism $Z \to M$ and a stable family $(X_Z, \Delta_Z) \to Z$ whose classifying map $Z \to \mathcal{M} \to M$ is the given one (Kol90; this uses that $\mathcal{M}$ is a proper Deligne-Mumford stack). A line bundle on $M$ whose pullback to $Z$ is ample is ample, since ampleness descends along finite surjective morphisms. So it suffices to find an ample line bundle on $Z$ that is the pullback of a power of $\lambda_m$.

Step 2: nefness. Let $f \colon X_Z \to Z$ be the family and $L = \omega^{[r]}_{X_Z/Z}(r\Delta_Z)$. For a morphism from a smooth projective curve $C \to Z$, the pullback of $f_* L^{\otimes m}$ is nef by Theorem 13.5.14 and base change. A vector bundle whose pullback to every curve is nef is nef, so $f_* L^{\otimes m}$ is nef on $Z$, and so are its symmetric powers.

Step 3: the multiplication map. By Castelnuovo-Mumford regularity on the bounded family, there is $d$ such that the multiplication map
$$\operatorname{Sym}^d (f_* L) \longrightarrow f_* L^{\otimes d}$$
is surjective on every fibre and its kernel cuts out the image of each fibre in $\mathbb{P}^N$. Put $W = \operatorname{Sym}^d (f_* L)$, nef by Step 2, with structure group $G = \mathrm{GL}_{N+1}$ acting through $\operatorname{Sym}^d$, and $Q = f_* L^{\otimes d}$. The kernel at $z \in Z$ is the degree $d$ part of the ideal of $X_z \subseteq \mathbb{P}^N$, which determines $X_z$. For pairs, KP17 adds the ideals of the divisors $D_i$ to the data, so that the point of the Grassmannian determines the pair.

Step 4: the hypotheses of the ampleness lemma. Two points of $Z$ with the same $G$-orbit carry isomorphic pairs, so the classifying map has finite fibres because $Z \to M$ is finite. The stabilizer of the point attached to $(X_z, \Delta_z)$ is an extension of the finite group $\operatorname{Aut}(X_z, \Delta_z)$ (Theorem 13.4.25) by scalars, which act trivially after passing to $\mathrm{PGL}$. The closedness of the orbits is the delicate point: it follows from the stability of the polarized pairs in the sense required by Kol90, which Kollár derives from the finiteness of automorphisms and the properness of the stack. Theorem 13.5.15 then gives that $\det Q$ is ample.

Step 5: conclusion. $\det Q = \lambda_d$ is the pullback of a line bundle on $\mathcal{M}$, and since the stabilizers are finite, a power of it descends to $M$ (KM97). That power is ample on $M$ by Step 1, so the proper algebraic space $M$ carries an ample line bundle and is a projective scheme. $\square$

### Exercises

1. (A) In Example 13.5.17, check that $(2m - 1)(g - 1)$ is the dimension of $H^0(F, \omega_F^{\otimes m})$ for a stable curve $F$ of genus $3$ and $m \geq 2$.
2. (A) In Example 13.5.18, verify that $\sigma_i \cdot \sigma_j = 0$ for all $i \neq j$ and that $\sigma_i \cdot e_j$ is $1$ if $i = j$ or $i = 4$, and $0$ otherwise.
3. (B) For a general pencil of plane cubics, $X = \operatorname{Bl}_9 \mathbb{P}^2 \to \mathbb{P}^1$, compute $\lambda = \deg f_* \omega_{X/B} = 1$, $\delta = 12$ and $K_{X/B}^2 = 0$, and check Mumford's relation $\kappa = 12\lambda - \delta$ for genus $1$.
4. (B) For a general pencil of plane quintics, compute $\kappa$, $\lambda$ and $\delta$, and verify $\kappa = 12\lambda - \delta$.
5. (B) Show that a vector bundle $E$ on a projective curve is nef if and only if every quotient line bundle of $E$ has nonnegative degree, and deduce that a direct sum of nef line bundles is nef.
6. (C) Let $f \colon X \to C$ be a smooth isotrivial family of curves of genus $g \geq 2$ over a smooth projective curve, that is, all fibres are isomorphic. Show that $\deg \lambda_m = 0$ for all $m$ when the family is trivial. Show that for a family that becomes trivial after a finite étale base change $C' \to C$ the degree is also $0$, and explain why this does not contradict Theorem 13.5.16.

### Lean

None of the statements of this section is in Lean. Mathlib has no nef vector bundles and no Grassmannians of quotients of vector bundles.

### Notes and history

Mumford proved the projectivity of $\overline{M}_g$ through the stability of Chow points of pluricanonical curves (Mum77), and Knudsen through the determinant line bundles (Knu83). Kollár introduced the ampleness lemma and proved projectivity of complete moduli spaces given semipositivity (Kol90). Viehweg proved quasi-projectivity for smooth polarized varieties with semi-ample canonical class (Vie95). Fujino proved the semipositivity theorems for slc families (Fuj18), and Kovács and Patakfalvi proved the projectivity of the moduli spaces of stable log varieties (KP17). Kollár's book Kol23 contains the complete construction for pairs with arbitrary coefficients.
