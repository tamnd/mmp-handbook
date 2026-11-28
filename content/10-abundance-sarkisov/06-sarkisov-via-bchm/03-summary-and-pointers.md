---
title: Summary and pointers
nodes: [MMQHRKKEZY]
sources: [HM13, Cor95, BCHM10, HLZ25, Mor25, Isk96]
reads_with: [HM13:1, Cor95:1]
requires: [8.5, 9.5, 10.4, 10.5]
level: advanced
kind: survey
status: drafted
drafted_by: writer@claude-opus-5-5
reviewed_by: []
---
## Summary and pointers

### Statement

The volume has treated three problems that remain after BCHM: abundance, termination and the structure of the outputs of the program. In each, dimension 3 is settled and the general case is either reduced to conjectures on singularities or proved by a route through BCHM.

*Abundance.* For 3-folds abundance is a theorem, by the work of Miyaoka, Kawamata and Keel, Matsuki and McKernan treated in the first chapter, and in numerical dimension $0$ it holds in every dimension. In general it is a conjecture; the reductions of the fourth chapter connect it to nonvanishing.

*Termination.* Flips of canonical 4-folds terminate, and Shokurov's reduction derives termination in general from the ascending chain condition and the lower semicontinuity of minimal log discrepancies, both of them conjectures. Termination with scaling holds when the boundary or the log canonical divisor is big, by Birkar's argument and BCHM. The Han-Liu reduction and the table of the fourth chapter give the current status by dimension.

*Outputs.* Two Mori fibre spaces that are outputs of programs from one klt pair are connected by Sarkisov links, by Corti's algorithm for terminal 3-folds (Theorem 10.5.11) and by Hacon and McKernan's geography in every dimension (Theorem 10.6.2). The proof via geography does not say that the Sarkisov degree drops along the chain. That is the strong form.

**Conjecture 10.6.14 (the strong Sarkisov program).** Let $n \ge 1$. For Mori fibre spaces as in Theorem 10.6.2 of dimension $n$, the chain of links can be chosen so that the Sarkisov degree of Definition 10.5.8 decreases strictly at each link.

Node: MMQHRKKEZY · Lean: `MinimalModel.StrongSarkisov`

The statement is a conjecture in general and is open as a statement of the literature, in the form recorded as Conjecture 17.1.15. For $n \le 3$ it is Corti's algorithm, Theorem 10.5.11 with the termination argument of Cor95, and for surfaces it is Iskovskikh's (Isk96). It is a theorem for $n \le 4$ by work of He (arXiv:2311.08750). For all $n$ it is claimed by Hashizume (arXiv:2609.33679), a preprint; the claim has not been checked and is recorded as claimed. The Lean statement `MinimalModel.StrongSarkisov` is planned and not yet in the project library at the pinned map.

### Proof in words

There is no proof here. The difficulty in the strong form is termination: Corti's algorithm needs the degree to drop at each link and needs the drops to stop, and in dimension 3 the second part uses facts about canonical thresholds of 3-folds that are not known in higher dimension. The proof via geography avoids termination by finiteness of models but loses control of the degree. The approaches recorded in the map combine the two: they run Corti's untwisting step and use BCHM for the existence of the maximal extraction and the two-ray game, and then need a termination statement for the sequence of degrees.

### Examples

**Example 10.6.15 (a degree that drops).** In Example 10.5.13 the projection $\pi_p \colon Q \dashrightarrow \mathbb{P}^3$ with $\mathcal{H}' = |\mathcal{O}(1)|$ has degree $(\mu, c, e) = (\frac13, 2, 1)$. After the link of type II of Example 10.5.7 the remaining map is the identity of $\mathbb{P}^3$, and its degree with the same $\mathcal{H}'$ is $(\frac14, +\infty, 0)$: $\mathcal{H} = |\mathcal{O}(1)|$, so $\mu = \frac14$, and $\mathcal{H}$ is base point free. So $\mu$ drops from $\frac13$ to $\frac14$ at the link, as the strong program requires.

**Example 10.6.16 (the corner of the blow-up of a point, as an untwisting).** Let $\Phi \colon \mathbb{P}^3 \dashrightarrow Z$, the inverse of the blow-up, viewed as a map of Mori fibre spaces from $\mathbb{P}^3 \to \mathrm{pt}$ to $\nu \colon Z \to \mathbb{P}^2$. Take $\mathcal{H}' = |-\mu' K_Z + \nu^* \mathcal{O}(m)|$ with $\mu' = \frac12$ and $m = 1$, the system of class $2H - E + (H - E) = 3H - 2E$, which is very ample on the toric variety $Z$. Its transform $\mathcal{H}$ on $\mathbb{P}^3$ is the system of cubics with a double point at $p$, so $\mathcal{H} \equiv \frac34 (-K_{\mathbb{P}^3})$ and $\mu = \frac34$. The blow-up of $p$ has $a(E, \mathbb{P}^3) = 2$ and $\operatorname{mult}_E \mathcal{H} = 2$, so $c = 1$ and $\frac1\mu = \frac43 > c$: the point $p$ is a maximal centre, and the maximal extraction is $\pi$. The two-ray game on $Z$ is the link of Corollary 10.6.11, and after it the remaining map is the identity of $Z$ over $\mathbb{P}^2$, an isomorphism of Mori fibre spaces.

### Exercises

1. (A) In Example 10.6.16 check that $3H - 2E$ is ample on $Z$, that general members of $\mathcal{H}$ have a double point at $p$ and no other base points, and that every exceptional divisor over $\mathbb{P}^3$ other than $E$ has positive discrepancy for $(\mathbb{P}^3, \mathcal{H})$.
2. (B) Compute the Sarkisov degree of each of the four links of Example 10.5.18, using $\mathcal{H}' = |\mathcal{O}(1)|$ on the target $\mathbb{P}^2$, and decide whether the degree drops at each link.
3. (B) State the three ingredients of the termination of Corti's algorithm in dimension 3, as outlined after Theorem 10.5.11, and say for each which statement of this volume or of Volume 17 would give it in dimension $n$.
4. (B) Show that for a link of type IV between Mori fibre spaces over a point the Sarkisov degree can stay the same, using the two projections of $\mathbb{P}^1 \times \mathbb{P}^1$ in Example 10.5.5 with $\mathcal{H}'$ of bidegree $(1, 1)$, and explain why the strong program still allows such a link when it untwists a maximal singularity of the pair.
5. (C) Let $X \to \mathrm{pt}$ be a Mori fibre space of dimension $n$ with $\rho(X) = 1$ that is birationally rigid. Show that Conjecture 10.6.14 holds trivially for every map $X \dashrightarrow X'$ of Mori fibre spaces, and say which part of the Noether-Fano inequality of Theorem 10.5.10 is used.
6. (C) Read the statement of the strong Sarkisov program in Volume 17 and in the claim records, and compare it with Conjecture 10.6.14: decide whether they are the same statement, and whether the claim of Hashizume would also give Theorem 10.6.2.

### Lean

The map node MMQHRKKEZY, the strong Sarkisov program, has the planned Lean statement `MinimalModel.StrongSarkisov`, which takes the dimension as an argument. At the pinned map it is unstated, like `MinimalModel.Sarkisov`: the vocabulary of Mori fibre spaces, links and Sarkisov degrees is not yet in the project library.

### Notes and history

The later volumes take up the threads of this one.

- Volume 11 treats the program in positive and mixed characteristic, where the 3-fold program is complete in characteristic $p > 5$ and abundance and termination have their own difficulties.
- Volume 12 treats boundedness, complements and the BAB conjecture. Boundedness of Fano varieties is what makes the Sarkisov degree and the thresholds of the second chapter take finitely many values, and it is the source of the finiteness in many termination arguments.
- Volume 13 treats moduli of stable varieties, where abundance for log canonical pairs and the existence of log canonical models are inputs.
- Volume 14 treats K-stability and K-moduli of Fano varieties. Birational rigidity, proved with the Noether-Fano inequality of the previous chapter, is one source of K-stable Fano varieties.
- Volume 15 treats the program for foliations, where the cone, contraction and termination statements of Volumes 7 to 10 have analogues with new features.
- Volume 16 treats the frontier of 2026: generalized pairs, Kähler spaces and 4-folds, including the recent claims on termination and on the strong Sarkisov program (HLZ25, Mor25).

The open problems are collected with their status in Volume 17, which keeps the record of which statements are theorems, which are conjectures and which are claimed.
