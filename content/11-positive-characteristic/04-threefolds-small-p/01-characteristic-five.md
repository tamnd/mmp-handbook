---
title: The 3-fold program in characteristic five
nodes: []
sources: [HW22, HW22b, HX15, Bir16, CTX15, Har98, Art77, Fed83, KM98]
reads_with: []
requires: [5.6, 8.3, 4.2, 1.5]
level: advanced
kind: theorem
status: drafted
drafted_by: writer@claude-opus-5-5
reviewed_by: []
---
## The 3-fold program in characteristic five

### Statement

Throughout, $k$ is an algebraically closed field of characteristic $p > 0$, and a 3-fold is a normal integral projective $k$-scheme of dimension $3$. The proof of the 3-fold program for $p > 5$, treated in the chapter before this one, constructs pl flips by lifting sections from the plt centre $S$ of a pl flipping contraction, and the lifting rests on the strong F-regularity of the surface pair $(S, \operatorname{Diff}_S(B))$. The bound $p > 5$ enters exactly there. This section explains why the bound is needed for that argument, through the rational double points of type $E_6$ and $E_8$, and states the theorem of Hacon and Witaszek that removes it for $p = 5$. Since a prime $p$ satisfies $p > 3$ if and only if $p \ge 5$, the 3-fold program for $p > 3$ is the union of the case $p > 5$ and the case $p = 5$.

**Definition 11.4.1 (standard coefficients).** The *standard set* is $\mathcal{S} = \{1 - \frac1m : m \ge 1 \text{ an integer}\} \cup \{1\}$. A divisor $B = \sum_j b_j B_j$ has *standard coefficients* if every $b_j$ lies in $\mathcal{S}$.

The set $\mathcal{S}$ is the set of coefficients that adjunction produces from a reduced boundary. If $(X, S)$ is a plt pair with $S$ a prime divisor and $X$ a surface or a 3-fold with tame quotient singularities along $S$, then $\operatorname{Diff}_S(0)$ has standard coefficients, as Example 11.4.8 computes in the basic case. The induction of Volume 8 and Volume 9 therefore works with pairs $(S, B)$ with $B$ standard.

**Theorem 11.4.2 (Hara, black box).** Let $(R, \mathfrak{m})$ be the local ring of a normal surface over $k$ at a closed point, with $p > 5$. If $\operatorname{Spec} R$ is klt, then $R$ is strongly F-regular. More generally, a klt surface pair $(S, B)$ with standard coefficients over $k$ with $p > 5$ is strongly F-regular (Har98; HX15).

Lean: not yet in Lean.

For $p \le 5$ the theorem fails already without boundary, and the next proposition shows it for the two rational double points that are responsible.

**Proposition 11.4.3 (the $E_6$ and $E_8$ singularities by characteristic).** Let $S = k[x, y, z]$, $\mathfrak{m} = (x, y, z)$, and put
$$f_6 = z^2 + x^3 + y^4, \qquad f_8 = z^2 + x^3 + y^5.$$

1. $S_\mathfrak{m}/(f_6)$ is F-split if and only if $p \ge 5$.
2. $S_\mathfrak{m}/(f_8)$ is F-split if and only if $p \ge 7$.

Lean: not yet in Lean.

By Artin's classification (Art77), $f_8 = 0$ is a rational double point of type $E_8$ in every characteristic, the form $E_8^0$ in characteristics $2$, $3$ and $5$, and $f_6 = 0$ is a rational double point of type $E_6$ in every characteristic $p \ge 3$, the form $E_6^0$ for $p = 3$. A rational double point is canonical, since its minimal resolution is crepant, so it is klt. A strongly F-regular ring is F-split. So in characteristic $5$ the canonical surface singularity $f_8 = 0$ is not strongly F-regular, and Theorem 11.4.2 is false for $p = 5$.

**Theorem 11.4.4 (Hacon and Witaszek, the surface input for $p = 5$, black box).** Let $p > 3$, let $g \colon S \to T$ be a projective birational morphism of normal surfaces over $k$, $t \in T$ a closed point, and $(S, B)$ a klt pair with standard coefficients such that $-(K_S + B)$ is $g$-ample. If, over a neighbourhood of $t$, $K_S + B$ has an $n$-complement $B^+$ in the sense of Definition 8.3.11 with $(S, B^+)$ klt and $n \in \{1, 2, 3, 4, 6\}$, then $(S, B)$ is relatively purely F-regular over a neighbourhood of $t$, in the sense of HW22. Flipping contractions whose plt centre carries such a complement have flips (HW22).

Lean: not yet in Lean.

The point of the theorem is that complements, which by Theorem 8.3.12 exist with $n \in \{1, 2, 3, 4, 6\}$, replace Hara's theorem: a klt complement of small index controls the Frobenius trace well enough when $p$ does not divide the index, and $p = 5$ divides none of $1, 2, 3, 4, 6$. Where the complement is only lc and not klt, Hacon and Witaszek use the relative program over $\mathbb{Q}$-factorial 3-folds of HW22b, which holds in every characteristic, to modify the contraction.

**Theorem 11.4.5 (the 3-fold program for $p \ge 5$, black box).** Let $p \ge 5$, and let $(X, \Delta)$ be a $\mathbb{Q}$-factorial klt 3-fold pair with $\Delta$ an $\mathbb{R}$-divisor, projective over a quasi-projective $k$-variety $Z$.

1. *The program.* The cone theorem and the contraction theorem hold for $(X, \Delta)$ over $Z$, flips of $(K_X + \Delta)$-negative extremal small contractions exist, and every $(K_X + \Delta)$-program over $Z$ with scaling of an ample divisor terminates, with a minimal model over $Z$ or a Mori fibre space over $Z$.
2. *Base point freeness.* If $K_X + \Delta$ is nef and big over $Z$ and $\Delta$ is a $\mathbb{Q}$-divisor, then $K_X + \Delta$ is semiample over $Z$.

For $p > 5$ this is the theorem of Hacon and Xu (HX15), Birkar (Bir16) and Cascini, Tanaka and Xu (CTX15), treated in the chapter before this one. For $p = 5$ it is the theorem of Hacon and Witaszek (HW22).

Lean: not yet in Lean.

**Lemma 11.4.6 (steps of the program keep the plurigenera).** Let $X$ be a $\mathbb{Q}$-factorial normal projective variety over $k$ and $\phi \colon X \dashrightarrow X'$ a step of a $K_X$-program: either a $K_X$-negative divisorial contraction $f \colon X \to X'$ of an extremal ray with $X'$ $\mathbb{Q}$-factorial, or a $K_X$-flip. Then for every $m \ge 1$ the push-forward of rational functions gives an isomorphism
$$H^0(X, \mathcal{O}_X(mK_X)) \cong H^0(X', \mathcal{O}_{X'}(mK_{X'})).$$

Lean: not yet in Lean.

**Corollary 11.4.7 (finite generation for 3-folds of general type, $p \ge 5$).** Let $X$ be a smooth projective 3-fold over $k$ with $p \ge 5$ and $K_X$ big. Then the canonical ring $R(X, K_X) = \bigoplus_{m \ge 0} H^0(X, mK_X)$ is a finitely generated $k$-algebra.

Lean: not yet in Lean.

### Proof in words

Hara's theorem is a classification: the klt surface singularities are the quotient singularities and their characteristic $p$ analogues, the rational double points among them, and for each type of dual graph a Fedder type computation decides strong F-regularity. The exceptional types $E_6$, $E_7$ and $E_8$ are the ones whose equations contain the primes $2$, $3$ and $5$ in their exponents, and Proposition 11.4.3 is the computation for two of them. The F-splitting of a hypersurface is decided by Fedder's criterion, Theorem 5.6.11, as a statement about one monomial of $f^{p-1}$, and the monomials of $f^{p-1}$ for a trinomial $f$ are counted by a small integer program.

The program of Hacon and Witaszek keeps the architecture of the case $p > 5$: the reduction of flips to pl flips (Volume 9), the lifting of sections from the plt centre $S$, and the cone and base point free theorems of Keel type. Only the input on $S$ changes. Instead of the strong F-regularity of every klt surface germ, which fails, they prove a relative F-regularity statement under the existence of a klt complement of index in $\{1, 2, 3, 4, 6\}$, Theorem 11.4.4, and they reach this situation through the relative program over $\mathbb{Q}$-factorial bases of HW22b.

Corollary 11.4.7 is the classical deduction: run the program, use that bigness excludes a Mori fibre space, apply base point freeness on the minimal model, and transport the sections back by Lemma 11.4.6. Nothing in the deduction depends on the characteristic once Theorem 11.4.5 is granted.

### Examples

**Example 11.4.8 (standard coefficients from a cyclic quotient).** Let $m \ge 2$ with $p \nmid m$, let $1 \le a < m$ with $\gcd(a, m) = 1$, and let $\mu_m$ act on $\mathbb{A}^2 = \operatorname{Spec} k[u, v]$ by $\zeta \cdot (u, v) = (\zeta u, \zeta^a v)$. Let $\pi \colon \mathbb{A}^2 \to X = \mathbb{A}^2/\mu_m$ be the quotient, $S' = \{v = 0\}$ and $S = \pi(S')$. Since $\gcd(1, m) = \gcd(a, m) = 1$, no nontrivial element fixes a line pointwise, so $\pi$ is étale outside the origin and $\pi^*(K_X + S) = K_{\mathbb{A}^2} + S'$. The induced map $S' \to S$ is the quotient of the line $\operatorname{Spec} k[u]$ by $u \mapsto \zeta u$, that is $u \mapsto u^m$, tamely ramified of index $m$ at $0$, so Riemann-Hurwitz gives $K_{S'} = (\pi|_{S'})^* K_S + (m - 1)[0]$. Restricting $\pi^*(K_X + S) = K_{\mathbb{A}^2} + S'$ to $S'$ and comparing with $K_{S'} = (\pi|_{S'})^*(K_S + \operatorname{Diff}_S(0))$ gives $(\pi|_{S'})^* \operatorname{Diff}_S(0) = (m - 1)[0]$. As $(\pi|_{S'})^*[P] = m[0]$ for $P = \pi(0)$,
$$\operatorname{Diff}_S(0) = \Big(1 - \frac1m\Big) P,$$
a standard coefficient. The pair $(X, S)$ is plt by Theorem 4.2.29, since its pullback $(\mathbb{A}^2, S')$ is plt.

**Example 11.4.9 (the $E_8$ equation in characteristics $5$ and $7$).** Let $f = f_8 = z^2 + x^3 + y^5$. The monomials of $f^{p-1}$ are $z^{2i} x^{3j} y^{5l}$ with $i + j + l = p - 1$, with the multinomial coefficient $\frac{(p-1)!}{i!\,j!\,l!}$. For $p = 5$ a monomial outside $\mathfrak{m}^{[5]} = (x^5, y^5, z^5)$ needs $2i \le 4$, $3j \le 4$ and $5l \le 4$, so $i \le 2$, $j \le 1$, $l = 0$ and $i + j \le 3 < 4$: there is none, $f^4 \in \mathfrak{m}^{[5]}$, and the ring is not F-split. For $p = 7$ the conditions are $i \le 3$, $j \le 2$, $l \le 1$ with $i + j + l = 6$, so $(i, j, l) = (3, 2, 1)$, and the coefficient of $z^6 x^6 y^5$ is $\frac{6!}{3!\,2!\,1!} = 60 \equiv 4 \pmod 7$. So $f^6 \notin \mathfrak{m}^{[7]}$ and the ring is F-split in characteristic $7$. For $f_6 = z^2 + x^3 + y^4$ and $p = 5$ the conditions are $i \le 2$, $j \le 1$, $l \le 1$ with sum $4$, so $(i, j, l) = (2, 1, 1)$ with coefficient $\frac{4!}{2!\,1!\,1!} = 12 \equiv 2 \pmod 5$, and the $E_6$ singularity is F-split in characteristic $5$.

**Example 11.4.10 (a terminal 3-fold of general type).** Let $X \subseteq \mathbb{P}^4$ be a smooth hypersurface of degree $6$ over $k$ with $p \ge 5$. Adjunction gives $K_X = \mathcal{O}_X(1)$, which is ample. So the program of Theorem 11.4.5 has no step, and $X$ is its own minimal model. Corollary 11.4.7 is the statement that $R(X, K_X) = \bigoplus_m H^0(X, \mathcal{O}_X(m))$ is finitely generated. This holds, since it is a quotient of $k[x_0, \dots, x_4]$ in each degree $m \ge 0$: the restriction $H^0(\mathbb{P}^4, \mathcal{O}(m)) \to H^0(X, \mathcal{O}_X(m))$ is surjective because $H^1(\mathbb{P}^4, \mathcal{O}(m - 6)) = 0$. The content of Corollary 11.4.7 lies in the 3-folds whose canonical class is big but not nef, for instance the blow-up of $X$ at a point, where the program contracts the exceptional divisor $E \cong \mathbb{P}^2$, on which $K \cdot \ell = -2$ for a line $\ell \subseteq E$.

### Proof

*Proof of Proposition 11.4.3.* By Theorem 5.6.11, $S_\mathfrak{m}/(f)$ is F-split if and only if $f^{p-1} \notin \mathfrak{m}^{[p]}$, and a polynomial lies outside $\mathfrak{m}^{[p]} = (x^p, y^p, z^p)$ if and only if some monomial with all exponents at most $p - 1$ occurs in it with nonzero coefficient. Let $f = z^2 + x^3 + y^c$ with $c \in \{4, 5\}$. By the multinomial theorem
$$f^{p-1} = \sum_{i + j + l = p - 1} \frac{(p-1)!}{i!\,j!\,l!}\, z^{2i} x^{3j} y^{cl},$$
and distinct triples give distinct monomials, so there is no cancellation. Each coefficient is a quotient of $(p - 1)!$, which is prime to $p$, by a product of factorials of numbers less than $p$, so it is a unit in $k$. Hence $f^{p-1} \notin \mathfrak{m}^{[p]}$ if and only if there is a triple of nonnegative integers with
$$i + j + l = p - 1, \qquad i \le \tfrac{p-1}{2}, \quad j \le \tfrac{p-1}{3}, \quad l \le \tfrac{p-1}{c},$$
that is, if and only if $N(p) = \lfloor \frac{p-1}{2} \rfloor + \lfloor \frac{p-1}{3} \rfloor + \lfloor \frac{p-1}{c} \rfloor \ge p - 1$, since any triple below the bounds with sum at least $p - 1$ can be lowered to sum exactly $p - 1$.

For $p = 2$, $N = 0 < 1$. For $p = 3$, $N = 1 + 0 + 0 = 1 < 2$. This proves the "only if" of part 1, and for $c = 5$ and $p = 5$, $N = 2 + 1 + 0 = 3 < 4$, which with $p = 2, 3$ proves the "only if" of part 2.

For the "if", let $n = p - 1$, which is even for $p \ge 3$. For $c = 4$, $N \ge \frac n2 + \frac{n - 2}{3} + \frac{n - 3}{4} = \frac{13n - 17}{12}$, which is at least $n$ for $n \ge 17$; the remaining even $n = p - 1$ with $p \ge 5$ prime are $4, 6, 10, 12, 16$, with $N = 2 + 1 + 1 = 4$, $3 + 2 + 1 = 6$, $5 + 3 + 2 = 10$, $6 + 4 + 3 = 13$ and $8 + 5 + 4 = 17$, each at least $n$. For $c = 5$, $N \ge \frac n2 + \frac{n-2}{3} + \frac{n-4}{5} = \frac{31n - 44}{30}$, which is at least $n$ for $n \ge 44$; the remaining $n = p - 1$ with $7 \le p \le 43$ prime are $6, 10, 12, 16, 18, 22, 28, 30, 36, 40, 42$, with
$$N = 6, 10, 12, 16, 18, 22, 28, 31, 37, 41, 43$$
respectively (for instance $n = 28$ gives $14 + 9 + 5$), each at least $n$. $\square$

*Proof of Lemma 11.4.6.* The varieties $X$ and $X'$ have the same function field and $\phi$ identifies it. A section of $\mathcal{O}_X(mK_X)$ is a rational function $s$ with $\operatorname{div}(s) + mK_X \ge 0$, for a fixed canonical divisor $K_X$, whose push-forward is a canonical divisor $K_{X'}$.

If $\phi$ is a flip, it is an isomorphism outside closed subsets of codimension at least $2$ on both sides, and the sheaves $\mathcal{O}(mK)$ are reflexive, so both spaces of sections are the sections over the common open set, and they coincide.

Let $\phi = f$ be a divisorial contraction with exceptional prime divisor $E$. Since $X'$ is $\mathbb{Q}$-factorial, $K_X = f^* K_{X'} + aE$ for some $a \in \mathbb{Q}$. The divisor $B = aE$ satisfies $f_* B = 0$, and $-B = f^* K_{X'} - K_X$ is $f$-ample, since $K_X$ is $f$-negative and $f^* K_{X'}$ is $f$-trivial. By the negativity lemma, Theorem 1.5.22, whose proof uses only the Hodge index theorem on surfaces and holds in every characteristic, $B \ge 0$, and $B \ne 0$ because $K_X$ is not $f$-trivial, so $a > 0$. If $\operatorname{div}(s) + mK_X \ge 0$, then $f_*(\operatorname{div}(s) + mK_X) = \operatorname{div}(s) + mK_{X'} \ge 0$. Conversely, if $\operatorname{div}(s) + mK_{X'} \ge 0$, then
$$\operatorname{div}(s) + mK_X = f^*\big(\operatorname{div}(s) + mK_{X'}\big) + maE \ge 0,$$
as the pullback of an effective $\mathbb{Q}$-Cartier divisor is effective. So the two spaces consist of the same rational functions. $\square$

*Proof of Corollary 11.4.7.* As $X$ is smooth, it is $\mathbb{Q}$-factorial and terminal, so Theorem 11.4.5 with $\Delta = 0$ and $Z = \operatorname{Spec} k$ gives a program $X = X_0 \dashrightarrow X_1 \dashrightarrow \cdots \dashrightarrow X_N$ ending with a minimal model or a Mori fibre space. Each step is a birational contraction, and the push-forward of a big divisor by a birational contraction is big, so every $K_{X_i}$ is big. The end is not a Mori fibre space $X_N \to W$ with $\dim W < 3$: write $K_{X_N} \sim_\mathbb{Q} A + D$ with $A$ ample and $D \ge 0$; a general fibre of $X_N \to W$ is covered by curves $C$ not contained in $\operatorname{Supp} D$, and for them $K_{X_N} \cdot C \ge A \cdot C > 0$, whereas $K_{X_N}$ is negative on the curves of the fibres. So $X' = X_N$ is a minimal model: $\mathbb{Q}$-factorial, terminal, with $K_{X'}$ nef and big. By part 2 of Theorem 11.4.5, $K_{X'}$ is semiample. Lemma 11.4.6, applied to each step, gives $R(X, K_X) \cong R(X', K_{X'})$ as graded rings, since the isomorphisms are induced by the identity of the function field and so respect products.

Choose $r \ge 1$ with $rK_{X'}$ Cartier and base point free, and let $\psi \colon X' \to W$ be the morphism it defines, with $rK_{X'} = \psi^* H$ for a very ample $H$ on $W$. After replacing $r$ by a multiple, $W$ is projectively normal in the embedding by $H$, so $A = \bigoplus_n H^0(W, nH)$ is generated in degree $1$ and finitely generated. For $0 \le i < r$, put $\mathcal{F}_i = \psi_* \mathcal{O}_{X'}(iK_{X'})$, a coherent sheaf. Since $rK_{X'}$ is Cartier, $\mathcal{O}_{X'}((nr + i)K_{X'}) \cong \mathcal{O}_{X'}(iK_{X'}) \otimes \psi^* \mathcal{O}_W(nH)$, and the projection formula gives
$$\bigoplus_{n \ge 0} H^0\big(X', (nr + i)K_{X'}\big) = \bigoplus_{n \ge 0} H^0\big(W, \mathcal{F}_i(n)\big) = M_i.$$
Each $M_i$ is a finitely generated $A$-module: by Serre's theorem $\mathcal{F}_i(n_0)$ is globally generated with vanishing higher cohomology for $n_0 \gg 0$, so the multiplication maps $H^0(\mathcal{F}_i(n)) \otimes H^0(\mathcal{O}_W(1)) \to H^0(\mathcal{F}_i(n + 1))$ are surjective for $n \ge n_0$ by the Castelnuovo-Mumford lemma, and the finitely many degrees below $n_0$ are finite dimensional. Then $R(X', K_{X'}) = \bigoplus_{i < r} M_i$ is a finitely generated $A$-module, and $A$ is finitely generated over $k$, so $R(X', K_{X'})$ is a finitely generated $k$-algebra. $\square$

### Exercises

1. (A) Show that $z^2 + x^2 + y^n$, the $A_{n-1}$ singularity, is F-split for every $p \ge 3$ and every $n \ge 2$, and decide the case $p = 2$ for the equation $xy + z^n$.
2. (A) Use Fedder's criterion to show that $z^2 + x^3 + xy^3$, the $E_7$ equation, is not F-split in characteristic $3$, and that it is F-split in characteristic $5$ (the monomial $z^4 x^{3} \cdot x y^{3}$ is a candidate).
3. (B) In Example 11.4.8, replace the action by $\zeta \cdot (u, v) = (\zeta u, \zeta^a v)$ with $\gcd(a, m) = d > 1$. Find the pseudo-reflections, describe the quotient, and compute $\operatorname{Diff}_S(0)$ for $S$ the image of $\{v = 0\}$.
4. (B) Let $X'$ be a $\mathbb{Q}$-factorial 3-fold and $f \colon X \to X'$ the blow-up of a smooth point. Show that $K_X = f^* K_{X'} + 2E$ and check the sign of $a$ in the proof of Lemma 11.4.6 by intersecting with a line in $E \cong \mathbb{P}^2$.
5. (B) Show that the step "the end is not a Mori fibre space" in the proof of Corollary 11.4.7 only uses that $K_{X_N}$ is big, and give an example of a smooth 3-fold with big canonical class on which the program has at least one divisorial step.
6. (C) Show that the bound $13n - 17 \ge 12n$ in the proof of Proposition 11.4.3 can be replaced by an exact formula: compute $\lfloor \frac n2 \rfloor + \lfloor \frac n3 \rfloor + \lfloor \frac n4 \rfloor - n$ as a function of $n \bmod 12$, and deduce that $z^2 + x^3 + y^4$ is F-split exactly for $p \ge 5$ without the case check.

### Lean

The statements of this section are not in Lean. The Fedder computations of Proposition 11.4.3 are finite checks on the monomials of $f^{p-1}$ and could be decided by computation in Lean for each fixed $p$; the bound for large $p$ is an elementary inequality of floors.

### Notes and history

Hara classified the two-dimensional F-regular and F-pure singularities (Har98), and Hacon and Xu used his theorem in the form of Theorem 11.4.2 for their construction of 3-fold flips for $p > 5$ (HX15). Artin classified the rational double points in characteristics $2$, $3$ and $5$ (Art77). Hacon and Witaszek proved the relative program over $\mathbb{Q}$-factorial 3-folds in every characteristic (HW22b) and the 3-fold program in characteristic $5$ (HW22), with Zariski's question on the finite generation of the canonical ring of a smooth 3-fold in characteristic $5$ as a consequence; Corollary 11.4.7 is its general type case. The exact form of the relative F-regularity of Theorem 11.4.4 is that of the source, and the reader should take the hypotheses from there. Fedder's criterion is from Fed83, and the negativity lemma and the comparison of plurigenera are from KM98, Chapter 3.
