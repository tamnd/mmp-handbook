---
title: The K-moduli stack and its good moduli space
nodes: []
sources: [ABHLX20, AHLH23, Alp13, BX19, LWX21, BLX22, Jia20, MFK94, Xu25]
reads_with: []
requires: [14.4, 12.2, P3.13]
level: research
kind: theorem
status: drafted
drafted_by: writer@claude-opus-5-5
reviewed_by: []
---
## The K-moduli stack and its good moduli space

### Statement

The K-semistable Fano varieties with fixed dimension and volume form an algebraic stack of finite type, by the openness and boundedness of Section 1. This section states that this stack has a separated good moduli space, whose points are the K-polystable Fano varieties, and that K-polystable Fano varieties have reductive automorphism groups. The existence criterion of Alper, Halpern-Leistner and Heinloth reduces the first statement to two extension properties, $\Theta$-reductivity and S-completeness, and these are the families versions of the two theorems of Chapter 4, Section 3. The blown-up plane, four weighted points on the line and a non-separated family show the definitions at work. The ground field $k$ is algebraically closed of characteristic zero.

**Definition 14.5.11 (the K-moduli stack).** Fix $n \in \mathbb{Z}_{> 0}$ and $V \in \mathbb{Q}_{> 0}$. For a scheme $S$ of finite type over $k$, let $\mathcal{M}^{\mathrm{Kss}}_{n, V}(S)$ be the groupoid of flat proper morphisms $f \colon X \to S$ such that every geometric fibre $X_{\bar s}$ is a K-semistable Fano variety of dimension $n$ with $\operatorname{vol}(-K_{X_{\bar s}}) = V$, and such that for every $m \in \mathbb{Z}$ the reflexive power $\omega_{X/S}^{[m]}$ is flat over $S$ and its formation commutes with base change (the condition of Kollár). Isomorphisms are isomorphisms over $S$. With pullback, $\mathcal{M}^{\mathrm{Kss}}_{n, V}$ is a category fibred in groupoids, the *K-moduli stack*. Over a normal base the objects are the $\mathbb{Q}$-Gorenstein families of Definition 14.5.1 with $\Delta = 0$. The same construction with a finite set of coefficients gives a stack of log Fano pairs.

**Theorem 14.5.12 (the stack is algebraic of finite type; cited).** $\mathcal{M}^{\mathrm{Kss}}_{n, V}$ is an algebraic stack of finite type over $k$ with affine diagonal. There are integers $r$ and $N$ and a locally closed $\operatorname{PGL}_{N + 1}$-invariant subscheme $Z$ of the Hilbert scheme of $\mathbb{P}^N$ such that $\mathcal{M}^{\mathrm{Kss}}_{n, V} \cong [Z / \operatorname{PGL}_{N + 1}]$. This combines Corollary 14.5.6, Theorem 14.5.2 and the theory of Kollár families; see ABHLX20 and Xu25.

Lean: not yet in Lean.

**Definition 14.5.13 (good moduli spaces; Alper).** Let $\mathcal{X}$ be an algebraic stack. A *good moduli space* of $\mathcal{X}$ is a quasi-compact and quasi-separated morphism $\phi \colon \mathcal{X} \to M$ to an algebraic space such that the pushforward $\phi_*$ is exact on quasi-coherent sheaves and $\mathcal{O}_M \to \phi_* \mathcal{O}_{\mathcal{X}}$ is an isomorphism (Alp13). Then $\phi$ is surjective and universal for maps to algebraic spaces, two points of $\mathcal{X}(k)$ have the same image if and only if their closures meet, each fibre of $\phi$ over a point of $M(k)$ has a unique closed point, and the stabilizer of a closed point of $\mathcal{X}$ is linearly reductive.

**Definition 14.5.14 ($\Theta$-reductive and S-complete stacks).** Let $R$ be a discrete valuation ring over $k$ with uniformizer $\pi$ and fraction field $K$. Put $\Theta_R = [\operatorname{Spec} R[t] / \mathbb{G}_m]$, with $t$ of weight $-1$, and $\overline{\mathrm{ST}}_R = [\operatorname{Spec} R[s, t]/(st - \pi) / \mathbb{G}_m]$, with $s$ of weight $1$ and $t$ of weight $-1$. Each has a unique closed point $0$, the point $\pi = t = 0$, respectively $s = t = 0$. An algebraic stack $\mathcal{X}$ is *$\Theta$-reductive*, respectively *S-complete*, if for every such $R$ every morphism $\Theta_R \setminus 0 \to \mathcal{X}$, respectively $\overline{\mathrm{ST}}_R \setminus 0 \to \mathcal{X}$, extends uniquely to $\Theta_R$, respectively $\overline{\mathrm{ST}}_R$.

**Theorem 14.5.15 (existence of good moduli spaces; Alper, Halpern-Leistner and Heinloth; cited).** Let $\mathcal{X}$ be an algebraic stack of finite type over $k$ with affine diagonal. Then $\mathcal{X}$ has a separated good moduli space if and only if $\mathcal{X}$ is $\Theta$-reductive and S-complete. The good moduli space is then of finite type over $k$, and it is proper over $k$ if and only if $\mathcal{X}$ satisfies the existence part of the valuative criterion of properness (AHLH23).

Lean: not yet in Lean.

**Theorem 14.5.16 (the K-moduli space; Alper, Blum, Halpern-Leistner and Xu; cited).** The stack $\mathcal{M}^{\mathrm{Kss}}_{n, V}$ is $\Theta$-reductive and S-complete, so it has a separated good moduli space $\phi \colon \mathcal{M}^{\mathrm{Kss}}_{n, V} \to M^{\mathrm{Kps}}_{n, V}$, an algebraic space of finite type over $k$. The closed points of $\mathcal{M}^{\mathrm{Kss}}_{n, V}$ are the K-polystable Fano varieties, and two K-semistable Fano varieties have the same image in $M^{\mathrm{Kps}}_{n, V}(k)$ if and only if they are S-equivalent. So $M^{\mathrm{Kps}}_{n, V}(k)$ is the set of isomorphism classes of K-polystable Fano varieties of dimension $n$ and volume $V$. The K-stable locus is an open substack, and its image is an open subspace over which $\phi$ is a coarse moduli space of a Deligne-Mumford stack. This is ABHLX20 with AHLH23, with the S-completeness from the argument of BX19.

Lean: not yet in Lean.

**Theorem 14.5.17 (reductivity; Alper, Blum, Halpern-Leistner and Xu; cited).** Let $(X, \Delta)$ be a K-polystable log Fano pair. Then $\operatorname{Aut}(X, \Delta)$ is a reductive linear algebraic group. If $(X, \Delta)$ is K-stable, then $\operatorname{Aut}(X, \Delta)$ is finite (ABHLX20; BX19).

Lean: not yet in Lean.

**Proposition 14.5.18 (the automorphisms of the blown-up plane).** Let $X = \operatorname{Bl}_p \mathbb{P}^2$ with $p = [0 : 0 : 1]$. Then $\operatorname{Aut}(X)$ is the image in $\operatorname{PGL}_3$ of the group $G$ of invertible matrices
$$g = \begin{pmatrix} a & b & 0 \\ c & d & 0 \\ e & f & \lambda \end{pmatrix},$$
and its unipotent radical is the image of the subgroup $U \cong \mathbb{G}_a^2$ of matrices with $a = d = \lambda = 1$ and $b = c = 0$. So $\operatorname{Aut}(X)$ is not reductive, and $X$ is not K-polystable.

Lean: not yet in Lean.

### Proof in words

The two extension properties of Definition 14.5.14 are families versions of the theorems of Chapter 4, Section 3. A morphism $\Theta_R \setminus 0 \to \mathcal{M}^{\mathrm{Kss}}$ is a family of K-semistable Fano varieties over $\operatorname{Spec} K$, with a $\mathbb{G}_m$-equivariant degeneration over $\mathbb{A}^1_K$, spread out over the punctured plane $\operatorname{Spec} R[t] \setminus \{\pi = t = 0\}$. To extend it over the origin is to find a degeneration of the special fibre that is compatible with the given one; that the new central fibre is K-semistable is Theorem 14.4.27, since the Futaki invariant of the degeneration is zero by continuity. A morphism $\overline{\mathrm{ST}}_R \setminus 0 \to \mathcal{M}^{\mathrm{Kss}}$ is a pair of families over $R$ that agree over $K$. To extend it over the origin is to find a K-semistable pair with a $\mathbb{G}_m$-action to which both special fibres degenerate. This is the argument of Blum and Xu for the uniqueness of the K-polystable degeneration, with the finite generation of the doubly graded ring of two valuations that compute $\delta = 1$.

Alper, Halpern-Leistner and Heinloth prove that these two properties are exactly what is needed for a good moduli space, by a local construction: near a closed point with linearly reductive stabilizer $G$, the stack is étale locally a quotient $[\operatorname{Spec} A / G]$, and $\operatorname{Spec} A^G$ is the local good moduli space. The two properties make these local spaces glue to a separated algebraic space. Reductivity is then the property of Definition 14.5.13 that closed points have linearly reductive stabilizers, since the closed points are the K-polystable pairs; in characteristic zero linearly reductive and reductive are the same. Alper, Blum, Halpern-Leistner and Xu proved reductivity first and directly, as an input to the construction, by showing that a nontrivial unipotent radical gives a special test configuration with Futaki invariant zero that is not a product.

Proposition 14.5.18 is the simplest example of this. The automorphism group of the blown-up plane contains, as a normal subgroup, the group $\mathbb{G}_a^2$ of the maps $[x : y : z] \mapsto [x : y : z + ex + fy]$, which fix $p$ and every line through $p$.

### Examples

**Example 14.5.19 (four points on the line).** Fix $c \in (0, \frac12)$ and let $D$ run through the effective divisors of degree $4$ on $\mathbb{P}^1$, the points of $\mathbb{P}^4 = \mathbb{P}(H^0(\mathcal{O}(4)))$. The pair $(\mathbb{P}^1, cD)$ has $\deg(-(K + cD)) = 2 - 4c > 0$, and is klt if and only if every point has multiplicity less than $1/c$ in $D$. By Proposition 14.4.29, with $c_p = c \operatorname{mult}_p D$ and total weight $4c$:

1. $(\mathbb{P}^1, cD)$ is K-semistable if and only if $\operatorname{mult}_p D \le 2$ for every $p$; such a pair is klt, as $2c < 1$.
2. It is K-stable if and only if the four points of $D$ are distinct.
3. It is K-polystable if and only if the four points are distinct or $D = 2p + 2q$ with $p \ne q$.

These are the semistable, stable and polystable binary quartics of geometric invariant theory (MFK94). Every family of such pairs is étale locally $\mathbb{P}^1 \times S$ with a relative divisor, so the stack of K-semistable pairs is $[\mathbb{P}^4_{\mathrm{ss}} / \operatorname{PGL}_2]$, and its good moduli space is the GIT quotient $\mathbb{P}^4 /\!/ \operatorname{SL}_2 = \operatorname{Proj} k[I, J]$, where $I$ and $J$ are the classical invariants of degrees $2$ and $3$. This is the weighted projective line $\mathbb{P}(2, 3) \cong \mathbb{P}^1$, with coordinate the $j$-invariant of the elliptic curve that is the double cover of $\mathbb{P}^1$ branched at $D$. The open set of four distinct points is the K-stable locus, and the remaining point of $\mathbb{P}(2, 3)$, where the discriminant, a linear combination of $I^3$ and $J^2$, vanishes, is the K-polystable pair $(\mathbb{P}^1, 2c(0 + \infty))$. Its automorphism group is $\mathbb{G}_m \rtimes \mathbb{Z}/2$, generated by $z \mapsto \lambda z$ and $z \mapsto 1/z$, which is reductive, as Theorem 14.5.17 requires.

**Example 14.5.20 (a non-separated stack with a separated moduli space).** Keep $c \in (0, \frac12)$, let $R = k[\pi]_{(\pi)}$ with fraction field $K$, and consider over $R$ the family
$$D = [0] + [\pi] + [1] + [1 + \pi]$$
of divisors on $\mathbb{P}^1_R$. Its special fibre is $2 \cdot 0 + 2 \cdot 1$, and $(\mathbb{P}^1, c(2 \cdot 0 + 2 \cdot 1))$ is K-polystable. The automorphism $z \mapsto z/\pi$ of $\mathbb{P}^1_K$ sends the generic fibre $D_K$ to $[0] + [1] + [1/\pi] + [(1 + \pi)/\pi]$, which extends over $R$ with special fibre $0 + 1 + 2 \cdot \infty$. So there are two families over $R$ with isomorphic generic fibres and the non-isomorphic K-semistable special fibres $(\mathbb{P}^1, c(2 \cdot 0 + 2 \cdot 1))$ and $(\mathbb{P}^1, c(0 + 1 + 2 \infty))$. The stack $\mathcal{M}$ of Example 14.5.19 is therefore not separated. The second special fibre is not K-polystable: by Proposition 14.4.29 it degenerates to $(\mathbb{P}^1, 2c(0 + \infty)) \cong (\mathbb{P}^1, c(2 \cdot 0 + 2 \cdot 1))$. So the two special fibres are S-equivalent and have the same image in the good moduli space, in agreement with the separatedness of $\mathbb{P}(2, 3)$ and with S-completeness.

### Proof

*Proof of Theorem 14.5.16 (outline).* By Theorem 14.5.12 and Theorem 14.5.15 it suffices to prove $\Theta$-reductivity and S-completeness, and the proof in words describes the reductions to Theorem 14.4.27 and to the argument of Theorem 14.4.28; ABHLX20 gives the details. A K-semistable point $x$ is closed if and only if it has no nontrivial isotrivial degeneration in the stack, that is, by Theorem 14.4.27, no special test configuration with Futaki invariant zero other than product ones, which is K-polystability. Two points have the same image if and only if their closures meet, that is, if and only if they have a common K-polystable degeneration, which is S-equivalence by Theorem 14.4.28. $\square$

*Proof of Proposition 14.5.18.* The exceptional curve $E$ is the unique irreducible curve on $X$ with negative self-intersection, so every automorphism of $X$ maps $E$ to $E$ and descends to an automorphism of $\mathbb{P}^2$ that fixes $p$. Conversely, an automorphism of $\mathbb{P}^2$ that fixes $p$ lifts to $X$ by the universal property of the blow-up. So $\operatorname{Aut}(X) = \operatorname{Aut}(\mathbb{P}^2, p)$. An element of $\operatorname{PGL}_3$ represented by a matrix $g$ fixes $p = [0 : 0 : 1]$ if and only if $g (0, 0, 1)^T$ is a multiple of $(0, 0, 1)^T$, that is, if and only if the third column of $g$ is $(0, 0, \lambda)^T$. This is the group $G$.

The map $G \to \operatorname{GL}_2 \times \mathbb{G}_m$, $g \mapsto (\begin{pmatrix} a & b \\ c & d \end{pmatrix}, \lambda)$, is a surjective homomorphism, as a block computation shows, with kernel $U$. So $U$ is a normal subgroup of $G$, isomorphic to $\mathbb{G}_a^2$ by $(e, f) \mapsto g$, and connected and unipotent. The scalars meet $U$ trivially, so the image of $U$ in $\operatorname{PGL}_3$ is a nontrivial connected unipotent normal subgroup of $\operatorname{Aut}(X)$. The quotient of $\operatorname{Aut}(X)$ by it is $(\operatorname{GL}_2 \times \mathbb{G}_m)/\mathbb{G}_m \cong \operatorname{GL}_2$, which is reductive, so the image of $U$ is the unipotent radical. A reductive group has trivial unipotent radical, so $\operatorname{Aut}(X)$ is not reductive, and $X$ is not K-polystable by Theorem 14.5.17. $\square$

### Exercises

1. (A) Show that $\dim \operatorname{Aut}(\operatorname{Bl}_p \mathbb{P}^2) = 6$, and that the subgroup of diagonal matrices in Proposition 14.5.18 is a maximal torus of dimension $2$.
2. (A) Let $c = \frac13$ in Example 14.5.19. List the divisors $D$ for which $(\mathbb{P}^1, \frac13 D)$ is klt, K-semistable, K-polystable and K-stable, up to $\operatorname{PGL}_2$.
3. (B) Compute the stabilizer in $\operatorname{PGL}_2$ of $D = 0 + 1 + \infty + \mu$ for general $\mu$, and for $\mu = -1$ and $\mu = e^{\pi i/3}$. Show that the stabilizer of $D = 2 \cdot 0 + 2 \cdot \infty$ is $\mathbb{G}_m \rtimes \mathbb{Z}/2$.
4. (B) Show that the complement of $\mathbb{P}^4_{\mathrm{ss}}$ in Example 14.5.19 is the image of $\mathbb{P}^1 \times \mathbb{P}^1 \to \mathbb{P}^4$, $(p, q) \mapsto 3p + q$, a surface. Show that the closure of the orbit of $0 + 1 + 2 \cdot \infty$ in $\mathbb{P}^4_{\mathrm{ss}}$ is the union of this orbit and the orbit of $2 \cdot 0 + 2 \cdot \infty$.
5. (B) Write down a morphism $\Theta = [\mathbb{A}^1 / \mathbb{G}_m] \to \mathcal{M}$ that sends $1$ to the point $(\mathbb{P}^1, c(0 + 1 + 2 \infty))$ and $0$ to $(\mathbb{P}^1, 2c(0 + \infty))$, and conclude that the first point is not closed.
6. (C) In Example 14.5.20, construct the extension $\overline{\mathrm{ST}}_R \to \mathcal{M}$ of the two families explicitly: find a family of divisors over $\operatorname{Spec} R[s, t]/(st - \pi)$, equivariant for the $\mathbb{G}_m$-action, whose restrictions to $s = 1$ and $t = 1$ are the two families, and identify the image of the closed point.

### Lean

The statements of this section are not in Lean, and the map of the project has no node for algebraic stacks or good moduli spaces.

### Notes and history

Good moduli spaces were introduced by Alper (Alp13) as the stack-theoretic form of geometric invariant theory quotients. The existence criterion through $\Theta$-reductivity and S-completeness is due to Alper, Halpern-Leistner and Heinloth (AHLH23). Its application to K-stability, the reductivity of automorphism groups of K-polystable Fano varieties and the existence of the separated K-moduli space are due to Alper, Blum, Halpern-Leistner and Xu (ABHLX20), with the uniqueness argument of Blum and Xu (BX19) as the model for S-completeness. For smoothable Fano varieties the K-moduli space was first built with analytic methods by Li, Wang and Xu, and by Odaka and by Spotti, Sun and Yao. Over $\mathbb{C}$ the reductivity of the automorphism group of a Kähler-Einstein Fano manifold is the theorem of Matsushima of Chapter 6. The four weighted points of Example 14.5.19 are the first case of the moduli of weighted points on the line.
