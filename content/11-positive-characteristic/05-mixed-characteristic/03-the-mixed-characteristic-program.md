---
title: The mixed characteristic program
nodes: []
sources: [BMP23, TY23, Bha20, HX15, Liu02, KM98]
reads_with: []
requires: [7.5, 8.5, 9.2, P5.6]
level: advanced
kind: theorem
status: drafted
drafted_by: writer@claude-opus-5-5
reviewed_by: []
---
## The mixed characteristic program

### Statement

This section states the theorem of Bhatt, Ma, Patakfalvi, Schwede, Tucker, Waldron and Witaszek: the minimal model program for 3-dimensional pairs over a mixed characteristic base, with residue characteristics larger than $5$. The proof follows the characteristic $p > 5$ proof of the chapter before the previous one, with the inputs of the two previous sections in place of the Frobenius, and it is given here as an outline only. A worked example computes the first step of the program for an arithmetic 3-fold over $\mathbb{Z}_p$.

A *3-dimensional pair over $R$* is a pair $(X, \Delta)$ with $X$ a normal integral scheme of dimension $3$, projective over $\operatorname{Spec} R$, and $\Delta$ an effective $\mathbb{Q}$-divisor. Canonical divisors are defined through the dualizing complex of $R$, so that for $X$ smooth over a regular $R$ of dimension $1$, $K_X$ is the divisor of $\det \Omega_{X/R}$.

**Theorem 11.5.18 (Bhatt, Ma, Patakfalvi, Schwede, Tucker, Waldron and Witaszek, black box).** Let $R$ be an excellent noetherian domain of finite Krull dimension with a dualizing complex, such that every closed point of $\operatorname{Spec} R$ has residue characteristic $p > 5$. Let $(X, \Delta)$ be a 3-dimensional $\mathbb{Q}$-factorial dlt pair over $R$, projective over $\operatorname{Spec} R$, whose image in $\operatorname{Spec} R$ has positive dimension. Then:

1. the cone theorem and the contraction theorem hold for $(K_X + \Delta)$-negative extremal rays over $R$;
2. flips of $(K_X + \Delta)$-negative extremal small contractions exist;
3. a $(K_X + \Delta)$-program over $R$ with scaling of an ample divisor terminates, with a log minimal model over $R$ or a Mori fibre space over $R$;
4. if $\Delta$ is big over $R$ and $K_X + \Delta$ is nef over $R$, then $K_X + \Delta$ is semiample over $R$.

Lean: not yet in Lean.

The precise hypotheses, in particular the treatment of the base, are those of BMP23; the statement above is the form used in this volume. Takamatsu and Yoshikawa proved a semistable version without the bound on the residue characteristic.

**Theorem 11.5.19 (Takamatsu and Yoshikawa, black box).** Let $R$ be a complete discrete valuation ring of mixed characteristic with perfect residue field, and $X$ a 3-dimensional regular scheme, projective and flat over $R$, whose special fibre is a reduced divisor with simple normal crossings. Then a $K_X$-program over $R$, and more generally a $(K_X + \Delta)$-program for dlt pairs with $\Delta$ supported on the special fibre, exists and terminates (TY23).

Lean: not yet in Lean.

**Lemma 11.5.20 (the blow-up of a closed point of a regular 3-fold).** Let $X$ be a regular integral scheme of dimension $3$, projective and flat over a discrete valuation ring $R$, and $x \in X$ a closed point with residue field $\kappa$. Let $\pi \colon Y \to X$ be the blow-up of $x$, with exceptional divisor $E$. Then $Y$ is regular, $E \cong \mathbb{P}^2_\kappa$, $\mathcal{O}_E(E) \cong \mathcal{O}_{\mathbb{P}^2}(-1)$, and
$$K_Y = \pi^* K_X + 2E.$$
For a line $\ell \subseteq E$, $E \cdot \ell = -1$ and $K_Y \cdot \ell = -2$.

Lean: not yet in Lean.

### Proof in words

The proof of Theorem 11.5.18 is an outline here, and the outline follows the steps of the characteristic $p > 5$ proof.

1. *Pl flips.* A pl flipping contraction has a plt centre $S$ with $(S, \operatorname{Diff}_S(B))$ a surface pair with standard coefficients over $R$. By the surface input, Theorem 11.5.13, it is globally +-regular over the base of the contraction, since all residue characteristics exceed $5$. By the inversion of adjunction of Theorem 11.5.12, sections lift from $S$ to $X$ up to finite covers, with Bhatt's vanishing, Theorem 11.5.6, in place of Kawamata-Viehweg vanishing. The restricted algebra of Volume 9 is then finitely generated, and the pl flip exists.
2. *Flips.* The reduction of klt flips to pl flips is the characteristic free argument of Volume 9 and of the chapter on 3-folds for $p > 5$, with special termination for 3-folds, which uses only the program for surfaces over excellent bases.
3. *Cone and contraction.* The cone theorem for 3-folds is proved with the bend and break of Mori in positive characteristic, applied on the fibres over closed points, and with the surface theory of Tanaka. The contraction theorem uses Keel's theorem on semiampleness in positive characteristic for the special fibres and Witaszek's mixed characteristic extension of it, with the +-regularity of the second section in place of the F-regularity of the characteristic $p$ proof.
4. *Termination and base point freeness.* Termination with scaling follows from special termination and the finiteness of models in dimension $3$, as for $p > 5$, and base point freeness for a big boundary is deduced from the contraction theorem as in characteristic $p$.

The hypothesis that the image of $X$ in $\operatorname{Spec} R$ have positive dimension excludes the case of a variety over a field of characteristic $0$ embedded in this setting. The bound on the residue characteristics is used only through the surface input in step 1 and its analogue in step 3.

### Examples

**Example 11.5.21 (the first step over $\mathbb{Z}_p$).** Let $p > 5$, $X$ a smooth projective scheme over $\mathbb{Z}_p$ of relative dimension $2$, for instance $X = \mathbb{P}^2_{\mathbb{Z}_p}$, and $x$ a closed point of the special fibre $X_s$. Let $\pi \colon Y \to X$ be the blow-up of $x$, with exceptional divisor $E \cong \mathbb{P}^2_{\kappa(x)}$. By Lemma 11.5.20, $K_Y \cdot \ell = -2 < 0$ for every line $\ell \subseteq E$, and every curve contracted by $\pi$ lies in $E$ and is numerically a positive multiple of $\ell$, since $N_1(E)$ is spanned by the class of a line. So $\mathbb{R}_{\ge 0}[\ell]$ is a $K_Y$-negative extremal ray of $\overline{NE}(Y/\mathbb{Z}_p)$, and its contraction, given by the contraction theorem of Theorem 11.5.18, is $\pi$ itself: a divisorial contraction to a point, with discrepancy $2$.

The special fibre of $Y$ shows how this sits over $\mathbb{Z}_p$. As $X_s = \operatorname{div}(p)$ is a regular divisor through $x$, it has multiplicity $1$ at $x$, so $\pi^* X_s = X'_s + E$ with $X'_s$ the strict transform, the blow-up of the surface $X_s$ at $x$. The divisor $\pi^* X_s = \operatorname{div}(p)$ is principal, so $(X'_s + E) \cdot \ell = 0$ and $X'_s \cdot \ell = 1$: the strict transform meets $E$ along a line, the exceptional curve of $X'_s \to X_s$. The special fibre $Y_s = X'_s + E$ is a reduced divisor with simple normal crossings, so $Y$ is semistable over $\mathbb{Z}_p$, and Theorem 11.5.19 applies too, for every $p$.

**Example 11.5.22 (a Mori fibre space over $\mathbb{Z}_p$).** Let $X = \mathbb{P}^2_{\mathbb{Z}_p}$. Then $\operatorname{Pic}(X) = \mathbb{Z} \cdot \mathcal{O}(1)$, $K_X = \mathcal{O}(-3)$ is anti-ample, and the relative Picard number of $X \to \operatorname{Spec} \mathbb{Z}_p$ is $1$. So $X \to \operatorname{Spec} \mathbb{Z}_p$ is a Mori fibre space over $\mathbb{Z}_p$, and the $K_Y$-program of Example 11.5.21 for $X = \mathbb{P}^2_{\mathbb{Z}_p}$ ends after the first step: on $X$ the only $K_X$-negative extremal ray over $\mathbb{Z}_p$ is spanned by a line in a fibre, and its contraction is the structure map.

### Proof

*Proof of Lemma 11.5.20.* Since $X$ is regular of dimension $3$ at the closed point $x$, the maximal ideal $\mathfrak{m}_x$ is generated by a regular sequence $u_1, u_2, u_3$, and the graded ring $\bigoplus_n \mathfrak{m}_x^n / \mathfrak{m}_x^{n+1}$ is the polynomial ring $\kappa[t_1, t_2, t_3]$. The blow-up is covered by the three charts $\operatorname{Spec} \mathcal{O}_{X}[u_1/u_i, u_2/u_i, u_3/u_i]$ near $x$; in the chart $i = 1$, the ring is regular with $E = \operatorname{div}(u_1)$ and coordinates $u_1, u_2/u_1, u_3/u_1$ along $E$, and similarly for the others. So $Y$ is regular, $E = \operatorname{Proj} \kappa[t_1, t_2, t_3] \cong \mathbb{P}^2_\kappa$, and the ideal sheaf $\mathcal{O}_Y(-E) = \mathfrak{m}_x \mathcal{O}_Y$ is the tautological $\mathcal{O}_Y(1)$ of the blow-up, whose restriction to $E$ is $\mathcal{O}_{\mathbb{P}^2}(1)$. Hence $\mathcal{O}_E(E) \cong \mathcal{O}_{\mathbb{P}^2}(-1)$ and $E \cdot \ell = -1$.

The morphism $\pi$ is an isomorphism outside $E$, so $K_Y - \pi^* K_X = aE$ for an integer $a$, both canonical divisors being Cartier on the regular schemes $Y$ and $X$. The divisor $E$ is a regular Cartier divisor on $Y$, so adjunction for the relative dualizing sheaves over $R$ gives $\omega_{E/R} \cong \omega_{Y/R}(E)|_E$. The divisor $E$ lies over the closed point of $\operatorname{Spec} R$. The closed point is the Cartier divisor of a uniformizer, with trivial normal bundle. So $\omega_{E/R}$ is isomorphic to $\omega_{E/\kappa_0}$ for the residue field $\kappa_0$ of $R$. As $\kappa / \kappa_0$ is finite, on lines in $E$ it has degree $\deg K_{\mathbb{P}^2} \cdot \ell = -3$ (Liu02, Chapter 6). Since $\pi^* K_X \cdot \ell = 0$,
$$-3 = (K_Y + E) \cdot \ell = (a + 1) E \cdot \ell = -(a + 1),$$
and $a = 2$. Finally $K_Y \cdot \ell = 2E \cdot \ell = -2$. $\square$

### Exercises

1. (A) In Example 11.5.21, compute $K_Y^2 \cdot X'_s$ and $E^3$, using $\mathcal{O}_E(E) \cong \mathcal{O}(-1)$, and check that $E^3 = 1$.
2. (A) Let $X = \mathbb{P}^1_{\mathbb{Z}_p} \times_{\mathbb{Z}_p} \mathbb{P}^1_{\mathbb{Z}_p}$. Find the two $K_X$-negative extremal rays over $\mathbb{Z}_p$ and their contractions.
3. (B) Let $X$ be regular of dimension $3$, flat and projective over $\mathbb{Z}_p$, and $C \subseteq X_s$ a regular curve in the special fibre with $X$ regular along $C$. Show that the blow-up of $C$ has exceptional divisor a $\mathbb{P}^1$-bundle over $C$ and that $K_Y = \pi^* K_X + E$.
4. (B) In Example 11.5.21, show that the special fibre $Y_s = X'_s + E$ has simple normal crossings by computing it in the charts of the proof of Lemma 11.5.20.
5. (B) Explain why Theorem 11.5.18 does not apply to $X = \mathbb{P}^2_{\mathbb{Z}_5}$ blown up at a closed point, while Theorem 11.5.19 does.
6. (C) Let $X = \operatorname{Proj} \mathbb{Z}_p[x, y, z, w]/(xy - p\, zw)$, as a scheme over $\mathbb{Z}_p$. Find its singular points, decide whether it is regular, and describe its special fibre. Compare with the semistable hypothesis of Theorem 11.5.19.

### Lean

The statements of this section are not in Lean, and the map of the project has no node for the mixed characteristic program.

### Notes and history

The mixed characteristic program for 3-folds is due to Bhatt, Ma, Patakfalvi, Schwede, Tucker, Waldron and Witaszek (BMP23), building on Bhatt's theorem on the Cohen-Macaulayness of $R^+$ (Bha20) and on the characteristic $p > 5$ program of Hacon and Xu (HX15) and its successors. The semistable case is due to Takamatsu and Yoshikawa (TY23), who use Kawamata's earlier semistable results as a model. The relative canonical sheaf of an arithmetic scheme and adjunction for it are in Liu02, Chapter 6, and the blow-up computation is the arithmetic form of KM98, Section 2.3. The outline of the proof follows the introduction of BMP23 and is not a proof.
