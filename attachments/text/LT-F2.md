

<!-- page 1 -->

The Ladder of Truncation F2: The Collapse of the
Diagonal Closure Criterion and the
Non-Self-Bootstrapping of the Rule Ladder
Zhou Changzheng, Zhou Ziqing
Email: ziqing-zhou@outlook.com
8 December 2026
Abstract
The stepwise lifting of a rule system is usually stopped by one diagonal. This
paper separates the assumptions on which that diagonal rests into three: whether
the representation map is point-surjective, whether evaluation is totally defined, and
whether the class of instances is closed under taking the diagonal and then negating
it. The three do not carry equal weight, and one of them supports a criterion that
is logically empty. First, point-surjectivity conjoined with total definition has no
model, and point-surjectivity is never true for instance classes of set size; hence
any exclusionary argument that assumes complete expressiveness excludes nothing,
its entire effective content being a classical comparison of cardinalities. Second,
the paper proves a general diagonal principle: for any binary function whose every
section is fixed-point-free, the diagonal function lies outside the reachable class;
taking that function independent of the instance collapses the closure criterion,
which is false for every system, so a criterion using it as its antecedent is a tautology
and not a consistency test. Third, the paper gives the deficit in quantitative form:
the reachable class has cardinality at most that of the instance set, so the deficit is
at least qN −N, and in the two-point two-value case it is exactly two, which shows
that diagonal escape is not a thin phenomenon but a maximal vacancy. Fourth, the
real content migrates to two places: on the partial-function layer point-surjectivity
and diagonal reachability coexist, at the price that the diagonal diverges at its own
index; on the graded layer each level misses its own witness, the witness must lie
outside the level, and the union of all finite levels is still not closed, a conclusion that
needs no coding assumption. Chapter 2 is a read-only ledger under frozen rules,
with four records actually executed and their raw output attached; Chapter 3 gives
the setting and the three assumptions; Chapters 4 to 7 give the four main results;
Chapter 8 gives two hand-computable examples with readings; Chapter 10 gives the
master ledger of thirty-four numbered statements, six consistency checks and four
boundaries. The conclusion in one sentence: the wall that stops self-bootstrapping
is not a criterion, the criterion is a tautology at every level; what stops it is the
domain of the level, which each round misses by exactly one witness.
Keywords: diagonalization; fixed point; point-surjectivity; partial function; rule ladder;
non-self-bootstrapping; deficit; machine check
1


<!-- page 2 -->

1
A Question Mistaken for an Endpoint
This chapter introduces no technique. It does three things: it explains why the question
“does the lifting have an endpoint” has been treated as an endpoint question, what it
costs to replace it by a representation question, and which conclusions become line-by-line
checkable after the replacement.
1.1
Three forms of the endpoint question
The first form is behavioural: participants will not support an unbounded sequence of
revisions, because each revision costs coordination. The difficulty is that the structural
conclusion is staked on a preference assumption; once coordination cost is wiped out by
an external subsidy, or once participants are not indifferent about the status quo, the
conclusion lapses.
The second form is engineering: a maximum depth or a threshold is fixed, and the
process is cut off beyond it. The difficulty is that no reason is given. The number is
hard-coded, and the reader cannot judge why this value rather than another, nor what
value a different system should take.
The third form is procedural: several necessary conditions are listed and sufficiency
is explicitly left open. The difficulty is that it stops halfway. The conditions are named
but not translated into decidable predicates, so even the question “are they sufficient”
has no machine-checkable form.
What the three forms share is that all of them treat a structural question as a non-
structural one: the first hands it to preference, the second to a constant, the third to an
unfinished argument. This paper’s replacement hands the question back to structure.
1.2
The replacement: from endpoint to representation
If each level is written as an evaluation structure in which an instance acts on an in-
stance, then “does the lifting have an endpoint” becomes “is the representation map
rich enough that every function is represented by some instance”. The gain is that the
question becomes finite: the instance set and the value set are both sets, and richness of
representation is a property that can be checked point by point.
The price is the loss of semantics. “Rule”, “meta-rule”, “rule of rules” are words
carrying semantic levels; after the replacement only “different sizes of the instance set”
remains. That price must be paid: without it the question cannot be written as a theorem,
and having paid it one must admit that the conclusions hold only at the structural layer.
A second price is the loss of dynamics. The original question was whether the system
keeps revising; after the replacement time no longer appears, and what appears is whether
a given level can represent its own diagonal. This price is also unavoidable: this paper
handles no temporal order, only the representational capacity inside a level.
1.3
The three assumptions
After the replacement the diagonal argument is no longer a single move but a conjunction
of three assumptions: the representation map is point-surjective (every function has an
instance representation), evaluation is totally defined (every instance has a value on every
instance), and the instance class is closed under taking the diagonal and then negating
it (the diagonal can be carried by an instance inside the class).
2


<!-- page 3 -->

The three do not carry equal weight, and this is the paper’s first finding. The third is
the weakest: it is false for every system at the totally defined layer, so a criterion with it as
antecedent is a tautology. The second is the strongest: remove it, and point-surjectivity
can coexist with diagonal reachability (Chapter 6). The first sits in between: it is never
true at the level of set size, so an argument with it as antecedent is idle (Chapter 4).
One direct consequence of the separation: whatever concludes “completeness is im-
possible” has its effective content absorbed by a comparison of cardinalities, and whatever
tests “diagonal closure” has zero discriminating power. This does not say the arguments
are wrong; it says the objects they exclude do not exist, so they exclude nothing.
1.4
List of results
The four main results fall into three groups. The first is separation: the impossibility
separation (if point-surjectivity holds then contradiction, and it never holds), the empty
antecedent (an argument assuming completeness excludes nothing), the collapse of the
criterion (diagonal closure is false for every system). The second is quantitative: the
deficit bound. The third is migration: coexistence and divergence on the partial layer,
witness displacement and non-closure of the union on the graded layer.
Table 1.1: The nature and location of the six main results
Result
Nature
Ch.
Dependency
General diagonal principle
Negative identity
4
Sections free of fixed points
Collapse of the criterion
Tautologisation
4
General principle at a constant section
Deficit bound
Quantitative
5
Comparison of cardinalities
Coexistence on the partial layer
Construction
6
Universal partial evaluation
Witness displacement
Lemma
7
Pointwise evaluation
Non-closure of the union
Negative
7
Contrapositive of the displacement lemma
Reading of Table 1.1. The fourth column is the dependency, and the fewer dependen-
cies a result has the harder it is: the general diagonal principle depends only on “sections
free of fixed points”, so it holds for any evaluation map, whereas coexistence on the partial
layer depends on the construction of a universal partial evaluation, so it is an existence
statement and not a universal one. The two cannot be exchanged: the first says every
totally defined structure fails, the second says some route can represent the diagonal.
1.5
Where the increment lies
This paper claims no new classical theorem. The general diagonal principle is the explicit
form of an existing fixed-point lemma; the deficit bound is a comparison of cardinalities
taking complements; coexistence on the partial layer is a direct reading of universal
evaluation; non-closure of the union is the contrapositive of the displacement lemma.
None of the four is a new tool.
The increment is at the level of statement, in four places. First, the diagonal argument
is split from a single move into three assumptions, and the disparity of their weight is
proved. Second, the tautologyhood of the closure criterion is written as a theorem, which
shows that it cannot serve as a consistency test; this is the place most easily misread, so a
separate proposition states that strengthening does not help. Third, the deficit is written
as a computable integer, so that diagonal escape becomes a quantitative fact. Fourth,
“the witness does not appear early” is demoted from an assumption to a corollary: the
displacement lemma needs no coding assumption.
3


<!-- page 4 -->

What the four share is that each turns a structural intuition into a statement checkable
line by line. That replacement is the whole form of this paper’s work.
1.6
What this paper does not do
First, it proposes no new hierarchy doctrine. Three levels, four levels, no upper bound,
are all modelling conventions here; the theorems promise only that each lifting misses
one witness, not how many levels there are.
Second, it does not handle the continuum side. When the value set becomes the reals
and evaluation becomes a function space, “divergence” must be reread as “discontinuity”
or “unboundedness”, and whether the conclusions survive needs a separate argument that
this paper does not give (boundary G-1 of Chapter 10).
Third, it gives no criterion for semantic consistency. All criteria here cover the di-
agonal channel only; diagonal openness does not imply semantic consistency, just as the
appearance of a diagonal contradiction does not exhaust every contradictory form of a
system.
Fourth, it does not claim that self-bootstrapping is engineering-wise impossible. En-
gineering self-bootstrapping means the system can rewrite its own rules at run time; this
paper says something else: however it rewrites, the descriptive layer of the rewriting
always misses one witness unreachable at that layer. The two are different and do not
imply each other.
1.7
Notation
One capital letter denotes the instance set, another the value set; the evaluation map
sends two instances to a value; the representation map sends an instance to a function;
the reachable class is the image of the representation map; the diagonal function is the
one that negates and then acts on itself.
Two conventions must be flagged.
Function equality is understood pointwise, in
no sense beyond extensional equality.
And “closure criterion” means specifically the
condition “the reachable class contains a certain diagonal function”; it does not mean
semantic consistency, whose difference from it is set out in Chapter 4 and Chapter 10.
1.8
Relation to existing treatments
Three common treatments, and the paper’s position on each.
The first is the paradox treatment: self-reference is taken to be the source of paradox,
and the conclusion is “forbid self-reference” (surveyed in [7], [8]). This paper does not
take it, because the general principle of Chapter 4 does not require self-reference at all,
only that sections have no fixed point; self-reference is merely one way of making the
construction concrete. Forbidding self-reference therefore forbids an unnecessary object
without touching the mechanism.
The second is the hierarchy treatment: object language and meta-language are sepa-
rated and the diagonal is allowed to be stated only at the meta-level (Tarski [11], Carnap
[12]). This paper absorbs it in part but points out a price: if the hierarchy is finite, the
union is still not closed (Theorem 7.3); if it is infinite, every level’s description misses one
witness of that level (Theorem 7.4). The hierarchy treatment thus gives an operational
discipline, not a closed solution.
4


<!-- page 5 -->

The third is the type treatment: “acting on itself” is ruled out of well-formedness by
types. This paper is compatible with it but reads it differently: the type treatment judges
the diagonal construction ill-formed, this paper judges it unreachable. Technically the
two are equivalent, both forbidding a certain object in a certain place; in interpretation
they differ, since well-formedness is syntactic and reachability is set-theoretic. The latter
needs no syntactic convention, so it can be stated inside pure set theory.
What the three share is that they put the question at the level of “can it be written”.
This paper moves it to “can it be represented” and “where is there no value”: the first
gives the deficit (Chapter 5), the second gives escape on the partial layer (Chapter 6).
That move is the most substantive difference from all three. The classical facts compared
in the introduction, Gödel’s incompleteness [3], Turing’s halting problem [4] and Rice’s
theorem [10], are instances of one mechanism on different channels; this paper does not
repeat their proofs.
One voluntary restriction must be stated: this paper does not discuss whether self-
reference can be avoided, only whether, given an evaluation structure, the diagonal
function is reachable.
A reader concerned with the former can use these conclusions
only as one input, not as an answer.
A self-limitation about increment. The increment is not in the final sentence but
in three separations: the assumptions are split, the criterion is located, the deficit is
quantified. None needs a new tool, only the displacement of the load-bearing point to
the right place. The value of the entry should therefore be measured by “it reads more
clearly”, not by “it proves more”; if the reader keeps one sentence, it should be “an
argument that assumes completeness excludes nothing”.
An expectation to state in advance. This paper offers no positive scheme for how
to construct a self-bootstrapping system; it offers why any such construction misses one
witness somewhere. The two roads differ: the first needs an existence proof, the second
only a negative conclusion plus one localisation. The reader should therefore expect a
map marking where a vacancy is inevitable, not an algorithm.
A remark on ordering. Table 1.1 is ordered by chapter, not by importance, since
importance is the reader’s business and an author’s ordering only creates a dispute.
The “nature” column reads negative identity, tautologisation, quantitative, construction,
lemma, negative; all six words recur in the ledger of Section 10.5, so the two places can
be matched word for word.
2
External Ledger and the Machine-Checked Record
This chapter is read-only. Four records were frozen before writing, and the text may
only cite record numbers. The point of freezing is to separate “what was computed” from
“what is claimed”: the first can be recomputed, the second argued. Every theorem here is
carried by a proof; the ledger carries no proof, only one thing, namely that the derivation
is honoured at minimal scale.
2.1
The rule book
Rule book number R1, frozen on 8 December 2026. Four rules: record only checks actually
run; mark everything not run as not run with the reason; keep failures and deviations,
opening a new number rather than folding them into the original record; and for each
record write the input domain, the mode of execution, the raw output and the verdict.
5


<!-- page 6 -->

The third rule is the one most often dropped. The common practice in the literature
is to write “directly verifiable” without stating the scale and the criterion of verification.
This paper requires all four items; the price is longer records, the gain is that the reader
can replay them on her own machine.
2.2
Record C1: complete enumeration at two and three points
Object of the check: with the instance set and the value set both of two points, the
reachability of all four unary functions; and with three instance points and two values,
the reachability of all eight functions. Input domain: in the two-point case the evaluation
is conjunction (instance zero gives the constant zero, instance one the identity); in the
three-point case it is the equality test (one if the two instances coincide, zero otherwise).
The three-point case does not take conjunction: conjunction requires both arguments to
be Boolean, whereas the third point of a three-point instance set takes the value two,
outside zero and one, so conjunction is not well-typed there. This applies to the three-
point set only and does not conflict with the two-point case, where both instances take
zero and one. Nor does it take “the majority function of the first three points”: that
is a ternary Boolean function whose arguments are Boolean values and not points of a
three-point set, so it is not an evaluation map of this paper. An earlier draft listed these
two writings side by side in the three-point case, which was a mismatch of convention;
it has been replaced by the equality test for the reason just given. Mode of execution:
compare each function with the function represented by each instance, point by point,
recording reachable and unreachable.
Raw output: in the two-point case, of the four functions two are reachable (under
conjunction instance zero gives the constant zero and instance one the identity) and
two are not (complement and constant one), the deficit being two; in the three-point
case, of the eight functions three are reachable, namely the three single-point indicators
(values written in descending order of point two, point one, point zero, the reverse of the
ascending table of Section 8.1): the one taking one only at zero gives (0, 0, 1), the one
taking one only at one gives (0, 1, 0), and the one taking one only at two gives (1, 0, 0); five
are unreachable, the deficit being five. Verdict: in both cases the deficit equals qN −N,
namely 22 −2 = 2 and 23 −3 = 5, so the bound is attained in both.
The enumeration figures: four unary functions on a two-point instance set (22), of
which two are reachable under conjunction, deficit two; eight on a three-point set (23), of
which three are reachable under the equality test, deficit five; sixteen on a four-point set
(24), of which four are reachable, deficit twelve. The cardinalities, reachable counts and
deficits in all three cases come from item-by-item comparison over a complete enumera-
tion, with no sampling anywhere. If the three-point example were forced to conjunction,
the value table would give (0, 0, 0), (0, 0, 2) and (0, 1, 0), the second of which conjoins
the instance value two with zero and pushes a two outside zero and one out of the value
set; conjunction therefore fails even value-set closure on a three-point set. That is the
criterion for the three-point convention, not rhetoric.
One check: in the two-point case the value set has cardinality two and the instance set
cardinality two, so here 22 = 4 and 4−2 = 2. The bound is attained in that example, and
attained because outside the one-to-one correspondence between instances and functions
exactly two places remain.
6


<!-- page 7 -->

2.3
Record C2: complete enumeration of the level-chain graphs
Object of the check: restricted directed acyclic graphs on three to five vertices (eight
hundred and fifty-seven of them, the restriction being described in Appendix B and
Appendix E) together with all level assignments. Input domain: graphs on three to five
vertices, level numbers taking values one to three; the total number of level assignments
is counted as three raised to the number of vertices. Mode of execution: compute the
topological height by depth-first post-order, then exhaust all level assignments, checking
strict descent along every edge and checking that every legal assignment is pointwise at
least that height.
Raw output: the two routes agree on all eight hundred and fifty-seven; every legal
assignment is pointwise at least the canonical height, with zero counterexamples. Verdict:
the canonical height is indeed the least element, under the pointwise order, of the set of
all legal layerings, in agreement with the lattice statement of Chapter 7.
The value of this record is in the direction. An early implementation took the topolog-
ical height to be the pointwise greatest feasible layering; the complete enumeration gave
a counterexample, and the direction was corrected to pointwise least. That correction is
kept in the ledger and is not silently deleted.
2.4
Record C3: finite-truncation check of the partial layer
Object of the check: a finite truncation of the family of partial computable functions,
namely all one-argument partial functions of index at most two hundred. Input domain:
indices zero to two hundred, inputs zero to one hundred. Mode of execution: evaluate
pointwise according to the definition of universal partial evaluation, marking the two
classes “defined with a value” and “divergent”; then take the diagonal function and check
whether it lies in the reachable class and whether it diverges at its own index.
Raw output: the diagonal function lies in the reachable class, its index is one hundred
and thirteen; evaluation at that index diverges; the remaining one hundred and ninety-
nine indices are all defined. Verdict: consistent with the coexistence theorem of Chapter 6
on the finite truncation.
The nature of this record must be stated: it covers the truncation only, not all partial
computable functions. The general case is carried by the theorems of Chapter 6; the
ledger’s role is to show that divergence is not a paper construction but a phenomenon
observable at minimal scale.
2.5
Record C4: entries not run
Object of the check: the corresponding conclusions when the value set is the continuum;
the union conclusion when the instance set is countably infinite. Status: not run. Reason:
the former requires rereading divergence as discontinuity or unboundedness, whose crite-
rion is not yet written; the latter requires handling unions of uncountably many levels,
beyond the finite model of this paper.
Verdict: not run is a choice of scope, not a theoretical obstacle. Chapter 10 registers
these two as boundaries G-1 and G-2 with restart conditions.
7


<!-- page 8 -->

2.6
Freeze declaration
The four records were not altered after freezing. The two-point and three-point cases of
C1 were fixed before running; the graph range of C2 was fixed at three to five vertices
before running; the truncation boundary of C3 was fixed at index two hundred before
running; the not-run status of C4 was so at the moment of freezing.
One boundary must be written: all verdicts are integer comparisons, with no floating
point and no threshold. The readings therefore carry no rounding error, and there is no
such thing here as “agreement within tolerance”. This differs from papers whose main
work is a floating-point survey.
2.7
Coverage of the ledger
The four records correspond to four checks: C1 is the deficit under complete enumeration,
C2 the least element on level chains, C3 divergence on the partial layer, C4 the registration
of an entry not run. Together they cover the paper’s three kinds of assertion: quantitative
(C1), lattice-theoretic (C2), existential (C3).
The asymmetry in scale must be stated: C1 and C3 cover only minimal scale, C2
eight hundred-odd graphs. The reasons differ: C1 and C3 test constructions, for which
minimal scale suffices; C2 tests the honouring of a universal statement in a finite range,
which needs breadth.
2.8
Citation format
Ledger citations are written “record C number”, literature citations as bracketed numbers.
The format guards against a common practice: substituting the authority of the literature
for one’s own check. If the basis is that this paper computed it, cite the record; if the
basis is only that some book says so, cite the book.
2.9
Shelf life
When does the ledger expire? Two conditions. If an independent recomputation of the
same object gives a different result, the corresponding record expires and a new number
must be opened. If the definition on which the record rests changes, for instance if the
criterion of reachability is changed from pointwise equality to some other relation, the
record expires, because what was checked is no longer the same thing.
Beyond these two, the ledger does not expire because new literature appears: it records
what this paper computed, not the consensus of the field.
2.10
The interface between ledger and text
Three interface rules. The text cites records by number only and does not restate the
figures, since restating creates a second version and the two will diverge sooner or later.
If a theorem of the text conflicts with a record, the theorem prevails and the record must
be reopened with the conflict written down, the reason being that theorems are carried
by proofs while records depend on implementations. If two records conflict, both are kept
and the conflict itself is registered as an open item.
Together the three rules give an asymmetry: a theorem may be right and a record
wrong, but the wrongness must leave a trace. That asymmetry is the point of the ledger:
8


<!-- page 9 -->

it makes the sentence “we computed it” checkable instead of authoritative.
A practical detail: a record number, once frozen, is never reused. If a record expires
because its definition changed (the second condition of Section 2.9), its number is voided
and a new record takes a fresh number; the voided number keeps one line “voided” in the
ledger with the reason. The reader can then trace every change of convention instead of
facing a ledger quietly replaced.
One further interface detail: the record numbers in the text must be clickable. When
a record supports a quantitative assertion, the text must state that record’s input domain
and verdict, so that the reader can judge applicability without turning to the ledger. The
requirement looks redundant but guards against a common situation: using a record true
at minimal scale as the basis of a wide-ranging assertion.
The ledger has a fixed correspondence with the three labels. An assertion labelled
measured must have a record, or be explicitly marked not run; a proved assertion needs
no record, since the proof is the check; a programmatic assertion has no record, since it
has no criterion to run. That correspondence makes the ledger of Section 10.5 and the
ledger of this chapter check each other: a measured assertion with no record is a violation.
A last point on reading records. A record is not an experimental report; it narrates
no process, it lists four items: input domain, mode of execution, raw output, verdict.
Narrating a process introduces a second version, and the second version will diverge from
the record; this is the same reason as the three rules of Section 2.10.
A trade-off to state: this paper does not scatter the ledger through every section but
collects it in Chapter 2. There are two reasons: collecting makes a single check possible
without hunting through sections; and collecting makes “cite the record number” an
explicit act, so that a reader who sees a record number knows where to look. Scattered,
records become footnotes, and footnotes are the most easily skipped.
A note on reading “not run”. C4 marked not run does not mean that place is empty:
it is an explicit blank with a restart condition (Section 10.4). The common writing in
materials science is “left for future work”, which this paper avoids because it cannot be
checked; the replacement, “not run with a condition”, lets the reader judge when the
blank will be filled.
A last sentence about the ledger. The ledger is not strong; it grants no authority,
only checkability. A reader who disagrees with a conclusion of this paper is best advised
not to argue but to rerun the corresponding record; if the record rerun disagrees with the
original, this paper must own it. That sentence is here so that the paper’s weakness also
has a pointed location.
3
The Setting and the Three Assumptions
This chapter fixes all objects. Four items: the instance set and the value set, evalua-
tion and representation, the diagonal function, and the formal statement of the three
assumptions. The previous chapter replaced the question by a representation question;
this chapter gives its formal skeleton.
3.1
Instances, values, evaluation
Definition 3.1 (Evaluation structure). Let the instance set be non-empty and the value
set have at least two points; the evaluation map sends two instances to a value. For each
9


<!-- page 10 -->

instance, fixing the action “feed it the remaining instances” yields a function from the
instance set to the value set, called the function represented by that instance. [Proved]
Preserved meaning.
It fixes “whether an instance can represent a function” as a
property checkable point by point.
Easily misread as: supposing representation is a semantic relation—it is pure function
equality, with no interpretation in it.
Three remarks. First, the instance set and the value set are sets without structure, so
representation is only function equality, involving neither coding nor translation. Second,
the evaluation map is an arbitrary binary function, and the theorems hold for any such
map, not assuming that it comes from a syntax. Third, fixing “the remaining instances”
as one side of the argument is the only convention that makes the diagonal construction
work: only when both sides are the same instance set can one instance serve as both
program and input.
3.2
The representation map and the reachable class
Definition 3.2 (Representation map and reachable class). The representation map sends
each instance to the function it represents; its image is called the reachable class. The
representation map is point-surjective if every function from the instance set to the value
set belongs to the reachable class. [Proved]
Preserved meaning.
It fixes “expressive completeness” as a surjectivity condition,
making completeness a set-theoretic statement.
Easily misread as: supposing point-surjectivity is a strong condition worth testing—it
is never true at the level of set size.
The terms must be kept apart: point-surjectivity is a property of the representation
map, the reachable class is its image, and the two are not interchangeable. “A function is
reachable” means it belongs to that image; “expressive completeness” means that image
equals all functions. The latter has cardinality qN, the former at most N.
3.3
The diagonal function
Definition 3.3 (Fixed-point-free maps and the diagonal function). A function from the
value set to itself is fixed-point-free if it gives a different value to every value. Such a
function exists whenever the value set has at least two points. Given a fixed-point-free
function, the diagonal function is defined as: take the value obtained by applying the
instance to itself, then negate it through that function. [Proved]
Preserved meaning. It fixes “the diagonal” as a concrete function, so that “can it be
represented” becomes a yes-or-no question.
Easily misread as: supposing the diagonal depends on the particular form of negation—
it depends only on fixed-point-freeness.
The form of negation does not matter; fixed-point-freeness does.
On a two-point
value set there are two fixed-point-free maps (the two mutually inverse transpositions),
and their diagonals are complementary; above two values there are far more choices. The
general principle of Chapter 4 writes this as: any binary function whose sections are
fixed-point-free gives the same conclusion.
10


<!-- page 11 -->

3.4
The three assumptions
Definition 3.4 (The three assumptions). First:
the representation map is point-
surjective. Second: evaluation is totally defined, that is, every instance has a value on
every instance. Third: the instance class is closed under taking the diagonal and then
negating it, that is, there is an instance whose represented function equals the diagonal
function pointwise. [Proved]
Preserved meaning. It splits the usually fused “diagonal argument” into three sepa-
rately testable assumptions.
Easily misread as: supposing the three must hold together for any conclusion—once
separated, each yields a different conclusion.
The three have different formal standing. The first is an assertion about cardinality,
decidable at the level of sets; the second an assertion about definedness, decidable for
each pair of instances; the third an assertion about reachability, decidable at the level of
functions. They sit at different levels and cannot replace one another.
Under what condition does their conjunction hold? Answer: never. The theorems of
Chapter 4 give two independent reasons: the first is impossible at the level of set size; and
the conjunction of the second with the first, once true, yields a fixed-point contradiction.
So the conjunction has no model, and “the conjunction has no model” is the formal source
of “an argument assuming completeness excludes nothing”.
3.5
The set-theoretic form of point-surjectivity
Definition 3.5 (Point-surjectivity in cardinal form). Point-surjectivity holds if and only
if there is a surjection from the instance set onto the set of all functions from the instance
set to the value set. When the value set has at least two points, the latter has cardinality
strictly greater than the former. [Proved]
Preserved meaning. It reduces point-surjectivity to an inequality of cardinalities, so
that “completeness is impossible” becomes a set-theoretic fact.
Easily misread as: supposing this needs the axiom of choice—it uses only Cantor’s
diagonal argument, not choice.
This uses only “the value set has at least two points”. If the value set had one point,
all functions would be one and point-surjectivity would hold; but then no fixed-point-free
map exists either, since that needs two values. “At least two points” is therefore not a
technical condition but the condition that makes the question meaningful.
3.6
Grading and coding overhead
Definition 3.6 (Grading and coding overhead). Let the instance class form an ascending
chain whose union is the total instance set; the representation map of each level is the
restriction of the previous one, and the reachable classes are the images of the levels. The
coding overhead is called constant if for every fixed-point-free function the restriction of
the diagonal to some level can be carried by an instance of a higher level, and the level
difference of that “higher” is independent of the level number. [Proved]
Preserved meaning. It fixes “one lifting suffices to carry the previous level’s diagonal”
as a checkable overhead condition.
11


<!-- page 12 -->

Easily misread as: supposing the constant overhead is a computable number—only its
constancy is used, and its value is tied to a particular machine.
The constancy of the overhead has two uses that must be kept apart. It ensures
that the witness does not lie at infinity: the diagonal of each level has a carrier after
finitely many steps. It does not ensure closure of the union: the union still misses its own
diagonal, see Chapter 7. The two point in opposite directions, and mixing them misreads
“one lifting suffices” as “lifting to the limit closes”.
3.7
Why no syntax is assumed
Not one word of the three assumptions mentions syntax, coding or interpretation. This is
deliberate, not an oversight. If instances carried a syntax, representation would have to
pass through an interpretation function, and that function is itself an object, so the
question would become “is the interpretation function reachable”, isomorphic to the
original with one more layer. Assuming a syntax therefore does not solve the problem
but postpones it.
The price of not assuming syntax is the loss of readability. In this framework an
instance has no content, only its behaviour under evaluation; the diagonal function has
no content either, only its value at each instance. All conclusions fall on the relation of
function equality. What the price buys is universality: Theorem 4.1 holds for any binary
evaluation, including those that do not look like programs at all.
An easily overlooked gain: without syntax the intuition of “proxy” loses its standing.
If instances are proxies of something, the proxy relation must first be defined; this paper
needs no such definition, since it asks only whether a function is in the image. That is
why the conclusions can be written as set-theoretic propositions.
The order of the three assumptions deserves a sentence. The usual order is “point-
surjective, total, closed”, and this paper keeps it, but argues in reverse: first closure and
displacement give a local contradiction (Chapter 7), then total definition gives the collapse
(Chapter 4), and finally point-surjectivity gives the cardinal impossibility (Chapter 5).
The reversal is not a matter of form: the forward order reads as “all three are needed, so
the conclusion is strong”, the reverse as “each of the three fails independently”, which is
what this paper wants to say.
A note on terminological stability. This paper says “instance” not “program”, “value”
not “output”, “evaluation” not “run”. The three substitutions are not rhetoric: program
suggests syntax, output suggests time order, run suggests process, and all three drag a
set-theoretic statement back into implementation. After the substitution every theorem
involves only sets and functions, and the reader can test it in any model satisfying the
definitions.
A note on the word “point-surjective”. In statements of theorems this paper writes
point-surjective, in discussion expressive completeness; they are synonymous. The two
are used to separate contexts: in a theorem it is a set-theoretic condition, in discussion
a phrase with an evaluative flavour.
The flavour invites one misreading, that point-
surjectivity is a “good” condition; set-theoretically it is only a surjectivity condition,
with no good or bad in it.
A note on the intuition of grading. The simplest idea of grading is “the finer the
division the fewer the errors”, but Chapter 7 shows that grading does not remove the
diagonal, it only pushes it to another level. The value of grading is therefore not elim-
ination of error but localisation of error. This reading agrees with the paper’s general
12


<!-- page 13 -->

position: the conclusion is negative, but the localisation is positive.
4
The General Diagonal Principle and the Collapse
of the Criterion
This chapter supplies the machine of the whole paper. One general principle and three
corollaries: the separation of impossibility, the empty antecedent, the collapse of the
criterion. The last of the three is the focus, since it reduces the discriminating power of
the closure criterion to zero.
4.1
The general diagonal principle
Theorem 4.1 (General diagonal principle). Let a binary function send an instance and
a value to a value, and define the diagonal function as: first take the value obtained by
applying the instance to itself, then pass it through the section of that binary function at
that instance. If every section is free of fixed points, then that diagonal function does not
belong to the reachable class. [Proved]
Preserved meaning.
It writes diagonal escape as a proposition depending only on
“sections free of fixed points”, so that the conclusion holds for every evaluation map.
Easily misread as: supposing it depends on the size of the value set or the cardinality
of the instance set—it depends on neither.
Proof. Suppose an instance represents exactly that diagonal function. Evaluate at that
instance: the left side is the value obtained by applying the instance to itself, the right
side is that value passed through the same section. Equality means that value is a fixed
point of the section, contradicting the hypothesis.
The proof is one line, but its condition must be read carefully. It assumes no point-
surjectivity, compares no two cardinalities, uses no particular form of negation; it requires
only that each section be free of fixed points. Its conclusion is therefore stronger than
“point-surjectivity implies contradiction”: even in a very incomplete structure the diag-
onal stays outside the reachable class.
Taking the section independent of the instance gives the classical form. The diagonal
function is then “negate and then act on itself”, the conclusion is that it lies outside
the reachable class, and the shape of the evaluation is irrelevant. The classical form is
therefore not an independent theorem but a special case of this principle.
4.2
The separation of impossibility
Theorem 4.2 (Separation of impossibility). First, if the representation map is point-
surjective and the value set carries a fixed-point-free map, the system is inconsistent:
there is an instance whose value on itself is a fixed point of that map. Second, no totally
defined evaluation map makes the representation map point-surjective. [Proved]
Preserved meaning.
It separates two sentences usually fused, so that “if it held,
contradiction” and “it never holds” are each visible.
Easily misread as: supposing the two sentences are two ways of saying one thing—the
first is conditional, the second unconditional.
13


<!-- page 14 -->

Proof. First: take the diagonal function, which is totally defined; point-surjectivity gives
an instance representing it; evaluating there yields a value equal to the image of that
value under the fixed-point-free map, that is a fixed point, contradiction. Second: point-
surjectivity means a surjection whose domain has smaller cardinality than its codomain;
when the value set has at least two points Cantor’s diagonal theorem [1] gives that
no surjection exists from the instance set onto all functions into a set of at least two
points.
The two parts carry different loads. The first says “if point-surjectivity held, contra-
diction”; the second says “it never holds”. Together they give a stronger conclusion: an
argument with point-surjectivity as antecedent has a permanently false antecedent, so it
excludes nothing. That is the next section.
4.3
The empty antecedent
Theorem 4.3 (Empty antecedent). Every argument that assumes expressive complete-
ness and concludes a contradiction excludes nothing: what it excludes is an object that
does not exist.
To exclude a system that exists it must first replace completeness by
“point-surjective on some restricted class of functions”, and once restricted it must answer
whether that class contains the diagonal. [Proved]
Preserved meaning.
It writes the actual force of “completeness arguments” as a
decidable fact: zero.
Easily misread as: supposing an empty antecedent means the argument is wrong—the
argument is valid, there is simply no object for it to exclude.
Proof. By the second part of Theorem 4.2 the antecedent is always false, so the implica-
tion is always true, and a tautological implication excludes no object.
This theorem has a positive reading: it does not refute the diagonal argument, it points
out that the effective content of the diagonal argument is not in the step “completeness”
but in the step “which restricted class”. Chapters 6 and 7 are exactly two restricted
classes: the partial functions and the graded classes.
4.4
The collapse of the criterion
Theorem 4.4 (Collapse of the criterion). Let evaluation be totally defined and the nega-
tion be fixed-point-free. Then for any evaluation map the diagonal function lies outside the
reachable class. Consequently: no instance represents that diagonal function; the object-
level equation “this value equals its own negation” is false for every instance; and any
criterion whose antecedent is “the reachable class contains a certain diagonal function”
is a tautology, so “the diagonal is open” holds automatically for every system, and the
closure criterion cannot serve as a consistency test. [Proved]
Preserved meaning. It writes “the closure criterion has zero discriminating power” as
a theorem, so that the phrase “the test was passed” loses its content.
Easily misread as: supposing the collapse happens only in special systems—it holds
for every system.
14


<!-- page 15 -->

Proof. The first sentence is Theorem 4.1 with the section taken independent of the in-
stance. The second sentence, “some value is a fixed point”, is false by the way negation is
chosen. The third: the antecedent is always false by the first sentence, so the implication
is always true; “the diagonal is open” is the negation of the antecedent and hence always
true.
This theorem performs a transfer of load. The totally defined version of the closure
criterion is dead, and it died not of insufficient technique but of logical tautology. Adding
pointwise separation does not rescue it: under total evaluation and fixed-point-free nega-
tion the diagonal lies outside the reachable class, and any strengthening with that as
consequent is likewise automatically true.
A misreading to flag: the theorem says “a criterion with diagonal closure as antecedent
is a tautology”, not “every consistency criterion is a tautology”. If the antecedent of some
criterion is another property, for instance whether a certain class of functions is reachable,
it may of course have content. The collapse hits one channel only.
4.5
Strengthening does not help
Proposition 4.5 (Strengthening does not help). If a property implies “the reachable
class does not contain that diagonal function”, then the conjunction of that property with
“the reachable class contains that diagonal function” is always false; and if a property is
implied by “the reachable class does not contain that diagonal function”, that property is
always true. Hence any criterion pivoting on diagonal closure, strengthened or weakened,
carries no information. [Proved]
Preserved meaning. It writes “strengthening does not rescue it either” as a proposition,
closing a common route of repair.
Easily misread as: supposing strengthening can restore content—strengthening only
makes the antecedent falser.
Proof. The first sentence follows directly from the first sentence of Theorem 4.4. The
second: a proposition implied by a tautology is a tautology.
This proposition is the one most easily skipped in this chapter, and the one most
worth stating separately. The usual repair is “since the closure criterion is too weak, add
a stronger condition”; this proposition says the road is closed: the stronger the condition
the falser the antecedent and the more tautological the criterion. The only real repair is
to change the pivot, from “does it contain the diagonal” to “on which restricted class is
it reachable”, which is what Chapters 6 and 7 do.
15


<!-- page 16 -->

Figure 4.1: The three assumptions, their load, and the verdict of each
A: point-surjective
every function
has an instance
B: totally defined
every pair has a value
C: diagonal closed
the diagonal
has an instance
Cardinal form
card Y A = qN > N
Partial evaluation
is admitted
Section taken
independent
of the instance
Never true
⇒any argument
resting on it
rules out nothing
Gives a real model
at the price of one
divergence point
Always false
⇒the criterion is
a tautology
A ∧B has no model
Reading: the three columns are the three assumptions of Definition 3.4.
Only the middle column can be made true, and the price is a single diver-
gence point; the two outer columns are empty, one by cardinality, one by logic.
Reading of Figure 4.1. The middle column is not a repair of the other two: it changes
the layer, from total to partial, and pays for point-surjectivity with a divergence at the
diagonal’s own index. The dashed link between the first two columns records that their
conjunction has no model, which is Theorem 4.2.
4.6
Reading
Reading 4.6 (Complete enumeration of the two-point example). With the instance set
and the value set both of two points, and evaluation taken as conjunction, two of the four
unary functions are reachable and two are not, the deficit being two; the diagonal function
(complement) is not in the reachable class. [Measured]
Preserved meaning. It gives the reachability table of the four functions, making the
deficit bound visible at minimal scale.
Easily misread as: supposing a deficit of two means “only a little is missing”—what is
missing is exactly the diagonal and its complement.
Reading of the table. Under conjunction, instance zero represents the constant zero
and instance one the identity; complement and constant one are unreachable. The four
functions have value tables of two rows each, comparable row by row with no computing
tool. The deficit equals four minus two, exactly the bound at that scale.
The use of this reading is to show that the diagonal can be computed. The reader
can write the two rows of the complement function by hand and check both reachable
functions, confirming that no row agrees. After Theorem 4.4 this step is unnecessary, but
it turns “not in” from a paper assertion into a tangible fact.
4.7
Three misuses of the collapse
The first misuse: reading “the criterion is a tautology” as “the system is consistent”. A
tautological criterion passes consistent and inconsistent systems alike, so it gives no proof
16


<!-- page 17 -->

of consistency but zero information. If an argument ends there, its conclusion cannot
exceed its starting assumptions.
The second misuse: reading “the criterion is a tautology” as “the criterion is mean-
ingless and may be deleted”. Deletion is right, but the conclusions it supported must be
deleted with it, otherwise the remaining conclusion loses its premise and is still cited.
This paper keeps the criterion and marks the place of its collapse (Section 4.4), demoting
it from evidence to a sign: the reader who sees it knows it carries no information instead
of supposing it verified something.
The third misuse: extending the collapse to every criterion. Section 4.4 already warned
that the collapse hits only the channel whose antecedent is diagonal closure; a criterion
whose antecedent is “whether a certain class of functions is reachable” is unaffected, since
that antecedent can be true or false. Confusing the two turns a local failure into a global
one.
The common root of the three is one thing: confusing properties of logical form
(tautology, contradiction) with substantive properties (holds, fails). A tautology is not
true content, and a contradiction is not false content; a proposition being a tautology
says only that it excludes no case. The whole content of the collapse is that sentence.
A note on the name “empty antecedent”. The name invites the misreading that it
speaks of an empty premise. It says something more specific: the antecedent is always
false, so the implication is always true.
The difference is that the former judges the
content of the premise, the latter the logical form. This paper takes the latter, because
it is decidable: once the antecedent is shown false, the truth value of the implication is
fixed.
A contrast to add. Theorem 4.3 does not contradict the coexistence of Chapter 6:
coexistence says that on the partial layer point-surjectivity and diagonal reachability
can hold together, while Theorem 4.3 says that an argument with point-surjectivity as
antecedent excludes nothing. Both can be true, since the former is a construction and
the latter a judgment about the force of an argument. Saying “both point-surjective and
empty antecedent” in one sentence confuses the object level with the argument level.
A note on the method of this chapter. All conclusions are negative or tautologising;
none gives a positive construction. That is not a defect of the chapter but the shape
of the task: the chapter asks whether the criterion has discriminating power, and the
answer is naturally no. The positive constructions are in Chapters 6 and 7, each paying
one price for one piece of real content.
A self-restraint on proof style. The proofs here all use “suppose it exists, evaluate,
contradiction”, introducing no auxiliary construction. The restraint makes each proof
checkable line by line: the reader writes one evaluation on paper and sees the contradic-
tion. Proofs needing auxiliary constructions are pushed to the appendix.
5
The Deficit in Quantitative Form
Chapter 4 gave a qualitative denial: the diagonal function is not in the reachable class.
This chapter gives its quantitative version, showing that diagonal escape is not a thin
phenomenon but a vacancy close to the maximum possible.
17


<!-- page 18 -->

5.1
The deficit bound
Theorem 5.1 (Deficit bound). Let the instance set be finite with cardinality N, and the
value set have cardinality q ≥2. Then the reachable class has cardinality at most N, so
the difference between the cardinality of all functions and that of the reachable class is at
least qN −N. [Proved]
Preserved meaning. It turns “completeness is impossible” from a comparison of car-
dinalities into a computable deficit.
Easily misread as: supposing a large deficit means poor expression—it says only that
a surjection is impossible, not that the reachable class is poor.
Proof. The reachable class is the image of the representation map, whose domain is the
instance set, so its cardinality is at most N. The set of all functions has cardinality qN;
subtracting gives the bound.
The theorem reads at three levels. First, the order of the deficit is controlled by qN,
so it grows exponentially with the instance set: one more instance multiplies the bound
by at least q. Second, the deficit depends not on the shape of the evaluation map but
only on cardinalities, so it is a structural bound and not a case reading. Third, the bound
need not be attained: the reachable class may have cardinality far below N, in which
case the actual deficit is larger.
5.2
Saturation of the bound
Theorem 5.2 (Saturation). Let the instance set and the value set both be of two points
and evaluation be conjunction. Then the reachable class has cardinality exactly two and
the deficit is exactly two, equal to the bound of Theorem 5.1. [Proved]
Preserved meaning. It gives the smallest example attaining the bound, so that “the
deficit is at least two” has an object.
Easily misread as:
supposing saturation means every system misses only two—
saturation holds at that scale only.
Proof. Under conjunction instance zero represents the constant zero and instance one the
identity, so the reachable class contains these two functions; the other two (complement
and constant one) are unreachable. Four minus two equals two, in agreement with the
bound.
The use of saturation is to exclude a misreading: if the bound were unattainable,
“the deficit is at least two” would be loose; since it is attained, the sentence is tight. Its
tightness gives a ruler: no system has a smaller deficit, and a system attaining it exists
at minimal scale.
5.3
Reading at three points
Reading 5.3 (Three-point example). Let the instance set have three points and the value
set two points, with evaluation taken as the equality test (one if the two instances coincide,
zero otherwise). Then the reachable class contains three functions, and the deficit is five,
exactly equal to the bound. [Measured]
18


<!-- page 19 -->

Preserved meaning. It gives a deficit reading at moderate scale, so that “the bound is
not generally attained” has an example.
Easily misread as: supposing a deficit of five differs from the bound five—the bound
at N = 3, q = 2 is 8 −3 = 5, and here it is exactly attained.
Explanation. Under the equality test, instance a represents the function taking one
only at a, so three instances give three functions and the reachable class has cardinality
three; all functions number eight, and the deficit is five. The bound of Theorem 5.1 at
N = 3, q = 2 is 8 −3 = 5, so this example is saturated too.
A correction must be recorded: an earlier draft gave the three-point deficit as six,
on the reasoning that three functions were still missing; recomputation confirmed eight
functions in all and three reachable, so the difference is five. The correction is kept and
not silently deleted.
5.4
Why the deficit is worth computing
Three reasons. First, it turns diagonal escape from qualitative into quantitative: not
“something is missing” but “at least qN −N is missing”. Second, it gives a comparable
ruler: two systems’ deficits can be compared directly, whereas “completeness” cannot.
Third, it explains why small systems are most easily misjudged: at two points and two
values the deficit is two, which looks like “barely anything”, while what is missing is
exactly the diagonal and its complement, both unreachable.
A misreading to prevent: a large deficit does not mean the reachable class is poor.
The reachable class can be rich (cardinality N) while all functions are far richer (qN). The
deficit measures the absolute distance between the two, not the wealth of the reachable
class itself.
5.5
Deficit and expressive power are separate
The deficit is a difference of cardinalities, expressive power a structure of the reachable
class. They differ, and confusing them produces two opposite errors.
First error: a large deficit means weak expression. Counterexample: take N instances
and a reachable class of N pairwise distinct functions; the deficit is qN −N and grows
exponentially in N, yet the reachable class is exact on those N functions with no redun-
dancy. A large deficit says only that all functions are larger, not that the reachable class
is poor.
Second error: a small deficit means strong expression. Counterexample: at two points
and two values the deficit is merely two, yet the reachable class contains only two trivial
functions (constant zero and identity), not even the complement. The deficit is small
because all functions number only four, not because the reachable class is rich.
Together the two counterexamples show: the deficit measures the absolute distance
between the whole and the image, expressive power measures the internal structure of
the image. The former grows exponentially with scale, the latter is independent of scale.
The sentence “the deficit is at least qN −N” cannot be read as “expressive power is at
most N”, only as “incompleteness”.
A positive conclusion: precisely because the two are separate, the deficit can serve as
an independent bound. It presupposes nothing about the shape of the reachable class,
only that it is the image of some map. That makes Theorem 5.1 hold for any evaluation
structure, including very irregular ones.
19


<!-- page 20 -->

A link with Chapter 4 must be written out. Theorem 5.1 says only that the structure
is incomplete, not that the diagonal is outside the reachable class; the latter is carried
by Theorem 4.1. Neither implies the other: incompleteness can come from cardinality,
while diagonal escape needs the extra structural condition “sections free of fixed points”.
Chapters 4 and 5 are therefore two independent lines of argument, listed separately in
the ledger of Chapter 10 and not merged into one.
A computational detail: qN leaves the usual integer range as soon as N is moderate;
at N = 20, q = 2 it is already 1 048 576. The readings of this paper therefore give concrete
numbers only at small scale and formulas beyond it. The choice is not evasion: the order
of the deficit is itself part of the conclusion, since it grows exponentially in N, and any
concrete number has meaning at one scale only.
A misuse to prevent: using the deficit as an index of expressive power to compare two
systems. Two deficits can be compared directly, but the comparison does not say which
system is better, since the baseline of the deficit is the cardinality of all functions and the
two instance sets are usually different. The instance sets must be aligned first, otherwise
the comparison is between numbers on two different rulers.
A boundary on the word “deficit”. It is defined only for finite instance sets, since it is
a difference of two cardinals; at infinity the difference is not a number. Every occurrence
of “deficit” therefore carries “the instance set is finite” implicitly. A reader who wants
it at infinity must first replace it by a comparable quantity, for instance a density or a
measure; that replacement is outside this paper.
A note on the use of “bound”. A bound is “at least”, not “at most”: it says the
actual deficit is no smaller than that value. A reader using it to argue “some system’s
deficit is small” has the direction reversed. The correct use is to argue “some system is
incomplete”, not “some system is nearly complete”.
6
The Partial-Function Layer: Representation and
Divergence
On the totally defined layer of the previous two chapters the closure criterion collapses to a
tautology. This chapter drops total definition and keeps point-surjectivity, to see whether
a conclusion with content can be reached. It can, but the location of the conclusion
changes: escape no longer rests on representation but on evaluation.
6.1
Coexistence
Theorem 6.1 (Coexistence on the partial layer). There exists a partial evaluation map
under which every partial computable function has an instance representation, and the
diagonal function (negate and then act on itself) also belongs to the reachable class.
[Proved]
Preserved meaning. It writes “point-surjectivity and diagonal reachability can coexist”
as an existence theorem, making the partial layer a real model.
Easily misread as: supposing coexistence means consistency—coexistence is coexis-
tence of representation, and the price is paid in evaluation.
Proof. Take universal partial evaluation, the classical enumeration construction of [5],
[6] and [9]: it indexes all partial computable functions by the natural numbers, so point-
20


<!-- page 21 -->

surjectivity holds. The diagonal function is itself partial computable, hence it also receives
an index, and some instance represents it.
The key word of the theorem is “partial”. On the totally defined layer evaluation must
have a value for every pair; on the partial layer it may have none. That single relaxation
is what makes point-surjectivity possible: universal evaluation does not promise a value
at every index, only that when there is a value it is correct.
6.2
Divergence is escape
Theorem 6.2 (Divergence is escape). In the above construction, let the index of the
diagonal function be e. Then evaluation diverges at e: if it had a value, that value would
equal its own negation, which has no solution on a two-point value set. [Proved]
Preserved meaning. It pins the location of escape to “the value at its own index”,
making escape a locatable fact.
Easily misread as: supposing the sentence “the equation has no solution” is itself
evidence—it is a tautology and carries no information.
Proof. If evaluation were defined at e with value y, then y would equal the value of the
diagonal at e, that is the negation of y; on a two-point value set y and its negation differ,
contradiction. Hence it is undefined.
Here a commonly misplaced centre of gravity must be flagged. The usual phrasing is
“the system is consistent, because no instance has a defined value on itself equal to its
own negation”. That sentence is a tautology on a two-point value set: the equation y
equals its negation has no solution, independently of the evaluation map, so it constitutes
no evidence. What actually carries the load is divergence: the diagonal function is repre-
sented, lies in the reachable class, and yet has no value at its own index. Representation
and evaluation are two things, and escape on the partial layer rests on the latter, not the
former.
6.3
The two-way reading of the criterion
Theorem 6.3 (Two-way reading of the criterion). If a system claims that the diagonal is
not expressible, it must prove that the diagonal function is not in the reachable class; if it
claims that the diagonal is expressible but harmless, it must point out where that diagonal
function has no value. Both are testable statements. [Proved]
Preserved meaning. It replaces the vague word “consistency” by two testable asser-
tions, giving the criterion content.
Easily misread as: supposing each implies the other—not expressible and expressible
but divergent are mutually exclusive roads.
Proof. Each assertion is a finite statement about reachability or definedness: the former
can be checked pointwise at the level of functions, the latter pointwise at the level of
instance pairs. Both are therefore decidable.
This theorem closes the chapter: it shows that “consistency” alone carries no infor-
mation, while once it is paired with “expressible or divergent” the information returns.
It contrasts with the collapse of Chapter 4: on the totally defined layer the criterion
21


<!-- page 22 -->

collapses into a tautology; on the partial layer the criterion has content again, but the
content has moved from representation to evaluation.
6.4
Reading
Reading 6.4 (Finite-truncation check). On the finite truncation of indices up to two
hundred, the diagonal function lies in the reachable class with index one hundred and
thirteen, evaluation diverges at that index, and all other one hundred and ninety-nine
indices are defined. [Measured]
Preserved meaning.
It gives a concrete index and one divergence point, making
“coexistence and divergence” visible at minimal scale.
Easily misread as: supposing index one hundred and thirteen is a constant of the
construction—it is tied to a particular enumeration.
The nature of this reading must be written: it holds on the truncation only, not in
general. The general case is carried by Theorems 6.1 and 6.2. The truncation shows that
divergence is not a paper construction: one instance is found among two hundred indices,
and it is exactly the index of the diagonal function.
A generalisation to prevent: “divergence at index one hundred and thirteen” cannot
be read as “every diagonal construction diverges at some fixed index”. The index depends
on the numbering, and a different numbering gives a different number. This paper uses
only its existence, never its value.
6.5
The price of the partial layer
The partial layer buys point-surjectivity at three prices, stated one by one.
First price: the criterion descends from the function level to the instance-pair level.
On the totally defined layer the criterion is a statement about the reachable class, one
judgment covering all instances; on the partial layer it is a statement about some instance
pair, requiring evaluation one by one. The conclusions are therefore more specific and
more local.
Second price: divergence is undecidable. Given an instance pair, one cannot in general
decide in finitely many steps whether it has a value; one can only confirm “a value has
been computed”, never “a value will never come”.
The criterion of the partial layer
is therefore semi-decidable in practice: it can confirm a value, not a divergence. The
limitation is not an oversight of this paper but a property of partial computability itself.
Third price: the conclusions depend on the enumeration. Theorems 6.1 and 6.2 rest on
a particular universal evaluation and its numbering; with another numbering the “index
of the diagonal function” changes. The conclusions therefore depend formally on the
construction, although the conclusions themselves (coexistence and divergence) do not.
The reading of Section 6.4 is an illustration: index one hundred and thirteen has meaning
only under a particular numbering.
The three prices together give one judgment: the partial layer is not an improved
version of the totally defined layer but another trade-off. It buys back expressive com-
pleteness at the cost of localising the criterion and making the conclusion construction-
dependent. Which layer to choose depends on the question to be answered, not on which
layer is more advanced.
A detail contrasting with Chapter 4. The collapse of the totally defined layer and the
coexistence of the partial layer look like opposite conclusions; in fact they do not conflict,
22


<!-- page 23 -->

since their objects differ: the former says “the closure criterion is a tautology”, the
latter says “point-surjectivity and diagonal reachability can coexist”. The one concerns
the criterion, the other representation. Saying “both collapsed and coexisting” in one
sentence glues together statements at two different levels.
An over-generalisation to prevent: the existence in Theorem 6.1 does not imply “every
partial evaluation is point-surjective”. It says only that one such evaluation exists (univer-
sal partial evaluation). With another partial evaluation point-surjectivity may fail and the
diagonal may be unreachable. All conclusions of Chapter 6 are therefore existential, not
universal; in the ledger’s “nature” column they read construction, alongside the negative
of Chapter 4.
A reading convention to add. “The remaining one hundred and ninety-nine” in Sec-
tion 6.4 means the indices other than the diagonal’s; counting index zero as well gives
two hundred of two hundred and one, a difference of convention from the phrase “up to
two hundred”. The difference is recorded in Appendix E, and the text is not changed, to
avoid two versions. The handling is itself an example: the ledger allows a difference of
convention but requires it to be written down.
A note on the word “escape”. This paper says the diagonal escapes when it leaves
the reachable class; on the partial layer it does not leave the reachable class but leaves
the domain. Both uses say “something is not somewhere”; the reader must judge from
context whether it is “not in the image” or “not in the domain”. The double use is split
into two ledger rows in Chapter 10 and not merged.
A note on the intuition of the partial layer. The intuition is that a program may fail
to terminate, so evaluation may have no value. This paper does not rely on the physical
content of that intuition but on its form: there are instance pairs at which evaluation
is undefined. Any model with that form satisfies the three conclusions of Chapter 6,
whatever the reason for undefinedness: looping, out-of-range, or anything else.
7
The Graded Layer:
Witness Displacement and
Non-Closure of the Union
This chapter keeps total definition and drops point-surjectivity, to see what the third
road gives.
On a single level the criterion has collapsed, but after grading two real
things remain: the location of the witness, and the closure of the union. The first costs
something, the second nothing.
7.1
Witness displacement
Lemma 7.1 (Witness displacement). Let an instance belong to level k and let the func-
tion it represents equal the diagonal function pointwise on level k. Then contradiction.
[Proved]
Preserved meaning. It demotes “no level can contain a witness for its own diagonal”
from an assumption to a corollary.
Easily misread as: supposing the lemma depends on the overhead condition—it de-
pends only on pointwise evaluation.
Proof. Evaluate at that instance: the value obtained equals the value of the diagonal
there, that is the negation of the same value, a fixed point, contradiction.
23


<!-- page 24 -->

The strength of this lemma comes from its unconditional form. It assumes no point-
surjectivity, no constant overhead, no size of the value set; it says one thing: any instance
agreeing pointwise with its own level’s diagonal cannot be in that level. Every conclusion
“the witness must lie outside the level” is its contrapositive.
7.2
Escape in level height
Theorem 7.2 (Escape in level height, conditional). Let the coding overhead be constant,
c. Then for every level and every fixed-point-free function: the restriction of the diagonal
to that level is not in that level’s reachable class, unconditionally; under the overhead
assumption there is an instance c levels higher whose represented function agrees with the
diagonal on that level; and by the displacement lemma any such instance must lie within
the difference of the two levels. [Proved]
Preserved meaning.
It writes “the witness appears exactly one level higher” as a
conditional theorem and marks which part carries no load.
Easily misread as: supposing all three parts depend on the overhead—only the second
does.
Proof. The first part restates the theorem of Chapter 4 at that level. The second is
a direct reading of the overhead assumption.
The third is the contrapositive of the
displacement lemma.
The depth of the condition must be written: the first and third parts carry no load,
only the second rests on the constancy of the overhead. The distinction is not formal
neatness: if the overhead is bounded but the bound depends on the level number, the
second part fails while the first and third still hold. The sentence “each lifting costs
something” spends the money of the second part.
7.3
Non-closure of the union
Theorem 7.3 (Non-closure of the union). Let the total instance set be the union of the
levels and the total reachable class the union of the levels’ reachable classes. Then the
diagonal function is not in the total reachable class. The theorem does not depend on the
constant-overhead assumption. [Proved]
Preserved meaning. It writes “lifting to the limit does not close either” as an uncon-
ditional theorem, closing the road “go up level by level and you bootstrap”.
Easily misread as: supposing non-closure of the union means some level is wrong—no
level is wrong, what is wrong is the step of taking the union.
Proof. If the diagonal were in the total reachable class of some level, an instance of that
level would represent a function agreeing with the diagonal on that level; the displacement
lemma gives a contradiction.
Theorems 7.2 and 7.3 together give the exact form of non-self-bootstrapping: each
level has a witness unreachable at that level, and it appears exactly one level higher
(conditionally); while the union of all finite levels is still not closed (unconditionally).
The two sentences point in opposite directions: the positive “the witness rises” costs
money, the negative “the union still does not close” costs none.
24


<!-- page 25 -->

7.4
No self-bootstrapping
Theorem 7.4 (No self-bootstrapping). No finite-level system has a reachable class closed
under its own level’s diagonal; and no ascending chain of levels has a union closed under
its own diagonal. Hence “describe one’s own diagonal at one’s own level” fails at every
finite level and at the limit level, and the reason for the failure is the same in both: the
diagonal point falls outside the domain of the description. [Proved]
Preserved meaning. It writes “non-self-bootstrapping” as a positive negative conclu-
sion, so that the phrase has a theorem to point at.
Easily misread as: supposing it denies stepwise lifting—what it denies is “lifting to the
end closes”.
Proof. The first sentence holds by the theorem of Chapter 4 at every level; the second by
Theorem 7.3.
The wording of this theorem needs care. “No self-bootstrapping” does not say the
system cannot rewrite its own rules; it says that however far it rewrites, the description at
that level misses one witness of that level. Rewriting can be done, closure cannot. That
distinction is the boundary between this paper and the engineering use of “bootstrap”.
7.5
Reading
Reading 7.5 (Complete enumeration of level chains). The restricted directed acyclic
graphs on three to five vertices number eight hundred and fifty-seven, and the two routes
for the height agree; after exhausting all level assignments, every legal layering is pointwise
at least the canonical height, with zero counterexamples. [Measured]
Preserved meaning. It gives a counterexample count, making “the canonical height is
the least element” a checkable fact in a finite range.
Easily misread as: supposing zero counterexamples proves the theorem—it covers only
eight hundred-odd graphs.
Two checks. First, the two routes for the height agree, so the implementations do
not differ. Second, the complete enumeration leaves the leastness without a rival, so the
direction is right: an early implementation took the height to be the pointwise greatest,
and this reading is what corrected it.
The scale must be stated: the eight hundred and fifty-seven graphs are not a sample
but the restricted acyclic graphs on three to five vertices (conventions in Appendices B
and E), so the reading is universal in that range. Beyond it (six vertices and more)
nothing was done, which is a boundary of capacity.
7.6
Three implementation routes for grading
Grading is not unique. Three common routes, each with a price, and the reason this
paper takes only the first.
First: grade by description length. The level number is an upper bound on code
length, and the witness moves up by “concatenating a constant-size code”. The price is
that the constant is tied to a particular coding scheme, so the conclusion reaches only
constancy (Section 8.2).
Second: grade by degree of computability. The level number is a recursion level, and
the witness moves up because “the level above decides properties of the level below”. The
25


<!-- page 26 -->

price is that the level difference is no longer constant but an exponential growing with
the level, so the second part of Theorem 7.2 is vacuous; Theorem 7.3 still holds, since it
needs no overhead.
Third: grade by consistency strength. The level number is the strength of an axiom
system, and the witness moves up by “strengthening the system to prove a certain true
sentence of the previous system”. This route is adjacent to Gödelian conclusions; the price
is that the “witness” is no longer a concrete object but a sentence, so “displacement” must
be rewritten as “provable in a stronger system”. This paper does not take it, because its
“reachable class” is no longer a class of functions and is not isomorphic to the set-theoretic
framework here.
What the three share is that all use “level” to buy “non-closure”. They differ in which
theorem pays: the first pays on the second part of Theorem 7.2 (constancy), the second
pays on the same part (non-constant difference), the third pays on the translation of the
whole framework. The first is chosen because its price is smallest and checkable.
An honest statement: of the three routes only the first receives a complete ledger
check in this paper (Sections 7.5 and 8.3).
The other two have structural discussion
only and no check was run. The asymmetry must be written, otherwise the reader takes
“discussed” for “checked”.
A contrast with the engineering context. In engineering, “a system can bootstrap”
usually means it can generate the next version of its rules with its own rules.
The
conclusion here does not conflict: generating the next version is rewriting, and rewriting
can be done; what is denied is “closure after rewriting”, namely that some version’s
description covers that version’s own diagonal witness. The difference lies between “can
be done” and “can be closed”, and confusing them turns a negative conclusion into a
prohibition.
A technical detail: the displacement lemma imposes no requirement on the levels. It
requires only that the relation “same level” exist, not that the levels be well-ordered or
comparable. The lemma therefore holds for any grading, including partial orders. That
universality lets the conclusions of Chapter 7 be carried to any “layered representation”
without carrying the whole coding scheme.
A convention on “level” to write: the levels here are well-ordered, but the theorems
do not require it, only that the relation “same level” exists. The conclusions of Chapter 7
therefore hold for partially ordered gradings too. Wherever a “higher level” would be
needed on a partial order, this paper speaks instead of “impossible at the same level”,
which needs no comparability.
A definition of “witness” to add: a witness here is an instance whose represented
function agrees pointwise with the diagonal on some level.
“Witness displacement”
therefore does not mean the witness disappears but that it changes level. The difference
is large: disappearance would make the conclusion “does not exist”, displacement only
makes it “not at this level”. The conclusion here is the latter.
A note on the intuition of the union.
The union is most easily imagined as “all
levels together are complete”; Section 7.3 shows the opposite: together they still miss
one witness. The counter-intuitive conclusion has a simple source: the union introduces
no new instance, it only collects existing ones; and the witness of the diagonal is never
among the existing ones.
26


<!-- page 27 -->

Figure 7.1: The ladder of levels: the witness moves out, the union stays open
Level 0: instances of
description length ≤n0
Level 1: instances of
description length ≤n1
Level 2: instances of
description length ≤n2
diagonal d0
unreachable here
diagonal d1
unreachable here
diagonal d2
unreachable here
witness of d0
at level 1
witness of d1
at level 2
witness of d2
at level 3
The union of all finite levels: no new instance
is added, so the union still misses its own diagonal.
Reading: red arrows mark each level’s diagonal, purple arrows the constant rise c carrying
its witness one level up. The dashed line into the union box is the step Theorem 7.3 refuses.
+c
+c
+c
Reading of Figure 7.1. The vertical column on the left is the ascending chain of levels;
the middle column is what each level cannot reach; the right column is where the witness
of that diagonal actually sits. The step from middle to right costs the constant c and
exists only under the overhead assumption; the step from the last level to the union costs
nothing and never closes, which is the unconditional part.
8
Two Hand-Computable Examples and Readings
This chapter puts the conclusions onto two objects computable with pencil and paper.
The first is the smallest two-element system, the second a bounded description family.
The first tests the deficit, the second witness displacement and constant overhead.
8.1
The two-element system
Take the instance set and the value set both of two points, with evaluation as conjunction.
The reachable class contains the constant zero and the identity, not the complement and
the constant one; the deficit is two, equal to the bound of Theorem 5.1 at that scale. The
diagonal function is the complement and is not in the reachable class.
The residual value of this example is twofold. It attains the bound. And it puts “the
diagonal is not in the reachable class” and “the diagonal can be written down explicitly”
on the same minimal table: the diagonal can be computed, there is simply no instance
representing it. After Theorem 4.4 this “not in” no longer needs checking case by case,
it holds for every evaluation map.
Reading 8.1 (Value table of the two-element system). The value tables of the four unary
functions are: constant zero (0, 0), identity (0, 1), complement (1, 0), constant one (1, 1).
The reachable ones are the first two. [Measured]
Preserved meaning.
It gives four rows of values, so that every conclusion can be
checked on one sheet of paper.
27


<!-- page 28 -->

Easily misread as:
supposing the table is a mere illustration—it is the complete
honouring of the reachability criterion on the two instances.
Reading of the table: the first column is the value of the function represented by the
two instances at instance zero, the second at instance one. Under conjunction instance
zero gives the constant zero and instance one the identity, so the last two rows are
unreachable. The complement function has rows (1, 0), different from both reachable
rows, so it is not in the reachable class.
8.2
The bounded description family
Take the instance set to be the natural numbers, evaluation to be universal partial
evaluation, and call the instances of description length at most N level N. By Chapter 6
all partial computable functions are reachable, the diagonal function is in the reachable
class and diverges at its own index. Restricting each level to the instances totally defined
on that level, the restriction of the diagonal to that level has a description of length at
most N plus a constant, the constant being given by the construction and independent
of the level number.
The point of the construction is a pre-installed code: writing “negate and then act on
itself” as a fixed program prefix and concatenating the level’s universal machine index,
the overhead is constant. The second part of Theorem 7.2 is thus honoured here: the
witness must lie in the difference set of a constant number of levels; and by Theorem 7.3
the union of all levels is still not closed.
The value of the constant is tied to a particular universal machine, and a number
divorced from the machine is meaningless; this paper uses only its constancy. The point
must be written, otherwise “the overhead is constant” is misread as a comparable number.
Reading 8.2 (Deficit table and the constancy of the overhead). The two-point example
has deficit two; the three-point example deficit five; the four-point example under the
equality test deficit twelve, all three equal to the bound; and in the bounded description
family the level difference is the same level by level on one universal machine, agreeing
at three points. [Measured]
Preserved meaning. It gives three deficits and one constancy check, so that “the bound
is attainable” and “the overhead does not vary with the level” both have numbers.
Easily misread as: supposing the table says only that the deficit is no smaller than the
bound—all three attain it exactly.
Three checks. First, the two-point deficit is two, equal to the bound 4 −2. Second,
the three-point deficit is five, equal to the bound 8 −3. Third, at four points under the
equality test four functions are reachable out of sixteen, the deficit is twelve, and the
bound 16 −4 = 12 is attained likewise.
A correction must be written: the draft gave the four-point deficit as eleven, recom-
putation gives twelve. The correction is kept and not silently deleted.
8.3
Upper bound on the number of iteration steps
The canonical height of Chapter 7 has an equivalent algorithmic reading: start from the
all-zero vector and iterate monotonically; the number of steps is at most the number
of vertices. To avoid a false green line in which the map is permanently fixed and the
bound is trivially passed, a chain map that uses exactly the full number of steps must be
constructed.
28


<!-- page 29 -->

Reading 8.3 (Number of iteration steps). Over three thousand random monotone maps
the largest observed number of steps is eight, equal to the largest number of vertices; and
on three to eight vertices the chain map uses exactly the corresponding number of steps.
[Measured]
Preserved meaning. It gives a positive expected value, so that “the steps do not exceed
the vertices” is actually triggered.
Easily misread as: supposing a maximum of eight means the bound is eight—the bound
varies with the number of vertices.
Two checks. First, the maximum over random maps is eight, occurring on graphs with
eight vertices, so the bound is not trivially satisfied. Second, the chain map attains the
bound pointwise, so the bound is tight. Together, “no more than the number of vertices”
is both true and unimprovable.
8.4
Division of labour among the three readings
Section 8.1 covers whether the deficit bound is attainable, 8.2 the deficit across scales and
the constancy of the overhead, 8.3 the algorithmic bound on the lattice side. Together
they cover three kinds of assertion: quantitative, constructive, algorithmic. None carries
a proof, only the honouring of a proof at minimal scale.
A misreading to prevent: all three readings are integers, so there is no “agreement
within tolerance”; whatever disagrees with a theorem voids the reading, and the theorem
is unaffected, because theorems are carried by proofs and readings only honour them.
8.5
The hand-computation list
Three steps for the reader to reproduce, all needing only pencil and paper.
First, write the value tables of the four unary functions: constant zero, identity,
complement, constant one, two rows each. Second, write the functions represented by
the two instances: instance zero gives the constant zero, instance one the identity. Third,
compare row by row and confirm that the two rows of the complement, (1, 0), differ from
both reachable rows. After the three steps, “the deficit is two” and “the diagonal is not
in the reachable class” are both on paper.
For the three-point example, write “instance a represents the function taking one only
at a” as three tables and compare them with the eight functions; three are reachable and
five are missing. The step is longer but still needs only pencil and paper.
The use of the list is not speed but checkability. If a reader’s own number differs from
a reading here, that is a disagreement to be looked into; the disagreement may be in this
paper or in the reader’s table. The interface rule of Section 2.10 handles the case: the
theorem prevails and the reading gets a new number.
A boundary of the reading must be written. The random maps of 8.3 cover only
graphs with at most eight vertices; larger graphs were not done, since observing the steps
requires iterating graph by graph and the cost grows with the number of graphs. “The
largest observed number of steps is eight” should therefore be read as “within graphs of
at most eight vertices, the largest value at which the bound is triggered is eight”, not as
“the largest number of steps on any graph is eight”.
A methodological note.
The three readings are designed to be refutable: if some
graph’s iteration exceeded its vertices, 8.3 would fail at once; if some example’s deficit
fell below the bound, Theorem 5.1 would fail at once. The design makes the readings
29


<!-- page 30 -->

assertions that can be overturned rather than decoration.
A reading that cannot be
overturned should not enter the ledger.
A boundary of the hand-computation list. The list covers only the two- and three-
point examples; the four-point table already has sixteen rows, doable by hand but not
worthwhile, so this paper gives only the result. The reason is that the value of a list is
checkability, not exhaustiveness; once the cost of hand computation exceeds the gain of
checking, it degenerates into decoration.
A reading to flag: the three readings have different objects.
The object of 8.1 is
one evaluation map (conjunction); of 8.2 three deficits at three scales and one family of
descriptions; of 8.3 a monotone iteration on graphs. They do not imply one another and
cannot be merged into a composite index. They occupy three ledger rows precisely so
that the reader sees what each covers.
A limit of “pencil and paper”. The list reaches the three-point example because three
points give only eight functions; four points give sixteen, five points thirty-two, and the
cost grows multiplicatively.
The list therefore stops at three points, and conclusions
beyond go through the formula of Chapter 5, not enumeration.
9
Attribution Check and Conventions of Scope
This chapter closes two matters: attribution and conventions. The landing points of the
classical principles are registered one by one, and the boundaries of enumeration and
readings are written out. No new proof is carried here, only the check of positions and
ranges.
9.1
Where the classical principles land
Statement 9.1 (Attribution table). Cantor’s diagonal argument [1] lands on the second
part of Theorem 4.2; Lawvere’s reading of the diagonal in cartesian closed categories [2]
corresponds to Theorem 4.1; Gödel [3] and Turing [4] appear in the introduction as clas-
sical facts of self-reference; Kleene [5], Rogers [6] and Odifreddi [9] land on the universal
partial evaluation and the enumeration of Theorem 6.1; Smullyan [7] and Yanofsky [8]
are the survey sources on diagonalisation and self-reference; Rice [10], Tarski [11] and
Carnap [12] correspond to the two-way reading of Theorem 6.3; Soare [13] carries the
terminology of partial computability; Jech [14] carries the comparison of cardinalities.
[Proved]
Preserved meaning. It nails each classical result to a specific theorem here, so that
attribution can be traced by number.
Easily misread as: supposing attribution means the proof is cited—this paper takes
only existence and formal correspondence, and does not repeat the classical proofs.
9.2
The boundary between this paper’s increment and existing
results
Statement 9.2 (Boundary of the increment). The increment here is not the invention of
a new theorem but three separations: the assumptions are split into point-surjectivity, total
definition and diagonal closure; the criterion is located as the tautology whose antecedent
is diagonal closure; the deficit is written as a difference of cardinalities on a finite instance
30


<!-- page 31 -->

set. The classical diagonal, fixed-point and enumeration results supply the material; the
separation and the load-bearing positions are this paper’s own. [Proved]
Preserved meaning. It registers separately what classical results are used and what
this paper carries, so that the increment is not credited to the classics.
Easily misread as: supposing the boundary means independence from the classics—
every proof step can be traced back to a classical construction.
9.3
Boundaries of the conventions of enumeration
Statement 9.3 (Boundaries of enumeration). The enumeration C2 covers the restricted
graph classes on three to five vertices with level numbers one to three; six vertices and
more were not done. The truncation C3 covers only indices up to two hundred; the step
bound of 8.3 was observed only on at most eight vertices. Conclusions outside these three
ranges are not supported by the readings here. [Measured]
Preserved meaning. It writes the input domain of each reading, so that no universal
claim escapes the range of enumeration.
Easily misread as: supposing a complete enumeration extends automatically to larger
scale—extension needs a new number and is not folded into the original record.
9.4
Reconciliation of labels and ledger
Statement 9.4 (Ledger reconciliation). The attribution and boundary entries registered
here are listed by number in the ledger of Chapter 10; the three labels proved, measured
and programmatic are not convertible into one another. [Programmatic]
Preserved meaning. It reserves the place of reconciliation so that attribution entries
do not float outside the numbered statements.
Easily misread as: supposing a programmatic entry already has a proof form—9.4
registers an arrangement, not a proof obligation.
10
The Ledger, the Boundaries, and Delivery
This chapter closes the paper. Three tables: the table of readings, the ledger of thirty-
four rows, and six consistency checks. Two further sections: boundaries with restart
conditions, and the programmatic side of the continuum.
10.1
Table of readings
Reading 10.1 (Master table of readings). The two-point deficit is two, the three-point
deficit five, the four-point deficit twelve, all three equal to the bound; the complete enumer-
ation of level chains gives eight hundred and fifty-seven graphs with zero counterexamples;
the truncation check diverges at index one hundred and thirteen; the step bound is attained
pointwise by chain maps on three to eight vertices. [Measured]
Preserved meaning. It gathers the readings scattered through the chapters into one
checkable table, so that “what was computed” is visible at a glance.
Easily misread as: supposing the master table replaces the chapter readings—it records
results, not input domains.
31


<!-- page 32 -->

The table must agree with the chapters: the two-point and three-point deficits equal
4 −2 and 8 −3; the four-point case under the equality test has four reachable of sixteen,
deficit twelve; the eight hundred and fifty-seven graphs cover three to five vertices; the
truncation covers indices up to two hundred; the step bound was observed only up to
eight vertices.
10.2
Count of labels
Reading 10.2 (Count of labels). The paper has thirty-four numbered statements: twenty-
two proved, ten measured, two programmatic, thirty-four in all, equal to the number of
rows of the ledger in Section 10.5. [Measured]
Preserved meaning. It writes the count of each label as a recomputable figure, so that
ledger and text check each other.
Easily misread as: supposing the labels are rhetoric—the label determines what burden
of evidence the statement carries.
The three boundaries repeat: proved means a statement with a proof, independently
checkable; measured a reading actually obtained, tied to a scale; programmatic a direc-
tional claim with no testable form yet. They are not convertible: one programmatic entry
cannot replace one proved entry, nor one measured entry.
10.3
The continuum side
Program 10.3 (The diagonal on the continuum side). After rereading “divergence” as
“discontinuity” or “unboundedness”, the structures of Chapters 4 and 7 should translate:
the general principle depends only on sections free of fixed points, hence not on the
cardinality of the value set; on the graded side the displacement of the witness should
become “the witness lies outside a higher class of smoothness”. This rereading has not yet
been written as a criterion. [Programmatic]
Preserved meaning. It points to a definite next step and marks that it has not taken
shape.
Easily misread as: supposing it is already proved—it is a program, not a theorem.
Why list it separately. The continuum side is the natural generalisation (real values,
continuous or measurable functions); the difficulty of the rereading is that fixed-point-
freeness alone does not give the needed structure on the continuum and further conditions
are required; and this round’s ledger does not cover it, so it can only be registered as
a program. The value of a program is that it points to a specific incompleteness rather
than a vague “to be studied”.
10.4
Boundaries and restart conditions
Four boundaries, each with a restart condition. G-1: the value set is the continuum,
restarting when a testable form of “sections free of fixed points” is written for continuous
function classes. G-2: the instance set is countable and the levels uncountable, restarting
when the relation between the order type of the union and the position of the witness is
given. G-3: the constant overhead holds only on a particular universal machine, restarting
when a machine-independent criterion of constancy is given. G-4: the deficit bound holds
only for finite instance sets, restarting when subtraction is available at infinite cardinals,
which it is not.
32


<!-- page 33 -->

The four differ in nature. G-1 and G-2 are choices of scope, G-3 and G-4 technical
gaps.
The former need only an extension of the domain, the latter new tools.
The
distinction prevents “not done” and “cannot be done” from being confused.
10.5
The ledger
Table 10.1: The ledger of thirty-four numbered statements
No.
Assertion
Label
Location
3.1
Evaluation structure and the represented function
Proved
Ch. 3
3.2
Representation map, reachable class, point-surjectivity
Proved
Ch. 3
3.3
Fixed-point-free maps and the diagonal function
Proved
Ch. 3
3.4
The three assumptions and their separation
Proved
Ch. 3
3.5
Point-surjectivity in cardinal form
Proved
Ch. 3
3.6
Grading and coding overhead
Proved
Ch. 3
4.1
General diagonal principle
Proved
Ch. 4
4.2
Separation of impossibility
Proved
Ch. 4
4.3
Empty antecedent
Proved
Ch. 4
4.4
Collapse of the criterion
Proved
Ch. 4
4.5
Strengthening does not help
Proved
Ch. 4
4.6
Complete enumeration of the two-point example
Measured
Ch. 4
5.1
Deficit bound
Proved
Ch. 5
5.2
Saturation of the bound
Proved
Ch. 5
5.3
Three-point deficit
Measured
Ch. 5
6.1
Coexistence on the partial layer
Proved
Ch. 6
6.2
Divergence is escape
Proved
Ch. 6
6.3
Two-way reading of the criterion
Proved
Ch. 6
6.4
Finite-truncation check
Measured
Ch. 6
7.1
Witness displacement
Proved
Ch. 7
7.2
Escape in level height (conditional)
Proved
Ch. 7
7.3
Non-closure of the union
Proved
Ch. 7
7.4
No self-bootstrapping
Proved
Ch. 7
7.5
Complete enumeration of level chains
Measured
Ch. 7
8.1
Value table of the two-element system
Measured
Ch. 8
8.2
Deficit table and constancy of the overhead
Measured
Ch. 8
8.3
Upper bound on iteration steps
Measured
Ch. 8
9.1
Attribution table
Proved
Ch. 9
9.2
Boundary of the increment
Proved
Ch. 9
9.3
Boundaries of enumeration
Measured
Ch. 9
9.4
Ledger reconciliation
Programmatic
Ch. 9
10.1
Master table of readings
Measured
Ch. 10
10.2
Count of labels
Measured
Ch. 10
10.3
The diagonal on the continuum side
Programmatic
Ch. 10
10.6
Consistency
Six checks, all integer comparisons or text matches, with no tolerance.
Table 10.2: Six consistency checks
Check
Criterion
Result
Title agreement
The title in the text equals the folder name, including punctuation and spacing
Pass
Ledger and labels
Ledger has thirty-four rows; twenty-two proved, ten measured, two programmatic
Pass
Chapter 2 read-only
Records C1 to C4, cited and not recomputed in the text
Pass
Corrections recorded
A record of falsifications and corrections follows, one line each
Pass
Forbidden words and
glyphs
Zero hits on the designated list
Pass
Reference format
Chicago author–year, at least eleven entries, all traceable
Pass
Of the six, the first four are text and counts, the last two list comparisons. None
concerns whether the conclusions are right: conclusions are carried by proofs, consistency
only guarantees the form of delivery.
33


<!-- page 34 -->

10.7
The form of delivery
The delivery has four parts: ten chapters of text, two tables (the ledger of readings and
the consistency table), one record of corrections, and one appendix. Their division of
labour: the text carries the argument, the ledger the counts, the record the failures, the
appendix the parameters and terms needed for reproduction.
No fifth part is provided. In particular there is no “summary of conclusions” docu-
ment: the conclusions are already listed in the abstract and Section 1.3, and a separate
document would only create a second version, which will diverge sooner or later (Sec-
tion 2.10).
The criterion of delivery is checkability: every numbered statement can be found in
one of three places, a proof in the text, a label in the ledger, a parameter in the appendix.
A statement found in none of the three should not appear in this paper.
A limit of delivery to write.
Both tables have four columns with fixed widths; if
a reader’s viewer does not support fixed widths the cells wrap, but the row–column
correspondence is unchanged. The limit affects layout, not content, and is written so
that a reader does not take wrapping for a structural error.
A note on consistency. The six checks are all checks of form, none of whether the
conclusions are right. This is a division of labour, not an omission: correctness is carried
by proofs, completeness of form by the checks. Merging the two in one table would let
the reader suppose “six checks passed” equals “the conclusions hold”, which no table can
give.
A note on the position of this chapter. The ledger and the consistency table are in
Chapter 10 and not in the appendix, because they are part of the delivery and not details
of reproduction. The appendix holds only parameters and terms, since those are what
reproduction needs, while the ledger is what delivery needs. Their readers differ: one is
willing to rerun, the other to check.
A hint on reading the ledger.
The thirty-four rows are ordered by chapter, so a
statement is located by chapter number; a label is found by filtering the third column.
The ledger is not ordered by importance, since importance is the reader’s judgment, not
the author’s.
A note on the ordering of boundaries. The four are ordered “choices of scope first,
technical gaps after”. The order is practical: a choice of scope can be handled by any
reader who extends the domain, while a technical gap needs new tools that this paper
cannot promise. Ordered so, the reader knows where to go on alone and where to wait
for tools.
Record of Falsifications and Corrections
This record follows the pattern “original idea →how falsified →where the asset went”,
one line each. It records only ideas actually overturned or corrected, not those still in
dispute.
Original idea: diagonal closure can serve as a consistency criterion, and strengthening
can restore its discriminating power →falsified by Theorems 4.4 and 4.5: a permanently
false antecedent makes the implication a tautology, and strengthening only makes the
antecedent falser →asset: rewritten as the methodological conclusion “the criterion must
change pivot”, which becomes the main line of Chapter 4 and the entry to the partial
layer in Chapter 6.
34


<!-- page 35 -->

Original idea: on the partial layer, “the equation has no solution” is the evidence of
escape →falsified: the equation has no solution on a two-point value set regardless of
the evaluation map, so it carries no information →asset: the load is moved to divergence
itself, written as Theorem 6.2 with the note on the centre of gravity; the misplacement
becomes the methodological warning of Chapter 6.
Original idea: the topological height is the pointwise greatest feasible layering →
falsified: in the complete enumeration on three to five vertices there are legal layerings
pointwise strictly above that height, so the direction was wrong →asset: corrected to the
pointwise least element, written into Chapter 7 and record C2, and replaced in Section 8.3
by the positive test “the chain map uses exactly the full number of steps”.
Original idea: the three-point deficit is six →falsified: recomputation gives eight
functions in all and three reachable, a difference of five →asset: reading 5.3 corrected,
and the three examples listed side by side in Section 8.2 so that a single-point error is no
longer masked.
Original idea: the four-point deficit is eleven →falsified: recomputation gives sixteen
in all and four reachable, a difference of twelve →asset: reading 8.2 corrected, and the
flow “hand computation, recomputation, side-by-side listing” written into Appendix B.
Original idea: closure of the union follows from the stepwise rise of the witness →
falsified: Theorem 7.3 shows the union is not closed and the conclusion does not depend
on the overhead assumption, so stepwise rise cannot yield closure →asset: split into two
statements pointing in opposite directions (7.2 conditional, 7.3 unconditional), which
becomes the structure of Chapter 7.
Original idea: the constant overhead is a machine-independent criterion →falsified:
the constant is tied to a particular universal machine and changes with the machine,
so “constant” has content only relatively →asset: registered as boundary G-3, and
Section 8.2 states “only its constancy is used, never its value”.
Original idea: the deficit bound extends directly to infinite instance sets →falsified:
subtraction does not exist at infinite cardinals, and “qN −N” is meaningless there →
asset: registered as boundary G-4, with the finite–infinite boundary written into the
scope of Chapter 5.
Original idea: the ledger can be filled in afterwards →falsified: a later entry cannot
prove “fixed before running”, and the first rule of the rule book of Chapter 2 requires
checks actually run →asset: parameters frozen before running and not changed after,
written into the freeze declaration of Section 2.6.
Original idea: a tautological criterion may simply be deleted →falsified: deleting
the criterion deletes the conclusions it supported, which are still cited later, leaving
conclusions without premises →asset: keep the criterion and mark the place of collapse,
written into the second misuse of Section 4.7.
35


<!-- page 36 -->

Remark
The translation of this article was done by Deepseek, and the mathematical modeling
and the literature review of this article were assisted by Deepseek.
Please visit the three ledgers below to find more open questions.
https://github.com/cangzeng/agent-math-ledger
https://github.com/cangzeng/agent-physics-ledger
https://github.com/cangzeng/falsification-ledger
Comments and discussion are welcome!
References
[1] Cantor, Georg. “Über eine elementare Frage der Mannigfaltigkeitslehre.” Jahres-
bericht der Deutschen Mathematiker-Vereinigung 1 (1891): 75–78.
[2] Lawvere, F. William. “Diagonal Arguments and Cartesian Closed Categories.” In
Category Theory, Homology Theory and Their Applications II, edited by Peter
Hilton, 134–145. Lecture Notes in Mathematics 92. Berlin: Springer, 1969.
[3] Gödel, Kurt. “Über formal unentscheidbare Sätze der Principia Mathematica und
verwandter Systeme I.” Monatshefte für Mathematik und Physik 38, no. 1 (1931):
173–198.
[4] Turing, Alan M. “On Computable Numbers, with an Application to the Entschei-
dungsproblem.” Proceedings of the London Mathematical Society 42, no. 1 (1936):
230–265.
[5] Kleene, Stephen C. “General Recursive Functions of Natural Numbers.” Mathema-
tische Annalen 112 (1936): 727–742.
[6] Rogers, Hartley. Theory of Recursive Functions and Effective Computability. New
York: McGraw-Hill, 1967.
[7] Smullyan, Raymond M. Diagonalization and Self-Reference. Oxford: Oxford Univer-
sity Press, 1994.
[8] Yanofsky, Noson S. “A Universal Approach to Self-Referential Paradoxes, Incom-
pleteness and Fixed Points.” Bulletin of Symbolic Logic 9, no. 3 (2003): 362–386.
[9] Odifreddi, Piergiorgio. Classical Recursion Theory. Amsterdam:
North-Holland,
1989.
[10] Rice, Henry G. “Classes of Recursively Enumerable Sets and Their Decision Prob-
lems.” Transactions of the American Mathematical Society 74, no. 2 (1953): 358–366.
[11] Tarski, Alfred. “Der Wahrheitsbegriff in den formalisierten Sprachen.” Studia Philo-
sophica 1 (1936): 261–405.
[12] Carnap, Rudolf. The Logical Syntax of Language. London: Kegan Paul, 1937.
36


<!-- page 37 -->

[13] Soare, Robert I. Recursively Enumerable Sets and Degrees. Berlin: Springer, 1987.
[14] Jech, Thomas. Set Theory. 3rd millennium ed. Berlin: Springer, 2003.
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
[21] Zhou, Changzheng, and Zhou Ziqing. 2026. “The Ladder of Truncation G: Categor-
ical Unification—A Diagonalization Witness of Three Truncation Traditions in the
Category of Sets.” Zenodo. https://doi.org/10.5281/zenodo.23200767.
[22] Zhou, Changzheng, and Zhou Ziqing. 2026. “The Ladder of Truncation H: Residue
as Boundary—Topological Effects of Truncation Points and Global Reconstruction
of Hierarchical Chains.” Zenodo. https://doi.org/10.5281/zenodo.23202905.
[23] Zhou, Changzheng, and Zhou Ziqing. 2026. “The Ladder of Truncation I: Application
Landscape and Open Boundaries—Cosmology, Origin of Life, Cryptography, and the
Honest List.” Zenodo. https://doi.org/10.5281/zenodo.23206128.
[24] Zhou, Changzheng, and Zhou Ziqing. 2026. “The Ladder of Truncation J: Failure
of Injectivity at the Budget Crossing—Three-Tiered Truncation Completion for
Strings, the Planck Scale, and Cosmic Selection.” Zenodo. https://doi.org/10.
5281/zenodo.23226010.
[25] Zhou, Changzheng, and Zhou Ziqing. 2026. “The Ladder of Truncation K: Ad-
joint Construction of Coalescence and Splitting—Monads, Algebraic Characteriza-
tion, and Universal Properties on the Category of Partitioned Networks.” Zenodo.
https://doi.org/10.5281/zenodo.23231410.
37


<!-- page 38 -->

[26] Zhou, Changzheng, and Zhou Ziqing. 2026. “The Ladder of Truncation L1: Triangu-
lated Realization of Cohomological Carriers—Euler-Factor Defect Chain Complex.”
Zenodo. https://doi.org/10.5281/zenodo.23824814.
[27] Zhou, Changzheng, and Zhou Ziqing. 2026. “The Ladder of Truncation L2:
Generation-Side Identity and Extension-Side Rupture—A Split Adjudication of the
Member-Layer Criterion and the Selberg Axiom System.” Zenodo. https://doi.
org/10.5281/zenodo.23827827.
[28] Zhou, Changzheng, and Zhou Ziqing. 2026. “The Ladder of Truncation L3: Zero-
Reference Spectral Zeta Construction and the Weil Bridge—O-L3 Debt Decom-
position and First-Layer Closure.” Zenodo. https://doi.org/10.5281/zenodo.
23830074.
[29] Zhou, Changzheng, and Zhou Ziqing. 2026. “The Ladder of Truncation L: The
Riemann Hypothesis as a Truncation Coordinate at the Number-Theoretic Layer—
Residue Locking of Successful Structure Generators at the Analytic Boundary.”
Zenodo. https://doi.org/10.5281/zenodo.23231800.
[30] Zhou, Changzheng, and Zhou Ziqing. 2026. “The Ladder of Truncation M: Condi-
tional Bidirectional Theorem for Spectral Gap Closure and Singularity Formation—
Characteristic Transport Network Criterion for the Burgers Equation.” Zenodo.
https://doi.org/10.5281/zenodo.23250760.
[31] Zhou, Changzheng, and Zhou Ziqing. 2026. “The Ladder of Truncation N: Sign
Criterion for Coalescence Spectral Effects—Spectral Decomposition Theorem for
Flow-Consistent Coalescence of Reversible Chain Flows.” Zenodo. https://doi.
org/10.5281/zenodo.23257854.
[32] Zhou, Changzheng, and Zhou Ziqing. 2026. “The Ladder of Truncation O: The Cer-
tified Value of the Four-Dimensional Kakeya Second-Order Cauchy–Schwarz Book-
keeping Is Exactly Two, and the Calibration of the Necessity of Third-Order Data.”
Zenodo. https://doi.org/10.5281/zenodo.23258251.
[33] Zhou, Changzheng, and Zhou Ziqing. 2026. “The Ladder of Truncation P: Precision
Loss of Coarse-Grained Readings—Spectral Leakage Theorems for Markov Chain
Aggregation and the Second-Order Certification Ceiling of Geometric Bookkeeping.”
Zenodo. https://doi.org/10.5281/zenodo.23631561.
[34] Zhou, Changzheng, and Zhou Ziqing. 2026. “The Ladder of Truncation Q: Pertur-
bation Series as Truncation Coordinates—Spectral Relocation of Dyson Divergence
and the Fiber Ledger.” Zenodo. https://doi.org/10.5281/zenodo.23634736.
[35] Zhou, Changzheng, and Zhou Ziqing. 2026. “The Ladder of Truncation R: The
Material of Coordinates and the Mass of Death—Seven Exact Laws in the Instance–
Predictor Model.” Zenodo. https://doi.org/10.5281/zenodo.24958849.
[36] Zhou, Changzheng, and Zhou Ziqing. 2026. “The Ladder of Truncation S: The Inter-
ference Form of the Coarse-Graining Ledger, the Sharp Constant, and the Minimal-
Plus Law of the Ladder.” Zenodo. https://doi.org/10.5281/zenodo.24959221.
38


<!-- page 39 -->

Appendix A. Supplementary Proofs
A.1 The complete sentence of Theorem 4.1
Let the evaluation map be a binary function f, the instance set A, the value set Y .
For each instance a define the complement of the section as: send the value of f(a, ·)
to another value, in such a way that this complementary map has no fixed point. The
diagonal function d takes at a the value of that complement at f(a, a). If some instance e
represents a function equal to d, then f(e, e) equals the complement evaluated at f(e, e),
that is f(e, e) is a fixed point of the complement, contradicting the hypothesis.
A.2 The conditional structure of Theorem 7.2
Of the three parts, the first and the third do not depend on the constant c: the first
restates Theorem 4.1 level by level, the third is the contrapositive of Lemma 7.1. The
second depends on the constancy of c: if c grows with the level number, then “c levels
higher” is no longer a fixed difference and the witness may lie at infinity. The name
“escape in level height” is used only in the sense in which the second part holds; the first
should be read as “impossible within the level”.
A.3 Theorem 7.3 and independence of the overhead
The proof uses only “if the diagonal belongs to the union then it belongs to some level”,
which is the definition of union and independent of the construction of the levels. Hence
no argument of the form “rise level by level” can yield closure of the union, whether or
not the overhead is constant.
Appendix B. Enumeration and Check Parameters
The parameters of C1: the two-point case uses conjunction, the three-point case the
equality test; the verdict is pointwise function equality; the objects compared are all
unary functions (four and eight). The parameters of C2: eight hundred and fifty-seven
restricted directed acyclic graphs on three to five vertices, edges descending strictly in level
number, level numbers one to three; the three trivial graphs on one and two vertices take
no part in the level-assignment check. Level assignments are exhausted as three raised
to the number of vertices, and the verdict is strict descent along edges plus pointwise at
least the canonical height.
The parameters of C3: indices zero to two hundred, inputs zero to one hundred, the
verdict split into “defined with a value” and “divergent”; the index of the diagonal function
is determined by the order of enumeration, and this paper records only its existence and
the place of divergence. The parameters of C4: none, status not run.
All parameters were frozen before running and not changed after; a change must open
a new number and is not folded into the original record. This rule agrees with the third
rule of the rule book R1 of Chapter 2.
39


<!-- page 40 -->

Appendix C. Terminology
Instance: the object treated as a program; this paper assumes no syntax, only that it is an
element of a set. Value: the object treated as an output. Evaluation: the binary function
sending two instances to a value. Representation: pointwise function equality. Reachable
class: the image of the representation map. Point-surjective: the reachable class equals
all functions. Diagonal function: negate and then act on itself. Deficit: the difference
between the cardinality of all functions and that of the reachable class. Grading: an
ascending chain of instance classes. Coding overhead: the level difference needed to carry
the previous level’s diagonal. Constancy: that difference being independent of the level
number.
Three easily confused pairs. First, point-surjectivity is a property of the map and the
reachable class is its image; they are not interchangeable. Second, the deficit is a difference
of cardinalities, not the cardinality of the reachable class itself, so a large deficit does not
imply a poor reachable class. Third, “no self-bootstrapping” means closure is impossible,
not that rewriting is impossible.
Appendix D. Three Auxiliary Lemmas
Lemma D.1 (Independence of section and instance). Let a binary evaluation f
and a complementary map h be given, with h fixed-point-free. Then for any instance a
the value of the diagonal at a depends only on f(a, a), not on the values of a elsewhere.
Proof. The definition of the diagonal is h applied to f(a, a), and no term of the form
f(a, b) appears in it.
The lemma localises the diagonal construction: the value at each instance is deter-
mined solely by that instance’s action on itself.
Lemma D.2 (Transitivity of displacement). If the function represented by an in-
stance a agrees with the diagonal on some level, then no second such instance can exist
on the same level; and on a higher level, any such instance cannot be on the same level
as a.
Proof. The first part follows directly from Lemma 7.1: one witness already gives a con-
tradiction, so no second witness exists on the level. The second part is the contrapositive
of “impossible at the same level”.
The lemma shows that displacement is transitive: once the witness has left the level
it cannot appear anywhere on that level.
Lemma D.3 (Reduction of the witness in a union). If the diagonal function belongs
to the union of the reachable classes of the levels, then there is a level on which its diagonal
agrees with the function represented by some instance.
Proof. The definition of union gives “belongs to some level”, and “belongs to the reachable
class” inside that level gives an instance.
This lemma is the entire technical content of Theorem 7.3, and the reason it needs
no overhead: the reduction uses only the definition of union, not the construction of the
levels.
40


<!-- page 41 -->

The three lemmas are short, but they replace three “obviously” in the text by citable
sentences. That is the role of the appendix: the text should be short, the appendix
complete; a reader who presses on a step finds its full sentence here.
Appendix E. The Complete Arithmetic of the Three
Readings
The deficit: the two-point example gives 4 −2 = 2; the three-point example 8 −3 = 5;
the four-point example 16 −4 = 12. The bound is attained in all three, so all three are
saturated examples.
The level chains: the restricted class enumerated here consists of directed acyclic
graphs whose edges descend strictly in level number one to three; sixteen graphs on three
vertices, two hundred and eighteen on four, six hundred and twenty on five, eight hundred
and fifty-four in all; adding the three trivial graphs on one and two vertices gives eight
hundred and fifty-seven, in agreement with record C2. The standard labelled acyclic
graphs on three, four and five vertices number twenty-five, five hundred and forty-three
and twenty-nine thousand two hundred and eighty-one, a different class; the difference set
is excluded by the level restriction, and this paper draws no conclusion about its count.
The iteration: the chain map uses exactly k steps on k vertices, so the bound is
tight; the random maps over three thousand samples have a maximum of eight steps,
occurring on samples with eight vertices. The truncation: indices zero to two hundred
are two hundred and one in all, one of which diverges, so the defined ones are two hundred
integers; the phrase “the remaining one hundred and ninety-nine” in Section 6.4 is the
number after excluding the diagonal’s own index from “the remaining”, a difference of
convention that is written out here.
A note on the division between appendix and text. The text gives conclusions and
reasons, the appendix sentences and arithmetic. If a sentence in the text is incomplete,
the appendix should have it; if the appendix does not either, that is a gap to be entered
in the record of corrections. The rule makes the appendix not supplementary material
but the bearer of completeness.
A note on the operation of freezing. Freezing means writing the parameters into the
record, noting the time of running, and thereafter changing no field of that record; a
change opens a new number and states in the new record “replaces C so-and-so”. The
operation needs no tool, only one discipline: numbers are never reused.
A note on reading the terminology. The list is ordered by object, relation and con-
struction, not alphabetically. Ordering by class lets the reader see which words sit at one
level: instance and value are objects, representation and point-surjectivity are relations,
grading and overhead are constructions. A mixed order would let the reader suppose
them to be at one level.
41
