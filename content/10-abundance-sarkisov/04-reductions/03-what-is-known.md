---
title: What is known, by dimension
nodes: []
sources: [KM98, BCHM10, Fuj04, Mor25, HLZ25, HL25, HMX14, Sho04, Nak04]
reads_with: [BCHM10:1, HL25:1, Mor25:1]
requires: [2.4, 8.4, 8.5, 9.5]
level: advanced
kind: survey
status: drafted
drafted_by: writer@claude-opus-5-5
reviewed_by: []
---
## What is known, by dimension

### Statement

The table records the state of the four central statements of the program, for pairs in characteristic $0$, as it is used in this handbook. *Termination* is termination of every sequence of flips of an lc pair, the statement $T(n)$. *Abundance* is the semiampleness of a nef $K_X + \Delta$ for a projective lc pair. *Nonvanishing* is the existence of an effective divisor $\mathbb{R}$-linearly equivalent to a pseudo-effective $K_X + \Delta$. *Minimal models* is the existence of a minimal model or a Mori fibre space at the end of some program. Each entry is a theorem unless it is marked as conditional or as a preprint; a preprint whose argument has not been checked by the community is called claimed.

| dimension | termination | abundance | nonvanishing | minimal models |
|---|---|---|---|---|
| $1$ | trivial | theorem | theorem | theorem |
| $2$ | theorem, by the Picard number | theorem | theorem | theorem (Volume 2) |
| $3$ | theorem for lc pairs (Kawamata, Shokurov) | theorem (Miyaoka, Kawamata, Keel, Matsuki and McKernan) | theorem (Miyaoka) | theorem (Mori, Shokurov, Kawamata, Kollár) |
| $4$ | terminal (Kawamata, Matsuda and Matsuki), canonical (Fujino), pseudo-effective lc (Moraga); $T(4)$ open; conditional on enc mlds (Han and Liu) | open; known for $\nu = 0$ and for $K_X + \Delta$ big | open | for a big boundary or a big $K_X + \Delta$ (BCHM); for pseudo-effective lc 4-folds through Moraga's termination |
| $5$ | for a big boundary, a preprint (Han, Liu and Zhuang) | open; for smooth varieties with $\kappa \ge 0$ and $\nu \le 1$, a preprint (Liu and Xu) | open | for a big boundary or a big $K_X + \Delta$ (BCHM) |
| all $n$ | with scaling, for a big boundary (BCHM); for effective lc pairs, conditional on dimension $n - 1$ (Birkar) | for $\nu = 0$ (Nakayama, Gongyo); for $K_X + \Delta$ big (base point free theorem) | for a big boundary (BCHM) | for a big boundary or a big $K_X + \Delta$ (BCHM) |

The reductions that connect the columns are the following.

1. *Shokurov.* The ascending chain condition and lower semicontinuity for mlds in dimension $n$ give $T(n)$ (Sho04); this reduction is proved earlier in this volume.
2. *Birkar.* The program for $\mathbb{Q}$-factorial dlt pairs in dimension $n - 1$ and the ascending chain condition for lc thresholds in dimension $n$ give termination of flips for effective lc pairs in dimension $n$. The ascending chain condition for lc thresholds is a theorem of Hacon, McKernan and Xu (HMX14), so the reduction is conditional only on dimension $n - 1$.
3. *Han and Liu.* The ascending chain condition for the global mlds of enc pairs and termination for terminal pairs in dimension $n$ give $T(m)$ for $m \le n$ (Theorem 10.4.2).
4. *Liu and Xu.* Nonvanishing in dimension $n$ gives abundance for $\nu \le 1$ in dimension $n$ (Theorem 10.4.10).
5. *Existence and termination.* Termination of flips for pseudo-effective pairs, with BCHM, gives minimal models in the same dimension; nonvanishing and abundance in dimension $n$ follow from the existence of good minimal models.

### Proof in words

The table is a reading of the theorems of the handbook and of the literature. In dimension $2$ every step of the program drops the Picard number, so there are no flips and termination is trivial; the rest of the row is Volume 2. In dimension $3$ termination is Theorem 8.4.21, the program is Theorem 8.5.3 and Theorem 8.5.4, and abundance and nonvanishing are proved in the first chapter of this volume. In dimension $4$ the terminal and canonical cases are Theorem 8.4.22 and Theorem 8.4.23, and the pseudo-effective case of Moraga (Mor25) is treated earlier in this volume, with Birkar's termination with scaling. In every dimension BCHM gives the program with scaling for a big boundary, Theorem 9.5.3 and Corollary 9.3.12. Abundance for a big $K_X + \Delta$ of a klt pair is the base point free theorem of Volume 7 combined with BCHM, and abundance for $\nu = 0$ is the theorem of Nakayama and Gongyo proved in the first chapter of this volume.

The entries in dimension $5$ rest on preprints. Han, Liu and Zhuang (HLZ25) prove termination of flips for a big boundary in dimension at most $5$, with effective bounds, and Liu and Xu prove the smooth case of abundance with $\nu \le 1$. Later preprints claim more: termination for a big boundary or a big $K_X + \Delta$ in all dimensions, and the implication from nonvanishing for smooth varieties to abundance. These are claimed, not yet established, and the handbook does not rely on them; Volume 16 records them.

### Examples

**Example 10.4.15 (reading the table in dimension 3).** Let $(X, \Delta)$ be a projective $\mathbb{Q}$-factorial klt 3-fold pair with $K_X + \Delta$ pseudo-effective. By the third row, a run of the program terminates with a minimal model $(X', \Delta')$ on which $K_{X'} + \Delta'$ is nef, and abundance makes it semiample. The ample model is the log canonical model $\operatorname{Proj} R(X, K_X + \Delta)$, and the log canonical ring is finitely generated. Every entry used here is a theorem.

**Example 10.4.16 (the reductions in dimension 4).** Let $(X, \Delta)$ be a projective lc 4-fold pair. If $K_X + \Delta$ is pseudo-effective, Moraga's theorem gives termination of every program, so a minimal model exists, but whether it is good, that is whether abundance holds on it, is open. If $K_X + \Delta \sim_{\mathbb{R}} M \ge 0$ for an effective $M$, Birkar's reduction applies with the program in dimension $3$ and the ascending chain condition for lc thresholds, and gives termination again. If $K_X + \Delta$ is not pseudo-effective and $(X, \Delta)$ is klt, BCHM gives a program with scaling of an ample divisor that ends with a Mori fibre space, Corollary 9.3.12; but termination of an arbitrary sequence of flips is open, and Corollary 10.4.3 reduces it to the ascending chain condition for the mlds of enc 4-folds. Abundance for $\nu \le 1$ would follow from nonvanishing in dimension $4$ by Theorem 10.4.10.

### Exercises

1. (A) Explain why termination of flips is trivial for surfaces and why every step of the surface program is a divisorial contraction or a Mori fibre space.
2. (B) Deduce from the third row of the table that the canonical ring of a smooth projective 3-fold with $K_X$ pseudo-effective is finitely generated, and identify the entries used.
3. (B) Let $(X, \Delta)$ be a projective klt 4-fold pair with $\Delta$ big and $K_X + \Delta$ pseudo-effective. Explain which entries of the table give a good minimal model, and why abundance is not an issue in this case.
4. (B) Show that termination of flips for effective lc pairs in dimension $n$, together with nonvanishing in dimension $n$, gives termination of flips for every lc pair of dimension $n$ whose $K_X + \Delta$ is pseudo-effective. Explain why a pair with $K_X + \Delta$ not pseudo-effective is not covered.

### Lean

The statements of the map that the table uses are `MinimalModel.Termination`, `MinimalModel.Abundance`, `MinimalModel.NonVanishing` and `MinimalModel.AbundanceNuZero`, with the reductions `MinimalModel.HanLiuReduction` and `MinimalModel.LiuXuReduction` of the two previous sections. The table itself is not a statement and is not formalised.

### Notes and history

The organisation of the field into termination, abundance and nonvanishing is that of Kollár and Mori (KM98, Chapter 3) and of Shokurov (Sho04). BCHM10 settled the case of a big boundary in all dimensions. The 4-dimensional row is the subject of Fujino (Fuj04), Moraga (Mor25) and Han and Liu (HL25), and the 5-dimensional row of Han, Liu and Zhuang (HLZ25). The table describes the literature as the project reads it at the edition of this handbook; the claims of later preprints are kept out of the table on purpose.
