

<!-- page 1 -->

    The Ladder of Truncation T: Multi-Channel
    Interference Ledgers—k-Channel Compression
   Identities, Sharp Frobenius Leakage Bounds, and
            Orthogonal Merge Ladders

                Zhou Changzheng, Zhou Ziqing
                   Email: ziqing-zhou@outlook.com

                      December 31, 2026



                                  Abstract

         This paper advances the two-channel spectral-leakage algebra of Paper S to any
       finite number k of channels and gives an exact merge formula for the orthogonal-
     merge boundary G-4. The nonzero spectral ground space is decomposed into k
      pairwise orthogonal channels; λ2 is the global second eigenvalue and ai is the mini-
    mum energy quotient in channel i. Let M be the matrix of normalized components
       of a unit slow eigenvector f, with diagonal entries ρi and off-diagonal couplings κij.
     The first group of results proves the compression identity λ2 = λmin(M), the com-
     ponent equation Mc = λ2c, four degenerations (two-channel, block-diagonal, single-
      channel, and two-active), and the Weyl sandwich mini ai −∥K∥2 ≤λ2 ≤mini ai.
     The second group gives the strict quadratic bound ℓ< S/(ρ(2) −ρ(1)) for the
     unordered coupling-square sum S = Pi<j κ2ij, where ℓ= mini ai −λ2; the constant
     1 is sharp on a two-channel family and the ratio tends monotonically to 1 as the
      coupling tends to zero. The third group gives the k-channel trichotomy, the three-
      channel characteristic polynomial and Cardano closed form, and an exact Schur-
     complement reduction. The fourth group treats merge ladders: in the orthogonal
      three-sector model λ2 is the smallest eigenvalue of a 3 × 3 compression, every two-
      sector reading is at least as large, and equality for a pair holds exactly when a slow
      eigenvector is supported on the corresponding coordinate plane. An explicit family
      with diagonal entries 1 and equal negative off-diagonal entries proves that every
      proper principal compression has minimum eigenvalue strictly larger than that of
      the full matrix. The proof separates the channel minimum gaps from the diagonal
       entries of M through the slacks δi = ρi −ai, which vanish automatically in the
     two-mode setting but are indispensable for k > 2. Equality for a pair of sectors is
      characterised by a zero coordinate of a least eigenvector, and the explicit descending
      family has every proper principal block strictly above the full minimum. All eleven
     numbered theorems and two lemmas are proved in the text; four machine-check
      paths sharing no critical code report zero failures. The two-channel formulas and
      sharp constants of Papers P and S are recovered as the case k = 2; the orthogonal
      part of G-4 is closed, while non-orthogonal merging is registered as residual T-1.

Keywords: ladder of truncation; spectral compression; channel leakage; Frobenius bound;
trichotomy; Schur complement; merge ladder; Cardano formula


                                      1

<!-- page 2 -->

1  Introduction

1.1  What This Paper Owes the Reader

This paper owes the reader an algebra that covers any finite number of channels and
carries the three central assertions about two-channel leakage—the compression iden-
tity, the sharpness of the quadratic constant, and the trichotomy for zero leakage—into
the k-channel setting, while giving an exact answer on merge ladders. Paper S wrote
two-channel leakage as the smallest eigenvalue of a 2 × 2 compression, proved that the
quadratic bound is strict in every instance while the constant 1 cannot be lowered, and
identified zero leakage with the intersection of the second eigenspace and a channel.
Its boundary G-4 left open what happens when two nested ladders meet at a common
coarsening: the min-plus law of a single sequence no longer applies, and a gap formula or
extremal characterization at the meeting point is required. This paper completes both
tasks.  Chapter 3 establishes the k-channel compression identity, the Weyl sandwich,
the strict quadratic bound in the unordered Frobenius sum, sharpness of the constant,
the k-channel trichotomy, the three-channel Cardano formula, and the Schur reduction.
Chapter 4 treats orthogonal merge ladders, giving the 3 × 3 merge formula, the criterion
for strict pairwise descent, and an explicit strictly descending family for every k ≥3.
   The boundaries are stated first. The diagonal entry ρi of the channel matrix M is the
energy quotient of a slow-eigenvector component, not the channel minimum gap ai; they
are related by the slack δi = ρi −ai ≥0. In the two-mode model of Paper S alignment
is automatic, so ρi = ai; for arbitrary k it is not, and the key inequalities below keep
ai and ρi separate. Second, the orthogonal-sector case of G-4 is solved completely; non-
orthogonal fibres have a non-identity Gram matrix and require a generalized eigenvalue
problem, registered as residual T-1 with its restart condition. Third, the pure weight-
matrix characterization G-2 and the non-reversible-chain boundary G-3 remain open
exactly as in Paper S.
   The order is: Chapter 2 fixes channels, channel gaps, component energy quotients,
and leakage, and proves two basic lemmas; Chapter 3 gives eight main theorems, from
compression and degenerations through the two inequalities, sharpness, trichotomy, three-
channel closed form, and Schur reduction; Chapter 4 treats merge ladders; Chapter 5
reconciles the results with Paper S and registers residuals; Chapter 6 reports four machine-
check paths; Chapter 7 concludes. The appendices give hashes, readings, a coverage
table, algebraic derivations, boundary examples, explicit calculations, terminology, review
questions, a verification checklist, and alternative proofs.

1.2  Main Results and Theorem List

Table 1.1 lists the eleven numbered theorems with their level and proof status.





                                      2

<!-- page 3 -->

                   Table 1.1: List of theorems, levels, and proof status


 Item              Level    Content                                                              Status
 Theorem 3.1     L4      k-channel compression identity and component eigen-equation          Proved (F-i)
 Theorem 3.2     L3      Four degenerations: two-channel, block-diagonal, single-channel,        Proved (F-i)
                              two-active
 Theorem 3.3     L3     Weyl sandwich mini ai −∥K∥2 ≤λ2 ≤mini ai                       Proved (F-i)
 Theorem 3.4     L4       Strict quadratic bound ℓ< S/(ρ(2) −ρ(1))                           Proved (F-i)
 Theorem 3.5     L2      Sharpness of constant 1 and monotone family                        Proved (F-i)
 Theorem 3.6     L3      k-channel trichotomy and pure-channel intersection                   Proved (F-i)
 Theorem 3.7     L3      Three-channel characteristic polynomial and Cardano form            Proved (F-i)
 Theorem 3.8     L3      Exact Schur reduction and computable upper bound                  Proved (F-i)
 Theorem 4.1     L3      3 × 3 merge formula for three orthogonal sectors                      Proved (F-i)
 Theorem 4.2     L3       Explicit strict-descent family for every k ≥3                         Proved (F-i)
 Theorem 4.3     L3       Criterion for pairwise equality and zero coordinates                   Proved (F-i)


1.3  Position Relative to Nearby Work

The first neighbour is Paper S. Its compression identity takes two orthogonal channels
H1, H2, normalizes the two components of the slow vector, and obtains a 2 × 2 matrix
whose smaller eigenvalue is λ2; its quadratic bound is ℓ< κ2/(2g) with 2g the channel
difference; its trichotomy says ℓ= 0 exactly when the second eigenspace meets a channel
nontrivially. Theorem 3.1 returns literally to that identity at k = 2; Theorem 3.2(i) to its
quadratic formula; Theorems 3.3, 3.4 and 3.6 to the sandwich, the quadratic bound, and
the trichotomy. The novelty is threefold: the slack between ρi and ai appears at k ≥3;
pairwise cancellations between coupling terms occur, so no single least two-channel pair
gives the global minimum; and a merge graph changes from a chain into a diamond with
common coarsening, where one prefix sum is insufficient.
   The second neighbour is variational perturbation theory: Courant–Fischer minimax,
Weyl monotonicity, and Cauchy interlacing [3, 2]. Theorem 3.3 is a direct Weyl applica-
tion and Theorem 3.8 is the Schur determinant identity; Theorem 4.2 and 4.3 are direct
consequences of Cauchy interlacing. The contribution is to assemble these standard tools
on the particular matrix of slow-vector components, and to write the quadratic bound
as a strict inequality between the unordered coupling-square sum S and the diagonal
difference d = ρ(2) −ρ(1). At m = 2 this is κ2/(2g); for m ≥3 the same constant 1
survives and is sharp on the two-channel family.
   The third neighbour is residual and Cardano theory in numerical linear algebra [5,
6, 7, 11]. Theorem 3.4 obtains a strict bound from a positive-definite quadratic-form
discriminant; Theorem 3.5 rationalizes the ratio; Theorem 3.7 writes the least eigenvalue
of a 3 × 3 compression as an explicit function of the trace, second elementary symmetric
sum, and determinant. Thus a three-channel merge requires one arccos and a cosine,
not iterative root finding.  External hard benchmarks are Weyl monotonicity, Cauchy
interlacing, the Schur determinant factorization [4, 8], and Cardano’s formula. The four
machine-check paths use exact rational root isolation, 70-digit random matrices, symbolic
identities, and an 80-digit sharpness sequence; total failures are zero. These finite checks
certify consistency only, not the general proofs.

1.4  Notation
Let R be the real field, H a finite-dimensional Euclidean space, with inner product ⟨·, ·⟩
         qand norm ∥x∥=   ⟨x, x⟩. Let L be a real symmetric positive semidefinite operator on H
with kernel span{e0}, where ∥e0∥= 1. Put H0 = e⊥0 and λ2 = minx∈H0,∥x∥=1⟨x, Lx⟩> 0.
Decompose H = H0 = Lki=1 Hi into k pairwise orthogonal nonzero subspaces, each


                                      3

<!-- page 4 -->

of dimension at least one.  For a nonzero x ∈Hi, put RL(x) = ⟨x, Lx⟩/⟨x, x⟩and
ai = minx∈Hi,∥x∥=1⟨x, Lx⟩. Then λ2 ≤ai for all i; put a(1) = mini ai and ℓ= a(1) −λ2 ≥0.
For a matrix A, denote its least eigenvalue by λmin(A), its spectral norm by ∥A∥2, and
its Frobenius norm by ∥A∥F. Define S = Pi<j κ2ij, counting unordered pairs only; the
full Frobenius square of the off-diagonal part is 2S. “Channel” means Hi; “component”
means the orthogonal projection ui = Pif of the slow vector; the reading ρi is the energy
quotient on the normalized component. These terms agree with Paper S.


2  Channel Decomposition and Two Basic Lemmas

2.1  Channel Gaps and Leakage
Definition 2.1 (k-channel decomposition). Call H0 = Lki=1 Hi a k-channel orthog-
onal decomposition if every Hi is nonzero and the summands are pairwise orthogonal;
the compression of L to a channel need not be block diagonal. For each i, the channel
gap is ai = min∥x∥=1,x∈Hi⟨x, Lx⟩; compactness of the unit sphere makes it attained since
Hi ⊂H0 and L is symmetric, and ai ≥λ2. The leakage is ℓ= mini ai −λ2. For k = 2
with H1, H2 the cluster-constant and cluster-zero-sum channels of Paper S, a1, a2 are its
aggregate and fibre gaps and ℓis its leakage.
   Definition 2.2 (channel components of a slow eigenvector). Let f be any unit
slow eigenvector, Lf = λ2f, and set ui = Pif, ci = ∥ui∥, active set I = {i : ci > 0},
m = |I|.  For i ∈I put ei = ui/ci, ρi = ⟨ei, Lei⟩, κij = ⟨ei, Lej⟩for   i̸ = j, and let
M = (Mij) with Mii = ρi, Mij = κij. Call ρi the energy quotient of component i; the
configuration is aligned in channel i if ρi = ai, and the slack is δi = ρi −ai ≥0.  If all
δi = 0, the slow vector is aligned on all active channels.
   Three logical boundaries are fixed.   If a channel projection  is zero, that channel
is omitted from the active matrix M, but still participates in ai and ℓ; deleting zero
components simplifies M without changing λ2 or ℓ.  All statements about M use the
active set I. The active set is nonempty because  f̸ = 0. Since Hi ⊂H0, λ2 ≤ai and
ℓ≥0; since ei is a unit vector in Hi, ρi = ⟨ei, Lei⟩≥ai and δi ≥0. Equality in the
two inequalities corresponds respectively to a pure-channel slow vector and to aligned
components, and the two cases must not be confused.

2.2  Two Basic Lemmas
Lemma 2.1. For every channel i, λ2 ≤ai. There holds ai = λ2 if and only if there exists
a unit x ∈Hi with Lx = λ2x. Moreover ai = λ2 for some i implies ℓ= 0.

Proof.  If ai = λ2, choose a unit x ∈Hi with ⟨x, Lx⟩= ai = λ2; since x ∈H0 and λ2 is
the global minimum on H0, x is a global minimizer, and the variational equation gives
Lx = λ2x. Conversely, Lx = λ2x with unit x ∈Hi gives ai ≤⟨x, Lx⟩= λ2 ≤ai. Finally
ai = λ2 implies a(1) ≤ai = λ2 ≤a(1), hence a(1) = λ2 and ℓ= 0.

Status: Proved. Meaning preserved: existence under the stated hypotheses, without
constructivity or uniqueness. Easily misread as: explicit construction, computability, or
uniqueness.

Lemma 2.2 (Rayleigh representation of the component matrix). In the notation of Def-
inition 2.2, for every c = (ci)i∈I ∈Rm, set f = Pi∈I ciei. Then f ∈H0, ⟨f, Lf⟩= cTMc,

                                      4

<!-- page 5 -->

and ∥f∥2 = Pi c2i .  Hence M  is symmetric, λmin(M) ≥λ2, and its diagonal satisfies
ρi ≥ai and δi ≥0.

Proof. Since ei ∈Hi ⊂H0 and H0 is linear, f ∈H0; expanding gives ⟨P ciei, L P cjej⟩=
Pi,j cicj⟨ei, Lej⟩= cTMc, and orthogonality with ci = ∥ui∥> 0 gives ∥f∥2 = P c2i . For
nonzero c, RL(f) = cTMc/∥c∥2 ≥λ2; taking the least eigenvector gives λmin(M) ≥λ2.
Also ρi = ⟨ei, Lei⟩≥minx∈Hi RL(x) = ai.

Status: Proved. Meaning preserved: the branch under the hypotheses of the two basic
lemmas. Easily misread as: an unconditional conclusion after removing the hypotheses.
   The matrix M is not the matrix of the compression of L to the channels in their own
bases: its basis vectors ei are the component directions of the slow eigenvector, not the
minimum-energy vectors of the channels. Thus ρi need not equal ai; the difference δi is
the channel-by-channel form of the two slack terms in the general case of Paper S. All
identities involving only ρi are exact compression identities; any statement reaching ai
must pay δi ≥0 or assume alignment. Confusing ρi with ai produces the false statement
that the channel matrix is a compression of the channels in their own bases; this paper
never uses it.
  When the diagonal entries are ordered, we write ρ(1) ≤ρ(2) ≤· · · ≤ρ(m) and per-
mute the off-diagonal entries accordingly; this is a coordinate permutation preserving
eigenvalues, diagonal differences, and S.   If the least diagonal entry has multiplicity,
the configuration is diagonally degenerate: Theorem 3.4 requires ρ(1) < ρ(2); when the
diagonal difference vanishes, its right side is undefined and one must use the linear bound
of Theorem 3.3.


3  The k-Channel Compression Identity and Quanti-
    tative Leakage Bounds

3.1  The Compression Identity
Theorem 3.1 (k-channel compression identity, L4, F-i). Let H0 = Lki=1 Hi be an or-
thogonal decomposition, f a unit slow eigenvector, ui = Pif,  ci = ∥ui∥, active set
I = {i : ci > 0}, m = |I|. Set ei = ui/ci, Mij = ⟨ei, Lej⟩, and c = (ci)i∈I. Then

                           λ2 = λmin(M),   Mc = λ2c;

equivalently, c/∥c∥is a least eigenvector of M. A channel with zero projection on f may
be deleted, and the conclusion remains true for the active matrix.

Proof. By Lemma 2.2, for nonzero x ∈Rm,

              xTMx    ⟨g, Lg⟩
                =      ≥λ2,     g = X xiei ∈H0,
                    ∥x∥2     ∥g∥2                                i

so λmin(M) ≥λ2. On the other hand f = Pi ciei and ∥f∥2 = Pi c2i = 1, hence cTMc =
⟨f, Lf⟩= λ2. Thus the Rayleigh quotient of c equals λ2, and

                                   cTMc
                           λmin(M) ≤λ2 =           .
                                                ∥c∥2

                                      5

<!-- page 6 -->

Therefore λmin(M) = λ2, and since c attains the minimum Rayleigh quotient of a sym-
metric matrix, c lies in the least eigenspace: Mc = λ2c.  If a zero-component channel is
deleted, its coordinate is identically zero; deleting the corresponding zero row and column
leaves the nonzero eigenvalues unchanged.

Status: Proved. The theorem compresses the global slow mode of k channels without
loss into an m × m symmetric matrix, where m is the number of channels actually met
by f, not necessarily k.  It is a compression to span{e1, . . . , em}, not to the channel
subspaces themselves. Once f is given, M is computable and λ2 is its least eigenvalue.
Two useful consequences are λ2 ≤ρi for all active i and,  if a component direction is
itself an eigenvector of L, equality ρi with the corresponding eigenvalue. A component
direction must not be mistaken for a spectral basis of the channel; this is the source of
the repeated separation between ai and ρi.

      Global space H0 = Lki=1 Hi         Unit slow vector f            Component matrix
           orthogonal channels             ui = Pif, ei = ui/ci             Mij = ⟨ei, Lej⟩




                                                                                   Rayleigh quotient


                                         Exact identity
                                    λ2 = λmin(M), Mc = λ2c


                Active set I = {i : ci > 0}; zero components are removed, not padded with zero eigenvalues.

Figure 3.1: The compression chain: channel decomposition, normalized components, and the
exact component matrix.


3.2  Four Degenerations

Theorem 3.2 (Four degenerations, L3, F-i). With the notation above:

                      q   1. If m = 2, then λ2 = (ρ1 + ρ2)/2 −   (ρ1 −ρ2)2/4 + κ212 and ℓ≤ρ1 −λ2;  if both
     components are aligned, ℓ= √g2 + κ2 −g with g = (ρ2 −ρ1)/2 for ρ2 ≥ρ1.

   2. If κij = 0 for all  i̸ = j, then λ2 = mini ρi; if some i attains minj ρj, that channel is
      aligned, ai = ρi = λ2.

   3. If I = {p}, then λ2 = ap = ρp, ℓ= 0, and f is a pure-channel slow vector.

   4. If I = {p, q}, then all other projections vanish, M  is the corresponding 2 × 2
     symmetric matrix, and λ2 is given by (i). A 2 × 2 principal block selected from
     a larger active matrix only gives an upper bound for λ2.

Proof. (i) is the smaller eigenvalue of {{ρ1, κ}, {κ, ρ2}}. With g = |ρ2 −ρ1|/2, ρ(1) −
λ2 = √g2 + κ2 −g; alignment gives ℓ= √g2 + κ2 −g.  (ii) follows from the diagonal
spectrum and the sandwich λ2 ≤ai ≤ρi.  (iii) gives M = [ρp] = [⟨f, Lf⟩] = [λ2], and
λ2 ≤ap ≤ρp = λ2. (iv) follows from deleting zero coordinates in Theorem 3.1.

Status: Proved. The 2 × 2 expression of (iv) cannot be applied to arbitrary coordinate
pairs of a larger matrix: by interlacing such a principal block has minimum eigenvalue at
least λ2, usually strictly larger.

                                      6

<!-- page 7 -->

Theorem 3.3 (Weyl sandwich, L3, F-i). Let K = (κij) be the off-diagonal part of M,
with zero diagonal. Then

                min ai −∥K∥2 ≤min ρi −∥K∥2 ≤λ2 ≤min ai.
                                        i                              i                                       i

Equivalently ℓ≤∥K∥2.

Proof. By Theorem 3.1, λ2 = λmin(M). Write M = D + K with D = diag(ρi). Weyl
monotonicity gives

                  λmin(M) ≥λmin(D) −∥K∥2 = min ρi −∥K∥2.
                                                                                               i
Since ρi ≥ai, we have mini ρi−∥K∥2 ≥mini ai−∥K∥2. The upper bound follows because
every channel minimum is a Rayleigh quotient on H0, whose global minimum is λ2.

Status: Proved. This linear bound remains valid under diagonal degeneracy, but it is
weaker when the diagonal gaps are small. The next bound is quadratic in the coupling
and strict.

3.3  Strict Quadratic Bound in the Unordered Sum

Theorem 3.4 (Strict Frobenius quadratic bound, L4, F-i). Let m ≥2 and, after re-
ordering, let ρ(1) < ρ(2). Put d = ρ(2) −ρ(1) > 0, S = Pi<j κ2ij, and assume K̸ = 0. Then
λ2 < ρ(1) and
                                      S     S
                 0 ≤ℓ= min ai −λ2 ≤ρ(1) −λ2 <  =                 .
                                                   i                    d     ρ(2) −ρ(1)
Proof. Reorder the coordinates so that ρ1 = ρ(1) and write M =    ρ1b bTA   with A =
Drest + Krest. Let b = (κ1j)j≥2, u = ∥b∥2, F = ∥Krest∥F, and Srest = P2≤i<j κ2ij. Then
F 2 = 2Srest, S = u2 + Srest = u2 + F 2/2. Put t = S/d and

    Q(x, w) = (x, w)T M −(ρ1 −t)Im (x, w) = tx2 + 2x bTw + wT(A −ρ1I + tI)w.

The diagonal entries of A −ρ1I + tI are at least d + t, and the spectral norm of its
off-diagonal part is at most F. Hence

                  wT(A −ρ1I + tI)w ≥(d + t −F)∥w∥2.

Using |2xbTw| ≤2u|x|∥w∥gives

                  Q(x, w) ≥tx2 −2u|x| ∥w∥+ (d + t −F)∥w∥2.

First,
                        d2 + u2 + F 2/2 −dF    (d −F/2)2 + u2 + F 2/4
         d + t −F =             =              > 0.
                            d                     d
Second, the positivity of the 2 × 2 quadratic form requires u2 < t(d + t −F). Writing
s = u2 + F 2/2 = S, this is equivalent to

                               s(d2 + s −dF) −u2d2 > 0.

Since u2 = s −F 2/2, the left side equals s2 −sdF + d2F 2/2, and

                  4 s2 −sdF + d2F 2/2 = (2s −dF)2 + d2F 2 > 0

because K̸ = 0 makes the two squares not vanish simultaneously. Thus Q(x, w) > 0
for every nonzero (x, w), so M −(ρ1 −t)I is positive definite and λ2 > ρ1 −t. Finally
ℓ≤ρ(1) −λ2 < t = S/d.

                                      7

<!-- page 8 -->

Status: Proved. At k = 2, F = 0, S = κ2, d = ρ2 −ρ1, and S/d = κ2/d is exactly the
quadratic bound of Paper S. The bound is strict in every admissible instance. Using the
full Frobenius square would write the same result as (ρ(1) −λ2) < ∥K∥2F/(2d); the factor
1/2 is only the double count of off-diagonal entries.

Theorem 3.5 (Sharpness of the constant 1, L2, F-i). For the aligned two-channel family
take M =  κ0 κd  with d > 0, κ > 0. Then
           √          √
               d −  d2 + 4κ2            d2 + 4κ2 −d        2κ2
            λ2 =                        ,   ℓ=         = √                      2                    2            d2 + 4κ2 + d.
                           √
The ratio to the bound S/d = κ2/d is R(κ) = 2d/(  d2 + 4κ2 + d), which satisfies 0 <
R < 1, tends to 1 as κ →0+, is strictly decreasing in κ, and approaches 1 strictly from
below as κ decreases.

Proof. The characteristic equation is λ2 −dλ −κ2 = 0; its smaller root is λ2.  Since                    √                 √
ℓ= 0 −λ2, rationalizing gives ℓ= 2κ2/(  d2 + 4κ2 + d) and hence R = 2d/(  d2 + 4κ2 +
d) ∈(0, 1), with limit 2d/(2d) = 1 as κ →0.  Its derivative with respect to x = κ2 is
negative. If a constant c < 1 satisfied ℓ≤cS/d for all members of the family, then R ≤c
for all small κ, contradicting R →1.

Status: Proved. Theorems 3.4 and 3.5 together reproduce the logic of Paper S: strict in
every instance, but the constant cannot be lowered. The sharp family can be embedded
in k ≥3 by direct sums of channels uncoupled from e1, e2.

3.4  Trichotomy and Channel Intersection
Theorem 3.6 (k-channel trichotomy, L3, F-i). For any orthogonal decomposition H0 =
Lk  i=1 Hi, let Eλ2(L) = {x ∈H0 : Lx = λ2x}. The following are equivalent:

  (a) ℓ= 0;

  (b) Eλ2(L) ∩Hi̸ = {0} for some i.

Moreover,  if ℓ> 0, every unit slow eigenvector has at least two active channels; con-
versely, a pure-channel slow eigenvector forces ℓ= 0.

Proof.  If ℓ= 0, then a(1) = λ2 and some ai = λ2; Lemma 2.1 gives nonzero x ∈Eλ2(L) ∩
Hi. Conversely, such a nonzero x gives ai = λ2 and ℓ= 0. If ℓ> 0 and a unit slow vector
f lay in some Hi, then ai = λ2 and ℓ= 0, contradiction.

Status: Proved. At k = 2 this is the trichotomy of Paper S. For k ≥3, ℓ> 0 guarantees
at least two active channels but not that all channel projections are nonzero.

3.5  Three-Channel Closed Form and Schur Reduction

Theorem 3.7 (Three-channel characteristic polynomial and Cardano form, L3, F-i). Let
m = 3, M symmetric with diagonal ρ1, ρ2, ρ3 and off-diagonal entries κ12, κ13, κ23. Put
s1 = ρ1 + ρ2 + ρ3, s2 = ρ1ρ2 + ρ1ρ3 + ρ2ρ3 −κ212 −κ213 −κ223, and s3 = det M. Then

                       χM(λ) = λ3 −s1λ2 + s2λ −s3.



                                      8

<!-- page 9 -->

Put p = s2 −s21/3 and q = −2s31/27 + s1s2/3 −s3.  If p = 0, then M  is scalar and
λ2 = s1/3. If p < 0, put

                3q s −3 !     s −p           s1        θ −2πj
     θ = arccos                  ,   r = 2        ,   λ(j) =  + r cos             ,   j = 0, 1, 2.
               2p   p             3          3          3

Then the eigenvalues of M are λ(0), λ(1), λ(2), and λ2 = minj λ(j).

Proof. Expanding det(λI −M) gives the characteristic polynomial. The substitution
λ = y + s1/3 yields y3 + py + q = 0. If µr are the eigenvalues, then

                           p = −1              X (µr −µs)2 ≤0,
                                 6 r<s

so p = 0 exactly when the three eigenvalues are equal and the real symmetric matrix is
                                      qscalar. For p < 0, put y = r cos ϕ; the equation becomes cos 3ϕ = (3q/(2p))  −3/p, whose
right side lies in [−1, 1] because all roots are real. The three angles are ϕj = (θ −2πj)/3,
giving the stated roots.

Status: Proved. The formula writes the least eigenvalue of a 3 × 3 compression using
one arccos.

Theorem 3.8 (Exact Schur reduction, L3, F-i). Let m ≥2 and write

                                           ρ1  bT !
                M =                ,
                                             b  B

where B is (m−1)×(m−1) symmetric and b ∈Rm−1. If ρ1 < λmin(B), then λ2 = λmin(M)
is the unique solution in (−∞, λmin(B)) of

                       λ = ρ1 −bT(B −λIm−1)−1b,

and
                             ρ1 −λ2 ≤bT(B −ρ1Im−1)−1b.

Proof. For λ ≤ρ1 < λmin(B), the matrix B −λI is positive definite and invertible. An
eigenvector (x, y) for an eigenvalue λ < λmin(B) has x̸ = 0, and bx + (B −λI)y = 0 gives
y = −x(B −λI)−1b; substitution in the first block equation gives the scalar equation.
Since λ2 ≤ρ1 < λmin(B), λ2 solves it. The function ϕ(λ) = ρ1 −bT(B −λI)−1b has
derivative −∥(B −λI)−1b∥2 ≤0, so ϕ(λ) −λ is strictly decreasing and has at most one
zero. For the bound, λ2 ≤ρ1 implies B−λ2I ⪰B−ρ1I ≻0. Inversion reverses the order,
(B −λ2I)−1 ⪯(B −ρ1I)−1, and substituting in the scalar equation gives the result.

Status: Proved. For m = 2, B = ρ2, b = κ12, and the equation is λ = ρ1 −κ2/(ρ2 −λ),
identical with Theorem 3.2(i).  If the condition fails, the matrix block can be brought
below ρ1 by coupling, exactly as in the strict-descent family below.





                                      9

<!-- page 10 -->

4  Merge Ladders and Strict Descent

4.1  Orthogonal Three-Sector Merge Ladders

Translate boundary G-4 of Paper S into channel language. Suppose two nested merge
ladders meet at a common coarsening partition P, and the common coarse sector and
the two branch fibre sectors are pairwise orthogonal. Then H0 = H1 ⊕H2 ⊕H3; H1 is the
coarse macro channel and H2, H3 the two fibre channels at the merge point. If their sum
is not all of H0, the remaining directions must be absorbed into a larger compression. If
H2, H3 are not orthogonal, a non-identity Gram matrix appears, which is residual T-1.

Theorem 4.1 (3x3 orthogonal merge formula, L3, F-i). Let H0 = H1⊕H2⊕H3 be pairwise
orthogonal, let f be a unit slow eigenvector with three nonzero normalized components
e1, e2, e3, energy quotients ρi, and couplings κij. Put

                        ρ1   κ12  κ13 
                     M3 = κ12   ρ2   κ23                                  .
                                         κ13  κ23   ρ3

Then λ2 = λmin(M3) and M3c = λ2c with c = (∥P1f∥, ∥P2f∥, ∥P3f∥). If µ12, µ13, µ23 are
the least eigenvalues of the three 2 × 2 principal submatrices, then

                              λ2 ≤min{µ12, µ13, µ23}.

Proof. The first assertion is Theorem 3.1 with m = 3. For the second, each 2×2 principal
submatrix is the compression to the coordinate plane spanned by ei, ej; by the minimax
principle its least Rayleigh quotient µij is not less than the global minimum λ2.

Status: Proved. The merge value is not the smaller of the two branch readings or their
weighted mean, but the least eigenvalue of the full matrix. If one coupling vanishes, M3
splits into a 2 × 2 block and a scalar; if all couplings and all components are nonzero,
every pairwise reading strictly overestimates the global gap except in the zero-coordinate
case classified next.

4.2  An Explicit Strict-Descent Family for Every Channel Num-
     ber

Theorem 4.2 (Full-order explicit strict descent, L3, F-i). For every integer k ≥3 put

                                1    1      1
                              ak =      +             ,
                                2  k −1   k −2
and let Mk be the k × k matrix with all diagonal entries 1 and all off-diagonal entries
−ak. Then Mk has eigenvalue 1 −(k −1)ak < 0 of multiplicity one along the all-ones
vector, and eigenvalue 1 + ak > 0 of multiplicity k −1 on {x : Pi xi = 0}. Every proper
principal submatrix of order m ≤k −1 is of the same form and has least eigenvalue
1 −(m −1)ak > 0. Consequently

       λmin(Mk) = 1 −(k −1)ak < 0 < 1 −(k −2)ak =  min  λmin((Mk)I,I).
                                                   1≤m≤k−1

Proof. Since Mk = (1+ak)Ik−akJk, where Jk is the all-ones matrix, and Jk has eigenvalues
k and 0 of multiplicity k −1, the listed spectrum follows. The strict midpoint satisfies
1/(k −1) < ak < 1/(k −2); hence 1−(k −1)ak < 0 and 1−(m−1)ak ≥1−(k −2)ak > 0
for m ≤k −1.

                                      10

<!-- page 11 -->

Status: Proved. For k = 3, a3 = 3/4, the full spectrum is −1/2 and 7/4 (twice), while
every 2 × 2 principal block has eigenvalues 1/4 and 7/4; the strict gap is 3/4. In general
the strict gap equals 1/(2(k −2)) + 1/(2(k −1)) > 0.


         0.8         0.75




         0.6

           gap                   0.4166667
         0.4
                                     0.2916667                     strict
                                                     0.225
                                                            0.1833333
         0.2                                                             0.1547619




         0
               k = 3     k = 4     k = 5     k = 6     k = 7     k = 8


                         Explicit family Mk: full minimum versus every proper principal block

Figure 4.1: The strict descent gap 1/(2(k−2))+1/(2(k−1)) of the explicit family for k = 3, . . . , 8.


4.3  Pairwise Equality and Zero Coordinates

Theorem 4.3 (Pairwise projection criterion, L3, F-i). Let M be 3 × 3 real symmetric,
let µij be the least eigenvalue of the principal submatrix obtained by deleting coordinate l,
where {i, j, l} = {1, 2, 3}, and let λmin = λmin(M). Then µij ≥λmin for every pair, and
µij = λmin if and only if there exists an eigenvector v of M with vl = 0 and eigenvalue
λmin. Consequently the following are equivalent:

  (a) λmin < min{µ12, µ13, µ23};

  (b) every λmin-eigenvector of M has all three coordinates nonzero.

Proof. The submatrix is the compression to {v  : vl = 0}; minimax gives µij ≥λmin.
If µij = λmin, extend a unit eigenvector of the submatrix by a zero l-th coordinate; it
attains the global minimum and is therefore a global least eigenvector. The converse is
immediate. The equivalence of (a) and (b) is the negation of the existence statement for
some pair and coordinate.

Status:  Proved.  The criterion  is about the whole least eigenspace, not about one
numerically returned eigenvector.  If there is any zero-coordinate least eigenvector, at
least one pair reading equals λmin; if every least eigenvector has all coordinates nonzero,
all three pair readings are strictly larger and the full 3 × 3 compression is necessary.
   For non-orthogonal sectors, let e1, e2, e3 be sector bases and G = (⟨ei, ej⟩) the Gram
matrix, generally not the identity. Then one must solve the generalized eigenvalue prob-
lem Hx = λGx, with H = (⟨ei, Lej⟩), after quotienting by the radical when G is singular.
This paper states only the framework and registers it as T-1; it does not claim that the
3×3 orthogonal theorem extends to it. Restart requires a generalized Schur complement
and a proof of monotonicity in the non-orthogonal branch.




                                      11

<!-- page 12 -->

5  Reconciliation with the Two-Channel Theory and
   Boundary Register

5.1  Term-by-Term Correspondence with Paper S
Putting k = 2 in the k-channel structure gives H0 = H1 ⊕H2, f = u1 + u2, ci = ∥ui∥,
ei = ui/ci. Theorem 3.1 becomes

                                             ρ1  κ !
                               λ2 = λmin                ,
                                   κ  ρ2

the 2 × 2 compression identity of Paper S. Theorem 3.2(i) gives the discriminant form.
If both channels are aligned, g = |a2 −a1|/2 and ℓ= √g2 + κ2 −g, the angle formula
of Paper S; without alignment, ρi = ai + δi and the two slack terms are precisely δ1, δ2.
For the quadratic bound, S = κ2, d = 2g, and Theorem 3.4 is ℓ< κ2/(2g), identical with
Paper S. Theorem 3.5 reproduces the ratio 2g/(√g2 + κ2 + g) and the non-improvability
of 1. Theorem 3.6 is the same trichotomy at k = 2.
   There are, however, three genuine differences. First, for general channels alignment
is not automatic and the slacks must be retained. Second, for k ≥3 the unordered sum
S replaces one coupling square, and a pairwise cancellation can make every two-channel
reading larger than the global minimum. Third, the merge graph changes from a chain
to a diamond, so prefix sums alone cannot encode cross-branch coupling. The k = 2 case
of every theorem lies in Paper S’s two-mode model; the results at k ≥3, Schur reduction,
and the strict-descent family are new.

5.2  Boundary Register and Restart Conditions

This paper closes the orthogonal-sector part of boundary G-4 of Paper S and supplies a
quantitative framework for any finite k. Four further items are not asserted.

  • T-1 (non-orthogonal merge). When the three sectors are not orthogonal, G̸ = I
     and one must solve Hx = λGx. Restart: give an exact generalized Schur reduction
     on the quotient by the radical and prove that the least eigenvalue is still computable
     from the three principal compressions.

  • T-2 (operator-norm quadratic bound). Replacing the unordered sum S by
    ∥K∥22 requires a universal ratio between the two; for general zero-diagonal symmet-
       ric matrices the two quantities can differ by a factor of order k−1. Restart: find the
     optimal ratio under fixed diagonal gap d, or construct a universal counterexample.

  • T-3 (pure weight-matrix zero-leakage criterion). Paper S’s boundary G-2
      asks for a criterion using only row sums and a rank condition instead of eigenspace
      intersection. Restart: state such a rank criterion and prove it equivalent to Theo-
    rem 3.6.

  • T-4 (non-reversible chains). Only real symmetric L is treated here; for non-
      reversible chains left and right spectra differ. Restart: replace the second eigenvalue
     by an effective spectral radius and prove a compression identity and a quadratic
     bound of the same form.

These items are not unfinished proofs but propositions this paper does not claim. Every
statement that “G-4 is closed” is limited to the orthogonal three-sector model.

                                      12

<!-- page 13 -->

5.3  Interfaces to Papers U–X

As the first of Papers T–X, this paper leaves four explicit interfaces. Paper U can extend
T-1 to Gram matrices, generalized Schur complements, and quotient spaces. Paper V
can address T-3, converting eigenspace intersection into row-sum and rank conditions.
Paper W can address T-4 by a biorthogonal two-sided compression. Paper X can address
T-2 and higher-order merge graphs. No unproved target of Papers U–X is asserted here.


6  Machine Checks, Readings, and Recalculation

6.1  Four Paths Sharing No Critical Code

Machine checking supplies independent recomputation of finite quantities, not proof by
enumeration. Path A uses SymPy over the rationals with exact root isolation. Path B uses
mpmath at 70-digit precision for eigenvalues, norms, Schur complements, and Cardano
roots. Path C uses symbolic simplification for discriminant identities, Schur determinants,
Cardano depression, and the witness spectrum.  Path D uses 80-digit arithmetic and
random orthogonal conjugation to test the sharpness sequence, strict descent, and block-
diagonal cases. The four paths do not share critical solver code; all readings are locked
in t_readings.json, and the total number of failures is zero.

                  Table 6.1: Machine-check paths, coverage, and results


 Path    Method                   Object covered                                Size                   Failures
        SymPy exact rational                                               637 matrices, 592
 A                                  Quadratic bound, upper bound, principal                        0
            root isolation                                                                blocks, 6 witnesses
                                             interlacing, witness family
                                                                             600 matrices, 150
         mpmath 70-digit
 B                                  Weyl, quadratic bound, Cardano, Schur,     Cardano, 287        0
            arithmetic
                                           pairs                                     Schur
        SymPy symbolic
 C                                     Discriminant, Schur determinant,           13 identities         0
             simplification
                                    Cardano, sharpness ratio
                                                                             20 points, 120
         mpmath 80-digit and
 D                                  Sharpness sequence, strict descent, block      matrices, 80 pure     0
           orthogonal simulation
                                       diagonal                                     blocks


   Path A checks 637 matrices: 637 quadratic bounds, 637 Weyl bounds, 592 interlacing
checks, and 6 witness-family sizes k = 3, . . . , 8, with zero violations.  Path B checks
600 matrices for k = 2, . . . , 6: 600 Weyl and 595 quadratic bounds (the other five have
S = 0), 150 Cardano cases, 287 Schur cases, and 150 pairwise checks. The largest Cardano
absolute error is 5.4334074 × 10−70, the largest Schur residual 1.8835812 × 10−69, and the
least positive quadratic margin 1.23183201417 × 10−5. Path C passes all 13 symbolic
identities. Path D verifies 20 sharpness points with ratio strictly increasing to 1, 120
random orthogonal conjugates of the strict-descent family, and 80 block-diagonal pure-
channel cases. Total locked failures: failure_total = 0.





                                      13

<!-- page 14 -->

                             Table 6.2: Key locked readings


  Quantity                                          Value                              Source
 Path A exact matrices                             637                             Path A
 Path A principal-block checks                      592                             Path A
 Path A witness-family sizes                        6                               Path A
 Path B random matrices                           600                             Path B
 Path B quadratic checks                           595                             Path B
 Path B Schur checks                              287                             Path B
 Maximum Cardano error                            5.4334074 × 10−70                 Path B
 Maximum Schur residual                            1.8835812 × 10−69                 Path B
 Minimum quadratic margin                         1.23183201417 × 10−5              Path B
 Path C symbolic identities                         13                              Path C
 Path D sharpness points                           20                              Path D
 Path D strict-descent matrices                      120                             Path D
 Path D pure-block cases                           80                              Path D
  Total failures                                     0                                      All paths



       Orthogonal channels with pairwise leakage couplings

             κ12                  κ23                 κ34




    Channel 1        Channel 2        Channel 3        Channel 4





                                     κ2                        S = P                                                     ij                                    i<j


Figure 6.1:  Colored channel-coupling ledger:  four orthogonal channels and the unordered
coupling-square sum S.



7  Conclusion and Residual Boundaries

7.1  Conclusion

This paper advances the two-channel spectral-leakage algebra of Paper S to any finite
number of channels and gives an exact merge formula for the orthogonal case of G-4. The
conclusions have four layers. First, the compression identity says that the global second
eigenvalue of any finite k-channel slow mode equals the least eigenvalue of an m × m
component matrix, and the component-length vector satisfies Mc = λ2c.  Second, the
quantitative bounds comprise the Weyl sandwich, the strict inequality ℓ< S/(ρ(2) −ρ(1)),
and sharpness of the constant 1; the slack δi = ρi −ai is indispensable for k > 2. Third,
zero leakage occurs exactly when the second eigenspace meets some channel; for k ≥3
the right condition is “at least two active channels”, not “all channels”.  Fourth, on a
three-sector orthogonal merge ladder, the merge value is the least eigenvalue of a 3 × 3
matrix; pair readings are bounded above by it, equality for a pair is characterized by
zero-coordinate least eigenvectors, and the explicit family Mk has strict descent of every
proper principal block for every k ≥3. This is a complete and falsifiable answer to the

                                      14

<!-- page 15 -->

orthogonal part of G-4.
   Of the eleven numbered theorems, 3.1 and 3.4 are the two L4 structural results and
the others are L3 or L2; the two lemmas establish channel gaps, the component Rayleigh
representation, and pure-channel vectors. Every theorem is proved in the text and marked
F-i. Machine checks only recompute finite instances and symbolic identities; the four
paths have total failures zero, with file hashes and tables recorded in the appendices.

7.2  Residual Boundaries and Subsequent Questions

Four residuals remain open with explicit restart conditions. T-1 is the non-orthogonal
generalized eigenvalue problem. T-2 is the operator-norm version of the quadratic bound.
T-3 is the pure weight-matrix zero-leakage criterion.  T-4 is the non-reversible-chain
extension. They are separated strictly from proved assertions: “closed” refers only to the
orthogonal sector of G-4 and the algebraic theorems 3.1–4.3. As the first of Papers T–X,
this paper does not anticipate the conclusions of U, V, W, or X.


Ledger and Consistency Check

The ledger lists the thirteen numbered statements of the main text and appendices. A
tag is one of Proved, Measured, or Programme.

                                    Table 1. Ledger


 No.          Statement                    Tag         Section            Scope note
               For every channel i, λ2 ≤ai;                                              Two basic
 Lemma 2.1   equality iff a pure-channel slow   Proved                         Existence under stated hypotheses;
                                                   lemmas
                vector exists.                                              no constructivity or uniqueness
                                                                                     implied.
               Rayleigh representation of the             Two basic
 Lemma 2.2                                 Proved                        Holds under Definition 2.2; not
             component matrix.                       lemmas
                                                                                   unconditional.
 Theorem     k-channel compression identity              Compression
                                            Proved                         Conditional on orthogonal channel
  3.1         and Mc = λ2c.                                  identity
                                                                             decomposition and active-set
                                                                                    reduction.
 Theorem                                              Compression
              Four degenerations.             Proved                    The two-channel formula requires
  3.2                                                              identity
                                                                      an active two-dimensional matrix
                                                                                          only.
 Theorem                                              Compression
             Weyl sandwich.                 Proved                          Valid even under diagonal
  3.3                                                              identity
                                                                                  degeneracy.
 Theorem
                 Strict quadratic bound.          Proved     Quadratic bound    Requires ρ(1) < ρ(2) and K̸ = 0.  3.4
 Theorem
               Sharpness of constant 1.         Proved     Quadratic bound   Sharp on the aligned two-channel
  3.5
                                                                                         family.
 Theorem
               k-channel trichotomy.           Proved     Trichotomy       About eigenspace intersection, not
  3.6
                                                                                  coordinates of one numeric vector.
 Theorem     Three-channel Cardano
                                            Proved     Closed form        Applies to m = 3; multi-root case
  3.7           formula.
                                                                                     included.
 Theorem
              Exact Schur reduction.          Proved     Schur reduction     Requires ρ1 < λmin(B).
  3.8
 Theorem     3 × 3 orthogonal merge
                                            Proved     Merge ladders      Orthogonal sectors only.
  4.1           formula.
 Theorem
                Explicit strict-descent family.     Proved     Merge ladders     Gap is specific to the rank-one
  4.2
                                                                                  witness family.
 Theorem
               Pairwise projection criterion.     Proved     Merge ladders       Quantifies over the whole least
  4.3
                                                                                    eigenspace.



                                      15

<!-- page 16 -->

                              Table 2. Consistency check


 Item              Method                      Pass criterion                                      Result
                          Full-text search of proper
  Terminology                                   Each proper name is defined at first use or in       Pass
                    names
                                               Appendix G.
                       Extract terminal tag of each
  Labels                                        Each has exactly one tag.                         Pass
                    numbered statement
                   Compare statement and
 Scope lines                                    Each statement has its preserved meaning and      Pass
                         following scope note
                                                         caution.
  Ledger coverage      Compare counts              Equal to Table 1.                                 Pass
                       Extract references to
  Reachability                                     Every reference resolves.                          Pass
                    numbered items
                       Search theorem-like
  Forbidden phrasing                                 Zero hits.                                        Pass
                       statements without tags



                            Table 3. Recomputable materials


  File                            Content                                   First twelve digits of SHA-256
  recheck-QSU.py                   Recalculation script of this paper       b16b50da2de5
  readings-QSU.csv               Readings ledger of this paper           4a642e483c84


   Table 1 has 13 rows: 13 proved, 0 measured, 0 programme. The six consistency checks
were run on the final file; the result column records only pass or fail. The two files in
Table 3 use only the standard library and print ALL PASS on the final line.


Falsification and Correction Record

Each line records one original idea, the mode of refutation, and the asset destination.
Only ideas actually overturned or narrowed are registered.
   None.


Remark. The translation of this article was done by Deepseek, and the mathematical
modeling and the literature review of this article were assisted by Deepseek. Please visit
https://github.com/cangzeng/agent-math-ledger,
https://github.com/cangzeng/agent-physics-ledger,
https://github.com/cangzeng/falsification-ledger,
https://github.com/cangzeng/judgment-factory to find more open questions.
Comments and discussion are welcome!


References

 [1] F. R. K. Chung. Spectral Graph Theory. CBMS Regional Conference Series in
    Mathematics 92, American Mathematical Society, 1997.

 [2] R. Bhatia. Matrix Analysis. Graduate Texts in Mathematics 169, Springer, New
    York, 1997.

 [3] R. A. Horn and C. R. Johnson. Matrix Analysis, 2nd ed. Cambridge University
     Press, 2013.


                                      16

<!-- page 17 -->

 [4] R. A. Horn and C. R. Johnson. Topics in Matrix Analysis. Cambridge University
     Press, 1991.

 [5] B. N. Parlett. The Symmetric Eigenvalue Problem. SIAM Classics in Applied
    Mathematics 20, 1998.

 [6] J. H. Wilkinson. The Algebraic Eigenvalue Problem. Oxford University Press, 1965.

 [7] G. W. Stewart and J.-G. Sun. Matrix Perturbation Theory. Academic Press,
    Boston, 1990.

 [8] G. H. Golub and C. F. Van Loan. Matrix Computations, 4th ed. Johns Hopkins
     University Press, 2013.

 [9] Y. Saad. Numerical Methods for Large Eigenvalue Problems, revised ed. SIAM,
     2011.

[10] H. Weyl. Das asymptotische Verteilungsgesetz der Eigenwerte linearer partieller
     Differentialgleichungen. Mathematische Annalen, 71:441–479, 1912.

[11] G. Cardano. Ars Magna. Nuremberg, 1545; English translation by T. R. Witmer,
    The Great Art or the Rules of Algebra, MIT Press, 1968.

[12] The Ladder of Truncation S. The Interference Form of the Coarse-Graining Ledger,
    the Sharp Constant, and the Minimal-Plus Law of the Ladder. Series manuscript,
     2026.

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




                                      17

<!-- page 18 -->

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

                                      18

<!-- page 19 -->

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





                                      19

<!-- page 20 -->

Appendix A. Machine-Check Files and Hashes

This appendix records SHA-256 hashes of the check scripts, output JSON  files, and
locked readings. All hashes were written by lock_readings.py after the four paths ran;
the numbers in Chapter 6 come from the same locked content of t_readings.json,
with no manual change at typesetting.  The recomputation order  is t_check_a.py,
t_check_b.py, t_check_c.py, t_check_d.py, then lock_readings.py, and finally com-
parison with the hashes below.

                    Table A.1. SHA-256 hashes of machine-check files


  File                  SHA-256
  t_check_a.py           f5064782120259bb443d131b86667f603384232fd6911450c60b8c8127747be8
  t_check_b.py           fca4131ced4e22f28a6e8d2912610183e178f8c6b7e1fb50f0fbcca74e2a8611
  t_check_c.py           7a82071ed0c6a85ae9531580a32734db0f9b262095b03cd3f1eda6c3b18b61c7
  t_check_d.py           bbdd5f728c9aa73f8242ee40f52a10f3f71f91998ac818599d4e85f15b083d64
  t_check_a.json         c062258282e5c6af718e820447d5a18e03736327f53be950e23cc1d1c6c65580
  t_check_b.json         4d732ebb7714f9d0861ec264de2ea35dc35ccb131771dfeebce3b2f699ca298c
  t_check_c.json         c5e4046ba14714d31f0a171b98d046d088cd6a6f4f96478690b3097bdb92b9f5
  t_check_d.json         cce19d0323450b98c98cbb5911d624241002b8de7c44238466b42abf8ff86071


Appendix B. Detailed Locked Readings

All values in the following tables come from t_readings.json. The total failure count
is the sum of the four path counts, not a single summary number. Among the 637
exact matrices of Path A, 45 are two-channel enumerations and 592 are three-channel
equivalence classes; among the 600 random matrices of Path B, five have zero off-diagonal
part, so only 595 enter the quadratic bound, and 287 satisfy the Schur condition ρ1 <
λmin(B).

                         Table B.1. Readings of Paths A and B


 Item                                          Value                          Note
 Path A total matrices                          637                            Exact rational, two- and
                                                                                       three-channel
 Path A quadratic checks                        637                                 All strict, failures 0
 Path A Weyl checks                            637                                  Failures 0
 Path A principal-block checks                   592                                  Failures 0
 Path A witness sizes k = 3, . . . , 8                6                                    Failures 0
 Path B matrices                               600                            k = 2, . . . , 6, 70-digit precision
 Path B Weyl checks                            600                                  Failures 0
 Path B quadratic checks                        595                                  Failures 0
 Path B Cardano checks                         150                       Maximum error
                                                                                  5.4334074 × 10−70
 Path B Schur checks                           287                       Maximum residual
                                                                                  1.8835812 × 10−69
 Path B pairwise checks                         150                                  Failures 0
 Minimum quadratic margin                      1.23183201417 × 10−5               Positive
 Path C symbolic identities                      13                                  All passed
 Path D sharpness points                        20                               Ratio strictly increasing
 Path D strict-descent matrices                  120                                 All strictly descend
 Path D block-diagonal pure channels             80                                   Failures 0



                 Table B.2. Endpoints of the Path D sharpness sequence

 Endpoint      κ                   Ratio R = ℓ/(κ2/d)
  Point 1        10−1               0.9901951359278483002822410902278198956377094609959640758
  Point 20       10−20              0.9999999999999999999999999999999999999999075297633794364


                                      20

<!-- page 21 -->

   Both endpoint ratios are strictly less than 1, and the twentieth still displays below
1 at 55 significant digits, consistent with the exact limit 1 and strict monotonicity of
Theorem 3.5. The endpoint is not the limit; the limit is supplied by the algebraic formula.
Path D also verifies strict pairwise descent on 120 randomly orthogonally constructed 3×3
matrices, whose least eigenvectors have three nonzero components, in agreement with the
strict branch of Theorem 4.3.


Appendix C. Theorem Coverage

This appendix separates proof support from machine-check support. Theorem 3.1 is an
algebraic identity on which all eigenvalue comparisons of Path A and all Schur residuals
of Path B rest. Theorem 3.2 is recomputed by the two-channel enumerations of Path
A and the block-diagonal cases of Path D; Theorem 3.3 by the Weyl checks of Path B;
Theorem 3.4 by exact inequalities of Path A and 595 high-precision cases of Path B;
Theorem 3.5 by 20 sharpness points of Path D and the rational identity of Path C. The
pure-channel direction of Theorem 3.6 is supported by 80 block-diagonal cases; the general
intersection criterion is proof-based.  Theorem 3.7 is checked on 150 Cardano cases;
Theorem 3.8 on 287 Schur cases and symbolic determinant factorization. Theorem 4.1
rests on Theorem 3.1 and pairwise comparisons of Path B; Theorem 4.2 on the witness
spectrum of Path C and strict-descent cases of Path D; Theorem 4.3 on 150 pairwise
checks and 120 strict-descent matrices.

                  Table C.1. Theorems, proof core, and machine coverage


 Theorem    Proof core                                 Machine coverage
              Rayleigh identity and minimality of the
  3.1                                                            All A/B matrix checks presuppose it
            component matrix
             2 × 2 eigenvalue formula and active-set
  3.2                                   A two-channel, D diagonal
               deletion
  3.3        Weyl monotonicity                   B 600 matrices
  3.4           Positive-definite quadratic discriminant      A 637, B 595
  3.5          Discriminant and rationalization          C identities, D 20 points
          Lemma 2.1 and second-eigenspace
  3.6                                  D 80 pure blocks
                intersection
             Cubic characteristic polynomial and triple
  3.7                                     B 150 cases
              angle
  3.8         Schur determinant and inverse order reversal   B 287, C symbolic
  4.1        Theorem 3.1 and Cauchy interlacing        B 150 pairwise
  4.2         Spectrum of Jk and strict midpoint        C 6 witnesses, D 120
              Coordinate-plane compression and
  4.3                                     B 150, D 120
               zero-coordinate eigenvectors


Appendix D. Key Algebraic Derivations

D.1 Positive-definite discriminant of Theorem 3.4. With u = ∥b∥2, F = ∥Krest∥F,
F 2 = 2Srest, s = u2 + F 2/2 = S and t = s/d, positivity of Q reduces to d + t −F > 0
and u2 < t(d + t −F). The first is

                            d2 + s −dF    (d −F/2)2 + u2 + F 2/4
             d + t −F =        =              > 0.
                            d                 d





                                      21

<!-- page 22 -->

The second is equivalent to s(d2 + s −dF) −u2d2 > 0. Since u2 = s −F 2/2, the left side
equals s2 −sdF + d2F 2/2, and

                             d2F 2 !                         2                  4  s2 −sdF +     = (2s −dF)2 + d2F > 0.
                                2

Thus Q(x, w) = tx2 + 2xbTw + wT(A −ρ1I + tI)w > 0 for every nonzero (x, w), M −
(ρ1 −S/d)I is positive definite, and the strict inequality follows. This matches the Path
C identity quadratic_discriminant_sum_of_squares term by term.
   D.2 Schur determinant identity of Theorem 3.8. Consider the block matrix

                                           ρ1 −λ     bT  !
             M −λIm =                               .
                                               b   B −λI

When B −λI is invertible,

             det(M −λI) = det(B −λI)  ρ1 −λ −bT(B −λI)−1b  .

Both sides are equal as polynomials in λ; Path C verifies their difference is zero for
symbolic 3×3 matrices. Setting the determinant to zero while B −λI is positive definite
gives the scalar equation; inversion reverses the order and gives the upper bound.
   D.3 Cardano reduction of Theorem 3.7. Substituting λ = y + s1/3 into λ3 −
s1λ2 + s2λ −s3 gives

                       !
                                         1                                                         1   s1s2   !                     y3 +  s2 −s2  y +  −2s3 +    −s3 = 0.
                             3         27    3

This produces p = s2−s21/3 and q = −2s31/27+s1s2/3−s3. For three real roots write y =
       q                                  qr cos ϕ, r = 2  −p/3; the equation becomes 4 cos3 ϕ−3 cos ϕ = cos 3ϕ = (3q/(2p))  −3/p,
so ϕ = (θ −2πj)/3 with θ the arccosine of that quantity.                             √
   D.4 Rationalization of Theorem 3.5. From ℓ= (  d2 + 4κ2 −d)/2, rationalizing        √                    √
gives ℓ= 2κ2/(  d2 + 4κ2 + d), and R = ℓ/(κ2/d) = 2d/(  d2 + 4κ2 + d). Path C verifies
the identity and Path D the monotone convergence to 1.
   D.5 Witness family of Theorem 4.2. For Mk = (1 + ak)Ik −akJk, Jk has eigen-
values k and 0 of multiplicity k −1; hence Mk has eigenvalues 1 + ak with multiplicity
k −1 and 1 −(k −1)ak of multiplicity one.  Choosing ak as the strict midpoint of
1/(k−1) and 1/(k−2) yields full minimum −1/(2(k−2)) < 0 and proper-block minimum
1/(2(k −1)) > 0. For k = 3, the values are −1/2 and 1/4, with gap 3/4.


Appendix E. Boundary Examples and Misuses

E.1 Zero coordinates make some pairwise readings equal. Let M = diag(1, 2, 3),
λmin = 1.  Deleting coordinate 1 leaves the block diag(2, 3) with minimum 2; deleting
coordinate 2 or 3 leaves a block containing the first coordinate and hence minimum 1.
The least eigenvector (1, 0, 0) has two zero coordinates. Some pairs equal λmin, another
pair is strictly larger. The criterion is pairwise: equality depends on whether the deleted
coordinate vanishes on the least eigenspace.
   E.2 Diagonal degeneracy defeats the quadratic denominator.  For M =
   1  1/2
              , ρ1 = ρ2 = 1 and ρ(2) −ρ(1) = 0, so S/d is undefined.  Theorem 3.3 still  1/2       1

                                      22

<!-- page 23 -->

gives 1/2 = 1 −∥K∥2 ≤λ2 ≤1, and in fact λ2 = 1/2.  This is a boundary outside
Theorem 3.4, not a counterexample.
   E.3 Trap of one numerical eigenvector.  For M =  diag(1, 1, 2), the least                                       √
eigenspace  is span{e1, e2}. A solver may return e1; returning (e1 + e2)/  2 gives a
different zero coordinate pattern, and a general linear combination may have all three
coordinates nonzero. The correct quantifier ranges over the whole eigenspace: a zero-
coordinate least eigenvector exists here, so strict descent fails for at least one pair, even
if one computed vector has all coordinates nonzero.
   E.4 Active-set deletion is necessary.  If a slow eigenvector is supported on one
channel, the active matrix is 1×1 and Theorem 3.2(iii) gives λ2 = ap = ρp, ℓ= 0. Padding
with a zero channel and taking zero coupling would create a spurious zero eigenvalue and
could incorrectly lower the computed second eigenvalue. This is why zero components
are deleted before forming M.


Appendix F. Explicit Matrix Calculations

F.1 Sharpness ratio.  Let d = 1, ρ1 = 0, ρ2 = 1, κ = 1/2. Then M =   1/20  1/21    ,              √
λ2 −λ−1/4 = 0, λ2 = (1−  2)/2 ≈−0.20710678. With aligned channels a1 = 0, a2 = 1,   √
ℓ= (  2 −1)/2 ≈0.20710678, the bound is S/d = 1/4, and the margin is 0.04289322.          √              √
The ratio is R = 2(  2 −1) ≈0.82842712 = 2/(  2 + 1).
   F.2 Full spectrum of the three-channel witness. For k = 3, a3 = 3/4,

                   1   −3/4 −3/4
                                                7               M3 = −3/4   1   −3/4    −3                           = 4I3   4J3.
                       −3/4 −3/4   1

Its eigenvalues are −1/2 and 7/4 (twice); every 2 × 2 principal block has eigenvalues 1/4
and 7/4. Every pairwise projection reads 1/4, strictly above the global minimum −1/2,
with gap 3/4.
   F.3 Diagonal degeneracy. For M =   1/21  1/21    , the eigenvalues are 1 ± 1/2, namely
1/2 and 3/2. The Weyl lower bound 1 −∥K∥2 = 1/2 is attained, and the two-channel
formula still gives 1 −1/2 = 1/2.
   F.4 Pairwise readings with zero coordinates. For M = diag(1, 2, 3), the three
2 × 2 principal blocks are diag(2, 3), diag(1, 3), diag(1, 2), with minima 2, 1, 1.  This
realizes the pairwise rule exactly.
   F.5 Exact Schur example. Let

             2  1  0
        M = 1  3  0    ρ1 = 2, b = (1, 0), B = diag(3, 4).                  ,
                     0  0  4

Since λmin(B) = 3 > 2, the equation is λ = 2 −1/(3 −λ), i.e.  λ2 −5λ + 5 = 0, so     √
λ2 = (5 −  5)/2 ≈1.381966. The upper bound is bT(B −2I)−1b = 1, while ρ1 −λ2 =√
(  5 −1)/2 ≈0.618034 < 1.
   F.6 Pure-channel zero leakage. For M = diag   10 03  ,  21 14   with first channel
one-dimensional and the second two-dimensional, λmin(M) = 1 is attained on the first
channel, so Theorem 3.6(b) holds and ℓ= 0. Zero coordinates alone do not mean zero
leakage; the least eigenspace must meet a channel of the chosen decomposition.


                                      23

<!-- page 24 -->

                                                                             1  1/2 0
   F.7 Three levels of pairwise readings.  For M =   1/2  1  0   the eigenvalues
                                                                             0   0  3
are 0.5, 1.5, 3.  The three 2 × 2 principal minima are 0.5, 1, 1.  The least eigenvector     √
(1, −1, 0)/  2 has zero third coordinate, so one pair attains the global minimum, as
Theorem 4.3 predicts.
   F.8 Error scale.  Path B’s maximum Cardano error  is 5.4334074 × 10−70 and
maximum Schur residual 1.8835812 × 10−69, far below double-precision machine epsilon
2.2×10−16, because the working precision is 70 digits. These are finite checks, not proofs.


Appendix G. Symbols and Terminology


                      Table G.1. Main notation and first occurrence


 Symbol          Meaning                                                                          First occurrence
 H                   finite-dimensional Euclidean space                                               1.4
  e0                  unit null vector, basis of ker L                                                   1.4
 L                    real symmetric positive semidefinite operator                                    1.4
 H0                orthogonal complement of e0                                                    1.4
 λ2                   least eigenvalue of L on H0                                                      1.4
 k               number of channels                                                              1.4
 Hi                 the i-th channel subspace                                                        1.4
  ai             minimum energy quotient of channel i                                           1.4
  a(1)              mini ai                                                                           1.4
  ℓ                  leakage a(1) −λ2                                                                 1.4
  f                   unit slow eigenvector Lf = λ2f                                                  2.1
  ui                 orthogonal projection of f on Hi                                                2.1
  ci                 ∥ui∥                                                                             2.1
  I                    active index set {i : ci > 0}                                                      2.1
 m              number of active channels                                                       2.1
  ei                 normalized component ui/ci                                                     2.1
  ρi                 energy quotient ⟨ei, Lei⟩                                                         2.1
  δi                   slack ρi −ai                                                                     2.1
 M               component matrix (⟨ei, Lej⟩)                                                    2.1
 K                   off-diagonal part of M                                                           3.3
  κij                  off-diagonal coupling ⟨ei, Lej⟩                                                   2.1
 S                 unordered coupling-square sum Pi<j κ2ij                                        1.4
 d                  diagonal gap ρ(2) −ρ(1)                                                          3.4
 RL(x)             Rayleigh quotient ⟨x, Lx⟩/⟨x, x⟩                                                 1.4
 Eλ(L)             eigenspace at eigenvalue λ                                                       3.6
  µij             minimum of the 2 × 2 block deleting coordinate l                                4.3
 T-1–T-4            four residual boundaries of this paper                                           7.2

Appendix H. Ten Referee Questions

H.1 Is M a compression to the channels? No. Its basis consists of the normalized
slow-vector components ei, not channel bases; it is the compression to span{e1, . . . , em}.
The diagonal ρi need not equal ai.
   H.2 Does the slack δi ≥0 hurt the bound? No. ℓ≤ρ(1) −λ2 < S/d; replacing
the left endpoint by a smaller quantity preserves the strict inequality. Replacing ρi by ai
on the right can destroy the denominator and is not allowed.
   H.3 Why is S an unordered sum? For a real symmetric zero-diagonal K, ∥K∥2F =
2S. Thus the bound also reads ℓ< ∥K∥2F/(2d); the factor 1/2 is double counting, not a
loss in the proof. At k = 2, S = κ2 and d = 2g.
   H.4 What if the diagonal is degenerate? Then d = 0 and Theorem 3.4 does not
apply. Theorem 3.3 remains valid, and at k = 2 the two-channel closed form remains
valid.


                                      24

<!-- page 25 -->

   H.5 Can an arbitrarily small nonzero coupling break strictness? No. The
discriminant positivity  is a sum of two squares not vanishing when K̸ =  0, so the
inequality is strict for every nonzero coupling. The finite minimum margin is sample
data, not a uniform theoretical constant.
   H.6 Is simplicity of λ2 needed for the trichotomy? No. The statement con-
cerns intersection of the whole second eigenspace with a channel, not coordinates of one
numerical vector.
   H.7 Does p = 0 omit non-diagonal matrices?  No.  p = −1                                   Pr<s(µr −µs)2,                                                                                     6
so p = 0 forces three equal real eigenvalues; a real symmetric matrix with three equal
eigenvalues is scalar.
   H.8 When can Schur reduction fail? When ρ1 ≥λmin(B), B −λI need not
be positive definite on the relevant interval. For the witness M3, every coordinate gives
ρ1 = 1 and λmin(B) = 1/4 < 1, so the condition fails; this is exactly the regime of
multichannel cancellation.
   H.9 Does this close all of G-4?  No.  Only the orthogonal three-sector part.
Non-orthogonal merges require generalized eigenvalues and remain residual T-1.
   H.10 Why does the uniform witness descend strictly? Mk = (1+ak)I−akJ has
a rank-one negative direction along the all-ones vector. Any coordinate principal block
truncates this direction and lifts its Rayleigh quotient.  Choosing the strict midpoint
keeps the full minimum negative and every proper block minimum positive; the gap is
1/(2(k −2)) + 1/(2(k −1)).


Appendix I. Verification Checklist and Version Infor-
mation

The checklist runs output first and manuscript second: (1) run the four check scripts;
(2) run lock_readings.py to generate t_readings.json and copy standard output
to lock_readings.stdout.txt; (3) compare violation fields with failure_total; (4)
compare the eight hashes of Appendix A with current files; (5) check table of contents,
footers, and total page count; (6) scan for forbidden words, stray LaTeX backslashes,
dollar signs, and unresolved markers. Any failure returns to the corresponding script or
text step; numbers are never edited by hand in the manuscript.
   The six completion criteria are: every numerical reading traces to t_check*.json
or t_readings.json; every theorem has a complete proof and a status mark; all four
paths have zero violations and total failure zero; the theorems cover all k, degenerations,
quadratic bound, sharpness, trichotomy, Cardano, Schur, orthogonal merge, and pairwise
criterion, with four residuals having restart conditions; the Word style uses bold sans-serif
headings, body Song/Times, centered equations, ruled tables, and footer page numbers;
the delivered files are in the series root under the T naming and the appendix hashes fix
the version.





                                      25

<!-- page 26 -->

                  Table I.1. Objects checked, status, and back-reference


  Object                                      Status                      Back-reference
  Violations of four scripts                            all 0                       Table 6.1, Appendix B
  Total failure count                         0                        Chapter 6, t_readings.json
  Eight file hashes                                  verified                  Appendix A, Table A.1
 Locked readings                              locked                   Appendix B, Tables B.1/B.2
  Eleven theorem statuses                            all Proved (F-i)            Table 1.1, Appendix C
 Four residual boundaries                       registered                   Sections 5.2, 7.2
 Word page count and style                  checked                   Chapter 6 and footer


Appendix J. Alternative Proofs and Derivation De-
tails

J.1 Weyl sandwich. With M = D + K, Weyl monotonicity gives λmin(M) ≥mini ρi −
∥K∥2; since ρi ≥ai, this implies the stated lower bound. The upper bound λ2 ≤mini ai
comes from testing each channel minimum on H0. One must not reverse the inequality
ρi ≥ai.
   J.2 Two-channel rationalization. For M =   ρ1κ ρ2κ   the roots are (ρ1 + ρ2)/2 ±
                                   √q  ((ρ2 −ρ1)/2)2 + κ2. At ρ1 = 0, ρ2 = d, κ > 0, the ratio is R = 2/(  1 + 4x2 + 1) with
x = κ/d > 0; its denominator exceeds 2 and its derivative is negative, giving 0 < R < 1
and monotone approach to 1 as κ →0.
   J.3 Full algebra for Theorem 3.4. With Q as in the main proof, wT(A −ρ1I +
tI)w ≥(d + t −F)∥w∥2 and |2xbTw| ≤2u|x|∥w∥. The two inequalities d + t −F > 0 and
t(d + t −F) −u2 > 0 follow from

          (d −F/2)2 + u2 + F 2/4                                                          2d+t−F =              > 0,  4 S2−SdF+d2F 2/2 = (2S−dF)2+d2F > 0.
                  d

Thus Q > 0 on nonzero pairs, without assuming simple eigenvalues or positivity of Krest.
   J.4 Uniqueness and monotonicity for Theorem 3.8. For λ < λmin(B), define
ϕ(λ) = ρ1 −bT(B −λI)−1b. Its derivative is −∥(B −λI)−1b∥2 ≤0, so λ −ϕ(λ) is strictly
increasing from −∞to at least λmin(B) −ρ1 > 0; hence there is a unique solution, and
the Schur determinant identity identifies it with λ2. Inversion reversal gives the upper
bound, generally strict.
   J.5 Spectrum of the witness. Mk = (1 + ak)Ik −akJk has eigenvalues 1 + ak
of multiplicity k −1 and 1 −(k −1)ak of multiplicity one. Substituting the midpoint
value gives −1/(2(k −2)) for the full minimum and 1/(2(k −1)) for every proper block
minimum; the gap is their difference.
   J.6 Trichotomy supplement. If Eλ2(L)∩Hi contains a nonzero x, then Lemma 2.1
gives ai = λ2 and hence ℓ= 0. Conversely ℓ= 0 yields some ai = λ2 and a pure-channel
eigenvector. If ℓ> 0, no slow eigenvector lies in a single channel. The argument does not
require simplicity.
   J.7 Recalculation  chain.  The  integers  of Table  6.1 and the  floating-point
readings of Appendix B are printed by t_check_a.py–t_check_d.py,  collected by
lock_readings.py into t_readings.json, and the eight hashes of Appendix A are
recorded at lock time. Any update to any script requires rerunning the entire chain and
updating Appendix A.




                                      26

<!-- page 27 -->

Appendix K. Proof Dependency Graph



                        Table K.1. Dependencies among theorems


 Theorem            Direct dependencies                              Back-reference section
                    Compression identity, Rayleigh variational
 Theorem 3.1                                                             2.1–2.3
                        principle
 Theorem 3.2        2 × 2 closed form and block-diagonal spectrum     2.4
 Theorem 3.3       Weyl inequality and diagonal of M                 3.1
 Theorem 3.4        Block positivity of Q and discriminant             3.2
 Theorem 3.5        Two-channel closed form and rationalization       3.3
 Theorem 3.6      Lemma 2.1 and intersection with Eλ2              3.4
 Theorem 3.7        Cubic polynomial and Cardano formula            3.5
 Theorem 3.8        Schur complement and inverse reversal             3.5
 Theorem 4.1      M3 compression and principal blocks               4.1
                    Rank-one spectrum of Jk and midpoint Theorem 4.2                                                              4.2
                     parameter
 Theorem 4.3         Eigenvector zero-coordinate criterion               4.3


K.1 Reading order. Chapter 1 states the problem and main results, Chapter 2 builds
the component-compression framework, Chapter 3 proves the one-to-many spectral con-
clusions, Chapter 4 treats orthogonal merge ladders, Chapter 5 registers boundaries and
interfaces, Chapter 6 reports machine readings, and Chapter 7 concludes. Appendices
A–C are hashes, locked readings, and item-by-item reconciliation; D–E are proof sup-
plements and counterexample boundaries; F–J are explicit calculations, notation, referee
questions, checklist, and alternative proofs; K is the dependency graph.
   K.2 Citation norm. All theorem, table, lemma, and appendix numbers are final.
Later papers should cite the numbered statements given here, not “some theorem of
the previous paper”.  Residuals T-1 to T-4 are not theorems. The orthogonal three-
sector theorems 4.1–4.3 must not be extended beyond the orthogonal model. Machine
numbers are locked in Appendix B and hashes in Appendix A; if versions change, update
Appendices A, B, K and this table together.
   K.3 Ten common misuses. (1) Identifying ρi with ai; only alignment gives equality.
(2) Writing the full Frobenius square ∥K∥2F instead of 2S; the equivalent bound has
constant 1/2. (3) Using S/d when ρ(1) = ρ(2); use the linear bound or the two-channel
formula. (4) Reading Theorem 3.6 as saying every slow vector has a zero coordinate; the
criterion concerns the whole eigenspace.  (5) Treating p = 0 as merely equal diagonal
entries; it makes M scalar. (6) Extrapolating the Schur equation when ρ1 ≥λmin(B). (7)
Applying the 3×3 orthogonal formula to non-orthogonal sectors; generalized eigenvalues
are needed. (8) Treating the gap of Theorem 4.2 as universal; it belongs to the witness
family. (9) Reading pairwise equality as all pairs equal; one zero-coordinate eigenvector
triggers one pair. (10) Citing T-1–T-4 as proved theorems.
   K.4 Boundary restatement. The core of the paper is: arbitrary finite k-channel
slow components compress to an m × m matrix M with λ2 = λmin(M); non-degenerate
diagonal gaps give a strict quadratic leakage bound with sharp constant 1; zero leakage is
equivalent to the second eigenspace meeting a channel; three-channel eigenvalues are given
by Cardano’s formula; single-coordinate Schur reduction is exact when ρ1 < λmin(B);
three orthogonal merge sectors give a 3 × 3 eigenvalue problem, with pairwise readings
equal or larger, and an explicit family has strict descent for every k ≥3. Non-orthogonal
merges, operator-norm constants, non-reversible chains, and pure weight-matrix criteria
are not covered.



                                      27

<!-- page 28 -->

Appendix L. Recomputable Materials, Readings and
Hashes

Three recomputable materials accompany the manuscript: the script recheck-QSU.py,
the ledger readings-QSU.csv, and the reading–theorem correspondence in Table L.1.
They use only the standard library; the last line prints ALL PASS when passed. Each
row of the readings ledger names its theorem number; readings without a theorem do not
enter.

                Table L.1. Correspondence between readings and theorems


 Reading             Value                           Theorem           Interpretation
                     200 random configurations; max
 Compression
                        deviation of λmin(M) and λ2 is      Theorem 3.1     Random symmetric positive definite
  identity
                        0.00e + 00; residual violations 0                  L with k = 2, . . . , 5, channel
                                                                           dimension 3, inter-channel coupling
                     240 random configurations;
 Weyl sandwich                                     Theorem 3.3      Check min ai −∥K∥2 ≤λ2 ≤min ai                         violations 0
                     300 random symmetric matrices;
  Strict quadratic
                          strict-inequality violations 0;        Theorem 3.4      Check
 bound
                  minimum bound-to-ℓratio 1.000                        0 < ℓ= ρ(1) −λ2 < S/(ρ(2) −ρ(1))
                     20 points κ = 10−1, . . . , 10−20;
  Sharpness of         monotonicity violations 0;                            √
                                                  Theorem 3.5      Compare R = 2d/(  d2 + 4κ2 + d)
  constant 1         minimum endpoint ratio
                                                                           with ℓ/(κ2/d)
                      1.000000000000
                     200 positive matrices; violations of
  Strict mixed         connected off-diagonal and
                                                  Theorem 3.6     Random strictly positive connected
  branch              λ2 < mini ρi zero; least eigenvector                                                                         symmetric matrices;
                      has no zero coordinate
                                                                            Perron–Frobenius applies



                      Table L.2. Hashes of recomputable materials


  File                             Content                                     First twelve digits of SHA-256
  recheck-QSU.py                    Recalculation script                    b16b50da2de5
  readings-QSU.csv                Reading ledger                         4a642e483c84


   Only the first twelve hash digits are shown; one changed character changes them, so
they identify the delivered version. Values in Table L.1 are printed by the scripts, not
hand-filled; assertions outside script coverage do not appear.


Appendix M. Line-by-Line Reproof and Correction
Record

This appendix rechecks the thirteen numbered proof blocks (Lemmas 2.1, 2.2 and The-
orems 3.1–3.8, 4.1–4.3) line by line. Three defects found in the source were corrected
before reproof: (i) Lemma 2.1 must choose a unit x ∈Hi attaining ai, since ai is defined
on the unit sphere; (ii) Theorem 3.2(iv) must distinguish an active set equal to exactly
{p, q} from an arbitrary 2 × 2 principal block of a larger active matrix, which by Cauchy
interlacing only gives an upper bound; (iii) in Theorem 3.7 the discriminant coefficient
is p = −1            6     Pr<s(µr −µs)2, not −12, and both the proof and Appendix H.7 have been
corrected.
   The thirteen reproof blocks are as follows. (1) Lemma 2.1: for unit x ∈Hi, λ2 ≤
⟨x, Lx⟩, hence λ2 ≤ai; if ai = λ2, a minimizer satisfies the Lagrange equation Lx = µx

                                      28

<!-- page 29 -->

with µ = ⟨x, Lx⟩= λ2; conversely a unit eigenvector in Hi yields ai = λ2, which forces
ℓ= 0. (2) Lemma 2.2: ei = ui/ci are orthonormal, f = P ciei gives ⟨f, Lf⟩= cTMc,
M is symmetric, and testing nonzero c gives λmin(M) ≥λ2; testing ei gives ρi ≥ai. (3)
Theorem 3.1: for all nonzero x, xTMx/∥x∥2 ≥λ2, while at x = c equality holds and
∥c∥= 1; hence λmin(M) = λ2 and symmetry puts c in the least eigenspace. (4) Theorem
3.2: the 2 × 2 discriminant yields (i); diagonal M gives (ii); an active singleton gives
(iii); deleting zero-projection coordinates gives (iv), while a principal block of a larger
active matrix is only an upper bound.  (5) Theorem 3.3: Weyl monotonicity gives
λmin(D + K) ≥mini ρi −∥K∥2 ≥mini ai −∥K∥2; the upper bound comes from channel
test vectors. (6) Theorem 3.4: after reordering, Q has quadratic form with positive
leading term t = S/d and positive discriminant condition u2 < t(d + t −F); the sum-of-
squares identity makes this strict for K̸ = 0. (7) Theorem 3.5: the two-channel root      √
gives ℓ= (  d2 + 4κ2 −d)/2; rationalization gives R < 1, and R(κ) →1 as κ →0+.
(8) Theorem 3.6: ℓ= 0 yields ai = λ2 and a pure-channel eigenvector; conversely
a pure-channel eigenvector yields ai = λ2; the mixed branch follows by contraposition.
(9) Theorem 3.7: expansion of det(λI −M) gives s1, s2, s3; depressing gives p, q; p =
−1  6 P(µr −µs)2 ≤0, and for p < 0 the three-angle formula gives all real roots. (10)
Theorem 3.8: block elimination yields the scalar equation; monotonicity of ϕ(λ) −λ
gives uniqueness; inverse-order reversal gives the upper bound.  (11) Theorem 4.1:
Theorem 3.1 with m = 3 gives the matrix formula; minimax on each coordinate plane
gives µij ≥λ2. (12) Theorem 4.2: Mk = (1+ak)Ik−akJk has spectrum 1−(k−1)ak once
and 1 + ak with multiplicity k −1; the strict midpoint makes the full minimum negative
and every proper-block minimum positive. (13) Theorem 4.3: a 2×2 principal block is
the compression to a coordinate plane; equality gives a zero-coordinate global eigenvector,
and conversely; negation for one pair is equivalent to failure of the all-coordinates-nonzero
property.
   Finite supporting checks. Running recheck-QSU.py in the T directory returns
exit code 0, prints two lines rows 5 and ALL PASS, with empty standard error; these
five finite readings match Chapter 6 and carry only Measured status. The dedicated
script verify_T_deep.py gives exact zero for (s2 −s21/3)+ 16 P(µr −µs)2; on 200 random
3 × 3 symmetric matrices the maximum Cardano absolute error is 1.136 × 10−7; on 300
random symmetric matrices the maximum normalized quadratic ratio is 0.999611 < 1;
for k = 3, . . . , 8 the strict gaps are 0.75, 0.4166667, 0.2916667, 0.225, 0.1833333, 0.1547619,
equal to 1/(2(k −1)) + 1/(2(k −2)). Apart from the three corrected defects, no algebraic
error or missing case affecting the theorems was found. Finite machine checks are not
extrapolated into general proofs.

End of article.





                                      29