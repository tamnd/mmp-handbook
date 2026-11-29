---
title: Effective termination and big boundaries
nodes: [MMY38TT73M, MM2NY6352R]
sources: [HLZ25, BCHM10, HMX14, Kol92]
reads_with: [HLZ25:1, BCHM10:1]
requires: [8.4, 9.1, 9.4]
level: advanced
kind: theorem
status: drafted
drafted_by: writer@claude-opus-5-5
reviewed_by: []
---
## Effective termination and big boundaries

### Statement

Sections 1 and 2 prove that programs terminate without saying when. In dimension 3 the difficulty of Definition 8.4.8 gives an explicit bound, and in higher dimension the case of a big boundary is the one where termination of every program, and not only of the program with scaling, has been claimed.

**Proposition 10.3.15 (an effective bound for canonical 3-folds).** Let $X$ be a projective $\mathbb{Q}$-factorial canonical 3-fold. Every $K_X$-program starting at $X$ has at most $d(X) + 2\rho(X) - 2$ flips and divisorial contractions, where $d(X)$ is the difficulty of Definition 8.4.8.

Lean: not yet in Lean.

**Corollary 10.3.16 (smooth 3-folds).** Let $X$ be a smooth projective 3-fold. Every $K_X$-program starting at $X$ has at most $2\rho(X) - 2$ flips and divisorial contractions, of which at most $\rho(X) - 1$ are divisorial contractions.

Lean: not yet in Lean.

**Lemma 10.3.17 (big log canonical divisor gives big boundary).** Let $(X, \Delta)$ be a projective $\mathbb{Q}$-factorial klt pair with $K_X + \Delta$ big. There is a big $\mathbb{R}$-divisor $\Delta' \ge 0$ with $(X, \Delta')$ klt and $K_X + \Delta' \equiv (1 + \varepsilon)(K_X + \Delta)$ for some $\varepsilon > 0$. Every $(K_X + \Delta)$-program is a $(K_X + \Delta')$-program, and the converse also holds.

Lean: not yet in Lean.

By Theorem 9.1.3, the program with scaling of an ample divisor terminates for a klt pair with $\Delta$ big, or with $K_X + \Delta$ big. Han, Liu and Zhuang claimed in 2025 that every program terminates for such pairs in dimension at most 5, with explicit bounds in dimension at most 4. No referee has checked the claim, and the handbook calls it claimed. Its statement: let $(X, \Delta)$ be a klt pair of dimension $n \le 5$ with $\Delta$ big or $K_X + \Delta$ big; then each $(K_X + \Delta)$-program terminates.

Node: MMY38TT73M · Lean: `MinimalModel.TerminationBigLe5`

Hashizume claimed in 2026, in arXiv 2609.33679, the same conclusion in every dimension, together with the finiteness of marked Mori fibre spaces and the strong Sarkisov program. Nobody has read this claim for the handbook, which calls it claimed: let $(X, \Delta)$ be a klt pair of any dimension with $\Delta$ big or $K_X + \Delta$ big; then each $(K_X + \Delta)$-program terminates.

Node: MM2NY6352R · Lean: `MinimalModel.TerminationBig`

### Proof in words

Proposition 10.3.15 uses the potential $\Phi = d + 2\rho$. A flip keeps $\rho$ and lowers $d$ by at least one, by Theorem 8.4.12. A divisorial contraction lowers $\rho$ by one and raises $d$ by at most one, because discrepancies only go up under a step of the program and the contracted divisor is the only new exceptional divisor. So $\Phi$ drops by at least one at every birational step, and it is at least $2$ on any variety. The final Mori fibre space, if there is one, is not counted.

Lemma 10.3.17 replaces $K + \Delta$ by a positive multiple, absorbing a small piece of the big divisor $K + \Delta$ into the boundary. Numerically proportional divisors have the same negative extremal rays, so the two programs are the same sequence of steps.

### Examples

**Example 10.3.18 (the blow-up of a point of $\mathbb{P}^3$).** Let $X = \operatorname{Bl}_p \mathbb{P}^3$, with exceptional divisor $E \cong \mathbb{P}^2$ and $\rho(X) = 2$, $d(X) = 0$. The bound of Proposition 10.3.15 is $2$. The cone of curves has two rays: lines in $E$, with $K_X \cdot \ell = 2E \cdot \ell = -2$, and strict transforms of lines through $p$, with $K_X \cdot \tilde{m} = -4 + 2 = -2$. Contracting the first ray gives $\mathbb{P}^3$, one divisorial contraction followed by the Mori fibre space $\mathbb{P}^3 \to \operatorname{pt}$; contracting the second gives the $\mathbb{P}^1$-bundle $X \to \mathbb{P}^2$, a Mori fibre space with no birational step. So at most $1$ birational step occurs, and the bound $2$ is not sharp: a divisorial contraction to a smooth point does not raise $d$.

**Example 10.3.19 (a flip with positive difficulty).** In Example 10.2.16, the 3-fold $X_0$ has one $\frac12(1, 1, 1)$ point, whose blow-up has discrepancy $\frac12$ and is the only divisor over $X_0$ with discrepancy less than $1$, so $d(X_0) = 1$, and the smooth flipped 3-fold $X_1$ has $d(X_1) = 0$. The flip lowers $d$ by exactly one, as Theorem 8.4.12 allows, and $\Phi$ drops from $1 + 2\rho$ to $2\rho$ in a projective compactification with Picard number $\rho$.

**Example 10.3.20 (Lemma 10.3.17 on a surface).** Let $X$ be a smooth projective surface of general type with a $(-1)$-curve $C$, and $\Delta = 0$. Then $K_X$ is big; write $K_X \sim_{\mathbb{Q}} A + N$ with $A$ ample and $N \ge 0$, and for small $\varepsilon$ put $\Delta' = \varepsilon (A' + N)$ with $A' \sim_{\mathbb{Q}} A$ general. Then $K_X + \Delta' \sim_{\mathbb{Q}} (1 + \varepsilon) K_X$, and the $K_X$-program contracting $C$ is the $(K_X + \Delta')$-program contracting $C$.

### Proof

*Proposition 10.3.15.* Every variety in a $K_X$-program starting at $X$ is projective, $\mathbb{Q}$-factorial and canonical. Let $X \dashrightarrow X'$ be one step. If it is a flip, then $\rho(X') = \rho(X)$ and $d(X') \le d(X) - 1$ by Theorem 8.4.12. If it is a divisorial contraction $\varphi \colon X \to X'$ with exceptional divisor $E$, then $\rho(X') = \rho(X) - 1$ and $K_X = \varphi^* K_{X'} + aE$ with $a > 0$, because $E$ is covered by $K_X$-negative curves and $E \cdot C < 0$ for a contracted curve $C$. For a divisor $F$ over $X'$ with $F \ne E$, this gives $a(F, X) = a(F, X') - a \operatorname{mult}_F E \le a(F, X')$. A divisor $F \ne E$ exceptional over $X'$ is exceptional over $X$, so if $a(F, X') < 1$, then $a(F, X) < 1$ and $F$ is counted in $d(X)$. Hence $d(X') \le d(X) + 1$, the $+1$ accounting for $E$. In both cases $\Phi(X') \le \Phi(X) - 1$ with $\Phi = d + 2\rho$. Every variety of the program has $d \ge 0$ and $\rho \ge 1$, so $\Phi \ge 2$, and a program with $k$ flips and divisorial contractions satisfies $2 \le \Phi(X) - k$, that is $k \le d(X) + 2\rho(X) - 2$.

*Corollary 10.3.16.* A smooth 3-fold has $d(X) = 0$, since every exceptional divisor over a smooth 3-fold has discrepancy at least $1$. Proposition 10.3.15 gives at most $2\rho(X) - 2$ birational steps. Each divisorial contraction lowers $\rho$ by one and $\rho \ge 1$ at the end, so there are at most $\rho(X) - 1$ of them.

*Lemma 10.3.17.* Since $K_X + \Delta$ is big, $K_X + \Delta \sim_{\mathbb{R}} A + N$ with $A$ an ample $\mathbb{R}$-divisor and $N \ge 0$. Choose $A' \ge 0$ general with $A' \sim_{\mathbb{R}} A$, so that $(X, \Delta + \varepsilon A')$ is klt for small $\varepsilon$, and choose $\varepsilon$ also so small that $(X, \Delta + \varepsilon A' + \varepsilon N)$ is klt, which is possible because klt is an open condition on the coefficients of a fixed $\mathbb{Q}$-factorial pair. Put $\Delta' = \Delta + \varepsilon(A' + N)$; it is big because $A'$ is, and $K_X + \Delta' \sim_{\mathbb{R}} (1 + \varepsilon)(K_X + \Delta)$. An extremal ray is $(K_X + \Delta)$-negative exactly when it is $(K_X + \Delta')$-negative, and the flip of a ray depends only on the class of the divisor up to positive multiples, so the first steps agree. After a step $X \dashrightarrow X_1$, the pushforwards satisfy $K_{X_1} + \Delta'_1 \sim_{\mathbb{R}} (1 + \varepsilon)(K_{X_1} + \Delta_1)$, the divisor $\Delta'_1$ is big as the pushforward of a big divisor, and $(X_1, \Delta'_1)$ is klt because discrepancies do not decrease under a step of the $(K_X + \Delta')$-program. Induction on the steps proves the claim.

*The claims.* An outline of the route to the claimed statements, marked as an outline and not a proof. Only the abstract of HLZ25 has been read for the handbook. By Lemma 10.3.17 one may assume that $\Delta$ is big, so $\Delta \sim_{\mathbb{R}} A + B$ with $A$ ample and $(X, A + B)$ klt. The volume of $K + \Delta$, when positive, is preserved along the program, and with the boundedness results of Hacon, McKernan and Xu (HMX14) this constrains the varieties that can occur. The finiteness of models, Theorem 9.4.9, says that only finitely many log terminal models occur for boundaries in a rational polytope, which proves the termination of programs with scaling, where every intermediate model is a log terminal model of some $K + \Delta + tH$. An arbitrary program has no such scaling divisor, and controlling it is the content of the claims; the handbook does not reconstruct that step.

### Exercises

1. (A) Compute the bound of Proposition 10.3.15 for $\mathbb{P}^1 \times \mathbb{P}^1 \times \mathbb{P}^1$ and for the blow-up of $\mathbb{P}^3$ along a line, and list every $K$-program of the second.
2. (A) Show that $d(X) = 0$ for a smooth 3-fold and $d(X) = 1$ for a 3-fold with one $\frac12(1, 1, 1)$ point and otherwise smooth.
3. (B) Let $X$ be the blow-up of $\mathbb{P}^3$ at $k$ general points. Show that $\rho(X) = k + 1$ and that some $K_X$-program consists of $k$ divisorial contractions followed by a Mori fibre space, and compare $k$ with the bound $2k$ of Corollary 10.3.16.
4. (B) Show by an example on a surface that the hypothesis $\varepsilon$ small is needed in Lemma 10.3.17: find $(X, \Delta)$ klt and $N \ge 0$ with $(X, \Delta + N)$ not lc.
5. (B) Prove that the volume $\operatorname{vol}(K_X + \Delta)$ is unchanged by a flip and by a divisorial contraction of a $(K_X + \Delta)$-program, using that $H^0(m(K + \Delta))$ is unchanged.
6. (C) Explain why the argument of Proposition 10.3.15 fails for 4-folds: give the analogue of the difficulty, and point to the step of Theorem 8.4.12 that has no analogue for 4-fold flips, using the type of Definition 10.2.1.

### Lean

The claimed statements are `MinimalModel.TerminationBigLe5` and `MinimalModel.TerminationBig`, statements without proof; neither is used as a hypothesis of another node. Proposition 10.3.15 and Lemma 10.3.17 are not yet in Lean.

### Notes and history

The difficulty and the termination of 3-fold flips are due to Shokurov, and the count by $d + 2\rho$ is the one in the exercises of Volume 8; Kol92 surveys the 3-fold program. Termination with scaling for a big boundary is BCHM10, and the stronger claims of termination of every program for a big boundary are HLZ25 in dimension at most 5 and Hashizume's arXiv 2609.33679 in every dimension; both are claimed and not refereed.
