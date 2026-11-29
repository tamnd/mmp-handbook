---
title: Base point freeness for 3-folds in characteristic p > 5
nodes: []
sources: [CTX15, BW17, Kee99, HX15, Tan18]
reads_with: [CTX15:main, Kee99:main]
requires: [7.2, 7.4, 8.5]
level: advanced
kind: theorem
status: drafted
drafted_by: writer@claude-opus-5-5
reviewed_by: []
---
## Base point freeness for 3-folds in characteristic p > 5

### Statement

Let $k$ be an algebraically closed field of characteristic $p > 0$. Over $\mathbb{C}$ the base point free theorem 7.2.1 comes from Kawamata-Viehweg vanishing and the non-vanishing theorem, and it gives the contraction theorem, Corollary 7.2.4. In characteristic $p$ the vanishing theorem fails, and the replacement is Keel's theorem 11.2.6: semiampleness of a nef line bundle can be checked on its exceptional locus.

**Theorem 11.3.20 (Cascini, Tanaka and Xu; cited).** Let $p > 5$ and let $(X, \Delta)$ be a projective klt 3-fold pair over $k$. Let $L$ be a nef Cartier divisor on $X$ such that $L - (K_X + \Delta)$ is nef and big. If $L$ is big, then $L$ is semiample (CTX15).

Lean: not yet in Lean.

**Theorem 11.3.21 (Birkar and Waldron; cited).** In Theorem 11.3.20 the hypothesis that $L$ is big can be removed: if $p > 5$, $(X, \Delta)$ is a projective klt 3-fold pair, $L$ is a nef Cartier divisor and $L - (K_X + \Delta)$ is nef and big, then $L$ is semiample (BW17).

Lean: not yet in Lean.

**Corollary 11.3.22 (the contraction theorem for klt 3-folds).** Let $p > 5$, let $(X, \Delta)$ be a projective klt 3-fold pair, and let $R$ be a $(K_X + \Delta)$-negative extremal ray of $\overline{NE}(X)$. Then there is a contraction $\varphi_R \colon X \to Z$ onto a normal projective variety, with $\varphi_{R*} \mathcal{O}_X = \mathcal{O}_Z$, such that a curve $C$ is contracted by $\varphi_R$ exactly when $[C] \in R$.

Lean: not yet in Lean.

**Lemma 11.3.23 (the exceptional locus of a nef and big line bundle).** Let $X$ be a projective variety over a field and $L$ a nef and big line bundle on $X$. Let $mL \sim A + G$ with $m \geq 1$, $A$ ample and $G$ effective. Then every integral subscheme $V$ of positive dimension with $L^{\dim V} \cdot V = 0$ lies in $\operatorname{Supp} G$. In particular $E(L) \neq X$.

Lean: not yet in Lean.

**Proposition 11.3.24 (Keel's theorem over $\overline{\mathbb{F}}_p$).** Let $X$ be a projective scheme over $\overline{\mathbb{F}}_p$ and $L$ a nef line bundle on $X$ such that $L|_{E(L)}$ is numerically trivial. Then $L$ is semiample.

Lean: not yet in Lean.

This holds in every dimension and for every $p$, with no hypothesis on the singularities. It gives Corollary 11.2.7 for surfaces.

### Proof in words

Corollary 11.3.22 is the argument of Corollary 7.2.4. A supporting divisor of the ray, plus a small multiple of $-(K_X + \Delta)$, is ample, so Theorem 11.3.21 applies to a multiple of the supporting divisor.

The proof of Theorem 11.3.20 is long, and the following is an outline. By Keel's theorem 11.2.6 it suffices to prove that $L|_{E(L)}$ is semiample. By Lemma 11.3.23, $E(L)$ is a proper closed subset, of dimension at most $2$. Since $L - (K_X + \Delta)$ is big, the components of $E(L)$ can be made into log canonical centres of a perturbed pair $(X, \Delta')$ with $L - (K_X + \Delta')$ still ample. A dlt modification and the 3-fold program of Section 2 make the surface components normal, by Theorem 11.3.5, and adjunction gives on each normalized surface component $S$ a pair $(S, \Delta_S)$ with $L|_S - (K_S + \Delta_S)$ nef and big. The base point free theorem for surfaces, which holds in every characteristic by Tanaka's work (Tan18), shows that $L|_S$ is semiample. The curve components are treated in the same way. The last step glues the semiample line bundles on the normalized components to a semiample line bundle on $E(L)$. In characteristic $p$ this gluing is possible because a finite universal homeomorphism is dominated by a power of the Frobenius, and Keel's results on pushouts in positive characteristic apply (Kee99). The bound $p > 5$ enters through Theorem 11.3.5 and the 3-fold program.

Birkar and Waldron remove the bigness of $L$. If $L$ is not big, then $E(L) = X$, and Keel's theorem says nothing. They use the program to reduce to a Mori fibre space or to an Iitaka type fibration, and prove semiampleness on the fibres.

Proposition 11.3.24 is Keel's theorem combined with Lemma 11.2.15. A numerically trivial line bundle over $\overline{\mathbb{F}}_p$ is torsion, so semiample.

### Examples

**Example 11.3.25 (Zariski's example times a line).** Let $Y$ be the surface of Example 11.2.10, the blow-up of $\mathbb{P}^2$ at twelve points of a smooth cubic, with $L_Y = 4H - \sum_i E_i$ and the elliptic curve $C' \subset Y$. Let $X = Y \times \mathbb{P}^1$ and $L = \mathrm{pr}_1^* L_Y \otimes \mathrm{pr}_2^* \mathcal{O}(1)$. Then $L$ is nef and $L^3 = 3 L_Y^2 = 3(16 - 12) = 12 > 0$, so $L$ is big. The surface $E = C' \times \mathbb{P}^1$ has $L^2 \cdot E = 2 (L_Y \cdot C') = 0$, so $E \subseteq E(L)$, and $L|_E = N \boxtimes \mathcal{O}(1)$ with $N = L_Y|_{C'}$ of degree $0$. The line bundle $L|_E$ is not numerically trivial, so Proposition 11.3.24 does not apply, but Theorem 11.2.6 does. Over $\overline{\mathbb{F}}_p$, $N$ has finite order $a$ by Lemma 11.2.5, and $(L|_E)^{\otimes a} = \mathcal{O} \boxtimes \mathcal{O}(a)$ is generated by global sections. A curve $\Gamma$ with $L \cdot \Gamma = 0$ satisfies $L_Y \cdot \mathrm{pr}_{1*} \Gamma = 0$ and has degree $0$ over $\mathbb{P}^1$, so it lies in $E$. So $E(L) = E$, $L|_{E(L)}$ is semiample, and $L$ is semiample. Over $\mathbb{C}$, with $N$ of infinite order, $H^0(E, N^{\otimes m} \boxtimes \mathcal{O}(m)) = H^0(C', N^{\otimes m}) \otimes H^0(\mathcal{O}(m)) = 0$ for every $m \geq 1$, so $L|_E$ and $L$ are not semiample. The base point free theorem does not apply over $\mathbb{C}$, because $aL - K_X$ is negative on $C' \times \{ t \}$ for every $a$.

**Example 11.3.26 (numerical dimension $0$).** Let $(X, \Delta)$ be a projective pair over $\overline{\mathbb{F}}_p$ with $K_X + \Delta \equiv 0$ and $r(K_X + \Delta)$ Cartier. Then $r(K_X + \Delta)$ is torsion by Lemma 11.2.15, so semiample, for every $p$ and every singularity. For example, an abelian 3-fold $A$ over $\overline{\mathbb{F}}_p$ has $\operatorname{Pic}^0(A) = \hat A(\overline{\mathbb{F}}_p)$, a torsion group, and every numerically trivial divisor on $A$ is torsion. Over $\mathbb{C}$, $\hat A(\mathbb{C})$ has points of infinite order. Over $\mathbb{C}$ abundance for numerical dimension $0$ is a deep theorem of Nakayama and Gongyo. Over $\overline{\mathbb{F}}_p$ it is this one line.

**Example 11.3.27 (a contraction of fibre type).** Let $X = \mathbb{P}^1 \times \mathbb{P}^2$ with $\Delta = 0$ and $L = \mathrm{pr}_2^* \mathcal{O}(1)$. Then $L - K_X = \mathcal{O}(2) \boxtimes \mathcal{O}(4)$ is ample, and $L$ is nef and not big, with $E(L) = X$. Theorem 11.3.20 does not apply, Theorem 11.3.21 does, and the contraction defined by $L$ is the Mori fibre space $\mathrm{pr}_2 \colon X \to \mathbb{P}^2$. Here $L$ is visibly semiample. The content of Theorem 11.3.21 is that the same holds for every $(K_X + \Delta)$-negative extremal ray of fibre type on a klt 3-fold, where the contraction is not known in advance. This is the case needed for Theorem 11.3.12.

### Proof

*Corollary 11.3.22.* By Theorem 11.3.13 the cone $\overline{NE}(X)$ is rational polyhedral near $R$ in the half-space where $K_X + \Delta$ is negative. As in Corollary 7.4.7, this gives a nef Cartier divisor $L$ with $L^\perp \cap \overline{NE}(X) = R$. Take a slice of $\overline{NE}(X)$ by an ample class. On the compact set of classes $z$ in the slice with $L \cdot z \leq \varepsilon$ for small $\varepsilon > 0$, the divisor $-(K_X + \Delta)$ is positive, because it is positive on $R$. On the rest of the slice, $L$ is bounded below by $\varepsilon$. So for $a$ large, $aL - (K_X + \Delta)$ is positive on the slice, and it is ample by Kleiman's criterion. By Theorem 11.3.21 applied to $aL$, the divisor $aL$ is semiample. Let $\varphi_R \colon X \to Z$ be the Stein factorization of the morphism defined by a base point free multiple of $aL$. Then $\varphi_{R*} \mathcal{O}_X = \mathcal{O}_Z$, $Z$ is normal, and a curve $C$ is contracted exactly when $L \cdot C = 0$, that is, when $[C] \in R$. $\square$

*Lemma 11.3.23.* Let $V$ be an integral subscheme of dimension $d \geq 1$ not contained in $\operatorname{Supp} G$. Then $G|_V$ is an effective Cartier divisor on $V$. For $1 \leq j \leq d$,
$$m \, L^j \cdot A^{d - j} \cdot V = L^{j - 1} \cdot A^{d - j + 1} \cdot V + L^{j - 1} \cdot A^{d - j} \cdot G|_V \geq L^{j - 1} \cdot A^{d - j + 1} \cdot V,$$
because the intersection of the nef classes $L$ and $A$ with the effective cycle $G|_V$ is nonnegative. By induction on $j$, starting from $A^d \cdot V > 0$, this gives $L^d \cdot V \geq m^{-d} A^d \cdot V > 0$. So $V$ is not in $E(L)$. Since $L$ is big, $L^{\dim X} > 0$, so $X$ is not in $E(L)$. $\square$

*Proposition 11.3.24.* The restriction $L|_{E(L)}$ is a numerically trivial line bundle on the projective scheme $E(L)$ over $\overline{\mathbb{F}}_p$. By Lemma 11.2.15 it is torsion, so some power of it is trivial and generated by global sections. So $L|_{E(L)}$ is semiample, and $L$ is semiample by Theorem 11.2.6. $\square$

### Exercises

1. (A) In Example 11.3.25 compute $L^2 \cdot (Y \times \{ t \})$ and $L^2 \cdot (\Gamma \times \mathbb{P}^1)$ for a curve $\Gamma \subset Y$, and show that $E = C' \times \mathbb{P}^1$ is the only surface in $E(L)$.
2. (A) Let $X$ be the blow-up of $\mathbb{P}^3$ at a point with exceptional divisor $E$, and let $L$ be the pullback of $\mathcal{O}(1)$. Show that $E(L) = E$ and that $L|_E$ is trivial.
3. (B) Prove Lemma 11.3.23 for a surface $X$ directly with the Hodge index theorem, and show that the curves in $E(L)$ have a negative definite intersection matrix.
4. (B) In Corollary 11.3.22 let $R$ be the ray of a line in the exceptional divisor of Exercise 2. Find $L$ and $a$, and check that $\varphi_R$ is the blow-down.
5. (B) Show that Proposition 11.3.24 is false over $\mathbb{C}$ for $X = E \times \mathbb{P}^1$ with $E$ an elliptic curve and $L$ the pullback of a non-torsion line bundle of degree $0$ on $E$.
6. (C) Let $X$ be a projective 3-fold over $\overline{\mathbb{F}}_p$ and $L$ a nef and big line bundle such that $E(L)$ is a smooth surface $S$ and $L|_S$ is nef of numerical dimension $1$. Show that Theorem 11.2.6 reduces the semiampleness of $L$ to the semiampleness of a nef line bundle on $S$ with $(L|_S)^2 = 0$, and give an example where this holds and one where you cannot decide it with the results of Chapter 2.

### Lean

None of the statements of this section is in Lean.

### Notes and history

Keel proved Theorem 11.2.6 and its consequences over $\overline{\mathbb{F}}_p$, and he showed that the theorem fails in characteristic $0$ (Kee99). Cascini, Tanaka and Xu proved the base point free theorem for big line bundles on klt 3-folds in characteristic $p > 5$, with Keel's theorem as the main tool and the 3-fold program of Hacon and Xu for the normality of the components of the exceptional locus (CTX15). Birkar and Waldron removed the bigness of $L$, which is needed for contractions of fibre type (BW17). Tanaka proved the base point free theorem for surfaces in every characteristic (Tan18). Over $\overline{\mathbb{F}}_p$ more is known than over other fields of characteristic $p$, because of Lemma 11.2.15.
