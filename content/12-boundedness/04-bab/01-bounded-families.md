---
title: Bounded families and the statement of BAB
nodes: [MMB93N0PQZ]
sources: [Bir21, Bir19, KMM92b, Kol96, Har92]
reads_with: []
requires: [4.1, 4.6, 7.2, P3.10, P8.1, P8.3]
level: advanced
kind: theorem
status: drafted
drafted_by: writer@claude-opus-5-5
reviewed_by: []
---
## Bounded families and the statement of BAB

### Statement

Work over an algebraically closed field $k$ of characteristic $0$. A variety is an integral separated scheme of finite type over $k$. For a pair $(X, B)$ and a divisor $E$ over $X$, $A(E, X, B) = 1 + a(E, X, B)$ is the log discrepancy, as in Volume 4.

**Definition 12.4.1 (bounded families).** A set $\mathcal{P}$ of projective varieties is *bounded* if there are schemes $Z$ and $T$ of finite type over $k$ and a projective morphism $Z \to T$ such that every $X \in \mathcal{P}$ is isomorphic to the fibre $Z_t$ over a closed point $t \in T$. The set is *unbounded* otherwise.

The fibres of $Z \to T$ need not be varieties, and not every fibre needs to be in $\mathcal{P}$. A subset of a bounded set is bounded, and a finite union of bounded sets is bounded, by the disjoint union of the bases.

**Definition 12.4.2 ($\epsilon$-lc pairs).** Let $\epsilon \ge 0$. A pair $(X, B)$ is *$\epsilon$-lc* if $A(E, X, B) \ge \epsilon$ for every divisor $E$ over $X$, including the prime divisors on $X$. A variety $X$ is $\epsilon$-lc if $K_X$ is $\mathbb{Q}$-Cartier and $(X, 0)$ is $\epsilon$-lc.

A prime divisor $D$ on $X$ has $A(D, X, B) = 1 - \operatorname{mult}_D B$. So $0$-lc is lc, $\epsilon$-lc for some $\epsilon > 0$ implies klt, and a pair can be $\epsilon$-lc only for $\epsilon \le 1$ when $B \neq 0$ or $X$ has a divisor. In terms of Definition 4.6.16, $(X, B)$ is $\epsilon$-lc if and only if $\operatorname{mld}(W; X, B) \ge \epsilon$ for every closed irreducible $W \subset X$.

**Definition 12.4.3 ($\epsilon$-lc Fano varieties and Fano type).** An *$\epsilon$-lc Fano variety* is a projective $\epsilon$-lc variety $X$ with $-K_X$ ample. A projective variety $X$ is *of Fano type* if there is an effective $\mathbb{Q}$-divisor $B$ such that $(X, B)$ is klt and $-(K_X + B)$ is nef and big.

A Fano variety in the sense of Definition P8.3.18, smooth with $-K_X$ ample, is a $1$-lc Fano variety, since a smooth variety has $\operatorname{mld}(x; X, 0) = \dim X$ at closed points by Theorem 4.6.18 and log discrepancy $1$ at prime divisors.

**Lemma 12.4.4 (the degree criterion).** Fix integers $d \ge 1$ and $r \ge 1$. Let $\mathcal{P}$ be a set of projective varieties of dimension $d$ such that every $X \in \mathcal{P}$ has a very ample Cartier divisor $A$ with $A^d \le r$. Then $\mathcal{P}$ is bounded.

Lean: not yet in Lean.

**Lemma 12.4.5 (embedding dimensions in a bounded family).** Let $\mathcal{P}$ be a bounded set of projective varieties. There is an integer $N$ such that every $X \in \mathcal{P}$ is isomorphic to a closed subvariety of $\mathbb{P}^N$. In particular $\dim_k \mathfrak{m}_x / \mathfrak{m}_x^2 \le N$ for every $X \in \mathcal{P}$ and every closed point $x \in X$.

Lean: not yet in Lean.

**Theorem 12.4.6 (BAB; Birkar; cited).** Fix an integer $d \ge 1$ and a real number $\epsilon > 0$. The $\epsilon$-lc Fano varieties of dimension $d$ form a bounded family.

Node: MMB93N0PQZ · Lean: `MinimalModel.BAB`

This is the main theorem of Birkar (Bir21), with ingredients from Bir19. The structure of the proof is the subject of Section 3. The theorem is cited and is not proved in this volume.

**Theorem 12.4.7 (BAB for pairs; Birkar; cited).** Fix $d \ge 1$ and $\epsilon > 0$. The projective varieties $X$ of dimension $d$ for which there is an effective $\mathbb{R}$-divisor $B$ such that $(X, B)$ is $\epsilon$-lc and $-(K_X + B)$ is nef and big form a bounded family (Bir21).

Lean: not yet in Lean.

Theorem 12.4.6 is the case $B = 0$ of Theorem 12.4.7, since an ample divisor is nef and big. Every variety in Theorem 12.4.7 is of Fano type: perturb $B$ by a small multiple of an effective divisor, as in the proof of Corollary 7.2.6.

**Corollary 12.4.8 (bounded embedding dimension).** Fix $d \ge 1$ and $\epsilon > 0$. There is an integer $N(d, \epsilon)$ such that every closed point of every $\epsilon$-lc Fano variety of dimension $d$ has embedding dimension at most $N(d, \epsilon)$.

Lean: not yet in Lean.

### Proof in words

Lemma 12.4.4 is the standard way to produce bounded families. A very ample divisor of bounded degree embeds $X$ in a projective space whose dimension is bounded by the degree, since a variety that spans $\mathbb{P}^N$ has degree at least $N - \dim X + 1$. The subvarieties of fixed dimension and bounded degree of a fixed projective space have finitely many Hilbert polynomials, and the Hilbert schemes of Part P8 for these polynomials are the base of the family.

Lemma 12.4.5 goes the other way. A projective morphism over an affine base embeds the total space in a projective space over the base, the base of a bounded family is covered by finitely many affine pieces, and the embedding dimension of a closed subscheme of $\mathbb{P}^N$ is at most $N$. So a numerical invariant of the singularities that grows without bound is an obstruction to boundedness. Corollary 12.4.8 is Lemma 12.4.5 applied to the family of Theorem 12.4.6. Section 2 uses Lemma 12.4.5 to show that the cones over rational normal curves are unbounded.

### Examples

**Example 12.4.9 (Fano curves).** A projective normal curve $X$ with $-K_X$ ample has $\deg K_X = 2g - 2 < 0$, so $g = 0$ and $X \cong \mathbb{P}^1$. A curve has no exceptional divisors, so every Fano curve is $1$-lc, and the set of Fano curves is the single point $\{\mathbb{P}^1\}$, bounded by $Z = \mathbb{P}^1 \to T = \operatorname{Spec} k$. Theorem 12.4.6 is trivial for $d = 1$.

**Example 12.4.10 (smooth Fano varieties).** By the theorem of Kollár, Miyaoka and Mori (KMM92b), the smooth Fano varieties of dimension $d$ form a bounded family. Their proof uses the rational connectedness of Theorem P8.3.19 to bound $(-K_X)^d$, and then the boundedness of the Hilbert scheme. A smooth Fano variety is $1$-lc by the remark after Definition 12.4.3, so this is a case of Theorem 12.4.6 with $\epsilon = 1$. In dimension $2$ the family is the ten deformation types of Theorem P5.9.27, treated in Section 2. In dimension $3$ there are $105$ deformation types, by the classification of Iskovskikh and of Mori and Mukai.

**Example 12.4.11 (the classes of singularities).** A terminal or canonical variety has $a(E, X, 0) \ge 0$ for every exceptional $E$ and log discrepancy $1$ at prime divisors on $X$, so it is $1$-lc. A klt variety $X$ is $\epsilon$-lc for some $\epsilon > 0$ that depends on $X$: on a log resolution the minimal log discrepancies are computed by Theorem 4.6.18 and are positive, by Proposition 4.6.17. So every klt Fano variety lies in the family of Theorem 12.4.6 for some $\epsilon$, but the $\epsilon$ is not uniform: by Section 2, the cone $\mathbb{P}(1,1,n)$ is $\frac2n$-lc and not $\epsilon$-lc for any $\epsilon > \frac2n$.

### Proof

*Lemma 12.4.4.* Let $X \in \mathcal{P}$ and $A$ as in the statement. The complete linear system $|A|$ gives a closed immersion $X \to \mathbb{P}^N$ with $N = h^0(X, A) - 1$, by Theorem P3.10.12, and the image is nondegenerate in the sense of Definition P3.10.11: a hyperplane containing the image would be a nonzero section of $A$ that vanishes on $X$. The degree of the image is $A^d \le r$. A nondegenerate irreducible variety of dimension $d$ in $\mathbb{P}^N$ has degree at least $N - d + 1$ (Har92, Lecture 18). So $N \le r + d - 1$. Put $N_0 = r + d - 1$ and compose with a linear inclusion $\mathbb{P}^N \subset \mathbb{P}^{N_0}$. Then every $X \in \mathcal{P}$ is isomorphic to a closed subvariety of $\mathbb{P}^{N_0}$ of dimension $d$ and degree at most $r$. Such subvarieties have only finitely many Hilbert polynomials, by the boundedness of the Chow variety (Kol96, Chapter I). Let $P_1, \dots, P_s$ be these polynomials. By Theorem P8.1.2 each $\operatorname{Hilb}^{P_i}(\mathbb{P}^{N_0})$ is a projective scheme over $k$, with a universal family $\mathcal{Z}_i \to \operatorname{Hilb}^{P_i}(\mathbb{P}^{N_0})$, which is projective. Put $T = \coprod_i \operatorname{Hilb}^{P_i}(\mathbb{P}^{N_0})$ and $Z = \coprod_i \mathcal{Z}_i$. Every $X \in \mathcal{P}$, embedded in $\mathbb{P}^{N_0}$, is the fibre of $Z \to T$ over the closed point of $T$ that it defines. $\square$

*Lemma 12.4.5.* Let $Z \to T$ be a family as in Definition 12.4.1. The scheme $T$ is of finite type, so it is covered by finitely many affine open subschemes $T_1, \dots, T_m$. Over an affine Noetherian base a projective morphism factors through a closed immersion $Z_i = Z \times_T T_i \to \mathbb{P}^{N_i}_{T_i}$. For a closed point $t \in T_i$, the residue field is $k$, since $k$ is algebraically closed, and the fibre $Z_t$ is a closed subscheme of $\mathbb{P}^{N_i}_k$. Put $N = \max_i N_i$. Then every fibre over a closed point is a closed subscheme of $\mathbb{P}^N$, and so is every $X \in \mathcal{P}$. If $X \subset \mathbb{P}^N$ is closed and $x \in X$ is a closed point, then $\mathcal{O}_{X, x}$ is a quotient of $\mathcal{O}_{\mathbb{P}^N, x}$, so $\mathfrak{m}_{X, x} / \mathfrak{m}_{X, x}^2$ is a quotient of $\mathfrak{m}_{\mathbb{P}^N, x} / \mathfrak{m}_{\mathbb{P}^N, x}^2$, which has dimension $N$. $\square$

*Corollary 12.4.8.* By Theorem 12.4.6 the $\epsilon$-lc Fano varieties of dimension $d$ form a bounded set. Apply Lemma 12.4.5 and put $N(d, \epsilon) = N$. $\square$

### Exercises

1. (A) Show that the set of all projective spaces $\mathbb{P}^n$, $n \ge 1$, is unbounded, and that for a fixed $n$ the set $\{\mathbb{P}^n\}$ is bounded.
2. (A) Let $X = \mathbb{P}^1 \times \mathbb{P}^1$ and $A = \mathcal{O}(1, 1)$. Compute $A^2$ and $h^0(X, A)$, and check the inequality $N \le A^2 + d - 1$ of the proof of Lemma 12.4.4.
3. (B) Show that a smooth Fano variety is $1$-lc and not $\epsilon$-lc for any $\epsilon > 1$, using Theorem 4.6.18 and a prime divisor on $X$.
4. (B) Let $\mathcal{P}$ be the set of smooth plane curves of all degrees. Show that $\mathcal{P}$ is unbounded. Hint: in a bounded family the genus of a smooth fibre takes finitely many values, by the constancy of the Hilbert polynomial on the components of the base where the fibres are smooth curves.
5. (B) Show that a $\mathbb{Q}$-factorial klt Fano variety of Picard number $1$ is of Fano type, and that a variety of Fano type is klt.
6. (C) Let $\mathcal{P}$ be a bounded set of normal projective surfaces. Show that the number of singular points of the members of $\mathcal{P}$ is bounded. Hint: use generic flatness and Noetherian induction on $T$ to make the singular loci of the fibres a family that is finite over each stratum.

### Lean

The node MMB93N0PQZ of the map is BAB, Theorem 12.4.6, with the planned Lean statement `MinimalModel.BAB` in the file `MinimalModel/Statements/Boundedness.lean`. At the pinned version of the Lean library the statement is not yet there, and it is not proved. The vocabulary of bounded families is partial. The other statements of this section are not in Lean.

### Notes and history

The conjecture that $\epsilon$-lc Fano varieties form a bounded family was made by Alexeev, who proved it for surfaces, and by A. Borisov and L. Borisov, who proved it for toric varieties. Kollár, Miyaoka and Mori proved the smooth case (KMM92b), and Kollár, Miyaoka, Mori and Takagi proved it for canonical Fano 3-folds. Birkar proved it in general (Bir19, Bir21). The degree criterion and the use of the Chow variety are classical (Kol96, Chapter I). Birkar received the Fields Medal in 2018 for this work.
