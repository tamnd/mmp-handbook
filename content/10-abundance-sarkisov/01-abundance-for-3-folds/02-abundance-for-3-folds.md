---
title: Abundance for 3-folds
nodes: [MM5ECX1RGZ]
sources: [Kol92, KMM94, Miy87, Miy88a, Miy88b, Kaw92b, Kaw85b, Rei87, Ful98]
reads_with: [KMM94:1, Miy88a:1]
requires: [1.1, 1.4, 2.5, 7.2, 8.5]
level: advanced
kind: theorem
status: drafted
drafted_by: writer@claude-opus-5-5
reviewed_by: []
---
## Abundance for 3-folds

### Statement

The proof of abundance in dimension 3 is long, and it is spread over several papers and the abundance chapters of Kol92. This section states the pieces, proves the Riemann-Roch computation that shows where the second Chern class enters, and proves the theorem for terminal 3-folds from the pieces. Throughout, $X$ is a normal projective 3-fold over $\mathbb{C}$. A terminal 3-fold has isolated singularities, so it is smooth in codimension 2, and its Chern class $c_2(X)$ is defined as a class that can be intersected with Cartier divisors.

**Theorem 10.1.11 (Miyaoka, the pseudo-effectivity of $c_2$).** Let $X$ be a projective 3-fold with terminal singularities and $K_X$ nef. Then $c_2(X) \cdot H \ge 0$ for every nef divisor $H$, and $(3 c_2(X) - c_1(X)^2) \cdot K_X \ge 0$. In particular $K_X \cdot c_2(X) \ge 0$.

Lean: not yet in Lean.

**Theorem 10.1.12 (Miyaoka, nonvanishing).** Let $X$ be a projective 3-fold with terminal singularities and $K_X$ nef. Then $\kappa(X) \ge 0$.

Lean: not yet in Lean.

**Theorem 10.1.13 (Kawamata, positive Kodaira dimension).** Let $X$ be a projective 3-fold with terminal singularities, $K_X$ nef and $\kappa(X) \ge 1$. Then $K_X$ is semiample.

Lean: not yet in Lean.

**Theorem 10.1.14 (Miyaoka; Kawamata, Kodaira dimension zero).** Let $X$ be a projective 3-fold with terminal singularities and $K_X$ nef. If $\nu(K_X) \in \{1, 2\}$, then $\kappa(X) \ge 1$.

Lean: not yet in Lean.

**Theorem 10.1.15 (abundance for 3-folds; Miyaoka, Kawamata, Keel, Matsuki and McKernan).** Let $(X, \Delta)$ be a projective lc pair of dimension 3 with $\Delta$ a $\mathbb{Q}$-divisor and $K_X + \Delta$ nef. Then $K_X + \Delta$ is semiample.

Node: MM5ECX1RGZ · Lean: `MinimalModel.ThreefoldAbundance`

The Riemann-Roch formula below is the reason the sign of $K_X \cdot c_2(X)$ matters.

**Proposition 10.1.16 (plurigenera of a smooth 3-fold).** Let $X$ be a smooth projective 3-fold. For every integer $m$,
$$\chi(X, \mathcal{O}_X(mK_X)) = \frac{m(m-1)(2m-1)}{12} K_X^3 + (1 - 2m)\, \chi(X, \mathcal{O}_X), \qquad \chi(X, \mathcal{O}_X) = -\frac{1}{24} K_X \cdot c_2(X).$$

Lean: not yet in Lean.

**Corollary 10.1.17 (the case $K_X^3 = 0$).** Let $X$ be a smooth projective 3-fold with $K_X$ nef and $K_X^3 = 0$. Then $\chi(X, \mathcal{O}_X) \le 0$. If $\chi(X, \mathcal{O}_X) < 0$, then for every $m \ge 2$
$$h^0(X, mK_X) + h^1(X, (1 - m)K_X) \ge (2m - 1)\, |\chi(X, \mathcal{O}_X)|.$$

Lean: not yet in Lean.

The term $h^1(X, (1 - m)K_X) = h^2(X, mK_X)$ is the obstruction: Corollary 10.1.17 gives sections only when it is small, and Example 10.1.18 shows that it need not vanish. For a terminal 3-fold the formula of Proposition 10.1.16 acquires correction terms from the singularities: by Reid's plurigenus formula (Rei87, Section 10), $24 \chi(X, \mathcal{O}_X) = -K_X \cdot c_2(X) + \sum_Q (r_Q - 1/r_Q)$, the sum over the points of the basket of $X$ with indices $r_Q$.

### Proof in words

Abundance for a terminal 3-fold splits by the numerical dimension $\nu = \nu(K_X) \in \{0, 1, 2, 3\}$ and the Kodaira dimension $\kappa \le \nu$. If $\nu = 3$, then $K_X$ is big and the base point free theorem applies. In every other case nonvanishing gives $\kappa \ge 0$. If $\nu = 0$, then $\kappa = 0 = \nu$ and Kawamata's theorem applies. If $\kappa \ge 1$, the Iitaka fibration has fibres of dimension at most 2 with Kodaira dimension $0$, which have good minimal models by abundance for surfaces, and Kawamata's theorem on fibre spaces shows $\kappa = \nu$. The remaining cases, $\kappa = 0$ with $\nu \in \{1, 2\}$, do not occur: Miyaoka excludes $\nu = 1$ and Kawamata excludes $\nu = 2$.

The two inputs that use the dimension are nonvanishing and the exclusion of $\kappa = 0 < \nu$. Both start from Miyaoka's theorem that $\Omega_X$ is generically nef for a minimal variety, so $c_2(X)$ is pseudo-effective against nef classes. If $K_X \cdot c_2(X) > 0$ and $K_X^3 = 0$, then $\chi(O_X) < 0$ and Riemann-Roch produces sections of $mK_X$ or of $H^2(mK_X)$, and Miyaoka controls the second group by a vanishing argument; the case $K_X \cdot c_2(X) = 0$ is a separate analysis in which $X$ is close to an abelian or Calabi-Yau quotient. The log version for lc pairs (Keel, Matsuki and McKernan) runs the 3-fold program of Volume 8 on a dlt model, reduces to the klt case and to the semiampleness of $K + \Delta$ restricted to $\lfloor \Delta \rfloor$, which is abundance in dimension 2 with a gluing argument.

### Examples

**Example 10.1.18 (a genus 2 curve times a K3 surface).** Let $X = C \times S$ with $C$ a curve of genus $2$ and $S$ a K3 surface, with projections $p, q$. Then $K_X = p^* K_C$ is nef and semiample, $K_X^3 = 0$ and $\nu(K_X) = \kappa(X) = 1$. Since $T_X = p^* T_C \oplus q^* T_S$ and $c_1(S) = 0$, the total Chern class is $c(X) = (1 + p^* c_1(C))(1 + q^* c_2(S))$, so $c_2(X) = q^* c_2(S)$ and
$$K_X \cdot c_2(X) = \deg K_C \cdot c_2(S) = 2 \cdot 24 = 48, \qquad \chi(X, \mathcal{O}_X) = -\frac{48}{24} = -2,$$
which agrees with $\chi(\mathcal{O}_C) \chi(\mathcal{O}_S) = (-1) \cdot 2$. Proposition 10.1.16 gives $\chi(mK_X) = 4m - 2$. By the Künneth formula, for $m \ge 2$, $h^0(mK_X) = h^0(C, mK_C) h^0(\mathcal{O}_S) = 2m - 1$, $h^1(mK_X) = h^1(C, mK_C) h^0(\mathcal{O}_S) + h^0(C, mK_C) h^1(\mathcal{O}_S) = 0$, $h^2(mK_X) = h^0(C, mK_C) h^2(\mathcal{O}_S) + h^1(C, mK_C) h^1(\mathcal{O}_S) = 2m - 1$ and $h^3(mK_X) = h^1(C, mK_C) h^2(\mathcal{O}_S) = 0$. So $\chi(mK_X) = 4m - 2$, half of it in $H^2$, and the inequality of Corollary 10.1.17 is an equality.

**Example 10.1.19 (an elliptic curve times a surface of general type).** Let $X = E \times S$ with $E$ an elliptic curve and $S$ a minimal surface of general type. Then $K_X = q^* K_S$ is nef, $\kappa(X) = \nu(K_X) = 2$ and $K_X^3 = 0$. Here $c(X) = q^* c(S)$ because $c(T_E) = 1$, so $c_2(X) = q^* c_2(S)$ and $K_X \cdot c_2(X) = q^*(K_S \cdot c_2(S)) = 0$, a class of degree $3$ pulled back from a surface. So $\chi(\mathcal{O}_X) = 0$ and $\chi(mK_X) = 0$ for every $m$, although $h^0(mK_X) = h^0(S, mK_S)$ grows like $m^2$. Riemann-Roch sees nothing, and this is the case in which Kawamata's fibre space argument is needed.

**Example 10.1.20 (an Enriques surface times an elliptic curve).** Let $X = E \times T$ with $T$ an Enriques surface. Then $K_X = q^* K_T$ is numerically trivial but not trivial, $2K_X \sim 0$, and $\kappa = \nu = 0$. The Kodaira dimension is computed by $h^0(mK_X) = h^0(T, mK_T)$, which is $1$ for $m$ even and $0$ for $m$ odd, and $K_X$ is semiample because $2K_X$ is.

### Proof

*Theorems 10.1.11 to 10.1.14.* Theorem 10.1.11 is Miy87, Theorem 1.1 and its corollaries for minimal varieties smooth in codimension 2, applied to terminal 3-folds. Theorem 10.1.12 is Miy88a, the main theorem, for minimal 3-folds with terminal singularities. Theorem 10.1.13 is Kaw85b: the general fibre $F$ of the Iitaka fibration of a resolution of $X$ is a curve or a surface with $\kappa(F) = 0$, so $F$ has a good minimal model by Theorem 2.5.22, and Kawamata shows that then $X$ has a good minimal model, so $\kappa(X) = \nu(K_X)$, and semiampleness follows from Theorem 10.1.5. In Theorem 10.1.14, the case $\nu = 1$ is Miy88b and the case $\nu = 2$ is Kaw92b. These proofs are not reproduced; Kol92 collects them.

*Proposition 10.1.16.* By Hirzebruch-Riemann-Roch (Ful98, Corollary 15.2.1) a divisor $D$ on a smooth projective 3-fold satisfies
$$\chi(\mathcal{O}_X(D)) = \frac{D^3}{6} - \frac{D^2 \cdot K_X}{4} + \frac{D \cdot (K_X^2 + c_2(X))}{12} + \chi(\mathcal{O}_X), \qquad \chi(\mathcal{O}_X) = -\frac{K_X \cdot c_2(X)}{24},$$
the second formula being the degree 3 part of the Todd class, $\operatorname{td}_3 = c_1 c_2 / 24$, with $c_1 = -K_X$. Put $D = mK_X$. The terms in $K_X^3$ are $\big(\frac{m^3}{6} - \frac{m^2}{4} + \frac{m}{12}\big) K_X^3 = \frac{2m^3 - 3m^2 + m}{12} K_X^3 = \frac{m(m-1)(2m-1)}{12} K_X^3$. The remaining term is $\frac{m}{12} K_X \cdot c_2(X) = -2m\, \chi(\mathcal{O}_X)$, and adding $\chi(\mathcal{O}_X)$ gives $(1 - 2m)\chi(\mathcal{O}_X)$.

*Corollary 10.1.17.* A smooth 3-fold is terminal, so Theorem 10.1.11 gives $K_X \cdot c_2(X) \ge 0$, and $\chi(\mathcal{O}_X) \le 0$ by Proposition 10.1.16. Suppose $\chi(\mathcal{O}_X) < 0$. Then $K_X \cdot c_2(X) > 0$, so $K_X \not\equiv 0$, and by Lemma 10.1.3 $K_X \cdot H^2 > 0$ for an ample $H$. For $m \ge 2$ the divisor $(1 - m)K_X$ has $(1 - m) K_X \cdot H^2 < 0$, so it is not linearly equivalent to an effective divisor, and $h^3(mK_X) = h^0((1 - m)K_X) = 0$ by Serre duality. Serre duality also gives $h^2(mK_X) = h^1((1 - m)K_X)$. With $K_X^3 = 0$, Proposition 10.1.16 gives
$$h^0(mK_X) - h^1(mK_X) + h^1((1 - m)K_X) = \chi(mK_X) = (2m - 1)\, |\chi(\mathcal{O}_X)|,$$
and dropping $-h^1(mK_X) \le 0$ gives the inequality.

*Theorem 10.1.15.* Consider first the case in which $\Delta = 0$ and $X$ has terminal singularities, and put $\nu = \nu(K_X)$. If $\nu = 3$, then $K_X$ is nef and big and $X$ is klt, so $K_X$ is semiample by Corollary 7.2.5. Let $\nu \le 2$. By Theorem 10.1.12, $\kappa(X) \ge 0$. If $\nu = 0$, then Proposition 10.1.4 gives $\kappa(X) \le 0$, so $\kappa(X) = 0 = \nu$, and $K_X$ is semiample by Theorem 10.1.5. If $\nu \in \{1, 2\}$, then $\kappa(X) \ge 1$ by Theorem 10.1.14, and $K_X$ is semiample by Theorem 10.1.13.

Next let $X$ be klt with $\Delta = 0$. The 3-fold program (Theorem 8.5.3 with Theorem 8.5.4) gives a $\mathbb{Q}$-factorial terminal model $\pi \colon Y \to X$ with $K_Y + E_Y = \pi^* K_X$ for an effective $\pi$-exceptional $E_Y$ supported on the exceptional divisors of discrepancy in $(-1, 0)$. If $X$ is canonical, $E_Y = 0$, the divisor $K_Y = \pi^* K_X$ is nef, and the terminal case gives that $\pi^* K_X$ is semiample, hence $K_X$ is, because $\pi_* \mathcal{O}_Y = \mathcal{O}_X$ and $H^0(Y, m\pi^* K_X) = H^0(X, mK_X)$ for $m$ with $mK_X$ Cartier. For klt pairs with $\Delta \ne 0$ and for lc pairs the reduction to the terminal case is the work of KMM94: they run a $(K + \Delta)$-program on a $\mathbb{Q}$-factorial dlt model, prove the log forms of Theorems 10.1.12 to 10.1.14 for pairs, and prove that $K + \Delta$ is semiample on the lc centres by abundance for surfaces and curves (Theorem 10.1.6) with a gluing argument. That reduction is not reproduced. Its output is Theorem 10.1.15 as stated, with $\Delta$ a $\mathbb{Q}$-divisor (KMM94, Theorem 1.1).

### Exercises

1. (A) Check the formula of Proposition 10.1.16 for $X = \mathbb{P}^3$ and $m = -1, 0, 1, 2$, using $K_X = -4H$, $c_2(X) = 6H^2$ and $\chi(\mathcal{O}_X) = 1$.
2. (A) Let $X = E_1 \times E_2 \times E_3$ be a product of elliptic curves. Compute $K_X \cdot c_2(X)$ and $\chi(\mathcal{O}_X)$, and check Proposition 10.1.16.
3. (B) Let $X = C \times S$ with $C$ of genus $g \ge 2$ and $S$ an abelian surface. Compute $\chi(mK_X)$ and every $h^i(mK_X)$, and decide when the inequality of Corollary 10.1.17 is strict.
4. (B) Let $X \subset \mathbb{P}^4$ be a smooth quintic 3-fold. Show that $c_2(X) = 10 H^2$ and compute $c_2(X) \cdot H = 50$, which is positive as Theorem 10.1.11 requires.
5. (B) Let $X = C_1 \times C_2 \times C_3$ with $C_i$ of genus $g_i \ge 2$. Compute $K_X^3$, $K_X \cdot c_2(X)$ and $\chi(\mathcal{O}_X)$, and check $(3c_2 - c_1^2) \cdot K_X \ge 0$.
6. (C) Let $X$ be a terminal 3-fold with $K_X$ nef whose basket is a single $\frac{1}{2}(1,1,1)$ point. Use Reid's formula $24\chi(\mathcal{O}_X) = -K_X \cdot c_2(X) + \sum_Q (r_Q - 1/r_Q)$ to show that $K_X \cdot c_2(X) = \frac{3}{2} - 24\chi(\mathcal{O}_X)$ is not an integer, and deduce that the formula $\chi(\mathcal{O}_X) = -K_X \cdot c_2(X)/24$ of Proposition 10.1.16 fails for $X$.

### Lean

Theorem 10.1.15 is `MinimalModel.ThreefoldAbundance`, a statement without proof, with the hypothesis that the boundary has rational coefficients, as in the theorem above. The other results of this section are not in the library.

### Notes and history

Miyaoka proved the generic semipositivity of the cotangent sheaf of a minimal variety and the inequality $3c_2 \ge c_1^2$ for minimal 3-folds (Miy87), then nonvanishing for minimal 3-folds (Miy88a) and the case $\nu = 1$ (Miy88b); Kawamata proved the reduction for $\kappa \ge 1$ in Kaw85b and finished the case $\nu = 2$ (Kaw92b). Keel, Matsuki and McKernan proved the log version (KMM94), and the chapters on abundance in Kol92, written by several authors, give the whole proof. The case of real coefficients follows from the rational case by the polytope of Shokurov, as in Volume 9. In positive characteristic, abundance for 3-folds is known in many cases through the work of Das, Waldron, Hacon and Xu, which is not treated here.
