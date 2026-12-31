

<!-- page 1 -->

The Ladder of Truncation V: Multilinear Layers over
 Finite Fields, Zero-Set Mass, Equality Rigidity, and
             Product-Measure Laws

                Zhou Changzheng, Zhou Ziqing
                  Email: ziqing-zhou@outlook.com

                     December 31, 2026



                                 Abstract

       This paper advances the two-reading framework of the Ladder of Truncation
     series to the multilinear layers over a finite field Fq. Given a multilinear polynomial
     f, its zero set Z(f) and its degree r, the mass reading µ(Z(f)) = |Z(f)|/qn and the
     degree reading r are bound by an exact inequality: under the uniform measure, the
    nonzero set V (f) = {x ∈Fnq  : f(x)̸ = 0} has at least (q−1)rqn−r points, that is, the
    nonzero probability is at least ((q −1)/q)r. Chapter 3 gives the slicing inductive
     proof of this law and establishes equality rigidity: when q ≥3, equality holds exactly
    when f is a product of r nontrivial affine linear forms whose variable supports are
     pairwise disjoint; the reverse direction is settled by the hyperplane kernel lemma,
    which shows that a multilinear function vanishing on an affine hyperplane is a one-
     dimensional multiple of its defining form. Requiring only that the normal vectors be
     linearly independent is not enough, and the exhaustive enumeration over F33 yields
    702 pairs of independent normals but only 81 equality zero sets of degree at most
     three. Chapter 4 extends the law to product measures: ordering the coordinates by
     their bias δi = 1 −maxa µi(a), the exact lower bound on the nonzero probability is
     the product of the r smallest biases, and this constant is attained by a product of
     coordinatewise linear factors; the equality measure class and the single-coordinate
     shortfall law follow.  Chapter 5 proves the capacity formula for an independent
    hyperplane family, gives an intersection-lattice Möbius counting formula for an
     arbitrary affine hyperplane arrangement, and illustrates with three lines through
     the origin in F23 that for q > 2 the union mass cannot be decided from the normal-
     vector rank alone: the forcing counterexample has mass 7/9 instead of the rank-
     formula value 5/9.  Chapter 6 defines the multilinear indicator, gives the sharp
     mass–indicator sandwich and the rigid form of the equality curve, and enumerates
      all 6561 multilinear functions at n = 3, q = 3, obtaining 3280 representable zero
     sets and 11 reachable mass–degree pairs; the enumeration also shows that the same
    mass may carry different least degrees, so the mass reading alone cannot decide the
     degree reading. Chapter 7 gives a robust bound for arbitrary dependent measures
    under a density floor, and proves that pairwise independence does not preserve
     the uniform law using the uniform distribution on the plane x + y + z = 0 in F33.
     All numerical readings are locked by four independent machine-check paths, with
     total failure count zero; the four residual boundaries V-1 through V-4 are listed
     separately in Section 7.3.


                                     1

<!-- page 2 -->

Keywords: ladder of truncation; finite field; multilinear polynomial; zero-set mass; equal-
ity rigidity; hyperplane arrangement; product measure; indicator; machine check





1  Introduction

1.1  What This Paper Owes the Reader

Earlier papers of the series wrote “the zero-set mass of a set” and “the algebraic degree
needed to describe that zero set” as two independent readings, and gave a mass–degree
law, a bias form for product measures, a rank capacity for unions of hyperplanes, and an
indicator sandwich on the Boolean cube. Carrying these conclusions over to the finite field
Fq is not a matter of replacing the 2 in every formula valid at q = 2 by q. There are at least
three structural obstacles over a finite field. The first is the polynomial representation
layer: over F2, every variable satisfies x2i = xi, so every Boolean function has a multilinear
representative and the zero set and the function correspond one to one; over Fq, the
multilinear function space has dimension 2n, whereas the full function space has dimension
qn, and singleton sets, the whole space, and a large number of intermediate sets have no
multilinear zero-set representation. The second is the factorization layer: the product l1l2
need not be a multilinear polynomial over Fq unless the variable supports of l1 and l2 are
disjoint; hence “the union of two independent hyperplanes” is no longer automatically
the zero set of some quadratic multilinear function. The third is the capacity layer: over
F2, the complement condition  li̸ = 0 of an affine linear system is equivalent to li = 1, and
the solution-set size is determined by the rank; over Fq there are q −1 nonzero values,
and the relations among the linear forms make the number of intersections of (F∗q)k with
the affine image depend on the whole intersection lattice, not only on the normal-vector
rank. Treating these three obstacles as footnotes would miswrite the q = 2 intuition as a
theorem for q > 2; the main work of this paper is to turn them one by one into checkable
algebraic structure.
   This paper owes the reader four accounts. The first is the exact law and the equality
account: under the uniform measure, what is the least nonzero probability of a multilinear
function, when does equality hold, must an equality function factor into linear factors,
and can the factor-support condition completely characterise equality? The second is the
measure account: replacing the uniform measure by a product measure, how does the
bias enter the constant, is the exact constant attainable, which product-measure class
makes the uniform constant hold for all degrees, and at what ratio does the constant
degrade when a single coordinate departs from uniformity? The third is the capacity
and indicator account: what decides the mass of an independent hyperplane union, what
counts an arbitrary arrangement, how does the rank intuition fail for q > 2, and what
is the equality curve sandwiched between the mass reading and the indicator reading?
The fourth is the boundary account: how badly can a non-product dependent measure
behave, is pairwise independence enough, and on which questions does this paper only
report finite-field enumeration without claiming a general theorem.
   The main skeleton remains deterministic injection, then sorter, then two-state out-


                                      2

<!-- page 3 -->

put: the deterministic injection is the finite field Fq, the dimension n, the multilinear
polynomial f, together with its coordinate support and measure data; the sorter  is
the coordinatewise fibres, the hyperplane kernel lemma, the intersection-lattice Möbius
coefficients, and the bias ordering; the two-state output is the proved “mass lower bound
and equality structure” or the “counterexample object and residual boundary”, and every
output carries a Proved, Refuted, or Measured label. The auxiliary skeleton is negative
closure: every slogan that could be miswritten on the basis of formal similarity alone
is closed by the shortest counterexample, together with a forcing object. For example,
“independent normals suffice for equality” is closed by the count of independent normal
pairs at q = 3, n = 3 and by the 81 equality zero sets; “rank determines capacity” is closed
by the three lines through the origin in F23; “pairwise independence suffices to preserve
the uniform law” is closed by the uniform distribution on the plane x + y + z = 0. The
purpose is not to pile up counterexamples, but to give checkable forcing objects for the
hypothesis boundary of every positive theorem.
   Evidence forms fall into two tracks. The fourteen theorems of Chapters 3 through 7
are proof-type conclusions, with proofs written in the body of each chapter; the reachable
domain of Proposition 6.4 at n = 3, q = 3 is a finite exhaustive measurement, used only
to calibrate the general bounds and to display the size of the non-representable sets, and
does not substitute for a general theorem. The four residual boundaries V-1 through
V-4 are listed separately in Section 7.3, each stating what this paper does not claim and
what would be needed to restart it. All numerical readings come from four independent
machine-check paths, and the locked file reports failure_total = 0; when cited in the
body, the same significant digits and field conventions as in the locked JSON are kept.

1.2  Main Results Table

Table 1.1 lists the division of labour among the main theorems and measured propositions
of this paper.





                                      3

<!-- page 4 -->

     Table 1.1: Division of labour among the main theorems and measured propositions


                                                                                 Evidence
 Item          Content                                                                          Location
                                                                              form
 Lemma 2.3     Fiber dichotomy: exact count and equality condition for              Proved         Section 2.2
                f = f0 + xif1
 Theorem 3.1    q-ary mass–degree law: a nonzero multilinear degree-r polynomial      Proved         Section 3.1
                has nonzero probability at least ((q −1)/q)r
 Theorem 3.2    Equality sufficient class: a product of r nontrivial affine linear forms    Proved         Section 3.2
                with pairwise disjoint supports attains equality
 Lemma 3.3     Hyperplane kernel lemma: for q ≥3, the space of multilinear          Proved         Section 3.3
                  functions vanishing on an affine hyperplane is exactly the
                 one-dimensional multiples of the defining form
 Theorem 3.4    Equality rigidity: for q ≥3, equality holds exactly when f is a         Proved         Section 3.4
                product of r affine linear forms with pairwise disjoint supports
 Theorem 4.2   Product-measure law: ordered by coordinate bias, the nonzero         Proved         Section 4.2
                  probability is at least the product of the r smallest biases
 Theorem 4.3   Sharpness of the product-measure bound: the above constant is        Proved         Section 4.3
                  attainable under any product measure
 Theorem 4.4    Measure-class characterisation: the uniform constant holds for all      Proved         Section 4.4
                 degrees exactly when every coordinate is uniform
 Theorem 4.5    Single-coordinate shortfall law: when one coordinate has bias δ, the    Proved         Section 4.5
                 optimal constant degrades exactly by the ratio δ/β
 Theorem 5.1   Independent hyperplane capacity: the complement of the union of k    Proved         Section 5.1
                independent-normal affine hyperplanes has size (q −1)kqn−k
 Theorem 5.2    Intersection-lattice Möbius count: the complement size of an          Proved         Section 5.2
                  arbitrary affine hyperplane arrangement equals the sum of
                    intersection-lattice coefficients times qdim X
 Theorem 5.3   Rank insufficiency: three lines through the origin in F23 have rank 2    Proved         Section 5.3
                but union mass 7/9
 Theorem 6.2    Indicator sandwich: 1 −µ(E) ≥((q −1)/q)d and                    Proved         Section 6.1
               d ≥logq/(q−1)(1/(1 −µ(E)))
 Theorem 6.3    Equality-curve rigidity: for q ≥3, the sandwich is tight exactly when   Proved         Section 6.2
           E is a union of d disjoint-support hyperplanes
  Proposition
                Reachable domain at n = 3, q = 3: 6561 functions give 3280          Measured       Section 6.3
  6.4
                  representable zero sets and 11 mass–degree pairs
 Theorem 7.1    Density-floor robust bound:  if every point has mass at least c/qn,      Proved         Section 7.1
                 the nonzero probability is at least c((q −1)/q)r
 Theorem 7.2    Pairwise independence insufficient: the uniform distribution on the     Proved         Section 7.2
                 plane x + y + z = 0 in F33 is pairwise independent but annihilates a
                 degree-one function identically


1.3  Method and Boundaries

The core tool of Chapter 3 is the slicing. Fixing coordinate xi, a multilinear polynomial
is written f = f0 + xif1, where neither f0 nor f1 contains xi. For each point y fixing
the remaining coordinates, f(y, ·) is degree one in xi: when f1(y)̸ = 0 it has exactly
one zero, hence q −1 of its q values are nonzero; when f1(y) = 0 it is identically f0(y),
and the q values are either all zero or all nonzero. This exact dichotomy gives |V (f)| ≥
(q −1)|V (f1)|, and the equality condition can be written exactly as “f0 also vanishes on
the zero set of f1”. The mass–degree law follows by induction on the degree. The difficulty
of equality rigidity lies in the reverse direction: when equality holds, f1 attains equality
and has a factorisation, and one must deduce that f0 is also divisible by the same linear
factors from the vanishing of f0 on the zero set of f1. The key here is the hyperplane
kernel lemma for q ≥3: over a variable set S, a multilinear function that vanishes on a
whole affine hyperplane must be a one-dimensional multiple of the defining form; peeling
off factors one by one along the disjoint supports then shows that f0 is divisible by r −1
factors, and forces the final quotient to have degree at most one. At q = 2 this lemma
fails, because x2i −xi is identically zero over F2 while having degree two, and the kernel
space is larger; this is the fundamental reason why the equality class is wider at q = 2,
and why the support-disjoint condition must be written in for q ≥3.


                                      4

<!-- page 5 -->

   Chapter 4 replaces the uniform measure by a product measure. For each coordinate
the bias δi = 1−maxa µi(a) is defined; it is the mass by which that coordinate “avoids its
heaviest atom”, and it is also the nonzero probability of a single affine linear form under
its best translation. The slicing dichotomy in its weighted form becomes “if the derivative
is nonzero, the conditional nonzero probability is at least δi”; in the induction one chooses
any occurring coordinate and compares the product of the ordered biases, obtaining the
product lower bound of the r smallest biases.  Sharpness is constructed directly from
coordinatewise linear factors; the condition that the uniform constant holds for every r
forces the heaviest atom of every coordinate to have mass 1/q, that is, every coordinate
uniform. The single-coordinate shortfall law is a direct corollary of this theorem, turning
the qualitative statement “one non-uniform coordinate breaks the constant” into the
exact ratio δ/β, where β = (q −1)/q.
   Chapter 5 treats hyperplane capacity. With independent normals, the affine map
L  : Fnq →Fkq  is surjective, each value has qn−k preimages, and the complement corre-
sponds to (F∗q)k, giving the count (q −1)kqn−k directly. For an arbitrary arrangement,
inclusion–exclusion writes the complement size as an alternating sum over intersections
of subfamilies; grouping by the same intersection yields the intersection-lattice Möbius
coefficient formula. This formula holds for any finite affine hyperplane family, and the
independent capacity formula is its special case when the intersection lattice is a Boolean
lattice. The failure of the rank intuition already occurs over F23: the three lines through
the origin, x = 0, y = 0, and x + y = 0, have normal-vector rank 2, but the complement
contains only the two points (1, 1) and (2, 2), and the union mass is 7/9, whereas the
rank-2 formula for two independent hyperplanes gives 5/9. The extra 2/9 comes from
the intersection relations of the third linear form with (F∗3)2, showing that for q > 2 the
capacity is decided by the whole intersection lattice, not by the rank alone.
   Chapters 6 and 7 treat the distance between readings and measure robustness. The
indicator is taken to be the least degree of a multilinear polynomial having the given
set as its zero set; over a finite field not every set is representable, so the indicator is
allowed to take the value +∞, which makes the sandwich inequality sharp on existing
instances and hold automatically on non-representable sets without producing a spurious
finite reading. The full enumeration at n = 3, q = 3 displays the sparsity of the reachable
domain: among all 227 subsets only 3280 can be represented by a nonzero multilinear
function, and mass 9/27 appears both at degree one and at degree two, showing that the
mass reading cannot decide the degree reading. The density-floor bound of Chapter 7 folds
any dependent measure back to a uniform count according to its thinnest point mass; the
pairwise-independence counterexample shows that low-order correlation moments cannot
replace product independence.
   The stop-loss line on method is stated first: the whole paper treats only multilin-
ear polynomials over the finite field Fq, and does not extrapolate conclusions to non-
multilinear polynomials or to infinite fields; equality rigidity is proved only for q ≥3, and
q = 2 is kept as a boundary and reported in the finite enumerations; the product-measure
law is proved only for fully product measures, and non-product measures receive only the
density-floor robust bound and the pairwise-independence counterexample; the general
hyperplane capacity formula holds for any finite affine hyperplane family, but the rank
formula holds only when the normal vectors are linearly independent; Proposition 6.4
covers only n = 3, q = 3, together with the comparisons at n = 2, q = 3 and n = 4,
q = 2, and is not extrapolated to a full description of the reachable domain for general
n. Writing these boundaries in the body rather than in appendix footnotes keeps the


                                      5

<!-- page 6 -->

applicability domain and each boundary of every theorem checkable separately.



                                                            Sorter
         Deterministic injection
                                                              coordinatewise fibres,                     Proved output
                    finite field Fq,
                                                         hyperplane kernel lemma,                   mass lower bound and
         dimension n, multilinear f,
                                                                 intersection-lattice coefficients,                       equality structure
         variable support, measure data
                                                                      bias ordering





                                                                                       Refuted output
                                                                                                    counterexample object,
                                                                                                                     residual boundary


Figure 1.1: The working skeleton:  deterministic injection, sorter, two-state output.  Every
numbered statement carries a Proved, Refuted, or Measured label.

1.4  Notation
Let q be a prime power, Fq the finite field with q elements, and n ≥1 a positive integer.
Points of Fnq are written x = (x1, . . . , xn). A polynomial f ∈Fq[x1, . . . , xn] is called
multilinear  if the exponent of every variable xi in f  is at most one;  its total degree
is denoted deg f, equal to the maximum number of variables appearing in a nonzero
monomial.  Since xqi −xi  is the zero function over Fq, every function from Fnq to Fq
has a unique multilinear representative, but not every function can be written as a
multilinear polynomial, because a multilinear representative need not exist as a first-
degree homogeneous form; more precisely, the multilinear polynomials form a subspace
of the function space of dimension 2n, while the full function space has dimension qn.
Put V (f) = {x ∈Fnq  : f(x)̸ = 0} and Z(f) = Fnq \ V (f); let |E| be the number of
points of a set E, and µ(E) = |E|/qn the uniform mass; without a product-measure
context µ denotes the uniform mass, and in Chapters 4 and 7 the measure is written µ
or µ1 × · · · × µn according to the context.
   For a multilinear polynomial f, let supp(f) be the set of variable indices appearing
in some nonzero monomial of f; the variable support records only whether a variable
appears, not the monomial degrees. For a nontrivial affine linear form l = a1x1 + · · · +
anxn + c, write supp(l) = {i  :  ai̸ = 0}, its variable support; call a = (a1, . . . , an) the
normal vector of l, and Hl = {x : l(x) = 0} its affine hyperplane.  If the supports of the
lj are pairwise disjoint, then the product l1 · · · lr is a multilinear polynomial of degree r,
and its zero set is S j Hlj; conversely, if the supports overlap, a quadratic term in some
variable appears in the product, so it need not belong to the multilinear layer.
   In the product-measure chapter, let µi be a probability distribution on Fq, and µ =
µ1 ×· · ·×µn. For the i-th coordinate define the bias δi = 1−maxa∈Fq µi(a). By definition
0 ≤δi ≤1 −1/q; write β = (q −1)/q, so δi ≤β, with equality exactly when µi is
uniform.  Order δ1, . . . , δn non-decreasingly as δ(1) ≤· · · ≤δ(n); when the ordering is
not emphasised one writes δ1, . . . , δn, and the j-th entry after ordering is δ(j).  In the
finite-field enumeration chapter, write N = qn, m = |Z(f)|, and the mass reading m/N;
for a set E, the indicator indq(E) takes the least degree among all nonzero multilinear
polynomials with zero set E, and +∞if none exists.
   The machine-check files v_check_a.py through v_check_d.py and the hashes of the
locked file v_readings.json are listed in Appendix A; every count, minimum, and failure
number appearing in the body is taken from the locked JSON. A notation point to watch:
f1 in Lemma 2.3 denotes the linear coefficient in variable xi, whereas µi in Chapter 4 de-

                                      6

<!-- page 7 -->

notes the probability distribution of the i-th coordinate; the two have different meanings,
and throughout the text they are distinguished by occurrence and subscript, so that the
coefficient f1 and the measure µ1 are never mixed.


2  Multilinear Layers and the Fiber Dichotomy

2.1  Basic Properties of Multilinear Functions

Definition 2.1 (Multilinear polynomial and zero-set readings).   Let f ∈
Fq[x1, . . . , xn] have degree at most one in every variable. Call f a multilinear polynomial;
if f  is not the zero polynomial,  call deg f the degree of f, the maximum number
of variables in a nonzero monomial; the zero polynomial does not participate in the
readings. Put V (f) = {x ∈Fnq  : f(x)̸ = 0}, Z(f) = Fnq \ V (f), call µ(Z(f)) = |Z(f)|/qn
the zero-set mass of f, and call 1 −µ(Z(f)) = |V (f)|/qn the nonzero probability. If the
variable xi appears in some nonzero monomial of f, say that i belongs to the support
supp(f) of f.

Lemma 2.1 (Uniqueness of the multilinear representative and zero-function criterion).
Every function from Fnq to Fq has at most one multilinear representative; if a multilinear
polynomial f vanishes at every x ∈Fnq , then f is the zero polynomial. Equivalently, two
multilinear polynomials define the same function on Fnq exactly when their coefficients
agree term by term.

Proof. Induct on n. When n = 1, f = a0 + a1x1;  if f vanishes at every t ∈Fq, then
since q ≥2, take two distinct t1, t2, subtract the two equations to get a1(t1 −t2) = 0,
hence a1 = 0, and substituting back gives a0 = 0. Let n ≥2, and write f = f0 + xnf1,
where f0, f1 are multilinear polynomials in the first n −1 variables. For each y ∈Fn−1q    ,
the degree-one polynomial f(y, t) = f0(y) + tf1(y) vanishes at all q ≥2 values of t,
so f0(y) = f1(y) = 0. By the induction hypothesis f0 = f1 = 0, hence f  is the zero
polynomial.  Uniqueness follows by applying the criterion to the difference of the two
representatives.

Status: Proved. Meaning preserved: the two-direction equivalence stated in “uniqueness
of the multilinear representative and the zero-function criterion”; both directions hold
within the stated class, and dropping either direction leaves only a one-way implication.
Easily misread as: using one of the two directions alone as a sufficient condition.
  Lemma 2.2 shows that the coefficients of the multilinear layer correspond one to one
with the functions, so the discussion of the degree, support, and zero set of f can move
freely between the coefficient layer and the function layer. It also gives the boundary of
“representable sets” over a finite field: given any E ⊆Fnq , if a nonzero multilinear f with
Z(f) = E exists, then f vanishes on E and is nowhere zero on the complement; such an
f, if it exists, is uniquely determined by its values on all qn points, but its multilinear
coefficients must satisfy 2n linear equations, so the number of representable sets is far
smaller than 2qn. When q = 2, 2n = qn, hence every subset is representable; when q ≥3,
2n < qn, and a large number of non-representable sets appear. Proposition 6.4 will give
the exact comparison at n = 3, q = 3, of 3280 against 227.
   The following notation is used repeatedly below. If l is a nontrivial affine linear form,
then Hl = {x : l(x) = 0} is a hyperplane with qn−1 points; if the variable support of l


                                      7

<!-- page 8 -->

has size s, then its nonzero probability on Fsq is (q −1)/q, independent of the support
size, because for any fixed values of the remaining variables the degree-one equation l = 0
has exactly one root.  If l1, . . . , lk are affine linear forms, write L(x) = (l1(x), . . . , lk(x));
the linear part of L consists of the normal vectors a1, . . . , ak, and its rank is denoted
rank(a1, . . . , ak).

2.2  The Fiber Dichotomy

Lemma 2.2 (Fiber dichotomy and exact count). Let f be a nonzero multilinear polyno-
mial on Fnq , fix coordinate i, and write f = f0 + xif1, where f0, f1 do not contain xi, and
f1 is the linear coefficient of f in xi. For each y ∈Fn−1q    , write f(y, t) = f0(y) + tf1(y).
Then: when f1(y)̸ = 0, exactly one t ∈Fq satisfies f(y, t) = 0, hence q −1 values of
t make f(y, t)̸ = 0; when f1(y) = 0, f(y, t) is identically f0(y) for all t, so either all q
values of t are zero or all q are nonzero. Hence the exact count is
          |V (f)| = (q −1)|V (f1)| + q · |{y ∈Fn−1q     : f1(y) = 0 and f0(y)̸ = 0}|,
and |V (f)| ≥(q −1)|V (f1)|, with equality exactly when f0(y) = 0 for every y satisfying
f1(y) = 0, that is, Z(f1) ⊆Z(f0).

Status:  Proved.  Meaning preserved: an exact count or structural description of a
finite object; the number is decided by explicit parameters and carries no computational-
hardness assertion. Easily misread as: reading the counting formula as a hardness proof,
or reading an asymptotic condition as a numerical approximation for small parameters.
Proof. Fix y ∈Fn−1q   and view f as the degree-one polynomial f(y, t) = f0(y) + tf1(y)
in xi = t.  If f1(y)̸ = 0, the equation f0(y) + tf1(y) = 0 has the unique solution t =
−f0(y)/f1(y) in the field Fq, and the remaining q −1 values of t make f(y, t)̸ = 0.  If
f1(y) = 0, then f(y, t) = f0(y) is independent of t, so when f0(y) = 0 all q values of t
lie in the zero set, and when f0(y)̸ = 0 all q lie in the nonzero set. Sum separately over
the two classes of y: the first class contributes q −1 nonzero points per point, totaling
(q −1)|V (f1)|; the second class contributes q nonzero points only when f1(y) = 0 and
f0(y)̸ = 0, and zero otherwise.  The exact count follows.  Dropping the nonnegative
contribution of the second class gives the inequality; equality holds exactly when the
second class contains no point, that is, f1(y) = 0 implies f0(y) = 0.

  Two extreme cases of Lemma 2.3 are worth recording separately.  If f1 is the zero
polynomial, then xi is not in the support of f, f  is independent of xi, and the slicing
count degenerates to q times the point count; therefore in proving the mass–degree law
one always chooses an occurring coordinate, at which f1 is nonzero. If f is the degree-one
polynomial a + bxi, then f1 = b̸ = 0, |V (f)| = (q −1)qn−1, and the nonzero probability is
(q −1)/q, attaining the degree-one lower bound exactly; this shows that the mass–degree
law holds with equality for every nontrivial affine linear form when r = 1, and the richness
of the equality class begins at r ≥2.
  Lemma 2.3 also gives the structure that “equality is already layered at the slicing
level”: global equality must satisfy two things at once, namely that f1 attains the lower
bound of the corresponding degree in its own dimension, and that f0 vanishes everywhere
on Z(f1). The second condition plays the decisive role in proving equality rigidity, because
it forces the zero-set structure of f1 onto f0; the induction of Chapter 3 peels off factors
one by one along this transfer chain. If one ignores the second condition and looks only
at the number of zeros of f1, one would mistake “independent normal vectors” for a
sufficient condition for equality, missing the constraint that f0 must vanish on Z(f1).

                                      8

<!-- page 9 -->

2.3  Baselines at Degree One and Notation Conventions
Before entering Chapter 3, the r = 1 baseline is written out. Let f = a0 + Pi∈S aixi
be a nontrivial affine linear form, with S = supp(f) nonempty. For any fixed values of
the remaining variables, the equation f = 0 is degree one in any occurring variable, so
the zeros occupy 1/q and the nonzeros occupy (q −1)/q; hence |V (f)| = (q −1)qn−1,
independent of the size of S.  If S splits into several blocks, the variables cannot each
independently make the linear form nonzero, but the total nonzero probability is still
exactly (q −1)/q.  This agrees with the r = 1 equality mentioned in Chapter 1, and
shows that the mass reading of a linear form is independent of the support size, while the
support structure affects only the product layer, namely whether the product remains
multilinear.
   For a higher-degree multilinear polynomial, the support size s = |supp(f)| can exceed
the degree r, for example f = x1 + x2 has degree one and support size two.  This
distinction matters in the product-measure law of Chapter 4: under the uniform measure
the nonzero probability is controlled only by the degree r, unaffected by s > r; under a
product measure the lower bound is given by the product of the r smallest biases, not
by the product of all s biases in the support. In the proof, the derivative slicing lowers
the degree strictly to r −1, and the ordered-bias comparison absorbs the non-occurring
coordinates into the set of optional coordinates; this treatment is written out in the
induction of Theorem 4.2. The notation distinction is flagged here so that supp(f) and
deg f are not confused.
    Finally, the convention for the word “equality” in this paper: for a given inequality,
equality means that the inequality holds with equality, not an approximate or numerical-
tolerance sense of closeness. Equality decisions in the finite-field enumeration are made
directly by integer count equality or coefficient equality modulo q; no floating-point
threshold is used. The numerical check of the dependent measures in Chapter 7 uses
a floating-point tolerance of order 10−10, only for sampling recheck, not for stating the
equality class. When citing the equality rigidity of Chapters 3 and 6, equality always
means equality in the algebraic identity sense, and numerically close points are not
counted as equality instances.


3  The Mass–Degree Law and Equality Rigidity

3.1  The Mass–Degree Law under the Uniform Measure
Theorem 3.1 (q-ary mass–degree law). Let q be a prime power, and let f ∈Fq[x1, . . . , xn]
be a nonzero multilinear polynomial of degree r ≥0. Write V (f) = {x ∈Fnq  : f(x)̸ = 0}.
Then
                                                                      q −1  r
         |V (f)| ≥(q −1)rqn−r,     equivalently      x∼Fnq[f(x)̸Pr    = 0] ≥    q       .

Status: Proved. Meaning preserved: a conditional statement; the conclusion holds only
within the stated hypotheses, and is not inherited once the hypotheses fail. Easily misread
as: treating the hypotheses as holding generally, or continuing to cite the statement in a
range where the hypotheses fail.
Proof. Induct on the degree r. When r = 0, f  is a nonzero constant, V (f) = Fnq ,
|V (f)| = qn = (q −1)0qn, and the inequality holds with equality. Let r ≥1. Since f is

                                      9

<!-- page 10 -->

nonzero and has degree r, at least one variable appears in f; choose such a coordinate i,
and write f = f0+xif1, where f0, f1 do not contain xi. Since i appears in f, f1 is a nonzero
multilinear polynomial and deg f1 ≤r−1. By Lemma 2.3, |V (f)| ≥(q−1)|V (f1)|. Apply
the induction hypothesis to f1 (if deg f1 = d ≤r −1, then |V (f1)| ≥(q −1)dq(n−1)−d; and
(q −1)dq(n−1)−d ≥(q −1)r−1qn−r, because d ≤r −1 and (q −1)/q ≤1), to obtain

                 |V (f)| ≥(q −1) · (q −1)r−1q(n−1)−(r−1) = (q −1)rqn−r.

Dividing by qn gives the probability form.

   The proof of Theorem 3.1 uses only the fiber dichotomy and the degree decrease,
and relies on no zero estimates beyond the multilinear layer. Its relation to the classical
zero bounds must be stated honestly: the Alon–Füredi theorem [1] gives an upper bound
on the number of zeros of a general polynomial on an arbitrary finite grid, and the
generalised form of Bishnoi, Clark, Potukuchi, and Schmitt weights the bound by the
degree in each variable [3]; their scope is wider than the multilinear layer of this paper.
The reasons for restricting the objects to the multilinear layer here are three:  first, the
fiber dichotomy gives an exact recursion for the equality condition in this layer; second,
for q ≥3 the hyperplane kernel lemma closes the reverse direction of equality completely
into a disjoint-support product; third, the multilinear functions are precisely the natural
language for the hyperplane-union zero sets and the indicator readings on Fnq .  This
paper does not claim that the general-polynomial version of Theorem 3.1 is new; its load
lies in the structural conclusions on equality rigidity, exact product-measure constants,
intersection-lattice capacity, and the indicator boundary.
   The bound of Theorem 3.1 degenerates at q = 2 to |V (f)| ≥2n−r, agreeing with
the mass–degree law on the Boolean cube; for q > 2 it is finer than a nonzero-count
bound obtained by replacing the 2 directly by q, because the right-hand side carries
both factors (q −1)r and qn−r. For r = n with the support equal to all variables, the
bound is |V (f)| ≥(q −1)n, attained by f = Qni=1(xi −ai).  For r = 1, the bound
is |V (f)| ≥(q −1)qn−1, attained by every nontrivial affine linear form.  Sharpness at
these two ends shows that Theorem 3.1 is not a coarse estimate; what really needs
characterisation is what equality functions look like at the intermediate degrees r ≥2.

3.2  Sufficient Condition for Equality: Disjoint-Support Prod-
     ucts

Theorem 3.2  (Equality  sufficient  class). Let q  be a prime power,  r ≥1.   Let
l1, . . . , lr  be nontrivial affine linear forms in Fq[x1, . . . , xn], whose variable supports
supp(l1), . . . , supp(lr) are pairwise disjoint. Then f = l1 · · · lr is a nonzero multilinear
polynomial of degree r, its zero set is Srj=1 Hlj, and Theorem 3.1 holds with equality:

                                                             q −1  r
                  |V (f)| = (q −1)rqn−r,     Pr[f(x)̸ = 0] =                .
                                                               q

Status: Proved. Meaning preserved: a conditional statement; the conclusion holds only
within the stated hypotheses, and is not inherited once the hypotheses fail. Easily misread
as: treating the hypotheses as holding generally, or continuing to cite the statement in a
range where the hypotheses fail.

Proof. Because the supports of the lj are pairwise disjoint, when the product is expanded
each variable appears in any monomial with exponent at most one, so f is multilinear;

                                      10

<!-- page 11 -->

each lj is nontrivial of degree one, and the total degree of the product is r. In a field
a product is nonzero exactly when every factor is nonzero, so V (f) = Trj=1 V (lj). The
lj depend on disjoint coordinate blocks; under the uniform measure the events {lj̸ = 0}
are independent on disjoint blocks, and each nontrivial affine linear form has nonzero
probability (q−1)/q on its support block, hence Pr[f̸ = 0] = ((q−1)/q)r, and multiplying
the point count by qn gives (q −1)rqn−r.

   The “pairwise disjoint supports” in Theorem 3.2 is not a decorative condition.  If
l1 and l2 share a variable, that shared variable appears quadratically in the product,
so it does not belong to the multilinear layer; over Fq (q ≥3), the quadratic function
x2i cannot be replaced by a multilinear function without changing the function values,
because Lemma 2.2 guarantees that the multilinear representative is unique. For example,
over F23, the product of l1 = x + y and l2 = x −y is x2 −y2, which is not a multilinear
polynomial; its zero set is the union of two non-parallel lines, of size 5, but no quadratic
multilinear polynomial has this union as its zero set and attains the Theorem 3.1 bound
4. The enumeration in Section 3.5 quantifies this phenomenon: over F23 there are only 9
quadratic equality zero sets, all of the product type “one vertical line and one horizontal
line”, rather than the union of any two independent lines.
   Conversely, the construction of Theorem 3.2 covers every support-size allocation: split
the n coordinates into r disjoint nonempty blocks S1, . . . , Sr, take one nontrivial affine
linear form lj on each block, and the product attains equality. The block partition and the
choice of coefficients jointly determine the equality function; if only the zero set matters,
then the zero hyperplane of each lj is fixed by its coefficients and its constant, and the
order of the factors does not change the product, so the count of equality zero sets can
be computed by unordered support partitions and the number of hyperplanes on each
block. The enumeration in Section 3.5 gives 81 quadratic equality zero sets over F33,
exactly the number of disjoint-support quadratic product zero sets; the equality curve of
the indicator in Chapter 6 uses the same construction.



              l1 = x1 −a1                              l2 = x2 −a2                                                     l1 = x + y
          support {x1}                      support {x2}                                      support {x, y}





             f = l1l2
                                                                                                                              l2 = x −y
        multilinear, degree 2,
                                                                                              support {x, y}
          equality zero set





                                                                                              x2 −y2
                                                                                               square term, not
                                                                                                          multilinear


Figure 3.1: Equality rigidity at q ≥3: disjoint-support linear factors yield a multilinear equality
product (left); overlapping supports produce a square term outside the multilinear layer (right).





                                      11

<!-- page 12 -->

3.3  The Hyperplane Kernel Lemma

Lemma 3.3 (Hyperplane kernel lemma). Let q ≥3, let S be a variable set with |S| =
s ≥1, and let l ∈Fq[xi : i ∈S] be a nontrivial affine linear form with supp(l) = S. Put
Hl = {x ∈Fsq  : l(x) = 0}. Then the one-dimensional Fq-vector space of all multilinear
polynomials vanishing at every point of Hl is exactly span{l}. More generally,  if the
variables split into two blocks S and W,  l depends only on S, and f  is a multilinear
polynomial in S ∪W that vanishes everywhere on Hl × FWq  , then f = l · g, where g is a
multilinear polynomial in W; this factorisation is unique.

Status: Proved. Meaning preserved: a conditional statement; the conclusion holds only
within the stated hypotheses, and is not inherited once the hypotheses fail. Easily misread
as: treating the hypotheses as holding generally, or continuing to cite the statement in a
range where the hypotheses fail.

Proof. First prove the single-block case, inducting on s. When s = 1, l = a1x1 + c with
a1̸ = 0; a multilinear polynomial is the degree-one polynomial b0 + b1x1, and it vanishes
at the unique zero t0 = −c/a1, so b0 + b1t0 = 0; hence this polynomial is a multiple
of b1(x1 −t0), and l = a1(x1 −t0), so the kernel is the one-dimensional span{l}. Let
s ≥2. Since supp(l) = S, there is a coordinate, denoted xs, whose coefficient in l satisfies
as̸ = 0. Write l = l0 + asxs, where l0 depends only on the first s −1 variables and has
nonzero coefficient on each of them. Let f be a multilinear polynomial in the s variables
that vanishes on Hl. Write f = f0 + xsf1, where f0, f1 are multilinear polynomials in the
first s −1 variables. On Hl, xs = −l0(x′)/as, where x′ = (x1, . . . , xs−1). Substituting into
f = 0 gives, for every x′ ∈Fs−1q    ,

                                asf0(x′) −l0(x′)f1(x′) = 0.

Viewing the two sides as polynomial functions in x′, the exponent of each variable on
the left is at most two (since l0 has degree one in each variable and f1 is multilinear, the
product has exponent at most two in each variable). Since q ≥3, degree two is smaller
than q, so a polynomial whose degree in each variable is smaller than q and which vanishes
everywhere on Fs−1q    is identically zero as a polynomial (this can be proved variable by
variable using the fact that a univariate polynomial has at most its degree many zeros;
the argument is the same as in Lemma 2.2). Hence

                                  asf0(x′) = l0(x′)f1(x′)

as a polynomial identity. Compare the coefficients of the square terms in each variable.
Because f1 is multilinear, the coefficient of x2j in l0f1 equals the coefficient of xj in l0
times the coefficient of xj in f1; and the coefficient of l0 on every j ∈{1, . . . , s −1} is
nonzero (since supp(l) = S). The right-hand side asf0 is multilinear and contains no
square terms, so every coefficient of a variable xj in f1 is zero; that is, f1 can only be a
constant b. Substituting back gives asf0 = bl0, hence f0 = (b/as)l0, and therefore

                    f = f0 + xsf1 = (b/as)(l0 + asxs) = (b/as)l,

so the kernel is one-dimensional span{l}.
  Now prove the assertion with the W-block. Write the multilinear polynomial space
as A(S) ⊗A(W), where A(S) is the space of multilinear polynomials on S and A(W)
that on W; the map restricting to Hl × FWq   is the tensor product of “restrict to Hl on

                                      12

<!-- page 13 -->

A(S)” with “identity on A(W)”. The single-block conclusion says that the former kernel
is span{l}, so the total kernel is span{l} ⊗A(W), namely every multilinear f vanishing
on Hl × FWq  is uniquely written l · g with g ∈A(W).

  Lemma 3.3 fails at q = 2, and the reason must be written in the body. At q = 2,
the square-term comparison above cannot be carried out, because “the exponent of each
variable is at most two” only gives 2 = q, while x2j −xj is identically zero over F2 but
has degree two. Hence more than one linearly independent multilinear vanishing function
appears on the same hyperplane, and the kernel space has dimension greater than one.
A direct example is the plane x1 + x2 = 0 in F32: x1 + x2, x3(x1 + x2), and combinations
such as x1x2 + x1, x1x2 + x2 all vanish on that plane, and several of them are not scalar
multiples of x1 + x2. This failure is not a technical detail; it is precisely why the equality
zero sets at q = 2 can admit overlapping-support products. Among the 140 quadratic
equality zero sets in F42, only 100 can be represented by a disjoint-support quadratic
product; the remaining 40 rely on the Boolean reduction x2i = xi. Section 3.5 records
this comparison in the machine-check readings.
   The proof of Lemma 3.3 uses only two facts:  first, q ≥3 allows the coefficients of a
quadratic polynomial function to be recovered uniquely from its function values; second,
supp(l) = S guarantees that the coefficient of l0 on every remaining variable is nonzero, so
the square-term comparison clears all variable coefficients of f1 one by one. If the support
of l is not the whole of S, split S into supp(l) and the remaining variables, and apply the
tensor form with the W-block: the kernel is exactly l times a multilinear function in the
remaining variables, not merely a scalar multiple. The induction in the equality rigidity
below uses exactly this W-block form, because the factor support of f1 is usually smaller
than the whole variable set.

3.4  Equality Rigidity: the Reverse Direction for q ≥3
Theorem 3.4 (Equality rigidity). Let q ≥3, and let f ∈Fq[x1, . . . , xn] be a nonzero
multilinear polynomial of degree r ≥1. Then Theorem 3.1 holds with equality (that is,
|V (f)| = (q −1)rqn−r) if and only if there exist nontrivial affine linear forms l1, . . . , lr
and a nonzero constant c ∈F∗q such that

                                                             r
                                  f = c Y lj,
                                              j=1

and the supports supp(l1), . . . , supp(lr) are pairwise disjoint. In other words, the equality
functions are exactly the products of r affine linear forms with pairwise disjoint supports
(an overall scalar is allowed). In particular, for q ≥3 the equality zero sets are exactly
the unions of r affine hyperplanes whose supports are pairwise disjoint.

Status: Proved. Meaning preserved: the two-direction equivalence stated in “equality
rigidity”; both directions hold within the stated class, and dropping either direction leaves
only a one-way implication. Easily misread as: using one of the two directions alone as
a sufficient condition.

Proof. Sufficiency follows directly from Theorem 3.2 (an overall scalar does not change
the zero set or the nonzero probability). We prove necessity by induction on r. When
r = 1, f is a nontrivial affine linear form, take l1 = f; the support condition is vacuous
for a single factor, and Theorem 3.1 holds with equality for every nontrivial linear form.


                                      13

<!-- page 14 -->

Let r ≥2 and assume f attains equality. Choose a coordinate i appearing in f, and write
f = f0 + xif1. By the exact count of Lemma 2.3,

              |V (f)| = (q −1)|V (f1)| + q · |{y : f1(y) = 0 and f0(y)̸ = 0}|.

If the second term is nonzero, then |V (f)| > (q −1)|V (f1)|. On the other hand, deg f1 ≤
r−1, and Theorem 3.1 gives |V (f1)| ≥(q−1)r−1q(n−1)−(r−1), hence |V (f)| > (q−1)rqn−r,
contradicting equality. Therefore the second term is zero, namely Z(f1) ⊆Z(f0), and
|V (f1)| must equal exactly (q −1)r−1qn−r. By the step in the proof of Theorem 3.1
comparing (q −1)dq(n−1)−d with (q −1)r−1qn−r, if deg f1 ≤r −2, then |V (f1)| ≥(q −
1)r−2qn−r+1 > (q −1)r−1qn−r (since q/(q −1) > 1), a contradiction; hence deg f1 = r −1,
and f1 attains equality on the n−1 variables. By the induction hypothesis, f1 = c1 Qr−1j=1 lj,
where c1 ∈F∗q, the lj are nontrivial affine linear forms, the supp(lj) are pairwise disjoint,
and none contains coordinate i (since f1 does not contain xi).
   Next use the condition Z(f1) ⊆Z(f0). Put L = Qr−1j=1 lj, so Z(f1) = Sr−1j=1 Hlj. The
polynomial f0 is multilinear in the variables other than i (the coordinates of the lj and the
remaining variables W) and vanishes on S j Hlj. Apply the W-block form of Lemma 3.3
factor by factor. At the first step, f0 vanishes on Hl1 × Frestq   , so f0 = l1g1, where g1 is a
multilinear polynomial in the variables other than supp(l1). At the second step, at any
point of Hl2, since supp(l1) and supp(l2) are disjoint and l1 is nontrivial, one can choose
a point on the coordinates of supp(l1) at which l1̸ = 0; at that point 0 = f0 = l1g1 forces
g1 to vanish on Hl2. Applying Lemma 3.3 to g1 then gives g1 = l2g2. Peeling off factors
r −1 times in this way gives
                                        f0 = L · g,

where g is a multilinear polynomial in the remaining variables W (the coordinates that
lie in no supp(lj) and are different from i). Note that at each peeling step the situation
of f0 at an intersection point is handled by first fixing a freely choosable point at which
lk̸ = 0; over a finite field lk is nontrivial, so a nonzero point always exists; this is the step
where q is unrestricted but the support-disjoint condition is needed.
  Now f = f0+xif1 = L(g+c1xi). Since f is multilinear of degree r while deg L = r−1,
comparison of total degrees gives deg g ≤1 (otherwise Lg has degree at least (r−1)+2 =
r+1, and its monomials cannot cancel with the degree-r monomials of xif1, since the two
differ in their xi-degree). The polynomial g is multilinear in W and has degree at most
one, so g is a constant or a nontrivial affine linear form (zero allowed). Put lr = g + c1xi.
Since c1̸ = 0, the coefficient of lr in xi is nonzero, so lr is a nontrivial affine linear form,
and supp(lr) ⊆W ∪{i}, disjoint from all supp(lj) (which lie in the coordinates other than
i and are disjoint from W). Finally L · lr = c1 Qrj=1 lj, where the scalar may be absorbed
into lr or into the overall constant; the supports are pairwise disjoint.

   The condition q ≥3 in Theorem 3.4 cannot be dropped.  At q = 2, Lemma 3.3
fails, and the equality functions can still be described as products of affine linear factors
after Boolean reduction, but the factor supports may overlap; the zero set is the union
of r affine hyperplanes with linearly independent normal vectors (since over F2 every
linear form takes only the values 0 and 1, and linear independence guarantees that the
system l1 =  · · · =  lr = 1 has exactly 2n−r compatible solutions).  In the quadratic
equality enumeration of F42, all 140 zero sets satisfy “union of two linearly independent
hyperplanes”, but only 100 satisfy pairwise disjoint supports; this 140 versus 100 gap is
a special phenomenon of q = 2 and must not be treated as a general structure for q > 2.
For q ≥3, Theorem 3.4 agrees completely with the exhaustive enumerations over F23 and

                                      14

<!-- page 15 -->

F33: the 9 quadratic equality zero sets over F23 all have disjoint supports; the 81 quadratic
equality zero sets over F33 all have disjoint supports; and the 27 cubic equality zero sets
over F33 are all unions of three coordinate-direction hyperplanes with disjoint supports.

3.5  The Quadratic Special Case and Finite Enumeration Com-
     parison

Taking r = 2 in Theorem 3.4 gives the quadratic equality classification for q ≥3: f
attains equality exactly when f = cl1l2, and the variable supports of l1 and l2 are disjoint.
In particular, the union of two affine lines defined by two linear forms on overlapping
variables can never be a quadratic multilinear equality zero set. Over F23, for example, the
union of two non-parallel lines has 54 combinations in total, but only the 9 combinations
of a vertical line and a horizontal line come from a disjoint-support product; the other
45 unions require both normal vectors’ supports to contain x and y, the product acquires
square terms, and equality cannot be attained in the multilinear layer. Among all 81
multilinear functions over F23, the nonzero quadratic polynomials number 34 −1−· · ·; the
complete classification by zero set is locked by Path B: there are 40 representable zero
sets in total, among them 9 quadratic equality zero sets, 12 degree-one hyperplanes, 18
quadratic non-equality zero sets, and 1 empty set; no other zero-set sizes occur.
   The same phenomenon is clearer over F33. Among the 39 affine hyperplanes of F33,
pairwise combinations give 702 pairs of linearly independent normals; if one looked only
at linear independence, one would expect a large number of quadratic equality zero sets,
but the exhaustive enumeration of Path A gives only 81 quadratic equality zero sets, with
162 quadratic equality polynomials (each zero set having exactly two scalar multiples).
All 81 zero sets admit a disjoint-support factorisation: one class is the union of two
coordinate hyperplanes each with one-dimensional support, 27 in total; the other is the
union of one coordinate hyperplane with an affine hyperplane on a second two-variable
coordinate block, 54 in total. The two classes add to 27 + 54 = 81. The equality sets
above degree two agree as well: 39 degree-one equality zero sets with 78 polynomials;
27 cubic equality zero sets with 54 polynomials, exactly the unions of three coordinate
hyperplanes, one per coordinate. These numbers are listed item by item in Table B.1 of
Appendix B, and rechecked in the full enumeration of the 6561 functions of Path B.
   These finite enumerations do not substitute for the proof of Theorem 3.4; they serve
two roles. First, they verify that the disjoint-support condition hides no exception in the
small-dimensional case q = 3; second, the comparison with the 140 versus 100 at q = 2
shows explicitly that the gap between “independent normals” and “disjoint supports” is
not a zero-measure boundary phenomenon for q > 2, but a structural constraint affecting
most independent hyperplane pairs. For general n and general r, Theorem 3.4 already
characterises this structure completely; the counts from the finite enumerations serve only
as an independent calibration source and are not used as hypotheses in later theorems.





                                      15

<!-- page 16 -->

4  Product Measures:  Bias Law,  Sharpness, and
    Shortfall

4.1  Weighted Fibers and Bias

This section replaces the uniform measure by the product probability measure µ = µ1 ×
· · · × µn, where each µi is a probability distribution on Fq, not required to be uniform.
For the i-th coordinate define the bias δi = 1 −maxa∈Fq µi(a). The meaning of this
quantity is:  if a degree-one factor vanishes at the heaviest atom of that coordinate, its
probability of taking a nonzero value on that coordinate is δi; if the root is not at the
heaviest atom, the nonzero probability is larger.  Hence δi  is the worst-case nonzero
probability of that coordinate for any nontrivial degree-one factor. Under the uniform
distribution, maxa µi(a) = 1/q and δi = (q −1)/q = β; under a non-uniform distribution,
maxa µi(a) > 1/q, so δi < β. If δi = 0, then µi concentrates on a single point (a degenerate
coordinate), and the heaviest atom has mass one.
   Order the biases non-decreasingly as δ(1) ≤· · · ≤δ(n). Note that δi ≤β < 1, so the
smaller the bias, the more easily that coordinate is squeezed by a single degree-one factor
into a smaller nonzero probability; under a product measure, the worst-case degree-r
multilinear function chooses the r coordinates with the smallest biases and puts a degree-
one factor on each, and this point is attained by construction in Theorem 4.3. In proving
the lower bound one must handle the case that the coordinates actually occurring in
the function need not be the ones with the smallest biases; the device is to choose any
occurring coordinate in the induction, then compare its bias with its position in the
ordering:  if it lies among the first r, the product equals the product of the first r biases;
if it lies after the r-th, its bias is at least δ(r), and the first r−1 biases among the remaining
coordinates still suffice, so the product is at least the product of the first r biases.

Lemma 4.1 (Weighted fiber dichotomy). Let f be a nonzero multilinear polynomial on
Fn  q , fix coordinate i, and write f = f0 + xif1. Denote by µ(i) the product measure on all
coordinates except the i-th, and let f1(y) be the value of the linear coefficient at y ∈Fn−1q    .
Then for each fixed y, if f1(y)̸ = 0, the equation f(y, t) = 0 has exactly one root in t ∈Fq,
so the conditional nonzero probability is 1 −µi(ti(y)) ≥δi, where ti(y) = −f0(y)/f1(y);
if f1(y) = 0, the conditional nonzero probability is 0 or 1, both nonnegative. Hence

                       Pr[f(x)̸ = 0] ≥δi · Pr    = 0].                             µ                      µ(i)[f1(y)̸

Status:  Proved.  Meaning preserved: an exact count or structural description of a
finite object; the number is decided by explicit parameters and carries no computational-
hardness assertion. Easily misread as: reading the counting formula as a hardness proof,
or reading an asymptotic condition as a numerical approximation for small parameters.

Proof. Fix y.  If f1(y)̸ = 0, then t 7→f(y, t) = f0(y) + tf1(y) is a nontrivial degree-one
function on Fq, with unique zero ti(y) = −f0(y)/f1(y).  Hence the probability that t
makes f(y, t)̸ = 0 is 1 −µi(ti(y)) ≥1 −maxa µi(a) = δi. If f1(y) = 0, then f(y, t) = f0(y)
is the same for all t; the conditional nonzero probability is 1 when f0(y)̸ = 0 and 0 when
f0(y) = 0, always at least 0. Averaging y under µ(i) gives Prµ[f̸ = 0] ≥δi Pr[f1̸ = 0].

   The difference between Lemma 4.1 and Lemma 2.3 lies only in the second term:
under the uniform measure the part with f1(y) = 0 and f0(y)̸ = 0 enters the exact count


                                      16

<!-- page 17 -->

through q nonzero points, while it is dropped in the lower bound as well; under a product
measure this part is nonnegative, so the lower bound still holds. The equality condition
of Lemma 4.1 is more complex: besides requiring f0 to vanish on Z(f1), it requires each
root ti(y) to be a heaviest atom of µi (when f1(y)̸ = 0), and f0(y) = 0 when f1(y) = 0.
Since the heaviest atoms need not be unique, the precise form of an equality function
depends on the measure; this paper needs only the reliability of the lower bound and
does not pursue a pointwise equality classification, giving the attaining construction only
in Theorem 4.3.

4.2  The Mass–Degree Law for Product Measures

Theorem 4.2 (Product-measure law). Let q be a prime power, let µ = µ1 × · · · × µn
be a product probability measure on Fnq , and order the biases δi = 1 −maxa µi(a) non-
decreasingly as δ(1) ≤· · · ≤δ(n).  Let f be a nonzero multilinear polynomial on Fnq of
degree at most r (0 ≤r ≤n). Then

                                                                  r
                           Pr[f(x)̸ = 0] ≥ Y δ(j),
                                  µ
                                                  j=1

where the empty product is taken to be 1.  If deg f = r, the bound still holds for fixed r;
if deg f < r, the right-hand side is no larger than the bound written at deg f, since an
extra factor at most one has been multiplied in, so the same formula holds for “degree at
most r”.

Status: Proved. Meaning preserved: a conditional statement; the conclusion holds only
within the stated hypotheses, and is not inherited once the hypotheses fail. Easily misread
as: treating the hypotheses as holding generally, or continuing to cite the statement in a
range where the hypotheses fail.

Proof. Induct on r. When r = 0, f is a nonzero constant (degree 0), Pr = 1, and the
empty product is 1. If some bias is zero, the right-hand side contains a zero (if r ≥1 and
the smallest bias is zero), and the inequality gives nonzero probability at least 0, trivially
true; hence below assume all δi > 0, or keeping the zero in the product comparison causes
no problem. If deg f = 0, then f is a nonzero constant, Pr = 1 and the conclusion holds.
Below assume deg f ≥1; choose a coordinate i appearing in f, and write f = f0 + xif1.
Since i occurs, f1 is a nonzero multilinear polynomial of degree at most r−1 (if deg f ≤r).
By Lemma 4.1,
                          Pr[f̸ = 0] ≥δi Pr  = 0].                                µ                   µ(i)[f1̸

Apply the induction hypothesis to the product measure on the remaining n−1 coordinates
and the polynomial f1 (degree at most r −1), to obtain


                                                 r−1
                                                   µ(i)[f1̸Pr  = 0] ≥ Y δ′(j),                                                 j=1

where δ′(1) ≤· · · ≤δ′(n−1) are the ordered biases after deleting the i-th coordinate.  It
remains to compare δi Qr−1j=1 δ′(j) with Qrj=1 δ(j).  If δi ranks among the first r of the full
ordering (ties allowed, any ordering chosen), then after deleting it the first r−1 remaining
biases are exactly the first r original biases except for δi, so the products are equal. If δi



                                      17

<!-- page 18 -->

ranks after the r-th, then the first r −1 remaining biases are the original first r −1, and
δi ≥δ(r), so
                               r−1           r−1          r
                                    δi Y δ(j) ≥δ(r) Y δ(j) = Y δ(j).
                                j=1           j=1       j=1
Both cases give the required lower bound.

   The statement of Theorem 4.2 deliberately says “degree at most r” rather than “degree
exactly r”, because in the induction the degree of f1 may be strictly smaller than r −1 (if
the chosen occurring coordinate appears only in low-degree monomials). After proving
the statement for “degree at most r”, the same r serves directly for functions of degree
exactly r; for a function of degree d < r, taking r = d gives the stronger bound Qdj=1 δ(j),
and Qdj=1 δ(j) ≥ Qrj=1 δ(j) (since each δ ≤1), so the two phrasings agree. A reader
concerned only with degree-r functions may read the theorem as “it holds for degree-r
functions, and the proof works simultaneously for functions of degree at most r”.
   Theorem 4.2 degenerates under the uniform measure µi = UFq to δi = β for all
i, hence Pr[f̸ = 0] ≥βr, agreeing with Theorem 3.1; at this point the lower bound
coincides exactly with the uniform theorem, but the proof of Theorem 4.2 does not rely
on equality rigidity, so it applies to any product measure.  If the coordinate biases are
not all equal, the constant is decided by the product of the r smallest biases, not by the
product of all coordinate biases.  For example, with n = 3, r = 2, the bound is 0.25
when δ = (0.5, 0.5, 0.5); it is 0.05 when δ = (0.1, 0.5, 0.5), attained by a product putting
a degree-one factor on the first coordinate and one on the second or third; it is 0.01 when
δ = (0.1, 0.1, 0.5), attained by a product putting a degree-one factor on each of the first
two coordinates. This selection rule is written out as a construction in Theorem 4.3.

4.3  Sharpness and Attainable Constant

Theorem 4.3 (Sharpness for product measures). Under the hypotheses of Theorem 4.2,
for each 1 ≤r ≤n there exists a nonzero multilinear polynomial fr of degree exactly r
such that
                                                                  r
                           Pr[fr(x)̸ = 0] = Y δ(j).
                                 µ
                                                   j=1
Hence the constant of Theorem 4.2 is exact and optimal, and attainable simultaneously
for all r.

Status: Proved.  Meaning preserved:  existence of the stated object under the given
hypotheses; existence itself carries no constructivity or uniqueness.  Easily misread as:
reading it as explicitly constructible, computable, or unique.

Proof. Take the r coordinates with the smallest biases, denote their indices i1, . . . , ir,
corresponding to δ(1), . . . , δ(r). For each j = 1, . . . , r, choose an atom aj at which µij(aj) =
maxa µij(a) (the heaviest atoms need not be unique; choose any one), and define the
degree-one factor lj(x) = xij −aj. Since the coordinates are distinct, the variable supports
of the lj are each the singleton {ij}, pairwise disjoint, so fr = Qrj=1 lj is a multilinear
polynomial of degree r. On coordinate ij, lj̸ = 0 exactly when xij̸ = aj, whose probability
is 1 −µij(aj) = δij = δ(j). Events on different coordinates are independent, so Prµ[fr̸ =
0] = Qrj=1 δ(j).

   The construction of Theorem 4.3 proves not only that the constant is attainable,
but that the attaining function is a product of coordinatewise degree-one factors; for a


                                      18

<!-- page 19 -->

general product measure, whether every equality function admits such a coordinatewise
decomposition depends on the uniqueness of the heaviest atoms and on the pointwise
satisfaction of the equality condition in Lemma 4.1.  This paper does not expand the
full equality classification for general product measures in Chapter 4, leaving it as part
of residual V-1; for the uniform measure, Theorem 3.4 of Chapter 3 already gives the
complete equality rigidity, because under the uniform distribution non-uniqueness of the
heaviest atom creates no extra branch, and the kernel lemma for q ≥3 forces the product
structure into disjoint-support form. Note for the reader: “attainable” in Theorem 4.3
and “equality class” in Theorem 3.4 are conclusions of two different strengths; the former
gives only the existence of a construction attaining the optimal constant, while the latter
gives the complete characterisation of all equality functions.
   For a degenerate coordinate δi = 0, the construction of Theorem 4.3 gives zero prob-
ability: if a coordinate with δ(1) = 0 is chosen, the heaviest atom has probability one, the
factor vanishes identically on that coordinate, the product vanishes identically, and the
nonzero probability is 0, exactly equal to the right-hand side. Here the zero polynomial
does not participate in the reading, but the factor xi −ai is itself a nonzero polynomial; it
only has zero probability of vanishing under µi. This shows that the probability language
of Theorems 4.2 and 4.3 allows degenerate coordinates, whereas the uniform language of
Theorem 3.1 does not (under the uniform distribution δi = β > 0). The density-floor
bound of Chapter 7 excludes such degenerate extremes and treats arbitrary measures
with a positive lower bound everywhere.

4.4  Which Product Measure Preserves the Uniform Constant

Theorem 4.4 (Measure-class characterisation). Let µ = µ1 × · · · × µn be a product
probability measure on Fnq . Then the following two statements are equivalent:  first, for
every r ∈{1, . . . , n} and every nonzero multilinear f (with deg f = r), Prµ[f̸ = 0] ≥
((q −1)/q)r; second, every coordinate distribution µi is the uniform distribution on Fq.

Status: Proved. Meaning preserved: a conditional statement; the conclusion holds only
within the stated hypotheses, and is not inherited once the hypotheses fail. Easily misread
as: treating the hypotheses as holding generally, or continuing to cite the statement in a
range where the hypotheses fail.

Proof.  If every µi is uniform, then δi = 1 −1/q = (q −1)/q, and Theorem 4.2 gives the
required inequality directly. Conversely, suppose the distribution µj of some coordinate
j is not uniform. Since the probabilities of the q atoms of µj sum to 1, if they are not all
equal to 1/q, then maxa µj(a) > 1/q, hence δj = 1 −maxa µj(a) < 1 −1/q = (q −1)/q.
Take aj to be a heaviest atom of µj, and define the degree-one polynomial f(x) = xj −aj.
This is a nonzero multilinear polynomial of degree r = 1; its zero set is exactly xj = aj,
so Prµ[f̸ = 0] = δj < (q −1)/q, and the first statement fails at r = 1. Hence the first
statement forces every coordinate to be uniform.

   Theorem 4.4 shows that the condition “the uniform constant holds for all degrees”
is so strong within the product-measure class that it allows only the uniform measure
itself; one does not even need to check all r, checking r = 1 suffices. This contrasts with
Chapter 3, where the uniform measure attains βr for every r: the uniform measure is
both the source of the lower bound and the unique point in the product-measure class
at which the same constant βr holds for all degrees. If the condition is relaxed to “there
exists a constant Cr depending only on r”, then almost any product measure may take


                                      19

<!-- page 20 -->

Cr = Qrj=1 δ(j); hence the rigidity of Theorem 4.4 comes from “the constant must be the
uniform constant ((q −1)/q)r”, not from “a constant exists”.
   From the other direction, if all coordinates are equal but non-uniform, for example
each coordinate takes the same distribution with bias δ < β, then Theorem 4.2 gives the
constant δr, smaller than βr and diverging from it exponentially in r; Theorem 4.5 will
write the single-coordinate departure case as an exact constant ratio. The conclusion of
Theorem 4.4 also shows that a product measure non-uniform on only a few coordinates
still breaks the uniform constant, although for large r the position of failure may be in-
terleaved by the biases of the non-uniform and uniform coordinates; the single-coordinate
shortfall law gives the cleanest failure form.

4.5  The Single-Coordinate Shortfall Law
Theorem 4.5 (Single-coordinate shortfall law). Let µ = µ1 × U n−1, where µ1 is the
distribution on the first coordinate and the remaining n −1 coordinates are all uniform
on Fq. Write δ = δ1 = 1 −maxa µ1(a), β = (q −1)/q. Then for each 1 ≤r ≤n, the
infimum of the nonzero probability over all nonzero multilinear f (with deg f ≤r) is

                                    inf   Pr[f(x)̸ = 0] = δ · βr−1,
                                      f̸=0, deg f≤r µ

and this infimum is attained by a product putting a degree-one factor rooted at the heaviest
atom on the first coordinate, then one degree-one factor on each of the remaining r −1
coordinates.  Relative to the uniform constant βr, the exact shortfall ratio is δ/β; in
particular, as long as δ < β, the uniform constants for all r ≥1 degrade simultaneously
by the same ratio.

Status: Proved. Meaning preserved: a conditional statement; the conclusion holds only
within the stated hypotheses, and is not inherited once the hypotheses fail. Easily misread
as: treating the hypotheses as holding generally, or continuing to cite the statement in a
range where the hypotheses fail.

Proof. The biases of all other coordinates are β.  Since δ ≤β, the ordered biases are
δ, β, . . . , β (if δ = β, all are β), and the product of the first r biases is δβr−1. Theorem 4.2
then gives Pr[f̸ = 0] ≥δβr−1 for any nonzero multilinear f of degree at most r. On the
other hand, take a1 to be a heaviest atom of µ1, l1 = x1 −a1; then choose any r −1
distinct coordinates i2, . . . , ir among the remaining coordinates, and take a degree-one
factor  lj = xij −bj on each (bj arbitrary, since under the uniform distribution every
degree-one factor has nonzero probability β).  Let f = Qrj=1 lj. The factor supports
are pairwise disjoint, and f is a multilinear polynomial of degree r; under µ its nonzero
probability is δ ·βr−1. Lower bound and construction agree, and taking the infimum gives
the equality.

   In Theorem 4.5, if δ = 0, namely the first coordinate degenerates to a single point, the
infimum is 0: take l1 = x1 −a1, which vanishes identically on the support point, and the
product vanishes identically.  If δ = β, the first coordinate is uniform, and the infimum
returns to βr, agreeing with Theorem 4.4. For a general multi-coordinate non-uniform
situation, the infimum is still the product of the r smallest biases of Theorem 4.2; the value
of Theorem 4.5 is that it translates “one coordinate departs” into a clean ratio factor,
and proves that failure occurs simultaneously on all degrees r, rather than appearing only
at some high degree. This answers the quantitative question of how a single coordinate
breaks the constant: the damage is not asymptotic, but an exact multiplicative shortfall.


                                      20

<!-- page 21 -->

   Comparing Theorem 4.5 with the table of Theorem 1.1, the four theorems of Chapter 4
carry different roles: Theorem 4.2 gives the lower bound for a general product measure,
Theorem 4.3 proves the bound attainable and hence optimal, Theorem 4.4 characterises
the measure class preserving the uniform constant, and Theorem 4.5 gives the complete
shortfall when a single coordinate departs. Together they close the question of how the
mass reading varies with the bias under product independence; non-product dependent
measures are outside this chapter and are left to Chapter 7, where the density floor and
the pairwise-independence counterexample handle the boundary.


5  Hyperplane Capacity and Lattice Counting

5.1  Exact Capacity of Independent Hyperplane Families

Theorem 5.1 (Independent hyperplane capacity). Let H1, . . . , Hk be affine hyperplanes
in Fnq , defined respectively by nontrivial affine linear forms l1, . . . , lk: Hj = {x ∈Fnq  :
lj(x) = 0}. If the normal vectors a1, . . . , ak are linearly independent (equivalently, k ≤n
and rank(a1, . . . , ak) = k), then the complement of the union E = Skj=1 Hj has size

                               |Fnq \ E| = (q −1)kqn−k,

and the union mass and complement mass are respectively µ(E) = 1 −((q −1)/q)k and
1 −µ(E) = ((q −1)/q)k.

Status: Proved. Meaning preserved: a conditional statement; the conclusion holds only
within the stated hypotheses, and is not inherited once the hypotheses fail. Easily misread
as: treating the hypotheses as holding generally, or continuing to cite the statement in a
range where the hypotheses fail.

Proof. Define the affine map L  : Fnq →Fkq, L(x) = (l1(x), . . . , lk(x)).  Its linear part
consists of the normal vectors a1, . . . , ak and has rank k, so the linear part of L is of full
rank, hence L itself is surjective: for every y ∈Fkq, the equation L(x) = y has a solution,
and the solution set is an affine subspace of dimension n −k, of size exactly qn−k. A
point x lies in no Hj exactly when lj(x)̸ = 0 for every j, that is, L(x) ∈(F∗q)k; the latter
contains (q −1)k vectors. Each such value has qn−k preimages, so the complement size is
(q −1)kqn−k. Dividing by qn gives the mass formula.

   The hypothesis of Theorem 5.1 is linear independence of the normal vectors of the
affine linear forms, not pairwise distinctness of the zero-set hyperplanes.  If two hyper-
planes are parallel but distinct, their normal vectors are proportional, the rank is smaller
than the number of hyperplanes, and the family is not independent; in that case the
complement size is no longer (q −1)2qn−2. For example, in F2q the union of two distinct
parallel lines x = 0 and x = 1 contains 2q points, the complement contains q(q −2)
points, while the independent formula gives (q −1)2 = q2 −2q + 1; the two differ by 1.
The surjectivity argument of the formula relies on the full rank of the linear part of L; in
the parallel case the rank is 1, and it cannot be used. At q = 2, two distinct parallel lines
are complementary, the union covers the whole space, and the complement is empty, the
boundary case q(q −2) = 0.
   Theorem 5.1 also explains why an independent hyperplane union may appear on the
equality curve of the mass and degree readings, yet need not correspond to a multilinear


                                      21

<!-- page 22 -->

equality function.  If k = r and the normal vectors are linearly independent, the union
mass is indeed 1 −βr, equal to the upper bound on the zero-set mass in Theorem 3.1;
however, if the supports of these linear forms overlap, Theorem 3.4 says their product
does not belong to the multilinear layer, so although the union attains the mass upper
bound, it cannot be represented by a quadratic or higher-degree multilinear function of
that product. Taking the two non-parallel lines of F23 as an example, the normals are
independent, Theorem 5.1 gives union mass 5/9, attaining the degree-r = 2 mass upper
bound; but Section 3.5 already noted that the union of these two lines is not the zero set
of any quadratic multilinear function, and its indicator is +∞(in the multilinear layer
sense). Hence “the mass upper bound is attainable” and “the multilinear indicator is
finite and equal to r” are problems at two different levels and must not be conflated; the
indicator sandwich of Theorem 6.2 will write this distinction as an exact condition.

5.2  Intersection-Lattice Möbius Counting for Arbitrary Config-
     urations

For a general affine hyperplane family, the complement size is no longer decided by the
normal-vector rank alone, but by the whole intersection lattice. The exact count for an
arbitrary finite arrangement is written below as an inclusion–exclusion formula, named
the intersection-lattice Möbius count. Let A = {H1, . . . , Hk} be a finite set of distinct
affine hyperplanes in Fnq , and V = Fnq . Let L(A) be the set of all nonempty intersections
of members of A, together with V (corresponding to the empty subfamily), namely

             L(A) = {V } ∪ \ Hj : B ⊆{1, . . . , k}, \ Hj̸ = ∅  .
                                j∈B                     j∈B

For each X ∈L(A), define the coefficient
                            cX = X    (−1)|B|,
                                                    B⊆{1,...,k}
                        T j∈B Hj=X
where the intersection of the empty subfamily B = ∅is counted as V , so cV = 1.
The coefficient cX  is the value of the intersection-lattice Möbius function µ(V, X) on
the intersection semilattice given by the hyperplanes; the proof below proceeds directly
by inclusion–exclusion and does not rely on an external theorem of intersection-lattice
theory. References [6, 7, 8, 9] give the systematic source of this finite-field method and
the characteristic-polynomial framework.

Theorem 5.2 (Intersection-lattice Möbius count). In the notation above, assume A has
                          S H∈A H. Thenno repeated hyperplanes, and let U = Fnq \
                                |U| = X  cX qdim X,
                                      X∈L(A)

where dim X  is the dimension of the affine subspace X; equivalently, the mass of the
union is 1 −q−n PX∈L(A) cXqdim X. This formula holds for any finite affine hyperplane
family, without assuming independent normals and without assuming a centrally symmet-
ric arrangement.

Status:  Proved.  Meaning preserved: an exact count or structural description of a
finite object; the number is decided by explicit parameters and carries no computational-
hardness assertion. Easily misread as: reading the counting formula as a hardness proof,
or reading an asymptotic condition as a numerical approximation for small parameters.


                                      22

<!-- page 23 -->

Proof. For each point x ∈Fnq , write S(x) = {j ∈{1, . . . , k} : x ∈Hj}. The point x lies
in the complement U exactly when S(x) = ∅. By the binomial identity, for any finite set
S,
            X (−1)|B| = 1S=∅.
                            B⊆S

Therefore
                               |U| = X X  (−1)|B|.
                                                 x∈Fnq B⊆S(x)

Exchanging the order of summation gives

                            |U| = X   (−1)|B| \ Hj ,
                                               B⊆{1,...,k}       j∈B

where the intersection of the empty subfamily B = ∅is Fnq , of size qn; if the intersection
of some nonempty subfamily is empty, that term is zero. For each nonempty intersection
X, the alternating sum over all subfamilies B satisfying T j∈B Hj = X is exactly cX; the
empty-intersection term contributes nothing, and the term X = V  is given by B = ∅.
Finally, every nonempty affine subspace X contains qdim X points, and substitution gives
|U| = PX∈L(A) cXqdim X.

   The proof of Theorem 5.2 uses only inclusion–exclusion and the point-count formula
for affine subspaces over a finite field, so it depends neither on the size of q nor on the rank
of the arrangement. Theorem 5.1 is its special case: when the normals of A are linearly
independent, the intersection lattice is isomorphic to the subset lattice, X corresponding
to some subfamily B has dim X = n −|B|, and cX = (−1)|B|; hence

                        |U| = X(−1)|B|qn−|B| = (q −1)kqn−k.
                          B

When the normals are dependent, different subfamilies may intersect in the same X, and
the coefficient cX is no longer a simple sign but may take an absolute value greater than
one; this is the algebraic root of the rank insufficiency for q > 2.
   As a characteristic-polynomial form, Theorem 5.2 may be written

                              χA(t) = X  cXtdim X,
                                       X∈L(A)

and the complement point count is χA(q). This polynomial decides the number of regions
in real hyperplane arrangements and decides the complement point count over a finite
field; the Zaslavsky theorem and the finite-field method of Athanasiadis discuss these
two directions respectively [6, 7]. This paper uses only the finite-field count and does
not carry the real-region formula over; it may be noted that the same intersection-lattice
coefficients control both counts, showing that “capacity is decided by the intersection
lattice, not by the rank” is not a finite-field special case. For q = 2, the value χA(2) can
only make the complement empty or the affine subspace of the solution set of the linear
system, of size 2n−ρ, so it appears to depend only on the rank; for q > 2, χA(q) has more
possible values, and the rank information is insufficient.





                                      23

<!-- page 24 -->

5.3  Forcing Counterexample to Rank Sufficiency
Theorem 5.3 (Rank insufficiency). In F23, take the three affine hyperplanes through the
origin H1 = {x = 0}, H2 = {y = 0}, H3 = {x + y = 0}. Their normal vectors are
respectively (1, 0), (0, 1), (1, 1), of rank 2. Then the union E = H1 ∪H2 ∪H3 contains 7
points, the complement contains 2 points, and µ(E) = 7/9. If one applied the independent
formula with normal-vector rank 2, one would get 1 −((3 −1)/3)2 = 5/9; the two differ
by 2/9. Hence for q > 2, the mass of a union of affine hyperplanes cannot be decided
from the normal-vector rank alone.

Status: Proved. Meaning preserved: a conclusion with explicit applicability conditions;
it holds only within the stated model and parameter range, and is not inherited beyond
that range.  Easily misread as:  reading it as an unconditional assertion valid for all
models, or reading a lower bound as an exact value.

Proof. F23 has 9 points in total. E is the union of three lines through the origin: each line
contains 3 points, the three lines meet pairwise only at the origin, so |E| = 3·3−3·1+1 = 7
(or enumerate directly). The complement consists of points lying on no line, namely
points satisfying x̸ = 0, y̸ = 0, x + y̸ = 0; check the four points of F∗3 × F∗3 one by one: for
(1, 1), x + y = 2̸ = 0; for (1, 2), x + y = 0; for (2, 1), x + y = 0; for (2, 2), x + y = 1̸ = 0.
Hence only (1, 1) and (2, 2) lie in the complement, |U| = 2, and µ(E) = 7/9. The normal
vectors (1, 0), (0, 1), (1, 1) have rank 2, since the third is the sum of the first two; the
rank-2 value of the independent formula is 5/9, and the gap is 7/9 −5/9 = 2/9.


       x = 0


                                    (2, 2)





                           (1, 1)
                        x + y = 0


        y = 0

Figure 5.1: The three lines through the origin in F23: blue points are the seven union points,
orange points the two complement points (1, 1) and (2, 2); the normal-vector rank is 2 but the
union mass is 7/9, not 5/9.



                                      24

<!-- page 25 -->

   This counterexample also illustrates the difference between “repetition adds no ca-
pacity” and “dependence may add capacity”. Repeating the same hyperplane of course
changes neither the union nor the complement; but adding a new hyperplane whose
normal vector lies in the span of the existing normal vectors may cut off part of the
complement of the original union, thereby changing the capacity. In Theorem 5.3, the
complement of the union of H1 and H2 is the 4 points with x̸ = 0 and  y̸ = 0 (union
mass 5/9); after adding H3 = {x + y = 0}, the complement drops to 2 points (union
mass 7/9). Hence “same rank implies same capacity” fails; “repeating a hyperplane adds
no capacity” covers only exactly identical hyperplanes, not distinct hyperplanes with
dependent normals.   If one tried to repair the rank formula by adding a consistency
condition to the normal rank, the three lines of this counterexample all pass through
the origin, and the system l1 = l2 = l3 = 0 is visibly consistent by definition, so the
contradiction remains; the repair cannot rely on adding a mere consistency assumption.
   At q = 2, the rank formula holds because the only nonzero value of F2 is 1.  For
a family of normal-vector rank ρ, the complement condition lj(x)̸ = 0 is equivalent to
lj(x) = 1 for all j; this is an affine linear system in x, whose solution set is either empty
(the union covers the whole space, mass 1) or an affine subspace of dimension n −ρ,
of size 2n−ρ, so the union mass is 1 −2−ρ. For q > 2, lj(x)̸ = 0 allows q −1 nonzero
values, and the complement is a union of solution sets of several affine linear systems,
whose overlap depends on all linear relations among the linear forms, not only on the
dimension spanned by the normal vectors. The coefficient cX of Theorem 5.2 is precisely
the quantity recording all these overlap relations; Theorem 5.3 is its smallest nontrivial
sample.
   Linking Theorem 5.3 to the indicator of Chapter 6, the gap between the mass reading
and the degree reading can also be seen. H1 ∪H2 ∪H3 has 7 zeros in F23, mass 7/9; if it
were the zero set of some multilinear polynomial f, then deg f would be at most 2 (the
multilinear functions over F23 have n = 2 variables). But the zero sets of all multilinear
functions over F23 are already enumerated in the comparison data of Proposition 6.4: the
representable zero-set sizes are only 0, 2, 3, 5; there is no 7. Hence although the union
attains mass 7/9, it is not representable in the multilinear layer, and its indicator is
+∞. This shows that the intersection-lattice formula for hyperplane capacity and the
representability of multilinear zero sets are two sets of language: the former holds for
any hyperplane family, the latter requires the zero set to be exactly all zeros of some
multilinear function. Chapter 6 will formalise the latter language through the indicator.


6  Indicator, Equality Curve, and Attainable Domain

6.1  The Multilinear Indicator
Definition 6.1 (Multilinear indicator). Let E ⊆Fnq . Define the multilinear indicator
indq(E) of E as the least degree among all nonzero multilinear polynomials f satisfying
Z(f) = E; if no such f exists, convention indq(E) = +∞. The indicator of the empty
set E = ∅is 0, because the nonzero constant 1 is a degree-zero multilinear polynomial
with empty zero set. The indicator of the whole space Fnq  is +∞, because if a nonzero
multilinear f vanished at every point, Lemma 2.2 would make f the zero polynomial, a
contradiction.
   Definition 6.1 differs from the indicator of general polynomial interpolation:  over


                                      25

<!-- page 26 -->

F2 every subset has a unique multilinear indicator polynomial, and the indicator  is
always finite and at most n; over Fq (q ≥3), the multilinear function space has only
2n functions while there are 2qn subsets, so a large number of subsets have indicator +∞.
Proposition 6.4 gives the exact comparison of 3280 against 227 at n = 3, q = 3. Allowing
+∞is not a notation to dodge the problem; it brings “non-representable sets” into the
same inequality framework:  if indq(E) = +∞, the exponential form 1 −µ(E) ≥βd is
interpreted via β∞= 0 as 1 −µ(E) ≥0, automatically true; in the logarithmic form
d ≥logq/(q−1)(1/(1 −µ(E))), the left side is +∞, the right side is finite when µ(E) < 1
and +∞when E is the whole space, so it holds as well. In this way a non-representable
set is not miscounted as having some finite degree.
   The indicator has monotonicity of a restricted kind:  if E ⊆F, any nonzero mul-
tilinear f with Z(f) = F also vanishes on E, so Z(f) contains E rather than equal
to E; monotonicity needs more careful treatment, because Z(f) = F does not imply
Z(f) = E.  For the multilinear indicator one cannot directly carry over the general-
polynomial monotonicity that “indicator does not increase under subset inclusion”; the
correct relation is:  if E ⊆F and E is indicated by f while F is indicated by g, then the
zero set of the product fg is E ∪F, not E. Hence this chapter does not use the erroneous
monotonicity, only the direct sandwich of Theorem 6.2 and the equality classification of
Theorem 6.3. This is a different language from the inclusion monotonicity common in
the general-polynomial indicator literature, and the reader should keep them distinct.

6.2  Sharp Sandwich between Mass and Indicator
Theorem 6.1 (Mass–indicator sandwich). Let q be a prime power, E ⊆Fnq , write µ(E) =
|E|/qn, and d = indq(E). If d < +∞, then

                                              q −1  d
                             1 −µ(E) ≥                ,
                                                q

equivalently µ(E) ≤1 −((q −1)/q)d; when µ(E) < 1, also equivalently

                                           1
                          d ≥logq/(q−1)                    .
                                        1 −µ(E)

If d = +∞, the exponential form 1−µ(E) ≥βd is interpreted via β∞= 0 as 1−µ(E) ≥0,
automatically true; the left side of the logarithmic form d ≥logq/(q−1)(1/(1 −µ(E))) is
+∞, the right side finite or +∞, so it holds automatically as well.

Status: Proved. Meaning preserved: a conditional statement; the conclusion holds only
within the stated hypotheses, and is not inherited once the hypotheses fail. Easily misread
as: treating the hypotheses as holding generally, or continuing to cite the statement in a
range where the hypotheses fail.

Proof.  If d < +∞, take the nonzero multilinear polynomial attaining the definition,
satisfying Z(f) = E and deg f = d. Then V (f) = Fnq \ E, so Pr[f(x)̸ = 0] = 1 −µ(E).
By Theorem 3.1, Pr[f̸ = 0] ≥((q−1)/q)d, hence 1−µ(E) ≥((q−1)/q)d. Take logarithms
to the base q/(q −1) > 1 on both sides:

                                                     q −1  d
                     logq/(q−1)(1 −µ(E)) ≥logq/(q−1)       = −d,
                                                       q


                                      26

<!-- page 27 -->

noting that ((q −1)/q)d = (q/(q −1))−d, so the log value is −d; rearranging gives d ≥
logq/(q−1)(1/(1−µ(E))). A more direct writing is to take reciprocals and then logarithms:

      q −1  d                     q    d      1                         1
        ≤1 −µ(E) ⇒      ≥     ⇒d ≥logq/(q−1)                    .
        q                       q −1     1 −µ(E)                  1 −µ(E)



   Theorem 6.2 binds the two readings into one sharp sandwich: the larger the mass, the
higher the lower bound on the indicator; conversely, given the indicator d, the zero-set
mass cannot exceed 1 −βd. For d = 0, E = ∅, µ(E) = 0, right-hand side 0, equality.
For d = 1, E is an affine hyperplane, µ(E) = 1/q, 1 −µ(E) = β, equality. For d = 2 and
q ≥3, take E to be the union of a vertical line and a horizontal line (disjoint supports),
µ(E) = 1 −β2, equality; if one takes the union of two slanted lines, although the mass is
also 5/9 (q = 3), Section 5.2 already noted that it is not representable in the multilinear
layer, so its indicator is +∞and it does not lie on the equality curve.
   The equality condition of Theorem 6.2 is the direct translation of the equality rigidity
of Chapter 3. If E is indicated by a degree-d multilinear f and Theorem 6.2 holds with
equality, then 1 −µ(E) = βd, namely |V (f)| = (q −1)dqn−d; by Theorem 3.4 (q ≥3),
f is a product of d nontrivial affine linear forms with pairwise disjoint supports (overall
scalar allowed), so E is a union of d affine hyperplanes with pairwise disjoint supports.
Conversely,  if E  is a union of d disjoint-support affine hyperplanes, the product f of
Theorem 3.2 satisfies Z(f) = E, deg f = d, and Pr[f̸ = 0] = βd, so Theorem 6.2 holds
with equality and indq(E) = d (the lower bound d cannot be smaller). This equivalence
chain is written formally in the next theorem.

6.3  Rigid Form of the Equality Curve
Theorem 6.2 (Equality-curve rigidity). Let q ≥3, E ⊆Fnq , and d = indq(E) < +∞,
d ≥1. Then Theorem 6.2 holds with equality (namely µ(E) = 1 −((q −1)/q)d) if and
only if there exist d nontrivial affine linear forms l1, . . . , ld, with pairwise disjoint variable
supports, such that E = Sdj=1 Hlj. Equivalently, f = c Qdj=1 lj is the indicator polynomial
of E, of degree exactly d. For d = 0, equality holds only at E = ∅.

Status: Proved. Meaning preserved: the two-direction equivalence stated in “equality-
curve rigidity”; both directions hold within the stated class, and dropping either direction
leaves only a one-way implication. Easily misread as: using one of the two directions alone
as a sufficient condition.

Proof. Sufficiency follows directly from the proof of Theorems 3.2 and 6.2: the product
f = Q lj has zero set E, degree d, and |V (f)| = (q −1)dqn−d, so 1 −µ(E) = βd and
indq(E) ≤d; Theorem 6.2 gives indq(E) ≥logq/(q−1)(1/(1 −µ(E))) = d, hence indq(E) =
d and equality holds. Necessity: assume equality, take the nonzero multilinear f attaining
the indicator, deg f = d, Z(f) = E. Then |V (f)| = qn(1 −µ(E)) = (q −1)dqn−d, namely
f attains equality in Theorem 3.1. By Theorem 3.4 (q ≥3), f = c Qdj=1 lj with pairwise
disjoint supports; its zero set is the union. When d = 0, E = ∅, and equality is immediate
by definition.

   The equality curve of Theorem 6.3 consists of “unions of disjoint-support hyper-
planes”, not of “unions of arbitrary independent hyperplanes”. This distinction already
appears at q = 3, n = 2: the union of two non-parallel lines has mass 5/9, agreeing with

                                      27

<!-- page 28 -->

the equality value for d = 2 by the mass reading, but they are not a disjoint-support
product, so the indicator is +∞(if one forcibly seeks a quadratic multilinear function
with the union as zero set, solving the linear system gives the zero solution). Theorem 6.3
says that a set on the equality curve must satisfy two conditions at once: it attains the
mass upper bound, and it is multilinearly representable; the latter forces disjoint supports
for q ≥3. The enumeration table in Section 6.4 lists the equality rows at n = 3, q = 3
separately, and the reader may check row by row: d = 0 for zero-set size 0 (1 set), d = 1
for size 9 (39 hyperplanes), d = 2 for size 15 (81 disjoint-support unions), d = 3 for size
19 (27 unions of three coordinate hyperplanes).
   For a non-representable set, Theorem 6.3 does not apply, but Theorem 6.2 still holds
with right side +∞.  Take the union E of the three lines through the origin in F23,
µ(E) = 7/9;  if one pretended d = 2, one could compute 1 −β2 = 5/9̸ = 7/9, and
7/9 > 5/9, contradicting the upper bound µ ≤1 −βd; in fact d = +∞, the upper
bound is 1, and 7/9 ≤1 holds. This shows that the “mass upper bound” of Theorem 6.2
loosens automatically on non-representable sets, and only allowing the indicator to take
+∞produces no contradiction. If one wrongly defined the indicator as “the least d such
that µ(E) ≤1 −βd”, one would force a finite d onto a non-representable set and hide
the representation-layer problem; the definition of this paper and the enumeration of
Proposition 6.4 are designed to avoid this confusion.

6.4  Full Enumeration of the Attainable Domain at n = 3, q = 3
Proposition 6.3 (Reachable mass–degree pairs at n = 3, q = 3). On F33 there are
38 = 6561 multilinear polynomial functions (counted by coefficients), among which the
nonzero functions give 3280 distinct zero sets.  Classified by zero-set size m and multi-
linear indicator d, all reachable pairs and set counts are in Table 6.1; the sum of the
set counts for every (m, d) in the table is 3280. For comparison, F23 has 81 functions, 40
representable zero sets, and 4 reachable pairs; F42 has 65536 functions, 65535 representable
zero sets (only the whole space non-representable), and 22 reachable pairs. Evidence label:
Measured (finite exhaustive enumeration, locked by Path B).

Status: Measured. Meaning preserved: the branch that holds under the one group of
preceding hypotheses of “full enumeration of the attainable domain at n = 3, q = 3”.
Easily misread as: treating it as an unconditional conclusion after dropping the preceding
hypotheses.

           Table 6.1: Reachable mass–degree pairs of multilinear zero sets over F33

  Zero-set size m      Mass m/27           Least degree d       Number of zero sets
  0                   0/27                0                   1
  4                   4/27                3                   54
  6                   6/27                2                   270
  7                   7/27                3                   972
  9                   9/27                1                   39
  9                   9/27                2                   594
  10                  10/27               3                   864
  12                  12/27               2                   108
  13                  13/27               3                   270
  15                  15/27               2                   81
  19                  19/27               3                   27


   Three points in Table 6.1 are worth pointing out.  First, zero-set size 9 (mass 1/3)
appears at both least degrees 1 and 2: the former are 39 affine hyperplanes, the latter are


                                      28

<!-- page 29 -->

594 quadratic zero sets; hence the mass reading cannot decide the degree reading, and
the same mass may correspond to different least degrees. Second, the equality rows are
exactly (m, d) = (0, 0), (9, 1), (15, 2), (19, 3), with zero-set sizes 0, 9, 15, 19 and set counts
1, 39, 81, 27 respectively; they agree with the count of Theorem 6.3: 39 hyperplanes at
d = 1, 81 disjoint-support quadratic unions at d = 2, 27 unions of three coordinate
hyperplanes at d = 3. Third, zero-set size 4 appears only at d = 3, size 6 only at d = 2,
sizes 7, 10, 13 only at d = 3; these non-equality rows show that the indicator sandwich is
not always tight at these masses, and the mass reading can only give a lower bound, not
decide d uniquely.
  By the total number of representable sets, F33 has all subsets 227 = 134217728, but
only 3280 representable zero sets, a proportion of about 2.44 × 10−5. This shows that
at q = 3 the expressive power of the multilinear layer is far below that at F2: among
the 65536 subsets of F42, only the whole space is non-representable (65535 representable,
with the empty set represented by the constant 1), whereas the overwhelming majority
of subsets of F33 are non-representable. The zero-set sizes in Table 6.1 also lack the values
1, 2, 3, 5, 8, 11, 14, 16, 17, 18, 20 through 27; these omissions are not enumeration
oversights, but the true reachable boundary of the multilinear layer on F33. In particular,
the whole space with zero-set size 27 has no finite indicator, agreeing with the convention
of Definition 6.1; a singleton set with size 1 is also unreachable, because a multilinear
function over F33 vanishing at a singleton is forced to vanish simultaneously on several
coordinate hyperplanes containing that point, and cannot isolate the singleton.
   As a calibration, Path B also checked the global least nonzero number at each degree:
over F33, the least nonzero numbers at degrees 0, 1, 2, 3 are 27, 18, 12, 8, exactly equal
to the formula (q −1)dqn−d; over F23 they are 9, 6, 4; over F42 they are 16, 8, 4, 2,
1. These minima agree completely with Theorem 3.1 and are rechecked at the level of
individual polynomials by Path A. The enumeration of Proposition 6.4 is not used to
prove Theorems 6.2 or 6.3; it only displays the shape of the attainable domain, confirms
the count of equality rows, and exposes the proportion of non-representable sets. Any
statement extrapolating some row of Table 6.1 into a conclusion for general n goes beyond
the evidence scope of this paper.


7  Dependent Measures, Pairwise Independence, and
   Residual Boundaries

7.1  Robust Lower Bound under a Density Floor

Chapter 4 assumes the measure to be a product measure. If arbitrary dependent measures
are allowed, the product structure is lost, and the constant of Theorem 4.2 no longer holds:
for example, putting all mass on the zero set of some nonzero multilinear f can make
Pr[f̸ = 0] = 0 even when f has degree one. To give a usable positive lower bound for
dependent measures, introduce the thinnest-point mass condition. Let µ be a probability
measure on Fnq ; if there is a constant c ∈[0, 1] such that µ(x) ≥c/qn for every x ∈Fnq ,
call µ a c-density floor (shortly, c-thick). The larger c, the closer the measure to uniform;
when c = 1, µ must be the uniform measure, and when c = 0, the condition restricts no
measure.

Theorem 7.1 (Density-floor robust bound). Let µ be an arbitrary probability measure


                                      29

<!-- page 30 -->

on Fnq satisfying the c-density floor: µ(x) ≥c/qn for all x. Let f be an arbitrary nonzero
multilinear polynomial of degree r. Then

                                         q −1  r
                       x∼µ[f(x)̸Pr   = 0] ≥c ·      = c · (q −1)rq−r.                                           q

This bound imposes no requirement on the support size of f or on the dependence of
the measure; if µ is also a product measure, the bound of Theorem 4.2 is stronger and
exact.  Optimality of the constant c is as follows:  for any fixed f, take the measure
µc(x) = c/qn for all x, plus the remaining mass 1 −c concentrated at a zero z ∈Z(f)
(if Z(f) is nonempty); then Prµc[f̸ = 0] = c · Pruniform[f̸ = 0], so the factor c cannot be
removed using only the c-density-floor information.  If f has no zero (Z(f) = ∅), this
construction does not apply, but then the bound cβr ≤1 remains valid.

Status: Proved. Meaning preserved: a conditional statement; the conclusion holds only
within the stated hypotheses, and is not inherited once the hypotheses fail. Easily misread
as: treating the hypotheses as holding generally, or continuing to cite the statement in a
range where the hypotheses fail.

Proof. From µ(x) ≥c/qn, for any set A ⊆Fnq ,

                  µ(A) = X µ(x) ≥c|A|/qn = c · µuniform(A).
                            x∈A

Take A = V (f); Theorem 3.1 gives µuniform(V (f)) = |V (f)|/qn ≥βr, so

                   Pr[f̸ = 0] = µ(V (f)) ≥c|V (f)|/qn ≥cβr.
                        µ

Optimality construction:  if Z(f) is nonempty, take z ∈Z(f), set µc(x) = c/qn for all x,
and add the remaining mass 1−c to z; then µc(z) = c/qn+1−c ≥c/qn, every other point
has mass c/qn, the c-density floor holds, and µc(V (f)) = c|V (f)|/qn; take a product-type
f of Theorem 3.2 with |V (f)|/qn = βr to obtain µc(V (f)) = cβr.

   The proof of Theorem 7.1 uses only the uniform lower bound and the thinnest-point
mass, and does not require the measure to have a product form, so it applies to arbitrary
dependent measures; the price is that the factor c may be far below one.  If the total-
variation mass by which µ departs from uniform is ε, the per-point lower bound may
take c = 1 −ε (if the minimum of the density of µ relative to uniform is 1 −ε), and
the theorem gives Prµ[f̸ = 0] ≥(1 −ε)βr. This shows that as long as the measure does
not concentrate a large mass on the zero set of some f, the uniform law survives with a
linear factor; conversely, if c = 0 (some point has zero mass or arbitrarily small mass),
the factor may be arbitrarily small, and the uniform law may be completely destroyed.
Beyond the factor c, the bound of Theorem 7.1 does not depend on n or on the specific
structure of f; this is its positive value, and also its limitation.

7.2  Pairwise Independence Is Not Enough to Preserve the Uni-
    form Law
Theorem 7.2 (Pairwise independence insufficient). On F33, consider the plane P = {x ∈
F3  3  : x1 + x2 + x3 = 0}, and let µ be the uniform distribution on P ( P has 9 points,
each with probability 1/9 ). Then the three coordinate marginals of µ are all uniform on


                                      30

<!-- page 31 -->

F3, and the joint distribution of any two coordinates is uniform on F23 (that is, the three
coordinates are pairwise independent); however, the degree-one multilinear polynomial
f(x) = x1 + x2 + x3 vanishes identically under µ, Prµ[f̸ = 0] = 0, far below the 2/3 given
by the uniform law for r = 1.

Status: Proved. Meaning preserved: a conclusion with explicit applicability conditions;
it holds only within the stated model and parameter range, and is not inherited beyond
that range.  Easily misread as:  reading it as an unconditional assertion valid for all
models, or reading a lower bound as an exact value.

Proof. In the plane P, take any x1, x2 ∈F3; the equation x1 + x2 + x3 = 0 uniquely
determines x3 = −x1−x2. Hence the projection (x1, x2) : P →F23 is a bijection preserving
the uniform distribution, so (x1, x2) jointly uniform, and on P every pair (x1, x2) appears
exactly once. By symmetry, the joint distribution of any two coordinates is uniform on
F23; the one-dimensional marginal of each coordinate takes every value 3 times (among the
9 points), so it is also uniform. Thus the three coordinate pairs are pairwise independent.
Yet for all x ∈P, x1 + x2 + x3 = 0, so f(x) = 0 everywhere on P, and Prµ[f̸ = 0] = 0.
The uniform-law lower bound for r = 1 is (3 −1)/3 = 2/3, strictly violated.

   Theorem 7.2 shows that “pairwise independence” cannot substitute for “full product
independence”. In F33, after X1, X2 are independent uniform and X3 = −X1 −X2, X3
is also independent of each single coordinate (given X1, X3 varies uniformly with X2;
similarly given X2), but X1 + X2 + X3 is forced to zero. A similar construction works
for any q ≥2 and any n ≥3: take n −1 independent uniform coordinates, and the
last coordinate the negative sum; then any n −1 coordinates are jointly uniform, but a
degree-one polynomial vanishes identically. This shows that if only low-order marginals
are controlled without controlling the full joint distribution, the uniform constant cannot
be deduced from marginal independence; the product-measure hypothesis of Chapter 4
and the linear-equation language of Chapter 5 must keep their respective boundaries here,
and “pairwise independence” must not be written as a synonym for “product measure”.
   Theorem 7.2 and Theorem 7.1 form an upper and lower sandwich: Theorem 7.1
gives the positive robust bound when a density floor exists, and Theorem 7.2 shows
that without a floor and with only pairwise independence controlled, complete failure is
possible. The problem in between is: for which classes of dependent measures, and under
which low-order moment conditions, can a βr or cβr type lower bound be recovered.
This paper solves only the two ends, the density floor and the pairwise-independence
counterexample; the classification of general dependent measures in between is registered
as residual V-1.  If one misreads the c of Theorem 7.1 as “there is a positive c as long
as the measure does not degenerate”, note that c is the global lower bound on per-point
mass, and a measure arbitrarily close to degeneracy may have arbitrarily small c; the
conclusion weakens accordingly but does not become wrong. If one misreads Theorem 7.2
as “all non-product measures make the uniform law fail”, that also goes too far, because
a non-product measure satisfying the c-floor still satisfies the bound of Theorem 7.1.

7.3  Four Residual Boundaries

V-1: Complete equality class and tight lower bounds for arbitrary dependent
measures. Theorem 7.1 gives only the linear fold-back bound under the c-density floor;
it does not characterise all measures attaining cβr, nor answer the optimal constant
under given low-order moments (such as pairwise covariance or third-order correlation).


                                      31

<!-- page 32 -->

Theorem 7.2 gives only a minimal counterexample showing pairwise independence insuf-
ficiency; the lower bound for general dependent measures requires joint optimisation of
the zero set of f and the measure density, an open domain not treated in this paper.
Restarting this problem requires stratifying the measure class by density lower bound,
Fourier coefficients, or conditional independence, and giving for each stratum an exact
constant akin to Theorem 4.2; this paper claims no existing answer.
   V-2: Equality class for non-multilinear polynomials and non-uniform grids.
Theorems 3.1 and 3.4 treat only multilinear polynomials on Fnq ; for general polynomials,
Alon–Füredi type zero bounds [1, 3] allow product factors of higher degree in the equality
case (such as x2i −xi), and the side lengths of the grid A1 ×· · ·×An may exceed q. Char-
acterising these general equality classes by support/factor structure requires handling the
ideal of zero functions over a finite field (such as xqi −xi) and higher-degree reductions; the
disjoint-support condition of this paper holds only for the multilinear layer and cannot
be carried directly over. Restarting requires defining the “reduced degree” on a general
grid first and distinguishing polynomial equality from function equality; this lies in the
scope of V-2.
   V-3: Attainable domain and representable-set decision for general n. Propo-
sition 6.4 fully exhausts only n = 3, q = 3, with comparisons at n = 2, q = 3 and n = 4,
q = 2; the representable-set decision problem for general n, q lies at the intersection of
linear algebra and combinatorial design: given E ⊆Fnq , whether a multilinear f with zero
set E exists is equivalent to solving a linear system with 2n unknown coefficients and qn
equations, requiring the solution to vanish on E and be nonzero on the complement. The
latter is a linear feasibility problem with sign constraints; this paper gives only small-field
enumerations and necessary conditions (such as the zero-set size lying above the lower
bound allowed by Theorem 3.1), not a general decision algorithm or a full attainable-
domain classification.  Restarting requires viewing the multilinear function space as a
q-ary superposition code or a Reed–Muller type code, and using the weight spectrum and
covering radius tools of coding theory; this paper does not claim it solved.
   V-4: Infinite fields, non-uniform continuous bias, and higher-order tensor
measures. The finiteness of Theorems 3.1 and the Chapter 5 counts relies on |Fq| being
finite; if Fq is replaced by an infinite field, the zero-count lower bound and the intersection-
lattice count both lose meaning (the Alon–Füredi bound on a finite grid remains usable,
but the qn mass language no longer exists).  If the product limit of Chapter 4 takes a
continuous distribution, or the coordinate measure is replaced by a tensor of coordinate
blocks (with dependence inside a block), the bias-ordering method cannot be applied
directly; the density floor of Chapter 7 must be replaced by a density lower bound under
a continuous measure. This paper treats none of these extensions, nor does it write the
finite-field formulas as formal limits.
   The four residuals do not overlap the boundaries of Papers T and U: Paper T treats
orthogonal messages and norm bounds for any k channels, Paper U treats the Schur
criterion for two-channel losslessness, minimal counterexamples, and quadratic leakage;
this paper treats the mass–degree law, equality rigidity, product measures, hyperplane
capacity, indicator, and finite-field attainable domain for multilinear zero sets over Fq.
This paper does not extrapolate the theorems of Chapters 3 through 7 into unproved
conclusions of Papers T and U, nor claim that the open problems of other papers in the
series are solved. Appendix E gives an item-by-item comparison table.





                                      32

<!-- page 33 -->

7.4  Conclusion and Evidence Labels

This paper writes the mass reading and the degree reading of multilinear zero sets over the
finite field Fq as a complete algebraic chain. Under the uniform measure, Theorem 3.1
gives the exact lower bound |V (f)| ≥(q −1)rqn−r, Theorem 3.2 gives the sufficient
construction of disjoint-support products, the hyperplane kernel lemma of Lemma 3.3
peels off the reverse direction into disjoint-support factors for q ≥3, and Theorem 3.4
finally proves that the equality functions are exactly the products of r affine linear forms
with pairwise disjoint supports. Under a product measure, Theorem 4.2 writes the exact
constant as the product of the r smallest biases, Theorem 4.3 proves this constant attained
by a product of coordinatewise linear factors, Theorem 4.4 proves that the only product
measure preserving the uniform constant for all degrees is the uniform measure itself,
and Theorem 4.5 gives the single-coordinate shortfall law δβr−1. On hyperplane capacity,
Theorem 5.1 gives the exact formula for an independent hyperplane union, Theorem 5.2
gives the intersection-lattice Möbius count for an arbitrary arrangement, and Theorem 5.3
uses the three lines through the origin in F23 to show rank insufficiency for q > 2. On
the indicator, Theorem 6.2 gives the mass–indicator sandwich, Theorem 6.3 gives the
disjoint-support characterisation of the equality curve, and Proposition 6.4 gives the full
attainable table of F33. On robustness, Theorem 7.1 gives the linear fold-back bound
under a density floor, and Theorem 7.2 gives the pairwise-independence counterexample.
   The evidence labels are as follows: Theorems 3.1, 3.2, 3.4, 4.2, 4.3, 4.4, 4.5, 5.1, 5.2,
5.3, 6.2, 6.3, 7.1, 7.2, 14 in total, are all proof-type (Proved), with proofs written in
the body of each chapter; Lemmas 2.2, 2.3, 3.3, 4.1 are auxiliary lemmas (Proved), not
counted among the 14 main theorems; Proposition 6.4 is a finite exhaustive measurement
(Measured), reporting only locked readings, not serving as a general proof.  Table 1.1
agrees with the index of this section; all numerical readings come from the locked JSON
of Appendix B, and the four machine-check paths all have failure_total zero. The four
residual boundaries V-1 through V-4 are listed separately in Section 7.3, do not flow back
into the body theorems, and are not cited later as proved conclusions.
   The recomputable materials, readings ledger, and hashes of this paper are collected
in Appendix F: every row of Table .7 corresponds to one numbered statement above, and
Table .8 gives the first twelve SHA-256 digits of the two files. Assertions not entering the
table are outside the recomputation scope and are not grounded on the recomputation
results.


Ledger and Consistency Check

The ledger lists the numbered statements in order of occurrence: first the chapters of the
body, then the numbered statements in the appendices. A tag takes one of three values:
Proved, Measured, Programme. The number of rows in Table 1 equals the number of
numbered theorems, propositions, lemmas, corollaries, observations, rules, and readings
in the body and appendices; any statement present in the ledger but absent from the
body, or present in the body but absent from the ledger, counts as a defect.





                                      33

<!-- page 34 -->

                                   Table 1. Ledger


No.          Statement               Tag         Section           Scope note
               Multilinear representative              Basic properties
Lemma 2.2    uniqueness;               Proved      of multilinear     Two-way equivalence within the stated class; dropping one
              zero-polynomial criterion                functions           direction leaves a one-way implication.
                                                        Multilinear layers
              Fiber dichotomy and
Lemma 2.3                            Proved     and fiber         Exact count of a finite object; number decided by explicit
              exact count
                                                 dichotomy         parameters, no hardness claim.
                                                  Mass–degree law
Theorem 3.1   q-ary mass–degree law     Proved     under the          Conditional; conclusion holds only within the stated
                                                   uniform measure   hypotheses.
                                                             Sufficient
              Equality sufficient class:
Theorem 3.2                           Proved     condition for       Conditional; conclusion holds only within the stated
               disjoint-support products
                                                         equality           hypotheses.
                                                 Hyperplane
Lemma 3.3    Hyperplane kernel lemma   Proved                         Conditional; conclusion holds only within the stated
                                                        kernel lemma
                                                                         hypotheses.
Theorem 3.4   Equality rigidity for q ≥3  Proved     Equality rigidity  Two-way equivalence within the stated class.
                                                 Weighted fibers
Lemma 4.1    Weighted fiber dichotomy  Proved                      Exact count of a finite object; no hardness claim.
                                              and bias
                                                  Mass–degree law
Theorem 4.2  Product-measure law      Proved      for product        Conditional; conclusion holds only within the stated
                                                  measures          hypotheses.
                                                   Sharpness and
              Sharpness for product
Theorem 4.3                           Proved      attainable         Existence under the hypotheses; not necessarily constructible
              measures
                                                     constant           or unique.
                                            Which product
              Measure-class                        measure
Theorem 4.4                           Proved                         Conditional; conclusion holds only within the stated
               characterisation                         preserves the
                                                                         hypotheses.
                                                   uniform constant
               Single-coordinate shortfall               Single-coordinate
Theorem 4.5                           Proved                         Conditional; conclusion holds only within the stated
              law                                         shortfall law
                                                                         hypotheses.
                                                 Exact capacity of
              Independent hyperplane               independent
Theorem 5.1                           Proved                         Conditional; conclusion holds only within the stated
               capacity                              hyperplane
                                                                         hypotheses.
                                                           families
                                                           Intersection-
                Intersection-lattice
Theorem 5.2                           Proved      lattice Möbius     Exact count of a finite object; no hardness claim.
             Möbius count
                                                     counting
                                                     Forcing
            Rank insufficiency                     counterexample
Theorem 5.3                           Proved                       Conclusion within the stated model and parameter range.
              counterexample                         to rank
                                                            sufficiency
                                                Sharp sandwich
Theorem 6.2   Mass–indicator sandwich   Proved     between mass      Conditional; conclusion holds only within the stated
                                              and indicator      hypotheses.
                                                     Rigid form of the
Theorem 6.3   Equality-curve rigidity     Proved                    Two-way equivalence within the stated class.
                                                         equality curve
                                                          Full enumeration
Proposition   Reachable mass–degree
                                     Measured   of the attainable   Branch under the n = 3, q = 3 enumeration hypotheses.
6.4             pairs at n = 3, q = 3
                                              domain
                                                Robust lower
               Density-floor robust
Theorem 7.1                           Proved     bound under a     Conditional; conclusion holds only within the stated
            bound
                                                       density floor       hypotheses.
                                                      Pairwise
               Pairwise independence                 independence not
Theorem 7.2                           Proved                       Conclusion within the stated model and parameter range.
                 insufficient                          enough to
                                                       preserve the law



                              Table 2. Consistency check


 Item              Method                      Pass criterion                                      Result
 Terminology           Full-text search of the
                                              Each proper name is defined only at first use or in   Pass
 unification            proper names of this paper
                                                     the symbol table of the appendix.
                      Extract the terminal tag of
 Label completeness                              Each statement has exactly one family of tags.      Pass
                      each numbered statement
 Scope-line          Compare each statement
                                              Each statement has one preserved-meaning and     Pass
 completeness         with its scope line
                                                      caution line.
                   Compare the body
 Ledger coverage       statement count with the     The two numbers are equal.                       Pass
                     rows of Table 1
                      Extract references to
 Reference
                    numbered entries in the       Every reference resolves to a corresponding entry.    Pass
 reachability
                   body
                      Search theorem-style
 Forbidden phrasing                                 Zero hits.                                        Pass
                      statements without labels



                           Table 3. Recomputable materials


 File                            Content                                   First twelve digits of SHA-256
 recheck-QSW.py                   Recalculation script of this paper       ca0e86abdee8
 readings-QSW.csv               Readings ledger of this paper           a856d96cb0bb


                                     34

<!-- page 35 -->

   Table 1 has 19 rows: 18 proved, 1 measured, 0 programme. The six checks of Table 2
were item by item rechecked on the final file; the result column records only pass or fail,
not a degree. The two files of Table 3 accompany the manuscript, are pure standard-
library implementations, and print ALL PASS on the final line when passed.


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
The entries below are ordered by first occurrence in the body; the numbers agree with
the bracketed citations in the text, and each entry is a publicly available publication.


References

 [1] N. Alon and Z. Füredi. Covering the cube by affine hyperplanes. European Journal
     of Combinatorics, 14(2):79–83, 1993.

 [2] N. Alon. Combinatorial Nullstellensatz. Combinatorics, Probability and Computing,
     8(1–2):7–29, 1999. https://doi.org/10.1017/S0963548398003411.

 [3] A. Bishnoi, P. L. Clark, A. Potukuchi, and J. R. Schmitt. On zeros of a polynomial
     in a finite grid. Combinatorics, Probability and Computing, 27(3):310–333, 2018.
    https://doi.org/10.1017/S0963548317000566.

 [4] J. T. Schwartz. Fast probabilistic algorithms for verification of polynomial
     identities. Journal of the ACM, 27(4):701–717, 1980.
    https://doi.org/10.1145/322217.322225.

 [5] R. Zippel. Probabilistic algorithms for sparse polynomials. In Symbolic and
     Algebraic Computation (EUROSAM 1979), Lecture Notes in Computer Science 72,
    pages 216–226. Berlin: Springer, 1979.
    https://doi.org/10.1007/3-540-09519-5_73.

 [6] T. Zaslavsky. Facing Up to Arrangements: Face-Count Formulas for Partitions of
    Space by Hyperplanes. Memoirs of the American Mathematical Society, No. 154.
    Providence: American Mathematical Society, 1975.


                                      35

<!-- page 36 -->

 [7] C. A. Athanasiadis. Characteristic polynomials of subspace arrangements and finite
      fields. Advances in Mathematics, 122(2):193–233, 1996.

 [8] P. Orlik and H. Terao. Arrangements of Hyperplanes. Grundlehren der
    mathematischen Wissenschaften 300. Berlin: Springer, 1992.
    https://doi.org/10.1007/978-3-662-02772-1.

 [9] G.-C. Rota. On the foundations of combinatorial theory I: Theory of Möbius
     functions. Zeitschrift für Wahrscheinlichkeitstheorie und Verwandte Gebiete,
     2(4):340–368, 1964. https://doi.org/10.1007/BF00531932.

[10] A. E. Brouwer and A. Schrijver. The blocking number of an affine space. Journal of
    Combinatorial Theory, Series A, 24(2):251–253, 1978.

[11] N. Alon and M. Tarsi. A nowhere-zero point in linear mappings. Combinatorica,
     9(4):393–395, 1989.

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

[18] Zhou Changzheng and Zhou Ziqing. The Ladder of Truncation F2: The Collapse of
     the Diagonal Closure Criterion and the Non-Self-Bootstrapping of the Rule Ladder.
    Zenodo, 2026. https://doi.org/10.5281/zenodo.25036121.

[19] Zhou Changzheng and Zhou Ziqing. The Ladder of Truncation G: Categorical
    Unification—A Diagonalization Witness of Three Truncation Traditions in the
    Category of Sets. Zenodo, 2026. https://doi.org/10.5281/zenodo.23200767.

                                      36

<!-- page 37 -->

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

[30] Zhou Changzheng and Zhou Ziqing. The Ladder of Truncation O: The Certified
    Value of the Four-Dimensional Kakeya Second-Order Cauchy–Schwarz Bookkeeping
     Is Exactly Two, and the Calibration of the Necessity of Third-Order Data. Zenodo,
     2026. https://doi.org/10.5281/zenodo.23258251.



                                      37

<!-- page 38 -->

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


Appendix A. Machine-Check Files and Hash Locking

All numerical readings of this paper are produced by four independent script paths,
and aggregated into v_readings.json by lock_readings.py. The table below lists the
SHA-256 hashes of the eight files; every number cited in the body can be found under the
same-named field in the corresponding v_check_a.json through v_check_d.json. After
the hashes are locked, neither the scripts nor the output files are changed; if a re-run is
needed, recompute the hashes in the same directory and check them item by item against
the table below.





                                      38

<!-- page 39 -->

                          Table .1: Locked file SHA-256 hashes


  File                           SHA-256
  v_check_a.py                      4b53abbcc69c166e59938a5f581c97c42bfbd61477e7e163ff2c6d3e0632320e
  v_check_b.py                      1b24c3613bc828193b0679d55128f6c24ccf8887c99b48bdca1a8c1f0ed014cf
  v_check_c.py                      92a7eb3b8d8be180fba9423c5d43b5e5e74601e3cafb120717d89ff6396e1e33
  v_check_d.py                      3e2788fe9f0317d47bc3a0e2cfc6c9034addb63f25ea2299a0958088fa43086b
  v_check_a.json                    23c1f68ae215edbaebb6eac2b454a39d80e5eb1cf9e274bc79493511d8dd7fc5
  v_check_b.json                    1f88f449222dba7b3ee2ab105a5d9d04c2219dffbdeafe5c24e8ddcac652a69b
  v_check_c.json                    6d71666fbd4d047e26e3d1e8bd3607f7cccf0471bf625ca2bdc3c43571b6ff1d
  v_check_d.json                    1ceb3caf35b5afd955361ed92c5fe18f6c25afb24a2e71862825b86cafc2a502


   The locked file has total field failure_total = 0; the failure_total of each of the four
scripts is also zero. The locked readings are generated in the order: the four paths a, b, c, d
write their own JSON first, then lock_readings.py reads the four JSON files, computes
the hashes of the upstream sources and the JSON, and writes v_readings.json. Every
failure count appearing in the body and the appendices takes the failure_total, not the
single-path self-estimate; the numbers 3280, 6561, 140, 100, 81, 9, 702, 7/9 in the body
are taken from the corresponding fields of A_stats and B_stats, booked separately from
the configuration and measure statistics of paths C and D.


Appendix B. Four-Path Machine-Check Readings

Path A fully enumerates four finite-field cases: the 65536 multilinear functions of F42, the
81 functions of F23, and the 6561 functions of F33. In the table below, min_nonzero lists
the least nonzero number by degree; eq_polys and eq_sets list respectively the number
of equality polynomials and equality zero sets at the specified degree. The 140 zero sets
of r = 2 in F42 are all unions of two linearly independent hyperplanes, of which only 100
can be written as a disjoint-support quadratic product; the equality zero sets of F23 and
F3  3 are all given by disjoint-support products. All formula checks pass, with total failure
zero.

                      Table .2: Full enumeration readings of Path A


  Field                                         Value
  q2_n4_functions                             65536
  q2_n4_points                                16
  q2_n4_min_nonzero                                16, 8, 4, 2, 1
  q2_n4_r2_eq_polys                           140
  q2_n4_r2_eq_sets                            140
  q2_n4_r2_union_independent                  140
  q2_n4_r2_support_disjoint                   100
  q3_n2_functions                             81
  q3_n2_points                                9
  q3_n2_min_nonzero                                   9, 6, 4
  q3_n2_r2_eq_polys                           18
  q3_n2_r2_eq_sets                            9
  q3_n2_r2_support_disjoint                   9
  q3_n3_functions                             6561
  q3_n3_points                                27
  q3_n3_min_nonzero                                27, 18, 12, 8
  q3_n3_r1_eq_polys                           78
  q3_n3_r1_eq_sets                            39
  q3_n3_r2_eq_polys                           162
  q3_n3_r2_eq_sets                            81
  q3_n3_r3_eq_polys                           54
  q3_n3_r3_eq_sets                            27
  A_failure_total                             0


                                      39

<!-- page 40 -->

   Path B classifies zero sets by least degree. Among the 6561 functions of F33, excluding
the zero function gives 3280 distinct zero sets in 11 classes of zero-set size and degree;
among them zero-set size 9 appears as 39 sets of degree 1 and 594 sets of degree 2, 633
sets in total. F23 has 81 functions, 40 representable zero sets, and 4 pairs; F42 has 65536
functions, 65535 representable zero sets, and 22 pairs. All rows of Table 6.1 agree item
by item with the table below.

                     Table .3: Attainable-domain readings of Path B


  Field                                         Value
  q3_n3_functions                             6561
  q3_n3_representable_sets                    3280
  q3_n3_total_subsets                         134217728
  q3_n3_pair_types                            11
  q3_n3_min_nonzero                                27, 18, 12, 8
  q3_n3_mass9_degree1_sets                    39
  q3_n3_mass9_degree2_sets                    594
  q3_n3_mass9_total_sets                      633
  q3_n3_equality_rows                                 (0,0,1), (9,1,39), (15,2,81), (19,3,27)
  q3_n2_functions                             81
  q3_n2_representable_sets                    40
  q3_n2_total_subsets                         512
  q3_n2_pair_types                            4
  q2_n4_functions                             65536
  q2_n4_representable_sets                    65535
  q2_n4_total_subsets                         65536
  q2_n4_pair_types                            22
  B_failure_total                             0


   Path C checks hyperplane arrangements and the pairwise-independence counterex-
ample. In F23, the union of the three lines through the origin x = 0, y = 0, x + y = 0
contains 7 points, the complement 2 points, the complement points being (1, 1) and
(2, 2); the normal-vector rank is 2, the union mass is 7/9, and it differs by 2/9 from the
independent rank formula value 5/9. Among the 12 affine hyperplanes of F23, all 793
subfamilies of sizes 1 through 4 were tested, and the inclusion–exclusion formula agrees
item by item with the exhaustive complement; among the 39 affine hyperplanes of F33, all
9919 subfamilies of sizes 1 through 3 agree as well. All 702 pairs of independent-normal
hyperplanes in F33 have complement size 12. The uniform distribution on the 9 points
of the plane x + y + z = 0 satisfies that the joint distribution of any two coordinates is
uniform on F23, while the degree-one function x + y + z vanishes at all 9 points.





                                      40

<!-- page 41 -->

           Table .4: Configuration and pairwise-independence readings of Path C


  Field                                         Value
  counterexample_union_points                 7
  counterexample_complement_points            2
  counterexample_union_mass                   7/9
  counterexample_rank                         2
  independent_rank2_mass                      5/9
  counterexample_difference                   2/9
  arr_F3_2_hyperplanes                        12
  arr_F3_2_families_tested                    793
  arr_F3_2_failures                           0
  arr_F3_3_hyperplanes                        39
  arr_F3_3_families_tested                    9919
  arr_F3_3_failures                           0
  independent_pairs_F3_3_tested               702
  independent_pairs_F3_3_failures             0
  independent_pairs_complement_expected       12
  plane_points                                9
  plane_pair_uniform                              true
  plane_linear_nonzero_probability               0.0
  uniform_degree1_bound                        0.6666666666666666
  C_failure_total                             0


   Path D checks the product-measure bound, sharpness, single-coordinate shortfall, and
density-floor bound. In F33 and F42, 1000 samples of random product measure and random
polynomial each were drawn; the violation count is zero, and the maximum bound gap
is about 1.11 × 10−16; 1000 sharpness-construction samples each were drawn, with zero
failures and maximum construction error about 2.22×10−16; on F33, 200 single-coordinate
shortfall samples have zero failures and maximum error 3.33 × 10−16; 800 density-floor
samples have zero violations and maximum gap 0.0. The floating-point tolerance is used
only for sampling recheck, not for the equality-rigidity statements in the body.

                          Table .5: Measure readings of Path D


  Field                                         Value
  q3_n3_bound_trials                          1000
  q3_n3_bound_violations                      0
  q3_n3_max_bound_gap                          1.1102230246251565 × 10−16
  q3_n3_sharp_trials                          1000
  q3_n3_sharp_failures                        0
  q3_n3_max_sharp_error                        2.220446049250313 × 10−16
  q2_n4_bound_trials                          1000
  q2_n4_bound_violations                      0
  q2_n4_max_bound_gap                          1.1102230246251565 × 10−16
  q2_n4_sharp_trials                          1000
  q2_n4_sharp_failures                        0
  q2_n4_max_sharp_error                        1.6653345369377348 × 10−16
  shortfall_trials                            200
  shortfall_failure                           0
  shortfall_max_error                          3.3306690738754696 × 10−16
  density_floor_trials                        800
  density_floor_violations                    0
  density_floor_max_gap                            0.0
  D_failure_total                             0





                                      41

<!-- page 42 -->

Appendix C. Supplementary Algebraic Derivations

C.1 Step-by-step computation of the hyperplane kernel lemma
Expand the single-block proof of Lemma 3.3:  let l(x) = asxs + l0(x′), as̸ = 0, and the
coefficient of l0 on each xj (j < s) be aj̸ = 0. Let f = f0 + xsf1 vanish on l = 0. On Hl,
xs = −l0(x′)/as; substitution gives asf0(x′) −l0(x′)f1(x′) = 0 for all x′ ∈Fs−1q    . Since the
degree of each variable in this polynomial is at most two and q ≥3, it is identically zero
as a polynomial. Let the multilinear expansion of g = f1 be

                       g = b∅+ X bjxj + X bjkxjxk + · · · .
                                                      j         j<k

Then the coefficient of x2j in l0g is ajbj (because l0 is degree one, only the part of g
containing the xj linear term multiplied by ajxj produces x2j; other terms of g have
degree 0 or 1 in xj, and multiplying the corresponding term of l0 produces no x2j). Since
the coefficient aj of l0 on every j < s is nonzero, and the right-hand side asf0 is multilinear
with no square terms, bj = 0 for all j < s, so f1 can only be the constant b∅. Substituting
back gives asf0 = b∅l0, hence f = (b∅/as)l. This is the full computation showing that
the single-block kernel is one-dimensional.
   With the W-block, expand f in the monomials of W as f = Pα gα(xS)xαW, where xαW
ranges over the multilinear monomials. For each fixed value of W, gα vanishes on Hl; by
the single-block conclusion gα = cαl, hence f = l Pα cαxαW = l · g. Uniqueness follows
from the integrity of the polynomial ring Fq[xS, xW] and the nonzero l:  if l · g = l · h,
then l(g −h) = 0, so g = h. This tensor writing also shows that the kernel space has
dimension equal to the dimension 2|W| of A(W), valid for q ≥3; at q = 2 the single-block
kernel has dimension greater than one, so the total kernel dimension is larger.

                                                      F3C.2 Counting the 81 quadratic equality zero sets of   3
Splitting by support, the disjoint-support quadratic products fall into two classes. The
first is two singleton supports: choose two coordinate directions in  3 = 3 ways, choose                                                                                   2
one coordinate hyperplane xi = ai on each direction, 3 choices each, giving 3×3×3 = 27
zero sets. The second is one singleton support and one two-variable support: choose the
singleton coordinate in 3 ways, choose the hyperplane value on that coordinate in 3 ways;
on the remaining two-variable F23, count how many zero lines the fully supported affine
linear forms give. The total number of affine lines in F23 is 12, of which 6 are coordinate-
direction lines (3 of x = a and 3 of y = b), and the remaining 6 are fully supported
slanted lines; these slanted lines are given by the two nonzero coefficient ratios (1, 1) and
(1, 2) and the 3 constants, 2 × 3 = 6 in total. Hence the second class has 3 × 3 × 6 = 54
zero sets. The two classes add to 27 + 54 = 81. The indicator polynomial of each zero
set has two scalar multiples in F∗3, so the number of quadratic equality polynomials is
81 × 2 = 162, agreeing with the Path A reading.
   The same count can be checked directly from the polynomial coefficients. A quadratic
multilinear polynomial has 8 coefficients (the monomials 1, x, y, z, xy, xz, yz, xyz; the
quadratic terms are xy, xz, yz, and a quadratic polynomial has only the xy, xz, yz terms
together with lower-degree terms). Equality requires its zero count to be 27 −12 = 15;
enumerating the 38 coefficient combinations one by one gives 162 equality polynomials
and 81 zero sets.  The agreement of the two counts shows that the disjoint-support
classification is both sufficient and necessary at q = 3, n = 3. The cubic case is analogous:


                                      42

<!-- page 43 -->

the three factor supports must be the three singleton coordinates, choose the hyperplane
value 3 ways per coordinate, giving 33 = 27 zero sets, each with two scalar multiples, 54
polynomials in total, agreeing with the Path A reading.

C.3 Three-intersection check of the intersection-lattice Möbius
count
Take the three lines through the origin in F23, H1 = {x = 0}, H2 = {y = 0}, H3 =
{x + y = 0}, and compute the coefficients of Theorem 5.2. The nonempty elements of
the intersection lattice are V = F23 (dim 2), H1, H2, H3 (dim 1), and the origin O = (0, 0)
(dim 0).  Subfamily intersections:  the empty subfamily intersects in V , coefficient 1;
a single-element subfamily intersects in Hj, coefficient −1; any two-element subfamily
intersects in O, coefficient +1, 3 in total; the three-element subfamily intersects in O,
coefficient −1, 1 in total. Hence cO = 3 −1 = 2. Substitution into the formula gives
|U| = q2 −3q + 2; at q = 3, 9 −9 + 2 = 2, exactly the two complement points (1, 1),
(2, 2), and the union size is 9 −2 = 7. This computation shows clearly that cO = 2 is not
a simple sign: it is the net result after the positive contribution of pairwise intersections
cancels the negative contribution of the triple intersection.  If one looked only at the
normal-vector rank 2, one would miss this term and miscount the complement as 4.
   In general, the coefficients cX of Theorem 5.2 depend only on the intersection-lattice
structure, not on q; once the cX are found, the complement point count is the value at
q of the polynomial χA(q) in q. For a central arrangement (all hyperplanes through the
origin), the intersection lattice is a geometric lattice of rank r, and both the constant
term and the high-degree terms of χA(q) carry intersection-lattice information; at q = 2
the values of χA(2) are highly restricted, while at q ≥3 the values are richer.  This
explains why rank insufficiency does not appear at q = 2 but already appears at q = 3;
from the polynomial viewpoint, q = 2 is only a special evaluation point of χA(t), and
cannot represent the behaviour for t > 2.

                                        F3C.4 Implementation conventions of the  3 attainable-domain enu-
meration

Path B writes each multilinear polynomial as a triple of 8 coefficients and traverses the
38 = 6561 combinations; for each combination it evaluates on the 27 points and records
the zero set. If several different polynomials give the same zero set, only the least degree
is kept, and the set is counted once at that least degree; the zero function does not
participate in the readings.  This yields 3280 representable zero sets and the 11 pair
classes of Table 6.1.  Note: polynomial count and set count differ; for example there
are 162 quadratic equality polynomials but only 81 zero sets, because the nonzero scalar
c ∈F∗3 makes f and 2f have the same zero set. The “number of zero sets” in Table 6.1 is
deduplicated by set, so 162 corresponds to 81; Path A reports the polynomial count and
the set count separately, so the reader can check the two conventions. Proposition 6.4
and Table 6.1 use the set-count convention.
   The whole space F33 with zero-set size 27 does not appear in the table, because the zero
polynomial is excluded and a nonzero multilinear polynomial cannot vanish on the whole
space by Lemma 2.2. The empty set with zero-set size 0 is given by the nonzero constant
polynomial; all q −1 nonzero constants have the same zero set, the empty set, so the set
count is 1 and the least degree 0. The other rows use the same deduplication convention.
The F42 case differs: when q = 2, 2n = qn for any n, so every subset is representable, and


                                      43

<!-- page 44 -->

the only non-representable one is the whole space (since the zero polynomial is excluded);
hence the representable set count is 216 −1 = 65535, agreeing with the Path B reading.

C.5 Construction and boundary of the density-floor bound

The constant c of Theorem 7.1 is the lower bound on the thinnest-point mass, not half
the total-variation distance. Concretely, if the measure µ satisfies µ(x) ≥c/qn for all x,
then for any set A, µ(A) ≥c|A|/qn; this inequality holds for the complement as well, so
there may be two bounds, upper and lower, between µ(A) and the uniform mass. When
constructing sharpness with µc(x) = c/qn + (1 −c)1x=z, the thinnest-point mass is c/qn,
the heaviest point mass is c/qn + 1 −c; as long as c < 1, the measure is not uniform, but
the thinnest-point mass is exactly c/qn, so c cannot be enlarged.  If f has no zero, the
sharpness construction cannot be used, but then Prµ[f̸ = 0] = 1 and cβr ≤1; the lower
bound remains valid but not tight. The proof of Theorem 7.1 degenerates at c = 0 to the
trivial bound 0 ≥0, which does not conflict with the complete failure of Theorem 7.2.
   The relation between the density floor and product independence is as follows: if µ is a
product measure and the minimum atom mass of each coordinate distribution is mi, then
µ(x) ≥Qi mi; hence c = qn Qi mi is a usable density-floor constant, and Theorem 7.1
gives Prµ[f̸ = 0] ≥cβr. But this c is usually far smaller than Qj δ(j) of Theorem 4.2,
because the minimum point mass of a product measure multiplies the worst atom of
every coordinate at once, whereas Theorem 4.2 multiplies only the first r biases; hence in
the product-measure case Theorem 4.2 should be used first, and the density-floor bound
serves only as a general fallback for non-product dependent measures. The two bounds
meet at the uniform measure at c = 1 and the product bound βr, and both vanish at a
degenerate measure.

C.6 Literature positioning and reconcilable boundaries

One consolidated note is needed on the relation of this paper to the classical zero bounds.
The Alon–Füredi theorem gives an upper bound on the number of zeros of a polynomial
on an arbitrary finite grid [1]; Alon’s Combinatorial Nullstellensatz gives a coefficient
criterion for the existence of a nonzero point [2]; Bishnoi, Clark, Potukuchi, and Schmitt
extend the Alon–Füredi bound to a form weighted by the degree in each variable, and
discuss its relation to the Schwartz–Zippel bound systematically [3]; the probabilistic
identity-testing bounds of Schwartz and Zippel are in [4, 5]. Theorem 3.1 of this paper is
the special bound obtained from the multilinear slicing within this framework; its proof
is self-contained but claims no priority. The load of Theorems 3.4, 4.2 through 4.5, 5.2
through 5.3, 6.2 through 6.3, 7.1 through 7.2—the equality structure, exact product-
measure constants, intersection-lattice count, and indicator boundary—does not rely on
the equality classifications not written out in the above references.
  On hyperplane arrangements, Zaslavsky’s characteristic polynomial and region count
[6], the finite-field method of Athanasiadis [7], the arrangement theory of Orlik and Terao
[8], and the Möbius function theory of Rota [9] provide the standard background for
intersection-lattice counting; the affine blocking bound of Brouwer and Schrijver [10] and
the nowhere-zero linear mapping theorem of Alon and Tarsi [11] are adjacent work in the
finite-geometry blocking-set direction. This paper cites these works only as reconcilable
positioning, not as premises of its proofs; the inclusion–exclusion proof of Theorem 5.2
and the counterexample computation of Theorem 5.3 are both written self-contained in
the body. If a reader needs to check the page numbers or DOI of a reference, the journal


                                      44

<!-- page 45 -->

volume, issue, and DOI in the reference list govern; this paper does not cite web material
without volume, issue, or publication information.


Appendix D. Re-run Instructions and Dependency
List

To re-run,  first enter the V_src working directory.   In order, run v_check_a.py,
v_check_b.py, v_check_c.py, v_check_d.py, and then lock_readings.py; the first
four scripts write their same-named JSON files, and the last writes v_readings.json
and lock_readings.stdout.txt. The scripts depend only on the Python 3 standard
library, not on any third-party numerical package; all enumeration uses integer arithmetic
modulo q, and all floating point appears only in the product-measure sampling of Path
D. If only one theorem needs rechecking, the corresponding script can be run separately
and the same-named field in the JSON inspected; if the table numbers need rechecking,
v_readings.json governs, because table transcription may introduce typesetting errors
while the JSON is the locked source.
   The body of this paper does not run scripts or embed runtime output; all numbers
appear only in Appendix B and the locked files, and the body keeps the same significant
digits as the JSON when citing. The locked file v_readings.json has failure_total = 0;
the four-path JSON failure_total are respectively 0 for path A, 0 for path B, 0 for path C,
0 for path D. If a re-run finds a hash mismatch, first check the file path and encoding, then
the Python version; this paper gives no cross-version numerical consistency guarantee,
only that the above readings are reproducible under the locked version. The enumeration
sizes of paths A and B are respectively 65536, 81, 6561 functions; the configuration test
size of path C is 793 subfamilies of F23 and 9919 subfamilies of F33; the sampling size of
path D is 1000+1000+200+800 groups. These sizes and failure counts hold under the
hash lock of Appendix A.


Appendix E. Boundary Comparison

The table below compares the four residual boundaries of this paper with the treated
scope of the body, so that “locally proved” is not misread as “fully solved”. The column
“This paper treats” names the corresponding theorem or proposition in the body; the
column “Not treated” writes the open content of V-1 through V-4; the two columns do
not substitute for each other.





                                      45

<!-- page 46 -->

           Table .6: Treated scope of this paper and the four residual boundaries


 Boundary           This paper treats                           Not treated
                  Theorem 7.1 gives the density-floor linear
 V-1 dependent
                    bound; Theorem 7.2 gives the                  Optimal constants under general low-order
  measures
                      pairwise-independence counterexample         moments and the complete equality measure
                                                                                 class
                   Theorems 3.1 and 3.4 treat the multilinear
 V-2 general
                          layer; Lemma 3.3 gives the q ≥3 kernel           Non-multilinear polynomials, higher-degree
  polynomials
                       structure                                          reduction, and equality classes on general
                                                                             grids
 V-3 attainable       Proposition 6.4 exhausts n = 3, q = 3; Path B
                                                                        Representable-set decision and full
 domain            compares n = 2, q = 3 and n = 4, q = 2
                                                                     attainable-domain classification for general
                                                                         n, q
                     Chapters 3 through 6 treat only the finite field
 V-4 infinite fields    Fq; Chapter 4 treats only single-coordinate       Continuous limits in infinite fields, tensors
 and block tensors
                     product measures                              with dependence inside coordinate blocks,
                                                            and higher-order tensor measures


   The evidence labels are restated in full: Theorems 3.1, 3.2, 3.4, 4.2, 4.3, 4.4, 4.5,
5.1, 5.2, 5.3, 6.2, 6.3, 7.1, 7.2 are all proof-type (Proved); Lemmas 2.2, 2.3, 3.3, 4.1 are
proof-type auxiliary lemmas; Proposition 6.4 is measurement-type (Measured), with all
its numbers locked by Path B. Table 1.1 agrees with the index of Section 7.4; what is
“observed numerically” is not written as “holding for all n”, and the finite enumeration
of Chapter 6 is not used as the proof of the equality rigidity of Chapter 3. The four
machine-check paths all have failure_total zero, showing that the above readings have
no failure under the locked scripts and locked thresholds; this does not substitute for the
body proofs. The applicability range of the theorems of this paper follows the hypotheses
of each chapter, and the four residual boundaries follow V-1 through V-4 in Section 7.3.


Appendix F. Recomputable Materials, Readings and
Hashes

Three recomputable materials accompany the manuscript:  the recalculation  script
recheck-QSW.py, the readings ledger readings-QSW.csv, and the reading–theorem
correspondence in Table F.1. All three are pure standard-library implementations; the
last line prints ALL PASS when passed.  Every row of the readings ledger names its
theorem number; readings without a corresponding theorem do not enter the ledger.





                                      46

<!-- page 47 -->

                 Table .7: Correspondence between readings and theorems


 Reading             Value                     Theorem        Interpretation
                         Full enumeration of the
                     6560 nonzero functions of
 Theorem            3.1               q-ary    F3                                65535                                       nonzero                          3 plus the                                            Theorem 3.1    Enumerate                                                                                                         all                                                                                         multilinear                                                                                                              coefficient                                                                                                              vectors
  mass–degree             law                        functions                                     of                                F42; bound                                                           and evaluate                                                                        on                                                                                                               all qn points;                                                                                                check function
                         violations 0, minimum
                                                            by function |f̸ = 0| ≥((q −1)/q)rqn, i.e. the
                     margin 0
                                                                           integer lower bound (q −1)rqn−r.
                     100 disjoint-support
                       quadratic affine linear
 Theorem 3.2         products over F42; 0 of them
  equality sufficient     non-equality (140 equality    Theorem 3.2    Enumerate products of two disjoint-support
  class (q = 2)          functions in total, including                        affine linear forms over F42 (100 after dedup),
                       the extra non-product                         check each has degree 2 and nonzero count
                        equality class)                                  exactly (q −1)2q4−2 = 4; at q = 2 the equality
                                                                               class may be larger, and the rigid reverse of
                                                         Theorem 3.4 is claimed only for q ≥3.
                     162 degree-2 equality
 Theorem 3.4          functions in F33; 0 that do
  equality rigidity      not decompose into two      Theorem 3.4    Enumerate functions in F33 of degree 2 with
  (q = 3)                disjoint-support affine linear                   nonzero count exactly (q −1)2q3−2 = 12;
                      forms                                    compare one by one with all disjoint-support
                                                                                  affine linear products, checking the reverse
                                                                                     rigidity.
                     Three lines through the
 Theorem 5.3 rank     origin in F23: union 7 points,
  insufficiency         complement 2 points, union   Theorem 5.3    Enumerate the three lines x = 0, y = 0,
  counterexample      mass 7/9, normal matrix                   x + y = 0 on the 9 points of F23; check union
                     rank 2                                               size 7, complement size 2, mass 7/9, normal
                                                                        vector matrix rank 2.
                     6561 functions; nonzero
  Proposition 6.4 F33    functions give 3280 distinct    Proposition
  reachable                                                   Enumerate the 38 = 6561 multilinear functions
                        zero                                 sets,                              11 classes                                                of          6.4
  mass–degree pairs                                                            on F33; dedupe by zero set, take the least degree                          (zero-set                                        size,                                          least degree)
                                                       among all representations per zero set, count
                                                                     the (m, d) classes and set counts: (0, 0) : 1,
                                                                                  (4, 3) : 54, (6, 2) : 270, (7, 3) : 972, (9, 1) : 39,
                                                                                  (9, 2) : 594, (10, 3) : 864, (12, 2) : 108,
                                                                             (13, 3) : 270, (15, 2) : 81, (19, 3) : 27.
                      Plane x + y + z = 0 has 9
                         points; the three
                        coordinate-pair marginals
 Theorem 7.2
                      each have 1 point in every
  pairwise
                         9-grid (pairwise             Theorem 7.2    Uniformly take the 9 points of the plane
  independence
                      independence True); the                   x + y + z = 0 in F33; check one by one that the  insufficient
                          linear function x + y + z is                   3 × 3 joint counts of the three coordinate pairs
                          identically zero on the                          are all 1, and check the degree-one function
                        plane: True                             x + y + z vanishes on the whole support.



                     Table .8: Hashes of the recomputable materials


  File                             Content                                     First twelve digits of SHA-256
  recheck-QSW.py                    Recalculation script                    ca0e86abdee8
  readings-QSW.csv                 Readings ledger                        a856d96cb0bb


   The hash takes the first twelve digits of the SHA-256; one changed character changes
them, so they identify whether the delivered and recomputable materials are the same
version. The values in Table .7 are printed by the scripts, not hand-filled; assertions
outside script coverage do not appear in this table.





                                      47

<!-- page 48 -->

Appendix G. Line-by-Line Reproof and Correction
Record of Paper V

This appendix rechecks line by line the proofs of the 19 numbered propositions of Paper
V: Lemmas 2.2, 2.3, 3.3, 4.1; Theorems 3.1, 3.2, 3.4, 4.2, 4.3, 4.4, 4.5, 5.1, 5.2, 5.3, 6.2,
6.3, 7.1, 7.2; and Proposition 6.4. First listed are two defects in extended-real wording
found in the body and their corrections, then the reproof block by block in the original
numbering.
   G.1 Two extended-real wording defects and their body corrections.  (i)
Section 6.1 states in the base draft: “if indq(E) = +∞, then the right side of the sandwich
inequality of Section 6.2 is also +∞(when µ(E) < 1, . . . ).” This reverses the two ends of
the logarithmic lower bound: with d = indq(E), the core inequalities of Theorem 6.2 are
1 −µ(E) ≥βd (exponential form) and d ≥logq/(q−1)(1/(1 −µ(E))) (logarithmic form).
When d = +∞, βd = 0, and the exponential form reduces to 1 −µ(E) ≥0; the left
side of the logarithmic form is +∞, the right side is a finite number when µ(E) < 1, not
+∞. The body has been rewritten to interpret the two forms separately via β∞= 0 and
left side +∞, so that a non-representable set is not described as having a divergent right
side.
    (ii) The end of Theorem 6.2 states “if d = +∞, the above inequality . . . (right side
+∞or limit +∞)”, which likewise confuses the exponential and logarithmic forms. The
body has been corrected to: the exponential form holds automatically via β∞= 0; the
logarithmic form has left side d = +∞, right side finite or +∞, and holds as well.
The finite-d proof of Theorem 6.2 and the equality classification of Theorem 6.3 are not
affected by this wording correction.
   G.2 Block-by-block line-by-line reproof.
   (1) Lemma 2.2 (Uniqueness of the multilinear representative and zero-
function criterion).  Line 1: when n = 1, f = a0 + a1x1 vanishes at q ≥2 points;
take two distinct t1, t2, subtract the two equations a1(t1 −t2) = 0, hence a1 = 0, and
substituting back gives a0 = 0.  Line 2:  for n ≥2, write f = f0 + xnf1, with f0, f1
containing only the first n −1 variables. Fix any y; the degree-one function f(y, t) =
f0(y) + tf1(y) vanishes at all q ≥2 values of t, and as above gives f0(y) = f1(y) = 0.
Line 3: y is arbitrary, so by the induction hypothesis f0 = f1 = 0, hence f = 0.  If the
difference of two representatives vanishes at all points, the criterion makes the difference
the zero polynomial, so the representatives are equal; hence coefficients and functions
correspond one to one.
   (2) Lemma 2.3 (Fiber dichotomy and exact count). Line 1: fix y; if f1(y)̸ = 0,
the equation f0(y)+tf1(y) = 0 has the unique solution t = −f0(y)/f1(y) in the field, and
the remaining q −1 values of t are nonzero. Line 2:  if f1(y) = 0, then f(y, t) = f0(y)
is independent of t: when f0(y) = 0 all q values of t are zero; when f0(y)̸ = 0 all q
are nonzero. Line 3: sum by class of y: the first class contributes (q −1)|V (f1)|; the
second class contributes q only when f1(y) = 0, f0(y)̸ = 0, counted as q|{f1 = 0, f0̸ =
0}|, and the sum gives the formula.  Line 4:  the second term is nonnegative, hence
|V (f)| ≥(q −1)|V (f1)|; equality holds exactly when the second class is empty, namely
Z(f1) ⊆Z(f0).
   (3) Theorem 3.1 (q-ary mass–degree law). Line 1: when r = 0, f is a nonzero
constant, V (f) = Fnq , |V | = qn = (q −1)0qn−0. Line 2: for r ≥1, choose an occurring
coordinate i, write f = f0 + xif1; then f1̸ = 0 and deg f1 ≤r −1. Lemma 2.3 gives


                                      48

<!-- page 49 -->

|V (f)| ≥(q−1)|V (f1)|. Line 3: inductively |V (f1)| ≥(q−1)dq(n−1)−d, d = deg f1 ≤r−1.
Since (q −1)/q ≤1, the right side grows as d shrinks, hence ≥(q −1)r−1q(n−1)−(r−1). Line
4: multiplying gives |V (f)| ≥(q −1)rqn−r; dividing by qn gives Pr[f̸ = 0] ≥((q −1)/q)r.
   (4) Theorem 3.2 (Equality sufficient class). Line 1: the supports of the lj are
pairwise disjoint; when the product is expanded, each variable appears in at most one
factor, exponent at most one, so f is multilinear; each lj is nontrivial of degree one, and
the product has degree r. Line 2: in a field a product is nonzero exactly when every factor
is nonzero, so {f̸ = 0} = T{lj̸ = 0}; the factors depend on disjoint coordinate blocks,
and the events are independent under the product measure. Line 3: each nontrivial affine
linear form has nonzero probability (q−1)/q on its support (the degree-one equation has a
unique zero when the remaining variables are fixed), so the total probability is ((q−1)/q)r,
and multiplying by qn gives the point count.
   (5) Lemma 3.3 (Hyperplane kernel lemma). Line 1: when s = 1, l = a1x1 + c,
a1̸ = 0, unique zero t0 = −c/a1; the degree-one polynomial f = b0 + b1x1 vanishing at
t0 gives b0 = −b1t0, hence f = (b1/a1)l, and the kernel is one-dimensional span{l}. Line
2: for s ≥2, take the xs coefficient as̸ = 0, write l = l0 + asxs; on Hl, xs = −l0(x′)/as,
and substituting into f = f0 + xsf1 gives asf0 −l0f1 = 0 for all x′ ∈Fs−1q    . Line 3: the
exponent of each variable on the left is at most 2; when q ≥3, 2 < q, and a polynomial
of degree smaller than q in each variable that vanishes at all points has all coefficients
zero, so asf0 = l0f1 is a polynomial identity. Line 4: compare the x2j coefficients: the
coefficient of l0 on every j < s is nonzero, f1 is multilinear, so the coefficient of x2j in l0f1
equals that coefficient times the coefficient of xj in f1; the right side asf0 is multilinear
with no square terms, so all variable coefficients of f1 are zero, f1 = b a constant. Line
5: substituting back asf0 = bl0, f = (b/as)(l0 + asxs) = (b/as)l, kernel one-dimensional.
With the W-block, the multilinear space tensor-decomposes, and the kernel restricted to
Hl × FWq   is span{l} ⊗A(W), namely f = l · g with g containing only W; uniqueness
follows from the tensor basis.
   (6) Theorem 3.4 (Equality rigidity, q ≥3).  Line 1:  sufficiency follows from
Theorem 3.2; an overall scalar does not change the zero set or the nonzero probability.
For necessity, when r = 1, take l1 = f  itself. Line 2:  for r ≥2, choose an occurring
coordinate i, f = f0+xif1. The exact count of Lemma 2.3 is |V (f)| = (q−1)|V (f1)|+qN,
N = |{f1 = 0, f0̸ = 0}|. Line 3:  if N > 0, then |V (f)| > (q −1)|V (f1)| ≥(q −1)rqn−r
(applying Theorem 3.1 to f1 with d ≤r −1), contradicting equality; hence N = 0,
namely Z(f1) ⊆Z(f0), and |V (f1)| = (q −1)r−1qn−r forces deg f1 = r −1.  Line 4:
inductively f1 = c1 Qr−1j=1 lj, with pairwise disjoint supports not containing i. Put L = Q lj,
Z(f1) = S Hlj, and f0 vanishes on every Hlj. Line 5: peel offfactors one by one: first the
W-block form of Lemma 3.3 gives f0 = l1g1; on Hl2, because the supports are disjoint
one may freely choose the coordinates of supp(l1) so that  l1̸ = 0, hence g1 vanishes on
Hl2, giving g1 = l2g2; repeat r −1 times to obtain f0 = L · g, with g containing only the
remaining variables W. Line 6: f = L(g + c1xi). f has degree r while deg L = r −1; if
deg g ≥2, the degree-0-in-xi terms of Lg have degree at least r+1 and cannot cancel with
the degree-1-in-xi terms of xif1, so deg g ≤1. Line 7: lr = g + c1xi has coefficient c1̸ = 0
in xi, is nontrivial, its support in W ∪{i} is disjoint from all supp(lj); f = c1 Qrj=1 lj
(absorbing the constant), and necessity is proved.
   (7) Lemma 4.1 (Weighted fiber dichotomy). Line 1:  fix y;  if f1(y)̸ = 0, the
unique zero is ti(y) = −f0(y)/f1(y), and the conditional nonzero probability is 1 −
µi(ti(y)) ≥1 −maxa µi(a) = δi. Line 2:  if f1(y) = 0, the conditional nonzero probability
is 1{f0(y)̸=0} ∈{0, 1}, nonnegative; merging the two classes and averaging y under µ(i)


                                      49

<!-- page 50 -->

gives Pr[f̸ = 0] ≥δi Pr[f1̸ = 0]. Line 3: the proof uses only that the mass of each root
does not exceed the maximum atom mass, and does not require the heaviest atom to be
unique.
   (8) Theorem 4.2 (Product-measure law). Line 1: induct on r. For r = 0 the
constant is nonzero, Pr = 1.  If the smallest bias is 0, the right side contains 0 trivially;
below assume δi > 0. The case deg f = 0 is also trivial. Line 2: for deg f ≥1, choose
an occurring coordinate i, write f = f0 + xif1, f1̸ = 0 and deg f1 ≤r −1. Lemma 4.1:
Prµ[f̸ = 0] ≥δi Prµ(i)[f1̸ = 0]. Line 3: apply the induction to the (n −1)-dimensional
product measure:  Pr[f1̸ = 0] ≥Qr−1j=1 δ′(j), where δ′ is the non-decreasing ordering after
deleting δi.  Line 4: compare the products:  if δi lies among the first r of the original
ordering, after deleting it the first r −1 are the remaining terms of the original first r,
and δi Q δ′(j) = Qj≤r δ(j); if δi ranks after the r-th, the first r −1 of δ′ are the original first
r −1, and δi ≥δ(r), hence δi Qj≤r−1 δ(j) ≥δ(r) Qj≤r−1 δ(j) = Qj≤r δ(j).
   (9) Theorem 4.3 (Sharpness for product measures). Line 1: take the r coor-
dinates with smallest biases i1, . . . , ir; for each choose aj attaining µij(aj) = maxa µij(a).
Line 2:  lj = xij −aj has singleton disjoint support, and fr = Q lj  is nonzero, degree
r, multilinear.  Line 3:  {fr̸ = 0} = T{xij̸ = aj}; events on different coordinates are
independent, each probability 1 −maxa µij(a) = δ(j), so the product equals Qrj=1 δ(j).
Together with the lower bound of Theorem 4.2, the constant is exact and optimal.
   (10) Theorem 4.4 (Characterisation of the class preserving the uniform
constant).  Line 1: when each µi is uniform, δi = β = (q −1)/q, and Theorem 4.2
gives Pr[f̸ = 0] ≥βr; the first statement holds. Line 2:  if some coordinate j is non-
uniform, the q atom probabilities are not all 1/q, so the maximum is strictly larger than
1/q, and δj < 1 −1/q = β. Line 3: take the heaviest atom aj, f = xj −aj degree 1,
Pr[f̸ = 0] = Pr[xj̸ = aj] = δj < β; the first statement fails at r = 1. Hence the first
statement forces every coordinate uniform.
   (11) Theorem 4.5 (Single-coordinate shortfall law). Line 1: the other coordi-
nates have uniform bias β, δ ≤β; after ordering the first r are δ, β, . . . , β, product δβr−1;
Theorem 4.2 gives the lower bound for any f with deg f ≤r. Line 2: take l1 = x1−a1 (a1
heaviest atom), then choose any r−1 distinct coordinates among the remaining n−1 and
take a degree-one factor on each; the product f has disjoint supports and degree r. Line
3: Prµ[f̸ = 0] = δ · βr−1, equal to the lower bound; taking the infimum over all nonzero
f of degree at most r gives the equality, and the shortfall ratio is (δβr−1)/βr = δ/β.
   (12) Theorem 5.1 (Independent hyperplane capacity). Line 1: the linear part
of the affine map L(x) = (l1(x), . . . , lk(x)) has row vectors the normal vectors aj, rank
k, so the linear part is surjective, and L as an affine map is surjective. Line 2: for each
y ∈Fkq, the solution set is an affine subspace of dimension n −k (nonempty), size qn−k.
Line 3: x lies in no Hj iff every lj(x)̸ = 0 iff L(x) ∈(F∗q)k; the latter has (q −1)k values,
each with qn−k preimages, so the complement size is (q −1)kqn−k.
   (13) Theorem  5.2  (Intersection-lattice Möbius count).   Line  1:   for a
point x, write S(x) = {j   : x ∈Hj}.   Identity PB⊆S(x)(−1)|B| =  1S(x)=∅.  Line
2:  |U| = Px PB⊆S(x)(−1)|B| = PB(−1)|B|| T j∈B Hj|; the empty subfamily intersects
in Fnq , and empty-intersection terms are zero.   Line  3:  group by intersection X:
|U| = PX qdim X PB:∩B=X(−1)|B| = PX cXqdim X, where X = V  contributes only
from the empty subfamily, cV = 1.  Line 4:  for distinct hyperplanes, every nonempty
intersection is a nonempty affine subspace with qdim X points; the inclusion–exclusion
identity holds for any q and any rank.
   (14) Theorem 5.3 (Rank insufficiency). Line 1: F23 has 9 points. The three lines


                                      50

<!-- page 51 -->

through the origin each have 3 points and meet pairwise only at the origin, so the union
|E| = 3 · 3 −3 · 1 + 1 = 7. Line 2: the complement needs x̸ = 0,  y̸ = 0, x + y̸ = 0;
among (1, 1), (1, 2), (2, 1), (2, 2), only (1, 1), (2, 2) satisfy, |U| = 2, µ(E) = 7/9. Line 3:
the normal vectors (1, 0), (0, 1), (1, 1) have rank 2; applying the independent formula at
rank 2 alone gives 1 −((3 −1)/3)2 = 5/9, gap 2/9, so rank cannot decide capacity.
   (15) Theorem 6.2 (Mass–indicator sandwich). Line 1: d < +∞; take a nonzero
multilinear f with deg f = d, Z(f) = E, then Pr[f̸ = 0] = 1−µ(E). Line 2: Theorem 3.1
gives 1−µ(E) ≥βd. Take logarithms to the base q/(q−1) > 1: log(1−µ(E)) ≥d log β =
−d, rearranging d ≥logq/(q−1)(1/(1 −µ(E))). Line 3: when d = +∞, the exponential
form gives 1 −µ(E) ≥0 via β∞= 0; the logarithmic form has left side +∞, right side
finite or +∞, and holds.
   (16) Theorem 6.3 (Equality-curve rigidity). Line 1: sufficiency: if E = Sdj=1 Hlj
with disjoint supports, f = Q lj has Z(f) = E, deg f = d. Theorem 3.2 gives |V (f)| =
(q −1)dqn−d, so 1 −µ(E) = βd.  Line 2: indq(E) ≤d; Theorem 6.2 gives indq(E) ≥
logq/(q−1)(1/(1 −µ(E))) = d, hence ind = d and equality holds. Line 3: necessity: E is
indicated and equality holds; take the f attaining degree d, then |V (f)| = qn(1−µ(E)) =
(q−1)dqn−d, and f attains equality in Theorem 3.1; for q ≥3, Theorem 3.4 gives f = c Q lj
with disjoint supports, zero set the union. When d = 0, E = ∅.
   (17) Proposition 6.4 (Reachable mass–degree pairs at n = 3, q = 3). Line
1: the multilinear function space has 2n = 8 coefficients, values in F3, total functions
38 = 6561 (including the zero function), 6560 nonzero functions. Line 2: after deduping
by zero set, 3280 distinct zero sets result; each zero set is decided by a unique multilinear
function (up to a nonzero scalar), so 6560/2 = 3280 agrees with the enumeration. Line 3:
the enumeration stratifies by degrees 0, 1, 2, 3, counting the least degree and the point
count item by item, listing the reachable pairs; the set counts of Table 6.1 sum to 3280,
and the equality rows (0, 0), (9, 1), (15, 2), (19, 3) have set counts 1, 39, 81, 27, agreeing
with the construction count of Theorems 3.2, 6.3.  Line 4:  this is a finite exhaustive
certificate (Measured) and does not participate in the general proof of Theorems 6.2, 6.3.
   (18) Theorem 7.1 (Density-floor robust bound). Line 1: if µ(x) ≥c/qn for all x,
then for any set A, µ(A) ≥c|A|/qn = c·µuniform(A). Line 2: take A = V (f); Theorem 3.1
gives µuniform(V (f)) ≥βr, so Prµ[f̸ = 0] = µ(V (f)) ≥cβr. Line 3: optimality: when
Z(f) is nonempty, take z ∈Z(f), set µc(x) = c/qn (x̸ = z), µc(z) = c/qn + 1 −c, total
mass 1, the per-point lower bound holds. Line 4: µc(V (f)) = c|V (f)|/qn, since V (f)
does not contain z; taking the product-type f of Theorem 3.2 with |V (f)|/qn = βr gives
µc(V (f)) = cβr, so the factor c cannot be removed using only the c-floor.
   (19) Theorem 7.2 (Pairwise independence insufficient). Line 1: P = {x1 +
x2 + x3 = 0}, the projection (x1, x2) 7→x3 = −x1 −x2 is a bijection from P to F23, 9
points in total, and under the uniform distribution (x1, x2) is jointly uniform. Line 2:
by symmetry of the equation in the three variables, the joint distribution of any two
coordinates is uniform on F23; each coordinate takes every value 3 times, the marginals
are uniform, and the three coordinate pairs are independent respectively.  Line 3: on
P, f = x1 + x2 + x3 vanishes identically, Prµ[f̸ = 0] = 0 < β = 2/3; hence pairwise
independence cannot substitute for full product independence, and the uniform law may
fail completely under a non-product dependent measure.
   G.3 Recomputation boundary. The line-by-line reproof of this appendix uses
only the finite-dimensional linear algebra, homological algebra, and finite-field counting
already stated in the body; the ALL PASS of the accompanying recheck script serves
only as Measured calibration and does not substitute for the above universal reasoning.


                                      51

<!-- page 52 -->

The corrected body text agrees item by item with the formulas cited in this appendix;
for propositions not changed in the body, the proof lines correspond verbatim to the base
draft.

End of article.





                                      52