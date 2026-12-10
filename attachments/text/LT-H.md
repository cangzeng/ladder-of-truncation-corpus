

<!-- page 1 -->

The Ladder of Truncation H: Residue as
Boundary—Topological Effects of Truncation Points
and Global Reconstruction of Hierarchical Chains
Zhou Changzheng, Zhou Ziqing
Email: ziqing-zhou@outlook.com
October 7, 2026
Abstract
This paper studies how, after a lawful extension on a hierarchical chain under-
goes an irreversible failure at some level (truncation), the residue structure con-
densed at the failure point affects the topological type, boundary conditions, ho-
mology, and extension possibilities of the entire hierarchical chain. The core thesis
is formulated in a channelized manner: the residue structure does not retroactively
modify the internal topology of the levels before truncation; as a boundary layer
at the truncation point, it always changes the combinatorial order type of the hi-
erarchical chain; at the homology level, the visibility of the residue depends on
the detection channel—when the boundary is realized by a gluing cylinder, the
global homotopy type is unchanged (invisibility); when probed by a mapping cone,
the global homology changes if and only if the reduced homology of the residue
is nontrivial. Taking truncation functors and Postnikov towers in algebraic topol-
ogy, boundary singularity theory in topological phase transitions, and boundary
topology in singularity theory as theoretical references, this paper gives a formal-
ized statement of “residue as boundary,” strictly distinguishes the three levels of
spatial realization, combinatorial order type, and homology reading, and gives the
applicable boundaries and open problems of this distinction.
Keywords: Residue structure; truncation; boundary topology; hierarchical chain; global
homology; topological phase transition.
1
Introduction
Lawful extension on a hierarchical chain fails at some level; this event occurs repeatedly in
mathematics: the Cayley–Dickson construction of finite-dimensional real normed division
algebras terminates at the sedenions (Hurwitz, 1898; Baez, 2002; Moreno, 1998); self-
reference in formal systems comes to a halt at G¨odel’s incompleteness theorem (G¨odel,
1931); and the energy-class control of the three-dimensional Navier–Stokes equations
cannot close at the supercritical scaling. The common structure of these phenomena is:
1


<!-- page 2 -->

extension does not asymptotically decay to failure, but undergoes a discrete, irreversible
termination at some level.
What remains after termination? This is the core question of residue structure. Ex-
isting truncation theory characterizes the residue as the “complete invariant of extension
failure,” the minimal lossless record of the truncation event. But a deeper question has
not been sufficiently discussed: as the structure of the truncation point, does the residue
affect only the truncation point itself, or does it necessarily change the topological type
of the entire hierarchical chain?
The answer of this paper is: as the boundary layer at the truncation point, the
residue structure necessarily affects the type, boundary conditions, homology, and exten-
sion possibilities of the hierarchical chain as a global topological object; but it does not
retroactively modify the internal topology of the levels before truncation. This assertion
must be stated in layers: change at the combinatorial level always holds, while change at
the homology level holds conditionally.
This distinction needs to be made precise. “Affecting the global topology” does not
mean that the residue reversely changes mathematical facts of past levels. The multipli-
cation tables of the real numbers, complex numbers, quaternions, and octonions are not
rewritten because zero divisors appear at the sedenions. But the existence of the trun-
cation point turns the hierarchical chain from an upward-open infinite chain into a finite
chain with boundary. Once a boundary appears, the global topological type changes.
The structure of this paper is as follows. Section 2 establishes the basic framework
of hierarchical chains and truncation points.
Section 3 argues how the residue as a
boundary layer changes the global topological type at the combinatorial and homology
levels, respectively. Section 4 discusses how boundary conditions reconstruct extension
possibilities. Section 5 gives a precise distinction between invariance of internal topology
and change of global topology. Section 6 summarizes and registers open problems.
2
Hierarchical Chains and Truncation Points
Let the hierarchical chain be L = {Wk}k∈K, where K is a discrete level index set, and Wk
is the constraint network at level k. Between adjacent levels there are connection maps
ιk : Wk →Wk+1. A lawful extension means that ιk preserves the required structural
axioms at every level.
Truncation occurs at some level k∗: the extension from Wk∗to Wk∗+1 is no longer
lawful. Truncation is a discrete event: there is no continuous path from the pre-truncation
state to the post-truncation state. Truncation is also irreversible: within the given level
language, the failed axiom cannot be restored by finitely many operations.
The truncation point k∗condenses a residue structure Rk∗.
The definition of the
residue depends on the family of faithful substructures and the set of weight-preserving
operations carried by the levels before truncation, but its role is to mark the boundary
at the truncation point. In the Cayley–Dickson ladder, the residue at the truncation
point k∗= 4 is the octonion automorphism group G2, more precisely, the normalized
annihilator pair space
Z(S) ∼= G2
2


<!-- page 3 -->

together with an exact slice of the zero-divisor carrier space
ZD(S) ∼= V2(R7)
forming the principal bundle
SU(2) →G2 →V2(R7).
Here ZD(S) ∼= V2(R7) should be understood as the slice of norm
√
2 with nontrivial
annihilators, not the entire zero-divisor cone.
The residue is not a passive “remainder.” It is the local model of the truncation point
and defines the geometry on the boundary. If the hierarchical chain is regarded as a
stratified space, the residue is the structure of the boundary layer. The existence of the
boundary layer changes the global topological type, just as a manifold with boundary
changes its global homology, fundamental group, and orientability.
3
Global Topologization of Hierarchical Chains: Con-
structions, Propositions, and Applicable Bound-
aries
3.1
Realization Functors and Two Global Objects
This chapter works on the basis of the category of hierarchical chains LCh. The objects
of LCh are L = ({Wk}k∈K, {ιk}k∈K), where K is a discrete ordered level index set, Wk
is the constraint network at level k, and ιk : Wk →Wk+1 is a lawful extension.
A
truncation event Tk∗indicates that lawful extension terminates at k∗. The residue triple
is denoted Rk∗= (Bk∗, ∂k∗, ρk∗), where Bk∗is the boundary space or singularity space,
∂k∗: Bk∗→Wk∗is the boundary gluing map, and ρk∗is the boundary condition.
Topological language cannot be applied directly to the abstract objects of LCh. In
order for terms such as “global topological type,” “boundary homology,” “orientability,”
and “connectivity” to have precise referents, one must first choose a realization functor
Impl : LCh →Top: for each level choose a topological space Xk = Impl(Wk), for
each connection map choose a continuous map fk = Impl(ιk) : Xk →Xk+1, and require
functoriality Impl(idL) = idImpl(L), Impl(g◦f) = Impl(g)◦Impl(f). The form is unchanged
if the target category is taken to be an ∞-category. The existence of a realization functor
is not automatic; it is additional data, not intrinsic structure of LCh; only after Impl is
chosen do global topological assertions have strict meaning.
Without truncation, the global topological object of the hierarchical chain is defined
as the homotopy colimit L◦
top = hocolimk∈KImpl(Wk), concretely the mapping telescope
Tel({Xk}, {fk}): take the disjoint union ⊔k∈KXk×[k, k+1], glued by (x, k) ∼(fk−1(x), k).
When K has no upper bound, this is an infinite telescope, corresponding to an open-chain
object.
After truncation occurs, the internal lawful levels are taken as k < k∗or k ≤k∗, and
the topological realization of the internal chain is Lint = hocolimk<k∗or k≤k∗Impl(Wk).
The two conventions “last lawful level” and “first failed level” differ only by an index
3


<!-- page 4 -->

shift, and subsequent proposition forms are unchanged.
The gluing map is taken as
∂: Bk∗→Lint, obtained by composing ∂k∗with the standard embedding (or shifted
according to convention).
This chapter introduces two global objects after truncation, which respec-
tively carry the two roles of the residue boundary layer.
First, the boundary realization object (gluing cylinder):
L∂= Lint ∪∂(Bk∗× [0, 1]),
(b, 0) ∼∂(b).
The free boundary is Bk∗× {1}, homeomorphic to Bk∗. This object realizes the residue
as a genuine boundary layer of the global object and carries the function “the boundary
is visible in space.”
Second, the homology detection object (mapping cone):
Lc = Lint ∪∂CBk∗,
where CB = B × [0, 1]/(B × {1}), glued along the base B × {0} via ∂.
Lint internal chain
Bk∗residue space
Glue via ∂: Bk∗→Lint
L∂= Lint ∪∂(Bk∗× [0, 1])
Lc = Lint ∪∂CBk∗
Two post-truncation global objects (channel dichotomy)
Legend: L∂makes the boundary spatially visible but homologically invisible; Lc is the de-
tection channel in which residue homology enters global homology with a one-suspension
bookkeeping shift.
Figure 1: Schematic of the two constructions after truncation.
This object does not carry the spatial realization of the boundary layer, but carries
the detection function “residue homology enters global homology.”
Early formulations of this framework once retained only the gluing cylinder and re-
jected the cone on the grounds of “same-order correspondence,” because the cone pro-
duces a suspension shift inconsistent with the boundary homology convention. The propo-
sitions of this chapter show that this choice conflates two functions: the gluing cylinder
realizes the boundary as a subspace, but its gluing method makes the boundary invisible
at the homology level; the suspension shift paid by the cone is precisely the construction
4


<!-- page 5 -->

cost that makes residue homology detectable. The correct convention is not an either-or
choice, but a channel dichotomy: spatial realization goes through the gluing cylinder,
homology detection goes through the mapping cone. Both constructions assume by de-
fault that ∂is a cofibration or that a homotopy pushout is taken; otherwise replace ∂by
a mapping cylinder first and then take the homotopy pushout, since otherwise excision
isomorphisms and relative homology computations may fail.
Proposition 3.1 (Invisibility of boundary realization) L∂is the mapping cylin-
der of the map ∂: Bk∗→Lint.
The mapping cylinder deformation retracts along
the [0, 1] direction onto its target, so L∂≃Lint holds unconditionally; in particular,
Hn(L∂) ∼= Hn(Lint) and Hn(L∂, Lint) = 0 hold unconditionally for all n—the latter fol-
lows because the deformation retraction makes i∗: Hn(Lint) →Hn(L∂) an isomorphism,
and the long exact sequence of the pair gives it; no good-pair assumption is needed.
The cofibration condition is necessary only when one needs the quotient-space expression
Hn(X, A) ∼= ˜Hn(X/A).
Proof: The deformation retraction of the mapping cylinder Mf = Y ∪f (X × [0, 1])
((x, 0) ∼f(x)) onto Y is a standard construction in homotopy theory; taking f = ∂gives
L∂≃Lint. This deformation retraction fixes Lint pointwise, so i∗is an isomorphism, and
the long exact sequence of the pair (L∂, Lint) gives Hn(L∂, Lint) = 0. The quotient space
L∂/Lint = CB is an unreduced cone and is always contractible; good pairs give another
computational path to the same conclusion. QED.
This proposition is a no-go type result: merely realizing the residue as a boundary layer
does not change the global homotopy type. The homological effect of the boundary must
enter through a detection channel and cannot be obtained automatically from boundary
realization itself.
Counterexample bookkeeping: take Lint to be a point, Bk∗= S2,
and ∂constant; then L∂= CS2 is homeomorphic to the three-dimensional closed disk,
H2(L∂, Lint) = 0, while the residue homology H2(S2) is nontrivial—boundary realization
exists, the homology reading is zero, and the separation of the two functions is explicitly
visible in this example.
Proposition 3.2 (Suspension shift of the cone channel) Under the condition
that ∂is a cofibration or a homotopy pushout is taken, Hn(Lc, Lint) ∼= ˜Hn−1(Bk∗) holds
for all n.
Proof: The cofiber sequence Bk∗→Lint →Lc gives the excision isomorphism Hn(Lc, Lint) ∼=
˜Hn(Lc/Lint). The quotient space Lc/Lint is the cone CB with its base collapsed, homotopy
equivalent to the reduced suspension ΣBk∗, so ˜Hn(Lc/Lint) ∼= ˜Hn(ΣBk∗) ∼= ˜Hn−1(Bk∗).
QED.
Proposition 3.3 (Criterion for homology change) The pair (Lc, Lint) gives the
long exact sequence
· · · →Hn(Lint) →Hn(Lc) →˜Hn−1(Bk∗) →Hn−1(Lint) →· · · .
Hence the criterion: Hn(Lc) ∼= Hn(Lint) for all n holds if and only if ˜H∗(Bk∗) = 0. In
other words, under the cone channel, global homology changes if and only if the reduced
homology of the residue is nontrivial.
Proof: By exactness of the long exact sequence, i∗: Hn(Lint) →Hn(Lc) is an isomor-
phism for all n if and only if the adjacent j∗and boundary homomorphism ∂∗are all zero;
this is equivalent to Hn(Lc, Lint) = 0 for all n, which by Proposition 3.2 is ˜H∗(Bk∗) = 0.
QED.
The criterion gives a necessary and sufficient condition for “change or not”; the specific
content of the change (which degrees, which classes, and in what relation) is completely
5


<!-- page 6 -->

accounted for by the boundary homomorphism ∂∗: ˜Hn−1(Bk∗) →Hn−1(Lint) in the long
exact sequence.
3.2
Topological Realization of Truncation and Boundary Effects
Without truncation, L◦
top is an infinite telescope: no terminal point, no free boundary,
and the global object is of open-chain type. After truncation, three effects are examined
separately.
Termination (combinatorial layer). After truncation, the lawful extension seg-
ment is the finite internal telescope Lint, and the boundary realization object L∂acquires
the free boundary Bk∗×{1}. Termination belongs to the combinatorial layer and depends
neither on Impl nor on the topological properties of Bk∗.
Boundary homology (detection channel). By Proposition 3.1, under the bound-
ary realization channel the global homotopy type is unchanged and the relative homology
is identically zero; by Propositions 3.2 and 3.3, under the cone channel the relative ho-
mology is ˜Hn−1(Bk∗), and global homology changes if and only if the reduced homology
of the residue is nontrivial. All information of residue homology enters global homology
through one suspension shift, neither lost nor free.
Connectivity (channel-differentiated convention). Under the gluing cylinder
channel, by Proposition 3.1, L∂≃Lint, so the number of connected components is un-
changed and is independent of whether Bk∗is connected and of which components the
image of ∂lies in. Under the cone channel the conclusion differentiates: as long as Bk∗
is nonempty, the cone CB is path-connected, and its cone point merges the components
of Lint that intersect ∂(Bk∗) into one component, so π0(Lc) is the quotient of π0(Lint)
by “merging components intersecting ∂(Bk∗)”; when ∂(Bk∗) lies in a single component
(in particular, when Bk∗is path-connected), π0 is unchanged. Counterexample book-
keeping: when Lint is two isolated points, Bk∗is a two-point discrete space, and ∂is
a bijection, under the cone channel Lc is path-connected, and the number of compo-
nents is reduced from two to one; this merging is exactly accounted for at the homology
level by ˜H0(Bk∗)̸ = 0 via Proposition 3.3. As for the fundamental group, when both
Lint and Bk∗are path-connected, by the quotient formulation of van Kampen’s theorem,
π1(Lc) ∼= π1(Lint)/⟨⟨∂∗π1(Bk∗)⟩⟩, that is, the boundary can change the global homotopy
type by killing a normal subgroup of the fundamental group; under the gluing cylin-
der channel π1(L∂) ∼= π1(Lint) is unchanged. In the absence of the path-connectedness
condition, the above description weakens to a conditional proposition.
Orientability.
Under the premise of preserving the manifold structure, the ori-
entability of L∂is determined jointly by the orientations of Lint and Bk∗and by orienta-
tion preservation of ∂(a conditional proposition, with the same convention as Chapter
4). The cone channel generally does not preserve manifold structure, and the notion of
orientability is not carried over to the cone channel.
3.3
Separation of the Combinatorial Layer and the Homology
Layer
Proposition 3.4 (Change at the combinatorial layer holds unconditionally)
If the index set K of the original hierarchical chain has no greatest element and the
6


<!-- page 7 -->

truncation event Tk∗occurs, then the order type of the lawful extension segment changes
from an unbounded chain to a chain with a terminal object. This conclusion does not
depend on any topological realization.
Proof: Without truncation, for every k ∈K there exists k + 1 ∈K, so K has no
greatest element. After truncation, the lawful extension segment is taken as Kint = {k <
k∗} or {k ≤k∗}, whose greatest elements are respectively k∗−1 or k∗; both conventions
have a terminal object.
The order type changes from unbounded to bounded above.
QED.
Proposition 3.5 (Contractible residue case) If Bk∗is contractible, then ˜H∗(Bk∗) =
0. In this case, under the cone channel Lc ≃Lint, and Hn(Lc) ∼= Hn(Lint) for all n; under
the gluing cylinder channel the homotopy type is unchanged anyway. Both channels have
no homology change, but the combinatorial layer still changes (Proposition 3.4).
Proof: Bk∗contractible implies ∂is null-homotopic; the mapping cone of a null-
homotopic map has the standard decomposition Lc ≃Lint ∨ΣBk∗(the cone base is
merged into Lint via the null-homotopic image, and the cone tip gives the suspension
term); ΣBk∗is contractible, so Lc ≃Lint.
The gluing cylinder channel follows from
Proposition 3.1. The combinatorial layer follows from Proposition 3.4. QED.
Remark: The homotopy conclusion of this proposition uses contractibility, not acyclic-
ity. If one only knows ˜H∗(Bk∗) = 0 while Bk∗is not contractible, Proposition 3.3 gives
only a homology isomorphism, and homotopy equivalence generally fails (level correction).
Proposition 3.6 (Conditionality of change at the homology layer—cone-
channel criterion) Under good conditions on ∂, there exists n such that ˜Hn(Bk∗)̸ = 0 if
and only if the global homology (cone channel) differs from the internal chain homology.
In particular, if Lint is contractible and ˜H∗(Bk∗)̸ = 0, then Lc ≃ΣBk∗, and the global
homology is the suspension of the residue homology.
Proof: The first half is Proposition 3.3. If Lint is contractible, collapsing this con-
tractible subcomplex gives the homotopy equivalence Lc ≃Lc/Lint = CBk∗/Bk∗≃ΣBk∗.
QED.
Direction correction: The mapping cylinder is homotopy equivalent to the target
Lint, not the source Bk∗; the suspension reading “when Lint is contractible the global
object is homotopy equivalent to the residue” belongs to the cone channel Lc, not to the
gluing cylinder L∂. The direction error in the old formulation “L∂is homotopy equivalent
to Bk∗” is corrected here.
Level correction: The criterion (Proposition 3.3) is a homology-layer criterion and is
complete at the homology layer. There is no corresponding equivalence at the homotopy
layer, and neither direction holds: on the one hand, ˜H∗(Bk∗) = 0 does not exclude
Lc̸ ≃Lint—take ∂such that i : Lint →Lc induces a perfect normal subgroup quotient on
the fundamental group while preserving all homology (such acyclic-map-type construction
is known), whose homotopy fiber is an acyclic space, all homology is the same while
the fundamental group is quotiented and the homotopy type has changed; on the other
hand, “homotopy type change” is already completely accounted for at the homology
layer by Proposition 3.3, and no homotopy-layer criterion is needed. Therefore “the global
homotopy type changes if and only if ˜H∗(Bk∗)̸ = 0” does not hold under any channel; this
equivalence is valid only at the homology layer; the homotopy-layer criterion is beyond
the tools of this paper and is registered as an open problem. The π0 merging effect of
the cone channel (Section 3.2) is always accounted for by ˜H0(Bk∗)̸ = 0, so the homology
criterion is likewise complete for changes in combinatorial connectivity.
The three classes of conclusions are layered: Proposition 3.4 is a strict proof; Proposi-
7


<!-- page 8 -->

tion 3.1 is an unconditionally valid no-go result; Propositions 3.2 and 3.5 are strict proofs
under good gluing conditions; Propositions 3.3 and 3.6 are discriminative propositions,
whose concrete computation belongs to subsequent open problems; the level correction
delimits the effective range of the criterion. Cross-domain comparisons are not elevated
to strict proofs, but serve only as structural isomorphism candidates.
3.4
Applicability Protocol and Assertion Stratification
First, [Proved]: conclusions strictly derived from Propositions 3.1–3.5 of this chapter,
under the explicit choice of LCh and Impl and with ∂a cofibration or in the homotopy
pushout sense.
Second, [Conditional Framework]: conclusions depending on additional conditions
such as the existence of the realization functor, goodness of the gluing map, nontriviality
of the reduced homology of the residue, and orientability of manifolds, including the
concrete computation of Proposition 3.6 and the dual channel of Chapter 7.
Third, [Structural Isomorphism]: cross-domain comparisons that do not carry topolog-
ical assertions. Postnikov towers and the truncation functor τ≤n, boundary criticality of
topological phase transitions, the meta-rule rigid layer of G¨odel’s incompleteness theorem,
and the supercritical closure failure of Navier–Stokes are all only structural isomorphism
candidates.
The factual anchoring of the Cayley–Dickson case is unchanged: Z(S) ∼= G2, ZD(S) ∼=
V2(R7) (the slice of norm
√
2 with nontrivial annihilators, not the entire zero-divisor cone),
forming the principal bundle SU(2) →G2 →V2(R7). Under the chosen realization, take
Bk∗to be the corresponding realization of this residue space. The reduced homology of
G2 and V2(R7) is nontrivial, so the premise of the cone-channel criterion can be satisfied;
however, the concrete computation of global homology remains an open problem and
cannot be directly derived from structural facts.
3.5
Applicable Boundaries, Risks, and Open Registration
First, existence of the realization functor. General constraint networks do not necessarily
have a natural topological realization; if Impl does not exist, the global topological lan-
guage is not applicable, and only combinatorial-layer conclusions can be retained. The
characterization of the existence of Impl is an open problem.
Second, goodness of the gluing map. ∂being a cofibration or a homotopy pushout
is a key condition for relative homology computation; in the non-cofibration case, first
perform a mapping cylinder replacement.
Third, channel discipline. Under the gluing cylinder convention the relative homology
is identically zero, while under the cone convention it is ˜Hn−1(Bk∗); the two cannot be
mixed, and any “same-order correspondence” assertion does not hold (the quotient map
is ill-defined at the collapsed end). The convention of this paper is the channel dichotomy,
with boundaries given in Chapter 7.
Fourth, connectivity convention is differentiated by channel. Under the gluing cylinder
channel, π0 and π1 are both unchanged; under the cone channel, π0 has a merging effect
(components intersecting ∂(Bk∗) are merged into one via the cone point; when it lies in a
single component, it is unchanged), and π1 may change via a normal subgroup quotient.
8


<!-- page 9 -->

The orientability conclusion depends on manifold structure and orientation-preserving
gluing, and is a conditional proposition.
Fifth, degenerate case registration. When Bk∗= ∅, L∂= Lint, CB = ∅, Lc = Lint, the
residue is empty, and all propositions hold trivially; it will not be discussed separately.
Sixth, homology change is not equivalent to combinatorial change. A contractible
residue gives a boundary example in which the homology layer is unchanged but the
combinatorial layer changes. Overall assertion: global change always has a combinatorial
layer (for unbounded index sets, Proposition 3.4); under the cone channel, homology-layer
change occurs if and only if the reduced homology of the residue is nontrivial (Proposition
3.3).
Open problems: characterization of the existence of realization functors for gen-
eral constraint networks; concretization of the spectral-sequence mechanism by which
residue homology enters global homology under the cone channel (candidate form E2
p,q =
Hp(K; ˜Hq−1(Bk∗)) ⇒Hp+q(Lc), merely a candidate, applicability conditions to be ar-
gued); independent derivation of the residue closure condition; superposition of global
topological types in the multi-truncation-point case; weakened form of the boundary
layer in continuous transitions; existence of a homotopy-layer criterion (systematic char-
acterization of the acyclic-map phenomenon registered in the level correction). These
problems do not weaken the proved conclusions of this chapter, but delimit their appli-
cable boundaries.
4
Residue as Boundary: Instance Readings and Cross-
Domain Comparisons
4.1
Positioning of This Chapter
Chapter 3 has completed all constructions and proofs. This chapter does two things: read
the channelized criterion into instances; and give cross-domain structural isomorphisms.
Boundary realization (gluing cylinder) carries the function of spatial realization, and the
mapping cone carries the function of homology detection; the two are not interchangeable
(Propositions 3.1, 3.2).
4.2
Termination: Change at the Combinatorial Layer
Proposition 4.1 (Combinatorial-layer termination change) Same as Proposition 3.4: if K
has no greatest element and truncation occurs, then the order type of the lawful extension
segment changes from an unbounded chain to a chain with a terminal object, independent
of any topological realization. See Section 3.3 for the proof.
Cayley–Dickson instance: the truncation point k∗= 4 corresponds to the sedenion
level.
Hurwitz’s theorem excludes finite-dimensional real normed division algebras of
dimension greater than 8; the octonions are 8-dimensional and lawful, so this truncation is
a termination at the level of structural axioms, not a technical oversight. Termination is a
9


<!-- page 10 -->

combinatorial-layer fact and can be stated without topologization; change of termination
is not equivalent to change of homology.
4.3
Boundary Homology: Detection by the Cone Channel
Proposition 4.2 (Invisibility) Same as Proposition 3.1: L∂≃Lint holds unconditionally,
and under the gluing cylinder channel both the global homotopy type and homology are
unchanged. See Section 3.1 for the proof.
Proposition 4.3 (Criterion) Same as Proposition 3.3: under the cone channel Hn(Lc, Lint) ∼=
˜Hn−1(Bk∗), and global homology changes if and only if the reduced homology of the
residue is nontrivial. See Sections 3.1 and 3.3 for the proof.
Cayley–Dickson instance: the residue is anchored by Z(S) ∼= G2, ZD(S) ∼= V2(R7) (the
norm
√
2 slice), which has nontrivial reduced homology, so under the chosen realization
the premise of the criterion is satisfied; the concrete computation of global homology is
an open problem (registered in Chapter 8).
4.4
Connectivity and Orientability: Channel-Differentiated Global
Effects
Number of connected components: under the gluing cylinder channel it is unchanged
(L∂≃Lint, Proposition 3.1), independent of the connectivity of Bk∗. Under the cone
channel there is a merging effect: the cone CB is path-connected, and its cone point
merges the components of Lint intersecting ∂(Bk∗) into one component; π0(Lc) is the
quotient of π0(Lint) by this merging; when ∂(Bk∗) lies in a single component (in particu-
lar, when Bk∗is path-connected), π0 is unchanged. The merging effect is always accounted
for at the homology level by ˜H0(Bk∗)̸ = 0 via Proposition 3.3. Fundamental group: when
both Lint and Bk∗are path-connected, by the quotient formulation of van Kampen’s
theorem, π1(Lc) ∼= π1(Lint)/⟨⟨∂∗π1(Bk∗)⟩⟩, that is, the boundary can kill a normal sub-
group of the fundamental group; under the gluing cylinder channel π1(L∂) ∼= π1(Lint)
is unchanged. Orientability: if Lint and Bk∗are both orientable manifolds, ∂preserves
orientation, and the gluing preserves manifold structure, then L∂is orientable; otherwise
it is non-orientable. This conclusion depends on manifold structure and orientability in
the sense of Poincar´e duality; it is a conditional proposition, cannot be generalized to
arbitrary topological spaces, and is not carried over to the cone channel.
Combinatorial-layer connectivity: an open chain is one-dimensionally connected in
the level-index direction; a chain with boundary has no lawful path from k∗to higher
levels at the truncation point. This change can be stated without topologization.
4.5
Cross-Domain Comparisons: Postnikov Towers and Topo-
logical Phase Transitions
[Structural Isomorphism] Truncation functors and Postnikov towers are standard tools for
studying the global homotopy type of spaces. The truncation functor τ≤n does not modify
the original space X, but constructs a new approximating object of X; X →τ≤nX induces
isomorphisms on homotopy groups of order n and below, and kills homotopy groups
10


<!-- page 11 -->

above order n.
Truncation generally does not preserve local neighborhood structure.
This analogy does not bear the proof responsibility for the topologization of hierarchical
chains.
Boundary phenomena in topological phase transitions must be split into two mecha-
nisms. First, the Angelani–Ruocco saddle-driven picture: the normalized order parameter
is singular on a small set in phase space, causing a discrete jump of topological invariants;
it changes the type of the global topological phase, while local band properties outside
the transition point are unchanged. Second, the boundary criticality of Wu, Xu, Geng,
Jian, and Xu: boundary scaling is characterized by the boundary order parameter, and
the existence of the boundary changes the topological structure of the global phase dia-
gram. The former is a small-set singularity in phase space, the latter is boundary scaling;
they must be kept separate, and welding them into one sentence would cause mechanistic
confusion.
Cross-domain comparisons are labeled only [Structural Isomorphism]: these fields
share the structural pattern “lawful extension →failure at some level →residue as
boundary →global type change,” but they do not share the same objects, homology
theory, or physical mechanism, and cannot be elevated to strict topological assertions.
4.6
Applicable Boundaries and Open Registration
The applicable boundaries and open problems of the conclusions of this chapter are the
same as those in Section 3.5 and will not be repeated here; the programmatic statement
of the channel dichotomy is given in Chapter 7.
5
Boundary Conditions and Reconstruction of Ex-
tension Possibilities
5.1
Position of Boundary Conditions in the Global Topologiza-
tion Framework
In the global topologization framework, the global topological object of the hierarchical
chain L = ({Wk}k∈K, {ιk}k∈K) depends on the realization functor Impl : LCh →Top.
The topological realization of the internal lawful segment is denoted Lint. The residue
triple is denoted Rk∗= (Bk∗, ∂k∗, ρk∗), where Bk∗is the boundary space or singularity
space, ∂k∗: Bk∗→Wk∗is the boundary gluing map, and ρk∗is the boundary condition.
The global object with boundary is taken as the gluing cylinder:
L∂= Lint ∪∂(Bk∗× [0, 1]),
with the gluing relation (b, 0) ∼∂(b), b ∈Bk∗. The free boundary is Bk∗× {1}, home-
omorphic to Bk∗. Here ∂: Bk∗→Lint is obtained by composing ∂k∗with the standard
embedding, or by a corresponding shift according to the index convention.
The role of the boundary condition ρk∗is not to modify the internal structural axioms
of the internal levels Wk (k < k∗), nor to retroactively change the local mathematical facts
11


<!-- page 12 -->

of the levels before truncation. It acts on lawful operations after truncation and prescribes
their behavior on the boundary. In other words, the boundary condition does not change
the internal levels themselves, but determines the gluing mode between internal levels and
the boundary layer, and further determines the allowed range of extension morphisms.
Three layers must be kept separate. The internal levels are the lawful levels k < k∗or
k ≤k∗, whose internal structural axioms and internal homology do not change because
truncation occurs. The boundary layer is Bk∗and its image in the gluing cylinder; it
carries the topological content of the residue. The global chain is L∂, constituted jointly
by internal levels, the boundary layer, and the gluing relation. The boundary condition
ρk∗is part of the residue triple; it is not independent of the residue structure, nor does it
duplicate the internal level axioms.
5.2
Residue Closure Condition
The residue closure condition is introduced as a natural form of boundary condition. Its
content is: after truncation occurs, any lawful operation must preserve the residue Rk∗
unchanged. Formally, for any lawful operation O acting on the chain with boundary,
require
O(Rk∗) = Rk∗.
In category-theoretic language, if the residue enters the global object through the gluing
map ∂: Bk∗→Lint, then this condition is equivalent to
O ◦∂= ∂◦O|Bk∗.
Here O|Bk∗denotes the restriction of O to the boundary layer. This condition does not
claim that O is the identity on internal levels, nor that O does not change other parts
of the global chain. It only requires that O preserve the structural relations among the
boundary space, gluing map, and boundary condition in the residue triple.
Proposition 5.1 (Categorical equivalence of the residue closure condition)
Let O be a lawful operation acting on the chain with boundary. If O preserves the
residue triple Rk∗= (Bk∗, ∂, ρk∗), then O satisfies O ◦∂= ∂◦O|Bk∗. Conversely, if O
satisfies this commutation relation and O preserves the boundary condition ρk∗, then O
preserves the residue triple.
Proof: The residue triple is constituted jointly by the boundary space Bk∗, the gluing
map ∂, and the boundary condition ρk∗. Preserving Rk∗means that the image of Bk∗
under O is still Bk∗, that the actions of ∂and O commute, and that ρk∗is unchanged. The
commutation relation O◦∂= ∂◦O|Bk∗is precisely the statement that ∂and O commute.
If ρk∗is further preserved, then the triple as a whole is unchanged. Conversely, if the
commutation relation holds and ρk∗is preserved, then all three components of the triple
are preserved. QED.
Proposition 5.1 is a definitional equivalence, not an existence theorem.
It shows
that the residue closure condition can be written as a commutation relation between
operations and the gluing map, but it does not guarantee that such operations exist.
Existence depends on the specific hierarchical chain, the specific residue structure, and
the specific family of lawful operations.
Proposition 5.2 (Screening of extension morphisms by the residue closure condition)
After truncation occurs, if a candidate operation O does not satisfy O(Rk∗) = Rk∗,
then O cannot serve as a lawful extension morphism preserving the boundary condition.
12


<!-- page 13 -->

If O satisfies this condition, then it at least passes this layer of screening by the residue
closure condition.
Proof: By the definition of the residue closure condition, a lawful operation must
preserve Rk∗. If O does not satisfy this condition, then it destroys the boundary condition
and hence is not a lawful operation preserving the boundary condition. If O satisfies this
condition, then it satisfies a necessary condition for the boundary condition. QED.
It must be emphasized: Proposition 5.2 gives only a necessary condition, not a suf-
ficient condition. An operation may preserve the residue and still fail to be a lawful
extension because it violates other structural axioms. The residue closure condition is a
boundary condition, not the whole condition for lawfulness.
The residue closure condition is currently introduced as an axiom. Whether it can be
independently derived from the truncation type, residue topology, or the axioms of the
category of lawful extensions remains an open problem. This openness does not affect
the conditional conclusions already stated in this section, but delimits their applicable
range.
5.3
Reconstruction of the Extension Category
On the basis of the residue closure condition, one can define the post-truncation exten-
sion category Ext∂. Its objects are the levels Wk. Its morphisms are lawful extensions
satisfying the residue closure condition. Before truncation, extension possibilities are de-
termined by the structural axioms of the current level; after truncation, extensions from
lower levels to higher levels must satisfy the boundary condition ρk∗. Therefore, extension
possibilities are reconstructed as a screened set of morphisms.
Formally, if O : Wi →Wj is a candidate extension, i < j, and j lies after truncation or
crosses the truncation point, then O belongs to the morphisms of Ext∂only if O satisfies
O(Rk∗) = Rk∗.
If O does not satisfy this condition, then O is not in Ext∂. If O satisfies this condition,
then O still needs to satisfy the original structural axioms of each level. The morphism set
of Ext∂is therefore the intersection of the original lawful extension set and the screening
defined by the residue closure condition.
Proposition 5.3 (Boundary screening in the extension category)
In Ext∂, a post-truncation extension from a lower level to a higher level exists if
and only if there exists at least one candidate map simultaneously satisfying the original
structural axioms and the residue closure condition. If the set of candidate maps is empty,
or all candidate maps fail the residue closure condition, then no extension exists in that
direction.
Proof: The morphism definition of Ext∂requires simultaneously satisfying lawful
extension and the residue closure condition. Existence is equivalent to the intersection
being nonempty. If the intersection is empty, then no morphism satisfying the definition
exists. QED.
Proposition 5.3 is a definitional conclusion. It converts the problem of extension ex-
istence into a problem of nonempty intersection, but does not provide an algorithm for
deciding nonemptiness of the intersection. In concrete cases, nonemptiness of the intersec-
tion may require verifying structural axioms level by level and verifying the commutation
relation between operations and ∂.
13


<!-- page 14 -->

The reconstruction of extension possibilities has two direct consequences. First, when
untruncated, each level is open to the next level, and extension possibilities are deter-
mined by the structural axioms of the current level. Second, after truncation, extension
possibilities are determined by the residue condition at the truncation point. Any oper-
ation attempting to extend from a lower level to a higher level must pass the boundary
condition screening. This screening does not change the internal structure of internal
levels, but changes the embedding mode of internal levels in the global chain and their
extension fate.
5.4
Ceiling Inference and Division of Lawful Segments
Ceiling inference means determining the precise position of the truncation point k∗. Its
dependency structure is as follows. First, identify the forbidden region Pk∗. Second, the
forbidden region is calibrated by the residue boundary condition. Third, lawful segments
and non-lawful segments are redivided. Fourth, the position of the untruncated part in
the whole is recalibrated by the truncation point.
Here the forbidden region Pk∗is the set of levels in the level index set K at which
lawful extension fails. It is calibrated by structural axiom failure, appearance of zero
divisors, failure of norm divisibility, self-reference halting, or other truncation triggers.
The residue boundary condition ρk∗describes the behavior of lawful operations on the
boundary after truncation, and therefore gives the boundary position of the forbidden
region. If Pk∗can be precisely calibrated by the boundary condition, then k∗can be
determined by the supremum or infimum of Pk∗, with the specific choice depending on
the index convention.
Proposition 5.4 (Ceiling inference under a discrete ordered index)
Let K be a discrete ordered index set, let the lawful segment have an upper bound,
let the forbidden region Pk∗be nonempty, and let Pk∗be calibratable by the boundary
condition ρk∗. If the “last lawful level” convention is used, then k∗is the greatest element
of the lawful segment; if the “first failed level” convention is used, then k∗is the least
element of the forbidden region. The two conventions differ only by an index shift.
Proof: Under a discrete ordered index set and the condition that the lawful segment
has an upper bound, the lawful segment has a greatest element. If the “last lawful level”
convention is used, this greatest element is k∗. If the “first failed level” convention is
used, the forbidden region is nonempty and ordered, so it has a least element, which is
k∗. The two conventions describe the same truncation position, differing only in index
convention. QED.
The conditions of Proposition 5.4 cannot be omitted. If K is not discrete, or the lawful
segment has no upper bound, or Pk∗cannot be calibrated by the boundary condition,
then ceiling inference cannot give a determinate position. In that case only conditional
or approximate judgments can be given.
Once the boundary is determined, the entire hierarchical chain is divided into a law-
fully extendable segment and a non-lawfully extendable segment. The position of the
untruncated part in the whole is recalibrated by the truncation point: they are now part
of a finite lawful extension segment, not part of an infinite ladder. This recalibration does
not change the internal structure of the untruncated part, but changes their embedding
mode and extension fate in the entire hierarchical chain.
Two kinds of change must be distinguished. The first is change at the combinatorial
14


<!-- page 15 -->

layer. The lawful extension segment changes from an unbounded chain to a chain with a
terminal object, which can be proved inside LCh, independent of the realization functor
Impl and of the topological properties of the residue space Bk∗. The second is change at
the homology layer. Whether global homology changes depends on the coupling relation
among the realization functor, boundary-space homology, gluing map, and boundary
map. The reconstruction of extension possibilities by boundary conditions lies at the
interface of the combinatorial layer and the conditional homology layer, and cannot be
unconditionally elevated to a global homology assertion.
5.5
Structural Isomorphism with Singularity Theory
[Structural Isomorphism] In singularity theory, a singularity at a critical point changes
the global branching structure, although the local solution branches outside the singu-
larity themselves are unchanged. The truncation point of a hierarchical chain can be
structurally compared with this: the residue is the singularity at the critical point, which
reorganizes the extension topology of the entire hierarchical chain.
This comparison
serves only as a structural isomorphism candidate, does not bear the proof responsibility
for the topologization of hierarchical chains, and does not replace internal proofs in the
respective fields.
The role of this structural isomorphism is to provide a terminology mapping: criti-
cal point corresponds to truncation point, singularity corresponds to residue boundary
layer, local solution branch corresponds to internal level, and global branching structure
corresponds to global chain. The boundary conditions of the mapping are: the local solu-
tion branches and global branching structure in singularity theory must be well defined,
and the internal levels and global chain in the hierarchical chain must likewise have a
topological realization under the realization functor Impl. Without these conditions, the
structural isomorphism has only heuristic significance and not theorem status.
5.6
Applicable Boundaries and Risk Registration
The applicable boundaries of boundary conditions and the reconstruction of extension
possibilities are as follows.
First, the residue closure condition is currently an axiom. Whether it can be indepen-
dently derived from the truncation type, residue topology, or the axioms of the category
of lawful extensions remains open.
Second, ceiling inference depends on the calibratability of the forbidden region. If Pk∗
cannot be precisely calibrated by the boundary condition, then the position of k∗cannot
be determined by Proposition 5.4.
Third, the existence of morphisms in the extension category Ext∂is not automatic.
The intersection of the original structural axioms and the residue closure condition may
be empty.
Fourth, the boundary condition does not change the internal structural axioms and
internal homology of internal levels. What it changes is the gluing mode between inter-
nal levels and the boundary layer, and the allowed range of extension morphisms after
truncation.
Fifth, combinatorial-layer change and homology-layer change must be separated. Af-
ter truncation, the lawful extension segment has a terminal object; this is a combinatorial-
15


<!-- page 16 -->

layer fact and can be stated without topologization. Whether global homology changes is
a conditional conclusion depending on the realization functor, boundary-space homology,
and boundary map.
Sixth, the singularity-theory comparison is labeled only [Structural Isomorphism]. It
provides no strict proof, nor does it build the topologization of hierarchical chains on
mechanisms from other fields.
Seventh, the multi-truncation-point case, the continuous-transition case, and the case
where no realization functor exists all require separate treatment. In these cases, the re-
construction of boundary conditions and extension possibilities may need to be weakened
or restated.
6
Precise Distinction Between Invariance of Internal
Topology and Change of Global Topology
6.1
Prior Distinction of Three Layers
The global topological discussion of hierarchical chains must first fix the realization func-
tor Impl : LCh →Top. After truncation there are two global objects: the boundary
realization object L∂= Lint ∪∂(Bk∗× [0, 1]) (free boundary ∼= Bk∗) and the homology
detection object Lc = Lint ∪∂CBk∗, with ∂assumed to be a cofibration or a homotopy
pushout; otherwise first perform a mapping cylinder replacement.
Three layers must be distinguished. First, internal levels: the levels Wk that already
lawfully exist before truncation, whose internal structural axioms, local mathematical
facts, and internal homology constitute the internal topological content. Second, bound-
ary layer: the realization Bk∗of the residue under Impl and its image in the gluing cylin-
der, carrying the boundary geometry of the truncation point. Third, global chain: L∂
(spatial realization) and Lc (homology detection), constituted jointly by internal levels,
boundary layer, and the corresponding construction. The distinction between invariance
of internal topology and change of global topology is the distinction between internal
levels and the two global objects, and the same “topological type” cannot be used to
refer to both without qualification.
16


<!-- page 17 -->

Internal levels Wk and inter-
nal maps; internal axioms and
H∗(Lint)
Boundary layer Bk∗with gluing
map ∂; carries residue geometry
and boundary conditions
L∂(gluing cylinder) spa-
tial boundary visible
Lc (mapping cone) ho-
mology detection channel
Three layers and the two global objects
Legend: Invariance statements belong to the internal layer; boundary data live in the
residue layer; global change statements must specify which global object (L∂or Lc) and
therefore which channel is being used.
Figure 2: Layer separation: internal levels, boundary layer, and channel-dependent global
objects.
6.2
Precise Formulation and Proof of Invariance of Internal
Topology
Proposition 6.1 (Invariance of internal restriction) Under the conditions that Impl
is fixed, the internal lawful segment is clearly defined, and ∂is good, the truncation event
Tk∗does not change the internal homology of Lint: Hn(Lint) is uniquely determined by
the internal levels and internal connection maps, and is independent of Bk∗and ∂.
Proof: The constructions of L∂and Lc both interact with Lint only at the image of
∂(Bk∗), do not modify internal points of Lint, and do not redefine the structural axioms
of internal levels. The chain complex for Hn(Lint) is generated by internal levels and
internal connection maps; Bk∗and ∂affect only the additional part outside Lint and the
relative homology. QED.
It is necessary to distinguish strictly between “internal homology is unchanged” and
“the image of internal homology in global homology is unchanged.”
Proposition 6.1
asserts only that Hn(Lint) itself is unchanged.
Proposition 6.2 (Channel dependence of the embedding mode) Internal ho-
mology is unchanged as an abstract group, but its image in global homology depends on
the detection channel: under the gluing cylinder channel i∗: Hn(Lint) →Hn(L∂) is al-
ways an isomorphism (Proposition 3.1), so the embedding is unchanged at the homology
layer; under the cone channel i∗: Hn(Lint) →Hn(Lc) is an isomorphism if and only if
˜H∗(Bk∗) = 0 (Proposition 3.3); otherwise the image and kernel of internal homology are
accounted for by the reduced homology of the residue.
Proof: The gluing cylinder channel is Proposition 3.1. The cone channel is the crite-
rion of Proposition 3.3. On the combinatorial layer, after truncation the lawful extension
segment has a greatest element, and this order-type change does not depend on Impl.
QED.
17


<!-- page 18 -->

This proposition shows that invariance of internal topology and change of global topol-
ogy can hold simultaneously without contradiction: internal levels are not retroactively
modified; what changes are the gluing relation between internal levels and the boundary
layer (spatial realization layer) and the image of internal homology in the global homology
of the cone channel (detection layer).
6.3
Layered Structure of Global Topological Change
Proposition 6.3 (Change at the combinatorial layer holds unconditionally)
If K has no greatest element and truncation occurs, then the order type of the lawful
extension segment changes from an unbounded chain to a chain with a terminal object.
See Section 3.3 (Proposition 3.4) for the proof.
Proposition 6.4 (Contractible residue boundary case) If Bk∗is contractible,
then under both channels Hn(L∂) ∼= Hn(Lc) ∼= Hn(Lint) for all n, so the homology layer
is unchanged, but the combinatorial layer still changes. See Proposition 3.5 for the proof.
Proposition 6.5 (Criterion for change at the homology layer) Under the cone
channel, Hn(Lc) ∼= Hn(Lint) for all n holds if and only if ˜H∗(Bk∗) = 0; in particular, if
Lint is contractible and ˜H∗(Bk∗)̸ = 0, then Lc ≃ΣBk∗, and the global homology is the
suspension of the residue homology. See Propositions 3.3 and 3.6 for the proof. Direction
correction as in Section 3.3.
Precise convention for global topological change: combinatorial-layer change always
holds (Proposition 6.3); under the gluing cylinder channel the global homotopy type is
unchanged (Proposition 3.1); under the cone channel global homology changes if and only
if the reduced homology of the residue is nontrivial (Proposition 6.5).
6.4
Standard Facts about Truncation Functors and Structural
Isomorphism
[Structural Isomorphism] The truncation functor τ≤n replaces a space X by its n-truncated
approximation without modifying X itself; the induced map gives πi isomorphisms for
i ≤n and kills homotopy groups for i > n; truncation generally does not preserve local
neighborhood structure (for example, the 0-truncation of S1 kills π1, and the local neigh-
borhood structure is completely different). Between hierarchical-chain truncation and
truncation functors there is only a structural isomorphism comparison: combinatorial-
layer change is an order-type change internal to LCh, homology-layer change depends on
channel choice, and standard facts about truncation functors do not automatically imply
global homology change of hierarchical chains.
6.5
Internal Invariance and Global Change in Topological Phase
Transitions
[Structural Isomorphism] Type-II topological phase transitions can occur without closing
the energy gap or breaking symmetry: in the saddle-driven mechanism, the normalized
order parameter is singular on a small set in phase space, topological invariants jump
18


<!-- page 19 -->

discretely, while local properties of internal bands outside the transition point are un-
changed; in the boundary-criticality mechanism, boundary scaling is characterized by the
boundary order parameter, and the existence of the boundary changes the topological
structure of the global phase diagram. The two mechanisms are not the same mecha-
nism; in the hierarchical-chain framework they correspond respectively to different sides
of combinatorial-layer change and homology-layer change, and cannot be welded into a
single assertion. Terminology mapping: phase transition point corresponds to truncation
point, boundary order parameter corresponds to residue boundary layer, local properties
of internal bands correspond to internal levels, and global phase diagram corresponds to
global chain. It does not bear proof responsibility.
6.6
Structural Isomorphism in Self-Referential Formal Systems
[Structural Isomorphism] G¨odel’s incompleteness theorem shows that a sufficiently strong
and recursively axiomatizable formal system cannot prove its own consistency internally.
This conclusion changes the type of the formal system as a global knowledge system: from
self-sufficiently closed to having a boundary. This is a structural isomorphism assertion,
not a topological theorem: it does not claim that the formal system has homology groups
in the usual sense. The residue, as the meta-rule layer that the system can still assert at
the halting point, is an internal series reading of “meta-truncation,” not G¨odel’s original
terminology. The proofs and truth values of theorems already in the system do not fail
because of truncation—internal layers are unchanged, while the boundary condition of the
global chain changes. This distinction is isomorphic to the distinction between invariance
of internal topology and change of global topology.
6.7
Applicable Boundaries, Risks, and Open Registration
First, the existence of Impl is not automatic; when it does not exist, only combinatorial-
layer conclusions are retained.
Second, goodness of ∂is a key condition for relative
homology computation. Third, channel discipline: under the gluing cylinder convention
relative homology is identically zero, while under the cone convention it is ˜Hn−1(Bk∗);
they cannot be mixed (programmatic statement in Chapter 7). Fourth, connectivity is
differentiated by channel: under the gluing cylinder channel, π0 and π1 are both un-
changed; under the cone channel, π0 has a merging effect (when ∂(Bk∗) touches multiple
components, they are merged via the cone point; when it lies in a single component, it is
unchanged), and π1 changes via a normal subgroup quotient; orientability is a conditional
proposition under manifold conditions. Fifth, combinatorial-layer change always holds
(for unbounded index sets, Proposition 6.3), and homology-layer change is decided by
Proposition 6.5. Sixth, level correction: Proposition 6.5 is a homology-layer criterion,
and there is no corresponding equivalence at the homotopy layer (see the level correction
in Section 3.3 for the acyclic-map phenomenon); the homotopy-layer criterion is regis-
tered as an open problem. Seventh, the truncation-functor, topological-phase-transition,
and G¨odel paragraphs are labeled only [Structural Isomorphism].
Open problems are the same as in Section 3.5; they do not weaken the proved con-
clusions, but delimit their applicable boundaries.
19


<!-- page 20 -->

7
Completeness of Detection Channels and Visibility
of Residues
7.1
Formulation of the Channel Problem
The residue as a boundary layer carries two roles: in space it is a boundary (structural
role), and in homology it is a contribution (detection role). Proposition 3.1 (invisibil-
ity) shows that the former role does not automatically produce the latter—the gluing
cylinder makes the boundary fully visible in space but completely invisible in homology.
This chapter elevates this phenomenon to a principle-level statement and gives a channel
completeness program.
Diagnosis: This framework previously rejected the cone and privileged the gluing
cylinder on the grounds of “same-order correspondence”; its error was to merge the two
functions of the residue into one construction and require a single construction to realize
both “boundary visibility” and “homology visibility.” Proposition 3.1 proves that this
is impossible at the homology layer: any cylinder-type construction that glues B as a
whole to Lint through one end face has a contractible cone as its quotient space, and its
homology contribution is always zero. Visibility is not a byproduct of construction, but
a property of the channel.
7.2
Axiom Table of the Three Channels
Channel
Construction
Relative
Homology
Global
Reading
Function
Boundary realization
(gluing cylinder)
L∂= Lint∪∂(B×[0, 1])
Hn = 0 (unconditional,
Proposition 3.1)
Homotopy type ≃Lint;
π0, π1 unchanged
Spatial realization; free
boundary ∼
= B
Homology detection
(mapping cone)
Lc = Lint ∪∂CB
Hn ∼
= ˜
Hn−1(B)
(Proposition 3.2)
Global homology
changes
⇐⇒˜
H∗(B)̸ = 0
(homology-layer
criterion, Proposition
3.3); π0 has a merging
effect; no equivalence
at the homotopy layer
(note)
Homology bookkeeping
(one suspension shift)
Dual reading (object with
boundary)
M a compact
orientable
d-dimensional manifold
with boundary, residue
realized as a boundary
component
Hi(M, B) ∼
= Hd−i(M)
(Lefschetz duality)
— (conditional
framework)
Complementary
reading under manifold
conditions
Table 1: Axiom table of the three channels.
Note: In the table, “changes ⇐⇒” is the homology-layer criterion (Proposition 3.3).
There is no corresponding equivalence at the homotopy layer: there exist constructions
with ˜H∗(Bk∗) = 0 but Lc̸ ≃Lint (acyclic-map-type constructions are known, where a
perfect normal subgroup of the fundamental group is quotiented while all homology is
preserved), so an assertion of the form “the global homotopy type changes if and only if
˜H∗(Bk∗)̸ = 0” is invalid under any channel; the homotopy-layer criterion is beyond the
tools of this paper and is registered as an open problem. The π0 merging effect (Section
3.2) is independent of the applicability range of the homology criterion and is itself always
accounted for by ˜H0(Bk∗)̸ = 0.
Proposition 7.1 (Discipline against mixing channels) Under the gluing cylinder
convention Hn(L∂, Lint) = 0, while under the cone convention Hn(Lc, Lint) ∼= ˜Hn−1(B);
20


<!-- page 21 -->

the two differ by one suspension and cannot be mixed. Any “same-order correspondence”
assertion Hn(L∂, Lint) ∼= Hn(B) does not hold: the quotient map (b, t) ↦→b required
for its proof is ill-defined on the quotient space (it violates the definition of a map at
(b, 0) ∼(b′, 0)), and this isomorphism has no construction supporting it under the gluing
cylinder channel.
Proof: Propositions 3.1 and 3.2 have already computed the two conventions respec-
tively; the ill-definedness argument is in the counterexample bookkeeping of Proposition
3.1. QED.
7.3
Visibility Principles for Residues
Principle V1 (Structural imperishability) The spatial realization of the residue as
a boundary layer always exists under the gluing cylinder and does not disappear because
of homology invisibility; combinatorial-layer change always holds (for unbounded index
sets, Proposition 3.4). The structural persistence of the boundary is independent of all
homology readings.
Principle V2 (Channel bookkeeping) The homology reading of the residue must
explicitly declare the detection channel; readings from different channels are related by
a fixed conversion—the cone channel pays one suspension shift ( ˜Hn−1), and the dual
channel transposes degrees (Hi versus Hd−i). A homology assertion without a declared
channel does not constitute a lawful assertion.
Principle V3 (Criterion) Under the cone channel, global homology changes if and
only if the reduced homology of the residue is nontrivial (Proposition 3.3, a homology-
layer criterion; for the lack of equivalence at the homotopy layer and the acyclic-map
phenomenon, see the level correction in Section 3.3 and the note in Section 7.2). “Bound-
ary exists ⇒homology changes” is a false proposition; the correct causal relation is
established through the channel: boundary existence (structural layer, always true) is
detected through the cone channel (detection layer, giving a nontrivial reading if and
only if ˜H∗̸ = 0).
This group of principles is a self-calibration of the program “structure precedes mea-
sure” at the topologization layer: the persistence of structure (the boundary layer) does
not depend on any measure reading, while any measure reading depends on channel choice
and must pay the corresponding bookkeeping cost. The previous failure of the “same-
order correspondence” convention is precisely the negative example of this principle: it
tried to exempt itself from bookkeeping, and as a result made the residue completely
invisible at the homology layer.
7.4
Restatement of the Three Conventions and Open Problems
Overall convention (three-channel restatement): the residue as a boundary layer always
changes the combinatorial order type of the hierarchical chain (Proposition 3.4); under
the gluing cylinder channel the global homotopy type is unchanged (Proposition 3.1,
invisibility); under the mapping cone channel global homology changes if and only if
the reduced homology of the residue is nontrivial (Proposition 3.3); under the manifold-
with-boundary condition Lefschetz duality gives a complementary reading (conditional
framework).
21


<!-- page 22 -->

Open problems (channel layer): first, intrinsic criteria for channel choice—which hi-
erarchical chains naturally realize as manifolds with boundary under Impl, thereby en-
abling the dual channel, and which can only enable the cone channel. Second, channel
superposition in the multi-truncation-point case: whether there is a spectral-sequence-
type organization among the cone constructions of multiple boundary layers.
Third,
concretization of the candidate spectral-sequence mechanism under the cone channel
(E2
p,q = Hp(K; ˜Hq−1(Bk∗)) ⇒Hp+q(Lc), merely a candidate form). Fourth, independent
derivation of the residue closure condition. Fifth, the degenerate form of the detection
channel in continuous transitions. Sixth, existence of a homotopy-layer criterion: whether
the acyclic-map phenomenon (level correction) can be systematically characterized within
the hierarchical-chain framework, or whether tools from an additive construction layer
must be introduced. These problems do not weaken the proved conclusions of Chapters
3 and 6, but delimit the applicable boundaries of the channel program.
8
Conclusions and Open Problems
8.1
Channelized Convention for Global Topological Change
The residue as a boundary layer always changes the combinatorial order type of the
hierarchical chain; effects at the homology layer must be stated through a detection
channel, and there is no channel-free homology assertion.
Combinatorial layer: if before truncation K has no greatest element, the lawful exten-
sion segment is unbounded; after truncation the lawful extension segment has a greatest
element, and the order type changes from an unbounded chain to a chain with a terminal
object. This change can be proved inside LCh, independent of Impl and of the topological
properties of Bk∗.
Homology layer: under the boundary realization channel (gluing cylinder), L∂≃Lint
holds unconditionally, and both the global homotopy type and homology are unchanged
(invisibility, Proposition 3.1). Under the homology detection channel (mapping cone),
Hn(Lc, Lint) ∼= ˜Hn−1(Bk∗), and global homology changes if and only if the reduced ho-
mology of the residue is nontrivial (Proposition 3.3). Under the manifold-with-boundary
condition, Lefschetz duality gives a complementary reading (conditional framework). The
discipline of the three channels is given in Chapter 7.
8.2
Invariance of Internal Topology and Change of Global Topol-
ogy
The internal structural axioms, local mathematical facts, and internal homology of inter-
nal levels Wk (k < k∗or k ≤k∗) are not retroactively changed by truncation: Hn(Lint)
is determined by internal levels and internal connection maps, independent of Bk∗and ∂
(Proposition 6.1). However, the image of internal homology in global homology depends
on the channel: under the gluing cylinder channel it is always an isomorphism, and under
the cone channel it is an isomorphism if and only if ˜H∗(Bk∗) = 0 (Proposition 6.2). The
22


<!-- page 23 -->

boundary condition ρk∗prescribes the behavior of lawful operations on the boundary af-
ter truncation; the residue closure condition O ◦∂= ∂◦O|B screens extension morphisms
and reconstructs extension possibilities; after ceiling inference determines k∗, the position
of the untruncated part in the whole is recalibrated. Internal levels are unchanged, the
gluing relation and embedding image change, and extension fate changes—these three
hold simultaneously without contradiction.
8.3
Applicable Boundaries and Structural Isomorphism
First, the existence of Impl is not automatic; when it does not exist, only combinatorial-
layer conclusions are retained.
Second, goodness of ∂is a key condition for relative
homology computation. Third, channel discipline: under the gluing cylinder convention
relative homology is identically zero, while under the cone convention it is ˜Hn−1(Bk∗);
they cannot be mixed.
Fourth, connectivity is differentiated by channel: under the
gluing cylinder channel, π0 and π1 are both unchanged; under the cone channel, π0
has a merging effect (when ∂(Bk∗) touches multiple components, they are merged via
the cone point, always accounted for at the homology layer by ˜H0(Bk∗)̸ = 0), and π1
changes via a normal subgroup quotient; orientability is a conditional proposition under
manifold conditions. Fifth, cross-domain material (truncation functors and Postnikov
towers, the two mechanisms of saddle driving and boundary criticality, the G¨odel meta-
rule rigid layer, and the candidate reading of the Navier–Stokes energy-class boundary
obstruction) is labeled only [Structural Isomorphism] and does not replace internal proofs
in the respective fields.
8.4
Open Problems
First, characterization of the existence of realization functors Impl for general constraint
networks. Second, the concrete mechanism by which residue spaces determine global
topological invariants: in the Cayley–Dickson case, G2 and V2(R7) (the norm
√
2 slice)
form the principal bundle SU(2) →G2 →V2(R7), whose reduced homology is nontriv-
ial; under the cone channel the premise of the criterion is satisfied, but the spectral-
sequence mechanism by which invariants enter global homology is only a candidate form
(E2
p,q = Hp(K; ˜Hq−1(Bk∗)) ⇒Hp+q(Lc)), with applicability conditions to be argued.
Third, independent derivation of the residue closure condition. Fourth, intrinsic crite-
ria for channel choice and channel superposition for multiple truncation points. Fifth,
weakened form of the boundary layer in continuous transitions.
Precise form of the overall assertion: the residue as a boundary layer always changes
the combinatorial order type of the hierarchical chain; under the gluing cylinder chan-
nel the global homotopy type is unchanged, and under the mapping cone channel global
homology changes if and only if the reduced homology of the residue is nontrivial; the in-
ternal homology and mathematical facts of internal levels are not retroactively changed by
truncation. This convention does not depend on cross-domain analogies, does not exceed
the established constructions, does not miswrite conditional conclusions as unconditional
theorems, and does not exempt channel bookkeeping.
23


<!-- page 24 -->

Remark
The translation of this article was done by DeepSeek, and the mathematical modeling
and the literature review of this article were assisted by DeepSeek.
References
[1] Hurwitz, Adolf. “¨Uber die Composition der quadratischen Formen von beliebig vie-
len Variabeln.” Nachrichten von der Gesellschaft der Wissenschaften zu G¨ottingen,
Mathematisch-Physikalische Klasse (1898): 309–316.
[2] Baez, John C. “The Octonions.” Bulletin of the American Mathematical Society 39,
no. 2 (2002): 145–205. https://doi.org/10.1090/S0273-0979-01-00934-X.
[3] Moreno, Guillermo. “The Zero Divisors of the Cayley–Dickson Algebras over the
Real Numbers.” Bolet´ın de la Sociedad Matem´atica Mexicana (3) 4, no. 1 (1998):
13–28.
[4] Reggiani, Silvio. “The Geometry of Sedenion Zero Divisors.” arXiv:2411.18881, 2024.
[5] Rasekh, Nima. “An Elementary Approach to Truncations.” arXiv:1812.10527, 2018.
[6] Angelani, Luca, and Giancarlo Ruocco. “Role of Saddles in Topologically Driven
Phase Transitions: The Case of the d-Dimensional Spherical Model.” Physical Review
E 77 (2008): 052101. https://doi.org/10.1103/PhysRevE.77.052101.
[7] Wu, Xiao-Chuan, Yichen Xu, Hao Geng, Chao-Ming Jian, and Cenke Xu. “Boundary
Criticality of Topological Quantum Phase Transitions in Two-Dimensional Systems.”
Physical Review B 101 (2020): 174406. https://doi.org/10.1103/PhysRevB.101.
174406.
[8] G¨odel, Kurt. “¨Uber formal unentscheidbare S¨atze der Principia Mathematica und
verwandter Systeme I.” Monatshefte f¨ur Mathematik und Physik 38 (1931): 173–198.
[9] Hatcher, Allen. Algebraic Topology. Cambridge: Cambridge University Press, 2002.
See Chapter 4 for Postnikov towers and obstruction theory.
[10] Zhou, Changzheng, and Zhou, Ziqing. “The Ladder of Truncation A: A Unified Cri-
terion for Hard Truncation, Soft Truncation, and Meta-Truncation.” Zenodo (2026).
https://doi.org/10.5281/zenodo.23148873.
[11] Zhou, Changzheng, and Zhou, Ziqing. “The Ladder of Truncation B: The Paradigm
of Algebraic Hard Truncation—From Hurwitz’s Theorem to G2 Rigid Anchoring.”
Zenodo (2026). https://doi.org/10.5281/zenodo.23151835.
[12] Zhou, Changzheng, and Zhou, Ziqing. “The Ladder of Truncation C: Spectral Gap
Preservation and Regularity Boundaries—Second-Order Convergence of Elliptic Op-
erator Discretizations and the Infeasibility Boundary Calibration for the Three Di-
mensional Navier–Stokes Problem.” Zenodo (2026). https://doi.org/10.5281/
zenodo.23156381.
24


<!-- page 25 -->

[13] Zhou, Changzheng, and Zhou, Ziqing. “The Ladder of Truncation D: An Intro-
ductory Anatomy of Geometric Soft Truncation—Explicit Construction of the Five
Configuration, Exact Volume Arithmetic, and Dimensional Fate.” Zenodo (2026).
https://doi.org/10.5281/zenodo.23177031.
[14] Zhou, Changzheng, and Zhou, Ziqing. “The Ladder of Truncation E: Bookkeep-
ing Recalculation of the Four-Dimensional Kakeya Combinatorial Ceiling—Lattice
Extremality Conjecture, Fixed-Order Scheme Classes, and the Information Kernel
Criterion.” Zenodo (2026). https://doi.org/10.5281/zenodo.23179661.
[15] Zhou, Changzheng, and Zhou, Ziqing. “The Ladder of Truncation F: Meta-
Truncation—The Non-Self-Bootstrapping of the Rule Ladder and the Three-Layer
Rigid Architecture.” Zenodo (2026). https://doi.org/10.5281/zenodo.23182796.
[16] Zhou, Changzheng, and Zhou, Ziqing. “The Ladder of Truncation G: Categorical
Unification—A Diagonalization Witness of Three Truncation Traditions in the Cat-
egory of Sets.” Zenodo (2026). https://doi.org/10.5281/zenodo.23200767.
Appendix A: Notation, Terminology, and Basic Con-
ventions
A.1 Basic Notation
Hierarchical chain: L = ({Wk}k∈K, {ιk}k∈K), with K a discrete ordered level index set.
Connection map: ιk : Wk →Wk+1.
Lawful extension: ιk preserves the required
structural axioms.
Truncation point: k∗. The “last lawful level” convention and the “first failed level”
convention differ only by an index shift, and the convention is consistent throughout.
Residue: Rk∗= (Bk∗, ∂k∗, ρk∗); Bk∗= ∅is the degenerate case, in which the residue is
empty, L∂= Lc = Lint, and all propositions hold trivially.
Open chain: a hierarchical chain without truncation, denoted L◦. Chain with bound-
ary: the global object after truncation. Internal chain: the topological realization of the
lawful internal segment, denoted Lint.
Realization functor: Impl : LCh →Top (or ∞-category), additional data, whose
existence is not automatic.
Two global objects: boundary realization object L∂= Lint ∪∂glue (Bk∗× [0, 1]), free
boundary ∼= Bk∗; homology detection object Lc = Lint ∪∂glue CBk∗, relative homology
Hn(Lc, Lint) ∼= ˜Hn−1(Bk∗).
Symbol splitting: ∂glue exclusively denotes the gluing map Bk∗→Lint (topological
construction), ∂hom exclusively denotes the chain-complex boundary homomorphism, and
∂∗exclusively denotes the boundary homomorphism in the long exact sequence. The three
no longer share ∂.
Forbidden region: Pk∗. Extension category: Ext∂. Axiom RCC: residue closure con-
dition O(Rk∗) = Rk∗, categorical form O ◦∂glue = ∂glue ◦O|Bk∗.
25


<!-- page 26 -->

A.2 Three Layers
First, internal levels: Wk, k < k∗or k ≤k∗, levels that already lawfully exist before trun-
cation. Their internal structural axioms, local mathematical facts, and internal homology
constitute the internal topological content.
Second, boundary layer: Bk∗and its image in the gluing cylinder. It carries the topo-
logical content of the residue and is the boundary or singularity layer at the truncation
point.
Third, global chain: L∂, constituted jointly by internal levels, boundary layer, and
gluing relation.
Internal levels can continue to participate in lawful extension, while the boundary
layer marks the termination of extension.
The boundary layer is not an extra layer
parallel to internal levels, but the boundary of the global chain.
A.3 Two Distinctions of Invariance
Invariance of internal topology: for k < k∗or k ≤k∗, the internal mathematical facts,
local structural axioms, and internal homology of Wk do not change because truncation
occurs.
Under the realization functor, Hn(Lint) is determined by internal levels and
internal connection maps, independent of the topological properties of Bk∗and of the
concrete form of ∂.
Change of global topology: the type of L∂as a global topological object changes.
This change must be layered: combinatorial-layer change always holds, and homology-
layer change holds conditionally.
A.4 Assertion Stratification Labels
[Proved]: conclusions strictly derived from the propositions of Chapters 3, 4, 5, and 6,
under the explicit choice of LCh and Impl and with ∂a cofibration or in the homotopy
pushout sense.
[Conditional Framework]: conclusions depending on additional conditions such as the
existence of the realization functor, goodness of the gluing map, nontriviality of boundary-
space homology, and orientability of manifolds.
[Structural Isomorphism]: cross-domain comparisons that do not carry topological
assertions. Materials such as Postnikov towers, topological phase transitions, G¨odel’s
incompleteness theorem, and supercritical closure failure of Navier–Stokes can only serve
as structural isomorphism candidates.
26


<!-- page 27 -->

Appendix B: Formal Definitions of Hierarchical Chains,
Truncation Points, and Residues
B.1 Category of Hierarchical Chains
Define the category of hierarchical chains LCh: objects are pairs L◦= ({Wk}k∈K, {ιk}k∈K),
where ιk : Wk →Wk+1 is a lawful extension; morphisms are families of transforma-
tions f = {fk : Wk →W ′
k}k∈K preserving level indices and connection maps, satisfying
fk+1 ◦ιk = ι′
k ◦fk.
B.2 Truncation Event: Combinatorial Layer and Homology Layer
The truncation event Tk∗indicates that lawful extension terminates at k∗, with the formal
condition that there is no ιk∗: Wk∗→Wk∗+1 preserving the structural axioms (under the
“first failed level” convention, equivalently there is no ιk∗−1).
Combinatorial layer: truncation is a discrete and irreversible event; if before trunca-
tion K has no greatest element, the lawful segment is unbounded, and after truncation
the lawful segment Kint has a greatest element. This order-type change can be proved
inside LCh, independent of Impl and the topology of Bk∗. For the proof location, see
Sections 3.3, 4.2, and 6.3.
Homology layer: global homology effects are stated through channels.
Under the
gluing cylinder channel L∂≃Lint (Proposition 3.1), unchanged. Under the cone channel
Hn(Lc, Lint) ∼= ˜Hn−1(Bk∗), and global homology changes if and only if ˜H∗(Bk∗)̸ = 0
(Proposition 3.3). For the proof location, see Sections 3.1, 3.3, 4.3, and 6.3.
B.3 Residue Triple
The residue Rk∗is formalized as a triple (Bk∗, ∂k∗, ρk∗): boundary space, boundary gluing
map, and boundary condition. The chain with boundary is written L∂= Lint∪∂glue (Bk∗×
[0, 1]), (b, 0) ∼∂glue(b). Bk∗is not an extra layer parallel to internal levels, but a boundary
layer: internal levels continue to participate in lawful extension, and the boundary layer
marks the termination of extension.
B.4 Basic Propositions
Proposition B.1 (Invariance of internal restriction) For any k < k∗or k ≤k∗,
truncation does not change the internal structural axioms and internal homology of Wk;
Hn(Lint) is uniquely determined by internal levels and internal connection maps, inde-
pendent of Bk∗and ∂glue. Proof: The constructions of the gluing cylinder and cone act
only on the image of ∂glue(Bk∗), do not modify internal points of Lint; the chain complex
for Hn(Lint) is generated by internal data. QED.
Proposition B.2 (Layered structure of global type change) Combinatorial
layer: if K has no greatest element and truncation occurs, the order type of the lawful
extension segment changes from an unbounded chain to a chain with a terminal object,
and this holds unconditionally. Homology layer: under the cone channel global homology
27


<!-- page 28 -->

changes if and only if ˜H∗(Bk∗)̸ = 0; in particular, when Lint is contractible and ˜H∗(Bk∗)̸ =
0, Lc ≃ΣBk∗. Under the gluing cylinder channel the global homotopy type is always
unchanged (the mapping cylinder is equivalent to the target Lint, not the source Bk∗).
Proof: The combinatorial layer is in Section 3.3; the homology layer is in Propositions
3.1, 3.3, and 3.6. A contractible residue gives a boundary example in which the homology
layer is unchanged but the combinatorial layer changes. QED.
Proposition B.3 (Boundary is not an internal layer) Rk∗does not participate in
the internal homology of the levels before truncation, but enters global homology through
channels: under the gluing cylinder channel it is realized in space as a free boundary (with
zero homology contribution), while under the cone channel it enters global homology
through ˜Hn−1(Bk∗) and the boundary homomorphism ∂∗: ˜Hn−1(Bk∗) →Hn−1(Lint).
The internal homology Hn(Lint) itself is always unchanged. QED.
Appendix C: The Cayley–Dickson Ladder as a Stan-
dard Example
C.1 Ladder Structure
The Cayley–Dickson construction gives:
Level
Algebra
Real Dimension
Status
0
R
1
Lawful
1
C
2
Lawful
2
H
4
Lawful
3
O
8
Lawful
4
S
16
Truncated, zero divisors appear
Table 2: The Cayley–Dickson ladder.
Following the notation of the main text, S denotes the sedenion level. The truncation
point k∗= 4 corresponds to the loss of the finite-dimensional real normed division algebra
property at the sedenions. Hurwitz’s theorem excludes finite-dimensional real normed di-
vision algebras of dimension greater than 8, so this truncation is not a technical oversight,
but a termination at the level of structural axioms.
C.2 Residue Structure
In the Cayley–Dickson case, the residue is not a passive remainder, but the boundary
model at the truncation point. The factual anchoring is:
Z(S) ∼= G2,
ZD(S) ∼= V2(R7),
28


<!-- page 29 -->

and they form the principal bundle
SU(2) →G2 →V2(R7).
Here ZD(S) should be understood as the slice of norm
√
2 with nontrivial annihilators,
not the entire zero-divisor cone. Therefore the local model of Rk∗is jointly characterized
by G2, V2(R7), and their fiber structure. Specifically:
G2 is the octonion automorphism group, representing the rigid symmetry anchoring
of the structure before truncation;
ZD(S) is an exact slice of the zero-divisor carrier space;
V2(R7) is the Stiefel manifold, marking the geometric organization of zero-divisor
directions;
the SU(2) fiber gives the local symmetry inside the boundary layer.
C.3 Internal Invariance and Global Change
Internal invariance: the multiplication tables, norms, and automorphism groups of R, C,
H, and O remain unchanged after truncation occurs at the sedenions. Truncation is a
future event and cannot retroactively modify the mathematical content of past levels.
Global change: the hierarchical chain changes from a ladder that can continue up-
ward into a finite lawful ladder with boundary at the sedenions. Termination, bound-
ary homology, connectivity, and extension possibilities all change. Combinatorial-layer
change holds unconditionally; homology-layer change holds conditionally. Under the cho-
sen realization, since G2 and V2(R7) have nontrivial homology, the conditional premise of
homology-layer change can be satisfied, but the concrete computation of global homology
remains an open problem.
Ceiling inference: the forbidden region is jointly calibrated by the appearance of
zero divisors, failure of norm divisibility, and breakdown of the division-algebra axioms.
Once the boundary is determined, the entire hierarchical chain is divided into a lawfully
extendable segment and a non-lawfully extendable segment.
Appendix D: Computational Framework for Bound-
ary Homology and Global Topological Invariants
D.1 Internal Chain and Two Global Objects
Denote the internal chain Lint = hocolimk<k∗or k≤k∗Impl(Wk). After truncation there are
two global objects: the boundary realization object L∂= Lint ∪∂glue (Bk∗× [0, 1]) and the
homology detection object Lc = Lint ∪∂glue CBk∗. By default ∂glue is a cofibration or a
homotopy pushout is taken; otherwise first perform a mapping cylinder replacement.
L∂is the mapping cylinder of ∂glue, deformation retracting to Lint; the quotient space
L∂/Lint = CBk∗is contractible, so Hn(L∂, Lint) = 0 (good pair). Lc is the mapping cone;
the quotient space Lc/Lint = CBk∗/Bk∗≃ΣBk∗, so Hn(Lc, Lint) ∼= ˜Hn−1(Bk∗). The two
conventions differ by one suspension and cannot be mixed (Proposition 7.1).
29


<!-- page 30 -->

D.2 Long Exact Homology Sequence (Cone Channel)
The pair (Lc, Lint) gives the long exact sequence
· · · →Hn(Lint) →Hn(Lc) →˜Hn−1(Bk∗) →Hn−1(Lint) →· · · .
Here i∗is induced by the internal embedding, j∗by the quotient map, and ∂∗is the
boundary homomorphism. Criterion: i∗is an isomorphism in all degrees if and only if
˜H∗(Bk∗) = 0 (Proposition 3.3). Global homology is jointly determined by internal homol-
ogy, reduced homology of the residue, and the coupling of the boundary homomorphism;
the specific content of the change is completely accounted for by ∂∗.
Bookkeeping degeneration of the gluing cylinder channel: the relative term is identi-
cally zero, and i∗: Hn(Lint) →Hn(L∂) is always an isomorphism—boundary realization
exists while homology is invisible; this is the construction-level expression of the invisi-
bility principle of Chapter 7.
D.3 Connectivity, Orientability, and Termination
Connectivity: an open chain is one-dimensionally connected in the level-index direction;
a chain with boundary no longer has a lawful path from k∗to higher levels at the trunca-
tion point. This is a combinatorial-layer connectivity change and can be stated without
topologization. Whether topological connectivity changes depends on the overlap con-
dition between the gluing image and the internal chain. If Lint is connected and Bk∗
is nonempty, then the gluing cylinder Bk∗× [0, 1] is connected and is connected to Lint
through a nonempty gluing, so L∂is connected.
If the image of ∂does not connect
different components of Lint, the number of connected components may change.
Orientability: if Lint and Bk∗are both orientable manifolds and ∂preserves orienta-
tion, then L∂is orientable; if Bk∗is non-orientable, or ∂reverses local orientation, then
L∂is non-orientable. This conclusion depends on manifold structure and orientability
in the sense of Poincar´e duality, and cannot be unconditionally generalized to arbitrary
topological spaces.
Termination: an open chain has no terminal point; a chain with boundary has a termi-
nal point. Termination changes the finiteness type of the hierarchical chain. Termination
is a combinatorial-layer fact and can be stated without topologization.
D.4 Boundary Terms in the Cayley–Dickson Case
Under realization, the topological invariants of G2 and V2(R7) in the Cayley–Dickson
case, such as homology groups, fundamental groups, and characteristic classes, consti-
tute candidate content of boundary homology. They enter global homology through the
boundary map. The concrete computation is an open problem, but the framework is
already clear:
H∗(G2),
H∗(V2(R7)),
π1(V2(R7))
are not the internal homology of the internal levels R, C, H, O, but the contribution of
the boundary layer Rk∗to the global topology. ZD(S) should be understood as the slice
of norm
√
2 with nontrivial annihilators, not the entire zero-divisor cone.
30


<!-- page 31 -->

Appendix E: Correspondence Table of Truncation Type—
Residue Structure—Boundary Condition
The main text distinguishes hard truncation, soft truncation, and meta-truncation. Their
residue contents need not be isomorphic, but as boundary layers they have a common
effect on global topology.
Truncation
type
Trigger condition
Residue object
Boundary
condition
Global
topological effect
Typical example
Hard truncation
Structural axioms
fail discretely at
some level
Rigid symmetry
anchoring
Preserve residue
unchanged; forbid
failed axioms from
re-entering
Open chain
becomes
terminating chain;
extension ladder
capped
Cayley–Dickson
sedenion zero
divisors
Soft truncation
Higher-order
combinatorial
obstruction cannot
be eliminated
Higher-order
combinatorial
obstruction class
Obstruction class
vanishing condition
Extension category
reconstructed;
lawful segment
recalibrated
Sheaf-theoretic
obstruction,
cohomology class
blocking
Meta-truncation
Self-reference
prevents the system
from internally
self-certifying
Meta-rule rigid
layer
Consistency not
internally provable;
meta-rules
preserved
Formal system
changes from
self-sufficiently
closed to having
boundary
G¨odel’s
incompleteness
theorem
Table 3: Correspondence table of truncation type, residue structure, and boundary con-
dition.
E.1 Unified Discipline
What the three share is not the residue content, but the boundary effect:
the residue does not retroactively modify internal levels;
the residue enters global topology as a boundary layer;
boundary conditions reconstruct extension possibilities;
the global chain changes from open-chain type to chain-with-boundary type.
Therefore, this appendix establishes only a structural comparison and does not claim
that the residue objects of hard truncation, soft truncation, and meta-truncation are
isomorphic to one another.
Combinatorial-layer change always holds; homology-layer
change holds conditionally. For the relevant proof locations, see Sections 3.3, 4.2, 4.3,
and 6.3.
Appendix F: Residue Closure Condition and Exten-
sion Category Constraints
F.1 Residue Closure Condition
Axiom RCC: after truncation occurs, any lawful operation must preserve the residue Rk∗
unchanged. Formally, for any lawful operation O, if O acts on the chain with boundary,
then
O(Rk∗) = Rk∗.
31


<!-- page 32 -->

In category-theoretic language, this can be written as
O ◦∂= ∂◦O|Bk∗.
The residue closure condition is not a technical additional assumption, but a natural form
of boundary condition: the boundary condition does not change the local properties of
internal points, but determines the behavior of solutions on the entire region. It does
not modify the internal structural axioms of internal levels Wk, nor does it retroactively
change the local mathematical facts of the levels before truncation.
F.2 Extension Category
Define the extension category Ext∂:
objects are the levels Wk;
morphisms are lawful extensions satisfying the residue closure condition;
after truncation, extensions from lower levels to higher levels must satisfy the bound-
ary condition ρk∗.
Thus extension possibilities are reconstructed:
when untruncated, extension possibilities are determined by the structural axioms of
the current level;
after truncation, extension possibilities are determined by the residue condition at the
truncation point;
any operation attempting to extend from a lower level to a higher level must pass the
boundary condition screening.
The morphism set of Ext∂is the intersection of the original lawful extension set and
the screening defined by the residue closure condition. If the intersection is empty, then
no extension exists in that direction. This existence is not automatic.
F.3 Ceiling Inference
Ceiling inference means determining the precise position of the truncation point k∗. Its
dependency structure is:
identify the forbidden region Pk∗;
the forbidden region is calibrated by the residue boundary condition;
lawful segments and non-lawful segments are redivided;
the position of the untruncated part in the whole is recalibrated by the truncation
point.
Under a discrete ordered index set and the condition that the lawful segment has an
upper bound, if the “last lawful level” convention is used, then k∗is the greatest element
of the lawful segment; if the “first failed level” convention is used, then k∗is the least
element of the forbidden region. The two conventions differ only by an index shift. If K
is not discrete, or the lawful segment has no upper bound, or Pk∗cannot be calibrated
by the boundary condition, then ceiling inference cannot give a determinate position.
This recalibration does not change the internal structure of the untruncated part, but
changes their embedding mode and extension fate in the entire hierarchical chain.
32


<!-- page 33 -->

F.4 Independence Problem
The residue closure condition is currently an axiomatic assumption.
Its independent
derivation remains open: whether it can be derived from the truncation type, residue
topology, or the axioms of the category of lawful extensions requires further study. This
openness does not weaken the conditional conclusions already stated, but delimits their
applicable range.
Appendix G: Cross-Domain Comparisons: Postnikov
Towers, Topological Phase Transitions, G¨odel, Navier–
Stokes
G.1 Cross-Domain Comparison Table
Domain
Truncation event
Residue/boundary
object
Global topological
change
Internally invariant
part
Algebraic topology
Truncation functor τ≤n
Postnikov layers,
homotopy groups
Homotopy type
simplified or
approximated
The original space X
itself is not modified;
X →τ≤nX induces
isomorphisms on
homotopy groups of
order n and below, and
kills homotopy groups
above order n
Topological phase
transition:
saddle-driven
Normalized order
parameter singular on a
small set in phase space
Small-set singularity in
phase space
Topological invariants
jump discretely; phase
diagram changes
Local band properties
outside the transition
point
Topological phase
transition: boundary
criticality
Boundary scaling at a
two-dimensional
deconfined quantum
critical point
Boundary order
parameter
Existence of boundary
changes global
phase-diagram topology
Local band properties of
the bulk phase
Formal systems
G¨odel self-reference
halting
Meta-rule rigid layer
From self-sufficiently
closed to having
boundary
Proofs and truth values
of existing theorems
Fluid equations
Three-dimensional
Navier–Stokes
supercritical closure
failure
Energy-class boundary
obstruction (candidate
reading)
Closure type changes
Low-order estimates and
local solutions
Cayley–Dickson
Sedenion zero divisors
G2, V2(R7), etc.
Infinite ladder becomes
terminating ladder
Multiplication tables of
R, C, H, O
Table 4: Cross-domain comparison table.
G.2 Limits of Analogy
What these domains share is the structural pattern:
lawful extension →failure at some level →residue as boundary →global type change.
But they do not share the same objects, the same homology theory, or the same
physical mechanism. Therefore, cross-domain comparisons can only serve as structural
isomorphism candidates and cannot replace internal proofs in the respective fields. Post-
nikov towers and truncation functors are standard tools for studying the global homotopy
type of spaces, but truncation does not modify the original space X itself; it constructs
a new approximating object of X. Truncation generally does not preserve local neigh-
borhood structure. In topological phase transitions, the saddle-driven mechanism and
33


<!-- page 34 -->

the boundary-criticality mechanism are not the same mechanism and must be treated
separately. In the G¨odel paragraph, the residue as a meta-rule layer is an internal series
reading of “meta-truncation,” not G¨odel’s original terminology. The energy-class bound-
ary obstruction in the Navier–Stokes row is a candidate reading and does not carry strict
topological assertions.
G.3 Global Applicable Boundaries and Risks
First, existence of the realization functor. General constraint networks do not necessarily
have a natural topological realization. If Impl does not exist, then the global topological
language is not applicable, and only combinatorial-layer conclusions can be retained.
Second, goodness of the gluing map. ∂being a cofibration or a homotopy pushout
is a key condition for relative homology isomorphisms and long exact sequences. If this
condition is ignored, excision isomorphisms and long exact sequences may fail.
Third, choice of boundary construction. When the gluing cylinder is used, Hn(L∂, Lint) =
0 (invisibility, Proposition 3.1); when the cone is used, Hn(Lc, Lint) ∼= ˜Hn−1(Bk∗). The
two differ by one suspension and cannot be mixed. The channel dichotomy of Chapter 7
is the convention of this paper.
Fourth, orientability and connectivity conditions. The orientability conclusion de-
pends on manifold structure and orientation-preserving gluing; the connectivity conclu-
sion depends on the overlap between the gluing image and the internal chain. In the
absence of these conditions, only conditional propositions can be given.
Fifth, combinatorial-layer change and homology-layer change must be separated. Com-
binatorial layer change always holds; homology-layer change holds conditionally. A con-
tractible residue gives a boundary case in which the homology layer is unchanged but the
combinatorial layer changes.
Sixth, cross-domain material is labeled only [Structural Isomorphism]. It provides no
strict proof, nor does it build the topologization of hierarchical chains on mechanisms
from other fields.
Open problems include: characterization of the existence of realization functors for
general constraint networks; the spectral-sequence mechanism from residue homology to
global homology; independent derivation of the residue closure condition; superposition of
global topological types in the multi-truncation-point case; and the weakened form of the
boundary layer when the transition is continuous rather than discrete. These problems
do not weaken the proved conclusions, but delimit their applicable boundaries.
34
