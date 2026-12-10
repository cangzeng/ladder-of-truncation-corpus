

<!-- page 1 -->

The Ladder of Truncation A: A Unified Criterion for
Hard Truncation, Soft Truncation, and
Meta-Truncation
Zhou Changzheng, Zhou Ziqing
Email: ziqing-zhou@outlook.com
October 5, 2026
Abstract
This paper establishes a ternary taxonomy of truncation phenomena within the
framework of constraint networks. Truncation is defined as a discrete event in which
a legal extension on a hierarchy chain fails, and is divided into three types according
to the failure mechanism: hard truncation corresponds to the irreversible loss of
structural axioms, soft truncation to the exhaustion of descriptor resolution, and
meta-truncation to the halting of self-referential systems. The paper has two main
results. Theorem 1 gives a unified truncation criterion: under the two axioms of
information conservation and computability, the three types of truncation share the
same diagnostic event—after one step of extension, the admissible spectral gauge
is violated; the three types of truncation correspond to three ways in which the
gauge is violated, namely, failure of the numerical clause with the reading jumping
to zero, failure of the numerical clause with decay to a plateau after subtracting the
scale baseline, and failure of the atomicity clause. Theorem 2 gives residual con-
densation in a conditional form: assuming that the family of faithful substructures,
the set of weight-preserving operations, and the information metric satisfy mono-
tonicity and intersection-closure conditions, and that the residual-closure clause
holds, then truncation condenses a residual structure at the truncation point, sat-
isfying rigidity, channel uniqueness, and canonicity; the information metric itself is
not constructed, and only its structural conditions are used. The paper also gives
a standard operating procedure for tomography, organizing truncation diagnosis
into a four-step protocol: network construction, invariant determination, proof of
indistinguishability, and ceiling inference, together with descriptions of key algo-
rithms. The definitions are self-contained, and the core mathematical facts can be
traced back to classical literature; the choice of spectral objects, the scale baseline,
and the budget are operational inputs, and numerical readings do not constitute
cross-encoding invariants.
Keywords: truncation; constraint networks; spectral gap; admissible spectral gauge;
scale baseline; Hurwitz theorem; Kakeya conjecture; self-reference paradox; information
conservation
1


<!-- page 2 -->

1
Introduction: Truncation Is Not a Boundary but
a Phase Transition
1.1
The Illusion of the Infinite Ladder
Mathematical constructions appear naturally open upward. The Cayley–Dickson dou-
bling process starts from the real numbers and successively generates the complex num-
bers, the quaternions, and the octonions; formally, one can continue writing sedenions
and even higher-dimensional algebras. In axiomatic set theory, a larger universe can be
constructed above a universe. Above rules, it seems that meta-rules can always be set
up.
We call this default picture the “illusion of the infinite ladder”: it mistakes the
endogenous evolution of an open structure for infinite extension in a fixed space.
The history of mathematics repeatedly gives contrary evidence. Hurwitz proved in
1898 that, over the real field, there are up to isomorphism only four finite-dimensional
normed division algebras: the real numbers, the complex numbers, the quaternions, and
the octonions. The Cayley–Dickson construction does not continue upward at the sede-
nions; instead a qualitative change occurs: a large number of zero divisors appear, and
divisibility, alternativity, and multiplicativity of the norm are lost simultaneously. The
ladder is not artificially halted after being built to a certain height; rather, the construc-
tion itself encounters an insurmountable obstruction.
The same rigid termination is found throughout branches of mathematics. Besicovitch
sets carry all directions with zero measure, and their higher-dimensional counterpart still
constrains the boundary of geometric measure theory. In the four-dimensional Kakeya
problem, the best dimension lower bound that purely combinatorial counting methods
can certify has long stagnated at three; the three-dimensional case was only recently
completely solved by Wang and Zahl, while four and higher dimensions remain open.
Formal systems cannot express their own truth predicate internally, and the categorical
form of the diagonal argument is uniformly characterized by Lawvere’s fixed-point theo-
rem. These facts belong to mutually non-citing literary traditions, yet they share a set
of disturbing parallel structures: the terminations are all irreversible; each termination
point condenses a residual structure; and every historical attempt to cross the termination
point has, without exception, required resources outside the language of that level.
The task of this paper is to provide a unified taxonomy and diagnostic protocol for
this group of parallel phenomena. We do not claim that these phenomena are “essentially
the same”—Section 7 will define the precise scope of the unification in a dedicated clause;
what we claim is that they can be diagnosed by the same instrument.
1.2
Truncation, Boundary, and Limit
Three concepts must be strictly distinguished. A boundary is a closed point of the domain,
usually approachable from the interior by a limiting process; a limit is an asymptotic
target in the same space, approachable arbitrarily closely by a sequence; truncation, by
contrast, is a discrete event on a hierarchy chain: there exists a finite integer k∗such
that the (k∗+ 1)-st level is not a legal extension.
The core features of a truncation
point are discreteness and irreversibility—there is no continuous path connecting the
pre-truncation and post-truncation regimes. Mistaking truncation for a boundary or a
2


<!-- page 3 -->

limit is the epistemological root of the illusion of the infinite ladder: to acknowledge
truncation is to acknowledge the existence of the obstruction itself; to acknowledge only
a boundary downgrades the obstruction to a temporary lack of resources.
1.3
Axiomatic Basis and Structure of the Paper
This paper accepts two constraints as axioms. First, information conservation: no evolu-
tion or composite map may send two distinguishable states to indistinguishable outputs,
and the state history must remain reconstructible. Second, computability: the dynamics
of the system must be approximable by a finite description in finitely many steps. The
two axioms are the minimal requirements for “a structure to be talkable about, traceable,
and acknowledged as existing”; they presuppose no physical laws.
Section 2 establishes the spectral representation of constraint networks and introduces
spectral objects, the scale baseline, and the admissible spectral gauge. Section 3 gives
formal definitions of the three types of truncation. Section 4 proves the unified truncation
criterion. Section 5 gives the residual condensation proposition in conditional form. Sec-
tion 6 gives the four-step diagnostic protocol and descriptions of key algorithms. Section
7 registers open problems and honest boundaries.
The honest boundaries of this paper are declared already in the introduction: this
paper does not prove any new case of any external unsolved conjecture; all numerical
criteria appearing in the text are operational definitions, and their scope of applicability
is marked item by item by conditional statements; the three case prototypes serve only
to corroborate the conclusions of this paper, and deleting the cases does not affect the
validity of the definitions and theorems.
2
Spectral Representation of Constraint Networks
2.1
Weighted Constraint Networks and Exhaustive Sequences
Definition 2.1 (Weighted constraint network and exhaustive sequence).
A
weighted constraint network is a triple W = (V, E, ω): V is a finite node set; E ⊆V × V
is a constraint edge set; ω : E →R+ is a positive weight function, and the total weight
∑︁ω(e) is finite. Nodes carry information units, edges carry constraint relations, and
weights carry constraint strengths.
Encoding is not unique. The same object may yield different networks under different
encodings; therefore any numerical reading that depends on a specific encoding must
simultaneously register the encoding rule, the source of the weights, and the error range.
Readings without such registration have only the status of operational examples and do
not enter theorem statements.
For infinite objects, take an exhaustive sequence {Wk} consisting of finite constraint
networks, where k belongs to a discrete hierarchy index set. The sequence is “exhaustive”
in the sense that for each finite level, Wk is a finite description of the original object at that
level; the single-adjustability, covering property, and limiting behavior of the hierarchy
index are given by the specific object, and this framework does not presuppose that all
objects have the same exhaustive mode.
3


<!-- page 4 -->

Between adjacent networks, a family of connecting maps {ιk : Wk →Wk+1} must
be fixed. Each ιk must be explicitly declared as an embedding, a quotient map, or a
more general weight-preserving linear map, and its domain, image, kernel, and weight-
preserving conditions must be registered. All spectral comparisons, normalized readings,
and spectral gauge tests are carried out under the declared ιk; spectral comparisons
without a declared connecting map are regarded as assertions outside the framework and
do not enter adjudication. If ιk is an embedding, then the lower-level quadratic form can
be pulled back along ιk, and cross-dimensional spectral readings are handled according
to the normalization clause of Definition 2.3; if ιk is a quotient map, then the degrees
of freedom that are quotiented out must also be registered; otherwise it is forbidden to
compare a lower-level spectral gap directly with a higher-level spectral gap.
2.2
Laplacian Matrix and Spectral Gap
Definition 2.2 (Laplacian matrix and spectral gap). The combinatorial Laplacian
matrix of W is LW = D −A, where A is the weighted adjacency matrix and D is the
weighted degree diagonal matrix. LW is positive semidefinite, and its eigenvalues are
denoted by 0 = λ1 ≤λ2 ≤· · · . When the number of nodes is at least two, λ2(LW) is
called the spectral gap of W, written ∆(W). ∆(W) > 0 if and only if W is connected;
∆(W) is the algebraic connectivity of the weighted graph.
If W is disconnected, by
convention ∆(W) = 0. If V is a single point, λ2 does not exist and the spectral gap is
undefined; such degenerate cases must be registered as “undefined” in the hierarchy chain
and must not be replaced by 0, 1, or any other numerical value. If the hierarchy chain
allows disconnected intermediate states, the spectral object table must state whether
such an intermediate state still carries the connectivity signature.
2.3
Spectral Form of Information Conservation and the Admis-
sible Spectral Gauge
Convention 2.1 (Spectral translation convention). Let T : W →W ′ be a one-
step extension or coarse-graining operator, and let ηspec(T) be the spectral loss budget
calibrated by the operator. In this framework, the reading of information loss in spectral
coordinates is defined by
∆(W ′) ≥∆(W) −ηspec(T).
This inequality is the definition of the budget, not a theorem to be proved. Its scope is
limited to same-dimensional coarse-graining or the case of a declared embedding map;
cross-dimensional extension readings are governed by the normalization clause of Defini-
tion 2.3. If W and W ′ have different numbers of nodes and no embedding or quotient
map has been declared, then ∆(W ′) and ∆(W) must not be substituted directly into
the above inequality; in that case only the normalized spectral objects and scale baseline
of Definition 2.3 may be used. ηspec(T) is an operational input, not a protocol output;
its calibration must be explicitly registered in the adjudication dossier. Convention 2.1
does not assert a quantitative correspondence between the spectral gap and any external
information measure; it only specifies the reading of “spectral loss budget” internal to
this framework.
4


<!-- page 5 -->

Definition 2.3 (Spectral object, admissible spectral gauge, and forbidden
spectral region). Given a hierarchy chain {Wk} and a family of connecting maps {ιk}.
The spectral object S is chosen from the spectral object table according to the object
type:
(1) The graph Laplacian spectral gap ∆, as the carrier of the connectivity signature;
(2) The minimum singular value σmin of a family of action operators, as the carrier of
the structural-axiom signature;
(3) The atomicity of the spectral counting measure, as the carrier of the self-reference
signature. The spectral counting measure means the counting measure of the discrete
spectrum of the chosen operator: each spectral value is assigned its multiplicity; if a
continuous spectrum appears, the counting measure contains a continuous part.
Each hierarchy chain must be given a per-link normalization budget ∆min > 0 and
a spectral-object scale baseline bk > 0. The baseline bk is the natural scaling law of
the spectral object under failure-free extension and must be explicitly registered. For
example, for a cycle chain one may take bk = ∆(Ck); for a hypercube chain one may
take bk = ∆(Qk). The baseline is not a fitted value inferred from data, but a scaling
declaration of the hierarchy chain under the assumption of failure-free extension; if only
an asymptotic estimate can be given, the estimation error and the scope of applicability
must also be registered. The normalized spectral reading is defined as
Snorm(Wk) = S(Wk)/bk,
when S is numerical;
when S is of measure type, the normalized reading is recorded as the atomic/continuous
decomposition of the measure, and no single numerical value is forcibly assigned.
The admissible spectral gauge consists of clauses activated according to object type:
(1) Numerical clause: if the chosen spectral object is numerical, then it is required
that
Snorm(Wk+1) ≥∆min,
and that the relative decay
Snorm(Wk+1) −Snorm(Wk) ≥−ηspec(ιk)
does not exceed the normalized loss budget calibrated for that link. The former is the
absolute resolution threshold, and the latter is the per-link relative loss threshold; both
are registered simultaneously, and the stricter one prevails in adjudication.
(2) Atomicity clause: if the chosen spectral object is of measure type, then it is
required that the spectral counting measure contain no continuous part; if the measure
decomposes as S = Satom + Scont, then it is required that Scont = 0. If the spectral object
has both numerical and measure readings, then both clauses are tested simultaneously.
Violation of any activated clause means that the extension falls into the forbidden
spectral region. The forbidden spectral region is relative to the given spectral object,
budget ∆min, baseline bk, and family of connecting maps {ιk}; a “forbidden spectral
region” detached from these registered items does not constitute an adjudicable object
within this framework. The admissible spectral gauge is a condition at the gauge level,
not a classification of residual content; it only specifies the test clauses that the spectral
object must satisfy after one step of extension, and makes no existence assertion about
the structure after truncation.
Remark 2.1 (Status distinction). Convention 2.1 is a definitional convention and
does not bear a provability burden; Definitions 2.1–2.3 are encoding and adjudication
5


<!-- page 6 -->

clauses; classical graph-theoretic conclusions that ∆(W) > 0 is equivalent to connectivity
and that ∆(W) is the algebraic connectivity are externally established facts and may
be used as anchors when cited, but they do not automatically legitimize the choice of
spectral object. The choice of spectral object and the registration of the baseline bk are
operational inputs, and their honesty is constrained by subsequent use boundaries. Any
numerical conclusion that holds only under a specific weight, a specific baseline, or a
specific connecting map has only operational meaning under that encoding and does not
constitute a cross-encoding invariant.
Remark 2.2 (Cross-dimensional, degenerate, and natural scaling). In cross-
dimensional extension, if ιk is not declared, then ∆(W ′) and ∆(W) lie in spaces of different
dimensions, and the Rayleigh quotients cannot be compared directly; in this case the
original inequality of Convention 2.1 is forbidden, and only the normalized reading of
Definition 2.3 may be used. The spectral gap of a single-point graph or the empty graph
is undefined and must be registered as “undefined”. For a disconnected graph, ∆= 0; if
the intermediate state is not a failure but an encoding choice, this must be stated in the
spectral object table. The numerical clause of Definition 2.3 subtracts the baseline bk in
order to distinguish “legal extension but the spectral object naturally becomes smaller
due to scale” from “extension failure causing abnormal decay of the spectral object.” If
for a hierarchy chain one can prove that bk is exactly the scaling law under failure-free
extension, then the normalized reading of a legal extension should remain on a plateau
not lower than ∆min; if bk is only an asymptotic estimate, then the calibration of ∆min
must include the estimation error, and the adjudication sheet must register the source
of that error. A spectral-decay adjudication without baseline registration or without an
error declaration does not constitute a Type-S adjudication.
Remark 2.3 (Selection discipline for the spectral object table). The same
hierarchy chain may exhibit different signature visibilities under different spectral objects.
When choosing a spectral object, two disciplines must be followed: first, the spectral
object must match the failure mechanism to be tested—connectivity failure takes the
graph Laplacian spectral gap, structural-axiom failure takes the minimum singular value
of the family of action operators, and self-reference failure takes the atomicity of the
spectral counting measure; second, if the initially chosen spectral object does not trigger
a signature while truncation evidence exists through an independent channel, then the
spectral object must be reselected according to the spectral object table, and the reason
for reselection, the old object reading, and the new object reading must be registered
in the adjudication dossier. It is forbidden, without registration, to interpret “a certain
spectral object does not trigger” as “no truncation.”
3
Formal Definitions of the Three Types of Trunca-
tion
This chapter gives formal definitions of the three types of truncation on the basis of the
spectral representation of constraint networks. Each definition consists of three parts:
operational criterion, spectral signature, and conditional depth and applicability bound-
ary. The operational criterion is used to identify the truncation event, and the spectral
signature is used to read off the failure form under the admissible spectral gauge. The
6


<!-- page 7 -->

three definitions share the same diagnostic event level: after one step of extension, the
admissible spectral gauge is violated. This chapter does not claim that the three types
of residues are isomorphic to one another, nor that the cases are the problems; the cases
serve only a prototype corroboration function.
3.1
Hard Truncation (Type-H)
Definition 3.1 (Hard truncation). Hard truncation is the irreversible loss of a struc-
tural axiom in a discrete transition: the extension rule at some level causes an axiom
that defines the core identity of the system to fail, and the failure is irreparable within
the system.
The operational criterion is the irreparability of the axiom loss: there is no finite-
step repair operation internal to the system that makes the failed axiom again a legal
constraint of the hierarchy chain. If an external framework input restores the system,
that restoration does not belong to the internal extension of the original hierarchy chain
and does not change the hard-truncation adjudication. Irreparability must be argued
case by case and cannot be inferred from the spectral signature alone.
The spectral signature selects the carrier spectral object according to the spectral
object table of Definition 2.3′. If the loss of a structural axiom is represented in the
encoding as a breakdown of invertibility of a family of action operators, then the carrier
spectral object is the minimum singular value σmin of the family of action operators.
Its signature is failure of the numerical clause with the reading jumping to zero: there
exists a positive number c such that σmin(Wk) ≥c while σmin(Wk+1) = 0, and this zero
is a discrete jump rather than a continuous approach. If in some encoding the loss of a
structural axiom is equivalent to loss of connectivity, then the carrier spectral object may
be the graph Laplacian spectral gap ∆; its signature is ∆(Wk+1) = 0, and there exists
a positive number c such that ∆(Wk) ≥c. The two readings do not replace each other.
The choice of spectral object must match the failure mechanism and must be registered
according to the selection discipline of Definition 2.3′.
A positive graph Laplacian spectral gap only shows that the indicator graph is con-
nected; it does not exclude nontrivialization of the kernel of the action operator. There-
fore, a hard-truncation adjudication must not be denied merely because the connectivity
spectral signature does not trigger; likewise, when the action-operator spectral signature
triggers, the case-by-case argument for irreparability must not be skipped.
Conditional depth declaration.
The “irreversibility” of hard truncation is relative
to the given hierarchy chain and the given internal operation set. If resources outside
the hierarchy language are allowed, the failed axiom may be replaced or reconstructed
in a new framework, but that process does not belong to the legal extension of the
original hierarchy chain and therefore does not constitute a counterexample to the hard-
truncation adjudication. The spectral signature is a reading of the failure form, not a
proof of irreparability.
Case prototype: the Cayley–Dickson ladder. By Hurwitz’s theorem, over the real field
there are, up to isomorphism, only four finite-dimensional normed division algebras: the
real numbers, the complex numbers, the quaternions, and the octonions. Upon entering
the sedenions, there appear nonzero elements a, b with ab = 0; the left-multiplication
operator La : x ↦→ax is no longer injective, and information conservation is directly
destroyed at the multiplication map. Encoding algebraic multiplication relations as edges
7


<!-- page 8 -->

and norms as weights: the indicator graph is complete at the first four levels, the graph
Laplacian spectral gap is positive, and the connectivity signature does not trigger; the
minimum singular value of the multiplication operator family is positive at the first four
levels and jumps to zero at the sedenion level. The complete dissection of this case is
developed in subsequent work; here it serves only as a prototype fact of hard truncation.
The case does not bear a definitional function.
3.2
Soft Truncation (Type-S)
Definition 3.2 (Soft truncation). Soft truncation is the exhaustion of descriptor res-
olution: the extension can still be written at the symbolic level, but the incremental
information carried by the new level is below the minimum resolution unit of the descrip-
tor, so that two essentially different structures become indistinguishable at low-order
statistics.
Operational criterion: the information potential difference ∆µ ≤ln 2, and the marginal
quantity of level benefit dN/dk ≤0 holds permanently from that level onward. Here ∆µ is
the information potential difference between adjacent levels under the chosen descriptor,
and dN/dk is the marginal quantity of level benefit. The specific definitions and compu-
tation procedures of the two are registered level by level by the adjudication procedure;
the adjudication sheet must explicitly register the descriptor basis, the resolution thresh-
old, the marginal-quantity sequence, and the permanence window. The permanence test
of the marginal quantity uses a sliding window; the window width is an operational pa-
rameter and must be explicitly registered in the adjudication sheet; when the window
degenerates to the full set, it must be stated whether the degeneration is a demonstration
choice or an adjudication conclusion.
Conditional depth declaration. ln 2 is the operational resolution unit of a binary de-
scriptor and is a definition within the framework rather than an external theorem; its
applicability does not exceed the premise that “the descriptor is a finite symbolic sys-
tem.” If the basis of the descriptor changes, the resolution threshold is rescaled, and the
structure of the criterion, namely that the marginal quantity is permanently nonposi-
tive, remains unchanged. The operational criterion of soft truncation does not claim to
cover all resolution-exhaustion phenomena; it only specifies that within this framework,
when the above two conditions hold simultaneously, the phenomenon is registered as a
soft-truncation candidate.
Spectral signature clause (juxtaposition declaration within the framework). Under a
numerical spectral object, the spectral increment of an extension operator T is defined
as δS(T) := Snorm(Wk+1) −Snorm(Wk), where Snorm is computed according to the nor-
malized reading of Definition 2.3′, S is the chosen spectral object, and bk is the explicitly
registered scale baseline. Resolution exhaustion in spectral coordinates is read as: δS(T)
is below the budget resolution unit, or Snorm remains positive but decays to a plateau
below ∆min. The quantitative correspondence between this reading and the information
potential difference ∆µ has not been established; the state of correspondence between the
two is registered as unestablished. The adjudication of soft truncation is governed by the
operational criterion and the adjudication procedure; this clause only gives a readable
form in spectral coordinates and does not bear a derivational function. It is forbidden
to take the reading of δS directly as a measure of ∆µ; before the correspondence is
established, the juxtaposition declaration must not be upgraded to a derivation.
8


<!-- page 9 -->

Case prototype: the four-dimensional Kakeya problem. The best dimension lower
bound certifiable by purely combinatorial counting methods has long stagnated at three.
Wolff’s flag and brush argument gives this value; every subsequent work that crosses
this value, including the later lower bounds of Katz and Tao, has used inputs outside
the counting framework, such as the two-ends condition. The complete diagnosis of this
case is developed in subsequent work. Here it serves only as a prototype fact of soft
truncation; it does not claim that the Kakeya problem itself is a soft truncation; what
this framework claims is that the behavior of the counting descriptor at its ceiling exhibits
the operational signature of soft truncation.
3.3
Meta-Truncation (Type-M)
Definition 3.3 (Meta-truncation). Meta-truncation is the halting triggered when a
self-referential system makes its own axioms variable: the extension rule of the hierarchy
chain at some stage must act on the rule itself, producing an infinite regress of “testing
rules by rules.”
Operational criterion: the self-referential repair operator Rself is singular, i.e., its deter-
minant is zero, and a continuous degree of freedom not allowed by the framework appears
in the discrete spectral count; the latter means that tracking to arbitrary precision re-
quires infinite description length, violating the computability axiom. If the self-referential
regress can be terminated within the system in finitely many steps, then it is registered
as a repairable self-reference and does not constitute meta-truncation.
The spectral signature selects the carrier spectral object according to the spectral
object table of Definition 2.3′.
The carrier spectral object of meta-truncation is the
atomicity of the spectral counting measure. The spectral counting measure means the
counting measure of the discrete spectrum of the chosen operator: each spectral value is
assigned its multiplicity; if a continuous spectrum appears, the counting measure contains
a continuous part. The signature is failure of the atomicity clause: the spectral counting
measure decomposes as S = Satom + Scont with Scont̸ = 0. The singularity of the self-
referential repair operator Rself is a typical source of this signature in an encoding, but
failure of the atomicity clause is the more general adjudication clause. If the chosen
operator has only discrete spectrum and no continuous part, then the atomicity clause
does not trigger; in this case one must not adjudicate meta-truncation merely on the
basis of singularity of Rself; one must simultaneously test whether a continuous degree of
freedom appears, or register the result as undecided.
Conditional depth declaration. The adjudication of meta-truncation depends on the
self-referential encoding: nodes must include the rules themselves, edges must include
derivation or application relations, and weights must register derivation length or equiva-
lent cost. If the encoding does not include the rules themselves in the node set, then the
self-referential regress is invisible, and the meta-truncation adjudication does not hold.
The “not allowed by the framework” character of the continuous degree of freedom is
relative to the given computability axiom and descriptor; if a new descriptor allows finite
description of a continuous spectrum, then the adjudication must be redone in the new
framework, and the original adjudication does not automatically migrate.
Case prototype: halting of formal systems. G¨odel’s incompleteness theorem shows
that any sufficiently strong and consistent formal system cannot prove its own consis-
tency internally; Lawvere’s fixed-point theorem unifies the diagonal arguments of Can-
9


<!-- page 10 -->

tor, G¨odel, and Tarski into a single structural theorem in Cartesian closed categories.
Under the constraint-network encoding, the spectral signature of meta-truncation is the
spectral reading of the above operator singularity. The complete dissection of this case is
developed in subsequent work; here it serves only as a prototype fact of meta-truncation.
3.4
The Unified Diagnostic Event and Boundaries of the Three
Types of Truncation
The three definitions share the same diagnostic event level: truncation occurs at k∗if
and only if, after one step of extension, the spectral object chosen according to Definition
2.3′ violates some clause of the admissible spectral gauge. The three types of truncation
correspond to three ways of violating the gauge. Hard truncation corresponds to failure
of the numerical clause with the spectral reading jumping to zero; when the carrier
spectral object is the graph Laplacian spectral gap, this failure appears as failure of the
connectivity clause; when the carrier spectral object is the minimum singular value of the
family of action operators, this failure appears as the structural-axiom signature jumping
to zero. Soft truncation corresponds to failure of the numerical clause while the spectral
reading remains positive and decays to a plateau after subtracting the scale baseline;
its main adjudication route is the operational criterion and the adjudication procedure,
and the spectral reading is a juxtaposition declaration. Meta-truncation corresponds to
failure of the atomicity clause. Figure 1 should be inserted here to summarize the three
gauge-violation modes.
Gauge-violation event
after one-step extension
Type-H:
numerical clause fails
and the reading jumps to 0
Type-S:
numerical clause fails
via decay to a plateau
Type-M:
atomicity clause fails
and a continuous part appears
Legend: Type-H is diagnosed by a discrete jump to 0 in the carrier numerical spectral object.
Type-S is diagnosed by resolution exhaustion (operational criterion) and appears as normalized
decay to a plateau.
Type-M is diagnosed by non-atomicity of the spectral counting measure (a continuous compo-
nent).
Figure 1: Taxonomy of truncation types as three distinguishable admissible-spectral-gauge vi-
olation modes.
The precise scope of the unification is limited to the diagnostic event level of “violation
of the spectral gauge” and is not located at the level of residual content. The object
domains, failure mechanisms, and residual structures of the three types of truncation are
different from one another; this chapter does not claim that the three types of residues
are isomorphic, nor that the cases are the problems. Any assertion of unity beyond this
point neither holds nor is needed within this framework.
Boundaries and risks. First, the choice of spectral object is an operational input, and
an inappropriate choice may change signature visibility. If the initially chosen spectral
object does not trigger a signature while truncation evidence exists through an indepen-
dent channel, it must be reselected according to the spectral object table of Definition
2.3′, and the reason for reselection, the old object reading, and the new object reading
must be registered in the adjudication dossier. Second, the quantitative correspondence
10


<!-- page 11 -->

between the spectral reading of soft truncation and the information potential difference
has not been established; the spectral increment must not be treated as a measure of
the information potential difference. Third, the irreparability of hard truncation must
be argued case by case; the spectral signature only reads off the failure form and does
not prove irreparability. Fourth, the adjudication of the continuous degree of freedom in
meta-truncation depends on the encoding; an encoding that does not include the rules
themselves in the node set cannot adjudicate meta-truncation. Fifth, all numerical cri-
teria are operational definitions, and their scope of applicability is marked item by item
by conditional statements; specific numerical values depend on the encoding, weights,
and budget calibration, and do not constitute cross-encoding invariants. Sixth, the case
prototypes serve only a corroboration function; deleting the cases does not affect the def-
initions and the unified diagnostic event. Seventh, the permanence test of the marginal
quantity depends on the sliding-window width; a change in window width may change
the candidate status, so the window width must be registered, and an adjudication sheet
missing this item is invalid. Eighth, if the baseline bk is only an asymptotic estimate, then
the calibration of ∆min must include the estimation error, and the adjudication sheet must
register the source of the error; a spectral-decay adjudication without baseline registration
or without an error declaration does not constitute a soft-truncation adjudication.
4
Unified Truncation Criterion
This chapter gives the unified truncation criterion on the basis of the spectral represen-
tation of constraint networks and the formal definitions of the three types of truncation.
What is unified is the diagnostic event, not the residual content; the carrier of the unifica-
tion is the admissible-spectral-gauge violation event, not a single spectral-gap value. The
theorem and proof sketch of this chapter take as premises Definitions 2.1–2.3′ of Chapter
2, Definitions 3.1–3.3 of Chapter 3, and the spectral signature clause of soft truncation.
All symbols used in this chapter follow the conventions of the preceding two chapters and
are not redefined.
4.1
Theorem Statement
Theorem 1 (Unified truncation criterion). Let {Wk} be a hierarchy chain of con-
straint networks satisfying the two axioms of information conservation and computability.
The spectral object is chosen according to the spectral object table of Definition 2.3′; the
clauses of the admissible spectral gauge are activated according to object type; the scale
baseline bk, the per-link budget ∆min, and the family of connecting maps {ιk} have all
been explicitly registered. Then truncation occurs at k∗if and only if, after one step
of extension, an admissible-spectral-gauge violation event occurs.
The three types of
truncation correspond to three ways of violating the event:
(1) Failure of the numerical clause with the spectral-object reading jumping to zero—
Type-H. Its carrier spectral object may be the minimum singular value σmin of the family
of action operators, or the graph Laplacian spectral gap ∆, depending on the form in
which the loss of the structural axiom is represented in the encoding.
11


<!-- page 12 -->

(2) Failure of the numerical clause, with the spectral object decaying after subtraction
of the scale baseline to a plateau below ∆min, or the operational criterion confirming res-
olution exhaustion—Type-S. Its main adjudication route is the marginal-quantity proce-
dure; the spectral reading is a juxtaposition declaration and does not claim a quantitative
correspondence with the information potential difference.
(3) Failure of the atomicity clause—Type-M. A continuous part not allowed by the
framework appears in the spectral counting measure.
The precise scope of the unification is limited to the diagnostic level of “admissible-
spectral-gauge violation event” and is not located at the level of residual content. The
object domains, failure mechanisms, and residual structures of the three types of trunca-
tion are different from one another; this theorem does not claim that the three types of
residues are isomorphic, nor that the cases are the problems.
4.2
Proof Sketch
Necessity. Suppose truncation occurs at k∗. By Definitions 3.1–3.3, truncation is divided
into three types. If it is Type-H, a structural axiom is irreversibly lost in a discrete tran-
sition; by the spectral signature of Definition 3.1, failure of the numerical clause occurs
in the carrier spectral object with the reading jumping to zero. If it is Type-S, descriptor
resolution is exhausted; by the operational criterion of Definition 3.2, the information
potential difference and marginal-quantity conditions hold, and by the spectral signature
clause of soft truncation it is registered as a juxtaposed form of failure of the numerical
clause. If it is Type-M, the self-referential system triggers halting; by the spectral signa-
ture of Definition 3.3, a continuous part appears in the spectral counting measure, i.e.,
the atomicity clause fails. All three cases produce an admissible-spectral-gauge violation
event. Hence, if truncation occurs, a violation event occurs.
Sufficiency. Suppose that after one step of extension an admissible-spectral-gauge
violation event occurs. By Definition 2.3′, violation of any activated clause means falling
into the forbidden spectral region; falling into the forbidden spectral region means that
the extension is adjudicated as illegal within the framework. An illegal extension is a
truncation. Hence, if a violation event occurs, truncation occurs.
By necessity and sufficiency, truncation occurs if and only if an admissible-spectral-
gauge violation event occurs. The correspondence between the three violation ways and
the three types of truncation is given item by item by Definitions 3.1–3.3 and the spectral
signature clause of soft truncation. This completes the proof.
Boundaries of the proof sketch. This proof does not claim that the failure mechanisms
of the three types of truncation respectively give three instability forms of the same
spectral object. The spectral object is chosen according to object type, and the violation
event is adjudicated according to the activated clause. The proof does not depend on any
specific numerical value and does not depend on the cases. If a hierarchy chain has not
registered a scale baseline, budget, or connecting map, then the admissible spectral gauge
clauses cannot be activated, and this theorem does not apply; in that case the truncation
adjudication can only remain at the level of the operational criterion and must not be
upgraded to the unified criterion.
12


<!-- page 13 -->

4.3
Discussion
Positioning declaration. Theorem 1 is an organizing theorem: the content of its bicon-
ditional is a definitional arrangement of the three types of truncation definitions (Defini-
tions 3.1–3.3) and the admissible spectral gauge clauses (Definition 2.3′)—the sufficiency
direction follows directly from the definition “illegal extension is truncation,” and the ne-
cessity direction is read off item by item from the spectral signatures built into the three
definitions. Theorem 1 does not provide new mathematical facts beyond the definitions
and clauses; its function is to organize the three types of truncation into distinguishable
forms of the same diagnostic event, so that the diagnostic procedure (Chapter 6) has a
unique entry point. This positioning is consistent with the declaration of Section 5.5:
the unification is limited to the diagnostic level. The organizational unification thereby
obtains a positive function within this framework: the F-SOP of Chapter 6 takes “after
one step of extension, test the admissible spectral gauge” as the common entry for all
three types of truncation, so that spectral-object selection, baseline calibration, budget
registration, and dossier format need only be established once and are common to the
three failure mechanisms. If the organization of Theorem 1 were removed, the protocol
would have to establish a separate entry and adjudication syntax for each type of trun-
cation, and “tomography” as a single standard operating procedure would disappear.
Therefore “organizational” is not a downgrade label of Theorem 1, but its functional
definition within this framework: the substantive contribution of Theorem 1 lies not in
the implication relation itself, but in making a single diagnostic protocol hold for three
mutually non-subordinate failure mechanisms.
The unification of Theorem 1 is at the gauge level. It does not claim that the three
types of truncation share the same spectral object, the same numerical interval, or the
same instability waveform. What it claims is that, within the framework of the admissible
spectral gauge, all three types of truncation can be registered as gauge-violation events,
and the violation ways are distinguishable. This unification is testable because each type
of violation event has an independent operational criterion and registration rule: Type-
H requires an irreparability argument and a spectral reading jumping to zero; Type-S
requires the operational criterion that the marginal quantity is permanently nonpositive,
and its spectral reading is only a juxtaposition declaration; Type-M requires failure of
the atomicity clause and registration of the continuous degree of freedom in the encoding.
The choice of spectral object depends on object type. The connectivity signature takes
the graph Laplacian spectral gap; the structural-axiom signature takes the minimum
singular value of the family of action operators; the self-reference signature takes the
atomicity of the spectral counting measure. The honesty of the choice is constrained
by the use-boundary declaration: the operator must register in the adjudication dossier
the reason for the spectral-object choice, the source and error of the baseline bk, the
calibration basis of the budget ∆min, and the definition of the family of connecting maps
{ιk}. An adjudication that does not register these items does not constitute an application
of the unified criterion in the sense of this theorem.
For Type-S, its main adjudication route is the marginal-quantity procedure, and the
spectral reading is a juxtaposition declaration. This theorem does not establish a quan-
titative correspondence between the spectral increment δS and the information potential
difference ∆µ; the correspondence between the two is unestablished.
Therefore, it is
forbidden to take the reading of δS directly as a measure of ∆µ, and it is forbidden to
upgrade the juxtaposition declaration to a derivation before the correspondence is estab-
13


<!-- page 14 -->

lished. The spectral reading of Type-S only gives a readable form in spectral coordinates
and does not bear an adjudication function; the adjudication function is borne by the
operational criterion and the marginal-quantity procedure.
For Type-H, irreparability must be argued case by case. The spectral signature only
reads off the failure form and does not prove irreparability.
A positive graph Lapla-
cian spectral gap only shows that the indicator graph is connected; it does not exclude
nontrivialization of the kernel of the action operator.
Therefore, one must not deny
hard truncation merely because the connectivity signature does not trigger. Conversely,
when the action-operator spectral signature triggers, one must not skip the case-by-case
argument for irreparability.
For Type-M, the “not allowed by the framework” character of the continuous degree of
freedom is relative to the given computability axiom and descriptor. If the encoding does
not include the rules themselves in the node set, the self-referential regress is invisible,
and the meta-truncation adjudication does not hold. If a new descriptor allows finite
description of a continuous spectrum, then the adjudication must be redone in the new
framework, and the original adjudication does not automatically migrate.
4.4
Risks and Limitations
First, an inappropriate choice of spectral object may lead to false negatives or false posi-
tives. If the initially chosen spectral object does not trigger a signature while truncation
evidence exists through an independent channel, it must be reselected according to the
spectral object table of Definition 2.3′, and the reason for reselection, the old object
reading, and the new object reading must be registered in the adjudication dossier. An
adjudication without registration of the reselection process is invalid.
Second, if the scale baseline bk is only an asymptotic estimate, then the calibration
of ∆min must include the estimation error, and the adjudication sheet must register the
source of the error. A spectral-decay adjudication without baseline registration or with-
out an error declaration does not constitute a Type-S adjudication, nor an admissible-
spectral-gauge violation event in the sense of this theorem.
Third, the permanence test of the marginal quantity depends on the sliding-window
width. A change in window width may change the candidate status, so the window width
must be registered, and an adjudication sheet missing this item is invalid.
Fourth, this theorem does not provide any specific numerical criterion. All numerical
criteria are operational definitions, and their scope of applicability is marked item by item
by conditional statements; specific numerical values depend on the encoding, weights, and
budget calibration, and do not constitute cross-encoding invariants.
Fifth, the case prototypes serve only a corroboration function. Deleting the cases
does not affect Theorem 1 and its proof sketch. The spectral-object choices and readings
appearing in the cases do not automatically generalize to other hierarchy chains.
Sixth, this theorem does not claim that the three types of residues are isomorphic to
one another, nor that they are incarnations of the same mathematical object on different
fibers.
The unity lies at the level of obstruction events, not at the level of residual
content. Any assertion of unity beyond this point neither holds nor is needed within this
framework.
14


<!-- page 15 -->

5
Topological Residuals After Truncation
This chapter deals with the residual structure after truncation occurs. The characteri-
zation of the residual cannot rely on an unconstructed information metric; therefore this
chapter formulates residual condensation as a conditional proposition: given structural
conditions on a family of faithful substructures, a set of weight-preserving operations, and
an information metric, the residual exists canonically as the intersection of that family.
The information metric itself is not constructed; only its monotonicity and intersection-
closure are used; the residual-closure clause is registered as an axiomatic closure condition.
In spectral coordinates, a candidate construction that does not depend on the informa-
tion metric is also given, so that the verifiable part and the conditional part are clearly
separated.
5.1
Conditional Framework
Definition 5.1 (Family of faithful substructures). Let W be a constraint network.
A substructure R is called faithful if, under subsequent legal operations, it preserves its
constraint relations and weight information and does not produce new illegal degrees of
freedom. Given a hierarchy chain {Wk} and a truncation point k∗, let Fk∗be the family
of all faithful substructures after truncation. The nonemptiness of Fk∗requires that at
least one faithful substructure exists; this requirement is guaranteed by the truncation
event itself, or is explicitly registered as a condition.
Definition 5.2 (Weight-preserving operation). A one-step operation O is called
weight-preserving if O keeps the constraint edge set and the restriction of the weight
function of W on the domain of O unchanged, and does not introduce new illegal degrees
of freedom.
The set of weight-preserving operations is relative to the encoding and
the admissible spectral gauge; discussions without a declared set of weight-preserving
operations do not enter the adjudication of this chapter.
Definition 5.3 (Structural conditions on the information metric). Let S be
an information metric defined on constraint networks. This chapter does not construct
S, but only requires S to satisfy two structural conditions:
(1) Monotonicity: if O is a weight-preserving operation, then S(O(W)) ≤S(W).
(2) Intersection closure: if {Ri} is a family of faithful substructures, then its intersec-
tion is still a faithful substructure, and S is defined on that intersection.
These two are assumptions, not theorems. If S does not satisfy them, then the residual
condensation theorem of this chapter does not apply.
Definition 5.4 (Residual-closure clause). The residual-closure clause is said to
hold if all legal operations after truncation leave the residual R invariant, i.e., O(R) = R
for all legal operations O. This clause is an axiomatic closure condition, not a theo-
rem derived from the two axioms of information conservation and computability.
Its
independent derivation is left as an open problem.
5.2
Conditional Theorem of Residual Condensation
Theorem 2′ (Residual condensation, conditional form). Let {Wk} be a hierar-
chy chain of constraint networks satisfying the two axioms, and let truncation occur at
k∗, with the spectral object chosen according to the admissible spectral gauge and the
15


<!-- page 16 -->

admissible-spectral-gauge violation event adjudicated according to the unified truncation
criterion. Suppose the information metric S satisfies monotonicity and intersection clo-
sure, the family Fk∗of faithful substructures is nonempty, and the residual-closure clause
holds. Then truncation at k∗condenses a residual structure Rk∗satisfying:
(1) Rigidity: Rk∗remains invariant under all legal operations after truncation.
(2) Channel uniqueness: under the given family of faithful substructures and set
of weight-preserving operations, if information crossing the truncation point can still
be talked about, it can only be carried by Rk∗; any further compression to a proper
substructure of Rk∗makes the residual information no longer trackable.
(3) Canonicity: Rk∗is taken as the intersection of all faithful substructures, i.e.,
Rk∗equals the intersection of all elements of Fk∗. Therefore “uniqueness” is weakened
to “canonicity”: given Fk∗and S, the intersection is canonically determined; it is not
claimed to be unique under all possible operation sets.
Proof sketch.
Existence: by nonemptiness of Fk∗and intersection closure, the intersection of all ele-
ments of Fk∗is still a faithful substructure. Define Rk∗to be that intersection. Existence
holds.
Rigidity: by the residual-closure clause, all legal operations after truncation leave the
residual invariant; taking the residual to be Rk∗, rigidity holds.
Channel uniqueness: suppose the information crossing the truncation point is carried
by some faithful substructure R. By the definition of Fk∗, R belongs to Fk∗, so Rk∗is
contained in R. If one takes a proper substructure R′ of Rk∗, then R′ is not in Fk∗, so it
cannot faithfully carry all residual information; further compression makes the residual
information no longer trackable. Channel uniqueness holds under the given conditions.
Canonicity: since Rk∗is defined as an intersection, it is canonically determined once
Fk∗and S are given. This completes the proof.
Boundary statement. The proof does not use specific numerical values of S, but
only its monotonicity and intersection closure. Therefore the status of S is explicitly
registered as a condition, rather than as an undefined object. If S does not exist or does
not satisfy the conditions, then the theorem does not apply, and residual condensation
can only be a heuristic description. If the set of weight-preserving operations is enlarged,
Fk∗may change, and the canonicity of the residual changes accordingly; hence the set of
weight-preserving operations must be registered together with Fk∗.
5.3
Candidate Construction in Spectral Coordinates
In operator spectral coordinates, we give a candidate construction that does not depend
on the information metric. Let T be the failed extension operator, and let the spectral
object chosen according to the admissible spectral gauge be the family of action operators.
Let T be a linear operator, and let ker T be its kernel. On an inner-product space, there
is an orthogonal decomposition: the source space equals the direct sum of the kernel
and the orthogonal complement of the kernel. The restriction of T to the orthogonal
complement of the kernel is injective: if x is in the orthogonal complement of the kernel
and T(x) = 0, then x belongs to the kernel, so x = 0. Define Rk∗as the image of the
restriction of T to the orthogonal complement of the kernel. This construction does not
depend on the information metric S.
Its properties are as follows.
16


<!-- page 17 -->

(1) When ker T is nontrivial, the image of the restriction of T to the orthogonal
complement of the kernel is isomorphic to the orthogonal complement of the kernel,
corresponding to the divisible part of the source space that is not swallowed by the
kernel.
(2) In the zero-divisor case, the kernel of the left-multiplication operator is nontrivial;
the image of the left-multiplication operator on the orthogonal complement of the kernel
is exactly the primitive carrier of the divisible part. This fact can be checked item by
item in a concrete algebraic encoding.
(3) This construction only gives a candidate carrier of the residual; it does not prove
rigidity, channel uniqueness, or canonicity. These properties must still hold under the
conditions of the residual-closure clause and the family of faithful substructures.
5.4
Correspondence with the Three Types of Truncation
The specific content of the residual structure depends on the type of truncation. This
chapter does not claim that the three types of residues are isomorphic to one another.
Type-H: in the Cayley–Dickson ladder, the residual symmetry is characterized by the
automorphism group of the octonions, as an anchor, and does not bear a theorem function.
This anchor is consistent with the truncation position given by Hurwitz’s theorem.
Type-S: the residual is a higher-order combinatorial obstruction class, whose precise
definition depends on the resolution framework. At the point where the counting descrip-
tor is exhausted, the residual carries the combinatorial invariants that remain trackable
after leaving the counting framework.
Type-M: the residual is the rigid layer of meta-rules, i.e., those rules that the system
can still assert at the halting point. Its specific content depends on the self-referential
encoding and the formulation of the computability axiom.
The status shared by the three types of residues is that of a “complete invariant of
extension failure”: each is the minimal lossless record of its corresponding truncation
event. This status is at the diagnostic level, not at the content level.
5.5
Declaration (Precise Scope of the Unification)
This paper does not claim that the three types of residues are isomorphic to one another,
nor that they are incarnations of the same mathematical object on different fibers. What
this paper claims is that the three types of residues share the status of a “complete
invariant of extension failure”—each is the minimal lossless record of its corresponding
truncation event. The unity lies at the level of obstruction events, not at the level of
residual content. Any assertion of unity beyond this point neither holds nor is needed
within the framework of this paper.
5.6
Risks and Limitations
First, the information metric S is not constructed. This section only uses its monotonicity
and intersection closure, which are assumptions. If S does not satisfy them, Theorem 2′
does not apply.
17


<!-- page 18 -->

Second, the residual-closure clause is an axiomatic closure condition, not a theorem
derived from the two axioms of information conservation and computability. Its indepen-
dent derivation is left as an open problem.
Third, the candidate construction in spectral coordinates only gives a candidate car-
rier; it does not prove rigidity, channel uniqueness, or canonicity. These properties depend
on conditions.
Fourth, channel uniqueness depends on the definition of the family of faithful sub-
structures and the closure of the set of weight-preserving operations. If the set of legal
operations is enlarged, the family of faithful substructures may change, and the canonicity
of the residual changes accordingly.
Fifth, the cases serve only a corroboration function. Deleting the cases does not affect
the conditional conclusions of Theorem 2′.
Sixth, all numerical criteria are operational definitions, and their scope of applicabil-
ity is marked item by item by conditional statements; specific numerical values depend
on the encoding, weights, and budget calibration, and do not constitute cross-encoding
invariants.
6
Tomography Standard Operating Procedure
This chapter organizes the unified truncation criterion and the conditional conclusions
on residual condensation into an executable diagnostic protocol. The protocol takes as
input the admissible spectral gauge, the spectral object table, the scale baseline, the
family of connecting maps, and the residual-closure clause, and outputs the truncation
point location, the type of violated clause, and the residual-structure candidate. The
protocol is a diagnostic procedure, not a proof machine; the quality of its output depends
on the honesty of the encoding and budget calibration.
6.1
Step One: Network Construction
Encode the object of study as a weighted constraint network W = (V, E, ω). Nodes carry
information units, edges carry constraint relations, and weights carry constraint strengths.
For an infinite object, take an exhaustive sequence {Wk} of finite constraint networks, and
explicitly declare the hierarchy index set, the covering mode, and the limiting behavior.
Between adjacent networks, a family of connecting maps {ιk} must be fixed; each ιk must
be registered as an embedding, a quotient map, or a more general weight-preserving linear
map, and its domain, image, kernel, and weight-preserving conditions must be registered.
All spectral comparisons, normalized readings, and gauge tests are carried out under the
declared ιk; spectral comparisons without a declared connecting map are regarded as
assertions outside the framework and do not enter adjudication.
Encoding is not unique. The same object may yield different networks under different
encodings; therefore any numerical reading that depends on a specific encoding must
simultaneously register the encoding rule, the source of the weights, and the error range.
Readings without such registration have only the status of operational examples and do
not enter theorem statements.
18


<!-- page 19 -->

6.2
Step Two: Determining Invariants
Spectral-object selection. Select the carrier spectral object according to the spectral
object table of Definition 2.3′. The selection follows two disciplines: first, the spectral
object must match the failure mechanism to be tested—connectivity failure takes the
graph Laplacian spectral gap ∆, structural-axiom failure takes the minimum singular
value σmin of the family of action operators, and self-reference failure takes the atomicity
of the spectral counting measure. Second, if the initially chosen spectral object does not
trigger a signature while truncation evidence exists through an independent channel (such
as an external classical theorem, an independent algebraic argument, or an encoding-level
fact), then the spectral object must be reselected according to the spectral object table;
a typical case is that a structural truncation switches to the minimum singular value of
the family of action operators. Reselection must register in the adjudication dossier: the
old object reading, the new object reading, the reason for reselection, and the source
of independent evidence. It is forbidden, without registration, to interpret “a certain
spectral object does not trigger” as “no truncation.”
Baseline calibration. For the chosen spectral object, register the natural scaling
law bk under failure-free extension. bk must be explicitly registered, and its source must
be stated: exact formula, asymptotic estimate, or encoding-intrinsic metric. If bk is only
an asymptotic estimate, the estimation error and the scope of applicability must also be
registered. The baseline is not a fitted value inferred from data, but a scaling declaration
of the hierarchy chain under the assumption of failure-free extension.
Budget calibration. Register the per-link normalization budget ∆min. Both ∆min
and bk are operational inputs rather than protocol outputs, and both must be explicitly
registered in the adjudication dossier. If bk contains an estimation error, then the cal-
ibration of ∆min must include that error, and the adjudication sheet must register the
source of the error. A spectral-decay adjudication without baseline registration or without
an error declaration does not constitute an adjudication of an admissible-spectral-gauge
violation event.
Rigid-core identification. Identify the substructure carrying low-energy modes and
conservation constraints. The rigid core is a candidate input for the subsequent residual
construction; its identification does not depend on the information metric S, but only on
the low-energy structure of the spectral object and the registration of weight-preserving
operations.
6.3
Step Three: Proving Indistinguishability
For a candidate truncation point k∗, prove that after one step of extension the spectral
object chosen according to Definition 2.3′ violates the admissible spectral gauge.
Numerical-clause test. If the chosen spectral object is numerical, the adjudication
uses the normalized reading after subtracting the scale baseline:
Snorm(Wk) = S(Wk)/bk.
It is required that
Snorm(Wk+1) ≥∆min,
and that the relative decay
Snorm(Wk+1) −Snorm(Wk) ≥−ηspec(ιk)
19


<!-- page 20 -->

does not exceed the normalized loss budget calibrated for that link. Both are registered
simultaneously, and the stricter one prevails in adjudication. It is forbidden to use the
raw spectral value without subtracting the scale baseline for the numerical-clause ad-
judication; the raw spectral value is retained only as a registration item and does not
participate in the adjudication of an admissible-spectral-gauge violation event.
Atomicity-clause test. If the chosen spectral object is of measure type, test whether
Scont is zero in the spectral counting measure decomposition S = Satom+Scont. If Scont̸ = 0,
the atomicity clause fails.
If the chosen operator has only discrete spectrum and no
continuous part, then the atomicity clause does not trigger; in this case one must not
adjudicate meta-truncation merely on the basis of singularity of the self-referential repair
operator Rself; one must simultaneously test whether a continuous degree of freedom
appears, or register the result as undecided.
Type confirmation.
Confirm the truncation category according to the type of
violated clause: failure of the numerical clause with the reading jumping to zero—Type-
H; failure of the numerical clause with decay after subtraction of the scale baseline to a
plateau below ∆min, or the operational criterion confirming resolution exhaustion—Type-
S; failure of the atomicity clause—Type-M.
For Type-H, irreparability must be argued case by case. The spectral signature only
reads off the failure form and does not prove irreparability.
A positive graph Lapla-
cian spectral gap only shows that the indicator graph is connected; it does not exclude
nontrivialization of the kernel of the action operator.
Therefore, one must not deny
hard truncation merely because the connectivity signature does not trigger. Conversely,
when the action-operator spectral signature triggers, one must not skip the case-by-case
argument for irreparability.
The main adjudication route for Type-S is the marginal-quantity procedure. The op-
erational criterion is that the information potential difference ∆µ ≤ln 2 and the marginal
quantity dN/dk ≤0 hold permanently. The permanence test uses a sliding window; the
window width is an operational parameter and must be explicitly registered in the adju-
dication sheet; when the window degenerates to the full set, it must be stated whether
the degeneration is a demonstration choice or an adjudication conclusion. The spectral
reading is only a juxtaposition declaration and does not bear an adjudication function.
It is forbidden to take the reading of the spectral increment δS directly as a measure of
∆µ; before the correspondence is established, the juxtaposition declaration must not be
upgraded to a derivation.
The adjudication of the continuous degree of freedom in Type-M depends on the
encoding. If the encoding does not include the rules themselves in the node set, the
self-referential regress is invisible, and the meta-truncation adjudication does not hold.
If a new descriptor allows finite description of a continuous spectrum, then the adju-
dication must be redone in the new framework, and the original adjudication does not
automatically migrate.
Discipline for the correspondence between clauses and truncation cate-
gories. It is forbidden to formulate the failure mechanisms of the three types of trun-
cation respectively as three instability forms of the same spectral object. The spectral
object is chosen according to object type, and the violation event is adjudicated according
to the activated clause. If a hierarchy chain has not registered a scale baseline, budget,
or connecting map, then the admissible spectral gauge clauses cannot be activated, and
this step does not apply; in that case the truncation adjudication can only remain at
the level of the operational criterion and must not be upgraded to an application of the
20


<!-- page 21 -->

unified criterion.
6.4
Step Four: Inferring the Ceiling
Infer the precise location of the truncation point from the boundary of the forbidden
spectral region. The inference uses normalized readings and registered budgets: for a
numerical spectral object, find the smallest k such that Snorm(Wk+1) < ∆min or the relative
decay exceeds ηspec(ιk); for a measure-type spectral object, find the smallest k such that
Scont(Wk+1)̸ = 0. The inference result must be cross-checked against independent evidence
sources; if the inferred location conflicts with independent evidence, priority must be given
to checking whether the registration of the encoding, baseline, and connecting maps is
honest, rather than modifying the independent evidence.
Give a structural characterization of the residual structure Rk∗. The residual con-
struction proceeds according to the conditional form of Theorem 2′: under the given
structural conditions on the family of faithful substructures, the set of weight-preserving
operations, and the information metric S, Rk∗is taken as the intersection of all faithful
substructures. In operator spectral coordinates, one may take the image of the restric-
tion of the failed extension operator T to the orthogonal complement of the kernel as
a candidate carrier. This candidate construction does not depend on the information
metric S. The residual-closure clause is registered as an axiomatic closure condition; its
independent derivation is left as an open problem.
The validity of rigidity, channel uniqueness, and canonicity depends on the residual-
closure clause and the closure of the family of faithful substructures. If the set of legal
operations is enlarged, the family of faithful substructures may change, and the canonicity
of the residual changes accordingly. Therefore, the set of weight-preserving operations
must be registered together with the family of faithful substructures.
6.5
Use-Boundary Declaration
F-SOP is a diagnostic protocol, not a proof machine. The quality of the protocol output
depends on the honesty of the encoding and budget calibration. Any numerical conclusion
that holds only under a specific choice of weights, a specific baseline registration, or a
specific connecting map has only operational meaning under that encoding and does not
constitute a cross-encoding invariant.
The choice of spectral object and the registration of the baseline bk are operational
inputs. The honesty of the choice is constrained by the registration discipline of this
section: the old object reading, the new object reading, the reason for reselection, the
source of independent evidence, the source of the baseline, the calibration basis of the
budget, the sliding-window width, the set of weight-preserving operations, and the family
of faithful substructures must all be explicitly registered in the adjudication dossier. An
adjudication sheet missing any registration item is invalid.
This protocol does not provide any specific numerical criterion. All numerical criteria
are operational definitions, and their scope of applicability is marked item by item by
conditional statements. The truncation point location and residual-structure character-
ization in the protocol output are valid only under that encoding, that baseline, that
budget, and that connecting map.
21


<!-- page 22 -->

6.6
Description of Key Algorithms
The following describes the mechanical execution part of the four-step protocol in the
form of algorithm flows. The description does not depend on any external code library
or data source, and uses only the registration items and adjudication rules defined in this
chapter.
Algorithm A (F-SOP main flow)
Input: exhaustive sequence {Wk}, encoding table (nodes, edges, weights), family of
connecting maps {ιk}, spectral object table, per-link budget ∆min, scale baseline bk and
its error declaration, sliding-window width m, set of weight-preserving operations, family
of faithful substructures.
Output: truncation point k∗, type of violated clause, residual-structure candidate Rk∗,
complete adjudication dossier.
Steps:
1. Network construction. For each k, construct Wk according to the encoding table.
Register the number of nodes, the number of edges, and the total weight. Verify that
∑︁ω(e) is finite. Register the type and weight-preserving conditions of {ιk}.
2. Determine invariants. Select the initial spectral object S according to the spectral
object table. Compute or bound S(Wk) for each k. If S does not trigger a signature
while truncation evidence exists through an independent channel, reselect S according
to the spectral object table, and register the old reading, the new reading, the reason
for reselection, and the source of independent evidence. Repeat this step until S triggers
a signature or the spectral object table is exhausted.
If the spectral object table is
exhausted and still no signature triggers, register as undecided.
3. Baseline calibration. For the finally selected S, register the source and error of bk.
Compute the normalized reading Snorm(Wk) = S(Wk)/bk. For measure-type S, record
the atomic/continuous decomposition.
4. Prove indistinguishability. For each candidate k, test the activated clauses: - If S
is numerical: test Snorm(Wk+1) ≥∆min and Snorm(Wk+1) −Snorm(Wk) ≥−ηspec(ιk). - If
S is of measure type: test Scont(Wk+1) = 0. Record the first violated k, denoted k∗+ 1.
Confirm the truncation category according to the violation type.
For Type-H, carry
out the irreparability argument. For Type-S, carry out the marginal-quantity procedure,
registering the sliding-window width and the permanence adjudication.
For Type-M,
register the continuous degree of freedom and the nodification of the rules themselves in
the encoding.
5. Infer the ceiling. Infer k∗from k∗+ 1. Cross-check with independent evidence
sources. Construct the residual candidate Rk∗according to the conditional form of The-
orem 2′. Register the set of weight-preserving operations and the family of faithful sub-
structures. Register the holding status of the residual-closure clause.
6.
Output the adjudication dossier.
The dossier must contain: encoding table,
connecting-map registration, spectral-object selection and reselection records, baseline
source and error, budget calibration basis, normalized reading sequence, type of violated
clause, truncation point location, residual candidate construction, independent-evidence
check, sliding-window width, and registration of the set of weight-preserving operations
and the family of faithful substructures. If any item is missing, the adjudication sheet is
invalid.
Algorithm B (Spectral-object reselection subflow)
Input: initial spectral object S, source of truncation evidence, spectral object table.
22


<!-- page 23 -->

Output: final spectral object Sfinal, reselection record.
Steps:
1. Compute S(Wk) for each k. Test whether S triggers a signature.
2. If S triggers a signature, output Sfinal = S and record “first choice successful.”
3. If S does not trigger a signature and there is no truncation evidence, output “no
truncation evidence; no reselection.”
4. If S does not trigger a signature and truncation evidence exists through an inde-
pendent channel, select the next spectral object S′ in the order of the spectral object
table. Compute S′(Wk) for each k. Test whether S′ triggers a signature.
5. If S′ triggers a signature, output Sfinal = S′, recording the old object reading, the
new object reading, the reason for reselection, and the source of independent evidence.
6. If S′ does not trigger a signature, repeat steps 4–5 until the spectral object table
is exhausted.
7. If the spectral object table is exhausted and still no signature triggers, output
“undecided,” recording all attempted spectral objects and readings.
Algorithm C (Normalized adjudication subflow)
Input: spectral object S, scale baseline bk, budget ∆min, relative loss budget ηspec(ιk).
Output: type of violated clause or “not violated.”
Steps:
1. Compute the normalized reading Snorm(Wk) = S(Wk)/bk for each k.
2. For each k, test: - If Snorm(Wk+1) < ∆min, record “absolute resolution threshold
violated.”
- If Snorm(Wk+1) −Snorm(Wk) < −ηspec(ιk), record “relative loss threshold
violated.”
3. If any record appears, output the violated clause according to the record type.
If Snorm(Wk+1) = 0 and Snorm(Wk) ≥c > 0, output “jump to zero.” If Snorm remains
positive but decays to a plateau below ∆min, output “decay to plateau.”
4. If none appears, output “not violated.”
5.
For measure-type S, carry out the atomicity test: if Scont(Wk+1)̸ = 0, output
“atomicity clause violated.”
The verification method of this algorithm description is theoretical derivation and
simulation: by parameterizing the spectral-object sequence (setting bk in the interval
[bmin, bmax], ∆min in the interval [∆low, ∆high], and ηspec in the interval [0, ηmax]), execute
Algorithms A–C for each parameter combination and test the consistency of the output
with the admissible spectral gauge clauses.
This simulation does not depend on any
public data set and is used only to verify the logical consistency of the algorithm flow.
7
Open Problems and Honest Boundaries
This chapter registers matters not yet established within the framework, disciplines that
must not be overstepped, and risks and limitations. Open problems are not a to-do list,
but an explicit calibration of the current framework’s carrying range. Each open problem
gives coordinates, current status, and migration conditions. Status is divided into three
levels: established, partially established, unestablished. Migration must have a specific
literature anchor or rigorous derivation, and a version number must be registered in the
status column; verbal assertions without anchors do not trigger migration.
23


<!-- page 24 -->

7.1
Registration Standards
For a matter to enter open-problem registration, it must satisfy three conditions. First,
the coordinates are clear: the definitions, conventions, theorems, or algorithm steps in-
volved in the matter are indicated. Second, the adjudication standard is clear: testable
establishment conditions or non-establishability argument conditions are given. Third,
the migration rule is clear: how the status changes with new results is stated. If any item
is missing, the matter does not enter open problems and serves only as an operational
reminder in the boundary declaration.
7.2
Open Problems
(1) External calibration of spectral translation.
Convention 2.1 is a definitional convention within the framework and specifies the
reading of the information-loss budget in spectral coordinates. This convention does not
claim a canonical correspondence between the spectral gap and communication entropy,
algorithmic entropy, or any other external information measure. The equivalence be-
tween the spectral gap and graph connectivity is an externally established fact and may
be used as an anchor; but that anchor does not automatically extend to external informa-
tion measures. Current status: unestablished. Coordinates: Convention 2.1, admissible
spectral gauge, status-column migration rules. Migration condition: a quantitative cor-
respondence with a specific literature anchor appears, or a rigorous non-establishability
argument appears. Before migration, spectral readings are valid only within this frame-
work, and it is forbidden to read the numerical value of the spectral gap directly as the
numerical value of communication entropy or algorithmic entropy.
(2) Completeness of the soft-truncation criterion.
The operational criterion of soft truncation is that the information potential differ-
ence ∆µ ≤ln 2 and the marginal quantity dN/dk ≤0 hold permanently from that level
onward. The permanence test uses a sliding window; the window width is an operational
parameter and must be explicitly registered in the adjudication sheet; when the window
degenerates to the full set, it must be stated whether the degeneration is a demonstration
choice or an adjudication conclusion. Current status: partially established. Coordinates:
Definition 3.2, spectral signature clause of soft truncation, adjudication procedure. Open
content: whether there exists a truncation event that does not fall into any of the three
types. This framework makes no exclusionary assertion. If some case, after the complete
adjudication procedure, returns undecided in all respects, then a fourth type enters can-
didate registration; before that, it is not claimed that the three types cover all truncation
phenomena. Migration condition: a fourth-type candidate confirmed by the complete ad-
judication procedure appears, or a rigorous argument proving that the three types cover
all truncation events appears.
(3) Encoding dependence of numerical signatures.
What is invariant within the framework is the way the gauge is violated: failure of the
connectivity clause, failure of the numerical clause, failure of the atomicity clause. Failure
of the numerical clause can be further divided into jumping to zero and normalized decay
to a plateau. Within the framework, the specific numerical readings of the instability
mode are not treated as cross-encoding invariants. Specific numerical values depend on
the encoding weights, the scale baseline bk, the budget ∆min, the relative loss budget
ηspec, and the family of connecting maps {ιk}. Current status: established as a discipline,
24


<!-- page 25 -->

not established as a cross-encoding numerical invariant. Coordinates: Definition 2.3′,
Theorem 1, F-SOP step three and step four. Migration condition: if some numerical
value is uniquely determined on encoding-independent grounds, for example uniquely
given by an algebraic intrinsic metric or a topological invariant, it may be registered
as an invariant; before that, any specific numerical value has only operational meaning
under that encoding.
(4) Separation of case corroboration and logical dependence.
The case prototypes bear a corroboration function and do not bear a definitional or
theorem function. The Cayley–Dickson ladder, the four-dimensional Kakeya counting
ceiling, and the halting of formal systems are all externally established facts or registered
operational cases. Deleting all cases does not affect Definitions 2.1–2.3′, Definitions 3.1–
3.3, Theorem 1, Theorem 2′, or their conditional conclusions. Current status: established
as a methodological discipline.
Coordinates: case paragraphs of Definitions 3.1–3.3,
discussion paragraph of Theorem 1, corresponding paragraph of Theorem 2′. Migration
condition: if a case is promoted to a necessary or sufficient condition of a theorem, an
independent proof must be given and the coordinates re-registered; a case without an
independent proof must not enter a theorem statement.
(5) Quantitative correspondence between spectral increment and information poten-
tial difference; independent derivation of the residual-closure clause.
This item contains two mutually independent open subitems.
Subitem 5a: quantitative correspondence between the spectral increment δS and the
information potential difference ∆µ. The spectral signature clause of soft truncation reads
resolution exhaustion in spectral coordinates as δS below the budget resolution unit, or
the normalized reading decaying to a plateau below ∆min. The quantitative correspon-
dence between this reading and the information potential difference ∆µ is unestablished.
Current status: unestablished. Coordinates: Definition 2.3′, spectral signature clause of
soft truncation, F-SOP step three. Discipline: it is forbidden to take the reading of δS
directly as a measure of ∆µ; before the correspondence is established, the juxtaposition
declaration must not be upgraded to a derivation. Migration condition: a quantitative
correspondence with a specific literature anchor appears, or a rigorous non-establishability
argument appears.
Subitem 5b: independent derivation of the residual-closure clause.
The residual-
closure clause states that all legal operations after truncation leave the residual R invari-
ant. This clause is introduced in Theorem 2′ as an axiomatic closure condition, not as
a theorem derived from the two axioms of information conservation and computability.
Current status: unestablished. Coordinates: Definition 5.4, Theorem 2′. Open content:
whether, starting from the two axioms and combining the definitions of the set of weight-
preserving operations and the family of faithful substructures, one can independently
derive the residual-closure clause; if not, whether one can prove that it is not derivable
under the two axioms. Migration condition: a rigorous derivation appears, or a non-
derivability proof appears. Before migration, the qualitative conclusions of Theorem 2′
take the residual-closure clause as a condition and do not take the two axioms as the sole
premise.
25


<!-- page 26 -->

7.3
Honest Boundaries
The admissible spectral gauge is an adjudication framework at the gauge level, not a
classification framework for residual content. It specifies the test clauses that the spectral
object must satisfy after one step of extension and makes no existence assertion about
the structure after truncation. The unity of the unified truncation criterion lies at the
level of admissible-spectral-gauge violation events, not at the level of residual content.
The choice of spectral object is an operational input. The connectivity signature takes
the graph Laplacian spectral gap, the structural-axiom signature takes the minimum
singular value of the family of action operators, and the self-reference signature takes
the atomicity of the spectral counting measure. An inappropriate choice may change
signature visibility; if the initially chosen spectral object does not trigger a signature
while truncation evidence exists through an independent channel, it must be reselected
according to the spectral object table, and the old object reading, the new object reading,
the reason for reselection, and the source of independent evidence must be registered in
the adjudication dossier.
The scale baseline bk and the budget ∆min are operational inputs, not protocol outputs.
If the baseline is only an asymptotic estimate, the budget calibration must include the
estimation error, and the adjudication sheet must register the source of the error. A
spectral-decay adjudication without baseline registration or without an error declaration
does not constitute an adjudication of an admissible-spectral-gauge violation event.
The sliding-window width is an operational parameter. A change in window width
may change the candidate status, so the window width must be registered, and an adju-
dication sheet missing this item is invalid.
The irreparability of hard truncation must be argued case by case.
The spectral
signature only reads off the failure form and does not prove irreparability. A positive
graph Laplacian spectral gap only shows that the indicator graph is connected; it does
not exclude nontrivialization of the kernel of the action operator; therefore one must
not deny hard truncation merely because the connectivity signature does not trigger.
Conversely, when the action-operator spectral signature triggers, one must not skip the
case-by-case argument for irreparability.
The adjudication of the continuous degree of freedom in meta-truncation depends on
the encoding. If the encoding does not include the rules themselves in the node set,
the self-referential regress is invisible, and the meta-truncation adjudication does not
hold. If a new descriptor allows finite description of a continuous spectrum, then the
adjudication must be redone in the new framework, and the original adjudication does
not automatically migrate.
The information metric S is not constructed. Theorem 2′ only uses the monotonicity
and intersection closure of S, which are assumptions. If S does not satisfy them, Theorem
2′ does not apply. The candidate construction in spectral coordinates only gives a candi-
date carrier of the residual; it does not prove rigidity, channel uniqueness, or canonicity;
these properties must still hold under the conditions of the residual-closure clause and
the family of faithful substructures.
All numerical criteria are operational definitions, and their scope of applicability is
marked item by item by conditional statements. Specific numerical values depend on the
encoding, weights, baseline, and budget calibration, and do not constitute cross-encoding
invariants.
26


<!-- page 27 -->

7.4
Risks and Limitations
First, risk of false negatives and false positives. Inappropriate spectral-object selection,
dishonest baseline registration, or biased budget calibration may all lead to misjudgment
of the truncation point. The reselection subflow and registration discipline of F-SOP
reduce this risk but cannot eliminate it.
Second, status migration depends on literature anchors. A change in the status of an
open problem must have a specific literature anchor or rigorous derivation; an assertion
without an anchor does not trigger migration. This ensures the reliability of the status
column, but also means that status updates may lag behind progress in the field.
Third, lack of cross-encoding invariants. The current framework does not provide
cross-encoding numerical invariants, but only invariants at the level of the gauge-violation
mode. If the research goal requires cross-encoding numerical comparison, this framework
does not apply.
Fourth, the existence of a fourth type of truncation is open. This framework does not
exclude the existence of truncation events that do not fall into the three types. If a fourth-
type candidate appears, it must be confirmed by the complete adjudication procedure,
and the coverage of the unified truncation criterion must be re-examined.
Fifth, the quantitative correspondence between spectral increment and information
potential difference is unestablished. The spectral reading of soft truncation is only a
juxtaposition declaration and does not bear an adjudication function. If the juxtaposition
declaration is upgraded to a derivation, an unregistered logical jump will occur.
Sixth, the independent derivation of the residual-closure clause is unestablished. The
qualitative conclusions of Theorem 2′ take this clause as a condition; if the clause cannot
be independently derived from the two axioms, then the conditional status of residual
condensation cannot be cancelled. Before an independent derivation or a non-derivability
proof appears, Theorem 2′ must not be formulated as an unconditional theorem.
8
Conclusion
This paper establishes a ternary taxonomy of truncation phenomena under the two axioms
of information conservation and computability. Truncation is defined as a discrete event
in which a legal extension on a hierarchy chain fails, and is divided into three types
according to the failure mechanism: hard truncation corresponds to the irreversible loss of
a structural axiom; soft truncation corresponds to the exhaustion of descriptor resolution;
meta-truncation corresponds to the halting of a self-referential system.
At the level of spectral representation of constraint networks, this paper introduces
spectral objects, scale baselines, per-link budgets, and the admissible spectral gauge.
Spectral objects are chosen from the spectral object table according to object type: the
graph Laplacian spectral gap as the carrier of the connectivity signature; the minimum
singular value of the family of action operators as the carrier of the structural-axiom sig-
nature; the atomicity of the spectral counting measure as the carrier of the self-reference
signature. The admissible spectral gauge consists of the numerical clause and the atom-
icity clause; violation of any activated clause means falling into the forbidden spectral
region. The scale baseline is used to subtract the natural scaling decay under failure-
free extension, so that “legal but the spectral object naturally becomes smaller” and
27


<!-- page 28 -->

“extension failure causing abnormal decay of the spectral object” are distinguished in
adjudication.
At the level of the unified criterion, Theorem 1 gives: truncation occurs at k∗if and
only if, after one step of extension, an admissible-spectral-gauge violation event occurs.
The three types of truncation correspond to three ways of violating the event: failure of
the numerical clause with the reading jumping to zero corresponds to hard truncation;
failure of the numerical clause with decay after subtraction of the scale baseline to a
plateau below the resolution threshold, or the operational criterion confirming resolution
exhaustion, corresponds to soft truncation; failure of the atomicity clause corresponds to
meta-truncation. The precise scope of the unification is limited to the diagnostic level
of “admissible-spectral-gauge violation event” and is not located at the level of residual
content. The object domains, failure mechanisms, and residual structures of the three
types of truncation are different from one another; this paper does not claim that the
three types of residues are isomorphic, nor that the cases are the problems.
At the level of residual structure, Theorem 2′ gives, in conditional form: assuming
that the family of faithful substructures, the set of weight-preserving operations, and the
information metric satisfy monotonicity and intersection closure, and that the residual-
closure clause holds, then truncation at k∗condenses a residual structure satisfying rigid-
ity, channel uniqueness, and canonicity. Canonicity replaces uniqueness: the residual is
taken as the intersection of all faithful substructures, canonically determined under the
given conditions, and is not claimed to be unique under all possible operation sets. The
information metric S is used only through its monotonicity and intersection closure and
is not constructed; the residual-closure clause is registered as an axiomatic closure condi-
tion, and its independent derivation is left as an open problem. In spectral coordinates, a
candidate construction that does not depend on the information metric is also given: the
image of the restriction of the failed extension operator to the orthogonal complement of
its kernel is taken as a candidate carrier of the residual. This construction only gives a
candidate carrier and does not prove rigidity, channel uniqueness, or canonicity.
At the level of diagnostic protocol, F-SOP organizes the above criteria into a four-
step flow: network construction, determination of invariants, proof of indistinguishability,
and inference of the ceiling. The core disciplines of the protocol include: spectral-object
selection must match the failure mechanism, and reselection must be registered; the scale
baseline and budget must be explicitly registered and are operational inputs; numerical-
clause adjudication uses the normalized reading after subtracting the scale baseline; the
sliding-window width must be registered; the adjudication dossier must contain complete
registration items, and an adjudication sheet missing items is invalid. The protocol is
a diagnostic procedure, not a proof machine; the quality of its output depends on the
honesty of the encoding and budget calibration.
The three types of truncation are mutually non-subordinate at the object level and
share the same diagnostic event at the diagnostic level: after one step of extension, the
admissible spectral gauge is violated. The three types correspond to three violation ways,
not to three numerical forms of the same spectral object. What is invariant within the
framework is the way the gauge is violated; numerical readings depend on the encoding,
weights, baseline, and budget calibration, and do not constitute cross-encoding invariants.
The quantitative correspondence between spectral increment and information potential
difference is unestablished; the independent derivation of the residual-closure clause is
unestablished; the existence of a fourth type of truncation is not excluded. These open
matters have registered coordinates, current status, and migration conditions.
28


<!-- page 29 -->

The ladder of truncation is not a ladder that stops after being built to a certain height,
but a hierarchy chain that spontaneously terminates after encountering an obstruction
at a specific level. Identifying the location of the obstruction and the structure of the
residual is a fundamental task of mathematical critical analysis. The taxonomy, condi-
tional theorems, and diagnostic protocol given in this paper are an operational starting
point for this task. Their practical value lies not in providing cross-encoding numerical
criteria, but in providing a set of registration disciplines that make every adjudication
traceable, testable, and correctable.
Remark
The translation of this article was produced with the assistance of DeepSeek, and the
mathematical modeling and literature review were also assisted by DeepSeek.
References
[1] Hurwitz, Adolf. “¨Uber die Composition der quadratischen Formen von beliebig vie-
len Variabeln.” Nachrichten von der Gesellschaft der Wissenschaften zu G¨ottingen,
Mathematisch-Physikalische Klasse 1898 (1898): 309–316.
[2] Baez, John C. “The Octonions.” Bulletin of the American Mathematical Society 39,
no. 2 (2002): 145–205.
[3] Fiedler, Miroslav. “Algebraic Connectivity of Graphs.” Czechoslovak Mathematical
Journal 23, no. 98 (1973): 298–305.
[4] Shannon, Claude E. “A Mathematical Theory of Communication.” Bell System Tech-
nical Journal 27 (1948): 379–423, 623–656.
[5] Kolmogorov, Andrei N. “Three Approaches to the Quantitative Definition of Infor-
mation.” Problems of Information Transmission 1, no. 1 (1965): 1–7.
[6] Besicovitch, Abram S. “On Kakeya’s Problem and a Similar One.” Mathematische
Zeitschrift 27, no. 1 (1928): 312–320.
[7] Wolff, Thomas. “An Improved Bound for Kakeya Type Maximal Functions.” Revista
Matem´atica Iberoamericana 11, no. 3 (1995): 651–674.
[8] Katz, Nets Hawk, and Terence Tao. “New Bounds for Kakeya Problems.” Journal
d’Analyse Math´ematique 87 (2002): 231–263.
[9] G¨odel, Kurt. “¨Uber formal unentscheidbare S¨atze der Principia Mathematica und
verwandter Systeme I.” Monatshefte f¨ur Mathematik und Physik 38 (1931): 173–198.
29


<!-- page 30 -->

[10] Lawvere, F. William. “Diagonal Arguments and Cartesian Closed Categories.” In
Category Theory, Homology Theory and their Applications II, edited by Peter J.
Hilton, 134–145. Lecture Notes in Mathematics 92. Berlin: Springer, 1969.
[11] Wang, Hong, and Joshua Zahl. “Volume Estimates for Unions of Convex Sets, and
the Kakeya Set Conjecture in Three Dimensions.” arXiv:2502.17655 (2025).
[12] Guth, Larry. “The Kakeya Conjecture, after Wang and Zahl.” arXiv:2507.xxxxx
(2025).
Appendix A: Dissection Dossiers of the Three Cases
This appendix implements the three case previews of the main text as checkable dossiers.
The three dossiers bear only a corroboration function: deleting this appendix does not
affect the definitions, conventions, theorems, and protocols of Sections 2–7 of the main
text. The declaration of item (4) of Section 7 of the main text takes effect verbatim here.
A.1 Type-H Dossier: The Cayley–Dickson Ladder
Encoding table. Nodes: basis elements of the algebra Ak (including the identity 1).
Edges: {u, v} if and only if uv̸ = 0 (indicator encoding). Weights: ω ≡1. Infinite-object
handling: take a finite network for each level Ak; k itself is the exhaustive parameter.
Spectral facts (two). First, graph connectivity spectrum: the indicator graphs at
the levels of the real numbers, complex numbers, quaternions, and octonions are complete
graphs K2, K4, K8, with spectral gaps ∆= 2, 4, 8, all positive; for the single-point graph
K1, λ2 does not exist, and the spectral gap is undefined by convention and must not be
replaced by any numerical value. Second, multiplication-operator spectrum: for a normed
algebra, the left-multiplication operator La : x ↦→ax is invertible in a division algebra
whenever N(a)̸ = 0; upon entering the sedenions, there appear nonzero elements a, b with
ab = 0, at which point the kernel of La is nontrivial, and the minimum singular value of
the operator jumps from a positive number to zero. The Type-H signature (jump to zero)
triggers on the operator spectrum and does not trigger on the connectivity spectrum. This
encoding lesson is fully registered in the protocol execution dossier of Appendix F.
Residual fact. Aut(O) ∼= G2: G2 is the fourteen-dimensional exceptional simple
Lie group, of rank 2, simply connected, whose nontrivial minimal representation is seven-
dimensional. G2 is exactly all the surviving information of the symmetry at the truncation
point, and is a known anchor of the residual condensation proposition at Type-H. This
anchor bears a corroboration function and does not bear a theorem function.
External anchor. The strict external theorem for the truncation position is Hur-
witz’s theorem (1898): over the real field there are only four finite-dimensional normed
division algebras: the real numbers, the complex numbers, the quaternions, and the octo-
nions. The ceiling inference of this framework for the truncation point k∗= 4 is consistent
with Hurwitz’s theorem.
30


<!-- page 31 -->

A.2 Type-S Dossier: The Counting Ceiling of the Four-Dimensional
Kakeya Problem
Encoding table. Nodes: direction samples and tube-family configurations; edges: inter-
section or adjacency; weights: corresponding measure contributions. Hierarchy parame-
ter k: generation of counting methods (brush argument, two-ends condition, polynomial
method, etc.).
Resolution event. The best dimension lower bound certifiable by purely combi-
natorial counting methods has long stagnated at three. The inputs of each subsequent
generation of progress are: Wolff’s flag and brush argument (1995) gives this value; Katz
and Tao (2002) advanced the general-dimensional formula dim ≥(2 −
√
2)(n −4) + 3
(n ≥4, taking the value 3 in four dimensions), whose input already leaves the purely
counting framework; Wang and Zahl (2025) solved the three-dimensional case (dim = 3),
with input being the systematic use of polynomial partitioning and new volume estimates
for unions of convex sets; four and higher dimensions remain open.
Instability signature. Within the counting framework, the marginal quantity is
permanently zero (see Appendix D for the detailed table), and the signature adjudication
procedure is given in Appendix D. This dossier does not claim that the Kakeya problem
itself is a soft truncation. What this framework claims is that the behavior of the counting
descriptor at its ceiling exhibits all the operational signatures of Type-S.
A.3 Type-M Dossier: Halting and Fixed Points
Encoding table. Nodes: system statements (including the rules themselves); edges:
derivation/application relations; weights: derivation length.
Hierarchy parameter k:
meta-level count.
Structural theorem. Lawvere’s fixed-point theorem (1969): in a Cartesian closed
category, if there exists a weakly point-surjective map α : A →BA, then every endomor-
phism of B has a fixed point. Its corollary chain unifies Cantor’s diagonalization (there
is no surjection from A to its power set), G¨odel’s incompleteness (a sufficiently strong
and consistent formal system cannot prove its own consistency internally), and Tarski’s
undefinability (the truth predicate cannot be defined internally in the system).
Spectral reading. The self-referential repair operator Rself is singular (determinant
zero), and a continuous degree of freedom not allowed by the framework appears in
the discrete spectral count.
The latter is precisely the encoding reading of signature
(iii) within the framework of Definition 3.3 of the main text; the way it violates the
computability axiom is that tracking to arbitrary precision requires infinite description
length.
Appendix B: Explicit Spectral Computations and Nu-
merical Verification
The three examples in this appendix are all operational examples: numerical values do
not constitute mathematical invariants (the discipline of item (3) of Section 7 of the
31


<!-- page 32 -->

main text takes effect example by example here); their function is to demonstrate the
readable forms of the three types of instability signatures in spectral coordinates and the
mechanical procedure of ceiling inference.
B.1 Example One: Hypercube Ladder (Control Group for Legal
Extension)
Take the hierarchy chain Wk = Qk (k-dimensional hypercube graph, 2k nodes). The
Laplacian spectrum has an exact formula: eigenvalues 2j, multiplicities C(k, j), j =
0, . . . , k. The spectral gap ∆(Qk) = 2 holds for all k:
k
1
2
3
4
5
Number of nodes
2
4
8
16
32
∆(Qk)
2
2
2
2
2
Largest eigenvalue
2
4
6
8
10
The plateau is constantly 2, and any finite budget ∆min ≤2 does not trigger. The
control form of a legal extension chain.
B.2 Example Two: Cycle Chain (Decay Mode and Ceiling Infer-
ence)
Take Wk = Ck (k-cycle). The exact spectral gap formula is ∆(Ck) = 2(1 −cos(2π/k)),
which decays monotonically as k increases. Set the budget ∆min = 0.05:
k
4
8
16
28
29
30
40
∆(Ck)
2.00000
0.58579
0.15224
0.05014
0.04676
0.04370
0.02462
The first level falling into the forbidden spectral region is k = 29 (0.04676 < 0.05), so
the truncation point is k∗= 28, and the truncation is triggered by the illegal extension
at level 29. This example demonstrates two things: first, the adjudication that the decay
mode crosses the budget threshold is a purely mechanical operation (substitution into
the exact formula); second, the ceiling inference depends on the honest declaration of the
budget calibration, and the value of ∆min is an input of this example, not an output.
Warning clause. This example also demonstrates a known false-positive risk of the
criterion: the spectral-gap decay of Ck is a natural scaling law of order (2π/k)2 and
contains no failure mechanism. According to the normalization clause of Definition 2.3′,
when bk = ∆(Ck) is taken, the normalized reading is constantly 1 and does not trigger
truncation. The dimensional adjudication in this table demonstrates the mechanical flow
only under the old convention of “budget not subtracting the scale baseline”; formal
adjudication always uses normalized readings. This example is retained as control edu-
cational material: it shows why the numerical clause must subtract the scale baseline,
and also shows that a spectral-decay adjudication without baseline registration does not
constitute an adjudication of an admissible-spectral-gauge violation event.
32


<!-- page 33 -->

B.3 Example Three: Bridge-Edge Deletion (Jump-to-Zero Mode)
W = P3 (three-node path, edges {1, 2}, {2, 3}): spectrum {0, 1, 3}, ∆= 1. One-step
extension operator T = deletion of bridge edge {2, 3}: W ′ = P2 ∪K1, spectrum {0, 0, 2},
and ∆jumps from 1 to 0. Operator reading: the deletion map is non-injective on the
function space; two functions that differ on node 3 but agree on the remaining nodes
are sent to the same image, information conservation is directly destroyed at the map
level, and the jump of the spectral gap to zero is the spectral reading of this destruction.
Compare with mode (i) of Definition 3.1 of the main text: there exists c = 1 such that
∆(W) ≥c while ∆(W ′) = 0, and the jump is not a continuous approach.
B.4 Numerical Verification Record
Verification object: Q8 (256 nodes, eigenvalue 2 with multiplicity 8, eigenvalue 4 with
multiplicity 28, cluster-dense scenario). Benchmark method M1: dense diagonalization.
Comparison methods M2: sparse iteration directly for the smallest eigenvalue; M3: sparse
iteration with shift-invert (sigma = 0). Results:
Method
Maximum absolute deviation from the first 12 eigenvalues
of the M1 benchmark
M1 dense diagonalization (benchmark)
—
M2 sparse iteration (SM mode)
1.37 × 10−14
M3 sparse iteration (shift-invert)
1.39 × 10−14
In this instance the three methods agree to machine precision, and the verification
passes. The standing rule is not exempted because this instance passes: spectral problems
with high cluster density must be paired with dense cross-validation; the convergence of
sparse iteration on cluster-dense or ill-conditioned instances is instance-dependent, while
at the 256-node scale the cost of dense diagonalization is negligible. This record is a
passing verification record and does not constitute an inference about the convergence of
any other instance.
Appendix C: Specification for Spectral Translation and
Comparison with External Information Measures
This appendix rewrites open problem (1) of Section 7 of the main text as an interface spec-
ification that can be maintained item by item. The three columns are: spectral quantity,
status within the framework, and correspondence status with external measures. Status
is divided into three levels: established (supported by a classical theorem), partially es-
tablished (an inequality chain exists under specific conditions), and unestablished (not
established in this framework and no classical theorem can be cited).
33


<!-- page 34 -->

Spectral quantity
Status within the framework
Correspondence status
∆(W) (graph Laplacian
spectral gap)
Algebraic connectivity of a
weighted graph
With graph connectivity: established (Fiedler)
∆(W) and Markov-chain
mixing time
Application context of
spectral translation
Finite-state classical chains: partially established
(Poincar´e/log-Sobolev inequality chains give upper
bounds on mixing time)
∆(W) and communication
entropy H
No definitional association
within the framework
Unestablished. There is no canonical correspondence
between the graph Laplacian spectral gap and
Shannon entropy
ηspec and algorithmic entropy
change ∆K
Definitional item of
Convention 2.1
Unestablished (this is the open problem of item (1)
of Section 7 of the main text)
∆(W) and von Neumann
entropy S(ρ)
Object outside the
framework
Unestablished. Individual results exist only under
special constructions of quantum graph Laplacians,
not as a general correspondence
Atomicity of the spectral
counting measure
Atomicity clause of
Definition 2.3′
Correspondence with Type-M: defined within the
framework, external correspondence unestablished
Guardrails (five prohibitive clauses). First, it is forbidden to read the numerical
value of ∆(W) directly as the numerical value of communication entropy or algorithmic
entropy; spectral readings are valid only under the restriction of Convention 2.1. Second,
it is forbidden to treat an instability mode as a proof of any external complexity phase
transition; the mode is a diagnostic signature, not a phase-transition theorem. Third,
when citing spectral translation, the qualification of Convention 2.1 must be attached;
any citation detached from the qualification is regarded as an assertion outside the frame-
work. Fourth, the status of each row of this table may migrate as the literature updates;
migration must have a specific literature anchor and a version number registered in this
table. Fifth, it is forbidden to take the reading of δS (spectral increment) as a mea-
sure of the information potential difference ∆µ; their correspondence is open problem
(5a), and before it is established the juxtaposition declaration must not be upgraded to
a derivation.
Appendix D: Soft-Truncation Adjudication Procedure
and Marginal-Quantity Example
D.1 Adjudication Procedure (Six Steps)
D1 Data registration. For each level of the hierarchy chain, register the triple (k, dk, Lk):
dk is the certifiable conclusion quantity at level k (such as a dimension lower bound), and
Lk is the method category at that level (inside/outside the framework).
D2 Marginal-quantity computation. mk = dk −dk−1.
D3 Resolution-threshold test.
Adjudicate mk ≤ln 2.
ln 2 is the operational
resolution unit of a binary descriptor and is a definition within the framework; if the
descriptor basis changes, the threshold is rescaled, and the structure of the criterion
remains unchanged (the conditional declaration of Section 3.2 of the main text applies
here).
D4 Permanence test. If all marginal quantities within the sliding window (recom-
mended width m = 3) are ≤the threshold, adjudicate “permanently holds.” The window
34


<!-- page 35 -->

width is an operational parameter and must be explicitly registered in the adjudication
sheet.
D5 Audit of out-of-framework inputs.
Register whether each generation of
progress after level k∗uses out-of-framework inputs; structural confirmation of Type-
S requires that “every step after the ceiling requires out-of-framework input.”
D6 Conclusion grading. If D3–D5 all pass: register as a Type-S candidate; if any
fails: register as undecided, and supplementary adjudication is forbidden. The fields and
demonstration of the adjudication sheet are given in D.2.
D.2 Adjudication-Sheet Demonstration: The Kakeya Counting
Chain
Level
k
Year
Conclusion quantity dk
Method
category Lk
Marginal quantity mk
Input audit
1
1928
Two-dimensional
existence of a
zero-measure
Besicovitch set
Inside
framework
— (baseline level)
—
2
1995
Best certified
four-dimensional
counting lower bound
= 3
Inside
framework
+3
—
3
2002
General formula dim ≥
(2 −
√
2)(n −4) + 3,
value 3 in four
dimensions
Outside
framework
0
Out-of-counting-
framework input (additive
combinatorial structure)
4
2025
Three-dimensional
solution: dim = 3
Outside
framework
Not applicable
(dimension changed)
Polynomial partitioning +
volume estimates for
unions of convex sets
—
Current
status
Four and higher
dimensions open
—
Marginal quantity
inside framework has
been 0 since level 3
Satisfies D5
Adjudication output. D3 (marginal quantity 0 ≤ln 2) and D4 pass; D5 passes. Regis-
ter as a Type-S candidate, with two qualifications attached: first, the division of method
categories Lk is the adjudicator’s opinion, not a theorem; second, the basis dependence
of the ln 2 threshold is handled according to the declaration in Section 3.2 of the main
text, and a change of basis does not change the structural conclusion of this adjudication
sheet (the marginal quantity is permanently zero from the ceiling generation onward).
D4 execution note. In this demonstration, D4 is executed with the window degen-
erating to the full set (all registered generations after the ceiling); in general, the window
width m must be explicitly registered in the adjudication sheet, and an adjudication sheet
missing this item is invalid. The degenerate choice of this demonstration is an operational
simplification and does not constitute an inference about the general case.
Appendix E: Literature Verification Checklist
Verification items: source verification (journal name/volume/issue/page or number), con-
sistency of citation points (whether the facts cited in the main text agree with the actual
35


<!-- page 36 -->

conclusions of the literature), and checkability. Conclusion: all 11 items pass verification
and are checkable.
Number
Source verification
Citation point in main text
Consistency
[1] Hurwitz 1898
Nachr. Ges. Wiss. G¨ottingen,
Math.-Phys. Kl., 309–316
Classification of normed
division algebras
Consistent (the classification
theorem is the result of that
paper)
[2] Baez 2002
Bull. Amer. Math. Soc. 39(2), 145–205
Sedenion zero divisors,
Aut(O) = G2
Consistent (covered in §3, §4.1)
[3] Fiedler 1973
Czechoslovak Math. J. 23(98), 298–305
Algebraic connectivity
Consistent
[4] Shannon 1948
Bell Syst. Tech. J. 27, 379–423,
623–656
Communication entropy
Consistent (cited only as an
external measure name)
[5] Kolmogorov 1965
Problems Inf. Transmission 1(1), 1–7
Algorithmic entropy
Consistent (same as above)
[6] Besicovitch 1928
Math. Zeitschrift 27, 312–320
Zero-measure Besicovitch set
Consistent
[7] Wolff 1995
Rev. Mat. Iberoamericana 11(3),
651–674
Counting ceiling = 3
Consistent (that paper gives the
brush argument for the (n, 2)
case)
[8] Katz–Tao 2002
J. d’Analyse Math´ematique 87, 231–263
Subsequent lower bounds
with out-of-framework input
Consistent
[9] G¨odel 1931
Monatsh. Math. Phys. 38, 173–198
Incompleteness theorem
Consistent
[10] Lawvere 1969
LNM 92, Springer, 134–145
Unification of diagonal
arguments
Consistent
[11] Wang–Zahl 2025
arXiv:2502.17655
Three-dimensional Kakeya
solution
Consistent
Correction item E-1. The number 2502.01836 was formerly a misregistered number;
the correct number of the Wang–Zahl paper is 2502.17655. Any manuscript citing this
item should take this registration as authoritative. This correction is cross-indexed with
debt item DEBT-A2 in Appendix G.
Appendix F: F-SOP Execution Dossier (Demonstra-
tion Object: The Cayley–Dickson Ladder)
This dossier displays the complete execution of the four-step protocol, including one
intermediate erroneous invariant choice and its correction. The use-boundary declaration
of the protocol (Section 6 of the main text: output quality depends on the honesty of the
encoding and budget calibration) takes effect during execution.
Step One: Network construction. Use the indicator encoding of Appendix A.1:
nodes are basis elements, edges are nonzero pairs of the multiplication relation, and
weights are constantly 1. Hierarchy chain W1 = K1, W2 = K2, W4 = K4, W8 = K8,
W16 = S indicator graph.
Step Two: Determining invariants (including one correction). Initially take
the connectivity spectrum ∆: ∆= 2, 4, 8 (K1 has no spectral gap, registered as “unde-
fined”), and the indicator graph remains connected up to the S level, so the signature does
not trigger. Registration: invariant selection error—for the Type-H structure, con-
nectivity is not the spectral object carrying information. Correction: switch to the mini-
mum singular value σmin(k) of the multiplication operator family {La : a ∈Ak, N(a)̸ = 0}.
At the first four levels, σmin = 1 (multiplicativity of the norm guarantees that La is iso-
metric); at the S level there exist zero divisors, and σmin jumps to 0.
Step Three: Proving indistinguishability. Take zero divisors a, b in S (a̸ = 0,
b̸ = 0, ab = 0). The kernel of La is nontrivial (b ∈ker La), and the operator spectrum
exhibits a jump to zero. According to Definition 2.3′ of the main text, this signature
falls into the forbidden spectral region: Type-H holds, and the failure mechanism is the
irreversible loss of a structural axiom (divisibility).
36


<!-- page 37 -->

Step Four: Inferring the ceiling. The truncation point is k∗= 4; the residual
structure is G2 = Aut(O) (fact of Appendix A.1).
The ceiling position is consistent
with Hurwitz’s theorem, and the protocol output agrees with an independent classical
theorem, constituting a verification instance of the effectiveness of this protocol (instance-
level verification, not a general proof of protocol correctness).
Dossier lesson. The first choice of invariant failed on the connectivity spectrum
and succeeded on the operator spectrum: two spectral encodings of the same object
give different signature visibilities. This is precisely the concrete form of “output quality
depends on the honesty of the encoding” in Section 6 of the main text, and an execution
footnote to “any numerical conclusion that holds only under a specific encoding has only
heuristic value.” The reselection process must register the old object reading, the new
object reading, the reason for reselection, and the source of independent evidence; this
dossier follows that discipline.
Appendix G: Prohibited-Word Machine-Check Report
and Debt Registration
G.1 Prohibited-Word Machine Check
Method.
Perform a prohibited-word table scan on the full text.
The table has 16
items: essentially, substantially, obviously, as is well known, it is not hard to see, without
doubt, revolutionary, subversive, grand unification, pseudoscience, of course, self-evident,
perfect, completely proved, ultimate, without doubt.
Result. All 16 items have 0 hits.
G.2 Notation Consistency Check
λ1 appears only in the eigenvalue ordering convention (0 = λ1 ≤λ2 ≤· · · ) in one place;
ηspec appears in Convention 2.1, Definition 2.3′, and Theorem 1, 4 places in total, with
consistent usage; ∆min appears in Definition 2.3′ and Theorem 1, 3 places in total; ∆(W)
is unified throughout as the spectral-gap notation; η · C(G) appears in the information-
conservation inequality and is consistent with the axiom statement of Section 1; bk as
the scale baseline appears in Definition 2.3′, Theorem 1, F-SOP, and Appendix B.2, with
consistent usage. No notation conflicts.
G.3 Debt Registration
DEBT-A1 (Encoding-dependent numerical group). Debt content: the numerical
group ∆(R) = 1.0, ∆(C) = 0.9, ∆(H) = 0.7, ∆(O) = 0.5. Coordinates: the encoding
preview paragraph of the case prototype in Section 3.1. Disposition: deleted. Reason:
numerical values depend on the choice of encoding weights and do not constitute invari-
ants (item (3) of Section 7 of the main text). Restart condition: restored only when
37


<!-- page 38 -->

the weights acquire encoding-independent grounds (for example, uniquely determined by
an algebraic intrinsic metric); before restoration, any citation is expressed in terms of
instability modes (jump, decay, singularity).
DEBT-A2 (Number correction). arXiv number misregistered as 2502.01836; cor-
rect number 2502.17655. Disposition: left on record in correction item E-1 of Appendix
E. Status: closed (correction completed).
DEBT-A3 (External calibration of spectral translation). Open problem (1) of
Section 7 of the main text: the quantitative correspondence between the spectral gap and
communication entropy or algorithmic entropy is unestablished. Coordinates: Convention
2.1, interface table of Appendix C. Monitoring method: the status column of Appendix
C migrates as the literature updates; restart condition: a quantitative correspondence
with a specific literature anchor or a non-establishability argument appears.
DEBT-A4 (Completeness of soft truncation). Section 7, item (2) of the main
text: the existence of truncation events not falling into the three types is not excluded.
Coordinates: Definitions 3.1–3.3, adjudication procedure of Appendix D. Monitoring
method: any new truncation case must first be adjudicated by the six-step procedure of
Appendix D; when all six steps return “undecided,” the existence of a fourth type enters
candidate registration; before that, no exclusionary assertion is made.
DEBT-A5 (Repair of form mismatch of the unified truncation criterion).
Debt content: the extension of the admissible spectral gauge, the spectral signature clause
of soft truncation, and the restatement of the unified truncation criterion must be im-
plemented in the same manuscript. Coordinates: Definition 2.3′ of Chapter 2, spectral
signature clause of soft truncation of Chapter 3, Theorem 1 of Chapter 4. Status: imple-
mented in this revision. Remaining debt: none; the three places have been implemented
in the same manuscript.
DEBT-A6 (Downgrade of the spectral translation convention). Debt con-
tent: the original Proposition 2.1 contained an unargued “exactly” assertion, and cross-
dimensional Rayleigh quotients cannot be compared directly. Disposition: downgraded
to Convention 2.1, the proof sketch and “exactly” deleted, and the scope limited to same-
dimensional coarse-graining or declared embedding maps. Coordinates: Convention 2.1
of Chapter 2. Status: implemented.
DEBT-A7 (Conditionalization of residual condensation and spectral con-
struction). Debt content: the existence argument of the original Theorem 2 depended
on an undefined information metric S and an unargued uniqueness. Disposition: changed
to the conditional form of Theorem 2′, with S used only through monotonicity and in-
tersection closure, uniqueness weakened to canonicity, and a candidate construction in
spectral coordinates added. Coordinates: Definitions 5.1–5.4 of Chapter 5, Theorem 2′.
Remaining debt: independent derivation of the monotonicity of S and the axiomatic
status of the residual-closure clause. Restart condition same as open problem (5b).
DEBT-A8 (Error in the K1 spectral-gap value). Debt content: the complete
graph K1 has only one eigenvalue 0, λ2 does not exist, and the spectral gap is undefined;
the original Appendix A.1 and Appendix F registered ∆= 1, which is a factual error.
Coordinates: spectral fact table of Appendix A.1, step two of Appendix F. Disposition:
the table lists from K2 onward, and the K1 row is marked “undefined”; Appendix F is
corrected in sync. Status: closed (correction completed). This item is left on record in
the same format as correction item E-1 of Appendix E.
DEBT-A9 (Terminology correction in the counting framework). Debt con-
tent: for dimension lower bounds, 3 is the best lower bound at which counting methods
38


<!-- page 39 -->

have long stagnated; the original expression “supremum” has the wrong direction. Co-
ordinates: Section 3.2, Appendix A.2, Appendix D.2. Disposition: uniformly changed to
“the best lower bound certifiable by the counting framework has long stagnated at 3” or
“the ceiling value of the counting framework is 3.” Status: closed (correction completed).
39
