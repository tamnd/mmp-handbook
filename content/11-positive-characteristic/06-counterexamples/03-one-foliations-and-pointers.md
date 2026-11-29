---
title: 1-foliations and what remains open
nodes: []
sources: [Eke87, Ber24, BWX26, HW22b, BMP23]
reads_with: []
requires: [P1.4, 5.6]
level: advanced
kind: theorem
status: drafted
drafted_by: writer@claude-opus-5-5
reviewed_by: []
---
## 1-foliations and what remains open

### Statement

In characteristic $p$, purely inseparable morphisms of height one are described by 1-foliations, subsheaves of the tangent sheaf closed under the Lie bracket and $p$-th powers. They give a source of varieties that do not occur in characteristic $0$, and a minimal model program for 1-foliations has been proposed; Bernasconi showed that it fails in general. This section defines 1-foliations, states Ekedahl's correspondence, computes two examples on the plane, states Bernasconi's counterexamples, and ends the volume with pointers to the frontier and the open problems.

Throughout, $k$ is a field of characteristic $p > 0$ and $X$ a normal variety over $k$, with tangent sheaf $T_X = \mathcal{H}om(\Omega_{X/k}, \mathcal{O}_X)$, the sheaf of $k$-derivations of $\mathcal{O}_X$. For a derivation $D$, the $p$-th power $D^p$, the composite of $D$ with itself $p$ times, is again a derivation, by the Leibniz rule and the vanishing of $\binom{p}{i}$ in $k$ for $0 < i < p$.

**Definition 11.6.17 (1-foliation).** A *1-foliation* on $X$ is a saturated subsheaf $\mathcal{F} \subseteq T_X$ that is closed under the Lie bracket and under $p$-th powers: $[D, D'] \in \mathcal{F}$ and $D^p \in \mathcal{F}$ for local sections $D, D'$ of $\mathcal{F}$. Its *annihilator* is the subsheaf of rings $\mathcal{O}_X^{\mathcal{F}} = \{ f \in \mathcal{O}_X : D(f) = 0 \text{ for all } D \in \mathcal{F} \}$, The quotient $X / \mathcal{F}$ is the scheme with the topological space of $X$ and the structure sheaf $\mathcal{O}_X^{\mathcal{F}}$. The inclusion $\mathcal{O}_X^{\mathcal{F}} \subseteq \mathcal{O}_X$ gives a morphism $X \to X / \mathcal{F}$.

**Theorem 11.6.18 (Ekedahl, black box).** Let $X$ be a normal variety over a perfect field $k$ of characteristic $p$. The map $\mathcal{F} \mapsto (X \to X/\mathcal{F})$ is a bijection between 1-foliations on $X$ and finite purely inseparable morphisms $X \to Y$ to normal varieties $Y$ through which the Frobenius $X \to X^{(p)}$ factors, that is, of height at most one. The degree of $X \to X/\mathcal{F}$ is $p^{\operatorname{rank} \mathcal{F}}$, and on the locus where $X$ is smooth and $\mathcal{F}$ is a subbundle with locally free quotient, $K_X = \pi^* K_{X/\mathcal{F}} + (p - 1) K_{\mathcal{F}}$ for $\pi \colon X \to X/\mathcal{F}$ and $K_{\mathcal{F}} = -c_1(\mathcal{F})$ (Eke87).

Lean: not yet in Lean.

**Proposition 11.6.19 (two foliations on the plane).** Let $k$ be a field of characteristic $p$, $A = k[x, y]$, and $D_1 = \partial_x$, $D_2 = x \partial_x$. Then $D_1^p = 0$ and $D_2^p = D_2$, so $\mathcal{O} D_1$ and $\mathcal{O} D_2$ are closed under the Lie bracket and $p$-th powers. Both have annihilator $A^{D_1} = A^{D_2} = k[x^p, y]$, the extension $k[x^p, y] \subseteq A$ is free of rank $p$, and $\mathcal{O} D_1$ is the saturation of $\mathcal{O} D_2$, so both define the same 1-foliation.

Lean: not yet in Lean.

**Theorem 11.6.20 (Bernasconi, black box).** In positive characteristic, the statements of the minimal model program in the form proposed for 1-foliations of rank one on 3-folds fail in general. Ber24 gives explicit counterexamples.

Lean: not yet in Lean.

### Proof in words

Ekedahl's correspondence is the inseparable form of Galois theory: a subfield $K'$ of $K = k(X)$ containing $K^p$ is the field of constants of the derivations of $K$ vanishing on $K'$, Jacobson's theorem, and the correspondence globalizes it to normal varieties. The computation of Proposition 11.6.19 is the simplest case: the Frobenius $\mathbb{A}^2 \to \mathbb{A}^{2, (p)}$ has degree $p^2$ and factors through $\mathbb{A}^2 \to \operatorname{Spec} k[x^p, y]$, of degree $p$, which is the quotient by the foliation of lines parallel to the $x$-axis. Multiplying a generator by $x$ does not change the annihilator, which is why 1-foliations are defined as saturated subsheaves.

### Examples

**Example 11.6.21 (the canonical bundle formula for the plane).** For the foliation $\mathcal{F} = \mathcal{O} \partial_x$ on $X = \mathbb{A}^2$ of Proposition 11.6.19, $\mathcal{F}$ is a trivial subbundle of $T_X$ with trivial quotient $\mathcal{O} \partial_y$, so $K_{\mathcal{F}} = 0$, and $X / \mathcal{F} = \operatorname{Spec} k[x^p, y] \cong \mathbb{A}^2$. The formula of Theorem 11.6.18 reads $0 = \pi^* 0 + (p - 1) \cdot 0$, as it must on $\mathbb{A}^2$.

**Example 11.6.22 (a rank one foliation on $\mathbb{P}^2$).** Let $X = \mathbb{P}^2$ with homogeneous coordinates $X_0, X_1, X_2$ and affine coordinates $x = X_1 / X_0$, $y = X_2 / X_0$. The derivation $\partial_x$ is the restriction of the global vector field $v = X_0 \partial / \partial X_1$ of the translations $x \mapsto x + s$. The field $v$ vanishes along the line $X_0 = 0$, so it is a section of $T_X(-1)$, and the saturation of $\mathcal{O}_X v$ is the image of $\mathcal{O}_X(1) \to T_X$. This is the foliation by the lines through the point $[0 : 1 : 0]$, with $K_{\mathcal{F}} = -H$ for a line $H$. It is closed under $p$-th powers, by Proposition 11.6.19 on the affine chart, and so it is a 1-foliation. Its quotient is a purely inseparable morphism of degree $p$ to a normal surface, by Theorem 11.6.18.

### Proof

*Proof of Proposition 11.6.19.* For $n \ge 0$, $\partial_x^p (x^n) = n (n - 1) \cdots (n - p + 1) x^{n - p}$, interpreted as $0$ for $n < p$. The product of $p$ consecutive integers is divisible by $p$, so $\partial_x^p(x^n) = 0$ in $k$, and $\partial_x^p$ kills $x^n y^m$ for all $n, m$, so $D_1^p = 0$. The derivation $D_2 = x \partial_x$ acts on the monomial $x^n y^m$ by multiplication by $n$, so $D_2^p$ acts by $n^p$, and $n^p \equiv n \pmod p$ by Fermat's little theorem. So $D_2^p = D_2$.

A rank one subsheaf $\mathcal{O} D$ is closed under the bracket, since $[fD, gD] = (f D(g) - g D(f)) D$. It is closed under $p$-th powers, since $(fD)^p = f^p D^p + (fD)^{p-1}(f) D$ by Hochschild's formula, and $D^p \in \mathcal{O} D$ in both cases.

The kernel of $D_2$ is spanned by the monomials $x^n y^m$ with $p \mid n$, and so is the kernel of $D_1$, since $D_1(x^n y^m) = n x^{n-1} y^m$ and distinct monomials have distinct images. Both kernels are $k[x^p, y]$, and $A = \bigoplus_{i = 0}^{p-1} x^i k[x^p, y]$ is free of rank $p$ over it. Finally $\mathcal{O} D_2 = x \mathcal{O} D_1 \subseteq \mathcal{O} D_1$ has quotient $\mathcal{O} / x \mathcal{O}$, a torsion sheaf, and $\mathcal{O} D_1$ is saturated in $T_{\mathbb{A}^2} = \mathcal{O} \partial_x \oplus \mathcal{O} \partial_y$, being a direct summand. So $\mathcal{O} D_1$ is the saturation of $\mathcal{O} D_2$. $\square$

### Exercises

1. (A) Show that $D^p$ is a derivation for every derivation $D$ of a ring of characteristic $p$, by expanding $D^p(fg)$ with the Leibniz rule.
2. (A) Let $p$ be odd. Compute the annihilator of $D = y \partial_x - x \partial_y$ on $k[x, y]$, and show that $D^p \in k[x, y] D$. Show that this fails for $p = 2$.
3. (B) Show that the Frobenius $F \colon \mathbb{A}^2 \to \mathbb{A}^{2, (p)}$ corresponds under Theorem 11.6.18 to the foliation $\mathcal{F} = T_{\mathbb{A}^2}$, and check the degree $p^2$.
4. (B) Let $D = \partial_x + x^{p-1} \partial_y$ on $k[x, y]$. Compute $D^p$, decide whether $\mathcal{O} D$ is a 1-foliation, and find its annihilator.
5. (B) Using the formula of Theorem 11.6.18, compute $K_{X / \mathcal{F}}$ for the foliation of Example 11.6.22, and decide whether the quotient surface is a del Pezzo surface.
6. (C) Let $X$ be a smooth surface and $\mathcal{F}$ a 1-foliation of rank one with $K_{\mathcal{F}}$ not nef. Explain why the existence of a $K_{\mathcal{F}}$-negative curve is a cone theorem statement, and why Theorem 11.6.20 concerns 3-folds rather than surfaces.

### Lean

The statements of this section are not in Lean. Derivations and the Lie bracket of derivations are in Mathlib, and 1-foliations and Ekedahl's correspondence are not.

### Notes and history

1-foliations and the correspondence with purely inseparable morphisms of height one are due to Ekedahl (Eke87), after Jacobson's inseparable Galois theory for fields. Bernasconi's counterexamples to the minimal model program for 1-foliations are in Ber24.

The volume ends here. Volume 16 of this handbook records the frontier of the subject. It includes these questions: the 3-fold program in characteristics $2$ and $3$; abundance for klt 3-folds in characteristic $p > 5$ in the cases that the table of the chapter on small characteristics leaves open (the claim of BWX26 for $p > 42$ is still to be checked); the mixed characteristic program in dimension $4$, and in small residue characteristics outside the semistable case; and the program for 4-folds in positive characteristic, where the existence of flips is open. Volume 17 states these as open problems. It adds the singularity questions of the previous section: the normality of plt centres of 3-folds in characteristics $3$ and $5$, to the extent that Ber19 does not settle it, and the rationality of klt 3-fold singularities for small $p$. The mixed characteristic statements rest on BMP23. The low characteristic statements rest on HW22b.
