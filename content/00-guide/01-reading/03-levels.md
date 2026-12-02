---
title: Levels and the status of a section
nodes: []
sources: []
reads_with: []
requires: []
level: guide
status: drafted
drafted_by: writer@claude-opus-5-5
reviewed_by: []
---
## Levels and the status of a section

Each section has a *level*. The level says how the section is written and what it assumes.

| Level | Volumes | Style |
|---|---|---|
| guide | P0 Ch. 1 and 2, Volume 0 | short chapters, no proofs, the status table |
| prereq | P0 to P8 | complete proofs; each definition is followed by two examples; the text follows a standard book closely and names it; 15 to 30 exercises per chapter |
| background | 1 | complete proofs; each definition is followed by two examples |
| core | 2 to 8 | examples first, then the theorem, then the proof in words, then the full proof; each chapter ends with a computation by hand; each flip is first seen in a toric or weighted example |
| advanced | 9 to 12 | proof maps before proofs; induction diagrams; full proofs of the key lemmas, and page references for the others |
| research | 13 to 17 | full statements, proof sketches and a dated status; claims from preprints are marked claimed |

Two examples show the difference. P0 Section 3.2 proves the Nullstellensatz in full, with Zariski's lemma, because it is at level prereq. Volume 17 states the termination conjecture and reports the claims on it with dates, because it is at level research. It gives the ideas of the proofs and points to the papers for the details.

Each section also has a *status*. The status says how far the text has been checked.

- **drafted.** A writer wrote the section from the papers, the map and the Lean code. Nobody has checked it. Every section of this edition is drafted.
- **checked.** A second pass and the scripts found no problem: each cited result exists at the cited place, each link resolves, the parts are present and in order, and each exercise has a grade.
- **reviewed.** A person with the right background read the section and signed it with a name in `reviewed_by`. Only a person can set this status.

A chapter that is not reviewed carries the mark **Draft** at its start. Each release has a PDF and an EPUB of each volume, and in this edition every chapter has the mark. A volume is final when all its chapters are reviewed. Treat a drafted chapter as notes that can contain errors. Please report errors at <https://github.com/tamnd/mmp-handbook/issues>.

Each exercise has a grade.

- (A) Routine. The exercise applies a definition or a theorem of the section to an example.
- (B) Needs an idea. The exercise has a hint.
- (C) Hard, or research level.

An exercise that asks for a machine check in Lean also has the mark (M).

### Exercises

1. (A) Find the level and the status of this section in its source file.
2. (A) Find the level of P0 Section 3.2 and of Volume 17 Section 1.1 in their source files, and check them against the table.
3. (A) In this edition, which chapters of the handbook carry the mark Draft? Explain your answer from the definition of the status.
