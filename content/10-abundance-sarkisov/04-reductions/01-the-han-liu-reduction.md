---
title: The Han-Liu reduction
nodes: [MM0NXABJ9S, MMXCD16PTN]
sources: [HL25, Sho04, Fuj04, KM98]
reads_with: [HL25:1, HL25:3]
requires: [3.3, 4.6, 8.4]
level: advanced
kind: theorem
status: drafted
drafted_by: writer@claude-opus-5-5
reviewed_by: []
---
## The Han-Liu reduction

### Statement

Throughout, $A(E, X, \Delta) = 1 + a(E, X, \Delta)$ is the log discrepancy of a prime divisor $E$ over $X$, as in Definition 4.6.16, and $a(E, X, \Delta)$ is the discrepancy used in Volume 8. A prime divisor $E$ over $X$ is *exceptional* if its centre $c_X(E)$ has codimension at least $2$.

**Definition 10.4.1 (the global mld and enc pairs, Han and Liu).** Let $(X, \Delta)$ be a pair with $X$ normal and $K_X + \Delta$ $\mathbb{R}$-Cartier.

1. The *global minimal log discrepancy* of $(X, \Delta)$ is
$$\operatorname{mld}(X, \Delta) = \inf \{ A(E, X, \Delta) : E \text{ an exceptional prime divisor over } X \},$$
with the convention $\operatorname{mld}(X, \Delta) = -\infty$ if some exceptional $E$ has $A(E, X, \Delta) < 0$.
2. The pair $(X, \Delta)$ is *exceptionally non-canonical*, or *enc*, if $\operatorname{mld}(X, \Delta) < 1$ and the set
$$\{ E : E \text{ an exceptional prime divisor over } X \text{ with } A(E, X, \Delta) \le 1 \}$$
has exactly one element.

So an enc pair is a pair that fails to be canonical, and fails in exactly one way: one exceptional divisor has log discrepancy below $1$, and every other exceptional divisor has log discrepancy above $1$. A curve has no exceptional divisors, so no curve is enc.

**Theorem 10.4.2 (the Han-Liu reduction).** Fix an integer $d \ge 1$, and assume the following two statements.

1. *ACC for enc mlds in dimension $d$.* For every finite set $\Gamma \subseteq [0, 1]$, the set of the numbers $\operatorname{mld}(X, \Delta)$, where $(X, \Delta)$ is an enc pair of dimension $d$ with the coefficients of $\Delta$ in $\Gamma$, satisfies the ascending chain condition.
2. *Terminal termination in dimension $d$.* For every projective $\mathbb{Q}$-factorial terminal pair $(X, \Delta)$ of dimension $d$, every sequence of $(K_X + \Delta)$-flips starting at $(X, \Delta)$ is finite.

Then for every $m \le d$ and every projective lc pair $(X, \Delta)$ of dimension $m$, every sequence of $(K_X + \Delta)$-flips starting at $(X, \Delta)$ is finite.

Node: MM0NXABJ9S · Lean: `MinimalModel.HanLiuReduction`

The first hypothesis is Conjecture 1.9(2') of Han and Liu. It is open for $d \ge 4$; in dimension $4$ it is the conjecture of Volume 17 on the mlds of enc 4-fold germs.

Node: MMXCD16PTN · Lean: `MinimalModel.HanLiuEncACC`

**Corollary 10.4.3 (lc 4-fold flips from enc mlds).** Assume that for every finite set $\Gamma \subseteq [0, 1]$ the global mlds of the enc pairs of dimension $4$ with coefficients in $\Gamma$ satisfy the ascending chain condition. Then every sequence of flips of a projective lc pair of dimension at most $4$ is finite.

Lean: not yet in Lean.

**Lemma 10.4.4 (flips shrink the set of small divisors).** Let $(X, \Delta)$ be a pair and $X \dashrightarrow X^+$ a $(K_X + \Delta)$-flip, with $\Delta^+$ the strict transform of $\Delta$. Put
$$\mathcal{S}(X, \Delta) = \{ E \text{ exceptional over } X : A(E, X, \Delta) \le 1 \}.$$
Then a prime divisor over $X$ is exceptional over $X$ if and only if it is exceptional over $X^+$, $\mathcal{S}(X^+, \Delta^+) \subseteq \mathcal{S}(X, \Delta)$, and $\operatorname{mld}(X^+, \Delta^+) \ge \operatorname{mld}(X, \Delta)$.

Lean: not yet in Lean.

### Proof in words

The reduction of Han and Liu is a refinement of Shokurov's reduction, proved earlier in this volume. Shokurov's argument follows the mld of the pair at the centres of the flips, and it needs the ascending chain condition for all mlds together with lower semicontinuity, the second to control how the mld varies from point to point. Han and Liu replace the local mld by the global mld of a pair, and the general pair by an enc pair, for which the global mld is attained by a single divisor.

The following is a guide to the source, not a proof. Special termination and dlt modifications reduce termination of lc flips in dimension $m \le d$ to termination of flips of $\mathbb{Q}$-factorial klt pairs, by induction on the dimension. For a klt pair the set $\mathcal{S}(X, \Delta)$ of exceptional divisors of log discrepancy at most $1$ is finite (KM98, Proposition 2.36), and by Lemma 10.4.4 it can only shrink along a sequence of flips, so after finitely many flips it is constant. If it is empty, the pairs are canonical, and an extraction argument reduces to the terminal pairs of hypothesis 2. If it is not empty, Han and Liu extract divisors of $\mathcal{S}$ so as to reach pairs that are enc, with coefficients in a finite set determined by the first pair, whose global mld is the log discrepancy of a single divisor of $\mathcal{S}$. Along the flips these log discrepancies do not decrease, and they increase strictly when the centre of the divisor lies over the flipping locus (Lemma 8.4.2, part 3). Hypothesis 1 forbids infinitely many strict increases, so the flips eventually avoid the centres of the divisors of $\mathcal{S}$, and the remaining flips are flips of a terminal model, which terminate by hypothesis 2. The proof is cited.

For $d = 4$ hypothesis 2 is known, and Corollary 10.4.3 is the resulting conditional termination of lc 4-fold flips. Lemma 10.4.4 is the elementary input, and it is proved in full.

### Examples

**Example 10.4.5 (smooth varieties are not enc).** Let $X$ be a smooth variety of dimension $n \ge 2$. By Theorem 4.6.18, every closed irreducible $W \subset X$ of codimension $c \ge 2$ has $\operatorname{mld}(W; X, 0) = c$, attained by the blow-up of $W$. So $\operatorname{mld}(X, 0) = 2$, attained by the blow-up of any subvariety of codimension $2$, and $(X, 0)$ is not enc. The same computation shows that the global mld of a variety with a smooth point is at most $2$, as Han and Liu remark: the blow-up of a smooth subvariety of codimension $2$ through a smooth point has log discrepancy $2$.

**Proposition 10.4.6 (the quotients $\mathbb{P}(1, \ldots, 1, r)$).** Let $n \ge 2$ and $r \ge 2$, and let $X = \mathbb{P}(1, \ldots, 1, r)$ be the weighted projective space of dimension $n$ with $n$ weights equal to $1$. Then
$$\operatorname{mld}(X, 0) = \min \Bigl\{ \frac{n}{r}, \ 2 \Bigr\},$$
and $(X, 0)$ is enc if and only if $r > n$. In that case the unique exceptional divisor with log discrepancy at most $1$ is the exceptional divisor $E \cong \mathbb{P}^{n-1}$ of the weighted blow-up of the vertex, with $A(E, X, 0) = \frac{n}{r}$.

Lean: not yet in Lean.

**Example 10.4.7 (two enc pairs and a pair that is not enc).** By Proposition 10.4.6, $\mathbb{P}(1, 1, 3)$ is an enc surface with $\operatorname{mld} = \frac{2}{3}$, and $\mathbb{P}(1, 1, 1, 4)$ is an enc 3-fold with $\operatorname{mld} = \frac{3}{4}$. The values $\frac{n}{r}$ for $r > n$ decrease with $r$, so they form a sequence with no increasing subsequence, as hypothesis 1 of Theorem 10.4.2 asks.

Now let $X = \mathbb{P}(1, 2, 5)$ with coordinates $x_0, x_1, x_2$ of weights $1, 2, 5$. The chart $x_0 = 1$ is $\mathbb{A}^2$. The chart $x_1 = 1$ is $\mathbb{A}^2 / \mu_2$ with weights $(1, 5) \equiv (1, 1) \pmod 2$, so $[0 : 1 : 0]$ is a point $\frac12(1, 1)$. The chart $x_2 = 1$ is $\mathbb{A}^2 / \mu_5$ with weights $(1, 2)$, so $[0 : 0 : 1]$ is a point $\frac15(1, 2)$. By Example 4.6.21 the point $\frac15(1, 2)$ carries two toric divisors with log discrepancies $\frac35$ and $\frac45$, and the point $\frac12(1, 1)$ carries the toric divisor of $v_1 = (\frac12, \frac12)$, with log discrepancy $1$. So $\operatorname{mld}(X, 0) = \frac35 < 1$, but at least three exceptional divisors have log discrepancy at most $1$, and $X$ is not enc.

### Proof

*Proof of Theorem 10.4.2.* This is Theorem 1.1 of Han and Liu (HL25), stated there for lc pairs and their flips; the statement above is its case of projective pairs. It is cited. $\square$

*Proof of Corollary 10.4.3.* Hypothesis 2 of Theorem 10.4.2 holds for $d = 4$: every sequence of flips of a $\mathbb{Q}$-factorial terminal 4-fold pair is finite. For a terminal 4-fold without boundary this is Theorem 8.4.22, and for pairs it is recorded by Han and Liu with references, going back to Kawamata, Matsuda and Matsuki and to Fujino (Fuj04); the corollary is their Theorem 1.2. With the hypothesis of the corollary, Theorem 10.4.2 for $d = 4$ gives the conclusion. $\square$

*Proof of Lemma 10.4.4.* The flip $X \dashrightarrow X^+$ is an isomorphism in codimension one, so the prime divisors on $X$ and on $X^+$ are the same, identified by strict transform. A prime divisor $E$ over $X$ is not exceptional over $X$ exactly when it is the valuation of a prime divisor on $X$, and so exactly when it is not exceptional over $X^+$. By Lemma 8.4.2, part 2, $a(E, X, \Delta) \le a(E, X^+, \Delta^+)$ for every divisor $E$ over $X$, hence $A(E, X, \Delta) \le A(E, X^+, \Delta^+)$. If $E \in \mathcal{S}(X^+, \Delta^+)$, then $E$ is exceptional over $X$ and $A(E, X, \Delta) \le A(E, X^+, \Delta^+) \le 1$, so $E \in \mathcal{S}(X, \Delta)$. Taking the infimum of $A(E, X, \Delta) \le A(E, X^+, \Delta^+)$ over the common set of exceptional divisors gives $\operatorname{mld}(X, \Delta) \le \operatorname{mld}(X^+, \Delta^+)$, with the convention for $-\infty$ respected because a negative log discrepancy on $X^+$ is negative on $X$. $\square$

*Proof of Proposition 10.4.6.* The point $v = [0 : \cdots : 0 : 1]$ has the chart $x_{n+1} = 1$, the quotient $\mathbb{A}^n / \mu_r$ with all weights $1$, which is the cyclic quotient $\frac1r(1, \ldots, 1)$. A point with $x_i \ne 0$ for some $i \le n$ lies in the chart $x_i = 1$, which is $\mathbb{A}^n$ since the weight of $x_i$ is $1$. So $X$ is smooth away from $v$.

By Lemma 4.4.3, the germ at $v$ is the affine toric variety of the positive orthant $\sigma \subseteq \mathbb{R}^n$ in the lattice $N = \mathbb{Z}^n + \mathbb{Z} w$, $w = \frac1r(1, \ldots, 1)$. Let $f \colon Y \to X$ be the toric morphism given near $v$ by the star subdivision of $\sigma$ at $w$, an isomorphism away from $v$. Its maximal cones are $\sigma_i = \operatorname{Cone}(w, e_1, \ldots, \widehat{e_i}, \ldots, e_n)$. The vectors $w, e_1, \ldots, \widehat{e_i}, \ldots, e_n$ form a basis of $N$: the index of $\mathbb{Z}^n$ in $N$ is $r$, and the determinant of these vectors in the standard basis is $\pm \frac1r$. So $Y$ is smooth, and the exceptional locus of $f$ is the toric divisor $E$ of $w$, whose star is the fan of $\mathbb{P}^{n-1}$, so $E \cong \mathbb{P}^{n-1}$. By Theorem 4.6.20 with $\Delta = 0$, so that $m_\sigma = (1, \ldots, 1)$, the log discrepancy of $E$ is $\langle m_\sigma, w \rangle = \frac{n}{r}$. Hence
$$K_Y + \Bigl(1 - \frac{n}{r}\Bigr) E = f^* K_X.$$

Let $F$ be an exceptional prime divisor over $X$ other than $E$. The only prime divisor of $Y$ exceptional over $X$ is $E$, so $F$ is exceptional over $Y$, and its centre $W = c_Y(F)$ has codimension $c \ge 2$. Since the pair $(Y, (1 - \frac{n}{r}) E)$ is crepant to $(X, 0)$,
$$A(F, X, 0) = A\Bigl(F, Y, \Bigl(1 - \frac{n}{r}\Bigr) E\Bigr) \ge \operatorname{mld}\Bigl(W; Y, \Bigl(1 - \frac{n}{r}\Bigr) E\Bigr).$$
The divisor $E$ is smooth, so it has snc support, and its coefficient $b = 1 - \frac{n}{r}$ is at most $1$. By Theorem 4.6.18 the right side is $c - b$ if $W \subseteq E$ and $c$ otherwise. If $b \ge 0$, that is $r \ge n$, both are at least $2 - b = 1 + \frac{n}{r} > 1$. If $b < 0$, both are at least $c \ge 2$. In either case $A(F, X, 0) > 1$, and $A(F, X, 0) \ge \min \{ 1 + \frac{n}{r}, 2 \}$. Equality $A(F, X, 0) = 2$ is attained by the blow-up of a smooth subvariety of codimension $2$ in the smooth locus of $X$, by Theorem 4.6.18 applied on $X \setminus \{v\}$.

So the log discrepancies of exceptional divisors over $X$ are $\frac{n}{r}$, attained only by $E$, and numbers greater than $1$ whose infimum is at least $\min \{ 1 + \frac{n}{r}, 2 \}$ and at most $2$. Hence $\operatorname{mld}(X, 0) = \min \{ \frac{n}{r}, 2 \}$. If $r > n$, then $\operatorname{mld}(X, 0) = \frac{n}{r} < 1$ and $E$ is the only exceptional divisor with log discrepancy at most $1$, so $(X, 0)$ is enc. If $r \le n$, then $\operatorname{mld}(X, 0) = \min \{ \frac{n}{r}, 2 \} \ge 1$ and $(X, 0)$ is not enc. $\square$

### Exercises

1. (A) Show that a pair $(X, \Delta)$ with $\operatorname{mld}(X, \Delta) = -\infty$ is not enc, by exhibiting infinitely many exceptional divisors with negative log discrepancy over the centre of one of them. Hint: blow up the centre repeatedly, and use the formula for the log discrepancy of a blow-up of a smooth centre inside a divisor of negative log discrepancy.
2. (A) Compute $\operatorname{mld}(\mathbb{P}(1, 1, 2), 0)$ and show that $\mathbb{P}(1, 1, 2)$ is canonical and not enc.
3. (B) Let $X$ be a klt projective surface whose singular locus is one point $x$, and let $f \colon Y \to X$ be the minimal resolution of $x$. Show that every exceptional curve of $f$ has log discrepancy in $(0, 1]$, and that $X$ is enc if and only if $f$ has exactly one exceptional curve and it is not a $(-2)$-curve. Deduce that the cyclic quotients $\frac1r(1, a)$ that give enc surfaces in this way are exactly the points $\frac1r(1, 1)$ with $r \ge 3$, and check this against Example 4.6.21 for $\frac17(1, 2)$ and $\frac17(1, 3)$.
4. (B) Let $(X, \Delta) = (\mathbb{P}^2, cL)$ with $L$ a line and $0 \le c < 1$. Compute $\operatorname{mld}(X, \Delta)$ and show that $(X, \Delta)$ is never enc. Then let $L$ be the image of $\{ x_0 = 0 \}$ in $\mathbb{P}(1, 1, 5)$, a curve through the vertex. Show with Theorem 4.6.20 and Theorem 4.6.18 that $(\mathbb{P}(1, 1, 5), cL)$ is enc exactly for $0 \le c < \frac13$, with $\operatorname{mld} = \frac{2 - c}{5}$.
5. (B) Let $X \dashrightarrow X^+$ be a $(K_X + \Delta)$-flip over $Z$ and $E \in \mathcal{S}(X, \Delta)$ a divisor whose centre on $Z$ lies in the image of the flipping locus. Show with Lemma 8.4.2, part 3, that $A(E, X, \Delta) < A(E, X^+, \Delta^+)$. Deduce that if, in an infinite sequence of flips, the log discrepancy of each divisor of $\mathcal{S}$ can increase only finitely many times, then the flipping loci eventually avoid the centres of all the divisors of $\mathcal{S}$.
6. (C) Let $X = \mathbb{P}(1, \ldots, 1, r)$ of dimension $n$ with $r > n$, and $H$ the image of $\{ x_1 = 0 \}$, a divisor through the vertex. Show that the log discrepancy of the divisor $E$ of Proposition 10.4.6 for $(X, cH)$ is $\frac{n - c}{r}$, and that $(X, cH)$ is enc exactly when $0 \le c < \frac{n}{r + 1}$. Show that, for fixed $n$ and $c$, the global mlds of the enc pairs in this family form a sequence with no strictly increasing subsequence.

### Lean

`MinimalModel.HanLiuReduction` in the project library states Theorem 10.4.2 for projective pairs, as an implication between two statements of the map, `EncMldACC` and the termination of $\mathbb{Q}$-factorial terminal flips, and the termination statement `Termination`. The enc pairs and the global mld are `IsEnc` and `globalMld`, read from Definition 3.8(1) of the source. `MinimalModel.HanLiuEncACC` is the open conjecture of hypothesis 1 for $d = 4$. Corollary 10.4.3, Lemma 10.4.4 and Proposition 10.4.6 are not formalised.

### Notes and history

Shokurov proposed the ascending chain condition and lower semicontinuity of mlds and showed that together they give termination (Sho04). Han and Liu (HL25) observed that only the enc pairs matter, and that for them the global mld can replace the local one, which removes lower semicontinuity from the hypotheses. Their Theorem 1.2 is Corollary 10.4.3, and they also obtain a proof of termination of 3-fold flips with no difficulty function, from the ascending chain condition for the mlds of enc 3-folds, which they prove. The toric case of the 4-dimensional conjecture is a target of the project. Fujino's termination of canonical 4-fold flips is Fuj04; the termination of terminal 4-fold flips is due to Kawamata, Matsuda and Matsuki.
