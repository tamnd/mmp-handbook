---
title: Complements and their first properties
nodes: []
sources: [Sho92, Sho00, Pro01, Bir19, KM98]
reads_with: [Bir19:2, Pro01:4, KM98:5]
requires: [4.1, 4.2, 7.2, 10.1]
level: advanced
kind: theorem
status: drafted
drafted_by: writer@claude-opus-5-5
reviewed_by: []
---
## Complements and their first properties

### Statement

In this chapter $k$ is an algebraically closed field of characteristic $0$, and all divisors have rational coefficients. For a $\mathbb{Q}$-divisor $B = \sum b_i B_i$ with $b_i \in [0, 1]$, $\lfloor B \rfloor = \sum \lfloor b_i \rfloor B_i$ and $\{B\} = B - \lfloor B \rfloor$.

**Definition 12.3.1 (hyperstandard sets).** Let $R \subseteq [0, 1]$ be a finite set of rational numbers with $0, 1 \in R$. The *hyperstandard set* of $R$ is
$$\Phi(R) = \Big\{ 1 - \frac{r}{m} : r \in R, \ m \geq 1 \text{ an integer} \Big\} \cap [0, 1].$$
For $R = \{0, 1\}$ this is the set of *standard coefficients* $\{1 - \frac1m : m \geq 1\} \cup \{1\}$. The set $\Phi(R)$ satisfies the DCC, and its only accumulation point is $1$.

**Definition 12.3.2 ($n$-complements).** Let $(X, B)$ be a pair with $X$ projective and the coefficients of $B$ in $[0, 1]$, and let $n \geq 1$ be an integer. An *$n$-complement* of $K_X + B$ is a divisor $K_X + B^+$, with $B^+$ a $\mathbb{Q}$-divisor, such that

1. $(X, B^+)$ is lc;
2. $n(K_X + B^+) \sim 0$, so in particular $nB^+$ is an integral divisor;
3. $nB^+ \geq n \lfloor B \rfloor + \lfloor (n + 1) \{B\} \rfloor$.

A *$\mathbb{Q}$-complement* of $K_X + B$ is a divisor $K_X + B'$ with $B' \geq B$, $(X, B')$ lc and $K_X + B' \sim_{\mathbb{Q}} 0$.

**Lemma 12.3.3 (the rounding condition).** Let $b \in [0, 1]$, $n \geq 1$ and let $c$ be an integer.

1. If $c \geq nb$, then $c \geq n \lfloor b \rfloor + \lfloor (n + 1) \{b\} \rfloor$.
2. If $b$ is a standard coefficient, the converse holds: $c \geq n \lfloor b \rfloor + \lfloor (n + 1) \{b\} \rfloor$ implies $c \geq nb$.

So if $B$ has standard coefficients and $nB^+$ is integral, condition 3 of Definition 12.3.2 holds if and only if $B^+ \geq B$. For any $B$, an $n$-complement $K_X + B^+$ with $B^+ \geq B$ is an $mn$-complement for every $m \geq 1$.

Lean: not yet in Lean.

**Definition 12.3.4 (Fano type).** A normal projective variety $X$ is *of Fano type* if there is an effective $\mathbb{Q}$-divisor $\Delta$ such that $(X, \Delta)$ is klt and $-(K_X + \Delta)$ is ample.

**Lemma 12.3.5 ($\mathbb{Q}$-complements on varieties of Fano type).** Let $X$ be of Fano type and $(X, B)$ an lc pair with $-(K_X + B)$ nef. Then $-(K_X + B)$ is semiample, and $K_X + B$ has a $\mathbb{Q}$-complement.

Lean: not yet in Lean.

**Definition 12.3.6 (exceptional pairs).** A projective lc pair $(X, B)$ such that $K_X + B$ has a $\mathbb{Q}$-complement is *exceptional* if $(X, B')$ is klt for every $\mathbb{Q}$-complement $K_X + B'$ of $K_X + B$.

### Proof in words

The rounding condition compares $nB^+$ with $\lfloor (n+1) b \rfloor$ instead of $nb$. For a standard coefficient $b = 1 - \frac1m$ the two integers $\lfloor (n+1) b \rfloor$ and $\lceil nb \rceil$ agree for every $n$, so the condition says exactly $B^+ \geq B$; for other coefficients it is weaker, and it lets the complement go below $B$. On a variety of Fano type, the base point free theorem applied to the klt pair $(X, \Delta)$ makes $-(K_X + B)$ semiample, and a general member of a free multiple, divided by the multiple, completes $B$ to a $\mathbb{Q}$-complement.

### Examples

**Example 12.3.7 (toric boundaries).** On $\mathbb{P}^n$ let $H_0, \dots, H_n$ be the coordinate hyperplanes and $D = H_0 + \dots + H_n$. Then $K_{\mathbb{P}^n} \sim -(n+1) H \sim -D$, so $K + D \sim 0$, and $D$ is snc with coefficients $1$, so $(\mathbb{P}^n, D)$ is lc by Corollary 4.2.13. So $K + D$ is a $1$-complement of $K_{\mathbb{P}^n}$, and also of $K + B$ for every $B = \sum b_i H_i$ with $b_i \in [0, 1]$: condition 3 asks for a coefficient at least $\lfloor b_i \rfloor + \lfloor 2 \{b_i\} \rfloor \leq 1$ on $H_i$. It is not klt, so $(\mathbb{P}^n, B)$ is never exceptional. The same holds for every projective toric variety with its toric boundary.

**Example 12.3.8 (an Enriques surface).** Let $S$ be an Enriques surface, so $K_S \not\sim 0$ and $2K_S \sim 0$. If $K_S + B^+$ is a complement of $K_S$, then $B^+ \geq 0$ and $B^+ \equiv -K_S \equiv 0$, so $B^+ \cdot H = 0$ for an ample $H$ and $B^+ = 0$. So $K_S$ has an $n$-complement if and only if $nK_S \sim 0$, that is, if and only if $n$ is even, and $(S, 0)$ is exceptional. In the same way, the bielliptic surfaces of Example 10.1.32 have $n$-complements of $K$ exactly for the $n$ divisible by the order $2$, $3$, $4$ or $6$ of $K$.

**Example 12.3.9 (a pair on the line with index $6$).** Let $B = \frac12 q_1 + \frac23 q_2 + \frac56 q_3$ on $\mathbb{P}^1$, with distinct points. Then $\deg(K + B) = 0$. A complement $B^+ \geq B$ (Lemma 12.3.3) has degree $2 = \deg B$, so $B^+ = B$. So $K + B$ has an $n$-complement if and only if $nB$ is integral, that is, if and only if $6 \mid n$,. The same degree argument shows that $K + B$ is its only $\mathbb{Q}$-complement, and $(\mathbb{P}^1, B)$ is klt, so the pair is exceptional.

**Example 12.3.10 (the rounding condition below $B$).** Let $B = \frac35 (q_1 + q_2 + q_3)$ on $\mathbb{P}^1$, so $\deg B = \frac95 < 2$. For $n = 2$, condition 3 asks $2 b^+_i \geq \lfloor 3 \cdot \frac35 \rfloor = 1$, so $b^+_i \geq \frac12$. The divisor $B^+ = \frac12 (q_1 + q_2 + q_3 + q_4)$, with a fourth point $q_4$, has $2B^+$ integral of degree $4$, so $2(K + B^+) \sim 0$, and $(\mathbb{P}^1, B^+)$ is lc. So $K + B^+$ is a $2$-complement of $K + B$, although $B^+ \not\geq B$. A $2$-complement with $B^+ \geq B$ does not exist: it would have coefficients in $\frac12 \mathbb{Z}$ that are at least $\frac35$, hence at least $1$, at three points, and degree at least $3 > 2$.

### Proof

*Proof of Lemma 12.3.3.* If $b = 1$, then $\lfloor b \rfloor = 1$ and $\{b\} = 0$, so the right side is $n = nb$, and both parts hold. Let $b < 1$, so the right side is $\lfloor (n+1) b \rfloor$. This is an integer with $\lfloor (n+1) b \rfloor \leq (n+1) b < nb + 1$, and every integer less than $nb + 1$ is at most $\lceil nb \rceil$. So $\lfloor (n+1) b \rfloor \leq \lceil nb \rceil$, and if $c \geq nb$ then $c \geq \lceil nb \rceil \geq \lfloor (n+1) b \rfloor$, which is part 1.

For part 2 let $b = 1 - \frac1m$ with $m \geq 1$, and write $n = qm + s$ with $0 \leq s \leq m - 1$. Then $1 \leq s + 1 \leq m$, so $\lceil \frac{n+1}{m} \rceil = q + 1$ and $\lfloor \frac nm \rfloor = q$. Hence
$$\lfloor (n+1) b \rfloor = n + 1 - \Big\lceil \frac{n+1}{m} \Big\rceil = n - q = n - \Big\lfloor \frac nm \Big\rfloor = \Big\lceil n - \frac nm \Big\rceil = \lceil nb \rceil.$$
So $c \geq \lfloor (n+1) b \rfloor$ means $c \geq \lceil nb \rceil$, which implies $c \geq nb$.

For the consequences, apply the two parts to each coefficient $b$ of $B$ with $c$ the coefficient of the same prime divisor in $nB^+$; prime divisors outside $\operatorname{Supp} B$ have $b = 0$, and both sides are trivial for them. If $K_X + B^+$ is an $n$-complement with $B^+ \geq B$, then $mnB^+$ is integral and $mn(K_X + B^+) \sim 0$, and $mnB^+ \geq mnB$, so part 1 gives condition 3 for $mn$. $\square$

*Proof of Lemma 12.3.5.* Let $\Delta$ be as in Definition 12.3.4 and $A = -(K_X + \Delta)$, which is ample. Choose an integer $q \geq 1$ such that $L = -q(K_X + B)$ is Cartier. Then $L$ is nef, and
$$\tfrac1q L - (K_X + \Delta) = -(K_X + B) + A$$
is the sum of a nef and an ample divisor, hence ample, hence nef and big. By Theorem 7.2.1, applied to the klt pair $(X, \Delta)$, the linear system $|bL|$ is free for every $b \gg 0$. So $-(K_X + B)$ is semiample. Fix such a $b$, put $m = bq$, and let $G \in |bL| = |-m(K_X + B)|$ be general. By Lemma 12.1.16, applied with $c = \frac1m \leq 1$, the pair $(X, B + \frac1m G)$ is lc. Since $K_X + B + \frac1m G \sim_{\mathbb{Q}} 0$ and $B + \frac1m G \geq B$, the divisor $K_X + B + \frac1m G$ is a $\mathbb{Q}$-complement. $\square$

### Exercises

1. (A) Let $C \subseteq \mathbb{P}^2$ be a plane cubic. Show that $K + C$ is a $1$-complement of $K_{\mathbb{P}^2}$ if $C$ is smooth, nodal, a conic plus a transversal line, or three non-concurrent lines, and that it is not when $C$ is cuspidal, a conic plus a tangent line, three concurrent lines, or non-reduced.
2. (A) For $b = \frac23$, compute $\lfloor (n+1) b \rfloor$ and $\lceil nb \rceil$ for $n = 1, \dots, 6$. For $b = \frac35$, find the smallest $n$ for which they differ.
3. (B) Let $B$ be a $\mathbb{Q}$-divisor on $\mathbb{P}^1$ with coefficients in $[0, 1]$ and $\deg B \leq 2$, and for $q \in \mathbb{P}^1$ let $b_q$ be its coefficient at $q$. Show that $(\mathbb{P}^1, B)$ is exceptional if and only if $\deg B - b_q > 1$ for every $q \in \mathbb{P}^1$.
4. (B) Show that if $K_X + B^+$ is an $n$-complement of $K_X + B$ with $B^+ \geq B$, then it is an $mn$-complement of $K_X + B'$ for every $m \geq 1$ and every $B'$ with $0 \leq B' \leq B$. Show that the $2$-complement of Example 12.3.10 is not a $4$-complement.
5. (B) Show that an Enriques surface and a bielliptic surface are not of Fano type, so that Lemma 12.3.5 does not apply to them, although their canonical divisors have complements.
6. (C) Prove the converse of part 2 of Lemma 12.3.3: if $b \in [0, 1]$ and $\lfloor (n+1) b \rfloor = \lceil nb \rceil$ for every $n \geq 1$, then $b$ is a standard coefficient. Hint: if $\frac{1}{m+1} < 1 - b < \frac1m$, take $n = m$.

### Lean

None of the statements of this section is in Lean.

### Notes and history

Shokurov introduced complements in his construction of three-dimensional log flips (Sho92), and developed the theory on surfaces (Sho00). Prokhorov's lectures (Pro01) give an exposition for surfaces, with the role of exceptional pairs. The global definition used here, with the rounding condition 3, is the one of Birkar (Bir19, Section 2), which also has a relative version over a base. Lemma 12.3.3 is the reason why most statements use standard or hyperstandard coefficients.
