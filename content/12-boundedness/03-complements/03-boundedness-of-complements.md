---
title: Boundedness of complements
nodes: []
sources: [Bir19, BZ16, Sho92, Sho00, Pro01, KM98]
reads_with: [Bir19:1, Pro01:4, KM98:5]
requires: [4.2, 4.5, P7.8, 12.1, 12.2]
level: advanced
kind: theorem
status: drafted
drafted_by: writer@claude-opus-5-5
reviewed_by: []
---
## Boundedness of complements

### Statement

**Theorem 12.3.18 (boundedness of complements; Birkar; cited).** Let $d \geq 1$ and let $R \subseteq [0, 1]$ be a finite set of rational numbers with $0, 1 \in R$. There is an integer $n \geq 1$, depending only on $d$ and $R$, with the following property. Let $(X, B)$ be a projective lc pair of dimension $d$ such that $X$ is of Fano type, the coefficients of $B$ lie in $\Phi(R)$, and $-(K_X + B)$ is nef. Then $K_X + B$ has an $n$-complement $K_X + B^+$ with $B^+ \geq B$.

Lean: not yet in Lean.

This is Bir19, Theorem 1.7, in the case where the base is a point; the theorem there is relative over a base $Z$. By Lemma 12.3.3 the complement is also an $mn$-complement for every $m \geq 1$, so $n$ may be replaced by any multiple.

For a generalized pair $(X, B + M)$ in the sense of Definition 12.1.12, with $X$ projective, an *$n$-complement* of $K_X + B + M$ is a divisor $K_X + B^+ + M$ such that $(X, B^+ + M)$ is generalized lc, $n(K_X + B^+ + M) \sim 0$, and $nB^+ \geq n \lfloor B \rfloor + \lfloor (n+1) \{B\} \rfloor$.

**Theorem 12.3.19 (complements of generalized pairs; Birkar; cited).** Let $d, p \geq 1$ and let $R$ be as in Theorem 12.3.18. There is an integer $n \geq 1$ divisible by $p$, depending only on $d$, $p$ and $R$, with the following property. Let $(X, B + M)$ be a projective generalized lc pair of dimension $d$ with data $\varphi \colon X' \to X$ and $M'$, such that $X$ is of Fano type, the coefficients of $B$ lie in $\Phi(R)$, $pM'$ is Cartier, and $-(K_X + B + M)$ is nef. Then $K_X + B + M$ has an $n$-complement $K_X + B^+ + M$ with $B^+ \geq B$.

Lean: not yet in Lean.

This is Bir19, Theorem 1.10, again over a point. Generalized pairs enter because the base of an lc-trivial fibration is a generalized pair (Theorem 12.1.15), and Birkar's proof passes from $X$ to such bases.

**Theorem 12.3.20 (complements on surfaces; Shokurov; cited).** Let $(X, B)$ be a projective lc pair of dimension $2$ such that $X$ is of Fano type, $B$ has standard coefficients, and $-(K_X + B)$ is nef. If $(X, B)$ is not exceptional, then $K_X + B$ has an $n$-complement for some $n \in \{1, 2, 3, 4, 6\}$.

Lean: not yet in Lean.

This is the global case of Shokurov's theorem on complements on surfaces (Sho00); Pro01 gives a detailed proof. The theorem says nothing about exceptional pairs, which Shokurov and Prokhorov treat separately.

The proofs of these theorems construct a complement on a divisor $S$ of a suitable model and lift it to $X$. The following proposition is the simplest form of the lifting step.

**Proposition 12.3.21 (lifting a $1$-complement).** Let $X$ be a smooth projective variety of dimension at least $2$, $S \subseteq X$ a smooth prime divisor such that $-(K_X + S)$ is nef and big, and $G_S \in |-K_S|$ a divisor such that $(S, G_S)$ is lc. Then there is $G \in |-(K_X + S)|$ such that $S$ is not a component of $G$, $G|_S = G_S$, and $(X, S + G)$ is lc. So $K_X + S + G$ is a $1$-complement of $K_X + S$.

Lean: not yet in Lean.

### Proof in words

Birkar's proof of Theorem 12.3.18 is an induction on the dimension. One first reduces to the case where $X$ has a birational model with a divisor $S$ that is an lc place of a non-klt $\mathbb{Q}$-complement; if no such model exists, the pair is exceptional, and Birkar treats exceptional pairs by a separate argument that runs in the same induction as the boundedness of Fano varieties. On $S$ the pair given by adjunction has hyperstandard coefficients again, with a new finite set $R'$, so it has a bounded complement by induction, and that complement is lifted to $X$ by a vanishing theorem. Proposition 12.3.21 is this lifting step in its simplest form: Kawamata and Viehweg vanishing lifts the section, inversion of adjunction gives log canonicity near $S$, and the connectedness of the non-klt locus gives it away from $S$.

### Examples

**Example 12.3.22 (lifting from a line).** Let $X = \mathbb{P}^2$ and $S$ a line, so $-(K + S) = 2H$ is ample and $-K_S$ has degree $2$. For $G_S = p + q$ with $p \neq q$, the pair $(S, G_S)$ is lc, and its lifts are the conics $G$ with $G \cap S = \{p, q\}$ and $S \not\subseteq G$. Such a conic is smooth, or it is a union $M_1 + M_2$ of distinct lines with $p \in M_1$, $q \in M_2$ and $M_1 \cap M_2 \notin S$. In both cases $S + G$ is snc, so $(\mathbb{P}^2, S + G)$ is lc, as Proposition 12.3.21 says. For $G_S = 2p$ the pair $(S, 2p)$ is not lc, and a lift is a conic tangent to $S$ at $p$, or two lines through $p$, or a double line through $p$. Then $(\mathbb{P}^2, S + G)$ is not lc near $p$, in agreement with Theorem 4.5.26.

**Example 12.3.23 (coefficients that are not hyperstandard).** For $k \geq 2$ let
$$B_k = \Big(1 - \frac1k\Big) q_1 + \Big(\frac12 + \frac{1}{2k}\Big) (q_2 + q_3)$$
on $\mathbb{P}^1$. Then $\deg B_k = 2$, so a complement with $B^+ \geq B_k$ is $B_k$ itself, and an $n$-complement with $B^+ \geq B_k$ exists only if $k \mid n$. So no $n$ works for all $k$, and Theorem 12.3.18 fails for the set of coefficients $\{1 - \frac1k, \frac12 + \frac1{2k}\}$, which is not contained in $\Phi(R)$ for any finite $R$; it does not even satisfy the DCC, since $\frac12 + \frac1{2k}$ decreases to $\frac12$. The rounding condition 3 of Definition 12.3.2 does better: for $k \geq 4$, $\lfloor 3 (1 - \frac1k) \rfloor = 2$ and $\lfloor 3 (\frac12 + \frac1{2k}) \rfloor = 1$, so $B^+ = q_1 + \frac12 (q_2 + q_3)$ is a $2$-complement of $K + B_k$ for every $k \geq 4$, with $B^+ \not\geq B_k$.

**Example 12.3.24 (the base of a rational elliptic surface).** Let $f \colon S \to \mathbb{P}^1$ be the rational elliptic surface with twelve nodal fibres over $q_1, \dots, q_{12}$ of Example 12.1.28. Its base is the generalized pair $(\mathbb{P}^1, 0 + M)$ with $\deg M = 1$, and $M$ can be taken to be $\frac{1}{12} j^* (\infty) = \frac{1}{12} (q_1 + \dots + q_{12})$, since the $j$-map has simple poles at the $q_i$. Here $\mathbf{M}$ descends to $\mathbb{P}^1$, and $pM$ is Cartier for $p = 12$. Since $\deg(K + M) = -1$, the divisor $-(K + M)$ is nef. For a point $q$, the pair $(\mathbb{P}^1, q + M)$ is generalized lc, because $\mathbf{M}$ descends to $\mathbb{P}^1$ and $(\mathbb{P}^1, q)$ is lc, and
$$12 (K + q + M) = 12 K + 12 q + q_1 + \dots + q_{12}$$
has degree $0$, so it is linearly equivalent to $0$. So $K + q + M$ is a $12$-complement of $K + M$, with $12$ divisible by $p$ as in Theorem 12.3.19. On $S$ it corresponds to $K_S + F$ with $F = f^* q$: $K_S \sim -F$ on a rational elliptic surface, so $K_S + F \sim 0$, and $(S, F)$ is lc when $F$ is smooth or nodal, by Theorem 12.2.6.

### Proof

*Proof of Proposition 12.3.21.* By adjunction $(K_X + S)|_S = K_S$, so $-(K_X + S)|_S = -K_S$, and there is an exact sequence
$$0 \to \mathcal{O}_X(-K_X - 2S) \to \mathcal{O}_X(-K_X - S) \to \mathcal{O}_S(-K_S) \to 0.$$
Put $L = -2(K_X + S)$, a nef and big Cartier divisor. Then $-K_X - 2S = K_X + L$, so $H^1(X, \mathcal{O}_X(-K_X - 2S)) = 0$ by Corollary P7.8.19, part 2. Hence the restriction map $H^0(X, -K_X - S) \to H^0(S, -K_S)$ is surjective. Let $s$ be a section that restricts to a section defining $G_S$, and $G = \operatorname{div}(s)$. Since $s|_S \neq 0$, $S$ is not a component of $G$, and $G|_S = G_S$.

*Near $S$.* Since $X$ and $S$ are smooth, $\operatorname{Diff}_S(G) = G|_S = G_S$ by Proposition 4.5.4, part 3. By Theorem 4.5.26, $(X, S + G)$ is lc near $S$. For $0 \leq t < 1$, the pair $(S, tG_S)$ is klt: for every divisor $E$ over $S$, $a(E, S, tG_S) = t \, a(E, S, G_S) + (1 - t) \, a(E, S, 0)$, with $a(E, S, G_S) \geq -1$ and $a(E, S, 0) > -1$ because $S$ is smooth. So by Theorem 4.5.28, $(X, S + tG)$ is plt on a neighbourhood $U_t$ of $S$.

*Away from $S$.* Suppose that $(X, S + G)$ is not lc. Then there is a divisor $E$ over $X$ with $a(E, X, S + G) < -1$. Since $t \mapsto a(E, X, S + tG)$ is affine in $t$, there is $t < 1$ with $a(E, X, S + tG) < -1$. Then $E \neq S$, and $E$ is not a divisor over $U_t$ because $(U_t, S + tG)$ is plt, so the centre $c_X(E)$ does not meet $U_t$, and in particular does not meet $S$. Let $N \subseteq X$ be the non-klt locus of $(X, S + tG)$, the union of the centres of the divisors over $X$ with discrepancy at most $-1$. It is closed, $N \cap U_t = S$ because $(U_t, S + tG)$ is plt, and $N$ contains $c_X(E)$. So $N = S \sqcup (N \setminus U_t)$ is the disjoint union of two nonempty closed subsets, and $N$ is not connected. On the other hand $S + tG$ is effective and
$$-(K_X + S + tG) \sim_{\mathbb{Q}} (1 - t) \big( -(K_X + S) \big)$$
is nef and big, so $N$ is connected by the connectedness theorem of Kollár and Shokurov in its global form (KM98, Theorem 5.48, with the base a point). This is a contradiction, so $(X, S + G)$ is lc.

Finally $K_X + S + G \sim 0$, and condition 3 of Definition 12.3.2 for $B = S$ asks for $S + G \geq S$. So $K_X + S + G$ is a $1$-complement. $\square$

### Exercises

1. (A) Let $X = \mathbb{P}^2$ and $S$ a smooth conic. Show that $-(K + S) = H$, that the lifts of $G_S = p + q$ with $p \neq q$ are the line through $p$ and $q$, and that $(\mathbb{P}^2, S + G)$ is lc. Show that for $G_S = 2p$ the lift is the tangent line at $p$ and that the pair is not lc.
2. (A) Let $X = \mathbb{P}^1 \times \mathbb{P}^1$ with rulings $F_1, F_2$, and let $S$ be a curve of class $F_1$. Show that $-(K + S) = F_1 + 2F_2$ is ample, that the restriction $H^0(X, -K - S) \to H^0(S, -K_S)$ is surjective with kernel of dimension $3$, and describe the lifts of $G_S = p + q$.
3. (B) Let $X = \mathbb{P}^3$ with coordinates $x, y, z, w$, $S = \{w = 0\}$ and $G_S = \{y^2 z = x^3 + x^2 z\} \subseteq S$, a nodal cubic. Show that the lifts of $G_S$ are the cubic surfaces $G = \{y^2 z - x^3 - x^2 z + wQ = 0\}$ for quadrics $Q$, and that $(\mathbb{P}^3, S + G)$ is lc for all of them. Check this directly when $G$ is the cone over $G_S$ with vertex $[0 : 0 : 0 : 1]$, by blowing up the vertex.
4. (A) Show that in Theorem 12.3.18 with $d = 1$ and $R = \{0, 1\}$ the integers $n$ that work are exactly the multiples of $12$. Use Corollary 12.3.13 and that a curve of Fano type is $\mathbb{P}^1$.
5. (B) Let $B$ be a divisor on $\mathbb{P}^1$ with standard coefficients and $\deg B \leq 2$, and assume that $(\mathbb{P}^1, B)$ is not exceptional. Using Exercise 3 of Section 1, show that $K + B$ has a $1$- or a $2$-complement with $B^+ \geq B$. This is the analogue of Theorem 12.3.20 in dimension $1$.
6. (C) Extend Proposition 12.3.21 to $n$-complements: if $G_S \in |-nK_S|$ and $(S, \frac1n G_S)$ is lc, show that there is $G \in |-n(K_X + S)|$ with $G|_S = G_S$ such that $K_X + S + \frac1n G$ is an $n$-complement of $K_X + S$. Use that $-n(K_X + S) - S = K_X + (n + 1)(-(K_X + S))$.

### Lean

None of the statements of this section is in Lean. The existence of complements needs the minimal model program and the boundedness of Fano varieties, which are far from Mathlib.

### Notes and history

Shokurov conjectured the boundedness of complements in his work on log flips (Sho92) and proved it for surfaces (Sho00); Prokhorov and Shokurov developed the inductive approach in higher dimensions. Birkar proved Theorem 12.3.18 and Theorem 12.3.19 in Bir19, using generalized pairs (BZ16) as the natural setting of the induction, and used them with effective birationality for Fano varieties to prove the boundedness of Fano varieties with bounded singularities, the subject of Chapter 4.
