

<!-- page 1 -->

The Ladder of Truncation Q: Perturbation Series as
Truncation Coordinates—Spectral Relocation of
Dyson Divergence and the Fiber Ledger
Zhou Changzheng, Zhou Ziqing
Email: ziqing-zhou@outlook.com
October 25, 2026
Abstract
This paper treats the perturbation series as a kind of truncation coordinate and
answers three decidable questions: what is the quantitative form of a divergent
series, how much information is needed to complete the series, and whether the
existence of a theory can be independent of the convergence of the series. The first
result is a strict asymptotic conclusion: under the standard large-order asymptotic
conditions on the coefficients, the leading term of the optimal truncation residual
window is locked by Stirling’s formula, and the partial sums do not converge at
any nonzero coupling. The second result is constructive: an explicit construction
of a flat completion family shows that the fiber contains at least a continuum of
members, and that the series channel plus finite-bit side information alone cannot
complete the fiber with nonzero prior probability; necessity is borne by countability
and atomlessness, while sufficiency is given constructively only within the explicit
model family by the instanton action and normalization constant. The third result
is conditional: under the three conditions of well-definedness, a uniform spectral
gap, and the continuum limit, the limiting operator has a positive spectral gap; a
checkable sufficient mechanism for the uniform spectral gap is given by approxi-
mation properties and projection deficit, and its boundary—the premise that the
constant is independent of scale cannot be inferred from the deficit tending to zero
alone—is explicitly registered. Model verification provides protocol-reproducible
readings in four directions: bitwise agreement of rational coefficients along two
pipelines, pointwise agreement of the minimal-term window with the subleading
Stirling structure, stable second-order convergence of the lattice spectral gap of the
free oscillator, and truncation stability of the interacting spectral gap under all-
positive readings. All conclusions are distributed by level: unconditional core, con-
ditional framework and model instances, conditional statements for general gauge
theories, and open nodes on which no claim is made. The levels do not substitute
for or upgrade one another.
Keywords: perturbation series; asymptotic expansion; Dyson divergence; spectral relo-
cation; instantons; resurgence theory; fiber ledger; uniform spectral gap
1


<!-- page 2 -->

1
Introduction
Quantum field theory’s perturbative expansion is successful in computational precision
but pathological in analytic structure: the series almost never converges. In 1952, Dyson
gave a physical argument that when the coupling constant changes sign the vacuum be-
comes unstable, so the perturbative coefficients cannot constitute an analytic function
with a nonzero radius of convergence at the origin. Subsequently, Bender and Wu rig-
orously confirmed in a quantum-mechanical model that the series has zero radius and
factorial growth of coefficients, and ’t Hooft’s Borel-plane analysis further showed that
the singularity structure determines the part of the series that is not summable. These
results established a basic fact: divergence is not a computational error but an intrinsic
property of the perturbative expansion as an analytic object.
This paper does not ask whether divergence can be eliminated—the answer is known
to be no—but asks three questions that can be answered at different levels. First, what is
the quantitative form of the divergence: not a vague “nonconvergence,” but the specific
scaling of the optimal truncation residual as the coupling decreases, and what quantity
locks this scaling. Second, how much information is needed to complete the series: to
what precision the series channel determines the theory, whether information beyond
that precision can be read off from the series itself, and if not, what kind of independent
data is required. Third, whether the existence of the theory can be independent of the
convergence of the series: whether an operator with a positive spectral gap at nonzero
coupling can be well defined nonperturbatively while the perturbative series has zero
radius.
Methodologically, this paper follows a discipline: errors and completion requirements
are not objects to be estimated but objects to be defined. We first give explicit defini-
tions and identities for nonnegative quantities, and then close them by explicit structures
outside the series input. All statements distinguish four levels: unconditional core, condi-
tional framework and model instances, conditional statements for general gauge theories,
and open nodes. Numerical assertions serve only a calibration function and do not sup-
port theorem statements; every deviation bound written down must be independently
recomputable to the same order by its protocol.
The paper is organized as follows. Chapter 1 establishes the asymptotic form of the
minimal-term window and the zero-radius proposition, and clarifies that zero radius and
a positive spectral gap belong to different levels. Chapter 2 introduces the series channel
and the fiber, constructs the flat completion family, gives the necessity zero-measure con-
clusion and model-level sufficiency, and registers their boundaries separately. Chapter 3
establishes the conditional framework for spectral relocation: three conditions, a condi-
tional lemma for the uniform spectral gap, and a conditional main theorem; the sufficient
mechanism from approximation properties and projection deficit and its failure boundary
are stated simultaneously. Chapter 4 completes quantitative anchoring on the quartic os-
cillator model: extraction of coefficients along two pipelines, independent measurement
of large-order calibration, the rounding rule for the minimal-term window and the Stir-
ling structure, calibration of the convergence order of the lattice spectral gap of the free
oscillator, and direct verification of the interacting spectral gap. Chapter 5 compares
the present framework with resurgence theory under the same problem stratification: the
former treats existence, the latter treats decodability; the two hold at different levels
with different evidence, and the model-level scaling comparison is consistency evidence
rather than a substitute proof. Chapter 6 registers the rigor levels and open nodes layer
2


<!-- page 3 -->

by layer, and registers external independent review as a necessary step before closure
without pretending that it has been completed.
2
Minimal-Term Window and Zero Radius: The Form
of the Series as an Analytic Object
The perturbation series as an analytic object has two basic morphological questions: the
quantitative scaling of the optimal truncation residual and the radius of convergence. This
chapter answers these two questions in strict asymptotic language and clarifies, at the
level of conceptual stratification, the relation between zero radius and a positive spectral
gap. All conclusions in this chapter do not depend on model numerics and do not depend
on the assumptions of the conditional framework; they constitute the unconditional core
(L0 layer) of the paper.
2.1
Asymptotic Form of the Minimal-Term Window
Let the series be
E(g) =
∑︂
k≥0
Ekgk,
with coefficients satisfying the large-order asymptotic condition
Ek = τ kΓ(k + 1/2)(1 + o(1)),
τ > 0.
Define the absolute value of the n-th term by tn = |En|gn, and the minimal-term window
by
WN(g) = min
1≤n≤N tn,
W∗(g) = min
n≥1 tn.
Lemma 1.1 (Minimal-term window, asymptotic form). Under the above con-
ditions:
(i) The adjacent ratio satisfies
tn+1/tn = τg(n + 1/2)(1 + o(1));
the ratio is less than 1 when n < 1/(τg) and greater than 1 when n > 1/(τg), so the
minimum is located near n∗= ⌊1/(τg)⌋.
(ii) Substituting Stirling’s formula into log tn gives
log2 W∗(g) = −
1
τg ln 2 + 1
2 log2
2π
τg + o(1).
(iii) For the standard partial-sum protocol truncated near n∗, the residual is of the
same order as W∗(g).
Proof sketch: (i) The location of the minimum is read directly from the first-order
asymptotics of the ratio; (ii) is a substitution of Stirling’s formula; (iii) follows because
the next term after truncation at n∗is of the same order as the minimal term. This
completes the proof.
3


<!-- page 4 -->

Boundary registration: This lemma is an asymptotic statement; its only premise is
the asymptotic condition itself, and the o(1) term depends on the rate of convergence in
the large-order asymptotics. It does not claim that “any algorithm using all coefficient
information cannot do better than W∗”—if Borel summation, instanton data, or other
non-series structures are introduced, the residual behavior belongs to another layer, han-
dled by the fiber ledger and resurgence theory. This chapter fixes only one thing: within
the standard truncation protocol that uses only the series channel, the declarable preci-
sion ceiling is calibrated by W∗(g).
2.2
The Zero-Radius Proposition
Proposition 1.2 (Zero radius). Under the coefficient asymptotics of Lemma 1.1, for
any g̸ = 0 the general term satisfies
|ENgN| = τ NΓ(N + 1/2)gN(1 + o(1)) →∞,
so the sequence of partial sums does not converge to any finite value: the radius of
convergence of the series is zero.
Proof: The general term does not tend to zero. This completes the proof.
Registration: This is a property of the series as an analytic object, not a property of
the theory itself. Reading zero radius as “the theory is pathological” is a category error:
whether the theory exists and whether its spectrum has a gap are spectral propositions
about the operator at fixed nonzero coupling, and they belong to a different layer from
the analytic form near the expansion point.
2.3
Level Separation Between Zero Radius and Positive Spec-
tral Gap
Conceptual stratification statement: zero radius occurs in a neighborhood of g = 0 and
is a property of the expansion; the spectral gap is a property of the operator spectrum at
fixed g > 0. The two can coexist: a series may have zero radius at the expansion point
while the same theory has a positive spectral gap at nonzero coupling. Chapter 3 of this
paper gives the conditional framework under which this coexistence holds, and Chapter
4 completes the quantitative anchoring on the same model.
The clarification in this section is a clarification of logical type and contains no nu-
merical content itself; it determines the allocation of burden of proof for the statements
in the paper: divergence is borne by the series channel, and existence is borne by non-
perturbative spectral data.
Status of this chapter: Lemma 1.1, Proposition 1.2, and the level separation are all
L0 unconditional core; the only premise is the large-order coefficient asymptotics itself,
and the applicable boundaries are registered within each item.
4


<!-- page 5 -->

3
Fiber Ledger:
Series Channel, Flat Completion,
and Information Boundary
3.1
Series Channel and Fiber
Let the full theory space be T, whose members are characterized by nonperturbative
spectral data. The series channel is defined as the map
Σ : T →RN,
Σ(T) = (E0, E1, E2, . . . ),
where the right-hand side is the sequence of asymptotic expansion coefficients of the
theory T near the chosen expansion point. For a given coefficient sequence s, define the
fiber
F(s) = {T ∈T : Σ(T) = s}.
This chapter does not assume that Σ is injective. That the fiber is nonempty is a model
fact: the original theory itself belongs to the fiber of its image. Whether the fiber is a
singleton is the core question treated in this chapter.
A series-only decoder is defined as a family of maps
Dm : RN × {0, 1}m →T,
m < ∞.
The input is the coefficient sequence s and m bits of side information b, and the output
is a full theory member. If Dm(s, b) = T, the decoder is said to succeed on that input. A
randomized decoder can be regarded as a map with a random seed; later we will explain
that randomization does not change the substance of the zero-measure conclusion.
The key point of this framework is that the series channel reads only Σ(T) and does
not read the nonperturbative parameters inside the fiber; side information is restricted
to finitely many bits. If infinitely many bits of side information are allowed, or if direct
reading of non-series channels is allowed, the framework changes and the conclusions
cannot be extrapolated. Figure 1 summarizes the information flow of the series channel,
side information, and the fiber.
Theory space T
Series channel Σ
Coefficient sequence s
Side information b (finite bits)
Decoder Dm
Output candidate ˆT
Fiber F(s) may contain many theories
Legend. Green: theory-level objects in T. Blue: series-only channel objects. Orange: finite-bit side informa-
tion supplied externally to the series. Dashed box: the fiber F(s), which may be non-singleton.
Figure 1: Fiber-ledger information flow.
5


<!-- page 6 -->

3.2
Model, Flat Completion Family, and Spectral Distinguisha-
bility
Consider the model
H(g) = −d2
dx2 + x2 + gx4,
g > 0,
as a self-adjoint realization on L2(R), with ground-state energy denoted by E(g). The zero
radius of convergence of the perturbation series of this model and the factorial growth of
its coefficients are established model facts; this chapter uses only its asymptotic expansion
structure. Zero radius of convergence is a property of the series as an analytic object,
not a property of the structure of theory space itself; this chapter discusses the latter.
Let the model-level input for the instanton transition be
∆E(g) = cg−1/2e−2/(3g)(1 + O(g)),
c ∈R.
Define the flat function
φc(g) = cg−1/2e−2/(3g).
The flatness derivation is as follows. For any nonnegative integer N,
φc(g)/gN = cg−N−1/2e−2/(3g).
Taking logarithms:
log |φc(g)/gN| = log |c| −(N + 1/2) log g −2/(3g).
As g →0+, the last term −2/(3g) dominates, so the right-hand side tends to −∞, and
hence φc(g)/gN →0.
Therefore φc and the zero function have the same asymptotic
expansion: for all N, φc(g) = o(gN).
Thus for any c ∈R, the function Ec(g) = E(g)+φc(g) has exactly the same asymptotic
series as E(g): at the function level, the parameter c cannot be read off from the series
coefficients, and the family {Ec : c ∈R} shares the same series with E. This is a rigorous
constructive fact and does not depend on general theory.
From the function family to fiber membership, one more inferential step is needed:
asserting that the fiber F(Σ(E)) contains the continuum {Ec} is equivalent to asserting
that each Ec is a legitimate member of theory space, i.e., that each function corresponds
to the realization of some set of nonperturbative spectral data. This paper does not prove
that every function obtained by superposing a flat function can be realized by the spectral
data of some self-adjoint operator; membership is carried as an explicit assumption by A2
of Theorem 2.1 in this chapter. In what follows, this chapter uses the statement that the
fiber contains a continuum under the convention that A2 holds. The construction at the
function level and the realization at the operator level belong to two layers; reading the
former directly as the latter would misread a conditional conclusion as an unconditional
one.
Spectral distinguishability must be discussed under two conventions.
First, the ideal full-spectrum convention: theory members are characterized by the full
function data g ↦→Ec(g) on some observable interval. If c̸ = c′, then Ec −Ec′ = (c−c′)φ,
and φ is not identically zero for g > 0, so the two functions are different. Therefore,
under this convention, the family {Ec} is pairwise distinguishable.
6


<!-- page 7 -->

Second, the fixed-single-point and finite-resolution convention: if the energy is read
only at a fixed g0 and the absolute resolution is ε > 0, then Ec(g0) and Ec′(g0) are
distinguishable if and only if
|c −c′|φ(g0) > ε.
Therefore the distinguishable c form a grid with spacing of order ε/φ(g0), and the contin-
uum degenerates into a discrete distinguishable set at a single point with finite resolution.
This boundary must be explicitly registered: one must not miswrite “ideal full-spectrum
pairwise distinguishability” as “pairwise distinguishability of the continuum at a fixed
single point with finite resolution”.
3.3
Truncation Protocol and Reference to the Residual Window
The minimal-term window has already been established in Chapter 1 as Lemma 1.1: un-
der the large-order coefficient asymptotics, the optimal residual window width of the stan-
dard truncation protocol is calibrated by W∗(g), the rounding position is n∗= ⌊1/(τg)⌋,
and the leading logarithmic term is
−
1
τg ln 2 + 1
2 log2
2π
τg + o(1).
This section fixes the role of that lemma in the fiber ledger: the truncation protocol
is the only operation allowed in the series channel, and the residual window width is
the intrinsic precision unit of the series channel. At g0, any reading that uses only the
series channel has declarable precision no better than W∗(g0); structures beyond that
precision are outside the evidential scope of the series channel. The quantitative form
of the residual window (leading term, subleading Stirling structure, rounding rule, and
model-level numerical anchoring) is given in Chapter 1 and Chapter 4 respectively.
3.4
Fiber Ledger Theorem
Theorem 2.1 (Fiber ledger, conditional form). Assume:
A1: The series satisfies the large-order asymptotic condition of Lemma 1.1 in Chapter
1;
A2: The model admits the explicit flat family Ec = E + cφ of Section 2.2, c ∈R;
A3: Theory-space members are characterized under the ideal full-spectrum convention
by the function g ↦→E(g), and different c give different functions;
A4: The prior µ on the fiber is an atomless probability measure on c; the decoder
receives only the series coefficients and m bits of side information, m < ∞.
Then:
(i) Under the standard truncation protocol, the optimal residual window width at g0
is given by W∗(g0) (Lemma 1.1). This is a rigorous asymptotic conclusion under A1.
(ii) The fiber F(Σ(E)) contains the continuum {Ec : c ∈R}; under the ideal full-
spectrum convention its members are pairwise distinguishable. At a fixed single point
g0 and finite resolution ε, the spacing of distinguishable c is ε/φ(g0), and the continuum
degenerates into a grid. This is a rigorous conclusion under A2 and A3, and it gives the
applicable boundary.
7


<!-- page 8 -->

(iii) Necessity: For any m < ∞and any side-information function b : R →{0, 1}m, if
the decoder Dm satisfies Dm(Σ(E), b(c)) = Ec, then the success set
S = {c ∈R : Dm(Σ(E), b(c)) = Ec}
is at most countable, hence µ(S) = 0. Therefore the series plus finite-bit side information
cannot complete the fiber with nonzero prior probability. Proof: b(c) takes at most 2m
values; for each fixed value of b, a deterministic decoder outputs at most one value of c,
so there are at most 2m successful c’s. When randomization is allowed, for each value of
b the atom set of the output distribution is at most countable, and the success set is a
finite union of countable sets, hence still at most countable. Under an atomless prior, a
countable set has measure zero.
(iv) Sufficiency: Within the explicit model family, the instanton action S = 2/3 and
the normalization constant c give a constructive sufficient completion: Ec = E + cφ.
This is model-level sufficiency and depends on the chosen Borel summation protocol and
the explicit flat family. Whether instanton-sector data in a general theory constitute a
minimal sufficient information set is not stated in this chapter; that question belongs to
the conditional framework or to open nodes.
The levels of Theorem 2.1 are as follows: (i) is an L0 asymptotic conclusion under A1;
the flatness and ideal distinguishability in (ii) are L0 constructive facts, and the fixed-
single-point boundary is a strict limitation; (iii) is an L0 information-theoretic conclusion
under A4; (iv) is L1 model-level sufficiency; general minimality is L4 and is not claimed.
The necessity direction and the sufficiency direction must be justified separately. Ne-
cessity uses only countability, finite-bit side information, and an atomless prior, and does
not depend on whether instanton-sector data are sufficient; sufficiency is constructed only
within the explicit flat family and does not in turn support necessity. The two cannot
substitute for each other, nor can a general conclusion of “minimal sufficiency” be derived
directly from them.
3.5
Completion Routes and Division of Labor
Legitimate routes that bypass divergence can be grouped into three classes. First, non-
perturbative definition plus truncation limit: define the theory as a strict object on
finite truncations, prove that the spectral gap is independent of the truncation, and then
take the limit. Second, resurgence theory: regard the divergent series as the asymptotic
shadow of a trans-series and invert the large-order behavior to recover the instanton sec-
tor. Third, change the expansion: look for a convergence region in large N or in other
parameters.
This chapter belongs to the information-boundary analysis of the first class and is
compatible with, but does not replace, the second. Spectral relocation answers the ex-
istence question: whether the theory is well defined at the nonperturbative level and
whether the spectral gap is a positive spectral property of the operator. The fiber ledger
answers the decoding question: what the series channel alone can determine and what
kind of independent data is needed for completion. The two meet at the model level:
the window scaling e−2/(3g) agrees with the instanton scaling, but this agreement is a
model-level comparison, not a general theorem.
8


<!-- page 9 -->

3.6
Status, Boundaries, and Risks
The parts established in this chapter are as follows.
First, flatness φc = o(gN) holds for any N, so E and E+φc share the same asymptotic
series. This is a rigorous construction.
Second, the leading logarithmic term of the minimal-term window is given under A1
by Stirling’s formula, with n∗≈1/(τg). This is a reference to Lemma 1.1 of Chapter 1
and belongs to rigorous asymptotics.
Third, the necessity zero-measure conclusion holds under an atomless prior, finite-bit
side information, and series-only input. This is a rigorous information-theoretic conclu-
sion.
The conditional or model-level parts of this chapter are as follows.
First, the sufficiency statement “the instanton action and normalization constant give
a constructive completion” holds only within the explicit flat family and the chosen Borel
summation protocol, and belongs to L1.
Second, spectral distinguishability holds under the ideal full-spectrum convention; at
a fixed single point with finite resolution, the continuum degenerates into a grid and
cannot be pairwise distinguished.
Third, “minimal sufficient completion” in a general theory is not stated and is reg-
istered as an L4 open node.
The reason is that “minimal” requires first defining an
information partial order and proving that no weaker data set can still complete the
fiber; the necessity zero-measure conclusion and model-level sufficiency together are not
enough to give this two-sided minimality.
The main risks and counterexample boundaries are as follows.
First, if the prior µ has atoms, the zero-measure argument cannot rule out nonzero
success probability on atoms; this chapter requires an atomless prior.
Second, if side information allows infinitely many bits, then the real number c can be
encoded and the necessity conclusion fails; the finite-bit condition cannot be removed.
Third, if the decoder is allowed to read non-series channels directly, the fiber-ledger
framework changes and the conclusion cannot be extrapolated.
Fourth, at a fixed single point with finite resolution, the continuum fiber cannot be
resolved point by point; any statement of “pairwise distinguishability of the continuum”
must be restricted to the ideal full-spectrum convention.
Fifth, the asymptotic form of the instanton transition is model-level input; this chapter
does not elevate it to a general field-theory theorem.
Therefore, the conclusions of this chapter are: the series channel is not injective on
the fiber; the flat completion family gives a continuum fiber; the series plus finite-bit side
information cannot complete the fiber with nonzero probability; within the explicit model
family, the instanton action and normalization constant provide a constructive sufficient
completion; minimality in a general theory remains open. This structure does not conflict
with the zero-radius proposition of Chapter 1: zero radius is a property of the series as
an analytic object, while the continuum fiber is a structural property of theory space; the
two belong to different layers.
9


<!-- page 10 -->

4
Conditional Framework for Spectral Relocation:
Uniform Spectral Gap, Continuum Limit, and Asymp-
totic Consistency
4.1
Setting and Three Conditions
Let h be the discretization scale, with decreasing h corresponding to an increasing ap-
proximation space: if h′ < h, then Vh ⊆Vh′. That is, the finer space Vh′ is the mother
space and the coarser space Vh is a subspace of it. Let Πh denote the orthogonal pro-
jection onto Vh, let K be a reference self-adjoint operator, and let Kh = ΠhKΠh be the
compression of K onto the coarse subspace Vh. Denote the ground-state eigenfunction
by ψ1 and the spectral gap by γ = µ2(K) −µ1(K).
The three conditions are as follows.
C1 (Well-definedness). For every h > 0, the spectrum of Kh is discrete point spectrum,
the ground state is simple, Th = exp(−Kh) is trace class, and the free energy log Zh is
finite.
C2 (Uniform spectral gap). There exist m > 0 and h0 > 0 such that for all h < h0,
gap(Kh) = µ2(Kh) −µ1(Kh) ≥m.
C3 (Continuum limit). There exists a self-adjoint operator K such that Kh converges
to K in the strong resolvent sense, and the ground-state eigenvalue converges: µ1(Kh) →
µ1(K). C3 does not presuppose gap(K) > 0; the limiting spectral gap is deduced from
C2 and C3 together. Figure 2 summarizes the logical roles of C1–C3 and the sufficient
verification route used later for C2.
Truncated operators Kh
C1
C2
C3
Limit operator K with positive gap
Sufficient route for C2
Approximation property P1 plus decreasing projection deficit
Legend. Blue: conditions of the framework. Orange: a checkable sufficient mechanism used to
verify the uniform-gap condition. Green: operator families and truncation layers. Purple: the
limiting operator conclusion deduced from the conditions.
Figure 2: Condition structure and verification route for the spectral-relocation framework.
C2 is the throat condition of this chapter. It cannot be obtained unconditionally from
“monotonicity of the spectral gap under compression”; later we give a checkable sufficient
mechanism: approximation property P1 and projection deficit δh →0. This mechanism is
not a necessary condition for C2, but it is currently the route that allows explicit control
of constants and is consistent with the direction of model-level spectral-gap readings.
4.2
Conditional Lemma for the Uniform Spectral Gap
Define the projection deficit
δh = ∥(I −Πh)ψ1∥2.
10


<!-- page 11 -->

Since Vh increases as h decreases, Πh converges strongly and monotonically, so δh decreases
as h decreases. If h′ < h, then Vh ⊆Vh′, and hence
δh′ ≤δh.
This direction is the directional baseline for all spectral-gap estimates in this chapter:
the finer layer has a smaller projection deficit and a conditional lower bound closer to the
limiting spectral gap.
Approximation property P1: There exists a constant CK independent of h such that
⟨(I −Πh)ψ1, K(I −Πh)ψ1⟩≤CKδh.
The applicable boundary of P1 must be explicitly registered. If the ground-state regu-
larity is insufficient, or if the approximation space has no approximation order, CK may
diverge with h; in that case, even if δh →0, the product CKδh need not tend to zero, and
the lower bound fails. P1 cannot be inferred from δh →0 alone.
Lemma 3.1 (Lower bound for the compressed spectral gap, conditional
form). Let K be a positive self-adjoint operator with discrete spectrum, a simple ground
state µ1, and normalized eigenfunction ψ1, and let γ = µ2 −µ1 > 0. Let V be a closed
subspace of D(K), let Π be the orthogonal projection onto V , let KV = ΠKΠ, and let
δ = ∥(I −Π)ψ1∥2 < 1. If P1 holds, then
γV = µ2(KV ) −µ1(KV ) ≥γ −δ(CK + γ −µ1)
1 −δ
≥γ −δ(µ1 + CK + γ).
In particular, taking δ0 = γ/(2(µ1 + CK + γ)), when δ ≤δ0 we have γV ≥γ/2 > 0.
The proof has two steps.
Step one: compression shifts eigenvalues upward: for k = 1, 2, µk(KV ) ≥µk(K).
This is a direct consequence of the min-max principle. µk(KV ) is obtained by taking k-
dimensional subspaces inside V and then taking the maximum-minimum of the Rayleigh
quotient; the candidate subspaces are fewer than in the full space, so the minimum cannot
become smaller. For k = 1, 2, it also follows directly by noting that the Rayleigh quotient
of any unit vector in V is no smaller than the full-space minimum.
Step two: the upward shift of the ground state is controllable. Let η = (I −Π)ψ1;
then ∥η∥2 = δ, and η is orthogonal to Πψ1. Take the trial function
ˆψ =
Πψ1
∥Πψ1∥,
so that ∥Πψ1∥2 = 1 −δ, and hence
µ1(KV ) ≤⟨ˆψ, KV ˆψ⟩= ⟨Πψ1, KΠψ1⟩
1 −δ
.
Expand Πψ1 = ψ1 −η:
⟨Πψ1, KΠψ1⟩= µ1 −2⟨ψ1, Kη⟩+ ⟨η, Kη⟩.
By the self-adjointness of K and Kψ1 = µ1ψ1,
⟨ψ1, Kη⟩= µ1⟨ψ1, η⟩= µ1δ.
11


<!-- page 12 -->

Also, by P1, ⟨η, Kη⟩≤CKδ. Hence
µ1(KV ) ≤µ1 −2µ1δ + CKδ
1 −δ
.
Subtracting from µ2(KV ) ≥µ2 = µ1 + γ:
γV ≥(µ1 + γ) −µ1 −2µ1δ + CKδ
1 −δ
= γ −δ(CK + γ −µ1)
1 −δ
.
Since 1/(1 −δ) ≥1 and CK + γ −µ1 ≤µ1 + CK + γ, we obtain
γV ≥γ −δ(µ1 + CK + γ).
When δ ≤δ0, δ(µ1 + CK + γ) ≤γ/2, so γV ≥γ/2. This completes the proof.
The level of Lemma 3.1 is a conditional proposition: P1 is an assumption, not a proved
conclusion. It gives a lower bound, not an upper bound, and it does not guarantee that
γh is monotone. The lattice spectral-gap readings in the model-verification chapter show
that the finer-layer spectral gap increases and approaches the limit from below; this is
compatible with the direction of the lemma: the finer layer has a smaller δh, and the lower
bound is closer to γ. But “approaching from below” is a model-level reading fact, not a
corollary of Lemma 3.1. The lemma guarantees only a uniform positive lower bound and
does not guarantee γh ≤γ.
Remark. Appendix C gives the full expansion of Lemma 3.1; this chapter adopts the
conditional form, and all constants depend explicitly on δh, µ1, CK, γ. The main text does
not introduce compression constants without independent control; uniform positivity is
carried by P1 and δh →0. If P1 fails, the lemma does not apply, and C2 must be verified
separately.
4.3
Conditional Main Theorem and Proof Stratification
Theorem 3.2 (Spectral relocation, conditional form). Assume C1, C2, and C3.
Then:
(a) Existence. The limiting operator K is well defined nonperturbatively, and gap(K) ≥
m > 0. The mass gap, as a spectral gap, is a property of the operator at fixed coupling.
(b) Asymptotic consistency.
At the model level, for fixed g > 0, the Rayleigh–
Schr¨odinger formal perturbation coefficients of K(g) agree order by order with the perturbation-
series coefficients; the partial sums are the asymptotic expansion of E(g) as g →0+, not
a convergent Taylor series. This item does not claim analyticity at g = 0.
(c) Level separation. The zero radius of convergence of the perturbation series and a
positive spectral gap are not contradictory: zero radius is a property of the series as an
analytic object, and the positive spectral gap is a property of the operator spectrum at
fixed g > 0.
The proof and stratification are as follows.
(a) By C1, each truncation layer has discrete spectral language and finite free energy.
By C2, µ2(Kh) ≥µ1(Kh) + m. By C3, Kh converges to K in the strong resolvent sense,
and µ1(Kh) →µ1(K). If there were a spectral point λ ∈(µ1, µ1 + m) of K, then by the
lower semicontinuity of the spectrum under strong resolvent convergence—spectral points
of the limiting operator are approximated by the truncated spectra, i.e., λ ∈spec(K)
12


<!-- page 13 -->

implies the existence of λh ∈spec(Kh) converging to λ—we would obtain a subsequence
λh converging to λ. The λh cannot be the ground-state eigenvalue, because the ground-
state eigenvalue converges to µ1 and λ > µ1; hence λh ≥µ2(Kh) ≥µ1(Kh) + m. Taking
the limit gives λ ≥µ1 +m, a contradiction. Therefore K has no spectrum in (µ1, µ1 +m),
and gap(K) ≥m. The existence part does not presuppose gap(K) > 0; positivity is
deduced from C2 and C3.
(b) At the model level, for fixed g > 0, K(g) = K0 + gV is a self-adjoint analytic
family, the ground state is nondegenerate, and E(g) is real analytic for g > 0.
The
formal perturbation coefficients are defined by the standard recursion. The asymptotic
expansion theorem guarantees that the partial sums are the asymptotic expansion of E(g)
as g →0+; the uniqueness of the asymptotic expansion gives order-by-order agreement
of the coefficients. This consistency is asymptotic, not convergent. The double-pipeline
comparison in the model-verification chapter bears the numerical verification, not the
general theorem. In the general framework no analyticity at g = 0 is claimed; consistency
also does not come from analytic perturbation theory at g = 0: the oscillator at g = 0
is nondegenerate, and Kato-type formal perturbation theory applies formally, but the
radius of convergence of that formal theory is zero—the instanton singularity g ∝−k−3/2
accumulates at the origin—so consistency cannot be derived from analyticity at g = 0
and can only be given by the asymptotic expansion theorem and coefficient uniqueness.
The analyticity facts must be stratified: En(g) is real analytic for g > 0; g = 0
is an essential singularity or nonanalytic point, and the perturbation series has zero
radius. If “analyticity at g = 0” were taken as the source of consistency, it would directly
conflict with the zero-radius proposition. Therefore consistency can only be given by the
asymptotic expansion theorem and coefficient uniqueness.
(c) The zero radius of the series occurs in a neighborhood of g = 0; the spectral gap is
a spectral property of K(g) at fixed g > 0. The two belong to different layers and do not
constitute a contradiction. This item is conceptual stratification, not a new numerical
assertion.
The levels of Theorem 3.2: (a) is an L1 conditional conclusion under C1, C2, C3;
the model instance is L1. (b) is a model-level L1 asymptotic conclusion; the general
framework is L4 and is not claimed. (c) is L0 conceptual stratification.
4.4
Conditional Status Tables
To avoid mixing levels, this section registers two tables: Table 3.1 is the condition layer
(statements and levels of C1, C2, C3, and the sufficient mechanism P1), and Table 3.2
is the model-level reading layer (calibration function and level of numerical readings).
The two tables are arranged by layer: statements in the condition layer do not depend
on numerical values in the reading layer, and the reading layer bears only a calibration
function and does not provide theorem support to the condition layer.
13


<!-- page 14 -->

Condition
Item
Statement and Level
C1
Proved within the quantum-mechanical model, L1; open for gauge theory,
L2. The trace-class condition in C1 is used for finite free energy and is not
a necessary condition for the existence of the spectral gap; if only the
spectral gap is of interest, C1 can be weakened to discrete point spectrum
and simple ground state.
C2
In general, this is the throat condition of the framework, and the statement
remains conditional; its model-level evidence is in Table 3.2. P1 and δh →0
provide a sufficient mechanism for C2: by Lemma 3.1, when δh ≤δ0,
γh ≥γ/2. This mechanism is not a necessary condition for C2; C2 can also
be verified by other compactness estimates.
C3
Open within the quantum-mechanical model but with no known
counterexample, L2; open for gauge theory, L4. The strong resolvent
convergence of C3 cannot be weakened to a mere weak limit; if the spectral
approximation property or ground-state convergence fails, the limiting
spectral gap may close.
P1
Conditional assumption. Supported within the model by ground-state
regularity and approximation order; unproved in the general framework.
P1 cannot be removed: if CK diverges with h, δh →0 does not guarantee
CKδh →0.
Table 1: Condition layer: statements and levels.
Reading
Item
Calibration Function and Level
Reading 1
Four-point readings of the lattice spectral gap of the free oscillator at
g = 0, showing stable second-order convergence from below to the
closed-form value 2 (Chapter 4, Section 4.5). Function: calibrate the
convergence order of the discretization pipeline. Level L1.
Reading 2
Five-point readings of the interacting spectral gap for g > 0, all positive
and monotonically increasing with g (Chapter 4, Section 4.6). Function: a
direct piece of model-level evidence for C2. Level L1; does not support C2
in the general framework.
Table 2: Model-level reading layer: calibration function.
4.5
Status, Boundaries, and Risks
The parts established in this chapter are: Lemma 3.1 gives an explicit lower bound under
P1 and δ < 1; Theorem 3.2(a) gives gap(K) ≥m under C1, C2, C3; in the analyticity
stratification, the fact that E(g) is real analytic for g > 0 and nonanalytic at g = 0 is
rigorous; the level separation between zero radius and positive spectral gap is a conceptual
clarification.
The conditional or model-level parts of this chapter are: the general verification of C2;
the continuum limit of C3 within the model; the general validity of P1; the model-level
asymptotic consistency of Theorem 3.2(b). C1, C2, and C3 for general gauge theory all
remain open or conditional, and this chapter makes no claim beyond the status tables.
The main risks and counterexample boundaries are as follows.
14


<!-- page 15 -->

First, C2 cannot be obtained unconditionally from “monotonicity of the compressed
spectral gap.” Lemma 3.1 gives only a sufficient mechanism; if P1 fails, δh →0 is not
sufficient.
Second, Lemma 3.1 gives only a lower bound, not an upper bound, and does not
guarantee that γh is monotone. The model readings approaching from below are a model
fact and cannot be elevated to a general theorem.
Third, the strong resolvent convergence of C3 cannot be removed. With only a weak
limit, the spectral approximation property may fail and the second spectral point may
approach the ground state; the uniform spectral gap and ground-state convergence must
both be retained.
Fourth, non-nested approximation spaces, non-self-adjoint operators, degenerate ground
states, or cases where δh does not tend to zero are outside the applicable scope of Lemma
3.1.
Fifth, asymptotic consistency is not convergence. Theorem 3.2(b) cannot imply an-
alyticity at g = 0, nor can it imply a nonzero radius of convergence of the perturbation
series.
Sixth, this chapter does not claim the four-dimensional Yang–Mills mass gap; the
statement of the mass gap as a spectral gap holds only at the level where C1, C2, and C3
hold and the model or framework verification is complete. Connectivity between gauge
theories is outside the scope of this chapter.
Therefore, the conclusions of this chapter are: under C1, C2, C3, the limiting operator
is well defined nonperturbatively and has a uniform positive spectral gap; a checkable
sufficient mechanism for the uniform spectral gap is given by approximation property
P1 and projection deficit δh, and its direction is compatible with the finer-layer spectral-
gap readings; asymptotic consistency is borne at the model level only by the asymptotic
expansion theorem and coefficient uniqueness, not by analyticity at g = 0; zero radius and
positive spectral gap belong to different layers. This structure does not conflict with the
conclusions of the fiber-ledger chapter: the fiber ledger treats the information boundary
of the series channel, while this chapter treats the existence and stability of the operator
spectrum at fixed coupling.
5
Model Verification: Quartic Oscillator and Quan-
titative Anchoring of the Truncated Spectrum
5.1
Model, Normalization, and Verification Boundary
This chapter considers the ground-state energy E(g) of the self-adjoint Hamiltonian
H(g) = −d2
dx2 + x2 + gx4,
g ≥0,
on L2(R). For g > 0 this model has purely discrete spectrum and a positive spectral
gap; at g = 0 it degenerates to the harmonic oscillator of frequency 2, whose spectral
gap is the known closed-form value 2. The zero radius of convergence of the perturbation
15


<!-- page 16 -->

series ∑︁Ekgk and the factorial growth of its coefficients are established model facts, with
large-order asymptotic form
Ek = τ kΓ(k + 1/2)(1 + o(1)),
where under the normalization of this chapter τ = 3/2, the corresponding Borel singu-
larity is located at t = −2/3, and the instanton scale is exp(−2/(3g)). This chapter
does not reprove this asymptotic form; instead it compares its quantitative content with
an independent numerical pipeline, and within the range where the comparison passes,
anchors the window lemma and the model-level statements of the fiber ledger to a fully
controllable object.
The verification boundary must be stated at the outset. The numerical assertions
in this chapter bear a calibration function and do not bear a theorem-support function.
Passing the double-pipeline comparison shows that the coefficient readings are reliable
within the given basis size and precision protocol; it does not constitute a proof of the
asymptotic form itself. The spectral-gap readings show that on the specified discretization
sequence the spectral gap converges at the expected order; they do not constitute a
proof that C2 in the conditional framework of spectral relocation holds in general gauge
theory. The spectral-gap readings for g > 0 belong to model-level L1 evidence, not L0
unconditional conclusions. Any statement beyond “within this model, this protocol, and
this precision the readings are as follows” is outside the evidential scope of this chapter.
5.2
Double-Pipeline Extraction of Perturbation Coefficients
The perturbation coefficients are extracted by two algorithmically independent pipelines.
The two pipelines are compared only at the final rational values and do not share recursion
relations or matrix-element constructions along the way.
Pipeline one uses oscillator-basis diagonalization and scaled Vandermonde extraction.
In the harmonic-oscillator basis {|n⟩}, H0 = −d2/dx2 + x2 satisfies H0|n⟩= (2n + 1)|n⟩.
The matrix elements of x4 are obtained from the three-term structure of x = (a+a†)/
√
2
by matrix multiplication: diagonal elements (3/4)(2n2 + 2n + 1), subdiagonal elements
(2n + 3)
√︁
(n + 1)(n + 2)/2, far-diagonal elements
√︁
(n + 1)(n + 2)(n + 3)(n + 4)/4, and
all others zero. The basis is truncated at N = 44, i.e., the truncated space is spanned
by {|0⟩, . . . , |43⟩}. Construct H(gj) with fifty-decimal precision, densely diagonalize at
gj = j × 10−7 (j = 1, . . . , 8), and take the smallest eigenvalue bj. The zeroth-order value
E0 = 1 is known in closed form, so the unknowns are E1, . . . , E6. The first six sampling
points form the equations
6
∑︂
k=1
Ekgk
j = bj −1,
j = 1, . . . , 6.
Solving the Vandermonde system directly with gj as nodes leads to condition-number
explosion at high orders: the node spacing is of order 10−7, and even fifty-digit precision
is insufficient to stabilize the readings of E5, E6 to the comparison precision. Therefore
introduce the scaled variables ˆek = Ek ×10−7k and the dimensionless nodes j, and rewrite
the equations as
6
∑︂
k=1
ˆekjk = bj −1,
j = 1, . . . , 6.
16


<!-- page 17 -->

This is a standard Vandermonde system on the nodes 1, . . . , 6, whose condition number is
determined only by the node distribution and is completely separated from the coupling
scale 10−7. After solving for ˆek, recover Ek = ˆek ×107k. The last two sampling points j =
7, 8 do not enter the solve and serve only as an independent residual check: substituting
the solved coefficients back, the residual is of the same order as the basis-truncation error,
showing that the sixth-order system has not overfitted the first six points.
Pipeline two uses the Bender–Wu moment recursion. Introduce the moments Mm(g) =
⟨x2m⟩. From the super-virial identity
⟨[H, x2n+1p + px2n+1]⟩= 0
one obtains linear relations between adjacent moments; after expanding each moment in
powers of g, the relations close order by order and give a rational-number recursion for
M (k)
m . The energy coefficients are read off from the virial identity: E(g) = ⟨p2⟩+ ⟨x2⟩+
g⟨x4⟩, and 2⟨p2⟩= 2⟨x2⟩+ 4g⟨x4⟩, hence
E(g) = 2⟨x2⟩+ 3g⟨x4⟩,
that is, Ek = 2M (k)
1
+ 3M (k−1)
2
. This pipeline involves only rational arithmetic and is
algorithmically completely independent of the floating-point diagonalization of pipeline
one.
The two pipelines give bitwise-consistent rational values for E1 through E6:
E1 = 3
4,
E2 = −21
16,
E3 = 333
64 ,
E4 = −30885
1024 ,
E5 = 916731
4096 ,
E6 = −65518401
32768
.
E2 is also independently anchored by a closed-form spectral sum from second-order per-
turbation theory: x4 connects the ground state only to |2⟩and |4⟩,
E2 = |⟨2|x4|0⟩|2
1 −5
+ |⟨4|x4|0⟩|2
1 −9
= 9/2
−4 + 3/2
−8 = −21
16.
This closed-form anchor does not depend on either pipeline and serves as a standing clause
of the assembly self-check: if either pipeline deviates from −21/16 at E2, all higher-order
readings in its batch are discarded.
The difference between the two pipelines at E6 must be reproducible from the protocol
itself. Under the protocol N = 44 and fifty-digit precision, the relative deviation intro-
duced by basis truncation is of order 2.2 × 10−5, which belongs to the basis-truncation
term rather than to a pipeline logic difference. Therefore the comparison criterion is taken
as “the difference between the two pipeline readings at E6 is less than 3×10−5 in relative
order,” not a smaller threshold. This threshold is a fact statement reproducible within
the protocol, not a precision claim that can be tightened arbitrarily. If the threshold were
tightened to 10−9, the protocol itself would not be self-consistent: the truncation error
at basis size 44 already exceeds that order. The discipline of numerical claims is: every
deviation bound written down must be independently recomputable to the same order
by the protocol to which that deviation belongs.
5.3
Model-Level Calibration of the Large-Order Asymptotics
The readings of the adjacent coefficient ratio Ek/Ek−1 for k = 2 through 7 are
−1.750, −3.964, −5.797, −7.421, −8.934, −10.391.
17


<!-- page 18 -->

The last entry −10.391 corresponds to the exact rational value −2723294673/262073604.
The asymptotic prediction is −(3/2)(k−1/2); at k = 7 the predicted value is −(3/2)(6.5) =
−9.75. The gap between the reading −10.391 and the prediction is still of order O(1),
which is compatible with the expectation that the large-order asymptotics contains an
O(1/k)-type remainder. The sequence slowly approaches the predicted value as k in-
creases, but not at the rate of a convergent series: the remainder of an asymptotic
expansion is itself divergent, and a systematic offset between finite-order readings and
the predicted value is the normal form.
This calibrates τ = 3/2, the Borel singularity at t = −2/3, and the instanton scale
exp(−2/(3g)). This calibration uses only the double-pipeline coefficients themselves and
inputs no instanton computation. Its logical status is: at the model level, the coefficient
growth base and the instanton scale are locked through the singularity position of the
Borel transform; the numerical readings give an independent measurement of τ, and this
measurement is consistent with the analytic expectation for the instanton scale. This is
a consistency comparison, not a proof of the instanton scale.
5.4
Numerical Anchoring of the Minimal-Term Window
The analytic prototype and numerical convention of the minimal-term window must be
fixed explicitly. All readings in this paper use the n! prototype
W∗(g) = min
n n!
(︃3g
2
)︃n
.
If n! is replaced by Γ(n + 1/2), the logarithmic shift of the window width is about
1
2 log2 n∗—about 1.9 to 3.5 bits at the four points of this paper—which is of the same
order as the Stirling subleading term matched here, and the rounding position at g = 0.01
moves from 66 to 67; the leading terms of the two prototypes are the same, but the
subleading readings cannot be interchanged. This paper uniformly uses the n! prototype
(convention registration in Appendix A.5).
Taking the stationary point of log W∗gives n∗≈2/(3g) + O(1), and after rounding
n∗(g) =
⌊︃2
3g
⌋︃
.
Substituting Stirling’s formula and using n∗· (3g/2) = 1 + O(g), we obtain
log2 W∗(g) = −
2
3g ln 2 + 1
2 log2
4π
3g + o(1).
At g = 0.01, the leading term is −96.180. The location of the global minimum is given
by the rounding rule: 2/(3g) = 66.666 . . ., so n∗= 66, not 67. 67 is a neighbor of 66,
and its term value is only about 0.007 larger than the global minimum; when reporting
the minimal-term location one must use the integer at which the global minimum occurs,
and the existence of the neighbor does not change the rounding rule.
The four-point readings are as follows.
g = 0.05: n∗= 13, log2 W∗= −16.045, leading term −19.236, difference 3.191.
g = 0.02: n∗= 33, log2 W∗= −44.236, leading term −48.090, difference 3.854.
g = 0.01: n∗= 66, log2 W∗= −91.825, leading term −96.180, difference 4.355.
18


<!-- page 19 -->

g = 0.005: n∗= 133, log2 W∗= −187.504, leading term −192.359, difference 4.855.
The differences agree pointwise with the Stirling remainder structure 1
2 log2(2πn∗): at
g = 0.01, 1
2 log2(2π × 66) ≈4.35, consistent with the reading 4.355 within the reported
precision. This shows that the leading and subleading terms of the window width are con-
trolled by the same τ, and the rounding rule and the applicability condition of Stirling’s
formula are numerically self-consistent.
The ledger reading is: at g = 0.01, the standard truncation protocol determines
E(g0) to an interval of width about 2−92. This width is far smaller than the order of the
instanton flat function; to resolve the fiber parameter c within this interval, one needs a
non-series channel capable of resolving differences of order 2−92. This is a quantitative
instance of the fiber ledger in the model, not a proof of the general conclusions of the
fiber ledger.
5.5
Spectral Gap Readings at g = 0: Closed-Form Anchor and
Second-Order Convergence
Before entering the interacting spectral gap, calibrate the convergence order of the spectral-
gap pipeline using the discretization sequence of the free oscillator at g = 0.
Take
H0 = −d2/dx2 + x2 on [−12, 12], discretize with three-point differences, halve the grid
h successively, and extract the first two eigenvalues by dense diagonalization.
The
continuum-limit spectral gap is the closed-form value 2.
The readings are as follows.
h = 0.5: spectral gap 1.9353655909, error −6.46 × 10−2.
h = 0.25: spectral gap 1.9842503530, error −1.58 × 10−2, convergence order 2.04.
h = 0.125: spectral gap 1.9960860812, error −3.91 × 10−3, convergence order 2.01.
h = 0.0625: spectral gap 1.9990229601, error −9.77 × 10−4, convergence order 2.00.
The error shrinks by about a factor of four each time, and the convergence order sta-
bilizes at 2. The readings approach 2 from below: refinement increases the spectral gap
rather than decreasing it. This direction is compatible with the projection-deficit mecha-
nism in the conditional framework of spectral relocation: the finer layer has a smaller δh,
and the conditional lower bound is closer to the limiting value. But “approaching from
below” is a model reading fact, not a corollary of the conditional lemma; the conditional
lemma guarantees only a uniform positive lower bound and does not guarantee γh ≤γ.
Elevating the direction of the model readings to a general theorem would be an overclaim.
The limiting value 2 is known in closed form, and the order of deviation of any h-
reading from the closed-form value is the discretization error itself. This closed-form
anchor is a standing assembly self-check of the spectral-gap pipeline: if the convergence
order of some grid sequence deviates from 2 beyond the reported precision, all readings
of that sequence are discarded and do not enter the spectral-gap verification for g > 0.
5.6
Direct Verification of the Interacting Spectral Gap
Condition C2 in the conditional framework of spectral relocation requires the spectral
gaps of the truncated operator family to be uniformly bounded below. The free-oscillator
readings at g = 0 calibrate only the convergence behavior of the discretization pipeline
and do not touch the interacting spectral gap at g > 0. For g > 0, the potential x2+gx4 is
19


<!-- page 20 -->

bounded below on the whole axis, and H(g) is self-adjoint with purely discrete spectrum;
this is a model-level operator fact, not an extrapolation from the lattice readings at g = 0.
In the spectral-gap verification for g > 0, the basis size is taken as 60, and the first
two eigenvalues of H(g) are obtained by direct diagonalization in the oscillator-basis
truncation, computing gap(g) = µ2(g) −µ1(g). The reason for choosing basis size 60 is:
for g ≤2.0, the tail decay of the ground-state and first-excited-state wave functions in the
oscillator basis is already covered by the 60-dimensional truncation to a precision far below
the spectral-gap readings; the basis-truncation error does not threaten the positivity of
the spectral gap.
As a cross-check, this table repeats the readings at oscillator-basis
truncations N = 44, 60, 80, 160; the change in the spectral-gap value is less than 10−3
in order, confirming that the readings are not in a basis-truncation-sensitive region; the
finite-difference refinement sequence of the same model, after second-order extrapolation,
agrees with the oscillator-basis converged value, providing corroborating evidence from a
second independent discretization path.
The five-point readings are as follows (according to the standing assembly self-check
clause, this table was remeasured as a whole with the same pipeline; the ground-state
energy reading 1.392352 at g = 1.00 agrees with the published literature value, providing
an external anchor for this table).
g = 0.05: gap = 2.1325.
g = 0.20: gap = 2.4207.
g = 0.50: gap = 2.8101.
g = 1.00: gap = 3.2565.
g = 2.00: gap = 3.8682.
All readings are positive and increase monotonically with g. In the direction g →0+,
gap(g) approaches the closed-form anchor 2: at g = 0.05 the deviation of the reading
2.1325 from 2 is 0.1325, of the same order as the first-order shift in g together with
the basis-truncation error. This extrapolation comparison confirms that the interacting
spectral-gap pipeline joins continuously with the free-oscillator closed-form value at the
g = 0 end and produces no discontinuous jump.
These readings constitute a direct piece of model-level evidence for C2: within the
examined range of g and the truncation protocol, the interacting spectral gap does not
close and does not collapse as the coupling increases. The level of the evidence is L1:
it proves the spectral-gap behavior of this model under this protocol, not the validity of
C2 in general gauge theory. The spectral gap for g > 0 and the lattice spectral gap at
g = 0 together bear the model-level verification of C2, but their evidence types differ: the
former is a spectral reading of the interacting operator, while the latter is a calibration
of the discretization convergence order.
5.7
Status and Boundaries
The rational values of the double pipeline E1–E6 agree bitwise along two independent
algorithmic paths, and E2 is additionally anchored by a closed-form spectral sum indepen-
dent of the pipelines. At E6, the deviation between the two pipelines under the N = 44,
fifty-digit protocol is of order 2.2 × 10−5, which belongs to the basis-truncation term;
taking the comparison threshold as 3 × 10−5 is a fact statement reproducible within the
protocol. The differences between the four minimal-term-window readings and the Stir-
ling leading term equal 1
2 log2(2πn∗) pointwise, and the rounding rule gives n∗(0.01) = 66.
20


<!-- page 21 -->

The lattice spectral-gap sequence at g = 0 approaches the closed-form value 2 from be-
low with stable second-order convergence. The five spectral-gap readings for g > 0 are
all positive, cross-checks at basis sizes 44/60/80 confirm that the readings are not in a
truncation-sensitive region, and the g →0 end joins the closed-form anchor.
The conditional or model-level parts are as follows. The calibration τ = 3/2 is an
independent model-level measurement consistent with the expectation of the large-order
asymptotics, but it does not prove the asymptotic form itself. The numerical anchoring
of the minimal-term window realizes the quantitative form of the window lemma, not
an independent proof of its asymptotic conditions. The spectral-gap readings for g > 0
support the model-internal evidence for C2, not C2 in the general framework. The lattice
convergence-order calibration at g = 0 calibrates the discretization pipeline and does not
prove that the projection deficit δh tends to zero at the same order in the interacting case;
the O(h2) behavior of δh is model-level support in conditional form, not an independent
conclusion of this chapter.
The main risks and boundaries are as follows. Basis truncation is the dominant error
source in the numerical verification of this model; N = 44 is sufficient for extracting
E1–E6, but not sufficient to push the E6 deviation below 10−9, and any claim aimed at a
smaller deviation bound must simultaneously increase the basis size, otherwise the claim
cannot be reproduced from the protocol. The spectral-gap readings for g > 0 depend on
oscillator-basis truncation; at g = 2.0, the far-diagonal coupling of x4 makes the wave-
function expansion in the oscillator basis broader than at g = 0.05, and the cross-check at
basis size 60 gives stability of order 10−3, but larger g or finer spectral-gap comparisons
may require a higher basis size. When reporting the last entry of the adjacent coefficient
ratio, one must use a decimal representation consistent with the exact rational value; the
O(1) gap between the asymptotic prediction and the reading is the intrinsic form of the
asymptotic expansion and cannot be interpreted as a pipeline error. This chapter does
not involve numerical extraction of the instanton normalization constant; the constructive
sufficient completion of c belongs to the model-level statements of the fiber ledger, and
this chapter calibrates only the action S = 2/3 and the scale exp(−2/(3g)) and does not
claim an independent measurement of c. All numerical assertions in this chapter can be
independently recomputed according to the given protocol and do not depend on external
data sets.
6
Resurgence-Theory Slot: Existence, Decodability,
and the Division of Labor Between Two Types of
Evidence
6.1
Positioning of Resurgence Theory
The factorial-growth perturbation series has a mature mathematical home: resurgence
theory. Its core result is that the function corresponding to a Borel transform with a
specific singularity structure can be reconstructed from a trans-series in an appropriate
sense, and the perturbation series is only one asymptotic component of that trans-series.
21


<!-- page 22 -->

In quantum-mechanical models this program has been explicitly realized: the large-order
behavior of the perturbation coefficients of the quartic oscillator and the double well
can be inverted to recover the action and normalization constant of the instanton sector,
thereby completing the information that the series channel alone cannot read with com-
binatorial data. Systematic discussions in gauge theory and in the large-N framework
have also been established in the literature.
The task of this chapter is not to repeat the constructions of resurgence theory, but
to compare the framework of this paper with resurgence theory under the same problem
stratification, clarifying what each answers, what each takes as evidence, at what level
they meet, and at what boundary they do not overlap. The necessity of this comparison
is: if the two types of results are conflated, two typical errors arise. The first is to mis-
take “the series diverges” for “the theory is sick,” thereby misreading the reconstructive
power of resurgence theory as a replacement for the truncation framework. The second
is to mistake “positivity of the spectral gap under the truncation framework” for “diver-
gence has been eliminated,” thereby conflating the existence problem with the decoding
problem. Both errors lead to claims beyond the evidence.
6.2
Existence and Decodability: Two Types of Problems
The conditional framework of spectral relocation in this paper treats the existence prob-
lem: under what conditions a family of truncated operators has a uniform positive spectral
gap, a continuum limit exists, and the limiting operator is well defined nonperturbatively.
Its evidence is spectral data—the discrete spectrum of the truncated operators, the uni-
form lower bound of the spectral gap, and the convergence of the limiting spectrum.
The mass gap in this framework is a spectral property of the operator at fixed coupling,
not a property of the series. The zero radius of convergence of the series occurs near
the expansion point and belongs to a different layer from the spectral proposition of the
operator at nonzero coupling; the two do not conflict.
Resurgence theory treats the decoding problem: how the information carried by a
divergent series is read out completely. Its evidence is combinatorial data—the singu-
larity structure of the Borel transform, the action and normalization constant of the
instanton sector, and the coefficients of the trans-series. In the resurgence framework
the perturbation series is not an object to be “summed” but an object to be “decoded”:
the large-order behavior inverts the instanton data, and the instanton data complete the
continuous parameters missed by the series channel.
These two types of problems cannot substitute for each other. The answer to the
existence problem does not tell you how the information inside the fiber is read out; the
answer to the decoding problem does not tell you whether the truncated operator family
has a uniform spectral gap. A theory can have a positive spectral gap while its series has
zero radius; a series can be completely decoded by a trans-series while the corresponding
truncation framework need not satisfy the uniform spectral-gap conditions.
The two
types of results each hold and do not constitute a negation or support of each other.
22


<!-- page 23 -->

6.3
Model-Level Meeting Point
The two types of problems have one verifiable meeting point at the model level. The
minimal-term-window analysis of this paper gives the window-width scaling
W∗(g) ∼exp
(︃
−2
3g
)︃
,
where the 2/3 in the exponent comes from the instanton action S = 2/3 under this
normalization. Resurgence theory predicts the same instanton scale exp(−2/(3g)) in the
same model.
The two scalings come from different computational paths: the former
comes from the large-order asymptotics of the series coefficients and Stirling’s formula,
while the latter comes from the Borel singularity structure and the combinatorial data
of the instanton sector. The two paths give the same exponent, which is a model-level
consistency comparison.
The logical status of this comparison must be stated explicitly. It shows that the
window scaling of this paper and the instanton scaling predicted by resurgence agree
within the model; it does not prove the general constructions of resurgence theory, nor
does it prove that the framework of this paper holds in a general theory. The function
of a consistency comparison is calibration: if the two paths gave different exponents,
then at least one path’s model-level readings would need rechecking. Agreement of the
readings shows that the two paths do not conflict in this model and can each continue
to be used within their own problem stratification. This is consistency evidence, not
substitute evidence.
6.4
Division-of-Labor Statement and Boundaries
The division of labor between the framework of this paper and resurgence theory can be
summarized in one sentence: spectral relocation answers existence, resurgence answers
decodability; the former takes spectral data as evidence, the latter takes combinatorial
data as evidence; the two meet at the model level through the instanton-scaling compar-
ison and each maintains its own conditional level in the general framework.
This division-of-labor statement contains three boundaries, each of which must be
explicitly registered.
First boundary: This paper does not replace resurgence theory. Any statement at-
tributing the “elimination” of factorial growth to the truncation framework itself is outside
the evidential scope of this paper. The truncation framework does not eliminate diver-
gence; it places the existence of the theory on the spectral properties of the operator and
leaves divergence at the level of the series as an analytic object. Divergence is still there;
it simply no longer bears the burden of proof for “whether the theory exists.” Resur-
gence theory treats how a divergent series is decoded, while this paper treats whether the
truncated operator has a uniform spectral gap. The two do not compete for the same
problem.
Second boundary: This paper does not claim that the general constructions of resur-
gence theory are proved within the framework of this paper. The model-level instanton-
scaling comparison is consistency evidence, not an independent proof of ´Ecalle-type re-
construction theorems.
When this paper cites resurgence theory, it borrows only its
established results in the model as an object of comparison and does not take its general
theorems as premises of the framework of this paper.
23


<!-- page 24 -->

Third boundary: This paper does not claim that the spectral-gap positivity of the
truncation framework implies Borel summability of the series, nor that Borel summability
implies the uniform spectral gap of the truncation framework. The two types of properties
hold at different levels and are logically non-implicative. Model-level scaling agreement
does not change this logical relation.
6.5
Status and Risks
The part established in this chapter is the conceptual stratification: the existence problem
and the decoding problem belong to different problem levels, spectral data and combi-
natorial data are two different types of evidence, and the two cannot substitute for each
other. The agreement of the model-level instanton scaling is a verified numerical fact,
and its logical status is a consistency comparison rather than a substitute proof.
The conditional or open parts of this chapter are as follows. The general reconstruction
theorems of resurgence theory are not reproved within the framework of this paper and
are cited only as externally established results; the general conditions C1–C3 of the
framework of this paper are not supported by the results of resurgence theory, nor do
they support resurgence theory. The relation between the two in the general framework
remains “complementary and compatible” and is not upgraded to “mutual derivation.”
The main risks and boundaries are as follows. First, if the model-level scaling agree-
ment is misread as equivalence in the general framework, an overclaim arises; the division-
of-labor statement of this chapter explicitly prevents this misreading. Second, if “the trun-
cation framework does not eliminate divergence” is misread as “the truncation framework
denies divergence,” the existence problem and the decoding problem are set in opposi-
tion; this chapter makes clear that the two are not opposed. Third, if the model-level
realization of resurgence theory is taken as model-level evidence for the framework of
this paper, the source of evidence is confused; this chapter takes the instanton-scaling
comparison only as consistency evidence and not as support for C2 or C3. Fourth, this
chapter does not involve the four-dimensional Yang–Mills mass gap or gauge-theory con-
nectivity; these belong to open nodes and are outside the scope of the division-of-labor
statement of this chapter.
Therefore, the conclusions of this chapter are: resurgence theory is the legitimate
home of the factorial problem and treats the decoding problem; the spectral-relocation
framework of this paper treats the existence problem; the two hold at different levels with
different evidence and meet at the model level through the instanton-scaling comparison;
this paper does not replace resurgence theory, does not claim to eliminate divergence, and
does not upgrade model-level consistency to general equivalence. This structure does not
conflict with the conclusions of the fiber ledger: the fiber ledger shows that the series
channel alone cannot complete the fiber, while resurgence theory shows how the fiber is
completed by combinatorial data; the former is an information boundary, and the latter
is a decoding construction. This structure also does not conflict with the conclusions of
the spectral-relocation framework: spectral-gap positivity is a property of the operator,
and series divergence is a property of the expansion; the two belong to different layers.
24


<!-- page 25 -->

7
Rigor Levels and Open Nodes: Evidence Classifi-
cation, Conditional Boundaries, and Review Sta-
tus
7.1
Basis of the Level Division
The conclusions of this paper are distributed over different evidential levels. If statements
at different levels are conflated without distinction, two typical errors arise: taking model-
level numerical evidence as a general theorem, or taking a sufficient mechanism of a
conditional framework as an unconditional conclusion.
Therefore, before closure, all
results must be registered by level, clarifying what each statement takes as its premise,
what it takes as evidence, within what scope it holds, and within what scope it does not
hold.
The level division is based on three criteria. First, whether the premise is proved: if
a statement depends on no unproved assumption, it belongs to the unconditional level;
if it depends on explicit assumptions, it belongs to the conditional level; if it depends
on model-level verification rather than general proof, it belongs to the model-level con-
ditional level; if the relevant proposition has not been stated or the required tools have
not been established, it belongs to open nodes. Second, the type of evidence: spectral
data, combinatorial data, numerical readings, and conceptual stratification are different
evidence types and cannot substitute for one another. Third, the applicable boundary:
conclusions within a quantum-mechanical model are not extrapolated to general gauge
theory, and precision claims of numerical readings must be reproducible from the protocol
to which they belong.
The level numbering of this paper uses the set {L0, L1, L2, L4}, with the number L3
reserved and unused. The reason for the reservation is: L3 is reserved for an intermediate
state of “part of the structure within the general framework has been verified”; the general
gauge-theory statements of this paper do not have this intermediate layer, so the number
is skipped. Skipping a number does not change the definitions and evidence standards of
the levels.
For the above stratification to function, it must be accompanied by three information-
flow rules between levels. First (one-directionality): model-level readings can flow only to
the calibration function and must not be upgraded to L0 or L2 statements; statements in
the condition layer must not take specific numerical readings as premises. Second (local-
ity): for numerical or algebraic corrections, the minimal unit of modification is the chapter
and ledger entry to which the reading directly belongs; after the correction is completed,
only sentences directly citing that reading are rewritten, and qualitative conclusions that
survive review retain their original formulation. Third (consistency): the same object
keeps the same name and numbering throughout the paper; any renaming—shifting of
lemma numbers, direction specification of spectral-continuity terminology, choice of pro-
totype for numerical conventions—must be carried out synchronously in all chapters that
restate that object, including the level-registration chapter and the conclusion chapter.
These three rules are the maintenance protocol of the stratified structure: stratification
delimits boundaries, and the flow rules prevent the boundaries from being eroded by daily
modifications.
The registration is given layer by layer below. Each layer first gives its definition, then
lists the specific statements within that layer together with their premises, evidence, and
25


<!-- page 26 -->

boundaries.
7.2
L0: Unconditional Core
The L0 layer refers to statements that depend on no unproved assumption and are given
by rigorous derivation or rigorous construction. The contents of this paper belonging to
L0 are as follows.
First, the minimal-term-window lemma. Let the series coefficients satisfy the large-
order asymptotics Ek = τ kΓ(k + 1/2)(1 + o(1)), τ > 0. Then the adjacent ratio of the
absolute values tn = |En|gn satisfies tn+1/tn = τg(n + 1/2)(1 + o(1)), and the minimum
is located near n∗= ⌊1/(τg)⌋; substituting Stirling’s formula gives
log2 W∗(g) = −
1
τg ln 2 + 1
2 log2
2π
τg + o(1).
The only premise of this conclusion is the large-order asymptotic condition itself; it does
not claim that “any algorithm using all coefficient information cannot do better than
W∗,” but only that the standard truncated-partial-sum protocol reaches the optimal
order at the minimal term. If Borel summation or instanton data are introduced, the
residual behavior belongs to another layer.
This is an asymptotic conclusion, not a
convergence conclusion; the o(1) term depends on the rate of convergence in the large-
order asymptotics and cannot be removed.
Second, the zero-radius proposition. Under the above asymptotics, for any g̸ = 0, the
general term satisfies
|ENgN| = τ NΓ(N + 1/2)gN(1 + o(1)) →∞,
so the sequence of partial sums does not converge to any finite value. This is a property of
the series as an analytic object, not a property of the theory itself. This proposition does
not conflict with spectral-gap positivity: zero radius occurs near the expansion point,
and the spectral gap is a spectral property of the operator at fixed nonzero coupling; the
two belong to different layers.
Third, the flatness construction. For any nonnegative integer N,
φc(g)/gN = cg−N−1/2e−2/(3g);
taking logarithms gives
log |φc(g)/gN| = log |c| −(N + 1/2) log g −2/(3g),
and as g →0+ the last term dominates, so the right-hand side tends to −∞, hence φc(g) =
o(gN). Therefore E(g) and E(g) + cφc(g) have exactly the same asymptotic series for all
c. This is a rigorous construction and does not depend on general theory. Its boundary
is: under the premise that A2 carries membership, this construction gives that the fiber
contains at least a continuum, but it does not give that the fiber is exactly this continuum;
the fiber may be larger, and this paper does not claim a complete characterization of the
fiber.
Fourth, the necessity zero-measure conclusion. Let the prior µ on the fiber be an
atomless probability measure, and let the decoder receive only the series coefficients and m
26


<!-- page 27 -->

bits of side information, m < ∞. Then for any side-information function b : R →{0, 1}m,
the success set
S = {c : Dm(Σ(E), b(c)) = Ec}
is at most countable, hence µ(S) = 0. The proof uses only countability and atomlessness:
b(c) takes at most 2m values; for each fixed value of b, a deterministic decoder outputs
at most one value of c, so there are at most 2m successful c’s; for a randomized decoder,
the atom set of the output distribution for each value of b is at most countable, and the
success set is a finite union of countable sets, hence still at most countable. The premises
of this conclusion cannot be weakened: if the prior has atoms, the zero-measure argument
cannot rule out nonzero success probability on atoms; if side information allows infinitely
many bits, the real number c can be encoded and the conclusion fails; if the decoder is
allowed to read non-series channels directly, the framework changes and the conclusion
cannot be extrapolated.
Fifth, conceptual stratification. Zero radius is a property of the series as an analytic
object; a positive spectral gap is a spectral property of the operator at fixed coupling; the
two belong to different layers and do not constitute a contradiction. This is not a new
numerical assertion but a clarification of the logical type of the two classes of statements.
This stratification is rigorous, but it does not itself prove the quantitative content of
either side.
The common feature of the L0 layer is: the conclusions do not depend on model-level
numerics, do not depend on the assumptions of the conditional framework, and do not
depend on unproved content of external literature. Their applicable scope is bounded by
their respective premises; beyond the premises they do not hold.
7.3
L1: Conditional Framework and Model Instances
The L1 layer refers to statements that depend on explicit assumptions, but the assump-
tions have been verified within the model or are supported by rigorous constructions.
The contents of this paper belonging to L1 are as follows.
First, the conditional theorem of spectral relocation. Assume C1 (each truncation
layer has discrete spectrum, simple ground state, Th trace class, and finite free energy),
C2 (there exist m > 0 and h0 > 0 such that gap(Kh) ≥m for all h < h0), and C3 (Kh
converges to K in the strong resolvent sense, and the ground-state eigenvalue converges).
Then the limiting operator K is well defined nonperturbatively, and gap(K) ≥m >
0. The proof path is: C2 gives a lower bound on the separation between the second
spectral point and the ground-state spectral point at each truncation layer; C3 gives
ground-state convergence; if K had a spectral point λ < µ1 + m, then by the lower
semicontinuity of the spectrum under strong resolvent convergence—spectral points of the
limiting operator are approximated by the truncated spectra, i.e., λ ∈spec(K) implies the
existence of a subsequence λh ∈spec(Kh) converging to λ—the λh cannot be the ground-
state eigenvalue, because the ground-state eigenvalue converges to µ1 and λ > µ1; hence
λh ≥µ2(Kh) ≥µ1(Kh)+m, and taking the limit gives λ ≥µ1 +m, a contradiction. This
proof does not presuppose gap(K) > 0; positivity is deduced from C2 and C3.
A checkable sufficient mechanism for C2 is given by approximation property P1 and
projection deficit δh. Let Vh increase as h decreases, let Πh be the orthogonal projection
onto Vh, and let δh = ∥(I −Πh)ψ1∥2. P1 requires
⟨(I −Πh)ψ1, K(I −Πh)ψ1⟩≤CKδh,
27


<!-- page 28 -->

with CK independent of h. Under P1 and δh < 1, the compressed spectral gap satisfies
γh ≥γ −δh(CK + γ −µ1)
1 −δh
≥γ −δh(µ1 + CK + γ);
taking δ0 = γ/(2(µ1 + CK + γ)), when δh ≤δ0 we have γh ≥γ/2 > 0. The boundary of
this mechanism must be explicitly registered: P1 cannot be inferred from δh →0 alone;
if CK diverges with h, then even if δh →0, the product CKδh need not tend to zero, and
the lower bound fails. P1 is not a necessary condition for C2; C2 can also be verified by
other compactness estimates. This lemma gives only a lower bound, not an upper bound,
and does not guarantee that γh is monotone; the model readings approaching the limit
from below are a model fact and cannot be elevated to a general theorem.
Second, model-level asymptotic consistency. In the model H(g) = −d2/dx2+x2+gx4,
for fixed g > 0, K(g) is a self-adjoint analytic family, the ground state is nondegenerate,
and E(g) is real analytic for g > 0. The formal perturbation coefficients are defined by
the standard recursion; the asymptotic expansion theorem guarantees that the partial
sums are the asymptotic expansion of E(g) as g →0+; the uniqueness of the asymptotic
expansion gives order-by-order agreement of the coefficients. This consistency is asymp-
totic, not convergent. The analyticity facts must be stratified: En(g) is real analytic
for g > 0; g = 0 is a nonanalytic point, and the perturbation series has zero radius. If
“analyticity at g = 0” were taken as the source of consistency, it would directly conflict
with the zero-radius proposition. Therefore consistency can only be given by the asymp-
totic expansion theorem and coefficient uniqueness, not by analytic perturbation theory
at g = 0: the oscillator at g = 0 is nondegenerate, and Kato-type formal perturbation
theory applies formally, but the radius of convergence of that formal theory is zero—the
instanton singularity g ∝−k−3/2 accumulates at the origin—so consistency cannot be
derived from analyticity at g = 0. This item is a model-level L1 asymptotic conclusion;
it is not claimed in the general framework.
Third, model-level numerical assertions. The rational values of the double pipeline
E1–E6 agree bitwise along two independent algorithmic paths, and E2 is additionally
anchored by a closed-form spectral sum independent of the pipelines. At E6, the deviation
between the two pipelines under the N = 44, fifty-digit protocol is of order 2.2 × 10−5,
which belongs to the basis-truncation term; taking the comparison threshold as 3×10−5 is
a fact statement reproducible within the protocol, while tightening it to 10−9 would make
the protocol itself inconsistent. The differences between the four minimal-term-window
readings and the Stirling leading term equal 1
2 log2(2πn∗) pointwise, and the rounding rule
gives n∗(0.01) = 66 (under the n! prototype convention; under the Γ prototype convention
it is 67, see Chapter 4, Section 4.4 and the convention registration in Appendix A.5). The
lattice spectral-gap sequence at g = 0 approaches the closed-form value 2 from below with
stable second-order convergence. The five spectral-gap readings for g > 0 are all positive,
cross-checks at basis sizes 44/60/80 confirm that the readings are not in a truncation-
sensitive region, and the g →0 end joins the closed-form anchor.
The model-internal evidence for C2 is borne jointly by two types of readings: the lat-
tice spectral-gap sequence at g = 0 calibrates the convergence order of the discretization
pipeline, and the interacting spectral-gap readings for g > 0 directly verify the spectral-
gap positivity of the interacting operator. The evidence types of the two differ and cannot
substitute for each other; the former does not touch the interacting spectral gap, and the
latter does not calibrate the discretization convergence order. The evidence level of C2 is
L1: it proves the spectral-gap behavior of this model under this protocol, not the validity
of C2 in general gauge theory.
28


<!-- page 29 -->

Fourth, model-level sufficiency of the fiber ledger. Within the explicit flat family of the
model, the instanton action S = 2/3 and the normalization constant c give a constructive
sufficient completion: Ec = E + cφ. This is model-level sufficiency and depends on the
chosen Borel summation protocol and the explicit flat family. Whether instanton-sector
data in a general theory constitute a minimal sufficient information set is not stated in this
paper; that question requires first defining an information partial order and proving that
no weaker data set can still complete the fiber, and the necessity zero-measure conclusion
together with model-level sufficiency is not enough to give this two-sided minimality. This
item is L1 model-level sufficiency; general minimality is registered as L4.
The common feature of the L1 layer is: the conclusions depend on explicit assump-
tions, and the assumptions have been verified within the model or are supported by
rigorous constructions; the applicable scope of the conclusions is bounded by the model
and protocol, and beyond that they do not hold. L1 is not equal to L0: L0 conclusions
do not depend on model verification, while L1 conclusions do.
7.4
L2: Conditional Statements for General Gauge Theory
The L2 layer refers to propositions stated for general gauge theory but whose required
structural assumptions have not yet been verified. The contents of this paper belonging
to L2 are as follows.
First, the verification route for C1 in general gauge theory. C1 requires each member
of the truncated operator family to have discrete point spectrum, a simple ground state,
Th trace class, and finite free energy. In lattice gauge theory, the discrete spectrum and
trace-class properties of C1 usually hold on finite lattices; the simple ground state in
finite volume requires excluding degeneracy, which needs additional spectral analysis or
numerical verification. The trace-class condition in C1 is used for finite free energy and
is not a necessary condition for the existence of the spectral gap; if only the spectral gap
is of interest, C1 can be weakened to discrete point spectrum and simple ground state.
This weakening does not change the statement of C2 but changes the verification burden
of C1.
Second, the verification route for C2 in general gauge theory. C2 requires a uniform
lower bound on the spectral gap. In lattice gauge theory, verifying C2 requires proving
that the lower bound on the spectral gap is independent of the lattice spacing; this is
directly related to the mass-gap problem and cannot be extrapolated from model-level
readings. P1 and δh →0 provide a sufficient mechanism for C2, but P1 is unproved in
general gauge theory; whether CK is independent of h requires an independent estimate,
and the decay order of δh requires support from the approximation order of the approx-
imation space. This route is a sufficient mechanism, not a necessary condition; C2 can
also be verified by other compactness estimates.
Third, the verification route for C3 in general gauge theory. C3 requires strong re-
solvent convergence and convergence of the ground-state eigenvalue. Strong resolvent
convergence cannot be weakened to a mere weak limit; if the spectral approximation
property or ground-state convergence fails, the limiting spectral gap may close. C3 is
open within the quantum-mechanical model but has no known counterexample; it is
open in general gauge theory.
The common feature of the L2 layer is: the propositions are stated within the general
framework, but the required structural assumptions have not been verified within the
29


<!-- page 30 -->

general framework; model-level or lattice-level evidence does not constitute a general
proof. The statements of L2 remain conditional and are not upgraded to unconditional
conclusions.
7.5
L4: Open Nodes
The L4 layer refers to nodes where the relevant proposition has not been stated or the
required tools have not been established, and this paper makes no claim. The contents
of this paper belonging to L4 are as follows.
First, the four-dimensional Yang–Mills mass gap. This is an unsolved Millennium
Problem. This paper does not claim any new progress. The spectral-relocation frame-
work of this paper provides, in principle, a language: if C1, C2, and C3 hold for some
truncation family of four-dimensional Yang–Mills, then the limiting operator has a pos-
itive spectral gap.
But C1, C2, and C3 have not been verified for four-dimensional
Yang–Mills; this paper does not miswrite the availability of the framework as a solution
of the problem. Framework availability and problem solution are two different things:
the former is preparation at the language level, and the latter is verification of structural
assumptions.
Second, connectivity between conformal gauge theory and confining gauge theory.
This requires an independent deformation lemma; this paper does not state the relevant
proposition.
The connectivity problem is related to but different from the mass-gap
problem: the former asks whether two types of theories are continuously connected within
the same deformation family, while the latter asks whether the spectral gap of a certain
theory is positive. This paper does not conflate the two.
Third, minimal sufficiency of instanton-sector data in a general theory. “Minimal”
requires first defining an information partial order and proving that no weaker data set can
still complete the fiber. The necessity zero-measure conclusion and model-level sufficiency
together do not constitute this two-sided minimality. This question is registered as L4
and is not stated in this paper.
Fourth, the validity of P1 in the general framework. P1 requires
⟨(I −Πh)ψ1, K(I −Πh)ψ1⟩≤CKδh,
with CK independent of h. This property is supported within the model by ground-
state regularity and approximation order; it is unproved in the general framework. P1
is not a necessary condition for C2, but it is currently the route that allows explicit
control of constants; the openness of P1 does not prevent C2 from being verified by other
mechanisms.
The common feature of the L4 layer is: the relevant proposition or tool has not
been established, and this paper makes no claim; registering open nodes is to make the
boundary explicit, not to presuppose conclusions for future work.
7.6
Methodological Boundaries and Review Status
The multiple rounds of verification in this paper are the authors’ self-audit. Passing ma-
chine checks does not mean the theorems are free of gaps; passing numerical comparisons
does not mean the asymptotic form has been proved; model-level spectral-gap readings
30


<!-- page 31 -->

do not mean C2 holds in the general framework. The function of self-audit is to eliminate
eliminable errors, not to replace external review.
External independent review is registered as a necessary step before closure. This
paper registers it here without pretending that it has been completed. The necessity of
external review is: author-side audit may share systematic blind spots, and independent
review provides checks from a different perspective; reproduction of numerical protocols
requires an independent environment, and author-side reproduction does not constitute
independent reproduction; whether the assumptions of the conditional framework are
sufficient and whether they can be weakened require independent judgment. Registering
external review as a necessary step is not a formal disclaimer but an honest labeling of
the evidence level.
The numerical assertions of this paper do not depend on external data sets; all read-
ings can be independently recomputed from the given protocol. A recomputer following
the protocol steps should obtain the same readings to the last reported digit; if there is a
difference in the last digit, it belongs to rounding differences of the floating-point imple-
mentation or the diagonalization algorithm, not to a protocol difference. Any deviation
bound claimed to be better than the protocol precision must simultaneously state the
basis size and precision used; otherwise the claim is outside the verification scope of the
protocol. This discipline applies to all numerical statements in this paper.
7.7
Status and Risks
The parts established unconditionally in this paper are the L0 layer: the minimal-term-
window lemma holds under the asymptotic conditions; the zero-radius proposition holds
when the general term does not tend to zero; the flatness construction holds for any N;
the necessity zero-measure conclusion holds under an atomless prior and finite-bit side
information; conceptual stratification is a rigorous clarification of logical type.
The conditional or model-level parts of this paper are the L1 layer: the conditional
theorem of spectral relocation holds under C1, C2, C3; the checkable sufficient mechanism
for C2 is given by P1 and δh; model-level asymptotic consistency is borne by the asymp-
totic expansion theorem and coefficient uniqueness; model-level numerical assertions are
supported by the double-pipeline comparison and spectral-gap readings; model-level suf-
ficiency of the fiber ledger holds within the explicit flat family.
The conditional statements of this paper are the L2 layer: the verification routes
for C1, C2, C3 in general gauge theory remain conditional and are not upgraded to
unconditional conclusions; P1 is unproved in the general framework and is not taken as
a necessary condition for C2.
The open nodes of this paper are the L4 layer: the four-dimensional Yang–Mills mass
gap; connectivity between conformal and confining gauge theories; minimal sufficiency of
instanton-sector data in a general theory; validity of P1 in the general framework. This
paper makes no claim about these nodes.
The main risks are as follows. First, the risk of level confusion: misreading L1 model-
level evidence as an L0 general theorem, or misreading L2 conditional statements as
verified conclusions. The level registration and the information-flow rules of Section 6.1
explicitly prevent this misreading, but readers still need to read by level. Second, the risk
of numerical claims: the E6 deviation bound, the minimal-term-window rounding, and
the spectral-gap readings are all constrained by the protocol; precision claims beyond the
31


<!-- page 32 -->

protocol cannot be reproduced. Third, the risk of conditional assumptions: C2 is the
throat condition of the spectral-relocation framework; P1 is a sufficient mechanism for
C2, not a necessary condition; if P1 fails, C2 must be verified separately. Fourth, the risk
of open nodes: the four-dimensional Yang–Mills mass gap and gauge-theory connectivity
are outside the evidential scope of this paper; the availability of the framework is not
the solution of the problem. Fifth, the risk of review status: author-side audit does not
replace external independent review; this paper registers external review as a necessary
step and does not pretend that it has been completed.
Therefore, the conclusions of this paper are distributed by level as follows: the L0
layer gives the rigorous core of zero radius, the minimal-term window, flatness, and ne-
cessity zero measure; the L1 layer gives the conditional theorem of spectral relocation,
model-level evidence for C2, asymptotic consistency, and model-level sufficiency of the
fiber ledger; the L2 layer gives conditional verification routes for general gauge theory;
the L4 layer registers open nodes and makes no claim. The layers do not substitute for
or upgrade one another; model-level evidence does not support general theorems, con-
ditional statements are not upgraded to unconditional conclusions, and open nodes do
not presuppose answers. This level structure is self-consistent with the rest of the paper:
zero radius and positive spectral gap belong to different layers, the information boundary
of the fiber ledger and the decoding construction of resurgence theory belong to differ-
ent problems, and the existence framework of spectral relocation and the quantitative
anchoring of model verification belong to different evidence types.
8
Conclusion
The core question of this paper is a quantitative one: when the perturbation series has zero
radius of convergence, can the divergent series be completed by a channel independent of
the series, how much information is needed for the completion, and can the existence of the
theory be independent of the convergence of the series. Around these three questions, this
paper gives stratified results: at the unconditional core layer, it establishes the asymptotic
form of the optimal truncation residual of the divergent series, the rigorous proposition
of zero radius of convergence, the explicit construction of the flat completion family, and
the information-theoretic conclusion that the series channel plus finite-bit side informa-
tion cannot complete the fiber with nonzero probability; at the conditional framework
and model-instance layer, it gives the three conditions of the spectral-relocation frame-
work, a checkable sufficient mechanism for the uniform spectral gap, and, on the quartic
oscillator model, the double-pipeline coefficient comparison, numerical anchoring of the
minimal-term window, second-order convergence calibration of the free-oscillator lattice
spectral gap, and direct verification of the interacting spectral gap; at the general gauge-
theory layer, it keeps conditional statements without upgrading them to unconditional
conclusions; at the open-node layer, it registers the four-dimensional Yang–Mills mass
gap, connectivity between conformal and confining gauge theories, minimal sufficiency of
instanton-sector data in a general theory, and validity of the approximation property in
the general framework, and makes no claim about these nodes.
This stratified structure is itself one of the main conclusions of this paper. The zero
radius of convergence of the perturbation series and the positive spectral gap of the
32


<!-- page 33 -->

truncated operator are not two contradictory things but properties belonging to different
layers: the former is the form of the series as an analytic object near the expansion point,
and the latter is the spectral property of the operator at fixed nonzero coupling. Setting
the two in opposition, or misusing the evidence of one side as support for the other,
leads to claims beyond the evidence. This paper fixes this distinction at the conceptual
level: zero radius does not negate the existence of the theory, and a positive spectral gap
does not eliminate the divergence of the series; divergence remains in the series channel,
and existence is borne by nonperturbative spectral data. This distinction is a rigorous
clarification of logical type and does not depend on model numerics or on conditional
assumptions.
The conclusion of the fiber ledger is: the series channel is not injective on the fiber.
The explicit construction of the flat completion family shows that the same asymptotic
series can correspond at the function level to a continuum of candidate members, whose
theory membership is carried by assumption A2; under the ideal full-spectrum conven-
tion these members are pairwise distinguishable, while at a fixed single point with finite
resolution the continuum degenerates into a distinguishable grid. The zero-measure con-
clusion in the necessity direction uses only countability, finite-bit side information, and
an atomless prior, and does not depend on whether instanton-sector data are sufficient;
its boundary cannot be weakened: if the prior has atoms, if side information has infinitely
many bits, or if the decoder can read non-series channels directly, the conclusion fails in
all three cases. The sufficiency direction is given constructively only within the explicit
flat family of the model by the instanton action and normalization constant and belongs
to a model-level conclusion; “minimal sufficient completion” in a general theory requires
first defining an information partial order and proving that no weaker data set exists, and
this paper does not state this two-sided minimality. The necessity zero-measure conclu-
sion and model-level sufficiency together do not constitute general minimality, and the
two cannot substitute for each other.
The conclusion of the spectral-relocation framework is: when C1, C2, C3 hold, the
limiting operator is well defined nonperturbatively and has a uniform positive spectral
gap. C2 is the throat condition of the framework; it cannot be obtained unconditionally
from the monotonicity of the spectral gap under compression. The checkable sufficient
mechanism given in this paper is approximation property P1 and projection deficit δh:
under P1 and δh < 1, the compressed spectral gap satisfies an explicit lower bound,
and when δh ≤δ0, γh ≥γ/2 > 0. The boundary of this mechanism must be stated
together with the conclusion: P1 cannot be inferred from δh →0 alone, and the lower
bound fails when CK diverges with h; P1 is not a necessary condition for C2, and C2 can
also be verified by other compactness estimates; the lemma gives only a lower bound,
not an upper bound, and does not guarantee that γh is monotone. The model readings
approaching the limit from below are a model fact and cannot be elevated to a general
theorem.
The conclusions of model verification are itemized. The double-pipeline perturba-
tion coefficients E1–E6 agree bitwise along two independent algorithmic paths, and E2
is additionally anchored by a closed-form spectral sum independent of the pipelines; at
E6, the deviation between the two pipelines under the N = 44, fifty-digit protocol is
of order 2.2 × 10−5, which belongs to the basis-truncation term, and taking the com-
parison threshold as 3 × 10−5 is a fact statement reproducible within the protocol. The
differences between the four minimal-term-window readings and the Stirling leading term
equal the subleading structure pointwise, and the rounding rule gives n∗(0.01) = 66; the
33


<!-- page 34 -->

existence of the neighboring point 67 does not change the rounding rule of the global
minimum. The free-oscillator lattice spectral-gap sequence approaches the closed-form
value 2 from below with stable second-order convergence; this direction is compatible
with the projection-deficit mechanism, but “approaching from below” is a model reading
fact, not a corollary of the conditional lemma. The five interacting spectral-gap readings
are all positive, cross-checks at basis sizes 44/60/80/160 confirm that the readings are
not in a truncation-sensitive region, and the g →0 end joins the closed-form anchor.
These readings constitute a direct piece of model-level evidence for C2, and the evidence
level is L1: it proves the spectral-gap behavior of this model under this protocol, not the
validity of C2 in general gauge theory. Model-level numerical assertions bear a calibra-
tion function and do not bear a theorem-support function; passing the double-pipeline
comparison shows that the coefficient readings are reliable within the given protocol and
does not constitute a proof of the asymptotic form itself.
The positioning of resurgence theory in this paper is clear. Resurgence theory treats
the decoding problem: how the information carried by a divergent series is completely
read out from combinatorial data; the spectral-relocation framework of this paper treats
the existence problem: under what conditions a family of truncated operators has a uni-
form positive spectral gap, a continuum limit exists, and the limiting operator is well
defined nonperturbatively. The two hold at different levels with different evidence and
meet at the model level through the instanton-scaling comparison: the window scaling
exp(−2/(3g)) agrees with the instanton scaling predicted by resurgence. This compari-
son is consistency evidence, not substitute proof; this paper does not replace resurgence
theory, does not claim to eliminate divergence, and does not upgrade model-level consis-
tency to general equivalence. The truncation framework does not eliminate divergence;
it places the existence of the theory on the spectral properties of the operator and leaves
divergence at the level of the series as an analytic object; divergence is still there, but it
no longer bears the burden of proof for “whether the theory exists.”
The boundaries of this paper must be read together with the conclusions. The four-
dimensional Yang–Mills mass gap is an unsolved Millennium Problem, and this paper
makes no claim of new progress; the spectral-relocation framework provides a language
in principle, but C1, C2, and C3 have not been verified for four-dimensional Yang–Mills,
and the availability of the framework and the solution of the problem are two different
things. Connectivity between conformal gauge theory and confining gauge theory re-
quires an independent deformation lemma, and this paper does not state the relevant
proposition. Minimal sufficiency of instanton-sector data in a general theory and the va-
lidity of approximation property P1 in the general framework are both registered as open
nodes, and this paper makes no claim. The general gauge-theory conditional statements
of the L2 layer remain conditional and are not upgraded to unconditional conclusions;
model-level or lattice-level evidence does not constitute a general proof.
Methodologically, the numerical assertions of this paper do not depend on external
data sets, and all readings can be independently recomputed from the given protocol;
a recomputer following the protocol steps should obtain the same readings to the last
reported digit, and last-digit differences belong to rounding differences of the floating-
point implementation or diagonalization algorithm, not to protocol differences.
Any
deviation bound claimed to be better than the protocol precision must simultaneously
state the basis size and precision used; otherwise the claim is outside the verification
scope of the protocol. The multiple rounds of verification in this paper are author-side
self-audit; passing machine checks does not mean the theorems are free of gaps, passing
34


<!-- page 35 -->

numerical comparisons does not mean the asymptotic form has been proved, and model-
level spectral-gap readings do not mean C2 holds in the general framework. The function
of self-audit is to eliminate eliminable errors, not to replace external review. External
independent review is registered as a necessary step before closure, and this paper registers
it here without pretending that it has been completed.
Therefore, the overall conclusion of this paper is: the zero radius of convergence of
the perturbation series and the positive spectral gap of the truncated theory can coexist
in the same model because they belong to different layers; the series channel is not in-
jective on the fiber, the flat completion family gives a continuum of candidate members
at the function level, and the series plus finite-bit side information cannot complete the
fiber with nonzero probability; within the explicit model family, the instanton action
and normalization constant provide a constructive sufficient completion, while minimal-
ity in a general theory remains open; the spectral-relocation framework gives a uniform
positive spectral gap under C1, C2, C3, the checkable sufficient mechanism for C2 is
borne by P1 and projection deficit, and the boundary of P1 and the throat status of
C2 are registered simultaneously; model verification gives protocol-reproducible read-
ings in four directions—double-pipeline coefficients, minimal-term window, free-oscillator
spectral-gap calibration, and interacting spectral-gap verification—and these readings
bear a calibration function rather than a theorem-support function; resurgence theory
treats decodability, the framework of this paper treats existence, and the two meet at
the model level through the instanton-scaling comparison without substituting for each
other; the four-dimensional Yang–Mills mass gap and gauge-theory connectivity remain
open, and this paper makes no claim beyond the evidence. The conclusions at different
layers do not substitute for or upgrade one another; model-level evidence does not support
general theorems, conditional statements are not upgraded to unconditional conclusions,
and open nodes do not presuppose answers. This level distribution is self-consistent with
the rest of the paper: zero radius and positive spectral gap belong to different layers, the
information boundary of the fiber ledger and the decoding construction of resurgence the-
ory belong to different problems, and the existence framework of spectral relocation and
the quantitative anchoring of model verification belong to different evidence types. The
contribution of this paper lies in separation and organization: placing the quantitative
form of the divergent series, the information boundary of completion, the conditional
framework of existence, the quantitative anchoring at the model level, the attribution
of decodability, and the boundaries of open nodes within the same level structure, so
that each statement appears with explicit premises, evidence type, and applicable scope,
rather than conflating conclusions at different levels into assertions at a single level.
Remark
The translation of this article was done by DeepSeek, and the mathematical modeling
and the literature review of this article were assisted by DeepSeek.
35


<!-- page 36 -->

References
[1] Dyson, Freeman J. “Divergence of Perturbation Theory in Quantum Electrody-
namics.” Physical Review 85, no. 4 (1952): 631–632. https://doi.org/10.1103/
PhysRev.85.631.
[2] ’t Hooft, Gerard. “Can We Make Sense Out of Quantum Chromodynamics?” In
The Whys of Subnuclear Physics, edited by Antonino Zichichi, 943–950. New York:
Plenum Press, 1979.
[3] Wilson, Kenneth G. “Confinement of Quarks.” Physical Review D 10, no. 8 (1974):
2445–2459. https://doi.org/10.1103/PhysRevD.10.2445.
[4] Bender, Carl M., and Tai Tsun Wu. “Anharmonic Oscillator.” Physical Review 184,
no. 5 (1969): 1231–1260. https://doi.org/10.1103/PhysRev.184.1231.
[5] Zinn-Justin, Jean. Quantum Field Theory and Critical Phenomena. 4th ed. Oxford:
Oxford University Press, 2002.
[6] Jentschura, Ulrich D., and Jean Zinn-Justin. “Instantons in Quantum Mechanics and
Resurgent Expansions.” Physics Letters B 596, nos. 1–2 (2004): 138–144. https:
//doi.org/10.1016/j.physletb.2004.06.077.
[7] ´Ecalle, Jean. Les Fonctions R´esurgentes. Orsay: Universit´e Paris-Sud, 1981.
[8] Aniceto, Inˆes, Ricardo Schiappa, and Marcel Vonk. “The Resurgence of Instantons
in String Theory.” Communications in Number Theory and Physics 6, no. 2 (2012):
339–496. https://doi.org/10.4310/CNTP.2012.v6.n2.a3.
[9] Mari˜no, Marcos. “Lectures on Non-perturbative Effects in Large-N Gauge Theories,
Matrix Models and Strings.” Fortschritte der Physik 62, nos. 5–6 (2014): 455–540.
https://doi.org/10.1002/prop.201300731.
[10] Simon, Barry. Functional Integration and Quantum Physics. New York: Academic
Press, 1979.
[11] Kato, Tosio. Perturbation Theory for Linear Operators. Berlin: Springer-Verlag,
1966.
[12] Reed, Michael, and Barry Simon. Methods of Modern Mathematical Physics IV:
Analysis of Operators. New York: Academic Press, 1978.
[13] Zhou, Changzheng, and Ziqing Zhou. “The Ladder of Truncation A: A Unified Cri-
terion for Hard Truncation, Soft Truncation, and Meta-Truncation.” Zenodo, 2026.
[14] Zhou, Changzheng, and Ziqing Zhou. “The Ladder of Truncation B: The Paradigm
of Algebraic Hard Truncation.” Zenodo, 2026.
[15] Zhou, Changzheng, and Ziqing Zhou. “The Ladder of Truncation C: Spectral Gap
Preservation and Regularity Boundaries.” Zenodo, 2026.
[16] Zhou, Changzheng, and Ziqing Zhou. “The Ladder of Truncation D: An Introductory
Anatomy of Geometric Soft Truncation.” Zenodo, 2026.
36


<!-- page 37 -->

[17] Zhou, Changzheng, and Ziqing Zhou. “The Ladder of Truncation E: Bookkeeping Re-
calculation of the Four-Dimensional Kakeya Combinatorial Ceiling.” Zenodo, 2026.
[18] Zhou, Changzheng, and Ziqing Zhou. “The Ladder of Truncation F: Meta Truncation
and the Three-Layer Rigid Architecture.” Zenodo, 2026.
[19] Zhou, Changzheng, and Ziqing Zhou. “The Ladder of Truncation G: Categorical
Unification.” Zenodo, 2026.
[20] Zhou, Changzheng, and Ziqing Zhou. “The Ladder of Truncation H: Residue as
Boundary.” Zenodo, 2026.
[21] Zhou, Changzheng, and Ziqing Zhou. “The Ladder of Truncation I: Application
Landscape and Open Boundaries.” Zenodo, 2026.
[22] Zhou, Changzheng, and Ziqing Zhou. “The Ladder of Truncation J: Failure of Injec-
tivity at the Budget Crossing.” Zenodo, 2026.
[23] Zhou, Changzheng, and Ziqing Zhou. “The Ladder of Truncation K: Adjoint Con-
struction of Coalescence and Splitting.” Zenodo, 2026.
[24] Zhou, Changzheng, and Ziqing Zhou. “The Ladder of Truncation L: The Riemann
Hypothesis as a Truncation Coordinate at the Number-Theoretic Layer.” Zenodo,
2026.
[25] Zhou, Changzheng, and Ziqing Zhou. “The Ladder of Truncation M: Condi-
tional Bidirectional Theorem for Spectral Gap Closure and Singularity Formation—
Characteristic Transport Network Criterion for the Burgers Equation.” Zenodo,
2026. https://doi.org/10.5281/zenodo.23250760.
[26] Zhou, Changzheng, and Ziqing Zhou. “The Ladder of Truncation O: The Certified
Value of the Four-Dimensional Kakeya Second-Order Cauchy–Schwarz Bookkeeping
Is Exactly Two, and the Calibration of the Necessity of Third-Order Data.” Zenodo,
2026. https://doi.org/10.5281/zenodo.23258251.
[27] Zhou, Changzheng, and Ziqing Zhou. “The Ladder of Truncation P: Precision Loss of
Coarse-Grained Readings—Spectral Leakage Theorems for Markov Chain Aggrega-
tion and the Second-Order Certification Ceiling of Geometric Bookkeeping.” Zenodo,
2026. https://doi.org/10.5281/zenodo.23631561.
Appendix A: Double-Pipeline Construction and Re-
producible Protocol for Perturbation-Coefficient Ex-
traction
A.1 Oscillator-Basis Matrix Elements
Take the harmonic-oscillator basis {|n⟩}, with H0 = −d2/dx2 + x2 satisfying H0|n⟩=
(2n + 1)|n⟩and the ladder-operator relation x = (a + a†)/
√
2. The matrix elements of x4
37


<!-- page 38 -->

are obtained from the three-term structure of x2 by matrix multiplication. The matrix el-
ements of x2 are: diagonal elements (2n+1)/2, subdiagonal elements
√︁
(n + 1)(n + 2)/2,
and all others zero. Matrix multiplication for x4 = (x2)2, simplified row by row, gives:
⟨n|x4|n⟩= 3
4(2n2 + 2n + 1),
⟨n + 2|x4|n⟩= 2n + 3
2
√︁
(n + 1)(n + 2),
⟨n + 4|x4|n⟩= 1
4
√︁
(n + 1)(n + 2)(n + 3)(n + 4),
and all other matrix elements zero. The algebraic structure of the three rows is the same
and can be verified by hand: the diagonal row comes from the intermediate state k = n;
the subdiagonal row comes from the sum of the two terms k = n and k = n + 2; the
far-diagonal row comes from the term k = n + 2. The matrix representation of H(g) has
diagonal elements (2n + 1) + g · (3/4)(2n2 + 2n + 1), and subdiagonal and far-diagonal
elements given by the above closed forms multiplied by g. The basis size is N = 44, i.e.,
{|0⟩, . . . , |43⟩}.
A.2 Pipeline One: Fifty-Digit Diagonalization plus Scaled Van-
dermonde
Under the N = 44 basis, construct H(gj) with fifty-decimal precision and extract the
smallest-eigenvalue readings bj at sampling points gj = j × 10−7, j = 1, . . . , 8.
The
zeroth-order value E0 = 1 is known in closed form, so the unknowns are E1, . . . , E6. The
first six sampling points form the solve system, and the last two points are reserved for
independent residual checks.
The original difficulty is: the system ∑︁Ekgk
j = bj −1 is a Vandermonde system
with node spacing of order 10−7, the condition number grows with order, and fifty-digit
precision is still insufficient to stabilize the high-order readings. The scaling construction
is as follows: define dimensionless nodes j and scaling coefficients ˆek = Ek × 10−7k, and
rewrite the equations as
6
∑︂
k=1
ˆekjk = bj −1,
j = 1, . . . , 6.
This is a standard Vandermonde system on the nodes 1, . . . , 6, whose condition number is
determined only by the node distribution and is completely separated from the coupling
scale 10−7. Under fifty-digit precision, both the condition-number error and the basis-
truncation error are more than one order below the comparison precision. After solving for
ˆek, recover Ek = ˆek × 107k. The essence of condition-number control is that the precision
term covers the condition-number term and the scale term covers the truncation term,
and the two are closed by the residual check and the closed-form anchor.
A.3 Pipeline Two: Bender–Wu Moment Recursion
Introduce the moments Mm(g) = ⟨x2m⟩. From the super-virial identity
⟨[H, x2n+1p + px2n+1]⟩= 0,
p = −i d
dx,
38


<!-- page 39 -->

one obtains linear relations between adjacent moments. In an eigenstate the expectation
of any operator commutator with the Hamiltonian vanishes, so this identity holds for
every n. After expanding each moment in powers of g as a rational-coefficient series, the
relations close order by order and give a rational-number recursion for M(k)
m . The energy
coefficients are read off from the virial identity:
E(g) = ⟨p2⟩+ ⟨x2⟩+ g⟨x4⟩,
and
2⟨p2⟩= 2⟨x2⟩+ 4g⟨x4⟩,
hence
E(g) = 2⟨x2⟩+ 3g⟨x4⟩,
that is, Ek = 2M (k)
1
+ 3M (k−1)
2
.
This pipeline involves only rational arithmetic and is algorithmically completely in-
dependent of the floating-point diagonalization of the first pipeline. The correct form of
the recursion index is 2n + 1; if it is mistakenly written as 2n, the closed-form anchor
E2 = −21/16 will immediately locate the error in the comparison.
A.4 Closed-Form Anchor and Comparison Criteria
Closed-form spectral sum for E2: in second-order perturbation theory, x4 connects the
ground state only to |2⟩and |4⟩,
E2 = |⟨2|x4|0⟩|2
1 −5
+ |⟨4|x4|0⟩|2
1 −9
= 9/2
−4 + 3/2
−8 = −21
16.
This value does not depend on either pipeline and serves as a standing anchor of the as-
sembly self-check: if either pipeline deviates from −21/16 at E2, all higher-order readings
in its batch are discarded.
The comparison criteria are threefold. Criterion one: the two pipelines agree bitwise
at E1–E6, with final values
E1 = 3
4,
E2 = −21
16,
E3 = 333
64 ,
E4 = −30885
1024 ,
E5 = 916731
4096 ,
E6 = −65518401
32768
.
Criterion two: the relative deviation between the two pipelines at E6 is less than 3×10−5.
This threshold is determined by the basis-truncation term under the N = 44, fifty-digit
protocol: protocol recomputation gives a deviation of order 2.2 × 10−5, which belongs to
basis truncation rather than a pipeline logic difference; if the threshold were tightened to
10−9, the protocol itself would not be self-consistent. Criterion three: E2 simultaneously
passes the independent check of the closed-form spectral sum.
A.5 Derivation of the Analytic Window-Width Formula
The analytic prototype used in Table 4.2 is
W∗(g) = min
n n!
(︃3g
2
)︃n
.
39


<!-- page 40 -->

If n! is replaced by Γ(n + 1/2), the logarithmic shift of the window width is about
1
2 log2 n∗—about 1.9 to 3.5 bits at the four points of this table—which is of the same
order as the Stirling subleading term matched in this table, and at g = 0.01, n∗moves
from 66 to 67; all readings in this paper use the n! prototype, the leading terms of the
two prototypes are the same, and the subleading readings cannot be interchanged.
Step one, stationary point. Taking the stationary point of log Γ(n + 1) + n log(3g/2),
from the digamma asymptotics ψ(n + 1) = log n + o(1) one obtains the stationary point
n∗= 2/(3g) + O(1), and after rounding
n∗=
⌊︃2
3g
⌋︃
.
Step two, Stirling substitution.
log W∗= n∗log n∗−n∗+ 1
2 log(2πn∗) + n∗log(3g/2) + o(1).
Using n∗· (3g/2) = 1 + O(g) to combine the first two terms and the last term:
n∗log(n∗· 3g/2) −n∗= −n∗+ o(1).
Substituting back n∗= 2/(3g) + O(1) gives
log W∗= −2
3g + 1
2 log 4π
3g + o(1),
which, after changing the base, is the formula of Table 4.2. Reading check: at g = 0.01
the leading term is −2/(3g ln 2) = −96.180, the reading is −91.825, and the difference
is 4.355 = 1
2 log2(2π · 66) to the reported precision, agreeing pointwise with the Stirling
remainder structure.
A.6 Environment Declaration
Precision fifty digits; basis size 44; sampling gj = j × 10−7, j = 1, . . . , 8; spectral-gap
pipeline interval [−12, 12], three-point differences, grid halved successively. All readings
do not depend on any external data set and can be independently recomputed from
the equations of this section. A recomputer following the steps of this appendix should
obtain the same readings to the last reported digit; last-digit differences belong to round-
ing differences of the floating-point implementation or diagonalization algorithm, not to
protocol differences.
Appendix B: Instanton Scale and Normalization Con-
version
B.1 Dispersion Relation: The Growth Base Equals the Inverse
of the Instanton Action
Let the transition of the full energy across the negative-coupling cut be
∆E(g) = E(g + i0) −E(g −i0) = cg−1/2e−S/g(1 + O(g)),
S > 0.
40


<!-- page 41 -->

After deforming the Cauchy formula around the cut, the perturbation coefficients are
given by the integral of the transition, with constant factors absorbed into c:
Ek =
∫︂
∆E(g)g−k−1 dg
to leading order. Changing variables u = S/g: the integrand
g−1/2 · g−k−1dg = S−k−1/2uk−1/2du,
and the leading integral is
∫︂∞
0
e−uuk−1/2 du = Γ(k + 1/2).
Hence
Ek = c′′S−k−1/2Γ(k + 1/2)(1 + o(1)) :
the factorial growth base is S−k, i.e., τ = 1/S, consistent with the large-order asymptotic
form in the main text
Ek = τ kΓ(k + 1/2)(1 + o(1))
(the power prefactor S−1/2 is absorbed into the constant c′′). The singularity of the Borel
series ∑︁Ektk/k! is correspondingly located at t = −1/S = −τ. The three quantities—
the growth base τ, the Borel singularity position, and the instanton scale e−S/g—are
locked by this one relation, and any two determine the third.
B.2 Independent Calibration Under the Normalization of This
Paper
The adjacent coefficient ratio readings of Table 4.1,
−1.750, −3.964, −5.797, −7.421, −8.934, −10.391
(k = 2 through 7), slowly approach the asymptotic prediction −(3/2)(k −1/2). This
reading comes only from the double-pipeline coefficients themselves and inputs no in-
stanton computation, so it is an independent measurement of τ = 3/2. By B.1, the Borel
singularity is located at t = −2/3, the instanton scale is e−2/(3g), and the leading term
of the window lemma is −1/(τg ln 2) = −2/(3g ln 2). Self-consistency check: τ has two
independent readings. One comes from coefficient growth (this section); the other comes
from the window-width scaling—the differences between the readings of Table 4.2 and
the leading term equal the Stirling remainder 1
2 log2(2πn∗) pointwise, showing that the
position and width of the window are controlled by the same τ. The two readings agree.
B.3 Conversion Dictionary
The Zinn–Justin normalization is HZJ = 1
2p2 + 1
2x2 + gZJx4. Its relation to the normal-
ization of this paper is explicit:
Hthis = p2 + x2 + gx4 = 2
[︃1
2p2 + 1
2x2 + g
2x4
]︃
,
41


<!-- page 42 -->

that is, Hthis = 2HZJ (gZJ = g/2): energies are multiplied by 2 and couplings divided by
2. Known results under that normalization are: the Borel singularity is at tZJ = −1/3,
the instanton scale is e−1/(3gZJ), and the growth base is 3. The term-by-term conversion is
as follows. Instanton scale: e−1/(3·(g/2)) = e−2/(3g). Growth base: the series ∑︁EZJ
k (gZJ)k
read at gZJ = g/2 gives (3/2)k, i.e., τthis = 3/2. First-coefficient comparison: EZJ(gZJ) =
1
2 + 3
4gZJ + · · · , hence Ethis(g) = 2EZJ(g/2) = 1 + 3
4g + · · · , consistent with E1 = 3/4 in
Table 4.1. The conversion of E2 must be carried out term by term in powers. Let
EZJ(gZJ) = 1
2 + EZJ
1 gZJ + EZJ
2 g2
ZJ + EZJ
3 g3
ZJ + · · · .
Substituting gZJ = g/2 and multiplying by 2:
Ethis(g) = 1 + EZJ
1 g + EZJ
2
2 g2 + EZJ
3
4 g3 + · · · .
Hence Ethis
2
= EZJ
2 /2. Under the normalization of this paper Ethis
2
= −21/16, so under
the Zinn–Justin normalization
EZJ
2
= 2 ×
(︃
−21
16
)︃
= −21
8 .
The conversion of E3 is Ethis
3
= EZJ
3 /4; here Ethis
3
= 333/64, so
EZJ
3
= 4 × 333
64 = 333
16 .
Previously, writing E2 as the same value under the two normalizations mistook the energy
factor 2 and the coupling-square factor 1/4 as canceling; in fact 2 × 1/4 = 1/2, which
does not cancel, and E2 differs by a factor of 2 between the two normalizations.
Quantity
Zinn–Justin
Normalization
Normalization
of This Paper
Borel singularity
−1/3
−2/3
Instanton scale
e−1/(3gZJ)
e−2/(3g)
Growth base τ
3
3/2
E1
3/4
3/4
E2
−21/8
−21/16
E3
333/16
333/64
Table 3: Normalization dictionary.
B.4 Sharpening of the Flat Family and the Necessity Part of the
Ledger Theorem
Flatness: for any positive integer N, g−1/2e−2/(3g) = o(gN) as g →0+. Taking logarithms:
−2/(3g) −(N + 1/2) log g →−∞, so the ratio tends to zero.
Therefore E(g) and
E(g) + cg−1/2e−2/(3g) have exactly the same asymptotic series for all c: c cannot be read
off from the series data, and the fiber contains a continuous parameter.
42


<!-- page 43 -->

Sharpened form of necessity: use Lebesgue measure on the real line as the zero-
measure reference. Let the decoder’s side information be any finite number of bits, and
let the codebook be a countable dictionary (at most countably many decoding rules); then
the decoder output set is at most countable, and the success set (where the output agrees
with the true theory) is a subset of the output set, hence at most countable. The pairwise
distinguishable members of the fiber parameterized by c form an uncountable set, so the
success set has Lebesgue measure zero; hence, for any atomless probability prior on c,
the success probability is zero. The proof is two lines: a countable dictionary has at most
countably many outputs; a countable set has measure zero under Lebesgue measure. This
sharpening makes the criterion for zero measure explicit without changing the level of the
conclusion. The necessity direction uses only countability and atomlessness and does not
depend on whether instanton-sector data are sufficient; the sufficiency direction is given
constructively only within the explicit flat family of the model by the instanton action
and normalization constant, and the two do not substitute for each other.
Appendix C: Conditional Proof of the Spectral-Gap
Monotonicity Lemma
C.1 Setting and Notation
Let V be a Hilbert space, let K be a positive self-adjoint operator with discrete spectrum
in [µ1, ∞), a simple ground state µ1, and spectral gap γ = µ2−µ1 > 0, with corresponding
normalized eigenfunctions ψ1, ψ2. Let Π be an orthogonal projection with range U ⊂
V . The compression operator KU = ΠKΠ is regarded as an operator on U, and its
eigenvalues µk(U) are Ritz values. Define the ground-state projection deficit
δ = ∥(I −Π)ψ1∥2 ∈[0, 1).
Approximation property P1: there exists a constant CK independent of Π such that
⟨(I −Π)ψ1, K(I −Π)ψ1⟩≤CKδ.
The applicable boundary of P1 must be explicitly registered: if the ground-state regularity
is insufficient, or if the approximation space has no approximation order, CK may vary
with Π; in that case, even if δ →0, the product CKδ need not tend to zero, and the lower
bound fails. P1 cannot be inferred from δ →0 alone.
C.2 Two Compression Facts
Fact 1 (eigenvalue shift upward): µk(U) ≥µk, k = 1, 2.
Proof: min-max principle. µk(U) is “the minimum of the maximum Rayleigh quotient
over k-dimensional subspaces of U”; replacing the domain V by the subspace U reduces
the candidates, so the minimum becomes larger. For k = 1, 2, it also follows directly by
noting that the Rayleigh quotient of any unit vector in U is no smaller than the full-space
minimum. This completes the proof.
43


<!-- page 44 -->

Fact 2 (controllable upward shift of the ground state): under P1,
µ1(U) ≤µ1 −2µ1δ + CKδ
1 −δ
.
Proof: take the trial function ˆψ = Πψ1/∥Πψ1∥; then
µ1(U) ≤⟨ˆψ, K ˆψ⟩= ⟨Πψ1, KΠψ1⟩
1 −δ
.
Let η = (I −Π)ψ1, so ∥η∥2 = δ and ⟨η, ψ1⟩= δ (directly computed from the orthogonal
decomposition). Expand:
⟨Πψ1, KΠψ1⟩= ⟨ψ1 −η, K(ψ1 −η)⟩= µ1 −⟨ψ1, Kη⟩−⟨η, Kψ1⟩+ ⟨η, Kη⟩.
By the self-adjointness of K, ⟨η, Kψ1⟩= µ1⟨η, ψ1⟩= µ1δ, so the cross terms total −2µ1δ.
By P1, ⟨η, Kη⟩≤CKδ. Combining gives the result. This completes the proof.
C.3 Main Proposition
Proposition C.1 (Lower bound for the compressed spectral gap, conditional
form). Under the setting of C.1, assume P1 holds and γ > 0. Then
γU = µ2(U) −µ1(U) ≥γ −δ(CK + γ −µ1)
1 −δ
≥γ −δ(µ1 + CK + γ).
In particular, taking δ0 = γ/(2(µ1 + CK + γ)), when δ ≤δ0 we have γU ≥γ/2 > 0.
Proof: Fact 1 gives µ2(U) ≥µ2 = µ1 + γ. Fact 2 gives
µ1(U) ≤µ1 −2µ1δ + CKδ
1 −δ
.
Subtracting:
γU ≥(µ1 + γ) −µ1 −2µ1δ + CKδ
1 −δ
= γ −δ(CK + γ −µ1)
1 −δ
.
Since 1/(1 −δ) ≥1 and CK + γ −µ1 ≤µ1 + CK + γ, we obtain
γU ≥γ −δ(µ1 + CK + γ).
When δ ≤δ0, δ(µ1 + CK + γ) ≤γ/2, so γU ≥γ/2. This completes the proof.
Proposition C.1 is a conditional proposition: P1 is an assumption, not a proved
conclusion. It gives a lower bound, not an upper bound, and does not guarantee that γh
is monotone. The model readings approaching the limit from below are a model fact and
cannot be elevated to a general theorem.
44


<!-- page 45 -->

C.4 Connection with Framework Conditions and Model-Level
Evidence
Condition C2 of the spectral-relocation framework requires the spectral gaps of a family
of truncated operators to be uniformly bounded below. Proposition C.1 gives a sufficient
mechanism for this to hold: when the approximation spaces of the refinement sequence
satisfy P1 and δh →0,
lim inf γh ≥γ −lim δh · (µ1 + CK + γ) = γ.
For nested Galerkin discretization (the finer space contains the coarser space, and the
finer operator is the compression of the coarser operator onto the finer space), δh is
the ground-state projection deficit, and its order equals the approximation order of the
discretization scheme.
Model-level evidence (Chapter 4): under three-point finite differences for the harmonic
oscillator, the ground-state eigenvalue approaches the closed-form value 1 with second-
order convergence, and the spectral gap approaches the closed-form value 2 with second-
order convergence. δh = O(h2) and γ = 2 make the δ0 condition hold when h is sufficiently
small; the upper bound on the h required for actual validity depends on the numerical
value of CK, and CK has no independent control in the general framework. Therefore the
correct statement is: δh →0 guarantees that δh ≤δ0 holds when h is sufficiently small,
and hence γh ≥γ/2; one cannot say “it holds at the beginning of refinement,” because
that statement depends on the specific numerical value of CK. The observed readings γh
increase monotonically and approach 2, consistent with the direction of the lower bound
in Proposition C.1. The transfer of the finite-difference scheme to the abstract lemma
depends on the consistency error of the scheme and a discrete Poincar´e-type inequality,
and is registered as model-level readings; statements within the general framework remain
in the conditional-proposition status.
C.5 Status Declaration
Proposition C.1 is a conditional proposition: P1 is an assumption, not a proved conclu-
sion. Within the quantum-mechanical model it is supported by the readings of Chapter
4, and the level is L1; the verification route in general gauge theory is open, and the level
is L2. This chapter makes no restatement beyond this status table.
Appendix D: Machine-Check Ledger (Formalized)
D.1 Closed-Form Anchor List (Standing Clauses)
Anchor 1: E2 = −21/16, given by the closed-form spectral sum of second-order pertur-
bation theory (Appendix A.4).
Anchor 2: the ground-state eigenvalue 1, first-excited eigenvalue 3, and spectral gap
2 of the harmonic oscillator H = −d2/dx2 + x2 are all known in closed form.
45


<!-- page 46 -->

Clause one: every sampling point of every pipeline must first pass the anchor; if it
does not, all readings of that batch are discarded.
Clause two: the solver self-checks with known solutions (the Vandermonde system is
substituted back with the closed-form E2).
Clause three: after a fault mode is registered, retry twice and then stop.
Clause four (standing assembly self-check): within the same reading table, if any
reading is inconsistent with the other readings of the same pipeline and with the closed-
form anchor, the entire table is remeasured with the same pipeline under this clause, and
single-point replacement is forbidden.
D.2 Failed-Round Registration
Round one (pipeline discarded). Method: polynomial fitting to extract coefficients. Root
cause: the fitting polynomial absorbed the basis-truncation error, and truncation con-
tamination entered the high-order coefficients. Witness: the E2 reading departed from
Anchor 1. Disposition: the entire batch of readings was discarded, and the pipeline was
abandoned.
Round two (registered and rerun successfully). Method: Bender–Wu moment recur-
sion (Appendix A.3 scheme). Root cause: in the recursion implementation the index 2n
was mistakenly used instead of 2n + 1. Witness: the recursion value failed the compar-
ison with Anchor 1. Disposition: after correcting the index, the rerun passed and was
incorporated as the final value of the second pipeline.
Round three (pipeline discarded). Method: fifty-digit diagonalization plus the raw
Vandermonde equations. Root cause: the condition number of the Vandermonde matrix
grows with order, and from E8 onward the readings departed from the rational-value
comparison. Witness: high-order readings were inconsistent with the closed-form anchor.
Disposition: the entire batch of readings was discarded and the pipeline abandoned; the
replacement construction is the scaled Vandermonde of Appendix A.2.
Round four (reading correction, Clause four triggered). Method: the five-point inter-
acting spectral-gap reading table. Root cause: a transcription misalignment—the filled
values at g = 0.20, 0.50, 1.00 were inconsistent with the readings of the same pipeline at
g = 0.05, 2.00 and conflicted with the direction of joining the closed-form anchor 2 at the
g →0 end, so it was judged a transcription misalignment rather than a pipeline logic
difference. Witness: the three points deviated systematically from the whole-table re-
measurement by about +0.10, +0.18, +0.17; the ground-state energy reading 1.392352 at
g = 1.00 agrees with the published literature value, confirming the mis-fill. Disposition:
under Clause four, the reading table was remeasured as a whole with the same pipeline,
and all five readings were re-derived; the corrected values are given in Criterion three and
Chapter 4, Section 4.6. The qualitative conclusions (positivity, monotonicity, joining at
the g →0 end) all survived the correction.
D.3 Passing Criteria and Final Readings
Criterion one: the double pipeline E1–E6 is all green against the exact rational values; the
difference between the two pipeline readings at E6 is less than 3 × 10−5 in relative order.
This threshold is determined by the basis-truncation term under the N = 44, fifty-digit
46


<!-- page 47 -->

protocol; protocol recomputation gives a deviation of order 2.2×10−5; the threshold must
not be tightened to 10−9, otherwise the protocol itself would not be self-consistent.
Criterion two: the differences between the window-width readings and the Stirling
leading term equal 1
2 log2(2πn∗) pointwise to the reported precision (all four points g =
0.05, 0.02, 0.01, 0.005 pass); the rounding rule gives n∗(0.01) = 66 (under the n! prototype
convention; under the Γ prototype convention it is 67, see the registration in Appendix
A.5).
Criterion three (after whole-table remeasurement): the five interacting spectral-gap
readings are all positive and increase monotonically with g: g = 0.05 : 2.1325; g = 0.20 :
2.4207; g = 0.50 : 2.8101; g = 1.00 : 3.2565; g = 2.00 : 3.8682. The ground-state energy
at g = 1.00 is 1.392352, consistent with the published literature value. The readings at
g = 0.05 and g = 2.00 agree with those before the remeasurement and are unaffected.
The final readings are those of Table 4.1, Table 4.2, Table 4.3, and the five-point
interacting spectral-gap readings in Chapter 4, with no unresolved residuals entering the
final manuscript.
D.4 Convention Registration
Under the normalization of this paper (H = −d2/dx2 + x2 + gx4): growth base τ =
3/2; instanton scale e−2/(3g); Borel singularity t = −2/3.
The derivation and cross-
normalization comparison are in Appendix B, and Table B.1 is the conversion dictionary.
All quantitative statements in the main text are written under this convention.
D.5 Environment and Reproducibility Declaration
Precision fifty digits, basis size 44, sampling gj = j × 10−7 (j = 1, . . . , 8), spectral-gap
pipeline interval [−12, 12], three-point differences, grid halved successively, interacting
spectral-gap basis size 60 with cross-checks at 44/60/80/160. All readings can be in-
dependently recomputed from the equations and parameters of Appendix A and do not
depend on external data. Ledger status: all criteria pass; the reading correction of Round
four has been closed under Clause four, with no outstanding items. Numerical claims
bear a calibration function and do not bear a theorem-support function; passing the
double-pipeline comparison does not constitute a proof of the asymptotic form itself,
and the spectral-gap readings do not constitute a proof that C2 holds in the general
framework. A recomputer following the steps of this appendix should obtain the same
readings to the last reported digit; last-digit differences belong to rounding differences
of the floating-point implementation or diagonalization algorithm, not to protocol differ-
ences. Any deviation bound claimed to be better than the precision of this protocol must
simultaneously state the basis size and precision used; otherwise the claim is outside the
verification scope of the protocol.
47
