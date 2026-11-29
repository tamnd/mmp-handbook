---
title: Summary and outlook
nodes: []
sources: [Kol23, Kov09, HMX18, KP17, Fuj18, Has03, Hac04, DM69]
reads_with: []
requires: [12.2, 13.4, 13.5]
level: research
kind: theorem
status: drafted
drafted_by: writer@claude-opus-5-5
reviewed_by: []
---
## Summary and outlook

### Statement

The work of the volume is in one theorem. The ground field $k$ is algebraically closed of characteristic $0$.

**Theorem 13.6.14 (the moduli space of stable pairs).** Fix an integer $n \geq 1$, a weight vector $\mathbf{a} = (a_1, \dots, a_r)$ with $a_i \in \mathbb{Q} \cap (0, 1]$, and a rational number $v > 0$. Then the stack $\mathcal{SP}(n, \mathbf{a}, v)$ of Theorem 13.4.22 is a proper Deligne-Mumford stack of finite type over $k$, it is a quotient stack $[H/\mathrm{PGL}_{N+1}]$, and its coarse moduli space $SP(n, \mathbf{a}, v)$ is a projective scheme over $k$.

Lean: not yet in Lean.

**Corollary 13.6.15 (KSBA compactifications are projective).** Let $U \subseteq SP(n, \mathbf{a}, v)$ be a locally closed subset, for example the image of a family of smooth pairs with snc boundary over a scheme of finite type, and let $\overline{U}$ be its closure with the reduced structure. Then $\overline{U}$ is a projective scheme. Every point of $\overline{U} \setminus U$ is the stable limit of a family over a punctured curve germ with fibres in $U$, after a finite base change.

Lean: not yet in Lean.

### Proof in words

The quotient presentation comes from a uniform polarization: bounded families embed in one projective space, the stable ones form a locally closed subscheme of a Hilbert scheme, and the projective linear group acts on it. Boundedness gives finite type. Stable reduction gives properness through the valuative criterion. The determinant of the pushforward of a pluri-log-canonical sheaf is ample on the coarse space by Kollár's ampleness lemma and the semipositivity theorems. A closed subset of a projective scheme is projective, and a closed subset of a proper space contains all limits of its points.

### Examples

**Example 13.6.16 (stable curves).** For $n = 1$ and $\Delta = 0$ the stable pairs are the stable curves of Chapter 2 (stable curves), and a curve of genus $g \geq 2$ has $\deg K_C = 2g - 2$. So $\mathcal{SP}(1, 2g - 2) = \overline{\mathcal{M}}_g$, and Theorem 13.6.14 recovers the theorem of Deligne and Mumford that $\overline{\mathcal{M}}_g$ is a proper Deligne-Mumford stack (DM69), together with the projectivity of $\overline{M}_g$. The proof of projectivity through $\lambda_m$ is the method of Knudsen and Mumford, and of Kollár in general.

**Example 13.6.17 (weighted pointed curves).** For $n = 1$ and a weight vector $\mathbf{a}$, a stable pair $(C, \sum a_i p_i)$ with $C$ nodal of arithmetic genus $g$ has volume $v = 2g - 2 + \sum a_i$, and the components of $\mathcal{SP}(1, \mathbf{a}, v)$ in which the points $p_i$ are distinct smooth points of $C$ for general members are Hassett's spaces $\overline{\mathcal{M}}_{g, \mathbf{a}}$ (Has03). Section 1 shows how these spaces change with $\mathbf{a}$.

**Example 13.6.18 (quintic surfaces).** A smooth quintic surface $S \subset \mathbb{P}^3$ has $K_S = \mathcal{O}_S(1)$ by adjunction, so $K_S^2 = 5$, $p_g = h^0(\mathcal{O}_{\mathbb{P}^3}(1)) = 4$ and $q = 0$. Two quintic surfaces are isomorphic if and only if they differ by an element of $\mathrm{PGL}_4$, since $K_S$ gives the embedding, and the automorphism groups are finite. So the smooth quintic surfaces form a locally closed subset $U$ of $SP(2, 5)$ of dimension $h^0(\mathcal{O}_{\mathbb{P}^3}(5)) - 1 - \dim \mathrm{PGL}_4 = 56 - 1 - 15 = 40$. By Corollary 13.6.15 its closure $\overline{U}$ is a projective variety of dimension $40$, the KSBA compactification of the moduli space of quintic surfaces. Its boundary contains surfaces with T-singularities such as $\frac14(1,1)$, the singularity of the worked example of Chapter 1 (slc pairs). A full description of the boundary is not known.

**Example 13.6.19 (quintic curve pairs).** The space $M_c$ of Section 2 is the closure $\overline{U}$ for $U$ the locus of the pairs $(\mathbb{P}^2, cC)$ with $C$ a smooth quintic. Its dimension is $h^0(\mathcal{O}_{\mathbb{P}^2}(5)) - 1 - \dim \mathrm{PGL}_3 = 21 - 1 - 8 = 12$, because the automorphism group of a smooth quintic pair is finite. By Corollary 13.6.15 it is projective. Examples 13.6.12 and 13.6.13 compute two of its points, one on $\mathbb{P}^2$ and one on $\mathbb{P}(1, 1, 4)$.

### Proof

*Proof of Theorem 13.6.14.* By Theorem 13.5.2 there is an integer $r$ with the properties assumed in Theorem 13.4.24, so $\mathcal{SP}(n, \mathbf{a}, v) \cong [H/\mathrm{PGL}_{N+1}]$ with $H$ a scheme over $k$. By Proposition 13.5.3 the Hilbert polynomials take finitely many values, so $H$ is of finite type and the stack is of finite type. By Theorem 13.4.25 the stack is Deligne-Mumford. By Corollary 13.5.9 it is proper, and its coarse moduli space $SP(n, \mathbf{a}, v)$ exists and is a proper algebraic space. By Theorem 13.5.16 this space is a projective scheme. $\square$

*Proof of Corollary 13.6.15.* The set $\overline{U}$ is closed in the projective scheme $SP(n, \mathbf{a}, v)$, so with the reduced structure it is a closed subscheme of a projective scheme, hence projective. Let $x \in \overline{U} \setminus U$. Since $U$ is locally closed, it is open in $\overline{U}$, and $x$ lies in the closure of $U$. So there is a morphism $\gamma \colon \operatorname{Spec} R \to \overline{U}$ from the spectrum of a discrete valuation ring $R$, essentially of finite type over $k$, with closed point mapping to $x$ and generic point mapping into $U$. The generic point of $\operatorname{Spec} R$ maps to a point of the coarse space; after a finite extension of the fraction field $K$ of $R$, this point comes from a stable pair over $K$, because the map from the stack to its coarse space is a universal homeomorphism with finite stabilizers. After replacing $R$ by its normalization in this extension, Theorem 13.5.8 gives a stable family over $R$ whose generic fibre is this pair. Its closed fibre maps to a point of $\overline{U}$, and this point equals $x$ because $SP(n, \mathbf{a}, v)$ is separated and both extensions of the generic point agree. $\square$

The statements of Examples 13.6.16 to 13.6.19 are proved where they are made.

### Exercises

1. (A) Show that for $n = 1$, $g = 1$ and one point of weight $1$, the volume is $v = 1$, and that the coarse space of $\mathcal{SP}(1, (1), 1)$ is the $j$-line $\overline{M}_{1,1} \cong \mathbb{P}^1$.
2. (A) Show that the stack $\overline{\mathcal{M}}_2$ is not a scheme by finding a stable curve of genus $2$ with a nontrivial automorphism, and explain why the coarse space is still a scheme.
3. (A) Compute $K^2$, $p_g$ and $\chi(\mathcal{O})$ for a smooth quintic surface, and check Noether's formula $12\chi(\mathcal{O}_S) = K_S^2 + e(S)$ with $e(S) = 55$.
4. (B) Show that the closure $\overline{U}$ of Example 13.6.18 is irreducible.
5. (B) For plane quartics and $c = \frac34 + \varepsilon$ with $\varepsilon$ small, show that $K_{\mathbb{P}^2} + cC$ is ample with volume $16\varepsilon^2$, and that $(\mathbb{P}^2, cC)$ is stable exactly when $C$ is reduced with only nodes and cusps. Find the largest $\varepsilon$ for which this holds.
6. (C) Let $B$ be a smooth projective curve and $(X, \Delta) \to B$ a stable family in $\mathcal{SP}(n, \mathbf{a}, v)$ whose fibres over distinct points are not isomorphic. Show that the induced morphism $B \to SP(n, \mathbf{a}, v)$ is finite, and deduce from Theorem 13.5.16 that $\deg \lambda_m > 0$ on $B$ for $m$ large and divisible.

### Lean

None of the statements of this section is in Lean. A formal statement of Theorem 13.6.14 needs algebraic stacks, coarse moduli spaces and slc pairs, and Mathlib has none of these.

### Notes and history

The construction of moduli of stable surfaces began with Kollár and Shepherd-Barron (KSB88) and was completed by the work collected in Kollár's book (Kol23). Kovács gives a survey of the same story (Kov09). Boundedness is due to Hacon, McKernan and Xu (HMX18), and the projectivity uses the ampleness lemma of Kollár with the semipositivity of Fujino (Fuj18) and of Kovács and Patakfalvi (KP17).

The theory continues in later volumes. Volume 14, on K-stability and K-moduli of Fano varieties, treats the opposite sign: for $c < \frac3d$ the divisor $-(K_{\mathbb{P}^2} + cC)$ is ample, and the moduli of log Fano pairs $(\mathbb{P}^2, cC)$ uses K-stability in place of the slc condition, with its own wall crossing as $c$ moves up to $\frac3d$. Volume 16, The 2026 frontier: generalized pairs, Kähler spaces, 4-folds, reports on the extension of the minimal model program to generalized pairs and to Kähler spaces, on which moduli questions for these objects depend. Volume 17, Open problems, lists the open questions; for moduli they include the explicit description of boundaries such as that of the quintic surfaces in Example 13.6.18, and the construction of projective moduli of stable pairs in positive characteristic, where the methods of Volume 11 are needed and the theory is not complete.
