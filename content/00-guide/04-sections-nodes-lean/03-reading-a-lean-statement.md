---
title: Reading a Lean statement
nodes: [MMRP5RX4JJ]
sources: [Har77]
reads_with: [Har77:V.5]
requires: []
level: guide
status: drafted
drafted_by: writer@claude-opus-5-5
reviewed_by: []
---
## Reading a Lean statement

### An example: Castelnuovo's theorem in Lean

The statements of tamnd/mmp-lean are definitions of type `Prop` in the namespace `MinimalModel`. A definition of type `Prop` is a proposition. It states a theorem and does not prove it. A proof is a term of that type, with a name of its own. Here is Castelnuovo's contraction theorem, which P5 Section 7.1 proves and Volume 2 uses. The Lean code states it in the file `MinimalModel/Statements/LowDim.lean`:

```lean
def Castelnuovo [IsAlgClosed k] [CharZero k] : Prop :=
  ∀ A : PairModel k, A.IsSmoothSurface →
    ∀ (E : PrimeDivisor A.X) (hE : height E.1 = 1),
      A.I.dot (Divisor.toReal (Finsupp.single E 1)) ⟨E.1, hE⟩ = -1 →
      A.I.dot A.P.KΔ ⟨E.1, hE⟩ = -1 →
      ∃ (Y : NormalVariety k) (f : A.X.toScheme ⟶ Y.toScheme), Y.IsSmooth ∧ Y.dim = 2 ∧
        IsProjective Y ∧ f ≫ Y.str = A.X.str ∧ IsProper f ∧
        ∃ (p : Y.toScheme) (hp : IsClosed ({p} : Set Y.toScheme)), f.base E.1 = p ∧
          f.base ⁻¹' {p} = closure {E.1} ∧ IsIso (f ∣_ ⟨{p}ᶜ, hp.isOpen_compl⟩)
```

Node: MMRP5RX4JJ · Lean: `MinimalModel.Castelnuovo`

Read it line by line.

- The field $k$ is a variable of the file, with `[Field k]`. The two brackets `[IsAlgClosed k]` and `[CharZero k]` add that $k$ is algebraically closed of characteristic 0.
- `PairModel k` is a structure with four fields: the variety `X` over $k$, a pair `P` on it, an intersection theory `I`, and a proof that `X` is projective. A structure is a record of data and proofs. `A.IsSmoothSurface` says that $X$ is smooth, of dimension 2, and that the boundary $\Delta$ of the pair is 0.
- `E` is a prime divisor of $X$, that is an irreducible curve. The hypothesis `hE` says that the generic point `E.1` of $E$ has height 1, so $E$ has codimension 1.
- The next two lines are the hypotheses $E^2 = -1$ and $K_X \cdot E = -1$. `A.I.dot D C` is the intersection number of a divisor $D$ with a curve $C$. With $\Delta = 0$, `A.P.KΔ` is $K_X$.
- The conclusion asks for a smooth projective surface $Y$ and a proper morphism $f \colon X \to Y$ over $k$. The equation `f ≫ Y.str = A.X.str` says that $f$ commutes with the structure morphisms to $\operatorname{Spec} k$.
- The last two lines give a closed point $p$ of $Y$. The morphism maps the generic point of $E$ to $p$. The fibre of $f$ over $p$ is the closure of the generic point, that is $E$ as a set. The morphism is an isomorphism over $Y \setminus \{p\}$.

### The differences from the text

The section "Lean" of each theorem section reports the differences between the Lean statement and the text. Here there are two.

- **The field.** Hartshorne proves the theorem over an algebraically closed field of any characteristic (Har77, Theorem V.5.7). The Lean statement asks also for characteristic 0. So it is the case of characteristic 0 of the theorem, as the other statements of the program in mmp-lean are (Section 3.1).
- **The conclusion.** Hartshorne concludes that $X$ is isomorphic to the blow-up of $Y$ at $p$, with $E$ as the exceptional curve. The Lean statement concludes that $f$ contracts $E$ to a point and no other curve. By Theorem P5.7.12, part 1, a birational morphism of smooth projective surfaces that contracts one curve is the blow-up of a point. So the two conclusions are equivalent. The Lean form needs no blow-up of schemes.

The hypotheses of a Lean statement have names, and a black box of the text is a named hypothesis of the Lean code. So the reader sees the same list in both places.

### The fidelity checks

A Lean statement can be wrong in a way that the Lean compiler does not see. It can state a weaker result, or a result that is true for a trivial reason. So each statement goes through a set of checks, the fidelity checks of the specification of tamnd/mmp.

| Check | What it asks | Castelnuovo's theorem |
|---|---|---|
| F1. Elaboration | the file builds, it has no `sorry`, and it uses only the three standard axioms | passed |
| F2. Positive instances | the hypotheses hold in a known case, so the statement is not empty | `MinimalModel.blowUpPlanePairModel_castelnuovo_hyp`: the curve $E$ on $\mathbb{F}_1$, with the boundary 0, has $E^2 = -1$ and $K \cdot E = -1$ |
| F3. Negative instances | a wrong variant is false or trivial | `MinimalModel.castelnuovoNoPoint`: without the conditions on $p$, the identity of $X$ satisfies the conclusion (`MinimalModel.CastelnuovoNoPoint`) |
| F4. Triviality attack | a strong prover tries to prove the statement in a trivial way | `MinimalModel.castelnuovo_conclusion_not_id`: the identity of $X$ does not satisfy the condition on the fibre |
| F5. Round trip | a second model translates the Lean code to English without the docstring, and a person compares the result with the source | not yet passed |
| F6. Human review | two birational geometers sign that the Lean statement means the docstring | not yet passed |
| F7. Pinning | the hash of the statement file is fixed, and each proof is checked against the pinned statement | |

The record of these checks is the file `records/fidelity.json` of tamnd/mmp. A statement that passes the checks for its class has the Lean status `faithful`. The record for `MinimalModel.Castelnuovo` marks F1 to F4 as passed and F5 and F6 as not passed. So the status is `stated`.

The checks find real errors. An earlier form of the statement had no condition on the fibre. A morphism that contracts $E$ and also a curve $C$ with $C^2 = -2$ and $C \cdot E = 1$ satisfied it, because $C$ becomes a $(-1)$-curve after $E$ is contracted (Exercise 3). So the earlier form was weaker than the theorem. The round trip F5 found the gap, and tamnd/mmp-lean#101 added the condition `f.base ⁻¹' {p} = closure {E.1}`.

### Statements and proofs

A statement and its proof have different names, and often different files. The abstract Shokurov lemma of Section 4.2 is the statement `MinimalModel.ShokurovLemma` in `MinimalModel/Statements/Shokurov.lean`. The proof is the theorem `MinimalModel.shokurovLemma` in `MinimalModel/Reductions/Shokurov.lean`. The file of the statement does not import the proof. Check F7 compares the type of the proof with the pinned statement, so a proof cannot change the statement that it proves.

**The axioms.** The Lean command `#print axioms MinimalModel.Castelnuovo` lists the axioms that a declaration uses. For the statements of mmp-lean the list is `propext`, `Classical.choice` and `Quot.sound`, the standard axioms of Lean and Mathlib. A proof that adds an axiom, or that uses `sorry`, does not count as `proved`.

### Exercises

1. (A) In the Lean statement above, find the line that says that $f$ is a morphism over $k$, the condition that says that $f$ contracts no curve other than $E$, and the condition that says that $f$ is an isomorphism over $Y \setminus \{p\}$.
2. (A) The statement does not say that $E$ is a smooth rational curve. Use the adjunction formula $2p_a(E) - 2 = E^2 + K_X \cdot E$ to show that the two hypotheses imply $p_a(E) = 0$.
3. (B) Let $X_1 = \mathrm{Bl}_p \mathbb{P}^2$ with exceptional curve $E_1$, and let $X$ be the blow-up of $X_1$ at a point of $E_1$, with exceptional curve $E$. Let $C$ be the strict transform of $E_1$ in $X$. Show that $C^2 = -2$, $E^2 = -1$ and $C \cdot E = 1$. Show that the composite $f \colon X \to \mathbb{P}^2$ maps $E$ to a point $p$ and is an isomorphism over $\mathbb{P}^2 \setminus \{p\}$, but that its fibre over $p$ is $E \cup C$. Which condition of the Lean statement does $f$ fail? (Hint: Proposition P5.6.4 gives the class of a strict transform.)
4. (A) Show that the variant `MinimalModel.CastelnuovoNoPoint` holds for a trivial reason: take $Y = X$, $f$ the identity, and any closed point $p$. Which conditions of `MinimalModel.Castelnuovo` does the identity fail?
