

<!-- page 1 -->

The Ladder of Truncation G: Categorical
Unification—A Diagonalization Witness of Three
Truncation Traditions in the Category of Sets
Zhou Changzheng, Zhou Ziqing
Email: ziqing-zhou@outlook.com
October 7, 2026
Abstract
Three mutually disjoint mathematical traditions each record different fibers of
the same event: the Cayley–Dickson construction exhibits zero divisors at the sede-
nions; a finite-capacity description system, when faced with a growing state space,
is forced to merge distinguishable states; and a sufficiently strong formal system
cannot express its own truth predicate internally.
This paper gives a category-
theoretic framework that unifies the three as a diagonalization witness in the cate-
gory of sets, and precisely delimits the boundary of the unification. The framework
has five parts. The first part axiomatizes the category of weighted constraint net-
works: objects are weighted networks, morphisms are weight-preserving maps, and
verification of closure under composition is elementary algebra. The second part
gives rigorous constructions of the three towers and the exact identities of their re-
spective witness maps: the inclusion maps of the algebraic tower are all monomor-
phisms, and the truncation witness is the non-injectivity of the left multiplication
operator at the sedenions; the descriptive tower is explicitly constructed from an
alphabet, a description sequence, and a quotient map, and its truncation witness
is the non-injectivity of the description map forced by the pigeonhole principle;
the inclusion translations of the syntactic tower are all monomorphisms, and its
truncation witness is the internal evaluation map negated by Lawvere’s theorem.
The third part is the main theorem: three faithful comparison functors reflect the
three witness events respectively into explicit element constructions in the cate-
gory of sets; the literal form of the first two events is non-diagonal kernel pairs
accommodating wandering kernel pairs, and the literal form of the third event is a
diagonalization witness; the three share the Cantor diagonal schema. The fourth
part is the structural theorem: the rigid kernel theorem (a monotone sequence
of nonnegative integers must stabilize after finitely many steps, a purely ordinal
argument) is proved in full; the functoriality of coalescence in birth-death opera-
tors is proved on the category of partitioned networks, while splitting and rewiring
are registered as explicitly conditionalized propositions. The fifth part gives se-
ries coordinates: each component of this paper is docked one by one back to the
conceptual chain of the six preceding papers A–F, closing the transmission of the
series. The paper distinguishes four knowledge layers: proved theorems, explicit
constructions, machine-checked evidence, and open conjectures; it does not claim
1


<!-- page 2 -->

that the three residues are isomorphic to one another, and locates unity at the level
of the diagonalization event.
Keywords: Truncation; category theory; weight conservation; faithful functor; diago-
nalization; wandering kernel pair; rigid kernel.
1
Introduction: Three Traditions and One Schema
1.1
Parallel Structure
Three research traditions share a set of disturbing parallel structures. Algebraic tradition:
the Cayley–Dickson construction exhibits zero divisors at the sedenions, and Hurwitz’s
classification theorem shows that finite-dimensional real normed division algebras stop
exactly at four. Descriptive tradition: any finite-capacity description system, when faced
with a growing state space, must after finitely many levels be unable to continue distin-
guishing newly added structure. Logical tradition: any sufficiently strong and consistent
formal system cannot express its own truth predicate internally. The literatures of the
three are mutually disjoint, but every attempt to cross the boundary has without excep-
tion invoked resources outside the language of the level.
1.2
The Question of This Paper and an Honest Forewarning
This paper is the G volume of the “Ladder of Truncation” series and undertakes the
categorical closure function: the preceding works A–F respectively treated the unified
criterion of truncation, algebraic hard truncation, spectral gap preservation, geometric
soft truncation, bookkeeping recalculation, and meta-truncation; this paper answers the
series-level question—whether this group of parallels has a precise, provable common root.
The answer is affirmative, and the tools required are standard, but the true form of the
unification is more delicate than the surface conjecture: the identities of the truncation
witness maps in the three traditions are not the same. If the unification is stated as
“the three structure maps fail in the same way,” then it is literally false in the algebraic
and syntactic cases, since the tower maps of both are inclusions and both are monic.
The rigorous main theorem is stated in its true form: the three witness events, under
faithful comparison functors, are reflected as diagonalization witnesses in the category of
sets; unity lies at the level of the schema, not at the level of the kind of map. Section 2
axiomatizes the category of weighted constraint networks; Section 3 rigorously constructs
the three towers and determines the identities of their respective witness maps; Section 4
proves the main theorem; Section 5 proves the rigid kernel theorem; Section 6 gives the
functorial semantics of birth-death operators; Section 7 gives boundaries and honest dec-
larations; Section 8 gives series coordinates, docking each component of this paper back
to the six papers A–F and explaining the concrete points and boundaries of conceptual
transmission; Section 9 is the conclusion. Three disciplines: category-theoretic standard
facts, theorems of this paper, machine-checked evidence, and open conjectures are kept
2


<!-- page 3 -->

in four separate layers; all numerical values are recomputable; it is not claimed that the
three kinds of residues are isomorphic to one another.
2
Axiomatization of the Category of Weighted Con-
straint Networks
2.1
Objects, Morphisms, and Basic Conventions
Definition 2.1 (Weighted constraint network).
A weighted constraint network W is a triple W = (V, E, w), where:
1. V is a finite set of nodes; 2. E is a set of undirected simple edges on V , that is,
each element of E has the form {x, y}, where x, y ∈V , x̸ = y, and no edge is repeated; 3.
w is a positive weight function w : E →(0, ∞); 4. the total weight ∑︁
e∈E w(e) is finite.
Within the axiomatic scope of this paper, the node set is finite and the edge set is
finite, so the condition that the total weight is finite holds automatically. This condition
is retained so that later discussions of parallel edge bundles, rewiring, or more general
multigraph formulations still have an explicit total-weight constraint. The total weight
is a property of the object itself, not an invariant that morphisms must preserve.
If there is no edge between two nodes, its edge weight is stipulated to be zero; if
there is an edge between two nodes, its weight is strictly positive. Objects do not contain
self-loops.
Definition 2.2 (Edge collapse and edge preservation).
Let W = (V, E, w) and W ′ = (V ′, E′, w′) be weighted constraint networks.
Let
fV : V →V ′ be a node map. For each fine edge e = {x, y} ∈E, we prescribe:
1. If fV (x) = fV (y), then e is said to collapse within a block under fV . This fine edge
produces no coarse edge, generates no self-loop, and is not counted in the preimage of
any coarse edge. 2. If fV (x)̸ = fV (y), then {fV (x), fV (y)} ∈E′ is required. In this case
e is said to map to the coarse edge {fV (x), fV (y)}.
Condition 2 is called the edge preservation condition. It guarantees that the node map
does not send a genuine fine edge to a coarse edge that does not exist. Without it, closure
under composition would be destroyed: a fine edge might land, in the first step, on an
edge absent from the intermediate network, but in the second step its endpoints might
be mapped to a genuine coarse edge of the final network, making the weight conservation
after composition inconsistent with step-by-step aggregation.
Definition 2.3 (Weight-conserving map).
Let W = (V, E, w) and W ′ = (V ′, E′, w′) be weighted constraint networks. A mor-
phism f : W →W ′ is a node map fV : V →V ′ satisfying the edge preservation condition
of Definition 2.2, and for every coarse edge e′ = {u′, v′} ∈E′,
w′(e′) =
∑︂
e∈E:f(e)=e′
w(e).
Here f(e) is interpreted according to Definition 2.2: if e = {x, y} and fV (x)̸ = fV (y),
then f(e) = {fV (x), fV (y)}; if fV (x) = fV (y), then e contributes to no coarse edge. The
sum ranges only over those fine edges that map to e′.
3


<!-- page 4 -->

Since w′(e′) > 0 and the right-hand side is a sum of positive numbers, every coarse
edge has at least one preimage fine edge. In other words, under a weight-conserving map,
the coarse edge set is covered by the image of the fine edge set. Fine edges that collapse
within a block do not participate in the weight of any coarse edge, so the total weight
can strictly decrease under a morphism.
Remark 2.4 (Conditional boundaries).
First, the positive-weight condition cannot be weakened to nonnegative weights. If
zero-weight edges were allowed, a coarse edge could have zero weight with empty preim-
age, and the statement “the sum equals the weight” in weight conservation would lose its
constraint on the existence of edges; the standard statements about connected compo-
nents, Laplacian spectral gaps, and rigid kernels would all require separate conventions.
All subsequent arguments in this paper concerning connected components and spectral
gaps depend on positive weights.
Second, the edge preservation condition cannot be omitted. Otherwise closure under
composition fails. Closure under composition is a core axiom of a category and must
be guaranteed by the definition, not merely inferred from the condition “the coarse edge
weight equals the sum of preimage weights.”
Third, collapse within a block generates no self-loop and does not transfer the weight
of an intra-block edge to any coarse edge. This agrees with the convention that the total
weight decreases along a coalescence tower.
Fourth, node surjectivity is not part of the definition of a morphism. A general weight-
conserving map is not required to make V →V ′ surjective. When surjective morphisms
are needed later in the rigid kernel and functoriality of coalescence, they will be declared
separately.
2.2
Verification of the Category Axioms
Proposition 2.5 (Identity morphism).
For every weighted constraint network W = (V, E, w), the identity node map idV :
V →V , together with the identity edge map, constitutes a morphism idW : W →W.
Proof.
Take fV = idV . For any fine edge e = {x, y} ∈E, we have idV (x)̸ = idV (y), and
{idV (x), idV (y)} = {x, y} ∈E, so the edge preservation condition holds. For any coarse
edge e′ = {u, v} ∈E, the only fine edge satisfying f(e) = e′ is e′ itself, because idV
identifies no distinct nodes. Hence
∑︂
e∈E:idW (e)=e′
w(e) = w(e′).
Thus weight conservation holds. The identity morphism exists. QED.
Proposition 2.6 (Closure under composition).
Let f : W →W ′ and g : W ′ →W ′′ both be morphisms.
Then the node map
gV ◦fV : V →V ′′, together with the corresponding edge map, constitutes a morphism
g ◦f : W →W ′′.
Proof.
Write W = (V, E, w), W ′ = (V ′, E′, w′), W ′′ = (V ′′, E′′, w′′). First verify edge preser-
vation. Take any fine edge e = {x, y} ∈E.
4


<!-- page 5 -->

If (gV ◦fV )(x) = (gV ◦fV )(y), then under the composite the edge collapses within
a block, and no coarse edge needs to be produced. If (gV ◦fV )(x)̸ = (gV ◦fV )(y), then
necessarily fV (x)̸ = fV (y). By the edge preservation condition for f, {fV (x), fV (y)} ∈
E′. By the edge preservation condition for g, {gV (fV (x)), gV (fV (y))} ∈E′′. Hence the
composite map satisfies edge preservation.
Next verify weight conservation. Take any coarse edge e′′ = {u′′, v′′} ∈E′′. By weight
conservation for g,
w′′(e′′) =
∑︂
e′∈E′:g(e′)=e′′
w′(e′).
For each e′ satisfying g(e′) = e′′, by weight conservation for f,
w′(e′) =
∑︂
e∈E:f(e)=e′
w(e).
Substituting the second formula into the first gives
w′′(e′′) =
∑︂
e′∈E′:g(e′)=e′′
∑︂
e∈E:f(e)=e′
w(e).
Now examine the fine edges e in the double sum. Since the edge map of f is a function,
each fine edge e corresponds to at most one e′: either e collapses within a block under f,
corresponding to no e′, or e maps to the unique e′ = f(e). Therefore the sets of preimage
fine edges corresponding to different e′ are pairwise disjoint. We may interchange the
order of summation:
w′′(e′′) =
∑︂
e∈E:g(f(e))=e′′
w(e).
Here g(f(e)) is defined only when f(e) exists. If e collapses within a block under f,
then f(e) does not exist, and this fine edge contributes to no e′′. If f(e) exists, then
g(f(e)) is interpreted according to the edge map of g: if it collapses within a block under
g, it contributes nothing; if it maps to a coarse edge, it contributes to that coarse edge.
Hence the right-hand side is exactly the sum of the weights of all fine edges that map to
e′′ under the composite map g ◦f. Thus
w′′(e′′) =
∑︂
e∈E:(g◦f)(e)=e′′
w(e).
The composite map is weight-conserving. QED.
Proposition 2.7 (Associativity and unit laws).
Composition of morphisms satisfies associativity and the unit laws.
Proof.
Associativity: let f : W →W ′, g : W ′ →W ′′, and h : W ′′ →W ′′′ be morphisms. As
node maps, hV ◦(gV ◦fV ) = (hV ◦gV ) ◦fV , because composition of maps between sets
is associative. The edge map is uniquely induced by the node map, so the edge level is
also the same. The weight conservation condition holds for both ways of composing by
Proposition 2.6, so h ◦(g ◦f) and (h ◦g) ◦f are the same morphism.
Unit laws: for any morphism f : W →W ′, we have idW ′ ◦f = f, because the node
maps satisfy idV ′ ◦fV = fV , and the edge maps and weight conservation conditions are
edgewise identical. Similarly f ◦idW = f. QED.
5


<!-- page 6 -->

Theorem 2.8 (Category of weighted constraint networks).
Weighted constraint networks as objects, weight-conserving maps as morphisms, and
identity morphisms and composition of morphisms as defined above constitute a category.
Proof.
The class of objects consists of all weighted constraint networks. For any two objects
W, W ′, the morphism set is given by Definition 2.3. Identity morphisms exist by Propo-
sition 2.5. Closure under composition holds by Proposition 2.6. Associativity and the
unit laws hold by Proposition 2.7. Hence all category axioms are satisfied. QED.
2.3
Well-Definedness of Spectral Theory and Verification Pro-
tocol
Definition 2.9 (Laplacian matrix and spectral gap).
Let W = (V, E, w) be a weighted constraint network with |V | = n. Number the
nodes arbitrarily as 1, 2, . . . , n. Define the weighted degree diagonal matrix D, whose
i-th diagonal entry is
di =
∑︂
j:{i,j}∈E
w({i, j}).
Define the weighted adjacency matrix A, whose entry in row i and column j is
Aij = w({i, j}),
if {i, j} ∈E;
otherwise Aij = 0.
Define the combinatorial Laplacian matrix L = D −A. When n ≥2, arrange the
eigenvalues of L in nondecreasing order as
0 = λ1 ≤λ2 ≤· · · ≤λn.
Call λ2 the spectral gap of W. When n = 1, there is no second-smallest eigenvalue,
and the spectral gap is undefined.
Proposition 2.10 (The spectral gap is well defined).
Under the conditions of Definition 2.1, the Laplacian matrix L is a real symmetric
positive semidefinite matrix of order n, all of whose eigenvalues are real and nonnegative;
when n ≥2, the spectral gap λ2 is well defined.
Proof.
D is diagonal and A is symmetric, so L = D −A is real symmetric. For any real
vector x = (x1, . . . , xn)T,
xTLx =
∑︂
{i,j}∈E
w({i, j})(xi −xj)2.
Since w({i, j}) > 0, the right-hand side is nonnegative, so L is positive semidef-
inite.
A real symmetric matrix has n real eigenvalues by the spectral theorem, and
positive semidefiniteness gives that all eigenvalues are nonnegative. The constant vector
corresponds to eigenvalue 0. After ordering the eigenvalues, λ2 is the second-smallest
eigenvalue and is well defined. QED.
Verification protocol 2.11 (Axioms and spectral gap check on a four-node
chain).
Take the weighted constraint network W0:
6


<!-- page 7 -->

node set V0 = {0, 1, 2, 3};
edge set E0 = {{0, 1}, {1, 2}, {2, 3}};
edge weights w0({0, 1}) = 1, w0({1, 2}) = 2, w0({2, 3}) = 3.
The total weight is 1 + 2 + 3 = 6.
The first coalescence takes the partition π1 = {{0, 1}, {2, 3}}.
By the intra-block
collapse convention, the edges {0, 1} and {2, 3} both collapse within blocks and generate
no self-loops; the only cross-block edge is {1, 2}, with weight 2. This yields the coarse
network W1, whose two nodes correspond to the blocks {0, 1} and {2, 3}, and whose only
coarse edge has weight 2. The total weight changes from 6 to 2.
The second coalescence takes the partition π2 = {{0, 1, 2, 3}}. Now all edges lie in
the same block, and there is no cross-block edge. This yields the one-point network W2,
with no existing edges and total weight 0.
Assemble the Laplacian matrix on W0. In node order 0, 1, 2, 3, the weighted degrees
are d0 = 1, d1 = 1 + 2 = 3, d2 = 2 + 3 = 5, d3 = 3. Hence
L0 =
⎛
⎜
⎜
⎜
⎝
1
−1
0
0
−1
3
−2
0
0
−2
5
−3
0
0
−3
3
⎞
⎟
⎟
⎟
⎠.
The eigenvalues of this matrix are
0, 0.935822, 3.305407, 7.758770.
Therefore the spectral gap is λ2 = 0.935822, registered to six places as 0.9358.
On W1, the coarse edge weight between the two nodes is 2. The Laplacian matrix is
L1 =
(︄
2
−2
−2
2
)︄
.
Its eigenvalues are 0 and 4, and the spectral gap is 4.0000. W2 is a one-point network,
and its spectral gap is undefined.
This parameterized simulation simultaneously checks the following facts: the identity
morphism is weight-conserving on both W0 and W1; the first and second coalescences are
both weight-conserving maps; the composite map W0 →W2 is weight-conserving, and
the weight conservation statement in the second step holds as an empty sum when there
are no existing edges; the total weight along the tower is 6 →2 →0, monotonically non-
increasing. The algorithm is: given the number of nodes, edge weights, and a partition,
first construct the coarse network by intra-block collapse and summation over cross-block
edges, then assemble the Laplacian matrix, and finally perform eigenvalue decomposition
of the real symmetric matrix and take the second-smallest eigenvalue. This procedure
involves only finite matrix assembly and symmetric eigenvalue computation.
Remark 2.12 (Interface with later structures).
The object sequence and morphism sequence in this category provide a common
arithmetic language for the three towers that follow. The closure under composition of
weight-conserving maps guarantees that layer-by-layer aggregation between towers can
be performed step by step or completed in a single composite. The total weight is mono-
tonically nonincreasing under morphisms, but need not be preserved; intra-block collapse
is the only source of decrease in total weight. The quantity “number of connected com-
ponents minus one” is used in the discussion of the rigid kernel; under weight-conserving
7


<!-- page 8 -->

surjections, it forms a monotonically nonincreasing sequence of nonnegative integers.
Coalescence, as a special class of morphisms, has its functoriality proved separately in
the category of partitioned networks. Faithful comparison functors, diagonalization wit-
nesses, and birth–death operators all take the category defined in this section as their
underlying context, and do not change the objects, morphisms, identities, composition,
or spectral gap conventions of this section.
3
Strict Construction of the Three Towers and the
Identity of the Witness Maps
3.1
The Algebraic Tower
Definition 3.1.1 (Cayley–Dickson tower).
For n ≥0, recursively define real algebras An.
Take A0 = R.
For n ≥0, let
An+1 = An × An, with elements written (a, b), where a, b ∈An. Multiplication is defined
by
(a, b)(c, d) = (ac −d∗b, da + bc∗),
where ∗denotes conjugation on An. Conjugation is recursively defined by
(a, b)∗= (a∗, −b).
The norm is defined by
∥(a, b)∥2 = ∥a∥2 + ∥b∥2.
The inclusion map is defined by
ιn : An →An+1,
ιn(a) = (a, 0).
Thus A0 = R, A1 = C, A2 = H, A3 = O, and A4 is the sedenion algebra.
Proposition 3.1.2 (The inclusion is norm-preserving and injective).
For every n ≥0, the inclusion map ιn : An →An+1 is norm-preserving and injective.
Proof.
For any a ∈An,
∥ιn(a)∥2 = ∥(a, 0)∥2 = ∥a∥2 + ∥0∥2 = ∥a∥2.
Hence it is norm-preserving. If ιn(a) = ιn(a′), then (a, 0) = (a′, 0), so a = a′. There-
fore ιn is injective. QED.
Definition 3.1.3 (Left multiplication operator).
For a ∈An, define the left multiplication operator La : An →An by
La(x) = ax.
Proposition 3.1.4 (Divisibility and injectivity in the first four levels).
8


<!-- page 9 -->

For n = 1, 2, 3, An is a finite-dimensional real normed division algebra. Therefore,
for any nonzero a ∈An, the left multiplication operator La is injective, and its operator
norm satisfies ∥La∥= ∥a∥.
Proof.
By Hurwitz’s classification theorem, the finite-dimensional real normed division alge-
bras are exactly R, C, H, O, corresponding respectively to A0, A1, A2, A3. Hence for
n = 1, 2, 3, An is a normed division algebra.
Take nonzero a ∈An. Since An is a division algebra, there exists a multiplicative
inverse a−1. If La(x) = 0, then ax = 0. Multiplying on the left by a−1 gives x = 0. Hence
La is injective.
As for the operator norm, for any ∥x∥≤1, we have ∥La(x)∥= ∥ax∥≤∥a∥∥x∥≤∥a∥,
so ∥La∥≤∥a∥. Taking x = a/∥a∥, we have ∥x∥= 1 and ∥La(x)∥= ∥a · a/∥a∥∥= ∥a∥.
Hence ∥La∥= ∥a∥. QED.
Proposition 3.1.5 (Zero divisors at the sedenions).
In A4 there exist nonzero elements a, b such that
ab = 0
and
ba = 0.
Proof.
Take the standard basis e0, e1, . . . , e15 of A4, where e0 = 1. Multiplication is given
recursively by the Cayley–Dickson doubling formula. Take
a = e1 + e10,
b = e15 −e4.
Using exact integer expansion according to the doubling formula, all coordinates are
−1, 0, or 1. Coordinatewise computation shows that all 16 coordinates of ab are 0, and
all 16 coordinates of ba are also 0. Hence ab = 0 and ba = 0. Both a and b are nonzero.
QED.
Corollary 3.1.6 (The left multiplication operator is not injective at the
sedenions).
On A4, there exists nonzero a such that La is not injective.
Proof.
By Proposition 3.1.5, take nonzero a, b with ab = 0. Then
La(b) = ab = 0 = La(0).
Since b̸ = 0, La is not injective. QED.
Remark 3.1.7 (Witness identity and boundaries of the algebraic tower).
First, the structure maps ιn are all injective, so if truncation were understood as
“failure of the structure map,” it would be literally false at the algebraic tower. The
truncation witness is not the inclusion map, but the non-injectivity of the left multipli-
cation operator La.
Second, the underlying-set forgetful functor U sends La to the map between sets
U(La) : U(A4) →U(A4). This set map is not injective. Its kernel pair
K(U(La)) = {(x, y) | ax = ay}
contains (0, b), and 0̸ = b, so the kernel pair is non-diagonal.
Third, the wandering kernel pair is accommodated in U(La) as follows: take the two-
element set {0, 1} and the collapse map c : {0, 1} →{∗}. Define ι : {0, 1} →A4 by
9


<!-- page 10 -->

ι(0) = 0, ι(1) = b. Then U(La) ◦ι is the constant map 0, so the wandering kernel pair is
accommodated in U(La) via ι.
Fourth, two-sided zero is stronger than what the main theorem requires. The main
theorem only requires that the kernel pair of the left multiplication operator La be non-
diagonal, that is, that there exist nonzero y with ay = 0. Here y = b, with the additional
property ba = 0.
Fifth, the boundary is: the existence of zero divisors depends on the specific definition
of sedenion multiplication; the divisibility of the first four levels is guaranteed by Hurwitz’s
theorem.
It is not claimed here that the geometry of zero divisors is isomorphic to
descriptive capacity or syntactic residue.
3.2
The Descriptive Tower
Definition 3.2.1 (Descriptions and description family).
Fix a state set X, an alphabet A, and |A| = q. Fix a length n ≥1. A description of
length n is a map
d : X →An.
A description family D is a set of descriptions of length n, with |D| ≤M.
Definition 3.2.2 (Induced equivalence and quotient set).
For x, x′ ∈X, define
x ∼D x′
if and only if for all d ∈D, d(x) = d(x′).
This is an equivalence relation. The quotient set is denoted
Wn = X/ ∼D .
Proposition 3.2.3 (The structure map is surjective).
Let Dn be a description family of length n, and let Dn−1 = {π ◦d : d ∈Dn}, where
π : An →An−1 is prefix deletion. Let Wn and Wn−1 be the corresponding quotient sets.
Then there exists a unique map
tn : Wn →Wn−1
such that tn([x]n) = [x]n−1, and tn is surjective.
Proof.
First prove well-definedness. If x ∼Dn x′, then for all d ∈Dn, d(x) = d(x′). Hence for
all d′ ∈Dn−1, there exists d ∈Dn such that d′ = π ◦d. Therefore
d′(x) = π(d(x)) = π(d(x′)) = d′(x′).
Thus x ∼Dn−1 x′. Hence tn is well defined.
Next prove surjectivity. The quotient map X →Wn−1 factors as X →Wn →Wn−1.
Since X →Wn−1 is surjective, Wn →Wn−1 is surjective. QED.
Proposition 3.2.4 (Capacity upper bound).
If |D| ≤M, then
|Wn| ≤qnM.
10


<!-- page 11 -->

Proof.
Define the joint profile
Φ : X →(An)D,
Φ(x) = (d(x))d∈D.
If |D| = m, then
|(An)D| = |An|m = (qn)m = qnm.
Since m ≤M and q ≥1,
qnm ≤qnM.
The equivalence relation ∼D is determined by Φ: x ∼D x′ if and only if Φ(x) = Φ(x′).
Therefore each equivalence class corresponds to a possible profile value in (An)D. The
size of the quotient set does not exceed the size of the profile space:
|Wn| ≤|(An)D| = qnm ≤qnM.
QED.
Remark 3.2.5 (Special cases and boundaries).
First, for the binary alphabet q = 2 and single-symbol length n = 1, the upper bound
is 2M. This is a special case of the general upper bound, not the general form.
Second, the upper bound is generally non-sharp. If the description family has redun-
dancy, or if the joint profile cannot take all values in (An)D, then the quotient set is
strictly smaller than the upper bound.
Third, if q = 1, then qnM is 1, and the quotient set has size at most 1, corresponding
to the case where all states are identified by a unique symbol.
Fourth, if X is empty, the quotient set is empty, and the upper bound holds but has
no substantive content. Usually X is assumed nonempty.
Fifth, the size M of the description family and the size |X| of the state set are
independent parameters.
The capacity upper bound is controlled by the size of the
description family; the truncation event is controlled by the comparison between |X| and
qn.
Proposition 3.2.6 (Truncation witness).
If |X| > qn, then every description d : X →An of length n is non-injective. Hence
there exist distinguishable x̸ = x′ such that d(x) = d(x′).
Proof.
The domain of d has size |X|, strictly larger than the codomain size |An| = qn. By
the pigeonhole principle, d cannot be injective.
Hence there exist x̸ = x′ such that
d(x) = d(x′). QED.
Remark 3.2.7 (Witness identity and boundaries of the descriptive tower).
First, the truncation witness is the non-diagonality of the kernel pair of the description
map d. The kernel pair
K(d) = {(x, x′) | d(x) = d(x′)}
contains (x, x′) with x̸ = x′.
Second, non-injectivity does not depend on the choice of description: as long as
|X| > qn, every description d of length n is non-injective. This is a capacity event, not a
construction error.
11


<!-- page 12 -->

Third, the wandering kernel pair is accommodated in d as follows: take the two-
element set {0, 1} and the collapse map c : {0, 1} →{∗}. Define ι : {0, 1} →X by
ι(0) = x, ι(1) = x′. Then d ◦ι is the constant map, so the wandering kernel pair is
accommodated in d via ι.
Fourth, the information-conservation role: if x and x′ must remain distinguishable
under the other observables of the framework, then this layer of description is judged
illegal, and the descriptive tower is truncated here. This is a framework judgment, not a
purely mathematical theorem.
Fifth, boundary: if |X| ≤qn, then an injective description may exist, and truncation
need not occur. The capacity upper bound qnM does not guarantee truncation; truncation
is triggered by |X| > qn.
3.3
The Syntactic Tower
Definition 3.3.1 (Syntactic tower).
Take a formal system F0 and its extension chain
F0, F1, F2, . . . ,
where Fn+1 = Fn + Con(Fn), that is, one adds a consistency assertion. The structure
map is the inclusion translation
ιn : Fn →Fn+1.
At the level of syntactic objects, ιn is injective.
Definition 3.3.2 (Internal evaluation map).
Let A be the set of sentence codes and Ωthe truth-value object. Assume there exists
an internal evaluation map
ev : A × A →Ω.
Definition 3.3.3 (Weak point-surjectivity).
Call ev weakly point-surjective if for every α : A →Ω, there exists a ∈A such that
ev(a, ·) = α.
That is, fixing the first component and ranging over A induces a surjective family
onto the value-function space ΩA.
Theorem 3.3.4 (Lawvere fixed-point theorem).
In a Cartesian closed category, if ev : A × A →Ωis weakly point-surjective, then
every self-map s : Ω→Ωhas a fixed point.
Proof.
Given s : Ω→Ω. Define α : A →Ωby
α(x) = s(ev(x, x)).
By weak point-surjectivity, there exists a ∈A such that ev(a, ·) = α. Then
ev(a, a) = α(a) = s(ev(a, a)).
Hence ev(a, a) is a fixed point of s. QED.
12


<!-- page 13 -->

Corollary 3.3.5 (No internal evaluation map exists).
Under classical two-valued semantics, take Ωto be the two-element truth-value object
and s to be negation ¬ : Ω→Ω. Negation has no fixed point. By Theorem 3.3.4, a
weakly point-surjective ev does not exist. Hence a formal system cannot express its own
truth predicate internally by a map in the same language.
Proof.
If ev were weakly point-surjective, then negation would have a fixed point, contra-
dicting two-valued semantics. Hence ev does not exist. QED.
Remark 3.3.6 (Relation to G¨odel and Tarski).
First, G¨odel’s first incompleteness theorem is a concrete incarnation of this schema
in the syntactic category: in an arithmetized formal system, weak point-surjectivity is
guaranteed by the representation theorem, the negation map corresponds to “this sen-
tence is not true,” and the theorem yields a fixed-point sentence G that asserts its own
unprovability.
Second, Tarski’s undefinability theorem for the truth predicate is the corollary form:
a formal system cannot express its own truth predicate internally.
Third, historical attribution: the technical theorem is due to G¨odel 1931, the schema
abstraction to Lawvere 1969, and Tarski’s classical formulation precedes Lawvere’s ab-
straction. No new logical theorem is claimed here.
Remark 3.3.7 (Boundary over finite sets).
If A and Ωare finite sets, weak point-surjectivity requires
|A| ≥|Ω||A|.
When Ωis two-valued, |Ω| = 2, requiring
|A| ≥2|A|.
For |A| = 2, 3, 4, the right-hand sides are 4, 8, 16, respectively, all greater than |A|, so
the condition fails. Hence diagonalization has no foothold over finite base sets. Diago-
nalization in the infinite syntactic category is supported by the literature theorem.
3.4
Summary Declaration of the Identities of the Witness Maps
Definition 3.4.1 (Classification of witness-map identities).
The truncation witnesses of the three towers fall into two classes by identity:
1. Non-injectivity events: the left multiplication operator La of the algebraic tower;
the description map d forced by capacity in the descriptive tower. 2. Existence-failure
events: the internal evaluation map ev of the syntactic tower, negated by diagonalization.
Proposition 3.4.2 (Distinction between structure maps and witness maps).
Algebraic tower: the structure maps ιn are all injective; the witness map La is non-
injective at the sedenions.
Descriptive tower: the structure maps tn are prefix deletions and are surjective; the
witness map d is non-injective when |X| > qn.
Syntactic tower: the structure maps ιn are all injective; the witness map ev, if assumed
to exist, leads to contradiction, hence does not exist.
Proof.
13


<!-- page 14 -->

The algebraic tower follows from Proposition 3.1.2 and Corollary 3.1.6. The descrip-
tive tower follows from Proposition 3.2.3 and Proposition 3.2.6.
The syntactic tower
follows from Definition 3.3.1 and Corollary 3.3.5. QED.
Comparison of the three towers and their witness maps (reflected into Set)
Algebraic tower
Descriptive tower
Syntactic tower
Structure maps ιn :
An →An+1 are injective
Witness map La :
A4 →A4 is not injective
Reflected in Set:
non-diagonal ker-
nel pair K(U(La))
Structure maps
tn : Wn →Wn−1
are surjective
Witness map d : X →An
is not injective
when |X| > qn
Reflected in Set: non-
diagonal kernel pair K(d)
Structure maps ιn :
Fn →Fn+1 are injective
Witness map ev :
A × A →Ωdoes not exist
Reflected in Set:
Lawvere diagonaliza-
tion against negation
Legend: blue = algebraic tower, green = descriptive tower, orange = syntactic tower
Figure 1: A compact map-level summary of the identities of the witness maps and how each
event is reflected into the category of sets.
Proposition 3.4.3 (Shared diagonal schema).
The three witness events, under faithful comparison functors, are reflected as explicit
element constructions in the category of sets. The kernel pairs of Events One and Two
are non-diagonal and accommodate wandering kernel pairs; Event Three is witnessed by
the Lawvere diagonal instance. The three share the Cantor diagonal schema.
Proof.
Event One: by Remark 3.1.7, U(La) is non-injective, its kernel pair is non-diagonal,
and the wandering kernel pair is accommodated via ι.
Event Two: by Remark 3.2.7, d is non-injective, its kernel pair is non-diagonal, and
the wandering kernel pair is accommodated via ι.
Event Three: by Theorem 3.3.4 and Corollary 3.3.5, if ev existed, negation would
have a fixed point, a contradiction; this is diagonalization negation.
All three events are conflicts of some map with the diagonal, and the conflicts are
witnessed by explicit elements in the category of sets. QED.
Remark 3.4.4 (Faithfulness of the comparison functors).
The three towers are equipped respectively with comparison functors to the category of
sets. For the algebraic tower, take the underlying-set forgetful functor. For the descriptive
tower, take the identity on quotient sets. For the syntactic tower, take G¨odel coding. All
three are faithful: the underlying-set and identity functors are faithful by construction;
coding is faithful because distinct sentences have distinct codes. That faithful functors
reflect monomorphisms is a standard fact of category theory, but the proof path of the
main theorem is the explicit construction of the three instances and does not invoke this
fact. Here we only record the source of faithfulness and the category-theoretic context.
Remark 3.4.5 (Accurate boundaries of unity).
First, what is unified is the schema, not the kind of map. The first two events are
failures of injectivity, while the third is a failure of existence of a map.
Second, what is unified is not the residue content. The geometry of sedenion zero
divisors, the capacity parameters of the descriptive system, and the set of unprovable
sentences are not isomorphic to one another.
14


<!-- page 15 -->

Third, no equivalence or adjunction between the three towers is established in this
paper. What is established is a faithful reflection channel into a common category, a
relation much weaker than equivalence and therefore much more truthful.
Fourth, convergence is conditionalized, and the universal meta-gap remains open. The
category-theoretic identity of truncation is: a structural declaration that the diagonal is
always present against sufficiently strong maps.
Risks and limitations:
In the algebraic tower, the explicit verification of the existence of zero divisors depends
on the specific basis and doubling formula of sedenion multiplication; a different choice
of basis does not change the existence of zero divisors, but the explicit coordinates will
change. The capacity upper bound qnM of the descriptive tower is a combinatorial upper
bound, not the exact quotient-set size; the exact value depends on the specific values
of the description family.
The finite-set boundary of the syntactic tower shows that
diagonalization has no foothold over finite sets; diagonalization in the infinite syntactic
category is supported by the literature theorem, not by an independent proof in this
paper.
The unity of the three witness events lies at the schema level and does not
constitute object-level isomorphism.
4
Main Theorem: Three Diagonalization Witnesses
4.1
Faithful Comparison Functors
The three towers are equipped respectively with comparison functors to the category of
sets.
Algebraic tower: the objects are the sequence of real algebras A0, A1, A2, A3, A4, and
the structure maps are the natural inclusions ιn : An →An+1. Take the underlying-set
forgetful functor U. U sends each algebra An to its underlying set and sends algebra ho-
momorphisms to their underlying set maps. U is faithful: if two algebra homomorphisms
agree elementwise on the underlying sets, then they are the same algebra homomorphism.
Descriptive tower: the objects are the quotient sets Wn = X/ ∼Dn, and the structure
maps are the surjections tn : Wn →Wn−1 induced by prefix deletion. The quotient set
Wn is already a set, and the structure map tn is already a set map. Take the identity
functor I on quotient sets. I sends Wn to itself and tn to itself. I is faithful: the identity
functor is the identity map on every morphism set.
Syntactic tower: the objects are the sequence of formal systems F0, F1, F2, . . ., and
the structure maps are the inclusion translations ιn : Fn →Fn+1. Take the G¨odel coding
functor G. G sends Fn to the sentence-code set An and sends inclusion translations to
coding maps. G is faithful: if two inclusion translations agree on coding maps, then they
agree as sentence maps, because G¨odel coding is injective.
All three are faithful. Note: that faithful functors reflect monomorphisms is a standard
fact of category theory. Let F be a faithful functor and f a morphism. If F(f) is a
monomorphism, then f is a monomorphism. One-line proof: suppose the composite of f
with u equals the composite of f with v. Applying F gives the composite of F(f) with
F(u) equal to the composite of F(f) with F(v); since F(f) is monic, F(u) = F(v); since
15


<!-- page 16 -->

F is faithful, u = v. This fact is recorded here only to explain the source of faithfulness
and the category-theoretic context. The proof path of the main theorem is the explicit
construction of the three instances and does not invoke this item.
4.2
Wandering Kernel Pairs
Definition 4.2.1 (Wandering kernel pair).
In the category of sets, take the two-element set 2 = {0, 1}, the one-point set 1 = {∗},
and the collapse map c : 2 →1, c(0) = c(1) = ∗. The diagram formed by 2, 1, and c is
called the wandering kernel pair.
Non-diagonal kernel pairs and accommodation of the wandering kernel pair
2 = {0, 1}
X
Y
1 = {∗}
ι
f
c
∃! ¯f
Meaning: f ◦ι is constant if and only if f identifies two distinct elements of X. This is exactly the
condition that the kernel pair K(f) is larger than the diagonal.
Legend: c is the collapse map, ι is an injection witness, and ¯f is the induced constant map.
Figure 2: A diagrammatic reading of the accommodation criterion: K(f) is non-diagonal exactly
when the wandering kernel pair injects into X with constant composite.
Proposition 4.2.2 (Accommodation equivalence).
Let f : X →Y be a set map. The kernel pair of f is strictly larger than the diagonal
if and only if there exists an injection ι : 2 →X such that f ◦ι is a constant map.
Proof.
If the kernel pair is strictly larger than the diagonal, then there exist x, x′ ∈X, x̸ = x′,
with f(x) = f(x′). Define ι : 2 →X by ι(0) = x, ι(1) = x′. Then ι is injective, and f ◦ι
sends both 0 and 1 to f(x), hence is constant.
Conversely, if there exists an injection ι : 2 →X such that f ◦ι is constant, then
ι(0)̸ = ι(1) while f(ι(0)) = f(ι(1)). Hence the kernel pair contains a pair of distinct
elements, so it is strictly larger than the diagonal. QED.
4.3
Main Theorem: Unification of Diagonalization Witnesses
Theorem 4.3.1.
The three witness events, under faithful comparison functors, are each reflected as
explicit element constructions in the category of sets. The kernel pairs of Events One and
Two are non-diagonal and accommodate wandering kernel pairs; Event Three is witnessed
by the Lawvere diagonal instance. The three share the Cantor diagonal schema.
The proof is divided into three events.
16


<!-- page 17 -->

Event One: algebraic.
By the construction of the algebraic tower, in the sedenion algebra A4 there exist
nonzero elements a and b such that ab = 0.
Define the left multiplication operator
La : A4 →A4 by La(x) = ax. The underlying-set forgetful functor U sends La to the set
map U(La) : U(A4) →U(A4).
Since b̸ = 0 and
U(La)(b) = ab = 0 = U(La)(0),
U(La) is not injective. Its kernel pair
K(U(La)) = {(x, y) ∈A4 × A4 : ax = ay}
contains (0, b), and 0̸ = b, so the kernel pair is non-diagonal.
By Proposition 4.2.2, the wandering kernel pair is accommodated in U(La) via the
injection ι : 2 →A4, where ι(0) = 0, ι(1) = b. The explicit element construction is 0 and
b.
Event Two: descriptive.
By the capacity condition of the descriptive tower, if the state-set size |X| is strictly
greater than qn, where q is the alphabet size and n is the description length, then every
description map d : X →An of length n is non-injective. By the pigeonhole principle,
there exist x, x′ ∈X, x̸ = x′, such that d(x) = d(x′).
Under the quotient-set identity functor I, d is sent to itself as a set map. Its kernel
pair
K(d) = {(u, v) ∈X × X : d(u) = d(v)}
contains (x, x′), and x̸ = x′, so the kernel pair is non-diagonal.
By Proposition 4.2.2, the wandering kernel pair is accommodated in d via the injection
ι : 2 →X, where ι(0) = x, ι(1) = x′. Non-injectivity is necessarily given by the pigeonhole
principle and does not depend on the specific construction of the description.
Event Three: syntactic.
Let A be the set of sentence codes and Ωthe truth-value object. Assume there exists
an internal evaluation map ev : A × A →Ω, and that ev is weakly point-surjective: for
every α : A →Ω, there exists a ∈A such that ev(a, ·) = α.
Lawvere’s fixed-point theorem asserts: if ev is weakly point-surjective, then every self-
map s : Ω→Ωhas a fixed point. The proof is as follows. Given s, define α : A →Ωby
α(x) = s(ev(x, x)). By weak point-surjectivity, there exists a ∈A such that ev(a, ·) = α.
Then
ev(a, a) = α(a) = s(ev(a, a)).
Hence ev(a, a) is a fixed point of s.
Take Ωto be the classical two-valued truth-value object and s to be negation ¬ : Ω→
Ω. Under two-valued semantics, negation has no fixed point. Therefore a weakly point-
surjective ev does not exist. Under the coding functor G, the Lawvere diagonalization
construction gives an explicit conflict between the witness sentence and its negation: if
an internal truth predicate existed, then the diagonal instance of negation would have
a fixed point, while under two-valued semantics there is none. The conflict is explicitly
witnessed by a concrete sentence.
17


<!-- page 18 -->

All three events are conflicts of some map with the diagonal, and all conflicts are
witnessed by explicit elements in the category of sets. QED.
4.4
Accurate Boundaries of Unity
First, what is unified is the schema, not the kind of map. The first two events are failures
of injectivity, while the third is a failure of existence of a map. The main theorem states
them according to their true identities, without flattening differences by surface analogy.
Second, what is unified is not the residue content. The geometry of sedenion zero
divisors, the capacity parameters of the descriptive system, and the set of unprovable
sentences are not isomorphic to one another. Any assertion of unity beyond the level of
the diagonalization event is neither established nor needed within the framework of this
paper.
Third, no equivalence or adjunction between the three towers is established in this
paper. What is established is a faithful reflection channel into a common category. This
is a relation weaker than equivalence, and therefore more truthful.
Fourth, finite-instance verification. On finite instances one can check: the algebraic
and descriptive instances both explicitly accommodate wandering kernel pairs; in the
finite form of the syntactic instance, the existence condition for a weakly point-surjective
map requires the base set to be no smaller than the power-set size of the value set. Under
a two-element value set, base-set sizes two, three, and four require sizes at least four,
eight, and sixteen, respectively, all of which fail. Diagonalization has no foothold over
finite sets; diagonalization in the infinite syntactic category is supported by the standard
diagonalization theorem.
Boundaries and limitations. The unity of the main theorem lies at the schema level and
does not claim that the three residues are isomorphic. The explicitness of the algebraic
event depends on the specific basis and doubling formula of sedenion multiplication; a
different choice of basis does not change the existence of zero divisors, but the explicit
coordinates will change. The non-injectivity of the descriptive event is triggered by the
capacity condition; if the state-set size does not exceed qn, truncation need not occur. The
finite form of the syntactic event has no explicit witness; its infinite form is supported by
the standard diagonalization theorem. That faithful functors reflect monomorphisms is a
background fact, and the proof of the main theorem does not invoke it. The faithfulness
of the three comparison functors guarantees that the reflection of each witness event in
the category of sets does not lose the element-level conflict.
5
The Rigid Kernel and the Meta-Gap
5.1
The Rigid Kernel Theorem
This section discusses the evolution of connected components of weighted constraint net-
works under sequences of weight-conserving surjections. By the conventions of the whole
paper, the objects, morphisms, node surjections, edge preservation, weight conservation,
connected components, and rigid-kernel dimension of weighted constraint networks follow
18


<!-- page 19 -->

the definitions of Chapter 2. The networks considered here have nonempty finite node
sets; the empty network does not appear in tower constructions or coalescence sequences.
The rigid-kernel dimension is defined as the number of connected components minus one.
Definition 5.1.1 (Weight-conserving surjective sequence).
Let
W0 →W1 →W2 →· · ·
be a sequence of weighted constraint networks and morphisms. If every morphism
fn : Wn →Wn+1 is a weight-conserving map and its node map is surjective, then the
sequence is called a weight-conserving surjective sequence. A coalescence tower is a special
case of such a sequence: the coalescence map sends each node to its partition block, the
node map is surjective, cross-block edge weights are defined as the sum of preimage fine-
edge weights, and intra-block edges collapse and generate no self-loops, so the coalescence
map is weight-conserving.
Lemma 5.1.2 (The image of a fine connected component lies in a single
coarse connected component).
Let f : W →W ′ be a weight-conserving map. If C is a connected component of W,
then f(C) is contained in some connected component of W ′.
Proof.
Take any x, y ∈C. Since C is connected, there is a fine path
x = x0, e1 = {x0, x1}, x1, e2 = {x1, x2}, . . . , xk = y,
where each ei is an edge of W. For each edge ei = {xi−1, xi}, examine its image. If
f(xi−1) = f(xi), then the image points are the same point in the coarse graph, which
may be regarded as a stay of length 0. If f(xi−1)̸ = f(xi), then by the edge preservation
condition of a weight-conserving map, {f(xi−1), f(xi)} is an edge of W ′. Hence
f(x) = f(x0), f(x1), . . . , f(xk) = f(y)
forms a walk in W ′, allowing adjacent points to be equal. Therefore f(x) and f(y)
lie in the same connected component of W ′. Since x, y were arbitrary, any two points of
f(C) lie in the same connected component of W ′, so f(C) is contained in some connected
component of W ′. QED.
Lemma 5.1.3 (Induced surjection between sets of connected components).
Let f : W →W ′ be a weight-conserving map whose node map is surjective. Then
there exists a map
φ : π0(W) →π0(W ′)
such that for every fine connected component C, φ(C) is the unique coarse connected
component containing f(C). Moreover, φ is surjective.
Proof.
First prove well-definedness. By Lemma 5.1.2, for every fine connected component
C, f(C) is contained in some connected component of W ′. Since connected components
of W ′ are pairwise disjoint, the coarse connected component containing f(C) is unique.
Define φ(C) to be that unique coarse connected component.
Next prove surjectivity. Take any coarse connected component C′. Since the node
map is surjective, C′ is nonempty, so choose v′ ∈C′. By surjectivity, there exists v ∈V
19


<!-- page 20 -->

such that f(v) = v′. Let C be the fine connected component containing v. By Lemma
5.1.2, f(C) is contained in some coarse connected component. Since f(v) = v′ ∈C′,
that coarse connected component must be C′. Hence φ(C) = C′. Therefore every coarse
connected component lies in the image of φ, so φ is surjective. QED.
Theorem 5.1.4 (Rigid kernel theorem).
Along any weight-conserving surjective sequence, the number of connected compo-
nents is monotonically nonincreasing. Therefore the rigid-kernel dimension forms a mono-
tonically nonincreasing sequence of nonnegative integers and must stabilize after finitely
many steps.
Proof.
Let the sequence be
W0 →W1 →W2 →· · ·
with each fn : Wn →Wn+1 weight-conserving and node-surjective. By Lemma 5.1.3,
for each n there exists a surjection
φn : π0(Wn) →π0(Wn+1).
Surjectivity means that the cardinality of the image set does not exceed the cardinality
of the domain set, that is,
|π0(Wn+1)| ≤|π0(Wn)|.
Let cn = |π0(Wn)| be the number of connected components. Then cn+1 ≤cn, so cn is
monotonically nonincreasing.
The rigid-kernel dimension is defined by rn = cn −1. Hence
rn+1 = cn+1 −1 ≤cn −1 = rn.
Thus rn is monotonically nonincreasing. Since every network has a nonempty node
set, the number of connected components satisfies cn ≥1, so rn ≥0.
Therefore rn
is a monotonically nonincreasing sequence of nonnegative integers.
A monotonically
nonincreasing sequence of nonnegative integers either stays constant or strictly decreases
by at least 1 each time; the initial value r0 is finite, so after at most r0 strict decreases it
can no longer decrease and must stabilize after finitely many steps. QED.
Remark 5.1.5 (Form and boundaries of the theorem).
First, the correct general form of the theorem is “monotonically nonincreasing,” not
“constant.” Cross-component coalescence can make two distinct fine connected compo-
nents fall into the same coarse connected component. For example, let the fine network
have two connected components {0, 1} and {2}, where {0, 1} has an edge and {2} is
isolated; take the partition {{0, 2}, {1}}. Then in the coarse network there is a cross-
block edge between the two blocks, and the coarse graph is connected. The number of
connected components drops from 2 to 1, and the rigid-kernel dimension drops from 1 to
0. Hence the “constant” reading fails.
Second, the node-surjectivity condition cannot be omitted. If the node map is not
surjective, the coarse network may contain isolated nodes with no preimage, and the
number of connected components may increase. For example, let the fine network be a
single point and the coarse network be two nodes with no edge, with the map sending
the fine point to one of the coarse points; the other coarse point has no preimage. The
20


<!-- page 21 -->

fine network has 1 connected component, while the coarse network has 2, so the number
of components increases. Hence surjectivity is a necessary condition for the theorem.
Third, the edge preservation condition cannot be omitted. If a fine edge were allowed
to map to a nonexistent coarse edge, both closure under composition and step-by-step
aggregation would fail, and the connectedness of the image of a connected component
could not be guaranteed.
Fourth, coalescence is a special case of a weight-conserving surjection. The node map
of a coalescence map is surjective, cross-block edge weights are defined as the sum of
preimage fine-edge weights, and intra-block edges collapse and generate no self-loops.
Therefore along a coalescence tower the number of connected components is monotoni-
cally nonincreasing, and the rigid-kernel dimension stabilizes after finitely many steps.
Fifth, in the explicit spectral computation of the four-node chain, the fine-network
spectral gap is 0.935822, and the coarse-network spectral gap is 4.0000; the spectral gap
expands along coalescence. The direction of the spectral gap depends on the encoding
and metric conventions; the ordinal stability of the rigid kernel does not change with
these conventions. This observation limits any framework-level statement whose content
is the direction of the spectral gap: the direction of the spectral gap is a property of
the encoding and metric, while the ordinal stability of the rigid kernel is the encoding-
invariant structural quantity.
5.2
Meta-Gap Convergence
This section discusses the convergence behavior of the spectral gap sequence in a conform-
ing refinement tower. The conclusion is stated as a conditional theorem, whose premise
is the conforming refinement assumption. The universal meta-gap and the cross-domain
normalization identity are registered as open conjectures and are not included in proved
content.
Definition 5.2.1 (Conforming refinement tower).
Let V0 ⊂V1 ⊂V2 ⊂· · · be a sequence of finite-dimensional function spaces, each Vn
equipped with a symmetric positive semidefinite bilinear form an and a mass form mn.
The sequence is called a conforming refinement tower if:
1. each level Vn+1 is a refinement of Vn, that is, Vn is a subspace of Vn+1; 2. coarse
basis functions are exactly reproduced in the fine space, that is, functions in Vn can be
represented as linear combinations of basis functions in Vn+1, with coefficients given by
the conforming embedding; 3. the discrete spectral gap λn is defined as the smallest
positive eigenvalue of the generalized eigenvalue problem an(u, v) = λmn(u, v), or as the
corresponding second-smallest eigenvalue according to the specific boundary conditions.
Theorem 5.2.2 (Spectral gap convergence of a conforming refinement tower,
conditional).
In a conforming refinement tower, if each level is a conforming refinement of the
previous level and coarse basis functions are exactly reproduced in the fine space, then
the spectral gap sequence λn is monotonically decreasing; under the well-posedness of the
model problem it has a lower bound, hence converges.
Proof sketch.
The conforming embedding gives a subspace nesting Vn ⊂Vn+1. For symmetric posi-
tive semidefinite forms, the min–max principle gives: if the subspaces are nested, then the
k-th discrete eigenvalue is monotonically nonincreasing. Hence the spectral gap sequence
21


<!-- page 22 -->

λn is monotonically nonincreasing, that is, monotonically decreasing or constant. A lower
bound requires the well-posedness of the model problem as a premise: for the symmet-
ric positive semidefinite model problem under discussion (on a one-dimensional interval,
−u′′ = λu, Dirichlet boundary), the continuous eigenvalue problem is well posed, its
eigenvalues are nonnegative, and by the variational characterization of the Rayleigh quo-
tient the discrete eigenvalues are uniformly no smaller than the corresponding continuous
eigenvalues. Under this premise, a lower bound holds. A monotonically nonincreasing
real sequence with a lower bound must converge. QED.
Remark 5.2.3 (Numerical simulation and algorithm).
In the one-dimensional model problem, take the negative second-derivative operator
on an interval; its first eigenvalue is exactly the square of π, approximately 9.869604401.
Use conforming hat-function refinement. Let the number of interior points be n, and
let the step size be h = 1/(n + 1). The stiffness matrix K is tridiagonal, with diagonal
entries 2/h and subdiagonal entries −1/h; the mass matrix M is tridiagonal, with diagonal
entries 2h/3 and subdiagonal entries h/6. Solve the generalized eigenvalue problem
Kv = λMv,
and take the smallest eigenvalue. For interior point counts n = 4, 8, 16, 32, 64, the
discrete spectral gap approximations are:
10.198390, 9.970221, 9.897724, 9.877061, 9.871526.
The sequence is monotonically decreasing and approaches the square of π from above.
The algorithm is: given the number of interior points n, assemble the tridiagonal stiffness
matrix and mass matrix, call a symmetric generalized eigenvalue decomposition, take the
smallest eigenvalue, and record and compare values of adjacent levels. This procedure
involves only finite matrix assembly and symmetric generalized eigenvalue computation,
and does not depend on external data sources.
Remark 5.2.4 (Direction qualification and universality qualification).
First, the convergence direction depends on the encoding convention. Within a fixed
encoding, the spectral gap of a conforming refinement tower decreases monotonically and
converges to the continuous limit; but when comparing across encodings, the convergence
direction may change. What is invariant across encodings is the convergence order and
the limit value.
Second, the universal meta-gap has no definitional basis. Under the same indexing,
there is no common normalization scale between the one-dimensional interval discretiza-
tion spectral gap 9.8715 and the combinatorial spectral gap 0.0096 of the 64-th order
one-dimensional torus (cycle graph C64), where 0.0096 = 2 −2 cos(2π/64). Therefore the
cross-domain normalization identity has no proof at this stage, and even the definition
of a common normalization scale does not exist. The universal meta-gap is registered as
an open conjecture and does not enter proved content.
Third, the conditional boundary of the meta-gap convergence theorem lies in the
conforming refinement assumption. If the refinement is not conforming, or if coarse basis
functions cannot be exactly reproduced in the fine space, then the subspace nesting and
the monotonicity argument from the min–max principle do not apply, and the convergence
conclusion requires separate analysis.
Risks and limitations.
22


<!-- page 23 -->

The rigid kernel theorem is a proved conclusion, and its validity depends on three con-
ditions: node surjectivity, edge preservation, and weight conservation. Node surjectivity
guarantees that every coarse connected component is hit by the image of at least one
fine connected component; edge preservation guarantees that the image of a fine path is
still a walk in the coarse graph; weight conservation guarantees that coarse edge weights
agree with the sum of preimage fine-edge weights. None of the three can be omitted.
The theorem guarantees only that the number of connected components is monotonically
nonincreasing, not that it strictly decreases; the number of stabilizing steps is controlled
by the initial rigid-kernel dimension.
Meta-gap convergence is a conditional conclusion.
The conforming refinement as-
sumption, the continuous lower bound given by the well-posedness of the model problem,
and the min–max principle together support convergence.
The numerical simulation
demonstrates monotone decrease approaching the continuous limit under a fixed encod-
ing, but the simulation itself is not a proof. The universal meta-gap and the cross-domain
normalization identity remain open and do not constitute proved content. The direction
of the spectral gap depends on the encoding and metric, while the ordinal stability of the
rigid kernel does not depend on these conventions.
6
Functorial Semantics of Birth–Death Operators
6.1
Functoriality of Coalescence
Definition 6.1.1 (Category of partitioned networks).
A partitioned network is a pair (W, π), where W = (V, E, w) is a weighted constraint
network and π is a partition of V , that is, a family of pairwise disjoint nonempty subsets
of V whose union is V . The blocks of the partition π are called partition blocks.
A morphism between partitioned networks h : (W, π) →(W ′, π′) is a weight-conserving
map h : W →W ′ satisfying the partition compatibility condition: for every block B ∈π,
there exists a block B′ ∈π′ such that h(B) ⊆B′. That is, h maps every source partition
block into some target partition block.
Definition 6.1.2 (Coalescence).
Let (W, π) be a partitioned network. The coalescence cπ sends (W, π) to the quotient
network (Wπ, ππ), where:
1. the node set Vπ is the set of partition blocks π; 2. for any two distinct blocks
B, C ∈π, if there exists a fine edge e = {x, y} ∈E with x ∈B and y ∈C, then {B, C}
is an edge of Wπ; 3. the weight of the coarse edge {B, C} is defined by
wπ({B, C}) =
∑︂
e={x,y}∈E:x∈B,y∈C or x∈C,y∈B
w(e).
That is, the cross-block edge weight is the sum of all fine-edge weights whose endpoints
lie respectively in the two blocks.
4. Intra-block edges, that is, fine edges whose endpoints lie in the same partition
block, collapse and generate no self-loops, and are not counted in any coarse edge weight.
23


<!-- page 24 -->

5. ππ is the one-block partition, that is, the node set of the quotient network itself forms
a single block.
Theorem 6.1.3 (Functoriality of coalescence).
Coalescence is a functor on the category of partitioned networks. That is:
1. for every partitioned network (W, π), coalescence cπ is an object map on it; 2. for
every partition-compatible weight-conserving map h : (W, π) →(W ′, π′), there exists an
induced map ¯h : (Wπ, ππ) →(W ′
π′, π′
π′) making the following diagram commute:
W
h−→
W ′
↓cπ
↓cπ′
Wπ
¯h−→
W ′
π′
3. the induced map ¯h is weight-conserving and partition-compatible; 4. identities and
composites are preserved.
Proof.
First define ¯h. For every block B ∈π, by the partition compatibility condition there
exists a block B′ ∈π′ such that h(B) ⊆B′. Define ¯h(B) = B′. We must verify well-
definedness: if two blocks B′
1, B′
2 ∈π′ both contain h(B), then since blocks of π′ are
pairwise disjoint and h(B) is nonempty, B′
1 = B′
2. Hence ¯h is well defined.
Next prove weight conservation. Take any coarse edge {B′, C′} ∈E′
π′. By the defini-
tion of coalescence,
w′
π′({B′, C′}) =
∑︂
e′={x′,y′}∈E′:x′∈B′,y′∈C′ or x′∈C′,y′∈B′
w′(e′).
For each such e′, by weight conservation for h,
w′(e′) =
∑︂
e∈E:h(e)=e′
w(e).
Substituting gives
w′
π′({B′, C′}) =
∑︂
e′:crosses B′,C′
∑︂
e:h(e)=e′
w(e).
Interchange the order of summation. A fine edge e appears in the double sum if and
only if h(e) is an edge crossing B′ and C′. By partition compatibility, h(e) crosses B′ and
C′ if and only if e crosses some pair of blocks B, C, where ¯h(B) = B′ and ¯h(C) = C′.
Therefore
w′
π′({B′, C′}) =
∑︂
e∈E:¯h(e) crosses B′,C′
w(e).
By the definition of coalescence, the right-hand side is exactly the aggregation under
¯h of the sum of all fine-edge weights crossing B, C in wπ. Hence ¯h is weight-conserving.
Partition compatibility follows directly from the definition of ¯h: ¯h sends blocks to
blocks.
Identities and composites. The induced map of the identity morphism id : (W, π) →
(W, π) is ¯id : Wπ →Wπ, which is obviously weight-conserving. For a composite h ◦g, we
have (h ◦g) = ¯h ◦¯g, because the two sides act identically on blocks. Hence coalescence
preserves identities and composites. QED.
24


<!-- page 25 -->

Remark 6.1.4 (Elementary nature of the proof).
The proof of Theorem 6.1.3 consists entirely of rearrangements of finite sums and
index-set characterizations, and uses no mathematics beyond finite summation.
The
interchange of the order of the two aggregations corresponds to the bookkeeping operation
“first aggregate within blocks, then aggregate along the fibers of h.” The functoriality of
coalescence is therefore a proved conclusion and does not depend on universal properties
of fiber products or higher category-theoretic tools.
Remark 6.1.5 (Interface with the rigid kernel theorem).
The coalescence map cπ is a weight-conserving surjection: its node map is surjective,
edge preservation holds, cross-block edge weights are defined as the sum of preimage
fine-edge weights, and intra-block edges collapse.
Therefore the rigid kernel theorem
of Chapter 5 applies to coalescence towers: along a coalescence tower the number of
connected components is monotonically nonincreasing, and the rigid-kernel dimension
stabilizes after finitely many steps. The explicit computation of the four-node chain gives
a spectral gap 0.935822 →4.0000, but the direction of the spectral gap depends on the
encoding and metric; the ordinal stability of the rigid kernel does not depend on these
conventions.
6.2
Splitting and Rewiring
Splitting and rewiring are inverse and lateral operations to coalescence. This section
registers them as conditional propositions, with premises and conclusions explicitly listed.
The reason for their conditional status is that verifying the functoriality of splitting and
rewiring requires a complete unfolding of the universal properties of fiber products, which
goes beyond elementary bookkeeping. The proof of coalescence does not exempt splitting
and rewiring from verification.
Proposition 6.2.1 (Conditional proposition for splitting).
Premises:
(P1) Node expansion. A node v is selected, its constraint-type set is decomposed
into a disjoint union, and v is expanded into several nodes, each carrying one class of
constraints.
(P2) Edge-weight distribution. Each edge weight associated with v is decomposed into
the sum of corresponding components for the expanded nodes, and the network formed
by each component satisfies weight conservation.
(P3) Functoriality carrier. For each object satisfying P1 and P2, an expansion is cho-
sen, and for each partition-compatible weight-conserving map an induced map is chosen
whenever the expansion exists in the image.
Conclusion: on the full subcategory consisting of objects and maps satisfying P1–P3,
splitting constitutes an endofunctor, and the commutative diagram with the forgetful
functor commutes.
Accurate explanation of conditional status. P1 and P2 are purely data conditions
and are explicitly listed. The conclusion holds for any choice satisfying P1–P3. The part
independent of the specific choice is functoriality; the part depending on the choice is
the functor carrier itself. What must be supplied to upgrade this to a theorem: well-
definedness of the induced map (the characterization of the condition in P3) and preser-
vation of partition compatibility. Their verification requires a complete unfolding of the
universal properties of fiber products, which goes beyond elementary bookkeeping, so the
25


<!-- page 26 -->

conditional registration is retained.
Proposition 6.2.2 (Conditional proposition for rewiring).
Premises:
(Q1) The node set, partition, and edge set remain unchanged.
(Q2) Edge-weight redistribution: the weight of each edge remains unchanged; when
replacing a single edge by a parallel edge bundle is allowed, the total edge weight for each
node pair remains unchanged. Preserving only the weighted degree of each node is not
a sufficient condition: the space of degree-preserving redistributions is the cycle space of
the graph, and a nontrivial one exists if and only if the graph contains a cycle.
Conclusion: the identity node map induces a weight-conserving isomorphism if and
only if the weight of every edge remains unchanged edgewise; in the multigraph for-
mulation, if and only if the total edge weight for every node pair remains unchanged.
More general rewiring, that is, rewiring with a variable edge set, can be extended to an
endofunctor, provided that for each object a rewiring rule is chosen and that this rule
commutes with partition-compatible weight-conserving maps.
Accurate explanation of conditional status. The first part of the conclusion is an
edgewise reading and can be verified directly. The second part remains conditional for the
same reason as Proposition 6.2.1: fiber-product bookkeeping is needed to verify naturality.
The proof of coalescence does not exempt splitting and rewiring from verification.
Remark 6.2.3 (Necessity and counterexample for condition Q2).
Preserving only the weighted degree of each node is not a sufficient condition for weight
conservation. Take the four-node cycle graph with nodes 0, 1, 2, 3 and edges {0, 1}, {1, 2},
{2, 3}, {3, 0}, all with weight 1. Every node has weighted degree 2. Redistribute as
w′({0, 1}) = 1 + t,
w′({1, 2}) = 1 −t,
w′({2, 3}) = 1 + t,
w′({3, 0}) = 1 −t.
For any t, the weighted degree of every node is still 2:
node 0: w′({0, 1}) + w′({3, 0}) = (1 + t) + (1 −t) = 2;
node 1: w′({0, 1}) + w′({1, 2}) = (1 + t) + (1 −t) = 2;
node 2: w′({1, 2}) + w′({2, 3}) = (1 −t) + (1 + t) = 2;
node 3: w′({2, 3}) + w′({3, 0}) = (1 + t) + (1 −t) = 2.
The total weight remains unchanged, still 4. But when t̸ = 0, the identity node map
does not satisfy weight conservation: for example, the only preimage of edge {0, 1} is
itself, and its weight in the coarse network is 1 + t, while in the fine network it is 1, so
they are unequal. Hence preserving only weighted degree is not a sufficient condition.
The space of degree-preserving redistributions is characterized by the cycle space of
the graph: all edge-weight distributions preserving every node’s weighted degree form
the kernel of the incidence matrix, whose dimension equals the number of edges minus
the number of nodes plus the number of connected components. A nontrivial degree-
preserving redistribution exists if and only if the graph contains a cycle. The four-node
cycle graph contains one cycle, and the kernel space has dimension 1, in agreement with
the one-parameter family (1 + t, 1 −t, 1 + t, 1 −t).
Remark 6.2.4 (Interface with the main theorem).
The first part of the conditional rewiring proposition agrees with edgewise weight
conservation, so it can be docked with the capacity event of the descriptive tower in the
main theorem: the truncation witness of the descriptive tower is the non-injectivity of the
description map, whose non-diagonal kernel pair accommodates a wandering kernel pair.
26


<!-- page 27 -->

The cycle-space characterization of rewiring provides a relaxation structure of weight-
conserving maps at the level of edge weights, but does not change the schema-level unity
conclusion of the main theorem. The conditional status of splitting and rewiring does not
hinder the proved functoriality of coalescence, nor the monotone nonincrease conclusion
of the rigid kernel theorem.
6.3
Docking with the Main Theorem
The generation mechanisms of the three types of truncation acquire a unified descriptive
form in the operator language.
Algebraic truncation is the operator-level expression of the irreversibility of coales-
cence. The left multiplication operator La is non-injective at the sedenions, its kernel
pair is non-diagonal, and it accommodates a wandering kernel pair. The underlying-set
forgetful functor sends La to a non-injective map between sets.
Descriptive truncation is the capacity-level expression of the resolution limit of coales-
cence. When the state-set size exceeds the alphabet size raised to the description length,
the pigeonhole principle forces the description map to be non-injective, its kernel pair
is non-diagonal, and it accommodates a wandering kernel pair. Under the quotient-set
identity functor, this non-injectivity is necessarily given by the capacity event.
Self-referential truncation is the failure of rewiring to close in the diagonal direction.
If the internal evaluation map exists and is weakly point-surjective, then Lawvere’s fixed-
point theorem forces every self-map of the truth-value object to have a fixed point; taking
negation gives a contradiction. Hence the internal evaluation map does not exist. Un-
der the G¨odel coding functor, the diagonalization construction gives an explicit conflict
between the witness sentence and its negation.
The three formulations share the same arithmetic sentence: where the kernel pair
of a weight-conserving map deviates from the diagonal. This docking is a unification
at the reading level and does not constitute any object-level isomorphism. Algebraic
residue, descriptive residue, and syntactic residue are not isomorphic to one another;
this paper does not claim equivalence or adjunction among the three. Unity lies at the
diagonalization schema level, and the three witness events are reflected under faithful
comparison functors as explicit element constructions in the category of sets.
Risks and limitations. The functoriality of coalescence is a proved conclusion, and
its proof is finite-sum rearrangement and index-set characterization.
The conditional
propositions for splitting and rewiring remain in registered status, and upgrading them
to theorems requires a complete unfolding of the universal properties of fiber products.
The cycle-space characterization of rewiring gives a complete algebraic description of
degree-preserving redistribution, but the functoriality of general rewiring still requires a
naturality verification. The unity of the three types of truncation in the operator language
is at the reading level and does not constitute an object-level isomorphism. The direction
of the spectral gap depends on the encoding and metric, while the ordinal stability of the
rigid kernel does not depend on these conventions.
27


<!-- page 28 -->

7
Boundaries of Unity and Honest Declarations
7.1
Input Boundaries of the Main Theorem
The proof of the main theorem is based on explicit verification of three instances, not on
abstract preliminary facts.
Algebraic instance: there exist nonzero zero divisors in the sedenion algebra. Take
nonzero elements a and b such that ab = 0. The left multiplication operator La satisfies
La(b) = 0 = La(0), and b̸ = 0, so La is not injective. Its kernel pair contains (0, b),
so the kernel pair is non-diagonal. The underlying-set forgetful functor sends La to a
non-injective map between sets, explicitly accommodating a wandering kernel pair.
Descriptive instance: when the state-set size exceeds the alphabet size raised to the
description length, the pigeonhole principle necessarily forces every description map of
length n to be non-injective. There exist distinguishable x and x′ identified by the same
description word, and the kernel pair contains (x, x′), so the kernel pair is non-diagonal.
Under the quotient-set identity functor, this non-injectivity is sent to itself as a set map,
explicitly accommodating a wandering kernel pair.
Syntactic instance: the Lawvere diagonalization construction gives an explicit conflict
between the witness sentence and its negation.
If the internal evaluation map exists
and is weakly point-surjective, then every self-map of the truth-value object has a fixed
point; taking negation gives a contradiction. Hence the internal evaluation map does not
exist. Under the G¨odel coding functor, this conflict is explicitly witnessed by a concrete
sentence.
The three comparison functors—the underlying-set forgetful functor, the quotient-set
identity functor, and the G¨odel coding functor—are all faithful. Faithfulness guaran-
tees that the reflection of the witness events in the category of sets does not lose the
element-level conflict. That faithful functors reflect monomorphisms is a standard fact
of category theory: if a faithful functor F makes F(f) a monomorphism, then f is a
monomorphism. This fact is recorded here only as background consistency. The proof
path of the main theorem is the explicit construction of the three instances and does not
invoke the reflection of monomorphisms.
The organizational contribution of this paper is to clarify the identities of the three
witness maps and to organize the three events into a common reflection channel in the
category of sets.
The input boundary is therefore three explicit instances plus three
faithful comparison functors, not an abstract reflection theorem.
Boundary note: the faithfulness of the comparison functors is used to guarantee the
reliability of the reflection channel, but is not used to prove the existence of the three
witness events. The existence of the three witness events is given respectively by zero
divisors, the pigeonhole principle, and Lawvere’s theorem. If the reflection of monomor-
phisms by faithful functors were misread as a proof dependency of the main theorem, it
would confuse “the organization of the reflection channel” with “the construction of the
witness events.”
Risks and limitations: the explicit zero divisors of the algebraic instance depend on
the specific basis and doubling formula of sedenion multiplication; a different choice of
basis does not change the existence of zero divisors, but the explicit coordinates will
change. The truncation of the descriptive instance is triggered by the capacity condition;
if the state set does not exceed the capacity threshold, truncation need not occur. The
finite form of the syntactic instance has no explicit witness; the infinite form is supported
28


<!-- page 29 -->

by the standard diagonalization theorem.
7.2
Restatement of the Difference in Witness Identities
The three truncation witnesses fall into two classes by identity.
The first class consists of non-injectivity events: the left multiplication operator of
the algebraic tower is non-injective at the sedenions; the capacity of the descriptive tower
forces the description map to be non-injective. The second class consists of existence-
failure events: the internal evaluation map of the syntactic tower, if assumed to exist,
leads to contradiction, hence does not exist.
The kernel pairs of the first two events are non-diagonal and accommodate wandering
kernel pairs. The third event is witnessed by the Lawvere diagonal instance. The three
share the Cantor diagonal schema: each is a conflict of some map with the diagonal, and
all conflicts are witnessed by explicit elements in the category of sets.
The main theorem unifies the diagonalization schema, not the kind of map. If the
unity were stated as “the three structure maps fail in the same way,” it would be literally
false in the algebraic and syntactic cases: the tower structure maps of both are inclusions
and are injective. The rigorous statement is: the three witness events, under faithful
comparison functors, are reflected as diagonalization witnesses in the category of sets.
Unity lies at the schema level.
Boundary note: any reading claiming literal isomorphism of the three exceeds the
framework of this paper. The three residues—the geometry of sedenion zero divisors, the
capacity parameters of the descriptive system, and the set of unprovable sentences—are
not isomorphic to one another. This paper does not establish equivalence or adjunction
among the three towers, but only a faithful reflection channel into a common category.
This is a relation weaker than equivalence, and therefore much more truthful.
Risks and limitations:
if the difference in witness identities is ignored and non-
injectivity events are conflated with existence-failure events, one obtains an overly strong
and literally false unity statement. If schema-level unity is misread as object-level iso-
morphism, one exceeds proved content.
7.3
Conditional Boundary of the Meta-Gap Theorem
Meta-gap convergence is stated as a conditional theorem. In a conforming refinement
tower, if each level is a conforming refinement of the previous level and coarse basis
functions are exactly reproduced in the fine space, then the spectral gap sequence is
monotonically decreasing and has a lower bound, hence converges. The conforming re-
finement assumption is the premise of the convergence statement. If the refinement is not
conforming, or if coarse basis functions cannot be exactly reproduced in the fine space,
then the subspace nesting and the monotonicity argument from the min–max principle
do not apply, and the convergence conclusion requires separate analysis.
The universal meta-gap and the cross-domain normalization identity are registered
as open conjectures. Current evidence shows: the one-dimensional interval discretiza-
tion spectral gap decreases monotonically within a fixed encoding and approaches the
continuous limit; but under the same indexing, there is no common normalization scale
between the one-dimensional interval discretization spectral gap and the combinatorial
spectral gap 0.0096 of the 64-th order one-dimensional torus (cycle graph C64).
The
29


<!-- page 30 -->

cross-domain normalization identity has no proof at this stage, and even the definition
of a common normalization scale does not exist. Therefore the universal meta-gap does
not enter proved content.
Boundary note:
the numerical simulation of meta-gap convergence demonstrates
monotone decrease and approach behavior under a fixed encoding, but the simulation
itself is not a proof. The convergence direction depends on the encoding convention;
what is invariant across encodings is the convergence order and the limit value. The
universal meta-gap remains an open conjecture, with an explicit restart condition: give
at least one normalization quantity that is well defined on both towers and invariant in
both the refinement direction and the graph-size direction, or construct a pair of towers
for which this normalization quantity can be compared.
Risks and limitations: if the conditional theorem is treated as an unconditional theo-
rem, the conforming refinement assumption is ignored. If numerical simulation is treated
as proof, evidence and theorem are confused. If the convergence direction under a fixed
encoding is treated as a cross-encoding invariant, an overly strong conclusion is obtained.
7.4
Boundaries of Birth–Death Operators
The functoriality of coalescence has been proved on the category of partitioned net-
works. The proof is finite-sum rearrangement and index-set characterization: a partition-
compatible weight-conserving map induces a quotient map, the quotient map is weight-
conserving, and identities and composites are preserved. Coalescence is a special case
of weight-conserving surjection, so the rigid kernel theorem applies: along a coalescence
tower the number of connected components is monotonically nonincreasing, and the rigid-
kernel dimension stabilizes after finitely many steps.
Splitting and rewiring are registered as explicit conditional propositions. The premises
of splitting include node expansion, edge-weight distribution, and functoriality carrier.
The premises of rewiring include that the node set, partition, and edge set remain un-
changed, and the edge-weight redistribution condition: the weight of each edge remains
unchanged; when replacing a single edge by a parallel edge bundle is allowed, the to-
tal edge weight for each node pair remains unchanged. Preserving only the weighted
degree of each node is not a sufficient condition for weight conservation. The space of
degree-preserving redistributions is the cycle space of the graph, and a nontrivial one
exists if and only if the graph contains a cycle. More general rewiring can be extended
to an endofunctor, provided that a rewiring rule is chosen and that this rule commutes
with partition-compatible weight-conserving maps. This part remains conditional be-
cause fiber-product bookkeeping is needed to verify naturality. The proof of coalescence
does not exempt splitting and rewiring from verification.
Boundary note: the unity of the three types of truncation in the operator language
is at the reading level and does not constitute an object-level isomorphism. Algebraic
truncation is the operator-level expression of the irreversibility of coalescence, descriptive
truncation is the capacity-level expression of the resolution limit of coalescence, and self-
referential truncation is the failure of rewiring to close in the diagonal direction. The
three formulations share the same arithmetic sentence: where the kernel pair of a weight-
conserving map deviates from the diagonal.
Risks and limitations: if conditional propositions are treated as proved theorems, one
exceeds the proof status. If reading-level unity is misread as object-level isomorphism,
30


<!-- page 31 -->

one exceeds the framework. The direction of the spectral gap depends on the encoding
and metric, while the ordinal stability of the rigid kernel does not depend on these
conventions.
7.5
Corroborative Status of Cases
Hurwitz’s classification, the geometry of sedenion zero divisors, Lawvere’s fixed-point
theorem, G¨odel’s first incompleteness theorem, and Tarski’s undefinability theorem for
the truth predicate are all facts established in the literature. Their use in this paper is
limited to corroboration and assembly.
Hurwitz’s classification supports the divisibility of the first four levels of the algebraic
tower. The geometry of zero divisors supports the non-injectivity of the left multiplication
operator at the sedenions. Lawvere’s theorem supports the diagonalization construction
of the syntactic tower. G¨odel’s theorem and Tarski’s theorem support the concrete in-
carnation and corollary form of syntactic truncation.
Boundary note: this paper does not claim a new algebraic classification theorem, a
new logical theorem, or a new zero-divisor structure. The organizational contribution of
this paper is to clarify the identities of the three witness maps and to organize the three
events into a common reflection channel in the category of sets. Historical attribution
must be accurate: the technique of the arithmetic fixed-point lemma is due to G¨odel
1931, the schema abstraction to Lawvere 1969, and Tarski’s classical formulation of the
undefinability theorem precedes Lawvere’s abstraction. The three share the same diagonal
chain, rather than the literal order of logical implication in the original literature.
Risks and limitations: if facts established in the literature are misread as newly proved
theorems of this paper, the contribution is exaggerated. If the shared schema is misread
as a logical implication relation, the historical division of labor is confused. The use of
the literature in this paper is limited to corroboration and assembly and does not exceed
the established scope of the literature.
8
Series Coordinates: Transmission Docking of the
Six Papers A–F
8.1
The Position of This Paper in the Series
This paper is the G volume of the “Ladder of Truncation” series and undertakes the
categorical closure function: to organize the truncation events scattered across the three
traditions in the preceding works into a single faithful reflection channel in the category
of sets. Closure is not summary. Each preceding work proved one truncation event; this
paper answers the series-level question: whether these events are instances of the same
schema. The answer is Theorem 4.3.1: the three witness events share the Cantor diagonal
schema, and unity lies at the schema level rather than the level of the kind of map. The
docking of this paper with the six preceding works is registered item by item as follows.
The nature of docking falls into four classes: conceptual transmission, meaning that a
31


<!-- page 32 -->

concept from a preceding work enters the proved chain of this paper; model transmission,
meaning that the model framework of a preceding work enters the conditional or machine-
checked content of this paper; method transmission, meaning that the bookkeeping and
registration method standards of a preceding work enter the machine-check protocols
and risk-registration formats of this paper, contributing to the protocol layer but not
the object layer; reading level, meaning that only a reading isomorphism exists, entering
neither the proved chain nor the protocol layer. Registration follows the order of preceding
works A to F.
8.2
Master Table of Transmission Coordinates
First, the category of weighted constraint networks and weight-conserving maps (Chapter
2) docks with Paper A (Zhou and Zhou, 2026A): Paper A gives a unified criterion for hard
truncation, soft truncation, and meta-truncation; this paper translates the “truncation
event” in the criterion into the identity problem of witness maps (Definition 3.4.1), and
further translates it into a diagonalization witness in the category of sets. Nature of
docking: conceptual transmission.
Second, the algebraic tower and sedenion zero divisors (3.1) dock with Paper B (Zhou
and Zhou, 2026B): Paper B proves the paradigm of hard truncation inside algebraic
objects, from Hurwitz’s theorem to G2 rigid anchoring; this paper reflects it through
the underlying-set forgetful functor as a non-injectivity witness in the category of sets.
Nature of docking: conceptual transmission.
Third, the conforming refinement tower and meta-gap convergence (5.2) dock with
Paper C (Zhou and Zhou, 2026C): Paper C establishes spectral gap preservation and
regularity boundaries; its second-order convergence framework for elliptic operator dis-
cretization provides the model problem and matrix-assembly conventions for the numer-
ical simulation in Remark 5.2.3 of this paper; Theorem 5.2.2 remains conditional in this
paper and does not inherit proved status from Paper C. Nature of docking: model trans-
mission.
Fourth, the capacity event of the descriptive tower (3.2) docks with Paper D (Zhou
and Zhou, 2026D): Paper D demonstrates the method of making the resolution limit of
geometric soft truncation explicit through explicit construction and exact volume arith-
metic; the descriptive tower of this paper is its discrete counterpart, and the quotient-set
construction is carried out according to the same explicitness standard. Nature of dock-
ing: reading level; no object isomorphism is claimed.
Fifth, the machine-check protocols and bookkeeping discipline (Appendix A) dock
with Paper E (Zhou and Zhou, 2026E): the bookkeeping recalculation method of Paper
E and the machine-check protocols of this paper share the same bookkeeping standard—
explicit registration, independent recomputation, coordinate refinement; this standard
also runs through the risk and limitation statements of the chapters of this paper. Nature
of docking: method transmission.
Sixth, the syntactic tower and honest stratification (3.3, Chapter 7) dock with Pa-
per F (Zhou and Zhou, 2026F): Paper F establishes meta-truncation and the non-self-
bootstrapping of the rule ladder, and registers logical constants, epistemic virtues, and
value homeostasis in a three-layer rigid architecture; the three-layer stratification of this
paper into proved theorems, conditional propositions, and open conjectures (9.2) is the
corresponding form of that architecture in the management of the knowledge status of
32


<!-- page 33 -->

this paper. Nature of docking: conceptual transmission.
8.3
Operationalization of Conceptual Transmission
Landing point of the unified criterion of Paper A: the classification of witness-map iden-
tities in Chapter 3 (Definition 3.4.1) and the schema-level unity in Chapter 4. The three
types of truncation in the criterion acquire their respective witness forms in this paper:
hard truncation corresponds to non-injectivity of the left multiplication operator and
non-injectivity of the description map, while meta-truncation corresponds to the exis-
tence failure of the internal evaluation map. The three converge in the main theorem
into the same arithmetic sentence: where the kernel pair deviates from the diagonal.
Landing point of the hard-truncation paradigm of Paper B: the reference to Hurwitz’s
classification in Proposition 3.1.4, the explicit construction of zero-divisor existence in
Proposition 3.1.5, and the doubling-formula verification protocol in Appendix B.1. The
explicitness standard of Paper B is retained verbatim in this paper: all coordinate asser-
tions can be recomputed digit by digit by exact integer arithmetic.
Landing point of spectral gap preservation of Paper C: the conforming refinement
condition of Definition 5.2.1 and the model problem of Remark 5.2.3—the discretization
of the negative second-derivative operator on a one-dimensional interval, the assembly
conventions for the stiffness and mass matrices, and the simulation record of monotone
decrease approaching the continuous limit.
Landing point of geometric soft truncation of Paper D: the quotient-set construction
of Definition 3.2.2 as a discrete explicitization of the resolution limit. This docking is
limited to the reading level, as registered in 8.2; this paper does not claim an object-level
map between the quotient set of the descriptive tower and the geometric configuration of
Paper D.
Landing point of bookkeeping recalculation of Paper E: the three convention state-
ments in Appendix A (coalescence generates no self-loops, total-weight convention, spectral-
gap convention) and the review guidance.
The debt-transmission style of coordinate
refinement—renaming, explicit constants complete, failed attempts archived—appears in
this paper as the registration format of the risk and limitation paragraphs of each chapter.
The contribution of method transmission stops at the protocol layer: the machine-check
protocols inherit the bookkeeping standard, but every numerical value in Appendix A is
still re-registered by the independent assembly conventions of this paper, and no specific
reading is inherited from Paper E.
Landing point of the three-layer rigid architecture of Paper F: the four-layer boundary
declarations of Chapter 7 (7.1 input boundary, 7.2 difference in witness identities, 7.3
conditional boundary, 7.4 boundary of birth–death operators) and the three-layer list in
the conclusion (9.2). The corresponding reading of the non-self-bootstrapping of the rule
ladder in this paper is: the statement of unity must be given in its true form (schema
rather than kind of map), and an overly strong statement is literally false in both the
algebraic and syntactic cases.
8.4
Transmission Boundaries
First, the direction of transmission is one-way conceptual descent: concepts and book-
keeping methods of the preceding works enter this paper, and this paper does not retroac-
33


<!-- page 34 -->

tively rewrite any conclusion of the preceding works. If a component of this paper con-
flicts with a statement in a preceding work, the conflict is registered rather than silently
rewritten; there is currently no such conflict registration.
Second, Paper D is at the reading level, and Paper E is method transmission; neither
enters the proved chain of this paper. The docking registration in 8.2 has marked the
nature of each docking item, and the boundary declarations of Chapter 7 are not relaxed
by the docking.
Third, the next link in series transmission is open: after this paper establishes the
reflection channel, the truncation events of Papers A–F can be reindexed in the same
categorical language. This reindexing is subsequent work and does not constitute proved
content of this paper.
Risks and limitations: the “concept from preceding work” column in 8.2 is recorded
according to the titles and public registration of each paper, and details are governed by
the original texts of each paper; if the preceding works are later revised, this table will be
updated in sync with the series version. The registration in the docking table does not
constitute a re-proof of the conclusions of the preceding works, and the proved status of
the preceding works is independent in each case.
9
Conclusion
9.1
Main Conclusions
On the axiomatic framework of the category of weighted constraint networks, this paper
gives a unified explanation of the truncation events of the three towers.
A weighted
constraint network has as objects finite node sets, positive-weight edge sets, and positive
weight functions, and has weight-conserving maps as morphisms. A weight-conserving
map requires edge preservation and satisfies, for each coarse edge, that the coarse edge
weight equals the sum of the weights of all its preimage fine edges. Identity morphisms and
closure under composition are verified directly by rearrangement of finite sums, and the
spectral gap is defined by the second-smallest eigenvalue of the combinatorial Laplacian
matrix. This category provides a common arithmetic language for the three towers that
follow.
The strict constructions of the three towers clarify the true identities of the witness
maps. The structure maps of the algebraic tower are natural inclusions, all injective; the
truncation witness falls on the left multiplication operator. In the sedenion algebra there
exist nonzero elements a and b such that ab = 0, so the left multiplication operator La
is not injective, and its kernel pair contains (0, b) and is non-diagonal. The descriptive
tower is explicitly constructed from a state set, an alphabet, a description family, and
a quotient set. If the state-set size exceeds the alphabet size raised to the description
length, then the pigeonhole principle necessarily forces every description map of length
n to be non-injective, and its kernel pair is non-diagonal. The structure maps of the
syntactic tower are inclusion translations, all injective; the truncation witness is the
internal evaluation map negated by diagonalization. If the internal evaluation map exists
and is weakly point-surjective, then Lawvere’s fixed-point theorem forces every self-map
34


<!-- page 35 -->

of the truth-value object to have a fixed point; taking negation gives a contradiction, so
the internal evaluation map does not exist.
The main theorem completes the unification at the schema level. The three witness
events, under faithful comparison functors, are each reflected as explicit element con-
structions in the category of sets. The kernel pairs of the algebraic and descriptive events
are non-diagonal and explicitly accommodate wandering kernel pairs; the syntactic event
is witnessed by the Lawvere diagonal instance. The three share the Cantor diagonal
schema: each is a conflict of some map with the diagonal, and all conflicts are witnessed
by explicit elements in the category of sets. The accurate boundary of unity is: what
is unified is the schema, not the kind of map; the first two events are failures of injec-
tivity, while the third is a failure of existence of a map; the three residue contents are
not isomorphic to one another; no equivalence or adjunction among the three towers is
established by this paper, only a faithful reflection channel into a common category.
The rigid kernel theorem is proved in full by a purely ordinal argument. Along any
weight-conserving surjective sequence, the number of connected components is monoton-
ically nonincreasing. The proof relies on three points: the image of a fine connected
component lies in a single coarse connected component; node surjectivity guarantees that
every coarse connected component is hit by the image of some fine connected component;
therefore there is an induced surjection between sets of connected components, and the
number of components in the image does not exceed the number in the domain. Hence the
rigid-kernel dimension forms a monotonically nonincreasing sequence of nonnegative in-
tegers and must stabilize after finitely many steps. This argument involves no asymptotic
analysis, does not depend on the direction of the spectral gap, and does not depend on
specific encoding conventions. Coalescence is a special case of weight-conserving surjec-
tion, so along a coalescence tower the number of connected components is monotonically
nonincreasing, and the rigid-kernel dimension stabilizes after finitely many steps.
As for birth–death operators, coalescence is a functor on the category of partitioned
networks. The proof is finite-sum rearrangement and index-set characterization: a partition-
compatible weight-conserving map induces a quotient map, the quotient map is weight-
conserving, and identities and composites are preserved. Splitting and rewiring are regis-
tered as explicit conditional propositions. The premises of splitting include node expan-
sion, edge-weight distribution, and functoriality carrier; the premises of rewiring include
that the node set, partition, and edge set remain unchanged, and the edge-weight redis-
tribution condition. Preserving only the weighted degree of each node is not a sufficient
condition for weight conservation; the space of degree-preserving redistributions is the
cycle space of the graph, and a nontrivial one exists if and only if the graph contains a
cycle. More general rewiring can be extended to an endofunctor, provided that a rewiring
rule is chosen and that this rule commutes with partition-compatible weight-conserving
maps. This part remains conditional because fiber-product bookkeeping is needed to
verify naturality. The proof of coalescence does not exempt splitting and rewiring from
verification.
Section 8 has given the series coordinates: every component of this paper is docked
back to the six preceding papers A–F, and the nature of docking is registered under
three classes—conceptual transmission, model transmission, and reading level—closing
the series transmission chain at the conceptual level.
35


<!-- page 36 -->

9.2
Proved, Conditional, and Open
Proved content is divided into three layers. The first layer is the category axioms: the
objects, morphisms, identities, closure under composition, associativity, and unit laws of
the category of weighted constraint networks. The second layer is the explicit construc-
tion of the three witness events: the algebraic event is given by sedenion zero divisors,
the descriptive event by the pigeonhole principle, and the syntactic event by Lawvere’s
theorem and G¨odel coding. The third layer is the structural theorems: the rigid kernel
theorem is proved by a purely ordinal argument; the functoriality of coalescence is proved
on the category of partitioned networks. The schema-level unity of the main theorem lies
above these three layers of proved content; its input is three explicit instances and three
faithful comparison functors, and it does not invoke the background fact that faithful
functors reflect monomorphisms.
Conditional content includes two items. First, meta-gap convergence: in a conforming
refinement tower, if each level is a conforming refinement of the previous level and coarse
basis functions are exactly reproduced in the fine space, then the spectral gap sequence
is monotonically decreasing and has a lower bound, hence converges. This conclusion
presupposes the conforming refinement assumption and the well-posedness of the model
problem; if the refinement is not conforming, or if coarse basis functions cannot be exactly
reproduced, then the convergence conclusion requires separate analysis. Second, functori-
ality of splitting and rewiring: the two are registered as explicit conditional propositions,
and upgrading them to theorems requires a complete unfolding of the universal properties
of fiber products.
Open content includes the universal meta-gap and the cross-domain normalization
identity. Current evidence shows that the one-dimensional interval discretization spec-
tral gap decreases monotonically within a fixed encoding and approaches the continuous
limit; but under the same indexing, there is no common normalization scale between the
one-dimensional interval discretization spectral gap and the combinatorial spectral gap
0.0096 of the 64-th order one-dimensional torus (cycle graph C64). The cross-domain
normalization identity has no proof at this stage, and even the definition of a common
normalization scale does not exist. Therefore the universal meta-gap remains an open
conjecture. The structural isomorphism problem of the three residues is registered as an
explicit non-goal: this paper does not establish an isomorphism among the geometry of
sedenion zero divisors, the capacity parameters of the descriptive system, and the set of
unprovable sentences. In addition, the reindexing of the truncation events of Papers A–F
in the reflection channel of this paper is registered as subsequent series work and does
not enter the proved content of this paper.
9.3
Risks and Limitations
First, the explicitness of the algebraic event depends on the specific basis and doubling
formula of sedenion multiplication. A different choice of basis does not change the exis-
tence of zero divisors, but the explicit coordinates will change. This paper does not claim
novelty for the zero-divisor pair itself, but only its witness status in the main theorem.
Second, the truncation of the descriptive event is triggered by the capacity condition.
If the state-set size does not exceed the alphabet size raised to the description length,
truncation need not occur. The capacity upper bound is a combinatorial upper bound,
not the exact quotient-set size; the exact value depends on the specific values of the
36


<!-- page 37 -->

description family.
Third, the finite form of the syntactic event has no explicit witness. Over a finite base
set, the existence condition for a weakly point-surjective map requires the base set to be
no smaller than the power-set size of the value set; under a two-element value set, base-set
sizes two, three, and four require sizes at least four, eight, and sixteen, respectively, all
of which fail. Therefore diagonalization has no foothold over finite sets. Diagonalization
in the infinite syntactic category is supported by the standard diagonalization theorem,
not by an independent proof in this paper.
Fourth, the numerical simulation of meta-gap convergence demonstrates monotone
decrease and approach behavior under a fixed encoding, but the simulation itself is not a
proof. The convergence direction depends on the encoding convention; what is invariant
across encodings is the convergence order and the limit value. The universal meta-gap
remains open and does not enter proved content.
Fifth, the direction of the spectral gap depends on the encoding and metric, while
the ordinal stability of the rigid kernel does not depend on these conventions.
This
paper limits any framework-level statement whose content is the direction of the spectral
gap, and does not misread spectral-gap expansion or convergence direction under a fixed
encoding as a cross-encoding invariant.
Truncation thus acquires its category-theoretic identity: not an accidental endpoint
of a hierarchical system, but a structural declaration that the diagonal is always present
against sufficiently strong maps. The true form of unity is schema unity rather than unity
of the kind of map, a faithful reflection channel rather than equivalence or adjunction,
and a clear stratification into proved structural theorems, conditional propositions, and
open conjectures.
The following rulings hold: the last digits of the numerical values in Appendix A are
registered by exact values; the rewiring proposition in Appendix E takes edgewise weight
conservation as its accurate form and supplements it with a cycle-space characterization;
the references are checked one by one under unified numbering, with year and page status
registered according to verifiable information. The remaining appendix content is self-
consistent with the main text and is listed directly.
References
Mac Lane, Categories for the Working Mathematician (2nd ed., 1998). Supported asser-
tions: faithful functors reflect monomorphisms; pullback characterization of kernel pairs.
Status: consistent.
Ad´amek–Herrlich–Strecker, Abstract and Concrete Categories (1990). Supported as-
sertions: background on concrete categories and forgetful functors. Status: consistent.
Fiedler (1973). Supported assertion: Laplacian spectral gap as algebraic connectivity.
Status: consistent.
Chung (1997). Supported assertion: spectral theory of graph Laplacians. Status:
consistent.
Bollob´as (1998). Supported assertion: standard treatment of spectra and random
walks. Status: consistent.
37


<!-- page 38 -->

Shannon (1948). Supported assertion: information-theoretic background for finite-
capacity descriptions. Status: consistent.
Baez (2002). Supported assertion: Cayley–Dickson construction and the geometry of
zero divisors. Status: consistent.
Hurwitz (1898). Supported assertion: classification of normed division algebras. Sta-
tus: consistent (Nachr. Ges. Wiss. G¨ottingen 1898, 309–316).
Moreno (1998). Supported assertion: zero-divisor structure of the sedenions. Status:
volume and issue consistent (third series, vol. 4, no. 1); page numbers doubtful: both 13–
27 and 13–28 appear in secondary literature. Suggestion: verify page numbers against the
original journal PDF, or list the preprint arXiv:q-alg/9710013 in parallel as a verifiable
fallback.
Lawvere (1969). Supported assertion: unification of the fixed-point theorem and the
diagonal argument. Status: consistent (LNM 92, 134–145).
G¨odel (1931). Supported assertion: original source of diagonalization, first incom-
pleteness theorem. Status: consistent (Monatsh. Math. Phys. 38, 173–198).
Tarski.
Supported assertion: undefinability of the truth predicate.
Status: year
recorded as 1935/1936 (German version published in Studia Philosophica vol. 1, 261–405;
Polish original 1933). English translation in Tarski 1956, Logic, Semantics, Metamathe-
matics, 152–278.
Biss–Dugger–Isaksen, “Large Annihilators in Cayley–Dickson Algebras,” Communi-
cations in Algebra 36 (2008), 632–664. Supported assertion: background on large anni-
hilators in Appendix B. Status: consistent (preprint arXiv:math/0511691 available).
Cawagas (2004). Supported assertion: sedenion algebra structure and zero divisors.
Status: consistent (Discussiones Mathematicae: General Algebra and Applications 24,
251–265).
Zhou–Zhou, The Ladder of Truncation A (2026). Supported assertion: transmission
of the unified criterion for hard truncation, soft truncation, and meta-truncation in the
series coordinates of Chapter 8. Status: consistent (Zenodo DOI verifiable).
Zhou–Zhou, The Ladder of Truncation B (2026). Supported assertion: docking of the
algebraic hard-truncation paradigm and G2 rigid anchoring in the series coordinates of
Chapter 8. Status: consistent (Zenodo DOI verifiable).
Zhou–Zhou, The Ladder of Truncation C (2026). Supported assertion: docking of
spectral gap preservation and the discretization framework in the series coordinates of
Chapter 8. Status: consistent (Zenodo DOI verifiable).
Zhou–Zhou, The Ladder of Truncation D (2026). Supported assertion: reading-level
docking of geometric soft truncation in the series coordinates of Chapter 8.
Status:
consistent (Zenodo DOI verifiable).
Zhou–Zhou, The Ladder of Truncation E (2026). Supported assertion: docking of
the bookkeeping recalculation method in the series coordinates of Chapter 8. Status:
consistent (Zenodo DOI verifiable).
Zhou–Zhou, The Ladder of Truncation F (2026). Supported assertion: docking of
meta-truncation and the three-layer rigid architecture in the series coordinates of Chapter
8. Status: consistent (Zenodo DOI verifiable).
38


<!-- page 39 -->

Appendix A: Machine-Check Protocols and Results
A.0 Convention Statements
Convention one (coalescence generates no self-loops). A coalescence map retains only
edges crossing partition blocks; intra-block edges are not mapped to self-loops and are
discarded directly.
Convention two (total weight). The total weight of a network equals the sum of the
weights of all existing edges, excluding self-loops. Under this protocol, self-loops do not
exist.
Convention three (spectral gap). The spectral gap means the second-smallest eigen-
value of the combinatorial Laplacian matrix.
The Laplacian matrix is assembled as
L = D −A, where D is the weighted degree diagonal matrix and A is the weighted
adjacency matrix.
Convention four (rigid-kernel dimension). The rigid-kernel dimension equals the num-
ber of connected components minus one.
Under these conventions, all numerical values of Machine Check One remain at their
registered values, and the total weight along the tower decreases as 6 →2 →0.
A.1 Machine Check One:
Axiom Verification of the Weight-
Conserving Coalescence Tower
Object: four-node chain, nodes 0, 1, 2, 3, edge weights w(0, 1) = 1, w(1, 2) = 2, w(2, 3) =
3, total weight 6.
First coalescence: partition {{0, 1}, {2, 3}}. The only cross-block edge is (1, 2), with
weight 2; the intra-block edges (0, 1) and (2, 3) are discarded. The coarse network has
total weight 2.
Second coalescence: partition {{0, 1, 2, 3}}. There is no cross-block edge. Total weight
0.
Item-by-item confirmation:
(i) Identity morphism is weight-conserving: trivially true.
(ii) Composite conservation: in the first step, the only preimage of the coarse edge
of weight 2 is the fine edge (1, 2), whose weight sum is 2, so conservation holds; in the
second step there is no existing edge, and the conservation statement holds as an empty
sum.
(iii) Total weight along the tower: 6 →2 →0, monotonically decreasing, with direc-
tion guaranteed by Conventions one and two.
(iv) Spectral gap: the fine-network Laplacian matrix is a fourth-order matrix, assem-
bled in node order 0, 1, 2, 3 as
⎛
⎜
⎜
⎜
⎝
1
−1
0
0
−1
3
−2
0
0
−2
5
−3
0
0
−3
3
⎞
⎟
⎟
⎟
⎠.
Its eigenvalues are 0, 0.935822, 3.305407, 7.758770. The spectral gap is 0.9358. The
exact characteristic polynomial is λ4 −12λ3 + 36λ2 −24λ. The exact value of the fourth
39


<!-- page 40 -->

eigenvalue is 7.758770483 . . ., registered to six places as 7.758770.
The coarse-network Laplacian matrix is a second-order matrix:
(︄
2
−2
−2
2
)︄
.
Its eigenvalues are 0 and 4, and the spectral gap is 4.0000.
(v) Rigid-kernel dimension: all three networks are connected, each has one component,
and each kernel dimension is 0, constant. This constant value is compatible with the
monotone nonincrease form of the rigid kernel theorem.
Protocol: manually assemble the matrix and then call a symmetric eigenvalue decom-
position; this involves only matrix assembly and eigenvalue computation.
A.2 Machine Check Two: Finite-Instance Verification of Diago-
nalization Witnesses
Algebraic instance: the quotient map from the integers to the quotient modulo 4 identifies
0 and 4 while 0 is not equal to 4, so the kernel pair is non-diagonal; the accommodation
map sends the two elements of the wandering kernel pair to 0 and 4, respectively.
Descriptive instance: state set {0, 1, 2, 3}, alphabet {0, 1}, length 1; the description
map d sends 0 and 1 to the same symbol, so the kernel pair is non-diagonal.
Finite form of the syntactic instance: let the value set Ωbe two-valued. The existence
of a weakly point-surjective map ev requires the family of value functions {ev(a, ·) : a ∈
A} to cover all 2|A| functions, so the necessary condition is that |A| be no smaller than
2|A|. For |A| = 2, 3, 4, the necessary conditions are sizes at least 4, 8, 16, respectively, all
of which fail. Diagonalization has no foothold over finite base sets; diagonalization in the
infinite syntactic category is supported by the standard diagonalization theorem.
Protocol: closed-form arithmetic and finite enumeration.
A.3 Machine Check Three: Spectral Gap Behavior of Conform-
ing Refinement Towers and Current Normalization Status
Model problem: the first eigenvalue problem for the negative second-derivative oper-
ator on a one-dimensional interval, with exact value the square of π, approximately
9.869604401.
Discretization: n interior points, step size h = 1/(n + 1); the stiffness matrix K is
tridiagonal with diagonal 2/h and subdiagonal −1/h; the mass matrix M is tridiagonal
with diagonal 2h/3 and subdiagonal h/6; solve the generalized eigenvalue problem Kv =
λMv and take the smallest eigenvalue.
Results: for n = 4, 8, 16, 32, 64, the discrete spectral gaps are
10.198390, 9.970221, 9.897724, 9.877061, 9.871526,
monotonically decreasing and approaching the exact value from above. The spectral
gap convergence of the conforming refinement tower is confirmed by the machine check,
with direction downward.
40


<!-- page 41 -->

Current status of cross-domain normalization: under the same indexing, there is no
common normalization scale between the one-dimensional interval discretization spectral
gap 9.8715 and the combinatorial spectral gap 0.0096 of the 64-th order one-dimensional
torus (cycle graph C64); the universal meta-gap has no definitional basis and is registered
as an open conjecture.
Protocol: sparse matrix assembly and symmetric generalized eigenvalue decomposi-
tion.
Review guidance.
Machine Checks One and Three involve only matrix assembly
and eigenvalue computation; Machine Check Two is closed-form arithmetic and finite
enumeration; any standard numerical environment executing the above protocols should
reproduce the registered values digit by digit. In particular, the exact value of the fourth
eigenvalue in Machine Check One is 7.758770483 . . ., registered to six places as 7.758770.
Appendix B: Explicit Witness Objects
B.1 Explicit Zero-Divisor Pair for the Algebraic Instance
Take the standard basis e0, . . . , e15 of the sedenion algebra S, where e0 = 1, and multipli-
cation is given recursively by the Cayley–Dickson doubling formula: an element of order
2n is written (a, b), with a, b of order n, and the product is
(a, b)(c, d) = (ac −d∗b, da + bc∗),
with conjugation recursively defined by
(a, b)∗= (a∗, −b).
The basis vectors are numbered in the inorder numbering of the doubling tree: e1
is the complex imaginary unit, e1, e2, e3 form the quaternion subalgebra, and e1, . . . , e7
form the octonion subalgebra.
Proposition. Let a = e1 + e10 and b = e15 −e4. Then a is nonzero, b is nonzero, and
ab = 0, ba = 0.
Verification protocol. Perform exact integer arithmetic expansion according to the
above doubling formula: the sedenion multiplication table is obtained by one doubling
from the octonion multiplication table, and the octonion table is obtained by one doubling
from the quaternion table; the expansion depth is 4, and all coordinates are −1, 0, or 1.
Coordinatewise expansion gives that all 16 coordinates of ab are 0, and similarly for ba.
Three further pairs of the same type are also verified to be zero:
(e1 + e10)(e5 + e14) = 0,
(e1 + e10)(e13 −e6) = 0,
(e1 + e10)(e7 + e12) = 0,
with both left and right orders zero.
Two remarks. First, two-sided zero is stronger than what the main theorem requires:
the main theorem only requires that the kernel pair of the left multiplication operator
41


<!-- page 42 -->

La be non-diagonal, that is, that there exist nonzero y with ay = 0; here y = b, with the
additional property ba = 0. Second, such two-term zero-divisor pairs are already recorded
in the literature. The contribution of this appendix is to give a machine-checkable explicit
verification protocol and its witness status in the main theorem, and it does not claim
novelty for the pair itself.
Docking with the main theorem. La is not injective: its kernel contains the one-
dimensional subspace spanned by b. The wandering kernel pair, with 0 and b as the
identified pair of elements, is accommodated in the kernel pair of La: send the two
elements of the wandering kernel pair to 0 and b in S, respectively; they have the same
image under La.
B.2 Minimal Explicit Scenario for the Descriptive Instance
Take state set X = {0, 1, 2}, alphabet A = {0, 1}, and description length n = 1. Since
|X| = 3 is greater than qn = 2, by the pigeonhole principle every description map d must
have distinguishable x, x′ identified by the same symbol. Explicitly take d(0) = d(1) = 0,
d(2) = 1; then the identified pair is 0 and 1. The capacity event does not depend on the
construction of d: no matter how d is chosen, the pigeonhole principle necessarily gives at
least one pair of identified states. Information-conservation role: if states 0 and 1 must
remain distinguishable under the other observables of the framework, then this layer of
description is judged illegal, and the descriptive tower is truncated here.
B.3 Explicitness Status of the Syntactic Instance
The witness object of the syntactic instance is “the nonexistent map is negated by diag-
onalization”: the assumption that the internal evaluation map ev exists leads to contra-
diction. This witness cannot be made explicit over a finite base set: Machine Check Two
has verified that, under a two-element value set, a finite base set does not satisfy the ex-
istence condition for a weakly point-surjective map; the premise of the contradiction does
not hold at all in a finite domain, so diagonalization has no foothold in a finite syntactic
category. Therefore the explicitness of the syntactic instance is mediated by literature
theorems, and its complete derivation chain is given in Appendix D. This appendix does
not claim an explicit construction for the syntactic instance beyond the literature.
Appendix C: Categorical Preliminaries
This appendix collects the standard category-theoretic facts cited in the main text, all
with complete proofs, so that the proof of the main theorem is fully self-contained.
C.1 Faithful Functors Reflect Monomorphisms
Proposition. Let F be a faithful functor and f a morphism. If F(f) is a monomorphism,
then f is a monomorphism.
42


<!-- page 43 -->

Proof. Suppose f ◦u = f ◦v. Applying F gives F(f) ◦F(u) = F(f) ◦F(v). Since
F(f) is monic, F(u) = F(v). Since F is faithful, u = v. QED.
Source: Mac Lane 1998, Section I.5.
C.2 Pullback Characterization of Kernel Pairs
Proposition. Let the category have pullbacks. The kernel pair of a morphism f is the
pullback K(f) of f along itself, equipped with two projections. In the category of sets,
K(f) is the equivalence relation {(x, x′) : f(x) = f(x′)} induced by f.
Proof sketch. The defining property of the pullback is exactly that any pair of maps
satisfying f ◦g = f ◦h factors uniquely through K(f), which is verbatim the universal
property of the kernel pair. QED.
Source: Mac Lane 1998, Section III.4.
C.3 Non-Diagonal Kernel Pairs and Accommodation of Wander-
ing Kernel Pairs
Definition (wandering kernel pair). In the category of sets, the diagram formed by the
two-element set {0, 1} and the collapse map (sending both elements to the same one
point) is called the wandering kernel pair.
Proposition. The kernel pair of a set map f is strictly larger than the diagonal if and
only if there exists an injection ι from the two-element set into the domain such that f ◦ι
is a constant map, that is, the wandering kernel pair is accommodated in f via ι.
Proof. If x is not equal to x′ but is identified by f, take ι sending the two elements to
x and x′, respectively. Then f ◦ι is constant and ι is injective. Conversely, if ι is injective
and f ◦ι is constant, then the two image elements are distinct and identified by f, so the
kernel pair is strictly larger than the diagonal. QED.
Source: organized in this paper; for standard background see Ad´amek–Herrlich–
Strecker 1990, Chapter I.
C.4 Cantor Diagonal Schema
Proposition (category of sets). There is no surjection from a set A to its power set.
Proof. Let g be any map. Define B to be the set of all elements a satisfying that a
does not belong to g(a). If g were surjective, there would exist b such that g(b) = B.
Then b belongs to B if and only if b does not belong to g(b) = B, a contradiction. QED.
Abstract schema. Suppose the category contains an evaluation-type map e and a
fixed-point-free self-map s. Under the weak point-surjectivity assumption, every value
function has the form e(a, ·).
Take α(x) = s(e(x, x)); then there exists a such that
e(a, ·) = α, so e(a, a) = s(e(a, a)), contradicting that s has no fixed point. Cantor’s
theorem is the special case of the negation map. The diagonalization events of the three
towers are all instances of this schema: the algebraic case uses kernel-pair deviation from
the diagonal, the descriptive case uses the pigeonhole principle to force identification, and
the syntactic case uses the Lawvere diagonal instance.
Source: Cantor’s diagonal method of 1891; the category-theoretic form is due to
Lawvere 1969.
43


<!-- page 44 -->

Appendix D: Lawvere Derivation Chain of the Syn-
tactic Tower
This appendix gives the complete unfolding of the syllogism of the syntactic tower in the
main text, with the attribution of each part marked.
D.1 Weak Point-Surjectivity
Definition (Lawvere 1969). In a Cartesian closed category, let ˆh be a map A × A →B,
with transpose h. Call h weakly point-surjective if for every α : A →B, there exists a
such that h(a) = α, that is, the family of value functions covers all maps.
Attribution: definition and terminology paraphrased from Lawvere 1969.
D.2 Lawvere Fixed-Point Theorem
Theorem (Lawvere 1969). In a Cartesian closed category, if h is weakly point-surjective,
then every self-map s of B has a fixed point.
Proof. Given s, define α(x) = s(ˆh(x, x)). Weak point-surjectivity gives a such that
ˆh(a, ·) = α. Then ˆh(a, a) = α(a) = s(ˆh(a, a)), so ˆh(a, a) is a fixed point of s. QED.
Attribution: the statement and proof are a paraphrase of Lawvere 1969, with notation
unified with this paper.
D.3 Derivation of Tarski Undefinability
Take the truth-value object Ω(the two-element set in the category of sets), and let s
be negation. Under classical two-valued semantics, negation has no fixed point. By the
theorem, no weakly point-surjective map exists: a formal system cannot express its own
truth predicate internally by a map in the same language. This is the category-theoretic
form of Tarski’s undefinability theorem for the truth predicate.
Attribution: the derivation pattern belongs to Lawvere 1969; the classical formulation
of the undefinability theorem precedes that paper, and Lawvere’s theorem is its category-
theoretic abstraction.
D.4 Derivation of G¨odel’s First Incompleteness Theorem
In an arithmetized formal system, weak point-surjectivity is guaranteed by the represen-
tation theorem: every definable function family is indexed by some formula, that is, by
G¨odel coding. The negation map corresponds to “this sentence is not true.” The theorem
gives a fixed-point sentence G: G asserts its own unprovability. Under consistency and
the relevant conditions, G is neither provable nor refutable.
Attribution: the arithmetic fixed-point lemma is G¨odel’s 1931 proof technique; Law-
vere 1969 pointed out that its category-theoretic prototype is the diagonal construction
of D.2. This appendix cites according to this historical division of labor: the theorem
technique is due to G¨odel 1931, and the schema abstraction to Lawvere 1969.
44


<!-- page 45 -->

Explanation.
The sentence in the main text’s syntactic tower that “G¨odel’s first
incompleteness theorem is a concrete incarnation of this schema in the syntactic category,
and Tarski’s theorem is its corollary form” is understood, according to the precise reading
of this appendix, as: the three share the same diagonal chain, rather than the literal order
of logical implication in the original literature.
Appendix E: Complete Bookkeeping of Birth–Death
Operators
E.1 Category of Partitioned Networks and Coalescence
Definition E.1.1 (category of partitioned networks).
Objects are weighted constraint
networks together with a partition; morphisms are weight-conserving and partition-
compatible node maps, that is, maps sending each partition block into some partition
block.
Definition E.1.2 (coalescence). Coalescence sends an object to the quotient network:
nodes are partition blocks, and the edge weight between two blocks is the sum of all fine-
edge weights whose endpoints lie respectively in the two blocks. This appendix follows
the conventions of Appendix A: no self-loops are generated, and intra-block edges collapse
and are not counted in any coarse edge weight.
Theorem E.1.3 (functoriality of coalescence). Coalescence is a functor: a morphism
h induces a quotient map ¯h sending blocks to image blocks; ¯h is weight-conserving, and
identities and naturality hold.
Proof (edgewise bookkeeping).
Let E′ be a coarse edge of nonzero weight in the
quotient network, with endpoint blocks B′, C′.
Expand its weight in two directions
according to Definition E.1.2: on one side it is the sum of the weights of all fine edges in
W ′ with endpoints in B′, C′; by weight conservation for h, each fine-edge weight equals
the sum of the weights of its preimages, and after interchanging sums this equals the
sum of the weights of all edges in W sent by h to the above fine edges. On the other
side, by the definition of coalescence, it expands as the sum of the weights of cross-block
coarse edges. The partition compatibility condition guarantees that the index sets of the
two aggregations agree: h(e) has endpoints in B′, C′ if and only if e crosses some pair
of blocks sent by ¯h to (B′, C′). The two expansions are equal, so ¯h is weight-conserving.
Identities and naturality are trivial consequences of the index-set characterization. QED.
Explanation. In the main text, “first aggregate within blocks, then aggregate along the
fibers of h; both steps are conserving” is precisely the interchange of the order of the two
sums in this proof; the accurate meaning of “elementary bookkeeping” is: all arguments
are rearrangements of sums and index-set characterizations, and no mathematics beyond
finite summation is used.
E.2 Conditional Proposition for Splitting
Proposition E.2.1 (conditional). Premises:
45


<!-- page 46 -->

(P1) Node expansion. A node v is selected, its constraint-type set is decomposed
into a disjoint union, and v is expanded into several nodes, each carrying one class of
constraints.
(P2) Edge-weight distribution. Each edge weight associated with v is decomposed into
the sum of corresponding components for the expanded nodes, and the network formed
by each component satisfies weight conservation.
(P3) Functoriality carrier. For each object satisfying P1 and P2, an expansion is cho-
sen, and for each partition-compatible weight-conserving map an induced map is chosen
whenever the expansion exists in the image.
Conclusion: on the full subcategory consisting of objects and maps satisfying P1–P3,
splitting constitutes an endofunctor, and the commutative diagram with the forgetful
functor commutes.
Accurate explanation of conditional status. P1 and P2 are purely data conditions
and are explicitly listed; the conclusion holds for any choice satisfying P1–P3. The part
independent of the specific choice is functoriality; the part depending on the choice is
the functor carrier itself. What must be supplied to upgrade this to a theorem: well-
definedness of the induced map and preservation of partition compatibility; their verifi-
cation requires a complete unfolding of the universal properties of fiber products, which
goes beyond elementary bookkeeping, so the conditional registration is retained.
E.3 Conditional Proposition for Rewiring
Proposition E.3.1 (conditional). Premises:
(Q1) The node set, partition, and edge set remain unchanged;
(Q2) Edge-weight redistribution: the weight of each edge remains unchanged; when
replacing a single edge by a parallel edge bundle is allowed, the total edge weight for each
node pair remains unchanged. Preserving only the weighted degree of each node is not
a sufficient condition: the space of degree-preserving redistributions is the cycle space of
the graph, and a nontrivial one exists if and only if the graph contains a cycle.
Conclusion: the identity node map induces a weight-conserving isomorphism if and
only if the weight of every edge remains unchanged edgewise; in the multigraph formu-
lation allowing replacement of a single edge by a parallel edge bundle, if and only if the
total edge weight for every node pair remains unchanged. Under the equal-total con-
dition, regrouping according to parallel edges constructs a weight-conserving edge map.
More general rewiring, that is, rewiring with a variable edge set, can be extended to an
endofunctor, provided that for each object a rewiring rule is chosen and that this rule
commutes with partition-compatible weight-conserving maps.
Cycle-space characterization. All edge-weight distributions preserving every node’s
weighted degree form the kernel of the incidence matrix, that is, the cycle space of the
graph. Its dimension equals the number of edges minus the number of nodes plus the
number of connected components. A nontrivial degree-preserving redistribution exists if
and only if the graph contains a cycle.
Counterexample. Take the four-node cycle graph with nodes 0, 1, 2, 3 and edges {0, 1},
{1, 2}, {2, 3}, {3, 0}, all with weight 1. Every node has weighted degree 2. Redistribute
as
w′({0, 1}) = 1 + t,
46


<!-- page 47 -->

w′({1, 2}) = 1 −t,
w′({2, 3}) = 1 + t,
w′({3, 0}) = 1 −t.
For any t, the weighted degree of every node is still 2:
node 0: w′({0, 1}) + w′({3, 0}) = (1 + t) + (1 −t) = 2;
node 1: w′({0, 1}) + w′({1, 2}) = (1 + t) + (1 −t) = 2;
node 2: w′({1, 2}) + w′({2, 3}) = (1 −t) + (1 + t) = 2;
node 3: w′({2, 3}) + w′({3, 0}) = (1 + t) + (1 −t) = 2.
The total weight remains unchanged, still 4. But when t̸ = 0, the identity node map
does not satisfy weight conservation: for example, the only preimage of edge {0, 1} is
itself, and its weight in the coarse network is 1 + t, while in the fine network it is 1, so
they are unequal. Hence preserving only weighted degree is not a sufficient condition.
Accurate explanation of conditional status. The first part of the conclusion is an
edgewise reading and can be verified directly. The second part remains conditional for
the same reason as Proposition E.2.1: fiber-product bookkeeping is needed to verify
naturality. The functoriality of coalescence has been proved, and it does not exempt
splitting and rewiring from verification.
Appendix F: Open Problem Registry
Registration format: each open problem is registered in four columns: statement, current
evidence, excluded paths, and restart conditions.
F.1 Universal Meta-Gap Conjecture
Statement. Conforming refinement towers from different domains converge to the same
universal meta-gap value under some cross-domain normalization.
Current evidence. Machine Check Three confirms two facts: first, the spectral gap of
the one-dimensional model problem decreases monotonically and approaches the exact
value (10.198390 →9.871526 →π2), with convergence direction and limit well behaved
within a fixed encoding; second, under the same indexing, there is no common normaliza-
tion scale between the one-dimensional interval spectral gap 9.8715 and the spectral gap
0.0096 of the 64-th order one-dimensional torus (cycle graph C64); even the definition-level
common scale for a cross-domain normalization identity does not exist.
Excluded paths. Naive rescaling by node count or edge count: the asymptotic behav-
iors of the spectral gaps of the two towers are of different orders; the one-dimensional
tower approaches a positive constant, while the combinatorial spectral gap of the one-
dimensional torus (cycle graph) tends to zero with scale, so no scale-independent linear
rescaling can match both ends simultaneously.
Restart condition. Give at least one normalization quantity that is well defined on
both towers and invariant in both the refinement direction and the graph-size direction;
or construct a pair of towers for which this normalization quantity can be compared.
47


<!-- page 48 -->

Until either condition is met, the conjecture remains registered and does not enter the
proved content of the main text.
F.2 Upgrading Functoriality of Splitting and Rewiring
Statement. Upgrade Propositions E.2.1 and E.3.1 of Appendix E from conditional propo-
sitions to theorems.
Current evidence. The functoriality of coalescence has been proved, and the char-
acterization of the two aggregation index sets in its proof provides a template for the
verification of splitting and rewiring; the gap has been precisely located: the conditional
characterization of well-definedness of the induced map and fiber-product naturality.
Excluded paths. No attempt without a complete fiber-product unfolding is recorded.
Restart condition.
Complete the fiber-product universal-property bookkeeping, or
give a purely elementary index-set characterization of the well-definedness of the induced
map.
F.3 Structural Isomorphism Problem of the Three Residues
Purpose of registration: to prevent misreading. The structural isomorphism among the
three residues—the geometry of sedenion zero divisors, the capacity parameters of the
descriptive system, and the set of unprovable sentences—is neither established nor needed
by this paper; Chapters 4 and 7 of the main text have declared that unity lies at the
level of the diagonalization event. This item is registered as an explicit non-goal: any
subsequent work attempting to establish residue-level isomorphism must set up a separate
program and explain its relation to the main theorem of this paper.
48
