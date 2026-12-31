

<!-- page 1 -->

 The Ladder of Truncation U: Algebraic Criteria for
Losslessness, Four-Vertex Minimal Counterexamples,
 Quadratic Leakage Laws, and Module Readings of
            Non-Invertible Compressions

                Zhou Changzheng, Zhou Ziqing
                  Email: ziqing-zhou@outlook.com

                     December 31, 2026



                                Abstract

       This paper advances the “losslessness as a shape condition” of Paper S to
    the computable matrix-criterion layer, and writes the leakage behavior near zero
    coupling as an exact quadratic law.  Let a finite-dimensional real Hilbert space
    decompose into two orthogonal channels C and Z, and let the symmetric operator
   L have block matrix [[A, BT ], [B, D]]. Put µ = λmin(A), b = λmin(D), λ2 = λmin(L),
    and ℓ= min(µ, b) −λ2. Chapter 3 presents four equivalent levels of losslessness:
     intersection of eigenspaces; positive semidefiniteness of the Schur complement under
    a strict channel; necessity and non-sufficiency of pure-channel kernel vectors; and a
    matrix criterion written only from row sums and the Schur complement. Chapter 4
     gives two four-vertex minimal counterexamples: losslessness is closed under neither
    refinement nor coarsening, and four vertices are the minimal order; an exact census
     over all connected simple graphs and nontrivial partitions with n ≤4 supplies
     precise counts. Chapter 5 gives the exact Feshbach–Schur reduction and second-
    order leakage expansions in the simple and degenerate channels:  if the coupling
     multiplier is ε, then ℓ(ε) = qε2 + O(ε4), where q equals ⟨Bφ, (D −µI)−1Bφ⟩
     in the simple case, or the largest eigenvalue of B∗(D −µI)−1B restricted to the
    aggregate minimum eigenspace in the degenerate case. Chapter 6 works on the 2×2
     non-invertible compression model and gives the closed form of the spectral radius,
    the Schur–Cohn unit-circle criterion, and the exceptional-point formula for skew-
    symmetric perturbation, and it shows that in the non-invertible case the smaller of
    the two diagonal-block readings cannot serve as a lower bound.
      The first layer is the reading layer: ℓ≥0, and ℓ= 0 exactly when λ2 = min(µ, b),
     equivalently when the global slow eigenspace meets C or Z nontrivially. The second
     layer is the algebraic layer: under the strict channel µ < b, ℓ= 0 exactly when the
    Schur complement SC(µ) = A −µI −BT (D −µI)−1B  is positive semidefinite;
    the symmetric complement SZ(b) is used when b < µ, and the two minimum
     eigenspaces are split off first when µ =  b.  The third layer  is the obstruction
     layer: Eµ(A) ⊆ker B is necessary but not sufficient, the three-vertex matrix L0
     gives the minimal counterexample, and the operator R assembled from row-sum
     deviations equals B, so “row sums plus rank” must be read as “row sums plus Schur
     positive semidefiniteness”, not reduced to a single rank condition. The fourth layer
      is the rate layer: the exact reduction of the small-coupling L(ε) is given by the


                                     1

<!-- page 2 -->

     Schur root, the leading coefficient in a simple channel is q = ⟨Bφ, (D −µI)−1Bφ⟩,
     and the leading coefficient in a degenerate channel is the largest eigenvalue of
   W = BT (D −µI)−1B on Eµ(A); both give ℓ(ε) = qε2 + O(ε4).
          All thirteen numbered theorems and one proposition are proved in the text;
      numerical examples and machine-check readings are listed separately as measure-
     ments and are used only for calibration and cross-checking, never as proofs. Four
      residual boundaries, U-1 through U-4, are collected in Section 7.2; each states what
       this paper does not claim and what is required to restart the question. They are
      not theorems and must not be cited later as proved conclusions. Every numerical
      reading is produced and locked by four independent machine-check paths sharing
     no critical code; the total failure count is zero. The two four-vertex witnesses show
      that non-closure is already visible at order four, and the exhaustive census for
    n = 3 gives zero failures. On the non-invertible side only the 2 × 2 model is closed;
      arbitrary-order non-invertible chains remain open.

Keywords: ladder of truncation; two-channel compression; losslessness criterion; Schur
complement; minimal counterexample; quadratic leakage; non-invertible spectral radius;
machine check





1  Introduction

1.1  What This Paper Owes the Reader

Paper S wrote the coarse-grained spectral readings as an interference form in which two
channels compete for one slow eigenvector, and proved that losslessness holds exactly
when the second eigenspace meets one channel. This conclusion turns “losslessness” from
a numerical comparison into a shape condition, but it still owes the reader three com-
putable accounts. The first account is the algebraic account: the intersection condition is
written in the language of eigenspaces; once the reader actually holds the weight matrix,
the partition, and the cross-block operator, what is needed is a matrix criterion decidable
without eigenvectors, and in particular one needs to know whether “the cross-block row
sums are identically zero” is a sufficient condition or a necessary condition, and whether
“the existence of a pure-channel eigenvector” is already enough. The second account is
the structural account:  is losslessness closed under refinement and under coarsening; if
not, what is the minimal order of the counterexample, and can every four-vertex graph be
checked item by item. The third account is the rate account: when the coupling between
the two channels is controlled by a small parameter ε, at what order does the leakage
decay, what is the leading coefficient, and how does the coefficient in a degenerate channel
be given by an effective matrix on the aggregate minimum eigenspace. Without these
three accounts, the trichotomy of Paper S can only remain at the slogan “losslessness is
a shape condition” and cannot be turned into recomputable criteria.
   The main skeleton of this paper is deterministic injection, then a sorter, then a two-
state output: given the two-channel decomposition and the block matrix, the injected
objects are the four readings µ, b, λ2, ℓand the cross-block operator; the sorter is the


                                      2

<!-- page 3 -->

inertia of the Schur complement, the pure-channel kernel space, and the sign of the
quadratic form; the two-state outputs are “lossless” and “positive leakage”, each with
its algebraic witness, together with the O(ε4) rate reading. The auxiliary skeleton is
“negative closure”: the three negative results—non-closure, non-sufficiency of the pure
kernel, and failure of interlacing for non-invertible compressions—all carry a forced object,
namely a concrete matrix, an exact spectrum, or an explicit counterexample family,
rather than an empty declaration.  If the reader reads only one page, Tables 1.1 and
Theorems 3.1, 3.2, and 5.2 should be read first: one states when losslessness occurs, one
states how to decide from the matrix alone, and one states how fast the leakage grows
under small coupling.
   One easily confused level must be written out first. The losslessness criterion of Paper
S is the intersection of the eigenspace with a channel; Paper T generalized it to arbitrary
finite channels and gave compression identities. This paper does not repeat the multi-
channel compression framework of Paper T; it fixes two channels and pushes forward
along three directions:  algebraic criteria, counterexample structure, and perturbation
rates. The reason for this choice is that the spectral sandwich for multiple channels was
already closed in Paper T; what has not yet been entered into the matrix ledger is the
Schur-complement criterion for two-channel losslessness, the minimal order of non-closure,
and the leading term of the coupling expansion.  If these three are not written clearly,
later transfers of the conclusions to the non-invertible or infinite-dimensional setting will
have no reconcilable baseline.
   The conclusions of this paper are split into two tracks according to evidence form.
The thirteen numbered statements from Theorem 3.1 to Theorem 6.3 are all proof-type
conclusions, whose proofs are written in the chapters; examples and machine-check read-
ings are listed separately as measurements, serving only for calibration and rechecking,
not as proofs. The four residual boundaries U-1 to U-4 are collected in Section 7.2; each
states what this paper does not claim and what restart requires. They are not theorems
and cannot be cited later as proved conclusions.

1.2  Main Results Table

Table 1.1 lists the division of labor among the thirteen theorems and one proposition of
this paper.





                                      3

<!-- page 4 -->

        Table 1.1: Division of labor among the thirteen theorems and one proposition


 Item            Content                                                      Evidence form   Location
 Theorem 3.1      Equivalence table of the lossless trichotomy: ℓ= 0 iff            Proved           Section 3.1
                  λ2 = min(µ, b), also iff the second eigenspace meets C or Z
                      nontrivially; when ℓ> 0 every slow vector is mixed.
 Theorem 3.2      Strict-channel Schur-complement criterion:  if µ < b, then ℓ= 0    Proved           Section 3.2
                       iff A −µI −BT (D −µI)−1B is positive semidefinite; symmetric
                when b < µ; when µ = b it is equivalent to L −µI being positive
                     semidefinite.
 Theorem 3.3      Necessity and non-sufficiency of the pure-channel kernel: if µ < b   Proved           Section 3.3
                 and ℓ= 0, then Eµ(A) ⊆ker B; the converse fails, with a
                    three-vertex counterexample matrix.
 Theorem 3.4     Row-sum–Schur criterion: construct an operator R from          Proved           Section 3.4
                      inter-cluster row sums; under a strict channel, ℓ= 0 iff
            A −µI −RT (D −µI)−1R is positive semidefinite.
 Theorem 4.1      Non-closure under refinement: the 2 + 2 partition of the          Proved           Section 4.1
                     four-vertex√path is lossless; after splitting off an endpoint,
                    leakage is  2 −1.
 Theorem 4.2      Non-closure under coarsening: the 1 + 2 + 1 partition of the       Proved           Section 4.2
                       triangle-tail graph is lossless; after merging the triangle cluster,
                    leakage is 1/3.
 Theorem 4.3     Minimal order: no nontrivial partition with n ≤3 fails under      Proved           Section 4.3
                   refinement or coarsening; the two examples with n = 4 attain
                   the minimal order.
 Theorem 5.1     Exact Schur root: when µ < b, λ2(ε) is the unique               Proved           Section 5.1
                    zero-eigenvalue threshold of
                   S(λ, ε) = A −λI −ε2BT (D −λI)−1B in λ < b.
 Theorem 5.2     Quadratic law in a simple channel:  if Eµ(A) = span φ, then       Proved           Section 5.2
                      ℓ(ε) = qε2 + O(ε4), q = ⟨Bφ, (D −µI)−1Bφ⟩; if q = 0, then
            ℓ= 0 for small ε.
 Theorem 5.3     Quadratic law in a degenerate channel: when                    Proved           Section 5.3
                dim Eµ(A) = d ≥2,
                      ℓ(ε) = λmax(BT (D −µI)−1B | Eµ) ε2 + O(ε4).
 Theorem 6.1      Closed form of the√  spectral radius for a real √2 × 2 matrix:  if       Proved           Section 6.1
         ∆< 0, ρ(M) =   δ; if ∆≥0, ρ(M) = (|τ| +  ∆)/2.
 Theorem 6.2     Schur–Cohn unit-circle criterion: ρ(M) < 1 iff |δ| < 1 and         Proved           Section 6.2
                        |τ| < 1 + δ.
 Theorem 6.3      Exceptional point of skew-symmetric perturbation:               Proved           Section 6.3
               M(γ) = [[a, b + γ], [b −γ, d]] has zero discriminant at
                        |γ| = p b2 + (a −d)2/4; beyond this point the eigenvalues are a
                   conjugate complex pair and the spectral radius is pδ0 + γ2.
                                                                                      Direct
  Proposition 6.1   Failure of non-invertible interlacing: M = [[0, b], [c, 0]] has                           Section 6.4
                   √                                                    calculation
                     spectral radius   bc when bc > 0, while both diagonal-block
                    readings are zero.


1.3  Method and Boundaries

The core tool of Chapter 3 is the inertia theorem for the Schur complement and variational
minimality [1, 2]. Under the strict channel µ < b, D −µI is positive definite, and the
negative inertia index of L −µI equals the negative inertia index of S(µ) = A −µI −
BT(D−µI)−1B; ℓ= 0 is equivalent to λ2 = µ, which is in turn equivalent to L−µI being
positive semidefinite. Thus the geometric condition “there exists an eigenvector in C” is
translated into the algebraic condition that a matrix built from A, B, and D be positive
semidefinite. One direction must be made explicit here: Eµ(A) ⊆ker B is a necessary
condition but not a sufficient condition, because aggregate directions orthogonal to µ can
still be pulled below µ by B and D; the three-vertex matrix in Section 3.3 is the precise
witness of this mechanism. This distinction is the entry point that the G-2 boundary of
Paper S actually needs, and it is the reason this paper does not miswrite “existence of a
pure-channel eigenvector” as a losslessness criterion.
   All counterexamples of Chapter 4 are completed on four-vertex simple graphs. The
2+2 partition of the four-vertex path puts the slow eigenvector into a combination of the


                                      4

<!-- page 5 -->

two endpoints and the middle pair, so that the fibre channel attains the slow eigenvalue  √
2 −   2, hence losslessness; after the endpoint pair is split into singleton clusters, the
minimum eigenvalue of the aggregate block drops to 1, the slow eigenvalue lies in no pure              √
channel, and the leakage is  2 −1. The coarsening example first partitions a triangle-
tail graph as 1 + 2 + 1; the internal fibre vectors of the triangle edges are orthogonal
to the slow eigenvector, hence lossless; after merging the three triangle vertices into one
cluster, the new aggregate direction is pulled to 4/3 by the bridge edge, while the slow
eigenvalue remains 1, and the leakage is 1/3. Both examples attain the minimal order
at four vertices: the only nontrivial partition of a three-vertex graph is of type 2 + 1;
refined to singleton clusters, C equals the whole nonzero spectral ground space and must
be lossless; coarsened to a single cluster, the fibre channel takes over the slow mode and
must also be lossless.
   The perturbation framework of Chapter 5 assumes only µ < b; it does not assume
that the eigenvalues of D are simple, nor that the non-minimum part of A is a scalar.
Define L(ε) = [[A, εBT], [εB, D]]. Standard sources on analytic perturbation of symmet-
ric matrices and Rellich branch theory are [4, 5, 6, 7].  It must be emphasized that A
and D are the two compressed blocks and do not change with ε; hence the two channel
readings µ and b stay fixed as ε varies. What changes is the global minimum eigenvalue
λ2(ε): it moves downward, and the leakage turns from zero to positive. This mechanism,
“channel readings fixed, global reading drops”,  is exactly what leakage means as an
independent quantity. Theorem 5.1 first characterizes λ2(ε) precisely as a zero of the
minimum eigenvalue of a Schur matrix, and Theorems 5.2 and 5.3 then expand it to
the ε2 term. The expansion stops at the leading term; no control of global constants is
claimed, the remainder O(ε4) is guaranteed by analyticity, and the numerical residuals
are checked along the B-path.
   Chapter 6 treats only the 2 × 2 non-invertible compression model. It does not claim
a closed module reading for an arbitrary non-invertible chain: the spectral radius of an
arbitrary n-th order non-invertible transition matrix has no closed form depending only
on two extreme eigenvalues, so the G-3 boundary of Paper S is closed only locally on the
2 × 2 model in this paper. Theorem 6.1 gives the piecewise closed form of the spectral
radius of an arbitrary real 2 × 2 matrix; Theorem 6.2 rewrites it as two inequalities
inside the unit circle; Theorem 6.3 gives the full discriminant and exceptional point for
symmetric coupling plus skew-symmetric non-invertible perturbation; Proposition 6.1
uses [[0, b], [c, 0]] to show that the non-invertible case has no interlacing property under
which the smaller of the two diagonal readings is a lower bound. The module reading
for a general n-th order remains registered as U-3 and cannot be extrapolated from this
chapter.
   The stop-loss line of the method is stated first: all algebraic criteria are proved only
for finite-dimensional real symmetric L; Chapter 5 performs only analytic perturbation
in ε, not the joint limit where ε and the spectral gap tend to zero together; Chapter 6
treats only real 2 × 2 matrices, and does not rank the real parts of complex eigenvalues
as Dirichlet readings; the machine check runs only on finite samples and on the full
enumeration n ≤4, and no sample extrapolation enters the theorems.  Stating these
boundaries explicitly separates the applicability domain of each theorem from the open
domain of each residual, and gaps are not covered by phrases such as “in principle” or “a
similar proof works”.





                                      5

<!-- page 6 -->

1.4  Notation

Let H be a finite-dimensional real Hilbert space, with inner product  ⟨·, ·⟩and norm
∥·∥.  Fix the orthogonal decomposition H = C ⊕Z, both subspaces nonzero; when a
subspace is zero-dimensional, its channel reading is +∞by convention. L : H →H is
a real symmetric operator with block matrix L = [[A, BT], [B, D]], where A = PCL|C,
D = PZL|Z, B = PZL|C, and BT = PCL|Z. Put λ2 = λmin(L), µ = λmin(A), b = λmin(D),
ℓ= min(µ, b) −λ2; if one channel reading is +∞, the minimum takes the other channel.
Let Eλ(L) = {x ∈H  : Lx = λx}, Eµ(A) = {x ∈C  : Ax = µx}, and Eb(D) = {y ∈
Z : Dy = by}. Denote R0 = (D −µI)−1 (used when µ < b) and Rb = (A −bI)−1 (used
when b < µ). Let BE = B|Eµ(A) : Eµ(A) →Z, and B∗F = BT|Eb(D) : Eb(D) →C. Write
SC(µ) = A −µI −BT(D −µI)−1B and SZ(b) = D −bI −B(A −bI)−1BT. Chapter 5
uses ε as the coupling multiplier and writes L(ε) = [[A, εBT], [εB, D]]; Chapter 6 uses
τ = a + d and δ = ad −bc for the trace and determinant of the real 2 × 2 matrix
M = [[a, b], [c, d]], and ∆= τ 2 −4δ. The hashes of the machine-check files u_check_a.py
through u_check_d.py and the locked file u_readings.json are listed in Appendix A.


2  Two-Channel Compression and Readings

2.1  Definitions and Basic Objects

Definition 2.1 (two-channel block matrix).  Let H be a finite-dimensional real
Hilbert space, and let C and Z be two nonzero orthogonal subspaces with H = C⊕Z. Let
L be a real symmetric operator on H, blocked according to C⊕Z as L = [[A, BT], [B, D]],
where A and D are the real symmetric compressions on C and Z, respectively; the cross-
block operator B sends C to Z, and BT sends Z to C.  If C or Z is zero-dimensional,
the corresponding channel reading is +∞by convention; except for degenerate remarks,
both sides are assumed nonzero in this paper.
   The “direction of B” in this definition must be consistent in every formula: B sends
a vector in C to Z, and BT sends a vector in Z to C. When the matrix is written
in three rows, the block in the first row and first column is A, the first row second
column is BT, the second row first column is B, and the second row second column is D.
Henceforth Bc sends c ∈C into Z, and BTz sends z ∈Z into C.  If the direction were
written backwards, the Schur complement would change from A −µI −BT(D −µI)−1B
to A−µI −B(D −µI)−1BT, and the two would not even match in dimension; this paper
consistently uses the former.
   Definition 2.2 (four readings and leakage). In the notation of Definition 2.1,
define λ2 = λmin(L), µ = λmin(A), b = λmin(D), and ℓ= min(µ, b) −λ2.  Call λ2
the global reading, µ the C-channel reading (aggregate reading), b the Z-channel reading
(fibre reading), and ℓthe leakage. If µ = +∞or b = +∞, min(µ, b) takes the non-infinite
one; if both are non-infinite, the usual real comparison applies.
   The variational meaning of these four readings must be kept simultaneously. There
holds
             λ2 = min ⟨x, Lx⟩,    µ = min ⟨c, Lc⟩,     b = min ⟨z, Lz⟩.
                  x∈H                  c∈C                 z∈Z
                     ∥x∥=1                   ∥c∥=1                 ∥z∥=1

Since C and Z are both subspaces of H, restricting the test vector to a subspace can only
raise the minimum or leave it unchanged; hence immediately λ2 ≤µ and λ2 ≤b, and


                                      6

<!-- page 7 -->

consequently ℓ≥0. This point is stated separately in Lemma 2.2; it does not depend on
any subdivision of the spectral theorem, only on the definition of the minimum.
   This paper defines “lossless” as ℓ= 0 and “positive leakage” as ℓ> 0. Note that ℓ
is “the smaller channel reading minus the global reading”, not the difference of the two
channel readings. The difference of the two channel readings can be large while ℓis still
zero, as long as the slower channel happens to carry the global slow mode; conversely,
when the two channel readings are equal, ℓcan still be positive if the global slow mode is
pulled below both by the cross-block coupling. Confusing ℓwith the channel difference
loses the negative direction of the Schur complement in Theorem 3.2; the formulas of
Chapters 3 and 5 are developed according to the former definition.


    C (aggregate channel)
       A = PCL|C


                                             Cross-block operator      L = [[A, BT ], [B, D]]
            BT
                          B : PC →Z, BT  : PZ →C        readings µ, b, λ2, ℓ


      Z (fibre channel)
      D = PZL|Z


              Orthogonal decomposition H = C ⊕Z; the symmetric block matrix and its four readings.

Figure 2.1: The two-channel block decomposition: aggregate channel C, fibre channel Z, cross-
block operator B, and the block matrix of L.


2.2  Four Basic Lemmas

Lemma 2.1. (subspace minimum and compression spectrum.) Let T be a real symmetric
operator on a finite-dimensional real Hilbert space V , let W be a nonzero subspace, and
let PW be the orthogonal projection onto W. Then

                        min ⟨x, Tx⟩= λmin(PWT|W),
                         x∈W
                               ∥x∥=1

and the minimum is attained at some unit eigenvector of W; if this minimum also equals
the minimum of T on the whole V , then the minimizing vector in W is a global eigenvector
of T, with eigenvalue equal to that minimum.

Proof. Take a unit eigenvector w of PWT|W attaining eigenvalue λmin(PWT|W). For any
unit x ∈W, ⟨x, Tx⟩= ⟨x, PWTPWx⟩≥λmin(PWT|W), so the lower bound holds and
w attains it.  If this value equals the global minimum of T on V , then w is a global
minimizer of T on V ; for any v ∈V orthogonal to w, take the first variation (since
w is already a global minimizer on V , the perturbation direction must range over all
of V , not only W); symmetry of T gives ⟨v, Tw −λw⟩= λ⟨v, w⟩−λ⟨v, w⟩= 0. Also
⟨w, Tw −λw⟩= λ −λ = 0, so Tw −λw is orthogonal to all of V and must be zero, i.e.
Tw = λw, and λ is a global eigenvalue.

Status: Proved. Meaning preserved: conditional statement; the conclusion holds only
within the stated premises and is not inherited once the premises fail. Easily misread as:
treating the premises as generally valid, or continuing to cite the statement in a regime
where the premises fail.


                                      7

<!-- page 8 -->

Lemma 2.2. (candidate lower bound and non-negativity of leakage.) In the notation of
Definition 2.1, λ2 ≤µ and λ2 ≤b, hence ℓ= min(µ, b) −λ2 ≥0. Moreover, ℓ= 0 if and
only if either λ2 = µ ≤b or λ2 = b ≤µ; when µ or b is +∞, the other channel is finite
and the same inequality λ2 ≤min holds.

Proof. Both C and Z are subspaces of H; restricting the Rayleigh quotient test vectors to
C and Z cannot decrease the minimum, so λ2 ≤µ and λ2 ≤b. Both inequalities together
give λ2 ≤min(µ, b), and rearranging gives ℓ≥0. ℓ= 0 means λ2 = min(µ, b); splitting
according to µ ≤b or b ≤µ gives the two equivalences, and the infinite convention follows
directly from restriction to a nonzero subspace.

Status: Proved. Meaning preserved: the two-way equivalence stated for the candidate
lower bound and non-negativity of leakage; both directions hold on the given class, and
dropping either leaves only a one-way implication. Easily misread as: using one of the
two directions alone as a sufficient condition.

Lemma 2.3. (block equations for pure-channel eigenvectors.)  Let x ∈C. Then x is
an eigenvector of L (i.e. there exists λ with L(x, 0) = λ(x, 0)) if and only if Ax = λx
and Bx = 0. Let y ∈Z; then (0, y) is an eigenvector of L if and only if Dy = λy and
BTy = 0. The proof only expands the block matrix multiplication.

Proof. L(x, 0) = (Ax, Bx); to equal λ(x, 0) it is necessary and sufficient that Ax = λx
and Bx = 0. The Z side is symmetric: L(0, y) = (BTy, Dy) equals λ(0, y) if and only if
Dy = λy and BTy = 0.

Status:  Proved.  Meaning preserved:  the two-way equivalence stated for the block
equations of a pure-channel eigenvector; both directions hold on the given class, and
dropping either leaves only a one-way implication. Easily misread as: using one of the
two directions alone as a sufficient condition.

Lemma 2.4. (inertia of the Schur complement.)  Let M = [[P, QT], [Q, R]] be a real
symmetric block matrix with R invertible. Then M is congruent to diag(R, P −QTR−1Q):
there exists an invertible block triangular matrix T such that T TMT = diag(R, P −
QTR−1Q).  Therefore, when R is positive definite, M  is positive semidefinite (positive
definite) if and only if the Schur complement P−QTR−1Q is positive semidefinite (positive
definite); more generally, the negative inertia index of M equals the negative inertia index
of R plus that of the Schur complement.

Proof. Take the block triangular matrix T = [[I, 0], [−R−1Q, I]].  Direct computation
gives the diagonal blocks as P −QTR−1Q and R; the off-diagonal blocks are zero.
Congruence preserves inertia indices, hence the conclusion holds.

Status: Proved. Meaning preserved: the two-way equivalence stated for the inertia of
the Schur complement; both directions hold on the given class, and dropping either leaves
only a one-way implication. Easily misread as: using one of the two directions alone as
a sufficient condition.
  Lemma 2.4 is the most frequently used tool in this paper, but its applicability con-
dition must be checked each time.  In the strict-channel case of Theorem 3.2, every
eigenvalue of R = D −µI is strictly positive, so R is invertible and positive definite; in
Theorem 5.1, D −λI is likewise positive definite when λ < b.  If one looks only at “R
invertible” and not at positive definiteness, the sign of the Schur complement cannot be


                                      8

<!-- page 9 -->

translated directly into a positive-semidefiniteness decision; before each use, this paper
states explicitly that D −λI  is positive definite, to avoid reading indefinite inertia as
positive semidefiniteness.
  A further convention on the direction and rank of B is needed. Let the dimension
of Eµ(A) be d, choose an orthonormal basis φ1, . . . , φd, and denote the matrix BE =
B[φ1, . . . , φd]. Then B|Eµ(A) = 0 if and only if every column of BE is zero, equivalently
rank(BE) = 0; when d = 1 this is the single vector condition Bφ = 0.  Similarly,
BT|Eb(D) = 0 if and only if BTF = 0, where F is the orthonormal basis matrix of Eb(D).
These quantities correspond one to one with the row-sum criterion and the check fields
of machine-check Path A below.
    Finally, write down the “positive-semidefinite threshold” sentence used repeatedly in
this paper: when µ < b, λ2 = µ if and only if L −µI is positive semidefinite. Necessity is
immediate from the definition, since λ2 is the minimum eigenvalue of L; sufficiency follows
from λ2 ≤µ and L −µI ≥0, which give λ2 ≥µ. This sentence turns the losslessness
problem into a positive-semidefiniteness problem, and Lemma 2.4 then turns that into a
positive-semidefiniteness problem for SC(µ); hence the proof of Theorem 3.2 only checks
in order that D −µI is positive definite, that congruence preserves inertia, and that the
equivalence chain for λ2 = µ holds. The later Theorem 5.1 merely extends this argument
from λ = µ to λ = λ2(ε).


3  Algebraic Criteria for Losslessness

3.1  Equivalence Table of the Lossless Trichotomy

Theorem 3.1. (equivalence table of losslessness, F-i.) In the notation of Definitions 2.1
and 2.2, the following three statements are equivalent:  (i) ℓ= 0; (ii) λ2 = min(µ, b);
(iii) the intersection of Eλ2(L) with C or Z  is nontrivial, i.e.  Eλ2(L) ∩C̸ = {0} or
Eλ2(L) ∩Z̸ = {0}. Moreover: (iv) if µ < b, then (i) is equivalent to Eλ2(L) ∩C̸ = {0},
and in this case λ2 = µ; (v) if b < µ, then (i) is equivalent to Eλ2(L) ∩Z̸ = {0}, and in
this case λ2 = b; (vi) if ℓ> 0, then every unit slow eigenvector f ∈Eλ2(L) has nonzero
orthogonal projections on both C and Z, i.e. every slow vector is mixed.

Proof. The equivalence of (i) and (ii) comes from the definition ℓ= min(µ, b) −λ2 and
the non-negativity in Lemma 2.2: ℓ= 0 is exactly λ2 = min(µ, b).
    (ii) implies (iii): suppose λ2 = min(µ, b).  If λ2 = µ ≤b, by Lemma 2.1 on W = C
choose a unit vector c with ⟨c, Lc⟩= µ; since µ = λ2 is the minimum of L on the whole
H, the second half of Lemma 2.1 gives Lc = λ2c, so c ∈Eλ2(L) ∩C.  If λ2 = b ≤µ,
symmetrically one obtains y ∈Eλ2(L) ∩Z from W = Z. When µ = b, either branch may
be chosen; both cases give a nonzero slow vector in C ∪Z.
    (iii) implies (ii): if a nonzero x ∈Eλ2(L)∩C, then x ∈C gives λ2 = ⟨x, Lx⟩≥µ, while
Lemma 2.2 gives λ2 ≤µ, so λ2 = µ; again λ2 ≤b gives µ ≤b, hence min(µ, b) = µ = λ2.
If a nonzero y ∈Eλ2(L) ∩Z, symmetrically λ2 = b ≤µ. Thus (ii) holds.
    (iv) when µ < b, if (i) holds then λ2 = min(µ, b) = µ; by (iii) there is a pure slow
vector in C or Z. If it lies in Z, then λ2 equals the Z-channel reading b, conflicting with
λ2 = µ < b; hence it must lie in C, and the reverse chain of Lemma 2.2 gives λ2 = µ.
Conversely, if Eλ2(L) ∩C is nontrivial, the (iii) implies (ii) argument above already gives
ℓ= 0. Statement (v) for b < µ is completely symmetric.


                                      9

<!-- page 10 -->

    (vi) if f ∈Eλ2(L) lay in C, then f is nonzero and f ∈Eλ2(L) ∩C, and (iii) implies
(ii) gives ℓ= 0, contradicting ℓ> 0; symmetrically f cannot lie in Z. Since H = C ⊕Z,
if one of the two components of f were zero, f would lie in the other channel; neither
component may vanish, so both are nonzero.

Status: Proved. Meaning preserved: conditional statement; the conclusion holds only
within the stated premises and is not inherited once the premises fail. Easily misread as:
treating the premises as generally valid, or continuing to cite the statement in a regime
where the premises fail.
   Statement (iii) of Theorem 3.1 only requires that “there exists some slow eigenvector
in a channel”; it does not require the whole second eigenspace to lie in the same channel.
If λ2 has multiplicity, part of Eλ2(L) may be pure C and part mixed; in that case (i)
still holds, since one pure vector suffices. Conversely, if ℓ> 0, no vector in Eλ2(L) lies in
any channel, and the whole eigenspace is supported jointly by the two channels; this is
much stronger than “some given slow vector has nonzero components”, because it holds
for every vector in Eλ2(L). The Schur-complement criteria later in Chapter 3 only decide
whether a pure vector exists; they do not attempt to resolve the support distribution of
vectors within the multiplicity space. When a vector-by-vector resolution is needed, one
should return to a basis of Eλ2(L) or use Lemma 2.3 directly.
   Theorem 3.1 also gives an order often overlooked: when µ < b, losslessness is equiv-
alent to “the slow mode lies in C”, not as trivially as “the slow mode lies in the slower
channel C”.  If λ2 = µ < b, the slow mode must lie in C and by Lemma 2.1 it is a
minimizer on C; but there may be more than one minimizer on C, and the theorem does
not claim that every vector of Eµ(A) is a global slow vector. Conversely, if one only knows
that some vector in Eµ(A) is killed by B (the pure-channel eigenvector of Lemma 2.3),
one only obtains that µ is an eigenvalue of L, not that µ is the minimum eigenvalue of
L. This gap between “an eigenvalue but not the minimum eigenvalue” is precisely where
the counterexample of Theorem 3.3 and the q = 0 versus q > 0 boundary in Theorem 5.2
lie.

3.2  Schur-Complement Criterion Under a Strict Channel

Theorem 3.2. (positive-semidefiniteness criterion via the Schur complement, F-i.) Let
L = [[A, BT], [B, D]] be a real symmetric block matrix, with µ = λmin(A) and b = λmin(D).

Proof. (a) If µ < b, then ℓ= 0 if and only if SC(µ) = A−µI −BT(D−µI)−1B is positive
semidefinite.
   (b) If b < µ, then ℓ= 0 if and only if SZ(b) = D −bI −B(A −bI)−1BT  is positive
semidefinite.
   (c) If µ = b, then ℓ= 0 if and only if L −µI is positive semidefinite; equivalently,
writing E = Eµ(A), F = Eµ(D), E⊥= E ∩C⊥, F ⊥= F ∩Z⊥, one must have both
B|E = 0 and BT|F = 0, and the compression B1 = PF ⊥B|E⊥: E⊥→F ⊥must satisfy,
in the Schur-complement sense, that (A −µI)|E⊥−BT1 ((D −µI)|F ⊥)−1B1 is positive
semidefinite.

Status: Proved. Meaning preserved: conditional statement; the conclusion holds only
within the stated premises and is not inherited once the premises fail. Easily misread as:
treating the premises as generally valid, or continuing to cite the statement in a regime
where the premises fail.



                                      10

<!-- page 11 -->

   Proof. (a) When µ < b, D −µI is positive definite. By Lemma 2.4 (and the stan-
dard statement of Schur-complement inertia in [1, 2]), L −µI is congruent to diag(D −
µI, SC(µ)), so L −µI is positive semidefinite if and only if SC(µ) is positive semidefinite.
Since ℓ= 0 is equivalent to λ2 = min(µ, b) = µ, and λ2 = µ is equivalent to L −µI being
positive semidefinite, part (a) follows.
   (b) is completely symmetric to (a): swap C and Z, replace B by BT, and swap µ
and b to obtain the SZ(b) criterion; b < µ guarantees that A −bI is positive definite, so
Lemma 2.4 applies.
    (c) When µ = b, ℓ= 0 is equivalent to λ2 = µ, and λ2 = µ is equivalent to L −µI
being positive semidefinite, by the definition of the minimum eigenvalue.  Verify the
block conditions below.  Let P = L −µI.  If P  is positive semidefinite, then for any
c ∈E, ⟨(c, 0), P(c, 0)⟩= ⟨c, (A −µI)c⟩= 0; a positive semidefinite operator satisfies that
⟨v, Pv⟩= 0 implies Pv = 0, so P(c, 0) = (0, Bc) = 0, giving Bc = 0, hence B|E = 0.
Symmetrically, for f ∈F, P(0, f) = (BTf, 0) = 0, giving BT|F = 0. Then on all of C, B
can only pass from E⊥into F ⊥; after removing E and F, the block partition of B shrinks
to B1. A −µI  is positive definite on E⊥(since E is the whole zero eigenspace), and
D−µI is positive definite on F ⊥. By Lemma 2.4, the remaining block [[A1, BT1 ], [B1, D1]]
is positive semidefinite if and only if A1 −BT1 D−11 B1 is positive semidefinite. Necessity is
proved.
   Conversely,  if B|E = 0, BT|F = 0, and the above Schur complement is positive
semidefinite, rearrange P according to the orthogonal decompositions C = E ⊕E⊥and
Z = F ⊕F ⊥; the four blocks of P involving E and F are all zero, the remaining block is
positive semidefinite by Lemma 2.4, and the zero blocks on E and F are directly positive
semidefinite by definition. Hence P is positive semidefinite, λ2 = µ, and ℓ= 0.
   In the proof of Theorem 3.2(a), the equivalence “L−µI positive semidefinite iffλ2 = µ”
uses the sentence that when ℓ= 0, min(µ, b) = µ. If µ < b but the minimum did not equal
µ, the logical chain would break; hence the first line of the proof must cite simultaneously
that ℓ= 0 is equivalent to λ2 = min(µ, b) and that µ < b. Conversely, if a reader checks
only that SC(µ) is positive semidefinite without checking whether µ = min(µ, b), the
conclusion remains correct in the µ < b case, because SC(µ) ≥0 already forces λ2 = µ;
in the b < µ case one must use the symmetric SZ(b) and must not misapply SC. This
distinction is counted in three branches µ < b, b < µ, and µ = b in machine-check Path
A, with no overlap between branches.
   Theorem 3.2(a) must be distinguished from a superficially similar condition: the rank
condition “dim ker BE > 0” only guarantees that Eµ(A) ∩ker B is nonzero; it cannot
guarantee that SC(µ) is positive semidefinite. In the three-vertex counterexample L =
[[0, 0, 0], [0, 2, 6], [0, 6, 10]], Eµ(A) = span e1, Be1 = 0, so the pure-kernel condition is
fully satisfied, but the second diagonal entry of SC(µ) is 2 −36/10 = −8/5 < 0, λ2 =  √             √
6−2  13 < 0, and the leakage 2 13−6 > 0. This counterexample has only three degrees
of freedom, showing that the misreading “the rank condition is sufficient” is not a high-
dimensional pathology: second-order coupling already breaks it. Theorem 3.3 harvests
this counterexample into a theorem carrying a forced object.

3.3  Necessity of the Pure-Channel Kernel and the Three-Vertex
    Counterexample

Theorem 3.3. (necessity and non-sufficiency of the pure-channel kernel, F-i.) Let µ < b.

Proof. (a) If ℓ= 0, then Eµ(A) ⊆ker B, i.e. B kills the whole minimum aggregate


                                      11

<!-- page 12 -->

eigenspace.
   (b) Conversely, Eµ(A) ⊆ker B only says that µ is an eigenvalue of L; it does not
imply ℓ= 0. Specifically, the matrix

                        L0 = [[0, 0, 0], [0, 2, 6], [0, 6, 10]]

(with C spanned by the first two coordinates and Z by the third) satisfies Eµ(A) =                        √          √
span e1 ⊆ker B, but µ = 0, b = 10, λ2 = 6 −2  13 < 0, hence ℓ= 2  13 −6 > 0.

Status: Proved. Meaning preserved: conditional statement; the conclusion holds only
within the stated premises and is not inherited once the premises fail. Easily misread as:
treating the premises as generally valid, or continuing to cite the statement in a regime
where the premises fail.
   Proof. (a) Suppose ℓ= 0. By Theorem 3.2(a), SC(µ) = A −µI −BT(D −µI)−1B is
positive semidefinite. Take any c ∈Eµ(A). Then (A −µI)c = 0, so

             cTSC(µ)c = −cTBT(D −µI)−1Bc = −⟨Bc, (D −µI)−1Bc⟩.

Because D −µI is positive definite, its inverse is positive definite, so the right-hand side
is nonpositive; SC(µ) positive semidefinite makes the left-hand side nonnegative. The
two squeeze to ⟨Bc, (D −µI)−1Bc⟩= 0; positive definiteness gives Bc = 0. Since c is
arbitrary, B|Eµ(A) = 0.
   (b) Block L0 according to C = span(e1, e2), Z = span(e3): A = diag(0, 2), D = [10],
B = [0, 6]. Then µ = 0, b = 10, D −µI = 10 > 0, and

               SC(0) = diag(0, 2) −110[[0, 0], [0, 36]] = diag(0, −8/5),

which is not positive semidefinite. Directly compute the characteristic polynomial of L0:                                   √
det(λI −L0) = λ(λ2 −12λ −16), so the eigenvalues are 0 and 6 ± 2  13; the minimum       √                          √    √
is λ2 = 6 −2  13 < 0, while min(µ, b) = 0, hence ℓ= 0 −(6 −2  13) = 2  13 −6 > 0.
There holds Eµ(A) = span e1 and Be1 = 0, so Eµ(A) ⊆ker B holds.
   The proof of Theorem 3.3 does not assume that the eigenvalues of A are simple, nor
that the rank of B is one; in the three-vertex counterexample B happens to be a 1×2 row
vector of rank one, and Eµ(A) is one-dimensional. It therefore shows simultaneously: even
if the minimum eigenspace is one-dimensional and fully killed, as long as the aggregate
space still has a direction coupled strongly enough to Z, SC(µ) can still carry a negative
eigenvalue. Read together with the quadratic law of Theorem 5.2, the negative direction
of SC(µ) = diag(0, 2) −ε2(1/10)[[0, 0], [0, 36]] under small coupling comes from the non-
minimum aggregate direction, not from a direction inside Eµ(A); hence q and “the size of
B on Eµ(A)” are quantities at different levels: q looks only at Bφ, while the negativity
of SC also looks at the action of B on Eµ(A)⊥. In Section 5.3, the W of the degenerate
channel takes only the restriction of B to Eµ(A); it controls the first-order drop of λ2.
If W = 0 but SC(µ) has a negative part, the drop of λ2 is driven by the non-minimum
aggregate direction, and the q > 0 branch of Theorems 5.2 or 5.3 cannot be applied.
  A criterion version of “the pure-channel kernel condition is not sufficient” that does
not rely on numbers is needed. Theorem 3.2(a) already gives the precise criterion: SC(µ)
positive semidefinite. Block SC(µ) according to C = Eµ(A)⊕E⊥to see that the condition
SC(µ) ⪰0 requires not only zero coupling on Eµ(A), but also that the block and Schur
complement of SC(µ) on E⊥be nonnegative.  In the three-vertex counterexample, the
coupling 36/10 in the E⊥direction exceeds the diagonal entry 2, and the condition fails.

                                      12

<!-- page 13 -->

In general, if A −µI is positive definite on E⊥, split B into BE and BE⊥; the block form
of SC(µ) is

         [[−BTER0BE, −BTER0BE⊥], [−BTE⊥R0BE, AE⊥−µI −BTE⊥R0BE⊥]].

Positive semidefiniteness requires the upper-left block to be positive semidefinite (forcing
BE = 0), the lower-right block to be positive semidefinite, and the cross blocks to vanish
accordingly; so “BE = 0” is only the first block condition, and the second block condition
is the account still owed.

3.4  Row-Sum–Schur Criterion

Theorem 3.4. (row-sum–Schur criterion, F-i.) Let L be the graph Laplacian of a finite
connected weighted graph [8, 9]; the vertex set V has n vertices, edge weights wij = wji ≥
0, wii = 0, and H = 1⊥with the standard inner product. Let the partition be C1, . . . , Ck
(k ≥2), |Cα| = nα; let C be the subspace constant on each cluster with total mean zero,
and Z the subspace of cluster-internal zero sums. For vertex i ∈Cα and cluster index
β, define the row sum riβ = Pj∈Cβ wij and the cluster average ¯rαβ = n−1α Pi∈Cα riβ. For
g ∈C (taking value cα on Cα), define

                     (Rg)i = X(riβ −¯rαβ)(cα −cβ),      i ∈Cα.
                                  β

Then R sends C into Z, and R equals PZL|C = B; hence when µ < b, ℓ= 0 if and only
if A −µI −RT(D −µI)−1R is positive semidefinite, where A = PCL|C and D = PZL|Z.
Equivalently, R is assembled directly row by row from the row-sum deviations, without
first computing any eigenvector.

Proof. For i ∈Cα, since wii = 0,

            (Lg)i = X wij(gi −gj) = X X wij(cα −cβ) = X riβ(cα −cβ).
                                j                  β j∈Cβ                  β

The cluster average of (Lg) on Cα is n−1α Pi∈Cα(Lg)i = Pβ ¯rαβ(cα−cβ). Subtracting gives
(Lg)i −avgCα(Lg) = (Rg)i as defined. Since Lg belongs to H = 1⊥, its component on C
is the orthogonal projection constant on each cluster, and its component on Z subtracts
the cluster average cluster by cluster; hence Rg = PZLg = Bg. Since g is arbitrary on
C, R = B as an operator.

Status: Proved. Meaning preserved: the two-way equivalence stated for the row-sum–
Schur criterion; both directions hold on the given class, and dropping either leaves only
a one-way implication.  Easily misread as: using one of the two directions alone as a
sufficient condition.
   After identifying R with B, Theorem 3.2(a) directly gives, when µ < b, that ℓ= 0 if
and only if A−µI−BT(D−µI)−1B is positive semidefinite, i.e. A−µI−RT(D−µI)−1R is
positive semidefinite. The matrix entries of A are given by the inter-cluster total weights
Wαβ = Pi∈Cα,j∈Cβ wij: the energy of g is Pα<β Wαβ(cα −cβ)2, and its norm square is
Pα nαc2α; substituting the zero-mean basis of C gives A. Each row of R contains only riβ
and its cluster average, assembled entirely from weight row sums.
   The relation of Theorem 3.4 to G-2 of Paper S must be stated clearly.  Paper S
asks whether losslessness can be characterized by row sums of the inter-cluster weight


                                      13

<!-- page 14 -->

blocks together with a rank condition. The answer here has two halves.  First,  if the
row-sum condition is understood only as “every row sum is constant”, that is merely a
sufficient condition for R = 0, far from necessary; Paper S already gives an example with
R̸ = 0 still lossless, and Theorem 4.1 of this paper gives another four-vertex minimal
example. Second, if one allows constructing the matrix R from row-sum deviations, the
precise criterion for losslessness is not “some rank being below some number”, but the
positive-semidefinite order RT(D −µI)−1R ≤A −µI; the rank condition B|E = 0 is not
equivalent to it, only a necessary consequence of the positive-semidefinite order. This
answer revises G-2 to “row sums plus Schur positive semidefiniteness”, with a complete
equivalence proof under the strict channel.
   The row-sum criterion also has a directly computable corollary: since D−µI is positive
definite, if B = 0 then SC(µ) = A −µI is positive semidefinite and ℓ= 0; if B̸ = 0 but
the largest eigenvalue of BT(D−µI)−1B does not exceed the smallest positive eigenvalue
of A −µI on Eµ(A)⊥, then SC(µ) can still be positive semidefinite.  This condition,
“coupling strength does not exceed the aggregate residual gap”, is a qualitative reading
of Theorem 3.2(a), in the same direction as the two-channel quadratic bound of Paper S,
but this paper does not treat it as a new quantitative bound; quantitative bounds remain
with the quadratic law of Chapter 5. The q of Chapter 5 and the SC(µ) inequality here are
objects at different levels: the former gives the leading coefficient when ε is fixed small,
the latter gives the exact positive-semidefinite decision at ε = 1; they cannot replace each
other.


4  Minimal Counterexamples and Non-Closure

4.1  Non-Closure Under Refinement: The Four-Vertex Path

Theorem 4.1. (losslessness is not closed under refinement, F-i.) Take the four-vertex
path P4, with vertices in path order 0 −1 −2 −3,  all edge weights 1, L  its graph
Laplacian, and H = 1⊥.  Take the partition P = {{1, 2}, {0, 3}} and its refinement                                 √          √
P ′ = {{1, 2}, {0}, {3}}. Then the readings of P are λ2 = 2 −   2, µ = 2, b = 2 −   2,                    √           √
ℓ= 0; the readings of P ′ are λ2 = 2 −   2, µ = 1, b = 3, ℓ=  2 −1 > 0. Thus refining
a lossless partition can produce positive leakage.

Proof. The characteristic polynomial of the Laplacian of P4 is
                      √       √
                     λ(λ −2)(λ −(2 −  2))(λ −(2 +   2)),
               √     √        √
so the full spectrum is 0, 2 −   2, 2, 2 +   2, and λ2 = 2 −   2.
   For partition P = {{1, 2}, {0, 3}}, C is one-dimensional, spanned by the zero-mean
vector g = (1, −1, −1, 1) (written in vertex order 0, 1, 2, 3), whose two endpoints are equal
and whose two middle vertices are equal. The differences on edges 0 −1, 1 −2, 2 −3
are 2, 0, −2 in order; the energy is 4 + 0 + 4 = 8, the norm square is 4, so the Rayleigh
quotient is 2 and µ = 2. Z is the two-dimensional space of internal zero sums within
each cluster, spanned by v = (0, 1, −1, 0) and w = (1, 0, 0, −1).  Since L is symmetric
on Z, the full graph trace is 4, the eigenvalue on C is 2, and the full spectrum contains  √                      √     √        √
2±   2, the two eigenvalues on Z are exactly 2−  2 and 2+   2; hence b = 2−   2. Thus        √
min(µ, b) = 2 −  2 = λ2 and ℓ= 0.
   For the refinement P ′ = {{1, 2}, {0}, {3}}, C is two-dimensional. It retains the one-
dimensional vector g = (1, −1, −1, 1), whose Rayleigh quotient is 2 and Lg = 2g; the

                                      14

<!-- page 15 -->

other dimension is spanned by u = (1, 0, 0, −1), orthogonal to g.  Direct computation
gives Lu = (1, −1, 1, −1), whose component on Z is −v, so PCLu = Lu + v = u; the
compression eigenvalue on u is 1, hence µ = 1. Z retains only the one-dimensional vector
v = (0, 1, −1, 0) inside cluster {1, 2}; its energy is 1 + 4 + 1 = 6, norm square 2, hence                                 √
b = 3. λ2 remains the second eigenvalue of the full graph, 2 −   2. Thus min(µ, b) = 1         √   √
and ℓ= 1 −(2 −  2) =  2 −1 > 0.

Status: Proved. Meaning preserved: a conclusion with explicit applicability conditions;
it holds only within the stated model and parameter range and is not inherited outside
that range. Easily misread as: an unconditional assertion valid for all models, or reading
a lower bound as an exact value.
   The geometric picture of this example deserves to be written out. Under the coarse
partition P, the slow eigenvector belongs to the fibre channel Z: the partition bundles
the two endpoints of the path in one cluster and the two middle vertices in the other, so
the sign change of the slow mode unfolds inside the two clusters. After refinement splits
the endpoint cluster into two singletons, cluster {1, 2} still retains the middle difference
mode v, whose Rayleigh quotient is 3, while the newly appearing inter-cluster coupling
lowers the minimum eigenvalue of the aggregate channel C to 1. After refinement the           √
slow eigenvector 2 −  2 lies in neither C nor Z, but is mixed; hence ℓ> 0. This shows
that “losslessness” is not decided by the weight graph alone, but is a spectral phenomenon
determined jointly by the weight graph and the partition. Paper S lists this non-closure
as a structural boundary, and Theorem 4.1 gives the four-vertex minimal witness.
   The same fact can be checked from the row-sum criterion (Theorem 3.4).  Under
the coarse partition P, the slow eigenvector of Z kills the minimum direction of B, and
the Schur complement takes zero in the relevant direction; after refinement the new row
sums riβ change, the column space of R expands, and the minimum positive direction of
RT(D−µI)−1R exceeds the minimum residual gap of A−µI, so SC(µ) develops a negative
eigenvalue. This check introduces no new computation; it only shows that Theorem 3.2
and Theorem 4.1 are two formulations of the same mechanism: the former says when
positive semidefiniteness holds, the latter says how it fails on the minimal four-vertex
graph.

4.2  Non-Closure Under Coarsening: The Triangle-Tail Graph

Theorem 4.2. (losslessness is not closed under coarsening, F-i.)  Take a four-vertex
graph G in which vertices 0, 1, 2 form a triangle and vertex 3 connects only to vertex
0, all edge weights 1;  let L be the graph Laplacian and H = 1⊥.  Take the partition
P = {{0}, {1, 2}, {3}} and its coarsening P ′′ = {{0, 1, 2}, {3}} (merging the first three
clusters). Then the readings of P are λ2 = 1, µ = 1, b = 3, ℓ= 0; the readings of P ′′ are
λ2 = 1, µ = 4/3, b = 3, ℓ= 1/3 > 0. Thus coarsening a lossless partition can produce
positive leakage.

Proof. The characteristic polynomial of the Laplacian of G is λ(λ −1)(λ −3)(λ −4); the
full spectrum is 0, 1, 3, 4, and λ2 = 1.
   For partition P = {{0}, {1, 2}, {3}}, C is two-dimensional, written as vertex vector
(x, y, y, z) with zero-mean condition x + 2y + z = 0. Compute the eigenvalues of the
compression on C. Take v1 = (0, 1, 1, −2); it satisfies the zero-mean condition, and direct
computation gives Lv1: the component at vertex 0 is 3 · 0 −1 −1 −(−2) = 0; at vertex 1
is 2 · 1 −0 −1 = 1; at vertex 2 likewise 1; at vertex 3 is (−2) −0 = −2; hence Lv1 = v1,
compression eigenvalue 1. Next take v2 = (−3, 1, 1, 1), zero-mean −3 + 1 + 1 + 1 = 0;

                                      15

<!-- page 16 -->

compute Lv2: vertex 0 is 3(−3) −1 −1 −1 = −12 = 4(−3); vertex 1 is 2 · 1 −(−3) −1 =
4 = 4 · 1; vertex 3 is 1 −(−3) = 4 = 4 · 1; hence Lv2 = 4v2, compression eigenvalue 4. v1
and v2 are linearly independent and span C, so C = span(v1, v2) and µ = min(1, 4) = 1.
Z is spanned by the difference vector v = (0, 1, −1, 0) inside cluster {1, 2}; its energy is
the sum of squared differences on edges 0 −1, 0 −2, 1 −2, 0 −3: 1 + 1 + 4 + 0 = 6, norm
square 2, hence b = 3. Thus min(µ, b) = 1 = λ2 and ℓ= 0.
   For the coarsening P ′′ = {{0, 1, 2}, {3}}, C is one-dimensional, spanned by cluster
values (c, c, c, −3c). Take c = 1; the vector is w = (1, 1, 1, −3), its energy is nonzero
only on bridge edge 0 −3, difference 4, square 16; norm square 1 + 1 + 1 + 9 = 12,
so the compression eigenvalue on C  is 16/12 = 4/3 and µ = 4/3. Z  is the two-
dimensional space of zero sum inside the triangle cluster with zero component at vertex
3, of the form (z0, z1, z2, 0) with z0 + z1 + z2 = 0. The eigenvalues of the projected
compression D are obtained from two directions: the vector (0, 1, −1, 0) with z0 = 0,
z1 = −z2, remains three times itself after L and projection onto Z (direct computation
gives L(0, 1, −1, 0) = (0, 3, −3, 0), the projection keeps it fixed with eigenvalue 3); for
the symmetric vector z = (1, −1/2, −1/2, 0), compute Lz = (4, −3/2, −3/2, −1); the
cluster average is (4 −1.5 −1.5)/3 = 1/3; subtracting the average and setting vertex 3
to zero gives (11/3, −11/6, −11/6, 0) = (11/3)z, hence eigenvalue 11/3. Therefore the
compression eigenvalues on Z are 3 and 11/3, and b = 3. λ2 remains 1, so min(µ, b) = 4/3
and ℓ= 4/3 −1 = 1/3 > 0.

Status: Proved. Meaning preserved: a conclusion with explicit applicability conditions;
it holds only within the stated model and parameter range and is not inherited outside
that range. Easily misread as: an unconditional assertion valid for all models, or reading
a lower bound as an exact value.
   Read together with Theorem 4.1, both directions of non-closure occur at four vertices:
refinement enlarges C and lowers its minimum reading (from 2 to 1) while the full-graph
λ2 stays fixed; coarsening shrinks C and raises its unique reading (from 1 to 4/3) while
the full-graph λ2 stays fixed. The mechanisms of the two failures are symmetric: the
former is “the newly split inter-cluster direction absorbs the slow mode”, the latter is
“the merged-away internal fibre direction can no longer carry the slow mode”.  This
symmetry explains why the phenomenon does not appear at n = 3: the only nontrivial
partition of a three-vertex graph is of type 2 + 1; refined to singleton clusters, C covers
the whole nonzero ground space and the slow mode has nowhere to go; coarsened to a
single cluster, Z covers the whole nonzero ground space and the slow mode again has
nowhere to go.



                                                                                                       1


                  0              1              2              3                         0                            3


                                               √                                   2
          P4: partition {1, 2} | {0, 3} lossless; refinement to {1, 2} | {0} | {3} gives ℓ=  2 −1.



                                                                                                   Triangle-tail: partition {0} | {1, 2} | {3} lossless; coarsening to {0, 1, 2} | {3} gives ℓ= 1/3.

Figure 4.1: The two four-vertex minimal witnesses: path P4 (refinement failure) and triangle-
tail graph (coarsening failure).


   The P partition of Theorem 4.2 has another detail worth recording: the slow eigen-
vector v1 = (0, 1, 1, −2) lies in the aggregate channel C, which is exactly the source of
losslessness. This vector takes cluster values 0 on cluster {0}, 1 on cluster {1, 2}, −2 on


                                      16

<!-- page 17 -->

cluster {3}, with total mean zero; it satisfies Lv1 = v1, so it is the second eigenvector of
the full graph. After merging the three triangle vertices, the aggregate channel C shrinks
to the one-dimensional direction (c, c, c, −3c), and v1 is not in C; the new fibre channel
Z requires zero sum inside the triangle cluster, and the component of v1 on that cluster
sums to 2, so it is not in Z either. At this point the Rayleigh quotient of the C direction w
is 4/3, not equal to 1, so the slow mode lies in neither channel and the leakage is positive.
This explanation corresponds exactly to (iii) of Theorem 3.1: losslessness asks whether
the slow eigenspace meets a channel; coarsening truncates the original intersection, and
leakage appears.

4.3  Minimal Order and Full Enumeration Check

Theorem 4.3. (four-vertex minimality, F-i.) For all connected simple graphs with n ≤3
and all nontrivial partitions (number of clusters k with 2 ≤k ≤n, allowing singleton and
multi-vertex clusters; the single-cluster partition is listed as trivial), neither refinement
nor coarsening of a lossless partition produces positive leakage. Hence the four-vertex
witnesses of Theorems 4.1 and 4.2 attain the minimal order n = 4.

Proof. Check vertex by vertex number. n = 2: the only nontrivial partition is the all-
singleton cluster k = 2, with C = H, Z = {0}, hence λ2 = µ, ℓ= 0; there exists no finer
native nontrivial partition, and coarsening to a single cluster gives C = {0}, Z = H,
b = λ2, still lossless.
   n = 3: the only nontrivial partition is of type 2 + 1 (k = 2), one cluster with two
vertices and the other a singleton.  Refinements of this partition fall into two classes:
splitting the two-vertex cluster into two singletons gives the all-singleton cluster k = 3,
where Z = 0, C = H, hence regardless of the graph, µ = λ2, ℓ= 0; keeping the singleton
cluster and not splitting the two-vertex cluster is not a genuine refinement. The only
coarsening merges the two clusters into one, k = 1: then C = {0} (with one cluster the
zero-mean vector in H is zero), Z = H, hence b = λ2, ℓ= 0. Thus for all connected
graphs with n = 3 (the isomorphism classes are only the path P3 and the complete graph
K3, four connected graphs when counted by labels), refinements and coarsenings of all
nontrivial partitions are lossless with no positive leakage.
   The identities used in the n = 2 and n = 3 checks are: when C = H, µ = λ2;
when Z = H, b = λ2; when C = {0}, µ = +∞by convention and the minimum takes
b = λ2.  All three cases directly give ℓ= 0 without classifying the graph. For n = 4,
Theorems 4.1 and 4.2 each give one instance of a lossless partition whose refinement or
coarsening produces positive leakage, so the minimal order is 4.

Status:  Proved.  Meaning preserved:  the branch that holds under the preliminary
hypotheses of Section 4.3; easily misread as an unconditional conclusion after removing
those hypotheses.
   To make “four-vertex minimality“ recomputable, machine-check Path D exhaustively
enumerates all connected simple graphs and all partitions with n = 4:  there are 38
connected graphs, each four-vertex set has 13 nontrivial partitions (7 with k = 2, 6 with
k = 3), giving 494 pairs in total, of which 170 are lossless; among all refinement edges
of these lossless pairs there are 252 refinement edges, 72 failing, witnessed by 36 graphs
and partitions; among all coarsening edges there are 216 coarsening edges, 36 failing,
witnessed by 18 pairs. The n = 3 enumeration gives 12 pairs (4 labeled connected graphs
times 3 two-cluster partitions), of which 6 are lossless, 0 refinement failures, 0 coarsening
failures. Here “failure” means the original pair is lossless while the refined or coarsened


                                      17

<!-- page 18 -->

pair has positive leakage; the failing-edge count does not deduplicate different partitions
of the same graph, and the witness count is deduplicated by graph–partition pair. All
counts come from the locked file u_check_d.json, and Appendix B lists the field names
and values.
   The significance of the minimal-order theorem does not lie in the trivial comparison
“4 is larger than 3”, but in ruling out the conjecture that non-closure is due to “the
graph being too complicated”: four-vertex connected graphs already suffice to produce
minimal counterexamples in both directions, and the full check for n ≤3 gives zero
failures. This supplies a baseline for corresponding problems on non-invertible graphs or
hypergraphs:  if similar non-closure is found in a non-invertible example with n ≤5, it
must first be distinguished from the four-vertex simple-graph baseline; if none is found in
a non-invertible model with n = 4, the minimal order may shift upward, and the order of
this theorem cannot be copied directly. Theorem 4.3 is proved only for symmetric L and
the standard inner product; four-vertex minimality is not extrapolated to non-symmetric
or non-invertible compressions.


5  Exact Reduction and the Quadratic Leakage Law
   Under Small Coupling

5.1  The Exact Schur Root

This section fixes µ = λmin(A) and b = λmin(D), and assumes the strict channel µ < b.
For a real parameter ε, define L(ε) = [[A, εBT], [εB, D]], and write λ2(ε) = λmin(L(ε)),
ℓ(ε) = min(µ, b) −λ2(ε) = µ −λ2(ε). Note that A and D do not change with ε, so the
two channel readings µ and b are fixed; what changes is the global minimum eigenvalue
λ2(ε). Also, since (c, 0) has Rayleigh quotient ⟨c, Ac⟩= µ for any c ∈Eµ(A), λ2(ε) ≤µ
and ℓ(ε) ≥0. Below, λ2(ε) is first characterized precisely as a zero of a matrix function,
without assuming ε small, nor the rank of B, nor the multiplicity of the eigenvalues of A
or D.

Theorem 5.1. (exact Schur root, F-i.) Let µ < b. For λ < b define
                     S(λ, ε) = A −λIC −ε2BT(D −λIZ)−1B.

Then for every real ε, the map λ 7→λmin(S(λ, ε)) is continuous and strictly decreasing
on (−∞, b), and there exists a unique λ∗(ε) ∈(−∞, µ] with λmin(S(λ∗(ε), ε)) = 0. This
λ∗(ε) equals λ2(ε), the minimum eigenvalue of L(ε).

Proof. Proof. Fix ε and λ < b. D −λI is positive definite, so S(λ, ε) is defined and
real symmetric. By inertia of the Schur complement (Lemma 2.4 and [1, 3]), L(ε) −λI
is congruent to diag(D −λI, S(λ, ε)); in particular, L(ε) −λI is positive semidefinite if
and only if S(λ, ε) is positive semidefinite, and L(ε) −λI is singular if and only if S(λ, ε)
is singular (because D −λI is positive definite and invertible).
   Continuity: D −λI  is continuously invertible on λ < b, its inverse is continuous,
so S(λ, ε) is continuous in λ; the minimum eigenvalue of a real symmetric matrix is a
continuous function of its matrix entries, so λ 7→λmin(S(λ, ε)) is continuous.
    Strict decrease: differentiating for λ < b, d(D −λI)−1/dλ = (D −λI)−2, hence

                      dS
                  = −IC −ε2BT(D −λI)−2B.
                      dλ

                                      18

<!-- page 19 -->

The second term is positive semidefinite, so dS/dλ is negative definite; thus for λ1 < λ2,
S(λ1, ε)−S(λ2, ε) is positive definite, and λmin(S(λ1, ε)) > λmin(S(λ2, ε)). Strict decrease
holds.
   Endpoint behavior: as λ →−∞, the minimum eigenvalue of A −λIC tends to +∞,
while the norm of ε2BT(D −λI)−1B tends to 0, so λmin(S(λ, ε)) →+∞. At λ = µ, take
a unit φ ∈Eµ(A); then

⟨φ, S(µ, ε)φ⟩= ⟨φ, (A −µI)φ⟩−ε2⟨Bφ, (D −µI)−1Bφ⟩= −ε2⟨Bφ, (D −µI)−1Bφ⟩≤0,

so λmin(S(µ, ε)) ≤0. By continuity and the intermediate value theorem there exists
λ∗≤µ with λmin(S(λ∗, ε)) = 0; strict decrease guarantees uniqueness.
   Finally identify λ∗= λ2(ε). At λ = λ∗, S(λ∗, ε) is positive semidefinite and singular,
and D −λ∗I is positive definite; by congruence, L(ε) −λ∗I is positive semidefinite and
singular, so λ∗is an eigenvalue of L(ε). For λ < λ∗, strict decrease gives λmin(S(λ, ε)) > 0,
i.e. S(λ, ε) is positive definite; again by congruence, L(ε) −λI is positive definite. Hence
λ∗lies below all other eigenvalues of L(ε), and λ∗= λ2(ε).

Status: Proved.  Meaning preserved:  existence of the stated object under the given
hypotheses; existence itself carries neither constructibility nor uniqueness. Easily misread
as: explicit constructibility, computability, or uniqueness.
   Theorem 5.1 still holds for arbitrarily large ε as long as µ < b; this deserves emphasis
because the quadratic law below holds only for small ε, but the exact reduction itself
has no small-ε restriction. As ε →±∞, the ε2 term in S(λ, ε) dominates, and λ∗(ε) can
lie far below µ, even tending to −∞; then ℓ(ε) = µ −λ2(ε) →+∞, the two channel
readings stay fixed while the global reading is dragged away by the coupling term. This
picture, “readings fixed, leakage unbounded”, shows that ℓis not the difference of the
two channel readings, but the gap of the global minimum relative to the channel lower
bound, consistent with the variational definition of Chapter 2.
     If µ = b, the proof of Theorem 5.1 applies similarly:  for λ < b = µ, D −λI  is
still positive definite and S is well defined; at λ = µ = b, D −λI is singular and the
inverse cannot be taken directly. If the exact reduction at equal channels is needed, the
singular direction of D −λI can be split off separately and handled by the block split of
Theorem 3.2(c). The expansions of Sections 5.2 and 5.3 both assume µ < b and do not
use the inverse of S at equal channels.

5.2  Quadratic Law in a Simple Channel

Theorem 5.2. (simple-channel quadratic law, F-i.)  Let µ < b and Eµ(A) = span φ,
∥φ∥= 1. Write R0 = (D −µI)−1 and q = ⟨Bφ, R0Bφ⟩= ∥R1/20 Bφ∥2 ≥0. Then for
sufficiently small |ε|:

Proof. (a) λ2(ε) = µ −qε2 + O(ε4), and ℓ(ε) = qε2 + O(ε4).
   (b) q = 0 if and only if Bφ = 0; in this case φ is an exact eigenvector of L(ε) for
every ε (with eigenvalue µ), and ℓ(ε) = 0 for sufficiently small |ε|.
   (c) If q > 0, then for sufficiently small nonzero ε, ℓ(ε) > 0.

Status: Proved. Meaning preserved: conditional statement; the conclusion holds only
within the stated premises and is not inherited once the premises fail. Easily misread as:
treating the premises as generally valid, or continuing to cite the statement in a regime
where the premises fail.


                                      19

<!-- page 20 -->

   Proof. By Theorem 5.1, λ2(ε) is the root of λmin(S(λ, ε)) = 0. At ε = 0, S(λ, 0) = A−
λIC, whose minimum eigenvalue is zero at λ = µ and, because Eµ(A) is one-dimensional,
simple; by the implicit function theorem, λ2(ε) is analytic near ε = 0. A direct expansion
also works: set v(ε) = φ + εw + ε2u + · · · , λ(ε) = µ + c2ε2 + c3ε3 + · · · , and normalize
so that ⟨φ, v(ε)⟩= 1; then the ε and higher-order terms in the C-component of v are
orthogonal to φ.
   Expand L(ε)v = λv in ε.  Order zero: Aφ = µφ, already true.  First order: the
C-component is (A −µI)wC = 0; with normalization take wC = 0. The Z-component
is (D −µI)wZ + Bφ = 0, so wZ = −R0Bφ. Second order: the C-component is (A −
µI)uC +BTwZ −c2φ = 0; taking the inner product with φ, the first term vanishes because
(A −µI)φ = 0, giving ⟨φ, BTwZ⟩−c2∥φ∥2 = 0, hence c2 = ⟨Bφ, wZ⟩= −⟨Bφ, R0Bφ⟩=
−q. Therefore λ(ε) = µ −qε2 + O(ε3).
   Parity:  let U = diag(IC, −IZ).  Direct computation gives UL(ε)U = L(−ε):  the
BT and B entries acquire a minus sign. Thus L(−ε) and L(ε) are orthogonally similar
and have the same spectrum; on the analytic branch λ(ε) = λ(−ε), so all odd-order
terms vanish, c3 = 0, and the remainder is O(ε4). Hence λ2(ε) = µ −qε2 + O(ε4) and
ℓ(ε) = qε2 + O(ε4).
   (b) q = ⟨Bφ, R0Bφ⟩and R0 is positive definite, so q = 0 iff Bφ = 0. If Bφ = 0, then
L(ε)(φ, 0) = (Aφ, εBφ) = (µφ, 0), so µ is an eigenvalue of L(ε) for every ε. To see that
it is the global minimum for small ε: by the root criterion of Theorem 5.1, at λ = µ,
λmin(S(µ, ε)) = 0 and the kernel contains φ; at ε = 0 the eigenvalues of S(µ, 0) = A −µI
on Eµ(A)⊥have a positive lower bound δ1 > 0; when |ε| is small enough, the norm of
ε2BTR0B is less than δ1/2, so the compression of S(µ, ε) on φ⊥remains positive definite,
the unique zero eigenvalue of λmin(S(µ, ε)) = 0 lies in the φ direction, and the strictly
decreasing root is µ; hence λ2(ε) = µ and ℓ(ε) = 0.
    (c) When q > 0, the leading term qε2 of the expansion is positive, so a sufficiently
small nonzero ε gives ℓ(ε) > 0.
   The “small ε” qualification of Theorem 5.2 cannot be dropped.  If Bφ = 0 but B
has nonzero action on Eµ(A)⊥, then as |ε| grows, another coupling branch may lower
some eigenvalue below µ, turning µ from the global minimum into the second eigenvalue
and changing ℓfrom zero to positive. This phenomenon, “the local eigenvector persists
but the global minimum changes hands”, agrees in direction with the counterexample
of Theorem 3.3: existence of a pure-channel eigenvalue only guarantees that µ is in the
spectrum, not that µ stays the minimum. The exact Schur root of Section 5.1 gives
the criterion:  at small ε, λmin(S(µ, ε)) = 0 and the remaining directions are positive
definite, root µ; as ε grows to a critical value, S(µ, ε) may develop a negative eigenvalue
on Eµ(A)⊥, and the root drops below µ. This critical value is not determined by q alone,
but by the whole spectrum of S(µ, ε); this paper gives no closed form for the global
critical value and lists it as part of U-2.
   Read together with the two-channel quadratic bound of Paper S, the advance of this
paper is that the coefficient is identified precisely as q, rather than only the order O(ε2)
being given. The second-order bound of Paper S is an upper-bound-type estimate from
the Rayleigh quotient and the cross-block norm; its coefficient contains coarse quantities
such as ∥B∥and the spectral gap. The q here is the exact leading coefficient, equal to
the square of Bφ weighted by the inverse of D −µI. Their numerical relation generally
has no fixed order:  if φ happens to lie in the kernel of B, then q = 0, while the upper-
bound estimate may still give a positive coefficient, so the upper bound is not tight; if
Bφ concentrates in the small-eigenvalue direction of D, q can exceed some normalized


                                      20

<!-- page 21 -->

value coarsely estimated from ∥B∥. Hence this paper does not treat the quadratic bound
of Paper S as a corollary of q, nor q as an improvement of the Paper S upper bound;
the two answer different questions: one gives a uniform upper bound, the other gives the
exact leading term of a simple channel.
   The scaling properties of q must also be written out.  If B is replaced by cB, then q
multiplies by c2, and the expansion still holds; if an orthogonal change of basis is made
on C and Z, q as a scalar is invariant, because φ becomes the corresponding unit vector
after rotation, and Bφ and R0 transform together. If the minimum eigenvalue µ of A is
translated by s and D is translated by s so that µ and b shift together, then D −µI is
unchanged and q is unchanged; this shows that q depends only on the channel reading
difference b −µ and the relative structure of B and D, not on the overall translation.
Replacing ε by −ε leaves q and the spectrum unchanged, consistent with parity. A time-
reversal sign change only alters the sign of B, and since q contains only BTR0B, it too
is unchanged.

5.3  Quadratic Law in a Degenerate Channel

Theorem 5.3. (degenerate-channel quadratic law, F-i.) Let µ < b, and let E = Eµ(A)
have dimension d ≥2. Let B|E  : E →Z be the restriction of B to E, and define the
positive semidefinite operator W = (B|E)∗R0(B|E) on E, i.e.

                           ⟨u, Wv⟩= ⟨Bu, R0Bv⟩     (u, v ∈E),

with R0 = (D −µI)−1. Write q2 = λmax(W) ≥0. Then for sufficiently small |ε|:

Proof. (a) λ2(ε) = µ −q2ε2 + O(ε4), and ℓ(ε) = q2ε2 + O(ε4).
   (b) q2 = 0 if and only if B|E = 0 (i.e. B kills the whole Eµ(A)); in this case every
vector of E is an exact eigenvector of L(ε) for every ε, with eigenvalue µ, and ℓ(ε) = 0
for sufficiently small |ε|.
   (c) If q2 > 0, then for sufficiently small nonzero ε, ℓ(ε) > 0.

Status: Proved. Meaning preserved: conditional statement; the conclusion holds only
within the stated premises and is not inherited once the premises fail. Easily misread as:
treating the premises as generally valid, or continuing to cite the statement in a regime
where the premises fail.
   Proof. At ε = 0, λ = µ is a d-fold eigenvalue of L(0) = diag(A, D). L(ε) is a real-
analytic symmetric matrix family in ε; by the finite-dimensional real-analytic perturba-
tion theorem, near ε = 0 there are d analytic eigenvalue branches λj(ε) (j = 1, . . . , d)
taking the value µ at ε = 0, while the remaining eigenvalues stay at a positive distance
from µ. Moreover, U = diag(IC, −IZ) gives L(−ε) = UL(ε)U, so λ2(ε) = λ2(−ε). To
avoid asserting an unverified branch-by-branch parity for multiplicity branches, use the
Schur root of Theorem 5.1: since µ < b, λ2(ε) is the unique root of λmin(S(λ, ε)) = 0,
and S(λ, ε) = A −λI −ε2C(λ) with C(λ) = BT(D −λI)−1B depends on ε only through
η = ε2. At (λ, η) = (µ, 0), the zero eigenvalue of A −µI is simple and the remaining
directions have a positive gap, and C(λ) is analytic near λ = µ; the implicit function
theorem gives that the root λ2 is an analytic function of η; substituting back η = ε2
gives λ2(ε) = µ + c2ε2 + c4ε4 + · · · , without first assuming that the singular eigenvector
branches are even one by one. The effective operator below then gives c2 = −q2.
   For any analytic eigenvector v(ε) = φ+εw+ε2u+· · · normalized at ε = 0, with φ ∈E
a unit vector, write λ(ε) = µ + c2ε2 + O(ε3) (the first-order term vanishes by symmetry;


                                      21

<!-- page 22 -->

writing a general c1ε also works, and the first-order equation below forces c1 = 0). Expand
the equation: first-order C-component (A−µI)wC −c1φ = 0; inner product with φ gives
c1 = 0; first-order Z-component (D −µI)wZ + Bφ = 0, so wZ = −R0Bφ. Second-order
C-component (A−µI)uC+BTwZ−c2φ = 0; inner product with φ, the first term vanishes,
giving c2 = ⟨Bφ, wZ⟩= −⟨φ, Wφ⟩. Hence the first nontrivial coefficient of every branch
is −⟨φ, Wφ⟩, where φ must also satisfy the projection equation PEBTwZ = c2φ; since
PEBTwZ = −Wφ, φ must be an eigenvector of W and c2 equals −ν, where ν is the
corresponding eigenvalue of W.
  W is a real symmetric positive semidefinite operator on E, with d nonnegative eigen-
values ν1 ≥ν2 ≥· · · ≥νd ≥0 and corresponding eigenvectors φ1, . . . , φd. Take ν1 = q2
and unit φ1 to obtain an analytic branch λ1(ε) = µ −q2ε2 + O(ε4) (parity removes the
cubic term). The leading terms of the other branches are µ−νjε2; since νj ≤q2, and µ is
the limit at ε = 0 of the whole d-fold root, these branches together with λ1 give exactly
the d eigenvalues splitting off from µ. The remaining eigenvalues not split from µ stay
a positive distance δ > 0 from µ at ε = 0, depend continuously on ε, and remain above
the smallest branch µ −q2ε2 + O(ε4) for small enough |ε|. Hence the smallest in the full
spectrum is λ1, i.e. λ2(ε) = µ −q2ε2 + O(ε4) and ℓ(ε) = q2ε2 + O(ε4).
   (b) q2 = λmax(W) = 0 iff W = 0; since R0 is positive definite, W = 0 iff Bφ = 0
for all φ ∈E, i.e. B|E = 0. Then for any φ ∈E, L(ε)(φ, 0) = (Aφ, εBφ) = (µφ, 0), so
every vector of E is an exact eigenvector for every ε, with eigenvalue µ. To prove that µ
is the global minimum for small ε: as in Theorem 5.2(b), S(µ, ε) = A −µI −ε2BTR0B
is zero on E, positive definite with a positive lower bound on E⊥at ε = 0, and remains
positive definite for small |ε|; hence the unique zero direction of λmin(S(µ, ε)) = 0 is E,
the strictly decreasing root is µ, λ2(ε) = µ, and ℓ= 0.
    (c) When q2 > 0, the leading term q2ε2 of the expansion is positive, and small nonzero
ε gives ℓ> 0.
   The proof of Theorem 5.3 uses the sentence that the remaining eigenvalues stay a
positive distance from µ at ε = 0.  Strictly, the minimum eigenvalue of A on E⊥is
µA′ > µ, the minimum eigenvalue of D is b > µ, and the smaller of the two gives the
positive distance; since L(0) = diag(A, D) is block diagonal, its eigenvalues different from
µ are precisely the eigenvalues of A on E⊥plus all eigenvalues of D, all strictly above
µ. Under analytic perturbation these n −d eigenvalues remain above µ + δ/2 for small
enough ε, while the d eigenvalues splitting from µ are at most µ (because the Rayleigh
quotient gives λ2 ≤µ), so they do not exceed µ + δ/2. Comparing the lower bounds, the
minimum must lie among the d branches; comparing the leading terms −νjε2 of the d
branches, the largest νj gives the minimum. This comparison also shows that even if W
has a multiple largest eigenvalue, the leading term of the minimum branch is still −q2ε2;
multiplicity only causes higher-order splitting and does not affect the ε2 coefficient.
     If the largest eigenvalue of W has multiplicity, the O(ε4) term may exhibit more com-
plicated structure due to degeneracy; this paper locks only the leading term q2 and gives
no formula for the multiplicity splitting of ε4. This agrees with the boundary of Paper T:
Paper T already notes that higher-order degeneracy requires additional parameters; this
paper writes the first- and second-order leading terms clearly, and registers the splitting
of branches of order three and above as residual U-2.  If the largest eigenvector of W is
not unique, q2 is still the largest eigenvalue and the coefficient of the expansion is unique;
choosing a different largest eigenvector changes only the basis of the O(ε4) term, not the
ε2 coefficient of λ2. Machine-check Path B checks the leading-term error on 120 simple-
channel samples and 60 degenerate samples; the error upper bound on the degenerate


                                      22

<!-- page 23 -->

samples is compatible with O(ε4); see Appendix B for the numbers.
   The connection to equal channels µ = b must also be written out. When µ = b, D−µI
has no positive definite inverse, and W and q2 are undefined; a quadratic law may still
hold under small ε, or linear splitting may appear, depending on the coupling of Eµ(A)
and Eµ(D) through B. The block condition of Theorem 3.2(c) gives the losslessness
decision at ε = 0, but the leading term at ε̸ = 0 must be expanded separately in the case
of a singular D−λI; the limit of the formulas of Section 5.3 cannot be taken. This equal-
channel perturbation problem is registered as residual U-1; this paper gives no formula
and does not claim that the quadratic law extends continuously to µ = b.


6  Module Readings of the Non-Invertible 2 by 2
   Compression

6.1  Closed Form of the Spectral Radius

The previous two chapters assume L symmetric, so the spectrum is real and can be
ordered by the minimum eigenvalue. The non-invertible compression is no longer symmet-
ric: the slow mode is controlled by the spectral radius, and the minimum eigenvalue loses
its meaning. The G-3 boundary of Paper S points out that the Dirichlet module reading
of an arbitrary non-invertible chain has no uniform closed form; this paper closes that
boundary locally only on the 2×2 real matrix, giving a fully computable spectral radius,
unit-circle criterion, and skew-perturbation exceptional point. Let M = [[a, b], [c, d]] be a
real 2×2 matrix, with τ = a+d, δ = ad−bc, ∆= τ 2 −4δ. The characteristic polynomial                         √
of M is z2 −τz + δ, and the eigenvalues are (τ ±  ∆)/2 (a complex conjugate pair when
∆< 0).

Theorem 6.1. (closed form of the spectral radius of a real 2 × 2 matrix, F-i.)  For
M = [[a, b], [c, d]], the spectral radius

                   ρ(M) = max{|z| : det(zI −M) = 0}
                 √                 √
satisfies: if ∆< 0, then ρ(M) =   δ; if ∆≥0, then ρ(M) = (|τ| +  ∆)/2.
                        √
Proof.  If ∆< 0, the two eigenvalues are (τ ± i  −∆)/2, and their squared modulus is

                              τ 2 −∆    τ 2 −(τ 2 −4δ)
                     =         = δ.
                            4           4

∆< 0 implies δ > τ 2/4 ≥0, so δ is a positive real number; the two eigenvalues have            √
equal modulus and ρ =   δ.           √
     If ∆≥0, set s =  ∆≥0; the two real eigenvalues are (τ + s)/2 and (τ −s)/2. For
any real τ and s ≥0, max(|τ + s|, |τ −s|) = |τ| + s:  if τ ≥0, then |τ + s| = τ + s and
|τ −s| ≤τ + s; if τ < 0, then |τ −s| = |τ| + s and |τ + s| ≤|τ| + s. Dividing by 2 gives            √
ρ = (|τ| + s)/2 = (|τ| +  ∆)/2.

Status: Proved. Meaning preserved: conditional statement; the conclusion holds only
within the stated premises and is not inherited once the premises fail. Easily misread as:
treating the premises as generally valid, or continuing to cite the statement in a regime
where the premises fail.


                                      23

<!-- page 24 -->

   Theorem 6.1 also supplies a continuity check: as ∆→0, the ∆≥0 branch gives                         √
                            q(|τ| + 0)/2 = |τ|/2, and the ∆< 0 branch gives   δ =   τ 2/4 = |τ|/2; the two branches
are continuous at the zero discriminant. This shows that splicing the real-spectrum and
complex-spectrum branches at the triangular boundary ∆= 0 produces no jump, but                               √
the derivative generally changes sign or diverges, because the  ∆term has a square-root
singularity at ∆= 0. Theorem 6.3 will show that this singular point corresponds to an
exceptional point of the matrix:  after the two real eigenvalues meet at the boundary,
they turn into a conjugate complex pair, and the spectral radius changes from |τ|/2 to
√δ0 + γ2, with different slopes on the two sides of the boundary.

6.2  Schur–Cohn Unit-Circle Criterion

Theorem 6.2. (2 × 2 Schur–Cohn criterion, F-i.) For M = [[a, b], [c, d]], the spectral
radius ρ(M) < 1 if and only if |δ| < 1 and |τ| < 1 + δ.

Proof. The spectral radius being below 1 is equivalent to both roots of the characteristic
polynomial p(z) = z2 −τz + δ lying in the unit disk; the second-order form of the Schur–
Cohn criterion appears in [10].  Prove by two branches according to the discriminant
∆.                  √
     If ∆< 0, by Theorem 6.1, ρ =   δ, and ∆< 0 guarantees δ > τ 2/4 ≥0, so ρ < 1 iff              √               √          √
δ < 1. If δ < 1, then from 2  δ < 1 + δ (equivalent to (1 −   δ)2 > 0) and |τ| < 2  δ one
obtains |τ| < 1+δ; hence under ∆< 0, ρ < 1 implies |δ| < 1 and |τ| < 1+δ. Conversely,                     √
if |δ| < 1 and ∆< 0, then δ < 1 and ρ =   δ < 1.
     If ∆≥0, let the two real roots be r1 ≤r2. ρ < 1 is equivalent to −1 < r1 ≤r2 < 1.
Then p(1) = (1−r1)(1−r2) > 0, i.e. 1−τ+δ > 0, so τ < 1+δ; p(−1) = (1+r1)(1+r2) > 0,
i.e. 1 + τ + δ > 0, so τ > −(1 + δ); also |δ| = |r1r2| < 1. Necessity is proved.
   Conversely, assume |δ| < 1 and |τ| < 1 + δ; under ∆≥0, prove that both roots lie in
(−1, 1).  If r2 ≥1: when r1 < 1, p(1) = (1 −r1)(1 −r2) ≤0, conflicting with p(1) > 0;
when r1 ≥1, δ = r1r2 ≥1, conflicting with |δ| < 1. Hence r2 < 1.  If r1 ≤−1: when
r2 > −1, p(−1) = (1 + r1)(1 + r2) ≤0, conflicting with p(−1) > 0; when r2 ≤−1,
δ = r1r2 ≥1, conflicting with |δ| < 1. Hence r1 > −1. Thus −1 < r1 ≤r2 < 1 and
ρ < 1.

Status: Proved. Meaning preserved: the two-way equivalence stated for the 2×2 Schur–
Cohn criterion; both directions hold on the given class, and dropping either leaves only
a one-way implication.  Easily misread as: using one of the two directions alone as a
sufficient condition.
   The condition of Theorem 6.2 can be rewritten as a reading of two diagonal reductions:
|δ| < 1 controls the determinant, |τ| < 1+δ controls the trace. For a nonnegative matrix
M with δ ≥0, the latter condition is equivalent to τ < 1+δ (since |τ| = τ if nonnegative);
in this case |δ| < 1 and τ < 1 + δ are exactly the necessary and sufficient conditions for
the spectral radius of a nonnegative 2 × 2 matrix to be below 1. For an M containing
negative entries, the absolute value |τ| must be retained, because when τ < −(1 + δ)
both eigenvalues lie on the negative half-axis and the spectral radius can still exceed 1.
This sign detail is the easiest place to miss when carrying the Schur–Cohn condition from
nonnegative matrices to general real matrices; this paper keeps the absolute value in the
theorem statement, and the 3000 random real matrices of machine-check Path D check
item by item with no failure.
   Reading Theorem 6.2 together with Theorem 6.1 gives another equivalent form of               √
ρ < 1:  if ∆< 0, then ρ =   δ < 1 is equivalent to δ < 1; ∆< 0 automatically gives

                                      24

<!-- page 25 -->

          √
δ > 0, and |τ| < 2  δ; the latter condition is compatible with |τ| < 1 + δ when δ < 1,     √               √                √
because 2  δ ≤1+δ. If ∆≥0, ρ = (|τ|+  ∆)/2 < 1 is equivalent to |τ|+ ∆< 2; when
δ < 1, this inequality is equivalent to |τ| < 1 + δ (verified by squaring both sides). The
two branches unify under δ < 1 and |τ| < 1 + δ into a single criterion, so Theorem 6.2
does not need to split the real and complex spectra first. This unity is special to the
2 × 2 model; the stability domain of a third-order or higher non-invertible matrix cannot
be characterized by only two inequalities on trace and determinant, and this paper does
not extrapolate the 2 × 2 criterion to third order.

6.3  Exceptional Point of the Skew-Symmetric Perturbation

Theorem 6.3. (skew-symmetric perturbation and exceptional point, F-i.) Let a, b, d be
real numbers, δ0 = ad−b2, ∆0 = (a−d)2 +4b2, and g = b2 +(a−d)2/4 = ∆0/4 ≥0. For
the background on exceptional points and pseudospectra, see [11, 12]. For a real parameter
γ define
                     M(γ) = [[a, b + γ], [b −γ, d]].

Then:
Proof. (a) The trace of M(γ) is identically τ = a + d, the determinant is δ(γ) = δ0 + γ2,
and the discriminant is ∆(γ) = ∆0 −4γ2.
   (b)  If g >  0, then for |γ| < √g, M(γ) has two distinct real eigenvalues (τ ±
√∆0 −4γ2)/2; at |γ| = √g, the eigenvalue τ/2 has algebraic multiplicity two, M(γ)
is non-scalar and hence defective, with only one linearly independent eigenvector; for
|γ| > √g, the eigenvalues are the conjugate complex pair τ/2 ± (i/2)√4γ2 −∆0, the
spectral radius is ρ(γ) = √δ0 + γ2, and on this branch ρ(γ) increases strictly with |γ|.
   (c) If g = 0, then a = d, b = 0, and M(γ) = [[a, γ], [−γ, a]]; at γ = 0 it is the scalar
matrix aI, and for  γ̸ = 0 the eigenvalues are a ± i|γ| with spectral radius √a2 + γ2 =
√δ0 + γ2.

Status: Proved. Meaning preserved: conditional statement; the conclusion holds only
within the stated premises and is not inherited once the premises fail. Easily misread as:
treating the premises as generally valid, or continuing to cite the statement in a regime
where the premises fail.
   Proof. (a) Direct computation: tr M(γ) = a + d; det M(γ) = ad −(b + γ)(b −γ) =
ad −b2 + γ2 = δ0 + γ2; ∆(γ) = τ 2 −4δ(γ) = τ 2 −4δ0 −4γ2 = ∆0 −4γ2, where
∆0 = τ 2 −4δ0 = (a + d)2 −4(ad −b2) = (a −d)2 + 4b2 was used.
   (b) Classify directly by the sign of ∆(γ): for |γ| < √g, ∆> 0, and the real-spectrum
branch of Theorem 6.1 gives two distinct real eigenvalues; at |γ| = √g, ∆= 0 and the
eigenvalue τ/2 has algebraic multiplicity two; if M(γ) were diagonalizable it would have
to be a scalar matrix, but g > 0 guarantees that the sum of squares under the square
root is not all zero, at most one off-diagonal entry can be zero while the other is nonzero,
so M(γ) is non-scalar and the double root corresponds to a single eigenvector, a defective
matrix. For |γ| > √g, ∆< 0, the eigenvalues are a conjugate complex pair whose squared
modulus is δ(γ) = δ0 + γ2 (by the complex-spectrum branch of Theorem 6.1, ∆< 0
automatically guarantees δ(γ) > 0); the spectral radius is √δ0 + γ2. Differentiating this
branch with respect to |γ| gives ρ′(|γ|) = |γ|/√δ0 + γ2 > 0 (when |γ| > √g > 0), so it is
strictly increasing.
    (c) When g = 0, b = 0 and a = d; direct substitution gives off-diagonal entries γ and
−γ, and characteristic polynomial (z −a)2 +γ2; hence at γ = 0 it is scalar, and for γ̸ = 0
the eigenvalues are a ± i|γ| with modulus √a2 + γ2 = √δ0 + γ2.

                                      25

<!-- page 26 -->

   The boundary between Theorem 6.3 and the symmetric skew perturbation [[a, b +
γ], [b + γ, d]] must be written out in the text. In the symmetric case the discriminant
is ∆(γ) = (a −d)2 + 4(b + γ)2 ≥(a −d)2 ≥0, no complex eigenvalue appears for any
γ, and the spectral radius is given by the real-spectrum branch of Theorem 6.1; when
b + γ crosses zero, the two real eigenvalues exchange order, but no defective complex pair
appears. In the skew-symmetric case the discriminant contains −4γ2, so a finite critical
value √g exists, and beyond it the spectrum enters the complex domain. This distinction,
“symmetric coupling only changes the real spectrum, skew-symmetric coupling can create
an exceptional point”, is the most concrete structural information the G-3 boundary gives
on the 2 × 2 model.
   The local expansion near the critical point can be written more finely: set γ = √g +η
(g > 0); then
           ∆(γ) = ∆0 −4(g + 2√g η + η2) = −8√g η −4η2 ≈−8√g η.

                                     qWhen η < 0, ∆≈8√g|η|, and the real eigenvalues split as τ/2 ±                                                                      2√g|η|; when
η > 0, the imaginary part is ±q 2√g η.  The shift of the eigenvalues on either side
relative to τ/2 is of order |η|1/2, not of order η; this shows that near an exceptional point
the spectrum has square-root sensitivity to the perturbation parameter, and in numerical
computation, if eigenvalues are solved at finite precision near the critical point, numerical
instability appears as eigenvalue pairing flips with the sign of η. This paper does not
prove a numerical stability theorem; it records the local behavior as a direct corollary of
Theorem 6.3, for use in the machine-check slope comparison of Appendix B.


                               Im λ





                                                                     γ
         −√g                                 √g


                                  exceptional point

         Real branches meet at |γ| = √g; beyond it a conjugate complex pair.


Figure 6.1: Exceptional-point bifurcation of the skew-symmetric perturbation M(γ): two real
eigenvalues meet at |γ| = √g and turn into a conjugate complex pair beyond the exceptional
point.


6.4  Failure of Non-Invertible Interlacing

In the symmetric case, Lemma 2.2 of Chapter 2 gives λ2 ≤µ and λ2 ≤b, i.e. the global
minimum reading does not exceed either diagonal-block reading; this intuition, “take the
smaller as a lower bound”, fails in the non-invertible case. The following proposition uses
the simplest 2 × 2 counterexample to show that both diagonal compression readings of a
non-invertible matrix can be zero while the global spectral radius is positive.


                                      26

<!-- page 27 -->

Proposition 6.4. (failure of non-invertible interlacing, direct calculation.)  Let b, c be
nonzero real numbers with bc >  0, and M =  [[0, b], [c, 0]].  Then the characteristic                              √
polynomial of M is z2 −bc, the spectral radius is ρ(M) =   bc, while both diagonal blocks
M11 = 0 and M22 = 0 have spectral radius zero. Hence a non-invertible compression
cannot use the smaller of the two diagonal-block spectral radii as a lower bound for the
global spectral radius.
                                 √
Proof. Directly, det(zI −M) = z2 −bc; the eigenvalues are ±  bc, both real with one                             √
positive and one negative, and the spectral radius is   bc > 0; both diagonal blocks
are zero matrices with spectral radius zero. Taking the smaller gives 0, which is below√
  bc.

Status: Proved. Meaning preserved: conditional statement; the conclusion holds only
within the stated premises and is not inherited once the premises fail. Easily misread as:
treating the premises as generally valid, or continuing to cite the statement in a regime
where the premises fail.
   The meaning of Proposition 6.1 is not that “non-invertible matrices have no spectral
theory”, but that “the global slow mode of a non-invertible matrix can arise entirely
from the cross-coupling of the two diagonal blocks, neither of which carries the slow
mode itself”. This agrees in spirit with the pure-kernel counterexample of Theorem 3.3 in
Chapter 3: the pure-channel kernel condition only guarantees that one eigenvalue exists,
not that it is the minimum; in a non-invertible compression, zero readings of the two
diagonal blocks guarantee even less, because non-symmetric coupling can push a pair of         √
eigenvalues to ±  bc. The difference is that the symmetric counterexample can still be
decided by the Schur complement, while the non-invertible case must enter non-symmetric
spectral theory with no positive-semidefinite order available. This is why Chapter 6 is
listed as “module readings” rather than “losslessness criteria”: the “losslessness” of a
non-invertible compression needs to be defined separately, and the Chapter 3 identity
λ2 = min(µ, b) cannot be carried over directly.
     If M =  [[0, b], [c, 0]] is viewed as a two-state non-invertible compression, the gap                 √
between the global spectral radius   bc given by Proposition 6.1 and the two local readings
0 is decided entirely by the product bc; as bc →0 the gap tends to zero, and as bc grows
the gap is unbounded. This differs in structure from the quadratic law of Theorem 5.2:
the leakage leading term of symmetric coupling is proportional to ε2, while the spectral                              √
radius of non-invertible cross-coupling is proportional to   bc, the 1/2-th power of the
coupling strength.  This order difference is easy to check numerically:  fix b = c = t,
the symmetric case eigenvalues are ±t (spectral radius t) and the non-invertible case is
also ±t (spectral radius t); but if the diagonal blocks are fixed at zero and one looks at
“the difference between local and global readings”, the difference is t in both cases. The
genuine order difference appears when the diagonal-block readings are nonzero and the
coupling breaks the positive-definite order; that requires separate examples, which this
paper does not write as a theorem but records as an entry point for subsequent work.
   The three theorems and one proposition of Chapter 6 are closed at this point. Their
contribution to G-3 is local: the spectral radius, stability domain, and skew-perturbation
exceptional point of a 2 × 2 non-invertible matrix all have closed forms; the module
reading of an arbitrary n-th order non-invertible transition matrix remains open. The
extrapolation of the Chapter 6 results to “the module reading of non-invertible chains
is solved” must be refused: Theorem 6.1 uses only the 2 × 2 characteristic polynomial,
Theorem 6.2 uses only the 2 × 2 Schur–Cohn criterion, and Theorem 6.3 uses only the


                                      27

<!-- page 28 -->

2×2 discriminant; none carries information about n ≥3. One may say this because every
proof explicitly stops at 2 × 2 and uses no sentence of the form “a similar generalization
works”; boundary U-3 is therefore retained.


7  Conclusion and Residual Boundaries

7.1  Conclusion

On a finite-dimensional real Hilbert space, this paper writes the two-channel losslessness
problem in four layers. The first layer is the reading layer: ℓ= min(µ, b) −λ2 is non-
negative, ℓ= 0 iff λ2 = min(µ, b), also iff the intersection of the global slow eigenspace
with C or Z  is nontrivial.  The second layer is the algebraic layer: under the strict
channel µ < b, ℓ= 0 iff the Schur complement SC(µ) = A −µI −BT(D −µI)−1B is
positive semidefinite; the symmetric SZ(b) is used when b < µ; when µ = b, the two
minimum eigenspaces are split off first and the same criterion applies to the remaining
block. The third layer is the obstruction layer: Eµ(A) ⊆ker B is a necessary but not
sufficient condition, the three-vertex matrix L0 gives the minimal counterexample, and
the operator R assembled from row-sum deviations equals B, so “row sums plus rank”
must be understood as “row sums plus Schur positive semidefiniteness”, reducible to no
single rank condition. The fourth layer is the rate layer: the exact reduction of the small-
coupling L(ε) is given by the Schur root, the leading coefficient in a simple channel is
q = ⟨Bφ, (D−µI)−1Bφ⟩, and the leading coefficient in a degenerate channel is the largest
eigenvalue of W = BT(D −µI)−1B on Eµ(A); both give ℓ(ε) = qε2 + O(ε4). These four
layers turn the “shape condition” of G-2 of Paper S into a recomputable matrix account.
   The structural conclusions are two minimal counterexamples: the 2 + 2 partition of                                         √
the four-vertex path is lossless, and refining the endpoint pair gives leakage   2 −1;
the 1 + 2 + 1 partition of the triangle-tail graph is lossless, and merging the triangle
cluster gives leakage 1/3. Refinements and coarsenings of all connected simple graphs
and nontrivial partitions with n ≤3 have no failure, so four vertices are the minimal
order. The full census of n = 4 connected graphs gives 38 labeled connected graphs,
13 nontrivial partitions per graph, 494 pairs, 170 lossless pairs; among 252 refinement
edges, 72 fail, witnessed by 36 graphs and partitions; among 216 coarsening edges, 36
fail, witnessed by 18 pairs. All numbers come from the locked file u_check_d.json; no
estimated values replace them in the text.
   The non-invertible compression layer gives the complete readings of the 2 × 2 model:                      √           √
the piecewise closed spectral radius ρ =   δ (∆< 0) or (|τ| +  ∆)/2 (∆≥0); the
stability domain ρ < 1 iff |δ| < 1 and |τ| < 1 + δ; the skew perturbation M(γ) develops
                          qa defective double-root exceptional point at |γ| =   b2 + (a −d)2/4, and beyond it the
spectral radius is √δ0 + γ2, strictly increasing with |γ|; Proposition 6.1 uses [[0, b], [c, 0]]
to show the failure of non-invertible interlacing. These results close G-3 of Paper S locally
on the 2 × 2 model but do not extrapolate to arbitrary order n.
   Here “positive non-triviality” means specifically that every main theorem gives a veri-
fiable positive structure, rather than listing only negative counterexamples: Theorem 3.2
gives the positive equivalence of the positive-semidefiniteness criterion, Theorem 3.4
gives the positive construction of the row-sum matrix, Theorem 4.3 gives the positive
conclusion of minimal order, Theorems 5.1 through 5.3 give the leading rate term, and



                                      28

<!-- page 29 -->

Theorems 6.1 through 6.3 give the closed forms of the spectral radius and exceptional
point. Only Proposition 6.1 appears in counterexample form; it serves the question “why
non-invertible cannot use a diagonal lower bound” and is not counted among the main
results. The whole paper has thirteen theorems and one proposition, each carrying a
Proved (proof-type) or direct-calculation tag; Table 1.1 and Appendix F give the index.

7.2  Four Residual Boundaries

U-1:  leading term of the equal-channel µ = b small coupling. Theorems 5.1
through 5.3 all assume µ <  b, so D −µI  is invertible; when µ =  b, D −bI has a
zero eigenspace, S(λ, ε) diverges as λ →b, and the above expansion cannot take a limit.
Theorem 3.2(c) only gives the losslessness decision at ε = 0, not the leading term at ε̸ = 0.
Restarting this question requires splitting both C = Eµ(A) ⊕E⊥and Z = Eµ(D) ⊕F ⊥,
performing second-order Feshbach elimination on the four blocks of B, and handling the
first-order coupling on the null space of D; this is a degenerate problem with two singular
endpoints appearing simultaneously, and this paper claims no formula yet.
   U-2: higher-order coefficients, multiplicity splitting of W, and the global
critical ε for q = 0. Theorems 5.2 and 5.3 lock only the ε2 coefficient and the O(ε4)
remainder; when the largest eigenvalue of W has multiplicity, how the O(ε4) term splits
by multiplicity and whether non-analytic branches appear are not given here. On the
other hand, when q = 0, φ is an exact eigenvector for all ε, but as |ε| grows another
coupling branch may pull the global minimum below µ; the critical ε at which ℓturns
from zero to positive is not determined by q alone, and this paper only gives ℓ= 0 for
sufficiently small ε, not a closed form for the critical value. Both items require fourth-
order effective operators or a global analysis of the full Schur root, and belong to the
open domain of U-2.
   U-3: module readings of arbitrary n ≥3 non-invertible compressions. The
three theorems of Chapter 6 all stop at 2×2: the spectral radius closed form uses only the
quadratic characteristic polynomial, the Schur–Cohn criterion uses only the unit-circle
boundary of the quadratic polynomial, and the skew-perturbation exceptional point uses
only the discriminant. For n ≥3, the spectral radius of a non-invertible matrix has no
uniform closed form depending only on a few low-order invariants such as trace, deter-
minant, and the sum of second-order principal minors, and the stability domain cannot
be characterized by two inequalities. Proposition 6.1 has already negated the symmetric
intuition that “the smaller diagonal reading is a lower bound”; the general n solution
requires tools such as non-normal spectral theory, pseudospectra, or the numerical radius.
This paper does not extrapolate the 2 × 2 formulas to third order, and does not claim
that G-3 is fully solved.
   U-4: infinite dimensions, non-compact operators, and nonlinear coupling.
The minima, compact  self-adjoint  spectra, Schur-complement  inverses, and  finite-
dimensional analytic perturbation throughout this paper rely on the finite-dimensional
assumption; in infinite dimensions the inverse of D −µI may be unbounded, the inertia
of the Schur complement may change, and the minimum eigenvalue may not be attained.
If the nonlinear coupling L(ε)  is an arbitrary analytic function of ε rather than a
polynomial, the parity argument and the second-order truncation need to be reproved.
This paper proves only for finite-dimensional real symmetric L and analytic block-linear
coupling εB; it claims no extension to infinite dimensions or nonlinearity.
   These four residuals do not overlap with T-1 through T-4 of Paper T: Paper T
treats orthogonal merge of arbitrary k channels, non-orthogonal generalized eigenvalues,


                                      29

<!-- page 30 -->

operator-norm quadratic bounds, and pure weight-matrix criteria; this paper treats the
Schur-complement criterion, minimal counterexamples, perturbation leading terms, and
non-invertible 2 × 2 readings for k = 2. This paper does not claim to solve any residual
of Paper T, nor does it rewrite the orthogonal merge ladder formulas of Paper T. The
boundaries of the two papers are listed one by one in the comparison table of Appendix E.
The purpose of this division is to let the proved part and the unsolved part of each paper
be checked separately, without covering single-paper gaps under “the series as a whole is
solved”.
   The recomputable pieces, readings ledger, and hashes of this paper are collected in
Appendix F: every row of Table F.1 corresponds to a numbered statement above, and
Table F.2 gives the first twelve SHA-256 digits of the two files. Any assertion not entering
the table is outside the recomputing scope and is not justified by the recomputation
results.


Ledger and Consistency Check

The ledger is listed in order of appearance:  first the chapters of the main text, then
the numbered statements in the appendices; a tag takes one of the three values Proved,
Measured, Programme. The number of rows in Table 1 equals the number of numbered
theorems, propositions, lemmas, corollaries, observations, rules, and readings in the main
text and appendices; any item present in the ledger but absent from the text, or present
in the text but absent from the ledger, counts as a defect.





                                      30

<!-- page 31 -->

                                    Table 1. Ledger


  Item             Statement                                     Tag           Section            Scope
                                                                                                              Conditional;
                                                                                 Four basic
 Lemma 2.1       Subspace minimum and compression spectrum of a    Proved                              premise-specific, do not
                                                                          lemmas
                      real symmetric operator.                                                                 drop.
                                                                                 Four basic        Two-way equivalence on
 Lemma 2.2       Candidate lower bound and non-negativity of         Proved
                                                                          lemmas            the stated class.
                     leakage.
                                                                                 Four basic        Two-way equivalence on
 Lemma 2.3       Block equations for a pure-channel eigenvector.        Proved
                                                                          lemmas            the stated class.
                                                                                 Four basic        Two-way equivalence on
 Lemma 2.4        Inertia of the Schur complement.                    Proved
                                                                          lemmas            the stated class.
                                                                                                              Conditional;
                                                                                      Equivalence
  Theorem 3.1      Equivalence table: losslessness, channel minimum,     Proved                              premise-specific, do not
                                                                                             table
                      nontrivial eigenspace intersection.                                                        drop.
                                                                                                              Conditional;
                                                                                             Strict-channel
  Theorem 3.2      Strict-channel Schur-complement                    Proved                              premise-specific, do not
                                                                                   Schur
                     positive-semidefiniteness criterion.                                                        drop.
                                                                                                              Conditional;
                                                                                     Pure-channel
  Theorem 3.3      Necessity and non-sufficiency of the pure-channel      Proved                              premise-specific, do not
                                                                                             kernel
                      kernel.                                                                                  drop.
                                                                                          Two-way equivalence on
  Theorem 3.4     Row-sum–Schur criterion; R equals B.               Proved       Row-sum–Schur
                                                                                                           the stated class.
                                                                                  Refinement          Explicit conditions; not
  Theorem 4.1      Non-closure under refinement on the four-vertex       Proved
                                                                                                      failure            an unconditional claim.
                    path.
                                                                                    Coarsening          Explicit conditions; not
  Theorem 4.2      Non-closure under coarsening on the triangle-tail      Proved
                                                                                                      failure            an unconditional claim.
                    graph.
                                                                                                Branch under the Section
  Theorem 4.3      Four-vertex minimality; full enumeration for n ≤3.    Proved       Minimal order
                                                                                                                    4.3 hypotheses.
                                                                                                           Existence under
                                                                                Exact Schur        hypotheses; no
  Theorem 5.1     Exact Schur root; unique minimum-eigenvalue         Proved
                                                                                         root                 constructibility or
                     threshold.
                                                                                                             uniqueness.
                                                                                                              Conditional;
  Theorem 5.2      Simple-channel quadratic law ℓ= qε2 + O(ε4).        Proved        Simple-channel      premise-specific, do not
                                                                                   law
                                                                                                            drop.
                                                                                                              Conditional;
                                                                                      Degenerate-
  Theorem 5.3      Degenerate-channel law with the largest eigenvalue    Proved                              premise-specific, do not
                                                                                      channel law
                       of W .                                                                                   drop.
                                                                                                              Conditional;
  Theorem 6.1      Closed form of the spectral radius of a real 2 by 2     Proved        Spectral radius      premise-specific, do not
                    matrix.                                                                                 drop.
                                                                                                 Unit-circle        Two-way equivalence on
  Theorem 6.2     Schur–Cohn unit-circle criterion ρ < 1.               Proved
                                                                                                   criterion            the stated class.
                                                                                                              Conditional;
                                                                                      Exceptional
  Theorem 6.3     Skew perturbation; exceptional point and conjugate    Proved                              premise-specific, do not
                                                                                         point
                       pair.                                                                                    drop.
                                                                                                              Conditional;
  Proposition                                                                              Non-invertible
                     Failure of non-invertible interlacing.                 Proved                              premise-specific, do not
  6.1                                                                                           interlacing
                                                                                                            drop.



                              Table 2. Consistency check


 Item              Method                      Pass criterion                                    Result
                          Full-text search of proper
  Terminology                                   Each proper name is defined at first use or in      Pass
                    names
                                                      the appendix symbol table.
                       Extract terminal tag of each
 Tags                                         Each has exactly one family of tags.              Pass
                    numbered statement
                   Compare statement and
 Scope lines                                    Each statement has a preserved-meaning and      Pass
                         following scope note
                                                       caution row.
                   Compare text statement
  Ledger coverage                              The two numbers are equal.                      Pass
                       count with Table 1 rows
                       Extract references to
  Reachability                                     Every reference resolves to an entry.              Pass
                    numbered items
                       Search theorem-like
  Forbidden phrasing                                 Zero hits.                                      Pass
                       statements without tags



                             Table 3. Recomputable pieces


  File                            Content                                   First twelve digits of SHA-256
  recheck-QSV.py                   Recalculation script of this paper       cfec500adec2
  readings-QSV.csv               Readings ledger of this paper           92183dd5ba33


   Table 1 has 18 rows: 18 Proved, 0 Measured, 0 Programme. The six checks of Table
2 are run item by item on the final file; the result column records only pass or fail, not


                                      31

<!-- page 32 -->

a degree. The two pieces of Table 3 are submitted with the paper, implemented in the
pure standard library; the final line printing ALL PASS counts as pass.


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

 [1] F. Zhang. The Schur Complement and Its Applications. Springer, New York, 2005.

 [2] R. A. Horn and C. R. Johnson. Matrix Analysis, 2nd ed. Cambridge University
     Press, 2013.

 [3] G. H. Golub and C. F. Van Loan. Matrix Computations, 4th ed. Johns Hopkins
     University Press, Baltimore, 2013.

 [4] T. Kato. Perturbation Theory for Linear Operators. Springer, Berlin, 1995.

 [5] F. Rellich. Perturbation Theory of Eigenvalue Problems. Gordon and Breach, New
    York, 1969.

 [6] G. W. Stewart and J.-G. Sun. Matrix Perturbation Theory. Academic Press,
    Boston, 1990.

 [7] J. H. Wilkinson. The Algebraic Eigenvalue Problem. Oxford University Press,
    Oxford, 1965.

 [8] F. R. K. Chung. Spectral Graph Theory. CBMS Regional Conference Series in
    Mathematics 92, American Mathematical Society, Providence, 1997.

 [9] U. von Luxburg. A tutorial on spectral clustering. Statistics and Computing,
     17(4):395–416, 2007.

[10] E. I. Jury. Theory and Applications of the z-Transform Method. Wiley, New York,
     1964.


                                      32

<!-- page 33 -->

[11] L. N. Trefethen and M. Embree. Spectra and Pseudospectra: The Behavior of
    Nonnormal Matrices and Operators. Princeton University Press, Princeton, 2005.

[12] W. D. Heiss. The physics of exceptional points. Journal of Physics A:
    Mathematical and Theoretical, 45(44):444016, 2012.

[13] Zhou Changzheng and Zhou Ziqing. The Ladder of Truncation A: A Unified
     Criterion for Hard Truncation, Soft Truncation, and Meta-Truncation. Zenodo,
     2026. https://doi.org/10.5281/zenodo.23148873.

[14] Zhou Changzheng and Zhou Ziqing. The Ladder of Truncation B: The Paradigm of
     Algebraic Hard Truncation—From Hurwitz’s Theorem to G2 Rigid Anchoring.
    Zenodo, 2026. https://doi.org/10.5281/zenodo.23151835.

[15] Zhou Changzheng and Zhou Ziqing. The Ladder of Truncation C: Spectral Gap
     Preservation and Regularity Boundaries—Second-Order Convergence of Elliptic
    Operator Discretizations and the Infeasibility Boundary Calibration for the
    Three-Dimensional Navier–Stokes Problem. Zenodo, 2026.
    https://doi.org/10.5281/zenodo.23156381.

[16] Zhou Changzheng and Zhou Ziqing. The Ladder of Truncation D: An Introductory
    Anatomy of Geometric Soft Truncation—Explicit Construction of the
     Five-Configuration, Exact Volume Arithmetic, and Dimensional Fate. Zenodo,
     2026. https://doi.org/10.5281/zenodo.23177031.

[17] Zhou Changzheng and Zhou Ziqing. The Ladder of Truncation E: Bookkeeping
     Recalculation of the Four-Dimensional Kakeya Combinatorial Ceiling—Lattice
     Extremality Conjecture, Fixed-Order Scheme Classes, and the Information Kernel
     Criterion. Zenodo, 2026. https://doi.org/10.5281/zenodo.23179661.

[18] Zhou Changzheng and Zhou Ziqing. The Ladder of Truncation F:
    Meta-Truncation—The Non-Self-Bootstrapping of the Rule Ladder and the
    Three-Layer Rigid Architecture. Zenodo, 2026.
    https://doi.org/10.5281/zenodo.23182796.

[19] Zhou Changzheng and Zhou Ziqing. The Ladder of Truncation F2: The Collapse of
     the Diagonal Closure Criterion and the Non-Self-Bootstrapping of the Rule Ladder.
    Zenodo, 2026. https://doi.org/10.5281/zenodo.25036121.

[20] Zhou Changzheng and Zhou Ziqing. The Ladder of Truncation G: Categorical
    Unification—A Diagonalization Witness of Three Truncation Traditions in the
    Category of Sets. Zenodo, 2026. https://doi.org/10.5281/zenodo.23200767.

[21] Zhou Changzheng and Zhou Ziqing. The Ladder of Truncation H: Residue as
    Boundary—Topological Effects of Truncation Points and Global Reconstruction of
     Hierarchical Chains. Zenodo, 2026. https://doi.org/10.5281/zenodo.23202905.

[22] Zhou Changzheng and Zhou Ziqing. The Ladder of Truncation I: Application
    Landscape and Open Boundaries—Cosmology, Origin of Life, Cryptography, and
     the Honest List. Zenodo, 2026. https://doi.org/10.5281/zenodo.23206128.




                                      33

<!-- page 34 -->

[23] Zhou Changzheng and Zhou Ziqing. The Ladder of Truncation J: Failure of
     Injectivity at the Budget Crossing—Three-Tiered Truncation Completion for
     Strings, the Planck Scale, and Cosmic Selection. Zenodo, 2026.
    https://doi.org/10.5281/zenodo.23226010.

[24] Zhou Changzheng and Zhou Ziqing. The Ladder of Truncation K: Adjoint
    Construction of Coalescence and Splitting—Monads, Algebraic Characterization,
    and Universal Properties on the Category of Partitioned Networks. Zenodo, 2026.
    https://doi.org/10.5281/zenodo.23231410.

[25] Zhou Changzheng and Zhou Ziqing. The Ladder of Truncation L: The Riemann
    Hypothesis as a Truncation Coordinate at the Number-Theoretic Layer—Residue
    Locking of Successful Structure Generators at the Analytic Boundary. Zenodo,
     2026. https://doi.org/10.5281/zenodo.23231800.

[26] Zhou Changzheng and Zhou Ziqing. The Ladder of Truncation L1: Triangulated
     Realization of Cohomological Carriers—Euler-Factor Defect Chain Complex.
    Zenodo, 2026. https://doi.org/10.5281/zenodo.23824814.

[27] Zhou Changzheng and Zhou Ziqing. The Ladder of Truncation L2:
    Generation-Side Identity and Extension-Side Rupture—A Split Adjudication of the
    Member-Layer Criterion and the Selberg Axiom System. Zenodo, 2026.
    https://doi.org/10.5281/zenodo.23827827.

[28] Zhou Changzheng and Zhou Ziqing. The Ladder of Truncation L3: Zero-Reference
     Spectral Zeta Construction and the Weil Bridge—O-L3 Debt Decomposition and
     First-Layer Closure. Zenodo, 2026. https://doi.org/10.5281/zenodo.23830074.

[29] Zhou Changzheng and Zhou Ziqing. The Ladder of Truncation M: Conditional
     Bidirectional Theorem for Spectral Gap Closure and Singularity
    Formation—Characteristic Transport Network Criterion for the Burgers Equation.
    Zenodo, 2026. https://doi.org/10.5281/zenodo.23250760.

[30] Zhou Changzheng and Zhou Ziqing. The Ladder of Truncation N: Sign Criterion
     for Coalescence Spectral Effects—Spectral Decomposition Theorem for
    Flow-Consistent Coalescence of Reversible Chain Flows. Zenodo, 2026.
    https://doi.org/10.5281/zenodo.23257854.

[31] Zhou Changzheng and Zhou Ziqing. The Ladder of Truncation O: The Certified
    Value of the Four-Dimensional Kakeya Second-Order Cauchy–Schwarz Bookkeeping
     Is Exactly Two, and the Calibration of the Necessity of Third-Order Data. Zenodo,
     2026. https://doi.org/10.5281/zenodo.23258251.

[32] Zhou Changzheng and Zhou Ziqing. The Ladder of Truncation O2- Direction
    Counting at the Quaternion Arithmetic End. Zenodo, 2026.
    https://doi.org/10.5281/zenodo.25036505.

[33] Zhou Changzheng and Zhou Ziqing. The Ladder of Truncation P: Precision Loss of
    Coarse-Grained Readings—Spectral Leakage Theorems for Markov Chain
    Aggregation and the Second-Order Certification Ceiling of Geometric Bookkeeping.
    Zenodo, 2026. https://doi.org/10.5281/zenodo.23631561.


                                      34

<!-- page 35 -->

[34] Zhou Changzheng and Zhou Ziqing. The Ladder of Truncation Q: Perturbation
     Series as Truncation Coordinates—Spectral Relocation of Dyson Divergence and
     the Fiber Ledger. Zenodo, 2026. https://doi.org/10.5281/zenodo.23634736.

[35] Zhou Changzheng and Zhou Ziqing. The Ladder of Truncation R: The Material of
    Coordinates and the Mass of Death—Seven Exact Laws in the Instance–Predictor
    Model. Zenodo, 2026. https://doi.org/10.5281/zenodo.24958849.

[36] Zhou Changzheng and Zhou Ziqing. The Ladder of Truncation R2- Two Readings
     of Zero Sets on the Boolean Cube. Zenodo, 2026.
    https://doi.org/10.5281/zenodo.25037155.

[37] Zhou Changzheng and Zhou Ziqing. The Ladder of Truncation S: The Interference
    Form of the Coarse-Graining Ledger, the Sharp Constant, and the Minimal-Plus
    Law of the Ladder. Zenodo, 2026. https://doi.org/10.5281/zenodo.24959221.

[38] Zhou Changzheng and Zhou Ziqing. The Ladder of Truncation T: Multi-Channel
     Interference Ledgers—k-Channel Compression Identities, Sharp Frobenius Leakage
    Bounds, and Orthogonal Merge Ladders. Zenodo, 2026.
    https://doi.org/10.5281/zenodo.25819697.





                                      35

<!-- page 36 -->

Appendix A. Machine-Check Files and Hash Locking

All numerical readings of this paper are produced by four independent script paths and
summarized into u_readings.json by lock_readings.py. Table A.1 lists the SHA-256
hashes of the eight files; every number cited in the text can be found under the same-
named field in the corresponding u_check_a.json through u_check_d.json. After the
hashes are locked, neither the scripts nor the output files are changed; if a rerun is needed,
recompute the hashes in the same directory and check them against the table item by
item.

                        Table A.1. SHA-256 hashes of locked files


  File                     SHA-256
  u_check_a.py               21cea743df8bffaaae156c631e2ea6649884ff2837289964f496a7d4c54b174c
  u_check_b.py               810372912cd94ba220720c0f3c238b146b6ceb5c88306370142b57f000bb8b36
  u_check_c.py               0e5795483333ee47d3b7a8117d618d841ca8e78733cd6af9c844ee2a892b4d91
  u_check_d.py               65a81ce7dced925fe46b3d6702749fcf157789e976031d520e4b0b182d67e215
  u_check_a.json             df635959534c3aa0bd12112a11b78306a12f6fe8df62cbe2b4b2a0be19bf1a9f
  u_check_b.json             3727fe3e5d38484be492fc5d03485a9c3155fb579a9da1173ff9b8e003cb45a9
  u_check_c.json             6f6a50869ffa051ef10bee21681c1a6bb011bd17fde937b37d981815a2687415
  u_check_d.json             23e25ccb8a01c75583125d097a2979028239ca9089241bb1940d5b518a8ea10b


   The locked file has total field failure_total=0; the failure_total of each of the four
scripts is also zero. The locked readings are generated in the order: paths a, b, c, d first
write their respective JSONs, then lock_readings.py reads the four JSONs, computes
the hashes of the upstream source and the JSONs, and writes u_readings.json. Every
failure count appearing in the text and appendices takes the failure_total, not a per-
path self-estimate; the numbers in the text, such as 38 connected graphs, 13 nontrivial
partitions per graph, 494 pairs, and 170 lossless pairs, are taken from the corresponding
fields of D_stats and booked separately from the statistics of paths A, B, and C.


Appendix B. Readings of the Four Machine-Check
Paths

Path A checks the random symmetric block matrices of the two-channel losslessness
criterion. On 600 random symmetric block matrices the script computes simultaneously
ℓ, µ, b, λ2, the Schur-complement sign, and the pure-channel kernel condition. Among
the samples, 305 have µ < b, 286 have b < µ, and 9 have µ = b; 4 are near lossless
(|ℓ| < 10−8) and 596 have positive leakage. The number of equivalence mismatches is 0,
the number of Schur positive-semidefiniteness mismatches is 0, the number of necessary-
kernel failures is 0, and the number of negative leakages is 0; there are 2 samples with
the pure-channel kernel holding but positive leakage. The maximum rank computation
error is 4.051391313691856 × 10−14. The readings of the four benchmark examples are
listed in Table B.1; the ℓof the reference coarse partition is −2.220446049250313×10−16,
a rounding deviation of floating-point zero, and the text records it as 0.





                                      36

<!-- page 37 -->

                        Table B.1. Benchmark readings of Path A


  Field                                          Value
  samples                                      600
  strict_mu_lt_b                               305
  strict_b_lt_mu                               286
  tie_cases                                    9
  near_lossless                                4
  positive_leakage                             596
  equivalence_mismatch                         0
  schur_psd_mismatch                           0
  necessary_kernel_fail                        0
  pure_kernel_but_positive_examples            2
  negative_leakage                             0
  failure_total                                0
  max_rankerror                                 4.051391313691856 × 10−14
  ref_base_ell                                 −2.220446049250313 × 10−16
  ref_fine_ell                                  0.41421356237309503
  coarse_base_ell                                   0.0
  coarse_merge_ell                              0.3333333333333335
  pure_kernel_counter_ell                       1.2111025509279785


   Path B checks the Schur roots and quadratic coefficients of Chapter 5 with 70-decimal
mpmath high-precision arithmetic:  120 simple-channel samples and 60 degenerate-
channel samples; the maximum Schur-root residual is 7.24454326306137 × 10−70. On
the sample at ε = 0.01, the maximum error of the simple-channel quadratic coefficient
is 0.022222398230914292, and the maximum error of the degenerate-channel quadratic
coefficient is 0.01617090544510795; all 60 slope tests pass, and all 3 exact-lossless samples
pass; the total failure count is 0. The error is nonzero because the “quadratic coefficient
error” here is computed as the difference between a finite-step ε = 0.01 finite-difference
estimate and the analytic leading coefficient, which itself carries an O(ε2) truncation
error, not a formula mismatch; the residual column is the direct residual of the Schur-root
equation at this precision.

                             Table B.2. Readings of Path B


  Field                                          Value
  simple_cases                                 120
  degenerate_cases                             60
  max_schur_residual                            7.24454326306137 × 10−70
  max_quadratic_coefficient_error              0.022222398230914292
  max_degenerate_coefficient_error             0.01617090544510795
  slope_tests                                  60
  slope_ok                                     60
  exact_lossless_cases                         3
  exact_lossless_fail                          0
  failure_total                                0


   Path C uses SymPy for symbolic identity checks: 15 identities in total, all passed, 0
failures. The checks include the Schur identity for block determinants, the 2 × 2 char-
acteristic polynomial and discriminant, the Schur–Cohn identity, the skew-perturbation
discriminant, the 2 × 2 square-root series, the characteristic polynomials of the four-
vertex path and the triangle-tail graph, the characteristic polynomial of the pure-kernel
counterexample, and the exact leakage values. The role of symbolic identities differs
from numerical samples: they guarantee that the formulas hold at the symbolic level,
independent of the distribution of random samples; the numerical checks of paths A, B,
and D test the implementation and the boundary branches.



                                      37

<!-- page 38 -->

                          Table B.3. Symbolic checks of Path C


  Field                                          Value
  C_identity_count                             15
  C_passed                                     15
  C_failed                                     0


   Path D covers three blocks: structural counting, the non-invertible 2 × 2, and the
skew perturbation. For n = 3 there are 12 graph–partition pairs, of which 6 are lossless,
0 refinement failures, 0 coarsening failures. For n = 4 there are 38 connected graphs,
each four-vertex set has 13 nontrivial partitions, 494 pairs in total, 170 lossless; 252
refinement edges, 72 failures, 36 graph–partition witnesses; 216 coarsening edges, 36
failures, 18 witnesses. The non-invertible random real-matrix trial has 3000 groups, 0
spectral-radius formula failures, 0 Schur–Cohn criterion failures; the skew-perturbation
trial has 1000 groups, 0 formula failures; the total failure count is 0. The spectral-radius
reading of the non-interlacing example is 2.4494897427831783, and both diagonal readings
are 0.

                             Table B.4. Readings of Path D


  Field                                          Value
  n3_pairs                                     12
  n3_lossless                                  6
  n3_ref_fail                                  0
  n3_coarsen_fail                              0
  n4_connected_graphs                          38
  n4_partitions                                13
  n4_pairs                                     494
  n4_lossless                                  170
  n4_ref_edges                                 252
  n4_ref_fail                                  72
  n4_coarsen_edges                             216
  n4_coarsen_fail                              36
  n4_ref_graph_partition_witnesses             36
  n4_coarsen_graph_partition_witnesses         18
  nonrev_trials                                3000
  rho_formula_fail                             0
  schurcohn_fail                               0
  skew_trials                                  1000
  skew_formula_fail                            0
  noninterlace_rho                              2.4494897427831783
  noninterlace_diag                                      [0.0, 0.0]
  failure_total                                0


   The division of labor and error convention of the four paths are written once in this
appendix: Path A uses ordinary double precision and reports the maximum rank error
4.05×10−14, taking threshold 10−8 to decide zero; Path B uses 70-digit high precision and
distinguishes “root residual” from “finite-difference coefficient error”; Path C uses exact
symbolic arithmetic with no floating-point threshold; Path D performs finite enumeration
for n ≤4, and sets a spectral-radius comparison tolerance of 10−6 for the random-
matrix trial to absorb floating-point rounding of eigenvalue solving at multiple roots.
The different thresholds of the four paths follow from the different tasks; the 70-digit
residual of Path B and the double-precision rank error of Path A cannot be compared
directly in size. The failure count cited in the text is always the failure_total of each
path; the threshold only affects whether a sample counts as a failure, not the locked
formula conclusions.



                                      38

<!-- page 39 -->

Appendix C. Supplementary Algebraic Derivations

C.1 Congruence Proof of Block Inertia and the Schur Comple-
ment

Let M = [[P, QT], [Q, R]] with R invertible. Take T = [[I, 0], [−R−1Q, I]]; then T T =
[[I, −QTR−1], [0, I]]. First compute T TM: the first block row is [[P −QTR−1Q, QT −
QTR−1R]] = [[P −QTR−1Q, 0]], and the second block row is [[Q, R]]. Right-multiply by T:
upper-left P −QTR−1Q, upper-right 0, lower-left Q −RR−1Q = 0, lower-right R. Hence
T TMT = diag(P −QTR−1Q, R), det T = 1, and T  is invertible. By Sylvester’s inertia
theorem, congruence preserves the positive, negative, and zero inertia indices; when R
is positive definite, M is positive semidefinite iff P −QTR−1Q is positive semidefinite.
This is exactly the conclusion used in Theorem 3.2(a), Theorem 5.1, and Theorem 5.2(b);
before each use, R = D −λI is checked to be positive definite.

C.2 Characteristic Polynomials of the Two Four-Vertex Graphs

The Laplacian matrix of the four-vertex path P4, ordered by vertices 0, 1, 2, 3, is

                        [[1, −1, 0, 0], [−1, 2, −1, 0], [0, −1, 2, −1], [0, 0, −1, 1]].

Expanding det(λI −L) directly gives
                             √       √
          λ(λ −2)(λ2 −4λ + 2) = λ(λ −2)(λ −(2 −  2))(λ −(2 +   2)).

The Laplacian matrix of the triangle-tail graph is

                     [[3, −1, −1, −1], [−1, 2, −1, 0], [−1, −1, 2, 0], [−1, 0, 0, 1]].

Expanding by rows, or first separating the difference vector of vertices 1, 2 by symmetry,
gives det(λI −L) = λ(λ−1)(λ−3)(λ−4). Both expressions are checked by the symbolic
script of Path C; the spectral readings in Theorems 4.1 and 4.2 are taken directly from
these two polynomials and do not rely on numerical eigenvalue solving.

C.3 Second-Order Effective Operator

In the proof of Theorem 5.3, block L(ε) according to C = E ⊕E⊥, Z, and perform Schur
elimination on E⊥and Z. For λ = µ + ε2c, define the Feshbach effective operator

        Heff(c, ε) = PE(L(ε) −λI)PE −PEL(ε)Q (QT(L(ε) −λI)Q)−1QTL(ε)PE,

where Q is the orthogonal complement of E (containing E⊥and Z). At ε = 0, the block
on Q is diag(AE⊥−µI, D−µI), positive definite, so its inverse is bounded. Expanding to
ε2: PE(L(ε)−λI)PE = −ε2cIE; the middle term PEL(ε)Q retains only the Z-components
of εBT and εB, and the Z-Z block of the inverse on Q is (D −µI)−1 = R0, so the second
term is −ε2BTR0B compressed to E, i.e. −ε2W. Thus

                             Heff(c, ε) = −ε2(cIE + W) + O(ε4).

Setting its eigenvalue to zero gives c = −ν, where ν is an eigenvalue of W; the minimum
λ corresponds to the largest ν = q2, so c = −q2. This derivation also gives the analytic
source of the O(ε4) remainder and shows that the first-order coupling in the E⊥direction
is compressed by the positive-definite block on Q into a second-order term, which does
not appear in the O(ε) or O(ε2) coefficient but enters only O(ε4).

                                      39

<!-- page 40 -->

C.4 Boundary Parameterization of the 2 by 2 Schur–Cohn Cri-
terion

As another boundary-parameterization check of Theorem 6.2, let the root lie on the unit
circle z = eiθ; solving p(z) = 0 together with the conjugate equation gives τ = z +δ¯z and
τ = ¯z+δz, and subtracting yields (1−δ)(z−¯z) = 0. When δ̸ = 1, z = ±1, giving τ = 1+δ
and τ = −(1 + δ) respectively. When δ = 1, the product of the two roots is 1; if both
were inside the unit circle the modulus product would be strictly below 1, a contradiction.
When δ = −1, the product of the two roots is −1 and the modulus product is 1, so again
the two cannot both lie inside the unit circle. Hence the unit-circle boundary in the (τ, δ)
parameter plane is exactly bounded by the three lines |τ| = 1+δ and |δ| = 1; the interior
of region D is the set of parameters with ρ < 1. This parameterization also checks the
numerical boundary: when τ = 1 + δ, 1 is a root; when τ = −(1 + δ), −1 is a root; when
δ = 1 and |τ| ≤2, both roots lie on the unit circle, belonging to the boundary rather
than the stability domain.

C.5 Local Square-Root Expansion of the Skew Perturbation
Set γ = √g + η, g > 0. Direct substitution gives
                     ∆(γ) = ∆0 −4γ2 = −8√g η −4η2.
When η < 0, ∆> 0, and the two real eigenvalues are τ/2 ± q 2√g|η| −η2; when η > 0,
∆< 0, and the two complex eigenvalues are τ/2±iq 2√g η + η2. On either side the shift
relative to τ/2 is |η|1/2 times a continuous positive factor, so the first-order expansion is
τ/2 ± q2√g |η|1/2. The squared modulus of the complex branch is
                      (τ/2)2 + (2√g η + η2) = τ 2/4 + 2√g η + η2,
while δ(γ) = δ0 + γ2 = δ0 + g + 2√g η + η2 = τ 2/4 + 2√g η + η2, consistent with the
complex-spectrum branch of Theorem 6.1.  This check shows that the spectral-radius
formula of Theorem 6.3 is correct on both sides of the exceptional point, and that the
derivative divergence at the exceptional point takes the form |γ −√g|1/2.

C.6 Boundary Remark on the Finite Enumeration

The enumeration of Path D for n = 4 proceeds by “labeled connected simple graph plus
set partition”: 38 connected graphs are generated one by one, and for each graph all
set partitions with k ≥2 are enumerated, giving 494 graph–partition pairs in total. For
each pair, first compute the block compressions of C and Z, µ, b, λ2 by definition, and
decide losslessness (numerical losslessness means |ℓ| < 10−8 and the minimum eigenvalue
of the Schur complement is at least −10−8); for all lossless pairs, enumerate all refinement
and coarsening lattice edges, recompute the refined or coarsened ℓ, and count a failure if
ℓ> 10−6. Witnesses are deduplicated by “graph–partition pair”, and edges are counted
by lattice edge;  if different partitions of the same graph both fail, each still counts as
one witness. This convention is fixed once in the script, and the numbers 72, 36, 18 in
the text are read under this convention; a different tolerance or a different deduplication
convention would change the counts, so the hashes of Appendices B and A lock the
convention together.


                                      40

<!-- page 41 -->

Appendix D. Rerun Instructions and Dependency List

To rerun, first enter the U_src working directory and execute, in order under python,
the scripts u_check_a.py, u_check_b.py, u_check_c.py, u_check_d.py, and finally
lock_readings.py. The first four scripts write their respective JSONs, and the last
writes u_readings.json and lock_readings.stdout.txt. The scripts depend on the
Python 3 standard library, numpy, sympy, and mpmath; Path B needs the mpmath mp
high-precision context, set to 70 digits inside the script.  If only one theorem needs to
be rechecked, the corresponding script can be run alone and the same-named field in the
JSON inspected; to recheck the table numbers, u_readings.json is authoritative, since
table transcription may introduce typesetting errors while the JSON is the locked source.
   The main text runs no scripts and embeds no runtime output; all numbers appear
only in Appendix B and the locked files, and the text keeps the same significant digits as
the JSON when citing them. The locked file u_readings.json has failure_total=0;
the four-path JSON totals are A: 0, B: 0, C: 0 failures, D: 0. The C-path fields are
C_passed=15 and C_failed=0, with no failure_total key, and the text records its
failure count as 0.  If a rerun finds an inconsistent hash, first check the file path and
encoding, then the Python version and dependency versions; this paper gives no cross-
version numerical consistency guarantee, only that the above readings are reproducible
under the locked version.


Appendix E. Boundary Comparison with Other Pa-
pers of the Series

This paper is Paper U of the Ladder of Truncation series. Paper S gives the two-channel
trichotomy and the four boundaries G-1 to G-4; Paper T advances the two channels
to arbitrary k channels and gives the exact orthogonal-merge formula, retaining T-1
to T-4. This paper treats only the two-channel algebraic criteria, minimal non-closure
counterexamples, the small-coupling quadratic law, and the non-invertible 2×2 readings;
it does not treat the G-4 orthogonal intersection of Paper S, nor T-1 to T-4 of Paper T.
Table E.1 compares answered and unanswered items one by one to avoid mixing series
problems together.





                                      41

<!-- page 42 -->

              Table E.1. Comparison of this paper with the series boundaries


 Boundary           Handled in this paper                       Not handled in this paper
  S-G-1 two-channel    Chapter 5 identifies the leading term as q and
                                                          The uniform constant upper bound remains
  quadratic bound       q2, giving ℓ= qε2 + O(ε4).
                                                                    with Papers S and T; this paper gives no
                                                                            global constant.
  S-G-2 row-sum and   Theorem 3.4 gives the exact Schur
                                            A single rank condition is insufficient; no
  rank criterion          positive-semidefiniteness criterion for R.
                                                                       claim that the row-sum condition reduces to
                                                                  a rank.
  S-G-3
  non-invertible        Chapter 6 closes the 2 × 2 model completely.      Arbitrary non-invertible matrices with
 module reading                                          n ≥3 remain open, see U-3.
  S-G-4 orthogonal
                    Not handled.                                  Belongs to the scope of the
  intersection
                                                                      orthogonal-merge formula of Paper T.
 T-1 non-orthogonal
                    Not handled.                             The generalized eigenvalue framework is
  intersection
                                                                          outside this paper’s scope.
 T-2 operator-norm
                    Not handled.                                  This paper treats only block matrices and
  quadratic bound
                                                                    Schur roots.
 T-3 pure
                     Chapter 3 gives the strict-channel
  weight-matrix                                                       Pure-weight criteria for general weight
                      Schur-complement criterion.
  criterion                                                               matrices and arbitrary multi-channels are
                                                                     not handled.
 T-4 non-invertible
                     Chapter 6 gives local 2 × 2 results.                Non-invertible chains of arbitrary order are
  chain
                                                                     not handled.
 U-1 equal-channel
                    Not handled.                                Needs second-order elimination with
  perturbation
                                                                             singular D −bI.
 U-2 higher order
                    Not handled.                               Only the ε2 leading term and O(ε4) are
 and critical point
                                                                             locked.
 U-3 arbitrary-n
                    Not handled.                                    Proposition 6.1 shows only the failure of
  non-invertible
                                                                                  interlacing.
 U-4 infinite
  dimension and       Not handled.                             The whole paper is limited to
  nonlinearity                                                               finite-dimensional analytic linear coupling.


    Finally, the evidence labels are stated fully.  Theorems 3.1, 3.2, 3.3, 3.4, 4.1, 4.2,
4.3, 5.1, 5.2, 5.3, 6.1, 6.2, 6.3 are all proof-type (Proved), with proofs written in the
corresponding paragraphs of the text; Proposition 6.1 is direct-calculation type (Proved).
The “Proved” tag in Table 1.1 agrees with the index in Appendix E; nothing observed
numerically on samples is written as “valid for all samples”.  Numerical samples are
recorded only in Appendix B, serving to recheck the formula implementation and bound-
ary branches. The four machine-check paths all have failure_total=0, showing that
the above readings have no failures under the locked scripts and locked thresholds; this
does not replace the proofs in the text. The valid scope of the theorems follows the
hypotheses of each chapter, and the residual boundaries follow U-1 to U-4 of Section 7.2.


Appendix F. Recomputable Materials, Readings and
Hashes

Three recomputable materials accompany the manuscript:  the recalculation  script
recheck-QSV.py, the readings ledger readings-QSV.csv, and the reading–theorem
correspondence of Table F.1. All three are pure standard-library implementations; the
final line printing ALL PASS counts as pass. Each row of the readings ledger names its
corresponding theorem number; readings without a corresponding theorem do not enter
the ledger.


                                      42

<!-- page 43 -->

                Table F.1. Correspondence between readings and theorems


 Reading                Value                    Theorem         Interpretation
                         240 two-channel block
 Theorem 3.1 lossless
                            matrices; 120 lossless, 0
  trichotomy equivalence                           Theorem 3.1      p, q = 2..3; half use block diagonal with
                            inconsistency among the
  table                                         B = 0, half general B; check group by
                            three equivalent criteria.
                                                                   group that ℓ= 0, λ2 = min(µ, b), and
                                                                                nontrivial intersection of the slow
                                                                          eigenspace with C or Z are simultaneously
                                                                            true or false.
                         200 block matrices with
 Theorem 3.2          µ < b; 100 lossless, 0
  strict-channel Schur     mismatch between Schur     Theorem 3.2     For each example construct
  criterion                   positive semidefiniteness                  S = A −µI −BT (D −µI)−1B, invert
                       and ℓ= 0.                                         exactly, and check S ≥0 iff ℓ= 0.
                         2 + 2 partition ℓ= 0.0e+00;
 Theorem 4.1               after splitting endpoints,
  non-closure under       λ2 = 0.5857864376,
                                              Theorem 4.1    Take the path P4 Laplacian L; channel
  refinement         ℓ= 0.4142135624,√                              readings µ, b are the minimum eigenvalues
  (four-vertex path)        deviation from  2 −1 is
                                                                                   of the compression on the cluster-constant
                             2.2e-16.
                                                                       channel C ∩1⊥and the cluster-zero-sum
                                                                       channel Z; compare the 2 + 2 partition
                                                                               {0, 3} and {1, 2} with its refinement {0},
                                                                            {3}, {1, 2}.
                         1 + 2 + 1 partition
                        λ2 = 1.000, µ = 1.000,
 Theorem 4.2
                 ℓ= −5.6e-16; after merging
  non-closure under
                          the triangle cluster,         Theorem 4.2     Laplacian of the graph with vertices 0, 1, 2
  coarsening
                        λ2 = 1.000, µ = 1.333333,                    a triangle and 3 joined only to 0; compare
  (triangle-tail graph)
                 ℓ= 0.333333 (deviation                          partition {0} | {1, 2} | {3} with coarsening
                            1/3: 5.6e-17).                                    {0, 1, 2} | {3}.
                      At ε = 10−3,
 Theorem 5.2
                 ℓ= 2.674999660787e-07,
  simple-channel                                 Theorem 5.2    Take µ = 0 < b = 2, the rest of the
                           qε2 = 2.675000000000e-07,
  quadratic law                                                     spectrum of A is 3; φ is the unit
                              relative deviation 1.27e-07.
                                                                            eigenvector of µ, q computed as the
                                                                         quadratic form of Bφ under (D −µI)−1;
                                                                compare the numerical
                                                                    minimum-eigenvalue branch with µ −qε2.
 Theorem 6.1            3000 random real 2 × 2
  spectral-radius closed     matrices; 0 mismatch                                           2          √
                                              Theorem 6.1      Split by ∆= τ −4δ:√ ∆< 0 take   δ, form for real 2 × 2       between the closed form
                                      ∆≥0 take (|τ| +  ∆)/2; compare group
  matrices               and direct root finding.
                                                                by group with the maximum modulus of
                                                                         the two roots of the characteristic equation.
                         3000 random real 2 × 2
 Theorem 6.2
                            matrices; 0 mismatch
 Schur–Cohn unit-circle                           Theorem 6.2    Check group by group that |δ| < 1 and
                        between |δ| < 1 and
  criterion                                                                               |τ| < 1 + δ iff the spectral radius is strictly
                                 |τ| < 1 + δ and ρ < 1.
                                                                   below 1.



                      Table F.2. Hashes of recomputable materials


  File                             Content                                     First twelve digits of SHA-256
  recheck-QSV.py                    Recalculation script of this paper         cfec500adec2
  readings-QSV.csv                 Readings ledger of this paper            92183dd5ba33


   Only the first twelve SHA-256 digits are shown; one changed character changes them,
so they identify the delivered version. The values in Table F.1 are printed by the script
run, not hand-filled; any assertion not covered by the script does not appear in this table.





                                      43

<!-- page 44 -->

Appendix G. Line-by-Line Reproof and Correction
Record for Paper U

This appendix reproofs line by line the proofs of the eighteen numbered propositions:
Lemmas 2.1 to 2.4, Theorems 3.1 to 3.4, 4.1 to 4.3, 5.1 to 5.3, 6.1 to 6.3, and Proposi-
tion 6.1. First the two argument gaps found in the main text and their corrections are
listed, then the object, basis, and boundary condition of every line are given block by
block under the original numbering.

G.1 Two Argument Gaps Found This Round and the Corrections
in the Main Text

(a) The variational direction range of Lemma 2.1 was written too narrowly.
In the base text, after “w is a global minimizer”, the variation was taken only for v ∈W,
v ⊥w, and the resulting ⟨v, Tw −λw⟩= 0 only shows that Tw −λw is orthogonal to
w⊥inside W; it does not exclude a component of Tw −λw in W ⊥, so Tw = λw cannot
be concluded directly. The main text has been changed to take the variation for v ∈V ,
v ⊥w (since w is a global minimizer on V , the first variation must hold in all spatial
directions), and the inner product with w, ⟨w, Tw −λw⟩= 0, has been added. Together
these give Tw −λw ⊥V , and only then the global eigenvector conclusion. Every step in
Theorems 3.1, 3.2, and 4.1 that invokes this lemma thereby obtains the complete premise.
   (b) The proof of Theorem 5.3 originally wrote that “each branch may
be taken to be even”. This was not proved for multiplicity eigenvalue branches and
amounts to taking the conclusion as a hypothesis. The main text has switched to the
Schur root and implicit function theorem of Theorem 5.1: S(λ, ε) = A −λI −ε2C(λ)
depends only on η = ε2; at (µ, 0) the minimum eigenvalue of A −µI  is simple and
the remaining directions have a positive gap, so the root λ2 is an analytic function of
η; substituting back η = ε2 directly gives the even expansion in ε.  The subsequent
eigenvalue comparison of W = (B|E)∗R0(B|E) then only determines c2 = −q2 and no
longer relies on branch-by-branch parity.

G.2 Block-by-Block Line-by-Line Reproof

(1) Lemma 2.1 (subspace minimum and compression spectrum).
   Line 1: PWT|W is a real symmetric operator on W, so it has an orthonormal eigen-
basis and real eigenvalues; the minimum equals λmin(PWT|W) and is attained at a unit
eigenvector w.
   Line 2:  for a unit x ∈W, Tx = PWTx + (W ⊥component); the W ⊥component
disappears in the inner product with x, so ⟨x, Tx⟩= ⟨x, (PWT|W)x⟩; by minimality of
the Rayleigh quotient, ⟨x, Tx⟩≥λmin(PWT|W), and equality is attained at w.
   Line 3: suppose further that this value equals the global minimum λ of T on V . Then
⟨w, Tw⟩= λ = min∥v∥=1⟨v, Tv⟩, so w is a global minimizer on V (not merely a minimizer
inside W).
   Line 4:  for any v ∈V , v ⊥w, consider the unit vector (w + tv)/∥w + tv∥;  its
Rayleigh quotient attains the global minimum at t = 0, so the first derivative is zero;
direct expansion gives 2⟨v, Tw −λw⟩= 0.
   Line 5: also ⟨w, Tw −λw⟩= λ −λ = 0. Since {w} ⊕w⊥= V , Tw −λw is orthogonal
to all of V and must be zero, i.e. Tw = λw. This step uses symmetry of T; the conclusion



                                      44

<!-- page 45 -->

does not hold for a non-symmetric operator.
   (2) Lemma 2.2 (candidate lower bound and non-negativity of leakage).
   Line 1: C is a nonzero subspace of H; every unit c ∈C is also a unit vector of H, so
minH⟨x, Lx⟩≤minC⟨c, Lc⟩, i.e. λ2 ≤µ.
   Line 2: restricting the test vector to Z symmetrically gives λ2 ≤b; both inequalities
together give λ2 ≤min(µ, b), and rearranging, ℓ= min(µ, b) −λ2 ≥0.
   Line 3:  if C or Z is zero-dimensional, the channel reading is +∞by convention; the
other channel still has a unit vector, likewise λ2 ≤that reading, and the minimum takes
the finite one.
   Line 4: ℓ= 0 means λ2 = min(µ, b). Splitting by the total real order into µ ≤b and
b ≤µ gives respectively λ2 = µ ≤b or λ2 = b ≤µ; the reverse direction follows by direct
substitution of equality.
   (3) Lemma 2.3 (block equations for a pure-channel eigenvector).
   Line 1: for x ∈C, block according to H = C ⊕Z, L(x, 0) = (Ax, Bx).
   Line 2:  (x, 0) is a λ-eigenvector of L iff Ax = λx and Bx = 0, because the two
direct-sum components must be equal separately.
   Line 3:  for y ∈Z, L(0, y) = (BTy, Dy); (0, y) is a λ-eigenvector iff Dy = λy and
BTy = 0.
   Line 4: the above equivalence uses only the definition, with no assumption on the
spectral gap or eigenvalue multiplicity; in particular Ax = λx only says that x is an
eigenvector of A, and only with Bx = 0 does it become a pure-channel eigenvector of L.
   (4) Lemma 2.4 (inertia of the Schur complement).
   Line 1: take the block triangular T = [[I, 0], [−R−1Q, I]]; T is invertible, and T −1 =
[[I, 0], [R−1Q, I]].
   Line 2: compute T TMT: the upper-right block is QT −QTR−1R = 0, the lower-left
block is Q −RR−1Q = 0, the upper-left block is P −QTR−1Q, and the lower-right block
is R.
   Line 3: T TMT = diag(P −QTR−1Q, R); Sylvester’s inertia theorem gives equal
negative inertia indices for congruent matrices (under the premise that R is invertible),
so the negative inertia index equals the sum of those of R and the Schur complement.
   Line 4: when R is positive definite the negative inertia index is zero; M is positive
semidefinite (zero negative inertia index, no negative direction other than zero) iff the
Schur complement is positive semidefinite, and positive definite iffthe Schur complement
is positive definite. When R is indefinite, the sign of the Schur complement cannot alone
be taken as the sign of M; before use, the main text checks that D −µI or D −λI is
positive definite.
   (5) Theorem 3.1 (equivalence table of losslessness).
   Line 1:  (i) and  (ii) have the same value directly from the definition of ℓ: ℓ=
min(µ, b) −λ2, so ℓ= 0 iff λ2 = min(µ, b).
   Line 2:  (ii) ⇒(iii): λ2 = min(µ, b) must equal µ or b.  If λ2 = µ, then λ2 is the
minimum eigenvalue of the compression A on C; take a unit eigenvector c of A, then
(c, 0) ∈Eλ2(L) ∩C is nonzero; symmetrically, if λ2 = b, Eλ2(L) ∩Z is nonzero.
   Line 3: (iii) ⇒(ii): if Eλ2(L)∩C contains a nonzero vector, Lemma 2.3 gives Bc = 0,
Ac = λ2c, hence µ ≤λ2; combined with λ2 ≤µ, λ2 = µ = min(µ, b). The Z case
symmetrically gives λ2 = b = min(µ, b).
   Line 4: (iv) when µ < b, min(µ, b) = µ, so (i) ⇔λ2 = µ ⇔the C intersection that
must occur in (iii); a Z intersection in this case would force λ2 = b > µ, conflicting with
λ2 ≤µ.


                                      45

<!-- page 46 -->

   Line 5: (v) for b < µ is symmetric to (iv).
   Line 6:  (vi)  if ℓ> 0 and the C-projection of some unit slow vector f were zero,
then f ∈Z and f would be an eigenvector of L (eigenvalue λ2); by Line 3 one obtains
λ2 = b = min(µ, b), conflicting with ℓ> 0; symmetrically for the Z-projection, so both
projections of every slow vector are nonzero.
   (6) Theorem 3.2 (positive-semidefiniteness criterion via the Schur comple-
ment).
   Line 1: (a) when µ < b, the minimum eigenvalue of D −µI is b −µ > 0, so it is
positive definite and invertible. Apply Lemma 2.4 to M = L −µI; its Schur complement
is SC(µ) = A −µI −BT(D −µI)−1B.
   Line 2: ℓ= 0 ⇔λ2 = min(µ, b) = µ (by 3.1(iv)); λ2 = µ ⇔L −µI positive
semidefinite (since λ2 is the minimum eigenvalue, positive semidefiniteness is equivalent
to all eigenvalues ≥µ). Positive semidefiniteness transfers by congruence to SC(µ) ≥0.
   Line 3: (b) when b < µ, swap the direct-sum order of H to Z ⊕C; the block matrix
becomes [[D, B], [BT, A]], and the same lemma gives SZ(b) = D −bI −B(A −bI)−1BT;
the logic is verbatim symmetric to (a).
   Line 4: (c) when µ = b, λ2 = µ is equivalent to P = L−µI being positive semidefinite.
If P ≥0 and c ∈Eµ(A), then ⟨(c, 0), P(c, 0)⟩= 0; a zero quadratic-form vector of a
positive semidefinite operator must lie in the kernel, so P(c, 0) = (0, Bc) = 0, hence
Bc = 0.
   Line 5:  symmetrically for f ∈Eµ(D), P(0, f) = (BTf, 0) = 0, hence BTf = 0.
Thus B sends E into F ⊥and E⊥into the part of Z orthogonal to F; after rearranging
C = E ⊕E⊥, Z = F ⊕F ⊥, the cross block leaves only B1 : F ⊥←E⊥.
   Line 6: A −µI is positive definite on E⊥, and D −µI on F ⊥; applying Lemma 2.4
to the remaining block, P ≥0 iff (A −µI)|E⊥−BT1 ((D −µI)|F ⊥)−1B1 ≥0; the reverse
direction merges block by block.
   (7) Theorem 3.3 (necessity and non-sufficiency of the pure-channel kernel).
   Line 1:  (a) when ℓ= 0 and µ < b, Theorem 3.2(a) gives SC(µ) ≥0.  Take any
c ∈Eµ(A); cTSC(µ)c = −⟨Bc, (D −µI)−1Bc⟩≤0 (the inverse is positive definite).
   Line 2: positive semidefiniteness gives cTSC(µ)c ≥0, squeezing to zero; strict posi-
tivity of the inner product gives Bc = 0. Since c ∈Eµ(A) is arbitrary, B|Eµ(A) = 0.
   Line 3:  (b) for L0 =  [[0, 0, 0], [0, 2, 6], [0, 6, 10]], block by C = span(e1, e2), Z =
span(e3): A = diag(0, 2), D = [10], B = [0, 6], Eµ(A) = span(e1), Be1 = 0.
   Line 4: D−µI = 10, SC(0) = diag(0, 2)−(1/10)[[0, 0], [0, 36]] = diag(0, −8/5), which
has a negative eigenvalue, so µ = 0 is not the global minimum.
   Line 5: characteristic polynomial det(λI−L0) = λ[(λ−2)(λ−10)−36] = λ(λ2−12λ−           √     √                     √
16), roots 0 and 6 ± 2  13; 6 −2  13 ≈−1.21 < 0 = min(µ, b), hence ℓ= 2  13 −6 > 0.
   (8) Theorem 3.4 (row-sum–Schur criterion).
   Line 1: for g ∈C (cluster value cα),

(Lg)i = degi gi − X wijgj = X wij(gi −gj) = X X wij  (cα −cβ) = X riβ(cα −cβ).
                            j                j                  β   j∈Cβ                   β

   Line 2:  the average of (Lg) on cluster Cα  is n−1α Pi∈Cα(Lg)i = Pβ ¯rαβ(cα −cβ);
subtracting gives (PZLg)i = (Lg)i −avgCα(Lg) = Pβ(riβ −¯rαβ)(cα −cβ) = (Rg)i.
   Line 3: Lg ∈H = 1⊥automatically holds (the row sums of the graph Laplacian
are zero), so its Z component in H = C ⊕Z is exactly the cluster-wise subtraction of
averages; hence R = PZL|C = B.
   Line 4: substituting Theorem 3.2(a) gives ℓ= 0 ⇔A −µI −RT(D −µI)−1R ≥0; A

                                      46

<!-- page 47 -->

is assembled from inter-cluster total weights, and R row by row from row-sum deviations;
only weights are used throughout, no eigenvector.
   (9) Theorem 4.1 (losslessness not closed under refinement, P4).                                    √      √
   Line 1: the P4 Laplacian characteristic polynomial λ(λ−2)(λ−(2−  2))(λ−(2+  2));           √     √      √
full spectrum 0, 2 −   2, 2, 2 +   2, λ2 = 2 −   2.
   Line 2: coarse partition P = {{1, 2}, {0, 3}}: C  is spanned by g = (1, −1, −1, 1),
Lg = 2g (verified directly from neighbor values at each vertex), hence µ = 2; Z is the
intersection {x0 = x3, x1 = x2} with H, spanned by v = (0, 1, −1, 0) and w = (1, 0, 0, −1).
   Line 3: C is a one-dimensional L-invariant subspace and g is orthogonal to Z; since L
is symmetric, Z is also invariant. Removing the eigenvalue 2 of C from the full spectrum     √     √                         √
leaves 2−  2 and 2+   2, the compression spectrum on Z, hence b = 2−   2, min(µ, b) =
b = λ2, ℓ= 0.
   Line 4:  refinement P ′ = {{1, 2}, {0}, {3}}: C  is the two-dimensional inter-cluster
space containing g (Lg = 2g) and u = (1, 0, 0, −1) (orthogonal to g); Z retains only
v = (0, 1, −1, 0), whose edge-difference energy is 1 + 4 + 1 = 6, ∥v∥2 = 2, hence b = 3.
   Line 5: compute Lu = (1, −1, 1, −1);  its component on Z  is −v (⟨Lu, v⟩= −2,                                        √
∥v∥2 = 2), so PCLu = Lu + v = u, µ = 1.  Thus min(µ, b) = 1 < 2 −  2 = λ2,  √
ℓ=  2 −1 > 0.
   (10) Theorem 4.2 (losslessness not closed under coarsening, triangle-tail
graph).
   Line 1: the Laplacian characteristic polynomial of G is λ(λ−1)(λ−3)(λ−4); spectrum
0, 1, 3, 4, λ2 = 1.
   Line 2:  for P = {{0}, {1, 2}, {3}}, C = span(v1 = (0, 1, 1, −2), v2 = (−3, 1, 1, 1)).
Directly compute Lv1 = v1, Lv2 = 4v2 (vertex by vertex: vertex 0: 3(−3)−1−1−1 = −12;
vertices 1, 2: 2 −(−3) −1 = 4; vertex 3: 1 −(−3) = 4), hence µ = 1; Z = span(v =
(0, 1, −1, 0)), energy 6, norm square 2, b = 3. min(µ, b) = 1 = λ2, ℓ= 0.
   Line 3: coarsening P ′′ = {{0, 1, 2}, {3}}: C = span(w = (1, 1, 1, −3)); energy only on
the bridge edge, difference 4, square 16, norm square 12, µ = 16/12 = 4/3.
   Line 4: Z  is the two-dimensional zero-sum space inside the triangle cluster.  v =
(0, 1, −1, 0) gives Lv = 3v, compression eigenvalue 3; z = (1, −1/2, −1/2, 0) gives Lz =
(4, −3/2, −3/2, −1), cluster average 1/3; subtracting the average and zeroing vertex 3
gives (11/3)z, hence b = 3.
   Line 5: min(µ, b) = 4/3 > 1 = λ2, ℓ= 1/3 > 0; hence coarsening a lossless partition
can produce positive leakage.
   (11) Theorem 4.3 (four-vertex minimality).
   Line 1: the n = 2 nontrivial partition is only the all-singleton cluster; then C = H,
Z = {0}, µ = λ2, b = +∞, ℓ= 0; coarsening is only the single cluster, C = {0}, Z = H,
µ = +∞, b = λ2, ℓ= 0.
   Line 2: the n = 3 nontrivial partition is only type 2 + 1. Refinement can only split
the two-vertex cluster into the all-singleton cluster: C = H, Z = {0}, ℓ= 0; coarsening
can only merge into the single cluster: C = {0}, Z = H, ℓ= 0.
   Line 3: the reason: when C = H, µ = minC⟨·⟩= minH⟨·⟩= λ2; symmetrically when
Z = H, b = λ2; when C = {0}, µ = +∞by convention and the minimum takes b = λ2.
   Line 4:  the n = 3 connected simple graph isomorphism classes are only P3 and
K3 (four labeled in total); checking each first for losslessness then for refinement and
coarsening gives zero failures; n = 4 gets one failing witness each from Theorems 4.1
and 4.2, so the minimal order equals 4.
   (12) Theorem 5.1 (exact Schur root).


                                      47

<!-- page 48 -->

   Line 1: when λ < b, D −λI is positive definite and invertible. Apply Lemma 2.4 to
M = L(ε) −λI: M is congruent to diag(D −λI, S(λ, ε)); hence M ≥0 ⇔S ≥0, and
M singular ⇔S singular.
   Line 2: S(λ, ε) is continuous in λ (the inverse is continuous, the minimum eigenvalue
is continuous); differentiating d(D −λI)−1/dλ = (D −λI)−2, so

                   Sλ = −IC −ε2BT(D −λI)−2B ≤−IC < 0,

strictly negative definite.
   Line 3:  if λ1 < λ2, then S(λ1, ε) −S(λ2, ε) = − R Sλ > 0 is positive definite, so
λmin(S(λ1, ε)) > λmin(S(λ2, ε)), and λ 7→λmin(S) is strictly decreasing.
   Line 4: as λ →−∞, the minimum eigenvalue of A −λI →+∞, while the norm
of ε2BT(D −λI)−1B →0, so λmin(S) →+∞.  At λ = µ, take a unit φ ∈Eµ(A);
⟨φ, S(µ, ε)φ⟩= −ε2⟨Bφ, (D −µI)−1Bφ⟩≤0, so λmin(S(µ, ε)) ≤0.
   Line 5:  continuity, strict decrease, and the two endpoint signs give a unique root
λ∗(ε) ∈(−∞, µ] with λmin(S) = 0. At the root S is positive semidefinite and singular,
so L(ε) −λ∗I is positive semidefinite and singular, and λ∗is an eigenvalue; for λ < λ∗, S
is positive definite so L(ε) −λI is positive definite, hence λ∗is the minimum eigenvalue
λ2(ε).
   (13) Theorem 5.2 (simple-channel quadratic law).
   Line 1: by Theorem 5.1, λ2(ε) is the root of f(λ, ε) := λmin(S(λ, ε)) = 0; at (µ, 0),
S(µ, 0) = A−µI, the zero eigenvalue is simple because Eµ(A) is one-dimensional, ∂λf < 0,
and the implicit function theorem gives that ε 7→λ2(ε) is real analytic near 0.
   Line 2:  expand λ = µ + c1ε + c2ε2 + · · · ; take the analytic eigenvector v(ε) =
φ + εw + ε2u + · · · and set ⟨φ, v(ε)⟩= 1; the constant parts of wC, uC are orthogonal to
φ.
   Line 3:  first order: C-component (A −µI)wC −c1φ = 0; inner product with φ
gives c1 = 0, and since (A −µI) is positive definite on φ⊥, wC = 0; Z-component
(D −µI)wZ + Bφ = 0, hence wZ = −R0Bφ.
   Line 4: second-order C-component (A −µI)uC + BTwZ −c2φ = 0; inner product
with φ gives c2 = ⟨Bφ, wZ⟩= −⟨Bφ, R0Bφ⟩= −q.
   Line 5: parity: U = diag(IC, −IZ) gives L(−ε) = UL(ε)U; the spectra coincide, so
λ2 is even, all odd terms in the expansion vanish, λ2 = µ −qε2 + O(ε4), ℓ= qε2 + O(ε4).
   Line 6: (b) q = 0 ⇔Bφ = 0 (R0 positive definite). When Bφ = 0, L(ε)(φ, 0) =
(µφ, 0) for all ε; for small ε, S(µ, ε) remains positive definite on φ⊥(the norm of ε2BTR0B
is below the original spectral gap δ1), the unique root is µ, hence ℓ= 0.
   Line 7: (c) when q > 0, ℓ= qε2 +O(ε4) = ε2(q +O(ε2)); for sufficiently small nonzero
ε the bracket is positive, hence ℓ> 0.
   (14) Theorem 5.3 (degenerate-channel quadratic law).
   Line 1: µ < b, E = Eµ(A) of dimension d ≥2, R0 = (D−µI)−1 positive definite, W =
(B|E)∗R0(B|E) a real symmetric positive semidefinite operator on E, largest eigenvalue
q2 ≥0.
   Line 2: by the Schur root of Theorem 5.1, S(λ, ε) = A −λI −ε2C(λ), C(λ) =
BT(D −λI)−1B. At (µ, 0), the null space of S(µ, 0) = A −µI is E, the gap on E⊥is
≥δ > 0, and S is analytic in η = ε2; hence the minimum root λ2 is an analytic function
of η.
   Line 3: write λ2(µ+σ) = µ−α1η+O(η2); taking first-order perturbation of S(µ+σ, ε)
on E, the first-order term in η is σPE −(B|E)∗R0(B|E) = σIE −W; the zero of the
minimum eigenvalue requires σ = λmax(W) = q2, hence α1 = q2, i.e. λ2 = µ−q2ε2+O(ε4),

                                      48

<!-- page 49 -->

ℓ= q2ε2 + O(ε4).
   Line 4:  equivalently, expanding for any unit φ ∈E, the first-order equation gives
C-component wC = 0, Z-component wZ = −R0Bφ; inner product of the second order
with φ gives c2 = −⟨Bφ, R0Bφ⟩= −⟨φ, Wφ⟩; the condition PEBTwZ = c2φ becomes
Wφ = −c2φ, so φ is an eigenvector of W and c2 takes −ν; the minimum takes ν = q2.
   Line 5: the remaining eigenvalues νj ≤q2 of W give µ−νjε2+O(ε4) ≥µ−q2ε2+O(ε4)
(small ε); the n −d eigenvalues not split off stay at least δ > 0 from µ at ε = 0 and
remain above µ + δ/2 for small ε, so the minimum in the full spectrum is the branch
corresponding to the largest ν.
   Line 6: (b) q2 = 0 ⇔W = 0 ⇔B|E = 0; then L(ε)(φ, 0) = (µφ, 0) for all φ ∈E and
all ε; for small ε, S(µ, ε) remains positive definite on E⊥with kernel E, and the root µ
gives ℓ= 0. (c) when q2 > 0, ℓ= ε2(q2 + O(ε2)), positive for small nonzero ε.
   (15) Theorem 6.1 (spectral-radius closed form for a real 2 × 2 matrix).                               √
   Line 1: characteristic polynomial z2 −τz + δ, roots (τ ±  ∆)/2, ∆= τ 2 −4δ.                        √
   Line 2: when ∆< 0, the two roots are (τ ±i  −∆)/2, squared modulus (τ 2 −∆)/4 =                                  √
(τ 2 −(τ 2 −4δ))/4 = δ; ∆< 0 implies δ > τ 2/4 ≥0, so δ > 0, ρ =   δ.                       √
   Line 3: when ∆≥0, both roots real, s =  ∆≥0; for any real τ, max(|τ+s|, |τ−s|) =
|τ| + s (split into τ ≥0 and τ < 0 to remove the absolute value directly); dividing by 2        √
gives ρ = (|τ| +  ∆)/2.
   Line 4:  at ∆= 0 both branches give |τ|/2, so the formula is continuous at the
triangular boundary; this piecewise formula holds for any real 2 × 2 matrix, with no
invertibility or non-negativity requirement.
   (16) Theorem 6.2 (2 × 2 Schur–Cohn criterion).
   Line 1: ρ < 1 ⇔both characteristic roots lie in the open unit disk. Consider ∆< 0              √
first: by Theorem 6.1 ρ =   δ, and ∆< 0 gives δ > τ 2/4 ≥0, so ρ < 1 ⇔δ < 1.                 √         √        √
   Line 2: when ∆< 0, |τ| < 2  δ. If δ < 1, then 2  δ < 1 + δ ((1 −   δ)2 > 0,  δ̸ = 1),                                    √
hence |τ| < 1 + δ; conversely, under |δ| < 1 and ∆< 0, δ < 1 and ρ =   δ < 1.
   Line 3: when ∆≥0, denote the real roots r1 ≤r2. ρ < 1 ⇔−1 < r1 ≤r2 < 1. If it
holds, p(1) = (1−r1)(1−r2) > 0 ⇒1−τ +δ > 0 ⇒τ < 1+δ; p(−1) = (1+r1)(1+r2) >
0 ⇒1 + τ + δ > 0 ⇒τ > −(1 + δ); also |δ| = |r1r2| < 1.
   Line 4:  conversely assume |δ| < 1 and |τ| < 1 + δ (i.e.  p(±1) > 0).  If r2 ≥1:
r1 < 1 gives p(1) ≤0, contradiction; r1 ≥1 gives δ = r1r2 ≥1, contradiction, so r2 < 1.
If r1 ≤−1:  r2 > −1 gives p(−1) ≤0, contradiction; r2 ≤−1 gives δ = r1r2 ≥1,
contradiction, so r1 > −1. Hence both roots lie in (−1, 1) and ρ < 1.
   (17) Theorem 6.3 (skew-symmetric perturbation and exceptional point).
   Line 1: M(γ) = [[a, b + γ], [b −γ, d]]; trace τ = a + d independent of γ; determinant
ad−(b+γ)(b−γ) = ad−b2 +γ2 = δ0 +γ2; discriminant τ 2 −4δ = (a−d)2 +4b2 −4γ2 =
∆0 −4γ2.                                      √
   Line 2: when g = ∆0/4 > 0, |γ| < √g gives ∆> 0, the two roots (τ ±  ∆)/2 are real
and distinct; |γ| = √g gives ∆= 0, double root τ/2; at this point M −τ/2 I is nonzero
(otherwise a = d, b + γ = 0, b −γ = 0 ⇒g = 0), hence geometric multiplicity 1 and
defective.
   Line 3: |γ| > √g gives ∆< 0, roots τ/2 ± (i/2)√4γ2 −∆0, conjugate; by the ∆< 0
branch of Theorem 6.1, ρ = √δ0 + γ2, and δ0 + γ2 increases strictly with |γ|.
   Line 4: g = 0 is equivalent to b = 0 and a = d; then M(γ) = [[a, γ], [−γ, a]]; γ = 0 is
the scalar aI; for γ̸ = 0 the eigenvalues are a ± i|γ|, squared modulus a2 + γ2 = δ0 + γ2,
so the spectral-radius formula is unchanged.
   (18) Proposition 6.1 (failure of non-invertible interlacing).


                                      49

<!-- page 50 -->

   Line 1: M = [[0, b], [c, 0]], characteristic polynomial det(zI −M) = z2 −bc; when               √    √
bc > 0 the eigenvalues are ±  bc, ρ =   bc.                                    √
   Line 2:  the readings of both diagonal blocks are 0, while ρ =   bc > 0 can be
arbitrarily large; hence a non-invertible matrix has no interlacing lower bound under
which the global spectral radius equals the smaller of the two diagonal readings.
   Line 3: the slow mode (maximum-modulus eigenvector) comes from the off-diagonal
coupling; neither diagonal block itself contains this mode. This explains the boundary
that Chapter 6 establishes closed forms only for 2×2 and does not extrapolate to general
n.

G.3 Recomputation Boundary

The line-by-line reproof of this appendix uses only the finite-dimensional linear algebra,
homological algebra, and finite-field counting already stated in the main text; the ALL
PASS of the accompanying recheck script serves only as a Measured calibration and does
not replace the universal reasoning above. The corrected text of the main text agrees
item by item with the formulas cited in this appendix; for propositions unchanged in the
main text, the proof lines correspond verbatim to the base text.

End of article.





                                      50