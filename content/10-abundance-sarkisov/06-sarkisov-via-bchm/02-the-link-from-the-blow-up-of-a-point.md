---
title: The link from the blow-up of a point of P^3
nodes: []
sources: [HM13, BCHM10, KM98]
reads_with: [HM13:1, KM98:1]
requires: [8.5, 9.3, 9.4, P7.5]
level: advanced
kind: theorem
status: drafted
drafted_by: writer@claude-opus-5-5
reviewed_by: []
---
## The link from the blow-up of a point of $\mathbb{P}^3$

### Statement

Let $\pi \colon Z = \operatorname{Bl}_p \mathbb{P}^3 \to \mathbb{P}^3$ be the blow-up of a point, with exceptional divisor $E \cong \mathbb{P}^2$, and let $H = \pi^* \mathcal{O}(1)$. Let $\ell_E \subseteq E$ be a line and $\ell'$ the strict transform of a line through $p$, as in Example 8.5.6, and let $\nu \colon Z \to \mathbb{P}^2$ be the morphism induced by the projection from $p$, whose fibres are the curves $\ell'$. Then $N^1(Z) = \mathbb{R} H \oplus \mathbb{R} E$, with
$$H \cdot \ell_E = 0, \quad E \cdot \ell_E = -1, \quad H \cdot \ell' = 1, \quad E \cdot \ell' = 1, \quad K_Z = -4H + 2E.$$
Since $Z$ is a smooth rational toric variety, $\operatorname{Pic}(Z) = \mathbb{Z} H \oplus \mathbb{Z} E$ and numerical and $\mathbb{R}$-linear equivalence of $\mathbb{R}$-divisors agree on $Z$.

**Lemma 10.6.8 (the cones of $Z$).** Let $D \equiv \alpha H + \beta E$.

1. $\overline{NE}(Z)$ is spanned by $[\ell_E]$ and $[\ell']$, and both rays are $K_Z$-negative.
2. $D$ is nef if and only if $\beta \le 0$ and $\alpha + \beta \ge 0$, and ample if and only if both inequalities are strict. The nef cone is spanned by $H = \pi^* \mathcal{O}(1)$ and $H - E = \nu^* \mathcal{O}(1)$.
3. $D$ is pseudo-effective if and only if $\alpha \ge 0$ and $\alpha + \beta \ge 0$, and big if and only if both inequalities are strict. The pseudo-effective cone is spanned by $E$ and $H - E$, and it equals the effective cone.

Lean: not yet in Lean.

**Proposition 10.6.9 (two programs with scaling).** Let $A \equiv aH - bE$ with $a > b > 0$ rational, an ample class, and run the $K_Z$-program with scaling of $A$, in the sense of Definition 9.3.6 after replacing $A$ by a general $\mathbb{Q}$-divisor $C$ in the class of a multiple $cA$ with $K_Z + C$ nef and $(Z, C)$ klt; the thresholds below are those of $A$, which are $c$ times those of $C$.

1. If $a > 2b$, the first threshold is $\lambda_0 = \frac{2}{b}$, the first step is the divisorial contraction $\pi$ of the ray $[\ell_E]$, the second threshold is $\lambda_1 = \frac{4}{a}$, and the program ends with the Mori fibre space $\mathbb{P}^3 \to \mathrm{pt}$.
2. If $a < 2b$, the first threshold is $\lambda_0 = \frac{2}{a - b}$, the ray is $[\ell']$, and the program ends at once with the Mori fibre space $\nu \colon Z \to \mathbb{P}^2$.
3. If $a = 2b$, then $K_Z + \frac{2}{b} A \equiv 0$, both rays are reached at the same threshold, and either may be chosen: the program can end with either Mori fibre space.

Lean: not yet in Lean.

For instance $A_1 = 3H - E$ gives $\mathbb{P}^3 \to \mathrm{pt}$, and $A_2 = 3H - 2E$ gives $Z \to \mathbb{P}^2$. Both are ample by part 2 of Lemma 10.6.8. So $\mathbb{P}^3 \to \mathrm{pt}$ and $Z \to \mathbb{P}^2$ are outputs of the $K_Z$-program and are Sarkisov related in the sense of Definition 10.6.1, with $(Z, \Phi) = (Z, 0)$.

Now fix general members $G_1 \in |A_1|$ and $G_2 \in |A_2|$. Both systems are base point free, because ample divisors on a smooth projective toric variety are base point free, so $G_1$ and $G_2$ are smooth and $G_1 + G_2$ has simple normal crossings by Bertini's theorem. For $0 \le s, t < 1$ put $\Delta_{s,t} = sG_1 + tG_2$. Then $(Z, \Delta_{s,t})$ is klt, $\Delta_{s,t}$ is big when $s + t > 0$, and
$$K_Z + \Delta_{s,t} \equiv \alpha H + \beta E, \qquad \alpha = 3s + 3t - 4, \qquad \beta = 2 - s - 2t, \qquad \alpha + \beta = 2s + t - 2.$$

**Proposition 10.6.10 (the geography of the slice).** Let $0 \le s, t < 1$.

1. $K_Z + \Delta_{s,t}$ is pseudo-effective if and only if $s + t \ge \frac43$ and $2s + t \ge 2$, and big if and only if both inequalities are strict. The two lines $s + t = \frac43$ and $2s + t = 2$ meet at $(\frac23, \frac23)$, where $K_Z + \Delta \equiv 0$.
2. If $s + 2t \ge 2$ and $2s + t \ge 2$, then $K_Z + \Delta_{s,t}$ is nef and the identity is a log terminal model. The ample model is $Z$ if both inequalities are strict, $\pi \colon Z \to \mathbb{P}^3$ if $s + 2t = 2 < 2s + t$, $\nu \colon Z \to \mathbb{P}^2$ if $2s + t = 2 < s + 2t$, and a point at $(\frac23, \frac23)$.
3. If $s + 2t < 2$ and $s + t \ge \frac43$, then $2s + t > 2$, and $\pi$ is a log terminal model, with $K_{\mathbb{P}^3} + \pi_* \Delta_{s,t} \equiv \alpha \, \mathcal{O}(1)$. The ample model is $\mathbb{P}^3$, through $\pi$, if $s + t > \frac43$, and a point if $s + t = \frac43$.

Lean: not yet in Lean.

So $\mathcal{C}_{\mathrm{psef}}$ is cut into two polygons, $\mathcal{W}_{\mathrm{id}}$ where $s + 2t \ge 2$ and $\mathcal{W}_\pi$ where $s + 2t \le 2$, meeting along the wall $s + 2t = 2$, as Theorem 9.4.10 predicts. All three lines $s + t = \frac43$, $2s + t = 2$ and $s + 2t = 2$ pass through $(\frac23, \frac23)$.

**Corollary 10.6.11 (the link read off the geography).** Let $\mathcal{C} = \{ \Delta_{s,t} : 0 \le s, t \le \frac{9}{10} \}$. The boundary of $\mathcal{C}_{\mathrm{psef}}$ inside the interior of $\mathcal{C}$ is the union of the edge $2s + t = 2$, $\frac23 \le t < \frac{9}{10}$, and the edge $s + t = \frac43$, $\frac23 \le s < \frac{9}{10}$, which meet at $(\frac23, \frac23)$. Along the first edge the Mori fibre space is $\nu \colon Z \to \mathbb{P}^2$, along the second it is $\mathbb{P}^3 \to \mathrm{pt}$, and at the corner the ample model is $R = \mathrm{pt}$. The diagram at the corner is the link of type I
$$\mathbb{P}^3 \xleftarrow{\ \pi\ } Z \xrightarrow{\ \nu\ } \mathbb{P}^2$$
over $R = \mathrm{pt}$, from the Mori fibre space $\mathbb{P}^3 \to \mathrm{pt}$ to the Mori fibre space $Z \to \mathbb{P}^2$, in the sense of Definition 10.5.3, with $X = \mathbb{P}^3$, $S = \mathrm{pt}$, $X' = Z$ and $S' = \mathbb{P}^2$.

Lean: not yet in Lean.

### Proof in words

Everything is controlled by the two-dimensional space $N^1(Z)$ and the two curves $\ell_E$ and $\ell'$. A divisor class is a vector $(\alpha, \beta)$; the nef cone is cut out by the two curves, and the effective cone is spanned by the exceptional divisor $E$ and the class $H - E$ of the planes through $p$. The class $K_Z + \Delta_{s,t}$ moves affinely with $(s, t)$, so each cone pulls back to a polygon in the $(s, t)$ square, and the models change exactly where the class crosses one of the four rays $H$, $H - E$, $E$ and $0$. The only interesting point is the corner $(\frac23, \frac23)$, where the class is zero and every model collapses to a point. Around that point the two Mori fibre spaces sit on the two boundary edges, and the variety $Z$ with its two contractions is the link between them.

### Examples

**Example 10.6.12 (scaling as rays from the origin).** For $u \ge 0$ the ample class $A_u = A_1 + u A_2 \equiv (3 + 3u) H - (1 + 2u) E$ is the class of $G_1 + uG_2$, so the program with scaling of $A_u$ follows the ray $\lambda \mapsto \lambda (1, u)$ in the $(s, t)$ plane, read for all $\lambda \ge 0$ and not only inside the square. Here $a = 3 + 3u$ and $b = 1 + 2u$, so $a > 2b$ if and only if $u < 1$. For $u < 1$ the ray enters $\mathcal{C}_{\mathrm{psef}}$ through the edge $s + t = \frac43$, at $\lambda = \frac{4}{3(1 + u)} = \frac4a$, which is the final threshold $\lambda_1$ of part 1 of Proposition 10.6.9, and the output is $\mathbb{P}^3 \to \mathrm{pt}$. For $u > 1$ it enters through the edge $2s + t = 2$, at $\lambda = \frac{2}{2 + u} = \frac{2}{a - b}$, the threshold of part 2, and the output is $Z \to \mathbb{P}^2$. For $u = 1$ it enters at the corner, at $\lambda = \frac23$, which is part 3. So the corner of the geography is the place where the choice in the program with scaling is not determined, and the link at the corner joins the two outputs.

**Example 10.6.13 (the blow-up of a line, for comparison).** Let $Z_L = \operatorname{Bl}_L \mathbb{P}^3$ as in Example 10.5.6, with exceptional divisor $E_L$, a fibre $f$ of $E_L \to L$ and the strict transform $\ell$ of a line meeting $L$ once. Then $H \cdot f = 0$, $E_L \cdot f = -1$, $H \cdot \ell = 1$, $E_L \cdot \ell = 1$ and $K_{Z_L} = -4H + E_L$. The nef and pseudo-effective cones have the same description as in Lemma 10.6.8, with $H - E_L$ the class of the planes through $L$, now the pull-back of $\mathcal{O}_{\mathbb{P}^1}(1)$. The same computation, with $\beta = 1 - s b_1 - t b_2$ for boundaries in the classes $a_i H - b_i E_L$, gives a corner where $K_{Z_L} + \Delta \equiv 0$ and the link $\mathbb{P}^3 \leftarrow Z_L \to \mathbb{P}^1$ of type I. The only change is the coefficient $1$ of $E_L$ in $K_{Z_L}$ in place of $2$, which moves the walls.

### Proof

*Proof of Lemma 10.6.8.* (1) This is Example 8.5.6: $Z$ has Picard number $2$, the curves $\ell_E$ and $\ell'$ span the two rays of $\overline{NE}(Z)$, and $K_Z \cdot \ell_E = -2$, $K_Z \cdot \ell' = -4 + 2 = -2$.

(2) By Kleiman's criterion, Theorem P7.3.11, $D$ is nef if and only if $D \cdot \ell_E = -\beta \ge 0$ and $D \cdot \ell' = \alpha + \beta \ge 0$, and ample if and only if both are positive, since the cone has the two rays of part 1. The extreme nef classes $(1, 0)$ and $(1, -1)$ are $H$ and $H - E$, the pull-backs of $\mathcal{O}(1)$ by $\pi$ and by $\nu$.

(3) The classes $E$ and $H - E$ are effective, the latter represented by the strict transform of a plane through $p$, so the cone they span, $\{ \alpha \ge 0, \alpha + \beta \ge 0 \}$, consists of effective classes. Conversely let $D \neq E$ be a prime divisor. The curves $\ell'$ cover $Z$, so a general $\ell'$ is not contained in $D$ and $\alpha + \beta = D \cdot \ell' \ge 0$. The lines $\ell_E$ cover $E$, and $E \not\subseteq D$, so $-\beta = D \cdot \ell_E \ge 0$, and then $\alpha \ge -\beta \ge 0$. So every effective class lies in the cone, which is closed, and it is the pseudo-effective cone. Its interior is the big cone by Theorem P7.5.12. $\square$

*Proof of Proposition 10.6.9.* By part 2 of Lemma 10.6.8, $K_Z + \lambda A \equiv (\lambda a - 4) H + (2 - \lambda b) E$ is nef if and only if $\lambda b \ge 2$ and $\lambda (a - b) \ge 2$. So $\lambda_0 = \max \{ \frac2b, \frac{2}{a - b} \}$, and the ray on which $K_Z + \lambda_0 A$ vanishes is $[\ell_E]$ if $\frac2b > \frac2{a - b}$, that is $a > 2b$, and $[\ell']$ if $a < 2b$.

In case 1 the contraction of $[\ell_E]$ is $\pi$, divisorial, and the program continues on $\mathbb{P}^3$ with $\pi_* A \equiv a \, \mathcal{O}(1)$. Then $K_{\mathbb{P}^3} + \lambda \pi_* A \equiv (\lambda a - 4) \mathcal{O}(1)$ is nef exactly for $\lambda \ge \frac4a$, so $\lambda_1 = \frac4a$, which is less than $\lambda_0 = \frac2b$ because $a > 2b$. The only ray of $\overline{NE}(\mathbb{P}^3)$ is $K$-negative and its contraction is the map to a point, a Mori fibre space. In case 2 the contraction of $[\ell']$ is $\nu$, of fibre type, with $\rho(Z / \mathbb{P}^2) = 1$ and $-K_Z \cdot \ell' = 2 > 0$, so it is a Mori fibre space and the program stops. In case 3, $\frac2b = \frac2{a - b}$ and $K_Z + \frac2b A \equiv (\frac{2a}{b} - 4) H + 0 \cdot E = 0$, so $K_Z + \lambda_0 A$ vanishes on both rays and Definition 9.3.6 allows either. $\square$

*Proof of Proposition 10.6.10.* (1) By part 3 of Lemma 10.6.8 the class $\alpha H + \beta E$ is pseudo-effective if and only if $\alpha = 3s + 3t - 4 \ge 0$ and $\alpha + \beta = 2s + t - 2 \ge 0$, and big if and only if both are strict. At $(\frac23, \frac23)$, $\alpha = 0$ and $\beta = 2 - \frac23 - \frac43 = 0$.

(2) By part 2 of Lemma 10.6.8, $K_Z + \Delta$ is nef if and only if $\beta = 2 - s - 2t \le 0$ and $\alpha + \beta \ge 0$; then the identity is a weak log canonical model with no exceptional divisors, and $Z$ is $\mathbb{Q}$-factorial and $(Z, \Delta)$ is klt, so it is a log terminal model. If both inequalities are strict, $K_Z + \Delta$ is ample. If $\beta = 0 < \alpha + \beta$, then $K_Z + \Delta \sim_{\mathbb{R}} \alpha H$ with $\alpha > 0$, the pull-back of an ample class by $\pi$, so the ample model is $\pi$. If $\alpha + \beta = 0 < -\beta$, then $\alpha = -\beta > 0$ and $K_Z + \Delta \sim_{\mathbb{R}} \alpha (H - E)$, the pull-back of an ample class by $\nu$, so the ample model is $\nu$. At $(\frac23, \frac23)$ the class is zero and the ample model is a point.

(3) If $s + 2t < 2$ and $s + t \ge \frac43$, then $t < 2 - (s + t) \le \frac23$ and $2s + t = 2(s + t) - t > \frac83 - \frac23 = 2$. Here $\beta > 0$, so $(K_Z + \Delta) \cdot \ell_E < 0$ and $K_Z + \Delta$ is not nef. Put $\Delta' = \pi_* \Delta$. Since $E$ is not a component of $\Delta$,
$$K_Z + \Delta = \pi^*(K_{\mathbb{P}^3} + \Delta') + \beta E,$$
both sides having the same class. So $a(E, \mathbb{P}^3, \Delta') = \beta > 0 = a(E, Z, \Delta)$, and $K_{\mathbb{P}^3} + \Delta' \equiv \alpha \, \mathcal{O}(1)$ with $\alpha \ge 0$ is nef. The pair $(\mathbb{P}^3, \Delta')$ is klt, since $\pi$ is a log resolution of it, the components of $\Delta$ have coefficients less than $1$ and $a(E, \mathbb{P}^3, \Delta') = \beta > -1$. So $\pi$ is a log terminal model in the sense of Definition 9.4.3. If $\alpha > 0$ the ample model is $\mathbb{P}^3$ itself. If $\alpha = 0$, then $K_Z + \Delta \sim_{\mathbb{R}} \beta E$ with $\beta > 0$, every effective divisor $\mathbb{R}$-linearly equivalent to a multiple of it is that multiple of $E$, since $H^0(Z, \mathcal{O}(mE)) = k$ for $m \ge 0$, and the ample model is a point. $\square$

*Proof of Corollary 10.6.11.* By part 1 of Proposition 10.6.10, inside the open square $0 < s, t < \frac{9}{10}$ the region $\mathcal{C}_{\mathrm{psef}}$ is $\{ s + t \ge \frac43, 2s + t \ge 2 \}$, whose boundary consists of the two edges in the statement; the endpoints are where the edges meet the sides $s = \frac{9}{10}$ and $t = \frac{9}{10}$ of the square, at $(\frac{9}{10}, \frac{13}{30})$ and $(\frac{11}{20}, \frac{9}{10})$. On the edge $2s + t = 2$ with $t > \frac23$ the ample model is $\nu$ by part 2, with $Z$ as log terminal model, and for $(s, t)$ just outside $\mathcal{C}_{\mathrm{psef}}$ across this edge, $(K_Z + \Delta) \cdot \ell' = 2s + t - 2 < 0$, so $\nu$ is a Mori fibre space of $(Z, \Delta)$: it has relative Picard number $1$ and $-(K_Z + \Delta)$ is $\nu$-ample. On the edge $s + t = \frac43$ with $s > \frac23$ the log terminal model is $\pi$ and the ample model a point by part 3, and just across the edge $K_{\mathbb{P}^3} + \Delta' \equiv \alpha \, \mathcal{O}(1)$ with $\alpha < 0$, so $\mathbb{P}^3 \to \mathrm{pt}$ is a Mori fibre space of $(\mathbb{P}^3, \Delta')$. The polygons meeting at the corner are $\mathcal{W}_{\mathrm{id}}$ and $\mathcal{W}_\pi$, with models $Z$ and $\mathbb{P}^3$, and the ample model at the corner is a point. Over $R = \mathrm{pt}$, $\rho(Z / R) = 2$, the contraction of $[\ell_E]$ is $\pi$, divisorial, onto the Mori fibre space $\mathbb{P}^3 \to R$, and the contraction of $[\ell']$ is the Mori fibre space $\nu$, whose base $\mathbb{P}^2$ maps to $R$ with relative Picard number $\rho(\mathbb{P}^2) = 1$. This is the diagram of type I in Definition 10.5.3, with the identity of $Z$ as the dashed map. $\square$

### Exercises

1. (A) Verify the intersection numbers $E \cdot \ell_E = -1$ and $E \cdot \ell' = 1$ from $\mathcal{O}_E(E) = \mathcal{O}_{\mathbb{P}^2}(-1)$, and $K_Z = -4H + 2E$ from the discrepancy of the blow-up of a smooth point of a 3-fold.
2. (A) Run the $K_Z$-program with scaling of $A = 5H - 2E$ and of $A = 5H - 3E$, giving the thresholds and the outputs.
3. (B) Draw the four regions of the square $0 \le s, t \le \frac{9}{10}$ of Proposition 10.6.10: the complement of $\mathcal{C}_{\mathrm{psef}}$, the two polygons $\mathcal{W}_{\mathrm{id}}$ and $\mathcal{W}_\pi$, and their common wall. Mark the ample model on each open region, edge and vertex.
4. (B) Repeat the computation of Proposition 10.6.10 for $Z_L = \operatorname{Bl}_L \mathbb{P}^3$ with the boundaries $sG_1 + tG_2$, $G_1 \in |3H - E_L|$ and $G_2 \in |3H - 2E_L|$, and find the corner of Example 10.6.13.
5. (B) Carry out the analogue of Proposition 10.6.10 on $\mathbb{F}_1 = \operatorname{Bl}_p \mathbb{P}^2$, with $G_1 \in |3L - E|$ and $G_2 \in |3L - 2E|$, and compare the corner with the one of Example 9.4.11.
6. (C) Let $Z_Q = \operatorname{Bl}_p Q$ for a smooth quadric 3-fold $Q$, as in Example 10.5.7, with $H_Q$ the pull-back of $\mathcal{O}_Q(1)$ and exceptional divisor $E$. Show that $K_{Z_Q} = -3H_Q + 2E$, that the nef cone is spanned by $H_Q$ and $H_Q - E$, and that the pseudo-effective cone is spanned by $E$ and $H_Q - 2E$, the class of the strict transform of $T_p Q \cap Q$. Choose a two-dimensional slice of boundaries and show that its corner gives the link of type II of Example 10.5.7, with $Q \to \mathrm{pt}$ and $\mathbb{P}^3 \to \mathrm{pt}$ on the two edges.

### Lean

There is no Lean statement for this section. The computation is in a two-dimensional space of classes and is a candidate for a worked example once the vocabulary of `MinimalModel.Sarkisov` is in the project library.

### Notes and history

The two rays of $\operatorname{Bl}_p \mathbb{P}^3$ and their contractions are classical. The example is the simplest 3-fold case of the picture of Hacon and McKernan (HM13), in which the link appears as a corner of the pseudo-effective region of a two-dimensional slice of boundaries. The surface analogue is the geography of $\mathbb{F}_1$ in Example 9.4.11, where the same corner gives the link $\mathbb{P}^2 \leftarrow \mathbb{F}_1 \to \mathbb{P}^1$.
