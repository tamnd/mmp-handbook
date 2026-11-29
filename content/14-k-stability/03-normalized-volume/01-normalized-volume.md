---
title: The normalized volume of a valuation
nodes: []
sources: [Li18, Liu18, JM12, Mus02, dFEM04, LX19, LLX20]
reads_with: [LLX20:2, Liu18:3, Xu25:5]
requires: [4.2, 4.6, P8.12, 14.2]
level: research
kind: theorem
status: drafted
drafted_by: writer@claude-opus-5-5
reviewed_by: []
---
## The normalized volume of a valuation

### Statement

Throughout, $X$ is a normal variety of dimension $n$ over an algebraically closed field $k$ of characteristic $0$, $x \in X$ is a closed point, $R = \mathcal{O}_{X, x}$ and $\mathfrak{m}$ is its maximal ideal. The length of an $R$-module of finite length is $\ell$, and the Hilbert-Samuel multiplicity of an $\mathfrak{m}$-primary ideal $\mathfrak{a}$ is $e(\mathfrak{a}) = \lim_k n! \, \ell(R/\mathfrak{a}^k) / k^n$.

**Definition 14.3.1 (valuations centred at a point and their volumes).** A *valuation centred at $x$* is a map $v \colon K(X)^\times \to \mathbb{R}$ with $v(fg) = v(f) + v(g)$ and $v(f + g) \geq \min(v(f), v(g))$, trivial on $k^\times$, such that $v \geq 0$ on $R$ and $v > 0$ on $\mathfrak{m}$. The set of these is $\operatorname{Val}_{X, x}$.

1. For $\lambda > 0$ the *valuation ideal* is $\mathfrak{a}_\lambda(v) = \{ f \in R : v(f) \geq \lambda \}$. It is $\mathfrak{m}$-primary, and $\mathfrak{a}_\lambda \mathfrak{a}_\mu \subseteq \mathfrak{a}_{\lambda + \mu}$.
2. The *volume* of $v$ is
$$\operatorname{vol}(v) = \lim_{\lambda \to \infty} \frac{n! \, \ell(R / \mathfrak{a}_\lambda(v))}{\lambda^n}.$$
The limit exists; this is cited from LLX20, Section 2.
3. For a prime divisor $E$ over $X$ whose centre on $X$ is $x$ and $c > 0$, the valuation $c \operatorname{ord}_E$ is centred at $x$. Such valuations are *divisorial*.

**Definition 14.3.2 (log discrepancy and normalized volume).** Let $x \in X$ be a klt point (Definition 4.2.1). The *log discrepancy* $A_X \colon \operatorname{Val}_{X, x} \to (0, \infty]$ is the function of Jonsson and Mustaţă (JM12). It satisfies $A_X(c \operatorname{ord}_E) = c \, A_X(E)$, with $A_X(E)$ as in Definition 14.2.1, and $A_X(cv) = c A_X(v)$. The *normalized volume* of $v$ is
$$\widehat{\operatorname{vol}}(v) = A_X(v)^n \operatorname{vol}(v)$$
if $A_X(v) < \infty$ and $+\infty$ otherwise, and the *normalized volume of $x \in X$* is $\widehat{\operatorname{vol}}(x, X) = \inf_{v \in \operatorname{Val}_{X, x}} \widehat{\operatorname{vol}}(v)$.

**Lemma 14.3.3 (scaling and comparison).** Let $v, w \in \operatorname{Val}_{X, x}$ and $c > 0$.

1. $\operatorname{vol}(cv) = c^{-n} \operatorname{vol}(v)$, so $\widehat{\operatorname{vol}}(cv) = \widehat{\operatorname{vol}}(v)$.
2. If $v(f) \leq w(f)$ for all $f \in R$, then $\operatorname{vol}(v) \geq \operatorname{vol}(w)$.
3. For every $\mathfrak{m}$-primary ideal $\mathfrak{a}$, $v(\mathfrak{a})^n \operatorname{vol}(v) \leq e(\mathfrak{a})$, where $v(\mathfrak{a}) = \min_{f \in \mathfrak{a}} v(f)$.

Lean: not yet in Lean.

**Theorem 14.3.4 (Liu's formula).** Let $x \in X$ be a klt point. Then
$$\widehat{\operatorname{vol}}(x, X) = \inf_E \widehat{\operatorname{vol}}(\operatorname{ord}_E) = \inf_{\mathfrak{a}} \operatorname{lct}(X; \mathfrak{a})^n \, e(\mathfrak{a}),$$
where $E$ runs over the prime divisors over $X$ with centre $x$ and $\mathfrak{a}$ over the $\mathfrak{m}$-primary ideals of $R$, and $\operatorname{lct}(X; \mathfrak{a})$ is the local threshold at $x$ of Definition 4.6.2.

Lean: not yet in Lean.

**Theorem 14.3.5 (smooth points).** If $x \in X$ is a smooth point, then $\widehat{\operatorname{vol}}(x, X) = n^n$, and the infimum is attained by $\operatorname{ord}_x$, the valuation of the exceptional divisor of the blow-up of $x$. Conversely, every klt point has $\widehat{\operatorname{vol}}(x, X) \leq n^n$, with equality only at smooth points; this converse is cited from LX19.

Lean: not yet in Lean.

**Proposition 14.3.6 (the vertex of a cone).** Let $V$ be a smooth projective variety of dimension $n - 1$, $L$ an ample line bundle with $-K_V \sim_{\mathbb{Q}} r' L$ for a rational $r' > 0$, and $X = C(V, L)$ the cone of Definition P8.12.1, with vertex $x$ and resolution $f \colon Y \to X$ with exceptional divisor $E \cong V$. Then $x \in X$ is klt, and the vertex valuation $v_0 = \operatorname{ord}_E$ has
$$A_X(v_0) = r', \qquad \operatorname{vol}(v_0) = (L^{n-1}), \qquad \widehat{\operatorname{vol}}(v_0) = r'^n (L^{n-1}) = r' \, (-K_V)^{n-1}.$$

Lean: not yet in Lean.

### Proof in words

The volume of a valuation counts how many functions vanish to order less than $\lambda$, and the log discrepancy is the cost of the valuation for the canonical class. Scaling a valuation scales both in opposite directions, so the product $A^n \operatorname{vol}$ is the natural invariant. Every valuation gives the ideals $\mathfrak{a}_\lambda(v)$, whose thresholds and multiplicities bound its normalized volume from above. Every primary ideal has a divisor that computes its threshold, and the volume of that divisor is bounded by the multiplicity. So the infimum over valuations is an infimum over divisors and over ideals. At a smooth point the inequality $\operatorname{lct}(\mathfrak{a})^n e(\mathfrak{a}) \geq n^n$ of de Fernex, Ein and Mustaţă gives the lower bound, and the blow-up of the point attains it. On a cone the graded pieces of the section ring compute the volume of the vertex valuation by Riemann-Roch.

### Examples

**Example 14.3.7 (monomial valuations on affine space).** Let $X = \mathbb{A}^n$, $x = 0$, and $\alpha \in \mathbb{R}_{> 0}^n$. The monomial valuation $v_\alpha$ is $v_\alpha(\sum_u c_u y^u) = \min \{ \langle \alpha, u \rangle : c_u \neq 0 \}$. Its valuation ideals are spanned by monomials, and $\ell(R/\mathfrak{a}_\lambda(v_\alpha))$ is the number of $u \in \mathbb{Z}_{\geq 0}^n$ with $\langle \alpha, u \rangle < \lambda$, which is $\frac{\lambda^n}{n! \prod_i \alpha_i} + O(\lambda^{n-1})$. So $\operatorname{vol}(v_\alpha) = \prod_i \alpha_i^{-1}$. For $\alpha \in \mathbb{Z}_{>0}^n$ the valuation $v_\alpha$ is a multiple of the exceptional divisor of the weighted blow-up with weights $\alpha$, of log discrepancy $\sum_i \alpha_i$ (Theorem 4.6.20, applied to the cone $\mathbb{R}_{\geq 0}^n$), and the formula $A(v_\alpha) = \sum_i \alpha_i$ holds for all $\alpha$ (JM12). So
$$\widehat{\operatorname{vol}}(v_\alpha) = \frac{(\sum_i \alpha_i)^n}{\prod_i \alpha_i} \geq n^n$$
by the inequality between the arithmetic and geometric means, with equality if and only if all $\alpha_i$ are equal. For $n = 2$ and $\alpha = (1, 2)$ this gives $\frac92$.

**Example 14.3.8 (the quotient $\frac1n(1,1)$).** Let $X = C(\mathbb{P}^1, \mathcal{O}(n))$, which is $\frac1n(1, 1)$ by Example 4.2.24 and Example P8.12.4, a surface. Here $-K_{\mathbb{P}^1} = \mathcal{O}(2) \sim_{\mathbb{Q}} \frac2n L$, so $r' = \frac2n$, and $(L) = n$. Proposition 14.3.6 gives $\widehat{\operatorname{vol}}(v_0) = \frac4{n^2} \cdot n = \frac4n$, so $\widehat{\operatorname{vol}}(x, X) \leq \frac4n$. Section 2 shows equality. For $n = 1$ this is the smooth point $\mathbb{A}^2$, with value $4 = 2^2$.

**Example 14.3.9 (ordinary double points).** Let $n \geq 2$ and $X = \{ y_1^2 + \dots + y_{n+1}^2 = 0 \} \subseteq \mathbb{A}^{n+1}$, the cone $C(Q, \mathcal{O}(1))$ over a smooth quadric $Q \subseteq \mathbb{P}^n$ of dimension $n - 1$ (part 3 of Proposition P8.12.2, since $Q$ is projectively normal). For $n \geq 3$, $-K_Q = \mathcal{O}(n - 1)$, so $r' = n - 1$ and $(L^{n-1}) = 2$, and Proposition 14.3.6 gives $\widehat{\operatorname{vol}}(v_0) = 2(n-1)^n$. For $n = 2$, $Q$ is a conic, $X$ is $\frac12(1,1)$, and the value is $2 = 2 \cdot 1^2$, in agreement with Example 14.3.8. So $\widehat{\operatorname{vol}}(x, X) \leq 2(n-1)^n < n^n$.

**Example 14.3.10 (the cone over a cubic surface).** Let $V \subseteq \mathbb{P}^3$ be a smooth cubic surface and $X = \{ f = 0 \} \subseteq \mathbb{A}^4$ its affine cone, so $n = 3$, $L = \mathcal{O}_V(1) = -K_V$, $r' = 1$ and $(L^2) = 3$. Proposition 14.3.6 gives $\widehat{\operatorname{vol}}(v_0) = 3$. For the cone over a smooth cubic curve, $r' = 0$, and the vertex is lc but not klt (Theorem 4.2.19), so the normalized volume is not defined.

### Proof

*Proof of the claims in Definition 14.3.1.* Since $v > 0$ on $\mathfrak{m}$ and $\mathfrak{m}$ is finitely generated, $c = v(\mathfrak{m}) > 0$, so $\mathfrak{m}^j \subseteq \mathfrak{a}_\lambda(v)$ for $j \geq \lambda / c$, and $\mathfrak{a}_\lambda(v)$ is $\mathfrak{m}$-primary. The inclusion $\mathfrak{a}_\lambda \mathfrak{a}_\mu \subseteq \mathfrak{a}_{\lambda + \mu}$ is the additivity of $v$. $\square$

*Proof of Lemma 14.3.3.* For part 1, $\mathfrak{a}_\lambda(cv) = \mathfrak{a}_{\lambda / c}(v)$, so
$$\operatorname{vol}(cv) = \lim_\lambda \frac{n! \, \ell(R / \mathfrak{a}_{\lambda/c}(v))}{\lambda^n} = c^{-n} \operatorname{vol}(v),$$
and $A_X(cv)^n \operatorname{vol}(cv) = c^n A_X(v)^n c^{-n} \operatorname{vol}(v)$. For part 2, $\mathfrak{a}_\lambda(v) \subseteq \mathfrak{a}_\lambda(w)$, so $\ell(R/\mathfrak{a}_\lambda(v)) \geq \ell(R/\mathfrak{a}_\lambda(w))$. For part 3, put $s = v(\mathfrak{a}) > 0$. Every element of $\mathfrak{a}^k$ is a sum of products of $k$ elements of $\mathfrak{a}$, so $v \geq ks$ on $\mathfrak{a}^k$ and $\mathfrak{a}^k \subseteq \mathfrak{a}_{ks}(v)$. Then $\ell(R/\mathfrak{a}^k) \geq \ell(R/\mathfrak{a}_{ks}(v))$. Multiplying by $n!/k^n$ and letting $k \to \infty$ gives $e(\mathfrak{a}) \geq s^n \operatorname{vol}(v)$. $\square$

*Proof of Theorem 14.3.4.* Put $I_1 = \inf_E \widehat{\operatorname{vol}}(\operatorname{ord}_E)$ and $I_2 = \inf_{\mathfrak{a}} \operatorname{lct}(X; \mathfrak{a})^n e(\mathfrak{a})$. Since divisorial valuations are valuations, $\widehat{\operatorname{vol}}(x, X) \leq I_1$.

First, $I_2 \leq \widehat{\operatorname{vol}}(x, X)$. Let $v \in \operatorname{Val}_{X, x}$ with $A_X(v) < \infty$, and let $m \geq 1$ be an integer. The inequality $\operatorname{lct}(X; \mathfrak{b}) \leq A_X(v) / v(\mathfrak{b})$ holds for every valuation $v$ and every nonzero ideal $\mathfrak{b}$; for divisorial $v$ it is part 2 of Theorem 4.6.3, and in general it is cited from JM12. Applied to $\mathfrak{b} = \mathfrak{a}_m(v)$, with $v(\mathfrak{a}_m(v)) \geq m$, it gives
$$\operatorname{lct}(X; \mathfrak{a}_m(v))^n \, e(\mathfrak{a}_m(v)) \leq A_X(v)^n \, \frac{e(\mathfrak{a}_m(v))}{m^n}.$$
The ideals $\mathfrak{a}_m(v)$ form a graded sequence of $\mathfrak{m}$-primary ideals, and for such a sequence $\lim_m e(\mathfrak{a}_m)/m^n = \lim_m n! \, \ell(R/\mathfrak{a}_m)/m^n$ (Mus02). The right side therefore tends to $\widehat{\operatorname{vol}}(v)$, so $I_2 \leq \widehat{\operatorname{vol}}(v)$.

Second, $I_1 \leq I_2$. Let $\mathfrak{a}$ be $\mathfrak{m}$-primary. By part 2 of Theorem 4.6.3 there is a prime divisor $E$ over $X$ with $\operatorname{ord}_E \mathfrak{a} > 0$ and $\operatorname{lct}_x(X; \mathfrak{a}) = A_X(E) / \operatorname{ord}_E \mathfrak{a}$, and by part 3 its centre contains $x$. Since $\mathfrak{a}$ is $\mathfrak{m}$-primary and $\operatorname{ord}_E \mathfrak{a} > 0$, the centre of $E$ lies in the cosupport $\{x\}$, so it is $x$. By part 3 of Lemma 14.3.3,
$$\widehat{\operatorname{vol}}(\operatorname{ord}_E) = A_X(E)^n \operatorname{vol}(\operatorname{ord}_E) \leq \frac{A_X(E)^n}{(\operatorname{ord}_E \mathfrak{a})^n} e(\mathfrak{a}) = \operatorname{lct}(X; \mathfrak{a})^n e(\mathfrak{a}).$$
So $I_1 \leq I_2 \leq \widehat{\operatorname{vol}}(x, X) \leq I_1$. $\square$

*Proof of Theorem 14.3.5.* The statement is local, and the completion of $R$ is a power series ring, so the lengths are those of $k[y_1, \dots, y_n]$ localized at the origin. The exceptional divisor of the blow-up of $x$ has $A_X = n$ (its discrepancy is $n - 1$), and $\operatorname{ord}_x = v_{(1, \dots, 1)}$ in the notation of Example 14.3.7, so $\operatorname{vol}(\operatorname{ord}_x) = 1$ and $\widehat{\operatorname{vol}}(\operatorname{ord}_x) = n^n$. For the lower bound, de Fernex, Ein and Mustaţă proved that $\operatorname{lct}(\mathfrak{a})^n e(\mathfrak{a}) \geq n^n$ for every $\mathfrak{m}$-primary ideal $\mathfrak{a}$ of a regular local ring of dimension $n$ (dFEM04); this is cited. Theorem 14.3.4 then gives $\widehat{\operatorname{vol}}(x, X) \geq n^n$. The converse is cited. $\square$

*Proof of Proposition 14.3.6.* Write $R(V, L) = \bigoplus_{j \geq 0} R_j$ with $R_j = H^0(V, jL)$. By Theorem 4.2.19, with $K_V \sim_{\mathbb{Q}} rL$ for $r = -r'$, the discrepancy of $E$ is $a = -1 + r' > -1$, so $x \in X$ is klt and $A_X(v_0) = a + 1 = r'$. Since $\mathcal{O}_Y(-E) \cong p^* L$ for the bundle projection $p \colon Y \to V$ (Proposition P8.12.3), a homogeneous element of $R_j$ vanishes to order exactly $j$ along $E$, and $v_0(\sum_j f_j) = \min \{ j : f_j \neq 0 \}$ because the $\mathbb{G}_m$-action on $Y$ preserves $E$ and acts on $R_j$ with weight $j$. So $\mathfrak{a}_m(v_0)$ is the localization of $\bigoplus_{j \geq m} R_j$, an ideal supported at the vertex, and
$$\ell(R / \mathfrak{a}_m(v_0)) = \sum_{j=0}^{m-1} h^0(V, jL) = \sum_{j=0}^{m-1} \Big( \frac{(L^{n-1})}{(n-1)!} j^{n-1} + O(j^{n-2}) \Big) = \frac{(L^{n-1})}{n!} m^n + O(m^{n-1})$$
by asymptotic Riemann-Roch. So $\operatorname{vol}(v_0) = (L^{n-1})$. Finally $r'^n (L^{n-1}) = r' \, ((r'L)^{n-1}) = r' (-K_V)^{n-1}$. $\square$

### Exercises

1. (A) Prove the claims of Example 14.3.7 for rational $\alpha$: show that $\#\{ u \in \mathbb{Z}_{\geq 0}^n : \langle \alpha, u \rangle < \lambda \} = \frac{\lambda^n}{n! \prod_i \alpha_i} + O(\lambda^{n-1})$, and that $\widehat{\operatorname{vol}}(v_\alpha) \geq n^n$ with equality only on the ray of $(1, \dots, 1)$.
2. (A) Let $\mathfrak{a} = (y_1^a, y_2^b) \subseteq k[y_1, y_2]$. Show with the monomial valuation of weights $(\frac1a, \frac1b)$ and Theorem 4.6.3 that $\operatorname{lct}(\mathfrak{a}) = \frac1a + \frac1b$, that $e(\mathfrak{a}) = ab$, and that $\operatorname{lct}(\mathfrak{a})^2 e(\mathfrak{a}) \geq 4$, in agreement with Theorem 14.3.5.
3. (A) Use Proposition 14.3.6 to show that the cone over $\mathbb{P}^{n-1}$ with $L = \mathcal{O}(1)$ has $\widehat{\operatorname{vol}}(v_0) = n^n$, and the cone over $\mathbb{P}^{n-1}$ with $L = \mathcal{O}(d)$, the quotient $\frac1d(1, \dots, 1)$ (Example P8.12.13), has $\widehat{\operatorname{vol}}(v_0) = \frac{n^n}{d}$.
4. (B) In the situation of Proposition 14.3.6, show that replacing $L$ by $dL$ divides $\widehat{\operatorname{vol}}(v_0)$ by $d$. Explain this with the finite map $C(V, L) \to C(V, dL)$ given by the Veronese subring, of degree $d$.
5. (B) Let $x \in X$ be a klt point and $\mathfrak{m}$ its maximal ideal. Show that $\widehat{\operatorname{vol}}(x, X) \leq \operatorname{lct}(X; \mathfrak{m})^n \operatorname{mult}_x X$. For the ordinary double point of Example 14.3.9, show that $\operatorname{lct}(X; \mathfrak{m}) = n - 1$ and that the bound is $2(n-1)^n$.
6. (C) Prove the case $n = 2$ of the inequality of dFEM04: for an $\mathfrak{m}$-primary ideal $\mathfrak{a}$ of $k[y_1, y_2]$ localized at the origin, $\operatorname{lct}(\mathfrak{a})^2 e(\mathfrak{a}) \geq 4$. First treat monomial ideals with the Newton polygon, where $\operatorname{lct}$ is the reciprocal of the coordinate $c$ with $(c, c)$ on the boundary of the Newton polygon (Howald). Then reduce to this case by a flat degeneration to an initial monomial ideal, under which $e$ does not change and $\operatorname{lct}$ does not increase.

### Lean

None of the statements of this section is in Lean, and the project has no node for valuations or the normalized volume.

### Notes and history

Li introduced the normalized volume of a klt singularity (Li18) and conjectured the existence, uniqueness and finite generation properties of its minimizer that Section 2 records. Liu proved Theorem 14.3.4 (Liu18), which turns questions about valuations into questions about ideals. The inequality $\operatorname{lct}(\mathfrak{a})^n e(\mathfrak{a}) \geq n^n$ at smooth points is due to de Fernex, Ein and Mustaţă (dFEM04), and the equality of the volume and the limit of normalized multiplicities of a graded sequence to Mustaţă (Mus02) and to Ein, Lazarsfeld and Smith. Jonsson and Mustaţă defined the log discrepancy of a general valuation on a smooth variety (JM12), and the definition extends to klt singularities through a log resolution. The bound $\widehat{\operatorname{vol}}(x, X) \leq n^n$ with equality only at smooth points is due to Liu and Xu (LX19). The survey LLX20 covers the whole theory.
