---
title: Plt centres and klt singularities
nodes: []
sources: [CT19, Ber19, HX15, HW22b, Ber21, ABL22, Kol13, KM98]
reads_with: []
requires: [4.5, 4.6, 5.6, P7.10]
level: advanced
kind: theorem
status: drafted
drafted_by: writer@claude-opus-5-5
reviewed_by: []
---
## Plt centres and klt singularities

### Statement

In characteristic $0$, the reduced boundary of a plt pair is normal, Theorem 4.5.18, and the proof is a vanishing theorem: the connectedness of the non-klt locus, which rests on Kawamata-Viehweg vanishing for a log resolution. In characteristic $p$ this fails. This section states the counterexamples of Cascini and Tanaka in characteristic $2$ and of Bernasconi in characteristic $p \ge 3$. It states the positive results of Hacon and Xu for 3-folds when $p > 5$, and of Hacon and Witaszek in every characteristic up to a universal homeomorphism. It proves that the normalization of a cuspidal curve is a universal homeomorphism, the model of what a non-normal plt centre looks like.

Throughout, $k$ is an algebraically closed field of characteristic $p > 0$.

**Definition 11.6.8 (universal homeomorphism).** A morphism of schemes $f \colon Y \to X$ is a *universal homeomorphism* if for every morphism $X' \to X$ the base change $Y \times_X X' \to X'$ is a homeomorphism. A finite morphism is a universal homeomorphism exactly when it is surjective and universally injective, that is, injective on points with purely inseparable residue field extensions.

**Theorem 11.6.9 (Cascini and Tanaka, black box).** Over an algebraically closed field of characteristic $2$ there is a 3-dimensional plt pair $(X, S + B)$, with $S$ a prime divisor and $\lfloor B \rfloor = 0$, such that $S$ is not normal (CT19).

Lean: not yet in Lean.

**Theorem 11.6.10 (Bernasconi, black box).** For every prime $p \ge 3$ there is, over an algebraically closed field of characteristic $p$, a plt pair $(X, S + B)$ with $S$ a prime divisor and $\lfloor B \rfloor = 0$, such that $S$ is not normal (Ber19). The dimension of $X$ in the construction is the one given in Ber19.

Lean: not yet in Lean.

**Theorem 11.6.11 (Hacon and Xu, black box).** Let $(X, S + B)$ be a 3-dimensional plt pair over $k$ with $p > 5$, $S$ a prime divisor and $\lfloor B \rfloor = 0$. Then $S$ is normal (HX15).

Lean: not yet in Lean.

**Theorem 11.6.12 (Hacon and Witaszek, black box).** Let $(X, S + B)$ be a 3-dimensional plt pair over $k$, in any characteristic, with $S$ a prime divisor and $\lfloor B \rfloor = 0$. Then the normalization $S^\nu \to S$ is a universal homeomorphism (HW22b).

Lean: not yet in Lean.

**Lemma 11.6.13 (the cusp).** Let $C = \{y^2 = x^3\} \subseteq \mathbb{A}^2_k$ and $\nu \colon \mathbb{A}^1_k \to C$, $t \mapsto (t^2, t^3)$. Then $\nu$ is the normalization of $C$ and a universal homeomorphism, in every characteristic, and it is not an isomorphism. The normalization of the node $\{xy = 0\}$ is not a universal homeomorphism.

Lean: not yet in Lean.

### Proof in words

The proof of Theorem 4.5.18 in characteristic $0$ shows that the non-normal locus of $S$ would give two components of the non-klt locus of a log resolution meeting a fibre, against the connectedness theorem, and connectedness is a consequence of Kawamata-Viehweg vanishing. In characteristic $p$ the argument breaks down, and Theorem 11.6.12 is the weak statement that survives for 3-folds in every characteristic. The counterexamples of Theorem 11.6.9 and Theorem 11.6.10 show that it cannot be improved to normality without a bound on $p$, and Theorem 11.6.11 shows that for 3-folds the bound $p > 5$ suffices, through the strong F-regularity of klt surface germs.

A universal homeomorphism to a curve cannot separate branches, so a non-normal plt centre of a 3-fold has only unibranch singularities, like the cusp of Lemma 11.6.13, and never a node.

### Examples

**Example 11.6.14 (the cusp is not a plt centre in a smooth surface).** Let $X = \mathbb{A}^2_k$ and $C$ the cusp. By Example P7.10.7, the log canonical threshold of $C$ is $\frac56$, computed on the log resolution with $\mu^* C = C' + 2E_1 + 3E_2 + 6E_3$ and $K_{X'/X} = E_1 + 2E_2 + 4E_3$; the computation is characteristic free. So $(X, C)$ is not even lc, and the discrepancy of $E_3$ is $4 - 6 = -2$. More generally, if $S$ is a curve on a smooth surface $X$ with $\operatorname{mult}_x S = m \ge 2$ at a point $x$, the blow-up of $x$ has exceptional curve $E$ with $K_{X'} = \mu^* K_X + E$ and $\mu^* S = S' + mE$, so the discrepancy of $E$ for $(X, S)$ is $1 - m \le -1$ and $(X, S)$ is not plt. So a plt centre on a smooth surface is smooth, in every characteristic.

**Example 11.6.15 (a normal plt centre for $p > 5$).** Let $X = \mathbb{A}^3_k$ and $S = \{z = x^2 + y^3\}$, a smooth surface. Then $(X, S)$ is plt in every characteristic, and $S$ is normal. The content of Theorem 11.6.11 is that this persists for singular $X$ and arbitrary $B$ when $p > 5$; the content of Theorem 11.6.9 is that it does not in characteristic $2$.

**Example 11.6.16 (non-Cohen-Macaulay klt singularities).** The vanishing theorem behind Theorem 4.5.18 also shows in characteristic $0$ that klt singularities are rational, so Cohen-Macaulay. By Example 11.6.7 and Theorem 11.6.2, there are cones over klt del Pezzo surfaces in characteristic $3$ with a reflexive divisorial sheaf that is not Cohen-Macaulay at the vertex. Ber21 and ABL22 use constructions of this kind to give klt 3-fold singularities in small characteristic that are not Cohen-Macaulay, and so not rational.

### Proof

*Proof of Lemma 11.6.13.* The ring map is $\nu^\sharp \colon A = k[x, y]/(y^2 - x^3) \to k[t]$, $x \mapsto t^2$, $y \mapsto t^3$. Its image is $k[t^2, t^3]$, and it is injective, because $k[t^2, t^3]$ has dimension $1$ and $A$ is a domain of dimension $1$ (the polynomial $y^2 - x^3$ is irreducible), so the kernel, a prime of $A$ with quotient of dimension $1$, is zero. The ring $k[t]$ is integral over $A$, since $t^2 \in A$, and $t = y / x$ lies in the fraction field of $A$; as $k[t]$ is integrally closed, it is the normalization of $A$. The extension is finite, generated as an $A$-module by $1$ and $t$. It is not an isomorphism, because $t \notin k[t^2, t^3]$.

For surjectivity and universal injectivity, let $K$ be any field and $(a, b) \in C(K)$, a $K$-point with $b^2 = a^3$. If $a = 0$, then $b = 0$, and $t = 0$ is the only $t \in K$ with $(t^2, t^3) = (0, 0)$. If $a \ne 0$, then $t = b / a$ satisfies $t^2 = b^2 / a^2 = a$ and $t^3 = b / a \cdot a = b$, and any $t$ with $(t^2, t^3) = (a, b)$ satisfies $t = t^3 / t^2 = b / a$. So $\nu$ induces a bijection $\mathbb{A}^1(K) \to C(K)$ for every field $K$. A morphism of finite type that is bijective on $K$-points for every field $K$ is surjective and universally injective, so $\nu$ is a finite, surjective, universally injective morphism, hence a universal homeomorphism (Definition 11.6.8).

For the node $N = \{xy = 0\}$, the normalization is the disjoint union of the two axes, $\mathbb{A}^1 \sqcup \mathbb{A}^1 \to N$, and both copies of the origin map to the origin of $N$, so the map is not injective on points and not a universal homeomorphism. $\square$

### Exercises

1. (A) Show that the normalization of the curve $\{y^p = x^{p+1}\}$ over a field of characteristic $p$ is a universal homeomorphism, and compute its conductor.
2. (A) Show that the normalization of a curve is a universal homeomorphism if and only if the curve is unibranch at every point, with purely inseparable residue field extensions.
3. (B) Let $Y = \operatorname{Spec} k[t]$, $X = \operatorname{Spec} k[t^p]$ and $f \colon Y \to X$ the inclusion. Show that $f$ is a universal homeomorphism that is not birational, and compare with the normalization of the cusp.
4. (B) Using Example P7.10.7, show that $(\mathbb{A}^2, c\, C)$ is klt for $c < \frac56$ and lc for $c = \frac56$, in every characteristic, for the cusp $C$.
5. (B) Show that a smooth curve $S$ in a smooth surface $X$ gives a plt pair $(X, S)$, and that a nodal curve $S$ gives an lc pair that is not plt.
6. (C) Explain, following the proof in words, why a non-normal plt centre of a 3-fold in characteristic $p$ must have unibranch singularities in codimension $1$, using Theorem 11.6.12.

### Lean

The statements of this section are not in Lean. The map has no node for plt centres in positive characteristic.

### Notes and history

The normality of plt centres in characteristic $0$ is in KM98, Proposition 5.51, and Kol13. In characteristic $2$ the first non-normal plt centres are due to Cascini and Tanaka (CT19), and Bernasconi extended the construction to every characteristic $p \ge 3$ (Ber19). The positive results are those of Hacon and Xu for 3-folds in characteristic $p > 5$ (HX15) and of Hacon and Witaszek in every characteristic, up to universal homeomorphism (HW22b). Klt singularities that are not Cohen-Macaulay in small characteristic come from the failures of Kawamata-Viehweg vanishing of the previous section (Ber21, ABL22).
