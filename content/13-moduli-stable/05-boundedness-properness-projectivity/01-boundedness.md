---
title: Boundedness
nodes: []
sources: [HMX18, HMX14, Fuj14, Kol23, Kol13, Laz04, Ale94, Has03]
reads_with: []
requires: [12.2, P3.13, P4.5, P5.1, P8.1]
level: research
kind: theorem
status: drafted
drafted_by: writer@claude-opus-5-5
reviewed_by: []
---
## Boundedness

### Statement

Fix $n \geq 1$, a tuple $\mathbf{a} = (a_1, \dots, a_r)$ of rational numbers in $(0, 1]$ and a rational number $v > 0$, and let $\mathcal{SP}(n, \mathbf{a}, v)$ be the KSBA functor of Chapter 4.

**Theorem 13.5.1 (vanishing for slc pairs; Fujino; cited).** Let $(X, \Delta)$ be a projective slc pair and $D$ a Cartier divisor on $X$ such that $D - (K_X + \Delta)$ is ample. Then $H^i(X, \mathcal{O}_X(D)) = 0$ for every $i > 0$. This is in Fuj14, and for $X$ normal and $(X, \Delta)$ klt it is the Kawamata-Viehweg vanishing theorem.

Lean: not yet in Lean.

**Theorem 13.5.2 (a uniform polarization; outline).** There is an integer $r \geq 2$ such that for every stable pair $(X, \Delta)$ over $k$ in $\mathcal{SP}(n, \mathbf{a}, v)$:

1. $r\Delta$ has integer coefficients and $r(K_X + \Delta)$ is Cartier;
2. $r(K_X + \Delta)$ is very ample;
3. $H^i(X, \mathcal{O}_X(mr(K_X + \Delta))) = 0$ for $i > 0$ and $m \geq 1$.

Lean: not yet in Lean.

**Proposition 13.5.3 (finitely many Hilbert polynomials).** Let $r$ be as in Theorem 13.5.2. As $(X, \Delta)$ runs through the stable pairs over $k$ in $\mathcal{SP}(n, \mathbf{a}, v)$, the integer $N + 1 = h^0(X, \mathcal{O}_X(r(K_X + \Delta)))$ satisfies $N \leq n r^n v$, and the Hilbert polynomial $P(m) = \chi(X, \mathcal{O}_X(mr(K_X + \Delta)))$ takes only finitely many values. In particular the scheme $H$ of Theorem 13.4.24 is of finite type over $k$, and $\mathcal{SP}(n, \mathbf{a}, v)$ is an algebraic stack of finite type.

Lean: not yet in Lean.

### Proof in words

Boundedness says that all stable pairs with fixed invariants are fibres of one family of finite type. On a family of finite type every constructible invariant takes finitely many values, so the Cartier index of $K + \Delta$ is bounded, and a fixed multiple of an ample Cartier divisor is very ample with vanishing higher cohomology on all fibres. Once the pairs are embedded by $r(K + \Delta)$, they are subvarieties of bounded degree in projective spaces of bounded dimension, and those have finitely many Hilbert polynomials.

### Examples

**Example 13.5.4 (the descending chain condition is needed).** For $d \geq 5$ let $C_d \subseteq \mathbb{P}^2$ be a smooth curve of degree $d$ and $\Delta_d = \frac4d C_d$. The coefficient $\frac4d$ is less than $1$ and $C_d$ is smooth, so $(\mathbb{P}^2, \Delta_d)$ is klt. With $H$ a line, $K_{\mathbb{P}^2} + \Delta_d \sim_{\mathbb{Q}} -3H + 4H = H$ is ample, and $\operatorname{vol}(K + \Delta_d) = H^2 = 1$. So all these pairs are stable of dimension $2$ with volume $1$. Their supports $C_d$ have genus $\frac{(d-1)(d-2)}{2}$, which is unbounded. In a log bounded family the arithmetic genus of the support takes finitely many values, by generic flatness and Theorem P3.13.16, so the pairs do not form a log bounded set. The coefficient set $\{\frac4d : d \geq 5\}$ contains the strictly decreasing sequence $\frac45 > \frac46 > \frac47 > \dots$, so it does not satisfy the DCC, and Theorem 12.2.24 does not apply. With a fixed coefficient $a$, as in the functor $\mathcal{SP}(n, \mathbf{a}, v)$, the condition $\operatorname{vol} = (ad - 3)^2 = v$ fixes $d$.

**Example 13.5.5 (curves).** For $n = 1$ and $\Delta = 0$, a stable curve of genus $g \geq 2$ has $\omega_C^{\otimes 3}$ very ample and $H^1(C, \omega_C^{\otimes 3m}) = 0$ for $m \geq 1$, since $\deg \omega_C^{\otimes(1 - 3m)} < 0$ on every component. So $r = 3$ works, with $N = 5g - 6$ and the single Hilbert polynomial $P(m) = (6g - 6)m + 1 - g$ of Example 13.4.26. For weighted pointed curves $(C, \sum a_i p_i)$ one takes $r$ divisible by the denominators of the $a_i$, and Hassett shows that a fixed multiple of $\omega_C + \sum a_i p_i$ is very ample on all stable weighted pointed curves with given genus and weights (Has03).

**Example 13.5.6 (smooth hypersurfaces).** Let $X \subseteq \mathbb{P}^{n+1}$ be a smooth hypersurface of degree $d \geq n + 3$. By adjunction $K_X = \mathcal{O}_X(d - n - 2)$, which is very ample, and
$$\operatorname{vol}(K_X) = d (d - n - 2)^n.$$
For $m \geq 1$ the groups $H^i(X, \mathcal{O}_X(m(d - n - 2)))$ vanish for $0 < i < n$, from the exact sequence $0 \to \mathcal{O}_{\mathbb{P}}(j - d) \to \mathcal{O}_{\mathbb{P}}(j) \to \mathcal{O}_X(j) \to 0$, and $H^n(X, \mathcal{O}_X(j)) = H^0(X, \mathcal{O}_X(d - n - 2 - j))^\vee = 0$ for $j > d - n - 2$ by Serre duality, while $H^n(X, K_X) \cong k$ is not zero. So $r = 1$ fails part 3 of Theorem 13.5.2 for $m = 1$, and $r = 2$ works: $2K_X$ is very ample and $j = 2m(d - n - 2) > d - n - 2$ for $m \geq 1$. For quintic surfaces ($n = 2$, $d = 5$) the volume is $5$, $N + 1 = h^0(\mathcal{O}_X(2)) = 10$, and the smooth quintic surfaces form the open subset of $\mathbb{P}(H^0(\mathbb{P}^3, \mathcal{O}(5))) = \mathbb{P}^{55}$ of smooth surfaces, of dimension $55 - 15 = 40$ modulo $\mathrm{PGL}_4$. The stable surfaces with $K^2 = 5$ and $\chi(\mathcal{O}) = 5$ include degenerate ones that are not quintic hypersurfaces, and those need a larger $r$.

### Proof

*Outline of the proof of Theorem 13.5.2.* By Theorem 12.2.24 the stable pairs in $\mathcal{SP}(n, \mathbf{a}, v)$ form a log bounded set: there are a scheme $T$ of finite type, a projective morphism $Z \to T$ and a reduced divisor $B \subseteq Z$ such that each pair is isomorphic to a fibre $(Z_t, B_t)$ with $\operatorname{Supp} \Delta$ mapped onto $B_t$. Kollár shows that the locus of $t$ for which the fibre carries a stable pair with the given coefficients is constructible, and that after a finite stratification of $T$ into locally closed pieces, the pairs over each piece form a stable family over a reduced base (Kol23; for the boundary this uses HMX14 and HMX18). On each piece $K + \Delta$ is $\mathbb{Q}$-Cartier with some index $r_j$, and there are finitely many pieces, so a common multiple $r_0$ of the $r_j$ and of the denominators of the $a_i$ gives part 1. On each piece the line bundle $\omega^{[r_0]}(r_0\Delta)$ is relatively ample, and by the openness of very ampleness and of vanishing (Theorem P4.5.13), together with Noetherian induction on $T$, there is a multiple $r$ of $r_0$ such that part 2 holds on every fibre (Laz04, Section 1.2 on ampleness in families). Increase $r$ so that $r \geq 2$. For part 3, put $D = mr(K_X + \Delta)$, Cartier by part 1. Then $D - (K_X + \Delta) = (mr - 1)(K_X + \Delta)$ is ample because $mr - 1 \geq 1$, and Theorem 13.5.1 gives $H^i(X, \mathcal{O}_X(D)) = 0$ for $i > 0$. $\square$

*Proof of Proposition 13.5.3.* Let $(X, \Delta)$ be a stable pair in $\mathcal{SP}(n, \mathbf{a}, v)$ and $L = \mathcal{O}_X(r(K_X + \Delta))$. By Theorem 13.5.2 the complete linear system $|L|$ embeds $X$ in $\mathbb{P}^N$, so no hyperplane contains $X$, and $\mathcal{O}(1)|_X = L$. The degree of $X$ is $(L^n) = r^n v$. The scheme $X$ is connected, reduced and of pure dimension $n$. Let $X_1, \dots, X_c$ be its irreducible components, so $c \leq \sum_j \deg X_j = r^n v$, and let $\Lambda_j$ be the linear span of $X_j$. By Lemma 12.2.21, applied to $X_j \subseteq \Lambda_j$, $\dim \Lambda_j \leq \deg X_j + n - 1$. Since $X$ is connected, the components can be ordered so that each $X_j$ with $j \geq 2$ meets $X_1 \cup \dots \cup X_{j-1}$. Then $\Lambda_j$ meets the span $\Sigma_{j-1}$ of $X_1 \cup \dots \cup X_{j-1}$, so the span $\Sigma_j$ of $\Sigma_{j-1} \cup \Lambda_j$ has $\dim \Sigma_j \leq \dim \Sigma_{j-1} + \dim \Lambda_j$. Since $\Sigma_c = \mathbb{P}^N$,
$$N \leq \sum_{j=1}^c (\deg X_j + n - 1) = r^n v + c(n - 1) \leq n r^n v.$$
So $X$ is a reduced closed subscheme of pure dimension $n$ and degree $r^n v$ of $\mathbb{P}^N$ with $N$ bounded. Each component is a subvariety of degree at most $r^n v$, and there are at most $r^n v$ components. By Theorem 12.2.20 the components form a bounded family for each $N$, so their unions form a bounded family: take the product of at most $r^n v$ copies of the parameter spaces, the union of the universal subvarieties with the reduced structure, and stratify the product by generic flatness into finitely many locally closed pieces over which the union is flat. On each piece the Hilbert polynomial of the fibres is constant by Theorem P3.13.16. So $P$ takes finitely many values. For the divisors $D_i$, log boundedness (Theorem 12.2.24) and the same stratification give finitely many Hilbert polynomials. The scheme $H$ of Theorem 13.4.24 is then a locally closed subscheme of a finite union of products of Hilbert schemes, each of finite type (Theorem P8.1.2), so it is of finite type, and so is the quotient stack. $\square$

### Exercises

1. (A) Compute $\operatorname{vol}(K_X)$ for smooth hypersurfaces of degree $6$ and $7$ in $\mathbb{P}^3$ and of degree $6$ in $\mathbb{P}^4$, and check that $r = 2$ satisfies Theorem 13.5.2 for each while $r = 1$ does not.
2. (A) Show that the pairs $(\mathbb{P}^2, a C)$ with $C$ a smooth plane curve of degree $d$ and $a \in (0, 1)$ fixed are stable if and only if $ad > 3$, and that the volume $(ad - 3)^2$ determines $d$.
3. (B) Show that every stable pair $(C, \frac12 \sum_{i=1}^5 p_i)$ with $C$ a nodal curve of arithmetic genus $0$ has $C \cong \mathbb{P}^1$: a component with $\nu$ nodes and $w$ of the points has degree $-2 + \nu + \frac w2$, which must be positive. Show that $r = 2$ satisfies Theorem 13.5.2, with $N = 1$ and $P(m) = m + 1$, and that the bound $N \leq n r^n v$ of Proposition 13.5.3 is an equality here.
4. (B) Let $X$ be the union of two planes in $\mathbb{P}^3$ that meet along a line. Show that $X$ is connected, nondegenerate and reduced of degree $2$, and check the bound $N \leq \sum_j (\deg X_j + n - 1)$ of the proof of Proposition 13.5.3. Show that two planes in $\mathbb{P}^4$ that meet in one point give a connected surface of degree $2$ with $N = 4$, and explain why such a surface is not demi-normal.
5. (B) Show that the pairs $(\mathbb{P}^1, \sum_{i=1}^{3} (1 - \frac1{b_i}) q_i)$ with $b_i \geq 2$ and $\sum \frac1{b_i} < 1$ have coefficients in a DCC set, and that for fixed volume there are finitely many of them.
6. (C) Let $X \subseteq \mathbb{P}^3$ be a quintic surface with a single ordinary double point. Show that $K_X = \mathcal{O}_X(1)$ is Cartier and ample, that $X$ is a stable surface with $K_X^2 = 5$, and that the quintics with at most ordinary double points form an open subset of $\mathbb{P}^{55}$ whose quotient by $\mathrm{PGL}_4$ has dimension $40$.

### Lean

None of the statements of this section is in Lean. Mathlib has no Hilbert schemes and no vanishing theorems for singular pairs.

### Notes and history

Alexeev proved the boundedness of stable surfaces (Ale94), using the theory of log surfaces, and Kollár reduced the boundedness of stable pairs in general to a statement on volumes. Hacon, McKernan and Xu proved the descending chain condition for volumes and the boundedness of stable pairs with DCC coefficients (HMX14, HMX18). The vanishing theorem for slc pairs is due to Fujino (Fuj14), after work of Ambro and Kollár; Kollár's book Kol13 contains the version for semi-dc pairs used in the theory of hulls. The reduction from log boundedness to a uniform polarization is in Kol23.
