---
title: The node line
nodes: [MMRP5RX4JJ, MM43H6ZSWY, MMTJ3YNHTG, MMBTDMD2XP]
sources: []
reads_with: []
requires: []
level: guide
status: drafted
drafted_by: writer@claude-opus-5-5
reviewed_by: []
---
## The node line

### An example: four nodes

A statement that has a node in the map of tamnd/mmp has a line under it. In the source file the writer types the tag of the node and the Lean name:

```markdown
Node: MMRP5RX4JJ · Lean: `MinimalModel.Castelnuovo`
```

The build adds two states from the records of the map: the Lean status and the literature state. Here is the same line as the book prints it:

Node: MMRP5RX4JJ · Lean: `MinimalModel.Castelnuovo`

The tag is a link to the page of the node on the site of the map. The writer never types the two states, so they cannot be out of date.

Four nodes show the range of the states. The table gives the states when this section was written. The book prints the states of the edition, so they can be newer than the table.

| Node | Statement | Lean name | Lean status | Literature |
|---|---|---|---|---|
| MM43H6ZSWY | the abstract Shokurov lemma | `MinimalModel.ShokurovLemma` | `proved` | `theorem` |
| MMRP5RX4JJ | Castelnuovo's contraction theorem | `MinimalModel.Castelnuovo` | `stated` | `theorem` |
| MMTJ3YNHTG | termination of flips in dimension $n$ | `MinimalModel.Termination` | `open` | `conjecture` |
| MMBTDMD2XP | termination for lc 4-folds with rational boundary | `MinimalModel.TerminationLc4Rational` | `claimed` | `claimed` |

Read the rows one by one.

- The Shokurov lemma is a statement on sequences with an invariant that improves at each step. It has no geometry, and it uses Mathlib only. The proof `MinimalModel.shokurovLemma` is complete, so the status is `proved`.
- Castelnuovo's theorem has a published proof (Har77, Theorem V.5.7, and P5 Section 7.1). The Lean statement exists, but it has no proof yet. So a theorem of the literature has the Lean status `stated`.
- The termination of flips is a theorem for $n \le 3$ and open for $n \ge 4$. The node is the conjecture for all $n$, so its status is `open`. Volume 1 states it as Conjecture 1.1.18, with the line ``Node: MMTJ3YNHTG · Lean: `MinimalModel.Termination` ``.
- The termination for lc 4-folds with rational boundary is claimed. AxiomMath/MMP, at the commit 1f9ade3670, has a proof that the Lean kernel checks, in its own vocabulary. The handbook writes "termination for these 4-folds is claimed", never "proved". The status stays `claimed` until the audit of that proof passes and the bridge to the vocabulary of mmp-lean builds. Then the status becomes `proved-ext`.

### The Lean status

The Lean status tells how far the Lean code has come. The tool `mmp index` of tamnd/mmp computes it from the Lean code and the records. Nobody writes it by hand.

| Status | Meaning |
|---|---|
| `unstated` | the node has no Lean statement yet |
| `stated` | the Lean statement exists and builds |
| `faithful` | the statement passed the fidelity checks for its class (Section 4.3) |
| `proved` | a Lean proof in mmp-lean exists, it uses only the three standard axioms, and each node that it uses is `proved` |
| `proved-mod` | a Lean proof exists that takes other nodes as named hypotheses, for example a published theorem that is not yet in Lean |
| `proved-ext` | a proof exists only in an external library, through the bridge; the site gives the source, the commit and the result of the audit |
| `open` | the statement is an open conjecture, and nobody claims a proof |
| `claimed` | the statement is a new claim; it is never a hypothesis of another node |
| `refuted` | a Lean proof of the negation exists |

### The literature state

The literature state tells what mathematicians know.

| State | Meaning |
|---|---|
| `theorem` | the result has a published proof that the experts accept |
| `claimed` | a proof is announced, and the experts have not yet accepted it |
| `conjecture` | the result is open |
| `refuted` | the result is false |

The two states are separate. A theorem of the literature is often only `stated` in Lean, as Castelnuovo's theorem shows. A Lean proof of a statement that is only claimed in the literature does not change the literature state. The Lean proof shows that the Lean statement follows from the Lean definitions. The literature state is about the published mathematics.

### The rules

- **The text never claims more than the states.** If the literature state of a node is `conjecture`, `claimed` or `refuted`, or its Lean status is `open` or `claimed`, the text of the section must say so in words. The check `mhb check` looks for the word "open" or "conjecture", "claimed", or "refuted", and it reports a fault when the word is missing.
- **The form of the line.** A Node line has the form ``Node: TAG · Lean: `Name` ``. The tag must be a node of the map, and the check reports a fault if it is not. The Lean name should be the Lean statement or the Lean proof of the node, and the check gives a warning if it is not. The tag should also be in the key `nodes` of the front matter.
- **A result with no node.** A result that has no node has a plain Lean line. The line gives a name outside mmp-lean, or says that the result is not in Lean. For example, P2 Section 6.3 has the line "Lean: Mathlib `SheafOfModules.pushforward` and `SheafOfModules.pullback`; ...", and P5 Section 7.1 has the line "Lean: not in Lean as stated." A plain Lean line has no states, because the map has no record of the result.

### Exercises

1. (A) A node has the Lean status `proved-mod` and the literature state `theorem`. Say in two sentences what a reader may conclude, and what not.
2. (A) For each of the four nodes of the table, say which words `mhb check` looks for in a section that states the node. Which node needs no word?
3. (B) The node MMFPRYMSNJ is the Shokurov reduction, `MinimalModel.ShokurovReduction`. In Lean it is the implication `ACCMld k n → LSCMld k n → Termination k n`: the ACC and the lower semicontinuity of minimal log discrepancies in dimension $n$ give the termination of flips in dimension $n$. Both hypotheses are open conjectures. Suppose that a complete Lean proof of the Shokurov reduction is written. Explain why the status of MMTJ3YNHTG stays `open`, and why its literature state stays `conjecture`.
4. (B) A writer puts the line ``Node: MMTJ3YNHTG · Lean: `MinimalModel.ShokurovLemma` `` under a conjecture. What does `mhb check` report? Why is the line misleading for a reader, even though it does not fail the check?
