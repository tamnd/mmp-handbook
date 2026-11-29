---
title: Summary of the volume and pointers
nodes: []
sources: [CS26, CS21, CS25a, CS25c, CS25d, McQ24, SS22, ACSS22, CHLX23, LMX25, CHL25, Ber24, KM98]
reads_with: []
requires: [15.1, 15.2, 15.3, 4.1, 4.2, 17.6]
level: research
kind: theorem
status: drafted
drafted_by: writer@claude-opus-5-5
reviewed_by: []
---
## Summary of the volume and pointers

### Statement

The ground field is $\mathbb{C}$ unless said otherwise. The volume has developed the foliated minimal model program along the lines of the classical one: foliations as saturated subsheaves of $T_X$ with a canonical divisor $K_{\mathcal{F}}$ (the chapter on foliations and the canonical divisor), the program on surfaces (the chapter on foliated surfaces), foliated discrepancies and adjunction (the chapter on foliated singularities and adjunction), the program for foliations of rank one and two on 3-folds (Chapter 4), the algebraically integrable case in every dimension (Chapter 5), and $1$-foliations in characteristic $p$ (Sections 1 and 2 of this chapter). This section checks that the foliated notions contain the classical ones, and records what is proved, what is claimed and what is open.

**Proposition 15.6.21 (the classical program as a foliated program).** Let $X$ be a normal variety and $\Delta$ a $\mathbb{Q}$-divisor on $X$ with $K_X + \Delta$ $\mathbb{Q}$-Cartier. For the foliation $\mathcal{F} = T_X$ of rank $\dim X$:

1. $K_{\mathcal{F}} = K_X$, no prime divisor on any birational model of $X$ is invariant, and $\epsilon(E) = 1$ for every divisor $E$ over $X$;
2. the foliated discrepancy of every divisor $E$ over $X$ is the classical discrepancy, $a(E, \mathcal{F}, \Delta) = a(E, X, \Delta)$;
3. so $(\mathcal{F}, \Delta)$ is terminal, canonical or log canonical in the foliated sense if and only if $(X, \Delta)$ is terminal, canonical or log canonical in the sense of Definition 4.2.1, every curve is tangent to $\mathcal{F}$, and the $(K_{\mathcal{F}} + \Delta)$-MMP is the $(K_X + \Delta)$-MMP.

For the foliation $\mathcal{F} = 0$ of rank zero on a normal variety of dimension at least $2$, $K_{\mathcal{F}} = 0$, every divisor over $X$ is invariant, and $a(E, \mathcal{F}, 0) = 0$ for every exceptional $E$, so the foliation is canonical and not terminal.

Lean: not yet in Lean.

**Remark 15.6.22 (the program in characteristic $p$).** Bernasconi constructs counterexamples to the minimal model program for $1$-foliations in positive characteristic (Ber24, arXiv:2309.13978). Volume 17 records them as counterexamples for $1$-foliated surface pairs, while Theorem 11.6.20 states them for $1$-foliations of rank one on 3-folds. The precise scope, which statements fail and in which dimension, is in the paper and is not restated here. In characteristic $p$ the foliation $T_X$ is a $1$-foliation whose quotient is the Frobenius, so Proposition 15.6.21 does not transfer the classical program in characteristic $p$, whose status is in Volume 8, to a foliated one.

**Remark 15.6.23 (status of the foliated program).** The following table records the status of the main statements of the volume in characteristic $0$. A statement marked claimed is in an unrefereed paper of 2025 or 2026.

| Setting | Cone and contraction | Flips | Termination | Abundance-type results |
|---|---|---|---|---|
| Surfaces | proved (Brunella, McQuillan) | none needed | proved | classification by $\kappa(K_{\mathcal{F}})$ (McQuillan, Mendes) |
| Rank 2 on 3-folds | proved (Theorems 15.4.4, 15.4.5) | proved (Theorem 15.4.14) | proved (Theorem 15.4.15) | $\kappa = 0$ for $K_{\mathcal{F}} + \Delta \equiv 0$ (Theorem 15.4.18) |
| Rank 1 on 3-folds | cone proved (Theorem 15.4.26); flipping contractions (Theorem 15.4.28) | proved (Theorem 15.4.28) | minimal models exist (Theorem 15.4.29) | claimed (Theorem 15.4.31, arXiv:2509.03109) |
| Rank 1, any dimension | cone proved (Theorem 15.4.26) | open in general | minimal models with quotient singularities (McQ24, see Theorem 15.4.29) | open |
| Algebraically integrable | proved (Theorem 15.5.12) | proved on klt varieties (Theorem 15.5.15) | conditional (Theorem 15.5.13); Mori fibre spaces (Theorem 15.5.15) | adjoint structures claimed (Remark 15.5.17, arXiv:2504.10737) |
| General, dimension at least 4 | open beyond rank 1 and the algebraically integrable case | open | open | open |

Volume 17 lists two more claims for dimension at least $4$: the uniqueness of the outputs of the rank one program (arXiv:2608.09663, claimed), and minimal models for smooth foliations of co-rank one and of general type (Cascini and Spicer, arXiv:2610.16727, claimed).

**Remark 15.6.24 (the open problems of Volume 17).** Theorem 17.6.1 of Volume 17 is the program for algebraically integrable foliations, which is Theorem 15.5.15 here. Conjecture 17.6.2, the program for foliations on varieties of dimension at least $4$, is the last row of the table of Remark 15.6.23. Conjecture 17.6.3, the existence of flips for log canonical foliated pairs, is open beyond the cases of Theorems 15.4.14, 15.4.28 and 15.5.15. Route R8 of Volume 17 takes four questions of the survey of Cascini and Spicer (CS26, Questions 2.3, 3.11, 3.23 and 6.5) as its test cases O-R8-1 to O-R8-4. For O-R8-3, whether canonical foliation singularities are non-dicritical for rank $2$ on 3-folds, Theorem 15.4.6 of Chapter 4 (CS21, Theorem 1.6) gives a positive answer for co-rank one foliations on projective 3-folds; whether this settles the question in the form intended by the survey is a point for the reader of Volume 17. The rank one cone theorem in dimension at least $4$ that Volume 17 asks about is Theorem 15.4.26 of Chapter 4 (CS25a).

**Remark 15.6.25 (Volume 16).** Volume 16, "The 2026 frontier: generalized pairs, Kähler spaces, 4-folds", treats the settings into which the foliated program is now being extended: generalized pairs, which are the natural boundaries for algebraically integrable foliations through the moduli part of Chapter 5, and the program on Kähler spaces and in dimension $4$.

### Proof in words

For the foliation $T_X$, every vector field is tangent, so no divisor is invariant and the invariance factor is always one. The foliated discrepancy is defined by the same formula as the classical one, with $K_{\mathcal{F}}$ in place of $K_X$, and for $T_X$ the two canonical divisors agree on every model. For the zero foliation the opposite happens: every divisor is invariant, the canonical divisor is zero on every model, and all discrepancies vanish.

### Examples

**Example 15.6.26 (the product of two lines in every setting).** Let $X = \mathbb{P}^1 \times \mathbb{P}^1$, with fibre classes $\phi_1, \phi_2$ of the two projections. The foliation $T_X$ has $K_{\mathcal{F}} = K_X = -2\phi_1 - 2\phi_2$, and both rulings are $K_X$-negative extremal rays, contracted by the two projections. The foliation $\mathcal{F}$ by the fibres of the first projection has $K_{\mathcal{F}} = -2\phi_2$, by Proposition 15.5.2 of Chapter 5; the ray spanned by a fibre $\phi_1$ is $K_{\mathcal{F}}$-negative and spanned by a tangent curve, and the other ray is $K_{\mathcal{F}}$-trivial, so the foliated program is the single Mori fibre space $\mathrm{pr}_1$. The zero foliation has $K_{\mathcal{F}} = 0$, which is nef: $X$ is its own minimal model. In characteristic $p$, the foliation $\mathrm{pr}_1^* T_{\mathbb{P}^1}$ is a $1$-foliation with quotient $F \times \mathrm{id}$ by Proposition 15.6.5, and its canonical divisor is $\mathcal{O}(-2, 0) = \mathrm{pr}_1^* K_{\mathbb{P}^1}$, as for the same foliation, by the fibres of the second projection, in characteristic $0$.

**Example 15.6.27 (a blow-up seen by three foliations).** Let $\sigma \colon S \to \mathbb{P}^2$ be the blow-up of a point $p$ with exceptional curve $E$. For $T_{\mathbb{P}^2}$, $K_S = \sigma^* K_{\mathbb{P}^2} + E$ and $a(E) = 1$, the classical discrepancy. For the radial foliation centred at $p$, $K_{\mathcal{G}} = \sigma^* K_{\mathcal{F}} - E$ and $a(E) = -1 = -\epsilon(E)$, with $E$ not invariant, so the foliation is log canonical and not canonical at $p$ (Example 15.5.8 of Chapter 5 computes $K_{\mathcal{G}}$ on $\mathbb{F}_1$). For a foliation regular at $p$, $E$ is invariant and $K_{\mathcal{G}} = \sigma^* K_{\mathcal{F}} + E$, with $a(E) = 1 > 0 = -\epsilon(E)$, and $E$ is a $K_{\mathcal{G}}$-negative invariant curve which the foliated program on $S$ contracts first.

### Proof

*Proposition 15.6.21.* (1) The tangent sheaf of $\mathcal{F}$ is $T_X$, so $K_{\mathcal{F}} = -c_1(T_X) = K_X$. For a birational morphism $\pi \colon Y \to X$ the transformed foliation is $T_Y$, since its tangent sheaf is the saturation of the vector fields of $T_X$ on the open set where $\pi$ is an isomorphism, and that is all of $T_Y$ there. A prime divisor $D$ of $Y$ is invariant if $T_Y$ is tangent to $D$ at the general point of $D$, which fails since $T_Y$ has rank $\dim D + 1$ there. So $\epsilon(E) = 1$ for every $E$.

(2) For a resolution $\pi \colon Y \to X$, the foliated discrepancies are defined by $K_{\mathcal{G}} + \pi^{-1}_* \Delta = \pi^*(K_{\mathcal{F}} + \Delta) + \sum a(E, \mathcal{F}, \Delta) E$ with $\mathcal{G} = T_Y$ and $K_{\mathcal{G}} = K_Y$. This is the defining formula of Definition 4.1.4 for $a(E, X, \Delta)$, so the two discrepancies agree.

(3) With $\epsilon(E) = 1$, the foliated conditions $a > 0$, $a \ge 0$ and $a \ge -\epsilon(E)$ for exceptional $E$ are the classical conditions $a > 0$, $a \ge 0$ and $a \ge -1$ of Definition 4.2.1. A curve is tangent to $T_X$ since every tangent direction lies in $T_X$, so every extremal ray is spanned by tangent curves, and the foliated cone, contraction and flip conditions are the classical ones.

For the zero foliation, $T_{\mathcal{F}} = 0$ and $K_{\mathcal{F}} = 0$ on every model. Every divisor $D$ is invariant, since $0 \subseteq T_D$, so $\epsilon = 0$ and $K_{\mathcal{G}} = 0 = \pi^* K_{\mathcal{F}}$ gives $a(E, \mathcal{F}, 0) = 0 \ge -\epsilon(E)$. So the foliation is canonical. The blow-up of a smooth point has an exceptional divisor with $a = 0$, so the foliation is not terminal.

### Exercises

1. (A) Compute the foliated discrepancies of $T_X$ and of the zero foliation for the blow-up of a point of $\mathbb{P}^3$, and check Proposition 15.6.21.
2. (A) Let $\mathcal{F}$ be the foliation of $\mathbb{P}^1 \times \mathbb{P}^1$ by the fibres of the first projection. Run the $K_{\mathcal{F}}$-MMP and the $K_X$-MMP, and compare their outputs.
3. (B) Let $\mathcal{F}$ be a regular foliation of rank $r$ with $0 < r < n = \dim X$ on a smooth variety. Show that the exceptional divisor $E$ of the blow-up of a point is invariant and that $a(E) = r$, and compare with $a(E) = n - 1$ for $T_X$.
4. (B) For each row of the table of Remark 15.6.23, name an explicit example from Chapters 4 and 5 where the statement in the second column is used.
5. (B) Show that in characteristic $p$ the formula of Theorem 15.6.4 for $\mathcal{F} = T_X$ and for $\mathcal{F} = 0$ gives $p K_X$ and $K_X$, and identify the quotients.
6. (C) Let $\mathcal{F}$ be an algebraically integrable foliation induced by an equidimensional morphism $f \colon X \to Z$ with all fibres over divisors reduced. Using Propositions 15.5.11 and 15.6.21, explain in which sense the $K_{\mathcal{F}}$-MMP over $Z$ interpolates between the program of the zero foliation and the program of $T_X$ over $Z$.

### Lean

None of the statements of this section is in Lean. The map node MMRWTZFN7D for Theorem 15.5.15 is discussed in Chapter 5. Its statement `MinimalModel.AlgIntFoliationMMP` is in mmp-lean at the pinned commit, with a vocabulary for algebraically integrable foliations only. The vocabulary for a general foliation, with the tangent sheaf and saturation, is not in mmp-lean.

### Notes and history

The survey of Cascini and Spicer (CS26) is the main source for the status of the program, and its open questions are the starting point of route R8 in Volume 17. The proofs on 3-folds are in (CS21, SS22, CS25a, CS25d), the algebraically integrable case is in (ACSS22, CHLX23, LMX25), and the results of 2025 and 2026 marked claimed are in (CS25c, CHL25) and in the two arXiv preprints listed in Remark 15.6.23. The characteristic $p$ counterexamples are in (Ber24). The classical program to which the foliated one reduces for $T_X$ is that of (KM98).
