---
title: Miyaoka's theorem and the Bogomolov and McQuillan criterion
nodes: []
sources: [Miy87, Miy87b, Kol92, KST07, BM16, CP19, Eke87]
reads_with: []
requires: [15.1, P8.3]
level: research
kind: theorem
status: drafted
drafted_by: writer@claude-opus-5-5
reviewed_by: []
---
## Miyaoka's theorem and the Bogomolov and McQuillan criterion

### Statement

The ground field is $\mathbb{C}$. A *general complete intersection curve* on a normal projective variety $X$ of dimension $n$ is a curve $C = H_1 \cap \dots \cap H_{n-1}$ for general members $H_i \in |m_i H|$ of the multiples of an ample divisor $H$, with $m_1, \dots, m_{n-1}$ sufficiently large. Such a curve is smooth, it lies in the smooth locus of $X$, and it avoids any given closed subset of codimension at least two. Uniruled varieties are as in Definition P8.3.1.

**Theorem 15.6.12 (generic semipositivity; Miyaoka; cited).** Let $X$ be a normal projective variety that is not uniruled, and $C$ a general complete intersection curve. Then $\Omega_X|_C$ is nef (Miy87; Kol92, Chapter 9).

Lean: not yet in Lean.

**Theorem 15.6.13 (the Bogomolov and McQuillan criterion; cited).** Let $X$ be a normal projective variety, $\mathcal{F}$ a foliation on $X$, and $C \subset X$ a complete curve contained in the smooth locus of $X$ and disjoint from $\operatorname{Sing} \mathcal{F}$. If $T_{\mathcal{F}}|_C$ is an ample vector bundle, then the leaf of $\mathcal{F}$ through every point of $C$ is algebraic, and the closure of the leaf through a general point of $C$ is rationally connected (KST07, Theorem 1; BM16).

Lean: not yet in Lean.

**Corollary 15.6.14 (algebraic integrability from ampleness on curves).** Let $X$ be a normal projective variety, $\mathcal{F}$ a foliation on $X$, and $C$ a general complete intersection curve. If $T_{\mathcal{F}}|_C$ is ample, then $\mathcal{F}$ is algebraically integrable and its general leaf has rationally connected closure.

Lean: not yet in Lean.

**Proposition 15.6.15 (negative foliations live on uniruled varieties).** Let $X$ be a normal projective variety, $\mathcal{F}$ a foliation on $X$, and $C$ a general complete intersection curve with $K_{\mathcal{F}} \cdot C < 0$. Then $X$ is uniruled.

Lean: not yet in Lean.

**Corollary 15.6.16 (the canonical class of a non-uniruled variety).** Let $X$ be a normal projective variety of dimension $n$ that is not uniruled, with $K_X$ $\mathbb{Q}$-Cartier, and $H$ an ample divisor. Then $K_X \cdot H^{n-1} \ge 0$.

Lean: not yet in Lean.

**Remark 15.6.17 (the proof through characteristic $p$).** Miyaoka's proof of Theorem 15.6.12 goes through the $1$-foliations of the previous section. This is an outline, following (Kol92, Chapter 9). If $\Omega_X|_C$ is not nef, the maximal destabilizing subsheaf $\mathcal{G}$ of $T_X|_C$ has positive slope, and it extends to a saturated subsheaf $\mathcal{F} \subseteq T_X$. The Lie bracket gives an $\mathcal{O}_X$-linear map $\bigwedge^2 \mathcal{F} \to T_X / \mathcal{F}$, which vanishes on $C$ for slope reasons, so $\mathcal{F}$ is a foliation. Reduce modulo a large prime $p$. The $p$-curvature is an $\mathcal{O}_X$-linear map $F_X^* \mathcal{F} \to T_X / \mathcal{F}$ by Proposition 15.6.3, and the slope of $F_X^* \mathcal{F}|_C$ is $p$ times that of $\mathcal{F}|_C$, so the $p$-curvature vanishes for $p$ large and $\mathcal{F}$ is a $1$-foliation. Ekedahl's formula, Theorem 15.6.4, computes the canonical class of the quotient $X \to X / \mathcal{F}$, and the positivity of $\mathcal{F}|_C$ makes $K$ negative enough on the image of $C$ for Mori's bend and break to produce rational curves through a general point. These lift to characteristic $0$. Campana and Păun extended the conclusion to foliations whose canonical class is not pseudo-effective (Theorem 15.5.16 of the previous chapter, from CP19).

### Proof in words

Corollary 15.6.14 is Theorem 15.6.13 for curves that move: a general complete intersection curve avoids the codimension two set where $X$ or $\mathcal{F}$ is singular, and the curves of the family cover $X$. Proposition 15.6.15 is Theorem 15.6.12 read through the dual of the inclusion $T_{\mathcal{F}} \subseteq T_X$: on a non-uniruled variety the cotangent sheaf is nef on $C$, its quotient $T_{\mathcal{F}}^*|_C$ is nef, and so $K_{\mathcal{F}} \cdot C = \deg \det T_{\mathcal{F}}^*|_C \ge 0$. Corollary 15.6.16 is the case $\mathcal{F} = T_X$.

### Examples

**Example 15.6.18 (lines through a point).** Let $\mathcal{F}$ be the radial foliation of $\mathbb{P}^n$ centred at $p$, whose leaves are the lines through $p$. Then $T_{\mathcal{F}} \cong \mathcal{O}_{\mathbb{P}^n}(1)$, as in Proposition 15.4.32 of Chapter 4 with $d = 0$, and $K_{\mathcal{F}} = -H$. The sheaf $T_{\mathcal{F}}$ is ample on every curve, so Corollary 15.6.14 applies: $\mathcal{F}$ is algebraically integrable, with rational leaves. Proposition 15.6.15 recovers that $\mathbb{P}^n$ is uniruled. The point $p$ is a singular point of $\mathcal{F}$, and a curve through $p$ is not allowed in Theorem 15.6.13; on such a curve the conclusion still holds, but the criterion does not give it.

**Example 15.6.19 (linear foliations of the plane).** The foliations $\mathcal{F}_\mu$ of degree one of Example 15.5.28 have $T_{\mathcal{F}_\mu} \cong \mathcal{O}_{\mathbb{P}^2}$, which is not ample on any curve. For $\mu_1 / \mu_2 \notin \mathbb{Q}$ the leaves are not algebraic, so the ampleness hypothesis of Theorem 15.6.13 cannot be weakened to nefness. For a foliation of degree $d \ge 2$ on $\mathbb{P}^2$, $K_{\mathcal{F}} = (d - 1) H$ is ample, and Proposition 15.6.15 gives no information, although $\mathbb{P}^2$ is uniruled: the hypothesis $K_{\mathcal{F}} \cdot C < 0$ is sufficient and not necessary.

**Example 15.6.20 (the two rulings of a product).** Let $X = \mathbb{P}^1 \times B$ for a smooth projective curve $B$ of genus $g \ge 2$. The foliation $\mathcal{F}_1$ by the curves $\mathbb{P}^1 \times \{b\}$ has $T_{\mathcal{F}_1} = \mathrm{pr}_1^* \mathcal{O}(2)$, and $K_{\mathcal{F}_1} \cdot C < 0$ for every curve $C$ that dominates $\mathbb{P}^1$, so Proposition 15.6.15 applies. The foliation $\mathcal{F}_2$ by the curves $\{t\} \times B$ has $K_{\mathcal{F}_2} = \mathrm{pr}_2^* K_B$, which is nef, with $K_{\mathcal{F}_2} \cdot C > 0$ on every curve dominating $B$. A uniruled variety can carry foliations of both signs.

### Proof

*Corollary 15.6.14.* The singular loci of $X$ and of $\mathcal{F}$ have codimension at least two, since $X$ is normal and $T_X / T_{\mathcal{F}}$ is torsion-free. So a general complete intersection curve $C$ lies in the smooth locus of $X$ and is disjoint from $\operatorname{Sing} \mathcal{F}$, and Theorem 15.6.13 applies to it: the leaves through the points of $C$ are algebraic. The general complete intersection curves cover a dense open subset of $X$, and ampleness of $T_{\mathcal{F}}|_C$ is an open condition in the family, so the leaf through a general point of $X$ is algebraic, with rationally connected closure. This is an outline of the last step: a foliation whose general leaf is algebraic is algebraically integrable, by taking the closures of the general leaves as points of a Chow variety $Z$ and the rational map $X \dashrightarrow Z$ sending a general point to the closure of its leaf.

*Proposition 15.6.15.* Suppose $X$ is not uniruled. Let $S$ be the union of $\operatorname{Sing} X$ and of the locus where $T_X / T_{\mathcal{F}}$ is not locally free; it has codimension at least two, since $X$ is normal and $T_X / T_{\mathcal{F}}$ is torsion-free. A general complete intersection curve $C$ is disjoint from $S$, so near $C$ the sheaf $T_{\mathcal{F}}$ is a subbundle of $T_X$, and the dual map $\Omega_X|_C \to T_{\mathcal{F}}^*|_C$ is surjective. By Theorem 15.6.12, $\Omega_X|_C$ is nef, so its quotient $T_{\mathcal{F}}^*|_C$ is nef, and its determinant has non-negative degree. Near $C$, $\det T_{\mathcal{F}}^* = \mathcal{O}_X(K_{\mathcal{F}})$, so $K_{\mathcal{F}} \cdot C \ge 0$, a contradiction.

*Corollary 15.6.16.* Apply Proposition 15.6.15 to $\mathcal{F} = T_X$, with $K_{\mathcal{F}} = K_X$, and to $C = H_1 \cap \dots \cap H_{n-1}$ with $H_i \in |m H|$ general. If $K_X \cdot H^{n-1} < 0$, then $K_X \cdot C = m^{n-1} K_X \cdot H^{n-1} < 0$, so $X$ is uniruled.

### Exercises

1. (A) Show that the foliation of $\mathbb{P}^1 \times \mathbb{P}^1$ by the fibres of the first projection satisfies the hypothesis of Corollary 15.6.14, and identify its leaves.
2. (A) Let $X$ be an abelian variety and $\mathcal{F}$ a linear foliation. Show that $T_{\mathcal{F}}|_C$ is not ample for any curve $C$, and that $K_{\mathcal{F}} \cdot C = 0$.
3. (B) Let $\mathcal{F}$ be a foliation on a smooth projective surface $X$ of general type. Show that $K_{\mathcal{F}} \cdot C \ge 0$ for a general complete intersection curve $C$, and give an example where $K_{\mathcal{F}}$ is not nef.
4. (B) Let $\mathcal{F}$ be the foliation by the planes through a line on $\mathbb{P}^3$, as in Proposition 15.4.8 of Chapter 4. Compute $T_{\mathcal{F}}$ as a vector bundle on $\mathbb{P}^3$, decide whether Corollary 15.6.14 applies, and compare its conclusion with the leaves.
5. (B) Show that the conclusion of Theorem 15.6.12 fails for $X = \mathbb{P}^1 \times B$ with $g(B) \ge 2$, by exhibiting a quotient of negative degree of $\Omega_X|_C$ for a general complete intersection curve $C$.
6. (C) Let $X$ be a smooth projective 3-fold and $\mathcal{F}$ a foliation of rank $2$ with $K_{\mathcal{F}} \cdot C < 0$ for a general complete intersection curve. Show that $X$ is uniruled, and, assuming that $T_{\mathcal{F}}|_C$ is semistable, deduce from Corollary 15.6.14 that $\mathcal{F}$ is algebraically integrable with rationally connected general leaves.

### Lean

None of the statements of this section is in Lean. Theorem 15.6.12 needs Mehta and Ramanathan restriction theorems, slopes of sheaves on curves and the bend and break lemma in characteristic $p$.

### Notes and history

Miyaoka proved generic semipositivity and the criterion for uniruledness by reduction to characteristic $p$ and $1$-foliations (Miy87, Miy87b); the account in (Kol92, Chapter 9) includes the contribution of Shepherd-Barron. Bogomolov and McQuillan proved that a foliation which is ample on a curve avoiding its singularities has algebraic and rationally connected leaves (BM16, which circulated as a preprint from 2001), and Kebekus, Solá Conde and Toma gave the account of (KST07). Campana and Păun extended these results to foliations whose canonical class is not pseudo-effective (CP19).
