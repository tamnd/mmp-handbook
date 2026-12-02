---
title: Readers and parts
nodes: []
sources: [KM98, Kol87, Har77]
reads_with: [KM98:ch1]
requires: []
level: guide
status: drafted
drafted_by: writer@claude-opus-5-5
reviewed_by: []
---
## Readers and parts

### What the program is for

Two varieties are *birational* when they have isomorphic fields of rational functions. Birational geometry asks for a good variety in each birational class. The minimal model program (MMP) is the part of birational geometry that finds such a variety. This handbook teaches the MMP as a set of textbooks.

Start with curves. Each birational class of curves over an algebraically closed field contains exactly one smooth projective curve, up to isomorphism (Hartshorne I.6.12). So for curves the good model exists and is unique. Its genus $g$ sorts it into one of three classes. The canonical divisor $K$ has degree $2g - 2$, so $\deg K < 0$ for $\mathbb{P}^1$, $\deg K = 0$ for an elliptic curve, and $\deg K > 0$ for a curve of genus at least 2.

For surfaces the answer is not so simple. Let $X$ be a smooth projective surface and $p$ a point of $X$. The blow-up $\pi \colon \mathrm{Bl}_p X \to X$ is a second smooth projective surface in the same birational class. It replaces $p$ by a curve $E \cong \mathbb{P}^1$ with $E^2 = -1$. The canonical divisor is $K_{\mathrm{Bl}_p X} = \pi^* K_X + E$, and $\pi^* K_X \cdot E = 0$, so

$$K_{\mathrm{Bl}_p X} \cdot E = 0 + E^2 = -1.$$

So the blow-up creates a curve on which $K$ is negative. The MMP runs this in reverse. It looks for curves $C$ with $K \cdot C < 0$ and removes them. It stops at a variety of one of two kinds.

- A *minimal model*: the canonical divisor is nef, that is $K \cdot C \geq 0$ for every curve $C$.
- A *Mori fibre space*: a morphism $X \to Y$ with $\dim Y < \dim X$, connected fibres, and $-K_X$ ample on the fibres.

Two examples show the two kinds. A smooth quartic surface $X \subset \mathbb{P}^3$ has $K_X = (K_{\mathbb{P}^3} + X)|_X = (-4H + 4H)|_X = 0$ by the adjunction formula. So $K_X$ is nef, and $X$ is a minimal model. The plane $\mathbb{P}^2$ has $K = -3H$, so $-K$ is ample, and the map $\mathbb{P}^2 \to \mathrm{pt}$ is a Mori fibre space. The surface $\mathrm{Bl}_p \mathbb{P}^2$ is neither: $K \cdot E = -1$, and the contraction of $E$ gives back $\mathbb{P}^2$.

In dimension 3 and higher the program needs singular varieties, a boundary divisor and a new operation, the flip. Volume 0 Chapter 2 states the program in one paragraph. P0 Chapter 2 tells the story with more examples.

### The two parts

The handbook has two parts.

- **The prerequisites, Volumes P0 to P8.** They teach the algebraic geometry that the MMP uses. P0 starts at classical varieties over an algebraically closed field. P8 ends at bend-and-break, resolution of singularities, toric varieties and the first discrepancies.
- **The program, Volumes 0 to 17.** Volume 0 is this guide. Volumes 1 to 8 are the classical theory, from divisors and cones to flips and the 3-fold MMP. Volumes 9 to 12 are the theory after BCHM (2006): the existence of minimal models for varieties of log general type, abundance and termination, characteristic $p$, and boundedness. Volumes 13 to 17 are research surveys and the open problems.

### Three kinds of reader

- A student with a first course in algebra and topology starts at P0 and reads the P volumes in order.
- A student who knows Chapters II, III and V of Hartshorne, or the matching parts of Vakil, takes the fast path of Section 1.2 and starts at this volume.
- A working mathematician uses the handbook for a proof in standard notation and for the state of a statement. This reader does not need to read Lean. Chapter 4 of this volume explains the lines that give the state.

The handbook comes as PDF and EPUB volumes. The site <https://mmp.tamnd.com> has the reading paths at `/learn/`.

### The Lean library

The Lean library tamnd/mmp-lean states the main theorems and conjectures of the program in Lean 4, with Mathlib. A statement is a definition of type `Prop`. Most statements are only stated. Some results of the program have a complete Lean proof. Among them are the toric cone theorem (`MinimalModel.Toric.toricConeTheorem`), the toric minimal model program (`MinimalModel.toricMMP`) and the abstract Shokurov lemma on termination (`MinimalModel.shokurovLemma`). Volume 3 teaches the toric results, and Volume 10 the reduction of termination to the minimal log discrepancies. Chapter 4 of this volume tells how to read a Lean statement and its status.

### Black boxes

The handbook proves each theorem in one place only. A program volume cites a prerequisite volume by number, for example "by Theorem P7.8.4". A result that a P volume uses without proof is a *black box*. Each black box has one row in the table of P0 Chapter 1, and the text writes "black box" at each use. Hironaka's resolution of singularities is an example.

### Exercises

1. (A) Use Chapter 2 of this volume to find the volume that proves the existence of klt flips, and the volume that treats the MMP in characteristic $p$.
2. (A) A reader knows the Nullstellensatz and the Jacobian criterion but not sheaf cohomology. Find the first P volume and chapter that this reader must read.
3. (A) A smooth plane curve $C$ of degree $d$ has $K_C = (K_{\mathbb{P}^2} + C)|_C$. Show that $\deg K_C = d(d - 3)$. For which $d$ is $C$ rational, elliptic, or of genus at least 2?
4. (A) A smooth surface $X \subset \mathbb{P}^3$ of degree $d$ has $K_X = (d - 4)H|_X$. For which $d$ is $K_X$ nef? For which $d$ is $-K_X$ ample?
5. (B) Let $X = \mathrm{Bl}_p \mathbb{P}^2$ and let $\ell$ be the strict transform of a line through $p$. Show that $\ell^2 = 0$ and $K_X \cdot \ell = -2$, and that the lines through $p$ give a morphism $X \to \mathbb{P}^1$ whose fibres are the curves $\ell$. Conclude that $X$ is a Mori fibre space over $\mathbb{P}^1$. (Hint: $\pi^* H = \ell + E$ and $K_X = -3\pi^* H + E$.)
