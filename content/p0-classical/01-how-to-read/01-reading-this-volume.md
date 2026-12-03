---
title: Reading this volume
nodes: []
sources: [Rei88, Sha13, Har92]
reads_with: [Rei88:ch0, Rei88:ch1, Sha13:ch1]
requires: []
level: guide
status: drafted
drafted_by: writer@claude-opus-5-5
reviewed_by: []
---
## Reading this volume

This section starts with one example that touches each chapter of P0. Then it says what P0 assumes, how a section is built, and which path to take.

### An example: the circle

Let $k$ be a field with $\operatorname{char} k \neq 2$, and let $C \subset \mathbb{A}^2$ be the circle $x^2 + y^2 = 1$. Take the point $P = (-1, 0)$ on $C$. A line through $P$ with slope $t$ is $y = t(x + 1)$. Put this into the equation of $C$:
$$x^2 + t^2 (x + 1)^2 - 1 = (x + 1)\bigl((1 + t^2) x - (1 - t^2)\bigr).$$
The factor $x + 1$ gives the point $P$. The other factor gives the second point where the line meets $C$:
$$x = \frac{1 - t^2}{1 + t^2}, \qquad y = \frac{2t}{1 + t^2}.$$
For $t = \frac12$ this is $(\frac35, \frac45)$, and for $t = \frac23$ it is $(\frac{5}{13}, \frac{12}{13})$. The inverse map is $t = y/(x + 1)$, the slope of the line from $P$ to $(x, y)$.

Each chapter of P0 says something about this example.

- **Chapter 3.** $C$ is the zero set of one polynomial, an *affine variety*. Its ring of polynomial functions is $k[x, y]/(x^2 + y^2 - 1)$.
- **Chapter 4.** The closure of $C$ in $\mathbb{P}^2$ is the conic $\bar C \colon X^2 + Y^2 = Z^2$. It has two points at infinity, $[1 : i : 0]$ and $[1 : -i : 0]$, where $i \in k$ is a square root of $-1$. These are the images of $t = \pm i$, where $1 + t^2 = 0$.
- **Chapter 5.** The two formulas above are *rational maps*, inverse to each other, so $C$ is *birational* to the line. In homogeneous coordinates the map is $[s : t] \mapsto [s^2 - t^2 : 2st : s^2 + t^2]$. It is defined at every point of $\mathbb{P}^1$, and it is an isomorphism $\mathbb{P}^1 \to \bar C$. The point $t = \infty$, that is $[0 : 1]$, goes to $[-1 : 0 : 1] = P$.
- **Chapter 6.** The partial derivatives $(2x, 2y)$ are not both zero on $C$, so $C$ is a smooth curve of dimension 1.
- **Chapter 7.** A conic is a plane curve of degree 2. The same method, a line through one fixed point, also parametrizes the singular cubics $y^2 = x^3$ and $y^2 = x^2(x + 1)$, from the singular point. A smooth cubic has no such parametrization.
- **Chapter 8.** The question goes up one dimension. A smooth cubic surface is the blow-up of $\mathbb{P}^2$ at six points, so it is also birational to $\mathbb{P}^2$.

The check of the parametrization is one line: $(s^2 - t^2)^2 + (2st)^2 = s^4 + 2s^2t^2 + t^4 = (s^2 + t^2)^2$.

### What P0 assumes

P0 assumes undergraduate algebra and topology: groups, rings and fields, polynomial rings, the quotient of a ring by an ideal, a first idea of a field extension, and the definition of a topological space. It does not assume commutative algebra beyond that. When a proof needs a result of commutative algebra, the text states it, proves it when the proof is short, and else points to P1.

From Chapter 3 on, P0 works over an algebraically closed field $k$. Each chapter says so at its start. The field $\mathbb{C}$ is the main example, and a picture over $\mathbb{R}$ is often a good guide, as for the circle above. Characteristic 0 is necessary only in a few places, and the text says where.

### The three texts

The volume follows three texts: Reid's *Undergraduate algebraic geometry* (Rei88), the first volume of Shafarevich's *Basic algebraic geometry* (Sha13), and Harris's *Algebraic geometry: a first course* (Har92). The front matter of each section names the chapters of these books that read in parallel. A student who reads Reid with P0 has the best match. Reid's Chapter 1 parametrizes conics in the same way as the circle above.

### How a section is built

Chapters 3 to 8 are a textbook course, with four sections in each chapter. Each section has the six parts of Volume 0 Section 4.1: the statement with full proofs, the proof in words, examples, exercises, the Lean part and notes. Chapters 1 and 2 are a guide. They work examples and give short arguments, but they prove no theorem of the map.

Each exercise has a grade, as in Volume 0 Section 1.3:

- (A) is routine: it applies a definition or a theorem of the section to an example;
- (B) needs an idea, and the exercise gives a hint;
- (C) is hard, or of research level.

### Three examples to know well

Three examples of P0 return in the program volumes, so the reader should know them well:

- the quadric cone $xy = z^2$ of Chapter 6, the singularity $A_1$ and the quotient $\frac12(1,1)$, which comes back in Volumes 1 to 4;
- the cuspidal cubic $y^2 = x^3$ of Chapter 7, which P8 Chapter 4 resolves and whose log canonical threshold $\frac56$ Volume 4 computes;
- the cubic surfaces and their 27 lines of Chapter 8, which are the del Pezzo surfaces of degree 3 in Volumes 2, 6, 7, 12 and 14.

### Paths

After P0, a reader goes on to P1 (commutative algebra). A reader who knows Hartshorne Chapters II, III and V reads only Chapters 1 and 2 of P0 and takes the fast path. Volume 0 Chapter 1 gives all the paths.

| Path | Chapters of P0 |
|---|---|
| Full | all |
| Fast | Ch. 1 and 2 |
| Surfaces first | all |
| Toric first | Ch. 1 to 4 |

### Exercises

1. (A) Use the front matter of the sections to find the chapter of Reid's book that reads with P0 Chapter 6, and the chapter that reads with P0 Chapter 8.
2. (A) Find the point of $C$ for $t = 2$ and for $t = -\frac12$. Check that $t = y/(x + 1)$ gives back the value of $t$.
3. (A) Show that $y/(x + 1) = (1 - x)/y$ at each point of $C$ where both are defined. Which point of $C$ has no value from either formula, and which value of $t$ goes to it?
4. (B) A Pythagorean triple is $(a, b, c)$ in positive integers with $a^2 + b^2 = c^2$. Show that each triple comes from a rational value of $t$, and find $t$ for $(3, 4, 5)$ and for $(5, 12, 13)$. (Hint: $(a/c, b/c)$ is a point of $C$.)
5. (B) The line through the origin with slope $t$ meets the cusp $y^2 = x^3$ in one more point. Find it, and find the inverse map. (Hint: put $y = tx$ into the equation.)
6. (C) Let $\operatorname{char} k = 2$. Show that $x^2 + y^2 - 1 = (x + y + 1)^2$, so that $C$ is a line. Then show that the formulas for $x$ and $y$ above give the same point for all $t$ with $1 + t^2 \neq 0$. Which step of the computation fails?
