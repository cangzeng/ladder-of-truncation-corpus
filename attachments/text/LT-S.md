

<!-- page 1 -->

The Ladder of Truncation S: The Interference Form of
the Coarse-Graining Ledger, the Sharp Constant, and
the Minimal-Plus Law of the Ladder
Zhou Changzheng, Zhou Ziqing
Email: ziqing-zhou@outlook.com
December 8, 2026
Abstract
Read the merging of nodes as the concrete form taken by a truncation operator
on a spectral line, and a quantity previously booked as a remainder appears: the
spectral leakage caused by coarse graining. This paper argues that this quantity is
not a discrepancy to be estimated but an interference quantity produced when two
channels compete for one eigenvector, and therefore has a closed form. The model
takes the symmetrised Laplacian of a reversible weighted chain; a partition splits
the space orthogonally into a cluster-constant block and a cluster-zero-sum block,
and the aggregate chain is given by the total flow between clusters; the four readings
are the original gap, the aggregate gap, the fibre gap and the leakage, each the value
of a finite-dimensional variational problem. Six main results. First, the interference
identity: for a mixed second eigenvector the two components span an invariant two-
plane, the gap equals the smaller eigenvalue of the two-by-two compression on that
plane, the leakage equals a function of the coupling angle on that plane, and leakage,
channel difference and coupling are tied by one quadratic equation. Second, the
trichotomy: the leakage vanishes exactly when the second eigenspace meets one of
the two channels, so losslessness is a shape condition, not a numerical one. Third,
the sharp constant: in the two-mode model the quadratic-form bound is always a
strict inequality, while the ratio tends to one as the coupling tends to zero, so the
constant one cannot be improved within estimates of that type; the aligned case is
the maximal case, so the conclusion holds for every mixed configuration. Fourth,
the fibre-side sandwich: the perturbation of the intra-cluster coupling is bracketed
by the smallest single-cluster fibre gap and the norm of the cross block, the width
vanishing exactly when the partition is flow-consistent. Fifth, the minimal-plus law:
the bottom gap is not the sum of the per-level leakages subtracted, but a minimal
convolution, so the total defect is decided by the dominating level alone and the
leakage of every coarser level is absorbed. Sixth, the metric dichotomy: the closed
form of the modular reading is the smaller of two extreme moduli, and whether
the merging effect differs under the two readings is decided by whether the chosen
modulus changes. All theorems are proved in full; all readings are produced twice,
by a floating-point census and by a rational path, with 630 exactly representable
samples rechecked independently along both paths, over all connected graphs and
non-trivial partitions with n at most 5, 36906 pairs in all, and no negative leakage
was recorded below the threshold 10−12. Chapter 2 is a read-only ledger under
frozen rules; Chapter 3 gives the objects and the minimal form; Chapters 4 to 8 give
1


<!-- page 2 -->

the six main results; Chapter 9 gives the master ledger of 30 numbered statements,
six consistency checks and four boundaries. The conclusion of the paper in one
sentence: what merging does to the gap is a question with an equality, and the
answer sits in the one angle for which the two channels compete.
Keywords: coarse graining; spectral gap; interference angle; minimal-plus law; metric
dichotomy; sandwich; machine checking
Introduction
Take a reversible Markov chain and merge its states into clusters according to some
partition, obtaining an aggregate chain on fewer nodes. The gap of the aggregate chain is
in general not the gap of the original: merging discards the information inside the clusters,
and what is discarded is not always small. The literature usually writes the discrepancy
as an inequality, controlling it by the norm of a residual. That has one consequence: the
discrepancy is always “at most so much”, never “equal to so much”.
The question of this paper is whether the discrepancy itself has a closed form. If it
does, every upper bound is merely a coarsening of it, and the question “can the constant
be improved” becomes “can the closed form be tightened”, which has a definite answer.
The answer is yes. The discrepancy equals a quantity decided by the coupling angle
of the second eigenvector on the two channels, and that quantity satisfies, together with
the channel difference and the coupling, one quadratic equation. This single fact explains
three phenomena at once: why the discrepancy can approach half the channel difference,
when the two channels are evenly matched; why some mergings leave the gap unchanged,
when the slow mode falls entirely inside one channel; and why the total defect of successive
mergings is not the sum of the per-level leakages, the minimal convolution eating the
leakage of the upper levels.
Each of the three phenomena previously had its own explanation, and the three
explanations were unrelated: the first used a bound on a residual norm, the second
the special case of a partition aligned with the eigenvector, the third the accumulation of
successive errors. Each explanation holds, but none gives a closed form. Once the closed
form is given, the three are derived from one machine: the interference identity gives the
first, the trichotomy the second, the minimal-plus law the third.
The paper treats three objects only. First, the symmetrised Laplacian of the original
chain, whose second eigenvalue is the gap. Second, a partition, which splits the space
orthogonally into a cluster-constant block and a cluster-zero-sum block. Third, the aggre-
gate chain, given by the total flow between clusters. On these three objects four readings
are defined: the original gap, the aggregate gap, the fibre gap, the smallest energy on the
cluster-zero-sum block, and the leakage, the smaller of the two channel readings minus
the original gap. All four readings are values of finite-dimensional variational problems,
hence numbers that can be computed exactly, not estimates.
The choice of four readings has a reason. With only the original gap and the aggregate
gap the discrepancy is a difference of two numbers, and nothing explains where it comes
from. Add the fibre gap and there is a second candidate lower bound, so the discrepancy
becomes the distance between the smaller of two candidates and the true value, which
is a selection problem. A selection problem has an equality: whichever route dominates
decides the discrepancy.
The fourth number is therefore not redundant; it turns the
discrepancy from a difference into a selection.
2


<!-- page 3 -->

The structure is as follows. Chapter 1 narrows the question and locates the increment.
Chapter 2 is a read-only ledger under frozen rules. Chapter 3 gives the three objects,
the four readings and the minimal form. Chapter 4 gives the interference identity, its
determinant form and the trichotomy. Chapter 5 gives the strictness of the quadratic
bound and the non-improvability of the constant. Chapter 6 gives the fibre-side sandwich
and the equivalent characterisation by flow consistency. Chapter 7 gives the minimal-
plus law and masking. Chapter 8 gives the closed form of the modular reading and the
metric dichotomy. Chapter 9 gives the master ledger, the consistency checks and four
boundaries.
The relation to existing work must be stated. On the spectral-graph side, the relation
between the second eigenvalue of the normalised Laplacian and connectivity or cut struc-
ture is classical, and the surveys of Chung and Mohar give a systematic treatment. On
the spectral-clustering side, the tutorial of von Luxburg sets out the uses and the limits
of coarse-grained readings clearly. On the numerical side, Temple-type lower bounds and
the perturbation theory of Kato give the standard shape of quadratic-form estimates.
The difference from this literature is the target: not what the gap implies, but what the
single operation of merging does to the gap, with an equality rather than an inequality
demanded as the answer.
Three boundaries are stated in advance. First, the paper does not claim that the
partitions with vanishing leakage form a decomposition class: vanishing leakage only
requires the second eigenspace to meet some channel, not that the cross block be zero,
so losslessness is a spectral phenomenon rather than a structural one. Second, the ladder
here requires nested levels; when two merging paths meet, the minimal-plus law fails.
Third, the census stops at n = 5; from n = 6 on only a cost estimate is given, no
enumeration.
Note. The English translation, the mathematical modelling and the literature survey used
Deepseek as an aid; the conclusions and all errors are the author’s. Further open prob-
lems are collected at https://github.com/cangzeng/agent-math-ledger, https://
github.com/cangzeng/agent-physics-ledger and https://github.com/cangzeng/
falsification-ledger; criticism and discussion are welcome.
1
A Quantity Treated as a Remainder
This chapter introduces no technique. It does one thing: explains why a quantity booked
as a remainder deserves to be asked about again, and what the price of asking again is.
1.1
Where the remainder status comes from
The discrepancy of coarse graining became a remainder because it cannot be computed
directly. Given the original chain and a partition, the spectrum of the aggregate chain
can be computed and the spectrum of the original can be computed, but the source of
the difference between them cannot be separated inside the computation: it contains
both “information inside the clusters is discarded” and “structure between the clusters is
compressed”, and the two ingredients are mixed in every spectral computation.
The consequence of inseparability is that one can only estimate. The practice in the
literature is to find a controllable quantity—a residual norm, the norm of a cross block,
an intra-cluster conductance—and to give an upper bound for the discrepancy. The role
of the bound is to guarantee that the aggregate chain does not deviate too far; the price is
3


<!-- page 4 -->

that it is forever “at most so much”. If the actual discrepancy is one tenth of the bound,
the bound still holds, but the reader cannot tell where the discrepancy is small.
There is a second source of the remainder status: the definition of the discrepancy is
itself a difference. Two numbers subtracted give a number with no independent meaning;
its meaning depends entirely on the two endpoints. To make it an interpretable quantity
one must write it as an object definable on its own, so that its value depends neither on
the order of subtraction nor on the absolute positions of the endpoints.
1.2
Two modes of control and their price
The first is norm-type control: treat the cross block as a perturbation and use perturba-
tion theory to bound the change of eigenvalues. The merit of this type is universality:
any partition can use it, and no relation between partition and eigenvector is needed.
The price is that it discards the sign: the entire information of the cross block is pressed
into one norm, whereas the discrepancy actually depends on its inner product with the
eigenvector.
The second is variational control: write the discrepancy as the difference between an
infimum over a subspace and the global infimum. This type is tighter, since it keeps the
information of the subspace. The price is that it again gives an inequality: an infimum
over a subspace is not smaller than the global infimum, the discrepancy is non-negative,
but non-negativity is not computability.
The common price of the two modes is that neither answers “how much did this
merging lose, and where”.
The norm type answers “at most how much is lost”, the
variational type “at least zero is lost”. To answer the former one needs an equality, and
an equality can only come from writing the discrepancy as an object definable on its own.
1.3
Changing the question
This paper changes the question: not what can control the discrepancy, but of which
geometric quantity the discrepancy is a function. The key to the change is to admit that
the discrepancy is the result of a selection—two channels each give a candidate lower
bound, the true value takes the smaller, and the discrepancy is the distance between the
smaller candidate and the true value. Being a selection, there is a question of which
candidate is chosen, and that question has an answer.
The second key is to admit that the discrepancy is the result of an interference. Under
the partition the second eigenvector is split in two halves, each half has an energy quotient,
and between the halves there is a coupling. The true value is neither half but the smaller
eigenvalue on that two-plane. The smaller eigenvalue of a two-plane is sensitive to the
coupling: the larger the coupling, the lower the true value and the larger the discrepancy.
The discrepancy is therefore an interference quantity, not a residual quantity.
Together the two admissions give a computable object: the discrepancy equals a
function of the coupling angle on the two-plane, and the angle is fixed by the channel
difference and the coupling. These three quantities satisfy one quadratic equation, so
knowing two gives the third. A quadratic equation is solvable, hence the discrepancy is
closed-form.
4


<!-- page 5 -->

1.4
The list of six results
The six results fall into three layers by dependence. At the bottom are the interference
identity and the minimal-plus law, two independent new machines; in the middle the
trichotomy, the sharp constant and the sandwich, which are derived from the bottom
layer or stand beside it; at the top the metric dichotomy, which is independent of the
other five.
Table 1.1: The nature and place of the six results
Result
Nature
Ch.
Depends on
interference identity
equality
4
two-plane compression
trichotomy
criterion
4
minimal form and compactness
sharp constant
equality plus limit
5
interference identity
sandwich
two-sided bound
6
compression interlacing
minimal-plus law
equality
7
stepwise induction
metric dichotomy
equality plus
criterion
8
similarity of spectra
Reading of Table 1.1. The fourth column is the dependence: the trichotomy depends
on the minimal form of Chapter 3 and on finite-dimensional compactness, the sharp
constant depends on the interference identity alone, the sandwich depends on compression
interlacing of Chapter 3, the minimal-plus law on the stepwise recursion, the metric
dichotomy on the similarity between the transition spectrum and the Laplacian spectrum.
The fewer the dependencies, the harder the conclusion; the hardest in the table are the
interference identity and the metric dichotomy, which depend on no other result.
1.5
Where the increment lies
Three of the six results have counterparts in the literature. The non-negativity of the
variational discrepancy is standard; compression interlacing is standard; the Temple-type
quadratic bound is standard. The increment of this paper lies not in these three but in
the part where they are written as equalities.
The interference identity turns “non-negative” into “equal to the smaller eigenvalue on
the two-plane”. The trichotomy turns “vanishing leakage” from a numerical condition into
a shape condition: one looks at whether the second eigenfunction is flat inside the clusters,
and need not compare three numbers. The sharp constant turns “the quadratic bound”
from “at most” into “exactly the positive root of a quadratic equation”, and thereby proves
that the constant cannot be improved. The sandwich writes the perturbation bound as
a two-sided bracket and gives a necessary and sufficient condition for zero width. The
minimal-plus law rewrites “stepwise accumulation” as a minimal convolution, and thereby
explains masking. The metric dichotomy writes “the difference of the two readings” as a
two-valued criterion: whether the chosen modulus changes.
The common point of the six rewritings: each replaces an inequality by an equality
plus a criterion. The equality gives the number, the criterion gives when it is attained.
This rewriting is the form of all the work in the paper, and it is what distinguishes it
from “a slightly tighter bound”—a bound can be tightened, but it will not become an
equality unless the object definable on its own is found.
5


<!-- page 6 -->

1.6
What this paper does not do
First, it proposes no new spectral bound. The equalities here hold on the given objects and
need no bound; a reader who wants a general upper bound may take absolute values of the
equalities, but that is not the purpose. Second, it does not claim that the partitions with
vanishing leakage form a decomposition class: losslessness is a spectral phenomenon, not
a structural one, and conflating the two yields false closure properties. Third, it does not
treat non-reversible chains: the counterpart of the modular reading in the non-reversible
case is not given. Fourth, it does not treat merging paths that meet: the minimal-plus
law requires nested levels.
Beyond the four there is one methodological restriction: the census stops at n = 5. At
n = 6 the number of pairs is about 5.4 million, still computable but no longer necessary,
since the classification conclusions are already stable at n = 5 and one more dimension
only enlarges the sample without changing the form of the conclusions. This judgement
is a cost estimate, not a theorem.
Why “leakage” rather than “gap difference” as the central word. A gap difference is
two numbers subtracted, with no meaning independent of the endpoints; leakage is an
object defined on its own, the smaller of the two channel readings minus the true value,
so it can be interpreted, decomposed and turned into a criterion. In a text whose target
is an equality the central word must be an object definable on its own, otherwise an
equality written down is only a transposition.
1.7
Notation
The paper writes n for the number of points, k for the number of clusters, λ2 for the
original gap, ˜λ2 for the aggregate gap, b for the fibre gap and ℓfor the leakage. The
relation among the four readings is ℓ= min(˜λ2, b) −λ2, given directly by the definitions
of Chapter 3 and rewritten there as a minimal form.
Two notational conventions must be flagged.
First, the tilde on ˜λ refers to the
aggregate chain and to no approximation; the aggregate gap here is an exact value,
not an estimate. Second, the symbol ℓhas nothing to do with “length”: it is the initial
of loss. The paper does not call it an error, because error suggests a true value plus a
deviation, whereas leakage is the result of a selection.
2
The External Ledger and Its Records
This chapter only reads. Four records were frozen before the writing began, and the
text may only cite record numbers. The purpose of freezing is to separate “what was
computed” from “what is claimed”: the former can be recomputed, the latter can be
disputed.
2.1
The rule book
The rule book is numbered R1 and was frozen on 7 December 2026. Four rules: record
only checks actually run; mark anything not run as not_run with the reason; keep failures
and deviations, opening a new number rather than merging them into the original record;
for each record write four items—input domain, mode of execution, raw output, verdict.
6


<!-- page 7 -->

The third rule is the one most easily ignored. The literature often says “no counterex-
ample was found in a census”, without saying what the criterion of a counterexample
was, what threshold was used, how negative instances were counted. This paper requires
the criterion to be written inside the record, so that a reader can judge whether “no
counterexample found” covers the case he cares about.
2.2
Record C1: the census from order three to order five
Object of the check: for n = 3, 4, 5, all pairs of a simple connected graph with a non-
trivial partition, and the four readings on each pair. Input domain: at n = 3 all simple
connected graphs with weights 0, 1, 2; at n = 4, 5 weights 0, 1; partitions all set partitions,
excluding the two trivial ones, the single block and the all-singletons. Mode: construct
the symmetrised Laplacian, the aggregate chain and the cluster-zero-sum compression
pair by pair, compute the four readings, floating point in double precision.
Raw output: the numbers of pairs are 12, 494, 36400 in order, 36906 in all; the
numbers of mixed pairs 6, 324, 31990, that is 50.0%, 65.6%, 87.9%; the maximal leakages
0.333333, 0.5, 0.707107; the number of negative leakages is zero in all three places.
Verdict: agreement, item by item, with the readings of Chapters 4 to 8.
One point must be written down: at n = 3 the weights go up to 2, in order to press the
parameter onto the critical surface where the two channel readings coincide. At n = 4, 5
only 0 and 1 are taken, covering combinatorial structure rather than continuous variation
of weights. The census is therefore reliable for general position, while the critical position
is supported only by hand examples.
2.3
Record C2: recomputation along two paths
Object: the difference between the floating-point and the rational readings on all exactly
representable samples. Input domain: 630 exactly representable pairs. Mode: the rational
path generates the characteristic polynomial with a symbolic library, separates all roots
by rational root isolation, obtains the aggregate spectrum from the rational characteristic
polynomial of the aggregate matrix, and subtracts two rational numbers for the leakage;
this path shares no intermediate quantity with the floating-point path.
Raw output: the maximal deviation between the two paths is zero; the minimal
leakage along the floating-point path is −1.3 × 10−15, the representation error of zero, no
pair falling below −10−12. Verdict: the paths agree, the floating-point error is below the
threshold.
The role of this record is to exclude implementation error; it is not mathematical
evidence. Even complete agreement of two paths cannot exclude both sharing one wrong
definition, so the correctness of the definition rests on the derivation of Chapter 3 alone.
2.4
Record C3: ladders and the minimal-plus law
Object: all composable merging ladders at n = 4, and the gap at every level of every
ladder. Input domain: 38 connected graphs, 13 non-trivial partitions, 684 composable
ladders. Mode: build each ladder by successive merging, compute the aggregate gap, the
fibre gap and the leakage at every level, and check the right-hand side of the minimal-plus
law level by level.
7


<!-- page 8 -->

Raw output: 2052 finite check points, maximal deviation zero. Verdict: the minimal-
plus law holds in that range. One further hand computation: the four-level ladder of the
star K(1, 4), with gaps 1, 1, 1, 8/7, fibre gaps 1, 1, 1, leakages 0, 0, 0 and total defect zero.
2.5
Record C4: what was not run
Object: the census at n = 6, and the modular reading for non-reversible chains. Status:
not_run. Reason: at n = 6 there are 203 partitions and 26704 connected graphs, about
5.4 million pairs, still computable but no longer necessary; for non-reversible chains no
closed form of the modular reading exists, and what is missing is a formula rather than
computing power.
Verdict: not running is a choice of scope, not a theoretical obstacle. The distinction
is registered in Chapter 9 as a boundary, with a restart condition.
2.6
The freezing statement
The four records were not altered after freezing. The enumeration range of C1 was fixed
before the run; the exactly-representable criterion of C2 was fixed before the run as “the
rational characteristic polynomial splits completely”; the ladder construction rule of C3
was fixed before the run as successive merging; the not-run status of C4 was as it stands
at the moment of freezing.
One boundary must be written down: all comparisons use double precision, with
thresholds 10−9 for losslessness and 10−12 for negative leakage. The readings here are
therefore not exact equalities but agreements below a threshold. This differs from papers
whose readings are mostly integer counts: there the readings are exact integers, here
floating point with an exact-path recheck.
2.7
The coverage of the ledger
The four records correspond to four modes of checking: C1 is a census, C2 a two-path
recheck, C3 a level-by-level check of a structural law, C4 a registration of what was not
run. Together they cover the three kinds of assertion in the paper: equalities, supported
by C2 and C3; criteria, supported by the shape check of C1; boundaries, registered by
C4.
The asymmetry of scale must be explained: C1 covers more than thirty-six thousand
pairs, C3 only some two thousand check points. The asymmetry is not an omission but a
difference of structure: an equality must be verified on every pair, a structural law only
on each step of the recursion.
One numerical difference must be explained: C2 covers only 630 samples while C1
covers more than thirty-six thousand pairs. The reason is that the rational path costs
an order of magnitude more than the floating-point path—the characteristic polynomial
must be generated symbolically and the roots isolated rationally—so only a part can be
rechecked exactly. The sampling is not random: it takes representatives of each order
and all critical examples, so the role of C2 is to exclude implementation error, not to
supply statistical conclusions.
8


<!-- page 9 -->

2.8
Citation format
A ledger citation is written “record C number”, a literature citation as a bracketed
number.
The format prevents a common practice: replacing one’s own check by the
authority of a reference. If the ground is that this paper computed it, write the record
number; if the ground is only that some book says so, write the reference number.
2.9
Expiry
When does the ledger expire? Two cases. First, if an independent recomputation of the
same object appears with a different result, the corresponding record expires and a new
number must be opened. Second, if a definition on which a record depends changes—for
instance if the leakage is redefined from “smaller minus true” to “true minus smaller”—the
record expires, because what was checked is no longer the same quantity.
Beyond the two, the ledger does not expire because new literature appears: the ledger
records what this paper computed, not the consensus of a field.
3
Three Objects, Four Readings and the Minimal
Form
This chapter fixes all objects. Three things: chain and Laplacian, partition and aggre-
gation, the four readings; then the leakage is rewritten from a difference into a selection.
That rewriting is the premise of every conclusion in Chapter 4, so it must be completed
immediately after the definitions.
3.1
Chain and Laplacian
Definition 3.1 (Weighted network and symmetrised Laplacian). Let the point set be
finite with n points. The weight matrix is symmetric, non-negative, with zero diagonal,
and the graph is connected. Write the degree of a point for the sum of weights leaving
it, the stationary distribution for the degree normalised to total one, and the transition
matrix for the weight divided by the degree. Then the transition matrix is irreducible and
reversible, the stationary distribution is its left eigenvector and detailed balance holds. In
the weighted inner product define the energy as one half of the sum of weight times squared
difference, and let the symmetrising map be the square root of the stationary distribution
times a function; then the energy equals the quadratic form of the symmetrised vector
under the normalised Laplacian. That matrix is real symmetric and positive semidefinite,
its spectrum starts at zero, and its second eigenvalue is the gap. [Proved]
Preserved meaning.
It fixes “the slowness of the original chain” as the infimum of a
variational problem, so that slowness becomes a computable number. Easily misread as:
taking the gap for a combinatorial quantity—it is the value of a variational problem, and
only on special graphs does it have a combinatorial expression.
Three remarks.
First, connectivity guarantees that the zero eigenvalue is simple,
hence the second eigenvalue is strictly positive. Second, symmetrisation makes “energy”
and “quadratic form” the same thing, hence the eigenvalue problem becomes a Rayleigh-
quotient problem. Third, the top of the spectrum does not exceed 2, so all eigenvalues
lie between zero and 2; this bound is used directly in the closed form of Chapter 8.
9


<!-- page 10 -->

3.2
Partition, aggregation and two subspaces
Definition 3.2 (Partition and aggregation). Take a partition of the point set with k
clusters. The cluster-constant space is the set of functions constant on every cluster, of
dimension k; the cluster-zero-sum space is its orthogonal complement, the functions whose
stationary-weighted sum vanishes on every cluster, of dimension n−k; the intersection of
the cluster-constant space with the orthogonal complement of the constants has dimension
k −1. The aggregate chain is given by the total flow between clusters: the weight between
two clusters is the sum of all ordered pairs of weights between them, the cluster mass is
the sum of degrees in the cluster, and the aggregate transition matrix is the inter-cluster
weight divided by the cluster mass. [Proved]
Preserved meaning.
It fixes “merging” as an orthogonal decomposition, so that the
consequences of merging can be read block by block.
Easily misread as: taking the
aggregate chain for an approximation—it is an exact construction, and the only price is
that the cluster-zero-sum block is discarded.
The orthogonal decomposition must be written in full: the whole space is the direct
sum of the cluster-constant space and the cluster-zero-sum space; the orthogonal comple-
ment of the constants is the direct sum of (the intersection of the cluster-constant space
with that complement) and the cluster-zero-sum block. The second decomposition carries
all the content of the chapter—it splits the “non-trivial directions” into a macroscopic
and a fibre half, and the leakage is precisely the product of their competition.
One convention: when there is one cluster the aggregate gap is set to infinity, and
when the cluster-zero-sum block is zero-dimensional the fibre gap is set to infinity. The
two conventions keep a unified formula from degenerating in the trivial cases, at the
price that readings may be infinite, so the statistics of Chapter 9 exclude both kinds of
partition.
3.3
The four readings and the leakage
Definition 3.3 (The four readings). The original gap is the second eigenvalue; the ag-
gregate gap is the second eigenvalue of the aggregate chain; the fibre gap is the infimum of
the energy over the cluster-zero-sum block; the leakage is the smaller of the two channel
readings—aggregate gap and fibre gap—minus the original gap. [Proved]
Preserved meaning. It fixes “the discrepancy” as the distance between the smaller of
two candidate lower bounds and the true value, making the discrepancy the result of a
selection. Easily misread as: taking the leakage for an error—it contains no “true value
plus deviation” structure, only “which one was chosen”.
The division of labour among the four readings must be stated. The original gap is
the global true value; the aggregate gap and the fibre gap are two candidate lower bounds,
each coming from one subspace; the leakage is the distance between the smaller candidate
and the true value. The leakage therefore measures how reluctant the chosen candidate
is, not how far the two candidates are apart.
The latter is the channel difference, a
different quantity: a large channel difference with a small leakage is common, and then
the two channels are not evenly matched at all.
10


<!-- page 11 -->

one space, two channels
cluster-constant block
dimension k
reading ˜λ2
cluster-zero-sum block
dimension n −k
reading b
orthogonal, both inside the
complement of the constants
the smaller candidate wins
true value λ2
candidate ˜λ2
candidate b
leakage ℓ
= min(˜λ2, b) −λ2
the selected route
decides the discrepancy
interference on a two-plane
u
v
θ
coupling κ, half-difference g,
tan θ = κ/g
One quantity, three faces: the same number is a remainder, a se-
lection and an angle, and only the third face has a closed form.
Figure 3.1: The four readings: the two channels are two orthogonal blocks of one space, the
leakage is the distance between the smaller candidate and the true value, and that distance is
an angle on the two-plane spanned by the two components of the second eigenvector.
3.4
Compression is aggregation
Lemma 3.4 (Compression is aggregation, and the minimal form). For a cluster-constant
function the energy equals the energy of its cluster-value vector on the aggregate chain, so
the infimum of the energy over the unit sphere of (the intersection of the cluster-constant
space with the complement of the constants) equals the aggregate gap; and the fibre gap is
not smaller than the original gap, the aggregate gap is not smaller than the original gap,
so the leakage is non-negative and equals the smaller of the two channel readings minus
the original gap. [Proved]
Preserved meaning. It writes the aggregate gap as an infimum over a compressed sub-
space, making the two channels objects of one kind. Easily misread as: taking “compres-
sion is aggregation” for an approximate equality—on cluster-constant functions it is an
exact equality.
Proof. Let the function take the value f(a) on cluster a. By the definition of energy,
summing across clusters gives the sum of inter-cluster weight times squared difference of
cluster values, while summing inside a cluster gives zero difference and no contribution;
the stationary inner product gives the sum of cluster mass times squared cluster value.
The two ends are exactly the energy and the inner product of the aggregate chain, and
taking the infimum gives the first claim. Non-negativity: the cluster-zero-sum block is
contained in the complement of the constants, and so is the intersection of the cluster-
constant space with that complement; an infimum over a larger set is not larger than
over a subset, so both inequalities hold. An algebraic rearrangement of the definition of
leakage, verified separately in the two cases where the aggregate gap is the larger and the
smaller, gives the smaller minus the original gap.
□
This lemma is the source of the phrase “two channels”: the two channels are not two
metaphors but two subspaces, each with its gap as the infimum of the energy over the
unit sphere of that subspace, and both contained in the complement of the constants,
hence neither below the global infimum. The leakage therefore has a clean reading: it is
the difference between the operation “take the smaller of the two subspace readings” and
11


<!-- page 12 -->

the operation “take the infimum over the whole space”.
3.5
Comparison and interlacing
Lemma 3.5 (Variational comparison and compression interlacing). If one real symmetric
matrix of the same order is not larger than another (the difference being positive semidef-
inite), then the k-th eigenvalue of the former is not larger than the k-th of the latter. Let
S be an m-dimensional subspace and compress the matrix to S; then the j-th eigenvalue
of the compression lies between the j-th and the (j +n−m)-th eigenvalues of the original.
[Proved]
Preserved meaning. It supplies two comparison tools that can be used repeatedly, giving
strict form to intuitions such as “enlarging the subspace can only lower the value”. Easily
misread as: taking interlacing for an exact value—it is a bracket, and the two ends
generally do not coincide.
Proof. The first half follows from the minimax principle: the k-th eigenvalue is the
minimum over all k-dimensional subspaces of the maximum of the quadratic form; the
quadratic form of the subtracted matrix is nowhere larger, so the inner maximum is not
larger, and so is the outer minimum. Second half, lower end: widening the range of the
j-dimensional subspace from inside S to the whole space can only lower the minimum.
Upper end: by the maximin form, the j-th eigenvalue of the compression is characterised
by (m−j+1)-dimensional subspaces inside S, the (j+n−m)-th eigenvalue of the original
by subspaces of the same dimension in the whole space, and widening the range cannot
lower the maximum.
□
The two tools appear once each in Chapters 5 to 8: Chapter 5 uses the comparison
for strictness, Chapter 6 the interlacing for the right end of the sandwich, Chapter 7
the comparison for the direction of the stepwise recursion, Chapter 8 the interlacing for
non-negativity of the metric dichotomy. Few tools used densely is why this chapter is
short.
The interface between the four readings and the trichotomy must be stated in advance.
The three cases of the trichotomy correspond exactly to three relative positions of the
four readings: in the first branch the aggregate channel attains the true value, in the
second the fibre channel does, in the third neither does. The trichotomy is therefore
not an extra classification; it is the trichotomy of relative positions, and this is used in
Chapter 4 as the skeleton of the proof.
3.6
Three ways of reading the leakage
By Lemma 3.4 the leakage has three equivalent readings, switched as needed later.
Reading one, remainder: the leakage is what is left after the two candidates are sub-
tracted, measuring “how much is still missing”. Reading two, selection: the leakage is the
amount by which the smaller candidate falls below the true value, measuring “which route
dominates and how reluctantly”. Reading three, equation: the leakage is the positive root
of a quadratic equation, given in Proposition 4.3 of Chapter 4.
The three are one number but three explanations.
Chapter 5 uses reading three,
since strictness requires solving the equation; Chapter 7 uses reading two, since masking
requires deciding which level dominates; the statistics of Chapter 9 compute by the
definition and classify by the selection. Switching readings does not change the number,
only what should be asked next.
12


<!-- page 13 -->

One confusion must be prevented: “dominance” in reading two is a single-level notion,
and in successive merging every level has its own dominance, not transitive between levels.
The “dominating level” of Chapter 7 refers specifically to the index attaining the minimum
in the minimal convolution, which is not the same notion as the “dominating channel” at
one level. The names are close, and mixing them derails the bookkeeping between levels.
3.7
A minimal example
Take three points in a path, the middle one joined to both ends, all weights 1, and the
partition “middle alone, the two ends together”. Then k = 2, the cluster-constant block
has dimension 2, the cluster-zero-sum block dimension 1, so the two-mode model holds.
The normalised Laplacian of the original chain has spectrum 0, 1, 2, so the original gap is
1; the aggregate chain is a two-point chain with inter-cluster weight 2 and cluster masses
2, its spectrum 0 and 2, so the aggregate gap is 2; the Rayleigh quotient of any function
on the cluster-zero-sum block is identically 2, so the fibre gap is 2. Both channel readings
equal 2 and the leakage equals 2 −1, that is 1.
The example shows three things. First, the leakage has the same dimension as the
gap, so it can exceed the common differences inside the interval from zero to two; the
bound comes from the smaller reading not exceeding 2 and the true value being non-
negative, that is at most 2, and this example attains 1. Second, when the two channel
readings coincide the leakage attains the larger value of that configuration, since the
smaller reading is at its largest while the true value is unchanged. Third, in the two-
mode model the two components are automatically the infimum vectors of their own
channels, so the alignment condition holds automatically—which is why Chapter 5 uses
the two-mode model as a test bed.
4
The Interference Identity and the Trichotomy
This chapter is the machine of the paper. The interference identity writes the leakage
as the difference of the smaller eigenvalue of a two-by-two matrix, and thereby gives a
closed form; the trichotomy turns “whether the leakage vanishes” into a linear intersection
problem, and thereby gives a criterion. The two conclusions are converse sides: one gives
the number, the other the zero set.
4.1
Two-plane compression
Let f be the unit second eigenvector, decomposed by the orthogonal splitting into a
cluster-constant component and a cluster-zero-sum component. Call f pure if one com-
ponent vanishes, mixed otherwise. Purity means the slow mode falls entirely inside one
channel; mixedness means the two channels compete for the same eigenvector.
Theorem 4.1 (Interference identity). Let f be mixed, let α and β be the energy quotients
of the two components, and let κ be the energy inner product of the two components divided
by the product of their norms. Then the original gap equals the smaller eigenvalue of the
two-by-two matrix with diagonal entries α, β and off-diagonal entry κ, that is
λ2 = α + β
2
−
v
u
u
t
 α −β
2
!2
+ κ2.
13


<!-- page 14 -->

[Proved]
Preserved meaning. It writes the gap as the smaller eigenvalue of a two-by-two matrix,
making the gap a function of the two components and one coupling.
Easily misread
as: taking this for an approximation—the two-plane is an invariant subspace, and the
equality is exact.
Proof. First the invariance. By the eigenvalue equation the Laplacian sends f to λ2f,
hence sends the two-plane spanned by the components into itself; the compression has f
as eigenvector with eigenvalue λ2. On the other hand the two-plane is contained in the
complement of the constants, so by the minimax principle λ2, being the infimum over
that complement, is not larger than any eigenvalue of the compression, hence equals its
smallest eigenvalue. Then compute the compression: in the normalised directions of the
two components the matrix entries are α, β and κ, and a symmetric two-by-two matrix
has eigenvalues the half-sum plus or minus the square root, of which the smaller is the
stated expression.
□
The content of the identity can be put in one sentence: the gap is not the smaller of
the two energy quotients but the smaller eigenvalue on the two-plane, and the difference
between the two is the interference. If κ vanishes the two-plane decouples, the gap is
exactly the smaller quotient and the leakage is zero; if κ does not vanish the gap is
pressed below the smaller quotient, and how far is decided by the ratio of κ to the
channel difference. The leakage is therefore not caused by “the two channels disagreeing”
but by “the two channels being coupled”. This distinction is the watershed between this
chapter and the common explanation: the common explanation attributes the leakage to a
misalignment of partition and eigenvector, whereas the identity shows that misalignment
by itself produces no leakage, and coupling does.
4.2
The angular form of the leakage
Write a, b for the smaller and the larger of the two channel readings, g for the half-
difference, and φ for the interference angle, whose tangent is κ/g. Call the configuration
aligned if each component is the infimum vector of its own channel, that is α equals the
aggregate gap and β the fibre gap, and the fibre gap is the larger. Under this assumption
the identity turns into the angular form.
Theorem 4.2 (Angular form of Theorem 4.1). In the aligned case the leakage equals
√g2 + κ2 −g, and also g(sec φ −1).
This form writes the leakage as a function of
one angle and one half-difference, giving it a geometric meaning; the angle is not a free
parameter, being fixed by κ and g and not independently selectable. [Proved]
Proof. Under the alignment assumption the half-difference is half the difference be-
tween the fibre gap and the aggregate gap; the first formula gives the original gap as the
aggregate gap plus g minus the square-root term, whence the leakage is the square-root
term minus g; the angular form follows from the difference-of-squares identity and the
definition of the secant.
□
In the general case the two components need not be the infimum vectors, and the
two energy quotients are then not smaller than the corresponding channel readings.
Substituting the two slacks δα and δβ and rearranging gives
ℓ=
v
u
u
t
 
g + δβ −δα
2
!2
+ κ2 −g −δα + δβ
2
,
14


<!-- page 15 -->

that is, the slacks of the channels themselves are deducted linearly while the interference
enters under a square root.
This decomposition is the whole quantitative source of
Chapters 5 and 7: Chapter 5 proves that slacks only decrease the leakage, so the aligned
case is the maximal one; Chapter 7 uses “linear deduction, square-root entry” to decide
which level dominates.
An order estimate follows: the square-root term depends on κ quadratically, so for
small κ the leakage is about κ2/(2g). The literature often takes this approximation as the
source of a bound, whereas this paper reads it as the first-order expansion of a closed form:
the expansion has an error, the closed form does not. This distinction fixes the form of
the question in Chapter 5—not “can the bound be tightened” but “can the higher-order
terms be absorbed into the constant”.
one equation
t2 + 2gt −κ2 = 0
positive root t = ℓ,
negative root discarded
κ coupling
g half-difference
ℓleakage
any two determine the third
the leakage is not an
independent degree of freedom
curve family
κ
ℓ
g small
g large
asymptote κ
small coupling: ℓ≈κ2/(2g)
ratio to one
g
ratio
ceiling = 1
κ small
constant one is optimal,
improvement comes from structure
One equation rules all three panels: the leakage, the channel
difference and the coupling are two degrees of freedom, and the sharpness
of the quadratic bound is a statement about the ratio, not the inequality.
Figure 4.1: The closed form at work: the quadratic equation ties leakage, half-difference and
coupling; the curve family shows the leakage growing with the coupling and bounded by the
asymptote κ; the ratio of the quadratic bound to the leakage climbs to the ceiling one and never
attains it.
4.3
The determinant form
Proposition 4.3 (Determinant form). In the aligned case the square of the coupling
equals the product of the leakage and the leakage plus twice the half-difference, that is, the
leakage is the unique positive root of t2 + 2gt −κ2 = 0. [Proved]
Preserved meaning. It ties the leakage, the channel difference and the coupling to one
quadratic equation, so that any two determine the third. Easily misread as: expecting
two positive roots—the two roots have opposite signs, and the positive root is unique.
Proof. The original gap is an eigenvalue of the two-by-two compression, so the de-
terminant vanishes, that is (α −λ2)(β −λ2) −κ2 = 0. Substituting the aligned values
and using “fibre gap minus original gap equals twice the half-difference plus the leakage”
gives the equation. Its two roots have opposite signs, since the half-difference is positive
and the squared coupling non-negative, and the positive root is the leakage.
□
Proposition 4.3 is the intermediate station of the paper. It ties three quantities to one
equation whose solution is closed-form. It also explains a fact previously unclear: the
leakage is not an independent degree of freedom. Once the channel difference and the
15


<!-- page 16 -->

interference angle are fixed there is no room left for the leakage; conversely, measuring
the leakage and the channel difference solves for the coupling. This “three quantities,
two degrees of freedom” structure is the premise on which Chapter 5 can discuss non-
improvability: were the leakage free to move independently, the ratio would have no
supremum to speak of.
One analytic detail: the sum of the two roots is −2g, so the positive root is strictly less
than 2g; and by the expression for the positive root the leakage increases monotonically
in κ. Together the two give a crude range for the leakage: between zero and twice the
half-difference. The range is used in the extremal example of Section 4.5: there the half-
difference vanishes, so the bound on the leakage does not come from the half-difference
but from the smaller reading itself.
4.4
The trichotomy
Theorem 4.4 (Trichotomy). Let the number of clusters be at least 2. Exactly one of
the following holds. (i) The original gap equals the aggregate gap and is not larger than
the fibre gap, and the second eigenspace meets (the intersection of the cluster-constant
space with the complement of the constants) non-trivially. (ii) The original gap equals
the fibre gap and is not larger than the aggregate gap, and the second eigenspace meets the
cluster-zero-sum block non-trivially. (iii) The original gap is strictly smaller than both
channel readings, that is the leakage is positive, and every second eigenvector is mixed.
[Proved]
Preserved meaning. It turns “whether the leakage vanishes” into a linear intersection
problem, making losslessness a shape condition rather than a numerical one. Easily mis-
read as: taking losslessness to mean the cross block vanishes—losslessness only requires
an intersection, not decoupling.
Proof. By Lemma 3.4 the original gap is not larger than either channel reading. If
equality holds and the aggregate gap is the smaller, then the original gap equals the
aggregate gap.
That gap is the infimum of the energy over the unit sphere of (the
intersection of the cluster-constant space with the complement of the constants), attained
by finite-dimensional compactness; let c be a minimiser. The energy quotient of c equals
the original gap, and the original gap is the global infimum over the complement of the
constants, so c is a global minimiser, hence an eigenvector lying in that intersection, and
the first branch holds. Conversely, if some second eigenvector lies in that intersection, its
energy quotient is not smaller than the aggregate gap and not larger than the original
gap, so equality holds and the first branch holds.
The second branch is the same argument with compactness on the cluster-zero-sum
block. If the leakage is positive the original gap is strictly smaller than both channel
readings; and if a pure eigenvector lay in the cluster-constant block, its energy quotient
would be not smaller than the aggregate gap yet larger than the original gap, a contra-
diction, and the same holds for the cluster-zero-sum block. Hence every eigenvector is
mixed. Mutual exclusivity follows directly from non-negativity and the strict inequality.
□
The use of the trichotomy is to turn losslessness from an equality condition into a
shape condition. To decide whether a merging is lossless one need not compare three
numbers, only look at whether the second eigenfunction is flat inside the clusters. This
is numerically more stable, depending only on the shape of the eigenvector and not on
the absolute accuracy of the spectrum; and it is more direct in explanation: losslessness
16


<!-- page 17 -->

means the slow mode is either entirely macroscopic or entirely inside the fibres, and the
two do not compete.
One limit must be stated: the trichotomy gives an existence criterion, not a uniqueness
one. When the second eigenspace has dimension greater than one—for instance when the
graph has a repeated eigenvalue—“meets” is said of the space, not of a single vector; there
may then be several second eigenvectors, some pure and some mixed, and the trichotomy
still holds, because the criterion looks at the dimension of the intersection of spaces.
4.5
A minimal mixed example
Take five points in a path, numbered 4–0–2–1–3, all four edge weights equal to 1, and
the partition “points zero, one, two in one cluster, point three in a second, point four in
a third”. Direct computation gives the spectrum
0,
1 −
√
2
2 ,
1,
1 +
√
2
2 ,
2.
The original gap is therefore about 0.292893. The aggregate chain has three nodes, its
gap is 1, and the fibre gap is also 1. Hence the leakage equals 1 −(1 −
√
2/2), that is
√
2/2, about 0.707107.
This is the maximal leakage of the census at n = 5. It shows three things at once.
First, the leakage can approach one and is far from small: any estimate that treats it
as a small residual fails on this example. Second, the maximal leakage occurs at the
critical position where the macroscopic bottleneck and the fibre gap coincide exactly, the
two channels evenly matched and neither able to monopolise the slow mode. Third, the
interference angle here is half of π/4, the secant is
√
2, so the leakage equals twice the
half-difference times (
√
2 −1)—in the limit of vanishing half-difference the leakage is not
given by the half-difference but by the smaller reading itself.
Set beside the three-point example of Section 3.7, the division of labour is clear: in
the three-point example the alignment condition holds automatically, so it tests the form
of the identity; in the five-point example the condition does not hold automatically, so it
tests the value of the angular form under real geometry. Together the two cover the two
forms of Theorem 4.1.
4.6
Readings
Reading 4.5 (Numerical check of the interference identity). On the 324 mixed samples at
n = 4 the maximal absolute difference between the two sides of the identity is 1.1×10−15;
the interference angle recovered from the tangent and the angle computed directly from
the inner product of the two components differ by zero. [Measured]
Preserved meaning. It gives two residual magnitudes, making the identity a checkable
fact in that range. Easily misread as: taking a vanishing residual for a proof—it is a
floating-point check covering n = 4 only.
Two checks. First, the difference between the two sides reaches 1.1 × 10−15 in double
precision, the magnitude of machine accuracy. Second, the two routes to the angle—
recovered from κ and g, computed from the inner product—give the same number on
every sample, showing that the angle is not an auxiliary quantity defined halfway but
one that can be read off the geometry directly.
17


<!-- page 18 -->

Reading 4.6 (Exact value of the extremal example). For the path example the leakage
equals
√
2/2, the original gap 1 −
√
2/2, both channel readings 1, and the difference
between the two independent routes is zero. [Measured]
Preserved meaning. It gives a hand-computable exact value, so that the maximal leakage
has an independent check point. Easily misread as: taking 0.707107 for a theoretical
upper bound—it is only the maximum inside the census at n = 5.
The value of this reading is that it can be done by hand. The reader need run no script:
write the normalised Laplacian of the five-point path, solve its characteristic equation and
the spectrum follows; write the aggregate chain and the aggregate gap follows; compute
the Rayleigh quotient on the cluster-zero-sum block and the fibre gap follows. Three
steps give the same number, so this reading depends on no implementation.
Reading 4.7 (Census of the trichotomy criterion). On the 4586 lossless pairs with n
at most 5, the dimension of the intersection of the second eigenspace with one of the
two channels being at least one was checked case by case, with zero counterexamples;
on the 32320 mixed pairs every second eigenvector was checked to have both components
non-zero, with zero counterexamples. [Measured]
Preserved meaning. It gives two counterexample counts, making the trichotomy a check-
able fact in that range. Easily misread as: taking zero counterexamples for a proof—it
covers the census range only.
The criteria of the two checks must be written down: the criterion of losslessness
is a leakage below 10−9, that of mixedness a leakage above that threshold. The choice
of threshold affects the classification and not the theorem: taking 10−12 changes the
classification slightly, but the two shape criteria—intersection dimension at least one,
both components non-zero—do not change, and that is exactly the use of the trichotomy,
making the classification independent of the threshold.
5
The Sharp Constant and Its Non-Improvability
This chapter discusses a seemingly technical question: can the common quadratic-form
bound be tightened? The answer has two halves pointing in opposite directions. Case
by case the bound is never attained, so it is always slack; in ratio the supremum is one,
so no smaller constant holds. Together the two halves give one conclusion: the constant
is already optimal, improvement can only come from structure, and the structure is the
identity of Chapter 4.
5.1
The two-mode model
A merging is said to be in the two-mode model if the partition has exactly two clusters
and the cluster sizes make both (the intersection of the cluster-constant space with the
complement of the constants) and the cluster-zero-sum block one-dimensional. Then the
two components of the second eigenvector are automatically the infimum vectors of their
channels, and the alignment condition of Theorem 4.1 holds automatically. The two-
mode model is the smallest carrier of mixedness: three points split one plus two is of this
type, so it serves as the test bed for everything.
Why such a test bed is needed.
In general the two components need not be the
infimum vectors and the expression for the leakage carries two slacks; to discuss “how
18


<!-- page 19 -->

slack the bound is” one must first set the slacks to zero, otherwise the source of slackness
is not unique. The two-mode model presses the slacks to zero automatically, so it is
the only place where slackness can be discussed cleanly. The choice is not a trick: by
Section 5.2 the aligned case is the maximal case, so conclusions obtained there hold for
the general case automatically.
Theorem 5.1 (Strictness of the quadratic bound). In the two-mode model let the fibre
gap exceed the aggregate gap, with half-difference g and coupling κ. Then the leakage
equals √g2 + κ2 −g; and when κ is positive the leakage is strictly less than κ2/(2g), the
ratio of the two being 2g/(√g2 + κ2 + g). [Proved]
Preserved meaning. It places the quadratic bound at its exact position, making “how
slack the bound is” a computable ratio. Easily misread as: taking strict inequality to
mean the bound is bad—the ratio can approach one arbitrarily closely.
Proof. The first formula is the angular form of Theorem 4.1, and also the positive
root of the quadratic equation of Proposition 4.3. By that proposition the leakage equals
κ2/(ℓ+ 2g); for positive κ the leakage is positive, so the denominator is strictly larger
than 2g, giving the strict inequality. The ratio follows by dividing, using the difference-
of-squares identity.
□
This theorem places a common quadratic-form bound at its exact position. Writing s
for the residual norm and 2g for the difference between the nearest spectral value above
the excited mode and the original Rayleigh value, the bound has the shape s2/(2g),
exactly the right-hand side of Theorem 5.1. The theorem shows that this bound is never
attained except in the trivial limit κ = 0, while the ratio can approach one arbitrarily
closely.
The two conclusions point in opposite directions and answer two questions. The case-
by-case question asks how slack the bound is for this merging; the answer is strictly
slack, the amount given by the ratio 2g/(√g2 + κ2 + g), always below one. The ratio
question asks whether the constant one can be replaced by a smaller constant; the answer
is no, because the supremum of the ratio is one. The sentence “constant optimisation
cannot replace structural analysis” should therefore be rephrased: the constant is already
optimal, improvement can only come from structure, and the structure is the identity
itself.
One technical detail: the hypothesis κ > 0 cannot be dropped. If κ vanishes the two-
plane decouples, the leakage is zero while the bound is positive and the ratio degenerates;
the inequality still holds, zero being less than a positive number, but the source of
“strictness” is different—it comes from decoupling, not from interference. The theorem
is therefore stated for positive κ, so that two kinds of strictness are not conflated.
5.2
Alignment is the maximal case
The statement of Theorem 5.1 is confined to the aligned case. Whether the restriction is
fatal depends on whether alignment is a special case or an extremum. This section proves
the latter, and thereby extends the conclusion of Section 5.1 to every mixed configuration.
Proposition 5.2 (Deduction by slacks). Fix the two channel readings and the coupling,
and write the leakage as a function of the two slacks. Then the leakage is strictly decreas-
ing in each slack, for positive coupling. [Proved]
19


<!-- page 20 -->

Preserved meaning. It pins the direction of slackness as “can only decrease the leakage”,
making alignment a supremum. Easily misread as: thinking slacks always decrease the
leakage—this holds only for positive coupling.
Proof. Write R for the square-root term. Differentiating in the first slack, the half-
difference term contributes −1/2, the root term −(half-difference+∆)/(2R), the last term
−1/2, totalling −1 + (half-difference + ∆)/(2R), strictly negative because that quotient
over R is below one. The second slack is the same computation, totalling (half-difference+
∆)/(2R) −1/2, again strictly negative.
□
Corollary 5.3 (Alignment is the maximal case). With the two channel readings and the
coupling fixed, the leakage of a general configuration does not exceed that of the aligned
configuration, with equality exactly when both slacks vanish. The closed form of the aligned
case is therefore a supremum for the general case, and all conclusions of Theorem 5.1
hold for every mixed configuration. [Proved]
Preserved meaning. It raises alignment from a special case to the worst case, giving the
two-mode conclusions universal force. Easily misread as: expecting the equality to be
attainable—it requires both slacks to vanish at once, unattainable in general.
Proof. By the monotonicity of Proposition 5.2, along any segment from zero to the
slack vector the leakage is non-increasing, so the endpoint value does not exceed the
starting value. Equality would require both partial derivatives to vanish, impossible by
strict negativity.
□
Corollary 5.3 changes the standing of Chapter 5: alignment is no longer a special
case requiring an extra hypothesis but a parameter point of the worst case. Any leakage
computed in a general configuration does not exceed the closed form of the aligned case;
so Theorem 5.1 gives a universal bound over all mixed configurations, not merely an
equality inside the two-mode model. The price of the promotion is that the equality
is unattainable: the universal bound is strict, hence never the leakage of a concrete
partition.
One misreading must be prevented: Corollary 5.3 compares at fixed channel readings
and coupling, not at fixed graph and partition.
Change the graph and the channel
readings and the coupling all move together, so the comparison of leakages is no longer
decided by monotonicity. The scope of the corollary is a parametrised family, not a single
instance.
5.3
Non-improvability of the constant
By the ratio formula of Theorem 5.1 the ratio equals 2g/(√g2 + κ2 + g). As κ tends
to zero with g fixed the square-root term tends to g and the ratio tends to one; the
supremum of the ratio is therefore one, and it is not attained.
The consequence must be written out: “the constant one cannot be improved” does
not say the bound is tight, it says there is no constant smaller than one for which the
inequality holds over all two-mode models. Any estimate claiming to lower the constant
below one must fail once κ is small enough. Improvement can only take the other route:
replace the bound by an equality, that is, write the role of κ explicitly—which is exactly
what the identity does.
The relation to the literature must be pointed out: the quadratic-form bound itself
is standard, of the shape of a Temple-type lower bound, and this paper does not claim
novelty for it; what is claimed is its sharpness—the constant one is exactly optimal, and
20


<!-- page 21 -->

in the existing literature this is usually only a qualitative remark that the bound may be
loose, never written as a computation of the supremum of a ratio.
One analytic check of the ratio is worth writing out by hand. Take three points split
one plus two, two edge weights fixed at one, the third edge weight written w. Then the
half-difference grows with w and the coupling falls, and the ratio equals 2g/(√g2 + κ2+g).
Taking w = 2, 5, 10, 20, 35, 50 gives the six ratios 0.600, 0.854, 0.942, 0.978, 0.990, 0.996.
All six are values of a rational expression at rational points, hence exactly checkable
without floating point.
5.4
Readings
Reading 5.4 (Census of strictness and the ratio sequence). On the mixed samples at
n = 4 with the fibre gap larger and both components non-zero, the minimum of κ2/(2g)−ℓ
is 0.006984, positive, with no exception. For three points split one plus two, with two edge
weights fixed and the third raised from 2 to 50, the ratios are 0.600, 0.854, 0.942, 0.978,
0.990, 0.996, increasing monotonically and never reaching one. [Measured]
Preserved meaning. It gives one minimal margin and a string of ratios, so that “strictness”
and “tending to one” are both quantified. Easily misread as: taking 0.996 for the limit—
the sequence has six points only, and the limit is one.
Two checks. First, the minimal margin 0.006984 is positive, showing strictness is no
isolated phenomenon: on every sample in that range the bound and the true value have a
measurable gap. Second, the ratio sequence increases monotonically and its trend agrees
with the analytical expression: raising the edge weight raises the half-difference while the
coupling falls slowly, and the ratio follows.
Why the sequence stops at 0.996. At edge weight 50 the remaining gap of the ratio is
about four thousandths; raising the weight further, the gap decays like the inverse first
power, so pressing it to one thousandth would need weights in the hundreds. This step
was not taken, because it would change the number and not the form of the conclusion:
the supremum one is already given analytically, and the sequence shows a trend, not an
approximation to a limit.
6
The Fibre-Side Sandwich and Flow Consistency
The two preceding chapters look at merging from the macroscopic side, treating the
aggregate gap and the fibre gap as two candidates. This chapter turns to the fibre side
and asks a different question: can the fibre gap itself be computed cluster by cluster?
The answer is yes, but only up to an interval whose width is controlled by the norm of the
cross block. That interval is the sandwich, and the condition under which it degenerates
to an equality is exactly “the partition is flow-consistent”.
6.1
The cluster-by-cluster decomposition
Decompose the compression of the Laplacian to the cluster-zero-sum block into diagonal
blocks and cross blocks. Call the diagonal block of cluster a the outflow operator of that
cluster: it is the symmetrised Laplacian inside the cluster plus a killing term caused by
the outflow; the larger the outflow, the closer the effective boundary condition of the
21


<!-- page 22 -->

cluster to absorption. Write its smallest eigenvalue for the fibre gap of that cluster under
the outflow boundary.
The physical reading of the decomposition can only be an analogy: a cluster is like
a room with leaks, the intra-cluster coupling deciding how fast the room mixes, the size
of the leak deciding the strength of absorption at the boundary. The analogy is not a
conclusion, but the two quantities do enter one operator: the diagonal block contains
“inside the room”, the cross block the interaction “between the leaks”.
Theorem 6.1 (Sandwich). The fibre gap is not smaller than the smallest of the cluster
fibre gaps minus the norm of the cross block, and not larger than that smallest value.
[Proved]
Preserved meaning. It brackets the overall fibre gap between two computable quantities,
so the fibre gap can be estimated without solving the global eigenproblem. Easily misread
as: expecting both ends to be attained—the right end is attained when the cross block
vanishes, the left end is not guaranteed.
Proof. Right end: a single cluster-zero-sum block is contained in the overall one, an
infimum over a larger set is not larger than over a subset, so the fibre gap is not larger than
each cluster gap, and taking the minimum gives the claim. Left end: the compression
is the sum of a diagonal operator and the cross block, and the diagonal operator is not
larger than the compression plus the norm times the identity, so Lemma 3.5 gives the
lower bound.
□
The two ends are not both guaranteed to be attained. The right end is attained
when the cross block vanishes; the left end is not guaranteed, and should be read as a
computable certificate rather than an exact value: it gives a lower bound immediately
computable for any graph and any partition, at the price of discarding the sign and the
structure of the cross block.
The meaning of the width must be stated: the width equals “smallest value minus left
end”, that is the norm of the cross block. The tightness of the sandwich is thus decided
entirely by the size of the cross block. This turns “can it be computed cluster by cluster”
into a decidable question: if the cross block is small the fibre gap is approximately the
smallest single-cluster gap; if it is large the cluster-by-cluster estimate fails and the global
problem must be solved.
6.2
The equivalent characterisation of flow consistency
Proposition 6.2 (Three equivalent conditions). The following three are equivalent: (i)
the partition is flow-consistent, that is, for every pair of clusters the weight from one to the
other divided by the source degree is constant; (ii) the operator coupling the macroscopic
and the fibre sides vanishes; (iii) the inter-cluster fibre coupling vanishes. [Proved]
Preserved meaning.
It turns “whether the partition is aligned with the flow” into a
checkable row-sum condition, giving the structural source of losslessness a criterion.
Easily misread as: taking flow consistency for losslessness—losslessness is a spectral
phenomenon, and flow consistency is only one sufficient source of it.
Proof.
The computation of the second condition gives: for every cluster-constant
function and every cluster-zero-sum function the cross term equals the sum of inter-
cluster weight times the zero-sum component; this vanishes identically exactly when every
inter-cluster weight block sends the zero-sum subspace into its orthogonal complement,
equivalently when the row sums are constant, which is the first condition. The third
22


<!-- page 23 -->

condition has the same shape but takes the zero-sum space on both sides, the condition
being that row sums and column sums are both constant; by symmetry of the weights,
constant row sums already imply constant column sums, so it is equivalent to the first.
□
Sameness of source is not sameness of strength. The macroscopic coupling pulls the
macroscopic mode down directly, the fibre coupling pulls the fibre mode down, and the
leakage is the joint result: the smaller reading is decided by whichever route is pulled
down, the true value by both. This explains two things: why the leakage can approach
one, since both routes are pulled and the smaller reading and the true value descend
together, so the discrepancy can be large; and why the leakage vanishes identically when
the two cluster weights are symmetric, both couplings then vanishing.
One limit must be stated: flow consistency is sufficient for losslessness, not neces-
sary. The trichotomy says losslessness requires only that the second eigenspace meet
some channel, whereas flow consistency requires the cross block to vanish entirely, much
stronger. Hence there are lossless partitions that are not flow-consistent: the slow mode
happens to fall inside one channel, and the cross block, though non-zero, does nothing to
the slow mode. This distinction is the source of boundary G-2 of Chapter 9: an algebraic
characterisation of losslessness must allow a non-zero cross block.
The relation between the sandwich and the trichotomy must be kept clear.
The
sandwich brackets the fibre gap, a single-level reading; the trichotomy decides whether
the leakage vanishes, a relation between the two channels. The former gives an interval,
the latter a two-valued verdict, and neither replaces the other: knowing the interval does
not decide losslessness, and knowing losslessness does not give the value of the fibre gap.
6.3
Readings
Reading 6.3 (Width of the sandwich). Of the 494 pairs at n = 4, 456 are computable
(the rest having a zero-dimensional cluster-zero-sum block because the partition has one
cluster); the width of the interval has minimum zero and maximum about 1.2071. [Mea-
sured]
Preserved meaning. It gives the two ends of the width, so that “the sandwich degenerates
to an equality in most cases” is quantified. Easily misread as: concluding that zero width
is the majority—only the readings are given, not the proportion.
Two checks. First, the minimal width is zero, showing that partitions with vanishing
cross block exist, where the sandwich degenerates to an equality and the fibre gap equals
the smallest single-cluster gap exactly. Second, the maximal width is about 1.2071, of
the order of the gap itself, showing that in the other extreme the sandwich gives almost
no information—the lower bound can fall near zero.
The shape of this distribution has a direct consequence: the sandwich cannot replace
exact computation. It is a good certificate when the cross block is small and nearly useless
when it is large. The paper therefore lists it as a “computable certificate” rather than
an “estimation method”, and registers it in Chapter 9 as a measurement rather than a
corollary of a theorem.
23


<!-- page 24 -->

7
The Minimal-Plus Law of the Ladder and Masking
The four preceding chapters treat a single merging. This chapter treats many: arrange the
partitions in a chain, merge step by step, and ask what relation holds between the bottom
gap and the readings of the levels. The common expectation is “the per-level leakages
accumulate”; this chapter shows at which layer that expectation fails: accumulation does
not hold, and what holds is a minimal convolution.
7.1
Ladders and the stepwise ledger
Let a chain of partitions start from the all-singletons partition, merge step by step, and
end at the single cluster, each level refining the next. Call such a chain a merging ladder,
or ladder for short.
Write λ(j)
2
for the gap of the aggregate chain at level j, b(j) for the fibre gap of level j
relative to the next, and ℓ(j) for the leakage at level j. Step by step there is the recursion
λ(j)
2
= min

λ(j+1)
2
, b(j)
−ℓ(j),
j = 0, . . . , m −1,
with the top level’s gap set to infinity.
One point in this recursion is extremely easy to get wrong: both b(j) and ℓ(j) are
quantities of level j itself, not of the original chain. Mixing levels derails the bookkeeping,
and the error is hard to notice, because the two quantities are consistent on one level and
the mixing shows only in comparisons across levels. The ledger here is written per level,
and the checks of Chapter 9 follow the same convention.
Theorem 7.1 (Minimal-plus law). For any ladder and any j, the gap at level j equals
the minimum, over all i not smaller than j, of b(i) minus the leakage prefix sum from j
to i. [Proved]
Preserved meaning. It solves the stepwise recursion in closed form, making the bottom
gap the value of a minimal convolution. Easily misread as: taking it for the leakages
summed and subtracted—every term carries its own prefix sum, and the minimum is
taken.
Proof. Induct on the recursion. At the top level the right-hand side has one term,
equal to that level’s gap. Assume the claim for j +1; then the gap at level j is the smaller
of the next level’s gap and b(j), minus ℓ(j); folding ℓ(j) into every term of the right-hand
side gives the required form.
□
The reading of the law is this: the bottom gap is not the leakages summed and
subtracted but a minimal convolution—every term is the fibre gap of level i minus the
leakage prefix sum from the bottom to i. The gap is therefore read off at one index only,
called the dominating level. The dominating level is not the level of smallest b(i) but the
level of smallest “b(i) minus prefix sum”; the two can differ, and that difference is the
source of masking.
The difference from the accumulation expectation must be computed once to be clear.
Take three levels with fibre gaps 3, 2, 2 and leakages 0.1, 0.5, 1. The accumulation reading
gives the bottom gap as the smallest fibre gap minus the total leakage, that is 2−1.6 = 0.4.
The minimal convolution gives three candidates: 3−0.1 = 2.9, 2−0.6 = 1.4, 2−1.6 = 0.4,
and takes 0.4. The two agree here because the last level is at once the smallest gap and
the smallest convolution value.
24


<!-- page 25 -->

Now change the leakage of the third level to 0.2. Accumulation gives 2 −0.8 = 1.2,
while the convolution gives candidates 2.9, 1.4, 1.8 and takes 1.4. The two differ: the
convolution is higher, because the prefix sum of the third level is smaller and it is no longer
the dominating level, which has moved to the second. The example shows that “which
level dominates” is a quantity that moves with the parameters, and the accumulation
reading cannot express such movement.
7.2
Masking
Corollary 7.2 (Masking). Let i be a dominating level and P the leakage prefix sum from
level zero to level i. Then the total defect—the smallest of the b minus the gap at level
zero—is not smaller than P and not larger than P plus (b(i) minus the smallest b); if the
dominating level’s b(i) happens to equal the smallest b, the total defect equals P, and then
the leakages of all levels coarser than i do not enter it. [Proved]
Preserved meaning. It gives a bracket for the total defect, making “the leakage of the
upper levels is absorbed” a computable conclusion. Easily misread as: taking masking
for always complete—it is complete only when the dominating level’s fibre gap equals the
smallest fibre gap.
Proof. Shifting terms in Theorem 7.1 at j = 0 gives the gap at level zero as b(i) −P,
so the total defect equals the smallest b minus b(i) plus P. Since b(i) is not smaller than
the smallest b the lower bound follows; if equality holds the second term vanishes and the
claim follows.
□
Masking is not a numerical coincidence but the structural consequence of the minimal
convolution: once some lower level has pressed the gap to a smaller value, no matter how
large the leakages above it are they no longer affect the bottom reading. In the language
of truncation: the residual of a high-grade truncation can be absorbed wholesale by a
slower mode of a lower grade. This is contrary to the intuition of the single-level reading,
which expects one accumulation of leakage per merging.
One limit must be stated: masking depends on the ladders being nested.
If two
merging paths meet at some level, no single sequence of fibre gaps exists, the recursion
fails, and the minimal-plus law does not hold. The gap formula in the meeting case is
not given by this model and is registered as boundary G-4 of Chapter 9.
7.3
A computed example
Take the star with a centre joined to four leaves, all edge weights 1. Take the ladder that
merges the leaves one after another: all singletons, first and second leaves merged, first to
third merged, then the fourth added, finally the single cluster. Direct computation gives
the four gaps 1, 1, 1, 8/7; the three computable fibre gaps are all 1; the three leakages are
all zero.
The reason the leakage vanishes is clear: the slow mode of the star is itself the
difference mode between leaves, and it falls inside the fibre channel at every level, so at
every level the smaller reading equals that level’s gap and nothing is lost. The example
shows that vanishing leakage does not require a fine partition, only that the slow mode
does not cross the channels—which is the second branch of the trichotomy, repeated level
after level.
By the minimal-plus law the candidates for the four levels are: 1 −0 = 1; 1 −0 = 1;
1−0 = 1; 8/7−0 = 8/7. The minimum is 1, in agreement with direct computation. The
25


<!-- page 26 -->

total defect equals the smallest fibre gap 1 minus the bottom gap 1, that is zero.
7.4
Readings
Reading 7.3 (Exact values of the star ladder). The four gaps are 1, 1, 1, 8/7; the fibre
gaps 1, 1, 1; the leakages 0, 0, 0; the total defect zero. Given by two-path recomputation,
with deviation zero. [Measured]
Preserved meaning. It gives a hand-computable ladder, so that the minimal-plus law and
masking can be checked item by item on the smallest example. Easily misread as: taking
vanishing leakage for a peculiarity of the star—it is caused by the slow mode falling in
the fibre channel, and repeats.
The value of this reading is that every number is rational: 1, 1, 1, 8/7 and zero. It
therefore depends on no floating point and on no threshold decision; any reader can
reproduce it with pen and paper. Of the four levels, the first three have zero leakage; at
the fourth—from the four leaves merged to the single cluster—the gap drops to 8/7, but
its fibre gap does not enter the computation, that level being immediately below the top,
whose b does not appear among the candidates.
Reading 7.4 (Check of the minimal-plus law). At n = 4 there are 38 connected graphs
and 13 non-trivial partitions, giving 684 composable ladders; Theorem 7.1 was checked at
every level of every ladder, 2052 finite check points in all, with maximal deviation zero.
[Measured]
Preserved meaning. It gives the total number of check points, making “the minimal-plus
law holds in that range” a checkable fact. Easily misread as: taking 2052 for the number
of ladders—there are 684 ladders and 2052 check points.
Two checks. First, the number of check points equals the sum of the level counts of all
ladders, and 2052/684 ≈3, agreeing with the average number of levels at n = 4. Second,
the maximal deviation is zero, showing no violation of the minimal-convolution form in
that range—a conclusion much stronger than “the deviation is small”, since it compares
integers and rationals and is unaffected by thresholds.
8
The Metric Dichotomy
The first seven chapters use the Dirichlet gap throughout, that is the second eigenvalue.
If what matters is convergence rather than smoothing, the reading should be replaced
by the complement of the largest modulus among the non-principal eigenvalues of the
transition matrix. This chapter gives the closed form of that reading and shows that the
merging effect can differ under the two readings—differ enough to invalidate the common
practice of controlling the modular increment by the Dirichlet increment.
8.1
Two readings
Define the modular reading as one minus the largest modulus among the non-principal
eigenvalues of the transition matrix.
Its difference from the Dirichlet reading lies in
taking absolute values: the Dirichlet reading looks only at the slowest positive mode, the
modular reading at the slowest mode including oscillations close to minus one.
26


<!-- page 27 -->

Taking absolute values is not a formal choice. The spectrum of the transition matrix
may contain negative values, and a negative eigenvalue corresponds to an oscillation that
changes side at every step, whose decay is decided by the modulus and not by the value;
reading only positive modes would treat such oscillations as already gone. In applications
the convergence bound of a Markov chain is likewise given by the largest modulus. The
modular reading is therefore the reading of convergence, the Dirichlet reading that of
smoothing.
Theorem 8.1 (Closed form of the modular reading). For a reversible chain the modular
reading equals the smaller of the second eigenvalue and 2 minus the n-th eigenvalue.
[Proved]
Preserved meaning. It writes the modular reading as a closed form reading two extreme
spectral values only, so that convergence need not solve the whole spectrum.
Easily
misread as: thinking the modular reading always requires all eigenvalues—the closed
form uses two.
Proof.
Reversibility gives the spectrum of the transition matrix as 1 minus the
Laplacian spectrum, the similarity being the diagonal of square-root degrees.
Hence
the non-principal eigenvalues are 1 −λ with λ running over the non-zero spectrum. For
λ between zero and 2 the modulus of that number is 1 −λ when λ does not exceed 1 and
λ −1 when it does. The largest modulus is therefore the larger of 1 −λ2 and λn −1, and
taking the complement gives the claim.
□
The closed form shows that the modular reading is decided by two extreme moduli
only: the slowest positive mode and the most negative mode. Every mode in between
contributes nothing. This contrasts with the Dirichlet reading, decided by the second
eigenvalue alone: both choose one of two moduli, but different ones—the former the
slowest positive, the latter the slowest without regard to sign.
8.2
The dichotomy of the metrics
Theorem 8.2 (Metric dichotomy). Let the aggregate spectrum be ˜λ. Then the merging
effect under the modular reading is non-negative and does not exceed the larger of the
changes of the two channel readings, that is max(˜λ2 −λ2, λn −˜λn). Moreover the case
where the modular reading is unchanged while the Dirichlet reading strictly increases holds
exactly when the microscopic reading is dominated by the most negative mode, that mode
is unchanged under aggregation, and the aggregated macroscopic mode is not slower than
that most negative mode. [Proved]
Preserved meaning. It gives the correct bound for the modular increment, refuting the
practice of controlling the modular increment by the Dirichlet increment. Easily misread
as: taking the bound to be the Dirichlet increment—a counterexample is given at the
end of this section, where the modular increment is larger.
Proof. By compression interlacing λ2 ≤˜λ2 and ˜λn ≤λn, so both “2 minus eigenvalue”
quantities do not decrease, their smaller does not decrease, and non-negativity holds; the
smaller is Lipschitz in each argument, so the change does not exceed the larger of the
two changes. Criterion: the modular reading being unchanged requires the changes of
the two arguments to be absorbed by the smaller, and under “the macroscopic mode
is not slower than the most negative mode” both arguments equal their original values,
so the difference is zero.
Conversely, if the modular reading is unchanged while the
Dirichlet reading strictly increases, the smaller takes equal values at both ends; were the
27


<!-- page 28 -->

microscopic reading dominated by the positive mode, both arguments would not decrease
and at least one would strictly increase, forcing the smaller to increase, a contradiction.
Hence the microscopic reading is dominated by the most negative mode, and neither that
mode nor the macroscopic one has enlarged the smaller.
□
One error easily made must be pointed out: writing the bound as the Dirichlet
increment itself is false. The counterexample is the star K(1, 3) with the partition “centre
alone” and “the three leaves together”: the original spectrum is 0, 1, 1, 2, so the second
eigenvalue is 1 and the n-th is 2, and the modular reading is zero; the aggregate chain is a
two-point chain with spectrum 0 and 1.2, so the aggregated second and n-th eigenvalues
are both 1.2, and the modular reading is 0.8. The Dirichlet increment is 0.2 and the
modular increment 0.8, the latter the larger. The correct bound is the larger of the two,
that is 0.8, and it is attained exactly.
The anatomy of the counterexample must be stated: it is no numerical coincidence but
a necessity of bipartite structure. The original chain is bipartite, so the n-th eigenvalue
is 2 and the modular reading zero; the aggregate chain is not bipartite, its most negative
mode is no longer minus one, and the modular reading suddenly grows. The merging is
almost lossless in the Dirichlet sense (0.2) and very costly in the convergence sense (0.8).
This separation is the most important reminder of the paper for applications: choosing
a reading is not a matter of notation, it decides the conclusion.
Corollary 8.3 (The microscopic reading of a bipartite chain vanishes). If the chain is
bipartite then the n-th eigenvalue equals 2, so the modular reading is zero. Every merging
then has a modular increment equal to the aggregate modular reading itself, which may
be zero or positive. [Proved]
Preserved meaning. It pushes “the effect can vanish” to an extreme case, making bipartite
chains the standard example for testing a reading. Easily misread as: thinking merging
a bipartite chain leaves convergence unchanged—on the contrary, the increment equals
the aggregate reading itself.
Proof. For n-th eigenvalue 2 the closed form gives the smaller of 1 and 0, that is zero;
bipartiteness is characterised by the existence of the eigenvalue 2, taking the function
equal to plus one on one side and minus one on the other giving Rayleigh quotient 2. □
The corollary pushes “the effect can vanish” to an extreme: on a bipartite original
chain the microscopic reading is identically zero, so the merging effect under the modular
reading is decided entirely by the aggregate chain, independently of the increment under
the Dirichlet reading. Bipartite chains are not rare in applications—random walks on
grids, hypercubes and bipartite graphs are all of this kind—so this is no marginal case.
One inference must be prevented: from the counts of the three cases one cannot
infer that the modular and Dirichlet readings are unrelated. The counts only show that
differences exist in both directions, not that the two are independent; in fact by interlacing
˜λ2 ≥λ2 and ˜λn ≤λn, so both arguments are pressed towards the middle, which is exactly
the source of the monotonicity in Theorem 8.2. The relation exists; it is only insufficient
for one increment to control the other.
8.3
Readings
Reading 8.4 (Census of the dichotomy and check of the closed form). Among the 415
strictly expanding pairs at n = 4, the modular increment is smaller than the Dirichlet
increment in 223, equal in 85, larger in 107; the modular reading is zero with a positive
28


<!-- page 29 -->

Dirichlet increment in 55. Among the 34360 strictly expanding pairs at n = 5 the three
counts are 21175, 2875, 10310, with 2155 pairs having zero modular reading and positive
Dirichlet increment. On all 36906 pairs the modular reading computed from the definition
and from the closed form differ by at most 2.2 × 10−16 in absolute value. [Measured]
Preserved meaning. It gives six counts and one residual, so that “the two readings can
separate” and “the closed form is computable” are both quantified. Easily misread as:
thinking the modular increment is always smaller than the Dirichlet increment—at n = 4
there are 107 pairs the other way.
Three checks. First, the three counts are 223, 85, 107 at n = 4 and 21175, 2875, 10310
at n = 5, both showing substantial proportions in the “smaller” and “larger” directions,
so no universal inequality in one direction exists. Second, the pairs with zero modular
reading and positive Dirichlet increment number 55 at n = 4 and 2155 at n = 5, exactly
the bipartite case of Corollary 8.3. Third, the difference between the closed form and the
definition is of machine accuracy, showing the closed form usable directly in that range.
The proportions must be computed with care: the sums of the three classes are 415 at
n = 4 and 34360 at n = 5, exactly the totals of strictly expanding pairs at those orders,
so the three classes are mutually exclusive and exhaustive.
This makes the reading
independently checkable: any missed class breaks the total.
9
Summary, Ledger and Consistency Checks
This chapter introduces no new structure, only summary and self-check. Three things:
arrange the six results and the four readings in one table, collect every numbered state-
ment into a ledger, and list the checks that corroborate one another as six items.
9.1
The place of the six results
The six results divide by “what they give” into three classes: those giving a number
(the interference identity, the minimal-plus law, the closed form of the modular reading),
those giving a criterion (the trichotomy, the metric dichotomy), and those giving a bound
(the sandwich). The three classes cannot be interchanged: a criterion cannot replace a
number, a bound cannot replace a criterion.
Table 9.1: The six results against the four readings
Result
What it gives
Exactness
Depends on
interference identity
closed form of the leakage
equality
two-plane compression
trichotomy
criterion of losslessness
necessary and sufficient
minimal form and
compactness
sharp constant
limit of the bound and the
ratio
strict inequality plus limit
interference identity
sandwich
interval for the fibre gap
two-sided bound
compression interlacing
minimal-plus law
closed form of the ladder
gap
equality
stepwise recursion
metric dichotomy
bound and criterion for the
modular increment
bound plus necessary and
sufficient
similarity of the spectra
Reading of Table 9.1. The third column is exactness, the fourth dependence. The
fewer the dependencies, the more independent the result: the interference identity and the
metric dichotomy depend on no other result, so they can be rechecked independently; the
sandwich depends on compression interlacing and the sharp constant on the interference
identity, so their recheck must follow the recheck of their dependencies.
29


<!-- page 30 -->

9.2
The master table of readings
Reading 9.1 (Master table of the census). At n = 3 there are 12 pairs, 6 mixed (50.0%),
the maximal leakage 0.333333; at n = 4 494 pairs, 324 mixed (65.6%), the maximal
leakage 0.5; at n = 5 36400 pairs, 31990 mixed (87.9%), the maximal leakage 0.707107.
In all three places the count of negative leakages is zero. [Measured]
Preserved meaning. It gives nine numbers, so that “the mixed proportion and the maximal
leakage rise with n” is quantified. Easily misread as: thinking 87.9% means most mergings
lose—mixedness only says the two channels compete, not that they compete hard.
Two points in the table need explanation. First, the maximal leakage rises with n:
the 0.5 at n = 4 is attained by the four-point path with a three-cluster partition, where
both channel readings are 1; the 0.707107 at n = 5 is attained by the path example
of Section 4.5, a three-cluster geometry appearing only at n = 5. Second, the mixed
proportion rises with n, because the row sums of the inter-cluster weight blocks are
harder to keep constant as the number of clusters grows, which is a statistical indication
of how strong the flow-consistency condition is.
One limit: the three maximal leakages are maxima inside the census, not theoretical
upper bounds. The theoretical bound comes from the smaller reading not exceeding 2
and the true value being non-negative, that is at most 2; the census maximum 0.707107
is far from it. The gap shows the census does not cover the worst geometry, so 0.707107
should not be cited as a universal bound.
9.3
The ledger
The ledger collects every numbered statement, 30 in all: 20 proved, 9 measured, 1
programmatic.
The label of each entry is its form of evidence, and no intermediate
state such as “partly proved” or “true in principle” is accepted.
30


<!-- page 31 -->

Table 9.2: The ledger of numbered statements
No.
Statement
Label
Basis
3.1
network and symmetrised Laplacian
proved
definition
3.2
partition and aggregation
proved
definition
3.3
four readings and leakage
proved
definition
3.4
compression is aggregation, minimal form
proved
exact equality and infimum
comparison
3.5
comparison and interlacing
proved
minimax principle
4.1
interference identity
proved
invariant two-plane and two
eigenvalues
4.2
determinant form
proved
characteristic equation, unique
positive root
4.3
trichotomy
proved
compactness and exclusivity
4.4
check of the identity
measured
record C1
4.5
extremal example
measured
record C2
4.6
census of the trichotomy criterion
measured
record C1
5.1
strictness of the quadratic bound
proved
denominator comparison
5.2
deduction by slacks
proved
signs of the partial derivatives
5.3
alignment is the maximal case
proved
monotonicity
5.4
strictness and the ratio
measured
record C1
6.1
sandwich
proved
subspace comparison and interlacing
6.2
three equivalent conditions
proved
constant row sums, zero-sum space
6.3
width of the sandwich
measured
record C1
7.1
minimal-plus law
proved
induction on the recursion
7.2
masking
proved
shifting terms and bracketing
7.3
star ladder
measured
record C2
7.4
check of the minimal-plus law
measured
record C3
8.1
closed form of the modular reading
proved
similarity of the spectra
8.2
metric dichotomy
proved
interlacing and Lipschitz
8.3
microscopic reading of a bipartite chain
proved
existence of the eigenvalue 2
8.4
census of the dichotomy
measured
record C1
9.1
master table of the census
measured
record C1
9.2
losslessness is not a structural class
proved
converse side of the trichotomy
9.3
dependence structure of the six results
proved
item by item
9.4
algebraic characterisation of losslessness
programmatic
no criterion independent of
eigenvectors
Reading of Table 9.2.
The fourth column gives the basis: a route of proof or a
record number. The two cannot be mixed: entries citing a record have their numbers
recomputable from it; entries citing a route hold without any computation. The bases
of entries 9.2 and 9.3 read “item by item”, meaning their proofs are rechecks of earlier
entries and contain no independent new argument.
9.4
Consistency checks
The six checks are independent of one another and none replaces another. The first three
test numerical coherence, the last three the correspondence with the ledger.
Table 9.3: Consistency checks
Check
Content
Result
one
the numbers of pairs at the three orders sum to 36906
passes
two
mixed plus lossless equals the number of pairs at each order
passes
three
the difference of the two readings equals the number of strictly expanding pairs
passes
four
the difference between the minimal form and the definition is zero
passes
five
the deviation between the two paths is zero
passes
six
the number of ladder check points equals the sum of the level counts
passes
The numbers behind the six. First: 12 + 494 + 36400 = 36906. Second: 6 + 6 = 12,
324 + 170 = 494, 31990 + 4410 = 36400. Third: 415 and 34360 equal the numbers of
pairs at each order minus the non-strictly expanding ones. Fourth: on all 36906 pairs the
31


<!-- page 32 -->

difference of the two expressions is zero. Fifth: on the 630 exactly representable samples
the deviation is zero. Sixth: 2052 equals the sum of the level counts of the 684 ladders.
Statement 9.2: losslessness is not a structural class
A partition with vanishing leakage does not form a decomposition class: losslessness
requires only that the second eigenspace meet one channel, not that the cross block
vanish, so it is closed neither under refinement nor under coarsening. [Proved]
Preserved meaning. It pins the status of losslessness to a spectral phenomenon, so that
it is not mistaken for a structural classification. Easily misread as: thinking a lossless
partition may be refined at will and stay lossless—refinement can destroy the intersection.
The idea of the counterexample: take a lossless partition and cut one cluster in two.
After the cut the new fibre channel is larger and the slow mode may still fall inside it, so
losslessness need not be destroyed; but if the cut is placed where the slow mode is non-
zero, the slow mode is split in two, both components are non-zero, mixedness appears
and the leakage turns positive. Losslessness is therefore neither necessarily destroyed nor
necessarily preserved by refinement: it is not a property of a lattice.
Statement 9.3: the dependence structure
Of the six results, the interference identity and the minimal-plus law are independent
new machines; the trichotomy is derived from the minimal form and compactness, the
sharp constant from the interference identity, the sandwich from compression interlacing;
the metric dichotomy is independent of the other five. [Proved]
Preserved meaning. It gives the dependency graph of the six results, so that the order of
rechecking has a ground. Easily misread as: taking the six as parallel—four of them are
unfoldings of the other two.
The use of the structure is to arrange the rechecking. To challenge one result, first
see what it depends on: challenging the sharp constant requires only rechecking the
interference identity, while challenging the metric dichotomy has nothing to fall back on
and requires rechecking its proof and its readings independently. The fourth column of
Table 9.1 is therefore no ornament; it decides the work of checking.
Statement 9.4: the algebraic characterisation of losslessness (pro-
grammatic)
A partition with vanishing leakage can be characterised by the row sums of the inter-
cluster weight blocks together with one rank condition, and that characterisation must
allow a non-zero cross block. [Programmatic]
Preserved meaning. It registers “can losslessness be recognised structurally” as a pro-
gramme, making the boundary of the paper explicit. Easily misread as: thinking the
row-sum condition suffices—flow consistency is sufficient and not necessary, so row sums
alone are necessarily too strong.
Why it is registered as a programme: by the trichotomy, losslessness is “the second
eigenspace meets some channel”, a condition depending on eigenvectors; to replace it by
a condition on the weight matrix alone one must prove some rank criterion equivalent to
that intersection condition, and no such criterion was found here. The restart condition
is written as boundary G-2.
32


<!-- page 33 -->

9.5
Registration of boundaries
Four boundaries, numbered G-1 to G-4. Each states what the paper does not claim, with
a restart condition.
G-1 (factors kept or dropped). In bounds of the shape “squared residual divided
by the spectral separation”, whether the factors of cluster count and cluster mass can be
dropped is not answered here. Restart condition: give a sharp bound that uses only the
operator norm of the cross block, without passing through eigenvector coupling, or give
a family attaining the operator norm and prove that its leakage is still decided by the
coupling.
G-2 (the algebraic characterisation of losslessness). Whether a partition with
vanishing leakage can be characterised by the row sums of the inter-cluster weight blocks
together with one rank condition. Restart condition: give a criterion depending only
on row sums and rank, independent of eigenvectors, and prove it equivalent; by the
trichotomy, that characterisation must allow a non-zero cross block.
G-3 (non-reversible chains). The counterpart of the modular reading for non-
reversible chains.
Restart condition: replace the closed form by an effective spectral
radius in the non-reversible case and prove that it satisfies a closed form of the same
shape.
G-4 (crossing ladders). The ladders here are nested. If two merging paths meet,
the minimal-plus law fails, because the recursion depends on a single sequence of fibre
gaps. Restart condition: give the gap formula at the meeting point, or prove that the
gap there equals some extremum of the readings of the two paths.
The difference between a boundary and a programme must be stated.
The four
boundaries are “what the paper does not claim”; programme 9.4 is “what the paper
wanted to do and did not”. The former delimits the scope, the latter leaves an entrance;
both are written into the ledger, so a reader can tell whether a statement is out of scope or
still unfinished. The distinction matters especially in cross-paper citation: a statement
out of scope should not be cited as a conclusion of this paper, and an unfinished one
should not be cited as proved.
9.6
Conclusion
The conclusion in one sentence: what merging does to the gap is a question with an
equality, and the answer sits in the one angle for which the two channels compete. Of the
six results two are independent new machines (the interference identity and the minimal-
plus law), the rest being their unfoldings or their peers.
Second conclusion: the leakage is not an error. It contains no “true value plus devia-
tion” structure, only “which one was chosen”. This distinction decides two things—that
losslessness is a shape condition rather than a numerical one (the trichotomy), and that
the bound is always strict while the constant cannot be improved (the sharp constant).
Third conclusion: the choice of reading is not a matter of notation. The Dirichlet
and modular increments under merging can differ several-fold (the counterexample of
Section 8.2, 0.2 against 0.8), so “the merging is almost lossless in the convergence sense”
and “the merging is almost lossless in the smoothing sense” are two different assertions,
neither implying the other.
Fourth conclusion: the boundaries are clear. The four boundaries cover the directions
of factors, algebraic characterisation, non-reversibility and path crossing; outside them
the paper asserts nothing.
33


<!-- page 34 -->

Record of Falsifications and Corrections
This section registers the ideas that the paper’s own checks refuted. Each is written in
one format: the original idea, the mode of refutation, the destination of the asset. The
purpose is not self-criticism but to let the reader know which roads have been walked and
are closed.
Idea one: the leakage is a function of the residual norm and can therefore be esti-
mated directly from the norm of the cross block. Refuted by: the interference identity
gives the leakage as a function of the coupling angle, and the angle depends on how
the eigenvector is distributed over the two blocks, information the norm does not carry;
partitions with equal norms and different leakages exist in the census.
Destination:
the norm was demoted to a source of the width (the width of the sandwich is exactly
the cross-block norm), and the angle promoted to the principal variable of the leakage
(Theorem 4.1).
Idea two: the leakages of successive mergings accumulate, the bottom gap being
the smallest fibre gap minus the total leakage. Refuted by: in the three-level example,
changing the third leakage from 1 to 0.2 makes accumulation give 1.2 and convolution
1.4, which differ; and in the star ladder all three leakages are zero while the gap still
falls once, from 1 to 8/7. Destination: the minimal-plus law (Theorem 7.1) and masking
(Corollary 7.2), turning “dominating level” from an implicit notion into an explicit index.
Idea three: losslessness means the cross block vanishes, that is the partition is
decoupled from the flow.
Refuted by: the trichotomy requires only that the second
eigenspace meet one channel, not that the cross block vanish; flow consistency is sufficient
and not necessary, and lossless partitions with a non-zero cross block exist. Destination:
losslessness restated as a shape condition (Theorem 4.4), with the algebraic characteri-
sation registered as programme 9.4 and boundary G-2.
Idea four: the quadratic-form bound is attained somewhere non-trivially, hence is
“tight”. Refuted by: Theorem 5.1 gives a strict inequality with ratio always below one; the
ratio approaches one only as the coupling vanishes, so equality holds only in the trivial
limit. Destination: the bound restated as a first-order expansion, with improvability
moved from the constant to the structure (Corollary 5.3 and Section 5.3).
Idea five: alignment is a special case requiring an extra hypothesis, and general
conclusions are weaker than aligned ones. Refuted by: Proposition 5.2 proves the leakage
strictly decreasing in both slacks, so alignment is the maximal case rather than a special
one.
Destination: the two-mode conclusions promoted to a universal bound over all
mixed configurations (Corollary 5.3), and the scope of Chapter 5 widened accordingly.
Idea six: the merging effect under the modular reading does not exceed its Dirichlet
increment, so the latter can control the former. Refuted by: the star K(1, 3) with a two-
cluster partition, the original chain bipartite so the modular reading zero, the aggregate
reading 0.8 while the Dirichlet increment is only 0.2; the modular increment exceeds it
nearly fourfold. Destination: Theorem 8.2 gives the correct bound, the larger of the
changes of the two channel readings, and Corollary 8.3 identifies bipartite chains as the
systematic source.
Idea seven: the width of the sandwich can be used as an error estimate, that is the
fibre gap is approximately the smallest single-cluster gap. Refuted by: the maximal width
is about 1.2071, of the order of the gap, where the lower bound can fall near zero and the
approximation fails. Destination: the sandwich renamed a computable certificate rather
than an estimation method, and registered in Chapter 9 as a measurement (Reading 6.3).
34


<!-- page 35 -->

Idea eight: the census at n = 6 can be completed, pushing the conclusions to
the sixth order. Refuted by: at n = 6 there are 203 partitions and 26704 connected
graphs, about 5.4 million pairs; the cost estimate shows the classification conclusions
already stable at n = 5, one more dimension adding samples without changing the
form. Destination: registered as the not-run item C4 and boundary G-3, with a restart
condition.
One methodological registration: the six results were at first written as six vari-
ants of one inequality; the check showed that the trichotomy and the metric dichotomy
give criteria rather than variants, and that the minimal-plus law and the interference
identity give independent equalities. Destination: Table 9.1 arranges the results by what
they give—a number, a criterion, a bound—so that criterion-type statements are not
misread as estimates.
Remark
The translation of this article was done by Deepseek, and the mathematical modeling
and the literature review of this article were assisted by Deepseek.Please visit
https://github.com/cangzeng/agent-math-ledger,
https://github.com/cangzeng/agent-physics-ledger, and
https://github.com/cangzeng/falsification-ledger to find more open questions.
Comments and discussion are welcome!
References
[1] Chung, Fan R. K. Spectral Graph Theory. CBMS Regional Conference Series in
Mathematics 92. Providence, RI: American Mathematical Society, 1997.
[2] Mohar, Bojan. “The Laplacian Spectrum of Graphs.” In Graph Theory,
Combinatorics, and Applications, edited by Y. Alavi, G. Chartrand, O. R.
Oellermann, and A. J. Schwenk, 871–898. New York: Wiley, 1991.
[3] Fiedler, Miroslav. “Algebraic Connectivity of Graphs.” Czechoslovak
Mathematical Journal 23, no. 2 (1973): 298–305.
[4] Temple, George. “The Theory of Quantum Mechanics.” Proceedings of the Royal
Society A 119, no. 782 (1928): 276–293.
[5] Kato, Tosio. Perturbation Theory for Linear Operators. Classics in Mathematics.
Berlin: Springer, 1995.
[6] Levin, David A., Yuval Peres, and Elizabeth L. Wilmer. Markov Chains and
Mixing Times. 2nd ed. Providence, RI: American Mathematical Society, 2017.
[7] Diaconis, Persi, and Daniel Stroock. “Geometric Bounds for Eigenvalues of
Markov Chains.” The Annals of Applied Probability 1, no. 1 (1991): 36–61.
35


<!-- page 36 -->

[8] von Luxburg, Ulrike. “A Tutorial on Spectral Clustering.” Statistics and
Computing 17, no. 4 (2007): 395–416.
[9] Spielman, Daniel A., and Shang-Hua Teng. “Spectral Sparsification of Graphs.”
SIAM Journal on Computing 40, no. 4 (2011): 981–1025.
[10] Weyl, Hermann. “Das asymptotische Verteilungsgesetz der Eigenwerte linearer
partieller Differentialgleichungen.” Mathematische Annalen 71 (1912): 441–479.
[11] Courant, Richard. “Über die partiellen Differenzengleichungen der
mathematischen Physik.” Mathematische Annalen 100 (1928): 32–74.
[12] Davis, Chandler, and William M. Kahan. “The Rotation of Eigenvectors by a
Perturbation. III.” SIAM Journal on Numerical Analysis 7, no. 1 (1970): 1–46.
[13] Stewart, G. W., and Ji-guang Sun. Matrix Perturbation Theory. Boston:
Academic Press, 1990.
[14] Aldous, David, and James Fill. Reversible Markov Chains and Random Walks on
Graphs. Unpublished monograph, 2002.
[A] zhou, . changzheng ., & zhou, . ziqing . (2026). The Ladder of Truncation A: A
Unified Criterion for Hard Truncation, Soft Truncation, and Meta-Truncation.
Zenodo. https://doi.org/10.5281/zenodo.23148873
[B] zhou, . changzheng ., & zhou, . ziqing . (2026). The Ladder of Truncation B: The
Paradigm of Algebraic Hard Truncation—From Hurwitz’s Theorem to G2 Rigid
Anchoring. Zenodo. https://doi.org/10.5281/zenodo.23151835
[C] zhou, . changzheng ., & zhou, . ziqing . (2026). The Ladder of Truncation C:
Spectral Gap Preservation and Regularity Boundaries—Second-Order
Convergence of Elliptic Operator Discretizations and the Infeasibility Boundary
Calibration for the Three-Dimensional Navier–Stokes Problem. Zenodo.
https://doi.org/10.5281/zenodo.23156381
[D] zhou, . changzheng ., & zhou, . ziqing . (2026). The Ladder of Truncation D: An
Introductory Anatomy of Geometric Soft Truncation—Explicit Construction of
the Five-Configuration, Exact Volume Arithmetic, and Dimensional Fate. Zenodo.
https://doi.org/10.5281/zenodo.23177031
[E] zhou, . changzheng ., & zhou, . ziqing . (2026). The Ladder of Truncation E:
Bookkeeping Recalculation of the Four-Dimensional Kakeya Combinatorial
Ceiling—Lattice Extremality Conjecture, Fixed-Order Scheme Classes, and the
Information Kernel Criterion. Zenodo.
https://doi.org/10.5281/zenodo.23179661
[F] zhou, . changzheng ., & zhou, . ziqing . (2026). The Ladder of Truncation F:
Meta-Truncation—The Non-Self-Bootstrapping of the Rule Ladder and the
Three-Layer Rigid Architecture. Zenodo.
https://doi.org/10.5281/zenodo.23182796
36


<!-- page 37 -->

[G] zhou, . changzheng ., & zhou, . ziqing . (2026). The Ladder of Truncation G:
Categorical Unification—A Diagonalization Witness of Three Truncation
Traditions in the Category of Sets. Zenodo.
https://doi.org/10.5281/zenodo.23200767
[H] zhou, . changzheng ., & zhou, . ziqing . (2026). The Ladder of Truncation H:
Residue as Boundary—Topological Effects of Truncation Points and Global
Reconstruction of Hierarchical Chains. Zenodo.
https://doi.org/10.5281/zenodo.23202905
[I] zhou, . changzheng ., & zhou, . ziqing . (2026). The Ladder of Truncation I:
Application Landscape and Open Boundaries—Cosmology, Origin of Life,
Cryptography, and the Honest List. Zenodo.
https://doi.org/10.5281/zenodo.23206128
[J] zhou, . changzheng ., & zhou, . ziqing . (2026). The Ladder of Truncation J:
Failure of Injectivity at the Budget Crossing—Three-Tiered Truncation
Completion for Strings, the Planck Scale, and Cosmic Selection. Zenodo.
https://doi.org/10.5281/zenodo.23226010
[K] zhou, . changzheng ., & zhou, . ziqing . (2026). The Ladder of Truncation K:
Adjoint Construction of Coalescence and Splitting—Monads, Algebraic
Characterization, and Universal Properties on the Category of Partitioned
Networks. Zenodo. https://doi.org/10.5281/zenodo.23231410
[L1] zhou, . changzheng ., & zhou, . ziqing . (2026). The Ladder of Truncation L1:
Triangulated Realization of Cohomological Carriers—Euler-Factor Defect Chain
Complex. Zenodo. https://doi.org/10.5281/zenodo.23824814
[L2] zhou, . changzheng ., & zhou, . ziqing . (2026). The Ladder of Truncation L2:
Generation-Side Identity and Extension-Side Rupture—A Split Adjudication of
the Member-Layer Criterion and the Selberg Axiom System. Zenodo.
https://doi.org/10.5281/zenodo.23827827
[L3] zhou, . changzheng ., & zhou, . ziqing . (2026). The Ladder of Truncation L3:
Zero-Reference Spectral Zeta Construction and the Weil Bridge—O-L3 Debt
Decomposition and First-Layer Closure. Zenodo.
https://doi.org/10.5281/zenodo.23830074
[L] zhou, . changzheng ., & zhou, . ziqing . (2026). The Ladder of Truncation L: The
Riemann Hypothesis as a Truncation Coordinate at the Number-Theoretic
Layer—Residue Locking of Successful Structure Generators at the Analytic
Boundary. Zenodo. https://doi.org/10.5281/zenodo.23231800
[M] zhou, . changzheng ., & zhou, . ziqing . (2026). The Ladder of Truncation M:
Conditional Bidirectional Theorem for Spectral Gap Closure and Singularity
Formation—Characteristic Transport Network Criterion for the Burgers Equation.
Zenodo. https://doi.org/10.5281/zenodo.23250760
[N] zhou, . changzheng ., & zhou, . ziqing . (2026). The Ladder of Truncation N: Sign
Criterion for Coalescence Spectral Effects—Spectral Decomposition Theorem for
37


<!-- page 38 -->

Flow-Consistent Coalescence of Reversible Chain Flows. Zenodo.
https://doi.org/10.5281/zenodo.23257854
[O] zhou, . changzheng ., & zhou, . ziqing . (2026). The Ladder of Truncation O: The
Certified Value of the Four-Dimensional Kakeya Second-Order Cauchy–Schwarz
Bookkeeping Is Exactly Two, and the Calibration of the Necessity of Third-Order
Data. Zenodo. https://doi.org/10.5281/zenodo.23258251
[P] zhou, . changzheng ., & zhou, . ziqing . (2026). The Ladder of Truncation P:
Precision Loss of Coarse-Grained Readings—Spectral Leakage Theorems for
Markov Chain Aggregation and the Second-Order Certification Ceiling of
Geometric Bookkeeping. Zenodo. https://doi.org/10.5281/zenodo.23631561
[Q] zhou, . changzheng ., & zhou, . ziqing . (2026). The Ladder of Truncation Q:
Perturbation Series as Truncation Coordinates—Spectral Relocation of Dyson
Divergence and the Fiber Ledger. Zenodo.
https://doi.org/10.5281/zenodo.23634736
[R] zhou, . changzheng ., & zhou, . ziqing . (2026). The Ladder of Truncation R: The
Material of Coordinates and the Mass of Death—Seven Exact Laws in the
Instance–Predictor Model. Zenodo.
https://doi.org/10.5281/zenodo.24958849
A
The Master Table of Readings
This appendix collects the readings scattered through the text into one table, for
item-by-item checking. Each row corresponds to one numbered reading, the third
column being its discriminant and the fourth the record number.
Table A.1: Readings and their discriminants
Reading
Content
Discriminant
Record
4.4
check of the identity
residual 1.1 × 10−15
record C1
4.5
extremal example
leakage 0.707107
record C2
4.6
trichotomy criterion
zero counterexamples
record C1
5.4
strictness
minimal margin 0.006984
record C1
6.3
width of the sandwich
maximum 1.2071
record C1
7.3
star ladder
gaps 1, 1, 1, 8/7
record C2
7.4
minimal-plus law
2052 points, deviation zero
record C3
8.4
metric dichotomy
three counts 223, 85, 107
record C1
9.1
master table
36906 pairs, no negative instance
record C1
Reading of Table A.1. The second column is the short name of the reading, the fourth
the record number. Entries citing C2 have an independent recomputation in rational
arithmetic; those citing C1 have the floating-point path only, with a sampled recheck.
38


<!-- page 39 -->

B
Notes on the Recomputation
All readings were produced by six scripts, depending on standard numerical and
symbolic libraries, run on one machine, with no random sampling.
The first script implements the core readings: the spectrum of the symmetrised
Laplacian, the construction of the aggregate chain (inter-cluster weight summed over
ordered pairs, carrying the self-loop mass inside clusters), the fibre gap (the compressed
eigenvalue on the cluster-zero-sum subspace), the enumeration of partitions, the cross
block and the modular reading. The second implements the trichotomy criterion and
the metric statistics. The third implements the ladders and the level-by-level ledger.
The fourth implements the exact rational path: the characteristic polynomial generated
symbolically, the roots separated rationally, the leakage obtained by subtracting two
rational numbers. The fifth rechecks the three worked examples along both paths. The
sixth produces the ratio table of the two-mode model.
Mode of recomputation: run the scripts in order, write the readings into several data
files; every number cited in the text can be found as an entry there, and an entry
records the index of the (graph, partition) pair, so that text and readings are traceable
into each other.
Note on accuracy: the floating-point path uses thresholds 10−9 for losslessness and
10−12 for negative leakage; the exact path uses none. The comparison of the two paths
was done on 630 exactly representable samples, with deviation zero.
Environment: one machine, no parallelism. All enumerations are deterministic, with no
random sampling, so the readings are reproducible digit by digit. Differences between
machines can arise only in the underlying linear-algebra library, at the magnitude 10−16,
below every threshold used here.
The order of the cost must be recorded: two eigendecompositions are cubic each,
negligible against the cost of enumerating partitions (a Bell number), so the bottleneck
of the census is the enumeration and not the spectrum. This explains why the paper
stops at n = 5: at n = 6 the number of pairs is about 5.4 million, still computable but
no longer necessary.
C
Complete Data for the Three Worked Examples
The three worked examples are the three-point two-mode example, the five-point
three-cluster extremal example and the star ladder. All their data can be checked by
hand, so this appendix lists numbers without derivations.
Table C.1: The three worked examples
Example
Original gap
Aggregate gap
Fibre gap
Leakage
three-point two-mode
1
2
2
1
five-point three-cluster
0.292893
1
1
0.707107
star ladder, bottom
1
1
1
0
Reading of Table C.1. The third column is in both examples not smaller than the first,
in agreement with non-negativity; the fourth equals the smaller of the second and third
minus the first, in agreement with the definition. The bottom row of the star ladder has
zero leakage, showing that level lossless, while the four gaps of the ladder still change
from 1 to 8/7—a change coming from a higher level, not caused by the leakage of this
one.
39


<!-- page 40 -->

Acknowledgements
The author thanks the maintainers of the open ledgers cited in the introduction for
preserving the record of failed routes, and the anonymous readers of the earlier papers
of this series, whose insistence on separating proof from measurement shaped the ledger
format of Chapter 2.
Statement of Authorship
Zhou Changzheng: conceptualisation, mathematical modelling, proofs, computation,
writing. Zhou Ziqing: literature survey, translation, verification of the readings,
preparation of the manuscript. Both authors have read and approved the final text. No
conflict of interest is declared. All scripts, data files and record outputs are archived
with the paper; the readings of Chapter 2 can be recomputed from them without access
to any proprietary resource.
40
