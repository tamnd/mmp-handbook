---
title: Where the handbook proves each step
nodes: []
sources: [CLS11]
reads_with: []
requires: []
level: guide
status: drafted
drafted_by: writer@claude-opus-5-5
reviewed_by: []
---
## Where the handbook proves each step

This section follows the example of Section 2.1 through the handbook, and then gives the volume for each step of the program.

### An example: one surface through the volumes

Let $X$ be the blow-up of $\mathbb{P}^2$ at two points, as in Section 2.1.

- P0 Chapter 5 constructs the blow-up of a point in the plane.
- P5 computes the intersection numbers of $H$, $E_1$ and $E_2$ and proves Castelnuovo's theorem. Its Chapter 12 shows that the cone of curves of $X$ is spanned by the classes of the three $(-1)$-curves $E_1$, $E_2$ and $L$, and runs the program on $X$ (Example P5.12.26).
- Volume 2 runs the program for all smooth surfaces, and Volume 3 runs it for toric varieties.

Take the two points to be $[1 : 0 : 0]$ and $[0 : 1 : 0]$. Then $X$ is a *toric* surface, and each step is a computation with a fan. The fan of $\mathbb{P}^2$ in $\mathbb{Z}^2$ has the rays $e_1$, $e_2$ and $-e_1 - e_2$. The blow-up of the point of the cone spanned by $e_1, e_2$ adds the ray $e_1 + e_2$, and the blow-up of the point of the cone spanned by $e_2, -e_1 - e_2$ adds the ray $e_2 + (-e_1 - e_2) = -e_1$. So the fan of $X$ has the five rays
$$e_1, \quad e_1 + e_2, \quad e_2, \quad -e_1, \quad -e_1 - e_2$$
in counterclockwise order, and $\rho(X) = 5 - 2 = 3$. Each ray $v$ gives a curve $D_v$ on $X$. For a smooth complete toric surface, the two rays next to $v$ add up to $-(D_v^2)\, v$ (CLS11, Chapter 10). The two rays next to $e_1 + e_2$ are $e_1$ and $e_2$, with sum $e_1 + e_2$, so $D_{e_1 + e_2}^2 = -1$. The curve $D_{e_1 + e_2}$ is one of the exceptional curves, and Exercise 3 finds the others. The contraction of a $(-1)$-curve $D_v$ removes the ray $v$ from the fan.

### The table

| Step | Volume |
|---|---|
| divisors, cones of curves, nef and big divisors | P7, Volume 1 |
| the program for surfaces | P5, Volume 2 |
| the toric program, where every step is a computation | Volume 3 |
| the singularities of pairs | P8, Volume 4 |
| the vanishing theorems | P7, Volume 5 |
| rational curves and bend-and-break, the source of the rational curves in the cone theorem | P8, Volume 6 |
| the cone and contraction theorems | Volume 7 |
| flips and the program for 3-folds | Volume 8 |
| BCHM: the program with scaling and finite generation | Volume 9 |
| abundance and termination | Volume 10 |
| characteristic $p$ | Volume 11 |
| boundedness of Fano varieties | Volume 12 |
| the open problems | Volume 17 |

Chapters 3 to 8 of P0 start the way. They build the varieties, the maps between them and the first examples. Chapter 5 gives the blow-up and the quadratic transformation of $\mathbb{P}^2$, the first birational maps. Chapter 8 gives the 27 lines on a cubic surface. They are $(-1)$-curves, and the cubic surface is the blow-up of $\mathbb{P}^2$ at six points.

### Exercises

1. (A) Use the table to find the volume that proves the cone theorem for klt pairs, and the volume that proves the existence of flips for 3-folds.
2. (A) A student wants a proof of abundance for 3-folds, and then a proof of the boundedness of Fano varieties. Which volumes does the student read?
3. (B) In the example, find $D_v^2$ for each of the five rays. Show that three of the curves are $(-1)$-curves and two have self-intersection $0$. Which of them is the strict transform $L$ of the line through the two points?
4. (B) Remove the ray $e_2$ from the fan of the example. Show that in the basis $f_1 = e_1$, $f_2 = e_1 + e_2$ of $\mathbb{Z}^2$ the rays that remain are $\pm f_1$ and $\pm f_2$. Conclude that the contraction of $L$ gives $\mathbb{P}^1 \times \mathbb{P}^1$, as in Section 2.1.
5. (C) Remove the rays $e_1 + e_2$ and $-e_1$ instead, and show that you get the fan of $\mathbb{P}^2$ back. Then find all the fans that you can reach from the fan of $X$ by the removal of rays $v$ with $D_v^2 = -1$, one at a time, and show that each sequence ends at $\mathbb{P}^2$ or at $\mathbb{P}^1 \times \mathbb{P}^1$.
