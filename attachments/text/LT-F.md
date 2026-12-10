

<!-- page 1 -->

The Ladder of Truncation F: Meta-Truncation—The
Non-Self-Bootstrapping of the Rule Ladder and the
Three-Layer Rigid Architecture
Zhou Changzheng, Zhou Ziqing
Email: ziqing-zhou@outlook.com
October 6, 2026
Abstract
Any rule system seems to allow a further question to the next level: the state
space of a Markov chain can vary, the belief structure of Bayesian inference can vary,
and the rules of a rule network can themselves vary—then what about the rules of
rules? This paper proves that an expressively complete fifth level does not exist; the
rule ladder terminates at the rule-network level, and the termination point is the
non-self-bootstrapping boundary of rules. The argument has three layers. The first
layer is the tower-theoretic skeleton: rule hierarchies are encoded as a functor tower,
truncation is defined as the loss of injectivity of structure maps, irreversibility comes
from the standard fact about composition of injective maps, and residual structure
is completely classified by image–kernel decomposition—these two lemmas give a
unified source for the termination of each level of the rule ladder, and all of them
can be verified step by step by a reader with a category-theoretic background. The
second layer is the main theorem: suppose the fifth level exists, that is, the rules
of a rule network become dynamical variables, and the constraints are expressively
complete; then the two constraints of information conservation and computability
are themselves made variable; the variability of constraints requires a background
constraint that guarantees that their changes are trackable, and this background is
supplied by the constraints themselves, forming a self-referential loop; the diago-
nal argument of the Lawvere fixed-point theorem gives a formal contradiction, and
the meta-level halts. The third layer is the structural settlement at the trunca-
tion point: image–kernel decomposition completely classifies the residual, and the
functional reading of its ordered pair (kernel, image) condenses into a three-layer
rigid architecture—the layer of logical constants bears the closure function of the
residual, the layer of epistemic virtues bears the finitude function, and the layer
of value homeostasis bears the conservation function; the necessity range within
which the three-layer function holds is registered in the form of debts (Appendix
F.1, F-7). Four machine checks provide support and qualification: parameter up-
dates commute within fixed structure, structural operations do not commute and
their paths do not reach each other; the lock point of the cognitive economy lock
is three under an explicit benefit–cost model and four under a strict criterion, with
parameter dependence made public; the spectral effect direction of the coalescence
operator is not universal and is metric-dependent, overturning the naive expecta-
tion and being registered. The whole paper distinguishes three knowledge layers:
1


<!-- page 2 -->

theorems, standard facts, and model outputs; the genealogy docking of truncation
is registered in Appendix G.
Keywords:
Truncation; rule hierarchy; self-reference; Lawvere fixed-point theorem;
bare-difference paradox; cognitive economy; rigid architecture.
1
Introduction: Is There a Meta-Rule Above Rules?
The construction of rule systems follows a seemingly recursive freedom: a Markov chain
assumes a fixed state space, but on top of it one can place a chain in which the state space
itself varies; Bayesian inference assumes a fixed belief structure, but on top of it one can
place an inference in which the belief structure itself varies; a rule network assumes fixed
rules, but on top of it one can apparently place a network in which the rules themselves
vary. This paper asks about the endpoint of this “on top of it” sequence: does a fifth
level exist, namely the rules of rules?
The answer is negative, and the reason for the negative answer has a precise form.
The freedom to ask a further question to the next level is real—each of the first four levels
is legitimate; the fifth level is illegitimate—its illegitimacy is not a technical difficulty but
a logical structure: the fifth level requires making variable the constraints that constrain
the constraints themselves, and this is the direct form of a self-reference paradox. This
paper organizes this intuition into a verifiable argument: the tower-theoretic skeleton
gives a unified language for termination and residue; the bare-difference paradox gives
the proof of termination; the three-layer rigid architecture gives the structural settlement
after termination; the cognitive economy lock and the boundary between the parameter
layer and the structural layer provide machine-check support and qualification.
Three disciplines. First, epistemic layering: category-theoretic standard facts, the-
orems of this paper, and model outputs are kept separate.
Second, numerical repro-
ducibility: machine-check protocols and results are listed step by step. Third, a restraint
declaration: the proof of the bare-difference paradox depends on two literature inputs,
the Lawvere fixed-point theorem and G¨odel diagonalization; this paper does not claim a
form beyond their original statements.
The structure of this paper is as follows. Section 2 establishes the encoding of the
rule ladder and the minimal statement of the two constraints. Section 3 gives the tower-
theoretic skeleton, including the truncation criterion, the defect propagation lemma, and
the image–kernel decomposition lemma. Section 4 states and proves the bare-difference
paradox, making explicit its expressive-completeness assumption. Section 5 carries out
the image–kernel settlement at the termination point, obtaining the three-layer rigid
architecture. Section 6 gives the model and arithmetic of the cognitive economy lock.
Section 7 reports four machine-check protocols and results, distinguishing the boundary
between the parameter layer and the structural layer. Section 8 registers open boundaries
and honest declarations. Section 9 gives the conclusion.
2


<!-- page 3 -->

2
Preliminaries: Encoding of the Rule Ladder and
the Two Constraints
2.1
The Object Sequence of the Rule Ladder
The rule ladder is not a rhetoric of infinite questioning, but an object sequence that can
be identified layer by layer. Each layer is characterized jointly by a dynamical system and
its fixed structure, variable structure, and dynamical variables. Fixed structure means
the structure that the dynamics of that layer does not change; variable structure means
the structure that the dynamics of that layer can change; dynamical variables mean the
objects on which the evolution operator of that layer acts directly.
Layer zero: Markov chain.
The state space is fixed, and the transition matrix is
ergodic. The dynamical variable is the state distribution, and the transition operator
acts on it.
Layer one: state-space self-reconstruction chain. The state space itself becomes a dy-
namical variable; the transition operator changes dimension along with structural transi-
tions. This layer retains the transition behavior of a Markov chain, but allows merging,
splitting, and dimension change of the state set.
Layer two: Bayesian inference. Beliefs are updated by conditioning within a fixed
structure. The structure, including the prior family, likelihood family, and parameter
manifold, is fixed at this layer; the dynamical variable is the belief state.
Layer three: belief-structure reconstruction. The geometry of the cognitive manifold
itself is variable, and the update operator is no longer closed within the parameter group.
This layer allows structural operations and parameter updates to coexist, and the two
generally do not commute.
Layer four: rule network. The rules themselves become dynamical variables, and the
coalescence, splitting, and rewiring of the network are operations on rules. This layer is
the highest legitimate layer in the rule ladder at which rules can be talked about, tracked,
and recognized as existing.
Layer five: the rules of rules. If this layer exists, then the two constraints of infor-
mation conservation and computability themselves become dynamical variables, variable,
composable, and perishable. Its existence is not a default legitimate item, but an object
formally excluded later.
3


<!-- page 4 -->

Layer 0: Markov chain
Layer 1: State-space self-reconstruction
Layer 2: Bayesian inference
Layer 3: Belief-structure reconstruction
Layer 4: Rule network
Layer 5: Rules of rules
candidate lift
Excluded by Chapter 4
Legend: arrows are structure maps tn; truncation means loss of injectivity of some tn;
the paper proves that an expressively complete Layer 5 does not exist.
Figure 1: The rule ladder (layers 0 through 5) and the claimed termination at the rule-network
layer.
The relation between layers is described by structure maps. The transition from each
layer to the layer above is not a parameter change, but a structure map. The meaning
of a structure map is: all structures of layer n remain trackable in layer n + 1. If the
structure map of some layer loses injectivity, then the layer is said to undergo truncation;
once truncation occurs, subsequent layers cannot restore injectivity. This proposition is
the standard fact about composition of injective maps, and its formalization is given in
Chapter 3.
2.2
The Minimal Statement of the Two Constraints
The two constraints do not presuppose physical laws. They are the minimal requirements
for “a structure to be talked about, tracked, and recognized as existing.”
Information conservation: no evolution or composite map may send two distinguish-
able states to indistinguishable outputs. Its structural expression is the inequality
S(G′) ≥S(G) −η · C(G),
where G and G′ are the structural states before and after evolution, S is the information
measure, C is the operational complexity, and η is a nonnegative efficiency parameter.
The inequality reads: in the evolution from G to G′, the decrease of the information
measure does not exceed the product of operational complexity and efficiency parameter.
4


<!-- page 5 -->

The value of η belongs to concrete model readings; this chapter retains only the general
form and does not fix η to be zero or positive at the preliminary layer.
Computability: the dynamics of the system must be approximable by a finite descrip-
tion in finitely many steps. Formally, for any given observation precision, there exists a
finite description and a finite-step approximation process such that the approximation
output is indistinguishable from the true dynamics at the observation scale. What this
constraint excludes is: dynamics that require an infinite description to start, or require
infinitely many steps to give any finite-precision reading.
The relation between the two constraints is: information conservation requires that
distinguishability not be arbitrarily erased in evolution; computability requires that the
tracking of this distinguishability itself can be completed within finite resources. The
former gives the condition that structure cannot arbitrarily collapse, and the latter gives
the condition that structure cannot arbitrarily expand.
Together they constitute the
minimal threshold for the legitimacy of each layer of the rule ladder.
Terminology is fixed. In this paper, a system that simultaneously satisfies the above
two minimal constraint statements is called a consistent system.
The quantification
domain of the main theorem in Section 4.2 is delimited by this term: the fifth-layer
hypothesis, the expressive-completeness hypothesis, and the η = 0 reading are additional
structures inside the quantification domain of consistent systems, and do not constitute
an expansion of the quantification domain.
2.3
Encoding Discipline
The discussion of the rule ladder obeys three encoding disciplines.
First, layer numbers only mark positions in the object sequence, not importance or
ontological rank. Layers zero through four are all legitimate objects; layer five is the
object to be decided.
Second, fixed structure and variable structure must be specified layer by layer. If a
layer claims that “rules are variable,” it must simultaneously indicate what is invariant in
that layer; otherwise “variable” loses its contrast and cannot form a trackable evolution.
Third, the variable-ization of constraints must be explicit.
If a layer claims that
information conservation or computability itself becomes a dynamical variable, then it
must give the formal conditions of that variable-ization: how constraint instances act,
how they compose, how they perish, and how trackability is maintained before and after
change. These formal conditions are given in the main theorem hypotheses of Chapter 4.
The above encoding provides the object sequence for the subsequent tower-theoretic
skeleton, the constraint statements for the main theorem, and the settlement objects for
the three-layer rigid architecture. This chapter does not prove that the fifth layer does not
exist, nor does it presuppose that conclusion; the exclusion of the fifth layer is completed
by the formal argument of Chapter 4.
5


<!-- page 6 -->

3
Tower-Theoretic Skeleton:
A Unified Source of
Termination, Irreversibility, and Residue
3.1
Towers and Structure Maps
Let the indexing category be the poset of natural numbers: objects are natural numbers,
and morphisms n →m exist if and only if n ≤m. The value category is denoted C, whose
objects carry the structures of rule systems and whose morphisms are maps preserving
that structure. This paper requires C to have finite limits; the concrete construction is an
encoding choice, and the arguments of 3.2 and 3.3 depend only on the existence of finite
limits, composability of morphisms, and the right-factor property of monomorphisms
under composition. The image–kernel decomposition of 3.4 is stated in the category of
sets; for conditions in a general category, see the boundary remarks of that section.
A tower is a functor T : N →C. At the object level it gives a sequence
X0, X1, X2, . . .
and at the morphism level it gives adjacent structure maps
tn : Xn →Xn+1.
The meaning of a structure map is: all structures of layer n remain trackable in layer
n + 1. In other words, tn is not an arbitrary function, but a map of the kind that makes
the structures of layer n recognizable, composable, and continuable by later operations
in layer n + 1. Layers zero through four of the rule ladder correspond respectively to the
objects X0 through X4 in this sequence; if layer five exists, it corresponds to X5, whose
existence is not presupposed in this chapter.
For any m > n, denote the composite structure map from layer n to layer m by
Tn,m = tm−1 ◦· · · ◦tn : Xn →Xm.
When m = n + 1, Tn,n+1 = tn. The composite structure map describes: after continuous
inter-layer transitions, what remains of the trackability of the structures of layer n in
layer m. The following truncation, propagation, and residue classification all take this
composite structure map as the basic object.
Boundary remark. The choice of the value category C is a modeling decision; this
chapter does not claim that rule systems can only be carried by one concrete category.
As long as C has finite limits, kernels and pullbacks are defined, and the truncation
criterion of 3.2 and defect propagation of 3.3 can be developed in C; the image–kernel
decomposition of 3.4 is given in the category of sets, and its validity in a general category
requires additional regularity conditions, see the boundary remark of Section 3.4 and the
construction sketch of Appendix B.1. If the categorical language is deleted, the content
of this chapter can be fully reconstructed in the category of sets.
3.2
Truncation Criterion
Let f : X →Y be a morphism in C. The kernel pair of f is the pullback of f along itself:
K
→
X
↓
↓
X
→
Y
6


<!-- page 7 -->

In the category of sets, this pullback can be written explicitly as
Ker(f) = {(x, x′) ∈X × X | f(x) = f(x′)}.
It records which pairs of elements of X are identified as the same output under f. The
diagonal subobject is denoted
∆X = {(x, x) | x ∈X}.
In a category with finite limits, f is a monomorphism if and only if the kernel pair equals
the diagonal. More precisely, f is monic if and only if the projection from the kernel pair
to X is an isomorphism, or equivalently, the diagonal inclusion map ∆X →Ker(f) is an
isomorphism. In the category of sets, this equivalence reads directly: f is injective if and
only if there do not exist x̸ = x′ with f(x) = f(x′).
Definition: a tower truncates at layer n if and only if the adjacent structure map
tn : Xn →Xn+1 is not a monomorphism, that is, the kernel pair of tn is non-diagonal.
Its set-theoretic semantics is: there exist two distinguishable structures x, x′ ∈Xn of
layer n, x̸ = x′, such that tn(x) = tn(x′). That is, two structures that were originally
distinguishable in layer n are identified as the same in layer n + 1.
Truncation is a property of adjacent structure maps, not a property of Xn or Xn+1
alone. A tower can remain injective for several layers and first lose injectivity at some
layer; once lost, the composite trackability of subsequent layers is constrained by the
propagation lemma of 3.3.
Boundary remark. In a general category, “distinguishable” should be understood as
a non-diagonal subobject, not as inequality of elements; in the category of sets the two
agree. When explicit maps are involved later in this chapter, we operate in the category of
sets, so element language may be used. The candidate structure map at the termination
point of the rule ladder at layer four, and its injectivity analysis, are given in Section 5.1.
3.3
Defect Propagation Lemma
Lemma. Let tn : Xn →Xn+1 be non-monic. Then for all m > n, the composite structure
map
Tn,m = tm−1 ◦· · · ◦tn : Xn →Xm
is non-monic.
Proof. Suppose there exists m > n such that Tn,m is monic. Write
Tn,m = g ◦tn,
where g = tm−1◦· · ·◦tn+1 : Xn+1 →Xm. If g◦tn is monic, then its right factor tn is monic.
This is the standard fact about composition of monomorphisms: if h1, h2 : Z →Xn satisfy
tn ◦h1 = tn ◦h2, then the composite g ◦tn ◦h1 = g ◦tn ◦h2, and since g ◦tn is monic,
h1 = h2, so tn is monic. This contradicts that tn is non-monic. Hence for all m > n, Tn,m
is non-monic. QED.
Corollary. Once truncation occurs at some layer, the composite structure map from
that layer to any higher layer cannot restore injectivity. Irreversibility lies in the com-
posite structure map, and does not require every subsequent adjacent map itself to be
non-injective.
7


<!-- page 8 -->

This point requires a clear boundary.
An adjacent map tk (k > n) can itself be
injective; irreversibility says that no matter how injective the subsequent adjacent pieces
are, their composite with the truncated piece remains non-injective. For example, in the
category of sets, take Xn = {a, b}, Xn+1 = {c}, Xn+2 = {d, e}, let tn(a) = tn(b) = c, and
let tn+1(c) = d. Then tn is non-injective, tn+1 is injective, but the composite Tn,n+2 =
tn+1 ◦tn sends both a and b to d, and is still non-injective. This example shows that
the irreversibility of truncation is a property at the composite level, not a monotonicity
property of each adjacent map.
The termination of each layer of the rule ladder therefore shares the same three-line
proof. After a state-space transition changes dimension, distinguishable structures in the
old state space may be merged in the new state space; after belief-structure reconstruc-
tion, distinguishable beliefs in the old manifold may be identified as the same in the
coarse-grained structure; in the rule evolution of a rule network, distinguishable action
patterns of old rules may be identified as the same after coalescence or rewiring. The
common form of the three is: once the kernel pair of the structure map at some layer is
non-diagonal, no subsequent composite structure map can eliminate this non-diagonality.
3.4
Image–Kernel Decomposition Lemma
This section is stated in the category of sets. Let f : X →Y be an arbitrary map. Define
the kernel equivalence relation on X by
Ker(f) = {(x, x′) ∈X × X | f(x) = f(x′)}.
This relation is reflexive, symmetric, and transitive. Take its quotient set X/ Ker(f).
Define the quotient map
π : X →X/ Ker(f),
π(x) = [x].
Define
φ : X/ Ker(f) →Im(f),
φ([x]) = f(x),
where Im(f) = {f(x) | x ∈X}. The map φ is well defined: if [x] = [x′], then (x, x′) ∈
Ker(f), so f(x) = f(x′). It is surjective: for any y ∈Im(f) there is x ∈X with f(x) = y,
so φ([x]) = y. It is injective: if φ([x]) = φ([x′]), then f(x) = f(x′), so (x, x′) ∈Ker(f),
hence [x] = [x′]. Therefore φ is a bijection. The inclusion map
ι : Im(f) →Y,
ι(y) = y
is injective. Thus f decomposes as
f = ι ◦φ ◦π,
that is, as the composite of a surjection π, a bijection φ, and an injection ι.
This decomposition is unique up to isomorphism. The kernel relation Ker(f) is com-
pletely determined by f; the image set Im(f) is completely determined by f; the bijection
φ from the quotient to the image is completely determined by f. Therefore the map f is
completely determined up to isomorphism by the ordered pair
(Ker(f), Im(f)).
8


<!-- page 9 -->

Here “kernel” may be viewed as a subset of X × X, or as an equivalence relation on X;
“image” is a subset of Y . The two record respectively where f identifies distinguishable
things as the same, and which outputs f retains.
For the truncation point, this decomposition gives a complete classification of the
residue. The residue at the truncation point is not an arbitrary leftover, but the complete
invariant of “extension failure”: the kernel precisely records where the structure map
identifies what as one; the image precisely records what remains retained after truncation
and can still be tracked by subsequent structure action. In other words, the residue is
completely characterized by the ordered pair (kernel, image), rather than by some single
object or single numerical value.
Boundary remark. The image–kernel decomposition holds as above in the category
of sets. In a general category, the decomposition of image and kernel requires additional
conditions such as regularity, cokernels, or factorization systems; this chapter does not
impose these conditions on the value category C. When concrete residue classification
is involved later, the evaluation map ev : A × A →Y in the category of sets is used,
so the above construction applies. The three-layer rigid architecture of Chapter 5 un-
folds precisely on the functional decomposition of this ordered pair (kernel, image): the
kernel side gives the constraint identification relation, the image side gives the constraint-
type function image set, and the three layers respectively bear the closure, finitude, and
conservation functions of this pair.
4
The Bare-Difference Paradox (Main Theorem)
4.1
Formalization of the Fifth-Layer Hypothesis
Layer four is the rule-network layer. In this layer, rules themselves become dynamical
variables; the coalescence, splitting, and rewiring of the network are operations on rules.
Rules can be talked about, tracked, and recognized as existing. The fifth-layer hypothe-
sis requires one more level: a dynamical system whose state variables are rule networks,
and whose evolution operator acts on objects including the information-conservation con-
straint C and the computability constraint K themselves, making these two constraints
variable, composable, and perishable.
Formalization is as follows. Let A be the state set of the fifth-layer system. Let Y
be the constraint-state set, that is, the values taken by instances of the information-
conservation constraint C and the computability constraint K. The fifth-layer hypothesis
requires that constraint instances themselves are part of the system state, so A simulta-
neously carries two roles: constraint instance and constrained state. This is not a type
confusion, but a feature of the fifth-layer hypothesis: if constraints are to become dy-
namical variables, then constraint instances must enter the state space and be acted on
by the evolution operator together with ordinary states.
The evaluation map is given by the substitution operation:
ev : A × A →Y.
It reads: ev(a, b) means applying constraint instance a to constrained state b. The first
factor is the constraint instance, and the second factor is the constrained state. Fixing
9


<!-- page 10 -->

the first factor gives the constraint-type function with parameter a,
α(a) = ev(a, −) : A →Y.
Thus α gives a map
α : A →Y A,
where Y A is the set of all functions from A to Y . In the category of sets, Y A is the
exponential object in the Cartesian closed structure, and the above currying is a standard
operation.
The strong form of the fifth-layer hypothesis, denoted H5, includes the following: the
information-conservation constraint C and the computability constraint K themselves are
dynamical variables, variable, composable, and perishable. However, “variable, compos-
able, and perishable” does not analytically imply that “every constraint-type function
can be realized by some constraint instance.” If constraint instances cover only a proper
subset of Y A, then the diagonal argument does not start. Therefore, the object excluded
by the main theorem needs expressive completeness as an explicit component.
Expressive-completeness hypothesis, denoted H5’: the currying α : A →Y A of the
evaluation map is weakly point-surjective.
Weak point-surjectivity means: for every
function f : A →Y , there exists a ∈A such that α(a) = f. Equivalently, for all b ∈A,
ev(a, b) = f(b).
H5’ is an explicit formalization choice of the fifth-layer hypothesis, not a logical con-
sequence of H5. Its motivation is: if some action pattern cannot be expressed by any
constraint instance, then that pattern is forbidden by structure outside the system, which
conflicts with the strong requirement that “rules themselves are variable.” But this mo-
tivation is heuristic, not a rigorous proof. Therefore, the precise claim scope of the main
theorem is: there does not exist a consistent system in which the information-conservation
constraint and the computability constraint are themselves dynamical variables, and con-
straint expression is complete. The weakened version of the fifth layer with incomplete
expression is not directly excluded by this theorem.
Boundary conditions are as follows. First, the argument unfolds in the category of
sets; the category of sets is Cartesian closed, and the Lawvere fixed-point theorem ap-
plies. Second, there exist at least two distinguishable constraint states in Y , ensuring the
existence of a constraint-failure self-map without a fixed point; this condition is guaran-
teed by the distinguishability premise. Third, the constraint-failure map is interpreted
by classical semantics, that is, every constraint state has its negation, and the negation
is not equal to the original state.
4.2
The Background-Constraint Argument and the Main The-
orem
The premise for constraint C to become a dynamical variable is: the change of C itself
must be trackable. If the change of C is not trackable, then two distinguishable constraint
states before and after the change are sent to indistinguishable outputs, information
conservation is destroyed at the moment the change occurs, and the “variability” of C
becomes an empty operation.
Here information conservation takes the η = 0 reading. The information-conservation
inequality of Chapter 2 is
S(G′) ≥S(G) −η · Cop(G),
10


<!-- page 11 -->

where Cop is the operational complexity. On constraint states, if η > 0 is allowed, then the
information loss caused by constraint change can be absorbed by the slack term, and the
assertion “untrackable means destroyed” does not directly hold. The reading required
by the main theorem is the minimal reading: constraint states belong to the kernel,
whose weight is infinite, and the slack term does not act on the kernel. The structural
consequences of this reading unfold in the image–kernel settlement at the truncation
point. If η > 0 is allowed, then another model must be built, and the hypotheses of the
main theorem are incomplete.
The distinguishability of the constraint-state set Y is guaranteed by the fifth-layer
hypothesis itself: the information-conservation constraint C and the computability con-
straint K, as two constraint states, must be distinguishable; otherwise “two constraints
are variable-ized” and “one constraint is variable-ized” are indistinguishable. Therefore
|Y | ≥2. Under classical semantics, there exists a constraint-failure map on Y
f : Y →Y,
f(y) = ¬y,
where ¬y is the negation state of y, and ¬y̸ = y. Therefore f has no fixed point: there
is no y ∈Y such that f(y) = y.
Theorem (bare-difference paradox, refined form). There does not exist a consistent
system in which the information-conservation constraint and the computability constraint
are themselves dynamical variables, and constraint expression is complete.
Proof. Suppose such a system exists. Then the currying α : A →Y A of the evaluation
map ev : A×A →Y is weakly point-surjective. Take the constraint-failure map f : Y →
Y . By the above, f has no fixed point.
Define a function g : A →Y by
g(a) = f(ev(a, a)).
By weak point-surjectivity of α, there exists ˆa ∈A such that α(ˆa) = g. Therefore for all
b ∈A, ev(ˆa, b) = g(b). In particular, take b = ˆa, obtaining
ev(ˆa, ˆa) = g(ˆa) = f(ev(ˆa, ˆa)).
Let y = ev(ˆa, ˆa) ∈Y . Then f(y) = y, that is, y is a fixed point of f. This contradicts that
f has no fixed point. Hence the assumption fails: there does not exist a consistent system
making the two constraints themselves dynamical variables and constraint expression
complete. QED.
The core of this proof is the contrapositive form of the Lawvere fixed-point theorem:
if there exists a self-map on Y without a fixed point, then there does not exist a weakly
point-surjective map A →Y A. G¨odel diagonalization is a concrete embodiment of this
construction in the syntactic category; Tarski’s undefinability theorem corresponds to
taking Y to be the truth-value object and f to be truth-value negation. The incremental
contribution of this paper is to organize the strong form of the fifth-layer hypothesis
as the existence of a weakly point-surjective map, and to explicitly separate out the
expressive-completeness hypothesis H5’.
Type remark. A simultaneously carries the two roles of constraint instance and con-
strained state. The type signature A×A →Y of the evaluation map ev is given precisely
by this dual role: the first A is the constraint instance, and the second A is the con-
strained state. The currying α fixes the first factor, so α : A →Y A. The diagonalization
11


<!-- page 12 -->

step takes ev(a, a), simultaneously using the same element as constraint instance and
constrained state; this is the precise form of the self-referential structure.
The computability constraint K does not directly participate in the diagonalization
step in this proof. It restricts the description of the fifth-layer system to be finitely ap-
proximable; if infinite descriptions were allowed, weak point-surjectivity could be realized
by external enumeration, and the main theorem would not apply. Therefore, the role of
the computability constraint is to restrict the interpretation framework, not to provide
an additional diagonal contradiction.
4.3
Readings and Boundaries of the Theorem
The bare-difference paradox is not a prohibition against “talking about rules.” Layer four
legitimately talks about rules. What it forbids is the specific structure in which “con-
straints are variables of the constraints themselves,” and it requires that this structure
simultaneously satisfy expressive completeness.
The rule ladder terminates at the rule-network layer. The reason for termination is
the conservation requirement of constraints: a constraint must stand outside the change it
constrains; the fifth layer requires the constraint to stand inside. Difference precedes rules,
and rules cannot in turn produce difference. This is the meaning of “bare difference.”
The residue at the termination point is classified by image–kernel decomposition. The
object to which this analysis attaches is the evaluation map ev, not the tower map t4;
because the fifth-layer object does not exist, t4 cannot be discussed. The kernel of the
evaluation map ev records which constraint instances are identified as the same in action,
and the image records which constraint-type actions are retained.
The image–kernel
analysis at the truncation point takes this ordered pair as the complete invariant.
Quantification-domain review.
“Consistent system” was defined in Section 2.2: a
system that simultaneously satisfies the two minimal statements of the information-
conservation inequality and the computability requirement. The main theorem excludes,
within this quantification domain, the additional structure “the two constraints them-
selves become dynamical variables and constraint expression is complete”; this exclusion
neither expands nor shrinks the quantification domain itself.
Boundaries and limitations are as follows.
First, the proof depends on two literature inputs, the Lawvere fixed-point theorem and
G¨odel diagonalization. This paper does not claim a form beyond their original statements.
Second, expressive completeness H5’ is an explicit hypothesis, not analytically derived
from the phrase “variable, composable, and perishable.” The weakened version, namely
the fifth layer with incomplete expression, is not directly excluded by this theorem.
Third, classical negation without a fixed point requires |Y | ≥2 and the existence of
a negation-type self-map on Y without a fixed point. If the constraint-state set has no
such structure, the contradiction does not start.
Fourth, information conservation takes the η = 0 reading. If η > 0 is allowed, then
constraint change can be absorbed by the slack term, “untrackable means destroyed”
does not directly hold, and another model must be built.
Fifth, the argument unfolds in the category of sets. In a general category, image–kernel
decomposition and exponential objects require additional conditions; the main theorem
of this paper is used only under the conditions of the category of sets and Cartesian closed
categories.
12


<!-- page 13 -->

Sixth, the computability constraint restricts the finite-description framework and does
not directly appear in the diagonalization step. If the finite-description requirement is
removed, the strong form of the fifth-layer hypothesis might evade weak point-surjectivity
by infinite external enumeration, and the main theorem would not apply.
Within these boundaries, the main theorem gives a definite conclusion: an expres-
sively complete fifth layer does not exist. The rule ladder terminates at the rule-network
layer, and the structure at termination is settled in the next chapter by image–kernel
decomposition into a three-layer rigid architecture.
The classification object at the termination point cannot be the tower map t4, but
should be the evaluation map actually constructed in the proof-by-contradiction frame-
work of the fifth-layer hypothesis and its currying; after image–kernel decomposition is
attached to this map, Chapters 3, 4, and 5 form a closed loop. The following is Chapter
5.
5
Three-Layer Rigid Architecture:
Structural Set-
tlement at the Truncation Point
5.1
Reconstruction of the Termination Map and Image–Kernel
Settlement
The termination of the rule ladder occurs at the transition from layer four to layer five.
The fifth-layer object does not exist, so the tower map t4 : X4 →X5 has no target
object and cannot serve as the direct attachment object of the classification lemma. If
one directly claims to apply image–kernel decomposition to t4, the classification object is
suspended. The classification at the termination point must attach to the map actually
constructed in the proof-by-contradiction framework of the fifth-layer hypothesis.
In excluding the fifth layer, the main theorem constructed the evaluation map ev :
A×A →Y . The first factor is the constraint instance, the second factor is the constrained
state, and Y is the constraint-state set. Fixing the first factor gives the currying α :
A →Y A, α(a) = ev(a, −). The strong form of the fifth-layer hypothesis requires α to
be weakly point-surjective: every constraint-type function f : A →Y can be realized
by some constraint instance. The main theorem proves that this requirement leads to
a contradiction with a fixed-point-free self-map, so an expressively complete fifth layer
does not exist.
The structural reading of the termination event is given jointly by two sides. Kernel
side: the kernel Ker(α) of α is an equivalence relation on A, given by ordered pairs
(a, a′) satisfying ev(a, −) = ev(a′, −). It records which constraint instances are identified
as the same in action.
Image side: the image Im(α) of α is a subset of Y A, given
by {ev(a, −) | a ∈A}. It records which constraint-type functions can be realized by
constraint instances. The direct output of the main theorem is that Im(α) cannot equal
Y A, that is, weak point-surjectivity fails; this is the proper-subset structure on the image
side. The loss of injectivity on the kernel side and the loss of surjectivity on the image
side are different properties, and the two need not be equivalent; they meet on the same
evaluation map and jointly support the residue classification at the termination point.
13


<!-- page 14 -->

The image–kernel decomposition lemma applies to α.
In the category of sets, α
uniquely decomposes as a composite of a surjection, a bijection, and an injection: A
maps to A/ Ker(α), there is a unique bijection between A/ Ker(α) and Im(α), and Im(α)
injects into Y A. Therefore α is completely determined up to isomorphism by the ordered
pair (Ker(α), Im(α)). The residue at the termination point is not an arbitrary leftover, but
the complete invariant of this ordered pair: the kernel records where and what constraint
instances identify as one; the image records which constraint-type actions remain retained
after termination and which are unreachable.
The three-layer rigid architecture is the functional decomposition of this ordered pair.
The first layer is logical constants: the constraint core on the kernel side that remains
closed under all legitimate operations. Its weight is infinite, and no dynamics is allowed.
The second layer is epistemic virtues: the feasible upper bound of meta-rule recursion on
the image side. Under all legitimate operations, at most three layers can be unfolded.
The third layer is value homeostasis: the conservation anchor of the image-side reading.
The information-conservation inequality does not enter the residue as a component of
the ordered pair—the residue is already completely classified by the ordered pair (kernel,
image), and no third residue component exists outside the pair—but it remains present as
a reading scale: for any trackable reading on the image side of the residue, its information
measure must not be lower than the lower bound given by the inequality. The three layers
are not an externally added organizing principle, but the functional decomposition of the
ordered pair (kernel, image) for the specific event of rule-ladder termination; the closure,
finitude, and conservation of the three layers are given here in the form of a portrait, and
the explicit definition of “legitimate operations” and the necessity range within which the
three-layer functions hold are not asserted in this chapter, but are uniformly registered as
debt F-7 in Appendix F. The portrait of 5.1 and the interpretation of 5.2 are consistent
under this qualification.
A (constraint instances)
Y A (constraint-type functions)
α
Ker(α) (identifications)
Im(α) (reachable actions)
Layer 1: Logical constants (closure)
Layer 2: Epistemic virtues (finitude)
Layer 3: Value homeostasis (conservation)
kernel-side reading
image-side reading
Legend: α is the currying of ev : A×A →Y , and the residue is classified by (Ker(α), Im(α)).
The three boxes on the right are the functional portrait used in Chapter 5.
Figure 2: From image–kernel settlement to the three-layer rigid architecture.
5.2
Functional Characterization of the Three Layers
The three-layer architecture is the functional interpretation of the ordered pair (kernel,
image). The three words closure, finitude, and conservation are not a compression of
additional hypotheses, but names for the structural roles of the two sides of this ordered
14


<!-- page 15 -->

pair in the truncation event. The characterization of this section belongs to the functional-
interpretation layer, not to a theorem; the necessity argument for each function is beyond
the scope of this paper and is registered as debt F-7 in Appendix F.1. The three-layer
portrait given in 5.1 and the interpretation of this section are two presentations of the
same functional decomposition: the portrait gives structural roles, and the interpretation
gives evidential levels; both share the necessity debt F-7.
The first layer, closure. The layer of logical constants is the functional reading of
the immutable core on the kernel side. If this core is no longer closed under subsequent
maps, then new distinguishable constraint states will be identified as the same, the ker-
nel relation will be expanded, and the distinguishability in the information-conservation
inequality will be destroyed. Closure is read here as: for the kernel side to maintain its
role as a complete classifier, its immutable core is a structural premise, not a conclusion
derived from the uniqueness theorem of image–kernel decomposition—the uniqueness
theorem only asserts that the map is determined up to isomorphism by the ordered pair
(kernel, image), and does not imply the closure of any core under operations.
The second layer, finitude. The layer of epistemic virtues is the functional reading of
the finite-depth part on the image side. The image Im(α) is the set of reachable constraint-
type functions; if this set requires infinite-depth meta-rule recursion to be tracked, then
under the finite-description hypothesis it is not computable, and the tension with the
computability constraint cannot be resolved. Finitude is read here as: for the image side
to remain trackable within the finite-description framework, finite depth is a structural
premise.
The third layer, conservation. The layer of value homeostasis is the functional read-
ing of the conservation anchor on the image side.
According to the portrait of 5.1,
the information-conservation inequality is not a component of the ordered pair (kernel,
image)—the residue is completely classified by the pair, and the inequality is present
as a reading scale, not as a residue component. Its function is to give the lower bound
that every trackable reading on the image side must satisfy; “conservation” is read here
as the continued presence of the scale itself, not as the invariance of some residue com-
ponent under a family of operations.
This paper does not claim to have proved the
continued presence of this scale under all legitimate operations: the uniqueness theorem
of image–kernel decomposition does not concern validity under a family of operations,
and operational concepts such as “legitimate operations” are not explicitly defined in this
paper. The validity range of the conservation anchor is registered as debt F-7; its restart
condition is to give an explicit definition of legitimate operations and prove the contin-
ued presence of this scale under that family of operations, or to give a counterexample
to contract its reading.
The three layers respectively bear the closure, finitude, and conservation functions
of the residue: closure corresponds to the role of the immutable core on the kernel side,
finitude corresponds to the role of the trackable upper bound on the image side, and
conservation corresponds to the role of the reading scale on the image side. Together they
constitute the functional portrait of the rigid architecture at the truncation point: the
layer of logical constants does not allow dynamics, the layer of epistemic virtues limits the
depth of dynamics, and the layer of value homeostasis anchors the conservation reading.
This portrait is the output of structural settlement, not its premise.
15


<!-- page 16 -->

5.3
Unified Status and Boundaries
The three-layer architecture shares the same status as the symmetry residue at algebraic
termination, the capacity residue at descriptive termination, and the truth-predicate
residue at logical termination. They are all complete invariants of the ordered pair (kernel,
image) at their respective tower truncation points. This paper does not claim that these
residues are isomorphic to one another; unity lies at the level of obstruction events, not
at the level of residue content. The genealogy docking of truncation events across the
series is registered in Appendix G.
Boundaries are as follows. First, the classification object at the termination point is
the currying α of the evaluation map, not the tower map t4; because the fifth-layer object
does not exist, t4 is undefined. Second, what the main theorem directly gives is the failure
of weak point-surjectivity on the image side, namely that Im(α) is a proper subset of Y A;
the loss of injectivity on the kernel side is an independent property and is not directly
derived from this. Third, the functional readings of closure, finitude, and conservation
in the three-layer architecture depend on the minimal statements of the two constraints
of information conservation and computability, and on the expressive-completeness hy-
pothesis within the proof-by-contradiction framework of the fifth-layer hypothesis; if the
expressive-completeness hypothesis is removed, the proper-subset structure on the image
side may change, and the corresponding readings of the three-layer architecture must be
recalibrated. Fourth, image–kernel decomposition holds as above in the category of sets;
in a general category it requires additional regularity conditions, and the main theorem
and settlement of this paper are used only under the conditions of the category of sets
and Cartesian closed categories. Fifth, the necessity argument for the three-layer func-
tions is beyond the scope of this paper and is registered as debt F-7; it must not be cited
backward from the readings of this section as already proved content.
Within these boundaries, the residue at the termination point is completely classified
by image–kernel decomposition, and the three-layer rigid architecture is the functional
decomposition of this classification. The rule ladder terminates at the rule-network layer,
and the structure at termination is jointly calibrated by the functional portrait of the
three layers: closure, finitude, and conservation.
6
The Cognitive Economy Lock
6.1
Model Framework and Assumptions
The problem handled by the cognitive economy lock is: at what depth meta-level recur-
sion stops. This problem is not decided at the structural layer, but at the operational
layer. The structural layer answers “how the residue is classified” by the three-layer rigid
architecture; the operational layer answers “where recursion halts” by a benefit–cost
model. The two are not two ways of saying the same argument, but two bookkeeping
methods for the same truncation event.
The model assumptions are as follows.
Let the recursion depth be K, with K a
nonnegative integer.
K = 0 means no meta-level recursion is unfolded.
The benefit
16


<!-- page 17 -->

function takes a saturating form:
B(K) = B0(1 −rK),
where B0 > 0 is the benefit upper bound, and 0 < r < 1 is the benefit decay rate. The
cost function takes a linear form:
C(K) = C0 + cK,
where C0 ≥0 is the fixed cost, and c > 0 is the unit recursion cost. The lock criterion
compares marginal benefit with marginal cost, not total benefit with total cost. The
marginal benefit is
∆B(K) = B(K) −B(K −1) = B0rK−1(1 −r),
and the marginal cost is
∆C(K) = C(K) −C(K −1) = c.
The fixed cost C0 does not affect marginal cost, and therefore does not affect the lock
depth. This property follows directly from the model form and requires no additional
assumption.
Lock criterion one, the “not exceeding” criterion: recursion terminates at the first
depth K satisfying ∆B(K) ≤∆C(K). Lock criterion two, the “strict” criterion: recur-
sion terminates at the first depth K satisfying ∆B(K) < ∆C(K). If ∆B(K) = ∆C(K)
holds exactly at some depth, then criterion one terminates at that depth, while criterion
two continues to the next layer. The difference between the two criteria appears only at
positions where the marginal difference is exactly zero.
The above model is an explicit choice, not a universal constant. The model bears
only one structural conclusion: under the conditions B0 > 0, 0 < r < 1, c > 0, the finite
lock point is given by marginal analysis. The concrete numerical value of the lock point
depends on the parameters B0, r, c, and the choice of criterion.
6.2
Marginal Analysis and the Lock Point
Take B0 = 8, r = 1/2, c = 1. The marginal benefit sequence is as follows.
K = 1: ∆B(1) = B(1) −B(0) = 4 −0 = 4.0000.
K = 2: ∆B(2) = B(2) −B(1) = 6 −4 = 2.0000.
K = 3: ∆B(3) = B(3) −B(2) = 7 −6 = 1.0000.
K = 4: ∆B(4) = B(4) −B(3) = 7.5 −7 = 0.5000.
K = 5: ∆B(5) = B(5) −B(4) = 7.75 −7.5 = 0.2500.
K = 6: ∆B(6) = 0.1250.
The marginal cost is always 1.0000. The marginal differences ∆B(K) −∆C(K) are
3.0000, 1.0000, 0.0000, −0.5000, −0.7500, −0.8750, respectively.
At K = 3, marginal benefit equals marginal cost, and the marginal difference is
exactly zero. By criterion one, K = 3 is the first depth satisfying “not exceeding,” and
the lock point is three. By criterion two, K = 4 is the first depth satisfying “strictly
less,” and the lock point is four.
This numerical value is a model output. The benefit decay rate r and unit cost c
change the position of the lock point. Parameter sensitivity can be verified by enumerating
17


<!-- page 18 -->

a parameter grid. Take B0 ∈{4, 8, 16}, r ∈{1/2, 2/3, 3/4}, c ∈{0.5, 1, 2}, and for each
parameter combination compute the marginal benefit sequence and marginal cost, taking
the first K satisfying the criterion. This grid has twenty-seven parameter combinations.
Under all combinations the lock point is finite and explicitly given by marginal analysis.
The lock point position moves between 1 and 9 with the parameters. Criterion one and
criterion two agree or differ by one layer in most positions, and differ substantially only
where the marginal difference is exactly zero.
The structural proof of finiteness does not depend on concrete parameters. From
∆B(K) = B0rK−1(1 −r), since 0 < r < 1, rK−1 monotonically decreases to zero as K
increases, and ∆B(K) monotonically decreases to zero. Since c > 0, there exists a finite
K such that ∆B(K) < c. Therefore the lock point under the strict criterion is finite.
The lock point under the not-exceeding criterion is no later than the strict-criterion lock
point, hence is also finite. This conclusion is a rigorous proof, not a model output. The
concrete numerical value of the lock point is a model output.
The algorithm is described as follows, for verifying parameter sensitivity. Input: B0,
r, c, criterion type. Step one, initialize K = 1, compute ∆B(1) = B0(1 −r). Step two,
compare ∆B(K) with c. If the criterion is “not exceeding,” check ∆B(K) ≤c; if the
criterion is “strict,” check ∆B(K) < c. Step three, if satisfied, output K as the lock point;
if not, set K ←K + 1, update the marginal benefit by ∆B(K) = B0rK−1(1 −r), and
return to step two. Step four, set a maximum iteration depth as a safety upper bound, but
by monotone convergence this upper bound is used only for numerical implementation
and does not participate in the structural conclusion. The algorithm does not require an
external data source and belongs to parameterized simulation.
6.3
Docking with the Three-Layer Architecture and Boundaries
The three-layer rigid architecture classifies the residue at the truncation point from the
structural side: the layer of logical constants is closed, the layer of epistemic virtues
is finite, and the layer of value homeostasis is conservative. The cognitive economy lock
decides halting from the operational side: recursion stops when marginal benefit no longer
exceeds marginal cost. The two touch on finiteness. The layer of epistemic virtues gives
the feasible upper bound of meta-rule recursion; the cognitive economy lock gives lock
depth three under criterion one. The two meet at depth three.
This meeting itself is an empirical observation, not a theorem. Its necessity argument
is beyond the scope of this chapter.
The meaning of the meeting is limited to: the
finiteness upper bound on the structural side and the criterion-one lock point on the
operational side appear at the same depth; the strict criterion gives depth four, showing
that the boundary is sensitive to the choice of criterion, but does not change the finiteness
conclusion. Criterion two has one more layer than criterion one only because the position
where the marginal difference is exactly zero is classified as continuing recursion. The
finiteness of the three-layer architecture is not invalidated by this one-layer difference.
Boundaries are as follows. First, the benefit function and cost function are explicit
model choices. If the benefit decay form changes, or the cost is nonlinear, the lock point
position will change; the structural conclusion “the finite lock point is given by marginal
analysis” still needs re-verification. Second, the lock point numerical value is not a uni-
versal constant and cannot be cited apart from the parameters B0, r, c, and the criterion
type. Third, the cognitive economy lock is a model-level argument, does not participate
18


<!-- page 19 -->

in the proof of the main theorem, and does not replace the classification of the residue by
image–kernel decomposition. Fourth, the meeting with the three-layer architecture is a
registered empirical observation, not a necessity theorem; its restart condition is to give
an independent characterization of recursion depth, so that the meeting can be upgraded
from observation to structural conclusion.
Within these boundaries, the cognitive economy lock provides a halting criterion on
the operational side: under the given benefit–cost model, the recursion depth is finite, and
the lock point is explicitly given by marginal analysis. This conclusion is complementary
to the three-layer rigid architecture on the structural side, and together they describe the
finiteness and conservation at the truncation point.
7
The Boundary Between the Parameter Layer and
the Structural Layer: Machine Checks
The four machine checks in this chapter are all parameterized simulations and explicit
arithmetic, and do not depend on external data sets. Each machine check gives purpose,
protocol, computation steps, results, and readings. All matrices, observations, update
formulas, and coarse-graining rules in the protocols are fully written out; any standard
numerical environment executing them should obtain the same results. The conclusions
of the machine checks fall into three classes: rigorous arithmetic conclusions, protocol-
dependent model outputs, and empirical registrations. The three are marked separately
below.
7.1
Closed Commutativity of Parameter Updates
Purpose: to decide whether the parameter layer is closed and commutative within fixed
structure.
Protocol: one-dimensional Gaussian model. Prior mean µ0 = 0, prior variance v0 = 4,
prior precision τ0 = 1/v0 = 0.25. Two scalar observations y1 = 1.5, y2 = 3.0, both with
observation noise variance 1, and observation precision τobs = 1. The conjugate update
formula is: posterior precision equals prior precision plus the sum of observation preci-
sions; posterior mean equals the sum of prior information and observation information
divided by posterior precision.
Order one: first update y1, then update y2.
After the first update, precision τ1 = τ0 + τobs = 0.25 + 1 = 1.25.
After the first update, mean µ1 = (τ0µ0 + τobsy1)/τ1 = (0 + 1.5)/1.25 = 1.2.
After the second update, precision τ2 = τ1 + τobs = 1.25 + 1 = 2.25.
After the second update, mean µ2 = (τ1µ1 + τobsy2)/τ2 = (1.25 × 1.2 + 3.0)/2.25 =
(1.5 + 3.0)/2.25 = 2.0.
Posterior variance v2 = 1/τ2 = 1/2.25 = 0.444444.
Order two: first update y2, then update y1.
After the first update, precision τ ′
1 = 0.25 + 1 = 1.25.
After the first update, mean µ′
1 = (0 + 3.0)/1.25 = 2.4.
After the second update, precision τ ′
2 = 1.25 + 1 = 2.25.
19


<!-- page 20 -->

After the second update, mean µ′
2 = (1.25 × 2.4 + 1.5)/2.25 = (3.0 + 1.5)/2.25 = 2.0.
Posterior variance v′
2 = 1/2.25 = 0.444444.
Result: the posteriors of the two orders are both mean 2.000000 and variance 0.444444.
The numerical difference is at machine precision, about 4.44 × 10−16.
Reading: parameter updates are closed and commutative within fixed structure. This
conclusion is a standard fact under conjugate structure; the machine check only provides
numerical confirmation. The commutativity of the parameter layer presupposes fixed
structure; once structural operations intervene, commutativity is no longer preserved, see
7.2.
7.2
Non-Commutativity of Structural Operations
Purpose: to decide whether parameter updates and structural operations commute, and
to locate the arithmetic boundary between the parameter layer and the structural layer.
Protocol: add a structural action S to the Gaussian model of 7.1. The structural
action is defined as integer-grid coarse graining: for a belief state (mean m, variance v),
S(m, v) = (⌊m⌋, ⌊v⌋), where ⌊·⌋is the floor function; for an observation y, S(y) = ⌊y⌋.
Compare two orders. Order A: complete two parameter updates first, then apply S to the
final state. Order B: first apply S to the two observations, then complete two parameter
updates, and finally apply S to the final state, so that the result remains representable
on the integer grid.
First compute order A. By 7.1, after updating we obtain the posterior (2.000000, 0.444444).
Apply S:
⌊2.000000⌋= 2,
⌊0.444444⌋= 0.
Order A final state is (2, 0).
Now compute order B. First round the observations:
S(1.5) = ⌊1.5⌋= 1,
S(3.0) = ⌊3.0⌋= 3.
Perform two conjugate updates with observations 1 and 3. The prior precision is still
0.25, and the observation precision is still 1.
Posterior precision τ = 0.25 + 1 + 1 = 2.25.
Posterior mean µ = (0 + 1 + 3)/2.25 = 4/2.25 = 1.777778.
Posterior variance v = 1/2.25 = 0.444444.
Apply S to the final state:
⌊1.777778⌋= 1,
⌊0.444444⌋= 0.
Order B final state is (1, 0).
Result: order A gives (2, 0), order B gives (1, 0). The two final states do not reach
each other. Structural operations and parameter updates do not commute.
Reading: this non-commutativity is not numerical error, but an arithmetic difference
at the protocol level. Parameter updates are closed and commutative within fixed struc-
ture; structural operations change the representation grid into which information falls,
and therefore are not closed under the parameter group. This boundary corresponds to
the arithmetic boundary between the Bayesian layer and the rule-network layer. The
conclusion “structural operations and parameter updates do not commute” holds strictly
under the explicit coarse-graining protocol. The final-state numerical values depend on
20


<!-- page 21 -->

the defined coarse-graining protocol; changing the rounding rule or the observation batch-
ing order will change the concrete numerical values, but the non-commutative structural
conclusion remains unchanged.
Boundary: the choice of structural action S is a model decision, not a universal
constant. This machine check only pins down “there exists an explicit protocol making
parameter updates and structural operations non-commute”; it does not claim that all
structural operations are non-commutative, nor that all coarse-graining protocols give
the same final state.
7.3
No Interpolation in Structural Transitions
Purpose: to decide whether a change in state-space dimension is accompanied by a dis-
crete jump in the spectrum, thereby excluding a continuous interpolation path within a
fixed state space.
Protocol one: four-state microscopic example. The state set is {0, 1, 2, 3}, with path-
graph adjacency. The transition matrix P4 is:
Row 0: 0.5, 0.5, 0, 0
Row 1: 0.5, 0.25, 0.25, 0
Row 2: 0, 0.25, 0.5, 0.25
Row 3: 0, 0, 0.25, 0.75
Verification: each row sums to 1. The matrix is symmetric, and the stationary dis-
tribution is uniform. Computation steps: perform eigenvalue decomposition of P4; sort
eigenvalues by modulus; take the difference between the second-largest eigenvalue in
modulus and the largest eigenvalue as the spectral gap.
Result: the eigenvalues of P4 are approximately
1.000000, 0.835731, 0.367671, −0.203402.
Spectral gap = 1.000000 −0.835731 = 0.164269.
Protocol two: six-state reconstruction example. The state set is {0, 1, 2, 3, 4, 5}. The
original four-state block is lazified by 0.8P4 + 0.2I: off-diagonal entries take the corre-
sponding entries of 0.8P4; the 0.2 self-loop weight on the diagonal is kept in place at states
0, 1, 2, and at state 3 is redirected to the newly added state 5 to achieve reconnection,
with state 3’s self-loop retaining 0.8 × 0.75 = 0.6. The newly added states 4 and 5 are
interconnected and reconnect to state 3. The explicit transition matrix P6 is:
Row 0: 0.6, 0.4, 0, 0, 0, 0
Row 1: 0.4, 0.4, 0.2, 0, 0, 0
Row 2: 0, 0.2, 0.6, 0.2, 0, 0
Row 3: 0, 0, 0.2, 0.6, 0, 0.2
Row 4: 0, 0, 0, 0.25, 0.25, 0.5
Row 5: 0, 0, 0, 0.25, 0.5, 0.25
Verification: each row sums to 1. The chain is irreducible. Computation steps are the
same as protocol one.
Result: the eigenvalues of P6 are approximately
1.000000, 0.911538, 0.654394, 0.349536, 0.034532, −0.250000.
Spectral gap = 1.000000 −0.911538 = 0.088462.
21


<!-- page 22 -->

Reading: after the state space is reconstructed from four states to six states, the di-
mension and the spectrum change simultaneously. The four-state spectral gap is 0.164269,
and the six-state spectral gap is 0.088462. There is no interpolation path within a fixed
state space: one cannot obtain the spectrum of the six-state chain by continuously chang-
ing the parameters of the four-state chain, because the dimension of the state space itself
has changed. Structural transition is a discrete event, not a parameter flow.
Boundary: the transition matrices of both examples are explicitly constructed, with
row sums equal to one, avoiding specification ambiguity from non-stochastic matrices.
The spectral gap values depend on the concrete transition matrices; the conclusion “di-
mension change is accompanied by spectral change, and there is no interpolation path
within a fixed state space” holds under the discrete transition given by the protocol. This
conclusion does not claim that all dimension changes shrink or enlarge the spectral gap;
the direction depends on the concrete construction.
7.4
Spectral Effect of the Coalescence Operator
Purpose: to decide whether the direction of the spectral effect of the coalescence operator
is universal, and to register qualifications on the naive expectation.
Protocol one: microscopic example. The state set is {0, 1, 2, 3}, with stationary dis-
tribution π = (0.3, 0.4, 0.2, 0.1). The transition matrix P is:
Row 0: 0.6, 0.4, 0, 0
Row 1: 0.3, 0.5, 0.2, 0
Row 2: 0, 0.4, 0.5, 0.1
Row 3: 0, 0, 0.2, 0.8
Verification πP = π:
The 0th component of πP = 0.3×0.6+0.4×0.3+0.2×0+0.1×0 = 0.18+0.12 = 0.30;
The 1st component = 0.3×0.4+0.4×0.5+0.2×0.4+0.1×0 = 0.12+0.20+0.08 = 0.40;
The 2nd component = 0.3×0+0.4×0.2+0.2×0.5+0.1×0.2 = 0+0.08+0.10+0.02 =
0.20;
The 3rd component = 0.3 × 0 + 0.4 × 0 + 0.2 × 0.1 + 0.1 × 0.8 = 0.02 + 0.08 = 0.10.
Verification passes. Each row sums to 1. The chain is reversible.
The spectral gap is taken as the eigenvalue spacing of the symmetrized operator
DPD−1, where D is the square root of the diagonal matrix of π, that is,
D = diag(
√
0.3,
√
0.4,
√
0.2,
√
0.1). Since the chain is reversible, DPD−1 is symmetric.
Computation steps: construct DPD−1; perform eigenvalue decomposition; sort by mod-
ulus; take the difference between the second-largest eigenvalue in modulus and the largest
eigenvalue as the spectral gap.
Result: the eigenvalues of the microscopic symmetrized operator are approximately
1.000000, 0.827492, 0.500000, 0.072508.
Microscopic spectral gap = 1.000000 −0.827492 = 0.172508.
Protocol two: macroscopic coarse graining. Merge states 0 and 1 into macroscopic
state A, and states 2 and 3 into macroscopic state B. Use weight-conserving flux coarse
graining:
ˆP(a, b) =
∑︁
i∈a
∑︁
j∈b πiP[i, j]
π(a)
,
22


<!-- page 23 -->

where π(a) is the stationary weight of macroscopic state a. The macroscopic stationary
weights are
ˆπ(A) = π0 + π1 = 0.3 + 0.4 = 0.7,
ˆπ(B) = π2 + π3 = 0.2 + 0.1 = 0.3.
Compute the macroscopic transition matrix.
ˆP(A, A) = π0(P00 + P01) + π1(P10 + P11)
π(A)
= 0.3(0.6 + 0.4) + 0.4(0.3 + 0.5)
0.7
= 0.30 + 0.32
0.7
= 0.885714.
ˆP(A, B) = 1 −ˆP(A, A) = 0.114286.
ˆP(B, A) = π2(P20 + P21) + π3(P30 + P31)
π(B)
= 0.2(0 + 0.4) + 0.1(0 + 0)
0.3
= 0.08
0.3 = 0.266667.
ˆP(B, B) = 1 −ˆP(B, A) = 0.733333.
The macroscopic transition matrix is:
Row A: 0.885714, 0.114286
Row B: 0.266667, 0.733333
Verification: row sums are all one.
The macroscopic stationary weights are ˆπ =
(0.7, 0.3). Symmetrizing this two-state chain gives eigenvalues approximately 1.000000
and 0.619048. Macroscopic spectral gap = 1.000000 −0.619048 = 0.380952.
Result comparison: the microscopic spectral gap 0.172508 becomes the macroscopic
spectral gap 0.380952. The spectral gap expands by about 120.8%. Equivalently, the
second-largest eigenvalue contracts from 0.827492 to 0.619048, a contraction of about
25.2%.
Reading: under weight-conserving flux coarse graining and the symmetrized metric,
coalescence expands the spectral gap rather than compressing it. The naive expectation
that “coalescence is a spectral-gap compression operator” is overturned.
Coalescence
eliminates fast modes within groups and, under the normalized metric, raises the small-
est positive eigenvalue spacing. The direction and magnitude of the spectral effect are
properties of the metric and the encoding, not universal invariants of the coalescence
operation. This registration also qualifies the framework-level reading of “spectral gap as
information-channel width”: if the spectral gap is used as channel width, the metric and
coarse-graining protocol must be declared simultaneously; otherwise the direction and
magnitude cannot be extrapolated.
Boundary: this machine check gives only one explicit example. This example suffices
to overturn the universal assertion “coalescence necessarily compresses the spectral gap,”
but does not suffice to establish a theorem about “under which metric families coalescence
necessarily expands.” The invariants are dimension reduction and elimination of fast
modes; the direction of spectral-gap change depends on the metric and coarse-graining
rule.
7.5
Boundaries and Risks
First, the arithmetic parts of machine checks one and three are rigorous computations.
Matrix row sums, stationary-distribution verification, conjugate update formulas, and
23


<!-- page 24 -->

coarse-graining formulas are all closed-form operations and can be recomputed step by
step.
Second, the final-state numerical values of machine checks two and four depend on
protocol choices. The rounding rule of structural action S, the observation batching order,
the coarse-graining rule, and the symmetrization metric all change the concrete numerical
values. The conclusions should be limited to the models given by the protocols: structural
operations and parameter updates do not commute; the direction of the spectral effect
of coalescence is non-universal and metric-dependent.
Third, the boundary between the parameter layer and the structural layer is supported
by arithmetic non-commutativity. Parameter updates are closed and commutative within
fixed structure; structural operations change representation or dimension, and therefore
are not closed under the parameter group. This boundary does not depend on external
data sources and belongs to parameterized simulation conclusions.
Fourth, the reading of spectral gap as channel width must be accompanied by a metric
declaration. The result of 7.4 shows that coalescence may either compress or expand the
spectral gap; without declaring the metric and coarse-graining protocol, the direction of
spectral-gap change cannot be decided.
Fifth, all numerical values retain six decimal places.
Eigenvalue decomposition is
performed by standard numerical algorithms; rounding errors in different numerical en-
vironments do not affect the structural conclusions.
8
Open Boundaries and Honest Declarations
This chapter registers the input boundaries, model boundaries, machine-check bound-
aries, semantic boundaries, and literature status of the conclusions of the whole paper.
The purpose of registration is not to weaken the conclusions, but to align strictly the claim
scope of each conclusion with its evidential level. Any use beyond the listed boundaries
requires separate argument. Debt coordinates use F-1 through F-8 in Appendix F as the
authoritative registration.
(1) Input boundaries and claim scope of the theorem. The proof of the bare-difference
paradox depends on two established literature inputs, the Lawvere fixed-point theorem
and G¨odel diagonalization. The new content of this paper is to organize the strong form
of the fifth-layer hypothesis as the existence of weak point-surjectivity of the currying of
the evaluation map, and thereby start diagonalization. This organizing step introduces
an explicit hypothesis, denoted H5’: expressive completeness of constraints. Its precise
meaning is that the currying α : A →Y A of the evaluation map ev : A × A →Y
is weakly point-surjective, that is, every constraint-type function f : A →Y can be
realized by some constraint instance. H5’ is not analytically derived from the phrase
“constraints are variable, composable, and perishable”; if constraint instances cover only
a proper subset of Y A, the diagonalization argument does not start. Therefore, the precise
claim scope of the main theorem is: there does not exist a consistent system in which
the information-conservation constraint and the computability constraint are themselves
dynamical variables, and constraint expression is complete. The weakened version of
the fifth layer with incomplete expression is not directly excluded by the main theorem.
The debt of this weakened version is registered; its restart condition is to establish an
24


<!-- page 25 -->

alternative axiom for the set of constraint-reachable functions, or to give a consistency
model for the weakened hypothesis.
The reading of information conservation is also declared here.
The information-
conservation inequality of Chapter 2
S(G′) ≥S(G) −η · Cop(G)
retains the general η reading. The background-constraint argument of the main theorem
uses the η = 0 reading: constraint states belong to the kernel of infinite weight, and the
slack term does not act on the kernel. This reading is the special case required by the
main theorem, not a replacement for the general inequality. If η > 0 is allowed, then
the information loss caused by constraint change can be absorbed by the slack term,
“untrackable means destroyed” does not directly hold, and the main theorem requires
another model. The structural settlements of Chapters 4 and 5 unfold under this η = 0
reading.
(2) Boundaries of model outputs. The lock-point numerical value of the cognitive
economy lock is the output of the benefit–cost model, depending on the benefit upper
bound B0, benefit decay rate r, unit cost c, and criterion choice. Under the conditions
B0 > 0, 0 < r < 1, c > 0, marginal benefit monotonically decreases to zero, and marginal
cost is positive, so the lock point under the strict criterion is finite; the lock point under
the not-exceeding criterion is no later than the strict-criterion lock point, hence is also
finite. This finiteness is a rigorous proof. The concrete numerical value of the lock point,
for example three under criterion one and four under criterion two, is a model output
and is not claimed to be a universal constant. When the benefit function or cost function
changes form, the lock point position changes accordingly. The meeting of the cognitive
economy lock and the three-layer rigid architecture at depth three is a registered empirical
observation, not a theorem; its necessity argument is beyond the scope of this paper. The
restart condition of the meeting is to give an independent characterization of recursion
depth, so that the empirical observation can be upgraded to a structural conclusion. The
full-stack Lean/Coq formalization of the core lemmas (3.3 defect propagation, 3.4 image–
kernel decomposition, 4.2 main theorem) has not been executed and is registered as debt
F-8 in Appendix F (pending machine check).
(3) Boundaries of machine checks. The arithmetic parts of machine checks one and
three are closed-form computations: matrix row sums, stationary-distribution verifica-
tion, conjugate update formulas, and coarse-graining formulas can all be recomputed
by explicit steps. Machine checks two and four are based on specific implementations,
including the Gaussian conjugate model, integer-grid coarse graining, weight-conserving
flux coarse graining, and the symmetrized metric; their results are registered as evidence
and are not claimed to be universal laws. The counter-expected result of Section 7.4
has been faithfully registered: under weight-conserving flux coarse graining and the sym-
metrized metric, coalescence expands the spectral gap rather than compressing it, which
overturns the universal assertion “coalescence is a spectral-gap compression operator,”
but does not suffice to establish a theorem about “under which metric families coalescence
necessarily expands.” The reading of spectral gap as information-channel width is there-
fore qualified: when using spectral gap as channel width, the metric and coarse-graining
protocol must be declared simultaneously; otherwise the direction and magnitude cannot
be extrapolated. The numerical values in Chapter 7 of the main text have been syn-
chronized with the protocols of Appendix A, and the authoritative version is Appendix
A. If the main-text narrative and the Appendix A protocols differ in numerical value or
25


<!-- page 26 -->

specification, the explicit protocols and recomputed values of Appendix A prevail.
(4) Boundaries of tower-theoretic semantics. The functor-tower encoding of Chapter
3 assumes that the value category has finite limits. Appendix B.1 gives a construction
sketch of the labeled graph category and a finite-limit verification on the equal-weight-
calibration slice; the generalization of equalizers between different recalibration mor-
phisms is registered as an accompanying item of debt F-2 in Appendix F. In the category
of sets, kernels, images, and image–kernel decomposition can all be written explicitly.
If the categorical language is deleted, the argument of the bare-difference paradox can
be fully reconstructed in naive set-theoretic semantics. The classification object at the
termination point is the currying α : A →Y A of the evaluation map, not the tower
map t4 : X4 →X5. The fifth-layer object does not exist, so t4 has no target object and
cannot serve as the direct attachment object of image–kernel decomposition. The residue
at the termination point is completely determined up to isomorphism by the ordered
pair (Ker(α), Im(α)): the kernel records which constraint instances are identified as the
same in action, and the image records which constraint-type functions can be realized by
constraint instances. The three-layer rigid architecture is the functional decomposition
of this ordered pair, bearing respectively the functions of closure, finitude, and conserva-
tion. The necessity range within which this functional decomposition holds is registered
as debt F-7 in Appendix F: this paper does not claim the invariance of the conservation
anchor under all legitimate operations, and “legitimate operations” are not explicitly de-
fined in this paper. This classification holds in the category of sets; in a general category
it requires additional regularity conditions.
(5) Corroborative status of cases. Mac Lane’s standard facts, the Lawvere fixed-point
theorem, G¨odel diagonalization, Tarski’s undefinability theorem, Shannon’s information
measure, Simon’s hierarchical structure, Anderson’s obstruction to inter-level reduction,
von Neumann’s finite-depth cascades, Landauer’s operation cost, and Lindblad’s entropy
monotonicity are all established literature content. Their use in this paper is limited
to corroboration and assembly, and no form beyond their original statements is claimed.
This paper does not claim that the three-layer rigid architecture is isomorphic to the sym-
metry residue at algebraic termination, the capacity residue at descriptive termination,
or the truth-predicate residue at logical termination; unity lies at the level of obstruction
events, not at the level of residue content.
The above boundaries jointly constitute the honest declaration of the whole paper.
Within these boundaries, the rule ladder terminates at the rule-network layer; the residue
at the termination point is completely classified by image–kernel decomposition, and the
three-layer rigid architecture is the functional decomposition of this classification.
9
Conclusion
The rule ladder terminates at the rule-network layer.
Termination is not a technical
difficulty, but a formal consequence of the conservation requirement of constraints: a
constraint must stand outside the change it constrains, while the fifth layer requires the
constraint to stand inside. The precise claim scope of this termination is: there does
not exist a consistent system in which the information-conservation constraint and the
computability constraint are themselves dynamical variables, and constraint expression
26


<!-- page 27 -->

is complete. Expressive completeness is explicitly given by H5’: the currying α : A →Y A
of the evaluation map ev : A × A →Y is weakly point-surjective. The weakened version
is not within the direct exclusion scope.
The tower-theoretic skeleton gives a unified language. Truncation is the loss of injec-
tivity of an adjacent structure map; a non-diagonal kernel pair is the truncation criterion.
The right-factor property of composition of injective maps gives defect propagation: once
truncation occurs, the composite structure map from that layer to any higher layer can-
not restore injectivity. Irreversibility lies at the composite level and does not require
every subsequent adjacent map itself to be non-injective. Image–kernel decomposition
in the category of sets uniquely decomposes any map into a composite of a surjection, a
bijection, and an injection, so the map is completely determined up to isomorphism by
the ordered pair (kernel, image).
The classification object at the termination point is the currying α of the evaluation
map ev, not the tower map t4. The fifth-layer object does not exist, and t4 has no target
object. The direct output of the main theorem is that the image of α cannot equal Y A,
that is, weak point-surjectivity fails; the kernel side records which constraint instances
are identified as the same in action. The residue at the termination point is completely
classified by the ordered pair (Ker(α), Im(α)). The three-layer rigid architecture is the
functional decomposition of this ordered pair: the layer of logical constants corresponds
to the closed immutable core on the kernel side; the layer of epistemic virtues corresponds
to the finite recursion upper bound on the image side; the layer of value homeostasis cor-
responds to the conservation anchor on the image side. The three layers respectively bear
the functions of closure, finitude, and conservation; the necessity range within which each
function holds is registered as debt F-7, and is not cited backward from the settlement
language as already proved content. This settlement shares the same status as the sym-
metry residue at algebraic termination, the capacity residue at descriptive termination,
and the truth-predicate residue at logical termination: they are all complete invariants
of the ordered pair (kernel, image) at their respective tower truncation points; unity lies
at the level of obstruction events, not at the level of residue content. The truncation
event of this paper is not an isolated case: the truncation events registered in the series A
through F share the same obstruction structure, and the genealogy docking master table
is in Appendix G.
Machine checks confirm the arithmetic boundary between the parameter layer and
the structural layer. Parameter updates are closed and commutative within fixed struc-
ture; structural operations change representation or dimension, and therefore are not
closed under the parameter group.
Structural operations and parameter updates do
not commute. A change in state-space dimension is accompanied by a spectral change,
and there is no interpolation path within a fixed state space. Under weight-conserving
flux coarse graining and the symmetrized metric, coalescence expands the spectral gap
rather than compressing it, which overturns the universal assertion “coalescence neces-
sarily compresses the spectral gap,” and simultaneously qualifies the reading of spectral
gap as information-channel width: using this reading requires declaring the metric and
coarse-graining protocol. The lock-point numerical value of the cognitive economy lock
is a model output, depending on benefit–cost parameters and criterion choice; that the
finite lock point is given by marginal analysis is a structural conclusion. The meeting of
the lock and the three-layer architecture at depth three is an empirical observation, not
a necessity theorem.
The boundaries of the conclusions of the whole paper are as follows. The main theorem
27


<!-- page 28 -->

depends on the Lawvere fixed-point theorem and G¨odel diagonalization; H5’ is an explicit
hypothesis; information conservation takes the η = 0 reading; image–kernel decomposi-
tion unfolds in the category of sets; machine checks two and four depend on explicit
protocols; the lock-point numerical value is not claimed to be universal; the direction of
the spectral effect is not claimed to be universal; the necessity of the three-layer functions
is registered as debt. Within these boundaries, there is no meta-rule above rules. This is
not a defeat of rule systems, but a structural declaration that difference precedes rules:
for any sufficiently strong rule system, the boundary of its power is marked by what it
cannot constrain.
Remark
The translation of this article was done by DeepSeek, and the mathematical modeling
and the literature review of this article were assisted by DeepSeek.
References
[1] Mac Lane, Saunders. Categories for the Working Mathematician. 2nd ed. New York:
Springer-Verlag, 1998. (Standard source for the checked pullback characterization,
composition properties of monomorphisms, and image decomposition.)
[2] Lawvere, F. William. “Diagonal Arguments and Cartesian Closed Categories.” In
Category Theory, Homology Theory and Their Applications II, edited by Peter
Hilton, 134–145. Lecture Notes in Mathematics 92. Berlin: Springer-Verlag, 1969.
(Unification of the fixed-point theorem and the diagonal argument.)
[3] G¨odel, Kurt. “¨Uber formal unentscheidbare S¨atze der Principia Mathematica und
verwandter Systeme I.” Monatshefte f¨ur Mathematik und Physik 38, no. 1 (1931):
173–198. (Original source of diagonalization.)
[4] Tarski, Alfred. “Der Wahrheitsbegriff in den formalisierten Sprachen.” Studia Philo-
sophica 1 (1935): 261–405. (Undefinability of the truth predicate.)
[5] Shannon, Claude E. “A Mathematical Theory of Communication.” Bell System Tech-
nical Journal 27, no. 3 (1948): 379–423, 623–656. (Standard source for the informa-
tion measure.)
[6] Simon, Herbert A. “The Architecture of Complexity.” Proceedings of the American
Philosophical Society 106, no. 6 (1962): 467–482. (Empirical form of hierarchical
structure.)
[7] Anderson, Philip W. “More Is Different: Broken Symmetry and the Nature of the Hi-
erarchical Structure of Science.” Science 177, no. 4047 (1972): 393–396. (Argument
for obstruction to inter-level reduction.)
28


<!-- page 29 -->

[8] von Neumann, John. “Probabilistic Logics and the Synthesis of Reliable Organisms
from Unreliable Components.” In Automata Studies, edited by C. E. Shannon and
J. McCarthy, 43–98. Annals of Mathematics Studies 34. Princeton, NJ: Princeton
University Press, 1956. (Synthesis of finite-depth cascades.)
[9] Landauer, Rolf. “Irreversibility and Heat Generation in the Computing Process.”
IBM Journal of Research and Development 5, no. 3 (1961): 183–191. (Physical lower
bound on operation cost.)
[10] Lindblad, G¨oran. “Completely Positive Maps and Entropy Inequalities.” Commu-
nications in Mathematical Physics 40, no. 2 (1975): 147–151. (Standard result on
entropy monotonicity.)
[11] Zhou, Changzheng, and Zhou, Ziqing. “The Ladder of Truncation A: A Unified Cri-
terion for Hard Truncation, Soft Truncation, and Meta-Truncation.” Zenodo (2026).
https://doi.org/10.5281/zenodo.23148873
[12] Zhou, Changzheng, and Zhou, Ziqing. “The Ladder of Truncation B: The Paradigm
of Algebraic Hard Truncation—From Hurwitz’s Theorem to (G2) Rigid Anchoring.”
Zenodo (2026). https://doi.org/10.5281/zenodo.23151835
[13] Zhou, Changzheng, and Zhou, Ziqing. “The Ladder of Truncation C: Spectral Gap
Preservation and Regularity Boundaries—Second-Order Convergence of Elliptic Op-
erator Discretizations and the Infeasibility Boundary Calibration for the Three Di-
mensional Navier–Stokes Problem.” Zenodo (2026). https://doi.org/10.5281/
zenodo.23156381
[14] Zhou, Changzheng, and Zhou, Ziqing. “The Ladder of Truncation D: An Intro-
ductory Anatomy of Geometric Soft Truncation—Explicit Construction of the Five
Configuration, Exact Volume Arithmetic, and Dimensional Fate.” Zenodo (2026).
https://doi.org/10.5281/zenodo.23177031
[15] Zhou, Changzheng, and Zhou, Ziqing. “The Ladder of Truncation E: Bookkeep-
ing Recalculation of the Four-Dimensional Kakeya Combinatorial Ceiling—Lattice
Extremality Conjecture, Fixed-Order Scheme Classes, and the Information Kernel
Criterion.” Zenodo (2026). https://doi.org/10.5281/zenodo.23179661
Appendix A: Machine-Check Protocols, Results, and
Review Records
A.1 General Protocol Rules
The four machine checks use a common format: purpose, stating which structural as-
sertion the check pins down; protocol, giving complete definitions of objects, maps, and
computation steps; result, the numerical values recomputed according to the protocol,
29


<!-- page 30 -->

retaining six decimal places; reading, stating which assertion the result supports or qual-
ifies.
Whenever matrix eigenvalues are involved, the spectral gap is taken as the difference
between the second-largest eigenvalue in modulus and the largest eigenvalue.
When-
ever Gaussian conjugate updating is involved, the precision composition formula is used:
posterior precision equals prior precision plus the sum of observation precisions; poste-
rior mean equals the sum of prior information and observation information divided by
posterior precision.
All matrices, observations, update formulas, and coarse-graining rules in the protocols
are fully written out. Any standard numerical environment executing the protocol step
by step should obtain the same results.
A.2 Machine Check One: Spectral Arithmetic of Structural Tran-
sitions
Purpose: to pin down the assertion of Section 7.3: a change in state-space dimension is
accompanied by a spectral change, and there is no interpolation path within a fixed state
space.
Protocol one, four-state microscopic example. The state set is {0, 1, 2, 3}, with path-
graph adjacency. The transition matrix P4 is:
Row 0: 0.5, 0.5, 0, 0
Row 1: 0.5, 0.25, 0.25, 0
Row 2: 0, 0.25, 0.5, 0.25
Row 3: 0, 0, 0.25, 0.75
Verification: each row sums to 1. The matrix is symmetric, and the stationary dis-
tribution is uniform. Computation steps: perform eigenvalue decomposition of P4; sort
eigenvalues by modulus; take the difference between the second-largest eigenvalue in
modulus and the largest eigenvalue as the spectral gap.
Result: the eigenvalues of P4 are approximately
1.000000, 0.835731, 0.367671, −0.203402.
Spectral gap = 1.000000 −0.835731 = 0.164269.
Protocol two, six-state reconstruction example. The state set is {0, 1, 2, 3, 4, 5}. The
original four-state block is lazified by 0.8P4 + 0.2I: off-diagonal entries take the corre-
sponding entries of 0.8P4; the 0.2 self-loop weight on the diagonal is kept in place at states
0, 1, 2, and at state 3 is redirected to the newly added state 5 to achieve reconnection,
with state 3’s self-loop retaining 0.8 × 0.75 = 0.6. The newly added states 4 and 5 are
interconnected and reconnect to state 3. The explicit transition matrix P6 is:
Row 0: 0.6, 0.4, 0, 0, 0, 0
Row 1: 0.4, 0.4, 0.2, 0, 0, 0
Row 2: 0, 0.2, 0.6, 0.2, 0, 0
Row 3: 0, 0, 0.2, 0.6, 0, 0.2
Row 4: 0, 0, 0, 0.25, 0.25, 0.5
Row 5: 0, 0, 0, 0.25, 0.5, 0.25
Verification: each row sums to 1. State 3 retains 0.6, goes to state 2 with 0.2, and
goes to state 5 with 0.2; states 4 and 5 each jump to each other with 0.5, jump to state
30


<!-- page 31 -->

3 with 0.25, and self-loop with 0.25. The chain is irreducible. Computation steps are the
same as protocol one.
Result: the eigenvalues of P6 are approximately
1.000000, 0.911538, 0.654394, 0.349536, 0.034532, −0.250000.
Spectral gap = 1.000000 −0.911538 = 0.088462.
Reading: after the state space is reconstructed from four states to six states, the di-
mension and the spectrum change simultaneously. The four-state spectral gap is 0.164269,
and the six-state spectral gap is 0.088462. There is no interpolation path within a fixed
state space. Structural transition is a discrete event, not a parameter flow.
Boundary: the transition matrices of both examples are explicitly constructed, with
row sums equal to one. The spectral gap values depend on the concrete transition ma-
trices; the conclusion “dimension change is accompanied by spectral change, and there
is no interpolation path within a fixed state space” holds under the discrete transition
given by the protocol, and does not claim that all dimension changes shrink or enlarge
the spectral gap.
A.3 Machine Check Two: Parameter Commutativity and Struc-
tural Non-Commutativity
Purpose: to pin down the assertions of Sections 7.1 and 7.2: parameter updates are
closed and commutative within fixed structure; structural operations are non-closed, non-
commutative, and this boundary is the arithmetic boundary between the Bayesian layer
and the rule-network layer.
Protocol, commutativity part. One-dimensional Gaussian model: prior mean 0, prior
variance 4, prior precision 0.25; two observations 1.5 and 3.0, both with observation noise
variance 1 and observation precision 1.
Order A: first update 1.5, then update 3.0.
After the first update, precision = 0.25 + 1 = 1.25.
After the first update, mean = (0 + 1.5)/1.25 = 1.2.
After the second update, precision = 1.25 + 1 = 2.25.
After the second update, mean = (1.25 × 1.2 + 3.0)/2.25 = 2.0.
Posterior variance = 1/2.25 = 0.444444.
Order B: first update 3.0, then update 1.5.
After the first update, precision = 1.25.
After the first update, mean = (0 + 3.0)/1.25 = 2.4.
After the second update, precision = 2.25.
After the second update, mean = (1.25 × 2.4 + 1.5)/2.25 = 2.0.
Posterior variance = 0.444444.
Result: the posteriors of the two orders are both mean 2.000000 and variance 0.444444.
The numerical difference is at machine precision, about 4.44 × 10−16.
Reading: parameter updates are closed and commutative within fixed structure. This
conclusion is a standard fact under conjugate structure; the machine check only provides
numerical confirmation.
Protocol, structural non-commutativity part. The structural action S is defined as
integer-grid coarse graining: for a belief state (mean m, variance v), S(m, v) = (⌊m⌋, ⌊v⌋),
where ⌊·⌋is the floor function; for an observation y, S(y) = ⌊y⌋.
31


<!-- page 32 -->

Order A: complete two parameter updates first, then apply S to the final state.
The posterior (2.000000, 0.444444) becomes (2, 0) after S.
Order B: first apply S to the observations, then complete two parameter updates, and
finally apply S to the final state.
Observations 1.5 and 3.0 are rounded to 1 and 3.
Posterior precision = 0.25 + 1 + 1 = 2.25.
Posterior mean = (0 + 1 + 3)/2.25 = 1.777778.
Posterior variance = 1/2.25 = 0.444444.
The final state becomes (1, 0) after S.
Result: order A final state is (2, 0), and order B final state is (1, 0). The two final
states do not reach each other, and structural operations and parameter updates do not
commute.
Reading: this non-commutativity is not numerical error, but an arithmetic difference
at the protocol level. Parameter updates are closed and commutative within fixed struc-
ture; structural operations change the representation grid into which information falls,
and therefore are not closed under the parameter group. The final-state numerical values
depend on the defined coarse-graining protocol; changing the rounding rule or the obser-
vation batching order will change the concrete numerical values, but the non-commutative
structural conclusion remains unchanged.
A.4 Machine Check Three: Arithmetic of the Cognitive Economy
Lock
Purpose: to pin down the model output of Section 6.2: the lock point is given by marginal
analysis, and its numerical value depends on the criterion and parameters.
Protocol: benefit B(K) = 8(1 −2−K), cost C(K) = K, K = 0, 1, 2, . . .. Marginal
benefit B(K) −B(K −1), marginal cost always 1. Criterion one, not exceeding: the first
depth at which marginal benefit does not exceed marginal cost. Criterion two, strict: the
first depth at which marginal benefit is strictly less than marginal cost.
Result: the marginal benefit sequence is
K = 1: 4.000000
K = 2: 2.000000
K = 3: 1.000000
K = 4: 0.500000
K = 5: 0.250000
K = 6: 0.125000
The marginal difference is exactly zero at K = 3, and becomes strictly negative for
the first time at K = 4. Lock point: criterion one gives 3, criterion two gives 4.
Reading: this numerical value is a model output; the values of the benefit decay rate
and unit cost change the lock point position. The structural conclusion “the finite lock
point is given by marginal analysis” does not depend on concrete parameters; parameter
sensitivity is in Appendix F.2.
32


<!-- page 33 -->

A.5 Machine Check Four:
Spectral Effect of the Coalescence
Operator
Purpose: to pin down the registration of Section 7.4: the direction of the spectral effect
of coalescence is non-universal and metric-dependent, and the naive expectation “coales-
cence is a spectral-gap compression operator” is overturned.
Protocol, microscopic example. The state set is {0, 1, 2, 3}, with stationary distribu-
tion π = (0.3, 0.4, 0.2, 0.1). The transition matrix P is:
Row 0: 0.6, 0.4, 0, 0
Row 1: 0.3, 0.5, 0.2, 0
Row 2: 0, 0.4, 0.5, 0.1
Row 3: 0, 0, 0.2, 0.8
Verification πP = π:
The 0th component = 0.3 × 0.6 + 0.4 × 0.3 = 0.30;
The 1st component = 0.3 × 0.4 + 0.4 × 0.5 + 0.2 × 0.4 = 0.40;
The 2nd component = 0.4 × 0.2 + 0.2 × 0.5 + 0.1 × 0.2 = 0.20;
The 3rd component = 0.2 × 0.1 + 0.1 × 0.8 = 0.10.
Verification passes. Each row sums to 1. The chain is reversible.
The spectral gap is taken as the eigenvalue spacing of the symmetrized operator
DPD−1, where D = diag(
√
0.3,
√
0.4,
√
0.2,
√
0.1). Since the chain is reversible, DPD−1
is symmetric.
Result: the eigenvalues of the microscopic symmetrized operator are approximately
1.000000, 0.827492, 0.500000, 0.072508.
Microscopic spectral gap = 1.000000 −0.827492 = 0.172508.
Protocol, macroscopic coarse graining. Merge states 0 and 1 into macroscopic state A,
and states 2 and 3 into macroscopic state B. Use weight-conserving flux coarse graining:
ˆP(a, b) =
∑︁
i∈a
∑︁
j∈b πiP[i, j]
π(a)
,
where π(a) is the stationary weight of macroscopic state a. The macroscopic stationary
weights are
ˆπ(A) = 0.3 + 0.4 = 0.7,
ˆπ(B) = 0.2 + 0.1 = 0.3.
Compute the macroscopic transition matrix:
ˆP(A, A) = 0.3(0.6 + 0.4) + 0.4(0.3 + 0.5)
0.7
= 0.885714.
ˆP(A, B) = 1 −0.885714 = 0.114286.
ˆP(B, A) = 0.2(0 + 0.4) + 0.1(0 + 0)
0.3
= 0.266667.
ˆP(B, B) = 1 −0.266667 = 0.733333.
The macroscopic transition matrix is:
Row A: 0.885714, 0.114286
Row B: 0.266667, 0.733333
33


<!-- page 34 -->

Verification: row sums are all one.
The macroscopic stationary weights are ˆπ =
(0.7, 0.3). Symmetrizing this two-state chain gives eigenvalues approximately 1.000000
and 0.619048. Macroscopic spectral gap = 1.000000 −0.619048 = 0.380952.
Result comparison: the microscopic spectral gap 0.172508 becomes the macroscopic
spectral gap 0.380952. The spectral gap expands by about 120.8%. Equivalently, the
second-largest eigenvalue contracts from 0.827492 to 0.619048, a contraction of about
25.2%.
Reading: under weight-conserving flux coarse graining and the symmetrized metric,
coalescence expands the spectral gap rather than compressing it. The naive expecta-
tion “coalescence is a spectral-gap compression operator” is overturned.
Coalescence
eliminates fast modes within groups and, under the normalized metric, raises the small-
est positive eigenvalue spacing. The direction and magnitude of the spectral effect are
properties of the metric and the encoding, not universal invariants of the coalescence
operation. This registration also qualifies the framework-level reading of “spectral gap as
information-channel width”: if the spectral gap is used as channel width, the metric and
coarse-graining protocol must be declared simultaneously; otherwise the direction and
magnitude cannot be extrapolated.
A.6 Review Records
Check Item
Chapter 7
Reported Value
Appendix
Recomputed Value
Disposition
Machine check 1, four-state
spectral gap
0.164269
0.164269
Consistent, authoritative
version is Appendix A
Machine check 1, six-state
spectral gap
0.088462
0.088462
Consistent, explicit 6 × 6
matrix removes specification
ambiguity
Machine check 2,
commutativity
2.000000, 0.444444
Consistent
No difference
Machine check 2, structural
non-commutativity
(2, 0) and (1, 0)
Consistent
Protocol explicit,
non-commutativity
conclusion unchanged
Machine check 3, lock
arithmetic
Criterion one 3, criterion
two 4
Consistent
Model output,
parameter-dependent
Machine check 4, spectral
effect
0.172508 →0.380952, about
+120.8%
Consistent
Direction non-universal,
metric-dependent
Table 1: Machine-check review records.
Review guidance: machine checks one, three, and four involve only matrix eigenvalue
decomposition and elementary arithmetic; machine check two is a direct computation of
closed-form conjugate updates. Any standard numerical environment executing this sec-
tion’s protocols step by step should reproduce all numerical values. The numerical values
in Chapter 7 of the main text have been synchronized with the protocols of Appendix A,
and the authoritative version is Appendix A.
34


<!-- page 35 -->

Appendix B: Categorical-Semantic Completion
B.1 Construction of the Value Category and Verification of Finite
Limits
Section 3.1 declares that the value category has finite limits without giving a construction.
This section completes it; the construction of this section has sketch status, and the
complete generalization of the equalizer step is registered as an accompanying item of
debt F-2.
Take a fixed weight set W. One construction is the labeled graph category: objects
are quadruples (V, E, s, t, w), where V is a vertex set, E is an edge set, s, t : E →V are
source and target maps, and w : E →W is a weight. A morphism f = (fV , fE, ρ), where
fV : V →V ′, fE : E →E′, and ρ : W →W belongs to an explicitly given recalibration
family R, satisfying:
s′ ◦fE = fV ◦s,
t′ ◦fE = fV ◦t,
w′ ◦fE = ρ ◦w.
Composition is componentwise, and recalibration maps compose by ρ′′ = ρ′ ◦ρ. The
identity morphism takes fV , fE to be identity maps and ρ to be the identity map. Require
R to contain the identity map and be closed under composition.
If R contains only the identity map, then weights must be completely preserved, and
there are no morphisms between objects of different weights; this case is too strict to
carry a tower in which state-space transitions change the weight distribution. If R allows
weights to be recalibrated by explicit rules, then there can be morphisms between objects
of different weights. If one further takes the graph category itself, with weights only as
edge labels and not participating in morphism conditions, finite limits also exist.
The constructions of the terminal object and binary products are as follows.
Terminal object: a single vertex, with one self-loop of each weight w ∈W.
The
morphism from any object to it is unique: all vertices map to the unique point; an edge
of weight w maps to the self-loop of weight w; the recalibration ρ is the map sending
edge weights to the corresponding self-loop weights. If R contains this map, the terminal
object exists.
Binary product: the product of objects (V1, E1, w1) and (V2, E2, w2) takes vertex set
V1×V2; the edge set consists of ordered pairs (e1, e2) whose source and target are the pairs
of component sources and targets, and for which there exist ρ1, ρ2 ∈R with ρ1(w1(e1)) =
ρ2(w2(e2)), with weight the common value. Projections are componentwise projections,
and recalibration takes the corresponding ρ. This definition is mutually consistent with
the condition that morphisms preserve recalibrated weights. The existence of the terminal
object and binary products, together with the equalizer construction below, implies all
finite limits.
Equalizer, construction on the equal-recalibration slice. Let two morphisms f, g : X ⇒
Y carry the same recalibration ρ, that is, the third components of f and g are both ρ ∈R.
Their equalizer takes vertex set {v : fV (v) = gV (v)} and edge set {e : fE(e) = gE(e)},
restricts and inherits sources, targets, and weights, and takes recalibration to be the
restriction of ρ to the restricted subgraph (requiring R to be closed under restriction, or
explicitly expanding R in the construction to include the restriction), with the inclusion
map monic and carrying the same ρ. This construction gives the equalizer on the equal-
recalibration slice.
35


<!-- page 36 -->

Boundary declaration. When the two morphisms carry different recalibrations ρ̸ = ρ′,
the inclusion map of the above restriction carries the identity recalibration and generally
does not satisfy the weight commutativity condition w′ ◦fE = ρ ◦w, and therefore is
not a morphism in the defined category; in this case the construction of the equalizer
in the full category requires a common refinement or quotient object, which is beyond
the sketch scope of this appendix and is registered as an accompanying item of debt
F-2. The finite-limit verification of this section therefore explicitly covers Sections 3.2
and 3.3 (kernel pullbacks and monomorphism composition depend only on finite limits
and monomorphism properties), and does not cover the image–kernel decomposition step
of Section 3.4—that decomposition holds in the category of sets, and a general category
requires additional regularity conditions, see the boundary remark of Section 3.4. The
tower T : N →C is exactly the functor used in Section 3.1. If the weight-preservation
condition is deleted and one takes the graph category itself, finite limits also exist, and
the weighted version does not add limit obstruction.
B.2 Lawvere Fixed-Point Theorem:
Complete Statement and
Proof
Theorem. Let the category be Cartesian closed, and let A, Y be objects. If there exists
a weakly point-surjective map α : A →Y A, that is, for every f : A →Y , there exists
a ∈A such that α(a) = f, then every self-map of Y has a fixed point.
Proof. Let f : Y →Y be an arbitrary self-map. Define g : A →Y , g(a) = f(α(a)(a)).
By weak point-surjectivity, take ˆa such that α(ˆa) = g. Compute:
α(ˆa)(ˆa) = g(ˆa) = f(α(ˆa)(ˆa)).
Let y = α(ˆa)(ˆa) ∈Y . Then f(y) = y. QED.
Contrapositive reading: if there is a fixed-point-free self-map on Y , then there does not
exist a weakly point-surjective map A →Y A. Section 4.2 takes Y to be the constraint-
state object and f to be the constraint-failure map, and obtains the contradiction implied
by the fifth-layer hypothesis from the contrapositive reading. G¨odel diagonalization is
a concrete embodiment of this diagonal construction in the syntactic category; Tarski’s
undefinability theorem corresponds to taking Y to be the truth-value object and f to be
truth-value negation.
B.3 Explicit Computation of the Kernel Pullback
The truncation criterion of Section 3.2 is given here in a low-dimensional example.
Take object X to be the parameter space of a two-state Markov chain: the chain is
parameterized by (p, q) ∈(0, 1]2, with transition matrix rows (1 −p, p) and (q, 1 −q).
Take Y to be the two-point probability simplex, with elements (π0, π1), π0 + π1 = 1. The
structure map t : X →Y sends each chain to its stationary distribution:
t(p, q) =
(︃
q
p + q,
p
p + q
)︃
.
Compute the kernel Ker(t) = {((p, q), (p′, q′)) : t(p, q) = t(p′, q′)}. t(p, q) = t(p′, q′) if
and only if q/(p + q) = q′/(p′ + q′), that is, qp′ = q′p, that is, the ratios q/p of the two
parameter pairs are equal.
36


<!-- page 37 -->

Concretely, take (p, q) = (0.5, 0.25) and (p′, q′) = (0.4, 0.2):
The former t-value = (0.25/0.75, 0.5/0.75) = (1/3, 2/3);
The latter t-value = (0.2/0.6, 0.4/0.6) = (1/3, 2/3).
The two chains are distinguishable but have the same stationary distribution, the
kernel is non-diagonal, and the truncation criterion of Section 3.2 holds in this example.
The image set is all of Y : any (π0, π1) can be realized by p = π1k, q = π0k, for arbitrary
k. Thus (kernel, image) = (the equivalence relation by ratio q/p, the whole image), and
this ordered pair completely determines all information of t up to isomorphism.
Appendix C: Naive Set-Theoretic Reconstruction of
the Bare-Difference Paradox
C.1 Set-Theoretic Form of the Fifth-Layer Hypothesis
Let A be the state set of the fifth-layer system, and Y the constraint-state set, that is,
the values taken by instances of the information-conservation constraint and the com-
putability constraint. The evaluation map of the fifth layer sends a constraint instance
to its action on a state, given by the substitution operation:
ev : A × A →Y.
It reads: ev(a, b) means applying constraint instance a to constrained state b. For fixed
a, write α(a) = ev(a, −) : A →Y , the constraint-type function with parameter a. Thus
α gives a map:
α : A →Y A.
The strong form of the fifth-layer hypothesis includes the expressive-completeness hypoth-
esis H5’: α : A →Y A is weakly point-surjective, that is, for every function f : A →Y ,
there exists a ∈A such that α(a) = f. H5’ is an explicit hypothesis, not analytically
derived from the phrase “constraints are variable, composable, and perishable.” If con-
straint instances cover only a proper subset of Y A, the diagonalization argument does
not start.
C.2 Diagonalization
Let f : Y →Y be an arbitrary self-map. Define g : A →Y , g(a) = f(ev(a, a)). By weak
point-surjectivity, take ˆa ∈A such that α(ˆa) = g. Then
ev(ˆa, ˆa) = α(ˆa)(ˆa) = g(ˆa) = f(ev(ˆa, ˆa)).
Let y = ev(ˆa, ˆa) ∈Y . Then f(y) = y: f has a fixed point.
37


<!-- page 38 -->

C.3 Fixed-Point-Free Self-Map and Contradiction
Take f to be the constraint-failure map: f sends each constraint state to its negation.
Under classical semantics, no y satisfies f(y) = y, so f has no fixed point. C.2 asserts
that every f has a fixed point, a contradiction. Hence the assumption fails: there does
not exist a consistent system making the two constraints themselves dynamical variables
and constraint expression complete.
C.4 Correspondence with Syntactic Results
G¨odel diagonalization is the embodiment of C.2 in the syntactic category: A is taken
as the set of formulas, ev as substitution, f as the predicate “not provable,” and weak
point-surjectivity is guaranteed by the representation theorem. Tarski’s undefinability
corresponds to taking Y as the truth-value set and f as negation. The common skeleton
of the three is: completeness of the evaluation map plus diagonalization produces a
fixed point; absence of the fixed point is inconsistency of the system. The incremental
contribution of this paper is the organizing step in C.1 that “the fifth-layer hypothesis
implies weak point-surjectivity”; this step depends on no form beyond the above classical
arguments.
Appendix D: Master Table of the Rule Ladder and
the Three-Layer Rigid Architecture
D.1 Master Table
Layer
Object
Form of
Structure Map
Truncation
Criterion Example
Residue
(Kernel, Image)
Rigid-Architecture
Correspondence
Layer zero
Markov chain
(fixed state
space)
Chain to its invariants
(stationary
distribution,
spectrum)
Invariant map
non-injective:
different chains, same
stationary
distribution
(Appendix B.3)
(Invariant equivalence
relation, invariant
image)
Not applicable (tower
bottom)
Layer one
State-space
self-
reconstruction
chain
Structural transition
changes dimension and
spectrum (Appendix
A.2)
After dimension
change, old structure
is untrackable
(Merged state clusters,
new state space)
Not applicable
Layer two
Bayesian
inference (fixed
structure)
Conditioning update:
parameters move
within a fixed
manifold
Parameter group
closure: update does
not leave structure
(Structural invariants,
parameter image)
Not applicable
Layer
three
Belief-structure
reconstruction
Cognitive-manifold
geometry variable,
update operator leaves
parameter group
Structural operations
do not commute, do
not reach each other
(Appendix A.3)
(Structural
identification relation,
new manifold)
Preview of
value-homeostasis
layer
Layer four
Rule network
(rules as
dynamical
variables)
Coalescence, splitting,
rewiring act on rules
themselves
Expressively complete
fifth layer does not
exist: bare-difference
paradox (Chapter 4)
(Constraint
identification relation,
constraint-type
function image set)
Three-layer rigid
architecture
Layer five
Rules of rules
—
Does not exist
—
—
Table 2: Master table of the rule ladder and the three-layer rigid architecture.
38


<!-- page 39 -->

D.2 Three Notes
Note one, the arithmetic of irreversibility. The transition from layer three to layer four
is irreversible, and its three-line proof is given in Section 3.3 and shared by all layers in
this table: if a composite map is monic, then its right factor is monic; once the structure
map at some layer is non-monic, all subsequent layers are non-monic. Appendix A.2
gives the arithmetic version: the change from dimension 4 to 6 simultaneously moves the
spectrum, with no interpolation path.
Note two, consequences of violating the three-layer functional portrait. The layer
of logical constants requires closure: if the kernel is no longer closed under subsequent
maps, then new distinguishable states are identified, directly violating the information-
conservation inequality. The layer of epistemic virtues requires finiteness: infinite-depth
residue is not computable under the finite-description hypothesis, violating the com-
putability constraint. The conservation reading of the layer of value homeostasis: the
constraint on the image set is retained as a conservation anchor; its invariance range
under a family of operations is registered as debt F-7 in Appendix F.1, and this appendix
does not claim that this invariance is already guaranteed by the uniqueness of image–
kernel decomposition—the uniqueness theorem only asserts that the map is determined
up to isomorphism by the ordered pair (kernel, image), and does not concern invariance
under a family of operations.
Note three, unified status of residues. The residues at the termination points of layers
zero through four—invariant equivalence, structural identification, three-layer architecture—
share the same status: they are all complete invariants of the ordered pair (kernel, image)
at their respective tower truncation points. This paper does not claim that these residues
are isomorphic to one another; unity lies at the level of obstruction events, not at the
level of residue content. The genealogy docking of truncation events across the series is
registered in Appendix G.
Appendix E: Epistemic Layering Checklist
Key assertions of the whole paper are registered by three knowledge levels as follows.
E.1 Categorical and Logical Standard Facts
Established in the literature, merely cited in this paper: the right-factor property of
composition of monomorphisms and defect propagation (Section 3.3); the pullback char-
acterization of kernels and image–kernel decomposition (Sections 3.2, 3.4); the Lawvere
fixed-point theorem and its contrapositive reading (Section 4.2, proof in Appendix B.2);
G¨odel diagonalization and Tarski’s undefinability theorem (Section 4.2); the closed form
and order-independence of Gaussian conjugate updating (Section 7.1, verified by machine
check two); the universal properties of products and exponential objects in Cartesian
closed categories (Appendix B).
39


<!-- page 40 -->

E.2 Theorems of This Paper
Proofs can be checked step by step by the reader: the bare-difference paradox—an ex-
pressively complete fifth layer does not exist (Chapter 4, proof sketch 4.2, naive set-
theoretic reconstruction in Appendix C); instantiation of the truncation criterion under
the tower-theoretic encoding (Section 3.2, example computation in Appendix B.3); the
rule ladder terminates at the rule-network layer and the residue exhibits a three-layer
rigid architecture (Chapter 5, assembled from the classification lemma of Section 3.4 plus
the bare-difference paradox).
E.3 Model Outputs
Depending on parameters and protocol choices, universality is not claimed: the lock
point 3 of the cognitive economy lock, and 4 under the strict criterion (Section 6.2,
model and sensitivity in Appendix F.2); the magnitude and direction of spectral-gap
expansion in machine check four (Section 7.4, Appendix A.5, the registration of non-
universal direction holds, and the magnitude is an example property); the structural
non-commutativity numerical pair of machine check two (Section 7.2, Appendix A.3,
numerical values depend on the defined coarse-graining protocol).
Rules of use: doubts about E.1 items should be traced to the original literature;
doubts about E.2 items should be checked along the listed proof paths; doubts about E.3
items should change parameters or protocols and rerun the machine checks.
Appendix F: Debts and Parameter-Dependence Reg-
istry
F.1 Debt Registry
F-1, necessity of the meeting. Section 6.3 registers: the meeting of the cognitive economy
lock and the three-layer architecture at depth three is an empirical observation, and
its necessity argument is beyond the scope of this paper. Restart condition: obtain an
independent characterization of recursion depth, and then upgrade the meeting from
observation to theorem.
F-2, concretization of the value category for middle-layer systems.
Appendix B.1
gives the construction of the labeled graph category and the recalibration family, but in
which full subcategory the objects of the Markov-chain layer and the Bayesian layer are
embedded, and the concrete form of structure maps in the middle layers, are not written
out layer by layer; accompanying item: the complete generalization of the equalizer
construction when two morphisms carry different recalibrations ρ̸ = ρ′. Restart condition:
give the embedding functor and its preservation proof layer by layer; the restart condition
of the accompanying item is to give a common refinement or quotient object construction.
F-3, weakened fifth-layer hypothesis not excluded. The bare-difference paradox ex-
cludes the strong hypothesis that “the two constraints themselves are globally variable
and constraint expression is complete”; for weakened systems with graded constraint
40


<!-- page 41 -->

variability, this proof does not directly apply. Restart condition: construct a weakened
diagonalization argument or give a consistency model for the weakened hypothesis.
F-4, boundary of the spectral-gap channel-width reading. Section 7.4 has registered
that the direction of the spectral effect of coalescence is non-universal; the framework-
level reading “spectral gap as information-channel width” is therefore qualified.
The
quantitative version of the boundary, namely under which metric families the direction
can be decided, is not given. Restart condition: establish a direction-decision theorem or
give a complete parameterization of a counterexample family.
F-5, textual synchronization of machine-check numerical values. The numerical values
in Chapter 7 of the main text have been synchronized with the protocols of Appendix A,
and the authoritative version is Appendix A. This debt has been repaired, and the repair
has been reviewed.
F-6, debt of the weakened expressive-completeness version. H5’ is an explicit hypoth-
esis; the weakened version of the fifth layer with incomplete expression is not directly
excluded by the main theorem. Restart condition: establish a “diagonalization-closure”
axiom for the set of constraint-reachable functions to replace weak point-surjectivity, or
give a consistency model for the weakened hypothesis. This debt is parallel to F-3 and
may be stated in combined form.
F-7, necessity of the three-layer functions. Section 5.2 characterizes closure, finitude,
and conservation as the functional interpretation of the ordered pair (kernel, image); the
necessity argument for each function is beyond the scope of this paper. This paper does
not claim the invariance of the conservation anchor under all legitimate operations, and
“legitimate operations” are not explicitly defined in this paper. Restart condition: give
an explicit definition of legitimate operations, prove or disprove the invariance of the
conservation anchor under that operation family, or give a counterexample to contract
its reading.
F-8, full-stack formal verification pending machine check. Machine checks one through
four of this paper are parameterized simulations and explicit arithmetic, step-by-step
recomputable; full-stack Lean/Coq formalization has not been executed and is registered
as pending machine check. Restart condition: the formal encoding of the core lemmas
(3.3 defect propagation, 3.4 image–kernel decomposition, 4.2 main theorem) compiles.
F.2 Parameter Sensitivity of the Lock Point
Parameter grid: benefit B(K) = B0(1 −rK), cost C(K) = cK. Each cell in the table
gives the two lock points “criterion one (not exceeding) / criterion two (strict).”
B0\(r, c)
c = 0.5
c = 1
c = 2
B0 = 4, r = 1/2
3 / 4
2 / 3
1 / 2
B0 = 4, r = 2/3
4 / 4
2 / 2
1 / 1
B0 = 4, r = 3/4
4 / 4
1 / 2
1 / 1
B0 = 8, r = 1/2
4 / 5
3 / 4
2 / 3
B0 = 8, r = 2/3
6 / 6
4 / 4
2 / 2
B0 = 8, r = 3/4
6 / 6
4 / 4
1 / 2
B0 = 16, r = 1/2
5 / 6
4 / 5
3 / 4
B0 = 16, r = 2/3
7 / 7
6 / 6
4 / 4
B0 = 16, r = 3/4
9 / 9
6 / 6
4 / 4
Table 3: Parameter sensitivity of the lock point.
41


<!-- page 42 -->

Reading: the lock point position moves between 1 and 9 with the parameters, con-
firming the model-output declaration of Section 6.2; under all twenty-seven parameter
combinations the lock point is finite and explicitly given by marginal analysis, and the
structural conclusion is robust to parameter choice; the criterion difference agrees or dif-
fers by one layer in most positions, and differs substantially only where the marginal
difference is exactly zero.
F.3 Summary of Repairs and Restart Conditions
F-1 awaits an independent characterization of recursion depth; F-2 awaits layer-by-layer
embedding functors, with the accompanying item awaiting a general construction of
equalizers; F-3 awaits a diagonalization or consistency model for the weakened hypothesis;
F-4 awaits a direction-decision theorem; F-5 has been repaired, and the repair has been
reviewed; F-6 awaits a diagonalization-closure axiom or consistency model; F-7 awaits an
explicit definition of legitimate operations and an invariance decision; F-8 awaits formal
compilation of the core lemmas. All eight debts are coordinate-refinement transmissions:
renaming, explicit constants and protocols complete, failures and differences recorded,
with no state reversal.
Appendix G: Genealogy Docking—Registry of Ob-
struction Events in the Ladder of Truncation A through
F
G.1 Genealogy Master Table
Each paper in this series registers truncation events at different levels. The following
table gives the truncation-event type of each paper, the genealogical name of the residue,
the docking reading in the settlement language of this paper, and the docking level. The
concrete definitions, theorems, and proofs of each paper are governed by the respective
text, and this table does not replace them.
42


<!-- page 43 -->

Paper
Truncation Event
Genealogical Name
of Residue
Docking Reading
in This Paper’s Language
Docking Level
A
Unified criterion for hard truncation,
soft truncation, and meta-truncation
Criterion-layer
residue
Loss of distinguishability as the
unified discriminating structure of
truncation; the kernel criterion of
Section 3.2 shares the same
discriminating core
Criterion-
language
docking
B
Algebraic hard truncation: from
Hurwitz’s theorem to G2 rigid
anchoring
Symmetry residue
at algebraic
termination
The algebraic termination residue
registered in 5.3, an instance of the
ordered pair (kernel, image)
Residue-
classification
docking
C
Spectral gap preservation and
regularity boundaries: second-order
convergence of elliptic operator
discretizations and infeasibility
boundary calibration for the
three-dimensional Navier–Stokes
problem
Spectral regularity
residue
Provides a genealogical precedent for
the spectral arithmetic of 7.3 and 7.4:
spectral gap is a joint reading of
structure and metric
Machine-check
genealogy
docking
D
Geometric soft truncation: explicit
construction of the five configurations,
exact volume arithmetic, and
dimensional fate
Capacity residue at
geometric
termination
The geometric termination residue
registered in 5.3, an instance of the
ordered pair (kernel, image)
Residue-
classification
docking
E
Four-dimensional Kakeya
combinatorial ceiling bookkeeping:
lattice extremality conjecture,
fixed-order scheme classes, and
information-kernel criterion
Combinatorial
counting residue
Truncation registration at the
counting level, providing a
combinatorial instance for “residues at
truncation points can be completely
classified”
Residue-
classification
docking
F (this
paper)
Meta-truncation: the rule ladder
terminates at the rule-network layer
Three-layer rigid
architecture
The main theorem and settlement
language of this paper
Home position
Table 4: Genealogy docking master table.
G.2 Unity at the Level of Obstruction Events
The truncation events of the series share the same obstruction structure: some struc-
ture map loses injectivity, and distinguishability is identified as the same in inter-layer
transition. Unity lies at the level of obstruction events, not at the level of residue con-
tent: the symmetry residue at algebraic termination, the capacity residue at geometric
termination, the bookkeeping residue of combinatorial counting, and the three-layer rigid
architecture of this paper are not claimed to be isomorphic to one another.
In the operator language shared by the series, genealogy docking is an instance of the
coalescence operator at the chapter level: the residues of the papers are coarse-grained
at the obstruction-event level into the same discriminating structure—some structure
map loses injectivity, and distinguishability is identified as the same. Coarse graining
does not erase the concrete differences of the residues of each paper, consistent with the
boundary declarations of 5.3 and G.3: what is coalesced is the discriminating structure
of obstruction events, not the content details of residues.
The reverse contribution of this paper’s language: the ordered pair (kernel, image)
provides a unified classifier for the residues of each paper. The residue at any truncation
point is completely characterized by “where distinguishable things are identified as one”
and “what remains retained after truncation”; the residues of each paper can be embedded
in this format.
The forward contribution of the series to this paper: A through E provide an instance-
support layer for the main theorem independent of the Lawvere input. The proof-level
correctness of the bare-difference paradox depends on two literature inputs; the trun-
cation events of A through E exhibit by example the repeated appearance of the same
obstruction structure at different levels, giving genealogical support to the reading that
“termination is a structural event of rule systems, not an accidental event.” The transmis-
43


<!-- page 44 -->

sion chain of this paper is thereby closed: criterion language (A), algebraic instance (B),
spectral arithmetic precedent (C), geometric instance (D), and combinatorial instance
(E) converge in the settlement language of this paper.
G.3 Docking Boundaries
First, the docking of this appendix is limited to the level of obstruction events; the
concrete structure of each paper’s residue is governed by that paper. Second, the debt
coordinates of each paper are mutually independent, and the debt registration of this
paper neither covers nor replaces the debt registration of each paper. Third, genealogy
docking does not constitute circular reasoning: the existence of each paper’s truncation
event is established by that paper itself, and this paper only registers the shared obstruc-
tion structure. Fourth, the proof responsibility of the main theorem of this paper is not
transferred or diluted by genealogical support.
44
