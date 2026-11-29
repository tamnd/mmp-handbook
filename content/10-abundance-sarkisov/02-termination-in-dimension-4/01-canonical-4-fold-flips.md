---
title: Canonical 4-fold flips
nodes: []
sources: [KMM87, Fuj04, Fuj05, Mat91, Ful98]
reads_with: [Fuj04:2, KMM87:5]
requires: [4.1, 8.1, 8.4, P8.13]
level: advanced
kind: theorem
status: drafted
drafted_by: writer@claude-opus-5-5
reviewed_by: []
---
## Canonical 4-fold flips

### Statement

Throughout, a *sequence of flips* of projective varieties is a sequence $X_0 \dashrightarrow X_1 \dashrightarrow \cdots$ in which each step is the flip $f_i \colon X_i \to Y_i \leftarrow X_{i+1} \colon f_i^+$ of a flipping contraction (Definition 8.1.1 and Definition 8.1.2), with $Y_i$ projective. For a single flip $f \colon X \to Y \leftarrow X^+ \colon f^+$ write $A = \operatorname{Exc}(f)$, $A^+ = \operatorname{Exc}(f^+)$ and $P = f(A) = f^+(A^+)$ (Lemma 8.1.18). Homology is singular homology with rational coefficients; for a projective variety it agrees with Borel-Moore homology, and every closed subvariety $T$ of dimension $k$ has a fundamental class $[T] \in H_{2k}(\,\cdot\,; \mathbb{Q})$ (Ful98, Chapter 19).

**Definition 10.2.1 (the type of a flip, the rank of $k$-cycles).** A flip of an $n$-fold has *type* $(\dim A, \dim A^+)$. For a projective scheme $W$ and $k \ge 0$, let $r_k(W)$ be the dimension of the $\mathbb{Q}$-span in $H_{2k}(W; \mathbb{Q})$ of the fundamental classes of the closed subvarieties of $W$ of dimension $k$, the image of the cycle map $A_k(W)_{\mathbb{Q}} \to H_{2k}(W; \mathbb{Q})$.

**Lemma 10.2.2 (the types of a 4-fold flip; Kawamata, Matsuda and Matsuki).** Let $X$ be a $\mathbb{Q}$-factorial canonical 4-fold and $f$ the flipping contraction of a $K_X$-negative extremal ray, with flip $f^+$. Then the type of the flip is $(1, 2)$, $(2, 2)$ or $(2, 1)$.

Lean: not yet in Lean.

**Lemma 10.2.3 (a flipped surface lowers the difficulty).** Let $X$ be a canonical variety of dimension $n$ and $f \colon X \to Y \leftarrow X^+ \colon f^+$ a $K_X$-flip. Then $d(X^+) \le d(X)$, where $d$ is the difficulty of Definition 8.4.8. If $A^+$ has an irreducible component of dimension $n - 2$, then $d(X^+) \le d(X) - 1$.

Lean: not yet in Lean.

**Lemma 10.2.4 (the homology lemma).** Let $k \ge 0$, let $V$ be a projective scheme and $B \subset V$ a closed subset of dimension less than $k$.

1. Let $h \colon W' \to V$ be a surjective morphism of projective schemes with $\dim h^{-1}(B) < k$ that restricts to a homeomorphism $W' \setminus h^{-1}(B) \to V \setminus B$. Then $h_* \colon H_{2k}(W'; \mathbb{Q}) \to H_{2k}(V; \mathbb{Q})$ is injective, and $r_k(W') \le r_k(V)$.
2. Let $g \colon W \to V$ be a surjective morphism of projective schemes. Then $r_k(V) \le r_k(W)$. If some closed subvariety $T \subset W$ of dimension $k$ has $\dim g(T) < k$, then $r_k(V) \le r_k(W) - 1$.

Lean: not yet in Lean.

**Theorem 10.2.5 (termination of canonical 4-fold flips; Kawamata, Matsuda and Matsuki; Fujino).** Let $X_0$ be a projective $\mathbb{Q}$-factorial canonical 4-fold. Every sequence of $K$-flips of extremal rays starting at $X_0$ is finite. More precisely, $d(X_i)$ is nonincreasing, it drops at each flip of type $(1, 2)$ or $(2, 2)$, and $r_2(X_i)$ drops at each flip of type $(2, 1)$.

Lean: not yet in Lean.

This proves Theorem 8.4.22 and Theorem 8.4.23 for flips of extremal rays of projective $\mathbb{Q}$-factorial 4-folds, which is the case the minimal model program uses. Fujino's theorem (Fuj04, with the correction Fuj05) is more general: it allows a boundary $B$ with $(X, B)$ canonical, with $\lfloor B \rfloor = 0$ or with every step of Picard number $1$, using a weighted difficulty that counts only the divisors whose centre is not a generic codimension 2 point of $B$ along which $X$ and $B$ are smooth.

### Proof in words

A flip raises every discrepancy over the flipping locus and leaves the others alone, so the set of exceptional divisors of discrepancy less than $1$ over $X^+$ injects into the same set over $X$. If the flipped locus contains a surface $F$ in a 4-fold, then $X^+$ is smooth at the generic point of $F$, because a singular codimension 2 point of a canonical variety carries a crepant divisor, whose discrepancy on $X$ would be negative. So the blow-up of $F$ gives a divisor $E_0$ with discrepancy exactly $1$ over $X^+$ and less than $1$ over $X$: it leaves the count.

Flips of type $(2, 1)$ can keep the difficulty. They replace a surface by a curve, and the homology of surfaces goes down: over the complement of a set of dimension less than $2$ the two sides are homeomorphic, the flipped side injects into $Y$ in degree $4$, and the flipping surface is a nonzero class that dies in $Y$. Since $r_2$ is a nonnegative integer, there are finitely many such flips once the difficulty is constant.

### Examples

**Example 10.2.6 (the standard flip of type $(2, 1)$).** Let $\mathbb{C}^*$ act on $\mathbb{C}^5$ with weights $(1, 1, 1, -1, -1)$, and let $X$ and $X^+$ be the two geometric quotients, of the loci where $(x_1, x_2, x_3) \ne 0$ and where $(y_1, y_2) \ne 0$. Then $X$ is the total space of $\mathcal{O}_{\mathbb{P}^2}(-1)^{\oplus 2}$, $X^+$ is the total space of $\mathcal{O}_{\mathbb{P}^1}(-1)^{\oplus 3}$, and both map to the affine quotient $Y$, the cone over the Segre embedding of $\mathbb{P}^2 \times \mathbb{P}^1$, contracting the zero sections $A = \mathbb{P}^2$ and $A^+ = \mathbb{P}^1$ to the vertex. On a line $\ell \subset A$, $K_X \cdot \ell = \deg(K_{\mathbb{P}^2} - \det N)|_\ell = -3 + 2 = -1$, and on $A^+$, $K_{X^+} \cdot A^+ = -2 + 3 = 1$, so $X \dashrightarrow X^+$ is a $K$-flip of type $(2, 1)$. Both sides are smooth, so $d(X) = d(X^+) = 0$ by Lemma 8.4.9, and the difficulty does not move. In homology, $X$ retracts onto $\mathbb{P}^2$ and $X^+$ onto $\mathbb{P}^1$, so $H_4(X; \mathbb{Q}) = \mathbb{Q}[A]$ and $H_4(X^+; \mathbb{Q}) = 0$; this is the drop in $r_2$ of Lemma 10.2.4, here in the local form.

**Example 10.2.7 (difficulties of two quotient singularities).** Let $X = \mathbb{C}^4 / \mu_r$ with $\mu_r$ acting by $\frac1r(1, 1, 1, 1)$. The weighted blow-up of the origin is $\pi \colon Y \to X$, the total space of $\mathcal{O}_{\mathbb{P}^3}(-r)$, with exceptional divisor $E \cong \mathbb{P}^3$, and $K_Y = \pi^* K_X + (\frac4r - 1) E$. The variety $Y$ is smooth, so every exceptional divisor $F$ over $Y$ has $a(F, Y) \ge 1$ by Proposition P8.13.4, and $a(F, X) = a(F, Y) + (\frac4r - 1) \operatorname{mult}_F E$. For $r = 3$, $a(E, X) = \frac13$ and every other exceptional divisor has $a(F, X) \ge 1$, so $X$ is terminal of index $3$ with $d(X) = 1$. For $r = 2$, $a(E, X) = 1$, so $X$ is terminal and Gorenstein, $K_X$ is Cartier because $1 + 1 + 1 + 1$ is even, and $d(X) = 0$, as Lemma 8.4.9 predicts. For $r = 4$, $a(E, X) = 0$, so $X$ is canonical and not terminal, and $d(X) = 1$.

**Example 10.2.8 (a flip of type $(1, 2)$).** Let $\mathbb{C}^*$ act on $\mathbb{C}^5$ with weights $(3, 1, -1, -1, -1)$ on the coordinates $(x_1, x_2, y_1, y_2, y_3)$. The quotient $X$ of the locus $(x_1, x_2) \ne 0$ is the total space of $\mathcal{O}(-1)^{\oplus 3}$ over the weighted line $A = \mathbb{P}(3, 1)$, and the quotient $X^+$ of the locus $(y_1, y_2, y_3) \ne 0$ is the total space of $\mathcal{O}_{\mathbb{P}^2}(-3) \oplus \mathcal{O}_{\mathbb{P}^2}(-1)$, a smooth 4-fold with $A^+ = \mathbb{P}^2$. The sum of the positive weights is $4$ and the sum of the absolute values of the negative weights is $3$, so, as in Example 10.2.6, $K_X$ is negative on $A$ and $X \dashrightarrow X^+$ is a $K$-flip, of type $(1, 2)$. The point $x_2 = 0$ of $A$ has stabilizer $\mu_3$, acting on $(x_2, y_1, y_2, y_3)$ by $\frac13(1, 2, 2, 2)$; the ages of its nontrivial elements are $\frac73$ and $\frac53$, both greater than $1$, so $X$ is terminal (Reid-Tai criterion), and the toric divisor of weight $\frac13(2, 1, 1, 1)$ has discrepancy $\frac53 - 1 = \frac23$, so $d(X) \ge 1$. On the other side $d(X^+) = 0$, and Lemma 10.2.3 is visible: the blow-up of $A^+$ gives $E_0$ with $a(E_0, X^+) = 1$ and $a(E_0, X) < 1$.

### Proof

*Lemma 10.2.2.* This is KMM87, Lemma 5-1-17: for the flip of an extremal ray of a $\mathbb{Q}$-factorial klt variety of dimension $n$, $\dim A + \dim A^+ \ge n - 1$. In dimension 4 both loci have dimension at most $2$, because $f$ and $f^+$ are small, and at least $1$, because they are nonempty and contracted. The inequality excludes the type $(1, 1)$.

*Lemma 10.2.3.* By Corollary 8.1.20, $X^+$ is canonical, so $d(X^+)$ is finite by Lemma 8.4.9. Let $E$ be an exceptional divisor over $X^+$ with $a(E, X^+) < 1$. Since $f$ and $f^+$ are small, $X$ and $X^+$ have the same prime divisors, so $E$ is exceptional over $X$ as well, and $a(E, X) \le a(E, X^+) < 1$ by Lemma 8.1.19. So the divisors counted by $d(X^+)$ are among those counted by $d(X)$, and $d(X^+) \le d(X)$.

Let $F$ be an irreducible component of $A^+$ of dimension $n - 2$, with generic point $\zeta$. Suppose that $X^+$ is singular at $\zeta$. The local ring of $X^+$ at $\zeta$ is a canonical surface singularity, a Du Val point, and the argument of Lemma 8.4.10, which only uses the localization at the generic point of a codimension 2 subvariety, gives a divisor $E$ over $X^+$ with centre $F$ and $a(E, X^+) = 0$. The centre of $E$ on $X^+$ lies in $A^+$, so Lemma 8.1.19 gives $a(E, X) < 0$, against the hypothesis that $X$ is canonical. So $X^+$ is smooth at $\zeta$. Let $U \subset X^+$ be an open set meeting $F$ on which $X^+$ and $F$ are smooth, and let $E_0$ be the exceptional divisor of the blow-up of $U$ along $F \cap U$. By Proposition P8.13.4 and Corollary 4.1.15, $a(E_0, X^+) = 2 - 1 = 1$. Its centre on $X^+$ is $F \subset A^+$, so by Lemma 8.1.19, $0 \le a(E_0, X) < 1$, and $E_0$ is exceptional over $X$. So $E_0$ is counted by $d(X)$ and not by $d(X^+)$, and the injection of the first paragraph misses it: $d(X^+) \le d(X) - 1$.

*Lemma 10.2.4.* Projective schemes with closed subschemes are triangulable compatibly with the subschemes, so all the pairs below are good pairs and $H_*(W, B) \cong \tilde H_*(W/B)$.

For part 1, put $B' = h^{-1}(B)$, so that $h(B') = B$ because $h$ is surjective. The induced map $W'/B' \to V/B$ is a bijection: it is the given homeomorphism $W' \setminus B' \to V \setminus B$ off the collapsed points, and it sends the point $B'$ to the point $B$. It is continuous, and a continuous bijection of compact Hausdorff spaces is a homeomorphism, so $H_{2k}(W', B') \cong H_{2k}(V, B)$, compatibly with $h_*$. The real dimension of $B'$ and of $B$ is at most $2k - 2$, so $H_{2k}(B') = H_{2k}(B) = 0$, and the exact sequences of the pairs give injections $H_{2k}(W') \hookrightarrow H_{2k}(W', B')$ and $H_{2k}(V) \hookrightarrow H_{2k}(V, B)$. In the commutative square
$$H_{2k}(W') \xrightarrow{\ h_*\ } H_{2k}(V) \hookrightarrow H_{2k}(V, B), \qquad H_{2k}(W') \hookrightarrow H_{2k}(W', B') \xrightarrow{\ \cong\ } H_{2k}(V, B),$$
the second composite is injective, so $h_*$ is injective. For a closed subvariety $S \subset W'$ of dimension $k$, $h_*[S] = \deg(S / h(S)) [h(S)]$ if $\dim h(S) = k$ and $h_*[S] = 0$ otherwise (Ful98, Chapter 19), so $h_*$ maps the span of algebraic classes of $W'$ injectively into the span of algebraic classes of $V$, and $r_k(W') \le r_k(V)$.

For part 2, let $S' \subset V$ be a closed subvariety of dimension $k$. Since $g$ is surjective, some irreducible component $G$ of $g^{-1}(S')$ dominates $S'$. Cutting $G$ by $\dim G - k$ general hyperplane sections of a projective embedding gives a closed subvariety $S \subset G$ of dimension $k$ that still dominates $S'$, so $g_*[S] = \deg(S/S') [S']$ with $\deg(S/S') \ge 1$. So $g_*$ maps the span $\Lambda_W$ of algebraic classes of $W$ onto the span $\Lambda_V$ of those of $V$, and $r_k(V) \le r_k(W)$. If $T \subset W$ has dimension $k$ and $\dim g(T) < k$, then $g_*[T] = 0$, while $[T] \ne 0$: for an ample divisor $H$ on $W$, the degree $\int_{[T]} c_1(H)^k = H^k \cdot T > 0$. So $g_*$ has a nonzero kernel on $\Lambda_W$ and $r_k(V) = \dim g_* \Lambda_W \le r_k(W) - 1$.

*Theorem 10.2.5.* Every $X_i$ is a projective $\mathbb{Q}$-factorial canonical 4-fold, by Corollary 8.1.20 and the $\mathbb{Q}$-factoriality of flips of extremal rays (Volume 8), and $d(X_0) < \infty$ by Lemma 8.4.9. By Lemma 10.2.3, $d(X_{i+1}) \le d(X_i)$ for every $i$, with strict inequality at a flip of type $(1, 2)$ or $(2, 2)$, where $A_i^+$ has a component of dimension $2 = n - 2$. So there are at most $d(X_0)$ such flips, and after them every flip has type $(2, 1)$ by Lemma 10.2.2. At such a flip apply Lemma 10.2.4 with $k = 2$, $V = Y_i$ and $B = P_i$, which has dimension at most $\dim A_i^+ = 1$. Part 1 with $h = f_i^+$, which is an isomorphism over $Y_i \setminus P_i$ with $h^{-1}(P_i) = A_i^+$ of dimension $1$, gives $r_2(X_{i+1}) \le r_2(Y_i)$. Part 2 with $g = f_i$ and $T$ a $2$-dimensional component of $A_i$, which $f_i$ maps to $P_i$ of dimension at most $1$, gives $r_2(Y_i) \le r_2(X_i) - 1$. So $r_2(X_{i+1}) \le r_2(X_i) - 1$, and since $r_2(X_i) \le \dim H_4(X_i; \mathbb{Q}) < \infty$, the flips of type $(2, 1)$ that follow the last flip of the other types are at most $r_2$ of the variety at which they start in number. The sequence is finite.

### Exercises

1. (A) Compute $d(X)$ for $X = \mathbb{C}^4 / \frac15(1, 1, 1, 2)$ from the weighted blow-up with weights $\frac15(1, 1, 1, 2)$, checking first that this blow-up has only terminal quotient singularities in its charts.
2. (A) In Example 10.2.6 compute $H_*(X; \mathbb{Q})$, $H_*(X^+; \mathbb{Q})$ and $H_*(Y; \mathbb{Q})$, and check part 1 of Lemma 10.2.4 for $h = f^+$ and $k = 2$.
3. (B) Show that the flip of $\mathbb{C}^*$ acting on $\mathbb{C}^5$ with weights $(1, 1, 1, -1, -2)$ has type $(2, 1)$, find the singular point of $X^+$, and compute $d(X)$ and $d(X^+)$.
4. (B) In Example 10.2.8 show that the divisor of weight $\frac13(2, 1, 1, 1)$ is the only toric exceptional divisor over $X$ with discrepancy less than $1$, and identify the divisor $E_0$ of Lemma 10.2.3 in the toric fan of $X^+$.
5. (B) In Example 10.2.6 let $E$ be the exceptional divisor of the blow-up of $X^+$ along $A^+$. Show that $a(E, X^+) = 2$ and $1 \le a(E, X) < 2$, and explain why the argument of Lemma 10.2.3 gives no drop of the difficulty when the flipped locus has dimension $n - 3$.
6. (C) Show that part 1 of Lemma 10.2.4 fails when $\dim h^{-1}(B) = k$: take $h \colon \operatorname{Bl}_p \mathbb{P}^2 \to \mathbb{P}^2$, $B = \{p\}$ and $k = 1$, and compute the kernel of $h_*$ on $H_2$. Then find where the projectivity of $V$ is used in the proof of part 2.

### Lean

Nothing in this section is in the library. The termination statements for terminal and canonical 4-folds of Volume 8 are not formalized either.

### Notes and history

Kawamata, Matsuda and Matsuki proved the termination of flips of terminal 4-folds in KMM87, Section 5-1, with the difficulty and the classification of the types of 4-fold flips, and Matsuki proved the termination of 4-fold flops (Mat91) with the cycle class argument. Fujino extended the result to canonical 4-folds and to pairs (Fuj04); the addendum Fuj05 corrects the class of boundaries, as recalled after Theorem 10.2.5. The argument with $r_2$ is the one of Fuj04, Lemma 10, where $A_2$ classes are taken in Borel-Moore homology; Lemma 10.2.4 is the projective form used again in Section 2. The flip of Example 10.2.6 is the simplest toric flip in dimension 4, and the quotients in Example 10.2.7 are the first cases of Reid's classification of terminal cyclic quotients, which in dimension 4 is not complete.
