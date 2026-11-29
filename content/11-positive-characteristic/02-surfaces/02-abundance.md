---
title: Abundance for surfaces in characteristic p
nodes: []
sources: [Tan14, BM77, Kle66, SGA6, Kee99]
reads_with: [Tan14:main, BM77:main]
requires: [P5.10, P5.11, 2.5, 10.1]
level: advanced
kind: theorem
status: drafted
drafted_by: writer@claude-opus-5-5
reviewed_by: []
---
## Abundance for surfaces in characteristic p

### Statement

Let $k$ be an algebraically closed field of characteristic $p > 0$. Abundance for surfaces over $\mathbb{C}$ is Theorem 2.5.22. Its proof in Volume 2 uses the classification of surfaces and, for the case of Kodaira dimension $1$, Kodaira's canonical bundle formula. In characteristic $p$ the classification has new classes of surfaces, and the canonical bundle formula has a new term. The theorem is still true.

**Theorem 11.2.12 (abundance for lc surfaces; Tanaka; cited).** Let $(X, \Delta)$ be a projective lc surface pair over $k$, with $\Delta$ a $\mathbb{Q}$-divisor, such that $K_X + \Delta$ is nef. Then $K_X + \Delta$ is semiample (Tan14).

Lean: not yet in Lean.

**Theorem 11.2.13 (minimal surfaces in characteristic $p$; Mumford, Bombieri and Mumford; cited).** Let $S$ be a smooth projective surface over $k$ with $K_S$ nef. Then $K_S$ is semiample. More precisely:

1. if $\kappa(S) = 0$, then $K_S \equiv 0$ and $12 K_S \sim 0$, and $S$ is an abelian surface, a K3 surface, an Enriques surface, a hyperelliptic surface or a quasi-hyperelliptic surface;
2. if $\kappa(S) = 1$, then for $m$ large and divisible, $|mK_S|$ defines a fibration $f \colon S \to B$ onto a curve whose general fibre is a smooth elliptic curve or, only when $p \in \{2, 3\}$, a rational curve with one cusp;
3. if $\kappa(S) = 2$, then $|mK_S|$ is base point free for $m$ large and defines the morphism to the canonical model.

Lean: not yet in Lean.

The fibrations of part 2 are *elliptic* and *quasi-elliptic*. Quasi-elliptic fibrations are the subject of Section 3. Quasi-hyperelliptic surfaces are quotients of a product of an elliptic curve and a cuspidal rational curve, and they exist only in characteristic $2$ and $3$.

**Theorem 11.2.14 (the canonical bundle formula in characteristic $p$; Bombieri and Mumford; cited).** Let $f \colon S \to B$ be a relatively minimal elliptic or quasi-elliptic fibration of a smooth projective surface onto a smooth projective curve, with multiple fibres $m_i F_i$. Then $R^1 f_* \mathcal{O}_S \cong \mathcal{L} \oplus \mathcal{T}$ with $\mathcal{L}$ a line bundle and $\mathcal{T}$ a torsion sheaf, and
$$\omega_S \cong f^*(\omega_B \otimes \mathcal{L}^{-1}) \otimes \mathcal{O}_S\Bigl(\sum_i a_i F_i\Bigr), \qquad \deg \mathcal{L}^{-1} = \chi(\mathcal{O}_S) + \operatorname{length} \mathcal{T},$$
with $0 \leq a_i \leq m_i - 1$. The multiple fibres over the support of $\mathcal{T}$ are called *wild*. For a fibre that is not wild, $a_i = m_i - 1$ (BM77).

Lean: not yet in Lean.

In characteristic $0$, $\mathcal{T} = 0$ and every $a_i = m_i - 1$, and the formula is Theorem 2.5.6. Over $\overline{\mathbb{F}}_p$ two parts of abundance are true for every nef divisor.

**Lemma 11.2.15 (numerically trivial line bundles over $\overline{\mathbb{F}}_p$).** Let $X$ be a proper scheme over $\overline{\mathbb{F}}_p$ and $L$ a numerically trivial line bundle on $X$. Then $L$ is torsion.

Lean: not yet in Lean.

**Proposition 11.2.16 (nef divisors of numerical dimension $0$ or $2$ over $\overline{\mathbb{F}}_p$).** Let $X$ be a normal projective surface over $\overline{\mathbb{F}}_p$ and $D$ a nef $\mathbb{Q}$-Weil divisor on $X$. If $D \equiv 0$ or $D^2 > 0$, then $D$ is semiample.

Lean: not yet in Lean.

In particular, for every effective $\mathbb{Q}$-divisor $\Delta$, with any coefficients and any singularities of $X$, the divisor $K_X + \Delta$ is semiample if it is nef and $\nu(K_X + \Delta) \neq 1$. Over $\mathbb{C}$ this is false for $\nu = 0$ (Exercise 5) and for $\nu = 2$ (Example 11.2.10). The case $\nu = 1$ needs the lc hypothesis and Theorem 11.2.12.

### Proof in words

Theorem 11.2.13 is the Enriques classification in characteristic $p$. Mumford and Bombieri replace the Hodge theory of the complex case by the Picard scheme and by a study of the fibrations. Theorem 11.2.14 comes from relative duality for $f$. The torsion sheaf $\mathcal{T}$ measures the failure of $h^0(F, \mathcal{O}_F)$ to be constant on the fibres, which can happen in characteristic $p$ on a multiple fibre.

Tanaka reduces Theorem 11.2.12 to these results. Run the program of Theorem 11.2.4 and pass to the minimal resolution. If $K_X + \Delta$ is big, then the curves on which it has degree $0$ have a negative definite intersection matrix and are contracted by Theorem 11.2.3, and $K_X + \Delta$ is the pullback of an ample divisor. If $\nu = 0$, then the case $\Delta = 0$ with canonical singularities is Theorem 11.2.13, part 1. Otherwise the minimal resolution has $K$ not pseudo-effective, so it is a ruled surface, and the torsion is checked on the base of the ruling. If $\nu = 1$, a Riemann-Roch computation gives $\kappa \geq 1$, and the Iitaka fibration is a fibration onto a curve on whose general fibre $K_X + \Delta$ is trivial.

Lemma 11.2.15 extends Lemma 11.2.5 to all dimensions. The numerically trivial line bundles are the points of a group scheme of finite type, and a group scheme of finite type over a finite field has finitely many points over that field. Proposition 11.2.16 follows from Lemma 11.2.15 for $\nu = 0$ and from Corollary 11.2.7 for $\nu = 2$, once $D$ is $\mathbb{Q}$-Cartier by Proposition 11.2.8.

### Examples

**Example 11.2.17 (Example 2.5.28 over $\overline{\mathbb{F}}_p$).** Let $C \subset \mathbb{P}^2$ be a smooth cubic over $\overline{\mathbb{F}}_p$, let $X = X_9$ be the blow-up of nine distinct points of $C$ as in Example P5.10.26, and let $\tilde C \cong C$ be the strict transform. Then $K_X = -\tilde C$, $\tilde C^2 = 0$, and $N = \mathcal{O}_{\tilde C}(\tilde C)$ has degree $0$. By Lemma 11.2.5, $N$ has finite order $m \geq 1$. For $1 \leq j < m$, the exact sequence
$$0 \to \mathcal{O}_X((j - 1)\tilde C) \to \mathcal{O}_X(j \tilde C) \to N^{\otimes j} \to 0$$
and $H^0(N^{\otimes j}) = 0$ give $h^0(j \tilde C) = 1$ by induction. By Riemann-Roch, $\chi(\mathcal{O}_X(j \tilde C)) = 1 + \frac12 j\tilde C \cdot (j \tilde C - K_X) = 1$. Also $h^2(j \tilde C) = h^0(-(j + 1)\tilde C) = 0$, so $h^1(j \tilde C) = 0$ for $0 \leq j < m$. For $j = m$ the sequence has $N^{\otimes m} \cong \mathcal{O}_{\tilde C}$, and $H^1(\mathcal{O}_X((m - 1)\tilde C)) = 0$ gives a surjection $H^0(\mathcal{O}_X(m\tilde C)) \to H^0(\mathcal{O}_{\tilde C}) = k$. So $h^0(m \tilde C) = 2$. A section that does not vanish on $\tilde C$ gives a divisor $G \in |m\tilde C|$ without common component with $\tilde C$, and $G \cdot \tilde C = 0$, so $G \cap \tilde C = \emptyset$. So the pencil $|m \tilde C|$ has no base points. It defines an elliptic fibration $X \to \mathbb{P}^1$ with $m \tilde C$ as a fibre.

For $t > 1$ the pair $(X, t \tilde C)$ is not lc, and $K_X + t \tilde C \sim (t - 1)\tilde C$ is nef with $\nu = 1$. Over $\overline{\mathbb{F}}_p$ it is semiample, by the computation above. Over $\mathbb{C}$, for points with $N$ of infinite order, it is not semiample, by Example 2.5.28. Proposition 11.2.16 does not cover this case, since $\nu = 1$. The semiampleness here comes from the special surface.

**Example 11.2.18 (Enriques surfaces in characteristic $2$).** In characteristic $2$ an Enriques surface $S$, a minimal surface with $K_S \equiv 0$ and $b_2(S) = 10$, has one of three types (BM77 and the third paper of the series). A *classical* surface has $h^1(\mathcal{O}_S) = 0$ and $K_S \not\sim 0$, $2K_S \sim 0$, as over $\mathbb{C}$. A *singular* or a *supersingular* surface has $h^1(\mathcal{O}_S) = 1$ and $K_S \sim 0$, and its Picard scheme has a connected component of the identity isomorphic to $\mu_2$ or to $\alpha_2$. In the last two cases $b_1(S) = 0$ and $h^1(\mathcal{O}_S) = 1$, so the complex relation $h^1(\mathcal{O}) = \frac12 b_1$ fails. In all three cases $K_S$ is torsion, as Theorem 11.2.13 says.

**Example 11.2.19 (fibrations with a section).** Let $f \colon S \to \mathbb{P}^1$ be a relatively minimal elliptic or quasi-elliptic fibration with a section $\sigma$, and let $n = \chi(\mathcal{O}_S)$. A fibre $mF$ has $1 = \sigma \cdot mF = m (\sigma \cdot F)$, so $m = 1$ and there are no multiple fibres. Wild fibres are multiple, so $\mathcal{T} = 0$, and Theorem 11.2.14 gives
$$K_S \sim f^*(K_{\mathbb{P}^1}) + n F \sim (n - 2) F,$$
with $F$ a fibre. So $K_S$ is semiample, and $\kappa(S) = -\infty$, $0$ or $1$ when $n = 1$, $n = 2$ or $n \geq 3$. The rational quasi-elliptic surface of Section 3 has $n = 1$ and $K_X = -F$.

### Proof

*Lemma 11.2.15.* For a proper scheme $X$ over a field $k$, the Picard functor is represented by a group scheme $\operatorname{Pic}_{X/k}$, locally of finite type. The subgroup $\operatorname{Pic}^\tau_{X/k}$ of classes some multiple of which is algebraically equivalent to $0$ is an open and closed subgroup scheme of finite type, and a line bundle is numerically trivial exactly when its class lies in $\operatorname{Pic}^\tau$ (Kle66; SGA6, Exposé XIII). Now let $k = \overline{\mathbb{F}}_p$. The scheme $X$ and the line bundle $L$ are defined over a finite field $\mathbb{F}_q$: there are $X_0$ and $L_0$ over $\mathbb{F}_q$ with $X = X_0 \otimes \overline{\mathbb{F}}_p$ and $L$ the pullback of $L_0$. The line bundle $L_0$ is numerically trivial on $X_0$, because degrees do not change under field extension. So its class lies in $\operatorname{Pic}^\tau_{X_0 / \mathbb{F}_q}(\mathbb{F}_q)$, a finite group, since a scheme of finite type over a finite field has finitely many rational points. The map $\operatorname{Pic}(X_0) \to \operatorname{Pic}_{X_0 / \mathbb{F}_q}(\mathbb{F}_q)$ is injective, so $L_0$ is torsion in $\operatorname{Pic}(X_0)$, and $L$ is torsion. $\square$

*Proposition 11.2.16.* By Proposition 11.2.8, $mD$ is Cartier for some $m \geq 1$, and $D$ is semiample if $mD$ is. If $D \equiv 0$, then $\mathcal{O}_X(mD)$ is numerically trivial, so torsion by Lemma 11.2.15, and a torsion line bundle is semiample. If $D^2 > 0$, then $mD$ is nef and big, so semiample by Corollary 11.2.7. $\square$

### Exercises

1. (A) Let $E$ be an elliptic curve and $C$ a smooth projective curve of genus $g \geq 2$ over $k$. Compute $K_{E \times C}$, check that it is semiample, and identify the fibration of Theorem 11.2.13, part 2.
2. (A) In Example 11.2.19 compute the plurigenera $P_m(S) = h^0(mK_S)$ for all $m \geq 1$ and $n \geq 1$.
3. (B) Prove Proposition 11.2.16 for a smooth projective curve in place of $X$ directly, with the Jacobian.
4. (B) In Example 11.2.17 let $f \colon X \to \mathbb{P}^1$ be the fibration defined by $|m\tilde C|$. Use Theorem 11.2.14 and $K_X = -\tilde C$ to show that $\mathcal{T} = 0$ and that the multiple fibre $m \tilde C$ has $a = m - 1$, so it is not wild.
5. (B) Let $E$ be an elliptic curve over $\mathbb{C}$, $N$ a line bundle of degree $0$ and infinite order on $E$, and $X = \mathbb{P}_E(\mathcal{O}_E \oplus N)$, with disjoint sections $C_0$ and $C_1$. Show that $K_X + C_0 + C_1 \sim 0$, and that $K_X + 2C_0$ is numerically trivial and not torsion, so not semiample.
6. (C) Let $E_0$ be an elliptic curve over $\overline{\mathbb{F}}_p$ with origin $O$, let $K = \overline{\mathbb{F}}_p(E_0)$ and $E = E_0 \otimes K$. Show that the generic point of $E_0$ defines a point $P \in E(K)$ of infinite order, so that $\mathcal{O}_E(P - O)$ is numerically trivial and not torsion. Find the step of the proof of Lemma 11.2.15 that fails over $K$.

### Lean

None of the statements of this section is in Lean.

### Notes and history

Mumford began the Enriques classification in characteristic $p$, and Bombieri and Mumford completed it, with the canonical bundle formula of Theorem 11.2.14 and the classification of Enriques surfaces in characteristic $2$ (BM77 and the other papers of the series). Wild fibres and the torsion sheaf $\mathcal{T}$ have no analogue over $\mathbb{C}$. Kleiman's numerical theory of ampleness and the finiteness of $\operatorname{Pic}^\tau$ (Kle66, SGA6) give Lemma 11.2.15. Tanaka proved abundance for lc surfaces in characteristic $p$, and the statements over $\overline{\mathbb{F}}_p$ without singularity hypotheses (Tan14). The 3-fold program of Chapter 3 uses abundance on the plt centre of a flip, over an affine base.
