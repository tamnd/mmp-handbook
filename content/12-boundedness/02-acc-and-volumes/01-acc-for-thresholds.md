---
title: ACC for thresholds and the global ACC
nodes: []
sources: [HMX14, Sho92, Kol97, KM98]
reads_with: [HMX14:1, Kol97:8, KM98:5]
requires: [4.1, 4.2, 4.5, 4.6]
level: advanced
kind: theorem
status: drafted
drafted_by: writer@claude-opus-5-5
reviewed_by: []
---
## ACC for thresholds and the global ACC

### Statement

In this chapter $k$ is an algebraically closed field of characteristic $0$. The chain conditions are those of Definition 4.6.26. A pair $(X, \Delta)$ has its coefficients in a set $I$ if every prime divisor in the support of $\Delta$ has its coefficient in $I$.

**Definition 12.2.1 (the sets of thresholds).** Fix $n \geq 1$, a set $I \subseteq [0, 1]$ and a set $J \subseteq (0, \infty)$. Let $\mathcal{T}_n(I, J)$ be the set of the numbers $\operatorname{lct}(X, \Delta; M)$ of Definition 4.6.1, where $(X, \Delta)$ is an lc pair of dimension $n$ with coefficients in $I$, and $M \neq 0$ is an effective $\mathbb{R}$-Cartier divisor with coefficients in $J$. Let $\mathcal{N}_n(I)$ be the set of the coefficients of $\Delta$, where $(X, \Delta)$ is a projective lc pair of dimension $n$ with coefficients in $I$ and $K_X + \Delta \equiv 0$.

By Theorem 4.6.27, $\mathcal{T}_n(I, J)$ satisfies the ACC when $I$ and $J$ satisfy the DCC. The second set is the subject of the global ACC.

**Theorem 12.2.2 (the global ACC; Hacon, McKernan and Xu; cited).** Fix $n$ and a set $I \subseteq [0, 1]$ that satisfies the DCC. Then $\mathcal{N}_n(I)$ is finite: there is a finite set $I_0 \subseteq I$ such that every projective lc pair $(X, \Delta)$ of dimension $n$ with coefficients in $I$ and $K_X + \Delta \equiv 0$ has its coefficients in $I_0$.

Lean: not yet in Lean.

This is HMX14, Theorem 1.5. Hacon, McKernan and Xu prove it together with Theorem 4.6.27 by induction on $n$: the global ACC in dimension $n - 1$ gives the ACC for thresholds in dimension $n$, and the ACC for thresholds in dimension $n$ gives the global ACC in dimension $n$ (HMX14, Section 5 and Section 8).

**Lemma 12.2.3 (monotone subsequences).** Every sequence of real numbers has a subsequence that is non-decreasing or strictly decreasing. In particular every sequence in a set that satisfies the DCC has a non-decreasing subsequence, and every non-empty set that satisfies the DCC has a smallest element.

Lean: not yet in Lean.

**Proposition 12.2.4 (the ACC for thresholds on curves).** If $I \subseteq [0, 1]$ and $J \subseteq (0, \infty)$ satisfy the DCC, then $\mathcal{T}_1(I, J)$ satisfies the ACC.

Lean: not yet in Lean.

**Proposition 12.2.5 (the global ACC on curves).** If $I \subseteq [0, 1]$ satisfies the DCC, then $\mathcal{N}_1(I)$ is finite.

Lean: not yet in Lean.

The thresholds of curves on smooth surfaces have a gap below $1$. Here $\operatorname{lct}_p(S; D)$ is the local threshold $\operatorname{lct}_p(S, 0; D)$ of Definition 4.6.1. A point $p$ of a reduced curve $D$ on a smooth surface is a *node* if $\operatorname{mult}_p D = 2$ and the tangent cone of $D$ at $p$ is two distinct lines.

**Theorem 12.2.6 (the gap below $1$ for curves on surfaces).** Let $S$ be a smooth surface, $D \neq 0$ an effective divisor on $S$ with integer coefficients, and $p \in \operatorname{Supp} D$ a closed point. Then $\operatorname{lct}_p(S; D) = 1$ if $D$ is reduced near $p$ and $p$ is a smooth point or a node of $D$, and $\operatorname{lct}_p(S; D) \leq \frac56$ otherwise. The value $\frac56$ is reached by the cusp.

Lean: not yet in Lean.

### Proof in words

A pair on a curve is lc exactly when its coefficients are at most $1$, so in dimension $1$ the threshold is a minimum of finitely many numbers $(1 - d)/m$, and the global condition $K + \Delta \equiv 0$ is a single equation $\sum d_i = 2 - 2g$. Both chain conditions then follow from one fact: a sequence in a DCC set has a non-decreasing subsequence. A strictly increasing sequence of thresholds would give a non-increasing one, and infinitely many coefficients would give a strictly increasing sum, which is constant.

For the gap, the threshold is bounded above by $A(E) / \operatorname{ord}_E D$ for every divisor $E$ over the surface, where $A(E)$ is the log discrepancy. A non-reduced component gives $\frac12$, a point of multiplicity at least $3$ gives $\frac23$ with the first blow-up, and a double point with one tangent line needs two or three blow-ups: the second blow-up gives $\frac34$ when the curve stays singular, and otherwise the third blow-up gives $\frac56$, the threshold of the cusp. Smooth points and nodes are resolved by at most one blow-up and give $1$.

### Examples

**Example 12.2.7 (the thresholds of the curves $y^2 = x^{k+1}$).** By Example 4.6.13 the curve $D_k = \{y^2 = x^{k+1}\} \subseteq \mathbb{A}^2$ has $\operatorname{lct}_0(\mathbb{A}^2; D_k) = \min\{1, \frac12 + \frac{1}{k+1}\}$. For $k = 1$ this is the node, with threshold $1$, and for $k \geq 2$ the thresholds are
$$\tfrac56, \ \tfrac34, \ \tfrac{7}{10}, \ \tfrac23, \ \tfrac{9}{14}, \ \dots$$
in the order $k = 2, 3, 4, 5, 6$, a strictly decreasing sequence with limit $\frac12$. So the set of thresholds of curves on surfaces satisfies the ACC, as Theorem 4.6.27 requires, but not the DCC. The largest term below $1$ is $\frac56$, as Theorem 12.2.6 says.

**Example 12.2.8 (the DCC hypothesis is needed).** For an integer $k \geq 3$ let $p_1, p_2, p_3, p_4 \in \mathbb{P}^1$ be distinct points and
$$\Delta_k = \Big(\frac12 + \frac1k\Big) p_1 + \Big(\frac12 - \frac1k\Big) p_2 + \frac12 p_3 + \frac12 p_4.$$
The coefficients lie in $(0, 1)$, so $(\mathbb{P}^1, \Delta_k)$ is klt, and $\deg(K_{\mathbb{P}^1} + \Delta_k) = -2 + 2 = 0$. So the coefficients of numerically trivial pairs with coefficients in $I = \{\frac12\} \cup \{\frac12 \pm \frac1k : k \geq 3\}$ form an infinite set. This set $I$ does not satisfy the DCC, because $\frac12 + \frac1k$ decreases strictly. So Theorem 12.2.2 fails without the DCC.

**Example 12.2.9 (the cusp and its log canonical place).** Let $C = \{y^2 = x^3\} \subseteq S = \mathbb{A}^2$. By Example 4.6.7 the minimal log resolution $f \colon Y \to S$ has $f^* C = C_3 + 2E_1 + 3E_2 + 6E_3$ and $K_Y = f^* K_S + E_1 + 2E_2 + 4E_3$, and $\operatorname{lct}_0(S; C) = \frac56$. Put $t = \frac56$ and $K_Y + \Delta_Y = f^*(K_S + tC)$. Then
$$\Delta_Y = \tfrac56 C_3 + \big(\tfrac53 - 1\big) E_1 + \big(\tfrac52 - 2\big) E_2 + (5 - 4) E_3 = \tfrac56 C_3 + \tfrac23 E_1 + \tfrac12 E_2 + E_3.$$
The curve $E_3 \cong \mathbb{P}^1$ meets each of $C_3$, $E_1$ and $E_2$ transversally in one point, and these three curves are disjoint from each other. So the different of Definition 4.5.5 is the restriction, and
$$(K_Y + \Delta_Y)|_{E_3} = K_{E_3} + \tfrac12 q_1 + \tfrac23 q_2 + \tfrac56 q_3, \qquad \deg = -2 + \tfrac12 + \tfrac23 + \tfrac56 = 0,$$
as it must be, because $(K_Y + \Delta_Y) \cdot E_3 = f^*(K_S + tC) \cdot E_3 = 0$. The threshold $t$ appears in the coefficient $\frac56 = t \cdot 1$ of $q_3$, and the pair $(E_3, \frac12 q_1 + \frac23 q_2 + \frac56 q_3)$ is a numerically trivial pair of dimension $1$. This is the reduction of Hacon, McKernan and Xu: a sequence of thresholds in dimension $n$ produces, on a log canonical place, numerically trivial pairs of dimension $n - 1$ whose coefficients are built from the thresholds, and the global ACC in dimension $n - 1$ makes them finite.

### Proof

*Proof of Lemma 12.2.3.* Let $(a_i)$ be a sequence, and call an index $i$ a *peak* if $a_i > a_j$ for every $j > i$. If there are infinitely many peaks $i_1 < i_2 < \cdots$, then $a_{i_1} > a_{i_2} > \cdots$ is strictly decreasing. Otherwise let $N$ be larger than every peak. Every $i > N$ is not a peak, so there is $j > i$ with $a_j \geq a_i$. Starting from $i_1 = N + 1$ and choosing $i_{l+1} > i_l$ with $a_{i_{l+1}} \geq a_{i_l}$ gives a non-decreasing subsequence. A set that satisfies the DCC contains no strictly decreasing sequence, so the second case occurs. If a non-empty set $T$ with the DCC had no smallest element, then choosing $t_1 \in T$ and $t_{l+1} \in T$ with $t_{l+1} < t_l$ would give a strictly decreasing sequence. $\square$

*Proof of Proposition 12.2.4.* Let $X$ be a normal curve, hence smooth, and write $\Delta = \sum_i d_i p_i$ and $M = \sum_i m_i p_i$ over finitely many points, with $d_i \in I \cup \{0\}$ and $m_i \in J \cup \{0\}$. Every divisor on a smooth curve has snc support, so by Corollary 4.2.13 the pair $(X, \Delta + tM)$ is lc if and only if $d_i + t m_i \leq 1$ for every $i$. Since $M \neq 0$, some $m_i > 0$, and
$$\operatorname{lct}(X, \Delta; M) = \min\Big\{ \frac{1 - d_i}{m_i} : m_i > 0 \Big\}.$$
So $\mathcal{T}_1(I, J)$ is contained in $T = \{ (1 - d)/m : d \in I \cup \{0\}, \ m \in J \}$. The set $I \cup \{0\}$ still satisfies the DCC. Suppose that $T$ contains a strictly increasing sequence $(1 - d_l)/m_l$. By Lemma 12.2.3, applied twice, there is a subsequence along which $d_l$ and $m_l$ are both non-decreasing. Along it $1 - d_l \geq 0$ is non-increasing and $m_l > 0$ is non-decreasing, so $(1 - d_l)/m_l$ is non-increasing, a contradiction. So $T$ satisfies the ACC, and so does its subset $\mathcal{T}_1(I, J)$. $\square$

*Proof of Proposition 12.2.5.* Let $(X, \Delta)$ be a projective lc pair of dimension $1$ with coefficients in $I$ and $K_X + \Delta \equiv 0$, and write $\Delta = \sum_{i=1}^r d_i p_i$ with distinct points and $d_i > 0$. Then $2g(X) - 2 + \sum_i d_i = 0$ with $\sum_i d_i \geq 0$, so $g(X) \leq 1$. If $g(X) = 1$ then $\Delta = 0$ and there are no coefficients. If $g(X) = 0$ then $\sum_i d_i = 2$. If $I \cap (0, 1]$ is empty there is nothing to prove; otherwise it has a smallest element $\delta > 0$ by Lemma 12.2.3, and $r \delta \leq 2$, so $r \leq 2/\delta$.

Suppose that $\mathcal{N}_1(I)$ is infinite. Then there are pairs $(\mathbb{P}^1, \Delta_l)$ as above and coefficients $c_l$ of $\Delta_l$ with $c_l \neq c_{l'}$ for $l \neq l'$. Pass to a subsequence along which the number $r$ of points is constant, and order the points of $\Delta_l$ so that $c_l = d_{l, 1}$. By Lemma 12.2.3, applied $r$ times, pass to a further subsequence along which each sequence $(d_{l, i})_l$ is non-decreasing. The sequence $(d_{l, 1})_l$ takes infinitely many values, so after one more subsequence it is strictly increasing. Then $\sum_i d_{l, i}$ is strictly increasing in $l$, but it equals $2$ for every $l$, a contradiction. $\square$

*Proof of Theorem 12.2.6.* For an lc pair $(S, tD)$ and a prime divisor $E$ over $S$, with $K_Y = f^* K_S + \sum a_i E_i$ on a model $f \colon Y \to S$ where $E$ appears, the coefficient of $E$ in $\Delta_Y$ with $K_Y + \Delta_Y = f^*(K_S + tD)$ is $t \operatorname{ord}_E D - a(E)$, and lc requires it to be at most $1$ (Definition 4.1.11 and Theorem 4.2.14). With the log discrepancy $A(E) = 1 + a(E)$ this reads
$$\operatorname{lct}_p(S; D) \leq \frac{A(E)}{\operatorname{ord}_E D} \quad \text{for every } E \text{ with centre } p. \tag{1}$$
For the exceptional curve $E$ of the blow-up of a smooth point of a surface, $A(E) = 2$. If $g \colon Y' \to Y$ is the blow-up of a point $q$ of a smooth surface $Y$ over $S$ and $K_Y = f^* K_S + \sum a_i E_i$, then $K_{Y'} = (f g)^* K_S + \sum a_i g^* E_i + E'$, so
$$A(E') = 1 + 1 + \sum_{i : q \in E_i} a_i, \qquad \operatorname{ord}_{E'} D = \operatorname{mult}_q (f^* D) \tag{2}$$
when the $E_i$ through $q$ are smooth at $q$; here $\operatorname{mult}_q$ is the multiplicity of the pulled back divisor at $q$.

Write $D = \sum_j r_j D_j$ with integers $r_j \geq 1$ and $m = \operatorname{mult}_p D$.

Case 1: a component $D_j$ through $p$ has $r_j \geq 2$. Part 1 of Proposition 4.6.5 gives $\operatorname{lct}_p \leq 1 / r_j \leq \frac12$.

Case 2: $D$ is reduced near $p$ and $m \geq 3$. Part 2 of Proposition 4.6.5 gives $\operatorname{lct}_p \leq 2/m \leq \frac23$.

Case 3: $D$ is reduced near $p$ and $m = 1$. Then $D$ is smooth at $p$, and near $p$ it is an snc divisor with coefficient $1$, so $\operatorname{lct}_p = 1$ by Corollary 4.2.13.

In the remaining cases $D$ is reduced near $p$ and $m = 2$. Shrink $S$ so that $p$ is the only singular point of $D$. Choose local parameters $x, y$ at $p$, and let $f \in \mathcal{O}_{S, p}$ be a local equation of $D$. Its class in $\mathfrak{m}_p^2 / \mathfrak{m}_p^3$ is a nonzero quadratic form $q(x, y)$, and $k$ is algebraically closed, so $q$ is a product of two linear forms.

Case 4: $q$ has two distinct linear factors, so $p$ is a node. Let $\pi \colon Y \to S$ be the blow-up of $p$, with exceptional curve $E$. Then $\pi^* D = D' + 2E$ and $D' \cdot E = 2$, and $D'$ meets $E$ at the two points given by the two tangent lines. At each of them the local intersection number is at least $1$, so it is $1$, and $D'$ is smooth there and meets $E$ transversally. So $\pi$ is a log resolution of $(S, D)$ near $p$, and Theorem 4.6.3 gives $\operatorname{lct}_p = \min\{1, A(E)/2\} = \min\{1, 2/2\} = 1$.

Case 5: $q = c y^2$ with $c \in k^*$, after a linear change of the parameters. Then $f = c y^2 + h$ with $h \in \mathfrak{m}_p^3$. On the blow-up $\pi \colon Y_1 \to S$, with exceptional curve $E_1$, take the chart with coordinates $x, y_1$ and $y = x y_1$, where $E_1 = \{x = 0\}$. There $\mathfrak{m}_p \mathcal{O}_{Y_1} = (x)$, so $h = x^3 h_1$ and
$$f = x^2 f_1, \qquad f_1 = c y_1^2 + x h_1.$$
In the other chart, with $x = x_1 y$, the same argument gives $f = y^2 (c + y h_2)$, and $c + y h_2$ is a unit along $E_1$. So the strict transform $D'$ meets $E_1$ only at the point $p_1 = \{x = y_1 = 0\}$, and $\pi^* D = D' + 2E_1$.

Case 5a: $h_1(p_1) = 0$. Then $f_1 \in \mathfrak{m}_{p_1}^2$, so $\operatorname{mult}_{p_1} D' \geq 2$. Let $E_2$ be the exceptional curve of the blow-up of $p_1$. By (2), $A(E_2) = 2 + 1 = 3$ and $\operatorname{ord}_{E_2} D = \operatorname{mult}_{p_1} D' + 2 \geq 4$, so (1) gives $\operatorname{lct}_p \leq \frac34$.

Case 5b: $h_1(p_1) \neq 0$. Then the linear part of $f_1$ at $p_1$ is $h_1(p_1) x$, so $D'$ is smooth at $p_1$ with tangent line $\{x = 0\}$, the tangent line of $E_1$. Since $D' \cdot E_1 = 2$ and $p_1$ is the only common point, $D'$ and $E_1$ meet at $p_1$ with local intersection number $2$. Blow up $p_1$, with exceptional curve $E_2$ and $A(E_2) = 3$. The strict transforms $D''$ and $E_1'$ have the same tangent direction at $p_1$, so they meet $E_2$ at the same point $p_2$, and $D'' \cdot E_1' = 2 - 1 = 1$. The pullback of $D$ to this surface is $D'' + 2E_1' + 3E_2$, since $\operatorname{mult}_{p_1}(D' + 2E_1) = 3$. Blow up $p_2$, with exceptional curve $E_3$. The curves through $p_2$ are $D''$, $E_1'$ and $E_2$, all smooth there, and the discrepancies of $E_1'$ and $E_2$ are $1$ and $2$, so (2) gives
$$A(E_3) = 2 + 1 + 2 = 5, \qquad \operatorname{ord}_{E_3} D = 1 + 2 + 3 = 6,$$
and (1) gives $\operatorname{lct}_p \leq \frac56$.

These cases exhaust all possibilities, and in Cases 1, 2 and 5 the curve is not reduced near $p$ or $p$ is neither smooth nor a node. For the cusp $y^2 = x^3$, Example 4.6.7 gives the threshold $\frac56$, so the bound is reached. $\square$

### Exercises

1. (A) Let $D$ be the union of $k \geq 2$ distinct lines through the origin of $\mathbb{A}^2$. Show with one blow-up and Theorem 4.6.3 that $\operatorname{lct}_0(\mathbb{A}^2; D) = \min\{1, \frac2k\}$, and say which case of the proof of Theorem 12.2.6 applies for each $k$.
2. (A) Let $J = \{\frac1l : l \geq 1\}$. Show that the thresholds $\operatorname{lct}(\mathbb{P}^1, 0; \frac1l p)$ form a strictly increasing sequence, so that Proposition 12.2.4 fails when $J$ does not satisfy the DCC.
3. (B) Let $I = \{1 - \frac1m : m \geq 1\} \cup \{1\}$, the standard coefficients. List all lc pairs $(\mathbb{P}^1, \Delta)$ with coefficients in $I$ and $K + \Delta \equiv 0$, up to the positions of the points, and show that $\mathcal{N}_1(I) = \{\frac12, \frac23, \frac34, \frac56, 1\}$.
4. (B) Let $C = \{y^2 = x^3\}$, $L = \{x = 0\}$ and $T = \{y = 0\}$ in $\mathbb{A}^2$. Using the resolution of Example 12.2.9, compute $\operatorname{ord}_{E_i} L$ and $\operatorname{ord}_{E_i} T$ for $i = 1, 2, 3$, and show that $\operatorname{lct}_0(\mathbb{A}^2; C + L) = \frac58$ and $\operatorname{lct}_0(\mathbb{A}^2; C + T) = \frac59$.
5. (B) Show that the four-point pairs $(\mathbb{P}^1, \frac12(p_1 + p_2 + p_3 + p_4))$ are pairwise non-isomorphic for generic choices of the points, so that the global ACC bounds the coefficients of numerically trivial pairs but not the pairs themselves. Show that for every DCC set $I$ with smallest positive element $\delta$, a numerically trivial pair on $\mathbb{P}^1$ with coefficients in $I$ has at most $2/\delta$ points in its boundary.
6. (C) Let $(S_l, p_l, D_l)$ be smooth surfaces with points and effective divisors with coefficients in a DCC set $J$, and suppose that $t_l = \operatorname{lct}_{p_l}(S_l; D_l)$ is computed by the exceptional curve $E$ of the blow-up of $p_l$, so that $t_l = 2 / \operatorname{mult}_{p_l} D_l$ and the pair $(Y, \Delta_Y)$ with $K_Y + \Delta_Y = \pi^*(K_{S_l} + t_l D_l)$ has $E$ with coefficient $1$. Show that the restriction to $E \cong \mathbb{P}^1$ is a numerically trivial pair whose coefficients have the form $t_l s$ with $s$ a finite sum of elements of $J$. Assuming the $t_l$ strictly increasing, show that these coefficients lie in a DCC set, and use Proposition 12.2.5 to reach a contradiction.

### Lean

The ACC for thresholds is the statement `MinimalModel.ACCLct`, with the threshold `MinimalModel.lct`. The global ACC, the curve cases and the gap of Theorem 12.2.6 are not yet in Lean.

### Notes and history

Shokurov conjectured the ACC for log canonical thresholds (Sho92), and Kollár collected the known cases and the role of the gap $\frac56$ in dimension $2$ (Kol97, Section 8). The proof in all dimensions, together with the global ACC, is due to Hacon, McKernan and Xu (HMX14). The gap $(\frac56, 1)$ of Theorem 12.2.6 is the first step of the description of the thresholds of curves on surfaces. In dimension $3$ the threshold of $x^2 + y^3 + z^7$ is $\frac12 + \frac13 + \frac17 = \frac{41}{42}$, and Kollár discusses this value as the largest threshold below $1$ in dimension $3$ (Kol97, Section 8). The number $\frac{1}{42} = 1 - \frac{41}{42}$ returns in Section 2 as the smallest volume of a curve pair with standard coefficients.
