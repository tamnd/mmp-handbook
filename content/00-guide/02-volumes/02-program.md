---
title: The program volumes
nodes: []
sources: [KM98, BCHM10, Kol92, Mat02, Fuj11]
reads_with: []
requires: []
level: guide
status: drafted
drafted_by: writer@claude-opus-5-5
reviewed_by: []
---
## The program volumes

The program has eighteen volumes. The column "Needs" lists the earlier program volumes that a volume uses. A chapter number in brackets means that the volume uses only those chapters of that volume.

| | Volume | Level | Pages | Needs |
|---|---|---|---|---|
| 0 | How to read this handbook | guide | 60 | none |
| 1 | Divisors, curves and cones | background | 220 | the P volumes; 4 (Ch. 1) |
| 2 | The MMP for surfaces | core | 380 | 1; 3 (Ch. 3, 5); 4 (Ch. 1 to 3) |
| 3 | The toric MMP | core | 300 | 1, 2 |
| 4 | Singularities of pairs | core | 420 | 1, 2, 3 |
| 5 | Vanishing theorems and multiplier ideals | core | 210 | 1, 4 |
| 6 | Rational curves and bend-and-break | core | 200 | 1, 2 |
| 7 | Cone and contraction theorems | core | 360 | 1, 4, 5, 6 |
| 8 | Flips, flops and the 3-fold MMP | core | 460 | 1, 3, 4, 5, 6, 7 |
| 9 | BCHM: existence of minimal models | advanced | 440 | 1, 3, 4, 5, 7, 8 |
| 10 | Abundance, termination and the Sarkisov program | advanced | 400 | 1, 2, 4, 7, 8, 9 |
| 11 | The MMP in positive and mixed characteristic | advanced | 380 | 2, 4, 5, 7, 8, 9, 10 |
| 12 | Boundedness, complements and BAB | advanced | 420 | 2, 4, 5, 7, 8, 9, 10 |
| 13 | Moduli of stable varieties | research | 400 | 4, 9, 12 |
| 14 | K-stability and K-moduli of Fano varieties | research | 440 | 4, 7, 12, 13 |
| 15 | The MMP for foliations | research | 360 | 4, 7, 8 |
| 16 | The 2026 frontier: generalized pairs, Kähler spaces, 4-folds | research | 320 | 9, 10, 12 |
| 17 | Open problems | research | 120 | all |

The page counts are estimates. Volume 1 needs the first chapter of Volume 4, and Volume 4 needs Volume 1. This is not a loop: Volume 4 Chapter 1 gives the definitions of pairs and discrepancies, and Volume 1 uses only these definitions in its overview.

Each program volume lists in its `volume.yaml` the prerequisite chapters it needs. For example, Volume 1 needs P3 Chapters 4 and 6 to 13, P4 Chapters 2 to 6, P5 Chapters 1, 4 to 6, 8 and 10 to 12, and P7 Chapters 1 to 7, with some chapters of P0, P1 and P8.

An example shows how to use the column. A student wants the proof of the existence of 3-fold flips in Volume 8. Volume 8 needs Volumes 1, 3, 4, 5, 6 and 7. Volume 7 needs nothing outside this list, so the student reads Volumes 1, 3, 4, 5, 6, 7 and 8. Volumes 3, 4 and 6 also need Volume 2, so Volume 2 joins the list.

Some program volumes overlap P7 and P8. The rule that splits the material is this. The P volume gives the absolute case and the smooth case, with full proofs. The program volume gives the relative case, the singular case and the case of pairs, and cites the P volume for the rest. So Volume 1 cites Kleiman's criterion from P7 and proves the relative version (Theorem 1.2.30).

Volumes 16 and 17 are dated reports. They are written again at each milestone of the project.

### Exercises

1. (A) Use the table to list every volume that Volume 9 needs, directly or through other volumes.
2. (A) List the volumes and chapters that a student needs for Volume 6, directly or through other volumes.
3. (B) Find a longest chain of volumes $V_1, V_2, \ldots, V_r$ such that each $V_{i+1}$ needs $V_i$. Ignore the bracketed chapter entries and Volume 17. Show that such a chain has at most twelve volumes, and find one with twelve. (Hint: start at Volume 1 and look at Volumes 9, 10 and 12.)
