---
title: The Sarkisov program in dimension 3
nodes: []
sources: [Cor95, KM98, Isk96]
reads_with: [Cor95:4, Cor95:5, KM98:3]
requires: [4.6, 8.5, 10.4]
level: advanced
kind: theorem
status: drafted
drafted_by: writer@claude-opus-5-5
reviewed_by: []
---
## The Sarkisov program in dimension 3

### Statement

Let $X$ be a normal $\mathbb{Q}$-factorial variety and $\mathcal{H}$ a mobile linear system on $X$, that is, a linear system without fixed components. For a prime divisor $E$ over $X$, with centre on a birational model $p \colon W \to X$, let $\operatorname{mult}_E \mathcal{H}$ be the coefficient of $E$ in $p^* H - H_W$, where $H$ is a general member of $\mathcal{H}$ and $H_W$ its strict transform. For $t \ge 0$ the *discrepancy* of $E$ with respect to $(X, t\mathcal{H})$ is
$$a(E, X, t\mathcal{H}) = a(E, X) - t \operatorname{mult}_E \mathcal{H},$$
and $(X, t\mathcal{H})$ is *canonical* if $a(E, X, t\mathcal{H}) \ge 0$ for every exceptional $E$. Equivalently, $(X, tH)$ is canonical for a general member $H$, computed on a log resolution of $\mathcal{H}$.

**Definition 10.5.8 (the Sarkisov degree, Corti).** Let $\varphi \colon X \to S$ and $\varphi' \colon X' \to S'$ be Mori fibre spaces of $\mathbb{Q}$-factorial terminal varieties, with $\Delta = \Delta' = 0$, and $\Phi \colon X \dashrightarrow X'$ a birational map. Fix a rational number $\mu' > 0$ and a very ample complete linear system $\mathcal{H}' = | -\mu' K_{X'} + \varphi'^* A' |$, with $A'$ ample on $S'$ and the divisor Cartier. Let $\mathcal{H} = \Phi^{-1}_* \mathcal{H}'$ be the *homaloidal transform*, the mobile linear system of strict transforms of the members of $\mathcal{H}'$.

1. The *quasi-effective threshold* $\mu$ is the number with $K_X + \frac1\mu \mathcal{H} \equiv_S 0$, that is, $\mathcal{H} \equiv_S -\mu K_X$.
2. The *canonical threshold* is $c = \max \{ t \ge 0 : (X, t\mathcal{H}) \text{ is canonical} \}$, with $c = +\infty$ if $\operatorname{mult}_E \mathcal{H} = 0$ for every exceptional $E$, for instance if $\mathcal{H}$ is base point free.
3. $e$ is the number of exceptional divisors $E$ over $X$ with $a(E, X, c\mathcal{H}) = 0$, and $e = 0$ if $c = +\infty$.

The *Sarkisov degree* of $\Phi$ is the triple $(\mu, c, e)$. Following Cor95, degrees are compared lexicographically, with $\mu$ first, then $c$ with the reverse order, then $e$: the degree drops if $\mu$ drops, or $\mu$ is unchanged and $c$ grows, or $\mu$ and $c$ are unchanged and $e$ drops.

**Lemma 10.5.9 (the thresholds are well defined).** In Definition 10.5.8 the number $\mu$ exists, is unique, rational and positive, $c$ is a positive rational number or $+\infty$, and $e$ is finite.

Lean: not yet in Lean.

**Theorem 10.5.10 (the Noether-Fano inequality for Picard number one).** Let $X$ and $X'$ be $\mathbb{Q}$-factorial terminal projective varieties with $\rho(X) = \rho(X') = 1$ and $-K_X$, $-K_{X'}$ ample, and let $\Phi \colon X \dashrightarrow X'$ be birational. Let $\mathcal{H}'$ be a base point free mobile linear system with $\mathcal{H}' \equiv -\mu' K_{X'}$ for a rational $\mu' > 0$, let $\mathcal{H} = \Phi^{-1}_* \mathcal{H}'$, and let $\mu$ be defined by $\mathcal{H} \equiv -\mu K_X$. Then:

1. $\mu \ge \mu'$;
2. if $(X, \frac1\mu \mathcal{H})$ is canonical, then $\mu = \mu'$ and $\Phi$ is an isomorphism.

Lean: not yet in Lean.

Part 2 is the contrapositive form used in practice: if $\Phi$ is not an isomorphism, then $(X, \frac1\mu \mathcal{H})$ is not canonical, so $c < \frac1\mu$, and there is a divisor $E$ over $X$ with $\operatorname{mult}_E \mathcal{H} > \mu \, a(E, X)$, a *maximal singularity* of $\mathcal{H}$. For the general version, with Mori fibre spaces over arbitrary bases and the condition that $K_X + \frac1\mu \mathcal{H}$ be nef in place of $\rho(X) = 1$, see Cor95, Section 4.

**Theorem 10.5.11 (the Sarkisov program for 3-folds, Corti).** Let $\varphi \colon X \to S$ and $\varphi' \colon X' \to S'$ be Mori fibre spaces of $\mathbb{Q}$-factorial terminal 3-folds, and $\Phi \colon X \dashrightarrow X'$ a birational map. Then $\Phi$ is a composition of Sarkisov links in the sense of Definition 10.5.3, followed by an isomorphism of Mori fibre spaces, that is, an isomorphism $X_N \to X'$ over an isomorphism $S_N \to S'$.

Lean: not yet in Lean.

This is the main theorem of Cor95. The links in Corti's theorem are between terminal Mori fibre spaces, and the divisorial contractions and flips that occur are those of terminal 3-folds. The theorem for all dimensions, for klt pairs, is the subject of the next chapter.

### Proof in words

This is an outline of Corti's argument, not a proof; the steps that rely on the 3-fold minimal model program are cited from Cor95.

The program untwists $\Phi$ one link at a time. Fix $\mathcal{H}'$ and compute the degree $(\mu, c, e)$ of $\Phi$. There are three cases.

If $c < \frac1\mu$, the pair $(X, \frac1\mu \mathcal{H})$ is not canonical. Corti shows, using the 3-fold program, that there is a divisorial contraction $Z \to X$ from a $\mathbb{Q}$-factorial terminal 3-fold that extracts one divisor $E$ with $a(E, X, c\mathcal{H}) = 0$, a *maximal extraction*. Then $\rho(Z/S) = 2$, and the two-ray game on $Z$ over $S$ ends either with a Mori fibre space over a variety $S_1 \to S$, a link of type I, or with a divisorial contraction to a Mori fibre space over $S$, a link of type II. The composite $X_1 \dashrightarrow X'$ has smaller degree: either $\mu$ drops, or $\mu$ stays, $c$ stays and $e$ drops.

If $c \ge \frac1\mu$ but $K_X + \frac1\mu \mathcal{H}$ is not nef, the divisor is trivial over $S$ and negative on some curve, so there is an extremal ray of $\overline{NE}(S)$ against which it is negative, with contraction $S \to T$. The two-ray game on $X$ over $T$ gives a link of type III or IV, and $\mu$ drops.

If $c \ge \frac1\mu$ and $K_X + \frac1\mu \mathcal{H}$ is nef, the general Noether-Fano inequality says that $\Phi$ is an isomorphism of Mori fibre spaces, and the program stops.

Termination is the hard part. Corti shows that the values of $\mu$ along the program have bounded denominators, so $\mu$ can drop only finitely often. With $\mu$ fixed, he shows that $c$ takes only finitely many values in the course of the program, and that $e$ drops at a link where $\mu$ and $c$ do not change. So the degree drops only finitely many times, and the program terminates.

### Examples

**Example 10.5.12 (the degree of the standard quadratic transformation).** Let $X = X' = \mathbb{P}^2$, both Mori fibre spaces over a point, and $\Phi = \sigma$ the standard quadratic transformation $[x : y : z] \mapsto [yz : xz : xy]$, with base points $p_1, p_2, p_3$ the coordinate points. Take $\mathcal{H}' = |\mathcal{O}(1)|$. Since $-K_{\mathbb{P}^2} = 3L$, $\mu' = \frac13$. The homaloidal transform $\mathcal{H}$ is the net of conics through $p_1, p_2, p_3$, so $\mathcal{H} \equiv 2L \equiv -\frac23 K$ and $\mu = \frac23 \ge \frac13 = \mu'$, as part 1 of Theorem 10.5.10 predicts. The blow-up of $p_i$ has exceptional curve $E_i$ with $a(E_i, \mathbb{P}^2) = 1$ and $\operatorname{mult}_{E_i} \mathcal{H} = 1$. General conics through the three points have distinct tangents at each $p_i$, so on $W = \operatorname{Bl}_{p_1, p_2, p_3} \mathbb{P}^2$ the strict transform of $\mathcal{H}$ is base point free, and every other exceptional divisor $F$ over $\mathbb{P}^2$ has $a(F, \mathbb{P}^2, t\mathcal{H}) \ge a(F, W) + (1 - t) \operatorname{mult}_F (E_1 + E_2 + E_3) > 0$ for $t \le 1$. So $c = 1$ and $e = 3$, the curves $E_1, E_2, E_3$. Since $\frac1\mu = \frac32 > 1 = c$, the pair $(\mathbb{P}^2, \frac32 \mathcal{H})$ is not canonical, as part 2 of Theorem 10.5.10 requires for a map that is not an isomorphism: $a(E_i, \mathbb{P}^2, \frac32 \mathcal{H}) = -\frac12$, and each $p_i$ is a maximal singularity. The program starts by blowing up one $p_i$, which is the link of type I of Example 10.5.4. The full chain of links is in the next section.

**Example 10.5.13 (the degree of the projection of the quadric).** Let $\Phi = \pi_p \colon Q \dashrightarrow \mathbb{P}^3$ be the projection of Example 10.5.7 and $\mathcal{H}' = |\mathcal{O}_{\mathbb{P}^3}(1)|$, so $\mu' = \frac14$. The homaloidal transform is the system of hyperplane sections of $Q$ through $p$, so $\mathcal{H} \equiv \mathcal{O}_Q(1) \equiv -\frac13 K_Q$ and $\mu = \frac13 \ge \frac14$. On $Z = \operatorname{Bl}_p Q$ with exceptional divisor $E$, $a(E, Q) = 2$ and $\operatorname{mult}_E \mathcal{H} = 1$, so $a(E, Q, t\mathcal{H}) = 2 - t$. The strict transform of $\mathcal{H}$ on $Z$ is $g^* |\mathcal{O}(1)|$, base point free, so as in Example 10.5.12 every other exceptional divisor has positive discrepancy for $t \le 2$. Hence $c = 2$ and $e = 1$. Since $\frac1\mu = 3 > 2$, the pair $(Q, 3\mathcal{H})$ is not canonical, with $a(E, Q, 3\mathcal{H}) = -1$. The maximal extraction is $Z \to Q$, and the two-ray game on $Z$ is the link of type II of Example 10.5.7, which ends at $\mathbb{P}^3$ and untwists $\Phi$ in one step.

### Proof

*Proof of Lemma 10.5.9.* By Lemma 10.5.2, $\overline{NE}(X/S)$ is a $K_X$-negative ray $R$, spanned by the class of a curve $C$ in a fibre, and $N^1(X/S)$, the quotient of $N^1(X)$ by the classes vanishing on $R$, is a line. A divisor $D$ is $\equiv_S \lambda K_X$ exactly when $D \cdot C = \lambda K_X \cdot C$, so $\mu = -H \cdot C / K_X \cdot C$ for $H \in \mathcal{H}$, which is rational. It is not zero: otherwise $H$ would be trivial on all curves in fibres, the rational map defined by $\mathcal{H}$ would contract the general fibre of $\varphi$, which is positive dimensional, and this map is $\Phi$ followed by the embedding defined by $\mathcal{H}'$, which is birational. A mobile system has $H \cdot C \ge 0$ for a curve $C$ through a general point of a general fibre, so $\mu > 0$. For $c$: take a log resolution $p \colon W \to X$ of $\mathcal{H}$ with exceptional divisors $E_1, \ldots, E_k$, so that the strict transform $\mathcal{H}_W$ is base point free, and put $a_i = a(E_i, X, t\mathcal{H})$. Since $X$ is terminal, $a(E_i, X) > 0$ for all $i$. A prime divisor $F$ exceptional over $W$ has $\operatorname{mult}_F \mathcal{H}_W = 0$, so $a(F, X, t\mathcal{H}) = a(F, W) + \sum_i a_i \operatorname{mult}_F E_i$, which is at least $a(F, W) \ge 1$ when all $a_i \ge 0$. Hence $(X, t\mathcal{H})$ is canonical if and only if all $a_i \ge 0$, and $c$ is the minimum of $a(E_i, X)/\operatorname{mult}_{E_i} \mathcal{H}$ over the $i$ with $\operatorname{mult}_{E_i} \mathcal{H} > 0$, a positive rational number, or $+\infty$ if there is no such $i$. The same computation shows that the divisors with $a(E, X, c\mathcal{H}) = 0$ are among $E_1, \ldots, E_k$, so $e \le k$. $\square$

*Proof of Theorem 10.5.10.* Let $p \colon W \to X$ and $q \colon W \to X'$ be a common resolution with $W$ smooth and $q = \Phi \circ p$. Write $H_W$ for the strict transform on $W$ of a general member $H' \in \mathcal{H}'$; since $\mathcal{H}'$ is base point free, $H_W = q^* H'$, and $H_W$ is also the strict transform of the corresponding $H \in \mathcal{H}$. Then for every $t \ge 0$
$$K_W + tH_W = p^*(K_X + tH) + \sum_E a(E, X, t\mathcal{H}) \, E = q^*(K_{X'} + tH') + \sum_F b_F F,$$
where $E$ runs over the $p$-exceptional prime divisors, $F$ over the $q$-exceptional ones, and $b_F = a(F, X') > 0$ since $X'$ is terminal.

Two facts about a birational morphism $p \colon W \to X$ onto a $\mathbb{Q}$-factorial projective variety are used. First, if $D \equiv 0$ on $W$ then $p_* D \equiv 0$: the divisor $B = D - p^* p_* D$ is $p$-exceptional and numerically trivial over $X$, so $B$ and $-B$ are effective by the negativity lemma (KM98, Lemma 3.39), $B = 0$, and $p_* D \cdot \Gamma = D \cdot \Gamma' / d$ for a curve $\Gamma'$ with $p_* \Gamma' = d \Gamma$, $d > 0$. Second, $\rho(W) = \rho(X) + k$ with $k$ the number of $p$-exceptional prime divisors: every $D$ on $W$ is $p^* p_* D$ plus an exceptional divisor, and a relation $p^* M \equiv \sum c_E E$ forces $\sum c_E E = 0$ by the negativity lemma and then $M \equiv 0$ by the first fact.

For part 1 put $t' = \frac1{\mu'}$. Since $K_{X'} + t'H' \equiv 0$, the class $K_W + t'H_W$ is numerically equivalent to $\sum b_F F$. Push forward by $p$: by the first fact, $K_X + t'H \equiv p_* \sum b_F F$, an effective divisor. But $K_X + t'H \equiv (1 - \mu/\mu') K_X$ and $-K_X$ is ample, so an effective divisor in this class has $(1 - \mu/\mu') K_X \cdot A^{n-1} \ge 0$ for $A$ ample, which gives $1 - \mu/\mu' \le 0$, that is, $\mu \ge \mu'$.

For part 2 put $t = \frac1\mu$ and $a_E = a(E, X, t\mathcal{H}) \ge 0$. Then $K_W + tH_W \equiv \sum a_E E$, effective. Push forward by $q$: $K_{X'} + tH' \equiv (1 - \mu'/\mu) K_{X'}$ is numerically equivalent to the effective divisor $q_* \sum a_E E$, so as above $\mu' \ge \mu$. With part 1, $\mu = \mu'$, so $K_{X'} + tH' \equiv 0$ as well, and
$$\sum_E a_E E \equiv \sum_F b_F F.$$
Applying $q_*$ gives $q_* \sum_E a_E E \equiv 0$, an effective divisor on $X'$, which is zero by Lemma 10.4.9; so every $E$ with $a_E > 0$ is $q$-exceptional. Applying $p_*$ gives $p_* \sum_F b_F F = 0$ in the same way, and since every $b_F > 0$, every $q$-exceptional $F$ is $p$-exceptional. By the second fact the numbers of $p$-exceptional and $q$-exceptional divisors are both $\rho(W) - 1$, so the two sets are equal, and $\Phi$ is an isomorphism in codimension one. Then $\Phi_* K_X = K_{X'}$, and $\Phi$ induces isomorphisms $H^0(X, -mK_X) \cong H^0(X', -mK_{X'})$ for all $m$, since sections of a divisorial sheaf on a normal variety are determined off a closed set of codimension two. Both anticanonical divisors are ample, so $X = \operatorname{Proj} R(X, -K_X) \cong \operatorname{Proj} R(X', -K_{X'}) = X'$, and this isomorphism agrees with $\Phi$ where $\Phi$ is defined. $\square$

### Exercises

1. (A) In Example 10.5.12 take $\mathcal{H}' = |\mathcal{O}(2)|$ instead, so $\mu' = \frac23$. Compute $\mathcal{H}$, $\mu$, $c$ and $e$, and check that the conclusions of Theorem 10.5.10 are unchanged.
2. (A) Let $\Phi$ be an automorphism of $\mathbb{P}^n$ and $\mathcal{H}' = |\mathcal{O}(1)|$. Compute the degree $(\mu, c, e)$ of $\Phi$ and check part 2 of Theorem 10.5.10.
3. (B) Let $\Phi \colon \mathbb{P}^2 \dashrightarrow \mathbb{P}^2$ be a de Jonquières map of degree $d$, given by curves of degree $d$ with a point $p_0$ of multiplicity $d - 1$ and $2d - 2$ simple base points. Compute $\mu$ for $\mathcal{H}' = |\mathcal{O}(1)|$, show that $p_0$ is a maximal singularity for $d \ge 2$, and find $c$.
4. (B) Show that the condition $\rho(X') = 1$ cannot be dropped from Theorem 10.5.10, by taking $X = \mathbb{P}^2$, $X' = \mathbb{F}_1$, $\Phi$ the inverse of the blow-up and $\mathcal{H}' = |-K_{\mathbb{F}_1}|$: compute $\mathcal{H}$ and $\mu$, check that $(X, \frac1\mu \mathcal{H})$ is canonical, and locate the step of the proof that fails.
5. (B) Show that part 2 of Theorem 10.5.10 fails if canonical is replaced by klt: for the standard quadratic transformation of Example 10.5.12, show that $(\mathbb{P}^2, \frac32 \mathcal{H})$ is klt, computing on $\operatorname{Bl}_{p_1, p_2, p_3} \mathbb{P}^2$, although the map is not an isomorphism.
6. (C) Let $X \subseteq \mathbb{P}^4$ be a smooth quartic 3-fold, so $\rho(X) = 1$ and $-K_X = \mathcal{O}_X(1)$. Use Theorem 10.5.10 to show that for every birational map $\Phi \colon X \dashrightarrow X'$ to a terminal $\mathbb{Q}$-factorial Fano 3-fold $X'$ with $\rho(X') = 1$ that is not an isomorphism, $\mathcal{H}$ has a maximal singularity, and state what Iskovskikh and Manin proved about such maximal singularities.

### Lean

There is no Lean statement for this section. Corti's theorem is the 3-fold terminal case of the Sarkisov program, whose planned Lean statement `MinimalModel.Sarkisov` is discussed in the next chapter. The Sarkisov degree is not formalised.

### Notes and history

The Noether-Fano inequality goes back to Noether's attempted proof that the Cremona group of the plane is generated by linear and quadratic maps, and in its modern form to Fano's study of quartic 3-folds. Iskovskikh and Manin used it in 1971 to prove that a smooth quartic 3-fold is not rational, the first case of birational rigidity, and Iskovskikh used it for rational surfaces (Isk96). Corti's paper (Cor95) gave the general form for Mori fibre spaces, the Sarkisov degree and the proof of the program for terminal 3-folds; the ordering of the degree and the finiteness of the values of $c$ along the program are in the later sections of Cor95. The definitions here follow Cor95 with the conventions of Volume 4 for discrepancies.
