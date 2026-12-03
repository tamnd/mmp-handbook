---
title: Numbering and cross references
nodes: []
sources: [KM98, Har77]
reads_with: []
requires: []
level: guide
status: drafted
drafted_by: writer@claude-opus-5-5
reviewed_by: []
---
## Numbering and cross references

### An example

Section 2.3 cites "Corollary P5.12.23". Read the number from the left. The prefix P5 names the prerequisite volume P5, on curves and surfaces. The 12 names its Chapter 12, the minimal model program for surfaces. The 23 says that the corollary is item 23 of that chapter. The chapter has three sections, and the corollary is in the third, P5 Section 12.3. The items are counted over the whole chapter, so the section number does not appear in the item number.

The source file of P5 Section 12.2, the section before, starts with this front matter:

```yaml
title: The cone theorem and extremal contractions of surfaces
sources: [KM98, Mor82, Har77, Bea96]
reads_with: [KM98:ch1, Mor82:sec1, Har77:V.5]
requires: [P0.8, P3.6, P3.13, P4.5, P4.6, P5.5, P5.6, P5.7, P5.11]
level: prereq
kind: theorem
```

Read it as follows. The section uses P0 Chapter 8, P3 Chapters 6 and 13, and five more chapters. It reads in parallel with Chapter 1 of KM98, Section 1 of Mori's paper Mor82 and Section V.5 of Hartshorne. Its level is `prereq`, and it is a theorem section, so it has the six parts of Section 4.1.

### The rules

- **Items.** Definitions, theorems, examples and the other numbered items have the number of their volume, their chapter and their place in the chapter. In the P volumes the number has the prefix of the volume: Theorem P5.7.2 is item 2 of Chapter 7 of P5. In the program volumes it has no prefix: Theorem 8.3.4 is item 4 of Chapter 3 of Volume 8. The items of one chapter share one count, over all of its sections in order.
- **The writer types no numbers.** The writer types a head such as `**Theorem (Castelnuovo's contractibility criterion).**`. The command `python -m mhb number --write` writes the number into the head, so the source on GitHub reads as the book does. In P5 Section 7.1 this head becomes `**Theorem P5.7.4 (Castelnuovo's contractibility criterion).**`.
- **Sections.** A section has the number of its chapter and its place: Section 3.2 is the second section of Chapter 3 of the same volume. A reference to another volume names it: "P0 Section 6.3", "Volume 4, Chapter 2".
- **Requires.** The source file of each section lists the chapters it uses, in the form `P5.6` (P5 Chapter 6) or `3.4` (Volume 3 Chapter 4). A key with no chapter, such as `P4`, names a whole volume. The check `mhb check` reports a key that does not resolve. A P key must be P0 to P8, and its chapter, if it has one, must be a chapter of the plan. A program key must be 0 to 17.
- **Reads with.** The source file also lists the places in standard books that read in parallel, in the form `KM98:2.7` (KM98, item or section 2.7) or `Mat02:ch14` (Matsuki, Chapter 14). The part before the colon must be a key of a paper of the map of tamnd/mmp, or of a record in the folder `books/` of the handbook.
- **Sources.** The key `sources` lists the papers and books that the section cites, with the same keys.
- **Numbers in other books.** A theorem number of another book is given only when it is checked. Otherwise the handbook gives the chapter only. For example, the handbook cites KM98, Theorem 3.7 for the cone theorem and Har77, Theorem V.5.7 for Castelnuovo's theorem.

### Exercises

1. (A) Decode the references "Example 4.2.8", "Definition P3.10.28" and "Volume 4, Theorem 4.2.19". Say in each case the volume, the chapter and the item.
2. (A) Write the `requires` key for each of these: P7 Chapter 3; Volume 9 Chapter 2; all of P4. Which of the keys `P9.1`, `P5.13`, `18` and `P0` resolve? (Hint: P5 has 12 chapters in the plan.)
3. (B) A chapter has three sections with 4, 0 and 5 numbered items. A writer adds a new example at the end of the first section. Which numbers change, and why does no other chapter change?
