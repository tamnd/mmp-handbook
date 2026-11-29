---
title: Shokurov's reduction
nodes: [MMFPRYMSNJ, MMWK2DDDPC, MMFKZ7VB29, MMTJ3YNHTG]
sources: [Sho04, Amb99, KM98, Ful98, CGN21]
reads_with: [Sho04:2, Amb99:2]
requires: [1.1, 4.1, 4.6, 8.1]
level: advanced
kind: theorem
status: drafted
drafted_by: writer@claude-opus-5-5
reviewed_by: []
---
## Shokurov's reduction

### Statement

The termination conjecture is open from dimension 4 on, apart from the cases of Section 1 and of Chapter 3. This section proves that it follows from two conjectures on minimal log discrepancies, the ACC conjecture (Conjecture 4.6.28) and the lower semicontinuity conjecture (Conjecture 4.6.29). Volume 4 states the reduction as Theorem 4.6.33 without the dimension argument; here the argument is given in full for flips of projective lc pairs.

**Conjecture 10.2.9 (termination of flips, $T(n)$).** Every sequence of flips of lc pairs of dimension $n$ is finite.

Node: MMTJ3YNHTG · Lean: `MinimalModel.Termination`

This is Conjecture 1.1.18. It holds for $n \le 3$ (Theorem 8.4.21) and is open for $n \ge 4$.

A *point* of a variety means a scheme-theoretic point; for a point $\eta$ write $\bar\eta$ for its closure and $\dim \eta = \dim \bar\eta$.

**Definition 10.2.10 (the minimal log discrepancy at a point).** Let $(X, \Delta)$ be an lc pair and $\eta \in X$ a point of codimension at least $1$. Put $\mu(\eta) = \mu(\eta; X, \Delta) = \operatorname{mld}(\bar\eta; X, \Delta)$, the minimal log discrepancy of Definition 4.6.16 at the closed irreducible subset $\bar\eta$. For a closed point $x$, $\mu(x) = \operatorname{mld}(x; X, \Delta)$. For $t \in \mathbb{R}$ put
$$F_t(X, \Delta) = \{ x \in X \text{ closed} : \operatorname{mld}(x; X, \Delta) \le t \}.$$

**Lemma 10.2.11 (Ambro).** Let $(X, \Delta)$ be an lc pair of dimension $n$.

1. For every point $\eta$ of codimension at least $1$ the infimum $\mu(\eta)$ is a minimum, attained by a divisor $E$ over $X$ with centre $\bar\eta$, and the set of values $\{\mu(\eta) : \eta \in X\}$ is finite.
2. For every such $\eta$ there is a dense open subset $U \subset \bar\eta$ with $\operatorname{mld}(x; X, \Delta) = \mu(\eta) + \dim \eta$ for every closed point $x \in U$.

Lean: not yet in Lean.

**Lemma 10.2.12 (the closed sets $F_t$).** Let $(X, \Delta)$ be an lc pair for which Conjecture 4.6.29 holds. Then each $F_t(X, \Delta)$ is the set of closed points of a closed subset of $X$, denoted the same way. For a point $\xi$ of codimension at least $1$, $\bar\xi \subset F_t(X, \Delta)$ if and only if $\mu(\xi) + \dim \xi \le t$.

Lean: not yet in Lean.

For the rest of the section fix a sequence of flips of projective lc pairs
$$f_i \colon (X_i, \Delta_i) \to Y_i \leftarrow (X_{i+1}, \Delta_{i+1}) \colon f_i^+, \qquad i = 0, 1, 2, \dots,$$
with $Y_i$ projective, $Z_i = \operatorname{Exc}(f_i)$, $Z_i^+ = \operatorname{Exc}(f_i^+)$ and $P_i = f_i(Z_i) = f_i^+(Z_i^+)$. By Lemma 8.1.18 there is an isomorphism $\varphi_i \colon X_i \setminus Z_i \to X_{i+1} \setminus Z_i^+$ over $Y_i \setminus P_i$, and it carries $\Delta_i$ to $\Delta_{i+1}$. Write $\mu_i = \mu(\,\cdot\,; X_i, \Delta_i)$ and let
$$a_i = \min \{ \mu_i(\zeta) : \zeta \in Z_i \},$$
a minimum over a nonempty set of values in a finite set, by Lemma 10.2.11.

**Lemma 10.2.13 (minimal log discrepancies across a flip).** In this situation:

1. For a point $\xi \in X_i \setminus Z_i$ of codimension at least $1$, $\mu_{i+1}(\varphi_i(\xi)) = \mu_i(\xi)$.
2. For a point $\xi \in Z_i^+$, $\mu_{i+1}(\xi) > a_i$.

Lean: not yet in Lean.

**Theorem 10.2.14 (Shokurov's reduction).** Fix $n$. Suppose that Conjecture 4.6.28 holds in dimension $n$ and that Conjecture 4.6.29 holds for lc pairs of dimension $n$. Then every sequence of flips of projective lc pairs of dimension $n$ is finite.

Node: MMFPRYMSNJ · Lean: `MinimalModel.ShokurovReduction`

This is Theorem 4.6.33 and Theorem 1.1.23 for projective pairs. The ACC is used only for the finite set of coefficients of $\Delta_0$, since flips do not change the coefficients. In dimension 3 both conjectures are known for the relevant pairs only in part: Theorem 4.6.31 gives the lower semicontinuity in dimension at most 3, and the ACC in dimension 3 is open, so the theorem does not reprove Theorem 8.4.21.

### Proof in words

Attach to each flip the smallest minimal log discrepancy $a_i$ of a point of the flipping locus. A flip raises all log discrepancies over the flipping locus, so every point of the flipped locus has minimal log discrepancy greater than $a_i$, and outside the loci nothing changes. Following a point of a later flipping locus back through the sequence, its value either survives unchanged to $X_i$ or is beaten by an earlier $a_l$; so $\inf_{j \ge i} a_j$ is a value on $X_i$, and these values lie in an ACC set by Ambro's lemma and the ACC conjecture. A nondecreasing sequence in an ACC set stabilizes, so from some point on the minimum $a$ is attained infinitely often, by points $\eta_i$ of a fixed dimension $d$.

Lower semicontinuity turns the condition $\mu + \dim \le a + d$ into a closed set $W_i$, the union of the components of dimension at least $d$ of $F_{a + d}(X_i)$, which contains the $d$-dimensional subvariety $\bar\eta_i$. A flip does not create components of $W$, and it can only meet $W_{i+1}$ in dimension less than $d$, because points of the flipped locus have larger minimal log discrepancy. So $W_{i+1}$ and $W_i$ are homeomorphic off sets of dimension less than $d$ over $Y_i$, and the homology lemma of Section 1 shows that the rank of the $d$-cycles of $W_i$ never goes up and goes down whenever $\bar\eta_i \subset W_i$ is contracted. That happens infinitely often, which is impossible.

### Examples

**Example 10.2.15 (Ambro's lemma on a line).** Let $X = \mathbb{A}^2$ and $\Delta = \frac12 L_1 + \frac12 L_2$ for the coordinate axes. Let $\eta$ be the generic point of $L_1$. Then $\mu(\eta) = 1 - \frac12 = \frac12$, attained by $L_1$ itself. By Theorem 4.6.18, a closed point $x \in L_1$ other than the origin has $\operatorname{mld}(x) = 2 - \frac12 = \frac32 = \mu(\eta) + \dim \eta$, while the origin has $\operatorname{mld} = 2 - 1 = 1$. So $U = L_1 \setminus \{0\}$ in Lemma 10.2.11, and the set $F_1 = \{0\}$ and $F_{3/2} = L_1 \cup L_2$ are closed, as Lemma 10.2.12 says, with $\bar\eta = L_1 \subset F_{3/2}$ because $\mu(\eta) + 1 = \frac32$.

**Example 10.2.16 (the invariant $a_i$ of a toric 3-fold flip).** Let $\mathbb{C}^*$ act on $\mathbb{C}^4$ with weights $(2, 1, -1, -1)$ on $(x_1, x_2, y_1, y_2)$. The quotient $X_0$ of the locus $(x_1, x_2) \ne 0$ is the total space of $\mathcal{O}(-1)^{\oplus 2}$ over $Z_0 = \mathbb{P}(2, 1)$, and the point $x_2 = 0$ of $Z_0$ is a $\frac12(1, 1, 1)$ point, with $\operatorname{mld} = \frac32$; every other closed point is smooth, with $\operatorname{mld} = 3$, and the generic point of $Z_0$ is a smooth point of codimension $2$, with $\mu = 2$. The quotient $X_1$ of the locus $(y_1, y_2) \ne 0$ is the total space of $\mathcal{O}(-2) \oplus \mathcal{O}(-1)$ over $Z_0^+ = \mathbb{P}^1$, which is smooth. The positive weights sum to $3 > 2$, so $X_0 \dashrightarrow X_1$ is a $K$-flip. Here $a_0 = \min(\frac32, 2, 3) = \frac32$, attained at the singular point, and on $Z_0^+$ the values are $2$ at the generic point and $3$ at the closed points, all greater than $a_0$, as part 2 of Lemma 10.2.13 says. The flip removes the only point of $F_{3/2}(X_0)$, so $W$ with $a = \frac32$ and $d = 0$ is a point on $X_0$ and empty on $X_1$, and $r_0$ drops from $1$ to $0$.

### Proof

*Lemma 10.2.11.* Let $\pi \colon Y \to X$ be a log resolution of $(X, \Delta)$ and write $K_Y + \sum_j d_j E_j = \pi^*(K_X + \Delta)$, where $E_1, \dots, E_m$ are the exceptional divisors and the strict transforms of the components of $\Delta$, with snc union, and $d_j \le 1$ because the pair is lc. For $J \subset \{1, \dots, m\}$ let $S_J^\circ$ be the locally closed set of points lying on $E_j$ exactly for $j \in J$; it is smooth of pure codimension $|J|$ where nonempty. Every divisor $E$ over $X$ has a centre $c_Y(E) = \bar y$ on $Y$, and $A(E, X, \Delta) = A(E, Y, \sum_j d_j E_j)$; the centre on $X$ is $\overline{\pi(y)}$. So $\mu(\eta) = \min_y \operatorname{mld}(\bar y; Y, \sum_j d_j E_j)$ over the points $y$ with $\pi(y) = \eta$, and by Theorem 4.6.18,
$$\operatorname{mld}(\bar y; Y, \textstyle\sum_j d_j E_j) = \operatorname{codim} y - \sum_{j \in J(y)} d_j,$$
attained by a divisor, where $J(y) = \{ j : y \in E_j \}$. These numbers lie in the finite set $\{ c - \sum_{j \in J} d_j : 1 \le c \le n, \ J \subset \{1, \dots, m\} \}$, which proves part 1.

For part 2, for each $J$ with $S_J^\circ \cap \pi^{-1}(\eta) \ne \emptyset$, let $e_J$ be the dimension of the generic fibre of $S_J^\circ \cap \pi^{-1}(\bar\eta) \to \bar\eta$, the largest dimension of the fibre over $\eta$. By Chevalley's theorem on the dimension of fibres and the constructibility of images, there is a dense open $U \subset \bar\eta$ such that for every closed point $x \in U$ and every $J$, the fibre $S_J^\circ \cap \pi^{-1}(x)$ is nonempty if and only if $S_J^\circ \cap \pi^{-1}(\eta)$ is, and then has dimension $e_J$. A point $y \in S_J^\circ$ with $\pi(y) = \eta$ has $\dim \bar y \le \dim \eta + e_J$, with equality for the generic point of a top-dimensional component of the fibre over $\eta$; so the least value of $\operatorname{codim} y - \sum_{J(y)} d_j$ for such $y$ is $n - \dim \eta - e_J - \sum_{j \in J} d_j$, and
$$\mu(\eta) = \min_J \Big( n - \dim \eta - e_J - \sum_{j \in J} d_j \Big).$$
For a closed point $x \in U$ the points $y$ with $\pi(y) = x$ are the points of the fibre over $x$, and the same computation gives $\operatorname{mld}(x; X, \Delta) = \min_J (n - e_J - \sum_{j \in J} d_j)$, over the same sets $J$. So $\operatorname{mld}(x) = \mu(\eta) + \dim \eta$.

*Lemma 10.2.12.* Conjecture 4.6.29 says that the closed points with $\operatorname{mld} > t$ form the closed points of an open set, so $F_t$ is the set of closed points of its complement, a closed set. Let $\xi$ be a point of codimension at least $1$ and $U \subset \bar\xi$ the open set of Lemma 10.2.11. If $\mu(\xi) + \dim \xi \le t$, every closed point of $U$ lies in $F_t$, and $U$ is dense in $\bar\xi$, so $\bar\xi \subset F_t$. Conversely, if $\bar\xi \subset F_t$, a closed point $x \in U$ has $\mu(\xi) + \dim \xi = \operatorname{mld}(x) \le t$.

*Lemma 10.2.13.* For part 1, the divisors over $X_i$ with centre $\bar\xi$ are the divisors over the open set $X_i \setminus Z_i$ with centre $\bar\xi \setminus Z_i$, since $\bar\xi$ meets this open set, and their log discrepancies can be computed there by Corollary 4.1.15. The isomorphism $\varphi_i$ of pairs identifies them with the divisors over $X_{i+1}$ with centre $\overline{\varphi_i(\xi)}$, with the same log discrepancies. For part 2, let $\xi \in Z_i^+$. By Lemma 10.2.11 there is a divisor $E$ with centre $\bar\xi$ on $X_{i+1}$ and $A(E, X_{i+1}, \Delta_{i+1}) = \mu_{i+1}(\xi)$. Its centre on $X_{i+1}$ lies in $Z_i^+$, so by Lemma 8.1.19 its centre $\bar\zeta$ on $X_i$ lies in $Z_i$ and $A(E, X_i, \Delta_i) < A(E, X_{i+1}, \Delta_{i+1})$. Hence $a_i \le \mu_i(\zeta) \le A(E, X_i, \Delta_i) < \mu_{i+1}(\xi)$.

*Theorem 10.2.14.* Suppose the sequence is infinite. Let $I_0$ be the finite set of coefficients of $\Delta_0$; every $\Delta_i$ has coefficients in $I_0$, and every $(X_i, \Delta_i)$ is lc of dimension $n$ (Corollary 8.1.20). Let $\Gamma$ be the set of minimal log discrepancies at closed points of lc pairs of dimension $n$ with coefficients in $I_0$, which satisfies the ACC by Conjecture 4.6.28, and $\Gamma' = \bigcup_{k=0}^{n-1} (\Gamma - k)$, a finite union of ACC sets, hence an ACC set. By Lemma 10.2.11, every value $\mu_i(\eta)$ equals $\operatorname{mld}(x) - \dim \eta$ for a closed point $x$, so it lies in $\Gamma'$. Let $V_i \subset \Gamma'$ be the finite set of values of $\mu_i$.

Step 1. *For every $i$ the infimum $\alpha_i = \inf_{j \ge i} a_j$ is a minimum, and $\alpha_i \in V_i$.* First, for $j \ge i$ and a point $\xi \in X_j$ of codimension at least $1$, either $\mu_j(\xi) \in V_i$ or $a_l < \mu_j(\xi)$ for some $l \in [i, j)$. This is clear for $j = i$. For $j > i$, if $\xi \in Z_{j-1}^+$ then $a_{j-1} < \mu_j(\xi)$ by Lemma 10.2.13; otherwise $\xi = \varphi_{j-1}(\xi')$ with $\mu_{j-1}(\xi') = \mu_j(\xi)$, and induction on $j$ applies to $\xi'$. Apply this to $a_j = \mu_j(\eta)$ with $\eta \in Z_j$: either $a_j \in V_i$, or $a_l < a_j$ for some $l \in [i, j)$, and then apply it again to $a_l$. The indices decrease, and $a_i \in V_i$, so after finitely many steps one finds $l \in [i, j]$ with $a_l \le a_j$ and $a_l \in V_i$. So every $a_j$ with $j \ge i$ is bounded below by an element of the finite set $V_i \cap \{a_l : l \ge i\}$, and $\alpha_i$ is its minimum.

Step 2. The $\alpha_i$ are nondecreasing, being infima over shrinking sets, and they lie in the ACC set $\Gamma'$, so they are eventually constant, equal to some $a$. Drop the first terms of the sequence. Then $a_i \ge a$ for every $i$, and since each $\alpha_i = a$ is attained, $a_i = a$ for infinitely many $i$.

Step 3. Call $i$ *marked* if $a_i = a$, and choose for each marked $i$ a point $\eta_i \in Z_i$ with $\mu_i(\eta_i) = a$. The dimension of $\eta_i$ lies in $\{0, \dots, n - 2\}$, so some $d$ is the dimension of $\eta_i$ for infinitely many marked $i$; keep only those as marked, and put $T_i = \bar\eta_i \subset Z_i$, a subvariety of dimension $d$.

Step 4. Let $W_i$ be the union of the irreducible components of dimension at least $d$ of $F_{a + d}(X_i, \Delta_i)$, closed by Lemma 10.2.12; $W_i$ may be all of $X_i$. For marked $i$, $\mu_i(\eta_i) + d = a + d$, so $T_i \subset F_{a+d}(X_i)$ by Lemma 10.2.12, and $T_i \subset W_i$ since $\dim T_i = d$. Two facts follow from Lemma 10.2.13. First, a point $\xi \in Z_i^+$ with $\bar\xi \subset W_{i+1}$ has $\mu_{i+1}(\xi) + \dim \xi \le a + d$ and $\mu_{i+1}(\xi) > a_i \ge a$, so $\dim \xi < d$; hence $\dim(W_{i+1} \cap Z_i^+) < d$, and no component of $W_{i+1}$ lies in $Z_i^+$. Second, by part 1 of Lemma 10.2.13 and Lemma 10.2.11, $\varphi_i$ maps $F_{a+d}(X_i) \setminus Z_i$ onto $F_{a+d}(X_{i+1}) \setminus Z_i^+$, so it induces a bijection between the components of $W_i$ not contained in $Z_i$ and the components of $W_{i+1}$ not contained in $Z_i^+$, which are all the components of $W_{i+1}$. So the number of components of $W_i$ is nonincreasing; it is eventually constant, and after dropping more terms no component of any $W_i$ lies in $Z_i$. Then $W_i = \overline{W_i \setminus Z_i}$ and $W_{i+1} = \overline{\varphi_i(W_i \setminus Z_i)}$.

Step 5. Put $V_i' = f_i(W_i)$. Since $f_i$ and $f_i^+$ are proper and agree off the exceptional loci through $\varphi_i$, $V_i' = \overline{f_i(W_i \setminus Z_i)} = f_i^+(W_{i+1})$, so $g = f_i|_{W_i} \colon W_i \to V_i'$ and $h = f_i^+|_{W_{i+1}} \colon W_{i+1} \to V_i'$ are surjective morphisms of projective schemes. Let $B = V_i' \cap P_i$. Then $h^{-1}(B) = W_{i+1} \cap Z_i^+$ has dimension less than $d$, so $\dim B < d$, and $h$ is an isomorphism, in particular a homeomorphism, from $W_{i+1} \setminus h^{-1}(B)$ onto $V_i' \setminus B$, because $f_i^+$ is an isomorphism over $Y_i \setminus P_i$. Part 1 of Lemma 10.2.4 with $k = d$ gives $r_d(W_{i+1}) \le r_d(V_i')$, and part 2 gives $r_d(V_i') \le r_d(W_i)$. If $i$ is marked, $T_i \subset W_i$ is a $d$-dimensional subvariety with $g(T_i) \subset P_i \cap V_i' = B$, of dimension less than $d$, so part 2 gives $r_d(V_i') \le r_d(W_i) - 1$. Hence $r_d(W_i)$ is a nonincreasing sequence of nonnegative integers that drops at each of the infinitely many marked $i$, a contradiction. So the sequence of flips is finite.

### Exercises

1. (A) Let $X = \mathbb{A}^3$ and $\Delta = \frac12 (H_1 + H_2 + H_3)$ for the coordinate planes. Compute $\mu(\eta)$ for the generic points of the coordinate axes and planes, and the sets $F_t$ for all $t$.
2. (A) In Example 10.2.16 compute the minimal log discrepancies of all points of $X_0$ and $X_1$ and check parts 1 and 2 of Lemma 10.2.13.
3. (B) Let $X$ be the cone over a smooth plane conic, $\mathbb{C}^2/\pm 1$, and $\Delta = 0$. Compute $\operatorname{mld}$ at every closed point, and for the generic point $\eta$ of a ruling compute $\mu(\eta)$ and the open set $U$ of Lemma 10.2.11.
4. (B) Show that the set $\{ 1 - \frac1m : m \ge 1 \}$ satisfies the DCC but not the ACC, and construct an infinite sequence of pairs, not related by flips, whose values $a_i$ increase in this set, to see why the ACC hypothesis is the one used in Step 2.
5. (B) Show that in Step 4 one cannot replace $W_i$ by $F_{a + d}(X_i)$ itself: give an example of a flip in which a component of $F_{a+d}$ of dimension less than $d$ appears in $Z_i^+$.
6. (C) For a sequence of flips of terminal 3-folds, take $d = 0$ and follow the proof with $a$ the minimal value of $\operatorname{mld}$ at the singular points of the flipping curves. Show that Step 5 reduces to the count of the points of $F_{a}(X_i)$, and compare with the difficulty of Theorem 8.4.11.

### Lean

Theorem 10.2.14 is `MinimalModel.ShokurovReduction` and Conjecture 10.2.9 is `MinimalModel.Termination`. The two hypotheses are the conjectures

Node: MMWK2DDDPC · Lean: `MinimalModel.ACCMld`

Node: MMFKZ7VB29 · Lean: `MinimalModel.LSCMld`

which are Conjecture 4.6.28 and Conjecture 4.6.29, both open in dimension at least 3. All four are statements without proofs in the library. The abstract lemma of Lemma 4.6.32, `MinimalModel.shokurovLemma`, is proved there; the dimension argument of Steps 3 to 5 is not formalized.

### Notes and history

Shokurov proposed the reduction in Sho04, Letters of a bi-rationalist V, where the proof is short and leaves the dimension argument implicit. Ambro introduced the minimal log discrepancies of non-closed points and proved Lemma 10.2.11 and the lower semicontinuity in dimension 3 and for toric pairs (Amb99). The proof given here replaces Shokurov's dimension count by the rank of $d$-cycles on the closed sets $W_i$, the same device as in Section 1. The ACC conjecture is known for surfaces and for toric varieties, and the generalized minimal log discrepancies of Chen, Gongyo and Nakamura are one route towards it in higher dimension. Chapter 4 refines the reduction: Liu and Xu, and Han and Liu, show that the ACC for a special class of singularities suffices.
