---
title: The delta-invariant and the alpha-invariant
nodes: []
sources: [FO18, BJ20, Fuj19, Tia87, OS12, LXZ22, Xu25, Laz04]
reads_with: [BJ20:4, FO18:1, Xu25:3]
requires: [4.2, 4.6, P7.7, 14.1]
level: research
kind: theorem
status: drafted
drafted_by: writer@claude-opus-5-5
reviewed_by: []
---
## The delta-invariant and the alpha-invariant

### Statement

Throughout, $X$ is a Fano variety of dimension $n$, index $r$ and volume $V$, and $V_m = H^0(X, -mK_X)$ has dimension $N_m$ for $m$ divisible by $r$. Prime divisors over $X$ and the invariants $A_X$, $S_X$, $T_X$ are those of Definition 14.2.1. For an effective $\mathbb{Q}$-Cartier divisor $D$ on $X$, $\operatorname{lct}(X; D)$ is the log canonical threshold of Definition 4.6.1, so that $\operatorname{lct}(X; D) = \inf_E A_X(E) / \operatorname{ord}_E(D)$ over the prime divisors $E$ over $X$ with $\operatorname{ord}_E(D) > 0$.

**Definition 14.2.11 (basis type divisors, $\delta_m$ and $\delta$).** Let $m$ be divisible by $r$ with $N_m > 0$.

1. An *$m$-basis type divisor* is a $\mathbb{Q}$-divisor $D = \frac{1}{m N_m} \sum_{i=1}^{N_m} \operatorname{div}(s_i)$, where $s_1, \dots, s_{N_m}$ is a basis of $V_m$. Then $D \sim_{\mathbb{Q}} -K_X$ and $D$ is effective.
2. For a prime divisor $E$ over $X$, $S_m(E) = \max_D \operatorname{ord}_E(D)$ over $m$-basis type divisors $D$.
3. $\delta_m(X) = \inf_D \operatorname{lct}(X; D)$ over $m$-basis type divisors $D$.
4. The *$\delta$-invariant* (or *stability threshold*) is $\delta(X) = \inf_E \frac{A_X(E)}{S_X(E)}$ over prime divisors $E$ over $X$.

**Lemma 14.2.12 (the expected vanishing order in degree $m$).** Let $E$ be a prime divisor over $X$ and $F_E^\bullet$ its filtration (Definition 14.2.5).

1. For every basis $s_1, \dots, s_{N_m}$ of $V_m$, $\sum_i \operatorname{ord}_E(s_i) \leq \sum_{\lambda \geq 1} \dim F_E^\lambda V_m$, with equality if the basis is compatible with $F_E^\bullet$, that is, if each $F_E^\lambda V_m$ is spanned by the $s_i$ it contains. So $S_m(E) = \frac{1}{m N_m} \sum_{\lambda \geq 1} \dim F_E^\lambda V_m$.
2. $\delta_m(X) = \inf_E A_X(E) / S_m(E)$.
3. $S_m(E) \to S_X(E)$ as $m \to \infty$.

Part 3 is cited from BJ20, Section 2; an outline of the proof is in the proof below.

Lean: not yet in Lean.

**Theorem 14.2.13 (Blum, Jonsson).** The limit $\lim_{m \to \infty} \delta_m(X)$, over $m$ divisible by $r$, exists and equals $\delta(X)$, and $0 < \delta(X) < \infty$. This is cited from BJ20, Theorem 4.4. The invariant $\delta$ was introduced by Fujita and Odaka as $\limsup_m \delta_m$ (FO18).

Lean: not yet in Lean.

**Corollary 14.2.14 (K-semistability and $\delta$).** $X$ is K-semistable if and only if $\delta(X) \geq 1$.

Lean: not yet in Lean.

**Theorem 14.2.15 (K-stability and $\delta$).** $X$ is K-stable if and only if $\delta(X) > 1$. If $\delta(X) \leq 1$, then the infimum in Definition 14.2.11 is attained by a prime divisor $E$ over $X$. This is cited. Fujita (Fuj19) proved that $\delta(X) > 1$ implies K-stability, and the converse and the second statement follow from the finite generation theorem of Liu, Xu and Zhuang (LXZ22), treated in the finite generation chapter of this volume; see Xu25, Chapter 4.

Lean: not yet in Lean.

**Definition 14.2.16 (the $\alpha$-invariant).** Tian's *$\alpha$-invariant* is
$$\alpha(X) = \inf \{ \operatorname{lct}(X; D) : D \text{ an effective } \mathbb{Q}\text{-divisor with } D \sim_{\mathbb{Q}} -K_X \}.$$

**Proposition 14.2.17 (the $\alpha$-invariant is a valuative infimum).** $\alpha(X) = \inf_E \frac{A_X(E)}{T_X(E)}$ over prime divisors $E$ over $X$.

Lean: not yet in Lean.

**Theorem 14.2.18 (comparison of $\alpha$ and $\delta$).** $\frac{n+1}{n} \alpha(X) \leq \delta(X) \leq (n+1) \alpha(X)$.

Lean: not yet in Lean.

**Corollary 14.2.19 (Tian's criterion).** If $\alpha(X) \geq \frac{n}{n+1}$, then $X$ is K-semistable. If $\alpha(X) > \frac{n}{n+1}$, then $X$ is K-stable.

Lean: not yet in Lean.

### Proof in words

A basis type divisor spreads the anticanonical class evenly over a basis of sections. The largest possible order of vanishing along $E$ of such a divisor is reached by a basis adapted to the vanishing order filtration, and it is the average vanishing order of the sections in degree $m$, which converges to $S_X(E)$. So $\delta_m$ is the smallest ratio $A/S_m$, and the theorem of Blum and Jonsson says that the limit is $\inf A/S$. The $\alpha$-invariant is the same infimum with $T$ in place of $S$, because the largest order of vanishing along $E$ of a single divisor in the anticanonical class is the pseudo-effective threshold. The two bounds between $S$ and $T$ of Section 1 then compare $\delta$ and $\alpha$.

### Examples

**Example 14.2.20 (the projective space).** Let $X = \mathbb{P}^n$, so $-K_X = (n+1)H$. Then $\alpha(\mathbb{P}^n) = \frac{1}{n+1}$. For the upper bound, $D = (n+1)H$ for a hyperplane $H$ is an snc divisor with coefficient $n + 1$, so $\operatorname{lct}(X; D) = \frac{1}{n+1}$ (Example 4.6.6). For the lower bound, let $D \sim_{\mathbb{Q}} (n+1)H$ be effective and $x \in X$. A general line $\ell$ through $x$ is not contained in the support of $D$, so $\operatorname{mult}_x D \leq (D \cdot \ell)_x \leq D \cdot \ell = n + 1$. Since $\operatorname{lct}_x(X; D) \geq 1 / \operatorname{mult}_x D$ (Laz04, Proposition 9.5.13), $\operatorname{lct}(X; D) \geq \frac{1}{n+1}$. Theorem 14.2.18 gives $\frac1n \leq \delta(\mathbb{P}^n) \leq 1$, where the upper bound is also $A(H)/S(H) = 1$ (Example 14.2.7). For $n \geq 2$ this does not decide K-semistability, and Tian's criterion does not apply. Section 3 shows $\delta(\mathbb{P}^n) = 1$ by toric methods.

**Example 14.2.21 (the projective line).** The prime divisors over $\mathbb{P}^1$ are its points $p$, with $A(p) = 1$, $T(p) = 2$ and $S(p) = 1$ (Exercise 1 of Section 1). So $\delta(\mathbb{P}^1) = 1$ and $\alpha(\mathbb{P}^1) = \frac12$, and both inequalities of Theorem 14.2.18 are equalities. By Corollary 14.2.14, $\mathbb{P}^1$ is K-semistable. It is not K-stable, by Corollary 14.1.25 or by Theorem 14.2.15. Every $m$-basis type divisor of $\mathbb{P}^1$ has degree $2$ and, by Lemma 14.2.12, $S_m(p) = \frac{1}{m(2m+1)} \sum_{\lambda=1}^{2m} (2m + 1 - \lambda) = 1$ for every $m$, so $\delta_m(\mathbb{P}^1) = 1$ for every $m$.

**Example 14.2.22 (a line through the blown-up point).** Let $X = \operatorname{Bl}_p \mathbb{P}^2$ as in Example 14.2.9, and let $L$ be the strict transform of a line through $p$, of class $H - E$. Then $-K_X - tL = (3-t)H - (1-t)E$. For $0 \leq t \leq 1$ it is nef, with volume $(3-t)^2 - (1-t)^2 = 8 - 4t$. For $1 \leq t \leq 3$ it is $(3-t)H + (t-1)E$, whose positive part in the Zariski decomposition is $(3-t)H$ (Proposition P7.7.25, since $E^2 < 0$ and $(3-t)H \cdot E = 0$), with volume $(3-t)^2$. So $T(L) = 3$, $A(L)/T(L) = \frac13$, and
$$S(L) = \frac18 \Big( \int_0^1 (8 - 4t) \, dt + \int_1^3 (3-t)^2 \, dt \Big) = \frac18 \Big( 6 + \frac83 \Big) = \frac{13}{12}, \qquad \beta(L) = -\frac1{12}.$$
By Proposition 14.2.17, $\alpha(\operatorname{Bl}_p \mathbb{P}^2) \leq \frac13$, and Cheltsov showed equality (Che08). The value $\beta(L) = -\frac1{12}$ is the Futaki invariant $\langle b_P, (-1, 0) \rangle$ of the toric divisor $L = D_{(1,0)}$, as Theorem 14.2.6 predicts.

### Proof

*Proof of Lemma 14.2.12.* For part 1, let $s_1, \dots, s_N$ be a basis of $V_m$. For each $\lambda \geq 1$ the sections $s_i$ with $\operatorname{ord}_E(s_i) \geq \lambda$ are linearly independent elements of $F_E^\lambda V_m$, so their number is at most $\dim F_E^\lambda V_m$. Summing over $\lambda \geq 1$,
$$\sum_i \operatorname{ord}_E(s_i) = \sum_{\lambda \geq 1} \#\{ i : \operatorname{ord}_E(s_i) \geq \lambda \} \leq \sum_{\lambda \geq 1} \dim F_E^\lambda V_m,$$
with equality for a compatible basis, which exists because the filtration is finite: extend a basis of the smallest nonzero step successively to bases of the larger steps. Since $\operatorname{ord}_E(D) = \frac{1}{mN_m} \sum_i \operatorname{ord}_E(s_i)$ for the basis type divisor of $s_1, \dots, s_N$, the formula for $S_m(E)$ follows.

For part 2, $\delta_m(X) = \inf_D \inf_E A_X(E) / \operatorname{ord}_E(D) = \inf_E A_X(E) / \sup_D \operatorname{ord}_E(D)$, and the supremum is $S_m(E)$ by part 1.

For part 3, here is an outline. Put $D_t = \mu^*(-K_X) - tE$ and $h_m(t) = h^0(Y, \lfloor m D_{\lceil mt \rceil / m} \rfloor) / N_m$ for $t > 0$. Then $\frac{1}{m N_m} \sum_{\lambda \geq 1} \dim F_E^\lambda V_m = \int_0^\infty h_m(t) \, dt$. The functions $h_m$ are bounded by $1$ and vanish for $t > T_X(E) + 1$, and for every $t$ with $0 < t < T_X(E)$ they converge to $\operatorname{vol}(D_t)/V$, by the monotonicity of Lemma 14.2.2, the continuity of the volume (Theorem P7.7.6), and the fact that the volume of a big divisor is a limit and not only a limit superior. Dominated convergence gives $S_m(E) \to S_X(E)$. $\square$

*Proof of Corollary 14.2.14.* Since $S_X(E) > 0$ (Lemma 14.2.2), $\beta_X(E) \geq 0$ if and only if $A_X(E)/S_X(E) \geq 1$. So $\beta_X(E) \geq 0$ for all $E$ if and only if $\delta(X) \geq 1$, and Theorem 14.2.4 concludes. $\square$

*Proof of Proposition 14.2.17.* Let $D \sim_{\mathbb{Q}} -K_X$ be effective and $E$ a prime divisor over $X$, on $\mu \colon Y \to X$. Then $\mu^* D - \operatorname{ord}_E(D) E$ is effective and $\mathbb{Q}$-linearly equivalent to $\mu^*(-K_X) - \operatorname{ord}_E(D) E$, so this class is pseudo-effective and $\operatorname{ord}_E(D) \leq T_X(E)$, because the classes $D_t$ for $t > T_X(E)$ are not pseudo-effective (Lemma 14.2.2 and its proof: the pseudo-effective cone is the closure of the big cone). So $\operatorname{lct}(X; D) = \inf_E A_X(E)/\operatorname{ord}_E(D) \geq \inf_E A_X(E)/T_X(E)$, and $\alpha(X) \geq \inf_E A_X(E)/T_X(E)$. Conversely, fix $E$ and a rational $0 < t < T_X(E)$. Then $D_t$ is big, so some multiple $q D_t$ is linearly equivalent to an effective divisor $G$. The divisor $D = \frac1q \mu_*(G + qtE) = \frac1q \mu_* G + t \mu_* E$ is effective, $\mathbb{Q}$-linearly equivalent to $-K_X$, and $\mu^* D = \frac1q G + tE$ because both sides are $\mathbb{Q}$-linearly equivalent to $\mu^*(-K_X)$ and agree off the exceptional locus, so they differ by an exceptional divisor that is numerically trivial over $X$, hence zero by the negativity lemma. So $\operatorname{ord}_E(D) \geq t$, and $\alpha(X) \leq \operatorname{lct}(X; D) \leq A_X(E)/t$. Letting $t \to T_X(E)$ gives $\alpha(X) \leq A_X(E)/T_X(E)$. $\square$

*Proof of Theorem 14.2.18.* By Proposition 14.2.3, $\frac{T}{n+1} \leq S \leq \frac{nT}{n+1}$ for every $E$. So
$$\frac{n+1}{n} \cdot \frac{A_X(E)}{T_X(E)} \leq \frac{A_X(E)}{S_X(E)} \leq (n+1) \frac{A_X(E)}{T_X(E)}.$$
Taking the infimum over $E$ and using Proposition 14.2.17 gives both inequalities. $\square$

*Proof of Corollary 14.2.19.* If $\alpha(X) \geq \frac{n}{n+1}$, Theorem 14.2.18 gives $\delta(X) \geq 1$, and Corollary 14.2.14 gives K-semistability. If $\alpha(X) > \frac{n}{n+1}$, then $\delta(X) > 1$, and Theorem 14.2.15 gives K-stability. $\square$

### Exercises

1. (A) Let $X = \mathbb{P}^2$ and $E = H$ a line. Use Lemma 14.2.12 to show that $S_m(H) = \frac{1}{m N_m} \sum_{k=0}^{3m-1} \binom{k+2}{2} = 1$ for every $m$.
2. (A) Show that if $\operatorname{Aut}(X)$ contains a copy of $\mathbb{G}_m$, then $\delta(X) \leq 1$.
3. (A) Let $X = \mathbb{P}^1 \times \mathbb{P}^1$. Show with Proposition 14.2.17 that $\alpha(X) \leq \frac12$, using a fibre of either projection or the exceptional curve of the blow-up of a point.
4. (B) Let $X$ be a smooth cubic surface with an Eckardt point $p$, so that the tangent plane at $p$ cuts out three lines $L_1 + L_2 + L_3$ through $p$. Show that $\operatorname{lct}(X; L_1 + L_2 + L_3) = \frac23$ with Example 4.6.8, and deduce $\alpha(X) \leq \frac23$.
5. (B) Let $F^\bullet$ and $G^\bullet$ be two finite decreasing filtrations of a finite dimensional vector space $W$. Show that $W$ has a basis compatible with both. Deduce that for prime divisors $E_1, E_2$ over $X$ there is an $m$-basis type divisor $D$ with $\operatorname{ord}_{E_i}(D) = S_m(E_i)$ for $i = 1, 2$.
6. (C) Complete the outline of part 3 of Lemma 14.2.12: prove that $h_m(t) \to \operatorname{vol}(D_t)/V$ for $0 < t < T_X(E)$, using that $\lim_m h^0(Y, \lfloor m D \rfloor) / m^n$ exists for a big $\mathbb{R}$-divisor $D$ and equals $\operatorname{vol}(D)/n!$.

### Lean

None of the statements of this section is in Lean.

### Notes and history

Tian introduced the $\alpha$-invariant analytically (Tia87) and proved that $\alpha > \frac{n}{n+1}$ implies the existence of a Kähler-Einstein metric on a Fano manifold. Demailly showed that the analytic invariant is the algebraic one of Definition 14.2.16, and Odaka and Sano (OS12) gave the algebraic proof of Corollary 14.2.19. Fujita and Odaka defined $\delta$ through basis type divisors (FO18), and Blum and Jonsson (BJ20) proved that the limit exists and equals the valuative infimum, together with Theorem 14.2.18. The comparison shows that $\alpha$ alone cannot decide K-semistability in general: for $\mathbb{P}^n$ it only gives $\delta \geq \frac1n$.
