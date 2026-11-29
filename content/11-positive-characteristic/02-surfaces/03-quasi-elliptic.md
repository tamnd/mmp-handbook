---
title: A quasi-elliptic surface in characteristic 3
nodes: []
sources: [BM77, Tan18, Lip69]
reads_with: [BM77:main]
requires: [P5.10, P5.11, P5.12, 2.5]
level: advanced
kind: theorem
status: drafted
drafted_by: writer@claude-opus-5-5
reviewed_by: []
---
## A quasi-elliptic surface in characteristic 3

### Statement

Let $k$ be an algebraically closed field of characteristic $p > 0$. Over $\mathbb{C}$ a fibration of a smooth surface onto a curve has smooth general fibre, by generic smoothness. In characteristic $p$ this fails, and Theorem 11.2.13, part 2, has a class of fibrations with no complex analogue.

**Definition 11.2.20 (quasi-elliptic fibrations).** A *quasi-elliptic fibration* is a morphism $f \colon S \to B$ from a smooth projective surface onto a smooth projective curve, with $f_* \mathcal{O}_S = \mathcal{O}_B$, whose general fibre is an integral rational curve of arithmetic genus $1$ with one cusp. A *quasi-elliptic surface* is a surface with a quasi-elliptic fibration.

The generic fibre $S_\eta$ of a quasi-elliptic fibration is a regular curve over the function field $K = k(B)$, because $S$ is regular. It is not smooth over $K$, because its base change to $\bar K$ has a cusp. Tate's theorem on the change of genus restricts the characteristic.

**Theorem 11.2.21 (Tate; cited).** Let $K$ be a field of characteristic $p > 0$ and $C$ a regular, proper, geometrically integral curve over $K$. Let $C'$ be the normalization of $C \otimes_K \bar K$. Then $p_a(C) - p_a(C')$ is divisible by $\frac{p - 1}{2}$ when $p$ is odd.

Lean: not yet in Lean.

**Corollary 11.2.22 (quasi-elliptic fibrations need $p \in \{2, 3\}$).** If a quasi-elliptic fibration exists over $k$, then $p = 2$ or $p = 3$.

Lean: not yet in Lean.

**Proposition 11.2.23 (the family $y^2 = x^3 + t$).** Let $p = 3$ and let $V \subset \mathbb{A}^3$ be the surface $y^2 = x^3 + t$, with the projection $f \colon V \to \mathbb{A}^1$, $(x, y, t) \mapsto t$.

1. $V$ is smooth, and $V \cong \mathbb{A}^2$ with coordinates $x$ and $y$.
2. For every $t_0 \in k$ the fibre $f^{-1}(t_0)$ is a cuspidal cubic, with its only singular point at $(x, y) = (-t_0^{1/3}, 0)$.
3. The generic fibre is a regular curve over $k(t)$, and it is not smooth over $k(t)$.
4. The singular points of the fibres form the curve $\Gamma = \{ y = 0, \, x^3 = -t \}$, and $f|_\Gamma \colon \Gamma \to \mathbb{A}^1$ is purely inseparable of degree $3$.

Lean: not yet in Lean.

The projective model comes from a pencil of plane cubics with one base point. The next lemma resolves such a pencil in general.

**Lemma 11.2.24 (resolving a pencil with one base point).** Let $S$ be a smooth projective surface, $D$ a divisor with $N = D^2 > 0$, and $\Lambda \subseteq |D|$ a pencil without fixed components whose base locus is one point $O$. Assume that some member $C_1$ of $\Lambda$ is smooth at $O$. Then there are points $p_1 = O$, $p_2, \ldots, p_N$ with the following properties. Each $p_{i + 1}$ lies on the exceptional curve $E_i$ of the blow-up of $p_i$ and not on the strict transform of $E_{i - 1}$. The composite $\pi \colon X \to S$ of the $N$ blow-ups has the following properties, with $E_i^{\mathrm{tot}}$ the total transform of $E_i$ on $X$ and $e_i$ its strict transform.

1. The pencil $\pi^* \Lambda - \sum_i E_i^{\mathrm{tot}}$ has no base points and defines a morphism $\varphi \colon X \to \mathbb{P}^1$ whose fibre class is $F = \pi^* D - \sum_i E_i^{\mathrm{tot}}$.
2. $e_i = E_i^{\mathrm{tot}} - E_{i + 1}^{\mathrm{tot}}$ for $i < N$ and $e_N = E_N$. The curves $e_1, \ldots, e_{N - 1}$ are $(-2)$-curves in one fibre of $\varphi$, forming a chain, and $e_N$ is a section of $\varphi$.
3. $K_X = \pi^* K_S + \sum_i E_i^{\mathrm{tot}}$.

Lean: not yet in Lean.

**Proposition 11.2.25 (a rational quasi-elliptic surface).** Let $p = 3$ and let $\Lambda$ be the pencil of plane cubics
$$C_{[\lambda : \mu]} = \{ \lambda (y^2 z - x^3) - \mu z^3 = 0 \}, \qquad [\lambda : \mu] \in \mathbb{P}^1.$$
Let $O = [0 : 1 : 0]$, and let $\pi \colon X \to \mathbb{P}^2$ and $\varphi \colon X \to \mathbb{P}^1$ be as in Lemma 11.2.24 with $N = 9$.

1. The base locus of $\Lambda$ is $O$. Every $C_{[\lambda : \mu]}$ with $\lambda \neq 0$ is a cuspidal cubic, smooth at $O$, with its cusp at $[-(\mu / \lambda)^{1/3} : 0 : 1]$. The member $C_{[0 : 1]}$ is three times the line $L = \{ z = 0 \}$.
2. $\varphi$ is a quasi-elliptic fibration, and $X$ is a rational surface with $\rho(X) = 10$, $\chi(\mathcal{O}_X) = 1$ and $K_X = -F$.
3. The strict transform $\ell'$ of the line $\ell = \{ y = 0 \}$ is the curve of cusps of the fibres with $\lambda \neq 0$. It has $\ell' \cdot F = 3$, and $\varphi|_{\ell'} \colon \ell' \to \mathbb{P}^1$ is purely inseparable of degree $3$.
4. The fibre over $[0 : 1]$ is
$$F_\infty = 3L' + 2e_1 + 4e_2 + 6e_3 + 5e_4 + 4e_5 + 3e_6 + 2e_7 + e_8,$$
with $L'$ the strict transform of $L$. Its nine components are $(-2)$-curves, and its dual graph is the extended Dynkin diagram $\tilde E_8$. So it is a fibre of type $\mathrm{II}^*$.

Lean: not yet in Lean.

On the open set $\lambda \neq 0$, $z \neq 0$, with $\lambda = 1$ and $t = \mu$, the fibration is the family of Proposition 11.2.23.

### Proof in words

For Corollary 11.2.22, the general fibre of a quasi-elliptic fibration has arithmetic genus $1$ and geometric genus $0$. So the generic fibre changes genus by $1$ under base change to $\bar K$, and $\frac{p - 1}{2}$ divides $1$.

Proposition 11.2.23 is a computation with partial derivatives. In characteristic $3$ the derivative of $x^3$ is $0$, so the only condition for a singular point of a fibre is $y = 0$. Then $x^3 + t_0 = (x + t_0^{1/3})^3$ is a cube. The total space is smooth because the derivative in $t$ is $1$. The generic fibre is regular at its only non-smooth point, because the equation itself shows that the maximal ideal is principal.

For Lemma 11.2.24, blow up the base point. A member smooth at the base point loses one from its self-intersection. The new pencil has its base points on the new exceptional curve, at the point where $C_1$ meets it. After $N$ blow-ups the self-intersection is $0$, so two members are disjoint and there are no base points. The exceptional curves of the first $N - 1$ blow-ups become $(-2)$-curves in fibres, and the last one meets each fibre once.

Proposition 11.2.25 applies Lemma 11.2.24 to the pencil. The canonical class is $-3H + \sum_i E_i^{\mathrm{tot}} = -F$. The type of the fibre at infinity follows from the position of the line $L$, which is tangent to all members at $O$ to order $3$.

### Examples

**Example 11.2.26 (the curve of cusps is a Frobenius).** In Proposition 11.2.25 the line $\ell = \{ y = 0 \}$ does not pass through $O$, so $\ell' = \pi^* \ell$, $\ell'^2 = 1$ and $\ell' \cdot F = 3 H \cdot \ell = 3$. A point $[x : 0 : z]$ of $\ell$ lies on the member with $-\lambda x^3 - \mu z^3 = 0$, so $\varphi|_{\ell'}$ is $[x : z] \mapsto [\lambda : \mu] = [z^3 : -x^3]$. This is the Frobenius of $\mathbb{P}^1$ followed by an automorphism. Each fibre meets $\ell'$ in one point, its cusp, with multiplicity $3$. No section of $\varphi$ passes through the cusps. In the language of Section 1, the generic fibre $X_\eta$ is the regular curve of Example 11.2.11 over $k(t)$, and its non-smooth point is the generic point of $\ell'$, with residue field $k(t^{1/3})$.

**Example 11.2.27 (characteristic $2$).** Let $p = 2$ and $V = \{ y^2 = x^3 + t \} \subset \mathbb{A}^3$. The partial derivatives are $x^2$ in $x$, $0$ in $y$ and $1$ in $t$. So $V$ is smooth, and the fibre over $t_0$ is singular only at $(0, t_0^{1/2})$, where $y^2 + t_0 = (y + t_0^{1/2})^2$. In the coordinate $u = y + t_0^{1/2}$ the fibre is $u^2 = x^3$, a cusp. The curve of cusps is $\{ x = 0, \, y^2 = t \}$, purely inseparable of degree $2$ over the base. The pencil $\lambda(y^2 z + x^3) + \mu z^3$ has $O = [0 : 1 : 0]$ as its only base point, and Lemma 11.2.24 again gives a rational quasi-elliptic surface with $K_X = -F$ (Exercise 4). Here the curve of cusps is the line $\{ x = 0 \}$, which passes through $O$.

**Example 11.2.28 (the program on $X$).** On the surface $X$ of Proposition 11.2.25, $-K_X = F$ is nef, $K_X^2 = 0$, and $K_X \cdot C = -F \cdot C < 0$ exactly for the curves $C$ that are not in fibres. The section $e_9$ is a $(-1)$-curve, and its contraction is the first step of the program of Theorem 11.2.4. After it, the image of $e_8$ is a $(-1)$-curve, and so on. One run of the program contracts the images of $e_9, e_8, \ldots, e_1$ in this order and stops at the Mori fibre space $\mathbb{P}^2 \to \operatorname{Spec} k$. The quasi-elliptic structure plays no role in the program, as Example 11.2.19 with $n = 1$ suggests: $\kappa(X) = -\infty$. The numerical invariants agree with Noether's formula: $12 \chi(\mathcal{O}_X) = 12 = K_X^2 + e(X) = 0 + (3 + 9)$.

### Proof

*Corollary 11.2.22.* Let $f \colon S \to B$ be quasi-elliptic and $K = k(B)$. The generic fibre $C = S_\eta$ is regular, because its local rings are local rings of $S$. It is proper and geometrically integral, because the general fibre is integral and $f_* \mathcal{O}_S = \mathcal{O}_B$. Its arithmetic genus is the arithmetic genus $1$ of the general fibre. The normalization $C'$ of $C \otimes_K \bar K$ has genus $0$, because the general fibre is rational. By Theorem 11.2.21, if $p$ is odd, then $\frac{p - 1}{2}$ divides $1 - 0 = 1$, so $p = 3$. $\square$

*Proposition 11.2.23.* Part 1: the map $(x, y) \mapsto (x, y, y^2 - x^3)$ is an isomorphism $\mathbb{A}^2 \to V$. Part 2: the fibre over $t_0$ is the plane curve $g = y^2 - x^3 - t_0 = 0$, with $\partial g / \partial x = -3x^2 = 0$ and $\partial g / \partial y = 2y$. So a singular point has $y = 0$ and $x^3 = -t_0$. With $a = -t_0^{1/3}$ the equation is $y^2 = x^3 - a^3 = (x - a)^3$, and in the coordinate $u = x - a$ it is the cusp $y^2 = u^3$. The projective closure is smooth at infinity, as in Example 11.2.11.

Part 3: the generic fibre $C$ is the affine curve $y^2 = x^3 + t$ over $K = k(t)$, with its point at infinity, and the computation of Example 11.2.11 applies. The only point at which $C$ is not smooth over $K$ is the closed point $P$ with ideal $(y, x^3 + t)$. In $\mathcal{O}_{C, P}$ the equation gives $x^3 + t = y^2$, so the maximal ideal is $(y)$ and $C$ is regular at $P$. Over $K(t^{1/3})$ the curve acquires the cusp of part 2, so $C$ is not smooth.

Part 4: by part 2, the singular points of the fibres are the points of $V$ with $y = 0$ and $x^3 = -t$. Projection to $x$ identifies $\Gamma$ with $\mathbb{A}^1$, and $f|_\Gamma$ becomes $x \mapsto -x^3$. This is the Frobenius followed by $t \mapsto -t$, purely inseparable of degree $3$. $\square$

*Lemma 11.2.24.* Put $S_0 = S$, $\Lambda_0 = \Lambda$ and $C_1^{(0)} = C_1$. Suppose that after $i < N$ blow-ups the pencil $\Lambda_i = \pi_i^* \Lambda - \sum_{j \leq i} E_j^{\mathrm{tot}}$ on $S_i$ has no fixed components, that $D_i^2 = N - i$ for its class $D_i$, and that its member $C_1^{(i)}$ is the strict transform of $C_1$ and is smooth along $\pi_i^{-1}(O)$. This holds for $i = 0$. Two distinct members of $\Lambda_i$ have no common component and meet in $D_i^2 = N - i > 0$ points, counted with multiplicity. Away from $\pi_i^{-1}(O)$, $\pi_i$ is an isomorphism and there are no base points. So the base locus of $\Lambda_i$ is a nonempty subset of $C_1^{(i)} \cap \pi_i^{-1}(O)$. The strict transform of a curve germ that is smooth at $O$ meets $\pi_i^{-1}(O)$ in one point. For $i \geq 1$ this point lies on $E_i$, and the strict transform meets $E_i$ transversally there. Let $p_{i + 1}$ be this point, with $p_1 = O$. It is not on the strict transform of $E_{i - 1}$: the curve $C_1^{(i - 1)}$ meets $E_{i - 1}$ transversally at $p_i$, so its direction at $p_i$, which is $p_{i + 1}$, is not the direction of $E_{i - 1}$.

Every member of $\Lambda_i$ passes through $p_{i + 1}$. So on the blow-up $S_{i + 1}$ of $p_{i + 1}$ the pullback of every member minus $E_{i + 1}$ is effective, and $\Lambda_{i + 1}$ is a pencil. Its member $C_1^{(i + 1)} = \pi^* C_1^{(i)} - E_{i + 1}$ is the strict transform, because $C_1^{(i)}$ is smooth at $p_{i + 1}$. So $C_1^{(i + 1)}$ has no exceptional components, and $\Lambda_{i + 1}$ has no fixed components, since $\Lambda$ has none. Finally, $D_{i + 1}^2 = D_i^2 - 1$. By induction, after $N$ steps $D_N^2 = 0$. Two members of $\Lambda_N$ have no common component and intersection number $0$, so they are disjoint, and $\Lambda_N$ has no base points. This proves part 1.

For part 2, $p_{i + 1}$ lies on $E_i$ and not on the strict transform of $E_{i - 1}$, so the blow-up of $p_{i + 1}$ changes the strict transform of $E_i$ by $-E_{i + 1}$, and no later blow-up changes it again. This gives $e_i = E_i^{\mathrm{tot}} - E_{i + 1}^{\mathrm{tot}}$. The total transforms satisfy $(E_i^{\mathrm{tot}})^2 = -1$ and $E_i^{\mathrm{tot}} \cdot E_j^{\mathrm{tot}} = 0$ for $i \neq j$, and $\pi^* D \cdot E_i^{\mathrm{tot}} = 0$. So $e_i^2 = -2$, $e_i \cdot e_{i + 1} = 1$, $e_i \cdot e_j = 0$ for $|i - j| \geq 2$, $F \cdot e_i = 1 - 1 = 0$ for $i < N$ and $F \cdot e_N = 1$. The curves $e_1, \ldots, e_{N - 1}$ form a connected chain with $F \cdot e_i = 0$, so they lie in one fibre, and $e_N$ is a section. Part 3 is the formula for the canonical class of a blow-up, applied $N$ times. $\square$

*Proposition 11.2.25.* Part 1: the base locus is $\{ y^2 z - x^3 = 0 \} \cap \{ z^3 = 0 \} = \{ z = x = 0 \} = \{ O \}$. For $\lambda \neq 0$ the partial derivatives of $G = \lambda(y^2 z - x^3) - \mu z^3$ are $-3 \lambda x^2 = 0$, $2 \lambda y z$ and $\lambda y^2 - 3\mu z^2 = \lambda y^2$. So a singular point has $y = 0$, and then $G = 0$ gives $x^3 = -(\mu / \lambda) z^3$ with $z \neq 0$. This is the point of the statement, a cusp by Proposition 11.2.23, part 2. At $O$ the derivative in $z$ is $\lambda \neq 0$, so $C_{[\lambda : \mu]}$ is smooth at $O$ with tangent line $L$. The pencil has no fixed components, because $C_{[1 : 0]}$ is irreducible.

Part 2: Lemma 11.2.24 applies with $D = 3H$, $N = 9$ and $C_1 = C_{[1 : 0]}$. The fibres of $\varphi$ are the members of $\Lambda_9$, and for $\lambda \neq 0$ the member is the strict transform of $C_{[\lambda : \mu]}$. This strict transform is isomorphic to $C_{[\lambda : \mu]}$, because all blow-ups are at smooth points of it. So the general fibre is a cuspidal cubic, and $\varphi_* \mathcal{O}_X = \mathcal{O}_{\mathbb{P}^1}$ because the fibres are connected. $X$ is a blow-up of $\mathbb{P}^2$ at nine points, so it is rational, $\rho(X) = 10$ and $\chi(\mathcal{O}_X) = 1$. By Lemma 11.2.24, part 3, $K_X = -3\pi^* H + \sum_i E_i^{\mathrm{tot}} = -F$.

Part 3 is Example 11.2.26, with the cusps from part 1.

Part 4: the member $C_{[0 : 1]}$ is $3L$, so $F_\infty = 3\pi^* L - \sum_i E_i^{\mathrm{tot}}$. The line $L$ meets $C_1$ only at $O$, with multiplicity $3$, so it passes through $p_1, p_2, p_3$, transversally to $E_1$, $E_2$ and $E_3$ as $C_1$ does, and not through $p_4$. So $L' = \pi^* L - E_1^{\mathrm{tot}} - E_2^{\mathrm{tot}} - E_3^{\mathrm{tot}}$. By Lemma 11.2.24, part 2, $E_j^{\mathrm{tot}} = e_j + e_{j + 1} + \cdots + e_9$. Substitution gives
$$F_\infty = 3L' + 2 \sum_{j \leq 3} E_j^{\mathrm{tot}} - \sum_{j \geq 4} E_j^{\mathrm{tot}} = 3L' + 2e_1 + 4e_2 + 6e_3 + 5e_4 + 4e_5 + 3e_6 + 2e_7 + e_8,$$
and the coefficient of $e_9$ is $6 - 6 = 0$. Here $L'^2 = 1 - 3 = -2$, and $L' \cdot e_j = 0$ for $j \neq 3$ and $L' \cdot e_3 = 1$. With the chain $e_1, \ldots, e_8$ the dual graph is a chain of eight vertices with one more vertex attached to the third, which is $\tilde E_8$. The multiplicities $1, 2, \ldots, 6$ along the long arm, $4, 2$ on the other side and $3$ on the extra vertex are those of the fibre of type $\mathrm{II}^*$. $\square$

### Exercises

1. (A) Show that in characteristic $p \geq 5$ the family $y^2 = x^3 + t$ is an elliptic fibration over $\mathbb{A}^1 \setminus \{ 0 \}$, with discriminant a nonzero multiple of $t^2$.
2. (A) In Proposition 11.2.25 check that $F \cdot e_9 = 1$, $F \cdot L' = 0$ and $K_X \cdot e_i = 0$ for $i \leq 8$.
3. (B) Show that the generic fibre of Proposition 11.2.23 has arithmetic genus $1$ and that the normalization of its base change to $\overline{k(t)}$ is $\mathbb{P}^1$. Check Theorem 11.2.21 in this case.
4. (B) In Example 11.2.27 find the singular points of the members of the pencil, check that each member with $\lambda \neq 0$ is smooth at $O$, and conclude that Lemma 11.2.24 gives a rational quasi-elliptic surface with $K_X = -F$. Find the intersection number of the strict transform of $\{ x = 0 \}$ with $F$.
5. (B) Show that the members of the pencil of Proposition 11.2.25 meet the line $L$ only at $O$, and use this to justify that $L$ passes through $p_1$, $p_2$, $p_3$ and not through $p_4$.
6. (C) Use the additivity of the $\ell$-adic Euler characteristic to check $e(X) = 12$ for the surface of Proposition 11.2.25: the general fibre is homeomorphic to a sphere, so $e(X) = 2 \cdot 2 + (e(F_\infty) - 2)$. Compute $e(F_\infty)$ from part 4.

### Lean

None of the statements of this section is in Lean.

### Notes and history

Tate proved Theorem 11.2.21 in 1952, in his work on genus change in inseparable extensions of function fields. Bombieri and Mumford found quasi-elliptic fibrations as the new case of the classification and proved that they occur only in characteristic $2$ and $3$ (BM77). The surface of Proposition 11.2.25 is the simplest example. Every fibre is singular, so the generic smoothness of characteristic $0$ fails for it. In dimension $3$ the same phenomenon appears for Mori fibre spaces over curves: the generic fibre is a regular del Pezzo surface over the function field of the curve, and it can be non-normal after base change to the algebraic closure. This is one of the problems of the program in small characteristic, the subject of a later chapter.
