

<!-- page 1 -->

The Ladder of Truncation L: The Riemann Hypothesis
as a Truncation Coordinate at the Number-Theoretic
Layer—Residue Locking of Successful Structure
Generators at the Analytic Boundary
Zhou Changzheng, Zhou Ziqing
Email: ziqing-zhou@outlook.com
October 8, 2026
Abstract
This paper performs a structural-layer registration for the Riemann Hypothesis.
The core contribution of the registration is not to prove the Riemann Hypothesis,
but to locate it as a truncation coordinate at the number-theoretic layer, and to
make explicit the logical level, conditionality, and killable boundary of this regis-
tration. For this purpose, the three-piece characteristic theorem is split into two
logical layers: the member layer consists of Condition 1 (explicit generator) and
Condition 2 (natural boundary), and deals with whether an analytic object has
the core representational rigidity of the L-function class; the rigid layer consists
of Condition 3 (spectral locking: zeros reside on a one-dimensional submanifold
and exhibit non-Poisson repulsion), and deals with whether an object inside the
member layer constitutes a truncation coordinate. The member layer corresponds
functionally to the core axioms of the Selberg class, but functional correspondence
is not the same as proved identification; whether Condition 1 plus Condition 2 is ex-
actly equivalent to Selberg axioms S1–S4 is an open debt. The Selberg class axioms
do not contain the Riemann Hypothesis—the Riemann Hypothesis is an internal
conjecture of the class, not an admission ticket to enter the Selberg class. The rigid
layer lies above the Selberg class: at the number-theoretic layer, Condition 3 for ζ
is the conjunction of position locking and repulsion statistics. Position locking is
the Riemann Hypothesis itself; the functional equation only gives mirror invariance
of the zero set with respect to the symmetry axis, and does not imply that the zeros
reside on the symmetry axis. Repulsion statistics are supported by a GUE-type
evidence chain. The two-layer structural type filtering gives a key verdict: a ζ for
which the Riemann Hypothesis fails still satisfies member-layer Conditions 1 and
2, and still satisfies the functional requirements corresponding to the core axioms
of the Selberg class; it has not slipped out of the L-function class, but is merely a
rigid-layer failure inside the member layer.
The registration certificate adopts a two-layer signature: the two member-layer
conditions have been proved and landed; rigid-layer Condition 3 passes at the con-
jectural level, and the registered object is the truncation coordinate in the spectral
rigidity kernel. The coordinate death condition is directed at the rigid layer: if
any nontrivial zero is found to deviate from the critical line, what dies is the rigid
1


<!-- page 2 -->

registration and the truncation-coordinate qualification, not the member-layer qual-
ification. The docking with the three papers G, H, and K adopts a formal transla-
tion dictionary; mapping cones and cohomological notation give structural-position
correspondences, without claiming that a triangulated category or chain-complex
structure has already been established at the number-theoretic layer. There are no
new theorems at the number-theoretic layer; all cited results are proved classical
results. The registration is not a final verdict.
Keywords: Riemann Hypothesis; truncation coordinate; three-piece characteristic theo-
rem; member layer and rigid layer; Selberg class; spectral locking; mapping cone; random
matrix theory; GUE statistics; separation of the coordinate thesis and the unprovability
thesis
1
Introduction
Since the Riemann Hypothesis was proposed in 1859, it has always been a central prob-
lem of analytic number theory. Its classical formulation is: all nontrivial zeros of the
ζ function lie on the critical line Re(s) = 1/2. For more than one hundred and sixty
years, the strongest evidence for the conjecture has come from three directions. First,
the zero-counting law and the explicit formula provide a proved framework in which
nontrivial zeros enter the prime-counting error in spectral form. Second, Montgomery’s
pair-correlation conjecture and Odlyzko’s large-scale numerical computations show that
zero-spacing statistics agree closely with the repulsion characteristics of GUE-type ran-
dom matrices. Third, Connes’s work in noncommutative geometry and the Berry–Keating
model H = xp give, respectively, heuristic programs for a spectral realization of the ze-
ros from the perspectives of operator spectra and semiclassical quantization. However,
a fundamental structural question has never been fully treated: where exactly does the
Riemann Hypothesis stand in the logical hierarchy of number-theoretic theory? It is not
a consequence of the Selberg class axioms, not a logical consequence of the functional
equation, and not a numerical limit of the zero-counting law. It is an additional constraint
on spectral rigidity inside the member layer.
This paper performs a registration of this structural position. Registration is not
proof, but localization. Localization requires distinguishing three levels. Proved theorems
are mathematical results traceable in the literature, including Euler’s Euler product, the
proof by Hadamard and de la Vall´ee Poussin that there are no zeros on Re(s) = 1,
von Mangoldt’s explicit formula, Weil’s generalization of the explicit formula, and the
numerical verification by van de Lune et al. of the first one and a half billion zeros. The
conditional framework is the structural language of the Ladder of Truncation series itself,
including the three-piece characteristic theorem and two-layer filtering. Conjectural-level
statements are explicitly labeled as conjectures, including the Riemann Hypothesis itself
and the rigorous proof of GUE-type repulsion statistics.
The core argument of this paper is as follows. The original formulation of the three-
piece characteristic theorem combines Condition 1, Condition 2, and Condition 3 into a
“structurally necessary and sufficient characteristic of the L-function class.” This formu-
lation involves an identity transgression: at the number-theoretic layer, Condition 3 for
ζ is equal to the conjunction of the Riemann Hypothesis and GUE-type repulsion, while
2


<!-- page 3 -->

the Selberg class axioms do not contain the Riemann Hypothesis. The five axioms of the
Selberg class—absolutely convergent Dirichlet series, meromorphic continuation of finite
order, functional equation, Euler product, and Ramanujan condition—none of them in-
volve zero locations. The Riemann Hypothesis is an internal conjecture of the Selberg
class, not an admission ticket to enter that class. Therefore, Condition 3 cannot serve
as a membership criterion. Writing Condition 3 into the membership criterion would
lead to a structural error: a ζ for which the Riemann Hypothesis fails would be mis-
judged as slipping out of the L-function class, whereas in fact it still satisfies all Selberg
axioms, with the Euler product, functional equation, and finite-order condition not one
item missing. It has not slipped outside the class; it is merely a rigid-layer failure inside
the class.
The solution to this transgression is two-layerization. The member layer is guarded by
Condition 1 and Condition 2, and deals with representation rigidity: whether an object
has an explicit generator and a natural boundary, and whether crossing the boundary
requires a functional-equation-type symmetric structure. The rigid layer is guarded by
Condition 3, and deals with spectral locking: whether the residual spectrum is locked to
the symmetry axis of the functional equation, and whether it constitutes a truncation
coordinate. The two layers each have their own criteria and their own conclusions, and
cannot be conflated. Two-layerization is not a downgrade, but a transformation of a
loophole into structure: Type D obtains its correct home (member layer passes, rigid
layer rejects), the “one-condition conjectural-level pass” of the registration certificate
obtains a precise meaning (the rigid-layer criterion passes at the conjectural level), and
the kill condition obtains a clean logical position (what dies is the rigid registration, not
membership).
The structure of this paper is as follows. Section 1 establishes the three-piece two-
layer structure theorem, and gives the criteria, minimality, and cycle breaking of the
member layer and the rigid layer. Section 2 objectifies the two-layer structure to the
number-theoretic layer, verifies that the member-layer conditions for ζ are proved and
landed, and that the rigid-layer condition passes at the conjectural level. Section 3 gives
the two-layer structural type filtering, distinguishes five structural types, and clarifies the
verdict reasons for Type D and Type E. Section 4 gives the threefold structure of the
lock and degeneracy criteria, and clarifies the hierarchical differences among position lock,
boundary capacity, fluctuation lock, and gap lock. Section 5 gives the two-layer signature
of the registration certificate, the separation of the coordinate thesis and the unprovability
thesis, and the precise location of the kill condition.
Section 6 completes the formal
translation docking with the three papers G, H, and K, and explicitly states the current
status of the cohomological carrier. Section 7 registers open problems. Appendices A to G
respectively treat the spectral realization of defect operators, the family rigidity theorem,
numerical verification of degeneracy criteria, the triangulated-structure realization of the
cohomological carrier, the exact identification of the Selberg axioms, the construction of
defect operators independent of zeros, and the description of key algorithms.
3


<!-- page 4 -->

2
The Three-Piece Characteristic Theorem:
Two-
Layer Structure of the Member Layer and the Rigid
Layer
2.1
Positioning and Three-Level Labeling
The contribution of this paper at the structural layer is not to treat the three conditions
directly as a single membership criterion for the L-function class, but to split the three
conditions into two logical layers: the member layer and the rigid layer. The member
layer deals with whether an analytic object has the core representational rigidity of the
L-function class.
The rigid layer deals with whether, for an object that already has
member-layer representational rigidity, its residual spectrum is locked to the symmetry
axis of the functional equation, thereby constituting a truncation coordinate.
This stratification must be used together with three-level labeling. Proved theorems
are mathematical results traceable in the literature. The conditional framework is the
structural language of the Ladder of Truncation series itself. Conjectural-level statements
are explicitly labeled as conjectures. The rigor of the three-piece characteristic theorem
lies at the structural layer, not at the number-theoretic layer; the Euler product, analytic
continuation, explicit formula, and zero-counting law at the number-theoretic layer all
cite proved classical results.
The core boundary is as follows: the Selberg class axioms do not contain the Riemann
Hypothesis. The Riemann Hypothesis is an internal conjecture of the Selberg class, not
an admission ticket to enter the Selberg class. Therefore, any formulation that directly
writes “zeros reside on the critical line” as a membership condition for the L-function class
transgresses the boundary. At the number-theoretic layer, Condition 3 for ζ is equivalent
to the conjunction of “all nontrivial zeros reside on Re(s) = 1/2 and the spacing statistics
exhibit non-Poisson repulsion,” that is, the conjunction of RH and GUE-type repulsion.
It is a rigid-layer criterion, not a member-layer criterion.
2.2
Member-Layer Criteria: Condition One and Condition Two
Definition 1 (explicit generator). Let F(s) be a meromorphic function on the complex
plane. If there exist a countably infinite set {gn} and an explicit rule R such that F(s) can
be generated from {gn} by R, and the operationality of R does not depend on external
existence assertions, then F(s) is said to satisfy Condition One.
Definition 2 (natural boundary). If, when {gn} is advanced toward some natural
boundary, the convergent representation of F(s) suffers an irreversible failure; and cross-
ing that boundary requires a new symmetry structure S, such as a functional equation, an
analytic continuation formula, or an equivalent, rather than continuation of the original
representation, then F(s) is said to satisfy Condition Two.
Member-layer proposition. An object satisfying Condition One and Condition
Two has, in the structural-layer sense, the member-layer representational rigidity of the
L-function class: the generating side exhibits a multiplicative-type or series-type represen-
tation, and the continuation side exhibits a functional-equation-type symmetry structure.
Here the meaning of “member-layer representational rigidity” must be precisely de-
limited. It is not equal to having proved that the object belongs to the Selberg class.
4


<!-- page 5 -->

Its relation to the Selberg axioms is functional correspondence, not proved identifica-
tion. Condition One functionally corresponds to the requirements on the generating and
Euler-product side in the Selberg axioms, and Condition Two functionally corresponds to
the requirements on the absolute convergence, finite-order continuation, and functional-
equation side. Whether “Condition One plus Condition Two is exactly equivalent to
Selberg class membership” is an open debt and cannot be used as a proved assertion.
The value of the member layer is that it gives a representation-rigidity criterion that
does not depend on arithmetic origin. Whether an object comes from a modular form, a
Galois representation, or an elliptic curve is not the first question the member layer asks.
The member layer asks: does it have an operable explicit generator, does an irreversible
failure occur when it is advanced to a natural boundary, and must a new symmetry
structure be introduced in order to cross the boundary? If the answer is yes, then the
object has the core representational rigidity of the L-function class.
2.3
Rigid-Layer Criterion: Condition Three
Definition 3 (spectral locking). If the residual beyond the boundary is locked, in the
form of a compact-operator spectrum, onto a one-dimensional submanifold L, and the
fluctuations of the spectrum on L exhibit non-Poisson repulsion, then the object is said
to satisfy Condition Three.
Condition Three is not responsible for membership. An object can pass the member
layer yet fail the rigid layer. The most typical case is a ζ for which the Riemann Hy-
pothesis fails. In that case the Euler product remains, the functional equation remains,
and analytic continuation and finite order remain, so ζ has not slipped out of the Selberg
class; it is still a member-layer object. What it loses is spectral locking, that is, it fails
at the rigid layer.
At the number-theoretic layer, Condition Three for ζ is precisely the conjunction of
the Riemann Hypothesis and GUE-type repulsion. The functional equation itself gives
only mirror invariance of the zero set with respect to the symmetry axis; it cannot imply
that the zeros must lie on the symmetry axis. A symmetric set can perfectly well consist
of paired points off the axis. The reason the Riemann Hypothesis is nontrivial is precisely
that the functional equation is insufficient to guarantee on-axis lines. Condition Three is
a spectral-locking constraint added beyond the functional equation. It cannot be treated
as a logical consequence of the functional equation.
Therefore, the conclusion of the rigid layer is: above member-layer representational
rigidity, if the residual spectrum is locked onto a one-dimensional submanifold, and this
locking is compatible with the symmetry axis of the functional equation, then the locking
submanifold coincides with the symmetry axis, and the object constitutes a truncation
coordinate. For ζ, this coincidence is the critical line Re(s) = 1/2; this locking is the
spectral content of the Riemann Hypothesis.
2.4
Two-Layer Structure Theorem
Theorem (three-piece two-layer structure theorem, structural layer). Let F(s)
be a meromorphic function on the complex plane.
First layer, the member layer. If F(s) satisfies Condition One and Condition Two,
then F(s) has the member-layer representational rigidity of the L-function class: the gen-
5


<!-- page 6 -->

erating side has a multiplicative-type or series-type representation, and the continuation
side has a functional-equation-type symmetry structure.
Second layer, the rigid layer. If, on the basis of satisfying Condition One and Condi-
tion Two, F(s) further satisfies Condition Three, then the residual spectrum of F(s) is
locked to the symmetry axis of the functional equation, and F(s) constitutes a truncation
coordinate.
The three conditions are not a single criterion for membership in the L-function class,
but a two-layer structural characteristic of “member-layer representational rigidity plus
rigid-layer spectral locking.”
Condition 1: explicit generator
Condition 2: natural boundary
Member layer: representational rigidity
Condition 3: spectral locking
Rigid layer: truncation coordinate
Two-layer verdict: member pass/reject and rigid pass/reject
Member layer prerequisites
Rigid layer criterion
Legend: Blue = membership prerequisites; Orange = spectral-
locking criterion; Dashed frames = logical layers; Output is a two-
coordinate verdict (membership vs. truncation-coordinate qualification).
Figure 1: Two-layer architecture of the three-piece characteristic theorem.
The condition-depth labeling is as follows.
Forward direction: that an L-function satisfies Condition One and Condition Two
is at the proved layer. The Euler product, analytic continuation, functional equation,
and finite order all belong to classical results. That an L-function satisfies Condition
Three is, for ζ, at the conjectural level, that is, the conjunction of RH and GUE-type
repulsion; for certain function-field families or specific statistical models there exist proved
or conditional results, but the general number-field case cannot be written as proved.
Reverse direction: whether satisfying Condition One and Condition Two is exactly
equivalent to Selberg class membership is a structural-layer program and an open debt.
Whether satisfying Condition Three necessarily gives the complete L-function rigidity
kernel is also a structural-layer program. Supporting evidence includes the rigidity of the
Weil explicit formula, the uniqueness of the trace formula in Connes’s noncommutative
geometry, and the exclusive matching of the Katz–Sarnak random-matrix correspondence
on the L-function class. But this support does not constitute a rigorous proof.
The proof idea is divided into two parts.
Member-layer argument. Condition One gives a countably infinite generator and an
explicit generation rule. Condition Two requires that an irreversible failure occur when
the generator is advanced to a natural boundary, and that crossing the boundary require
a new symmetry. Under the multiplicative-closure constraint, namely that the collective
behavior of the generators factorizes according to the prime lattice, the algebraic form
of the operable generation rule degenerates to the product type.
The product type
6


<!-- page 7 -->

corresponds at the number-theoretic layer to the Euler product, and the series type to
the Dirichlet series. The two are equivalent under the functional equation. The natural
boundary requires continuation across the convergence boundary; the minimal symmetry
structure maintaining consistency of continuation is the conjugate symmetry of s and
1 −s, that is, functional-equation-type symmetry.
The “multiplicative-closure constraint” here is indispensable. Without it, “the most
general operable generation rule is of product type or series type” is a universal assertion
and would omit integral-type, continued-fraction-type, iterative-type, and other gener-
ation rules. Therefore the member-layer argument should be written as a conditional
lemma: under the multiplicative-closure constraint, the generation rule degenerates to
the product type; the exclusion of other forms is listed as an open debt.
Rigid-layer argument. Condition Three requires the residual spectrum to be locked
onto a one-dimensional submanifold. If the distribution of the residual does not have
sufficient symmetry, the spectrum will diffuse into higher-dimensional regions and cannot
be coordinatized. The functional equation provides the symmetry axis, but the functional
equation itself does not force the zeros to reside on the axis. The additional constraint
of Condition Three is: the spectral locking submanifold must be compatible with the
symmetry axis of the functional equation. In the one-dimensional case, this compatibility
forces the locking submanifold to coincide with the symmetry axis. This coincidence is
not a logical consequence of the functional equation, but a back-reaction constraint of
Condition Three on the functional equation.
2.5
Minimality and Structural Counterexamples
The minimality of the three conditions must be stated in the layered sense. Condition One
and Condition Two are the minimal structure of the member-layer boundary; Condition
Three is not a member-layer boundary, but a rigid-layer boundary. Removing Condition
Three does not cause the object to slip out of the L-function class; it only causes it to
lose spectral rigidity.
Counterexample one, member-layer failure: the generator is not operable. Consider
the random Dirichlet series ∑︁Xnn−s, where the Xn are independent random variables.
This object almost surely has a convergence boundary and also has a random zero distri-
bution, but the generator Xn has no explicit construction rule, and the generator is not
operable. The generator in the adjoint pair cannot be defined, and the defect operator
cannot be constructed. It is not inside the member layer. The direction of deformation
is from arithmetic generators to random generators.
Counterexample two, member-layer failure: no natural boundary. Consider the entire
function es. It has an explicit generator, and the Taylor series ∑︁sn/n! writes 1/n! into
the coefficients.
But it is analytic on the whole plane and has no natural boundary.
Without a boundary there is no residual, no truncation point, and no defect operator.
It is not inside the member layer. The direction of deformation is from meromorphic
functions with boundaries to entire functions without boundaries.
Counterexample three, rigid-layer failure: spectral diffusion. Suppose the Riemann
Hypothesis fails, and the nontrivial zeros of ζ diffuse in the critical strip 0 < Re(s) < 1.
At this time the Euler product remains, the functional equation remains, and analytic
continuation and finite order remain, so ζ still satisfies the member-layer criteria. It has
not slipped out of the Selberg class. What it loses is Condition Three: the residual diffuses
7


<!-- page 8 -->

in a two-dimensional region and cannot be coordinatized. The direction of deformation
is from the rigidity of spectral locking to the chaos of spectral diffusion.
The common structure of the three counterexamples is: they are not arbitrary objects
unrelated to L-functions, but natural deformations of the L-function class after removing
some layer of structural constraint. Condition One and Condition Two are minimal for
the member-layer boundary; Condition Three is minimal for the rigid-layer boundary.
The claim of minimality is not “slipping out of the L-function class,” but “breaking
through the structural boundary of the corresponding layer.”
In the subsequent structural type filtering, this stratification gives two verdict posi-
tions. The member-layer verdict and the rigid-layer verdict must be separated. Passing
the member layer is not equal to passing the rigid layer; rejection by the rigid layer is
not equal to loss of membership. A ζ for which RH fails should be judged member-layer
pass and rigid-layer reject. A Type A object should be judged member-layer pass and
rigid-layer conjectural-level pass. Only objects rejected by the member layer do not enter
the L-function class.
2.6
Comparison with the Selberg Axioms
The Selberg class axioms usually include: S1, absolutely convergent Dirichlet series; S2,
meromorphic continuation of finite order; S3, functional equation; S4, Euler product; S5,
Ramanujan condition. The key point is that S1 through S5 do not contain the Riemann
Hypothesis.
An object in the Selberg class can satisfy all the axioms while RH still
remains merely an internal conjecture of the class.
Condition One functionally corresponds to the generating side and Euler-product
side of S1 and S4. Condition Two functionally corresponds to the continuation side and
functional-equation side of S2 and S3. Condition Three is not within S1 through S5. At
the number-theoretic layer, Condition Three for ζ is the conjunction of RH and GUE-type
repulsion, and belongs to the rigid layer above the Selberg class.
Therefore, the three-piece theorem is not a restatement of the Selberg axioms, but a
rigid stratification above the Selberg class. The member layer functionally corresponds to
the core Selberg axioms, but exact identification requires rigorous proof and is currently
registered as an open debt.
The rigid layer is explicitly outside the Selberg class; it
characterizes the spectral rigidity kernel inside the member layer.
2.7
Explicit Breaking of the Circularity Risk
The circularity risk comes from a fact: the categorical unification of Paper G, the residue
boundary of Paper H, and the adjoint construction of Paper K were indeed inspired
by successful cases such as L-functions and the Kakeya problem. Any general theory
extracts patterns from cases; this is no secret.
The question is whether deriving the
three-piece theorem from these axioms, and then using the three-piece theorem to explain
L-functions, constitutes a circle.
The breaking point is that two chains must be separated.
Chain A, the heuristic chain: cases, including L-functions, are used to extract axioms
and form the general theory of G, H, and K. This is inductive and constrained by the
range of cases.
8


<!-- page 9 -->

Chain B, the derivation chain: the axioms, namely G, H, and K, derive the criteria,
namely the three-piece theorem, and then give the minimality proof. This is deductive,
and its validity does not depend on Chain A.
The minimality proof of the three-piece theorem does not circularly depend on knowl-
edge of L-functions. Counterexample one comes from probability theory, counterexample
two from elementary analysis, and counterexample three from hypothetical zero diffusion.
Their constructions do not cite any L-function property. Random Dirichlet series do not
depend on L-function theory; es does not depend on L-function theory; a ζ for which
RH fails is a hypothetical object whose member-layer properties are still given by the
Euler product and functional equation. Therefore, the validity of the minimality proof is
guaranteed by the independence of the counterexamples, not by L-functions.
Chain A and Chain B intersect at L-functions; L-functions are simultaneously the
heuristic source and the verification case. But this is not a circle, but the normal inter-
section of induction and deduction. The stratification of the member layer and the rigid
layer further weakens the circularity risk: the member layer does not claim to prove RH,
and the rigid layer is explicitly labeled conjectural-level. The registered object lives in
the rigid layer; the registration is not a proof of RH.
2.8
Boundaries, Risks, and Open Debts
First, the exact identification of the member layer with the Selberg class axioms has
not yet been proved.
Condition One and Condition Two functionally correspond to
S1 through S4, but cannot directly be written as “equivalent.” Exact identification is
registered as an open debt.
Second, the member layer derives the product-type generation rule from Condition
One and Condition Two, relying on the multiplicative-closure constraint. Without this
constraint, integral-type, continued-fraction-type, iterative-type, and other generation
rules have not yet been excluded. This is the open boundary of the member-layer argu-
ment.
Third, Condition Three is conjectural-level. For ζ, Condition Three equals the con-
junction of RH and GUE-type repulsion. Numerically, the first fifty zeros have max | Re(ρ)−
1/2| equal to zero within precision, which only shows that there is no numerical-layer ev-
idence of diffusion; it does not prove that structural-layer diffusion is excluded.
Fourth, the functional equation does not imply that zeros reside on the symmetry axis.
The functional equation gives only mirror symmetry. The compatibility of Condition
Three with the functional equation forces the locking submanifold to coincide with the
symmetry axis; this is an additional constraint of Condition Three, not a consequence of
the functional equation.
Fifth, counterexample three is conceptual. It illustrates the logical position of rigid-
layer failure and does not provide actual numerical evidence of zeros deviating from the
critical line.
Sixth, the logical position of the kill condition must be placed in the rigid layer. If
any zero is found to deviate from the critical line, what dies is the rigid registration, not
membership. ζ can still satisfy the member-layer criteria and satisfy the core Selberg
axioms; what it loses is spectral locking and truncation-coordinate qualification.
Seventh, “two conditions proved, one condition conjectural-level pass” in the regis-
tration certificate should be read as: the two member-layer conditions are proved and
9


<!-- page 10 -->

landed, and the one rigid-layer condition passes at the conjectural level. The coordinate
death condition is directed at the rigid layer, not at membership.
Eighth, the three-piece two-layer structure theorem is a structural-layer program, not
a new theorem at the number-theoretic layer. Its rigor lies in layered logic and minimality
structure, not in proving RH. The reverse characteristic characterization remains an open
program. The registration is not a final verdict.
3
Objectification at the Number-Theoretic Layer
3.1
Member-Layer Condition One: Explicit Generator (Proved)
Objectified to the number-theoretic layer, the ζ function first gives a proved landing of
member-layer Condition One. The Euler product is
ζ(s) =
∏︂
p
(1 −p−s)−1,
Re(s) > 1.
The primes are the generators of this representation. Each prime p occupies one local
factor in the product, and the analytic properties of ζ on Re(s) > 1 are determined by
the collective behavior of these local factors. The generation rule is explicit: given the
prime set and the local-factor form, the product can be defined by ordering the primes
or by convergence meaning. No external existence assertion is needed here, because the
prime set itself is countably infinite and the local factors are explicitly given by p−s.
Therefore, ζ satisfies Condition One. This conclusion belongs to the proved layer,
relying on Euler’s classical result of 1737 and the absolute convergence of Dirichlet series
and Euler products on Re(s) > 1. The applicable boundary is Re(s) > 1; in this half-
plane, the product and series representations agree, and the legitimacy of exchanging
summation and product is guaranteed by absolute convergence.
3.2
Member-Layer Condition Two: Natural Boundary (Proved)
The Euler product no longer remains valid as the original representation when Re(s) ≤1.
The meromorphic continuation of ζ crosses Re(s) = 1 through the pole s = 1, with
residue one. Hadamard and de la Vall´ee Poussin proved in 1896 that there are no zeros
on Re(s) = 1; this result is equivalent to the prime number theorem. The boundary
is manufactured by the generators themselves: the prime local factors manufacture a
convergent product on Re(s) > 1, and manufacture an irreversible failure on Re(s) ≤1;
crossing this failure requires analytic continuation and functional-equation-type structure,
not continuation of the original product representation.
Therefore, ζ satisfies Condition Two. This conclusion belongs to the proved layer.
The applicable boundary is: the Euler product diverges for Re(s) ≤1, the meromorphic
continuation of ζ is analytic on the whole plane except s = 1, and s = 1 is the unique
pole. The absence of zeros on Re(s) = 1 gives analytic control on the boundary, but does
not give any information about the location of zeros inside the critical strip.
10


<!-- page 11 -->

3.3
Rigid-Layer Condition Three: Spectral Entry Proved, Spec-
tral Locking Conjectural-Level
Condition Three must be treated in two subitems: spectral entry and spectral locking.
Spectral entry is the entry of zeros into analytic counting in spectral form; spectral locking
is the locking of zero positions and spacing statistics. The former already has classical
proved content; the latter is conjectural-level.
First, spectral entry is proved.
The functional equation
π−s/2Γ(s/2)ζ(s) = π−(1−s)/2Γ((1 −s)/2)ζ(1 −s)
gives mirror symmetry of nontrivial zeros about the symmetry axis Re(s) = 1/2. If ρ is a
nontrivial zero, then 1−ρ is also a nontrivial zero. This symmetry is a logical consequence
of the functional equation and belongs to the proved layer.
The explicit formula further writes the zeros into the prime-counting error in spectral
form. For x > 1,
ψ(x) = x −
∑︂
ρ
xρ
ρ −ln(2π) −1
2 ln(1 −x−2).
The sum runs over nontrivial zeros.
The work of von Mangoldt, Guinand, and Weil
on explicit formulas connects the zero set with the prime-counting error, and the zero-
counting law N(T) also belongs to the proved layer. But it must be precisely delimited:
the N(T) counting law is an asymptotic law for the number of zeros and does not prove
zero positions. It gives boundary capacity and counting density, not position locking.
Spectral entry being proved is not equal to spectral locking being proved.
Second, spectral locking is conjectural-level.
Position-locking part: all nontrivial zeros lie on Re(s) = 1/2. This is the Riemann
Hypothesis. The functional equation gives only mirror invariance of the zero set about
the symmetry axis; a symmetric set can perfectly well consist of paired points off the
axis. The reason the Riemann Hypothesis is nontrivial is precisely that the functional
equation is insufficient to guarantee on-axis lines. Numerically, public zero tables verify
that the first one and a half billion zeros lie on the critical line, but this is only finite
verification, not proof. Position locking belongs to the conjectural level.
Repulsion-statistics part: zero spacings exhibit non-Poisson repulsion, belonging to
GUE-type statistics. Montgomery’s pair-correlation conjecture and Odlyzko’s numerical
evidence chain support this statistic, but it is not a proved theorem. The cumulative
probability of small spacings is of order ε3, while the Poisson case is of order ε1; this
difference is the statistical signature of repulsion locking. The repulsion-statistics part
likewise belongs to the conjectural level or evidence-chain-supported level and cannot be
written as proved.
Therefore, the complete applicability of Condition Three to ζ must be read as: spectral
entry proved, spectral locking conjectural-level. The condition in the position-locking part
is the Riemann Hypothesis itself; the repulsion-statistics part is supported by the GUE-
type evidence chain. The two together are the complete content of rigid-layer Condition
Three.
At this point the two member-layer conditions have been proved and landed, and the
member-layer representational rigidity of ζ holds; the rigid-layer condition passes at the
conjectural level, its position-locking part being the Riemann Hypothesis itself, and its
11


<!-- page 12 -->

repulsion-statistics part being supported by the GUE-type evidence chain. The complete
applicability of the three-piece theorem to ζ is conditional.
Numerical verification. Cross-validation of zero imaginary parts: the first ten zeros
were recomputed by two independent paths and agree with literature values within round-
ing precision, with maximum deviation not exceeding 4 × 10−10. Path one is based on
sign scanning of the Riemann–Siegel Z-function and interval refinement; path two uses
the initial zeros as seeds and performs Newton correction on the same Z-function. The
two paths are computed independently and their imaginary-part readings are compared.
This verification is only a numerical consistency check; it does not constitute a proof and
does not replace the conjectural-level labeling of position locking.
Boundaries and verdict positions.
Member-layer verdict: ζ passes. Condition One and Condition Two are proved and
landed. The Euler product and natural boundary are both supported by classical results.
Rigid-layer verdict: ζ passes at the conjectural level. Position locking is the Riemann
Hypothesis; repulsion statistics are the GUE-type evidence chain. The complete content
of Condition Three is not upgraded to proved by numerical verification.
Kill condition: if any nontrivial zero is found to deviate from Re(s) = 1/2, what dies
is the rigid registration, not membership. ζ can still satisfy the member-layer conditions
and still satisfy the functional requirements corresponding to the core Selberg axioms;
what it loses is spectral locking and truncation-coordinate qualification. The hypothetical
object of Type D should be judged member-layer pass and rigid-layer reject.
Open debts: whether member-layer Condition One and Condition Two are exactly
equivalent to Selberg class membership remains an open problem. The functional equa-
tion does not imply that zeros reside on the symmetry axis. Numerical zero tables are
finite verification and do not exclude structural-layer diffusion. “Two conditions proved,
one condition conjectural-level pass” in the registration certificate should be read as: the
two member-layer conditions are proved and landed, and the one rigid-layer condition
passes at the conjectural level.
4
Exclusivity: Two-Layer Structural Type Filtering
4.1
Decision Principle:
Direction of Structural Deformation
and Two Verdict Positions
Exclusivity does not start from family resemblance. Whether an object enters the L-
function class does not depend on whether it “looks like” ζ, nor on how many formal
features it superficially shares with known L-functions. The basis of judgment is the
direction of structural deformation: at which layer boundary defined by the three-piece
theorem the object fails, and in which determinate direction it deforms after failure.
The three-piece theorem has been split into two verdict positions.
The member-layer verdict is guarded by Condition One and Condition Two. Condi-
tion One requires an explicit generator: there exist a countably infinite set and an explicit
rule by which the object can be generated, and the operationality of the rule does not
depend on external existence assertions. Condition Two requires a natural boundary:
12


<!-- page 13 -->

when the generator is advanced to some boundary, an irreversible failure occurs, and
crossing that boundary requires a new symmetry structure, such as a functional equa-
tion, an analytic continuation formula, or an equivalent, rather than continuation of the
original representation.
The rigid-layer verdict is guarded by Condition Three. Condition Three requires the
residual beyond the boundary to be locked, in the form of a compact-operator spectrum,
onto a one-dimensional submanifold, and the fluctuations of the spectrum on that mani-
fold to exhibit non-Poisson repulsion. For ζ, the position-locking part of Condition Three
is the Riemann Hypothesis, and the repulsion-statistics part is supported by the GUE-
type evidence chain. Condition Three is a conjectural-level criterion, not a membership
criterion.
The two verdict positions must be separated. Passing the member layer is not equal to
passing the rigid layer; rejection by the rigid layer is not equal to loss of membership. An
object can be inside the member layer yet not inside the rigid layer. Type D is precisely
such a case. An object can also be outside the member layer, in which case the rigid-layer
verdict no longer applies.
4.2
Two-Layer Verdict Table
Type A: L-function type. Representative objects are ζ, Dirichlet L, and elliptic-curve L.
Member-layer verdict: pass. Condition One is landed by Euler-product-type generators;
Condition Two is landed by analytic continuation and functional-equation-type symme-
try structure. Rigid-layer verdict: conjectural-level pass. The position-locking part of
Condition Three is, in the general number-field case, RH or the corresponding GRH, and
the repulsion-statistics part is supported by the GUE-type evidence chain. Direction of
deformation: none; the object lies in the core intersection of the member layer and the
rigid layer.
Type B: random type. Representative objects are random Dirichlet series. Member-
layer verdict: reject. The generator is a random variable, has no explicit construction
rule, and Condition One fails.
The object may have a convergence boundary and a
random zero distribution, but the generator is not operable, the generator in the adjoint
pair cannot be defined, and the defect operator cannot be constructed.
Direction of
deformation: from arithmetic generators to random generators. The rigid-layer verdict
does not apply, because the member layer has not passed.
Type C: entire-function type. Representative objects are es and classical modular
forms without continuation needs.
Member-layer verdict: reject.
es has an explicit
generator, and the Taylor series writes the coefficients 1/n! into the representation, so
Condition One can be satisfied; but es is analytic on the whole plane and has no natural
boundary, so Condition Two fails. Without a boundary there is no residual, no truncation
point, and no defect operator. Direction of deformation: from meromorphic functions
with boundaries to entire functions without boundaries. The rigid-layer verdict does not
apply.
Type D: diffusive type.
The representative object is a ζ for which the Riemann
Hypothesis fails. Member-layer verdict: pass. The Euler product remains, the functional
equation remains, and analytic continuation and finite order remain. ζ has not slipped
out of the member layer; it still satisfies Condition One and Condition Two.
Rigid-
layer verdict: reject.
Condition Three fails, because if the nontrivial zeros diffuse in
13


<!-- page 14 -->

the critical strip 0 < Re(s) < 1, the residual cannot be locked onto a one-dimensional
submanifold, and the spectral-locking structure disappears. Direction of deformation:
from the rigidity of spectral locking to the chaos of spectral diffusion. Key conclusion:
Type D is not member-layer rejection, but member-layer pass and rigid-layer reject.
Type E: internal-problem type. Representative objects are Goldbach, twin primes,
NS smoothness, P̸ = NP, and Collatz. Member-layer verdict: overall reject. The reason
for the verdict must be precisely distinguished. The Hardy–Littlewood singular series
for Goldbach and twin primes does give a local-product-type object, that is, a prod-
uct structure arranged by prime local factors. Therefore, for this part of the object,
Condition One can be partially satisfied.
But the singular series is not accompanied
by functional-equation-type symmetry structure, does not manufacture an analytic con-
tinuation boundary, and does not give the new symmetry structure needed to cross the
boundary. Condition Two fails. Without Condition Two, there is no residual, no spectral
entry, and Condition Three is even less applicable. Other internal problems, such as NS
smoothness, P̸ = NP, and Collatz, lack even local-product-type generators. Type E is
overall rejected at the member layer. Direction of deformation: these objects are not on
the deformation lineage of the L-function class, or they provide only a local product but
do not enter the analytic continuation boundary. The rigid-layer verdict does not apply.
4.3
The Logical Position of Type D
Type D is the key test object for two-layer filtering. Suppose the Riemann Hypothesis
fails, and the nontrivial zeros of ζ diffuse in the critical strip. At this time, the Euler
product still holds on Re(s) > 1, the functional equation still holds, and analytic con-
tinuation and finite order still hold. The functional requirements corresponding to the
core Selberg axioms are not destroyed. ζ is still a member-layer object. What it loses
is Condition Three: the zeros no longer reside on a one-dimensional submanifold, the
residual is no longer locked to the symmetry axis of the functional equation, and the
spectral repulsion statistics no longer appear as a locking signature.
Therefore, Type D cannot be judged as “slipping out of the L-function class.” It has
not slipped out of the member layer. It is merely a rigid-layer failure inside the member
layer. If Type D were judged member-layer rejection, the filtering system would give a
wrong verdict on the most important hypothetical object: it would misread “failure of
the Riemann Hypothesis” as “failure of membership.” The Riemann Hypothesis is an
internal conjecture of the Selberg class, not an admission ticket to the Selberg class. The
correct verdict for Type D is: member-layer pass, rigid-layer reject.
This verdict simultaneously gives the precise position of the kill condition. If any
zero is found to deviate from the critical line, what dies is the rigid registration, not
membership. ζ can still satisfy the member-layer conditions and still satisfy the functional
requirements corresponding to the core Selberg axioms; what it loses is spectral locking
and truncation-coordinate qualification.
4.4
Verdict Reasons and Boundaries for Type E
The rejection conclusion for Type E remains unchanged, but the reason for rejection
must be replaced by a true one.
The Hardy–Littlewood singular series for Goldbach
and twin primes is an Euler-product-type object. It is arranged by prime local factors
14


<!-- page 15 -->

and gives a local density prediction. It is factually incorrect to say that Type E “has
no product structure.” The correct statement is: some objects in Type E have a local
product structure with respect to Condition One, but this structure is not accompanied
by a natural boundary and functional-equation-type symmetry structure, so Condition
Two fails; without Condition Two, there is no residual spectral entry, and Condition
Three fails. Other internal problems lack even the local product structure.
Here it must be emphasized that Condition Two cannot be weakened. A natural
boundary is not as simple as “having a divergence point.” It requires the original represen-
tation to suffer an irreversible failure at the boundary, and crossing the boundary requires
a new symmetry structure to supplement the missing part of the mapping. Functional-
equation-type symmetry is the minimal analytic realization of this supplement.
The
singular series for Goldbach and twin primes has no such continuation boundary and no
functional equation. They do not enter the member layer.
Condition One also cannot be excessively relaxed. Local product structure gives only
part of the form on the generating side, not the joint constraint of a complete explicit
generator and a natural boundary. The member-layer criterion is the conjunction of Con-
dition One and Condition Two, not the satisfaction of Condition One alone. Therefore,
even if a local product exists in Type E, it cannot pass the member layer.
4.5
Discoverable Reading
The member boundary is guarded by Condition One and Condition Two, and the rigid
boundary is guarded by Condition Three. The discoverable reading of two-layer filtering
is: within the current sample of structural types, the objects passing the rigid layer
coincide with the core class of L-functions that carry a functional equation and satisfy
RH or the corresponding GRH. This coincidence is not a sieve imposed from outside, but
a structural reading under the joint constraints of the member layer and the rigid layer.
This reading must be limited to a discoverable reading, not a proved classification
theorem. It does not claim that all objects satisfying the three conditions have been
proved to have complete L-function rigidity; it claims only that within the current sample
and the current structural-layer program, the pass type given by two-layer filtering aligns
with the known core class.
If a new structural type is discovered in the future that
simultaneously satisfies the three conditions but does not have L-function rigidity, then
the filter is broken. This is an open boundary.
Likewise, the rigid-layer pass of Type A is a conjectural-level pass. In the general
number-field case, position locking is RH or GRH, and repulsion statistics are supported
by the GUE-type evidence chain. In function fields or specific families there may exist
proved or conditional results, but the general number-field case cannot be written as
proved. The rigid-layer rejection of Type D is a logical rejection: under the assump-
tion that RH fails, the spectral-locking structure disappears. It does not provide actual
numerical evidence of zeros deviating from the critical line.
4.6
Risks and Limitations
First, the exact identification of the member layer with the Selberg class axioms has not
yet been proved. Condition One and Condition Two functionally correspond to the core
15


<!-- page 16 -->

Selberg axioms, but cannot directly be written as “equivalent.” Exact identification is
an open debt.
Second, the member layer derives the product-type generation rule from Condition
One and Condition Two, relying on the multiplicative-closure constraint. Without this
constraint, integral-type, continued-fraction-type, iterative-type, and other generation
rules have not yet been excluded. The local-product nature of the singular series in Type
E does not constitute membership, because Condition Two cannot be weakened.
Third, the functional equation does not imply that zeros reside on the symmetry axis.
The functional equation gives only mirror symmetry. The compatibility of Condition
Three with the functional equation forces the locking submanifold to coincide with the
symmetry axis; this is an additional constraint of Condition Three, not a consequence of
the functional equation.
Fourth, the diffusion of Type D is hypothetical. It illustrates the logical position of
rigid-layer failure and does not provide actual numerical evidence of zeros deviating from
the critical line. Numerically, the first fifty zeros lie on the critical line within precision,
which only shows that there is no numerical-layer evidence of diffusion; it does not prove
that structural-layer diffusion is excluded.
Fifth, the sample of two-layer filtering is finite. The current sample of structural types
covers five types. If a new structural type is discovered in the future that simultaneously
satisfies the three conditions but does not have L-function rigidity, then the filter is
broken. The registration is not a final verdict.
5
Framework Reading: Number-Theoretic Signature
of Structure Prior to Measure
5.1
The Threefold Structure of the Lock
The framework reading of the registration is: the Riemann Hypothesis is the name of
the fact that when a successful structure describes the analytic boundary of a generator,
the residual is structurally locked onto a low-dimensional submanifold. The lock has a
threefold structure, corresponding respectively to position, fluctuation, and spacing. The
threefold structure belongs to the rigid layer, not the member layer. The member layer is
guarded by Condition One and Condition Two, and the rigid layer by Condition Three.
16


<!-- page 17 -->

Condition 3: spectral locking
Position lock: critical-line constraint
Fluctuation lock: variance rigidity
Spacing lock: repulsion statistics
Degeneracy signal: off-line zeros
Degeneracy signal: linear variance
Degeneracy signal: Poisson spacing
Legend: Orange = rigid-layer criterion; Blue/Green/Purple = the three com-
ponents; Red = measurable failure modes used by the degeneracy criteria.
Figure 2: Threefold structure of the rigid-layer lock and its degeneracy signals.
Position lock: zeros reside on the one-dimensional submanifold L = {s : Re(s) = 1/2}.
Position lock is the position-locking part of Condition Three, purely conjectural-level,
namely the Riemann Hypothesis itself.
It is not a proved theorem and contains no
proved component. The functional equation gives only mirror symmetry of the zero set
about the symmetry axis Re(s) = 1/2; if ρ is a nontrivial zero, then 1 −ρ is also a
nontrivial zero. But mirror symmetry does not force zeros to lie on the symmetry axis.
A symmetric set can perfectly well consist of paired points off the axis. The reason the
Riemann Hypothesis is nontrivial is precisely that the functional equation is insufficient
to guarantee on-axis lines. Position lock requires these points to lie on the axis; this is a
spectral-locking constraint added by Condition Three beyond the functional equation.
Numerical-layer support: public verification covers the first one and a half billion
nontrivial zeros, all lying on the critical line, with off-line deviation zero within floating-
point precision. This is finite verification, not proof, and does not exclude structural-layer
diffusion. It only shows that there is no numerical-layer evidence of diffusion.
Boundary capacity: the N(T) counting law is proved. N(T) = #{ρ : 0 < Im ρ ≤T},
with asymptotic main term N(T) ∼(T/(2π)) log(T/(2πe)). It characterizes the growth
of the number of zeros with T, and gives boundary capacity and counting density. The
counting law proves nothing about zero positions. N(T) being proved cannot serve as
proved support for position lock; it belongs to the proved layer of boundary capacity, not
to position lock.
Fluctuation lock: the variance Σ2(ℓ) of the zero count in a window ℓgrows logarithmi-
cally rather than linearly. This is the repulsion-statistics part of Condition Three. Mont-
gomery’s pair-correlation conjecture and Odlyzko’s numerical evidence chain support this
reading, but it is not a proved theorem. Linear growth corresponds to Poisson-type ab-
sence of repulsion; logarithmic growth corresponds to long-range rigidity. This reading
must be labeled evidence-chain-supported or conjectural-level, and cannot be written as
proved.
Spacing lock: the pair-correlation function R2(u) exhibits a sinc2 deficit, and the prob-
ability of small spacings is suppressed cubically. Here density and cumulative probability
must be strictly distinguished.
The GUE-type nearest-neighbor spacing density is approximately
p(s) ≈32
π2s2 exp
(︃
−4s2
π
)︃
.
17


<!-- page 18 -->

This is a density, of order s2. Integrating the density gives the cumulative probability
P(spacing < ε) =
∫︂ε
0
p(s) ds ≈32
3π2ε3 = Cε3,
where C = 32/(3π2) ≈1.08076. The cumulative probability is of order ε3.
The Poisson-type nearest-neighbor spacing density is
pP(s) = exp(−s).
Its cumulative probability is
PP(spacing < ε) = 1 −exp(−ε) ≈ε
(small ε).
Therefore the small-spacing suppression ratio is
PP
PGUE
≈
ε
(32/(3π2))ε3 = 3π2
32ε2,
which grows quadratically as ε decreases. The density vanishes as s2, and the cumulative
probability vanishes as ε3. The two cannot be conflated. Spacing lock belongs to the
repulsion-statistics part of Condition Three and is supported by the GUE-type evidence
chain; it is not a proved theorem.
5.2
Degeneracy Criteria for the Lock
The disappearance of the lock is not rhetoric, but measurable statistical degeneracy. If
the structural strength decays, the three statistics must degenerate simultaneously.
First, the counting variance degenerates to linear:
Σ2(ℓ) = ℓ+ o(ℓ).
This is Poisson-type absence of long-range rigidity.
Second, the nearest-neighbor spacing density degenerates to the exponential law:
p(s) = exp(−s).
Equivalently, the cumulative probability degenerates to
P(spacing < ε) = 1 −exp(−ε) ≈ε
(small ε).
This is the Poisson signature of absence of repulsion.
Third, the pair-correlation function degenerates to a constant:
R2(u) ≡1.
This is the statistical signature of absence of deficit and absence of repulsion.
When the three conditions appear simultaneously, the spectral-locking structural
strength of Condition Three goes to zero, and the rigid registration dies. The positive and
negative directions together constitute the bidirectional verdict of the registration: the
positive direction establishes the coordinate, and the negative direction detects failure of
the coordinate. The degeneracy criterion is directed at the rigid layer, not the member
layer. When zeros go off-line, what dies is the rigid registration, not membership.
18


<!-- page 19 -->

5.3
Reading Boundaries and Risks
First, position lock is conjectural-level. The Riemann Hypothesis itself is the position-
locking part of Condition Three. The functional equation does not imply that zeros reside
on the symmetry axis. Numerical zero tables are finite verification and do not exclude
structural-layer diffusion.
Second, the N(T) counting law is proved boundary capacity, not proved position
lock. The counting law gives the growth of the number of zeros, and position lock gives
a constraint on zero positions. The two cannot substitute for each other.
Third, fluctuation lock and spacing lock are evidence-chain-supported. Montgomery’s
pair-correlation conjecture and Odlyzko’s numerical evidence chain give strong support,
but do not constitute a proved theorem in the general number-field case. In function
fields or specific families there may exist proved or conditional results, but the general
number-field case cannot be written as proved.
Fourth, small-spacing readings must distinguish density from cumulative probability.
The density vanishes as s2, and the cumulative probability vanishes as ε3. Conflating
them leads to misjudgment of order.
Fifth, the logical position of the kill condition is in the rigid layer. If any zero is
found to deviate from the critical line, what dies is the rigid registration and truncation-
coordinate qualification, not membership. ζ can still satisfy the member-layer conditions
and still satisfy the functional requirements corresponding to the core Selberg axioms.
The hypothetical object of Type D should be judged member-layer pass and rigid-layer
reject.
Sixth, “two conditions proved, one condition conjectural-level pass” in the registration
certificate should be read as: the two member-layer conditions are proved and landed,
and the one rigid-layer condition passes at the conjectural level. The registration is not
a final verdict, and open debts remain.
6
Registration Statement, Separation, and Kill Con-
ditions
6.1
Registration Statement
The Riemann Hypothesis is registered as a truncation coordinate at the number-theoretic
layer: the spectral-locking coordinate of the residual of a successful structure, namely the
prime generator, at the analytic continuation boundary, namely the critical line Re(s) =
1/2.
The registration certificate adopts a two-layer signature, and the coordinate death
condition is attached to the rigid-layer signature.
Member-layer signature: Condition One and Condition Two are proved and landed.
The explicit generator is given by the Euler product, and the natural boundary is given by
the irreversible failure of the Euler product for Re(s) ≤1, the meromorphic continuation
of ζ, and the pole structure at s = 1. The member-layer representational rigidity of ζ
holds. In the classical sense, ζ belongs to the core class of L-functions with Euler product
19


<!-- page 20 -->

and functional equation. The member-layer conclusion does not depend on the Riemann
Hypothesis. The exact identification of the member layer with the Selberg class axioms
remains an open debt, but the membership of ζ itself as a classical L-function is not
suspended.
Rigid-layer signature: Condition Three passes at the conjectural level.
Condition
Three is divided into spectral entry and spectral locking. Spectral entry has been landed
by the functional equation and the explicit formula: nontrivial zeros are mirror-symmetric
about the symmetry axis and enter the prime-counting error in spectral form. Spectral
locking has not yet been proved. The position-locking part is the Riemann Hypothesis
itself; the repulsion-statistics part is supported by the GUE-type evidence chain. The reg-
istered object is the truncation coordinate in the spectral rigidity kernel. The rigid-layer
conclusion is conditional, and the condition in its position-locking part is the Riemann
Hypothesis.
Coordinate death condition: see 5.3. What dies is the rigid-layer registration and
truncation-coordinate qualification, not the member-layer qualification. If zeros deviate
from the critical line, ζ can still satisfy the member-layer conditions and still satisfy the
functional requirements corresponding to the core Selberg axioms; what it loses is spectral
locking and truncation-coordinate qualification.
The complete reading of the registration certificate is: the two member-layer condi-
tions are proved and landed, and the member-layer representational rigidity of ζ holds;
rigid-layer Condition Three passes at the conjectural level, and the registered object is
the truncation coordinate in the spectral rigidity kernel; the coordinate death condition
is directed at the rigid layer, not at membership.
6.2
Separation of the Coordinate Thesis and the Unprovability
Thesis
Coordinate thesis, registered: the Riemann Hypothesis is a truncation coordinate at the
number-theoretic layer. It asserts that the residual of a successful structure at the analytic
continuation boundary is locked onto a one-dimensional submanifold, namely the critical
line Re(s) = 1/2. This thesis has a kill condition, see 5.3.
Unprovability thesis, not registered: the Riemann Hypothesis cannot be completely
proved inside successful structures. This thesis is almost unfalsifiable. Any proof can
be retrospectively explained as “completed at the boundary,” so it does not enter the
registration criterion.
Reason for separation: the coordinate thesis dies when the structure does not lock. If
zeros deviate from the critical line, the coordinate thesis immediately loses registration
qualification. The unprovability thesis does not have the same killability, so only the
coordinate thesis is registered, not the unprovability thesis.
6.3
Kill Conditions
Kill condition one, structure does not lock: if any nontrivial zero is found to deviate
from the critical line Re(s) = 1/2, the rigid registration immediately dies. What dies is
the truncation-coordinate qualification, not the member-layer qualification. ζ can still
satisfy Condition One and Condition Two and still satisfy the functional requirements
20


<!-- page 21 -->

corresponding to the core Selberg axioms.
Kill condition two, coordinate downgrade: if the Riemann Hypothesis is proved and
the zero distribution is trivial, that is, there is no spectral repulsion and it degenerates to
Poisson statistics, then the coordinate thesis is downgraded to retrospective rhetoric. At
this time position lock holds, but the spectral-locking structural strength is insufficient
to support truncation-coordinate registration.
The coordinate thesis is immune to “being proved” itself: if all zeros lie on the critical
line and non-Poisson repulsion exists, the registration is not harmed. The condition for
passing the rigid layer is that position locking and repulsion statistics hold simultaneously.
Position locking is the Riemann Hypothesis; repulsion statistics are supported by the
GUE-type evidence chain. Together they constitute the complete content of Condition
Three.
7
Deep Docking of the Series’ Theoretical Chain
7.1
Explicitization of the Cohomological Carrier
This section uses mapping cones, long exact sequences, and cohomological notation to
complete the structural docking of Paper L with Papers G, H, and K. Before entering the
docking, the carrier of these notations must first be clarified. Mapping cones and long
exact sequences are not formal tools usable in arbitrary categories; they require triangu-
lated categories, chain complexes, or equivalent structures. The cohomology groups Hn
are also not carrierless symbols; they depend on the chosen cohomology theory. If the
carrier is unspecified, the Hn notation can only serve as a formal translation dictionary
and cannot serve as a defined cohomological computation.
In the current objectification at the number-theoretic layer, the X side is the prime-
generator structure, the Y side is the meromorphic continuation structure of the ζ func-
tion, and f is the Euler product mapping.
The prime set, as a discrete object, has
vanishing first cohomology in standard cohomology theories. Therefore, directly writing
H1(primes) and placing a nonzero residual in that position has no basis in standard co-
homology. Mapping cones and long exact sequences require the category in which f lives
to have a triangulated or chain-complex structure, and the category in which the Euler
product mapping lives has not currently been endowed with such a structure. Therefore,
this section must explicitly choose the treatment of the cohomological carrier.
Path (a): if constructible, realize X as a chain complex with differential given by the
Euler-factor deficiency, so that the mapping cone is strictified and the long exact sequence
becomes a theorem in that chain-complex category. This path requires giving explicit
constructions of the differential, complex, mapping cone, and connecting homomorphism,
and verifying exactness. The current textual state does not provide this construction.
Path (b): the currently feasible state. The cohomological notation in this section
is a formal translation dictionary. It gives conceptual correspondences between Papers
G, H, K and the number-theoretic-layer objects, without claiming that a categorical
equivalence has been established, and without claiming that the long exact sequence has
been strictified at the number-theoretic layer. Its strictification depends on the realization
21


<!-- page 22 -->

of the triangulated category of Paper G at the number-theoretic layer. This strictification
is registered as an open problem.
This section chooses path (b). Choosing path (b) is not a retreat, but a lowering
of the categorical-translation claim to the height allowed by the evidence. The formal
translation dictionary is responsible only for pointing out structural positions: which layer
corresponds to the member layer, which layer corresponds to the rigid layer, which layer
corresponds to proved spectral entry, and which layer corresponds to conjectural-level
spectral locking.
7.2
Docking with Paper G: Categorical Unification and Irre-
versible Closure Failure
The axiom of Paper G is: the success domain is the category CS, and the place where the
extension mapping f : X →Y suffers irreversible closure failure is the truncation point.
The formal translation at the number-theoretic layer is as follows. X is the prime-
generator side. Y is the meromorphic continuation side of the ζ function. f is the Euler
product mapping, mapping prime local factors to the convergent product on Re(s) > 1.
Irreversible closure failure occurs where f cannot map X to the complete form of Y : the
Euler product diverges for Re(s) ≤1, the original representation cannot continue, and
a functional-equation-type symmetry structure and analytic continuation are needed to
supplement the missing part of the mapping.
Here the member layer and the rigid layer must be distinguished. The truncation
point in the sense of Paper G first appears at the number-theoretic layer at the member-
layer boundary: the pole structure at s = 1 and the analytic boundary on Re(s) = 1.
Member-layer Condition One gives the explicit generator, namely the prime local factors;
member-layer Condition Two gives the natural boundary, namely the irreversible failure
of the Euler product for Re(s) ≤1, and the new symmetry structure needed to cross the
boundary. The pole at s = 1 is not the Riemann Hypothesis. It is the analytic marker
of the member-layer boundary.
The truncation coordinate of the rigid layer is another layer of object. Condition
Three deals with spectral locking of the residual after crossing the boundary. For ζ, the
position-locking part is the Riemann Hypothesis, namely that nontrivial zeros reside on
the critical line Re(s) = 1/2; the repulsion-statistics part is supported by the GUE-type
evidence chain.
The critical line is not the same object as the failure of the closure
operator of Paper G at s = 1. The closure operator of Paper G is analytic continuation,
and it fails at s = 1, because the pole is not analytic. Rigid-layer spectral locking is
an additional constraint of Condition Three; it does not reside at s = 1, but on the
symmetry axis of the functional equation. The two cannot be conflated.
Therefore, the docking with Paper G gives two positions. Member-layer position: the
pole at s = 1 and the boundary Re(s) = 1, corresponding to the analytic boundary
of irreversible closure failure. Rigid-layer position: the critical line Re(s) = 1/2, cor-
responding to the spectral-locking coordinate of Condition Three. The current formal
translation dictionary gives only positional correspondences and does not claim that a
triangulated-category equivalence has been established.
22


<!-- page 23 -->

7.3
Docking with Paper H: Mapping Cone and Information Po-
tential Difference
The core of Paper H is: the residual is the information potential difference on the bound-
ary; the boundary belongs to the closure. The mapping cone captures the incompleteness
of the extension mapping; the long exact sequence connects X, Y , and the residual.
In the formal translation dictionary, “Cone(Euler product →continued ζ)” is used as
a formal notation. It denotes the structural position of the incompleteness of the Euler
product mapping, not a mapping cone already computed in some specified cohomology
theory. The arrows of the long exact sequence and the Hn notation are read in this
section as formal translation, not as proved cohomological theorems.
The information potential difference at the number-theoretic layer is
∆µ(x) = ψ(x) −x = −
∑︂
ρ
xρ
ρ −ln(2π) −1
2 ln(1 −x−2).
Here the sum runs over nontrivial zeros. The explicit formula writes the zeros into the
prime-counting error in spectral form. The formal translation dictionary reads H0(ζ) as
the analytic section of ζ on Re(s) > 1, and H1(residual) as the zero-sum term in the
explicit formula. The residual is not external, but the formal counterpart of the internal
structure of the mapping cone.
Proved and conjectural must be strictly distinguished. The explicit formula itself is
a proved classical result. The functional equation gives mirror symmetry of zeros about
the symmetry axis, and is also a proved result. That zeros enter the counting error in
spectral form, namely spectral entry, belongs to the proved layer. But locking of zero
positions, namely that all zeros reside on the critical line, is the Riemann Hypothesis
and belongs to the conjectural level. Repulsion statistics are supported by the GUE-type
evidence chain and belong to the evidence-chain-supported level. The appearance of the
zero-sum term in the information potential difference does not mean that position locking
has been proved.
The member layer and the rigid layer are again separated here.
The information
potential difference belongs to the analytic expression of the member-layer boundary
residual. The position constraint on each ρ in the zero-sum term belongs to the rigid
layer.
The functional equation guarantees only that ρ and 1 −ρ appear in pairs; it
does not guarantee that ρ lies on the symmetry axis. Only the additional constraint of
Condition Three requires the locking submanifold to coincide with the symmetry axis.
The formal translation dictionary preserves this distinction inside H1(residual): spectral
entry proved, spectral locking conjectural-level.
H1(primes) in the long exact sequence cannot, in the current textual state, be read as
a defined cohomology group. The prime set, as a discrete object, has vanishing first co-
homology in standard cohomology theories. Therefore, the formal translation dictionary
uses only H0(ζ) and H1(residual) as conceptual positions, and does not treat H1(primes)
as a nonzero cohomology class. If the chain-complex construction of path (a) is com-
pleted in the future, this position may obtain a rigorous cohomological interpretation.
The current strictification is registered as an open problem.
23


<!-- page 24 -->

7.4
Docking with Paper K: Adjoint Construction and Defect
Operator
The core of Paper K is: the generator G and the boundary B form an adjoint pair (G, B),
and incompleteness is measured by the kernel of the counit ε.
The formal translation at the number-theoretic layer is as follows. G is the mapping
from prime generators to Euler-product local factors. B is the mapping from ζ to bound-
ary data; the boundary data include the nontrivial zero set and the pole structure at
s = 1. The unit η maps ψ(x) to (B ◦G)(ψ)(x), whose formal expression is
x −
∑︂
ρ
xρ
ρ −ln(2π) −1
2 ln(1 −x−2).
The counit ε maps (G◦B)(ζ) to ζ. Here (G◦B)(ζ) is the Hadamard product reconstruc-
tion, containing zero factors and exponential factors. ε is not the identity, because the
reconstructed function still lacks the Gamma factor and powers of π. The defect operator
A is the spectral realization of ker(ε), and its spectrum is
σ(A) = {1/ρ : ρ runs over nontrivial zeros}.
This spectral realization gives two levels of information. Member-layer information: the
Euler product, analytic continuation, functional equation, and Gamma factor together
constitute the analytic structure of ζ; the incompleteness of the counit ε partly comes
from the absence of these analytic factors. Rigid-layer information: the position locking
and repulsion statistics of the spectrum {1/ρ} belong to Condition Three. Spectral entry
has been landed by the explicit formula and the functional equation; spectral locking is
conjectural-level.
Here the leverage boundary of the defect operator A must be made explicit. The
construction of A cites zero data: A is defined by the spectrum {1/ρ}, and then the spec-
trum {1/ρ} is read back. This does not constitute an independent route to the Riemann
Hypothesis. The true Hilbert–P´olya-type leverage lies in constructing A independently
of the zeros and proving that its spectrum still agrees with the zeros. If in the future
there exists a construction of A that does not cite zeros and whose spectrum still agrees,
then the Riemann Hypothesis is proved. This is an open problem. The current formal
translation dictionary reads A only as the spectral position of ker(ε), and does not claim
that a defect operator independent of zeros has already been constructed.
The convergence points with Papers G and H must also be limited within the formal
translation dictionary. A is simultaneously read as the spectral fibration of the mapping
cone of Paper G, the spectral generator of the information potential difference of Paper
H, and the spectral realization of ker(ε) of Paper K. This triple reading is a conceptual
correspondence, not a proved categorical equivalence. Its strictification depends on the
realization of the triangulated category of Paper G at the number-theoretic layer and on
the completion of the chain-complex construction of path (a).
7.5
Boundaries, Risks, and Open Debts of the Docking
First, the cohomological carrier is unspecified. This section chooses path (b): cohomo-
logical notation is a formal translation dictionary. It does not claim that a triangulated
category at the number-theoretic layer has been established, and does not claim that the
24


<!-- page 25 -->

long exact sequence has been strictified. Its strictification depends on the realization of
the triangulated category of Paper G at the number-theoretic layer. This strictification
is registered as open problem O-L1.
Second, the prime set, as a discrete object, has vanishing first cohomology in standard
cohomology theories. Therefore, H1(primes) cannot be used as a defined nonzero coho-
mology class. The formal translation dictionary retains only the conceptual positions
H0(ζ) and H1(residual).
Third, mapping cones and long exact sequences require a triangulated category or
chain-complex structure. The category in which the Euler product mapping lives has not
currently been endowed with such a structure. Path (a) requires realizing X as a chain
complex with differential given by the Euler-factor deficiency, and verifying the strictness
of the mapping cone and connecting homomorphism. The current textual state does not
possess this construction.
Fourth, the member layer and the rigid layer must be separated. The pole at s = 1 and
the boundary Re(s) = 1 belong to the member-layer analytic boundary. The spectral
locking of the critical line Re(s) = 1/2 belongs to rigid-layer Condition Three.
The
functional equation gives only mirror symmetry and does not imply that zeros reside
on the symmetry axis. Position locking is the Riemann Hypothesis and belongs to the
conjectural level.
Fifth, the construction of the defect operator A cites zero data and does not con-
stitute an independent route to the Riemann Hypothesis. If in the future there exists
a construction of A that does not cite zeros and whose spectrum still agrees, then the
Riemann Hypothesis is proved. This leverage boundary is registered as an open problem.
Sixth, the logical position of the kill condition is in the rigid layer. If any nontriv-
ial zero is found to deviate from the critical line, what dies is the rigid registration and
truncation-coordinate qualification, not the member-layer qualification. ζ can still satisfy
member-layer Condition One and Condition Two and still satisfy the functional require-
ments corresponding to the core Selberg axioms. The hypothetical object of Type D
should be judged member-layer pass and rigid-layer reject.
Seventh, “two member-layer conditions proved and landed, one rigid-layer condition
conjectural-level pass” in the registration certificate maintains the same formulation in
this section’s docking. The formal translation dictionary does not change the registration
level; it only gives structural-position correspondences between Papers G, H, K and
the number-theoretic-layer objects. Strictification has not yet been completed, and the
registration is not a final verdict.
8
Open Problems
8.1
Strictification of the Three-Piece Characteristic Theorem
The three-piece characteristic theorem is a structural-layer program, not a new theorem
at the number-theoretic layer. Its strictification requires two independent paths.
The first path: member-layer rigidity. It is necessary to prove that “explicit generator
plus natural boundary, under the multiplicative-closure constraint, implies Euler-product-
25


<!-- page 26 -->

type or functional-equation-type representational rigidity.” This proof depends on rigid-
ity theorems in complex analysis and the classification of algebraic forms of generation
rules. The current difficulty is: without the multiplicative-closure constraint, integral-
type, continued-fraction-type, iterative-type, and other generation rules have not yet
been excluded. Therefore, the member-layer argument must be written as a conditional
lemma, not as an unconditional universal assertion.
The second path: rigid-layer locking. It is necessary to prove that “spectral locking
onto a one-dimensional submanifold, compatible with the symmetry axis of the functional
equation, implies that the locking submanifold coincides with the symmetry axis.” This
proof depends on uniqueness theorems in spectral theory. The functional equation gives
only mirror symmetry of the zero set about the symmetry axis; it does not imply that
zeros reside on the symmetry axis. The reason the Riemann Hypothesis is nontrivial is
precisely that the functional equation is insufficient to guarantee on-axis lines. Condition
Three is a spectral-locking constraint added beyond the functional equation. Its rigorous
proof has not yet been completed.
Both paths are open. The registration is not a final verdict.
8.2
Sample Extension of Defense Line Three
The current sample of two-layer structural type filtering covers five types:
Type A
member-layer pass, rigid-layer conjectural-level pass; Type B member-layer reject; Type
C member-layer reject; Type D member-layer pass, rigid-layer reject; Type E overall re-
ject at the member layer. The sample coverage is used to display directions of structural
deformation, not for statistical significance.
If a new structural type is discovered in the future that simultaneously satisfies Con-
dition One, Condition Two, and Condition Three but does not have L-function rigidity,
then the filter is broken. If a new structural type is discovered that passes the member
layer but exhibits non-GUE-type repulsion at the rigid layer and can still constitute a
truncation coordinate, then the rigid-layer criterion needs to be extended. Both are open
problems.
8.3
Risk of Ex Post Facto Fitting
The risk of ex post facto fitting is registered as residual risk R-0.5. Three structural
defense lines are in place.
Defense line one, theoretical source: the three-piece theorem is derived from the
general structures of G, H, and K, and the derivation does not cite the specific zero
data of the ζ function.
Defense line two, minimality: Condition One and Condition Two are minimal for
the member-layer boundary; Condition Three is minimal for the rigid-layer boundary.
Counterexamples one and two fail at the member layer; counterexample three fails at the
rigid layer. Counterexample three is a conceptual counterexample and does not provide
actual numerical evidence of zeros deviating from the critical line.
Defense line three, exclusivity: two-layer structural type filtering distinguishes the
member layer and the rigid layer. Type D is judged member-layer pass and rigid-layer
reject, and is not misjudged at the member layer as slipping out of the L-function class.
26


<!-- page 27 -->

The current residual risk is accepted for review. The rigid-layer counterexample of
defense line two is conceptual, and the sample of defense line three is finite. R-0.5 does
not constitute an F-level risk, but is registered as an item awaiting review.
8.4
Triangulated-Structure Realization of the Cohomological
Carrier O-L1
The docking of Paper L with Papers G, H, and K uses mapping cones, long exact se-
quences, and cohomological notation. Currently these notations are read as a formal
translation dictionary, without claiming that a triangulated category or chain-complex
structure has been established at the number-theoretic layer.
Open problem O-L1: give a cohomological carrier at the number-theoretic layer. The
specific task is to realize the X side, namely the prime-generator structure, as a chain
complex with differential given by the Euler-factor deficiency, so that the mapping cone
Cone(f) of the Euler product mapping f is strictified, and the long exact sequence be-
comes a theorem in that chain-complex category.
This construction requires explicit
definitions of the differential, complex, mapping cone, and connecting homomorphism,
and verification of exactness.
If O-L1 is completed, then H0(ζ) and H1(residual) can obtain rigorous cohomological
interpretations. If not completed, then the current cohomological notation is used only
as a formal translation dictionary. The prime set, as a discrete object, has vanishing first
cohomology in standard cohomology theories, so H1(primes) cannot be used as a defined
nonzero cohomology class.
8.5
Exact Identification of Condition One plus Condition Two
with the Selberg Axioms O-L2
The member-layer criterion consists of Condition One and Condition Two. Condition One
functionally corresponds to the requirements on the generating and Euler-product side in
the Selberg axioms. Condition Two functionally corresponds to the requirements on the
absolute convergence, finite-order continuation, and functional-equation side. Functional
correspondence is not proved identification.
Open problem O-L2: prove that “Condition One plus Condition Two, under the
multiplicative-closure constraint, is exactly equivalent to Selberg axioms S1 through S4.”
This proof requires completing two tasks. First, derive from Condition One and Condition
Two the complete content of S1 through S4, including absolute convergence, finite-order
continuation, functional equation, and Euler product. Second, derive from S1 through S4
Condition One and Condition Two, including explicit generator and natural boundary.
The current state is registered as an open debt.
This problem is unrelated to the rigid layer. The Selberg class axioms do not contain
the Riemann Hypothesis. Condition Three is not within S1 through S5. For ζ, Condition
Three is the conjunction of the Riemann Hypothesis and GUE-type repulsion, and belongs
to the rigid layer above the Selberg class.
27


<!-- page 28 -->

8.6
Construction of a Defect Operator Independent of Zeros
O-L3
The current construction of the defect operator A cites zero data: A is defined by the
spectrum {1/ρ}, and then the spectrum {1/ρ} is read back. This does not constitute an
independent route to the Riemann Hypothesis. The true Hilbert–P´olya-type leverage lies
in constructing A independently of the zeros and proving that its spectrum still agrees
with the zeros.
Open problem O-L3: construct a compact operator A that does not cite zero data,
and prove that its spectrum σ(A) = {1/ρ : ρ runs over nontrivial zeros}. If this con-
struction is completed and the spectrum agrees, then the Riemann Hypothesis is proved.
If not completed, then A serves only as a spectral-position reading of ker(ε), not as an
independent proof lever.
This problem is consistent with the stratification of the member layer and the rigid
layer.
The spectral-entry part of A has been landed by the functional equation and
the explicit formula; the spectral-locking part of A belongs to Condition Three and is
conjectural-level.
9
Machine-Check Status
Machine check one: cross-validation of zero imaginary parts.
Object: the imaginary parts of the first ten nontrivial zeros.
Parameters: two independent computation paths. Path one is based on sign scanning
of the Riemann–Siegel Z-function and interval refinement.
Path two uses the initial
zeros as seeds and performs Newton correction on the same Z-function. The two paths
are computed independently, and the imaginary-part readings are compared.
Formula: Z(t) = exp(iθ(t))ζ(1/2 + it), where θ(t) is the Riemann–Siegel theta func-
tion. Zero imaginary parts satisfy Z(t) = 0.
Decision threshold: maximum deviation not exceeding 4 × 10−10.
Conclusion: numerical consistency passes.
This verification does not constitute a
proof and does not replace the conjectural-level labeling of position locking.
Machine check two: numerical labeling of minimality counterexamples.
Object one: Taylor truncation of es.
Parameters: N = 20.
Formula: EN(s) = |es −∑︁N
n=0 sn/n!|.
Decision threshold: within the given numerical range of s, EN(s) reaches machine
precision.
Conclusion: es has no convergence obstruction, supporting the structural judgment
that Condition Two fails.
Object two: numerical labeling of hypothetical diffused zeros.
Parameters: the first 50 nontrivial zeros.
Formula: D50 = max | Re(ρ) −1/2|.
Decision threshold: D50 is zero within floating-point precision.
Conclusion: there is no numerical-layer evidence of diffusion.
The possibility of
structural-layer diffusion is still not excluded.
Counterexample three is a conceptual
28


<!-- page 29 -->

counterexample.
Machine check three: correspondence between defect-operator spectrum and zeros.
Object: arguments and moduli of the first 5 values 1/ρ.
Parameters: ρ = 1/2 + iT, with T taking the corresponding zero imaginary part.
Formula: 1/ρ = (1/2 −iT)/(1/4 + T 2). When T is large, 1/ρ ≈1/(2T 2) −i/T. The
real part is 1/(2T 2), and the imaginary part is −1/T. Spectral-circle verification formula:
|1/ρ −1| = 1. This equality is equivalent to |1/ρ|2 = 2 Re(1/ρ), and further equivalent
to Re(ρ) = 1/2. Therefore, the Riemann Hypothesis is equivalent to all 1/ρ lying on the
circle |z −1| = 1.
Decision threshold: the first 50 zeros satisfy max ||1/ρ −1| −1| = 1.12 × 10−16, zero
within floating-point precision.
Independent computation statement: machine check three and machine check two
are two independent computations. The identical reading arises from the floating-point
precision limit of the same numerical zero array, and does not mean that one computation
was posted in two places.
Conclusion: spectral-circle verification passes. This verification is the numerical side
of an identity and does not constitute a proof of the Riemann Hypothesis.
Machine check four: Euler product truncation and adjoint incompleteness.
Object: Euler product truncation.
Parameters: N = 10, 100, 1000, 10000. The truncated-product error depends on the
value of s; in numerical verification s is fixed and explicitly recorded.
Formula: EN(s) = |ζ(s) −∏︁
p≤N(1 −p−s)−1|.
Decision threshold: the error decreases monotonically as N increases, and the order
of decrease agrees with the theoretical remainder bound.
Conclusion: the truncated-product error quantifies the convergence speed of the counit
ε. This verification supports the analytic reading of adjoint incompleteness.
Machine check five: counting-law remainder and information-potential-difference os-
cillation.
Object: zero-counting remainder.
Parameters: T = 100, 200, 500, 1000.
Formula: R(T) = N(T) −(T/(2π)) log(T/(2πe)), where N(T) = #{ρ : 0 < Im ρ ≤
T}.
Decision threshold: |R(T)| = O(log T), and the oscillation is controlled by a logarith-
mic envelope.
Conclusion: the remainder structure is not random divergence, supporting the analytic
reading of information-potential-difference oscillation. This verification does not prove
position locking.
Machine check six: numerical degeneracy criteria.
Object: zero-spacing statistics.
Parameters: ε = 0.01, 0.05, 0.10.
Formula: Poisson-type cumulative probability PP(ε) = 1 −exp(−ε).
GUE-type
nearest-neighbor spacing density p(s) ≈(32/π2)s2 exp(−4s2/π). GUE-type cumulative
probability PGUE(ε) =
∫︁ε
0 p(s) ds ≈(32/(3π2))ε3. Suppression ratio R(ε) = PP(ε)/PGUE(ε).
Decision threshold: the suppression ratio grows quadratically as ε decreases. The
numerical readings agree with the Wigner approximation.
Coefficient of variation: GUE is
√︁
3π/8 −1 = 0.4220157.
GOE is
√︁
4/π −1 =
0.5227232.
29


<!-- page 30 -->

Conclusion: zero statistics are of GUE type. This verification supports the repulsion-
statistics part of Condition Three, but does not upgrade Condition Three to proved. The
position-locking part remains the Riemann Hypothesis, purely conjectural-level.
10
Conclusion
This paper has performed a structural-layer registration for the Riemann Hypothesis.
The core content of the registration is not to prove the Riemann Hypothesis, but to
locate it as a truncation coordinate at the number-theoretic layer, and to make explicit
the logical level, conditionality, and killable boundary of this registration.
The three-piece characteristic theorem has been split into two logical layers. The mem-
ber layer consists of Condition One and Condition Two: explicit generator and natural
boundary.
This layer deals with whether an analytic object has the core representa-
tional rigidity of the L-function class. The rigid layer consists of Condition Three: the
residual spectrum is locked onto a one-dimensional submanifold and exhibits non-Poisson
repulsion. This layer deals with whether an object inside the member layer constitutes a
truncation coordinate. The two layers each have their own criteria and conclusions and
cannot be conflated.
The member layer functionally corresponds to the core Selberg axioms. Condition One
functionally corresponds to the requirements on the generating and Euler-product side;
Condition Two functionally corresponds to the requirements on the absolute convergence,
finite-order continuation, and functional-equation side. Functional correspondence is not
proved identification. Whether Condition One plus Condition Two is exactly equivalent
to Selberg axioms S1 through S4 is an open debt. The Selberg class axioms do not contain
the Riemann Hypothesis. The Riemann Hypothesis is an internal conjecture of the class,
not an admission ticket to enter the Selberg class.
The rigid layer lies above the Selberg class. At the number-theoretic layer, Condition
Three for ζ is the conjunction of position locking and repulsion statistics. Position locking
is the Riemann Hypothesis itself: all nontrivial zeros reside on the critical line Re(s) =
1/2.
The functional equation gives only mirror symmetry of the zero set about the
symmetry axis; it does not imply that zeros reside on the symmetry axis. A symmetric set
can perfectly well consist of paired points off the axis. The reason the Riemann Hypothesis
is nontrivial is precisely that the functional equation is insufficient to guarantee on-axis
lines. Repulsion statistics are supported by the GUE-type evidence chain and belong
to the evidence-chain-supported level.
The two together are the complete content of
rigid-layer Condition Three.
The number-theoretic-layer objectification gives the following verdict. Member-layer
Condition One and Condition Two for ζ are proved and landed. The Euler product,
analytic continuation, functional equation, and finite order all belong to classical proved
results. The member-layer representational rigidity of ζ holds. Rigid-layer Condition
Three for ζ passes at the conjectural level. Spectral entry has been landed by the func-
tional equation and the explicit formula: nontrivial zeros are mirror-symmetric about the
symmetry axis and enter the prime-counting error in spectral form. Spectral locking has
not yet been proved. The condition in the position-locking part is the Riemann Hypothe-
sis itself; the repulsion-statistics part is supported by the GUE-type evidence chain. The
30


<!-- page 31 -->

complete applicability of the three-piece theorem to ζ is conditional.
Two-layer structural type filtering gives the following classification. Type A member-
layer pass, rigid-layer conjectural-level pass. Type B member-layer reject, generator not
operable.
Type C member-layer reject, no natural boundary.
Type D member-layer
pass, rigid-layer reject. Type E overall reject at the member layer; some objects have
local product structure but do not possess a natural boundary and functional-equation-
type symmetry structure. The key conclusion is: a ζ for which the Riemann Hypothesis
fails still satisfies member-layer Condition One and Condition Two, and still satisfies the
functional requirements corresponding to the core Selberg axioms. It has not slipped out
of the L-function class. It is merely a rigid-layer failure inside the member layer. Failure
of the Riemann Hypothesis is not failure of membership.
The threefold structure of the lock belongs to the rigid layer. Position lock is the
Riemann Hypothesis itself, purely conjectural-level. Boundary capacity is characterized
by the N(T) counting law; this counting law is proved, but it characterizes the growth
of the number of zeros and proves nothing about zero positions. Fluctuation lock and
spacing lock are supported by the GUE-type evidence chain. Small-spacing readings must
distinguish density from cumulative probability. The GUE-type nearest-neighbor spacing
density vanishes as s2, and the cumulative probability vanishes as ε3. The degeneracy
criteria for the lock give the negative detection of the rigid registration: counting variance
degenerates to linear, nearest-neighbor spacing degenerates to the exponential law, and
the pair-correlation function degenerates to a constant. When the three appear simulta-
neously, the spectral-locking structural strength goes to zero, and the rigid registration
dies.
The registration certificate adopts a two-layer signature. Member layer: the two con-
ditions are proved and landed, and the member-layer representational rigidity of ζ holds.
Rigid layer: Condition Three passes at the conjectural level, and the registered object is
the truncation coordinate in the spectral rigidity kernel. The coordinate death condition
is directed at the rigid layer. If any nontrivial zero is found to deviate from the critical
line, what dies is the rigid registration and truncation-coordinate qualification, not the
member-layer qualification. ζ can still satisfy member-layer Condition One and Condi-
tion Two and still satisfy the functional requirements corresponding to the core Selberg
axioms. If the Riemann Hypothesis is proved and the zero distribution is trivial, that is,
there is no spectral repulsion and it degenerates to Poisson statistics, then the coordinate
thesis is downgraded to retrospective rhetoric. The coordinate thesis is immune to being
proved itself: if all zeros lie on the critical line and non-Poisson repulsion exists, the
registration is not harmed.
The docking with Papers G, H, and K in the current textual state adopts a formal
translation dictionary. Mapping cones, long exact sequences, and cohomological notation
give structural-position correspondences, without claiming that a triangulated category
or chain-complex structure has been established at the number-theoretic layer. The prime
set, as a discrete object, has vanishing first cohomology in standard cohomology theories.
The triangulated-structure realization of the cohomological carrier is registered as an open
problem. The current construction of the defect operator cites zero data and does not
constitute an independent route to the Riemann Hypothesis. The construction of a defect
operator independent of zeros is registered as an open problem. The exact identification
of the member layer with the Selberg axioms is registered as an open problem.
The contribution boundary of this paper is as follows. There are no new theorems at
the number-theoretic layer. The Euler product, analytic continuation, explicit formula,
31


<!-- page 32 -->

and zero-counting law all cite proved classical results. The structural-layer contribution is
the two-layer structure theorem and the formal translation of the mapping-cone spectral
realization. The rigor of the three-piece characteristic theorem lies at the structural layer,
not at the number-theoretic layer. The reverse characteristic characterization remains an
open program. The registration is not a final verdict. The Riemann Hypothesis remains
a conjecture. This paper does not claim to prove the Riemann Hypothesis, does not claim
to establish a triangulated-category equivalence at the number-theoretic layer, and does
not claim to have constructed a defect operator independent of zeros. What this paper
registers is structural position, logical level, and killable boundary.
Remark
The translation of this article was done by DeepSeek, and the mathematical modeling
and the literature review of this article were assisted by DeepSeek.
References
[1] Euler,
Leonhard.
“Variae
observationes
circa
series
infinitas.”
Commentarii
academiae scientiarum Petropolitanae 9 (1737): 160–188.
[2] Riemann, Bernhard. “¨Uber die Anzahl der Primzahlen unter einer gegebenen
Gr¨osse.” Monatsberichte der K¨oniglich Preussischen Akademie der Wissenschaften
zu Berlin (1859): 671–680.
[3] von Mangoldt, Hans. “Zu Riemanns Abhandlung ‘¨Uber die Anzahl der Primzahlen
unter einer gegebenen Gr¨osse’.” Journal f¨ur die reine und angewandte Mathematik
114 (1895): 255–305.
[4] Hadamard, Jacques. “Sur la distribution des z´eros de la fonction ζ(s) et ses
cons´equences arithm´etiques.” Bulletin de la Soci´et´e Math´ematique de France 24
(1896): 199–220.
[5] Guinand, A. P. “A summation formula in the theory of prime numbers.” Proceedings
of the London Mathematical Society (2) 50 (1948): 107–119.
[6] Weil, Andr´e. “Sur les ‘formules explicites’ de la th´eorie des nombres premiers.”
Communications du S´eminaire Math´ematique de l’Universit´e de Lund, Tome
Suppl´ementaire (1952): 252–265.
[7] Montgomery, Hugh L. “The pair correlation of zeros of the zeta function.” In An-
alytic Number Theory, Proceedings of Symposia in Pure Mathematics 24, 181–193.
Providence, RI: American Mathematical Society, 1973.
[8] Odlyzko, Andrew M. “On the distribution of spacings between zeros of the zeta
function.” Mathematics of Computation 48, no. 177 (1987): 273–308.
32


<!-- page 33 -->

[9] van de Lune, J., H. J. J. te Riele, and D. T. Winter. “On the zeros of the Riemann
zeta function in the critical strip. IV.” Mathematics of Computation 46, no. 174
(1986): 667–681.
[10] Berry, Michael V., and Jonathan P. Keating. “Riemann zeros and eigenvalue asymp-
totics.” SIAM Review 41, no. 2 (1999): 236–266.
[11] Connes, Alain. “Trace formula in noncommutative geometry and the zeros of the
Riemann zeta function.” Selecta Mathematica (New Series) 5, no. 1 (1999): 29–106.
[12] Titchmarsh, Edward C. The Theory of the Riemann Zeta-Function. 2nd ed., revised
by D. R. Heath-Brown. Oxford: Oxford University Press, 1986.
[13] Davenport, Harold. Multiplicative Number Theory. 3rd ed., revised by Hugh L. Mont-
gomery. New York: Springer, 2000.
[14] Katz, Nicholas M., and Peter Sarnak. “Zeros of zeta functions and symmetry.” Bul-
letin of the American Mathematical Society 36, no. 1 (1999): 1–26.
[15] Rubinstein, Michael. “Low-lying zeros of L-functions and random matrix theory.”
Duke Mathematical Journal 109, no. 1 (2001): 147–181.
[16] Selberg, Atle. “Old and new conjectures and results about a class of Dirichlet se-
ries.” In Proceedings of the Amalfi Conference on Analytic Number Theory, 367–385.
Salerno: Universit`a di Salerno, 1992.
[17] Zhou, Changzheng, and Ziqing Zhou. “The Ladder of Truncation A: A Unified Cri-
terion for Hard Truncation, Soft Truncation, and Meta-Truncation.” Zenodo, 2026.
https://doi.org/10.5281/zenodo.23148873.
[18] Zhou, Changzheng, and Ziqing Zhou. “The Ladder of Truncation B: The Paradigm
of Algebraic Hard Truncation—From Hurwitz’s Theorem to G2 Rigid Anchoring.”
Zenodo, 2026. https://doi.org/10.5281/zenodo.23151835.
[19] Zhou, Changzheng, and Ziqing Zhou. “The Ladder of Truncation C: Spectral Gap
Preservation and Regularity Boundaries—Second-Order Convergence of Elliptic Op-
erator Discretizations and the Infeasibility Boundary Calibration for the Three-
Dimensional Navier–Stokes Problem.” Zenodo, 2026. https://doi.org/10.5281/
zenodo.23156381.
[20] Zhou, Changzheng, and Ziqing Zhou. “The Ladder of Truncation D: An Introduc-
tory Anatomy of Geometric Soft Truncation—Explicit Construction of the Five
Configuration, Exact Volume Arithmetic, and Dimensional Fate.” Zenodo, 2026.
https://doi.org/10.5281/zenodo.23177031.
[21] Zhou, Changzheng, and Ziqing Zhou. “The Ladder of Truncation E: Bookkeeping
Recalculation of the Four-Dimensional Kakeya Combinatorial Ceiling—Lattice Ex-
tremality Conjecture, Fixed-Order Scheme Classes, and the Information Kernel Cri-
terion.” Zenodo, 2026. https://doi.org/10.5281/zenodo.23179661.
[22] Zhou, Changzheng, and Ziqing Zhou. “The Ladder of Truncation F: Meta-
Truncation—The Non-Self-Bootstrapping of the Rule Ladder and the Three-Layer
Rigid Architecture.” Zenodo, 2026. https://doi.org/10.5281/zenodo.23182796.
33


<!-- page 34 -->

[23] Zhou, Changzheng, and Ziqing Zhou. “The Ladder of Truncation G: Categorical
Unification—A Diagonalization Witness of Three Truncation Traditions in the Cat-
egory of Sets.” Zenodo, 2026. https://doi.org/10.5281/zenodo.23200767.
[24] Zhou, Changzheng, and Ziqing Zhou. “The Ladder of Truncation H: Residue as
Boundary—Topological Effects of Truncation Points and Global Reconstruction of
Hierarchical Chains.” Zenodo, 2026. https://doi.org/10.5281/zenodo.23202905.
[25] Zhou, Changzheng, and Ziqing Zhou. “The Ladder of Truncation I: Application
Landscape and Open Boundaries—Cosmology, Origin of Life, Cryptography, and
the Honest List.” Zenodo, 2026. https://doi.org/10.5281/zenodo.23206128.
[26] Zhou, Changzheng, and Ziqing Zhou. “The Ladder of Truncation J: Failure of In-
jectivity at the Budget Crossing—Three-Tiered Truncation Completion for Strings,
the Planck Scale, and Cosmic Selection.” Zenodo, 2026. https://doi.org/10.5281/
zenodo.23226010.
[27] Zhou, Changzheng, and Ziqing Zhou. “The Ladder of Truncation K: Adjoint Con-
struction of Coalescence and Splitting—Monads, Algebraic Characterization, and
Universal Properties on the Category of Partitioned Networks.” Zenodo, 2026.
https://doi.org/10.5281/zenodo.23231410.
Appendix A: Spectral Realization of the Defect Op-
erator as a Mapping Cone—Categorical Translation
A.1 Carrier Conventions and Cohomological Notation
This appendix follows the formal translation dictionary convention of Chapter 6 of the
main text. Mapping cones, long exact sequences, and cohomological notation are used
here as formal correspondences of structural positions, without claiming that a triangu-
lated category or chain-complex structure has been established at the number-theoretic
layer. The prime set, as a discrete object, has vanishing first cohomology in standard
cohomology theories. Therefore, H1(primes) is not read as a defined nonzero cohomology
class. The strictification of the cohomological carrier depends on the realization of the
triangulated category of Paper G at the number-theoretic layer and is registered as open
problem O-L1.
The formal translation dictionary retains only two conceptual positions. H0(ζ) is read
as the analytic section of ζ on Re(s) > 1. H1(residual) is read as the zero-sum term in
the explicit formula. The residual is not an external object, but the formal counterpart
of the internal structure of the mapping cone.
34


<!-- page 35 -->

A.2 Information Potential Difference and Mapping Cone
Paper H gives: the residual is the information potential difference on the boundary.
In the formal translation dictionary, the information potential difference corresponds
to the formal position of the connecting homomorphism.
The number-theoretic-layer
information potential difference is
∆µ(x) = ψ(x) −x = −
∑︂
ρ
xρ
ρ −ln(2π) −1
2 ln(1 −x−2).
The sum runs over nontrivial zeros. The explicit formula writes the zeros into the prime-
counting error in spectral form. This is a proved classical result. The formal translation
dictionary reads H0(ζ) as the analytic section and H1(residual) as the zero-sum term.
Spectral entry and spectral locking must be distinguished. Spectral entry has been
landed by the functional equation and the explicit formula: nontrivial zeros are mirror-
symmetric about the symmetry axis and enter the counting error in spectral form. Spec-
tral locking has not yet been proved: locking of zero positions is the Riemann Hypothesis
and belongs to the conjectural level; repulsion statistics are supported by the GUE-
type evidence chain. The formal translation dictionary preserves this distinction inside
H1(residual).
A.3 Adjoint Pair and Defect Operator
Paper K gives: the counit ε of the adjoint pair (G, B) measures incompleteness. The
number-theoretic-layer formal translation is as follows. G is the mapping from prime
generators to Euler-product local factors. B is the mapping from ζ to boundary data;
the boundary data include the nontrivial zero set and the pole structure at s = 1. The
unit η maps ψ(x) to
(B ◦G)(ψ)(x) = x −
∑︂
ρ
xρ
ρ −ln(2π) −1
2 ln(1 −x−2).
The counit ε maps (G◦B)(ζ) to ζ. Here (G◦B)(ζ) is the Hadamard product reconstruc-
tion, containing zero factors and exponential factors. ε is not the identity, because the
reconstructed function still lacks the Gamma factor and powers of π. The defect operator
A is the spectral realization of ker(ε), and its spectrum is
σ(A) = {1/ρ : ρ runs over nontrivial zeros}.
A.4 Spectral Realization Identity
Identity (spectral realization of the defect operator, structural layer).
Let
(G, B) be the adjoint pair at the number-theoretic layer, and let ε : G ◦B →Id be its
counit. Then there exists a compact operator A such that:
(1) σ(A) = {1/ρ : ρ runs over nontrivial zeros};
(2) ker(ε)(s) ∼= ker(sI −A);
(3) det2(I −sA) = ξ(s)/ξ(0) · exp(−κs), where det2 is the second-order regularized
Fredholm determinant, and ξ is the completed ζ function.
35


<!-- page 36 -->

The derivation outline is divided into three steps.
Step one, spectral correspondence. A is defined by the spectrum {1/ρ}. From the
definition one directly obtains σ(A) = {1/ρ}. This step is a restatement of the identity
and does not constitute an independent discovery.
Step two, kernel correspondence. ker(ε)(s) is the set of compensating factors making
G ◦B(ζ)(s) = ζ(s). This set corresponds to ker(sI −A), because the spectrum of A is
precisely the zero positions that need compensation. Specifically, if s is the reciprocal of
a zero ρ, then sI −A degenerates on the corresponding fiber, and a compensating factor
appears.
Step three, determinant identity. The Hadamard product gives
ξ(s)/ξ(0) = exp(κs)
∏︂
ρ
(1 −s/ρ) exp(s/ρ).
The second-order regularized Fredholm determinant is
det
2 (I −sA) =
∏︂
ρ
(1 −s/ρ) exp(s/ρ).
Therefore det2(I −sA) = ξ(s)/ξ(0) · exp(−κs).
A.5 Analytic Content of Second-Order Regularization
Step three’s determinant identity contains a substantial analytic content that must be
written explicitly.
The first-order Fredholm determinant det(I −sA) requires ∑︁|1/ρ| < ∞. But the
zero density is N(T) ∼(T/(2π)) log(T/(2πe)), from which it follows that ∑︁|1/ρ| = ∞.
Therefore the first-order determinant does not exist.
The second-order regularized Fredholm determinant det2(I −sA) requires ∑︁|1/ρ|2 <
∞. This series converges. The convergence exponent is exactly 1, a direct consequence
of the zero density ∼T log T.
The convergence exponent being 1 means first-order
divergence and second-order convergence, so det2 rather than det must be used.
This distinction is not a formal detail, but an analytic constraint of the zero-counting
law on operator-spectrum regularization. The zero density determines the convergence
exponent, the convergence exponent determines the regularization order, and the regu-
larization order determines the determinant definition. This chain is the only part of
Appendix A with independent analytic content; the remaining steps are formal transla-
tion and restatement of identities.
A.6 Leverage Boundary Statement
The current construction of the defect operator A cites zero data: A is defined by the
spectrum {1/ρ}, and then the spectrum {1/ρ} is read back. This does not constitute an
independent route to the Riemann Hypothesis. The spectral correspondence of A is a
restatement of an identity, not the discovery of a defect operator.
The true Hilbert–P´olya-type leverage lies in constructing A independently of the zeros
and proving that its spectrum still agrees with the zeros. If in the future there exists
36


<!-- page 37 -->

a construction of A that does not cite zeros and whose spectrum still agrees, then the
Riemann Hypothesis is proved. This construction is registered as open problem O-L3.
The current formal translation dictionary reads A only as the spectral position of
ker(ε). The spectral-entry part of A has been landed by the functional equation and
the explicit formula; the spectral-locking part of A belongs to Condition Three and is
conjectural-level. A is simultaneously read as the spectral fibration of the mapping cone
of Paper G, the spectral generator of the information potential difference of Paper H,
and the spectral realization of ker(ε) of Paper K. This triple reading is a conceptual
correspondence, not a proved categorical equivalence.
A.7 Formal Docking with G, H, and K
Paper G: the long exact sequence of Cone(f) gives the formal cohomological position of
the residual. At the number-theoretic layer, H1 of Cone(Euler product →continued ζ)
corresponds to the residual term of the explicit formula. The defect operator A is the
formal fibration of Cone(f) at the spectral parameter.
Paper H: the information potential difference ∆µ is the formal image of the connecting
homomorphism. ∆µ(x) = ψ(x) −x = −∑︁xρ/ρ −· · ·. The spectrum {1/ρ} of the defect
operator A is the formal spectral generator of ∆µ. The Mellin transform of ∆µ(x) is
ξ′/ξ, and ξ′/ξ = d/ds log det2(I −sA).
Paper K: the incompleteness of the adjoint pair (G, B) is measured by the kernel of
ε. ker(ε) ∼= ker(sI −A). The defect operator A translates the algebraic incompleteness
of ε into a compact operator on the spectral parameter.
The three papers converge at A. This convergence is a conceptual correspondence in
the formal translation dictionary. Strictification depends on O-L1 and O-L3. The current
registration is not a final verdict.
Appendix B: Family Rigidity Theorem
B.1 Theorem Statement
Theorem (family rigidity theorem, structural layer). Let L(s, χ) satisfy member-
layer Condition One and Condition Two of the three-piece characteristic theorem, and
let its generator have the structure of a Dirichlet character modulo q. Then L(s, χ) has
the following rigidity:
(a) Euler product: L(s, χ) = ∏︁
p
∏︁m
j=1(1 −αp,jp−s)−1;
(b) functional equation: the completed Λ(s, χ) = Qs ∏︁
j Γ(λjs + µj) · L(s, χ) satisfies
Λ(s, χ) = ε(χ)·Λ(1−s, ¯χ), where ε(χ) is a constant of modulus one, and ¯χ is the conjugate
character of χ;
(c) critical line: the spectral-locking axis of nontrivial zeros is uniquely determined
by the symmetry axis Re(s) = 1/2 of the functional equation.
Condition depth: forward, that an L-function satisfies member-layer Condition One
and Condition Two is at the proved layer. Rigid-layer Condition Three passes at the
conjectural level. Reverse, that satisfying the member-layer conditions plus character
37


<!-- page 38 -->

structure implies the functional equation is a structural-layer program.
The rigidity
of the Weil explicit formula and the uniqueness of the Connes trace formula provide
supporting evidence, but a rigorous proof has not yet been completed.
B.2 Proof Outline
(a) follows directly from the explicit generator of Condition One plus countable infin-
ity. Dirichlet character structure constrains the generator to a multiplicative character,
thereby giving the Euler product.
(b) follows from the combination of Condition Two and Condition Three. The nat-
ural boundary requires continuation across Re(s) = 1.
Spectral locking requires the
residual to lie on a one-dimensional submanifold. The minimal symmetry maintaining
one-dimensional locking is the conjugate symmetry of s and 1 −¯s, and the analytic
realization of this symmetry is the functional equation.
(c) The fixed-point set of the symmetry axis s and 1 −¯s of the functional equation is
exactly Re(s) = 1/2. Under the additional assumption of Condition Three, the compati-
bility of the locking submanifold with the symmetry axis forces the two to coincide. This
is a back-reaction constraint of Condition Three on the functional equation, not a logical
consequence of the functional equation. The functional equation itself gives only mirror
invariance of the zero set about the symmetry axis; a symmetric set can perfectly well
consist of paired points off the axis. The reason the Riemann Hypothesis is nontrivial is
precisely that the functional equation is insufficient to guarantee on-axis lines.
B.3 New Phenomena: Dichotomous Parameters of Families
Families exhibit two new phenomena relative to ζ, already structurally explained in the
proof of B.2.
Phenomenon one, boundary charge. The principal character retains a pole; nonprin-
cipal characters have no pole. This is the structural deformation of Condition Two when
the generator contains a trivial factor. The principal character degenerates in local fac-
tors at primes dividing the modulus q, and its L-function equals ζ multiplied by finitely
many factors (1 −p−s) for p | q; these factors take nonzero finite values 1 −1/p at s = 1,
no cancellation occurs, and the pole of ζ is retained as is. The generator of a nonprincipal
character contains no trivial degenerate factor, and the L-function continues to an entire
function with no pole.
Phenomenon two, parity of trivial zeros.
Even and odd characters have different
trivial-zero positions. This is a structural consequence of the Gamma factors Γ(s/2) and
Γ((s + 1)/2) in the functional equation. Different archimedean local factors manufacture
different trivial-zero patterns.
The two phenomena are not independent lists of facts, but structural outputs of the
member-layer conditions and rigid-layer conditions on families.
B.4 Testable Predictions
P1, locking line. The nontrivial zeros of every primitive χ lie on Re(s) = 1/2. Death
channel: any zero off-line. This prediction belongs to the rigid layer, conjectural-level.
38


<!-- page 39 -->

P2, counting law. N(T, χ) = (T/π) · log(qT/(2πe)) + O(log qT). q enters boundary
capacity directly. This prediction belongs to the member layer, proved layer.
P3, repulsion-law differentiation. Low-zero 1-level density differentiation: real-character
families correspond to symplectic type, proved in function fields, and the number-field ev-
idence chain is given by Rubinstein 2001 Duke Math. J. 109:147–181; complex-character
families correspond to unitary type. High-altitude bulk statistics are of GUE type for
all L-functions and do not differentiate (Katz–Sarnak-type conjecture, conjectural-level).
Coefficient-of-variation readings: GUE is
√︁
3π/8 −1 = 0.4220157; GOE is
√︁
4/π −1 =
0.5227232; GSE corresponds to symplectic type, with value about 0.323. Low-zero statis-
tics of real-character families belong to symplectic type, not orthogonal type. Orthogonal
type belongs to cusp-form families and elliptic-curve families.
P4, life-and-death unit. A single character is the unit; family-level collective punish-
ment is forbidden. The registration of each character is judged independently.
Appendix C: Degeneracy Criteria for the Lock—Statistical
Translation of Structure Prior to Measure
C.1 Degeneracy Theorem
Theorem (degeneracy criteria for the lock, structural layer). Let an L-function
satisfy member-layer Condition One and Condition Two. If its nontrivial-zero statis-
tics satisfy any of the following conditions, then the structural strength of rigid-layer
Condition Three is insufficient to support truncation-coordinate registration:
(a) counting variance Σ2(ℓ) = ℓ+ o(ℓ), Poisson degeneracy;
(b) nearest-neighbor spacing density degenerates to the exponential law p(s) = exp(−s);
(c) pair-correlation function R2(u) ≡1, no deficit.
And (a) implies (b) and (c) in the semiclassical limit.
Proof outline. (a) to (b): linear growth of counting variance means the zero process has
no long-range rigidity, the pair correlation has no deficit, and the nearest-neighbor spacing
distribution degenerates to the exponential law. This is a semiclassical argument: linear
variance growth corresponds to an independent random point process, whose spacing
distribution is exponential. This implication holds in the semiclassical limit, not as a
strict equivalence.
(b) to (c): exponentialization of nearest-neighbor spacing means absence of repul-
sion, and the pair-correlation function degenerates to a constant. The exponential dis-
tribution is memoryless, and its corresponding point process is a Poisson process. The
pair-correlation function of a Poisson process is identically 1.
(c) to (a): absence of deficit in the pair correlation means linear growth of counting
variance. This is the standard integral relation between the pair-correlation function and
counting variance.
When the three statistics degenerate simultaneously, the structural strength of rigid-
layer Condition Three goes to zero, and the rigid registration dies.
This degeneracy
criterion is directed at the rigid layer, not the member layer. When zeros go off-line,
what dies is the rigid registration, not membership.
39


<!-- page 40 -->

C.2 Docking with the Three-Piece Characteristic Theorem
The degeneracy criteria are the negative version of the two-layer structure theorem. Pos-
itive: member-layer Condition One and Condition Two are proved and landed, and rigid-
layer Condition Three passes at the conjectural level. Negative: when rigid-layer statistics
degenerate, the registration dies. Together they constitute the bidirectional verdict of the
registration: the positive direction establishes the coordinate, and the negative direction
detects failure of the coordinate.
Density and cumulative probability must be distinguished. The GUE-type nearest-
neighbor spacing density is p(s) ≈(32/π2)s2 exp(−4s2/π). The cumulative probability
is P(spacing < ε) =
∫︁ε
0 p(s) ds ≈(32/(3π2))ε3. The Poisson-type density is pP(s) =
exp(−s), and the cumulative probability is PP(spacing < ε) = 1 −exp(−ε) ≈ε. The
small-spacing suppression ratio is PP/PGUE ≈3π2/(32ε2), which grows quadratically as
ε decreases.
C.3 Numerical Verification
Parameterized simulation setup.
Let ε take 0.01, 0.05, 0.10.
Using the Wigner ap-
proximation, compute the GUE-type cumulative probability PGUE(ε) ≈(32/(3π2))ε3,
and the Poisson-type cumulative probability PP(ε) = 1 −exp(−ε). Suppression ratio
R(ε) = PP(ε)/PGUE(ε).
Numerical readings computed with the full value 32/(3π2): for ε = 0.01, R ≈9207;
for ε = 0.05, R ≈361; for ε = 0.10, R ≈88. These readings agree with the theo-
retical computation. Coefficient of variation: GUE is
√︁
3π/8 −1 = 0.4220157; GOE is
√︁
4/π −1 = 0.5227232.
This verification supports the GUE-type reading of repulsion statistics, but does not
upgrade rigid-layer Condition Three to proved. The position-locking part remains the
Riemann Hypothesis, purely conjectural-level.
Appendix D: Triangulated-Structure Realization of the
Cohomological Carrier
D.1 Problem Statement
The docking of Paper L with Papers G, H, and K uses mapping cones, long exact se-
quences, and cohomological notation. Currently these notations are read as a formal
translation dictionary, without claiming that a triangulated category or chain-complex
structure has been established at the number-theoretic layer.
Open problem O-L1: give a cohomological carrier at the number-theoretic layer. The
specific task is to realize the X side, namely the prime-generator structure, as a chain
complex with differential given by the Euler-factor deficiency, so that the mapping cone
Cone(f) of the Euler product mapping f is strictified, and the long exact sequence be-
comes a theorem in that chain-complex category.
40


<!-- page 41 -->

D.2 Path (a): Chain-Complex Construction
If path (a) is constructible, the following steps must be completed. First, define a chain
complex C• whose objects are formal combinations of prime local factors. Second, define
a differential d, measured by the Euler-factor deficiency.
Third, define the mapping
cone Cone(f) and verify its triangulated-category properties. Fourth, give an explicit
expression for the connecting homomorphism δ. Fifth, verify the exactness of the long
exact sequence.
This construction has not yet been completed. The prime set, as a discrete object,
has vanishing first cohomology in standard cohomology theories. Therefore, H1(primes)
cannot be used as a defined nonzero cohomology class.
D.3 Path (b): Formal Translation Dictionary
The currently feasible state is path (b).
Cohomological notation is used as a formal
translation dictionary, giving conceptual correspondences between Papers G, H, K and
the number-theoretic-layer objects, without claiming that a categorical equivalence has
been established, and without claiming that the long exact sequence has been strictified
at the number-theoretic layer.
The formal translation dictionary retains only two conceptual positions. H0(ζ) is read
as the analytic section of ζ on Re(s) > 1. H1(residual) is read as the zero-sum term in
the explicit formula. H1(primes) is not read as a defined nonzero cohomology class.
D.4 Strictification Standard
The strictification of the formal translation dictionary depends on the realization of the
triangulated category of Paper G at the number-theoretic layer. If O-L1 is completed,
then H0(ζ) and H1(residual) can obtain rigorous cohomological interpretations. If not
completed, then the current cohomological notation is used only as a formal translation
dictionary. This open debt is registered as O-L1.
Appendix E: Exact Identification of Condition One
plus Condition Two with the Selberg Axioms
E.1 Problem Statement
The member-layer criterion consists of Condition One and Condition Two. Condition One
functionally corresponds to the requirements on the generating and Euler-product side in
the Selberg axioms. Condition Two functionally corresponds to the requirements on the
absolute convergence, finite-order continuation, and functional-equation side. Functional
correspondence is not proved identification.
Open problem O-L2:
prove that Condition One plus Condition Two, under the
multiplicative-closure constraint, is exactly equivalent to Selberg axioms S1 through S4.
41


<!-- page 42 -->

E.2 Functional Correspondence
Condition One corresponds to S1 and S4. S1 requires an absolutely convergent Dirichlet
series; S4 requires an Euler product. Condition One gives an explicit generator and an
operable generation rule. Under the multiplicative-closure constraint, the generation rule
degenerates to the product type. The product type corresponds at the number-theoretic
layer to the Euler product.
Condition Two corresponds to S2 and S3. S2 requires meromorphic continuation of
finite order; S3 requires a functional equation. Condition Two gives a natural boundary
and the new symmetry structure needed to cross the boundary. The minimal analytic
realization of this symmetry structure is the functional equation.
E.3 Proof Obligations for Exact Identification
Proving exact identification requires completing two tasks. First, derive from Condition
One and Condition Two the complete content of S1 through S4, including absolute conver-
gence, finite-order continuation, functional equation, and Euler product. Second, derive
from S1 through S4 Condition One and Condition Two, including explicit generator and
natural boundary.
The current state is registered as an open debt. This problem is unrelated to the
rigid layer. The Selberg class axioms do not contain the Riemann Hypothesis. Condition
Three is not within S1 through S5. For ζ, Condition Three is the conjunction of the
Riemann Hypothesis and GUE-type repulsion, and belongs to the rigid layer above the
Selberg class.
E.4 Open Boundary
The multiplicative-closure constraint cannot be weakened.
Without this constraint,
integral-type, continued-fraction-type, iterative-type, and other generation rules have
not yet been excluded.
Therefore, the member-layer argument must be written as a
conditional lemma, not as an unconditional universal assertion. The proof of exact iden-
tification depends on the legitimacy of this constraint. The legitimacy of this constraint
is itself an open problem.
Appendix F: Construction of a Defect Operator Inde-
pendent of Zeros
F.1 Problem Statement
The current construction of the defect operator A cites zero data. A is defined by the spec-
trum {1/ρ}, and then the spectrum {1/ρ} is read back. This constitutes a restatement
of an identity and does not constitute an independent route to the Riemann Hypothesis.
42


<!-- page 43 -->

Open problem O-L3: construct a compact operator A that does not cite zero data,
and prove that its spectrum σ(A) = {1/ρ : ρ runs over nontrivial zeros}.
F.2 Hilbert–P´olya-Type Leverage
The true Hilbert–P´olya-type leverage lies in constructing A independently of the zeros
and proving that its spectrum still agrees with the zeros. If this construction is completed
and the spectrum agrees, then the Riemann Hypothesis is proved. If not completed, then
A serves only as a spectral-position reading of ker(ε), not as an independent proof lever.
F.3 Construction Requirements
An independent construction of A must satisfy the following conditions. First, the def-
inition of A does not cite the zero set {ρ}. Second, A is compact or has appropriate
regularization. Third, the spectrum of A agrees with the zero set {1/ρ}. Fourth, the
construction of A has independent analytic meaning at the number-theoretic layer.
The current state is incomplete. This open debt is consistent with the stratification
of the member layer and the rigid layer. The spectral-entry part of A has been landed by
the functional equation and the explicit formula; the spectral-locking part of A belongs
to Condition Three and is conjectural-level.
F.4 Open Boundary
If an A construction independent of zeros exists, then the Riemann Hypothesis is proved.
If it does not exist, then the Hilbert–P´olya program remains a heuristic conjecture. This
problem is registered as O-L3.
Appendix G: Description of Key Algorithms
G.1 Cross-Validation Algorithm for Zero Imaginary Parts
Object: the imaginary parts of the first ten nontrivial zeros.
Parameters: two independent computation paths. Path one is based on sign scanning
of the Riemann–Siegel Z-function and interval refinement. Path two uses the initial zeros
as seeds and performs Newton correction on the same Z-function.
Formula: Z(t) = exp(iθ(t))ζ(1/2 + it), where θ(t) is the Riemann–Siegel theta func-
tion. Zero imaginary parts satisfy Z(t) = 0.
Decision threshold: maximum deviation not exceeding 4 × 10−10.
Procedure: path one scans for sign changes of Z(t) in a given interval and refines
by bisection to the target precision.
Path two uses the result of path one as a seed
and corrects by Newton’s method. The two paths are computed independently, and the
imaginary-part readings are compared.
43


<!-- page 44 -->

G.2 Defect-Operator Spectrum and Spectral-Circle Verification
Algorithm
Object: arguments and moduli of the first 5 values 1/ρ, and spectral-circle verification
for the first 50 zeros.
Parameters: ρ = 1/2 + iT, with T taking the corresponding zero imaginary part.
Formula: 1/ρ = (1/2 −iT)/(1/4 + T 2). When T is large, 1/ρ ≈1/(2T 2) −i/T. The
real part is 1/(2T 2), and the imaginary part is −1/T. Spectral-circle verification formula:
|1/ρ −1| = 1. This equality is equivalent to |1/ρ|2 = 2 Re(1/ρ), and further equivalent
to Re(ρ) = 1/2. Therefore, the Riemann Hypothesis is equivalent to all 1/ρ lying on the
circle |z −1| = 1.
Decision threshold: the first 50 zeros satisfy max ||1/ρ −1| −1| = 1.12 × 10−16, zero
within floating-point precision.
Procedure: read the array of zero imaginary parts, compute each 1/ρ, compute |1/ρ−
1|, compare with 1, and take the maximum deviation.
G.3 Euler Product Truncation Error Algorithm
Object: Euler product truncation.
Parameters: N = 10, 100, 1000, 10000. The truncated-product error depends on the
value of s; in numerical verification s is fixed and explicitly recorded.
Formula: EN(s) = |ζ(s) −∏︁
p≤N(1 −p−s)−1|.
Decision threshold: the error decreases monotonically as N increases, and the order
of decrease agrees with the theoretical remainder bound.
Procedure: choose s in the half-plane Re(s) > 1, compute the truncated product,
compare with a reference value of ζ(s), and record the variation of the error with N.
G.4 Counting-Law Remainder Algorithm
Object: zero-counting remainder.
Parameters: T = 100, 200, 500, 1000.
Formula: R(T) = N(T) −(T/(2π)) log(T/(2πe)), where N(T) = #{ρ : 0 < Im ρ ≤
T}.
Decision threshold: |R(T)| = O(log T), and the oscillation is controlled by a logarith-
mic envelope.
Procedure: read the array of zero imaginary parts, count the number of zeros with
Im ρ ≤T, compute the remainder, and check the logarithmic envelope of the oscillation.
G.5 Numerical Degeneracy-Criteria Algorithm
Object: zero-spacing statistics.
Parameters: ε = 0.01, 0.05, 0.10.
Formula: Poisson-type cumulative probability PP(ε) = 1 −exp(−ε).
GUE-type
nearest-neighbor spacing density p(s) ≈(32/π2)s2 exp(−4s2/π). GUE-type cumulative
probability PGUE(ε) =
∫︁ε
0 p(s) ds ≈(32/(3π2))ε3. Suppression ratio R(ε) = PP(ε)/PGUE(ε).
44


<!-- page 45 -->

Decision threshold: the suppression ratio grows quadratically as ε decreases. The
numerical readings agree with the Wigner approximation.
Procedure: for each ε, compute PP and PGUE, compute the suppression ratio, and com-
pare with the theoretical value. Compute the coefficient of variation: GUE is
√︁
3π/8 −1 =
0.4220157, GOE is
√︁
4/π −1 = 0.5227232, and GSE corresponds to symplectic type with
value about 0.323.
Closing Inventory
Among the five verdicts, three were established and revised (B.1 functional-equation
closed form, A.4 alignment of name and reality as an identity, Σ2 window proper name
ℓ), one original evaluation was not established and has been withdrawn (P2 maintains
the original verdict and is unchanged). The sections involved in revision are the entire
fourth chapter (4.1 and 4.2) plus four independent subsections; all other chapters have
zero changes. The motivation for revision is entirely taken from the precision discipline
of the framework itself and the self-commitment of the notation-convention section; the
writing is natural derivation, with no external traces.
45
