---
title: Termination from the ACC for log canonical thresholds
nodes: [MMGSDKRGR6, MMFCAWE0XH]
sources: [Bir07, HMX14, Fuj17d, BCHM10]
reads_with: [Bir07:1, Bir07:2]
requires: [4.6, 8.1, 8.4, 9.3]
level: advanced
kind: theorem
status: drafted
drafted_by: writer@claude-opus-5-5
reviewed_by: []
---
## Termination from the ACC for log canonical thresholds

### Statement

Throughout, $Z$ is a quasi-projective variety, and a *sequence of flips over $Z$* of a pair $(X_0, B_0)$ is a sequence of $(K + B)$-flips $f_i \colon X_i \to Y_i \leftarrow X_{i+1} \colon f_i^+$ with all maps over $Z$, where the varieties are quasi-projective over $Z$ but not necessarily projective over $Z$. This generality is needed in the proof, which restricts a sequence of flips to open subsets. Since flips are isomorphisms in codimension 1, a divisor $M_0$ on $X_0$ has a birational transform $M_i$ on every $X_i$.

**Definition 10.3.1 (effective log canonical divisor, special termination).** Let $(X, B)$ be an lc pair over $Z$.

1. $K_X + B$ is *effective over $Z$* if $K_X + B \sim_{\mathbb{R}} M$ over $Z$ for an effective $\mathbb{R}$-Cartier divisor $M$, that is, $K_X + B - M \sim_{\mathbb{R}} \pi^* N$ for an $\mathbb{R}$-Cartier divisor $N$ on $Z$, where $\pi \colon X \to Z$.
2. The *special termination hypothesis* $\mathrm{ST}(d)$ is the statement: for every lc pair $(X_0, B_0)$ of dimension $d$ over $Z$, quasi-projective over $Z$, and every sequence of $(K + B)$-flips over $Z$, there is $I$ such that for $i \ge I$ the flipping locus $\operatorname{Exc}(f_i)$ is disjoint from the non-klt locus $\operatorname{Nklt}(X_i, B_i)$, the union of the centres of the divisors with log discrepancy $0$.

For a $\mathbb{Q}$-factorial dlt pair, $\operatorname{Nklt}(X, B) = \lfloor B \rfloor$, and $\mathrm{ST}(d)$ for such pairs is the special termination of Definition 8.4.19.

**Theorem 10.3.2 (ACC for log canonical thresholds; Hacon, McKernan and Xu).** Fix $d$ and sets $I \subset [0, 1]$ and $J \subset [0, \infty)$ that satisfy the DCC. The set of the numbers $\operatorname{lct}(X, B; M)$, for lc pairs $(X, B)$ of dimension $d$ with the coefficients of $B$ in $I$ and effective $\mathbb{R}$-Cartier divisors $M$ with coefficients in $J$, satisfies the ACC.

Node: MMGSDKRGR6 · Lean: `MinimalModel.ACCLct`

This is Theorem 4.6.27, with the threshold of Definition 4.6.1; it is local, so it holds for pairs that are only quasi-projective.

**Theorem 10.3.3 (special termination from termination in dimension $d - 1$).** Suppose that every sequence of flips of $\mathbb{Q}$-factorial dlt pairs of dimension at most $d - 1$ terminates. Then every sequence of flips of $\mathbb{Q}$-factorial dlt pairs of dimension $d$ is an isomorphism near $\lfloor B_i \rfloor$ after finitely many steps.

Node: MMFCAWE0XH · Lean: `MinimalModel.SpecialTermination`

This is Theorem 9.3.2.

**Theorem 10.3.4 (Birkar).** Suppose that $\mathrm{ST}(d)$ holds. Let $(X_0, B_0)$ be an lc pair of dimension $d$ over $Z$ such that $K_{X_0} + B_0$ is effective over $Z$. Then every sequence of $(K + B)$-flips over $Z$ starting at $(X_0, B_0)$ is finite.

Lean: not yet in Lean.

The ACC hypothesis of Birkar's original statement is Theorem 10.3.2, so only special termination remains as a hypothesis.

**Corollary 10.3.5 (effective lc 4-folds; Birkar).** Let $(X_0, B_0)$ be an lc pair of dimension $4$, quasi-projective over $Z$, with $K_{X_0} + B_0$ effective over $Z$. Then every sequence of $(K + B)$-flips over $Z$ starting at $(X_0, B_0)$ is finite.

Lean: not yet in Lean.

**Corollary 10.3.6 (programs with effective log canonical divisor).** Suppose that $\mathrm{ST}(d)$ holds. Let $(X, B)$ be a projective $\mathbb{Q}$-factorial dlt pair of dimension $d$ with $K_X + B$ effective. Then every $(K_X + B)$-program whose flips exist, in particular every program with scaling of an ample divisor, terminates, with a minimal model of $(X, B)$. For $d = 4$ the hypothesis $\mathrm{ST}(4)$ holds.

Lean: not yet in Lean.

### Proof in words

Write $K + B \sim_{\mathbb{R}} M \ge 0$. Then $K + B + tM \sim_{\mathbb{R}} (1 + t)(K + B)$, so a $(K + B)$-flip is also a $(K + B + tM)$-flip for every $t \ge 0$. Take $t$ to be the log canonical threshold of $M$. Flips preserve lc pairs, so the threshold does not go down along the sequence, and it takes values in an ACC set, so it is eventually constant. At the threshold the pair $(X_i, B_i + tM_i)$ is lc and not klt, and special termination says that the flips eventually avoid its non-klt locus. Remove that locus. On the complement the pair is klt at $t$, so its threshold is strictly larger, and the same flips continue there. Repeating, one gets an infinite strictly increasing sequence of log canonical thresholds of pairs with fixed finite coefficient sets, which the ACC forbids. The process can only stop if $M$ vanishes on the open set where the flips happen, and then $K + B$ is trivial on the flipping curves, which contradicts the flip.

### Examples

**Example 10.3.7 (two thresholds on the plane).** Let $X = \mathbb{P}^2$, $B = 0$ and $M = L_1 + 2L_2$ for two distinct lines. The pair $(X, tM) = (X, tL_1 + 2tL_2)$ has snc support, so it is lc if and only if $t \le 1$ and $2t \le 1$: $\operatorname{lct}(X; M) = \frac12$, and the non-klt locus of $(X, \frac12 M) = (X, \frac12 L_1 + L_2)$ is $L_2$. On $U = X \setminus L_2$ the divisor $M|_U = L_1 \cap U$ has threshold $1$, strictly larger, with non-klt locus $L_1 \cap U$, and on $U \setminus L_1$ the divisor $M$ vanishes. This is the sequence $t_1 = \frac12 < t_2 = 1$ of the proof of Theorem 10.3.4, which stops because $M$ becomes $0$.

**Example 10.3.8 (a toric flip with effective canonical divisor).** In Example 10.2.16, $X_0$ is the quotient of $\{(x_1, x_2) \ne 0\} \subset \mathbb{C}^4$ by $\mathbb{C}^*$ with weights $(2, 1, -1, -1)$, and $\operatorname{Cl}(X_0) \cong \mathbb{Z}$, with the toric divisors $D_{x_1}, D_{x_2}, D_{y_1}, D_{y_2}$ of degrees $2, 1, -1, -1$. Then $K_{X_0} = -\sum D \sim -(2 + 1 - 1 - 1) = -1 \sim D_{y_1}$, so $K_{X_0} \sim M = D_{y_1} \ge 0$ over the affine quotient $Z = Y_0$. The pair $(X_0, D_{y_1})$ is toric with reduced boundary, hence lc, and $\operatorname{lct}(X_0; D_{y_1}) = 1$. The flipping curve $\{y_1 = y_2 = 0\}$ lies in $D_{y_1}$, the non-klt locus at the threshold, so the flip does not avoid it; special termination only promises this after finitely many steps, and here the sequence stops after one flip, since $X_1$ is smooth with $K_{X_1}$ positive on the only curve over $Z$.

### Proof

*Theorem 10.3.4.* Suppose that the sequence is infinite. Fix $M_0 \ge 0$ with $K_{X_0} + B_0 \sim_{\mathbb{R}} M_0$ over $Z$. Since the flips are isomorphisms in codimension 1 and commute with the maps to $Z$, $K_{X_i} + B_i \sim_{\mathbb{R}} M_i$ over $Z$, where $M_i$ is the birational transform; it is $\mathbb{R}$-Cartier, being $\mathbb{R}$-linearly equivalent over $Z$ to the $\mathbb{R}$-Cartier divisor $K_{X_i} + B_i$. Let $I$ and $J$ be the finite sets of coefficients of $B_0$ and of $M_0$; all $B_i$ and $M_i$ have coefficients in $I$ and $J$.

Two observations are used repeatedly. First, for $t \ge 0$,
$$K_{X_i} + B_i + tM_i \sim_{\mathbb{R}} (1 + t)(K_{X_i} + B_i) \quad \text{over } Z,$$
so $-(K_{X_i} + B_i + tM_i)$ is ample over $Y_i$ and $K_{X_{i+1}} + B_{i+1} + tM_{i+1}$ is ample over $Y_i$: each $f_i$ is also a $(K + B + tM)$-flip. If $(X_i, B_i + tM_i)$ is lc, then so is $(X_{i+1}, B_{i+1} + tM_{i+1})$ by Corollary 8.1.20, and the same holds on any open subset of $X_i$ that contains the flipping locus and is the preimage of an open subset of $Y_i$. Second, if $U \subset X_i$ is such an open set and $M_i|_U = 0$, the flip cannot take place: a flipping curve $C \subset U$ is contracted to a point of $Z$, so $(K_{X_i} + B_i) \cdot C = M_i \cdot C = 0$, while $-(K_{X_i} + B_i)$ is ample over $Y_i$.

The proof constructs, by induction on $k \ge 1$, an index $I_k$, open sets $U^{(k)}_i \subset X_i$ for $i \ge I_k$ and numbers $t_k$ with the following properties: $U^{(k)}_i = f_i^{-1}(V^{(k)}_i)$ for an open $V^{(k)}_i \subset Y_i$ that contains $f_i(\operatorname{Exc}(f_i))$, $f_i^+$ restricts to an isomorphism from $U^{(k)}_{i+1} \setminus \operatorname{Exc}(f_i^+)$ onto $U^{(k)}_i \setminus \operatorname{Exc}(f_i)$, so that the restricted maps form a sequence of flips over $Z$ of the pairs $(U^{(k)}_i, B_i)$, the sequence $t_1 < t_2 < \cdots$ is strictly increasing, and $t_k = \operatorname{lct}(U^{(k)}_i, B_i; M_i)$ for $i \ge I_k$.

Start with $U^{(0)}_i = X_i$. Given $U^{(k-1)}_i$ for $i \ge I_{k-1}$ (with $I_0 = 0$), put $s_i = \operatorname{lct}(U^{(k-1)}_i, B_i; M_i|_{U^{(k-1)}_i})$. By the second observation $M_i$ is not $0$ on $U^{(k-1)}_i$, so $s_i < \infty$. By the first observation the pairs $(U^{(k-1)}_{i+1}, B_{i+1} + s_i M_{i+1})$ are lc, so $s_{i+1} \ge s_i$. The $s_i$ are thresholds of $d$-dimensional lc pairs with coefficients in $I$ and $J$, so by Theorem 10.3.2 they are eventually constant, equal to $t_k$ for $i \ge I'_k$. For $k \ge 2$, $t_k > t_{k-1}$: the pairs $(U^{(k-1)}_i, B_i + t_{k-1} M_i)$ are klt, by the construction below, and a klt pair stays lc after a small increase of the coefficient of an $\mathbb{R}$-Cartier divisor, since on a log resolution of $(X_i, B_i + M_i)$ finitely many log discrepancies, all positive and affine in $t$, decide the question.

The pairs $(U^{(k-1)}_i, B_i + t_k M_i)$, $i \ge I'_k$, form a sequence of flips over $Z$ of lc pairs of dimension $d$ by the first observation, so by $\mathrm{ST}(d)$ there is $I_k \ge I'_k$ such that for $i \ge I_k$ the flipping locus is disjoint from $L_i = \operatorname{Nklt}(U^{(k-1)}_i, B_i + t_k M_i)$, a closed subset of $U^{(k-1)}_i$. Then $f_i$ is an isomorphism near $L_i$, and $f_i(L_i)$ is closed in $V^{(k-1)}_i$, because $f_i$ is proper. Put $V^{(k)}_i = V^{(k-1)}_i \setminus f_i(L_i)$ and $U^{(k)}_i = f_i^{-1}(V^{(k)}_i) = U^{(k-1)}_i \setminus L_i$; the last equality holds because $L_i$ is disjoint from $\operatorname{Exc}(f_i) = f_i^{-1}(P_i)$, so $f_i^{-1}(f_i(L_i)) = L_i$. Since the flip is an isomorphism over $V^{(k-1)}_i \setminus P_i$ that preserves the log discrepancies of divisors whose centres avoid the exceptional loci (Corollary 4.1.15), $f_i^{+\,-1}(f_i(L_i)) = L_{i+1}$, and $f_i^{+\,-1}(V^{(k)}_i) = U^{(k)}_{i+1}$. So the restrictions form a sequence of flips over $Z$, and on $U^{(k)}_i$ the pair $(U^{(k)}_i, B_i + t_k M_i)$ is lc with empty non-klt locus, that is, klt. This completes the induction.

The numbers $t_1 < t_2 < \cdots$ form an infinite strictly increasing sequence of log canonical thresholds of lc pairs of dimension $d$ with coefficients in $I$ and $J$, which contradicts Theorem 10.3.2. So the sequence of flips is finite.

*Corollary 10.3.5.* By Theorem 10.3.4 it suffices that $\mathrm{ST}(4)$ holds. For $\mathbb{Q}$-factorial dlt pairs this is Theorem 10.3.3 with the termination of 3-fold flips, Theorem 8.4.21, and Theorem 8.4.20 for the dlt pairs of dimension 3 that it uses. Birkar deduces the form of Definition 10.3.1 for lc pairs that are only quasi-projective over $Z$ from the dlt case by passing to dlt models and running the special termination argument on the lc centres (Bir07); that reduction is not reproduced here.

*Corollary 10.3.6.* A $(K_X + B)$-program is a sequence of divisorial contractions and flips of $\mathbb{Q}$-factorial dlt pairs, and each divisorial contraction lowers the Picard number by $1$, so there are at most $\rho(X)$ of them. Between them, the flips form sequences of flips of lc pairs with $K + B$ effective, because effectivity is preserved by divisorial contractions (push forward $M$) and by flips. By Theorem 10.3.4 each such sequence is finite, so the program terminates. Since $K_X + B$ is effective, hence pseudo-effective, the program cannot end with a Mori fibre space, on whose general fibre $K + B$ would be anti-ample; it ends with a model on which $K + B$ is nef, a minimal model. For $d = 4$, $\mathrm{ST}(4)$ holds by the proof of Corollary 10.3.5.

### Exercises

1. (A) Compute $\operatorname{lct}(\mathbb{P}^2; C)$ for a nodal cubic $C$ and for a cuspidal cubic, and the non-klt loci at the threshold.
2. (A) In Example 10.3.7 replace $M$ by $L_1 + L_2 + 3L_3$ for three general lines, and compute the thresholds $t_1 < t_2 < \cdots$ of the proof of Theorem 10.3.4.
3. (B) Show that the hypothesis that $K_{X_0} + B_0$ be effective cannot be dropped from the argument: find where the existence of $M_0$ is used, and explain why it is used for the birational transforms $M_i$ and not for a fixed divisor.
4. (B) In Example 10.3.8 compute $\operatorname{lct}(X_0; D_{x_2})$ and decide whether $K_{X_0}$ is $\mathbb{Q}$-linearly equivalent over $Z$ to a multiple of $D_{x_2}$.
5. (B) Show that if $(X, B)$ is klt and $D$ is effective $\mathbb{R}$-Cartier, then $\operatorname{lct}(X, B; D) > 0$, and that the threshold is attained: $(X, B + \operatorname{lct} \cdot D)$ is lc and not klt when $D \ne 0$.
6. (C) Let $(X, B)$ be a projective $\mathbb{Q}$-factorial dlt 4-fold with $K_X + B$ effective, and let $H$ be ample. Show that the program with scaling of $H$ terminates by Corollary 10.3.6, and compare with Theorem 9.3.11, which needs $B$ big.

### Lean

Theorem 10.3.2 is `MinimalModel.ACCLct` and Theorem 10.3.3 is `MinimalModel.SpecialTermination`, statements without proofs. Birkar's theorem and its corollaries are not in the library.

### Notes and history

Birkar proved Theorem 10.3.4 in Bir07, with the ACC for log canonical thresholds as a hypothesis, and deduced termination for effective lc 4-folds from the ACC in dimension 4, which was not yet known; Hacon, McKernan and Xu proved the ACC in all dimensions (HMX14), which removes that hypothesis. Shokurov had earlier shown that the ACC for thresholds in dimension $d - 1$ gives special termination for lc flips of dimension $d$ in his work on prelimiting flips. Together with the existence of lc flips, Corollary 10.3.6 gives the existence of minimal models for 4-fold pairs with effective log canonical divisor, which is the route through which the 4-fold program was completed before the pseudo-effective case of Section 2.
