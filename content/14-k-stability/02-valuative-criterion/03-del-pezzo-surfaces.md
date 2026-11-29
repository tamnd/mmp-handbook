---
title: Toric Fano varieties and del Pezzo surfaces
nodes: []
sources: [BJ20, CLS11, Che08, Tia90, Ber16, WZ04, Xu25]
reads_with: [BJ20:7, Che08:1, Xu25:3]
requires: [4.6, P5.9, P5.10, P7.7, 14.1]
level: research
kind: theorem
status: drafted
drafted_by: writer@claude-opus-5-5
reviewed_by: []
---
## Toric Fano varieties and del Pezzo surfaces

### Statement

Let $X$ be a toric Fano variety of dimension $n$, with fan $\Sigma$ in $N_\mathbb{R}$, rays $\rho$ with primitive generators $v_\rho$, anticanonical polytope $P = \{ u \in M_\mathbb{R} : \langle u, v_\rho \rangle \geq -1 \text{ for all } \rho \}$ and barycentre $b_P$, as in Proposition 14.1.27. For a maximal cone $\sigma$ let $u_\sigma \in M_\mathbb{Q}$ be the vector with $\langle u_\sigma, v_\rho \rangle = -1$ for $\rho \in \sigma(1)$, which exists because $K_X$ is $\mathbb{Q}$-Cartier. Since $-K_X$ is ample, $u_\sigma$ is a vertex of $P$ (CLS11, Chapter 6). For a primitive $\xi \in N \setminus \{0\}$, let $E_\xi$ be the toric divisor of the ray $\mathbb{R}_{\geq 0} \xi$ on the toric variety of the star subdivision of $\Sigma$ at $\xi$, a prime divisor over $X$, and put $\psi(\xi) = -\min_{u \in P} \langle u, \xi \rangle$.

**Theorem 14.2.23 (the $\delta$-invariant of a toric Fano variety).** Let $\xi \in N \setminus \{0\}$ be primitive.

1. $A_X(E_\xi) = \psi(\xi)$, and if $\xi = \sum_{\rho \in \sigma(1)} c_\rho v_\rho$ with $c_\rho \geq 0$ in a maximal cone $\sigma$, then $\psi(\xi) = \sum_\rho c_\rho$.
2. $S_X(E_\xi) = \psi(\xi) + \langle b_P, \xi \rangle$, so $\beta_X(E_\xi) = -\langle b_P, \xi \rangle$.
3. $\delta(X) = \inf_\xi A_X(E_\xi) / S_X(E_\xi)$. This is cited from BJ20, Section 7.
4. $\delta(X) = \dfrac{1}{1 + \max_\rho \langle b_P, v_\rho \rangle}$, and the maximum is attained at $E_{v_\rho} = D_\rho$ for a ray $\rho$ that maximizes $\langle b_P, v_\rho \rangle$.

Lean: not yet in Lean.

**Corollary 14.2.24 (toric K-semistability).** A toric Fano variety $X$ has $\delta(X) \leq 1$, with equality if and only if $b_P = 0$. So $X$ is K-semistable if and only if $b_P = 0$, and $X$ is never K-stable. If $X$ is smooth and $b_P = 0$, then $X$ is K-polystable; this last statement is cited from WZ04 and Ber16.

Lean: not yet in Lean.

**Theorem 14.2.25 (Cheltsov).** Let $X$ be a smooth del Pezzo surface of degree $d$ (Definition P5.9.24). Then $\alpha(X)$ is as follows. For $\mathbb{P}^2$ and for $d = 7, 8$ with $X \neq \mathbb{P}^1 \times \mathbb{P}^1$, $\alpha = \frac13$. For $\mathbb{P}^1 \times \mathbb{P}^1$ and for $d = 5, 6$, $\alpha = \frac12$. For $d = 4$, $\alpha = \frac23$. For $d = 3$, $\alpha = \frac23$ if $X$ has an Eckardt point and $\alpha = \frac34$ otherwise. For $d = 2$, $\alpha = \frac34$ if $|-K_X|$ contains a curve with a tacnode and $\alpha = \frac56$ otherwise. For $d = 1$, $\alpha = \frac56$ if $|-K_X|$ contains a cuspidal curve and $\alpha = 1$ otherwise. This is cited from Che08.

Lean: not yet in Lean.

**Lemma 14.2.26 (finite automorphism groups).** A smooth del Pezzo surface of degree $d \leq 5$ has a finite automorphism group.

Lean: not yet in Lean.

**Theorem 14.2.27 (Tian).** A smooth del Pezzo surface admits a Kähler-Einstein metric if and only if it is not the blow-up of $\mathbb{P}^2$ in one or two points. This is cited from Tia90.

Lean: not yet in Lean.

**Corollary 14.2.28 (K-stability of smooth del Pezzo surfaces).** Let $X$ be a smooth del Pezzo surface of degree $d$.

1. If $X$ is the blow-up of $\mathbb{P}^2$ in one or two points, then $\delta(X) = \frac67$ or $\frac{21}{25}$, and $X$ is K-unstable.
2. If $X$ is $\mathbb{P}^2$, $\mathbb{P}^1 \times \mathbb{P}^1$ or the del Pezzo surface of degree $6$, then $\delta(X) = 1$, and $X$ is K-polystable but not K-stable.
3. If $d \leq 5$, then $X$ is K-stable and $\delta(X) > 1$.

Lean: not yet in Lean.

### Proof in words

On a toric variety the divisors over $X$ that are invariant under the torus are the rays of $N$. The log discrepancy of such a divisor is the value of the support function of the anticanonical polytope, and the volume of the divisors $-K_X - tE_\xi$ is the area of the slices of $P$ cut off by the linear function $\xi$. Integrating the slices gives $S$ as the average of $\psi(\xi) + \langle u, \xi \rangle$ over $P$, which is its value at the barycentre. Blum and Jonsson show that the infimum defining $\delta$ is attained among these divisors, and a ratio of two linear functions on a cone is largest on a ray. For the del Pezzo surfaces that are not toric, explicit divisors bound $\delta$ from above, Cheltsov's values of $\alpha$ bound it from below, and Tian's theorem with Berman's theorem settles K-stability.

### Examples

**Example 14.2.29 (projective space).** For $X = \mathbb{P}^n$ the polytope $P$ is the simplex with vertices $(n, -1, \dots, -1), \dots, (-1, \dots, -1, n)$ and $(-1, \dots, -1)$. The permutations of the $n + 1$ rays $e_1, \dots, e_n, -\sum e_i$ are linear automorphisms of $N$ that preserve $P$, and their only common fixed vector in $M_\mathbb{R}$ is $0$. So $b_P = 0$ and $\delta(\mathbb{P}^n) = 1$ by Theorem 14.2.23, which sharpens the bounds $\frac1n \leq \delta \leq 1$ of Example 14.2.20. So $\mathbb{P}^n$ is K-semistable and not K-stable. It is K-polystable: the Fubini-Study metric is Kähler-Einstein, and Berman's theorem (Ber16) applies. Every hyperplane is a toric divisor with $\beta = 0$, as in Example 14.2.7, and so is the exceptional curve over a torus-fixed point of $\mathbb{P}^2$, as in Example 14.2.10: there $\xi = (1,1)$, $\psi(\xi) = 2$ and $S = 2$.

**Example 14.2.30 (the plane blown up in a point).** For $X = \operatorname{Bl}_p \mathbb{P}^2$, Example 14.1.29 gives $b_P = (\frac1{12}, \frac1{12})$. The rays $(1,0), (0,1), (-1,-1), (1,1)$ give $\langle b_P, v_\rho \rangle = \frac1{12}, \frac1{12}, -\frac16, \frac16$. The maximum is at the exceptional curve $E$, with ray $(1,1)$, and
$$\delta(\operatorname{Bl}_p \mathbb{P}^2) = \frac{1}{1 + \frac16} = \frac67 = \frac{A(E)}{S(E)},$$
in agreement with Example 14.2.9. The lines through $p$ have $\beta = -\frac1{12}$ (Example 14.2.22), and the line not through $p$ has $\beta = \frac16$.

**Example 14.2.31 (the toric del Pezzo surfaces).** By Example 14.1.30 the surfaces $\mathbb{P}^2$, $\mathbb{P}^1 \times \mathbb{P}^1$ and the del Pezzo surface of degree $6$ have $b_P = 0$, so $\delta = 1$. For the blow-up of $\mathbb{P}^2$ in two points (Example 14.1.31), $b_P = (\frac4{21}, -\frac2{21})$, and the rays $(1,0), (1,1), (0,1), (-1,-1), (0,-1)$ give $\frac4{21}, \frac2{21}, -\frac2{21}, -\frac2{21}, \frac2{21}$. The maximum is at $(1,0)$, the strict transform of the line through the two points, and $\delta = \frac{1}{1 + \frac4{21}} = \frac{21}{25}$. For the singular quadric cone $\mathbb{P}(1,1,2)$ (Example 14.1.32), $b_P = (\frac13, -\frac13)$, and the rays $(1,0), (-1,-2), (0,1)$ give $\frac13, \frac13, -\frac13$, so $\delta(\mathbb{P}(1,1,2)) = \frac34$. The maximum is attained at the two rulings $D_{(1,0)}$ and $D_{(-1,-2)}$ through the vertex, with $S = \frac43$.

**Example 14.2.32 (cubic surfaces).** Let $X \subseteq \mathbb{P}^3$ be a smooth cubic surface, so $V = 3$, and recall that $X$ contains $27$ lines (Theorem P5.10.5).

1. Let $L$ be a line. The planes through $L$ cut out $L + C$ with $C$ a conic, so $-K_X - L \sim C$ with $C^2 = 0$, and $|C|$ is a base point free pencil. For $0 \leq t \leq 1$ the class $-K_X - tL = (1 - t)(-K_X) + tC$ is nef with self-intersection $3 - 2t - t^2$. For $t > 1$, $(-K_X - tL) \cdot C = 2(1 - t) < 0$ with $C$ nef, so the class is not pseudo-effective. Thus $T(L) = 1$ and
$$S(L) = \frac13 \int_0^1 (3 - 2t - t^2) \, dt = \frac59, \qquad \frac{A(L)}{S(L)} = \frac95.$$
2. Let $p$ be an *Eckardt point*, a point where three lines $L_1, L_2, L_3$ of $X$ meet, so that the tangent plane at $p$ cuts out $L_1 + L_2 + L_3$. Let $\mu \colon Y \to X$ be the blow-up of $p$ with exceptional curve $E$, so $A(E) = 2$, and let $L_i'$ be the strict transforms, disjoint $(-2)$-curves with $\sum_i L_i' \sim \mu^*(-K_X) - 3E$. The class $M = \mu^*(-K_X) - E$ is base point free, given by the projection from $p$, with $M^2 = 2$ and $M \cdot L_i' = 0$. Put $D_t = \mu^*(-K_X) - tE$. For $0 \leq t \leq 1$, $D_t = (1 - t) \mu^*(-K_X) + tM$ is nef, with $D_t^2 = 3 - t^2$. For $1 \leq t \leq 3$,
$$D_t = \frac{3 - t}{2} M + \frac{t - 1}{2} \sum_i L_i',$$
with the first term nef and orthogonal to each $L_i'$, and the $L_i'$ have a negative definite intersection matrix. This is the Zariski decomposition, so $\operatorname{vol}(D_t) = \frac{(3 - t)^2}{4} M^2 = \frac{(3-t)^2}{2}$ (Proposition P7.7.25), and $T(E) = 3$ because $D_t \cdot M = 3 - t$. So
$$S(E) = \frac13 \Big( \int_0^1 (3 - t^2) \, dt + \int_1^3 \frac{(3 - t)^2}{2} \, dt \Big) = \frac13 \Big( \frac83 + \frac43 \Big) = \frac43, \qquad \frac{A(E)}{S(E)} = \frac32.$$
Also $A(E)/T(E) = \frac23$, the value of Theorem 14.2.25.
3. Let $C \in |-K_X|$ be a smooth hyperplane section. Then $\operatorname{vol}(-K_X - tC) = 3(1 - t)^2$ for $t \leq 1$, so $S(C) = \frac13$, $A(C)/S(C) = 3$ and $S(C) = \frac{T(C)}{3}$ is the lower bound of Proposition 14.2.3.

So every smooth cubic surface has $\delta(X) \leq \frac95$, and $\delta(X) \leq \frac32$ if it has an Eckardt point. In the other direction Theorems 14.2.18 and 14.2.25 give $\delta(X) \geq \frac32 \cdot \frac23 = 1$ with an Eckardt point and $\delta(X) \geq \frac32 \cdot \frac34 = \frac98$ without. So Tian's criterion with Cheltsov's values proves K-stability of a cubic surface without Eckardt points and K-semistability of every smooth cubic surface. K-stability of all of them needs Theorem 14.2.27.

### Proof

*Proof of Theorem 14.2.23.* For part 1, let $\sigma$ be a maximal cone containing $\xi$ and write $\xi = \sum_{\rho \in \sigma(1)} c_\rho v_\rho$ with $c_\rho \geq 0$. For $u \in P$, $\langle u, \xi \rangle = \sum_\rho c_\rho \langle u, v_\rho \rangle \geq -\sum_\rho c_\rho = \langle u_\sigma, \xi \rangle$, and $u_\sigma \in P$, so $\psi(\xi) = -\langle u_\sigma, \xi \rangle = \sum_\rho c_\rho$. Let $\tau$ be the smallest cone of $\Sigma$ that contains $\xi$, a face of $\sigma$. The centre of $E_\xi$ on $X$ is the orbit closure of $\tau$, and $U_\tau \cong U_{\tau'} \times \mathbb{G}_m^{n - \dim \tau}$ for $\tau$ viewed as a full-dimensional cone $\tau'$ in its own span. The product with a torus does not change log discrepancies, so Theorem 4.6.20, applied to $\tau'$ with $\Delta = 0$ and $m_{\tau'} = -u_\sigma$ restricted to the span of $\tau$, gives $A_X(E_\xi) = \langle -u_\sigma, \xi \rangle = \psi(\xi)$.

For part 2, let $\mu \colon Y \to X$ be the toric morphism of the star subdivision at $\xi$. On $U_\sigma$, $-K_X = \sum_\rho D_\rho$ is the $\mathbb{Q}$-divisor of the rational function $\chi^{-u_\sigma}$, since $\operatorname{div}(\chi^u) = \sum_\rho \langle u, v_\rho \rangle D_\rho$. Pulling back, $\mu^*(-K_X) = \sum_\rho D_\rho' + \psi(\xi) E_\xi$, with $D_\rho'$ the strict transforms, because the coefficient of $E_\xi$ is $\langle -u_\sigma, \xi \rangle$. So $D_t = \mu^*(-K_X) - tE_\xi = \sum_\rho D_\rho' + (\psi(\xi) - t) E_\xi$ is a torus-invariant divisor on $Y$ with polytope
$$P_t = \{ u \in M_\mathbb{R} : \langle u, v_\rho \rangle \geq -1 \text{ for all } \rho, \ \langle u, \xi \rangle \geq t - \psi(\xi) \} = \{ u \in P : \langle u, \xi \rangle + \psi(\xi) \geq t \}.$$
For $m$ such that $mD_t$ is integral, $h^0(Y, mD_t)$ is the number of lattice points of $mP_t$ (CLS11, Proposition 4.3.3), and this number is $m^n \operatorname{vol}(P_t) + o(m^n)$. So $\operatorname{vol}(D_t) = n! \operatorname{vol}(P_t)$ for rational $t$, and for all $t$ by continuity (Theorem P7.7.6). In particular $V = n! \operatorname{vol}(P)$. The function $f(u) = \langle u, \xi \rangle + \psi(\xi)$ is nonnegative on $P$, so the layer cake formula gives
$$S_X(E_\xi) = \frac{1}{\operatorname{vol}(P)} \int_0^\infty \operatorname{vol}\{ u \in P : f(u) \geq t \} \, dt = \frac{1}{\operatorname{vol}(P)} \int_P f(u) \, du = f(b_P) = \langle b_P, \xi \rangle + \psi(\xi).$$
Then $\beta_X(E_\xi) = A_X(E_\xi) - S_X(E_\xi) = -\langle b_P, \xi \rangle$.

Part 3 is cited. For part 4, put $c = \max_\rho \langle b_P, v_\rho \rangle$. With $\xi$ and $c_\rho$ as in part 1, $\langle b_P, \xi \rangle = \sum_\rho c_\rho \langle b_P, v_\rho \rangle \leq c \, \psi(\xi)$, so by parts 1 and 2
$$\frac{A_X(E_\xi)}{S_X(E_\xi)} = \frac{\psi(\xi)}{\psi(\xi) + \langle b_P, \xi \rangle} \geq \frac{1}{1 + c},$$
with equality for $\xi = v_\rho$ with $\langle b_P, v_\rho \rangle = c$, where $\psi(v_\rho) = 1$. Here $S_X(E_\xi) > 0$ by Lemma 14.2.2. Part 3 gives $\delta(X) = \frac{1}{1 + c}$. $\square$

*Proof of Corollary 14.2.24.* Since the fan is complete, $-\sum_\rho v_\rho$ lies in some cone and equals $\sum_{\rho \in \sigma(1)} c_\rho v_\rho$ with $c_\rho \geq 0$. So $\sum_\rho a_\rho v_\rho = 0$ with every $a_\rho \geq 1$. Pairing with $b_P$ gives $\sum_\rho a_\rho \langle b_P, v_\rho \rangle = 0$, so $c = \max_\rho \langle b_P, v_\rho \rangle \geq 0$, with $c = 0$ if and only if $\langle b_P, v_\rho \rangle = 0$ for all $\rho$. The $v_\rho$ span $N_\mathbb{R}$, so $c = 0$ if and only if $b_P = 0$. Theorem 14.2.23 gives $\delta(X) = \frac{1}{1+c} \leq 1$, with equality if and only if $b_P = 0$. Corollary 14.2.14 and Theorem 14.2.15 give the statements on K-semistability and K-stability. For the last statement, WZ04 gives a Kähler-Einstein metric when $X$ is smooth and $b_P = 0$ (Theorem 14.1.28), and Ber16 gives K-polystability. $\square$

*Proof of Lemma 14.2.26.* The group $\operatorname{Aut}(X)$ acts on $\mathbb{P}(H^0(X, -K_X))$, and $X$ is embedded by a multiple of $-K_X$, so $\operatorname{Aut}(X)$ is a linear algebraic group with finitely many components. Its identity component $G$ acts trivially on the discrete group $\operatorname{Pic}(X)$, so it maps each $(-1)$-curve to itself. By Theorem P5.9.27, $X$ is the blow-up of $\mathbb{P}^2$ in $r = 9 - d \geq 4$ points $p_1, \dots, p_r$ in general position, with exceptional curves $E_1, \dots, E_r$, which are $(-1)$-curves. Since $G$ fixes the class $H = \frac13(-K_X + \sum E_i)$, it acts on $\mathbb{P}^2 = |H|^*$ compatibly with the contraction, and it fixes $p_1, \dots, p_4$. No three of these points lie on a line, so they form a projective frame, and an element of $\operatorname{PGL}_3$ that fixes a frame is the identity. So $G$ is trivial and $\operatorname{Aut}(X)$ is finite. $\square$

*Proof of Corollary 14.2.28.* By Theorem P5.9.27 the blow-ups of $\mathbb{P}^2$ in one or two points, $\mathbb{P}^2$, $\mathbb{P}^1 \times \mathbb{P}^1$ and the del Pezzo surface of degree $6$ are toric, with the fans of Examples 14.1.29, 14.1.30 and 14.1.31; a del Pezzo surface of degree $6$ or $7$ is unique up to isomorphism, because $\operatorname{PGL}_3$ acts transitively on triples and pairs of points in general position. Parts 1 and 2 then follow from Examples 14.2.29, 14.2.30 and 14.2.31 and Corollary 14.2.24, together with Theorem 14.2.27 and Ber16 for K-polystability in part 2. For part 3, Theorem 14.2.27 gives a Kähler-Einstein metric and Ber16 gives K-polystability. By Lemma 14.2.26, $\operatorname{Aut}(X)$ contains no copy of $\mathbb{G}_m$, so $X$ is K-stable by Exercise 3 of Section 2 of Chapter 1, and $\delta(X) > 1$ by Theorem 14.2.15. $\square$

### Exercises

1. (A) Show that the polytope of $\mathbb{P}^1 \times \mathbb{P}^1$ is $[-1, 1]^2$ and that every toric divisor $E_\xi$ over it has $\beta = 0$. Deduce that $\mathbb{P}^1 \times \mathbb{P}^1$ is K-semistable and not K-stable.
2. (A) Let $X$ be the Fermat cubic surface $\{x^3 + y^3 + z^3 + w^3 = 0\}$. Show that the plane $\{x + y = 0\}$ cuts out three lines through $(1 : -1 : 0 : 0)$, so that this point is an Eckardt point, and deduce $1 \leq \delta(X) \leq \frac32$.
3. (A) Let $X$ be a Fano variety of dimension $n$ and $D$ a prime divisor on $X$ with $D \sim_{\mathbb{Q}} -cK_X$ for some $c > 0$. Show that $S(D) = \frac{1}{c(n+1)}$, and that $\beta(D) \geq 0$ if and only if $c \geq \frac{1}{n+1}$.
4. (B) For the blow-up of $\mathbb{P}^2$ in two points and the strict transform $L$ of the line through them, compute $\operatorname{vol}(-K_X - tL) = 7 - 2t - t^2$ on $[0, 1]$ and $(3 - t)^2$ on $[1, 3]$ with the Zariski decomposition, and recover $S(L) = \frac{25}{21}$ of Example 14.2.31 without the barycentre.
5. (B) For $X = \operatorname{Bl}_p \mathbb{P}^2$ and $\xi = (a, b)$ primitive in the cone spanned by $(1, 0)$ and $(1, 1)$, so $0 \leq b \leq a$, compute $A(E_\xi)$, $S(E_\xi)$ and $\beta(E_\xi)$ from Theorem 14.2.23, and check that $A/S \geq \frac67$ with equality only for $\xi = (1, 1)$.
6. (C) Let $X = \operatorname{Bl}_p \mathbb{P}^n$ for a torus-fixed point $p$, with rays $e_1, \dots, e_n, -\sum_i e_i$ and $\sum_i e_i$. Show that $b_P = \gamma (1, \dots, 1)$ with
$$\gamma = \frac{2 (n-1)^n}{(n+1) \big( (n+1)^n - (n-1)^n \big)},$$
and that $\delta(X) = \frac{1}{1 + n\gamma}$, attained at the exceptional divisor. Check that $n = 2$ gives $\frac67$.

### Lean

None of the statements of this section is in Lean.

### Notes and history

Tian proved Theorem 14.2.27 analytically in 1990 (Tia90), using lower bounds for $\alpha$-invariants and their equivariant versions. The algebraic proof of K-stability for del Pezzo surfaces of degree at most $5$ followed much later, through the valuative criterion: Cheltsov computed the $\alpha$-invariants (Che08), and the bound $\delta \geq \frac32 \alpha$ of Theorem 14.2.18 settles many cases. Exact values of $\delta$ for every smooth del Pezzo surface are now known; the survey Xu25 gives references. Blum and Jonsson proved Theorem 14.2.23 (BJ20), and the corresponding statement for Kähler-Einstein metrics is the theorem of Wang and Zhu (WZ04). The value $\delta(\mathbb{P}(1,1,2)) = \frac34$ reappears in Chapter 3, where the vertex of the quadric cone violates the local bound of Liu.
