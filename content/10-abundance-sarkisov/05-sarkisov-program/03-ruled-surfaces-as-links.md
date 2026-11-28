---
title: Ruled surfaces as Sarkisov links
nodes: []
sources: [Isk96, Har77, Cor95]
reads_with: [Har77:V.5, Isk96:2]
requires: [2.1, P3.11, P5.12]
level: advanced
kind: theorem
status: drafted
drafted_by: writer@claude-opus-5-5
reviewed_by: []
---
## Ruled surfaces as Sarkisov links

### Statement

Let $k$ be an algebraically closed field. The Hirzebruch surface $F_n$ is glued as in the volume on schemes: over $U_0 = \operatorname{Spec} k[t]$ and $U_1 = \operatorname{Spec} k[s]$ it has charts $V_0 = \mathbb{P}^1 \times U_0$ with coordinates $([a : b], t)$ and $V_1 = \mathbb{P}^1 \times U_1$ with coordinates $([a' : b'], s)$, glued by $s = t^{-1}$ and $[a' : b'] = [a : t^n b]$. The negative section is $C_- = V(b) \cup V(b')$ and the positive section is $C_+ = V(a) \cup V(a')$, as in Definition P3.11.24. Put $r = b/a$ and $w = a/b$ on $V_0$, and $r' = b'/a'$, $w' = a'/b'$ on $V_1$, so that
$$r' = t^n r, \qquad w' = t^{-n} w,$$
$C_- = \{ r = 0 \} \cup \{ r' = 0 \}$ and $C_+ = \{ w = 0 \} \cup \{ w' = 0 \}$. The fibre over $t = 0$ is $F_0 = V(t)$. Let $p \in F_0$ be the point $r = 0$, which lies on $C_-$, and $q \in F_0$ the point $w = 0$, which lies on $C_+$. For a $\mathbb{P}^1$-fibration $X \to B$ and a point $x$, $\operatorname{elm}_x X$ is the elementary transformation of Definition 2.1.10: blow up $x$ and contract the strict transform of the fibre through $x$.

**Proposition 10.5.14 (elementary transformations in charts).** Let $n \geq 0$.

1. The birational map $\psi_p \colon F_n \dashrightarrow F_{n+1}$ that is the identity on $V_1$ and is given on $V_0$ by $(r, t) \mapsto (r/t, t)$, equivalently $(w, t) \mapsto (tw, t)$, is the elementary transformation at $p$. It carries $C_-$ to the negative section of $F_{n+1}$.
2. For $n \geq 1$, the birational map $\psi_q \colon F_n \dashrightarrow F_{n-1}$ that is the identity on $V_1$ and is given on $V_0$ by $(w, t) \mapsto (w/t, t)$, equivalently $(r, t) \mapsto (tr, t)$, is the elementary transformation at $q$. For $n = 0$ the same formula gives $\operatorname{elm}_q F_0 \cong F_1$, with the roles of $a$ and $b$ exchanged.
3. Every point $x \in F_0 \setminus C_-$ is carried to $q$ by the automorphism $(w, t) \mapsto (w - w_0, t)$, $w' \mapsto w' - w_0 s^n$, of $F_n$ over $\mathbb{P}^1$, where $w_0 = w(x)$; this automorphism preserves $C_-$.

Lean: not yet in Lean.

In particular $\operatorname{elm}_x F_n \cong F_{n+1}$ for $x \in C_-$ and $\operatorname{elm}_x F_n \cong F_{n-1}$ for $x \notin C_-$ and $n \ge 1$, which is Corollary 2.1.12, now with explicit formulas.

**Proposition 10.5.15 (elementary transformations are links of type II).** Let $\pi \colon X \to B$ be a $\mathbb{P}^1$-fibration in the sense of Definition 2.1.10, $x \in X$ a closed point over $b \in B$, $Y = \operatorname{Bl}_x X$ with exceptional curve $E$, and $\tilde F$ the strict transform of the fibre $X_b$. Then $\pi$ and the induced $\pi' \colon \operatorname{elm}_x X \to B$ are Mori fibre spaces, $\rho(Y/B) = 2$ with $\overline{NE}(Y/B)$ spanned by $[E]$ and $[\tilde F]$, and
$$X \longleftarrow Y \longrightarrow \operatorname{elm}_x X$$
is a Sarkisov link of type II with $Z = Z' = Y$ and $S = S' = R = B$.

Lean: not yet in Lean.

**Theorem 10.5.16 (the Sarkisov program for surfaces, Iskovskikh).** Let $X \to S$ and $X' \to S'$ be Mori fibre spaces of smooth projective surfaces over $k$, and $\Phi \colon X \dashrightarrow X'$ a birational map. Then $\Phi$ is a composition of Sarkisov links followed by an isomorphism of Mori fibre spaces.

Lean: not yet in Lean.

For rational surfaces this is Iskovskikh's theorem (Isk96), proved there over any perfect field. Over an algebraically closed field the non-rational case reduces to the next corollary.

**Corollary 10.5.17 (fibrewise maps factor into links of type II).** Let $\pi_1 \colon X_1 \to B$ and $\pi_2 \colon X_2 \to B$ be $\mathbb{P}^1$-fibrations and $\varphi \colon X_1 \dashrightarrow X_2$ a birational map with $\pi_2 \circ \varphi = \pi_1$. Then $\varphi$ is a composition of links of type II over $B$ followed by an isomorphism over $B$.

Lean: not yet in Lean.

### Proof in words

An elementary transformation is a blow-up followed by a blow-down, and in the chart near the blown-up point it rescales the fibre coordinate by the coordinate $t$ of the base. This changes the twist $t^n$ in the gluing by one, up if the point lies on the negative section and down otherwise. The intermediate surface has two $(-1)$-curves over the special point, the exceptional curve and the strict transform of the old fibre, and these span its relative cone; contracting one gives the old surface and contracting the other gives the new one. That is exactly a link of type II. The factorization of fibrewise maps into elementary transformations, from the volume on surfaces, then becomes a factorization into links.

### Examples

**Example 10.5.18 (the quadratic transformation as four links).** Let $p_1, p_2, p_3 \in \mathbb{P}^2$ be non-collinear, $L_{ij}$ the line through $p_i$ and $p_j$, and $\sigma$ the standard quadratic transformation with these base points. Then $\sigma$ is the composite of four links.

1. Type I: blow up $p_1$. The result is $F_1 \to \mathbb{P}^1$, ruled by the strict transforms of the lines through $p_1$, with $C_- = E_1$, as in Example 10.5.4.
2. Type II: $p_2 \notin E_1$, so by Proposition 10.5.14 the elementary transformation at $p_2$ gives $F_0$. It blows up $p_2$ and contracts the strict transform of the fibre through $p_2$, which is $\tilde L_{12}$.
3. Type II: the point $p_3$ is not on $L_{12}$, so it survives as a point of $F_0$, and the elementary transformation there gives $F_1$. It blows up $p_3$ and contracts $\tilde L_{13}$.
4. Type III: contract the negative section of this $F_1$ to a point, giving $\mathbb{P}^2$.

To identify the negative section in step 4, work on $W = \operatorname{Bl}_{p_1, p_2, p_3} \mathbb{P}^2$, which dominates every surface in the chain. The last $F_1$ is $W$ with $\tilde L_{12}$ and $\tilde L_{13}$ contracted. On $W$, $\tilde L_{23}^2 = 1 - 2 = -1$, $\tilde L_{23} \cdot \tilde L_{12} = 1 - 1 = 0$ because the two lines meet only at $p_2$, and likewise $\tilde L_{23} \cdot \tilde L_{13} = 0$. So $\tilde L_{23}$ is disjoint from the contracted curves and is still a $(-1)$-curve on the last $F_1$, and it meets each fibre, the strict transform of a line through $p_1$, once. So it is $C_-$. The composite $\mathbb{P}^2 \dashrightarrow \mathbb{P}^2$ is resolved by $W$ and contracts $\tilde L_{12}$, $\tilde L_{13}$ and $\tilde L_{23}$, so it is $\sigma$ up to an automorphism of the target. The first link blows up $p_1$, a maximal singularity of the homaloidal transform by Example 10.5.12, as the program of the previous section prescribes.

**Example 10.5.19 (a link followed by its inverse).** In the charts of Proposition 10.5.14, $\psi_p$ carries $F_0 \setminus \{p\}$, the locus $\{t = 0, r \ne 0\}$, to the single point $\tilde r = \infty$, that is, to the point $\tilde w = 0$ of the new fibre, which is $q$ for $F_{n+1}$. The elementary transformation of $F_{n+1}$ at this point is $(\tilde w, t) \mapsto (\tilde w / t, t)$ by part 2, and the composite is $(w, t) \mapsto (tw, t) \mapsto (w, t)$, the identity. So the factorization into links is not unique: a link can be followed by its inverse. More generally $(r, t) \mapsto (r / t^m, t)$ is the composite of $m$ elementary transformations at the successive points $r = 0$ of the fibre over $t = 0$, and it maps $F_n$ to $F_{n + m}$.

**Example 10.5.20 (the quadric and the plane).** Let $x \in \mathbb{P}^1 \times \mathbb{P}^1$, and let $f_1, f_2$ be the two rulings through $x$. The projection from $x$, viewing $\mathbb{P}^1 \times \mathbb{P}^1$ as a quadric in $\mathbb{P}^3$, is a birational map to $\mathbb{P}^2$ that blows up $x$ and contracts $\tilde f_1$ and $\tilde f_2$. As links: the elementary transformation at $x$ with respect to $\mathrm{pr}_1$ blows up $x$ and contracts $\tilde f_1$, giving $F_1$ by Corollary 2.1.12, and the negative section of this $F_1$ is the image of $\tilde f_2$, a $(-1)$-curve; contracting it is a link of type III to $\mathbb{P}^2$. So the projection is a link of type II followed by a link of type III. With Example 10.5.5 this describes the passage between the Mori fibre spaces $\mathbb{P}^2$ and $\mathbb{P}^1 \times \mathbb{P}^1$ by links.

### Proof

*Proof of Proposition 10.5.14.* (1) Blow up $p$, the origin of $\operatorname{Spec} k[r, t] = V_0 \setminus C_+$. The blow-up has two charts. On the first, $r = \tilde r t$ with coordinates $(\tilde r, t)$; the exceptional curve is $\{ t = 0 \}$, and the strict transform $\tilde F_0$ of the fibre $\{ t = 0 \}$ does not meet this chart. On the second, $t = \hat t r$ with coordinates $(r, \hat t)$; the exceptional curve is $\{ r = 0 \}$ and $\tilde F_0 = \{ \hat t = 0 \}$. Contract $\tilde F_0$ by the morphism to $\operatorname{Spec} k[\tilde w, t]$ given on the second chart by $(r, \hat t) \mapsto (\tilde w, t) = (\hat t, \hat t r)$ and on $V_0 \setminus C_-$ by $(w, t) \mapsto (tw, t)$; it sends $\tilde F_0$ to the origin of $\operatorname{Spec} k[\tilde w, t]$ and is the blow-up of that point. The result is glued from $\operatorname{Spec} k[\tilde r, t]$ and $\operatorname{Spec} k[\tilde w, t]$ along $\tilde r \tilde w = 1$ over $U_0$, and from $V_1$ over $U_1$, with
$$r' = t^n r = t^{n+1} \tilde r, \qquad w' = t^{-n} w = t^{-n-1} \tilde w.$$
This is the gluing of $F_{n+1}$, with negative section $\{ \tilde r = 0 \} \cup \{ r' = 0 \}$, the image of $C_-$. Away from $F_0$ the map is $(r, t) \mapsto (r/t, t)$, the inverse of $(\tilde r, t) \mapsto (\tilde r t, t)$.

(2) The same computation with $r$ and $w$ exchanged blows up $q$, the origin of $\operatorname{Spec} k[w, t]$, contracts $\tilde F_0$, and gives the coordinate $\tilde w = w/t$ with
$$w' = t^{-n} w = t^{-(n-1)} \tilde w, \qquad r' = t^n r = t^{n-1} \tilde r,$$
the gluing of $F_{n-1}$ for $n \ge 1$. For $n = 0$ it gives $r' = t^{-1} \tilde r$, which after exchanging $a$ and $b$ is the gluing $w' = t \tilde w$ of $F_1$.

(3) The sections disjoint from $C_-$ are $w = g(t)$ with $\deg g \le n$, since then $w' = s^n g(1/s)$ is regular. The constant $g = w_0$ gives the section through $x$, and $(w, t) \mapsto (w - w_0, t)$, $w' \mapsto w' - w_0 s^n$ agree on the overlap and define an automorphism over $\mathbb{P}^1$ fixing $C_- = \{ w = \infty \}$ and carrying $x$ to $q$. $\square$

*Proof of Proposition 10.5.15.* The fibres of $\pi$ are algebraically equivalent, hence numerically equivalent, and every curve contracted by $\pi$ is a fibre, so $N_1(X/B)$ is spanned by the class of a fibre $F$ and $\rho(X/B) = 1$. Since $F \cong \mathbb{P}^1$ and $F^2 = 0$, adjunction gives $K_X \cdot F = -2$, so $-K_X$ is $\pi$-ample. A smooth surface is $\mathbb{Q}$-factorial and terminal, so $\pi$ is a Mori fibre space, and the same holds for $\pi'$ because $\operatorname{elm}_x X \to B$ is again a $\mathbb{P}^1$-fibration by Proposition 2.1.11. On $Y$, the fibres over points $b' \neq b$ are isomorphic to $\mathbb{P}^1$ and the fibre over $b$ is $E + \tilde F$, with $E^2 = \tilde F^2 = -1$ and $E \cdot \tilde F = 1$ by Proposition 2.1.11. So every curve contracted by $Y \to B$ has class in the cone spanned by $[E]$ and $[\tilde F]$, these two classes are linearly independent, since a relation $[\tilde F] = \lambda [E]$ would give $1 = \tilde F \cdot E = -\lambda$, so $[\tilde F] = -[E]$, which is impossible for two curves of positive degree against an ample divisor, and $\overline{NE}(Y/B)$ is the cone they span, with $\rho(Y/B) = 2$. Both are $(-1)$-curves, so $K_Y \cdot E = K_Y \cdot \tilde F = -1$ and both rays are $K_Y$-negative. The contraction of $[E]$ is the blow-down $Y \to X$ and the contraction of $[\tilde F]$ is $Y \to \operatorname{elm}_x X$, both divisorial. This is the diagram of type II in Definition 10.5.3 with $Z = Z' = Y$, the identity as the dashed map, and $S = S' = R = B$. $\square$

*Proof of Corollary 10.5.17.* By Theorem 2.1.13, $\varphi$ is a composite of elementary transformations $\varepsilon_1, \ldots, \varepsilon_m$ over $B$ followed by an isomorphism over $B$. Each $\varepsilon_i$ is a link of type II over $B$ by Proposition 10.5.15. $\square$

*Proof of Theorem 10.5.16 for non-rational surfaces.* By Definition P5.12.20 a Mori fibre space of a smooth projective surface is $\mathbb{P}^2$ over a point or a $\mathbb{P}^1$-bundle over a smooth curve. If $X$ is not rational, both $X \to S$ and $X' \to S'$ are $\mathbb{P}^1$-bundles over curves $B$ and $B'$ of genus $g \ge 1$, since a $\mathbb{P}^1$-bundle over $\mathbb{P}^1$ is rational. The composite $X \dashrightarrow X' \to B'$ is defined on an open set whose complement is finite, and it is constant on each fibre of $X \to B$ in that open set, since a rational curve admits no nonconstant map to a curve of positive genus. So there is a birational map $\beta \colon B \dashrightarrow B'$ with $\pi' \circ \Phi = \beta \circ \pi$, and $\beta$ is an isomorphism of smooth projective curves. Replacing $X' \to B'$ by $X' \to B' \xrightarrow{\beta^{-1}} B$, Corollary 10.5.17 applies. The rational case is Isk96. $\square$

### Exercises

1. (A) Use the charts of Proposition 10.5.14 to show that $\psi_p$ maps the positive section $C_+$ of $F_n$ to a section of $F_{n+1}$ through $q$ with self-intersection $n + 1$, and compute the image of the fibre $F_0$.
2. (A) Write the composite of the elementary transformations at $p$ and then at the point $\tilde r = 0$ of the new fibre over $t = 0$ in the charts, and identify the target.
3. (B) Let $x_1, x_2 \in F_n$ be distinct points of $C_-$ in distinct fibres. Compute $\operatorname{elm}_{x_2} \operatorname{elm}_{x_1} F_n$, and then compute the composite with $x_2$ replaced by a point not on $C_-$.
4. (B) Show that a link of type I in dimension 2 is always $\mathbb{P}^2 \leftarrow F_1 \to \mathbb{P}^1$ over a point, and that a link of type IV in dimension 2 is always the exchange of the rulings of $\mathbb{P}^1 \times \mathbb{P}^1$, over an algebraically closed field.
5. (B) Factor the de Jonquières map of degree $3$ of $\mathbb{P}^2$, given by cubics with a double point at $p_0$ and four simple base points in general position, into Sarkisov links, starting with the blow-up of $p_0$.
6. (C) Let $B$ be a smooth projective curve of genus $g \ge 1$ and $\mathcal{E}$ a rank two vector bundle on $B$. Show that every birational self-map of $\mathbb{P}(\mathcal{E})$ that commutes with the projection to $B$ is a composite of links of type II, and that for every rank two vector bundle $\mathcal{E}'$ on $B$ there is a chain of links of type II from $\mathbb{P}(\mathcal{E})$ to $\mathbb{P}(\mathcal{E}')$ over $B$.

### Lean

There is no Lean statement for this section. The Hirzebruch surfaces and their gluing are concrete enough to formalize directly; the general statement is the planned `MinimalModel.Sarkisov` of the next chapter.

### Notes and history

Elementary transformations of ruled surfaces go back to the Italian school, and their role in the classification of ruled surfaces is in Hartshorne, Section V.5 (Har77). Iskovskikh's survey (Isk96) proves the Sarkisov program for rational surfaces over perfect fields, lists the links, and uses the program to find generators and relations for groups of birational automorphisms; over an algebraically closed field the links of Example 10.5.18 and Example 10.5.20 are the ones that appear. The chart formulas $(r, t) \mapsto (r/t, t)$ and $(w, t) \mapsto (w/t, t)$ are the surface case of the toric description of elementary transformations: $F_n$ is the toric surface whose fan has rays $(1, 0)$, $(0, 1)$, $(-1, n)$ and $(0, -1)$, and an elementary transformation at a torus fixed point inserts one ray and removes another.
