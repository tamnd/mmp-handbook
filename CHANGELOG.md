# Changelog

Each release has a section. The newest release is first.

## Unreleased

### Changed

- P0, Chapter 3 is revised for students. Each section opens with a worked example: the three common zeros of a parabola and a hyperbola with the ideal of these points, a certificate $1 = \sum g_i f_i$ for equations with no common zero and the trick of Rabinowitsch on $(x, y^2)$, the splitting of $V(xy - z, xz - y)$ into three lines and of its ideal into three prime ideals, and the isomorphism of the circle $x^2 + y^2 = 1$ with the hyperbola $uv = 1$. Each section has graded exercises, and the Lean parts name the mmp-lean declarations `MinimalModel.affineSpace`, `MinimalModel.AffSpace.primeDivisorOf`, `MvPolynomial.le_of_X_sub_C_mem` and `AlgebraicGeometry.surjective_residue_germ_appTop`. The intro now says that affine algebraic sets correspond to finitely generated reduced algebras.
- P0, Chapters 1 and 2 are revised for students. Each section opens with a worked example: the circle $x^2 + y^2 = 1$ through the chapters of P0, the log resolution of the cusp by three blow-ups, the plane blown up at two points with its two ends $\mathbb{P}^2$ and $\mathbb{P}^1 \times \mathbb{P}^1$, a plane with normal bundle $\mathcal{O}(-2)$ in a 3-fold with discrepancy $\frac12$, and the toric fan of the same surface. The grades (A), (B), (C) match Volume 0, every section has graded exercises, and the Lean column of the black boxes gives the predicate `MinimalModel.HasLogResolution` and the field `finiteDim` of `MinimalModel.IntersectionData`. The text now says that minimal models are a theorem for 4-folds (Moraga) and that two fibres of one ruling of $\mathbb{P}^1 \times \mathbb{P}^1$ do not meet, and it proves that $K_Z$ is not $\mathbb{Q}$-Cartier after a small contraction.
- P2, Chapter 3 is revised for students. Each section opens with a worked example: the complex of the equations $x$ and $x y$ in the plane, whose $H^1$ measures the excess intersection, computed directly and by the long exact sequence, the derived functors of the elements supported at the origin of the line, computed with an injective resolution and again with the acyclic resolution by $k[x, x^{-1}]$, and $\operatorname{Ext}^i(k, k[x, y])$ and $\operatorname{Tor}_i(k, k)$ for the residue field of the origin of the plane. Each section has graded exercises, and the Lean parts name the Mathlib declarations `CategoryTheory.ShortComplex.ShortExact.δ`, `localCohomology`, `Submodule.torsionBy` and `CategoryTheory.Abelian.Ext`.
- P2, Chapter 2 is revised for students. Each section opens with a worked example: the map $(x \ \ y): k[x, y]^2 \to k[x, y]$ as a matrix with its kernel and cokernel, its image and coimage, the ideal of the origin, which is not free, a snake lemma with nonzero connecting map for its restriction to the line $x = 0$, and the injective group $\mathbb{Z}[1/p]/\mathbb{Z}$ with the resolution of $\mathbb{Z}/p$ that it gives. Each section has graded exercises, and the Lean parts name the Mathlib declarations `CategoryTheory.Biprod.ofComponents`, `CategoryTheory.Abelian.coimageIsoImage`, `CategoryTheory.ShortComplex.SnakeInput` and `AddCommGrpCat.injective_of_divisible`. Two Lean names that do not exist are corrected: the biproduct is cited as `CategoryTheory.Limits.BinaryBicone` and `HasBinaryBiproduct`, and the Freyd-Mitchell theorem as `CategoryTheory.Abelian.freyd_mitchell`.
- P2, Chapter 1 is revised for students. Each section opens with a worked example: the spectrum of $t \mapsto s^2$ as the squaring map and the reversal of composition, the natural maps $r \mapsto \pm r^n$ of the units of a ring found by the Yoneda lemma, the adjunction of extension and restriction of scalars along $k[t] \subset k[t, t^{-1}]$, and the fibre product of the squaring map with itself as the pushout $k[x, y]/(x^2 - y^2)$. Each section has graded exercises, and the Lean parts name the Mathlib declarations `AlgebraicGeometry.Spec.toTop`, `CategoryTheory.coyonedaEquiv`, `ModuleCat.extendRestrictScalarsAdj` and `CommRingCat.pushoutCoconeIsColimit`. The opposite category is cited by its Mathlib name `Opposite`.
- Volume 3, Chapter 1 is revised for students. Each section opens with a worked example: the dual cone and the eight faces of the cone on $e_1$, $e_2$ and $(1,1,2)$, the Hilbert basis and the relation $uw = v^3$ of the cone of $A_2$, a smooth complete fan with five rays with its separating forms and blow-downs, and the resolution of $A_2$ by two star subdivisions. Each section has graded exercises, and the Lean parts link the declarations of MinimalModel/Toric: the dual monoid and Gordan's lemma, Farkas' lemma, the separation lemma, refinements and the fans of $\mathbb{P}^2$ and $\mathbb{F}_1$. Lean statements that the text called missing are now cited, and the false remark that the fan of $\mathbb{P}^2$ is not in Lean is fixed.
- P1, Chapter 9 is revised for students. Each section opens with a worked example: the local ring of the quadric cone at a point other than the vertex, the Jacobian criterion for the cone over the twisted cubic, and the infinite periodic resolution of a line on the quadric cone at its vertex. Each section has graded exercises, and the Lean parts name the mmp-lean declarations on smoothness and on the regular points of surfaces, such as `MinimalModel.NormalVariety.IsSmooth` and `MinimalModel.RegularSurfacePoints`.
- P1, Chapter 10 is revised for students. Each section opens with a worked example: the depth of the ideal of a line on the quadric cone, the cone over the Veronese surface as a free module over a polynomial ring, and the type of the quotient of affine space by $-1$, which is Gorenstein exactly in even dimension. Each section has graded exercises, and the Lean parts name the Mathlib lemmas of the depth lemma and the mmp-lean declarations `MinimalModel.CanonicalDivisor`, `MinimalModel.IsQCartier` and `MinimalModel.ReducedComplexSpace.IsQGorenstein`. Example P1.10.30 now assumes $n \geq 2$.
- P1, Chapter 1 is revised for students. Each section opens with a worked example: the points, nilradical and idempotents of $k[x]/(x^2(x - 1))$ with a value and a slope prescribed at its double point, two generators $x + y^2$ and $y + x^3$ of the maximal ideal of the plane at the origin that cut out five more points in the polynomial ring, a parabola met by a tangent line and by a secant line as a tensor product, and a free family of two colliding points against a family with an embedded point whose fibres jump. Each section has graded exercises, and the Lean parts name the mmp-lean declarations `ConvergentPowerSeries.isUnit_iff`, `ConvergentPowerSeries.instIsLocalRing`, `squarefree_of_isRadical_span_singleton` and `finsum_eq_finrank`. The Mathlib name of the Cayley-Hamilton theorem is updated, and Exercise 1.4.3 now assumes $\operatorname{char} k \neq 2, 3$.
- P1, Chapter 2 is revised for students. Each section opens with a worked example: the localizations of $k[x, y]/(x^2, xy)$ at the points of its line, the two-point space $\operatorname{Spec} k[x]_{(x)}$ and the projection of the hyperbola $xy = 1$, the primary decomposition of $(x^2y, xy^2)$, and two skew lines that come together in a flat family with an embedded point in the limit. Each section has graded exercises, and the Lean parts name the mmp-lean declarations `AlgebraicGeometry.functionFieldEquivResidueField`, `isDiscreteValuationRing_localization_of_height_eq_one`, `AlgebraicGeometry.Scheme.isClosed_singleton_iff_height_eq_zero`, `AlgebraicGeometry.exists_isClosed_singleton_mem`, `ringKrullDim_quotient_radical`, `ringKrullDim_quotient_eq_iSup_minimalPrimes`, `Ideal.mem_minimalPrimes_span_singleton_iff` and `Ideal.finite_setOf_height_eq_one_of_mem`.
- P1, Chapter 3 is revised for students. Each section opens with a worked example: the common points of the curves $y = x^n$, whose ideals stop growing after two steps, the ideals of leading coefficients of a family of points over the $t$-line, the intersection of two cylinders as two ellipses, two composition series for the intersection of a cusp and a parabola, and the intersection of a node and a circle as a fat point and two reduced points. Each section has graded exercises, and the Lean parts name the mmp-lean declarations `ConvergentPowerSeries.isNoetherianRing`, `analyticRestrictionSheafCommRing.isNoetherianRing_stalk`, `ConvergentPowerSeries.fg_of_isRegularOfOrder`, `ConvergentPowerSeries.isNoetherianRing_option`, `MinimalModel.Toric.Fan.isLocallyNoetherian_toricVariety`, `ConvergentPowerSeries.finite_minimalPrimes`, `ConvergentPowerSeries.eventually_mem_zeroSet_iff_exists_minimalPrimes`, `IsDiscreteValuationRing.valuation_eq_ordFrac_inv` and `finsum_eq_finrank`. Remark P1.3.13 on power series now gives a correct sketch of the proof.
- P1, Chapter 4 is revised for students. Each section opens with a worked example: the determinant trick for $x + y$ on the cubic curve $y^2 = x^3 - x$, the double cover $z^2 = xy$ of the plane with a split, an inert and a ramified curve, the normalization and the conductor of the Whitney umbrella, and the conifold $xw = yz$ as a double cover of space. Each section has graded exercises, and the Lean parts name the mmp-lean declarations `MinimalModel.isIntegralElem_conifoldMono_three`, `ringKrullDim_le_of_isIntegral`, `AddMonoidAlgebra.isIntegrallyClosed_of_eqLocus`, `MinimalModel.isIntegrallyClosed_conifoldRing`, `MinimalModel.conifoldNoether`, `MinimalModel.isIntegral_conifoldNoether` and `MinimalModel.ringKrullDim_conifoldRing_le`.
- P1, Chapter 5 is revised for students. Each section opens with a worked example: the heights of points and lines on the three coordinate planes $xyz = 0$, the three coordinate axes cut out up to radical by two equations, a plane with a line sticking out that has multiplicity $1$ at a singular point, and the projection of the rank one $2 \times 2$ matrices to the first row. Each section has graded exercises, and the Lean parts name the mmp-lean declarations `Ideal.height_add_ringKrullDim_quotient_le`, `Ideal.ringKrullDim_quotient_eq_coheight`, `Ideal.mem_minimalPrimes_span_singleton_iff`, `Ideal.height_eq_one_of_ringKrullDim_quotient_add_one`, `MvPolynomial.ringKrullDim_quotient_span_singleton_add_one`, `MinimalModel.ringKrullDim_quotient_span_singleton_eq_one`, `ConvergentPowerSeries.ringKrullDim_eq_card`, `MinimalModel.ringKrullDim_cross`, `MinimalModel.ringKrullDim_cusp`, `ringKrullDim_quotient_add_one_of_height_eq_one`, `Ideal.height_add_ringKrullDim_quotient_of_finiteType`, `PrimeSpectrum.height_add_coheight_of_finiteType` and `Algebra.exists_ringKrullDim_eq_natCast`.
- P1, Chapter 8 is revised for students. Each section opens with a worked example: the functions on the quadric cone minus its vertex, computed with monomials and with the valuations along two lines, the class group $\mathbb{Z}$ of the smooth affine quadric surface $xy = z^2 - 1$, and the local equations and the inverse of a line on that surface, which give it Picard group $\mathbb{Z}$. Each section has graded exercises, and the Lean parts name the mmp-lean declarations `isDiscreteValuationRing_localization_of_height_eq_one`, `IsIntegrallyClosed.exists_algebraMap_eq_of_height_eq_one`, `AlgebraicGeometry.Scheme.exists_germToFunctionField_eq_of_ord_nonneg`, `MinimalModel.IsPrincipal`, `MinimalModel.Toric.Fan.exists_isPrincipal_sub_toDivisor`, `MinimalModel.IsQFactorial` and `MinimalModel.Toric.Fan.isQFactorial_of_isSimplicialFan`.

## v0.0.22 - 2026-12-03

### Changed

- Volume 0, Chapter 4 is revised for students: one theorem, Castelnuovo's contraction theorem, runs through the chapter. Section 4.1 reads the six parts on P5 Section 7.1, Section 4.2 gives the Lean status with `refuted` and real nodes for each state, and Section 4.3 gives the current Lean statement with the condition on the fibre, the field of the statement and the fidelity checks F1 to F7. Each section has graded exercises.
- Volume 0, Chapter 3 is revised for students: each section opens with worked examples (one surface over three bases, three discrepancy computations, the notation on the plane blown up at a point, how to read a number and a front matter), the notation table has a column with the Lean names of mmp-lean, the discrepancy box has a table of the four classes and the Lean form of the conditions, and each section has graded exercises.

## v0.0.21 - 2026-12-02

### Changed

- Volume 0, Chapter 1 is revised for students: the first section shows with computed examples what the program does, the reading paths have corrected page counts and point to Birkar's lectures (new record `Bir12a`), and the levels section matches the release rules.
- Volume 0, Chapter 2 is revised for students: the table of needs matches the `volume.yaml` files, the program in one paragraph opens with a worked example on the plane blown up at a point, the status table is dated December 2026 with the Lean statements of the 3-fold results and the ACC for lct, and each section has graded exercises.

## v0.0.20 - 2026-11-30

## v0.0.19 - 2026-11-30

## v0.0.18 - 2026-11-30

### Changed

- Volumes 15 and 17 give the Lean statement `MinimalModel.AlgIntFoliationMMP` (S60) of Theorem 15.5.15, which is in mmp-lean since v0.0.17, with the difference of its vocabulary from the source.

## v0.0.17 - 2026-11-30

## v0.0.16 - 2026-11-29

### Added

- Volume 15, Chapters 4 to 6: rank 1 and rank 2 foliations on 3-folds, algebraically integrable foliations, and characteristic p with a summary (#128).
- Volume 15, Chapters 1 to 3 and the volume scaffold: foliations and the canonical divisor, foliated surfaces, and foliated singularities and adjunction (#127).
- Volume 14, Chapters 4 to 6: finite generation, K-moduli, and examples with the Yau-Tian-Donaldson theorem (#122).
- Volume 14, Chapters 1 to 3 and the volume scaffold: test configurations, the valuative criterion, and the normalized volume (#125).
- Volume 13, Chapters 4 to 6: the KSBA functor, boundedness, properness and projectivity, and wall crossing (#124).
- Volume 13, Chapters 1 to 3 and the volume scaffold: slc pairs, stable curves, and stable reduction (#123).

### Changed

- README.md gives the state of the repository: a draft of all 27 volumes, with no chapter reviewed yet.

### Fixed

- Theorem 11.6.18 gave Ekedahl's formula with the wrong sign. It now reads $K_X = \pi^* K_{X/\mathcal{F}} - (p - 1) K_{\mathcal{F}}$. The Frobenius case of Proposition 15.6.5 checks the sign (#128).
- The book key Fuj18 had a merge conflict from #125. Fuj18 is again Fujino, Semipositivity theorems for moduli problems (Volume 13), and the new key Fuj18b is Fujita, Optimal bounds for the volumes of Kähler-Einstein Fano manifolds (Volume 14).

## v0.0.15 - 2026-11-29

### Added

- Volume 12, Chapters 4 to 6: BAB, the Jordan property of Cremona groups, and coregularity (#119).
- Volume 12, Chapters 1 to 3 and the volume scaffold: the canonical bundle formula, ACC and volumes, and complements (#120).
- Volume 11, Chapters 4 to 6: 3-folds in small characteristic, the mixed characteristic MMP, and counterexamples.
- Volume 11, Chapters 1 to 3 and the volume scaffold: the Frobenius toolkit, excellent surfaces, and 3-folds for p > 5.
- Volume 10, Chapters 4 to 6: the Liu-Xu and Han-Liu reductions, the Sarkisov program, the Sarkisov program via BCHM (#115).
- Volume 10, Chapters 1 to 3: abundance for 3-folds, termination in dimension 4 and Shokurov's reduction, Birkar's termination with scaling (#116).

## v0.0.14 - 2026-11-29

### Added

- Volume 9, Chapters 4 to 6: finiteness of models and nonvanishing, BCHM and finite generation, Mori dream spaces (#113).
- Volume 9, Chapters 1 to 3: the map of the BCHM induction, pl flips and the Hacon-McKernan extension theorem, special termination and the MMP with scaling (#112).
- Volume 8, Chapters 4 to 6: termination by difficulty, the 3-fold MMP, the semistable MMP (#110).
- Volume 8, Chapters 1 to 3: flips and flops, Mori's flip theorem, Shokurov's 3-fold log flips (#111).

## v0.0.13 - 2026-11-28

### Added

- Volume 7 Chapters 4 to 6: the cone theorem for klt pairs with Kawamata's length bound and the cones of log del Pezzo surfaces, the contraction theorem with divisorial, small and fibre type contractions and two Fano 3-folds of Picard number 2, and the lc versions (Ambro, Fujino) sketched with the comparison of the methods of Volumes 6 and 7.
- Volume 7, Cone and contraction theorems, a new volume with its plan of 6 chapters, and Chapters 1 to 3: Shokurov's nonvanishing theorem, the base point free theorem and the rationality theorem, with complete proofs from Kawamata-Viehweg vanishing.

## v0.0.12 - 2026-11-28

### Added

- Volume 0: the guide says that all nine P volumes are drafted.
- P7 and Volume 5 cite P6 for Kodaira vanishing (P6.6.13, P6.7.17, P6.7.27) in place of the black box.
- Volume 6, Rational curves and bend-and-break, a new volume of 4 chapters: Hom schemes and rational curves on P^n and the cubic surface, the cone theorem for smooth varieties by Mori's method with the length bound, the Ionescu-Wiśniewski inequality with Mori's 3-fold classification and Fano manifolds of Picard number 2, and rational connectedness of Fano manifolds, the MRC fibration and Mori fibre spaces.
- P6 Chapters 5 to 8: line bundles and Kähler classes with the Lefschetz (1,1) theorem, Kodaira-Akizuki-Nakano vanishing and the Kodaira embedding theorem with full proofs, Chow, GAGA and the Lefschetz principle, and singular metrics, Lelong numbers and analytic multiplier ideals.
- P6, Complex geometry and Hodge theory, a new volume with its plan of 8 chapters, and Chapters 1 to 4: several complex variables with the Dolbeault-Grothendieck lemma, complex manifolds and Dolbeault cohomology, Hermitian bundles and Chern-Weil theory, and Kähler manifolds with the Hodge decomposition, hard Lefschetz and the Hodge-Riemann relations.
- Volume 5 Chapters 4 to 6: local properties of multiplier ideals (restriction, subadditivity, Skoda and Briançon-Skoda, jumping numbers), extension theorems and invariance of plurigenera (outline), and characteristic p (Raynaud, Frobenius splitting, Fedder's criterion, test ideals, a preview of Volume 11).
- Volume 5, Vanishing theorems and multiplier ideals, a new volume with its plan of 6 chapters, and Chapters 1 to 3: Kawamata-Viehweg for pairs and over a base with the covering trick, Kollár injectivity and torsion freeness, and multiplier ideals of pairs with Nadel vanishing and mixed monomial multiplier ideals.

## v0.0.11 - 2026-11-28

### Added

- P8: the chapter titles and the intro match the drafted chapters.
- P8 Part A, Chapters 1 to 3: Hom and Hilbert schemes, bend-and-break with Mori's theorem, and uniruled and rationally connected varieties (KMM, Graber-Harris-Starr).
- P8 Part B, Chapters 4 and 5: resolution of curves and surfaces (Jung's method, minimal log resolutions, lct of plane curves) and Hironaka's theorems with their consequences.
- P7 Chapters 8 to 11: vanishing theorems (Kodaira, Kawamata-Viehweg, Grauert-Riemenschneider, Kollár), multiplier ideals and Nadel vanishing, and characteristic p.
- P7 Chapters 5 to 7: big and pseudo-effective divisors, section rings and Iitaka dimension, and volume and base loci, with Zariski decompositions on Bl_p P^2, F_n and the blow-up of P^2 at three points.
- Volume 4: Section 2.3 points minimal log discrepancies at Chapter 6, and Section 2.4 requires P8.9.
- P8 Part D drafted: quotient singularities (Chapter 9), Du Val singularities (Chapter 10), rational singularities (Chapter 11), cones over varieties (Chapter 12) and first discrepancies (Chapter 13), with the P8 plan of Chapters 9 to 13 matched to the spec.
- Volume 4 Chapter 6: thresholds and minimal log discrepancies. The log canonical threshold with Howald's theorem and the thresholds of y^2=x^3 and x^a+y^b, the minimal log discrepancy of smooth points, cyclic quotients and A_n, and the ACC and LSC conjectures with the known cases and Shokurov's reduction of termination.
- Volume 4 Chapter 5: adjunction and inversion of adjunction. The different and the adjunction formula, the different of cyclic quotient surface germs, adjunction for plt and lc pairs, and inversion of adjunction proved for surfaces and stated in general (Kawakita), with the different on the quadric cone and on 1/n(1,1) (labels 4.5.1 to 4.5.35).
- P7, Intersection numbers, positivity and vanishing, a new volume with its plan of 11 chapters, and Chapters 1 to 4 drafted: intersection numbers, numerical equivalence and N^1, N_1, the criteria of Nakai-Moishezon, Kleiman and Seshadri, and the nef and ample cones and NE-bar, with the cones of P^1 x P^1, F_n, blow-ups of P^2 and Mumford's example.
- P8, Tools of birational geometry, a new volume with its plan of 13 chapters, and Part C drafted: cones, fans and toric varieties (Chapter 6), toric divisors (Chapter 7), and toric resolution and the toric cone (Chapter 8), with the fans of P^n, P^1 x P^1, F_n, the quadric cone and 1/n(1,1), the resolution of 1/5(1,2), and the cone of F_n.
- Volume 4 Chapter 4: terminal 3-fold singularities. The terminal lemma for cyclic quotients, the index one cover and cDV points with Reid's theorem, the index formula for hyperquotients and Mori's list, with the worked examples 1/2(1,1,1), 1/3(1,1,1) and xy+z^2+t^3 (labels 4.4.1 to 4.4.31).

## v0.0.10 - 2026-11-28

### Added

- Volume 16, The 2026 frontier, first dated report: generalized pairs with the canonical bundle formula and a generalized pair from an elliptic fibration (16.1), the Kähler MMP for 3-folds and the claims of 2026 (16.2), termination in dimension 4 with a toric 4-fold flip sequence checked by hand (16.3), and the 2026 preprints, the audit of route R2 and the claim checks of route R1 (16.4).
- Volume 2 Chapter 3: the minimal resolution of a normal surface. Definition 2.3.7 and Theorem 2.3.8 (existence, factorization of every resolution through it, uniqueness, and minimality as K f-nef), with the later labels of the chapter shifted by two and Volume 2 citing them instead of Volume 4.
- Volumes 1 and 2: exact cross-references. 34 references to sibling chapters and to P5 now cite the exact label, the requires lists of 28 sections and of both volumes match what they cite, and six notes are worded to match what the cited result proves.

## v0.0.9 - 2026-11-28

### Added

- Volume 2 Chapter 4, The log MMP for surfaces: the cone theorem for Q-factorial surface pairs (2.4.1 to 2.4.7), klt surface singularities are rational and Q-factorial, divisorial and fibre type contractions and the absence of flips (2.4.8 to 2.4.15), and the log MMP for klt surface pairs, log minimal models and log Mori fibre spaces (2.4.16 to 2.4.23).
- Volume 2 Chapter 2, Del Pezzo surfaces and their cones: the cone of curves of the plane blown up in r points, the root lattices of K-perp, the Weyl groups and the counts of (-1)-curves (2.2.1 to 2.2.12), the extremal contractions and the runs of the program from S_r (2.2.13 to 2.2.17), and the anticanonical models of degree 2 and 1 and the plane blown up in nine points (2.2.18 to 2.2.23).
- Volume 2 Chapter 1, The smooth surface MMP over a base: the relative cone theorem for a smooth surface over a base, Zariski's lemma and the three relative contractions (2.1.1 to 2.1.9), elementary transformations of ruled surfaces and the factorization of birational maps between P^1-bundles (2.1.10 to 2.1.15), and relative minimal models over a curve, with a general type surface carrying a (-1)-curve and the conic bundle on a cubic surface (2.1.16 to 2.1.21).
- Volume 1 Chapter 2, Divisors and curves over a base: Q- and R-divisors, Q- and R-Cartier divisors and linear equivalence over a base (1.2.1 to 1.2.12), intersection numbers over a base, the finite dimensional spaces N^1(X/Z) and N_1(X/Z) and the relative cone of curves (1.2.13 to 1.2.24), and relative ampleness with the relative Kleiman criterion (1.2.25 to 1.2.35).
- Volume 1 Chapter 5, Exceptional loci and the negativity lemma: contractions, Stein factorization, rigidity and exceptional loci (1.5.1 to 1.5.11), purity of the exceptional locus and the relative canonical divisor, with the blow-up of a point of P^n and the Atiyah contraction (1.5.12 to 1.5.18), and the negativity lemma in all dimensions (1.5.19 to 1.5.27).
- Volume 1 Chapter 4, Iitaka dimension and numerical dimension: the Iitaka dimension and the growth of sections (1.4.1 to 1.4.11), the Iitaka fibration, plurigenera and the birational invariance of the Kodaira dimension (1.4.12 to 1.4.21), and Nakayama's numerical dimension with a divisor of Iitaka dimension 0 and numerical dimension 1 (1.4.22 to 1.4.31).
- Volume 2 Chapter 5, Abundance for surfaces: a nef canonical class has nonnegative Kodaira dimension, abundance for kappa 0 and 1 and the canonical bundle formula with elliptic surfaces (2.5.1 to 2.5.12), the canonical model of a surface of general type, rational double points and finite generation of the canonical ring (2.5.13 to 2.5.20), and log abundance for surface pairs with the classification in the language of the MMP (2.5.21 to 2.5.28).
- Volume 1 Chapter 3, The cones of divisors: ample and nef cones over a base and their duality with the closed cone of curves, with the nef cones of the plane blown up at a point, of P^1 x P^1 and of the Hirzebruch surfaces (1.3.1 to 1.3.9), big and pseudoeffective cones, Kodaira's lemma and the volume (1.3.10 to 1.3.23), and the round cone of E x E (1.3.24 to 1.3.28).
- Volume 2 Chapter 3, Normal surfaces: Mumford's intersection pairing on a normal surface and the Hodge index theorem (2.3.1 to 2.3.9), numerically Cartier divisors, the discriminant group and Q-factoriality of rational singularities after Lipman (2.3.10 to 2.3.18), and the canonical class of a normal surface on its minimal resolution, with the cones over rational normal curves and the elliptic cone (2.3.19 to 2.3.26).
- P5 Chapter 9, Ruled, rational and del Pezzo surfaces: ruled surfaces as projective bundles over a curve, the invariant e, Hirzebruch surfaces and elementary transformations (P5.9.1 to P5.9.14), the Noether-Enriques theorem and the minimal rational surfaces (P5.9.15 to P5.9.23), and del Pezzo surfaces, their (-1)-curves, classification and anticanonical models (P5.9.24 to P5.9.33).
- P5 Chapter 10, Cubic surfaces and the plane blown up in nine points: the cubic surface as the plane blown up in six points and its 27 lines (P5.10.1 to P5.10.9), the E6 root system, the Weyl group of order 51840 and the 36 double sixes (P5.10.10 to P5.10.16), and eight and nine points, the rational elliptic surface with its infinitely many (-1)-curves, the E8 lattice of sections and the Hesse pencil (P5.10.17 to P5.10.27).

## v0.0.8 - 2026-11-27

### Added

- P5 Chapter 12, The minimal model program for surfaces: the cone of curves, nef and positive cones, Nakai-Moishezon and Kleiman's criteria (P5.12.1 to P5.12.10), the cone theorem for surfaces and the classification of K-negative extremal contractions (P5.12.11 to P5.12.19), and runs of the program ending at a nef model or a Mori fibre space according to the Kodaira dimension, with the runs of a cubic surface (P5.12.20 to P5.12.27).
- P5 Chapter 7, Castelnuovo's criterion and factorization: the formal neighbourhood of a (-1)-curve and Castelnuovo's contractibility criterion with the universal property of the contraction (P5.7.1 to P5.7.8), and elimination of indeterminacy, the factorization of birational morphisms into blow-ups, Zariski's factorization of birational maps and the standard Cremona transformation (P5.7.9 to P5.7.18).
- P5 Chapter 8, Negativity, contractions and Zariski decomposition: the negativity lemma, Mumford's negative definiteness theorem and rational pullback (P5.8.1 to P5.8.9), the fundamental cycle, Laufer's algorithm, rational singularities and (-2)-configurations with the contraction criteria of Grauert and Artin (P5.8.10 to P5.8.21), and existence and uniqueness of the Zariski decomposition of a pseudoeffective class (P5.8.22 to P5.8.29).
- P5 Chapter 11, Kodaira dimension and the classification of surfaces: plurigenera, Iitaka and Kodaira dimension and their birational invariance (P5.11.1 to P5.11.12), existence of minimal models, nefness of K and uniqueness of the minimal model when kappa is nonnegative (P5.11.13 to P5.11.22), and the Enriques-Kodaira classification with Castelnuovo's rationality criterion and an Enriques surface (P5.11.23 to P5.11.30).
- P5 Chapter 6, Blow-ups of surfaces: the blow-up of a point of a smooth surface, its Picard group, intersection form, canonical divisor and cohomology, strict transforms, multiplicities and linear systems with an assigned point (P5.6.1 to P5.6.11), and the resolution of curve singularities, the delta-invariant from infinitely near points, embedded resolution to simple normal crossings and Noether's formula (P5.6.12 to P5.6.22).
- P5 Chapter 5, Intersection theory on surfaces: Bertini's theorem for surfaces, the intersection pairing through Euler characteristics, local intersection multiplicities and numerical equivalence (P5.5.1 to P5.5.11), Riemann-Roch for surfaces, the adjunction and genus formulas and (-1)- and (-2)-curves (P5.5.12 to P5.5.19), and the Hodge index theorem with Weil's bound for curves over finite fields (P5.5.20 to P5.5.29).

## v0.0.7 - 2026-11-27

### Added

- P5 Chapter 4, Elliptic curves and bundles on the projective line: Weierstrass form, the group law as a morphism through families of degree one divisors and Grauert's theorem, the j-invariant and the surface E x E (P5.4.1 to P5.4.9), and Grothendieck's splitting theorem with free and very free rational curves (P5.4.10 to P5.4.16). Book entry Kol96.
- P5 Chapter 3, Singular curves: normalization, the delta-invariant, the genus formula and the multiplicity bound for plane curves (P5.3.1 to P5.3.9), and the dualizing sheaf through the normalization, Riemann-Roch on an integral curve and Serre's conductor formula for Gorenstein points (P5.3.10 to P5.3.18). Book entries Ser88 and Liu02.
- P5 Chapter 2, Maps of curves: ramification and the Hurwitz formula with tame and wild ramification (P5.2.1 to P5.2.7), and the Frobenius morphism, the factorization of morphisms into a power of Frobenius and a separable map, and Lüroth's theorem (P5.2.8 to P5.2.16).
- P5, Curves and surfaces: the volume plan of twelve chapters and its introduction, and Chapter 1, Curves and Riemann-Roch: the dictionary between smooth projective curves and function fields, the extension of morphisms and the degree of a finite morphism (P5.1.1 to P5.1.9), the Riemann-Roch theorem with $\deg K = 2g - 2$ and the curves of genus $0$ and $1$ (P5.1.10 to P5.1.18), and base points, very ampleness, Clifford's theorem and the canonical embedding (P5.1.19 to P5.1.28).

## v0.0.6 - 2026-11-27

### Added

- P4 Chapter 9, Grothendieck duality: dualizing complexes over local rings and projective schemes (P4.9.1 to P4.9.10), Serre duality for complexes and duality for morphisms of projective schemes with $f^!$ (P4.9.11 to P4.9.17), and rational singularities with Kempf's criterion, Gorenstein rational equals canonical, and the cone criterion (P4.9.18 to P4.9.27).
- P4 Chapter 8, Ext sheaves and local duality: local cohomology with its Čech and Ext descriptions and the cone comparison, Grothendieck's depth and dimension theorem with the Cohen-Macaulay criterion for cones, injective hulls, Matlis duality, local duality over a quotient of a regular local ring, and the canonical module.

## v0.0.5 - 2026-11-27

### Added

- P4 Chapter 7, Serre duality: Ext groups and Ext sheaves with the comparison after a high twist (Proposition P4.7.4), Serre duality on projective space by universal $\delta$-functors (Theorem P4.7.8), the dualizing sheaf of a projective scheme as $\mathcal{E}xt^r_P(\mathcal{O}_X, \omega_P)$, the Cohen-Macaulay criterion for duality in all degrees (Theorem P4.7.18), the local complete intersection formula, and the identification of the dualizing sheaf with the canonical sheaf for smooth and for normal projective varieties.
- P4 Chapter 6, formal functions, Zariski's main theorem and Stein factorization: the theorem on formal functions with a Rees algebra proof (Theorem P4.6.1), vanishing above the fibre dimension, Zariski's connectedness and main theorems, finiteness near finite fibres, Stein factorization and contractions (Definition P4.6.14), with the blow-up of a plane point, the cone over a plane cubic and the small contraction of the quadric cone as running examples.
- P4 Ch. 5, base change: flat base change for higher direct images (Theorem P4.5.1), the Grothendieck complex with a construction by finite free approximation and minimal complexes over local rings (Theorem P4.5.8, Lemmas P4.5.6, P4.5.7, P4.5.9), semicontinuity and the local constancy of the Euler characteristic (Theorem P4.5.13), cohomology and base change (Theorem P4.5.14), Grauert's theorem (Theorem P4.5.16), and the examples of three points becoming collinear, the degree zero line bundles on an elliptic curve and a degenerating conic.
- P4 Chapter 4, higher direct images: quasi-coherence and the affine description of $R^q f_* \mathcal{F}$ for quasi-compact separated morphisms with the vanishing along affine morphisms (Theorem P4.4.1, Corollary P4.4.3), coherence and relative Serre vanishing for projective morphisms and the projection formula (Theorems P4.4.8 and P4.4.9, Proposition P4.4.10), and the higher direct images on projective bundles and along the blow-up of a point of the plane (Theorem P4.4.14, Proposition P4.4.16).
- P4 Chapter 3, the Euler characteristic: the Hilbert polynomial of a coherent sheaf on projective space with its degree equal to the dimension of the support (Theorem P4.3.4), degree, arithmetic genus and Bezout's theorem for plane curves (Proposition P4.3.10, Corollary P4.3.11), and Riemann-Roch on a normal projective curve in the form $\chi(\mathcal{O}_C(D)) = \deg D + 1 - p_a(C)$ with its first consequences (Theorem P4.3.16, Corollary P4.3.17).
- Volume P4, Chapter 2, Cohomology of projective space: Serre's computation of the cohomology of $\mathcal{O}(n)$ on $\mathbb{P}^r_A$ by the grading of the Čech complex by monomials, with the perfect pairing into $H^r(\mathcal{O}(-r-1)) \cong A$, the dimension formulas and the cohomology of hypersurfaces with the genus of a plane curve, Serre's finiteness and vanishing theorems on projective schemes over a Noetherian ring, the cohomological criterion for ampleness with closed subschemes and finite morphisms, and Castelnuovo-Mumford regularity with Mumford's theorem, a hyperplane in general position, collinear points and plane curves.
- Volume P4, Cohomology and duality, its volume plan and Chapter 1, Cohomology of quasi-coherent sheaves: the Čech complex of a module and its exactness for elements that generate the unit ideal, the vanishing of Čech cohomology for enough covers as a criterion for the vanishing of sheaf cohomology, Serre's vanishing theorem on affine schemes, Čech cohomology of affine covers on separated schemes, the bound by the number of affine pieces, the closure of quasi-coherent sheaves under extensions, Serre's criterion for affineness, flat base change over an affine base, direct sums and affine morphisms, the Mayer-Vietoris sequence for two affine pieces, the cohomology of $\mathcal{O}(n)$ on $\mathbb{P}^1_A$, the residue class in $H^1(\mathbb{P}^1, \Omega)$, and a sheaf of modules on the affine line with nonzero $H^1$. The book key GW23 for Görtz-Wedhorn II.
- Volume 3, Chapter 8, variation of GIT for $\mathbb{C}^*$: the semi-invariants of a $\mathbb{G}_m$ action on affine space with the three quotients $X_+$, $X_0$, $X_-$, their charts and the theorem that the quotient map has the orbits as fibres, the identification of the quotients with the affine toric variety of a circuit and its two triangulations with the class group $\mathbb{Z}$ given by the weights, and crossing the wall: flips and flops by the sign of the weight sum, divisorial contractions with the discrepancy $s(q)/|q_k|$, and weighted projective space as a Mori fibre space, with the blow-up of the plane, the cones $\frac1n(1,1)$, the Atiyah flop, the Francia flip and the Hirzebruch surfaces as a quotient by a torus of rank two.
- Volume P3, Chapter 13, Flat families and the Hilbert polynomial: flat morphisms with flatness over a Dedekind scheme, the flat closure over a discrete valuation ring and the dimension of fibres, the Hilbert polynomial with its constancy in flat families and the test over a discrete valuation ring, representable functors with the representability criterion, the Grassmannian with its charts and the Plucker embedding, and the Hilbert functor with the space of hypersurfaces, McCoy's lemma and the black box of Hilbert schemes.
- Volume P3, Chapter 12, Differentials and the canonical sheaf: the sheaf of relative differentials with its base change and the two exact sequences, smoothness through the rank of the differentials with generic smoothness and the smooth locus of a normal variety, smooth subvarieties and the conormal sheaf, the Euler sequence and the canonical sheaf of projective space, the canonical sheaf and canonical divisor of a normal variety, adjunction with hypersurfaces in projective space, and the canonical divisor of the blow-up of a point of a surface with the crepant resolution of the quadric cone, with 26 graded exercises.
- The outlines of P7 and P8 in `outlines/`: the sections and the page estimate of each chapter, and the overlap with the program volumes. `outlines/q20.md` measures Volumes 1, 5 and 6 again from them (question Q-20 of spec 16). The new estimates are 220, 210 and 200 pages, down from 320, 340 and 300. The table of Volume 0, Chapter 2 has them.
- Volume 3, Chapter 7, the secondary fan and Gale duality: the Gale dual of a vector configuration with the exchange of independence and spanning, the nef, ample and effective cones read from the Gale dual, GKZ cones of simplicial fans on given rays with their unused vectors, the proof that the chambers have disjoint interiors and cover the effective cone, and the toric MMP as a walk through chambers across the facets of extremal rays, with the Hirzebruch surfaces, the rank one circuits of the Atiyah flop, the Francia flip and $\frac12(1,1)$, $\frac13(1,1)$, and the $(1, 1, 2)$ and $(1, 2, 3)$ weighted blow-ups of $\mathbb{P}^3$.
- Volume P3, Chapter 11, Blow-ups: the blow-up as Proj of the Rees algebra with its charts, the universal property and strict transforms, the blow-up of a point of the plane with its class group and the pullback of plane curves, and the Hirzebruch surfaces with the identifications of the blown-up plane with F_1 and the resolved quadric cone with an open subset of F_2, with 28 graded exercises.
- Volume 3, Chapter 6, termination and the end of the toric MMP: the toric negativity lemma from the support functions of the two triangulations, termination of toric flips, the toric $D$-MMP ending with a minimal model or a Mori fibre space, the toric mld at a fixed point with $\frac12(1,1)$, $\frac13(1,1)$ and the cone over a square, and the toric MMP run by hand on the $(1, 1, 2)$ and $(1, 2, 3)$ weighted blow-ups of $\mathbb{P}^3$.
- Volume P3, Chapter 10, Linear systems: global sections and base points, morphisms to projective space and the closed immersion criterion, the Veronese and Segre maps, ample and very ample divisors, and rational maps defined outside codimension two, with 28 graded exercises.
- Volume P3, Chapter 9, Cartier divisors, line bundles and Q-Cartier divisors: Cartier divisors and the isomorphism CaCl = Pic, the comparison with Weil divisors on normal and locally factorial schemes, Pic of projective space and of the cones xy = z^n, the Q-Cartier condition, the index and the local class groups, Q-factoriality, and the pullback of Cartier and Q-Cartier divisors with the ramification formula on curves.
- Volume 3, Chapter 5, toric contractions and flips: extremal rays with their sign sets and the contraction by the domain fan of a supporting divisor, circuits with their two triangulations, faces and multiplicities, the type of a contraction from the signs of the relation with $\frac12(1,1)$ and $\frac13(1,1)$ as circuit cones, and the toric flip by exchange of triangulations, proved projective and unique, with the Atiyah flop, the Francia flip and the flip in the $(1, 2, 3)$ weighted blow-up of $\mathbb{P}^3$.

## v0.0.4 - 2026-11-26

### Added

- Volume P3, Chapter 8, Weil divisors: prime divisors and the order of vanishing with the finiteness lemma, Weil divisors and the class group with the divisor sequence, the factoriality criterion, excision and the invariance under products with the affine line, the class groups of projective space, of complements of hypersurfaces, of the cones xy = z^n and of the quadric surfaces, and the sheaves O_X(D) with complete linear systems.
- Volume P3, Chapter 7, Dimension, smoothness and normalization: dimension and codimension with the transcendence degree theorem and fibre dimensions, the Zariski tangent space and regular schemes, smoothness over a field by the Jacobian criterion with the open smooth locus, and normal schemes with Serre's criterion, the Hartogs property, finite morphisms and the normalization.
- Volume P3, Chapter 6, Proj, O(n) and P(E): graded rings and Proj, the sheaves O(n) and graded modules, morphisms to projective space, ample and very ample sheaves with Serre's theorem, and relative Proj with the projective bundle P(E) and the Hirzebruch surfaces.
- Volume 3, Chapter 4, the toric cone theorem: invariant curves and the wall relation with the intersection formula on a simplicial wall, support functions and the combinatorial cone theorem with the generic segment proof, linked to node MM6EHAYFKV, and the cone of curves with the nef criterion, $N_1$ as the space of relations and the weighted blow-up of $\mathbb{P}^3$ with weights $(1, 1, 2)$.
- Volume P3, Chapter 5, Quasi-coherent and coherent sheaves: the sheaf of a module and its adjunction, the equivalence with modules on an affine scheme, the abelian categories of quasi-coherent and coherent sheaves, ideal sheaves, Nakayama's lemma for sheaves, pullback and pushforward, the relative spectrum and total spaces, with 28 exercises.
- Volume P3, Chapter 4, separated and proper morphisms: the diagonal and the criterion with affine open sets, the doubled origin and the separatedness of projective space, stability of separated morphisms, closed equalizers and graphs, the reduced-to-separated theorem, universally closed and proper morphisms with finite morphisms proper, constant global functions on proper reduced connected schemes, the properness of projective space by elimination theory, and the valuative criteria.
- Volume P3, Chapter 3, morphisms of schemes: morphisms over a base and the affineness criterion, closed immersions with the closed subschemes of an affine scheme and the reduced induced structure, fibre products by gluing with the affine case, fibres of a morphism with the families xy = t and t = x^2, and quasi-compact, affine, finite and finite type morphisms with their stability under composition and base change.
- Volume P3, Chapter 2, schemes: schemes and open subschemes, gluing of schemes and of morphisms, the affine line with a doubled origin, projective space over a ring by gluing with its global functions and its points over local rings, reduced, integral and Noetherian schemes with the affine communication lemma, generic points and function fields, varieties, and the functor of points with the theorem that points with values in rings determine a scheme.
- Volume P3, schemes, divisors and line bundles: the volume file with the plan of 13 chapters, the volume intro, and Chapter 1, affine schemes: the structure sheaf, stalks and basic open sets, morphisms into affine schemes and the anti-equivalence with rings, closed subschemes and the first examples, with the books GW20, EGA1 and Mum99.
- Volume P2, Chapter 8, derived categories: the homotopy category, cones and triangles, the derived category with roofs, injective replacement and Ext, total derived functors with $R\Gamma$, $Rf_*$, $Lf^*$, $\otimes^L$ and $R\mathcal{H}om$, the projection formula, Grothendieck duality, dualizing complexes and the canonical sheaf, and Kempf's criterion, with the books Huy06, Spa88, Lip09, Ver96, Kov00, Con00 and GR70.

## v0.0.3 - 2026-11-26

### Added

- Volume P2, Chapter 7, sheaf cohomology: enough injectives for modules, cohomology and higher direct images as derived functors, flasque sheaves and the Godement resolution, Čech cohomology with Leray's theorem and $\check{H}^1 \subseteq H^1$, the cohomology of $\mathcal{O}(n)$ on $\mathbb{P}^1$, torsors and $\operatorname{Pic}(X) \cong H^1(X, \mathcal{O}_X^\times)$, and lifting sections.
- Volume P2, Chapter 6, sheaves of modules: ringed spaces and the abelian category of modules, tensor product and sheaf Hom, pushforward and pullback with the adjunction, quasi-coherent and locally free sheaves, the Picard group and the projection formula, with the books God58, Ser55 and Stacks.
- Volume P2, Chapter 5, sheaves on spaces: presheaves, sheaves and stalks, sheafification, the abelian category of sheaves with exactness on stalks and enough injectives, direct and inverse images, extension by zero, sheaves on a base and gluing.
- Volume 4, Chapters 1 to 3: discrepancies, the classes of pairs, surface singularities, with the books Rei87, Kol13, Kol97, Rei80, Mum61, Art66, DuV34, Bri68, Sza94 and Che55.
- Volume P2, Chapter 4, spectral sequences: filtered complexes, edge maps and the five-term sequence, double complexes, Cartan-Eilenberg resolutions and hypercohomology, the Grothendieck and Leray spectral sequences.
- Volume P2, Chapter 3, derived functors: complexes and the long exact sequence, resolutions and derived functors, delta functors and acyclic resolutions, Ext and Tor.
- Volume P2, categories, homological algebra and sheaves: the volume file, the books Wei94, Mac98, Gro57 and Fre64, and Chapters 1 and 2 (categories, functors and the Yoneda lemma; abelian categories).

## v0.0.2 - 2026-11-26

### Fixed

- Volume 1, Section 1.5: the ACC conjecture for minimal log discrepancies is open from dimension 3, not from dimension 4. The lower semicontinuity is open from dimension 4.

### Added

- Volume P1, commutative algebra for geometry: the volume file, the books Mat86 and Eis95, and Chapters 1 and 2 (rings, modules and flatness; localization, the prime spectrum and primary decomposition).
- Volume 17, open problems: the first dated report, of 2026-11-26, in seven chapters (termination; abundance and non-vanishing; ACC and LSC for mlds; boundedness; characteristic $p$; foliations and Kähler; how the project tracks the problems).
- Volume 3, Chapters 1 to 3: cones and fans, toric varieties from fans, toric divisors and the canonical divisor.
- Volume P1, Chapters 3 and 4: Noetherian and Artinian rings (chain conditions, the Hilbert basis theorem, Noetherian spaces, length and Artinian rings), and integral extensions (integral closure, going up and going down, normal domains, Noether normalization and the Jacobson property).
- Volume P1, Chapter 5: dimension theory (Krull dimension and height, Krull's principal ideal and height theorems, Hilbert-Samuel functions and the dimension theorem, the dimension of affine domains and of fibres).
- Volume P1, Chapter 6: completion (inverse limits, adic completion and the Krull intersection theorem, completion of Noetherian rings and its flatness, Hensel's lemma and the Cohen structure theorem).
- Volume P1, Chapter 7: DVRs, Dedekind domains and valuations (valuation rings and the existence theorem, the characterization of discrete valuation rings and the order of vanishing as a length, unique factorization of ideals and the class group).
- Volume P1, Chapter 8: normal rings and class groups (Krull's theorem and the algebraic Hartogs theorem, Weil divisors, Nagata's localization sequence and the class group of a polynomial ring, the class groups of the cones xy = z^n and xw = yz, Cartier divisors, the Picard group and Q-factoriality).
- Volume P1, Chapter 9: regular local rings (the associated graded ring of a regular local ring, regular local rings are domains, quotients by parameters, completion, the Jacobian criterion and the singular locus, minimal resolutions and the Koszul complex, Serre's characterization and localization, the theorem of Auslander and Buchsbaum, smooth varieties are locally factorial).
- Volume P1, Chapter 10: depth, Cohen-Macaulay and Gorenstein rings (regular sequences, Rees's theorem and depth, depth and completion, the Auslander-Buchsbaum formula, Cohen-Macaulay local rings and complete intersections, Cohen-Macaulay as freeness over a regular subring, the type, Artinian Gorenstein rings, Veronese rings and the cone over the twisted cubic).
- Volume P1, Chapter 11: Serre's criterion and reflexive modules (Serre's conditions R_k and S_k, depth two and the extension of homomorphisms, the algebraic Hartogs property, Serre's criteria for reducedness and normality, normal surfaces are Cohen-Macaulay, normality of hypersurfaces, reflexive modules over normal domains, divisorial ideals and the class group, reflexive powers).
- Volume P1, Chapter 12: Kähler differentials (derivations and the universal property, the first fundamental and conormal sequences, presentations by the Jacobian matrix, differentials of field extensions and separability, regularity as freeness of the differentials over a perfect field, the canonical module and canonical divisor of a normal affine domain, residue forms).
- Volume P1, Chapter 13: graded rings (homogeneous ideals and primes, associated primes of graded modules, graded Nakayama, Hilbert series and dimension, graded Noether normalization, graded regular rings are polynomial rings, Proj and its affine charts, Veronese subrings, the projective Nullstellensatz, weighted projective spaces, blow-ups and section rings).

## v0.0.1 - 2026-11-26

### Added

- The builder `mhb`: the volume layout `content/<id>-<slug>/` for P0 to P8 and 0 to 17, the front matter keys `level`, `reads_with`, `kind` and `requires`, the six parts of a section, the grades of the exercises, the numbering by volume and chapter, the Lean status and the literature state of each node, the HTML build, and the check that a text does not claim more than the state of its node.
- The folder `books/`: the records of the books that the map does not have yet.
- Volume 0, the guide: how to read, the map of the volumes, the levels, the notation and the discrepancy box, and how a section links to Lean and to the map.
- Volume P0, classical algebraic geometry: the eight chapters of the plan.
- Volume 1, Chapter 1: the program for surfaces and an overview of the program.
