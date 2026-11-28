---
title: The theorem of Hacon and McKernan
nodes: [MM3YGGD1TZ]
sources: [HM13, BCHM10, Cor95, KM98]
reads_with: [HM13:1, BCHM10:1]
requires: [7.2, 9.3, 9.4, 9.5, P7.5]
level: advanced
kind: theorem
status: drafted
drafted_by: writer@claude-opus-5-5
reviewed_by: []
---
## The theorem of Hacon and McKernan

### Statement

Mori fibre spaces of klt pairs and Sarkisov links are as in the previous chapter. A *run of the $(K_Z + \Phi)$-program* from a projective $\mathbb{Q}$-factorial klt pair $(Z, \Phi)$ is a finite sequence of divisorial contractions and flips of $(K + \Phi)$-negative extremal rays, starting at $Z$, as in Definition 9.3.6 but with no condition of scaling.

**Definition 10.6.1 (outputs of the program, Sarkisov related).** Let $(Z, \Phi)$ be a projective $\mathbb{Q}$-factorial klt pair. A Mori fibre space $\varphi \colon X \to S$ of $(X, \Delta)$ is an *output of the $(K_Z + \Phi)$-program* if there is a run of the $(K_Z + \Phi)$-program ending with $f \colon Z \dashrightarrow X$, with $\Delta = f_* \Phi$, followed by the contraction $\varphi$ of a $(K_X + \Delta)$-negative extremal ray. Two Mori fibre spaces $X \to S$ and $Y \to T$ are *Sarkisov related* if they are outputs of the program for the same pair $(Z, \Phi)$.

**Theorem 10.6.2 (the Sarkisov program, Hacon and McKernan).** Let $\varphi \colon X \to S$ and $\psi \colon Y \to T$ be Sarkisov related Mori fibre spaces, outputs of the program for $(Z, \Phi)$, and let $\sigma \colon X \dashrightarrow Y$ be the induced birational map. Then $\sigma$ is a composition of Sarkisov links of types I to IV.

Node: MM3YGGD1TZ · Lean: `MinimalModel.Sarkisov`

This is HM13, Theorem 1.1. The links that occur are links between Mori fibre spaces of klt pairs, and every variety in them is an output of a run of a program on $Z$ for some boundary near $\Phi$.

**Corollary 10.6.3 (terminal Mori fibre spaces).** Let $\varphi \colon X \to S$ and $\psi \colon Y \to T$ be Mori fibre spaces of $\mathbb{Q}$-factorial terminal varieties, with $\Delta = 0$, and $\sigma \colon X \dashrightarrow Y$ a birational map. Then $\sigma$ is a composition of Sarkisov links.

Lean: not yet in Lean.

This is HM13, Corollary 1.2. It extends Theorem 10.5.11 of Corti to every dimension.

**Lemma 10.6.4 (bigness is an open condition on boundaries).** Let $Z$ be a $\mathbb{Q}$-factorial projective variety, $V$ a finite dimensional real affine space of $\mathbb{R}$-divisors on $Z$, and $\Delta_0 \in V$ with $K_Z + \Delta_0$ big. Then $K_Z + \Delta$ is big for all $\Delta$ in a neighbourhood of $\Delta_0$ in $V$. In particular, for a polytope $\mathcal{C} \subseteq V$, a point of $\mathcal{C}_{\mathrm{psef}}$ that lies in the interior of $\mathcal{C}$ and on the boundary of $\mathcal{C}_{\mathrm{psef}}$ has $K_Z + \Delta$ pseudo-effective and not big.

Lean: not yet in Lean.

**Lemma 10.6.5 (the ample model on the boundary).** Let $(Z, \Delta)$ be a projective $\mathbb{Q}$-factorial klt pair with $\Delta$ a big $\mathbb{Q}$-divisor and $K_Z + \Delta$ pseudo-effective and not big. Then $K_Z + \Delta$ has a log terminal model $\phi \colon Z \dashrightarrow Y$, with $\Gamma = \phi_* \Delta$, and $K_Y + \Gamma$ is semiample. The ample model $Z \dashrightarrow W$ of $K_Z + \Delta$ exists, it is the composite of $\phi$ with the contraction $Y \to W$ defined by $K_Y + \Gamma$, and $\dim W < \dim Z$.

Lean: not yet in Lean.

### Proof in words

This is an outline of the proof in HM13, not a proof; the construction of the boundaries and the case analysis at the walls are in HM13.

The pair $(Z, \Phi)$ comes with two runs of the program, one ending in $X \to S$ and one in $Y \to T$. Hacon and McKernan choose a general ample $\mathbb{Q}$-divisor $A$ on $Z$ and a finite dimensional space $V$ of boundaries, and then a two-dimensional affine plane of boundaries $\Delta$ in $\mathcal{L}_A(V)$, close to $\Phi + A$, with the following properties: $(Z, \Delta)$ is klt with $\Delta$ big for every $\Delta$ in a polygon $\mathcal{C}$ of this plane, and there are two points $\Delta_X$, $\Delta_Y$ on the boundary of $\mathcal{C}_{\mathrm{psef}}$, in the interior of $\mathcal{C}$, at which the output of the program on $Z$ is $X \to S$ and $Y \to T$ respectively. The point of using a boundary with an ample part is that Theorem 9.5.3 then applies to every $\Delta \in \mathcal{C}$.

By the geography of models, Theorem 9.4.10, the region $\mathcal{C}_{\mathrm{psef}}$ is a rational polygon, cut into finitely many rational polygons $\mathcal{W}_j$ on each of which a fixed birational contraction $Z \dashrightarrow Z_j$ is a log terminal model. The part of the boundary of $\mathcal{C}_{\mathrm{psef}}$ inside the interior of $\mathcal{C}$ is a polygonal path from $\Delta_X$ to $\Delta_Y$. By Lemma 10.6.4, $K_Z + \Delta$ is not big along this path, so by Lemma 10.6.5 each point has an ample model of smaller dimension. Walk along the path. On the open segment where the path runs along the edge of one polygon $\mathcal{W}_j$, the model $Z_j$ with its ample model $Z_j \to S_j$ is a Mori fibre space, after a choice of the boundary in general position. The path crosses from one polygon to the next at finitely many points. At such a point the ample model $R$ has dimension at most that of the neighbouring ones, and the two Mori fibre spaces on either side, together with the models of the polygons that meet at the point, form a diagram over $R$ in which the top variety has relative Picard number $2$ over $R$. The general position of the plane forces this diagram to be one of the four types of Definition 10.5.3. Concatenating the links met along the path gives $\sigma$.

The proof does not use the Sarkisov degree, and it does not prove that any particular algorithm terminates. Termination is replaced by finiteness of models: there are only finitely many polygons, so the walk meets finitely many walls.

### Examples

**Example 10.6.6 (the surface case, from the geography of $\mathbb{F}_1$).** In Example 9.4.11, $X = \mathbb{F}_1$ with the boundaries $\Delta_{s,u} = A + sE + uF$, and $\mathcal{C}_{\mathrm{psef}}$ is the rectangle $[\frac12, \frac34] \times [0, \frac34]$. Its boundary inside the interior of $\mathcal{C}$ consists of the segment $s = \frac12$, $u > 0$, where the ample model is the fibration $\mathbb{F}_1 \to \mathbb{P}^1$, and the segment $u = 0$, $s > \frac12$, where the log terminal model is the blow-down $\mathbb{F}_1 \to \mathbb{P}^2$ and the ample model is a point. The two segments meet at $(\frac12, 0)$, where the ample model is a point. Walking along the boundary from the first segment to the second crosses one wall, at $(\frac12, 0)$, and the diagram there is
$$\mathbb{P}^2 \longleftarrow \mathbb{F}_1 \longrightarrow \mathbb{P}^1$$
over $R = \mathrm{pt}$, the link of type I of Example 10.5.4.

**Example 10.6.7 (a degenerate slice).** Keep the setting of Example 10.6.6, but restrict to the line $u = 0$. Then $\mathcal{C}_{\mathrm{psef}} \cap \{ u = 0 \}$ is the segment $\frac12 \le s \le \frac34$. Its only boundary point in the interior of $\mathcal{C} \cap \{ u = 0 \}$ is $s = \frac12$, where $K_X + \Delta \equiv 0$ and the ample model is a point; the fibration over $\mathbb{P}^1$ is never seen, and there is no path to walk along. A one-parameter family of boundaries is too small: the two-dimensional slice is what lets the walk pass from one Mori fibre space to another.

### Proof

*Proof of Lemma 10.6.4.* Since $Z$ is $\mathbb{Q}$-factorial, every $\Delta \in V$ is $\mathbb{R}$-Cartier, and the map $V \to N^1(Z)$, $\Delta \mapsto [K_Z + \Delta]$, is affine and so continuous. By Theorem P7.5.12 the big cone is the interior of the pseudo-effective cone, an open subset of $N^1(Z)$, and bigness depends only on the numerical class. Its preimage is an open subset of $V$ containing $\Delta_0$. For the last statement, if $\Delta$ is in the interior of $\mathcal{C}$ and $K_Z + \Delta$ were big, a neighbourhood of $\Delta$ in $V$ would lie in $\mathcal{C}$ and in $\mathcal{C}_{\mathrm{psef}}$, so $\Delta$ would be an interior point of $\mathcal{C}_{\mathrm{psef}}$. $\square$

*Proof of Lemma 10.6.5.* Theorem 9.5.3, part 1, gives a log terminal model $\phi \colon Z \dashrightarrow Y$; then $Y$ is $\mathbb{Q}$-factorial, $(Y, \Gamma)$ is klt because $(Z, \Delta)$ is klt and $\phi$ only raises discrepancies, and $K_Y + \Gamma$ is nef. The divisor $\Gamma = \phi_* \Delta$ is big, as the push-forward of a big divisor by a birational contraction. Write $\Gamma \sim_{\mathbb{Q}} H + B$ with $H$ ample and $B \ge 0$ (Kodaira's lemma, Theorem P7.5.3), and for a small rational $\delta > 0$ put $\Gamma' = (1 - \delta) \Gamma + \delta B$. Then $(Y, \Gamma')$ is klt, since klt is an open condition on the coefficients, and $K_Y + \Gamma \sim_{\mathbb{Q}} K_Y + \Gamma' + \delta H$. Let $m$ be such that $D = m(K_Y + \Gamma)$ is Cartier. For $a \ge 1/m$, the divisor $aD - (K_Y + \Gamma') \sim_{\mathbb{Q}} (am - 1)(K_Y + \Gamma) + \delta H$ is nef and big, so $|bD|$ is base point free for $b$ large by Theorem 7.2.1. Let $Y \to W$ be the contraction defined by $|bD|$, after Stein factorization, so that $K_Y + \Gamma$ is the pull-back of an ample $\mathbb{Q}$-divisor on $W$. By Lemma 9.1.13 the sections of multiples of $K_Z + \Delta$ and of $K_Y + \Gamma$ agree, so the composite $Z \dashrightarrow W$ satisfies the condition of Definition 9.4.3, part 3, and is the ample model. Finally $\dim W$ is the Iitaka dimension of $K_Y + \Gamma$, which equals that of $K_Z + \Delta$, and this is less than $\dim Z$ because $K_Z + \Delta$ is not big. $\square$

*Proof of Corollary 10.6.3, granting Theorem 10.6.2.* Let $p \colon Z \to X$ and $q \colon Z \to Y$ be a common resolution with $Z$ smooth and $q = \sigma \circ p$, and put $\Phi = 0$. Since $X$ is terminal, $K_Z = p^* K_X + \sum_i a_i E_i$ with $a_i > 0$ for every $p$-exceptional prime divisor $E_i$. Run the $K_Z$-program over $X$ with scaling of an ample divisor. Over $X$ every divisor is big, since $p$ is birational, so the program terminates by Theorem 9.3.11 and Corollary 9.1.12, with a log terminal model $Z' \to X$ of $K_Z$ over $X$. On $Z'$ the divisor $K_{Z'} \equiv_X \sum_i a_i E_i'$, the push-forward of $\sum_i a_i E_i$, is nef over $X$ and exceptional over $X$, so it is zero by the negativity lemma (KM98, Lemma 3.39). Hence every $E_i$ is contracted, $Z' \to X$ is small, and a small birational morphism onto a $\mathbb{Q}$-factorial variety is an isomorphism. Each step over $X$ contracts an extremal ray of $\overline{NE}(Z_k / X)$, a face of $\overline{NE}(Z_k)$, so the run is a run of the $K_Z$-program, and $\varphi$ contracts a $K_X$-negative extremal ray by Lemma 10.5.2. So $X \to S$ is an output of the $K_Z$-program, and the same argument applies to $Y \to T$. The two are Sarkisov related, and Theorem 10.6.2 applies. $\square$

### Exercises

1. (A) Show that every Mori fibre space $X \to S$ of a $\mathbb{Q}$-factorial klt pair $(X, \Delta)$ is Sarkisov related to itself, with $(Z, \Phi) = (X, \Delta)$, and that the induced map is the identity, a composite of no links.
2. (A) In Example 10.6.6 list the ample models at all points of the boundary of $\mathcal{C}_{\mathrm{psef}}$, including the points on the edges $s = \frac34$ and $u = \frac34$ of $\mathcal{C}$, and explain why the points on these edges are excluded from the walk.
3. (B) Show that the hypothesis that $\Delta$ is big cannot be dropped from Lemma 10.6.5 without some form of abundance: give a klt pair with $K + \Delta$ nef, not big, and not known to be semiample by the base point free theorem alone, and say which conjecture of this volume would give semiampleness.
4. (B) Let $X = \mathbb{P}^1 \times \mathbb{P}^1$ with the two projections. Construct a pair $(Z, \Phi)$ and a two-dimensional polygon of boundaries on $Z = X$ whose pseudo-effective region has boundary path passing from the ample model $\mathrm{pr}_1$ to the ample model $\mathrm{pr}_2$, and identify the link of type IV at the corner.
5. (B) In the proof of Corollary 10.6.3, where is terminality of $X$ used? Show by an example with $X$ canonical and not terminal that $Z' \to X$ need not be an isomorphism, and explain how a $\mathbb{Q}$-factorial terminal model of $X$ repairs the argument.
6. (C) Read HM13 and explain why the plane of boundaries must be chosen in general position: give an example of a polygon in which three or more polytopes $\mathcal{W}_j$ meet at a point of the boundary path, and describe the diagram that would result there.

### Lean

The map node MM3YGGD1TZ, the Sarkisov program, has the planned Lean statement `MinimalModel.Sarkisov`. At the pinned map it is not yet in the project library: the vocabulary of Mori fibre spaces and of links is missing. Corollary 10.6.3 and the two lemmas are not formalised.

### Notes and history

Hacon and McKernan proved the Sarkisov program in all dimensions in 2009, published as HM13, as an application of BCHM10. Their proof replaces Corti's untwisting algorithm by the geography of models of Shokurov and of BCHM, and it does not control the Sarkisov degree. Whether the links can be chosen so that the degree drops, as in Corti's algorithm, is the strong Sarkisov program of the last section of this chapter. Kaloghiros described the relations among Sarkisov links in the same framework, using slices of boundaries of higher dimension.
