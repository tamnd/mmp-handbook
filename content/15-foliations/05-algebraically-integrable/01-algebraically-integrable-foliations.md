---
title: Algebraically integrable foliations and the moduli part
nodes: []
sources: [ACSS22, CS26, BHPV04a, Bru15]
reads_with: []
requires: [15.1, 15.3, 2.5, 12.1, P3.12]
level: research
kind: theorem
status: drafted
drafted_by: writer@claude-opus-5-5
reviewed_by: []
---
## Algebraically integrable foliations and the moduli part

### Statement

The ground field is $\mathbb{C}$. A foliation $\mathcal{F}$ on a normal variety $X$, its canonical divisor $K_{\mathcal{F}}$ and the invariance of a divisor are as in the chapter on foliations and $K_{\mathcal{F}}$. For a dominant rational map $\phi \colon X \dashrightarrow Z$ to a normal variety, defined on an open set $U \subseteq X$ whose complement has codimension at least two, the *foliation induced by $\phi$* has tangent sheaf the saturation in $T_X$ of the sheaf of vector fields on $U$ killed by $d\phi$. Its rank is $\dim X - \dim Z$, and its general leaves are the components of the general fibres of $\phi$.

**Definition 15.5.1 (algebraically integrable foliations).** A foliation $\mathcal{F}$ on a normal variety $X$ is *algebraically integrable* if it is induced by a dominant rational map $X \dashrightarrow Z$. A prime divisor $D$ of $X$ is *vertical* for a morphism $f \colon X \to Z$ if $f(D) \ne Z$, and *horizontal* otherwise. For a divisor $B$, $B^v$ and $B^h$ are its vertical and horizontal parts. For an equidimensional morphism $f \colon X \to Z$ onto a smooth variety $Z$, the *ramification divisor* of $f$ is
$$R(f) = \sum_P \left( f^* P - (f^* P)_{\mathrm{red}} \right),$$
the sum over the prime divisors $P$ of $Z$; only finitely many terms are nonzero.

Every algebraically integrable foliation is induced by an equidimensional morphism after a birational modification of $X$: resolve the indeterminacy of the map and flatten it. This is the reason the statements below are made for equidimensional morphisms.

**Proposition 15.5.2 (the canonical divisor of an equidimensional fibration).** Let $f \colon X \to Z$ be an equidimensional surjective morphism with connected fibres from a normal variety onto a smooth variety, and $\mathcal{F}$ the induced foliation. Then a prime divisor of $X$ is $\mathcal{F}$-invariant if and only if it is vertical, every vertical prime divisor maps onto a prime divisor of $Z$, and
$$K_{\mathcal{F}} = K_{X/Z} - R(f), \qquad K_{X/Z} = K_X - f^* K_Z.$$

Lean: not yet in Lean.

**Proposition 15.5.3 (the moduli part as a foliated canonical divisor).** Let $f \colon X \to Z$ be as in Proposition 15.5.2, and $B \ge 0$ a $\mathbb{Q}$-divisor on $X$ such that $(X, B)$ is log canonical and $f \colon (X, B) \to Z$ is an lc-trivial fibration (Definition 12.1.2). Suppose that there is a reduced divisor $\Sigma_Z$ on $Z$ with:

1. $B^v = (f^* \Sigma_Z)_{\mathrm{red}}$;
2. for every prime divisor $P \not\subseteq \Sigma_Z$, the divisor $f^* P$ is reduced and $(X, B + f^* P)$ is log canonical over the generic point of $P$.

Then the discriminant of $f$ is $B_Z = \Sigma_Z$, and for the moduli part $M_Z$ of Definition 12.1.4,
$$K_{\mathcal{F}} + B^h \sim_{\mathbb{Q}} f^* M_Z.$$

Lean: not yet in Lean.

These are the conditions in codimension one of Property $(*)$ of Ambro, Cascini, Shokurov and Spicer (ACSS22, Definition 2.13). Property $(*)$ asks in addition that $(Z, \Sigma_Z)$ be log smooth and that $(X, B + f^*(\Sigma - \Sigma_Z))$ be log canonical over every point $z \in Z$ for every reduced divisor $\Sigma \ge \Sigma_Z$ with $(Z, \Sigma)$ log smooth at $z$. Under Property $(*)$ the discriminant is $\Sigma_Z$ and $f$ is equidimensional outside $\Sigma_Z$ (ACSS22, Lemma 2.14).

**Theorem 15.5.4 (a model with nef moduli part; Ambro, Cascini, Shokurov and Spicer; cited).** Assume termination of log canonical flips in dimension $n$. Let $(X, B)$ be a log canonical pair of dimension $n$ with $B \ge 0$, and $f \colon X \to Z$ a projective contraction such that $K_X + B$ is nef over $Z$. Then there are a projective birational morphism $\alpha \colon Z' \to Z$, a log canonical pair $(Y, C)$ with a contraction $f' \colon Y \to Z'$ and a birational map $\beta \colon Y \dashrightarrow X$ over $Z$, such that $(X, B)$ and $(Y, C)$ are crepant over the generic point of $Z$ and the moduli part of $(Y / Z', C)$ is nef (ACSS22, Theorem 1.1).

Lean: not yet in Lean.

**Remark 15.5.5 (two proofs of the positivity of the moduli part).** For an lc-trivial fibration, Theorem 12.1.10 says that the moduli b-divisor is b-nef. Its proof goes through the semipositivity of direct images of relative canonical sheaves, which rests on the theory of variations of Hodge structure. The proof of Theorem 15.5.4 uses no Hodge theory. After a weak semistable reduction and the addition of a vertical divisor to $B$, the fibration satisfies Property $(*)$, and by Proposition 15.5.3 the moduli part pulls back to $K_{\mathcal{F}} + B^h$. If this divisor is not nef, the cone theorem for algebraically integrable foliations, Theorem 15.5.12 of the next section, gives a $(K_{\mathcal{F}} + B^h)$-negative rational curve tangent to $\mathcal{F}$, so contained in a fibre. A relative program over $Z$ removes these curves. Theorem 15.5.4 is conditional on termination, and in the lc-trivial case Theorem 12.1.10 is stronger: it gives a model on which the moduli part is nef without any conjecture.

### Proof in words

Proposition 15.5.2 is the computation of Lemma 15.4.7 of the previous chapter, in arbitrary relative dimension. At the generic point of a vertical divisor $D$ over a prime divisor $P$ of $Z$, the morphism is, in suitable analytic coordinates, $(x_1, \dots, x_n) \mapsto (x_1^m, x_2, \dots, x_k)$, and the determinant of $df$ on the normal sheaf vanishes to order $m - 1$ along $D$.

Proposition 15.5.3 compares two corrections to $K_{X/Z}$. The foliation subtracts the non-reduced part $R(f)$ of the fibres over divisors. The discriminant of the lc-trivial fibration adds back $\Sigma_Z$, and under the hypotheses $f^* \Sigma_Z = R(f) + B^v$. So $K_{\mathcal{F}} + B^h$ and $K_X + B - f^*(K_Z + B_Z)$ are the same divisor.

### Examples

**Example 15.5.6 (an elliptic surface with semistable fibres).** Let $f \colon S \to C$ be a relatively minimal elliptic surface whose singular fibres are all of type $I_n$, $n \ge 1$, and $\mathcal{F}$ the foliation by the fibres. The fibres are reduced, so Proposition 15.5.2 gives $K_{\mathcal{F}} = K_S - f^* K_C$, and Kodaira's formula, Theorem 2.5.6, with no multiple fibres gives $K_{\mathcal{F}} = f^* L$ with $\deg L = \chi(\mathcal{O}_S)$. A fibre of type $I_n$ is a nodal curve, so $(S, f^* P)$ is log canonical for every point $P$, and Proposition 15.5.3 applies with $B = 0$ and $\Sigma_Z = 0$: $B_C = 0$ and $M_C = L$. Noether's formula with $K_S^2 = 0$ gives $12 \chi(\mathcal{O}_S) = e(S)$, and $e(S) = \sum_P e(f^* P) = \sum n$ (BHPV04a), so $\deg M_C = \sum n / 12$, the degree of the $j$-map divided by $12$.

**Example 15.5.7 (a multiple fibre).** Let $f \colon S \to C$ be a relatively minimal elliptic surface with a multiple fibre $f^* b = m F$, $F$ a smooth elliptic curve. The fibre contributes $(m - 1) F$ to $R(f)$, so $K_{\mathcal{F}} = K_S - f^* K_C - (m - 1) F$ near it. Kodaira's formula has the term $(m - 1) F$, and the two cancel. The foliation does not see the multiple fibre, while $K_S$ does. Proposition 15.5.3 does not apply with $B = 0$, since $f^* b$ is not reduced and $b$ would have to be outside $\Sigma_Z$. With $B = F$ and $\Sigma_Z = b$, $(S, F)$ is log canonical and $B_C = b$, while the formula of Proposition 15.5.3 reads $K_{\mathcal{F}} = f^* M_C$ near $F$.

**Example 15.5.8 (the projection of the plane from a point).** The radial foliation $\mathcal{F}$ of $\mathbb{P}^2$ centred at $p$ is induced by the projection $\mathbb{P}^2 \dashrightarrow \mathbb{P}^1$ from $p$, so it is algebraically integrable. On the blow-up $\sigma \colon \mathbb{F}_1 \to \mathbb{P}^2$ of $p$ it is induced by the $\mathbb{P}^1$-bundle $f \colon \mathbb{F}_1 \to \mathbb{P}^1$. Let $E$ be the exceptional curve and $\phi$ a fibre. Then $K_{\mathbb{F}_1} = -2E - 3\phi$, and Proposition 15.5.2 gives $K_{\mathcal{G}} = -2E - 3\phi + 2\phi = -2E - \phi$, with $K_{\mathcal{G}} \cdot \phi = -2$ and $K_{\mathcal{G}} \cdot E = 1$. Let $E'$ be a section disjoint from $E$, so $E' \sim E + \phi$, and $B = E + E'$. The pair $(\mathbb{F}_1, B)$ is log canonical, $K_{\mathbb{F}_1} + B = -2\phi = f^* K_{\mathbb{P}^1}$, all fibres are reduced, and $(\mathbb{F}_1, B + \phi)$ is snc, so Proposition 15.5.3 applies with $\Sigma_Z = 0$: $M_{\mathbb{P}^1} = 0$ and $K_{\mathcal{G}} + E + E' = 0$, as the direct computation also gives.

### Proof

*Proposition 15.5.2.* Both sides are Weil divisors on a normal variety, so it suffices to compare them at the generic point of every prime divisor $D$, where $X$ is smooth. The quotient $T_X / T_{\mathcal{F}}$ is torsion-free of rank $k = \dim Z$, and $df$ induces an injection $T_X / T_{\mathcal{F}} \to f^* T_Z$ of sheaves of rank $k$. So
$$c_1(T_X / T_{\mathcal{F}}) = -f^* K_Z - \sum_D c_D D,$$
where $c_D$ is the order of vanishing of $\det(df)$ along $D$.

If $D$ is horizontal, then $f$ is smooth at the general point of $D$, by generic smoothness (Theorem P3.12.12), and $c_D = 0$. If $D$ is vertical, then $\dim f(D) \ge \dim D - (\dim X - \dim Z) = \dim Z - 1$, since the fibres of $f$ have dimension $\dim X - \dim Z$. So $f(D)$ is a prime divisor $P$. Let $m$ be the multiplicity of $D$ in $f^* P$. By generic smoothness applied to $D \to P$, at a general point of $D$ there are analytic coordinates $t_1, \dots, t_k$ on $Z$ with $P = \{t_1 = 0\}$ and $x_1, \dots, x_n$ on $X$ with $D = \{x_1 = 0\}$, $t_1 \circ f = x_1^m$ after taking an $m$-th root of a unit, and $t_j \circ f = x_j$ for $2 \le j \le k$. Then $T_{\mathcal{F}}$ is spanned by $\partial_{x_{k+1}}, \dots, \partial_{x_n}$, and $\det(df) = m x_1^{m-1}$ on the classes of $\partial_{x_1}, \dots, \partial_{x_k}$. So $c_D = m - 1$, and $\sum_D c_D D = R(f)$. The formula follows from $-K_X = -K_{\mathcal{F}} + c_1(T_X / T_{\mathcal{F}})$.

At the general point of a vertical $D$, $T_D = \ker df = T_{\mathcal{F}}$ in the coordinates above, so $D$ is invariant. If a horizontal $D$ were invariant, then $T_D = T_{\mathcal{F}}$ would be killed by $df$ at the general point of $D$, and $f|_D$ would have rank $\dim D - \operatorname{rank} \mathcal{F} = \dim Z - 1$, so it would not be dominant. This contradicts the definition of horizontal.

*Proposition 15.5.3.* First the discriminant. Let $P$ be a prime divisor of $Z$, and $t_P$ as in Definition 12.1.4. If $P \subseteq \Sigma_Z$, every component of $f^* P$ has coefficient one in $B$, by the first hypothesis, so $B + t f^* P$ has a coefficient bigger than one for every $t > 0$, and $t_P = 0$. If $P \not\subseteq \Sigma_Z$, no component of $B$ lies over $P$, the divisor $f^* P$ is reduced, and $(X, B + f^* P)$ is log canonical over the generic point of $P$. So $t_P \ge 1$. Since $B + t f^* P$ has coefficient $t$ along the components of $f^* P$, $t_P \le 1$. So the coefficient of $P$ in $B_Z$ is $1$ for $P \subseteq \Sigma_Z$ and $0$ otherwise, and $B_Z = \Sigma_Z$.

Next the foliation. By the second hypothesis, $f^* P - (f^* P)_{\mathrm{red}} = 0$ for $P \not\subseteq \Sigma_Z$, so
$$R(f) = f^* \Sigma_Z - (f^* \Sigma_Z)_{\mathrm{red}} = f^* \Sigma_Z - B^v.$$
By Proposition 15.5.2 and Definition 12.1.4,
$$K_{\mathcal{F}} + B^h = K_X - f^* K_Z - f^* \Sigma_Z + B^v + B^h = K_X + B - f^*(K_Z + B_Z) \sim_{\mathbb{Q}} f^* M_Z.$$

### Exercises

1. (A) Show that the foliation of $\mathbb{P}^1 \times \mathbb{P}^1$ by the fibres of the first projection has $K_{\mathcal{F}} = -2 \phi_2$ for the class $\phi_2$ of a fibre of the second projection, and find $B$ with $K_{\mathcal{F}} + B^h \sim 0$ satisfying the hypotheses of Proposition 15.5.3.
2. (A) Let $f \colon S \to C$ be an elliptic surface with a fibre of type $II$, a cuspidal rational curve. Show that $f^* P$ is reduced and $(S, f^* P)$ is not log canonical, and compute the coefficient of $P$ in $B_C$.
3. (B) Let $f \colon S \to C$ be a relatively minimal elliptic surface with a fibre of type $I_0^*$. Compute $R(f)$ near the fibre, and show that the coefficient of $P$ in $B_C$ is $\frac12$. Explain which hypothesis of Proposition 15.5.3 fails, and why it cannot be repaired by adding the reduced fibre to $B$.
4. (B) Let $\sigma \colon Z' \to \mathbb{P}^2$ be the blow-up of a point $z$, $X = \mathbb{P}^1 \times \mathbb{P}^2$ with the projection $f \colon X \to \mathbb{P}^2$, and $X' = X \times_{\mathbb{P}^2} Z'$. Show that $f \circ \mathrm{pr}_1 \colon X' \to \mathbb{P}^2$ is not equidimensional, that $f' \colon X' \to Z'$ is, and compute $K_{\mathcal{F}'}$ for the foliation induced by $f'$ by Proposition 15.5.2.
5. (B) Let $A$ be an abelian surface, $E \subset A$ an elliptic curve, and $f \colon A \to A / E$ the quotient. Show that $K_{\mathcal{F}} = 0$ for the induced foliation, and that $M_{A/E} \sim_{\mathbb{Q}} 0$.
6. (C) Let $f \colon X \to Z$ be a smooth morphism of smooth projective varieties with $K_X \sim_{\mathbb{Q}} f^* L$ over $Z$, and $\mathcal{F}$ the induced foliation. Show that $K_{\mathcal{F}} \sim_{\mathbb{Q}} f^* M_Z$, and use Theorem 12.1.10 to show that $K_{\mathcal{F}}$ is nef.

### Lean

None of the statements of this section is in Lean. Proposition 15.5.2 needs the saturation of a subsheaf, the determinant of a map of torsion-free sheaves and the pullback of divisors under an equidimensional morphism.

### Notes and history

The idea of reading the moduli part of a fibration as the canonical divisor of the foliation by its fibres is due to Ambro, Cascini, Shokurov and Spicer (ACSS22), who prove Theorem 15.5.4 and recover the theorems of Ambro and of Kollár on the nefness of the moduli part without the use of variations of Hodge structure (ACSS22, Theorem 1.3). The survey of Cascini and Spicer (CS26) presents the algebraically integrable case as the part of the foliated program that is understood in every dimension. For foliations on surfaces induced by fibrations, the formula of Proposition 15.5.2 is in Brunella's book (Bru15).
