

<!-- page 1 -->

The Ladder of Truncation L1: Triangulated
Realization of Cohomological Carriers—Euler-Factor
Defect Chain Complex
Zhou Changzheng, Zhou Ziqing
Email: ziqing-zhou@outlook.com
October 30, 2026
Abstract
This paper treats the first layer of the problem of making rigorous the cohomo-
logical carrier on which the registration of truncation coordinates at the number-
theoretic layer depends: without relying on any analytic input, we construct a
purely algebraic chain complex whose generators are prime local factors and whose
differential is the defect map of a local factor relative to the unit. The complex has
as its degree-0 object the monoid ring A of the multiplicative monoid N+, as its
degree-1 object the free Abelian group X on the set of primes, and as its degree-
(−1) object the ring of integers Z. On prime basis elements the defect differential
is ι(ep) = [p] −[1], and the augmentation is ε([n]) = 1. We prove that this con-
struction satisfies ε ◦ι = 0, that ι is injective, that the zeroth homology has as a
free Z-basis all composite indices, and that the first and all remaining homology
vanish. On this basis we incorporate the multiplicative structure of A: we prove
that A is isomorphic as a Z-algebra to the polynomial ring Z[xp : p ∈P] in sev-
eral variables, give a multiplicative identity for defect elements, and distinguish
the trivialization of the A-linear closure from the generation gap of the Z-linear
version. We further define a valuation shadow ρs and an index-type linear function
λ, prove that ρs(ι(ep)) = Yps −1 gives a formal counterpart of the local Euler-
factor defect, and prove the Z-module direct-sum decomposition of H0 according
to the zero/nonzero pattern of λ: nontrivial prime-power indices give a free direct
summand, while composite indices that are not prime powers span the kernel of
λ. All proved conclusions are borne by proofs in the full text, while finite-window
machine checks verify only implementation consistency. Structural-layer readings
provide only positive positional correspondences and are not upgraded to analytic
theorems; the second-layer carrier problem is registered as an open node, and its
survival criterion is not settled.
Keywords: chain complex; monoid ring; augmentation ideal; Euler product; defect dif-
ferential; valuation shadow; homology; direct sum decomposition; triangulated category;
Weil explicit formula
1


<!-- page 2 -->

1
Introduction
The registration certificate for truncation coordinates at the number-theoretic layer uses
cohomological notation—mapping cones, long exact sequences, and connecting homomorphisms—
as a formal translation dictionary. The dictionary itself explicitly declares that cones and
cohomology groups require a triangulated category or a chain-complex structure as car-
rier, whereas the category in which the Euler product map lives has not yet been endowed
with such a structure; hence all cohomological readings are only structural positional cor-
respondences. The task of making this open state rigorous is split into three layers: the
first is a purely algebraic formal combinatorial layer, which can be fully proved without
any analytic input; the second is the triangulated structure of the analytic target cate-
gory; the third is an independent construction of a defect operator that does not rely on
zero data.
This paper delivers the entire content of the first layer and writes the second-layer task
in an accountable form. The formal construction of the first layer takes the multiplicative
monoid ring as its core object. Let A = Z[N+] be the monoid ring of N+, with [n] (n ∈N+)
as free Z-basis and multiplication extended Z-linearly by [m][n] = [mn]. Let X be the
free Abelian group with basis ep (p running over the set P of primes). Define the defect
differential ι : X →A as the Z-linear extension of ι(ep) = [p] −[1], and the augmentation
ε : A →Z as the Z-linear extension of ε([n]) = 1. The complex
0 →X →A →Z →0
satisfies ε ◦ι = 0, and ι is injective. Its zeroth homology H0 = ker ε/ im ι has {[c] −[1] :
c composite} as a free Z-basis, and its first homology vanishes. This conclusion uses
only the free Z-basis property of A and the surjectivity of ε, and does not involve the
multiplicative action of A; it is a structure at the pure Z-module level.
However, the entire number-theoretic content of A is encoded in its multiplication.
If the complex remains at the bare Z-linear level, then the multiplicative essence of the
Euler product map—the isomorphism of the multiplicative structure m−s · n−s = (mn)−s
of local factors 1 −p−s with [m][n] = [mn]—cannot be carried by the complex, and the
phrase “local-factor defect” lacks a formal counterpart. Therefore the first layer must
incorporate the multiplicative structure after the homology computation. Proposition
3.1 gives the Z-algebra isomorphism φ : A →Z[xp : p ∈P], φ([n]) = ∏︁xvp(n)
p
, which
identifies the multiplication of A with the monomial multiplication of the polynomial
ring. Lemma 3 gives the multiplicative identity of defect elements
([m] −[1])([n] −[1]) = ([mn] −[1]) −([m] −[1]) −([n] −[1]),
and Corollary 3.2 proves that the set of composite indices is closed under multiplication,
and that the product of composite defect elements belongs to the Z-submodule spanned
by composite defect elements. Proposition 3.3 gives the key comparison: let I = ker ε
be the augmentation ideal; then I is generated as an A-module by {[p] −[1] : p ∈P}; if
one upgrades the source side to a free A-module and takes the A-linear differential, then
the image is I, and H0 trivializes to zero; the Z-linear version has nonzero H0, whose
composite-index basis measures exactly the gap between A-module generation and Z-
module generation. This comparison directly answers why the differential is not taken to
be A-linear: the A-linear closure brings the entire augmentation ideal into the image, so
the complex no longer records any residual generation information; the Z-linear choice
preserves the generation gap and gives “generation defect” a formal carrier.
2


<!-- page 3 -->

After the multiplicative structure is incorporated, the formal counterpart of Euler
factors is given by the valuation shadow. Let Rform be the free Z-module with basis
Yn (n ∈N+) and multiplication YmYn = Ymn. For a nonnegative integer s, define the
Z-linear map ρs : A →Rform by ρs([n]) = Yns, with the convention Y 0
n = 1. Then ρs is a
Z-algebra homomorphism. Lemma 4 proves that ρ0 = ε, and that for each prime p,
ρs(ι(ep)) = Yps −1.
The latter is isomorphic, at the level of multiplicative monomials, to the negative defect
of the local Euler factor 1−p−s, with the sign difference explained by the orientation of ι.
This correspondence is at the level of formal definitions; it does not involve convergence
and does not involve a coefficient ring of complex numbers. ρs is defined on A and does
not descend to a map on H0.
The structural readings of H0 are borne by the index-type linear function λ. Define
Λform(n) = k when n = pk (k ≥1), and zero otherwise; define λ : ker ε →Z by
λ([n] −[1]) = Λform(n). Let Cpp = {pk : k ≥2}, let Crest be the set of indices in the
composite set other than nontrivial prime powers, and let K = ker λ ∩H0. Lemma 5
proves that H0 has the Z-module direct-sum decomposition
H0 = K ⊕
⎛
⎝⨁︂
pk∈Cpp
Z([pk] −[1])
⎞
⎠,
where K has {[c] −[1] : c ∈Crest} as a Z-basis.
This decomposition uses only the
zero/nonzero pattern of λ on the composite-index basis of H0, and does not depend on
the specific positive numerical values of Λform. Nontrivial prime-power indices give a free
direct summand, and composite indices that are not prime powers span the kernel of λ.
The primes p themselves are not in the basis of H0, because p1 has already been removed
when quotienting by im ι.
The above is the proved layer. Structural-layer readings provide only positive po-
sitional correspondences: on the formal side, Cpp is positionally adjacent, in the index
family, to the higher prime-power support in the von Mangoldt expansion of log ζ(s) on
the analytic side; the p1 quotiented out on the formal side corresponds positionally to
the local factor on the analytic side; the reading that algebraic defect and analytic fail-
ure inhabit the same index sector holds, but it does not constitute an analytic theorem
and does not establish a functorial connection. The reading rules require: formal-layer
conclusions may be read positively as positional correspondences, but algebraic conclu-
sions at the formal layer may not be inferred backward from analytic-side facts; ρs is not
injective and does not descend to a map on H0; λ is not A-linear; K is not a residue; the
direct-sum decomposition is at the Z-module level and may not be read as an A-module
decomposition.
The second-layer task is made precise in the open nodes. The formal prototype of
X• is explicitly specified as a Z-complex carrying an A-action and preserving the gener-
ation gap, rather than a bare Z-linear complex; the Euler product map is essentially a
multiplicative statement, and the bare Z-linear version does not carry the multiplicative
structure and hence has no route to analytification. The survival criterion—that the long
exact sequence becomes a theorem inside a triangulated category and that the connect-
ing homomorphism reproduces the zero side of the Weil explicit formula under specified
readings—is written in an accountable form: six items of data must be fixed before “re-
produce” is a proposition with a truth value: the test-function space, the meaning of the
3


<!-- page 4 -->

zero sum, the weights and support on the prime side, the domain of action of the con-
necting homomorphism, the order of truncation and limit, and signs and normalization.
Three literature candidate carriers—Deninger’s arithmetic program (Deninger, 1998),
Lichtenbaum’s Weil-´etale cohomology (Lichtenbaum, 2005), and Connes’s spectral real-
ization (Connes, 1999)—are displayed neutrally according to structural obstacles, without
choosing sides and without presupposing any candidate as the final answer. The survival
criterion of the second layer is not settled in this paper.
The finite-window machine-check protocol replaces floating-point singular value de-
composition by exact integer rank. Criterion one verifies εNιN = 0; criterion two verifies
that the exact integer rank of ιN equals π(N); criterion three verifies that the quotient
rank equals the composite count. It must be made explicit that when criterion two passes,
the quotient rank being equal to N −1 −π(N), hence equal to the composite count, is
a definitional identity, not a new mathematical theorem; criterion three verifies imple-
mentation consistency, not mathematical content. Criterion four is an optional formal
verification: it verifies only that the definitions of ρs and ι are executed according to the
protocol on finite samples, and that λ and the partition of the index set are compatible
within a finite window; criterion four does not verify analytic convergence, does not verify
functoriality, and does not settle the second-layer debt. Historical ledger records are not
embellished; new parameter points or new criterion results are registered in new tables.
Machine checks do not bear proof; the validity of proofs is borne independently by the
proofs in the full text.
The layer discipline of the whole paper is as follows: the proved layer, structural-layer
readings, and open nodes are three layers that do not upgrade one another. Statements in
the proved layer use only the free-basis property of the monoid ring, ring homomorphisms,
direct-sum decompositions, and Z-linear functions, and do not depend on analytic input,
on the machine-check ledger, or on the choice of candidate carrier.
Structural-layer
readings provide only positive positional correspondences between formal objects and
analytic objects, and do not constitute analytic theorems. Open nodes register only the
accountable form of tasks and candidate obstacles, and do not settle survival criteria.
This discipline guarantees that formal shadows are not read as analytic facts, and also
guarantees that the debts of the second and third layers are not settled in advance.
2
Formal Composition Layer: Construction, Homol-
ogy, and Generative Deficit
2.1
Setup and Complex Construction
Let P be the set of all primes, and let N+ be the multiplicative monoid of positive integers.
Let
A = Z[N+]
be the monoid ring of N+. By definition, as a Z-module, A has the set
{[n] : n ∈N+}
4


<!-- page 5 -->

as a free basis, and multiplication is given by the linear extension of
[m][n] = [mn],
with [1] the multiplicative identity. Here N+ is a multiplicative monoid rather than a
group; hence the precise position of A is that of a multiplicative monoid ring. The free
Z-module basis property of A is the defining premise for the homology computations
below.
Let X be the free abelian group with basis P. To avoid notational confusion between
basis elements on the X-side and basis elements [n] on the A-side, in this chapter we
denote the basis elements of X by ep, p ∈P. Thus
X =
⨁︂
p∈P
Zep.
Define the augmentation map
ε : A →Z
as the Z-linear extension satisfying
ε([n]) = 1,
n ∈N+.
Define the deficit differential
ι : X →A
as the Z-linear extension satisfying
ι(ep) = [p] −[1],
p ∈P.
Consider the complex C:
C1 = X,
C0 = A,
C−1 = Z,
and Cn = 0 for all other n; the two nonzero differentials are
d1 = ι : X →A,
d0 = ε : A →Z.
Written as a chain complex, this is
0 →X
ι−→A
ε−→Z →0,
where the left arrow is ι and the right arrow is ε. Here the complex has three objects in
degrees 1, 0, and −1, and only two nonzero differentials. Whenever the phrase “number
of terms” is involved, the number of objects and the number of differentials are to be
stated separately, so as to avoid counting ambiguity.
The layer boundary of this section is as follows: A, X, ι, ε, and the homology groups
obtained from them use only free Z-modules, bases, linear maps, and quotient groups,
and do not depend on any analytic input. Analytic shadows, Euler product convergence
boundaries, and zero-sum terms of explicit formulas are outside the scope of proof in this
formal layer.
5


<!-- page 6 -->

Formal chain complex and where the deficit lives
X (degree 1): free Abelian
group on primes p, basis
ep.
A (degree 0): monoid ring
Z[N+], basis [n].
Z (degree −1): target
of augmentation.
ι(ep) = [p] −[1]
ε([n]) = 1
H0 = ker ε/ im ι: basis carried by composite
indices [c] −[1].
Legend: blue = generators (prime side), green = ambient carrier ring, orange
= augmentation target, red = quotient where composite-index deficit survives.
Figure 1: Schematic of the three-term complex 0 →X
ι−→A ε−→Z →0 and the location of H0.
2.2
Lemma One: Complex Axioms and Injectivity
Lemma One. The above construction satisfies ε◦ι = 0, so C is a chain complex; moreover,
ι is injective.
Proof. First, verify d2 = 0. For any basis element ep ∈X,
ε(ι(ep)) = ε([p] −[1]) = ε([p]) −ε([1]) = 1 −1 = 0.
Since {ep : p ∈P} is a Z-basis of X, and ε ◦ι is Z-linear, the fact that ε ◦ι vanishes on
a basis implies ε ◦ι = 0. Therefore d0 ◦d1 = 0, and C satisfies the complex axiom.
Second, prove that ι is injective. Suppose a finite linear combination
∑︂
p∈P
bpep ∈X,
bp ∈Z,
satisfies
ι
(︄∑︂
p∈P
bpep
)︄
= 0.
By Z-linearity of ι,
0 =
∑︂
p∈P
bpι(ep) =
∑︂
p∈P
bp([p] −[1]) =
∑︂
p∈P
bp[p] −
(︄∑︂
p∈P
bp
)︄
[1].
In A, the set {[n] : n ∈N+} is a Z-basis; hence its subset
{[1]} ∪{[p] : p ∈P}
is linearly independent.
In particular, [1] and all [p] with p prime are distinct basis
elements. Comparing coefficients in the above equality under this basis, we obtain bp = 0
for every p ∈P. Since the linear combination is a finite sum, this shows that the kernel
is zero, so ι is injective. QED.
Applicable boundary: Lemma One uses only the fact that A has [n] as a free Z-basis,
together with ε([1]) = 1 and ε([p]) = 1. If A is replaced by a quotient module carrying
additional Z-linear relations, then the “comparison of basis coefficients” in the injectivity
proof no longer holds.
6


<!-- page 7 -->

2.3
Lemma Two: Homology Groups and the Dwelling of the
Deficit
Lemma Two. The homology groups of the complex C are:
H1 = ker ι = 0;
H0 = ker ε/ im ι ∼=
⨁︂
c∈C
Z([c] −[1]),
where C = {c ∈N+ : c ≥2 and c is not prime} is the set of composite numbers;
H−1 = Z/ im ε = 0;
H2 = 0;
and the homology groups in all other degrees are zero.
Proof. Proceed in steps.
Step one: characterize ker ε. Let
a =
∑︂
n∈N+
an[n] ∈A,
where only finitely many an are nonzero. By the definition of ε,
ε(a) =
∑︂
n∈N+
an.
Therefore
ker ε =
{︄∑︂
n∈N+
an[n] :
∑︂
n∈N+
an = 0
}︄
.
For any a ∈ker ε, the zero-sum condition gives
a1 = −
∑︂
n≥2
an.
Thus
a = a1[1] +
∑︂
n≥2
an[n] = −
(︄∑︂
n≥2
an
)︄
[1] +
∑︂
n≥2
an[n] =
∑︂
n≥2
an([n] −[1]).
This shows that the set
B = {[n] −[1] : n ≥2}
is a Z-linear generating set for ker ε.
Next, prove that B is linearly independent. Suppose a finite sum
∑︂
n≥2
bn([n] −[1]) = 0.
Expanding gives
∑︂
n≥2
bn[n] −
(︄∑︂
n≥2
bn
)︄
[1] = 0.
7


<!-- page 8 -->

Since {[n] : n ∈N+} is a Z-basis of A, comparing coefficients yields bn = 0 for all n.
Hence B is a Z-basis of ker ε, and ker ε is a free abelian group with basis B.
Step two: characterize im ι. By ι(ep) = [p] −[1] and Z-linearity,
im ι =
⨁︂
p∈P
Z([p] −[1]).
Write
BP = {[p] −[1] : p ∈P}.
Clearly BP is a subset of B.
Step three: compute the quotient group ker ε/ im ι. Since B is a Z-basis of ker ε, and
BP is a subset of B, the subgroup generated by BP in ker ε,
im ι = spanZ(BP),
is a direct summand of ker ε.
The reason is as follows: in a free abelian group, the
subgroup generated by any subset of a basis is a direct summand; the remaining basis
elements generate a complementary subgroup. Therefore the quotient group
ker ε/ im ι
has the difference set
B \ BP = {[n] −[1] : n ≥2 and n is not prime}
as a Z-basis. But n ≥2 and n not prime is precisely the condition of being composite;
hence
H0 = ker ε/ im ι ∼=
⨁︂
c∈C
Z([c] −[1]).
This quotient group is a free abelian group, and no additional relations arise in the
quotient process; this is directly guaranteed by “the subgroup generated by a basis subset
is a direct summand, and the quotient takes the complementary basis.”
Step four: the remaining homology groups. By Lemma One, ι is injective; hence
H1 = ker ι/ im d2 = ker ι/0 = 0.
The augmentation map ε is surjective: for any k ∈Z, ε(k[1]) = k. Therefore
H−1 = ker d−1/ im d0 = Z/ im ε = 0.
Also C2 = 0, so d2 = 0, and thus
H2 = ker d2/ im d3 = 0.
In all other degrees the objects and differentials are zero, so the homology groups are
zero. QED.
Boundary note: The free basis indices of H0 are the composite set C, and 1 does not
belong to C. This is because the basis B of ker ε starts from n ≥2, and after deleting
prime indices from B, what remains is precisely the non-prime indices with n ≥2. If
1 were mistakenly included in the composite set, the description of the quotient basis
indices would fail.
8


<!-- page 9 -->

2.4
Design Choice: Difference Between Z-Linear Differentials
and A-Linear Closure
This section explains that taking ι to be Z-linear rather than A-linear is a meaningful
structural choice.
First, write clearly the comparable A-linear version: if the source
side X is not upgraded to an A-module, then “ι is A-linear” is itself undefined. The
meaningful object of comparison is obtained by replacing the source side with the free
A-module
XA = A(P),
whose basis is denoted by fp, p ∈P, and defining an A-linear map
ιA : XA →A,
ιA(fp) = [p] −[1].
Proposition 2.4.1. Let I = ker ε be the augmentation ideal. Then I, as an A-module,
is generated by the set
{[p] −[1] : p ∈P}.
Equivalently, A · im ι = I.
Proof. Since I, as a Z-module, has B = {[n] −[1] : n ≥2} as a basis, it suffices to
prove that every [n] −[1] with n ≥2 belongs to the A-submodule
M = A · {[p] −[1] : p ∈P}.
Induct on the number of prime factors of n counted with multiplicity. If n = p is prime,
then [p] −[1] is a generator of M, and the conclusion holds. If n is composite, write
n = ab with 1 < a, b < n. By multiplication in A, [a][b] = [ab] = [n], and we have the
identity
[n] −[1] = [a][b] −[1] = [a]([b] −[1]) + ([a] −[1]).
By the induction hypothesis, [a]−[1] ∈M and [b]−[1] ∈M. Since M is an A-submodule,
[a]([b] −[1]) ∈M, and therefore [n] −[1] ∈M. The induction is complete. Thus B ⊂M,
so I ⊂M; the reverse inclusion follows directly from [p] −[1] ∈I and the fact that I is
an ideal. Hence M = I. QED.
By Proposition 2.4.1, the image of the A-linear version is
im ιA = I = ker ε,
so the first-order zero-th homology of the A-linear version is
HA
0 = ker ε/ im ιA = I/I = 0.
In contrast, the Z-linear version adopted in this chapter has only
im ι =
⨁︂
p∈P
Z([p] −[1]),
which is generally strictly smaller than I. For example, [4] −[1] ∈I, but if
[4] −[1] =
∑︂
p∈P
bp([p] −[1])
were a finite sum, then after expanding the right-hand side the coefficient of the basis
element [4] would not appear (because 4 is not prime), whereas the coefficient of [4] on
9


<!-- page 10 -->

the left-hand side is 1, contradicting the uniqueness of the free basis representation in A.
Therefore [4] −[1] /∈im ι. Hence
HZ
0 = I/ im ι
is nonzero, and by Lemma Two it has precisely the composite indices as its basis carrier.
This shows that the A-linear closure incorporates the entire augmentation ideal gen-
erated by prime deficits into the image, causing H0 to become trivial; the Z-linear version
preserves the gap between “A-module generation” and “Z-module generation,” and this
gap is precisely what this chapter calls the generative deficit. In other words, HZ
0 mea-
sures not the prime local factors themselves, but the remaining generative part carried
by all composite indices that is not spanned by the Z-linear prime deficits. This compar-
ison uses only the multiplication and free basis properties of A, does not invoke analytic
objects, and does not presuppose any analytic functor.
Applicable boundary: Proposition 2.4.1 depends on the multiplicative structure [a][b] =
[ab] of A and on the fact that the augmentation ε is a ring homomorphism. If A is re-
garded only as a free Z-module without multiplication, then the A-linear version cannot
be defined, and the comparison between the Z-linear version and the A-linear version
loses meaning.
2.5
Key Algorithmic Description for Finite-Window Verifica-
tion
The formal-layer proof does not depend on numerical computation; finite-window verifi-
cation is used only to check whether the implementation is consistent with the structural
assertions of Lemma Two. Given a truncation bound N ≥1, take
AN =
⨁︂
1≤n≤N
Z[n],
XN =
⨁︂
p∈PN
Zep,
PN = {p ∈P : p ≤N}.
Define εN : AN →Z as the Z-linear extension of εN([n]) = 1; define ιN : XN →AN as
the Z-linear extension of ιN(ep) = [p] −[1]. With [1], [2], . . . , [N] as the coordinate order
of AN, the p-th column of ιN has +1 in row p, −1 in row 1, and 0 elsewhere; εN is the
all-ones row vector.
The key computational flow is as follows.
First, verify d2 = 0: compute the integer matrix product εNιN and check that all its
entries are zero. By Lemma One, this should hold for every N.
Second, verify injectivity: compute the integer rank r of ιN. Column linear inde-
pendence can be verified directly: if ∑︁
p∈PN bp colp = 0, then row p gives bp = 0, so
r = |PN| = π(N). Actual computation should use integer Gaussian elimination or Smith
normal form, and should not use floating-point singular value decomposition, so as to
avoid tolerance risks for large N.
Third, verify the quotient structure: εN is a nonzero linear functional and is surjective
onto Z, so dim ker εN = N −1. The quotient rank is
(N −1) −r = N −1 −π(N).
10


<!-- page 11 -->

On the other hand, there are N −1 integers between 2 and N, among which π(N) are
prime, so the composite count is
N −1 −π(N).
Therefore the equality between the quotient rank and the composite count in the finite
window is the projection of the defining identity “composite = the remaining indices
after deleting primes from 2 to N,” rather than a new mathematical theorem.
This
verification only checks the consistency of the matrix implementation with the quotient
step of Lemma Two; the proof of Lemma Two is independently borne by 2.3.
Boundary note: AN in the finite window is a truncated Z-submodule of A, not an ideal
or quotient ring of A; this verification does not claim to cover all homology information
of the infinite complex, nor does it replace any proof step.
2.6
Proof Status, Applicable Conditions, and Limitations
This section distinguishes three types of content: strict proofs, structural comparisons,
and finite-window calibration.
The strict proof part includes: ε ◦ι = 0 and injectivity of ι in Lemma One; the basis
characterization of ker ε, the direct summand characterization of im ι, the composite-
index basis of H0, H1 = 0, H−1 = 0, and H2 = 0 in Lemma Two; the generation of
the augmentation ideal by prime deficits as an A-module in Proposition 2.4.1; and the
comparison conclusion that the A-linear version has HA
0 = 0 while the Z-linear version
has HZ
0̸ = 0. These conclusions depend only on A having [n] as a free Z-basis, on ε being
a ring augmentation, and on ι being a Z-linear deficit map.
The indispensable conditions are as follows. First, that A as a Z-module has {[n] : n ∈
N+} as a basis is a defining premise; if additional Z-linear relations are introduced, the
basis B of ker ε and the free basis description of the quotient group both fail. Second, ε
must be surjective onto Z; in this chapter this is guaranteed by ε([1]) = 1, hence H−1 = 0.
Third, ι must be Z-linear rather than A-linear; if the source side is upgraded to a free
A-module and an A-linear differential is taken, then the image is the augmentation ideal
I, and H0 becomes trivial. Fourth, the composite set is defined by c ≥2 and c not prime;
1 is not in it, otherwise the index description of the H0 basis would fail. Fifth, all linear
combinations are understood as finitely supported; P is an infinite set, but elements of
X are finite Z-linear combinations.
Weakenable and non-weakenable conditions must be separated. The specific value
ε([n]) = 1 may be replaced by any ring augmentation satisfying ε([1]) = 1 and ε([p]) = 1,
as long as ε remains surjective; but “A has [n] as a free Z-basis” cannot be weakened to a
general module, otherwise the freeness of the quotient loses its basis. In “ι(ep) = [p]−[1],”
the coefficient −1 of [1] is fixed by the deficit definition; if it is changed to another unit
deficit, the composite-index basis of H0 must be recomputed.
The limitations are as follows. The composite-index basis of H0 is a purely algebraic
conclusion and does not constitute a theorem about the analytic failure of the Euler
product; analytic shadows, valuation maps, and functorial connections do not belong to
this formal layer. The Z-linear choice is not a natural map in the A-module category;
its value lies precisely in preserving the generative gap, rather than pursuing A-linear
naturality. The quotient-rank equality in the finite window is an implementation check
of a defining identity and cannot be upgraded in reverse to a theorem for the infinite
11


<!-- page 12 -->

complex; the proof of the infinite case is borne by 2.3. Finally, the basis elements ep
on the X-side and the basis elements [n] on the A-side must always be distinguished
according to the free groups to which they belong; if the two are conflated under the
same symbol in writing, ambiguity arises in both the injectivity proof and the direct
summand description of the image.
3
Multiplicative Structure, Valuation Shadows, and
Generative Deficit
3.1
Problem Framework and Chapter Boundary
The complex from Chapter 2,
0 →X →A →Z →0,
is self-consistent at the Z-module level: A has {[n] : n ∈N+} as a free Z-basis, ι(ep) =
[p] −[1], ε([n]) = 1, and all conclusions of Lemma One and Lemma Two depend only on
these Z-linear data. However, this complex has not yet used the multiplicative structure
of A, and therefore leaves three interrelated formal gaps.
The first gap is the formal identity of Euler factors. ι(ep) = [p]−[1] is called “the deficit
of the local factor relative to the identity element,” but the complex itself gives no map
making [p] −[1] correspond to 1 −p−s. The second gap is the multiplicative information
carried by the composite basis of H0. The composite set is closed under multiplication,
and ([m] −[1])([n] −[1]) can be expanded as ([mn] −[1]) −([m] −[1]) −([n] −[1]). This
identity never appears in Chapter 2, yet it is precisely the most direct formal shadow
of the “Euler product” at the algebraic layer. The third gap is the deliberate nature of
the Z-linear choice. If ι is upgraded to an A-linear map, the image will cover the entire
augmentation ideal and H0 will become trivial; Chapter 2 does not state this contrast
directly, and therefore the term “generative deficit” lacks a formal definition.
The task of this chapter is to close the above three gaps using the multiplicative struc-
ture of A without introducing any analytic input. All conclusions are labeled in three
classes: strict proof (using only the free basis property of the monoid ring, ring homo-
morphisms, and direct sum decompositions), formal definition (such as the valuation
map ρs, whose algebraic legitimacy can be proved but whose analytic convergence is not
claimed), and structural-layer reading (the positional correspondence between formal
conclusions and the Euler product, stated only in the positive direction, with reverse
inference from analytic facts to algebraic conclusions forbidden). This chapter does not
define any “analytification” operation; whenever content of the second layer is involved,
it is marked only as a debt coordinate, without any construction claim.
3.2
Multiplicative Identification of the Monoid Ring
First fix the multiplicative structure of A. A = Z[N+] is the monoid ring of the mul-
tiplicative monoid N+. As a ring, A is determined by the following data: addition is
12


<!-- page 13 -->

termwise addition of formal sums; multiplication is the linear extension of [m][n] = [mn];
[1] is the multiplicative identity. The Z-module basis of A is {[n] : n ∈N+}, and this free
basis property is the defining premise for all homology computations in Chapter 2 and
continues to be used in this chapter as a non-weakenable condition.
Proposition 3.1 (Polynomial ring identification).
There exists a unique Z-
algebra isomorphism
φ : A →Z[xp : p ∈P]
satisfying
φ([n]) =
∏︂
p∈P
xvp(n)
p
,
where vp(n) is the p-adic valuation of n, and the product contains only finitely many
nonzero factors.
Proof. First define the values of φ on the basis. For each n ∈N+, by the fundamental
theorem of arithmetic, n has the unique prime factorization
n =
∏︂
p∈P
pvp(n),
where vp(n) ∈Z≥0, and only finitely many p satisfy vp(n) > 0. Set
φ([n]) =
∏︂
p∈P
xvp(n)
p
.
Since the monomials xvp
p
in Z[xp : p ∈P] with different exponent vectors (vp) are Z-
linearly independent, {φ([n]) : n ∈N+} is a Z-linearly independent set in Z[xp]. Extend
φ Z-linearly to A: if a = ∑︁
n an[n] is a finite sum, set φ(a) = ∑︁
n anφ([n]).
Linear
independence guarantees that φ is a Z-module injection.
Next check multiplication. For m, n ∈N+,
φ([m][n]) = φ([mn]) =
∏︂
p
xvp(mn)
p
=
∏︂
p
xvp(m)+vp(n)
p
=
(︄∏︂
p
xvp(m)
p
)︄(︄∏︂
p
xvp(n)
p
)︄
= φ([m])φ([n]).
Hence φ is a Z-algebra homomorphism.
Finally check surjectivity.
As a Z-algebra, Z[xp] is generated by {xp : p ∈P};
and xp = φ([p]), so every generator lies in the image of φ.
Since φ is a Z-algebra
homomorphism, its image contains the entire subalgebra generated by {xp}, namely Z[xp]
itself. Thus φ is surjective. Injectivity has been proved, so φ is a Z-algebra isomorphism.
Uniqueness is uniquely determined by the values of φ on the Z-module basis {[n]}. QED.
Boundary note. Proposition 3.1 depends on the multiplication of N+ being a free
commutative monoid: every n has a unique prime factorization. If N+ is replaced by a
monoid carrying nontrivial relations, then φ is generally not injective. The proposition
does not claim that A is an “integral group ring”; N+ is not a group, and the precise
position of A is that of a multiplicative monoid ring.
A direct corollary of Proposition 3.1 is that the multiplicative information of A is com-
pletely encoded in the monomial structure of the polynomial ring under φ. The complex
in Chapter 2 used only the Z-module basis of A, not the monomial multiplication revealed
by φ; the task of the following sections of this chapter is to connect this multiplicative
structure to the complex.
13


<!-- page 14 -->

3.3
Multiplicative Identities and Formal Characterization of Gen-
erative Deficit
Lemma Three (Multiplicative identity). For any m, n ∈N+,
([m] −[1])([n] −[1]) = ([mn] −[1]) −([m] −[1]) −([n] −[1]).
Proof. Expand directly:
([m] −[1])([n] −[1]) = [m][n] −[m][1] −[1][n] + [1][1]
= [mn] −[m] −[n] + [1] = ([mn] −[1]) −([m] −[1]) −([n] −[1]).
The last step rewrites [mn] −[m] −[n] + [1] as ([mn] −[1]) −([m] −[1]) −([n] −[1]); this
is an identity rearrangement of the coefficient of [1]: the coefficient of [1] on the left is 1,
and on the right it is −1 −(−1) −(−1) = 1. QED.
Lemma Three is only a direct expansion of multiplication in the ring and does not
depend on the special nature of N+; it holds for any two “deficit elements” [m] −[1]
and [n] −[1] in A. Its significance lies in expressing the product ([m] −[1])([n] −[1]) as
an integer-coefficient linear combination of three deficit elements, thereby showing the
closure behavior of the set of deficit elements under multiplication.
Corollary 3.2. If m, n are both composite, then mn is also composite, and ([m] −
[1])([n] −[1]) belongs to the Z-submodule generated by {[c] −[1] : c composite}.
Proof. The composite set is closed under multiplication: if m ≥2, n ≥2, and both
are non-prime, then mn ≥4; if mn were prime, then m = 1 or n = 1, a contradiction. By
Lemma Three, the product is an integer-coefficient combination of [mn] −[1], [m] −[1],
and [n]−[1]; all three are deficit elements with composite indices (mn is also composite).
QED.
Corollary 3.2 shows that the composite-index basis of H0 is not an arbitrary Z-module
basis: it carries a partial multiplicative structure induced by the multiplication of A. But
caution is required here: the right-hand side of Lemma Three contains three terms, not
a closed multiplication such as “([m] −[1])([n] −[1]) = [mn] −[1]”; the product of basis
elements [c]−[1] in the quotient group H0 needs to be computed separately. This chapter
does not claim that H0 itself is a ring; it claims only that the composite index set is
closed under multiplication and that products of deficit elements can be expressed as
linear combinations of deficit elements.
Formal definition of generative deficit. Chapter 2 has established that
H0 = ker ε/ im ι
has {[c] −[1] : c composite} as a Z-basis. This quotient group is not an A-submodule
of ker ε: the multiplication action of A generally maps elements of im ι outside im ι.
For example, [2]([3] −[1]) = [6] −[2], and [6] −[2] = ([6] −[1]) −([2] −[1]); the two
terms on the right belong respectively to the composite deficit and the prime deficit, so
[6] −[2] /∈im ι (its composite component is nonzero). Therefore H0 is not an A-module,
but a Z-subquotient of the A-module ker ε.
Proposition 3.3 (Trivialization of A-linear closure and the Z-linear gap).
Let I = ker ε be the augmentation ideal.
(i) I, as an A-module, is generated by {[p] −[1] : p ∈P}.
(ii) If the source side is replaced by the free A-module XA = A(P) and one takes the
A-linear map ιA(fp) = [p] −[1], then im ιA = I and HA
0 = I/I = 0.
14


<!-- page 15 -->

(iii) In the Z-linear version, HZ
0 = I/ im ι is nonzero, and its composite-index basis
measures precisely the gap between “A-module generation” and “Z-module generation.”
Proof. (i) Let M = A · {[p] −[1] : p ∈P}. Clearly M ⊂I. For the reverse inclusion:
I, as a Z-module, has {[n] −[1] : n ≥2} as a basis, so it suffices to prove that every
[n] −[1] ∈M. Induct on the number of prime factors of n. When n = p, [n] −[1] is a
generator of M. When n is composite, write n = ab with 1 < a, b < n; by Lemma Three,
[n] −[1] = ([a] −[1])([b] −[1]) + ([a] −[1]) + ([b] −[1]).
By the induction hypothesis, [a]−[1], [b]−[1] ∈M; since M is closed under A-multiplication,
([a] −[1])([b] −[1]) ∈M; hence [n] −[1] ∈M. The induction is complete.
(ii) By (i), the image of ιA as an A-submodule equals I. Thus HA
0 = ker ε/ im ιA =
I/I = 0.
(iii) The image of the Z-linear version is im ι = ⨁︁
p Z([p]−[1]), which is a Z-submodule
of I but not an A-submodule (for example, [2]([3] −[1]) /∈im ι). The quotient I/ im ι
is nonzero, and by Lemma Two it is represented by the composite-index basis. This
quotient measures not the prime deficits themselves, but the part of the augmentation
ideal that the prime deficits fail to cover under Z-linear spanning. QED.
Proposition 3.3 answers directly “why ι is not taken to be A-linear”: the A-linear
version incorporates the entire augmentation ideal into the image, trivializing H0, and
the complex no longer records any remaining generative information; the Z-linear version
preserves the gap between A-generation and Z-generation, and this gap is precisely what
this chapter calls the generative deficit. This choice is not an oversight, but a deliberate
formal feature of the construction.
Boundary note. Proposition 3.3 does not claim that HZ
0 has a natural A-module
structure; on the contrary, the nonzero nature of HZ
0 is itself a measure of the absence
of A-module structure. If “generative deficit” were redefined as some Ext group of A-
modules, an additional homological algebra framework would be required; this chapter
uses the term only at the Z-module level and does not presuppose a finer structure.
3.4
Valuation Shadow Map
This section defines a map ρs from A to a purely formal series ring, so that the deficit
element [p]−[1] from Chapter 2 obtains a strict correspondence with 1−p−s at the formal
layer.
The key constraint is that ρs cannot depend on any convergence assumption;
otherwise analytic input would be introduced into the already-proved layer.
Let Rform be the free Z-module with basis the monomial symbols Yn (n ∈N+), en-
dowed with multiplication YmYn = Ymn; equivalently, Rform ∼= Z[yp : p ∈P] via the φ of
Proposition 3.1, sending xp to yp. Rform carries no topology or convergence structure.
Definition 3.4 (Valuation shadow). For each s ∈Z≥0, define a Z-linear map
ρs : A →Rform
on the basis by
ρs([n]) = Y s
n ,
where Y s
n is understood in the multiplication of Rform as Yns (with the convention Y 0
n = 1
when s = 0). Since {[n]} is a Z-basis of A, ρs is uniquely determined by its values on the
basis and extended Z-linearly.
15


<!-- page 16 -->

Here s takes only nonnegative integers, so that ρs is a purely algebraic ring homo-
morphism rather than an analytic valuation; ρs([m][n]) = ρs([mn]) = Y(mn)s = Ymsns =
YmsYns = ρs([m])ρs([n]), so ρs is a Z-algebra homomorphism.
If s were extended to
complex numbers, Y s
n would no longer be an element of Rform; one would need a for-
mal Dirichlet series ring and involve convergence. This chapter deliberately does not
take that extension, in order to avoid introducing analytic assumptions into the already-
proved layer.
Lemma Four (Two strict properties of the valuation shadow).
(i) ρ0 = ε◦ιZ, where ιZ : Z ↪→A, ιZ(1) = [1]; more directly, ρ0([n]) = 1, so ρ0 coincides
with the augmentation ε on A.
(ii) For every prime p,
ρs(ι(ep)) = ρs([p] −[1]) = Y s
p −1.
Proof. (i) ρ0([n]) = Y 0
n = 1 = ε([n]). Since both are Z-linear and {[n]} is a Z-basis
of A, ρ0 = ε.
(ii) By ι(ep) = [p] −[1] and the Z-linearity of ρs,
ρs(ι(ep)) = ρs([p]) −ρs([1]) = Y s
p −1.
QED.
Lemma Four (ii) gives Y s
p −1, not p−s −1. The formal correspondence is: Y s
p plays
the monomial role of p−s in Rform, but the multiplication in Rform is YmYn = Ymn, while
in Dirichlet series m−s ·n−s = (mn)−s; the multiplicative structures agree. The difference
lies only in the coefficient ring: the coefficients of Rform are Z, those of Dirichlet series
are C, and p−s is a number in C while Y s
p is a formal symbol. To interpret Y s
p strictly
as p−s, one would need to embed Rform into a formal Dirichlet series ring and declare a
“formal” rather than “convergent” correspondence; this chapter does not carry out this
step, and records only that ρs(ι(ep)) = Y s
p −1 is isomorphic in multiplicative structure
to −(1 −p−s), with the sign difference explained by the orientation of ι ([p] −[1] rather
than [1] −[p]). This is a correspondence at the level of formal definitions, not an
analytic theorem.
Boundary note. ρs is not injective: ρs([n]) = Yns, and different n can give the same
ns only when n is the same (for s ≥1, n ↦→ns is injective), but the kernel of ρs may still
be nonzero, because ρs records only the s-th power of n, not the additive structure of n.
More importantly, ρs does not allow reverse inference: from the formal shape of ρs(ι(ep))
one cannot infer any analytic conclusion about ζ(s), because Rform is not endowed with
a convergence topology, and Y s
p is not a complex number.
3.5
von Mangoldt-Type Linear Functional and Direct Sum De-
composition
This section downgrades the “prime-power tail” from rhetoric to a provable direct sum
decomposition. The key object is a Z-linear functional λ on the composite-index basis
of H0; its construction must be completely formalized and must not invoke any analytic
input.
Definition 3.5 (von Mangoldt-type linear functional). Let Λform : N+ →Z≥0
be
Λform(n) = k,
if n = pk (p prime, k ≥1);
Λform(n) = 0,
otherwise.
16


<!-- page 17 -->

This is a purely formal version of the von Mangoldt function Λ(n) = log p (for n = pk),
replacing “log p” by the exponent k. Define a Z-linear map
λ : ker ε →Z
on the basis {[n] −[1] : n ≥2} by
λ([n] −[1]) = Λform(n).
Since {[n] −[1]} is a Z-basis of ker ε, λ is uniquely determined by its values on the basis.
λ is not A-linear; this chapter uses it only as a Z-linear functional.
Lemma Five (Direct sum decomposition). Let
Ppow = {pk : p ∈P, k ≥2}
be the set of “nontrivial prime powers” (that is, prime powers whose exponent is at least
2; p1 = p is prime and does not belong to the composite set). Let
K = ker λ ∩H0.
Then H0 has the Z-module direct sum decomposition
H0 = K ⊕
⎛
⎝⨁︂
n∈Ppow
Z([n] −[1])
⎞
⎠.
Proof. First clarify the basis of H0. By Lemma Two, H0 has
BC = {[c] −[1] : c ∈C}
as a Z-basis, where C is the composite set. The composite set C can be partitioned into
two disjoint subsets:
Cpp = {pk : p prime, k ≥2},
Crest = C \ Cpp.
For c ∈C, λ([c] −[1]) = Λform(c). By definition, Λform(c)̸ = 0 if and only if c ∈Cpp.
Therefore
λ([c] −[1]) =
{︄
k,
if c = pk ∈Cpp,
0,
if c ∈Crest.
Since λ diagonalizes on the basis BC (each basis element maps to an integer, either zero
or nonzero), the subgroup generated by the basis elements in BC satisfying λ = 0 is
exactly
K = spanZ{[c] −[1] : c ∈Crest},
and the subgroup generated by the basis elements in BC with λ̸ = 0 is exactly
⨁︂
n∈Ppow
Z([n] −[1]).
Since BC is a Z-basis of H0, partitioning the basis according to whether λ is zero or
nonzero directly gives the direct sum decomposition
H0 = spanZ(BC ∩ker λ) ⊕spanZ(BC \ ker λ) = K ⊕
⎛
⎝⨁︂
n∈Ppow
Z([n] −[1])
⎞
⎠.
17


<!-- page 18 -->

The intersection of K and the second summand is zero, because they are subgroups
generated by disjoint subsets of BC. QED.
The decomposition in Lemma Five is a direct consequence of the partition of
the index set and does not depend on any analytic fact. It makes the “prime-power
tail” precise as follows: the nontrivial prime-power indices {pk : k ≥2} give a free
direct summand in the basis of H0, while the remaining composite indices (such as
6, 10, 12, 14, 15, 18, 20, . . . ) generate the kernel K of λ. Note that p1 = p is not in C,
so primes themselves do not contribute to the basis of H0; the “prime-power” part in H0
starts only from p2.
Boundary note.
The kernel K of λ is not an A-submodule of H0, nor an A-
submodule of ker ε; the direct sum decomposition is only at the Z-module level. Λform
replaces log p by k, in order to keep the value range in Z and avoid introducing ana-
lytic logarithms; if the value range were changed to the real numbers and Λ(n) = log p
were taken, the decomposition would still hold formally, but a real structure would be
introduced into the already-proved layer, which this chapter does not adopt. The decom-
position does not claim that the composites in K “have no Euler factor contribution”;
on the contrary, the fact that elements of K vanish under λ only says that their von
Mangoldt-type reading is zero, not that they do not appear in the Euler product.
3.6
Alignment and Reading Discipline at the Formal Layer
The formal conclusions of this chapter can be summarized according to “formal object—
formal counterpart—layer label,” but only in the positive direction.
First, the multiplicative identification (Proposition 3.1) fixes A ∼= Z[xp : p ∈P].
Under this identification, the complex of Chapter 2 can be regarded as an algebraic
version of a Z-linear complex over the polynomial ring; this chapter does not claim that
this complex is already a DG algebra or a multiplicative complex, but only that the
multiplicative structure of A has now been explicitly connected, and both Proposition
3.3 and Lemma Three use it.
Second, the formal counterpart of the Euler factor is given by Lemma Four: ρs(ι(ep)) =
Y s
p −1. This is isomorphic to 1−p−s at the level of multiplicative monomials, with the sign
difference explained by the orientation of ι. This correspondence is a formal definition,
not an analytic identity; there is no concept of convergence in Rform, and ρs is not injective.
Third, the generative deficit is characterized by Proposition 3.3: the Z-linear version
has nonzero H0, and its nonvanishing measures precisely the gap between A-generation
and Z-generation; the A-linear version has H0 = 0, and the gap disappears. This contrast
is the formal reason “why ι is not taken to be A-linear,” and it does not depend on any
analytic object.
Fourth, Lemma Five partitions the composite-index basis of H0 into a direct sum
according to whether λ = Λform is zero or nonzero. The nontrivial prime powers {pk :
k ≥2} give a free direct summand, and the remaining composites generate K. This is a
strict formal substitute for the “prime-power tail”; it does not claim that the composites
in K “have no contribution” analytically, but only that their λ-reading is zero.
Reading discipline. ρs is not injective, and λ is not A-linear; conclusions at the
formal layer can only be used in the positive direction. From ρs(ι(ep)) = Y s
p −1 one cannot
infer any proposition about the convergence boundary of ζ(s); from λ([c]−[1]) = Λform(c)
one cannot infer the analytic Euler-factor behavior of the composite c. Any statement
18


<!-- page 19 -->

involving analytic failure, Euler product convergence boundaries, or zero-sum terms of
explicit formulas belongs to structural-layer readings or open nodes, and this chapter
does not upgrade it to a proved conclusion.
3.7
Distinction Between Strict Proofs, Formal Definitions, and
Outstanding Debts
The conclusions of this chapter are divided into three classes according to epistemic
status.
Strict proofs: Proposition 3.1 (A ∼= Z[xp]); Lemma Three (multiplicative identity);
Corollary 3.2 (the composite index set is closed under multiplication); Proposition 3.3
(trivialization of A-linear closure and the Z-linear gap); Lemma Four (two properties of
ρs); Lemma Five (direct sum decomposition of H0 according to Λform). These conclusions
use only the free Z-basis property of A, ring homomorphisms, direct sum decompositions,
and the values of Z-linear functionals on a basis, and do not depend on any analytic input
or convergence assumption.
Formal definitions: ρs : A →Rform and λ : ker ε →Z. Their algebraic legitimacy
has been proved, but ρs is not injective and λ is not A-linear; both can be used only for
positive formal statements, not for reverse inference.
Outstanding debts: This chapter does not construct any “analytification” object.
Embedding Rform into a formal Dirichlet series ring and interpreting Y s
p as p−s requires an
additional coefficient ring extension and a formal convergence framework, which belongs
to the second layer; aligning the nonvanishing of H0 with the failure of the Euler product
outside Re s > 1 belongs to structural-layer readings, and this chapter does not claim
a functorial connection; interpreting the kernel K of λ as an algebraic counterpart of
“residue” or “zero-sum terms” belongs to an open node, and this chapter makes no
construction.
The coordinates of these debts have been marked item by item in the
above sections, and this chapter does not settle them in advance.
Indispensable conditions. That A has {[n]} as a free Z-basis is a defining premise;
the free commutativity of multiplication in N+ (the fundamental theorem of arithmetic)
is a necessary condition for the injectivity of Proposition 3.1; the composite set is defined
by c ≥2 and c not prime, and p1 = p is not in the composite set, otherwise the par-
tition in Lemma Five would include primes in the basis of H0; the index s of ρs taking
nonnegative integers is the key constraint for avoiding analytic convergence assumptions,
and if extended to complex s, then Rform would no longer be a purely formal object; the
value range of λ is taken to be Z rather than R in order to preserve the purely algebraic
nature of the already-proved layer. Weakenable conditions: the specific value ε([n]) = 1
may be replaced by any ring augmentation satisfying ε([1]) = 1 and ε([p]) = 1, as long
as ε remains surjective; the definition of Y s
n in ρs may be replaced by any one-parameter
family satisfying Y s
mY s
n = Y s
mn, as long as the multiplicative homomorphism property is
preserved. Non-weakenable conditions: the free basis property of A, the free commu-
tativity of multiplication in N+, and the Z-linear (rather than A-linear) choice of ι—if
A-linear were taken, H0 would become trivial and the generative deficit would lose its
formal carrier.
Limitations and risks. First, the “gap” in Proposition 3.3(iii) is the nonvanishing
of the Z-module quotient I/ im ι, not any homological invariant or Ext group; calling it
“generative deficit” is a formal naming and does not presuppose that it is identical with a
19


<!-- page 20 -->

deeper homological algebra object. Second, the direct sum decomposition in Lemma Five
depends on λ diagonalizing on the basis of H0; if the basis of H0 or the definition of λ
is changed, the complementary space of the decomposition will change, but its existence
does not depend on the choice of basis. Third, the formal correspondence of ρs is one-
way: the isomorphism of Y s
p −1 with −(1 −p−s) at the level of multiplicative monomials
does not exclude the possibility that the analytic layer has additional structure (such
as additive relations over the coefficient ring C) that makes the correspondence fail in
a stronger sense. Fourth, this chapter does not claim that the composite-index basis
of H0 “is” the algebraic deficit of the Euler product; it only gives, without introducing
analytic input, a provable Z-module object that uses the multiplicative structure of A.
Its alignment with analytic deficits belongs to structural-layer readings, and its strict
functorial connection remains a debt of the second layer.
4
Structural-Layer Readings: Formal Shadows, Di-
rect Sum Decomposition, and Debt Coordinates
4.1
Responsibilities and Boundaries of This Chapter
Chapter 2 established at the purely algebraic level the complex 0 →X →A →Z →0,
and proved that H0 has {[c] −[1] : c ∈C} as a free Z-module basis and that H1 = 0.
Chapter 3 further connected the multiplicative structure of A: Proposition 3.1 gives
A ∼= Z[xp : p ∈P]; Lemma Three gives the multiplicative identity for deficit elements;
Proposition 3.3 proves that A-linear closure trivializes H0 while the Z-linear version
preserves the generative gap; Lemma Four gives two formal properties of the valuation
shadow ρs; Lemma Five gives the Z-module direct sum decomposition of H0 according
to the zero/nonzero pattern of λ. The responsibility of this chapter is to convert these
proved formal conclusions into structural-layer readings and to mark the debt coordinates
that still belong to the second layer and open nodes.
This chapter does not reprove the formal theorems of Chapter 3. Whenever Proposi-
tion 3.1, Lemma Three, Proposition 3.3, Lemma Four, or Lemma Five is cited, the proof
in Chapter 3 is taken as the basis of the already-proved layer. The new statements in
this chapter are divided into two classes: one consists of reading-oriented formulations of
formal conclusions, whose truth depends only on the proved formal conclusions and the
partition of index sets; the other consists of structural-layer readings, namely positional
correspondences between formal objects and analytic objects, stated only in the positive
direction, not constituting analytic theorems and not establishing functorial connections.
This chapter has three boundaries. First, ρs is defined on A and does not descend to
a map on H0; the direct sum decomposition of H0 is given by the zero/nonzero pattern
of λ, not by ρs. Second, the weight Λform(c) of λ takes the value k when c = pk and 0
for the remaining composites; it is an index-type weight, and does not claim to equal the
analytic von Mangoldt weight log p, nor to equal the coefficients of the formal logarithm of
a general Euler product. The direct sum decomposition depends only on the zero/nonzero
pattern of Λform, not on the specific value of k. Third, the von Mangoldt expansion of
log ζ(s) on the analytic side converges for Re s > 1, and its support is the set of all prime
20


<!-- page 21 -->

powers (including p1); the nonzero support of λ on the formal side is the set of nontrivial
prime powers Ppow = {pk : p ∈P, k ≥2}. The two are adjacent in position on the
“prime-power family,” but the formal side does not contain p1, and the weights differ;
therefore only structural-layer positional correspondence can be made, and it cannot be
upgraded to pointwise identity or a functorial theorem.
4.2
Conversion Principles from Formal Shadows to Structural-
Layer Readings
Let Rform be the free Z-module with basis Yn (n ∈N+) and multiplication YmYn = Ymn.
By the definition in Chapter 3, for s ∈Z≥0, ρs : A →Rform is the Z-linear map ρs([n]) =
Y s
n , where Y s
n is understood in the multiplication of Rform as Yns, with the convention
Y 0
n = 1. ρs is a Z-algebra homomorphism. For a prime p, ι(ep) = [p] −[1], hence
ρs(ι(ep)) = Y s
p −1.
If at the formal monomial level Y s
p is read as p−s, then the right-hand side corresponds to
p−s−1 = −(1−p−s). The negative sign comes from the orientation of ι(ep) = [p]−[1]; if the
local Euler factor is written as 1−p−s, then the formal counterpart is 1−Y s
p , which differs
from ρs(ι(ep)) by a sign.
This correspondence uses only the multiplicative monomial
isomorphism YmYn = Ymn and m−sn−s = (mn)−s, and involves neither convergence, nor
the complex coefficient ring, nor analytic continuation. It is a correspondence at the level
of formal definitions, not an analytic identity.
The conversion principle adopted in this chapter is as follows. Proved conclusions
at the formal layer can be read positively as positional correspondences on the analytic
side; analytic-side facts must not be used in reverse to prove or disprove formal-layer
conclusions.
The legitimacy of positive readings comes from three points: first, the
multiplicative monomial isomorphism; second, the positional correspondence of index sets
on the prime-power family; third, the zero/nonzero partition of λ on the composite-index
basis of H0. None of the three constitutes a functorial connection, and none provides a
map from analytic objects to algebraic objects.
4.3
Formal Counterparts of Local-Factor Deficits
Lemma Four of Chapter 3 gives: for every prime p, ρs(ι(ep)) = Y s
p −1. This formal
conclusion gives the “deficit of the local factor relative to the identity element” a checkable
algebraic carrier. The specific readings are as follows.
First, ι(ep) = [p] −[1] is a deficit element in A; ρs maps it to Y s
p −1. If Y s
p is formally
read as p−s, then Y s
p −1 corresponds to p−s −1, namely the negative deficit of the local
Euler factor 1 −p−s. The sign difference is explained by the orientation of ι, and does
not change the multiplicative monomial isomorphism.
Second, ρ0 = ε. By Lemma Four(i) of Chapter 3, ρ0([n]) = 1 = ε([n]), so ρ0 coincides
with the augmentation on A. This means that the augmentation ε can be read as the
valuation shadow at s = 0; but this reading holds only at the formal layer, and does not
claim that ε is a functorial realization of the analytic valuation s ↦→0.
Third, ρs is defined on A and does not descend to a map on H0. The reason is that
ρs(im ι) is generally nonzero: ρs([p]−[1]) = Y s
p −1̸ = 0. Therefore elements of H0 cannot
21


<!-- page 22 -->

be directly substituted into ρs, and the quotient structure of H0 cannot be inferred from
the values of ρs on generators. The structural reading of H0 is borne by the direct sum
decomposition of λ, not by ρs.
Fourth, injectivity requires a precise statement. By the definition in Chapter 3, when
s = 0, ρ0 maps every [n] to 1, so ρ0 is not injective. When s ≥1, n ↦→ns is an injection
from N+ to N+, and {Yns} is a subset of the basis of Rform, so ρs is a Z-module injection
on A. But even if ρs is injective on A for s ≥1, it does not induce an injection on H0,
because ρs does not preserve the quotient by im ι; and Rform has no analytic structure,
and Y s
p is not the complex number p−s. The reading rules do not depend on whether ρs
is injective: whether injective or not, ρs provides only positive formal correspondence at
the level of generators, not a channel for reverse inference from analytic facts to algebraic
conclusions.
4.4
Reading-Oriented Statement of the Direct Sum Decompo-
sition
Lemma Five of Chapter 3 gives the Z-module direct sum decomposition of H0. Let C
be the composite set, Cpp = Ppow = {pk : p ∈P, k ≥2}, and Crest = C \ Cpp. Let
Λform : N+ →Z≥0 be Λform(pk) = k (k ≥1) and 0 otherwise; let λ : ker ε →Z be the
Z-linear map λ([n] −[1]) = Λform(n). Let K = ker λ ∩H0. Then
H0 = K ⊕
⎛
⎝⨁︂
n∈Ppow
Z([n] −[1])
⎞
⎠.
Here K has {[c] −[1] : c ∈Crest} as a Z-basis. This decomposition is the direct partition
of the composite-index basis of H0 according to the zero/nonzero pattern of λ: nontrivial
prime-power indices pk (k ≥2) give a free direct summand; non-prime-power composite
indices c ∈Crest generate the kernel K of λ. The primes p themselves are not in the basis
of H0, because the basis of H0 starts from composites, and p1 has already been removed
when quotienting by im ι.
The reading-oriented statement of this decomposition is as follows. Formal side: the
composite-index basis of H0 carries a zero/nonzero partition given by λ; nontrivial prime-
power indices give a free complement, and non-prime-power composites give the kernel
K. Analytic side: the von Mangoldt expansion of log ζ(s) for Re s > 1 has support the
set of all prime powers pk (k ≥1), where the p1 term corresponds to the contribution of
the local factor 1 −p−s, and the k ≥2 terms correspond to the contributions of higher
prime powers. The formal-side Ppow and the analytic-side higher prime-power support
correspond in position on the index family; the formal-side prime deficit p1 that has
been quotiented out is adjacent in index position to the analytic-side local factor. This
correspondence is a structural-layer positional correspondence, not a functorial theorem,
and it does not claim that K equals the zero-sum terms of the explicit formula. K is the
kernel of λ, carried by non-prime-power composites; the residual position is still registered
as absent at the formal layer.
The weight difference must be emphasized.
Λform(pk) = k is a purely index-type
weight; the analytic von Mangoldt weight is log p. The two differ on pk. The direct sum
decomposition uses only the zero/nonzero pattern of Λform: nonzero on Cpp, zero on Crest.
Therefore the decomposition does not depend on the specific value of k; even if Λform were
22


<!-- page 23 -->

replaced by any Z-linear function that is nonzero on Cpp and zero on Crest, the subgroups
generated by the complementary and kernel basis subsets would remain unchanged. This
makes the reliability of the decomposition independent of the naming “Λform is a formal
version of the von Mangoldt function”; the naming is used only to indicate the positional
correspondence of index families.
4.5
Registration Dictionary Alignment Table
The following table places proved formal-layer conclusions, structural-layer readings, and
debt attributions side by side.
In the table, “proved” means borne by the proofs of
Chapter 2 or Chapter 3; “structural-layer reading” means only positive positional corre-
spondence, not an analytic theorem; “absent” means that there is no counterpart at this
layer.
Dictionary
position
Implementation or reading
in this chapter
Layer
label
Debt
attribution
Source side (prime generator
structure)
Free abelian group X and basis elements ep,
entering the complex via ι(ep) = [p] −[1]; Chapter 3
gives a formal shadow at the generator level via ρs
Proved
Closed
Member-layer boundary
(irreversible failure at the
convergence boundary)
H0 has composite indices as a basis; the direct sum
decomposition of λ gives nontrivial prime-power
indices a free complement and non-prime-power
composites the kernel K; reading: algebraic deficit
and analytic failure dwell in the same index sector
Structural-layer
reading (not an
analytic theorem)
Formal-side shadow
established (Chapter 3);
analytic functorial
connection still belongs
to the second layer
Residue (zero-sum terms of
the explicit formula)
No counterpart at this layer, registered as absent; K
is the kernel of λ, not the residue
Absent
All debts of the second
layer
Cohomology notation (H0,
H1)
H0 is a free abelian group with composite indices as
a basis, and H1 = 0
Proved
Closed
Table 1: Registration dictionary alignment table
The reconciliation notes are as follows. The closure of the source-side and cohomology-
notation rows is borne by Lemma One and Lemma Two of Chapter 2 and does not
depend on the readings of this chapter. The formal-side shadow of the member-layer
boundary row is borne by Lemma Four and Lemma Five of Chapter 3: ρs gives the
formal counterpart of the local-factor deficit, and the direct sum decomposition of λ
gives the index partition of H0. This row remains a structural-layer reading, because
the formal-side Ppow and the analytic-side prime-power support are only in positional
correspondence, and the weights and index boundaries are not completely identical; the
analytic functorial connection still belongs to the second layer. The residue row remains
absent: the zero-sum terms of the explicit formula have no formal object at this layer, and
K cannot serve as the residue, because K is generated by non-prime-power composite
indices, and its definition uses only the zero pattern of λ and does not involve zero data.
4.6
Reading Rules
The following rules constrain the use of formal shadows in this chapter and subsequent
chapters.
R1 (Positivity). Proved formal-layer conclusions may be read positively as positional
correspondences on the analytic side; the reading must be labeled “structural-layer read-
ing” or “positional correspondence,” and must not be written as an analytic theorem.
23


<!-- page 24 -->

R2 (No reverse inference). Analytic-side facts must not be used in reverse to infer
formal-layer algebraic conclusions. For example, one must not infer the direct sum de-
composition of H0 from the fact that the support of log ζ(s) is the set of prime powers;
the latter has been independently proved by Lemma Five of Chapter 3. Nor may one infer
from the convergence of the Euler product for Re s > 1 that the composites in K “have
no contribution”; the definition of K only says that λ vanishes on its basis elements.
R3 (Scope of ρs). ρs is defined on A and does not descend to a map H0 →Rform.
ρs(im ι) is generally nonzero, so elements of H0 cannot be directly substituted into ρs.
The reading of ρs is used only for the formal correspondence between generators ep and
deficit elements [p] −[1], not for structural statements about the quotient group H0.
R4 (Conditionality of injectivity). When s = 0, ρ0 is not injective; when s ≥1, ρs is
a Z-module injection on A. But the injectivity of ρs does not extend to H0, nor does it
constitute a license for reverse inference. The reading rules do not use the injectivity of
ρs as a basis of legitimacy.
R5 (Non-A-linearity of λ and non-A-modularity of K). λ is a Z-linear functional, not
A-linear; K = ker λ∩H0 is not an A-submodule of H0, nor an A-submodule of ker ε. The
direct sum decomposition is at the Z-module level and must not be read as an A-module
decomposition.
R6 (Weights and index boundaries).
Λform(pk) = k differs from the analytic von
Mangoldt weight log p; Ppow starts from k ≥2 and does not contain p1; the analytic-
side support contains p1. Therefore “prime-power tail” is only a colloquial expression for
positional correspondence of index families, and does not claim pointwise identity. The
direct sum decomposition depends only on the zero/nonzero pattern of λ, not on the
specific value of the weight k.
R7 (Residue absence). The residual position has no counterpart at this layer. K is
not the residue, and the kernel of ρs is not the residue. The kernel K of the direct sum
decomposition must not be read as an algebraic realization of the zero-sum terms of the
explicit formula; such a realization belongs to the second layer or an open node.
4.7
Epistemic Status, Risks, and Limitations
The statements of this chapter are divided into three classes according to epistemic status.
The first class consists of reading-oriented formulations of formal conclusions that can
be determined to hold. These include: the multiplicative monomial correspondence be-
tween ρs(ι(ep)) = Y s
p −1 and the local factor 1−p−s; ρ0 = ε; the direct sum decomposition
H0 = K ⊕(⨁︁
n∈Ppow Z([n]−[1])); K has Crest as a Z-basis; nontrivial prime-power indices
give a free complement, and non-prime-power composites give the kernel. The truth of
these statements depends only on the formal theorems of Chapter 3 and the partition of
index sets, and does not depend on analytic input.
The second class consists of structural-layer readings. These include: the positional
correspondence between the formal-side Ppow and the analytic-side higher prime-power
support; the positional adjacency between the formal-side quotiented-out p1 and the
analytic-side local factor; the reading that algebraic deficit and analytic failure dwell
in the same index sector. These readings are not analytic theorems, do not establish
functorial connections, and do not claim that the nonvanishing of H0 and the analytic
failure of ζ(s) are connected by the same map.
The third class consists of debt coordinates. These include: the analytic functorial
24


<!-- page 25 -->

connection still belongs to the second layer; the residual position still belongs to absence;
embedding Rform into a formal Dirichlet series ring and interpreting Y s
p as p−s requires
the coefficient ring and formal convergence framework of the second layer; interpreting
K as an algebraic counterpart of the residue or zero-sum terms belongs to an open node.
This chapter only marks coordinates and does not settle debts.
Potential defects and risks are as follows. First, the formal correspondence of ρs is one-
way: the isomorphism of Y s
p −1 with −(1 −p−s) at the level of multiplicative monomials
does not exclude the possibility that the analytic layer has additional structure that
makes the correspondence fail in a stronger sense; this chapter does not claim that the
correspondence is functorial.
Second, the weight Λform of λ differs from the analytic
von Mangoldt weight; the direct sum decomposition depends only on the zero/nonzero
pattern, but if λ is read as “a formal version of the von Mangoldt function,” the weight is
easily overinterpreted. This chapter explicitly restricts: λ is used only for index partition,
not for weight statements. Third, Ppow does not contain p1, while the analytic support
contains p1; the formal-side p1 has already been removed when quotienting by im ι, and
the analytic-side p1 belongs to the local factor. This index boundary makes “prime-power
tail” only a positional correspondence, not a pointwise alignment. Fourth, K is not the
residue, nor an A-submodule; reading K as “the algebraic deficit carrier of the composite
sector” is a formal-layer naming and does not presuppose an isomorphism with the zero-
sum terms of the explicit formula. Fifth, ρs is injective on A when s ≥1, but does not
descend to a map on H0; if its scope is ignored and ρs is used directly on H0, an undefined
operation results. Rules R3 and R4 of this chapter are used to prevent such operations.
In summary, this chapter draws a clear boundary between proved formal conclusions
and positional correspondences on the analytic side: the formal-side shadow has been
established by the multiplicative structure, ρs, and the direct sum decomposition of λ
in Chapter 3; the analytic functorial connection still belongs to the second layer; the
residual position remains absent. This boundary ensures that structural-layer readings
are not upgraded in reverse to theorems, and that the debts of open nodes are not settled
in advance.
5
Machine-Check Protocol and Ledger
5.1
Responsibilities and Boundaries
The protocol of this chapter undertakes only one thing: within a finite truncation win-
dow, to write the implementation consistency of the complex of Chapter 2 and the formal
conclusions of Chapter 3 as rerunnable criteria, and to register the execution readings
as a ledger. The protocol does not undertake theorem proving. The validity of Lemma
One, Lemma Two, Proposition 3.1, Lemma Three, Proposition 3.3, Lemma Four, and
Lemma Five is borne by the preceding proofs; failure of the protocol does not damage the
proofs, and the validity of the proofs does not require the existence of the protocol. The
protocol does not establish analytic functorial connections, does not verify Euler prod-
uct convergence boundaries, does not settle the residual position, and does not upgrade
structural-layer readings to theorems.
25


<!-- page 26 -->

All computations in the protocol use exact integer or rational arithmetic. Floating-
point singular value decomposition introduces tolerances on integer matrices and is not
part of the protocol. Criterion Three verifies implementation consistency, not mathemat-
ical content; Criterion Four is an optional formal criterion, verifying only the implemen-
tation consistency of formal definitions on finite samples, not analytic facts. Criterion
Four registers samples, coefficient sets, sampling seeds, and execution environment ac-
cording to the executable specification in 5.3.4; readings of Criterion Four not registered
according to the specification do not enter the ledger.
5.2
Truncated Window and Matrix Representation
Given a truncation bound N ≥2, let
AN =
⨁︂
1≤n≤N
Z[n],
XN =
⨁︂
p∈PN
Zep,
PN = {p ∈P : p ≤N}.
Take [1], [2], . . . , [N] as the coordinate order of AN, and the increasing order of primes
in PN as the coordinate order of XN. Define εN : AN →Z as the Z-linear extension of
εN([n]) = 1; define ιN : XN →AN as the Z-linear extension of ιN(ep) = [p] −[1]. Then
εN is the all-ones row vector; ιN is an N × π(N) integer matrix whose p-th column has
+1 in row p, −1 in row 1, and 0 elsewhere. Here π(N) denotes the number of primes not
exceeding N.
εN is surjective onto Z, because εN([1]) = 1, so dim ker εN = N −1. The zero-th
homology of the finite window is
H0,N = ker εN/ im ιN,
whose Z-basis is {[c]−[1] : c ∈C, c ≤N}, where C is the composite set, with composites
defined by c ≥2 and c not prime. Let
Cpp,N = {pk : p ∈P, k ≥2, pk ≤N},
Crest,N = {c ∈C : c ≤N, c /∈Cpp,N}.
Define λN : H0,N →Z as the Z-linear map λN([c] −[1]) = Λform(c), where Λform(c) = k
when c = pk (k ≥1), and 0 otherwise. Let KN = ker λN. By the finite-window version
of Lemma Five of Chapter 3, partitioning the composite-index basis of H0,N according
to zero/nonzero directly gives
H0,N = KN ⊕
⎛
⎝⨁︂
n∈Cpp,N
Z([n] −[1])
⎞
⎠,
where KN has {[c] −[1] : c ∈Crest,N} as a Z-basis. This decomposition uses only the
zero/nonzero pattern of λN on the basis, not the specific positive values of Λform(c).
Boundary note: AN is a truncated Z-submodule of A, not an ideal or quotient ring of
A; H0,N is a finite-window quotient and does not cover all information of the infinite com-
plex H0. The protocol verifies only finite-window implementation and does not replace
the proofs of Chapter 2 or Chapter 3.
26


<!-- page 27 -->

5.3
Protocol Steps and Criteria
Finite-window machine-check workflow (Chapter 5)
Input: truncation bound N.
Construct AN, XN, and the
maps εN, ιN.
Criterion 1 (complex axiom).
Check εNιN = 0.
Criterion 2 (injectivity).
Compute exact integer rank of
ιN and compare with π(N).
Criterion 3 (quotient identity).
Verify qN = N −1 −rank(ιN) =
N −1 −π(N).
Criterion 4 (optional consis-
tency).
Verify ρs(ι(ep)) = Yps −1 and
decomposition readings in a
fixed window.
Output: registered ledger ta-
bles.
Pass or stop-loss is recorded
with fixed seeds and environ-
ment info.
Legend: cyan = construction step, yellow = check criteria, green = registered outputs.
All checks verify implementation consistency only (they do not replace proofs).
Figure 2: Workflow of the finite-window verification protocol and its ledger outputs.
Input: truncation bound N. The execution order is as follows. Step one: construct εN
and ιN according to 5.2. Step two: execute Criterion One. Step three: execute Criterion
Two. Step four: execute Criterion Three. Step five: execute Criterion Four according
to the specification in 5.3.4. If any criterion fails, stop immediately; for the same fault,
retry twice and then stop-loss; retries and stop-loss records are registered in the ledger.
Different parameter points construct matrices independently and execute independently,
without reusing intermediate states across parameter points.
Criterion One, complex axiom criterion. Compute the integer matrix product εNιN
and check that all its entries are zero. Since each column of ιN has +1 in row p and −1 in
row 1, and εN is all ones, each column product is 1 −1 = 0, so this criterion should pass
for every N. Criterion One verifies only whether εN and ιN are constructed according to
the protocol in the implementation.
Criterion Two, injectivity criterion. Compute the exact integer rank of ιN and check
that it equals π(N). The algorithmic specification for exact integer rank is: perform
fraction-free integer elimination (Bareiss-type fraction-free Gaussian elimination) on the
integer matrix ιN, or compute the Smith normal form; the number of nonzero rows or
nonzero diagonal entries is the rank; the two channels check each other, and the results
must agree. It is forbidden to replace the exact integer rank by the numerical rank of
a floating-point singular value decomposition. Because of the column structure of ιN,
column linear independence can be verified analytically: if ∑︁
p∈PN bp colp = 0, then for
each p ≥2, row p gives bp = 0, so the rank is π(N). The protocol still executes dual-
channel exact integer rank, in order to verify whether the implementation is constructed
according to this structure.
27


<!-- page 28 -->

Criterion Three, quotient structure criterion. Compute the quotient rank qN = (N −
1) −rank ιN, and compute the composite count cN = N −1 −π(N). Check qN = cN. It
must be clear that: when Criterion Two passes, rank ιN = π(N), so qN = N −1−π(N) =
cN is a defining identity, not a new mathematical theorem.
Criterion Three verifies
whether dim ker εN, rank ιN, and the composite count are computed according to the
protocol in the implementation and satisfy this identity; it does not provide new content
about the infinite complex H0, nor does it constitute an independent proof of Lemma
Two.
5.3.1
Executable Specification for Criterion Four
Criterion Four is an optional formal criterion, divided into two parts, both of which only
verify formal-layer implementation consistency, do not verify analytic convergence, do
not verify functoriality, and do not settle second-layer debts. This subsection upgrades
Criterion Four from a descriptive clause to a rerunnable specification: the sample space,
sampling method, coefficient set, sampling seed, and execution environment are fixed
item by item; readings executed according to this specification are registered in a new
table and are not merged into Table 5-1.
Execution environment registration: exact integer arithmetic uses integer linear alge-
bra verified by symbolic computation libraries (dual-channel Bareiss fraction-free elimi-
nation and Smith normal form); rational symbolic identities use exact rational numbers;
formal monomial operations are constructed item by item according to the definitions of
Chapter 3, without using any floating-point tolerance. Environment versions are regis-
tered with the table.
Criterion Four a, generator shadow criterion. The execution window is fixed as N =
1000 (the sample space requires Psample ⊂PN, and the sample contains primes close to
the upper bound of the window, so the window is pinned to the upper bound 1000 and
must not be changed with the readings). Sample space: Psample ⊂PN is a prime sample,
and Ssample ⊂Z≥0 is an exponent sample. Sampling method: fixed-seed pseudorandom
sampling; the seed value is registered with the table; the same random stream is not
reused. For each p ∈Psample and s ∈Ssample, verify in Rform
ρs(ι(ep)) = Yps −1,
where for s = 0, by the convention Y 0
p = 1, the right-hand side is Y1 −1 = 0.
By
the definition of Chapter 3, this identity is given directly by the construction; Criterion
Four a verifies whether the implementation constructs ρs and ι according to the definition.
Further verify multiplication preservation: take the fixed multiplication sample Msample =
{(2, 3), (4, 9), (6, 10), (29, 881)} (covering respectively prime-prime, composite-composite,
prime-composite mixed, and large-prime-product types), and for each s ∈Ssample verify
ρs([mn]) = ρs([m])ρs([n])
((m, n) ∈Msample),
where the right-hand side is YmsYns = Y(mn)s under the multiplication of Rform. Mul-
tiplication preservation is the core implementation risk point for ρs as a Z-algebra ho-
momorphism: verifying values on basis elements checks only the linear extension, while
multiplication verification checks the ring homomorphism extension; together they form
complete coverage of the implementation consistency of ρs. If the formal monomial read-
ing is also enabled, use exact rational numbers to verify the sign identity
p−s −1 = −(1 −p−s)
(s ≥1),
28


<!-- page 29 -->

which is a symbolic identity, whose role is to verify consistency of signs and orientation
in the shadow reading, and which does not constitute an analytic identity. When s = 0,
both sides of the above identity are 0 and carry no orientation information, so the sign
verification starts from s ≥1; the s = 0 part is listed only as a formal identity. When
s = 0, ρ0 is not injective; when s ≥1, ρs is a Z-module injection on A, but ρs does not
descend to a map on H0. Criterion Four a does not verify the injectivity of ρs, nor does
it infer formal-layer conclusions from p−s.
Criterion Four b, numerical shadow criterion for the direct sum decomposition. After
the truncation bound N is fixed, compute Cpp,N and Crest,N according to 5.2. Verification
is executed in three tiers, and the three tiers cover complementary aspects: the first tier
covers “membership” (whether each basis element individually falls on the zero side or
the nonzero side), the second tier covers “crossing” (whether pairwise linear combinations
between the nonzero side and the zero side do not interfere), and the third tier covers
“mixing” (projection behavior within the nonzero side and among multiple elements, a
region not touched by the second tier). First tier, all single basis elements: for each
c ∈C (c ≤N) and each sign σ ∈{±1}, verify that the zero/nonzero membership of
λN(σ([c] −[1])) is consistent with the partition Cpp,N, Crest,N. Second tier, all mixed
pairs: for each a ∈Cpp,N, b ∈Crest,N, and each pair of coefficients (σa, σb) ∈{±1}2, verify
λN(σa([a] −[1]) + σb([b] −[1])) = σa · Λform(a).
Third tier, seeded random combinations: with a fixed seed, each group draws k indices
without replacement from the composite indices (the upper bound of k is registered with
the table), coefficients are taken from a fixed small integer set, and each group verifies
x = projK x + projP x,
λN(projK x) = 0,
λN(projP x) = λN(x),
where projK and projP are projections according to the membership of the index set. If
an all-zero coefficient combination occurs in sampling, it is discarded and redrawn; the
number of discards is registered with the table. Criterion Four b does not claim that KN
is the residue, nor that the direct sum decomposition is an A-module decomposition; λN
is a Z-linear functional, not A-linear.
5.4
Readings and Ledger
Table 5-1 registers raw readings at three parameter points. This table is a historical
record and is not modified, backfilled, or merged with subsequent criterion results.
Parameter
point N
π(N)
max |d2|
rank ιN
dim ker εN
Quotient
rank
Composite
count
Three
criteria
200
46
0
46
199
153
153
All pass
500
95
0
95
499
404
404
All pass
1000
168
0
168
999
831
831
All pass
Table 2: Raw readings at three parameter points
Table 5-2 registers one assembly event. This table is also a historical record and is
not modified.
29


<!-- page 30 -->

Item
Content
Event type
Assembly-layer inconsistency
(not a mathematical defect)
Fault manifestation
In the first execution, the prime-set truncation was inconsistent
with the integer truncation; the quotient rank and the
composite count did not match
Interception mechanism
Criterion Three automatically intercepted; execution terminated;
no theorem-level conclusion was produced
Corrective action
The prime set was taken to be all primes from 1 to N, and the
execution was rerun
Rerun result
All three parameter points passed (Table 5-1)
Registration reason
The event occurred outside the proof text and inside the protocol;
inconsistency within the protocol must not leave a trace in the ledger
as a theorem
Stop-loss rule verification
For the same fault, retry twice and then stop-loss; this event
closed within the first retry
Table 3: Assembly event registration
Table 5-3 registers an independent rerun of the three parameter points of Table 5-1
according to the specification of 5.3, as well as the execution readings of Criterion Four
a. This table is new and does not backfill Table 5-1.
Parameter
point N
π(N)
recomputed
Rank recomputed
(Bareiss/SNF
dual-channel)
dim ker εN
Quotient
rank
recomputed
Composite
count
recomputed
Criterion
One
Criterion
Two
Criterion
Three
200
46
46/46
199
153
153
Pass
Pass
Pass
500
95
95/95
499
404
404
Pass
Pass
Pass
1000
168
168/168
999
831
831
Pass
Pass
Pass
Table 4: Rerun registration (Criteria One to Three) and Criterion Four a execution registration
Criterion Four a execution registration: window N = 1000; sampling seed 20261030;
Psample = {29, 269, 443, 577, 751, 809, 827, 881}; Ssample = {0, 1, 2, 5, 6}; multiplication
sample Msample = {(2, 3), (4, 9), (6, 10), (29, 881)}; execution environment is symbolic
computation with exact integer/rational arithmetic (dual-channel integer rank and exact
rational numbers, no floating point). Formal identity verification: 40 items all pass (8
primes × 5 exponents); multiplication preservation verification: 20 items all pass (4 sam-
ple pairs × 5 exponents); sign identity verification: 32 items all pass (s ≥1 part; when
s = 0, both sides are 0 and are not listed in the sign readings).
Table 5-4 registers the execution readings of Criterion Four b. This table is new.
Item
Registered value
Sampling seed
20261031
Total number of composite
indices
153
Cpp,200
14 items: 4, 8, 9, 16, 25, 27, 32, 49, 64, 81, 121, 125, 128, 169
Crest,200
139 items
First tier: single-basis-element
verification
153 groups (each group includes both ±1 directions), covering
“membership”; all pass
Second tier: Cpp × Crest
mixed pairs
7784 groups (14 × 139 × 4 coefficient combinations),
covering “crossing”; all pass
Third tier: seeded random
combinations
5000 groups all pass, covering “mixing”
(coefficients ∈{−2, . . . , 2}, at most 10 nonzero terms per group;
sampling attempts 5050, including 50 discarded empty combinations)
Verification identities
x = projK x + projP x;
λN (projK x) = 0;
λN (projP x) = λN (x)
Total
12937 groups all pass (the three tiers cover complementary aspects:
membership—crossing—mixing)
Table 5: Criterion Four b execution registration (N = 200)
Ledger status: the passing items are that all three parameter points pass, and that
Criterion Four a and Criterion Four b pass as executed according to the specification;
the assembly event item has been closed; the number of absent items is zero.
The ledger discipline rules are as follows. First, Tables 5-1 and 5-2, as historical raw
records, are not modified; failure records must not be deleted, and the assembly event
30


<!-- page 31 -->

must not be rewritten as a theorem. Second, execution results for new parameter points
or Criterion Four are always registered in new tables, such as Tables 5-3, 5-4, and later,
and are not merged into Table 5-1, nor used to backfill historical tables. Third, when the
protocol version changes, a new table must be registered with the version noted; read-
ings from different protocol versions must not be mixed in the same table. Fourth, the
samples, coefficient sets, sampling seeds, and execution environment of Criterion Four a
and Criterion Four b are registered in the corresponding new tables; readings of unreg-
istered samples do not enter the ledger. Fifth, if any criterion fails, stop immediately;
for the same fault, retry twice and then stop-loss; the number of retries and the stop-loss
result are registered. Sixth, Table 5-1 serves only constant-layer calibration and does
not support any theorem statement; the validity of theorems is independently borne by
the preceding proofs, and protocol readings are not upgraded in reverse to proved-layer
conclusions.
5.5
Reliability Boundaries and Risks
Criterion Three is an implementation check of a defining identity. When Criterion Two
passes, the equality of the quotient rank and the composite count is directly given by
N −1−π(N); Criterion Three cannot be used to claim the discovery of a new homological
relation, nor can it replace the proof of the quotient step of Lemma Two. The value of
Criterion Three lies only in making it impossible for inconsistencies among the computa-
tions of dim ker εN, rank ιN, and the composite count to leave a trace in the ledger as a
theorem.
The basis-element identities and multiplication preservation of Criterion Four a are
given directly by the definitions of ρs and ι, and their ability to detect implementation
errors is limited; they verify whether the construction is executed according to the defini-
tion, not new mathematical content. The multiplication preservation verification targets
the ring-homomorphism extension, the implementation link most prone to error, and to-
gether with the basis-element value verification covers the two extension modes of ρs; but
neither verifies the injectivity of ρs. The direct sum decomposition of Criterion Four b
holds directly by the basis partition of H0,N; finite-window sampling does not cover the
infinite complex, does not cover the A-module structure, and does not cover the analytic
side. After Criterion Four is specified in 5.3.4, its samples, coefficient sets, seeds, and en-
vironment are rerunnable and auditable, but specification does not change the epistemic
status of Criterion Four: Criterion Four does not verify whether ρs is injective, does not
verify analytic convergence, does not verify functorial connections, and does not settle
the residual position. KN is not the residue; λN is not A-linear; ρs does not descend
to a map on H0. All readings of Criterion Four are constrained by the reading rules of
Chapter 4 and are only positive formal statements; reverse inference from analytic facts
to algebraic conclusions is forbidden.
Exact integer rank avoids floating-point tolerance risks, but does not exclude log-
ical errors in the integer elimination implementation; the dual channels (fraction-free
elimination and Smith normal form) check each other, which can reduce single-channel
implementation errors to detectable events, but does not guarantee that the protocol
design is complete. Ledger discipline guarantees that records are auditable, that history
is not modified, and that new results are not mixed into old tables, but does not guar-
antee that the protocol itself covers all implementation risks. The practice of machine
31


<!-- page 32 -->

checking prior to disclosure of the main text is retained, but machine checking does not
undertake proof; the proved layer, structural-layer readings, and open nodes are mutually
non-upgrading.
6
Open Node One: Multiplicative Prototype, Rec-
oncilable Criteria, and Candidate Carriers
6.1
Responsibilities and Boundaries of This Chapter
Chapter 2 established the complex 0 →X →A →Z →0 and proved its homology
structure; Chapter 3 connected the multiplicative structure of A, giving the monoid-ring
identification, the multiplicative identity, the valuation shadow ρs, and the direct sum
decomposition of H0; Chapter 4 read the formal conclusions as structural-layer positional
correspondences and marked the residual position as absent; Chapter 5 verified imple-
mentation consistency within finite windows. This chapter deals with Open Node One:
the precise formulation of the second-layer carrier problem and the neutral presentation
of candidate carriers.
This chapter makes no claim of resolution. The survival criterion of the second layer—
that the long exact sequence becomes a theorem in a triangulated category—is not settled
in this chapter; this chapter is responsible only for writing that criterion in a reconcil-
able form and for marking the structural obstacles of the three literature candidates.
The statements of this chapter are divided into two classes according to epistemic sta-
tus: formal prototype descriptions (precise characterizations of the upgrade direction of
objects already proved in the first layer) and reconcilable criteria (data lists that make
“reproduction” a verifiable proposition). Neither constitutes a second-layer construction.
There are three boundaries. First, this chapter does not define any “analytification”
functor; the formal prototype of X• only explains the multiplicative/DG upgrade direc-
tion of the first-layer complex, and does not claim that this upgrade has been completed
or exists. Second, the Weil explicit formula is used in this chapter only as a template for
the target distribution form, and it is not claimed that formal-layer objects have already
been connected to it. Third, the presentation of candidate carriers remains neutral: no
side is chosen, and no candidate is presupposed to be the final answer.
6.2
The Formal Prototype of X•: Multiplicative/DG Version
Rather Than a Bare Z-Linear Complex
The complex of Chapter 2 is self-consistent at the Z-module level, but its source side X
is the free abelian group with basis the prime set P, and the differential ι is Z-linear.
The essence of the Euler product map on the source side is a multiplicative statement:
the multiplicative structure m−s · n−s = (mn)−s of the local factor 1 −p−s is isomorphic
to the multiplicative structure [m][n] = [mn] in A, while a bare Z-linear complex does
not carry this multiplicative information. Proposition 3.1 and Lemma Three of Chapter
32


<!-- page 33 -->

3 connect the multiplicative structure of A to the formal layer; but X itself is still a
Z-linear object, and ι is not A-linear.
Therefore the formal prototype of X• must be explicit in two directions. First, the
source side must be upgraded from a Z-linear object to an A-module object, so that
the multiplicative action is defined. Proposition 3.3 of Chapter 3 has already given the
trivialization risk of this upgrade: if the source side is replaced by the free A-module
XA = A(P) and one takes the A-linear map ιA(fp) = [p] −[1], then im ιA = I, and
H0 is trivialized to zero. Hence the prototype of X• cannot be a pure A-module, but
must be a complex that carries an A-action without letting the image of ι cover the
entire augmentation ideal. Second, the differential of X• must be compatible with the
multiplicative structure, that is, in some sense it must be a derivation or satisfy a Leibniz-
type identity; Lemma Three of Chapter 3 gives the expression for the product of deficit
elements, but that expression contains three terms and does not yet constitute a derivation
structure on X. The prototype should write “multiplicatively compatible differential” as
a formal requirement, but does not claim that this requirement has already been satisfied
by the first-layer construction.
Precisely, the formal prototype of X• is a Z-complex whose source side X is equipped
with an A-module structure (or at least an A-monoid action), and whose differential ι is
A-linear or compatible with the A-action, but the A-module generating set of X differs
from the Z-module generating set of X: the Z-generators are ep, while the A-generators
include the deficit elements with composite indices. The formal prototype of X• requires
that this “generative gap” be preserved, rather than eliminated by A-linear closure. The
contrast in Proposition 3.3—A-linear closure gives H0 = 0, while the Z-linear version
gives nonzero H0—is the precise formal basis for this requirement.
It must be emphasized that the above is only a prototype description, not a construc-
tion. This chapter does not give an existence theorem for X•, does not give the concrete
form of a multiplicatively compatible differential, and does not claim that X• can be
realized in any known triangulated category. The function of the prototype description
is to replace the undefined operation “X• is a suitable analytified object of the complex”
by reviewable formal requirements, so that the input conditions of the second-layer task
are no longer suspended.
6.3
Reconcilable Form of the Survival Criterion: The Weil Ex-
plicit Formula as Target Distribution
In its original formulation, the survival criterion of the second layer is “the connecting
homomorphism δ of the long exact sequence reproduces, under specified readings, the
zero-sum term ∑︁
ρ xρ/ρ of the explicit formula.” This formulation is not falsifiable, be-
cause “reproduce” does not specify the test functions, the range and truncation method
of the zero sum, or the scope of the connecting homomorphism. This section makes this
criterion precise as a reconcilable proposition.
The standard form of the Weil explicit formula is as follows (taking even, compactly
supported, sufficiently smooth test functions f): for f ∈C∞
c (R) even,
33


<!-- page 34 -->

∑︂
ρ
ˆf
(︃
ρ −1
2
)︃
= f(0)
(︃
log π −Γ′
Γ (1)
)︃
−
∞
∑︂
n=1
Λ(n)
√n
[︁
f(log n) + f(−log n)
]︁
+ 1
2π
∫︂∞
−∞
f(u)
[︃Γ′
Γ
(︃1
4 + iu
2
)︃
+ Γ′
Γ
(︃1
4 −iu
2
)︃]︃
du,
where ˆf is the Fourier transform of f, Λ(n) is the von Mangoldt function, and ρ runs
over the nontrivial zeros of ζ. Equivalently, taking h to be an even Schwartz function
whose Fourier transform ˆh has compact support, the explicit formula can be written as
a reconciliation between the zero side and the prime side. This chapter does not derive
this formula; it uses it only as a template for the target distribution form.
The data list for the reconcilable criterion is as follows.
D1 (test function class). Specify the test function space W. One may take W to be
the space of even Schwartz functions whose Fourier transform has compact support; or
take W to be the space of even functions in C∞
c (R). The choice must be fixed and must
not be changed between verifications.
D2 (meaning of the zero sum). Specify the precise form of the sum on the zero side:
∑︁
ρ h(γρ), where γρ runs over the imaginary parts of the nontrivial zeros and h is a test
function in W; if the symmetric form is used, write ∑︁
ρ ˆf(ρ −1
2). The zeros are ordered
by the absolute value of their imaginary parts, and the sum is understood as a symmetric
truncation | Im ρ| ≤T; whether the limit as T →∞exists must be stated.
D3 (weights and support on the prime side). The sum on the prime side is ∑︁
n≥1 Λ(n)/√n [f(log n)+
f(−log n)] (in the formulation with f ∈C∞
c (R)) or equivalently expressed via the Fourier
transform of h. The support is controlled by the compact support of f or h; the trun-
cation method must be specified, for example truncation by n ≤eA, where A is the
endpoint of the support of f.
D4 (scope of the connecting homomorphism). δ must be defined as the connecting
homomorphism in the long exact sequence δ : Hn(Cone(f)) →Hn+1(X•), whose input is
a cohomology class of the cone complex Cone(f) and whose output is a cohomology class
of X•. The “reproduction” by δ must be precise to the following extent: there exists
a test function h ∈W such that the value of δ on some cohomology class equals the
distribution on the zero side of the explicit formula; or, more conservatively, such that
the pairing ⟨δ(α), h⟩equals the value of the zero side of the explicit formula at h.
D5 (truncation and limit). All verifications are carried out under finite truncation:
zero truncation | Im ρ| ≤T, prime-side truncation n ≤N, and the relation between T
and N (for example N = ecT) as well as the order of taking limits must be specified. The
existence of the limit is itself part of the criterion and must not be assumed by default.
D6 (signs and normalization). The sign conventions of the explicit formula, the nor-
malization of the Fourier transform, and the sign difference between the zero side and the
prime side (determined jointly by the evenness of f and the orientation of ι) must be reg-
istered item by item. D6 is not a technical detail: a sign error can make “reproduction”
appear formally true while substantively failing.
The above D1–D6 constitute the reconcilable version of “δ reproduces the explicit
formula”: only after D1–D6 are all fixed does “reproduction” become a proposition with a
truth value. Current status: D1–D6 have not been realized in the first-layer construction;
the prototype of X• has not yet been constructed, δ has not yet been defined, and the
test function space W has not yet been aligned with any structure of the formal layer.
34


<!-- page 35 -->

Therefore this chapter does not claim that the criterion has been satisfied or can be
satisfied; it only writes the criterion in a reviewable form, so that the input conditions
and target conditions of the second-layer task are no longer stated rhetorically.
6.4
Neutral Presentation of Candidate Carriers
There are three literature candidates for the carrier choice of the second layer. This
section presents the structural features and obstacles of each candidate symmetrically,
without choosing sides and without making priority judgments among candidates.
Candidate One: Deninger’s arithmetic program. Deninger proposed using dynamical
systems on foliated manifolds and their leafwise reduced cohomology to model the coho-
mological form of arithmetic schemes, with the goal of writing the Hasse–Weil ζ function
as the Euler characteristic of a trace formula. This program is motivically close to the
multiplicative language of the source side: the Hasse–Weil ζ function itself is the Euler
product ∏︁(1−Nx−s)−1, and the multiplicative structure of the Euler product is precisely
the structure connected to A in Chapter 3. Candidate One has two layers of structural
obstacles. The first is a programmatic obstacle: the Hasse–Weil-type trace formula on
arithmetic schemes has not itself been established; Deninger’s formalism gives “what such
a cohomology should satisfy if it exists,” not a construction. The second is a multiplicative
motivization obstacle: after the source-side object is upgraded to a multiplicative/DG
version, Candidate One not only needs to match the homological type of X•, but must
also interpret the multiplicative action of A ([m][n] = [mn]) as some natural operation
on its leafwise reduced cohomology. In Deninger’s dynamical system framework, the flow
action models Frobenius, and closed orbits correspond to primes; but how the composite
multiplication [m][n] = [mn] in A is realized as a concrete multiplicative structure on
leafwise reduced cohomology has not been constructed in the existing literature. This
obstacle is not a question of “distance,” but a question of whether Candidate One can
carry the formal requirements of the multiplicative prototype.
Candidate Two: Lichtenbaum’s Weil-´etale cohomology. Lichtenbaum conjectured the
existence of a Weil-´etale topology on Spec Z such that the Euler characteristic of the
corresponding cohomology (with compact support, via a determinant construction) gives
the vanishing order and special values of the ζ function at s = 0. This construction
is rigorous over finite fields; in the global version over Spec Z, there is already a chain
of evidence for pairings between Weil-´etale cohomology and special values of ζ, but the
construction of d log and growth control on the integral model, as well as the compatibility
of complex coefficients with the topological entropy term, have not yet been closed. The
relation between Candidate Two and the prototype of X• requires separate review: the
target of Weil-´etale cohomology is special values, not the zero-side distribution of the
explicit formula; even if this cohomology exists, aligning its Euler characteristic with the
readings of the connecting homomorphism δ to the zero sum of the Weil explicit formula
still requires additional formal work. The obstacle of Candidate Two is growth control
and the construction of d log on the integral model, not multiplicative motivization; but
whether it can produce a reproduction of δ under the framework D1–D6 has not been
demonstrated.
Candidate Three: Connes’s spectral realization. In the framework of noncommuta-
tive geometry, Connes realized the critical zeros of ζ as an absorption spectrum and
interpreted the number-theoretic explicit formula as a trace formula on the adele class
35


<!-- page 36 -->

space. This framework is close to the analytic side of the residual position: zeros ap-
pear as spectral-side objects, and the zero sum of the explicit formula is a reading of
the spectral-side trace. The structural obstacle of Candidate Three is circularity risk:
Connes’s spectral triple organizes the spectrum in a way that cites zero data; if the sec-
ond layer chooses this framework, the third-layer task of “independently constructing a
defect operator without citing zero data” will face circularity—the existence of the spec-
trum and the positions of the zeros are mutually defined within the framework, rather
than independently constructed. This obstacle is not technical but a division-of-labor
issue: adopting Candidate Three would make the survival criterion of the third layer
unsatisfiable in principle.
The obstacle types of the three candidates are respectively: missing program and
unconstructed multiplicative motivization (Candidate One), unclosed growth control and
d log construction (Candidate Two), and circularity risk (Candidate Three). The three
are not on the same coordinate axis; therefore “choice is stance” is not rhetoric but a
structural fact: choosing Candidate One means that the second layer takes multiplicative
compatibility as the primary constraint; choosing Candidate Two means taking special-
value reconciliation as the primary constraint; choosing Candidate Three means taking
spectral-side proximity as the primary constraint, at the cost of the independence of the
third layer. This chapter does not make the decision; that choice is a separate project
and is not settled in the first layer or in this chapter.
6.5
Declaration of Division of Labor Within the Series
This section declares that the survival criteria of the three layers of this series do not
imply one another.
The first layer (Chapters 2 to 5) closes the algebraic layer of carrier existence: com-
plex axioms, homology computation, connection of multiplicative structure, valuation
shadow and direct sum decomposition, and finite-window implementation verification.
The survival criterion of the first layer has been settled by proofs and the ledger. The
multiplicative structure, ρs, and the direct sum decomposition of Lemma Five in Chapter
3 do not presuppose any second-layer candidate: they use only the monoid-ring property
of A, free bases, and Z-linear maps, and make no assumptions about the existence of X•,
the choice of triangulated category, or the form of the connecting homomorphism δ. The
formal conclusions of Chapter 3 remain true under all three candidates, but they do not
constitute support for or opposition to any candidate.
The task of the second layer (the open node characterized in this chapter) is to
construct X•, a triangulated category C, and a connecting homomorphism δ, so that
the reconcilable criteria D1–D6 can be verified.
The survival criterion of the second
layer—that the long exact sequence becomes a theorem in C and that δ reproduces the
zero side of the explicit formula under D1–D6—is not settled in this chapter.
The task of the third layer (subsequent installments) is the independent construction
of a defect operator without citing zero data. The survival criterion of the third layer
is independent of the candidate choice of the second layer: if the second layer chooses
Candidate One or Candidate Two, the third layer can still be independently constructed
without citing zero data; if the second layer chooses Candidate Three, the independence
of the third layer will be structurally threatened by circularity risk. The function of this
declaration is not to exclude Candidate Three in advance, but to make this threat visible
36


<!-- page 37 -->

at the time of decision.
6.6
Risks, Limitations, and Epistemic Status
The statements of this chapter are distinguished according to epistemic status as follows.
Determinately valid parts: the formal requirements of the X• prototype (preservation
of multiplicative action, non-elimination of the generative gap) are directly supported
by the formal contrast in Proposition 3.3 of Chapter 3; D1–D6 are an item-by-item
datification of the standard form of the Weil explicit formula, and their content does not
depend on any construction claim of this chapter; the obstacle descriptions of the three
candidates are all based on explicit statements in published literature and contain no
speculative attributions.
Parts awaiting verification: the compatibility of D1–D6—that is, whether there exists
a test function space W such that the zero sum in D2 and the pairing with δ in D4
are simultaneously defined—has not yet been verified. Whether the X• prototype can be
realized in any known triangulated category has not yet been verified. Whether Candidate
One can motivize the multiplicative action of A as a natural operation on leafwise reduced
cohomology has no ready answer in the literature. Whether Candidate Two can produce
a δ aligned with the zero side of the Weil explicit formula, rather than only with special
values, also has no ready answer.
Potential defects and risks: First, the requirement of a “multiplicatively compatible
differential” in the X• prototype may be too strong, so that no natural nontrivial complex
can satisfy it; this chapter does not claim that the requirement is satisfiable, but only
that it is a necessary formal condition for the source-side upgrade. Second, if D4 requires
that the value of δ on cohomology classes of the cone complex be pointwise equal to
the zero sum, the criterion may be too strong to be realizable; a more realistic version
is equality at the level of pairings, but this chapter does not weaken D4 in advance, in
order to avoid writing the criterion in an unfalsifiable form. Third, the “multiplicative
motivization obstacle” of Candidate One is a new structural observation in this chapter,
based on the fact that in Deninger’s framework closed orbits correspond to primes rather
than composite multiplication; this observation does not claim that Candidate One is
impossible in principle, but only that the existing literature has not constructed this
multiplicative action. Fourth, the circularity risk of Candidate Three is not a logical
contradiction but a division-of-labor conflict: the Connes framework is internally self-
consistent; the problem is its coexistence with the independent construction of the third
layer; this chapter does not upgrade circularity risk to a negation of Candidate Three.
Fifth, all statements in this chapter are constrained by the reading rules of Chapter 4:
formal-layer conclusions are stated only positively, and analytic-side facts must not be
used to infer algebraic conclusions in reverse; obstacle descriptions of candidate carriers
do not constitute proofs or refutations of candidates, but only statements of structural
constraints on the second-layer choice.
37


<!-- page 38 -->

7
Compatibility Verification Within the First Layer,
Prototype Rigidity Lemma, and Registration of
the Series Transmission Chain
7.1
Scope, Judgment Standards, and Boundaries of This Chap-
ter
Chapter 6 registered the second-layer carrier problem as an open node and gave the
reconcilable criteria D1–D6 and the formal prototype of X•. This chapter carries out
three follow-up actions on that registration within the first layer, all belonging to the
proved layer or the registration layer and not touching the second-layer construction itself:
first, perform first-layer verifiable compatibility checks on D1–D6, settling “whether the
data are mutually compatible” separately from “whether the construction exists”; second,
prove a prototype rigidity lemma that precisely locates the realizability obstacle of the
X• prototype; third, register the operationalized transmission chain from previous works
in the series to this paper, so that every external input consumed by the first layer can
be traced and reconciled.
The judgment standards are consistent with the whole text: proved-layer statements
must be borne by proofs; structural-layer readings are only positive positional correspon-
dences; open nodes only register coordinates and do not settle survival criteria. Three
boundaries are declared in advance. First, this chapter does not define any analytifica-
tion functor, does not construct X•, and does not define an analytic realization of the
connecting homomorphism δ. Second, the numerical readings in this chapter (Table 7-1)
are machine-check calibration readings, subject to the protocol discipline of Chapter 5,
and do not bear proof or upgrade to analytic theorems. Third, references to previous
works in this chapter cite only their operationalized deliverables and do not depend on
any unproved proposition of previous works.
7.2
First-Layer Compatibility Verification of D1–D6
D1–D6 of Chapter 6 are six data items that make “δ reproduces the explicit formula”
a proposition with a truth value. This section verifies item by item the compatibility
entries that can be judged in the first layer, and explicitly assigns the entries that cannot
be judged in the first layer to the second layer.
7.2.1
D1: Nonemptiness of the Test Function Space (Constructive Verifica-
tion)
D1 requires fixing the test function space W. The compatibility entry verifiable in the
first layer is that W is nonempty. Direct construction: a nonzero even C∞
c
function g
exists (smooth cutoff on a compact support with even extension; standard construction),
and g itself belongs to the second choice of W (even, smooth, compactly supported).
The first choice (even Schwartz with compactly supported Fourier transform) is also
nonempty: for an even C∞
c
function g, its Fourier transform (under the D6 convention
ˆg(y) =
∫︁
g(x)e−ixy dx registered in 7.2.5) is an even Schwartz function, and by Fourier
inversion (with normalization constants handled according to D6), the Fourier transform
38


<!-- page 39 -->

of ˆg equals 2πg (since g is even), which has compact support; hence ˆg belongs to the first
choice. The verification uses only standard Paley–Wiener-type facts and does not depend
on zero data. The final choice of W is fixed in the second layer; this item settles the risk
that “W is empty, so the criterion is suspended.”
7.2.2
D3: Structural Verification of Finite Support on the Prime Side
D3 requires the support and truncation method of the prime-side sum ∑︁
n≥1 Λ(n)/√n[f(log n)+
f(−log n)]. The compatibility entry verifiable in the first layer is: for fixed f, this sum
has only finitely many nonzero terms. If supp f ⊂[−A, A], then f(log n)̸ = 0 requires
n ≤eA, and f(−log n)̸ = 0 requires n ≤eA; hence the indices of nonzero terms satisfy
n ≤eA, which is finite. When truncation is taken as n ≤Np, the relation Np = eA (or
registered as Np = ⌈eA⌉) makes the truncated sum equal to the full sum. This verification
is structural and involves no numerical values. The coupling parameter between D3 and
D5 (the relation between Np and T) is registered in 7.2.5.
7.2.3
D2 and D5: Calibration Readings of Zero Counting
D2 requires that the zero sum ∑︁
ρ h(γρ) be understood under the symmetric truncation
| Im ρ| ≤T. The compatibility entry verifiable in the first layer is: for every finite T, the
truncated sum is a finite sum. This is guaranteed by the fact that ζ has only finitely
many zeros in any compact region (ζ is entire and its zero set is discrete), a standard
fact not proved here. As calibration readings, register the readings of the zero-counting
function N(T) at several values of T according to the machine-check protocol, to fix the
starting data for the discussion of “existence of the limit as T →∞” in D5.
T
10
14
15
20
25
30
40
50
75
100
N(T)
0
0
1
1
2
3
6
10
18
29
Table 6: N(T) calibration readings (machine-check numerical readings, not a proof)
The imaginary parts of the first six zeros are:
14.134725, 21.022040, 25.010858,
30.424876, 32.935062, 37.586178. Registration note: this table is a structural-layer cali-
bration reading, not a ledger table of Chapter 5, and does not backfill any ledger table.
According to the reproducibility lock registration of Appendix G: the zero counts and
imaginary-part readings are independently recomputed from the defining equation of ζ
by a standard zero-counting program; the algorithm class and precision parameters are
registered with the series execution record; the readings are consistent with standard
published zero tables. This table verifies the compatibility entry that the D2 truncation
is finite for every finite T, and provides an anchor for the D5 limit discussion; it does not
prove the asymptotics of the zero-counting function, does not settle statements related
to the Riemann hypothesis, and does not enter any proof chain.
7.2.4
D4:
First-Layer Collapse Verification of the Connecting Homomor-
phism
D4 requires δ to be defined as the connecting homomorphism in the long exact sequence
δ : Hn(Cone(f)) →Hn+1(X•). The compatibility entry verifiable in the first layer is a
negative settlement, whose argument must first be layered in terminology: the homology
39


<!-- page 40 -->

group H0 = ker ε/ im ι is a direct product of the complex axiom (d2 = 0), not a conse-
quence of a long exact sequence; a long exact sequence is the product of the homology
functor applied to a short exact sequence of complexes 0 →C′ →C →C′′ →0; the
connecting homomorphism δ is the connecting homomorphism of the long exact sequence
induced by the mapping cone Cone(f) of a morphism of complexes f : X• →Y •. The
complex C of Chapter 1 is a single three-degree complex; it is neither an intermediate
term of any short exact sequence, nor does it contain a morphism f between complexes,
so Cone(f) and δ have no objects in the first layer. In other words, “δ reproduces the ex-
plicit formula” has no object to collapse to in the first layer, and the substantive content
of D4 necessarily belongs to the second layer. The role of this verification is to prevent
misreading the definition of the first-layer homology group as the scope of δ, and to make
the object to be constructed in D4 precise: the second layer must provide a genuine
second-order cone complex Cone(f) and a source complex X•, so that the definition of δ
does not collapse.
7.2.5
D5 Parameter Relations and D6 Sign Normalization Registration
D5 requires fixing the relation between the zero truncation T and the prime-side trunca-
tion Np, as well as the order of taking limits. The first layer registers the following data
constraints: by 7.2.2, Np = ⌈eA⌉is determined by the endpoint A of the support of the
test function; by 7.2.3, the zero side contains N(T) terms under truncation T. The com-
patibility condition for the pairing is: at precision ε, the truncation error on the prime
side and the truncation error on the zero side are of the same order, which requires A
and T to be coupled through the error term; the specific coupling constant and the order
of limits (whether Np →∞first or T →∞first, or a joint limit) are not judged in the
first layer and are registered as data to be fixed in the second layer. Current registration
status: the joint scaling relation between T and Np is not fixed, and the order of limits
is not fixed.
D6 sign normalization registration: the Fourier transform is taken as ˆg(y) =
∫︁
g(x)e−ixy dx,
with inversion containing 1/(2π); the zero side of the explicit formula is written as
∑︁
ρ ˆg(ρ −1
2); the orientation of ι on the formal side, ι(ep) = [p] −[1], gives ρs(ι(ep)) =
Yps −1, corresponding to −(1 −p−s), that is, the negative sign in the shadow reading is
explained by the orientation of ι. Both sign conventions have been used in Chapters 3
and 4 and are summarized and registered here to prevent cross-chapter sign drift.
7.2.6
Summary
The compatibility verification results of D1–D6 as data: D1 nonemptiness, D3 finite
support, and D2 finite truncation hold in the first layer; D4 collapses in the first layer to
a negative settlement (no object to collapse to), and its substantive content belongs to
the second layer; the coupling parameters and limit order of D5 are not fixed, and the
sign normalization of D6 has been registered. Conclusion: the six data items have no
formal contradiction among them, and the data-side preparation of the “reproduction”
proposition has done all that the first layer can do; the construction side (X•, C, δ,
alignment of W) all still belongs to the second layer, and the status is consistent with
the registration of Chapter 6 and is not changed by this chapter.
40


<!-- page 41 -->

7.3
Prototype Rigidity Lemma: First-Layer Localization of X•
Realizability
The prototype of X• in Chapter 6 requires: the source side carries an A-action, the
differential is compatible with the multiplicative structure, and the generative gap is
preserved. This section proves a rigidity lemma that locates the exact meaning of “mul-
tiplicative compatibility” at “non-A-linear Leibniz-type compatibility,” so that the real-
izability problem of the prototype obtains precise obstacle coordinates. For this purpose,
first fix the abbreviation: for m ∈N+, write the deficit element
βm = [m] −[1].
This abbreviation is used only in Chapter 7, and its expansion is always an integer-
coefficient combination of the free basis of A.
Lemma 7.1 (Rigidity lemma). Let X be any A-module, and let ι : X →A be an
A-linear map with ει = 0 (that is, im ι ⊂I = ker ε). If the set {βp : p ∈P} is contained
in im ι, then im ι = I, and hence any complex with ι as differential and A as the degree-0
object has H0 = 0.
Proof. By Proposition 3.3(i), the A-submodule A · {βp : p ∈P} equals I. If every
βp ∈im ι, then I = A · {βp : p ∈P} ⊂im ι (since im ι is an A-submodule); also im ι ⊂I.
Hence im ι = I. Therefore H0 = ker ε/ im ι = I/I = 0. QED.
Corollary 7.2. If the generating set in Lemma 7.1 is replaced by the composite deficit
set {βc : c composite}, the conclusion is unchanged: I = A · {βc : c composite}. Hence
any A-linear differential whose image contains all prime deficit generators or all composite
deficit generators must have image I, and H0 must be trivial.
Proof. First use the single-factor case of Lemma Three to give an identity. For any
a, n ∈N+, from [a][n] = [an] we get
[a]([n] −[1]) = [an] −[a],
that is,
[a]βn = βan −βa.
This identity is the direct expansion of the multiplicative identity ([m] −[1])([n] −[1]) =
βmn −βm −βn in the single-factor case and does not depend on induction. Taking a = p
and n = p2 (for any prime p), we get
[p]βp2 = βp3 −βp,
that is,
βp = βp3 −[p]βp2.
The indices p3 and p2 on the right-hand side are both composite, so every prime deficit
element βp belongs to the A-module A · {βc : c composite}. On the other hand, I as a
Z-module has {βn : n ≥2} as a basis (Lemma Two): the composite-index basis elements
are themselves generators, and the prime-index basis elements have just been proved to
be A-combinations of generators; hence I ⊂A · {βc : c composite}; the reverse inclusion
follows directly from each βc ∈I and the fact that I is an ideal. Thus I = A · {βc :
c composite}. Finally, by the same argument as in Lemma 7.1 (the image of an A-linear
map is an A-submodule), any A-linear differential containing all prime or all composite
deficit generators has image I, and H0 is trivial. QED.
41


<!-- page 42 -->

Remark (comparison with Proposition 3.3). The constraint of Lemma 7.1 is “A-linear
+ image contains all prime deficit generators”; the complex of Chapter 2 is precisely an
instance of abandoning A-linearity while retaining all prime generators, and its H0 is
nonzero (Lemma Two). Therefore the complex of Chapter 2 is a Z-linear off-line instance
on the boundary of the constraint space of Lemma 7.1: it shows that the incompatibility
between “multiplicative action” and “generative gap” holds only within the A-linear
category, and the Leibniz-type compatibility of the prototype is the precise response to
this incompatibility. This comparison links Proposition 3.3 of Chapter 3, the prototype
of Chapter 6, and Lemma 7.1 into the same logical chain: Proposition 3.3 gives the
trivialization of A-linear closure, Lemma 7.1 and Corollary 7.2 give the general rigidity
of this trivialization for any A-module source and two types of generating sets, and the
complex of Chapter 2 gives the boundary instance. Corollary 7.2 also shows that the root
of rigidity is not the special nature of prime indices, but “whether the deficit element set
is sufficient to A-generate the augmentation ideal”—even the composite index set does
not preserve the gap.
The direct consequence of the rigidity lemma is: if “differential compatible with multi-
plication” in the prototype of Chapter 6 is read as “A-linear,” then the prototype is incom-
patible with “preservation of the generative gap,” and its realizability is zero. Therefore
the multiplicative compatibility of the prototype must be read as a weaker Leibniz-type
(derivation-type) compatibility: a graded identity such as ι(xy) = x·ι(y)+(−1)|y|ι(x)·y,
or equivalently, X• should be conceived as a DG-type object with multiplicative struc-
ture rather than an A-module chain complex. The first-layer complex has already realized
the Z-linear shadow of this prototype (all proved conclusions of Chapters 2 and 3); the
rigidity lemma shows that the upgrade from the shadow to the prototype is not a re-
finement within the same category, but a change of category—this is exactly compatible
with the registration in Chapter 6 that “the choice of candidate carrier is a stance”:
Candidate One is the multiplicative motivization stance, and the rigidity lemma shows
that this motivization must land on Leibniz compatibility rather than module linearity,
thereby making the “multiplicative motivization obstacle” of Candidate One more precise
from “not constructed in the literature” to “a non-A-linear multiplicatively compatible
structure must be constructed.”
Epistemic status: Lemma 7.1 and Corollary 7.2 belong to the proved layer (the former
uses only Proposition 3.3(i), and the latter uses Lemma Two and the single-factor iden-
tity of Lemma Three). The two registrations obtained from them belong to open-node
coordinate updates: first, the obstacle to the realizability of the X• prototype is pre-
cisely located as “the existence of a non-A-linear multiplicatively compatible structure,”
rather than the general “absence of a triangulated carrier”; second, the multiplicative
motivization obstacle of Candidate One obtains the above precise form. The existence of
the prototype is still not claimed.
7.4
Registration of the Series Transmission Chain
The handover between this paper and the other installments of the series is registered in
two tables according to the symmetry of the reconciliation interface: Table 7-2 registers
consumption, and Table 7-3 registers delivery. Together the two tables make every cross-
installment input and output traceable and reconcilable.
42


<!-- page 43 -->

Operationalized
deliverable of
previous work
Operationalized form
Consumption point in this pa-
per
Status
Registration certificate of number-
theoretic truncation coordinates
Formal translation
dictionary
of cohomology notation: map-
ping cone, long exact sequence,
connecting homomorphism
Introduction (open-status decla-
ration), §4.5 alignment table, §6.3
criterion
D4
scope,
§7.2.4
(col-
lapse verification)
Consumed
(notation
layer);
carriers
required
by
the
dictionary
are
registered as second layer
Four positions of the registration
dictionary (source side / member-
layer boundary / residue / coho-
mology notation)
Four reconcilable positions plus
reading rules
§4.5 alignment table,
§7.2 (this
chapter), Chapter 8 debt coordi-
nates
Source
side
and
coho-
mology
notation
closed;
member-layer
boundary
is a structural-layer read-
ing; residue absent
Series layer discipline (proved layer
/ structural-layer readings / open
nodes do not upgrade one another)
Three-layer labeling and read-
ing rules R1–R7
Discipline
throughout
the
text
(end of introduction, §3.6, §4.6,
§5.1, §7.1, Chapter 8)
Inherited as internal dis-
cipline of this paper
Literature coordinates of candidate
carriers
(Deninger,
Lichtenbaum,
Connes)
Neutral presentation of three
candidates plus structural ob-
stacles
§6.4, §7.3 (precise multiplicative
motivization obstacle)
No
side
chosen;
stance
differences registered
Table 7: Registration of the series consumption transmission chain
Operationalized
deliverable of
this paper
Operationalized form
Consumption point in
subsequent installments
Status
Executable specification and ex-
ecution
readings
of
Criterion
Four
§5.3.4
specification;
Tables
5-3
and 5-4 (including multiplication-
preservation verification and three-
tier coverage matrix)
Subsequent
machine-check
install-
ments directly reuse the specification
and seeds; new-window readings are
registered in new tables
Delivered
First-layer compatibility verifi-
cation readings of D1–D6
§7.2 (W nonempty, D3 finite sup-
port,
D2
finite
truncation
hold;
D4 collapse localization; D5 to be
fixed; D6 registered)
Second-layer startup input: no formal
contradiction on the data side, con-
struction side all to be built
Delivered
(coordi-
nate level)
Prototype rigidity lemma and
Leibniz-compatibility
obstacle
coordinates
Lemma 7.1, Corollary 7.2, remark
in §7.3
Candidate-carrier
evaluation
input:
the multiplicative motivization obsta-
cle is made precise as the existence of a
non-A-linear multiplicatively compati-
ble structure
Delivered
(coordi-
nate level)
N(T ) calibration readings
Table
7-1
(including
registration
note)
D2/D5 data anchor
Delivered
(calibra-
tion level)
Gap declaration between Crite-
ria Three and Four
Criterion Three is a defining verifi-
cation; Criterion Four does not set-
tle second-layer debts
Subsequent installments must not in-
fer theorems from ledger readings in
reverse
Delivered
Table 8: Registration of the series delivery transmission chain
Registration notes. First, all dependencies of this paper on previous works are oper-
ationalized: notation, positions, discipline, literature coordinates, without any unproved
proposition of previous works; the proof burden of previous works does not transfer with
the transmission chain. Second, the closure status of each item in the transmission chain
is consistent with the corresponding chapter of this paper: for entries registered as open
in this paper (residue, analytic functorial connection, X•, δ), the status of previous works
does not change that registration. Third, all deliverables from this paper to subsequent
works are at the coordinate or specification level and do not constitute an advance pay-
ment of conclusions of subsequent installments. Fourth, the two tables themselves are
registration-layer statements and do not constitute any restating proof of previous or
subsequent works.
7.5
Update of Debt Coordinates
Relative to the registration of Chapter 6, this chapter updates four coordinates; the rest
are unchanged.
First, Criterion Four is upgraded from a descriptive clause to an executable specifica-
tion and is executed according to the specification (Tables 5-3 and 5-4, Chapter 5), and
its epistemic status is unchanged: formal-layer implementation consistency verification.
Second, the data compatibility verification of D1–D6 completes the part judgeable in the
43


<!-- page 44 -->

first layer (§7.2), with the conclusion that the data have no formal contradiction; the
construction side all still belongs to the second layer. Third, the obstacle to the realiz-
ability of the X• prototype is precisely located by the rigidity lemma as the existence of a
non-A-linear multiplicatively compatible structure (§7.3); the multiplicative motivization
obstacle of Candidate One obtains the same precise form, and through the remark is
linked with Proposition 3.3 and the complex of Chapter 2 into the same logical chain;
the existence of the prototype is not claimed. Fourth, the series transmission chain com-
pletes operationalized registration (Tables 7-2 and 7-3), with bidirectional reconciliation
of consumption and delivery.
Unchanged items: the residual position remains absent; the analytic functorial con-
nection still belongs to the second layer; the substantive definition of δ belongs to the
second layer; the registration of the circularity risk of Candidate Three is unchanged; the
task boundary of the third layer is unchanged.
8
Delivery Conclusions and Debt Coordinates
8.1
Scope and Judgment Standards of This Chapter
This chapter introduces no new mathematical theorems and makes no claim of resolution
for the second or third layer.
The function of this chapter is to register the content
already delivered in the first seven chapters according to the three-layer labeling: proved
layer, structural-layer readings, open nodes; and to give debt coordinates according to
the alignment table of Chapter 4 and the updates of Chapter 7. The judgment standards
are as follows. Proved-layer statements must be borne by proofs in the whole text, and
must not depend on analytic input, on the machine-check ledger, or on the choice of
candidate carrier. Structural-layer readings are only positive positional correspondences
between formal objects and analytic objects, do not constitute analytic theorems, and
do not establish functorial connections. Open nodes only register the reconcilable form
of tasks and candidate obstacles, and do not settle survival criteria. The three layers do
not upgrade one another.
The derivation chain of this chapter is registered in the following order: complex con-
struction and homology computation; connection of multiplicative structure and charac-
terization of generative deficit; valuation shadow and direct sum decomposition; finite-
window implementation verification and execution of Criterion Four; precise formulation
of open nodes, first-layer compatibility verification, and prototype rigidity localization;
registration of the series transmission chain. Each step indicates its premises and bound-
aries and does not repeat previous proofs. This chapter uniformly replaces the chapter
“Delivery Conclusions and Debt Coordinates” in the assembly draft (that chapter appears
twice in the assembly text), and this version is the only valid version.
8.2
Delivery List of the Proved Layer
First, complex and homology. Let A be the monoid ring of the multiplicative monoid
N+, with A having [n] (n ∈N+) as a free Z-basis, and multiplication given by the linear
44


<!-- page 45 -->

extension of [m][n] = [mn]. Let X be the free abelian group with basis ep (p ∈P, P the
prime set). Define ι(ep) = [p] −[1], ε([n]) = 1, and extend Z-linearly. Then ε ◦ι = 0, and
ι is injective; the complex
0 →X →A →Z →0
satisfies the complex axioms. Its homology groups are: H1 = 0; H−1 = 0; H2 = 0;
H0 = ker ε/ im ι has
{[c] −[1] : c composite}
as a Z-basis, where composites are defined by c ≥2 and c not prime. This conclusion is
borne by Lemma One and Lemma Two. Boundary: only the free Z-basis property of A
and the surjectivity of ε are used; the multiplicative action of A is not involved.
Second, multiplicative structure and generative deficit. Proposition 3.1 gives the Z-
algebra isomorphism
φ : A →Z[xp : p ∈P],
φ([n]) =
∏︂
p∈P
xvp(n)
p
.
Lemma Three gives the multiplicative identity
([m] −[1])([n] −[1]) = ([mn] −[1]) −([m] −[1]) −([n] −[1]).
Corollary 3.2 gives that the composite index set is closed under multiplication, and that
the product of composite deficit elements belongs to the Z-submodule generated by com-
posite deficit elements. Proposition 3.3 gives the contrast: let I = ker ε be the augmenta-
tion ideal; then I as an A-module is generated by {[p] −[1] : p ∈P}; if the source side is
taken to be a free A-module and an A-linear differential is taken, then the image is I and
H0 is trivialized to zero; the Z-linear version has nonzero H0, and its composite-index
basis measures precisely the gap between A-module generation and Z-module generation.
Boundary: Proposition 3.3 does not claim that H0 has a natural A-module structure; on
the contrary, the nonvanishing of H0 is a measure of the absence of A-module structure.
Third, valuation shadow. Let Rform be the free Z-module with basis Yn (n ∈N+) and
multiplication YmYn = Ymn. For a nonnegative integer s, define the Z-linear map
ρs : A →Rform,
ρs([n]) = Y s
n
(understood as Yns in the multiplication of Rform, with the convention 1 when s = 0); ρs
is a Z-algebra homomorphism. Lemma Four gives: ρ0 = ε; for every prime p,
ρs(ι(ep)) = Yps −1,
which is isomorphic to −(1 −p−s) at the level of multiplicative monomials, with the sign
difference explained by the orientation of ι. Boundary: ρs does not descend to a map on
H0; when s = 0, ρ0 is not injective; when s ≥1, ρs is a Z-module injection on A, but does
not extend to an injection on H0, nor does it constitute a channel for reverse inference
from analytic facts to algebraic conclusions.
Fourth, direct sum decomposition. Define Λform(n) = k when n = pk (p prime, k ≥1),
and 0 otherwise; define the Z-linear map
λ : ker ε →Z,
λ([n] −[1]) = Λform(n).
45


<!-- page 46 -->

Let Cpp = {pk : p ∈P, k ≥2}, and let Crest be the set of composite indices outside the
nontrivial prime powers; let K = ker λ ∩H0. Lemma Five gives the Z-module direct sum
decomposition of H0:
H0 = K ⊕
⎛
⎝⨁︂
n∈Cpp
Z([n] −[1])
⎞
⎠,
where K has {[c] −[1] : c ∈Crest} as a Z-basis.
This decomposition uses only the
zero/nonzero pattern of λ on the composite-index basis of H0, and does not depend
on the specific positive values of Λform. Boundary: λ is not A-linear; K is not an A-
submodule of H0; Cpp does not contain p1; Λform(pk) = k differs from the analytic von
Mangoldt weight log p.
Fifth, finite-window implementation verification and execution of Criterion Four. Cri-
teria One to Three are rerun with dual-channel exact integer rank (Table 5-3), and all
three parameter points pass; Criterion Three verifies implementation consistency of a
defining identity, not mathematical content. Criterion Four is executed according to the
executable specification in 5.3.4: under the window N = 1000, the 40 formal identities,
20 multiplication-preservation verifications, and 32 sign identities of Criterion Four a all
pass; Criterion Four b passes all 12937 verification groups in three tiers under the window
N = 200 (Tables 5-3 and 5-4). Ledger Tables 5-1 and 5-2 are historical raw records and
are not modified; new results are registered in new tables. Machine checking does not
bear proof.
Sixth, first-layer follow-up of open nodes. Chapter 6 registered the X• prototype and
D1–D6 as open nodes; Chapter 7 completes three follow-ups within their first-layer scope:
data compatibility verification of D1–D6 (W nonempty, D3 finite support, D2 finite trun-
cation hold; D4 collapses to a negative settlement and is distinguished by terminology
layering from the definition of homology groups; D5 parameter relations to be fixed; D6
signs registered); the prototype rigidity Lemma 7.1 and Corollary 7.2, together with the
comparison remark with Proposition 3.3 and the complex of Chapter 2 (any A-linear
differential containing all prime or all composite deficit generators must trivialize H0,
so multiplicative compatibility must be non-A-linear Leibniz-type compatibility, and the
complex of Chapter 2 is a Z-linear off-line instance on the boundary of this rigidity con-
straint); bidirectional operationalized registration of the series transmission chain (Tables
7-2 and 7-3). These follow-ups do not change the open status of the open nodes; they
only update their coordinates.
Seventh, neutral presentation of candidate carriers and stance registration. Deninger’s
program (multiplicative motivization; the obstacle is made precise by the rigidity lemma
as the existence of a non-A-linear multiplicatively compatible structure), Lichtenbaum’s
Weil-´etale cohomology (growth control and d log construction not closed), and Connes’s
spectral realization (circularity risk) are presented symmetrically, without choosing sides.
8.3
Structural-Layer Readings and Formal Shadows
There are three shadows already established on the formal side: the formal counterpart
of the local-factor deficit
ρs(ι(ep)) = Yps −1;
the formal correspondence of the augmentation as the shadow at s = 0, ρ0 = ε; and
the direct sum decomposition of H0, in which nontrivial prime-power indices give a free
46


<!-- page 47 -->

complement and non-prime-power composite indices generate K.
The analytic-side positional correspondences are stated only positively. The support
of the von Mangoldt expansion of log ζ(s) for Re s > 1 is the set of all prime powers
(including p1); the nonzero support of λ on the formal side is the set of nontrivial prime
powers (not including p1). The two are adjacent in position on the prime-power family,
and the index boundary and weights are not completely identical. “Prime-power tail” is
only a colloquial expression for positional correspondence of index families. The N(T)
readings of Table 7-1 are structural-layer calibration readings, registered according to
Appendix G, used as data anchors for D2/D5, and do not constitute analytic theorems.
Summary of reading rules: proved formal-layer conclusions may be read positively as
analytic-side positional correspondences, and reverse inference is forbidden; ρs does not
descend to a map on H0; λ is Z-linear rather than A-linear; K is not the residue; the
direct sum decomposition is at the Z-module level; the residual position is registered as
absent.
8.4
Debt Coordinates
Source side (prime generator structure): realized by X, ep, and ι(ep) = [p] −[1], with ρs
giving a formal shadow at the generator level. Layer proved; debt closed.
Member-layer boundary (irreversible failure at the convergence boundary): carried by
the composite-index basis of H0 and the direct sum decomposition of λ. Layer: structural-
layer reading. Debt attribution: formal-side shadow established; analytic functorial con-
nection still belongs to the second layer.
Residue (zero-sum terms of the explicit formula): no counterpart at this layer, regis-
tered as absent. K is the kernel of λ, not the residue. Debt attribution: all debts of the
second layer.
Cohomology notation (H0, H1): H0 is a free abelian group with composite indices as
a basis, and H1 = 0. Layer proved; debt closed.
Open-node debts are listed separately, with coordinates updated by Chapter 7: the
multiplicative/DG prototype of X• has not yet been constructed, and its realizability
obstacle has been precisely located as the existence of a non-A-linear Leibniz-compatible
structure; the connecting homomorphism δ has not yet been defined, D4 collapses in the
first layer to a negative settlement, and its substantive definition belongs to the second
layer; the alignment of the test function space W with the formal layer has not yet been
established; D1 nonemptiness, D3 finite support, and D2 finite truncation have been
verified; D5 coupling parameters and limit order are to be fixed; D6 signs have been
registered; the construction side of the reconcilable criteria D1–D6 of Chapter 6 has not
yet been verified; the choice among the three candidate carriers has not yet been decided.
The independent construction of the third layer does not depend on the second-layer
stance, but the choice of Candidate Three will affect its executability.
8.5
Epistemic Status, Risks, and Limitations
Determinately valid parts include: Lemmas One through Five; Propositions 3.1 and 3.3;
Lemma 7.1 and Corollary 7.2 and the comparison remark in §7.3; the dual-channel re-
run of Criteria One through Three and the specification-based execution of Criterion
Four in Chapter 5 (including multiplication-preservation verification and the three-tier
47


<!-- page 48 -->

coverage matrix); the datified statements D1–D6 of Chapter 6; the compatibility verifica-
tion, rigidity localization, and bidirectional transmission-chain registration of Chapter 7.
These conclusions depend only on the free basis property of the monoid ring, ring homo-
morphisms, direct sum decompositions, Z-linear functions, the standard formulation of
the explicit formula, and exact integer computation, and do not depend on second-layer
constructions or candidate choices.
Parts awaiting verification include: whether a non-A-linear Leibniz-compatible struc-
ture exists, that is, the substantive realizability of the X• prototype; whether δ can be
defined in some triangulated category and reproduce the zero side of the explicit formula
under D1–D6; whether Candidate One can construct the above multiplicatively compat-
ible structure; whether Candidate Two can produce a δ aligned with the zero side rather
than only with special values. These are not settled in this paper.
Potential defects and risks are as follows. First, the Leibniz compatibility requirement
in the X• prototype may still be too strong; this paper only claims that it is a precise
obstacle coordinate beyond A-linearity, not that it is satisfiable. Second, if D4 requires
that the value of δ on cohomology classes of the cone complex be pointwise equal to
the zero sum, the criterion may be too strong to be realizable; equality at the pairing
level is a more realistic version, but this paper does not weaken it in advance. Third,
Criterion Three is an implementation verification of a defining identity and cannot claim
the discovery of a new homological relation. Fourth, ρs does not descend to a map on
H0; λ is not A-linear; K is not the residue; Cpp does not contain p1; the Λform weight
differs from the analytic weight; ignoring these boundaries produces undefined operations
or overinterpretation. Fifth, the circularity risk of Candidate Three is a division-of-labor
conflict rather than a logical contradiction, and is not upgraded to a negation. Sixth,
the machine-check ledger serves only finite-window implementation consistency and does
not bear proof. Seventh, N(T) in Table 7-1 is a numerical calibration reading, registered
according to Appendix G and checked against standard published values; its role is limited
to a data anchor and it does not enter the proof chain.
In summary, the algebraic layer of first-layer carrier existence has been closed and
extended: complex axioms, homology computation, connection of multiplicative struc-
ture, valuation shadow, direct sum decomposition, finite-window implementation verifi-
cation, execution of Criterion Four (including multiplication preservation and the cover-
age matrix), prototype rigidity localization, D1–D6 data compatibility, and bidirectional
transmission-chain registration all have clear bases. The second layer is not settled: X•,
the triangulated category, the connecting homomorphism, and the construction-side ver-
ification of D1–D6 still belong to open nodes, and the residue remains absent. The third
layer does not depend on the second-layer stance, but the choice of Candidate Three will
affect the executability of its independent construction. The proved layer, structural-
layer readings, and open nodes do not upgrade one another; formal shadows are read
only positively, and algebraic conclusions are not inferred in reverse from analytic facts.
Remark
The translation of this article was done by DeepSeek, and the mathematical modeling
and the literature review of this article were assisted by DeepSeek.
48


<!-- page 49 -->

References
[1] Apostol, Tom M. Introduction to Analytic Number Theory. New York: Springer-
Verlag, 1976.
[2] Titchmarsh, Edward C. The Theory of the Riemann Zeta-Function. 2nd ed., revised
by D. R. Heath-Brown. Oxford: Clarendon Press; New York: Oxford University
Press, 1986.
[3] Weil, Andr´e. “Sur les ‘formules explicites’ de la th´eorie des nombres premiers.” Com-
munications du S´eminaire Math´ematique de l’Universit´e de Lund, Supplementary
Volume, 1952, 252–265.
[4] Mac Lane, Saunders. Categories for the Working Mathematician. 2nd ed. New York:
Springer, 1998.
[5] Gelfand, Sergei I., and Yuri I. Manin. Methods of Homological Algebra. 2nd ed.
Berlin: Springer, 2003.
[6] Neeman, Amnon. Triangulated Categories. Princeton: Princeton University Press,
2001.
[7] Verdier, Jean-Louis. Des cat´egories d´eriv´ees des cat´egories ab´eliennes. Ast´erisque
239. Paris: Soci´et´e Math´ematique de France, 1996.
[8] Deninger, Christopher. “Some Analogies Between Number Theory and Dynamical
Systems on Foliated Spaces.” Documenta Mathematica, Extra Volume ICM I, 1998,
163–186.
[9] Lichtenbaum, Stephen. “The Weil-´Etale Topology on Schemes over Finite Fields.”
Compositio Mathematica 141, no. 3 (2005): 689–702.
[10] Connes, Alain. “Trace Formula in Noncommutative Geometry and the Zeros of the
Riemann Zeta Function.” Selecta Mathematica, New Series, 5, no. 1 (1999): 29–106.
[11] von Mangoldt, Hans. “Zu Riemanns Abhandlung ‘¨Uber die Anzahl der Primzahlen
unter einer gegebenen Gr¨osse’.” Journal f¨ur die reine und angewandte Mathematik
114 (1895): 255–305.
[12] Cartan, Henri, and Samuel Eilenberg. Homological Algebra. Princeton: Princeton
University Press, 1956.
[13] Hasse, Helmut. Vorlesungen ¨uber Zahlentheorie. Berlin: Springer-Verlag, 1950.
[14] K¨ahler, Erich. “Forme differenziali e funzioni algebriche.” Memorie della Reale Ac-
cademia d’Italia 3 (1932): 1–29.
[15] Serre, Jean-Pierre. “Faisceaux alg´ebriques coh´erents.” Annals of Mathematics, Sec-
ond Series, 61, no. 2 (1955): 197–278.
[16] Zhou, Changzheng, and Ziqing Zhou. “The Ladder of Truncation A: A Unified Cri-
terion for Hard Truncation, Soft Truncation, and Meta-Truncation.” Zenodo, 2026.
49


<!-- page 50 -->

[17] Zhou, Changzheng, and Ziqing Zhou. “The Ladder of Truncation B: The Paradigm
of Algebraic Hard Truncation.” Zenodo, 2026.
[18] Zhou, Changzheng, and Ziqing Zhou. “The Ladder of Truncation C: Spectral Gap
Preservation and Regularity Boundaries.” Zenodo, 2026.
[19] Zhou, Changzheng, and Ziqing Zhou. “The Ladder of Truncation D: An Introductory
Anatomy of Geometric Soft Truncation.” Zenodo, 2026.
[20] Zhou, Changzheng, and Ziqing Zhou. “The Ladder of Truncation E: Bookkeeping Re-
calculation of the Four-Dimensional Kakeya Combinatorial Ceiling.” Zenodo, 2026.
[21] Zhou, Changzheng, and Ziqing Zhou. “The Ladder of Truncation F: Meta Truncation
and the Three-Layer Rigid Architecture.” Zenodo, 2026.
[22] Zhou, Changzheng, and Ziqing Zhou. “The Ladder of Truncation G: Categorical
Unification.” Zenodo, 2026.
[23] Zhou, Changzheng, and Ziqing Zhou. “The Ladder of Truncation H: Residue as
Boundary.” Zenodo, 2026.
[24] Zhou, Changzheng, and Ziqing Zhou. “The Ladder of Truncation I: Application
Landscape and Open Boundaries.” Zenodo, 2026.
[25] Zhou, Changzheng, and Ziqing Zhou. “The Ladder of Truncation J: Failure of Injec-
tivity at the Budget Crossing.” Zenodo, 2026.
[26] Zhou, Changzheng, and Ziqing Zhou. “The Ladder of Truncation K: Adjoint Con-
struction of Coalescence and Splitting.” Zenodo, 2026.
[27] Zhou, Changzheng, and Ziqing Zhou. “The Ladder of Truncation L: The Riemann
Hypothesis as a Truncation Coordinate at the Number-Theoretic Layer.” Zenodo,
2026.
[28] Zhou, Changzheng, and Ziqing Zhou. “The Ladder of Truncation M: Condi-
tional Bidirectional Theorem for Spectral Gap Closure and Singularity Formation—
Characteristic Transport Network Criterion for the Burgers Equation.” Zenodo,
2026. https://doi.org/10.5281/zenodo.23250760.
[29] Zhou, Changzheng, and Ziqing Zhou. “The Ladder of Truncation O: The Certified
Value of the Four-Dimensional Kakeya Second-Order Cauchy–Schwarz Bookkeeping
Is Exactly Two, and the Calibration of the Necessity of Third-Order Data.” Zenodo,
2026. https://doi.org/10.5281/zenodo.23258251.
[30] Zhou, Changzheng, and Ziqing Zhou. “The Ladder of Truncation P: Precision Loss of
Coarse-Grained Readings—Spectral Leakage Theorems for Markov Chain Aggrega-
tion and the Second-Order Certification Ceiling of Geometric Bookkeeping.” Zenodo,
2026. https://doi.org/10.5281/zenodo.23631561.
[31] Zhou, Changzheng, and Ziqing Zhou. “The Ladder of Truncation Q: Perturbation
Series as Truncation Coordinates—Spectral Relocation of Dyson Divergence and the
Fiber Ledger.” Zenodo, 2026. https://doi.org/10.5281/zenodo.23634736.
50


<!-- page 51 -->

Appendices
Compilation Principles and Inspection Framework
These appendices are compiled according to the layer discipline of the main text: the
proved layer, structural-layer readings, and open nodes do not upgrade one another. The
appendices register only objects, criteria, ledgers, and debt coordinates already used in
the main text; they introduce no new mathematical theorems, do not upgrade finite-
window implementation verification to proof, do not upgrade formal shadows to analytic
theorems, and do not upgrade obstacle descriptions of candidate carriers to proofs or
refutations of candidates.
The inspection framework is as follows. First, machine-check algorithms bear only
implementation-consistency verification; Criteria One through Three are independently
borne by the proofs of Chapters 2 and 3 of the main text; Criterion Four performs only
formal-layer verification and does not verify analytic convergence, does not verify func-
toriality, and does not settle second-layer debts. Second, exact integer rank uses exact
integer or rational arithmetic and is not replaced by the numerical rank of a floating-point
singular value decomposition. Third, the equality between quotient rank and composite
count in Criterion Three is an implementation verification of a defining identity, not a
new mathematical theorem. Fourth, ledger historical records are not modified; new pa-
rameter points or new criterion results are registered in new tables. Fifth, the notation
table registers only objects actually used in the main text; the square of the augmen-
tation ideal is registered in this layer only as a definition, and its quotient is not used
as a proved object or reading carrier. Sixth, the reproducibility lock registers execution
environment, dependency versions, deterministic enumeration parameters or sampling
parameters, protocol version, and ledger number, and does not prefill version numbers
that have not been verified by execution.
Appendix A: Description of Machine-Check Algorithms
This appendix gives the key algorithm descriptions for finite-window verification and does
not give code implementations. All computations use exact integer or rational arithmetic;
floating-point singular value decomposition is not used. The input is a truncation bound
N ≥2.
A.1 Matrix construction. Let AN have coordinate order [1], [2], . . . , [N]; let XN have
coordinate order given by the increasing order of primes not exceeding N. εN is the
all-ones row vector of length N. ιN is an N × π(N) integer matrix: for the j-th prime
p, the j-th column has +1 in row p, −1 in row 1, and 0 elsewhere. π(N) denotes the
number of primes not exceeding N.
A.2 Criterion One, complex axiom criterion. Compute the integer matrix product
εNιN and check that all its entries are zero. Since εN is all ones and each column of ιN
has +1 in row p and −1 in row 1, each column product is 1 −1 = 0, so this criterion
should pass for every N. Criterion One verifies only whether εN and ιN are constructed
according to the protocol.
A.3 Criterion Two, injectivity criterion. Compute the exact integer rank of ιN and
check that it equals π(N). The exact integer rank algorithms are described as follows.
Algorithm One, integer row echelon form: select a nonzero pivot column by column;
51


<!-- page 52 -->

swap the pivot row to the current row; perform integer row operations on the rows
below the pivot so that the entries below the pivot column become zero; record the
number of nonzero rows.
Algorithm Two, Smith normal form: perform integer row
and column elementary operations on the integer matrix to obtain a diagonal form; the
number of nonzero diagonal entries is the rank. Neither algorithm introduces floating-
point tolerance. The protocol still executes exact integer rank, in order to verify whether
the implementation is constructed according to the column structure; the analytical basis
for column linear independence is: if ∑︁bp colp = 0, then for each prime p ≥2, row p
gives bp = 0, so the rank is π(N).
A.4 Criterion Three, quotient structure criterion. Compute the quotient rank qN =
N −1 −rank ιN; compute the composite count cN = N −1 −π(N); check qN = cN.
It must be clear that: when Criterion Two passes, rank ιN = π(N), so qN = cN is a
defining identity, not a new mathematical theorem.
Criterion Three verifies whether
dim ker εN, rank ιN, and the composite count are computed according to the protocol in
the implementation and satisfy this identity; it does not provide new content about the
infinite complex H0, nor does it constitute an independent proof of Lemma Two of the
main text.
A.5 Criterion Four, optional formal verification. When Criterion Four is executed, its
results are registered in a new table and are not merged into Table B-1. Criterion Four a,
generator shadow verification: draw a prime sample Psample and an integer sample Ssample,
with samples and sampling method registered in the ledger; for each p and s, verify in
the formal monomial ring that ρs(ι(ep)) equals Yps −1. By the definition in the main
text, ρs([n]) = Yns and ι(ep) = [p] −[1], so the right-hand side is given directly by the
definition. If the formal monomial reading is also enabled, one may read Yps as p−s and
use exact rational numbers to verify that p−s −1 = −(1−p−s); this identity is a symbolic
identity and verifies only the consistency of signs and orientation in the shadow reading.
When s = 0, ρ0 is not injective; when s ≥1, ρs is a Z-module injection on A, but does not
descend to a map on H0. Criterion Four a does not verify the injectivity of ρs and does
not infer formal-layer conclusions from analytic facts. Criterion Four b, numerical shadow
verification of the direct sum decomposition: on the composite-index basis of the finite
window H0,N, take a small-coefficient combination x = ∑︁ac([c] −[1]), with coefficients
taken from a fixed small integer set and the sampling method and seed registered in the
ledger, or use deterministic enumeration; compute λN(x) = ∑︁acΛform(c); according to
the index-set decomposition, let projK x be the coefficient sum over Crest,N and projP x
the coefficient sum over Cpp,N; verify x = projK x + projP x, λN(projK x) = 0, and
λN(projP x) = λN(x). This verification uses only the basis partition of H0,N and the
integer values of λN, and involves neither floating point nor analytic objects. Criterion
Four b does not claim that KN is the residue, nor that the direct sum decomposition is
an A-module decomposition; λN is a Z-linear function, not A-linear.
A.6 Stop-loss and registration. If any criterion fails, stop immediately; for the same
fault, retry twice and then stop-loss; the number of retries and the stop-loss result are
registered in the ledger. Different parameter points construct matrices independently and
execute independently, without reusing intermediate states across parameter points. The
samples, coefficient sets, sampling seeds or deterministic enumeration parameters, and
execution environment of Criterion Four are registered in the corresponding new tables;
readings of unregistered samples do not enter the ledger.
52


<!-- page 53 -->

Appendix B: Raw Machine-Check Ledger and Assembly Events
This appendix does not cite external data sources. Table B-1 contains deterministic com-
putation results for finite windows and serves only implementation-consistency verifica-
tion; it does not support any theorem statement; the validity of theorems is independently
borne by the proofs of Chapters 2 and 3 of the main text. Table B-1 has the same source
as Table 5-1 of the main text, with appendix numbering B-1; Table B-2 has the same
source as Table 5-2 of the main text, with appendix numbering B-2.
Parameter
point N
π(N)
max |d2|
rank ιN
dim ker εN
Quotient
rank
Composite
count
Three
criteria
200
46
0
46
199
153
153
All pass
500
95
0
95
499
404
404
All pass
1000
168
0
168
999
831
831
All pass
Table 9: Raw readings at three parameter points
Item
Content
Event type
Assembly-layer inconsistency, not a mathematical defect
Fault manifestation
In the first execution, the prime-set truncation was inconsistent
with the integer truncation; the quotient rank and the
composite count did not match
Interception mechanism
Criterion Three automatically intercepted; execution terminated;
no theorem-level conclusion was produced
Corrective action
The prime set was taken to be all primes from 1 to N, and the
execution was rerun
Rerun result
All three parameter points passed, see Table B-1
Registration reason
The event occurred outside the proof text and inside the protocol;
inconsistency within the protocol must not leave a trace in the ledger
as a theorem
Stop-loss rule verification
For the same fault, retry twice and then stop-loss; this event
closed within the first retry
Table 10: Assembly event registration
Ledger status: the passing items are that all three parameter points pass; the assembly
event item has been closed; the number of absent items is zero.
The ledger discipline rules are as follows. First, Tables B-1 and B-2, as historical raw
records, are not modified; failure records are not deleted, and the assembly event is not
rewritten as a theorem. Second, execution results for new parameter points or Criterion
Four are always registered in new tables, such as Table B-3 and later, and are not merged
into Table B-1, nor used to backfill historical tables. Third, when the protocol version
changes, a new table is registered with the version noted; readings from different protocol
versions must not be mixed in the same table.
Fourth, the samples, coefficient sets,
sampling seeds or deterministic enumeration parameters, and execution environment of
Criterion Four are registered in the corresponding new tables; readings of unregistered
samples do not enter the ledger. Fifth, if any criterion fails, stop immediately; for the same
fault, retry twice and then stop-loss; the number of retries and the stop-loss result are
registered. Sixth, Table B-1 serves only constant-layer calibration and does not support
any theorem statement; protocol readings are not upgraded in reverse to proved-layer
conclusions.
53


<!-- page 54 -->

Appendix C: Numerical Comparison Table at Three Parameter
Points
This table is the compressed reconciliation version of Table B-1 and serves one-glance ver-
ification of the core calibration identity that quotient rank equals composite count. This
identity is the numerical shadow, within the truncated window, of the quotient-structure
assertion of Lemma Two in the main text; equality of shadows does not constitute proof,
and the proof is borne by the main text.
N
π(N)
N −1 −π(N)
Composite count
not exceeding N
Identity
verification
200
46
153
153
Pass
500
95
404
404
Pass
1000
168
831
831
Pass
Table 11: Comparison of quotient rank and composite count
Note: dim ker εN = N −1 is given directly by the fact that the rank of εN is 1; the
quotient rank equals dim ker εN −rank ιN, that is, N −1−π(N). The equality of the third
and fourth columns is not a numerical coincidence but a structural projection: composites
are precisely the remaining indices after deleting primes from n ≥2. This equality holds
only when Criterion Two passes, and its holding is an implementation verification of a
defining identity, not a new homological relation.
Appendix D: Notation and Symbol Table
Notations are divided into three layers, and cross-layer notations are not mixed. When
a proved-layer notation appears in a structural-layer reading, it is marked as a formal
shadow or positional correspondence and is not upgraded in reverse to a theorem.
54


<!-- page 55 -->

Notation
Meaning
Layer
[n]
Basis element of the monoid ring A, n ∈N+
Proved layer
A
Monoid ring of the multiplicative monoid N+, with [n] as a free
Z-basis
Proved layer
X
Free abelian group with basis ep (p ∈P )
Proved layer
ep
Basis element of X, read as the local-factor generator of the prime p
Proved layer
ι
Deficit differential, the Z-linear extension of ι(ep) = [p] −[1]
Proved layer
ε
Augmentation, the Z-linear extension of ε([n]) = 1
Proved layer
H0, H1, H−1, H2
Homology groups of the complex 0 →X →A →Z →0
Proved layer
βm
Abbreviation of the deficit element, βm = [m] −[1]; used only in
Chapter 7, with expansion an integer-coefficient combination of the
free basis
Proved layer
[c] −[1]
Free basis element of H0, c composite, c ≥2 and c not prime
Proved layer
φ
Z-algebra isomorphism, φ([n]) = ∏︁x
vp(n)
p
Proved layer
I
Augmentation ideal, I = ker ε
Proved layer
I2
Square of the augmentation ideal, I · I; in this layer only the
definition is registered, and the quotient of I2 is not used as a
proved object or reading carrier
Proved-layer definition, not
entering readings
Rform
Free Z-module with basis Yn (n ∈N+) and multiplication
YmYn = Ymn
Proved layer
ρs
Valuation shadow, ρs([n]) = Yns , s a nonnegative integer
Proved-layer formal definition
λ
Z-linear map, λ([n] −[1]) = Λform(n)
Proved-layer formal definition
Λform
Index-type weight, Λform(pk) = k, and 0 otherwise
Proved-layer formal definition
Cpp
Nontrivial prime-power index set, pk with k ≥2
Proved layer
Crest
Set of composite indices outside the nontrivial prime powers
Proved layer
K
Intersection of the kernel of λ with H0, with Crest as a Z-basis
Proved layer
Re s, ζ(s)
Complex function and convergence boundary
Structural-layer reading
von Mangoldt expansion
of log ζ(s)
Reading carrier of the analytic-failure sector
Structural-layer reading
Prime-power tail
Positional-correspondence expression between the formal-side Cpp
and the analytic-side prime-power support
Structural-layer reading
N(T )
Zero-counting function, carrier of the calibration readings in Table
7-1
Structural-layer calibration
reading
C, X•, Y •
Triangulated category and analytified objects
Open node
W
Test function space, the object to be fixed in D1
Open node
Cone(f), δ
Cone of a comparison map and connecting homomorphism
Open node
∑︁xρ/ρ
Template expression of the zero-sum term of the explicit formula
Open node
Table 12: Notation and symbol table
Reading discipline: when a proved-layer notation appears in a structural-layer reading,
it is marked as a formal shadow or positional correspondence; readings are not allowed
to upgrade in reverse to theorems. ρs does not descend to a map on H0; λ is not A-
linear; K is not the residue; Cpp does not contain p1; the weight of Λform differs from the
analytic von Mangoldt weight; the N(T) calibration readings serve only as data anchors
for D2/D5, are registered according to Appendix G, do not enter the proof chain, and do
not settle any zero-asymptotic statement.
Appendix E: Registration Dictionary Alignment Table
This table covers all positions of the registration dictionary and centrally marks debt
attribution. The layer labels are consistent with the alignment table of Chapter 4 of the
main text.
Dictionary position
Implementation or reading in this layer
Layer label
Debt attribution
Source side, prime
generator structure
Free abelian group X and basis elements ep,
entering the complex via ι(ep) = [p] −[1]; ρs gives
a formal shadow at the generator level
Proved
Closed
Member-layer boundary,
irreversible failure at the
convergence boundary
H0 has composite indices as a basis; the direct sum
decomposition of λ gives Cpp a free complement
and Crest the kernel K; reading: algebraic deficit
and analytic failure dwell in the same index sector
Structural-layer
reading, not an
analytic theorem
Formal-side shadow
established; analytic
functorial connection
belongs to the second layer
Residue, zero-sum terms of
the explicit formula
No counterpart at this layer, registered as absent;
K is the kernel of λ, not the residue
Absent
All debts of the second
layer
Cohomology notation, H0
and H1
H0 is a free abelian group with composite indices
as a basis, and H1 = 0
Proved
Closed
Table 13: Registration dictionary alignment table
55


<!-- page 56 -->

Reconciliation notes: the closure of the source-side and cohomology-notation rows
is borne by Lemma One and Lemma Two of the main text. The formal-side shadow
of the member-layer boundary row is borne by Lemma Four and Lemma Five of the
main text; this row remains a structural-layer reading, because Cpp and the analytic-side
prime-power support are only in positional correspondence, and the weights and index
boundaries are not completely identical; the analytic functorial connection still belongs
to the second layer. The residue row remains absent: the zero-sum terms of the explicit
formula have no formal object at this layer, and K cannot serve as the residue, because
K is generated by Crest indices, and its definition uses only the zero pattern of λ and does
not involve zero data.
Appendix F: Candidate Carrier Comparison Matrix
This table remains neutral and does not choose sides. The function of the matrix is
to compress the decision coordinates required for the second-layer choice into one table;
obstacle descriptions of candidates do not constitute proofs or refutations of candidates.
Dimension
Candidate One: Deninger’s
arithmetic program
Candidate Two: Lichtenbaum’s
Weil-´etale cohomology
Candidate Three:
Connes’s spectral
realization
Distance to source
side
Motivically close to the
multiplicative/DG source-side
prototype; the multiplicative language
of the Euler product is adjacent to the
language of Hasse–Weil-type trace
formulas
Medium; rigorous over finite fields,
with a chain of construction and
pairing evidence in the global Spec Z
version
Close; the spectral triple
gives spectral-side readings
of zeros and is adjacent to
the residual position
Core obstacle
Programmatic obstacle: the
Hasse–Weil-type trace formula has not
been established; multiplicative
motivization obstacle: how the
multiplicative action [m][n] = [mn] of
A is realized as a natural operation on
its leafwise reduced cohomology has
not been constructed in the existing
literature
d log and growth control on the
integral model; compatibility of
complex coefficients with the
topological entropy term is not closed;
whether it can produce a δ aligned
with the zero side of the Weil explicit
formula, rather than only with special
values, has not been demonstrated
The framework organizes
the spectrum by citing zero
data, which conflicts with
the third-layer division of
labor of independently
constructing without citing
zeros
Obstacle type
Missing program and unconstructed
multiplicative motivization
Growth control and unclosed d log
construction
Circularity risk
Impact on third
layer
Not presupposed; neutral impact
Not presupposed; neutral impact
If adopted, the
independence of the third
layer is structurally
threatened
Mutual
distinctness of
failure coordinates
Coordinate one
Coordinate two, not on the same axis
as coordinate one
Coordinate three, not on
the same axis as
coordinates one and two
Table 14: Candidate carrier comparison matrix
Presentation conclusion: the obstacle types of the three candidates are not on the
same coordinate axis, and the second-layer choice is a stance; this choice is a separate
project and is not settled in the first layer or in this appendix. The multiplicative mo-
tivization obstacle of Candidate One is structural: after the source side is upgraded to a
multiplicative/DG prototype, Candidate One not only needs homological type matching
but also needs to interpret the multiplicative action of A as a natural operation on its
cohomology; the existing literature has not constructed this operation. The circularity
risk of Candidate Three is not a logical contradiction but a division-of-labor conflict: its
framework is internally self-consistent, but its coexistence with the independent construc-
tion of the third layer is structurally threatened.
56


<!-- page 57 -->

Appendix G: Reproducibility Lock
This appendix registers the reproduction conditions for finite-window verification and
does not prefill version numbers that have not been verified by execution. At execution
time, registration in new tables is based on the following items.
G.1 Runtime Environment
Register the interpreter name and major version, dependency library names and versions,
operating system, and hardware architecture. Dependency libraries include libraries for
exact integer arithmetic and prime generation; if Smith normal form or integer row ech-
elon form is used, register the algorithm and library functions used. It is forbidden to
replace exact integer rank by the numerical rank of a floating-point singular value de-
composition.
G.2 Protocol Version
Register the protocol version number, criterion set, parameter point N, matrix construc-
tion rules, and exact rank algorithm. When the protocol version changes, register a new
table; readings from different protocol versions are not mixed in the same table.
G.3 Sampling and Enumeration
Criterion Four a registers the prime sample Psample, integer sample Ssample, sampling
method, and random seed; Criterion Four b registers the small coefficient set, composite-
index sample, sampling method, and random seed, or registers the complete parameters
of deterministic enumeration. If deterministic enumeration is used, the random seed item
is registered as “not applicable,” and the enumeration range is registered.
G.4 Ledger Numbering
Tables B-1 and B-2 are historical raw records and are not modified; new parameter points
or Criterion Four results are registered in Table B-3 and later. Each execution registers
the execution date, parameter point, criterion set, pass or interception status, number of
retries, and stop-loss result.
G.5 Responsibility Boundary
The reproducibility lock guarantees only that records are auditable, execution conditions
are reconstructible, and history is not modifiable; it does not guarantee that the protocol
design is complete, does not guarantee that finite-window readings cover the infinite
complex, and does not guarantee that Criterion Four verifies analytic facts. Machine
checking does not bear proof; the validity of proofs is independently borne by the main
text, and protocol failure does not damage the proofs.
57


<!-- page 58 -->

Compilation Boundaries and Risks
The determinate content of these appendices is: the implementation-consistency verifi-
cation flow of machine-check algorithms; the historical ledger registration of Tables B-1
and B-2; the defining-identity verification of Table C-1; the layer labels of the notation
table; the debt coordinates of the alignment table; the obstacle-type presentation of the
candidate matrix; and the registration items of the reproducibility lock. These contents
use only objects and criteria already defined in the main text and introduce no new
mathematical theorems.
The content awaiting verification is: the sample compatibility of Criterion Four a
and Criterion Four b; whether the finite-window sampling of Criterion Four b covers
implementation risks; whether Candidate One can motivize the multiplicative action
of A as a natural operation on leafwise reduced cohomology; whether Candidate Two
can produce a connecting homomorphism aligned with the zero side of the Weil explicit
formula; and whether the circularity risk of Candidate Three can be mitigated under a
concrete division of labor. The above content is not settled in these appendices.
Risks and limitations are as follows.
First, Criterion Three is an implementation
verification of a defining identity and cannot be used to claim the discovery of a new
homological relation, nor can it replace the proof of the quotient step of Lemma Two in
the main text. Second, Criterion Four performs only formal verification, does not verify
analytic convergence, does not verify functoriality, and does not settle second-layer debts;
ρs does not descend to a map on H0, λ is not A-linear, K is not the residue, Cpp does
not contain p1, and the Λform weight differs from the analytic weight. Third, I2 in the
notation table registers only the definition, and the square quotient of I is not used as a
proved object or reading carrier; if subsequent chapters use this quotient, its layer and
proof responsibility must be registered separately. Fourth, obstacle descriptions in the
candidate matrix do not constitute proofs or refutations of candidates; the circularity risk
of Candidate Three is a division-of-labor conflict, not a logical contradiction. Fifth, the
reproducibility lock does not prefill version numbers; at execution time, actual registration
prevails; readings of unregistered samples do not enter the ledger. Sixth, ledger discipline
guarantees that history is not modifiable and that new results are not mixed into old
tables, but does not guarantee that the protocol itself covers all implementation risks;
the practice of machine checking prior to disclosure of the main text is retained, but
machine checking does not bear proof.
58
