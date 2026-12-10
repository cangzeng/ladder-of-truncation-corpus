

<!-- page 1 -->

The Ladder of Truncation O2 - Direction Counting at
the Quaternion Arithmetic End
Zhou Changzheng, Zhou Ziqing
Email: ziqing-zhou@outlook.com
10 December 2026
Abstract
Generating directions in four-dimensional real space by integer quaternions of
bounded norm is a form of direction sampling that keeps the arithmetic exact.
This paper computes how far the resulting direction distribution departs from
the continuous uniform one, and gives the structure of that departure. The main
result is a three-part decomposition. First, in a spherical cap of half-angle ε about
any rational direction, the number of integer points always contains a quadratic
term independent of ε, with coefficient π divided by twice the primitive length of
that direction; the term comes from the freedom of the real coordinate on each
rational ray, and is independent of any accuracy. Second, dividing that term by the
equidistributed expectation gives a lower bound on the ratio that depends only on
the primitive length and on the square of εN, and which is unbounded as εN tends
to zero; hence an incompressibility: on scales whose angular resolution is finer than
about one part in N, the arithmetic end cannot serve as a uniform direction source,
and denser sampling cannot replace coarsening the angle. Third, the paper gives
the general form of this atomic term: when d free coordinates are projected away,
the atomic term is of order N1+d, with coefficient equal to the volume of the fibre
section divided by the primitive length. The angular resolution needed to push the
ratio below a given threshold is given explicitly, together with a correction factor
computable direction by direction and N by N. Measured coefficients at N equal
to twenty, thirty and forty differ from the theoretical value by quantities of order
one over N, in agreement with the derivation. The whole paper uses only four-
dimensional ball volumes, representation counts and elementary integral estimates.
Keywords: integer quaternions; direction sampling; spherical cap counting; representation
numbers; lattice deviation; spherical design
1
The Question and the List of Results
This chapter does three things: it replaces the vague phrase “whether the directions are
uniform” by a computable counting problem, gives three definitions, and lists the main
results. The definitions appear once, here, and are not repeated.
1


<!-- page 2 -->

The direction bookkeeping of multiscale geometry needs a set of directions and, for
each, the intersection data of several tubular neighbourhoods. If the directions are gen-
erated in floating point, the constants of the intersection volumes drift by uncontrolled
rounding; if they are generated from integer data, the arithmetic is exact at the price of
a non-uniform direction distribution. The latter is the object of this paper.
The concrete generation: take the integer quaternions of norm at most N, and use
the direction of the imaginary part as the direction, the real part not affecting it. The
direction set is therefore the normalisation of the triple of imaginary coordinates. The
sampling is common in numerical geometry because it is reproducible, and its distribu-
tion is usually dismissed with “it tends to uniform for large N”. This paper gives the
quantitative form of that sentence and says at which scale it fails.
Two layers must be kept apart. Global equidistribution can hold: fixing the norm at
m puts the integer points on a three-dimensional sphere, the representation numbers are
given by Jacobi’s formula, and these points form an orbit under the rotation group whose
distribution refines as m grows; that layer belongs to the theory of equidistribution of
integer points on spheres. This paper does not ask whether a sphere of fixed norm is
equidistributed, but whether, after stacking the spheres of different norms and projecting
to the two-dimensional sphere by the imaginary part, the projected distribution equals
the area measure. The projection discards the real part, and the real part is free; that is
the source of the deviation.
The shape of the deviation can be previewed in one sentence: along a rational ray the
real coordinate runs from minus some number to plus the same number, the count being
about twice the reciprocal of the primitive length times N 2; that ray lies inside any cap,
so no cap contains fewer points than it. The area of the cap grows like ε2, the ray term
like N 2, and the quotient of the two is a ratio that is unbounded as εN decreases. That
is the whole content of “incompressible”.
The method is three things only: the volume of the four-dimensional ball, the counting
of representation numbers, and elementary integral estimates. No fitted parameters, no
numerical optimisation, no “agreement within tolerance”. Every reading is an integer
count or a ratio of such counts, hence recomputable and refutable. A reader whose rerun
differs from a reading here has found a disagreement to be looked into.
The structure is as follows. Chapter 1 narrows the question and gives the list of four
results (Table 1.1 lists them one by one). Chapter 2 is a read-only ledger under frozen
rules. Chapter 3 gives the setting and two basic counts. Chapter 4 computes the single-
ray term. Chapter 5 gives incompressibility and the resolution floor. Chapter 6 gives the
general form of the atomic term. Chapter 7 gives the measurements and the error order.
Chapter 8 gives the algorithm and two hand-computable examples. Chapter 9 collects
the conventions of enumeration and the recomputation table. Chapter 10 is the ledger,
the boundaries and the delivery.
Three boundaries are written in advance. First, the paper asserts only for rational
directions; on irrational directions no integer point lies on the ray, the ray term vanishes,
and the deviation is decided by the next order. Second, the main result is one-sided:
it gives a lower bound, saying the deviation cannot be smaller than some quantity, and
gives no upper bound. Third, the correction factor has a multiplicative form only in the
ray-dominated range; beyond it the expression must be written as a sum.
The relation to two existing bodies of work must be stated. The first is the Kakeya-
type maximal estimate: that class asks how small the union of a tubular set can be, the
difficulty being that the directions are continuous and the tube width arbitrary; this paper
2


<!-- page 3 -->

asks how many points of a discrete direction set lie in a given cap, the difficulty being
the atomic term produced by arithmetic structure. Both use “direction” and “volume”,
but one is a problem of continuous measure and the other of lattice counting; the tools
differ and the conclusions cannot be transferred.
The second is the spherical design: a design integrates exactly the polynomials of
degree up to some order, and its error for smooth integrands is controlled. The indicator
of a cap is discontinuous, so a design can only approximate it; the atomic term of the
arithmetic end is precisely a source of discontinuity. The ranges of applicability therefore
differ: use a design when strict equidistribution is needed, use the integer end when exact
arithmetic is needed, but coarsen the angular resolution according to the formula of this
paper.
Why quaternions rather than complex numbers or octonions, in one sentence: the
quaternion norm is multiplicative (the norm is the sum of the squares of the components),
so “bound on the norm” and “bound on the components” agree on one and the same ball;
the complex numbers have two components only, the imaginary direction has two values
and there is no two-dimensional sphere to speak of; the octonions are non-associative,
and the multiplicative structure of integral octonions does not support the reading “the
real part is free”. The quaternions are therefore the smallest carrier of “the imaginary
part on a three-sphere, the real part one-dimensional and free”.
A reader’s guide. For conclusions only, read Section 1.3 and the list of Section 10.1;
for the derivation, Chapters 4 and 5; for the generalisation, Chapter 6; to recompute,
Chapter 2, Chapter 9 and Appendices A and B; to judge the boundaries of applicability,
Section 10.4. Nowhere does the paper ask the reader to accept “the author computed it”.
1.1
Definitions of the three objects
Definition 1.1 (Instance set and direction map). Call an integer quaternion of norm
at most N an instance, and denote its whole set by S(N). For each instance take the
triple of its imaginary coordinates; if that triple is not zero, divide it by its length, and
call the resulting unit vector the direction of the instance. Instances with zero imaginary
part take no part in the direction map. [Proved]
Preserved meaning. It fixes “generating a direction” as a pointwise computable map,
so that the direction set becomes the image of the triple of imaginary coordinates.
Easily misread as: supposing that discarding the real part makes it irrelevant—the
real part does not enter the direction, but it decides how many instances lie on one and
the same ray.
Three remarks. The instance set is a lattice-point ball in four dimensions, whose
cardinality grows like N 4; it is the denominator of every count below. The direction map
is undefined where the imaginary part vanishes, such instances numbering O(N) in all,
and the paper excludes them explicitly in every count. And the imaginary and real parts
are not symmetric: the imaginary part decides the direction, the real part is only a free
coordinate along the ray. That asymmetry is the source of all deviation, and is used
repeatedly below.
Definition 1.2 (Cap and cap count). Given a unit vector u and a half-angle ε between
zero and one, call the number of instances inside the spherical cap centred at u with half-
angle ε the cap count, written C(N, ε, u). The spherical measure of the cap is (1−cos ε)/2,
which expands as ε2/4 plus higher order terms. [Proved]
3


<!-- page 4 -->

Preserved meaning. It fixes “how many points lie near a direction” as an integer, so
that “whether uniform” becomes a comparison of two integers.
Easily misread as: supposing that because the denominator of the cap measure is four,
the cap is a quarter of the sphere—1−cos ε approaches one half at ε equal to one radian,
and dividing by two gives the share of the whole sphere.
A convention must be written: the cap measure is an area ratio, not a solid-angle
ratio. The whole sphere has area 4π, the cap has area 2π(1 −cos ε), and the quotient is
(1 −cos ε)/2. For small ε the cap measure is about ε2/4.
Definition 1.3 (Equidistributed expectation and relative deviation). Dividing the cap
count by the total number of instances gives the empirical measure of the cap; comparing
it with the cap measure gives the relative deviation. If the relative deviation tends to zero
as N grows, the sampling is called equidistributed at scale ε; if it does not, there is an
incompressible deviation at that scale. [Proved]
Preserved meaning. It fixes “uniform” as the limit of a ratio, so that “whether uniform”
becomes “whether the limit is zero”.
Easily misread as: supposing a ratio not exceeding one means uniform—every conclu-
sion of this paper is that the ratio is far above one.
The three must be kept apart: the cap count is an integer, the instance total is an
integer, and their quotient is the empirical measure; the cap measure is a real number
and is the expectation. The relative deviation is the quotient of the empirical measure
by the cap measure. The three objects belong to an integer layer and a real layer, and
mixing them produces meaningless phrases such as “four point three points”.
1.2
The replacement: from “whether uniform” to “which term
dominates”
The usual question is whether the directions tend to uniform for large N. In this frame-
work that question cannot be answered, because “tend” needs a scale parameter; without
a scale “whether uniform” is rhetoric.
The replacement here is: split the cap count into three parts, the points already on
rays, the remaining points in the cap, and the endpoint correction, then estimate the
order of each.
The first part can be computed exactly (Chapter 4), the second only
up to order (Chapter 6), the third is O(N). “Whether uniform” then becomes “which
term dominates”: when the first part is far larger than the second, the cap count is
monopolised by the ray term and the sampling cannot be uniform at that scale; when
the second dominates, the cap count is controlled by the volume term and the sampling
is approximately uniform. The boundary between the two is the cross scale of Chapter 5.
One direct consequence: the conclusions become conditional. Not “the arithmetic end
is not uniform”, but “it is not uniform while εN is below some quantity, and approx-
imately uniform above it”. The condition sits in the denominator, and the reader can
decide which side a given parameter falls on.
1.3
List of results
Four main results. Table 1.1 gives their nature and location.
4


<!-- page 5 -->

Table 1.1: The nature and location of the four main results
Result
Nature
Chapter
Dependency
Single-ray count
Quantitative identity
4
Free real part and Riemann sum
Cap lower bound and ratio
One-sided inequality
5
The ray lies in the cap
Resolution floor
Exclusionary criterion
5
Necessary condition of the above
Fibre volume law
Generalising identity
6
Volume of the fibre section
Reading of Table 1.1. The second column is the nature, and each of the four words has
a definite meaning: a quantitative identity gives a coefficient, a one-sided inequality gives
one side only, an exclusionary criterion says “nothing finer is possible”, a generalising
identity moves the conclusion to arbitrary codimension. The four words correspond one
by one to the ledger of Section 10.5, so the reader can cross-check.
Beyond the four there are two things that run through the paper without being
listed as main results: the cross scale, which joins the two inequalities into a piecewise
description, and the correction factor, which turns the deviation from something to avoid
into something computable. Both appear in Chapter 5 and Chapter 8 and occupy no row
of Table 1.1, because neither is an independent theorem.
1.4
The increment
The increment lies in three places. First, the ray term is turned from an intuition into
an identity: not a lower estimate but an exact asymptotic, with coefficient π divided by
twice the primitive length. Second, “incompressible” is turned from an adjective into a
ratio lower bound, from which a resolution floor follows; being exclusionary, its use is to
deter rather than to guarantee. Third, the quaternion special case is moved to arbitrary
codimension: the order of the atomic term is decided by the number of projected-away
free coordinates, the coefficient by the volume of the fibre section. The quaternions are
merely the case d = 1.
None of the three needs a new tool.
They need only three old tools in the right
places: ball volume, representation numbers, Riemann sums. The value of the paper
should therefore be measured by whether the constants are computed correctly, not by
whether a new method is proposed.
1.5
Notation
Throughout: N is the norm bound; S(N) the instance set; m a primitive integer vector
with length |m| = L; u the normalisation of m; ε the cap half-angle; C the cap count; V
the equidistributed expectation; R the single-ray count; d the number of projected-away
free coordinates; ω the volume of the unit ball of the corresponding dimension.
Three easily confused points. “Primitive length” means the Euclidean length of the
primitive integer vector, not its largest component. “εN” is a product of two numbers,
not a new symbol; it recurs throughout because the leading term of the ratio depends
only on it. “Volume term” means the equidistributed expectation, which grows with N 4
and ε2; “ray term” means the count along a ray, which grows with N2 and is independent
of ε. The orders differ, hence a crossing is inevitable.
5


<!-- page 6 -->

1.6
Three samplings compared
Direction sampling has three common routes; their objects and prices are stated, and the
position of this paper becomes visible.
The first is floating-point sampling: unit vectors from some low-discrepancy sequence.
The price is rounding at every step, so the constants of intersection volumes drift with
the order of operations; the gain is arbitrarily fine directions. This paper does not take
it, since it has no arithmetic end and the ray term does not exist.
The second is the spherical design: a set of points integrating low-degree polynomials
exactly. The price is that the point set is generally not given by integers, so the arithmetic
is inexact; the gain is that equidistribution has a strict meaning. This paper is comple-
mentary: the error of a design is controlled for smooth functions and only approximate
for a discontinuous indicator such as a cap.
The third is the integer end (this paper): directions given by the imaginary part of
integer quaternions. The price is that the atomic term is incompressible, so the angular
resolution has a floor; the gain is that all operations are exact and reproducible, and the
atomic term is computable and correctable. Each of the three has its own range, and
none covers all needs.
A misuse of the comparison to prevent: reading “the integer end has a deviation”
as “the integer end is unusable”. It is usable at coarse scale, and the deviation can be
cancelled by the correction factor; it simply cannot serve as a uniform source at small
εN. That distinction is where the whole engineering meaning of this paper lands.
An expectation to state in advance. This paper offers no positive scheme for how
to construct an equidistributed set of integer directions; it offers why any such scheme
carries an incompressible atom, and at which scale it can be tolerated. The former is a
lower bound, the latter a partition. The reader should leave with a map of zones, not an
algorithm.
A note on the word “deviation”. It means the ratio of the cap count to the expectation,
not their difference. The two differ: the difference grows with N 4, the ratio may decay
with N. A reader who takes the conclusions to say “the absolute difference is large” has
the direction reversed: the ratio is unbounded at fine scale and can be small at coarse
scale.
A note on the division between list and proof. The four results of Section 1.3 are a
list, so that in three minutes the reader knows what the paper does; but a list carries no
proof, and the proofs are in Chapters 4 to 6. Where the two conflict, the proof prevails;
a list disagreeing with a proof is a gap to be entered in the record of corrections.
A note on the premise “rational direction”. Whenever a formula here is cited, the
reader should first ask whether the direction is given by integers.
If so the formula
applies; if not it does not apply, and the inapplicability is not approximate but a change
of object. This note is stated formally in Section 6.3 and flagged here in advance.
2
External Ledger and the Machine-Checked Record
This chapter is read-only. Four records were frozen before writing and one rerun record
was added later, and the text may cite record numbers only. The point of freezing is to
separate what was computed from what is claimed.
6


<!-- page 7 -->

2.1
The rule book
Rule book number R1, frozen on 8 December 2026. Four rules: record only checks actually
run; mark everything not run as not run with the reason; keep failures and deviations,
opening a new number rather than folding them into the original record; and for each
record state the input domain, the mode of execution, the raw output and the verdict.
All checks here are integer enumerations, so the third rule matters especially: once
a boundary of enumeration changes, the “measured coefficient” refers to another object.
Any change of boundary must open a new number.
2.2
Record C1: the coefficient at three points
Object: the coefficient of Theorem 4.1. Input domain: N equal to twenty, thirty and forty;
cap axis the first coordinate direction; cap half-angle one hundredth of a radian; instances
with norm squared positive and at most N 2; zero imaginary parts excluded. Mode: a
quadruple loop (one over the real part, three over the imaginary part) enumerating all
instances, counting those inside the cap, then dividing the count by N 2 to obtain the
coefficient reading. The number of loop levels must match the four-dimensionality of
the instances; an earlier draft wrote “triple loop”, omitting the real part, and has been
corrected.
Raw output: 1.5200 at N = 20; 1.5333 at thirty; 1.5450 at forty. Verdict: the three
rise monotonically towards the theoretical 1.5708; the deviations are 0.0508, 0.0375 and
0.0258.
One check: the ratios of successive deviations are about 1.36 and 1.45, close to 30/20
and 40/30, so the deviations fall like the reciprocal of N, not like its square. This agrees
with the fitted slope 1.05 of Chapter 7.
2.3
Record C2: the ratio at three points
Object: the ratio lower bound of Theorem 5.1. Input domain: the same enumeration
as C1, with N equal to twenty, thirty and forty, corresponding to εN equal to 0.2, 0.3
and 0.4. Mode: divide the cap count by the equidistributed expectation to obtain the
measured ratio; compute the bound directly from the formula.
Raw output: bounds 31.8, 14.1, 8.0; measured ratios 30.8, 13.8, 7.8. Verdict: all three
lie about three per cent below the bound, a difference coming from the o(1) term and the
endpoint correction and not constituting a counterexample; all three are far above one,
consistent with “the arithmetic end cannot serve as a uniform source at fine scale”.
One property must be written: the measured value being slightly below the bound
does not mean the theorem is wrong, but that the bound discards the positive contribution
of the O(N) endpoint. Discarding it makes the bound strict, so the measurement may
fall below it; only a measurement far above it would indicate a defect in the formula.
2.4
Record C3 (voided): small-scale complete enumeration
Object: the honouring of Theorem 4.1 at small N, and the assertion of Section 6.3 about
irrational directions. Input domain: N from one to six, all instances enumerated one
by one; directions classified by the triple of imaginary coordinates; the load of each ray
counted. Mode: group by direction, count group by group, compare with the asymptotic
value of the formula.
7


<!-- page 8 -->

Raw output (the words of C3 at the moment of freezing): for N from one to three the
difference between the ray load and the formula exceeds half the leading term, a range
where the asymptotic has not yet taken hold; for N from four to six the difference falls
below one third of the leading term. On irrational directions the load is always one (one
point per direction), consistent with Section 6.3. Verdict: the asymptotic does not apply
at small N—this verdict does not hold, and the record is voided.
Reason for voiding: C3 says that for N from one to three the difference exceeds half
the leading term, whereas Table 8.1 and the table of the same content in Section 8.3 give,
for N equal to one, two, three, four and six, difference ratios of about thirty-six, thirty-
six, twenty-two, twenty and twelve per cent, none above half. An independent rerun (axis
direction, primitive length one, stratified by λ, the layer counts being 1 at N = 1; 3 and
1 at two; 5, 5, 1 at three; 7, 7, 5, 1 at four; 11, 11, 11, 9, 7, 1 at six, totals 1, 4, 11, 20,
50; leading terms π/2 times N 2 equal to 1.5708, 6.2832, 14.1372, 25.1327, 56.5487) gives
difference ratios of 36.34, 36.34, 22.19, 20.42 and 11.58 per cent, in agreement with the
table and not with the words of C3. By the third rule of Section 2.10 both are kept: C3
is marked voided and not deleted, the conflict itself is registered as open item U-1, and
the rerun takes the new number C5, the old number not being reused.
Open item U-1: the words of record C3 (voided) conflict with the convention of
difference ratios in Table 8.1 and the table of Section 8.3. Both sets of numbers are kept:
C3 says “above half for one to three”, the table says “thirty-six, thirty-six, twenty-two,
twenty, twelve”. By the third rule of Section 2.10 the conflict is registered here and folded
into no record; the rerun C5 agrees with the table, so the verdict side follows the table
and C5, and the words of C3 remain only as a trace of a one-off error. The item occupies
no ledger row; the ledger remains thirty numbered statements.
Record C5, the rerun of the small-scale complete enumeration replacing the voided
C3. Object: as C3, the honouring of Theorem 4.1 at small N. Input domain: N from
one to six, axis direction, primitive length one, stratified by λ, each layer counting the
integer points of a two-dimensional disc, directions classified by the triple of imaginary
coordinates; the boundary fixed at six before running. Mode: enumerate the integer
points layer by layer and accumulate, then compare point by point with the leading term
π/2 times N 2. Raw output: layer counts 1 at N = 1; 3 and 1 at two; 5, 5, 1 at three; 7, 7,
5, 1 at four; 11, 11, 11, 9, 7, 1 at six. Totals 1, 4, 11, 20, 50; leading terms 1.5708, 6.2832,
14.1372, 25.1327, 56.5487; difference ratios 36.34, 36.34, 22.19, 20.42 and 11.58 per cent.
Verdict: none of the difference ratios from one to six exceeds half, so “above half for one
to three” does not hold; for N at least four the ratios fall to twenty and twelve per cent,
and the usable boundary “at least four” is supported by 20.42 and 11.58 per cent; the
22.19 per cent at N = 3 also does not exceed half, so that boundary is conservative. On
irrational directions the load is always one, consistent with Section 6.3. All four items
(input domain, mode, raw output, verdict) are present, in agreement with rule book R1.
2.5
Record C4: entries not run
Object: an upper bound on the non-ray points inside the cap (the dual side of Theo-
rem 5.1); coefficient readings for N above one hundred. Status: not run. Reason: the
former needs an estimate for lattice counting in convex bodies, which this paper does not
give; the latter needs a stratified summation implementation whose single-machine time
is unacceptable.
Verdict: not run is a choice of scope. Section 10.4 registers these two as boundaries
8


<!-- page 9 -->

G-1 and G-2 with restart conditions.
2.6
Freeze declaration
The four records were not altered after freezing; a further rerun record C5 has its bound-
ary (the upper limit of N equal to six) likewise fixed before running and unchanged at
freezing. C1 and C2 share one enumeration, whose boundary was fixed before running;
the upper limit of N for C3 was fixed at six before running (the record was later voided,
see Section 2.4); the status of C4 was so at the moment of freezing.
One boundary must be written: all readings are integer counts and their ratios; the
ratios are floating point but quoted to three or four significant figures only, so there is no
“agreement within tolerance”; if two readers differ in the first three figures, that is a real
disagreement.
2.7
Coverage of the ledger
The four records and one rerun (C5) cover three kinds of assertion: quantitative (C1, C2),
small-scale honouring (C5, replacing the voided C3), and the registration of an entry not
run (C4). Two kinds are not covered: the upper-bound side and the large scale, both not
run. The division agrees with the boundary table of Chapter 10.
2.8
Citation format
Ledger citations read “record C number”, literature citations bracketed numbers. If the
basis is that this paper computed it, cite the record; if the basis is only that some book
says so, cite the book.
The format guards against substituting the authority of the
literature for one’s own check.
2.9
Shelf life
The ledger expires on two conditions. If an independent recomputation of the same object
differs in the first three figures, the corresponding record expires and a new number must
be opened. If the definition of the cap changes, for instance if the half-angle is replaced
by an area ratio, the record expires, because what was checked is no longer the same
object.
Beyond these two the ledger does not expire because new literature appears: it records
what this paper computed, not the consensus of the field.
2.10
Interface and conventions
Three interface rules. The text cites records by number only and does not restate the
numbers, avoiding a second version. If a theorem of the text conflicts with a record,
the theorem prevails, and the record is reopened with the conflict written down. If two
records conflict, both are kept and the conflict is registered as an open item.
A practical detail: the “cap half-angle” in a record must mean what Definition 1.2
means (a half-angle, not an area ratio, not a proportion of the total norm). A record
using another writing must state the conversion inside the record, otherwise it is incom-
parable with the text. Section 7.4 states this as a proposition, precisely so that a drift of
convention has a pointed location.
9


<!-- page 10 -->

A trade-off to state: the ledger is collected in this chapter and not scattered through
the chapters. Two reasons: collecting makes a single check possible; collecting makes “cite
the record number” an explicit act. Scattered, records become footnotes, and footnotes
are the most easily skipped.
A note on reading C2. The measured ratio lying slightly below the bound is often
misread as “the bound fails”. The correct reading: the bound is given by the leading
term, discarding the positive O(N) contribution and the o(1) term, hence it is strict;
the measurement inside three per cent below it shows that what was discarded is indeed
smaller than the leading term. A measurement far above would instead show that the
“remaining points” contribute significantly, weakening the corollary of Theorem 5.1.
A note on the writing of “not run”. C4 is marked not run with the reason, treating it
as an explicit blank rather than “left for later”. The difference is checkability: the former
lets one judge when it will be filled, the latter does not. This agrees with the second and
third rules of the rule book.
A note on reading C5 (formerly C3, voided). The value of the small-scale complete
enumeration is that it gives a lower limit for where the asymptotic becomes usable.
Without C5 a reader could only try N at least twenty, with no evidence for the behaviour
between four and ten. C5 fills that stretch: a difference ratio of 20.42 per cent at N = 4
and 11.58 at six, at the price of a few lines of enumeration. The words of C3 (“above half
for one to three”) disagree, and are therefore kept as a trace only, never as a basis.
3
The Setting and Two Basic Counts
This chapter fixes the denominator and the numerator. Three things: the order of the
exceptional set, the total number of instances, the equidistributed expectation; plus one
term, the rational direction. Every ratio below takes the two counts of this chapter as
denominator and expectation.
3.1
The exceptional set
Lemma 3.1 (Number of instances with zero imaginary part). An instance with zero
imaginary part has all three imaginary coordinates zero and a real part equal to plus
or minus one up to plus or minus N, so there are 2N of them, of order O(N). They
are negligible against the total number of instances (of order N 4), but must be excluded
explicitly in any pointwise enumeration. [Proved]
Preserved meaning. It fixes the exceptional set on which the direction map is undefined
as a countable set, making the exclusion an explicit act.
Easily misread as: supposing that order O(N) may be ignored—it is negligible asymp-
totically and not negligible in an enumeration, and the two are different.
Proof. Zero imaginary part means b = c = d = 0, leaving only the real part a; the norm
condition reduces to |a| ≤N, hence 2N instances.
A practical warning. Filtering by “norm squared of the imaginary part non-zero”
excludes these points automatically; filtering by “the triple of imaginary coordinates not
all zero” is equivalent. Either way the filter costs one comparison, and either way it must
be written: omitting it adds 2N to the count, which after division by N 4 still shows at
small N (one tenth at N = 20).
10


<!-- page 11 -->

3.2
The total number of instances
Lemma 3.2 (Total number of instances). The number of instances is the volume of the
four-dimensional ball times N 4, namely π2N 4/2, plus O(N 3). [Proved]
Preserved meaning. It gives the denominator an explicit asymptotic, so that “density”
has a definite meaning.
Easily misread as: supposing the four-dimensional ball volume to be π3—the unit ball
in four dimensions has volume π2/2.
Proof. The number of integer points of the four-dimensional lattice inside a ball of radius
N is asymptotic to the volume of that ball, that is the unit volume times N 4; the boundary
layer contributes the order of the surface area, O(N 3). The unit ball volume in four
dimensions is π2/2.
One check: at N = 20 the leading term is about 4.93 × 104 (π2 ≈9.87, halved 4.93,
times 160 000), and the actual count is slightly above it, the difference sitting in the
boundary layer; that difference is of the same order as the O(N 3) of the lemma, hence
consistent.
3.3
The equidistributed expectation
Lemma 3.3 (Equidistributed expectation). The equidistributed expectation of a cap is
the total number of instances times the cap measure, that is π2N 4ε2/8 plus lower order
terms (including an ε4 term and an N 3 term). [Proved]
Preserved meaning.
It fixes “how many points there should be if uniform” as an
explicit expression, making ratios comparable.
Easily misread as: supposing the ε4 term of the expectation may be dropped—harmless
at small ε, it is part of the leading term as ε approaches one.
Proof. The leading term of Lemma 3.2 multiplied by the cap measure (1 −cos ε)/2; the
cap measure expands as ε2/4 −ε4/48 plus higher terms. Multiplying gives π2N 4ε2/8,
with remainder an ε4 term and an N 3 term.
The two factors of the expectation must be read separately. The N 4 comes from the
number of instances, the ε2 from the cap area; the former is “how many points”, the latter
“what share the cap takes”. Every conclusion of this paper comes from their competition:
the ray term grows only like N 2 while the expectation grows like N 4, so at small ε the
ray term must win.
3.4
Rational directions and primitive length
Definition 3.4 (Rational direction and primitive length). A unit vector u is a rational
direction if there is an integer vector m with u the normalisation of m and the three
components of m pairwise coprime. Such an m is unique up to sign; it is called the
primitive vector, and its Euclidean length the primitive length. [Proved]
Preserved meaning.
It fixes “the direction is given by integers” as a coprimality
condition, so that the primitive length becomes a property of the direction and not of
the chosen vector.
11


<!-- page 12 -->

Easily misread as:
supposing the primitive length may be taken as the largest
component—it must be the Euclidean length, otherwise neither the coefficient nor the
integral matches.
Three remarks. Coprimality makes the primitive vector unique up to sign, so the
primitive length is a function of the direction. A non-primitive integer vector gives the
same direction but is not the primitive vector; using its length shrinks the coefficient by a
factor while the count does not change, so the formula and the reading disagree. And on
an irrational direction no integer point lies on the ray (Section 6.3), so every quantitative
conclusion here presupposes a rational direction.
A contrast easily confused. If the direction is given by a normalised real vector (a
floating-point direction), the primitive length is undefined and the whole formula fails.
That is not a defect of the formula but a change of object: on a floating-point direction the
ray is no longer discrete and the counting problem degenerates into a measure problem.
3.5
Two conveniences of four dimensions
Four dimensions offer two conveniences that let the formulas be written to the end without
undetermined coefficients.
First, the four-dimensional unit ball volume is π2/2, with no square root and no
tabulated constant.
The expressions for the total and the expectation are therefore
elementary closed forms, and the reader can multiply them out.
Second, the multiplicativity of the quaternion norm makes “norm bound N” and
“component bound N” agree: a point of norm at most N has every component of absolute
value at most N. The quadruple loop of the enumeration is therefore equivalent to the
ball condition, with no case of “component out of bounds but norm within bounds” to
handle. Neither convenience changes the conclusions; both shorten the derivation and
the implementation.
A warning: convenience is not necessity.
The same conclusions hold in five and
six dimensions (the general formula of Chapter 6 is written for that), with the constants
replaced by the ball volumes of the corresponding dimensions and the closed forms longer.
A note on the choice of denominator. The denominator is the total number of instances
and not “the number of directions inside the cap”, since the latter itself depends on the
cap and would make the ratio a quotient of two interdependent quantities. With the
total as denominator the expectation becomes the explicit expression “how many points
if uniform”, and the ratio acquires the reading “how many times the expectation”.
A note on the order of the lemmas. The exceptional set comes first, then the total,
then the expectation. The reason: the exceptional set decides which points do not take
part, the total decides the denominator, the expectation decides the expectation. Writing
the expectation first would suggest that the cap count may be divided by the total directly,
whereas the exceptional points must be excluded first, otherwise the ratio is off by five
per cent at small N (Section 3.1).
A note on the intuition of the expectation. If the instances were thrown onto the
sphere one by one without favouring any region, the cap would take the share of its area.
The equidistributed expectation is the numerical form of that sentence. The trouble with
the arithmetic end is that the projection favours rational directions, so the actual share
exceeds the expectation, and by how much is decided by the ray term.
A small trap about the total. The number of integer points in the four-dimensional
ball is not the N 4 term plus zero: the boundary layer contributes the order of the surface
12


<!-- page 13 -->

area, N 3. Within the parameters here the boundary layer is about 3/N of the leading
term, fifteen per cent at N = 20. Anywhere the ball volume is used as an exact value,
that quantity is missed. This paper uses it only inside asymptotics.
A note on the division between the two counts. The total is the denominator and
the expectation is the expectation; both are given in this chapter, so every ratio below
depends only on these two expressions and on Theorem 4.1. That dependence on three
formulas makes the paper easy to check: three lines of algebra reproduce the form of
every main result.
4
The Single-Ray Term
This chapter computes one ray. The conclusion is an exact asymptotic: along the ray of
a primitive direction m, the number of instances of radius at most N is πN 2/(2L) plus
O(N). That expression is the hinge of the paper, since every lower bound below is read
off it directly.
4.1
The theorem
Theorem 4.1 (Single-ray count). Let m be a primitive integer vector of length L and u
its normalisation. Denote by R(N, m) the number of instances on the ray along u with
radius at most N. Then R(N, m) = πN 2/(2L) + O(N). [Proved]
Preserved meaning. It turns “how many points on a ray” from an intuition (the real
part is free, so many) into an identity with a coefficient.
Easily misread as: supposing the coefficient independent of the direction—it varies
inversely with the primitive length, and the “simpler” the direction (the smaller L) the
denser the ray.
Proof. The condition that the imaginary part be λm separates the real part from λ, with
λ a positive integer. For each λ the norm of the imaginary part is λL, and the feasible
real part a satisfies |a| ≤
√
N 2 −λ2L2, so the number of integers a is twice the floor of
that bound plus one. Hence R is the sum over such λ.
Rewrite the sum as a Riemann sum with step L: put t = λL, the summand is
2
√
N 2 −t2, and multiplying by the step approximates the integral. The integrand is
monotone, so the difference between the right-endpoint rectangles and the integral is
controlled by the total variation, which is N; the error is therefore O(N). The integral
is a quarter of the disc area, πN 2/4, and twice it is πN 2/2. Adding the loss from taking
floors, at most one per term over O(N/L) terms, and the accumulated constants, still
leaves O(N).
One detail of this proof is easily skipped: the upper limit of λ is N/L, so the number
of terms is O(N/L) and the accumulated floor loss is O(N/L), not O(N). Both lie inside
O(N) and so do not affect the conclusion; but a reader writing the error order finely must
write O(N/L) + O(1). The ledger records only O(N), since the leading term is of order
N 2.
13


<!-- page 14 -->

Figure 4.1: One ray, its layers, and the half-disc whose area gives the coefficient
t = λL
a (real part)
p
N2 −t2
λ = 1
λ = 2
λ = 3
λ = 4
λ = 5
Per layer λ: the imaginary part is fixed; the
real part runs over 2⌊
√
N2 −λ2L2⌋+ 1
integers, equally above and below the axis.
Summing over the layers with step L: the
half-lengths trace the ellipse, and the enclosed
area, doubled, is the ray count.
Coefficient π/(2L): the π comes from the
area, the factor two from the two signs of a.
No ε anywhere: the ray term does not know
the cap angle (Proposition 4.3).
Reading: each vertical segment is one layer λ, and the dots are the integers of a the layer admits.
The shaded half-disc has area πN2/2, which at primitive length one is exactly the coefficient π/2
times N2.
Reading of Figure 4.1. The left panel is the plane of (t, a): the horizontal axis carries
the imaginary length t = λL, the vertical axis the free real coordinate. The dots are
integer values of a actually available at each λ. The right panel states the three steps of
the proof: fix a layer, count its integers, sum over layers into a quarter disc.
4.2
Error control
Lemma 4.2 (Error of the Riemann sum). Let the integrand be monotone and bounded
on [0, N], with total variation N, and let the step be L. Then the difference between the
right-endpoint rectangles and the integral is at most NL + O(1). The error is therefore
O(N) exactly when L is bounded; if L grows with N the error order changes. [Proved]
Preserved meaning. It fixes the sentence “the sum may be replaced by the integral”
as an estimate carrying the step, making the error order checkable.
Easily misread as: supposing monotonicity suffices—monotonicity gives the total vari-
ation, and a bounded step is still needed for O(N).
Proof. For a monotone function the difference between right-endpoint rectangles and the
integral equals the sum of the increments on the subintervals times the step, bounded by
the total variation times the step. The total variation of the integrand is N (falling from
N to zero), so the error is at most NL. The floor loss is counted separately, of the order
of the number of intervals.
14


<!-- page 15 -->

This lemma explains one phenomenon: the larger the primitive length, the larger
the step and the larger the error. The readings here are therefore most accurate at small
primitive length (step one at L = 1) and deviate more at large primitive length. Chapter 7
measures with L = 1 (cap axis the first coordinate direction) precisely to minimise this
error.
4.3
Independence of the angular resolution
Proposition 4.3 (Independent of ε). The right-hand side of Theorem 4.1 contains no
ε. Hence for any ε, as long as the cap contains the ray, the cap count is at least that
right-hand side. This is the whole technical content of “incompressible” below. [Proved]
Preserved meaning. It writes “the ray term is independent of the angle” as an explicit
proposition, so that “densifying cannot replace coarsening” has a basis.
Easily misread as: supposing independence means the ray term always dominates—it
dominates only while εN is small, and beyond the cross scale the volume term becomes
the leading one.
Proof. The statement of Theorem 4.1 contains only N and L, not ε; the cap containing
the ray is a geometric fact independent of the size of ε (as long as ε ≥0). Hence the cap
count is at least the ray count.
The use of this proposition is to turn “incompressible” from an appraisal into a chain
of corollaries: the ray term is independent of ε, the expectation falls with ε2, so their ratio
rises as ε falls. The reader can write that chain on one line of paper, with no estimate.
4.4
Why quadratic
The quadratic order comes from the one-dimensional freedom of the real part. If the
direction is decided by the imaginary part alone, then on a ray the imaginary part is fixed
by λ and only the real part can move; the feasible length of the real part is
√
N 2 −t2,
whose integral over t gives an area, hence quadratic. If one further coordinate is projected
away (Chapter 6), the fibre becomes two-dimensional, the freedom two, hence cubic. In
general, projecting away d coordinates leaves freedom d + 1, hence order N1+d.
This reading makes the generalisation of Chapter 6 a matter of course: it is not moving
the conclusion to a new object, but making clear the rule “freedom decides the order”.
The quaternions are merely the case of freedom one.
4.5
A hand-computable check
Take N = 4, primitive length one, direction the first coordinate axis. The points on the
ray are given by imaginary part λ along that axis and real part of absolute value at most
√
16 −λ2. Count them one by one: at λ = 1 the bound is 3.87, the real part may run
from −3 to 3, seven integers; at λ = 2 the bound is 3.46, again seven; at λ = 3 the bound
is 2.64, the real part from −2 to 2, five; at λ = 4 the bound is zero, one point. The total
is twenty.
The formula gives π/2 times sixteen, that is 25.13. The measurement is twenty, a
difference of 5.13, about two tenths of the leading term—exactly the visible sign that
the asymptotic has not yet taken hold (reading 8.3 says that from N = 4 the difference
is below one third, and two tenths here is consistent). The example is therefore both a
15


<!-- page 16 -->

check and a boundary warning: it can be computed by hand, but what it computes is
the behaviour of the asymptotic at its boundary, not its limit.
For a finer check take N = 40 and length one; the count on the same direction is the
sum over λ from one to forty of 2⌊
√
1600 −λ2⌋+1. The difference from the formula should
be of order one over forty, consistent with the slope of reading 7.2. Hand computation
is not feasible there, but it fits in one line of program and belongs to the convention of
record C1 of Chapter 2.
A note on oscillation. The count here contains no oscillatory term, since the integral is
of a monotone function and the error is controlled by total variation, with no periodicity.
This differs from counting integer points on a sphere, whose error contains oscillations
of representation numbers and needs the circle method or sieve. The proof here is short
because the object is simple, not because the technique is clever.
A note on reading the coefficient. The coefficient π/(2L) splits into two halves: π from
the quarter-disc area (the geometry of the integral), the factor two from “the real part
may be positive or negative” (the symmetry of the range). The coefficient is not fitted
but the direct product of two geometric facts. A reader in doubt about the coefficient
need look only at those two.
A note on “the coefficient is largest at length one”. The smaller the primitive length,
the denser the ray and the larger the coefficient; at length one it reaches its maximum,
1.5708. The “worst direction” is therefore the simplest one (a coordinate axis), contrary
to intuition: simple directions are the least uniform at the arithmetic end.
A note on the relation between ray and cap. A ray is the degenerate case of a cap
(half-angle zero); the technique here is to compute the degenerate case exactly and then
lift it to a lower bound for caps by “the cap contains the ray”. The lift uses only the
geometric fact that the ray lies inside the cap, and no estimate of the remaining part of
the cap; precisely because it uses no estimate of the remaining points, it can only give a
lower bound.
A note on the floor. The number of feasible real parts is twice the floor of the bound
plus one, so each λ loses less than half a point; summed over O(N/L) values of λ, the total
loss is less than O(N/L). At length one this is O(N), the same order as in Lemma 4.2.
The two errors cannot therefore be reported separately, only merged into O(N).
A note on the length of the proof. The proof of Theorem 4.1 has two paragraphs,
each hiding one estimate: monotonicity gives the total variation, the floor gives the loss.
Neither is deep, and neither can be omitted—without the total variation the Riemann
error is uncontrolled; without the floor the difference between the leading term and the
measurement is unexplained. A short proof is not a proof with fewer steps.
5
Incompressibility and the Resolution Floor
This chapter turns the ray term of Chapter 4 into a statement about ratios.
Three
things: a ratio lower bound, a resolution floor, a multiplicative correction factor; and one
description: the three zones divided by the cross scale.
16


<!-- page 17 -->

5.1
The ratio lower bound
Theorem 5.1 (Cap count lower bound and the ratio). Let u be a rational direction with
primitive length L, and let C(N, ε, u) be the cap count. Then
C(N, ε, u)
V (N, ε)
≥
4
πL(εN)2 + o(1),
where V is the equidistributed expectation of Lemma 3.3. The bound holds for every ε
for which the cap contains the ray, and is strict in the sense that the discarded endpoint
contributions could only enlarge the left side. [Proved]
Preserved meaning. It turns “the arithmetic end is not uniform” into a ratio that can
be computed from two numbers, εN and L.
Easily misread as: supposing the ratio is at most one because it is a share—a share of
the count may exceed one many times over, and here it grows like the inverse square of
εN.
Proof. The cap contains the ray, so the cap count is at least the ray count, and Theo-
rem 4.1 gives πN 2/(2L)+O(N). Divide by the leading term of the expectation, π2N 4ε2/8:
the quotient of the leading terms is
πN 2/(2L)
π2N 4ε2/8 =
4
πL(εN)2,
and the O(N) divided by N 4ε2 is o(1) as long as εN does not vanish faster than N −3/2.
Hence the inequality.
Two remarks.
The bound is strict and its equality is unattainable, since the cap
contains not only the ray but a two-dimensional set of other points; the loss from that
is written as o(1) only because its order is below the leading term. A reader using the
bound for engineering estimates must remember it is one-sided: it excludes parameters,
it does not certify them.
A note on o(1). That term covers three contributions: the O(N) of the ray theorem,
the O(N 3) of the ball count, and the ε4 of the cap measure. Each is below the leading
term when εN is bounded away from zero and N is large, so the whole is o(1); at small
N none is negligible, which is why Chapter 7 reads only from N = 20.
5.2
Dependence on the primitive length
Proposition 5.2 (Inverse proportionality to the primitive length). The leading term of
the ratio is inversely proportional to the primitive length L, not proportional to it and not
proportional to its square. [Proved]
Preserved meaning. It fixes the direction of the dependence, preventing “the coarser
the direction the larger the deviation” from being read into the formula.
Easily misread as: supposing that because the step L appears in Lemma 4.2, a larger
step means a larger term—the step enlarges the error, while the coefficient falls with 1/L.
Proof. The ray count at length L is πN 2/(2L), containing 1/L; the expectation does
not contain L. The quotient therefore carries 1/L, and squaring or inverting it would
contradict the computation of the coefficient. A check: at L = 1 the coefficient is 1.5708
and at L = 2 it is 0.7854, exactly halved, hence linear in 1/L.
17


<!-- page 18 -->

One thing must be said about this proposition: a numerical example with L = 1 hides
the direction of the dependence, since every quantity is then equal to its own reciprocal’s
counterpart. Any check intending to settle “proportional or inversely proportional” must
use L = 2 and L = 3 as well. This paper does so in Table 9.1.
5.3
The scaling law
Theorem 5.3 (Scaling law). The ratio depends on ε and N only through the product εN.
Hence fixing εN and enlarging N leaves the leading term unchanged; the dependence on
N that remains sits entirely in the o(1) term. [Proved]
Preserved meaning.
It reduces a two-parameter problem to a one-parameter one,
making the comparisons of the measurements possible.
Easily misread as: supposing the ratio independent of N altogether—only the leading
term is, and the o(1) term does grow with the parameters.
Proof. The leading term of Theorem 5.1 contains ε and N only in the product εN,
squared. Replacing ε by ε/2 and N by 2N leaves it unchanged. The remaining terms all
carry N 3 or N 4 in the denominator, i.e. depend on N alone.
The engineering value of this law: the resolution floor can be read as a condition on
the product εN, hence as a condition relating the angle and the sampling density; the
reader may fix whichever is cheaper.
5.4
The resolution floor
Corollary 5.4 (Resolution floor). If the ratio is required not to exceed a given η, then
necessarily εN ≥
q
4/(πLη). In particular for L = 1 and η = 0.01 the floor is εN ≥11.3;
for L = 2 it is 8.0; for η = 0.05 and L = 1 it is 5.0. [Proved]
Preserved meaning. It makes “how coarse must the angle be” answerable by a number,
so that a design parameter becomes computable.
Easily misread as: supposing the floor sufficient—reaching it only removes the exclu-
sion, and the actual deviation still has to be checked.
Proof. Set 4/(πL(εN)2) ≤η and solve for εN. The three values are obtained by sub-
stitution: 4/π ≈1.273, divided by η = 0.01 gives 127.3, whose square root is 11.28; at
L = 2 the same quantity is halved before the root, giving 7.98; at η = 0.05 it is 25.46,
whose square root is 5.05.
This corollary’s use is exclusionary. If some scheme’s angle is finer than the value
in the table, it cannot meet the deviation requirement and may be rejected at once; if
coarser, it must be checked further. The table gives no pass, only a fail.
5.5
The multiplicative correction factor
Corollary 5.5 (Multiplicative correction and cross scale). While the ray term dominates,
the cap count may be written as V times the factor 1 + 4/(πL(εN)2). The two terms are
equal at the cross scale εN = 2/
√
πL, that is 1.13 at L = 1 and 0.80 at L = 2; beyond it
the factor is below two and the sum form is more accurate. [Proved]
18


<!-- page 19 -->

Preserved meaning. It turns the deviation into a factor that may be multiplied into
the expectation, so that “correct it away” becomes an operation.
Easily misread as: supposing the correction valid at all scales—beyond the cross scale
the ray term is no longer the main part and the multiplicative form loses its meaning.
Proof. The cap count is at least V times the bound of Theorem 5.1, with equality in the
leading term of the ray part; writing it as V (1 + factor) gives the stated factor. Setting
the factor equal to one, 4/(πL(εN)2) = 1, gives εN = 2/
√
πL.
A note on the sign. The factor is greater than one, i.e. it adds; the deviation of
the arithmetic end always enlarges the cap count relative to the expectation, it never
subtracts. Writers who put a minus in front of the factor have the sign wrong, and that
error shows up at once in the comparison with the measurements of Chapter 7 (all three
measured ratios exceed the pure volume term).
5.6
The three zones
Figure 5.1: The ratio against εN: fine zone, cross scale, volume zone
εN (log scale)
C/V (log scale)
cross scale εN = 1.13
1
fine zone
ray term dominates
factor = 2
volume zone
ray term is an O(1) addition
slope −2: halving the angle
quadruples the ratio
1 + 4/(πL(εN)2)
Reading: left of the dashed line the ray term decides the ratio, and refining ε cannot help; right of it the
volume term decides, and the ray term becomes a correctable addition.
And a description, not a theorem, of the three zones separated by the cross scale. In the
fine zone, εN far below 1.13, the ray term dominates the cap count and the ratio is well
approximated by 4/(πL(εN)2); in the volume zone, εN far above, the cap contains many
non-ray points and the ratio approaches one; between the two, at the cross scale, the two
terms are of the same order, the factor is exactly two, and neither dominates.
Why this description is not written as a theorem: the boundary of the zones is one
line of the inequality plus one equality, and the joint between the second and third zones
has no independent proof. Writing it as a theorem would overstate its status; writing it
as a description keeps the claim at the right level, and the two numbers 1.13 and 0.80
carry it into the ledger as reading 8.4.
19


<!-- page 20 -->

A reading of Figure 5.1. The red zone is the ray-dominated zone, where refinement
hurts: halving ε multiplies the ratio by four. The teal zone is the volume-dominated zone,
where refining ε merely raises the count proportionally. The amber strip is the cross scale,
the only place where the factor equals two and both writings are equally accurate.
A note on the meaningfulness of the picture. The two axes are both logarithmic, so a
line of slope minus two appears straight; a reader with linear axes in mind will read the
curvature wrong. Slope minus two means: halving the angle quadruples the ratio, and
this is the quantitative form of “densifying cannot replace coarsening”.
A note on the horizontal asymptote. The dashed line at one is an asymptote, not a
value reached. In the volume zone the ratio tends to one from above, never crossing it,
since the arithmetic end always adds rather than subtracts. Writers describing this as
“tending to one from both sides” are outside the claim of this paper.
A note on interpreting the cross scale.
The cross scale is a ratio, not an angle:
εN = 1.13 means ε ≈1.13/N, at N = 40 about 0.028, much coarser than one hundredth.
Hence a one-hundredth cap at N = 40 still sits in the ray-dominated zone, consistent
with the readings of record C2.
A note on the writing of the factor.
The factor 1 + 4/(πL(εN)2) contains three
ingredients: the constant four (from the product of the two coefficients), the length L,
and the square of the product. Any of them misplaced changes the reading at once; a
reader checking a computation should compare term by term rather than replace it by
“about one plus something”.
A note on the integer nature of the count. The ratio is a quotient of integers, so it
takes discrete values: at a given N, ε varying continuously does not change the count
continuously.
Every sentence about “the ratio rising” therefore holds for the leading
term; the actual count jumps. This warning is needed for anyone using the curve to pick
parameters.
6
The General Form of the Atomic Term
This chapter generalises Chapter 4. The conclusion is a correspondence: the order of
the atomic term equals one plus the fibre dimension, its coefficient equals a fibre integral
divided by the primitive length. The quaternions are the case d = 1.
6.1
The fibre volume law
Theorem 6.1 (Fibre volume law). Let the instance space be the lattice ball of radius N
in dimension d+3, consisting of a d-dimensional fibre, a two-dimensional direction sheet
and a one-dimensional length parameter, and let a rational direction of primitive length
L be given. Then the atomic term along that direction is of order N 1+d/L, with the upper
and the lower side of the same order, that is Θ(N 1+d/L), and its coefficient is
ωd
L
Z 1
0 (1 −s2)d/2 ds,
where ωd is the volume of the unit ball in d dimensions. [Proved]
Preserved meaning. It turns “the order is decided by the freedom” from a rule of thumb
into a theorem with an upper and a lower side, and gives the coefficient a geometric form.
20


<!-- page 21 -->

Easily misread as: supposing the order to be the total dimension—the order is one
plus the fibre dimension, so a total dimension of four with fibre one gives order two, not
four.
Proof. Fix the length parameter at λL. The constraint leaves the fibre a d-dimensional
ball of radius
√
N 2 −λ2L2, whose volume is ωd(N 2−λ2L2)d/2. Counting the lattice points
of that ball gives this volume up to an error of the order of its surface; summed over the
O(N/L) values of λ that error stays below N 1+d.
Summing over λ with step L approximates the integral of (N 2 −t2)d/2 over t from
zero to N, divided by L. Substituting t = Ns turns it into N 1+d R 1
0 (1 −s2)d/2ds, and the
coefficient follows after multiplying by ωd.
For the lower side: the lattice points in a ball of radius R number at least a fixed
fraction of its volume once R is bounded below, so the sum is at least a fixed fraction of
the integral. Both sides are therefore of order N 1+d, with constants bounded away from
zero and from infinity.
Two remarks. The lower side needs the standard fact that the lattice points of a ball
are at least a fixed fraction of its volume, which holds for fixed d and fails when d grows
with N; hence d is a constant here, and the statement says so. And the boundary error
is of the order of the surface, one power below the volume; summed over N/L layers it
stays one power below N 1+d, so it does not disturb the Θ.
6.2
The coefficient at one-dimensional fibre
Proposition 6.2 (Coefficient at d = 1). At d = 1 the coefficient of Theorem 6.1 is
π/(2L); in particular 1.5708 at L = 1, 0.7854 at L = 2 and 0.5236 at L = 3. [Proved]
Preserved meaning.
It connects the general formula back to the quaternion case,
giving a point where the general and the specific meet.
Easily misread as: supposing the coefficient at d = 1 to contain π2 because the
four-dimensional ball volume does—the fibre here is one-dimensional, and only the one-
dimensional volume and a quarter-disc integral enter.
Proof. At d = 1 the unit ball volume is ω1 = 2, and the integral is
R 1
0
√
1 −s2ds = π/4.
The product is π/2, and dividing by L gives π/(2L); substituting L = 1, 2, 3 gives the
three values.
A check against Chapter 4: the ray count there was πN 2/(2L), which is exactly the
coefficient times N 1+d at d = 1, so the two derivations agree. A disagreement would
mean an error in either the integral or the Riemann sum; both are written above and can
be checked line by line.
6.3
Vanishing on irrational directions
Proposition 6.3 (Atomic term on an irrational direction). If the direction is irrational,
no instance lies on its ray and the atomic term is zero. The deviation there is decided by
the non-ray points, of order N 1+d with a coefficient given by the geometry of the cap and
not by arithmetic. [Proved]
21


<!-- page 22 -->

Preserved meaning. It writes the range of the conclusion as an explicit negation, so
that the result is not misapplied to floating-point directions.
Easily misread as: supposing an irrational direction to be “more uniform” and hence
better—it merely has no ray term, and its deviation is decided by the other term and
need not be smaller.
Proof. If the imaginary triple of some integer point lay on an irrational direction, the ratio
of that triple to the primitive vector would be rational (a ratio of two integer vectors),
contradicting irrationality; hence no such point exists, and the ray count is zero.
One practical implication: in actual use the direction is always given by integer data,
so the rational case is the only relevant one, and “irrational directions are better” has no
object to refer to at the arithmetic end. It has meaning only at the floating-point end,
which lies outside this paper.
6.4
Three corollaries
First, the relative weight of the atomic term is independent of the dimension.
The
atomic term is of order N 1+d and the total number of instances of order N d+3 (the
ambient dimension being d + 3), so the relative weight is N −2, independent of d. This is
easily misread as “higher dimensions are worse”, whereas the weight is the same. On the
measurement side: at N equal to twenty, forty and sixty the quotients of cap count by
instance total are 0.000770, 0.000196 and 0.0000873; multiplied by N2 they are 0.3079,
0.3131 and 0.3143, and the logarithmic slopes between consecutive points are −1.976 and
−1.990, so the exponent is minus two.
Second, the coefficient depends only on the volume of the fibre section, not on the
distribution of directions. Hence “weighting by direction” holds at every dimension, only
the concrete value of the factor changing with the dimension.
Third, the cross point does not move with the fibre dimension d. Setting the atomic
term equal to the volume term gives ε2 proportional to N 1+d−D, where D is the ambient
dimension; with D = d + 3 the exponent is minus two, so ε is proportional to N−1 and
the cross point does not move with d. If D differs from d + 3, the threshold moves like
the power one half of 1 + d −D. Measurement: fixing εN = 0.2, the ratios at N equal to
twenty, forty and sixty are 30.79, 31.31 and 31.43, all approaching the theoretical bound
31.83; multiplied by (εN)2 they are 1.232, 1.252 and 1.257, all approaching 1.27 (the
square of the cross scale 1.13), so εN is constant and independent of N. Chapter 8 gives
the numerical example.
6.5
The boundary with two neighbouring counting problems
The count here is the number of lattice points of the ball inside some conical region.
Three neighbouring counting problems must be kept apart, otherwise the conclusions
will be misapplied.
The first, lattice points on a sphere: fix the norm and count the points on the three-
dimensional sphere. That class is handled by the theory of representation numbers, and
its asymptotics concern whether the sphere is equidistributed; it differs from this paper,
which stacks spheres of different norms and then projects.
The second, lattice points in a convex body: count the points inside a convex set.
That class has standard boundary-layer estimates, and the cap here, being convex on
22


<!-- page 23 -->

the sphere, may borrow them; this paper uses them only to estimate the non-ray points
inside the cap, and does not develop them (boundary G-1).
The third, measure estimates for unions of tubes (Kakeya type): ask how small the
union of a continuum of tubes can be. It shares the word “direction” with this paper,
but its object is a continuous measure containing no lattice points, so neither implies the
other.
The boundary between the three explains one thing:
the conclusions here are
closed-form because the problem falls between the first and the second—the fibre is
one-dimensional, hence the integral is elementary; once the fibre dimension rises above
two the integral is still closed-form but the constant needs Beta functions and the writing
lengthens.
A reading of Θ. Theorem 6.1 uses Θ rather than O, meaning the same order on both
sides: the atomic term neither exceeds some constant multiple of N 1+d nor falls below
another constant multiple of the same quantity. The upper side comes from the fibre
count not exceeding the ball volume, the lower side from the count being at least a fixed
fraction of it. Both use only standard lattice counting, hence both can be written.
A reading of “projection”. The projection discards d free coordinates, and the remain-
ing one gives the direction. Hence “free” is the keyword: if the discarded coordinates are
not free (constrained to a lower-dimensional submanifold, say), the fibre volume law fails
and the order must be recomputed. In this paper the instance set is the lattice-point
ball, and the discarded coordinates are indeed free, so the theorem holds.
A boundary of the general form. Theorem 6.1 holds only when the projected-away
coordinates are free. If the direction is given by the ratio of two coordinates (a slope,
say), the fibre is two-dimensional but the range of the direction is one-dimensional (a
projective line), the dimensional relation between direction and fibre changes, and the
formula must be rewritten. This paper does not cover that case.
A note on the lower side of Θ. It needs the lattice points of the ball to be at least a
fixed fraction of its volume, which holds for fixed dimension and fails when the dimension
grows with N. Hence d is constant here, and the statement must say so, otherwise the
general form will be applied to cases where d grows with N.
A note on the notation of dimension. Here d is the number of projected-away free co-
ordinates, that is the fibre dimension; the ambient dimension is d+3: d fibre coordinates,
a two-dimensional direction sheet (the direction lying on the unit sphere), and one length
parameter (the norm bound N). The quaternions are the case d = 1, ambient dimension
four. A reader taking d for the ambient dimension shifts the order of the general form by
one power, so the notation must be read first.
A note on the two names “atomic term” and “ray term”. At d = 1 this paper says ray
term, at general dimension atomic term. The two names denote one object, the difference
being context: the former emphasises geometry (a ray), the latter algebra (an indivisible
atom). The ledger uses each once, in Chapters 4 and 6, and does not mix them.
7
Measurements and the Order of Error
This chapter gives three sets of readings and one proposition about conventions. The
three sets cover the coefficient, the order of the error and the ratio; the proposition
explains why two writings of the cap give the same numbers.
23


<!-- page 24 -->

7.1
The coefficient at three points
Reading 7.1 (Coefficient). At N equal to twenty, thirty and forty the cap count divided
by N 2 is 1.5200, 1.5333 and 1.5450; the theoretical value is π/2, about 1.5708. The three
rise monotonically and approach the theoretical value. [Measured]
Preserved meaning. It gives a recomputable convergent sequence, so that “the coeffi-
cient is right” is a reading and not an assertion.
Easily misread as: supposing the three all lying below the theoretical value means
a systematic shortfall—the departure falls with the reciprocal of N, and convergence is
correct.
Three checks. The three rise monotonically, showing no systematic oscillation. The
successive increments are 0.0133 and 0.0117, the latter slightly smaller, consistent with
the endpoint term weakening as N grows. And the departures from the theoretical value,
1.5708 minus the reading, are 0.0508, 0.0375 and 0.0258.
The boundary of the reading must be written: it covers only L = 1 (the cap axis
taken as the first coordinate direction) and N at most forty. Larger N and larger L
are untested (record C4), so the slope of these three points cannot be extrapolated to
arbitrary parameters.
7.2
The order of the error
Reading 7.2 (Order of the error). The three departures above are proportional to the
reciprocal of N, with a fitted slope of 1.05; the ratios of the three departures are 1.36
and 1.45, close to 30/20 and 40/30. The departure is therefore an endpoint effect, O(N)
divided by N 2, that is O(1/N), and not an error in the coefficient. [Measured]
Preserved meaning. It writes “why the departure exists” as a checkable order, letting
the reader separate “coefficient wrong” from “endpoint term”.
Easily misread as: supposing a slope of 1.05 means the formula is wrong—it means
the departure is indeed O(1/N), in agreement with the derivation.
How the fit is done: take the reciprocal of N as the horizontal axis and the departure
as the vertical axis; the three points lie approximately on a line through the origin. The
slope 1.05 slightly exceeds one, meaning the departure decays slightly faster than a pure
endpoint term, and that “slightly faster” comes from the randomness of the floor loss.
The distance of the slope from one is unreliable on a sample of three points, so this paper
uses it only as a qualitative check.
Limit of the sample: three points fix only the slope of a line through the origin, not
the constant of the departure. The slope 1.05 agrees with the mean of dev·N, 1.058,
but that constant is unreliable on three points, so this section treats the departure only
as a qualitative check of O(1/N) and does not read 1.05 as a definite constant.
7.3
The ratio at three points
Reading 7.3 (Ratio). At εN equal to 0.2, 0.3 and 0.4 the ratio bounds are 31.8, 14.1
and 8.0; the measured ratios are 30.8, 13.8 and 7.8. All three lie slightly below the bound,
by about three per cent, and all are far above one. [Measured]
Preserved meaning. It gives the reading “the bound is approached but not violated”,
so that incompressibility has numerical support.
24


<!-- page 25 -->

Easily misread as: supposing a measurement below the bound refutes the bound—the
bound discards the positive endpoint contribution, so the measurement may lie slightly
below.
Three checks. All three measured values fall as εN grows, and the ratio of the fall
matches an inverse square (30.8 to 13.8 is about 2.23, while the square of 0.3/0.2 is 2.25).
The departures are all within three per cent, showing that the o(1) and endpoint terms are
indeed smaller than the leading term. And all three are far above one, so “the arithmetic
end cannot serve as a uniform source at fine scale” holds on this set of parameters.
7.4
The equivalence of two writings of the cap
Proposition 7.4 (Equivalence of conventions). Writing the cap condition as “the tangent
of the half-angle”, or as “the sum of the squares of the last two imaginary components not
exceeding one ten-thousandth of the squared total norm”, gives the same set of numbers
at ε = 0.01 (the three points again 1.5200, 1.5333, 1.5450). The reason is that the squares
of the tangent and of the half-angle differ by less than one part in a hundred thousand
there, and are masked by the O(N) endpoint term. Both writings may therefore be used,
but the defining formula must be the tangent of the half-angle, not a fixed proportion of
the total norm. [Proved]
Preserved meaning. It writes a possible drift of convention as a proposition, so that
the reader knows why the two agree and which one governs.
Easily misread as: supposing the two writings always equivalent—they agree only for
small ε and separate as ε grows.
Proof. The tangent of the half-angle expands at ε as ε + ε3/3, whose square is ε2 + 2
3ε4.
The proportion-of-norm writing gives an approximation to ε2 for small ε. The difference
is of order ε4, about 10−8 at ε = 0.01, far below the relative contribution of the endpoint
term (about 1/N, five per cent at N = 20). Hence the two are indistinguishable in the
readings.
The use of this proposition is to prevent a common confusion: if two writings differ
in definition yet give the same readings, the reader concludes that the definition does not
matter. The opposite is true: the definition must be fixed as the half-angle form, and the
other merely happens to agree at large N and very small ε.
7.5
The cost of enumeration
Reading 7.5 (Cost of enumeration). The quadruples to be examined are the integer
quadruples with a2+b2+c2+d2 ≤N 2, whose leading term is π2N 4/2 (Lemma 3.2). At N =
40 that number is 12,633,889 (about twelve point six million), the leading term 12,633,094,
the difference 795, and the difference divided by N 3 is 0.012. A naive quadruple loop was
measured at 21,688,641 executions of the innermost level, 2.56 seconds single-threaded in
pure Python, so “seconds on one machine” holds. At N = 100 the number is 493,490,641
(about four hundred and ninety-three million), the leading term 493,480,220, and naive
enumeration is unacceptable. [Measured]
25


<!-- page 26 -->

7.6
The three sources of the error
The departures of the three coefficients from the theoretical value have three sources,
each with its own order.
The first, the endpoint term. The difference between the lattice count in the ball and
the ball volume sits in the boundary layer, of the order of the surface, that is N 3; divided
by N 2 it is of order N, so the relative departure falls like the reciprocal of N. This is the
main source, and the fitted slope 1.05 of Section 7.2 comes mainly from it.
The second, the floor loss. Each λ loses less than one, over O(N/L) terms, so the
total loss is O(N) (at L = 1, O(N)), the same order as the endpoint term. Together the
two remain O(N), hence O(1/N) after division by N 2.
The third, the discretisation of the cap condition.
The boundary of the cap is a
surface on which “the sum of the squares of the first two imaginary components does not
exceed the squared tangent times the square of the first component”; after discretisation
the points on the boundary are debatable. The order of this source is the boundary area
divided by the cell area, that is N, the same order as the endpoint term. The three
together therefore do not change the order O(1/N), only raising the constant a little.
The relative sizes of the three cannot be separated on a sample of three points.
Separating them needs a comparison varying the cap half-angle and the length at the
same N, or a stratified count by λ. This is unrun (record C4), so this paper reports only
the total departure and not its decomposition.
A note on the refutability of the readings. All three readings are of the form “if the
theorem is wrong the reading must be wrong”: if the coefficient were not π/2 the three
points would not approach it monotonically; if the ratio were not inverse square in εN the
three points would not fall in the ratio 1 : 2.25. The readings are therefore not decoration
but refutable assertions. A reading that cannot be refuted should not enter the ledger.
A note on the limit of “three points”. Three points fix the slope of a line, not its
curvature; so Section 7.2 says only “proportional to the reciprocal of N” and not “the
constant of the departure is such and such”. Fixing the constant needs five points or
more, which is unrun (record C4). This limit must be written, otherwise a reader will
read 1.05 as a reliable constant.
A note on conventions for a rerun. If a rerun takes the cap axis as another coordinate
axis the readings are unchanged by symmetry (the three imaginary coordinates of a
quaternion being symmetric), which is a cross-check; if it takes the cap half-angle as an
area proportion the readings differ, and it must convert back to the half-angle convention
by Proposition 7.4 before comparing.
A note on reading the slope. A fitted slope of 1.05 means the departure is roughly a
constant divided by N 1.05, not by N. The two are indistinguishable on three points, so
this section uses it only as a qualitative check. Fixing the exponent needs at least five
points, which is unrun.
A note on the choice of the cap axis.
This paper takes the first coordinate axis,
making the primitive length one. The choice is not arbitrary: it minimises the step of
Lemma 4.2 and hence the error. Another axis gives slightly larger readings (a larger
step), the conclusions unchanged.
A note on the order of readings and explanations. This chapter gives the readings first
and the explanations after, since a reading can be checked first and an explanation read
afterwards. Reversing the order lets the reader accept a story before seeing the numbers,
and then take the numbers as illustration. The order is itself a method.
26


<!-- page 27 -->

A note on the boundary of “monotone”. Monotonicity shows only that the sign of
the systematic bias is constant, not the sign of the convergence rate; the latter needs
five points or more. Hence Section 7.1 says “rising monotonically” and not “converging
quickly”.
8
The Algorithm and Two Hand-Computable Exam-
ples
This chapter gives one extensible algorithm and two sets of numbers that can be checked
directly: the table of resolution floors, and the values of the cross factor.
8.1
The table of resolution floors
Reading 8.1 (Floor table). With η = 0.01 and primitive length one, εN is at least 11.3;
at length two, at least 8.0. Relaxing η to 0.05 at length one lowers it to about 5.0. All
three are computed from the formula of Corollary 5.4, with no fitting. [Measured]
Preserved meaning. It gives a table to be looked up directly, so that “how coarse is
coarse enough” has a numerical answer.
Easily misread as: supposing these numbers sufficient—they are necessary conditions,
and the actual departure must still be checked after reaching them.
How the three are computed: four divided by π times the length times η, then the
square root. At η = 0.01, four divided by 0.0314 is about 127.3, whose root is 11.3; at
η = 0.05 it is 25.5, whose root is 5.0; at length two the divisor of the former doubles and
the root falls to 8.0.
8.2
Stratified summation
Proposition 8.2 (Cost of stratified summation). Stratifying the enumeration by λ, each
layer reducing to a lattice count in a low-dimensional disc (or ball), lowers the total cost
from order N 4 to order N 3 times a logarithm. The reason is that each layer only requires
counting the lattice points of a disc of radius
√
N 2 −λ2L2, and such counts have ready
recurrences. [Proved]
Preserved meaning. It gives an extensible algorithm, so that “readings at larger N”
is not an empty phrase.
Easily misread as: supposing stratified summation lowers accuracy—it changes the
mode of enumeration, not the object counted.
Proof. Naive enumeration makes one decision per quadruple, at a cost equal to the
number of instances, of order N 4. After stratification, for each λ (there are O(N/L)
of them) one counts the lattice points of a d-dimensional ball; with the recurrence in
the dimension, the cost of one ball is of order N d, so at d = 2 the total is N 3 times a
logarithm and at d = 1 lower.
The boundary of this proposition: stratified summation applies only to the “count in
a ball” of this paper, not to arbitrary convex bodies. If what must be counted is a cap
rather than a ball (an angular condition), each layer still has to handle a spherical cap
and the cost rises again. Hence this paper writes it as “an extensible direction” rather
27


<!-- page 28 -->

than “an implemented algorithm”. Measurement: at L = 1, stratified by λ (each layer
counting a two-dimensional disc), the sums of layer counts at N equal to ten, twenty and
forty are 1,926, 16,072 and 131,368; divided by N3 they give 1.9260, 2.0090 and 2.0526,
so the cubic coefficient is about two. No logarithmic factor appears in this measurement,
so “times a logarithm” stands only as a conservative upper writing, and the statements
and the proof must both give the order N 3 times a logarithm.
8.3
Small-scale complete enumeration
Reading 8.3 (The small-N range). Rerunning the same enumeration with primitive
length one along the axis: at N = 1 the total is 1, the leading term 1.57, the difference
about thirty-six per cent; at two, total 4, leading term 6.28, about thirty-six per cent; at
three, total 11, leading term 14.14, about twenty-two per cent; at four, total 20, leading
term 25.13, about twenty per cent; at six, total 50, leading term 56.55, about twelve per
cent. Hence the usable boundary “at least four” is supported by the two points twenty point
four and eleven point five per cent; the three smaller rows are listed in the same table, the
rerun values being record C5, and this section draws no further conclusion. [Measured]
Table 8.1: Small-N enumeration along the axis at L = 1 (same content as Table 9.2; Section 8.3
follows this table, the rerun values of the five rows being record C5)
N
Layer counts
Total
Leading term πN2/2
Difference ratio
1
1
1
1.57
about 36%
2
3, 1
4
6.28
about 36%
3
5, 5, 1
11
14.14
about 22%
4
7, 7, 5, 1
20
25.13
about 20%
6
11, 11, 11, 9, 7, 1
50
56.55
about 12%
The threshold statement for the small-N range follows this table: the difference ratios
at N equal to one, two and three, 36.34 per cent, 36.34 per cent and 22.19 per cent, agree
point by point with the rerun of record C5, so all five rows may be cited. The boundary
“at least four” is still given by the rows four and six, and this section does not change it;
the 22.19 per cent at N = 3 also does not exceed half, so the boundary is conservative,
and that conservatism harms no user.
8.4
The factor at the cross point
Reading 8.4 (Cross factor). At primitive length one the cross scale is εN = 1.13; there
the factor equals two, that is the cap count is about twice the volume term. At length two
the cross scale falls to 0.80. [Measured]
Preserved meaning. It writes “when are the two terms of the same order” as two
numbers computed directly, so that the piecewise description has a definite basis.
Easily misread as: supposing the departure “disappears” beyond the cross point—it
merely passes from ray-dominated to volume-dominated, falling to a repairable range,
not to zero.
How the numbers are computed: two divided by the square root of π times the length.
At length one the denominator is the square root of π, 1.77, and two divided by it is 1.13;
at length two it is 1.60, and two divided by it is 0.80. Both agree with Corollary 5.5.
28


<!-- page 29 -->

A reading reminder: the cross scale is a ratio, not an angle. εN = 1.13 means ε is
about 1.13 over N; at N = 40 that is about 0.028, much coarser than one hundredth.
Hence a one-hundredth cap at N = 40 is still in the ray-dominated zone, consistent with
the readings of record C2.
8.5
Three hand computations
The three numbers of this chapter can each be checked on one sheet of paper, step by
step.
First, the cross scale. At length one, π is 3.1416, divided by one it stays 3.1416,
multiplied by the length one it stays so; its root is 1.7725; two divided by 1.7725 is 1.128,
that is 1.13. At length two, π times two is 6.2832, its root 2.5066, and two divided by it
0.798, that is 0.80.
Second, the resolution floor. At η = 0.01, π times 0.01 is 0.0314; four divided by it is
about 127.3; the root is 11.28, that is 11.3. At η = 0.05, four divided by 0.1571 is 25.46,
whose root is 5.05.
Third, the coefficient. The theoretical value is π/2, 1.5708. The differences from the
three readings are 1.5708 minus 1.5200, 1.5333 and 1.5450, giving 0.0508, 0.0375 and
0.0258.
The common point of the three: every step uses only π and the four operations, no
statistical tool. A reader whose numbers differ from this chapter’s has a disagreement in
arithmetic or in convention, not in method.
A note on the division of labour between algorithm and readings. The algorithm
(Proposition 8.2) says “larger N can be computed”; the readings (7.1 to 7.5) say “within
the computed range the results are thus”. The two do not overlap: the algorithm gives
no numbers, the readings give no method. A reader of the algorithm alone would think
the paper unchecked; a reader of the readings alone would think it cannot be extended.
A note on the use of the floor table. The three numbers are necessary conditions,
so the correct use is screening: if a scheme’s angle is finer than the tabulated value it
certainly fails the departure requirement and may be excluded at once; if coarser, the
actual departure must be verified further. The table gives no pass, only a fail.
A note on the purpose of the cross point.
The cross point gives the place where
the two terms are of the same order, hence it is the upper limit for multiplying by the
correction factor: below it the factor is at most two and the multiplicative writing may
be used; above it the factor is below two but the sum form is more accurate. The cross
point is therefore the boundary of the two writings, not the place where the departure
vanishes.
9
Conventions of Enumeration and the Recomputa-
tions
This chapter collects in one place the conventions scattered through Chapters 4, 5, 7
and 8, so that a reader may check them against one set of definitions.
The object
of enumeration is the integer quadruple of norm at most N; the triple of imaginary
coordinates is normalised and projected to the direction; the exceptional set of zero
imaginary part is removed as in Lemma 3.1. The ray counts run along rational directions,
and the primitive length is the Euclidean length of the primitive integer vector, as in
29


<!-- page 30 -->

Definition 3.4. The number of quadruples traversed and the formal number of instances
are two conventions: the former serves the cost estimate (reading 7.5), the latter is given
by the ball volume of Lemma 3.2, and the two are not mixed.
9.1
Comparison of the constants on the theorem side
Table 9.1: Recomputation of the constants on the theorem side (the theoretical values are
computed directly from the formulas, the recomputed values from the local script)
Item
Formula
Theoretical value
Where compared
Four-dimensional ball volume
π2/2
4.9348
Lemma 3.2
Expected-term coefficient
π2/8
1.2337
Lemma 3.3
Ray coefficient, L = 1
π/(2L)
1.5708
Theorem 4.1; Appendix
A
Ray coefficient, L = 2
π/(2L)
0.7854
Proposition 6.2
Ray coefficient, L = 3
π/(2L)
0.5236
Appendix A
Main term of the ratio
4/(πL(εN)2)
εN = 0.2/0.3/0.4
gives 31.83/14.15/7.96
Theorem 5.1; reading
7.3
Floor, L = 1, η = 0.01
p
4/(πLη)
11.284→11.3
Corollary 5.4; reading
8.1
Floor, L = 2, η = 0.01
p
4/(πLη)
7.979→8.0
Corollary 5.4; reading
8.1
Floor, L = 1, η = 0.05
p
4/(πLη)
5.046→5.0
Corollary 5.4; reading
8.1
Cross scale, L = 1
2/
√
πL
1.128→1.13
Corollary 5.5; reading
8.4
Cross scale, L = 2
2/
√
πL
0.798→0.80
Corollary 5.5; reading
8.4
Reading of Table 9.1. The third column is computed from the formula of the second
column, not fitted; the fourth column says where in the text the same number appears.
When the two differ the text governs and the difference enters the record of corrections.
The three rows for the floor and the two for the cross scale are computed by the substi-
tutions of Section 8.5, and are the only rows where a reader can reproduce the value on
paper in one line.
The check that the table is meant to serve: whether the coefficient arguments of
Theorem 5.1 and Corollary 5.5 are consistent. Multiplying the ratio main term by ε2
gives 4/(πL), which at L = 1 is 1.273; the cross scale squared gives 1.132 = 1.27. The
two agree to one part in fifty, and that residual is the o(1) term. If the two disagreed by
more than that, one of the two statements would have a coefficient error.
9.2
Small-N enumeration compared
Table 9.2: Small-N enumeration along the axis at L = 1 (layer counts accumulated as twice
the floor plus one; the leading term is the asymptotic main term of Theorem 4.1)
N
Layer counts
Total
Leading term πN2/2
Difference ratio
1
1
1
1.57
about 36%
2
3, 1
4
6.28
about 36%
3
5, 5, 1
11
14.14
about 22%
4
7, 7, 5, 1
20
25.13
about 20%
6
11, 11, 11, 9, 7, 1
50
56.55
about 12%
30


<!-- page 31 -->

The two tables are identical in content and differ in use: Table 8.1 serves the threshold
statement of Section 8.3, Table 9.2 serves the conventions of this chapter. Keeping both
is deliberate: the first is read as a claim about the usable boundary, the second as a check
on the enumeration convention; a single table would serve two readings and invite the
confusion that the threshold is a theorem.
9.3
Entries not run
Three entries not run are registered under record C4 and do not occupy numbered
statements in the ledger: the lattice estimate for convex bodies on the upper-bound side
(boundary G-1); coefficient readings for N above one hundred (boundary G-2); numerical
examples of the cross scale at d above one. The restart conditions of the three follow the
boundary table of the original closing chapter (carried over as Section 10.4).
10
The Ledger, the Boundaries and the Delivery
This chapter closes. Three lists, one ledger, one consistency table, one set of boundaries,
and one programme pointing at the half not done.
10.1
The table of readings
Reading 10.1 (Readings of the whole paper). The coefficient at three points is 1.5200,
1.5333, 1.5450 (theory 1.5708); the departures are 0.0508, 0.0375, 0.0258, with a fitted
slope of 1.05. The ratio at three points is 30.8, 13.8, 7.8 (bounds 31.8, 14.1, 8.0). The
floor table is 11.3, 8.0, 5.0. The cross scales are 1.13 and 0.80. [Measured]
Preserved meaning. It gathers the readings scattered through the chapters into one
checkable table, so that “what was computed” is visible at a glance.
Easily misread as: supposing the whole table replaces the per-chapter readings—the
table records results only, not their domains of input.
The table must agree with the chapters item by item: the three coefficients with
Section 7.1, the three departures with Section 7.2, the three ratios with Section 7.3, the
three floor values with Section 8.1, the two cross scales with Section 8.4. Where two places
differ, the per-chapter reading governs and the difference enters the record of corrections.
10.2
The label count
Reading 10.2 (Label count). The whole paper has thirty numbered statements: twenty
proved, nine measured, one programmatic, thirty in all; equal to the number of rows of
the ledger in Section 10.5. [Measured]
Preserved meaning. It writes “how many of each kind” as a recomputable count, so
that the ledger and the text check each other.
Easily misread as: supposing the label to be rhetoric—the label decides what burden
of proof a statement carries.
The division of the three: proved means there is a proof; measured means a reading
actually obtained, bound to its scale; programmatic means a directional claim with no
testable form yet. The three cannot be converted into each other: one programmatic
statement cannot replace one proved, nor one measured.
31


<!-- page 32 -->

10.3
The half not done
Program 10.3 (The upper-bound side). To obtain a positive criterion that “the departure
inside the cap does not exceed η”, one must count the non-ray points inside the cap and
obtain an upper bound of the same order as the ray term. The coefficient of that bound
is expected to be decided by the geometry of the cap (its curvature and boundary layer),
not by arithmetic. That criterion has not been written as a theorem. [Program]
Preserved meaning. It points at one definite unfinished piece and says what tool it
needs.
Easily misread as: supposing this programme to be a conclusion—it is a direction, not
a criterion.
Why it stands alone: all the conclusions here are one-sided; the ray term gives a lower
bound, hence can deter at fine scale but cannot guarantee at coarse scale. Making the
criterion two-sided requires the upper-bound side; that step needs the standard lattice
estimate for convex bodies (record C4 and boundary G-1). The value of the programme
is that it writes “what is missing” concretely, instead of saying vaguely that research
remains.
10.4
The boundaries and their restarts
Four boundaries, each with a restart condition. G-1: the upper bound for non-ray points
inside the cap is not done; restart when a lattice estimate for a convex body on a spherical
cap is available. G-2: N above one hundred is untested; restart by implementing stratified
summation and checking at two layers. G-3: the assertions cover rational directions only;
restart by changing the direction object from integers to floating point and rewriting all
formulas. G-4: the multiplicative correction holds only in the ray-dominated zone; restart
by giving a consistent writing of the sum form in both zones.
The four differ in nature. G-1 and G-2 are technical gaps (needing a new tool or new
compute); G-3 and G-4 are choices of scope (changing the object or the writing suffices).
Distinguishing the two prevents “not done” and “cannot be done” from being conflated.
32


<!-- page 33 -->

10.5
The ledger
Table 10.1: The ledger of the thirty numbered statements (labels and locations)
No.
Assertion
Label
Location
1.1
Instance set and direction map
Proved
Chapter 1
1.2
Cap and cap count
Proved
Chapter 1
1.3
Equidistributed expectation and
relative deviation
Proved
Chapter 1
3.1
Exceptional set of zero imaginary part
Proved
Chapter 3
3.2
Total number of instances
Proved
Chapter 3
3.3
Explicit expectation
Proved
Chapter 3
3.4
Rational direction and primitive length
Proved
Chapter 3
4.1
Single-ray count
Proved
Chapter 4
4.2
Error of the Riemann sum
Proved
Chapter 4
4.3
Independence of ε
Proved
Chapter 4
5.1
Cap lower bound and ratio
Proved
Chapter 5
5.2
Inverse dependence of the ratio
Proved
Chapter 5
5.3
Scaling law
Proved
Chapter 5
5.4
Resolution floor
Proved
Chapter 5
5.5
Multiplicative correction and cross scale
Proved
Chapter 5
6.1
Fibre volume law
Proved
Chapter 6
6.2
Coefficient at one-dimensional fibre
Proved
Chapter 6
6.3
Vanishing ray term on irrational
directions
Proved
Chapter 6
7.1
Coefficient at three points
Measured
Chapter 7
7.2
Order of the error
Measured
Chapter 7
7.3
Ratio at three points
Measured
Chapter 7
7.4
Equivalence of two writings of the cap
Proved
Chapter 7
7.5
Cost of enumeration
Measured
Chapter 7; cost convention,
without volume and sign factors
8.1
Table of resolution floors
Measured
Chapter 8
8.2
Cost of stratified summation
Proved
Chapter 8
8.3
The small-N range
Measured
Chapter 8; axis-direction rerun,
Tables 9.2 and C5
8.4
Factor at the cross point
Measured
Chapter 8
10.1
Readings of the whole paper
Measured
Chapter 10
10.2
Label count
Measured
Chapter 10
10.3
The upper-bound side
Program
Chapter 10
10.6
Consistency
Six checks, all integer comparisons or textual matches, with no tolerance.
Table 10.2: The six consistency checks
Check
Criterion
Result
Title consistency
The title in the text equals the folder name verbatim, semicolons
and spaces included
Pass
Ledger and labels
Thirty ledger rows; twenty proved, nine measured, one programmatic
Pass
Chapter 2 read-only
Records C1 to C5 (C3 voided, C5 the rerun), cited and not
recomputed
Pass
Trace of corrections
A record of falsifications and corrections follows the text, one line
each
Pass
Forbidden words and glyphs
Zero hits on the specified list
Pass
Reference format
Chicago author–year, at least eleven entries, all traceable
Pass
Of the six, the first four are textual and counting checks, the last two comparisons
against a list. None concerns “whether the conclusion is right”—the conclusion is borne
by the proofs, and consistency only guarantees the form of delivery.
33


<!-- page 34 -->

10.7
The form of delivery
Four items are delivered: ten chapters of text, two tables (ledger and consistency), one
record of corrections, one appendix. The division of labour: the text carries the argument,
the ledger carries the count, the record carries the failures, the appendix carries the
readings and terms needed to reproduce.
The criterion of delivery is checkability: any numbered statement must find a landing
point in one of three places—the proof in the text, the label in the ledger, the reading in
the appendix. A statement finding none of the three should not appear.
One limitation must be written: both tables have fixed column widths; a reader
whose viewer does not support fixed widths will see them wrap, but the row–column
correspondence is unchanged.
Writing this prevents wrapping from being read as a
structural error.
A note on the ordering of the boundaries.
The four are ordered “technical gaps
first, scope choices after”, the reverse of the F2-type chapters. The reason is that the
technical gaps here (upper-bound side, large N) are more likely to be pressed by readers,
whereas the scope choices (rational directions, multiplicative writing) have been declared
repeatedly in the text. The ordering affects reading order only, not content.
A note on reading the ledger. The thirty rows are ordered by chapter, so the reader
locates by chapter number; screening by the third column gives the three kinds. The
ledger is not ordered by importance, importance being decided by the reader’s use. A
reader asking “which is the main result” should look at Table 1.1 of Section 1.3, not the
ledger.
A note on the division within “consistency”. All six checks are formal, none checking
a conclusion. That is not an omission but a division of labour: the conclusion is borne
by the proofs, the form by the checks. Mixing the two in one table would let “six passed”
be read as “the conclusion holds”.
A note on the meaning of “threshold”. This paper gives no pass–fail threshold, only
ratios and floors. The reason is that a threshold depends on use: a departure of one
per cent and one of ten per cent call for εN differing by more than a factor of three
(Section 8.1). The threshold is therefore for the user to set, and this paper supplies only
the formula converting a threshold into εN.
A note on the place of the programme. Programme 10.3 sits in Section 10.3 and not
in the boundary table of Section 10.4, because it names not “not done” but “known how,
not done”. The boundary table records what is missing, the programme records the next
step. They differ, hence they are separated.
A note on the boundary of the six. None of the six is a formal item such as “page
count” or “word count”, since those belong to typesetting and not to content. Adding
them would lengthen the table without changing the judgement “is the delivery complete”.
A note on the continuity of the boundary numbering. G-1 to G-4 correspond one
by one with the entries not run of record C4, neither duplicated nor omitted. A reader
checking whether an item is registered proceeds by number; an item found in neither is
an omission.
Record of Falsifications and Corrections
This record proceeds “original idea →mode of falsification →where it was turned into an
asset”, one line each, and records only ideas actually overturned or corrected, not those
34


<!-- page 35 -->

still in dispute.
Original idea: a measured coefficient below the theoretical one means the coefficient of
the formula is wrong →falsified: the three departures are proportional to the reciprocal
of N (fitted slope 1.05), whereas a wrong coefficient would not decay with N →asset:
the order of the error is set out as reading 7.2, and Section 7.1 writes the reading “the
departure falls with the reciprocal of N”.
Original idea: the ratio is proportional to the primitive length (the coarser the direc-
tion the larger the departure) →falsified: the larger the primitive length the fewer the
points on the ray, the expectation unchanged, so the ratio must fall →asset: set out
alone as Proposition 5.2, with the note “a numerical example at length one would hide
this error”.
Original idea: the two writings of the cap are merely habits, their readings differing
→falsified: at ε = 0.01 the two give the same three points, the difference being masked
by the endpoint term →asset: written as Proposition 7.4, and the defining formula fixed
as the tangent of the half-angle.
Original idea: the lower bound may serve directly as a sufficient condition for choosing
parameters →falsified: the theorem gives one side only, the remaining points inside the
cap being arbitrarily many, hence no upper guarantee →asset: Corollary 5.4 labelled
an exclusionary criterion, and the upper-bound side registered as Programme 10.3 and
boundary G-1.
Original idea: small N may also use the asymptotic →falsified: at N from one to
three the difference between formula and measurement exceeds half the leading term (as
the record C3 words put it) →asset: turned into the usable lower limit “at least four” of
reading 8.3, with the boundary noted in Section 7.1. The words of C3 disagreed with the
table; the conflict is open item U-1 and the rerun C5, and the asset is kept in the altered
form “from four the difference is below one third”.
Original idea: the atomic term is peculiar to the quaternions →falsified: the fibre
volume law shows the order to be decided by the number of projected-away free coordi-
nates, the quaternions being merely d = 1 →asset: Chapter 6 rewritten in general form,
the special coefficient kept as Proposition 6.2 for cross-checking.
Original idea: the cost of enumeration is linear in N →falsified: the number of
instances grows like N 4, and the ratio of the three points from twenty to forty is 1 : 5 : 16
→asset: written as reading 7.5, and the page limit for measurements fixed at forty
accordingly.
Original idea: the quotient of cap count by expectation may be summarised by the
single word “uniformity” →falsified: the ratio is unbounded at fine scale, so “uniformity”
has no single meaning and must be described scale by scale →asset: rewritten as the
three zones of Section 5.6, the zoning labelled a description and not a theorem.
Original idea: hand computation may replace enumeration →falsified: the hand
computation at N = 4 gives twenty against a formula value of 25.13, a difference of
two tenths, showing that the hand computation covers only the boundary range; only
enumeration covers the convergent range →asset: the hand computation demoted to the
boundary check of Section 4.5, the convergence check returned to record C1.
Original idea: the convergence of the three coefficients may be extrapolated to any
primitive length →falsified: the error contains the step factor (the NL of Lemma 4.2),
and the order rises with the length; the three points were measured at length one only →
asset: the boundary of the reading written into Section 7.1, and readings at large length
registered as unrun (record C4).
35


<!-- page 36 -->

Original idea: the three zones may be written as three theorems →falsified: the
boundary of the zones is one line of an inequality plus one equality, and the joint between
the second and the third zone has no independent proof, so it can only be a description →
asset: written as the description of Section 5.6, occupying no ledger row and represented
only by the two numbers of reading 8.4.
36


<!-- page 37 -->

Remark.
The translation of this article was done by Deepseek, and the mathematical
modeling and the literature review of this article were assisted by Deepseek. Please visit
https://github.com/cangzeng/agent-math-ledger and
https://github.com/cangzeng/agent-physics-ledger and
https://github.com/cangzeng/falsification-ledger to find more open questions.
Comments and discussion are welcome!
References
[1] Bourgain, Jean. “On the Dimension of Kakeya Sets and Related Maximal Inequali-
ties.” Geometric and Functional Analysis 9, no. 2 (1999): 256–282.
[2] Wolff, Thomas. “An Improved Bound for Kakeya Type Maximal Functions.” Revista
Matemática Iberoamericana 11, no. 3 (1995): 651–674.
[3] Katz, Nets Hawk, and Terence Tao. “New Bounds for Kakeya Problems.” Journal
d’Analyse Mathématique 87 (2002): 231–263.
[4] Wang, Hong, and Joshua Zahl. “Kakeya Sets in R4 Have Full Dimension.”
arXiv:2502.17655 (2025).
[5] Grosswald, Emil. Representations of Integers as Sums of Squares. New York:
Springer, 1985.
[6] Sarnak, Peter. Some Applications of Modular Forms. Cambridge: Cambridge Uni-
versity Press, 1990.
[7] Duke, William. “Hyperbolic Distribution Problems and Half-Integral Weight Maass
Forms.” Inventiones Mathematicae 92, no. 1 (1988): 73–90.
[8] Duke, William, Zeév Rudnick, and Peter Sarnak. “Density Properties for Sequences
of Integer Points on Spheres.” Manuscript, 1993.
[9] Goethals, Jean-Marie, and Jaap Seidel. “Spherical Designs.” In A Survey of Combi-
natorial Theory, edited by Jagdish Srivastava, 255–272. Amsterdam: North-Holland,
1973.
[10] Bondarenko, Andriy, Danylo Radchenko, and Maryna Viazovska. “Optimal Spherical
Designs.” Annals of Mathematics 178, no. 2 (2013): 443–452.
[11] Davenport, Harold. Multiplicative Number Theory. 3rd ed. Graduate Texts in Math-
ematics 74. New York: Springer, 2000.
[12] Iwaniec, Henryk, and Emmanuel Kowalski. Analytic Number Theory. American
Mathematical Society Colloquium Publications 53. Providence: American Mathe-
matical Society, 2004.
[13] Conway, John H., and Neil J. A. Sloane. Sphere Packings, Lattices and Groups. 3rd
ed. New York: Springer, 1999.
37


<!-- page 38 -->

[14] Kuipers, Lauwerens, and Harald Niederreiter. Uniform Distribution of Sequences.
New York: Wiley, 1974.
[15] Zhou, Changzheng, and Zhou Ziqing. 2026. “The Ladder of Truncation A: A Unified
Criterion for Hard Truncation, Soft Truncation, and Meta-Truncation.” Zenodo.
https://doi.org/10.5281/zenodo.23148873.
[16] Zhou, Changzheng, and Zhou Ziqing. 2026. “The Ladder of Truncation B: The
Paradigm of Algebraic Hard Truncation—From Hurwitz’s Theorem to G2 Rigid
Anchoring.” Zenodo. https://doi.org/10.5281/zenodo.23151835.
[17] Zhou, Changzheng, and Zhou Ziqing. 2026. “The Ladder of Truncation C: Spectral
Gap Preservation and Regularity Boundaries—Second-Order Convergence of Elliptic
Operator Discretizations and the Infeasibility Boundary Calibration for the Three-
Dimensional Navier–Stokes Problem.” Zenodo. https://doi.org/10.5281/zenodo.
23156381.
[18] Zhou, Changzheng, and Zhou Ziqing. 2026. “The Ladder of Truncation D: An In-
troductory Anatomy of Geometric Soft Truncation—Explicit Construction of the
Five-Configuration, Exact Volume Arithmetic, and Dimensional Fate.” Zenodo.
https://doi.org/10.5281/zenodo.23177031.
[19] Zhou, Changzheng, and Zhou Ziqing. 2026. “The Ladder of Truncation E: Bookkeep-
ing Recalculation of the Four-Dimensional Kakeya Combinatorial Ceiling—Lattice
Extremality Conjecture, Fixed-Order Scheme Classes, and the Information Kernel
Criterion.” Zenodo. https://doi.org/10.5281/zenodo.23179661.
[20] Zhou, Changzheng, and Zhou Ziqing. 2026. “The Ladder of Truncation F: Meta-
Truncation—The Non-Self-Bootstrapping of the Rule Ladder and the Three-Layer
Rigid Architecture.” Zenodo. https://doi.org/10.5281/zenodo.23182796.
[21] Zhou, Changzheng, and Zhou Ziqing. 2026. “The Ladder of Truncation F2: The
Collapse of the Diagonal Closure Criterion and the Non-Self-Bootstrapping of the
Rule Ladder.” Zenodo. https://doi.org/10.5281/zenodo.25036121.
[22] Zhou, Changzheng, and Zhou Ziqing. 2026. “The Ladder of Truncation G: Categor-
ical Unification—A Diagonalization Witness of Three Truncation Traditions in the
Category of Sets.” Zenodo. https://doi.org/10.5281/zenodo.23200767.
[23] Zhou, Changzheng, and Zhou Ziqing. 2026. “The Ladder of Truncation H: Residue
as Boundary—Topological Effects of Truncation Points and Global Reconstruction
of Hierarchical Chains.” Zenodo. https://doi.org/10.5281/zenodo.23202905.
[24] Zhou, Changzheng, and Zhou Ziqing. 2026. “The Ladder of Truncation I: Application
Landscape and Open Boundaries—Cosmology, Origin of Life, Cryptography, and the
Honest List.” Zenodo. https://doi.org/10.5281/zenodo.23206128.
[25] Zhou, Changzheng, and Zhou Ziqing. 2026. “The Ladder of Truncation J: Failure
of Injectivity at the Budget Crossing—Three-Tiered Truncation Completion for
Strings, the Planck Scale, and Cosmic Selection.” Zenodo. https://doi.org/10.
5281/zenodo.23226010.
38


<!-- page 39 -->

[26] Zhou, Changzheng, and Zhou Ziqing. 2026. “The Ladder of Truncation K: Ad-
joint Construction of Coalescence and Splitting—Monads, Algebraic Characteriza-
tion, and Universal Properties on the Category of Partitioned Networks.” Zenodo.
https://doi.org/10.5281/zenodo.23231410.
[27] Zhou, Changzheng, and Zhou Ziqing. 2026. “The Ladder of Truncation L: The
Riemann Hypothesis as a Truncation Coordinate at the Number-Theoretic Layer—
Residue Locking of Successful Structure Generators at the Analytic Boundary.”
Zenodo. https://doi.org/10.5281/zenodo.23231800.
[28] Zhou, Changzheng, and Zhou Ziqing. 2026. “The Ladder of Truncation L1: Triangu-
lated Realization of Cohomological Carriers—Euler-Factor Defect Chain Complex.”
Zenodo. https://doi.org/10.5281/zenodo.23824814.
[29] Zhou, Changzheng, and Zhou Ziqing. 2026. “The Ladder of Truncation L2:
Generation-Side Identity and Extension-Side Rupture—A Split Adjudication of the
Member-Layer Criterion and the Selberg Axiom System.” Zenodo. https://doi.
org/10.5281/zenodo.23827827.
[30] Zhou, Changzheng, and Zhou Ziqing. 2026. “The Ladder of Truncation L3: Zero-
Reference Spectral Zeta Construction and the Weil Bridge—O-L3 Debt Decom-
position and First-Layer Closure.” Zenodo. https://doi.org/10.5281/zenodo.
23830074.
[31] Zhou, Changzheng, and Zhou Ziqing. 2026. “The Ladder of Truncation M: Condi-
tional Bidirectional Theorem for Spectral Gap Closure and Singularity Formation—
Characteristic Transport Network Criterion for the Burgers Equation.” Zenodo.
https://doi.org/10.5281/zenodo.23250760.
[32] Zhou, Changzheng, and Zhou Ziqing. 2026. “The Ladder of Truncation N: Sign
Criterion for Coalescence Spectral Effects—Spectral Decomposition Theorem for
Flow-Consistent Coalescence of Reversible Chain Flows.” Zenodo. https://doi.
org/10.5281/zenodo.23257854.
[33] Zhou, Changzheng, and Zhou Ziqing. 2026. “The Ladder of Truncation O: The Cer-
tified Value of the Four-Dimensional Kakeya Second-Order Cauchy–Schwarz Book-
keeping Is Exactly Two, and the Calibration of the Necessity of Third-Order Data.”
Zenodo. https://doi.org/10.5281/zenodo.23258251.
[34] Zhou, Changzheng, and Zhou Ziqing. 2026. “The Ladder of Truncation P: Precision
Loss of Coarse-Grained Readings—Spectral Leakage Theorems for Markov Chain
Aggregation and the Second-Order Certification Ceiling of Geometric Bookkeeping.”
Zenodo. https://doi.org/10.5281/zenodo.23631561.
[35] Zhou, Changzheng, and Zhou Ziqing. 2026. “The Ladder of Truncation Q: Pertur-
bation Series as Truncation Coordinates—Spectral Relocation of Dyson Divergence
and the Fiber Ledger.” Zenodo. https://doi.org/10.5281/zenodo.23634736.
[36] Zhou, Changzheng, and Zhou Ziqing. 2026. “The Ladder of Truncation R: The
Material of Coordinates and the Mass of Death—Seven Exact Laws in the Instance–
Predictor Model.” Zenodo. https://doi.org/10.5281/zenodo.24958849.
39


<!-- page 40 -->

[37] Zhou, Changzheng, and Zhou Ziqing. 2026. “The Ladder of Truncation S: The Inter-
ference Form of the Coarse-Graining Ledger, the Sharp Constant, and the Minimal-
Plus Law of the Ladder.” Zenodo. https://doi.org/10.5281/zenodo.24959221.
Appendix A. The Table of Readings
The coefficient of Theorem 4.1: π divided by twice the primitive length. At primitive
length one it is 1.5708; at two, 0.7854; at three, 0.5236.
The main term of the ratio of Theorem 5.1: four divided by π times the primitive
length times the square of εN. At primitive length one and εN equal to 0.2, 0.3 and 0.4
it is 31.8, 14.1 and 8.0 (without the o(1) correction); the measured ratios are 30.8, 13.8
and 7.8.
The floor of Corollary 5.4: at η = 0.01 and length one, εN is at least 11.3; at length
two, at least 8.0; at η = 0.05 and length one, at least 5.0.
The measured coefficients (at N equal to twenty, thirty and forty): 1.5200, 1.5333,
1.5450; theoretical value 1.5708; successive increments 0.0133 and 0.0117; departures
0.0508, 0.0375 and 0.0258.
Appendix B. Note on the Recomputations
All counts are deterministic enumerations and can be rerun. The range of enumeration is
the integer quadruples with norm squared positive and at most N 2, the definition of the
direction excluding those with zero imaginary part; the cap condition is written as the
tangent of the half-angle, avoiding the drift that a proportion of the total norm brings.
Precision: the difference between the measured coefficient and the theoretical value is
O(1/N), the three values being 0.0508, 0.0375 and 0.0258, proportional to the reciprocal
of N (fitted slope about 1.05), so the departure is an endpoint effect and not a coefficient
error.
Cost: the quadruples to be examined are exactly the instances of Lemma 3.2, that is
the integer quadruples with a2 + b2 + c2 + d2 ≤N 2, equal to π2N 4/2 plus O(N 3). At
N = 40 that is 12,633,889 (leading term 12,633,094, difference 795, the difference being
taken as the integer count minus the leading term rounded downwards, the leading term
kept as a positive real and not rounded; divided by N 3 it is 0.012), a naive quadruple loop
measured at 21,688,641 executions of the innermost level, 2.56 seconds single-threaded
in pure Python; at N = 100 it is 493,490,641 (leading term 493,480,220). Larger N
therefore requires stratified summation by λ, each layer reduced to a lattice count in
a low-dimensional disc, the cost falling from order N 4 to order N 3 times a logarithm
(Proposition 8.2). An earlier writing of “about two point six million” omitted the factor
π2/2 (giving the fourth power of N, which at N = 40 is 2,560,000), and has been corrected
to the present formula.
Conventions distinguished: the number of instances (Lemma 3.2) counts the lattice
points of the ball, the explicit formula being the number of integer quadruples with
a2 + b2 + c2 + d2 ≤N 2, equal to π2N 4/2 plus O(N 3); at N equal to twenty, thirty, forty,
sixty and one hundred the rounded values are 789,905, 4,000,425, 12,633,889, 63,960,849
40


<!-- page 41 -->

and 493,490,641, the differences from the leading term 336, 3,235, 795, 5,812 and 10,420,
and the differences divided by N 3 are 0.042, 0.120, 0.012, 0.027 and 0.010, so the residual
term is indeed O(N 3). Differences are taken as “the integer count minus the leading
term, rounded down”, the leading term being a positive real not rounded: at N = 20,
789,905 minus 789,568.352 is 336.648, taken as 336; at N = 100, 493,490,641 minus
493,480,220.055 is 10,420.945, taken as 10,420; hence the numbers 337 and 10,421 read
by rounding differ from this paper’s. The lattice points of the ball include the axis points
with zero imaginary part (2N plus one, that is 81 at N = 40); those are removed from the
cap count by Lemma 3.1, but the cost convention must traverse them one by one, so the
cost reading uses the count including the axis and the cap count the count after removal.
Reading 7.5’s cost reading and this formula are the same quantity, not two conventions:
any writing of the N = 40 number as the fourth power of N (2,560,000) or as “two point
six million” omits π2/2 and is superseded by this formula. A rerun takes this formula as
authoritative, and no further convention such as “the parameter groups traversed” may
be invented to excuse a wrong number.
One convention difference to state: the third corollary of Section 6.4 now reads “the
cross point is independent of the fibre dimension”, whose numerical example is given only
at d = 1 (Section 8.4); the cross point and threshold at d above one are not computed
and are entries not run, occupying no ledger row. An earlier writing of that corollary
as “the cross scale moves with the dimension, the higher the dimension the further left”
contradicts the measurement that εN is constant, and has been rewritten according to
the measurement of Section 6.4.
Appendix C. Terminology
Instance: an integer point of norm at most N. Direction: the normalisation of the triple
of imaginary coordinates. Cap: the region of the sphere with centre a unit vector and half-
angle ε. Cap count: the number of instances inside the cap. Equidistributed expectation:
the number of instances times the cap measure. Relative deviation: the quotient of the cap
count by the expectation. Primitive vector: an integer vector whose three components
are pairwise coprime. Primitive length: the Euclidean length of the primitive vector. Ray
term: the count of instances along a rational direction. Atomic term: the ray term and
its general form in higher dimension. Volume term: the equidistributed expectation.
Three easily confused points. First, the cap measure is an area ratio, (1 −cos ε)/2,
not a solid-angle ratio. Second, the primitive length is a Euclidean length, not the largest
component. Third, “εN” is a product, not a notation; the main term of the ratio depends
on it alone.
Appendix D. The Sheet of Hand Computations
The sheet has four rows, each needing only paper and pencil.
First row: the integer quadruples at N = 4 along the first coordinate direction,
computed layer by layer, give 7, 7, 5, 1, total twenty; the formula gives 25.13; the difference
5.13.
Second row: the cross scale, 1.13 at length one and 0.80 at length two; the recipe is
two divided by the square root of π times the length.
Third row: the floor, 11.3 at η = 0.01 and 5.0 at η = 0.05; the recipe is four divided
41


<!-- page 42 -->

by π times η, then the square root.
Fourth row: the theoretical coefficient 1.5708, and the differences from the three read-
ings 0.0508, 0.0375 and 0.0258; the four rows together cover every numerical conclusion
of this paper.
A note on the role of the appendix. The appendix gives no new conclusion, only
three kinds of thing: readings (A), conventions of recomputation (B), terminology and
the hand sheet (C, D). All three occur in the text; the appendix gathers them so that
the reader need not search ten chapters. Where the appendix and the text disagree, the
text governs, and the difference enters the record of corrections.
A note on the suggested order of checking. First check the four sets of readings in A
(four operations only), then the four rows of D (paper only), finally the conventions of B
(one conversion only). After the three steps, a reader still disagreeing with a conclusion
has a disagreement in the derivation and not in the readings, and may go straight to
Chapters 4 and 5.
A note on the boundary of the reading table.
The four sets in A cover only the
parameters computed here: lengths one and two, N from twenty to forty, η one and five
per cent. Outside that range the table gives no number and the reader must compute
from the formulas. This agrees with the reading boundary of Section 7.1.
A note on the layering of the terminology.
The terms of C are ordered in three
classes, object, relation, construction: instance and direction are objects, cap count and
expectation are relations, ray term and atomic term are constructions. The ordering
shows which words are on the same level; a mixed ordering would let a reader take “ray
term” and “instance” for things of one kind.
A note on reading Appendix B. Its paragraphs are conventions, precision and cost.
All three are “what one needs to know when recomputing”, not “part of the conclusion”.
B therefore carries no argument, only reproducibility.
42
