

<!-- page 1 -->

The Ladder of Truncation K: Adjoint Construction of
Coalescence and Splitting—Monads, Algebraic
Characterization, and Universal Properties on the
Category of Partitioned Networks
Zhou Changzheng, Zhou Ziqing
Email: ziqing-zhou@outlook.com
October 8, 2026
Abstract
Coalescence and splitting are two fundamental topological operators on weighted
constraint networks: coalescence takes a quotient along a node partition, merging
nodes within a block into a macroscopic node; splitting expands along a family
of copies, unfolding a node into a cloud of equal-weight copies.
This paper es-
tablishes a complete adjoint structure for these two operators on the category of
partitioned weighted networks PNet, with explicit proofs for all conclusions. We
define two categories: the category of weighted networks WCN, whose objects are
finite positive-weight loopless networks and whose morphisms are weight-conserving
maps, with edges mapped to non-edges not counted under the swallowing conven-
tion; and the category of partitioned networks PNet, whose objects carry an addi-
tional node partition and whose morphisms are required to be partition-compatible.
We prove the main adjunction theorem: the quotient functor Q is left adjoint and
the discrete-partition functor D is right adjoint, the unit is the quotient map, and
the counit is the canonical isomorphism specified by the singleton-block–element
correspondence; all isomorphisms form a torsor under the automorphism group
of the target network. The two triangle identities are verified term by term; the
adjunction isomorphism is given by Φ(g) = g ◦η and Ψ(f)(B) = f(x), which
are mutually inverse, and naturality holds pointwise in both variables. The ad-
junction induces the coalescence monad C = D ◦Q: its multiplication is D(ε),
which is the identity up to canonical isomorphism, and the three monad axioms
follow directly from the triangle identities and the idempotency of the quotient
construction. The main characterization theorem proves that the Eilenberg–Moore
algebras of the coalescence monad are exactly the discrete-partition objects, and
the structure map is unique; the proof relies on the section conflict between the
many-to-one quotient map within blocks and the single-valuedness of the struc-
ture map. We further prove that the Eilenberg–Moore category is equivalent to
WCN and give an explicit description of the Kleisli category: a morphism from c
to c′ in Kleisli is a partition-compatible map from c to D(Q(c′)) in PNet, which
by the adjunction isomorphism equals WCN(Q(c), Q(c′)). The universal property
of the splitting operator is given by the equal-weight cloud construction: weight-
conserving maps that are block-constant from the split network to an arbitrary
1


<!-- page 2 -->

target are in bijection with weight-conserving maps from the original network to
the same target; the correspondence is decomposition along cloud collapse, and its
inverse is constant extension along the cloud. The block-constant restriction cannot
be removed: a weight-conserving map that takes two values inside a cloud refuses
decomposition at the node level, and relaxing the restriction destroys the bijection.
The truncation residue acquires an algebraic reading: the residue appears as the
non-injective fibers of the quotient map, and the algebraic object is exactly what
coalescence has not lost. This paper distinguishes three layers—proved theorems,
explicit constructions, and finite enumeration checks—and all numerical values can
be recomputed.
Keywords: adjoint functors; monads; Eilenberg–Moore category; Kleisli category; weight-
conserving networks; coalescence; splitting; universal properties
1
Introduction
2
Preliminaries: Two Categories
This chapter fixes two categories: the category of weighted networks WCN and the
category of partitioned networks PNet. All objects are finite structures, and all weight
functions take positive real values. The following definitions, conventions, and proposi-
tions constitute the preliminaries for all subsequent constructions.
2.1
The Category of Weighted Networks
Definition 2.1.1 (Weighted network). A weighted network is a triple G = (V, E, w),
where:
1. V is a finite node set;
2. E is a family of two-element subsets of V , that is, if {x, y} ∈E, then x and y are
two distinct nodes in V ; by default, networks in this paper have no loops;
3. w is an edge-weight function, w : E →R>0, so that the weight of every edge is a
positive real number.
The total weight of a network G is defined by
W(G) =
∑︂
e∈E
w(e).
Since V is finite, E is finite, and the total weight is a finite sum of positive numbers.
When discussing splitting constructions in this paper, if loops need to be handled, it
is agreed that a loop is expanded inside the same copy cloud into a complete graph, that
is, all unordered edges corresponding to ordered pairs in the copy cloud appear, and the
weight is still distributed equally; this convention only changes the organization of the
swallowed terms and does not change the form of any weight-conservation equation. The
main text adopts loopless networks, so the edges in the subsequent quotient and splitting
constructions are all edges between distinct nodes.
2


<!-- page 3 -->

Definition 2.1.2 (Morphisms of WCN). Let G = (V, E, w) and G′ = (V ′, E′, w′) be
two weighted networks. A node map f : V →V ′ is called a weight-conserving map from
G to G′ if for every edge e′ ∈E′ of G′,
w′(e′) =
∑︂
e∈E
f(e)=e′
w(e).
Here f(e) is understood as follows:
if e = {x, y} and f(x)̸ = f(y), then f(e) =
{f(x), f(y)}; if f(x) = f(y), then f(e) is not an edge of G′.
If f(e) is not an edge
in E′, then e does not enter the preimage sum of any target edge. This is the swallowing
convention: edges mapped to non-edges are not counted in any target edge.
Convention 2.1.3 (Composition of the swallowing convention). The swallowing
convention takes effect stage by stage under composition. If an edge is swallowed at the
first mapping stage, then it is also not counted in the conservation test of the composite
map. This convention guarantees that the weight conservation of a composite map can
be computed directly by blocks of intermediate nodes.
Proposition 2.1.4. Taking weighted networks as objects and weight-conserving maps
as morphisms, with identity morphisms given by identity node maps and composition of
morphisms given by composition of node maps, one obtains a category WCN.
Proof. First verify that identity morphisms are weight-conserving. Let G = (V, E, w),
and let idV : V →V be the identity node map. For any edge e ∈E, idV (e) = e. Therefore
the preimage of the target edge e contains only e itself, and the sum of weights is w(e),
equal to the target edge weight. Hence idV is a weight-conserving map.
Next verify that composition is weight-conserving. Let f : G →G′ and g : G′ →
G′′ both be weight-conserving.
Write G = (V, E, w), G′ = (V ′, E′, w′), and G′′ =
(V ′′, E′′, w′′). For any edge e′′ = {z, z′} of G′′, by the conservation of g,
w′′(e′′) =
∑︂
e′∈E′
g(e′)=e′′
w′(e′).
For each such e′ = {y, y′}, by the conservation of f,
w′(e′) =
∑︂
e∈E
f(e)=e′
w(e).
Substituting and exchanging the order of the finite sums, we obtain
w′′(e′′) =
∑︂
e∈E
g(f(e))=e′′
w(e).
This is because the middle sum is first grouped by e′ and then by e; rearrangement of
finite sums is unconditionally valid.
The swallowing convention takes effect stage by
stage: if an edge is mapped to a non-edge at the f-stage, then it does not appear in any
w′(e′), and therefore contributes nothing in the composite; if an edge is mapped to an
edge of E′ at the f-stage but is mapped to a non-edge at the g-stage, then it likewise
contributes nothing to e′′. Thus the right-hand side is exactly the right-hand side of the
weight-conservation equation for g ◦f at e′′. Hence g ◦f is weight-conserving.
3


<!-- page 4 -->

Associativity follows directly from associativity of composition of node maps. The
identity law follows because the identity node map composed with any map is the map
itself. Therefore WCN is a category. □
The composite computation in Proposition 2.1.4 is an elementary block decomposi-
tion, substitution, and rearrangement of finite sums, and every step can be verified step
by step within this chapter.
2.2
The Category of Partitioned Networks and the Quotient
Functor
Definition 2.2.1 (Partitioned network). A partitioned network is a quadruple (V, E, w, P),
where (V, E, w) is a weighted network and P is a partition of V . The blocks of the par-
tition are called clusters. The partition P satisfies: every block is nonempty; distinct
blocks are disjoint; and the union of all blocks is V .
Definition 2.2.2 (Morphisms of PNet). Let (V, E, w, P) and (V ′, E′, w′, P ′) be two
partitioned networks. A node map f : V →V ′ is called a partition-compatible weight-
conserving map from the former to the latter if:
1. f is weight-conserving as a morphism of WCN;
2. for every cluster B ∈P, there exists a cluster C ∈P ′ such that f(B) ⊆C.
Since P ′ is a partition, if condition 2 holds, such a C is unique.
We say that f is
partition-compatible.
Proposition 2.2.3. Taking partitioned networks as objects and partition-compatible
weight-conserving maps as morphisms, with identity morphisms given by identity node
maps and composition of morphisms given by composition of node maps, one obtains a
category PNet.
Proof. The identity map is obviously weight-conserving, and for every cluster B, id(B) =
B, so taking C = B gives partition compatibility. Weight conservation of composites
follows from Proposition 2.1.4. Partition compatibility of composites is as follows: let
f : (V, P) →(V ′, P ′) and g : (V ′, P ′) →(V ′′, P ′′). For any B ∈P, there exists C ∈P ′
such that f(B) ⊆C; for C, there exists D ∈P ′′ such that g(C) ⊆D. Hence g(f(B)) ⊆
g(C) ⊆D, so g ◦f is partition-compatible. Associativity and the identity law follow
directly from node maps. □
Definition 2.2.4 (Quotient object). Let (V, E, w, P) be a partitioned network. Define
its quotient network Q(V, E, w, P) as follows:
1. the node set is V/P, that is, all clusters of the partition P;
2. for two distinct clusters B, C, if there exists an original network edge {x, y} ∈E
with x ∈B and y ∈C, then {B, C} is an edge of the quotient network;
3. the weight of the quotient edge {B, C} is defined by
wP({B, C}) =
∑︂
{x,y}∈E
x∈B, y∈C
w({x, y}).
4


<!-- page 5 -->

Edges inside a cluster, that is, edges whose two endpoints belong to the same cluster, are
swallowed and do not become quotient edges. The quotient network has a finite node set,
a finite edge set, and positive edge weights, so Q(V, E, w, P) is an object of WCN.
Definition 2.2.5 (Quotient-induced map). Let f : (V, E, w, P) →(V ′, E′, w′, P ′) be
a morphism of PNet. Define Q(f) : V/P →V ′/P ′ as follows: for each cluster B ∈P,
by partition compatibility there exists a unique cluster C ∈P ′ such that f(B) ⊆C; set
Q(f)(B) = C.
We call Q(f) the quotient-induced map of f.
Proposition 2.2.6. The quotient construction Q is a functor PNet →WCN.
Proof. Proceed in four steps.
Step 1: well-definedness on objects. Definition 2.2.4 has already shown that Q(V, E, w, P)
is a weighted network. The quotient network has no loops, because quotient edges are
defined only between two distinct clusters; the node set is finite, the edge set is finite,
edge weights are positive, and the total weight is finite. Therefore Q sends objects of
PNet to objects of WCN.
Step 2: well-definedness on morphisms, that is, Q(f) is weight-conserving. Let f :
(V, E, w, P) →(V ′, E′, w′, P ′) be a PNet morphism.
Denote the quotient source by
Q(V, E, w, P) and the quotient target by Q(V ′, E′, w′, P ′). Take any edge {C, D} in the
quotient target, where C and D are two distinct clusters in P ′. By the definition of
quotient edge weight,
w′
P ′({C, D}) =
∑︂
{y,y′}∈E′
y∈C, y′∈D
w′({y, y′}).
For each such {y, y′}, by the weight conservation of f,
w′({y, y′}) =
∑︂
{x,x′}∈E
{f(x),f(x′)}={y,y′}
w({x, x′}).
Substituting and exchanging the order of the finite sums, we obtain
w′
P ′({C, D}) =
∑︂
{x,x′}∈E
{f(x),f(x′)}⊆C∪D
w({x, x′}),
more precisely, the right-hand side sums over all source edges {x, x′} such that the image
of one endpoint belongs to C and the image of the other endpoint belongs to D. Now
regroup this sum according to the blocks of the source partition P. For any two distinct
clusters B, B′ ∈P, if x ∈B and x′ ∈B′, then by the definition of Q(f), f(x) ∈Q(f)(B)
and f(x′) ∈Q(f)(B′). Therefore the condition “the image of one endpoint belongs to C,
and the image of the other endpoint belongs to D” is equivalent to
{Q(f)(B), Q(f)(B′)} = {C, D}.
Thus
w′
P ′({C, D}) =
∑︂
{B,B′}∈EP
{Q(f)(B),Q(f)(B′)}={C,D}
wP({B, B′}).
Here wP({B, B′}) is the weight of the edge {B, B′} in the quotient source, whose definition
is exactly the sum of all original edge weights crossing B and B′. The right-hand side is
5


<!-- page 6 -->

exactly the right-hand side of the weight-conservation equation for Q(f) at the quotient
target edge {C, D}. Hence Q(f) is weight-conserving and is a morphism of WCN.
Step 3: Q preserves identities. Let (V, E, w, P) be a PNet object, and let id be its
identity morphism. For any cluster B ∈P, id(B) = B, and the unique cluster containing
id(B) is B itself. Therefore Q(id)(B) = B. Since B is arbitrary, Q(id) is the identity
map on V/P, that is, Q(id) = idQ(V,E,w,P).
Step 4: Q preserves composition.
Let f : (V, P) →(V ′, P ′) and g : (V ′, P ′) →
(V ′′, P ′′) be PNet morphisms. Take any B ∈P. Let C = Q(f)(B), so C is the unique
cluster in P ′ containing f(B).
Let D = Q(g)(C), so D is the unique cluster in P ′′
containing g(C). Then
Q(g)(Q(f)(B)) = D.
On the other hand, g ◦f sends B to g(f(B)). Since f(B) ⊆C, we have g(f(B)) ⊆
g(C) ⊆D. But D is the unique cluster containing g(C), so the unique cluster containing
g(f(B)) is also D. Therefore
Q(g ◦f)(B) = D.
Thus for every B, Q(g ◦f)(B) = Q(g)(Q(f)(B)). Since B is arbitrary,
Q(g ◦f) = Q(g) ◦Q(f).
Combining Steps 1 through 4, Q preserves objects, morphisms, identities, and composi-
tion, so Q is a functor from PNet to WCN. □
Step 2 of Proposition 2.2.6 is the core of the well-definedness of the quotient functor
at the morphism level. The proof of weight conservation uses only two facts: first, f is
weight-conserving in WCN; second, partition compatibility guarantees that the image
of each source cluster lies inside a unique target cluster.
Together these make “first
aggregate by target quotient edges, then regroup by source partition blocks” and “first
aggregate by source partition blocks, then read off by target quotient edges” two readings
of the same finite sum. This computation does not depend on any structure outside this
chapter.
At this point, WCN, PNet, and the quotient functor Q have all been defined and
verified as a well-defined functor. In the subsequent main adjunction theorem, the left
adjoint is exactly this Q, and the right adjoint is the discrete-partition functor D; the
coalescence monad endofunctor is C = D ◦Q. The terminology, notation, and functorial
computations established in this chapter remain unchanged in the subsequent chapters.
3
Main Adjunction Theorem
3.1
Statement
Definition 3.1.1 (Discrete-partition functor). Define a functor D from WCN to
PNet as follows.
On objects: for an object X of WCN, let D(X) be the partitioned network obtained
by equipping X with the singleton partition ∆X. Here the blocks of ∆X are all singleton
sets {x}, x in the node set of X.
6


<!-- page 7 -->

On morphisms: for a morphism f : X →Y of WCN, let D(f) be the same node
map f, regarded as a map from D(X) to D(Y ).
Proposition 3.1.2. According to Definition 3.1.1, D is a functor WCN →PNet.
Proof. First consider the object level. The node set of D(X) is the same as X, the edge
set and edge weights are the same as X, and the partition is the singleton partition, so
D(X) is an object of PNet.
Next consider the morphism level. Let f : X →Y be a WCN morphism. D(f)
agrees with f at the node level, so it is weight-conserving. Partition compatibility is as
follows: for any cluster {x} of D(X), D(f)({x}) ⊆{f(x)}, and {f(x)} is a singleton
cluster of D(Y ). Hence D(f) is a PNet morphism.
Finally consider identities and composition.
D(idX) is idX at the node level, so
D(idX) = idD(X). For f : X →Y and g : Y →Z, D(g ◦f) is g ◦f at the node level, while
D(g) ◦D(f) is also g ◦f at the node level. Therefore D(g ◦f) = D(g) ◦D(f). Hence D
is a functor. □
Definition 3.1.3 (Unit). For an object c = (X, P) of PNet, define ηc : c →D(Q(c))
as follows. For each x ∈X, let ηc(x) be the cluster B containing x, where B is regarded
as a node of Q(c), that is, a node of D(Q(c)).
Proposition 3.1.4. ηc is a PNet morphism.
Proof. Weight conservation: take any edge {B, C} of Q(c). By the definition of the
quotient network, its weight is the sum of all original network edge weights crossing B
and C. The map ηc sends all nodes in B to B, and all nodes in C to C, so the preimage of
{B, C} is exactly all original network edges crossing B and C. Hence weight is conserved.
Partition compatibility: the image of any cluster B of the source partition P under ηc is
the singleton {B}, which lies in the cluster {B} of the target singleton partition. Hence
ηc is a PNet morphism. □
Definition 3.1.5 (Counit). For an object d = (Y, E, w) of WCN, define εd : Q(D(d)) →
d as follows. The nodes of Q(D(d)) are the singleton clusters of D(d), that is, sets of the
form {y} with y ∈Y . Set εd({y}) = y.
Proposition 3.1.6. εd is an isomorphism of WCN; it is the canonical isomorphism
specified by the correspondence between singleton clusters and their unique elements.
All isomorphisms between Q(D(d)) and d form a torsor: let Aut(d) be the group of
isomorphisms from d to itself in WCN (that is, the automorphism group of d). Its left
composition action (σ, h) ↦→σ ◦h on the set of isomorphisms is free and transitive, and
every such isomorphism h can be written uniquely as h = σ ◦εd, where σ ∈Aut(d).
Therefore εd is the unique isomorphism “compatible with the correspondence between
singleton clusters and their unique elements”; the isomorphism itself is unique if and
only if d has no automorphism other than the identity.
Proof. First prove that εd is an isomorphism. The edges of Q(D(d)) are {{y}, {y′}}, where
{y, y′} is an edge of d; the weight of this quotient edge is, by the quotient definition, equal
to the weight of the edge {y, y′} in d. Therefore εd maps every edge of Q(D(d)) bijectively
to the corresponding edge of d, with equal weight. Hence εd is weight-conserving and
bijective. Its inverse sends y to {y}, and is likewise weight-conserving. Therefore εd is an
isomorphism of WCN.
Next prove the torsor structure. Let h : Q(D(d)) →d be any isomorphism. Let
σ = h ◦ε−1
d . Then σ is a composite of isomorphisms, hence an isomorphism, and it is
a map from d to itself, so σ ∈Aut(d); by the definition of σ, h = σ ◦εd. Conversely,
for any σ ∈Aut(d), σ ◦εd is obviously an isomorphism. If σ, σ′ satisfy σ ◦εd = σ′ ◦εd,
then composing on the right with ε−1
d
gives σ = σ′, so the action is free; and every h
7


<!-- page 8 -->

gives σ = h ◦ε−1
d , so the action is transitive. Therefore the set of isomorphisms is an
Aut(d)-torsor, and εd itself corresponds to σ = id.
Finally, state the precise boundary of uniqueness. If d has a nontrivial automorphism
σ, then σ◦εd is another isomorphism different from εd, so “uniqueness of the isomorphism”
does not hold.
On the other hand, “compatibility with the correspondence between
singleton clusters and their unique elements” locks the image of each singleton cluster
{y} to be y, and within this compatibility class εd is the unique choice. Thus the two
statements in the proposition are each accurate. □
Remark 3.1.7. εd is not literally the identity map, because the node set of Q(D(d))
is the set of singleton clusters, while the node set of d is the original node set. The
two are canonically identified via the correspondence between singleton clusters and their
unique elements. By Proposition 3.1.6, this identification selects, in the isomorphism
class, the representative εd specified by that correspondence. In the following, whenever
a composite involving εd is concerned, εd is taken as this representative, Q(D(d)) and d
are identified according to this canonical identification, and εd is written as the identity.
Theorem 1 (Coalescence–discrete adjunction). The quotient functor Q : PNet →
WCN is left adjoint, and the discrete-partition functor D : WCN →PNet is right
adjoint. The unit is η, and the counit is the canonical isomorphism ε specified by the
singleton-cluster–element correspondence (Proposition 3.1.6). Under the canonical iso-
morphism identification, ε is written as the identity. Hence there exists a natural bijection
WCN(Q(c), d) ∼= PNet(c, D(d))
for every object c of PNet and every object d of WCN.
PNet(c, D(d))
WCN(Q(c), d)
Φ
Ψ
ηc : c →D(Q(c))
εd : Q(D(d)) →d
Legend: Φ(g) = g ◦ηc and Ψ(f)(B) = f(x) for x ∈B; η and ε fix the two directions.
Figure 1: Adjunction isomorphism between the quotient direction and the partition direction.
3.2
Construction of the Adjunction Isomorphism
Fix an object c = (X, E, w, P) of PNet and an object d = (Y, E′, w′) of WCN. We
construct two maps below and prove that they are mutually inverse.
Definition 3.2.1 (From the quotient direction to the partition direction). Define
Φ : WCN(Q(c), d) →PNet(c, D(d))
as follows. Given a WCN morphism g : Q(c) →d, set
Φ(g) = g ◦ηc.
8


<!-- page 9 -->

That is, for every x ∈X, if B is the cluster containing x, then
Φ(g)(x) = g(B).
Proposition 3.2.2. Φ(g) is a PNet morphism c →D(d).
Proof. ηc is a PNet morphism, and g is weight-conserving in WCN. Weight conservation
of the composite follows from weight conservation of composition in WCN. Partition
compatibility is as follows: any cluster B of c is sent by ηc to the singleton {B}, and g
sends {B} to some node g(B) of d. Hence Φ(g)(B) is the singleton {g(B)}, which lies in
a singleton cluster of D(d). Therefore Φ(g) is partition-compatible. □
Definition 3.2.3 (From the partition direction to the quotient direction). Define
Ψ : PNet(c, D(d)) →WCN(Q(c), d)
as follows.
Given a PNet morphism f : c →D(d).
Since the partition of D(d) is
the singleton partition, partition compatibility of f means that the image f(B) of every
source cluster B lies in a singleton cluster of the target, that is, f is constant on B. Define
Ψ(f)(B) = f(x),
where x is any element of B. This definition does not depend on the choice of x, because
f is constant on B.
Proposition 3.2.4. Ψ(f) is a WCN morphism Q(c) →d.
Proof. First check well-definedness. Every cluster B is nonempty; choose any x ∈B, and
f(x) is a node of d. Since f is constant on B, Ψ(f)(B) is uniquely determined.
Next check weight conservation.
Take any edge e = {y, y′} of d.
By the weight
conservation of f,
w′(e) =
∑︂
{x,x′}∈E
{f(x),f(x′)}=e
w({x, x′}).
Regroup the right-hand side according to the blocks of the source partition P. For any two
distinct clusters B, B′, if x ∈B and x′ ∈B′, then f(x) = Ψ(f)(B) and f(x′) = Ψ(f)(B′).
Therefore the condition {f(x), f(x′)} = e is equivalent to
{Ψ(f)(B), Ψ(f)(B′)} = e.
Thus
w′(e) =
∑︂
{B,B′}∈Q(c)
{Ψ(f)(B),Ψ(f)(B′)}=e
wQ({B, B′}).
Here wQ({B, B′}) is the weight of the quotient edge {B, B′}, which by the quotient
definition equals the sum of all original edge weights crossing B and B′. The right-hand
side is exactly the weight-conservation equation for Ψ(f) at the edge e. Hence Ψ(f) is
weight-conserving and is a WCN morphism. □
Proposition 3.2.5. Φ and Ψ are mutually inverse.
Proof. First prove that Ψ ◦Φ is the identity. Take g : Q(c) →d. For any cluster B, ηc
sends elements of B to B, so
Φ(g)(x) = g(B)
for x ∈B. Hence Ψ(Φ(g))(B) = Φ(g)(x) = g(B). Since B is arbitrary, Ψ(Φ(g)) = g.
9


<!-- page 10 -->

Next prove that Φ ◦Ψ is the identity. Take f : c →D(d). By partition compatibility
of f, f is constant on every source cluster B, so Ψ(f)(B) = f(x), where x ∈B. Hence
for any x ∈B,
Φ(Ψ(f))(x) = Ψ(f)(B) = f(x).
Since x is arbitrary, Φ(Ψ(f)) = f.
Both directions are mutually inverse, so Φ is a bijection. □
3.3
Naturality
Naturality requires verifying the commutativity squares separately in the PNet variable
and in the WCN variable. We verify pointwise below; pointwise equality is edgewise
equality, because all maps involved are node maps.
Proposition 3.3.1 (Naturality in the source variable). Let α : c′ →c be a PNet
morphism, and let g : Q(c) →d be a WCN morphism. Then
Φc′,d(g ◦Q(α)) = Φc,d(g) ◦α.
Proof. Take any x′ in the node set of c′. The left-hand side evaluated at x′ is
(g ◦Q(α))(ηc′(x′)) = g(Q(α)(ηc′(x′))).
By the definition of η, ηc′(x′) is the cluster B′ containing x′. By the definition of Q on
morphisms, Q(α)(B′) is the target cluster containing α(B′), that is, the cluster containing
α(x′). Therefore the left-hand side equals
g([α(x′)]P).
The right-hand side evaluated at x′ is
(Φc,d(g) ◦α)(x′) = Φc,d(g)(α(x′)) = g([α(x′)]P).
The two sides are equal. Since x′ is arbitrary, the commutativity square holds. □
Proposition 3.3.2 (Naturality in the target variable). Let β : d →d′ be a WCN
morphism, and let g : Q(c) →d be a WCN morphism. Then
Φc,d′(β ◦g) = D(β) ◦Φc,d(g).
Proof. Take any x in the node set of c. The left-hand side evaluated at x is
(β ◦g)(ηc(x)) = β(g([x]P)).
The right-hand side evaluated at x is
D(β)(Φc,d(g)(x)) = D(β)(g([x]P)).
Since D does not change the node map on morphisms, D(β) is β at the node level, so
the right-hand side equals
β(g([x]P)).
The two sides are equal. Since x is arbitrary, the commutativity square holds. □
Propositions 3.3.1 and 3.3.2 together show that Φ is a natural bijection in both vari-
ables. Therefore Q and D form an adjoint pair Q ⊣D, with unit η and counit ε.
10


<!-- page 11 -->

3.4
Triangle Identities
There are two triangle identities. In the following, according to the canonical isomor-
phism identification of 3.1.7, ε is read as the identity when needed; by Proposition 3.1.6,
this identification selects, in the isomorphism class, the representative ε specified by the
singleton-cluster–unique-element correspondence. The triangle identities are pointwise
literal equalities of maps in WCN and PNet; the verification below is carried out for
this representative and does not involve any further choice.
Proposition 3.4.1 (First triangle identity). For every PNet object c,
εQ(c) ◦Q(ηc) = idQ(c).
Proof. Take any node B of Q(c), where B is a cluster of the partition P of c. ηc sends
every element of B to B. Applying Q(ηc) to the quotient node B gives the target cluster
containing ηc(B). The target D(Q(c)) has the singleton partition, so ηc(B) = {B} lies in
the singleton cluster {B}. Hence
Q(ηc)(B) = {B}.
And εQ(c) sends the singleton cluster {B} to its unique element B. Therefore
εQ(c)(Q(ηc)(B)) = B.
Since B is arbitrary, the composite is idQ(c). □
Proposition 3.4.2 (Second triangle identity). For every WCN object d,
D(εd) ◦ηD(d) = idD(d).
Proof. Take any node y of D(d), where y is a node of d. The partition of D(d) is the
singleton partition, so ηD(d)(y) is the singleton cluster {y} containing y. And εd sends {y}
to y. Since D does not change the node map on morphisms, D(εd)({y}) = y. Therefore
D(εd)(ηD(d)(y)) = y.
Since y is arbitrary, the composite is idD(d). □
Both triangle identities hold, and the main adjunction theorem is proved.
3.5
Finite Example Verification
The following verification is used to check the counting and correspondence of the ad-
junction bijection on a finite example. This verification is a finite enumeration and does
not depend on external data sources.
Take the source partitioned network c as follows. The nodes are 0, 1, 2, 3. The edges
are {0, 1} with weight 1, {1, 2} with weight 2, and {2, 3} with weight 3. The partition P
has two clusters {0, 1} and {2, 3}.
The quotient network Q(c) has nodes A = {0, 1} and B = {2, 3}. The intra-cluster
edges {0, 1} and {2, 3} are swallowed. The cross-cluster edge {1, 2} with weight 2 becomes
the quotient edge {A, B}, with weight 2.
Take the target network d to be a two-node network with nodes 0, 1 and single edge
weight v.
11


<!-- page 12 -->

Enumeration in the quotient direction WCN(Q(c), d): all node maps {A, B} →
{0, 1}, four in total. For each map, compute the weight-conservation condition. If the
images of A and B are different, then the quotient edge {A, B} maps to the target edge
and contributes 2, so v = 2 is required; if the images of A and B are the same, then the
quotient edge is swallowed and contributes 0, which does not satisfy the positive target
edge weight v.
Enumeration in the partition direction PNet(c, D(d)): all node maps {0, 1, 2, 3} →
{0, 1} satisfying the partition-compatibility conditions f(0) = f(1) and f(2) = f(3), four
in total. For each map, compute weight conservation. If the two endpoints of the cross-
cluster edge {1, 2} have different images, then it contributes 2, requiring v = 2; if they
have the same image, it contributes 0. Intra-cluster edges are swallowed because their
endpoints have the same image by partition compatibility.
When v = 2, two maps survive in the quotient direction: A ↦→0, B ↦→1; and
A ↦→1, B ↦→0. Two maps survive in the partition direction: 0, 1 ↦→0, 2, 3 ↦→1; and
0, 1 ↦→1, 2, 3 ↦→0. The composite quotient map η sends the two maps in the quotient
direction respectively to the two maps in the partition direction. There are two maps on
each side, and the composite quotient map gives a bijection between the two sides.
When v = 5, all candidate maps in both the quotient direction and the partition
direction fail weight conservation, and both sides are empty.
This finite example is consistent with the construction of Theorem 1: Φ is given by
composition with ηc, Ψ is given by decomposition along clusters as constants, and the
two are mutually inverse.
3.6
Conditions and Boundary Remarks
First, partition compatibility is indispensable in the construction of Ψ. If f does not
satisfy partition compatibility, then f may take different values on the same source cluster,
Ψ(f)(B) cannot be well-defined, and the quotient-direction map does not exist.
Second, the stage-by-stage effect of the swallowing convention is indispensable in
composite weight conservation. If an edge is swallowed at an intermediate stage but re-
enters the preimage of some target edge at a later stage, then the composite conservation
equation would acquire an unwanted contribution. The swallowing convention in this
paper excludes this situation.
Third, the finite positive-weight condition guarantees that quotient edge weights are
finite positive numbers. If zero-weight edges were allowed, then a quotient edge could
have weight zero, and an additional convention would be needed as to whether zero-weight
edges are retained; this paper does not enter that degenerate case.
Fourth, looplessness is the main convention of this chapter. The loop case can be
handled by a degenerate version of the complete graph, that is, expanding inside the
same copy cloud into a complete graph, with weights distributed equally. This treatment
does not change any adjunction equation in this chapter; it only changes the organization
of the swallowed terms.
Fifth, the counit is the canonical isomorphism specified by the singleton-cluster–
element correspondence (Proposition 3.1.6), not a literal identity; the isomorphism is
not unique when the target network has nontrivial automorphisms, and all isomorphisms
form an Aut(d)-torsor. In the triangle identities and subsequent monad constructions, εd
is taken as the canonical representative of this torsor, and Q(D(d)) and d are identified
12


<!-- page 13 -->

according to this canonical identification. If this identification is refused, then ε must be
written as an isomorphism natural transformation; the triangle identities still hold, but
the form is more cumbersome.
Sixth, naturality is verified at the node level. Since all maps involved in this chapter
are node maps, pointwise equality is edgewise equality. Naturality depends on no external
construction, only on the definition of Q on morphisms, the definition of η, and the fact
that D does not change the node map on morphisms.
4
Coalescence Monad and Algebraic Characteriza-
tion
4.1
The Coalescence Monad
Definition 4.1.1 (Coalescence endofunctor). Let C = D ◦Q. That is, for every
object c of PNet, first take the quotient Q(c), then equip it with the singleton partition
to obtain D(Q(c)); for every morphism f of PNet, first take the quotient-induced map
Q(f), then let D(Q(f)) be the same node map. Since Q and D are both functors, C is
an endofunctor on PNet.
Proposition 4.1.2. C preserves identities and composition.
Proof. For any PNet object c, C(idc) = D(Q(idc)) = D(idQ(c)) = idD(Q(c)) = idC(c). For
any composable PNet morphisms f and g, C(g ◦f) = D(Q(g ◦f)) = D(Q(g) ◦Q(f)) =
D(Q(g)) ◦D(Q(f)) = C(g) ◦C(f). Hence C is an endofunctor. □
Definition 4.1.3 (Unit). For an object c = (X, P) of PNet, define ηc : c →C(c) =
D(Q(c)) as follows: for each x ∈X, let ηc(x) be the cluster B containing x, where B is
regarded as a node of Q(c), that is, a node of D(Q(c)). By the quotient construction, ηc
is a PNet morphism, called the unit of the coalescence monad.
Proposition 4.1.4. η is a natural transformation from the identity functor on PNet to
C.
Proof. Take a PNet morphism f : c →c′. We need to verify ηc′ ◦f = C(f) ◦ηc. At
the node level, take x ∈c. The left-hand side is ηc′(f(x)), that is, the cluster to which
f(x) belongs in c′. The right-hand side is C(f)(ηc(x)) = D(Q(f))(ηc(x)). And ηc(x) is
the cluster B to which x belongs in c. By the definition of Q(f), Q(f)(B) is the unique
cluster containing f(B), that is, the cluster to which f(x) belongs in c′. The two sides
are equal. Since x is arbitrary, naturality holds. □
Definition 4.1.5 (Multiplication). For an object c of PNet, define
µc : C(C(c)) →C(c)
by µc = D(εQ(c)), where ε is the counit of the adjunction Q ⊣D. Concretely, C(C(c)) =
D(Q(D(Q(c)))), and εQ(c) : Q(D(Q(c))) →Q(c) is the canonical isomorphism between
Q(D(Q(c))) and Q(c) (Proposition 3.1.6, specified by the singleton-cluster–element cor-
respondence). Applying D to εQ(c) gives
D(εQ(c)) : D(Q(D(Q(c)))) →D(Q(c)) = C(c).
We call µ the multiplication of the coalescence monad.
13


<!-- page 14 -->

Proposition 4.1.6. µ is a natural transformation from C ◦C to C. Moreover, µ is a
natural isomorphism.
Proof. Naturality follows directly from the naturality of ε and the functoriality of D.
Isomorphism follows because ε is a canonical isomorphism and D preserves isomorphisms.
□
Remark 4.1.7. Under the canonical isomorphism, Q(D(Q(c))) and Q(c) are identi-
fied, so µc may be written as the identity.
Literally, µc is D(εQ(c)), not the identity
map. In the following, whenever a composite involving µ is concerned, Q(D(Q(c))) and
Q(c) are identified according to this canonical isomorphism; by Proposition 3.1.6, this
identification selects, in the isomorphism class, the representative εQ(c) specified by the
singleton-cluster–unique-element correspondence. After this, the verification of the three
monad axioms (Proposition 4.1.8) consists entirely of pointwise literal equalities of maps
in PNet, and no further choice of representative is involved.
Proposition 4.1.8 (Monad axioms).
The triple (C, η, µ) constitutes a monad on
PNet.
Proof. We need to verify associativity and the two unit laws.
First verify the first unit law:
µc ◦ηC(c) = idC(c).
By the second triangle identity, D(εQ(c)) ◦ηD(Q(c)) = idD(Q(c)). Since C(c) = D(Q(c)), we
have µc ◦ηC(c) = idC(c).
Next verify the second unit law:
µc ◦C(ηc) = idC(c).
Compute:
µc ◦C(ηc) = D(εQ(c)) ◦D(Q(ηc)) = D(εQ(c) ◦Q(ηc)).
By the first triangle identity, εQ(c) ◦Q(ηc) = idQ(c). Therefore
µc ◦C(ηc) = D(idQ(c)) = idD(Q(c)) = idC(c).
Finally verify associativity:
µc ◦µC(c) = µc ◦C(µc).
Under the canonical isomorphism of Remark 4.1.7, µc and µC(c) are both read as the iden-
tity, and C(µc) is also read as the identity. Thus both sides are composites of identities,
and associativity holds. If this identification is not adopted, then both sides are com-
posites of D(ε) and D(Q(D(ε))), and naturality of ε together with the triangle identities
gives the same natural transformation. Hence associativity holds.
All three axioms hold, and (C, η, µ) is called the coalescence monad. □
4.2
Main Characterization Theorem
Definition 4.2.1 (EM algebra).
An Eilenberg–Moore algebra for the coalescence
monad C is a pair (c, h), where c is a PNet object and h : C(c) →c is a PNet
morphism satisfying:
1. unit law: h ◦ηc = idc;
14


<!-- page 15 -->

2. associativity: h ◦µc = h ◦C(h).
A morphism (c, h) →(c′, h′) is a PNet morphism f : c →c′ satisfying
f ◦h = h′ ◦C(f).
Theorem 2 (Algebraic characterization). The algebras of the coalescence monad
are exactly the discrete-partition objects. Moreover, the structure map on every discrete-
partition object is unique: under the canonical isomorphism it is the identity.
Proof. The proof has two steps: existence and necessity.
Step 1: existence.
Let c = (X, ∆X) be a discrete-partition object, that is, every
cluster of ∆X is a singleton {x}. The quotient Q(c) has nodes all singleton clusters {x}.
Equipping it with the singleton partition gives C(c) = D(Q(c)), whose nodes are still all
singleton clusters {x}.
Define h : C(c) →c by
h({x}) = x.
This is a PNet morphism: weight conservation follows because quotienting and then
discretely quotienting again do not change edge weights; partition compatibility holds
because the target partition is the singleton partition. ηc sends x to {x}, so
h ◦ηc(x) = h({x}) = x.
Hence the unit law holds. For associativity, under the canonical isomorphism of Remark
4.1.7, µc is the identity, and C(h) is also the identity, so
h ◦µc = h = h ◦C(h).
Therefore (c, h) is an algebra.
Step 2: necessity. Let (c, h) be an algebra, with c = (X, P). By the unit law,
h ◦ηc = idX.
Take any cluster B ∈P. If B contains two distinct nodes x and x′, then
ηc(x) = B,
ηc(x′) = B.
Hence
h(B) = h(ηc(x)) = x,
h(B) = h(ηc(x′)) = x′.
But h is a single-valued node map, and h(B) cannot simultaneously equal two distinct
nodes x and x′, a contradiction. Therefore every cluster B contains only one node. Hence
P = ∆X, and c is a discrete-partition object.
In this case ηc is a node bijection, and its image is all singleton clusters. The unit law
h ◦ηc = idX forces
h({x}) = x.
Therefore h is uniquely determined on the entire node set of C(c). Hence the structure
map on every discrete-partition object is unique. □
Discussion. The core of this proof is that the quotient map ηc is many-to-one inside
clusters, while the structure map h must be single-valued. As long as two distinct nodes
appear in a cluster, the unit law requires h to take two distinct values on the same quotient
node, forming a section conflict. Discreteness is exactly the only way to eliminate this
conflict.
15


<!-- page 16 -->

4.3
Eilenberg–Moore Category and Kleisli Category
Theorem 3 (EM equivalence).
The Eilenberg–Moore category of the coalescence
monad is equivalent to WCN.
Proof. Define a functor U from the EM category to WCN. An object (c, h) is necessarily
a discrete-partition object by Theorem 2. Set
U(c, h) = Q(c).
Since c is discrete, Q(c) is canonically isomorphic to the underlying weighted network of
c via the singleton-cluster–element correspondence. A morphism f : (c, h) →(c′, h′) is a
PNet morphism f : c →c′; set
U(f) = Q(f).
Since Q is a functor, U preserves identities and composition.
Define a functor F from WCN to the EM category. For a WCN object X, set
F(X) = (D(X), hX),
where hX : C(D(X)) →D(X) is taken to be
hX = D(εX).
Here εX : Q(D(X)) →X is the counit of the adjunction Q ⊣D, the canonical iso-
morphism specified by the singleton-cluster–element correspondence. Hence D(εX) is a
PNet isomorphism.
Verify that F(X) satisfies the algebra laws. The unit law follows from the second
triangle identity:
hX ◦ηD(X) = D(εX) ◦ηD(X) = idD(X).
Associativity follows because µ is the identity under the canonical isomorphism and hX
is an isomorphism. Hence F(X) is an EM object.
For a WCN morphism g : X →Y , set
F(g) = D(g) : D(X) →D(Y ).
We need to verify that D(g) commutes with the structure maps:
D(g) ◦hX = hY ◦C(D(g)).
This equation follows directly from the naturality of ε. Hence F is a functor.
Now consider the two composites. First, U ◦F. For a WCN object X,
U(F(X)) = Q(D(X)).
And εX : Q(D(X)) →X is a canonical isomorphism, so U ◦F is naturally isomorphic to
the identity functor on WCN.
Next, F ◦U. For an EM object (c, h), by Theorem 2, c is discrete and h is unique.
Hence
F(U(c, h)) = (D(Q(c)), D(εQ(c))).
And D(Q(c)) and c have the canonical isomorphism specified by the singleton-cluster–
element correspondence, and this isomorphism makes h correspond to D(εQ(c)). Therefore
F ◦U is naturally isomorphic to the identity functor on the EM category.
16


<!-- page 17 -->

Both composites are naturally isomorphic to identity functors, so the EM category is
equivalent to WCN. □
Kleisli category. The objects of the Kleisli category of the coalescence monad C are
the same as those of PNet. For objects c and c′, a morphism c →c′ in the Kleisli
category is defined to be a morphism in PNet
c →C(c′) = D(Q(c′)).
That is, a Kleisli morphism is a partition-compatible map in PNet from c to the target
object c′ after coalescence and discrete partitioning D(Q(c′)).
By the natural bijection of the adjunction Q ⊣D, there is a one-to-one correspondence
PNet(c, D(Q(c′))) ∼= WCN(Q(c), Q(c′)).
Therefore a morphism c →c′ in Kleisli can be equivalently described as a morphism in
WCN
Q(c) →Q(c′).
In other words, a Kleisli morphism is the quotient map obtained by decomposing a
partition-compatible map along the quotient; its target is not an abstract discrete object,
but the coalescence of the target object c′ equipped with the discrete partition D(Q(c′)).
Composition is as follows. Let f : c →C(c′) correspond to g : Q(c) →Q(c′), and let
h : c′ →C(c′′) correspond to k : Q(c′) →Q(c′′). The Kleisli composite is
µc′′ ◦C(h) ◦f.
At the quotient level, C(h) = D(Q(h)), and Q(h) corresponds to k under the canonical
isomorphism; µc′′ is the identity under the canonical isomorphism. Therefore the Kleisli
composite at the quotient level is exactly
k ◦g : Q(c) →Q(c′′).
This agrees with composition in WCN.
The identity Kleisli morphism is ηc : c →
C(c), corresponding to idQ(c). Associativity follows from associativity in WCN and the
canonical-isomorphism property of µ. Hence the Kleisli category gives a graph decompo-
sition of partition-compatible maps: the source object is first quotiented by ηc, and then
expanded along the target D(Q(c′)).
4.4
Conditions and Boundary Remarks
First, µ is a natural isomorphism rather than a literal identity.
If the canonical iso-
morphism identification is refused, the monad axioms still hold, but all equations must
be written as commutative diagrams up to isomorphism. After adopting the canonical
isomorphism identification, µ may be read as the identity, and the idempotency of the
quotient construction is thereby exhibited.
Second, the necessity in Theorem 2 depends only on the unit law and the many-to-one
nature of η inside clusters. Partition compatibility, finite positive weight, and nonempty
partition blocks are premises and cannot be omitted. If empty clusters were allowed, the
definition of η would need to be adjusted separately; if zero-weight edges were allowed,
17


<!-- page 18 -->

quotient edge weights might be zero, and an additional convention would be needed as
to whether zero-weight edges are retained.
Third, in the EM equivalence, U sends (c, h) to Q(c), not directly to the underlying
network of c. Since c is discrete, Q(c) is canonically isomorphic to the underlying network
via the singleton-cluster–element correspondence. If one discusses non-discrete objects,
this equivalence does not hold.
Fourth, the target of a Kleisli morphism is D(Q(c′)), not an arbitrary discrete object.
The nodes of D(Q(c′)) are the quotient nodes of c′, that is, the clusters of c′. This for-
mulation is completely consistent with the adjunction isomorphism PNet(c, D(Q(c′))) ∼=
WCN(Q(c), Q(c′)).
Fifth, the loop case can be handled by a degenerate version of the complete graph:
expanding inside the same copy cloud into a complete graph, with weights distributed
equally. This treatment does not change any monad, algebra, or Kleisli equation in this
chapter; it only changes the organization of the swallowed terms. The main text adopts
loopless networks, so the above proofs hold under the loopless assumption.
Sixth, all constructions in this chapter are completed inside PNet and WCN. The
EM equivalence and the Kleisli description are directly derived from the standard defini-
tions of adjunctions and monads, and are consistent with Q, D, η, ε in the main adjunction
theorem.
5
Universal Property Characterization of Splitting
5.1
The Equal-Weight Cloud Construction
Definition 5.1.1 (Copy number and split network).
Let G = (V, E, w) be a
weighted network, and let n : V →Z>0 assign a positive integer copy number to each
node. Define the split network S(G, n) of G with respect to n as follows.
Node set: V ∼= {(x, i) : x ∈V, 1 ≤i ≤n(x)}.
Partition: for each x ∈V , let the cloud Bx = {(x, i) : 1 ≤i ≤n(x)}. These clouds
form a partition P ∼of V ∼.
Edge set and edge weights: for each original network edge {x, y} ∈E, x̸ = y, take all
copy pairs between the two endpoint clouds, that is, for each (x, i) ∈Bx and (y, j) ∈By,
add the edge {(x, i), (y, j)}, whose weight is defined by
w∼({(x, i), (y, j)}) = w({x, y})
n(x)n(y) .
There are no edges inside a cloud.
If the original network has a loop, it is handled
by the degenerate complete-graph method inside the cloud: for any two distinct copies
in the same cloud Bx, add an edge, and distribute the weight according to the loop
weight divided by the corresponding copy-number factor. The main text adopts loopless
networks, so the following only involves the complete bipartite structure between clouds.
Definition 5.1.2 (Cloud collapse). Define a node map c : V ∼→V by
c((x, i)) = x.
18


<!-- page 19 -->

That is, c collapses each cloud Bx to the original node x.
x
y
w({x, y})
Original edge
Bx = {(x, 1), . . . , (x, n(x))}
By = {(y, 1), . . . , (y, n(y))}
w({x,y})
n(x)n(y) on each copy edge
c
c
Legend: the split network places a complete bipartite
graph between clouds; the cloud collapse c((x, i)) = x is weight-conserving.
Figure 2: Equal-weight cloud construction and the cloud-collapse map.
Proposition 5.1.3. The cloud collapse c is a WCN morphism from S(G, n) to G.
Proof. Take any edge e = {x, y} of G. Its preimage is all cloud edges {(x, i), (y, j)},
where 1 ≤i ≤n(x) and 1 ≤j ≤n(y). There are n(x)n(y) such cloud edges. Each has
weight w({x, y})/(n(x)n(y)). Therefore the total preimage weight is
n(x)n(y) · w({x, y})
n(x)n(y) = w({x, y}).
If some edge of G had no preimage cloud edge, its weight would be zero, but all edge
weights of G are positive, so every edge has at least one preimage cloud edge. There
are no cloud edges mapped to non-edges, because the original network is loopless, the
endpoints of a cloud edge belong to different clouds, and their images are distinct original
nodes. The swallowing convention produces no additional contribution here. Hence c is
weight-conserving. □
Proposition 5.1.4 (Total weight preservation). The total weight of S(G, n) equals
the total weight of G.
Proof. Group by original edge. An original edge {x, y} contributes n(x)n(y) cloud edges
in the split network, each of weight w({x, y})/(n(x)n(y)), so the total contribution is
exactly w({x, y}). The sets of cloud edges corresponding to different original edges do
not overlap. Hence the total weights are equal. □
Proposition 5.1.5 (Cloud-constant property). Let f : S(G, n) →H be a WCN
morphism. If f is constant on every cloud Bx, then there exists a unique node map
g : V →U such that
f = g ◦c.
Here U is the node set of H.
Proof. For each x ∈V , choose any i ∈{1, . . . , n(x)}, and set g(x) = f((x, i)). Since f is
constant on Bx, g(x) does not depend on the choice of i. Then for any (x, i) ∈V ∼,
g(c((x, i))) = g(x) = f((x, i)).
19


<!-- page 20 -->

Hence f = g ◦c. If another g′ satisfies f = g′ ◦c, then for every x, g′(x) = g′(c((x, i))) =
f((x, i)) = g(x). Hence it is unique. □
5.2
Block-Constant Maps and Cloud-Collapse Decomposition
Definition 5.2.1 (Block-constant map). Let H be a WCN object. A WCN mor-
phism f : S(G, n) →H is called block-constant if for every x ∈V , f is constant on the
cloud Bx.
Denote by
Block(S(G, n), H)
the set of all block-constant weight-conserving maps from S(G, n) to H.
Proposition 5.2.2. Let f : S(G, n) →H be a block-constant map. Then f factors
uniquely through the cloud collapse c as
f = g ◦c,
where g : G →H is a node map. Moreover, g is weight-conserving if and only if f is
weight-conserving.
Proof. Existence and uniqueness of the factorization are given by Proposition 5.1.5. We
now prove the equivalence of weight conservation.
First suppose g is weight-conserving. Since c is weight-conserving, the composite g ◦c
is weight-conserving. Hence f is weight-conserving.
Conversely, suppose f is weight-conserving. Take any edge e of H. Compute the
weight-conservation sum for g at e:
Sg(e) =
∑︂
{x,y}∈E
{g(x),g(y)}=e
w({x, y}).
Compute the weight-conservation sum for f at e:
Sf(e) =
∑︂
{(x,i),(y,j)}∈E∼
{f((x,i)),f((y,j))}=e
w∼({(x, i), (y, j)}).
Since f is block-constant, f((x, i)) = g(x) and f((y, j)) = g(y). Therefore the condition
{f((x, i)), f((y, j))} = e is equivalent to {g(x), g(y)} = e. For each original edge {x, y}
satisfying this condition, the corresponding cloud edges number n(x)n(y), each of weight
w({x, y})/(n(x)n(y)), so the total contribution is w({x, y}). Cloud edges corresponding
to different original edges do not overlap. Hence
Sf(e) = Sg(e).
Since f is weight-conserving, Sf(e) = u(e), where u is the edge-weight function of H.
Therefore Sg(e) = u(e). Since e is arbitrary, g is weight-conserving. □
20


<!-- page 21 -->

5.3
Theorem 4: Universal Property of Splitting
Theorem 4 (Block-constant universal property). Let G be a WCN object, n :
V →Z>0 a copy number, S(G, n) the split network, and H an arbitrary WCN object.
Then the map
Θ : WCN(G, H) →Block(S(G, n), H)
defined by
Θ(g) = g ◦c
is a bijection. Its inverse is
Ξ(f)(x) = f((x, i)),
where i is any copy index satisfying 1 ≤i ≤n(x).
Proof. Proceed in four steps.
Step 1: Θ is well-defined. Take g : G →H a WCN morphism. Since c is a WCN
morphism, the composite g ◦c is a WCN morphism. For every x, c sends all nodes in
the cloud Bx to x, so g ◦c takes the value g(x) on Bx, hence is constant. Therefore
Θ(g) ∈Block(S(G, n), H).
Step 2: Ξ is well-defined. Take f ∈Block(S(G, n), H). For every x, f is constant
on Bx, so f((x, i)) does not depend on i. Set Ξ(f)(x) = f((x, i)). By Proposition 5.2.2,
Ξ(f) is weight-conserving, so Ξ(f) ∈WCN(G, H).
Step 3: mutual inverses. First consider Ξ ◦Θ. Take g ∈WCN(G, H). For any x,
Ξ(Θ(g))(x) = (g ◦c)((x, i)) = g(c((x, i))) = g(x).
Hence Ξ ◦Θ is the identity.
Next consider Θ ◦Ξ. Take f ∈Block(S(G, n), H). For any (x, i),
Θ(Ξ(f))((x, i)) = (Ξ(f) ◦c)((x, i)) = Ξ(f)(x) = f((x, i)).
Hence Θ ◦Ξ is the identity.
Step 4: bijection. By Step 3, Θ and Ξ are mutually inverse, so Θ is a bijection. □
Remark 5.3.1. The correspondence in Theorem 4 is decomposition along cloud collapse:
a block-constant map f factors uniquely as f = g◦c; its inverse is constant extension along
clouds: given g, let f take the value g(x) on each cloud. Decomposition and extension are
mutually inverse at the node level, and at the weight level Proposition 5.2.2 guarantees
equivalence of conservation.
5.4
Finite Example Verification and Algorithm Description
The following verification is a finite enumeration, used to check the counting and corre-
spondence of Theorem 4. This verification does not depend on external data sources and
uses only parameterized network examples.
Take the original network G to be a two-node network with nodes a, b and single edge
{a, b} of weight 2. Let the copy numbers be n(a) = n(b) = 2. The split network S(G, n)
has nodes a0, a1, b0, b1. The clouds are Ba = {a0, a1} and Bb = {b0, b1}. The cloud edges
are four pairs: {a0, b0}, {a0, b1}, {a1, b0}, {a1, b1}, each of weight 2/(2 · 2) = 0.5.
Take the target network H to be a two-node network with nodes t0, t1 and single edge
{t0, t1} of weight 2.
21


<!-- page 22 -->

Enumerate all node maps from S(G, n) to H, 24 = 16 in total. Filter out block-
constant maps: maps that are constant on Ba and constant on Bb. There are 2 · 2 = 4
such maps. For each block-constant map f, compute the total preimage weight of the
target edge {t0, t1}. If f takes t0 on Ba and t1 on Bb, then the two endpoints of all
four cloud edges have images t0 and t1, so all map to the target edge, and the total
contribution is 4 · 0.5 = 2, equal to the target edge weight. If f takes the same value on
Ba and Bb, then the two endpoints of all four cloud edges have the same image, so by the
swallowing convention they are not counted, and the total contribution is 0, not equal to
the target edge weight. Therefore two maps survive in the block-constant direction.
Enumerate all node maps from G to H, 22 = 4 in total. If g(a)̸ = g(b), then the
original edge {a, b} maps to the target edge and contributes 2, equal to the target edge
weight; if g(a) = g(b), then the original edge is swallowed and contributes 0, which does
not satisfy the condition. Therefore two maps survive in the original network direction.
Along the cloud collapse c, the block-constant maps f and the maps g correspond one-
to-one: g(a) equals the constant value of f on Ba, and g(b) equals the constant value
of f on Bb. The counts on the two sides are equal, and the correspondence agrees with
Theorem 4.
Algorithm description (technical scheme replacing code implementation). Input: the
node set, edge set, and edge weights of the original network G, the copy number n, and
the node set, edge set, and edge weights of the target network H. Step 1: construct the
split network S(G, n): generate nodes (x, i), generate clouds Bx, and for each original
edge {x, y}, generate all cloud edges and assign weight w({x, y})/(n(x)n(y)). Step 2:
enumerate all node maps from S(G, n) to H. Step 3: filter out block-constant maps: for
each cloud Bx, check whether the map takes the same target node on that cloud. Step
4: for each block-constant map, compute the total preimage weight of each edge of H,
and retain those satisfying weight conservation. Step 5: enumerate all node maps from G
to H, compute the weight-conservation condition, and retain those satisfying it. Step 6:
establish the correspondence between the two sides via the cloud collapse c: g(x) equals
the constant value of f on Bx. Step 7: output the counts and correspondence on both
sides. This algorithm is a finite enumeration with no random component and can be
parameterized: the number of original network nodes, edge weights, copy numbers, and
target edge weights can all be varied within finite ranges.
5.5
Reading and Boundaries
Theorem 4 gives the precise identity of the splitting operator on the class of block-
constant maps: block-constant weight-conserving maps from the split network to an
arbitrary target are in one-to-one correspondence with weight-conserving maps from the
original network to the same target. The correspondence is decomposition along cloud
collapse, and its inverse is constant extension along clouds. The universal property of
coalescence is given by Theorem 1, in the outgoing-map direction; the universal property
of splitting is given by Theorem 4, in the block-constant outgoing-map direction. Within
the block-constant range, the splitting construction and cloud collapse give mutually
inverse correspondences.
The block-constant restriction cannot be removed. We now give a complete enumera-
tion of non-block-constant weight-conserving maps, showing that relaxing the restriction
destroys the one-to-one correspondence.
22


<!-- page 23 -->

Again take the original network G to be a two-node single edge of weight 2, with copy
numbers each 2, and the split network S(G, n) with four nodes and four cloud edges each
of weight 0.5. Take the target network H to be a two-node network with nodes t0, t1 and
single edge weight 1. The number of weight-conserving maps from the original network
G to H is 0: if the original edge weight 2 maps to the target edge, it contributes 2, not
equal to 1; if it is swallowed, it contributes 0, also not equal to 1.
On the split network S(G, n), weight conservation holds if and only if exactly two
of the four cloud edges cross the cut (each cloud edge has weight 0.5, and the total
contribution of two crossing edges is exactly 1.0). Enumerating all 16 node maps, classify
by the number k of copies in cloud a taking t0 and the number m of copies in cloud b
taking t0. The number of crossing edges is k(2 −m) + (2 −k)m, and the conservation
condition is equivalent to k = 1 or m = 1. The maps satisfying the condition are exactly
12, divided into two classes.
First class, diagonal type, k = m = 1, 4 maps: each cloud takes two values. A typical
one is
f(a0) = t0,
f(a1) = t1,
f(b0) = t1,
f(b1) = t0.
Check edge by edge: cloud edges {a0, b0} and {a1, b1} cross the cut, each contributing 0.5;
cloud edges {a0, b1} and {a1, b0} have the same image and are swallowed, contributing 0.
The total contribution is 1.0, equal to the target edge weight. Swapping t0 and t1 gives
the second map; choosing the other diagonal pair of cloud edges gives the other two.
Second class, one-sided type, exactly one cloud takes two values and the other cloud
is constant, 8 maps. A typical one is
f(a0) = f(a1) = t0,
f(b0) = t0,
f(b1) = t1.
Check edge by edge: cloud edges {a0, b1} and {a1, b1} cross the cut, each contributing 0.5;
cloud edges {a0, b0} and {a1, b0} have the same image and are swallowed, contributing 0.
The total contribution is 1.0, equal to the target edge weight. The symmetric case where
cloud a is constant and cloud b splits gives the other 4.
Neither class of maps is block-constant. If f factors through the cloud collapse c, that
is, if there exists g with f = g◦c, then for each cloud, the value of g on the original node of
that cloud must simultaneously equal the values of f on the two copies in that cloud; but
at least one cloud takes two values in the diagonal and one-sided maps, a contradiction.
Therefore none of these 12 maps factors through any node-level cloud collapse.
The
block-constant direction has 0 maps, and the original network direction also has 0 maps;
if the class of maps is relaxed to all weight-conserving maps, the split network direction
has 12 maps, the original network direction has 0 maps, and the bijection breaks down
as 12 versus 0. The obstruction lies at the node level, prior to any repair at the weight
level.
Therefore the block-constant prefix is not a technical temporary restriction. A multi-
valued map inside a cloud refuses decomposition already at the node level, and its ex-
istence makes any relaxed correspondence count-theoretically irreparable; moreover, the
one-sided examples show that the obstruction is not limited to the diagonal configuration
where both clouds split: a single cloud splitting is already enough to produce a conserving
map that refuses decomposition. Full functoriality beyond block-constant maps remains
conditionally registered; its verification requires a fiber structure over the complete bi-
partite clouds, that is, a further grouping inside the copy clouds. The carrier of this
structure should be a split-network category equipped with copy-number data. In that
23


<!-- page 24 -->

category, multi-valued maps inside clouds can be decomposed at the fiber level, while the
node-level cloud collapse recovers only the block-constant part.
5.6
Conditions and Risks
First, copy numbers must be positive integers. If n(x) = 0, then the cloud Bx is empty,
the cloud collapse is undefined at that node, and the nonempty-block condition of the
split network partition is also violated. All constructions in this paper assume n(x) ≥1.
Second, original network edge weights must be positive. If zero-weight edges were
allowed, cloud edge weights could be zero, quotient edge weights could be zero, and the
swallowing convention would require an additional statement as to whether zero-weight
edges are retained. This paper discusses finite positive-weight networks, so this degenerate
case does not arise.
Third, looplessness of the original network is the main convention.
If loops were
allowed, the degenerate complete-graph version inside a cloud would require a separate
definition of the cloud edge set and weight distribution. This treatment would not change
the decomposition and extension structure of Theorem 4; it would only change the orga-
nization of the intra-cloud edge terms.
Fourth, the block-constant definition is relative to the partition clouds of the split net-
work. If the target network carries a partition and partition compatibility is required, then
the block-constant condition must be used jointly with the target partition-compatibility
condition. Theorem 4 involves only WCN morphisms, so the target partition does not
enter the correspondence.
Fifth, Theorem 4 gives a one-to-one correspondence between sets of maps, not a
category equivalence. The splitting construction itself is not defined as a functor; to
organize it as a functor, one needs a category carrying copy-number data and must handle
the fiber structure inside clouds. At present it is registered as a conditional proposition,
whose boundary is coordinated by the non-block-constant examples.
Sixth, the cloud collapse c is a WCN morphism and can also be regarded as a PNet
morphism from the partitioned network S(G, n) to D(G), because each cloud Bx is sent
to the singleton {x}. This observation keeps terminology consistent with Q, D, η, ε in the
main adjunction theorem, but the proof of Theorem 4 does not depend on the adjunction
structure; it depends only on finite-sum computations of the cloud construction.
Seventh, the enumeration counts and correspondences in the finite example verifica-
tion are constructive checks and do not constitute a proof for all examples. The proof
for all examples is given by the weight-conservation equivalence of Theorem 4. Finite
verification is used only to check the consistency of counts and correspondences under
specific parameters.
24


<!-- page 25 -->

6
Algebraic Reading of Truncation Residue
6.1
Problem Framework
The coalescence operation Q sends a partitioned network c = (X, E, w, P) to the quotient
network Q(c). The quotient nodes are the clusters of the partition P. Intra-cluster edges
are swallowed, and inter-cluster edge weights are aggregated as the sum of cross-cluster
original edge weights. If a cluster B contains more than one node, then Q is many-to-
one on B: distinct nodes x and x′ are sent to the same quotient node B. This loss of
distinction caused by many-to-one identification is called the truncation residue.
The question discussed in this section is whether this residue can obtain a rigorous
identity inside the categorical structure already established in this paper. This paper
has constructed the coalescence monad C = D ◦Q, whose unit η is the quotient map,
and whose multiplication µ is the identity up to canonical isomorphism. The Eilenberg–
Moore algebra characterization gives a candidate identity: the algebras of the coalescence
monad are exactly the objects on which coalescence has lost nothing. We now explain
step by step the content, proof dependencies, applicable boundaries, and non-extrapolable
aspects of this identity.
6.2
Residue-Vanishing Property of Algebraic Objects
Definition 6.2.1 (Coalescence monad algebra). An Eilenberg–Moore algebra for
the coalescence monad C is a pair (c, h), where c is a PNet object and h : C(c) →c is a
PNet morphism satisfying:
1. unit law: h ◦ηc = idc;
2. associativity: h ◦µc = h ◦C(h).
Proposition 6.2.2. Let (c, h) be a coalescence monad algebra, with c = (X, E, w, P).
Then P is the singleton partition, and h is uniquely the identity up to canonical isomor-
phism.
Proof. Take any cluster B ∈P. If B contains two distinct nodes x and x′, then by the
definition of ηc,
ηc(x) = B,
ηc(x′) = B.
By the unit law,
h(B) = h(ηc(x)) = x,
and simultaneously
h(B) = h(ηc(x′)) = x′.
But h is a node map, hence single-valued, and cannot simultaneously equal two distinct
nodes x and x′. Contradiction. Therefore every cluster B contains only one node. Since
B is arbitrary, P is the singleton partition.
In this case ηc is a node bijection, and the nodes of C(c) = D(Q(c)) are all singleton
clusters {x}. The unit law h ◦ηc = idc forces
h({x}) = x.
25


<!-- page 26 -->

Therefore h is uniquely determined on the entire node set of C(c). Hence h is uniquely
the identity up to canonical isomorphism. □
Semantic reading: in an algebraic object there is no multi-node cluster merged by the
quotient map. The information loss of coalescence on multi-node clusters cannot occur
on an algebraic object. Therefore “truncation has been completed” is equivalent to “the
residue is zero.”
6.3
Algebraic Identity of the Residue
By Proposition 6.2.2, the truncation residue is not an additional structure inside an EM
object, but an obstruction to being an EM object. For a non-discrete partitioned object
c, there is no h making (c, h) an algebra. The residue appears as the non-singleton fibers
of ηc: when the size of a fiber B is greater than 1, distinct nodes in B are merged into
the same quotient node. This numerical fact itself is readable in PNet, but it does not
enter the morphism structure of the EM category.
The EM category is equivalent to WCN. The equivalence is given by U(c, h) = Q(c)
and F(X) = (D(X), D(εX)). Since an algebraic object c is discrete, Q(c) is canonically
isomorphic to the underlying weighted network of c via the singleton-cluster–element
correspondence. Therefore the EM side carries no partition information; the singleton
partition is the only partition. The equivalence says: after the residue vanishes, the object
side and the ordinary weighted-network side have no additional structure. The algebraic
identity of the residue is therefore “an obstruction absorbed into the equivalence,” rather
than an independent object.
This does not mean that the residue does not exist mathematically. It exists in the
fibers of ηc over non-algebraic objects c. But it does not appear as an EM object or a
WCN object. Any attempt to objectify the residue requires introducing a new category
or new structure outside PNet.
6.4
Treatment of External Descriptions
All assertions in this section use only the standard definitions of PNet, WCN, Q, D, C,
η, µ, and the Eilenberg–Moore category. If other theoretical programs provide geometric
or parametrized descriptions of the truncation residue, those descriptions belong to the
objects of other programs, and their definitions are irrelevant to any proof in this paper.
The only internal characterization used in this framework is “an algebra is an object on
which coalescence has lost nothing.” This characterization is derived entirely from the
section conflict in 6.2. External terminology enters neither the proof of Proposition 6.2.2
nor the EM equivalence and Kleisli description. Therefore this section is self-contained:
the reader only needs the categorical and monadic structure already established in this
paper to verify it step by step.
6.5
Transplantation Conditions and Non-Extrapolability
The argument of Proposition 6.2.2 depends on the following conditions:
1. The source object carries a partition P. The partition gives clusters, and clusters
are the fibers of the quotient map.
26


<!-- page 27 -->

2. ηc is many-to-one on every cluster unless the cluster is a singleton.
3. The structure map h is a node map, hence single-valued.
4. The unit law h ◦ηc = idc requires h to recover the original node on every fiber of
ηc.
If the partition is removed, the many-to-one fibers are undefined, and the section conflict
does not appear. If h is allowed to be non-single-valued, the algebra definition changes. If
empty clusters are allowed, the definition of ηc must be adjusted separately, and quotient
objects may have nodes without preimages. If zero-weight edges are allowed, quotient
edge weights may be zero, and the EM equivalence requires an additional convention as to
whether zero-weight edges are retained. Therefore, to transplant “an algebra is an object
on which coalescence has lost nothing” to a non-partitioned context, one must re-establish
a similar conflict between a many-to-one projection and a single-valued structure map.
Without that conflict, the conclusion does not hold.
6.6
Two Decompositions: Kleisli and EM
EM decomposition: an algebraic object is an object on which the residue vanishes. U
from the EM category to WCN gives an equivalence. Kleisli decomposition: objects are
the same as PNet; a morphism c →c′ is a partition-compatible map in PNet from c to
D(Q(c′)), which by the adjunction isomorphism equals WCN(Q(c), Q(c′)).
The former decomposes existing maps: from the quotient object back to the original
object, but only when the residue is zero. The latter constructs new maps: first quotient
the source, then discretize the target. The two decompositions correspond respectively
to the two standard decompositions of an adjunction and provide a starting point for the
study of reconnection operators. Reconnection itself is outside the scope of this section.
6.7
Conclusion and Risks
Conclusion: the truncation residue obtains a rigorous algebraic reading. The algebras of
the coalescence monad are exactly the discrete-partition objects, and the structure map
is unique. Therefore an algebraic object is exactly an object on which coalescence has lost
nothing. The EM category being equivalent to WCN shows that this identity is internally
consistent and carries no additional structure. This conclusion holds definitively within
the framework of PNet and WCN.
Risks and limitations:
First, this section gives a semantic reading, not a newly constructed categorical object.
The residue has no independent morphisms and universal properties.
Any assertion
treating this reading as a cross-domain isomorphism goes beyond the framework of this
paper.
Second, the EM equivalence is a category equivalence, not an isomorphism.
The
equivalence depends on reading µ as the identity under the canonical isomorphism. If this
identification is refused, the equivalence still holds, but must be written as an isomorphism
natural transformation.
27


<!-- page 28 -->

Third, the necessity in Proposition 6.2.2 depends on partitions, nonempty clusters,
finite positive-weight networks, and single-valued node maps. Weakening the conditions
requires re-verifying the section conflict.
Fourth, finite example verification only checks counts and conflicts; it does not replace
a general proof.
Fifth, if external geometric or parametrized descriptions appear, they must be re-
garded as irrelevant analogies and must not be used for derivation. The only valid residue
characterization within the framework of this paper is: an algebra is an object on which
coalescence has lost nothing.
7
Open Boundaries and Honest Declaration
This chapter registers four boundaries. Each boundary explains where the proved conclu-
sions of this paper hold and where they stop. The boundary statements themselves are
not new theorems, nor do they replace proofs; their basis is the definitions, propositions,
and constructions of the preceding text. This chapter introduces no external objects,
external data, or cross-domain identity assertions.
7.1
Boundary Framework
The working categories of this paper are WCN and PNet. Objects are finite positive-
weight loopless networks, and partitions are nonempty. Morphisms are weight-conserving
maps and partition-compatible maps. The core constructions include the quotient functor
Q, the discrete-partition functor D, the coalescence endofunctor C = D ◦Q, the unit η,
the multiplication µ, the Eilenberg–Moore category, and the Kleisli category. The four
boundaries concern the adjunction input, the monad structure, the splitting universal
property, and the residue reading.
7.2
Input Boundary of the Adjunction
Theorem 1 and its natural bijection use only the following: the definition of weight con-
servation in WCN; the stage-by-stage effect of the swallowing convention; the definition
of quotient edge weights as finite sums of cross-cluster original edge weights; and the guar-
antee by partition compatibility that the image of each source cluster lies in a unique
target cluster. These are all internal to PNet and WCN. Adjunctions, unit, counit,
and triangle identities are used in standard categorical form; this paper only uses their
statements and does not depend on additional geometry or parameters.
Applicable conditions: networks have finite positive weights; partitions are nonempty;
the main text adopts loopless networks. If zero-weight edges are allowed, quotient edge
weights may be zero, and an additional statement is needed as to whether the swallowing
convention counts zero-weight edges. If loops are allowed, they can be handled by the
degenerate complete-graph method inside clouds, but the main text does not develop
this. Empty clusters are not allowed; otherwise η is undefined, and quotient objects may
have nodes without preimages.
28


<!-- page 29 -->

Non-extrapolable points: if the swallowing convention is cancelled, weight conserva-
tion of composite maps no longer holds; if the structure map is allowed to be non-single-
valued, the algebraic characterization changes; if the target network carries a partition,
weight conservation and partition compatibility must be used jointly. Finite example
enumeration is used only to check counts and correspondences and does not bear proof
obligations.
7.3
Boundary of the Monad
The coalescence endofunctor is C = D ◦Q.
The unit η is the quotient map.
The
multiplication µ is D(ε), where ε is the canonical isomorphism between Q(D(X)) and X
(specified by the singleton-cluster–element correspondence, Proposition 3.1.6). Under the
canonical isomorphism, µ is read as the identity. The three axioms follow directly from
the triangle identities and the idempotency of the quotient construction: the two unit
laws correspond respectively to the two triangle identities, and associativity degenerates
to a composite of identities when µ is read as the identity.
Applicable conditions: adopt the canonical isomorphism identification of Q(D(X))
and X, and take the representative ε in the Aut(X)-torsor specified by the singleton-
cluster–element correspondence. If this identification is refused, µ is still a natural iso-
morphism, the monad axioms still hold, but all equations must be written as commutative
diagrams up to isomorphism. The idempotency of the quotient construction guarantees
that µ degenerates; this is the source limitation on the structural depth of the coalescence
monad.
Non-extrapolable points: if the quotient construction is not idempotent, µ is not
the identity, the monad structure is deeper, and this paper does not treat it. In a non-
partitioned context there are no many-to-one fibers of η inside clusters, the section conflict
of Theorem 2 does not appear, and the algebraic characterization does not apply. Zero-
weight edges, empty clusters, and the loop degenerate case require re-checking the unit
laws and the definition of quotient edge weights.
Risks: µ is not literally the identity map; moreover, the isomorphism ε is not unique
when X has nontrivial automorphisms (the torsor structure of Proposition 3.1.6). If the
canonical isomorphism identification is ignored, associativity is not a literal equation.
This paper explicitly adopts this identification and specifies the canonical representative;
under this convention all equations are literal equations, and their cross-object coherence
is guaranteed by the naturality of ε.
7.4
Boundary of Splitting
Theorem 4 gives the block-constant universal property: block-constant weight-conserving
maps from the split network to an arbitrary target are in one-to-one correspondence with
weight-conserving maps from the original network to the same target. The correspondence
is decomposition along cloud collapse, and its inverse is constant extension along clouds.
Cloud collapse itself is weight-conserving: all cloud edges of each original edge carry the
original edge weight divided by the product of the copy numbers at the two endpoints,
and after aggregation they return to the original edge weight.
Applicable conditions: copy numbers are positive integers; original network edge
weights are positive; the intra-cloud structure is complete bipartite; and maps are con-
29


<!-- page 30 -->

stant on every copy cloud. The block-constant restriction cannot be removed. In the
example with two nodes, single edge weight 2, and copy numbers each 2, there exist
weight-conserving but non-block-constant maps: they take two values inside a cloud,
and their total contribution to the target edge still equals the target edge weight, but
they refuse decomposition along cloud collapse. If the class of maps is relaxed to all
weight-conserving maps, the split network direction has 12 maps (4 diagonal type and
8 one-sided type), while the original network direction has 0, and the bijection breaks
down as 12 versus 0. The obstruction lies at the node level, prior to any repair at the
weight level.
Non-extrapolable points: full functoriality beyond block-constant maps cannot be
deduced from Theorem 4. Its verification requires a fiber structure over the complete
bipartite clouds, that is, a further grouping inside the copy clouds; the carrier of this
structure should be a split-network category equipped with copy-number data. In that
category, multi-valued maps inside clouds can be decomposed at the fiber level, while the
node-level cloud collapse recovers only the block-constant part. This extension is outside
the scope of this paper.
Risks: Theorem 4 gives a one-to-one correspondence between sets of maps, not a
category equivalence. The splitting construction is not organized as a functor; if the
target network carries a partition, Theorem 4 must be used jointly with the partition-
compatibility condition.
7.5
Boundary of the Residue Reading
The algebraic reading of the truncation residue is as follows: the algebras of the coales-
cence monad are exactly the discrete-partition objects, and the structure map is unique.
The truncation residue appears as the non-singleton fibers of the quotient map η; when
the fiber size is greater than one, distinct nodes in that fiber are merged into the same
quotient node, and the single-valuedness of the structure map conflicts with the unit law.
The Eilenberg–Moore category being equivalent to WCN shows that after the residue
vanishes, the object side carries no additional partition information.
Applicable conditions: partitions are nonempty; networks have finite positive weights;
structure maps are single-valued node maps; the unit law holds.
This reading is an
algebraic identity internal to the operator family, not a cross-domain object isomorphism.
Any cross-domain geometric or parametrized interpretation does not belong to the scope
of this paper and does not participate in its proofs. The only residue characterization
used within the framework of this paper is: an algebra is an object on which coalescence
has lost nothing.
Non-extrapolable points: if the partition is removed, many-to-one fibers are undefined,
and the section conflict does not appear; if the structure map is allowed to be non-single-
valued, the algebra definition changes; if empty clusters or zero-weight edges are allowed,
the quotient object and unit laws require separate conventions. Any stronger assertion of
unity requires new categories, new morphisms, and new universal properties, which this
paper neither provides nor claims.
Risks: the Eilenberg–Moore equivalence is a category equivalence rather than an
isomorphism. If the canonical isomorphism identification is refused, the equivalence still
holds, but must be restated using isomorphism natural transformations.
30


<!-- page 31 -->

7.6
Applicable Domain and Risks
Definitively valid range: within WCN and PNet, under finite positive-weight loopless
networks, nonempty partitions, the class of block-constant maps, and the canonical iso-
morphism identification, the conclusions of Sections 2 through 6 hold. The adjunction,
monad, algebraic characterization, Eilenberg–Moore equivalence, Kleisli description, and
block-constant universal property are all internally consistent within this range.
Range awaiting verification: splitting functoriality beyond block-constant maps; al-
gebraic transplantation to a non-partitioned context; degenerate cases with zero-weight
edges, empty clusters, or loops; and the joint condition when the target network carries
a partition. These are not among the proved conclusions of this paper.
Potential defects and conventions: if the canonical isomorphism identification is not
accepted, all equations involving µ and ε must be rewritten as commutative diagrams up
to isomorphism; if maps are non-single-valued, the algebraic characterization changes; if
the quotient construction is not idempotent, the monad structure is deeper. This chapter
does not depend on external data sources and does not conduct numerical experiments;
finite examples are used only for boundary illustration and can be recomputed by hand.
Any assertion beyond the above applicable domain is outside the framework of this paper.
8
Conclusion
This paper has completed the categorical structure of coalescence and splitting on the
category of weighted networks WCN and the category of partitioned networks PNet.
First, the quotient functor Q and the discrete-partition functor D form an adjunction
Q ⊣D. The unit η is the quotient map, and the counit ε is the canonical isomorphism
specified by the singleton-cluster–element correspondence; all isomorphisms form a torsor
under the automorphism group of the target network (Proposition 3.1.6), and under
the canonical isomorphism identification ε is written as the identity. The two triangle
identities hold term by term.
The adjunction isomorphism is given by Φ(g) = g ◦η
and Ψ(f)(B) = f(x), which are mutually inverse; naturality holds pointwise in both
variables. This construction uses only finite-sum aggregation of weight conservation, the
stage-by-stage effect of the swallowing convention, and partition compatibility.
Second, the adjunction induces the coalescence monad C = D ◦Q. The unit is η, and
the multiplication is D(ε), which is the identity under the canonical isomorphism. Asso-
ciativity and the two unit laws are given by the triangle identities and the idempotency
of the quotient construction. The Eilenberg–Moore algebras of the coalescence monad
are exactly the discrete-partition objects, and the structure map is unique. The proof
depends on the section conflict between the many-to-one quotient map inside clusters
and the single-valuedness of the structure map: if a cluster contains two distinct nodes,
the unit law requires the same quotient node to map simultaneously to two distinct orig-
inal nodes, a contradiction. Therefore an algebraic object is exactly an object on which
coalescence has lost nothing.
Third, the Eilenberg–Moore category is equivalent to WCN.
The objects of the
Kleisli category are the same as those of PNet; a morphism c →c′ is a partition-
compatible map in PNet from c to D(Q(c′)), which by the adjunction isomorphism
31


<!-- page 32 -->

equals WCN(Q(c), Q(c′)). Its composition at the quotient level is ordinary composition,
and the identity Kleisli morphism is η. The two decompositions correspond respectively
to constructing new maps and decomposing existing maps.
Fourth, the universal property of the splitting operator is given by the equal-weight
cloud construction. Between copy clouds one takes the complete bipartite structure, and
each cloud edge weight is the original edge weight divided by the product of the copy
numbers at the two endpoints; cloud collapse is weight-conserving, and total weight is
preserved. Block-constant weight-conserving maps from the split network to an arbitrary
target are in one-to-one correspondence with weight-conserving maps from the original
network to the same target; the forward direction is decomposition along cloud collapse,
and the reverse direction is constant extension along clouds.
The block-constant re-
striction cannot be removed: multi-valued weight-conserving maps inside a cloud refuse
decomposition at the node level, and relaxing the restriction breaks the correspondence;
in the example with two nodes, single edge weight 2, copy numbers each 2, and target
edge weight 1, there are exactly 12 non-block-constant conserving maps (4 diagonal type
and 8 one-sided type), while the original network direction has 0, a breakdown of 12
versus 0.
Fifth, the truncation residue obtains an algebraic reading. The residue appears as
the non-singleton fibers of the quotient map; when the fiber size is greater than one, the
single-valuedness of the structure map conflicts with the unit law. The Eilenberg–Moore
equivalence shows that after the residue vanishes, the object side carries no additional
partition information. This identity is confined to the interior of the operator family and
is not a cross-domain isomorphism.
Definitively valid range: under finite positive-weight loopless networks, nonempty par-
titions, the class of block-constant maps, and the canonical isomorphism identification,
the above conclusions hold. Range awaiting verification or maintained as conditional reg-
istration: splitting functoriality beyond block-constant maps; algebraic transplantation
to a non-partitioned context; degenerate cases with zero-weight edges, empty clusters, or
loops; and the joint condition when the target network carries a partition. If the canoni-
cal isomorphism identification is refused, equations involving µ and ε must be rewritten
as commutative diagrams up to isomorphism, and the conclusions remain unchanged; the
uniqueness of the isomorphism ε holds only when the target has no automorphisms, and
all arguments in this paper depend only on its canonicity. If the quotient construction is
not idempotent, the monad structure is deeper and is outside the scope of this paper.
Therefore, in the pair of birth-and-death operators of coalescence and splitting, the
side with the clearest structure consists of three layers: adjunction, monad, algebraic
characterization, and block-constant universal property; the truncation residue obtains a
rigorous algebraic identity inside the operator family, and its boundary is jointly delin-
eated by the block-constant condition and non-block-constant examples.
Remark
The translation of this article was done by DeepSeek, and the mathematical modeling
and the literature review of this article were assisted by DeepSeek.
32


<!-- page 33 -->

References
[1]
Mac Lane, Saunders. Categories for the Working Mathematician. 2nd ed. Graduate
Texts in Mathematics 5. New York: Springer, 1998. (Standard source for adjunctions,
monads, and triangle identities.)
[2]
Ad´amek, Jiˇr´ı, Horst Herrlich, and George E. Strecker. Abstract and Concrete Cate-
gories: The Joy of Cats. New York: John Wiley & Sons, 1990. (Standard reference
for concrete categories and quotient constructions.)
[3]
Riehl, Emily. Category Theory in Context. Mineola, NY: Dover Publications, 2016.
(Modern textbook treatment of adjunctions and monads.)
[4]
Awodey, Steve. Category Theory. 2nd ed. Oxford Logic Guides 52. Oxford: Oxford
University Press, 2010. (Definition and equivalent formulations of adjunctions.)
[5]
Eilenberg, Samuel, and John C. Moore. “Adjoint Functors and Triples.” Illinois
Journal of Mathematics 9, no. 3 (1965): 381–398. (Original source for the Eilenberg–
Moore category.)
[6]
Kleisli, Heinrich. “Every Standard Construction Is Induced by a Pair of Adjoint
Functors.” Proceedings of the American Mathematical Society 16, no. 3 (1965): 544–
546. (Original source for the Kleisli category.)
[7]
Barr, Michael, and Charles Wells. Toposes, Triples and Theories. Grundlehren der
mathematischen Wissenschaften 278. New York: Springer-Verlag, 1985. (Systematic
theory of monads.)
[8]
Fiedler, Miroslav. “Algebraic Connectivity of Graphs.” Czechoslovak Mathematical
Journal 23, no. 98 (1973): 298–305. (Spectral background for weighted networks.)
[9]
Chung, Fan R. K. Spectral Graph Theory. CBMS Regional Conference Series in
Mathematics 92. Providence, RI: American Mathematical Society, 1997. (Standard
theory of graph Laplacians.)
[10] Bollob´as, B´ela. Modern Graph Theory. Graduate Texts in Mathematics 184. New
York: Springer-Verlag, 1998. (Standard textbook treatment of networks and combi-
natorial structures.)
[14] Zhou, Changzheng, and Ziqing Zhou. “The Ladder of Truncation A: A Unified Cri-
terion for Hard Truncation, Soft Truncation, and Meta-Truncation.” Zenodo, 2026.
https://doi.org/10.5281/zenodo.23148873.
[15] Zhou, Changzheng, and Ziqing Zhou. “The Ladder of Truncation B: The Paradigm
of Algebraic Hard Truncation—From Hurwitz’s Theorem to G2 Rigid Anchoring.”
Zenodo, 2026. https://doi.org/10.5281/zenodo.23151835.
[16] Zhou, Changzheng, and Ziqing Zhou. “The Ladder of Truncation C: Spectral Gap
Preservation and Regularity Boundaries—Second-Order Convergence of Elliptic Op-
erator Discretizations and the Infeasibility Boundary Calibration for the Three-
Dimensional Navier–Stokes Problem.” Zenodo, 2026. https://doi.org/10.5281/
zenodo.23156381.
33


<!-- page 34 -->

[17] Zhou, Changzheng, and Ziqing Zhou. “The Ladder of Truncation D: An Introduc-
tory Anatomy of Geometric Soft Truncation—Explicit Construction of the Five
Configuration, Exact Volume Arithmetic, and Dimensional Fate.” Zenodo, 2026.
https://doi.org/10.5281/zenodo.23177031.
[18] Zhou, Changzheng, and Ziqing Zhou. “The Ladder of Truncation E: Bookkeeping
Recalculation of the Four-Dimensional Kakeya Combinatorial Ceiling—Lattice Ex-
tremality Conjecture, Fixed-Order Scheme Classes, and the Information Kernel Cri-
terion.” Zenodo, 2026. https://doi.org/10.5281/zenodo.23179661.
[19] Zhou, Changzheng, and Ziqing Zhou. “The Ladder of Truncation F: Meta-
Truncation—The Non-Self-Bootstrapping of the Rule Ladder and the Three-Layer
Rigid Architecture.” Zenodo, 2026. https://doi.org/10.5281/zenodo.23182796.
[20] Zhou, Changzheng, and Ziqing Zhou. “The Ladder of Truncation G: Categorical
Unification—A Diagonalization Witness of Three Truncation Traditions in the Cat-
egory of Sets.” Zenodo, 2026. https://doi.org/10.5281/zenodo.23200767.
[21] Zhou, Changzheng, and Ziqing Zhou. “The Ladder of Truncation H: Residue as
Boundary—Topological Effects of Truncation Points and Global Reconstruction of
Hierarchical Chains.” Zenodo, 2026. https://doi.org/10.5281/zenodo.23202905.
[22] Zhou, Changzheng, and Ziqing Zhou. “The Ladder of Truncation I: Application
Landscape and Open Boundaries—Cosmology, Origin of Life, Cryptography, and
the Honest List.” Zenodo, 2026. https://doi.org/10.5281/zenodo.23206128.
[23] Zhou, Changzheng, and Ziqing Zhou. “The Ladder of Truncation J: Failure of In-
jectivity at the Budget Crossing—Three-Tiered Truncation Completion for Strings,
the Planck Scale, and Cosmic Selection.” Zenodo, 2026. https://doi.org/10.5281/
zenodo.23226010.
Appendix A: Finite Enumeration Verification Proto-
col, Algorithm Description, and Results
Declaration: the four verifications in this appendix are all finite enumerations. The pseu-
docode is written as language-independent step-by-step instructions, and any standard
environment executing the steps should produce the same output. The decision function
s(f): for a node map f, s(f) is the sum of the weights of all edges in the source network
that map to the target edge (both endpoint images are exactly the two endpoints of the
target edge); edges mapped to non-edges are not counted under the swallowing conven-
tion. In the single-target-edge case, f is weight-conserving if and only if s(f) equals the
target edge weight. This appendix does not depend on external data sources and uses
only parameterized network examples.
34


<!-- page 35 -->

A.1 Verification 1: Finite Example Verification of the Main Ad-
junction Bijection
Input and construction: the source is a four-node chain with nodes 0, 1, 2, 3, edges (0, 1)
weight 1, (1, 2) weight 2, (2, 3) weight 3; the partition has two clusters {0, 1} and {2, 3};
the quotient is a two-node network with nodes A, B and single edge (A, B) weight 2. The
target is a two-node network with nodes 0, 1 and single edge weight v.
Pseudocode: Step 1, enumerate all functions {A, B} →{0, 1} in the quotient direc-
tion, four in total; for each f, compute s(f), and retain those with s(f) = v. Step 2,
enumerate the partition-compatible direction: among all functions {0, 1, 2, 3} →{0, 1}
satisfying f(0) = f(1) and f(2) = f(3), four in total; for each, compute s(f), and retain
those with s(f) = v. Step 3, execute once with v = 2 and once with v = 5; for each
surviving map in Step 2, record its corresponding item in Step 1 after composing with
the quotient map η (where η(0) = η(1) = A, η(2) = η(3) = B). Expected output: when
v = 2, Steps 1 and 2 each output 2 maps and the correspondence is composition with η;
when v = 5, both sides output the empty set.
Result: when v = 2, the quotient direction has surviving maps {A ↦→0, B ↦→1} and
{A ↦→1, B ↦→0}; the partition-compatible direction has surviving maps {0, 1 ↦→0; 2, 3 ↦→
1} and {0, 1 ↦→1; 2, 3 ↦→0}; composing the former with η gives exactly the latter. When
v = 5, all 8 decisions fail, and both sides are empty. The counts are equal, consistent
with Theorem 1.
A.2 Verification 2: Three Monad Axioms
Pseudocode: Step 1, for the chain example compute one action of C = D ◦Q: first
quotient to obtain nodes A, B, edge weight 2, then equip with the discrete partition to
obtain the object (X1, P1); apply C again to (X1, P1) to obtain (X2, P2). Step 2, compare
(X2, P2) with (X1, P1) item by item: node set, partition, edge set, weight function; if all
four agree, idempotency holds. Step 3, write the unit: η sends 0, 1 to A, and 2, 3 to B;
intra-cluster edges (0, 1), (2, 3) are swallowed, and the cross-cluster edge (1, 2) maps to
(A, B), with weight 2 unchanged. Step 4, take multiplication as the identity; associativity
has both sides equal to identity composed with identity, that is, identity; the unit law
has both sides equal to identity composed with η, that is, η. Expected output: Step 2
all equal; Step 4 both sides respectively the identity and η.
Result: consistent with expectation; the three axioms hold term by term.
A.3 Verification 3: Section Conflict of the Algebraic Characteri-
zation
Pseudocode: Step 1, enumerate sections: choose representative 0 or 1 from cluster {0, 1},
and representative 2 or 3 from cluster {2, 3}, four in total. Step 2, for each section,
assume that the structure map h satisfies the unit law h ◦η = id; then for cluster {0, 1},
h(η(0)) = 0 and h(η(1)) = 1 must hold simultaneously, but η(0) = η(1) = A, and h(A)
is single-valued, a contradiction.
Step 3, output: all four sections are contradictory;
there is no non-discrete algebra. Step 4, for a discrete-partition object (each cluster a
singleton), η is the node identity, and h = id verifies the unit law (identity composed
with identity equals identity) and the multiplication law (h◦C(h) = h◦µ, both sides the
35


<!-- page 36 -->

identity). Expected output: no non-discrete algebra; on discrete objects h is the identity
and unique.
Result: consistent with expectation.
A.4 Verification 4: Bijection of the Splitting Universal Property
Input and construction: source two-node network with nodes a, b and single edge (a, b)
weight 2; copy numbers each 2; split network Z with nodes a0, a1, b0, b1, cloud edges the
four pairs {a0, a1}×{b0, b1}, each weight 2/(2·2) = 0.5; cloud partition {{a0, a1}, {b0, b1}}.
Target is a two-node network with single edge weight 2.
Pseudocode: Step 1, enumerate all functions Z →target, 16 in total. Step 2, filter
block-constant maps: retain those constant on {a0, a1} and constant on {b0, b1}, four in
total. Step 3, for each block-constant f, compute s(f): if the two clouds take different
values, all four cloud edges are counted, s(f) = 4 · 0.5 = 2; if they take the same value,
s(f) = 0; retain those with s(f) = 2. Step 4, original network direction: enumerate
{a, b} →target, four functions in total; s(g) = 2 if g(a)̸ = g(b), otherwise 0; retain those
with s(g) = 2. Step 5, compare the counts on the two sides, and record the correspondence
of each surviving map in Step 3 after composing with cloud collapse to Step 4. Expected
output: two on each side, and the correspondence holds.
Result: block-constant direction has survivors {a cloud ↦→0, b cloud ↦→1}, {a cloud ↦→
1, b cloud ↦→0}; original network direction has survivors {a ↦→0, b ↦→1}, {a ↦→1, b ↦→0};
along cloud collapse they correspond one-to-one. The counts are equal, consistent with
Theorem 4.
Rechecking guide: every step of the four verifications is a finite enumeration or a
direct computation of identity composition, with no random component; executing the
pseudocode step by step will produce the same output.
Appendix B: Quick Reference for Categorical Prelim-
inaries
Declaration: this appendix lists term by term the standard definitions used in the main
text, each with its source and place of use in the main text. All are standard textbook
formulations, used without modification, and the reader can verify the original statements
from the sources.
B.1 Adjunction (Hom-set definition).
A functor F from a category C to a category D is left adjoint to a functor G from D to C
if there is a natural bijection between D(Fc, d) and C(c, Gd), for objects c in C and d in
D, with naturality in both variables. Source: standard category theory textbooks: Mac
Lane 1998; Riehl 2016; Awodey 2010. Use in main text: Theorem 1 (Section 3).
36


<!-- page 37 -->

B.2 Unit and counit.
An adjunction is characterized by a unit η (a natural transformation from the identity
functor on C to G◦F) and a counit ε (a natural transformation from F ◦G to the identity
functor on D), satisfying the two triangle identities: Gε ◦ηG equals the identity natural
transformation on G; εF ◦Fη equals the identity natural transformation on F. The
triangle identities are equivalent to the Hom-set definition. Source: same as above. Use
in main text: proof of Theorem 1 (Section 3.2).
B.3 Monad triple.
A monad on a category C is an endofunctor T equipped with two natural transformations:
a unit η from the identity functor to T, and a multiplication µ from T ◦T to T, satisfying
associativity (µ ◦Tµ = µ ◦µT) and the two unit laws (µ ◦ηT = µ ◦Tη = id). Source:
Mac Lane 1998; Barr–Wells 1985. Use in main text: coalescence monad (Section 4.1).
B.4 Eilenberg–Moore category.
An object of the EM category of a monad T is a pair (c, h): c is an object of C, and
h : Tc →c satisfies the unit law (h◦ηc = id) and associativity (h◦Th = h◦µc); morphisms
are C-morphisms commuting with the structure maps. Source: Eilenberg–Moore 1965;
Mac Lane 1998. Use in main text: Theorem 3 (Section 4.3).
B.5 Kleisli category.
Objects are the same as those of C; a morphism c →c′ is a C-morphism c →Tc′;
composition is induced by µ: g ◦f = µ ◦Tg ◦f. Source: Kleisli 1965; Mac Lane 1998.
Use in main text: Section 4.3.
B.6 Notation guide.
WCN: category of weighted networks (Section 2.1).
PNet: category of partitioned
networks (Section 2.2). Q: quotient functor (Section 2.2). D: discrete-partition functor
(Section 3.1).
C: coalescence monad endofunctor, equal to D ◦Q (Section 4.1).
η:
unit, the quotient map at the node level. ε: counit, the canonical isomorphism between
Q(D(X)) and X, specified by the correspondence between singleton clusters and their
unique elements; note that ε is not a literal identity map, because the nodes of Q(D(X))
are singleton clusters {x}, while the nodes of X are x, and the two are canonically
identified via the singleton-cluster–unique-element correspondence, written as the identity
under that identification; the isomorphism itself is not unique when X has nontrivial
automorphisms, and all isomorphisms form an Aut(X)-torsor (Proposition 3.1.6).
µ:
multiplication, equal to D(ε), written as the identity under the identification. h: algebra
structure map.
37


<!-- page 38 -->

Appendix C: Explicit Calculations for Conservation
Verification and Double Aggregation Equalities
This appendix writes out all calculations on which Sections 2.1, 2.2, 3.1, and 3.3 of
the main text depend.
Convention: the swallowing convention takes effect stage by
stage under composition—an edge swallowed at the f-stage is also not counted in the
conservation test of g ◦f.
C.1 Weight Conservation of Identity Morphisms and Composi-
tion
Identity: under the identity node map, the preimage of each target edge is itself, the sum
is a single term, and conservation is obvious.
Composition: let f from X to Y and g from Y to Z both be weight-conserving,
and take an edge e′′ = (z, z′) of Z. Compute the sum for g ◦f at e′′. First, group by
intermediate values: sum the weights of all X-edges (x, x′) satisfying g(f(x)) = z and
g(f(x′)) = z′; for each x, its image f(x) is a unique node in Y , so group the summation
index by the value y = f(x), obtaining: for Y -node pairs (y, y′) satisfying g(y) = z and
g(y′) = z′, sum the weights of X-edges satisfying f(x) = y and f(x′) = y′. Second,
substitute the conservation of f: each inner sum equals the weight of the Y -edge (y, y′)—
by the stage-by-stage effect of the swallowing convention, any X-edge with f(x) = y,
f(x′) = y′ and (y, y′) a non-edge of Y has already been swallowed at the f-stage and
does not appear in the inner sum; if (y, y′) is an edge of Y , then the inner sum is exactly
the right-hand side of the conservation equation for f at (y, y′). Third, substitute the
conservation of g: the outer sum equals the sum of weights of Y -edges mapping to e′′,
which equals the weight of e′′. Hence g ◦f is weight-conserving. The three steps are all
block decomposition and substitution of finite sums, with no omission.
C.2 Weight Conservation of the Quotient-Induced Map (Double
Aggregation Equality)
Setup: f from (X, P) to (Y, Q) is a morphism in PNet, that is, weight-conserving and
partition-compatible. Denote the quotient maps by qX and qY ; the induced map ¯f is
defined on quotient node sets: ¯f sends a block B to the block containing f(B)—well-
defined, because partition compatibility guarantees that f(B) lies in a single cluster of
Q. Here we only compute the weight conservation of the induced map.
Step 1, expand the target edge weight: take an edge (C, C′) in the quotient Y , whose
weight by the quotient definition equals the sum of the weights of all Y -edges (y, y′) with
y ∈C, y′ ∈C′.
Step 2, substitute the conservation of f: each wY (y, y′) equals the sum of weights
of X-edges satisfying f(x) = y, f(x′) = y′; substituting and exchanging the order of
summation, the right-hand side equals the sum of weights of all X-edges (x, x′) with
f(x) ∈C and f(x′) ∈C′. The legitimacy of this step is unconditional rearrangement of
finite sums.
Step 3, regroup the indices by blocks. Key observation: f(x) ∈C if and only if the
block B containing x satisfies ¯f(B) = C. Forward: partition compatibility gives that
38


<!-- page 39 -->

f(B) is contained in a single cluster, and that cluster contains f(x), hence is C. Reverse:
¯f(B) = C means f(B) ⊆C. Therefore the index set (x ∈B, x′ ∈B′, ¯f(B) = C,
¯f(B′) = C′) covers the index set of Step 2 exactly once by block pairs (B, B′).
Step 4, read back the quotient edge weights: for each fixed block pair (B, B′), the
inner sum equals the sum of weights of all edges between B and B′ in X, that is, the
weight of the edge (B, B′) in the quotient X (quotient definition). Therefore the right-
hand side equals the sum of weights of quotient X-edges satisfying ¯f(B) = C, ¯f(B′) = C′,
which is exactly the left-hand side of the conservation equation for ¯f at the edge (C, C′).
The equality holds: ¯f is weight-conserving. The regrouping in Step 3, first by fibers of f
and then by blocks, and the regrouping in Step 1, first by blocks and then by fibers, are
two aggregation readings of the same sum; this is the content of the double aggregation
equality.
C.3 Identity and Composition Preservation of the Quotient Func-
tor
Identity preservation: let id be the identity morphism of a PNet object (X, P). For any
cluster B ∈P, id(B) = B, and the unique cluster containing id(B) is B itself. Therefore
Q(id)(B) = B. Since B is arbitrary, Q(id) is the identity map on the quotient node set,
that is, Q(id) = idQ(X,P).
Composition preservation: let f from (X, P) to (Y, Q) and g from (Y, Q) to (Z, R)
be PNet morphisms. Take any B ∈P. Let C = Q(f)(B), so C is the unique cluster
in Q containing f(B). Let D = Q(g)(C), so D is the unique cluster in R containing
g(C). Then Q(g)(Q(f)(B)) = D. On the other hand, g ◦f sends B to g(f(B)). Since
f(B) ⊆C, we have g(f(B)) ⊆g(C) ⊆D. But D is the unique cluster containing g(C),
so the unique cluster containing g(f(B)) is also D. Therefore Q(g ◦f)(B) = D. Since B
is arbitrary, Q(g ◦f) = Q(g) ◦Q(f).
C.4 Summary
C.1 through C.3 together give the identity and composition conservation of WCN, the
well-definedness of Q on morphisms, and the identity and composition preservation of
Q. All are block decomposition, substitution, rearrangement of finite sums, and single-
valuedness arguments at the node level.
C.5 Edgewise Verification of Adjunction Naturality
Naturality in the source variable: let α from c′ to c be a PNet morphism, and g from Q(c)
to d a WCN morphism. We must verify Φc′,d(g ◦Q(α)) = Φc,d(g) ◦α. Take any x′ in the
node set of c′. The left-hand side evaluated at x′ is (g ◦Q(α))(ηc′(x′)) = g(Q(α)(ηc′(x′))).
By the definition of η, ηc′(x′) is the cluster B′ containing x′. By the definition of Q on
morphisms, Q(α)(B′) is the target cluster containing α(B′), that is, the cluster containing
α(x′). Therefore the left-hand side equals g([α(x′)]P). The right-hand side evaluated at
x′ is (Φc,d(g) ◦α)(x′) = Φc,d(g)(α(x′)) = g([α(x′)]P). The two sides are equal. Since x′
is arbitrary, the commutativity square holds. Since all maps are node maps, pointwise
equality is edgewise equality.
39


<!-- page 40 -->

Naturality in the target variable: let β from d to d′ be a WCN morphism, and g
from Q(c) to d. We must verify Φc,d′(β ◦g) = D(β) ◦Φc,d(g). Take any x ∈c. The left-
hand side evaluated at x is (β ◦g)(ηc(x)) = β(g([x]P)). The right-hand side evaluated
at x is D(β)(Φc,d(g)(x)) = D(β)(g([x]P)). Since D does not change the node map on
morphisms, D(β) is β at the node level, so the right-hand side equals β(g([x]P)). The two
sides are equal. Since x is arbitrary, the commutativity square holds. Pointwise equality
is edgewise equality.
Naturality verification complete. This verification uses only the definition of Q on
morphisms, the definition of η, and the fact that D does not change the node map on
morphisms.
Appendix D: Explicit Obstruction for the Block-Constant
Boundary
D.1 Example
Take the split network Z from Verification 4: nodes a0, a1, b0, b1, four cloud edges each of
weight 0.5, cloud partition {{a0, a1}, {b0, b1}}. Take the target to be a two-node network
with single edge weight 1 (positive, finite, a legitimate WCN object).
The number
of weight-conserving maps from the original network direction (two nodes, single edge
weight 2) to this target is 0: if the original edge weight 2 maps to the target edge, it
contributes 2, not equal to 1; if it is swallowed, it contributes 0, also not equal to 1.
D.2 Non-Block-Constant Weight-Conserving Maps:
Complete
Enumeration
Weight conservation holds if and only if exactly two of the four cloud edges cross the cut.
Classify by the number k of copies in cloud a taking t0 and the number m of copies in
cloud b taking t0. The number of crossing edges is k(2 −m) + (2 −k)m, which equals 2
exactly when k = 1 or m = 1. There are 12 maps satisfying the condition, divided into
two classes.
Diagonal type (k = m = 1), 4 maps: each cloud takes two values. One is f(a0) = t0,
f(a1) = t1, f(b0) = t1, f(b1) = t0: cloud edges (a0, b0) and (a1, b1) cross the cut, each
contributing 0.5; cloud edges (a0, b1) and (a1, b0) have the same image and are swallowed,
contributing 0; the total contribution is 1.0, exactly equal to the target edge weight.
Swapping t0 and t1 gives the second; choosing the other diagonal pair of cloud edges for
the image set gives the other two.
One-sided type (exactly one cloud splits), 8 maps. One is f(a0) = f(a1) = t0, f(b0) =
t0, f(b1) = t1: cloud edges (a0, b1) and (a1, b1) cross the cut, each contributing 0.5; cloud
edges (a0, b0) and (a1, b0) have the same image and are swallowed; the total contribution
is 1.0. The symmetric case where cloud a is constant and cloud b splits gives the other
4. All 12 maps are non-block-constant.
40


<!-- page 41 -->

D.3 Impossibility of Collapse Decomposition
The cloud collapse c sends a0, a1 to a, and b0, b1 to b. If f factors through c, that is, if
there exists a node map g with f = g ◦c, then g(a) must simultaneously equal f(a0) and
f(a1). In the diagonal and one-sided maps, at least one cloud takes two values, and the
images of its two copies are different, a contradiction. Therefore none of the 12 maps
factors through any node-level collapse decomposition: the obstruction lies at the node
level, prior to any repair at the weight level.
D.4 Count Discrepancy and Conclusion
For this example: the number of weight-conserving maps in the block-constant direction is
0—the total contribution of a block-constant map can only be 2 or 0, and cannot equal 1;
the original network direction is also 0. The correspondence of Theorem 4 holds trivially
within the block-constant class (empty to empty). But if the class of maps is relaxed
to all weight-conserving maps, the split network direction has 12, the original network
direction has 0, and the bijection breaks down (12 versus 0). Therefore the block-constant
prefix is not a technical temporary restriction: multi-valued maps inside clouds refuse
decomposition already at the node level, and the one-sided examples show that a single
cloud splitting is already enough to produce a conserving map that refuses decomposition;
their existence makes any relaxed correspondence count-theoretically irreparable. The
conditional registration maintained in the main text thereby acquires coordinates: the
location of the obstruction equals the failure of node-level decomposition caused by multi-
valuedness inside clouds; the structure needed for further development equals the fiber
structure inside clouds, that is, a further grouping over the complete bipartite clouds,
whose carrier should be a split-network category equipped with copy-number data. This
is consistent with the statement of open boundary (3), and upgrades it from a registration
to a negative conclusion with coordinates.
41
