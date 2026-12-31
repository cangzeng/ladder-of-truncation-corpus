

<!-- page 1 -->

The Ladder of Truncation X: Finite Criterion for G-9,
Dual Support Compression, Exact Values of Uniform
       Hypergraphs, and Linear Integer Gaps

                Zhou Changzheng, Zhou Ziqing
                  Email: ziqing-zhou@outlook.com

                      December 31, 2026



                                 Abstract

        This paper positions Paper X of the ladder of truncations as the finite-decision
     paper for G-9 and the exact-ceiling paper at general order. The fixed-order book-
     keeping linear program of Paper E has, under the matrix-representation hypothesis
    HE, been written over a finite matrix triple PE = (AE, bE, cE). Under HE, we
     prove that G-9 is equivalent to an explicit finite proposition involving at most
      r = rank(AE) dual variables: there exists a support set T with |T| ≤r such that the
     dual feasible solution restricted to T, namely yT , satisfies bT ·yT ≤3. Equivalently,
     G-9 holds if and only if at least one of the C(m, ≤r) linear inequality systems in
      r variables is feasible with objective at most 3. The decision is fully finite; under
      integer or rational data it can be executed by exact rational arithmetic, with explicit
     bounds on denominators and on the enumeration. We also give the sharpness of
      the support bound: there is an explicit rank-two linear program for which every
     primal optimal solution and every dual optimal solution has support exactly two,
      so support compression cannot lower the bound below the matrix rank.
       The general-order part proves three new exact conclusions.  First, for any r-
     uniform d-regular hypergraph with n vertices, the fractional covering value is n/r;
      non-regular r-uniform hypergraphs satisfy n/r ≤τ∗≤(davg/dmin)(n/r). Second,
      the order gap of the complete r-subset model  is exactly n/(r(r + 1)).  Third,
      the three-point weighted second-order model has the full-weight piecewise closed
     form max{a, b, c, (a + b + c)/2}, whose specializations give the weighted value 2
      for weights (2, 1, 1), the uniform value 3/2, and the third-order threshold 1. The
      integer projection yields an unbounded linear gap: the 0-1 optimum of the budget-
     one model is 1, the 0-1 optimum of the budget-(r−1) scaled model is r−1, and the
     gap (r −1)(n −r)/r grows linearly and unbounded with n. The interface chapter
      writes the second-order certified value 2 of Papers O and P as the finite bookkeeping
      values v(PO) = 2 and v(PP ) = 2, and reports the dual ratio of the O-paper constant
     window 16/(63π2)µ and 8π/9 as (7/2)π3/µ, a secondary constant-layer reading that
     does not enter the coefficient-free LP.
        Three new machine-check paths cover 705 instances in total, with zero failures.
      All main theorems are tagged Proved, machine-check readings are tagged Measured,
      external theorems of Papers O and P are tagged Imported, and the unclosed HE
     and the concrete certificate A5 are tagged Proposed. This paper does not claim
      to close G-9 unconditionally outside HE, and it does not identify the calibration


                                      1

<!-- page 2 -->

     model values with the genuine four-dimensional geometric exponents. The support-
      compression lemma, the strong-duality lemma, the complete r-subset corollary, and
      the Farkas proof in Appendix A are tools rather than main theorems. The thirteen
     main theorems each correspond to a new decision format, an exact value, a gap,
      or an interface.  Residual boundaries X-1 through X-7 are listed separately, and
      the unclosed matrix-representation step, the concrete certificate, and the general
      weighted hypergraph closed form are not mixed into the proved conclusions.

Keywords: G-9 finite criterion; dual support compression; regular uniform hypergraph;
integer gap; weighted three-point model; constant window; sharpness of dual certificate





1  Introduction

The registered question of G-9 is a finiteness question:  does the bookkeeping linear
program of Paper E admit a dual feasible certificate with value at most 3, or equivalently
an extremal feasible configuration whose total credit is compressed to order δ? Earlier
formulations stopped at the layer “there exists a certificate” and did not write out the
support size of the certificate, the number of variables, or the finite search bound. This
paper writes these three things as theorems. The core observation is that a dual optimum
can be compressed onto a support no larger than the matrix rank; hence G-9 is not an
infinite-dimensional or scale-dependent search, but a finite linear feasibility problem in
at most r variables.
   The algebraic tool behind this observation is the support-compression lemma. Given
a dual optimum y, if its support row vectors are linearly dependent, move y along the
homogeneous relation ATz = 0; the objective value stays unchanged until a positive
coordinate drops to zero. Repeating finitely often leaves the support row vectors linearly
independent, with support size at most rank(A). Applying this lemma to the matrix-
represented system PE of Paper E immediately gives the support-compressed form of
G-9:  if G-9 has any dual certificate, it has one with support at most r. Enumerating all
constraint subsets of size at most r, and writing the dual problem on each subset as an
explicit inequality system in r variables, yields the finite-decision theorem for G-9.
   The boundary of this paper on G-9 is kept strict. The matrix-representation hy-
pothesis HE requires the five constraint classes of Paper E, which vary with scale δ, to
be unfolded uniformly into a fixed finite matrix PE. This step has not been completed
in the present paper; accordingly, what is proved is the decision theorem “under HE,
G-9 holds if and only if the explicit finite proposition ΦE holds”, not an unconditional
closure of G-9. HE and the concrete certificate A5 remain Proposed. Compared with
the old formulation, this paper compresses the unknown part of G-9 into two checkable
tasks: proving HE, or directly writing a certificate with support at most r. The former
is a matrix-representation problem, the latter a finite search problem, and both have a
definite check format.
   The general-order part gives three new exact conclusions. The first is the regular
uniform hypergraph theorem:  the fractional matching relaxation of any r-uniform d-


                                      2

<!-- page 3 -->

regular hypergraph equals n/r, of which the complete r-subset model is the special case
with d = C(n −1, r −1). The second is the integer-gap theorem: under budget one
the 0-1 optimum of the complete r-subset model is 1, while under the budget-(r −1)
scaled model the 0-1 optimum is r −1; the fractional values are n/r and n(r −1)/r
respectively, and the gaps grow linearly and unbounded with n. The third is the full-
weight closed form max{a, b, c, (a + b + c)/2} of the three-point weighted second-order
model, which simultaneously gives the (2, 1, 1) weighted value 2, the uniform value 3/2,
and the third-order threshold value 1.
   The interface chapter puts the second-order certified value 2 of Papers O and P into
the finite bookkeeping language. Paper O proves that the Cauchy–Schwarz bookkeeping
certification value of the four-dimensional Kakeya problem is exactly 2, with constant
windows 16/(63π2)µ and 8π/9; Paper P proves that grouped weighted organizations can
still certify only 2. This paper writes the two conclusions as the finite bookkeeping values
v(PO) = 2 and v(PP) = 2, and explains that the constant-window ratio (7/2)π3/µ is
a secondary constant-layer reading, not a coefficient-free finite LP value.  In this way
the three-point weighted model value 2 of Chapter 3 is no longer an isolated calibration
number, but aligns with the genuine second-order value 2 of Papers O and P under the
same language.

1.1  What This Paper Owes the Reader

This paper owes the reader three things.  First, the finite decision format for G-9: not
an existential sentence such as “there exists a dual certificate”, but a finite disjunction
“there exists a support set T, |T| ≤r, such that the r-variable system restricted to T
is feasible with objective at most 3”.  Second, the exact ceilings at general order and
their sharpness: the regular hypergraph value n/r, the non-regular sandwich bound, the
order-gap formula, the weighted three-point closed form, the integer-gap formula, and
the explicit counterexample showing that the support bound cannot be improved. Third,
the interface with the second-order value 2 of Papers O and P: translating the external
geometric theorems into finite bookkeeping values, and stating clearly which constants
belong to the secondary constant layer and cannot be stuffed back into the coefficient-free
LP.
   These three things fall respectively in Chapter 2, Chapter 3, and Chapter 4. Chap-
ter 2 gives the matrix-representation hypothesis HE, the support-compression lemma,
the finite-decision theorem for G-9, the r-variable reduction, the exact rational decision,
and the sharpness of the support bound. Chapter 3 gives the regular hypergraph exact
value, the non-regular sandwich bound, the order gap, the full-weight closed form for the
weighted three-point model, the second-order value 2 and third-order threshold 1, and the
integer gap. Chapter 4 gives the LP restatement of the O/P second-order bookkeeping
and the dual readings of the constant window. Chapter 5 reports the three machine-check
paths. Chapter 6 lists the residual boundaries.

1.2  Main Results and Theorem List

Table 1.1 lists the thirteen main theorems of this paper. The “condition” column states
whether HE is required or whether an external theorem is invoked; the “evidence” column
distinguishes a self-contained proof, an external import, and a machine-check reading.
Entries marked Imported are translations of external theorems and are not independent
proofs of this paper; entries marked Measured serve only as finite-instance consistency


                                      3

<!-- page 4 -->

locks and do not replace the universal proofs.

                 Table 1.1: Main results, conditions, and evidence status


                                                                        Condition and
 Item    Theorem     Object             Central reading                 —    —
                                                                           evidence
         Theorem     G-9 dual
  1                                      Support compressed to         Proved under HE  —    —           2.1             certificate
                                               |T| ≤r
         Theorem      Finite decision
  2                                     Enumeration of C(m, ≤r)      Proved under HE  —    —           2.2             for G-9
                                                   explicit systems
         Theorem      r-variable
  3                            On each T, r variables, n      Proved under HE  —    —           2.3           reduction
                                                 inequalities
         Theorem     Exact rational
  4                                            Explicit upper bounds on      Proved      —    —
           2.4            decision
                                         denominators and
                                         enumeration steps
         Theorem     Sharpness of                                   Proved and
  5                                    Rank-two example: primal            —    —
           2.5           support bound                                Measured
                                      and dual support both 2
         Theorem     Regular uniform                                Proved and
  6                                       Value n/r                   —    —
           3.1          hypergraph                                   Measured
         Theorem     Non-regular                                   Proved and
  7                                    n/r ≤τ ∗≤(davg/dmin)(n/r)           —    —
           3.2          hypergraph                                   Measured
         Theorem     Order                                         Proved and
  8                                     Order gap n/(r(r + 1))             —    —
           3.3           monotonicity                                 Measured
         Theorem     Weighted                                      Proved and
  9                                    max{a, b, c, (a + b + c)/2}            —    —
           3.4            three-point                                   Measured
         Theorem      Specialization                                  Proved and
  10                                               (2, 1, 1) value 2, uniform 3/2,           —    —
           3.5            thresholds                                    Measured
                                              third-order 1
         Theorem                                                   Proved and
  11                      Integer gap        Budget-one binary value 1,            —    —
           3.6                                                      Measured
                                              scaled budget r −1 binary
                                             value r −1
                 O/P
         Theorem                                                   Imported and
  12                     second-order      v(PO) = v(PP ) = 2               —    —           4.1                                                                 translated
                          values
                                                                    Imported and
         Theorem     Constant
  13                                      Ratio (7/2)π3/µ                arithmetically   —    —
           4.2         window
                                                                         checked

1.3  Hypothesis HE and Terminology Boundaries
The precise content of the matrix-representation hypothesis HE is as follows: there exist
finite real matrices independent of the scale δ, namely AE ∈Rm×n, vectors bE ∈Rm
and cE ∈Rn, such that the bookkeeping linear program of the five constraint classes of
Paper E, at fixed order m and fixed counting vector c, has feasible credit assignments
and the linear relation with the objective exponent e written term by term as Ax ≤b,
x ≥0, max c · x. Here “written term by term” requires the coefficients, constants, and
objective coefficients of the five constraint classes to be concrete finite real numbers at
that fixed order and fixed counting vector, independent of δ. HE does not require AE to
be an integer matrix, nor does it require the numbers to be known; it only requires the
existence of a finite matrix representation.
   Under HE, ELP = v(PE) = max{cE · x : x ≥0, AEx ≤bE}. The original registration
of G-9 is: there exists a dual feasible y ∈D(PE) with bE · y ≤3, or an extremal feasible
configuration whose total credit is compressed to order δ. By strong duality of the finite
LP, these two statements are equivalent to v(PE) ≤3. Theorems 2.1 through 2.4 are
all stated under this equivalence. If HE fails, that is, if the Paper E program cannot be
represented by a uniform matrix, the hypotheses of the theorems are not satisfied and
the conclusions do not apply; G-9 then retains its original registered status.
  A “calibration model” means the complete r-subset model Pn,r, the three-point
weighted model, and the hypergraph fractional relaxation. The variables and constraints


                                      4

<!-- page 5 -->

of these models are all finite combinatorial objects; the values n/r, 2, 3/2, and 1 are
calibration values and do not equal the four-dimensional Kakeya geometric exponents
directly.  Chapter 4 imports the genuine second-order value 2 of O/P as an external
theorem and states that its constant window belongs to the secondary constant layer.
The calibration model value 2 and the genuine O/P value 2 agree numerically but come
from different proof sources and cannot substitute for each other.

1.4  Notation
For positive integers m, n, let A ∈Rm×n, b ∈Rm, c ∈Rn. The primal feasible set is
X(P) = {x ∈Rn  : x ≥0, Ax ≤b} and the optimum value is v(P) = max{c · x  :
x ∈X(P)}. The dual feasible set is D(P) = {y ∈Rm  : y ≥0, ATy ≥c} and the
dual optimum value is d(P) = min{b · y  : y ∈D(P)}. The matrix rank is denoted
r = rank(A). For a vector y, the support set is supp(y) = {i :  yi̸ = 0} and its size is
| supp(y)|. For a constraint subset T ⊆{1, . . . , m}, AT denotes the |T|×n matrix formed
by the rows of A indexed by T, bT the corresponding right-hand components, and yT the
dual variables restricted to T. C(m, k) is the number of k-subsets of an m-element set.
All main theorems assume by default that X(P) is nonempty and v(P) is finite, unless
stated otherwise.


2  Finite Criterion for G-9

This chapter turns G-9 from “there exists a dual certificate” into “a feasibility disjunction
over finitely many explicit r-variable systems”. The first step proves that a dual certificate
can be compressed to at most r positive components; the second enumerates the support
sets; the third writes the dual conditions on each support set as an explicit inequality
system in r variables; the fourth handles the exact decision and denominator bounds
for rational data; finally, the chapter proves that the support upper bound r cannot be
improved, giving a rank-two sharpness example.

2.1  Support-Compression Lemma

Lemma 2.1 (Strong duality and support compression). Assume X(P) is nonempty and
v(P) is a finite real number, and let r = rank(A). Then D(P) is nonempty, d(P) = v(P),
and the dual optimum is attained. Moreover, there exists a dual optimum y∗∈D(P) with
| supp(y∗)| ≤r.  If the support row vectors {Ai  : i ∈supp(y∗)} are linearly dependent,
then there exists another dual optimum y′ with | supp(y′)| < | supp(y∗)|.

Proof. The strong-duality part follows from Farkas’ lemma; the full proof is given in
Appendix A. The support part below is a constructive proof. Let y∗be a dual optimum
and S = supp(y∗).  If {Ai : i ∈S} is linearly dependent, there exists a nonzero z ∈Rm
with supp(z) ⊆S and ATz = 0. For a real number ε set y(ε) = y∗+ εz.  Since z is
supported only on S, the coordinates outside S remain zero; for i ∈S, taking |ε| small
enough keeps y(ε)i ≥0. For every variable column j,
                   (ATy(ε))j = (ATy∗)j + ε(ATz)j = (ATy∗)j ≥cj,
so y(ε) is dual feasible. The objective value is b · y(ε) = b · y∗+ ε b · z. Since y∗is optimal,
the objective value of y(ε) cannot be below b · y∗for both sufficiently small positive and
negative ε, hence b · z = 0. Thus y(ε) is a dual optimum for all sufficiently small ε.

                                      5

<!-- page 6 -->

   Choose the sign of ε so that a coordinate with zi > 0 moves in the negative direction,
or a coordinate with zi < 0 moves in the positive direction; at least one positive coordinate
decreases. Increase |ε| until the first positive coordinate reaches zero. The resulting y′ is
still dual feasible with unchanged objective, and its support strictly shrinks. Repeating
finitely often leaves the support row vectors linearly independent, with support size at
most rank(A).

Status: Proved.  Meaning preserved:  existence of the stated object under the given
hypotheses; existence itself carries no constructivity or uniqueness.  Easily misread as:
explicit construction, computability, or uniqueness.
   The constructive proof of Lemma 2.1 also yields an algorithm: at each step solve the
homogeneous equation ATSzS = 0, take a nonzero zero vector, determine the largest step
that keeps y ≥0 and the dual constraints, move, and delete at least one coordinate. Since
the support strictly shrinks at every step, the loop terminates in at most m−r iterations.
For rational data each step needs only exact rational arithmetic; for general real data the
algorithm is a finite combinatorial operation and requires no numerical approximation.

2.2  Support-Compressed Form of G-9
Theorem 2.1 (Support compression for G-9). Under hypothesis HE, if G-9 holds, that
is, there exists y ∈D(PE) with bE · y ≤3, then there exists y∗∈D(PE) with bE · y∗≤3
and | supp(y∗)| ≤rE = rank(AE). Hence the search space for G-9 can be compressed to
dual certificates with at most rE positive components.
Proof. When G-9 holds, by definition there is a dual feasible y with bE · y ≤3, so
d(PE) ≤3. By HE, PE is a finite matrix system and X(PE) is nonempty and bounded
(the Paper E bookkeeping value is finite). Apply the support part of Lemma 2.1 to PE:
there exists a dual optimum y∗with bE · y∗= d(PE) ≤3 and | supp(y∗)| ≤rE. Thus y∗
meets the requirement.

Status: Proved under HE. Meaning preserved: existence of the stated object under the
given hypotheses; existence itself carries no constructivity or uniqueness. Easily misread
as: explicit construction, computability, or uniqueness.
   This theorem compresses the unknown certificate of G-9 from an arbitrary real vector
to at most rE nonzero components.   If rE  is known, the number of search variables
for G-9 is at most rE;  if rE  is unknown, the decision can  still enumerate k-element
supports for each k ≤min(m, n), since rank(AE) ≤min(m, n) always holds.  Thus
support compression does not depend on knowing rE in advance; it only requires knowing
m and n.

2.3  Finite-Decision Equivalence Theorem
Theorem 2.2 (Finite decision for G-9). Under hypothesis HE, G-9 holds if and only
if the following finite disjunctive proposition ΦE holds:  there exists a constraint index
set T ⊆{1, . . . , m} with |T| ≤min(m, n), and yT ∈R|T|, such that yT ≥0, ATTyT ≥c
(here ATTyT is understood with unselected coordinates as zero, namely Pi∈T yiAi, compared
columnwise against c), and Pi∈T biyi ≤3. Equivalently, G-9 holds if and only if at least
one of finitely many r-variable linear inequality systems ΦT  is feasible with objective at
most 3.
Proof.  If ΦE holds, take T and yT, and let y ∈Rm equal yT on T and zero elsewhere.
Then y ≥0, ATy = ATTyT ≥c, and b · y = bT · yT ≤3, so y is a dual certificate for G-9.

                                      6

<!-- page 7 -->

Conversely, if G-9 holds, Theorem 2.1 gives a dual optimum y∗with | supp(y∗)| ≤rE ≤
min(m, n) and b · y∗≤3. Put T = supp(y∗); then yT satisfies ΦT, hence ΦE holds.

Status: Proved. Meaning preserved: the stated two-way equivalence of the finite decision
for G-9; both directions hold on the stated class, and removing either direction leaves
only a one-way implication. Easily misread as: using one direction alone as a sufficient
condition.
   The finiteness of proposition ΦE appears in two places: only finitely many support
sets T are enumerated, and on each T there are only |T| ≤min(m, n) variables. The
number of sets T  is Pmin(m,n)k=0   C(m, k).  For T = ∅, the condition is that the empty
vector y = 0 is dual feasible and 0 ≤3, corresponding to the degenerate case c ≤0; if
c has a positive component the empty set is infeasible and may be skipped. The actual
enumeration starts from k = 1 unless c ≤0.

Theorem 2.3 (Explicit r-variable inequality reduction). For each fixed support set T with
|T| = k ≤min(m, n), let ΦT be the following linear inequality system in only k variables:
yi ≥0 for every i ∈T; Pi∈T(AT)i,jyi ≥cj for every j = 1, . . . , n; and Pi∈T biyi ≤3.
Then ΦE holds if and only if ΦT is feasible for at least one T. If T is a minimal-support
solution, one may further require yi > 0 for every i ∈T, that is, the support is exactly T.
Proof. Restricting y to T and writing ATy ≥c component by component gives the second
group of inequalities; writing y ≥0 gives the first group; writing b · y ≤3 gives the third
group. Hence ΦT and the part of ΦE with fixed T are verbally equivalent. ΦE holds iff ΦT
is feasible for at least one T. Regarding the additional requirement of minimal support:
if a feasible solution of ΦT has a zero coordinate inside T, deleting that coordinate gives a
solution on a smaller support T ′ that still satisfies ΦT ′; repeat until the solution is strictly
positive on all remaining indices. Thus the minimal-support version is equivalent to the
version not requiring strict positivity.

Status:  Proved.  Meaning preserved:  the stated two-way equivalence of the explicit
r-variable inequality reduction; both directions hold on the stated class, and removing
either direction leaves only a one-way implication. Easily misread as: using one direction
alone as a sufficient condition.
   Theorem 2.3 is an A4-type explicit reduction: G-9 is written as a feasibility problem
for at most C(m, r) inequality systems in k variables, each with at most min(m, n)
variables and n+k +1 constraints. If each k-variable linear inequality system is dualized
once more by Farkas’ lemma, one obtains a finite inequality system containing no y at
all, only the coefficients and constants 3 of the original matrix A, b, c. Hence the decision
for G-9 can be fully mechanized, with no non-finite quantifier such as “there exists some
meta-statement”.

2.4  Exact Rational Decision and Denominator Bounds
Theorem 2.4 (Finite decision bound for rational data). Let A ∈Zm×n, b ∈Zm, c ∈Zn,
with entries of absolute value at most H.  Under HE, G-9 can be decided in finitely
many steps by exact rational arithmetic. Concretely, for each k ≤min(m, n) and each
T ⊆{1, . . . , m} with |T| = k, write ΦT as a standard linear program and enumerate
its basic solutions. The denominator of every basic solution has absolute value at most√
(  k H)k; the total number of enumerations is at most Pmin(m,n)k=0   C(m, k)· C(n+ k +1, k).
If a feasible basic solution with objective at most 3 exists, G-9 holds; if all support sets
and all basic solutions fail, G-9 does not hold.

                                      7

<!-- page 8 -->

Proof. Each ΦT contains k nonnegative variables, n dual covering inequalities, and one
objective budget inequality 3. Put the system in standard form and enumerate the active
sets of k constraints that determine a basic solution. The basic solution is given by a
linear system from a k × k integer matrix whose entries come from a subblock of A, the
identity matrix, and a subvector of b, with absolute value at most H. By Cramer’s rule,
the coordinate denominators divide the determinant of this matrix, whose absolute value                   √
by the Hadamard bound is at most (  k H)k. The number of active-set choices is at most
C(n + k + 1, k). Checking the inequalities and the objective at most 3 for each basic
solution requires polynomially many rational operations. The number of support sets is
finite, so the total number of decision steps is finite. If a feasible solution with objective
at most 3 exists but the objective is not attained at a basic solution, the polyhedron has
extreme points and the objective is linear, so there is a feasible extreme point satisfying
the same upper bound;  if an extreme point is degenerate, at least one basic solution
represents it. If all fail, there is no feasible certificate and G-9 does not hold.

Status: Proved.  Meaning preserved:  existence of the stated object under the given
hypotheses; existence itself carries no constructivity or uniqueness.  Easily misread as:
explicit construction, computability, or uniqueness.
   The denominator bound of Theorem 2.4 is not optimal, but it gives a fully explicit
finite search upper bound. For small m, n this bound can be implemented directly; for
large m, n the enumeration grows quickly, and in practice one should first use a numerical
solver or the simplex method to find a candidate support, then verify the candidate
certificate with exact rational arithmetic, or trim the numerical solution step by step
with the support-compression lemma. Whatever implementation is chosen, the decision
format is the finite disjunction of Theorem 2.2; there are no limit or tolerance parameters.

2.5  Sharpness of the Support Bound: Two Rank-Two Examples
The support-compression lemma gives the upper bound | supp(y∗)| ≤r. Whether this
bound can be lowered to r −1 depends on the matrix structure. We now give two rank-
two examples, one of which forces both the primal and dual optimal supports to equal 2,
showing that the bound r is sharp in general.

Theorem 2.5 (Sharpness of the support bound). There exists a finite bookkeeping system
of rank r = 2 such that every primal optimal solution has 2 positive components and every
dual optimal solution has 2 positive components. Hence neither the primal support bound
nor the dual support bound can be generally improved to r −1.

Proof. Take P to maximize x1 + x2 subject to x1 ≤1, x2 ≤1, x1, x2 ≥0. The constraint
matrix A is the identity matrix I2, of rank r = 2. The unique primal optimum is x = (1, 1),
with support {1, 2} and support size 2, equal to r. The dual problem minimizes y1 + y2
subject to y1 ≥1, y2 ≥1, y1, y2 ≥0; its unique optimum is y = (1, 1), with support size
2, equal to r. Thus both primal and dual optimal supports attain the upper bound r.

Status: Proved and Measured. Meaning preserved: existence of the stated object under
the given hypotheses; existence itself carries no constructivity or uniqueness.  Easily
misread as: explicit construction, computability, or uniqueness.
   The second example shows that even when the primal optimum is not unique, every
optimal solution may still have full support. Maximize 10x1 + 10x2 subject to 10x1 +
10x2 ≤10, 10x1 ≤6, 10x2 ≤6, x1, x2 ≥0. The constraint matrix has three rows (10, 10),


                                      8

<!-- page 9 -->

(10, 0), (0, 10), of rank 2. The optimal face is the segment x1 + x2 = 1, 0.4 ≤x1, x2 ≤
0.6; every point on the segment has both coordinates strictly positive, so every primal
optimal solution has support 2. A dual optimum can likewise be taken with support 2,
corresponding to an endpoint. This example gives, in the machine check, optimum value
10, minimum support 2, and rank 2.
   Together the two examples show that the support bound r cannot be improved by
general arguments alone. To obtain a smaller support bound for PE of Paper E, one
must exploit the special structure of PE, for instance that certain constraint groups
are linearly dependent, that the objective depends on only a few variables, or that fixed
relations hold among the five constraint classes. These structural improvements belong to
the work after the HE matrix representation; this paper only gives the general sharpness
counterexamples and the decision format.


      Dual feasible certificate y ∈D(PE)      Support compression                Finite disjunction
                bE · y ≤3                         | supp(y∗)| ≤rE = rank(AE)       ΦE = W |T |≤rE ΦT





                                                                            Theorem 2.3


                                                Rational decision  √
                                        basic solutions, denominator ≤( kH)k


                           Under HE; the empty support corresponds to the degenerate case c ≤0.

Figure 2.1: The G-9 decision chain: dual certificate, rank-bounded support compression, finite
disjunction, and exact rational check.



3  Exact Ceilings and Sharpness at General Order

This chapter extends the calibration models from the complete r-subset model to regular
uniform hypergraphs, and gives the optimal-value sandwich in the non-regular case,
the exact order gap with strict order descent, the full-weight closed form of the three-
point weighted model, the second-order value 2 and the third-order threshold 1, and the
unbounded linear gap of the integer projection. All theorems revolve around the same
question: to what value can finite-order counting data compress the fractional relaxation,
when this value is simultaneously locked by a uniform primal solution and a uniform dual
solution, and when an unavoidable gap between fractional and integer values appears.

3.1  Exact Value of a Regular Uniform Hypergraph

Definition 3.1 (Fractional covering model of a uniform hypergraph). Let H =
(V, E) be a finite r-uniform hypergraph, that is, every edge e ∈E satisfies |e| = r, with
number of vertices |V | = n. The degree of a vertex v ∈V  is dv = |{e ∈E : v ∈e}|; if all
dv equal the same positive integer d, H is called d-regular. Define the linear program PH
to maximize Pv∈V xv subject to xv ≥0 for every vertex and Pv∈e xv ≤1 for every edge
e. Its dual minimizes Pe∈E ye subject to ye ≥0 for every edge and Pe∋v ye ≥1 for every
vertex v.

Theorem 3.1 (Exact value of a regular uniform hypergraph). Let H be an r-uniform

                                      9

<!-- page 10 -->

d-regular hypergraph with n vertices, r ≥2, d ≥1. Then PH is feasible and bounded,
and its optimum value equals n/r. The uniform primal solution xv = 1/r holds for every
vertex and the uniform dual solution ye = 1/d holds for every edge; the primal and dual
objectives both equal n/r.

Proof. First prove primal feasibility and the lower bound. Take xv = 1/r. Every edge
contains r vertices, so Pv∈e xv = r · (1/r) = 1 ≤1, and xv ≥0, hence x is feasible with
objective n/r, giving v(PH) ≥n/r. Now add all edge constraints. Each vertex belongs
to exactly d edges, so each xv appears d times in the sum, yielding d Pv xv ≤|E|. By
double counting, r|E| = dn, hence |E| = dn/r. Substituting gives d Pv xv ≤dn/r, that
is, Pv xv ≤n/r. Thus v(PH) ≤n/r, and consequently v(PH) = n/r.
  Now prove dual feasibility.  Take ye = 1/d.  Each vertex is incident to exactly d
edges, so Pe∋v ye = d · (1/d) = 1 ≥1, and the dual is feasible. The dual objective is
|E|/d = (dn/r)/d = n/r. By weak duality, n/r = v(PH) ≤Pe ye = n/r, so y is dual
optimal.

Status: Proved and Measured. Meaning preserved: a conditional statement; the con-
clusion holds only within the stated premises and is not inherited once the premises fail.
Easily misread as: treating the premises as generally valid, or applying the result beyond
their range.

Corollary 3.2 (Complete r-subset model as a regular hypergraph). The complete r-
subset hypergraph has n vertices, edge set all r-element subsets, vertex degree d = C(n −
1, r−1), and edge count |E| = C(n, r). Substituting into Theorem 3.1 gives v(Pn,r) = n/r.

Proof. The number of r-subsets containing a fixed vertex is the number of ways to choose
r −1 elements from the remaining n −1 points, namely C(n −1, r −1), so H is regular.
Double counting rC(n, r) = nC(n −1, r −1) gives |E|/d = n/r; direct reference to
Theorem 3.1 yields the result.

Status: Proved. Meaning preserved: the branch valid under the preceding hypotheses
of Theorem 3.1.  Easily misread as: an unconditional conclusion after removing the
hypotheses.
   The proof of Theorem 3.1 uses only two uniform certificates and one summation,
with no compactness assumption.  It holds for every d-regular r-uniform hypergraph,
including the complete graph Kn (r = 2, d = n −1), even and odd cycles (r = 2, d = 2),
the Petersen graph (r = 2, d = 3), the d-dimensional hypercube Qd (r = 2, vertex degree
d, vertex count 2d, value 2d−1), and the complete r-uniform hypergraph. The machine
check verifies the uniform certificates one by one on 45 complete r-subset instances, 10
cycles, 4 hypercubes, and 5 complete 3-uniform hypergraphs, with zero failures.

3.2  Sandwich Bounds for Non-Regular Hypergraphs

Without regularity, the exact value generally has no closed form, but upper and lower
bounds can still be given by a uniform primal certificate and a minimum-degree dual
certificate. The lower bound only requires every edge to have size r; the upper bound
only requires every vertex to be covered by at least dmin edges. This sandwich shows that
the exact value n/r in the regular case sits at the left end of the non-regular interval;
the more uneven the degree distribution, the ratio between upper and lower bound is at
most davg/dmin.


                                      10

<!-- page 11 -->

Theorem 3.2 (Sandwich bounds for a non-regular r-uniform hypergraph). Let H be
an r-uniform hypergraph with n vertices, m = |E| edges, every vertex degree dv ≥1,
dmin = minv dv, and davg = (1/n) Pv dv = rm/n. Denote by τ ∗(H) = v(PH) the fractional
matching relaxation value. Then

                      n       m     davg n
                   ≤τ ∗(H) ≤   =           .
                             r             dmin    dmin r

Proof. The lower bound is given by the uniform primal solution xv = 1/r, as in the
regular case: every edge sum is exactly 1 and the objective is n/r. The upper bound is
given by the uniform dual solution ye = 1/dmin: each vertex v is incident to dv ≥dmin
edges, so Pe∋v ye = dv/dmin ≥1, and the dual is feasible; the dual objective is m/dmin.
By weak duality, τ ∗(H) ≤m/dmin. Double counting Pv dv = rm gives davg = rm/n,
hence m = (n/r)davg, and substitution gives m/dmin = (davg/dmin)(n/r).

Status: Proved and Measured. Meaning preserved: a conditional statement; the con-
clusion holds only within the stated premises and is not inherited once the premises fail.
Easily misread as: treating the premises as generally valid, or applying the result beyond
their range.
  When H is regular, davg = dmin = d, upper and lower bound coincide at n/r, recovering
Theorem 3.1. When H  is non-regular, the relative width of the sandwich interval is
davg/dmin −1.  If dmin is close to davg, the sandwich is tight;  if a few vertices have low
degree and most have high degree, the sandwich can be wide. This bound requires no
LP solve, only the degree distribution, and is therefore suitable for giving fast upper and
lower bounds before large-scale bookkeeping.
   The machine check examines 96 random irregular r-uniform hypergraphs for uniform
primal feasibility, minimum-degree dual feasibility, and the sandwich identity m/dmin =
(davg/dmin)(n/r); all pass. Note that dmin ≥1 is essential:  if some vertex has degree
zero, it appears in no edge constraint and its variable in the objective can be increased
arbitrarily, so τ ∗(H) = +∞and the sandwich does not apply.  In the actual Paper
E bookkeeping every atom enters at least one constraint, so dmin ≥1 is the natural
assumption.

3.3  Strict Order Descent and the Exact Order Gap

Theorem 3.3 (Strict order monotonicity and order gap). Fix n ≥3, and for 2 ≤r ≤n
write vn,r = v(Pn,r) = n/r. Then vn,r strictly decreases with r, and for 2 ≤r < n the
exact order gap is
                                   n
                                    vn,r −vn,r+1 =     > 0.
                                             r(r + 1)

In particular, the three-atom system satisfies v3,2 = 3/2, v3,3 = 1, and the gap is 1/2.

Proof. By Corollary 3.2, vn,r = n/r and vn,r+1 = n/(r + 1). Direct subtraction gives

                  n    n     n[(r + 1) −r]     n
               −    =         =                        r   r + 1      r(r + 1)      r(r + 1).

Since n > 0 and r(r +1) > 0, the order gap is strictly positive. Taking n = 3, r = 2 gives
v3,2 = 3/2, v3,3 = 1, and the difference 3/(2 · 3) = 1/2.




                                      11

<!-- page 12 -->

Status: Proved and Measured. Meaning preserved: the branch valid under the preceding
hypotheses of the order-gap section. Easily misread as: an unconditional conclusion after
removing the hypotheses.
   The order-gap formula shows that higher-order constraints do not weaken certificates
linearly but decline as 1/(r(r + 1)). With n fixed, the drop from second order to third
order is the largest, and it becomes smaller afterwards.  Table 3.1 gives the complete
readings for n = 9. Unlike the old presentation that only displays an equality, here “the
largest drop”, “decreasing decline”, and “value 1 at the endpoint r = n” are written as
corollaries of the same formula, so it is easy to check that the general-order ceiling is not
a single constant but a strictly decreasing rational sequence.

    Table 3.1: Exact values and order gaps of the complete r-subset truncation for n = 9

  r             v9,r            Gap to next order        Formula n/(r(r + 1))
  2          9/2               3/2                     3/2
  3          3                 3/4                     3/4
  4          9/4               9/20                    9/20
  5          9/5               3/10                    3/10
  6          3/2               3/14                    3/14
  7          9/7               9/56                    9/56
  8          9/8               1/8                     1/8
  9          1                 Terminated             Not applicable





                    4.5





                              3.0




         2.4
                                     2.25


                                                 1.8
         1.8
                                                           1.5
           9/r                                                      1.2857
    =                                                                 1.125         1.2
             v9,r                                                                               1.0


         0.6




          0
                  r = 2    r = 3    r = 4    r = 5    r = 6    r = 7    r = 8    r = 9


                        Complete r-subset model: strict rational descent 9/r, r = 2, . . . , 9.

 Figure 3.1: The exact values v9,r = 9/r and the strictly decreasing order gap of Theorem 3.3.





                                      12

<!-- page 13 -->

3.4  Full-Weight Closed Form  of the Three-Point Weighted
     Second-Order Model

The complete r-subset model is the special case of a uniform objective. In real bookkeep-
ing, different atoms contribute differently to the certified exponent, and weights must
be allowed. The three-point second-order model is the smallest weighted model: three
variables, three pairwise budget constraints, objective weights a, b, c ≥0. Below we give
the piecewise closed form for the full weight range, rather than reporting a single specific
weight value.

Theorem 3.4 (Full-weight closed form of the three-point weighted second-order model).
Let a, b, c ≥0. Consider maximizing ax1 + bx2 + cx3 subject to x1 + x2 ≤1, x2 + x3 ≤1,
x1 + x3 ≤1, x1, x2, x3 ≥0. Then the optimum value equals

                         max{a, b, c, (a + b + c)/2}.

Proof. List all vertices of the feasible polyhedron. The zero vector (0, 0, 0) is a vertex. Set
one variable to zero, for example x3 = 0; the remaining constraints are x1+x2 ≤1, x2 ≤1,
x1 ≤1, and the endpoints of the feasible segment are (1, 0, 0) and (0, 1, 0); together with
(0, 0, 1) this gives the three unit vertices. If all three variables are positive and at least two
pairwise constraints are equalities, for example x1 + x2 = 1 and x2 + x3 = 1, subtracting
gives x1 = x3; together with x1 + x3 ≤1 this gives x1 = x3 ≤1/2. To be a vertex
the third constraint must also be an equality (the nonnegativity constraints are already
excluded by positivity), so x1 = x2 = x3 = 1/2.  If only one pairwise constraint is an
equality and the three variables are positive, two degrees of freedom remain, so it cannot
be a vertex. Hence all vertices are (0, 0, 0), (1, 0, 0), (0, 1, 0), (0, 0, 1), and (1/2, 1/2, 1/2).
   The maximum of an LP over a bounded polyhedron is attained at a vertex. The
objective values at the five vertices are respectively 0, a, b, c, and (a + b + c)/2. Since
a, b, c ≥0, the value 0 of the zero vertex does not exceed any of a, b, c, so the maximum
is max{a, b, c, (a + b + c)/2}.

Status: Proved and Measured. Meaning preserved: a conditional statement; the con-
clusion holds only within the stated premises and is not inherited once the premises fail.
Easily misread as: treating the premises as generally valid, or applying the result beyond
their range.
   The piecewise structure is determined by the three dividing lines a = b + c, b = a + c,
c = a + b. If one weight exceeds the sum of the other two, the corresponding unit vertex
wins, with value that weight; if the triangle inequalities hold simultaneously, the center
vertex (1/2, 1/2, 1/2) wins, with value half the total; if exactly on a dividing line, the two
kinds of vertices tie for the optimum. Theorem 3.4 turns a value previously computable
only case by case into a directly readable closed form, and it also provides the piecewise
explanation for aligning the O/P second-order value 2 in Chapter 4: weights (2, 1, 1) lie
on the dividing line a = b + c, and the unit vertex and the center vertex both give 2.

3.5  Second-Order Constant 2 and Third-Order Threshold 1

Theorem 3.5 (Weighted value 2, uniform value, and third-order threshold). In the three-
point second-order model of Theorem 3.4, taking weights (a, b, c) = (2, 1, 1) gives optimum
value 2; taking uniform weights (1, 1, 1) gives optimum value 3/2. If one additionally adds
the third-order constraint x1 + x2 + x3 ≤1 with the uniform objective, the optimum value


                                      13

<!-- page 14 -->

is 1; for weights (2, 1, 1), adding the same third-order constraint leaves the optimum value
at 2.

Proof. For weights (2, 1, 1), Theorem 3.4 gives max{2, 1, 1, 2} = 2. For uniform weights,
max{1, 1, 1, 3/2} = 3/2.  After adding the third-order constraint, the feasible polyhe-
dron shrinks to the vertices (0, 0, 0), (1, 0, 0), (0, 1, 0), (0, 0, 1), because the center point
(1/2, 1/2, 1/2) has total 3/2 > 1 and is excluded. The uniform weights take values 0, 1, 1, 1
at these four vertices, so the optimum is 1; weights (2, 1, 1) take values 0, 2, 1, 1 at these
four vertices, so the optimum remains 2.

Status: Proved and Measured. Meaning preserved: a conditional statement; the con-
clusion holds only within the stated premises and is not inherited once the premises fail.
Easily misread as: treating the premises as generally valid, or applying the result beyond
their range.
   This set of readings gives a clear layer threshold. The second-order pairwise con-
straints allow the center fractional point, and the value under uniform weights is 3/2; the
third-order total constraint excludes the center point and the value drops to 1, a decrease
of 1/2. Under weights (2, 1, 1), both the center point and the unit vertex x1 = 1 lie on the
dividing line a = b + c; the second-order value is already attained by the unit vertex, and
the third-order constraint excludes the center point but does not affect the unit vertex, so
the value stays 2. This distinction shows that the drop size of the third-order threshold
depends on the weight structure; one cannot say generically that “third order necessarily
halves the value”.

3.6  Integer Gap Theorem

The fractional relaxation value n/r and the integer feasible value may differ.  For the
complete r-subset model, two scales must be distinguished: the original model Pn,r with
budget one, and the scaled model Qn,r with budget r −1. Their 0-1 optima differ; once
the scale is made clear, the integer-gap formula is exact.
   Definition 3.2 (Scaled complete r-subset model). For integers n ≥r ≥2, define
Qn,r to maximize Pni=1 xi subject to xi ∈{0, 1} or the continuous relaxation xi ≥0, and
Pi∈S xi ≤r −1 for every r-subset S. The budget is r −1, and the objective is the same
as that of Pn,r.

Theorem 3.6 (Integer gap and linear unboundedness). For n ≥r ≥2, the 0-1 optimum
of the budget-one model Pn,r is 1, the fractional optimum is n/r, and the gap is n/r −1.
The fractional optimum of the continuous relaxation of Qn,r is n(r−1)/r, the 0-1 optimum
is r −1, and the integer gap is (r −1)(n −r)/r. Fixing r ≥3 and letting n grow, this
gap grows linearly in n with slope (r −1)/r and is unbounded above.

Proof. For Pn,r, any binary feasible solution has at most one coordinate equal to 1: if two
coordinates equal 1, since n ≥r there is an r-subset containing these two coordinates,
whose sum is at least 2, violating budget one. A coordinate equal to 1 and the rest zero
is directly feasible by definition, so the 0-1 optimum is 1. The fractional optimum, by
Corollary 3.2, is n/r, and the gap is n/r −1.
   For Qn,r, first prove the continuous relaxation. Take the uniform solution xi = (r −
1)/r; every r-subset has sum r · (r −1)/r = r −1, meeting the budget, and the objective
is n(r −1)/r. Add all r-subset constraints: each xi appears in C(n−1, r −1) constraints,
so C(n −1, r −1) P xi ≤C(n, r)(r −1); using C(n, r)/C(n −1, r −1) = n/r gives
P xi ≤n(r −1)/r. Hence the fractional optimum is n(r −1)/r.

                                      14

<!-- page 15 -->

  Now prove the 0-1 optimum. Lower bound: take any r −1 coordinates equal to 1
and the rest zero. Any r-subset contains at most these r −1 ones, so its sum is at most
r −1, the solution is feasible, and the objective is r −1. Upper bound:  if a binary
solution has r coordinates equal to 1, since n ≥r, take an r-subset containing these r
coordinates; its sum is r > r −1, a contradiction. Hence at most r −1 ones are allowed
and the objective is at most r −1.  Thus the 0-1 optimum is r −1, and the gap is
n(r −1)/r −(r −1) = (r −1)(n −r)/r. With r ≥3 fixed, this expression is a linear
function of n with slope (r −1)/r > 0, so it is unbounded above.

Status: Proved and Measured. Meaning preserved: the branch valid under the preceding
hypotheses of the integer-gap section.  Easily misread as: an unconditional conclusion
after removing the hypotheses.
  A common caliber confusion must be corrected: the 0-1 optimum of the budget-one
original model Pn,r is 1, not r −1; r −1 belongs to the budget-(r −1) scaled model Qn,r.
The two differ only by variable scaling, but their binary projections differ. Substituting
r −1 directly into Pn,r would yield a wrong gap formula. This paper separates the two
scales by Theorem 3.6 while retaining the core conclusion that the integer gap is linearly
unbounded: under either scale the gap grows linearly with n, showing that the fractional
ceiling of the complete r-subset model cannot be approached by any constant integer
upper bound.
   The machine check verifies all 45 pairs (n, r) with n from 2 to 10 for fractional values,
binary values, gap formulas, and uniform feasibility under both scales, with zero failures.
Table 3.2 excerpts the readings for n = 10: the original-model gap decreases from 4 at
r = 2 to 0 at r = n; the scaled-model gap reaches 14/3 at r = 3 and 4 at r = 2, both
growing linearly with n.

                    Table 3.2: Integer gaps of the two scales for n = 10


             Original            Original                         Scaled fractional
  r                                               Original gap                          Scaled binary    Scaled gap
             fractional n/r      binary                          n(r −1)/r
  2         5                 1               4              5                   1               4
  3         10/3              1               7/3            20/3                2               14/3
  4         5/2               1               3/2            15/2                3               9/2
  5         2                 1               1              8                   4               4
  6         5/3               1               2/3            25/3                5               10/3
  7         10/7              1               3/7            60/7                6               18/7
  8         5/4               1               1/4            35/4                7               7/4
  9         10/9              1               1/9            80/9                8               8/9
  10        1                 1               0              9                   9               0





                                      15

<!-- page 16 -->

          5.0




          4.0


       10
    = 3.0
    n
           for
           gap 2.0



          1.0




          0


                                                    solid: original      hatched: scaled



                           Integer gaps of Theorem 3.6: original n/r −1, scaled (r −1)(n −r)/r.

Figure 3.2: The two-scale integer gaps for n = 10, r = 2, . . . , 9:  original model (solid) and
budget-(r −1) scaled model (hatched).



4  LP Interface with the Second-Order Values of Pa-
   pers O and P

The three-point weighted model of Chapter 3 gives value 2, but this is only a finite
combinatorial calibration. Paper O proves in the Cauchy–Schwarz bookkeeping of the
four-dimensional Kakeya problem that the certified value is exactly 2; Paper P proves
that grouped weighted organizations can still certify only 2.  This chapter translates
the two external conclusions into finite bookkeeping values and distinguishes exponent-
layer readings from secondary constant-window readings. The translation only aligns the
language; it does not re-prove the geometric analysis of Papers O and P. Items invoking
external theorems are marked Imported.

4.1  Finite Bookkeeping Restatement of the O/P Second-Order
     Values

Theorem 4.1 (LP restatement of the O/P second-order certified values, imported).
Let PO denote the finite linear bookkeeping representation of the second-order Cauchy–
Schwarz bookkeeping of Paper O at fixed order and fixed counting vector, and PP the
finite linear bookkeeping representation of the grouped weighted second-order bookkeeping
of Paper P. Then v(PO) = 2 and v(PP) = 2. In particular, the O-paper statement that
the certified value is exactly two, and the P-paper statement that grouped weighted orga-
nizations certify dimension exactly two, are respectively equivalent in finite bookkeeping
language to a primal feasible solution giving the lower bound 2 on the exponent and a
dual feasible solution giving the upper bound 2 on the exponent, which sandwich v = 2.

Proof. This item is a translation of an external theorem, not an independent proof of this


                                      16

<!-- page 17 -->

paper. Theorem One of Paper O proves that, under the conditions that the parameter µ =
Nδ3 satisfies the upper and lower bounds and µ is sufficiently small, the Cauchy–Schwarz
bookkeeping output of any admissible family is sandwiched between 16/(63π2)µδ2(1 −
o(1)) and 8π/9 · δ2(1 + o(1)), and that the δ-exponent at both ends is 2, so the certified
exponent is exactly 2. Writing the output exponent coordinate of the bookkeeping as
e, a primal feasible credit assignment gives e ≥2 and a dual feasible credit assignment
gives e ≤2, hence v(PO) = 2. The Main Theorem of Paper P proves that under grouped
weighted organizations the certified exponent is still exactly 2, and similarly gives v(PP) =
2.

Status: Imported and translated. Meaning preserved: the branch valid under the preced-
ing hypotheses of the O/P second-order restatement. Easily misread as: an unconditional
conclusion after removing the hypotheses.
   The role of this translation is to place the number 2 back into the unified LP language.
The three-point model value 2 of Chapter 3 and the O/P v = 2 agree numerically,
but the objects differ: the three-point model is a combinatorial polyhedron with three
variables and three pairwise constraints; the O-paper model is a continuous bookkeeping
of four-dimensional spherical-zone volume, cap clusters, and direction separation, with
coefficients depending on π, angles, and group parameters; the P-paper model is Markov-
chain aggregation and grouped weighting. What they share is the LP value 2, not one
and the same matrix. This paper does not merge the three into one theorem; sources are
marked separately when cited.

4.2  Dual Readings of the Constant Window

Theorem 4.2 (Ratio identity of the O-paper constant window, imported and arith-
metically checked). In the second-order bookkeeping of Paper O, let the lower endpoint
constant be L = 16/(63π2)µ and the upper endpoint constant be U = 8π/9. Then the
ratio of the two endpoints satisfies

                                        7 π3
                          U/L =        .
                                        2 µ

This ratio is a secondary reading at the constant layer, not an LP value at the exponent
layer; the exponent-layer LP value is still given by Theorem 4.1 as 2.

Proof. Direct computation:

                                8π/9      8π  63π2
                   U/L =       =      ·         .
                                16µ/(63π2)    9   16µ

Canceling 8 against 16 gives 1/2, and canceling 63 against 9 gives 7, hence the ratio is
(1/2) · 7π3/µ = (7/2)π3/µ.

Status: Imported and arithmetically checked.  Meaning preserved:  the branch valid
under the preceding hypotheses of the constant-window dual reading. Easily misread as:
an unconditional conclusion after removing the hypotheses.
   The mathematical meaning of the constant window must be separated from the LP
value. The exponent-layer LP records only the power of δ, output a real number e, and
Paper O proves e = 2. The constant layer records the coefficient multiplied in front of δ2
in the same bookkeeping; the endpoints L and U depend on µ, π, and the spherical-zone


                                      17

<!-- page 18 -->

volume computation, and do not enter the coefficient-free finite matrix A, b, c. Stuffing L
or U directly into the right-hand vector of the LP would destroy nondimensionalization
and would mistake upper and lower bounds of different families for the value of one primal
or dual feasible solution. Hence Theorem 4.2 serves only as a constant-layer reconciliation,
not as a linear constraint of G-9.
   Paper O also notes that when µ exceeds about 5.79, the two endpoints of the constant
window belong to different families, and the ratio (7/2)π3/µ is a cross-family reading that
cannot be read as the optimal constant ratio of a single family. This boundary is retained
in this paper: Theorem 4.2 gives only the algebraic ratio identity and does not claim that
both endpoints are attained by the same family. The grouped weighted conclusion of
Paper P likewise acts only at the exponent layer, showing that grouping cannot raise the
exponent from 2 to above 3; it gives no new constant window. Separating the exponent
layer and the constant layer of O/P is a hard boundary of this interface chapter.

4.3  Hierarchical Relation between G-9 and the Second-Order
     Value 2

G-9 asks whether the optimum value of the Paper E bookkeeping linear program is at
most 3; the O/P second-order value asks whether the optimum value of the second-order
Cauchy–Schwarz or grouped weighted bookkeeping equals 2. The two are at different
layers:  the G-9 LP contains the five Wolff constraint classes, with variables covering
single tubes, point incidences, hairbrushes, bushes, and multiplicity spectra; the O/P LP
is a second-order data layer whose constraints come from pairwise overlap, spherical-zone
volume, and grouped weighting. The O/P value 2 does not automatically give the G-
9 value 3, nor does it automatically give a dual certificate for G-9; it only shows that
the ceiling of the second-order data layer is 2, and the third-order objective of Paper E
requires higher-order constraints.
   Conversely, the finite decision format of G-9 can be applied to the finite bookkeeping
representations of O/P, giving a support upper bound for second-order certificates: if PO
or PP has already been written as a finite matrix of rank r, the corresponding optimal
dual certificate can be compressed to support at most r. This conclusion does not depend
on the specific O/P numerical values and does not replace their geometric proofs. It only
shows that the finite decision framework of Chapter 2 applies equally to the second order,
thereby linking the two facts “second-order value 2” and “certificate support finite”.

4.4  Interface Position with the Five Constraint Classes of Paper
   E

The five constraint classes of Paper E are respectively: single-tube volume, point mul-
tiplicity, Szemerédi–Trotter-type incidence, subadditivity of unions, and multiplicity-
spectrum consistency. HE requires unfolding these five classes at fixed order and fixed
counting vector into a finite matrix.  This unfolding has not been completed in this
paper; only the decision theorem after the unfolding is given. The unfolding has three
difficulties:  first, some constraints contain powers of δ and constants, which require
unified dimensional analysis and linearization of the exponent e as a variable; second,
the multiplicity-spectrum variables are histograms whose dimension grows with the order
m but is finite at fixed order; third, the geometric decompositions of hairbrushes and
bushes produce auxiliary and slack variables, whose dual prices must be determined term
by term.


                                      18

<!-- page 19 -->

   These three difficulties all belong to the A1 matrix-representation task, not the A3
decision-format problem. Once A1 is complete, Theorems 2.1 through 2.4 automatically
give the support compression, finite disjunction, r-variable reduction, and exact rational
decision bound for G-9. If A1 cannot be completed for the moment, one may first guess
a candidate support T and directly write yT; this belongs to the A5 concrete-certificate
task. As long as yT satisfies ATTyT ≥c and bT ·yT ≤3, G-9 is closed immediately, without
first completing A1.  This paper separates the two paths, and the reader may choose
which to do first.


5  Machine-Check Readings

This chapter reports the coverage and readings of three new machine-check paths. All
three scripts depend only on the Python standard library, use exact rational numbers via
Fraction, and do not use floating-point optimizers. The three paths cover 705 instances
in total, with zero failures; two deterministic sharpness examples are listed separately.
The SHA-256 hashes of all scripts and JSON files are locked in Appendix C.

5.1  Path One: Hypergraph Exact Values, Non-Regular Sand-
     wich, and Weighted Three-Point Closed Form
x_check_e.py checks five kinds of objects: 45 complete r-subset instances, 10 cycles Cn
(n = 3 to 12), 4 hypercubes Qd (d = 2 to 5), 5 complete 3-uniform hypergraphs (n = 4
to 8), 96 random irregular r-uniform hypergraphs, 240 weighted three-point models, and
120 third-order constrained weighted three-point models. The total number of instances
is 520.  All uniform primal solutions, uniform dual solutions, sandwich identities, and
weighted closed forms pass, with zero failures.

                     Table 5.1: Readings summary of x_check_e.py

 Item                        Instances       Failures      Key reading
 Complete r-subset          45            0               All agree with v = n/r
  Cycle Cn                  10            0             v = n/2, all degrees 2
 Hypercube Qd             4             0             v = 2d−1
 Complete 3-uniform
                           5             0             v = n/3
  hypergraph
  Irregular hypergraph
                           96            0            n/r ≤τ ∗≤(davg/dmin)(n/r)
  sandwich
 Weighted three-point
                           240           0             Closed form max{a, b, c, (a + b + c)/2}
  second order
 Weighted three-point
                           120           0             Value max{a, b, c}
  third order


5.2  Path Two: Integer Gap

x_check_f.py verifies all 45 pairs (n, r) with n from 2 to 10 under two scales: the budget-
one original model and the budget-(r −1) scaled model. Each pair checks the fractional
value, binary value, gap formula, and uniform feasibility. The largest scaled gap occurs
at n = 10, r = 3, and is 14/3; the largest original-model gap occurs at n = 10, r = 2, and
is 4. All 45 pairs pass, with zero failures. Table 5.2 excerpts the key values for n = 10.





                                      19

<!-- page 20 -->

                  Table 5.2: Excerpt of x_check_f.py readings, n = 10

  r             Original gap n/r −1               Scaled gap (r −1)(n −r)/r
  2           4                               4
  3           7/3                             14/3
  4           3/2                             9/2
  5           1                               4
  6           2/3                             10/3
  7           3/7                             18/7
  8           1/4                             7/4
  9           1/9                             8/9
  10          0                               0


5.3  Path Three: G-9 Finite Decision and Support Sharpness

x_check_g.py performs two kinds of checks.  The first kind randomly generates 140
small-scale finite LPs and compares the two propositions “primal optimum v ≤3” and
“there exists a support T, |T| ≤rank(A), such that the restricted dual problem is feasible
with value at most 3”; the restricted dual problem is solved exactly pair by pair, with
zero failures. The second kind checks the two deterministic sharpness examples: the
identity-matrix model gives value 2, primal and dual support both 2, rank 2; the segment
model gives value 10, minimum support 2, rank 2, optimal solution (3/5, 2/5) with both
coordinates strictly positive. Both examples pass.
   The item-by-item comparison is as follows, with columns “item, quantity or reading,
failures”: random G-9 decision equivalence, 140 instances, 0 failures; identity-matrix
sharpness example, value 2, minimum support 2, rank 2, 0 failures; segment sharpness
example, value 10, minimum support 2, rank 2, 0 failures.

5.4  Machine-Check Boundaries

The three machine-check paths cover 705 random or enumerated instances, plus two
deterministic sharpness examples. They verify consistency of the formulas and the finite
decision within the sample and do not replace the universal proofs of the theorems. The
dimensions of the random instances are restricted to n ≤10, m ≤4, and matrix entries
and weights to a small integer range; larger-scale counterexamples cannot be excluded. If
a counterexample is found in the future, first check whether the theorem hypotheses hold:
regularity, dmin ≥1, r ≥2, primal feasibility and boundedness, and HE holding. Only
when the hypotheses hold and the conclusion fails does it constitute a counterexample to
the theorems of this paper.
   The O/P interface numerical value 2 and the constant-window ratio 7π3/(2µ) are not
recomputed in these three paths, because the O/P constants come from spherical-zone
volume and angle integrals and are not finite combinatorial enumeration. Their check
method is a verbatim citation of the constant expressions and algebraic ratio compu-
tation carried in O/P; the ratio identity has been simplified directly in the main text.
This boundary guarantees that the machine check claims only the finite combinatorial
instances it actually examined, and does not disguise external geometric analysis as finite
enumeration.





                                      20

<!-- page 21 -->

6  Conclusion and Residual Boundaries

This paper shifts the center of Paper X from “survey of general LP structure” to “finite
decision for G-9 and the exact ceilings at general order”. Chapter 2 proves, under the
matrix-representation hypothesis HE, the support compression, finite disjunction, explicit
r-variable reduction, and exact rational decision for G-9, and gives a rank-two sharpness
example showing that the support bound r cannot be generally improved. Chapter 3
proves the regular uniform hypergraph value n/r, the non-regular sandwich bound, the
order gap n/(r(r + 1)), the full-weight three-point closed form, the second-order value 2
and third-order threshold 1, and the integer gap (r −1)(n −r)/r. Chapter 4 writes the
O/P second-order certified value 2 as a finite bookkeeping value and gives the constant-
window ratio (7/2)π3/µ. Chapter 5 reports three machine-check paths with 705 instances
and zero failures.
   The main theorems of this paper number thirteen, all positive conclusions: five G-9
finite-decision and sharpness theorems, six general-order exact-ceiling and integer-gap
theorems, and two O/P interface theorems.  Beyond these, the support-compression
lemma, the strong-duality lemma, Corollary 3.2, and the Farkas proof in Appendix A are
tools and are not counted again among the main theorems. This counting avoids padding
with textbook conclusions, so that each of the thirteen main theorems corresponds to a
new decision format, exact value, gap, or interface.

6.1  Residual Boundaries
X-1 is the matrix-representation boundary HE. This paper has not unfolded the five δ-
constraints of Paper E uniformly into a fixed matrix PE. If HE is unproved, the hypotheses
of the finite-decision theorem for G-9 fail, and G-9 remains Proposed. This is the most
important unclosed boundary of this paper and the first priority of subsequent work.
   X-2 is the concrete-certificate boundary A5. Even if HE holds, Theorem 2.2 gives
only the finite search format, not a concrete support set T or a concrete yT.  Directly
writing a certificate satisfying bT · yT ≤3 would still close G-9 unconditionally; this path
does not require completing HE first, but it requires guessing the support and verifying
it. This paper does not claim to have completed A5.
   X-3 is the constant-layer boundary. The O-paper constant windows 16/(63π2)µ and
8π/9, and the ratio (7/2)π3/µ, belong to the secondary constant layer, not to the right-
hand vector of a coefficient-free LP. This paper only performs the algebraic ratio check
and does not stuff them into the matrix of PO or PE. The G-9 threshold 3 is an exponent-
layer threshold and is not mixed with the constant-window endpoints.
   X-4 is the scaling-scale boundary. The 0-1 optimum of the budget-one Pn,r is 1, and
the 0-1 optimum of the budget-(r −1) Qn,r is r −1. The integer gaps of both scales grow
linearly and unbounded with n, but the formulas differ. The budget must be stated when
citing; r −1 must not be applied directly to Pn,r.
   X-5 is the non-regular hypergraph tight-value boundary. Theorem 3.2 gives only the
sandwich between n/r and m/dmin; the exact fractional matching value of a non-regular
hypergraph generally has no closed form and requires an LP solve. This paper does not
claim that the non-regular case admits a closed-form solution.
   X-6 is the weighted general-hypergraph boundary. The full-weight closed form of
Theorem 3.4 applies only to the three-point complete second-order hypergraph; the
complete r-subset model with general n and general weights ai requires fractional vertex
cover and usually has no closed form. This paper gives only the n-point equal-weight and


                                      21

<!-- page 22 -->

three-point full-weight exact solutions.
   X-7 is the machine-check sample boundary. The three paths have 705 instances with
zero failures, but the sample dimensions and coefficient range are limited and do not
constitute a universal proof. The proofs of the main theorems are independent of the
machine check; the machine check serves only as a consistency lock, with hashes locked
in Appendix C.

6.2  Conclusion
The finite decision format for G-9 has been written out: under HE it is equivalent to
a feasibility disjunction over at most C(m, r) r-variable inequality systems, and under
integer data it can be decided in finitely many steps by exact rational arithmetic. The
support bound r is sharp and cannot be generally lowered to r −1. The general-order
exact ceiling is jointly characterized by the regular hypergraph value n/r, the non-regular
sandwich bound, the order gap n/(r(r + 1)), the weighted three-point closed form, and
the integer gap (r−1)(n−r)/r. The O/P second-order certified value 2 and the constant-
window ratio (7/2)π3/µ are positioned respectively in the LP language and the constant
layer.  The unclosed HE, A5, and general weighted hypergraph closed forms are all
registered in the residual boundaries and are not mixed into the proved conclusions.
   The recomputable materials, readings ledger, and hashes of this paper are collected
in Appendix O: every row of Table O.1 corresponds to one numbered statement above,
and Table O.2 gives the first twelve SHA-256 digits of the two files. Claims not entering
the tables are outside the recomputation scope and do not rely on recomputation results.


Ledger and Consistency Check

The ledger is listed in order of appearance: first the main-text chapters, then the num-
bered statements in the appendices. A tag takes one of the three values Proved, Measured,
Programme. The number of rows in Table 1 equals the number of numbered theorems,
propositions, lemmas, corollaries, systems, observations, rules, and readings in the main
text and appendices; any statement present in the ledger but absent from the text, or
present in the text but absent from the ledger, is regarded as a defect.





                                      22

<!-- page 23 -->

                                  Table 1. Ledger


No.           Statement             Tag         Section            Scope note
                                                   Support-
            X(P) nonempty, v(P)
Lemma 2.1                           Proved      compression         Existence; no constructivity or
                    finite, r = rank(A)
                                          lemma              uniqueness.
                                                   Support-
             Under HE, G-9 givesTheorem 2.1                          Proved      compressed G-9     Existence; no constructivity or
              y ∈D(PE), bE · y ≤3                                                form                uniqueness.
             Under HE, G-9 iff                                                          Finite-decision
Theorem 2.2    finite disjunction ΦE     Proved                      Two-way equivalence; one direction                                                      equivalence
                holds                                                               insufficient.
               Fixed T,
                                                          Finite-decision
Theorem 2.3    |T| = k ≤min(m, n),     Proved                      Two-way equivalence; one direction
                                                      equivalence
              system in k variables                                             insufficient.
                                                    Rational
                Integer A, b, c, entries                   decision,
Theorem 2.4                          Proved                           Existence; no constructivity or
             bounded by H                      denominator
                                                                          uniqueness.
                                               bounds
              Rank-2 system: primal
                                                   Sharpness of
Theorem 2.5   and dual support both   Proved                           Existence; no constructivity or
                                                   support bound
              2                                                         uniqueness.
                                                  Regular
               r-uniform d-regular
Theorem 3.1                          Proved      hypergraph exact   Conditional; outside premises it does not
               hypergraph, n vertices
                                                      value                apply.
              Complete r-subset,                  Regular
Corollary 3.2   degree                 Proved      hypergraph exact   Branch under Theorem 3.1 hypotheses.
              d = C(n −1, r −1)                    value
               r-uniform H, m = |E|,                Non-regular
Theorem 3.2                          Proved                           Conditional; outside premises it does not
               dv ≥1                             sandwich bound
                                                                             apply.
               Fix n ≥3,                         Order descent
Theorem 3.3                          Proved                       Branch under order-gap hypotheses.
                 vn,r = v(Pn,r) = n/r               and order gap
                                                    Three-point
Theorem 3.4   Weights a, b, c ≥0       Proved       full-weight closed    Conditional; outside premises it does not
                                                form                apply.
              Weights (2, 1, 1),
                                                Second order 2,
Theorem 3.5   uniform weights, third   Proved                           Conditional; outside premises it does not
                                                        third order 1
                order                                                        apply.
            n ≥r ≥2; binary                      Integer gap
Theorem 3.6                          Proved                       Branch under integer-gap hypotheses.
              optima 1 and r −1                  theorem
                                     O/P
             PO, PP finiteTheorem 4.1                          Proved      second-order       Branch under O/P restatement
                 representations; v = 2
                                                    restatement         hypotheses.
           L = 16µ/(63π2),                    Constant-window
Theorem 4.2                          Proved                       Branch under constant-window
           U = 8π/9                            dual reading
                                                                         hypotheses.
          A ∈Rm×n, b ∈Rm,                  Farkas lemma,
Lemma A.1                           Proved                           Existence; no constructivity or
              two alternatives                       strong duality
                                                                          uniqueness.
Theorem     X(P) nonempty, v(P)                Farkas lemma,
                                     Proved                           Conditional; outside premises it does not
A.2               finite                                 strong duality
                                                                             apply.
                τ ∈R; D(A, b, c; τ)                   General
Theorem
                holds iff support T       Proved      threshold           Existence; no constructivity or
K.1
                  exists                             framework          uniqueness.
                                                  General
Theorem       Integer A, b, c, rank r,
                                     Proved      threshold           Conditional; outside premises it does not
K.2            entry bound H
                                                framework           apply.
             D(A, b, c; τ) iff support               General
Theorem
            T and rational yT       Proved      threshold         Two-way equivalence; one directionK.3
                  exist                              framework            insufficient.





                                    23

<!-- page 24 -->

                              Table 2. Consistency check


 Item             Method                     Pass criterion                                        Result
                         Full-text search of
  Terminology
                        paper-specific proper        Each proper name is assigned a meaning only at first   Pass
  consistency
                   names                          definition or in the appendix symbol table.
                      Extract the terminal tag of
 Tag completeness                             Each statement has exactly one family of tags.         Pass
                     each numbered statement
  Scope-line         Compare statement with
                                            Each statement has a preserved-meaning and          Pass
  completeness        the following scope line
                                                  misreading line.
                  Compare main-text
  Ledger coverage     statement count with Table   The two numbers are equal.                          Pass
                     1 rows
  Reference           Extract references to
                                               Every reference resolves to a corresponding entry.      Pass
  reachability        numbered items in the text
  Forbidden           Search theorem-like
                                                 Zero hits.                                          Pass
  phrasing            statements without tags


                            Table 3. Recomputable materials


  File                            Content                                   First twelve digits of SHA-256
  recheck-QSY.py                 Recomputation script of this paper      b9dde9f856fb
  readings-QSY.csv               Readings ledger of this paper           00580acfd5f4

   Table 1 has 20 rows: 20 proved, 0 measured, 0 programme. The six checks of Table
2 were run item by item on the final file; the result column records only pass or fail, not
a degree. The two files of Table 3 are submitted with the paper, use only the standard
library, and pass when the final line outputs ALL PASS.


Falsification and Correction Record

Each line of this record lists one original idea, the mode of refutation, and the asset
destination. Only ideas actually overturned or narrowed are registered; conclusions that
hold are not listed here.
   None.


Remark. The translation of this article was done by Deepseek, and the mathematical
modeling and the literature review of this article were assisted by Deepseek. Please visit
https://github.com/cangzeng/agent-math-ledger,
https://github.com/cangzeng/agent-physics-ledger,
https://github.com/cangzeng/falsification-ledger,
https://github.com/cangzeng/judgment-factory to find more open questions.
Comments and discussion are welcome!


References

 [1] G. Farkas. Theorie der einfachen Ungleichungen. Journal für die reine und
    angewandte Mathematik, 124: 1–27, 1902.

 [2] G. B. Dantzig. Linear Programming and Extensions. Princeton University Press,
     Princeton, 1963.


                                      24

<!-- page 25 -->

 [3] D. Gale. The Theory of Linear Economic Models. McGraw-Hill, New York, 1960.

 [4] A. Schrijver. Theory of Linear and Integer Programming. Wiley, Chichester, 1986.

 [5] L. Lovász. Combinatorial Problems and Exercises. North-Holland, Amsterdam,
     1979.

 [6] J. Hadamard. Résolution d’une question relative aux déterminants. Bulletin des
     Sciences Mathématiques, 17: 240–246, 1893.

 [7] T. H. Wolff. An improved bound for Kakeya type maximal functions. Revista
    Matemática Iberoamericana, 11: 651–674, 1995.

 [8] The Ladder of Truncation Series. Paper E: Wolff Bookkeeping, Fixed-Order
    Scheme Classes, and Layered Supremum. Local preprint, 2026.

 [9] The Ladder of Truncation Series. Paper O: Second-Order Cauchy–Schwarz
    Bookkeeping and Constant Window for the Four-Dimensional Kakeya Problem.
    Local preprint, 2026.

[10] The Ladder of Truncation Series. Paper P: Markov Chain Aggregation and the
    Grouped Weighted Second-Order Certified Value. Local preprint, 2026.

[11] The Ladder of Truncation Series. Papers S and W: Third-Order Expansion and
    Residual Spectral Sequence. Local preprint, 2026.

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

[17] Zhou Changzheng and Zhou Ziqing. The Ladder of Truncation F:
    Meta-Truncation—The Non-Self-Bootstrapping of the Rule Ladder and the
    Three-Layer Rigid Architecture. Zenodo, 2026.
    https://doi.org/10.5281/zenodo.23182796.

                                      25

<!-- page 26 -->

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

[29] Zhou Changzheng and Zhou Ziqing. The Ladder of Truncation N: Sign Criterion
     for Coalescence Spectral Effects—Spectral Decomposition Theorem for
    Flow-Consistent Coalescence of Reversible Chain Flows. Zenodo, 2026.
    https://doi.org/10.5281/zenodo.23257854.

                                      26

<!-- page 27 -->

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

[40] Zhou Changzheng and Zhou Ziqing. The Ladder of Truncation W: Filtered Spectral
    Sequences, Mapping Cones, Higher Differentials, and Residual Homology at
    Multi-Truncation Points. Zenodo, 2026.
    https://doi.org/10.5281/zenodo.25822131.





                                      27

<!-- page 28 -->

Appendix A.  Self-Contained Proof  of the Farkas
Lemma and Strong Duality

This appendix gives the self-contained proof of the strong-duality part of Lemma 2.1.
The proof has two steps: first prove the Farkas feasibility lemma in standard form, then
use it to derive strong duality for the finite LP. The entire argument uses only finite-
dimensional real linear algebra and separation of closed convex cones, and introduces no
infinite-dimensional tools.
   A.1 Farkas lemma in standard form.

Lemma .1 (Farkas feasibility lemma). For any A ∈Rm×n and b ∈Rm, exactly one of
the following two alternatives holds: first, there exists x ≥0 with Ax ≤b; second, there
exists y ≥0 with ATy ≥0 and b · y < 0.

Proof.  If the first alternative holds, take x ≥0 satisfying Ax ≤b, and then take y ≥0
satisfying ATy ≥0. From x ≥0 and ATy ≥0 we have x · ATy ≥0, that is, (Ax) · y ≥0.
From Ax ≤b and y ≥0 we have (Ax)·y ≤b·y. Hence b·y ≥0, so the second alternative
cannot hold; the two are incompatible.
  We now prove that if the first alternative fails, the second holds. Consider the finitely
generated cone K = {Ax + u  : x ≥0, u ≥0}. A finitely generated cone is a closed
convex cone. The first alternative is equivalent to b ∈K, because Ax ≤b is equivalent to
b −Ax = u ≥0. If b /∈K, a hyperplane strictly separates b from the closed convex cone
K: there exists a vector y such that y·z ≥0 for every z ∈K and y·b < 0. Taking z to be
the j-th column of A, the j-th component of ATy is y · Aej ≥0, hence ATy ≥0. Taking
z to be the standard basis vector ei, we get yi ≥0. Thus y ≥0, ATy ≥0, b · y < 0, and
the second alternative holds.

Status: Proved.  Meaning preserved:  existence of the stated object under the given
hypotheses; existence itself carries no constructivity or uniqueness.  Easily misread as:
explicit construction, computability, or uniqueness.
   A.2 Projection proof of separation of a closed convex cone.  Let C be a
nonempty closed convex cone and b /∈C. Let c0 be the point of C closest to b. Since C is
closed and the distance function is bounded below, the closest point exists; by convexity
of C it is unique. The projection inequality gives (b −c0) · (z −c0) ≤0 for every z ∈C.
Taking z = 0 gives (b −c0) · c0 ≥0. Taking z = λc0 for λ > 0, since C is a cone, λc0 ∈C,
and substitution gives (b −c0) · ((λ −1)c0) ≤0.  For λ > 1, dividing by λ −1 gives
(b −c0) · c0 ≤0, which together with the preceding relation yields (b −c0) · c0 = 0.
   Set y = c0 −b. Rearranging the projection inequality gives y · (z −c0) ≥0; together
with y · c0 = 0 this gives y · z ≥0 for every z ∈C. Also y · b = (c0 −b) · b = c0 · b −∥b∥2.
From y · c0 = 0 we have c0 · (c0 −b) = 0, that is, c0 · b = ∥c0∥2.  Substitution gives
y · b = ∥c0∥2 −∥b∥2 < 0. The strict inequality comes from c0̸ = b and the fact that c0
is the closest point. Thus y satisfies y · z ≥0 for every z ∈C and y · b < 0, and strict
separation holds.
   A.3 Threshold proof of strong duality.

Theorem .2 (Strong duality of a finite LP). Assume X(P) is nonempty and v(P) is a
finite real number. Then D(P) is nonempty, d(P) is a finite real number and attained,
and v(P) = d(P).



                                      28

<!-- page 29 -->

Proof. First prove weak duality.  For any x ∈X(P) and y ∈D(P), from x ≥0 and
ATy ≥c we have c·x ≤(ATy)·x = y ·Ax. From Ax ≤b and y ≥0 we have y ·Ax ≤b·y.
Hence c·x ≤b·y. Taking the supremum over x and the infimum over y gives v(P) ≤d(P).
  Now prove d(P) ≤v(P). Take any real number t > v(P). By the definition of v(P),
the system x ≥0, Ax ≤b, c · x ≥t is infeasible. Write the last inequality as −c · x ≤−t,
and apply Lemma .1 to the constraint matrix G formed by stacking the rows of A with
the row vector −c; this gives a vector y ≥0 and α ≥0 such that ATy −αc ≥0 and
b · y −αt < 0. If α = 0, then y ≥0, ATy ≥0, and b · y < 0; by the compatible direction
of Lemma .1, this contradicts X(P) nonempty. Hence α > 0. Set yt = y/α; then yt ≥0,
ATyt ≥c, so yt ∈D(P), and b · yt < t. Thus d(P) ≤b · yt < t for every t > v(P); letting
t descend to v(P) gives d(P) ≤v(P).
   Finally prove that d(P) is attained. The dual feasible set D(P) is a nonempty polyhe-
dron on which the objective b·y has lower bound v(P), and which, because y ≥0, contains
no line; hence an extreme point attains the infimum. Thus d(P) = min{b·y : y ∈D(P)}.
Together with weak duality this gives v(P) = d(P).

Status: Proved. Meaning preserved: a conditional statement; the conclusion holds only
within the stated premises and is not inherited once the premises fail. Easily misread as:
treating the premises as generally valid, or applying the result beyond their range.
  When Lemma .1 is invoked in the proof, the dimension of the vector y equals the
number of constraints, namely m + n. The last n components are denoted α, and the
first m components retain the name y.  Since the coefficient of the last constraint is
−c, the corresponding separation inequality is exactly ATy −αc ≥0. This step is fully
explicit; the reader can verify it term by term, with no need to assume any external
duality theorem.


Appendix B. Walkthrough of the G-9 Decision Format
and a Small Example

This appendix walks through the decision format of Theorems 2.2 and 2.3 on a small
matrix. This small example is not PE and does not represent a real four-dimensional
Kakeya bookkeeping; it only shows how to enumerate support sets, write the r-variable
system, and verify threshold 3.
   Take the three-point pairwise constraint model. The three rows of A are respectively
(1, 1, 0), (0, 1, 1), (1, 0, 1), with b = (1, 1, 1) and c = (2, 1, 1). The determinant of A is 2,
and the rank is r = 3. If the threshold is set to 3, one must decide whether there exists
y ≥0 satisfying ATy ≥(2, 1, 1) and b · y ≤3. Enumerate the support T = {1, 3}, the
first and third constraints. Write yT = (y1, y3); the three components of ATTyT are y1 +y3,
y1, y3, with conditions y1 + y3 ≥2, y1 ≥1, y3 ≥1, and objective y1 + y3 ≤3. Taking
y1 = 1, y3 = 1 satisfies all conditions, with objective 2 ≤3; hence this support passes the
decision and threshold 3 holds.
   This walkthrough corresponds to the Theorem 2.2 format of Table 1.1. If instead the
smaller threshold 1 is used, the requirement y1 + y3 ≤1 contradicts y1 ≥1, y3 ≥1, so
T = {1, 3} fails; enumerating the other support sets also fails, because the true optimum
of this model is 2, the minimum dual objective is 2, and no dual feasible solution has
objective at most 1. This comparison shows that the finite decision agrees with the true
optimum: when the threshold is at least 2 a support exists; when the threshold is below


                                      29

<!-- page 30 -->

2 all supports fail.
   Comparing threshold 3 with the true optimum 2, the decision format is a “threshold
feasibility” check rather than a computation of the exact optimum.  In practice there
are two modes. Mode one: given threshold 3, enumerate supports directly for a feasible
certificate; once found, G-9 is closed, without knowing the exact value of ELP. Mode
two: use bisection or a direct solve to find the minimum d(P), then compare with 3; this
requires a stronger solver but gives a more complete reading. Theorem 2.2 adopts mode
one, because G-9 only requires a threshold decision.
   The enumeration order of support sets can be optimized.  Prioritize low-cardinality
supports: first check whether |T| = 1 is feasible, then |T| = 2, and proceed to min(m, n).
If a certificate is found at low cardinality, stop early; if all low-cardinality sets fail, high-
cardinality sets may still pass. Among the five constraint classes of the actual Paper
E, many constraints arise from geometric decompositions and are linearly dependent or
nearly dependent on one another, so a low-cardinality support may already suffice. The
support-compression lemma shows that whatever the support cardinality, there is always
a certificate with support at most rank(A); but rank(A) may equal min(m, n), so the
worst case still requires enumeration up to the upper bound.


Appendix C. Machine-Check Files, Hashes, and Com-
plete Readings

This appendix lists the SHA-256 hashes of the three new machine-check scripts and their
corresponding JSON files, together with the top-level fields of the JSON. The hashes
are computed over the raw bytes of the files, by the script lock_readings.py. The
summary file x_readings.json records the six file hashes and the field failure_total,
which equals 0.
   Table C.1 locks the machine-check files as follows, one file per line, “file, SHA-256”:

  • x_check_e.py

     b6d3eae87e3b9ad5ed20350675459794f043aaa42ea01d5e8d615f69f905725d

  • x_check_e.json

     9d9e340d0763e24b64d66301b55d4b8053afa740f36b5b31742acf60d6b0a49c

  • x_check_f.py

     8d5c42e5d1223899a36e2e6b9f79fea146a1ff1a6a29ddf2e072863269019dff

  • x_check_f.json

     d9bb2b9665d63bc3002c676646497874d26067aa1494bb526da057febc84c8e0

  • x_check_g.py

     f7a04cb6c6d9b79592ceb2a7f228aa8eb8332421e009a15fe47ef3e18f37a78e

  • x_check_g.json

     6aca41fa3ae6eb39756feb444fb60dc56247e53ef89aa3cc05184b23f44dce00




                                      30

<!-- page 31 -->

                    Table C.2. Top-level readings of x_check_e.json

  Field                             Reading      Meaning
  complete_r_subset                 45          Number of complete r-subset instances
  cycles                            10          Number of cycle instances
  hypercubes                        4           Number of hypercube instances
  complete_3_uniform                5           Number of complete 3-uniform hypergraph instances
  irregular_certificate_trials      96          Number of irregular hypergraph instances
  weighted_k3                       240         Number of weighted three-point second-order instances
  weighted_k3_triple                120         Number of weighted three-point third-order instances
  failure_total                     0              Total number of failures


   The top-level readings of x_check_f.json, by item “field, reading, meaning”: trials:
45, all (n, r) with n from 2 to 10; max_scaled_gap: 14/3, largest scaled gap at n = 10,
r = 3; scaled_gap_formula: (r −1)(n −r)/r, the scaled gap formula; failure_total:
0, total number of failures.

                    Table C.4. Top-level readings of x_check_g.json

  Field                         Reading    Meaning
  trials                        140       Random G-9 decision-equivalence trials
  g9_decision_fail              0         Number of decision-equivalence failures
  sharp_identity_matrix.
                               2         Optimum value of the identity-matrix example
  value
  sharp_identity_matrix.
                               2         Minimum support
  minsupport
  sharp_identity_matrix.rank    2           Matrix rank
  sharp_segment.value           10        Optimum value of the segment example
  sharp_segment.minsupport      2         Minimum support
  sharp_segment.rank            2           Matrix rank
  failure_total                 0            Total number of failures


Appendix D. Complete Table of Exact Values of Com-
plete r-Subsets

This appendix gives the exact values n/r of all complete r-subset models for n from 2 to
10, arranged by row of n. “Not applicable” in the table means r > n. This table agrees
with Theorem 3.1, Corollary 3.2, and the 45 readings of x_check_e.py.

                  Table D.1. Complete r-subset exact values, n = 2 to 6


 n         r = 2          r = 3          r = 4          r = 5          r = 6
  2         1         N/A       N/A       N/A       N/A
  3         3/2           1         N/A       N/A       N/A
  4         2             4/3           1         N/A       N/A
  5         5/2           5/3           5/4           1         N/A
  6         3             2             3/2           6/5           1



                  Table D.2. Complete r-subset exact values, n = 7 to 10


 n         r = 2         r = 3         r = 4         r = 5         r = 6         r = 7         r = 8         r = 9         r = 10
  7        7/2          7/3          7/4          7/5          7/6          1         N/A       N/A       N/A
  8         4            8/3          2            8/5          4/3          8/7          1         N/A       N/A
  9        9/2          3            9/4          9/5          3/2          9/7          9/8          1         N/A
  10        5            10/3         5/2          2            5/3          10/7         5/4          10/9         1


   Each row of the table can be checked directly with the primal uniform solution xi =
1/r and the dual uniform solution yS = 1/C(n −1, r −1). The gaps between adjacent

                                      31

<!-- page 32 -->

columns are given by Theorem 3.3 as n/(r(r + 1)); for n = 10 they are successively
5/3, 5/6, 5/10, 5/15, 5/21, 5/28, 5/36, 5/45, 5/90. All values agree with the output of
x_check_e.py, with maximum deviation 0.


Appendix E. Theorem Dependencies,  Status, and
Boundary Comparison

Table E.1 lists the direct dependencies and evidence status of the thirteen main theorems.
Dependencies list only theorems or lemmas invoked directly, not definitions or elementary
algebra. All dependency edges point to entries with smaller numbers or to Lemmas 2.1,
A.1, A.2, so there are no cycles.

                    Table E.1. Main-theorem dependencies and status


 Theorem        Direct dependency           Condition      Evidence status
 Theorem 2.1   Lemma 2.1            HE            Proved
 Theorem 2.2    Theorem 2.1           HE            Proved
 Theorem 2.3    Theorem 2.2           HE            Proved
 Theorem 2.4    Theorem 2.3 and Cramer   HE            Proved
                   Explicit identity-matrix
 Theorem 2.5                            None          Proved and Measured
                   solution
                Double counting and weak
 Theorem 3.1                            None          Proved and Measured
                   duality
                Uniform primal and
 Theorem 3.2                            None          Proved and Measured
                minimum-degree dual
 Theorem 3.3     Special case of Theorem 3.1   None          Proved and Measured
 Theorem 3.4    Vertex enumeration         None          Proved and Measured
               Theorem 3.4 and
 Theorem 3.5                            None          Proved and Measured
                   third-order vertices
                Uniform certificates and
 Theorem 3.6                            None          Proved and Measured
                  binary counting
                  External theorems of        As carried in
 Theorem 4.1                                             Imported
                 Papers O and P          O/P
                                      As carried in
 Theorem 4.2    O-paper constant values                     Imported and arithmetically checked
                                          Paper O


                       Table E.2. Boundary and status comparison


  Object               Layer                 Status          Handled in this paper
 HE matrix          Paper E geometric                                          Proposed       No
  representation        bookkeeping layer
                         Finite LP layer       Proved
 G-9 finite decision     after matrix           conditional on    Yes
                         representation     HE
 G-9 concrete         Paper E concrete
                                          Proposed       No
  certificate A5         matrix layer
  Svol volume          Geometric volume                                          Proposed       No
 extremum              layer
  Regular hypergraph   Combinatorial
                                          Proved          Yes
  value n/r           model layer
  Non-regular
                       Combinatorial
  hypergraph                              Proved          Yes
                     model layer
  sandwich
                       Combinatorial
  Integer gap                              Proved          Yes
                     model layer
 O/P second-order     Geometric analysis
                                          Imported         Translation
  value 2                 layer
 Constant-window     Secondary constant   Imported and
                                                          Yes
  ratio                   layer                  arithmetic


   Table E.2 shows the boundary division of this paper:  all conclusions at the finite


                                      32

<!-- page 33 -->

combinatorial model layer are Proved; HE and the concrete certificate A5, which depend
on the concrete unfolding of the five Paper E constraint classes, are Proposed; all O/P
geometric-analysis conclusions are Imported; the volume-layer Svol remains Proposed and
is not handled here. This division lets the reader determine clearly which conclusion can
be cited independently and which must wait for external completion.


Appendix F. Re-Run Instructions and Closing Re-
mark

To re-run the paper, execute the three Python scripts in the working directory X_src in
order: x_check_e.py, x_check_f.py, x_check_g.py, and then run lock_readings.py.
The three scripts depend only on the Python standard library modules fractions,
itertools, random, json, hashlib, os, and on no third-party numerical library. Each
run writes its results to the JSON file of the same name; lock_readings.py then re-
computes the SHA-256 of the six files, produces x_readings.json, and prints the hash
table.
   The random seeds are respectively 20261233, 20261233, 20261234.  x_check_e.py
covers 520 instances, x_check_f.py 45, and x_check_g.py 140, totaling 705.  If a re-
run gives different readings,  first check the Python version and the Fraction string
representation, then whether the scripts were manually altered; if only the mathematical
conclusions are being checked, one may compare the JSON top-level fields directly with
the tables of Appendix C.
   The closing remark is one sentence: under HE, G-9 has been reduced to a finite
disjunctive decision, and the general-order exact ceilings and sharpness have been written
as thirteen positive theorems; the unclosed HE, A5, and volume-layer boundaries are
registered as they are and are not mixed into the proved conclusions.


Appendix G. Matrix-Representation Checklist for the
Five G-9 Constraint Classes

This appendix gives the construction checklist for unfolding the five Paper E constraint
classes into the fixed finite matrix PE.  The checklist is not a matrix-representation
proof and does not claim that the five constraint classes have already been written as
a numerical matrix;  it lists variables, constraint templates, dual variables, and main
obstacles item by item, for use by the A1 task.  Items whose coefficients cannot be
determined directly from the existing text are marked pending, with no guessed numerical
values filled in.
   G.1 Variable checklist. The first group of variables is the single-tube volume credit:
for each tube T, set xT ≥0, representing the volume-credit weight contributed by that
tube. The second group is point incidence credit: for each high-multiplicity point p, set
xp ≥0. The third group is hairbrush credit: for each tube-point or tube-cluster structure
H, set xH ≥0. The fourth group is bush core credit: for each high-multiplicity core B, set
xB ≥0. The fifth group is multiplicity-spectrum variables: for each multiplicity bucket
k, set xk ≥0, representing the bucket weight of the multiplicity histogram. The sixth
group is point-tube incidence indicator slack variable: for each pair (p, T), set sp,T ≥0,


                                      33

<!-- page 34 -->

used to linearize the indicator relation. The seventh group is the objective variable e,
representing the certified exponent, allowed to be a real number.
   The total number of variables is finite at fixed order m and fixed counting vector:
the tube count is given by the components of the counting vector c, the point count
and high-multiplicity point count are given by the counting vector, the hairbrush and
bush structures are given by tube pairs and high-multiplicity point combinations, and the
number of multiplicity buckets is fixed at m. Thus the variables form a finite-dimensional
vector x = (xT, xp, xH, xB, xk, sp,T, e). In the matrix representation, e is also treated as a
variable, or else e is first fixed in the primal problem and feasibility is then decided.
   G.2 Five constraint templates. The single-tube volume constraint template is:
for each tube T, xT and the single-tube volume constant and δ-power satisfy a linear
inequality αTxT −βTe ≤γT. Here αT, βT, γT come from the single-tube volume formula
and the exponent-coordinate conversion; if the single-tube volume is cTδ3, then γT con-
tains log cT or becomes a fixed constant in the exponent coordinate. The dual variable is
denoted yT, the shadow price of the single-tube constraint.
   The point-multiplicity constraint template is: for each high-multiplicity point p, xp,
the number of tubes through p, and the maximum multiplicity satisfy a linear inequality
PT∋p sp,T −xp ≤dp. Here dp is given by the point-multiplicity upper bound and the
counting vector; sp,T  is the indicator slack, allowing the total incidence credit not to
exceed the number of incident tubes. The dual variable is denoted yp.
   The Szemerédi–Trotter-type incidence constraint template is: for the total number of
tube-point incidences and tube pairs, the linearized inequality is Pp,T sp,T −CST xpair ≤0,
where CST is determined by the exponent of the Szemerédi–Trotter main term and the
counting vector. If the main term contains a fractional power, the power is absorbed into
the coefficient CST at the fixed counting vector, which remains a fixed real number. The
dual variable is denoted yassoc.
   The union subadditivity constraint template is: divide the union into patches; the
volume credit of each patch does not exceed the sum of single-tube or bush credits, with
linear inequality Ppatch xpatch −PT∈patch xT −PB∈patch xB ≤0.  The dual variable is
denoted yunion, the marginal price of the union decomposition.
   The multiplicity-spectrum consistency constraint template is: the bucket weight xk
of each multiplicity bucket and the corresponding histogram count and total incidence
number satisfy a linear equality or inequality Pbucket k xk−Pp xp = 0, together with bucket
monotonicity xk ≤xk−1. The dual variable is denoted yspec, the price of multiplicity-
spectrum consistency. The right-hand constants and coefficients of the five constraint
classes must be given term by term by the Paper E formulas; this appendix writes only
the templates and does not fill pending values.





                                      34

<!-- page 35 -->

  Table G.1. Matrix-representation obstacles and dual variables of the five constraint classes


  Constraint      Primal         Dual
                                          Main obstacle                                     Status
  class              variables         variable
  Single-tube                                                                                 Template
                xT             yT             Exponentiation of the δ3 coefficient and constant volume                                                                                                              listed
                                                   normalization
  Point                                                                                      Template
                   xp, sp,T          yp             Tightness of the indicator slack and multiplicity  multiplicity                                                                                                         listed
                                               upper bound
  Szemerédi–
                                                                                            Template
  Trotter           sp,T , xpair        yassoc           Linearization of fractional powers at fixed                                                                                                                        listed
  incidence                                        counting vector
 Union                                                                                     Template
                    xpatch, xT , xB    yunion           Finite enumeration of patch decomposition and  subadditivity                                                                                                        listed
                                                    overlap discount
  Multiplicity-
                                                                                            Template
 spectrum        xk, xp            yspec          Histogram bucket boundaries and bucket count at                                                                                                                        listed
  consistency                                           fixed order m
  Objective                                                                                         Values
                  e       —             e must be fixed or bisected when it enters the
  exponent                                                                                     pending
                                                            coefficients


   The “status” column of Table G.1 distinguishes “template listed” from “values pend-
ing”: template listed means the algebraic form can be written; values pending means
the Paper E text gives only the inequality class and constant symbols, with no directly
substitutable numerical matrix. To turn the templates into the PE of Theorem 2.2, every
row’s coefficients and constants must be completed, and the five constraint classes must
be verified to be genuinely linear at fixed order m and fixed counting vector. Once this
step is complete, HE holds and Theorems 2.1 through 2.4 apply automatically.
   G.4 Correspondence between dual variables and the G-9 certificate.  In
the dual of the five constraint classes, the G-9 certificate y consists of five groups of
dual variables: yT corresponds to the single-tube constraints, yp to the point-multiplicity
constraints, yassoc to the Szemerédi–Trotter incidence constraints, yunion to the union
subadditivity constraints, and yspec to the multiplicity-spectrum consistency constraints.
The G-9 condition b · y ≤3 is that these five groups, weighted by their respective right-
hand constants, sum to at most 3. Theorem 2.1 shows that if any such y exists, there is a
y∗positive on at most r constraints. Hence among the five groups at most r components
need to be nonzero; the rest may be set to zero.
   This correspondence gives the search strategy for the A5 concrete certificate:  first
select a few candidate constraints from each of the five dual groups so that the total
support does not exceed r; then solve the r-variable inequality system ATTyT ≥c on
the selected constraints; finally check bT · yT ≤3.  If a solution exists, a G-9 certificate
is obtained directly;  if all low-support candidates fail, increase the support cardinality
step by step to r. This strategy does not require knowing the exact value of ELP first,
nor solving a full large-scale LP; it only needs the candidate unfolding of the matrix
AE, bE, cE. While A1 is incomplete, one may first guess the support and coefficient signs
and then verify the constraints; this path runs in parallel with A1 and does not block it.


Appendix H. Supplemental Proof Details: Signs, Ter-
mination, and Double Counting

H.1 Signs of y and α in the Farkas proof. In the threshold proof of Theorem .2,
the system is x ≥0, Ax ≤b, −c · x ≤−t. Write it in standard form Gx ≤h, where the
first m rows of G are A and the last row is −c, and the first m entries of h are b and


                                      35

<!-- page 36 -->

the last entry is −t. The second direction of Lemma .1 gives a vector (y, α) ≥0 with
GT(y, α) ≥0 and h · (y, α) < 0. Here GT(y, α) = ATy −αc and h · (y, α) = b · y −αt.
If α = 0, then ATy ≥0 and b · y < 0, contradicting X(P) nonempty (take a feasible
x: 0 ≤x · ATy = (Ax) · y ≤b · y < 0). Hence α > 0; dividing by α gives yt = y/α,
dual feasible, with b · yt < t. These signs have been checked in the machine check and in
hand-computed examples.
   H.2 Termination of the support-descent algorithm. Each step of the support-
descent algorithm chooses a nonzero z satisfying supp(z) ⊆S and ATz = 0. Because
{Ai : i ∈S} is linearly dependent, such a z exists. Objective optimality forces b · z = 0;
otherwise choose the sign of ε so that b · y∗+ ε b · z < b · y∗, contradicting the minimality
of b · y∗= d(P). Along this direction, the active parts of all dual constraints change by
εATz = 0, and the slack parts by ε(ATz)j = 0, so ATy ≥c still holds; the nonnegativity
constraints are kept for i ∈S by taking ε small enough, until the first positive coordinate
reaches zero.  That coordinate leaves the support, and the support cardinality drops
strictly by one. The algorithm terminates after at most the initial support cardinality
minus r steps. If at some step no nonzero z is found, the support row vectors are linearly
independent, the support size is at most r, and the algorithm stops. Hence termination
does not depend on numerical precision; exact real or symbolic computation suffices.
   H.3 Double counting in the enumeration bound. The enumeration count of
Theorem 2.4 is written as Pmin(m,n)k=0   C(m, k)·C(n+k+1, k). The first factor is the number
of choices of the support set T; the second is the number of active-set choices in each ΦT,
selecting k active constraints from k nonnegative constraints, n covering inequalities, and
one objective budget inequality to determine a basic solution. The latter upper bound
is C(n + k + 1, k) and may include singular or infeasible combinations; the number of
effective bases is smaller. The bound is not an exact count but suffices to prove finiteness.
If the objective budget inequality is not involved in defining the extreme points, one may
replace it by C(n + k, k), with the conclusion unchanged. This paper retains the looser
bound so that the check of objective at most 3 is also included in the enumeration count.
   The denominator bound of each basic solution is given by the determinant of a k × k
integer matrix. Its entries come from a subblock of A, the identity matrix, and a subvector                                         √
of b, so the absolute value is at most H. The Hadamard bound gives | det | ≤(  k H)k.
Here neither the row count m nor the variable count n is used, only the support dimension
k of the basic solution, so the bound is tighter for sparse supports.  If k = 0, the empty
support corresponds to y = 0, the denominator is defined as 1, and one only checks c ≤0
separately.


Appendix I. Dual-Certificate Piecewise Table of the
Three-Point Weighted Model

Theorem 3.4 proves the optimum value by vertex enumeration.  This appendix gives
the corresponding dual-certificate piecewise table, so the reader can check weak duality
directly without vertex enumeration. The dual problem minimizes y1 + y2 + y3 subject to
y1 + y3 ≥a, y1 + y2 ≥b, y2 + y3 ≥c, y1, y2, y3 ≥0. The three dual constraints correspond
respectively to the coefficients of variables x1, x2, x3.





                                      36

<!-- page 37 -->

            Table I.1. Dual-certificate pieces of the three-point weighted model


                    Dual certificate
 Region                                        Objective       Corresponding primal vertex
                         (y1, y2, y3)
 a ≥b + c            (a −c, 0, c)              a            x = (1, 0, 0)
  b ≥a + c              (a, b −a, 0)                 b             x = (0, 1, 0)
  c ≥a + b              (0, b, c −b)                 c             x = (0, 0, 1)
  All triangle          ((a + b −c)/2, (b + c −
                                                 (a + b + c)/2   x = (1/2, 1/2, 1/2)
  inequalities hold     a)/2, (a + c −b)/2)
  Dividing line                              a =
                            (b, 0, c)                                  Unit and center tie
 a = b + c                                       (a + b + c)/2


   The five rows of Table I.1 can be checked term by term against the three dual con-
straints. In the first row, y1 + y3 = a, y1 + y2 = a −c ≥b, y2 + y3 = c, objective a; in
the second row, y1 + y3 = a, y1 + y2 = b, y2 + y3 = b −a ≥c, objective b; in the third
row, y1 + y3 = c −b ≥a, y1 + y2 = b, y2 + y3 = c, objective c; in the fourth row all three
constraints are equalities, objective (a + b + c)/2; the fifth row is the boundary form of
the fourth row at y2 = 0, coinciding with the first-row certificate.
   Table I.1 gives an explicit dual certificate for each region, with objective values equal
respectively to a, b, c, or (a + b + c)/2. By weak duality, the primal maximum does not
exceed the corresponding objective; the unit vertex or the center vertex gives the same
primal value, so the optimum equals that value. This dual proof is independent of the
vertex enumeration of Theorem 3.4 and serves as a cross-check. On a dividing line the
two formulas coincide, showing that the certificates on the two sides of the line transition
continuously.


Appendix J. Decision Complexity and Implementa-
tion Suggestions

This appendix compares the complexity and applicable scenarios of three G-9 decision
paths: direct enumeration, support enumeration, and numerical candidate. Let m be the
number of constraints, n the number of variables, and r = rank(A). Direct enumeration
of all active sets of n rows requires C(m+n, n) checks; support enumeration requires only
Pmin(m,n)  k=0   C(m, k) · C(n + k + 1, k) checks; the numerical candidate path first finds an ap-
proximate dual solution by an interior-point method or the simplex method, then locates
a candidate support by support compression, and finally verifies it with Theorem 2.3.
  When both m and n are small, a direct implementation of support enumeration
is the most reliable and needs no numerical parameters. When m is large and r  is
small, the cardinality upper bound r of support enumeration substantially reduces the
combinatorial count; one may first use random sampling or a greedy method to find
low-support candidates and then increase the cardinality step by step. When both m
and n are very large, full enumeration is infeasible:  use a numerical solver to find a
candidate certificate, then verify b · y ≤3 and ATy ≥c with exact rational arithmetic;
since certificate verification needs only matrix multiplication, its complexity is far below
that of solving, and it is suitable as the final safety gate.
   The decision path does not depend on the special nature of threshold 3. Any threshold
τ can use the same format: replace the budget inequality in ΦT by bT ·yT ≤τ, enumerate
the basic solutions, and check. Thus the finite decision framework of Chapter 2 also
applies to the O/P threshold problems, the recomputation of second-order certified val-
ues, and the sensitivity analysis of general finite bookkeeping. Threshold 3 is only the


                                      37

<!-- page 38 -->

registered value of G-9; the framework itself is a more general finite threshold decider.
   Three points must be noted in implementation. First, the enumeration of support sets
T starts from the empty set; if c has a positive component, the empty set fails directly
and may be skipped. Second, the basic-solution denominator bound uses k rather than
n, so smaller integer arithmetic suffices for low-support candidates. Third, if the matrix
entries are rational rather than integer, first clear denominators to obtain an integer
matrix, process it according to the denominator bound of Theorem 2.4, and finally divide
the objective by the clearing factor.  All three are implementation details and do not
change the mathematical content of the decision theorem.


Appendix K. Threshold Decision Framework

The main text of Chapter 2 takes threshold 3 as the main case because the registered
value of G-9 is 3. The decision framework itself applies to any real threshold τ. This
appendix makes the threshold parameter explicit and gives three direct corollaries stating
the monotonicity, jump points, and denominator bound of the threshold decision. These
three corollaries are parametric forms of Theorems 2.1 through 2.4 and introduce no new
tools in their proofs.
   Definition K.1 (Threshold decision problem). Given the finite matrix triple
(A, b, c), define the decision problem D(A, b, c; τ): does there exist y ≥0 with ATy ≥c
and b · y ≤τ? When τ = 3, D(AE, bE, cE; 3) is exactly the matrix-represented G-9
threshold decision.

Theorem .3 (Threshold monotonicity and support compression). For any τ ∈R,
if D(A, b, c; τ)  holds,  there  exists a support  set T  with |T| ≤rank(A) such that
D(AT, bT, cT; τ) holds.  If τ1 < τ2 and D(A, b, c; τ1) holds, then D(A, b, c; τ2) holds.  If
c̸ = 0, the set of feasible thresholds τ for D(A, b, c; τ) is the interval [d(P), ∞), where
d(P) is the dual optimum; if D(P) is nonempty, d(P) is finite and attained.

Proof. The support compression and the proof of Theorem 2.1 are verbally the same,
replacing the constant 3 by τ.  Monotonicity comes from the same feasible solution
satisfying the looser budget. The feasible threshold set is [d(P), ∞):  if τ < d(P), no
feasible y satisfies b · y ≤τ; if τ ≥d(P), take the dual optimum y∗attaining d(P), giving
b · y∗= d(P) ≤τ. Attainment of d(P) is guaranteed by strong duality when X(P) is
nonempty and the value is finite; its proof is in Appendix A.

Status: Proved.  Meaning preserved:  existence of the stated object under the given
hypotheses; existence itself carries no constructivity or uniqueness.  Easily misread as:
explicit construction, computability, or uniqueness.
   Theorem .3 identifies “whether threshold 3 is feasible” completely with “whether the
dual optimum is at most 3”. This identification looks direct, but it requires strong duality
and attainment of the optimum; if X(P) is empty or v(P) is unbounded, the dual problem
may be infeasible or unbounded, and the threshold decision remains meaningful but
cannot be described by the number d(P). Under HE, the primal feasible set of ELP is
given by the geometric decomposition, and both v(PE) and d(PE) are finite real numbers,
so the interval description of Theorem .3 applies.

Theorem .4 (Denominator bound at jump points). Let A, b, c be an integer matrix and
integer vectors, rank(A) = r, and H the maximum absolute value of entries of A, b, c.

                                      38

<!-- page 39 -->

If the lower endpoint d(P) of the threshold set [d(P), ∞) is finite, then d(P) is rational
and can be written p/q, with 1 ≤q ≤(√r H)r and |p| ≤(r + 1)H(√r H)r. Hence the
threshold decision at τ = 3 has only two cases: d(P) ≤3 or d(P) > 3; if d(P) > 3, then
d(P) −3 is at least 1/q ≥1/(√r H)r.

Proof. By strong duality, d(P) = b · y∗for some dual optimal extreme point y∗. By
support compression, one may take y∗with support cardinality k ≤r. On support T, y∗T
is some basic solution of ΦT, determined by k active linear equalities. Cramer’s rule gives
that each component denominator divides the determinant of a k × k integer matrix, so                      √the common denominator q ≤| det | ≤(  k H)k ≤(√r H)r. The denominator of the
objective bT · y∗T divides q, and the numerator has absolute value at most (r + 1)H · q,
because the objective has k + 1 terms, each at most H · q. Thus if d(P) −3 is nonzero,
its denominator is at most q, and its absolute value is at least 1/q ≥1/(√r H)r.

Status: Proved. Meaning preserved: a conditional statement; the conclusion holds only
within the stated premises and is not inherited once the premises fail. Easily misread as:
treating the premises as generally valid, or applying the result beyond their range.
   The numerical bound of Theorem .4 is loose, but it is a strict exact criterion:  if a
floating-point solver gives d(P) = 3 + 10−8 while (√r H)r < 108, this reading cannot be
a genuine positive gap and must be verified further with exact arithmetic. Conversely, if
exact rational arithmetic gives d(P) = 3 + 1/1000, then even with floating-point reading
error one may confirm that G-9 fails. This kind of “exact gap certificate” is more suitable
as a registration gate than a bare floating-point solve.

Theorem .5 (Finite disjunction of the threshold decision). For any τ, D(A, b, c; τ) holds
if and only if there exist a support set T and a rational vector yT satisfying: yT ≥0,
ATTyT ≥c, bT · yT ≤τ, and every component of yT has denominator dividing some k × k
submatrix determinant, with k = |T| ≤min(m, n). The decision on each T reduces to
the k-variable explicit inequality system of Theorem 2.3, with only the last row replaced
by bT · yT ≤τ.

Proof. The forward direction follows from support compression and basic-solution rep-
resentation. The reverse direction follows directly from the definition. The k-variable
inequality system is written term by term as in Theorem 2.3; the only difference is that
the budget constant changes from 3 to τ. The denominator divides the determinant by
Cramer’s rule.

Status: Proved. Meaning preserved: the stated two-way equivalence of the finite dis-
junction of the threshold decision; both directions hold on the stated class, and removing
either direction leaves only a one-way implication. Easily misread as: using one direction
alone as a sufficient condition.


Appendix L. Region Table and Numerical Check of
the Three-Point Weighted Model

This appendix lists the optimum values of the three-point model for several concrete
weights, to cross-check Theorem 3.4 and the dual certificates of Appendix I. All weights
are positive integers, and the computation uses only max{a, b, c, (a + b + c)/2}. The


                                      39

<!-- page 40 -->

dominant region is listed alongside, so one can check which unit vertex or center vertex
attains the optimum.

                     Table L.1. Three-point weighted model samples


  Weights
                 a + b + c       Half total     Max of a, b, c   Optimum     Dominant region
  (a, b, c)
  (1, 1, 1)          3             3/2            1              3/2           Center
  (2, 1, 1)          4             2              2              2            Boundary a = b + c
  (3, 1, 1)          5             5/2            3              3             Unit a
  (4, 1, 1)          6             3              4              4             Unit a
  (2, 2, 1)          5             5/2            2              5/2           Center
  (3, 2, 1)          6             3              3              3            Boundary a = b + c
  (4, 2, 1)          7             7/2            4              4             Unit a
  (4, 3, 1)          8             4              4              4            Boundary a = b + c and center
  (5, 2, 1)          8             4              5              5             Unit a
  (5, 3, 2)          10            5              5              5            Boundary a = b + c and center


   Each row of Table L.1 can be checked in two directions. Primal direction: take the
three unit vertices and the center vertex separately, compute the objective, and the largest
is the optimum. Dual direction: according to the piecewise certificates of Appendix I,
take the y of the corresponding region and check the three dual constraints and the
objective. The two directions give the same numbers, consistent with the 240 random-
weight readings of x_check_e.py.
   The rows (4, 3, 1) and (5, 3, 2) lie on the boundary a = b + c, where the unit vertex
and the center vertex are simultaneously optimal. This shows that the optimum-value
function is continuous on the boundary, but the optimal solution set jumps: from a
singleton optimum to a segment optimum.  This phenomenon is natural under strong
duality: the dimensions of the primal optimal face and the dual optimal face both rise
at the boundary, and their inner product still equals the optimum. For the G-9 decision,
this means that when the threshold equals the optimum value exactly, the certificate may
not be unique; enumeration only needs to find one support, not to enumerate all optimal
certificates.


Appendix M. Boundary Statement Relative to Stan-
dard Linear Programming Conclusions

Chapter 2 of this paper uses standard LP tools:  the Farkas lemma, strong duality,
complementary slackness, and extreme-point support compression. These tools are not
new theorems of this paper. The new content of this paper is:  first, reducing threshold
3 of G-9 to a finite disjunctive decision, with an explicit k-variable inequality system
and enumeration bound on every support set; second, giving a sharpness example for
the support bound, showing that the rank(A) bound cannot be lowered to rank(A) −1;
third, assembling the regular hypergraph value n/r, the non-regular sandwich, the order
gap n/(r(r + 1)), the three-point full-weight closed form, the second-order value 2 and
third-order threshold 1, and the integer gap into one machine-checkable theorem chain;
fourth, writing the constant window of the O/P geometric analysis into the LP language
and marking the Imported boundary clearly.
   One may summarize the positioning of this paper as “using known tools in the right
places, and writing the new conclusions in a checkable finite form”.  Standard tools
appear only as lemmas or proof steps in this paper and are not separately listed as main


                                      40

<!-- page 41 -->

theorems. Among the thirteen main theorems, those whose proofs use only standard
tools are accompanied by concrete model readings or sharpness examples, so that the
theorem content goes beyond the tools themselves. For example, the denominator bound
and enumeration bound of Theorem 2.4 combine the standard Cramer rule and basis
enumeration, but the combination of the support cardinality k, the explicit ΦT, and
threshold 3 is specific to G-9; the 0-1 value r −1 of Theorem 3.6 is specific to the integer
model and is not a general LP conclusion.
   The boundary statement also applies to the O/P interface. The v(PO) = v(PP) = 2
of Theorem 4.1 is cited directly from Papers O and P; this paper only performs the LP
restatement and does not claim to independently prove the geometric constants. The
ratio (7/2)π3/µ of Theorem 4.2 is the arithmetic quotient of two O-paper constants,
a secondary reading, and must not be interpreted as a new geometric lower or upper
bound. Tasks requiring an independent proof of the geometric constants should return to
the original arguments of Papers O and P; what this paper provides is only the interface
and reconciliation in the finite LP language.
    Finally, note that HE of this paper is an explicit hypothesis, not a verified fact.
The “Proved” status of Theorems 2.1 through 2.4 is all conditional on HE;  if the A1
construction finds that the five constraint classes cannot be written as a fixed finite
matrix independent of δ, then HE fails and the applicable scope of the relevant theorems
retreats to the abstract version “given any finite matrix triple (A, b, c)”. The abstract
version still holds, but it no longer answers the G-9 of ELP directly; this must be stated
when citing, and the condition must not be omitted.


Appendix N. Symbol Table and Numbered Index


                               Table N.1. Main symbols


 Symbol             Meaning                                    First appearance
 P                   Primal linear program                  Chapter 2
 D                  Dual linear program                    Chapter 2
 v(P)                Primal optimum value                  Chapter 2
 d(P)               Dual optimum value                    Chapter 2
  τ                    General threshold                     Appendix K
                        Constraint matrix, right-hand vector,
 A, b, c                  objective vector of the             HE
                        matrix-represented LP
 rE                Rank of AE                           Chapter 2
 T                   Support set                           Chapter 2
 ΦT                     k-variable system on support T         Theorem 2.3
                    Upper bound on absolute values of
 H                                                   Theorem 2.4
                          integer data
                     Hypergraph vertex count, edge
  n, r, d                                                    Chapter 3
                         uniformity, regularity degree
  τ ∗(H)                 Fractional covering number              Chapter 3
  Pn,r                 Budget-one complete r-subset model     Theorem 3.6
  Qn,r                 Budget-(r −1) scaled model            Theorem 3.6
                     O-paper constant lower and upper
  L, U                                                 Theorem 4.1
                     bounds
 µ                   O-paper scale parameter               Theorem 4.1


Numbered index: Theorem 2.1 support compression, Theorem 2.2 finite decision, The-
orem 2.3 explicit inequality system, Theorem 2.4 denominator bound and enumeration
bound, Theorem 2.5 support sharpness, Theorem 3.1 regular value, Theorem 3.2 non-
regular sandwich, Theorem 3.3 order gap, Theorem 3.4 weighted three-point, Theorem


                                      41

<!-- page 42 -->

3.5 second order and third order, Theorem 3.6 integer gap, Theorem 4.1 geometric value,
Theorem 4.2 constant ratio. Appendix theorems include A.1, A.2, K.1, K.2, K.3. The
status of all main and appendix theorems is given in Tables E.1 and E.2.


Appendix O. Recomputable Materials, Readings, and
Hashes

The three recomputable materials of this paper are submitted with the paper: the re-
computation script recheck-QSY.py, the readings ledger readings-QSY.csv, and the
reading–theorem correspondence of Table O.1. All three are pure standard-library im-
plementations; the script passes when the final line outputs ALL PASS. Every row of
the readings ledger notes the theorem number it corresponds to; readings without a
corresponding theorem are not entered in the ledger.

                      Table O.1. Reading–theorem correspondence


                                      Corresponding
 Reading         Value                                Reading method
                                     theorem
                 45 complete
                   r-subset cases + 10
 Theorem 3.1     cycles + 4
  regular          hypercubes, 59
  uniform          cases in total;       Theorem 3.1       For complete r-subsets, cycles Cn (n = 3, . . . , 12), and
  hypergraph      primal and dual                        hypercubes Qd (d = 2, . . . , 5), compute vertex count n,
  exact value      uniform certificates                      edge count, regularity degree d; take primal x = 1/r and
                       differ in objective                        dual y = 1/d, and check the feasibility equalities and
                     in 0 nonzero cases                          objective n/r = |E|/d.
                 96 random
                  r-uniform
 Theorem 3.2
                  hypergraphs
  non-regular
               (minimum degree     Theorem 3.2     Random connected (minimum degree ≥1) hypergraphs
  hypergraph
               ≥1); 0 violations of                     with n = 5, . . . , 8, r = 2 or 3; uniform primal x = 1/r
  sandwich
                n/r ≤m/dmin ≤                              feasible, uniform dual y = 1/dmin feasible; check case by
                  (davg/dmin)(n/r)                          case the weak-duality bounds and the equivalence
                                                             davg = rm/n.
                 36 adjacent-order
 Theorem 3.3     pairs for
  strict order     n = 3, . . . , 10; 0
                                  Theorem 3.3      Complete r-subset model v(n, r) = n/r (Corollary 3.2);
  monotonicity     violations of
                                                            exact rational subtraction on all 36 pairs 2 ≤r < n ≤10,
 and order gap    v(n, r) −v(n, r +
                                                    compared with the closed form n/(r(r + 1)).
                   1) = n/(r(r + 1))
                 240 random
                  nonnegative integer
 Theorem 3.4
                    weights; 0
  three-point
                mismatch between
  weighted                         Theorem 3.4        Vertices of the feasible polytope xi + xj ≤1, xi ≥0 are                  vertex-enumeration
  second-order                                           0 and (1, 0, 0), (0, 1, 0), (0, 0, 1), (1/2, 1/2, 1/2); for 240
               optimum and
  closed form                                               weights a, b, c ∈{0, . . . , 10}, compute the exact objective
                max{a, b, c, (a + b +
                                             maximum and compare with the closed form.
                  c)/2}
                 45 pairs (n, r),
              n = 2, . . . , 10,
 Theorem 3.6     r = 2, . . . , n; 0
  integer gap      mismatch of the      Theorem 3.6       For all (n, r): Pn,r binary optimum 1, fractional n/r,
 theorem        two gap formulas,                      gap n/r −1; Qn,r binary optimum r −1, fractional
                 budget one and                         n(r −1)/r, gap (r −1)(n −r)/r; exact rational
                    scaled budget r −1                     comparison of the two closed forms.





                                      42

<!-- page 43 -->

                     Table O.2. Hashes of the recomputable materials


  File                            Content                                   First twelve digits of SHA-256
  recheck-QSY.py                 Recomputation script of this paper      b9dde9f856fb
  readings-QSY.csv               Readings ledger of this paper           00580acfd5f4


   The hash takes the first twelve digits of SHA-256; changing one character changes it,
so it can check whether the delivered and recomputable materials are the same version.
The values in Table O.1 are produced by the actual script run, not hand-filled; any
assertion not covered by the script does not appear in this table.


Appendix P. Line-by-Line Reproof and Correction
Record for Paper X

This appendix re-proves block by block the 20 numbered statements: Lemma 2.1, Theo-
rems 2.1 through 2.5, Theorem 3.1, Corollary 3.2, Theorems 3.2 through 3.6, Theorems
4.1 and 4.2, Lemma A.1, Theorem A.2, and Theorems K.1 through K.3 of Appendix K.
Two proof and formulation reinforcements in the main text are listed first, followed by
the line-by-line check.
   P.1 Two proof and formulation reinforcements found in this round and the
corresponding main-text corrections. (1) Theorem 3.5 states directly, after adding
the third-order constraint x1 + x2 + x3 ≤1, that “the feasible polyhedron shrinks to the
four unit vertices”. Adding a cutting plane to an old polyhedron generally produces new
vertices at the truncated edges; one must verify that this example produces none. The
main text has been supplemented: the center point has total 3/2, the unit vertices have
total 1, and along the three edges from center to ei the total decreases linearly from 3/2
to 1, reaching 1 only at ei, so the cutting plane produces no new vertex inside an edge;
moreover P xi ≤1 together with nonnegativity already implies all pairwise constraints,
so the new polyhedron is the simplex with vertices 0, e1, e2, e3.  (2) The base text of
Appendix A.3 wrote “constraint matrix G = merged form of the transposed block of A
and −c”; the transpose dimension of A does not match. The correct object stacks the m
rows of A with the row vector −cT to form an (m + 1) × n matrix. The main text has
been corrected to this explicit formulation; the corresponding Farkas dual components
(y, α) and the derivations of ATy −αc ≥0, b · y −αt < 0 hold term by term accordingly.
   P.2 Block-by-block line-by-line reproof.
   (1) Lemma 2.1 (strong duality and support compression).  Line 1: X(P)
nonempty and bounded, v(P) finite.  Appendix A proves via Farkas and closed-cone
separation that D(P) is nonempty and min b · y = v(P) is attained; weak duality gives
the chain c · x ≤(ATy) · x = y · Ax ≤b · y from x ≥0, ATy ≥c, Ax ≤b.  Line 2:
take a dual optimum y∗, S = supp(y∗).  If {Ai : i ∈S} is linearly dependent, there is a
nonzero z supported on S with ATz = 0. y(ε) = y∗+ εz stays ≥0 for sufficiently small
|ε|, and ATy(ε) = ATy∗≥c, so it is dual feasible. Line 3: the objective is b · y∗+ ε b · z;
optimality of y∗forces this value not below b · y∗for both ±ε, hence b · z = 0, so y(ε) is
optimal for both signs. Line 4: move along the positive/negative components of z until
the first positive coordinate reaches zero; the support shrinks strictly while feasibility and
optimality remain; each step deletes at least one coordinate, so after finitely many steps
the support row vectors are independent and their count is at most rank A = r.
   (2) Theorem 2.1 (G-9 support compression). Line 1: G-9 gives a dual feasible


                                      43

<!-- page 44 -->

y with b · y ≤3, so d(PE) ≤3; HE makes PE a finite matrix system with a feasible and
bounded primal problem. Line 2: Lemma 2.1 gives a dual optimum y∗with bE · y∗=
d(PE) ≤3 and  | supp(y∗)| ≤rE.  Line 3: y∗satisfies both the G-9 threshold and the
original support upper bound; hence the search can be restricted to at most rE positive
components.
   (3) Theorem 2.2 (finite decision for G-9).  Line 1: when ΦT holds, pad yT
outside T with zeros to get y ≥0, ATy = ATTyT ≥c, b · y = bT · yT ≤3, so y is a G-9
certificate. Line 2: conversely, if G-9 holds, Theorem 2.1 takes support T = supp(y∗),
|T| ≤rE ≤min(m, n), and yT satisfies ΦT, so ΦE holds. Line 3: there are only finitely
many T, each with k = |T| ≤min(m, n), so it is a finite disjunction; T = ∅corresponds
to the degenerate case of dual y = 0 and c ≤0.
   (4) Theorem 2.3 (explicit r-variable reduction). Line 1: after fixing T, restrict
y to T; writing ATy ≥c columnwise gives Pi∈T Aijyi ≥cj (j = 1, . . . , n); y ≥0 gives
yi ≥0 (i ∈T); b · y ≤3 gives Pi∈T biyi ≤3. The three groups are verbally equivalent to
ΦT. Line 2: ΦT feasible for at least one T iff ΦE holds. Line 3: if a feasible solution of ΦT
has a zero coordinate inside T, deleting the zero coordinate gives a solution on T ′ ⊂T
still satisfying ΦT ′; repeat until the support is strictly positive everywhere, so one may
require a minimal-support solution with yi > 0 at every point.
   (5) Theorem 2.4 (finite decision bound for rational data). Line 1: ΦT contains
k nonnegative variables, n covering inequalities, and one budget inequality; after stan-
dard form, an extreme point is determined by k linearly independent active constraints,
selected from the n + 1 main constraints and the k nonnegativity constraints, at most
C(n + k + 1, k) groups. Line 2: each group’s k × k integer matrix entries come from a
subblock of A, the identity, and components of b, with absolute value ≤H; Cramer’s rule                                       √
gives denominators dividing the determinant, and Hadamard gives | det | ≤(  kH)k. Line
3: the feasible polyhedron of ΦT is defined by y ≥0 and linear constraints, lies in y ≥0
so contains no line, and when nonempty has an extreme point (basic feasible solution);
if a feasible point with budget at most 3 exists, taking an extreme point of the feasible
polyhedron still satisfies budget at most 3, so enumerating all basic solutions decides
feasibility.  Line 4:  all T and basic solutions are finite, and exact rational arithmetic
decides; if all fail there is no certificate and G-9 does not hold.
   (6) Theorem 2.5 (sharpness of the support bound).  Line 1: example one
maximizes x1 + x2 subject to x1 ≤1, x2 ≤1, x ≥0; A = I2, rank 2; unique primal
optimum (1, 1) support 2; dual minimizes y1 + y2 subject to y1 ≥1, y2 ≥1, unique
optimum (1, 1) support 2. Line 2: hence both primal and dual upper bounds r can be
attained simultaneously and cannot be generally lowered to r −1. Line 3: example two
maximizes 10x1 + 10x2 subject to 10x1 + 10x2 ≤10, 10x1 ≤6, 10x2 ≤6, rank 2; optimal
segment x1 + x2 = 1, 0.4 ≤x1, x2 ≤0.6, every point has both coordinates positive,
showing that even when the primal optimum is nonunique all solutions can still have full
support.
   (7) Theorem 3.1 (exact value of a regular uniform hypergraph).  Line 1:
primal xv = 1/r feasible (each edge has r terms summing to 1), objective n/r, giving
v(PH) ≥n/r.  Line 2: add all edge constraints; each vertex appears in d edges, so
d Pv xv ≤|E|; double counting r|E| = dn gives |E| = dn/r, hence P xv ≤n/r, v ≤n/r.
Line 3: dual ye = 1/d feasible (each vertex incident to d edges, sum 1), objective |E|/d =
n/r; weak duality sandwiches, value n/r.
   (8) Corollary 3.2 (complete r-subset model). Line 1: each vertex belongs to
r-subsets chosen by r −1 from the other n −1 points, degree d = C(n −1, r −1), the


                                      44

<!-- page 45 -->

same for every vertex, so the complete r-subset hypergraph is d-regular. Line 2: double
counting rC(n, r) = nC(n −1, r −1) gives |E|/d = n/r; substituting into Theorem 3.1
gives v(Pn,r) = n/r.
   (9) Theorem 3.2 (non-regular sandwich bound).  Line 1:  lower bound n/r
still feasible from xv = 1/r.  Line 2:  take ye = 1/dmin; each vertex v  is incident to
dv ≥dmin edges, Pe∋v ye = dv/dmin ≥1, so dual feasible, objective m/dmin; weak duality
gives τ ∗≤m/dmin.  Line 3: double counting Pv dv = rm gives davg = rm/n, hence
m/dmin = (n/r)(davg/dmin), completing the sandwich.
   (10) Theorem 3.3 (strict order monotonicity and order gap).  Line 1: by
Corollary 3.2, vn,r = n/r; vn,r −vn,r+1 = n/r −n/(r + 1) = n/(r(r + 1)). Line 2: n > 0,
r(r + 1) > 0, so the gap is strictly positive and strictly decreases with r; n = 3, r = 2
gives 3/2 −1 = 1/2.
   (11) Theorem 3.4 (full-weight closed form of the three-point model). Line
1: a bounded polyhedron in the nonnegative orthant with three pairwise sums at most 1;
vertex classification: origin; exactly one coordinate nonzero gives e1, e2, e3; exactly two
coordinates nonzero and one zero, along the segment to the ei endpoint; all three positive
requires at least three independent active equalities, and solving the pairwise sums = 1
gives the center (1/2, 1/2, 1/2). Line 2: all vertices are 0, e1, e2, e3, center; the objective
values at the five vertices are 0, a, b, c, (a+b+c)/2. Line 3: a, b, c ≥0, so 0 ≤max{a, b, c},
and the maximum is max{a, b, c, (a + b + c)/2}.
   (12) Theorem 3.5 (weighted value 2, uniform value, third-order threshold).
Line 1: substitute weights (2, 1, 1) into Theorem 3.4: max{2, 1, 1, 2} = 2; uniform weights
max{1, 1, 1, 3/2} = 3/2. Line 2: after adding x1 +x2 +x3 ≤1, this together with nonneg-
ativity implies the pairwise sums ≤1, so the polyhedron is the simplex conv(0, e1, e2, e3),
with no new vertex (center 3/2 > 1 excluded, the three edges meet the cutting plane only
at ei). Line 3: uniform weights take values 0, 1, 1, 1 on 0, e1, e2, e3, optimum 1; (2, 1, 1)
takes values 0, 2, 1, 1, still 2.
   (13) Theorem 3.6 (integer gap and linear unboundedness).  Line 1: a 0-1
solution of Pn,r with two ones: take the r-subset containing those two points (n ≥r),
its sum ≥2 > 1; conversely the singleton ei feasible, so binary optimum 1, fractional
n/r, gap n/r −1.  Line 2:  uniform fractional solution xi = (r −1)/r of Qn,r gives
value n(r −1)/r; add all r-subset constraints, each xi appears C(n −1, r −1) times,
P x ≤C(n, r)(r −1)/C(n −1, r −1) = n(r −1)/r, so the fractional optimum is this
value. Line 3: a binary solution of Q has at most r −1 ones (if r ones, take the r-subset
containing them, sum r > r −1); taking any r −1 ones is feasible, so integer optimum
r −1. Line 4: gap n(r −1)/r −(r −1) = (r −1)(n−r)/r; fixed r ≥3, unbounded linearly
with n.
   (14) Theorem 4.1 (O/P second-order LP restatement, imported). Line 1:
the cited O-paper theorem gives an exponent e ≥2 from the primal feasible credit
assignment and e ≤2 from the dual feasible assignment, sandwiching v(PO) = 2. Line 2:
the P-paper grouped weighted organization gives the same sandwich v(PP) = 2. Line 3:
this item is a translation of an external theorem; the geometric analysis is not re-proved;
it serves only as an exponent-layer restatement, and the constant window is not stuffed
into the finite matrix.
   (15) Theorem 4.2 (O-paper constant-window ratio). Line 1: L = 16µ/(63π2),
U = 8π/9, U/L = (8π/9) · (63π2)/(16µ). Line 2: canceling 8/16 = 1/2, 63/9 = 7, gives
7π3/(2µ). Line 3: this expression is an algebraic check only; L, U belong to the constant
layer and are neither a G-9 linear constraint nor a same-family optimal constant ratio.


                                      45

<!-- page 46 -->

   (16) Lemma A.1 (Farkas feasibility lemma).  Line 1: mutual exclusivity:  if
Ax ≤b, x ≥0 and y ≥0, ATy ≥0, then 0 ≤(ATy) · x = y · Ax ≤b · y, so b · y < 0
is impossible. Line 2: K = {Ax + u  : x, u ≥0} is a finitely generated closed convex
cone; the first alternative is equivalent to b ∈K; if b /∈K, projection separation from the
closed cone gives y with y · z ≥0 (∀z ∈K) and y · b < 0. Line 3: taking z = Aej gives
(ATy)j ≥0; taking z = ei gives yi ≥0; hence the second alternative holds. Projection
derivation:  closest point c ∈K, projection inequality, taking z = 0 and z = λc gives
y = c −b satisfying y · z ≥0 and y · b = ∥c∥2 −∥b∥2 < 0.
   (17) Theorem A.2 (finite LP strong duality). Line 1: weak duality: c · x ≤
(ATy) · x = y · Ax ≤b · y, so v ≤d. Line 2: prove d ≤v: take any t > v, the system
x ≥0, Ax ≤b, −c · x ≤−t is infeasible; Farkas on the matrix [A; −cT] gives y ≥0,
α ≥0 with ATy −αc ≥0 and b · y −αt < 0.  If α = 0, then y gives ATy ≥0, b · y < 0,
contradicting X(P) nonempty; hence α > 0. Line 3: yt = y/α satisfies yt ≥0, ATyt ≥c,
so yt ∈D(P) and b · yt < t; holding for all t > v, let t ↓v to get d ≤v. Attainment:
D(P) is a nonempty polyhedron, lies in y ≥0 with no line, the objective has a lower
bound, so an extreme point attains the infimum; d is attained and equals v.
   (18) Theorem K.1 (threshold monotonicity and support compression). Line
1:  if threshold τ is feasible, there is a dual feasible y with b · y ≤τ; if it is an optimal
attainable y∗, b·y∗= d ≤τ. Line 2: by Lemma 2.1 the support is compressed to at most
rank A while keeping optimum ≤τ, so a support T satisfying the threshold exists. Line
3: conversely, if there is a dual feasible T with threshold ≤τ, that y itself is a threshold
certificate; hence threshold feasible iff a compressed-support certificate exists, and the
threshold set is an upper-closed interval with endpoint d(P).
   (19) Theorem K.2 (jump-point denominator bound). Line 1: integer A, b, c,
rank A = r, H the maximum entry absolute value; d(P), as an LP optimum, is attained
at some basic or dual basic solution. Line 2: the basic solution is determined by an r × r
integer matrix equation; Cramer denominators divide the determinant, Hadamard gives
| det | ≤(√rH)r. Line 3: hence d(P), if finite and attained, is rational with denominator
absolute value ≤(√rH)r; the nonzero denominator upper bound of the adjacent feasible
threshold gap follows, used to turn strict-inequality numerical decision into exact decision.
   (20) Theorem K.3 (finite disjunction of the threshold decision).  Line 1:
D(A, b, c; τ) holds iff there exist T (|T| ≤min(m, n)) and yT satisfying yT ≥0, ATTyT ≥c,
bT · yT ≤τ. Line 2: forward by compression of Theorem K.1; reverse by zero padding
to the full-dimensional dual certificate. Each T has only k ≤min(m, n) variables, and
the number of T  is Pmink=0 C(m, k), finite. Line 3: combining the active-set enumeration
of Theorem 2.4 and the denominator bound of Theorem K.2, D(A, b, c; τ) can be decided
true or false in finitely many steps by exact rational arithmetic, with no limit or tolerance.
   P.3 Recomputation boundary.  The line-by-line reproof of this appendix uses
only the finite-dimensional linear algebra, homological algebra, and finite-field counting
stated in the main text; the ALL PASS of the accompanying recheck script serves only as
a Measured calibration and does not replace the above universal reasoning. The corrected
main text agrees term by term with the formulas cited in this appendix; for propositions
not modified in the main text, their proof lines correspond verbally to the base text.

End of article.





                                      46