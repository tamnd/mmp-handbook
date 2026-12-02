---
title: The prerequisite volumes
nodes: []
sources: [Rei88, Sha13, Har92, Har77, Vak25, Laz04, Deb01, KM98, CLS11, Bea96, Rei97, AM69]
reads_with: []
requires: []
level: guide
status: drafted
drafted_by: writer@claude-opus-5-5
reviewed_by: []
---
## The prerequisite volumes

| | Volume | Level | Pages | Spine texts | Chapters |
|---|---|---|---|---|---|
| P0 | Guide and classical varieties | upper undergraduate | 350 | Reid, *Undergraduate algebraic geometry*; Shafarevich, Vol. 1; Harris | 8 |
| P1 | Commutative algebra for geometry | first graduate year | 450 | Atiyah-Macdonald; Matsumura; Eisenbud | 13 |
| P2 | Categories, homological algebra and sheaves | first graduate year | 300 | Vakil Part I; Weibel | 8 |
| P3 | Schemes, divisors and line bundles | first graduate year | 550 | Vakil; Hartshorne II; Görtz-Wedhorn I | 13 |
| P4 | Cohomology and duality | first and second year | 500 | Hartshorne III; Vakil; Görtz-Wedhorn II; Stacks | 9 |
| P5 | Curves and surfaces | second year | 550 | Hartshorne IV and V; Beauville; Reid, Park City notes | 12 |
| P6 | Complex geometry and Hodge theory | second year | 400 | Huybrechts; Voisin I; Griffiths-Harris | 8 |
| P7 | Intersection numbers, positivity and vanishing | second year | 450 | Lazarsfeld I and II; Debarre Ch. 1 | 11 |
| P8 | Tools of birational geometry: rational curves, resolution, toric varieties, singularities | second year | 500 | Debarre; Kollár-Mori Ch. 1 and 4; Kollár, *Lectures on resolution*; Cox-Little-Schenck; Reid, *Young person's guide* | 13 |

The page counts are estimates. The volumes depend on each other almost in a line: P0, P1, P2, P3, P4, then P5 and P6, then P7 and P8. P1 needs P0 only for motivation. P2 needs the first three chapters of P1, and P3 needs P1 and three chapters of P2. P4 needs P1, P2 and P3. P5 needs P3 and P4, and P6 needs P1 to P4, so a student can read P5 and P6 at the same time. P7 needs P4, P5 and P6, and P8 needs P4, P5 and P7. Each volume lists these needs in its `volume.yaml`.

An example shows how to read these needs. A student who knows Hartshorne Chapters II and III wants the positivity of P7. P7 needs P4, P5 and P6. The student knows most of P4 from Hartshorne III and can check it with the exercises. P5 covers curves and surfaces, which is Hartshorne IV and V, and P6 covers the complex geometry that the analytic proofs of vanishing use. So this student reads P5 and P6 before P7.

All nine P volumes, P0 to P8, are drafted in this edition. The chapters of P0 are: how to read the handbook; the MMP in one chapter; affine varieties; projective varieties; rational maps and the quadratic transformation of $\mathbb{P}^2$; dimension, tangent spaces and the Jacobian criterion; plane curves and elliptic curves; cubic surfaces and the 27 lines.

### Exercises

1. (A) A student wants P8. List the P volumes that P8 needs, directly or through other volumes.
2. (A) A student knows the classical varieties of Reid's book and the commutative algebra of Atiyah and Macdonald, and nothing about sheaves. Which P volumes can this student skim, and with which P volume does this student start the careful reading?
3. (B) Find an order of reading P0 to P8, other than P0, P1, ..., P8, that respects all the needs above. How many such orders are there? (Hint: look for two volumes that do not need each other.)
