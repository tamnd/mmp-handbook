---
title: KSBA limits of plane quintics
nodes: []
sources: [Hac04, HP10, KSB88, Kol13]
reads_with: []
requires: [4.2, 4.6, 13.4, 13.5]
level: research
kind: theorem
status: drafted
drafted_by: writer@claude-opus-5-5
reviewed_by: []
---
## KSBA limits of plane quintics

### Statement

Let $C \subset \mathbb{P}^2$ be a plane quintic and $H$ the class of a line. For $c \in \mathbb{Q}$ the divisor $K_{\mathbb{P}^2} + cC$ has class $(5c - 3)H$, so it is ample exactly when $c > \frac35$. Fix a rational number $\varepsilon$ with $0 < \varepsilon < \frac{1}{90}$ and put $c = \frac35 + \varepsilon$. Then $K_{\mathbb{P}^2} + cC = 5\varepsilon H$ and the volume is $((K_{\mathbb{P}^2} + cC)^2) = 25\varepsilon^2$.

**Definition 13.6.8 (the moduli space of quintic pairs).** Let $M_c$ be the closure, in the coarse moduli space $SP(2, (c), 25\varepsilon^2)$ of Theorem 13.4.25, of the locus of pairs $(\mathbb{P}^2, cC)$ with $C$ a smooth quintic. It is a projective variety by Theorem 13.5.16. Its points are the stable limits of one-parameter families of smooth plane quintic pairs.

**Proposition 13.6.9 (the pairs on the plane).** Let $C$ be a plane quintic. The pair $(\mathbb{P}^2, cC)$ is stable if and only if $\operatorname{lct}(\mathbb{P}^2; C) \geq c$.

Lean: not yet in Lean.

**Proposition 13.6.10 (which singularities are allowed).** Let $C$ be a plane quintic. Then $\operatorname{lct}(\mathbb{P}^2; C) \geq c$ if and only if $C$ is reduced and every singular point of $C$ is of type $A_k$ with $1 \leq k \leq 8$, $D_4$ or $D_5$. More precisely, at a point $p \in C$:

1. if $C$ is not reduced at $p$, or $\operatorname{mult}_p C \geq 4$, then $\operatorname{lct}_p \leq \frac12$;
2. an $A_k$ point, analytically $x^2 + y^{k+1} = 0$, has $\operatorname{lct}_p = \frac12 + \frac{1}{k+1}$;
3. a $D_k$ point, analytically $x^2 y + y^{k-1} = 0$ with $k \geq 4$, has $\operatorname{lct}_p = \frac{k}{2(k-1)}$;
4. a triple point whose tangent cone is a triple line has $\operatorname{lct}_p \leq \frac{7}{12}$.

The smallest threshold among the allowed points is $\frac{11}{18}$, at $A_8$, and the largest among the excluded points is $\frac35$, at $A_9$ and $D_6$.

Lean: not yet in Lean.

**Theorem 13.6.11 (Hacking; Hacking and Prokhorov; cited).** For plane curves of degree $d$ with $3 \nmid d$, and so for quintics, Hacking proves that the moduli space of the pairs $(X, (\frac3d + \varepsilon) D)$ that are stable limits of smooth plane curve pairs is a projective variety, and that every surface $X$ that occurs is a $\mathbb{Q}$-Gorenstein degeneration of $\mathbb{P}^2$: it is the central fibre of a $\mathbb{Q}$-Gorenstein family over a disc whose general fibre is $\mathbb{P}^2$ (Hac04). Hacking and Prokhorov classify the projective surfaces with quotient singularities that admit such a degeneration: they are the $\mathbb{Q}$-Gorenstein partial smoothings of the weighted projective planes $\mathbb{P}(a^2, b^2, c^2)$, where $(a, b, c)$ is a solution of the Markov equation $a^2 + b^2 + c^2 = 3abc$ (HP10). The solution $(1, 1, 1)$ gives $\mathbb{P}^2$ and the solution $(1, 1, 2)$ gives $\mathbb{P}(1, 1, 4)$. The exact hypotheses of these statements should be consulted in Hac04 and HP10.

Lean: not yet in Lean.

### Proof in words

A pair on the normal surface $\mathbb{P}^2$ is slc exactly when it is lc, and $K + cC$ is ample for every quintic. So stability is a condition on log canonical thresholds, and the thresholds of plane curve singularities come from Newton polygons and one weighted blow-up. A quintic with a bad singularity has a stable limit on another surface. To find it, base change and change coordinates so that the singularity is blown up into a curve of the new central fibre; when the curve is a double conic, the new central fibre is the cone $\mathbb{P}(1, 1, 4)$ over the conic.

### Examples

**Example 13.6.12 (a quadruple point becomes a line and a quartic).** Let $f_4(y, z)$ and $f_5(y, z)$ be binary forms of degrees $4$ and $5$ with distinct roots, and let $C_0 = \{x f_4(y, z) + f_5(y, z) = 0\}$. The point $p = [1 : 0 : 0]$ is an ordinary quadruple point of $C_0$, so $(\mathbb{P}^2, cC_0)$ is not lc by Proposition 13.6.10. Consider the family $C_t = \{x f_4(y, z) + f_5(y, z) + t x^5 = 0\}$ over a disc with coordinate $t$. The base locus of the pencil is $\{x = 0, f_5(y, z) = 0\}$, five points, at which the partial derivative of the equation in $x$ is $f_4(y, z) + 5tx^4 = f_4(y, z)$, nonzero because $f_4$ and $f_5$ have no common root for general choices. So $C_t$ is smooth for general $t$ by Bertini's theorem.

Base change by $t = s^4$ and substitute $y = s y'$, $z = s z'$, an automorphism of $\mathbb{P}^2$ for $s \neq 0$. The equation becomes
$$s^4 x f_4(y', z') + s^5 f_5(y', z') + s^4 x^5 = s^4 \big( x f_4(y', z') + x^5 + s f_5(y', z') \big).$$
So over the punctured disc the family is isomorphic to $\{x f_4(y', z') + x^5 + s f_5(y', z') = 0\} \subset \mathbb{P}^2 \times \Delta^*$, which extends over $s = 0$ with central fibre
$$C'_0 = \{x (f_4(y', z') + x^4) = 0\} = L + Q.$$
The quartic $Q = \{f_4 + x^4 = 0\}$ is smooth: its partial derivatives are $4x^3$ and the two partial derivatives of $f_4$, and these vanish together only at $x = 0$, $y' = z' = 0$, since $f_4$ has distinct roots. The line $L = \{x = 0\}$ meets $Q$ in the four points $f_4(y', z') = 0$, transversally. So $C'_0$ is a nodal curve, $\operatorname{lct}(\mathbb{P}^2; C'_0) = 1 \geq c$, and $(\mathbb{P}^2, cC'_0)$ is stable by Proposition 13.6.9. The family $(\mathbb{P}^2 \times \Delta, c\,\mathcal{C}')$ is a stable family, and by the uniqueness of stable limits (Theorem 13.5.8) the stable limit of $(\mathbb{P}^2, cC_t)$ is $(\mathbb{P}^2, c(L + Q))$. The four points $L \cap Q$ are the four tangent directions of $C_0$ at $p$: the limit remembers the tangent cone of the quadruple point, and the quintic $f_5$ is lost.

**Example 13.6.13 (a double conic and a line: a limit on $\mathbb{P}(1, 1, 4)$).** Take coordinates $x, y, w$ on $\mathbb{P}^2$, the conic $q = xy - w^2$, a line $l = \alpha x + \beta y + \gamma w$ that meets $\{q = 0\}$ in two distinct points, and a general quintic $f$. Let $C_t = \{q^2 l + t f = 0\}$. The central fibre $2Q + L$ is not reduced, so $(\mathbb{P}^2, cC_0)$ is not lc. At a base point $p$ of the pencil on $Q$ the gradient of $q^2 l + tf$ is $t \nabla f(p)$, which is nonzero for $t \neq 0$ because $f$ is general. At a base point on $L$ away from $Q$ the gradient is $q(p)^2 \nabla l + t \nabla f(p)$, which vanishes for at most one $t$. By Bertini's theorem $C_t$ is smooth for general $t$.

Base change by $t = s^2$. Let $\mathbb{P}(1, 1, 1, 2)$ have coordinates $x, y, w, \sigma$ with $\sigma$ of weight $2$, and let
$$\mathcal{X} = \{xy - w^2 = s\sigma\} \subset \mathbb{P}(1, 1, 1, 2) \times \Delta, \qquad \mathcal{D} = \{\sigma^2 l + f = 0\} \cap \mathcal{X}.$$
For $s \neq 0$ the equation of $\mathcal{X}$ solves for $\sigma = q/s$, so $X_s \cong \mathbb{P}^2$, and on it $\sigma^2 l + f = s^{-2}(q^2 l + s^2 f)$. So $D_s = C_{s^2}$. For $s = 0$ the fibre $X_0 = \{xy = w^2\}$ is the image of the isomorphism $\mathbb{P}(1, 1, 4) \to X_0$, $[a : b : u] \mapsto [a^2 : b^2 : ab : u]$, and this is the degeneration of Example 13.4.9; the family $\mathcal{X} \to \Delta$ is $\mathbb{Q}$-Gorenstein. The central divisor is
$$D_0 = \{u^2\, g_2(a, b) + g_{10}(a, b) = 0\} \in |\mathcal{O}_{\mathbb{P}(1,1,4)}(10)|, \qquad g_2 = l(a^2, b^2, ab), \quad g_{10} = f(a^2, b^2, ab).$$

The pair $(X_0, cD_0)$ is stable. Near the vertex $[0 : 0 : 1]$, the point $\frac14(1,1)$, set $u = 1$: the chart is $\mathbb{A}^2_{a,b}/\mu_4$ with $\mu_4$ acting by $\zeta \cdot (a, b) = (\zeta a, \zeta b)$, and the preimage of $D_0$ is $\{g_2(a, b) + g_{10}(a, b) = 0\}$. The quadratic form $g_2 = \alpha a^2 + \beta b^2 + \gamma ab$ has distinct roots because $l$ meets the conic in two points, so the preimage has a node at the origin and the pair $(\mathbb{A}^2, c \cdot \text{node})$ is klt. The quotient map is étale in codimension $1$, so by Theorem 4.2.29 the pair $(X_0, cD_0)$ is klt near the vertex. Away from the vertex $X_0$ is smooth. The forms $g_{10}$ run through all binary forms of degree $10$ as $f$ varies, because restriction $H^0(\mathbb{P}^2, \mathcal{O}(5)) \to H^0(Q, \mathcal{O}_Q(5)) = H^0(\mathbb{P}^1, \mathcal{O}(10))$ is surjective, as $H^1(\mathbb{P}^2, \mathcal{O}(3)) = 0$. So the linear system spanned by $u^2 g_2$ and all forms $g_{10}$ has the vertex as its only base point. Its general member is smooth away from the vertex by Bertini's theorem, and after scaling it has the form $u^2 g_2 + g_{10}$. So $D_0$ is smooth away from the vertex for general $f$. Finally $K_{X_0} = \mathcal{O}(-6)$ and
$$K_{X_0} + cD_0 = \mathcal{O}(-6 + 10c) = \mathcal{O}(10\varepsilon), \qquad ((K_{X_0} + cD_0)^2) = \frac{(10\varepsilon)^2}{4} = 25\varepsilon^2,$$
which is ample and has the volume of the generic fibre, as Proposition 13.4.7 requires. So $(\mathcal{X}, c\mathcal{D}) \to \Delta$ is a stable family and $(\mathbb{P}(1, 1, 4), cD_0)$ is the stable limit of $(\mathbb{P}^2, cC_t)$, by Theorem 13.5.8. The divisor $\mathcal{O}(10)$ is not Cartier at the vertex, where $\mathcal{O}(4)$ generates the local class group modulo Cartier divisors, but $2D_0 \in |\mathcal{O}(20)|$ is Cartier. The point $\frac14(1,1)$ is the T-singularity $\frac{1}{dn^2}(1, dna - 1)$ with $d = 1$, $n = 2$, $a = 1$.

The curve $D_0$ has two smooth branches at the vertex, the images of the two lines of the node. On the minimal resolution $\mathbb{F}_4 \to \mathbb{P}(1, 1, 4)$, with negative section $E$ and fibre $F$, the strict transform of $D_0$ is $\tilde{D} = 2E + 10F$, a double cover of $\mathbb{P}^1$ through the projection $[a : b]$. It is branched over the $10$ roots of $g_{10}$ and the $2$ roots of $g_2$, so it has genus $5$, and $\tilde{D}(\tilde{D} + K_{\mathbb{F}_4}) = (2E + 10F)(4F) = 8$ confirms $p_a = 5$. The curve $D_0$ is obtained from $\tilde{D}$ by gluing the two ramification points over the roots of $g_2$ into a node, so $p_a(D_0) = 6$, the genus of a smooth plane quintic.

### Proof

*Proof of Proposition 13.6.9.* The surface $\mathbb{P}^2$ is normal, so $(\mathbb{P}^2, cC)$ is slc if and only if it is lc, and $K_{\mathbb{P}^2} + cC = 5\varepsilon H$ is ample. The pair is lc if and only if $c \leq \operatorname{lct}(\mathbb{P}^2; C)$, by the definition of the log canonical threshold. $\square$

*Proof of Proposition 13.6.10.* The threshold is the minimum of the local thresholds $\operatorname{lct}_p$ over $p \in C$, it equals $1$ at smooth points of a reduced curve, and it is an analytic invariant of the germ $(\mathbb{P}^2, C)$ at $p$.

Part 1. If a component of $C$ through $p$ has multiplicity $r \geq 2$ in $C$, then $\operatorname{lct}_p \leq \frac1r \leq \frac12$ by Proposition 4.6.5, part 1, with $\Delta = 0$. If $\operatorname{mult}_p C \geq 4$, then $\operatorname{lct}_p \leq \frac{2}{\operatorname{mult}_p C} \leq \frac12$ by Proposition 4.6.5, part 2.

Part 2 is Example 4.6.13 with $a = 2$ and $b = k + 1$.

Part 3. Let $\mathfrak{a} = (x^2 y, y^{k-1})$. The lower boundary of its Newton polyhedron consists of the segment from $(0, k - 1)$ to $(2, 1)$ and the horizontal ray from $(2, 1)$. The segment lies on the line $p_2 = (k - 1) - \frac{k-2}{2} p_1$, and the diagonal point $(t, t)$ on it has $t \cdot \frac{k}{2} = k - 1$, so $t_0 = \frac{2(k-1)}{k}$, which lies in $[1, 2]$. By Theorem 4.6.11, $\operatorname{lct}(\mathbb{A}^2; \mathfrak{a}) = \frac{k}{2(k-1)} < 1$. By Corollary 4.6.12, the polynomial $c_1 x^2 y + c_2 y^{k-1}$ has threshold $\frac{k}{2(k-1)}$ for $(c_1, c_2)$ in a nonempty open set $V$. The torus acts on the coefficients by $(\lambda, \mu) \colon (c_1, c_2) \mapsto (\lambda^2 \mu c_1, \mu^{k-1} c_2)$ through the substitution $x \mapsto \lambda x$, $y \mapsto \mu y$, and this action is transitive on $(k^*)^2$. Since $V$ meets $(k^*)^2$ and thresholds are invariant under automorphisms, every $(c_1, c_2) \in (k^*)^2$ has threshold $\frac{k}{2(k-1)}$, in particular $(1, 1)$.

Part 4. Choose local coordinates with $p$ at the origin and tangent cone $\{y^3 = 0\}$, so that the local equation is $h = \lambda y^3 + h_{\geq 4}$ with $\lambda \neq 0$ and $h_{\geq 4}$ of order at least $4$. Let $v$ be the monomial valuation with $v(x) = 3$ and $v(y) = 4$; its log discrepancy is $3 + 4 = 7$, as in Example 4.6.13. A monomial $x^i y^j$ with $i + j \geq 4$ has $v = 3i + 4j \geq 12$, and $v(y^3) = 12$, so $v(h) \geq 12$. Thus $\operatorname{lct}_p \leq \frac{7}{12}$.

Conclusion. A point of a reduced curve is smooth, a double point, or a point of multiplicity $3$ or at least $4$. By the classification of simple plane curve singularities, due to Arnold, a double point of a reduced curve is analytically of type $A_k$ for some $k \geq 1$; a triple point whose tangent cone consists of three distinct lines is of type $D_4$; a triple point whose tangent cone is a double line and a simple line is of type $D_k$ for some $k \geq 5$. By Parts 1 to 4 the thresholds are $\frac12 + \frac1{k+1}$ for $A_k$, which is at least $\frac{11}{18}$ for $k \leq 8$ and at most $\frac35$ for $k \geq 9$; $\frac23$ for $D_4$ and $\frac58$ for $D_5$; at most $\frac35$ for $D_k$ with $k \geq 6$, since $\frac{k}{2(k-1)}$ decreases in $k$ and equals $\frac35$ at $k = 6$; and at most $\frac{7}{12} < \frac35$ in the remaining cases. Since $\frac35 < c < \frac35 + \frac1{90} = \frac{11}{18}$, the threshold is at least $c$ exactly in the allowed cases. $\square$

The statements of Examples 13.6.12 and 13.6.13 are proved where they are made.

### Exercises

1. (A) Check that $\frac12 + \frac19 - \frac35 = \frac1{90}$, and explain why the description of the pairs on $\mathbb{P}^2$ in Proposition 13.6.10 is the same for all $\varepsilon \in (0, \frac1{90})$.
2. (A) Show that the union of five general lines and the union of a smooth conic and three general lines give stable pairs $(\mathbb{P}^2, cC)$.
3. (B) Compute the thresholds of $E_6$, $E_7$ and $E_8$, with local equations $x^3 + y^4$, $x^3 + x y^3$ and $x^3 + y^5$, and check that they are $\frac{7}{12}$, $\frac59$ and $\frac{8}{15}$.
4. (B) In Example 13.6.12 replace $x^5$ by a general quintic $G$ with $G(1, 0, 0) = g \neq 0$. Show that the same base change and substitution give the limit $\{x f_4 + g x^5 = 0\}$, so the limit does not depend on $G$ up to isomorphism.
5. (B) In Example 13.6.13 show that the class group of $\mathbb{P}(1, 1, 4)$ is $\mathbb{Z}$, generated by $\mathcal{O}(1)$, that $\mathcal{O}(m)$ is Cartier exactly when $4 \mid m$, and that $2D_0$ is Cartier while $D_0$ is not.
6. (C) In Example 13.6.13 let the line $l$ be tangent to the conic. Show that $g_2$ is then a square, that the preimage of $D_0$ in $\mathbb{A}^2$ has an $A_9$ singularity at the origin for general $f$, and deduce from Theorem 4.2.29 and Proposition 13.6.10 that $(\mathbb{P}(1, 1, 4), cD_0)$ is not lc. So this family needs a further modification.

### Lean

None of the statements of this section is in Lean. The thresholds of Proposition 13.6.10 are finite computations with Newton polygons that could be checked by machine.

### Notes and history

Hacking constructed compact moduli spaces of plane curves of degree $d$ as moduli of stable pairs $(X, (\frac3d + \varepsilon) D)$, in which $X$ is a degeneration of the plane, and described the surfaces that occur (Hac04). Hacking and Prokhorov classified the degenerations of $\mathbb{P}^2$ with quotient singularities through the Markov equation (HP10). The surface $\mathbb{P}(1, 1, 4)$ is the first of these after $\mathbb{P}^2$, and the T-singularities go back to Kollár and Shepherd-Barron (KSB88). The computation of thresholds through Newton polygons is in Volume 4, Chapter 6.
