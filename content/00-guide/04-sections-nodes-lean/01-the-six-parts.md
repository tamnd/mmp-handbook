---
title: The six parts of a section
nodes: []
sources: [Har77, Bea96]
reads_with: []
requires: []
level: guide
status: drafted
drafted_by: writer@claude-opus-5-5
reviewed_by: []
---
## The six parts of a section

### An example: Castelnuovo's criterion in P5

Open P5 Section 7.1, on Castelnuovo's contractibility criterion. Its source file starts with this front matter:

```yaml
title: Castelnuovo's contractibility criterion
sources: [Har77, Bea96, Rei97]
reads_with: [Har77:V.5, Bea96:ch2]
requires: [P1.6, P1.9, P3.4, P3.6, P3.7, P3.10, P3.11, P4.2, P4.4, P4.6, P5.5, P5.6]
level: prereq
kind: theorem
status: drafted
```

The section has the kind `theorem`, so it has six parts, each under a heading of its own. Here is what each part of P5 Section 7.1 contains.

1. **Statement.** Definition P5.7.1 defines a $(-1)$-curve and the contraction of a curve. Two lemmas follow, then Theorem P5.7.4, the criterion: a $(-1)$-curve $E$ on a smooth projective surface $X$ contracts to a smooth point of a smooth projective surface $Y$. Corollary P5.7.5 gives the consequences. Under each lemma, the theorem and the corollary there is a line that starts with "Lean:".
2. **Proof in words.** Two paragraphs give the idea. A line bundle $M = H + aE$ is trivial on $E$ and ample away from $E$, and its morphism contracts $E$. The image point is smooth, because the formal neighbourhood of $E$ gives the ring $k[[u, v]]$.
3. **Examples.** Example P5.7.6 computes the construction in full for $\mathrm{Bl}_p \mathbb{P}^2$, and the result is the blow-down to $\mathbb{P}^2$. Example P5.7.8 shows that a hypothesis is necessary. A curve $C \cong \mathbb{P}^1$ with $C^2 = -2$ also contracts, but the image point is singular.
4. **Exercises.** Six exercises: two of grade (A), three of grade (B) and one of grade (C).
5. **Lean.** The part says what Mathlib has (power series, adic completions) and what it does not have (blow-ups of surfaces and the intersection pairing).
6. **Notes and history.** Castelnuovo proved the criterion in 1901. The proof of the section follows Hartshorne (Har77, Theorem V.5.7), and Beauville gives the same argument over $\mathbb{C}$ (Bea96, Theorem II.17). The part gives the literature state, `theorem`.

The full proof comes after the examples, under the heading "Proof". In the P volumes and in the core volumes the proof is in this place. So a reader sees the idea and the examples before the details.

### The six parts

A section of a P volume or of a program volume has these parts, in this order. Each part is a heading of level three in the source file.

1. **Statement.** The new definitions, then the results, each with a number and a name in bold. Under each result there is a line that links it to Lean, a Node line or a Lean line (Section 4.2). In a P volume this part gives the results as a textbook gives them.
2. **Proof in words.** One to three paragraphs that give the idea of the proof and say where the difficulty is. A reader who stops here knows why the theorem is true.
3. **Examples.** At least one example computed in full, and one example where a hypothesis fails and the conclusion fails with it.
4. **Exercises.** Three to eight exercises. Each exercise starts with its grade: (A) routine, (B) needs an idea, (C) hard. An exercise that asks for a machine check also has the grade (M). A chapter can add a file `problems.md` with longer problems.
5. **Lean.** The Lean names of the statements, the Lean status, and the points where the Lean statement differs from the text. Section 4.3 shows how to read a Lean statement.
6. **Notes and history.** Who proved the result, when, and where. The other proofs, the generalizations, what is open, and the literature state.

The *kind* of a section tells which parts it must have. The key `kind` of the front matter gives it.

| Kind | Parts | Example |
|---|---|---|
| `theorem` | all six | P5 Section 7.1 |
| `background` | may omit "Proof in words" | Volume 4, Section 1.1, on pairs and the discrepancy on one model |
| `survey` | may omit "Exercises", and gives a sketch in place of a full proof | most sections of Volumes 16 and 17 |

The check `mhb check` reports a fault when a required part is missing or when the parts are not in this order. It gives a warning when a theorem section has fewer than three or more than eight exercises. It also gives a warning when a theorem, a proposition, a lemma or a corollary has no line that links it to Lean.

### The front matter

The front matter of the source file gives the data of the section that is not text.

- `level`: `guide` for this volume, `prereq` for the P volumes, and `background`, `core`, `advanced` or `research` for the program volumes. A section of a level other than `guide` must have a kind. The sections of this guide have no kind.
- `requires`, `reads_with` and `sources`: the chapters that the section uses, the places in standard books that read with it, and the papers and books that it cites (Section 3.4).
- `nodes`: the tags of the nodes of the map that the section states.
- `status`: `drafted`, `checked` or `reviewed`, with `drafted_by` and `reviewed_by`. Only a person who has read the section sets `reviewed`, and then `reviewed_by` must name that person. The check reports a section with the status `reviewed` and an empty `reviewed_by`.

### Exercises

1. (A) Three sections have these parts, in this order. Say for each section whether `mhb check` reports a fault, and why.
   - Kind `theorem`: Statement, Examples, Proof in words, Exercises, Lean, Notes and history.
   - Kind `background`: Statement, Examples, Exercises, Lean, Notes and history.
   - Kind `survey`: Statement, Examples, Lean, Notes and history.
2. (A) The front matter of P5 Section 7.1 has the key `reads_with: [Har77:V.5, Bea96:ch2]`. Say which places of which books read with the section. Which key of `requires` names Chapter 6 of P3?
3. (B) Let $X$ be the blow-up of $\mathbb{P}^2$ at ten distinct points of a smooth plane cubic $C$, and let $E$ be the strict transform of $C$. Show that $E^2 = -1$ and $K_X \cdot E = 1$. Which hypothesis of Theorem P5.7.4 fails? Show that no birational morphism $f \colon X \to Y$ to a smooth projective surface contracts $E$ and no other curve. So $E$ is an example of the kind that the part "Examples" asks for. (Hint: use Theorem P5.7.12, part 1, on the factorization of birational morphisms, and the genus of $E$.)
4. (B) Example P5.7.8 uses a curve $C \cong \mathbb{P}^1$ with $C^2 = -2$. Show that $K \cdot C = 0$ for such a curve on a smooth projective surface. Which of the two hypotheses $C^2 = -1$ and $K \cdot C = -1$ of Section 4.3 fail?
