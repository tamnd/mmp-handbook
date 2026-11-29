---
title: The local-global inequality
nodes: []
sources: [Liu18, BJ20, Fuj18b, LX19, XZ21, LLX20, Xu25]
reads_with: [Liu18:4, BJ20:7, Xu25:5]
requires: [4.3, P7.7, 14.2]
level: research
kind: theorem
status: drafted
drafted_by: writer@claude-opus-5-5
reviewed_by: []
---
## The local-global inequality

### Statement

Let $X$ be a Fano variety of dimension $n$, with $V = (-K_X)^n$ and the invariants of Chapter 2, and let $x \in X$ be a closed point. Since $X$ is klt, $\widehat{\operatorname{vol}}(x, X)$ is defined (Definition 14.3.2).

**Theorem 14.3.22 (the local-global inequality; Liu).** For every closed point $x \in X$,
$$\delta(X)^n \Big( \frac{n}{n+1} \Big)^n (-K_X)^n \leq \widehat{\operatorname{vol}}(x, X).$$
In particular, if $X$ is K-semistable, then
$$(-K_X)^n \leq \Big( \frac{n+1}{n} \Big)^n \widehat{\operatorname{vol}}(x, X).$$
The same statements and proof hold for a log Fano pair $(X, \Delta)$, with $-(K_X + \Delta)$ and $A_{X, \Delta}$ in place of $-K_X$ and $A_X$.

Lean: not yet in Lean.

**Lemma 14.3.23 (volume of a divisor centred at a point).** Let $E$ be a prime divisor over $X$ with centre $x$, on $\mu \colon Y \to X$. For every $t \geq 0$,
$$\operatorname{vol}(\mu^*(-K_X) - tE) \geq V - t^n \operatorname{vol}(\operatorname{ord}_E),$$
and so $S_X(E) \geq \frac{n}{n+1} \Big( \frac{V}{\operatorname{vol}(\operatorname{ord}_E)} \Big)^{1/n}$.

Lean: not yet in Lean.

**Corollary 14.3.24 (the volume bound).** A K-semistable Fano variety of dimension $n$ satisfies $(-K_X)^n \leq (n+1)^n$. Equality holds only for $\mathbb{P}^n$; this equality statement is cited from Fuj18b for smooth $X$ and from Liu18 and LX19 in general.

Lean: not yet in Lean.

**Corollary 14.3.25 (singular points of K-semistable del Pezzo surfaces).** Let $X$ be a K-semistable Fano surface of degree $d = (-K_X)^2$, and let $x \in X$ be a singular point, analytically $\mathbb{C}^2/G$ with $G \subseteq \operatorname{GL}_2(\mathbb{C})$ finite without pseudo-reflections (Theorem 4.3.18). Then $|G| \leq \frac9d$. If $x$ is Du Val of type $A_k$, $D_k$ or $E_k$, this means:

1. for $d = 4$, $x$ is of type $A_1$;
2. for $d = 3$, $x$ is of type $A_1$ or $A_2$;
3. for $d \geq 5$, $X$ is smooth.

Lean: not yet in Lean.

### Proof in words

Sections of $-mK_X$ that vanish to order at least $mt$ along a divisor $E$ centred at $x$ are cut out by finitely many linear conditions, one for each element of a basis of $R/\mathfrak{a}_{mt}(\operatorname{ord}_E)$. So the volume of $-K_X - tE$ drops at most by $t^n \operatorname{vol}(\operatorname{ord}_E)$, and integrating this bound shows that $S_X(E)$ is at least a multiple of $(V/\operatorname{vol}(\operatorname{ord}_E))^{1/n}$. The definition of $\delta$ gives $A_X(E) \geq \delta S_X(E)$. Raising to the power $n$ and taking the infimum over $E$ gives the inequality, by Liu's formula of Section 1. At a smooth point the normalized volume is $n^n$, which gives the volume bound, and at a quotient singularity it is $4/|G|$, which limits the singularities of K-semistable del Pezzo surfaces.

### Examples

**Example 14.3.26 (projective space).** For $X = \mathbb{P}^n$, $\delta = 1$ (Example 14.2.29), $V = (n+1)^n$, and every point is smooth with $\widehat{\operatorname{vol}} = n^n$. Both sides of Theorem 14.3.22 equal $n^n$. In the proof, the divisor $E$ over a point with $\operatorname{vol}(\mu^*(-K_X) - tE) = V - t^n$ on $[0, n+1]$ is the exceptional divisor of the blow-up of the point: by Example 14.2.10 for $n = 2$, the volume is $9 - t^2$ for $t \leq 3$.

**Example 14.3.27 (weighted projective planes).** Let $X = \mathbb{P}(1, 1, a)$ with $a \geq 2$, with rays $(1, 0), (-1, -a), (0, 1)$. The polytope of $-K_X$ is the triangle with vertices $(-1, -1)$, $(a + 1, -1)$, $(-1, \frac2a)$, of area $\frac{(a+2)^2}{2a}$, so $V = \frac{(a+2)^2}{a}$, and its barycentre is $b_P = \big( \frac{a - 1}{3}, \frac{2 - 2a}{3a} \big)$. The rays give $\langle b_P, v_\rho \rangle = \frac{a-1}{3}, \frac{a-1}{3}, \frac{2 - 2a}{3a}$, so Theorem 14.2.23 gives
$$\delta(\mathbb{P}(1, 1, a)) = \frac{1}{1 + \frac{a - 1}{3}} = \frac{3}{a + 2}.$$
The singular point is $\frac1a(1, 1)$, with $\widehat{\operatorname{vol}} = \frac4a$ (Example 14.3.18). Theorem 14.3.22 reads
$$\Big( \frac{3}{a+2} \Big)^2 \cdot \frac49 \cdot \frac{(a+2)^2}{a} = \frac4a \leq \frac4a,$$
an equality. So the inequality is sharp at singular points too, and the K-semistable version, $\frac{(a+2)^2}{a} \leq \frac9a$, fails: $\mathbb{P}(1, 1, a)$ is K-unstable for $a \geq 2$. For $a = 2$ this is the quadric cone, with $\delta = \frac34$ as in Example 14.2.31.

**Example 14.3.28 (an upper bound for cubic surfaces).** Let $X$ be a smooth cubic surface. At any point Theorem 14.3.22 gives $\delta(X)^2 \cdot \frac49 \cdot 3 \leq 4$, so $\delta(X) \leq \sqrt{3} \approx 1.732$. This is weaker than the explicit bounds of Chapter 2: the divisor over a general point gives $\delta(X) \leq \frac{12}{7} \approx 1.714$ (Problem 7 of Chapter 2), and a line gives $\frac95$ (Example 14.2.32). The local bound uses only the volume of the divisors, and not their position with respect to the lines.

**Example 14.3.29 (cubic surfaces with Du Val points).** A cubic surface $X \subseteq \mathbb{P}^3$ with Du Val singularities has $-K_X = \mathcal{O}_X(1)$ and $d = 3$. By Corollary 14.3.25, if it is K-semistable, its singular points are of type $A_1$ or $A_2$. For instance the cubic surface $\{ xyz = w^3 \}$, with three singular points of type $A_2$ at the coordinate points of $x, y, z$, passes this test, while the cubic surface $\{ w x^2 = y^3 + z^3 \}$, whose only singular point $(0 : 0 : 0 : 1)$ is of type $D_4$, fails it, since $|G| = 8 > 3$. So this surface is K-unstable.

### Proof

*Proof of Lemma 14.3.23.* Let $m$ be divisible by the index of $X$ and $t \geq 0$ with $mt \in \mathbb{Z}$. A section $s \in V_m = H^0(X, -mK_X)$ lies in $H^0(Y, m(\mu^*(-K_X) - tE))$ if and only if $\operatorname{ord}_E(s) \geq mt$. Trivialize $-mK_X$ near $x$; since the centre of $E$ is $x$, this condition says that the germ of $s$ at $x$ lies in $\mathfrak{a}_{mt}(\operatorname{ord}_E)$. So the space of such sections is the kernel of a linear map from $V_m$ to $R/\mathfrak{a}_{mt}(\operatorname{ord}_E)$, and
$$h^0(Y, m(\mu^*(-K_X) - tE)) \geq N_m - \ell(R / \mathfrak{a}_{mt}(\operatorname{ord}_E)).$$
Multiply by $n!/m^n$ and let $m \to \infty$: the left side tends to $\operatorname{vol}(\mu^*(-K_X) - tE)$, $n! N_m / m^n$ tends to $V$, and $n! \, \ell(R/\mathfrak{a}_{mt})/m^n$ tends to $t^n \operatorname{vol}(\operatorname{ord}_E)$. This gives the inequality for rational $t$, and for all $t$ by continuity (Theorem P7.7.6).

Put $w = \operatorname{vol}(\operatorname{ord}_E)$ and $t_0 = (V/w)^{1/n}$. The volume is nonnegative, so by Definition 14.2.1
$$S_X(E) = \frac1V \int_0^\infty \operatorname{vol}(\mu^*(-K_X) - tE) \, dt \geq \frac1V \int_0^{t_0} (V - w t^n) \, dt = t_0 - \frac{w t_0^{n+1}}{(n+1) V} = t_0 - \frac{t_0}{n+1} = \frac{n}{n+1} t_0. \qquad \square$$

*Proof of Theorem 14.3.22.* Let $E$ be a prime divisor over $X$ with centre $x$. By Definition 14.2.11, $A_X(E) \geq \delta(X) S_X(E)$, and by Lemma 14.3.23,
$$A_X(E)^n \geq \delta(X)^n \Big( \frac{n}{n+1} \Big)^n \frac{V}{\operatorname{vol}(\operatorname{ord}_E)}, \qquad \text{so} \qquad \widehat{\operatorname{vol}}(\operatorname{ord}_E) \geq \delta(X)^n \Big( \frac{n}{n+1} \Big)^n V.$$
Theorem 14.3.4 says that $\widehat{\operatorname{vol}}(x, X)$ is the infimum of $\widehat{\operatorname{vol}}(\operatorname{ord}_E)$ over such $E$, which gives the first inequality. If $X$ is K-semistable, $\delta(X) \geq 1$ by Corollary 14.2.14, and the second inequality follows. For a log Fano pair the same argument works word for word, with the invariants of the pair. $\square$

*Proof of Corollary 14.3.24.* Pick a smooth point $x \in X$. By Theorem 14.3.5, $\widehat{\operatorname{vol}}(x, X) = n^n$, and Theorem 14.3.22 gives $(-K_X)^n \leq (\frac{n+1}{n})^n n^n = (n+1)^n$. The equality statement is cited. $\square$

*Proof of Corollary 14.3.25.* The normalized volume depends only on the completion of the local ring (LLX20, Section 2), so $\widehat{\operatorname{vol}}(x, X) = \widehat{\operatorname{vol}}(0, \mathbb{C}^2/G) = \frac{4}{|G|}$ by Theorem 14.3.17. Theorem 14.3.22 with $n = 2$ gives $d \leq \frac94 \cdot \frac{4}{|G|} = \frac{9}{|G|}$, so $|G| \leq \frac9d$. A singular point has $|G| \geq 2$, so $d \leq \frac92$, which proves part 3. By Theorem 4.3.13 the groups of $A_k$, $D_k$, $E_6$, $E_7$, $E_8$ have orders $k + 1$, $4(k - 2) \geq 8$, $24$, $48$, $120$. For $d = 4$ the bound is $|G| \leq 2$, so $x$ is $A_1$. For $d = 3$ it is $|G| \leq 3$, so $x$ is $A_1$ or $A_2$. $\square$

### Exercises

1. (A) Check Lemma 14.3.23 for $X = \mathbb{P}^2$ and the blow-up of a point, using Example 14.2.10, and show that the lower bound $S \geq \frac23 \cdot 3 = 2$ is an equality.
2. (A) Let $X$ be a K-semistable Fano surface of degree $2$ with Du Val singularities. Show with Corollary 14.3.25 that its singular points are of type $A_1$, $A_2$ or $A_3$.
3. (A) Show that the quadric cone $\mathbb{P}(1, 1, 2)$ is K-unstable using only Corollary 14.3.25 with $d = 8$.
4. (B) Let $X$ be a Fano threefold with an ordinary double point $x$. Using Example 14.3.19, show that if $X$ is K-semistable, then $(-K_X)^3 \leq \frac{64}{27} \cdot 16 = \frac{1024}{27}$. Compare with $(-K_{\mathbb{P}^3})^3 = 64$.
5. (B) Show that for every Fano variety $X$ and every closed point $x$, $\delta(X) \leq \frac{n+1}{n} \big( \widehat{\operatorname{vol}}(x, X) / (-K_X)^n \big)^{1/n}$. Use it with Example 14.3.18 to bound $\delta$ of a Fano surface of degree $d$ with a point of type $\frac1a(1,1)$, and check that the bound is attained for $\mathbb{P}(1, 1, a)$.
6. (C) Let $X$ be a K-semistable Fano variety of dimension $n$ and $x \in X$ a point of multiplicity $e$ with $\operatorname{lct}(X; \mathfrak{m}_x) = c$. Show with Exercise 5 of Section 1 that $(-K_X)^n \leq (\frac{n+1}{n})^n c^n e$. Apply this to the vertex of the projective cone $\{ xy = zw \} \subseteq \mathbb{P}^4$ over a smooth quadric surface, with $(-K_X)^3 = 54$, and decide whether it can be K-semistable.

### Lean

None of the statements of this section is in Lean.

### Notes and history

Liu proved Theorem 14.3.22 for K-semistable Fano varieties (Liu18), and Blum and Jonsson gave the form with $\delta$ (BJ20). The volume bound $(-K_X)^n \leq (n+1)^n$ was first proved by Fujita for K-semistable Fano manifolds (Fuj18b), and the local-global inequality extends it to singular Fano varieties and to log Fano pairs. Liu and Xu used the inequality, with the bound $\widehat{\operatorname{vol}} \leq 2(n-1)^n$ at singular threefold points, to show that every K-semistable degeneration of smooth cubic threefolds has only mild singularities (LX19). The bounds of Corollary 14.3.25 for surfaces of degree $3$ and $4$ match the GIT stable and semistable loci of cubic surfaces and of pencils of quadrics, and the examples chapter of this volume returns to cubic surfaces. Xu25, Chapter 5, treats the material of this chapter.
