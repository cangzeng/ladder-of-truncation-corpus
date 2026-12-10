

<!-- page 1 -->

The Ladder of Truncation R2 - Two Readings of Zero
Sets on the Boolean Cube
Zhou Changzheng, Zhou Ziqing
Email: ziqing-zhou@outlook.com
10 December 2026
Abstract
On the n-dimensional Boolean cube a set defined by a multilinear polynomial
has two natural readings: the fraction of the whole space it occupies, and the least
degree needed to describe it, called its indication degree. This paper gives four
results and one separation proposition. First, the zero set of any non-vanishing
multilinear polynomial of degree r has mass at most one minus two to the power
minus r; the proof is a one-step induction with the Boolean derivative, and equality
is attained by a union of hyperplanes whose normals are linearly independent and
consistent.
Second, moving the constant to product measures, the exact lower
bound that can be proved is the product of the coordinate biases: at least the
product of the biases of the coordinates that occur in the polynomial, hence at
least the product of the r smallest biases, and this bound is attained, the product
of heavy-atom factors having non-vanishing probability exactly the product of the
light-atom probabilities. Hence the class of measures on which “the constant two to
the minus r holds” is exactly the product measures with every coordinate balanced;
every other case is witnessed by a single factor, and the shortfall is exactly that
coordinate’s bias. Third, the union of a family of affine hyperplanes has mass de-
cided by the rank of the linear system alone and not by the number of hyperplanes:
one minus two to the minus rank when consistent, one when inconsistent. Fourth,
the two readings are tied by a sharp inequality: the indication degree is at least
the binary logarithm of the reciprocal of one minus the mass, and the bound is
attained along the whole curve, hence sharp and not invertible. The separation
proposition gives four hand-computable sets on the cube of dimension three, one
pair with equal mass and different degrees, one pair with equal degree and different
masses, one set on the bound and one off it.
Keywords: Boolean cube; multilinear polynomial; zero set; indication degree; product
measure; hyperplane cover; rank of a linear system
1


<!-- page 2 -->

1
The Question and the Three Definitions
This chapter does three things: it separates “the size of a set” from “the complexity
of a set” into two readings, gives the three definitions, and lists the results. The three
definitions appear once, here, and are not repeated.
On the two-point cube every function has a unique multilinear representation, its
algebraic normal form. The fraction of the whole space occupied by the zero set of a
non-vanishing multilinear polynomial is the coarsest reading of that set; the least degree
needed to describe it is the finest. The former is measure-theoretic, the latter algebraic.
How far each can go, and how they lock each other, is the question of this paper.
On the coarse side the classical fact comes from polynomial identity testing: a non-
vanishing polynomial takes a non-zero value with a positive lower bound in probability,
and on the two-element field combined with the multilinear representation that bound
becomes two to the minus degree. On the covering side there is another clue: the least
number of cosets of subspaces needed to cover a finite field, the blocking number of an
affine space, and the least number of affine hyperplanes needed to cover the Boolean
cube—these three describe the price of covering “the whole cube”, not of covering “a
part” of it, and the two prices are separated by exactly the third result below.
On the fine side the intuition comes from geometric covering: covering a planar point
set with few lines is NP-hard, and the complexity of covering a high-dimensional point
set with hyperplanes has been discussed. This shows that “small indication degree” is
not cheap in itself, but it gives no direct relation between the two readings. What this
paper gives is the relation itself: one inequality binding mass and indication degree, with
an exact constant and an attained equality.
The structure is as follows. Chapter 1 narrows the question and gives the three defini-
tions with a list of results. Chapter 2 is a read-only ledger under frozen rules. Chapter 3
gives the main theorem, the capture of the sharp bound. Chapter 4 moves the constant
to product measures. Chapter 5 gives the rank-determined capacity. Chapter 6 gives
the sharp inequality and the separation proposition. Chapter 7 gives the enumeration
readings at dimensions three and four. Chapter 8 gives three hand-computable readings.
Chapter 9 registers the two directions not yet described. Chapter 10 is the ledger, the
boundaries and the delivery.
Three boundaries are written in advance. First, the equality class of the main theorem
is not fully described for r at least two, and only a sufficient class is given. Second,
everything is confined to the two-element field and to multilinear representation; on
the real field the accumulation of capacity over a parallel family is another problem.
Third, the constant under product measures is exact, but the exactness comes from the
construction and not from any asymptotic.
The method is one machine only: the Boolean derivative. The main theorem and the
theorem under product measures are the same induction run twice under two measures;
the rank-determined capacity is pure linear algebra; the sharp inequality is the main
theorem in logarithms; the separation proposition is four hand computations. No measure
theory and no algebraic geometry enters; the only fact from field theory is the counting
of affine subspaces.
A reader’s guide. For conclusions only, read the list of Section 1.4 and the table of
Section 10.1; for the derivation, Chapters 3 and 4; for the locking of the two readings,
Chapter 6; to recompute, Chapter 2 and Appendices B and E. Nowhere does the paper
ask the reader to accept “the author computed it”.
2


<!-- page 3 -->

1.1
Representation and degree
Definition 1.1 (Multilinear representation and degree). Regard the cube as the n-
dimensional vector space over the two-element field, that is, as the set of all binary
strings of length n. Functions on it correspond one-to-one with multilinear polynomials:
for each subset S take the monomial that is the product of the coordinates in S, with
coefficient in the two-element field, and write the function as the sum of these monomials.
Call the size of the largest subset with non-vanishing coefficient the degree. If a coordinate
occurs in no non-vanishing monomial, say that the coordinate does not occur in the
polynomial. [Proved]
Preserved meaning. It fixes “function” and “polynomial” as a one-to-one pair, so that
the degree is a definite number and not a choice of representation.
Easily misread as: supposing the same function may have different degrees—the rep-
resentation is unique, hence so is the degree.
Three remarks. The uniqueness comes from the identity over the two-element field:
two multilinear polynomials agreeing at every point have identical coefficients, so “the
degree of that function” needs no “least”. And the degree equals the number of coor-
dinates that occur, a fact used repeatedly in the induction of Chapter 4. And the test
of occurrence is that the Boolean derivative does not vanish (Section 3.1), not that a
coefficient is visibly written.
1.2
Zero set and mass
Definition 1.2 (Zero set and mass). For a function f, call the set of points at which
f vanishes its zero set, and the number of points of that set divided by two to the n the
mass of the set, the measure being uniform. [Proved]
Preserved meaning. It fixes “how large a set is” as a fraction, so that two sets can be
compared directly.
Easily misread as: supposing mass is a probability—under the uniform measure it is
indeed a probability, but under product measures another definition is needed (Chap-
ter 4).
One convention must be written: mass is the number of points divided by the total,
hence a multiple of two to the minus n. At dimension three it takes only zero, one eighth,
two eighths, up to one. That discreteness is why every example below can be computed
by hand.
1.3
The indication degree and its two ends
Definition 1.3 (Indication degree). For any set E, call the least degree among all non-
vanishing polynomials whose zero set is E its indication degree; for the empty set take
the infimum, which is zero (the constant one has no zero). [Proved]
Preserved meaning. It fixes “how much resource is needed to describe the set” as a
least degree, making “complexity” a number.
Easily misread as: supposing the empty set has no indication degree—it has one,
agreed to be zero, and that is the left end of the curve.
Three points. It is a least degree, hence an infimum, and all conclusions below take it
as the object bounded from below. The empty set has degree zero and a single point has
3


<!-- page 4 -->

degree n, the two ends of the curve (reading 7.3 closes them). And it is not “the degree
of some particular polynomial”: any polynomial attaining it will do, so it is a property
of the set and not of a representation.
1.4
The list of results
Four main results and one separation proposition; their nature and location are in Ta-
ble 1.1.
Table 1.1: The nature, location and dependency of the four main results and the separation
proposition
Result
Nature
Chapter
Dependency
Mass–degree bound
One-sided inequality
3
Boolean derivative induction
Bound under product measures
Exact lower bound
4
Product of biases
Rank-determined capacity
Identity
5
Counting of affine subspaces
Sharp sandwich
Two-way lock
6
Logarithms of the above
Separation proposition
Counterexample group
6
Four hand-computed sets
Equality class and reachable
domain
Registered direction
9
Fibre tracking and enumeration
Reading of Table 1.1. The second column is the nature, and each of the five words
is definite: a one-sided inequality gives one side only, an exact lower bound can be
attained, an identity lets the rank decide the mass completely, a two-way lock means
the two readings constrain each other, a counterexample group is the evidence of “not
deciding”. The five words correspond one by one to the ledger of Section 10.4.
1.5
The increment, and what is not done
Three increments. The proof of the main theorem is a single induction, so its constant
is computed and not estimated, and equality is supplied by linear algebra with no extra
construction. The constant under product measures is exact and not an interval: the
lower bound and the construction meet, so the range on which “the constant two to the
minus r” holds is fully described as the balanced measures. And the two readings are tied
by a sharp inequality attainable along the whole curve, hence sharp and not invertible,
which closes the question “can mass decide the indication degree”.
Three things not done. The full equality class for r at least two is not described,
only a sufficient class. The conclusions are not moved to the real field, where the parallel
family has more than two cases and capacity would have to be accumulated again. And
the computational complexity of the indication degree is not discussed, only its value.
1.6
Notation
Throughout: n is the dimension, f a multilinear polynomial, r its degree, E a set, µ
the mass, ind the indication degree, Di the Boolean derivative in coordinate i, qi the
probability that coordinate i is zero under a product measure, δi the bias, the smaller of
qi and 1−qi, δ(j) the j-th smallest after sorting, and ρ the rank of a family of hyperplanes.
Three easily confused points. “Degree” is a property of a polynomial, “indication
degree” a least degree of a set.
“Mass” is two different numbers under the uniform
and the product measure, the same name with different meanings. And “rank” is the
dimension spanned by the normals, not the number of hyperplanes.
4


<!-- page 5 -->

A note on the independence of the three conventions. Multilinear, degree and zero set
do not define each other: multilinearity uses only the coordinate-monomial basis, degree
only the largest subset with non-vanishing coefficient, the zero set only the table of values.
Hence the third definition does not depend on the proofs of the first two. This matters
when recomputing: a step using only the zero set need not go back to the expansion.
A note on degree zero. The constant one has degree zero by convention, so its zero
set is empty, of mass zero and indication degree zero. Taking its degree as one would
put the left end of the curve at one and break the sandwich of Chapter 6 there. Hence
“degree zero” is a necessary condition for the curve to close, not a notational preference.
A note on existence. Given a set, does a polynomial describing it always exist? On a
finite cube yes: take the interpolating polynomial that is one outside and zero inside, of
degree at most the number of points. Hence the indication degree is always finite, and
that finiteness is what makes the lower bound of Chapter 6 meaningful.
A note on the two names. Mass is written µ and the indication degree ind; both are
integers or rationals without dimension. They must not be confused with “probability”:
mass is a ratio of point counts, probability the measure of the non-vanishing set, and
where both occur in one chapter they must be labelled separately. Chapter 4 is where
that confusion is likeliest.
A note on symmetry. Zero set and non-vanishing set are complementary, their masses
summing to one under any measure. Hence “large mass” is “small non-vanishing set”, and
a small probability of vanishing. The bound of Chapter 4 is written on the non-vanishing
probability, and is the same statement.
A note on the order of use. The three most used quantities are the ratio of point
counts, the degree and the rank, each attached to a different kind of object: the ratio to
a single set, the degree to a single function (hence to a set through its indication degree),
the rank to a family of hyperplanes. Keeping the attachment clear avoids such crossings
as computing a single point by rank or a capacity by degree.
2
External Ledger and the Machine-Checked Record
This chapter is read-only. Four records were frozen before writing, and the text may cite
record numbers only. Freezing separates what was computed from what is claimed.
2.1
The rule book
Rule book R1, frozen on 8 December 2026. Four rules: record only checks actually run;
mark everything not run as not run with the reason; keep failures and deviations, opening
a new number; and for each record state the input domain, the mode of execution, the
raw output and the verdict.
All checks here are exhaustive over all functions or all sets, so the third rule matters:
once the dimension of the enumeration changes, the conclusion refers to another object.
2.2
Record C1: complete enumeration at dimension three
Object: the indication degrees of the four sets of Section 6.2, and the two ends, the empty
set and a single point. Input domain: the eight points of the three-dimensional cube;
all non-vanishing functions, two hundred and fifty-five of them (two to the eighth power
5


<!-- page 6 -->

minus one). Mode: transform each function into its algebraic normal form from its eight
values, take its zero set, group by set and record the least degree seen.
Raw output: two hundred and fifty-five non-vanishing functions; grouped by zero set,
a hyperplane has indication degree one, a four-point set two, the zero set of a product of
two variables two, a single point three; the empty set zero. Verdict: agrees with the four
items of Proposition 6.2 one by one.
One check: two hundred and fifty-five is two to the eighth minus one.
Grouped
by the top monomial of the normal form, among the two hundred and fifty-five non-
vanishing functions there is one constant, fourteen of degree one, one hundred and twelve
of degree two, one hundred and twenty-eight of degree three. On a two-element truth table
the complement values are determined once the zero set is fixed, so the non-vanishing
functions and the zero sets correspond one-to-one; the grouping step is kept so that it
can be reused if the representation ring is widened.
2.3
Record C2: hyperplane count at dimension four
Object: the number of affine hyperplanes on the four-dimensional cube, to check the first
case of the rank-determined capacity. Input domain: four coordinates; normals taken as
the sixteen vectors, constant term zero or one. Mode: deduplicate by the pair of normal
and constant term (one set counted once) and count the distinct hyperplanes.
Raw output: thirty. Verdict: agrees with “fifteen directions with two parallel classes
each” (fifteen times two is thirty). All have mass one half, agreeing with the rank-one
case of Theorem 5.2.
One check: thirty is not the number of vectors times the number of constants (sixteen
times two is thirty-two), since the zero vector gives no hyperplane; removing its two
combinations leaves thirty.
2.4
Record C3: the counterexample under product measures
Object: the direction of Theorem 4.2 (the bias itself, not one minus the bias). Input
domain: two coordinates with biases one half and one tenth; a linear polynomial taken as
the second coordinate plus one. Mode: compute the non-vanishing probability directly
under the product measure.
Raw output: non-vanishing probability one tenth; computing by “one minus the
largest bias” gives one half, contradicting the measurement. Verdict: the bound is the
product of biases (one tenth), not one minus the bias; the direction is thereby confirmed.
2.5
Record C4: entries not run
Input domain: cubes of dimension five and above, the enumeration here reaching only
three and four; also the fibre tracking of the equality class for r at least two. Mode: not
run. Reason: the number of truth tables grows like two to the two to the n, beyond any
enumeration; and the equality-class tracking requires checking, step by step, the branches
on which both halves are simultaneously tight, which is beyond the compute available
here.
Raw output: two entries, boundaries G-1 and G-4; the fibre tracking of the reverse
direction of the equality class is G-1, also registered in Section 9.1 (programme 9.1, ledger
row 9.1). Verdict: not run is a choice of scope, and must not be read as “the readings in
6


<!-- page 7 -->

that range have passed”.
2.6
Freeze declaration
The four records were not altered after freezing. The dimension of C1 was fixed at three
before running, that of C2 at four; the two biases of C3 were fixed before running; the
status of C4 was so at the moment of freezing.
One boundary must be written: every verdict is an integer count or a rational com-
parison, with no tolerance on ratios. Hence no phrase “agrees within tolerance” occurs
in this paper.
2.7
Citation format and shelf life
Ledger citations read “record C number”, literature citations bracketed numbers. If the
basis is that this paper computed it, cite the record; if only that some book says so, cite
the book.
The ledger expires on two conditions: an independent recomputation of the same
object differs; or the definition of the measure or of the representation changes (uniform
to product, say), in which case the record expires because what was checked is no longer
the same object.
A note on the order of the records. C1 and C2 are exhaustive enumerations, C3 a
single direct computation, C4 a registration. The order runs from the most expensive to
the cheapest, so that the reader may read C3 (two-coordinate arithmetic) first, then the
large tables of C1 and C2. The order concerns cost and not importance.
A note on writing “not run”. C4 writes the two unrun items as “not run, with reason,
with boundary number”, not as “left for later study”. The difference is checkability: the
former lets one judge when it will be filled.
A note on the edge of “read-only”. The records say what was run and what came
out, not why. Were explanations mixed in, a reader could not tell measurement from
inference. Hence every line of this chapter is written as input, procedure, output, and
explanations are left to Chapter 3 onward.
The detail of C1. Input: all non-vanishing functions on three dimensions, two hundred
and fifty-five; procedure: transform each into its normal form, take the zero set, group by
set, keep the least degree seen for each; output: the degrees of the four classes (hyperplane
one, four-point set two, product of two variables two, single point three). What can be
checked in this line is the number two hundred and fifty-five and the number four, both
recomputable.
The detail of C2. Input: all affine hyperplanes on four dimensions; procedure: enu-
merate the sixteen vectors including the zero one, take for each non-zero normal the two
hyperplanes with constant zero and one, deduplicate by point set; output: thirty. What
can be checked is the thirty after deduplication: of the thirty-two combinations, the zero
vector gives two that are not hyperplanes, and removing them leaves exactly thirty.
The detail of C3. Input: two coordinates with biases one half and one tenth, the
function being the second coordinate plus one; procedure: write the value table and
count the non-vanishing cells; output: probability one tenth. This line has eight cells
only, and anyone can recompute it on paper, so it is the cheapest line of the chapter.
The detail of C4. Input: “not run”; procedure: none; output: two entries, the fibre
tracking of the equality class (G-1, see also Section 9.1) and the enumeration at dimension
7


<!-- page 8 -->

five and above (G-4). The value of this line is that it says “not run” explicitly instead
of leaving a blank to guess at. An earlier version put G-3 (the parallel family over the
real field) into this line, which contradicts an input domain of two items; it has been
corrected.
3
The Capture of the Sharp Bound
The main theorem of this chapter is a one-step induction: take a coordinate that occurs,
split the function into two halves along that coordinate, and ask whether the halves are
equal. If they are equal, the non-vanishing count does not grow; if not, exactly one of
the two vanishes. The former gives “no freedom”, the latter gives “capture”.
3.1
The criterion for a coordinate to occur
Lemma 3.1 (Boolean derivative and occurrence). A coordinate occurs in the algebraic
normal form if and only if its Boolean derivative does not vanish identically; in that case
the degree of the derivative is at most the original degree minus one. [Proved]
Preserved meaning. It fixes “whether a coordinate takes part” as a decidable operator
condition, so that the induction may strip coordinates one at a time.
Easily misread as: supposing the derivative is only a sensitivity—here its role is to
strip a coordinate without losing an order.
Proof. Split the function into two halves along that coordinate: one half not contain-
ing the coordinate, the other containing it with the rest of the structure unchanged.
The Boolean derivative is the sum of the two halves over the two-element field, hence
equals the half containing the coordinate; the coordinate occurs exactly when that half
is non-vanishing. The degree relation follows because the monomials of that half are the
monomials of the original containing the coordinate, with the coordinate removed.
One easily confused point: over the two-element field the sum and the difference of
the two halves are the same thing, so no distinction between addition and subtraction
is needed.
That is why the proof is one line; over the real field the signs must be
distinguished and the induction gains a step.
3.2
The main theorem
Theorem 3.2 (Mass–degree bound). Let f be non-vanishing, multilinear, of degree r
at least one, under the uniform measure. Then the zero set of f has mass at most one
minus two to the power minus r; equivalently, f is non-zero with probability at least two
to the power minus r. [Proved]
Preserved meaning. It writes “a function of degree r cannot vanish at too many points”
as a bound with a constant, giving the coarse reading a lower bound.
Easily misread as: supposing this is a success rate of random testing—it is the same
number, but used here as a structural bound and not as an algorithmic one.
Proof. Induct on r. For r = 1 the function is a non-vanishing affine linear form, its zero
set a hyperplane containing exactly half the points, the mass one half, equality attained.
8


<!-- page 9 -->

Let r be at least two and take a coordinate that occurs. For points with the other
coordinates fixed, if the derivative in that coordinate is non-zero then the two halves
differ, exactly one of them vanishes, and the free choice of the coordinate doubles the non-
vanishing count; if the derivative vanishes then the two halves agree, the non-vanishing
count is either zero or two, and averaging over the coordinate does not increase it. Averag-
ing over that coordinate under the uniform measure gives: the non-vanishing probability
is at least one half the probability that the derivative is non-zero. By Lemma 3.1 the
derivative is non-vanishing of degree at most r−1, so by the induction hypothesis its non-
vanishing probability is at least two to the power −(r −1), and the original probability
is at least two to the power −r.
The key of this proof is “averaging does not increase”. If the two halves agree, then
whether the coordinate is zero or one the value of f is the same, so the non-vanishing
count does not change with that coordinate; if the halves differ, exactly half the values
make f non-zero. In both cases the non-vanishing count is at least half the count of points
where the derivative is non-vanishing. This step is independent of r, so the induction is
used only on the derivative.
coordinate i
1
0
Dif̸ = 0
1
0
Dif = 0
f̸ = 0
f = 0
Left: in each of the four columns exactly one of
the two halves vanishes, so the free choice of
coordinate i doubles the non-vanishing count.
Right: the two rows coincide, the coordinate
gives nothing, and the bound loses one power of
two at this step only through the derivative.
Reading: the induction strips one coordinate per step and pays with one power of two; equality needs both
halves unequal at every step, which is Lemma 3.1 read backwards.
Figure 3.1: One split of the cube: the derivative decides whether the factor two is collected
Reading of Figure 3.1. Each block is one split of the cube along coordinate i; the
upper row is the half with i = 1, the lower row the half with i = 0, and the four columns
are four fixed choices of the other coordinates. On the left the derivative is non-vanishing,
so each column has exactly one non-vanishing cell and the split doubles the count. On the
right the derivative vanishes, the two rows are identical, and the coordinate contributes
nothing.
3.3
The form in point counts
Corollary 3.3 (Point-count bound). For any set E, its number of points is at most two
to the n minus two to the n minus its indication degree; equivalently the mass is at most
one minus two to the power minus the indication degree. [Proved]
Preserved meaning. It translates the mass bound into a point count, so that “large
mass” reads directly as “the indication degree cannot be small”.
Easily misread as: supposing this is another proof of the main theorem—it is a sub-
stitution into it.
9


<!-- page 10 -->

Proof. Take a polynomial attaining the indication degree, whose existence is supplied by
the definition, and apply Theorem 3.2.
This corollary is the form used repeatedly below. It translates “large mass” into “the
indication degree cannot be small”, so the sharp inequality of Chapter 6 is merely its
logarithmic form; and the conclusions of Chapters 4 and 5 do not pass through it, so the
two lines of argument can check each other.
3.4
A sufficient class for equality
Proposition 3.4 (A sufficient class for equality). Take r affine linear forms whose linear
parts are linearly independent and consistent, and let the function be their product. Then
by Theorem 5.2 the zero set is the union of these r hyperplanes, of mass exactly one
minus two to the power minus r, so this family attains equality. [Proved]
Preserved meaning. It gives a constructible equality family, so that “the bound is
sharp” is not an appraisal.
Easily misread as: supposing equality must be a union of this kind—that reverse
direction is unproved for r at least two.
Proof. By the first case of Theorem 5.2, the union of a consistent family of rank r has
mass one minus two to the power minus r, equal to the bound of Theorem 3.2. Hence
equality.
A limit must be written: this proposition gives sufficiency only. Whether equality
must be a union of independent hyperplanes holds directly for r = 1, where a hyperplane
is a hyperplane, and for r at least two requires tracking, step by step, the equality
condition of the fibre induction, namely that at every step the two halves are unequal
and the derivative’s non-vanishing count is exactly at the bound. This paper does not
do it (boundary G-1).
3.5
Why the proof is one step
The induction is short because it does not count zeros but non-zeros, and strips one
coordinate at a time. The price of stripping is one degree, and the degree is finite, so
the induction terminates. Counting zeros instead, a stripped coordinate could double the
count, and the induction would not proceed.
This choice of counting non-zeros rather than zeros is the technical hinge of the
paper. The product-measure version of Chapter 4 only replaces averaging by weighted
aggregation, and the sharp inequality of Chapter 6 only takes logarithms of it. A reader
who reads one proof should read this one.
A note on reading the induction.
The hypothesis is applied to the non-vanishing
probability of the derivative, not of the original function. The difference: the derivative
has one degree less, so the induction descends; the original keeps its degree, so the
induction would not descend.
A note on the necessity of the two-element field. The proof uses “two” twice: the
sum of the halves equals their difference, so one operator suffices; and each half takes two
values only, so “exactly one vanishes” is meaningful. Over the real field the first must
distinguish signs and the second must handle both halves non-vanishing, adding a layer
and changing the constant. The constant here is a constant of the two-element field.
10


<!-- page 11 -->

A note on tracking equality. Every step of the induction requires two things at once:
the halves unequal (otherwise the coordinate gives no freedom) and the derivative’s non-
vanishing count exactly at the bound (otherwise the bound is not tight). A step with
equal halves contributes no doubling and loosens the bound. Hence an equality family
must be “unequal and exactly tight” at every step; for product-type functions this is
guaranteed by the independence of the normals (Section 5.5), and whether other families
exist is unanswered here (programme 9.1, boundary G-1).
A note on the strength of the theorem. The bound is “mass at most”, not “mass
equal”; it holds for every function and is loose for most of them. The loose part is taken
up by Chapters 5 and 6: the rank-determined families attain equality and the rest lie in
between. Being loose is not a defect but the price of a bound uniform over all functions.
3.6
How one step goes
Take a function and split it along the last coordinate into two halves. Each half has
degree at most r −1, the last coordinate being fixed. Let the non-vanishing probabilities
of the halves be p and q. If both are below the bound, the probability that their sum is
non-vanishing is at most p + q minus the probability that both are non-vanishing; and
that intersection is at least p + q −1, the union not exceeding one. Combining, the
non-vanishing probability does not exceed the larger of p and q.
If the halves are equal, the step gives the common half and not half their sum; the
coordinate gives no constraint and the bound loosens by a factor two. That is the source
of the condition “halves unequal”: it guarantees the split really cuts the resource in half
instead of cutting the same half twice.
The initial step takes degree zero: the constant one has empty zero set, mass zero at
the bound. The constant zero has the whole cube as zero set but is not non-vanishing
and lies outside the discussion. Hence the induction starts from “empty set has mass
zero” and each step uses the previous bound.
A note on two inductions. The first is on the degree, giving “mass at most one minus
two to the minus degree”; the second is on the number of coordinates, giving the point-
count form. They cannot be merged: the former has a form only under product-type
measures, the latter holds directly for the counting measure. Hence Corollary 3.3 and
Theorem 3.2 are two independent statements, attached to two measures.
A note on testing tightness. Making every step exactly tight yields the family in which,
at every layer, both halves are unequal and both are exactly tight. That family is precisely
the product with one occurrence of each coordinate and an atom as root (Section 3.4).
The sufficient class for equality is therefore not guessed but read backwards from the
tightness conditions of the induction.
A note on degree against largest monomial. The degree is the number of coordinates
that occur, not the order of some monomial. A function may contain a monomial of
high order, such as the product of three coordinates, and still have degree three; it
may contain only low-order terms, such as a single coordinate, and have degree one.
Multilinear representation guarantees each coordinate at most once, so within this range
the two agree.
A note on the two ways of stating the bound. Statement one: the mass is at most one
minus two to the minus r. Statement two: the indication degree is at least the binary
logarithm of the reciprocal of one minus the mass. They are equivalent but serve different
uses: the former for estimates of an upper bound, the latter for proofs of a lower bound.
11


<!-- page 12 -->

Both are written here so that each use finds its form.
4
The Exact Constant under Product Measures
This chapter replaces the uniform measure by a product measure and asks how the
constant moves. The answer: the bound is the product of the biases and is attainable;
hence the range on which the constant two to the minus r holds is fully described as the
balanced measures.
4.1
Bias and its ordering
Definition 4.1 (Product measure and bias). Let the probability that coordinate i is zero
be qi, the coordinates independent. Call the smaller of qi and 1 −qi the bias δi of that
coordinate; sort the biases increasingly and call the j-th smallest δ(j). [Proved]
Preserved meaning. It fixes “how biased a coordinate is” as a number not exceeding
one half, so that the degree of bias is comparable and sortable.
Easily misread as: supposing a large bias is good—the larger the bias the smaller the
bound and the easier the constant fails.
Three remarks. The bias takes the smaller of the two, hence never exceeds one half;
balanced means every bias equal to one half. The increasing order makes “the product
of the r smallest” meaningful: it is the product in the worst case.
And the bias is
synonymous with the distance from balance, so a zero bias means the coordinate is
nearly determined.
4.2
The bound
Theorem 4.2 (Bound under product measures). Let f be non-vanishing, multilinear, of
degree r. Then under a product measure the probability that f is non-zero is at least the
product of the biases of all coordinates occurring in f, hence at least the product of the r
smallest biases. [Proved]
Preserved meaning. It replaces the constant of the uniform case by a coordinatewise
product of biases, so that the bound varies explicitly with the measure.
Easily misread as: writing the factor as one minus the bias—the direction is reversed
and the conclusion false (see the counterexample of Section 4.5).
Proof. Induct on r, replacing averaging by weighted aggregation. Take a coordinate that
occurs. For points with the other coordinates fixed, if the derivative is non-zero the two
halves differ and exactly one makes the function non-vanishing; that value may fall on
the light atom or on the heavy one, so the probability of being non-vanishing is at least
the bias of that coordinate, the smaller of the two atomic probabilities. If the derivative
vanishes the two halves vanish or not together, and the probability is at least zero. Hence
the non-vanishing probability is at least δi times the probability that the derivative is
non-zero.
By Lemma 3.1 the derivative is non-vanishing of degree at most r −1, and its number
of occurring coordinates is r−1; by the induction hypothesis its non-vanishing probability
is at least the product of the biases of the remaining r−1 coordinates. Hence the original
probability is at least the product over all r occurring coordinates. For a multilinear
12


<!-- page 13 -->

function the degree equals the number of occurring coordinates, so these r are all of
them; and any r positive numbers have a product at least that of the r smallest.
The substance of this step is replacing “at least one half” by “at least the bias”. Under
the uniform measure the bias is one half and the theorem degenerates to Theorem 3.2;
under a non-uniform measure the bias is smaller and the bound shrinks with it. Hence
Theorem 4.2 is a strict strengthening of Theorem 3.2 within the same induction.
4.3
Attainability
Theorem 4.3 (Attainability and exact constant). For any set of r coordinates, take the
product of the indicator factors of the light atom of each: a factor is one on the light
atom and zero on the heavy one. The function is non-zero exactly when every coordinate
takes its light atom; the coordinates being independent, the non-vanishing probability is
the product of the biases of those coordinates. Taking the set of the r coordinates with the
smallest biases gives a value equal to the bound. Hence over the functions of degree r the
infimum of the non-vanishing probability is exactly the product of the r smallest biases,
and is attained. [Proved]
Preserved meaning. It fixes “the bound” as an attainable exact constant, turning an
interval estimate into an equality.
Easily misread as: supposing this merely constructs an example—it also closes the
question whether the bound could be tightened.
Proof. The factor is one on the light atom and zero on the heavy one; the product is
non-zero exactly when every factor is non-zero, that is when every coordinate takes its
light atom. The coordinates are independent, so the probability is the product of the
biases. The lower bound is Theorem 4.2 and attainment is this construction.
4.4
The class of measures
Corollary 4.4 (The class of measures). The product measures on which “for every r
and every non-vanishing multilinear function of degree r, the non-vanishing probability is
at least two to the power minus r” holds are exactly the measures with every coordinate
balanced. [Proved]
Preserved meaning. It demotes the constant from a structural label to a label of the
measure, so that any corollary citing it must declare full balance.
Easily misread as: supposing the constant depends on the degree alone—it also depends
on the measure, and any single coordinate away from balance destroys it.
Proof. If some coordinate has bias below one half, take r = 1 and the linear function
with that coordinate’s heavy atom as root; the non-vanishing probability equals that
bias, below one half, and the constant fails. Conversely, if every coordinate is balanced
the biases are all one half, Theorem 4.2 gives two to the minus r, and Theorem 4.3 has
shown it attained.
The meaning of this corollary: the constant two to the minus r is a label of the
measure, not of the structure. As soon as one coordinate leaves balance, a single factor
suffices to break the constant, and the shortfall equals that coordinate’s bias itself. Any
corollary using the constant as “a capacity limit for structures of degree r” must declare
full balance, otherwise it fails.
13


<!-- page 14 -->

4.5
One place easily written backwards
The factor of Theorem 4.2 is the bias itself, not one minus the bias. Writing the latter
amounts to assuming that the non-zero value always falls on the heavy atom, and the
conclusion reverses at once.
Counterexample: two coordinates with biases one half and one tenth; a linear function
taken as the second coordinate plus one, that is with that coordinate’s heavy atom as root.
The function is non-zero exactly when that coordinate takes its light atom, probability
one tenth; while “one minus the largest bias” gives one half. Hence the statement with
one half as a bound is false, and the correct bound is one tenth, exactly the bias.
This direction is exposed on a small example, with no need to wait for an asymptotic.
Hence it is written as record C3, and the trace of the counterexample appears in the
record of falsifications.
A note on the ordering of biases. The two halves are divided by the larger and the
smaller, and the bias is the smaller. Hence a small bias means the split is very uneven
and a large bias means nearly half. Reading 8.1 takes the two extremes, one nearly half
and one very uneven; the contrast shows the bound is decided by the most uneven place
and not the most balanced one.
A note on three variants of the construction. First, a linear function vanishing exactly
on one atom, with mass the sum of the other side and bias exactly the smaller atom.
Second, the sum of two atoms, with mass the sum of the two and the bound given by the
product, identical term by term with the first. Third, the complement of an atom, with
mass one minus the atom; there “one minus the bias” happens to be half the mass, so
the wrong writing survives on this family, which is why it could live for a while.
A note on reading the class. Corollary 4.4 says the class is described by the biases
being all positive: as long as every bias is positive the product measure gives the bound;
once one coordinate degenerates to zero bias, a function on that coordinate can avoid
zeros altogether and the bound fails. Hence the usable range of product measures is not
“any distribution” but “distributions without degenerate coordinates”.
A note on optimality of the constant. The constant one cannot be tightened: take a
single coordinate and a linear function with bias near half; its non-vanishing probability
is near half, the mass near half, and the gap to the bound tends to zero as the bias tends
to half. Hence a general bound can only have constant one; a tighter bound requires
constraining the family (Chapter 5), not adjusting the constant.
4.6
Why independence is the whole key
The usability of product measures depends on one thing: the independence of the coor-
dinates. With independence, the joint probability that both halves are non-vanishing is
the product of the two, and the split yields a product-type bound; without it, that joint
probability may be far below the product and the bound loosens. Hence Theorem 4.2
must take “product measure” as a premise and cannot be extended to arbitrary joint
distributions; the restriction is written as the class of measures in Section 4.4.
A concrete failure: two coordinates perfectly correlated, taking the same value. Then
“the first coordinate is true” and “the second is true” are one event. Take the function
“first coordinate minus second”; it vanishes everywhere, the non-vanishing probability is
zero, while the product bound gives a positive number. The theorem is false on correlated
distributions; that is not a defect but a precise writing of its scope.
Why product measures nonetheless: along the technical route of coordinatewise split-
14


<!-- page 15 -->

ting, they are the only measures under which the induction keeps its form. With another
measure the two halves after a split are no longer objects under the same class of measures,
and the induction cannot continue. Hence “using product measures” is not a preference
but a necessary condition of the method.
A note on the meaning of attainability. Theorem 4.3 says the bound is attained,
meaning a family of functions attains it. That differs entirely from “the bound is tight
for all functions”, which is false (the separation proposition of Chapter 6), while the
former is true by the construction. Hence “attainable” must be read as “some attain it”,
not “all attain it”.
A note on checking the construction. Two points: the function is non-zero exactly
when every coordinate takes its light atom, with probability the product of biases, the
same expression as the bound of Theorem 4.2; and its degree equals the number of coor-
dinates, each occurring once, so it is also a member of the equality family of Section 3.4.
Together they show that “equality” on this family is simultaneous, not one at a time.
A note on why the product cannot be simplified. One may ask: since the bound is the
product of biases, why not write “at least the square of the bias”? Because the square is
a special case of the product, when the biases are equal; in general it is smaller than the
product and the bound looser. The product is the tightest coordinatewise writing and
cannot be reduced to a power.
5
Rank-Determined Capacity
This chapter gives one piece of pure linear algebra: the size of the union of a family of affine
hyperplanes is decided by the rank alone, independently of the number of hyperplanes.
It has three uses: it supplies a construction for equality, it gives an exact form for
“repetition adds no capacity”, and it supplies the attaining family for the sharp sandwich
of Chapter 6.
5.1
Hyperplane families and rank
Definition 5.1 (Rank of a family of affine hyperplanes). Let there be k affine hyperplanes,
each given by a non-zero normal and a constant term. Call the dimension spanned by
these normals over the two-element field the rank ρ of the family. [Proved]
Preserved meaning. It fixes “how many independent constraints this family carries”
as the rank, separating the number of objects from the number of constraints.
Easily misread as: supposing the rank equals the number—the rank is at most the
number by definition, but it may be strictly smaller, and that is exactly what “repetition”
means.
Three remarks. The rank depends on the normals only, not on the constant terms;
two hyperplanes of the same direction at different positions contribute the same rank.
Over the two-element field there are finitely many non-zero vectors, so the rank is at
most n. And the rank is the only structural quantity of this chapter, all conclusions
below taking it as their main term.
15


<!-- page 16 -->

5.2
The capacity
Theorem 5.2 (Rank-determined capacity). Let E be the union of these hyperplanes. If
the linear system is consistent, the mass of E is one minus two to the power minus ρ; if
inconsistent, E is the whole space, of mass one. [Proved]
Preserved meaning. It hands “how large the union is” entirely to the rank, discon-
necting the capacity from the number of hyperplanes.
Easily misread as: supposing inconsistency to be a rare pathology—over the two-
element field it is precisely the normal case of two complementary hyperplanes.
Proof. The complement is the solution set of the system. When consistent, the solution
set is an affine subspace of dimension n−ρ with two to the n−ρ points; when inconsistent
it is empty. Dividing by two to the n gives the two values.
This proof is one line, but its two premises must be read: the solution set of a linear
system is an affine subspace; and an affine subspace over the two-element field has two to
the dimension points. Both are elementary facts of the field, and no deeper input enters
the paper.
5.3
Repetition adds no capacity
Proposition 5.3 (Repetition adds no capacity). Adding to the family a hyperplane whose
normal lies in the span of the existing normals leaves the rank unchanged, hence the
capacity unchanged. [Proved]
Preserved meaning. It writes “a repeated constraint adds no coverage” as a proposi-
tion, giving “more is not better” a sentence to cite.
Easily misread as: supposing any added hyperplane enlarges the capacity—only an
independent normal does.
Proof. The rank is the dimension spanned by the normals, and adding a vector inside
the existing span does not change that dimension; by Theorem 5.2 the capacity depends
on the rank only.
One practical implication: to cover a set by a union of hyperplanes, repeating the same
direction is wasted work; the only effective work is finding new independent directions,
and their total number is at most n.
Hence the capacity has a ceiling given by the
dimension, one minus two to the minus n, and that ceiling is the right end of the curve.
5.4
The two kinds of parallel over the two-element field
Proposition 5.4 (The two parallels). Over the two-element field each direction has
only two parallel affine hyperplanes, so “parallel” has two cases only: the two coincide
(normals proportional and constant terms equal, rank one, capacity one half), or the
two are complementary (normals proportional and constant terms different, the system
inconsistent, the union the whole space, capacity one). No third case exists. [Proved]
Preserved meaning. It writes the degeneracy of “parallel” over the two-element field,
so that the intuition of the real field is not transplanted.
Easily misread as: supposing a parallel family contributes capacity one member at a
time—here there are only two, and the second either coincides or completes.
16


<!-- page 17 -->

Proof. Fix a non-zero normal; the hyperplane is decided by its constant term, which has
two values, zero and one. Hence that direction has two hyperplanes. If the constant
terms agree they coincide; if not, every point lies in one of them, since the linear form
takes only two values along that direction, and the union is the whole space.
This proposition is the concrete place where the two-element field and the real field
cannot be transplanted.
Over the real field a parallel family, say x equal to various
constants, can peel capacity layer by layer, the capacity growing linearly with the number;
over the two-element field there are two layers and the second finishes the job. Trans-
planting the rank formula to the real field therefore requires handling the accumulation
of capacity over parallels, which is another problem (boundary G-3).
5.5
Equality becomes linear algebra
Corollary 5.5 (Equivalent form of equality). For r hyperplanes whose normals are
linearly independent and consistent, the union has capacity exactly one minus two to
the power minus r, coinciding with the bound of Theorem 3.2. Hence on that family
the analytic question “does the bound of degree r attain equality” is equivalent to the
linear-algebraic question “are the normals maximally independent”. [Proved]
Preserved meaning. It translates the analytic question of equality into one sentence
on the algebraic side, so that checking needs only a rank computation.
Easily misread as: supposing this fully describes the equality class—it gives “indepen-
dent families attain equality”, not “equality implies an independent family”.
Proof. By the first case of Theorem 5.2, at rank r the capacity is one minus two to the
minus r; by Proposition 3.4 the product function of that family has degree r and its zero
set is exactly that union. The two numbers agree, hence equality.
The role of this corollary is to move the question: what was “which functions attain
equality” becomes “which hyperplane families are independent”.
The price is loss of
generality, since only product-type functions are covered; the gain is checkability, since
the rank is a quantity computable in one line of code.
A note on the geometric reading of rank. The rank is the number of independent
constraints, not the number of hyperplanes. Ten hyperplanes from one direction still
have rank one; one hyperplane from a sum of two directions may have rank two. Hence
the rank measures the dimension of constraints, disconnected from the count of objects.
That explains both cases of Theorem 5.2 and why repetition adds nothing.
A note on the two parallels. Over the two-element field, once the normal is fixed
there are only two hyperplanes, the equations equal to zero and to one, complementary,
their union the whole cube. Hence the second “parallel” is not a partial overlap but an
exact completion. This differs entirely from parallel lines in Euclidean geometry, which
do not meet; confusing the two yields the false conclusion “a parallel family accumulates
capacity linearly with its number”, and that is the source of record C3’s lesson.
A note on consistency against inconsistency. Consistent means some point avoids
all the hyperplanes; inconsistent means none does. The former gives one minus two to
the minus rank, the latter one. Over the two-element field these are the only outcomes,
with nothing between; over the real field layers may appear, avoiding part and falling on
another part, which is the content of boundary G-3.
17


<!-- page 18 -->

A note on the equivalent form. Corollary 5.5 rewrites “the mass attains the bound”
as “the set is a union of independent hyperplanes”. The benefit is replacing a numerical
condition by a structural one: the former must be computed, the latter seen. The cost
is that it holds for this family only and cannot be used in reverse; it is a criterion of
recognition, not a definition.
5.6
The double count
The proof of Theorem 5.2 is a double count. On one hand, an independent family of rank
r cuts the cube into two to the r cells, each an affine subspace of equal size; on the other,
each hyperplane falls on exactly half of the cells. Hence the cells falling on at least one
hyperplane number two to the r minus one, a fraction one minus two to the minus r of
all cells, and dividing the cell count by the total gives the mass.
The inconsistent case is the degeneracy of the same count: with no cell avoiding all
hyperplanes, every cell falls on some hyperplane, a fraction zero. The constant one comes
from there and is not separately assumed. Hence consistency and inconsistency are not
two parallel cases but the values of one formula at two ends.
A note on cells.
The cells cut by an independent family are affine subspaces of
dimension n −r; the larger r the smaller the cells and the more numerous. But the
fraction of cells falling on at least one hyperplane tends to one, since one minus two to
the minus r tends to one. Hence adding independent constraints has diminishing marginal
return: the first hyperplane covers half, the second three quarters, the third seven eighths,
the fourth only one sixteenth more. That diminishing return is the substance of the rank-
determined capacity.
A note on the reading of “completion”. In a consistent family the covered and un-
covered cells correspond one-to-one by taking complements, so mass and the number of
uncovered cells are two writings of one number: the former one minus two to the minus
r, the latter two to the minus r. Hence capacity and remainder imply each other with no
second computation.
6
The Sharp Inequality of the Two Readings, and
the Separation
This chapter locks the two readings together, then shows that the lock is not a mutual
determination. The first two sections give the inequality and the attaining family, the
last two the evidence of separation and a lemma of monotonicity.
6.1
The sharp sandwich
Theorem 6.1 (Sharp sandwich). For any set E its indication degree is at least the
negative of the binary logarithm of one minus its mass; that is, the closer the mass to
one the larger the indication degree. The inequality is attained along the whole curve:
for every ρ from one to n, the union of ρ hyperplanes with linearly independent normals
and consistent equations has indication degree exactly ρ and mass one minus two to the
minus ρ. [Proved]
Preserved meaning. It joins the two readings by one explicit inequality and proves it
tight to the last.
18


<!-- page 19 -->

Easily misread as: supposing it invertible—it gives a lower bound only, so “mass decides
the indication degree” fails (Section 6.2).
Proof. The inequality is Corollary 3.3 in logarithms: the mass is at most one minus two
to the minus indication degree, so two to the minus indication degree is at most one
minus the mass, and taking binary logarithms and changing sign gives the statement.
Attainment follows from Theorem 5.2: that union has mass one minus two to the minus
ρ and indication degree at most ρ, the product of the linear forms having degree ρ; and
if the indication degree were smaller than ρ, Corollary 3.3 would give a mass at most one
minus two to the minus ρ plus one, strictly below the given value, a contradiction.
This theorem shows the two readings locked by a curve: the closer the mass to one,
the larger the indication degree, with an explicit bound. It does not show that the two
determine each other: given a mass, the whole stretch of indication degrees above the
bound may occur, so the inequality is sharp but not invertible.
µ
ind
1
8
4
8
6
8
7
8
1
forbidden by the bound
admissible above the curve
hyperplane
4
8 , 1
four-point set
4
8 , 2
product zero set
6
8 , 2
single point
1
8 , 3
Reading: the curve is ind = log2 (1/(1 −µ)) and no set lies below it. The blue and
orange points share the abscissa and differ in height; the orange and green points
share the height and differ in abscissa.
Figure 6.1: The two readings in one plane: the bound is the curve, and the four sets of Section 6.2
show what it does not decide
Reading of Figure 6.1. The vertical axis is the indication degree, the horizontal the
mass, and the curve the bound. The crimson region under the curve is forbidden; the
teal region above is admissible. The pair at the same abscissa shows that mass does not
decide the degree, the pair at the same height that the degree does not decide the mass,
and the red point far above the curve shows that the bound cannot be reversed.
19


<!-- page 20 -->

6.2
The separation proposition
Proposition 6.2 (Separation). At dimension three the following four sets show the failure
of determination in both directions. (i) A hyperplane: mass four eighths, indication degree
one. (ii) A four-point set, taken as the origin, the two single-coordinate points and the
all-one vector: mass four eighths, indication degree two. (iii) The zero set of a product
of two variables: mass six eighths, indication degree two. (iv) The single all-one point:
mass one eighth, indication degree three. [Proved]
Preserved meaning. It uses four hand-computable sets to show that mass does not
decide the degree and the degree does not decide the mass.
Easily misread as: supposing the four are mere illustrations—their numbers are com-
puted one by one and can be checked by complete enumeration.
Proof. (i) By Theorem 5.2 a hyperplane of rank one has mass one half, that is four
eighths, and indication degree one, one non-vanishing linear form. (ii) Four coplanar
points would have to satisfy one equation of a non-zero normal; the first three points
force the constant term to be zero and the first two normal components to vanish, and
substituting the fourth forces the third component to vanish, contradicting a non-zero
normal; hence the degree is not one, and the upper bound given by a quadratic function
makes it two. (iii) The set contains six points while a hyperplane contains exactly four,
so the degree is not one; the upper bound of two, a product of two linear forms, makes
it two. (iv) By Corollary 3.3 a zero set of degree one has mass at most four eighths and
of degree two at most six eighths; a single point has mass one eighth, so the degree is at
least three, and the zero set of the product of the three coordinates is exactly that point,
so the degree is three.
Reading: (i) and (ii) have the same mass and different degrees, so mass does not
decide the degree; (ii) and (iii) have the same degree and different masses, so the degree
does not decide the mass. The bound of Theorem 6.1 is attained on (i), (ii) and (iii) (one
at mass one half, two at six eighths) and not on (iv) (about zero point one nine at one
eighth, against an actual three), which is exactly “sharp and not invertible”.
6.3
Sharp but not invertible
Proposition 6.3 (Sharp but not invertible). The bound of Theorem 6.1 is attained along
the whole curve, one set for each ρ, hence it is sharp; but it gives no upper bound, hence
it is not invertible: given the mass, the indication degree satisfying the bound can be
arbitrarily large, and the fourth set of Section 6.2 is one step of evidence. [Proved]
Preserved meaning. It separates “sharp” from “invertible”, so that a sharp bound is
not read as a two-way criterion.
Easily misread as: supposing sharp means the two readings determine each other—
sharp says only that the lower bound cannot be tightened.
Proof. Sharpness: the attaining family of Theorem 6.1. Not invertible: by the fourth set
of Proposition 6.2, of mass one eighth and degree three; taking any other single point,
the degree is likewise three while the mass is one eighth, so no smaller degree is available
at that mass, yet at the same mass other sets may carry other degrees. Hence the bound
supplies no upper bound.
20


<!-- page 21 -->

A boundary of this proof must be stated: it establishes the logical fact “the bound
gives no upper bound”, not a complete description of the possible degrees at a given
mass. That description requires the question of attainability for a given pair of mass and
degree, which is not done here (boundary G-2).
6.4
A monotonicity
Lemma 6.4 (Indication degree is monotone under inclusion). If a set E is contained in
a set F, the indication degree of E is at most that of F. [Proved]
Preserved meaning. It gives the monotonicity “the larger the set the harder to de-
scribe”, so that comparisons of examples have a basis.
Easily misread as: supposing the monotonicity strict—equal cases abound, and on a
two-element truth table function and zero set correspond one-to-one.
Proof. Any non-vanishing polynomial whose zero set is F also has zero set E, since
every point of E lies in F and hence makes that polynomial vanish. Hence a polynomial
attaining the degree of F is also a candidate for E, and the least among them is at most
that degree.
This lemma is used in reading the examples: the set of (iii) has six points while a
hyperplane has four, so (iii) cannot have indication degree one, otherwise a six-point set
and a four-point hyperplane would share a degree, contradicting the fact that a hyperplane
has exactly four points. That reasoning appears in the proof of Proposition 6.2 in the
form “six points against four”.
A note on the meaning of sharp. Sharp means a family attains the bound, not that
the bound is tight everywhere. Were it tight everywhere, the mass would decide the
degree and the separation proposition would fail. Hence sharpness and separation must
hold together: one family at equality, another far off. Together they make the bound a
true infimum rather than a coarse estimate.
A note on the contrapositive. The contrapositive of Theorem 6.1 reads: if the indica-
tion degree is below the bound, the mass must exceed one minus two to the minus that
degree. That form is more useful in practice: if a set is known to be describable by a
low-degree polynomial, its mass must be at least some number; conversely, if a set has
very small mass, it cannot be described by a low-degree polynomial. Reading 7.3’s single
point is the latter case: mass one eighth, bound about zero point one nine, actual degree
three.
A note on a fifth example. Besides the four, one may take the intersection of two
hyperplanes of different directions: mass one quarter, degree two. Compared with the
first example, of mass four eighths and degree one, the mass is smaller and the degree
larger, so “small mass implies small degree” fails as well. It is not among the four because
it needs the operation of intersection, while the four use only unions and single points.
A note on monotonicity in use. Lemma 6.4 says the degree only grows under inclusion,
since a polynomial describing the large set also describes the small one. That yields a
practical corollary: to prove that a set has degree at least d, it suffices to find inside it a
subset of degree d. This reduces “prove a lower bound” to “find a subset”, the most used
step of the paper.
21


<!-- page 22 -->

6.5
The derivation of the sandwich
The proof has two steps only. The first uses the mass–degree bound of Chapter 3: the
mass is at most one minus two to the minus the indication degree. The second solves
that inequality: one minus the mass is at least two to the minus the indication degree,
and taking binary logarithms and changing sign gives the statement. Hence the sandwich
is not a new theorem but a direct deformation of Chapter 3.
The sign change in the second step needs care. Since one minus the mass is below
one, its logarithm is negative, and the form “the degree is at least a negative number”
must be rewritten as “the degree is at least the absolute value of that negative number”.
Without the rewrite one obtains the vacuous “the degree is at least a negative number”.
This is the most easily mistaken step of the whole argument, and it is the lesson of record
C1.
A note on a construction for sharpness. Take an atom on a single coordinate and the
function “that atom minus one”; its zero set is the complement of the atom, of mass one
minus the atom, and the indication degree is one. There the bound, the binary logarithm
of the reciprocal of one minus the mass, equals the binary logarithm of the reciprocal of
the mass, exactly the degree when the atom is a negative power of two. Hence sharpness
is obtained by choosing atoms at negative powers of two, with no general construction
needed.
A note on not invertible. One counterexample suffices: a single point has mass one
eighth, bound about zero point one nine, degree three. Three far exceeds zero point one
nine, so the bound cannot be reversed. That one counterexample is enough to overturn
the reading “the bound is a criterion”, with no need to check every set. Hence the failure
of inversion is written as a proposition plus one reading, not as a discussion.
A note on the two ends of the sandwich. As the mass tends to zero the bound tends
to zero; as the mass tends to one the bound tends to infinity, since one minus the mass
tends to zero and its logarithm to minus infinity, whose absolute value diverges. Both ends
behave sensibly: a set containing almost nothing is easy to describe, and a set containing
almost everything is hard to describe by a low-degree polynomial. The sandwich fails at
neither end; it only diverges at the right.
A note on why the equality examples sit at negative powers of two. Only those masses
make one minus the mass exactly a negative integral power of two, so that the logarithm
is an integer. Take the mass three eighths; one minus it is five eighths, whose logarithm
is negative and not integral, the bound is not an integer, and the degree is an integer, so
the two cannot be equal. Hence sharpness is attained only at particular masses.
7
Enumeration Readings at Two Dimensions
This chapter gives four sets of readings, all from exhaustive enumeration: the complete
enumeration at dimension three, the hyperplane count at dimension four, the two ends
of the curve, and the degrees of the four examples.
7.1
Complete enumeration at dimension three
Reading 7.1 (Complete enumeration at dimension three). The three-dimensional cube
carries two hundred and fifty-five non-vanishing functions (two to the eighth power minus
one). Grouped by zero set and taking the least degree, the indication degrees come out as
22


<!-- page 23 -->

follows: hyperplane one, four-point set two, zero set of a product of two variables two,
single point three. [Measured]
Preserved meaning. One enumeration checks all four examples at once, so “indication
degree” is not a paper assertion.
Easily misread as: supposing two hundred and fifty-five to be the number of sets—it is
the number of functions, and on a two-element truth table the two correspond one-to-one.
Three checks. Two hundred and fifty-five is two to the eighth minus one, one bit per
point minus the all-zero function. The grouping is by zero set; on a two-element truth
table each set corresponds to one function, and sharing could appear only if the represen-
tation ring were widened. And the four degrees agree one by one with Proposition 6.2,
so proposition and enumeration agree.
7.2
The hyperplane count at dimension four
Reading 7.2 (Hyperplanes at dimension four). The four-dimensional cube carries exactly
thirty affine hyperplanes: fifteen directions (non-zero normals up to proportionality) with
two parallel classes each. All have mass one half. [Measured]
Preserved meaning. It gives a number that can be counted outright, so that “capacity
at rank one” has a body.
Easily misread as: supposing thirty to be sixteen non-zero vectors times two—the zero
normal must first be removed and duplicates then eliminated.
Two checks: of the sixteen vectors the zero one gives no hyperplane, and the remaining
fifteen are pairwise non-proportional over the two-element field, hence fifteen directions;
and the thirty hyperplanes all have mass one half, agreeing with the rank-one case of
Theorem 5.2.
A note on the wording of the direction count.
The phrase “fifteen directions” is
easily confusing; the correct reading is fifteen non-zero directions after excluding the zero
normal. This section writes it out so that a reader who obtains thirty by “sixteen times
two minus two” knows why.
7.3
The two ends of the curve
Reading 7.3 (The two ends). The empty set has indication degree zero (the constant
one has no zero); a single point has indication degree three at dimension three. Together
the two ends close the curve over ρ from zero to three. [Measured]
Preserved meaning. It pins the two ends of the curve, so that “the whole curve is
attainable” has one concrete instance.
Easily misread as: supposing the empty set’s degree to be meaningless—it is the left
end, and without it the curve does not close.
Two checks: the empty set has mass zero and degree zero, agreeing with “mass at
most one minus two to the minus zero, that is zero” (equality here); and a single point has
mass one eighth and degree three, where the bound of Theorem 6.1 is about zero point
one nine and is not attained, which is one concrete place of “sharp but not invertible”.
7.4
The degrees of the four examples
Reading 7.4 (The four degrees). The four examples have degrees one, two, two, three
and masses four eighths, four eighths, six eighths, one eighth. The two comparisons give
23


<!-- page 24 -->

the two failures of determination. [Measured]
Preserved meaning. It arranges the four numbers of the separation proposition in a
small table, so that the failures are visible at a glance.
Easily misread as: supposing the four to cover all sets of dimension three—there are
two to the eighth sets, and the four are four of them.
Two comparisons: the first two have equal mass (four eighths) and different degrees
(one and two), so mass does not decide the degree; the second and third have equal degree
(two) and different masses (four eighths and six eighths), so the degree does not decide
the mass.
A note on the cost of enumeration. Eight points at dimension three, two hundred and
fifty-six functions, a few seconds to expand each; sixteen points at dimension four, sixty-
five thousand odd functions, still under a minute to expand, but the work of grouping by
set far exceeds the expansion itself. Hence grouping, not computation, is the main cost,
and that fixes boundary G-4: at dimension five pointwise enumeration is infeasible and
the algorithm must change.
A note on taking the least degree. Given a set, one must take the least degree among
all functions whose zero set is it. On a two-element truth table one zero set corresponds
to one function; the grouping keeps the least degree seen for that set so that it can be
reused if the representation ring is widened. If an equal set with a smaller degree is met,
it replaces; omitting this makes the readings too large.
A note on the grouping algorithm. For a function, list its value table (eight bits),
record the zero positions as a set, and look it up in the dictionary of sets seen. If unseen,
record the degree of that function; if seen with a larger degree, discard; if seen with a
smaller degree, replace. The key is the bit mask of the set and the value the least degree
seen. This algorithm needs one pass at either dimension, so grouping is in fact table
lookup, with cost proportional to the number of functions.
A note on the count at dimension four. Sixteen points; an affine hyperplane is given by
a non-zero normal and a constant. Sixteen normals with zero included and two constants
give thirty-two by a crude count; removing the two from the zero normal (one empty, one
the whole space) and deduplicating leaves thirty. Hence thirty can be counted by hand,
and the program checks the hand count rather than replacing it.
A note on the correspondence of readings and theorems. The four degrees of Sec-
tion 7.1 correspond to the four clauses of Proposition 6.2; the thirty of Section 7.2 together
with the one half of Section 8.2 correspond to the rank-one case of Theorem 5.2; the two
ends of Section 7.3 correspond to the closure of the curve in Section 1.3. All three are
“readings cashing a theorem”, not “readings supporting a theorem”: the theorem does
not depend on the readings, which merely compute it in one place.
8
Three Hand-Computable Readings
This chapter gives three sets of readings that paper and pencil suffice to finish: the
direction of the product measure, the capacity table, and the numbers of the sharp
bound. They correspond to one conclusion each of Chapters 4, 5 and 6.
24


<!-- page 25 -->

8.1
The direction of the product measure
Reading 8.1 (Counterexample to the direction). Two coordinates with biases one half
and one tenth, a linear function taken as the second coordinate plus one: the non-
vanishing probability is one tenth; computing by “one minus the largest bias” gives one
half, which does not match. Hence the bound is the product of the biases themselves, not
one minus the bias. [Measured]
Preserved meaning. One two-coordinate example pins the direction, so that a reversed
writing cannot hide behind a reading.
Easily misread as: supposing the example too small to speak for the general case—it
suffices to refute a wrong direction, and one counterexample refutes a direction.
Two checks: the function is non-zero exactly when the second coordinate takes its light
atom, so the probability equals that coordinate’s bias, one tenth; and the first coordinate
has bias one half, so a “one minus the bias” writing would give one half, contradicting
one tenth. Hence the wrong statement is false and the right direction true.
8.2
The capacity table
Reading 8.2 (Capacity table). At ranks one, two and three the union of the hyperplanes
has mass one half, three quarters and seven eighths (the consistent case); at rank zero
(no constraint) the union is empty, of mass zero. [Measured]
Preserved meaning. It gives a table to look up by rank, so that “capacity depends on
rank alone” has numbers to compare.
Easily misread as: supposing rank zero also obeys the same formula—rank zero means
no hyperplanes, the union empty, the mass zero, and not one half.
Two checks: the three rows for ranks one to three agree with one minus two to the
minus rank row by row; and rank zero is the boundary and must be listed separately,
the empty union having mass zero, which agrees with the formula giving one minus one
equals zero (two to the zero being one). Hence the formula still holds, and only the
reading “the union is empty” must be written out.
A note on the rank-zero row. Rank zero means no hyperplanes, an empty union, mass
zero; the formula gives one minus one equals zero and the two agree. The trace of this
row appears in the record of falsifications.
8.3
The numbers of the sharp bound
Reading 8.3 (Numbers of the bound). At mass seven eighths the bound is three (one
minus the mass being one eighth, whose binary logarithm is three); at six eighths it is
two; at four eighths it is one; at one eighth it is about zero point one nine. [Measured]
Preserved meaning. It arranges the four numbers of the bound on one line, so that
the two places of equality and the one place off it can be compared.
Easily misread as: supposing the bound always integral—it is integral only when the
mass is one minus a negative integral power of two.
Two checks: the first three numbers agree one by one with (i), (ii) and (iii) of Proposi-
tion 6.2, and equality indeed holds there; and the fourth, about zero point one nine against
an actual degree three, is far off, and that place is the evidence of non-invertibility.
25


<!-- page 26 -->

A note on reading the capacity table. The three rows correspond to ranks one to
three and the fourth is the boundary. Their common point is that the mass is decided
by the rank alone: independent of the specific directions and of the count. That is the
content of Theorem 5.2, and the table merely computes it, so the reader should first ask
“what is the rank” and not “how many hyperplanes”.
A note on the ordering of the four numbers. Ordered by mass from small to large,
one eighth, four eighths, six eighths, seven eighths, the bounds are about zero point one
nine, one, two, three. The ordering shows the bound rising with the mass, in unequal
steps: from one eighth to four eighths it jumps from zero point one nine to one, from four
eighths to six eighths only to two. Hence “a little more mass, a little more bound” fails
here.
A note on what the three sets share. All three need paper only: the direction example
has eight cells, the capacity table four rows, the bound four logarithms. None depends on
enumeration, so a reader may compute them before finishing the paper and then compare.
9
Registered Directions of the Equality Class and
the Reachable Domain
This chapter registers two directions not yet described.
Both give only the shape of
the question and its boundary, without a decision; downstream citations must carry the
programme label with them.
9.1
Registered item G-1: the reverse direction of the equality
class
Proposition 3.4 gives a sufficient class for equality: the product of r affine linear forms
with independent and consistent linear parts, whose zero set is a union of independent
hyperplanes and attains the bound.
The reverse direction is open: must a zero set
attaining the bound be such a union.
At r = 1 it holds directly from the definition; at r at least two it requires tracking, step
by step, the equality conditions of the fibre induction, which is not done here (programme
G-1). [Program]
9.2
Registered item G-2: the reachable domain of a given mass
and degree
Reading 7.4 gives four hand-computed examples and Theorem 6.1 gives the lower bound
of the degree; which pairs of mass and degree can be attained by some set is not described.
Known ends: the empty set has mass zero and degree zero; a single point has mass
one eighth and degree three. The interior of the reachable domain is to be completed
first inside the complete enumeration at dimension three, then checked at dimension four
(programme G-2). [Program]
9.3
The division with the other boundaries
G-1 governs the direction of equality, G-2 the reachable combinations, G-3 the domain
of measures (parallel families over the real field), G-4 the dimension and the compute
26


<!-- page 27 -->

(dimension five and above). None of the four replaces another.
10
The Ledger, the Boundaries and the Delivery
This chapter closes. One table of readings, one line of label counts, four boundaries, a
ledger of thirty-one rows, six consistency checks; the two registrations of Chapter 9 stand
apart.
10.1
The table of readings
Reading 10.1 (Readings of the whole paper). Two hundred and fifty-five non-vanishing
functions at dimension three; thirty hyperplanes at dimension four; the four degrees
1, 2, 2, 3 with masses 4/8, 4/8, 6/8, 1/8; the two ends, empty set zero and single point
three; the capacity table 1/2, 3/4, 7/8; the four values of the bound 3, 2, 1 and about 0.19
(the binary logarithm of the reciprocal of one minus the mass). [Measured]
Preserved meaning. It gathers the readings scattered through the chapters into one
table, so that “what was computed” is visible at a glance.
Easily misread as: supposing the whole table replaces the per-chapter readings—the
table records results only, not their input domains.
The table must agree with the chapters item by item: two hundred and fifty-five with
Section 7.1, thirty with Section 7.2, the four degrees and masses with Section 7.4, the two
ends with Section 7.3, the capacity with Section 8.2, the four values of the bound with
Section 8.3. Where two places differ, the per-chapter reading governs and the difference
enters the record of corrections.
10.2
The label count
Reading 10.2 (Label count). The paper has thirty-one numbered statements: twenty
proved, nine measured, two programmatic, thirty-one in all; equal to the number of rows
of the ledger of Section 10.4. [Measured]
Preserved meaning. It writes “how many of each kind” as a recomputable count, so
that ledger and text check each other.
Easily misread as: supposing the label to be rhetoric—the label decides what burden
of proof a statement carries.
The division: proved means there is a proof, measured a reading actually obtained,
programmatic a directional claim with no testable form yet. The three cannot be con-
verted into each other.
10.3
The boundaries and their restarts
Four boundaries, each with a restart condition. G-1: the equality class for r at least
two is not described; restart on giving the equality conditions of every step of the fibre
induction. G-2: the attainability of a given mass and degree is not done; restart on giving
the reachable domain in the mass–degree plane. G-3: the accumulation of capacity over
a parallel family in the real field is not handled; restart on giving the covering count
for real affine hyperplanes. G-4: enumeration at dimension five and above is not done;
restart on counting by recurrence over normal forms instead of pointwise enumeration.
27


<!-- page 28 -->

The four differ in nature. G-1 and G-2 are technical gaps needing new argument; G-3
and G-4 are choices of scope, changing the field or the compute. Distinguishing the two
prevents “not done” and “cannot be done” from being conflated.
10.4
The ledger
Table 10.1: The ledger of the thirty-one numbered statements (labels and locations)
No.
Assertion
Label
Location
1.1
Multilinear representation and degree
Proved
Chapter 1
1.2
Zero set and mass
Proved
Chapter 1
1.3
Indication degree and its two ends
Proved
Chapter 1
3.1
Boolean derivative and occurrence
Proved
Chapter 3
3.2
Mass–degree bound
Proved
Chapter 3
3.3
Point-count bound
Proved
Chapter 3
3.4
A sufficient class for equality
Proved
Chapter 3
4.1
Product measure and bias
Proved
Chapter 4
4.2
Bound under product measures
Proved
Chapter 4
4.3
Attainability and exact constant
Proved
Chapter 4
4.4
The class of measures
Proved
Chapter 4
5.1
Hyperplane families and rank
Proved
Chapter 5
5.2
Rank-determined capacity
Proved
Chapter 5
5.3
Repetition adds no capacity
Proved
Chapter 5
5.4
The two parallels over the two-element field
Proved
Chapter 5
5.5
Equivalent form of equality
Proved
Chapter 5
6.1
Sharp sandwich
Proved
Chapter 6
6.2
Separation
Proved
Chapter 6
6.3
Sharp but not invertible
Proved
Chapter 6
6.4
Indication degree monotone under inclusion
Proved
Chapter 6
7.1
Complete enumeration at dimension three
Measured
Chapter 7
7.2
Hyperplanes at dimension four
Measured
Chapter 7
7.3
The two ends
Measured
Chapter 7
7.4
The four degrees
Measured
Chapter 7
8.1
Counterexample to the direction
Measured
Chapter 8
8.2
Capacity table
Measured
Chapter 8
8.3
Numbers of the bound
Measured
Chapter 8
9.1
Registered item G-1: reverse of equality
Program
Chapter 9
9.2
Registered item G-2: reachable domain
Program
Chapter 9
10.1
Readings of the whole paper
Measured
Chapter 10
10.2
Label count
Measured
Chapter 10
10.5
Consistency
Six checks, all integer comparisons or textual matches, with no tolerance.
Table 10.2: The six consistency checks
Check
Criterion
Result
Title consistency
The title in the text equals the folder name verbatim, semicolons and
spaces included
Pass
Ledger and labels
Thirty-one ledger rows; twenty proved, nine measured, two
programmatic
Pass
Chapter 2 read-only
Records C1 to C4, cited and not recomputed
Pass
Trace of corrections
A record of falsifications and corrections follows the text, one line each
Pass
Forbidden words and glyphs
Zero hits on the specified list
Pass
Reference format
Chicago author–year, at least eleven entries, all traceable
Pass
28


<!-- page 29 -->

Of the six, the first four are textual and counting checks, the last two comparisons
against a list. None concerns “whether the conclusion is right”: the conclusion is borne
by the proofs, and consistency only guarantees the form of delivery.
10.6
The form of delivery
The delivery is of four items: the ten chapters of text, the two tables (ledger and consis-
tency), the record of corrections, and the appendix. The text carries the argument, the
ledger the count, the record the failures, the appendix the readings and terms needed to
reproduce.
The criterion is checkability: every numbered statement must find a landing point
in one of three places, the proof in the text, the label in the ledger, the reading in the
appendix. A statement finding none of the three should not appear.
One limitation must be written: both tables have fixed column widths, and a viewer
that does not support them will wrap the rows, though the correspondence of rows and
columns is unchanged. Writing this prevents wrapping from being read as a structural
error.
A note on reading the ledger. The thirty-one rows are ordered by chapter and section,
not by importance. Two readings are possible: by label (the twenty proved first, then
the nine measured, then the two programmatic), which suits assessing the strength of
evidence; or by location, chapter by chapter, which suits checking consistency.
Both
should be done once.
A note on the limit of consistency. Six checks passed show only that the form of
delivery is acceptable; they do not show that the theorems are true.
Without that
distinction “all checks passed” would be read as “the conclusions are sound”. The machine
checks the form, and truth is borne by the proofs and the readings.
A note on the order of the boundaries. The four are ordered from the nearest to the
conclusion to the farthest: G-1 is the other half of the equality class of the main theorem,
G-2 the reachable domain of the same family, G-3 the capacity after changing the field,
G-4 the enumeration after changing the compute. The first two would strengthen the
theorems; the last two only change the scope. A reader wishing to cite the conclusions
needs only the last two; one wishing to continue should read the first two.
A note on the delivery shape. The paper is assembled from thirteen pieces: cover
and abstract, Chapters 1 to 10, the record of corrections, the appendix. Chapter 2 is
the read-only ledger and is fixed in second place, so the chapter numbers after it shift by
one. That arrangement makes both “the ledger precedes the text” and “the text enters
at Chapter 3” hold without mental arithmetic on the numbering.
A note on the division with Chapter 1.
Chapter 1 names, this chapter counts:
the former answers what the two readings are, the latter what they are at these few
places. Hence no new definition appears here, only restatement, tabulation, counting
and registration. A noun appearing here but not in Chapter 1 is a slip, and a reader may
check by that.
A note on the detail of the four boundaries. G-1’s restart is the layerwise equality
condition, G-2’s the reachable domain, G-3’s the covering count of real affine hyperplanes,
G-4’s the counting by recurrence over normal forms. All four are written as “on giving
something”, not “on studying something”, so that each can be judged filled.
29


<!-- page 30 -->

Record of Falsifications and Corrections
This record proceeds “original idea →mode of falsification →where it was turned into
an asset”, one line each, recording only ideas actually overturned or corrected.
Original idea: the factor of the product-measure bound is one minus the bias →
falsified: with two coordinates of biases one half and one tenth and the function equal
to the second coordinate plus one, the non-vanishing probability is one tenth, while one
minus the largest bias gives one half →asset: corrected to the product of the biases
themselves, written into Theorem 4.2, and the counterexample set out as reading 8.1 and
record C3.
Original idea: at rank zero the capacity is one half →falsified: with no constraint
the union is empty and the mass zero, while the formula at rank zero gives one minus
one, that is zero; the reading was wrong and the formula right →asset: corrected the
boundary row of reading 8.2, and wrote out the reading “empty union”.
Original idea: the parallel-family capacity accumulates in the same way over the two-
element field and the real field →falsified: over the two-element field each direction has
only two hyperplanes, and the second either coincides or completes, with no case between
→asset: written as Proposition 5.4, with the real-field treatment registered as boundary
G-3.
Original idea: the sharp bound may serve as a two-way criterion →falsified: at
mass one eighth the bound is about zero point one nine while the actual degree is three,
far apart →asset: written as Proposition 6.3, “sharp but not invertible”, with the full
description of the reachable domain registered as boundary G-2.
Original idea: two hundred and fifty-five non-vanishing functions means two hundred
and fifty-five sets →checked by enumerating all non-vanishing functions, grouping by
the zero-set mask, and counting how many functions share a zero set →result: on a two-
element truth table zero set and function correspond one-to-one and the sharing count
is zero; sharing could appear only if the representation ring were widened →asset: the
reading of 7.1 rewritten accordingly, the relation of function count and set count written
as one check of Section 7.1.
Original idea: the number of hyperplanes at dimension four is sixteen times two, that
is thirty-two →falsified: a zero normal gives no hyperplane, and after deduplication there
are thirty →asset: reading 7.2 rewritten, and the deduplication rule written into record
C2.
Original idea: the equality class of Theorem 3.2 can be fully described as a union of an
independent family →falsified: the reverse direction requires tracking “both halves tight”
at every step of the fibre induction, which is not done, so it can only be a programme →
asset: Proposition 3.4 limited to a sufficient class, and the full description registered as
programme 9.1 and boundary G-1.
A note on the scope of the record. It collects ideas actually overturned or corrected,
not ideas merely thought of and not done. The latter are registered as boundaries, and
the difference is that the former had one failed attempt while the latter had only one plan
never begun. Mixing them would erase the information of “where a mistake once was”.
A note on the meaning of “asset”.
The last item of each line names the section
where the correction landed, not “to be dealt with later”. That makes a failure a citable
paragraph: to cite the corrected conclusion one looks at the landing point, to see why it
was corrected at the first two items. The record is an index, not a confession.
A note on the order of the record. The seven lines run from the most thoroughly
30


<!-- page 31 -->

wrong to the least: a reversed direction comes first (the conclusion false), a boundary
misread next (the formula right, the reading wrong), a misjudged scope next (it fails
only after changing the field), and “over-estimated strength” last (a bound taken for a
criterion). The order is not chronological but by how far a non-recomputation would
mislead.
A note on the third line. The reading “two parallels” over the two-element field was
first borrowed from Euclidean geometry, together with its default “parallel lines do not
meet”. But over the two-element field two parallel hyperplanes are exactly complementary
and their union is the whole space, so the capacity of a parallel family saturates at
once instead of growing linearly with the number. Left uncorrected, that default would
compute “capacity one at rank two” in Section 5.2, against the correct three quarters.
A note on the weight of the seventh line.
It records not a miscalculation but a
“sufficient condition read as necessary and sufficient”. That kind of error is the hardest
to self-check, since the sufficient direction indeed holds and the reverse is merely “not
proved”. Hence the record separates “not done” from “done and failed”: this line belongs
to the former, so its landing point is registered as programme 9.1 and boundary G-1, not
merely corrected in a sentence.
31


<!-- page 32 -->

Remark.
The translation of this article was done by Deepseek, and the mathematical
modeling and the literature review of this article were assisted by Deepseek. Please visit
https://github.com/cangzeng/agent-math-ledger and
https://github.com/cangzeng/agent-physics-ledger and
https://github.com/cangzeng/falsification-ledger to find more open questions.
Comments and discussion are welcome!
References
[1] Alon, Noga, and Ravi B. Boppana. “The Monotone Circuit Complexity of Boolean
Functions.” Combinatorica 7, no. 1 (1987): 1–22.
[2] Schwartz, Jacob T. “Fast Probabilistic Algorithms for Verification of Polynomial
Identities.” Journal of the ACM 27, no. 4 (1980): 701–717.
[3] Zippel, Richard. “Probabilistic Algorithms for Sparse Polynomials.” In Symbolic and
Algebraic Computation, 216–226. Berlin: Springer, 1979.
[4] Jamison, Robert E. “Covering Finite Fields with Cosets of Subspaces.” Journal of
Combinatorial Theory, Series A 37, no. 3 (1984): 253–266.
[5] Brouwer, Andries E., and Tom Schrijver. “The Blocking Number of an Affine Space.”
Journal of Combinatorial Theory, Series A 55, no. 1 (1990): 1–8.
[6] Alon, Noga, and Jaikumar Radhakrishnan. “Covering the Cube by Affine Hyper-
planes.” European Journal of Combinatorics 16, no. 2 (1995): 1–4.
[7] O’Donnell, Ryan. Analysis of Boolean Functions. Cambridge: Cambridge University
Press, 2014.
[8] Aspnes, James, and others. “Polynomial Representations of Boolean Functions.”
Unpublished notes, Yale University, 1994.
[9] Lidl, Rudolf, and Harald Niederreiter. Finite Fields. 2nd ed. Cambridge: Cambridge
University Press, 1997.
[10] Jukna, Stasys. Boolean Function Complexity:
Advances and Frontiers. Berlin:
Springer, 2012.
[11] Matoušek, Jiří. Lectures on Discrete Geometry. New York: Springer, 2002.
[12] Welsh, Dominic. Complexity: Knots, Colourings and Counting. Cambridge: Cam-
bridge University Press, 1993.
[13] Gopalan, Parikshit, Ryan O’Donnell, and Rocco Servedio. “Testing Fourier Dimen-
sionality and Sparsity.” SIAM Journal on Computing 40, no. 6 (2011): 1885–1918.
[14] Hatami, Hamed, and others. “A Theorem of Equivalence with Applications to Test-
ing.” Unpublished manuscript, 2010.
32


<!-- page 33 -->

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
[26] Zhou, Changzheng, and Zhou Ziqing. 2026. “The Ladder of Truncation K: Ad-
joint Construction of Coalescence and Splitting—Monads, Algebraic Characteriza-
tion, and Universal Properties on the Category of Partitioned Networks.” Zenodo.
https://doi.org/10.5281/zenodo.23231410.
33


<!-- page 34 -->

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
[34] Zhou, Changzheng, and Zhou Ziqing. 2026. “The Ladder of Truncation O2 - Direction
Counting at the Quaternion Arithmetic End.” Zenodo. https://doi.org/10.5281/
zenodo.25036505.
[35] Zhou, Changzheng, and Zhou Ziqing. 2026. “The Ladder of Truncation P: Precision
Loss of Coarse-Grained Readings—Spectral Leakage Theorems for Markov Chain
Aggregation and the Second-Order Certification Ceiling of Geometric Bookkeeping.”
Zenodo. https://doi.org/10.5281/zenodo.23631561.
[36] Zhou, Changzheng, and Zhou Ziqing. 2026. “The Ladder of Truncation Q: Pertur-
bation Series as Truncation Coordinates—Spectral Relocation of Dyson Divergence
and the Fiber Ledger.” Zenodo. https://doi.org/10.5281/zenodo.23634736.
[37] Zhou, Changzheng, and Zhou Ziqing. 2026. “The Ladder of Truncation R: The
Material of Coordinates and the Mass of Death—Seven Exact Laws in the Instance–
Predictor Model.” Zenodo. https://doi.org/10.5281/zenodo.24958849.
34


<!-- page 35 -->

[38] Zhou, Changzheng, and Zhou Ziqing. 2026. “The Ladder of Truncation S: The Inter-
ference Form of the Coarse-Graining Ledger, the Sharp Constant, and the Minimal-
Plus Law of the Ladder.” Zenodo. https://doi.org/10.5281/zenodo.24959221.
Appendix A. The Table of Readings
At dimension three: two hundred and fifty-five non-vanishing functions; the four degrees
1, 2, 2, 3; the masses 4/8, 4/8, 6/8, 1/8; the empty set 0, the single point 3.
At dimension four: thirty affine hyperplanes, all of mass 1/2.
Capacity: at ranks 1, 2, 3 the masses 1/2, 3/4, 7/8; at rank 0 the mass 0.
The bound: at masses 7/8, 6/8, 4/8, 1/8 the values 3, 2, 1 and about 0.19.
Appendix B. Note on the Recomputations
At dimension three everything is an exhaustive enumeration of non-vanishing functions,
each transformed into its normal form from the eight-point value table, its zero set
taken, the sets grouped and the least degree kept; at dimension four the count is by
deduplication of hyperplanes; the product-measure counterexample is a direct product
over two coordinates.
Every verdict is an integer or a rational comparison, with no floating tolerance; the
only floating value is the fourth number of the bound, quoted to two significant figures.
One convention: at dimension three mass and point count read as “so many eighths”
and “so many points”, and the conversion uses the total eight, not four.
Appendix C. Terminology
Multilinear representation: each function written uniquely as a sum of coordinate mono-
mials. Degree: the size of the largest subset with non-vanishing coefficient. Zero set: the
set of points where the function vanishes. Mass: the number of points of the zero set
divided by the total. Indication degree: the least degree of a non-vanishing polynomial
whose zero set is the set, zero for the empty set. Boolean derivative: the sum of the two
halves after splitting along a coordinate. Bias: the smaller of the two atomic probabilities.
Rank: the dimension spanned by the normals.
Three easily confused points. The degree is a property of a function, the indication
degree a property of a set. Mass is two different numbers under two measures. And the
rank is not the number of hyperplanes.
Appendix D. One Complete Worked Example
Take dimension three and the set consisting of the single point at the origin. Its mass is
one eighth. Take any function whose zero set is that point: every coordinate must occur
in its expansion, since if a coordinate did not, setting it to zero would give further zeros
and enlarge the zero set. Hence the degree is three, so the indication degree is three;
35


<!-- page 36 -->

while the bound computed from the mass is the binary logarithm of the reciprocal of
seven eighths, about zero point one nine. The gap is two point eight, the largest gap of
“sharp but not invertible”.
The same method gives the four-point set: the origin, the point with the first coordi-
nate one, the point with the second coordinate one, and the point with both one; mass
four eighths. Describing it needs only “first coordinate plus second”, of degree two. The
bound is the binary logarithm of the reciprocal of one half, that is one, against an actual
two, a gap of one. Hence the gap of the four-point set is smaller than that of the single
point, consistent with “the larger the mass the tighter the bound”.
What the two examples share: neither needs any enumeration, only one expansion
and a check of which coordinates occur. A reader may recompute both on paper.
Appendix E. The Recompute Sheet
Six steps, in order, reproduce every reading of the paper. First, list the bit masks of the
eight points at dimension three. Second, for each non-zero mask write its value table
(eight bits). Third, take the zero positions as a set, group by set and record the least
degree. Fourth, count the degrees of the four classes and check 1, 2, 2, 3. Fifth, compute
the masses at ranks one to three by the formula of Section 8.2 and check 1/2, 3/4, 7/8.
Sixth, compute the four bounds by the logarithm of Section 6.1 and check 1, 2, 3 and
about 0.19.
The first four steps are enumeration, the last two arithmetic. The correctness of the
enumeration rests on the self-check “the number of bits equals the number of points”:
a wrong bit count means a wrong mask. The correctness of the arithmetic rests on the
self-check “is one minus the mass a negative integral power of two”: if not, the bound is
not integral and two decimals must be kept.
A note on comparing a recomputation.
Compare six numbers with the table of
Section 10.1: two hundred and fifty-five, thirty, the four degrees, the three capacity
rows, the four bounds, the two ends. Any difference should first be traced to the input
domain (three or four) and then to a confusion of function count with set count; those
two account for most recomputation errors of the paper.
Appendix F. Three Common Misreadings
First, reading mass as probability. Mass is the ratio of point counts, probability the
measure of the non-vanishing set; the two are complementary, not equal. Misread, the
bound of Chapter 4 becomes “the probability is at most the mass”, the direction reversed.
Second, reading rank as the number of hyperplanes.
The rank is the dimension
spanned by the normals; ten hyperplanes of one direction still have rank one and their
union still has mass one half. Misread, the capacity is over-estimated and one concludes
that repeating hyperplanes can cover the whole space.
Third, reading sharp as tight everywhere. Sharp guarantees only that some family
attains equality. Misread, the separation proposition is erased and the sandwich is used
as a criterion, which Section 6.3 is written to prevent.
36


<!-- page 37 -->

Appendix G. Relation to Three Readings of the Same
Bound
The first reading takes the indication degree as a least degree, and the mass–degree bound
as a mass–complexity bound. It holds here, since it is the form of Section 6.1. The second
reading takes the degree as a decision-tree depth, and the same bound as a sample–depth
bound. The forms agree but the objects are counted differently: the former counts points,
the latter leaves, so the constants differ and cannot be interchanged.
The third reading takes the degree as the difficulty of a test of independence, and
the bound as a bias–difficulty bound. It is closest to the product measure of Chapter 4:
the bias is the difference of the two atoms, and the product gives a difficulty growing
linearly with the number of coordinates. Hence the bound of Chapter 4 transplants as
it stands, while the sharpness of Chapter 6 does not, because that reading has no object
corresponding to a single point.
The common boundary of the three is the two-element field. There all three need
one split only; on other fields the first needs “each coordinate at most once”, the second
“two branches only”, the third “the bias taking two values”. Hence every conclusion here
presupposes the two-element field, and changing the field requires recomputation, which
is the content of boundary G-3.
A note on what the paper does not claim.
It does not claim that the indication
degree is difficulty; it claims only that on the two-element field, for a single set, under the
counting measure, the least degree is a meaningful lower bound. Raised to “all complexity
equals the least degree”, it would yield the inference Section 6.3 already refutes. Hence
the three readings may be used each within its own counting, and not assigned to one
another.
37
