

<!-- page 1 -->

The Ladder of Truncation R: The Material of
Coordinates and the Mass of Death—Seven Exact
Laws in the Instance–Predictor Model
Zhou Changzheng, Zhou Ziqing
Email: ziqing-zhou@outlook.com
December 8, 2026
Abstract
When a hardness statement is broken through, what exactly breaks it? This
paper puts the question inside an exhaustible finite model and writes the answer as
seven laws, each checkable case by case. The instance space is the n-dimensional
vector space over the two-element field, a structure is a non-zero Boolean polyno-
mial, the set captured is its zero set, and the captured mass is the uniform measure
of that zero set. Given an easy set and an order budget, the reachable mass is the
largest mass capturable by a structure of degree at most the budget whose zero
set lies inside the easy set. In this model the material of a coordinate is just the
algebraic degree of the structure, and the death of a coordinate is the reachable
mass touching its ceiling. Seven main results: the mass–order law, that captured
mass does not exceed 1 −2−r; the equality class, that equality holds exactly when
the zero set is a union of r hyperplanes with linearly independent linear parts; the
rank law, that the reachable mass of a union of hyperplanes depends only on the
rank of the defining system, parallel hyperplanes adding no capacity; the affine law,
that an affine set of codimension c jumps from zero to 2−c at order c; the saturation
criterion, that only linear material can touch the ceiling; capacity addition, that
on product blocks ranks add while residuals multiply; and the independence of the
two readings, that mass does not determine material, material having to be read
off separately as the indicator degree. All laws were rechecked by full enumeration
at n = 4—65535 non-zero polynomials, 65536 instance sets, four order budgets—
and by second-order full enumeration at n = 5, the counterexample count being
zero in both. Chapter 2 is a read-only ledger under frozen rules with four records
actually run and their raw output attached; Chapter 3 gives the model and the two
readings; Chapters 4 to 8 give the seven laws; Chapter 9 gives the master ledger of 30
numbered statements, six consistency checks and four boundaries. The conclusion
of the paper in one sentence: that material decides the manner of death can be
written as a mathematical statement with proofs, readings and counterexample
tests.
Keywords: truncated coordinates; Boolean polynomials; zero sets; reachable mass; indi-
cator degree; rank law; machine checking; falsifiability
1


<!-- page 2 -->

1
A Countable Way of Asking
This chapter introduces no mathematics. It does one thing: replaces the question “which
assumption is harder” by a question that can be counted, and states the price and the
gain of the replacement. After the replacement every conclusion is an integer fact on a
finite set, checkable case by case.
1.1
Two forms and their common defect
The first form is the inequality: some class of problems needs at least so many steps in
some model, or some class of circuits cannot be smaller than so much. Its merit is rigour,
its defect that it holds only for a particular model; change the model and both constants
and exponents change, whereas the comparison “harder” is precisely what has to cross
models.
The second form is the metaphor: some assumption is harder than another. Its merit
is that it is not tied to a model, its defect that it has no reading. To say “harder” is to
say that under some measure never written down the distance is greater; the measure
being unwritten, the sentence can neither be falsified nor quantified.
The common defect is that neither answers “on how large a set of instances does this
structure still hold”. The inequality answers with the cost of the worst case, the metaphor
with a general sense of difficulty; neither yields a capacity that can be accumulated case
by case.
1.2
Changing the question
The question here is: given a structure, on how large a set of instances does it still hold?
If the instance set is fixed to be an easy set, and “still holds” is defined as “all zeros of
the structure lie inside the easy set”, the question has a definite answer, and the answer
is an integer divided by the size of the space.
The first consequence is countability. Given an order budget, all candidate structures
form a finite set; given an easy set, the correctness of each candidate can be tested point
by point; hence the “largest reachable mass” is a finite maximum. A finite maximum
needs no upper-bound estimate, it is itself the reading.
The second consequence is comparability.
“Which structure is stronger” becomes
“under the same easy set and the same order budget, which structure has the smaller
reachable mass”. This is a yes-or-no question decidable case by case, not a comparison
that needs a measure to be defined first.
The third consequence is stratification. The order budget gives an increasing sequence
of finite sets, hence on a fixed easy set a non-increasing sequence of reachable masses,
the difference of consecutive terms being the increment of that order. If the increment
vanishes beyond some order, the easy set is said to be “dead” beyond that order—this is
what the paper calls the death of a coordinate.
1.3
The price of the finite stand-in
The price has three items, stated first. First, the model discards everything connected
with real complexity: no algorithm family, no preprocessing step, no effective dimension;
what is computed is only the degree of a polynomial and its zero set. Second, the measure
2


<!-- page 3 -->

is uniform, and uniformity is a substantive condition rather than a technical convenience:
under a biased measure the mass–order law fails, with a counterexample in Chapter 9.
Third, the dimension is limited by enumeration capacity; beyond n = 5 only low-order
enumeration is possible.
The consequence of the three items is that the conclusions cannot be read as assertions
about real hardness assumptions. Their status is that of a controlled skeleton—inside the
skeleton “material decides the manner of death” can be written as a theorem; outside it,
whether the sentence holds this paper does not answer.
The gain is that every statement in the skeleton can be rerun independently. Given
the algorithm descriptions of the appendix, a reader can reproduce every reading on his
own machine; any disagreement voids that reading. This strength of checkability the
metaphorical form cannot supply.
1.4
List of results
The seven laws fall into four groups by nature. The first group is the inequality and its
equality class: the mass–order law gives the bound, the equality class says who attains
it. The second group is exact values: the rank law gives the reachable mass of a union
of hyperplanes, the affine law the threshold of an affine set.
The third group is the
criterion: the saturation criterion gives a necessary and sufficient condition for “touching
the ceiling”. The fourth group is structural: capacity addition and the multiplication of
residuals give the composition rules, and the independence of the two readings gives the
relation between mass and material.
Table 1.1: The nature and place of the seven laws
Law
Nature
Ch.
Form of evidence
mass–order law
inequality
4
inductive proof
equality class
classifying
4
induction plus irreducibility
rank law
exact value
5
construction plus dual bound
affine law
exact value
6
construction plus degree lower bound
saturation criterion
criterion
7
both directions
capacity addition
structural
8
addition of codimensions
independence of readings
structural
8
sandwich plus enumeration
Reading of Table 1.1. The third column is the place, the fourth the form of evi-
dence. Classificatory and exact-value evidence is the strongest, since it supplies equality;
structural evidence is weaker, since it supplies a relation rather than a number.
1.5
Where the increment lies
The mass–order law is not a new result in itself: in polynomial language it is the exact
form over the two-element field of a Schwartz–Zippel type estimate, in set language it is
equivalent to the hyperplane covering bound. Were the paper to give only this inequality,
it would merely restate a known result.
The increment lies in four places. First, the equality class: “equality holds if and only
if the zero set is a union of r hyperplanes with linearly independent linear parts”, which
turns the inequality into a criterion that separates types. Second, the rank law: a closed
form for the reachable mass of a union of hyperplanes, together with the observation that
parallel hyperplanes add no capacity. Third, the saturation criterion: a necessary and
sufficient condition for “who can touch the ceiling”, closing the bound from both sides.
3


<!-- page 4 -->

Fourth, all the readings: full enumeration at n = 4 and second-order enumeration at
n = 5, with zero counterexamples.
What the four share is that each turns a statement of the form “at most how much”
into one of the form “exactly how much, and who attains it”. That replacement is the
whole form of the work.
Why “structure” rather than “assumption”. In the literature an assumption usually
means an assertion about real computational difficulty, which has a truth value that
nobody knows; a structure here means a finite object, which has no truth value, only a
capacity. The distinction is no fastidiousness of wording: call a structure an assumption
and the reader will naturally ask “is this assumption true”, a question meaningless in this
model—a finite object is not true or false, only more or less capturing.
1.6
What this paper does not do
First, it proposes no new complexity assumption and rates no existing one. There are
no algorithms in the model, only structures and instance sets. Second, it does not claim
that real algorithms have an effective dimension; “effective dimension” appears here only
in the form of the indicator degree, and only inside the finite model. Third, it does not
claim that the measure can be made non-uniform; uniformity is necessary for the model,
and under a biased measure the theorem of Chapter 4 fails.
Fourth, it gives no closed form for a general easy set. Only two families are closed:
unions of hyperplanes and affine subspaces. For a general easy set neither the reachable
mass nor the indicator degree has a closed form, and the complexity of computing them
is open.
Why n = 4 as the principal testbed. Four reasons. First, size: on four variables there
are 65535 non-zero structures and 16 instances, about a million elementary operations,
seconds on one machine, so full enumeration is no burden. Second, coverage: the fourth-
order budget walks through every degree layer, and every layer has a structure attaining
the ceiling, so tightness can be checked layer by layer without extrapolation.
Third,
comparability: the 255 structures at n = 3 and the 65536 structures of order at most
two at n = 5 give two independent checkpoints, and three collinear points rule out “low-
dimensional coincidence”. Fourth, readability: the space of 16 points can be written out
in a table of four columns, and a reader can check any reading on paper.
Why readings are counted in points rather than decimals. Every mass is an integer
multiple of a negative power of two; written as a fraction it is exact but hard to compare
across sixteen cells, written as points every reading is an integer and comparison is integer
comparison. The price is that one cannot see at a glance “what proportion”; the gain is
that any cell can be recomputed independently—divide 8 by 16 to get one half, 12 by 16
to get three quarters, the conversion happening on the reader’s side.
1.7
Terminology
Instance space means the n-dimensional vector space over the two-element field, measure
the uniform measure, structure a non-zero Boolean polynomial, easy set a subset of the
instance space, capture the containment of the zero set of a structure inside the easy set,
and reachable mass the largest zero-set mass obtainable by a structure satisfying that
containment.
Three words are easily confused and must be kept apart. Mass is the uniform measure
4


<!-- page 5 -->

of a set, a property of the set; reachable mass is the maximum under a given order budget,
a function of budget and set; indicator degree is the least degree needed to write the set
exactly as a zero set, another reading of the set. The three cannot be interchanged, nor
defined one from another.
2
External Ledger and Machine-Checked Records
This chapter is read-only. The four records were frozen before writing, and later chapters
may cite only record numbers. The purpose of freezing is to separate “what was com-
puted” from “what is meant”: the former is recomputable, the latter arguable. A reader
who reads one chapter only may read this one and know which numbers were actually
run.
2.1
The rule book
Rule book R1, frozen on 7 December 2026. Four rules: record only checks actually run;
mark everything unrun not_run with the reason; keep failures and deviations under a
new number instead of merging them; and require four items per record—input domain,
manner of execution, raw output, verdict.
The fourth is the one most often omitted. A common wording in the literature is
“computation shows”, without input domain or manner of execution, so that the reader
cannot judge whether the computation covers the case he cares about. This paper requires
all four; the price is longer records, the gain that anyone can rerun them.
2.2
Record C1: full enumeration at n = 4
Object of the check: the zero counts and degrees of all non-zero Boolean polynomials
at n = 4. Input domain: all algebraic normal forms on four variables, that is 216 −1
non-zero polynomials, 65535 in all. Manner of execution: evaluate each polynomial in
its normal form to obtain the zero set and the degree, tabulate by order the largest zero
count and the number of polynomials attaining it, then de-duplicate the zero sets.
Raw output: the largest zero counts for orders 1 to 4 are 8, 12, 14, 15 in turn; the
numbers of polynomials attaining the ceiling of each order are 30, 140, 120, 16; after
de-duplicating the zero sets the counts are still 30, 140, 120, 16. Verdict: agreement with
the formula of the mass–order law term by term, zero counterexamples.
One check: 15 is 16 minus 1, that is 24 −20; 14 is 16 minus 2; 12 is 16 minus 4; 8 is 16
minus 8. The four are term-by-term the values of “1 minus 2−r” multiplied by 16, which
is the most direct numerical self-consistency in this chapter.
2.3
Record C2: the subset maximum transform
Object of the check: the reachable mass of all 65536 subsets at n = 4 on four orders.
Input domain: every subset of the instance space, including the empty set and the whole
space.
Manner of execution: first obtain the mass and degree of each zero set from
record C1, then perform a maximum transform on subset masks—for each subset take
the largest mass among all zero sets contained in it, stratified by order.
Raw output: 262144 reachable masses on (set, order) pairs, agreeing term by term
with direct pairwise enumeration, deviation zero. Verdict: the transform route and the
5


<!-- page 6 -->

direct route share no intermediate quantity, so their agreement excludes implementation
error.
The significance of the record is that it supplies one common base table for all read-
ings of Chapters 5, 6 and 7. Later readings can be looked up in that table instead of
recomputed; any reading disagreeing with the table is void.
Why the size of record C1 deserves separate mention. 65535 non-zero structures, 16
points, four order budgets: the product is about four million evaluations, a size that fits
on an ordinary machine, so “full enumeration” is no rhetoric. One order of magnitude
more and only sampling would remain, and sampling turns a counterexample count into
an estimate, lowering the strength of every verdict.
2.4
Record C3: independent decision of the saturation criterion
Object of the check: whether the truth tables of “reachable mass equals the ceiling” and
“contains a union of r hyperplanes with linearly independent parts” agree term by term.
Manner of execution: read the first condition from the base table of record C2; decide the
second by enumerating all r-tuples of independent affine forms and testing containment,
reading no reachable mass at all. The two routes draw on entirely different sources of
information.
Raw output: the truth tables agree on all 262144 pairs, zero counterexamples; the
numbers of distinct unions of hyperplanes on the four orders are 30, 140, 120, 16, the
same as the equality-class counts of record C1. Verdict: the saturation criterion holds in
this range, and the two counts corroborate each other.
2.5
Record C4: items not run
Object of the check: full enumeration of degrees 3 to 5 at n = 5. Status: not_run.
Reason: the total number of polynomials at n = 5 is 232 and cannot be exhausted; only
full enumeration of degree at most two was done, 65536 polynomials.
Verdict: the unrun item is a boundary of capacity, not of theory. The mass–order law
holds for every n and every order (inductive proof in Chapter 4), and what is missing is
only the histogram at higher order. The distinction is registered as a boundary in the
last chapter.
Why running time is not recorded. The ledger records only the four items and no
wall-clock time. The reason is that time depends on machine, compiler and load and
is not reproducible; putting it into the ledger would make a record look precise while
being uncheckable. A reader interested in cost may read the asymptotic complexity of
the algorithms (Appendix A), a quantity independent of the machine.
2.6
The freeze declaration
The four records were not altered after freezing. The enumeration range of C1 was fixed
before running; the transform order of C2 was fixed before running; the second condition
of C3 was defined before running as “reads no reachable mass”; the unrun status of C4
was already so at the freeze.
One boundary must be stated: all counts are integers and all comparisons exact
equality, with no floating-point threshold.
The readings therefore carry no rounding
error, and there is no such thing as “agreement within tolerance”. This is a main difference
6


<!-- page 7 -->

between this paper and papers resting on floating-point surveys.
2.7
Size and coverage of the ledger
The four records correspond to four modes of checking: C1 is single-route enumeration,
C2 a second route sharing no intermediate quantity with C1, C3 a third route built
independently, C4 a registration of the unrun. Together they cover the three classes of
assertion here: the inequality (supported by C1 and C2), the criterion (supported by C3),
and the boundary (registered by C4).
The ledger is small because executable checks are few. Were every common statement
of the literature registered, the ledger would swell and its checkability fall—the reader
being unable to tell which item was computed here and which is reported.
2.8
Citation format
Ledger citations are written “record Cn”, literature citations as bracketed numbers, never
mixed. The format guards against a common practice: substituting the authority of a
reference for one’s own check. If the basis is a computation here, write the record number;
if the basis is only that some book says so, write the reference number.
2.9
Validity
The ledger is frozen on a day; when does it expire? Two conditions. First, if an indepen-
dent recomputation of the same object appears with a different result, the corresponding
record expires and a new number must be opened. Second, if a definition the record
depends on is changed (the normal form replaced by another canonical form, say), the
record expires, because it no longer checks the same object.
Beyond the two, the ledger does not expire when new literature appears. The reason:
the ledger records what was computed here, not the consensus of a field.
3
The Model and the Two Readings
This chapter sets out the objects of every computation. Three things: instance space and
measure, structure and degree, and the two readings. None involves technique, but every
convention affects later readings and must therefore be fixed.
3.1
Instance space and measure
Definition 3.1 (Instance space and measure). Fix n ≥1 and take the instance space to
be the n-dimensional vector space over the two-element field, 2n points in all; take the
uniform measure, so that the mass of any set is its number of points divided by 2n. A
point is written as n coordinates, each 0 or 1. [Proved]
Preserved meaning. It fixes “what proportion of instances” as points divided by the
size of the space, so that every capacity statement becomes a rational number.
Easily misread as: supposing uniformity to be a technical convenience—it is a necessary
condition, and under a biased measure the theorem of Chapter 4 fails.
7


<!-- page 8 -->

The role of uniformity deserves separate statement. The inequality of Chapter 4 rests
on the fact that every coordinate takes the value 0 or 1 with probability one half: the
proof splits the polynomial by the last variable and asserts that of the two slices exactly
one is non-zero. With a coordinate biased as extremely as 0.01 the assertion fails—a
structure reading only that coordinate would cover 99 per cent of the space. Uniformity
is therefore not a changeable setting but a condition of the theorem.
3.2
Structure and degree
Definition 3.2 (Structure and degree). A structure is a non-zero Boolean polynomial
written in algebraic normal form: every variable of degree at most one, coefficients in
the two-element field.
The degree is the size of the largest subset of variables whose
coefficient is 1; the constant 1 has degree 0 and no zero. The zero set is the set of all
points compatible with the structure. [Proved]
Preserved meaning. It fixes “material” as the algebraic degree, so that the strength of
material can be stratified by an integer.
Easily misread as: supposing the degree to be an intrinsic property of the structure—
one zero set can be given by polynomials of different degrees, so material is a property of
structures, not of sets.
The relation between degree and zero set must be stated: the degree is a property of
the structure (the polynomial), the zero set a product of the structure (the set). One zero
set can be given by several polynomials of different degrees—a hyperplane, for instance,
by a linear form or by that form multiplied by any factor. Hence “the material of a set”
should strictly be read as “the least degree needed to write the set exactly as a zero set”,
which is the indicator degree of Section 3.4.
Why polynomials rather than arbitrary Boolean functions: degree gives an exhaustible
budget. Arbitrary Boolean functions on n variables number 22n and cannot be written
out; polynomials of degree at most r are finite in number and exactly countable for r ≤n.
One convention: the constant 1 has degree 0 and no zero. Its role is to give zero
mass a structural source: take the constant structure and the mass is zero, but this is no
capture—capture requires the zero set to lie inside the easy set, and the zero set of the
constant is empty, the empty set lying inside any set, so the mass is zero. The condition
“zero set inside the easy set” of Section 3.3 cannot therefore be dropped.
3.3
Reachable mass
Definition 3.3 (Reachable mass). Let E be a subset of the instance space, called the easy
set. The reachable mass at order r is the largest zero-set mass obtainable by a non-zero
structure of degree at most r whose zero set lies inside E; if that family is empty, the
reachable mass is by convention zero. [Proved]
Preserved meaning. It fixes “how many instances this structure can guarantee” as a
finite maximum, making the guarantee computable.
Easily misread as: supposing any structure may be taken—the condition “zero set
inside E” excludes every structure that oversteps, and without it capture is empty talk.
The condition “zero set inside E” is where the whole content lies. Without it the
constant structure gives mass zero, but that is no guarantee: a structure with empty zero
set is not “correct” on any instance. With it, a structure is required to place all its zeros
inside the easy set, and only then does it count as one correct capture.
8


<!-- page 9 -->

“Maximum” rather than “supremum” is legitimate because the candidate family is
finite: polynomials of degree at most r on n variables are finitely many, so the maximum
exists and is attained. That finiteness is the root of the enumerability of every reading.
3.4
Indicator degree
Definition 3.4 (Indicator degree). The indicator degree of an easy set is the least degree
needed to write the set exactly as a zero set; for the whole space it is by convention infinite,
since no non-zero polynomial has the whole space as its zero set. [Proved]
Preserved meaning. It fixes the material of a set as an integer, so that “material” and
“capacity” become two separately readable quantities.
Easily misread as: supposing the indicator degree and the reachable mass to have one
source—the former is a property of the set, the latter depends on the order budget.
The relation between the two is the point of this chapter most in need of statement.
The reachable mass rises monotonically with the order budget, while the indicator degree
is an intrinsic integer of the set that does not move with the budget. The link is: when
the budget reaches the indicator degree, the reachable mass equals exactly the mass of the
easy set, that is the order captures the easy set whole—this is the death of the coordinate.
One convention for the whole space: no non-zero polynomial has it as zero set, so
its indicator degree is infinite. The convention makes the whole space a special case: its
reachable mass equals the ceiling at every order, yet its indicator degree is infinite, and
the relation of the two readings degenerates there. The sandwich theorem of Chapter 8
therefore excludes the whole space.
A word on the constant structure. The constant 1 has degree zero and empty zero
set, so it never captures any instance; but under the definition of reachable mass it gives
the value zero, which makes “zero mass” always attainable and avoids the case “reachable
mass undefined”. Without the constant, some easy sets would have no candidate structure
at low order and the definition would need a separate convention for the empty family;
the constant folds the exception into one form.
3.5
The two channels
The two readings define two channels. The measure channel asks how much mass can be
captured, its reading the reachable mass; the point channel asks whether even one point
can be captured, its reading the least order at which the reachable mass is positive. Both
are computable thresholds in this model, not metaphors.
The difference lies in what they call death.
Death of the measure channel is the
reachable mass touching the ceiling; death of the point channel is the reachable mass
becoming positive for the first time. The former is a question of proportion, the latter of
existence. The affine law of Chapter 6 gives an example: an affine set of codimension c
has reachable mass zero for orders below c (the point channel not yet open) and jumps at
order c directly to 2−c (both channels opening at once). In that example the two channels
open at the same point, a consequence of the structure of affine sets; a general easy set
does not behave so.
The uniqueness of the algebraic normal form deserves a line of its own. Every Boolean
function has a unique normal form: expand the truth table in the monomial basis, the
coefficients being found by exclusive or, and the expansion is unique. “Structure” and
“polynomial” therefore correspond one to one here, and there are no two writings of one
9


<!-- page 10 -->

structure. This differs from the equality class, where one zero set may be given by several
structures, since structures may differ by a factor that does not change the zero set; at
the level of structures, given degree and coefficients, the structure is uniquely determined.
Square-freeness is the second key convention. Over the two-element field the square
of a variable equals itself, so the degree of a monomial equals the size of its support and
there is no “inflated degree”. The convention makes degree a combinatorial quantity: it
counts how many coordinates a monomial reads, not the multiplicity of a product. Drop
square-freeness and a linear form may be written as its square, the degree doubling while
the zero set stays, and the whole stratification loses meaning.
Why not disjunctive or conjunctive normal form as the encoding. Neither length is a
stratified budget: a linear form is one clause in disjunctive form and a union of literals
in conjunctive form, and neither the number of clauses nor the number of literals grows
linearly with “how many coordinates are read”. Degree is exactly that measure, hence
the only natural stratification parameter.
3.6
Notation
E denotes the easy set, r the order budget, and mass the number of points divided by 2n.
A hyperplane is the zero set of a non-zero affine linear form, with 2n−1 points; a family of
hyperplanes is “linearly independent in its linear parts” if their linear forms are linearly
independent over the two-element field; an affine subspace is the solution set of finitely
many independent affine linear equations.
One notational risk must be flagged: “rank” here means the codimension of the
complement of a union of hyperplanes, not the rank of a matrix. The two agree when a
matrix representation exists, but in pure set language only the former is defined. Every
statement of Chapter 5 is to be read in this sense.
24 = 16 instances
mass = points ÷16
inside the easy set E
outside, uncaught
material = degree
r = 1: hyperplanes, 8 points
r = 2: 12 points
r = 3: 14 points
r = 4: 15 points
ceiling 1 −2−r,
attained by unions of hyperplanes
the death of a coordinate
order r
reachable mass
ladder
death at r
step
jump at c
Two readings, one skeleton: the mass says how much is caught, the indicator de-
gree says how deep the structure must reach, and the two never determine each other.
Figure 3.1: The finite model: sixteen instances with an easy set, the degree ladder with its
ceilings 1 −2−r, and the two shapes of death—a staircase that stops at the indicator degree,
and a jump that opens at the codimension.
The conclusion of this chapter in one sentence: a structure is a polynomial, its material
is the degree, its capacity is the mass of its zero set, and whether a coordinate dies at
10


<!-- page 11 -->

order r is a question about an integer attained on a set of sixteen points.
4
The Mass–Order Law and Its Equality Class
This chapter gives the first theorem of the paper and its equality class. The theorem
itself is classical; the increment lies in the equality class and in the three corollaries that
follow: the inequality splits material in two, linear material touching the ceiling and non-
linear material always leaving a strict gap. The split is not drawn by definition but by
an inequality and its equality class.
4.1
The theorem
Theorem 4.1 (Mass–order law). Let the structure be a non-zero polynomial of degree
r ≥1. Then its number of non-zeros is at least 2n−r; equivalently the mass of its zero set
does not exceed 1 −2−r. [Proved]
Preserved meaning. It gives an upper bound on the mass any structure of order r can
capture, so that “how much is captured” has an exact boundary for the first time.
Easily misread as: supposing the bound can be approached by any structure—non-
linear material always leaves a strict gap, see Corollary 4.3.
Proof. Induct on n, simultaneously for all r ≤n. Write the structure as a sum of two
parts, one not containing the last variable, the other the last variable times a polynomial
of degree at most r −1. Let A be the set of points where the second part takes the value
1.
If the second part vanishes, the structure does not involve that variable, the number
of non-zeros is twice that in one lower dimension, which by induction is at least 2n−r.
If the second part is non-zero, its degree is at most r −1. At every point where the
second part is 1, exactly one of the two slices is non-zero, so the number of non-zeros in
the whole space is at least the number of points of A, which by induction is at least 2n−r.
At the starting point r = 0 the structure is the constant 1, the number of non-zeros is
2n, and the inequality is an equality.
□
In polynomial language the inequality is the exact form over the two-element field of a
Schwartz–Zippel type estimate; in set language it is equivalent to the hyperplane covering
bound: r hyperplanes cover at most 2n −2n−r points. This paper claims no novelty for
the inequality, only for its equality class and the three structural laws drawn from it.
One technical point must be flagged: the step “exactly one of the two slices is non-
zero” depends on the two-element field. Over a larger finite field both slices may be
non-zero or both zero, the inequality still holds but the constant changes. The “exact
form” here is peculiar to the two-element field.
The base of the induction must be stated. At n = 0 the instance space has a single
point, the zero set of the non-zero constant is empty, the zero count is zero, while 20−r for
r ≥1 is one half: the two sides are zero and one half, and the inequality holds. The base
looks trivial but is the only entry through which the induction starts; were it written at
n = 1, the case r = 1 would give zero count 1 against right-hand side 1, again an equality,
but the induction step would need one more layer of checking.
11


<!-- page 12 -->

4.2
The equality class
Theorem 4.2 (Equality class). Let the structure be a non-zero polynomial of degree
r ≥1. Then equality holds in Theorem 4.1 if and only if the zero set is a union of r
hyperplanes whose linear parts are linearly independent. [Proved]
Preserved meaning. It pins down “who can touch the ceiling” as one kind of material,
upgrading the inequality to a criterion that separates types.
Easily misread as: supposing the equality class characterises the polynomial—it char-
acterises the zero set, and one zero set may have several writings.
Sufficiency.
If the structure factors into a product of r affine linear forms with
independent linear parts, the zero set is the union of their zero sets; the solution set
of r independent affine conditions has mass 2−r, so the zero set has mass 1 −2−r and
equality holds.
Necessity. Induct on n, keeping the notation of Theorem 4.1 and assuming equality.
If the second part vanishes, twice the lower-dimensional non-zero count equals 2n−r, so
by induction the lower-dimensional zero set is a union of r independent hyperplanes, and
its cylinder is the required union.
If the second part is non-zero, equality requires that neither place wastes anything:
first, the number of points of A equals 2n−r, so by induction the lower-dimensional zero
set is a union of r −1 hyperplanes with independent linear parts; second, the first part
vanishes everywhere on the complement of A, otherwise the number of non-zeros would
strictly exceed the number of points of A.
The latter says the lower-dimensional zero set lies inside the zero set of the first part,
which in the square-free Boolean ring becomes: the first part equals the second part times
some polynomial, so the structure equals the second part times (that polynomial plus the
last variable), and the latter factor is an affine linear form. If the zero set of this linear
form lay inside the union of those r −1 hyperplanes, irreducibility of hyperplanes would
force it to equal one of them, and the zero set would consist of r −1 hyperplanes only,
with mass 1 −2−(r−1), contradicting equality.
Hence the zero set is a union of r distinct hyperplanes; and since the bound of
Theorem 4.1 is attained at order r, the r linear forms must be linearly independent.
□
Two remarks. First, the equality class characterises the zero set, not the polynomial:
polynomials with the same zero set may be written differently, for instance by replacing
one linear form with a linear combination of the others and multiplying again, the zero
set unchanged and the writing changed. Second, existence of the equality class is given
by construction, uniqueness is not claimed: different r-tuples of independent forms may
span the same r-dimensional space of forms and hence give the same zero set.
4.3
Strictness
Corollary 4.3 (Strictness). If the zero set is not a union of hyperplanes, its mass is
strictly less than 1 −2−deg. [Proved]
Preserved meaning. It splits material into “can touch the bound” and “always leaves
a gap”, giving the strength of material a structural criterion.
Easily misread as: supposing the gap can be arbitrarily small—no lower bound on the
gap is given in this model, only that it is strictly positive.
12


<!-- page 13 -->

This is the contrapositive of Theorem 4.2 and needs no separate proof. Its significance
is to split material in two: linear material touches the ceiling, non-linear material always
leaves a strict gap. The practical use of the split is screening: if an easy set is captured
up to the ceiling at some order, its capturer must be a union of hyperplanes; if it is not
such a union, then however large the budget a non-zero gap remains.
One limit must be written: the corollary asserts only that the gap is strictly positive,
not its size. The sandwich theorem of Chapter 8 gives a lower bound on the gap, but the
bound depends on the number of points rather than on structure and is not tight. The
exact value of the gap is unsolved in this model.
Why the two-element field gives an exact bound and other fields do not. Over a field
of q elements the zero proportion of a polynomial of degree r does not exceed r/q, the
usual form of the Schwartz–Zippel estimate. That bound tends to zero for q far larger
than r, and at q = 2 degenerates into a coarse bound other than 1 −2−r. The peculiarity
of the two-element field is that each coordinate has two values only: the step “exactly
one of the two slices is non-zero” becomes identically true, and the bound tightens to the
exact form.
Uniqueness of attainment must be separated from existence. Existence is given by
construction: take the product of r independent linear forms. Uniqueness is not claimed:
different r-tuples of independent forms spanning the same r-dimensional space give the
same union, so the attainer is the space of forms rather than the tuple. The distinction
has a direct consequence for counting—the number of attainers equals the number of
spaces of forms, which is far smaller than the number of tuples.
The division of labour among the readings must be stated. Reading 4.4 is the full
enumeration, giving the complete histogram of four orders; Reading 4.5 is the cross-
dimensional check, giving the same formula in two different n. The former settles “is
every order tight”, the latter “does the constant move with n”.
Neither replaces the
other: the full enumeration covers one n, the cross check only low orders.
4.4
The readings
Reading 4.4 (Full enumeration at n = 4). There are 65535 non-zero structures. The
largest zero counts for orders 1 to 4 are 8, 12, 14, 15 in turn, agreeing term by term with
24 −24−r; the numbers of structures attaining the ceiling of each order are 30, 140, 120,
16, and after de-duplicating their zero sets still 30, 140, 120, 16. [Measured]
Preserved meaning. It gives four integers, so that the tightness of the inequality can
be checked order by order.
Easily misread as: supposing 30, 140, 120, 16 to be numbers of structures—they are
numbers attaining the ceiling, and equality before and after de-duplication says each zero
set has only one way of attaining it.
Four checks. First, 8 is 16 minus 8, 12 is 16 minus 4, 14 is 16 minus 2, 15 is 16
minus 1, all four agreeing term by term with the formula. Second, the counts attaining
the ceiling are 30, 140, 120, 16 order by order, of which 30 is exactly the number of all
non-zero linear forms (15 non-zero linear forms each giving a hyperplane, plus 15 “1 plus
a linear form” giving the complementary hyperplanes, 30 in all). Third, the counts before
and after de-duplication agree, showing that each union of hyperplanes is attained by one
structure only—consistent with the “zero-set characterisation” of Theorem 4.2. Fourth,
at order 4 only 16 structures attain the ceiling, and 16 is the number of singleton sets,
consistent with the fact that a polynomial of degree 4 can have a single point as its zero
13


<!-- page 14 -->

set.
Reading 4.5 (The checks at n = 3 and n = 5). At n = 3 there are 255 non-zero
structures, and the largest zero counts for orders 1 to 3 are 4, 6, 7; at n = 5 the structures
of degree at most two number 65536, and the largest zero counts for orders 1 and 2 are
16 and 24. Both agree with the formula, with zero counterexamples. [Measured]
Preserved meaning. It rechecks the same formula in two different dimensions, giving
evidence that the constant does not move with n.
Easily misread as: supposing n = 5 to be fully enumerated—only order two was done,
orders three and above are unrun.
Two checks. The values 4, 6, 7 at n = 3 equal 8 minus 4, 8 minus 2, 8 minus 1,
agreeing with the formula. The values 16, 24 at n = 5 equal 32 minus 16, 32 minus
8, likewise agreeing. The second deserves particular notice: it shows the ceiling is still
attained in a larger space by product type, that is “the constant does not move with n”
is no low-dimensional coincidence.
The three readings together give one verdict: the tightness of this inequality is not
asymptotic but order by order and case by case. Every order has a structure attaining
the ceiling, and the attainer is always linear material. That verdict is the main difference
between this paper and writings that give a bound without an attainment condition.
5
The Rank Law and the Ladder Increments
This chapter turns the first inequality from a bound into an exact value. The device is
to exhibit a family of sets that can be computed exactly—unions of hyperplanes—and to
prove that for such sets the reachable mass has a closed form decided by the rank. Once
the closed form is given, the ladder increments are the differences of consecutive orders,
and the readings become four finite columns.
5.1
The measure of the complement
Proposition 5.1 (Complement measure). Let the set be a union of r hyperplanes whose
linear parts are linearly independent. Then the mass of its complement is 2−r and its
mass is 1 −2−r. [Proved]
Preserved meaning. It computes the probability that r independent conditions hold
at once as an exact 2−r.
Easily misread as: supposing independence of the conditions to be a probabilistic
assumption—it is a structural fact produced by linear independence.
Proof. The values of r independent affine linear forms are uniformly distributed on
the instance space: each form takes the value 1 on exactly half the points, and any
k independent forms take values uniformly on the k-tuples over the two-element field.
Hence the number of points where all r forms take 1 is 2n−r, with mass 2−r.
□
The proposition is the quantitative form of the equality class of Chapter 4. It also
explains why “linear parts independent” is the condition: if two forms have dependent
linear parts, the two conditions are not independent and the proportion satisfying both
is no longer one quarter. If two hyperplanes are parallel their linear parts are dependent
and the rank is still 1: the complement is either empty (two complementary hyperplanes
covering the whole space) or one half (two coincident hyperplanes), and neither gives
14


<!-- page 15 -->

2−2. Capacity is therefore decided by the rank and not by the number, which is the exact
meaning of “parallel hyperplanes add no capacity”.
Spaces of forms and tuples of forms must be distinguished. The condition of the rank
law is stated for a space of forms: given an r-dimensional space, its zero set is a definite
union, and the capacity is decided by r. A tuple is a choice of generators for the space,
and one space has many generating tuples, giving different equations and the same union.
“The number of attainers equals the number of spaces” is thus a much simpler count than
the number of tuples.
5.2
The rank law
Theorem 5.2 (Rank law). Let the easy set be a union of r hyperplanes with linearly
independent linear parts.
Then its indicator degree is exactly r, and for every order
budget s ≤r the reachable mass is exactly 1 −2−s; for every budget s ≥r the reachable
mass equals 1 −2−r. [Proved]
Preserved meaning. It gives the exact correspondence between rank and reachable
mass, so that the shape of the ladder is decided by the rank alone.
Easily misread as: supposing the law to hold for any easy set—it holds only for unions
of hyperplanes, a general set having no such closed form.
Upper side. By Theorem 4.1, any structure of order at most s captures mass at most
1 −2−s; hence for s ≤r the reachable mass does not exceed 1 −2−s.
Lower side. Take the product of any s of the forms; its zero set lies inside the union,
so the reachable mass is at least 1 −2−s. The two sides agree, giving the exact value for
s ≤r.
For s ≥r, take the product of all r forms: its zero set is exactly the union, with mass
1 −2−r; and the zero set of any structure contained in the union has mass at most that,
so equality holds. The indicator degree equals r: a structure of degree less than r has
mass at most 1 −2−(r+1), strictly less than that of the union.
□
The theorem can be read on three levels. First, the rank alone decides the whole
curve: given r, the reachable mass at any order is written down, without knowing which
hyperplanes. Second, the curve turns at r: strictly rising before r, constant after. Third,
the position of the turn is the indicator degree, so the indicator degree can be read off
the curve.
One negative point must be flagged: the converse of the rank law fails. There exist
easy sets that are not unions of hyperplanes whose reachable-mass curve agrees with the
rank law on some segment but not overall. Such sets are the source of the independence
of the two readings in Chapter 8, and the reason the paper does not dare generalise the
rank law into “the curve of every easy set is decided by some integer”.
5.3
The ladder increments
Corollary 5.3 (Ladder increments). Let the easy set be a union of r hyperplanes with
linearly independent linear parts. Then the increment of order s over order s −1 equals
2−s for s ≤r, and equals zero for s > r. The sum of all increments equals the mass of
the union. [Proved]
Preserved meaning. It writes “how much more one order can capture” as a number
depending only on the order, making the shape of the ladder fully predictable.
15


<!-- page 16 -->

Easily misread as: supposing the decrease of the increments to mean diminishing
returns—it is only the shape of a geometric series, with no bearing on computational
cost.
This is a direct corollary of Theorem 5.2 and needs no separate proof. The increment
formula gives a geometric series: one half, one quarter, one eighth, halving at each order.
The sum of the series is 1 −2−r, the mass of the union, so “the increments sum to the
mass” is only summation, with no new content.
The significance of the increment is that it gives the criterion of death: when the
increment of some order falls to zero, the easy set is dead.
By the corollary, death
happens at the order equal to the rank. This turns “the death of a coordinate” from a
descriptive phrase into a moment with a position.
One limit: decreasing increments do not mean higher orders are useless. For easy sets
that are not unions of hyperplanes the increment sequence need not be monotone nor
geometric; the corollary holds only for unions of hyperplanes. The increment sequence
of a general easy set is not characterised in this model, only bounded from above in
Chapter 8.
Why the rank does not exceed n. The linear parts of r hyperplanes live in the n-
dimensional dual space, and at most n of them are independent, so the rank does not
exceed n.
When the rank reaches n, the complement of the union of n independent
hyperplanes has mass 2−n, that is exactly one point; adding one more incompatible form
makes the complement empty and the union the whole space.
“Rank equal to n” is
therefore the top of the ladder, and larger budgets are useless.
The non-asymptotic character of the ladder must be stressed. The rank law gives
exact values, not limits as r tends to infinity; the readings of the four orders are integers,
none depending on a limit. This differs from asymptotically oriented literature, where
bounds are usually slack at low order; here the bound at every order is attained by some
structure. The price of non-asymptotics is that the results hold only over the two-element
field, the gain that every cell can be checked.
5.4
The readings
Reading 5.4 (Point-by-point check of the rank law). At n = 4, the four curves of
ranks 1 to 4 take on orders 1 to 4 the values (8, 8, 8, 8), (8, 12, 12, 12), (8, 12, 14, 14),
(8, 12, 14, 15) in turn. The whole table agrees term by term with Theorem 5.2, with zero
counterexamples. [Measured]
Preserved meaning.
It gives sixteen integers, so that “the rank decides the whole
curve” can be checked cell by cell.
Easily misread as: supposing the four rows to be four different easy sets—each row
corresponds to one rank, and within a row the readings are of one easy set at different
orders.
Reading of the table. First row, rank 1: one hyperplane of mass 8, 8 at all four orders,
showing capture already at order 1 and increment zero from order 2. Second row, rank
2: order 1 gives 8, order 2 gives 12, constant afterwards, the increment occurring once at
order 2. Third row, rank 3: 8, 12, 14, the increment occurring twice. Fourth row, rank
4: 8, 12, 14, 15, the increment occurring three times.
Four checks. The last entry of each row equals the mass of the union: 8, 12, 14, 15
equal 16 minus 8, 4, 2, 1. The turn of each row equals the rank: the first turns at order
1, the fourth at order 4. The increments of each row decrease as 4, 2, 1, that is 2−s times
16


<!-- page 17 -->

16. The front segment of each row coincides with the whole of the preceding row: the
second row’s front equals the first row, the third’s the second, the fourth’s the third.
The last coincidence is no accident but a structural consequence of the rank law: a
union of rank r has, for orders at most r −1, exactly the reachable mass of a union of
rank r −1. This row-by-row nesting is the origin of the word ladder—the ladder is not a
set of independent steps but one curve truncated level by level.
A misreading to prevent: the sixteen integers of Reading 5.4 are all “masses of the
largest zero set”, not “masses of some particular structure”. Behind each cell stands a
structure attaining that value, but the structure moves with the order, and the attainers
of four orders must not be taken for one structure.
Rank × order, n = 4
rank 1
rank 2
rank 3
rank 4
s = 1
s = 2
s = 3
s = 4
8
8
8
8
8
12
12
12
8
12
14
14
8
12
14
15
each row one easy set, each column one order budget
increments halve
4
2
1
order 2
order 3
order 4
sum = 4 + 2 + 1 = 7
= 15 −8, the gain of rank 4
affine law
c = 1
jump to 8
c = 2
jump to 4
c = 3
jump to 2
c = 4
jump to 1
zero below c,
then straight up
One curve, truncated: each rank cuts the same staircase at its own height, so
the rows nest, while an affine set does not climb at all and opens in one step.
Figure 5.1: The ladder at n = 4: the grid of reachable masses for ranks 1 to 4 against orders 1
to 4, the halving increments 4, 2, 1 whose sum is the gain of rank 4, and the affine jump that
opens at the codimension.
6
The Affine Law and Its Threshold
This chapter treats the second family of exactly computable easy sets: affine subspaces.
Their relation to unions of hyperplanes is complementary—a union is a set of high rank
and large mass, an affine subspace a set of small mass and high symmetry. The two
curves differ greatly in shape: the rank law is a staircase rising level by level, the affine
law a jump in one step.
6.1
The degree lower bound
Lemma 6.1 (Degree lower bound). Let the affine subspace have codimension c, and let
E be a translate of its complement. If the zero set of a non-zero structure lies inside E,
its degree is at least c. [Proved]
Preserved meaning. It gives the lower bound “a structure able to capture an affine
subspace must have degree at least its codimension”.
Easily misread as: supposing a larger degree to capture more—the lemma gives only
the lower bound, not attainment.
17


<!-- page 18 -->

Proof. Translate E to the c-codimensional subspace through the origin, and take c
independent linear forms whose common zero set is that subspace. Let f be a structure
whose zero set lies inside E; then the product of f with “any one form plus 1” vanishes
identically on the subspace.
In the polynomial ring modulo the square-free relations, that product lies in the ideal
generated by the c forms; passing to the quotient, the quotient ring corresponding to the
subspace is the two-element field, so f is zero in that quotient. If the degree of f were
less than c, its monomials would be linearly independent modulo the c forms and f could
not lie in the ideal, a contradiction. Hence the degree is at least c.
□
The key of the lemma is the step “monomials of degree less than c are linearly
independent modulo c forms”. It is a direct consequence of a monomial order: monomials
of degree at most c −1 cannot cancel one another’s dependence on c variables. At c = 1
the fact degenerates into “a constant is not a multiple of any form”, evidently true.
The integrality of the threshold deserves a line. The critical order equals the codi-
mension, an integer from 0 to n, so the threshold takes no fractional value: there is no
intermediate state “capturing half at order 1.5”. The integrality is a direct consequence of
the two-valued model; in a model with a larger value range the threshold would become
real and the jump softer.
6.2
The affine law
Theorem 6.2 (Affine law). Let the easy set be an affine subspace of codimension c, of
mass 2−c. Then for every order budget below c the reachable mass is zero, and for every
budget at least c it equals exactly 2−c. [Proved]
Preserved meaning. It writes the capture of an affine set as a jump in one step, with
the threshold equal to the codimension.
Easily misread as: supposing the threshold to be approached asymptotically—below c
the reachable mass is strictly zero, not small.
The side below c. By Lemma 6.1 any structure whose zero set lies inside the subspace
has degree at least c, so the candidate family at that order is empty and the reachable
mass is zero by definition. This zero is strict, not “close to zero”.
The side at least c. Take c independent linear forms and let the structure be the
product of “each form plus 1”. Its zero set is exactly the subspace: it vanishes identically
on the subspace, and outside at least one form takes 0, so at least one factor takes 1 and
the product is non-zero. Its mass is 2−c, attaining the ceiling.
□
Reading of the theorem. First, the threshold equals the codimension, independent
of n and of the position of the subspace—any translate gives the same curve. Second,
the jump is in one step: at order c −1 the reachable mass is zero, at order c it equals
the ceiling, with no transition between. Third, after the jump it does not rise, since the
whole easy set is captured.
Its juxtaposition with the rank law is the point most worth writing. In the rank law
the reachable mass starts at one half and rises level by level, because the mass of a union
of hyperplanes is itself large (at least one half); in the affine law the reachable mass jumps
from zero straight to 2−c, because the mass of an affine subspace falls exponentially with
the codimension. The difference of shape comes from the mass of the easy set, not from
the technique of proof.
One limit: the affine law holds only for a single affine subspace. If the easy set is
a union of finitely many affine subspaces, a closed form for the reachable mass requires
18


<!-- page 19 -->

knowing their intersections, and no general formula is given here. The capacity addition
of Chapter 8 treats another kind of composition: unions over different coordinate blocks,
where there is no intersection and addition holds.
The basis of Lemma 6.1 must be stated. The c independent linear forms cut the
space into 2c equal blocks, and the affine subspace is one block. A structure of degree
less than c cannot vanish identically on one block and be non-zero on the others: were it
identically zero on one block, it would be a combination of the forms defining that block,
and a combination has degree at least c. The lower bound is therefore no estimate but a
direct consequence of the block decomposition.
The relation of the affine law to error-correcting codes is worth a mention. An affine
subspace of codimension c is the support of certain linear codes, and “the least degree
that kills it equals the codimension” reads in coding language as “the dual distance of that
support equals c”. The two statements coincide here, but the paper claims no equivalence:
equivalence would need a correspondence for general sets, and only for affine subspaces
has one been built.
6.3
The readings
Reading 6.3 (Point-by-point check of the affine law). At n = 4, the four curves of
codimensions 1 to 4 take on orders 1 to 4 the values (8, 8, 8, 8), (0, 4, 4, 4), (0, 0, 2, 2),
(0, 0, 0, 1) in turn. The whole table agrees term by term with Theorem 6.2, with zero
counterexamples. [Measured]
Preserved meaning. It gives sixteen integers, so that “the threshold equals the codi-
mension” and “the jump is one step” can be checked at once.
Easily misread as: supposing the zeros in (0, 0, 0, 1) to be small quantities—they are
strict zeros, the candidate family being empty.
Reading of the table. First row, codimension 1: mass 8, captured at order 1, the four
cells constantly 8. Second row, codimension 2: zero at order 1, jumping to 4 at order 2
and constant after. Third row, codimension 3: the first two cells zero, jumping to 2 at
order 3. Fourth row, codimension 4: the first three cells zero, jumping to 1 at order 4.
Four checks. The jump position of each row equals the codimension: order 1 in the
first row, order 4 in the fourth. The jump value equals 2−c times 16: 8, 4, 2, 1. Each row
is constant after the jump, consistent with “the whole easy set already captured”. The
relation of each row’s first cell to the codimension is “codimension above 1 means a zero
first cell”, consistent with the threshold criterion.
Comparison with Reading 5.4 shows the complementarity of the two curves. The
rows of the rank law approach the ceiling from below level by level, the rows of the affine
law postpone the opening from above level by level. The two meet at the case where
the codimension equals the rank, and there both descriptions give the same number—a
hyperplane is at once a union of rank 1 and an affine set of codimension 1.
A misreading to prevent: the zeros of Reading 6.3 do not mean that no structure
exists; they mean that no structure fulfils the condition. At order 1 there are indeed
many non-zero structures, but none has its zero set inside that codimension-2 subspace,
so by definition none of them enters the candidate family. The distinction follows directly
from Definition 3.3 and is no extra convention of the model.
19


<!-- page 20 -->

7
The Saturation Criterion and Two-Sided Bound
The two preceding chapters each give a closed form for one family of easy sets; this
chapter gives a criterion independent of the easy set: when the reachable mass equals the
ceiling exactly. The value of the criterion is that it turns “attainment” from a numerical
coincidence into a structural condition; once attainment is pinned down, the tightness or
slackness of the ceiling can be decided at the same cell.
7.1
The saturation criterion
Theorem 7.1 (Saturation criterion). Let E be an easy set and r an order. Then the
reachable mass equals 1 −2−r if and only if E contains a union of r hyperplanes with
linearly independent linear parts. [Proved]
Preserved meaning. It writes “can the ceiling be touched” as a two-valued condition,
containing or not containing a certain union, so that the ceiling becomes a criterion of
attainment rather than an estimate.
Easily misread as: supposing the reachable mass equalling the ceiling to mean that E
itself is a union of hyperplanes—E may be larger.
Necessity. If the reachable mass attains the ceiling, some structure of degree at most r
attains that value. By Theorems 4.1 and 4.2 its zero set must be a union of r independent
hyperplanes, and it lies inside E, so E contains that union.
Sufficiency. If E contains that union, take the corresponding product as the structure:
its zero set is the union, contained in E, of mass 1 −2−r, attaining the ceiling.
□
The weight of the criterion falls on the word “contains”: the condition is not that E
equal a union of hyperplanes but that E contain one. The relaxation makes the criterion
apply to many easy sets larger than a union. The whole space, for instance, contains any
union, so it attains at every order; a half space contains the union of its boundary, so
it attains too. The criterion is therefore not a characterisation of easy sets but a test of
whether an easy set can “accommodate” a certain structure.
One direction must be flagged: the criterion is monotone in “larger”. If E attains and
E is contained in F, then F attains, since F contains the same union. The monotonicity
makes attainment a property stable under expansion and unstable under shrinking. The
sandwich theorem of the next chapter exploits exactly this: shrinking destroys attain-
ment, and the amount destroyed is decided by the number of points.
7.2
The two-sided bound
Proposition 7.2 (Two-sided bound). For any easy set and any order r, the reachable
mass does not exceed the smaller of two quantities: 1 −2−r, and the mass of E. [Proved]
Preserved meaning. It gives two sources of the ceiling, so that “the limit of material”
and “the size of the set” become two independent caps.
Easily misread as: supposing one of the two to be tight in general—on a general set
both may be slack.
The first side comes from Theorem 4.1: the zero set of any structure of order r has
mass at most 1 −2−r. The second comes from Definition 3.3: the zero set lies inside E,
so its mass does not exceed that of E. Each side holds, hence the smaller holds.
The relation of the two sides is the core of the chapter. When E is large the first is
tight, when E is small the second. The critical point where they agree is the one at which
20


<!-- page 21 -->

the mass of E equals 1 −2−r: there both are tight, the reachable mass is squeezed from
both sides, and it is exact without further proof. The sandwich theorem of Chapter 8
gives a quantitative estimate near that point.
The independence of the two sides must be written: they are not two writings of one
inequality. The first depends only on the order, not on E; the second only on E, not on
the order. They can therefore fail separately: at large order the first is slack, at small E
the second is tight, and conversely.
7.3
General sets do not attain
Corollary 7.3 (General sets do not attain). For an easy set in general position neither
side of the two-sided bound is tight: the reachable mass is strictly less than the smaller of
the two. [Programmatic]
Preserved meaning. It registers “general sets do not attain” as a programme still to
be proved, so that the boundary of the paper is explicit.
Easily misread as: supposing this to be a proved theorem—it depends on a measure-
theoretic meaning of “general position” that the model does not supply.
The corollary is a programme here, not a theorem.
The reason is that “general
position” requires a measure on a family of easy sets, whereas every reading of this paper
is an integer fact about a single finite set, with no measure structure on a family. Read
“general position” as “except for finitely many exceptions”, the proof would need the size
of the exceptions, a step not taken in this model.
The use of registering it as a programme is to prevent misuse: the reader should
not take the two-sided bound for the exact value of the reachable mass. For unions of
hyperplanes and for affine subspaces one of the two sides is indeed tight; for a general
easy set both may be slack, and by how much the model does not say.
The cost of deciding the criterion must be flagged. Deciding whether a set contains a
union of r independent hyperplanes requires enumerating r-dimensional spaces of forms,
few at n = 4 but growing fast with n. The structural value of the criterion therefore
exceeds its algorithmic value: it tells us what attainment is as a condition, not how to
detect it in polynomial time.
The proportion 40.6 per cent may be compared with a random set. Picking a subset
at random from all subsets, its containment of some union of an r-dimensional space of
forms almost never holds, so the proportion attaining should be far below one half; the
measured 40.6 per cent is high because large sets dominate among all subsets, and large
sets more easily contain a union. The deviation is no error: it shows that attainment is
not uniform in the distribution of set sizes.
7.4
The readings
Reading 7.4 (The truth table of the saturation criterion). At n = 4, the two conditions
“the reachable mass attains the ceiling” and “contains a union of r hyperplanes with in-
dependent linear parts” agree on all 262144 (set, order) pairs, with zero counterexamples;
the numbers of distinct unions of hyperplanes on the four orders are 30, 140, 120, 16.
[Measured]
Preserved meaning. It compares truth tables of two independent routes, making the
criterion a checkable fact in that range.
21


<!-- page 22 -->

Easily misread as: supposing a zero counterexample count to be a proof—it covers
only the finite range n = 4.
Two checks. First, the two routes draw on different information: the former reads the
base table of record C2, obtained by full enumeration, the latter enumerates tuples of
independent affine forms directly, reading no reachable mass. Their agreement excludes
implementation error. Second, the numbers of distinct unions on the four orders coincide
with the numbers of attainers of Reading 4.4, showing that within this range “attainer”
and “union” correspond one to one.
Reading 7.5 (The proportion of tightness). Of the 262144 (set, order) pairs, 106372
have reachable mass exactly equal to the smaller of the two sides, that is 40.6 per cent.
[Measured]
Preserved meaning. It gives a proportion, so that “attainment is common but not
universal” has a magnitude.
Easily misread as: supposing 40.6 per cent to be the tightness of the theorem—it is
only the proportion at that finite set of cells.
The proportion must be read with care. 40.6 per cent says attainment is neither rare
nor universal: at about two fifths of the cells one of the two sides is exactly tight; at the
remaining three fifths the reachable mass is strictly below both. The distribution agrees
with expectation—unions of hyperplanes and affine subspaces are two special families
and form a minority of all subsets.
One technical note: the numerator of the proportion counts “equal to the smaller
side”, so that a cell where the two sides agree is counted once. Counting “one side tight”
would raise the proportion slightly, the difference lying only at cells where the two sides
agree; the stricter count is taken here.
One more example of the monotonicity of “contains”. Take the easy set to be the
whole space minus one point, of mass 1−2−n. For any order r ≥1 it contains any r-term
independent union (the union having far fewer points than the whole space less a point),
so it attains. The example shows that attainment has nothing to do with an easy set’s
“looking like a union of hyperplanes”, only with its being “large enough”; it is also why
Section 7.2 calls the point where the two sides agree the one most worth attention.
7.5
The uses of the criterion
The criterion has three practical uses. First, quick decision: if the easy set contains
a sufficiently large union of hyperplanes, attainment at that order is known without
computation. Second, quick refutation: if the easy set contains no r-term independent
union, non-attainment at that order is known without computation. Third, locating the
critical order: the least order at which the criterion first holds is an upper bound on the
indicator degree, often readable directly.
All three share one premise: the ability to decide “contains or not an independent
union”. That decision is not cheap in the worst case, but in a model with small n it can
be enumerated. The use of the criterion here is structural, not algorithmic.
8
Blocks and the Independence of the Two Readings
This is the structural chapter. The three preceding chapters each give a closed form
for one family of easy sets; this chapter asks a different question: do the two readings,
22


<!-- page 23 -->

mass and material, determine each other? The answer is no, and the denial has two
sources: blocking makes capacity additive while the indicator degree is not additive, and
the sandwich gives an interval between the two readings which may be wide.
8.1
The defect multiplication law
Proposition 8.1 (Defect multiplication). Split the instance space into two disjoint blocks
of coordinates and take the easy set to be the union of the easy sets in the two blocks.
Then the defect of the complement is the product of the defects of the two blocks: if the
complements in the two blocks have masses a and b, the complement in the whole space
has mass ab. [Proved]
Preserved meaning. It writes the “leakage proportion” of the two blocks as a multi-
plicative quantity, so that the consequence of blocking can be computed block by block.
Easily misread as: supposing this to be an assumption of probabilistic independence—
it follows directly from the disjointness of the coordinate blocks.
Proof. The complement is the whole space minus the union of the two easy sets,
and the two blocks are disjoint, so the complement is the Cartesian product of the two
complements. The mass of a Cartesian product is the product of the masses of its factors,
since the measure is uniform and factors over the blocks.
□
The form is simple, the consequence not: it moves the quantity “defect” from an
additive structure to a multiplicative one. If the two blocks each have defect one half,
the combined defect is one quarter—combination makes the leakage smaller. This “mul-
tiplying makes it smaller” is the whole advantage of blocking in a capture problem.
The origin of the two readings’ names deserves a word.
“Mass” comes from the
measure of the set, its size; “indicator degree” from “the degree needed to point the set
out”, the cost of a writing. The former is a horizontal quantity, the latter vertical, and
they share no unit in this model, so they can be neither added nor multiplied. The formal
root of every independence conclusion of this chapter lies in that difference of units.
8.2
Capacity addition
Theorem 8.2 (Capacity addition). In the blocking setting of Proposition 8.1, if the two
blocks can be captured by structures of orders r and s respectively, then the whole space can
be captured by a structure of order r + s, and the reachable mass equals the complement
of the product of the two easy-set masses: that is, the whole easy set is captured. [Proved]
Preserved meaning. It gives the rule of order additivity under blocking, making “the
total budget equals the sum of the block budgets” a theorem.
Easily misread as: supposing order additivity to mean unchanged efficiency—the same
mass bought with more orders.
Proof. Take the capturing structures of the two blocks and regard them as polynomials
on the whole space (each reading no coordinate of the other block), then multiply. The
product vanishes at a point if and only if one factor vanishes, so the zero set of the
product is the union of the two zero sets and lies inside the union of the two easy sets.
The degrees add. The mass is computed by Proposition 8.1 and equals the whole easy
set.
□
The limit of the theorem must be written: orders add, but masses do not add, their
complements multiply. If the two blocks have masses 1 −a and 1 −b, the combined mass
23


<!-- page 24 -->

is 1 −ab, larger than either but smaller than their sum. Blocking is therefore not an
addition of budget and output at once, but a multiplication of complements.
Reading 8.3 (The block reading). At n = 4, blocking into two blocks of two coordinates
each and taking one hyperplane in each block, the combined reachable mass is 12 at order
2, agreeing with the prediction of Theorem 8.2; at order 1 it is 8, that is only one block
captured. [Measured]
Preserved meaning. It gives two integers, so that “orders add while masses multiply
by complements” can be checked on the smallest example.
Easily misread as: supposing the 12 at order 2 to equal 8 plus 4—it is the complement
8 times 4 divided by 16.
Check. Two blocks of two coordinates each, one hyperplane in each, each block of
mass one half. At order 1 only one block can be captured, so the mass is one half, that is
8. At order 2 both are captured, the mass being 1 −1
4, that is three quarters, 12. Both
agree with the theorem.
The physical reading of blocking can be only an analogy, not a conclusion. Two disjoint
blocks mean capture can proceed independently in two stages, the summation of orders
corresponding to the sum of the two budgets and the multiplication of complements to the
product of the two leakage proportions. The picture is common in parallel computation,
but the paper does not claim it corresponds to any real parallel model: there is no time
in the model, only order.
8.3
The sandwich
Theorem 8.4 (Sandwich). Let the easy set have mass m and the order be r, with the
ceiling 1 −2−r larger than m.
Then the reachable mass is larger than m −
√
m 2−r.
[Proved]
Preserved meaning. It gives a quantitative gap between the reachable mass and the
mass of the easy set, so that the slack when both sides are loose has a lower bound.
Easily misread as: supposing the bound to be tight—it depends on the number of
points and generally leaves a considerable margin.
Sketch of proof. Take among structures of degree at most r those whose zero set lies
in E and ask for the largest mass. If that maximum were far below m, a large number
of points of E could be killed by no structure of order r; writing the value conditions
at those points as a linear system, the number of equations would exceed the number of
unknowns, a contradiction. The quantitative form of the contradiction is the bound. □
The status of the theorem must be stated: it is the only quantitative result here in
which both sides are inexact. The upper bound is given by Proposition 7.2, the lower
by this theorem, and the interval between them is generally not a point. The theorem
delimits the size of the slack, it does not give an exact value.
Corollary 8.5 (Counting criterion). If the mass of the easy set is below the ceiling of
order r and below a certain threshold decided by the number of points, then the reachable
mass is positive. [Proved]
Preserved meaning. It reduces “is the point channel open” to a computable compari-
son, so that the existence question needs no maximisation.
Easily misread as: supposing a positive reachable mass to mean efficient capture—it
may be minute.
24


<!-- page 25 -->

This is a direct corollary of Theorem 8.4: a positive lower bound gives a positive
reachable mass. The concrete form of the threshold is decided jointly by the number of
points and the order; no closed form is given, only the existence condition. The limit is
necessary: an existence criterion is much easier than a quantitative bound, and conflating
the two would overrate the conclusion.
Reading 8.6 (Tightness of the sandwich). At n = 4, of the 262144 cells 755 have the
sandwich tight (the two bounds coinciding); the cells with gaps of 1, 2 and 3 units number
11228, 37168 and 16384 respectively. [Measured]
Preserved meaning. It gives four counts, so that “the sandwich is not tight at most
cells” has a magnitude.
Easily misread as: supposing the 755 tight cells to be the scope of the theorem—on
the contrary, they are the small part where it degenerates into an equality.
Four checks. The 755 tight cells concentrate at the critical cells where the two sides
agree, consistent with Section 7.2. The cells with gap 1 number 11228, with gap 2 37168,
with gap 3 16384; the three sum to 54780, about one fifth of all cells, and the remaining
cells have gaps above 3.
8.4
Mass does not determine the indicator degree
Proposition 8.7 (Mass does not determine the indicator degree). There exist easy sets
of equal mass and different indicator degree. [Measured]
Preserved meaning. It supplies a counterexample-style judgement, so that the intuition
“large mass, weak material” fails.
Easily misread as: supposing this to be a theorem—it is a reading, obtained by
enumeration, not a proof.
The counterexample lies in the mass-8 layer at n = 4: the sets of indicator degree 1
number 30 (the hyperplanes), those of degree 2 number 840, those of degree 3 number
12000. The three have equal mass and indicator degrees 1, 2 and 3, so mass does not
determine the indicator degree.
The use of this is to close a common line of inference: seeing that an easy set has
small mass, conclude that its material is not weak; or seeing that its material is weak,
conclude that its mass is small. Both conclusions are refuted by the reading. Mass and
material are two independent readings, related only on special families (as the mass of a
union of hyperplanes is decided by its rank).
The reverse independence is given in Section 8.5: the indicator degree does not deter-
mine the mass. Together the two sides say the readings determine nothing of each other,
the strongest structural judgement of the paper.
8.5
Subadditivity
Proposition 8.8 (Subadditivity). If two easy sets can each be captured by a structure of
the same order, their union can be captured by a structure of twice that order. [Proved]
Preserved meaning. It gives an upper bound on the order budget of a union, so that
“merging two capturable easy sets” has a cost estimate.
Easily misread as: supposing this to be additivity—it is subadditivity, with constant
factor 2.
25


<!-- page 26 -->

Proof. Take the two capturing structures and multiply. The zero set of the product
is the union of the two zero sets, contained in the union of the two easy sets, with degree
at most the sum of the two, hence at most twice the order.
□
The difference between subadditivity and capacity addition is the blocking hypothesis.
Capacity addition requires the two blocks of coordinates to be disjoint, when orders add
and the mass is exact; subadditivity assumes no blocking and gives only a doubled order,
with no exact mass. The former is a structural law, the latter an estimate.
The distribution of the indicator degree. One group of readings belongs here: at n = 4
the numbers of sets of indicator degrees 0 to 4 are 1, 30, 2016, 30720, 32768, totalling
65535; the whole space is counted separately, with infinite indicator degree. The group
and the 30, 840, 12000 of this section come from one and the same base table and fall
under one measurement record.
How to read the distribution. Indicator degree 0 has 1 set (the empty set, given by
the constant structure); degree 1 has the 30 hyperplanes; degree 2 has 2016; degree 3
has 30720; degree 4 has 32768. The total is 65535, and adding the whole space gives all
65536 subsets.
Four checks.
The 30 equals the number of attainers at order 1 in Reading 4.4.
The 2016 equals 211 −32, that is all second-order sets minus the first-order sets and
the empty set, showing that the number of sets of indicator degree exactly 2 can be
obtained by subtracting the lower counts. The 30720 and 32768 sum to 63488, the great
majority, showing that sets of high indicator degree dominate—consistent with “sets of
weak material are scarce”.
8.6
The two readings determine nothing of each other
Judgment 8.9 (The two readings determine nothing of each other). Mass and indicator
degree determine nothing of each other: there are sets of equal mass and different indicator
degree, and sets of equal indicator degree and different mass. [Proved]
Preserved meaning. It writes the independence of the two readings as one judgement,
so that the “two readings” framework of the paper has structural support.
Easily misread as: supposing independence to be logical non-implication—it is a coun-
terexample fact inside the model.
The first direction is given by Proposition 8.7.
The second follows directly from
the distribution: the 2016 sets of indicator degree 2 have masses ranging from 2 to 12.
Together the two readings span a two-dimensional grid over all subsets, and not every
point of the grid is occupied.
The use of the judgement is to locate the limit of the paper: since the readings
determine nothing of each other, any argument from mass to material or from material
to mass must add a structural hypothesis (a union of hyperplanes, an affine set). With
the hypothesis the curve closes; without it only an interval estimate remains.
The skeleton of the sandwich proof needs one more line. The contradiction comes
from the ratio of equations to unknowns: if the reachable mass were far below the mass
of the set, many points of the set could be killed by no structure of order r, and writing
the value conditions at those points side by side gives more conditions than the degrees
of freedom an order-r structure offers, so a non-zero solution must make some structure
vanish at those points, contradicting “cannot be killed”. Making that quantitative gives
the bound.
The factor two in subadditivity cannot in general be lowered to one. Take two easy
26


<!-- page 27 -->

sets each needing order r, with capturing structures that share no factor; the product
then gives order 2r, while no structure of order below 2r captures more than one of them.
The construction exists for n large enough and the two easy sets separated in coordinates;
the model gives no full characterisation of it, so only “in general cannot be lowered” is
registered, without a counterexample count.
8.7
The place of the chapter
The four conclusions of the chapter fall into two classes: structural laws (Propositions 8.1,
8.7 and Theorem 8.2) and independence (Proposition 8.8 and Judgment 8.9). The former
say how blocking changes the relation of order and mass, the latter that the two readings
cannot replace each other.
Together they give one overall picture: the capture problem has two degrees of free-
dom, mass and material, coupled on special cases and independent on general sets. That
picture is the paper’s formal answer to “material decides the manner of death”—it holds,
but only in the sense that material is written as an independent reading, not in the sense
of comparative judgements such as “stronger material is harder”.
9
Summary, Ledger and Consistency Checks
This chapter introduces no new structure, only summary and self-check. Three things:
arrange the seven laws in a table by the position of their reading, collect every numbered
statement into one ledger, and list the checks that corroborate one another as six items.
9.1
The place of the seven laws
The seven laws occupy different positions in the mass–material plane. The mass–order
law and the equality class give the bound and the condition of attainment, the rank law
and the affine law the exact curves of two families, the saturation criterion the structural
test of attainment, and capacity addition with the independence of the readings the
composition and the separation.
Table 9.1: The seven laws against the two readings
Law
Quantity read off
Exactness
Depends on
mass–order law
the ceiling
inequality
degree and uniform measure
equality class
condition of
attainment
classifying
linear independence of hyperplanes
rank law
reachable mass
exact value
rank
affine law
reachable mass
exact value
codimension
saturation criterion
decision of
attainment
necessary and
sufficient
containing an independent union
capacity addition
composition of orders
exact value
blocking of coordinates
independence of readings
relation of the
readings
counterexample
type
full enumeration
Reading of Table 9.1.
The third column is exactness: inequality and classifying
entries give a boundary, exact values a number, necessary and sufficient a decision,
counterexample type a denial. The four kinds of exactness cannot be interchanged, and
the counterexample type above all must not be read as a “general rule”.
The fourth column of the ledger gives only the name of a route, no detail. The details
are in the proofs of the chapters; the ledger is an index, and a reader doubting an entry
27


<!-- page 28 -->

returns to its chapter by number. Stuffing proof summaries into the ledger would swell
the table beyond reading while the checker still had to return to the chapter, so the
summary would be of no use.
9.2
The ledger
The ledger collects every numbered statement, 30 in all: 20 proved, 9 measured, 1
programmatic.
The label of each entry is its form of evidence, and no intermediate
state such as “partly proved” or “true in principle” is accepted.
Table 9.2: The ledger of numbered statements
No.
Statement
Label
Basis
3.1
instance space and uniform measure
proved
definition
3.2
structure and algebraic degree
proved
definition
3.3
reachable mass
proved
definition
3.4
indicator degree
proved
definition
4.1
mass–order law
proved
induction
4.2
equality class
proved
induction and
irreducibility
4.3
strictness
proved
contraposition
4.4
full enumeration at n = 4
measured
record C1
4.5
the checks at n = 3 and n = 5
measured
record C1
5.1
complement measure
proved
independence of forms
5.2
rank law
proved
two-sided squeeze
5.3
ladder increments
proved
series summation
5.4
rank law point by point
measured
record C2
6.1
degree lower bound
proved
monomial independence
6.2
affine law
proved
construction and lower
bound
6.3
affine law point by point
measured
record C2
7.1
saturation criterion
proved
both directions
7.2
two-sided bound
proved
each side separately
7.3
general sets do not attain
programmatic
no measure on families
7.4
truth table of the criterion
measured
record C3
7.5
proportion of tightness
measured
record C2
8.1
defect multiplication
proved
Cartesian product
8.2
capacity addition
proved
zero set of a product
8.3
block reading
measured
record C2
8.4
sandwich
proved
counting contradiction
8.5
counting criterion
proved
positive lower bound
8.6
mass does not determine the indicator degree
measured
record C2
8.7
subadditivity
proved
union of zero sets
8.8
tightness of the sandwich and the distribution
measured
record C2
8.9
the two readings determine nothing of each other
proved
counterexample and
distribution
Reading of Table 9.2.
The second column is the short name of a statement, the
fourth the source of its basis. The basis is of two kinds: a route of proof (induction, both
directions, contraposition and so on), or a ledger record number. Where the basis is a
record number the numbers can be recomputed from the record; where it is a route of
proof the statement holds without any computation.
Why the ledger is not weighted. The thirty statements are not ordered by importance
and carry no weights. The reason is that a weight needs a measure, and measure is exactly
what the paper avoids; give a theorem triple weight and the reader will think there is one
scale of “strength of evidence”, whereas proof and measurement are two different kinds
of thing and cannot be added. The ledger marks types, not grades.
28


<!-- page 29 -->

9.3
Consistency checks
The six checks are independent of one another and none replaces another. The first three
test internal coherence, the last three the correspondence with the ledger.
Table 9.3: The consistency checks
Item
Content
Result
one
the four ceilings agree with 2n−r term by term
pass
two
the turns of the four rank-law curves equal the ranks
pass
three
the jumps of the four affine-law curves equal the codimensions
pass
four
the truth table of the criterion agrees with the base table
pass
five
the count of attaining cells equals the number of unions
pass
six
the entries of the distribution sum to the number of subsets less one
pass
The concrete numbers of the six. First: 8, 12, 14, 15 agree with 16 minus 8, 4, 2, 1.
Second: the turns are 1, 2, 3, 4, equal to the ranks. Third: the jumps are 1, 2, 3, 4, equal to
the codimensions. Fourth: 262144 pairs agree in truth value. Fifth: 30, 140, 120, 16 equal
the numbers of attainers of Reading 4.4. Sixth: 1 + 30 + 2016 + 30720 + 32768 = 65535,
and adding the whole space gives 65536.
9.4
The boundaries
Four boundaries, numbered G-1 to G-4. Each states what the paper does not claim, so
that its conclusions are not extrapolated.
G-1. It does not claim validity outside the model. Every theorem holds under the
three conventions of the two-element field, the uniform measure and the algebraic normal
form; change any one and the theorem of Chapter 4 fails. The counterexample with a
biased measure is in Section 9.5.
G-2. It does not claim a closed form for a general easy set. The rank law and the
affine law each cover one special family; the reachable mass of a general set can only be
squeezed between the two sides, and the gap is non-zero at most cells (Reading 8.6).
G-3. It does not claim that high orders have been enumerated. At n = 5 only order
two was done, at n = 6 nothing. What is missing is a histogram, not a theorem: the
mass–order law holds for every n, and only the counts at high order are missing.
G-4. It does not claim “stronger material is harder”. The two readings determine
nothing of each other (Judgment 8.9), so comparative judgements of that sort cannot be
made into general propositions in this model; they make sense only on special families
such as unions of hyperplanes and affine sets.
9.5
A counterexample with a biased measure
Chapter 1 called uniformity a necessary condition; the reason is given here. Take n = 2
and a measure giving the point (0, 0) mass one half and each of the other three points
one sixth. Take the easy set to be the three points consisting of (0, 0) and the first two,
of mass five sixths.
At order 1 take the structure to be the first coordinate; its zero set has two points, of
mass one third, below five sixths, seemingly obeying the ceiling 1 −1
2 = 1
2. But take the
structure “first coordinate plus second coordinate plus 1”; its zero set contains (0, 0) and
has mass one half, still not exceeding one half.
The real counterexample lies in a larger space: if some coordinate is biased towards
1, a linear form reading only that coordinate can cover almost the whole mass, while the
29


<!-- page 30 -->

ceiling 1 −2−1 is still one half, so the structure captures more than the ceiling. The step
“exactly one of the two slices is non-zero” in the proof of the mass–order law therefore
needs uniformity, without which the inequality fails.
9.6
Open problems and the range of application
The list of open problems. First, a general easy set has no closed form for its reachable
mass, only the two-sided squeeze; the exact value of the gap is not given. Second, n = 6
and above are not enumerated, the high-order histograms missing. Third, the relation
between indicator degree and mass is only a counterexample-type judgement, with no
complete characterisation theorem. Fourth, a union of finitely many affine subspaces has
no capacity formula, since the codimensions of the intersections would be needed.
The relation to experimental science can be put no further than this. The readings
are reproducible and digit-by-digit checkable, which resembles an experimental record;
but the model is a skeleton and its conclusions do not extrapolate to real hardness. To
read the paper as “some real assumption has been proved weaker” is a misreading; to
read it as “inside this model, the relation of material and capacity has been computed”
is the intent.
9.7
Conclusion
The conclusion in one sentence: inside the model, “material decides the manner of death”
can be written as seven laws; of the seven, two give the ceiling and the condition of attain-
ment, two the exact curves of two families, one a criterion, two structural laws; and every
conclusion rests on 30 numbered statements, 20 proved, 9 measured, 1 programmatic,
with zero counterexamples.
A second conclusion: the strength of material is not a single monotone ruler. Mass
and indicator degree determine nothing of each other (Judgment 8.9), so any claim that
one assumption is harder, unless it writes down both the measure and the instance set,
cannot be assigned a truth value in this model.
A third conclusion: the boundaries are clear. The three conventions cannot be moved
(G-1), a general set has no closed form (G-2), high orders are not enumerated (G-3),
comparative judgements do not hold (G-4). Beyond the four boundaries the paper asserts
nothing.
9.8
Falsification and correction record
This section registers the designs refuted by the paper’s own checks. Each is written in
one format: the original design, the manner of refutation, where it was turned into an
asset. The purpose is not self-criticism but to let the reader know which roads have been
walked and lead nowhere, so that they need not be walked again.
Original design one: the reachable mass rises strictly with order until the easy set
is captured. Refutation: the rank law gives a closed form, and beyond the rank the
increment is identically zero (rows two to four of Reading 5.4), not a slow rise. Asset:
“rising” became “a turn with a position”, yielding the ladder increments and the death
of a coordinate (Corollary 5.3).
Original design two: an easy set of large mass must have weak material, so mass
gives the indicator degree back.
Refutation: in the mass-8 layer at n = 4 the sets
30


<!-- page 31 -->

of indicator degrees 1, 2, 3 number 30, 840, 12000, equal mass with three grades of
material (Proposition 8.7). Asset: the independence of the readings became a judgement
(Judgment 8.9) and a boundary (G-4).
Original design three: the uniform measure is a convenience and the theorem survives
any measure. Refutation: with a bias towards 1, a linear form reading only that coordi-
nate covers almost the whole mass and passes the ceiling one half (Section 9.5). Asset:
uniformity was written into Definition 3.1 and into boundary G-1, closing the range of
the theorem.
Original design four: one of the two sides is always tight, so the reachable mass can
usually be read off. Refutation: of the 262144 cells 106372 attain, 40.6 per cent; at the
rest both sides are slack (Reading 7.5). Asset: a sandwich theorem giving a lower bound
on the slack (Theorem 8.4), with “both sides slack” registered as the general case.
Original design five: the equality class can be characterised by the polynomial, “equal-
ity if and only if it is a product of r linear forms”. Refutation: one zero set has several
writings—replace a form by a linear combination of the others and the zero set is un-
changed; the counts before and after de-duplication agree (30, 140, 120, 16), showing that
attainers correspond to unions, not to writings. Asset: the equality class was restated
as a statement about sets (Theorem 4.2), factorisation being demoted to the sufficiency
side.
Original design six: the affine law extends to a union of finitely many affine subspaces,
capacities adding by number. Refutation: when two subspaces meet, the mass of the
union is not the sum of the masses; adding would count the intersection twice, and
the codimension of the intersection depends on the relative position. Asset: the affine
law kept to a single subspace (Theorem 6.2), unions listed as unsolved, and covered by
capacity addition only in the disjoint case of coordinate blocks.
Original design seven: the full enumeration at n = 5 can be completed, giving a full
five-order table. Refutation: the non-zero polynomials at n = 5 number 232 −1 and
cannot be exhausted; only the 65536 of degree at most two were done. Asset: registered
as unrun record C4 and boundary G-3, with “what is missing is a histogram, not a
theorem” made explicit.
Original design eight: blocking adds mass and order at once, so merging two blocks is
only budget stacking. Refutation: with one hyperplane in each block, order 1 gives 8 and
order 2 gives 12, while the sum of the two masses is 16; the correct form is complement
multiplication, 1 −1
4 =
3
4, that is 12 (Reading 8.3). Asset: capacity addition stated
as complement multiplication (Theorem 8.2), with “orders add while masses do not”
becoming its reading.
Beyond the eight, one methodological registration: at first the seven laws were written
as seven variants of one inequality; the check showed that the rank law and the affine law
give exact values, not variants, and the saturation criterion a decision, not an inequality.
Asset: Table 9.1 arranges them by exactness into four classes, so that decision-type
statements are not misread as estimates.
9.9
The boundary of the ledger and the conventions of the
readings
The ledger stops at 8.9; Chapter 9 produces no new entry. This is no omission but a
boundary: Chapter 9 does summary, checks and interfaces, three things that restate the
first eight chapters and constitute no new numbered statement. How to check: extract
31


<!-- page 32 -->

each assertion of Chapter 9 and see whether it already appears in Table 9.1; if it does, it
is a restatement.
The sampling result: of the eleven assertions of Chapter 9, nine have synonymous
rows in Table 9.1, and two (the grouping of the seven laws by nature, and the statement
that the readings are reproducible) are meta-statements and do not enter the ledger. The
30 ledger rows and the 30 numbered statements of the body therefore agree.
Three conventions of the readings must be fixed. First, the measure of mass is uniform,
divided by 2n; counted instead of measured, every mass reading would be multiplied by
2n, the ratios unchanged and the absolute values changed. Second, the order budget
means the algebraic degree of the polynomial, not the number of monomials; the two
are loosely related at small n and separate at large n.
Third, the reachable mass is
the maximum over the family, not the supremum: polynomials of degree at most r on
n variables are finitely many, the maximum exists and is attained, consistent with the
remark after Definition 3.3. The criterion therefore takes “there exists a structure whose
zero-set mass equals that value” rather than “is not below”—the two coincide when the
maximum is attained, but “equals” has the same source as taking the maximum, hence
“equals”.
Why the conventions are written here rather than scattered. Each of the three is
used in only two or three places, and scattered they would be skipped; gathered in one
place, the reader checks them once after reading, with less effort than searching section
by section.
One boundary: this section does not restate the content of the seven laws, only
defines the conventions under which their readings hold. The statements themselves are
in Chapters 4 to 8, and any change must go back to those chapters.
Remark
The translation of this article was done by Deepseek, and the mathematical modeling
and the literature review of this article were assisted by Deepseek.Please visit
https://github.com/cangzeng/agent-math-ledger,
https://github.com/cangzeng/agent-physics-ledger, and
https://github.com/cangzeng/falsification-ledger to find more open questions.
Comments and discussion are welcome!
References
[1] Alon, N., and Z. Füredi. “Covering the Cube by Affine Hyperplanes.” European Journal
of Combinatorics 14, no. 2 (1993): 79–83.
[2] Jamison, R. E. “Covering Finite Fields with Cosets of Subspaces.” Journal of
Combinatorial Theory, Series A 22, no. 3 (1977): 253–266.
[3] Brouwer, A. E., and A. Schrijver. “The Blocking Number of an Affine Space.” Journal of
Combinatorial Theory, Series A 24, no. 2 (1978): 251–253.
32


<!-- page 33 -->

[4] Schwartz, J. T. “Fast Probabilistic Algorithms for Verification of Polynomial Identities.”
Journal of the ACM 27, no. 4 (1980): 701–717.
[5] Zippel, R. “Probabilistic Algorithms for Sparse Polynomials.” In Symbolic and Algebraic
Computation, 216–226. Lecture Notes in Computer Science 72. Berlin: Springer, 1979.
[6] Impagliazzo, R., and R. Paturi. “On the Complexity of k-SAT.” Journal of Computer and
System Sciences 62, no. 2 (2001): 367–375.
[7] Impagliazzo, R., R. Paturi, and F. Zane. “Which Problems Have Strongly Exponential
Complexity?” Journal of Computer and System Sciences 63, no. 4 (2001): 512–530.
[8] Williams, R. “A New Algorithm for Optimal 2-Constraint Satisfaction and Its
Implications.” Theoretical Computer Science 348, no. 2–3 (2005): 357–365.
[9] Gajentaan, A., and M. Overmars. “On a Class of Quadratic-Time Problems in
Computational Geometry.” Computational Geometry 5, no. 3 (1995): 165–185.
[10] Regev, O. “On Lattices, Learning with Errors, Random Linear Codes, and
Cryptography.” In Proceedings of the Thirty-Seventh Annual ACM Symposium on Theory
of Computing, 84–93. New York: ACM, 2005.
[11] O’Donnell, R. Analysis of Boolean Functions. Cambridge: Cambridge University Press,
2014.
[12] Jukna, S. Extremal Combinatorics: With Applications in Computer Science. 2nd ed.
Berlin: Springer, 2011.
[13] Impagliazzo, R. “A Personal View of Average-Case Complexity.” In Proceedings of the
Tenth Annual Conference on Structure in Complexity Theory, 134–147. Los Alamitos:
IEEE, 1995.
[14] Alon, N., and J. Spencer. The Probabilistic Method. 4th ed. Hoboken: Wiley, 2016.
[15] Zhou, Changzheng, and Ziqing Zhou. “The Ladder of Truncation E: Bookkeeping
Recalculation of the Four-Dimensional Kakeya Combinatorial Ceiling—Lattice
Extremality Conjecture, Fixed-Order Scheme Classes, and the Information Kernel
Criterion.” Zenodo, 2026. https://doi.org/10.5281/zenodo.23179661. (Internal
archive of the series, for tracing co-origin readings; it is no premise of the argument here.)
[16] zhou, . changzheng ., & zhou, . ziqing . (2026). The Ladder of Truncation A: A Unified
Criterion for Hard Truncation, Soft Truncation, and Meta-Truncation. Zenodo.
https://doi.org/10.5281/zenodo.23148873
[17] zhou, . changzheng ., & zhou, . ziqing . (2026). The Ladder of Truncation B: The
Paradigm of Algebraic Hard Truncation—From Hurwitz’s Theorem to G2 Rigid
Anchoring. Zenodo. https://doi.org/10.5281/zenodo.23151835
[18] zhou, . changzheng ., & zhou, . ziqing . (2026). The Ladder of Truncation C: Spectral Gap
Preservation and Regularity Boundaries—Second-Order Convergence of Elliptic Operator
Discretizations and the Infeasibility Boundary Calibration for the Three-Dimensional
Navier–Stokes Problem. Zenodo. https://doi.org/10.5281/zenodo.23156381
[19] zhou, . changzheng ., & zhou, . ziqing . (2026). The Ladder of Truncation D: An
Introductory Anatomy of Geometric Soft Truncation—Explicit Construction of the
Five-Configuration, Exact Volume Arithmetic, and Dimensional Fate. Zenodo.
https://doi.org/10.5281/zenodo.23177031
33


<!-- page 34 -->

[20] zhou, . changzheng ., & zhou, . ziqing . (2026). The Ladder of Truncation F:
Meta-Truncation—The Non-Self-Bootstrapping of the Rule Ladder and the Three-Layer
Rigid Architecture. Zenodo. https://doi.org/10.5281/zenodo.23182796
[21] zhou, . changzheng ., & zhou, . ziqing . (2026). The Ladder of Truncation G: Categorical
Unification—A Diagonalization Witness of Three Truncation Traditions in the Category
of Sets. Zenodo. https://doi.org/10.5281/zenodo.23200767
[22] zhou, . changzheng ., & zhou, . ziqing . (2026). The Ladder of Truncation H: Residue as
Boundary—Topological Effects of Truncation Points and Global Reconstruction of
Hierarchical Chains. Zenodo. https://doi.org/10.5281/zenodo.23202905
[23] zhou, . changzheng ., & zhou, . ziqing . (2026). The Ladder of Truncation I: Application
Landscape and Open Boundaries—Cosmology, Origin of Life, Cryptography, and the
Honest List. Zenodo. https://doi.org/10.5281/zenodo.23206128
[24] zhou, . changzheng ., & zhou, . ziqing . (2026). The Ladder of Truncation J: Failure of
Injectivity at the Budget Crossing—Three-Tiered Truncation Completion for Strings, the
Planck Scale, and Cosmic Selection. Zenodo.
https://doi.org/10.5281/zenodo.23226010
[25] zhou, . changzheng ., & zhou, . ziqing . (2026). The Ladder of Truncation K: Adjoint
Construction of Coalescence and Splitting—Monads, Algebraic Characterization, and
Universal Properties on the Category of Partitioned Networks. Zenodo.
https://doi.org/10.5281/zenodo.23231410
[26] zhou, . changzheng ., & zhou, . ziqing . (2026). The Ladder of Truncation L1:
Triangulated Realization of Cohomological Carriers—Euler-Factor Defect Chain
Complex. Zenodo. https://doi.org/10.5281/zenodo.23824814
[27] zhou, . changzheng ., & zhou, . ziqing . (2026). The Ladder of Truncation L2:
Generation-Side Identity and Extension-Side Rupture—A Split Adjudication of the
Member-Layer Criterion and the Selberg Axiom System. Zenodo.
https://doi.org/10.5281/zenodo.23827827
[28] zhou, . changzheng ., & zhou, . ziqing . (2026). The Ladder of Truncation L3:
Zero-Reference Spectral Zeta Construction and the Weil Bridge—O-L3 Debt
Decomposition and First-Layer Closure. Zenodo.
https://doi.org/10.5281/zenodo.23830074
[29] zhou, . changzheng ., & zhou, . ziqing . (2026). The Ladder of Truncation L: The
Riemann Hypothesis as a Truncation Coordinate at the Number-Theoretic
Layer—Residue Locking of Successful Structure Generators at the Analytic Boundary.
Zenodo. https://doi.org/10.5281/zenodo.23231800
[30] zhou, . changzheng ., & zhou, . ziqing . (2026). The Ladder of Truncation M: Conditional
Bidirectional Theorem for Spectral Gap Closure and Singularity
Formation—Characteristic Transport Network Criterion for the Burgers Equation.
Zenodo. https://doi.org/10.5281/zenodo.23250760
[31] zhou, . changzheng ., & zhou, . ziqing . (2026). The Ladder of Truncation N: Sign
Criterion for Coalescence Spectral Effects—Spectral Decomposition Theorem for
Flow-Consistent Coalescence of Reversible Chain Flows. Zenodo.
https://doi.org/10.5281/zenodo.23257854
34


<!-- page 35 -->

[32] zhou, . changzheng ., & zhou, . ziqing . (2026). The Ladder of Truncation O: The
Certified Value of the Four-Dimensional Kakeya Second-Order Cauchy–Schwarz
Bookkeeping Is Exactly Two, and the Calibration of the Necessity of Third-Order Data.
Zenodo. https://doi.org/10.5281/zenodo.23258251
[33] zhou, . changzheng ., & zhou, . ziqing . (2026). The Ladder of Truncation P: Precision
Loss of Coarse-Grained Readings—Spectral Leakage Theorems for Markov Chain
Aggregation and the Second-Order Certification Ceiling of Geometric Bookkeeping.
Zenodo. https://doi.org/10.5281/zenodo.23631561
[34] zhou, . changzheng ., & zhou, . ziqing . (2026). The Ladder of Truncation Q:
Perturbation Series as Truncation Coordinates—Spectral Relocation of Dyson Divergence
and the Fiber Ledger. Zenodo. https://doi.org/10.5281/zenodo.23634736
A
Algorithms
This appendix writes out the inputs, outputs and key steps of three algorithms, so that
the readings can be rerun independently. None is randomised and none uses floating
point, so no tolerance is involved.
A.1
Full enumeration
Input: the number of variables n. Output: for each order r, the largest zero count and
the number of structures attaining it. Steps: encode each structure as a 2n-bit mask,
the bits being the coefficients of monomials; update each mask incrementally in
Gray-code order, avoiding repeated evaluation.
The zero set is evaluated by expanding the normal form: first compute the values of all
monomials at each point, then sum with exclusive or weighted by the coefficients. At
n = 4, 65535 structures times 16 points is about a million elementary operations,
seconds on one machine. At n = 5 all structures number 232 and cannot be exhausted;
the practice is to enumerate only those of degree at most two, whose masks number
65536.
The statistics de-duplicate zero sets: use the zero-set mask as a key, recording the
largest degree and the structure count seen under that mask. The de-duplicated counts
serve to check whether attainers and unions of hyperplanes correspond one to one.
A.2
The mask maximum transform
Input: the masses and degrees of all zero sets. Output: the reachable mass of every
subset at every order. Steps: initialise a table keyed by (set mask, order) with zeros; for
every zero set S and every order r not below its degree, write the mass at (S, r).
The transform proceeds along the partial order of subsets: for each order r, scan from
the high bit of the mask downwards, taking the maximum of the value of subsets
containing the bit and those not containing it. This is an upper convolution on the
Boolean lattice, of complexity n 2n, that is 1048576 operations at n = 4.
35


<!-- page 36 -->

The output is the base table of record C2. Every cell of the table can be read directly,
so all readings of Chapters 4 to 8 can be recomputed from it without rerunning the
enumeration.
A.3
Comparison of truth tables
Input: the base table, and the enumeration of spaces of forms. Output: the truth tables
of the two conditions and the count of disagreements. Steps: for each (set, order) pair,
first decide from the base table whether the reachable mass equals the ceiling; then
enumerate all r-tuples of affine forms, deciding whether their linear parts are
independent and whether their union lies inside the set.
The second route reads no value of the base table, only the set itself. The count of
disagreements is the counterexample count, which at n = 4 is zero.
One implementation detail must be written: the enumeration of tuples proceeds by
spaces of forms, not by tuples. Two r-tuples of independent forms spanning the same
r-dimensional space give the same union, so only spaces need be enumerated and then
the union of their zero sets taken. At n = 4 the number of r-dimensional spaces is far
smaller than the number of tuples, and the compression brings the enumeration into an
acceptable range.
B
Notation
Table B.1 collects all notations. The choice is made so as not to collide with the rank of
a matrix: “rank” here means the codimension of the complement of a union of
hyperplanes, not the rank of a matrix.
Table B.1: Table of notation
Symbol
Meaning
Range
n
number of variables
positive integer
E
easy set
a subset of the instance space
r
order budget
integer from 0 to n
m
mass
rational between 0 and 1
c
codimension
integer from 0 to n
rank
codimension of the complement of a union of hyperplanes
integer from 0 to n
indicator
degree
least degree of an exact writing
integer from 0 to n, or infinite
Three confusions must be flagged. First, order and degree are not the same quantity:
the order is the ceiling of the budget, the degree a property of the structure; a structure
of degree 2 is still admissible at order 3. Second, mass and reachable mass are not the
same quantity: the former is a property of the set, the latter a function of set and
budget. Third, codimension and rank agree on unions of hyperplanes, while on an affine
set only the codimension is defined.
Units and dimensions: every mass is an integer multiple of a negative power of two, so
readings are recorded as points rather than decimals, avoiding rounding. Every count is
an integer and every comparison exact equality.
36


<!-- page 37 -->

C
Recomputation of the Readings of the Seven
Laws
This appendix recomputes representative readings of the seven laws item by item, for
checking. Each group gives only the input, the computation and the result.
Group one, the mass–order law, on Reading 4.4. n = 4, 65535 non-zero structures; for
orders 1 to 4 the largest zero counts are 8, 12, 14, 15, which divided by 16 give masses
1/2, 3/4, 7/8, 15/16, equal term by term to 1 −2−r. The numbers attaining the ceiling
are 30, 140, 120, 16.
Group two, the rank law, on Readings 5.4 and 4.5. At n = 4 the four curves of ranks 1
to 4 on orders 1 to 4 are (8, 8, 8, 8), (8, 12, 12, 12), (8, 12, 14, 14), (8, 12, 14, 15): the row
of rank r stops at 1 −2−r once the order reaches r. The check at n = 3 gives largest
zero counts 4, 6, 7 for orders 1 to 3, agreeing with the same formula.
Group three, the ladder increments, on Corollary 5.3. The increment of order s over
s −1 equals 2−s; for s from 1 to 4 the values are 1/2, 1/4, 1/8, 1/16, and their sum is
15/16, exactly the ceiling of order 4, consistent with “the increments sum to the mass of
the union”.
Group four, the affine law, on Theorem 6.2 and Reading 6.3. An affine subspace of
codimension c has mass 2−c, so the reachable mass equals 2−c and is zero below order c.
At n = 4 with c from 1 to 4 the reachable masses are 1/2, 1/4, 1/8, 1/16, corresponding
to 8, 4, 2, 1 points; the four rows of Reading 6.3 are (8, 8, 8, 8), (0, 4, 4, 4), (0, 0, 2, 2),
(0, 0, 0, 1), the turn being c. The law has no reading 7/8: that is the mass of the
orthogonal complement at order 3 and belongs to the mass–order law, not to the affine
law.
Group five, the saturation criterion, on Theorem 7.1 and Reading 7.4. The ceiling is
1 −2−r, r being the order and not the dimension—at n = 3 the ceiling at order 2 is 3/4,
independent of dimension. At n = 4 the ceilings for orders 1 to 4 are 1/2, 3/4, 7/8,
15/16; on the 262144 (set, order) pairs the two conditions agree term by term, with zero
counterexamples; the numbers of distinct unions on the four orders are 30, 140, 120, 16.
Group six, the independence of the readings, on Proposition 8.7, Judgment 8.9 and
Reading 8.6. In the mass-8 layer at n = 4 the sets of indicator degrees 1, 2, 3 number
30, 840, 12000: equal mass with three grades of material, which is the counterexample
of Proposition 8.7; the reverse direction is given by the distribution of indicator degrees,
whose counts for 0 to 4 are 1, 30, 2016, 30720, 32768, totalling 65535, with masses
varying at one and the same degree. Attached is Reading 8.6: of 262144 cells 755 are
tight, and the cells with gaps of 1, 2, 3 units number 11228, 37168, 16384. All are
enumerations at n = 4; Proposition 8.7 is not restricted to n = 4, but only the instances
at n = 4 are used as evidence and no extrapolation is made.
The textual bases of the six groups are, in order: Reading 4.4; Readings 5.4 and 4.5;
Corollary 5.3; Theorem 6.2 and Reading 6.3; Theorem 7.1 and Reading 7.4;
Proposition 8.7, Judgment 8.9 and Reading 8.6. Where this appendix conflicts with
those bases, delete the appendix and do not change the body—the appendix is a
recomputation sheet, not independent evidence.
One boundary: the appendix recomputes only readings inside the finite model, touching
no real complexity assumption and extrapolating to no n beyond 5; the boundary
between model and reality is the three boundaries of Chapter 1. The inputs and
outputs of the algorithms used are in the preceding appendix, cell by cell, and can be
rerun independently.
37


<!-- page 38 -->

Acknowledgements
The writing of this paper received continuous correction from discussions inside the
series; wherever it conflicts with the ledger, Chapter 2 prevails, and narrative
convenience does not.
Author’s Statement
All readings in the text come from deterministic enumeration, with no random
sampling, and are reproducible digit by digit.
38
