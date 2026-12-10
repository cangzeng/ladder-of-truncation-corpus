

<!-- page 1 -->

The Ladder of Truncation L2: Generation-Side
Identity and Extension-Side Rupture—A Split
Adjudication of the Member-Layer Criterion and the
Selberg Axiom System
Zhou Changzheng, Zhou Ziqing
Email: ziqing-zhou@outlook.com
October 31, 2026
Abstract
The precise equivalence problem between the member-layer criterion and Sel-
berg axioms S1–S4 is re-adjudicated as a “split closure.” This adjudication does
not depend on the existence of any natural-boundary witness; its unconditional
part is carried by an explicit object: W0(s) = (1 −2−s)ζ(s), whose coefficients are
1 at odd integers and 0 at even integers. W0 satisfies the member-layer conditions,
S1, S2, and S4, but does not satisfy S3; the proof of the failure of S3 is an ele-
mentary zero argument that uses only the standard fact that ζ has no zeros on
ℜs = 1 and ℜs = 0. Therefore the statement that the member-layer conditions
do not imply the negation of S3 is unconditional and self-sufficiently verifiable.
The universal negation on the S2 side remains conditional: if there exists a wit-
ness sequence satisfying bounded multiplicativity, abscissa of absolute convergence
1, natural boundary at ℜs = 1, and computable coefficients, then the member-
layer conditions do not imply S2; the existence of the witness is registered as a
blocking-level ledger item, blocking only the S2-side proposition and not the overall
adjudication. The generation-side correspondence is synthesized from a positive
construction and a reverse Euler-product decomposition, characterizing the load-
bearing upper limit of the member layer: it carries exactly S1 and S4 and does not
carry extension-side information. The machine-check protocol provides finite-range
exact arithmetic credentials on the generation side and the member side; natural
boundary and non-continuability have no machine criterion. The net effect of this
adjudication is that the negation of the original equivalence claim changes from
“depending on an unverified witness” to unconditional and elementary, and the
extension-side debt contracts from the foundation of all conclusions to a special
ledger item for the strengthened S2 version.
Keywords: Selberg class; natural boundary; abscissa of absolute convergence; functional
equation; extension-side splitting; Euler product; explicit generator.
1


<!-- page 2 -->

1
Introduction
The Selberg class characterizes Dirichlet series with typical properties of arithmetic L-
functions by four axioms: S1 requires absolute convergence for ℜs > 1, S2 requires
meromorphic continuation of finite order to the whole plane with s = 1 the only possi-
ble pole, S3 requires a functional-equation-type global symmetry, and S4 requires Euler
product structure (Selberg, 1992). In contrast to this axiom system, a “member-layer cri-
terion” is used to describe the class of objects constrained by explicit generators, explicit
generation rules, an absolute convergence boundary, and additional structures across the
boundary (Kaczorowski and Perelli, 1999). The original equivalence debt asks: are the
member-layer conditions exactly equivalent to S1–S4? The difficulty of this question is
not in the positive correspondence—from the prime-power value table of S4, via unique
factorization, constructing the coefficient algorithm is clear—but in the reverse direction:
can the member-layer conditions recover the extension-side S2 and S3?
The route that directly breaches S2 by a natural-boundary witness faces a double
risk. First, the existence of a natural-boundary witness is itself not an elementary fact;
treating some classical result as a witness source requires checking item by item the
boundary location, boundedness of coefficients, and local factor structure, otherwise one
forms an unverified literature dependence (Kahane, 1985). Second, even if the witness
exists, it only negates S2 and does not directly negate S3.
The failure of S3 can be
borne by a weaker structure: an object that satisfies S2 but fails S3 is already enough
to negate “the member-layer conditions imply S3.” This observation splits the negation
of the original debt into two propositions with different epistemic status: the existence
negation on the S3 side can be completed unconditionally; the universal negation on the
S2 side remains conditional.
The adjudication path of this paper is thus determined.
The unconditional part
takes W0(s) = (1 −2−s)ζ(s). This object is explicitly computable: coefficients are 1 at
odd integers and 0 at even integers; coprimality multiplicativity holds; local factors are
F2(s) ≡1 and Fp(s) = (1 −p−s)−1 for odd primes p; the abscissa of absolute convergence
is σa = 1. It satisfies S1 and S4, and has a simple pole at s = 1 and is holomorphic
elsewhere, hence satisfies S2. S3 fails: the zeros of 1 −2−s, sk = 2πik/ log 2 (k a nonzero
integer), lie on the imaginary axis, where ζ does not vanish, so sk is a simple zero of W0;
and W0(1 −sk)̸ = 0, because the real part of 1 −sk is 1, and ζ has no zero on ℜs = 1
(the theorem proved independently by Hadamard (1896) and de la Vall´ee Poussin (1896);
see the bibliography). If the standard functional-equation template holds, the right-hand
side can vanish at sk only from zeros of the Gamma ratio; the zero set of the Gamma
ratio is a finite union of horizontal arithmetic progressions, whose intersection with the
imaginary axis is at most finite and cannot cover the infinite set {sk}. This argument
uses only standard zero facts of the ζ function, not the natural boundary, and not any
unchecked literature paraphrase.
The conditional content on the S2 side is formulated as a witness requirement decla-
ration: bounded multiplicativity, absolute convergence for ℜs > 1 with σa = 1, natural
boundary at ℜs = 1, and computable coefficients. If such a sequence exists, then the cor-
responding series satisfies the member-layer conditions while S2 fails. The existence of the
witness is not proved by this conditional proposition; it is registered as a blocking-level
ledger item, with coordinates narrowed to a sufficiency proof for criterion S or a checkable
literature anchor, an explicit symbolic sequence satisfying criterion S and the obstruction
conditions together with all twist-divergence proofs, and a verification of coefficient com-
2


<!-- page 3 -->

putability. The antecedent of criterion S is “Fb(s) = ∏︁(1+bpp−s) can be meromorphically
continued past ℜs = 1,” and the consequent is “there exists t ∈R such that ∑︁bpp−1−it
converges”; its sufficiency is a ledger item and is not used as a proved premise. Classical
work on the boundary direction of prime series provides checkable coordinate references
(Selberg, 1992; Tanaka, 1952), but does not directly bear the sufficiency of criterion S.
The generation side is synthesized from two directions. Forward: S1–S4 (under ex-
clusion of the identity object and explicit formalization) give an explicit generation algo-
rithm and a precisionized member-layer condition. Reverse: the member-layer conditions,
σa = 1, and coprimality multiplicativity give S1 and S4; the Euler-product decomposition
holds in the formal Dirichlet series ring by unique factorization and coprimality multi-
plicativity, and for ℜs > 1 is upgraded from σa = 1 to a numerical identity (Hadamard,
1892). This synthesis characterizes the load-bearing upper limit of the member layer: the
member layer carries the absolute convergence and Euler-product structure of the gener-
ation side, and does not carry the meromorphic continuation and functional equation of
the extension side. The behavior of random sign series does not provide an implication
between “non-eventually periodic” and “natural boundary at 1”: for Rademacher signs
the prime series almost surely has natural boundary at ℜs = 1/2 (the random Dirich-
let series natural-boundary theorem, a standard result; see Kahane, 1985; its domain of
convergence is controlled by the Kolmogorov two-series theorem; see Kolmogorov, 1933),
and the Hadamard gap condition is not satisfied on the prime sequence (Hardy and Riesz,
1915). Therefore any candidate pool for a natural-boundary witness must be screened
according to criterion S and the obstruction coordinates, and not according to the phrase
“non-periodic.”
The machine-check protocol registers only finite-range exact arithmetic credentials
on the generation side and the member side: equality of Euler-product truncated ex-
pansions and direct series within the truncation, coprimality multiplicativity, and unit-
coefficient conditions. Natural boundary and non-continuability have no machine crite-
rion; extension-side assertions are borne by ledger items. Protocol readings must not be
rewritten as analytic conclusions.
Under this framework, the status of the original equivalence debt is recorded as split
closure: the generation side closes under assumption F (T1/T2; the general pole-free case
of T1 has σa = 1 read as a standard fact and is registered as a conditional small debt),
the S3 side is unconditional, and the S2 side is conditional and blocks only the S2-side
proposition. The negation of the original equivalence claim is independently supported
by the explicit counterexample on the S3 side and does not consume the existence of the
S2-side witness. This split is not a convenience of record-keeping but the direct content
of the adjudication: the two Selberg axioms have different epistemic status and cannot
be merged into a single witness.
3


<!-- page 4 -->

Member-layer con-
ditions C1 and C2′
under Hypothesis F
Selberg ax-
ioms S1 and S4
Selberg ax-
ioms S2 and S3
Explicit witness
W0 breaches S3
but satisfies S2
T2
not implied
T3a
Legend: solid arrows are proved implications; the “not implied” arrow marks
the split point where extension-side axioms are not forced by member-layer
data.
Figure 1: Split adjudication map: generation-side recovery and extension-side rupture.
2
Theorem One (Forward: Selberg Axioms to Member-
Layer Conditions)
2.1
Statement Environment, Notation, and Scope of Applica-
tion
This section discusses the following object: the Dirichlet series
L(s) =
∑︂
n≥1
ann−s,
where the coefficients an are complex numbers and a1 = 1. Denote its abscissa of absolute
convergence by
σa = inf
{︄
σ ∈R :
∑︂
n≥1
|an|n−σ < ∞
}︄
.
If the coefficient sequence has only finitely many nonzero terms and the series converges
absolutely everywhere, then by the empty-infimum convention we set σa = −∞. This
section follows the Selberg axiom formulation fixed throughout the paper:
S1: L(s) converges absolutely for ℜs > 1;
S2: L(s) admits a meromorphic continuation of finite order to the whole plane, and
s = 1 is the only possible pole;
S3: L(s) satisfies a functional equation;
S4: L(s) has an Euler product, a1 = 1, and the local factors are given by explicit
series on prime powers.
Member-layer condition one is denoted C1: there exist explicit generators and explicit
generation rules, and the operability of the rules does not depend on external existence
4


<!-- page 5 -->

assertions. The precisionized form of member-layer condition two is denoted C2′, whose
content is stated item by item in 2.4. Assumption F refers to the formalization adopted
throughout the paper: the coefficient function n ↦→an is computable; coprimality mul-
tiplicativity amn = aman holds for gcd(m, n) = 1; and the absolute-convergence abscissa
constraint is σa = 1. The forward part of Theorem One in this section does not depend
on the computability clause in F; the computability in F is mainly used for the reverse
theorem. This section explicitly excludes the identity object L ≡1. The reason is: under
the broad reading in which S2 allows “no pole” and S3 allows a “trivial functional equa-
tion”, L ≡1 corresponds to a1 = 1, an = 0 (n ≥2), satisfies the broad reading of S1–S4,
but has σa = −∞, so it does not satisfy the abscissa equality “σa = 1” in C2′. If the
adopted definition of the Selberg class has already excluded L ≡1 through a nontrivial
Gamma factor in the functional equation or through other clauses, then this exclusion is
redundant, but it does not weaken the following conclusions. This exclusion condition is
indispensable; without it, the abscissa equality in C2′ immediately has a counterexample.
The phrase “only possible pole” in S2 retains the standard reading in this section:
it does not guarantee that s = 1 is actually a pole. The L-function corresponding to a
non-principal Dirichlet character has no pole at s = 1, but its σa = 1. Therefore this
section does not rewrite S2 as “s = 1 is indeed the only pole”, so as not to narrow the
coverage of the Selberg axiom system; this section treats “s = 1 is actually a pole” and
“s = 1 is not a pole” case by case.
2.2
Functional Correspondence of Condition One
Proposition 2.1 (Functional correspondence of C1). Let L(s) satisfy S4 and a1 = 1. Then
there exists an explicit finite algorithm A which, on input a positive integer n, outputs
an; the algorithm halts and uses neither S2, S3, nor any external existence assertion.
Proof. By S4, L(s) has an Euler product decomposition. For each prime p, the local
factor is explicitly given by the prime-power value table {apk : k ≥0}, and a1 = 1
corresponds to the empty product. Algorithm A is as follows:
Step one: if n = 1, output 1 and halt.
Step two: factor n into primes n = ∏︁r
i=1 pki
i , where the pi are distinct primes and
ki ≥1. The unique factorization theorem guarantees that this decomposition exists and
is unique; the decomposition process requires only finitely many trial divisions or an
equivalent finite decision procedure, and halts.
Step three: for each i, read apki
i from the prime-power value table given by S4.
Step four: compute the product ∏︁r
i=1 apki
i , output this product, and halt.
Correctness: by the Euler product structure in S4, the coefficients satisfy coprimality
multiplicativity; for n = ∏︁pki
i , the prime-power factors are pairwise coprime, hence an =
∏︁apki
i . Therefore the algorithm indeed outputs an. Halting: prime factorization, table
lookup, and finitely many multiplications are all finite procedures. External existence
assertions: the algorithm uses only the finite decomposition of n and the numerical values
in the explicit table, and does not invoke any nonconstructive assertion of the form “there
exists some object”. QED.
Remark 2.2. The rigor of Proposition 2.1 depends only on the explicit Euler product
structure in S4 and on a1 = 1. If S4 is read only as “there exists some Euler product” with-
out giving a prime-power value table, then one must additionally use the computability
clause in assumption F; under the reading in which S4 already gives explicit local factors,
5


<!-- page 6 -->

the functional correspondence of C1 does not need F. The condition a1 = 1 is indispens-
able: if a1 = 0, then the zero series is compatible with multiple generation rules, and the
output at n = 1 is not unique; the clause a1 = 1 in S4 simultaneously excludes the zero
series. The unique factorization theorem is indispensable: it guarantees that the rule
from prime-power values to general coefficients is single-valued.
2.3
Case-by-Case Treatment of the Abscissa of Absolute Con-
vergence
Lemma 2.3 (Pole case). Let L(s) satisfy S1, and let s = 1 be the only pole of L(s). Then
σa = 1.
Proof. By S1, ∑︁|an|n−ℜs converges for ℜs > 1, hence σa ≤1. Suppose for contra-
diction that σa < 1. Take ε = (1 −σa)/2 > 0. Then σa + ε < 1, and 1 ≥σa + ε. On the
closed sub-half-plane
Hε = {s : ℜs ≥σa + ε},
we have
|ann−s| = |an|n−ℜs ≤|an|n−(σa+ε).
By the definition of σa, ∑︁|an|n−(σa+ε) < ∞. Therefore the series converges uniformly on
Hε, and hence is bounded on Hε. But s = 1 belongs to Hε, because 1 ≥σa + ε. Thus
L(s) is bounded near s = 1, contradicting that s = 1 is a pole. Hence σa ≥1. Combining
σa ≤1, we obtain σa = 1. QED.
Remark 2.4 (Applicable boundary of boundedness). An absolutely convergent series
need not be bounded on the entire half-plane ℜs > σa; it is only uniformly bounded
on every closed sub-half-plane ℜs ≥σa + ε (ε > 0). For example, ∑︁n−s is unbounded
as s →1+ within ℜs > 1, but is bounded on ℜs ≥1 + ε. Lemma 2.3 uses precisely
boundedness on closed sub-half-planes, not boundedness on the entire open half-plane.
This boundedness clause cannot be omitted; if one mistakenly uses “bounded on ℜs >
σa”, then the argument of Lemma 2.3 fails.
Lemma 2.5 (Non-principal character case). Let L(s) = L(s, χ) be the L-function of a
non-principal Dirichlet character χ modulo q. Then σa = 1.
Proof. Here an = χ(n), and |an| = 1 when gcd(n, q) = 1, |an| = 0 when gcd(n, q) > 1.
By S1 or standard Dirichlet L-function theory, σa ≤1. We prove σa ≥1. Let σ < 1.
Then
∑︂
n≥1
|an|n−σ =
∑︂
n≥1, gcd(n,q)=1
n−σ.
The set of positive integers satisfying gcd(n, q) = 1 has positive density φ(q)/q among
the positive integers. But ∑︁n−σ diverges when σ ≤1; the partial sums over a positive-
density subset still diverge at the same order, because its counting function N(x) satisfies
N(x) ≥cx for some c > 0 and all sufficiently large x, hence
∑︂
n≤x, gcd(n,q)=1
n−σ ≥c′x1−σ
tends to infinity when σ < 1. Therefore σa ≥1. Combining σa ≤1, we obtain σa = 1.
QED.
Remark 2.6 (General case with no pole at s = 1). S2 asserts only that s = 1 is the
“only possible pole”, and does not guarantee that a pole actually exists. In the case that
6


<!-- page 7 -->

is neither the pole case of Lemma 2.3 nor the non-principal character case of Lemma
2.5, σa ≥1 cannot be directly derived from the pole argument in S2. Standard Selberg
class theory uses the equality of the abscissa of absolute convergence for general Selberg
class functions as a known fact; an elementary self-contained proof lies beyond the scope
of this section. This section distinguishes explicitly as follows: Theorem One is a strict
proposition in the pole case and in the non-principal character case; in the general case
with no pole at s = 1, the abscissa equality is cited as a standard fact. If a completely
self-contained proof is required, then that case needs an independent credential page.
This boundary does not affect the condition-one conclusion in 2.2, nor does it affect the
conclusion in 2.4 concerning “structures across the boundary”.
2.4
Precisionized Condition Two C2′
Theorem One (Forward correspondence, by cases). Let L(s) = ∑︁ann−s satisfy S1–S4,
and let L not be identically 1. Then:
(i) The functional correspondence of condition one C1 holds: there exists an explicit
finite algorithm from the prime-power value table to the coefficients an, which halts and
does not depend on external existence assertions.
(ii) The precisionized form C2′ of condition two holds. C2′ contains the following
three clauses:
(a) σa ≤1;
(b) in the pole case of Lemma 2.3, σa = 1; in the non-principal character case of
Lemma 2.5, σa = 1; in the general case with no pole at s = 1, σa = 1 is used according
to the standard-fact reading in Remark 2.6;
(c) when σa = 1, the absolutely convergent representation fails irreversibly at ℜs = 1;
information crossing ℜs = 1 cannot be implied by the absolutely convergent series data
within the half-plane of convergence ℜs > 1. The meromorphic continuation of S2 and
the functional equation of S3 are additional structures outside the half-plane data; the
functional equation is one kind of additional symmetry, but it is not a logically necessary
condition for crossing the boundary; crossing the boundary can be borne at least by
meromorphic continuation itself.
Proof. (i) is Proposition 2.1.
(ii)(a) follows from S1: for ℜs > 1, ∑︁|an|n−ℜs converges, hence σa ≤1.
(ii)(b) follows in the pole case from Lemma 2.3; in the non-principal character case
from Lemma 2.5; in the general case with no pole at s = 1, it follows from the standard-
fact reading in Remark 2.6.
(ii)(c) If σa = 1, then the absolutely convergent series converges absolutely only
for ℜs > 1; it does not converge absolutely on ℜs = 1, so the absolutely convergent
representation cannot by itself cross to ℜs < 1. S1 provides only series data for ℜs > 1;
S2 provides meromorphic continuation; S3 provides a functional equation. S2 and S3 are
different axioms: S2 does not imply S3, and S3 is not contained in the series data of S1.
Therefore the structure needed to cross the boundary includes at least “a continuation
beyond the half-plane data”; the functional equation is a stronger additional symmetry,
not a logically necessary condition for crossing the boundary. The accurate reading of
C2′ is: the absolutely convergent representation cannot cross the boundary by itself,
and cross-boundary information is an additional structure; this additional structure may
be meromorphic continuation, or meromorphic continuation together with a functional
7


<!-- page 8 -->

equation. QED.
Remark 2.7 (Completeness of the conditions). S1 cannot be weakened to “conditional
convergence” in place of the abscissa of absolute convergence, because both clauses (a)
and (b) of C2′ take the abscissa of absolute convergence as their object. The “possible
pole” in S2 cannot be replaced within this section by “indeed a pole” as the axiom of the
whole paper, otherwise it would exclude Selberg class objects with no pole at s = 1, such
as non-principal character L-functions; this section treats them case by case and preserves
the standard reading of S2. S3 does not participate in the pole argument of Lemma 2.3,
nor in the non-principal character argument of Lemma 2.5; therefore C2′ does not claim
that the member layer can bootstrap the functional equation. The clause a1 = 1 in S4
is indispensable; L̸ ≡1 is indispensable. The computability clause in assumption F can
be weakened under the explicit Euler product reading in Proposition 2.1; only when S4
gives merely an existence Euler product without an explicit prime-power value table is
the computability in F needed.
2.5
Conclusion and Risk Statement
The strictly valid parts are as follows. Proposition 2.1 gives the functional correspondence
of C1, and its proof uses only the explicit Euler product in S4 and the unique factorization
theorem. Lemma 2.3 strictly proves σa = 1 when s = 1 is indeed a pole, and gives the
correct applicable boundary for boundedness. Lemma 2.5 strictly proves σa = 1 in the
non-principal Dirichlet character case. The reading in Theorem One (ii)(c) that “crossing
the boundary needs an additional structure beyond the half-plane data, and the functional
equation is not a logically necessary condition” is a direct conclusion of the division of
labor among S1, S2, and S3.
The conditional parts are as follows. For general Selberg class functions with no pole
at s = 1, σa = 1 is cited in Remark 2.6 as a standard fact; if complete self-sufficiency is
required, then this case needs an independent credential page. This conditionality does
not affect the strictness of the pole case and the non-principal character case, nor does it
affect the functional correspondence of C1 and the additional-structure reading of C2′. If
S2 is rewritten as “s = 1 is indeed the only pole”, then Theorem One is completely self-
sufficient in the pole case, but this narrows the coverage of the Selberg axiom system and
is incompatible with non-principal character L-functions; therefore this section preserves
the standard reading of S2 and states the result case by case.
Potential risks and limitations are as follows. First, if the exclusion L̸ ≡1 is ignored,
then the counterexample σa = −∞breaks the abscissa equality in C2′. Second, if “an
absolutely convergent series is bounded in the half-plane of convergence” is misread as
bounded on the entire open half-plane ℜs > σa, then the argument of Lemma 2.3 fails;
the correct statement is bounded on the closed sub-half-plane ℜs ≥σa + ε.
Third,
if the functional equation of S3 is taken as a logically necessary condition for crossing
the boundary, then the reading of C2′ is too strong; this section claims only that the
functional equation is one kind of additional symmetry, not a necessary condition. Fourth,
this section does not treat the existence of natural-boundary witnesses, nor extension-
side counterexamples; these are objects of adjudication in other chapters. Fifth, this
section does not involve classification at the rigid layer, and the global status of S3 is not
determined in this section.
8


<!-- page 9 -->

3
Theorem Two (Reverse, Generation Side: Member-
Layer Conditions to S1 and S4)
3.1
Statement Framework, Premises, and Notation
This chapter discusses the Dirichlet series
L(s) =
∑︂
ann−s,
where the coefficients an are complex numbers. Denote its abscissa of absolute conver-
gence by σa, that is, σa is the infimum of real σ for which ∑︁|an|n−σ converges; if the
coefficient sequence has only finitely many nonzero terms and the series converges abso-
lutely everywhere, then by the empty-infimum convention σa = −∞. This chapter follows
the terminology fixed throughout the paper: member-layer condition one is denoted C1,
the precisionized form of member-layer condition two is denoted C2′, and assumption F
refers to the formalization adopted throughout the paper, including computability of the
coefficient function n ↦→an, coprimality multiplicativity amn = aman for gcd(m, n) = 1,
and the boundary constraint σa = 1. The S1–S4 referred to in this chapter are the for-
mulations fixed throughout the paper; among them S4 is: a1 = 1, and there exist explicit
Euler product local factors given by a prime-power value table, without an additional
growth condition of the form bp,k = O(pkθ).
This chapter uses only the parts of the member-layer conditions relevant to the gener-
ation side: the explicit generation rules provided by C1, the boundary constraint σa = 1
given by C2′ under assumption F, and coprimality multiplicativity. The reading in C2′
concerning “crossing the boundary needs an additional structure beyond the half-plane
data” belongs to extension-side localization and does not participate in the derivation
of this chapter. This chapter does not recover S2 and S3, and does not involve natural-
boundary witnesses; these are objects of extension-side adjudication.
Theorem Two (Reverse, generation side). Under assumption F, let L(s) = ∑︁ann−s
satisfy member-layer condition one C1, the boundary constraint σa = 1 of member-
layer condition two, and coprimality multiplicativity. Then L(s) satisfies S1 and S4 (the
formulations fixed throughout the paper).
The proof is given step by step below. Each step indicates the premises used and the
applicable boundary.
3.2
Determination of the Unit Coefficient
Lemma 3.1. Under the coprimality multiplicativity clause in assumption F, a1 ∈{0, 1}.
If σa = 1, then a1 = 1.
Proof.
Under the usual reading of assumption F, the coprimality multiplicativity
clause also holds for coprime pairs with m = 1 or n = 1; in particular, taking m = n = 1,
gcd(1, 1) = 1, we obtain
a1 = a1 · a1.
Thus a1(a1 −1) = 0, so a1 = 0 or a1 = 1. If a1 = 0, then for any positive integer n,
taking m = 1, gcd(1, n) = 1, we obtain
an = a1 · an = 0.
9


<!-- page 10 -->

Therefore all an = 0, and L is the zero series. The zero series converges absolutely for
every σ, so by the empty-infimum convention σa = −∞, contradicting σa = 1. Hence
a1̸ = 0, and necessarily a1 = 1. QED.
Remark 3.2. Lemma 3.1 has two key premises: the coprimality multiplicativity clause
includes coprime pairs with 1; and σa = 1 excludes the zero series. If some formalization
chooses to state coprimality multiplicativity only for m, n > 1, then a1 = a2
1 cannot be
derived from that clause, and in that case a1 = 1 must be listed separately as the initial
value of the member-layer explicit generator; subsequent conclusions remain unchanged.
If σa = 1 is weakened to “L is not identically zero”, then a1 = 1 can still be derived
from a1 ∈{0, 1} and “a1 = 0 forces all coefficients to be zero”. Therefore the derivation
condition for a1 = 1 can be weakened to “coprimality multiplicativity includes 1 and L
is nonzero”, but assumption F directly gives σa = 1, which is already sufficient.
3.3
Recovery of S1
Proposition 3.3. If σa = 1, then L(s) converges absolutely for ℜs > 1, that is, S1 holds.
Proof. By the definition of the abscissa of absolute convergence, σa = 1 means that
for every σ > 1,
∑︂
|an|n−σ < ∞.
For any complex s with ℜs > 1, take σ = ℜs; then σ > 1, hence
∑︂
|ann−s| =
∑︂
|an|n−ℜs < ∞.
Therefore L(s) converges absolutely for ℜs > 1. QED.
Remark 3.4. Proposition 3.3 uses only the upper-bound direction of σa = 1; in fact
σa ≤1 already suffices to imply absolute convergence for ℜs > 1. S1 does not require
absolute convergence on ℜs = 1; nor does σa = 1 mean absolute convergence on ℜs = 1.
For example, the Riemann zeta function converges absolutely for ℜs > 1, but does not
converge absolutely on ℜs = 1. This boundary must not be confused.
3.4
Formal Identity for the Euler Product
Lemma 3.5 (Formal identity). Let the coefficients satisfy coprimality multiplicativity and
a1 = 1. Then in the formal Dirichlet series ring,
∑︂
ann−s =
∏︂
p
(︄∑︂
k≥0
apkp−ks
)︄
,
where the right-hand side is the formal product taken prime by prime.
Proof. Take any positive integer N. Let PN be the finite set of all primes not exceeding
N; for p /∈PN, no k with pk ≤N exists, so in the truncation expanded to n ≤N these
prime factors contribute only the constant term a1 = 1. Thus it suffices to examine the
finite product
∏︂
p∈PN
⎛
⎝
∑︂
k≥0, pk≤N
apkp−ks
⎞
⎠.
10


<!-- page 11 -->

Expanding this finite product gives a finite sum of terms of the form
apk1
1 · · · apkr
r · (pk1
1 · · · pkr
r )−s.
By the unique factorization theorem, every n ≤N is written uniquely as ∏︁pki
i , and the
factors pki
i are pairwise coprime. By coprimality multiplicativity,
an =
∏︂
apki
i .
Therefore the coefficient of n−s in the expansion is exactly an. The constant term n = 1
corresponds to all ki = 0, whose coefficient is a1 = 1, consistent with a1 = 1 on the
left-hand side. Since N is arbitrary, the formal identity holds. QED.
Remark 3.6. Lemma 3.5 is a formal identity and does not depend on any convergence;
it uses only the unique factorization theorem, coprimality multiplicativity, and a1 = 1.
If a1̸ = 1, the constant terms do not match; if coprimality multiplicativity fails, the
cross-term coefficients do not match. This formal identity cannot be used directly as
a numerical equality at ℜs = 1; a numerical equality requires an additional absolute
convergence condition, see 3.5.
3.5
Numerical Equality and Recovery of S4
Lemma 3.7 (Numerical equality). Under the premises of Lemma 3.5, if σa = 1, then for
every ℜs > 1, the right-hand side of the Euler product converges absolutely, and the
numerical equality
L(s) =
∏︂
p
(︄∑︂
k≥0
apkp−ks
)︄
holds.
Proof. Fix σ = ℜs > 1. By σa = 1,
∑︂
n≥1
|an|n−σ < ∞.
The set of prime powers is a subset of the positive integers, hence
∑︂
p
∑︂
k≥1
|apk|p−kσ ≤
∑︂
n≥2
|an|n−σ < ∞.
Therefore each local factor ∑︁
k≥0 apkp−ks converges absolutely, and the product of all
local factors converges absolutely. By the formal identity in Lemma 3.5 and absolute
convergence, the formal expansion can be evaluated term by term, yielding the numerical
equality. QED.
Proposition 3.8 (Recovery of S4). Under assumption F, if L satisfies C1, σa = 1, and
coprimality multiplicativity, then L satisfies S4 in the formulation fixed throughout the
paper: a1 = 1, there exists an Euler product decomposition, and the local factors are
explicit series on prime powers; no growth condition is added.
Proof. a1 = 1 follows from Lemma 3.1. The Euler product decomposition is given by
Lemma 3.5 and Lemma 3.7: the formal identity holds, and the numerical equality holds
11


<!-- page 12 -->

for ℜs > 1. The explicitness of the local factors is as follows. For each prime p, the local
factor is
Fp(s) =
∑︂
k≥0
apkp−ks.
Its coefficients apk are computable by the computability clause in assumption F, or are
given by the explicit generation rules of C1, so Fp(s) is an explicit series on prime powers.
If the formulation of S4 uses the logarithmic form, then in the formal Dirichlet series ring,
setting x = p−s for each p, we have
log Fp(s) = log
(︄
1 +
∑︂
k≥1
apkxk
)︄
.
As a formal power series in x, the coefficients bp,k of xk on the right-hand side are deter-
mined recursively from ap1, . . . , apk by finitely many additions, subtractions, multiplica-
tions, and divisions; this recursion involves only finitely many steps, hence is computable
by assumption F. Thus log Fp(s) = ∑︁
k≥1 bp,kp−ks is an explicit series on prime pow-
ers. This recursion requires no growth condition. Therefore S4 in the formulation fixed
throughout the paper holds. QED.
Remark 3.9 (Domain of validity of the Euler product equality). The formal identity
holds in the formal Dirichlet series ring and does not require convergence; the numerical
equality holds for ℜs > 1, guaranteed by σa = 1 and absolute convergence. At ℜs = 1,
even if the series converges conditionally, the numerical equality of the Euler product need
not hold; this chapter does not use the numerical equality at ℜs = 1. This distinction
cannot be omitted: if the formal identity is used directly as a numerical equality at
ℜs = 1, one goes beyond the absolute convergence boundary.
Remark 3.10 (Growth condition in S4).
The S4 recovered in this chapter is the
formulation fixed throughout the paper, without an additional growth condition of the
form bp,k = O(pkθ). If in the future the formulation of S4 is upgraded to include a growth
condition, then the conclusions of this chapter cover only the formulation before the
upgrade; the growth condition cannot be derived formally from σa = 1 and coprimality
multiplicativity, and requires additional analytic arguments. This boundary does not
affect the conclusions of this chapter concerning the weak forms of S1 and S4.
3.6
Completion of Theorem Two and Applicable Boundaries
Summarize 3.2 through 3.5. By Lemma 3.1, a1 = 1. By Proposition 3.3, σa = 1 gives
absolute convergence for ℜs > 1, that is, S1. By Lemma 3.5, coprimality multiplicativity
and a1 = 1 give the formal identity of the Euler product.
By Lemma 3.7, σa = 1
guarantees absolute convergence for ℜs > 1, so the formal identity is upgraded to a
numerical equality. By Proposition 3.8, the local factors are given as explicit series by
computability or by the explicit generation rules of C1, so S4 in the formulation fixed
throughout the paper holds. The entire derivation uses only C1, the boundary constraint
σa = 1 of C2′, coprimality multiplicativity, and the computability in assumption F; it
uses neither S2, S3, nor any natural-boundary witness. Theorem Two is proved.
The applicable boundaries are as follows. First, S1 in this chapter asserts only absolute
convergence for ℜs > 1, and does not concern convergence on ℜs = 1. Second, S4 in
this chapter is the formulation fixed throughout the paper and does not include a growth
12


<!-- page 13 -->

condition; if S4 is upgraded, this chapter does not automatically recover the growth
condition. Third, this chapter does not recover S2 and S3; the division of labor between
generation-side information and extension-side information remains unchanged. Fourth,
this chapter does not treat the case L ≡0; σa = 1 already excludes the zero series. Fifth,
this chapter does not involve rigid-layer classification, nor does it determine the global
status of the functional equation.
3.7
Risks, Counterexamples, and Weakenable Conditions
Risk one: boundary cases of the coprimality multiplicativity clause. If some formalization
does not include m = 1 or n = 1 in coprimality multiplicativity, then a1 = a2
1 cannot
be derived from that clause, and a1 = 1 must be listed separately as the initial value
of the member-layer explicit generator. This risk is a formalization-choice risk, not a
mathematical contradiction; after supplying the initial value, the conclusions remain
unchanged.
Risk two: the zero-series counterexample. If a1 = 0, coprimality multiplicativity forces
all an = 0, and then σa = −∞, which does not satisfy σa = 1. This counterexample shows
that in the derivation of a1 = 1, the clause “σa = 1 excludes the zero series” cannot be
omitted; if the premise is weakened to σa ≤1 without a nonzero condition, then the zero
series enters the premises and a1 = 1 does not hold.
Risk three: confusion between the formal identity and the numerical equality. The
formal identity does not depend on convergence; the numerical equality requires absolute
convergence for ℜs > 1. If the numerical equality is used at ℜs = 1, one may go beyond
the absolute convergence boundary. This chapter uses the numerical equality only for
ℜs > 1.
Risk four: absence of a growth condition in S4.
This chapter does not recover a
growth condition of the form bp,k = O(pkθ). If the formulation of S4 is upgraded in the
future, an independent argument is needed; the conclusions of this chapter do not cover
that upgrade.
Risk five: misuse of S2 and S3.
This chapter does not recover S2 and S3; if the
conclusions of this chapter are misread as “the member layer can bootstrap the func-
tional equation”, then one goes beyond the theorem boundary. This chapter carries only
generation-side information.
Weakenable conditions are as follows.
In the derivation of a1 = 1, σa = 1 can
be weakened to “L is not identically zero” together with coprimality multiplicativity
including 1. In the derivation of S1, σa = 1 can be weakened to σa ≤1. In the explicitness
of S4, C1 can be weakened to apk being computable. Conditions that cannot be weakened
include: coprimality multiplicativity (otherwise the formal Euler product identity fails),
a1 = 1 (otherwise the constant terms do not match), and absolute convergence for ℜs > 1
(otherwise the numerical equality fails).
3.8
Key Algorithm Description for Mechanical Verification
To provide reproducible credentials for the generation-side conclusions of this chapter,
one may use the following exact rational arithmetic verification procedure, without re-
lying on external data sources.
The input is a prime-power value table {apk} and a
parameter N ∈{50, 100, 200}. Step one: verify a1 = 1: read a1, and check that a1 equals
13


<!-- page 14 -->

the square of a1 and that a1 is nonzero. Step two: verify coprimality multiplicativity:
traverse m, n ≤300 with gcd(m, n) = 1, compute am, an, amn from the prime-power value
table, and check amn = aman. Step three: verify that the Euler product form agrees
with the numerical truncation: take a truncation bound x, compute the finite product
∏︁
p≤x(∑︁
k≥0, pk≤N apkp−ks) expanded to n ≤N, read the coefficients α(n); then compute
an directly from the prime-power value table by unique factorization, and check α(n) = an
for all n ≤N. All computations use exact rational arithmetic, without floating-point ap-
proximation. This procedure verifies only the formal consistency of the generation side
and the member side, does not constitute a criterion of continuability, and does not
involve the natural boundary.
4
Theorem Three (Reverse, Extension Side: Member-
Layer Conditions Do Not Imply S2 and S3)
4.1
Structural Motivation and Its Argumentative Status
Member-layer condition one C1 and the precisionized form C2′ of condition two con-
strain the coefficient sequence, the explicit generation rules, and the absolute convergence
boundary; S2 and S3 constrain the existence of a meromorphic continuation to the whole
plane and a functional-equation-type global symmetry. Local data cannot automatically
determine global propositions; this directional intuition is the source of motivation for
this chapter. This intuition serves only as a heuristic explanation and does not bear the
proof function; the strict content of this chapter is borne by the obstruction lemma in
4.2 and the conditional no-go statement in 4.3. The reader should not treat “local data
cannot determine global data” as a proved theorem; it only explains why the extension
side needs an independent witness.
This chapter follows the terminology fixed throughout the paper: member-layer con-
dition one is denoted C1, the precisionized form of condition two is denoted C2′, and
assumption F means that the coefficient function is computable, coprimality multiplica-
tivity holds, and the boundary constraint is σa = 1. S1–S4 are used according to the
formulations fixed throughout the paper. This chapter does not repeat the proof of the
generation-side recovery of S1 and S4; that part is carried by Chapter 3. This chapter
treats only the extension side: whether the member-layer conditions imply S2 and S3.
4.2
Obstruction Lemma: Finite Prime Support and Finite Re-
cursive Local Generation Necessarily Admit Continuation
Lemma 4.1 (Obstruction lemma). Let the coefficients an of the Dirichlet series F(s) =
∑︁ann−s be multiplicative, and suppose its nonzero support involves only finitely many
primes p1, . . . , pr; and for each i, the local generating series
Ri(z) =
∑︂
k≥0
apk
i zk
14


<!-- page 15 -->

is a rational function of z, generated by a finite recursion. Then F(s) admits a meromor-
phic continuation to the whole plane, and hence no vertical line, in particular ℜs = 1,
can be a natural boundary of F.
Proof. Since the nonzero support involves only finitely many primes, the Euler product
can be written in the formal Dirichlet series ring as the finite product
F(s) =
r∏︂
i=1
Ri(p−s
i ).
Each Ri(z) is a rational function of z. Since Ri is given by the local generating series
∑︁apk
i zk, this power series is analytic at z = 0, so Ri has no pole at z = 0.
Write
Ri(z) = Pi(z)/Qi(z), where Pi, Qi are polynomials and Qi(0)̸ = 0. The pole set of Ri is
the zero set of Qi, denoted Ei; Ei is a finite set not containing 0.
For each pole ρi ∈Ei, the composition p−s
i
= ρi gives
s = −log ρi
log pi
+ 2πik
log pi
,
k ∈Z,
where the logarithm is taken by the principal value and k runs over the integers to cover
multiple values. The real part of these poles is
ℜs = −log |ρi|
log pi
.
The composition and product of finitely many rational functions are meromorphic on the
whole plane; the pole set of F(s) is contained in the above finite union. Therefore F(s)
admits a meromorphic continuation to the whole plane. A meromorphic function on the
whole plane has no natural boundary; in particular, ℜs = 1 is not a natural boundary.
QED.
Remark 4.2 (Correct relation between pole coordinates and the abscissa). The pole
coordinates in Lemma 4.1 are given by p−s
i
= ρi, where ρi is a pole of Ri, and are not
limited to the case ρi = 1.
If the pole of Ri is ρi, then the real part of the pole is
−log |ρi|/ log pi; when ρi = 1, the real part is 0, corresponding to s = 2πik/ log pi.
“The local generating series is a rational function” alone cannot imply the abscissa
of absolute convergence σa ≤1. Counterexample: take a single prime p, let a1 = 1,
apk = p2k (k ≥1), and an = 0 if n contains other prime factors. Then the nonzero
support involves only finitely many primes; the local generating series is
R(z) =
∑︂
k≥0
p2kzk =
1
1 −p2z,
a rational function of z. But its Dirichlet series is
F(s) =
∑︂
k≥0
p2kp−ks =
1
1 −p2−s,
which converges absolutely if and only if ℜs > 2, so σa = 2, not satisfying σa ≤1. In
this example the pole ρ = p−2 of R gives the pole s = 2, with real part 2.
Therefore, if the member-layer boundary constraint σa = 1 is added, then F(s) con-
verges absolutely and is analytic for ℜs > 1; a pole of the meromorphic continuation
cannot appear in ℜs > 1, otherwise it contradicts analyticity. Hence all pole real parts
15


<!-- page 16 -->

are ≤1. This inequality comes from the absolute-convergence abscissa constraint, not
from local rationality alone. If the additional premise σa = 1 is absent, “the abscissa
does not exceed 1” cannot be taken as a corollary of local rationality; replacing local
rationality directly by σa ≤1 would introduce a false general assertion.
Remark 4.3 (Applicable boundary). The condition “finite prime support” in Lemma
4.1 cannot be weakened to “local factors are pointwise rational” while omitting finiteness;
the product of infinitely many rational local factors may produce a natural boundary. The
condition “the local generating series is a rational function” also cannot be omitted: if
some local generating series is not a finite-recursive rational function, the proof of Lemma
4.1 does not apply. Lemma 4.1 does not assume σa = 1; it asserts only meromorphic
continuation to the whole plane. If σa = 1 is added, then the pole real parts are controlled,
but this control is a conclusion of the additional premise.
4.3
Witness Requirement Declaration and the Conditional State-
ment of Theorem Three
The object of extension-side adjudication is the following proposition: whether the member-
layer conditions C1 and C2′ (under assumption F) imply S2 and S3. The obstruction
lemma shows that any witness attempting to breach S2 by a natural boundary cannot
fall into the class of “finite prime support plus finite recursive local generation”; but the
obstruction lemma itself neither constructs a witness nor proves that a witness exists.
To state the conditional proposition clearly, this chapter adopts the following witness
requirement declaration.
Witness requirement declaration W. A coefficient sequence an is said to satisfy the
extension-side witness requirement if:
W1 (bounded multiplicativity): a1 = 1; there exists a constant C > 0 such that
|an| ≤C for all n; and amn = aman for gcd(m, n) = 1.
W2 (boundary constraint): F(s) = ∑︁ann−s converges absolutely for ℜs > 1, and the
abscissa of absolute convergence is σa = 1.
W3 (natural boundary): F(s) is analytic for ℜs > 1, and ℜs = 1 is a natural boundary
of F; that is, there is no meromorphic continuation to the whole plane crossing any point
of ℜs = 1.
W4 (computability): the coefficient function n ↦→an is computable and satisfies the
computability clause in assumption F.
The upper bound in W1 and σa = 1 in W2 together give: absolute convergence for
ℜs > 1, and the boundary is exactly 1. W3 is stronger than “cannot be analytically
continued”: it excludes meromorphic continuation to the whole plane. W4 guarantees
the functional correspondence of C1. The boundedness in W1 is not a corollary of the
obstruction lemma, but part of the witness requirement; this chapter does not claim that
all natural-boundary witnesses must be bounded.
Theorem Three (Extension-side conditional no-go).
Under assumption F, if there
exists a coefficient sequence an satisfying witness requirement W, then the corresponding
Dirichlet series F(s) satisfies member-layer conditions C1 and C2′, but does not satisfy S2,
nor S3. Therefore the member-layer conditions do not imply S2 and S3. This conclusion
takes the existence of the witness as a premise; the existence of the witness itself is not
a conclusion proved in this chapter.
16


<!-- page 17 -->

Proof. The member-layer conditions are satisfied: C1 is given by W4 and the func-
tional correspondence of Proposition 2.1 in Chapter 2; the abscissa clause of C2′ is given
by W2; the reading in C2′ that “crossing the boundary needs an additional structure be-
yond the half-plane data” is strengthened by W3: not only can the absolutely convergent
representation not cross the boundary by itself, but there is no meromorphic continuation
to the whole plane that can cross ℜs = 1. Hence C1 and C2′ hold.
S2 fails: S2 requires that F(s) admit a meromorphic continuation of finite order to the
whole plane. W3 asserts that ℜs = 1 is a natural boundary, and that there is no mero-
morphic continuation to the whole plane crossing this line. The two are contradictory.
Hence S2 does not hold.
S3 fails: S3, according to the formulation fixed throughout the paper, is a functional-
equation-type global symmetry, whose carrier object is the function after meromorphic
continuation to the whole plane. The failure of S2 means that there is no meromorphic
function on the whole plane that can carry this functional equation; therefore S3 does
not hold. If an extremely broad “formal functional equation” reading is adopted, then
it goes beyond the fixed meaning of S3 in the whole paper; this chapter does not adopt
that reading.
Thus, under the premise that the witness exists, the member-layer conditions hold
while S2 and S3 fail. Therefore the member-layer conditions do not imply S2 and S3.
QED.
Remark 4.4 (Location of conditionality). The proof of Theorem Three depends only
on the existence assertion “there exists a sequence satisfying W”; neither the obstruc-
tion lemma nor the generation-side theorem depends on this existence. Therefore the
extension-side adjudication is a conditional no-go: the condition is the existence of the
witness, and the conclusion is that the member layer does not imply S2 and S3. The ex-
istence of the witness is an independent debt and cannot be derived from the obstruction
lemma of this chapter; the obstruction lemma gives only the coordinates that a witness
must avoid. If Theorem Three is read as “S2 and S3 have been unconditionally proved
unrecoverable”, then one goes beyond the proof boundary; this chapter claims only a
conditional negation.
Remark 4.5 (Conditionality of the localization of S3). Under the premise that witness
requirement W is satisfied, the residence of S3 is not in the member layer; this localization
is as strong as the existence of the witness. If the existence of the witness is not indepen-
dently verified, then this localization remains conditional. This conditionality does not
affect the conclusions of the generation-side S1 and S4, nor does it affect the whole-plane
continuation conclusion of the obstruction lemma.
4.4
Witness Coordinates Given by the Obstruction Lemma and
Non-Weakenable Conditions
The strict conclusion of obstruction Lemma 4.1 is a negation of the consequent: if F(s)
simultaneously has finite prime support and finite recursive local generation, then F(s) is
meromorphic on the whole plane, and hence cannot have a natural boundary. Therefore,
if a natural-boundary witness exists, it cannot simultaneously have these two properties;
at least one of the following holds:
(a) the nonzero support involves infinitely many primes;
(b) some local generating series is not a finite-recursive rational function, or the local
17


<!-- page 18 -->

generation rule is not finite-recursive;
(c) or both.
This is the coordinate directly given by the obstruction lemma. It does not by it-
self prove that “non-eventually-periodic values” are a necessary condition for a natural
boundary. For template-type coefficients apk = 0 (k ≥2), each local factor is 1 + bpp−s,
a rational function of degree one in z; the obstruction lemma then requires the use of
an infinite prime set. Non-eventually-periodic values bp are a candidate coordinate for
controlling the analytic behavior of the infinite product, but they are neither a necessary
condition directly derived from the obstruction lemma nor a sufficient condition for a
natural boundary. There exist non-eventually-periodic sign sequences whose correspond-
ing series have a domain of convergence crossing ℜs = 1, and whose natural boundary is
not at ℜs = 1; therefore “non-eventually-periodic implies ℜs = 1 is a natural boundary”
cannot be used as a lemma. This boundary case shows that the nontriviality of the wit-
ness cannot be borne by the word “non-periodic” alone; one must simultaneously check
the analytic behavior on the infinite prime set and the location of the natural boundary.
The non-weakenable conditions in the obstruction lemma are as follows. First, finite
prime support cannot be omitted; the product of infinitely many local factors may pro-
duce a natural boundary, and the finite-product argument of Lemma 4.1 does not apply.
Second, the finite-recursive rationality of the local generating series cannot be omitted;
if the local generating series is not a rational function, the pole structure after compo-
sition is not controlled by Lemma 4.1. Third, multiplicativity cannot be omitted; the
finite-product decomposition of the Euler product depends on coprimality multiplicativ-
ity. Weakenable conditions include: local factors need not be bounded; Lemma 4.1 does
not require σa = 1; if σa = 1 is added, then the pole real parts are ≤1, but this inequality
is a conclusion of the additional premise.
4.5
Applicable Boundaries and Risk Statement
The strictly established content of this chapter has two items. First, Lemma 4.1: finite
prime support plus finite recursive local generation implies meromorphic continuation to
the whole plane, so a natural boundary does not exist; the pole coordinates are given by
p−s
i
= ρi, with real part −log |ρi|/ log pi. Second, the conditional no-go of Theorem Three:
under the premise that witness requirement W is satisfied, the member-layer conditions
hold while S2 and S3 fail. Neither conclusion depends on any literature paraphrase, nor
does either depend on “boundedness of coefficients” as a corollary of the obstruction
lemma; boundedness appears only in witness requirement W1, as an additional condition
on a candidate witness.
Conditional content and risks are as follows. First, the existence of the witness is
not proved in this chapter; Theorem Three holds only conditionally. If the conditional
no-go is read as an unconditional negation, then the conclusion is overdrawn. Second, W3
adopts the natural-boundary reading “no meromorphic continuation to the whole plane
exists”; if a weaker analytic-continuation reading is used, the failure of S2 still holds,
but the statement of the failure of S3 must be rechecked according to the fixed carrier
object of S3 in the whole paper. Third, local rationality alone does not imply σa ≤1;
a counterexample is given in Remark 4.2. If σa = 1 is added in the obstruction lemma,
then the pole real parts are ≤1, but this inequality comes from the absolute-convergence
abscissa constraint and cannot conversely be taken as a corollary of local rationality.
18


<!-- page 19 -->

Fourth, non-eventually-periodic values are neither a sufficient nor a necessary condition
directly given by the obstruction lemma; they can only serve as a candidate coordinate
and cannot replace independent verification of the natural boundary. Fifth, mechanical
verification can cover only the formal consistency of the generation side and the member
side, and cannot determine the natural boundary or non-continuability; extension-side
assertions must be borne by independent analytic arguments or special credentials. Sixth,
this chapter does not involve rigid-layer classification, nor does it determine the global
status of S3; the localization of the residence of S3 is a conditional conclusion only under
the premise that the witness exists.
5
The Split of Theorem Three and the Correct Form
of the Extension-Side Debt
5.1
Falsification Archive of Lemma W
5.1.1 Domain of Convergence and Natural-Boundary Coordi-
nates for Random Sign Sequences
Consider a sign sequence bp ∈{−1, +1}, with p running over the primes, and define the
prime series
Gb(s) =
∑︂
p
bpp−s.
Treat the bp as independent identically distributed Rademacher signs. For any real σ, the
convergence of the series ∑︁
p bpp−σ is controlled by the Kolmogorov two-series theorem:
∑︁
p bpp−σ converges almost surely if and only if ∑︁
p p−2σ converges. But ∑︁
p p−2σ converges
if and only if 2σ > 1, that is, σ > 1/2. Therefore, almost surely, the domain of convergence
of Gb(s) is exactly ℜs > 1/2.
Furthermore, almost surely, ℜs = 1/2 is a natural boundary of Gb. The key points
of the argument are as follows. If Gb could be analytically continued across some point
of ℜs = 1/2, then by the uniqueness of Dirichlet series, the continued function would
agree with the series representation of Gb in a connected region containing that point.
However, for almost every sign sequence b, the behavior of Gb on ℜs = 1/2 is controlled
by the zero-one law for random series: on ℜs = 1/2, the series diverges almost surely,
and there is no analytic continuation across this line. The strict proof of this conclusion
relies on the natural-boundary theorem for random Dirichlet series, cited here as a known
standard result; its core mechanism is: if an analytic continuation across the boundary
existed, then the partial sums of the series on the boundary would have to satisfy a
coherence exceeding what the random zero-one law allows, and this almost surely fails.
Key contrast: a random Rademacher sign sequence bp is almost surely non-eventually-
periodic (that is, there is no P and periodic pattern such that bp takes that pattern for all
sufficiently large p), but its natural boundary is at ℜs = 1/2, not at ℜs = 1. Therefore
the implication
“b is non-eventually-periodic ⇒ℜs = 1 is a natural boundary of Gb”
19


<!-- page 20 -->

does not hold.
5.1.2 Failure of the Hadamard Gap Condition
The Hadamard gap theorem applies to power series ∑︁ckznk in which the exponents nk
have sufficiently large gaps, that is, nk+1/nk →∞(or at least nk+1/nk ≥q > 1). For the
prime series ∑︁bpp−s, the exponents are the primes p, satisfying
log pj+1
log pj
→1
(a direct corollary of the prime number theorem). Therefore the prime sequence has no
gaps on the logarithmic scale, and the gap condition of the Hadamard gap theorem is
not satisfied. One cannot use the Hadamard gap theorem to derive “natural boundary
at ℜs = 1” from “non-eventually-periodic”. This coordinate is registered as: the gap
condition is an indispensable premise of the Hadamard theorem; the prime sequence does
not satisfy this premise; therefore that theorem cannot rescue the implication in Lemma
W.
5.1.3 Registration of the Negation of “Non-Eventual Periodicity
Implies Boundary at 1”
Combining 5.1.1 and 5.1.2, the following proposition is false:
Lemma W (falsified).
If bp is non-eventually-periodic, then Gb(s) = ∑︁bpp−s has
ℜs = 1 as a natural boundary.
The counterexample is given by 5.1.1: a random Rademacher sign sequence is almost
surely non-eventually-periodic, but almost surely has ℜs = 1/2 as its natural boundary.
This counterexample is strict: the domain of convergence is determined exactly by the
Kolmogorov two-series theorem; the location of the natural boundary is determined by
the zero-one law for random Dirichlet series. Therefore Lemma W cannot serve as a
premise for any subsequent argument. Its falsification archive is retained in this section
as evidence that there is no implication between “non-eventually-periodic” and “natural
boundary at 1”.
5.2
The Split of Theorem Three and T3a
5.2.1 Formal Registration of the Standard Functional Equation
Template
This section adopts the following standard functional equation template as a formalization
choice: a Dirichlet series F(s) is said to satisfy the standard functional equation if there
exist a positive integer r, positive real numbers λj (1 ≤j ≤r), complex numbers µj
(1 ≤j ≤r), ω ∈C with |ω| = 1, and Q > 0, such that
F(s) = ωQ1−2s
r∏︂
j=1
Γ(λj(1 −s) + µj)
Γ(λjs + µj)
F(1 −s)
20


<!-- page 21 -->

holds in the region where both F and the right-hand side are defined, and extends as a
meromorphic equality. This template is the standard form of the functional equation for
Selberg class functions. Here it is registered as a formalization choice: if an object satisfies
this template, it is said to satisfy S3 (standard reading); if an object does not satisfy this
template, it is said not to satisfy S3 (standard reading). Non-standard readings of the
functional equation are outside the scope of adjudication in this section.
5.2.2 Member-Layer Verification of the Witness W0
Define W0(s) = (1 −2−s)ζ(s). Its Dirichlet coefficients are
an = 1
(n odd),
an = 0
(n even).
Verify the member-layer conditions item by item.
(1) Computability. Given n, determine its parity and output an; halt. Hence the
computability clause in assumption F is satisfied.
(2) Coprimality multiplicativity. Let gcd(m, n) = 1. If m, n are both odd, then mn
is odd, and amn = 1 = 1 · 1 = aman. If m is odd and n is even, then mn is even, and
amn = 0 = 1 · 0 = aman. If m is even and n is odd, similarly. If m, n are both even, then
gcd(m, n) ≥2, which is not a coprime case. Hence coprimality multiplicativity holds.
(3) Local factors. For p = 2: a2k = 0 for k ≥1, a1 = 1, so F2(s) = ∑︁
k≥0 a2k2−ks = 1.
For odd primes p: apk = 1 for k ≥0, so Fp(s) = ∑︁
k≥0 p−ks = (1 −p−s)−1. Thus the
formal Euler product is
∏︂
p
Fp(s) = 1 ·
∏︂
p odd
(1 −p−s)−1 = (1 −2−s)ζ(s).
This agrees with the formal definition of W0(s).
(4) Abscissa of absolute convergence.
∑︁|an|n−σ = ∑︁
n odd n−σ.
It converges for
σ > 1, and diverges for σ ≤1 (the odd integers have positive density 1/2 among the
positive integers, so the partial sums diverge at the same order as ∑︁n−σ). Therefore
σa = 1. The boundary constraint in assumption F is satisfied.
(5) a1 = 1. Directly read a1 = 1 (1 is odd).
Conclusion: W0 satisfies member-layer conditions C1 and C2′ (under assumption F).
5.2.3 Verification of S1, S2, and S4 for W0
S1.
σa = 1 means that for ℜs > 1, ∑︁|an|n−ℜs converges, that is, W0(s) converges
absolutely for ℜs > 1. Hence S1 holds.
S2. ζ(s) has a simple pole at s = 1 with residue 1, and is holomorphic elsewhere.
1 −2−s is entire and takes the value 1 −1/2 = 1/2̸ = 0 at s = 1. Therefore W0(s) =
(1−2−s)ζ(s) has a simple pole at s = 1 and is holomorphic elsewhere. Hence W0 admits a
meromorphic continuation to the whole plane, with unique pole s = 1. ζ is a meromorphic
function of finite order (of order 1); multiplying by the entire function 1 −2−s does not
change finite order (1−2−s is an entire function of exponential type, with growth order 1;
the order of the product does not exceed the sum of the two orders, and remains finite).
Hence S2 holds.
21


<!-- page 22 -->

S4. a1 = 1 has been verified in 5.2.2(5). The Euler product decomposition is given
in 5.2.2(3): W0(s) = ∏︁
p Fp(s), where F2 ≡1 and Fp(s) = (1 −p−s)−1 for odd p. The
local factors are explicit series on prime powers. Hence S4 holds (the formulation fixed
throughout the paper, without an additional growth condition).
Conclusion: W0 satisfies S1, S2, and S4.
5.2.4 W0 Does Not Satisfy S3: The Zero Argument
Lemma 5.1. Let sk = 2πik/ log 2, k ∈Z \ {0}. Then:
(a) sk is a simple zero of W0;
(b) W0(1 −sk)̸ = 0;
(c) if W0 satisfies the standard functional equation in 5.2.1, then at s = sk the right-
hand side can vanish only from zeros of the Gamma ratio; but the intersection of the zero
set of the Gamma ratio with the imaginary axis is at most finite and cannot cover the
infinite set {sk : k̸ = 0}.
Proof.
(a) Compute 1 −2−sk = 1 −exp(−sk log 2) = 1 −exp(−2πik) = 1 −1 = 0. Hence
sk is a zero of the factor 1 −2−s. The derivative of this factor at sk is log 2 · 2−sk =
log 2 · exp(−2πik) = log 2̸ = 0, so sk is a simple zero of 1 −2−s. On the other hand,
ℜsk = 0. ζ has no zeros on the line ℜs = 0: ζ(0) = −1/2̸ = 0, the trivial zeros of ζ lie at
negative even integers, and the nontrivial zeros of ζ lie in 0 < ℜs < 1. Hence ζ(sk)̸ = 0.
Therefore sk is a simple zero of W0.
(b) The real part of 1 −sk is 1. ζ has no zeros on ℜs = 1 (the theorem proved
independently by Hadamard (1896) and de la Vall´ee Poussin (1896), which also gives the
prime number theorem; see the standard references Hadamard (1896) and de la Vall´ee
Poussin (1896)). Moreover, 1−2−(1−sk) = 1−2−1 ·2sk = 1−(1/2)·exp(2πik) = 1−1/2 =
1/2̸ = 0. Hence W0(1 −sk) = ζ(1 −sk) · (1/2)̸ = 0.
(c) In the standard functional equation
W0(s) = ωQ1−2s
r∏︂
j=1
Γ(λj(1 −s) + µj)
Γ(λjs + µj)
W0(1 −s),
take s = sk. The left-hand side is W0(sk) = 0. On the right-hand side, ω̸ = 0 (|ω| = 1),
Q1−2sk̸ = 0 (Q > 0), and W0(1 −sk)̸ = 0 (by (b)). Hence the right-hand side is zero if
and only if the Gamma ratio
G(s) =
∏︂
j
Γ(λj(1 −s) + µj)
Γ(λjs + µj)
is zero at s = sk.
The Gamma function has no zeros; the poles of the numerator factors Γ(λj(1−s)+µj)
contribute only poles of G, not zeros. Therefore the zeros of G can only come from poles
of the denominator factors Γ(λjs+µj). The pole equation for the j-th denominator factor
is
λjs + µj = −n
(n = 0, 1, 2, . . . ),
that is, s = −(n + µj)/λj.
22


<!-- page 23 -->

Fix j and examine this pole set: as n runs over the nonnegative integers, these points
all lie on the horizontal line
ℑs = −ℑµj
λj
,
and their real parts ℜs = −(n + ℜµj)/λj are distributed along the real axis with spacing
1/λj (as n increases, the real part steps toward −∞). A horizontal line intersects the
imaginary axis ℜs = 0 in at most one point; and since the points {sk} lie on the imaginary
axis with pairwise distinct imaginary parts 2πk/ log 2, the horizontal line contains at most
one sk. For each j, at most one sk makes the j-th denominator factor a pole there; as
j runs over the finite set {1, . . . , r}, the zero set of G—as a subset of the union of
these r horizontal discrete point sequences—has at most finitely many intersections with
{sk : k̸ = 0}, and cannot cover this infinite set. Contradiction. QED.
Theorem 5.2 (T3a: unconditional proof that S3 cannot be recovered). Under the
standard functional equation template in 5.2.1, W0 satisfies member-layer conditions C1
and C2′, satisfies S1, S2, and S4, but does not satisfy S3. Therefore the member-layer
conditions do not imply S3.
Proof. The member-layer conditions and S1, S2, S4 are verified in 5.2.2 and 5.2.3.
The failure of S3 is given by Lemma 5.1: if the standard functional equation held, then
a contradiction would arise on the infinite set {sk : k̸ = 0}. Hence W0 does not satisfy
S3. QED.
5.2.5 Corollary: Unconditional Negation of the Original Debt
The original debt asks: are member-layer conditions C1 and C2′ exactly equal to S1–S4?
Theorem 5.2 gives an object W0 which satisfies C1, C2′, S1, S2, and S4, but does not
satisfy S3. Therefore the member-layer conditions do not imply S3; the equivalence claim
does not hold. This negation is unconditional: W0 is an explicitly computable object,
and the proof of the failure of S3 uses only the standard fact that ζ has no zeros on
ℜs = 1 and ℜs = 0, and depends neither on any natural-boundary witness nor on any
literature paraphrase. Hence “the equivalence does not hold” obtains an unconditional,
elementary, self-sufficient proof.
5.3
Correct Form of T3b
5.3.1 True Coordinates of the Comparison-Class Results
There is a class of classical results studying Euler products of the form ∏︁
p h(p−s), where
h is a fixed integer-coefficient polynomial (or rational function). Their typical dichotomy
is as follows. If h is a ratio of cyclotomic polynomials, then the Euler product reduces to
a product of finitely many ζ(νs) and admits continuation to the whole plane; otherwise,
the natural boundary lies at ℜs = 0, and the singularities lie at
s = −log ρ
log p + 2πik
log p
(ρ a root of h, k ∈Z), accumulating near the imaginary axis as p →∞.
The gap
coordinates between this conclusion and the extension-side requirement of this paper are
as follows.
23


<!-- page 24 -->

(a) Boundary location. The boundary in this class of results is at ℜs = 0, not at
ℜs = 1. If one shifts the boundary to ℜs = 1 by F(s −1), then the coefficients become
of the form n · an (multiplied by a factor of n), destroying boundedness.
(b) Boundedness of coefficients. The witnesses in this class of results generally have
unbounded coefficients (for example, Fibonacci-type local recursions produce exponen-
tially growing coefficients), incompatible with the boundedness clause in witness require-
ment W1.
(c) Local factor structure.
This class of results requires local factors given by a
fixed integer-coefficient polynomial, independent of the prime p; whereas the witness
requirement in this paper allows local factors to vary with p (for example, 1 + bpp−s,
with bp depending on p). p-independent local factors are a stronger restriction than the
requirement in this paper.
Therefore this class of results cannot directly serve as a witness source for the extension
side of this paper; it is retained as comparison literature, used to calibrate the coordinates
of the witness requirement, and does not bear the proof function of witness existence.
5.3.2 Precise Statement of Sufficient Criterion S
To state the conditionality of T3b clearly, this section adopts the following criterion.
Criterion S. Let bp ∈{−1, +1} be given for each prime p, and let Fb(s) = ∏︁
p(1 +
bpp−s). If Fb(s) can be meromorphically continued across ℜs = 1 (that is, there exists
a neighborhood of some point on ℜs = 1 in which Fb has a meromorphic continuation),
then there exists t ∈R such that ∑︁
p bpp−1−it converges.
Criterion S is a disguised contrapositive form of the following general principle: if the
Dirichlet series of a bounded multiplicative function can be meromorphically continued
across its abscissa of absolute convergence, then conditional convergence on the boundary
must hold under some twist. The sufficiency proof of this principle (that is, Criterion
S itself) has not yet been completed in this section and is registered as a special ledger
item. The use of Criterion S is to replace “non-eventually-periodic” as the pool-entry
condition for witnesses: a candidate witness sequence b enters the witness candidate
pool only if it satisfies the antecedent of Criterion S (continuable across ℜs = 1) or
its contrapositive form (for all t ∈R, ∑︁bpp−1−it diverges), and simultaneously satisfies
the obstruction-lemma coordinates O1–O3 (infinite prime set, non-finite-recursive local
generation, avoidance of finite prime support).
5.3.3 Replacement of the Witness Pool-Entry Condition
The original pool-entry condition “b is non-eventually-periodic” has been falsified in 5.1
and cannot be used. The replacement pool-entry condition is:
(I1) the antecedent or contrapositive form of Criterion S holds;
(I2) all obstruction-lemma coordinates O1–O3 are satisfied (infinite prime set, non-
finite-recursive local generation, avoidance of finite prime support);
(I3) all witness requirements W1–W4 are satisfied (bounded multiplicativity, absolute
convergence for ℜs > 1 with σa = 1, natural boundary at ℜs = 1, computability under
assumption F).
This replacement changes the coordinate “non-eventually-periodic”, which is neither
sufficient nor necessary, into the conjunction “Criterion S + obstruction-lemma coordi-
24


<!-- page 25 -->

nates + witness requirement”. Whether this conjunction is satisfiable, that is, witness
existence, is registered as the narrowed content of A-O2-1.
5.4
Debt Reclassification
A-O2-1 (self-sufficient verification of the extension-side witness) is upgraded to blocking
level, and its coordinates are narrowed to the following three subitems:
(a) a sufficiency proof of Criterion S, or a checkable literature anchor (in the direction
of boundary theorems for prime series). This subitem bears the strict proof of “continu-
able across ℜs = 1 ⇒some twist converges conditionally”.
(b) an explicit computable sign sequence satisfying Criterion S and the obstruction-
lemma coordinates, together with divergence proofs for all twists. This subitem bears
the constructive existence of the witness.
(c) verification of the computability of the resulting coefficient sequence an. This
subitem is mechanical verification, covered by the computability clause in assumption F.
Declaration: A-O2-1 blocks only T3b (the conditional negation on the S2 route), and
no longer blocks the overall adjudication. T3a (the unconditional negation on the S3
route) is independently borne by Theorem 5.2 and does not depend on A-O2-1. The
adjudication of the original debt “the equivalence does not hold” is unconditionally sup-
ported by T3a; the unrecoverability on the S2 side remains conditional, with its condition
being the closure of A-O2-1.
5.5
Machine-Check Coverage Statement and Key Algorithm
Description
5.5.1 Coverage Statement
The machine-check protocols MC1–MC3 are all generation-side and member-side creden-
tials: they verify coprimality multiplicativity of the coefficient table, the agreement of
the truncated Euler product expansion with the direct series, and algebraic identities
such as a1 = 1. Natural boundary and non-continuability have no machine criterion;
extension-side assertions are borne by A-O2-1.
The MC3 instance is W0: coprimal-
ity multiplicativity (m, n ≤300, gcd = 1), agreement of the truncated Euler product
∏︁
p≤x, p odd(1 −p−s)−1 (explicitly including F2 ≡1) with the direct series for all n ≤N,
and the check a1 = 1. Parameter points N ∈{50, 100, 200}, exact rational arithmetic.
This instance incorporates the member-side credentials of T3a into the protocol.
5.5.2 Key Algorithm Description for Member-Side Verification
of W0
The following description does not depend on any external code library; it gives only a
reproducible algorithm flow; the input upper bound of Algorithm B is aligned with the
adoptability condition of the protocol in Chapter 6 (6.1, second item).
25


<!-- page 26 -->

Algorithm A (generation of W0 coefficients). Input a positive integer N. For n = 1
to N: if n is odd, output an = 1; if n is even, output an = 0. The algorithm halts and
outputs a coefficient table of length N.
Algorithm B (verification of coprimality multiplicativity). Input the coefficient table
{an : n ≤90000}.
Traverse m = 1 to 300, n = 1 to 300; if gcd(m, n) = 1 (then
mn ≤90000 automatically), check amn = am · an. If all pass, output “multiplicativity
holds”.
Algorithm C (verification of truncated Euler product consistency).
Input N and
truncation bound x. Step one: construct the finite product ∏︁
p≤x Fp(s), where F2(s) = 1
and Fp(s) = ∑︁
k≥0, pk≤N p−ks for odd p. Step two: expand this product in the formal
Dirichlet series ring up to n ≤N, and read the coefficients α(n). Step three: compare
with the an output by Algorithm A, and check α(n) = an for all n ≤N. If all pass,
output “Euler product consistent”.
Algorithm D (a1 check). Read a1, and check a1 = 1.
All the above algorithms use exact rational arithmetic and do not involve floating-
point approximation. They verify the algebraic consistency of the generation side and
the member side, do not constitute a criterion of continuability, and do not involve the
natural boundary or the functional equation.
The S3-failure argument of T3a is an
analytic argument (zero distribution of ζ) and is not covered by the above algorithms;
the credential for that argument is the mathematical proof of Lemma 5.1 itself.
5.6
Applicable Boundaries and Risk Statement
The strictly established content is as follows. Theorem 5.2 (T3a) holds strictly under the
standard functional equation template: W0 satisfies the member-layer conditions and S1,
S2, S4, but does not satisfy S3. The zero argument in Lemma 5.1 uses only the standard
fact that ζ has no zeros on ℜs = 1 and ℜs = 0, and depends neither on a natural-
boundary witness nor on a literature paraphrase. The falsification archive of Lemma W
in 5.1 holds strictly: random Rademacher sign sequences provide a counterexample that
is non-eventually-periodic but has natural boundary at ℜs = 1/2, and the Hadamard gap
condition fails on the prime sequence.
Conditional content and risks are as follows.
First, T3b (unrecoverability of S2)
remains conditional, with its condition being the closure of A-O2-1; the sufficiency of
Criterion S has not yet been proved, and the existence of the witness has not yet been
constructed. Second, the standard functional equation template in 5.2.1 is a formalization
choice; if a non-standard functional equation reading is adopted, the conclusion of T3a
must be rechecked according to that reading. Third, “natural boundary at ℜs = 1/2”
in 5.1.1 relies on the natural-boundary theorem for random Dirichlet series; this theo-
rem is a standard result, but its strict statement lies beyond the scope of this section.
Fourth, the “finite order” clause in the S2 verification of W0 uses the finite order of ζ
and growth control of entire functions of exponential type; this argument is standard,
but if the formulation of S2 uses a different definition of order, it must be checked item
by item. Fifth, the machine-check algorithms cover only the generation side and the
member side; extension-side assertions (natural boundary, non-continuability) have no
machine criterion and are borne by A-O2-1. Sixth, this section does not involve rigid-
layer classification, nor does it determine the global status of S3 in the general Selberg
class; T3a proves only that the member-layer conditions do not imply S3, not that S3 is
26


<!-- page 27 -->

independent of the member layer for all Selberg class objects.
6
Machine-Check Protocol and Ledger
6.1
Protocol Objects, Boundaries, and Adoptability Conditions
The machine-check protocol of this chapter treats only finite algebraic consistency on
the generation side and the member side: coprimality multiplicativity of the coefficient
table, agreement of the truncated Euler product expansion with the direct series within
a finite truncation, and the unit-coefficient check. The protocol does not treat natural
boundaries, non-continuability, functional equations, or any extension-side analytic as-
sertion. Extension-side assertions are borne by A-O2-1 and cannot be replaced by the
finite arithmetic credentials of this chapter.
The adoptability of the protocol depends on the explicit statement of four boundary
conditions. First, the Euler product truncation bound x must cover all prime factors
that can appear within the truncation; for parameter N, taking x ≥N guarantees
that all prime factors of n ≤N enter the finite product.
Second, if the coprimality
multiplicativity verification traverses m, n ≤300 with gcd(m, n) = 1, then the coefficient
table must be generated up to the maximum possible value of mn, namely 90000; if it
is generated only up to 300, then checks with mn > 300 lack an object to be checked
and cannot be recorded as passed.
Third, all readings are exact rational or integer
arithmetic, without floating-point approximation; the pass record of a finite parameter
point is a credential-page status, not a theorem proof. Fourth, the credential page must be
accompanied by independent reproduction instructions (Appendix A.5), so that any third
party can reproduce all readings to the same granularity in an exact rational arithmetic
environment that does not depend on external code libraries or external data, with total
time not exceeding 104 seconds and memory not exceeding 64GB; a credential page
without reproduction instructions cannot serve as a basis for adopting the protocol.
This chapter follows the terminology of the whole paper: MC1 is the ζ-instance
protocol, MC2 is the modulo-5 Legendre character instance protocol, and MC3 is the
W0-instance protocol; the coefficients of W0 are a(n) = 1 (n odd), a(n) = 0 (n even);
A-O2-1 is the debt of self-sufficient verification of the extension-side witness; L2 is the
member-layer equivalence debt; T3a is the unconditional split conclusion on the S3 side;
T3b is the conditional split conclusion on the S2 side.
6.2
Normalized Statements of Criteria MC1, MC2, and MC3
Criterion MC1 (ζ instance). Take a(pk) = 1 for all primes p and k ≥0. Pipeline A
is the truncated Euler product expansion: take truncation bound x ≥N, compute the
finite product ∏︁
p≤x
∑︁
k≥0, pk≤N p−ks, expand to n ≤N, and read the coefficients αA(n).
Pipeline B is the Taylor exponential in the Dirichlet ring of logarithmic coefficients:
take log coefficients c(pk) = 1/k, c(n) = 0 when n is not a prime power, compute
exp(∑︁
n≤N c(n)n−s) in the Dirichlet formal power series ring, and read the coefficients
27


<!-- page 28 -->

αB(n). The consistency criterion is αA(n) = αB(n) for all n ≤N. The support criterion
is c(n)̸ = 0 if and only if n is a prime power; c(1) = 0 at n = 1.
Criterion MC2 (modulo-5 Legendre character instance). Take a(n) = χ(n), where
χ is the modulo-5 Legendre character. The coprimality multiplicativity check traverses
m, n ≤300 with gcd(m, n) = 1, checks a(mn) = a(m)a(n); the coefficient table is
generated up to 90000 to cover the maximum of mn. The Euler product consistency
check is that the truncated Euler product and the direct series have identical coefficients
for n ≤N.
Criterion MC3 (W0 instance). Take the coefficients of W0: a(n) = 1 (n odd), a(n) = 0
(n even). Check three items. Item one, coprimality multiplicativity: traverse m, n ≤300
with gcd(m, n) = 1, check a(mn) = a(m)a(n); the coefficient table is generated up to
90000. Item two, truncated Euler product consistency: take x ≥N, construct the finite
product ∏︁
p≤x, p odd(1 −p−s)−1, and explicitly set the local factor F2(s) = 1 for p = 2;
expand this product in the formal Dirichlet series ring to n ≤N, read the coefficients
α(n), and check α(n) = a(n) for all n ≤N. Item three, unit-coefficient check: read a(1),
and check a(1) = 1.
The parameter points are uniformly N ∈{50, 100, 200}; the truncation bound is
x = N; the arithmetic environment is exact integer or rational arithmetic, with no floating
point and no statistical component. MC3 incorporates the member-side credentials of W0
into the protocol, but does not cover the analytic argument that W0 does not satisfy S3;
the latter is borne by the zero-distribution argument, not by the machine-check criteria.
6.3
Key Algorithm Flow
Inputs: truncation
N; bounds L and M;
prime list up to x
Algorithm A: generate
coefficient table a(n)
Algorithm B: check
coprime multiplicativity
Algorithm C: check
truncated Euler
product consistency
Algorithm D: unit-
coefficient check a(1)=1
Outputs: pass or first
mismatch record; certifi-
cate entry in the ledger
Legend: teal boxes are protocol inputs or outputs; purple boxes are finite exact-
arithmetic checks. The flow certifies only generation-side and member-side consis-
tency within the truncation.
Figure 2: Machine-check protocol flow for MC1–MC3.
Algorithm A (coefficient table generation). Input a positive integer M. For n = 1 to M:
if n is odd, set a(n) = 1; if n is even, set a(n) = 0. Output a coefficient table of length M.
28


<!-- page 29 -->

MC3 takes M = 90000 to cover the maximum of mn in the coprimality multiplicativity
check; the Euler product consistency check needs only coefficients for n ≤N, but sharing
the same coefficient table does not add mathematical assumptions.
Algorithm B (verification of coprimality multiplicativity). Input the coefficient table
{a(n) : n ≤M} and the upper bound L. Traverse m = 1 to L, n = 1 to L; if gcd(m, n) = 1
and mn ≤M, check a(mn) = a(m)a(n). If all pass, record “multiplicativity passed”;
if a mismatch occurs, record the smallest mismatch triple (m, n, mn) and its coefficient
values.
Algorithm C (verification of truncated Euler product consistency).
Input N and
truncation bound x ≥N. Step one: list the odd primes p ≤x; for each p, construct the
truncated local factor Fp(s) = ∑︁
k≥0, pk≤N p−ks. Step two: set F2(s) = 1. Step three:
compute the finite product ∏︁
p≤x, p odd Fp(s) in the formal Dirichlet series ring, expand
to n ≤N, and read the coefficients α(n). Step four: compare with the a(n) output by
Algorithm A, and check α(n) = a(n) for all n ≤N. If all pass, record “Euler product
consistency passed”; otherwise record the smallest mismatch n and α(n) and a(n).
Algorithm D (unit-coefficient check). Read a(1), and check a(1) = 1. This check
is a boundary condition for Algorithms B and C and does not independently bear the
multiplicativity conclusion.
The above algorithms use only finite procedures and exact arithmetic. The finite-
product expansion in Algorithm C does not involve any analytic property of infinite
products; it verifies the formal identity within the truncation, not convergence on ℜs = 1
or the natural boundary.
6.4
Readings, Coverage, and Interpretation Boundaries
Executing the above protocol at parameter points N ∈{50, 100, 200}, the credential page
records the following readings: MC1 dual-pipeline consistency passes at all three param-
eter points; MC1 support criterion passes at all three parameter points; MC2 coprimality
multiplicativity passes at all three parameter points; MC2 Euler product consistency
passes at all three parameter points; MC3 coprimality multiplicativity, truncated Euler
product consistency, and unit-coefficient check all pass at all three parameter points. All
readings are exact arithmetic results, containing no floating-point or statistical compo-
nent.
Coverage statement: MC1, MC2, and MC3 are all generation-side and member-side
credentials. They verify the algebraic consistency of the coefficient table, the agreement of
the truncated Euler product expansion with the direct series within a finite truncation,
and the unit-coefficient condition.
Natural boundary and non-continuability have no
machine criterion; extension-side assertions are borne by A-O2-1. MC3 does not verify
the finite-order property of S2 for W0, does not verify the zero argument that W0 does
not satisfy S3, and does not verify any natural-boundary location. A machine-check pass
does not constitute a mathematical proof that “the member-layer conditions hold”; it
constitutes only a finite-range credential page; the mathematical proof is borne by the
analytic arguments of the corresponding propositions.
29


<!-- page 30 -->

6.5
Ledger and Status Line
The ledger is disclosed before interpretation. The passing items are all readings listed in
6.4. One assembly event is registered: in the first execution, the local-factor dictionary
omitted the k = 0 constant term, registering only the (p, k) ↦→a(pk) mapping for k ≥1;
this omission caused the multiplicative convolution identity to be lost, the coefficients to
be globally misaligned, and both levels of criteria to fail completely; the first mismatch
was at n = 1, localized to the assembly layer; after adding the (p, 0) ↦→1 mapping
and rerunning the three parameter points, all passed.
This event is characterized as
an assembly-layer defect, not a mathematical defect; the reason for registration is that it
occurred outside the proof text and inside the protocol, and the value of the dual-pipeline
design is precisely that such omissions cannot masquerade as theorems in the ledger.
The debt status line is recorded as: L2 status is “split closure”: the generation side
closes under assumption F (T1/T2; in the general case of T1 with no pole at s = 1,
σa = 1 is attached to the standard-fact reading S-1, registered as a conditional small
debt, effective only on that route), the S3 side is unconditional (T3a), and the S2 side
is conditional (T3b, ledger item A-O2-1); see the conclusion chapter for details.
A-
O2-1 status is “blocking level, blocking only T3b”, with coordinates narrowed to three
subitems: a sufficiency proof of Criterion S or a checkable literature anchor; an explicit
computable sign sequence satisfying Criterion S and the obstruction-lemma coordinates,
together with divergence proofs for all twists; and verification of computability of the
resulting coefficient sequence a(n). L3 status remains “to be started”, with the interface
borne by the corresponding chapter.
Governance discipline is concretized in this chapter as follows: a status-line change
must be accompanied by a credential page or ledger coordinate; each “closed” or “un-
conditional” clause in the status line must inline its premise coordinates and must not be
stated bare—the generation-side clause inlines assumption F and S-1, the S3-side clause
inlines the reading “does not depend on a natural-boundary witness or A-O2-1”, and the
S2-side clause inlines A-O2-1; all strong-claim clauses in the whole paper obey the same
law as the status line: any assertion using load-bearing wording such as “unconditional”,
“elementary self-sufficient”, or “split closure” must inline its premise coordinates (section
number of the constructive verification, lemma number, or ledger coordinate) within the
sentence or in the immediate vicinity, and must not provide the reading only in a dis-
tant chapter; this discipline extends to subsequent installments of the series: when L3
and later installments cite the strong-claim clauses of this installment, the citation must
carry its premise coordinates together and must not be a bare citation; machine-check
readings are registered only as generation-side/member-side credentials and must not be
rewritten as extension-side conclusions; the blocking-level status of A-O2-1 does not block
T3a or the overall adjudication, but blocks the closed formulation of T3b.
6.6
Risks and Limitations
First, finite parameter points N ∈{50, 100, 200} provide only finite-range credentials, not
a proof for all n. Second, the Euler product consistency of MC3 depends on x ≥N; if x <
N, the finite product may omit large prime factors of n ≤N, producing false mismatches.
Third, the coprimality multiplicativity check depends on the coefficient table covering the
maximum of mn; if the coefficient table goes only to 300 while traversing m, n ≤300, then
checks with mn > 300 lack an object to be checked. Fourth, the readings of MC1 and
30


<!-- page 31 -->

MC2 also cover only finite truncations; they do not verify analytic continuation, natural
boundary, or functional equations. Fifth, MC3 does not cover the analytic argument
that W0 does not satisfy S3; the credential for T3a is the zero-distribution argument,
not a machine check. Sixth, “pass” in the ledger does not mean that the mathematical
proposition has been proved; it means only that the finite assertions within the protocol
are reproduced at the given parameter points. Seventh, the conditionality of A-O2-1 is
not resolved by a machine-check pass; the existence of the extension-side witness and the
sufficiency of Criterion S still require independent credentials. Eighth, this chapter does
not involve rigid-layer classification, nor does it determine the global status of S3 in the
general Selberg class; the split-closure formulation of L2 is limited by the boundaries of
T3a and T3b.
7
Adjudication Report
7.1
Objects of Adjudication and Adjudication Conclusion
The object of adjudication in this chapter is the member-layer equivalence debt L2:
whether the member-layer conditions (condition one C1 and the precisionized form C2′
of condition two) are exactly equal to S1–S4. The adjudication conclusion is as follows:
under the original formulation, they are not. This adjudication is unconditionally sup-
ported by T3a and depends neither on any natural-boundary witness nor on any unverified
literature paraphrase. The failure of equivalence has precise coordinates and can be split
into four independent propositions: T1 (forward correspondence), T2 (generation-side
reverse), T3a (S3-side unrecoverability, unconditional), and T3b (S2-side unrecoverabil-
ity, conditional). Among them, the validity of T1, T2, and T3a does not depend on S2,
S3, or a natural-boundary witness; the generation-side clause of T1 takes assumption
F as a premise, and its abscissa equality in the general case with no pole at s = 1 is
used according to the standard-fact reading S-1; the validity of T3b takes the closure of
A-O2-1 as a condition. The status of L2 is split closure: the generation side closes under
assumption F (T1/T2; in the general case of T1 with no pole at s = 1, σa = 1 is attached
to the standard-fact reading S-1), the S3 side is unconditional (T3a), and the S2 side is
conditional (T3b, ledger item A-O2-1).
7.2
Status of T1 and T2
T1 (forward correspondence). Under assumption F, if a Dirichlet series satisfies S1–S4 and
is not identically 1, then the functional correspondence of member-layer condition one C1
holds, and the precisionized form C2′ of condition two holds. C2′ contains three clauses:
σa ≤1; in the case where s = 1 is indeed a pole, σa = 1, in the non-principal character
case σa = 1, and in the general case with no pole at s = 1, σa = 1 is used according to the
standard-fact reading; cross-boundary information cannot be implied by the absolutely
convergent series data within the half-plane of convergence ℜs > 1, and the meromorphic
continuation of S2 and the functional equation of S3 are additional structures outside
the half-plane data, with the functional equation being one kind of additional symmetry
31


<!-- page 32 -->

rather than a logically necessary condition for crossing the boundary. The pole case and
the non-principal character case of T1 are strict propositions; the abscissa equality in the
general case with no pole at s = 1 is cited as a standard fact, and its conditionality has
been explicitly marked in the statement of T1. T1 does not claim that the member-layer
conditions can bootstrap the functional equation.
T2 (generation-side reverse). Under assumption F, if a Dirichlet series satisfies C1, the
boundary constraint σa = 1, and coprimality multiplicativity, then it satisfies S1 and S4
(the formulations fixed throughout the paper). The content of S1 is absolute convergence
for ℜs > 1. The content of S4 is a1 = 1, the existence of an Euler product decomposition,
and local factors that are explicit series on prime powers, without an additional growth
condition. The proof of T2 uses only C1, the boundary constraint of C2′, coprimality
multiplicativity, and the computability in assumption F; it uses neither S2, S3, nor any
natural-boundary witness. T2 does not recover S2 and S3.
T1 and T2 together characterize the load-bearing upper limit of the member layer: the
member layer carries exactly the generation-side information (S1 and S4), and does not
carry the extension-side information (S2 and S3). This characterization is the structural
premise of the later split in this chapter.
7.3
The Split of T3: T3a and T3b
The original claim of T3 is “S2 and S3 cannot be recovered from the member-layer
conditions”. The internal structure of this claim needs to distinguish two subpropositions
with different epistemic status.
T3a (S3-side unrecoverability, unconditional). Under the standard functional equation
template, take W0(s) = (1−2−s)ζ(s), whose coefficients are a(n) = 1 (n odd), a(n) = 0 (n
even). W0 satisfies member-layer conditions C1 and C2′: the coefficients are computable;
coprimality multiplicativity holds; the local factors are F2(s) ≡1 and Fp(s) = (1−p−s)−1
for odd primes p; σa = 1; a1 = 1. W0 satisfies S1: absolute convergence for ℜs > 1. W0
satisfies S2: ζ has a simple pole at s = 1, 1 −2−s takes the value 1/2̸ = 0 at s = 1, so W0
has a simple pole at s = 1 and is holomorphic elsewhere; ζ is of finite order, 1 −2−s is an
entire function of exponential type, and the product is of finite order. W0 satisfies S4: the
Euler product decomposition is explicitly given, a1 = 1, and the local factors are explicit
series on prime powers. W0 does not satisfy S3: the zeros of W0 include sk = 2πik/ log 2
(k ∈Z \ {0}), lying on ℜs = 0; ζ has no zeros on ℜs = 1 or ℜs = 0, so sk is a simple zero
of W0 and W0(1 −sk)̸ = 0; if the standard functional equation held, the right-hand side
could vanish at sk only from zeros of the Gamma ratio, but the intersection of the zero
set of the Gamma ratio with the imaginary axis is at most finite and cannot cover the
infinite set {sk}; contradiction. Therefore the member-layer conditions do not imply S3.
This negation is unconditional: W0 is an explicitly computable object, and the proof of
the failure of S3 uses only the standard fact that ζ has no zeros on ℜs = 1 and ℜs = 0,
and depends neither on any natural-boundary witness nor on any unverified literature
paraphrase.
T3b (S2-side unrecoverability, conditional). If there exists a coefficient sequence satis-
fying witness requirement W, then the corresponding Dirichlet series satisfies the member-
layer conditions while S2 fails; witness requirement W includes bounded multiplicativity,
absolute convergence for ℜs > 1 with σa = 1, natural boundary at ℜs = 1 (that is,
no meromorphic continuation to the whole plane crossing this line), and computability
32


<!-- page 33 -->

under assumption F. This statement takes the existence of the witness as a premise; the
existence of the witness itself is not proved by T3b, and is registered as the narrowed
content of A-O2-1. The conditionality of T3b does not affect the unconditionality of T3a,
nor does it affect T1 and T2.
The split of T3 is a strict logical refinement: the conjunction of T3a and T3b is weaker
than the original T3, because T3b retains conditionality; but T3a alone already suffices
to negate the original formulation of the member-layer equivalence debt. The equivalence
claim “C1 + C2′ is exactly equal to S1–S4” requires the member-layer conditions to imply
all four Selberg axioms; W0 satisfies the member-layer conditions and S1, S2, S4 while
failing S3, so the equivalence claim does not hold. This negation needs neither an S2-side
witness nor a natural boundary.
7.4
Adjudication Conclusion and Its Supporting Source
Adjudication: under the original formulation, it does not hold. The supporting source is
T3a. The specific reasoning is as follows. The equivalence claim is: for any Dirichlet series,
C1 and C2′ hold if and only if S1–S4 hold. W0 provides one direction of a counterexample:
C1 and C2′ hold, S1, S2, S4 hold, but S3 does not hold. Therefore “C1 + C2′ ⇒S1–S4”
does not hold, and the equivalence claim under the original formulation does not hold.
This counterexample is explicitly constructed, and its verification is elementary and self-
sufficient; the adjudication depends neither on a natural-boundary witness, nor on an
Estermann-type literature anchor, nor on the closure of A-O2-1. The unrecoverability on
the S2 side (that is, “C1 + C2′ does not imply S2”) is conditionally borne by T3b and
does not participate in the support chain of this adjudication. Therefore the adjudication
“the original debt does not hold” itself obtains an unconditional proof.
It is necessary to distinguish clearly the strength of two kinds of “does not hold”. The
negation of the equivalence claim is an existential negation: there exists an object satis-
fying the member-layer conditions and some Selberg axioms while failing the remaining
axioms; W0 gives this existence. What T3b bears is a stronger universal negation: all
objects satisfying the member-layer conditions do not satisfy S2; this universal negation
is conditional, taking the existence of a natural-boundary witness as a premise. The
adjudication consumes only the existential negation, not the universal negation. This
distinction prevents misreading the conditionality of T3b as the conditionality of the
adjudication.
7.5
Asset Statement and No-Go Function
Localization of the residence of S3. W0 satisfies member-layer conditions C1 and C2′,
satisfies S1, S2, S4, but does not satisfy S3. Therefore S3 cannot be derived from the
member-layer conditions together with S1, S2, S4; the residence of S3 is not in the
member layer. If the whole paper uses the binary division into member layer and rigid
layer, and the rigid layer is defined as the part of S1–S4 that cannot be recovered from the
member layer, then S3 resides in the rigid layer. This localization is borne by T3a and is
unconditional. It is necessary to mark precisely the localization of S2: W0 satisfies S2, so
S2 can be satisfied by some member-layer objects; the universal necessity of S2 (that is,
all member-layer objects satisfy S2) is not negated by T3a, but is conditionally negated
by T3b. The accurate content of the asset statement is: the residence of S3 is in the rigid
33


<!-- page 34 -->

layer, and this localization holds unconditionally; the localization of the residence of S2
is conditional and is as strong as A-O2-1.
No-go function. T3a itself completes the function of a no-go theorem: it excludes once
and for all the entire proof route “the member-layer conditions bootstrap the functional
equation”. This no-go needs no literature support, no natural-boundary witness, and
no extension-side existence assumption; W0 is explicitly constructed, and the proof of
the failure of S3 is a zero argument. A W0-type witness breaches the member layer in
a different way from a natural-boundary witness: W0 does not breach S2 (it satisfies
S2); what it breaches is the claim “the member-layer conditions imply S3”. A natural-
boundary witness (if it exists) breaches the claim “the member-layer conditions imply
S2”. The two kinds of breach correspond to two different Selberg axioms, cannot replace
each other, and cannot be merged into a single witness.
7.6
Boundary Statements
First boundary: relativity of assumption F. T1 and T2 are relative to assumption F;
the explicit W0 of T3a satisfies all clauses of assumption F (computability, coprimality
multiplicativity, σa = 1), so T3a does not need assumption F as an additional premise;
witness requirement W of T3b includes the computability clause of assumption F. The
equivalence proposition under alternative formalizations is an open problem; this chapter
does not claim that assumption F is the only legitimate reading.
Second boundary: rigid-layer determination is not affected by this chapter.
This
chapter does not touch the classification problem of the rigid layer, and the conjectural
status of condition three itself is not affected by the adjudication of this chapter. T3a
proves only that S3 cannot be derived from the member-layer conditions; it does not
prove that S3 is independent of the member layer for all Selberg class objects, nor does
it determine the global status of S3 in the general Selberg class.
Third boundary: the conditionality of T3b does not affect the already closed part.
T3b has ledger item A-O2-1, and its conditionality does not block T1, T2, T3a, or the
overall adjudication. A-O2-1 blocks only the closed formulation of T3b; the split-closure
status of L2 takes the unconditionality of T3a and the conditionality of T3b as parallel
content, and does not take the closure of T3b as a premise.
7.7
Risks and Limitations
First, the standard functional equation template of T3a is a formalization choice. If a non-
standard functional equation reading is adopted, the conclusion that W0 does not satisfy
S3 must be rechecked according to that reading; the standard reading in this chapter is
the usual form of the Selberg class functional equation, and non-standard readings are
outside the scope of adjudication in this chapter.
Second, the “finite order” clause in the S2 verification of W0 uses the finite order of
ζ and growth control of entire functions of exponential type; this argument is standard,
but if the formulation of S2 uses a different definition of order, it must be checked item
by item. This risk does not affect the zero argument for the failure of S3, because the
zero argument uses only the fact that ζ has no zeros on ℜs = 1 and ℜs = 0, and does
not use the definition of order.
34


<!-- page 35 -->

Third, the term “rigid layer” in the localization of the residence of S3 depends on the
terminology alignment of the whole paper. If the definition of the rigid layer in the whole
paper includes more structure than “S1–S4 minus the part recoverable from the member
layer”, then the conclusion that S3 resides in the rigid layer must be rechecked according
to that definition; this chapter proves only that S3 is not within the inferential range of
the member layer.
Fourth, the existence of the witness for T3b is not proved in this chapter.
The
blocking-level status of A-O2-1 is not resolved by the adjudication of this chapter; the
universal negation on the S2 side remains conditional. If T3b is read as an unconditional
negation, the conclusion is overdrawn.
Fifth, the support chain of the adjudication does not include an Estermann-type liter-
ature anchor. The true content of that class of literature concerns Euler products of fixed
integer-coefficient local polynomials, and its boundary location, coefficient boundedness,
and local factor structure all differ from the witness requirement of this paper; that class
of literature is retained as comparison and does not bear the proof function of witness
existence, nor does it bear the support function of the adjudication.
Sixth, this chapter does not concern the coverage of machine-check credentials. The
machine-check protocol provides only generation-side and member-side credentials; natu-
ral boundary and non-continuability have no machine criterion and are borne by A-O2-1.
The S3-failure argument of T3a is an analytic argument and is not covered by the machine
check; its credential is the mathematical proof of the zero argument itself.
8
Debt Closure, Status Declaration, and Remaining
Ledger Items
8.1
Objects of Adjudication and the Definition of “Split Clo-
sure”
This chapter treats the final status declaration of the member-layer equivalence debt L2.
The original question of L2 is: are member-layer condition one C1 and the precisionized
form C2′ of condition two exactly equal to S1–S4?
The negation of this question is
unconditionally supported by T3a: there exists an explicit object W0 satisfying C1 and
C2′, satisfying S1, S2, S4, but not satisfying S3. Therefore “C1 plus C2′ implies S1–S4”
does not hold, and the equivalence claim under the original formulation does not hold.
This negation depends neither on a natural-boundary witness, nor on an extension-side
existence assumption, nor on the closure of A-O2-1.
The status of L2 is recorded as “split closure”. The accurate meaning of split closure
is: the negation of the debt is borne by T3a; the generation side closes under assumption
F by T1 and T2; the universal negation on the S2 side is conditionally borne by T3b,
with ledger item A-O2-1. Split closure is not equal to universal closure. It does not
claim that “all objects satisfying the member-layer conditions do not satisfy S2”; that
universal negation remains conditional. It also does not claim that S3 is independent of
the member layer for all Selberg class objects; T3a proves only that S3 cannot be derived
from the member-layer conditions together with S1, S2, S4.
35


<!-- page 36 -->

The fixed reading of the status line throughout the paper is: “L2 split closure: the
generation side closes under assumption F (T1/T2; in the general case of T1 with no pole
at s = 1, σa = 1 is attached to the standard-fact reading S-1); the S3 side is unconditional
(T3a); the S2 side is conditional (T3b, ledger item A-O2-1).” The premise coordinates of
each clause are inlined in the status line itself: the generation-side clause takes assump-
tion F as a premise and attaches the conditional small debt S-1; the “unconditional” of
the S3-side clause means independent of a natural-boundary witness and A-O2-1; the
“conditional” of the S2-side clause means taking the closure of A-O2-1 as a premise.
The “unconditional” in the status line needs a qualified reading: the unconditionality
of T3a means independent of a natural-boundary witness and A-O2-1; the uncondition-
ality of T2 means independent of S2 and S3, with assumption F as a premise; the pole
case and the non-principal character case of T1 are strict propositions, and the abscissa
equality in the general case with no pole at s = 1 is used according to the standard-fact
reading S-1. This qualification does not weaken the negation of L2, because the negation
needs only the existential counterexample of T3a.
8.2
Generation-Side Closure: Synthesis of T1 and T2
T1 gives the forward correspondence: under assumption F, if a Dirichlet series satisfies
S1–S4 and is not identically 1, then the functional correspondence of C1 holds and C2′
holds. C2′ contains three clauses: the abscissa of absolute convergence does not exceed
1; in the case where s = 1 is indeed a pole and in the non-principal character case the
abscissa equals 1, and in the general case with no pole at s = 1 it is read according
to the standard fact; cross-boundary information cannot be implied by the absolutely
convergent series data for ℜs > 1, and the meromorphic continuation of S2 and the
functional equation of S3 are additional structures outside the half-plane data, with
the functional equation being one kind of additional symmetry rather than a logically
necessary condition for crossing the boundary. T1 does not claim that the member-layer
conditions can bootstrap the functional equation.
T2 gives the generation-side reverse: under assumption F, if C1, the boundary con-
straint σa = 1, and coprimality multiplicativity are satisfied, then S1 and S4 are satisfied.
The content of S1 is absolute convergence for ℜs > 1; the content of S4 is a1 = 1, the
existence of an Euler product decomposition, and local factors that are explicit series on
prime powers, without an additional growth condition. The proof of T2 uses only C1,
the boundary constraint of C2′, coprimality multiplicativity, and the computability in
assumption F; it uses neither S2, S3, nor any natural-boundary witness.
The synthesis of T1 and T2 gives generation-side closure: the member-layer conditions
carry exactly the information of S1 and S4, and do not carry S2 and S3. The boundary
of this closure is assumption F and the standard-fact reading S-1 of T1; it does not cover
the equivalence problem under alternative formalizations, nor does it cover rigid-layer
classification. Generation-side closure is the first component of the split closure of L2.
8.3
S3-Side Closure: Support and Localization of T3a
The witness of T3a is W0(s) = (1 −2−s)ζ(s), with coefficients a(n) = 1 (n odd), a(n) =
0 (n even). W0 satisfies C1: the coefficients are computable. It satisfies coprimality
multiplicativity: odd times odd gives odd, odd times even gives even, and even times
36


<!-- page 37 -->

even is not a coprime case. The local factors are F2(s) ≡1 and Fp(s) = (1 −p−s)−1 for
odd primes p. σa = 1, a1 = 1. W0 satisfies S1: absolute convergence for ℜs > 1. It
satisfies S2: ζ has a simple pole at s = 1, 1 −2−s takes the value 1/2 at s = 1, so W0
has a simple pole at s = 1 and is holomorphic elsewhere; ζ is of finite order, 1 −2−s is
an entire function of exponential type, and the product is of finite order. It satisfies S4:
the Euler product is explicitly given, a1 = 1, and the local factors are explicit series on
prime powers. W0 does not satisfy S3: its zeros include sk = 2πik/ log 2 (k a nonzero
integer), lying on ℜs = 0; ζ has no zeros on ℜs = 1 or ℜs = 0, so sk is a simple zero of W0
and W0(1 −sk)̸ = 0; if the standard functional equation held, the right-hand side could
vanish at sk only from zeros of the Gamma ratio, but the intersection of the zero set of
the Gamma ratio with the imaginary axis is at most finite and cannot cover the infinite
set {sk}; contradiction. Here the geometric statement of the zero set of the Gamma ratio
follows the corrected statement in Lemma 5.1(c): the poles of the denominator Γ(λjs+µj)
lie on the horizontal line ℑs = −ℑµj/λj, with real-part spacing 1/λj, and each horizontal
line intersects the imaginary axis in at most one sk.
Therefore S3 cannot be derived from the member-layer conditions together with S1,
S2, S4. The residence of S3 is not in the member layer. If the whole paper uses the
binary division into member layer and rigid layer, and the rigid layer is defined as the
part of S1–S4 that cannot be recovered from the member layer, then S3 resides in the
rigid layer. This localization is supported by T3a and is unconditional; its boundary
is the standard functional equation template and the definition of the rigid layer in the
whole paper. The localization of S2 must be distinguished: W0 satisfies S2, so S2 can be
satisfied by some member-layer objects; the universal necessity of S2 is not negated by
T3a, but is conditionally negated by T3b. The accurate content of the asset statement
is: the residence of S3 is in the rigid layer, and this localization holds unconditionally;
the localization of the residence of S2 is conditional and is as strong as A-O2-1.
T3a completes the no-go function: it excludes the proof route “the member-layer
conditions bootstrap the functional equation”. This no-go needs no literature support,
no natural-boundary witness, and no extension-side existence assumption. A W0-type
witness breaches the claim “the member-layer conditions imply S3”; a natural-boundary
witness (if it exists) breaches the claim “the member-layer conditions imply S2”. The two
kinds of breach correspond to two different Selberg axioms, cannot replace each other,
and cannot be merged into a single witness.
8.4
S2-Side Conditionality and the Narrowed Coordinates of
A-O2-1
The content of T3b is: if there exists a coefficient sequence satisfying witness requirement
W, then the corresponding Dirichlet series satisfies the member-layer conditions while S2
fails. Witness requirement W includes bounded multiplicativity, absolute convergence for
ℜs > 1 with σa = 1, natural boundary at ℜs = 1, and computability under assumption F.
This statement takes the existence of the witness as a premise; the existence of the witness
is not proved by T3b. The conditionality of T3b does not affect the unconditionality of
T3a, nor does it affect T1 and T2.
The status of A-O2-1 is blocking level, blocking only T3b and not the overall adju-
dication. Its coordinates are narrowed to three subitems. First, a sufficiency proof of
Criterion S or a checkable literature anchor: if Fb(s) = ∏︁(1 + bpp−s) (bp ∈{−1, +1})
37


<!-- page 38 -->

can be meromorphically continued across ℜs = 1, then there exists a real t such that
∑︁bpp−1−it converges; this sufficiency has not yet been proved. Second, an explicit com-
putable sign sequence satisfying Criterion S and the obstruction-lemma coordinates, to-
gether with divergence proofs for all twists. Third, verification of computability of the
resulting coefficient sequence a(n); this subitem is mechanical verification, covered by the
computability clause in assumption F. The blocking-level status of A-O2-1 is not resolved
by a machine-check pass; the existence of the extension-side witness and the sufficiency
of Criterion S still require independent credentials.
The split closure of L2 does not take the closure of T3b as a premise. The status line
of split closure follows the fixed reading throughout the paper in 8.1. This status line
prevents two misreadings: misreading the conditionality of T3b as the conditionality of
the overall adjudication; and misreading the unconditionality of T3a as the closure of the
universal negation of S2.
8.5
L3 Interface and Cross-Chapter Constraints
The status of L3 remains to be started. Its interface description is not affected by the
split closure of L2. L3 may cite the no-go conclusion of T3a, the rigid-layer localization
of S3, and the formalization boundary of assumption F; when citing T3a, it must not
be extended to a universal negation on the S2 side.
L3 must not treat the S2-side
conditionality as a closed premise, nor form a circular argument through T3b.
The
dependency relation between L3 and this installment is: L3 depends on T3a and the
localization of S3; this installment does not depend on L3. This interface constraint is
consistent with the dependency graph of the whole paper.
8.6
Final Status Declaration and Risk Boundary
The final status declaration is as follows, using the fixed reading of the status line in
8.1: L2 closes with “split closure”: the original equivalence claim does not hold, uncon-
ditionally supported by T3a; the generation side closes under assumption F (T1/T2; in
the general case of T1 with no pole at s = 1, σa = 1 is attached to the standard-fact
reading S-1); the unrecoverability on the S3 side is borne by T3a; the universal negation
on the S2 side remains conditional, with ledger item A-O2-1. The remaining ledger item
is the three subitems of A-O2-1: a sufficiency proof of Criterion S or a literature anchor;
an explicit computable sign sequence satisfying Criterion S and the obstruction-lemma
coordinates, together with divergence proofs for all twists; and verification of coefficient
computability. The conditional small debt S-1 is registered with the status line: a general
proof or literature anchor for σa ≥1 for non-identity class members, effective only under
the alternative reading that does not adopt the case-by-case route. The L3 interface is
unaffected.
38


<!-- page 39 -->

9
Conclusion
9.1
Final Content of the Adjudication
The member-layer identity debt L2 is closed in the form of a split closure. The original
identity claim was: member-layer Condition 1 C1 and the precisionized form C2′ of
Condition 2 exactly equal S1–S4. This claim is false. The negation is carried by an
explicit object:
W0(s) = (1 −2−s)ζ(s),
whose coefficients are a(n) = 1 for odd n and a(n) = 0 for even n. W0 satisfies C1
(coefficients computable), C2′ (coprime multiplicativity; local factor F2 ≡1, Fp(s) =
(1 −p−s)−1 for odd primes p; σa = 1; a1 = 1), satisfies S1 (absolute convergence for
Re s > 1), S2 (simple pole at s = 1, holomorphic elsewhere, finite order), and S4 (explicit
Euler product, a1 = 1, local factors explicit series on prime powers), but does not satisfy
S3. The proof of the failure of S3 is an elementary zero argument:
sk = 2πik
log 2
(k ∈Z \ {0})
is a simple zero of W0, and W0(1 −sk)̸ = 0; if the standard functional equation held,
the right-hand side could vanish at sk only through zeros of the Gamma ratio, while the
intersection of the zero set of the Gamma ratio with the imaginary axis is at most finite
and cannot cover the infinite set {sk}. This negation does not depend on a natural-
boundary witness, does not depend on an existence assumption on the extension side,
and does not depend on any unchecked literature paraphrase.
The location of S3 is directly carried by this counterexample: S3 cannot be derived
from the member-layer conditions together with S1, S2, and S4; if the rigid layer in the
full text is defined as the part of S1–S4 that cannot be recovered from the member layer,
then S3 lies in the rigid layer. The boundary of this location is the standard functional-
equation template and the full-text definition of the rigid layer; it is not a determination
of the global status of S3 in the general Selberg class, nor does it cover nonstandard
readings of the functional equation.
9.2
Four Theorem Statuses and Their Epistemological Division
of Labor
The forward correspondence is carried by T1. Under Hypothesis F, a Dirichlet series
satisfying S1–S4 and not identically equal to 1 satisfies the functional correspondence of
C1 and C2′. The abscissa clause of C2′ is a strict proposition in the case where s = 1 is
indeed a pole and in the non-principal-character case; in the general case with no pole
at s = 1, it is used according to the standard-fact reading. The cross-boundary clause of
C2′ only asserts that an absolutely convergent representation cannot cross the boundary
by itself; cross-boundary information is additional structure beyond the data in the half-
plane of convergence. The functional equation is one kind of additional symmetry, not a
logically necessary condition for crossing the boundary.
The reverse direction on the generative side is carried by T2. Under Hypothesis F, a
Dirichlet series satisfying C1, the boundary constraint σa = 1, and coprime multiplicativ-
ity satisfies S1 and S4 (the fixed formulation of the full text, with no additional growth
39


<!-- page 40 -->

condition). The proof of T2 uses only C1, the boundary constraint of C2′, coprime mul-
tiplicativity, and the computability clause of Hypothesis F; it does not use S2 or S3, and
it does not use any natural-boundary witness.
The reverse direction on the extension side splits into two subpropositions.
T3a
is the S3-side irrecoverability, which holds unconditionally, with witness W0, and its
proof is the elementary zero argument. T3b is the S2-side irrecoverability, which holds
conditionally: if there exists a coefficient sequence satisfying witness requirement W, then
the corresponding series satisfies the member-layer conditions while S2 fails; the existence
of the witness itself is not proved by T3b and is registered as the narrowed content of
A-O2-1.
The epistemological statuses of the four propositions must be strictly distinguished.
The pole case and the non-principal-character case of T1, together with T2 and T3a,
are unconditional or depend only on explicitly stated formalization clauses; the general
no-pole-at-s = 1 case of T1 is used according to the standard-fact reading; T3b is con-
ditional, its condition being the closure of A-O2-1. The negation of the identity claim
consumes only the existence counterexample of T3a, not the universal negation of T3b.
This distinction is the key to the adjudication not being self-contradictory: misreading
the conditionality of T3b as conditionality of the overall adjudication would create a con-
clusion overdraft; misreading the unconditionality of T3a as the closure of the universal
negation on the S2 side would create another kind of conclusion overdraft.
9.3
Split Structure of the Generative Side and the Extension
Side
What is closed on the generative side is: the member-layer conditions exactly carry the
information of S1 and S4. T1 gives the constructive correspondence “S1–S4 ⇒C1+C2′”;
T2 gives the reverse direction “C1+C2′ (under Hypothesis F) ⇒S1+S4”.
Together
they characterize the load-bearing upper limit of the member layer: the member layer
can bootstrap the absolute convergence and Euler-product structure of the generative
side, but cannot bootstrap the meromorphic continuation and functional equation of the
extension side.
The split structure on the extension side is: the S3 side is unconditionally breached
by W0; the conditional breach on the S2 side is carried by witness requirement W. The
two breaches correspond to two different Selberg axioms and cannot substitute for each
other. A W0-type witness satisfies S2 while failing S3; a natural-boundary witness (if
it exists) satisfies the member-layer conditions while failing S2. Merging the two into a
single witness would confuse the epistemological statuses of the two axioms; treating T3b
as a substitute for T3a would exceed the proof boundary.
This split structure is not a matter of record-keeping convenience, but the direct con-
tent of the adjudication. The failure of the original identity claim has precise coordinates:
the failure on the S3 side is an existence negation and has been unconditionally closed;
the failure on the S2 side is a universal negation and remains conditional. The “closure”
in split closure refers to the former; the “split” refers to the fact that the latter and the
former cannot be merged.
40


<!-- page 41 -->

9.4
Remaining Accounts and the Boundary of Machine-Check
Certificates
A-O2-1 is the only remaining core account. Its status is blocking level; it blocks only T3b,
and does not block T3a, T1, T2, or the overall adjudication. Its coordinates are narrowed
to three subitems: a proof of the sufficiency of Criterion S or a checkable literature anchor
(in the direction of prime-series boundary theorems); an explicit computable sign sequence
satisfying Criterion S and the obstacle lemma conditions, together with divergence proofs
for all its twists; and a computability verification of the resulting coefficient sequence
(mechanical, covered by the computability clause of Hypothesis F). The blocking-level
status of A-O2-1 is not dissolved by machine-check passing; the existence of an extension-
side witness and the sufficiency of Criterion S still require independent certificates.
The coverage of the machine-check protocol is the generative side and the member
side.
MC1, MC2, and MC3 verify the algebraic consistency of coefficient tables, the
equality of truncated Euler-product expansions and direct series within finite trunca-
tions, and the unit-coefficient condition; natural boundaries and non-continuability have
no machine criterion and are borne by A-O2-1. MC3 incorporates the member-side cer-
tificate of W0 into the protocol, but does not cover the analytic argument that W0 does
not satisfy S3; the latter is carried by the zero argument. Machine-check passing only
indicates reproduction of certificate pages within a finite range, not that the mathemat-
ical proposition has been proved; a “pass” in the ledger must not be rewritten as an
extension-side conclusion.
If T1 adopts the case-splitting route for the general no-pole-at-s = 1 case, then S-1 is
activated as a conditional minor debt: “general proof or literature anchor for non-identity
class members σa ≥1.” S-1 has already been registered with the L2 status line in the
debt master table of Appendix E.2 (see the S-1 row in Table E.2), with the registration
formulation “entered into the master table, effective conditionally”: its effective condition
is that T1 adopts this case-splitting route, and it is not effective under the reading in
which the pole case and the non-principal-character case are self-sufficiently usable; its
status is a conditional minor debt and does not block the overall adjudication. The status
line (8.1), the debt master table (E.2), and this section are consistent in their formulation
of S-1; other places in the full text that cite S-1 do not repeat the conditional explanation.
9.5
Formalization Boundary and Rigid-Layer Boundary
Hypothesis F is the relativization premise for all reverse conclusions in this chapter.
Under F0–F2 and F5, the validity of T1, T2, and T3a can be checked item by item;
under F3, W0 does not satisfy Dirichlet convolution idempotence, and T3a cannot claim
to hold; under F4, the abscissa of conditional convergence of W0 is 0 rather than 1, and
T3a cannot claim to hold. The identity proposition under alternative formalizations is
an open problem; this chapter does not claim that Hypothesis F is the only legitimate
reading.
The rigid-layer boundary is: this chapter only proves that S3 is not within the in-
ferential scope of the member layer, does not determine the global status of S3 in the
general Selberg class, does not touch the classification problem of the rigid layer, and
the conjecture-level status of Condition 3 itself is not affected by the adjudication of this
chapter. The location of S3 in the rigid layer is bounded by the full-text definition of
the rigid layer; if that definition contains more structure than “S1–S4 minus the part
41


<!-- page 42 -->

recoverable from the member layer,” then this location must be rechecked according to
that definition.
9.6
L3 Interface and Cross-Part Constraints
The status of L3 remains pending start. Its interface description is not affected by the
split closure of L2. L3 may cite the no-go conclusion of T3a, the rigid-layer location of
S3, the formalization boundary of Hypothesis F, and the explicit construction and zero
argument of W0. When L3 cites T3a, it must not extend it to a universal negation on the
S2 side; it must not treat the conditionality on the S2 side as a closed premise; it must
not form a circular argument through T3b; and it must not cite the witness template
of Appendix B as an existing natural-boundary witness. L3 depends on T3a, the S3
location, the formalization boundary of Appendix C, and the W0 construction; this part
does not depend on L3.
9.7
Prudent Assessment and Risk Boundary
The following is established with certainty. W0 satisfies the member-layer conditions and
S1, S2, and S4 while not satisfying S3; the proof of this negation is the elementary zero
argument, which does not depend on a natural-boundary witness or unchecked literature,
and in which the pole geometry of the denominator Gamma factor has been precisely
formulated as a discrete point sequence on the horizontal lines
Im s = −Im µj
λj
,
with real-part spacing 1/λj, intersecting the imaginary axis in at most one sk.
The
generative-side reverse direction of T2 holds under Hypothesis F and does not use S2
or S3.
The pole case and the non-principal-character case of T1 are strict proposi-
tions; the abscissa equality in the general no-pole-at-s = 1 case is used according to the
standard-fact reading S-1. The falsification record of Lemma W strictly holds: a random
Rademacher sign sequence provides a counterexample that is non-eventually periodic but
has natural boundary at Re s = 1/2, and the Hadamard gap condition fails on the prime
sequence.
The conditional content and risks are as follows. First, the existence of the witness
for T3b is unproved; the universal negation on the S2 side remains conditional, and
the blocking-level status of A-O2-1 is not dissolved by the adjudication of this chapter.
Second, the general no-pole-at-s = 1 case of T1 relies on the standard-fact reading S-1;
if full self-sufficiency is required, this case needs an independent certificate page. Third,
the location of S3 in the rigid layer relies on the standard functional-equation template
and the full-text definition of the rigid layer; under nonstandard readings it must be
rechecked. Fourth, the “finite order” clause in the S2 verification of W0 uses the finite
order of ζ and growth control for entire functions of exponential type; this argument is
standard, but if the formulation of S2 adopts a different definition of order, it must be
checked item by item. Fifth, the machine-check protocol covers only the generative side
and the member side; extension-side assertions have no machine criterion, and machine-
check passing must not replace analytic argument. Sixth, this chapter does not involve
42


<!-- page 43 -->

the classification of the rigid layer, nor does it determine the global status of S3 in the
general Selberg class.
The final status statement is as follows, using the full-text fixed reading of Section
8.1 of Section 8: L2 is closed by split closure: the original identity claim is
false, unconditionally supported by T3a; the generative side is closed under
Hypothesis F (T1/T2; the general no-pole-at-s = 1 case of T1 has σa = 1
hanging on the standard-fact reading S-1); S3-side irrecoverability is carried
by T3a; the universal negation on the S2 side remains conditional, on account
A-O2-1. The remaining account is the three subitems of A-O2-1; the L3 interface is
unaffected. Split closure is not universal closure; its content is limited to the juxtaposition
of the unconditionality of T3a and the conditionality of T3b.
Remark
This manuscript was translated with assistance from DeepSeek; mathematical modeling
and literature review were supported by DeepSeek.
References
[1] Selberg, Atle. “Old and New Conjectures and Results about a Class of Dirichlet Se-
ries.” In Proceedings of the Amalfi Conference on Analytic Number Theory (Maiori,
1989), edited by E. Bombieri et al., 367–385. Salerno: Universit`a di Salerno, 1992.
[2] Kaczorowski, Jerzy, and Alberto Perelli. “The Selberg Class: A Survey.” In Number
Theory in Progress, Vol. 2 (Zakopane-Ko´scielisko, 1997), edited by K´alm´an Gy˝ory,
Henryk Iwaniec, and Jerzy Urbanowicz, 953–992. Berlin: de Gruyter, 1999.
[3] Titchmarsh, Edward C. The Theory of the Riemann Zeta-Function. 2nd ed., revised
by D. R. Heath-Brown. Oxford: Clarendon Press; New York: Oxford University
Press, 1986.
[4] Apostol, Tom M. Introduction to Analytic Number Theory. Undergraduate Texts in
Mathematics. New York: Springer-Verlag, 1976.
[5] Estermann, Theodor. “On Certain Functions Represented by Dirichlet Series.” Pro-
ceedings of the London Mathematical Society s2-27 (1928): 435–448.
[6] Hadamard, Jacques. “Essai sur l’´etude des fonctions donn´ees par leur d´eveloppement
de Taylor.” Journal de Math´ematiques Pures et Appliqu´ees 4e s´erie, 8 (1892): 101–
186.
[7] Hardy, G. H., and Marcel Riesz. The General Theory of Dirichlet’s Series. Cambridge
Tracts in Mathematics and Mathematical Physics, no. 18. Cambridge: Cambridge
University Press, 1915.
43


<!-- page 44 -->

[8] von Mangoldt, Hans. “Zu Riemanns Abhandlung ‘¨Uber die Anzahl der Primzahlen
unter einer gegebenen Gr¨osse’.” Journal f¨ur die reine und angewandte Mathematik
114 (1895): 255–305.
[9] Turing, A. M. “On Computable Numbers, with an Application to the Entschei-
dungsproblem.” Proceedings of the London Mathematical Society s2-42 (1936): 230–
265.
[10] Ahlfors, Lars V. Complex Analysis: An Introduction to the Theory of Analytic Func-
tions of One Complex Variable. 3rd ed. International Series in Pure and Applied
Mathematics. New York: McGraw-Hill, 1979.
[11] Kolmogorov, A. N. Grundbegriffe der Wahrscheinlichkeitsrechnung. Ergebnisse der
Mathematik und ihrer Grenzgebiete, Band 2, Heft 3. Berlin: Julius Springer, 1933.
For a modern standard formulation of the two-series theorem, see Durrett, Richard.
Probability: Theory and Examples. 3rd ed. Belmont, CA: Thomson Brooks/Cole,
2005, Section 1.8.
[12] Kahane, Jean-Pierre. Some Random Series of Functions. 2nd ed. Cambridge Studies
in Advanced Mathematics 5. Cambridge: Cambridge University Press, 1985.
[13] Tanaka, Chuji. “Note on Dirichlet Series. III. On the Singularities of Dirichlet Se-
ries (III).” Tohoku Mathematical Journal, 2nd ser., 4 (1952): 49–53. See also the
same series: Tanaka, Chuji. “Note on Dirichlet Series. V. On the Integral Functions
Defined by Dirichlet Series (I).” Tohoku Mathematical Journal, 2nd ser., 5 (1953):
67–78.
[14] Hadamard, Jacques. “Sur la distribution des z´eros de la fonction ζ(s) et ses
cons´equences arithm´etiques.” Bulletin de la Soci´et´e Math´ematique de France 24
(1896): 199–220.
[15] de la Vall´ee Poussin, Charles-Jean. “Recherches analytiques sur la th´eorie des nom-
bres premiers.” Annales de la Soci´et´e Scientifique de Bruxelles 20 (1896): 183–256.
[16] Zhou, Changzheng, and Ziqing Zhou. “The Ladder of Truncation A: A Unified Cri-
terion for Hard Truncation, Soft Truncation, and Meta-Truncation.” Zenodo, 2026.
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
44


<!-- page 45 -->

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
[32] Zhou, Changzheng, and Ziqing Zhou. “The Ladder of Truncation L1: Triangulated
Realization of Cohomological Carriers—Euler-Factor Defect Chain Complex.” Zen-
odo, 2026. https://doi.org/10.5281/zenodo.23824814.
45


<!-- page 46 -->

Appendix A Complete Run Record of the Machine-
Check Protocol
A.1 Normalized Restatement of the Protocol
This appendix is the normalized certificate page for the machine-check protocol in the
main text. Normative basis: every assertion in the protocol must be reproducible in
this appendix to the same granularity; all readings in the protocol are exact integer or
rational-arithmetic results, with no floating point and no statistical component.
Criterion MC1 (ζ instance). Take a(pk) = 1 for all primes p and k ≥0.
Pipeline A (Euler-product truncated expansion): take truncation bound x ≥N,
compute the finite product
∏︂
p≤x
∑︂
k≥0, pk≤N
p−ks,
expand to n ≤N, and read coefficients αA(n).
Pipeline B (log-coefficient Dirichlet-ring Taylor exponential): take log coefficients
c(pk) = 1/k, c(n) = 0 when n is not a prime power, compute in the Dirichlet formal
power series ring
exp
(︄∑︂
n≤N
c(n)n−s
)︄
,
and read coefficients αB(n).
Consistency criterion: αA(n) = αB(n) for all n ≤N. Support criterion: c(n)̸ = 0 if
and only if n is a prime power; at n = 1, c(1) = 0.
Criterion MC2 (mod 5 Legendre character instance). Take a(n) = χ(n), with χ the
mod 5 Legendre character. The coprime multiplicativity check traverses m, n ≤300 with
gcd(m, n) = 1, generates the coefficient table up to 90000 to cover the maximum value of
mn, and checks a(mn) = a(m)a(n). The Euler-product consistency check is the equality
of coefficients of the truncated Euler product and the direct series at n ≤N.
Criterion MC3 (W0 instance).
Take the coefficients of W0: a(n) = 1 for odd n,
a(n) = 0 for even n.
First item, coprime multiplicativity: traverse m, n ≤300 with gcd(m, n) = 1, generate
the coefficient table up to 90000, and check a(mn) = a(m)a(n).
Second item, Euler-product truncated consistency: take x ≥N, construct the finite
product
∏︂
p≤x, p odd prime
(1 −p−s)−1,
explicitly set the local factor F2(s) = 1 at p = 2; expand in the formal Dirichlet series
ring to n ≤N, read coefficients α(n), and check α(n) = a(n) for all n ≤N.
Third item, unit-coefficient check: read a(1) and check a(1) = 1.
Parameter points are uniformly N ∈{50, 100, 200}; the truncation bound is x = N.
A.2 Run Results
The readings at the three parameter points are registered under five major categories,
with MC3 containing three sub-readings.
46


<!-- page 47 -->

MC1 dual-pipeline consistency: pass.
MC1 support criterion: pass.
MC2 coprime multiplicativity: pass.
MC2 Euler-product consistency: pass.
MC3 coprime multiplicativity (sub-reading one): pass.
MC3 Euler-product truncated consistency (sub-reading two): pass.
MC3 unit-coefficient check (sub-reading three): pass.
There are seven readings in total, and all three parameter points pass. MC3 incorpo-
rates the member-side certificate of W0 into the protocol, but does not cover the analytic
argument that W0 does not satisfy S3; the latter is carried by the zero-distribution argu-
ment and not by a machine-check criterion.
A.3 Assembly Event Certificate
Event: during the first run, the local-factor dictionary omitted the k = 0 constant term
and registered only (p, k) ↦→a(pk) for k ≥1.
Propagation: the identity element of multiplicative convolution was lost, coefficients
were globally shifted, and both levels of criteria all failed.
Diagnosis: the first mismatch was at n = 1 (the identity coordinate), located at the
assembly layer.
Fix: add (p, 0) ↦→1; rerun all three parameter points and all pass.
Qualification: an assembly-layer defect, not a mathematical defect. Such a loss cannot
masquerade as a theorem in the ledger; the value of the dual-pipeline design lies precisely
here.
A.4 Coverage Declaration
MC1, MC2, and MC3 are all certificates for the generative side and the member side.
They verify the algebraic consistency of coefficient tables, the equality of truncated Euler-
product expansions and direct series within finite truncations, and the unit-coefficient con-
dition. Natural boundaries and non-continuability have no machine criterion; extension-
side assertions are borne by A-O2-1. MC3 does not verify the S2 finite-order property of
W0, does not verify the zero argument that W0 does not satisfy S3, and does not verify
any natural-boundary location. Machine-check passing does not constitute a mathemat-
ical proof that “the member-layer conditions hold”; it constitutes only a certificate page
within a finite range.
A.5 Independent Reproduction Guide
All readings in this appendix can be reproduced by the following procedure in any exact
rational-arithmetic environment, without relying on external code libraries or external
data.
Reproduction environment requirements: any interpreter supporting arbitrary-
precision integer and rational arithmetic; floating point forbidden; total time limit 104
seconds, memory limit 64GB.
To reproduce the three sub-readings of MC3 (W0 instance):
47


<!-- page 48 -->

Step one (coefficient table generation): for n = 1 to 90000, set a(n) = 1 for odd n
and a(n) = 0 for even n. Sample coordinates: a(1) = 1, a(2) = 0, a(9) = 1, a(12) = 0,
a(89999) = 1.
Step two (coprime multiplicativity verification): traverse m = 1 to 300 and n = 1 to
300, and for each ordered pair with gcd(m, n) = 1, check
a(mn) = a(m) · a(n).
Sample coordinates: (m, n) = (2, 3): a(6) = 0 = 0 · 1; (m, n) = (3, 5): a(15) = 1 = 1 · 1;
(m, n) = (9, 25): a(225) = 1 = 1 · 1; (m, n) = (4, 9): a(36) = 0 = 0 · 1. The mismatch
count over all coprime pairs is 0.
Step three (Euler-product truncated consistency verification): for each parameter
point N ∈{50, 100, 200}, take truncation bound x = N, construct the finite product
∏︂
p≤x, p odd prime
⎛
⎝
∑︂
k≥0, pk≤N
p−ks
⎞
⎠,
explicitly set F2(s) = 1, expand in the formal Dirichlet series ring to n ≤N, read α(n),
and compare with the coefficient table from step one. Sample coordinates (N = 200):
α(1) = 1 (identity coordinate, corresponding to the fix point of the assembly event);
α(2) = 0 (direct reading of F2 ≡1); α(15) = 1; α(30) = 0; α(199) = 1 (199 is an odd
prime, contributed only by the first power of p = 199). The mismatch count for all n ≤N
is 0.
To reproduce MC1 (ζ instance) with the dual pipeline: for each N ∈{50, 100, 200},
Pipeline A computes
∏︂
p≤N
⎛
⎝
∑︂
k≥0, pk≤N
p−ks
⎞
⎠
and expands to coefficients αA(n) at n ≤N; Pipeline B computes
exp
(︄∑︂
n≤N
c(n)n−s
)︄
with c(pk) = 1/k, c(n) = 0 when n is not a prime power, and reads αB(n). Expected
readings: αA(n) = αB(n) = 1 for all n ≤N (the truncated form of the fundamental
theorem of arithmetic); support criterion: c(n)̸ = 0 if and only if n is a prime power, and
c(1) = 0.
To reproduce MC2 (mod 5 Legendre character instance): the coefficient table is a(n) =
χ(n), with χ the mod 5 Legendre character (χ(1) = 1, χ(2) = −1, χ(3) = −1, χ(4) = 1,
χ(5) = 0, period 5). Sample coordinates: (m, n) = (2, 3): a(6) = χ(1) = 1 = (−1)·(−1) =
a(2)a(3); (m, n) = (4, 7): a(28) = χ(3) = −1 = 1 · (−1) = a(4)a(7); (m, n) = (5, 2):
a(10) = 0 = 0 · (−1) = a(5)a(2). Euler-product truncated consistency is isomorphic to
step three of MC3, and the expected mismatch count is 0.
The above readings correspond one-to-one with the seven readings registered in A.2.
If any reproduction result is inconsistent with A.2, locate it according to the assembly
event procedure of A.3: the n-coordinate of the first mismatch is the diagnostic entry
point.
48


<!-- page 49 -->

Appendix B Witness Family: Parameterized Template,
Verification Route, and Status
B.1 Parameterized Template and Pool-Entry Conditions
Take a prime sequence p1 < p2 < · · · and a sign sequence b = (bj), bj ∈{−1, +1}. Define
a1 = 1, apj = bj, apk
j = 0 for k ≥2, and an = ∏︁
p|n ap. Then
Fb(s) =
∑︂
j
bjp−s
j
=
∏︂
p
(1 + bpp−s).
A candidate sign sequence b enters the witness candidate pool only if it simultaneously
satisfies the following conjunction of conditions:
(I1) the antecedent or contrapositive form of Criterion S holds;
(I2) all obstacle lemma conditions O1–O3 are satisfied (infinite prime set, non-finite-
recursive local generation, avoidance of finite prime support);
(I3) all witness requirements W1–W4 are satisfied (bounded multiplicativity, absolute
convergence for Re s > 1 and σa = 1, Re s = 1 is a natural boundary, Hypothesis F
computable).
B.2 Two-Step Verification
Step 1 (multiplicativity and Euler product): by the unique factorization theorem and
coprime multiplicativity, the Euler-product decomposition holds in the formal Dirichlet
series ring; the prime-power value table is explicit and halts regularly, so C1 is satisfied.
Step 2 (σa = 1): the upper bound is given by comparison with the prime sum; the
lower bound is given by the nontriviality of b and the divergence of ∑︁
p p−1. Hence, under
Hypothesis F, the member-layer boundary clause is satisfied.
The conclusions of this two-step verification are independent of the natural-boundary
location, and therefore do not fail because of any falsification of a natural-boundary
implication relation.
B.3 Status of the Core Lemma
Lemma W (falsified; retained as a counterexample archive). The proposition “if bp is
not eventually periodic, then Gb(s) = ∑︁bpp−s has natural boundary Re s = 1” is false.
Counterexample: a random Rademacher sign sequence is almost surely not eventually
periodic, but its series almost surely has natural boundary at Re s = 1/2. The Hadamard
gap condition fails on the prime sequence (log pj+1/ log pj →1). Coordinate: the random-
sign boundary is at 1/2, not 1. This lemma cannot serve as a premise for any subsequent
argument.
New core Lemma W′ (precise formulation of Criterion S). Let bp ∈{−1, +1} and
Fb(s) =
∏︂
p
(1 + bpp−s).
49


<!-- page 50 -->

If Fb(s) admits meromorphic continuation beyond Re s = 1, then there exists t ∈R such
that ∑︁
p bpp−1−it converges. The sufficiency proof of this criterion has not been completed
and is registered as a special account.
Account coordinates (the three subitems of A-O2-1):
(a) a proof of the sufficiency of Criterion S or a checkable literature anchor (in the
direction of prime-series boundary theorems);
(b) an explicit computable sign sequence satisfying Criterion S and the obstacle lemma
conditions, together with divergence proofs for all its twists;
(c) a computability verification of the resulting coefficient sequence an (mechanical,
covered by the computability clause of Hypothesis F).
Status: blocking level (blocks only T3b; does not block T3a, T1, T2, or the overall
adjudication).
Appendix C List of Alternative Formalizations of Hy-
pothesis F
Number
Alternative
Formalization
T1
T2
T3a
T3b
Status
F0
Computability + pointwise
multiplicativity + σa = 1
Holds
Holds
Holds
Conditional
Baseline
F1
Computability weakened to
decidability
Holds
Holds
Holds
Conditional
Maintained
F2
Strengthened to primitive
recursion
Holds
Holds
Holds
Conditional
Maintained
F3
Pointwise multiplicativity
→Dirichlet convolution
closure
(i) weak-
ened
Fails
Not
claimed
to hold
Affected
Open (failure coordinate:
W0 does not satisfy
convolution idempotence;
(a ∗a)(3) = 2̸ = a(3) = 1).
F4
σa = 1 →σc = 1
C2′ fails
S1 fails
Not
claimed
to hold
Affected
Open (failure coordinate:
W0’s abscissa of conditional
convergence is 0 rather than
1).
F5
Remove algorithmic
operability
(i)
content
vacuous
Holds
Holds
Conditional
Partially maintained
Table 1: Alternative formalizations of Hypothesis F.
C.1 Note: Scope of Formalization Applicability of T3a
T3a holds under F0–F2 and F5. Under F3, the coefficients of W0 do not satisfy Dirichlet
convolution idempotence, so W0 does not satisfy the member-layer clause under F3, and
T3a cannot claim to hold under F3. Under F4, the abscissa of conditional convergence of
W0 is 0, so it does not satisfy the boundary clause σc = 1, and T3a cannot claim to hold
under F4. T3a does not claim robustness with respect to all alternative formalizations;
its scope of applicability is marked row by row in the table. W0 is a constructively given
object, not a product derived from the member conditions; once its existence is readable,
the zero argument of T3a holds under the corresponding formalization.
50


<!-- page 51 -->

C.2 Note: Expansion Discipline
Every new row must specify the theorem coordinate that fails; it is not permitted to give
only a conclusion without a coordinate. The “conditional” entry in the T3 column means
that T3b has the closure of A-O2-1 as its premise; it does not refer to T3a.
Appendix D Checklist Guide for Necessary Condi-
tions of the Obstacle Lemma
D.1 Checklist Template
Obstacle condition O1: infinite prime set (i.e., clause (a) of the three clauses listed in
Section 4.4 of the main text: the nonzero support involves infinitely many primes).
Obstacle condition O2: non-finite-recursive local generation, or the local generating
series is not a finite-recursive rational function (i.e., the strengthened reading of clause
(b) listed in Section 4.4).
Obstacle condition O3: avoidance of finite prime support (i.e., not satisfying the
situation in which finite prime support and finite-recursive local generation both hold;
clause (c) of Section 4.4 is the conjunction of O1 and O2, and falling into either O1 or
O2 already avoids it).
Pool-entry condition (I1): the antecedent or contrapositive form of Criterion S holds
(the same object as pool-entry condition (I1) in Appendix B.1).
Only when all three obstacle conditions pass does one enter the witness candidate
pool; (I1) is an additional screening condition for the candidate pool.
(I1) does not
replace O1–O3; it is an additional constraint on the natural-boundary location, and its
sufficiency is on account A-O2-1.
D.2 Three Working Examples
Example 1: only p = 2, a2k = 1. F(s) = (1 −2−s)−1, meromorphic in the whole plane.
O1 and O3 are triggered, so it is excluded.
Example 2: mod 5 Legendre character. L(s, χ) is meromorphic in the whole plane.
O2 is triggered (the local factor comes from a fixed finite recursive structure), so it is
excluded. This example shows that O1 and O2 are independent: the mod 5 character
involves an infinite prime set, but its local structure is finite recursive.
Example 3: Fibonacci-type local recursion (denominator 1 −z −z2). O2 and O3 are
triggered, so it is excluded.
Conclusion: the three obstacle conditions are independent and each is necessary; the
surviving family is nonempty (Appendix B template), and nonemptiness is on account
A-O2-1. This debt has been upgraded to blocking level and blocks only T3b.
51


<!-- page 52 -->

Appendix E Symbols and Debt Master Table
E.1 Symbol Table
• S1–S4: fixed formulation of the Selberg axioms.
• C1: member-layer Condition 1 (explicit generators and explicit generation rules).
• C2′: precisionized form of member-layer Condition 2 (including the abscissa clause
and the cross-boundary additional-structure reading).
• F: Hypothesis F (computability, coprime multiplicativity, σa = 1).
• MC1, MC2, MC3: machine-check criteria.
• N: machine-check parameter point.
• Fb, W0: witness template and W0 counterexample object.
• T1, T2, T3a, T3b: four theorem statuses (forward, generative-side reverse, S3-side
unconditional, S2-side conditional).
• O1–O3: obstacle lemma conditions.
• Criterion S: sufficient criterion that continuation beyond Re s = 1 implies conver-
gence of some twist.
• A-O2-1: extension-side witness self-sufficiency verification debt.
• L2: member-layer identity debt.
• L3: defect-operator independent construction debt.
E.2 Debt Master Table
Number
Content
Status
Certificate/Commitment
Closer
L2
Member-layer identity debt
Split closure: generative side closed under
Hypothesis F (T1/T2; the general
no-pole-at-s = 1 case of T1 has σa = 1 hanging
on standard-fact reading S-1); S3 side
unconditional (T3a); S2 side conditional (T3b,
on account A-O2-1).
Chapters 2, 3, 5, 7, 8
A-O2-1
Extension-side witness
self-sufficiency verification
Blocking level (only blocks T3b); coordinates
narrowed to (a) proof of sufficiency of Criterion
S or literature anchor; (b) explicit computable
sign sequence satisfying Criterion S and obstacle
conditions, and divergence proof for all twists;
(c) coefficient computability verification.
Appendix B; subsequent
series or external review
L3
Defect-operator independent
construction
Pending start
Interface see Appendix G
S-1
General proof or literature
anchor for non-identity class
members σa ≥1
Conditional minor debt, registered with the L2
status line, effective only under alternative
readings that do not adopt the case-splitting
route.
Standard-fact reading or
independent certificate page
Table 2: Debt master table.
52


<!-- page 53 -->

Governance discipline: status changes must be accompanied by a certificate page or
account coordinates, and must not be changed orally. Every “closed” or “unconditional”
clause in a status line must inline its premise coordinates (Hypothesis F, S-1, A-O2-1)
and must not be a bare statement. All strong claim clauses in the full text are subject
to the same law as the status lines: any assertion using load-bearing wording such as
“unconditional,” “elementary self-sufficient,” or “split closure” must inline its premise
coordinates (the section number of the constructive verification, the lemma number, or
the account coordinate) within its sentence or in the immediate vicinity, and must not
provide the reading only in a distant section. This discipline extends to subsequent series:
when L3 and later parts cite strong claim clauses of this part, the citation must carry
the premise coordinates together with it and must not be a bare citation. Machine-check
readings are registered only as generative-side/member-side certificates and must not be
rewritten as extension-side conclusions. The blocking-level status of A-O2-1 does not
block T3a or the overall adjudication, but it blocks the closure formulation of T3b.
Appendix F Literature Anchor Checklist
F.1 Standard Anchor Check
For standard conclusions such as the formulation of S1–S4, the convergence theory of
Dirichlet series, the Euler-product decomposition, and the zero distribution of the ζ
function, citations are limited to generally accepted standard results. If a review finds a
paraphrase deviation, the scope of influence is traced back locally from the coordinate of
the citation.
F.2 Correction Entries Against Classical Comparison Results
There is a class of classical results studying Euler products of the form ∏︁
p h(p−s), where
h is a fixed integer-coefficient polynomial or rational function. Their typical dichotomy
is as follows: if h is a ratio of cyclotomic polynomials, then the Euler product reduces to
a product of finitely many ζ(νs) and admits continuation in the whole plane; otherwise,
the natural boundary lies at Re s = 0, and the singularities lie at
s = −log ρ
log p + 2πik
log p
(ρ a root of h, k ∈Z), accumulating near the imaginary axis as p →∞.
The gap coordinates between this result and the extension-side needs of this paper
are three.
(a) Boundary location: the boundary is at Re s = 0, not Re s = 1; translating F(s−1)
to move the boundary to 1 introduces coefficients n · an, destroying boundedness.
(b) Coefficient boundedness: the witnesses in such results generally have unbounded
coefficients (for example, Fibonacci-type local recursion produces exponentially growing
coefficients), incompatible with the boundedness clause W1 of the witness requirements.
53


<!-- page 54 -->

(c) Local-factor structure: such results require local factors given by fixed integer-
coefficient polynomials independent of the prime p; the witness requirements here allow
local factors to vary with p.
Correction conclusion: such results cannot directly serve as a witness source for the
extension side of this paper; they are retained as comparison literature to calibrate the
coordinates of the witness requirements and do not carry the function of proving witness
existence. Full-text check status: paraphrase deviation found; correction see Section 5.3
of Section 5. This correction does not change the unconditionality of T3a, nor does it
change the conditionality of T3b.
F.3 Pending Anchor in the Direction of Prime-Series Boundary
Theorems
The argument for the existence of an extension-side witness may refer to the direction of
convergence/divergence criteria for prime series on the boundary. The literature anchor
in this direction is still pending verification; before verification is complete, this anchor
is bound to A-O2-1 and does not independently support any conclusion. The verification
scope includes: whether the sufficiency of Criterion S can be derived from known results
in this direction; whether the conclusions of this direction cover general sign sequences
beyond random sign sequences; and the compatibility of the convergence conditions of
this direction with witness requirements W1–W4. The full-text verification account is
bound to A-O2-1; this anchor is not written into the main-text argument chain and does
not serve as a supporting source for T3b.
Appendix G Interface Description with L3
G.1 Citable Items
T3a (no-go, unconditional, elementary self-sufficient): the member-layer conditions do
not imply S3, the witness W0 is explicitly given, and the zero argument uses only the
standard fact that ζ has no zeros on Re s = 1 and Re s = 0.
S3 location (already supported by T3a): S3 is not in the member layer; if the rigid
layer in the full text is defined as the part of S1–S4 that cannot be recovered from the
member layer, then S3 lies in the rigid layer. This location is bounded by the standard
functional-equation template and the full-text definition of the rigid layer.
Formalization boundary of Hypothesis F (Appendix C): T3a holds under F0–F2 and
F5; under F3 and F4, W0 does not satisfy the corresponding member-layer clauses, and
T3a does not claim to hold.
Explicit construction and zero argument of W0:
W0(s) = (1 −2−s)ζ(s),
whose zero set contains
sk = 2πik
log 2
(k ∈Z \ {0}),
54


<!-- page 55 -->

and the proof of the failure of S3 is the elementary zero argument.
G.2 Constraints
T3b is marked as “conditional; citation must take the closure of A-O2-1 as a premise.”
When L3 cites T3a, it must not extend it to a universal negation on the S2 side; it must
not treat the conditionality on the S2 side as a closed premise; it must not form a circular
argument through T3b. L3 must not cite the witness template of Appendix B as an
existing natural-boundary witness; that template is only a candidate template, and its
natural-boundary property is on account A-O2-1. This part does not depend on L3.
G.3 Dependency Graph
L3 ←{T3a, S3 location, Appendix C formalization boundary, W0 construction}.
This part ←∅(the conclusions of this part do not depend on any input from L3).
A-O2-1 blocks only T3b, and does not block T3a, T1, T2, or the overall adjudication.
55
