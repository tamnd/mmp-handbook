---
title: Openness and boundedness
nodes: []
sources: [BLX22, Xu20, BL22, Jia20, BC11, BJ20, Liu18, Xu25]
reads_with: []
requires: [14.2, 14.3, 14.4, 12.2, P3.13, P7.7, 4.6]
level: research
kind: theorem
status: drafted
drafted_by: writer@claude-opus-5-5
reviewed_by: []
---
## Openness and boundedness

### Statement

A moduli space of K-semistable Fano varieties needs two finiteness properties. K-semistability must be an open condition in families, so that K-semistable pairs form an open substack of the stack of all log Fano pairs. And the K-semistable pairs with fixed invariants must form a bounded family, so that this open substack is of finite type. This section states both theorems: openness, due to Blum, Liu and Xu and to Xu, and boundedness, due to Jiang. Boundedness rests on an inequality between the alpha-invariant and the stability threshold that is proved here. Families of pairs on the projective line and a weighted projective plane show the two theorems at work. Notation is that of Chapter 4.

**Definition 14.5.1 (families of log Fano pairs).** Let $B$ be a normal variety. A *$\mathbb{Q}$-Gorenstein family of log Fano pairs* over $B$ is a flat projective morphism $f \colon X \to B$ with normal connected fibres, together with an effective $\mathbb{Q}$-divisor $\Delta$ on $X$ whose support contains no fibre, such that $K_{X/B} + \Delta$ is $\mathbb{Q}$-Cartier and every fibre $(X_b, \Delta_b)$ is a log Fano pair. The fibre over a point $b$ that is not closed is the pair over its residue field, and $\delta(X_{\bar b}, \Delta_{\bar b})$ is computed after base change to an algebraic closure.

**Theorem 14.5.2 (openness; Blum, Liu and Xu; Xu; cited).** Let $f \colon (X, \Delta) \to B$ be a $\mathbb{Q}$-Gorenstein family of log Fano pairs.

1. The function $b \mapsto \min\{1, \delta(X_{\bar b}, \Delta_{\bar b})\}$ on $B$ is constructible and lower semicontinuous.
2. The set of $b \in B$ with $(X_{\bar b}, \Delta_{\bar b})$ K-semistable is open.
3. The set of $b \in B$ with $(X_{\bar b}, \Delta_{\bar b})$ K-stable is open.

Parts (1) and (2) are BLX22 with Xu20, and part (3) is BL22 for uniform K-stability with Corollary 14.4.12.

Lean: not yet in Lean.

**Definition 14.5.3 (the alpha-invariant and the pseudo-effective threshold).** For a log Fano pair $(X, \Delta)$ and a prime divisor $E$ over $X$, put $T(E) = \sup \{ \operatorname{ord}_E(D) \}$, over all effective $\mathbb{Q}$-divisors $D \sim_{\mathbb{Q}} -(K_X + \Delta)$. This is the number $T(\operatorname{ord}_E)$ of Definition 14.4.16. The *alpha-invariant* of Tian, as in Chapter 2, is
$$\alpha(X, \Delta) = \inf_D \operatorname{lct}(X, \Delta; D),$$
over the same divisors $D$, with the threshold of Definition 4.6.1.

**Lemma 14.5.4 (alpha and delta).** Let $(X, \Delta)$ be a log Fano pair of dimension $n$.

1. $\alpha(X, \Delta) = \inf_E A_{X, \Delta}(E) / T(E)$, over all prime divisors $E$ over $X$.
2. $S(E) \ge T(E)/(n + 1)$ for every prime divisor $E$ over $X$.
3. $\alpha(X, \Delta) \ge \delta(X, \Delta)/(n + 1)$. In particular, if $(X, \Delta)$ is K-semistable, then $\alpha(X, \Delta) \ge 1/(n + 1)$.

Lean: not yet in Lean.

**Theorem 14.5.5 (boundedness; Jiang; cited).** Fix $n \in \mathbb{Z}_{> 0}$ and $v, a \in \mathbb{R}_{> 0}$. The Fano varieties $X$ of dimension $n$ with klt singularities, $\operatorname{vol}(-K_X) \ge v$ and $\alpha(X) \ge a$ form a bounded family. This is Jia20, and its proof uses the boundedness of complements of Theorem 12.3.18 and the boundedness theorems of Birkar for Fano varieties. For pairs: if also $I \subset \mathbb{Q} \cap [0, 1)$ is a finite set, the log Fano pairs $(X, \Delta)$ of dimension $n$ with coefficients of $\Delta$ in $I$, $\operatorname{vol}(-(K_X + \Delta)) \ge v$ and $\alpha(X, \Delta) \ge a$ form a log bounded family (Xu25).

Lean: not yet in Lean.

**Corollary 14.5.6 (K-semistable log Fano pairs are bounded).** Fix $n$, $v > 0$ and a finite set $I \subset \mathbb{Q} \cap [0, 1)$. The K-semistable log Fano pairs of dimension $n$ with coefficients in $I$ and $\operatorname{vol}(-(K_X + \Delta)) = v$ form a log bounded family in the sense of Definition 12.2.19.

Lean: not yet in Lean.

**Proposition 14.5.7 (thresholds of pairs on the projective line).** Let $\Delta = \sum_i c_i p_i$ on $\mathbb{P}^1$ as in Proposition 14.4.29, with $c = \sum_i c_i$ and $c_{\max} = \max_i c_i$ ($c_{\max} = 0$ if $\Delta = 0$). Then
$$\delta(\mathbb{P}^1, \Delta) = \frac{2(1 - c_{\max})}{2 - c}, \qquad \alpha(\mathbb{P}^1, \Delta) = \frac{1 - c_{\max}}{2 - c},$$
so $\alpha = \delta/2$, with equality in Lemma 14.5.4 (3).

Lean: not yet in Lean.

### Proof in words

Openness is the statement that K-semistability cannot appear in a special fibre without appearing nearby. The valuative criterion turns this into a statement about the threshold $\delta$, and the proof of Blum, Liu and Xu has two parts. First, the threshold is the infimum of $A/S$ over lc places of complements, and the boundedness of complements of Theorem 12.3.18 makes these complements, and so the valuations that compute $\delta$ when $\delta < 1$, appear in bounded families. Second, the invariants $A$ and $S$ are constant or semicontinuous in such bounded families of valuations, by the invariance of plurigenera for the Rees algebras. Together these give that the set of $b$ with $\delta(X_{\bar b}, \Delta_{\bar b}) < 1$ is constructible and closed under specialization, so it is closed. Xu20 gives a second proof, through the result that minimizers of the normalized volume and of $A/S$ are quasi-monomial.

Boundedness is the global counterpart. Birkar's theorem bounds Fano varieties with $\epsilon$-lc singularities, and K-semistable Fano varieties need not be $\epsilon$-lc for a fixed $\epsilon$ in any obvious way. Jiang replaces the $\epsilon$-lc condition by a lower bound on the alpha-invariant, and Lemma 14.5.4 provides that bound for K-semistable pairs. The lemma is the concavity of the $n$-th root of the volume: the function $t \mapsto \operatorname{vol}(-(K_X + \Delta) - tE)^{1/n}$ is at least the linear function from $V^{1/n}$ at $t = 0$ to $0$ at $t = T(E)$, and its integral is at least $T(E)/(n + 1)$ times $V$.

On the projective line all the invariants are explicit. A family of pairs whose points collide shows that the K-semistable locus is open and need not be closed, and that $\delta$ jumps down at the special fibre, which is the lower semicontinuity of Theorem 14.5.2.

### Examples

**Example 14.5.8 (the alpha-invariant of projective space).** Let $X = \mathbb{P}^n$ and $H$ a hyperplane. Then $\operatorname{vol}(-K_X - tH) = (n + 1 - t)^n$ on $[0, n + 1]$, so $T(H) = n + 1$, and $A(H) = 1$. By Lemma 14.5.4 (1), $\alpha(\mathbb{P}^n) \le A(H)/T(H) = 1/(n + 1)$; equivalently, $D = (n + 1) H$ has $\operatorname{lct}(\mathbb{P}^n; D) = 1/(n + 1)$. The pair $\mathbb{P}^n$ is K-semistable, with $\delta(\mathbb{P}^n) = 1$ by Chapter 2, so Lemma 14.5.4 (3) gives $\alpha(\mathbb{P}^n) \ge 1/(n + 1)$. So $\alpha(\mathbb{P}^n) = 1/(n + 1)$, and the bound of Lemma 14.5.4 (3) is sharp in every dimension.

**Example 14.5.9 (three colliding points).** Let $B = \mathbb{A}^1$ with coordinate $t$, $X = \mathbb{P}^1 \times B$, and $\Delta = \frac13 (D_0 + D_1 + D_t)$, where $D_0$, $D_1$ and $D_t$ are the sections $z = 0$, $z = 1$ and $z = t$. The coefficients of $\Delta_b$ are at most $\frac23 < 1$ and $\deg \Delta_b = 1 < 2$, so $(X, \Delta) \to B$ is a $\mathbb{Q}$-Gorenstein family of log Fano pairs. By Proposition 14.5.7, $\delta(X_b, \Delta_b) = \frac43$ for $b \ne 0, 1$ and $\delta(X_b, \Delta_b) = \frac23$ for $b \in \{0, 1\}$, where two points collide to a point of weight $\frac23$. So the K-semistable locus, which is also the K-stable locus, is $B \setminus \{0, 1\}$: open, as Theorem 14.5.2 says, and not closed. The limit of the K-stable pairs as $t \to 0$ inside this family is K-unstable, and Section 3 finds the K-polystable limit after a change of the family.

**Example 14.5.10 (weighted projective planes).** Let $X = \mathbb{P}(1, 1, n)$ with $n \ge 2$. It has one singular point $x$, of type $\frac1n(1, 1)$, and $-K_X = \mathcal{O}_X(n + 2)$ with $\mathcal{O}_X(1)^2 = \frac1n$, so $\operatorname{vol}(-K_X) = (n + 2)^2/n$. The normalized volume of $\frac1n(1, 1)$ is $\frac4n$, by the chapter on the normalized volume, and the local-global inequality of that chapter (Liu18) says that a K-semistable Fano surface has $\operatorname{vol}(-K_X) \le \frac94 \widehat{\operatorname{vol}}(x, X)$ for every point $x$. Here $\frac94 \cdot \frac4n = \frac9n < \frac{(n + 2)^2}{n}$, so $X$ is K-unstable. For $n = 1$, $X = \mathbb{P}^2$, the two sides are equal. The quadric cone $\mathbb{P}(1, 1, 2)$ is the central fibre of the family of quadric surfaces $x_0 x_1 - x_2^2 = s x_3^2$ in $\mathbb{P}^3$, whose general fibre is $\mathbb{P}^1 \times \mathbb{P}^1$, which is K-polystable. So K-semistability is not closed in families of Fano surfaces either.

### Proof

*Proof of Theorem 14.5.2 (outline).* The argument is that of the proof in words; the details are BLX22 and Xu25. $\square$

*Proof of Lemma 14.5.4.* (1) By Definition 4.6.1 and the description of the threshold on a log resolution in Theorem 4.6.3, $\operatorname{lct}(X, \Delta; D) = \inf_E A_{X, \Delta}(E) / \operatorname{ord}_E(D)$, over the prime divisors $E$ over $X$ with $\operatorname{ord}_E(D) > 0$. Then
$$\alpha(X, \Delta) = \inf_D \inf_E \frac{A(E)}{\operatorname{ord}_E(D)} = \inf_E \frac{A(E)}{\sup_D \operatorname{ord}_E(D)} = \inf_E \frac{A(E)}{T(E)}.$$

(2) Put $L = -(K_X + \Delta)$, $V = \operatorname{vol}(L)$, $T = T(E)$ and $f(t) = \operatorname{vol}(L - tE)^{1/n}$ for $0 \le t \le T$. The volume is continuous (Theorem P7.7.6), and $f$ is concave on $[0, T)$ (BC11). So $f(t) \ge (1 - t/T) f(0) = (1 - t/T) V^{1/n}$, and
$$S(E) = \frac1V \int_0^T \operatorname{vol}(L - tE) \, dt \ge \int_0^T \Big( 1 - \frac tT \Big)^n dt = \frac{T}{n + 1}.$$

(3) By (2), $A(E)/T(E) \ge A(E)/((n + 1) S(E)) \ge \delta(X, \Delta)/(n + 1)$ for every $E$, and (1) gives $\alpha(X, \Delta) \ge \delta(X, \Delta)/(n + 1)$. A K-semistable pair has $\delta \ge 1$ by the valuative criterion of Chapter 2. $\square$

*Proof of Corollary 14.5.6.* By Lemma 14.5.4 (3), every such pair has $\alpha(X, \Delta) \ge 1/(n + 1)$. Theorem 14.5.5 with $a = 1/(n + 1)$ gives the result. $\square$

*Proof of Proposition 14.5.7.* The prime divisors over $\mathbb{P}^1$ are the closed points. Put $d = 2 - c$. By the proof of Proposition 14.4.21, $A(\operatorname{ord}_p) = 1 - c_p$, $\operatorname{vol}(-(K + \Delta) - t \operatorname{ord}_p) = d - t$ on $[0, d]$, $T(\operatorname{ord}_p) = d$ and $S(\operatorname{ord}_p) = d/2$. So $\delta = \inf_p 2(1 - c_p)/d$ and, by Lemma 14.5.4 (1), $\alpha = \inf_p (1 - c_p)/d$. Both infima are attained at a point of largest coefficient, or at any point if $\Delta = 0$. $\square$

### Exercises

1. (A) Use Proposition 14.5.7 to compute $\delta$ and $\alpha$ of $(\mathbb{P}^1, \frac12 \cdot 0 + \frac14 \cdot 1 + \frac14 \cdot \infty)$ and of the teardrop $(\mathbb{P}^1, a \cdot 0)$.
2. (A) Let $X = \mathbb{P}^1 \times \mathbb{P}^1$ and $F$ a fibre of a projection. Compute $T(F)$ and $S(F)$, and check Lemma 14.5.4 (2). Show that $\alpha(X) \le \frac12$.
3. (B) Let $B = \mathbb{A}^1$ and $\Delta = \frac12 D_0 + \frac14 D_1 + \frac14 D_t$ on $\mathbb{P}^1 \times B$, with sections as in Example 14.5.9. Find the K-semistable and the K-stable loci, and the function $b \mapsto \delta(X_b, \Delta_b)$. Check that it is lower semicontinuous.
4. (B) Prove the upper bound $S(E) \le \frac{n}{n + 1} T(E)$ for $n = 1$ and for $X = \mathbb{P}^n$, $E = H$, and deduce in these cases that $\delta \ge \frac{n + 1}{n} \alpha$.
5. (B) Let $X = \mathbb{P}(1, 1, n)$ and $E$ the exceptional curve of the minimal resolution, with $E^2 = -n$. Compute $A_X(E)$, $T(E)$ and $S(E)$, and show directly that $\beta(E) < 0$ for $n \ge 2$, without the local-global inequality.
6. (C) Show that the family of Example 14.5.9 extends over $\mathbb{P}^1$ with the K-stable fibre $(\mathbb{P}^1, \frac13(0 + 1 + \infty))$ over $\infty$, and that its fibres over $0$ and $1$ stay K-unstable after every base change $B' \to \mathbb{P}^1$. Explain how Section 3 repairs this with a change of the family that is not a base change.

### Lean

The statements of this section are not in Lean, and the map of the project has no node for openness or boundedness of K-semistable pairs.

### Notes and history

Openness of K-semistability was proved by Blum, Liu and Xu (BLX22) and, independently and with different methods, by Xu (Xu20); Li, Wang and Xu had proved it earlier for smoothable Fano varieties with analytic tools. Openness of uniform K-stability is due to Blum and Liu (BL22), and Corollary 14.4.12 turns it into openness of K-stability. The boundedness theorem is due to Jiang (Jia20), who reduced it to the work of Birkar; the inequality between the alpha-invariant and the threshold is due to Blum and Jonsson (BJ20) in this form, after Fujita and Odaka. The concavity of the $n$-th root of the volume along a filtration is due to Boucksom and Chen (BC11), through Okounkov bodies. Xu25 treats the material of this section.
