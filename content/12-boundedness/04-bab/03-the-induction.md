---
title: The structure of the proof of BAB
nodes: []
sources: [Bir19, Bir21, Bir18, Keb20, HMX14, Kol96]
reads_with: []
requires: [4.6, P3.10, P7.7, P8.1]
level: advanced
kind: theorem
status: drafted
drafted_by: writer@claude-opus-5-5
reviewed_by: []
---
## The structure of the proof of BAB

### Statement

The proof of Theorem 12.4.6 is an induction on the dimension. Its steps are four theorems of Birkar, each cited here, and one elementary step, Proposition 12.4.24, proved here. For a Weil divisor $D$ on a normal projective variety $X$ of dimension $d$, $|D|$ is the linear system of effective Weil divisors linearly equivalent to $D$, and
$$\operatorname{vol}(D) = \limsup_{q \to \infty} \frac{h^0(X, \mathcal{O}_X(qD))}{q^d / d!}.$$
For an $\mathbb{R}$-Cartier divisor $L$, $|L|_{\mathbb{R}}$ is the set of effective $\mathbb{R}$-divisors $M$ with $M \sim_{\mathbb{R}} L$. For a pair $(X, B)$, the *lc threshold of $|L|_{\mathbb{R}}$* is
$$\operatorname{lct}(X, B; |L|_{\mathbb{R}}) = \inf\{ \operatorname{lct}(X, B; M) : M \in |L|_{\mathbb{R}} \},$$
with $\operatorname{lct}(X, B; M)$ as in Definition 4.6.1.

**Definition 12.4.19 (birationally bounded).** A set $\mathcal{P}$ of projective varieties is *birationally bounded* if there is a projective morphism $Z \to T$ of schemes of finite type over $k$ such that every $X \in \mathcal{P}$ is birational to a fibre $Z_t$ over a closed point $t$ that is a variety.

**Theorem 12.4.20 (effective birationality; Birkar; cited).** Fix $d \ge 1$ and $\epsilon > 0$. There is an integer $m(d, \epsilon) \ge 1$ such that for every $\epsilon$-lc Fano variety $X$ of dimension $d$ the linear system $|-m(d, \epsilon) K_X|$ defines a birational map (Bir19).

Lean: not yet in Lean.

**Theorem 12.4.21 (bounded volume; Birkar; cited).** Fix $d \ge 1$ and $\epsilon > 0$. There is a number $v(d, \epsilon)$ such that $\operatorname{vol}(-K_X) = (-K_X)^d \le v(d, \epsilon)$ for every $\epsilon$-lc Fano variety $X$ of dimension $d$ (Bir19).

Lean: not yet in Lean.

**Theorem 12.4.22 (lc thresholds of bounded linear systems; Birkar; cited).** Fix $d \ge 1$, $r \ge 1$ and $\epsilon > 0$. There is a number $t(d, r, \epsilon) > 0$ with the following property. Let $(X, B)$ be a projective $\epsilon$-lc pair of dimension $d$, and $A$ a very ample divisor on $X$ with $A^d \le r$ and $A - B$ pseudo-effective. Then $\operatorname{lct}(X, B; |A|_{\mathbb{R}}) \ge t(d, r, \epsilon)$ (Bir21).

Lean: not yet in Lean.

**Theorem 12.4.23 (lc thresholds of anticanonical systems; Birkar; cited).** Fix $d \ge 1$ and $\epsilon > 0$. There is a number $t(d, \epsilon) > 0$ such that $\operatorname{lct}(X; |-K_X|_{\mathbb{R}}) \ge t(d, \epsilon)$ for every $\epsilon$-lc Fano variety $X$ of dimension $d$ (Bir21).

Lean: not yet in Lean.

**Proposition 12.4.24 (birational boundedness from birationality and volume).** Fix $d \ge 1$ and $v > 0$. Let $\mathcal{P}$ be a set of normal projective varieties of dimension $d$ such that every $X \in \mathcal{P}$ has a Weil divisor $D$ for which $|D|$ defines a birational map and $\operatorname{vol}(D) \le v$. Then $\mathcal{P}$ is birationally bounded.

Lean: not yet in Lean.

**Corollary 12.4.25 (birational BAB).** Fix $d \ge 1$ and $\epsilon > 0$. The $\epsilon$-lc Fano varieties of dimension $d$ form a birationally bounded family.

Lean: not yet in Lean.

**Remark 12.4.26 (the induction diagram for BAB).** The following table is the printed induction diagram. Each row is a statement in dimension $d$, proved from the inputs in its row. The statements of dimension $d - 1$ come from the induction, and dimension $1$ is Example 12.4.9.

| Row | Statement in dimension $d$ | Inputs | Source |
| --- | --- | --- | --- |
| 1 | boundedness of complements for Fano type pairs, as in the third chapter | BAB in dimension $d - 1$; row 1 in dimension $d - 1$; ACC for lc thresholds, Theorem 4.6.27; the canonical bundle formula and generalized pairs of the first chapter | Bir19 |
| 2 | effective birationality, Theorem 12.4.20 | row 1; BAB in dimension $d - 1$ | Bir19 |
| 3 | bounded volume, Theorem 12.4.21 | rows 1 and 2 | Bir19 |
| 4 | lc thresholds of bounded linear systems, Theorem 12.4.22 | BAB in dimension $d - 1$; rows 1 to 3 | Bir21 |
| 5 | lc thresholds of anticanonical systems, Theorem 12.4.23 | rows 2, 3 and 4 | Bir21 |
| 6 | BAB, Theorem 12.4.6 | Corollary 12.4.25, from rows 2 and 3 and Proposition 12.4.24; row 5; a boundedness criterion of Hacon, McKernan and Xu | Bir21 |

The table is an outline. It records the order of the implications as Birkar's survey (Bir18) and the Bourbaki report of Kebekus (Keb20) present them. The actual inductive statements are more general: they are stated for pairs and generalized pairs with coefficients in hyperstandard sets, and several rows are proved together. The table does not record these refinements.

### Proof in words

Proposition 12.4.24 is the degree criterion of Lemma 12.4.4 applied to the image of the birational map. The image $W \subset \mathbb{P}^N$ is nondegenerate, and its degree is the self-intersection of the moving part of $|D|$ on a resolution, which is at most $\operatorname{vol}(D)$. So $W$ lies in a bounded family of subvarieties of a fixed projective space, and $X$ is birational to $W$. Corollary 12.4.25 is this with $D = -m K_X$, by rows 2 and 3.

The rest is an outline. Birational boundedness is far from boundedness: every rational variety is birational to $\mathbb{P}^d$. The step from row 5 to BAB uses the lc threshold to control the singularities of $X$ relative to the bounded family. Choose $M \in |-m K_X|$ that is the pullback of a hyperplane section of $W$ plus the fixed part. By Theorem 12.4.23, $(X, \frac{t}{m} M)$ is lc with $t = t(d, \epsilon)$, uniformly. A log resolution of the birational map to $W$ can be chosen in a bounded family of log smooth pairs, and the lc property with a uniform coefficient bounds the log discrepancies of $X$ along the divisors of this family. A criterion of Hacon, McKernan and Xu, proved with the methods of HMX14, then says that a log birationally bounded set of pairs with such a bound is bounded. Birkar proves the version he needs in Bir21.

For rows 1 to 5 the following is an outline of the main ideas. Complements are proved by adjunction to a non-klt centre, which is of lower dimension and inherits a generalized pair through the canonical bundle formula; the complement on the centre lifts by Kawamata-Viehweg vanishing. Effective birationality uses complements to create non-klt centres through general points with bounded multiples of $-K_X$. Birkar derives the bound on the volume from the same construction of non-klt centres (Bir19). The lc thresholds of bounded linear systems are the technical core of Bir21: they are proved by restriction to general fibres of a fibration and induction, with BAB in dimension $d - 1$ applied to the fibres.

### Examples

**Example 12.4.27 (the cones: birational, rational, unbounded).** Let $X_n = \mathbb{P}(1,1,n)$ as in Proposition 12.4.13. The linear system $|-K_{X_n}| = |\mathcal{O}(n + 2)|$ contains the monomials $x^{n+2}$, $x^{n+1} y$ and $x^2 z$. The ratios $y / x$ and $z / x^n$ generate the function field $k(X_n)$, so $|-K_{X_n}|$ defines a birational map for every $n$, and row 2 holds for the family with $m = 1$. The volume $(-K_{X_n})^2 = \frac{(n+2)^2}{n}$ is unbounded, so row 3 fails, and so does the hypothesis of Proposition 12.4.24. The family is still birationally bounded, since every $X_n$ is rational. Its unboundedness, Corollary 12.4.14, is detected by the volume and by the embedding dimension, and in the proof of BAB by the lc threshold: Chapter 6 shows that $\operatorname{lct}(X_n; |-K_{X_n}|_{\mathbb{R}}) = \frac{1}{n+2}$, which tends to $0$.

**Example 12.4.28 (del Pezzo surfaces of degree one).** Let $S$ be a smooth del Pezzo surface of degree $1$. By Riemann-Roch and Kodaira vanishing, $h^0(S, -qK_S) = 1 + \frac{q(q+1)}{2}$ for $q \ge 0$. So $|-K_S|$ is a pencil, and its map has image of dimension at most $1$: it is not birational. The map of $|-2K_S|$, with $h^0 = 4$, is a double cover of a quadric cone in $\mathbb{P}^3$, and $-3K_S$ is very ample (Kol96, Chapter III). So for smooth del Pezzo surfaces of degree $1$ the least $m$ in Theorem 12.4.20 is $3$, and $m(2, 1) \ge 3$. The volume is $1$, the least value among smooth del Pezzo surfaces.

**Example 12.4.29 (projective space).** For $X = \mathbb{P}^d$, $-K_X = \mathcal{O}(d + 1)$ is very ample, $m = 1$ works in Theorem 12.4.20, and $\operatorname{vol}(-K_X) = (d + 1)^d$. By the theorem of Kollár, Miyaoka and Mori the volume of a smooth Fano variety of dimension $d$ is bounded, and the known bounds are far from $(d + 1)^d$, except in small dimension: for surfaces the maximum $9$ is attained by $\mathbb{P}^2$, and for smooth Fano 3-folds the maximum $64$ is attained by $\mathbb{P}^3$.

### Proof

*Proposition 12.4.24.* Let $X \in \mathcal{P}$ and $D$ as in the statement. Let $s_0, \dots, s_N$ be a basis of $H^0(X, \mathcal{O}_X(D))$ and $\phi \colon X \dashrightarrow \mathbb{P}^N$ the map they define. Let $\pi \colon X' \to X$ be a resolution of $X$ on which $\phi \circ \pi$ is a morphism $\phi'$, given by $|M| + F$ with $|M|$ base point free and $F$ the fixed part. Put $W = \phi'(X')$. Since $\phi$ is birational, $\phi' \colon X' \to W$ is birational, and $M = \phi'^* \mathcal{O}(1)$. By the projection formula, $\deg W = (\mathcal{O}(1)^d \cdot W) = M^d$. Since $M$ is nef, $M^d = \operatorname{vol}(M)$, by Theorem P7.7.7.

Let $U \subset X$ be the open set over which $\pi$ is an isomorphism. Its complement has codimension at least $2$, since $X$ is normal. Fix $M_0 \in |M|$, the pullback of a hyperplane $\{ \sum_i a_i u_i = 0 \}$. On $U$, the divisor $M_0 + F$ is the divisor of the section $\sum_i a_i s_i$ of $\mathcal{O}_X(D)$, so $D_0 = \pi_*(M_0 + F)$ is a member of $|D|$, as the two Weil divisors agree on $U$. For $q \ge 1$ and a rational function $f$ with $\operatorname{div} f + qM_0 \ge 0$ on $X'$, the push forward gives $\operatorname{div} f + q \pi_* M_0 \ge 0$ on $X$, and then $\operatorname{div} f + q D_0 \ge 0$, since $\pi_* F \ge 0$. So $H^0(X', \mathcal{O}_{X'}(qM_0)) \subset H^0(X, \mathcal{O}_X(qD_0))$, and $\operatorname{vol}(M) \le \operatorname{vol}(D) \le v$. So $\deg W \le v$.

The image $W$ is nondegenerate: a hyperplane containing it is a linear relation among the $s_i$. So $\deg W \ge N - d + 1$, as in the proof of Lemma 12.4.4, and $N \le v + d - 1$. As in the last step of the proof of Lemma 12.4.4, the subvarieties of $\mathbb{P}^{N_0}$, $N_0 = \lfloor v \rfloor + d - 1$, of dimension $d$ and degree at most $v$ are the fibres of a projective morphism $Z \to T$ of finite type over the union of finitely many Hilbert schemes. Every $X \in \mathcal{P}$ is birational to such a fibre $W$. $\square$

*Corollary 12.4.25.* Let $X$ be an $\epsilon$-lc Fano variety of dimension $d$ and $m = m(d, \epsilon)$. By Theorem 12.4.20, $|-mK_X|$ defines a birational map. Since $-K_X$ is an ample $\mathbb{Q}$-Cartier divisor, $\operatorname{vol}(-mK_X) = m^d (-K_X)^d$, by Theorem P7.7.7 and the homogeneity of the volume, Proposition P7.7.3. By Theorem 12.4.21 this is at most $m^d v(d, \epsilon)$. Apply Proposition 12.4.24 with $D = -mK_X$ and $v = m^d v(d, \epsilon)$. $\square$

*Theorem 12.4.6 from the rows (outline).* By Corollary 12.4.25 there is a bounded family of pairs $(W, H_W)$, with $H_W$ a hyperplane section, such that every $\epsilon$-lc Fano variety $X$ of dimension $d$ is birational to some $W$, through $|-mK_X|$. Choose a common log resolution $X'$ of $X$ and $W$, and let $\Sigma$ be the union of the exceptional divisors of $X' \to W$ and of the strict transform of $H_W$. The pairs $(X', \Sigma)$ can be chosen in a bounded family. By Theorem 12.4.23, $(X, \frac{t}{m} M)$ is lc for every $M \in |-mK_X|$, with $t = t(d, \epsilon)$. This gives a lower bound, uniform in $X$, for the log discrepancies of $X$ along the components of $\Sigma$, and the boundedness criterion of the last row, with $X$ as the log canonical model of a pair supported on $\Sigma$, gives the boundedness of $X$ (Bir21). $\square$

### Exercises

1. (A) For $X = \mathbb{P}^1 \times \mathbb{P}^1$ show that $|-K_X|$ defines an embedding into $\mathbb{P}^8$, and compute $\operatorname{vol}(-K_X)$.
2. (A) Check the formula $h^0(S, -qK_S) = 1 + \frac{q(q+1)}{2} K_S^2$ for a smooth del Pezzo surface $S$, and deduce the values used in Example 12.4.28.
3. (B) Show that the set of all smooth projective rational surfaces is birationally bounded and not bounded.
4. (B) In Example 12.4.27, compute $h^0(X_n, \mathcal{O}(n + 2))$ and the degree of the image of $X_n$ under $|-K_{X_n}|$, and check that the degree is at most $(-K_{X_n})^2$, as in the proof of Proposition 12.4.24.
5. (B) Show that the cubic surfaces in $\mathbb{P}^3$ that are smooth form a bounded family by Lemma 12.4.4, and give the base $T$ explicitly as an open subset of a projective space.
6. (C) Read the table of Remark 12.4.26 for $d = 2$. Using Theorem 12.4.15 for BAB in dimension $2$ and the theorem on complements of surface germs, Theorem 8.3.12, say which rows are known in dimension $2$ by other methods, and which row fails for the family $\{ X_n \}$ of Example 12.4.27.

### Lean

None of the statements of this section is in Lean. The induction diagram needs the vocabulary of bounded families, linear systems of Weil divisors and lc thresholds of linear systems.

### Notes and history

Effective birationality, the bound on the volume and the boundedness of complements are the theorems of Birkar's first paper (Bir19). The lc thresholds of bounded linear systems and the deduction of BAB are in his second paper (Bir21). Hacon, McKernan and Xu had proved the analogous statements for varieties of general type, where the ACC for lc thresholds and the DCC of volumes of the second chapter replace complements (HMX14). The presentation as a table follows the survey of Birkar at the ICM 2018 (Bir18) and the Bourbaki report of Kebekus (Keb20).
