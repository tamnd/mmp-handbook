---
title: Elliptic fibrations and Kodaira's formula
nodes: []
sources: [Kod63, Mir89, Amb04, FM00]
reads_with: [Mir89:II, Mir89:IV, FM00:2]
requires: [2.1, 2.5, 4.2, 4.6, 10.1, 16.1]
level: advanced
kind: theorem
status: drafted
drafted_by: writer@claude-opus-5-5
reviewed_by: []
---
## Elliptic fibrations and Kodaira's formula

### Statement

In this section $k = \mathbb{C}$, as in Theorem 2.5.6. Let $f \colon S \to C$ be a relatively minimal elliptic fibration: $S$ is a smooth projective surface, $C$ a smooth projective curve, $f_* \mathcal{O}_S = \mathcal{O}_C$, the general fibre is a smooth curve of genus $1$, and no fibre contains a $(-1)$-curve. Let $b_1, \dots, b_r$ be the points with multiple fibres $f^* b_i = m_i F_i$, $m_i \geq 2$, and let $L_f$ be a divisor with $\mathcal{O}_C(L_f) \cong (R^1 f_* \mathcal{O}_S)^\vee$. By Theorem 2.5.6, $\deg L_f = \chi(\mathcal{O}_S)$.

**Proposition 12.1.21 (elliptic surfaces are lc-trivial).** Put $L = K_C + L_f + \sum_i (1 - \frac{1}{m_i}) b_i$. Then $f \colon (S, 0) \to C$ is an lc-trivial fibration with this $L$. Its discriminant $B_C$ is the discriminant part $B_B$ of Definition 10.1.21, its moduli part $M_C$ is the moduli part $M_B$ there, and the b-divisors $\mathbf{B}$ and $\mathbf{M}$ descend to $C$. Theorem 12.1.10 for $f$ is the inequality $\deg M_C \geq 0$ of Theorem 10.1.22, and Conjecture 12.1.11 holds for $f$.

Lean: not yet in Lean.

**Lemma 12.1.22 (fibres with snc support).** Let $P \in C$ and suppose that $f^* P = \sum_j n_j C_j$ has snc support. Then $t_P = 1 / \max_j n_j$, and the coefficient of $P$ in $B_C$ is $1 - 1/\max_j n_j$.

Lean: not yet in Lean.

The fibres of types $I_n$ with $n \geq 2$, $I_n^*$, $IV^*$, $III^*$ and $II^*$, and the multiple fibres $m I_n$ with $n \geq 2$, have snc support: their components are smooth rational curves that meet transversally, at most two through a point (Kod63; the pictures are in Mir89, Lecture I). The fibres of types $I_1$, $II$, $III$ and $IV$ do not.

The next theorem gives a family of elliptic surfaces with all fibres of additive type. It is quoted from Miranda's lectures.

**Theorem 12.1.23 (the fibrations $y^2 = x^3 + b$; cited).** Let $N \geq 1$ and let $b \in H^0(\mathbb{P}^1, \mathcal{O}(6N))$ be a nonzero binary form all of whose roots have multiplicity at most $5$. Let $W \subseteq \mathbb{P}(\mathcal{O} \oplus \mathcal{O}(-2N) \oplus \mathcal{O}(-3N))$ be the surface $y^2 z = x^3 + b z^3$, and $S \to W$ its minimal resolution. Then $W$ has only rational double points, the composite $f \colon S \to \mathbb{P}^1$ is a relatively minimal elliptic fibration with a section and with constant $j$-invariant $0$, $\chi(\mathcal{O}_S) = N$, and no fibre is multiple. The fibre over a root of $b$ of multiplicity $e = 1, 2, 3, 4, 5$ has Kodaira type $II$, $IV$, $I_0^*$, $IV^*$, $II^*$ respectively, and all other fibres are smooth.

Lean: not yet in Lean.

This is Miranda's description of Weierstrass fibrations with $a = 0$ (Mir89, Lectures II and III), together with the table of the fibre types by the orders of vanishing of $a$, $b$ and the discriminant $4a^3 + 27b^2$ (Mir89, Table IV.3.1, after Tate): here $a = 0$, the order of $b$ is $e$ and the order of the discriminant is $2e$.

**Proposition 12.1.24 (the canonical bundle formula for $y^2 = x^3 + b$).** In Theorem 12.1.23, let $e_P$ be the multiplicity of $P$ as a root of $b$, with $e_P = 0$ if $b(P) \neq 0$. Then
$$B_{\mathbb{P}^1} = \sum_P \frac{e_P}{6}\, P, \qquad \deg B_{\mathbb{P}^1} = N, \qquad \deg M_{\mathbb{P}^1} = 0, \qquad K_S \sim_{\mathbb{Q}} f^*(K_{\mathbb{P}^1} + B_{\mathbb{P}^1} + M_{\mathbb{P}^1}),$$
and $K_S \equiv (N - 2) F$ for a fibre $F$. The generalized pair $(\mathbb{P}^1, B_{\mathbb{P}^1} + M_{\mathbb{P}^1})$ of Theorem 12.1.15 is the klt pair $(\mathbb{P}^1, B_{\mathbb{P}^1})$ up to $\mathbb{Q}$-linear equivalence of its nef part.

Lean: not yet in Lean.

### Proof in words

For an elliptic surface with $B = 0$ the three conditions of an lc-trivial fibration are Kodaira's formula, the smoothness of $S$, and Lemma 12.1.3. The threshold $t_P$ of Definition 12.1.4 is then the log canonical threshold $c_P$ of the fibre used in Definition 10.1.21, so the two definitions of the discriminant agree, and the moduli parts agree because both are what is left of $L$. The base is a curve, so there are no higher models and everything descends. For a fibre with snc support the threshold is read off the largest multiplicity. For the surfaces $y^2 = x^3 + b$ the $j$-invariant is constant, so the moduli part has degree $0$, and the discriminant is computed from the fibre types: the coefficient of a root of multiplicity $e$ is $\frac{e}{6}$ for each of the five types.

### Examples

**Example 12.1.25 (the fibre of type $II^*$).** A fibre of type $II^*$ has nine components $C_1, \dots, C_9$, smooth rational curves with $C_i^2 = -2$, meeting transversally with the extended Dynkin diagram $\tilde{E}_8$ as dual graph: a chain $C_1 - C_2 - \cdots - C_8$ and $C_9$ attached to $C_6$ (Kod63). The multiplicities $n_i$ in $f^* P = \sum n_i C_i$ satisfy $f^* P \cdot C_i = 0$, that is, $2 n_i = \sum_{j \sim i} n_j$, the sum over the neighbours of $C_i$. The vector
$$(n_1, \dots, n_8; n_9) = (1, 2, 3, 4, 5, 6, 4, 2; 3)$$
satisfies these nine equations: $2 = 2$, $4 = 1 + 3$, $6 = 2 + 4$, $8 = 3 + 5$, $10 = 4 + 6$, $12 = 5 + 4 + 3$, $8 = 6 + 2$, $4 = 4$ and $6 = 6$. By Zariski's lemma (Lemma 2.1.3) the solutions are the multiples of one vector, and the fibre is not multiple because $C_1$ has multiplicity $1$, so this is $f^* P$. The support is snc, so Lemma 12.1.22 gives
$$t_P = \tfrac16, \qquad 1 - t_P = \tfrac56,$$
the entry for $II^*$ in Theorem 10.1.22. The threshold is computed by the component $C_6$ of multiplicity $6$. For a fibre of type $II$, a cuspidal curve, the same number $\frac56$ is the threshold itself, computed in Example 4.6.7, and the coefficient is $1 - \frac56 = \frac16$. The coefficients $\frac16$ and $\frac56$ of the types $II$ and $II^*$ add up to $1$.

**Example 12.1.26 (a rational surface with fibres $II^*$ and $II$).** Take $N = 1$ and $b = t^5 s$ in the coordinates $[t : s]$ of $\mathbb{P}^1$. The roots are $0 = [0 : 1]$ with $e = 5$ and $\infty = [1 : 0]$ with $e = 1$, so the fibres are of type $II^*$ over $0$ and $II$ over $\infty$, with Euler numbers $10 + 2 = 12 = 12 \chi(\mathcal{O}_S)$, as Noether's formula requires. Proposition 12.1.24 gives
$$B_{\mathbb{P}^1} = \tfrac56 [0] + \tfrac16 [\infty], \qquad \deg(K_{\mathbb{P}^1} + B_{\mathbb{P}^1} + M_{\mathbb{P}^1}) = -2 + 1 + 0 = -1,$$
so $K_S \equiv -F$: the surface is a rational elliptic surface. The base pair $(\mathbb{P}^1, \frac56 [0] + \frac16 [\infty])$ is klt with $-(K + B)$ of degree $1$.

**Example 12.1.27 (an elliptic K3 surface).** Take $N = 2$ and $b = t^5 s^5 (t^2 - s^2)$, of degree $12$. The roots are $0$ and $\infty$ with $e = 5$ and $\pm 1$ with $e = 1$. So $S$ has two fibres of type $II^*$ and two of type $II$, with Euler numbers $10 + 10 + 2 + 2 = 24$, and
$$B_{\mathbb{P}^1} = \tfrac56 [0] + \tfrac56 [\infty] + \tfrac16 [1] + \tfrac16 [-1], \qquad \deg(K_{\mathbb{P}^1} + B_{\mathbb{P}^1} + M_{\mathbb{P}^1}) = -2 + 2 + 0 = 0.$$
So $K_S \equiv 0$ and $\chi(\mathcal{O}_S) = 2$, and $S$ is a K3 surface. The base is a klt pair with $K + B \equiv 0$ and coefficients in the finite set $\{\frac16, \frac56\}$, an instance of the global ACC of Chapter 2.

**Example 12.1.28 (twelve nodal fibres).** For the rational elliptic surface of Example 16.1.6 the twelve singular fibres are nodal curves, of type $I_1$. A nodal curve on a smooth surface has threshold $1$: after one blow-up of the node the strict transform meets the exceptional curve $E$ transversally in two points, $E$ has log discrepancy $2$ and multiplicity $2$ in the pullback, and the support is snc. So $B_{\mathbb{P}^1} = 0$. The surface is rational, so $\chi(\mathcal{O}_S) = 1$ and $\deg L = -2 + 1 = -1$. Then $\deg M_{\mathbb{P}^1} = \deg L - \deg K_{\mathbb{P}^1} - \deg B_{\mathbb{P}^1} = -1 + 2 - 0 = 1$. The $j$-map has a pole of order $1$ at each of the twelve fibres of type $I_1$, so $\deg J = 12$ and $\deg M_{\mathbb{P}^1} = \deg J / 12$, as Theorem 10.1.22 says. Here the moduli part is not $\mathbb{Q}$-linearly trivial, and the base is the generalized pair $(\mathbb{P}^1, 0 + M)$ with $\deg M = 1$. The two rational elliptic surfaces of Example 12.1.26 and this example have the same $L$ of degree $-1$, split as $B + M$ in the two extreme ways.

### Proof

*Proof of Proposition 12.1.21.* The surface $S$ is smooth, so $(S, 0)$ is lc, and condition 1 of Definition 12.1.2 holds. Since $f^* b_i = m_i F_i$, the divisor $(m_i - 1) F_i$ equals $(1 - \frac{1}{m_i}) f^* b_i$ as a $\mathbb{Q}$-divisor, so Theorem 2.5.6 gives
$$K_S \sim f^*(K_C + L_f) + \sum_i (m_i - 1) F_i \sim_{\mathbb{Q}} f^* L,$$
which is condition 2. The boundary is $0$, so Lemma 12.1.3 gives condition 3. For $P \in C$ the pair $(S, t f^* P)$ has an effective boundary for $t \geq 0$, so sub-lc means lc, and $t_P$ is the largest $t$ with $(S, t f^* P)$ lc over a neighbourhood of $P$. This is the threshold $c_P$ of Definition 10.1.21. So $B_C = \sum_P (1 - c_P) P = B_B$, and
$$M_C = L - K_C - B_C = L_f + \sum_i \Big(1 - \frac{1}{m_i}\Big) b_i - B_B,$$
which is $M_B$ of Definition 10.1.21. A model of $C$ is a normal curve with a proper birational morphism to $C$, hence isomorphic to $C$, so every b-divisor on $C$ is determined by its trace on $C$ and descends to $C$. A divisor on a curve is nef if and only if its degree is nonnegative, so Theorem 12.1.10 says $\deg M_C \geq 0$, which is part of Theorem 10.1.22. The same theorem gives $12 M_C \sim_{\mathbb{Q}} J^* \mathcal{O}_{\mathbb{P}^1}(1)$, which is semiample, so Conjecture 12.1.11 holds for $f$. $\square$

*Proof of Lemma 12.1.22.* Over a neighbourhood of $P$ the divisor $t f^* P = \sum_j t n_j C_j$ has snc support, and the boundary of the pair $(S, t f^* P)$ is effective. By Corollary 4.2.13 the pair is lc there if and only if $t n_j \leq 1$ for every $j$. So $t_P = \min_j 1/n_j = 1/\max_j n_j$, and the coefficient is $1 - t_P$. $\square$

*Proof of Proposition 12.1.24.* By Theorem 12.1.23 there are no multiple fibres and $\deg L_f = \chi(\mathcal{O}_S) = N$. By Proposition 12.1.21 the coefficient of $P$ in $B_{\mathbb{P}^1}$ is the entry of the table of Theorem 10.1.22 for the type of the fibre over $P$. For $e_P = 1, 2, 3, 4, 5$ the types are $II$, $IV$, $I_0^*$, $IV^*$, $II^*$, and the entries are $\frac16, \frac13, \frac12, \frac23, \frac56$, that is, $\frac{e_P}{6}$; for $e_P = 0$ the fibre is smooth, of type $I_0$, with coefficient $0$. Since $b$ has degree $6N$, $\sum_P e_P = 6N$ and $\deg B_{\mathbb{P}^1} = N$. The $j$-invariant is constant, so the $j$-map $J$ has degree $0$ and $\deg M_{\mathbb{P}^1} = \deg J / 12 = 0$ by Theorem 10.1.22. As a check, $\deg M_{\mathbb{P}^1} = \deg L - \deg K_{\mathbb{P}^1} - \deg B_{\mathbb{P}^1} = (-2 + N) + 2 - N = 0$. The formula $K_S \sim_{\mathbb{Q}} f^*(K + B + M)$ is Definition 12.1.4, and $K + B + M$ has degree $N - 2$, so $K_S \equiv (N - 2) F$. Finally $M_{\mathbb{P}^1}$ has degree $0$, so $M_{\mathbb{P}^1} \sim_{\mathbb{Q}} 0$ on $\mathbb{P}^1$, and $(\mathbb{P}^1, B_{\mathbb{P}^1})$ is klt because its coefficients are at most $\frac56 < 1$. $\square$

### Exercises

1. (A) Take $N = 1$ and $b = t^2 s^2 (t - s)^2$. Find the fibre types, compute $B_{\mathbb{P}^1}$ and check $\deg B_{\mathbb{P}^1} = 1$ and the Euler number $12$.
2. (A) For $N = 1$, list the multisets of root multiplicities $\{e_P\}$ of a form $b$ of degree $6$ with all $e_P \leq 5$, and for each the discriminant $B_{\mathbb{P}^1}$. Which of the base pairs have a coefficient $\frac12$?
3. (B) Show that a fibre of type $III$, two smooth rational curves meeting at one point with contact order $2$, has threshold $\frac34$, by two blow-ups. Compare with the entry $\frac14$ of Theorem 10.1.22.
4. (B) Show that a fibre of type $IV$, three smooth rational curves through one point with distinct tangents, has threshold $\frac23$, and that a fibre of type $I_0^*$, with multiplicities $1, 1, 1, 1$ on four curves meeting a fifth curve of multiplicity $2$, has threshold $\frac12$.
5. (B) Let $f \colon S \to C$ be a relatively minimal elliptic fibration with a multiple fibre $m I_0$, that is, $f^* P = m F$ with $F$ a smooth elliptic curve. Show directly that $t_P = \frac1m$, and compute the contribution of $P$ to $B_C$ and to $M_C$ in Proposition 12.1.21.
6. (C) In Theorem 12.1.23 the quadratic twist replaces $y^2 = x^3 + b$ by $y^2 = x^3 + c^3 b$ for a form $c$; over a simple root of $c$ that is not a root of $b$ the twisted fibre has type $I_0^*$. Taking $b = t^5 s$ and $c = t s$, determine the new root multiplicities after the minimal model is restored (subtract $6$ from any multiplicity at least $6$), the fibre types, $N$, and $B_{\mathbb{P}^1}$, and check $\deg B_{\mathbb{P}^1} = N$.

### Lean

None of the statements of this section is in Lean. Mathlib has Weierstrass curves over a field and their $j$-invariant, but not elliptic surfaces or Kodaira's classification of fibres.

### Notes and history

Kodaira classified the singular fibres of elliptic surfaces and proved the canonical bundle formula (Kod63); the threshold form of the discriminant, with the table of Theorem 10.1.22, is due to Fujino and Mori (FM00), whose paper starts from this case. In Ambro's language (Amb04) a relatively minimal elliptic surface is the simplest lc-trivial fibration with a non-trivial moduli part, and it is the case where the b-semiampleness of Conjecture 12.1.11 is classical: $12 M$ is the pullback of a point by the $j$-map. Miranda's lectures (Mir89) are the reference for Weierstrass fibrations and for the table of fibre types by orders of vanishing.
