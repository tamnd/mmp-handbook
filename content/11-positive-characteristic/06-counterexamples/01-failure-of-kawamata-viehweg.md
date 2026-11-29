---
title: The failure of Kawamata-Viehweg vanishing
nodes: []
sources: [Ray78, Muk13, CT18, Ber21, ABL22, Har77]
reads_with: []
requires: [5.6, P5.9, P5.12, P7.11]
level: advanced
kind: theorem
status: drafted
drafted_by: writer@claude-opus-5-5
reviewed_by: []
---
## The failure of Kawamata-Viehweg vanishing

### Statement

In characteristic $0$ the minimal model program is driven by the Kawamata-Viehweg vanishing theorem. In characteristic $p$ it fails in three ways that matter for this volume. Kodaira vanishing fails on Raynaud's surfaces (Theorem P7.11.4). Kawamata-Viehweg vanishing for $\mathbb{Q}$-divisors fails on smooth rational surfaces in every characteristic (Counterexample 5.6.8, after CT18). Kawamata-Viehweg vanishing fails on klt del Pezzo surfaces in characteristics $2$, $3$ and $5$, so the bound of Theorem 5.6.15 is optimal. This section states the last failure for $p = 3$, and proves the positive statement that the rational surface counterexamples cannot be improved to counterexamples to Kodaira vanishing for $p \ge 3$.

Throughout, $k$ is an algebraically closed field of characteristic $p > 0$.

**Definition 11.6.1 (Kawamata-Viehweg vanishing on a surface).** A normal projective surface $X$ over $k$ *satisfies Kawamata-Viehweg vanishing* if for every $\mathbb{Q}$-Cartier Weil divisor $D$ on $X$ with $D - K_X$ nef and big, $H^i(X, \mathcal{O}_X(D)) = 0$ for $i > 0$. A smooth projective variety $X$ of dimension $d$ *satisfies Kodaira vanishing* if $H^i(X, L^{-1}) = 0$ for $i < d$ and every ample line bundle $L$, equivalently, by Serre duality, $H^i(X, \omega_X \otimes L) = 0$ for $i > 0$.

**Theorem 11.6.2 (Bernasconi, black box).** Over an algebraically closed field of characteristic $3$ there is a klt del Pezzo surface $X$ and a Weil divisor $D$ on $X$ with $D - K_X$ nef and big such that $H^1(X, \mathcal{O}_X(D)) \ne 0$ (Ber21).

Lean: not yet in Lean.

The counterexamples for $p = 2$ and $p = 5$ are in ABL22; together with Theorem 5.6.15 they show that Kawamata-Viehweg vanishing holds on every klt del Pezzo surface exactly when $p > 5$.

**Lemma 11.6.3 (blow-ups lift to $W_2$).** Let $\mathcal{X}$ be a smooth projective scheme over $W_2(k)$ with special fibre $X$, and $x \in X$ a closed point. Then there is a smooth projective scheme $\mathcal{Y}$ over $W_2(k)$ whose special fibre is the blow-up $\operatorname{Bl}_x X$.

Lean: not yet in Lean.

**Proposition 11.6.4 (Kodaira vanishing on rational surfaces).** Let $p \ge 3$ and $X$ a smooth projective rational surface over $k$. Then $X$ lifts to $W_2(k)$, and $X$ satisfies Kodaira vanishing: $H^i(X, L^{-1}) = 0$ for $i < 2$ and every ample line bundle $L$.

Lean: not yet in Lean.

### Proof in words

A smooth rational surface is obtained from $\mathbb{P}^2$ or from a Hirzebruch surface $\mathbb{F}_n$ by blowing up points, by the minimal model program for surfaces and the classification of minimal rational surfaces. The minimal ones are toric, defined over $\mathbb{Z}$, so they lift to $W_2(k)$. A closed point of the special fibre of a smooth $W_2(k)$-scheme lifts to a section, by the infinitesimal lifting property of smooth morphisms, and the blow-up of the section is a smooth lift of the blow-up of the point. So every smooth rational surface lifts to $W_2(k)$, and since its dimension $2$ is smaller than $p$, Deligne-Illusie vanishing gives Kodaira vanishing.

The Cascini-Tanaka surfaces of Counterexample 5.6.8 therefore violate only the $\mathbb{Q}$-divisor form of the theorem: the failure comes from the round-up of a fractional part on a surface where Kodaira vanishing holds. By Proposition 5.6.1, any failure of Kodaira vanishing on a smooth surface would show up as a non-injective Frobenius on some $H^1(X, L^{-p^e})$, and Proposition 11.6.4 says this does not happen on rational surfaces for $p \ge 3$.

### Examples

**Example 11.6.5 (toric surfaces and $p = 2$).** Let $X$ be a smooth projective toric surface over $k$, for instance $\mathbb{P}^2$ blown up at the three coordinate points. By Proposition P7.11.18, $X$ is F-split in every characteristic, including $p = 2$, and by Theorem P7.11.17 it satisfies Kodaira vanishing. The proof of Proposition 11.6.4 does not reach $p = 2$, because Theorem P7.11.10 needs $\dim X < p$; for toric surfaces the F-splitting replaces it.

**Example 11.6.6 (a Kawamata-Viehweg computation on $\mathbb{P}^2$).** Let $X = \mathbb{P}^2$ and $D = \frac12 (L_1 + L_2 + L_3)$ for three lines in general position. Then $D$ is ample, its fractional part has simple normal crossings, and $K_X + \lceil D \rceil = \mathcal{O}(-3 + 3) = \mathcal{O}_X$, whose higher cohomology vanishes. So the integral form $H^i(X, K_X + \lceil D \rceil) = 0$ of Kawamata-Viehweg vanishing holds here in every characteristic, as it does on $\mathbb{P}^2$ for every $\mathbb{Q}$-divisor, since $H^1(\mathbb{P}^2, \mathcal{O}(m)) = 0$ for all $m$ and $H^2(\mathbb{P}^2, \mathcal{O}(m)) = 0$ for $m > -3$ (Har77, Theorem III.5.1). The Cascini-Tanaka counterexamples need many blow-ups, so that $\operatorname{Pic}$ is large enough to carry a nef and big $\mathbb{Q}$-divisor whose round-up has an $H^1$.

**Example 11.6.7 (why the failure matters for the program).** In characteristic $0$, the base point free theorem for a klt pair is proved by Kawamata-Viehweg vanishing applied to $mL - (K_X + \Delta)$ on a log resolution, with a fractional boundary. Let $X$ and $D$ be as in Theorem 11.6.2, $A$ an ample Cartier divisor on $X$, $Z = \operatorname{Spec} \bigoplus_{m \ge 0} H^0(X, \mathcal{O}_X(mA))$ the cone with vertex $z$, and $D_Z$ the cone over $D$, a Weil divisor on $Z$. As in Proposition 5.6.3, the local cohomology $H^2_z(Z, \mathcal{O}_Z(D_Z))$ is $\bigoplus_{m \in \mathbb{Z}} H^1(X, \mathcal{O}_X(D + mA))$, which contains $H^1(X, \mathcal{O}_X(D)) \ne 0$, so the reflexive sheaf $\mathcal{O}_Z(D_Z)$ is not Cohen-Macaulay at $z$. Cohomological statements about the cone, which characteristic $0$ derives from vanishing on $X$, are not available. This is one reason the program in characteristic $p$ proves base point freeness through Keel's theorem and through F-regularity, and not through vanishing.

### Proof

*Proof of Lemma 11.6.3.* Write $S_0 = \operatorname{Spec} k \subseteq S = \operatorname{Spec} W_2(k)$, a closed immersion defined by the square-zero ideal $pW_2(k)$. The point $x$ gives a morphism $\operatorname{Spec} k \to \mathcal{X}$ over $S$. Since $\mathcal{X} \to S$ is smooth, the infinitesimal lifting criterion, applied to an affine open neighbourhood of $x$, gives a morphism $\sigma \colon S \to \mathcal{X}$ over $S$ that restricts to $x$ on $S_0$. It is a section of the separated morphism $\mathcal{X} \to S$, so a closed immersion.

Near $x$, choose $t_1, t_2 \in \mathcal{O}_{\mathcal{X}}$ vanishing on $\sigma$ whose differentials form a basis of $\Omega_{\mathcal{X}/S}$ at $x$. They define an étale morphism $U \to \mathbb{A}^2_S$ on a neighbourhood $U$ of $x$, under which $\sigma$ is the preimage of the zero section, and $\sigma(S) \cap U = \{t_1 = t_2 = 0\}$ after shrinking $U$. Let $\mathcal{Y} = \operatorname{Bl}_{\sigma(S)} \mathcal{X}$. Blowing up commutes with flat base change, so $\mathcal{Y}|_U$ is the pullback of the blow-up of the zero section of $\mathbb{A}^2_S$, which is the product of $S$ with $\operatorname{Bl}_0 \mathbb{A}^2_{\mathbb{Z}}$ and so smooth over $S$, and $\mathcal{Y}$ is an isomorphism to $\mathcal{X}$ elsewhere. Since $\mathbb{A}^2_S \to S$ restricts to $\mathbb{A}^2_k$ with the zero section restricting to the origin, the special fibre of $\mathcal{Y}$ is $\operatorname{Bl}_x X$. Projectivity is preserved by blowing up. $\square$

*Proof of Proposition 11.6.4.* By the minimal model program for surfaces, Theorem P5.12.21, there is a sequence of blow-downs of $(-1)$-curves $X = X_r \to X_{r-1} \to \dots \to X_0$ with $X_0$ a minimal rational surface, each step the blow-up of a closed point. By Theorem P5.9.20, $X_0$ is $\mathbb{P}^2$ or a Hirzebruch surface $\mathbb{F}_n$ with $n \ne 1$. Both are toric, given by fans and so defined as smooth projective schemes over $\mathbb{Z}$; their base change to $W_2(k)$ lifts $X_0$. By Lemma 11.6.3 applied $r$ times, $X$ lifts to $W_2(k)$.

Since $\dim X = 2 < 3 \le p$, Theorem P7.11.10 applies: for every ample line bundle $L$ on $X$, $H^i(X, L^{-1}) = 0$ for $i < 2$. $\square$

### Exercises

1. (A) Show that $H^0(X, L^{-1}) = 0$ for every ample line bundle $L$ on a normal projective surface in every characteristic, so that Kodaira vanishing on a surface is the statement $H^1(X, L^{-1}) = 0$.
2. (A) Show that the Hirzebruch surface $\mathbb{F}_n$ is defined over $\mathbb{Z}$ as $\mathbb{P}(\mathcal{O} \oplus \mathcal{O}(n))$ over $\mathbb{P}^1_{\mathbb{Z}}$, and deduce that it lifts to $W_2(k)$.
3. (B) Let $X$ be the blow-up of $\mathbb{P}^2$ at $r$ points. Use the Leray spectral sequence of the blow-down and the vanishing of $H^1(\mathbb{P}^2, \mathcal{O}(m))$ to compute $H^1(X, \mathcal{O}_X(\pi^* \mathcal{O}(m) - E))$ for an exceptional curve $E$ and $m \ge 0$.
4. (B) Using Proposition 5.6.1 and Proposition 11.6.4, show that for a smooth rational surface $X$ in characteristic $p \ge 3$ and an ample $L$, the Frobenius pullback $F^* \colon H^1(X, L^{-p^e}) \to H^1(X, L^{-p^{e+1}})$ is injective for every $e \ge 0$.
5. (B) Let $X$ be a smooth projective surface and $D$ a nef and big $\mathbb{Q}$-divisor on $X$ with $D$ integral. Show that Kawamata-Viehweg vanishing for $D$ is implied by Kodaira vanishing when $D$ is ample, and explain why the nef and big case is not.
6. (C) Explain why the proof of Proposition 11.6.4 does not extend to $p = 2$, and show that it extends to every smooth projective surface that is a blow-up of a smooth surface lifting to $W_2(k)$, for $p \ge 3$.

### Lean

The statements of this section are not in Lean. Deligne-Illusie vanishing, Theorem P7.11.10, has no formalisation in the project, and the map has no node for vanishing in positive characteristic.

### Notes and history

Raynaud's counterexample to Kodaira vanishing is Ray78, with the exposition of Muk13. The rational surfaces violating Kawamata-Viehweg vanishing in every characteristic are due to Cascini and Tanaka (CT18). The failure for klt del Pezzo surfaces in characteristic $3$ is Bernasconi's (Ber21). The full picture for klt del Pezzo surfaces, with the positive result for $p > 5$ and the counterexamples in characteristics $2$, $3$ and $5$, is Arvidsson, Bernasconi and Lacini (ABL22). The lifting of blow-ups to $W_2$ is standard, and uses only the infinitesimal lifting criterion for smooth morphisms.
