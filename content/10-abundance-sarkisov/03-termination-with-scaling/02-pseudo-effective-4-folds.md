---
title: Pseudo-effective 4-folds
nodes: [MME79K17YJ, MMBTDMD2XP]
sources: [Mor25, Bir07, AxiomMMP, OAI26, BCHM10]
reads_with: [Mor25:1, Bir07:1]
requires: [1.1, 8.4, 9.3]
level: advanced
kind: theorem
status: drafted
drafted_by: writer@claude-opus-5-5
reviewed_by: []
---
## Pseudo-effective 4-folds

### Statement

Corollary 10.3.5 proves termination for lc 4-folds with $K_X + \Delta$ effective. The nonvanishing conjecture predicts that pseudo-effective implies effective, so the next case is the pseudo-effective one, which Moraga proved without nonvanishing.

**Theorem 10.3.9 (Moraga; Chen and Tsakanikas).** Let $(X, \Delta)$ be an lc pair of dimension 4 with $K_X + \Delta$ pseudo-effective. There is no infinite sequence of $(K_X + \Delta)$-flips starting at $(X, \Delta)$.

Node: MME79K17YJ · Lean: `MinimalModel.TerminationPseffLc4`

The first version of Mor25 proves the theorem for complex projective lc 4-folds with $K_X + \Delta$ a pseudo-effective $\mathbb{Q}$-divisor; the final version claims it for every lc 4-fold, and Chen and Tsakanikas treat the real coefficients. The statement above is the one of the map, for lc pairs with $K_X + \Delta$ pseudo-effective.

**Conjecture 10.3.10 (nonvanishing in dimension 4).** Let $(X, \Delta)$ be a projective lc pair of dimension 4 with $K_X + \Delta$ pseudo-effective. Then $K_X + \Delta \sim_{\mathbb{R}} M$ for some effective $\mathbb{R}$-divisor $M$.

This is Conjecture 1.1.30 in dimension 4, and it is open. It holds when $\Delta$ is big and $(X, \Delta)$ is klt, by Theorem 9.4.12.

**Proposition 10.3.11 (nonvanishing gives termination).** Assume Conjecture 10.3.10. Then Theorem 10.3.9 holds for projective lc pairs and sequences of flips of projective varieties.

Lean: not yet in Lean.

**Corollary 10.3.12 (minimal models of pseudo-effective 4-folds).** Let $(X, \Delta)$ be a projective $\mathbb{Q}$-factorial dlt pair of dimension 4 with $K_X + \Delta$ pseudo-effective. Then every $(K_X + \Delta)$-program whose flips exist terminates with a minimal model, and so does the program with scaling of an ample divisor.

Lean: not yet in Lean.

A stronger statement was claimed in 2026: every program of an lc 4-fold with rational boundary terminates, with no hypothesis of pseudo-effectivity. The claim is recorded as OpenAI problem family 056 (OAI26), and a proof is formalized in Lean in AxiomMath/MMP (AxiomMMP). No referee has checked it, and the handbook calls it claimed. Its statement: let $(X, \Delta)$ be a projective lc pair of dimension 4 over an algebraically closed field of characteristic 0, with $\Delta$ a $\mathbb{Q}$-divisor; then every $(K_X + \Delta)$-program terminates.

Node: MMBTDMD2XP · Lean: `MinimalModel.TerminationLc4Rational`

If $K_X + \Delta$ is not pseudo-effective, the program with scaling of an ample divisor terminates with a Mori fibre space by BCHM10 when $(X, \Delta)$ is klt, but an arbitrary program is not covered by Theorem 10.3.9; that is the new content of the claim.

### Proof in words

Proposition 10.3.11 is immediate from Section 1: nonvanishing turns pseudo-effective into effective, and Birkar's theorem in dimension 4 does the rest. Moraga's proof avoids nonvanishing. It runs the argument of Section 1 on a different divisor: instead of an effective divisor $\mathbb{R}$-linearly equivalent to $K + \Delta$, it uses the divisors that the flips produce in the flipping loci, and the termination of flips in dimension 3 for generalized pairs on the lc centres, to control the thresholds. The details are not reproduced.

Corollary 10.3.12 follows from Theorem 10.3.9 by counting divisorial contractions, as in Corollary 10.3.6, and the pseudo-effectivity excludes a Mori fibre space at the end.

### Examples

**Example 10.3.13 (a blow-up of a hyperkähler-type product).** Let $Y = S_1 \times S_2$ be a product of two K3 surfaces, so $K_Y \sim 0$, and let $\pi \colon X \to Y$ be the blow-up of a point, with exceptional divisor $E \cong \mathbb{P}^3$ and $E|_E = \mathcal{O}_{\mathbb{P}^3}(-1)$. Then $K_X = \pi^* K_Y + 3E \sim 3E$ is effective, so Conjecture 10.3.10 holds for $X$ trivially and Corollary 10.3.5 applies. For a line $\ell \subset E$, $K_X \cdot \ell = 3 E \cdot \ell = -3 < 0$, so the extremal ray of the lines in $E$ is $K_X$-negative, its contraction is the divisorial contraction $\pi$, and the program stops at $Y$ with $K_Y \sim 0$ nef, after one step and no flips.

**Example 10.3.14 (the blow-up of a surface).** In Example 10.3.13 blow up instead the surface $S_1 \times \{p\}$, with exceptional divisor $E$, a $\mathbb{P}^1$-bundle over $S_1$. Since $S_1 \times \{p\}$ is a smooth centre of codimension 2, $K_X = \pi^* K_Y + E \sim E$, and a fibre $f \cong \mathbb{P}^1$ of $E \to S_1$ has $E \cdot f = -1$, so $K_X \cdot f = -1$. The program contracts the ray of $f$ and returns to $Y$. Here $d(X) = 0$ because $X$ is smooth, and the potential of Section 3 drops from $2\rho(X) = 2\rho(Y) + 2$ to $2\rho(Y)$.

### Proof

*Proposition 10.3.11.* Let $(X_0, \Delta_0)$ be projective lc of dimension 4 with $K + \Delta$ pseudo-effective, and consider a sequence of flips of projective varieties. By Conjecture 10.3.10, $K_{X_0} + \Delta_0 \sim_{\mathbb{R}} M_0 \ge 0$, so $K_{X_0} + \Delta_0$ is effective over $Z = \operatorname{Spec} \mathbb{C}$ in the sense of Definition 10.3.1. By Corollary 10.3.5 the sequence is finite.

*Corollary 10.3.12.* Divisorial contractions and flips preserve the $\mathbb{Q}$-factorial dlt property and the pseudo-effectivity of $K + \Delta$, which is a birational invariant under steps of the program, since the pushforward of a pseudo-effective divisor is pseudo-effective. There are at most $\rho(X)$ divisorial contractions, and between them the flips terminate by Theorem 10.3.9. A Mori fibre space $X' \to T$ would have $-(K_{X'} + \Delta')$ ample on the general fibre, against pseudo-effectivity, so the program ends with $K_{X'} + \Delta'$ nef. The program with scaling is a particular program.

*Theorem 10.3.9.* This is the main theorem of Mor25, with the real coefficients by Chen and Tsakanikas. The proof is not reproduced.

### Exercises

1. (A) In Example 10.3.13, compute $\rho(X)$, $d(X)$ and the number of steps of every $K_X$-program, and check that it is at most $\rho(X) - \rho(Y)$.
2. (A) Show that for a klt pair with $\Delta$ big and $K_X + \Delta$ pseudo-effective, Conjecture 10.3.10 holds, by Theorem 9.4.12, and deduce Theorem 10.3.9 for such pairs from Corollary 10.3.5.
3. (B) Let $X = E \times W$ with $E$ an elliptic curve and $W$ a smooth projective 3-fold with $K_W$ not pseudo-effective. Show that $K_X$ is not pseudo-effective, and describe a $K_X$-program with scaling.
4. (B) Show that pseudo-effectivity of $K + \Delta$ is preserved by flips and by divisorial contractions, and that for a $(K_X + \Delta)$-negative divisorial contraction $\pi \colon X \to Y$ the converse holds: if $K_Y + \pi_* \Delta$ is pseudo-effective, then so is $K_X + \Delta$.
5. (B) Let $(X, \Delta)$ be the pair $(\mathbb{P}^4, \frac56 (H_1 + \cdots + H_6))$ for six general hyperplanes. Show that $(X, \Delta)$ is klt with $K_X + \Delta \sim_{\mathbb{Q}} 0$, and check Conjecture 10.3.10 directly.
6. (C) Explain why Theorem 10.3.9 with Corollary 10.3.12 gives the existence of minimal models for projective $\mathbb{Q}$-factorial dlt 4-folds with pseudo-effective log canonical divisor, assuming the existence of dlt flips in dimension 4, and what more the claim of termination for every lc 4-fold program would add.

### Lean

Theorem 10.3.9 is `MinimalModel.TerminationPseffLc4`, a statement without proof. The claimed statement is `MinimalModel.TerminationLc4Rational`; its Lean proof is in AxiomMath/MMP and is audited in Volume 17, not here.

### Notes and history

Birkar proved termination for effective lc 4-folds in Bir07, and Alexeev, Hacon and Kawamata proved termination for klt 4-folds with $-(K + \Delta)$ numerically effective (Theorem 8.4.24). Moraga proved the pseudo-effective case (Mor25), Chen and Tsakanikas completed the case of real coefficients, and the general case for lc 4-folds with rational boundary is the claimed statement above. The nonvanishing conjecture in dimension 4 remains open.
