

<!-- page 1 -->

The Ladder of Truncation E: Bookkeeping
Recalculation of the Four-Dimensional Kakeya
Combinatorial Ceiling—Lattice Extremality
Conjecture, Fixed-Order Scheme Classes, and the
Information Kernel Criterion
Zhou Changzheng, Zhou Ziqing
Email: ziqing-zhou@outlook.com
October 6, 2026
Abstract
This paper addresses a decidable quantitative question: whether the certified
supremum of pure combinatorial counting methods for the four-dimensional Kakeya
problem is exactly 3. The answer is organized into four layers. The first layer is the
bookkeeping skeleton: within the Wolff axioms, the four-dimensional lower bound
is independently re-derived; the bush argument gives the certified lower box dimen-
sion 5/2, the hairbrush argument gives the certified lower box dimension 3, and
all exponential losses are concentrated in the multiplicity compression step. The
second layer is the conceptual core: pure combinatorial methods are operationally
defined as legal scheme classes on fixed-order incidence data, the Wolff bookkeeping
inequality chain is organized into a linear program, and two load-bearing conjec-
tures are stated.
The bookkeeping extremality conjecture SLP asserts that the
optimal value of this linear program is attained up to a constant factor on lattice-
type tube families; the fiber-wise volume extremality conjecture Svol asserts that
within every fiber of realizable counting vectors there exists a legal family whose
union volume is of the same order as δ. Within this framework, the certified supre-
mum of the bookkeeping-accessible fixed-order scheme class is identically equal to
the optimal value ELP of the bookkeeping linear program; this identity does not
depend on any conjecture. The computation of the bookkeeping skeleton indicates
ELP = 3, in which the attainability part (ELP not less than 3) is proved within
the bookkeeping chain, while the optimality part (ELP not greater than 3) requires
a dual feasible certificate or an extremal feasible configuration that has not yet
been obtained; this is registered as debt G-9. Before G-9 is settled, the reading
“the supremum equals 3” is a conditional reading; the conclusion that the certified
supremum of any fixed-order legal scheme class equals 3 is conditional on Svol. The
third layer is an explicit model: the gap constant is determined to be approximately
0.0586 under three public assumptions, and the model assumptions and sensitivity
are made public together with the conclusion. The fourth layer is a conditional
framework: a conservative information channel (information kernel) is constructed
to cross the gap, and its axioms, existence criterion, and crossing inequality are
given. The four layers are not conflated; the bookkeeping re-derivation, definitions,
1


<!-- page 2 -->

conjectures, conditional theorems, model outputs, and machine-check evidence each
carry independent epistemic status declarations.
Keywords: Kakeya set; combinatorial ceiling; Wolff axioms; lattice extremality; fixed-
order scheme class; information kernel; resolution limit.
1
Introduction: A Decidable Quantitative Question
1.1
Historical Scale
The historical scale of the Kakeya problem is clearly verifiable. Besicovitch (1928) con-
structed a planar set of Lebesgue measure zero that contains every direction, proving that
full directional coverage and positive measure can be separated. Davies (1971) solved the
two-dimensional case: the Hausdorff dimension of a planar Kakeya set is two.
The
three-dimensional lower bound went through Wolff’s (1995) 5/2 lower bound (bush and
hairbrush arguments), the positive advance beyond 5/2 obtained by Katz, Laba, and Tao
(2000) using the two-ends condition, the subsequent advance by Katz and Tao (2002),
and finally the complete solution announced by Wang and Zahl (2025): the Hausdorff
dimension of a three-dimensional Kakeya set is three. Four and higher dimensions remain
open to this day.
The accepted facts in four dimensions are as follows: the supremum of the Hausdorff
dimension certifiable by pure combinatorial counting methods has long remained at 3.
The inputs on which all historical attempts to go beyond 3 relied have been recognized
as leaving the pure combinatorial category. This paper does not ask the conjecture itself,
but only a narrower, more decidable quantitative question: is remaining at 3 a temporary
description of a technical state, or a rigid endpoint of some scheme class; and in what
quantitative form does the gap around this endpoint exist on the combinatorial side. In
this paper, certified dimension uniformly adopts the lower box dimension convention:
if the union volume V of a tube family is uniformly not less than c times δ4−s for all
sufficiently small δ, then the certified lower box dimension is at least s. A lower box
dimension lower bound does not directly control the Hausdorff dimension upper bound;
if a Hausdorff dimension conclusion is needed, a bridge from the union volume lower
bound to the Hausdorff lower bound must be supplied separately.
1.2
The Question and the Four-Layer Answer of This Paper
The answer of this paper is divided into four layers, and the epistemic status of each layer
is not conflated with the others. The first layer is the bookkeeping skeleton: within the
Wolff axioms, the four-dimensional lower bound is independently re-derived, confirming
that the output certifiable by the bookkeeping chain is 3, with all losses concentrated in
the multiplicity compression step; this layer is a re-derivation rather than a new proof.
The second layer is the conceptual core: pure combinatorial methods are operationally
defined as legal scheme classes on fixed-order incidence data, the bookkeeping inequality
chain is organized into a linear program, and two load-bearing conjectures are stated—the
2


<!-- page 3 -->

bookkeeping extremality conjecture SLP and the fiber-wise volume extremality conjecture
Svol. Within this framework, the certified supremum of the bookkeeping-accessible fixed-
order scheme class is identically equal to the optimal value ELP of the bookkeeping
linear program; this identity does not depend on any conjecture. The computation of
the bookkeeping skeleton indicates ELP = 3, in which the attainability part is already
proved within the bookkeeping chain, and the optimality part is registered as debt G-9
(Appendix G). Before G-9 is settled, “the supremum equals 3” is a conditional reading;
the conclusion that the certified supremum of any fixed-order legal scheme class equals 3 is
conditional on Svol. The third layer is an explicit model: the gap constant is determined to
be approximately 0.0586 under three public assumptions; this numerical value is a model
output and does not correspond to any published literature constant. The fourth layer is a
conditional framework: to cross the gap, a conservative information channel (information
kernel) is constructed, and its axioms, existence criterion, and crossing inequality are
given.
Layer 1: Bookkeeping skele-
ton Re-derivation inside Wolff
axioms Output endpoint 3 Lo-
cate exponential losses
Layer 2: Fixed-order scheme
layer Legal scheme classes and
bookkeeping linear program
Identity: supremum equals
ELP Conjectures SLP and
Svol
Layer 3: Explicit model Gap
constant estimate ≈0.0586
under stated assumptions
Sensitivity and reproducibility
Layer 4: Information kernel
Conservative channel spec-
ification Axioms existence
sketch and crossing criterion
Legend: Solid arrows indicate logical dependence of definitions and
statements across layers. Model output and information-kernel frame-
work do not enter the bookkeeping proof chain unless explicitly stated.
Figure 1: Four-layer structure and dependency flow of the paper.
1.3
Discipline and Honest Boundaries
Three disciplines run through the whole paper.
First, epistemic layering: literature
facts, bookkeeping re-derivations, definitions, conjectures, conditional theorems, model
3


<!-- page 4 -->

outputs, and machine-check evidence—these seven classes of objects each carry a status
declaration and are not conflated.
Second, numerical reproducibility: machine-check
protocols and results are listed step by step in the appendices; for any machine check
whose specification is insufficient to support independent reproduction, its reading is
downgraded to a phenomenological indication and registered as a debt, and does not
enter any proof chain under the name of evidence. Third, a restraint declaration: this
paper does not prove any new case of the Kakeya conjecture; the load-bearing objects of
the whole paper are the two conjectures SLP and Svol and one computational debt G-9;
the conditional prefix cannot be removed before the corresponding object is proved or
disproved.
1.4
Interface with Previous Volumes of the Series
This paper is Volume E of the Ladder of Truncation series. The previous volumes A–D
(Zhou and Zhou 2026a–d) established the genealogy of the truncation concept: Volume A
gives a unified criterion for hard truncation, soft truncation, and meta-truncation; Volume
B establishes the algebraic paradigm of hard truncation; Volume C proves spectral gap
preservation and regularity boundaries, and calibrates the infeasibility boundary; Volume
D dissects the five-configuration of geometric soft truncation, exact volume arithmetic,
and dimensional fate. The present volume inherits this genealogy and operationalizes
“truncation” as a scheme class on fixed-order incidence data: an m-th order truncation
retains only the tube–tube and tube–point incidence counts up to order m, and a fixed-
order scheme class is the counting form of truncation; the information kernel of Chapter
8 is the framework specification on the combinatorial counting side of the conservative
channel of soft truncation.
The spectral gap concept in the previous volumes is re-
registered in Chapter 8 of this volume as a framework-level convention, and its translation
relation is debt G-5. The assertions of the previous volumes are not cited by any proof
in this volume; all load-bearing structures of this volume are self-contained, and deleting
the series self-citations does not affect the statement or proof of any theorem, conjecture,
or machine check.
2
Preliminaries:
Encoding Objects, Wolff Axioms,
and the Bookkeeping Skeleton
2.1
Encoding Objects and the Convention for Certified Dimen-
sion
In four-dimensional Euclidean space, a directional δ-tube means a right circular cylinder
whose axis is a unit direction, whose cross-section is a three-dimensional ball of radius δ,
and whose length is 1. The volume of a single δ-tube is the cross-sectional volume times
the length, of order δ3, denoted by O(δ3). All constants below mean positive constants
independent of δ; the same symbol c may take different values in different inequalities,
but must not depend on δ.
4


<!-- page 5 -->

Scale symbol convention. In this paper, the tube cross-section radius and the
directional separation scale are taken to be the same parameter δ. If somewhere the two
need to be distinguished, they are denoted respectively by δtube and δangle; throughout the
paper the default is δtube = δangle = δ. The simulation setting δ = 0.35 in Machine Check
3 simultaneously serves both meanings, i.e. it is a finite-scale instance of this convention.
Wherever the information measure S(σ), spectral concepts, or the conjecture prefixes
SLP, Svol are involved, S is an independent symbol and has no relation to the scale δ; for
the avoidance declaration see Appendix B.1.
A family of δ-tubes is called a legal family if the angular distance between any two
directions in its direction set on the unit sphere S3 is at least δ. From the volume ratio of
δ-separated spherical caps on S3, the number N of tubes in a legal family is of the same
order as the negative third power of δ, i.e. N and δ−3 satisfy two-sided constant control.
This paper only treats legal families in this direction-separation sense.
For a legal family F, denote its union volume by V (δ). The “certified dimension” in
this paper adopts the lower box dimension convention, specifically as follows. Let E be
a bounded set in four-dimensional Euclidean space, and let Nδ(E) denote the minimum
number of balls of radius δ needed to cover E. The lower box dimension of E is defined
by
dimLB(E) = lim inf
δ→0
log Nδ(E)
log(1/δ) .
Equivalently, if there exists a constant c > 0 such that Nδ(E) ≥cδ−s for all sufficiently
small δ, then dimLB(E) ≥s.
Since each ball of radius δ has volume O(δ4), if E is
contained in the union of Nδ(E) δ-balls, then
V (δ) ≤Nδ(E) · O(δ4).
Therefore, if the union volume satisfies the lower bound
V (δ) ≥cδ4−s
uniformly for all sufficiently small δ, then necessarily
Nδ(E) ≥c′δ−s,
and hence dimLB(E) ≥s. Conversely, if dimLB(E) ≥s, then there exists a sequence
δ →0 such that Nδ(E) ≥cδ−s, but the union volume lower bound requires stronger
uniformity, i.e. it must hold uniformly for all sufficiently small δ. What is verified at
the bookkeeping level in this paper is precisely this union volume lower bound holding
uniformly in δ.
In particular, certified dimension 3 is equivalent to the union volume satisfying
V (δ) ≥cδ
for all sufficiently small δ; certified dimension 5/2 is equivalent to
V (δ) ≥cδ3/2
for all sufficiently small δ.
It must be clearly distinguished from Hausdorff dimension. The standard relation is
dimH(E) ≤dimLB(E) ≤dimUB(E),
5


<!-- page 6 -->

where dimH is Hausdorff dimension, dimLB is lower box dimension, and dimUB is upper
box dimension. Therefore, the δ-uniform lower bound on union volume directly gives a
lower box dimension lower bound, and does not directly give a Hausdorff dimension lower
bound. If one wants to deduce a Hausdorff dimension lower bound from the lower box
dimension lower bound, one must supply an additional bridging argument, for example
constructing a measure with sufficient regularity and verifying the energy integral condi-
tion. This bridge is not part of the bookkeeping skeleton of this chapter, and this paper
does not conflate the two. In what follows, “certified dimension”, unless otherwise stated,
always means lower box dimension; any statement involving Hausdorff dimension must
be declared separately and accompanied by a bridge.
2.2
Wolff Axioms and the Operational Definition of Pure Com-
binatorial Methods
Since Besicovitch, all Kakeya-type arguments prior to hard analysis operate within four
constraints, called the Wolff axioms. First, single-tube volume control: the volume of each
δ-tube is O(δ3), and the projection area of the tube in any fixed direction is controlled.
Second, ball-tube intersection control: the intersection volume of each ball of radius r
with the δ-tubes in the family is proportional to the corresponding powers of r and
δ, with constants independent of the tube directions and positions. Third, directional
angular separation: in a legal family, the angle between any two tube directions is at
least δ. Fourth, subadditivity of union volume: if a legal family is divided into several
subfamilies, then the total union volume does not exceed the sum of the union volumes
of the subfamilies.
This paper first operationally defines pure combinatorial methods as: any compu-
tation performed using only tube-tube intersection counts, tube-point incidence counts,
and the aggregation of these counts in various moments. This definition does not claim
to exhaust all possible concepts of method in mathematics, but rather gives a statable,
checkable family. Later chapters will give a more precise version, namely the fixed-order
scheme class. The verbal definition in this section is its prototype.
2.3
The Bookkeeping Skeleton: Bush and Hairbrush
The goal of the bookkeeping skeleton is to independently re-derive the four-dimensional
lower bound within the Wolff axioms, confirm that the certified lower box dimension
output of pure combinatorial counting is 3, and locate all exponential losses.
6


<!-- page 7 -->

Bush case High multiplicity at one
point m(p) ≥N1/2 Volume bound
V ≳δ3/2 Certified dimension 5/2
Hairbrush case Many tubes meet a
stem tube Multiplicity compression
step forces V ≳δ Certified dimension 3
Non-high-multiplicity regime Use in-
cidence counting and subadditivity to
control overlaps and locate loss sources
Loss localization Exponential loss con-
centrates in multiplicity compression
All other steps are constant-tight up to
factors
Legend: Boxes summarize the three bookkeeping branches and the
identified bottleneck. The hairbrush branch is the only place where
an exponential loss can enter through multiplicity compression.
Figure 2: Bookkeeping skeleton roadmap: bush vs hairbrush and where the loss occurs.
2.3.1
The Bush Case
Assume there exists a point p through which at least N 1/2 tubes pass. The δ-neighborhood
of p is a four-dimensional ball of volume order δ4. Each tube passing through p has
intersection volume with the δ-neighborhood of p of order δ4, but these overlaps all occur
within that neighborhood. Since each tube has total length 1 and single-tube volume δ3,
the m(p) tubes passing through p do not overlap in the part away from p up to at least
a fixed proportion. More precisely, the union volume of these m(p) tubes is at least
c · m(p) · δ3 −O(δ4).
When m(p) ≥N 1/2 and N is of the same order as δ−3, m(p) · δ3 is of the same order as
δ3/2, while δ4 is a higher-order small quantity than δ3/2. Therefore there exists a constant
c1 > 0 such that
V (δ) ≥c1 · N 1/2 · δ3.
Substituting N of order δ−3, we obtain
V (δ) ≥c2 · δ3/2.
The exponent 3/2 of this lower bound corresponds to certified dimension
4 −3/2 = 5/2.
Therefore, the bush case alone certifies lower box dimension 5/2.
2.3.2
Counting Control in the Non-High-Multiplicity Case
If there is no point through which more than N 1/2 tubes pass, i.e. for every point x,
m(x) < N 1/2. For each tube T, its volume δ3 is fully allocated to the points it covers.
By a Fubini-type counting identity,
∑︂
x
m(x) · δ4 ≥c3 · N · δ3,
7


<!-- page 8 -->

where the sum runs over δ-separated grid cells covering the union, m(x) is the covering
multiplicity on the cell, δ4 is the volume of a single cell, and c3 is a fixed discount for
tube self-overlap, independent of δ. Equivalently, m may be viewed as a density on δ4-
cells, in which case ∑︁
x m(x) is shorthand for the δ4-weighted sum. Since the maximum
multiplicity does not exceed N 1/2, the union volume satisfies
V (δ) ≥
∑︁
x m(x) · δ4
max m(x)
≥c3 · N · δ3
N 1/2
= c3 · N 1/2 · δ3.
Again substituting N of order δ−3, we obtain
V (δ) ≥c4 · δ3/2.
Therefore the non-high-multiplicity case is of the same order as the bush case. Here di-
viding the total incidence by the maximum multiplicity loses all second-order information
of the multiplicity distribution; this step is called multiplicity compression.
2.3.3
The Hairbrush Case
Fix a tube B. Tubes whose angular distance from B does not exceed δ are called nearly
co-directional tubes of B, and their set is denoted by H(B). Each tube in H(B) has
axis making angle at most δ with the axis of B, so its direction falls into the δ-angular
neighborhood of B. Project each tube in H(B) along the transverse three-dimensional
space of B, obtaining thin cylinders in the transverse space, with cross-sectional radius
still of order δ and length constrained by the length of B.
The incidence structure of these thin cylinders, after the projection step, reduces to a
point-line incidence problem in the plane, to which Szemer´edi–Trotter type inequalities
apply. Wolff’s original computation gives a dichotomy: either the nearly co-directional
structure degenerates into the bush-favorable case, returning to the treatment of 2.3.1;
or the incidence inequality directly yields
V (δ) ≥c5 · δ.
The exponent 1 is exactly 4 −3, corresponding to certified lower box dimension 3.
All exponential loss occurs in one step: the equivalent replacement of the multiplicity
spectrum by its maximum, of the same type as the multiplicity compression in 2.3.2. The
difference δ1/2 between the bush output δ3/2 and the hairbrush output δ is completely
explained by this step; apart from this, every inequality in the chain is lossless in the
exponent sense.
2.3.4
Arithmetic Verification of the Bookkeeping Skeleton
Take δ to be 2−4, 2−8, 2−12. The certified lower bound output by the bush is δ3/2, and
the lower bound for the target certified dimension 3 is δ. Their ratio is δ1/2, which is
successively 0.25, 0.0625, 0.015625, tending to zero as δ decreases. This confirms that
the bush alone is insufficient to certify dimension 3, and that all exponential loss in the
hairbrush argument is concentrated in the multiplicity compression step.
8


<!-- page 9 -->

2.4
Status Declaration
The bookkeeping skeleton in this section is an independent re-derivation of Wolff’s argu-
ment in four dimensions; the source of each inequality can be checked in Wolff’s original
structure (Wolff 1995). The contribution of this paper is not at this layer, but in later
chapters, where pure combinatorial methods are objectified as fixed-order scheme classes,
and their certified supremum is discussed. The certified dimension in this section is al-
ways understood in the lower box dimension convention; if Hausdorff dimension is needed
later, a bridge from the union volume lower bound to the Hausdorff lower bound must
be supplied, and this paper does not conflate the two.
3
Precise Definition of Schemes and the Lattice Ex-
tremality Conjecture
3.1
The m-th Order Incidence Data Vector
Let m be a fixed positive integer, independent of the scale δ. For a legal family F, define
its m-th order incidence data vector c(F) to be the following finite list: total number
of tube-pair intersections, number of triple intersection points, up to m-fold intersection
points, maximum multiplicity at a single point, hairbrush multiplicity spectrum, bush
multiplicity spectrum, and first and second moments of the directional multiplicity spec-
trum. Here the hairbrush multiplicity spectrum means the distribution histogram of the
number of nearly co-directional tubes when a tube is fixed, with fixed bins; the bush
multiplicity spectrum means the distribution histogram of high-multiplicity points and
the number of tubes in their δ-neighborhoods. This list is fixed, finite, independent of δ,
and each item is a mechanically countable object.
Denote by Cm the set of all realizable m-th order incidence data vectors. Realizable
means there exists at least one legal family F such that c(F) = c. If c does not belong to
Cm, the counting-vector fiber is called empty. All later legality statements are developed
only for fibers with c ∈Cm; empty fibers do not participate in the supremum.
3.2
Legal Schemes and the Supremum of Certified Dimension
An m-th order scheme Σ is a map from Cm to the real numbers. For c ∈Cm, denote
its output by e = Σ(c). Here e represents the lower box dimension lower bound that the
scheme claims to certify on the fiber corresponding to the counting vector c.
Call Σ legal if the following assertion holds: for every c ∈Cm, for every legal family
F, if c(F) = c, then the union volume V (F) satisfies
V (F) ≥c′ · δ4−e
uniformly for all sufficiently small δ. Here e = Σ(c), and c′ is a positive constant allowed
to depend on Σ and c, but not on δ, and not on F. Here “uniformly for all sufficiently
small δ” means there exists δ0 > 0 such that the inequality holds for all 0 < δ < δ0; both
δ0 and c′ may depend on Σ and c, but not on the specific family F.
9


<!-- page 10 -->

The order of quantifiers in this definition cannot be exchanged. The correct reading
is: first fix a realizable counting vector c, then fix the output e of the scheme at that c,
and then require that every legal family F in that fiber satisfying c(F) = c obey the same
volume lower bound. The wrong reading is to take “there exists some family satisfying
the lower bound” as legality; that would replace an existential quantifier by a universal
quantifier, allowing the scheme to select only favorable families and avoid difficult ones.
The supremum of certified dimension em is defined as the supremum of the outputs
of all legal m-th order schemes at realizable counting vectors:
em = sup{Σ(c) : c ∈Cm, Σ is a legal m-th order scheme}.
Here the supremum is taken only over realizable fibers. If empty fibers were allowed to
participate, any scheme could assign arbitrary values on empty fibers, and the supremum
would lose meaning. This definition is consistent with the lower box dimension conven-
tion: if V (F) ≥c′ · δ4−e holds uniformly for all families in the fiber, then the lower box
dimension of the union is at least e. This paper does not claim that this definition ex-
hausts all possible concepts of method in mathematics; it gives a statable and checkable
scheme class.
Declaration 1: m being fixed is a key restriction. Schemes that allow m to grow with
log(1/δ) do not belong to this scheme class. Historically, the work that went beyond the
counting framework belongs precisely to this latter type.
Declaration 2: the output e of a legal scheme is a real number. If e > 4, then 4−e < 0,
and δ4−e diverges as δ →0, while the union volume is bounded, so a legal scheme cannot
output e > 4. If 3 < e < 4, then 4 −e lies between 0 and 1, and δ4−e is larger than δ,
so legality requires a volume lower bound stronger than certified dimension 3. Therefore,
if the supremum em equals 3, it means that no legal scheme can uniformly certify lower
box dimension greater than 3 in every fiber.
3.3
The Wolff Bookkeeping Linear Program
Write the inequality chain of Section 2.3 as a linear program. The variables are the allo-
cation weights of volume credits on tubes and substructures, including: credits allocated
to single tubes, incidence credits allocated to points, credits allocated to hairbrush struc-
tures, credits allocated to bush cores, slack variables for point-tube incidence indicators,
and multiplicity spectrum variables. The constraints are of five types: single-tube volume
constraints, point-multiplicity constraints, Szemer´edi–Trotter type incidence inequality
constraints, union subadditivity constraints, and multiplicity spectrum consistency con-
straints. The objective is to maximize the exponent e such that the total credit is at least
c′ · δ4−e, where c′ is allowed to depend on the scheme and the counting vector but not on
δ. The optimal value of this linear program is denoted by ELP, the certification ability
of the bookkeeping chain.
The computation of the bookkeeping skeleton indicates ELP = 3. This numerical
statement must be decomposed into two parts of independent status.
The first part is attainability, ELP not less than 3: the hairbrush argument yields
V (δ) ≥c5δ, and each of its steps can be translated into variables and constraints of the
above linear program, so the linear program has a feasible scheme with value not less
than 3. This part is unconditional.
10


<!-- page 11 -->

The second part is optimality, ELP not greater than 3: there is no feasible scheme
with value greater than 3, equivalently the linear program has a dual feasible certificate,
or there exists an (abstract or real) configuration satisfying the five types of constraints
such that its total credit is capped at order δ. At present there is no known dual feasible
certificate, nor any known such extremal configuration. This gap is registered as debt G-9
(Appendix G). Before G-9 is settled, “ELP = 3” is retained as a bookkeeping computation
indication, and as an optimal-value assertion it is a conditional assertion.
ELP is a quantity at the bookkeeping object layer; it describes the supremum of lower
box dimension certifiable within the Wolff axioms through the bookkeeping inequality
chain.
3.4
Lattice Configurations and the Lattice Extremality Conjec-
ture
Take the tube axis directions to be a lattice direction set of rational slopes truncated by
height, and the tube positions to be integer lattice translations, so that tubes in the same
cluster intersect pairwise transversely, and then truncate by angular separation into a
legal family. Such configurations are called lattice-type configurations.
Lattice extremality conjecture, denoted SLP. There exists a constant C ≥1 such
that the optimal value of the linear program of Section 3.3 is attained on lattice-type
configurations within a factor C: for all sufficiently small δ, the linear program value of
the lattice-type input is not less than ELP/C.
This conjecture concerns only the attainability of the optimal value of the bookkeeping
linear program on lattice-type inputs. It asserts extremality at the bookkeeping device
layer, not extremality of the true union volume within every realizable counting-vector
fiber. Specifically, when SLP holds, one can conclude that the bookkeeping chain cannot
certify an exponent greater than 3 on lattice-type inputs; but it does not imply that
every realizable counting-vector fiber contains a family with sufficiently small volume,
and therefore cannot by itself imply that the certified supremum of the fixed-order scheme
class equals 3.
The fixed-order scheme class supremum theorem also requires a fiber-wise volume
extremality condition: for every realizable m-th order counting vector c, and every suffi-
ciently small δ, there exists a legal family F such that c(F) = c and V (F) ≤C · δ. This
condition guarantees that any legal scheme with output e > 3 will encounter in that fiber
a family with volume not exceeding C · δ, while legality requires V (F) ≥c′ · δ4−e; when
3 < e < 4, δ4−e is larger than δ, and a contradiction arises for sufficiently small δ. The
precise statement of this fiber-wise volume extremality condition and its relation to SLP
are developed in Chapter 4.
3.5
Reasons for a Conjecture Rather than a Theorem
The constant tightness of Szemer´edi–Trotter type inequalities on integer grids has a
closed-form proof: on an n × n grid, the ratio of the exact incidence number to the main
term is always the cube root of 2. But the linear program of the Wolff chain contains
the joint constraints of bush, hairbrush, and multiplicity compression, and its lattice
extremality is the conjunction of grid tightness and hairbrush structure. At present no
11


<!-- page 12 -->

literature proves this joint extremality, and machine checks cannot replace a proof. SLP
is therefore registered as a conjecture.
SLP is a bookkeeping extremality conjecture, not a volume extremality conjecture.
It alone is insufficient to support the fixed-order scheme class supremum theorem; the
complete load-bearing conditions of the fixed-order scheme class supremum theorem,
including the fiber-wise volume extremality condition, are stated in Chapter 4. Before SLP
and the fiber-wise volume extremality condition are proved or disproved, the conditional
prefix of the fixed-order scheme class supremum theorem cannot be removed.
At the end of this section, restate: the definitions of 3.1–3.3 and the bookkeeping
linear program are unconditional objects; SLP of 3.4 is a load-bearing conjecture; 3.5
explains the evidential form and boundary of this conjecture.
Certified dimension is
always understood in the lower box dimension convention, and lower box dimension
lower bounds are not conflated with Hausdorff dimension lower bounds.
4
Bookkeeping Extremality, Volume Extremality, and
the Fixed-Order Scheme Class Supremum
4.1
Decomposition of the Load-Bearing Conditions
The fixed-order scheme class supremum theorem is not a conclusion that a single conjec-
ture can support. As stated in Section 3.4, the extremality of the optimal value of the
bookkeeping linear program on lattice-type configurations, namely SLP, covers only the
bookkeeping device layer. The fixed-order scheme class supremum theorem also requires
a fiber-wise volume extremality condition: for every realizable m-th order counting vector
c, and every sufficiently small δ, there exists a legal family F such that c(F) = c and
V (F) ≤C · δ. This condition guarantees that any legal scheme with output e > 3 will
encounter in that fiber a family with volume not exceeding C · δ, while legality requires
V (F) ≥c′ · δ4−e; when 3 < e < 4, δ4−e is larger than δ, and a contradiction arises for
sufficiently small δ. The precise statement of this fiber-wise volume extremality condition
and its relation to SLP are developed in this chapter.
4.2
The Two Load-Bearing Conjectures
The load-bearing conditions of the fixed-order scheme class supremum theorem are di-
vided into two layers. The first layer is lattice extremality at the bookkeeping device
layer. Take the tube axis directions to be a lattice direction set of rational slopes trun-
cated by height, and the tube positions to be integer lattice translations, so that tubes in
the same cluster intersect pairwise transversely, and then truncate by angular separation
into a legal family. Such configurations are called lattice-type configurations.
Lattice extremality conjecture, denoted SLP. There exists a constant C ≥1 such
that the optimal value of the linear program of Section 3.3 is attained on lattice-type
configurations within a factor C: for all sufficiently small δ, the linear program value of
the lattice-type input is not less than ELP/C.
12


<!-- page 13 -->

Here ELP is the optimal value of the bookkeeping linear program; the computation
of the bookkeeping skeleton indicates ELP = 3, in which attainability has already been
proved within the bookkeeping chain, and optimality is registered as debt G-9 (Appendix
G); for the layered statement see Chapter 3, Section 3.3 and Chapter 5, Section 5.3.
The second layer is fiber-wise volume extremality at the volume layer.
For every
fixed order m, for every realizable m-th order counting vector c, there exists a constant
C = C(m, c) ≥1 such that for all sufficiently small δ, there exists a legal family F
satisfying c(F) = c and V (F) ≤C · δ. This conjecture is denoted Svol.
Its status differs from SLP: SLP is an extremality conjecture at the bookkeeping device
layer, while Svol is a fiber-wise extremality conjecture at the volume layer. The latter is
the direct load-bearing condition of the fixed-order scheme class supremum theorem; the
reason is developed in 4.3 and 4.4.
4.3
The Supremum of the Bookkeeping-Accessible Scheme Class
This section gives a layered statement of the weak theorem. The definitions and complete
proof are in Chapter 5, Sections 5.2 and 5.3; this section only states them and registers
the epistemic status of each layer.
Weak theorem (identity version). The certified dimension supremum of the bookkeeping-
accessible fixed-order scheme class is identically equal to the optimal value ELP of the
bookkeeping linear program. This identity does not depend on SLP, does not depend on
Svol, and does not depend on the specific numerical value of ELP.
Proposition 5.3-A (attainability, unconditional). ELP is not less than 3. The hairbrush
argument yields V (δ) ≥c5δ, and each of its steps can be translated into variables and
constraints of the bookkeeping linear program, so the linear program has a feasible scheme
with value not less than 3. For the proof see 5.3.
Proposition 5.3-B (optimality, conditional on G-9). ELP is not greater than 3. This
proposition is equivalent to the existence of a dual feasible certificate for the bookkeeping
linear program, or the existence of an (abstract or real) extremal feasible configuration
satisfying the five types of constraints such that the total credit is capped at order δ. At
present neither is known, and this is registered as debt G-9 (Appendix G). For the proof
and debt registration see 5.3.
Layered reading. From the identity version and Proposition 5.3-A, the certified supre-
mum of the bookkeeping-accessible scheme class is identically equal to ELP and is not less
than 3; this is unconditional content. From Proposition 5.3-B, before G-9 is settled, “the
supremum of the bookkeeping-accessible scheme class equals 3” is a conditional reading;
after G-9 is settled, this reading merges with the identity version, and “the supremum
equals 3” becomes an unconditional theorem.
The two isomorphic gaps must be registered in layers: G-9 lies at the bookkeeping
device layer (dual certificate of the linear program), and Svol lies at the volume layer
(upper bound of the true union volume within realizable fibers). The two cannot replace
each other, nor do they imply each other; for their respective fates see the fate table in
Appendix E.4.
13


<!-- page 14 -->

4.4
The Conditional Strong Theorem for the Fixed-Order Scheme
Class Supremum
Strong theorem. Assume Svol holds. Then for any fixed order m, the certified dimension
supremum em of all legal m-th order schemes equals 3.
Proof. The precise content of Svol is as follows: for every fixed order m, for every
realizable m-th order counting vector c, there exists a constant C = C(m, c) ≥1 such
that for all sufficiently small δ, there exists a legal family F satisfying c(F) = c and
V (F) ≤C · δ.
First prove the upper bound. Suppose some legal m-th order scheme Σ outputs e > 3
at some realizable counting vector c. Let ε = e −3 > 0. By the definition of legality,
for every legal family F in that fiber, V (F) ≥c′ · δ4−e = c′ · δ1−ε, where c′ does not
depend on δ. By Svol, in that fiber there exists a legal family F0 such that V (F0) ≤C · δ,
where C = C(m, c) does not depend on δ. For sufficiently small δ, C · δ < c′ · δ1−ε, a
contradiction. Hence every legal scheme outputs at most 3, so em ≤3.
Now prove the lower bound. The hairbrush argument gives V (δ) ≥c5·δ, corresponding
to certified dimension 3. The hairbrush argument uses only tube-tube intersection counts,
tube-point incidence counts, and first- and second-moment aggregation, which belong to
fixed-order incidence data, so this lower bound can be output by a fixed-order scheme.
There exists a legal scheme outputting 3, so em ≥3.
Combining the two steps, em = 3. QED.
The status of the conditional prefix must be explicitly declared. The entire strength
of the strong theorem is supplied by Svol. If Svol is proved, then the strong theorem
becomes an unconditional theorem, and em = 3 becomes a definitive conclusion.
If
Svol is disproved, then the premise of the strong theorem is empty, and its statement
is true but without content; at that time the identity version of the weak theorem and
Proposition 5.3-A still hold unconditionally, the supremum of the bookkeeping-accessible
scheme class is still identically equal to ELP and not less than 3, Proposition 5.3-B retains
its conditional status, and whether the entire fixed-order scheme class is rigidly pinned
at 3 returns to being an open problem.
4.5
Path Boundaries and Conditional Status
The question of the fixed-order scheme class supremum has two different levels. The
supremum of the bookkeeping-accessible scheme class is determined by the definitions
and computation at the bookkeeping device layer, and its structure is unconditionally
locked by the identity version of the weak theorem. The identity version of the weak
theorem depends only on the definitions at the bookkeeping device layer, and therefore
holds unconditionally; its numerical reading is conditional on debt G-9.
The strong
theorem requires fiber-wise extremality at the volume layer, and therefore is conditional
on Svol. The three cannot be conflated, nor can they replace each other.
Uncut paths still exist. First, statistics that allow the order to grow with log(1/δ).
Second, the two-ends condition. Third, scale induction. Fourth, the polynomial method.
Fifth, convex-set volume estimates. The inputs introduced by historical attempts to go
beyond certified dimension 3 all belong to the above types. The framework of this paper
does not treat these paths; they are not within the fixed-order scheme class.
This chapter thus gives the complete layering of the fixed-order scheme class supre-
mum. The supremum of the bookkeeping-accessible scheme class as a structural object
14


<!-- page 15 -->

is unconditional: it is identically equal to ELP and does not depend on any conjecture;
its numerical reading is conditional on debt G-9. The supremum of the entire fixed-order
scheme class is a conditional object, supported by the fiber-wise volume extremality Svol
at the volume layer. The epistemic statuses of the two layers are different and cannot be
conflated.
5
Supremum of the Fixed-Order Scheme Class: Book-
keeping Accessibility, Volume Extremality Condi-
tions, and Path Boundaries
5.1
Problem and Continuation
This chapter discusses how to determine the certified dimension supremum of the fixed-
order scheme class. Certified dimension follows the lower box dimension convention of
Chapter 2: if for all sufficiently small δ the union volume V (δ) is uniformly not less than
c times δ4−s, then the certified lower box dimension is at least s. In particular, certified
dimension 3 is equivalent to V (δ) not less than c times δ for all sufficiently small δ. This
chapter does not conflate lower box dimension lower bounds with Hausdorff dimension
lower bounds; any judgment involving Hausdorff dimension must have a separate bridging
argument and cannot be directly replaced by a volume lower bound.
Chapter 3 has defined the m-th order incidence data vector, realizable fibers, le-
gal schemes, and the certified dimension supremum em. Chapter 4 has introduced two
load-bearing objects: the lattice extremality conjecture SLP and the fiber-wise volume ex-
tremality conjecture Svol. On this basis, this chapter gives results at three levels. The first
level is an unconditional result: for any fixed-order scheme whose volume certificate can
be decomposed into steps of the Wolff bookkeeping inequality chain, its certified supre-
mum is identically equal to the optimal value ELP of the bookkeeping linear program,
and this identity does not depend on any conjecture. The second level is a conditional
result: the bookkeeping computation indicates ELP = 3, in which attainability is proved
and optimality is registered as debt G-9; before G-9 is settled, “the supremum of the
bookkeeping-accessible scheme class equals 3” is a conditional reading. The third level
is a conditional result: if Svol holds, then the certified dimension supremum em of any
fixed-order legal scheme equals 3. The epistemic statuses of the three results are different
and cannot be conflated.
5.2
Quantifier Structure of Legality and Supremum
To avoid quantifier slippage, first restate the definition of legality used in this chapter.
Let m be a fixed positive integer. Denote by Cm the set of all realizable m-th order
incidence data vectors c. Realizable means there exists at least one legal family F such
that c(F) = c.
If c /∈Cm, then the fiber is empty and does not participate in the
supremum.
15


<!-- page 16 -->

An m-th order scheme Σ is a map from Cm to the real numbers. For c ∈Cm, let
e = Σ(c) be the output at c. Call Σ legal if the following assertion holds: for every
c ∈Cm, for every legal family F, if c(F) = c, then the union volume V (F) satisfies
V (F) ≥c′ · δ4−e
uniformly for all sufficiently small δ. Here c′ is a positive constant allowed to depend on Σ
and c, but not on δ, and not on the specific family F. Here “uniformly for all sufficiently
small δ” means there exists δ0 > 0 such that the inequality holds for all 0 < δ < δ0; δ0
and c′ may depend on Σ and c, but not on F.
The universal quantifier structure of this definition cannot be exchanged. The correct
reading is: first fix a realizable counting vector c, then fix the output e of the scheme at
that c, and then require that every legal family F in that fiber satisfying c(F) = c obey
the same volume lower bound. If legality were weakened to “there exists some family
satisfying the lower bound”, the scheme could select only favorable families and avoid
difficult ones, and the universal requirement within the fiber would fail.
The certified dimension supremum em is defined as the supremum of the outputs of
all legal m-th order schemes at realizable counting vectors:
em = sup{Σ(c) : c ∈Cm, Σ is a legal m-th order scheme}.
The supremum is taken only over realizable fibers.
Empty fibers do not participate;
otherwise a scheme could assign arbitrary values on empty fibers, and the supremum
would lose meaning. If e > 4, then 4 −e < 0, and δ4−e diverges as δ →0, while the
union volume is bounded, so a legal scheme cannot output a real number greater than 4.
If e > 3 and e < 4, then 4 −e lies between 0 and 1, and δ4−e is larger than δ, so legality
requires a volume lower bound stronger than certified dimension 3. Therefore, if em = 3,
its meaning is that no legal fixed-order scheme can uniformly certify lower box dimension
greater than 3 in every realizable fiber.
5.3
Supremum of the Bookkeeping-Accessible Scheme Class:
Identity, Attainability, and Optimality
Define the bookkeeping-accessible scheme class as follows. A fixed-order scheme is called
bookkeeping-accessible if its volume certificate can be decomposed into steps of the Wolff
axiom bookkeeping inequality chain.
Specifically, for the output e of the scheme at
any counting vector, the proof of the volume lower bound on which its legality depends
can be translated step by step into variables and constraints of the bookkeeping linear
program of Chapter 3: single-tube volume constraints, point-multiplicity constraints,
Szemer´edi–Trotter type incidence inequality constraints, union subadditivity constraints,
and multiplicity spectrum consistency constraints. This decomposition is finite-step, and
each step corresponds to a bookkeeping inequality within the Wolff axioms.
Weak theorem (identity version). The certified dimension supremum of the bookkeeping-
accessible fixed-order scheme class is identically equal to ELP.
Proof. Upper bound part: let Σ be a bookkeeping-accessible m-th order scheme with
output e. By definition, the volume certificate of Σ can be decomposed into finitely many
steps of the bookkeeping inequality chain, i.e. the certification of e corresponds to a feasi-
ble value of the bookkeeping linear program, so e does not exceed the optimal value ELP
16


<!-- page 17 -->

of that linear program. This step uses a structural fact from the translation in Section 3.3:
any certificate decomposable into steps of the bookkeeping inequality chain has its credit
allocation automatically satisfying the five types of constraints, and therefore gives a fea-
sible value of the linear program; this correspondence is a definition-level correspondence
and does not depend on any numerical computation. Lower bound part: the optimal
value of the bookkeeping linear program is by definition the supremum of its feasible val-
ues, and each feasible value corresponds to a certificate that can be translated back into
a bookkeeping-accessible scheme, so the supremum of the bookkeeping-accessible scheme
class is not less than ELP. Combining with the upper bound part, the identity holds.
QED.
This identity version of the weak theorem holds unconditionally. It does not depend
on SLP, does not depend on Svol, and does not depend on the specific numerical value of
ELP. It separates the structural fact “the ceiling of the bookkeeping-accessible scheme
class is exactly the optimal value of the bookkeeping linear program” from any numerical
computation.
Proposition 5.3-A (attainability, unconditional). ELP is not less than 3.
Proof. The hairbrush argument gives V ≥c5δ, corresponding to certified dimension
3, and each step of this argument can be translated into variables and constraints of the
bookkeeping linear program (Chapter 3). Hence the linear program has a feasible scheme
with value not less than 3, i.e. ELP ≥3. QED.
Proposition 5.3-B (optimality, conditional on G-9). ELP is not greater than 3.
This proposition is equivalent to the dual optimal value of the bookkeeping linear
program not exceeding 3, i.e. the existence of a dual feasible certificate, or the existence
of an (abstract or real) configuration satisfying the five types of constraints such that its
total credit is capped at order δ. At present no such dual feasible certificate or extremal
configuration is known, and this is registered as debt G-9. Before G-9 is settled, this
proposition is registered as conditional; after G-9 is settled, this proposition merges with
Proposition 5.3-A, and “ELP = 3” becomes an unconditional theorem.
Combined reading. From the identity version of the weak theorem and Proposition
5.3-A, the certified supremum of the bookkeeping-accessible fixed-order scheme class is
not less than 3 and is identically equal to ELP; from Proposition 5.3-B, before G-9 is
settled, “this supremum equals 3” is a conditional reading. The load-bearing point of
this conditional reading is not the translation of the bookkeeping chain (the identity part
has already been unconditionally established), but the optimality certificate of ELP, a
computational debt.
5.4
Conditional Strong Theorem for the Fixed-Order Scheme
Class Supremum
Strong theorem. Assume Svol holds. Then for any fixed order m, the certified dimension
supremum em of all legal m-th order schemes equals 3.
First restate the precise content of Svol. For every fixed order m, for every realizable
m-th order incidence data vector c, there exists a constant C = C(m, c) ≥1 such that
for all sufficiently small δ, there exists a legal family F satisfying two conditions: first,
c(F) = c; second, V (F) ≤C · δ. The constant C is allowed to depend on m and c, but
not on δ, and not on the choice of F. Since the Wolff argument in four dimensions gives
a union volume lower bound V (F) ≥c0 · δ for all legal families, where c0 is a positive
17


<!-- page 18 -->

constant independent of δ, Svol essentially asserts that within that fiber there exists a
legal family whose union volume is of the same order as δ.
The proof of the strong theorem is divided into upper and lower bounds.
Upper bound part. Suppose for contradiction that there exists a fixed order m, a
legal m-th order scheme Σ, and a realizable counting vector c, such that the output e of
Σ at c is greater than 3. Let ε = e −3 > 0. By the legality of Σ, for every legal family
F satisfying c(F) = c, the union volume satisfies
V (F) ≥c′ · δ4−e = c′ · δ1−ε
uniformly for all sufficiently small δ. Here c′ is allowed to depend on Σ and c, but not on
δ, and not on F.
By Svol, for the same realizable counting vector c, there exists a constant C =
C(m, c) ≥1 such that for all sufficiently small δ, there exists a legal family F0 satis-
fying c(F0) = c, and
V (F0) ≤C · δ.
Substituting F0 into the legality requirement gives
C · δ ≥c′ · δ1−ε.
Dividing both sides by c′ · δ, we obtain
C/c′ ≥δ−ε.
As δ →0, δ−ε →+∞. Therefore there exists sufficiently small δ such that the inequality
reverses, i.e.
C/c′ < δ−ε.
This contradicts the legality requirement. Hence there is no legal m-th order scheme with
output e > 3. Therefore em ≤3.
Lower bound part.
The hairbrush argument gives a union volume lower bound
V ≥c5 · δ for all legal families, corresponding to certified dimension 3.
This lower
bound can be output by a fixed-order scheme, because the hairbrush argument uses only
tube-tube intersection counts, tube-point incidence counts, and first- and second-moment
aggregation of these counts, which belong to fixed-order incidence data. Therefore there
exists a legal m-th order scheme outputting 3. Hence em ≥3.
Combining the upper and lower bounds, we obtain em = 3. QED.
In this proof, the lemma that the continuous image of a compact set is bounded is
used only to confirm that the scheme output e is a well-defined bounded real number. It
does not participate in the contradiction derivation from Svol to e ≤3. The contradiction
derivation is completed entirely by the universal quantifier of the legality definition and
the fiber-wise existential quantifier of Svol. Boundedness only says that e is a real number,
not whether e can be greater than 3; legality is what restricts whether e can be compatible
with the volume lower bounds of all families in the fiber.
The status of the conditional prefix must be explicitly declared. The entire strength
of the strong theorem is supplied by Svol. If Svol is proved, then the strong theorem
becomes an unconditional theorem, and em = 3 becomes a definitive conclusion.
If
Svol is disproved, then the premise of the strong theorem is empty, and its statement
is true but without content; at that time the weak theorem still holds unconditionally,
the supremum of the bookkeeping-accessible scheme class still equals 3, but whether the
entire fixed-order scheme class is rigidly pinned at 3 returns to being an open problem.
18


<!-- page 19 -->

5.5
Quantifiers, Fibers, and the Distinction Between the Two
Types of Extremality
In the proof structure of this chapter, three types of objects must be strictly distinguished.
The first type is the optimal value ELP of the bookkeeping linear program. It is a
quantity at the bookkeeping object layer, describing the supremum of lower box dimen-
sion certifiable within the Wolff axioms through the bookkeeping inequality chain. The
computation of the bookkeeping skeleton gives ELP = 3. The weak theorem shows that
the bookkeeping-accessible scheme class cannot exceed this value.
The second type is the lattice extremality conjecture SLP. It asserts that the optimal
value of the bookkeeping linear program is attained on lattice-type configurations within
a constant factor. SLP is extremality at the bookkeeping device layer, not extremality of
the true union volume within every realizable fiber. Even if SLP holds, and even if all
inequalities of the bookkeeping chain are simultaneously tight on lattice-type inputs, one
can only conclude that the bookkeeping chain cannot certify an exponent greater than 3
on lattice-type inputs. It cannot conclude that any fixed-order scheme cannot certify an
exponent greater than 3 in any realizable fiber.
The third type is the fiber-wise volume extremality conjecture Svol. It asserts that
within every realizable m-th order counting-vector fiber there exists a legal family whose
union volume does not exceed C·δ. Svol is extremality at the volume layer, acting directly
on the universal legality requirement of the strong theorem. Without Svol, a scheme might
output greater than 3 on another counting-vector fiber, while the true union volumes of
all families in that fiber are far larger than δ, and then the legality requirement might
be satisfied.
Single-family extremality cannot kill such a scheme; only the fiber-wise
condition can cover all families in that fiber.
Therefore, SLP and Svol cannot replace each other. The weak theorem does not depend
on either. The strong theorem depends only on Svol. The fiber-wise statement of Svol is
indispensable; the single-family version is insufficient to support the universal conclusion
of the fixed-order scheme class supremum.
5.6
Cut and Uncut Paths
Under the premise that Svol holds, what the strong theorem cuts off is refinement within
the fixed-order scheme class. Refining second-order statistics to fourth order, or fourth
order to m-th order, does not change the supremum. As long as the scheme is still a fixed
map on fixed-order incidence data, and within every realizable fiber there exists a legal
family with volume not exceeding C · δ, then a scheme outputting greater than 3 must
contradict the volume lower bound requirement of some family in that fiber.
The paths not cut off by the strong theorem are equally clear. The following tools all
introduce independent inputs beyond fixed-order incidence data.
First, statistics in which the order grows with log(1/δ). In this case the scheme class
no longer has fixed m, m varies with scale, the dimension of the incidence data vector
grows with δ, and the compactness and finite-dimensional map structure of the fixed-order
scheme class no longer apply.
Second, the two-ends condition, which imposes tail constraints on the directional
measure. The two-ends condition is not an aggregation of finite-order incidence counts,
but an additional restriction on the directional distribution, belonging to inputs beyond
fixed-order incidence data.
19


<!-- page 20 -->

Third, scale induction. Scale induction transfers information between different scales,
and its induction step depends on cross-scale structural relations, which cannot be trans-
lated into a fixed map on a single fixed-order counting vector.
Fourth, the polynomial method. The polynomial method replaces incidence counts by
algebraic independence or algebraic partitioning; its input is not finite-order tube-tube
and tube-point counts, but algebraic objects.
Fifth, convex-set volume estimates. Such methods center on continuous geometric
estimates and multi-layer induction, not optimization of fixed-order incidence counts.
The historical attempts to go beyond certified dimension 3 introduced inputs all be-
longing to the above types. The weak theorem confirms this historical consistency at the
intra-class level: schemes remaining within the bookkeeping chain cannot go beyond 3.
The strong theorem further shows that even if one opens up to arbitrary fixed-order func-
tions, as long as within every realizable counting-vector fiber there exists a legal family
with volume not exceeding C · δ, the supremum of the fixed-order scheme class is still
pinned at 3.
5.7
Conditional Prefixes and Epistemic Status
The three results of this chapter have different epistemic statuses.
The identity version of the weak theorem is an unconditional result. It depends only
on the definition of the bookkeeping linear program, not on any conjecture, and not on the
specific numerical value of ELP. Proposition 5.3-A (ELP ≥3) is likewise unconditional.
Proposition 5.3-B (ELP ≤3) is conditional on debt G-9: the settlement path of this
debt is a single dual feasible certificate, or an extremal feasible configuration satisfying
the five types of constraints; if completed, “the supremum of the bookkeeping-accessible
scheme class equals 3” becomes an unconditional theorem. The settlement of this debt
is computation rather than rhetoric: it cannot be filled by adding intermediate lemmas,
but only by the certificate or the configuration itself.
The strong theorem is a conditional result. Its entire strength is supplied by Svol.
Before Svol is proved or disproved, the conclusion of the strong theorem is valid only
under the premise that Svol holds.
Svol itself is an independent epistemic object.
It
implies the sharpness of the Wolff lower bound on the corresponding subclass: if within
some fiber there exists a legal family with V ≤Cδ, while every legal family satisfies
V ≥c0δ, then the volume order within that fiber is pinned at δ.
It must again be distinguished that the two isomorphic gaps are different: G-9 lies
at the bookkeeping device layer (dual certificate of the linear program), while Svol lies at
the volume layer (upper bound of the true union volume within realizable fibers). The
two cannot replace each other, nor do they imply each other: even if the lattice tightness
of the bookkeeping chain holds completely (SLP proved), it does not imply G-9 is settled;
even if G-9 is settled, it does not imply Svol holds. The fate table in Appendix E registers
the two separately.
The relation between Svol and the four-dimensional Kakeya conjecture must be stated
cautiously. Svol only asserts that the union volume of the tube family is of order δ at scale
δ, corresponding to a lower box dimension lower bound of 3 in the certified dimension
convention. A lower box dimension lower bound does not control the Hausdorff dimension
upper bound. The four-dimensional Kakeya conjecture requires the Hausdorff dimension
of the relevant set to equal 4, while Svol neither directly gives Hausdorff dimension equal to
20


<!-- page 21 -->

4, nor directly disproves it. If the limit set of the family constructed by Svol has Hausdorff
dimension less than 4, then it contradicts the four-dimensional Kakeya conjecture; if the
Hausdorff dimension of its limit set is still 4, then the two are compatible. At present
there is no known construction achieving the fiber-level V of the same order as δ required
by Svol, nor any known result excluding its existence.
5.8
Boundaries and Risks
First, the certified dimension in this chapter is always understood in the lower box dimen-
sion convention. If a Hausdorff dimension conclusion is needed later, one must supply a
bridge from the union volume lower bound to the Hausdorff lower bound, for example
constructing a measure with sufficient regularity and verifying the energy integral con-
dition. This bridge is not part of this chapter, and cannot be directly replaced by the
volume lower bound of this chapter.
Second, the numerical reading of the weak theorem is conditional on G-9, and the
strong theorem is conditional on Svol; the two conditional prefixes each have their own
layer, cannot substitute for each other, and cannot be removed before the corresponding
settlement or proof.
Third, the division of labor among SLP, G-9, and Svol cannot be confused. SLP is
a lattice extremality conjecture at the bookkeeping device layer, and does not by itself
support the fixed-order scheme class supremum. G-9 is a debt for the optimality certificate
at the bookkeeping device layer; settling it makes the numerical reading of the weak
theorem unconditional. Svol is a fiber-wise extremality conjecture at the volume layer,
and is the load-bearing condition of the strong theorem. The establishment, settlement,
or disproof of any one of the three changes only the epistemic status of its corresponding
layer, and does not automatically change the other layers.
Fourth, the lemma that the continuous image of a compact set is bounded plays only
a well-definedness remark in this chapter, and does not carry the certified upper bound.
The scheme output e is a bounded real number, which is a different question from whether
the scheme can legally output greater than 3. The certified upper bound in this chapter is
determined jointly by the legality definition, the fiber-wise condition of Svol, the optimal
value of the bookkeeping linear program, and its debt status.
6
Explicit Model of the Gap Constant
6.1
Form and Positioning of the Problem
This chapter discusses an in-model problem: whether the 1.0-dimensional difference be-
tween certified dimension 3 and the conjectured value 4, on the accessible part of the
fixed-order combinatorial descriptor side, can be given an order-of-magnitude anchor un-
der explicit assumptions. This model does not prove any case of the Kakeya conjecture,
does not replace the load-bearing status of the fiber-wise volume extremality condition
of Chapter 4, and does not change the conditional structure of the fixed-order scheme
class supremum theorem of Chapter 5. The certified dimension in this chapter follows
21


<!-- page 22 -->

the lower box dimension convention of Chapter 2: if the union volume V is uniformly not
less than c times δ4−s for all sufficiently small δ, then the certified lower box dimension
is at least s; in particular, certified dimension 3 is equivalent to V not less than c times
δ for all sufficiently small δ. This chapter does not conflate lower box dimension lower
bounds with Hausdorff dimension lower bounds.
The function of the model output is to provide an order-of-magnitude anchor on the
combinatorial side for a dimension difference.
The output is a conditional numerical
value: it is valid only when three explicit assumptions hold simultaneously. The three
assumptions concern channel structure, noise structure, and loss structure. All assump-
tions are public, and sensitivity is given together with the conclusion.
The model is
internally consistent, but does not correspond to any published literature constant, nor
does it constitute a precise description of any concrete combinatorial process.
6.2
The Three Assumptions
Assumption 1, channel structure. The fourth-order combinatorial descriptor can read
exactly ten effective independent statistics at each dyadic scale. These ten channels are:
second-order tube-pair intersection count, third-order common-point count, fourth-order
incidence count, hairbrush multiplicity, bush multiplicity, branch count of the planar
trichotomy, first moment of the directional multiplicity spectrum, second moment of the
directional multiplicity spectrum, inclusion-exclusion residual of the union volume, and
maximum multiplicity at a single point. This enumeration is an operational instance
of the incidence data list of Chapter 3 under fourth-order truncation.
Each channel
belongs to fixed-order incidence data. The independence of the ten channels is a setting
in this model, not a theorem derived from the literature. The reader may check item by
item whether each channel belongs to fixed-order incidence data, and whether there is
an obvious functional dependence among the channels. If future work gives an eleventh
independent channel, or proves that two of the channels are not independent, then the
channel number of this model should be adjusted accordingly.
Assumption 2, noise structure.
Each channel contributes independent logarithmic
noise of order one bit at each dyadic scale. Cross-scale accumulation makes the total
logarithmic noise grow as the square root of the number of scales. Let L be the number
of dyadic scales. Under this setting, the signal accumulates linearly with the number of
scales, and the noise accumulates as the square root of the number of scales. Therefore,
to distinguish certified dimension 3 from 3 + ε, one needs ε times L to exceed the total
noise. This noise model is an in-model setting, not a precise description of any concrete
combinatorial process. It is only used to illustrate: when the signal share per channel
per scale is fixed, distinguishing a fixed positive increment requires accumulating signal
over sufficiently many scales.
Assumption 3, loss structure. Let the net retention rate per dimension step r be an
in-model variable. The joint trade-off between the two-ends condition and the hairbrush
is set in the model as the self-consistent equation:
r2 −4r + 2 = 0.
This equation has two real roots: 2 −
√
2 ≈0.585786, and 2 +
√
2 ≈3.414214. The
physical range of the net retention rate is taken from 0 to 1. Within this range the only
feasible root is
r = 2 −
√
2 ≈0.585786.
22


<!-- page 23 -->

Take this value as the loss constant. It must be explicitly declared: this equation is a
model setting, not a theorem derived from the literature, nor a fitted value. Its setting
nature is backstopped by the sensitivity analysis in Section 6.4. If future work gives a
different self-consistent equation, then the loss constant should be updated accordingly,
and the recomputed value in Section 6.3 should also change accordingly. The reason for
choosing this equation is only that it gives a unique positive root in the range 0 to 1, and
that this root is a quadratic irrational, convenient for arithmetic checking.
6.3
Recomputation
Certified dimension 3 + ε requires the signal ε times the number of scales to exceed the
total noise. The loss is apportioned over ten independent channels. The available signal
share of a single channel at each dyadic scale is the loss constant divided by the number of
channels. Taking the loss constant 2 −
√
2 from Assumption 3, approximately 0.585786,
and dividing by the channel number 10 from Assumption 1, we obtain
0.585786/10 = 0.0585786.
Take approximately 0.0586, denoted ε∗. This numerical value is a model output and
does not correspond to any published literature constant. The arithmetic steps of the
recomputation are: first take the loss constant 2−
√
2 from Assumption 3, then divide by
the channel number 10 from Assumption 1, obtaining ε∗= 0.058579. This step involves
only arithmetic, and no additional fitting.
It must be emphasized that ε∗is the signal share per channel per dyadic scale, not
the total certified dimension increment. It is the model value of the gap constant only
when Assumptions 1–3 hold simultaneously. If Assumption 1 or Assumption 3 changes,
ε∗changes accordingly as in Section 6.4. The model meaning of this numerical value is:
under the setting of ten independent channels, one bit of logarithmic noise per channel
per scale, and loss constant 2 −
√
2, to cross the difference between certified dimension
3 and 3 + ε, each channel per scale needs at least about 0.0586 of signal share. It is not
a measurement of a real combinatorial process, nor a constant extracted from literature
data.
6.4
Sensitivity
The recomputed value is sensitive to Assumption 1. If future work gives an eleventh
independent channel, the denominator becomes 11, and the recomputed value is
0.585786/11 ≈0.053253.
A twelfth channel gives
0.585786/12 ≈0.048816.
For other channel numbers, the recomputed values are: 8 channels about 0.073223, 9
channels about 0.065087, 13 channels about 0.045061, 14 channels about 0.041842. The
recomputed value is simply inversely proportional to the channel number.
A positive or negative ten percent perturbation of the loss constant gives a corre-
sponding interval for ε∗. Ten percent below the base value 0.585786 is 0.527207, divided
23


<!-- page 24 -->

by 10 gives 0.052721; ten percent above is 0.644365, divided by 10 gives 0.064437. There-
fore, with the channel number fixed at 10, a positive or negative ten percent perturbation
of the loss constant places ε∗between approximately 0.0527 and 0.0644. A positive or
negative twenty percent perturbation gives approximately 0.046863 and 0.070294.
The noise exponent sensitivity affects only the crossover scale number, not the per-
scale signal share. Let the model equation be signal ε times L versus noise σ times Lγ,
where L is the number of dyadic scales. The crossover scale number L∗satisfies
L∗=
(︂σ
ε∗
)︂1/(1−γ)
.
Taking σ = 1, γ = 0.4, 0.5, 0.6, L∗is approximately 113, 291, 1200, respectively. Reading:
ε∗is inversely proportional to the channel number, linear in the loss constant, and the
noise exponent only affects the scale budget under which this value takes effect. The
conditionality of the model’s claim lies precisely here: the value of ε∗is locked by As-
sumption 1 and Assumption 3, and γ only determines the scale budget under which this
value takes effect.
Model applicability declaration: γ < 1. As γ tends to 1−, 1/(1 −γ) tends to infinity,
and the crossover scale number L∗diverges; when γ equals or exceeds 1, signal accumu-
lation no longer exceeds noise accumulation, and the scale-budget reading of the model
fails. All sensitivity readings of this model take γ < 1 as their range of applicability.
6.5
Status Declaration of the Model Output
0.0586 is the output of three explicit assumptions. The channel enumeration of Assump-
tion 1 is an operational definition; the noise structure of Assumption 2 is a model setting;
the trade-off equation of Assumption 3 is an in-model self-consistent setting, and its
smaller positive root is taken as the loss constant. This numerical value does not corre-
spond to any published literature constant. There is no accepted definition of the gap
constant in the literature; its function is to provide an order-of-magnitude anchor for the
accessible part of the one-dimensional difference on the combinatorial side.
The model is internally consistent, all assumptions are public, and sensitivity is given
together with the conclusion. This numerical value does not constitute a proof of the
fixed-order scheme class supremum theorem, nor does it affect the conditional status
of the volume extremality condition.
It does not change the epistemic status of the
bookkeeping layer, the machine-check layer, or the information kernel axiom specification.
If a Hausdorff dimension conclusion is needed later, a bridge from the union volume lower
bound to the Hausdorff lower bound must be supplied separately, and cannot be directly
replaced by the model output of this chapter.
6.6
Model Boundaries and Risks
First, the channel independence of Assumption 1 is a model setting. If there are unreg-
istered strong correlations among the ten channels, then the loss cannot be apportioned
over ten independent channels, and the inverse proportionality formula for ε∗fails. In
that case one must first give the channel correlation structure, and then re-apportion the
loss.
24


<!-- page 25 -->

Second, the noise structure of Assumption 2 is a model setting. If the noise does
not accumulate independently across scales, but has long-range correlation or a non-
logarithmic form, then the square-root growth of total noise should be replaced by the
corresponding scaling law, and the relation between ε∗and L∗must also be rewritten.
Third, the trade-off equation of Assumption 3 is a model setting, not a theorem
derived from the literature. The choice of its root depends on the physical range 0 to 1
of the net retention rate. If future work gives a different self-consistent equation, or gives
an independent derivation of the loss constant, then the recomputed value in this section
should be updated with the new loss constant.
Fourth, the model output is sensitive to the channel number and the loss constant.
When the channel number changes from 10 to 11, ε∗drops from about 0.0586 to about
0.0533; a positive or negative ten percent perturbation of the loss constant places ε∗
between approximately 0.0527 and 0.0644. Therefore, this numerical value only carries
the function of an order-of-magnitude anchor, not that of an exact constant.
Fifth, this chapter does not involve public benchmark datasets. The numerical value
comes from arithmetic derivation under explicit assumptions, and the verification method
is manual checking or pure arithmetic recomputation in a standard numerical environ-
ment. The protocol is: take the loss constant 2 −
√
2, divide by the channel number, and
obtain ε∗; change the channel number or the loss constant, and recompute by the same
arithmetic steps. This protocol does not depend on random sampling, nor on external
data sources.
Sixth, this chapter does not provide a proof of Svol or SLP, nor a proof or disproof
of the Kakeya conjecture. The model output is valid only when Assumptions 1–3 hold.
Before Assumptions 1–3 receive independent support, 0.0586 is used only as an in-model
order-of-magnitude anchor, does not enter the proof chain of the fixed-order scheme class
supremum theorem, and does not change the status of any conditional prefix.
7
Machine-Check Evidence and Readings
7.1
Grid Tightness of the Incidence Inequality
Take an n × n integer grid, where the point set P contains n2 points and the line set L
consists of 2n coordinate lines. The exact incidence number on this grid, i.e. the total
number of point-line incidences, is I = 2n2. The Szemer´edi–Trotter type main term is
P 2/3L2/3. Substituting P = n2, L = 2n, the main term equals n4/3(2n)2/3 = 22/3n2.
Therefore the ratio of I to the main term equals 2n2/(22/3n2) = 21/3 ≈1.2599.
For n = 10, 20, 40, 80, 160, this ratio is always the cube root of 2. This shows that a
single incidence inequality is tight to a constant factor on integer grids. The applicability
boundary of this reading must be clear: it covers only the simplest form of the Szemer´edi–
Trotter type incidence inequality on lattice-type inputs, and does not cover the joint
constraints of hairbrush, bush, and multiplicity compression in the bookkeeping linear
program. Therefore, this evidence supports that the incidence inequality segment of SLP
has constant tightness on lattice-type inputs, but does not constitute a complete proof of
SLP. It also does not involve Svol, because Svol asserts an upper bound of the true union
25


<!-- page 26 -->

volume within realizable counting-vector fibers, not the tightness of one inequality in the
bookkeeping linear program.
7.2
Finite-Order Statistics of the Random End and the Arith-
metic End
This machine check is a parameterized simulation and does not depend on public bench-
mark datasets. The parameter setting is as follows: directional separation scale δ = 0.35,
and each of the two families takes 100 directions. The random end greedily uniformly
samples on the unit sphere S3, accepting candidate directions in order under the con-
dition that the angular distance from all already accepted directions is at least δ; the
random seed is 20261004. The arithmetic end takes integer quaternion directions with
norm not exceeding 30, restricted to hemisphere representatives, arranged in increasing
norm order, shuffled within the same norm class by a shuffle seed, and then accepted in
order by the same greedy δ-separation rule as the random end, taking the first 100. The
arithmetic end is stable under three independent shuffle seeds: the count of near-angle
pairs ranges from 567 to 570, and the third-order statistic ranges from 29315 to 29446.
The second-order statistic uses 2δ = 0.70 as the near-angle threshold, counting un-
ordered near-angle pairs. The random end has 288 near-angle pairs, and the arithmetic
end has 567, with ratio about 1.97. The two families are distinguishable in the second-
order statistic.
The third-order statistic uses the square root of the determinant of the Gram matrix of
three directions as the near-coplanarity criterion; those with criterion value not exceeding
the threshold are counted. Four thresholds are taken: the first is the fourth power of 2δ,
equal to 0.2401; the second is the sixth power of 2δ, approximately 0.117649; the third is
one quarter of the first, approximately 0.060025; the fourth is one sixteenth of the first,
approximately 0.015006. Under the four thresholds, the counts of the random end and
the arithmetic end are respectively: 58580 versus 57826, ratio about 1.013; 29276 versus
29315, ratio about 0.999; 7147 versus 5155, ratio about 1.386; 1757 versus 1154, ratio
about 1.523. Under the wide threshold the two families are indistinguishable; under the
strict threshold the two families are distinguishable, and the direction is opposite to the
naive expectation: the arithmetic end has fewer near-coplanar triples.
7.3
Accurate Reading of the Evidence
Distinguishability is a joint function of the statistic and the threshold; there is no universal
proposition that the m-th order statistic is blind. This machine check gives readings in
two directions simultaneously. First, the indistinguishability of the third-order statistic
under the wide threshold, ratio about 1.01, supports the existence of a resolution limit
in the corresponding frequency band. Second, the distinguishability of the second-order
statistic, ratio about 1.97, and the distinguishability of the third-order statistic under the
strict threshold, remind that any capability supremum proposition must explicitly open
the domain of the scheme class, and cannot appeal to the general indistinguishability of
low-order statistics.
Reading status declaration. The executable specification of Machine Check 3—the
pseudo-random number generator and its version, the complete generation rules of the
26


<!-- page 27 -->

arithmetic-end candidate pool, and the precise form of the third-order criterion implementation—
has not yet been publicly released in executable form; Appendix D contains a protocol-
level description. Before this specification is public and Machine Check 3 is rerun ac-
cording to Appendix D, the readings of this section are downgraded to phenomenological
indications: they indicate the form in which distinguishability varies with threshold, but
do not enter any theorem proof chain, do not support or disprove any part of SLP or Svol,
and do not serve as structural evidence beyond the motivation of the information kernel.
This specification debt is registered as G-10 (Appendix G). The table values of Machine
Check 3 are retained as evidence registration, and their function is not changed by the
downgrade: recording the phenomenological form presented in finite-scale simulations.
The proof of SLP cannot be replaced by machine checks. Machine Check 2 supports
the simplest tightness form of the incidence inequality segment of SLP on lattice-type
inputs; Machine Check 3 does not directly support or disprove SLP, nor does it directly
support or disprove Svol. The function of Machine Check 3 is to indicate the form of
evidence and the location of difficulty: the distinguishability of fixed-order statistics varies
with threshold, showing that information is distributed in different frequency bands, with
some bands below the resolution ability of fixed-order statistics, while some bands remain
distinguishable. This reading is compatible with the motivation of the information kernel
framework, but does not constitute a proof of the existence of the information kernel.
7.4
Boundaries and Risks
Machine Check 3 is limited by the inspection scale: 100 directions, a single δ level, and
four criterion families. Its readings are evidence, not proof. The arithmetic end takes
integer quaternions with norm not exceeding 30, whose normalized distribution on S3
is not uniform; there is measure concentration for low-height rational slope directions.
This non-uniformity is a constructive artifact, not sampling error. Its influence is already
partly visible: under the strict threshold, the arithmetic end has fewer near-coplanar
triples than the random end, consistent with the naive expectation that lattice directions
are more regular and less near-coplanar. This machine check does not correct this bias,
because the function of Machine Check 3 is to indicate the threshold-dependent form of
distinguishability, not to give a distribution representative of the arithmetic end. Any use
that extrapolates the arithmetic-end readings to general lattice-family conclusions must
first perform bias correction.
The statistical equivalence criterion is as follows: for the arithmetic end under three
shuffle seeds, the deviation of each count from its median does not exceed 0.5%; for the
random end when the seed is changed but the distribution and acceptance rule are not
changed, the expected readings of the second- and third-order statistics fall within a
±2% band centered on this table. A reproduction that does not satisfy this criterion is
regarded as a protocol not reproduced, rather than the reading being disproved. This
criterion is used for protocol reproduction, not for proving mathematical propositions.
The machine-check layer is independent of the bookkeeping layer, the model layer, and
the information kernel axiom specification. Neither Machine Check 2 nor Machine Check
3 replaces the proof of SLP or Svol, nor do they change the status of the conditional prefixes
in Chapter 5. Machine-check evidence only carries the function of evidence registration:
recording which structures exhibit constant tightness in finite-scale simulations, which
distinguishabilities depend on the statistic and the threshold, and which deviations are
27


<!-- page 28 -->

constructive artifacts. Certified dimension in this chapter is always understood in the
lower box dimension convention; machine-check readings do not directly give Hausdorff
dimension conclusions, nor do they directly disprove or prove the four-dimensional Kakeya
conjecture.
8
Information Kernel: A Conservative Channel for
Crossing the Gap
8.1
Positioning and Axioms
The information of the gap is not necessarily annihilated in a zero-factor manner, but
may lie below the resolution threshold of some fixed-order statistics. Machine Check 3
gives a mixed form: the third-order statistic is indistinguishable under the wide threshold,
while the second-order statistic and the third-order statistic under the strict threshold
are distinguishable. This reading shows that distinguishability is a joint function of the
statistic and the threshold, that information is distributed in different frequency bands,
with some bands below the resolution ability of fixed-order statistics and some bands still
distinguishable. Crossing the gap therefore need not first introduce external tools, but
can construct within the combinatorial framework a conservative information channel,
called the information kernel.
The information kernel belongs to independent inputs beyond fixed-order incidence
data, and is not within the fixed-order scheme class of Chapter 5. The strong theorem
of Chapter 5 is conditional on the fiber-wise volume extremality condition Svol, and cuts
off refinement within the fixed-order scheme class. If the information kernel produces a
positive shift, its action occurs outside the fixed-order scheme class, and therefore does
not contradict the strong theorem.
The information kernel also does not change the
conditional prefixes of SLP or Svol.
Let the coarse-graining map P from the fine network to the coarse network be surjec-
tive and weight-preserving. The information kernel is a map K from the coarse network
to the fine network satisfying three axioms.
K1, weight conservation. The composition of P and K is the identity, and K does not
create weight out of nothing. That is, K is a weight-conserving right inverse of P. This
axiom guarantees that the kernel does not introduce external weight when transferring
information between coarsening and refinement.
K2, entropy lower bound. S(K(σ)) ≥S(σ) −ηC(K), where S is the information
measure, C(K) is the computational complexity of the kernel, and η is the efficiency
parameter. The operation of the kernel itself is constrained by the conservation inequality,
and violators are automatically excluded. This axiom guarantees that the kernel is not a
full inverse, but a conservative patch with information loss.
K3, finite support.
The support size of K does not exceed κ times the number
of coarse-layer nodes times the logarithm of the number of fine-layer nodes, and the
computation of K is completed in polynomial time in the fine-layer size. Here κ is a
finite support constant. The kernel is not a full inverse, but a localized conservative
patch. This axiom guarantees that the kernel is computationally tractable and does not
28


<!-- page 29 -->

rely on global exponential search.
The above three axioms are framework-level specifications, not theorems derived from
the literature. Their role is to define what kind of conservative channel is in principle
sufficient to cross the gap. The information kernel does not claim to exhaust all out-of-
class inputs, but gives a statable and checkable channel type.
8.2
Existence and Crossing Criterion
Existence proposition. Suppose the spectral gap of the coarse-graining output is positive,
i.e. the pseudo-gap case: the smallest positive eigenvalue remains positive but below the
resolution threshold. Then there exists a kernel K satisfying K1–K3.
Proof sketch. The surjectivity of P gives a nonempty preimage set. The positivity of
the spectral gap guarantees the existence of a nontrivial harmonic representative in the
residual space, which can serve as a compensation term. The choice of weight-minimizing
support gives K1 and K3. The convexity of entropy gives K2. This existence is currently
only a proof sketch; the complete compactness plus variational argument has not been
completed. This debt must be explicitly registered: the complete proof of the existence
proposition is not within the scope of this chapter; this chapter only gives the framework
specification and the direction of proof.
Boundary case declaration. If P is bijective, then K equal to the inverse of P triv-
ially satisfies K1–K3, and the existence proposition is vacuously true in the degenerate
case, with the framework providing no nontrivial information. The nontriviality of this
framework depends on P being a true coarse-graining that is not bijective; the default
range of applicability of the existence proposition and the crossing criterion takes true
coarse-graining as a premise.
Crossing criterion (necessary direction). A necessary condition for the gap to be cross-
able is: the amount of information extracted by the kernel from second-order homology
data is strictly greater than 0.0586 times the number of scales plus η times the complexity
of the kernel.
The necessary direction is directly given by the conservation inequality. If the inequal-
ity does not hold, any computation based on this kernel cannot distinguish dimension
3.0 from 3.0 + ε. This direction is a strictly conditional conclusion: under the premise
that K1–K3 hold and the spectral gap translation is valid, the conservation inequality
limits the amount of information extractable by the kernel, and below the threshold no
distinguishable certified gain can be produced.
Crossing criterion (sufficient direction, framework-level statement).
Injecting the
residual information extracted by the kernel into low-order statistics, the certified supre-
mum obtains a positive shift. This positive shift occurs outside the fixed-order scheme
class and does not violate the strong theorem of Chapter 5. The sufficient direction is
currently a framework-level statement; a concrete enhanced combinatorial invariant has
not yet been constructed, so this section does not give a complete criterion in “if and only
if” form; its validity depends on two framework-level conventions, namely the translation
relation of the spectral gap as an information loss reading, and the calibration of the
constant η.
0.0586 is taken from the explicit model of Chapter 6 and substituted as an order-
of-magnitude anchor. It is a conditional model output and does not correspond to any
published literature constant. The precise form of the criterion is subject to the reading
29


<!-- page 30 -->

after η is calibrated. Before η is calibrated, the inequality of the crossing criterion is valid
only within the framework, and does not constitute a proof for any concrete Kakeya case.
8.3
Conditional Status
All conclusions of the information kernel depend on two framework-level conventions. The
first is the translation relation of the spectral gap as an information loss reading. The
second is the calibration of the constant η. Before the two are established, the statements
of this chapter are valid only within the framework. This chapter does not claim that
the information kernel already constitutes a proof for any concrete Kakeya case; what it
constitutes is a complete specification of what kind of conservative channel is in principle
sufficient to cross the gap.
Certified dimension in this chapter is always understood in the lower box dimension
convention. If the information kernel gives a positive shift, it corresponds to a positive
shift of the certified supremum of lower box dimension. It does not directly give a Haus-
dorff dimension conclusion, nor does it directly disprove or prove the four-dimensional
Kakeya conjecture. If a Hausdorff dimension conclusion is needed later, a bridge from
the union volume lower bound to the Hausdorff lower bound must be supplied separately.
The relation between the information kernel and the strong theorem of Chapter 5
must be clear. The strong theorem is conditional on Svol, and cuts off refinement within
the fixed-order scheme class. The information kernel is an independent input beyond
fixed-order incidence data, and therefore is not within the scope of the strong theorem.
The information kernel does not change the load-bearing status of Svol, nor does it change
the declaration in Chapter 5 that the conditional prefix cannot be removed. The relation
between the information kernel and the model of Chapter 6 is: 0.0586 enters the cross-
ing criterion only as an order-of-magnitude anchor, and the model’s assumptions and
sensitivity are not changed by this chapter.
8.4
Relation to Existing Method Forms
Historical methods that went beyond certified dimension 3 all introduced independent
inputs beyond fixed-order incidence data. The polynomial method replaces incidence
counts by algebraic independence. Polynomial partitioning replaces moment aggregation
by algebraic partitioning. Convex-set volume estimation replaces discrete bookkeeping
by continuous geometry. This chapter does not make any isomorphism claim between
the three and the information kernel; it only points out a common status: they are
all independent inputs beyond incidence counting, i.e.
candidate special cases of the
information kernel axioms in concrete mathematics. This observation is heuristic, not a
theorem. It does not constitute a proof of the existence of the information kernel, nor a
proof of the sufficient direction of the crossing criterion.
The information kernel axioms K1–K3 are framework-level specifications. They de-
scribe the abstract form of a conservative channel, rather than an exact model of a specific
method. Translating a concrete method into an information kernel instance requires ver-
ifying K1, K2, K3 item by item, and calibrating η and κ. This translation work is not
within the scope of this chapter and is registered as an open problem.
30


<!-- page 31 -->

8.5
Boundaries and Risks
First, the existence proposition has only a proof sketch. The complete compactness plus
variational argument has not been completed, and this is registered as a debt. Before the
debt is repaid, the existence proposition cannot be used as an unconditional theorem.
Second, the spectral gap translation and η calibration have not been established. Be-
fore the two are established, the crossing criterion is valid only within the framework.
If the spectral gap translation does not hold, the framework of this chapter is down-
graded to heuristic. If the η calibration changes, the precise form of the criterion changes
accordingly.
Third, the sufficient direction has not constructed a concrete enhanced combinatorial
invariant. The operation of injecting the residual information extracted by the kernel
into low-order statistics is currently a framework-level statement, not a completed con-
struction.
Fourth, 0.0586 is the model output of Chapter 6, and carries only the function of an
order-of-magnitude anchor, not that of an exact constant. It does not correspond to a
published literature constant, nor does it enter the proof chain of the fixed-order scheme
class supremum theorem.
Fifth, the information kernel does not replace the proof of SLP or Svol, does not
change the conditional prefixes of Chapter 5, does not change the conditional status of
the model output of Chapter 6, and does not change the evidence registration function
of the machine-check layer. The information kernel is a framework specification of an
out-of-class channel, and its epistemic status is independent of the bookkeeping layer,
the model layer, and the machine-check layer.
Sixth, certified dimension is always understood in the lower box dimension convention.
If the positive shift of the information kernel is realized, it corresponds to a shift of the
certified supremum of lower box dimension.
Hausdorff dimension conclusions require
additional bridging and cannot be directly given by this chapter.
9
Literature-Historical Test of the Crossing Mecha-
nism
9.1
Literature-Historical Positioning of the Crossing Mecha-
nism
This chapter performs a literature-historical test of the mechanisms that historically
went beyond the pure combinatorial framework. The conclusion is stated in advance:
the inputs introduced by historical attempts to go beyond certified dimension 3 all leave
fixed-order incidence data; the framework of this paper is compatible with this historical
record.
The identity version of the weak theorem in Chapter 5 gives an unconditional con-
clusion: the certified supremum of the bookkeeping-accessible fixed-order scheme class
is identically equal to the optimal value ELP of the bookkeeping linear program, and
Proposition 5.3-A unconditionally gives ELP ≥3; the optimality of ELP is registered
31


<!-- page 32 -->

as debt G-9, and before settlement “the supremum equals 3” is a conditional reading.
The strong theorem of Chapter 5 further gives a conditional conclusion: if within every
realizable fiber there exists a legal family whose union volume is of the same order as δ,
then the supremum of the entire fixed-order scheme class is pinned at 3. This chapter
checks the key historical crossings one by one, confirming that their inputs are indeed
outside fixed-order incidence data.
9.2
Dvir’s Finite-Field Kakeya Result
Dvir (2009) proved the full-dimensionality conclusion for finite-field Kakeya sets. The core
input of this proof is the polynomial method, i.e. constructing low-degree polynomials
through algebraic independence, so that a tube family over a finite field cannot contain
all directions on a set of dimension lower than full dimension. Its input is not tube-tube
intersection counts, nor tube-point incidence counts, but algebraic objects. This result is
consistent with the framework of this paper: going beyond the counting ceiling requires
independent inputs beyond incidence counting.
The applicability boundary must be clear. Dvir’s result holds over finite fields and does
not directly imply the Kakeya conjecture in Euclidean space. Finite fields and Euclidean
space differ in tube-family structure, volume definition, and directional separation. The
use of Dvir’s result in this paper is limited to historical corroboration of the method form,
and is not part of the proof chain for the Euclidean case.
9.3
Guth and Katz’s Polynomial Partitioning
The point-set form of polynomial partitioning originates in the work of Guth and Katz
on the planar Erd˝os distinct distances problem, with a preprint made public in 2010 and
the formal paper published in Annals of Mathematics in 2015. This work introduced
the method of partitioning a point set by algebraic hypersurfaces, so that the incidence
problem within each cell obtains an independent scale gain. Its input is algebraic parti-
tioning, not aggregation of fixed-order incidence counts. Guth’s later work on polynomial
partitioning for families of varieties is a subsequent generalization of the method, not the
original source of point-set partitioning.
The context in which this paper uses polynomial partitioning is: point sets are par-
titioned by algebraic hypersurfaces, so that the incidence problem obtains independent
structure after partitioning. This factual assertion is not changed by the adjustment of
the citation source. It is consistent with the framework of this paper: polynomial par-
titioning leaves fixed-order incidence statistics and belongs to out-of-class independent
input. It does not directly prove SLP or Svol, nor does it directly give a conclusion for the
four-dimensional Kakeya conjecture; its role is as a historical scale, indicating a method
form that goes beyond the counting framework.
9.4
Wang and Zahl’s Three-Dimensional Kakeya Result
Wang and Zahl made public a preprint in 2025, announcing a complete solution of the
three-dimensional Kakeya conjecture. The core of this work is fine estimates for the union
volume of convex sets and multi-layer induction, rather than optimization of fixed-order
32


<!-- page 33 -->

incidence counts.
Its input is continuous geometry and convex-set volume estimates,
belonging to independent inputs beyond fixed-order incidence data. The use of this work
in this paper is limited to two types: first, as a historical scale, recording that the three-
dimensional case has been announced as solved; second, as a description of the method
form, explaining that its core tool is not incidence counting.
Its preprint status must be declared. This work has not yet undergone journal peer
review. This paper does not use any detail of this work as a premise of any conditional
theorem, nor does it take its conclusion as a load-bearing condition of the bookkeeping
layer, the model layer, or the information kernel layer of this paper. Its consistency with
the framework of this paper lies only in that it likewise introduces independent inputs
beyond incidence counting.
9.5
Common Status of the Three Historical Facts
Dvir’s finite-field Kakeya proof, Guth and Katz’s polynomial partitioning, and Wang and
Zahl’s three-dimensional Kakeya proof share one method-form feature: they all introduce
independent inputs beyond fixed-order incidence data. Dvir introduces algebraic inde-
pendence; Guth and Katz introduce algebraic partitioning; Wang and Zahl introduce
convex-set volume estimates and multi-layer induction. None of the three occurs within
the fixed-order scheme class.
This paper does not make an isomorphism claim between the three and the informa-
tion kernel. The information kernel is a framework-level conservative channel specifica-
tion, whose axioms K1–K3 describe weight conservation, entropy lower bound, and finite
support. Translating a concrete method into an information kernel instance requires veri-
fying the three axioms item by item and calibrating the efficiency parameter and the finite
support constant. This translation work is not within the scope of this chapter. This
chapter only points out a common status: the three historical facts are all independent
inputs beyond incidence counting, i.e. candidate special cases of the information kernel
axioms in concrete mathematics. This observation is heuristic, not a theorem.
The relation to the strong theorem of Chapter 5 must be clear. The strong theorem
is conditional on Svol, and cuts off refinement within the fixed-order scheme class. The
three historical facts all occur outside the fixed-order scheme class, and therefore do
not contradict the strong theorem. On the contrary, they provide historical consistency
support for the framework judgment that “going beyond 3 requires out-of-class input.”
This support does not constitute a proof of Svol, nor does it change the declaration that
the conditional prefix cannot be removed before Svol is proved or disproved.
9.6
Four-Dimensional Expectations and Conditional Boundaries
If the four-dimensional Kakeya problem is solved, it is expected to proceed likewise
through structure beyond counting. This expectation is based on the three historical
facts and the framework of this paper, but is a reasonable guess, not a strict inference.
SLP is an extremality conjecture at the bookkeeping device layer, asserting that the op-
timal value of the bookkeeping linear program is attained on lattice-type configurations
within a constant factor. Svol is a fiber-wise extremality conjecture at the volume layer,
asserting that within every realizable m-th order counting-vector fiber there exists a le-
gal family whose union volume does not exceed C · δ. The strong theorem of Chapter
33


<!-- page 34 -->

5 is conditional on Svol. The literature-historical test does not change the independent
epistemic status of these two conjectures, nor does it change the conditional prefixes of
Chapter 5.
Certified dimension in this chapter is always understood in the lower box dimension
convention. Hausdorff dimension conclusions in the historical literature require separate
bridging, and cannot be directly replaced by the out-of-class input form of this chapter.
If the information kernel framework gives a positive shift, it corresponds to a positive
shift of the certified supremum of lower box dimension; Hausdorff dimension conclusions
still require additional argument.
9.7
Boundaries and Risks
First, the literature-historical test is a heuristic consistency argument, not a theorem.
The three historical facts only show that the crossing attempts that have occurred all
introduced out-of-class input; they do not prove that all future methods must do so, nor
that out-of-class input must succeed.
Second, finite-field results do not directly transfer to Euclidean space. Dvir’s result
holds over finite fields; its method form can be borrowed, but the conclusion cannot be
directly transplanted.
Third, the citation of polynomial partitioning must distinguish the original point-
set source from the subsequent varieties generalization.
The original construction of
partitioning point sets by algebraic hypersurfaces corresponds to the planar Erd˝os distinct
distances work of Guth and Katz. This distinction affects citation precision, but does
not affect the factual assertion of the method form.
Fourth, the work of Wang and Zahl is a preprint and has not undergone peer review.
The use of it in this paper is limited to historical scale and method-form description, and
its details are not taken as any load-bearing condition.
Fifth, the isomorphism between the information kernel and concrete methods has not
been proved. The three historical facts are only candidate special cases of the information
kernel axioms, and cannot in turn be used as a proof of the existence of the information
kernel.
Sixth, this chapter does not change the load-bearing status of SLP and Svol, does not
change the unconditional nature of the weak theorem of Chapter 5, does not change the
conditional structure of the strong theorem of Chapter 5, does not change the condition-
ality of the model output of Chapter 6, and does not change the registration function of
the machine-check evidence of Chapter 7. Certified dimension is always understood in
the lower box dimension convention; Hausdorff dimension conclusions require additional
bridging and cannot be directly given by this chapter.
10
Open Boundaries and Honest Declarations
(1) Boundaries of the bookkeeping skeleton. The bookkeeping skeleton of Chapter 2 is
an independent re-derivation of Wolff’s argument in four dimensions, not a new proof.
The bush gives certified lower box dimension 5/2, the hairbrush gives certified lower box
34


<!-- page 35 -->

dimension 3, and all exponential loss is concentrated in the multiplicity compression step.
The loss allocation of multiplicity compression follows the structure of Wolff’s original
computation. Certified dimension at this layer is always understood in the lower box
dimension convention; if a Hausdorff dimension conclusion is needed, one must separately
supply a bridge from the union volume lower bound to the Hausdorff lower bound, and
it cannot be directly replaced by the bookkeeping layer.
(2) Boundaries of load-bearing objects and debts. The load-bearing objects of the
whole paper are two conjectures and one computational debt: SLP, the bookkeeping
extremality conjecture, asserting that the optimal value of the Wolff bookkeeping linear
program is attained on lattice-type configurations within a constant factor; Svol, the
fiber-wise volume extremality conjecture, asserting that for every realizable m-th order
counting-vector fiber there exists a legal family whose union volume does not exceed C ·δ,
where the constant C is allowed to depend on m and the counting vector but not on δ; G-9,
the debt for the optimality certificate of the bookkeeping linear program, whose settlement
object is a dual feasible certificate or an extremal feasible configuration satisfying the five
types of constraints. SLP is an extremality assertion at the bookkeeping device layer
and does not by itself support the fixed-order scheme class supremum theorem. Svol is
a fiber-wise extremality assertion at the volume layer, and is the load-bearing condition
of the strong theorem for the fixed-order scheme class supremum. The identity version
of the weak theorem holds unconditionally: the certified dimension supremum of the
bookkeeping-accessible fixed-order scheme class is identically equal to ELP, independent
of any conjecture and any numerical value; Proposition 5.3-A (ELP ≥3) is likewise
unconditional. Proposition 5.3-B (ELP ≤3) is conditional on G-9; before G-9 is settled,
“the supremum of the bookkeeping-accessible scheme class equals 3” is a conditional
reading. The strong theorem is conditional on Svol. Before Svol is proved or disproved,
the conditional prefix of the strong theorem cannot be removed. The settlement of G-9
changes only the epistemic status of the numerical reading at the bookkeeping device
layer, and does not automatically change the status of Svol, nor the unconditional nature
of the identity version of the weak theorem; the same applies to the proof or disproof of
SLP.
(3) Boundaries of the model output. 0.0586 is the output of the three explicit assump-
tions of Chapter 6. Assumption 1 gives an operational enumeration of ten independent
channels; Assumption 2 gives the model setting of one bit of independent logarithmic
noise per channel per dyadic scale, with square-root accumulation across scales; Assump-
tion 3 gives an in-model self-consistent trade-off equation, whose smaller positive root
2 −
√
2 is taken as the loss constant. This numerical value does not correspond to any
published literature constant; there is no accepted definition of the gap constant in the
literature.
Its function is to provide an order-of-magnitude anchor for the accessible
part of the one-dimensional difference on the combinatorial side. The model is internally
consistent, all assumptions are public, and sensitivity is given together with the conclu-
sion. This numerical value does not enter the proof chain of the fixed-order scheme class
supremum theorem, nor does it change the conditional status of SLP, G-9, and Svol.
(4) Boundaries of machine-check evidence. Machine Check 2 confirms that a single
Szemer´edi–Trotter type incidence inequality is tight to a constant factor on integer grids,
supporting the simplest form of the incidence inequality segment of SLP, but it does not
cover the joint constraints of hairbrush, bush, and multiplicity compression, and does
not constitute a complete proof of SLP. Machine Check 3 is limited by the inspection
scale, including 100 directions, a single δ level, and four criterion families; moreover, its
35


<!-- page 36 -->

executable specification has not yet been made public, and the readings are downgraded
to phenomenological indications before G-10 is settled. The arithmetic end takes norm-
truncated integer quaternion directions, whose normalized distribution on the unit sphere
is not uniform, and there is measure concentration for low-height rational slope directions.
This non-uniformity is a constructive artifact, not sampling error. The machine-check
layer does not change the epistemic status of the bookkeeping layer, the model layer, or
the information kernel axiom specification.
(5) Boundaries of the conditional framework. The information kernel depends on two
framework-level conventions: the translation relation of the spectral gap as an informa-
tion loss reading, and the calibration of the efficiency parameter η. Before the two are
established, the conclusions of the information kernel are valid only within the framework.
The existence of the information kernel currently has only a proof sketch; the complete
compactness plus variational argument has not been completed, and this is registered as
a debt. The 0.0586 in the crossing criterion is taken from the model of Chapter 6 and
substituted as an order-of-magnitude anchor; the precise form of the criterion is subject
to the reading after η is calibrated. The information kernel is an independent input be-
yond fixed-order incidence data, not within the fixed-order scheme class of Chapter 5,
and therefore does not contradict the strong theorem, nor does it change the conditional
prefix of the strong theorem. The information kernel does not claim to constitute a proof
for any concrete Kakeya case; it only constitutes a framework specification of what kind
of conservative channel is in principle sufficient to cross the gap.
(6) Corroborative status of the cases. The results of Besicovitch, Davies, Wolff, Katz–
 Laba–Tao, Katz–Tao, Dvir, Guth–Katz, and Wang–Zahl are all facts established or made
public in the literature. Their use in this paper is limited to historical scale, method-form
description, and framework consistency corroboration. If all cases are deleted, the book-
keeping, definitions, conjectures, conditional theorems, models, and axiom specifications
of Chapters 2–9 are unaffected. The cases do not enter any load-bearing proof chain, nor
do they change the independent epistemic status of SLP, G-9, and Svol.
(7) Registration of the relation between Svol sharpness and four-dimensional Kakeya.
Combining Svol with the Wolff lower bound gives the conclusion that the union volume in
the corresponding fiber is of the same order as δ. Specifically, the Wolff argument in four
dimensions gives a union volume lower bound V ≥c0δ for all legal families, where c0 is
independent of δ; Svol asserts that within every realizable m-th order counting-vector fiber
there exists a legal family such that V ≤Cδ, where C is allowed to depend on m and the
counting vector but not on δ. Combining the two, within that fiber one obtains two-sided
constant control of V and δ, i.e. the sharpness of the Wolff bound on the corresponding
subclass. This sharpness concerns only the lower box dimension certification convention.
A lower box dimension lower bound does not control the Hausdorff dimension upper
bound. The four-dimensional Kakeya conjecture requires the Hausdorff dimension of the
relevant set to equal 4. Svol neither directly gives Hausdorff dimension equal to 4, nor
directly disproves it. If the limit set of the family constructed by Svol has Hausdorff
dimension less than 4, then it contradicts the four-dimensional Kakeya conjecture; if the
Hausdorff dimension of its limit set is still 4, then the two are compatible. At present
there is no known construction achieving the fiber-level V of the same order as δ required
by Svol, nor any known result excluding its existence. There is an isomorphic gap G-
9 at the bookkeeping device layer: the optimality certificate of ELP has not yet been
obtained, and it is layered independently from Svol, with separate fates (Appendix E
fate table). Certified dimension in this chapter is always understood in the lower box
36


<!-- page 37 -->

dimension convention; Hausdorff dimension conclusions must be separately bridged, and
cannot be directly replaced by Svol, G-9, or any item in this chapter.
11
Conclusion
11.1
Problem Framework
This paper discusses a decidable quantitative question: whether the certified supremum of
pure combinatorial counting methods for the four-dimensional Kakeya problem is exactly
3. This question is not equated with the four-dimensional Kakeya conjecture itself. The
four-dimensional Kakeya conjecture requires the Hausdorff dimension of the relevant set
to equal 4. The certified dimension in this paper always adopts the lower box dimension
convention: if the union volume V of a tube family is uniformly not less than c times δ4−s
for all sufficiently small δ, then the certified lower box dimension is at least s; in particular,
certified dimension 3 is equivalent to V not less than c times δ for all sufficiently small
δ. A lower box dimension lower bound does not directly control the Hausdorff dimension
upper bound. If a Hausdorff dimension conclusion is needed, one must separately supply
a bridge from the union volume lower bound to the Hausdorff lower bound. This paper
does not conflate the two.
Under this convention, the conclusions of this paper are divided into four layers: the
bookkeeping skeleton layer, the fixed-order scheme layer, the explicit model layer, and the
conditional information channel layer. The four layers have different epistemic statuses
and cannot replace each other.
11.2
Bookkeeping Skeleton Layer
In four-dimensional space, a directional δ-tube is a right circular cylinder whose axis is
a unit direction, whose cross-sectional radius is δ, and whose length is 1. The direction
set of a legal family has pairwise angular distance at least δ on the unit sphere S3. From
the volume ratio of δ-separated spherical caps on the sphere, the number N of tubes in a
legal family is of the same order as the negative third power of δ. The volume of a single
tube is of order δ3.
Within the Wolff axioms, the four-dimensional lower bound is independently re-
derived, giving the following results.
Bush case: if a point is passed through by at
least N 1/2 tubes, then the δ-neighborhood of that point has volume of order δ4, each
tube contributes volume of order δ3, so the union volume V is not less than cN 1/2δ3.
Substituting N of order δ−3, we obtain V ≥cδ3/2, corresponding to certified lower box
dimension 5/2. The non-high-multiplicity case, via Fubini-type counting and multiplicity
compression, gives a lower bound of the same order. The hairbrush case, via transverse
projection of nearly co-directional tubes and the Szemer´edi–Trotter type incidence in-
equality, gives V ≥cδ, corresponding to certified lower box dimension 3. All exponential
loss is concentrated in the multiplicity compression step: dividing the total incidence by
the maximum multiplicity loses higher-order information of the multiplicity distribution.
37


<!-- page 38 -->

The bookkeeping skeleton confirms: the certified output of four-dimensional pure com-
binatorial counting is 3. This layer is an independent re-derivation of Wolff’s argument in
four dimensions, not a new proof. Certified dimension is always understood in the lower
box dimension convention.
11.3
Fixed-Order Scheme Layer
Pure combinatorial methods are operationally defined as legal scheme classes on fixed-
order incidence data.
For a fixed positive integer m, the m-th order incidence data
vector c(F) of a legal family F is a finite list, including the total number of tube-pair
intersections, the number of triple intersection points up to m-fold intersection points, the
maximum multiplicity at a single point, the hairbrush multiplicity spectrum, the bush
multiplicity spectrum, and the first and second moments of the directional multiplicity
spectrum. The list is fixed, finite, and independent of δ. The set of all realizable m-th
order incidence data vectors is denoted Cm. An m-th order scheme Σ is a map from Cm
to the real numbers. Call Σ legal if for every c ∈Cm, for every legal family F, if c(F) = c,
then the union volume V (F) is not less than c′δ4−e uniformly for all sufficiently small δ,
where e = Σ(c), and c′ is allowed to depend on Σ and c but not on δ, and not on F.
The certified dimension supremum em is the supremum of the outputs of legal m-th order
schemes on realizable fibers.
Organize the Wolff bookkeeping inequality chain into a linear program, whose vari-
ables are the allocation weights of volume credits on tubes, points, hairbrush, bush cores,
point-tube incidence, and multiplicity spectra. The constraints are single-tube volume
constraints, point-multiplicity constraints, Szemer´edi–Trotter type incidence inequality
constraints, union subadditivity constraints, and multiplicity spectrum consistency con-
straints. The objective is to maximize the exponent e such that the total credit is not less
than c′δ4−e. The optimal value of this linear program is denoted ELP. The computation
of the bookkeeping skeleton indicates ELP = 3.
This paper obtains results at three levels.
Identity version of the weak theorem, unconditional. The certified dimension supre-
mum of the bookkeeping-accessible fixed-order scheme class is identically equal to ELP.
Bookkeeping-accessible means that the volume certificate of the scheme can be decom-
posed into finitely many steps of the Wolff axiom bookkeeping inequality chain. This
identity does not depend on any conjecture, nor on the specific numerical value of ELP.
It shows that the ceiling of the bookkeeping-accessible scheme class is structurally locked
by the optimal value of the bookkeeping linear program.
Proposition 5.3-A, unconditional. ELP ≥3, proved within the bookkeeping chain by
the hairbrush argument. Proposition 5.3-B is conditional on debt G-9: the optimality
certificate that ELP ≤3 (a dual feasible solution or an extremal feasible configuration
satisfying the five types of constraints) has not yet been obtained. Before G-9 is settled,
“the supremum of the bookkeeping-accessible scheme class equals 3” is a conditional
reading; after G-9 is settled, this reading becomes an unconditional theorem. The identity
content of the weak theorem suffers no loss because of this debt.
Strong theorem, conditional on Svol. Assume Svol holds. Then for any fixed order m,
the certified dimension supremum em of all legal m-th order schemes equals 3. Svol is the
fiber-wise volume extremality conjecture: for every realizable m-th order counting vector
c, there exists a constant C = C(m, c) ≥1 such that for all sufficiently small δ, there
38


<!-- page 39 -->

exists a legal family F satisfying c(F) = c and V (F) ≤Cδ. Since the Wolff lower bound
gives V ≥c0δ, Svol essentially asserts that within that fiber there exists a legal family
whose union volume is of the same order as δ.
The core of the proof of the strong theorem is the contradiction between the universal
legality requirement and the fiber-wise existential quantifier. If some legal scheme outputs
e > 3 at a realizable counting vector c, let ε = e −3 > 0. Legality requires that every
family in that fiber satisfy V ≥c′δ1−ε. By Svol, there exists a family F0 in that fiber such
that V (F0) ≤Cδ. For sufficiently small δ, Cδ < c′δ1−ε, a contradiction. Hence em ≤3.
The lower bound is given by the hairbrush argument, and there exists a fixed-order scheme
outputting 3. Therefore em = 3.
The lemma that the continuous image of a compact set is bounded is used in this
proof only to confirm that the scheme output e is a well-defined bounded real number. It
does not carry the function of deriving a certified upper bound from a finite-dimensional
map. The certified upper bound is determined jointly by the legality definition, the fiber-
wise condition of Svol, the optimal value of the bookkeeping linear program, and its debt
status.
11.4
Two Load-Bearing Conjectures and One Computational
Debt
The load-bearing objects of the whole paper are two conjectures and one debt: SLP, Svol,
and G-9.
SLP, the bookkeeping extremality conjecture. There exists a constant C ≥1 such
that the optimal value of the Wolff bookkeeping linear program is attained on lattice-
type configurations within a factor C: for all sufficiently small δ, the linear program
value of the lattice-type input is not less than ELP/C. SLP is an extremality assertion
at the bookkeeping device layer. It does not concern the extremality of the true union
volume within any realizable counting-vector fiber. Even if SLP holds, and even if all
inequalities of the bookkeeping chain are simultaneously tight on lattice-type inputs, one
can only conclude that the bookkeeping chain cannot certify an exponent greater than
3 on lattice-type inputs. It cannot by itself conclude that the fixed-order scheme class
certified supremum equals 3.
Svol, the fiber-wise volume extremality conjecture. For every fixed order m, for every
realizable m-th order counting vector c, there exists a constant C = C(m, c) ≥1 such
that for all sufficiently small δ, there exists a legal family F satisfying c(F) = c and
V (F) ≤Cδ.
Svol is an extremality assertion at the volume layer, acting directly on
the universal legality requirement of the strong theorem. Without Svol, a scheme might
output greater than 3 on another counting-vector fiber, while the true union volumes of
all families in that fiber are far larger than δ. Single-family extremality cannot kill such
a scheme; only the fiber-wise condition can cover all families in that fiber.
G-9, the debt for the optimality certificate of the bookkeeping linear program. Coor-
dinates: Chapter 3, Section 3.3 and Chapter 5, Section 5.3. Settlement object: a dual
feasible certificate, or an (abstract or real) extremal feasible configuration satisfying the
five types of constraints such that the total credit is capped at order δ. G-9 is layered
independently from SLP and Svol, with separate fates: G-9 lies at the bookkeeping device
layer, Svol lies at the volume layer; settlement of G-9 does not imply Svol holds, and proof
of Svol does not automatically settle G-9.
39


<!-- page 40 -->

The strength of Svol must be honestly registered. Combining Svol with the Wolff lower
bound gives the conclusion that the union volume in the corresponding fiber is of the same
order as δ, i.e. the sharpness of the Wolff bound on the corresponding subclass. This
sharpness concerns only the lower box dimension certification convention. A lower box
dimension lower bound does not control the Hausdorff dimension upper bound. The four-
dimensional Kakeya conjecture requires the Hausdorff dimension of the relevant set to
equal 4. Svol neither directly gives Hausdorff dimension equal to 4, nor directly disproves
it. If the limit set of the family constructed by Svol has Hausdorff dimension less than 4,
then it contradicts the four-dimensional Kakeya conjecture; if the Hausdorff dimension
of its limit set is still 4, then the two are compatible. At present there is no known
construction achieving the fiber-level V of the same order as δ required by Svol, nor any
known result excluding its existence. This is precisely the open problem accompanying
the known four-dimensional lower bound being exactly 3.
Therefore, the load-bearing objects of the whole paper are two conjectures and one
debt: SLP is the load-bearing conjecture at the bookkeeping device layer, Svol is the
load-bearing condition at the volume layer, and G-9 is the computational debt for the
optimality certificate at the bookkeeping device layer. The identity version of the weak
theorem and Proposition 5.3-A hold unconditionally; the numerical reading of the weak
theorem is conditional on G-9; the strong theorem is conditional on Svol. The establish-
ment, settlement, or disproof of any one of the three changes only the epistemic status
of its corresponding layer, and does not automatically change the other layers.
11.5
Explicit Model Layer
The 1.0-dimensional difference between the ceiling 3.0 and the conjectured value 4, on
the accessible part of the fixed-order combinatorial descriptor side, is given an order-
of-magnitude anchor by an explicit model. The model has three assumptions: channel
structure, noise structure, and loss structure. The channel structure sets that the fourth-
order combinatorial descriptor can read ten effective independent statistics at each dyadic
scale.
The noise structure sets that each channel contributes one bit of independent
logarithmic noise per dyadic scale, accumulating as a square root across scales. The loss
structure sets the in-model self-consistent equation r2−4r+2 = 0, whose smaller positive
root 2 −
√
2 is taken as the loss constant.
Under these three assumptions, the available signal share per channel per dyadic scale
is the loss constant divided by the channel number, i.e. 0.585786/10 ≈0.0586, denoted
ε∗. This numerical value is a model output and does not correspond to any published
literature constant. There is no accepted definition of the gap constant in the literature.
Its function is to provide an order-of-magnitude anchor for the accessible part of the one-
dimensional difference on the combinatorial side. The model is sensitive to the channel
number: 11 channels give about 0.0533, and 12 channels give about 0.0488. A positive or
negative ten percent perturbation of the loss constant places ε∗between approximately
0.0527 and 0.0644. The noise exponent affects only the crossover scale number, not the
per-scale signal share. The model is internally consistent, all assumptions are public, and
sensitivity is given together with the conclusion. This numerical value does not enter the
proof chain of the fixed-order scheme class supremum theorem, nor does it change the
conditional status of SLP and Svol.
40


<!-- page 41 -->

11.6
Machine-Check Evidence Layer
Machine Check 2 confirms that a single Szemer´edi–Trotter type incidence inequality is
tight to a constant factor on integer grids. On an n × n integer grid, the point set P
contains n2 points, and the line set L consists of 2n coordinate lines; the exact incidence
number is I = 2n2. The Szemer´edi–Trotter main term is P 2/3L2/3, and the ratio is always
the cube root of 2, approximately 1.2599. This evidence supports the simplest tightness
form of the incidence inequality segment of SLP on lattice-type inputs, but does not cover
the joint constraints of hairbrush, bush, and multiplicity compression, does not constitute
a complete proof of SLP, and does not involve Svol.
Machine Check 3 is a parameterized simulation and does not depend on public bench-
mark datasets. The parameter setting is δ = 0.35, and each of the two families has
100 directions. The random end greedily uniformly samples on the unit sphere S3, and
the arithmetic end takes integer quaternion directions with norm not exceeding 30. The
second-order statistic uses 2δ as the near-angle threshold; the random end has 288 near-
angle pairs, the arithmetic end has 567, ratio about 1.97. The third-order statistic uses
the Gram determinant to judge near-coplanarity, with thresholds the fourth power of 2δ,
the sixth power, one quarter thereof, and one sixteenth thereof. Under the four thresh-
olds, the counts of the random end and the arithmetic end are respectively: 58580 versus
57826, ratio about 1.013; 29276 versus 29315, ratio about 0.999; 7147 versus 5155, ratio
about 1.386; 1757 versus 1154, ratio about 1.523. Under the wide threshold the two fam-
ilies are indistinguishable; under the strict threshold the two families are distinguishable,
and the arithmetic end has fewer near-coplanar triples.
Reading: distinguishability is a joint function of the statistic and the threshold; there
is no universal proposition that the m-th order statistic is blind. The executable specifica-
tion of Machine Check 3 has not yet been made public, and the readings are downgraded
to phenomenological indications before G-10 is settled: they do not enter any proof chain,
and do not support or disprove any part of SLP or Svol. Machine-check evidence only
carries the function of evidence registration: recording which structures exhibit constant
tightness in finite-scale simulations, which distinguishabilities depend on the statistic and
the threshold, and which deviations are constructive artifacts. The norm truncation of the
arithmetic end causes the directional distribution on the unit sphere to be non-uniform;
this non-uniformity is a constructive artifact, not sampling error. The machine-check
layer does not change the epistemic status of the bookkeeping layer, the model layer, or
the information kernel axiom specification.
11.7
Conditional Information Channel Layer
The information kernel is an independent input beyond fixed-order incidence data, not
within the fixed-order scheme class. Let the coarse-graining map P from the fine network
to the coarse network be surjective and weight-preserving. The information kernel is a
map K from the coarse network to the fine network satisfying three axioms. K1, weight
conservation: the composition of P and K is the identity, and K does not create weight
out of nothing, i.e.
K is a weight-conserving right inverse of P.
K2, entropy lower
bound: S(K(σ)) ≥S(σ) −ηC(K), where S is the information measure, C(K) is the
computational complexity of the kernel, and η is the efficiency parameter. K3, finite
support: the support size of K does not exceed κ times the number of coarse-layer nodes
times the logarithm of the number of fine-layer nodes, and the computation of K is
41


<!-- page 42 -->

completed in polynomial time in the fine-layer size.
The existence of the information kernel currently has only a proof sketch: the surjec-
tivity of P gives a nonempty preimage set, the positivity of the spectral gap guarantees
the existence of a nontrivial harmonic representative in the residual space, the choice
of weight-minimizing support gives K1 and K3, and the convexity of entropy gives K2.
The complete compactness plus variational argument has not been completed, and this
is registered as a debt. The crossing criterion is: the gap can be crossed if and only if
the amount of information extracted by the kernel from second-order homology data is
strictly greater than 0.0586 times the number of scales plus η times the complexity of
the kernel. The necessary direction is given by the conservation inequality; the sufficient
direction is given by an enhanced combinatorial invariant, currently a framework-level
statement, and a concrete invariant has not yet been constructed. 0.0586 is taken from
the explicit model and substituted as an order-of-magnitude anchor; the precise form of
the criterion is subject to the reading after η is calibrated.
All conclusions of the information kernel depend on two framework-level conventions:
the translation relation of the spectral gap as an information loss reading, and the calibra-
tion of the constant η. Before the two are established, the conclusions of the information
kernel are valid only within the framework. The information kernel does not claim to
constitute a proof for any concrete Kakeya case; it constitutes a complete specification of
what kind of conservative channel is in principle sufficient to cross the gap. The informa-
tion kernel is an out-of-class input, does not contradict the strong theorem conditional
on Svol, and does not change its conditional prefix.
11.8
Global Conclusion and Open Boundaries
The certified output of four-dimensional pure combinatorial counting within the Wolff
axioms is 3. All exponential loss is concentrated in the multiplicity compression step
of the hairbrush argument.
Pure combinatorial methods are operationally defined as
legal scheme classes on fixed-order incidence data. The bookkeeping inequality chain is
organized into a linear program, whose optimal value is indicated by the bookkeeping
computation as ELP = 3: attainability (not less than 3) has been proved within the
bookkeeping chain (Proposition 5.3-A), and optimality (not greater than 3) is registered
as debt G-9, and before settlement is a conditional assertion (Proposition 5.3-B).
Whether the entire fixed-order scheme class is rigidly pinned at 3 reduces to two load-
bearing conjectures and one computational debt: bookkeeping extremality SLP, fiber-wise
volume extremality Svol, and optimality certificate G-9. SLP is an extremality assertion
at the bookkeeping device layer, and does not by itself support the fixed-order scheme
class supremum. Svol is a fiber-wise extremality assertion at the volume layer, and is the
load-bearing condition of the strong theorem. If Svol holds, then the certified dimension
supremum of any fixed-order legal scheme equals 3; before Svol is proved or disproved, the
conditional prefix of the strong theorem cannot be removed. If Svol is proved, the strong
theorem becomes an unconditional theorem; if Svol is disproved, the premise of the strong
theorem is empty, the identity version of the weak theorem and Proposition 5.3-A still hold
unconditionally, and whether the fixed-order scheme class is rigidly pinned at 3 returns to
being an open problem. The establishment, settlement, or disproof of any one of the three
changes only the epistemic status of its corresponding layer, and does not automatically
change the other layers. The certified dimension supremum of the bookkeeping-accessible
42


<!-- page 43 -->

fixed-order scheme class is identically equal to ELP, unconditionally established by the
identity version of the weak theorem; this identity does not depend on SLP, Svol, or G-9.
Certified dimension is always understood in the lower box dimension convention. A
lower box dimension lower bound does not control the Hausdorff dimension upper bound.
The four-dimensional Kakeya conjecture requires the Hausdorff dimension of the relevant
set to equal 4. This paper does not prove or disprove the four-dimensional Kakeya con-
jecture. The relation between Svol and the four-dimensional Kakeya conjecture depends
on the Hausdorff dimension of the limit set of the family constructed by Svol: if it is less
than 4, then there is a contradiction; if it equals 4, then the two are compatible. At
present there is no known construction achieving the fiber-level V of the same order as δ
required by Svol, nor any known result excluding its existence.
The model layer gives 0.0586 as a conditional order-of-magnitude anchor, not cor-
responding to a published literature constant, and not entering the proof chain. The
machine-check layer gives finite-scale simulation readings, which are evidence rather than
proof; the executable specification of Machine Check 3 has not been made public, and
the readings remain phenomenological indications before G-10 is settled, and do not re-
place SLP or Svol. The information kernel layer gives a framework specification of an
out-of-class conservative channel; its existence has only a proof sketch, and its conclu-
sions depend on the spectral gap translation and η calibration. The bookkeeping layer,
the model layer, the machine-check layer, and the information kernel layer each carry
independent epistemic status, and are not conflated.
The final conclusion of the whole paper can be compressed into one sentence: 3.0
is the output endpoint of pure combinatorial bookkeeping within the Wolff axioms; the
certified supremum of the bookkeeping-accessible fixed-order scheme class is identically
equal to ELP and not less than 3, and its reading of “equal to 3” remains conditional
before debt G-9 is settled; whether the entire fixed-order scheme class is a rigid endpoint
reduces to the bookkeeping extremality SLP and the fiber-wise volume extremality Svol.
The conditional prefix cannot be removed, and the lower box dimension convention of
certified dimension cannot be conflated with Hausdorff dimension conclusions.
Remark
The translation of this article was done by DeepSeek, and the mathematical modeling
and the literature review of this article were assisted by DeepSeek.
References
[1] Besicovitch, A. S. “On Kakeya’s Problem and a Similar One.” Mathematische
Zeitschrift 27, no. 1 (1928): 312–320.
[2] Davies, Roy O. “Some Remarks on the Kakeya Problem.” Mathematical Proceedings
of the Cambridge Philosophical Society 69, no. 3 (1971): 417–421.
43


<!-- page 44 -->

[3] Wolff, Thomas. “An Improved Bound for Kakeya Type Maximal Functions.” Revista
Matem´atica Iberoamericana 11, no. 3 (1995): 651–674.
[4] Szemer´edi, Endre, and William T. Trotter. “Extremal Problems in Discrete Geom-
etry.” Combinatorica 3, no. 3–4 (1983): 381–392.
[5] Katz, Nets Hawk, Izabella Laba, and Terence Tao. “An Improved Bound on the
Minkowski Dimension of Besicovitch Sets in R3.” Annals of Mathematics (2) 152,
no. 2 (2000): 383–446.
[6] Katz, Nets Hawk, and Terence Tao. “New Bounds for Kakeya Problems.” Journal
d’Analyse Math´ematique 87 (2002): 231–263.
[7] Dvir, Zeev. “On the Size of Kakeya Sets in Finite Fields.” Journal of the American
Mathematical Society 22, no. 4 (2009): 1093–1097.
[8] Guth, Larry. “Polynomial Partitioning for a Set of Varieties.” Mathematical Proceed-
ings of the Cambridge Philosophical Society 159, no. 3 (2015): 459–469.
[9] Wang, Hong, and Joshua Zahl. “Volume Estimates for Unions of Convex Sets, and
the Kakeya Set Conjecture in Three Dimensions.” arXiv:2502.17655 (2025).
[10] Sz´ekely, L´aszl´o A. “Crossing Numbers and Hard Erd˝os Problems in Discrete Geom-
etry.” Combinatorics, Probability and Computing 6, no. 3 (1997): 353–358.
[11] Guth, Larry, and Nets Hawk Katz. “On the Erd˝os Distinct Distances Problem in
the Plane.” Annals of Mathematics (2) 181, no. 1 (2015): 155–190.
[12] Zhou, Changzheng, and Zhou, Ziqing. “The Ladder of Truncation A: A Unified Cri-
terion for Hard Truncation, Soft Truncation, and Meta-Truncation.” Zenodo (2026).
https://doi.org/10.5281/zenodo.23148873
[13] Zhou, Changzheng, and Zhou, Ziqing. “The Ladder of Truncation B: The Paradigm
of Algebraic Hard Truncation—From Hurwitz’s Theorem to G2 Rigid Anchoring.”
Zenodo (2026). https://doi.org/10.5281/zenodo.23151835
[14] Zhou, Changzheng, and Zhou, Ziqing. “The Ladder of Truncation C: Spectral Gap
Preservation and Regularity Boundaries—Second-Order Convergence of Elliptic Op-
erator Discretizations and the Infeasibility Boundary Calibration for the Three Di-
mensional Navier–Stokes Problem.” Zenodo (2026). https://doi.org/10.5281/
zenodo.23156381
[15] Zhou, Changzheng, and Zhou, Ziqing. “The Ladder of Truncation D: An Introduc-
tory Anatomy of Geometric Soft Truncation—Explicit Construction of the Five-
Configuration, Exact Volume Arithmetic, and Dimensional Fate.” Zenodo (2026).
https://doi.org/10.5281/zenodo.23177031
44


<!-- page 45 -->

Appendix A: Step-by-Step Inequality Chain of the
Bookkeeping Re-derivation
This appendix gives the complete step-by-step form of the bookkeeping skeleton of Chap-
ter 2. Each step is labeled with the source type of the inequality: elementary geometry,
counting, incidence inequality, literature structure. Notation is consistent with the main
text: a legal family F contains N δ-tubes, N is of the same order as δ−3; V is the union
volume; m(x) is the number of tubes covering point x. Certified dimension always adopts
the lower box dimension convention: if V is uniformly not less than cδ4−s for all suffi-
ciently small δ, then the certified lower box dimension is at least s. In particular, certified
dimension 3 is equivalent to V ≥cδ for all sufficiently small δ.
A.1 The Bush Case
Step 1, assumption. There exists a point p such that m(p) ≥N 1/2.
Step 2, elementary geometry. The δ-neighborhood of p has volume of order δ4; each
tube passing through p contributes a fixed share of its volume in this neighborhood.
Therefore the union volume V is not less than c0m(p)δ3, hence not less than c0N 1/2δ3.
Step 3, substitute the order of N. N is of the same order as δ−3, so V ≥c1δ3/2.
Step 4, exponent reading. δ3/2 corresponds to 4 −5/2, certified lower box dimension
5/2. The ratio of the target lower bound δ to δ3/2 is δ1/2, tending to zero as the scale
refines. This ratio is the object computed in Machine Check 1.
Step 5, source labeling. The geometric inclusion in Step 2 is elementary; the overall
structure corresponds to Wolff’s bush argument.
A.2 Counting Control in the Non-High-Multiplicity Case
Step 6, assumption. For every point x, m(x) < N 1/2.
Step 7, L1 identity. For each tube T, its volume δ3 is fully allocated to the points it
covers. Summing over δ-separated grid cells, with m the cell covering multiplicity, single
cell volume δ4, we obtain
∑︂
x
m(x)δ4 ≥c2Nδ3.
Here c2 is a fixed discount for tube self-overlap, independent of δ. Equivalently, m may
be viewed as a density on δ4-cells.
Step 8, multiplicity compression. From
V ≥
∑︁
x m(x)δ4
max m
we obtain
V ≥c2Nδ3
N 1/2 = c2δ3/2.
This step is multiplicity compression: dividing the total incidence by the maximum mul-
tiplicity loses all second-order information of the multiplicity distribution.
Step 9, source labeling. Step 7 is Fubini-type counting; the division structure of Step
8 corresponds to Wolff’s preprocessing.
45


<!-- page 46 -->

A.3 The Hairbrush Case
Step 10, construction. Fix a tube B. Tubes whose angular distance from B does not
exceed δ are called nearly co-directional tubes of B, and their set is denoted H(B).
Step 11, geometry of the transverse bundle. Each tube in H(B) has axis making angle
at most δ with the axis of B, so its direction falls into the δ-angular neighborhood of B;
projecting each tube in H(B) along the transverse three-dimensional space of B gives
thin cylinders in the transverse space, with cross-sectional area of order δ2 and length
constrained by the length of B.
Step 12, dimensional reduction. The incidence structure of the thin cylinders in the
transverse three-dimensional bundle, after the projection step, reduces to a point-line
incidence problem in the plane, to which Szemer´edi–Trotter type inequalities apply.
Step 13, dichotomy conclusion. Wolff’s original computation gives a dichotomy: either
the nearly co-directional structure degenerates into the bush-favorable case, returning to
Step 1; or the incidence inequality directly yields V ≥c3δ, with exponent 1 exactly 4−3.
Step 14, loss localization. In the computation of Step 13, all exponential loss occurs
in one step: the equivalent replacement of the multiplicity spectrum by its maximum,
of the same type as Step 8. The difference δ1/2 between the bush output δ3/2 and the
hairbrush output δ is completely explained by this step; apart from this, every inequality
in the chain is lossless in the exponent sense.
Step 15, status declaration. This appendix is a re-derivation, not a new proof. The
core reductions of Steps 12 and 13 belong to Wolff’s original structure; the contribution
of this paper is to precisely locate the loss at Step 14, and to fix the arithmetic form of
this location by Machine Check 1.
A.4 Chain Completeness Check Table
Step 2, inequality type geometric inclusion, exponent lossless, source elementary.
Step 7, inequality type counting identity, exponent lossless, source elementary.
Step 8, inequality type multiplicity compression, exponent lossy, loss δ1/2, source Wolff
preprocessing.
Step 12, inequality type incidence inequality, exponent lossless, source Szemer´edi–
Trotter type inequality.
Step 13, inequality type dichotomy reduction, exponent lossless, source Wolff struc-
ture.
Step 14, inequality type multiplicity compression, exponent lossy, same type as Step
8, localization object is the contribution of this paper.
46


<!-- page 47 -->

Appendix B: Master Table of Symbols, Terminology,
and Epistemic Status Labels
B.1 Symbol Table
δ, tube cross-sectional radius and directional separation scale, defined in Chapter 2,
Section 2.1. When distinction is needed, write δtube and δangle; throughout the paper the
default is that the two are equal.
N, number of tubes in a legal family, of the same order as the negative third power
of δ, defined in Chapter 2, Section 2.1.
V , union volume of a tube family, defined in Chapter 2, Section 2.1.
m(x), number of tubes covering point x, defined in Appendix A.
H(B), set of nearly co-directional tubes of tube B, defined in Appendix A.
m, fixed order of a scheme, a positive integer independent of δ, defined in Chapter 3,
Section 3.1.
c(F), m-th order incidence data vector of a legal family F, defined in Chapter 3,
Section 3.1.
Σ, m-th order scheme, a map from realizable incidence data vectors to the real num-
bers, defined in Chapter 3, Section 3.2.
e, output of scheme Σ at counting vector c, defined in Chapter 3, Section 3.2.
em, certified dimension supremum of the m-th order legal scheme class, defined in
Chapter 3, Section 3.2.
ELP, optimal value of the Wolff bookkeeping linear program, defined in Chapter 3,
Section 3.3.
c′, δ-independent constant in the legality definition, defined in Chapter 3, Section 3.2.
ε, fixed positive increment beyond 3, defined in Chapter 5, Section 5.4.
ε∗, gap constant model output, about 0.0586, defined in Chapter 6, Section 6.3.
P, coarse-graining map, surjective and weight-preserving, defined in Chapter 8, Sec-
tion 8.1.
K, information kernel, weight-conserving right inverse of P, defined in Chapter 8,
Section 8.1.
S(σ), information measure, defined in Chapter 8, Section 8.1. Avoidance declaration:
S is an independent symbol and has no relation to the scale δ.
C(K), computational complexity of the kernel, defined in Chapter 8, Section 8.1.
η, efficiency parameter, defined in Chapter 8, Section 8.1.
κ, finite support constant, defined in Chapter 8, Section 8.1.
SLP, bookkeeping extremality conjecture, defined in Chapter 3, Section 3.4. Avoid-
ance declaration: SLP, Svol are conjecture name prefixes and have no relation to the
information measure S(σ).
Svol, fiber-wise volume extremality conjecture, defined in Chapter 4, Section 4.2.
G-9, debt for the optimality certificate of the bookkeeping linear program, registered
in Chapter 3, Section 3.3 and Appendix G.
47


<!-- page 48 -->

B.2 Declaration of Key Symbol Relations
e and ELP differ by a subscript, and their relation must be explicitly declared. ELP is the
optimal value of the linear program obtained by translating the bookkeeping inequality
chain, belonging to the bookkeeping object layer. em is the supremum of the outputs of
all legal m-th order schemes on realizable fibers, belonging to the scheme layer.
The identity version of the weak theorem holds unconditionally: the certified dimen-
sion supremum of the bookkeeping-accessible fixed-order scheme class is identically equal
to ELP. This identity does not depend on SLP, does not depend on Svol, and does not
depend on the specific numerical value of ELP. Bookkeeping-accessible means that the
volume certificate of the scheme can be decomposed into finitely many steps of the Wolff
axiom bookkeeping inequality chain.
Proposition 5.3-A holds unconditionally: ELP ≥3, proved within the bookkeeping
chain by the hairbrush argument. Proposition 5.3-B is conditional on debt G-9: the
optimality certificate that ELP ≤3 (a dual feasible solution or an extremal feasible
configuration satisfying the five types of constraints) has not yet been obtained. Before
G-9 is settled, “the supremum of the bookkeeping-accessible scheme class equals 3” is a
conditional reading.
SLP is the lattice extremality conjecture at the bookkeeping device layer, asserting
that the optimal value of the bookkeeping linear program is attained on lattice-type
configurations within a constant factor. SLP does not by itself support the strong theorem,
nor does it settle G-9. Svol is the fiber-wise volume extremality conjecture at the volume
layer, asserting that for every realizable m-th order counting vector c, there exists a
constant C = C(m, c) ≥1 such that for all sufficiently small δ, there exists a legal family
F satisfying c(F) = c and V (F) ≤Cδ.
Before Svol is proved or disproved, the conditional prefix of the strong theorem cannot
be removed. If Svol is proved, the strong theorem becomes an unconditional theorem;
if Svol is disproved, the premise of the strong theorem is empty, the identity version
of the weak theorem and Proposition 5.3-A still hold unconditionally, but whether the
fixed-order scheme class is rigidly pinned at 3 returns to being an open problem. The
settlement of G-9 and the fate of Svol are mutually independent and are registered in
layers. Certified dimension is always understood in the lower box dimension convention;
a lower box dimension lower bound does not control the Hausdorff dimension upper
bound, and Hausdorff dimension conclusions must be separately bridged.
B.3 Epistemic Status Labels
Objects in the whole paper are registered under seven labels: literature fact, bookkeeping
re-derivation, definition, conjecture, conditional theorem, unconditional theorem, model
output, machine-check evidence. The rules for using labels are as follows.
First, each load-bearing object declares its label when it first appears, and later ref-
erences do not repeat the declaration.
Second, objects with different labels cannot replace each other. A conditional theo-
rem cannot be cited as an unconditional theorem; a model output cannot be cited as a
literature fact; machine-check evidence cannot replace a proof.
Label instance table:
Literature fact, definition: a checkable statement in published literature. Instances:
Besicovitch 1928; Davies 1971; Wolff 1995; Katz– Laba–Tao 2000; Katz–Tao 2002; Dvir
48


<!-- page 49 -->

2009; Guth 2015; Wang–Zahl 2025; Szemer´edi–Trotter 1983; Sz´ekely 1997; Guth–Katz
2015.
Bookkeeping re-derivation, definition: an independent re-derivation of a published
argument, not a new proof. Instance: the whole chain of Appendix A.
Definition, definition: an objectified construction introduced in this paper. Instances:
m-th order incidence data, legal scheme, realizable fiber.
Conjecture, definition: a load-bearing assertion without a known proof. Instances:
SLP, Svol.
Conditional theorem, definition: a complete argument conditional on a conjecture or
debt settlement. Instances: Proposition 5.3-B (conditional on G-9); the strong theorem
of Chapter 5, Section 5.4; the crossing criterion of Chapter 8, Section 8.2 (sufficient
direction, framework-level).
Unconditional theorem, definition: a complete argument depending on no load-bearing
conjecture and no unsettled computational debt. Instances: the identity version of the
weak theorem in Chapter 5, Section 5.3; Proposition 5.3-A.
Model output, definition: a numerical result under explicit assumptions. Instance: ε∗
about 0.0586.
Machine-check evidence, definition: computational readings of a reproducible proto-
col. Instances: Machine Checks 1–4.
Appendix C: Closed-Form Protocols for Machine Checks
1 and 4
Both machine checks are pure arithmetic and require no computational environment.
C.1 Machine Check 1, Exponential Arithmetic of the Bookkeep-
ing Skeleton
Parameters: δ = 2−4, 2−8, 2−12; N = δ−3; bush output V ≥c1δ3/2; target lower bound for
certified dimension 3: V ≥cδ.
δ = 2−4, N = 4096, bush output 2−6, target 2−4, ratio 0.25.
δ = 2−8, N ≈1.68 × 107, bush output 2−12, target 2−8, ratio 0.0625.
δ = 2−12, N ≈6.87 × 1010, bush output 2−18, target 2−12, ratio 0.015625.
Reading: the ratio is δ1/2, strictly tending to zero as the scale refines, confirming that
the bush alone is insufficient to certify 3, and that all exponential loss in the hairbrush
argument is concentrated in the multiplicity compression step, corresponding to Steps 8
and 14 of Appendix A.
C.2 Machine Check 4, Arithmetic of the Gap Constant Model
Base value: loss constant 2 −
√
2 = 0.585786. Divide by channel number 10, obtaining
ε∗= 0.058579, approximately 0.0586.
Full grid of channel numbers, loss constant fixed:
49


<!-- page 50 -->

Channel number 8, ε∗= 0.073223.
Channel number 9, ε∗= 0.065087.
Channel number 10, ε∗= 0.058579.
Channel number 11, ε∗= 0.053253.
Channel number 12, ε∗= 0.048816.
Channel number 13, ε∗= 0.045061.
Channel number 14, ε∗= 0.041842.
Loss constant perturbation, channel number fixed at 10:
−20%, ε∗= 0.046863.
−10%, ε∗= 0.052721.
Base value, ε∗= 0.058579.
+10%, ε∗= 0.064437.
+20%, ε∗= 0.070294.
Noise exponent sensitivity. Model equation: signal εL versus noise σLγ, L the number
of dyadic scales; crossover scale number L∗satisfies L∗= (σ/ε∗)1/(1−γ). Taking σ = 1:
γ = 0.4, L∗≈113.
γ = 0.5, L∗≈291.
γ = 0.6, L∗≈1200.
Reading: ε∗is simply inversely proportional to the channel number, linear in the loss
constant, and the noise exponent only affects the crossover scale number, not the per-
scale signal share. The conditionality of the model’s claim lies precisely here: the value
of ε∗is locked by the channel structure and the loss structure, and the noise exponent
only determines the scale budget under which this value takes effect.
Appendix D: Complete Reproducible Protocol for Ma-
chine Check 3
Specification status declaration.
This appendix is a protocol-level description of
Machine Check 3: it fully specifies the mathematical definitions of the criteria and the
acceptance standards, but does not publicly release in executable form the pseudo-random
number generator and its version, the complete generation rules of the arithmetic-end
candidate pool, and the implementation form of the third-order criterion. The public
release of this executable specification is registered as debt G-10 (Appendix G). Before
G-10 is settled and Machine Check 3 is rerun according to this appendix, the reading
status specified in Section 7.3 (phenomenological indication) takes precedence over any
verification statement in this appendix; the statistical equivalence criterion of D.4 is the
acceptance standard after G-10 is settled, not a description of the current state.
Machine Check 3 is the only one of the four machine checks that cannot be checked
by hand. This appendix gives the protocol and the statistical equivalence criterion. All
angles are in radians, and directions are unit vectors.
50


<!-- page 51 -->

D.1 Construction of the Direction Families
Random end R: uniformly sample candidate directions v on the unit sphere S3 in or-
der, accepting under the condition that the angular distance from all already accepted
directions is at least δ = 0.35; accept until 100 are obtained; random seed 20261004.
Arithmetic end A: take all integer quaternions (a, b, c, d) satisfying a2 + b2 + c2 + d2 ≤
900, i.e. norm not exceeding 30. A four-dimensional ball volume estimate gives a total
number of quaternions of about 4.0 × 106, and after normalization to unit directions the
order of magnitude is unchanged. Hemisphere representatives: for each pair v and −v,
keep only the one with positive first coordinate; if the first coordinate is zero, use the
lexicographic convention. Ordering: increasing norm; within the same norm class, shuffle
by a shuffle seed. Then accept in order by the same greedy δ-separation rule as the
random end, taking the first 100. Three shuffle seeds: 101, 202, 303.
D.2 Definition of the Statistics
Second-order statistic: near-angle pair count, threshold the angular distance not exceed-
ing 2δ = 0.70, counting unordered tube pairs.
Third-order statistic: near-coplanar triple count. For a unit direction triple u, v, w, use
the square root of the determinant of the Gram matrix G, det(G)1/2, as the parallelepiped
volume criterion; those with criterion value not exceeding threshold θ are counted. θ
takes four levels: θ1 = (2δ)4 = 0.2401; θ2 = (2δ)6 ≈0.117649; θ3 = θ1/4 ≈0.060025;
θ4 = θ1/16 ≈0.015006.
D.3 Result Readings
Arithmetic-end construction stability: under three shuffle seeds, the near-angle pair count
ranges from 567 to 570, median 568.5, half-bandwidth 1.5, relative bandwidth 0.26%; the
third-order statistic at the θ2 level ranges from 29315 to 29446, median 29380.5, half-
bandwidth 65.5, relative bandwidth 0.22%.
Comparison of the two families, seeds 20261004 and 101:
Near-angle pairs, 2δ: random end 288, arithmetic end 567, ratio 1.97.
Near-coplanar θ1: random end 58580, arithmetic end 57826, ratio 1.013.
Near-coplanar θ2: random end 29276, arithmetic end 29315, ratio 0.999.
Near-coplanar θ3: random end 7147, arithmetic end 5155, ratio 1.386.
Near-coplanar θ4: random end 1757, arithmetic end 1154, ratio 1.523.
D.4 Statistical Equivalence Criterion
The protocol claims that reproduction in any standard numerical environment should
give statistically equivalent results. Its operational criterion is defined as follows: for the
arithmetic end under three shuffle seeds, the deviation of each count from its median does
not exceed 0.5%; for the random end when the seed is changed but the distribution and
acceptance rule are not changed, the expected readings of the second- and third-order
statistics fall within a ±2% band centered on this table. A reproduction that does not
51


<!-- page 52 -->

satisfy this criterion is regarded as a protocol not reproduced, rather than the reading
being disproved.
D.5 Registration of Known Bias Sources
Integer quaternion directions with norm truncation 30 have a normalized distribution on
S3 that is not uniform: there is measure concentration for rational slope low-height direc-
tions, and this non-uniformity is a constructive artifact rather than sampling error. Its
influence is already partly visible: under the strict threshold, the arithmetic end has fewer
near-coplanar triples than the random end, with ratios 1.386 and 1.523, consistent with
the naive expectation that lattice directions are more regular and less near-coplanar. This
paper does not correct this bias, because the function of Machine Check 3 is to indicate the
threshold-dependent form of distinguishability, not to give a distribution representative
of the arithmetic end; any use that extrapolates the arithmetic-end readings to general
lattice-family conclusions must first perform bias correction. This bias is registered as a
debt.
Appendix E: Precise Formalization of Load-Bearing
Conjectures and Dependency Graph
Chapter 3 verbally described the bookkeeping linear program. This appendix gives its
precise objects and complete statements of the load-bearing conjectures, and explicitly
writes out the correct role of the lemma in the fixed-order scheme class supremum theo-
rem.
E.1 Variables and Constraints of the Linear Program
Six types of variables, all nonnegative, depending on the legal family F:
xT, volume credit allocated to a single tube T, with T running over F, N in total.
xp, incidence credit allocated to point p, with p running over a finite δ-separated net
covering the union.
xB, credit allocated to a hairbrush structure B, with B running over choices of a fixed
hairbrush in F, N in total.
xG, credit allocated to a bush core G, with G running over high-multiplicity points
and their δ-neighborhoods.
yp,T, slack variables for point-tube incidence indicators, with p, T such that T covers
p.
zS, multiplicity spectrum variables, with S a fixed bin of the hairbrush multiplicity
spectrum.
Five types of constraints:
First, single-tube volume constraint: for each T, xT ≤c1δ3. c1 is the tube self-overlap
discount, consistent with Step 7 of Appendix A.
52


<!-- page 53 -->

Second, point-multiplicity constraint: for each p, ∑︁
T yp,T ≤m(p), and the converted
form xp ≤c2m(p)δ4.
Third, incidence inequality constraint: for all tube subsets and point subsets, the
aggregation of y satisfies a Szemer´edi–Trotter type linear form.
Fourth, subadditivity constraint: ∑︁xT +∑︁xp +∑︁xB +∑︁xG ≤c3V . c3 is the union
subadditivity constant.
Fifth, multiplicity spectrum consistency constraint: the moments of zS equal the list
values of c(F).
Objective: maximize e such that the total credit is not less than c′δ4−e. c′ is allowed to
depend on the scheme and the counting vector but not on δ. The optimal value is denoted
ELP. The computation of the bookkeeping skeleton indicates ELP = 3: attainability
has been proved within the bookkeeping chain (Proposition 5.3-A), and optimality is
registered as debt G-9 (Appendix G); for the layered statement see Chapter 3, Section
3.3 and Chapter 5, Section 5.3.
E.2 Complete Statements of the Load-Bearing Conjectures
Bookkeeping extremality conjecture SLP. There exists a constant C ≥1 such that the
optimal value of the linear program of E.1 is attained on lattice-type configurations within
a factor C: for all sufficiently small δ, the linear program value of the lattice-type input
is not less than ELP/C. Lattice-type configurations mean tube axis directions form a
lattice direction set of rational slopes truncated by height, tube positions are integer
lattice translations so that tubes in the same cluster intersect pairwise transversely, and
then truncate by angular separation into a legal family. SLP is an extremality assertion
at the bookkeeping device layer, and does not concern the extremality of the true union
volume within any realizable counting-vector fiber.
Fiber-wise volume extremality conjecture Svol. For every fixed order m, for every
realizable m-th order counting vector c, there exists a constant C = C(m, c) ≥1 such
that for all sufficiently small δ, there exists a legal family F satisfying two conditions:
first, c(F) = c; second, V (F) ≤Cδ. The constant C is allowed to depend on m and c, but
not on δ, and not on the choice of F. Since the Wolff argument in four dimensions gives
a union volume lower bound V (F) ≥c0δ for all legal families, where c0 is independent
of δ, Svol essentially asserts that within that fiber there exists a legal family whose union
volume is of the same order as δ.
Combining Svol with the Wolff lower bound gives the conclusion that the union vol-
ume in the corresponding fiber is of the same order as δ, i.e. the sharpness of the Wolff
bound on the corresponding subclass. This sharpness concerns only the lower box dimen-
sion certification convention. A lower box dimension lower bound does not control the
Hausdorff dimension upper bound. The four-dimensional Kakeya conjecture requires the
Hausdorff dimension of the relevant set to equal 4. Svol neither directly gives Hausdorff
dimension equal to 4, nor directly disproves it. If the limit set of the family constructed
by Svol has Hausdorff dimension less than 4, then it contradicts the four-dimensional
Kakeya conjecture; if the Hausdorff dimension of its limit set is still 4, then the two are
compatible. At present there is no known construction achieving the fiber-level V of the
same order as δ required by Svol, nor any known result excluding its existence.
53


<!-- page 54 -->

E.3 Correct Role of Lemma E.1
Lemma E.1. Let f be a continuous map on a compact subset of a finite-dimensional
vector space. Then its image is bounded; if f is piecewise linear and the compact subset
is a polyhedron, then the image is a bounded polyhedron.
Proof sketch: the continuous image of a compact set is compact, hence bounded in
the Hausdorff topology. In the piecewise linear case, the image is the union of finitely
many linear images, and the image of a bounded polyhedron under a linear map is still
a bounded polyhedron.
This lemma plays only a remark role in the fixed-order scheme class supremum the-
orem: a fixed-order scheme is a fixed map on finite-dimensional counting vectors, whose
domain is a compact polyhedron, so the output e is a well-defined bounded real number.
Boundedness only says that e is a real number, not whether e can be greater than 3.
Legality is what restricts whether e can be compatible with the volume lower bounds of
all families in the fiber. The certified upper bound is determined jointly by the legal-
ity definition, the fiber-wise condition of Svol, and the optimal value of the bookkeeping
linear program.
E.4 Dependency Graph and Fate Table
The strong theorem uses Svol in exactly one place: after assuming for contradiction an
output e > 3, take the family given by Svol in that fiber with volume not exceeding Cδ,
and contradict the volume lower bound required by legality. The constant C of Svol enters
only the constant comparison in the contradiction, not the exponent level. The identity
version of the weak theorem does not depend on SLP, does not depend on Svol, and does
not depend on the specific numerical value of ELP; Proposition 5.3-A does not depend
on any conjecture; Proposition 5.3-B is conditional on G-9, and after G-9 is settled the
numerical reading of the weak theorem becomes unconditional.
Fate table:
SLP proved: lattice extremality at the bookkeeping device layer holds, and ELP is
attained on lattice-type inputs within a constant factor. G-9, Svol, and the strong theorem
status are unchanged.
SLP disproved: lattice extremality at the bookkeeping device layer fails, and the
identity version of the weak theorem and Proposition 5.3-A still hold. G-9, Svol, and the
strong theorem status are unchanged.
G-9 settled (obtaining a dual feasible certificate or an extremal feasible configura-
tion satisfying the five types of constraints): Proposition 5.3-B becomes unconditional,
and “the supremum of the bookkeeping-accessible scheme class equals 3” becomes an
unconditional theorem. SLP, Svol, and the strong theorem status are unchanged.
G-9 not settled: Proposition 5.3-B retains its conditional status, and “the supremum
of the bookkeeping-accessible scheme class equals 3” retains its conditional reading. The
rest is unchanged.
Svol proved: the strong theorem becomes an unconditional theorem, and the certified
dimension supremum of any fixed-order legal scheme equals 3. G-9 status unchanged.
Svol disproved: the premise of the strong theorem is empty, and its statement is true
but without content; the identity version of the weak theorem and Proposition 5.3-A still
hold. Whether the entire fixed-order scheme class is rigidly pinned at 3 returns to being
an open problem. G-9 status unchanged.
54


<!-- page 55 -->

Unconditional status of the identity version of the weak theorem and Proposition
5.3-A: they do not depend on SLP, Svol, or G-9, and always hold.
Svol partially proved, only a weakened version V ≤Cδ1−ε0: this can kill schemes
outputting at least 3 + ε0, and the strong theorem is weakened correspondingly to a
version conditional on this weakened version.
Appendix F: Literature Fact Checklist
This appendix registers literature facts, places of use, and verification status item by
item. All sources are publicly available.
Besicovitch 1928, Mathematische Zeitschrift 27(1), 312–320. Fact used: existence of a
measure-zero set containing every direction. Place of use: Chapter 1, Section 1.1. Status:
verified, journal publication.
Davies 1971, Proceedings of the Cambridge Philosophical Society 69(3), 417–421. Fact
used: planar Kakeya set dimension two. Place of use: Chapter 1, Section 1.1. Status:
verified, journal publication.
Wolff 1995, Revista Matem´atica Iberoamericana 11(3), 651–674. Facts used: four-
dimensional 5/2 lower bound; hairbrush and bush argument structure. Places of use:
Chapter 1, Section 1.1; Chapter 2, Section 2.3; Appendix A. Status: verified, journal
publication; Appendix A is a re-derivation, not a replacement.
Szemer´edi–Trotter 1983, Combinatorica 3(3–4), 381–392. Fact used: point-line inci-
dence inequality. Places of use: Chapter 2, Section 2.3; Chapter 3, Section 3.3; Machine
Check 2. Status: verified, journal publication.
Katz– Laba–Tao 2000, Annals of Mathematics (2) 152(2), 383–446. Fact used: positive
advance beyond 5/2 in three dimensions, two-ends condition. Place of use: Chapter 1,
Section 1.1. Status: verified, journal publication.
Katz–Tao 2002, Journal d’Analyse Math´ematique 87, 231–263. Fact used: subsequent
three-dimensional advance. Place of use: Chapter 1, Section 1.1. Status: verified, journal
publication.
Dvir 2009, Journal of the American Mathematical Society 22(4), 1093–1097. Fact
used: finite-field Kakeya full dimension, polynomial method. Places of use: Chapter 8,
Section 8.4; Chapter 9, Section 9.2. Status: verified, journal publication.
Guth 2015, Mathematical Proceedings of the Cambridge Philosophical Society 159(3),
459–469. Fact used: polynomial partitioning version for families of varieties. Places of
use: Chapter 8, Section 8.4; Chapter 9, Section 9.3. Status: verified, journal publication.
See note below.
Wang–Zahl 2025, arXiv:2502.17655. Fact used: complete solution of the three-dimensional
Kakeya conjecture. Places of use: Chapter 1, Section 1.1; Chapter 8, Section 8.4; Chapter
9, Section 9.4. Status: preprint, not yet journal peer reviewed; the wording “announced
a complete solution” in the main text is commensurate with this status.
Sz´ekely 1997, Combinatorics, Probability and Computing 6(3), 353–358. Fact used:
crossing-number method in incidence geometry. Place of use: Chapter 2, Section 2.3.
Status: verified, journal publication.
Note 1, original source of the point-set form of polynomial partitioning. The original
source of the point-set polynomial partitioning method is the work of Guth and Katz
55


<!-- page 56 -->

on the planar Erd˝os distinct distances problem, preprint arXiv:1011.4105 made public in
2010, formal paper published in Annals of Mathematics (2) 181 (2015), 155–190. Guth
2015’s varieties version is a subsequent generalization. The context in which Chapter 9,
Section 9.3 uses polynomial partitioning is partitioning point sets by algebraic hypersur-
faces, which directly corresponds to that original construction. This correction does not
affect the factual assertion of Chapter 9 itself.
Note 2, discipline for using the Wang–Zahl preprint. This work is a 2025 preprint. The
use of it in this paper is limited to two types: as the historical scale fact of “announced
solution”, and as the method-form description of “convex-set volume estimates and multi-
layer induction”. Any reading that takes details of this work as a premise of a conditional
theorem in this paper does not hold. No proposition in this paper is conditional on this
work.
Appendix G: Debt and Open Problem Registry
Convert open boundaries into registration format, with coordinates precise to the asser-
tion level.
G.1 Debt Registry
This list has eleven items, divided into two layers according to whether they are load-
bearing. Load-bearing layer: G-9 is a load-bearing computational debt, whose status
directly determines the epistemic status of the numerical reading of the weak theorem
in Chapter 5; G-1 and G-8 are subsidiary registrations of the load-bearing conjectures
SLP and Svol, respectively. Non-load-bearing layer: G-2 to G-7, G-10, and G-11 affect
evidence completeness, protocol reproducibility, and interface clarity, and do not enter
any theorem proof chain.
G-1, coordinate: SLP, Chapter 3, Section 3.4.
What is missing: proof of lattice
extremality. Current status: load-bearing conjecture at the bookkeeping device layer; no
known proof route is registered as completed. Repayment path: first prove the weakened
version containing only the incidence inequality segment, then attack the hairbrush joint
constraint segment.
G-2, coordinate: Appendix D.5. What is missing: bias correction of the arithmetic-
end distribution. Current status: norm truncation artifact registered but not corrected.
Repayment path: extrapolate with multiple height truncations, or replace lattice direc-
tions with equidistributed points on a homogeneous space.
G-3, coordinate: Machine Check 3. What is missing: only four criterion levels, a single
δ level, a single scale 100. Current status: readings are evidence, not proof. Repayment
path: refine δ to more than three levels, double the threshold levels, increase the scale to
300, and test the robustness of the criterion in Appendix D.4.
G-4, coordinate: Chapter 8, Section 8.2. What is missing: complete proof of the
existence of the information kernel. Current status: only a proof sketch. Repayment
path: expand “positivity of the spectral gap gives a harmonic representative” into a
complete compactness plus variational argument.
56


<!-- page 57 -->

G-5, coordinate: Chapter 8, Sections 8.1–8.2. What is missing: two framework-level
conventions, spectral gap translation and η calibration. Current status: not calibrated;
framework conclusions are valid only within the framework. Repayment path: complete
the calibration on a one-dimensional solvable model, or prove it cannot be calibrated and
downgrade the framework status.
G-6, coordinate: Chapter 6, Section 6.2, Assumption 1. What is missing: item-by-
item argument for the independence of the ten channels. Current status: operational
enumeration given, independence only declared.
Repayment path: give a correlation
test or constructive counterexample for each pair of channels; the inverse-proportional
influence of channel number changes on ε∗has been quantified.
G-7, coordinate: Appendix F, Note 1. What is missing: citation precision of Guth
2015. Current status: located, modification suggestion given. Repayment path: in Chap-
ter 9, Section 9.3, cite or jointly cite the original point-set partitioning work of Guth–Katz.
G-8, coordinate: Svol, Chapter 4, Section 4.2.
What is missing: construction or
disproof of lattice-type volume extremal families.
Current status: no known family
achieves V of the same order as δ, and sharpness has not been disproved; the known
four-dimensional lower bound is exactly 3. Repayment path: first construct an approx-
imate extremal family with V ≤Cδ1−ε0; the weakened version already suffices to kill
schemes outputting at least 3 + ε0, then attack the exact version.
G-9, coordinate: optimality of ELP, Chapter 3, Section 3.3 and Chapter 5, Section
5.3. What is missing: a dual feasible certificate for the bookkeeping linear program, or an
(abstract or real) extremal feasible configuration satisfying the five types of constraints
such that the total credit is capped at order δ. Current status: ELP ≥3 has been proved
within the bookkeeping chain (Proposition 5.3-A); no known certificate for ELP ≤3. Re-
payment nature: computational debt; it cannot be filled by adding intermediate lemmas,
but only by the certificate or the configuration itself. Settlement consequence: Propo-
sition 5.3-B becomes unconditional, and “the supremum of the bookkeeping-accessible
scheme class equals 3” becomes an unconditional theorem; the statuses of SLP and Svol
are unaffected.
G-10, coordinate: executable specification of Machine Check 3, Chapter 7, Section 7.3
and Appendix D. What is missing: public release in executable form of the pseudo-random
number generator and its version, the complete generation rules of the arithmetic-end can-
didate pool, and the precise implementation form of the third-order criterion. Current
status: Appendix D contains a protocol-level description; the front matter has registered
its status; absolute readings of independent reproduction have a bias bandwidth. Repay-
ment path: publicize the specification and rerun according to Appendix D, updating the
table values of Section 7.2; before rerunning, the readings of Machine Check 3 remain
phenomenological indications and do not enter any proof chain.
G-11, coordinate: series self-citations [12]–[15], references and Chapter 1, Section 1.4.
What is missing: external confirmation of bibliographic parseability.
Current status:
the citation markers in the main text have been assumed by Chapter 1, Section 1.4;
the bibliographic format and author fields have been corrected; DOI parseability awaits
machine check, does not determine life or death, and does not affect the structural layer.
Repayment path: remove this item after external parsing confirmation.
57


<!-- page 58 -->

G.2 Structural Survival List
The following objects remain completely valid after deleting all cases, literature corrob-
orations, and series self-citations:
The step-by-step inequality chain of Appendix A, whose literature dependence is only
source labeling; after deletion, the re-derivation itself is still a re-derivation.
The linear program objects, dependency graph, and fate table of Appendix E.
The closed-form arithmetic of Machine Checks 1, 2, and 4 of Appendix C.
The protocol and reading registration of Machine Check 3 of Appendix D, which has
zero dependence on literature.
The statements of SLP and Svol.
The unconditional status of the identity version of the weak theorem and Proposition
5.3-A in Chapter 5, Section 5.3.
The strength declaration of Svol in Chapter 4, Section 4.2 and the conditional strong
theorem structure in 4.4.
The weakest links are SLP, Svol, G-9, and the framework-level convention G-5. Any
change in the fate of these four directly rewrites the epistemic status of Chapter 5 and
Chapter 8, but does not touch any arithmetic of the bookkeeping layer and the machine-
check layer.
G.3 Problem List and Survival List
Problem list: G-1 to G-11, eleven items.
Survival list: seven items.
The two lists
need not have equal length—equal length was never a registration requirement; each
debt must anchor at least one independent surviving structure. G-9 is anchored to the
bookkeeping linear program objects and the identity structure of Chapter 5, Section 5.3;
G-10 is anchored to the protocol of Appendix D; G-11 is anchored to the series interface
of Chapter 1, Section 1.4.
58
