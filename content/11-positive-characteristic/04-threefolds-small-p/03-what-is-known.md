---
title: What is known in positive characteristic
nodes: []
sources: [Tan14, HX15, Bir16, BW17, CTX15, HW22, HW22b, Wal18, HNT20, Xu24, BWX26, ABL22, CT18, Ber21, CT19, Ber19, BMP23, TY23]
reads_with: []
requires: [5.6, 8.5, 9.5, 10.4]
level: advanced
kind: survey
status: drafted
drafted_by: writer@claude-opus-5-5
reviewed_by: []
---
## What is known in positive characteristic

### Statement

The table records the state of the minimal model program in positive and mixed characteristic as this handbook uses it. *Program* means the cone and contraction theorems, the existence of flips and the termination of the program with scaling, for $\mathbb{Q}$-factorial klt pairs unless the row says otherwise. *Base point freeness* is the semiampleness of a nef and big $K_X + \Delta$ of a klt pair. *Abundance* is the semiampleness of every nef $K_X + \Delta$. Each entry is a theorem unless it is marked open, conditional or claimed; a claim is a statement of a preprint whose argument has not been checked by the community.

| setting | program | base point freeness | abundance | main sources |
|---|---|---|---|---|
| surfaces, any $p$, excellent base | theorem | theorem | theorem | Tanaka (Tan14 and later work) |
| klt 3-folds, $p > 5$ | theorem | theorem | open for $\kappa = 0$ with $\nu \in \{1, 2\}$; claimed for $p > 42$ | HX15, Bir16, BW17, CTX15; Xu24; BWX26 (claimed) |
| klt 3-folds, $p = 5$ | theorem | theorem | as for $p > 5$ | HW22 |
| klt 3-folds, $p \in \{2, 3\}$ | open; the relative dlt program over a $\mathbb{Q}$-factorial 3-fold is a theorem | open in general | open | HW22b |
| lc 3-folds, $p > 5$ | theorem | theorem | nonvanishing and $\kappa \ge 1$ known, reduced to klt | Wal18, HNT20, Xu24 |
| lc 3-folds, $p = 5$ | not recorded here | not recorded here | nonvanishing and $\kappa \ge 1$ known | Xu24 |
| 3-folds over a mixed characteristic base, residue characteristics $> 5$ | theorem | theorem | open | BMP23 |
| semistable 3-folds over a mixed characteristic discrete valuation ring | theorem, any residue characteristic | see the source | open | TY23 |
| 4-folds and higher, $p > 0$ | open | open | open | none |

The table of vanishing and of singularities, whose failures are the subject of the last chapter of this volume, is the following.

| statement | holds | fails |
|---|---|---|
| Kodaira vanishing | on curves; on $W_2$-liftable varieties of dimension $< p$; on F-split varieties | in every characteristic, on Raynaud's surfaces |
| Kawamata-Viehweg vanishing for klt del Pezzo surfaces | $p > 5$ (ABL22) | $p \in \{2, 3, 5\}$ (ABL22; Ber21 for $p = 3$) |
| Kawamata-Viehweg vanishing for $\mathbb{Q}$-divisors on smooth rational surfaces | not in general | every $p$ (CT18) |
| strong F-regularity of klt surface germs | $p > 5$ | $p \in \{2, 3, 5\}$, the $E_8$ singularity |
| normality of plt centres of 3-folds | $p > 5$ (HX15); every $p$ up to a universal homeomorphism (HW22b) | $p = 2$ (CT19); constructions for $p \ge 3$ in Ber19 |

### Proof in words

The first table is a reading of the theorems of this volume. The surface row is the second chapter, after Tanaka. The row $p > 5$ is the third chapter: Hacon and Xu for flips, Birkar for the program and the cases left open by the first paper, Birkar and Waldron for Mori fibre spaces, and Cascini, Tanaka and Xu for base point freeness. The row $p = 5$ is Theorem 11.4.5, by Hacon and Witaszek, and the observation that a prime $p > 3$ is $5$ or larger than $5$ shows that the 3-fold program holds for every $p > 3$. The lc rows are Theorem 11.4.12 and Theorem 11.4.13. In characteristic $5$ the inputs of Theorem 11.4.12 are available through Theorem 11.4.5, but this handbook has not checked that the arguments of Wal18 and HNT20 go through for $p = 5$, so the entry is left blank on purpose.

The mixed characteristic row is the theorem of Bhatt, Ma, Patakfalvi, Schwede, Tucker, Waldron and Witaszek, treated in the next chapter; its bound on the residue characteristics is the bound $p > 5$ of the surface input, as in characteristic $p$. The semistable row is Takamatsu and Yoshikawa, whose flips do not need the surface input and so have no bound on the residue characteristic.

For characteristics $2$ and $3$ the obstruction is concrete. The plt centre of a pl flip is a surface pair $(S, B)$ with standard coefficients. The lifting of sections from $S$ needs a form of F-regularity of $(S, B)$. In characteristics $2$ and $3$ the complements of Theorem 8.3.12 can have index divisible by $p$, so the argument of Theorem 11.4.4 does not apply. Whether 3-fold flips exist in characteristics $2$ and $3$ is open.

### Examples

**Example 11.4.18 (reading the table for a 3-fold of general type).** Let $X$ be a smooth projective 3-fold of general type over an algebraically closed field of characteristic $p$. For $p \ge 5$ the rows on klt 3-folds give a minimal model on which $K$ is semiample, and the canonical ring is finitely generated, Corollary 11.4.7. For $p \in \{2, 3\}$ none of these steps is known in general, and the finite generation of $R(X, K_X)$ is open.

**Example 11.4.19 (reading the table for an arithmetic 3-fold).** Let $X$ be a regular 3-dimensional scheme, flat and projective over $\mathbb{Z}_p$ with $p > 5$, so that its generic fibre is a surface over $\mathbb{Q}_p$ and its special fibre a surface over $\mathbb{F}_p$. The mixed characteristic row gives a $K_X$-program over $\mathbb{Z}_p$ with scaling that terminates. For $p \le 5$ the semistable row applies when $X$ is semistable over $\mathbb{Z}_p$, that is when its special fibre is a reduced divisor with simple normal crossings.

### Exercises

1. (A) Explain why "the 3-fold program for $p > 3$" and "the 3-fold program for $p > 5$ and for $p = 5$" are the same statement.
2. (B) Using the second table, show that Kawamata-Viehweg vanishing for $\mathbb{Q}$-divisors fails on some smooth rational surface in every characteristic while Kodaira vanishing for ample line bundles holds on every smooth rational surface in characteristic $p \ge 3$, and identify the theorems used.
3. (B) Find the row of the first table that applies to a $\mathbb{Q}$-factorial klt 3-fold projective over $\operatorname{Spec} \mathbb{Z}[\frac1{30}]$, and explain why its closed points have residue characteristic larger than $5$.
4. (C) Explain, following the proof in words, why the complements of index $1, 2, 3, 4$ and $6$ make $p = 5$ special among the primes up to $5$, and what would be needed to treat $p = 3$ by the same method.

### Lean

The statements of the table are not formalised. The map of the project records the characteristic $0$ program; the positive and mixed characteristic statements have no nodes yet.

### Notes and history

The organisation of the table follows the surveys of the area by its authors, in the introductions of HX15, HW22 and BMP23. The table describes the literature as the project reads it at the edition of this handbook. The claim of BWX26 is kept out of the theorem entries on purpose, and the lc row for $p = 5$ is left blank because the handbook has not checked the extension of HNT20 to that characteristic.
