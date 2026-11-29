---
title: Flips for 3-folds in characteristic p > 5
nodes: []
sources: [HX15, Bir16, CP08, CP09, Har98, HW02, Sch09, Tan18]
reads_with: [HX15:main, Bir16:main]
requires: [4.3, 4.5, 8.1, 8.3, 9.1, 9.2]
level: advanced
kind: theorem
status: drafted
drafted_by: writer@claude-opus-5-5
reviewed_by: []
---
## Flips for 3-folds in characteristic p > 5

### Statement

Let $k$ be an algebraically closed field of characteristic $p > 0$. A 3-fold is a normal quasi-projective variety of dimension $3$ over $k$.

**Definition 11.3.1 (3-fold pairs in characteristic $p$).** A *3-fold pair* $(X, \Delta)$ is a 3-fold $X$ with an effective $\mathbb{R}$-divisor $\Delta$ with coefficients at most $1$ such that $K_X + \Delta$ is $\mathbb{R}$-Cartier. Discrepancies, and the classes terminal, canonical, klt, plt, dlt and lc, are defined as in Volume 4, with discrepancies computed on a log resolution, which exists by Theorem 11.3.2. Flipping contractions, flips and pl flipping contractions are defined as in Definitions 8.1.1, 8.1.2 and 8.3.1. The *standard set* is $\mathfrak{S} = \{ 1 - \frac1n : n \geq 1 \} \cup \{ 1 \}$.

**Theorem 11.3.2 (resolution of 3-folds; Cutkosky, Cossart and Piltant; cited).** Every 3-fold $X$ over $k$ has a resolution, a projective birational morphism $f \colon Y \to X$ with $Y$ smooth that is an isomorphism over the smooth locus. For every divisor $D$ on $X$ the resolution can be chosen so that $\operatorname{Exc}(f) \cup f^{-1}(\operatorname{Supp} D)$ is a divisor with simple normal crossings (CP08, CP09).

Lean: not yet in Lean.

**Proposition 11.3.3 (what carries over from Volume 8).** Let $p > 5$. The following statements hold for 3-fold pairs over $k$, with the proofs of Volume 8 and the inputs named in the proof:

1. the negativity lemma, and Lemma 8.1.19 and Corollary 8.1.20: discrepancies do not decrease under a flip, and flips preserve the classes klt, plt, dlt and terminal;
2. Lemma 8.3.2 and Theorem 8.3.4: a pl flip exists if the restricted algebra $R_S$ on the plt centre is finitely generated;
3. Theorem 8.3.6: special termination for $\mathbb{Q}$-factorial dlt 3-fold pairs;
4. Theorem 8.3.5: if pl flips exist in dimension $3$, then the flip of every flipping contraction of a $\mathbb{Q}$-factorial klt 3-fold pair exists.

Lean: not yet in Lean.

**Theorem 11.3.4 (Hacon and Xu, pl flips for $p > 5$; cited).** Let $p > 5$ and let $f \colon X \to Z$ be a pl flipping contraction of a 3-fold pair $(X, S + B)$ such that the coefficients of $B$ lie in $\mathfrak{S}$. Then the pl flip exists (HX15).

Lean: not yet in Lean.

**Theorem 11.3.5 (plt centres are normal for $p > 5$; Hacon and Xu; cited).** Let $p > 5$ and let $(X, S + B)$ be a $\mathbb{Q}$-factorial plt 3-fold pair with $S$ a prime divisor and $\lfloor B \rfloor = 0$. Then $S$ is normal, and the pair $(S, B_S)$ given by adjunction, $(K_X + S + B)|_S = K_S + B_S$ as in Theorem 4.5.17, is klt. If the coefficients of $B$ lie in $\mathfrak{S}$, so do those of $B_S$, and $(S, B_S)$ is strongly F-regular (HX15, Section 3).

Lean: not yet in Lean.

**Proposition 11.3.6 (adjoint algebras of klt surfaces are finitely generated).** Let $S$ be a normal surface, projective over an affine variety $T$, and $\Theta$ a $\mathbb{Q}$-divisor such that $(S, \Theta)$ is klt and $K_S + \Theta$ is big over $T$. Then
$$R(S/T, K_S + \Theta) = \bigoplus_{m \geq 0} H^0(S, \mathcal{O}_S(\lfloor m(K_S + \Theta) \rfloor))$$
is a finitely generated $\mathcal{O}(T)$-algebra.

Lean: not yet in Lean.

**Corollary 11.3.7 (flips of klt 3-folds for $p > 5$; Hacon and Xu, Birkar).** Let $p > 5$ and let $(X, \Delta)$ be a $\mathbb{Q}$-factorial klt 3-fold pair. Then the flip of every flipping contraction of $(X, \Delta)$ exists.

Lean: not yet in Lean.

Hacon and Xu prove Corollary 11.3.7 for $\Delta$ with coefficients in $\mathfrak{S}$. Birkar removes this condition (Bir16), with Theorem 11.3.11 of Section 2.

### Proof in words

In characteristic $0$ the proof of Theorem 8.3.9 and its higher dimensional form in Volume 9 has two steps. The first step identifies the restricted algebra $R_S$ with an adjoint algebra $R(S, K_S + \Theta)$ for a boundary $\Theta \leq B_S$, by the extension theorem 9.2.8 and Corollary 9.2.9. The second step proves that this adjoint algebra is finitely generated, by the program on $S$. The second step is Proposition 11.3.6 and holds in characteristic $p$, by Chapter 2. The extension theorem rests on Kawamata-Viehweg vanishing and fails in this form.

Hacon and Xu replace the extension theorem by Theorem 11.1.26 on the lifting of Frobenius stable sections, in the form of F-adjunction of Theorem 11.1.27. The base $Z$ of the flipping contraction is affine, so the positivity hypothesis of Theorem 11.1.26 holds for the divisors that occur, because $-(K_X + S + B)$ is ample over $Z$. Only the sections in $S^0$ lift, not all sections. To compare $S^0$ with all sections on $S$, Hacon and Xu need the pair $(S, B_S)$ to be strongly F-regular. For a strongly F-regular pair over an affine base, the trace maps are surjective up to a small perturbation of the boundary, and $S^0$ differs from $H^0$ only by such a perturbation. This is the content of Theorem 11.3.5. It comes from Theorem 11.1.15, Hara's theorem that klt surface singularities with standard coefficients are strongly F-regular for $p > 5$. So the bound $p > 5$ enters once: through the classification of klt surface singularities and the $E_8$ singularity of Example 11.1.16.

With $S^0$ in place of $H^0$, the restricted algebra is identified with an adjoint algebra up to a limit of boundaries $\Theta_m \leq B_S$, as in characteristic $0$. The limit is controlled by the program on $S$ and by the finiteness of the models of a klt surface. Proposition 11.3.6 then gives finite generation.

Proposition 11.3.6 follows the proof of Lemma 2.5.15. Run the $(K_S + \Theta)$-program over $T$ by Theorem 11.2.4. It does not change the algebra, and it ends at a model on which $K_S + \Theta$ is nef and big over $T$. There it is semiample by Tanaka's base point free theorem for surfaces, and the algebra of a semiample divisor is finitely generated.

### Examples

**Example 11.3.8 (toric flips in every characteristic).** The Francia flip of Proposition 8.1.13 is a toric flip. Its construction is a statement about fans in $N = \mathbb{Z}^3$, and the toric varieties of a fan are defined over $\mathbb{Z}$. So the flip exists over every field, and the computations of Proposition 8.1.13 and Example 8.1.16 do not depend on the characteristic. The plt centre of a toric pl flipping contraction is a toric surface, and toric singularities are strongly F-regular in every characteristic, by the toric splitting of Example 11.1.7 and Lemma 11.1.12. So for toric flips the bound $p > 5$ is not needed, and Theorem 11.3.5 holds for every $p$ when $X$ is toric and $S$, $B$ are torus invariant.

**Example 11.3.9 (rational double points and the bound $p > 5$).** For a rational double point given by its classical equation, strong F-regularity holds exactly for the primes in the table. Over $\mathbb{C}$ the singularity is $\mathbb{C}^2 / G$ for a finite subgroup $G \subset SL_2(\mathbb{C})$, whose order is also listed.

| type | equation | order of $G$ | strongly F-regular for |
| --- | --- | --- | --- |
| $A_n$ | $xy + z^{n + 1}$ | $n + 1$ | all $p$ |
| $D_n$ | $x^2 + y^2 z + z^{n - 1}$ | $4(n - 2)$ | $p \neq 2$ |
| $E_6$ | $x^2 + y^3 + z^4$ | $24$ | $p > 3$ |
| $E_7$ | $x^2 + y^3 + y z^3$ | $48$ | $p > 3$ |
| $E_8$ | $x^2 + y^3 + z^5$ | $120$ | $p > 5$ |

For $E_6$, $E_7$ and $E_8$ the primes that fail are exactly the primes that divide $|G|$. When $p \nmid |G|$ the singularity is the quotient of $\mathbb{A}^2$ by a group of order prime to $p$, and Lemma 11.1.12 applies, as in Proposition 11.1.13. The $A_n$ singularity is toric, so it is strongly F-regular for all $p$, also when $p \mid n + 1$. The $E_8$ row is Example 11.1.16. Every klt surface germ with standard coefficients is strongly F-regular for $p > 5$ (Theorem 11.1.15), and the $E_8$ row shows that $5$ cannot be replaced by a smaller bound.

**Example 11.3.10 (where the proof stops for $p = 5$).** Let $p = 5$ and let $(X, S + B)$ be a pl flipping contraction whose plt centre $S$ has an $E_8$ singularity at a point $s$ of the flipping curve, with $B_S = 0$ near $s$. By Example 11.1.16, $S$ is not F-pure at $s$, so $(S, B_S)$ is not strongly F-regular and Theorem 11.3.5 says nothing. The sections in $S^0$ form a proper subspace of the sections on $S$ near $s$, and the identification of $R_S$ with an adjoint algebra fails at the first step. This does not show that the flip fails to exist. A later chapter explains how Hacon and Witaszek prove the existence of flips for $p = 5$ with a different comparison of $S^0$ and $H^0$.

### Proof

*Proposition 11.3.3.* Part 1: the negativity lemma is a statement about the intersection form on the exceptional curves of a birational morphism of surfaces, obtained by cutting with general hyperplanes. Its proof is the Hodge index theorem, which holds in every characteristic. Lemma 8.1.19 and Corollary 8.1.20 follow from it and from the existence of log resolutions, Theorem 11.3.2. Part 2: Lemma 8.3.2 and Theorem 8.3.4 are statements about graded algebras and divisors and do not use the characteristic. Part 3: the proof of Theorem 8.3.6 restricts the program to the components of $\lfloor B \rfloor$ by adjunction and uses the program for surfaces on them. In characteristic $p$ the program for surfaces is Theorem 11.2.4, and the components of $\lfloor B \rfloor$ are normal by Theorem 11.3.5 applied to a plt perturbation of the dlt pair. Part 4: the proof of Theorem 8.3.5 uses log resolutions, the program for 3-folds with boundary over the base of the flipping contraction, which consists of flips of pl type and divisorial contractions, and special termination. These are Theorem 11.3.2, part 3 and the hypothesis. $\square$

*Proposition 11.3.6.* By Theorem 11.2.2 and the remark after it, $S$ is $\mathbb{Q}$-factorial, because klt surface singularities are rational. Run the $(K_S + \Theta)$-program over $T$ of Theorem 11.2.4. Since $K_S + \Theta$ is big over $T$, no step is a Mori fibre space, so the program ends at a birational morphism $g \colon S \to S'$ over $T$ with $K_{S'} + \Theta'$ nef and big over $T$, where $\Theta' = g_* \Theta$ and $(S', \Theta')$ is klt. Each step is a contraction of a $(K + \Theta)$-negative curve, so $g$ is a weak log canonical model of $K_S + \Theta$ over $T$ in the sense of Volume 9. By Lemma 9.1.13 for every $m \geq 0$,
$$H^0(S, \mathcal{O}_S(\lfloor m(K_S + \Theta) \rfloor)) = H^0(S', \mathcal{O}_{S'}(\lfloor m(K_{S'} + \Theta') \rfloor)),$$
so $R(S/T, K_S + \Theta) = R(S'/T, K_{S'} + \Theta')$. Let $r \geq 1$ be such that $r(K_{S'} + \Theta')$ is Cartier. By the base point free theorem for klt surfaces over an excellent base (Tan18), $r(K_{S'} + \Theta')$ is semiample over $T$. By Lemma 2.5.15 over the affine base $T$, the Veronese subalgebra $R(S'/T, r(K_{S'} + \Theta'))$ is finitely generated. The algebra $R(S'/T, K_{S'} + \Theta')$ is a finitely generated module over this Veronese subalgebra: each graded piece of degree $m = qr + j$ with $0 \leq j < r$ is $H^0$ of the sheaf $\mathcal{O}(\lfloor j(K_{S'} + \Theta') \rfloor) \otimes \mathcal{O}(qr(K_{S'} + \Theta'))$, and the direct sum over $q$ of these spaces is a finitely generated module by the semiample case of Lemma 2.5.15 applied to a coherent sheaf. So $R(S/T, K_S + \Theta)$ is finitely generated. $\square$

*Corollary 11.3.7.* By Proposition 11.3.3, part 4, it suffices that pl flips exist. For a pl flipping contraction with boundary coefficients in $\mathfrak{S}$ this is Theorem 11.3.4. The reduction of Theorem 8.3.5 produces pl flipping contractions whose boundaries have coefficients in $\mathfrak{S}$ when $\Delta$ does, so this proves the corollary for $\Delta$ with coefficients in $\mathfrak{S}$. For arbitrary coefficients the corollary is part 1 of Theorem 11.3.11 (Bir16). $\square$

### Exercises

1. (A) Check that the coefficients $1 - \frac{1}{n}$ are the coefficients of the branch divisor of a cyclic cover $z^n = f$ along a smooth curve, and that adjunction for a 3-fold pair along a surface $S$ with a transversal cyclic quotient singularity $\frac1n(1, -1)$ of $X$ along a curve gives the coefficient $1 - \frac1n$ in $B_S$.
2. (A) In Example 11.3.9 check the column with the order of $G$ against Theorem 4.3.13, and find the primes dividing each order.
3. (B) Show that the $D_4$ singularity $x^2 + y^2 z + z^3$ is not F-pure in characteristic $2$, with Corollary 11.1.11.
4. (B) In the proof of Proposition 11.3.6 show that $R(S/T, K_S + \Theta)$ is not changed by the contraction of a $(K_S + \Theta)$-negative curve, directly from the negativity of the discrepancy, for $\Theta$ with rational coefficients.
5. (B) Let $(X, S + B)$ be the toric pl flipping contraction of Example 11.3.8 with $B = 0$. Compute the different $B_S$ on the toric surface $S$ and check that $(S, B_S)$ is klt.
6. (C) Explain why Theorem 11.1.26 needs the base $Z$ of the flipping contraction to be affine and the divisor $-(K_X + S + B)$ to be ample over $Z$. What fails if $X$ is projective over a point and $-(K_X + S + B)$ is only nef?

### Lean

None of the statements of this section is in Lean.

### Notes and history

Cutkosky proved resolution of singularities for 3-folds over algebraically closed fields of characteristic $p > 5$, and Cossart and Piltant proved it in every characteristic (CP08, CP09). Hacon and Xu proved the existence of flips for 3-folds in characteristic $p > 5$ with standard coefficients, and the existence of minimal models for terminal 3-folds (HX15). Their proof introduced Frobenius stable sections into the program, with Schwede's F-adjunction (Sch09) and the strong F-regularity of klt surface singularities for $p > 5$ from Hara's classification (Har98, HW02). Birkar removed the condition on the coefficients (Bir16). The cases $p = 5$ and $p \leq 3$ need other ideas and are the subject of a later chapter.
