---
title: Mori fibre spaces and Sarkisov links
nodes: []
sources: [Cor95, HM13, KM98, Isk96]
reads_with: [Cor95:3, HM13:1, KM98:3]
requires: [7.5, 8.5, P5.12]
level: advanced
kind: theorem
status: drafted
drafted_by: writer@claude-opus-5-5
reviewed_by: []
---
## Mori fibre spaces and Sarkisov links

### Statement

Throughout, a *contraction* is a projective morphism $\varphi \colon X \to S$ of normal varieties with $\varphi_* \mathcal{O}_X = \mathcal{O}_S$. For a contraction of projective varieties, $N_1(X/S) \subseteq N_1(X)$ is the span of the classes of curves contracted by $\varphi$, $\overline{NE}(X/S)$ is the closed cone they span, and $\rho(X/S) = \dim N_1(X/S)$ is the relative Picard number.

**Definition 10.5.1 (Mori fibre space).** Let $(X, \Delta)$ be a $\mathbb{Q}$-factorial klt pair, projective over a variety $T$. A *Mori fibre space* of $(X, \Delta)$ over $T$ is a contraction $\varphi \colon X \to S$ over $T$ such that

1. $\dim S < \dim X$;
2. $\rho(X/S) = 1$;
3. $-(K_X + \Delta)$ is ample over $S$.

When $\Delta = 0$ and $X$ is terminal this is the Mori fibre space of Definition 8.5.1 in dimension $3$, and of Definition P5.12.20 for smooth surfaces. The general fibre is positive dimensional, and $K_X + \Delta$ is negative on every curve in a fibre, so $K_X + \Delta$ is not pseudo-effective: a pseudo-effective divisor has non-negative degree on a curve that moves in a family covering $X$.

**Lemma 10.5.2 (a Mori fibre space is the contraction of a ray).** Let $\varphi \colon X \to S$ be a Mori fibre space of a projective $\mathbb{Q}$-factorial klt pair $(X, \Delta)$, with $S$ projective. Then $R = \overline{NE}(X/S)$ is a $(K_X + \Delta)$-negative extremal ray of $\overline{NE}(X)$, $\varphi$ is the contraction $\varphi_R$ of Theorem 7.5.2 up to a unique isomorphism of $S$, and $\rho(S) = \rho(X) - 1$.

Lean: not yet in Lean.

**Definition 10.5.3 (Sarkisov links).** Let $\varphi \colon X \to S$ and $\varphi' \colon X' \to S'$ be Mori fibre spaces of $\mathbb{Q}$-factorial klt pairs $(X, \Delta)$ and $(X', \Delta')$, and let $\Phi \colon X \dashrightarrow X'$ be a birational map with $\Phi_* \Delta = \Delta'$. Then $\Phi$ is a *Sarkisov link* if it is one of the following four diagrams, in which every solid arrow $Z \to X$ or $Z' \to X'$ is a divisorial contraction of a $\mathbb{Q}$-factorial klt pair, every dashed arrow between the varieties in the top row is a composition of flips, flops and antiflips over a common base $R$ (so an isomorphism in codimension one), and every morphism $S' \to S$, $S \to S'$ or $S, S' \to R$ in the bottom row is a contraction of relative Picard number one.

1. Type I: $X \leftarrow Z \dashrightarrow X'$, with $Z \to X$ divisorial, $\varphi' \colon X' \to S'$ and $S' \to S = R$. So $\Phi$ extracts one divisor, and the base grows by one.
2. Type II: $X \leftarrow Z \dashrightarrow Z' \to X'$, with both $Z \to X$ and $Z' \to X'$ divisorial and $S = S' = R$.
3. Type III: $X \dashrightarrow Z' \to X'$, with $Z' \to X'$ divisorial and $S \to S' = R$; this is the inverse of a link of type I.
4. Type IV: $X \dashrightarrow X'$, an isomorphism in codimension one, with $S \to R$ and $S' \to R$.

In all four cases the top variety, $Z$ for types I and II, $Z'$ for type III and $X$ for type IV, has relative Picard number $2$ over $R$, and the link is the result of running the two-ray game on it over $R$: of the two rays of its cone over $R$ one gives the left side of the diagram, and following the other ray, through flips, flops or antiflips, gives the right side. The definition follows Cor95 in the terminal case and HM13 in the klt case.

### Proof in words

A Mori fibre space contracts exactly the curves in its fibres. These curves span a line in $N_1(X)$, because $\rho(X/S) = 1$, and they all have negative degree against $K_X + \Delta$. The pull-back of an ample divisor from $S$ is nef and vanishes on exactly these curves, so they span an extremal ray. The contraction theorem attaches a unique contraction to this ray, and the uniqueness part identifies it with $\varphi$.

### Examples

**Example 10.5.4 (the plane and $\mathbb{F}_1$, a link of type I).** Let $X = \mathbb{P}^2$ with $S$ a point, $Z = \operatorname{Bl}_p \mathbb{P}^2 \cong \mathbb{F}_1$ and $\varphi' \colon \mathbb{F}_1 \to \mathbb{P}^1$ the ruling by strict transforms of lines through $p$. Then $Z \to X$ contracts the $(-1)$-curve $E$, $X' = Z$ with the identity as the dashed map, $S' = \mathbb{P}^1$ and $S' \to S$ has relative Picard number $\rho(\mathbb{P}^1) = 1$. Both $\mathbb{P}^2 \to \mathrm{pt}$ and $\mathbb{F}_1 \to \mathbb{P}^1$ are Mori fibre spaces by Definition P5.12.20: $-K_{\mathbb{F}_1} \cdot F = 2$ for a fibre $F$. So $\mathbb{P}^2 \dashrightarrow \mathbb{F}_1$, the inverse of the blow-up, is a link of type I, and the blow-up $\mathbb{F}_1 \to \mathbb{P}^2$ is a link of type III. The cone $\overline{NE}(\mathbb{F}_1)$ has the two rays $[E]$ and $[F]$, and the two-ray game on $Z$ over a point reads off the two sides.

**Example 10.5.5 (the two rulings of the quadric, a link of type IV).** Let $X = X' = \mathbb{P}^1 \times \mathbb{P}^1$ with $\varphi = \mathrm{pr}_1$, $\varphi' = \mathrm{pr}_2$, $S = S' = \mathbb{P}^1$ and $R$ a point, and let $\Phi$ be the identity. Each projection is a Mori fibre space, and $\rho(X/R) = 2$. The identity is a link of type IV. It is not an isomorphism of Mori fibre spaces in the sense of commuting with the fibrations, since it does not carry the fibres of $\mathrm{pr}_1$ to fibres of $\mathrm{pr}_2$. In dimension $2$ the dashed map of a link of type IV is always an isomorphism, since a small birational map of surfaces is an isomorphism; in dimension $3$ it can be a nontrivial sequence of flops.

**Example 10.5.6 (the blow-up of a line in $\mathbb{P}^3$, a link of type I).** Let $X = \mathbb{P}^3$ over a point and $Z = \operatorname{Bl}_L \mathbb{P}^3$ for a line $L$, as in Example 8.5.7. The linear system of planes through $L$ gives a morphism $\varphi' \colon Z \to \mathbb{P}^1$. Its fibres are the strict transforms of the planes $P \supseteq L$, and since $L$ is a Cartier divisor on $P$ each strict transform is isomorphic to $P \cong \mathbb{P}^2$. A fibre $P$ has trivial normal bundle, so $K_Z |_P = K_P$ by adjunction and $-K_Z$ is ample on every fibre; with $\rho(Z) = 2$ and $\rho(\mathbb{P}^1) = 1$ this gives $\rho(Z / \mathbb{P}^1) = 1$, so $\varphi'$ is a Mori fibre space. With $X' = Z$, $S' = \mathbb{P}^1$ and $S' \to S$ the map to a point, $\mathbb{P}^3 \dashrightarrow Z$ is a link of type I. The two rays of $\overline{NE}(Z)$ are spanned by a fibre $f$ of $E \to L$ and by the strict transform $\ell$ of a line meeting $L$ once, as in Example 8.5.7.

**Example 10.5.7 (the projection of the quadric 3-fold, a link of type II).** Let $Q \subseteq \mathbb{P}^4$ be a smooth quadric 3-fold and $p \in Q$. Then $\rho(Q) = 1$ and $-K_Q = \mathcal{O}_Q(3)$, so $Q \to \mathrm{pt}$ is a Mori fibre space. The linear projection from $p$ is a birational map $\pi_p \colon Q \dashrightarrow \mathbb{P}^3$. Let $Z = \operatorname{Bl}_p Q$ with exceptional divisor $E \cong \mathbb{P}^2$. The projection becomes a morphism $g \colon Z \to \mathbb{P}^3$. The lines of $Q$ through $p$ sweep out the cone $T_p Q \cap Q$ over a smooth conic, and $g$ contracts their strict transforms, each to a point of a smooth conic $C$ in the plane $\Pi = g(E)$; the map $E \to \Pi$ is an isomorphism. In fact $g$ is the blow-up of $\mathbb{P}^3$ along $C$, and its inverse $\mathbb{P}^3 \dashrightarrow Q$ is given by the five-dimensional space of quadrics through $C$. So the diagram $Q \leftarrow Z \to \mathbb{P}^3$, with $Z = Z'$ and the identity as the dashed map, is a link of type II between the Mori fibre spaces $Q \to \mathrm{pt}$ and $\mathbb{P}^3 \to \mathrm{pt}$. Over $R = \mathrm{pt}$ the two rays of $\overline{NE}(Z)$ are spanned by a line in $E$ and by the strict transform of a line through $p$, and both contractions are divisorial.

### Proof

*Proof of Lemma 10.5.2.* Let $A$ be an ample divisor on $S$ and $L = \varphi^* A$. Then $L$ is nef, and for an integral curve $C \subseteq X$ one has $L \cdot C = 0$ if and only if $\varphi(C)$ is a point. Put $F = \overline{NE}(X) \cap L^\perp$, an extremal face of $\overline{NE}(X)$ because $L$ is nef. Since $-(K_X + \Delta)$ is $\varphi$-ample, $D = -(K_X + \Delta) + mL$ is ample for $m$ large (KM98, Proposition 1.45). For $0 \neq \gamma \in F$ this gives $(K_X + \Delta) \cdot \gamma = -D \cdot \gamma < 0$ by Kleiman's criterion, Theorem P7.3.11, so $F$ is a $(K_X + \Delta)$-negative extremal face. By Theorem 7.5.2 its contraction $\varphi_F$ contracts exactly the curves with class in $F$, that is, the curves $C$ with $L \cdot C = 0$, which are the curves contracted by $\varphi$. Part 4 of Theorem 7.5.2 gives a unique isomorphism $\iota$ with $\varphi = \iota \circ \varphi_F$. By the cone theorem, Theorem 7.4.6, with Corollary 7.4.12, the face $F$ is spanned by classes of curves, and these curves are contracted by $\varphi$, so the span of $F$ lies in $N_1(X/S)$, a line because $\rho(X/S) = 1$. Since $\dim S < \dim X$ every fibre contains a curve, so $F \neq 0$. Hence $F = \overline{NE}(X/S)$ is an extremal ray $R$, and Corollary 7.5.3 gives $\rho(S) = \rho(X) - 1$. $\square$

### Exercises

1. (A) Show that $\mathbb{F}_n \to \mathbb{P}^1$ is a Mori fibre space for every $n \geq 0$, and that $\mathbb{F}_n$ with $n \ge 1$ has exactly one Mori fibre space structure, while $\mathbb{F}_0$ has two.
2. (A) Let $\varphi \colon X \to S$ be a Mori fibre space with $X$ a smooth projective 3-fold and $S$ a point. Use Lemma 10.5.2 to show that $\operatorname{Pic}(X) \otimes \mathbb{Q}$ has rank one, and give an example where $X$ is not $\mathbb{P}^3$.
3. (B) In Example 10.5.6 compute the classes of $f$ and $\ell$ in $N_1(Z)$ against $H$ and $E$, and verify $K_Z \cdot f = -1$ and $K_Z \cdot \ell = -3$. Deduce that both rays are $K_Z$-negative and identify the contraction of each.
4. (B) Let $Q_0 = \{ x_0 x_1 = x_2^2 \} \subseteq \mathbb{P}^3$ be the quadric cone. Compute $\operatorname{Cl}(Q_0)$ and $\operatorname{Pic}(Q_0)$, show that $Q_0$ is $\mathbb{Q}$-factorial and klt with $\rho(Q_0) = 1$, and conclude that $Q_0 \to \mathrm{pt}$ is a Mori fibre space in the sense of Definition 10.5.1 with $\Delta = 0$, although $Q_0$ is not smooth.
5. (B) In Example 10.5.7 compute $K_Z$ in two ways, from $Z = \operatorname{Bl}_p Q$ and from $Z = \operatorname{Bl}_C \mathbb{P}^3$, and match the two expressions using $g^* \mathcal{O}(1) = \pi^* \mathcal{O}_Q(1) - E$.
6. (C) Let $\varphi \colon X \to S$ be a Mori fibre space with $X$ a smooth projective 3-fold and $S$ a smooth surface. Show that a fibre over a point of the discriminant curve can be a pair of lines $\ell_1 + \ell_2$ meeting in a point, and use $\rho(X/S) = 1$ to show that $\ell_1$ and $\ell_2$ have the same class in $N_1(X)$ although neither moves in its fibre. Compare Example 7.5.20.

### Lean

There is no Lean statement for this section. The map node of the Sarkisov program, discussed in the next chapter, has the planned statement `MinimalModel.Sarkisov`, which is not yet in the project library at the pinned map: the vocabulary of Mori fibre spaces and links is missing.

### Notes and history

Mori fibre spaces are the non-birational outputs of the minimal model program, and the name refers to Mori's work on extremal rays (Mor88, KM98). The links of types I to IV are due to Sarkisov, who proposed in the 1980s that every birational map between Mori fibre spaces of terminal 3-folds factors into them. Reid's exposition and Corti's paper made the program precise, and Corti proved it for terminal 3-folds (Cor95). For surfaces the factorization into links is due to Iskovskikh (Isk96). The klt version of the definition, with boundaries, is the one used by Hacon and McKernan (HM13).
