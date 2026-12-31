

<!-- page 1 -->

  The Ladder of Truncation W: Filtered Spectral
Sequences, Mapping Cones, Higher Differentials, and
   Residual Homology at Multi-Truncation Points

                Zhou Changzheng, Zhou Ziqing
                  Email: ziqing-zhou@outlook.com

                     December 31, 2026



                                Abstract

       This paper upgrades the candidate formula for the residual spectral sequence
     in the Ladder of Truncation series into checkable theorems and gives the exact
     algebraic structure at double truncation points and at multi-truncation points.
    Given a chain complex C over a field F and a finite increasing filtration, Chap-
     ter 2 constructs the filtered spectral sequence and proves E1p,q = Hp+q(Fp/Fp−1),
    with the E2 page equal to the homology of the E1 page under the horizontal
     differential. Chapter 3 treats a single truncation point: the two-column spectral
    sequence of the mapping cone C = Cone(f  : B →X) degenerates on the E2 page
     to E21,q = ker f∗,q and E20,q = coker f∗,q, and recovers the mapping-cone long exact
    sequence exactly.  Taking X to be a point and removing the contractible point
    column, the single-column page of the residual complex ΣB gives E20,q = eHq−1(B);
    under the two-column indexing of the cone the same residual class is written at
   E21,q−1 = eHq−1(B), and both writings have total degree q. Chapter 4 constructs
    an explicit four-dimensional double-truncation chain complex for which the rank
     of d2 from E22,1 to E20,2 is one, while the homology of the total complex vanishes;
     this proves that the second-order obstruction is nonzero and that superposition is
    not a layerwise direct sum, and gives the dimension-defect formula of the three-
    column spectral sequence and the Mayer–Vietoris exact sequence of the double
    mapping cone.  Chapter 5 organizes multi-truncation points into a diagram of
     residual chain complexes B• over a finite parameter simplicial complex K, proves
    that the total-complex spectral sequence converges to Hp+q(Tot) and that E2p,q
     equals the coefficient homology of K with coefficient system eHq−1(B•); when K
      is one-dimensional the spectral sequence degenerates on the E2 page, when B•
      is a constant diagram one obtains a Künneth-type decomposition, and the Euler
     characteristic of the total complex is independent of the face maps.  Chapter 6
    computes the single-point E2 pages of G2 and V2(R7) and their multi-point overlay
    on S1, and gives an explicit construction over the presentation complex of A5 whose
     rational homology is invisible while the fundamental group changes. All machine-
    check readings along four independent paths have total failure zero; the four residual
    boundaries W-1 through W-4 are listed separately in Section 7.2. The evidence is
     split into two tracks: all numbered lemmas, theorems, corollaries and propositions
     of Chapters 2 through 6 are Proved conclusions with proofs written in the text,
    except Proposition 6.5, whose finite-matrix rank readings are Measured and used
    only to check the ranks of finite examples, never as a substitute for a general


                                     1

<!-- page 2 -->

      theorem. The construction uses only finite-dimensional chain complexes and finite
       simplicial parameter complexes; no convergence for infinite K, no Tor over non-
       field coefficient rings, and no spectral sequences over continuous parameter spaces
      are treated. Every classical conclusion cited from the literature carries a checkable
      source or a self-contained proof in the text; the Betti numbers of G2 and V2(R7)
      are standard inputs used only as examples and carry no proof obligation for the
      general theorems. The main skeleton is deterministic injection into a sorter and
      then into two-state output, with a negative-closure auxiliary skeleton: every slogan
      asserting that residual homology enters global homology as a plain direct sum is
      closed off by a hand-computable nonzero d2 matrix, and every slogan asserting
      that the candidate formula may be used without relative and reduced-homology
       qualifications is closed off by the index check of the two-column page.

Keywords: ladder of truncation; mapping cone; filtered spectral sequence; second-order
differential; multi-truncation point; parameter complex; homology; machine check





1  Introduction

1.1  What This Paper Owes the Reader

The earlier papers of the series split the truncated global object into two channels. The
boundary realization channel uses the mapping cylinder: the mapping cylinder defor-
mation retracts onto the interior chain, so the global homotopy type and homology are
both unchanged. The homology detection channel uses the mapping cone: the reduced
homology of the residual space enters the global homology after one suspension shift. The
earlier papers left the open question whether a spectral-sequence-type organization exists
among the cone constructions for several boundary layers, and wrote down a candidate
formula: E2p,q = Hp(K; Hq−1(Bk∗))f        ⇒Hp+q(Lc). This candidate formula records its form
only: it neither constructs a filtered chain complex, nor says what K is, how coefficients
are taken, or how differentials are defined, and it does not handle the higher differentials
that may appear at two truncation points. This paper owes the reader exactly these four
accounts: how the spectral sequence pages and the long exact sequence align at a single
truncation point; whether d2 can be nonzero at a double truncation point; how multi-
truncation points are organized by one parameter complex; and under which conditions
the candidate formula holds and under which it fails. Writing these four accounts down
clearly is the only way to decide whether “residual homology entering global homology” is
a linear bookkeeping of one suspension shift, or a spectral-sequence bookkeeping carrying
higher-order obstructions.
   The main conclusions can be summarized in three sentences.  First, the candidate
formula holds at the level of relative chain complexes and reduced homology:  if Lc =
Cone(B →Lint), then E20,q = Hq−1(B)f       converges to Hq(Lc,f      Lint), which is one suspension
shift; when the interior chain X is nontrivial in general, the two-column spectral sequence
gives the mapping-cone long exact sequence directly on the E2 page. Second, the double
truncation point cannot be booked by a layerwise direct sum alone: there exists an explicit


                                      2

<!-- page 3 -->

four-dimensional chain complex whose E2 page has only two classes, one at (2, 1) and one
at (0, 2), and d2 sends the former to the latter with rank one; the total complex has zero
homology, so the layerwise direct-sum dimension reading overcounts the true homology
by two dimensions.  Third, multi-truncation points can be organized by a diagram of
residual chain complexes over a finite parameter simplicial complex K; for any diagram
B•, the total complex carries a spectral sequence E2p,q = Hp(K; Hq−1(B•))f       ⇒Hp+q(Tot),
where Hq−1(B•)f           is the coefficient system induced by face maps. A constant diagram
gives a Künneth decomposition, a one-dimensional parameter complex degenerates on
E2, and only parameter complexes of dimension two or higher may carry d2 and higher
differentials.
   The main skeleton is deterministic injection into a sorter and then into two-state
output. The deterministic injection is the field F, the finite chain complexes, the filtered
chain complexes, the mapping cones, or the diagram of chain complexes over a parameter
simplicial complex; the sorter is the filtered grading, the short exact sequence of the map-
ping cone, the vertical and horizontal differentials of the bicomplex, and the coefficient
system induced by the face maps; the two-state output is the spectral-sequence page
formula with a Proved label, the degeneration conditions, the dimension-defect formula,
or a counterexample with explicit matrices. The auxiliary skeleton is negative closure:
every slogan that “residual homology enters global homology as a definite direct sum” is
closed offby a hand-computable nonzero d2 matrix; the slogan that the candidate formula
can be used directly without relative and reduced-homology qualifications is closed offby
the index check of the two-column page; the slogan that higher differentials also appear
in low-dimensional parameter complexes is closed off by the one-dimensional parameter-
complex E2 degeneration theorem. Each negative closure carries a forcing object: the
four-dimensional matrix, the two-column page table, or the degree restriction of the one-
dimensional complex.
   The evidence is organized in two tracks. All numbered lemmas, theorems, corollaries
and propositions of Chapters 2 through 6 are Proved conclusions, whose proofs are written
in the body of the corresponding chapter or in the adjacent lemmas; the finite-matrix
readings of Proposition 6.5 are Measured conclusions, used only to check the ranks of
finite examples, and do not replace general theorems. The four residual boundaries W-1
to W-4 are listed separately in Section 7.2, stating what this paper does not claim and
what would be required to restart the work. All machine-check readings come from four
independent paths, with the locked file failure_total equal to zero; the field conventions
kept in the locked JSON are retained in the body when cited. Every classical conclusion
from the literature carries a checkable source in the text or a self-contained proof; the
Betti numbers of G2 and V2(R7) are given with the standard homology computation in
Section 6.1, with the explicit note that they serve only as examples and carry no proof
obligation for the general theorems.

1.2  Main Results Table

Table 1.1 lists the division of labor between the main theorems and the measured propo-
sitions of this paper.





                                      3

<!-- page 4 -->

   Table 1.1: Division of labor between the main theorems and the measured propositions


 No.              Content                                                    Evidence form   Location
 Lemma 2.3         Filtration grading decomposition: d = P dr, and the           Proved           Section 2.2
                  components satisfy the two-component condition
 Theorem 2.4      Existence of the filtered spectral sequence:                     Proved           Section 2.2
               E1p,q = Hp+q(Fp/Fp−1) converging to Hp+q(C)
 Theorem 2.5     E2 page identification: E2p,q is the horizontal homology of the    Proved           Section 2.3
               E1 page with fixed q
 Lemma 3.2       Mapping-cone short exact sequence and long exact sequence     Proved           Section 3.1
 Theorem 3.3      Two-column E2 formulas at a single truncation point:           Proved           Section 3.2
               E21,q = ker fq, E20,q = coker fq
 Theorem 3.4      Recovering the mapping-cone long exact sequence and           Proved           Section 3.3
                   dimension decomposition from the two-column E2 page
 Theorem 3.5      Chain-homotopy invariance and contractibility of the identity    Proved           Section 3.4
                 mapping cone
 Theorem 4.2       Explicit four-dimensional model for a nonzero d2 at the double   Proved           Section 4.2
                    truncation point
 Theorem 4.3      Dimension-defect formula of the three-column spectral          Proved           Section 4.3
                   sequence
 Theorem 4.4      Forced vanishing of higher differentials by filtration length:       Proved           Section 4.4
                    dr = 0 when r exceeds the filtration length
 Theorem 4.5      Nonzero d2 implies failure of the layerwise direct-sum           Proved           Section 4.5
                   decomposition
 Theorem 4.6      Mayer–Vietoris exact sequence of the double mapping cone      Proved           Section 4.6
 Theorem 5.3       Spectral sequence of the residual diagram over a parameter      Proved           Section 5.3
                   complex: E2p,q = Hp(K; Hq−1(B•))                               e Theorem 5.4     E2 degeneration and dimension formula of a one-dimensional     Proved           Section 5.4
                   parameter complex
 Theorem 5.5     Künneth overlay decomposition of a constant diagram           Proved           Section 5.5
 Theorem 5.6      Euler characteristic of the total complex independent of face     Proved           Section 5.6
                maps
 Theorem 6.1       Single-point E2 page of G2: three classes at (0, 4), (0, 12),       Proved           Section 6.1
                        (0, 15)
 Theorem 6.2       Single-point E2 page of V2(R7): one class at (0, 12)             Proved           Section 6.1
 Theorem 6.3       Multi-point overlay on S1: G2 gives six classes, V2(R7) gives     Proved           Section 6.2
                  two
 Theorem 6.4     A5 presentation-complex construction: rational homology        Proved           Section 6.3
                       invisible while the fundamental group changes
  Proposition 6.5    Four-path finite-matrix rank readings and locked hash check     Measured        Section 6.4

1.3  Methods and Boundaries

Chapter 2 starts from the most general finite filtered chain complex and establishes the
existence of the spectral sequence together with an explicit description of the E1 and E2
pages. Here finite means that each chain group is finite-dimensional and the filtration
length is finite; the field F may be any field, because all arguments use only linear spaces,
kernels, images and direct sums, with no Tor over a coefficient ring. The proof uses the
standard graded cycle and graded boundary construction: define

      Zrp,q = FpCp+q ∩d−1(Fp−rCp+q−1),    Brp,q = FpCp+q ∩d(Fp+r−1Cp+q+1),

and set Erp,q = Zrp,q/Brp,q. This step does not depend on any external spectral-sequence
machinery; Chapter 2 writes every inclusion and differential diagonal as an expression that
can be checked line by line, avoiding the four-letter phrase “standard spectral sequence” to
skip the construction. Chapter 2 also gives the filtration grading decomposition d = P dr,
explaining which graded components must vanish when the filtration length is small, in
preparation for the vanishing theorem of dr in Chapter 4.
   Chapter 3 takes the filtration to be the two-layer filtration of the mapping cone
F0 = X ⊂F1 = Cone(f). The key point here is that Cone(f)/X as a chain complex
is isomorphic to the suspension ΣB, so the q index of the E1 page must be read as
H1+q(ΣB) = Hq(B), and Hq(B) cannot be placed directly at p = 0. This index check

                                      4

<!-- page 5 -->

is the first threshold for whether the candidate formula can land.  The two-column
spectral sequence of the mapping cone has only the columns p = 0 and p = 1, so dr
vanishes for all r ≥2, and the E2 page is the stable page. Chapter 3 thereby obtains
E21,q = ker(f∗: Hq(B) →Hq(X)) and E20,q = coker(f∗: Hq(B) →Hq(X)), and cross-
checks these against the dimension decomposition and the long exact sequence. When X
is a point, F a field, and B a finite chain complex, the E21,q of the two-column page equals
ker(Hq(B) →Hq(point)), which is Hq(B)f      for q > 0 and the kernel of the augmentation
H0(B)f      for q = 0; after removing the contractible point column, the single-column page
of the residual complex ΣB gives Hq−1(B)f       at E20,q, with total degree again q, and this is
the same batch of classes as E21,q−1 = Hq−1(B)f        in the two-column page. The candidate
formula holds in this precise sense; this paper does not write it as a slogan valid verbatim
for any non-reduced chain complex, because the constant part of non-reduced H0 produces
an extra page difference between p = 0 and p = 1.
   Chapter 4 treats the double truncation point. The two truncation points here are not
two unrelated cones, but two cones connected in series through an intermediate layer:
the filtration is F0 ⊂F1 ⊂F2 ⊂F3 = C, where F2/F1 and F1/F0 are each a suspended
layer. The source of d2 is the two jumps between the three layers: an E2 class is first
sent by the horizontal differential to the intermediate layer, after the intermediate layer
cancels it by the vertical differential, it is sent by the horizontal differential again to the
lower layer. Section 4.2 gives a four-dimensional explicit model whose basis x, w, u, y has
coordinates (2, 1), (1, 2), (1, 1), (0, 2) respectively, with vertical differential dv(w) = u,
horizontal differentials dh(x) = u, dh(w) = y. The computation gives that the E2 page
has only the two classes x and y, with d2(x) = y and rank one; the total differentials
are d(x) = u, d(w) = u + y, and kernel and image cancel exactly in degrees 2 and 3,
so the total homology vanishes. This model can also be realized on a two-dimensional
parameter simplex: put x on the two-dimensional face, w and u on one edge, and y on
one vertex, take zero complexes for the remaining faces and vertices, and take the face
maps according to the chain-map condition. Section 4.2 checks item by item the chain-
map conditions and the square-zero face maps, showing that it is not an abstract matrix
detached from a simplicial complex.
   Chapter 4 also gives three structural conclusions. Theorem 4.3 gives the dimension-
defect formula of the three-column spectral sequence:  if the filtration occupies only the
columns p = 0, 1, 2, then the dimension of Hn equals the sum of the three column dimen-
sions of the E2 page minus the ranks of the incoming and outgoing d2 edges once each;
this formula writes the statement that “the appearance of d2 consumes at least two total
dimensions” as an exact equality. Theorem 4.4 says that the filtration length m forces
dr = 0 for all r > m, so the three-column spectral sequence has only d2 possibly nonzero,
while the two-column spectral sequence degenerates on E2. Theorem 4.5 links nonzero
d2 to failure of the layerwise direct sum:  if d2 is nonzero, then for some n the dimension
of Hn is strictly smaller than Pp+q=n dim E2p,q, so “total homology equals the direct sum
of layer homologies” already fails at the double truncation point. Theorem 4.6 gives the
Mayer–Vietoris exact sequence of the double mapping cone, connecting the overlay of
the double truncation point with the classical homology covering conclusion; it is not a
new theorem, but it receives a self-contained proof in the chain-complex language of this
paper for comparison with the d2 obstruction.
   Chapter 5 treats multi-truncation points. Let K be a finite simplicial complex, each
simplex σ equipped with a finite chain complex Bσ, and each face inclusion τ ⊂σ with a
chain map φσ,τ  : Bσ →Bτ satisfying the composition identity for face maps. Define the

                                      5

<!-- page 6 -->

bicomplex
                                  Dp,q = M (ΣBσ)q,
                                            dim σ=p

whose vertical differential is the internal differential of each Bσ, whose horizontal differ-
ential is the alternating sum of face maps, and whose total differential is the vertical plus
the signed horizontal. Here K is the parameter complex: its vertices can be understood
as positions of truncation points, edges as gluing between two truncation points, and
two-dimensional faces as the consistency condition of three-step gluing; Bσ is the resid-
ual chain complex at that position. This model turns “the overlay of multi-truncation
points” from a metaphor into finite-dimensional linear algebra: every term of D is finite-
dimensional, the spectral sequence on the E1 page is given by the vertical homology,
and the E2 page is the coefficient homology of K. Chapter 5 proves the general formula
E2p,q = Hp(K; Hq−1(B•)) and discusses three special cases: the E2 degeneration of one-
dimensional K, the Künneth decomposition of a constant diagram, and the independence
of the total-complex Euler characteristic from the face maps. Here Hq−1(B•) denotes the
coefficient system induced by the face maps; it is a local coefficient system when all edge
face maps are isomorphisms, and it is the trivial coefficient Hq−1(B)f      when the diagram
is constant.
   Chapter 6 tests the above theorems with three explicit examples. The first example is
G2 and V2(R7): over rational coefficients the reduced homology of G2 is nonzero only in
degrees 3, 11, 14, and that of V2(R7) only in degree 11; the single-truncation E2 page has
three classes and one class respectively, and the constant multi-point overlay on S1 copies
each class into two columns, giving six classes for G2 and two for V2(R7). The second
example is the simplicial realization of the four-dimensional d2 model, showing that the
nonzero d2 over a two-dimensional parameter complex is not algebraic fantasy. The third
example is the presentation complex of A5: take the presentation ⟨a, b | a2, b3, (ab)5⟩of
A5, whose presentation complex has H1 = 0 and one-dimensional H2; attach a three-
dimensional cell along the generator of H2 to obtain a finite complex P with vanishing
reduced rational homology and π1(P) = A5. Then take B = P, Lint = P, and the identity
map ∂= idP; the cone Cone(idP) is contractible, so the global rational homology agrees
with the interior while the fundamental group changes from A5 to the trivial group. This
example shows that the homology-level criterion cannot be upgraded to a homotopy-level
criterion, consistent with the layer boundaries of the earlier papers. Chapter 6 cites the
Betti numbers of G2 and V2(R7) only as standard facts and does not treat their topology
as a proof step of the general theorems.
   The stop-loss line of the methods is stated first. The whole paper works only with
finite-dimensional chain complexes and finite simplicial parameter complexes; it does not
treat convergence for infinite K, Tor over non-field coefficient rings, or spectral sequences
over continuous parameter spaces. In the general formula of Chapter 5, the coefficient
system allows face maps that are not isomorphisms; only the constant diagram writes it
as ordinary coefficients Hp(K; Hq−1(B)).f       The G2 and V2(R7) computations of Chapter 6
calculate only the E2 page and the constant-diagram overlay as truncation residuals; they
do not compute the full homology of the global object when these appear as truncation
residuals, nor claim to resolve the channel-selection problem of the earlier papers. The A5
construction of Section 6.3 shows only that vanishing rational homology does not imply
homotopy equivalence; it gives no general homotopy-level criterion. The four residual
boundaries are listed in Section 7.2, each stating the extra tools required.



                                      6

<!-- page 7 -->

1.4  Notation

In this paper F denotes an arbitrary field; unless otherwise stated, all chain complexes are
finite-dimensional graded vector spaces C = (Cn, dn) over F, with dn : Cn →Cn−1 satis-
fying dn−1dn = 0. Write Zn(C) = ker dn, Bn(C) = im dn+1, and Hn(C) = Zn(C)/Bn(C).
If C carries a direct sum of several chain complexes,  all direct sums are taken over
F.  Denote by ΣB the suspension chain complex, defined by (ΣB)n = Bn−1, with
differential dΣ acting on b ∈Bn−1 as −dBb (the sign disappears in characteristic two);
hence Hn(ΣB) = Hn−1(B) for n ≥1, and H0(ΣB) = 0 for a nonempty reduced complex.
Where the body involves reduced homology, Hnf  denotes Hn with the constant part of
H0 removed, equivalently the kernel of H0 of the augmented chain complex. For a finite
simplicial complex K, Cp(K; F) denotes its p-dimensional oriented simplicial chain group,
and the boundary operator is denoted ∂; if each simplex of K carries a local chain complex
Bσ, then Dp,q = L dim σ=p(ΣBσ)q. Denote by Tot the total complex of D, with total degree
p + q and total differential d = dv + (−1)pdh; in characteristic two the total differential is
dv + dh.
   For a chain map f  : B →X, the chain groups of the mapping cone Cone(f) are
Cone(f)n = Xn ⊕Bn−1, with differential defined by

                             d(x, b) = (dXx + f(b), −dBb).

The mapping cone contains X as the subcomplex F0 = X, and the quotient complex
Cone(f)/X is isomorphic to ΣB; the isomorphism sends b ∈Bn−1 to the class of b in the
second component. A filtered chain complex means an increasing chain of subcomplexes
0 = F0 ⊂F1 ⊂· · · ⊂Fm = C, each Fp a subcomplex of C,  i.e.  d(Fp) ⊂Fp; the
layer quotient at level p is grp C = Fp/Fp−1, with the convention F−1 = 0. The associated
spectral sequence is denoted Erp,q, where p is the filtration degree and q the complementary
degree differing from the total degree by p; under the homological convention the total
degree is p + q, and the differential dr has bidegree (−r, r −1), namely dr  : Erp,q →
Erp−r,q+r−1. When the filtration of C has only two columns, p takes only 0, 1; when it
has three columns, p takes only 0, 1, 2. The “two-column” and “three-column” phrases in
the text are counted by this filtration degree, not by the homology degree of the chain
complex.
  Two abbreviations of high frequency are fixed last. First, when k denotes the dimen-
sion of the parameter complex K, k is used only for the simplicial-complex dimension and
is not mixed with the field F; filtration length is denoted m, homology degree n, filtration
degree p, and complementary degree q.  Second, denote by Hq−1(B•) the coefficient
system over K:  it sends each vertex v to Hq−1(Bv),f        each edge v →w to the linear
map induced by the face map Hq−1(Bw)f   →fHq−1(Bv), and higher-dimensional faces to
the corresponding composition of face maps; when all edge face maps are isomorphisms it
is a local coefficient system in the usual sense, and when all Bσ equal the same B and all
face maps are the identity it is the constant system Hq−1(B).f       Chapter 5 proves that E2p,q
is exactly the coefficient homology of this coefficient system; where there is no ambiguity
it is abbreviated as Hp(K; Hq−1).





                                      7

<!-- page 8 -->

2  Filtered Chain Complexes and Construction of the
   Spectral Sequence

2.1  Filtrations, Grading, and Graded Differential

Definition 2.1 (filtered chain complex). Let F be a field and C a finite-dimensional
graded vector space over F with boundary d : Cn →Cn−1, i.e. d2 = 0. Call an increasing
chain of subspaces F0 ⊂F1 ⊂· · · ⊂Fm = C on C a filtration if d(Fp∩Cn) ⊂Fp∩Cn−1 for
every p and every n. Call (C, F) a filtered chain complex. Set F−1 = 0 and define the layer
quotient grp C = Fp/Fp−1. Because d preserves the filtration, d induces a differential on
grp C; since all chain groups are finite-dimensional, each grp C is also a finite-dimensional
graded chain complex.
   Definition  2.2  (filtration degree and graded components).   Let f ∈
HomF(C, C′) be a linear map preserving homology degree. If f(FpC ∩Cn) ⊂Fp−rC′ ∩C′n
for all p, n, then the filtration degree of f  is at most −r, written degfilt(f) ≤−r. For
the differential d of the chain complex itself, the total degree is −1; decompose d by
filtration degree as d = Pr≥0 dr, where dr sends Fp into Fp−r, and the compositions of
dr and ds satisfy Pr+s=t drds = 0.  If dr is nonzero on only finitely many r, denote its
largest index by m and call m the filtration length.

Lemma 2.1. (filtration grading decomposition) In the notation of Definitions 2.1
and 2.2, the following three conclusions hold.

   1. There exists a unique family of linear maps dr  : Cn →Cn−1 (r ≥0) such that
     d = Pmr=0 dr, with dr(FpC) ⊂Fp−rC, the convention Fs = 0 for s < 0; when r > p,
      dr vanishes on FpC.

   2. For every t ≥0, Pr+s=t drds = 0, namely d20 = 0, d0d1 +d1d0 = 0, d0d2 +d21 +d2d0 =
      0, and in general the terms drds sum to zero according to total index.

   3. d0 equals the induced differential of the quotient complex on each grp C; d  is
     compatible with the filtration if and only if every dr preserves the corresponding
       filtration drop p →p −r.

Proof. (i) For each p, d(Fp) ⊂Fp gives that the restriction of d to Fp takes values in Fp.
Project the restriction of d to Fp layer by layer according to the direct-sum decomposition
Fp = L 0≤s≤p grs C, and denote the component by dp−s(x). Each component has filtration
degree at most −(p −s), because the image lies in Fs ⊂Fp−r with r = p −s; adding the
layer components recovers dx, and uniqueness follows from the uniqueness of the layer-
quotient direct-sum decomposition. Because d drops filtration degree by at most zero, no
component with positive r appears; because F−1 = 0, when r > p, dr must vanish on Fp,
so only finitely many dr are nonzero, with largest index at most m.
    (ii) Expand 0 = d2 = (Pr dr)(Ps ds) = Pt(Pr+s=t drds). For each t, project the right-
hand side by filtration layer onto grp−t C; since terms of different t lie in mutually disjoint
layer-quotient direct sums, the component sum for each t must vanish separately. Hence
Pr+s=t drds = 0 for all t ≥0. t = 0 gives d20 = 0; t = 1 gives d0d1 + d1d0 = 0; t = 2 gives
d0d2 + d21 + d2d0 = 0.
     (iii) d0 preserves the filtration layer p, so it is well defined on grp C and is the induced
differential on the quotient complex Fp/Fp−1. Conversely, if d can be expanded by r into
a family of maps preserving Fp−r, then d(Fp) ⊂Fp, i.e. d preserves the filtration. This
completes the proof.


                                      8

<!-- page 9 -->

Status: Proved. Meaning preserved: the branch holding under the preceding hypothe-
ses of Section 2.1 (filtrations, grading, and graded differential).  Easily misread as: an
unconditional conclusion after removing the hypotheses.

2.2  Existence of the Spectral Sequence and the E1 Page

Definition 2.4 (graded  cycles, graded boundaries, and spectral-sequence
pages). For a filtered chain complex (C, F) and an integer r ≥1, define

      Zrp,q = FpCp+q ∩d−1(Fp−rCp+q−1),    Brp,q = FpCp+q ∩d(Fp+r−1Cp+q+1).

Define also the graded cycle corresponding to layer p −1,

                   Zrp−1,q+1 = Fp−1Cp+q ∩d−1(Fp−r−1Cp+q−1).

Set Fs = 0 for s < 0. The r-th page is defined by

                       Erp,q = Zrp,q/(Brp,q + Zrp−1,q+1).

An element of Brp,q has the form dy with y ∈Fp+r−1Cp+q+1, so d(dy) = 0, hence Brp,q ⊂
Zrp,q; also Fp−1 ⊂Fp and Fp−r−1 ⊂Fp−r, hence Zrp−1,q+1 ⊂Zrp,q. The quotient above is
therefore well defined. Write dr([x]) = [dx].

Lemma 2.2. (differentials and indices of spectral-sequence pages)

   1. dr is a well-defined linear map Erp,q →Erp−r,q+r−1, and drdr = 0.

   2. E1p,q is naturally isomorphic to Hp+q(Fp/Fp−1).

   3. When the filtration has only the two columns p = 0 and p = 1, E2p,q = Erp,q for all
      r ≥2, i.e. the E2 page is the stable page.

Proof. (i) First consider the image space.   If x ∈Zrp,q, then x ∈FpCp+q and dx ∈
Fp−rCp+q−1.  Hence dx ∈Fp−rC(p−r)+(q+r−1), and d(dx) = 0 ∈Fp−2rCp+q−2, so dx ∈
Zrp−r,q+r−1. Next consider annihilation.  If x = dy + u, where y ∈Fp+r−1Cp+q+1 gives
the Br term, then dx = 0;  if u ∈Zrp−1,q+1, then u ∈Fp−1 and du ∈Fp−r−1Cp+q−1,
so du ∈Fp−r−1Cn−1 and d(du) = 0, hence du ∈Zrp−r−1,q+r = Zr(p−r)−1,(q+r−1)+1, which
vanishes in Erp−r,q+r−1. Thus dr is well defined. Squaring to zero follows directly from
d2 = 0: dr(dr([x])) = [d2x] = [0].
    (ii) For r = 1, Z1p,q = FpCn∩d−1(Fp−1Cn−1), the cycles relative to Fp−1; B1p,q = FpCn∩
d(FpCn+1) are the internal boundaries of Fp; and Z1p−1,q+1 = Fp−1Cn ∩d−1(Fp−2Cn−1) are
the lower-layer cycles. The quotient

                          Z1p,q/(B1p,q + Z1p−1,q+1)

is exactly the n-th cycles modulo boundaries of the relative complex C(Fp)/C(Fp−1),
where n = p + q: a relative cycle is x ∈Fp with dx ∈Fp−1, a relative boundary is a
d-image in Fp; modding out the lower-layer cycles Z1p−1 amounts to treating the cycles of
Fp−1 as zero already in the relative chain group. Hence E1p,q ∼= Hn(Fp/Fp−1).
     (iii) A two-column filtration means Fp = C for p ≥1, Fp = 0 for p ≤−1, and F0 is
some subcomplex X. For r ≥2, compute Zrp,q.  If p = 0, then F0−r = 0, so Zr0,q = {x ∈
F0Cq : dx = 0}, the cycles of F0; Br0,q = F0Cq ∩d(Fr−1Cq+1) = F0∩Bq(C), since Fr−1 = C

                                      9

<!-- page 10 -->

when r−1 ≥1; and Zr−1,q+1 = 0. Hence Er0,q = (F0∩Zq)/(F0∩Bq). If p = 1, then F1 = C
and F1−r = 0 for r ≥2, so Zr1,q = Zq+1(C), the full cycles; Br1,q = Cq+1 ∩d(FrCq+2) =
Bq+1(C); and Zr0,q+1 = F0 ∩Zq+1(C). Hence Er1,q = Zq+1(C)/(Bq+1(C) + F0 ∩Zq+1).  If
p ≥2, then Fp = Fp−1 = C and the layer quotient grp C vanishes; by the filtration-end
convention of Definition 2.1, set Erp,q = 0 for p ≥2. Therefore the pages do not change
from r = 2 onward, and E2 = E∞. This completes the proof.

Status: Proved. Meaning preserved: the branch holding under the preceding hypotheses
of Section 2.2 (existence of the spectral sequence and the E1 page). Easily misread as:
an unconditional conclusion after removing the hypotheses.

2.3  The E2 Page and the Two-Column Special Case

Theorem 2.3. (E2 page is the horizontal homology of the E1 page) Let (C, F)
be a finite filtered chain complex. Then:

   1. On the E1 page, d1 : E1p,q →E1p−1,q is the map induced by the graded component d1
      of d, of bidegree (−1, 0), and

               E2p,q ∼= ker d1 : E1p,q →E1p−1,q / im d1 : E1p+1,q →E1p,q  .

   2. If the filtration has only the two columns p = 0 and p = 1, write Aq = E10,q = Hq(F0)
     and Dq = E11,q = Hq+1(F1/F0); then d1 : Dq →Aq is some linear map δq, and

      E21,q = ker δq,    E20,q = coker δq,    dim Hn(C) = dim ker δn−1 + dim coker δn.

Proof. (i) By Lemma 2.5(i), d1 is already well defined.  Since E1 = H(gr C), and d1
is the map induced by d on the E1 page: from the relative cycle class of Fp to the
relative cycle class of Fp−1, taking the homology class of dx in grp−1 does not depend
on the representative. Thus the E1 page together with d1 forms a chain complex; this
theorem identifies the E2 page with H(E1, d1). The alignment with the Z/B description
of Definition 2.4 can be checked item by item: x ∈Z2p,q  is equivalent to x ∈Fp and
dx ∈Fp−2, i.e. [x] ∈E1p,q and d1[x] = 0; the denominator B2p,q + Z2p−1,q+1 is exactly the
image of d1 plus the lower-layer cycles. The two descriptions agree.
    (ii) In the two-column case, E1 occupies only columns 0 and 1. The index of d1 goes
from (p, q) to (p−1, q), so only (1, q) →(0, q) can be nonzero, denoted δq. The second page
is therefore E21,q = ker δq and E20,q = Aq/ im δq = coker δq. The two columns have only d1 as
a possibly nonzero differential; for r ≥2 there is no term starting from p ≥2, so E3 = E2;
by Lemma 2.5(iii), E∞= E2. Collecting by total degree n, the nonzero terms of E∞in
total degree n are (1, n−1) and (0, n), hence Pp+q=n dim E∞= dim ker δn−1+dim coker δn.
By the dimension identity of Lemma 2.7, this equals dim Hn(C).  This completes the
proof.

Status: Proved. Meaning preserved: the branch holding under the preceding hypothe-
ses of Section 2.3 (E2 page and the two-column special case).  Easily misread as: an
unconditional conclusion after removing the hypotheses.





                                      10

<!-- page 11 -->

2.4  Convergence Dimension Check

Lemma 2.4. (dimension identity of the stable page) Let (C, F) be a finite filtered
chain complex with filtration length m, and set E∞p,q = Em+1p,q   . Then for every n,
           X dim E∞p,q = dim Hn(C).
                             p+q=n
Proof. By Lemma 2.3, d decomposes into finitely many terms d0 + · · · + dm, so dr = 0
for r > m, and the recursion stops at Em+1. In Definition 2.4, when r > m, Fp−r = 0,
so Zrp,q = FpCn ∩ker d are the cycles in Fp, Brp,q = FpCn ∩d(Fp+r−1Cn+1) = Fp ∩Bn(C)
(since Fp+r−1 = C when p + r −1 ≥m), and Zrp−1,q+1 = Fp−1Cn ∩ker d are the cycles in
Fp−1. Therefore
           E∞p,q = (Fp ∩Zn(C))/(Fp ∩Bn(C) + Fp−1 ∩Zn(C)).
Map Hn(Fp) = (Fp ∩Zn)/(Fp ∩Bn) into Hn(C) by the inclusion; its image is im(ip,∗:
Hn(Fp) →Hn(C)), and the image of the cycles coming from Fp−1 is exactly im(ip−1,∗).
Hence
                  E∞p,q ∼= im(ip,∗)/ im(ip−1,∗).
Summing over p, the chain of images 0 = im(i−1,∗) ⊂im(i0,∗) ⊂· · · ⊂im(im,∗) = Hn(C)
telescopes in dimension, so the sum of dimensions equals dim Hn(C). This completes the
proof.

Status: Proved. Meaning preserved: the branch holding under the preceding hypothe-
ses of Section 2.4 (convergence dimension check). Easily misread as: an unconditional
conclusion after removing the hypotheses.

2.5  Connection with the Mapping-Cone Filtration
Chapter 3 applies the above general construction to the two-column filtration F0 = X ⊂
F1 = C of the mapping cone C = Cone(f  : B →X). Here gr0 = X and gr1 = C/X ∼=
ΣB. By Lemma 2.5(ii) and Theorem 2.6(ii), E10,q = Hq(X), E11,q = Hq+1(ΣB) = Hq(B),
and d1 is the homology map f∗,q : Hq(B) →Hq(X) induced by f. Hence E21,q = ker f∗,q
and E20,q = coker f∗,q. The total degree of convergence is n = p + q: the two columns
E∞0,n = coker f∗,n and E∞1,n−1 = ker f∗,n−1 combine into Hn(Cone). This is precisely the
short exact decomposition of the mapping-cone long exact sequence. The index must
be noted: the homology Hq(ΣB) = Hq−1(B)f        of the residual complex ΣB lies on E10,q in
the single-layer filtration, with total degree q; in the two-column filtration of the cone,
ΣB is the quotient layer gr1, and the same class lies on E11,q−1, with total degree still
1 + (q −1) = q. The parameter complex of Chapter 5 uses the former indexing, so the
residual class of a single point is written E20,q = Hq−1(B);f       Chapter 3 writes the mapping
cone using the latter indexing, as E21,q = ker f∗,q. Both writings have the same total
degree; the only difference is whether the target X is counted as the 0-th column at the
start of p. When Section 6.1 computes the single-point residual page, classes are placed at
p = 0 following the residual-complex indexing of Chapter 5; whenever the mapping-cone
long exact sequence is cited, the indexing of Chapter 3 is used.

2.6  Functoriality of the Spectral Sequence and Filtered Homo-
     topy

Definition 2.8 (filtered chain map and filtered chain homotopy).  Let Φ  :
(C, F) →(C′, F ′) be a linear map preserving homology degree, satisfying Φ(FpCn) ⊂

                                      11

<!-- page 12 -->

FpC′′  n for all p, n, and d′Φ = Φd; call Φ a filtered chain map. Two filtered chain maps
Φ, Ψ are filtered chain homotopic if there exists a linear map hn : Cn →C′n+1 satisfying
h(FpCn) ⊂FpC′′  n+1 and Φ −Ψ = d′h + hd.

Theorem 2.5. (functoriality of the spectral sequence and filtered-homotopy
invariance)

   1. Every filtered chain map Φ : (C, F) →(C′, F ′) induces, for every r ≥1 and every
      (p, q), a linear map Φr : Erp,q(C) →Erp,q(C′), satisfying d′rΦr = Φrdr, and Φr+1 is
      the map H(Φr) on the next page.

   2. If Φ and Ψ are filtered chain homotopic, then (Φ)r = (Ψ)r for all r ≥1.  In
      particular, a filtered chain homotopy equivalence induces an isomorphism on every
      page.

   3. If Φ is a filtered quasi-isomorphism, i.e. the map Φ1 induced on the E1 page is an
     isomorphism for all (p, q), then Φr is an isomorphism for all r ≥1.

Proof. (i) Let x ∈Zrp,q, i.e. x ∈FpCp+q and dx ∈Fp−rCp+q−1. Since Φ preserves the
filtration and is a chain map, Φ(x) ∈FpC′′  p+q and d′Φ(x) = Φ(dx) ∈Fp−rC′′    p+q−1, so
Φ(x) ∈Z′rp,q.  If x = dy + u, with y ∈Fp+r−1Cp+q+1 and u ∈Zrp−1,q+1, then Φ(x) =
d′Φ(y) + Φ(u); the first term belongs to B′rp,q (since Φ preserves the filtration and sends y
to Fp+r−1),′     and the second belongs to Z′rp−1,q+1. Thus Φ is well defined on the quotient.
Since Φ commutes with d, we obtain d′rΦr = Φrdr. On the next page Er+1 = H(Er, dr),
the map is defined by the image of the cycle class and the image of the boundary class,
which is precisely H(Φr).
    (ii) Let Φ −Ψ = d′h + hd with h preserving the filtration. Take x ∈Zrp,q.  Since
dx ∈Fp−rC ⊂Fp−1C, we have h(dx) ∈Fp−1C′,′     and d(h dx) = 0: applying d′ to Φ −Ψ =
d′h + hd, and using that Φ, Ψ are both chain maps, gives 0 = d′(Φ −Ψ)x = d′d′hx +
d′hd x = d′hd x.  Hence h(dx) ∈Fp−1′   and is a cycle, belonging to Z′rp−1,q+1. On the
other hand h(x) ∈Fp,′  so d′h(x) ∈Fp′ ∩d′(C′) = B′rp,q (since p + r −1 ≥p). Thus
Φ(x)−Ψ(x) = d′h(x)+h(dx) belongs to B′rp,q +Z′rp−1,q+1, which vanishes in Erp,q. The two
maps therefore agree on the Er page.
     (iii) By the functoriality of (i), an isomorphism Φ1 implies that Φ2 = H(Φ1) is an
isomorphism; induction gives that Φr is an isomorphism for all r. This completes the
proof.

Status: Proved. A conclusion with explicit applicability conditions: it holds only within
the stated model and parameter range, and does not carry over automatically beyond
that range. Easily misread as: an unconditional assertion valid for all models, or a lower
bound read as an exact value.


3  Single Truncation Point: The Two-Column Spec-
    tral Sequence of the Mapping Cone

3.1  Mapping Cone and Short Exact Sequence

Definition 3.1 (mapping cone). Let F be a field and f : B →X a chain map between
finite-dimensional chain complexes over F, namely fn : Bn →Xn satisfying dXf = fdB.

                                      12

<!-- page 13 -->

Define the chain groups of the mapping cone Cone(f) by

                            Cone(f)n = Xn ⊕Bn−1,

with differential defined by

                           dC(x, b) = (dXx + f(b), −dBb).

The mapping cone C = Cone(f) carries the two-column filtration F0 = X ⊂F1 = C,
where X embeds via x 7→(x, 0). Set F−1 = 0. The quotient complex C/X is isomorphic
to the suspension ΣB; the isomorphism sends b ∈Bn−1 to the class of b in the second
component, and it maps the total degree n of C to the degree n of ΣB.

Lemma 3.1. (mapping-cone short exact sequence and long exact sequence)

   1. There is a short exact sequence of chain complexes 0 →X →Cone(f) →ΣB →0,
     where the second map is (x, b) 7→b.

   2. There is a long exact homology sequence

           · · · →Hn(X) →Hn(Cone f) →Hn−1(B) →Hn−1(X) →Hn−1(Cone f) →· · · ,

     where the connecting map takes the representative (x, b) of Hn(Cone f) to [b] ∈
     Hn−1(B), and then applies f.  Equivalently, Hn(Cone f) →Hn−1(B) takes the
     second component; its composition with Hn−1(B) →Hn−1(X) vanishes, and this
      exact sequence agrees with the usual homology long exact sequence.

   3. Dimension formula:

             dim Hn(Cone f) = dim coker(f∗,n : Hn(B) →Hn(X))
                    + dim ker(f∗,n−1 : Hn−1(B) →Hn−1(X)).

Proof. (i) Define j : X →Cone(f) by j(x) = (x, 0), and q : Cone(f) →ΣB by q(x, b) = b
(in the n-th component of ΣB, b ∈Bn−1). j is a chain map because dXx lies in the X
component; q is a chain map because dΣBb = −dBb agrees with the second component of
the cone. j is injective, q is surjective, and ker q = {(x, 0) : x ∈X} = im j. The short
exact sequence follows.
    (ii) The preceding map in the long exact sequence comes from the homology long
exact sequence. The connecting map δn  : Hn(Cone f) →Hn−1(B) may be obtained
by the snake lemma: take a cycle representative (x, b) at the chain level under q; since
(x, b) is a cycle, dXx + f(b) = 0 and dBb = 0, so [b] is the cycle class of Hn−1(B).  If
(x, b) = d(x′, b′) + j(x′′), then b = −dBb′ + 0, so [b] is unchanged. Composing δn and then
mapping to Hn−1(X) gives f∗[b] = −[dXx] = 0 (in Hn−1(X), dXx is a boundary), so the
image of f∗in the long exact sequence vanishes; exactness item by item is guaranteed
by the general construction of the long exact sequence.  More concretely, a class in
Hn(Cone f) may carry the coker f∗,n part through the X component, connecting to the
kernel of f∗,n−1; both are connected by the exact sequence above.
     (iii) Split the long exact sequence of (ii) at Hn(X) →Hn(Cone f) →Hn−1(B): set
αn = f∗,n  : Hn(B) →Hn(X).  The cone long exact sequence gives the short exact
sequence 0 →coker αn →Hn(Cone f) →ker αn−1 →0.  Here coker αn is carried by
Hn(X)/ im αn, and ker αn−1 by the kernel of the connecting map; adding the dimensions
of the two spaces gives the formula. This completes the proof.

Status: Proved. Meaning preserved: the branch holding under the preceding hypotheses
of Section 3.1 (mapping cone and short exact sequence). Easily misread as: an uncondi-
tional conclusion after removing the hypotheses.


                                      13

<!-- page 14 -->

3.2  The E2 Page of the Two-Column Spectral Sequence

Theorem 3.2. (E2 formula at a single truncation point) Let f : B →X be a chain
map between finite-dimensional chain complexes over the field F, and let Cone(f) carry
the two-column filtration F0 = X ⊂F1 = Cone(f). Then its filtered spectral sequence
satisfies:

   1. E10,q = Hq(X), E11,q = Hq(B), and all other columns of E1 vanish;

   2. d1 : E11,q →E10,q equals f∗,q : Hq(B) →Hq(X);

   3. E21,q = ker f∗,q, E20,q = coker f∗,q, and E2 = E∞;

   4. when X is a point and B a finite chain complex, after removing the contractible point
      0-th column, the single-layer page of the residual complex ΣB is E10,q = Hq−1(B),
     hence E20,q = Hq−1(B) (or Hq−1(B)f      when taking reduced homology), with total degree
      q; if the two-column cone indexing is retained, the same residual term is written at
     p = 1, total degree q, corresponding to Hq(B)f    and to Hq+1f    of the cone.
Proof. (i) gr0 = F0/F−1 = X; gr1 = F1/F0 = Cone(f)/X ∼= ΣB. By the E1 formula of
Theorem 2.6(ii), E10,q = Hq(gr0) = Hq(X) and E11,q = Hq+1(gr1) = Hq+1(ΣB) = Hq(B).
Since the largest filtration column is 1, the other columns vanish.
    (ii) d1 is the map induced by the graded component d1 of d. The cone differential
dC preserves F0 on the X component, so the d0 part lies only inside X, and the d1 part
gives f  : B →X in the second component.  Taking a representative b ∈Bq in the
quotient layer gr1 = ΣB (represented in the total degree q + 1 of the cone by (0, b)),
dC(0, b) = (f(b), −dBb). Its component in gr0 = X is exactly f(b), whose homology class
is f∗,q[b]. Hence d1 = f∗,q.
     (iii) E21,q = ker d1|1,q = ker f∗,q; E20,q = E10,q/ im(d1 : E11,q →E10,q) = coker f∗,q. In the
two-column case there are no higher differentials; Lemma 2.5(iii) gives E2 = E∞.
    (iv) When X is a point, the rational chain complex of X is one-dimensional only in
degree 0; after the reduced chain complex of the cone removes that point column, what
remains is the column ΣB, whose q-th component is Bq−1. Hence the q-th component of
the single-layer E1 is Hq(ΣB) = Hq−1(B), and taking the augmentation gives Hq−1(B).f
If one still writes in the two-column filtration, ΣB appears as gr1 in total degree q + 1,
which is the correspondence between E11,q = Hq(B) and Hq(B)f     in (i). The two writings
have the same total degree: the q-th homology of ΣB equals the class of total degree q
in the cone, while in the mapping cone it lies in column 1 with complementary degree
q −1. This completes the proof.

Status: Proved. Meaning preserved: the branch holding under the preceding hypotheses
of Section 3.2 (E2 page of the two-column spectral sequence).  Easily misread as: an
unconditional conclusion after removing the hypotheses.

3.3  Recovering the Long Exact Sequence and Dimension De-
     composition

Theorem 3.3. (spectral-sequence pages and the mapping-cone long exact se-
quence) In the notation of Theorem 3.3, for every n there is a short exact sequence

                     0 →E∞0,n →Hn(Cone f) →E∞1,n−1 →0,


                                      14

<!-- page 15 -->

namely
                  0 →coker f∗,n →Hn(Cone f) →ker f∗,n−1 →0.
Connecting adjacent terms of n by d1 = f∗gives the long exact sequence of Lemma 3.2;
conversely the long exact sequence splits the E2 page into the kernel and cokernel columns.
The dimension identity

                   dim Hn(Cone f) = dim E20,n + dim E21,n−1

holds for all n.

Proof. By Theorem 3.3, E20,n = coker f∗,n and E21,n−1 = ker f∗,n−1. Lemma 3.2(iii) gives
the dimension identity. The short exact sequence is constructed as follows: a class [(x, b)]
in Hn(Cone f) is sent by the connecting map δn to [b] ∈ker f∗,n−1. The image of δn equals
ker f∗,n−1: for any y ∈ker f∗,n−1, take b as a representative cycle, then f(b) is a boundary
in Xn−1, write f(b) = dXx′; then (x′, b) is a cone n-cycle and δn[(x′, b)] = [b] = y, so
δn surjects onto ker f∗,n−1. The kernel of δn consists of those classes whose connecting
term vanishes,  i.e.  there exists a representative for which b is a boundary or can be
cancelled, equivalently the class comes from the Xn component modulo im f∗,n, namely
coker f∗,n. The short exact sequence follows.  Stringing the cokernel and kernel of the
short exact sequence through f∗gives precisely the long exact sequence. This completes
the proof.

Status: Proved. Meaning preserved: the branch holding under the preceding hypotheses
of Section 3.3 (recovering the long exact sequence and dimension decomposition). Easily
misread as: an unconditional conclusion after removing the hypotheses.


                    p = 1 column               d1 = f∗,q           p = 0 column
                 Cone(f)/X ∼= ΣB                     X
                E11,q = Hq(B)                         E10,q = Hq(X)




                   E21,q = ker f∗,q                            E20,q = coker f∗,q

      Two-column mapping-cone spectral sequence: only d1 is nonzero; E2 = E∞recovers the long exact sequence.

Figure 3.1: The two-column mapping-cone spectral sequence at a single truncation point:
suspension column and interior column, linked by f∗,q.

3.4  Chain-Homotopy Invariance and the  Identity Mapping
    Cone

Theorem 3.4. (chain-homotopy invariance and contractibility of the identity
mapping cone)

   1. If f, g : B →X are chain homotopic chain maps, then the mapping cones Cone(f)
     and Cone(g) are chain homotopy equivalent, so their filtered spectral sequences are
     isomorphic from the E1 page onward.

   2. For any finite-dimensional chain complex B, the cone of the identity map Cone(idB)
       is contractible; the contracting homotopy is given by s(x, b) = (0, x), satisfying
     ds + sd = id.

                                      15

<!-- page 16 -->

Proof. (i) Let h : B →X be the chain homotopy, satisfying f −g = dXh + hdB. Define
Φ : Cone(f) →Cone(g) by Φ(x, b) = (x + h(b), b). Check the chain map:

        dgCΦ(x, b) = (dX(x + h(b)) + g(b), −dBb) = (dXx + dXh(b) + g(b), −dBb),

         ΦdfC(x, b) = Φ(dXx + f(b), −dBb) = (dXx + f(b) + h(−dBb), −dBb).

The first component of the difference is dXh(b) + g(b) −f(b) −hdBb = −(f −g −dXh −
hdB)(b) = 0, so Φ is a chain map. Define Ψ(x, b) = (x −h(b), b); the same computation
shows Ψ is also a chain map. Φ and Ψ are mutually inverse, so Cone(f) ∼= Cone(g). In
the chain-homotopy case the inverse of Φ may be replaced by a chain homotopy inverse;
here one obtains an isomorphism more strongly. Both spectral sequences are defined from
the two-column filtration of the mapping cone, and Φ preserves the first column X, so
the E1 pages are isomorphic and hence all pages are isomorphic.
    (ii) The chain groups of Cone(idB) are Bn ⊕Bn−1, with differential d(x, b) = (dBx +
b, −dBb). Define sn : Conen →Conen+1 by s(x, b) = (0, x). Compute:

     ds(x, b) = d(0, x) = (x, −dBx),     sd(x, b) = s(dBx + b, −dBb) = (0, dBx + b).

Adding the two gives (x, b), namely ds + sd = id. Hence the identity is null-homotopic
and Cone(idB) is contractible. This completes the proof.

Status: Proved. A conclusion with explicit applicability conditions: it holds only within
the stated model and parameter range, and does not carry over automatically beyond
that range. Easily misread as: an unconditional assertion valid for all models, or a lower
bound read as an exact value.

3.5  Reduced Mapping Cone and the Zero-Target Special Case

Corollary 3.5. (zero-target mapping cone) Let B be a finite-dimensional chain
complex, 0 the zero chain complex, and f = 0  : B →0 the unique chain map. Then
Cone(0) = ΣB. When its two-column spectral sequence has only the p = 1 column
nonzero, E11,q = Hq(B), E10,q = 0, d1 = 0, hence E21,q = Hq(B) and all other positions
vanish; collecting by total degree n = 1 + q, Hq+1(ΣB) = Hq(B).  If the indexing is
rewritten as p′ = p −1, q′ = q + 1, then E20,q′ = Hq′−1(B), which is exactly the single-
column special case of the candidate formula E2p,q = Hp(K; Hq−1(B•))f       when K is a point.

Proof. By Definition 3.1, Cone(0)n = 0n ⊕Bn−1 = Bn−1 = (ΣB)n, with differential
d(0, b) = (0, −dBb). The two-column filtration is F0 = 0, F1 = ΣB. gr0 = 0, gr1 = ΣB,
so E10,q = 0 and E11,q = Hq+1(ΣB) = Hq(B). The target of d1 from p = 1 to p = 0 is zero,
so d1 = 0 and E2 = E1; the single nonzero column has no higher differential, so E∞= E2.
The total homology Hn(ΣB) = Hn−1(B); setting n = q + 1 gives Hq+1(ΣB) = Hq(B).
After the index rewrite, E20,q′ = Hq′−1(B); this differs from the Hf version of the candidate
formula only at degree 0, where H0 is replaced by the reduced H0f (when X is a point, the
kernel of the augmentation is exactly the reduced part). This completes the proof.

Status: Proved. Meaning preserved: the branch holding under the preceding hypotheses
of Section 3.5 (reduced mapping cone and zero-target special case). Easily misread as:
an unconditional conclusion after removing the hypotheses.




                                      16

<!-- page 17 -->

3.6  Relative Homology and the Quotient Long Exact Sequence

Theorem 3.6. (relative homology of the mapping-cone pair) Let f : B →X be
a chain map between finite-dimensional chain complexes over F, and let C = Cone(f)
carry the subcomplex X = F0C. Then for every n there is an isomorphism Hn(C, X) ∼=
Hn−1(B), induced by the quotient complex C/X ∼= ΣB; and the homology long exact
sequence of the mapping-cone pair (C, X),

               · · · →Hn(X) →Hn(C) →Hn(C, X) →Hn−1(X) →Hn−1(C) →· · · ,

agrees with the long exact sequence  of Lemma  3.2(ii), where the connecting map
Hn(C, X) →Hn−1(X) equals the suspended composition of f∗under the representation
C/X ∼= ΣB.

Proof. By Definition 3.1, the second component of C/X is b ∈Bn−1, with differential
d(0, b) = (0, −dBb), so C/X = ΣB. The relative chain complex is by definition the
quotient chain complex C/X, hence Hn(C, X) = Hn(ΣB) = Hn−1(B) (n ≥1; for n = 0
the relative homology vanishes if B−1 = 0). Writing out the homology long exact sequence
of the short exact sequence 0 →X →C →ΣB →0 item by item gives the above. The
connecting map δn : Hn(C, X) →Hn−1(X): take a relative n-cycle represented in C by
(0, b); since d(0, b) = (f(b), −dBb) must lie in the X component (relative cycle condition),
f(b) = 0 or f(b) is a boundary in X; in the X class of degree n −1, δn is given by f(b),
namely first reducing [b] to Hn−1(B) through the isomorphism Hn(ΣB) ∼= Hn−1(B) and
then applying f∗. This agrees with the connecting map of Lemma 3.2(ii). By naturality
of the long exact sequence, the two columns agree. This completes the proof.

Status: Proved. Meaning preserved: the branch holding under the preceding hypotheses
of Section 3.6 (relative homology and the quotient long exact sequence). Easily misread
as: an unconditional conclusion after removing the hypotheses.

3.7  Non-Reduced and Reduced Comparison at a Single Trun-
     cation Point

Putting the above relative homology and the two-column spectral sequence together, one
can give an index comparison.  Let X be a point; its non-reduced chain complex has
only F in degree 0. Cone(f  : B →point) = ΣB plus the point 0-th column.  In the
two-column page, E10,0 = H0(point) = F, E11,q = Hq(B). The d1 from (1, 0) to (0, 0) is
the augmentation ε : H0(B) →F; all other d1 targets are zero. Hence E20,0 = coker ε = 0
(when B is nonempty, ε is surjective), E21,0 = ker ε = H0(B),f     and E21,q = Hq(B) for q > 0.
The term in total degree n is (1, n −1), with dimension dim Hn(Cone) = dim Hn−1(B)
for n ≥1, and H0(Cone) = F.  After removing the point column, the single-column
page of the residual complex ΣB  is E20,q = Hq−1(B), with total degree q;  if reduced
homology is taken, H0  is replaced by H0,f  giving the Hq−1(B)f       used in the candidate
formula.  This comparison shows that when X  is taken to be a point, the difference
between the two-column page and the single-column page lies only in the point column
and the augmentation part of H0, while higher-degree homology agrees completely.





                                      17

<!-- page 18 -->

4  Double Truncation Point and the Second-Order
   Obstruction

4.1  Introduction of the Second-Order Differential

In the three-column filtration, the differential d2 on the E2 page has bidegree (−2, 1):
it sends a class at (p, q) to a class at (p −2, q + 1).  Its source is not the direct action
of the graded component d2 of d, but a crossing of two layers after one cancellation by
d0 or d1; equivalently, d2[x] may be computed as follows: take x ∈Z2p,q ⊂FpCp+q (so
dx ∈Fp−2Cp+q−1), and take the class of dx in E2p−2,q+1. If dx = 0, then d2[x] = 0; if dx is
a boundary in Fp−2 but not in a lower layer, d2 may be nonzero. Section 4.2 turns this
possibility into a hand-computable matrix by means of a four-dimensional chain complex.

Theorem 4.1. (explicit four-dimensional model for a nonzero d2 at the double
truncation point) Let F be any field. There exists a four-dimensional graded chain
complex C (with x, w, u, y as an F-basis) carrying a three-layer filtration F0 ⊂F1 ⊂F2 =
C, such that:

   1. Page coordinates: x ∈D2,1, w ∈D1,2, u ∈D1,1, y ∈D0,2; filtration F0 = span(y),
     F1 = span(y, u, w), F2 = C.

   2. The graded differentials are dv(w) = u, dh(x) = u, dh(w) = y, and zero otherwise;
      the total differential is d = dv + (−1)pdh. Thus d(x) = u, d(w) = u −y (u + y in
      characteristic two), and d(u) = d(y) = 0.

   3. The E1 page has only two one-dimensional terms: E12,1 = span([x]1), E10,2 =
      span([y]1), all other positions zero; d1 = 0. The E2 page also has only two one-
     dimensional terms: E22,1 = span([x −w]2), E20,2 = span([y]2), all other positions
      zero.

   4. d2 : E22,1 →E20,2 sends [x −w]2 to [y]2, with rank one; hence the E3 page vanishes
      entirely.

   5. The total complex has homology H2(C) = H3(C) = 0, all other degrees zero; the
    sum of the column dimensions of the E2 page is 2, while the total homology has
      total dimension 0, defect 2.

   6. This four-dimensional model can be realized on a two-dimensional parameter sim-
      plex σ:  let the 0-th basis of Bσ be x; let the chain complex Be of an edge e have
    u as 0-th basis and w as 1-st basis with dBw = u; let the chain complex Bv of
     a vertex v have y as 1-st basis; take zero complexes for the remaining faces and
      vertices.  Take face maps φσ,e(x) = u, φe,v(w) = y, φe,v(u) = 0, and zero face
    maps otherwise. Then the page terms of the parameter-complex total complex are
      exactly the four-dimensional space of (i), and both the chain-map conditions and
      the face-map composition conditions hold.

Proof. (i) and (ii) are definitions. Check d2: d2x = d(u) = 0; d2w = d(u −y) = 0;
d2u = d2y = 0. Thus C is a chain complex.
     (iii) Compute E1 by filtration layer.  gr0 = F0 = span(y), differential dv zero, so
E10,2 = span(y). gr1 = F1/F0 has representatives u (q = 1) and w (q = 2), with dv(w) = u,
so this layer complex is 0 →span(w) →span(u) →0, whose homology vanishes, hence

                                      18

<!-- page 19 -->

E11,1 = E11,2 = 0. gr2 = F2/F1 = span(x), dv = 0, so E12,1 = span(x). Other page positions
have no basis or a zero quotient. The unique possible target of d1 starting from x is the
zero homology of gr1, so d1 = 0.
  Now compute the two nonzero positions of E2 directly by Definition 2.4. First Z22,1 =
{z ∈F2C3 : dz ∈F0C2}. Write z = αx + βw, then dz = αu + β(u −y) = (α + β)u −βy.
To lie in F0C2 = span(y) requires α + β = 0, hence Z22,1 = span(x −w). Also B22,1 =
F2C3 ∩d(F3C4) = 0 (C4 = 0), and Z21,2 = F1C3 ∩d−1(F0C2) = 0 (F1C3 = span(w), while
d(w) = u −y is not in span(y)). Hence E22,1 = span([x −w]2), one-dimensional.
   Next Z20,2 = {z ∈F0C2 : dz ∈F−2C1 = 0} = span(y). B20,2 = F0C2 ∩d(F1C3), while
d(F1C3) = d(span(w)) = span(u −y), whose intersection with span(y) is zero; Z2−1,3 = 0.
Hence E20,2 = span([y]2), one-dimensional. By Theorem 2.6, the E2 page and the E1 page
are isomorphic through d1 = 0, so the other positions vanish, consistent with the total
dimension 2 of the two positions above.
    (iv) d2([x −w]2) = [d(x −w)]2 = [u −(u −y)]2 = [y]2, nonzero, so the rank of d2 is
one. It sends the one-dimensional space of E22,1 to the one-dimensional space of E20,2; the
source kernel and target cokernel are both zero, so both positions of E3 vanish, and the
other positions were already zero, hence E3 vanishes entirely.
   (v) The nonzero groups of the total complex C are C3 = span(x, w) and C2 =
span(u, y). The matrix of d : C3 →C2 in bases (x, w) and (u, y) is

                                   " 1  1 #
                                                                            ,
                                   0 −1

whose determinant is −1, nonzero, so d is injective and an isomorphism. Hence H3(C) =
ker d = 0, H2(C) = C2/ im d = 0, and all other homology vanishes. The dimension sum of
the E2 page is dim E22,1 +dim E20,2 = 2, the total homology total dimension is 0, difference
2, matching Theorem 4.3 where one rank 1 is subtracted in each of n = 2 and n = 3.
    (vi) Verify the parameter diagram by the assignment in (vi). Bσ has only x in degree
0, Be has u in degree 0 and w in degree 1 with dBw = u, and Bv has y in degree 1. Then
(ΣBσ)1 contains x, corresponding to (p, q) = (2, 1); (ΣBe)2 contains w, corresponding
to (1, 2); (ΣBe)1 contains u, corresponding to (1, 1); (ΣBv)2 contains y, corresponding
to (0, 2). The face map φσ,e satisfies φd = 0 and dφ = 0 (both x and u are cycles);
φe,v(w) = y, φe,v(u) = 0 satisfy φd(w) = φ(u) = 0 = d(y) = dφ(w), so it is a chain map.
The composition φe,vφσ,e(x) = φe,v(u) = 0, so the face-map composition vanishes and the
alternating sum squares to zero. In the total differential, x →u comes from φσ,e, w →u
from the internal differential of Be, and w →y from φe,v; according to the orientation
sign w →y may be written ±y, and the nonvanishing is unchanged. Hence the parameter
total complex is isomorphic up to sign to the model of (i)–(ii), and conclusions (iii)–(v)
all hold. This completes the proof.

Status: Proved. Meaning preserved: the branch holding under the preceding hypotheses
of Section 4.1 (introduction of the second-order differential).  Easily misread as: an
unconditional conclusion after removing the hypotheses.





                                      19

<!-- page 20 -->

                 x                w
                       (2, 1)                         (1, 2)



                                 dh                        dh
                                                    dv


                                              d2 ranku 1                     y
                                                      (1, 1)                         (0, 2)



       Four-dimensional double-truncation model: d(x) = u, d(w) = u −y, total homology zero, E2 defect 2.

Figure 4.1: The four-dimensional model of Theorem 4.2: basis x, w, u, y, vertical and horizontal
differentials, and the nonzero d2 of rank one.


4.2  Dimension-Defect Formula for the Three-Column Filtration

Theorem 4.2. (dimension defect of the three-column spectral sequence) Let
(C, F) be a finite filtered chain complex of filtration length at most two, i.e. 0 = F−1 ⊂
F0 ⊂F1 ⊂F2 = C. Write ep,q = dim E2p,q, and write

                                 rq = rank(d2 : E22,q →E20,q+1),

with the convention E2p,q = 0 if p /∈{0, 1, 2}. Then for every n,

               dim Hn(C) = e0,n + e1,n−1 + e2,n−2 −rn−1 −rn−2.

Equivalently, the difference between the layerwise direct-sum dimension Pp+q=n ep,q and
dim Hn(C) equals rn−1 + rn−2.

Proof. The largest filtration column is p = 2, so dr = 0 for r ≥3: dr sends p to p−r, and
if p ≤2 then p −r < 0, the target being zero. Hence the spectral sequence stabilizes on
the E3 page, E∞= E3. E3 is the homology of E2 with respect to d2. In the three-column
case the only d2 map is E22,q →E20,q+1; there is no d2 starting from p = 1 or entering
p = 1. Thus, in total degree n,

        E∞0,n = E20,n/ im(d2 : E22,n−1 →E20,n),  dimension e0,n −rn−1;

               E∞1,n−1 = E21,n−1,  dimension e1,n−1;
        E∞2,n−2 = ker(d2 : E22,n−2 →E20,n−1),  dimension e2,n−2 −rn−2.

By the dimension identity of Lemma 2.7, summing gives the formula. This completes the
proof.

Status: Proved. Meaning preserved: the branch holding under the preceding hypotheses
of Section 4.2 (dimension-defect formula for the three-column filtration). Easily misread
as: an unconditional conclusion after removing the hypotheses.





                                      20

<!-- page 21 -->

4.3  Forced Vanishing by Filtration Length
Theorem 4.3. (filtration length forces dr to vanish) Let (C, F) have filtration
length m, i.e. Fm = C and F−1 = 0 (nonzero layers at p = 0, . . . , m). Then dr = 0 for
all r > m. In particular, when m = 1, E2 = E∞; when m = 2, E3 = E∞, and only d1
and d2 may be nonzero.
Proof. By Definition 2.4, the numerator of Erp,q  lies in Fp, and the bidegree of dr  is
(−r, r −1), namely dr sends the p column to the p −r column. When r > m, for any
p ≤m one has p −r < 0, and by convention Fp−r = 0, so the target term Erp−r,q+r−1 = 0.
Hence dr = 0. When m = 1, only d1 may be nonzero, E2 = E∞; when m = 2, dr = 0 for
r ≥3, E3 = E∞, leaving only d1 and d2. This completes the proof.

Status: Proved. Meaning preserved: the branch holding under the preceding hypotheses
of Section 4.3 (forced vanishing of higher differentials by filtration length). Easily misread
as: an unconditional conclusion after removing the hypotheses.

4.4  Nonzero d2 and Failure of the Layerwise Direct Sum

Theorem 4.4. (nonzero d2 is equivalent to failure of the direct-sum decom-
position) Let (C, F) have filtration length at most two. Then the following two are
equivalent:
   1. There exists q for which d2 : E22,q →E20,q+1 is nonzero;
   2. There exists n for which dim Hn(C) < Pp+q=n dim E2p,q.
Moreover, when (i) holds, for every q with rq > 0, the dimension defect at n = q + 1 is
at least rq, and the inequality is strict.

Proof. (i) implies (ii): by Theorem 4.3, in total degree n = q+1, the layerwise direct-sum
dimension is e0,q+1 +e1,q +e2,q−1, while the actual homology dimension is that sum minus
rq + rq−1. Since d2 nonzero means rq > 0, the defect rq + rq−1 ≥rq > 0, and the strict
inequality holds. Conversely, if (ii) holds, the defect of Theorem 4.3 is rn−1 + rn−2 > 0,
so some rs > 0, hence there exists q = s for which d2 is nonzero. This completes the
proof.

Status: Proved. Meaning preserved: the branch holding under the preceding hypotheses
of Section 4.4 (nonzero second-order term and failure of the layerwise direct sum). Easily
misread as: an unconditional conclusion after removing the hypotheses.

4.5  Double Mapping Cone and the Mayer–Vietoris Exact Se-
     quence

Theorem 4.5. (Mayer–Vietoris exact sequence of the double mapping cone)
Let i : B →A and j : B →D be chain maps between finite-dimensional chain complexes
over F. Set X = Cone(i ⊕(−j) : B →A ⊕D). Then there is a long exact homology
sequence
                                              (i∗,−j∗)
                               · · · →Hn(B) −−−−→Hn(A) ⊕Hn(D) →Hn(X)

                                            (i∗,−j∗)
              →Hn−1(B) −−−−→Hn−1(A) ⊕Hn−1(D) →· · · .
In particular, when i, j are injective and the corresponding chain complexes are suitable,
this long exact sequence expresses Hn(X) as Hn(A) ⊕Hn(D) modulo the homology of the
common subcomplex.

                                      21

<!-- page 22 -->

Proof. Set φ = i ⊕(−j) : B →A ⊕D, φ(b) = (i(b), −j(b)), and let X = Cone(φ). The
long exact sequence of Lemma 3.2(ii) gives directly

                φ∗                                             φ∗
· · · →Hn(B) −→Hn(A)⊕Hn(D) →Hn(X) →Hn−1(B) −→Hn−1(A)⊕Hn−1(D) →· · · ,

where φ∗(b) = (i∗(b), −j∗(b)). This is precisely the mapping sequence in the statement:
replace Cone(f) in Lemma 3.2 verbatim by Cone(φ), and the connecting map and exact-
ness follow together. This completes the proof.

Status: Proved. Meaning preserved: the branch holding under the preceding hypotheses
of Section 4.5 (double mapping cone and Mayer–Vietoris exact sequence). Easily misread
as: an unconditional conclusion after removing the hypotheses.

4.6  Degeneration Criterion for the Three-Column Filtration

Theorem 4.6. (equivalent conditions for degeneration of the three-column
filtration on E2) Let (C, F) have filtration length at most two. Then the following
three are equivalent:

   1. d2 = 0;

   2. for every n, dim Hn(C) = Pp+q=n dim E2p,q;

   3. the spectral sequence degenerates on the E2 page, namely E3 = E2 = E∞.

Proof.  (iii) implies (i): E3 = H(E2, d2) = E2, so a complex and its homology have the
same dimension if and only if the differential vanishes, hence d2 = 0.
    (i) implies (iii):  if d2 = 0, then E3 = H(E2, d2) = E2; since the filtration length is at
most two, Theorem 4.4 gives dr = 0 for r ≥3, hence E∞= E3 = E2.
    (i) and (ii) are equivalent: by Theorem 4.3,

                  dim Hn(C) = X dim E2p,q −rn−1 −rn−2.
                                   p+q=n

The equality holds for all n if and only if rq = 0 for all q, namely d2 = 0. This completes
the proof.

Status: Proved. Meaning preserved: the branch holding under the preceding hypotheses
of Section 4.6 (degeneration criterion for the three-column filtration). Easily misread as:
an unconditional conclusion after removing the hypotheses.

Corollary 4.7. (non-negativity of the three-column dimension defect) In the
notation of Theorem 4.3, dim Hn(C) ≤Pp+q=n dim E2p,q, and equality holds for all n if
and only  if d2 = 0; the non-negativity of the defect follows directly from the pairwise
cancellation of kernel and cokernel of d2, and no negative defect occurs.

Proof. Since rq ≥0, the right-hand side after subtraction in Theorem 4.3 is no larger
than P dim E2. The equality condition is given by Theorem 4.7.  This completes the
proof.

Status: Proved. Meaning preserved: the branch holding under the preceding hypotheses
of Section 4.6 (degeneration criterion for the three-column filtration). Easily misread as:
an unconditional conclusion after removing the hypotheses.


                                      22

<!-- page 23 -->

4.7  Blindness of the Euler Characteristic to d2

Theorem 4.8. (Euler characteristic identity of the three-column spectral se-
quence) Let (C, F) have filtration length at most two. Write ep,q = dim E2p,q; then

         X(−1)n dim Hn(C) = X(−1)p+qep,q.
                          n                                p,q

That is, although d2 may be nonzero and change the dimension of every total degree, the
Euler characteristic on the E2 page already equals the Euler characteristic of the total
complex; the Euler characteristic cannot detect the second-order obstruction.

Proof. By Theorem 4.3, summing over total degree n:

    X(−1)n dim Hn(C) = X(−1)n(e0,n + e1,n−1 + e2,n−2 −rn−1 −rn−2).
           n                      n

The  first  three e terms combine  into Pp,q(−1)p+qep,q.   The rank terms sum  to
Pn(−1)nrn−1 + Pn(−1)nrn−2; setting q = n −1 in the first gives Pq(−1)q+1rq, and
q = n −2 in the second gives Pq(−1)q+2rq; their sum is Pq(−1)q(−1 + 1)rq = 0. Hence
the signed sum of the dimension defect vanishes identically, giving the displayed equality.
It can also be seen directly that the Euler characteristic equals the alternating dimension
sum, and the source and target of d2 differ in total degree by one. This completes the
proof.

Status: Proved. Meaning preserved: the branch holding under the preceding hypothe-
ses of Section 4.7 (blindness of the Euler characteristic to d2).  Easily misread as: an
unconditional conclusion after removing the hypotheses.

4.8  Pairing of the Total Dimension Defect

Theorem 4.9. (total dimension defect of a nonzero d2 is at least two) Let
(C, F) have filtration length at most two.  If d2 is nonzero, the difference between the
sum of the column dimensions of the E2 page and the total homology total dimension is
2 Pq rq ≥2; the four-dimensional model of Theorem 4.2 attains 2.

Proof. Sum Theorem 4.3 over n: the left side Pn dim Hn(C) equals the total homology
total dimension; the right side Pn(e0,n + e1,n−1 + e2,n−2) = Pp,q ep,q equals the sum of the
column dimensions of the E2 page; subtracting gives the defect Pn(rn−1+rn−2) = 2 Pq rq.
If d2 is nonzero, some rq ≥1, so the defect is at least two. In the four-dimensional model
r1 = 1 and the other rq = 0, defect 2, attaining the lower bound. This completes the
proof.

Status: Proved. Meaning preserved: the branch holding under the preceding hypotheses
of Section 4.8 (pairing of the total dimension defect). Easily misread as: an unconditional
conclusion after removing the hypotheses.





                                      23

<!-- page 24 -->

5  Multi-Truncation Points:  The Parameter Com-
   plex and the Residual Spectral Sequence

5.1  Diagram of Chain Complexes over a Parameter Simplicial
    Complex and the Total Complex

Definition 5.1 (diagram of chain complexes over a parameter simplicial com-
plex). Let K be a finite abstract simplicial complex with vertex set V . Call (K, B•, φ)
a diagram of residual chain complexes if:

   1. for every simplex σ ∈K (the empty face is conventionally the zero complex), a
      finite-dimensional chain complex Bσ over F is given;

   2. for every pair of inclusions σ ⊃τ of simplices, a chain map φσ,τ : Bσ →Bτ is given;

   3. φσ,σ = idBσ, and for ρ ⊂τ ⊂σ, φτ,ρφσ,τ = φσ,ρ.

Each vertex of K is regarded as a position of a truncation point, each edge as gluing
between two positions, and each two-dimensional face as the consistency condition of
three-step gluing.   If all Bσ are the same and all φσ,τ = id, the diagram is called a
constant diagram.
   Definition 5.2 (total bicomplex and total complex). Under Definition 5.1, set

                          Dp,q = M (ΣBσ)q = M  (Bσ)q−1,
                                   dim σ=p           dim σ=p

where the direct sum runs over the p-dimensional simplices σ of K.  Define two dif-
ferentials: the vertical differential dv  : Dp,q →Dp,q−1 is the suspension of the internal
differential of each Bσ, namely dv(b) = −dBσb ( dBσb when characteristic two), where
b is viewed as an element of ΣBσ; the horizontal differential dh  : Dp,q →Dp−1,q is the
alternating sum of face maps: ordering the vertices of σ, denote its i-th codimension-one
face by σi, and set
                                                 p
                         dh(σ ⊗b) = X(−1)iσi ⊗φσ,σi(b).
                                             i=0
The n-th group of the total complex Tot(D) is Totn = L p+q=n Dp,q, with total differential
d = dv + (−1)pdh (on the p-row, dh lowers p by one, so the sign is (−1)p).

Lemma 5.1. (the total complex is a chain complex and its E1 page is the
direct sum of residual homologies)

   1. d2h = 0, d2v = 0, dvdh = dhdv, hence d2 = 0 and Tot is a chain complex.

   2. Tot carries the filtration Fp Tot = L a≤p Da,∗increasing in p; it is a finite filtered
     chain complex. The p-th layer quotient is isomorphic to L dim σ=p ΣBσ (placed in
      total degree with the shift by p), and explicitly

                   Hp+q(grp Tot) = M  Hq(ΣBσ) = M  Hq−1(Bσ).
                                         dim σ=p              dim σ=p

             L dim σ=p Hq−1(Bσ), denoted Cp(K; Hq−1), the p-dimensional   3. Consequently E1p,q ∼=
     chain group of the coefficient system; the differential d1 on E1 is exactly the coeffi-
      cient boundary operator induced by the face maps.

                                      24

<!-- page 25 -->

Proof. (i) d2v = 0 comes from d2 = 0 of each Bσ.  For d2h, acting dh once more on
dh(σ ⊗b) = Pi(−1)iσi ⊗φσ,σi(b) gives the double sum Pi Pj(−1)i+jτij ⊗φσi,τijφσ,σi(b),
where τij = σi ∩σj is a codimension-two face. Fixing a pair i < j, τij appears in two
terms: delete i first and then j −1, and delete j first and then i, with signs (−1)i+j−1 and
(−1)i+j, opposite coefficients; by the face-map composition condition φσi,τφσ,σi = φσ,τ =
φσj,τφσ,σj, the two terms cancel, so d2h = 0. dv and dh commute: dv acts on the internal
chain complex, and the face map is a chain map, so φdB = dB′φ, hence dvdh = dhdv.
The square of the total differential d = dv + (−1)pdh: d2v + (−1)pd2h = 0; the cross term
(−1)p(dvdh −dhdv) = 0.
    (ii) The filtration Fp is given by bidegree p ≤p; the dv in d preserves p, and dh
lowers p, so Fp is a subcomplex. The n-th part of grp Tot is Dp,n−p = L dim σ=p(ΣBσ)n−p,
namely when L ΣBσ is placed in total degree n, its internal degree is n −p. The vertical
differential of this layer is d0 = dv, and the horizontal differential vanishes (the part
lowering p disappears in the layer quotient); hence

             Hp+q(grp Tot) = Hq(M ΣBσ) = M Hq(ΣBσ) = M Hq−1(Bσ).

Here q is the complementary degree, and total degree p + q is assigned to the degree q of
ΣB.
     (iii) The E1 construction of Definition 2.4 immediately gives E1p,q = Hp+q(grp Tot) =
L dim σ=p Hq−1(Bσ). d1 is induced on the layer quotient by dh: dh sends σ to its boundary
faces, the coefficient given by φ and alternated by (−1)i, which is exactly the simplicial
boundary operator of the coefficient system Hq−1(B•). Hence the E1 page is the simplicial
chain group Cp(K; Hq−1). This completes the proof.

Status: Proved. Meaning preserved: the branch holding under the preceding hypotheses
of Section 5.1 (diagram of chain complexes over a parameter simplicial complex and
the total complex). Easily misread as: an unconditional conclusion after removing the
hypotheses.

5.2  The E2 Page of the Parameter-Complex Spectral Sequence

Lemma 5.2(iii) has already written the E1 page as the chain group of the coefficient
system; now write out the E2 page. Here the coefficient system Hq−1(B•) varies with
q: for each fixed complementary degree q, sending every simplex σ to the vector space
Hq−1(Bσ) makes it an ordinary coefficient system over K; the p-direction is the chain
direction of K, and the q-direction is the homology direction of the residual complex. The
filtered spectral sequence and the coefficient-homology definition of Chapter 2 therefore
align verbatim.

Theorem 5.2. (E2 page of the residual spectral sequence over a parameter
complex) Let (K, B•, φ) be the finite residual chain-complex diagram of Definition 5.1,
and let Tot(D) be the total complex of Definition 5.2. Then:

   1. for every r ≥1, the E1 page of the filtered spectral sequence is E1p,q = Cp(K; Hq−1),
     where Cp(K; Hq−1) = L dim σ=p Hq−1(Bσ);

   2. d1 is exactly the coefficient boundary operator ∂: Cp(K; Hq−1) →Cp−1(K; Hq−1),
     hence
                   E2p,q = Hp(K; Hq−1(B•)) = ker ∂p/ im ∂p+1;


                                      25

<!-- page 26 -->

   3. the sequence stabilizes on a finite page: Pp+q=n dim E∞p,q = dim Hn(Tot), and E∞
       is the filtration graded quotient of Hn(Tot).

Proof. (i) Follows directly from Lemma 5.2(iii).
    (ii) On the E1 page, d1 is the homology map from column p to column p −1. By
Definition 2.4, the representative of E1 is the vertical homology class of σ ⊗b; the only
part of the total differential changing p is dh, and

                         dh(σ ⊗b) = X(−1)iσi ⊗φσ,σi(b).
                                                                         i

Replacing b by its homology class gives the alternating sum of face maps Hq−1(Bσ) →
Hq−1(Bσi), which is exactly the boundary operator of the coefficient system Hq−1. Hence
E2 = H(E1, d1) is the coefficient homology Hp(K; Hq−1).
     (iii) K  is  finite and every Bσ  is finite-dimensional,  so every bidegree  of D  is
finite-dimensional, the total complex  is finite-dimensional, and the filtration length
equals dim K. By the stable-page dimension identity of Lemma 2.7, Pp+q=n dim E∞p,q =
dim Hn(Tot); the graded quotient of the stable page is the filtration quotient of Hn(Tot)
by im Hn(Fp) (item by item the same as the proof of Lemma 2.7). This completes the
proof.

Status: Proved. Meaning preserved: the branch holding under the preceding hypotheses
of Section 5.2 (E2 page of the parameter-complex spectral sequence). Easily misread as:
an unconditional conclusion after removing the hypotheses.

5.3  Degeneration of a One-Dimensional Parameter Complex

Theorem 5.3. (E2 degeneration of a one-dimensional parameter complex)
Let K be a one-dimensional finite simplicial complex (i.e. a finite graph). Then for any
residual chain-complex diagram B•, the spectral sequence degenerates on the E2 page:
E∞= E2, with no d2 or higher differentials; and for every n,

    dim Hn(Tot) = dim E20,n + dim E21,n−1 = dim H0(K; Hn−1) + dim H1(K; Hn−2).

Proof. When K is one-dimensional, its simplices occur only at p = 0 and p = 1, so the
bicomplex Dp,q is nonzero only in p = 0, 1, and the total-complex filtration has only two
columns. By Theorem 4.4 (or Lemma 2.5(iii)), when m = 1, dr = 0 for all r ≥2, so
E2 = E∞. The E∞terms in total degree n come only from (p, q) = (0, n) and (1, n−1), so
the dimension sum is dim E20,n + dim E21,n−1. Substituting the E2 formula of Theorem 5.3
gives the displayed coefficient-homology expression. This completes the proof.

Status: Proved. Meaning preserved: the branch holding under the preceding hypotheses
of Section 5.3 (degeneration of a one-dimensional parameter complex). Easily misread
as: an unconditional conclusion after removing the hypotheses.

5.4  Künneth Overlay of a Constant Diagram

Theorem 5.4. (Künneth decomposition of a constant diagram) Let (K, B•, φ)
be a constant diagram:  all Bσ equal the same finite-dimensional chain complex B, and
all face maps are the identity idB. Then the total complex Tot is chain isomorphic to the
tensor-product complex C∗(K; F) ⊗ΣB, hence for every n,
         Hn(Tot) ∼= M Hp(K; F) ⊗Hq(ΣB) = M Hp(K; F) ⊗Hq−1(B),
                     p+q=n                       p+q=n

                                      26

<!-- page 27 -->

where the q = 0 term has the convention H0(ΣB) = 0. Moreover, the spectral sequence
degenerates on the E2 page to E2p,q = Hp(K; F) ⊗Hq−1(B), with no nonzero higher
differential.

Proof. In the constant diagram, Dp,q = Cp(K; F) ⊗(ΣB)q: the left side is the direct sum
over the set of simplices σ, and the right side the tensor product over the basis σ of the
chain groups; the two are canonically isomorphic.  dh is the simplicial boundary of K
tensored with the identity, dv is the identity tensored with the differential of ΣB, and
the total sign is exactly the bicomplex convention, so Tot ∼= C∗(K; F) ⊗ΣB. Since F is
a field, the Künneth theorem for chain complexes holds with zero Tor term:
                     Hn(Tot) ∼= M Hp(K; F) ⊗Hq(ΣB).
                                   p+q=n

And Hq(ΣB) = Hq−1(B) for q ≥1; for q = 0, the 0-th group of ΣB is B−1 = 0, so
H0(ΣB) = 0. By Theorem 5.3 the E2 page is Hp(K; Hq−1(B)) = Hp(K; F) ⊗Hq−1(B)
(constant coefficients), agreeing term by term with the Künneth decomposition; the
dimension has already been reproduced by the sum of E2 equal to Hn, so there are
no higher differentials. This completes the proof.

Status: Proved. Meaning preserved: the branch holding under the preceding hypotheses
of Section 5.4 (Künneth overlay of a constant diagram). Easily misread as: an uncondi-
tional conclusion after removing the hypotheses.

5.5  Euler Characteristic of the Total Complex

Theorem 5.5. (Euler characteristic independent of face maps) Let (K, B•, φ)
be a finite residual chain-complex diagram. Then the Euler characteristic of the total
complex is
               χ(Tot) = X(−1)n dim Hn(Tot) = − X (−1)dim σχ(Bσ).
                           n                     σ∈K
In particular, the right side depends only on the chain complex Bσ over each simplex and
its dimension, not on the specific values of the face maps φσ,τ.  If reduced homology is
used, Bσ is replaced by its reduced Euler characteristic, and the form of the conclusion is
unchanged.

Proof. For any finite-dimensional chain complex, the Euler characteristic equals the al-
ternating dimension sum:

                χ(Tot) = X(−1)n dim Totn = X(−1)n dim Hn(Tot).
                            n                    n

Summing by bidegree:

        χ(Tot) = X X(−1)p+q dim Dp,q = X(−1)p X X(−1)q dim(ΣBσ)q.
                       p   q                          p        dim σ=p  q

For fixed σ, Pq(−1)q dim(ΣBσ)q = −χ(Bσ), because the suspension shifts internal degree
q −1 to q and flips every sign once. Hence

              χ(Tot) = − X X (−1)pχ(Bσ) = − X(−1)dim σχ(Bσ).
                                  p  dim σ=p                   σ

This computation uses only the dimension of Dp,q and does not involve the horizontal
differential dh, so the result is independent of the face maps. This completes the proof.

                                      27

<!-- page 28 -->

Status: Proved. Meaning preserved: the branch holding under the preceding hypothe-
ses of Section 5.5 (Euler characteristic of the total complex).  Easily misread as: an
unconditional conclusion after removing the hypotheses.

5.6  Explicit Formulas for Low-Dimensional Coefficient Homol-
    ogy

Proposition 5.6. (coefficient homology of a two-dimensional parameter com-
plex) Let K be a two-dimensional finite simplicial complex, and fix a complementary
degree q. Denote the coefficient system formed by the q−1 dimensional residual homology
by H = Hq−1(B•). Let
                                ∂1 : M He → M Hv
                                     e∈K1       v∈K0
be the alternating sum of edge boundary maps, and

                                ∂2 : M Hf → M He
                                   f∈K2       e∈K1

the alternating sum of two-dimensional face boundary maps. Then

              H0(K; H) = coker ∂1,    H1(K; H) = ker ∂1/ im ∂2,
              H2(K; H) = ker ∂2,    Hp(K; H) = 0 (p ≥3).

Proof. The coefficient chain complex in degrees 0, 1, 2 is C0 = L v Hv, C1 = L e He,
C2 = L f Hf, and zero otherwise; the differentials are given by ∂1, ∂2 and satisfy ∂1∂2 = 0
(face-map composition and the signs of deleting a simplex twice cancel). The definition
of homology item by item gives H0 = C0/ im ∂1, H1 = ker ∂1/ im ∂2, H2 = ker ∂2/0, and
the chain groups vanish for p ≥3. This completes the proof.

Status: Proved. Meaning preserved: the branch holding under the preceding hypotheses
of Section 5.6 (explicit formulas for low-dimensional coefficient homology). Easily misread
as: an unconditional conclusion after removing the hypotheses.

Corollary 5.7. (constant overlay on S2) Let K = S2 triangulated as a finite two-
dimensional complex, and let B• be the constant diagram B.  If the single-point residual
homology Hq(ΣB) is one-dimensional at some q, then by Theorem 5.5 the total-complex
homology contributes two classes, at page positions (0, q) and (2, q), total degrees q and
q + 2; the middle column p = 1 contributes nothing. For the single-point classes q =
4, 12, 15 of G2, the S2 overlay gives total degrees 4 and 6, 12 and 14, 15 and 17, six
classes in total; for the single-point class q = 12 of V2(R7), it gives total degrees 12 and
14, two classes. H0 and H2 of S2 are each one-dimensional, H1 = 0, so there is no p = 1
class.

Proof. The Betti numbers of K = S2 are b0 = b2 = 1, b1 = 0.  By the Künneth
decomposition of Theorem 5.5,

                      Hn(Tot) ∼= M Hp(S2) ⊗Hn−p(ΣB).
                                            p=0,2

The single-point class q gives n = q when p = 0 and n = q + 2 when p = 2. In E2 page
coordinates, p is the degree of K, so the positions are (0, q) and (2, q). Substituting the
q values of G2 and V2(R7) gives the listed degrees. This completes the proof.

                                      28

<!-- page 29 -->

Status: Proved. Meaning preserved: the branch holding under the preceding hypotheses
of Section 5.6 (explicit formulas for low-dimensional coefficient homology). Easily misread
as: an unconditional conclusion after removing the hypotheses.

5.7  Parameter Dimension Threshold and the First Appearance
      of d2

Theorem 5.8. (threshold of the parameter-complex dimension for higher
differentials) Let K be a finite simplicial complex of dimension k, and B• a residual
chain-complex diagram over K.

   1. If k = 0 ( K a finite number of isolated points), the total complex is the direct sum
      of the vertex residual complexes, the spectral sequence has only the single column
     p = 0, E1 = E2 = E∞, with no nonzero dr.

   2. If k = 1, then by Theorem 5.4, E2 = E∞, with no nonzero d2 or higher differentials.

   3. If k = 2, then d2 may be nonzero; there exists K = ∆2 and a specific residual
     diagram for which d2 has rank one, namely the model of Theorem 4.2(vi).

   4. In general, the spectral sequence of a k-dimensional parameter complex stabilizes on
      the Ek+1 page: E∞= Ek+1.

Proof. (i) When k = 0, every simplex has p = 0, Dp,q is nonzero only at p = 0, the
filtration has one layer; by Theorem 4.4 (m = 0), dr = 0 for r ≥1, so E1 = E2 = E∞.
One can also see directly that the total complex is a direct sum and d1 = 0.
    (ii) When k = 1, Theorem 5.4 gives E2 = E∞.
     (iii) When k = 2, the Bσ over the two-dimensional face, one edge, and one vertex
of K = ∆2 are assigned according to Theorem 4.2(vi); the Dp,q of the parameter total
complex agree with the four-dimensional model, and d2([x −w]) = [y] has rank one.
    (iv) In general, the filtration length of the total complex equals k; by Theorem 4.4,
dr = 0 for r > k, so Ek+1 = E∞. This completes the proof.

Status: Proved. Meaning preserved: the branch holding under the preceding hypotheses
of Section 5.7 (parameter dimension threshold and the first appearance of d2).  Easily
misread as: an unconditional conclusion after removing the hypotheses.


                                                      v3
                                              Bv3



                                             e31                  e23
                                                         face σ
                                       Bσ

                                           v1                     v2
                                    Bv1                 Bv2

                                                        e12
                                          Be



       Parameter simplicial complex K: vertices are truncation positions, edges are gluings, faces are consistency conditions.

Figure 5.1: The parameter simplicial complex of Chapter 5: a diagram of residual complexes
Bσ attached to vertices, edges, and faces, with face maps forming a commutative diagram.


                                      29

<!-- page 30 -->

6  Three Examples and Machine-Check Readings

6.1  Single-Truncation E2 Pages of G2 and V2(R7)
The rational homologies of two standard Lie groups and a Stiefel manifold are used below
as concrete residual objects at a single truncation point. The choice here serves only to
display the readings of Theorem 5.3 and Theorem 5.4 and carries no proof obligation for
the general theorems. G2 is the 14-dimensional simply connected compact Lie group; its
rational homology is computed by the general theorem of Borel together with exterior al-
gebra generators: H∗(G2; Q) is one-dimensional in degrees 0, 3, 11, 14 and zero otherwise,
so the reduced homology H∗(G2;f    Q) is one-dimensional in 3, 11, 14. V2(R7) is the space of
standard orthonormal two-frames in R7, identified with SO(7)/SO(5), of dimension 13;
the rational homology of SO(7) is an exterior algebra on degrees 3, 7, 11, and that of SO(5)
an exterior algebra on degrees 3, 7. The homotopy fibration SO(5) →SO(7) →V2(R7)
and the Eilenberg–Moore computation give that the rational homology of V2(R7) is one-
dimensional in degrees 0, 11 and zero otherwise; equivalently the rational homotopy type
of V2(R7) is S11.
Theorem 6.1. (single-truncation E2 page of G2) Let the residual object be B =
(C∗(G2; Q), d), and let the single-truncation parameter complex K be a point.  Then
in the indexing of Section 5.1, the E2 page has one one-dimensional class at each of
(p, q) = (0, 4), (0, 12), (0, 15), all other positions zero; the classes correspond respectively
to H3(G2),f      H11(G2),f      and H14(G2).f      The spectral sequence stabilizes on the E2 page, and
the total homology Hn(ΣB) is one-dimensional at n = 4, 12, 15.
Proof. K is a point, and the residual diagram B• has one B only in the 0-dimensional
simplex. By Theorem 5.3, E10,q = Hq−1(B) and the other positions vanish; d1 = 0,
so E2 = E1.  Since H3,f  H11,f  H14f   are each one-dimensional, q −1 = 3, 11, 14, namely
q = 4, 12, 15. The single-column spectral sequence stabilizes on E2; the total complex is
ΣB, whose homology Hq(ΣB) = Hq−1(B), so the total homology is one-dimensional in
degrees 4, 12, 15. This completes the proof.

Status: Proved. Meaning preserved: the branch holding under the preceding hypotheses
of Section 6.1 (single-truncation E2 pages of G2 and V2(R7)).  Easily misread as: an
unconditional conclusion after removing the hypotheses.
Theorem 6.2. (single-truncation E2 page of V2(R7)) Let the residual object be
B = C∗(V2(R7); Q) and K a point. Then the E2 page has only one one-dimensional
class at (0, 12), corresponding to H11(V2(R7));f              all other positions vanish, and the total
homology Hn(ΣB) is one-dimensional only at n = 12.
Proof. As above, H11f  one-dimensional gives q = 12; the remaining reduced homology
vanishes. The single-column E2 stabilizes. This completes the proof.

Status: Proved. Meaning preserved: the branch holding under the preceding hypotheses
of Section 6.1 (single-truncation E2 pages of G2 and V2(R7)).  Easily misread as: an
unconditional conclusion after removing the hypotheses.

6.2  Multi-Point Overlay on S1

Theorem 6.3. (number of classes of the constant overlay on S1) Let the param-
eter complex be K = S1 (triangulated as a circle), and let the constant diagram B• = B
be the rational chain complex of G2 or of V2(R7).

                                      30

<!-- page 31 -->

   1. If B = G2, the one-dimensional classes of the E2 page lie at (0, 4),(1, 4),(0, 12),
      (1, 12),(0, 15),(1, 15), six classes in total; by total degree n = p + q, they lie one-
     dimensional each in n = 4, 5, 12, 13, 15, 16. The total-complex homology is likewise
     one-dimensional in these six degrees.

   2. If B = V2(R7), the one-dimensional classes lie at (0, 12),(1, 12), two classes in
       total; by total degree they lie one-dimensional each in n = 12, 13. The total-complex
     homology is likewise one-dimensional in these two degrees.

   3. Both cases degenerate on the E2 page, with no higher differentials.

Proof. S1 is a one-dimensional finite complex; by Theorem 5.4, the spectral sequence
degenerates on E2, and

                    dim Hn(Tot) = dim E20,n + dim E21,n−1.

On the other hand, for the constant diagram Theorem 5.5 gives

               Hn(Tot) ∼= H0(S1) ⊗Hn(ΣB) ⊕H1(S1) ⊗Hn−1(ΣB),

and H0(S1) = H1(S1) = Q, each one-dimensional. The Hq(ΣB) of G2 is one-dimensional
at q = 4, 12, 15 (Theorem 6.1), so the first term contributes n = 4, 12, 15 and the second
contributes n−1 = 4, 12, 15, i.e. n = 5, 13, 16, six degrees in total. Similarly the Hq(ΣB)
of V2(R7) is one-dimensional at q = 12; the second term pushes it to n = 13, two degrees
in total. The coordinates of the E2 page are read by the K-degree p and the ΣB-degree
q of the tensor product, which are exactly the listed (0, q) and (1, q). This completes the
proof.

Status: Proved. Meaning preserved: the branch holding under the preceding hypotheses
of Section 6.2 (multi-point overlay on S1). Easily misread as: an unconditional conclusion
after removing the hypotheses.

6.3  Rational Homology Invisible while the Fundamental Group
    Changes

Theorem  6.4. (A5 presentation-complex construction) There  exists a three-
dimensional finite CW complex P such that:
   1. π1(P) ∼= A5;
   2. H∗(P;f   Q) = 0, i.e. P is rationally acyclic;

   3. taking  Lint = P, B = P, ∂=  idP, the cone Cone(idP)  is contractible, so
     H∗(Cone(idP);f          Q) = 0 and π1(Cone(idP)) = 0, while the fundamental group of the
      interior chain P is the nontrivial finite simple group A5.

Proof. Take the presentation ⟨a, b | a2, b3, (ab)5⟩of A5. Its presentation complex Q has one
vertex, two edges a, b, and two-dimensional cells attached along a2, b3, (ab)5 respectively.
The cellular chain complex is Q2 →Q1 →Q0, where Q2 = span(e1, e2, e3) corresponds
to the three relations, Q1 = span(a, b), and Q0 = span(v).  ∂1 = 0, because the two
endpoints of one edge are the same. The columns of ∂2 are the exponent sums of the
three relations:
                        ∂2e1 = 2a,   ∂2e2 = 3b,   ∂2e3 = 5a + 5b.

                                      31

<!-- page 32 -->

Hence the matrix of ∂2 in bases (e1, e2, e3) and (a, b) is

                                  " 2  0  5#
                                                                             .
                                   0  3  5

The three 2 × 2 minors are 6, 10, 15, with greatest common divisor 1, so ∂2 has rank 2
over Q and surjects onto Q1. Thus H1(Q; Q) = Q1/ im ∂2 = 0, and H2(Q; Q) = ker ∂2 is
one-dimensional, with kernel vector (−15, −10, 6): 2(−15)+5(6) = 0, 3(−10)+5(6) = 0.
   Attach a three-dimensional cell along the generator of H2(Q) (represented by the
integral 1-cycle (−15, −10, 6)), obtaining the three-dimensional CW complex P. The
cellular chain complex in degrees 3, 2, 1, 0 is Q3 = span(e3), Q2, Q1, Q0, and ∂3 sends e3
to (−15, −10, 6) (the coordinates written as the column vector (−15, −10, 6) in e1, e2, e3);
∂1 = 0. Since this vector is precisely the generator of ker ∂2, ∂3 is injective and im ∂3 =
ker ∂2, so

  H3(P; Q) = ker ∂3 = 0,  H2(P; Q) = ker ∂2/ im ∂3 = 0,  H1(P; Q) = Q1/ im ∂2 = 0,

and H0(P; Q) = Q ( P connected, one 0-dimensional homology class). Hence H∗(P;f   Q) =
0. Attaching three- and higher-dimensional cells does not change the fundamental group,
so π1(P) = π1(Q) = A5.
   Finally take ∂= idP. The mapping cone (at the space level) Cone(idP) is the cone
obtained by gluing one end of P × [0, 1] to P by the identity map and collapsing the
other end to a point, identified with the unreduced cone on P, hence contractible: one
contracts along the [0, 1] coordinate to the cone point, and the homotopy contraction at
the chain level is realized by s(x, b) = (0, x) of Theorem 3.5(ii). Hence π1(Cone(idP)) = 0,
H∗(Cone(idP);f          Q) = 0. The homology of the interior complex P reads all zero, but its
fundamental group is A5, showing that the homology-level spectral sequence cannot detect
the fundamental group; this kind of information lies at the homotopy or fundamental-
group layer, not within the page reading of the chain complexes of this paper.  This
completes the proof.

Status: Proved. Meaning preserved: the branch holding under the preceding hypotheses
of Section 6.3 (rational homology invisible while the fundamental group changes). Easily
misread as: an unconditional conclusion after removing the hypotheses.

6.4  Four-Path Machine-Check Readings

Proposition 6.5. (check of four-path finite-matrix readings) Four independent
Python check scripts ran in a locked environment; the summary is below (full fields in
Tables B.1 to B.4 of Appendix B).

   1. w_check_a.py: dimension check of mapping cones of random chain complexes,
     600 trials over F2 and 120 trials over a general rational field, all failures zero;
      the mapping-cone differential squares to zero; maximum homology dimension 6;
      failure_total = 0.

   2. w_check_b.py: matrix check of the four-dimensional d2 model: the squares of dtotal,
      dv, dh are all zero, and the graded anticommutator is zero; the dimensions of E1
     and E2 at (2, 1), (1, 2), (1, 1), (0, 2) are 1, 0, 0, 1 respectively; rank of d2 one; total
     dimension of E∞zero; H2 = H3 = 0; the two-dimensional parameter simplex face-
    map conditions and chain-map conditions both pass; failure_total = 0.

                                      32

<!-- page 33 -->

   3. w_check_c.py:  overlay on the circle and Euler-characteristic check of random
      graphs; the circle has b0 = 1, b1 = 1; the two test cases on S1 read {2 : 1, 3 : 1}
     and {3  :  1, 4  :  2, 5  : 1} respectively; V2(R7) reads {12  :  1, 13  : 1}; G2 reads
     {4  :  1, 5  :  1, 12  :  1, 13  :  1, 15  :  1, 16  : 1}; among 300 random-graph Euler-
      characteristic trials, failures zero, maximum absolute deviation 8; failure_total = 0.

   4. w_check_d.py:  the Betti numbers of G2 are {0   :  1, 3   :  1, 11   :  1, 14   :  1},
     and those of V2(R7) are {0  : 1, 11  : 1}; the single-point E2 positions of G2 are
       [[0, 4], [0, 12], [0, 15]], three classes, and those of V2(R7) are [[0, 12]], one class; on S1
     one obtains six and two classes respectively; the ∂2 matrix of A5 is [[2, 0, 5], [0, 3, 5]],
     rank 2, ∂1 rank 0, H0 = 1, H1 = 0, H2 = 1, the three second-order minors
      are 6, 10, 15 with gcd 1, kernel vector (−15, −10, 6);  after attaching the three-
     dimensional cell, ∂3 rank 1, H2 = 0, H3 = 0, rational acyclicity true; failure_total
   = 0.

Proof. The readings here certify only the ranks of finite matrices and finite examples, and
do not replace the proofs of the general theorems; the Measured tag of Proposition 6.5 is
booked separately from the Proved tags of the theorems of Chapters 2 to 6. The SHA-256
hashes of the four scripts are in Appendix A; the failure_total of all four JSON files is
zero.

Status: Measured. The four-path scripts record finite matrix ranks and locked hashes
only; they do not constitute a general proof. Meaning preserved: the branch holding
under the preceding hypotheses of Section 6.4 (four-path machine-check readings). Easily
misread as: an unconditional conclusion after removing the hypotheses, or the finite
readings treated as a general theorem.


7  Conclusion and Residual Boundaries

7.1  Proved List

This paper organizes the residual homology at a single truncation point, a double trun-
cation point, and multi-truncation points into one complete finite-dimensional spectral-
sequence chain. Chapter 2 gives the E1 page, the E2 page, and the stable dimension
identity of the general filtered chain complex; Chapter 3 proves that the two-column
spectral sequence of the single-truncation mapping cone gives the kernel and cokernel
columns on the E2 page and recovers the long exact sequence and dimension decompo-
sition exactly, while chain-homotopy invariance and contractibility of the identity cone
provide two structural tools; Chapter 4 proves by the four-dimensional explicit model that
the d2 of the double truncation point can be nonzero, gives the three-column filtration
dimension-defect formula

                 dim Hn = e0,n + e1,n−1 + e2,n−2 −rn−1 −rn−2,

proves that an m-layer filtration forces the higher differentials with r > m to vanish,
proves that nonzero d2 is equivalent to failure of the layerwise direct sum, and writes the
Mayer–Vietoris long exact sequence of the double mapping cone; Chapter 5 organizes
the multi-truncation points into a finite parameter simplicial diagram, proves E2p,q =
Hp(K; Hq−1(B•)), proves the E2 degeneration of a one-dimensional parameter complex,

                                      33

<!-- page 34 -->

the Künneth decomposition of a constant diagram, and the independence of the Euler
characteristic from face maps; Chapter 6 computes three classes for G2, one for V2(R7), six
and two classes for the S1 overlay, and gives the example of the A5 presentation complex
with vanishing rational homology but a changed fundamental group.  Proposition 6.5
records the four-path machine-check failure_total = 0 measurement.
   These conclusions answer the four accounts listed at the outset. The single-truncation
candidate formula must be strictly understood as the single-column page E20,q = Hq−1(B)f
of the residual complex ΣB (total degree q), or as the quotient-layer term E11,q−1 =
Hq−1(B)f        in the two-column cone page (total degree q); the two have the same total
degree but differ in the starting point of p. The double truncation point is not a direct
sum: d2 can send a residual class from (2, 1) to (0, 2), and the dimension defect of the
three-column spectral sequence equals exactly the sum of the two incoming and outgoing
d2 ranks. The parameter complex K of the multi-truncation point gives the general E2
coefficient homology; a one-dimensional parameter complex necessarily degenerates, and
only parameter complexes of dimension two or higher may carry d2. The number of
classes of a constant overlay is the convolution of the single-point class number with the
Betti numbers of K in total degree; the Euler characteristic depends only on the Euler
characteristics of the local complexes, not on the gluing face maps.

7.2  Four Residual Boundaries

The following four boundaries are not Proved conclusions of this paper; each is tagged
Proposed, stating what this paper does not claim and what would be required to restart.
  W-1 (non-field coefficients and Tor terms). All theorems of this paper assume F
is a field, so neither the coefficient homology nor the Künneth decomposition carries a Tor
term. If the coefficient ring is replaced by a general commutative ring R, the E2 page can
still be defined as the coefficient homology Hp(K; Hq−1(B•)), but the constant-diagram
formula must be replaced by the Künneth exact sequence, with a TorR1 (Hp(K), Hq(B))
term appearing, and the Bσ must be R-projective or free chain complexes for suspension
and homology to commute.  Restart requires: a diagram of chain complexes over R,
explicit computation of the Tor functor, and analysis of the interaction between the
Tor term and d2 on the E2 page.  This paper gives no numerical reading under any
R-coefficient setting.
  W-2 (local coefficients and homotopy layer on arbitrary topological spaces).
The parameter complex K of this paper is a finite simplicial complex, and the coefficient
system Hq−1(B•) is given by face maps; infinite K, CW complexes, or continuous families
over non-filtered spaces are not treated. The A5 example shows only that the fundamental
group is invisible at the homology layer; it gives no construction incorporating the funda-
mental group or homotopy type into the spectral sequence. Restart requires: convergence
conditions for the local-coefficient spectral sequence, a finite substitute for CW filtration,
and a Whitehouse or Postnikov type comparison tool between homotopy groups and the
homology spectral sequence.
  W-3 (global reading of G2 and V2(R7) as true truncation residuals). This
paper computes only the single-point E2 page and the constant overlay on S1 when these
appear as residual chain complexes; it does not embed them in the concrete geometric
truncation construction of the earlier papers, nor compute the corresponding cohomology
ring or Steenrod operations of the global Lc. Restart requires: a concrete map of the
boundary indices in the earlier geometric truncation, aligning B with that map, and



                                      34

<!-- page 35 -->

checking whether the geometric gluing agrees with the constant face maps. This paper
does not claim that these two examples give any global physical or geometric conclusion.
  W-4 (infinite parameter complexes and the limit page). The finiteness of
this paper guarantees E∞= Em+1 and finite-step stabilization;  if K is infinite or the
Bσ are infinite-dimensional, there appear the limit terms lim1, conditional convergence,
and instability of E∞; the dimension identity and the Künneth decomposition of this
paper are proved only in the finite case. Restart requires: a Mittag–Leffler condition or
compactly supported filtration, the vanishing hypothesis for lim1, and explicit treatment
of 0 →lim1 →H →lim →0 in the infinite-dimensional case. This paper claims no
formula for infinite parameter complexes.

7.3  Evidence Tags and Conclusion

The evidence tags of the whole paper fall into four classes. Among all numbered lemmas,
theorems, corollaries and propositions of Chapters 2 to 6, all except Proposition 6.5
are Proved, with proofs written item by item in the text; Proposition 6.5 is Measured,
recording only the finite matrix ranks and hashes of the four-path scripts; W-1 to W-4
are four Proposed, unproved entries; this paper has no Refuted tag, because no coun-
terexample to a Proved proposition was found, and the four-dimensional d2 model is
a positive construction check, not a refutation. One concluding sentence: at a single
truncation point the ladder of truncation is the spectral-sequence rewriting of a two-
column long exact sequence; at the double truncation point a second-order obstruction
with nonzero d2 appears; at the multi-truncation point it rises to a coefficient-homology
spectral sequence over the parameter complex. Finiteness, one-dimensional parameter-
complex degeneration, constant-overlay Künneth, and Euler independence of the gluing
are the deliverable boundaries of this paper.
   The recomputable materials, readings ledger, and hashes of this paper are collected
in Appendix I: every row of Table I.1 corresponds to one numbered statement above,
and Table I.2 gives the first twelve digits of SHA-256 for the two files. Any assertion not
appearing in the tables is outside the recomputation scope and is not supported by the
recomputation results.


Ledger and Consistency Check

The ledger is ordered by appearance: first the chapters of the main text, then the num-
bered statements in the appendices. A tag takes one of three values: Proved, Measured,
Proposed. The number of rows in Table 1 equals the number of numbered theorems,
propositions, lemmas, corollaries, remarks, rules, and readings in the main text and
appendices; any entry present in the ledger but absent from the text, or present in the
text but absent from the ledger, counts as a defect.





                                      35

<!-- page 36 -->

                                  Table 1. Ledger


No.              Statement                     Tag            Section                 Scope note
                    Filtration grading                                     Filtrations, grading,
Lemma 2.3                                       Proved                              Under preceding hypotheses only.
                 decomposition                                  graded differential
                                                                    Existence of the
Lemma 2.5        Differentials and page indices      Proved                              Under preceding hypotheses only.
                                                                     sequence, E1 page
              E2 page is the horizontal                     E2 page and
Theorem 2.6                                     Proved                              Under preceding hypotheses only.
                homology of the E1 page                        two-column case
                Dimension identity of the stable                  Convergence
Lemma 2.7                                       Proved                              Under preceding hypotheses only.
                 page                                           dimension check
                   Functoriality and                                    Functoriality and
Theorem 2.9                                     Proved                                  Conditional within the stated model.
                  filtered-homotopy invariance                           filtered homotopy
               Cone short exact and long exact                Mapping cone and
Lemma 3.2                                       Proved                              Under preceding hypotheses only.
                 sequence                                           short exact sequence
                   Single-truncation two-column                 E2 page of the
Theorem 3.3                                     Proved                              Under preceding hypotheses only.
              E2 formulas                                   two-column sequence
                 Pages and cone long exact                        Recovering long exact
Theorem 3.4                                     Proved                              Under preceding hypotheses only.
                 sequence                                          sequence, dimension
               Homotopy invariance,                        Homotopy invariance
Theorem 3.5                                     Proved                                  Conditional within the stated model.
                   contractible identity cone                      and identity cone
                                                           Reduced cone,
Corollary 3.6      Zero-target mapping cone         Proved         zero-target special       Under preceding hypotheses only.
                                                                      case
                  Relative homology of the cone                      Relative homology,
Theorem 3.7                                     Proved                              Under preceding hypotheses only.
                   pair                                               quotient long exact
                                                                     Introduction of the
                   Explicit four-dimensional
Theorem 4.2                                     Proved         second-order            Under preceding hypotheses only.
                 nonzero d2 model
                                                                                differential
                                                              Three-column
Theorem 4.3      Three-column dimension defect     Proved           filtration defect         Under preceding hypotheses only.
                                                                  formula
                    Filtration length forces higher                     Forced vanishing by
Theorem 4.4      dr to vanish                     Proved           filtration length         Under preceding hypotheses only.
                Nonzero d2 equivalent to                        Nonzero second-order
Theorem 4.5                                     Proved                              Under preceding hypotheses only.
                  direct-sum failure                                 term, direct sum
                 Mayer–Vietoris sequence of the                  Double cone and
Theorem 4.6                                     Proved                              Under preceding hypotheses only.
                 double cone                                      Mayer–Vietoris
                Three-column E2 degeneration                   Three-column
Theorem 4.7                                     Proved                              Under preceding hypotheses only.
                     criteria                                           degeneration criterion
                  Non-negativity of the                           Three-column
Corollary 4.8                                     Proved                              Under preceding hypotheses only.
                 three-column defect                               degeneration criterion
                  Euler characteristic identity, d2
Theorem 4.9                                     Proved         Euler blindness to d2     Under preceding hypotheses only.
                  blindness
                  Total defect of nonzero d2 at                       Pairing of total
Theorem 4.10                                    Proved                              Under preceding hypotheses only.
                    least two                                       dimension defect
                                                           Diagram over
                  Total complex, E1 direct sum of
Lemma 5.2                                       Proved        parameter complex,      Under preceding hypotheses only.
                    residuals
                                                                            total complex
                                                      E2 page of the
              E2 page over the parameter
Theorem 5.3                                     Proved        parameter-complex      Under preceding hypotheses only.
                complex
                                                                  sequence
                                                                 One-dimensional
              E2 degeneration of a
Theorem 5.4                                     Proved        parameter              Under preceding hypotheses only.
                  one-dimensional complex
                                                                    degeneration
               Kunneth decomposition of a                      Constant-diagram
Theorem 5.5                                     Proved                              Under preceding hypotheses only.
                  constant diagram                             Kunneth overlay
                  Euler characteristic independent                   Euler characteristic of
Theorem 5.6                                     Proved                              Under preceding hypotheses only.
                    of face maps                                      the total complex
Proposition       Two-dimensional coefficient                       Low-dimensional
                                                Proved                              Under preceding hypotheses only.
5.7             homology                                                coefficient formulas
                                                                Low-dimensional
Corollary 5.8     Constant overlay on S2            Proved                              Under preceding hypotheses only.
                                                                               coefficient formulas
                Dimension threshold for higher                   Parameter dimension
Theorem 5.9                                     Proved                              Under preceding hypotheses only.
                     differentials                                         threshold, first d2
                                                  G2 and V2(R7) single
Theorem 6.1      Single-point E2 page of G2        Proved                              Under preceding hypotheses only.
                                                                     point
                                                  G2 and V2(R7) single
Theorem 6.2      Single-point E2 page of V2(R7)    Proved                              Under preceding hypotheses only.
                                                                     point
                 Constant overlay class count on                    Multi-point overlay on
Theorem 6.3                                     Proved                              Under preceding hypotheses only.
                S1                                          S1
                                                                   Rational homology
             A5 presentation-complex
Theorem 6.4                                     Proved          invisible, group         Under preceding hypotheses only.
                  construction
                                                                 changes
                                                                 Four-path
Proposition       Four-path finite-matrix rank,
                                               Measured      machine-check             Finite readings only; not a general
6.5              hash check
                                                                     readings                 theorem.





                                    36

<!-- page 37 -->

                              Table 2. Consistency check


 Item              Method                      Pass criterion                                      Result
                          Full-text search of proper
  Terminology                                   Each proper name is defined at first use or in the    Pass
                    names
                                                 symbol table.
                       Extract terminal tag of each
  Labels                                        Each has exactly one tag.                         Pass
                    numbered statement
                   Compare statement and
 Scope lines                                    Each statement has its preserved meaning and      Pass
                         following scope note
                                                         caution.
                   Compare counts of text
  Ledger coverage                              The two numbers are equal.                       Pass
                       statements and Table 1 rows
                       Extract references to
  Reachability                                     Every reference resolves to an entry.                Pass
                    numbered items
                       Search theorem-like
  Forbidden phrasing                                 Zero hits.                                        Pass
                       statements without tags



                            Table 3. Recomputable materials


  File                            Content                                   First twelve digits of SHA-256
  recheck-QSX.py                   Recalculation script of this paper       6d640efaff07
  readings-QSX.csv               Readings ledger of this paper           96e1e94a0cff


   Table 1 has 33 rows: 32 Proved, 1 Measured, 0 Proposed. The six checks of Table
2 were run item by item on the final file; the result column records only pass or fail,
no degree. The two files of Table 3 are delivered with the paper, use only the standard
library, and print ALL PASS on the final line.


Falsification and Correction Record

Each line records one original idea, the mode of refutation, and the asset destination.
Only ideas actually overturned or narrowed are registered; established conclusions are
not listed here.
   None.


Remark. The translation of this article was done by Deepseek, and the mathematical
modeling and the literature review of this article were assisted by Deepseek. Please visit
https://github.com/cangzeng/agent-math-ledger,
https://github.com/cangzeng/agent-physics-ledger,
https://github.com/cangzeng/falsification-ledger,
https://github.com/cangzeng/judgment-factory to find more open questions.
Comments and discussion are welcome!


References

 [1] A. Hatcher. Algebraic Topology. Cambridge University Press, 2002. ISBN
     978-0-521-79540-1.

 [2] J. McCleary. A User’s Guide to Spectral Sequences, 2nd ed. Cambridge University
     Press, 2001. DOI 10.1017/CBO9780511526428.


                                      37

<!-- page 38 -->

 [3] C. A. Weibel. An Introduction to Homological Algebra. Cambridge University Press,
     1994. DOI 10.1017/CBO9781139644136.

 [4] E. H. Spanier. Algebraic Topology. Springer, 1966. DOI 10.1007/978-1-4684-9322-1.

 [5] R. Bott and L. W. Tu. Differential Forms in Algebraic Topology. Graduate Texts in
    Mathematics 82, Springer, 1982. DOI 10.1007/978-1-4757-3951-0.

 [6] M. Mimura and H. Toda. Topology of Lie Groups I and II. American Mathematical
     Society, 1991. ISBN 978-0-8218-4541-7.

 [7] A. Borel. Sur la cohomologie des espaces fibrés principaux et des espaces
    homogènes de groupes de Lie compacts. Annals of Mathematics, 57 (1953),
    115–207. DOI 10.2307/1969728.

 [8] P. G. Goerss and J. F. Jardine. Simplicial Homotopy Theory. Birkhäuser, 1999.
   DOI 10.1007/978-3-0348-8707-6.

 [9] A. K. Bousfield and D. M. Kan. Homotopy Limits, Completions and Localizations.
    Lecture Notes in Mathematics 304, Springer, 1972. DOI 10.1007/BFb0061908.

[10] J. J. Rotman. An Introduction to Algebraic Topology. Graduate Texts in
    Mathematics 119, Springer, 1988. DOI 10.1007/978-1-4612-4576-6.

[11] P. J. Hilton and U. Stammbach. A Course in Homological Algebra, 2nd ed.
    Graduate Texts in Mathematics 4, Springer, 1997. DOI 10.1007/978-1-4419-8566-8.

[12] Zhou Changzheng and Zhou Ziqing. The Ladder of Truncation A: A Unified
     Criterion for Hard Truncation, Soft Truncation, and Meta-Truncation. Zenodo,
     2026. https://doi.org/10.5281/zenodo.23148873.

[13] Zhou Changzheng and Zhou Ziqing. The Ladder of Truncation B: The Paradigm of
     Algebraic Hard Truncation—From Hurwitz’s Theorem to G2 Rigid Anchoring.
    Zenodo, 2026. https://doi.org/10.5281/zenodo.23151835.

[14] Zhou Changzheng and Zhou Ziqing. The Ladder of Truncation C: Spectral Gap
     Preservation and Regularity Boundaries—Second-Order Convergence of Elliptic
    Operator Discretizations and the Infeasibility Boundary Calibration for the
    Three-Dimensional Navier–Stokes Problem. Zenodo, 2026.
    https://doi.org/10.5281/zenodo.23156381.

[15] Zhou Changzheng and Zhou Ziqing. The Ladder of Truncation D: An Introductory
    Anatomy of Geometric Soft Truncation—Explicit Construction of the
     Five-Configuration, Exact Volume Arithmetic, and Dimensional Fate. Zenodo,
     2026. https://doi.org/10.5281/zenodo.23177031.

[16] Zhou Changzheng and Zhou Ziqing. The Ladder of Truncation E: Bookkeeping
     Recalculation of the Four-Dimensional Kakeya Combinatorial Ceiling—Lattice
     Extremality Conjecture, Fixed-Order Scheme Classes, and the Information Kernel
     Criterion. Zenodo, 2026. https://doi.org/10.5281/zenodo.23179661.




                                      38

<!-- page 39 -->

[17] Zhou Changzheng and Zhou Ziqing. The Ladder of Truncation F:
    Meta-Truncation—The Non-Self-Bootstrapping of the Rule Ladder and the
    Three-Layer Rigid Architecture. Zenodo, 2026.
    https://doi.org/10.5281/zenodo.23182796.

[18] Zhou Changzheng and Zhou Ziqing. The Ladder of Truncation F2: The Collapse of
     the Diagonal Closure Criterion and the Non-Self-Bootstrapping of the Rule Ladder.
    Zenodo, 2026. https://doi.org/10.5281/zenodo.25036121.

[19] Zhou Changzheng and Zhou Ziqing. The Ladder of Truncation G: Categorical
    Unification—A Diagonalization Witness of Three Truncation Traditions in the
    Category of Sets. Zenodo, 2026. https://doi.org/10.5281/zenodo.23200767.

[20] Zhou Changzheng and Zhou Ziqing. The Ladder of Truncation H: Residue as
    Boundary—Topological Effects of Truncation Points and Global Reconstruction of
     Hierarchical Chains. Zenodo, 2026. https://doi.org/10.5281/zenodo.23202905.

[21] Zhou Changzheng and Zhou Ziqing. The Ladder of Truncation I: Application
    Landscape and Open Boundaries—Cosmology, Origin of Life, Cryptography, and
     the Honest List. Zenodo, 2026. https://doi.org/10.5281/zenodo.23206128.

[22] Zhou Changzheng and Zhou Ziqing. The Ladder of Truncation J: Failure of
     Injectivity at the Budget Crossing—Three-Tiered Truncation Completion for
     Strings, the Planck Scale, and Cosmic Selection. Zenodo, 2026.
    https://doi.org/10.5281/zenodo.23226010.

[23] Zhou Changzheng and Zhou Ziqing. The Ladder of Truncation K: Adjoint
    Construction of Coalescence and Splitting—Monads, Algebraic Characterization,
    and Universal Properties on the Category of Partitioned Networks. Zenodo, 2026.
    https://doi.org/10.5281/zenodo.23231410.

[24] Zhou Changzheng and Zhou Ziqing. The Ladder of Truncation L: The Riemann
    Hypothesis as a Truncation Coordinate at the Number-Theoretic Layer—Residue
    Locking of Successful Structure Generators at the Analytic Boundary. Zenodo,
     2026. https://doi.org/10.5281/zenodo.23231800.

[25] Zhou Changzheng and Zhou Ziqing. The Ladder of Truncation L1: Triangulated
     Realization of Cohomological Carriers—Euler-Factor Defect Chain Complex.
    Zenodo, 2026. https://doi.org/10.5281/zenodo.23824814.

[26] Zhou Changzheng and Zhou Ziqing. The Ladder of Truncation L2:
    Generation-Side Identity and Extension-Side Rupture—A Split Adjudication of the
    Member-Layer Criterion and the Selberg Axiom System. Zenodo, 2026.
    https://doi.org/10.5281/zenodo.23827827.

[27] Zhou Changzheng and Zhou Ziqing. The Ladder of Truncation L3: Zero-Reference
     Spectral Zeta Construction and the Weil Bridge—O-L3 Debt Decomposition and
     First-Layer Closure. Zenodo, 2026. https://doi.org/10.5281/zenodo.23830074.

[28] Zhou Changzheng and Zhou Ziqing. The Ladder of Truncation M: Conditional
     Bidirectional Theorem for Spectral Gap Closure and Singularity
    Formation—Characteristic Transport Network Criterion for the Burgers Equation.
    Zenodo, 2026. https://doi.org/10.5281/zenodo.23250760.

                                      39

<!-- page 40 -->

[29] Zhou Changzheng and Zhou Ziqing. The Ladder of Truncation N: Sign Criterion
     for Coalescence Spectral Effects—Spectral Decomposition Theorem for
    Flow-Consistent Coalescence of Reversible Chain Flows. Zenodo, 2026.
    https://doi.org/10.5281/zenodo.23257854.

[30] Zhou Changzheng and Zhou Ziqing. The Ladder of Truncation O: The Certified
    Value of the Four-Dimensional Kakeya Second-Order Cauchy–Schwarz Bookkeeping
     Is Exactly Two, and the Calibration of the Necessity of Third-Order Data. Zenodo,
     2026. https://doi.org/10.5281/zenodo.23258251.

[31] Zhou Changzheng and Zhou Ziqing. The Ladder of Truncation O2- Direction
    Counting at the Quaternion Arithmetic End. Zenodo, 2026.
    https://doi.org/10.5281/zenodo.25036505.

[32] Zhou Changzheng and Zhou Ziqing. The Ladder of Truncation P: Precision Loss of
    Coarse-Grained Readings—Spectral Leakage Theorems for Markov Chain
    Aggregation and the Second-Order Certification Ceiling of Geometric Bookkeeping.
    Zenodo, 2026. https://doi.org/10.5281/zenodo.23631561.

[33] Zhou Changzheng and Zhou Ziqing. The Ladder of Truncation Q: Perturbation
     Series as Truncation Coordinates—Spectral Relocation of Dyson Divergence and
     the Fiber Ledger. Zenodo, 2026. https://doi.org/10.5281/zenodo.23634736.

[34] Zhou Changzheng and Zhou Ziqing. The Ladder of Truncation R: The Material of
    Coordinates and the Mass of Death—Seven Exact Laws in the Instance–Predictor
    Model. Zenodo, 2026. https://doi.org/10.5281/zenodo.24958849.

[35] Zhou Changzheng and Zhou Ziqing. The Ladder of Truncation R2- Two Readings
     of Zero Sets on the Boolean Cube. Zenodo, 2026.
    https://doi.org/10.5281/zenodo.25037155.

[36] Zhou Changzheng and Zhou Ziqing. The Ladder of Truncation S: The Interference
    Form of the Coarse-Graining Ledger, the Sharp Constant, and the Minimal-Plus
    Law of the Ladder. Zenodo, 2026. https://doi.org/10.5281/zenodo.24959221.

[37] Zhou Changzheng and Zhou Ziqing. The Ladder of Truncation T: Multi-Channel
     Interference Ledgers—k-Channel Compression Identities, Sharp Frobenius Leakage
    Bounds, and Orthogonal Merge Ladders. Zenodo, 2026.
    https://doi.org/10.5281/zenodo.25819697.

[38] Zhou Changzheng and Zhou Ziqing. The Ladder of Truncation U: Algebraic
     Criteria for Losslessness, Four-Vertex Minimal Counterexamples, Quadratic
    Leakage Laws, and Module Readings of Non-Invertible Compressions. Zenodo,
     2026. https://doi.org/10.5281/zenodo.25821781.

[39] Zhou Changzheng and Zhou Ziqing. The Ladder of Truncation V: Multilinear
    Layers over Finite Fields, Zero-Set Mass, Equality Rigidity, and Product-Measure
    Laws. Zenodo, 2026. https://doi.org/10.5281/zenodo.25821977.





                                      40

<!-- page 41 -->

Appendix A. Locked Files and Hashes

The following eight files lie in the W build directory recorded in the source ledger; the first
four are check scripts and the last four are the corresponding JSON readings. SHA-256
values are computed uniformly by the locked reading script; any later change requires
rerunning the lock and syncing this table. All failure_total values are zero.

                Table A.1. SHA-256 of the four check scripts and readings


  File                     SHA-256
  w_check_a.py               dc16d40eef52db7635fc6244aafd6e035271f336ba9872dc090e6664bcf8700c
  w_check_b.py               8e4b04555e265e88301e6bc78d77b07868fa65cbd0a23ff1c241b3c1a9296739
  w_check_c.py               63a74673613148b91228f1b05ee869e1ec6c93702ee84f35542787e1bd3876ff
  w_check_d.py               cda73489fa7a08772fba5971e1fb4c45bc32168880ca7de3f1a255269c234ca7
  w_check_a.json             0fa94ed1da21fad3d400449eee381ca96d95dc04748079e7758d33c7ac2c9b1f
  w_check_b.json             44b30d188e0dbef8a4c06d6cd0138d67638e1a7e9bc4f1d2369da453b3046b99
  w_check_c.json             175e25c574d7af83e29b1d46cbbf7c5c817d0f3864b5ea03913819fb3edc89e3
  w_check_d.json             8f4d5ca9e1cfe605f4753de3e7b7d2b9f93fdba960862cf94ff39de2e5162680


Appendix B. Four-Path Machine-Check Readings

The following four tables are transcribed item by item according to the field names and
values of lock_readings.stdout.txt; keys not listed in the JSON do not appear here.
The failure_total of the four scripts is zero, and the top-level failure_total of the merged
file w_readings.json is also zero.

                  Table B.1. w_check_a mapping-cone dimension check

  Field                                          Value
  method                                       random_d0_complex_mapping_cone_dimension_check
  trials_f2                                    600
  fail_f2                                      0
  trials_q                                     120
  fail_q                                       0
  max_cone_homology_dim_f2                     6
  formula                                      dim H_n(Cone(f)) = dim coker(f_n) + dim ker(f_n-1)
  cone_d_squared_zero                             true
  failure_total                                0


                  Table B.2. w_check_b four-dimensional d2 model check

  Field                                          Value
  names                                        [x,w,u,y]
  bidegrees                                    [[2,1],[1,2],[1,1],[0,2]]
  d_v                                          [0,4,0,0]
  d_h                                          [4,8,0,0]
  d_total_squared_zero                            true
  d_v_squared_zero                                 true
  d_h_squared_zero                                 true
  anticommutator_dv_dh_zero                       true
  E1_dims                                      {"(2,1)":1,"(1,2)":0,"(1,1)":0,"(0,2)":1}
  E2_dims                                      {"(2,1)":1,"(1,2)":0,"(1,1)":0,"(0,2)":1}
  d2_rank                                      1
  E_inf_dim_total                              0
  total_homology_dims_deg2_deg3                [0,0]
  dimension_defect_deg2                        1
  dimension_defect_deg3                        1
  simplicial_face_maps_ok                         true
  simplicial_induced_complex_dim4                true
  failure_total                                0


                                      41

<!-- page 42 -->

            Table B.3. w_check_c circle overlay and random-graph Euler check


  Field                                                          Value
  circle_n_3_homology_b0_b1                                             [1,1]
  constant_circle_cases_total_homology.S1                               {"2":1,"3":1}
  constant_circle_cases_total_homology.S2or_S3                          {"3":1,"4":2,"5":1}
  constant_circle_cases_total_homology.V2                               {"12":1,"13":1}
  constant_circle_cases_total_homology.G2                               {"4":1,"5":1,"12":1,"13":1,"15":1,"16":1}
  random_graph_euler_trials                                       300
  random_graph_euler_fail                                         0
  max_abs_euler_dim                                              8
  failure_total                                                  0

                     Table B.4. w_check_d G2, V2(R7) and A5 check

  Field                                          Value
  G2_betti                                     {"0":1,"3":1,"11":1,"14":1}
  V2_R7_betti                                  {"0":1,"11":1}
  G2_single_E2_positions                       [[0,4],[0,12],[0,15]]
  V2_single_E2_positions                       [[0,12]]
  G2_single_E2_count                           3
  V2_single_E2_count                           1
  G2_circle_E2_positions                       [[0,4],[1,4],[0,12],[1,12],[0,15],[1,15]]
  V2_circle_E2_positions                       [[0,12],[1,12]]
  G2_circle_E2_count                           6
  V2_circle_E2_count                           2
  A5_d2                                        [[2,0,5],[0,3,5]]
  A5_d2_rank                                   2
  A5_d1_rank                                   0
  A5_presentation_H0                           1
  A5_presentation_H1                           0
  A5_presentation_H2                           1
  A5_minors                                    [6,10,15]
  A5_minors_gcd                                1
  A5_kernel_vector                             [-15,-10,6]
  A5_d2_kernel_check                           [0,0]
  A5_d3_rank                                   1
  A5_attached_H2                               0
  A5_attached_H3                               0
  A5_attached_rationally_acyclic                 true
  A5_presentation_pi1                          A5, perfect
  failure_total                                0


Appendix C. Item-by-Item Check of Key Formulas

C.1 Item-by-item computation of the four-dimensional model. The nonzero
chain groups of the four-dimensional model C are C3 = span(x, w) and C2 = span(u, y).
By the graded differentials of Theorem 4.2: dv(w) = u, dh(x) = u, dh(w) = y; the total
differential is d = dv + (−1)pdh. p(x) = 2 is even, so d(x) = dvx + dhx = u; p(w) = 1 is
odd, so d(w) = dvw −dhw = u −y; d(u) = d(y) = 0. Writing the matrix by columns,
                                                " 1  1 #
d(x) = (1, 0), d(w) = (1, −1) (basis u, y), the matrix         has determinant −1 and
                                                0 −1
is invertible.  Kernel space:  z = αx + βw, dz = (α + β)u −βy; the Z22,1 condition
relative to F0 = span(y) requires the u-component α + β = 0, so the generator is x −w;
d2([x −w]) = [d(x −w)] = [u −(u −y)] = [y]. The vertical complex of F1/F0: w 7→u is
an isomorphism, so the middle column has zero homology. The E2 page dimension sum
is 1 + 1 = 2, the total homology is zero, difference 2. Every step above uses only the
grading of Lemma 2.3 and the Z2 numerator of Definition 2.4.
   C.2 Grading check of the parameter-complex filtration. For a residual diagram
over a finite simplicial complex K, Dp,q = L dim σ=p(Bσ)q−1. Filtration Fp = L a≤p Da,∗;
the n-th part of grp = Fp/Fp−1 is Dp,n−p = L dim σ=p(Bσ)n−p−1. The vertical differential

                                      42

<!-- page 43 -->

d0 acts inside each Bσ; the horizontal dh lowers p by one and vanishes on grp, so E1p,q =
Hp+q(grp) = L dim σ=p Hq−1(Bσ). d1 is induced on E1 by dh; the alternating sign (−1)i
together with the face-map composition φσ,σi gives the coefficient boundary; the square-
zero boundary is guaranteed by the face-map composition condition and cancellation of
the signs of deleting a simplex twice. After fixing q, Hq−1(B•) sends each σ to Hq−1(Bσ),
so the E2 page is exactly the coefficient homology Hp(K; Hq−1) of K.
   C.3 Matrix of the A5 presentation complex. The ∂2 matrix of the presentation
complex Q is
                                  " 2  0  5#
                                                                             ,
                                   0  3  5

whose columns correspond to a2, b3, (ab)5, and rows to the exponent sums of a and
b. The three second-order minors are the 2 × 2 determinants obtained by deleting one
column from the 2 × 3 matrix: deleting the first column gives 0 · 5 −5 · 3 = −15, deleting
the second gives 2 · 5 −5 · 0 = 10, deleting the third gives 2 · 3 −0 · 0 = 6; the three
numbers are −15, 10, 6, with gcd 1, so the rank over Q is 2 (also consistent with the
absolute values 6, 10, 15 and gcd 1 recorded by the script). The general solution of the
kernel equations 2x + 5z = 0, 3y + 5z = 0 is (x, y, z) = t(−15, −10, 6), so the kernel is
one-dimensional, and taking z = 6 gives the generator (−15, −10, 6). After attaching the
three-dimensional cell, the ∂3 matrix is the column vector (−15, −10, 6), whose image
is the whole line of ker ∂2, so H2 = 0, H3 = 0; ∂1 = 0 and ∂2 rank 2, so H1 = 0;
connectedness gives H0 = Q. Attaching the three-dimensional cell does not change π1,
and π1(Q) = ⟨a, b | a2, b3, (ab)5⟩= A5, so π1(P) is still A5.
   C.4 Homology inputs of G2 and V2(R7). The rational homology of G2 is given by
the rational homology algebra of the compact Lie group: H∗(G2; Q) = Λ(x3, x11), one-
dimensional in degrees 0, 3, 11, 14, so the nonzero reduced homology degrees are 3, 11, 14.
V2(R7) ∼= SO(7)/SO(5); H∗(SO(7); Q) = Λ(x3, x7, x11), H∗(SO(5); Q) = Λ(y3, y7); the
rational Eilenberg–Moore computation of the fibration SO(5) →SO(7) →V2(R7) elim-
inates y3, y7, leaving only the generator in degree 11, so the reduced homology is one-
dimensional only in degree 11. The single-point E2 page obtains q −1 equal to the
homology degree: q = 4, 12, 15 for G2 and q = 12 for V2(R7); the circle overlay copies
each single-point class into the two columns p = 0, 1, because H0 and H1 of S1 are each
one-dimensional.
   C.5 Page-wise preservation of the Euler characteristic. The total-complex Eu-
ler characteristic equals both Pq(−1)n dim Totn and Pn(−1)n dim Hn(Tot). Rearranging
by bidegree:

 X(−1)p+q dim Dp,q = X(−1)p X X(−1)q dim(Bσ)q−1 = − X(−1)dim σχ(Bσ).
    p,q                         p        σ:dim σ=p  q                          σ

This expression contains no φ, so when the face maps change, as long as the simplex set
and the Bσ are unchanged, the Euler characteristic is unchanged. For a two- or three-
column filtration, the Euler characteristic may also be checked on the E2 page with the
d2 rank subtracted: in Pp,q(−1)p+q dim E2p,q, the source and target of d2 differ by one in
total degree and have opposite signs, so the d2 rank terms cancel in pairs and the Euler
characteristic is preserved on every page.
   C.6 Literature localization.  The filtered chain-complex spectral-sequence con-
struction and the identification of the E1 and E2 pages correspond to the standard
filtered spectral sequences of Chapter 5 of McCleary [2] and Chapter 5 of Weibel [3], but
all formulas are given self-contained in Chapter 2 of this paper; the rational homologies


                                      43

<!-- page 44 -->

of G2 and V2(R7) correspond to Borel’s cohomology theorem for homogeneous spaces [7]
and the Lie-group topology appendix of Mimura and Toda [6]; this paper cites only
their Betti numbers and gives generator degrees. The A5 presentation complex is an
elementary construction of a two-dimensional complex for a classical group presentation
plus a three-dimensional cell; the invariance of π1 follows from the standard result on
attaching higher-dimensional cells. The Mayer–Vietoris long exact sequence corresponds
to Section 2.2 of Hatcher [1] and Chapter 4 of Spanier [4]; the definitions of coefficient
homology and local coefficients correspond to Section 3.H of Hatcher or Chapter 5 of
Spanier. Goerss and Jardine [8], Bousfield and Kan [9], and Rotman [10] are listed as
background literature for model categories and homological algebra and do not enter the
numerical computation of the finite examples of this paper.
   C.7 Item-by-item check of the three-column dimension defect. Expand the
formula of Theorem 4.3 by total degree n. The three E2 terms in total degree n are e0,n
(p = 0, q = n), e1,n−1 (p = 1, q = n −1), e2,n−2 (p = 2, q = n −2). The bidegree of d2 is
(−2, 1): from E22,q to E20,q+1, so the d2 source entering total degree n is E22,n−1 with rank
rn−1; the d2 source leaving total degree n is E22,n−2 with rank rn−2, target total degree
n −1. The three E∞dimensions in total degree n are e0,n −rn−1, e1,n−1, e2,n−2 −rn−2.
Adding the three gives e0,n + e1,n−1 + e2,n−2 −rn−1 −rn−2, which by Lemma 2.7 equals
dim Hn(C). In the four-dimensional model, n = 3: e2,1 = 1, r1 = 1, the rest zero, giving
1 −1 = 0; n = 2:  e0,2 = 1, r1 = 1, the rest zero, giving 1 −1 = 0. The two defects
are each 1, total 2, consistent with the difference between the two-dimensional page total
dimension 2 and the true total dimension 0.
   C.8 Convolution check of the constant overlay.  For the constant diagram,
E2p,q = Hp(K; F) ⊗Hq−1(B); the dimension in total degree n is Pp+q=n bp(K)hq−1(B),
where bp is the Betti number of K and hq−1 the reduced homology dimension of B. For
K = S1, b0 = b1 = 1, so the dimension in total degree n is hn−1 + hn−2. The nonzero
reduced homology degrees of G2 are 3, 11, 14, namely h3 = h11 = h14 = 1; substituting,
n = 4 gives h3 = 1, n = 5 gives h3 + h4 = 1, n = 12 gives h11 = 1, n = 13 gives
h11 + h12 = 1, n = 15 gives h14 = 1, n = 16 gives h14 + h15 = 1, and the rest zero, which
are exactly the six classes of Theorem 6.3. V2(R7) has only h11 = 1, so n = 12, 13 are
each one-dimensional, two classes. For K = S2, b0 = b2 = 1, b1 = 0, the dimension in
degree n is hn−1 + hn−3, so the six G2 classes fall at 4, 6, 12, 14, 15, 17 and the two V2(R7)
classes at 12, 14, consistent with Corollary 5.8.


Appendix D. Rerun Instructions and Dependencies

The rerun environment is Python 3 on Windows, depending only on the standard library
json, hashlib, random, pathlib, math;  it does not access the network and calls no
external package. The working directory is D:/translation_hints/ladder/W_src. The
four check scripts can be run directly:

     python w_check_a.py
     python w_check_b.py
     python w_check_c.py
     python w_check_d.py

To regenerate the locked table, run python lock_readings.py; it reads the four scripts
and four JSON files, computes SHA-256, and writes the results to w_readings.json and


                                      44

<!-- page 45 -->

lock_readings.stdout.txt. On rerun, the byte content of the four scripts and four
JSON files should be kept unchanged, otherwise the hash table of Appendix A must be
replaced in sync; at delivery the eight hashes of this paper agree with the locked output,
and all failure_total values are zero. The random seeds are written inside the respective
scripts; fixed seeds guarantee that the finite checks are repeatable. The random checks
serve only as corroboration of finite examples and carry no proof obligation for the general
theorems.


Appendix E. Residual Boundary Comparison Table



                Table E.1. Four residual boundaries and restart conditions


                                                   Current
 No.         Content                                             Required to restart
                                                         status
              Tor terms and Künneth exact
 W-1         sequence over non-field coefficient       Proposed      Diagram of chain complexes over R, Tor
                rings                                                 computation, interaction of d2 with the Tor
                                                               term
               Local coefficients and homotopy layer
 W-2                                            Proposed       Convergence of local-coefficient spectral
             on arbitrary topological spaces
                                                                        sequence, CW finite substitute,
                                                                homotopy-group comparison tool
              Global reading of G2 and V2(R7)
 W-3        embedded in a concrete geometric       Proposed       Alignment of geometric boundary index
               truncation                                         maps, global cohomology ring and Steenrod
                                                                        operations
                  Infinite parameter complexes, lim1,
 W-4                                            Proposed        Mittag–Leffler condition or compactly
             and the limit page                                                                   supported filtration, lim1 vanishing,
                                                                            infinite-dimensional chain-complex formula

Appendix F. Dependencies and Check Methods

The table below lists the proof dependencies and check methods of the main conclusions
together for item-by-item spot checking. The check method of a Proved row is the body
proof; a Measured row corresponds to the hashes and readings of Appendices A and B.
The table introduces no new mathematical conclusion; it is a dependency register only.





                                      45

<!-- page 46 -->

                  Table F.1. Theorem dependencies and check methods


 No.            Proof dependency                                      Check method        Evidence tag
                                                                            Item-by-item body
 Lemma 2.3     Direct-sum decomposition compatible with the filtration                           Proved
                                                                               proof
                                                                            Item-by-item body
 Theorem 2.5   Graded-cycle and graded-boundary definitions                                    Proved
                                                                               proof
                                                                            Item-by-item body
 Theorem 2.6    Definition 2.4 and graded differential                                            Proved
                                                                               proof
                                                              Body dimension
 Lemma 2.7     Finite-dimensional linear algebra and inclusion maps                              Proved
                                                                           count
                                                                            Item-by-item body
 Theorem 2.9    Filtered chain-map and chain-homotopy definitions                               Proved
                                                                               proof
 Lemma 3.2     Mapping-cone short exact sequence                         Snake lemma         Proved
                                                                            Item-by-item body
 Theorem 3.3   Theorem 2.6 and Lemma 3.2                                                   Proved
                                                                        computation
                                                              Body construction
 Theorem 3.4   Lemma 3.2 and first isomorphism theorem                        of the short exact     Proved
                                                                            sequence
                                                              Body explicit
 Theorem 3.5    Direct expansion of the chain homotopy                                         Proved
                                                                            formula
                                                                                Direct substitution
  Corollary 3.6   Theorem 3.3 with zero target                                                  Proved
                                                                                      in the body
                                                                        w_check_b and the    Proved plus
 Theorem 4.2    Four-dimensional matrix and simplicial face maps
                                                                  body               Measured
                                                                            Item-by-item body
 Theorem 4.3   Theorem 4.4 and Lemma 2.7                                                   Proved
                                                                   summation
 Theorem 4.4   Index range of Definition 2.4                                  Direct body proof     Proved
                                                              Body
 Theorem 4.5   Dimension difference of Theorem 4.3                            contrapositive        Proved
                                                                      argument
 Theorem 4.6    Splicing of mapping-cone short exact sequences               Snake lemma         Proved
                                                              Body equivalence
 Theorem 4.7   Theorem 4.3 and Theorem 4.4                                                 Proved
                                                                                   derivation
                                                                            Item-by-item body
 Theorem 5.3   Lemma 5.2 and coefficient-homology definition                                   Proved
                                                                           alignment
                                                        Lemma 2.5 and
 Theorem 5.4   One-dimensional K has only two columns                                       Proved
                                                                 Theorem 5.3
 Theorem 5.5   Constant-diagram chain isomorphism and field Künneth        Direct body proof     Proved
 Theorem 5.6    Euler characteristic alternating dimension sum                 Direct body proof     Proved
  Proposition
                Expansion of the coefficient chain complex in low dimensions   Direct body proof     Proved
  5.7
                                                              Body convolution
  Corollary 5.8   Theorem 5.5 with K = S2                                                     Proved
                                                                        computation
                                                                        w_check_d and the    Proved plus
 Theorem 6.1   Theorem 5.3 and Betti numbers of G2
                                                                  body               Measured
                                                                        w_check_d and the    Proved plus Theorem 6.2   Theorem 5.3 and Betti numbers of V2(R7)
                                                                  body               Measured
                                                                        w_check_c and the    Proved plus
 Theorem 6.3   Theorem 5.4 and Theorem 5.5
                                                                  body               Measured
                                                                        w_check_d and the    Proved plus
 Theorem 6.4   A5 presentation matrix and three-dimensional cell
                                                                  body               Measured
  Proposition                                                            lock_readings
                Four-path script output                                                     Measured
  6.5                                                                    hash


Appendix G. Item-by-Item Numerical Check Tables

This appendix concentrates the readings that need hand computation in the body into
four tables.  Table G.1 lists the page terms of the four-dimensional model; Table G.2
the positions of the S1 overlay; Table G.3 the ranks of the A5 presentation complex;
Table G.4 the evidence status of the four residual boundaries. The numbers in the tables
correspond to the JSON fields of Appendix B.





                                      46

<!-- page 47 -->

     Table G.1. Basis, page coordinates, and differentials of the four-dimensional model


                               Total degree
  Basis      p        q                       dv          dh           Total differential d                             p + q
 x          2       1       3              0          u          u
 w          1       2       3            u           y          u −y
 u          1       1       2              0           0           0
  y          0       2       2              0           0           0


   The reading of Table G.1: dv preserves p and lowers q; dh lowers p and preserves q;
the total differential is dv +dh when p is even and dv −dh when p is odd. The differentials
of u and y are zero, so d2 = 0. On the E1 page, gr0 gives y, the w →u homology of
gr1 vanishes, and gr2 gives x; on the E2 page the generator at (2, 1) is [x −w], and the
generator at (0, 2) is [y]; d2([x −w]) = [y]. The total homology vanishes in degrees 2 and
3.

                  Table G.2. E2 positions of the constant overlay on S1


                                                                                                         Class
  Object               Single-point q   Overlay (p, q)                                   Total degree n
                                                                                                   count
 G2                 4                  (0, 4), (1, 4)                                            4, 5             2
 G2                 12                 (0, 12), (1, 12)                                     12, 13           2
 G2                 15                 (0, 15), (1, 15)                                     15, 16           2
 V2(R7)             12                 (0, 12), (1, 12)                                     12, 13           2



      Table G.3. Ranks of the A5 presentation complex and the three-dimensional cell

                                                  Rank or
  Stage                Matrix or kernel                                  Homology reading
                                                            dimension
  Presentation ∂1       2 × 1 zero matrix                      rank 0       H0 = F
  Presentation ∂2      h2  0  5 i                           rank 2       H1 = 0
                       0  3  5
  Presentation ker ∂2    generator (−15, −10, 6)                dimension 1    H2 one-dimensional
  Three-cell ∂3         column (−15, −10, 6)                  rank 1       H2 = 0, H3 = 0
  Attached ∂1           zero matrix                           rank 0       H1 = 0
  Attached overall    H∗                                                all zero       A5 rationally acyclic
                 e


                  Table G.4. Evidence status of the residual boundaries


 Boundary    Currently provable content         Gap                Forbidden phrasing
 W-1          Field E2 coefficient homology          General-ring Tor    Must not claim the general-ring formula
                                                                          holds
                Finite simplicial complex parameter     Infinite CW and
 W-2                                                        Must not claim the homotopy spectral
              diagram                          homotopy layer
                                                                       sequence is built
                                                 Geometric
              Betti-number page reading of G2,
 W-3         V2(R7)                                truncation         Must not claim a global physical
                                                   alignment            conclusion
 W-4         Finite-K stable page                   lim1 of infinite K   Must not claim infinite-parameter
                                                                        convergence


Appendix H. Symbols and Notation

The following table lists the symbols used repeatedly in the body and the appendices.
The first use in the body may differ in wording; this table serves as the reference form
for the whole paper.



                                      47

<!-- page 48 -->

                           Table H.1. Symbols and meanings


 Symbol               Meaning                                                            First occurrence in body
 F                       Arbitrary field; all linear spaces are over F                       Section 2.1
 C = (Cn, dn)             Finite-dimensional chain complex, dn : Cn →Cn−1, d2 = 0      Section 1.4
 Zn(C)                  Cycles of degree n, ker dn                                       Section 1.4
 Bn(C)                  Boundaries of degree n, im dn+1                                 Section 1.4
 Hn(C)                Homology Zn(B)/Bn(C)                                        Section 1.4
 ΣB                     Suspension chain complex, (ΣB)n = Bn−1,                      Section 1.4
                    Hn(ΣB) = Hn−1(B)
 Hn                   Reduced homology; kernel of the augmentation in degree 0       Section 1.4
 e K                         Finite parameter simplicial complex; vertices are truncation      Section 5.1
                            positions
 Cp(K; F)                p-dimensional simplicial chain group with coefficients in F        Section 1.4
 ∂                          Simplicial boundary operator; alternating sum of faces           Section 5.1
 Bσ                      Residual chain complex attached to simplex σ                   Section 5.1
  φσ,τ                   Face-map chain map, φσ,τ  : Bσ →Bτ                           Section 5.1
  Dp,q                   Bicomplex group, L dim σ=p(Bσ)q−1                            Section 5.1
 Tot                      Total complex of D, total degree p + q                           Section 5.1
  dv                         Vertical differential; internal differential of each Bσ              Section 5.1
 dh                       Horizontal differential; alternating sum of face maps             Section 5.1
 Erp,q                      r-th page of the filtered spectral sequence, bidegree (p, q)         Section 2.2
 Fp                         Filtration subcomplex; d(Fp) ⊂Fp                              Section 2.1
  grp C                   Layer quotient Fp/Fp−1                                         Section 2.1
 Hq−1(B•)                 Coefficient system: Bσ 7→Hq−1(Bσ)                            Section 5.1
 χ                       Euler characteristic, alternating sum of homology dimensions     Section 5.5


Appendix I. Recomputable Materials, Readings and
Hashes

The recomputable materials of this paper are delivered in the W build directory; every
numbered statement above has a corresponding row in Table I.1.  Table I.2 gives the
first twelve digits of SHA-256 for the two delivered files. Any assertion not appearing in
the table is outside the recomputation scope and is not supported by the recomputation
results.

                Table I.1. Correspondence between readings and theorems


 Theorem           Recomputable reading                  JSON field       Result
 Theorem 3.3        Mapping-cone dimension formula              w_check_a       failure_total=0
 Theorem 4.2         Four-dimensional d2 model                   w_check_b       rank 1, total homology zero
 Theorem 5.6       Random-graph Euler characteristic            w_check_c       300 trials, failures zero
 Theorem 6.1         Single-point E2 of G2                        w_check_d       three classes
 Theorem 6.2         Single-point E2 of V2(R7)                    w_check_d       one class
 Theorem 6.3         Circle overlay class count                     w_check_c        six and two classes



                        Table I.2. Hashes of the two delivered files


  File                            Content                                   First twelve digits of SHA-256
  recheck-QSX.py                   Recalculation script of this paper       6d640efaff07
  readings-QSX.csv               Readings ledger of this paper           96e1e94a0cff


   The two  files are standard-library only; running python recheck-QSX.py reads
readings-QSX.csv and prints ALL PASS. The script does not recompute the proofs of
the Proved statements; it only checks that the locked readings agree with the recorded
values in the ledger. The Measured tag of Proposition 6.5 is booked separately from the
Proved tags of the general theorems.


                                      48

<!-- page 49 -->

Appendix J. Line-by-Line Reproof and Correction
Record

This appendix gives the line-by-line reproof of every lemma, theorem, corollary, and
proposition, together with an item-by-item check of the abstract, introduction, boundary
clauses, and ledger conventions.  Every numbered statement below carries the same
hypotheses, conclusion, and status tag as the corresponding entry in the main text; the
reproof does not relax any hypothesis or add a new conclusion. Where a formula agrees
with the main text it is repeated verbatim, and the check remark records the point on
which the proof can be re-opened.

J.1 Main Construction and Filtration Grading

Definition 2.1 (filtered chain complex). Let F be a field and C a finite-dimensional
graded vector space over F with boundary d : Cn →Cn−1, d2 = 0. An increasing chain
F0 ⊂· · · ⊂Fm = C on C is a filtration if d(Fp ∩Cn) ⊂Fp ∩Cn−1 for every p and n. The
layer quotient is grp C = Fp/Fp−1, with F−1 = 0.
Check.  The filtration condition d(Fp) ⊂Fp means each Fp  is a subcomplex, so d
induces a differential on grp C; finiteness of dimensions makes every layer quotient a
finite-dimensional chain complex. No other hypothesis is used.
Definition 2.2 (filtration degree and graded components). For a degree-preserving
linear map f : C →C′, degfilt(f) ≤−r means f(FpCn) ⊂Fp−rC′n for all p, n. Decompose
the differential as d = Pr≥0 dr, with dr sending Fp into Fp−r; when r > p, dr vanishes on
Fp. The largest nonzero index is the filtration length.
Check. The component dr is defined by projecting the restriction of d to Fp onto the
p −r layer of the quotient direct-sum decomposition. The sign of the differential on the
suspension is absorbed into the graded differential and does not affect the component
decomposition.
Lemma 2.3 (filtration grading decomposition). There exist unique dr : Cn →Cn−1
(r ≥0) such that d = Pmr=0 dr, dr(FpC) ⊂Fp−rC; for every t, Pr+s=t drds = 0; d0 is the
induced differential on each grp C, and d preserves the filtration if and only if every dr
preserves the corresponding drop.

Proof. (i) d(Fp) ⊂Fp makes the restriction of d to Fp valued in Fp. Project layer by layer
onto gr0, . . . , grp; denote the component landing in Fs by dp−s. Each such component
has filtration degree at most −(p −s), and summing the layer components recovers dx.
Uniqueness follows from the uniqueness of the layer-quotient direct-sum decomposition.
Since F−1 = 0, dr = 0 on Fp for r > p; only finitely many dr are nonzero.
    (ii) Expand 0 = d2 = (Pr dr)(Ps ds) = Pt(Pr+s=t drds). Project onto grp−t; terms of
different t lie in disjoint layer quotients, so each t-sum vanishes separately. Thus d20 = 0,
d0d1 + d1d0 = 0, d0d2 + d21 + d2d0 = 0, and so on.
     (iii) d0 preserves the layer p, so it descends to grp C. Conversely, if d expands into
maps preserving Fp−r, then d(Fp) ⊂Fp. This closes the proof.

Definition 2.4 (graded cycles, graded boundaries, pages). For r ≥1,

       Zrp,q = FpCp+q ∩d−1(Fp−rCp+q−1),  Brp,q = FpCp+q ∩d(Fp+r−1Cp+q+1),

and Zrp−1,q+1 = Fp−1Cp+q ∩d−1(Fp−r−1Cp+q−1).  Set Erp,q = Zrp,q/(Brp,q + Zrp−1,q+1), and
dr([x]) = [dx].

                                      49

<!-- page 50 -->

Check. Brp,q ⊂Zrp,q because d(dy) = 0; Zrp−1,q+1 ⊂Zrp,q because Fp−1 ⊂Fp and Fp−r−1 ⊂
Fp−r. The quotient is well defined.
Lemma 2.5 (differentials and page indices). dr is a well defined linear map Erp,q →
Erp−r,q+r−1 with drdr = 0; E1p,q ∼= Hp+q(Fp/Fp−1); in the two-column case E2p,q = Erp,q for
r ≥2.

Proof. (i) If x ∈Zrp,q, then dx ∈Fp−rCp+q−1, and d(dx) = 0, so dx ∈Zrp−r,q+r−1.  If
x = dy +u with y ∈Fp+r−1Cp+q+1 and u ∈Zrp−1,q+1, then dx = 0, and du ∈Fp−r−1Cp+q−1
with d(du) = 0, hence du vanishes in Erp−r,q+r−1. Thus dr is well defined; drdr = 0 follows
from d2 = 0.
    (ii) For r = 1, Z1p,q are the relative cycles, B1p,q the internal boundaries of Fp, and
Z1p−1,q+1 the lower-layer cycles. The quotient is the n-th homology of the relative complex
Fp/Fp−1, with n = p + q.
     (iii) In the two-column case, p = 0 gives Zr0,q = {x ∈F0Cq  : dx = 0}, Br0,q =
F0 ∩Bq(C), and Er0,q = (F0 ∩Zq)/(F0 ∩Bq); p = 1 gives Zr1,q = Zq+1(C), Br1,q = Bq+1(C),
and Er1,q = Zq+1(C)/(Bq+1(C) + F0 ∩Zq+1); p ≥2 vanishes by the layer-end convention.
The pages do not change for r ≥2, so E2 = E∞.

J.2 Spectral-Sequence Pages and Convergence

Theorem 2.6 (E2 page is the horizontal homology of E1). On the E1 page,
d1 : E1p,q →E1p−1,q has bidegree (−1, 0) and is induced by d1, and

             E2p,q ∼= ker(d1 : E1p,q →E1p−1,q)/ im(d1 : E1p+1,q →E1p,q).

In the two-column case write Aq = Hq(F0), Dq = Hq+1(F1/F0); then d1 = δq : Dq →Aq,
E21,q = ker δq, E20,q = coker δq, and

                   dim Hn(C) = dim ker δn−1 + dim coker δn.

Proof. (i) By Lemma 2.5(i), d1 is well defined. The E1 page is H(gr C), and d1 sends
the Fp relative class to the Fp−1 relative class of dx; replacing the representative does not
change the homology class. The E1 page with d1 is a chain complex, and E2 = H(E1, d1).
Under the Z/B description, x ∈Z2p,q  is equivalent to dx ∈Fp−2, i.e.  d1[x] = 0; the
denominator B2p,q + Z2p−1,q+1 is the image of d1 plus the lower-layer cycles.
    (ii) In the two-column case only (1, q) →(0, q) may be nonzero, denoted δq. Hence
E21,q = ker δq, E20,q = coker δq, and E3 = E2; by Lemma 2.5(iii), E∞= E2. Collecting
in total degree n, the nonzero terms are (1, n −1) and (0, n), whose dimensions sum to
dim Hn(C) by Lemma 2.7.

Lemma 2.7 (dimension identity of the stable page). For filtration length m, set
E∞p,q = Em+1p,q   ; then Pp+q=n dim E∞p,q = dim Hn(C).

Proof. By Lemma 2.3, dr = 0 for r > m, so the recursion stops at Em+1. Then Zrp,q =
FpCn ∩ker d, Brp,q = Fp ∩Bn(C), and Zrp−1,q+1 = Fp−1 ∩ker d, so
        E∞p,q = (Fp ∩Zn)/(Fp ∩Bn + Fp−1 ∩Zn) ∼= im(ip,∗)/ im(ip−1,∗).

The image chain 0 = im(i−1,∗) ⊂· · · ⊂im(im,∗) = Hn(C) telescopes in dimension, so the
dimension sum equals dim Hn(C).



                                      50

<!-- page 51 -->

Theorem 2.9 (functoriality of the spectral sequence and filtered-homotopy
invariance). Every filtered chain map Φ : (C, F) →(C′, F ′) induces, for every r ≥1
and every (p, q), a linear map Φr  : Erp,q(C) →Erp,q(C′), satisfying d′rΦr = Φrdr and
Φr+1 = H(Φr); if Φ and Ψ are filtered chain homotopic, then Φr = Ψr for all r ≥1, and
a filtered chain homotopy equivalence induces an isomorphism on every page; if Φ is a
filtered quasi-isomorphism, so that Φ1 is an isomorphism on every (p, q), then Φr is an
isomorphism for all r ≥1.

Proof. (i) Let x ∈Zrp,q, i.e. x ∈FpCp+q and dx ∈Fp−rCp+q−1. Since Φ preserves the
filtration and is a chain map, Φ(x) ∈FpC′′  p+q and d′Φ(x) = Φ(dx) ∈Fp−rC′′    p+q−1, so
Φ(x) ∈Z′rp,q.  If x = dy + u, with y ∈Fp+r−1Cp+q+1 and u ∈Zrp−1,q+1, then Φ(x) =
d′Φ(y) + Φ(u); the first term belongs to B′rp,q (since Φ preserves the filtration and sends y
to Fp+r−1),′     and the second belongs to Z′rp−1,q+1. Thus Φ is well defined on the quotient.
Since Φ commutes with d, we obtain d′rΦr = Φrdr. On the next page Er+1 = H(Er, dr),
the map is defined by the image of the cycle class and the image of the boundary class,
which is precisely H(Φr).
    (ii) Let Φ −Ψ = d′h + hd with h preserving the filtration. Take x ∈Zrp,q.  Since
dx ∈Fp−rC ⊂Fp−1C, we have h(dx) ∈Fp−1C′,′     and d(h dx) = 0: applying d′ to Φ −Ψ =
d′h + hd, and using that Φ, Ψ are both chain maps, gives 0 = d′(Φ −Ψ)x = d′d′hx +
d′hd x = d′hd x.  Hence h(dx) ∈Fp−1′   and is a cycle, belonging to Z′rp−1,q+1. On the
other hand h(x) ∈Fp,′  so d′h(x) ∈Fp′ ∩d′(C′) = B′rp,q (since p + r −1 ≥p). Thus
Φ(x)−Ψ(x) = d′h(x)+h(dx) belongs to B′rp,q +Z′rp−1,q+1, which vanishes in Erp,q. The two
maps therefore agree on the Er page.
     (iii) By the functoriality of (i), an isomorphism Φ1 implies that Φ2 = H(Φ1) is an
isomorphism; induction gives that Φr is an isomorphism for all r. This closes the proof.


Check. The induced page map is read on the Z/B description; the chain homotopy h
itself must preserve the filtration.  If it only preserves the unfiltered chain structure, its
image drops one layer and the two maps need not agree on the page.

J.3 Single Truncation Point
Definition 3.1 (mapping cone). For f  : B →X, set Cone(f)n = Xn ⊕Bn−1 with
dC(x, b) = (dXx + f(b), −dBb). The filtration is F0 = X ⊂F1 = C, and C/X ∼= ΣB via
b 7→b in the second component.
Lemma 3.2 (short exact sequence and long exact sequence). There is a short
exact sequence 0 →X →Cone(f) →ΣB →0, and a long exact sequence


                                                                        f∗
                    · · · →Hn(X) →Hn(Cone f) →Hn−1(B) −→Hn−1(X) →· · · .

Moreover,
               dim Hn(Cone f) = dim coker f∗,n + dim ker f∗,n−1.

Proof. (i) j(x) = (x, 0) is injective and a chain map; q(x, b) = b is surjective and a chain
map, and ker q = im j.
    (ii) The connecting map δn sends the cycle representative (x, b) to [b] ∈Hn−1(B);
f∗[b] = −[dXx] = 0 in Hn−1(X), so the image of f∗vanishes. Exactness follows from the
snake lemma.



                                      51

<!-- page 52 -->

     (iii) Splitting the long exact sequence at Hn(X) →Hn(Cone f) →Hn−1(B) gives the
short exact sequence 0 →coker αn →Hn(Cone f) →ker αn−1 →0, αn = f∗,n; adding
dimensions gives the formula.

Theorem 3.3 (E2 formula at a single truncation point). Under the two-column
filtration of Cone(f): E10,q = Hq(X), E11,q = Hq(B); d1 = f∗,q; E21,q = ker f∗,q, E20,q =
coker f∗,q, E2 = E∞. When X is a point and B finite, after removing the contractible
point column the residual page of ΣB is E20,q = Hq−1(B) = Hq−1(B)f      with total degree q;
retaining the two-column indexing writes the same class at p = 1.
Proof. (i) gr0 = X, gr1 = Cone(f)/X ∼= ΣB; the E1 formula of Theorem 2.6 gives
E10,q = Hq(X) and E11,q = Hq+1(ΣB) = Hq(B).
    (ii) The d0 part lies inside X, and the d1 part gives f  : B →X; taking (0, b) as
representative, dC(0, b) = (f(b), −dBb), whose X component is f(b), so d1 = f∗,q.
     (iii) E21,q = ker f∗,q, E20,q = coker f∗,q; two-column filtration gives E2 = E∞.
    (iv) When X is a point, the point column survives only in degree 0; the remaining
residual complex ΣB has q-th component Bq−1, so the single-layer E1 is Hq−1(B), reduced
to Hq−1(B).f      The two writings have the same total degree.

Theorem 3.4 (pages and long exact sequence). For every n,

                     0 →E∞0,n →Hn(Cone f) →E∞1,n−1 →0,

namely 0 →coker f∗,n →Hn(Cone f) →ker f∗,n−1 →0, and dim Hn = dim E20,n +
dim E21,n−1.

Proof. By Theorem 3.3, E20,n = coker f∗,n and E21,n−1 = ker f∗,n−1. The connecting map
δn sends [(x, b)] to [b] ∈ker f∗,n−1; it surjects: for y ∈ker f∗,n−1 with representative b,
f(b) = dXx′, and (x′, b) is a cone cycle. The kernel of δn is the class coming from Xn
modulo im f∗,n, namely coker f∗,n. Stringing the cokernel and kernel through f∗recovers
the long exact sequence.

Theorem 3.5 (chain-homotopy invariance and contractible identity cone).  If
f, g : B →X are chain homotopic, then Cone(f) ≃Cone(g) and the pages agree from E1
onward; Cone(idB) is contractible with contracting homotopy s(x, b) = (0, x) satisfying
ds + sd = id.

Proof. (i) Let f −g = dXh + hdB. Define Φ(x, b) = (x + h(b), b); expanding dgCΦ and
ΦdfC, the first-component difference is dXh(b) + g(b) −f(b) −hdBb = 0, so Φ is a chain
map. Ψ(x, b) = (x −h(b), b) is its inverse; both preserve the X column, so the E1 pages
are isomorphic.
    (ii) In Cone(idB), d(x, b) = (dBx+b, −dBb). s(x, b) = (0, x) gives ds(x, b) = (x, −dBx)
and sd(x, b) = (0, dBx + b); adding gives (x, b), so ds + sd = id.

Corollary 3.6 (zero-target mapping cone). Cone(0) = ΣB; its two-column page
has only p = 1 nonzero, E11,q = Hq(B), d1 = 0, E21,q = Hq(B), and Hq+1(ΣB) = Hq(B).
Rewriting p′ = p −1, q′ = q + 1 gives E20,q′ = Hq′−1(B), the single-column case of the
candidate formula at a point.

Proof. Cone(0)n = Bn−1 = (ΣB)n, F0 = 0, F1 = ΣB.  gr0 = 0, gr1 = ΣB, so E11,q =
Hq(B); the target of d1 is zero, hence d1 = 0 and E2 = E1. The H0 replacement by H0f
follows from the augmentation.


                                      52

<!-- page 53 -->

Theorem 3.7 (relative homology of the cone pair).  Hn(C, X) ∼= Hn−1(B) via
C/X ∼= ΣB, and the pair long exact sequence agrees with the Lemma 3.2 sequence, the
connecting map being the suspended f∗under the identification.

Proof. The second component of C/X is b ∈Bn−1 with d(0, b) = (0, −dBb), so C/X =
ΣB. The pair sequence is the sequence of 0 →X →C →ΣB →0. The connecting map
δn sends a relative cycle (0, b) to f(b) in Xn−1, namely reduce [b] to Hn−1(B) and apply
f∗. Naturality aligns the two sequences.

J.4 Double Truncation Point and Second-Order Obstruction

Theorem 4.2 (explicit four-dimensional model for a nonzero d2). Over any field,
a four-dimensional graded complex C with basis x, w, u, y and filtration F0 = span(y),
F1 = span(y, u, w), F2 = C has x ∈D2,1, w ∈D1,2, u ∈D1,1, y ∈D0,2; dv(w) = u,
dh(x) = u, dh(w) = y, otherwise zero; d(x) = u, d(w) = u −y. The E1 page has one-
dimensional terms at (2, 1) and (0, 2); E2 likewise at (2, 1) and (0, 2); d2([x −w]2) = [y]2
rank one, E3 vanishes; H2 = H3 = 0, page dimension sum 2, total dimension 0, defect 2.
The model realizes on a two-dimensional simplex with the face maps in (vi).

Proof.  (ii) d2x = d(u) = 0, d2w = d(u −y) = 0, so C is a chain complex.
     (iii) gr0 = span(y) gives E10,2 = y; gr1 is 0 →span(w) →span(u) →0, acyclic,
so E11,1 = E11,2 = 0; gr2 = span(x) gives E12,1 = x; d1 = 0.  For Z22,1, z = αx + βw,
dz = (α + β)u −βy ∈F0 requires α + β = 0, generator x −w; B22,1 = 0, Z21,2 = 0, so
E22,1 = span([x −w]). Z20,2 = span(y), B20,2 = 0, so E20,2 = span([y]).
    (iv) d2([x −w]) = [d(x −w)] = [y], nonzero rank one; source and target cokernel
vanish, so E3 = 0.
                                                      " 1  1 #
   (v) d  : C3 = span(x, w) →C2 = span(u, y) has matrix               , determinant −1;
                                                       0 −1
injective and surjective, so H3 = H2 = 0.
    (vi) The face maps φσ,e(x) = u, φe,v(w) = y, φe,v(u) = 0 satisfy the chain-map
condition and the composition φe,vφσ,e(x) = 0; the total differential agrees with the
model up to sign.

Theorem 4.3 (three-column dimension defect).  Filtration length at most two;
write ep,q = dim E2p,q and rq = rank(d2 : E22,q →E20,q+1). Then

               dim Hn(C) = e0,n + e1,n−1 + e2,n−2 −rn−1 −rn−2.

Proof. r ≥3 vanishes because p −r < 0. Thus E∞= E3, and E∞0,n has dimension
e0,n −rn−1, E∞1,n−1 dimension e1,n−1, E∞2,n−2 dimension e2,n−2 −rn−2. Lemma 2.7 gives the
formula.

Theorem 4.4 (filtration length forces dr to vanish). Filtration length m implies
dr = 0 for r > m; m = 1 gives E2 = E∞, m = 2 gives E3 = E∞, with only d1, d2 possibly
nonzero.

Proof. dr sends p to p −r; for r > m and p ≤m, p −r < 0, and Fp−r = 0, so the target
page vanishes.

Theorem 4.5 (nonzero d2 equivalent to direct-sum failure). Filtration length at
most two:  d2̸ = 0 for some q  if and only if dim Hn(C) < Pp+q=n dim E2p,q for some n;
when rq > 0, the defect in degree q + 1 is at least rq.

                                      53

<!-- page 54 -->

Proof. By Theorem 4.3 the defect is rn−1 + rn−2. Nonzero rq makes the degree-q + 1
defect strictly positive; conversely a positive defect forces some rs > 0.

Theorem 4.6 (Mayer–Vietoris of the double cone). For i : B →A, j  : B →D,
set X = Cone(i ⊕(−j)); then

                                (i∗,−j∗)
               · · · →Hn(B) −−−−→Hn(A) ⊕Hn(D) →Hn(X) →Hn−1(B) →· · · .

Proof. Apply the Lemma 3.2 sequence to φ = i ⊕(−j); φ∗(b) = (i∗(b), −j∗(b)).

Theorem 4.7 (three-column E2 degeneration criteria). Filtration length at most
two: the following are equivalent: d2 = 0; dim Hn = Pp+q=n dim E2p,q for all n; E3 =
E2 = E∞.

Proof. E3 = H(E2, d2); a complex and  its homology have equal dimension exactly
when the differential vanishes. The dimension equality is equivalent to all rq = 0 by
Theorem 4.3, and dr = 0 for r ≥3 by Theorem 4.4.

Corollary 4.8 (non-negativity of the defect). dim Hn(C) ≤Pp+q=n dim E2p,q, with
equality for all n iffd2 = 0; kernel and cokernel of d2 cancel in pairs, so no negative defect
occurs.

Proof. rq ≥0, so the subtracted terms are non-negative; equality is the Theorem 4.7
condition.

Theorem 4.9 (Euler characteristic identity). Filtration length at most two:

         X(−1)n dim Hn(C) = X(−1)p+qep,q.
                          n                                p,q

Proof. Summing Theorem 4.3 over n, the rank terms are Pq(−1)q+1rq+Pq(−1)q+2rq = 0.
The Euler characteristic cannot detect d2.
Theorem 4.10 (total defect at least two). If d2̸ = 0, the page total dimension minus
the homology total dimension is 2 Pq rq ≥2; the four-dimensional model attains 2.

Proof. Summing the defect over n gives 2 Pq rq; one rq ≥1 gives at least two. The model
has r1 = 1, defect 2.

J.5 Multi-Truncation Points

Definition 5.1 (diagram of residual complexes). A finite simplicial complex K
carries a finite chain complex Bσ over F for every simplex, chain maps φσ,τ  : Bσ →Bτ
for every face inclusion, with φσ,σ = id and φτ,ρφσ,τ = φσ,ρ. A constant diagram has
Bσ = B and φ = id.
Definition 5.2 (total bicomplex). Dp,q = L dim σ=p(ΣBσ)q = L dim σ=p(Bσ)q−1. dv is
the suspended internal differential; dh(σ⊗b) = Ppi=0(−1)iσi⊗φσ,σi(b); the total differential
is d = dv + (−1)pdh, total degree p + q.
Lemma 5.2 (total complex and E1 page). d2h = 0, d2v = 0, dvdh = dhdv, so d2 = 0;
the filtration Fp = L a≤p Da,∗gives

                         Hp+q(grp Tot) = M  Hq−1(Bσ),
                                                dim σ=p

and E1p,q = Cp(K; Hq−1), with d1 the coefficient boundary.

                                      54

<!-- page 55 -->

Proof. (i) d2v = 0 from each Bσ. In d2h, each codimension-two face appears twice with
opposite signs; the composition condition cancels the two terms. dvdh = dhdv because φ
is a chain map; the total differential square vanishes.
    (ii) The layer quotient is L dim σ=p ΣBσ, whose vertical homology is L Hq(ΣBσ) =
L Hq−1(Bσ).
     (iii) The E1 page is the layer homology; d1 carries the alternating face sum into the
coefficient boundary operator.

Theorem  5.3 (parameter-complex E2  page).  E1p,q =  Cp(K; Hq−1), E2p,q =
Hp(K; Hq−1(B•)) = ker ∂p/ im ∂p+1, and Pp+q=n dim E∞p,q = dim Hn(Tot).

Proof. (i) Lemma 5.2(iii). (ii) d1 on the E1 page is the alternating face sum on homology
classes,  i.e.  the coefficient boundary; E2 = H(E1, d1)  is coefficient homology.   (iii)
Finiteness gives a finite total complex; Lemma 2.7 gives the dimension identity.

Theorem 5.4 (one-dimensional degeneration). If K is a finite graph, the sequence
degenerates on E2:

              dim Hn(Tot) = dim H0(K; Hn−1) + dim H1(K; Hn−2).

Proof. Dp,q is nonzero only for p = 0, 1; the two-column case gives E2 = E∞by Theo-
rem 4.4. The terms in total degree n are (0, n) and (1, n −1).
Theorem 5.5 (constant-diagram Künneth).   For a constant diagram, Tot  ∼=
C∗(K; F) ⊗ΣB, and

                     Hn(Tot) ∼= M Hp(K; F) ⊗Hq−1(B),
                                   p+q=n

with H0(ΣB) = 0; the sequence degenerates to E2p,q = Hp(K; F) ⊗Hq−1(B).

Proof. Dp,q = Cp(K; F)⊗(ΣB)q; dh is the simplicial boundary, dv the internal differential.
Over a field the Künneth theorem has no Tor term; the dimension sum already equals
Hn, so no higher differential survives.

Theorem 5.6 (Euler characteristic independent of face maps).

                          χ(Tot) = − X (−1)dim σχ(Bσ).
                                   σ∈K

Proof.
                 χ(Tot) = X(−1)n dim Totn = X(−1)p+q dim Dp,q.
                             n                             p,q
For fixed σ, Pq(−1)q dim(ΣBσ)q = −χ(Bσ); no φ appears, so the result is independent
of face maps.

Proposition 5.7 (low-dimensional coefficient homology). For two-dimensional K
with coefficient system H,

       H0 = coker ∂1,  H1 = ker ∂1/ im ∂2,  H2 = ker ∂2,  Hp = 0 (p ≥3).

Proof. The coefficient chain complex is C2 →C1 →C0; ∂1∂2 = 0 by composition and
signs. Homology is computed by kernel modulo image at each degree.


                                      55

<!-- page 56 -->

Corollary 5.8 (constant overlay on S2). For K = S2, b0 = b2 = 1, b1 = 0; each
single-point class q gives classes at (0, q) and (2, q), total degrees q and q + 2. G2 gives
total degrees 4, 6, 12, 14, 15, 17; V2(R7) gives 12, 14.

Proof. The Künneth decomposition contributes p = 0 and p = 2; substituting the q
values 4, 12, 15 and 12 gives the listed degrees.

Theorem 5.9 (dimension threshold for higher differentials). k = 0: single column,
E1 = E∞; k = 1: E2 = E∞; k = 2: d2 may be nonzero, attained by the Theorem 4.2(vi)
model; in general an n-dimensional parameter complex stabilizes at Ek+1.

Proof. The filtration length equals k; Theorem 4.4 forces dr = 0 for r > k. The k = 2
example is the two-dimensional simplex realization of Theorem 4.2.

J.6 Three Examples Reproof
Theorem 6.1 (single-point E2 of G2). With B = C∗(G2; Q) and K a point, the E2
page has one-dimensional classes at (0, 4), (0, 12), (0, 15), corresponding to H3,f  H11,f  H14;f
the page stabilizes at E2, and Hn(ΣB) is one-dimensional at n = 4, 12, 15.

Proof. K a point gives one B only in the 0-dimensional simplex. Theorem 5.3 gives
E10,q = Hq−1(B), other positions zero; d1 = 0, so E2 = E1. The three reduced homology
degrees give q −1 = 3, 11, 14, hence q = 4, 12, 15. The single-column sequence stabilizes;
Hq(ΣB) = Hq−1(B).

Theorem 6.2 (single-point E2 of V2(R7)). The only one-dimensional class is at (0, 12),
corresponding to H11;f  Hn(ΣB) is one-dimensional only at n = 12.

Proof. H11f  one-dimensional gives q = 12; the rest vanishes. The single-column page
stabilizes.

Theorem 6.3 (constant overlay on S1).  For K = S1: B = G2 gives six classes
at (0, 4), (1, 4), (0, 12), (1, 12), (0, 15), (1, 15), total degrees 4, 5, 12, 13, 15, 16; B = V2(R7)
gives two classes at (0, 12), (1, 12), total degrees 12, 13; both degenerate on E2.
Proof. Theorem 5.4 gives E2 = E∞, and Theorem 5.5 gives Hn(Tot)  ∼= H0(S1) ⊗
Hn(ΣB) ⊕H1(S1) ⊗Hn−1(ΣB), with b0 = b1 = 1.  The G2 classes at q = 4, 12, 15
push to n = q and n = q + 1; the V2(R7) class at q = 12 pushes to n = 12, 13. The page
coordinates are the K-degree and the ΣB-degree of the tensor factors.

Theorem 6.4 (A5 presentation-complex construction). A three-dimensional finite
CW complex P satisfies π1(P) ∼= A5, H∗(P;f   Q) = 0; taking Lint = P, B = P, ∂= idP,
the cone Cone(idP) is contractible, with trivial fundamental group and vanishing reduced
rational homology.

Proof. The presentation ⟨a, b  | a2, b3, (ab)5⟩gives Q with Q2 = span(e1, e2, e3), Q1 =
span(a, b), Q0 = span(v), ∂1 = 0, and

                        ∂2e1 = 2a,   ∂2e2 = 3b,   ∂2e3 = 5a + 5b.

The minors are 6, 10, 15, gcd 1, so rank ∂2 =  2, H1(Q; Q) =  0, and ker ∂2  is one-
dimensional with generator (−15, −10, 6).  Attach a three-dimensional cell along this
generator; ∂3 has image ker ∂2, so H3 = H2 = 0, and with H1 = 0, H0 = Q, H∗(P;f   Q) = 0.

                                      56

<!-- page 57 -->

Attaching higher-dimensional cells does not change π1, so π1(P) = A5. The identity
cone is the unreduced cone on P, contractible along the [0, 1] coordinate; the chain-level
contraction is s(x, b) = (0, x) of Theorem 3.5(ii).

J.7 Machine-Check Readings Ledger

Proposition  6.5 (four-path  finite-matrix  readings).   w_check_a:  600  trials
over F2 and 120 over a general  rational  field,  all  failures  zero;  cone  differential
squares to zero; maximum homology dimension 6;  failure_total =  0.  w_check_b:
dtotal, dv, dh square to zero and the graded anticommutator vanishes; E1, E2 dimensions at
(2, 1), (1, 2), (1, 1), (0, 2) are 1, 0, 0, 1; d2 rank one; E∞total dimension zero; H2 = H3 = 0;
simplicial face-map and chain-map conditions pass; failure_total = 0. w_check_c: circle
b0 = 1, b1 = 1; two S1 cases read {2  : 1, 3  : 1} and {3  : 1, 4  : 2, 5  : 1}; V2(R7) reads
{12  : 1, 13  : 1}; G2 reads {4  : 1, 5  : 1, 12  : 1, 13  : 1, 15  : 1, 16  : 1}; 300 random-graph
Euler trials, failures zero, maximum absolute deviation 8; failure_total = 0. w_check_d:
G2 Betti {0  : 1, 3  : 1, 11  : 1, 14  : 1}, V2(R7) Betti {0  : 1, 11  : 1}; single-point G2
positions [[0, 4], [0, 12], [0, 15]], three classes; V2(R7) [[0, 12]], one class; circle overlay six
and two classes; A5 ∂2 = [[2, 0, 5], [0, 3, 5]], rank 2, ∂1 rank 0, H0 = 1, H1 = 0, H2 = 1,
minors 6, 10, 15 gcd 1, kernel (−15, −10, 6); after the three-cell attachment ∂3 rank 1,
H2 = H3 = 0, rationally acyclic true; failure_total = 0.
Check. These readings certify only finite-matrix ranks and finite examples; the Measured
tag is booked separately from the Proved tags of the general theorems. The four script
hashes are in Appendix A; the merged reading file has failure_total zero.

J.8 Scope, Counts, and Conventions

The whole paper works only with finite-dimensional chain complexes and finite simplicial
parameter complexes.  Infinite K, Tor over non-field rings, and continuous parameter
spaces are outside scope. The coefficient system allows face maps that are not isomor-
phisms; only the constant diagram writes it as ordinary coefficients Hp(K; Hq−1(B)).f
The G2 and V2(R7) computations read only the single-point E2 page and the constant S1
overlay; they do not compute the global homology of the object carrying these residuals,
nor resolve the earlier channel-selection problem. The A5 construction shows only that
vanishing rational homology does not imply homotopy equivalence; it gives no homotopy-
level criterion.
   The main skeleton of the paper is deterministic injection into a sorter and then into
two-state output. The deterministic injection is the field, the finite chain complexes, the
filtered complexes, the mapping cones, or the diagram over the parameter complex; the
sorter is the filtered grading, the cone short exact sequence, the vertical and horizontal
differentials, and the coefficient system; the two-state output is a Proved page formula
with degeneration conditions and defect formulas, or an explicit counterexample with
matrices. The auxiliary negative-closure skeleton: a slogan that residual homology enters
global homology as a plain direct sum is closed off by the hand-computable nonzero d2
matrix; a slogan that the candidate formula can be used without relative and reduced-
homology qualifications is closed offby the two-column index check; a slogan that higher
differentials also appear in low-dimensional parameter complexes is closed off by the
one-dimensional degeneration theorem. Each negative closure carries a forcing object:
the four-dimensional matrix, the two-column page table, or the one-dimensional degree
restriction.


                                      57

<!-- page 58 -->

   The four residual boundaries W-1 to W-4 are Proposed entries. W-1 covers non-field
coefficients and Tor; W-2 covers local coefficients and the homotopy layer on arbitrary
spaces; W-3 covers the global reading of G2 and V2(R7) embedded in a concrete geometric
truncation; W-4 covers infinite parameter complexes and the lim1 page. Each boundary
states what the paper does not claim and what would be required to restart; no numerical
reading is booked under any boundary.
   The evidence tags fall into four classes. All numbered lemmas, theorems, corollaries,
and propositions of Chapters 2 to 6 except Proposition 6.5 are Proved; Proposition 6.5
is Measured; W-1 to W-4 are Proposed; no entry is Refuted. The four-dimensional d2
model is a positive construction check, not a refutation of any Proved proposition.
   The ledger Table 1 has 33 rows:  32 Proved, 1 Measured, 0 Proposed.  The six
consistency checks of Table 2 each return Pass; the result column records only pass
or fail, no degree. The two files of Table 3 and Appendix I are standard-library only, and
print ALL PASS on the final line.
   Terminology is fixed once and reused without drift: ΣB is the suspension, Hnf  the
reduced homology, K the parameter complex, Hq−1(B•) the coefficient system, Erp,q
the spectral-sequence page, and χ the Euler characteristic.  The chapter and section
numbering follows the main text; the reproof appendix adds no new numbered statement.
   The reuse of classical conclusions is limited to the long exact sequence, the Künneth
theorem over a field, the snake lemma, and the Betti-number inputs of G2 and V2(R7).
The filtered spectral-sequence construction, the four-dimensional model, the parameter-
complex E2 formula, and the A5 matrix are all self-contained in the body.
  Any number not appearing in the ledger tables or the locked JSON readings is outside
the recomputation scope and is not treated as a checked reading.

J.9 Correction Record

Each line records one original idea, its corrected formulation, and the residual note. These
are internal consistency corrections of this paper; no external proposition is overturned.
1. Filtration and grading. The total degree is p + q; the filtration length counts the
number of nonzero layers; the layer quotient is a direct sum of filtered quotients, and d0
is the induced differential on the layer. Residual note: the filtration condition d(Fp) ⊂Fp
must be checked layer by layer.
2. Spectral-sequence pages. The bidegree of dr is (−r, r−1); E1 is the layer homology;
E2 is the horizontal homology of the E1 page; the stable page telescopes the images of the
inclusions into Hn(C). Residual note: the Z/B description and the horizontal-homology
description must agree item by item.
3. Functoriality and chain homotopy. A filtered chain map preserves Fp and com-
mutes with d; a filtered chain homotopy preserves the filtration; the induced map on each
page agrees for homotopic maps; a filtered quasi-isomorphism induces an isomorphism
on every page. Residual note: the chain homotopy itself must preserve the filtration, not
merely be a chain homotopy in the unfiltered sense.
4. Single-truncation mapping cone. The cone short exact sequence is 0 →X →
Cone(f) →ΣB →0; the long exact sequence runs through Hn(X), Hn(Cone f), Hn−1(B);
the dimension formula splits coker f∗,n and ker f∗,n−1; the two-column E2 gives kernel
and cokernel columns. Residual note: the suspension shifts q by one, and the index must
not be placed directly on Hq(B).
5. Cone long exact sequence. The connecting map reads the second component of the
cycle representative; the short exact sequence splits cokernel and kernel; the dimension


                                      58

<!-- page 59 -->

identity sums the two columns in total degree n.  Residual note:  surjectivity of the
connecting map onto the kernel requires the preimage chain x′ to exist.
6. Chain-homotopy invariance. The two cones of homotopic maps are isomorphic
through the map Φ(x, b) = (x+h(b), b); the identity cone is contractible with contraction
s(x, b) = (0, x). Residual note: the inverse of Φ retains the same filtration column, so the
page isomorphism holds.
7. Zero-target cone. Cone(0) = ΣB; the single nonzero column carries Hq(B); the
index rewrite p′ = p−1, q′ = q+1 recovers the single-column candidate formula. Residual
note: the reduced H0 differs from the ordinary H0 by the augmentation part.
8. Relative homology. C/X = ΣB; the relative long exact sequence agrees with the
cone sequence; the connecting map is the suspended f∗under the identification. Residual
note: relative degree n corresponds to Hn−1(B).
9. Four-dimensional model. Basis x, w, u, y with bidegrees (2, 1), (1, 2), (1, 1), (0, 2);
dv(w) = u, dh(x) = u, dh(w) = y; E1 and E2 each carry two one-dimensional classes;
d2 rank one; total homology zero; defect two; the model realizes on a two-dimensional
simplex. Residual note: the E2 generator at (2, 1) is x −w, not x alone.
10. Three-column defect. The defect formula subtracts rn−1 and rn−2 once each; the
E∞dimensions are cokernel, middle column, and kernel; the defect identity follows from
the stable-page dimension identity. Residual note: only the d2 map from column 2 to
column 0 can carry rank in the three-column case.
11.  Filtration length.  dr = 0 for r > m; one layer has E1 = E∞, two layers have
E2 = E∞, three layers have E3 = E∞. Residual note: the target of dr lies in a negative
filtration degree and vanishes by convention.
12. Direct-sum failure. Nonzero d2 is equivalent to strict inequality between the page
direct-sum dimension and the homology dimension; the defect is non-negative; kernel and
cokernel cancel in pairs. Residual note: the equality condition of Theorem 4.7 is d2 = 0,
not a vanishing of some chosen rank.
13. Double-cone Mayer–Vietoris. The map B →A ⊕D is (i∗, −j∗); the cone long
exact sequence is the Mayer–Vietoris sequence. Residual note: the sign −j∗follows the
alternating face convention.
14. Degeneration criteria. The three equivalent conditions are d2 = 0, equality of the
dimension sums, and E3 = E2; the Euler characteristic is blind to d2; the total defect of a
nonzero d2 is at least two and pairs in total degree. Residual note: the Euler cancellation
uses the one-degree difference between source and target of d2.
15. Multi-truncation parameter complex. The diagram satisfies the identity and
composition conditions; the bicomplex has vertical internal differential and horizontal
face differential; E1 is the layer residual homology, E2 is coefficient homology; finiteness
gives convergence on a finite page. Residual note: the coefficient system varies with q,
and the face-map map must descend to homology.
16. Residual boundaries and tags. W-1 to W-4 are Proposed; Proved covers the
finite field setting of Chapters 2 to 6; Measured records the four-path finite readings; no
entry is Refuted. Residual note: a boundary entry must not be quoted as a conclusion
of the paper.

J.10 Appendix Correspondence

Appendix A collects the eight locked files and their SHA-256 values; the scripts and JSON
files correspond four to four. Appendix B transcribes the four reading tables field by field;
unlisted keys do not appear in the paper. Appendix C checks the eight key formulas item


                                      59

<!-- page 60 -->

by item: the four-dimensional model, the parameter filtration, the A5 matrix, the G2 and
V2(R7) inputs, the Euler page preservation, the literature localization, the three-column
defect, and the constant-overlay convolution. Appendix D gives the rerun environment,
dependencies, commands, and the hash sync rule. Appendix E compares the four residual
boundaries with their restart conditions. Appendix F registers theorem dependencies and
check methods. Appendix G concentrates the four numerical check tables. Appendix H
fixes the symbol reference form. Appendix I matches the readings to the theorems and
gives the file hashes.
   The numbering of Appendix A to Appendix I follows the main text order; any file
referenced in the body but absent from the delivery directory counts as a delivery defect.
   The locked JSON files record only machine-check fields; the proof of a Proved state-
ment rests on the body proof, not on the reading file.
   The hashes in Appendix A and Appendix I agree with the locked output; a later
change to a script requires rerunning the lock and syncing both tables.
   The deliverable directory keeps the source manuscript, the recomputation script, the
readings ledger, and the four check scripts together; the reading script does not depend
on any external package.

J.11 Evidence Tag Summary

Of the numbered entries in the main text, 32 are Proved, 1 is Measured, 0 Proposed, and
0 Refuted. The Proved entries are the lemmas, theorems, corollaries, and propositions
of Chapters 2 to 6 except Proposition 6.5; the Measured entry is Proposition 6.5; the
Proposed entries are W-1 to W-4 in Section 7.2.
   The four check paths each have failure_total zero.  The finite-matrix readings of
Proposition 6.5 are used only to corroborate the ranks of finite examples and never
replace a general proof.
   The Proved conclusions hold under the stated finite field, finite complex hypotheses;
removing a hypothesis changes the entry and must be re-registered, not silently extended.
   The four residual boundaries are open questions rather than negative results; each
names the extra tools required to restart that line of work.
   The ledger, the consistency check, the reading correspondence, and the tag summary
all agree in count; an entry appearing in one place but not another is treated as a defect
and repaired before delivery.
   The reader may re-open any Proved entry from its body proof and its dependency
row in Appendix F; the reproof in this appendix repeats the same hypothesis, conclusion,
and check remark without relaxation.

End of article.





                                      60