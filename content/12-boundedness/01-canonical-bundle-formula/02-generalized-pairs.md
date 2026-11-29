---
title: The canonical bundle formula and generalized pairs
nodes: []
sources: [Amb04, FG14, Kaw98, BZ16, Bir19, KM98]
reads_with: [Amb04:0, FG14:1, BZ16:4]
requires: [1.5, 4.1, 4.2, 7.4, 7.5, 9.5, P7.5, P7.8]
level: advanced
kind: theorem
status: drafted
drafted_by: writer@claude-opus-5-5
reviewed_by: []
---
## The canonical bundle formula and generalized pairs

### Statement

The canonical bundle formula of Kawamata and Ambro says that the moduli part of an lc-trivial fibration becomes nef on a high model of the base. It is stated here as a theorem from the literature. Notation is that of Section 1.

**Theorem 12.1.10 (the moduli part is b-nef; Kawamata, Ambro, Fujino and Gongyo; cited).** Let $f \colon (X, B) \to Z$ be an lc-trivial fibration with $X$ and $Z$ projective, with discriminant b-divisor $\mathbf{B}$ and moduli b-divisor $\mathbf{M}$ (Lemma 12.1.6). Then there is a model $\sigma \colon Z' \to Z$ such that:

1. $\mathbf{K} + \mathbf{B}$ descends to $Z'$: $K_{Z'} + B_{Z'}$ is $\mathbb{Q}$-Cartier and $\mathbf{K} + \mathbf{B} = \overline{K_{Z'} + B_{Z'}}$;
2. $\mathbf{M}$ descends to $Z'$ and $M_{Z'}$ is nef. In particular $\mathbf{M}$ is b-nef.

Lean: not yet in Lean.

Ambro proves the theorem when $(X, B)$ is sub-klt over the generic point of $Z$ (Amb04, Theorem 0.2), after Kawamata (Kaw98, Theorem 2), and Fujino and Gongyo prove it in the generality of Definition 12.1.2 (FG14, Theorem 1.1). Any model over $Z'$ has the same two properties, because the traces of a b-divisor that descends are pullbacks.

**Conjecture 12.1.11 (b-semiampleness; Prokhorov and Shokurov).** In Theorem 12.1.10, $\mathbf{M}$ is b-semiample: $M_{Z'}$ is semiample on a suitable model $Z'$.

The conjecture is open in general. It holds when the general fibre is a curve (Prokhorov and Shokurov), and for elliptic fibrations it is part of Theorem 10.1.22, where $12 M$ is the pullback of $\mathcal{O}_{\mathbb{P}^1}(1)$ by the $j$-map.

The base of an lc-trivial fibration is thus a pair $(Z, B_Z)$ together with a divisor $M_Z$ that is nef only on a higher model. This is the structure of a generalized pair.

**Definition 12.1.12 (generalized pairs; Birkar and Zhang).** Let $S$ be a variety. A *generalized pair* $(X, B + M)$ over $S$ consists of a normal variety $X$ with a projective morphism $X \to S$, an effective $\mathbb{Q}$-divisor $B$ on $X$, and a b-divisor $\mathbf{M}$ on $X$ that descends to a model $\varphi \colon X' \to X$ with $X'$ normal and $M' = \mathbf{M}_{X'}$ a $\mathbb{Q}$-Cartier divisor nef over $S$, such that $K_X + B + M$ is $\mathbb{Q}$-Cartier, where $M = \mathbf{M}_X = \varphi_* M'$. The divisor $B$ is the *boundary part* and $\mathbf{M}$, or $M'$, the *nef part*. The model $X'$ may be replaced by any higher model, with $M'$ replaced by its pullback; in particular $X'$ may be taken to be a log resolution of $(X, B)$. A pair $(X, B)$ is the generalized pair with $\mathbf{M} = 0$.

**Definition 12.1.13 (generalized discrepancies).** Let $(X, B + M)$ be a generalized pair with data $\varphi \colon X' \to X$ and $M'$. Define the $\mathbb{Q}$-divisor $B'$ on $X'$ by
$$K_{X'} + B' + M' = \varphi^*(K_X + B + M), \qquad \varphi_* B' = B,$$
with $K_{X'}$ and $K_X$ given by one rational top form. Then $K_{X'} + B' = \varphi^*(K_X + B + M) - M'$ is $\mathbb{Q}$-Cartier, so $(X', B')$ is a sub-pair. For a divisor $E$ over $X$ the *generalized discrepancy* is $a(E, X, B + M) = a(E, X', B')$. The generalized pair is *generalized lc* (glc) if $a(E, X, B + M) \geq -1$ for every $E$, and *generalized klt* (gklt) if $a(E, X, B + M) > -1$ for every $E$.

The generalized discrepancy does not depend on the model $X'$. If $\psi \colon X'' \to X'$ is a higher model and $M'' = \psi^* M'$, the divisor $B''$ defined on $X''$ by the same formula satisfies $K_{X''} + B'' = \psi^*(K_{X'} + B')$ and $\psi_* B'' = B'$, so $(X'', B'')$ is the crepant pullback of $(X', B')$, and Proposition 4.1.14 gives $a(E, X'', B'') = a(E, X', B')$. Any two models of the data are dominated by a third.

**Lemma 12.1.14 (comparison with the pair).** Let $(X, B + M)$ be a generalized pair with data $\varphi \colon X' \to X$ and $M'$, and assume that $M$ is $\mathbb{Q}$-Cartier. Then $\varphi^* M - M'$ is effective and $\varphi$-exceptional, $K_X + B$ is $\mathbb{Q}$-Cartier, and for every divisor $E$ over $X$
$$a(E, X, B + M) = a(E, X, B) - \operatorname{mult}_E \overline{(\varphi^* M - M')} \leq a(E, X, B),$$
with equality for every $E$ if and only if $\mathbf{M}$ descends to $X$. In particular, if $(X, B + M)$ is glc (gklt), then $(X, B)$ is lc (klt).

Lean: not yet in Lean.

**Theorem 12.1.15 (the base of an lc-trivial fibration is a generalized pair).** Let $f \colon (X, B) \to Z$ be an lc-trivial fibration with $X$ and $Z$ projective, $B$ effective and $(X, B)$ lc, and let $\sigma \colon Z' \to Z$ be a model as in Theorem 12.1.10. Then $(Z, B_Z + M_Z)$, with data $Z'$ and $M_{Z'}$, is a generalized lc pair over a point. For every divisor $P$ over $Z$,
$$a(P, Z, B_Z + M_Z) = t_P - 1,$$
where $t_P$ is the threshold of Definition 12.1.4 on a model of $Z$ on which $P$ is a divisor. If $(X, B)$ is klt, then $(Z, B_Z + M_Z)$ is generalized klt.

Lean: not yet in Lean.

The next two results reduce a generalized klt pair to a klt pair, at the cost of an ample divisor.

**Lemma 12.1.16 (general members of a free linear system).** Let $(Y, \Delta)$ be a sub-pair, $V$ a base point free linear system of Cartier divisors on $Y$, and $G \in V$ a general member. If $(Y, \Delta)$ is sub-lc and $0 \leq c \leq 1$, then $(Y, \Delta + cG)$ is sub-lc. If $(Y, \Delta)$ is sub-klt and $0 \leq c < 1$, then $(Y, \Delta + cG)$ is sub-klt.

Lean: not yet in Lean.

**Proposition 12.1.17 (a generalized klt pair plus an ample divisor).** Let $(X, B + M)$ be a generalized klt pair with $X$ projective, and $A$ an ample $\mathbb{Q}$-divisor on $X$. Then there is an effective $\mathbb{Q}$-divisor $\Delta$ with $\Delta \sim_{\mathbb{Q}} B + M + A$ and $(X, \Delta)$ klt.

Lean: not yet in Lean.

**Theorem 12.1.18 (the minimal model program for generalized pairs; Birkar and Zhang).** Let $(X, B + M)$ be a projective $\mathbb{Q}$-factorial generalized klt pair with data $\varphi \colon X' \to X$ and $M'$.

1. Every $(K_X + B + M)$-negative extremal ray $R$ of $\overline{NE}(X)$ has a contraction $g \colon X \to Y$. If $g$ is small, the flip $X^+ \to Y$ of $R$ exists. If $g$ is divisorial, or a flip, the new variety, with the pushforward of $B$ and the same b-divisor $\mathbf{M}$, is a projective $\mathbb{Q}$-factorial generalized klt pair, and its generalized discrepancies are at least those of $(X, B + M)$.
2. (BZ16, Lemma 4.4; cited.) If $K_X + B + M$ is not pseudo-effective, a minimal model program on $K_X + B + M$ with scaling of an ample divisor terminates with a Mori fibre space.

Lean: not yet in Lean.

### Proof in words

Lemma 12.1.14 is the negativity lemma: the difference between the pullback of $M$ and the nef divisor $M'$ is effective, so adding a nef part can only make the singularities worse, and it makes them strictly worse exactly at the divisors where $\mathbf{M}$ does not descend. Theorem 12.1.15 is a translation: the crepant structure of Definition 12.1.13 for the base is the discriminant b-divisor, by Lemma 12.1.6, and its coefficients are $1 - t_P$ with $t_P \geq 0$ because the crepant pullbacks of $(X, B)$ are sub-lc. For Proposition 12.1.17, the pullback of $A$ is big, so it is an ample divisor plus an effective divisor $F$. A small multiple of $F$ does not spoil the klt condition, and the nef part $M'$ plus the ample part is ample, so it can be replaced by a general member of a free linear system with a small coefficient. Pushing down to $X$ gives the klt pair. Theorem 12.1.18 follows from this: an extremal ray that is negative for $K_X + B + M$ is negative for $K_X + B + M + \epsilon A$, which is $K_X + \Delta$ for a klt pair $(X, \Delta)$, and the cone, contraction and flip theorems of Volumes 7 and 9 apply to $(X, \Delta)$.

### Examples

**Example 12.1.19 (the singularities depend on the nef part).** Let $X = \mathbb{P}^2$, $p \in X$ a point, $\varphi \colon X' \to X$ the blow-up of $p$ with exceptional curve $E$, and $H$ the pullback of a line. The divisor $H - E$ is nef: it is the class of the strict transform of a line through $p$, which moves in a pencil without base points on $X'$. For a rational number $c \geq 0$, take $B = 0$ and $M' = c(H - E)$. Then $M = \varphi_* M' = c\ell$ for a line $\ell$, and $K_X + M$ is Cartier up to a multiple. Since $K_{X'} = \varphi^* K_X + E$,
$$B' = \varphi^*(K_X + M) - M' - K_{X'} = cH - c(H - E) - E = (c - 1) E.$$
So $a(E, X, B + M) = 1 - c$. The divisor $E$ is the only exceptional divisor of $\varphi$ and $(X', (c - 1)E)$ is snc, so by Theorem 4.2.12 and Theorem 4.2.14 the generalized pair is gklt for $c < 2$ and glc for $c \leq 2$, and it is not glc for $c > 2$. With the nef part $M' = c\ell$ on $X' = X$ instead, the same divisor $M = c\ell$ gives the klt pair $(\mathbb{P}^2, 0)$ and $a(E) = 1$, as in Lemma 12.1.14 with equality. The trace $M$ on $X$ is the same in both cases: the singularities of a generalized pair depend on the b-divisor $\mathbf{M}$, not on its trace on $X$.

**Example 12.1.20 (the base of Example 12.1.8).** In Example 12.1.8 the base is $Z = \mathbb{P}^1$, $B_Z = 0$ and $\deg M_Z = \frac12$. Every model of a smooth curve is the curve itself, since a proper birational morphism of normal curves is an isomorphism. So $\mathbf{B}$ and $\mathbf{M}$ descend to $Z$, and Theorem 12.1.10 says only that $\deg M_Z \geq 0$, which holds. The base is the generalized pair $(\mathbb{P}^1, 0 + M_Z)$ over a point, and $t_P = 1$ for every $P$, so all generalized discrepancies are $0$: it is generalized klt, as Theorem 12.1.15 predicts: $(X, B)$ is klt, because its boundary has coefficients $\frac12$ and its components meet transversally in pairs. It is not of the form $(\mathbb{P}^1, \Delta)$ with $\Delta$ attached to the fibres: the degree $\frac12$ of $M_Z$ comes from the variation of the cross-ratio, not from special fibres. By Proposition 12.1.17, $(\mathbb{P}^1, M_Z + A)$ is $\mathbb{Q}$-linearly a klt pair for every ample $A$; for instance $M_Z + \frac12 [0] \sim_{\mathbb{Q}} \frac12 [0] + \frac12 [1]$, which is klt.

### Proof

*Proof of Lemma 12.1.14.* The divisor $D = \varphi^* M - M'$ is $\mathbb{Q}$-Cartier, $-D = M' - \varphi^* M$ is $\varphi$-nef because $M'$ is nef over $S$, hence over $X$, and $\varphi^* M$ is trivial over $X$, and $\varphi_* D = M - M = 0$. By the negativity lemma (Theorem 1.5.22) $D \geq 0$; since $\varphi_* D = 0$, it is exceptional. Since $K_X + B + M$ and $M$ are $\mathbb{Q}$-Cartier, so is $K_X + B$. Let $B'_0$ be the crepant pullback of $(X, B)$ to $X'$. Then
$$K_{X'} + B' = \varphi^*(K_X + B) + \varphi^* M - M' = K_{X'} + B'_0 + D,$$
so $B' = B'_0 + D$. On a model $X''$ over $X'$ the same identity holds with $D$ replaced by its pullback, which is the trace of $\overline{D}$. Hence $a(E, X, B + M) = a(E, X, B) - \operatorname{mult}_E \overline{D}$, and $\operatorname{mult}_E \overline{D} \geq 0$. Equality for every $E$ means $\overline{D} = 0$, that is, $D = 0$, so $M' = \varphi^* M$ and $\mathbf{M} = \overline{M}$ descends to $X$; the converse is clear. The last statement follows, since the pair is lc (klt) if all $a(E, X, B) \geq -1$ (respectively $> -1$). $\square$

*Proof of Theorem 12.1.15.* The divisor $B_Z$ is effective by Lemma 12.1.5, part 3. By Theorem 12.1.10, $\mathbf{M}$ descends to $Z'$ and $M_{Z'}$ is nef, and $K_Z + B_Z + M_Z = L$ is $\mathbb{Q}$-Cartier by Definition 12.1.4. So $(Z, B_Z + M_Z)$ with data $Z'$ and $M_{Z'}$ is a generalized pair over a point. Let $Z'' \to Z'$ be a higher model on which $P$ is a divisor, with composite $\tau \colon Z'' \to Z$. By Lemma 12.1.6, part 4, $K_{Z''} + \mathbf{B}_{Z''} + \mathbf{M}_{Z''} = \tau^* L = \tau^*(K_Z + B_Z + M_Z)$, and $\mathbf{M}_{Z''}$ is the pullback of $M_{Z'}$. So the divisor $B''$ of Definition 12.1.13 on $Z''$ is $\mathbf{B}_{Z''}$, and $a(P, Z, B_Z + M_Z) = -\operatorname{mult}_P \mathbf{B}_{Z''} = t_P - 1$, with $t_P$ computed for the lc-trivial fibration $f'' \colon (X'', B_{X''}) \to Z''$ of Lemma 12.1.6, part 1. The sub-pair $(X'', B_{X''})$ is the crepant pullback of the lc pair $(X, B)$, so it is sub-lc by Proposition 4.1.14, and $t = 0$ is allowed in the supremum defining $t_P$. Hence $t_P \geq 0$ and $a(P) \geq -1$. If $(X, B)$ is klt, then $(X'', B_{X''})$ is sub-klt, the coefficients $b_E$ in Lemma 12.1.5, part 1, are all less than $1$, and $t_P = \min_E (1 - b_E)/m_E > 0$, so $a(P) > -1$. $\square$

*Proof of Lemma 12.1.16.* If $\dim Y = 1$, the variety $Y$ is a smooth curve, a general $G$ is a sum of distinct points outside $\operatorname{Supp} \Delta$, and the claim is that the coefficients stay at most $1$ (less than $1$). Let $\dim Y \geq 2$ and let $\mu \colon W \to Y$ be a log resolution of $(Y, \Delta)$ (Theorem 4.2.10), with $K_W + \Delta_W = \mu^*(K_Y + \Delta)$, and let $D$ be the reduced divisor with support $\operatorname{Supp} \Delta_W \cup \operatorname{Exc}(\mu)$, an snc divisor. The pullback system $\mu^* V$ is base point free, and the pullback of a general member of $V$ is a general member of $\mu^* V$. By Lemma P7.8.8, $\mu^* G$ is smooth, $D + \mu^* G$ is snc, and $\mu^* G$ has no component in common with $D$. The crepant pullback of $(Y, \Delta + cG)$ is $\Delta_W + c \mu^* G$, and $\mu$ is a log resolution of $(Y, \Delta + cG)$. The coefficients of $\Delta_W$ are at most $1$ (less than $1$) by Theorem 4.2.14, and $c \leq 1$ ($c < 1$), so Theorem 4.2.14 gives the claim. $\square$

*Proof of Proposition 12.1.17.* Let $\varphi \colon X' \to X$ be a log resolution of $(X, B)$ to which $\mathbf{M}$ descends, with $M' = \mathbf{M}_{X'}$ and $B'$ as in Definition 12.1.13. Since the pair is gklt, $(X', B')$ is sub-klt. The divisor $\varphi^* A$ is nef, and it is big by Theorem P7.7.7, since $(\varphi^* A)^n = A^n > 0$. By Corollary P7.5.4 there are an integer $m \geq 1$, an ample divisor $H_0$ on $X'$ and an effective divisor $F_0$ with $m \varphi^* A \sim H_0 + F_0$. Put $H = H_0/m$ and $F = F_0/m$, so $\varphi^* A \sim_{\mathbb{Q}} H + F$.

Let $\psi \colon W \to X'$ be a log resolution of $(X', B' + F)$. The crepant pullback of $(X', B' + \delta F)$ to $W$ is $B_W + \delta \psi^* F$, where $B_W$, the crepant pullback of $(X', B')$, has all coefficients less than $1$. Only finitely many prime divisors occur, so for a rational $\delta \in (0, 1]$ small enough all coefficients of $B_W + \delta \psi^* F$ are less than $1$, and $(X', B' + \delta F)$ is sub-klt by Theorem 4.2.14. The divisor $N = M' + (1 - \delta) \varphi^* A + \delta H$ is the sum of two nef divisors and an ample one, so it is ample. Take an integer $q \geq 2$ such that $qN$ is a very ample Cartier divisor and a general $G_0 \in |qN|$. By Lemma 12.1.16 with $c = 1/q$, the sub-pair $(X', \Gamma)$ with $\Gamma = B' + \delta F + G_0/q$ is sub-klt. Now
$$M' + \varphi^* A \sim_{\mathbb{Q}} M' + (1 - \delta) \varphi^* A + \delta H + \delta F = N + \delta F \sim_{\mathbb{Q}} G_0/q + \delta F,$$
so $K_{X'} + \Gamma \sim_{\mathbb{Q}} K_{X'} + B' + M' + \varphi^* A = \varphi^*(K_X + B + M + A)$. Write $K_{X'} + \Gamma - \varphi^*(K_X + B + M + A) = \frac1r \operatorname{div}(h)$ for an integer $r \geq 1$ and a rational function $h$. Put $\Delta = \varphi_* \Gamma = B + \delta \varphi_* F + \varphi_* G_0/q$, which is effective. Pushing forward gives $K_X + \Delta = K_X + B + M + A + \frac1r \operatorname{div}(h)$, so $K_X + \Delta$ is $\mathbb{Q}$-Cartier, $\Delta \sim_{\mathbb{Q}} B + M + A$, and $\varphi^*(K_X + \Delta) = \varphi^*(K_X + B + M + A) + \frac1r \operatorname{div}(h) = K_{X'} + \Gamma$. So $(X', \Gamma)$ is the crepant pullback of $(X, \Delta)$, and $(X, \Delta)$ is klt by Proposition 4.1.14. $\square$

*Proof of Theorem 12.1.18, part 1.* Let $A$ be an ample divisor. The ray $R$ is spanned by a class $\gamma$ with $(K_X + B + M) \cdot \gamma < 0$, so there is a rational $\epsilon > 0$ with $(K_X + B + M + \epsilon A) \cdot \gamma < 0$. By Proposition 12.1.17 there is a klt pair $(X, \Delta)$ with $K_X + \Delta \sim_{\mathbb{Q}} K_X + B + M + \epsilon A$. Then $R$ is a $(K_X + \Delta)$-negative extremal ray, so it has a contraction $g \colon X \to Y$ by Theorem 7.4.6 and Theorem 7.5.2. Since $X$ is $\mathbb{Q}$-factorial and $g$ contracts a ray, every $\mathbb{Q}$-Cartier divisor that is $g$-numerically trivial is the pullback of a $\mathbb{Q}$-Cartier divisor on $Y$ (Theorem 7.5.2), and $N^1(X/Y)$ has dimension $1$. So $K_X + B + M \sim_{\mathbb{Q}, Y} \lambda (K_X + \Delta)$ for a rational $\lambda > 0$. If $g$ is small, the flip of $(X, \Delta)$ over $Y$ exists by Corollary 9.5.15; it is $\operatorname{Proj}_Y \bigoplus_m g_* \mathcal{O}_X(m d (K_X + \Delta))$ for $d$ divisible enough, and the same algebra up to a twist by a divisor from $Y$ and a change of grading computes the flip of $K_X + B + M$. The new variety is $\mathbb{Q}$-factorial as for pairs (KM98, Propositions 3.36 and 3.37). Let $p \colon W \to X$ and $q \colon W \to X^+$ be a common resolution that dominates $X'$, with the nef part $M_W$ the pullback of $M'$; this gives the data of the new generalized pair, and $K_{X^+} + B^+ + M^+$ is $\mathbb{Q}$-Cartier because $X^+$ is $\mathbb{Q}$-factorial. The divisor $p^*(K_X + B + M) - q^*(K_{X^+} + B^+ + M^+)$ is effective and its support contains the exceptional divisors of $q$ over the flipped locus: the proof of KM98, Lemma 3.38, uses only the negativity lemma (Theorem 1.5.22) and applies word for word. Hence the generalized discrepancies do not decrease, and the new pair is gklt. The divisorial case is the same. $\square$

### Exercises

1. (A) In Example 12.1.19 add the boundary $B = b \ell_0$, where $\ell_0$ is a line through $p$ and $0 \leq b \leq 1$. Compute $B'$ and show that the generalized pair is glc if and only if $b + c \leq 2$, and gklt if and only if $b < 1$ and $b + c < 2$.
2. (A) Let $(X, B + M)$ be a generalized pair whose nef part descends to $X$ itself, $X' = X$. Show that it is glc (gklt) if and only if $(X, B)$ is lc (klt), and compare with Lemma 12.1.14.
3. (B) Let $X = X'$ be the blow-up of $\mathbb{P}^2$ at $p$, with the notation of Example 12.1.19, $B = 0$ and $M' = c(H - E)$ with $c > 0$. Compute $(K_X + M') \cdot E$ and $(K_X + M') \cdot (H - E)$, decide for which $c$ each of the two extremal rays of $\overline{NE}(X)$ is negative, and check that contracting $E$ when it is negative gives the generalized pair of Example 12.1.19 with $a(E) = 1 - c > 0$, as part 1 of Theorem 12.1.18 predicts.
4. (B) Let $f$ be the product fibration of Example 12.1.7, with $Z$ projective and $(Z, D)$ lc with $D \geq 0$. Show that the generalized pair of Theorem 12.1.15 is the pair $(Z, D)$, with $\mathbf{M} = 0$, and that $a(P, Z, D + 0) = t_P - 1$ is the discrepancy of $(Z, D)$.
5. (B) Let $(X, B + M)$ be a generalized klt pair such that $M'$ is semiample. Show, without an ample divisor, that there is an effective $\Delta \sim_{\mathbb{Q}} B + M$ with $(X, \Delta)$ klt. Explain why Conjecture 12.1.11 would reduce the base of an lc-trivial fibration with $(X, B)$ klt to a klt pair.
6. (C) In Example 12.1.19, let $C \subset \mathbb{P}^2$ be a cuspidal cubic with its cusp at $p$. The *generalized lc threshold* of $C$ is the largest $t$ such that $(\mathbb{P}^2, tC + M)$, with the nef part $c(H - E)$, is glc. Using the three blow-ups of Example 4.6.7, show that it is $\frac56 - \frac{c}{3}$ for $0 \leq c \leq 1$ and $1 - \frac{c}{2}$ for $1 \leq c \leq 2$.

### Lean

None of the theorems of this section is in Lean. The map has the definitions: `MinimalModel.GenPair` is a generalized pair with its nef part, and `MinimalModel.IsGenLc` is the condition glc of Definition 12.1.13, written with log discrepancies.

### Notes and history

Kawamata proved the nefness of the moduli part on a suitable model for klt fibrations with a smooth base and snc discriminant, as a step in his subadjunction theorem (Kaw98). Ambro introduced lc-trivial fibrations and proved Theorem 12.1.10 for fibrations that are sub-klt over the generic point (Amb04), and later that the moduli b-divisor is b-nef and abundant in that case (Amb05). Fujino and Gongyo removed the klt condition (FG14). Conjecture 12.1.11 is the b-semiampleness conjecture of Prokhorov and Shokurov. Generalized pairs were introduced by Birkar and Zhang (BZ16) for the effectivity of Iitaka fibrations, where the base of the Iitaka fibration carries such a structure; their Section 4 develops the minimal model program, and Lemma 4.4 there is part 2 of Theorem 12.1.18. Birkar's proof of the boundedness of complements (Bir19) uses generalized pairs throughout, because the base of a Mori fibre space is a generalized pair and not a pair.
