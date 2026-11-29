---
title: Splinters and the absolute integral closure
nodes: []
sources: [And18, Bha20, HH92, BMP23, Fed83, AM69]
reads_with: []
requires: [P1.4, 5.1, 5.6]
level: advanced
kind: theorem
status: drafted
drafted_by: writer@claude-opus-5-5
reviewed_by: []
---
## Splinters and the absolute integral closure

### Statement

In characteristic $p$ the minimal model program replaces vanishing theorems by the Frobenius: F-splittings, strongly F-regular singularities and test ideals, as in the toolkit chapter of this volume. Over a mixed characteristic base, such as $\mathbb{Z}_p$, there is no Frobenius endomorphism. Its replacement is the collection of all finite covers at once, packaged in the absolute integral closure $R^+$. This section sets up the algebra: splinters, the direct summand theorem, and Bhatt's theorem that $R^+$ is Cohen-Macaulay after $p$-adic completion. The perfectoid methods behind the last two are stated as black boxes.

**Definition 11.5.1 (the absolute integral closure and splinters).** Let $R$ be a noetherian domain with fraction field $K$, and fix an algebraic closure $\overline{K}$.

1. The *absolute integral closure* $R^+$ is the integral closure of $R$ in $\overline{K}$. It is the union of the finite extension domains $R \subseteq S \subseteq \overline{K}$.
2. $R$ is a *splinter* if for every finite ring map $R \to S$ that is injective, there is an $R$-linear map $\sigma \colon S \to R$ with $\sigma(1) = 1$.

A finite injective $R \to S$ makes $R$ a direct summand of $S$ as an $R$-module exactly when such a $\sigma$ exists, since then $S = R \oplus \ker \sigma$. Since every finite extension domain of $R$ embeds in $R^+$, a splinter is a ring that is a direct summand of each finite piece of $R^+$.

**Proposition 11.5.2 (splinters in characteristic $0$).** Let $R$ be a noetherian normal domain containing $\mathbb{Q}$. Then $R$ is a splinter.

Lean: not yet in Lean.

**Lemma 11.5.3 (splinters are normal).** Let $R$ be an excellent noetherian domain that is a splinter. Then $R$ is normal.

Lean: not yet in Lean.

**Lemma 11.5.4 (splinters are F-split).** Let $R$ be a noetherian domain of characteristic $p$ that is F-finite, that is, the Frobenius $F \colon R \to R$ makes $R$ a finite module over itself. If $R$ is a splinter, then $R$ is F-split in the sense of Definition 5.6.9.

Lean: not yet in Lean.

So in characteristic $0$ the splinter condition is just normality, while in characteristic $p$ it is at least as strong as F-splitting. In characteristic $p$, splinters are in fact strongly F-regular when $R$ is $\mathbb{Q}$-Gorenstein; this is a theorem of the theory of tight closure that the section does not use. In mixed characteristic the splinter condition is the starting point of the theory of BMP23.

**Theorem 11.5.5 (the direct summand theorem, black box).** Every regular noetherian ring is a splinter. In characteristic $p$ this is due to Hochster; in mixed characteristic it was proved by André (And18) with perfectoid methods, and Bhatt later proved a derived form, in which $R \to R\Gamma(Y, \mathcal{O}_Y)$ splits in the derived category for every proper surjective $Y \to \operatorname{Spec} R$.

Lean: not yet in Lean.

**Theorem 11.5.6 (Bhatt, $R^+$ is Cohen-Macaulay, black box).** Let $(R, \mathfrak{m})$ be an excellent noetherian local domain of dimension $d$ with $p \in \mathfrak{m}$. Then the $p$-adic completion $\widehat{R^+}$ of $R^+$ is a big Cohen-Macaulay $R$-algebra: every system of parameters of $R$ is a regular sequence on $\widehat{R^+}$ (Bha20). In characteristic $p$, where $p = 0$ in $R$, the ring $R^+$ itself is a big Cohen-Macaulay algebra, by Hochster and Huneke (HH92).

Lean: not yet in Lean.

Bhatt's paper also proves a global form: for a proper scheme over a $p$-adically complete base and a semiample and big line bundle $L$, the classes of the cohomology of $L^{-1}$ modulo $p^n$ below the top degree die on a suitable finite cover. This is Kodaira vanishing up to finite covers, and it is the replacement for the Frobenius in the mixed characteristic program.

### Proof in words

In characteristic $0$ every finite extension of a normal domain has a trace, and dividing the trace by the degree splits the inclusion. That is Proposition 5.1.5 in geometric form, and it is the reason why the characteristic $0$ theory never needs splinters. The trace fails exactly when the characteristic divides the degree, for instance for the Frobenius in characteristic $p$, and Lemma 11.5.4 shows that splitting all finite covers in characteristic $p$ includes splitting the Frobenius.

Lemma 11.5.3 is the opposite inequality: a splinter splits off its normalization, and a direct summand of a normal domain inside its fraction field is the whole normalization. So the property is a condition on singularities of normal rings.

The direct summand theorem and Bhatt's theorem are deep, and their proofs are not given. Both rest on perfectoid rings: one adjoins compatible $p$-power roots of $p$ and of a system of parameters, passes to a perfectoid algebra, where an almost purity theorem controls finite étale covers, and comes back by a careful almost mathematics argument.

### Examples

**Example 11.5.7 (the cusp is not a splinter).** Let $R = k[t^2, t^3] \subseteq S = k[t]$ for a field $k$ of any characteristic. The extension is finite, generated by $1$ and $t$, and $R$ is an excellent domain that is not normal, since $t = t^3/t^2$ is integral over $R$ and not in $R$. By Lemma 11.5.3, $R$ is not a splinter. Directly, if $\sigma \colon S \to R$ were $R$-linear with $\sigma(1) = 1$, then $t^2 \sigma(t) = \sigma(t^3) = t^3 \sigma(1) = t^3$, so $\sigma(t) = t \notin R$, a contradiction.

**Example 11.5.8 (a quadratic extension in characteristics $0$ and $2$).** Let $R = k[x] \subseteq S = k[y]$ with $x = y^2$. The ring $S$ is free over $R$ with basis $1, y$, and the trace of $a + by$, with $a, b \in R$, is $2a$. If $\operatorname{char} k \ne 2$, the map $\frac12 \operatorname{Tr}$ is a splitting. If $\operatorname{char} k = 2$, the trace vanishes identically, but the projection $a + by \mapsto a$ is still an $R$-linear splitting, as Theorem 11.5.5 predicts for the regular ring $R$. In characteristic $2$ this extension is the Frobenius of $R$, $S = R^{1/2}$, and the projection is the standard Frobenius splitting of the affine line.

**Example 11.5.9 (the Fermat cubic cone).** Let $R = k[x, y, z]_{(x, y, z)}/(x^3 + y^3 + z^3)$. If $\operatorname{char} k = 0$, then $R$ is normal, as the localization of the cone over a smooth curve, and Proposition 11.5.2 shows that it is a splinter. If $\operatorname{char} k = 2$, then $f = x^3 + y^3 + z^3$ lies in $\mathfrak{m}^{[2]} = (x^2, y^2, z^2)$, so $f^{p-1} = f \in \mathfrak{m}^{[2]}$, and $R$ is not F-split by Fedder's criterion, Theorem 5.6.11. By Lemma 11.5.4, $R$ is not a splinter in characteristic $2$. The same ring is normal in both cases: the splinter condition sees the characteristic, and normality does not.

### Proof

*Proof of Proposition 11.5.2.* Let $R \to S$ be finite and injective, and regard $R$ as a subring of $S$. Since $S$ is integral over $R$, lying over, Theorem P1.4.12, gives a prime $\mathfrak{q}$ of $S$ with $\mathfrak{q} \cap R = 0$. Then $T = S/\mathfrak{q}$ is a domain, finite over $R$, and $R \to T$ is injective. A splitting of $R \to T$ composed with $S \to T$ is a splitting of $R \to S$, so it suffices to split $R \to T$.

Let $K \subseteq L$ be the fraction fields of $R$ and $T$, and $d = [L : K]$, which is finite since $T$ is finite over $R$. For $t \in L$ let $\operatorname{Tr}(t) = \operatorname{Tr}_{L/K}(t)$, the trace of multiplication by $t$ on the $K$-vector space $L$; it is $K$-linear and $\operatorname{Tr}(1) = d$. If $t \in T$, then $t$ is integral over $R$, so its minimal polynomial over $K$ has coefficients in $R$, because $R$ is normal (AM69, Proposition 5.15). The characteristic polynomial of multiplication by $t$ is a power of the minimal polynomial, so its coefficients lie in $R$, and in particular $\operatorname{Tr}(t) \in R$. Since $\mathbb{Q} \subseteq R$, $d$ is invertible in $R$, and $\sigma = \frac1d \operatorname{Tr} \colon T \to R$ is $R$-linear with $\sigma(1) = 1$. $\square$

*Proof of Lemma 11.5.3.* Since $R$ is excellent, its normalization $R^N$ in its fraction field $K$ is a finite $R$-module, and $R \to R^N$ is injective. Let $\sigma \colon R^N \to R$ be an $R$-linear map with $\sigma(1) = 1$. For $x \in R^N$, write $x = a/b$ with $a, b \in R$ and $b \ne 0$. Then $bx = a \in R$, and
$$b\, \sigma(x) = \sigma(bx) = \sigma(a \cdot 1) = a\, \sigma(1) = a,$$
so $\sigma(x) = a/b = x$ in $K$. Hence $x = \sigma(x) \in R$, and $R^N = R$. $\square$

*Proof of Lemma 11.5.4.* Since $R$ is a domain, it is reduced and the Frobenius $F \colon R \to F_* R$, $r \mapsto r^p$, is injective. By F-finiteness, $F_* R$ is a finite $R$-module. So $R \to F_* R$ is finite and injective, and the splinter property gives an $R$-linear $\sigma \colon F_* R \to R$ with $\sigma(F(1)) = \sigma(1) = 1$, which is a Frobenius splitting. $\square$

### Exercises

1. (A) Show that a direct summand, as a module, of a normal domain $S$ that is a subring $R \subseteq S$ with $S$ integral over $R$ and $\operatorname{Frac} R = \operatorname{Frac} S$ is equal to $S$, and compare with the proof of Lemma 11.5.3.
2. (A) Let $R = k[x^2, xy, y^2] \subseteq S = k[x, y]$ with $\operatorname{char} k \ne 2$. Show that $R$ is the ring of invariants of $(x, y) \mapsto (-x, -y)$ and that the Reynolds operator $\frac12(s + g \cdot s)$ is a splitting of $R \to S$.
3. (B) Redo Exercise 2 in characteristic $2$: show that $R \to S$ still splits, by projecting onto the monomials of even total degree, and deduce nothing about Proposition 11.5.2, whose hypothesis fails.
4. (B) Let $R$ be a splinter and $\mathfrak{p}$ a prime of $R$. Show that $R_\mathfrak{p}$ is a splinter: a finite extension of $R_\mathfrak{p}$ is the localization of a finite extension of $R$.
5. (B) Show that the Fermat cubic cone of Example 11.5.9 is F-split in characteristic $7$, by finding a monomial of $f^6$ outside $\mathfrak{m}^{[7]}$ with nonzero coefficient, and decide its F-splitting in characteristic $5$.
6. (C) Let $R = \mathbb{Z}_p$ and $S_n = \mathbb{Z}_p[p^{1/p^n}]$. Show that $S_n$ is free over $R$ with basis $1, \pi, \dots, \pi^{p^n - 1}$, $\pi = p^{1/p^n}$, compute the trace of $\pi^i$, and show that the image of the trace $S_n \to R$ is $p^n R$. Conclude that $\frac{1}{p^n} \operatorname{Tr}$ is a splitting over $\mathbb{Q}_p$ but not over $\mathbb{Z}_p$, while the projection onto the coefficient of $1$ splits over $\mathbb{Z}_p$.

### Lean

The statements of this section are not in Lean. Proposition 11.5.2 and Lemma 11.5.3 are elementary commutative algebra and are close to results of Mathlib on the trace and on integral closures; the direct summand theorem and Bhatt's theorem are far from any formal library.

### Notes and history

The direct summand conjecture is due to Hochster, who proved it in equal characteristic. André proved it in mixed characteristic with perfectoid spaces (And18), and Bhatt gave a second proof and a derived version, in a paper not used here. Hochster and Huneke proved that $R^+$ is a big Cohen-Macaulay algebra in characteristic $p$ (HH92), and Bhatt proved the mixed characteristic analogue after $p$-adic completion (Bha20); his paper is cited as a preprint here. The use of these results for the minimal model program is due to Bhatt, Ma, Patakfalvi, Schwede, Tucker, Waldron and Witaszek (BMP23), treated in the next two sections. Fedder's criterion is from Fed83.
