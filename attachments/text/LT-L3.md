

<!-- page 1 -->

The Ladder of Truncation L3: Zero-Reference Spectral
Zeta Construction and the Weil Bridge—O-L3 Debt
Decomposition and First-Layer Closure
Zhou Changzheng, Zhou Ziqing
Email: ziqing-zhou@outlook.com
October 31, 2026
Abstract
This paper registers the debt re-registration and spectral-landing closure of the
third-layer debt O-L3 in the number-theoretic truncation-coordinate registry. The
original debt required constructing a compact operator that does not cite zero data
and whose spectrum is exactly the set of reciprocals of nontrivial zeros. The core
conclusion of this paper is that the millennium-level open weight of this debt lies on
the positivity side of the Weil functional; the spectral landing can be independently
closed as a parallel asset, but the original debt as a whole cannot be registered as
the sum of the spectral landing and the positivity criterion. Specifically, construct
the unbounded self-adjoint operator H on ℓ2(N) by Hen = (log n)en. For ℜs > 1,
its exponential semigroup e−sH is trace class and Tr(e−sH) = ζ(s); the input of
this construction does not invoke zero coordinates, and its zero-reference quali-
fication is borne by the functional-equation route, with the Hadamard product
presented only as an output of the continued function. Object-type re-registration
shows that the compact-operator object of the original debt has not been deliv-
ered: H is an unbounded self-adjoint operator whose spectrum is {log n} rather
than {1/ρ}; between the two spectral diagrams there is currently no registered
zero-free-input conversion. The precise content of the debt re-registration theo-
rem is that the open weight of O-L3 is equivalent to the Weil positivity criterion,
not that O-L3 as a whole is strictly logically equivalent to the positivity criterion.
The obstruction map registers four coordinates—spectral rigidity, the distinction
between statistics and coordinates, circularity risk, and the spectral-diagram con-
version gap—which jointly characterize the current unreachability of the direct
construction route. The machine-check protocol rechecks trace truncation and zero
calibration readings within a finite window, but does not bear proof. The status of
the closing series is: spectral landing is closed in parallel, Weil positivity remains a
millennium-level open node; re-registration is an asset, the bridge is a legacy.
Keywords: Hilbert–P´olya program; spectral zeta function; Bost–Connes system; explicit
formula; Weil criterion; positivity; zeros; lever boundary; debt re-registration; object
type.
1


<!-- page 2 -->

1
Introduction
The third-layer debt O-L3 registered at the number-theoretic truncation coordinate re-
quires: construct a compact operator A such that the definition of A does not cite zero
data and σ(A) is exactly the set {1/ρ} of reciprocals of nontrivial zeros. This debt carries
a lever boundary: if the construction is completed and spectral consistency holds, then
the Riemann hypothesis is proved; conversely, defining A by the spectrum {1/ρ} and
reading it back is merely a restatement of an identity and does not constitute an inde-
pendent route. Therefore the open weight of the original debt presses on the subclause
“independent construction.”
The registration work of this paper separates the closable spectral-landing part of the
original debt from the unclosable positivity-criterion part. The spectral-landing part is
realized by the diagonal operator Hen = (log n)en on ℓ2(N): for ℜs > 1, Tr(e−sH) =
ζ(s), and the construction input is integer arithmetic and p-series convergence, without
invoking zero data. What this construction delivers is an unbounded self-adjoint operator
and its trace-class exponential semigroup, not the compact operator required by the
original debt; its spectrum is {log n}, not {1/ρ}. All known correspondences from the
logarithmic spectrum to the reciprocal spectrum pass through zero data, and a conversion
functor with zero-free input is currently unregistered. Therefore the spectral landing is a
parallel asset, not a component of the original debt.
The positivity-criterion part is fixed in the Weil functional form: for a suitable class of
test functions, W(f · f ∗) ≥0. The equivalence of this form with the Riemann hypothesis
takes the literature content of the Weil criterion; this paper does not repeat the proof but
registers only its coordinates as an open weight. The operator translation is borne by the
weighted trace functional τ Λ
f = Tr(MΛf(H)) for the prime side, with the diagonal entries
of MΛ taking von Mangoldt weights; the explicit formula serves as input connecting the
Archimedean side and the zero side, and the zero side is the output side rather than the
construction input. The fixing of the test-function class, the item-by-item verification of
trace-class properties, and the positivity proof itself belong to the open node L4.
This paper does not claim that the Riemann hypothesis is proved, does not claim that
the original debt is closed as a whole, and does not claim that the spectral landing fills
the compact-operator object type or the spectral-diagram conversion gap. The conclusion
of this paper is a registration-logical conclusion: the open weight of the original debt is
re-registered as the positivity criterion, and the spectral landing is closed in parallel;
re-registration is not decomposition, because decomposition requires that the sum of the
parts faithfully synthesize the whole, whereas in the current registration the conjunction of
the spectral landing and the positivity criterion does not constitute a sufficient condition
for the original debt.
2
Debt Re-registration Theorem
2.1
Registration Object, Exact Form, and Premise Boundary
This chapter deals with the object O-L3, the third-layer debt in the number-theoretic
layer. Its registered content is: there exists a compact operator A, the definition of A
2


<!-- page 3 -->

does not refer to zero data, and the spectrum σ(A) is exactly the set of reciprocals
of nontrivial zeros {1/ρ : ρ runs over nontrivial zeros}.
This debt carries a leverage
boundary: if the above construction is completed and spectral consistency holds, then
the Riemann Hypothesis holds; conversely, if one first defines A by the spectrum {1/ρ}
and then reads it back, this is merely a restatement of an identity and does not constitute
an independent route. This chapter does not reprove the Riemann Hypothesis, nor does
it treat the literature equivalence of the Weil criterion as a new theorem of this chapter;
it only performs debt re-registration and fidelity accounting.
To avoid the two readings of the phrase “spectral consistency” replacing each other,
this chapter fixes the following distinction.
Symbol convention (locked throughout). First, ρ exclusively denotes a nontrivial
zero; elements of the reciprocal spectrum {1/ρ} are written as 1/ρ, and no second symbol
is introduced; when an element of the reciprocal spectrum must be referred to by element
identity, write ιρ := 1/ρ (ι read as iota). Second, σ in the operator-theoretic context
exclusively denotes spectrum, written σ(H), σ(A), σ(F(H)); the critical-line coordinate
is always written Re s = 1/2, and σ is never used for the real part. Third, δ exclusively
denotes the truncation error δN(s), and is not used otherwise. Fourth, ψ only denotes
the logarithmic derivative of the Gamma function ψ = Γ′/Γ, and appears only in the
closed-form anchor registration of Appendix E.3. The above conventions are registered
again at the symbol-fixing point in 6.1, and are locked in the registration lock table (Lock
One) of Chapter 8; later chapters must not introduce usages conflicting with the lock.
Definition 2.1 (Original Debt O-L3). O-L3 means: there exists a compact opera-
tor A, the definition of A does not refer to zero data, and σ(A) = {1/ρ : ρ is a nontrivial zero}.
Here “does not refer to zero data” is an independent clause and is not automatically ob-
tained from the spectral-consistency clause.
Definition 2.2 (Spectral Landing Asset O-L3a). O-L3a means: there exists an
operator H that does not refer to zero data, such that its spectral zeta function equals
the zeta function in the convergence half-plane. The registered realization adopted in
this chapter is the diagonal operator Hen = (log n)en on ℓ2(N). For Re s > 1, e−sH is
trace class, and Tr(e−sH) = ∑︁n−s = ζ(s). O-L3a registers only spectral landing, not
“the spectrum is {1/ρ}”, and not the compact-operator object type.
Definition 2.3 (Positivity Form O-L3b).
O-L3b means: for the appropriate
test-function class M fixed in the Weil explicit formula, the Weil functional W satisfies
W(f · f ∗) ≥0 for all f ∈M. Here M is fixed as the test-function class required for the
Weil criterion to hold; further characterization of M belongs to the L4 data item. The
equivalence of O-L3b and the Riemann Hypothesis takes the literature content of the
Weil criterion as a fixed premise of this chapter and is not reproved here.
Definition 2.4 (Formal Spectral Consistency O-L3b form). O-L3b form means:
the spectrum of operator A is consistent with {1/ρ}. It is only the defining content of the
original debt and is not the O-L3b of this chapter. A Weil bridge is needed between O-
L3b form and the positivity form O-L3b; the two cannot be mixed in the same argument.
If O-L3b is read as “the continuation zeros of the spectral zeta agree with the zero set”,
then because the construction in this paper satisfies ζH = ζ, this reading automatically
holds, and the equivalence of O-L3b with the Riemann Hypothesis loses content. This
chapter excludes this empty reading.
The fixed premise P of this chapter is as follows. First, the equivalence of the Weil
criterion holds, that is, the Riemann Hypothesis is equivalent to the positivity form
O-L3b. Second, the zero-reference qualification of O-L3a is borne by the spectral-zeta
3


<!-- page 4 -->

construction and the functional-equation route; the Hadamard product appears only as an
output after continuation. Third, the leverage boundary of the original debt is registered
according to Definition 2.1. In premise P, the first item is a literature premise, the second
is a constructive premise borne by Chapter 3, and the third is a registration premise. The
conclusions of this chapter are all stated under premise P; any statement beyond P is
registered only as a gap or an item to be verified.
Figure 1 summarizes the clause structure of the original debt O-L3 and the two re-
registered nodes O-L3a and O-L3b.
Clause structure and re-registration of O-L3
Original debt O-L3
Clause 1: zero-free input
Clause 2: compact operator object type
Clause 3: spectrum equals {1/ρ}
Parallel asset O-
L3a: spectral landing
Open weight O-
L3b: Weil positivity
re-registration
open weight
Registered gap: no zero-input con-
version from {log n} to {1/ρ}
Legend: blue = original debt object; orange = debt clauses;
green = registered nodes; red = registered obstruction.
Figure 1: Structure of the original debt O-L3 and its re-registered components.
2.2
Lemma 2.1: Forward Implication
Lemma 2.1 (Under premise P, O-L3 implies O-L3b). If O-L3 holds, then O-L3b
holds.
The proof is in three steps.
Step one: assume O-L3 holds. By Definition 2.1, there exists a compact operator A,
its definition does not refer to zero data, and σ(A) = {1/ρ}. Step two: by the leverage
boundary, spectral consistency holds and the construction is complete, hence the Riemann
Hypothesis holds. This step uses only the registered content of O-L3 and the leverage
boundary, not the spectral-zeta construction of O-L3a. Step three: by the Weil-criterion
equivalence in premise P, the Riemann Hypothesis is equivalent to the positivity form
O-L3b. Therefore W(f · f ∗) ≥0 for all f ∈M. QED.
Applicable boundary and condition check. First, O-L3b in this lemma must be the
positivity form of Definition 2.3 and cannot be replaced by O-L3b form. If replaced by
O-L3b form, the forward implication degenerates into a definitional check and cannot
bear the Weil bridge; if at the same time O-L3b is said to be the positivity form, a
conceptual slide occurs.
Second, this lemma does not prove the Weil criterion itself;
it only takes the literature equivalence of the Weil criterion as premise P. Third, the
zero-reference clause does not participate in the implication in this lemma, because once
O-L3 holds, whether zero data enter the definition is already guaranteed by the definition
of O-L3; but the zero-reference clause is indispensable in the reverse direction. Fourth,
compactness does not participate in the implication in this lemma; compactness acts only
4


<!-- page 5 -->

in the object-type re-registration. Weakenable condition: if one only cares about “the
spectral-consistency part of O-L3 implies the Riemann Hypothesis”, the zero-reference
clause may be temporarily weakened; non-weakenable condition: the connection between
spectral consistency and the leverage boundary, and the equivalence premise of the Weil
criterion.
Special cases and counterexample boundary. If the spectrum of some operator A is
exactly {1/ρ}, but its definition refers to zero coordinates, then O-L3 does not hold, while
O-L3b form may hold. This shows that “formal spectral consistency” does not imply
“zero-reference construction”, and also shows that the zero-reference clause in Definition
2.1 is independent of the spectral clause. If O-L3b is read as the zero consistency of
ζH = ζ, then because ζH = ζ is an identity, O-L3b automatically holds, and step three
of Lemma 2.1 loses information; Definition 2.3 of this chapter excludes this reading.
2.3
Lemma 2.2:
Reverse Implication Gap and Non-Fidelity
Registration
Lemma 2.2 (Reverse non-fidelity, registered as a coordinate). Under premise P,
the conjunction of O-L3a and O-L3b does not constitute a sufficient condition for O-L3;
from O-L3b one cannot reverse-fill the zero-reference construction clause and the object-
type matching clause of O-L3. This lemma is a registration of a gap in the implication
chain, not an existence-negation theorem saying “a zero-reference construction does not
exist”.
The proof is in four steps.
Step one: assume O-L3a and O-L3b both hold. O-L3a gives Hen = (log n)en, H
is an unbounded self-adjoint operator with spectrum {log n}, and Tr(e−sH) = ζ(s) for
Re s > 1. O-L3b, via premise P, gives the Riemann Hypothesis. Step two: the Riemann
Hypothesis only says that nontrivial zeros lie on the critical line; it does not provide a
compact operator A whose definition does not refer to zero data. To obtain the spectrum
{1/ρ}, the most direct registration is to let A have spectrum {1/ρ}; but such a definition
refers to zero coordinates and violates the zero-reference clause of O-L3. Step three: the
object of O-L3a is H, whose spectrum is {log n}, not {1/ρ}; from the {log n} spectral
diagram to the {1/ρ} spectral diagram, there is in the existing registration no conversion
functor with no zero input. Step four: therefore the conjunction of O-L3a and O-L3b gives
at most “spectral landing asset + positivity criterion holds”, and cannot be registered as
a composition of O-L3. QED.
Applicable boundary and condition check. First, this lemma does not claim “there
exists no conversion functor with no zero input”. It only registers that, in the existing
construction and existing literature coordinates, there is no fidelity lemma for the conver-
sion from H to A; writing “unknown” as “impossible” would exceed the proof boundary.
Second, this lemma does not claim that the Riemann Hypothesis is false or true; it only
says that even if O-L3b holds, the constructive additional clause of O-L3 still needs inde-
pendent evidence. Third, O-L3b may be weakened to the Riemann Hypothesis, because
this lemma only uses the direction “O-L3b via the Weil criterion gives the Riemann Hy-
pothesis”; what cannot be weakened are the zero-reference clause and the object-type
matching clause, which are exactly the source of the reverse gap. Fourth, if in the future
a functor F is registered such that F(H) is compact and σ(F(H)) = {1/ρ}, and the
construction of F does not refer to zero data, then the gap in this lemma is filled, and
5


<!-- page 6 -->

O-L3a and O-L3b can be upgraded to O-L3. This functor is currently unregistered, so
this lemma remains a gap registration.
Special cases and counterexample boundary. Let A have spectrum {1/ρ} and take
zero coordinates as definition input; then O-L3b form holds but O-L3 does not. This is
a boundary example of “formal spectral consistency does not preserve fidelity to zero-
reference construction”. Let H be the diagonal operator of this chapter; then e−sH is
a trace-class compact operator for Re s > 1, but H itself is unbounded self-adjoint, not
compact. This shows that “semigroup compactness” cannot replace “operator compact-
ness”. If the compactness of e−sH is misread as the compactness of H, one would wrongly
think that O-L3a has delivered the compact-operator object of the original debt.
2.4
Lemma 2.3: Object-Type Re-registration and Spectral-Diagram
Conversion Gap
Lemma 2.3 (Object-type re-registration). The object type of the original debt O-
L3 is a compact operator A, whose spectrum {1/ρ} has 0 as accumulation point; the
object type delivered by O-L3a is an unbounded self-adjoint operator H, whose spectrum
{log n} is discrete and unbounded. For Re s > 1, e−sH is trace class and hence compact;
but H itself is not compact. There is no registered zero-input conversion between the
two spectral diagrams.
The proof is in three steps.
Step one: prove the spectrum and unboundedness of H. Hen = (log n)en, where en
is the standard orthonormal basis. Each en is an eigenvector with eigenvalue log n. The
set {log n : n ≥1} is discrete and unbounded, so H is unbounded; H is a real diagonal
operator in the standard basis, so it is self-adjoint.
Step two: prove the trace-class
property of e−sH. For Re s > 1, e−sHen = n−sen. Its trace norm is ∑︁|n−s| = ∑︁n−Re s,
which converges by the p-series test. Therefore e−sH is trace class; trace-class operators
are compact. Step three: register the object-type difference. A according to O-L3 is
compact, and the spectral point sequence {1/ρ} has 0 as the only possible accumulation
point; H is unbounded self-adjoint with spectrum {log n}. All known correspondences
from {log n} to {1/ρ} pass through zero data; a zero-input spectral-diagram conversion
functor is currently unregistered. This gap is registered as the fourth coordinate of the
obstacle map. QED.
Applicable boundary and condition check. First, the trace-class property holds only
for Re s > 1; at Re s = 1, ∑︁n−1 diverges, and trace-class property cannot be extrapo-
lated. Second, e−sH being compact does not imply that H is compact; this is the key
boundary of object-type re-registration. Third, the compact operator A of the original
debt and the spectral diagram of H are different, and cannot be merged on the grounds
that “both are self-adjoint” or “both have discrete spectrum”. Fourth, this lemma does
not prove “there exists no spectral-diagram conversion functor”; it only registers that in
the current literature and current construction there is no zero-input conversion. Weak-
enable condition: the choice between the simplified model and the Bost–Connes version
does not affect object-type registration; non-weakenable conditions: the trace-class pa-
rameter Re s > 1, the unbounded self-adjoint type of H, the compact type of A, and the
spectral-diagram difference.
6


<!-- page 7 -->

2.5
Theorem 2.4: Debt Re-registration Theorem
Theorem 2.4 (Debt re-registration theorem). Under premise P, the following three
items hold.
First, the forward implication holds: O-L3 implies O-L3b. Second, the reverse impli-
cation gap holds: the conjunction of O-L3a and O-L3b does not constitute a sufficient
condition for O-L3; O-L3b does not reverse-fill the zero-reference construction clause and
the object-type matching clause of O-L3. Third, the millennium-grade open weight of
the original debt is registered as O-L3b; O-L3a is registered as a parallel closed spectral
landing asset; the original debt as a whole is not registered as the decomposed sum of
O-L3a and O-L3b, nor as strictly logically equivalent to O-L3b. The accurate registration
formula is: the open weight of O-L3 is equivalent to O-L3b; the constructive additional
clause of O-L3 is not reverse-filled by O-L3b.
Proof.
The first item follows directly from Lemma 2.1.
The second item follows
directly from Lemma 2.2. The third item is in two steps. Step one: if O-L3 as a whole is
identified with O-L3b, then by Lemma 2.2 there is a registered situation in which “O-L3b
holds while the zero-reference construction clause has no evidence”; therefore the overall
equality cannot hold. Step two: the closable part of O-L3 is not a component of the
original debt, but a parallel asset: O-L3a closes spectral-zeta landing and zero-reference
qualification, but its object type and spectral diagram are both different from those of the
original debt; the closure of O-L3a does not constitute a sufficient or necessary advance
of the original debt, and only constitutes the formal-premise landing of the Hilbert–
P´olya program. Therefore the original debt can only be re-registered by “open-weight
localization”, not by “decomposition and summation”. QED.
Applicable boundary and condition check. First, Theorem 2.4 is a registration-logic
conclusion, not a proof or disproof of the Riemann Hypothesis. Second, the statement
“the open weight is equivalent to O-L3b” in Theorem 2.4 depends on the Weil-criterion
equivalence in premise P; if this premise is removed, one can only register “the open
weight lies on the positivity-criterion side”, not equivalence. Third, if in the future a
zero-input spectral-diagram conversion functor F appears such that F(H) is compact
and has spectrum {1/ρ}, then O-L3a and O-L3b can be upgraded to O-L3; the third
item of Theorem 2.4 should be upgraded with the registration of that functor. Currently
this functor is unregistered.
Fourth, if O-L3b is read as formal spectral consistency,
Theorem 2.4 degenerates into an empty equality; Definition 2.3 of this chapter excludes
this reading. Fifth, the zero-reference qualification of O-L3a depends on the functional-
equation route and the spectral-zeta construction; the Hadamard product appears only
as an output after continuation, not as a construction input. This boundary is consistent
with the zero-reference review of Chapter 3.
Special cases and counterexample boundary. If O-L3b is replaced by “the zero con-
sistency of ζH = ζ”, then O-L3b automatically holds, and the open-weight localization
of Theorem 2.4 fails; this is an empty special case that must be excluded. If the com-
pactness of e−sH in O-L3a is misread as compactness of H, then the parallel asset is
misregistered as the compact-operator object of the original debt; this is an object-type
counterexample. If the truth of the Riemann Hypothesis is directly taken as completion
of the zero-reference construction, then the holding of O-L3b is misread as the holding
of O-L3; this is a zero-reference-clause counterexample. If “the currently unregistered
conversion functor” is written as “conversion is impossible”, this exceeds the registration
boundary; this chapter registers only the gap, not a non-existence theorem.
7


<!-- page 8 -->

2.6
Interface with the Obstacle Map
The obstacle map registers four coordinates. First, spectral rigidity: known self-adjoint
constructions produce discrete arithmetic spectra, Laplace spectra, or random-matrix
spectra, but have not produced the critical-line point sequence. Second, the distinction
between statistics and coordinates: random-matrix theory gives statistical readings of
zeros, but statistical consistency does not constitute coordinate consistency. Third, cir-
cularity risk: organizing the spectrum by referring to zero data is circular with respect to
O-L3b. Fourth, spectral-diagram conversion gap: every known correspondence between
the logarithmic spectrum {log n} and the reciprocal spectrum {1/ρ} passes through zero
data; the completed object of O-L3a cannot be directly rewritten as the original debt
object. The fourth coordinate is registered jointly with Lemma 2.3. This coordinate is a
registration that current tools cannot reach, not a mathematical theorem that “no con-
version exists”. If a zero-input conversion functor is registered in the future, the fourth
coordinate should be rewritten accordingly.
2.7
Applicable Conditions, Weakenable and Non-Weakenable
Conditions
The strictly established parts are as follows.
Lemma 2.1 holds under premise P; its
proof uses only the leverage boundary of O-L3 and the literature equivalence of the
Weil criterion. The trace-class property and object-type difference in Lemma 2.3 hold
strictly; their proof uses only the spectral computation of the diagonal operator and p-
series convergence. The first and second items of Theorem 2.4 are direct registration
conclusions from Lemmas 2.1 and 2.2; the third item is a registration-logic conclusion,
not a new analytic theorem.
Literature premises and construction premises are as follows.
The equivalence of
the Weil criterion is a literature premise; the equivalence of O-L3b and the Riemann
Hypothesis is not reproved in this chapter. The zero-reference qualification of O-L3a is
borne by the spectral-zeta construction and the functional-equation route; the Hadamard
product is only an output of continuation. The Bost–Connes version, as an operator-
algebra anchor of the same spectral data, does not change object-type registration. The
fixing of the test-function class M belongs to the L4 data item; when M is unfixed, O-L3b
is only a target form, not a testable proposition.
Items to be verified and potential gaps are as follows. First, the zero-input spectral-
diagram conversion functor is currently unregistered; its existence is unproved, and its
non-existence is also unproved. Second, the positivity of O-L3b itself is an open L4 node;
this chapter only registers its coordinate and does not claim that it holds. Third, the
zero-reference qualification of O-L3a depends on the load-bearing wall of the functional-
equation route; if the convergence argument of the Hadamard product is misread as
requiring zero-set input, the zero-reference qualification will be misjudged; this boundary
is borne by the item-by-item review of Chapter 3. Fourth, if an S4-type growth condition
or an expansion of the test-function class is later incorporated into O-L3b, the equivalence
in Theorem 2.4 must be re-registered according to the new data item.
Weakenable conditions are as follows. In Lemma 2.1, the zero-reference clause may
be temporarily weakened because the forward implication does not use it; compactness
may be temporarily weakened because the forward implication uses only spectral consis-
tency and the leverage boundary; O-L3b may be weakened to the Riemann Hypothesis
8


<!-- page 9 -->

because Lemma 2.2 uses only the direction from O-L3b to the Riemann Hypothesis. Non-
weakenable conditions are as follows. The zero-reference clause is indispensable in the
reverse direction; object-type matching is indispensable in re-registration; the positivity
form of O-L3b cannot be replaced by formal spectral consistency; the trace-class param-
eter Re s > 1 cannot be extrapolated; the type difference between the compact operator
of the original debt and the unbounded self-adjoint H cannot be merged.
2.8
Prudent Assessment and Risk Boundary
The parts certainly established are: O-L3 implies O-L3b under premise P; the conjunc-
tion of O-L3a and O-L3b does not constitute a sufficient condition for O-L3; O-L3a
delivers an unbounded self-adjoint operator rather than a compact operator; e−sH is a
trace-class compact operator for Re s > 1; between the two spectral diagrams there is
currently no registered zero-input conversion. Among the above conclusions, the first
two are registration-logic conclusions, the third and fourth are strict operator-theoretic
conclusions, and the fifth is a gap registration rather than a non-existence theorem.
The parts to be verified are: the existence of a zero-input spectral-diagram conversion
functor; the holding of the O-L3b positivity criterion; the final fixing of the test-function
class M; the complete item-by-item review of the O-L3a zero-reference qualification under
the functional-equation route. These parts are not closed in this chapter and are registered
as subsequent chapters or open L4 nodes.
The main risks are as follows. First, conceptual-slide risk: mixing O-L3b between
“formal spectral consistency” and “Weil positivity” will make the forward implication
and the empty reading appear simultaneously. Second, overall-equality risk: writing “the
open weight is re-registered as O-L3b” as “O-L3 is strictly equivalent to O-L3b” will
conflict with the reverse implication gap. Third, object-type risk: misreading the com-
pactness of e−sH as compactness of H will misregister the parallel asset as the original
debt object. Fourth, circularity risk: taking the truth of the Riemann Hypothesis directly
as completion of the zero-reference construction will make O-L3b reverse-fill O-L3 and
form a circle. Fifth, gap-upgrade risk: writing “the conversion functor is currently unreg-
istered” as “conversion is impossible” will upgrade a registration gap into a non-existence
theorem. Sixth, premise-omission risk: after removing the literature equivalence of the
Weil criterion, “the open weight is equivalent to O-L3b” cannot hold, and one can only
register “the open weight lies on the positivity-criterion side”.
The prudent conclusion of this chapter is: the original debt cannot be registered as
the decomposed sum of “spectral landing plus positivity criterion”; the closable spectral
landing is a parallel asset, and the unclosable open weight lies on the Weil positivity side.
Re-registration is not turning the millennium problem into a proved proposition, but
separating the coordinates of the “construction task” and the “positivity criterion”, so
that the open weight of the original debt obtains a reviewable position. This position does
not move forward because of the closure of O-L3a, nor is the zero-reference construction
clause automatically filled because of the truth value of the Riemann Hypothesis.
9


<!-- page 10 -->

3
Independent Spectral Zeta Construction and Clo-
sure of O-L3a
3.1
Chapter Positioning, Registration Object, and Premise Bound-
ary
This chapter deals with the closure of O-L3a. The registered content of O-L3a is: there
exists an operator H, the definition of H does not refer to zero data, and the spectral
zeta function of H equals the zeta function in the convergence half-plane. O-L3a does
not register “the spectrum of H is the set of reciprocals of nontrivial zeros”, does not
register “H is compact”, and does not register the Riemann Hypothesis. O-L3a is a
spectral landing asset; whether it constitutes a component of the original debt O-L3 is
registered by the debt re-registration theorem. This chapter only bears the construction,
zero-reference qualification, and object-type boundary of O-L3a.
To avoid confusion between “zeros as output” and “zeros as input”, this chapter fixes
the following distinction.
Definition 3.1 (Construction input). Construction input means: the data and
standard facts actually invoked in the chain of defining the operator, proving its self-
adjointness, proving the trace-class property of its exponential semigroup, and computing
its trace identity. If zero coordinates, zero sets, zero counts, or zero distributions enter
this chain as premises, the zero-reference qualification fails.
Definition 3.2 (Output presentation).
Output presentation means: one first
obtains a function or operator by a construction that does not refer to zero data, and
then reads out the zeros of that function or operator. Output presentation may contain
the zero set, but that set is defined by the already constructed function and is not a
construction input.
Definition 3.3 (Exact content of O-L3a). O-L3a means: there exists an operator
H, the definition of H does not refer to zero data, and for Re s > 1, e−sH is trace class
and satisfies Tr(e−sH) = ζ(s). O-L3a does not require H to be compact, does not require
the spectrum of H to equal {1/ρ}, and does not require the continuation zeros of H to
be equivalent to the Riemann Hypothesis.
The premises of this chapter are as follows. First, integer arithmetic and the real
logarithm function are classical analysis facts. Second, p-series convergence and integral
comparison are classical analysis facts.
Third, the Riemann functional equation and
the meromorphic continuation to the whole plane that it gives are classical analysis
facts. Fourth, the Hadamard factorization theorem and Jensen’s formula are classical
entire-function theory facts. These premises contain no zero data; neither the functional-
equation route nor the growth analysis uses zero coordinates as input.
3.2
Strict Construction of the Simplified Model
On the complex Hilbert space ℓ2(N), take the standard orthonormal basis en, n ≥1.
Define the action of operator H on basis vectors by
Hen = (log n)en.
10


<!-- page 11 -->

The domain of H is taken as
D(H) =
{︄
x ∈ℓ2(N) :
∑︂
n
| log n|2|xn|2 < ∞
}︄
.
Step one: self-adjointness. Each en is an eigenvector of H with real eigenvalue log n.
H is a real diagonal operator in the standard orthonormal basis, hence self-adjoint. Its
spectrum is the closure {log n : n ≥1}. Since log n →∞as n →∞, and any finite
interval contains only finitely many log n, the set {log n} is discrete and closed in the real
line. Therefore σ(H) = {log n : n ≥1}. In particular, log 1 = 0, so 0 is an eigenvalue of
H.
Step two: unboundedness.
The eigenvalues log n are unbounded, so H is an un-
bounded self-adjoint operator. H is not compact. Unboundedness does not depend on
zero data; it depends only on the divergence of the integer logarithm sequence.
Step three: exponential semigroup. For Re s > 0, the action of e−sH on basis vectors
is
e−sHen = e−s log nen = n−sen.
For Re s > 1, compute its trace norm:
∥e−sH∥1 =
∑︂
n
|n−s| =
∑︂
n
n−Re s.
By the p-series test, ∑︁n−Re s converges for Re s > 1.
Therefore e−sH is trace class.
A trace-class operator is necessarily compact, so e−sH is compact for Re s > 1. The
compactness here belongs to the exponential semigroup, not to H itself; H remains
unbounded self-adjoint.
Step four: trace identity. For Re s > 1, the trace of a trace-class operator equals the
sum of eigenvalues:
Tr(e−sH) =
∑︂
n
n−s = ζ(s).
The right-hand side is the Dirichlet series representation of the zeta function in the
convergence half-plane Re s > 1. This equality is a definitional identity: the left-hand
side is given by the eigenvalue sum of the diagonal operator, and the right-hand side by
the series definition of the zeta function. Its holding does not depend on the continuation
zeros of the zeta function.
Step five: construction-input review. The inputs invoked by the above chain are:
the standard orthonormal basis of ℓ2(N), integers n, real logarithms log n, the p-series
convergence test, integral comparison, and eigenvalue summation for diagonal operators.
The chain does not invoke zero coordinates, zero sets, zero counts, or zero distributions.
Convergence requires only the p-series test or integral comparison, not the prime number
theorem. Therefore the zero-reference qualification of the simplified model holds.
Applicable boundaries are as follows. First, the trace-class property holds only for
Re s > 1; at Re s = 1, ∑︁n−1 diverges, and trace-class property cannot be extrapolated
to the boundary. Second, e−sH being compact for Re s > 1 does not imply that H is
compact; semigroup compactness and operator compactness are two object types. Third,
Tr(e−sH) = ζ(s) is used only as an absolutely convergent series identity for Re s > 1;
continuation readings at Re s ≤1 do not belong to this step. Fourth, the construction
input does not contain the prime number theorem; writing the prime number theorem into
the construction input would introduce an unnecessary and inaccurate analytic premise.
11


<!-- page 12 -->

3.3
Literature Anchor and Boundary of the Nontrivial Version
The same spectral data have an operator-algebra realization: the Bost–Connes quantum
statistical mechanics system gives the Hamiltonian spectrum {log n} via the Hecke algebra
and a C∗-dynamical system, with partition function ζ(β), and the KMS-state structure
corresponds to class field theory of GL1. This version carries arithmetic symmetry; the
simplified model carries the full content of the spectral zeta.
Both are equally valid
for the closure of O-L3a; choosing the simplified model or the Bost–Connes version is a
presentation choice and does not change the registered content of O-L3a.
The zero-reference review boundary of the Bost–Connes version is as follows.
Its
construction inputs are the Hecke algebra of the arithmetic locally compact group, the
C∗-dynamical system structure, and the KMS-state conditions. The spectrum {log n}
and partition function ζ(β) are construction outputs; the symmetry of the KMS state
corresponds to the arithmetic of the ideal class group and does not refer to zero data.
This version does not change the trace-identity proof of the simplified model, nor does
it introduce the zero set into the construction input. If the arithmetic symmetry of the
Bost–Connes system is misread as “organizing the spectrum requires zero data”, this
exceeds its literature content; its spectrum is given by Hecke-algebra representations,
and zeros are not in the construction input.
3.4
Hierarchical Review of Zero-Reference Qualification
Zero-reference qualification is not a literal requirement that “zeros never appear in the
text”, but that “the construction-input chain does not invoke zero data”. This chapter
divides the review into three layers.
First layer: construction layer.
The construction layer is the series and diagonal
operator for Re s > 1. Inputs are integer arithmetic, logarithms, and p-series convergence.
The output is Tr(e−sH) = ζ(s). This layer contains no zeros.
Second layer: continuation layer. The continuation layer extends ζ(s) from Re s > 1
to a meromorphic function on the whole plane. The load-bearing wall is the Riemann
functional equation. The standard form is
ζ(s) = 2sπs−1 sin
(︂πs
2
)︂
Γ(1 −s)ζ(1 −s).
On the basis of the series representation for Re s > 1, this equation gives the meromorphic
continuation to the whole plane by analytic continuation; s = 1 is the unique pole. The
functional-equation route invokes the Gamma function, sine function, power function, and
the known half-plane representation of ζ(1 −s), and does not invoke zero coordinates,
zero sets, or zero counts. Therefore the zero-reference qualification of the continuation
layer is borne by the functional-equation route, not by the Hadamard product.
Third layer: output presentation layer. After the continuation function is defined, its
zeros can be read out as output. The Hadamard factorization theorem gives the product
representation of the completed zeta function ξ(s). ξ(s) is an entire function of finite
order; its zeros are the nontrivial zeros. Writing the Hadamard product requires the
zero set, but this set is defined by ξ, is the zero set of the continuation function, and
belongs to output presentation, not construction input. Product convergence depends on
an upper bound or asymptotic for zero counts; this counting information is derived from
the growth order via Jensen’s formula and standard growth analysis, and is an output of
12


<!-- page 13 -->

growth analysis, not a construction input. A more precise zero-count asymptotic can be
given by standard explicit formulas, but the zero-reference review only needs the count
upper bound given by the growth order via Jensen’s formula, which is enough to guarantee
paired convergence of the Hadamard product.
Two statements must be strictly distinguished. Statement one: “Writing the Hadamard
product does not pass through any zero set.” This statement does not hold; writing the
product indeed requires the zero set as presentation data.
Statement two: “Writing
the Hadamard product does not take zero data as construction input; the zero set is
the output of the continuation function.” This statement holds. This chapter adopts
statement two. The load-bearing wall is the functional-equation route, which first gives
the continuation function; the Hadamard product is only an output-presentation form of
that continuation function. If the Hadamard product is taken as construction input, the
zero-reference qualification cannot be defended; if it is taken as output presentation, the
zero-reference qualification can be defended.
The boundary of growth order and Jensen’s formula is as follows. The completed zeta
function ξ(s) is an entire function of finite order; from the functional equation and Stirling
estimates for the Gamma function one obtains that its growth order is finite. Jensen’s
formula derives from the growth order a standard upper bound for zero counts of the
form N(R) ≤CR log R. This upper bound is enough to imply convergence of ∑︁
ρ 1/|ρ|2,
thereby guaranteeing paired convergence of the Hadamard product. Here it is not claimed
that Jensen’s formula alone gives the precise asymptotic; the precise asymptotic belongs
to further standard growth analysis. The zero-reference review uses only the fact that “a
count upper bound is derived from the growth order”, not zero locations.
3.5
Theorem Two and Closure of O-L3a
Theorem 3.1 (Closure of O-L3a). There exists an unbounded self-adjoint operator
H on ℓ2(N), the definition of H does not refer to zero data, and for Re s > 1, e−sH is
trace class and satisfies Tr(e−sH) = ζ(s). Therefore O-L3a holds.
Proof. Take Hen = (log n)en. Self-adjointness and unboundedness are given by Steps
one and two of 3.2. For Re s > 1, e−sHen = n−sen, and the trace norm is ∑︁n−Re s,
which converges by the p-series test, so e−sH is trace class. The trace equals the sum of
eigenvalues, so Tr(e−sH) = ∑︁n−s = ζ(s). The construction-input review is given by Step
five of 3.2; the zero-reference review of the continuation layer and output presentation
layer is given by 3.4. QED.
Applicable boundary and condition check. First, Theorem 3.1 closes only O-L3a, not
O-L3b, and not the original debt O-L3. Second, the trace identity of Theorem 3.1 is used
only for Re s > 1; continuation readings do not belong to the trace identity of Theorem
3.1. Third, Theorem 3.1 does not claim that the spectrum of H is {1/ρ}; the spectrum
of H is {log n}. Fourth, Theorem 3.1 does not claim that H is compact; only e−sH is
trace-class compact for Re s > 1. Fifth, the zero-reference qualification of Theorem 3.1
depends on the functional-equation route bearing the continuation layer; if the Hadamard
product is taken as construction input, the zero-reference qualification is misread. Sixth,
the Bost–Connes version may serve as a literature anchor for the same spectral data, but
does not enter the proof chain of Theorem 3.1.
13


<!-- page 14 -->

3.6
Object-Type Re-registration
The object type of the original debt O-L3 is a compact operator A, whose spectrum is
{1/ρ}, with 0 as the only possible accumulation point. The object type delivered by the
construction of this chapter is an unbounded self-adjoint operator H, whose spectrum is
{log n}, discrete and unbounded. For Re s > 1, e−sH is trace class and hence compact; but
H itself is not compact. Semigroup compactness cannot replace operator compactness.
Object-type re-registration is as follows. First, O-L3a delivers an unbounded self-
adjoint operator and its trace-class exponential semigroup, not the compact-operator
object of the original debt. Second, the compact-operator object type of the original
debt is not delivered by O-L3a; O-L3a closes the spectral landing asset and zero-reference
qualification. Third, all known correspondences from the {log n} spectral diagram to the
{1/ρ} spectral diagram pass through zero data; a zero-input spectral-diagram conversion
functor is currently unregistered. This gap is registered as the spectral-diagram conversion
gap of the obstacle map. Fourth, if in the future a zero-input conversion functor F is
registered such that F(H) is compact and has spectrum {1/ρ}, then O-L3a and O-L3b
can be upgraded to the original debt; currently this functor is unregistered.
Applicable boundary. First, the trace-class parameter Re s > 1 cannot be extrap-
olated; at Re s = 1 the trace norm diverges. Second, the unbounded self-adjoint type
of H cannot be weakened to a compact type; if the compactness of e−sH is misread as
compactness of H, the object-type registration is wrong. Third, the choice between the
simplified model and the Bost–Connes version does not affect object-type registration;
both deliver spectral data with spectrum {log n}. Fourth, the spectral-diagram conver-
sion gap is a registration gap, not a mathematical theorem that “conversion does not
exist”; this chapter does not claim non-existence.
3.7
Interface with O-L3b and the Obstacle Map
O-L3a does not touch O-L3b. O-L3b is the Weil-functional positivity form: for the fixed
test-function class, W(f · f ∗) ≥0. The trace identity Tr(e−sH) = ζ(s) of O-L3a does
not provide positivity of W, nor does it provide the fixing of the test-function class. The
closure of O-L3a does not constitute a sufficient or necessary advance of the original debt,
but it constitutes the formal-premise landing of the Hilbert–P´olya program: it gives a
spectral-zeta realization that does not refer to zero data, so that “spectral landing” and
“positivity criterion” are separated in coordinates.
The obstacle map registers four coordinates.
First, spectral rigidity: known self-
adjoint constructions produce discrete arithmetic spectra, Laplace spectra, or random-
matrix spectra, but have not produced the critical-line point sequence.
Second, the
distinction between statistics and coordinates: random-matrix theory gives statistical
readings of zeros, but statistical consistency does not constitute coordinate consistency.
Third, circularity risk: organizing the spectrum by referring to zero data is circular
with respect to O-L3b. Fourth, spectral-diagram conversion gap: every known corre-
spondence between the logarithmic spectrum {log n} and the reciprocal spectrum {1/ρ}
passes through zero data; the completed object of O-L3a cannot be directly rewritten
as the original debt object. The fourth coordinate is registered jointly with object-type
re-registration. This coordinate is a registration that current tools cannot reach, not a
mathematical theorem that “no conversion exists”.
Circularity avoidance is as follows.
First, do not take the truth of the Riemann
14


<!-- page 15 -->

Hypothesis as completion of the zero-reference construction; the holding of O-L3b does
not automatically fill the zero-reference construction clause of O-L3. Second, do not take
the zero consistency of ζH = ζ as O-L3b; O-L3b must be fixed as the Weil positivity form.
Third, do not take the closure of O-L3a as an advance of O-L3b; O-L3a is a parallel asset.
Fourth, do not take the spectral organization of the Bost–Connes system as zero input; its
spectrum is given by Hecke-algebra representations, and zeros are not in the construction
input.
3.8
Reviewable Computation Flow and Boundary
This section gives key algorithm descriptions; they do not depend on external data sources
and do not upgrade finite-window readings into proofs.
Algorithm A (finite-window review of trace-class property and trace iden-
tity).
Input integers N ≥2 and real s > 1.
Step one: compute the partial sum
SN(s) = ∑︁N
n=1 n−s. Step two: compute the tail upper bound UN(s) =
∫︁∞
N x−s dx =
N 1−s/(s −1). Step three: check |ζ(s) −SN(s)| < UN(s). For s = 2, UN(2) = 1/N;
for s = 4, UN(4) = 1/(3N 3). This algorithm reviews the consistency of the diagonal-
operator trace truncation with zeta-series convergence. Boundary: finite N only verifies
implementation consistency; the proof of trace-class property and trace identity is borne
by the p-series test and diagonal eigenvalue summation.
Algorithm B (zero-reference input review).
Input the symbol table of the
construction chain. Step one: list all invoked standard facts and data. Step two: mark
zero coordinates, zero sets, zero counts, and zero distributions as forbidden inputs. Step
three: check whether the functional-equation route invokes only the Gamma function,
sine function, power function, and the half-plane representation of ζ(1 −s). Step four:
check whether the Hadamard product appears only in the output-presentation layer, and
whether its zero set is defined by the continuation function. Step five: if zero data are
found entering the construction layer, the zero-reference qualification fails. This algorithm
is a review procedure and does not produce mathematical theorems.
Algorithm C (object-type check). Input operator H and semigroup e−sH. Step
one: check whether the spectrum of H is {log n} and unbounded. Step two: check whether
the trace norm of e−sH for Re s > 1 is ∑︁n−Re s. Step three: check whether semigroup
compactness has been miswritten as compactness of H. Step four: check whether the
spectral-diagram conversion has registered a zero-input functor.
This algorithm only
registers object type and does not prove that conversion exists or does not exist.
The common boundary of the above algorithms is: finite windows and review proce-
dures do not bear proofs; proofs are borne by the derivations of 3.2 to 3.6. The algorithms
do not involve zero locations, do not involve the Riemann Hypothesis, and do not upgrade
O-L3a to O-L3b.
3.9
Prudent Assessment and Risk Boundary
The parts certainly established are as follows. First, Hen = (log n)en is an unbounded
self-adjoint operator on ℓ2(N), with spectrum {log n}. Second, for Re s > 1, e−sH is trace
class, and Tr(e−sH) = ζ(s). Third, the construction input of the simplified model does
not contain zero data; convergence requires only the p-series test and integral compar-
ison, not the prime number theorem. Fourth, the functional-equation route can bear
15


<!-- page 16 -->

the zero-reference qualification of the whole-plane continuation; writing the Hadamard
product requires the zero set, but that set is the output of the continuation function,
not construction input. Fifth, O-L3a delivers an unbounded self-adjoint operator and
its trace-class semigroup, not the compact-operator object of the original debt. Sixth,
O-L3a does not touch O-L3b and does not close the original debt O-L3.
The parts to be verified or dependent on premises are as follows. First, the func-
tional equation and whole-plane continuation are cited as standard analysis facts; if
complete self-containedness is required, an independent proof page of the functional
equation is needed. Second, the growth order via Jensen’s formula gives a zero-count
upper bound, thereby guaranteeing Hadamard product convergence; this standard entire-
function-theory chain is not reproved in this chapter. Third, the Bost–Connes version
serves as a literature anchor; its arithmetic symmetry does not enter the proof chain of
this chapter; if its KMS-state structure is cited, it must be reviewed separately according
to literature coordinates. Fourth, the zero-input spectral-diagram conversion functor is
currently unregistered; its existence is unproved, and its non-existence is also unproved.
Fifth, the positivity of O-L3b itself is an open node; this chapter only registers the inter-
face and does not claim that it holds.
The main risks are as follows.
First, Hadamard-product misuse risk: misreading
“writing the product requires the zero set” as “the construction input contains zero
data” will wrongly deny the zero-reference qualification; conversely, taking the Hadamard
product as the load-bearing wall of the construction will misread output presentation as
input.
Second, object-type misreading risk: misreading the compactness of e−sH as
compactness of H will misregister the parallel asset as the original debt object. Third,
boundary-extrapolation risk: extrapolating trace-class property from Re s > 1 to Re s = 1
will produce a divergent trace norm. Fourth, circularity risk: taking the holding of O-
L3b as the zero-reference qualification of O-L3a, or taking the truth of the Riemann
Hypothesis as completion of the zero-reference construction, will form a circle. Fifth, gap-
upgrade risk: writing “the conversion functor is currently unregistered” as “conversion is
impossible” will upgrade a registration gap into a non-existence theorem. Sixth, premise-
omission risk: if the load-bearing wall of the functional-equation route is removed, the
Hadamard product cannot alone bear the zero-reference qualification; if object-type re-
registration is removed, O-L3a will be misread as the compact-operator delivery of the
original debt.
The prudent conclusion of this chapter is: O-L3a can be closed under strict registra-
tion; the closed content is spectral-zeta landing and zero-reference qualification, not the
original debt as a whole, and not the Weil positivity criterion. Zeros are the output of the
continuation function, not construction input; this distinction is borne by the functional-
equation route, and the Hadamard product is only output presentation. The object-type
difference must be preserved: H is unbounded self-adjoint, e−sH is trace-class compact
for Re s > 1, and the compact-operator object of the original debt is not delivered. The
closure of O-L3a provides the formal-premise landing for the Hilbert–P´olya program, but
does not move forward the millennium-grade open weight of the original debt; that weight
still lies on the O-L3b side.
16


<!-- page 17 -->

4
Theorem Three and the Obstacle Map
4.1
Registration Object, Premises, and Symbol Boundary
This chapter deals with the bridge form of O-L3b and the obstacle map. O-L3b is the
positivity criterion where the millennium-grade open weight of the original debt O-L3 lies;
O-L3a is a parallel closed spectral landing asset. The closure of O-L3a does not advance
O-L3b, nor does it fill the zero-reference construction clause and object-type matching
clause of O-L3. This chapter does not prove the Riemann Hypothesis, does not prove the
Weil criterion itself, and only fixes the exact form of O-L3b, gives the boundary of the
operator-translation step, and registers the four coordinates of the obstacle map.
The fixed premise P is as follows. First, the equivalence of the Weil criterion holds:
the Riemann Hypothesis is equivalent to the Weil positivity proposition on an appropriate
test-function class. Second, the Guinand–Weil explicit formula holds as a literature input;
this chapter does not rederive it. Third, the unbounded self-adjoint operator Hen =
(log n)en constructed in Chapter 3 and its trace identity Tr(e−sH) = ζ(s) for Re s > 1
hold; this construction does not refer to zero data. Fourth, the final fixing of the test-
function class M belongs to the L4 data item; when M is unfixed, O-L3b is only a target
form, not an already testable proposition.
Two objects must be distinguished. O-L3b form means “the spectrum of some oper-
ator is consistent with {1/ρ}”; it is only the defining content of the original debt. O-L3b
means the Weil positivity form. If O-L3b is read as “the continuation zeros of the spectral
zeta agree with the zero set”, then because ζH = ζ is a definitional identity, this reading
automatically holds, and the equivalence of O-L3b with the Riemann Hypothesis loses
content. This chapter fixes O-L3b as the Weil positivity form and does not adopt the
empty reading. An explicit-formula bridge is needed between O-L3b form and O-L3b;
the two cannot be mixed in the same argument.
4.2
Exact Form of the Weil Functional and the Positivity Cri-
terion
Take an even test-function class M. The choice of M must satisfy three conditions: first,
the prime side, the archimedean side, and the zero side converge separately; second, the
Guinand–Weil explicit formula holds on M; third, if f ∈M, then f ∗f ∗∈M, where f ∗is
the conjugate reflection. The concrete characterization of M belongs to the L4 data item;
this chapter only registers the convergence and closure conditions that M must satisfy.
For f ∈M, let P(f) be the prime-side contribution, A(f) the archimedean-side
contribution, and Z(f) the zero-side contribution. The Guinand–Weil explicit formula
gives
P(f) + A(f) = Z(f) + C(f),
where C(f) is the constant term and normalization term, which may be merged into the
registration of A(f). To avoid writing the explicit formula as an identically zero difference,
this chapter does not define W as P + A −Z. If so defined, the explicit formula would
make W identically zero and the positivity criterion empty. This chapter fixes the Weil
functional W as the quadratic-form side of the explicit formula: W(f) := P(f) + A(f),
17


<!-- page 18 -->

and registers W(f) = Z(f) + C(f) under the explicit formula. The exact content of
O-L3b is: for all f ∈M, W(f ∗f ∗) ≥0.
It must be explained that this is not a verbal substitution. If the Riemann Hypothesis
holds, nontrivial zeros lie on the critical line, and the zero side for f ∗f ∗can be written
as a nonnegative quadratic form; conversely, if W(f ∗f ∗) ≥0 for all f ∈M, then zeros
cannot leave the critical line, otherwise one can construct f making the quadratic form
negative. This equivalence is the literature content of the Weil criterion, used as premise
P in this chapter and not reproved. If M is too large, positivity is hard to prove; if M
is too small, positivity is no longer equivalent to the Riemann Hypothesis; fixing M is
within L4 work and is not closed in this chapter.
Applicable boundaries are as follows. First, W(f ∗f ∗) ≥0 is the exact form of O-L3b,
not O-L3b form. Second, the explicit formula enters the translation step as input; “W
equals the zero side” cannot be taken as an automatic fact. Third, constant terms and
normalization terms must be registered item by item; a sign error will make the positivity
proposition formally true but substantively fail. Fourth, the zero side Z(f) is the output
side and target distribution of the explicit formula, not a construction input of O-L3a;
the construction of H in Chapter 3 does not invoke Z(f). Fifth, when M is unfixed,
O-L3b is registered only as a target form, not as an already testable proposition.
Registration lock: the three conditions on M (separate convergence of the three items,
holding of the explicit formula, closure under f ∗f ∗) are mutually locked in the status
lines of condition three of this chapter, Appendix D.5, and governance discipline three of
Appendix E.1; any rewriting in one place must be synchronized in all three places and
must not be upgraded or downgraded in a single place. This cross-lock is registered again
in the registration lock table (Lock Four) of Chapter 8.
4.3
Operator Translation Step and Weighted Trace Functional
The spectrum of H constructed in Chapter 3 is {log n}.
If one directly takes τf :=
Tr(f(H)), then
τf =
∑︂
n
f(log n),
which is an unweighted sum on the integer side and literally does not equal the prime side
of the explicit formula. The prime side of the explicit formula carries the von Mangoldt
weight and square-root normalization. Therefore “τf equals W after continuation” cannot
be taken as an automatic fact; it requires the whole explicit-formula machine to enter the
translation step.
Fix the arithmetic multiplier MΛ as an operator diagonal with H, with diagonal entries
Λ(n)/√n, where Λ(n) is the von Mangoldt function. For f ∈M, define the weighted
trace functional
τ Λ
f := Tr(MΛf(H)).
When MΛf(H) is trace class and the sum is absolutely convergent, τ Λ
f = ∑︁
n Λ(n)/√n f(log n).
If f is even, then f(log n) = f(−log n), and the symmetric sum on the prime side of the
explicit formula, ∑︁
n Λ(n)/√n [f(log n)+f(−log n)], equals 2τ Λ
f . The normalization fac-
tor 2 enters the translation step and does not enter the positivity content of O-L3b. If M
contains non-even functions, then Mellin duality and symmetrization must be registered
separately; this chapter fixes the even class to keep the notation consistent.
The translation step is registered in three layers.
18


<!-- page 19 -->

First layer: arithmetic side. The diagonal entries Λ(n)/√n of MΛ are given by integer
arithmetic and prime factorization, and contain no zero data. The spectrum log n of H
is given by integer logarithms and contains no zero data. Therefore the construction side
of τ Λ
f does not refer to zero data.
Second layer: explicit-formula side. The Guinand–Weil explicit formula connects the
prime side P(f) and the archimedean side A(f) with the zero side Z(f). Under even
f and fixed normalization, P(f) = 2τ Λ
f . The archimedean side A(f) is contributed by
the logarithmic derivative of the Gamma factor and enters as an output term of the
explicit formula after contour shift. The zero side Z(f) enters as the output side of the
explicit formula.
The explicit formula itself enters the translation step as input; one
cannot take “τ Λ
f equals W” as an automatic fact, but must register it as the content of
the explicit-formula theorem.
Third layer: positivity side. O-L3b requires W(f ∗f ∗) ≥0. The translation step
rewrites this requirement as:
on the fixed M, the symmetrized combination of the
weighted trace functional τ Λ
f∗f∗and the archimedean side A(f ∗f ∗) satisfies nonnega-
tivity. Here only the rewritten form is registered, not the holding of positivity. The
positivity proof remains an open L4 node.
Normalization convention table (registered item by item; lock positions see Lock Two
of Chapter 8):
Convention
Item
Registered Content
Test-function symmetry
M is taken to be the even class: f(−x) = f(x); Mellin duality and symmetrization for non-even functions
must be registered separately and do not belong to the locked scope of this chapter.
Prime-side factor
The symmetric sum on the prime side of the explicit formula ∑︁
n Λ(n)/√n [f(log n) + f(−log n)] = 2τΛ
f ;
the factor 2 is fixed to enter the translation step and does not enter the positivity content of O-L3b.
Constant-term treatment
The constant term and normalization term C(f) are merged as a whole into the registration of A(f);
W := P + A, and the difference functional P + A −Z is not used.
Fourier convention
The Fourier transform is taken as ˆ︁
f(y) =
∫︁
f(x)e−ixy dx, with inversion containing 1/(2π); this
convention is consistent with D6 registered in Section 7.2.5 of Volume L1 and must not drift in
cross-volume citations.
Review condition
Before M is fixed, the items of this table are reviewed item by item as M is fixed; before the review is
complete, this table is a registration convention rather than a verified fact.
Table 1: Normalization convention table.
Therefore, the operator-theoretic form of O-L3b is a well-defined problem: given M
and normalization, τ Λ
f , A(f), and Z(f) are all defined, and the proposition “W(f ∗f ∗) ≥0
for all f ∈M” has a truth value; the construction problem has been converted into a
positivity-proof problem. Here it is registered only as a well-defined problem, not as a
standard-form problem. The explicit-formula machine enters the translation step as a
whole, and alignment of the test-function class M is a premise for the Weil criterion to
hold; without fixing M, the positivity proposition has no determinate truth value.
Applicable boundaries are as follows. First, MΛ is an unbounded multiplier; the trace-
class property of τ Λ
f requires decay or support conditions on f, and cannot be claimed for
all f; this condition is given item by item as M is fixed and belongs to L4 handover content
(see Appendix D.4 and Lock Five of Chapter 8). Second, τ Λ
f only gives an operatorization
of the prime side and does not automatically give the archimedean side and zero side;
the latter two enter via the explicit formula as input. Third, the normalization factor 2
and the constant term have been registered item by item according to the normalization
convention table; different normalizations change the expression of W but do not change
the equivalence of the positivity criterion, provided they are consistent item by item.
Fourth, if the zero side Z(f) is taken as a construction input of τ Λ
f , circularity arises;
this chapter fixes Z(f) as the output side of the explicit formula. Fifth, if τ Λ
f is directly
19


<!-- page 20 -->

identified with W, the explicit formula and test-function-class alignment are skipped,
which is overcommitment.
4.4
Theorem Three: Bridge Form of O-L3b
Theorem 4.1 (Bridge form of O-L3b). Under premise P, O-L3b is equivalent to the
Riemann Hypothesis; its testable form is: there exists a test-function class M such that
for all f ∈M, W(f ∗f ∗) ≥0, where W(f) = P(f) + A(f), and P(f) in the even class
with fixed normalization is given by the weighted trace functional τ Λ
f = Tr(MΛf(H))
according to the normalization convention table as the prime side, A(f) is given by the
archimedean side of the explicit formula, and Z(f) enters as the output side of the zero
side of the explicit formula.
Proof. The equivalence belongs to the literature content of the Weil criterion and is
borne by premise P; this chapter does not reprove it. The testable form is registered in
three steps. Step one: by 4.3 and the normalization convention table, τ Λ
f in the even
class with fixed normalization gives the prime side P(f) = 2τ Λ
f ; this step uses only the
diagonal entries of MΛ and the spectral computation of f(H), and does not refer to zero
data. Step two: the Guinand–Weil explicit formula connects P(f), A(f), and Z(f); the
explicit formula enters as input, and the archimedean side and zero side are registered
as output sides. Step three: the positivity proposition W(f ∗f ∗) ≥0 of O-L3b becomes
a well-defined proposition under this translation; its truth value does not automatically
hold because of the translation, and the positivity proof remains an open node. QED.
Applicable boundary and condition check. First, Theorem 4.1 does not prove the
Riemann Hypothesis; it only registers the bridge form of O-L3b. Second, Theorem 4.1
does not claim that τ Λ
f automatically equals W; τ Λ
f only bears the operatorization of
the prime side, while W also contains the archimedean side and the constant term of
the explicit formula. Third, Theorem 4.1 does not claim that M is fixed; fixing M is
an L4 data item. Fourth, Theorem 4.1 does not claim that O-L3a advances O-L3b; O-
L3a is a parallel asset. Fifth, if O-L3b is read as O-L3b form, Theorem 4.1 degenerates
into a definitional check and cannot bear the Weil bridge; this chapter fixes O-L3b as
W(f ∗f ∗) ≥0. Sixth, if the zero side of the explicit formula is taken as construction
input, circularity arises; this chapter fixes the zero side as output side.
Special cases and counterexample boundary. If M is taken empty or contains only
the zero function, the positivity proposition holds vacuously but is not equivalent to the
Riemann Hypothesis; this is a counterexample of M too small. If M is taken so large
that the three items do not converge, W is undefined; this is a counterexample of M too
large. If W is defined as P + A −Z, the explicit formula makes W identically zero and
positivity automatically holds; this is a counterexample of emptiness of the difference
functional. If τf = Tr(f(H)) is directly taken as the prime side, the weight Λ(n)/√n
and the symmetric sum are missing, and the explicit formula does not hold; this is a
counterexample of the unweighted trace. If trace-class property of MΛf(H) is claimed
for all f, the decay condition on f is ignored; this is a counterexample of the unbounded
multiplier.
20


<!-- page 21 -->

4.5
Four Coordinates of the Obstacle Map
The obstacle map registers four coordinates. All four coordinates are coordinates cur-
rently unreachable by existing tools or with unregistered conversions, not mathematical
theorems of “non-existence”.
First, spectral rigidity. Known self-adjoint constructions produce discrete arithmetic
spectra, Laplace spectra, or random-matrix spectra, but have not produced a point se-
quence on the critical line. Spectral rigidity shows that directly constructing a self-adjoint
operator whose spectrum is exactly {1/ρ} has no channel in currently known construc-
tions.
Second, the distinction between statistics and coordinates. Random-matrix theory
gives statistical readings of zeros, such as GUE-type distributions; but statistical con-
sistency does not constitute coordinate consistency. Statistical readings cannot serve as
spectral consistency, nor can they replace the coordinate positivity criterion of O-L3b.
Third, circularity risk. Organizing the spectrum by referring to zero data is circular
with respect to O-L3b.
If the operator spectrum is defined by zero coordinates and
then zeros are read back, this is merely a restatement of an identity; this route does not
constitute an independent construction, nor a positivity proof of O-L3b.
Fourth, spectral-diagram conversion gap. The spectral diagram delivered by the con-
struction of Chapter 3 is the logarithmic spectrum {log n}; the spectral diagram required
by the original debt object is the reciprocal spectrum {ιρ : ιρ = 1/ρ}. Every known
correspondence between the two spectral diagrams passes through zero data; the com-
pleted object of O-L3a cannot be directly rewritten as the original debt object. This
gap is registered jointly with object-type re-registration: H is an unbounded self-adjoint
operator, e−sH is a trace-class compact operator for Re s > 1, but H itself is not compact;
the compact-operator object type of the original debt is not delivered by O-L3a. The
spectral-diagram conversion gap is the geometric form between O-L3a and O-L3, and is
also one direct reason why O-L3a does not advance O-L3b.
The relations among the four coordinates are as follows. Spectral rigidity excludes
known direct constructions; the statistics-coordinate distinction excludes statistical sub-
stitution; circularity risk excludes organizing the spectrum by zero input; the spectral-
diagram conversion gap excludes directly rewriting the completed object of O-L3a as the
original debt object. Together the four coordinates judge the direct route as currently
unreachable by existing tools, so O-L3b can only take the explicit-formula bridge. This
judgment is a registration judgment, not a non-existence theorem. If in the future a zero-
input spectral-diagram conversion functor F is registered such that F(H) is compact and
has spectrum {ιρ}, the fourth coordinate should be rewritten accordingly; currently this
functor is unregistered.
Figure 2 visualizes the four coordinates of the obstacle map and the way they jointly
block the direct construction route.
21


<!-- page 22 -->

Obstacle map for the direct construction route
Goal: zero-free compact op-
erator with spectrum {1/ρ}
Spectral rigidity
Statistics vs. coordinates
Circularity risk
Spectral-diagram conversion gap
Fallback: explicit-
formula bridge to O-L3b
Legend: blue = target object; yellow = registered obstruc-
tion coordinate; dashed arrow = forced route under current tools.
Figure 2: Obstacle map: four coordinates that jointly block the direct construction route.
4.6
Condition Boundary, Weakenable and Non-Weakenable Con-
ditions
The strictly established parts are as follows. First, the exact form of O-L3b is W(f ∗f ∗) ≥
0, where W is the quadratic-form side of the explicit formula, not the difference functional
P + A −Z.
Second, τ Λ
f
= Tr(MΛf(H)) in the even class with fixed normalization
gives the operatorization of the prime side; this definition uses only integer arithmetic
and the spectrum of H, and does not refer to zero data.
Third, the Guinand–Weil
explicit formula enters as input connecting the prime side, archimedean side, and zero
side; the zero side is the output side. Fourth, the four coordinates of the obstacle map are
registration conclusions; the spectral-diagram conversion gap is consistent with object-
type re-registration.
Fifth, O-L3a does not advance O-L3b; O-L3b remains an open
node.
Dependent premises and items to be verified are as follows. First, the equivalence of
the Weil criterion is a literature premise; this chapter does not reprove it. Second, the
explicit formula is a literature input; this chapter does not rederive it. Third, fixing M is
an L4 data item; when M is unfixed, O-L3b is only a target form. Fourth, the trace-class
property of τ Λ
f requires decay or support conditions on f; it cannot be claimed for all
f, and this condition is handed over as M is fixed. Fifth, positivity W(f ∗f ∗) ≥0 is
unproved; this chapter only registers its well-defined form. Sixth, the zero-input spectral-
diagram conversion functor is unregistered; its existence is unproved, and its non-existence
is also unproved.
Weakenable conditions are as follows. The constant term and normalization of W
are merged into the registration of A(f) according to the normalization convention table;
M may be taken as the even Schwartz class or the even compactly supported smooth
class, as long as the three items converge, the explicit formula holds, and f ∗f ∗is closed;
when the normalization factor of τ Λ
f is adjusted with the Fourier convention of M, the
normalization convention table is synchronized item by item. Non-weakenable conditions
are as follows. O-L3b must be fixed as W(f ∗f ∗) ≥0 and cannot be replaced by O-
L3b form; the explicit formula must enter the translation step as input, and τ Λ
f cannot
22


<!-- page 23 -->

be automatically identified with W; M must make f ∗f ∗closed and the three items
convergent; the zero side must be the output side and cannot be a construction input of
O-L3a; the weight and symmetric sum of MΛ cannot be omitted; the spectral-diagram
conversion gap cannot be upgraded into a non-existence theorem.
4.7
Prudent Assessment and Risk Boundary
The parts certainly established are: the exact form of O-L3b is Weil positivity; the
equivalence of O-L3b and the Riemann Hypothesis is borne by literature premises; the
weighted trace functional τ Λ
f gives the operatorization of the prime side; the explicit
formula enters the translation step as input; among the four coordinates of the obstacle
map, the spectral-diagram conversion gap is consistent with object-type re-registration;
O-L3a does not advance O-L3b. Among the above conclusions, the exact form of O-
L3b and the definition of τ Λ
f are definitional registrations; equivalence and the explicit
formula are literature premises; the four coordinates of the obstacle map are registration
judgments.
The parts to be verified are: the final fixing of M; the trace-class property of τ Λ
f on
M; the positivity proof W(f ∗f ∗) ≥0; the existence of a zero-input spectral-diagram
conversion functor; item-by-item convergence and constant-term alignment of the explicit
formula on the chosen M. These parts are not closed in this chapter and are registered
as open L4 nodes or subsequent work.
The main risks are as follows.
First, empty-reading risk:
reading O-L3b as O-
L3b form will make the positivity criterion automatically hold and lose equivalence. Sec-
ond, difference-functional risk: defining W as P + A −Z will make the explicit formula
force W to be identically zero and empty the positivity criterion. Third, unweighted-trace
risk: directly taking Tr(f(H)) as the prime side omits the von Mangoldt weight and sym-
metric sum, so the explicit formula does not hold. Fourth, circularity risk: taking the
zero side as construction input of τ Λ
f or H will turn the bridge of O-L3b into a restate-
ment of an identity. Fifth, overcommitment risk: writing “a well-defined problem” as “a
standard-form problem” will conceal the whole entry of the explicit-formula machine and
test-function-class alignment. Sixth, gap-upgrade risk: writing “the conversion functor
is currently unregistered” as “conversion is impossible” will upgrade a registration gap
into a non-existence theorem. Seventh, premise-omission risk: after removing the fixing
of M, W(f ∗f ∗) ≥0 has no determinate truth value; after removing the explicit-formula
input, τ Λ
f cannot connect to the zero side.
The prudent conclusion of this chapter is: the bridge form of O-L3b can be precisely
registered under premise P as the Weil positivity proposition; the operator translation
step uses the weighted trace functional τ Λ
f to bear the prime side, and uses the explicit
formula as a whole as input to connect the archimedean side and the zero side; the zero
side is the output side, not a construction input of O-L3a. This translation converts the
construction problem into a well-defined positivity-proof problem, but does not register
positivity as already holding, nor O-L3b as already closed. The four coordinates of the
obstacle map jointly register the current unreachability of the direct construction route;
the spectral-diagram conversion gap is the geometric form between O-L3a and O-L3,
consistent with object-type re-registration. O-L3b remains where the millennium-grade
open weight of the original debt lies; the closure of O-L3a does not change the position
of this weight.
23


<!-- page 24 -->

5
Debt Fidelity Supplementary Proof and Re-registration
5.1
Registration Framework, Premises, and Object Distinction
This chapter bears the item-by-item supplementary proof and re-registration of O-L3 debt
fidelity. Chapter 2 has given the registration conclusion of the debt re-registration the-
orem; this chapter expands its proof details, applicable boundaries, and counterexample
checks, so that “re-registration” is not a verbal substitution but a reviewable registration-
logic conclusion. Chapter 3 gives the spectral landing construction of O-L3a; Chapter 4
gives the Weil positivity form of O-L3b and the obstacle map. This chapter only deals
with the fidelity relations among the three, does not reprove the Riemann Hypothesis,
does not prove the Weil criterion itself, and does not upgrade the closure of O-L3a to an
advance of O-L3b.
The fixed premise P of this chapter is as follows. First, the equivalence of the Weil
criterion holds: the Riemann Hypothesis is equivalent to the Weil positivity proposition
on an appropriate test-function class. Second, the Guinand–Weil explicit formula holds
as a literature input. Third, the unbounded self-adjoint operator Hen = (log n)en con-
structed in Chapter 3 satisfies: for Re s > 1, e−sH is trace class and Tr(e−sH) = ζ(s); this
construction does not refer to zero data. Fourth, the final fixing of the test-function class
M belongs to the L4 data item; when M is unfixed, O-L3b is only a target form, not an
already testable proposition.
Four objects must be fixed to avoid conceptual slides.
Definition 5.1 (Original debt O-L3). O-L3 means: there exists a compact opera-
tor A, the definition of A does not refer to zero data, and σ(A) = {1/ρ : ρ is a nontrivial zero}.
O-L3 contains three clauses: the zero-reference construction clause, the compact-operator
object-type clause, and the spectral-consistency clause that the spectrum is {1/ρ}.
Definition 5.2 (Spectral landing asset O-L3a). O-L3a means: there exists an
operator H that does not refer to zero data, such that its spectral zeta function equals
the zeta function in the convergence half-plane. The realization registered in Chapter
3 is Hen = (log n)en, and for Re s > 1, Tr(e−sH) = ζ(s). O-L3a does not register the
compact-operator object type, nor the spectrum {1/ρ}.
Definition 5.3 (Positivity form O-L3b). O-L3b means: for the test-function class
M fixed in Chapter 4, the Weil functional W satisfies W(f ∗f ∗) ≥0 for all f ∈M. The
equivalence of O-L3b and the Riemann Hypothesis is borne by premise P.
Definition 5.4 (Formal spectral consistency O-L3b form). O-L3b form means:
the spectrum of some operator is consistent with {1/ρ}. It is only the defining content
of O-L3 and is not the O-L3b of this chapter. If O-L3b is read as “the continuation
zeros of the spectral zeta agree with the zero set”, then because ζH = ζ is a definitional
identity, this reading automatically holds and the equivalence of O-L3b with the Riemann
Hypothesis loses content. This chapter excludes this empty reading.
The registration goal of this chapter is: under premise P, prove that O-L3 implies
O-L3b; register that the conjunction of O-L3a and O-L3b does not constitute a suffi-
cient condition for O-L3; register the object-type difference between O-L3a and O-L3;
and re-register the open weight of O-L3 to the O-L3b side. This re-registration is not
an identification of O-L3 as a whole with O-L3b, but a separate registration of the
“millennium-grade open weight” and the “parallel spectral landing asset”.
24


<!-- page 25 -->

5.2
Lemma 5.1: Forward Implication
Lemma 5.1 (Under premise P, O-L3 implies O-L3b). If O-L3 holds, then O-L3b
holds.
The proof is in three steps.
Step one: assume O-L3 holds. By Definition 5.1, there exists a compact operator
A, the definition of A does not refer to zero data, and σ(A) = {1/ρ}. Step two: by the
leverage boundary of O-L3, spectral consistency holds and the zero-reference construction
is complete, hence the Riemann Hypothesis holds. This step uses only the registered
content of O-L3 and the leverage boundary, not the spectral-zeta construction of O-L3a.
Step three: by the Weil-criterion equivalence in premise P, the Riemann Hypothesis is
equivalent to the positivity form O-L3b. Therefore W(f ∗f ∗) ≥0 for all f ∈M. QED.
Applicable boundary and condition check are as follows. First, O-L3b in this lemma
must be the positivity form of Definition 5.3 and cannot be replaced by O-L3b form. If
replaced by O-L3b form, the forward implication degenerates into a definitional check
and cannot bear the Weil bridge; if at the same time O-L3b is said to be the positivity
form, a conceptual slide occurs. Second, this lemma does not prove the Weil criterion
itself; it only takes the literature equivalence of the Weil criterion as premise P. Third,
the zero-reference clause does not participate in the implication in this lemma; once O-L3
holds, the zero-reference clause is already guaranteed by the definition of O-L3, but it is
indispensable in the reverse-gap analysis. Fourth, compactness does not participate in the
implication in this lemma; compactness acts only in object-type re-registration. Weak-
enable condition: if one only cares about “the spectral-consistency part of O-L3 implies
the Riemann Hypothesis”, the zero-reference clause and compactness may be temporarily
weakened; non-weakenable condition: the connection between spectral consistency and
the leverage boundary, and the equivalence premise of the Weil criterion.
Special cases and counterexample boundary are as follows. If the spectrum of some
operator A is exactly {1/ρ}, but its definition refers to zero coordinates, then O-L3 does
not hold, while O-L3b form may hold. This shows that “formal spectral consistency” does
not imply “zero-reference construction”, and also shows that the zero-reference clause
in Definition 5.1 is independent of the spectral clause.
If O-L3b is read as the zero
consistency of ζH = ζ, then because ζH = ζ is an identity, O-L3b automatically holds,
and step three of Lemma 5.1 loses information; Definition 5.3 excludes this reading.
5.3
Lemma 5.2:
Reverse Implication Gap and Non-Fidelity
Registration
Lemma 5.2 (Reverse non-fidelity, registered as a coordinate). Under premise P
and the existing construction, the conjunction of O-L3a and O-L3b does not constitute
a sufficient condition for O-L3; from O-L3b one cannot reverse-fill the zero-reference
construction clause and the object-type matching clause of O-L3.
This lemma is a
proof-theoretic gap registration, not an existence-negation theorem saying “a zero-input
compact-operator construction does not exist”.
The proof is in four steps.
Step one: assume O-L3a and O-L3b both hold. O-L3a gives Hen = (log n)en, H is
an unbounded self-adjoint operator with spectrum {log n}, and for Re s > 1, Tr(e−sH) =
ζ(s). O-L3b, via premise P, gives the Riemann Hypothesis. Step two: the Riemann
Hypothesis only says that nontrivial zeros lie on the critical line; it does not provide a
25


<!-- page 26 -->

compact operator A whose definition does not refer to zero data. To obtain the spectrum
{1/ρ}, the most direct registration is to let A have spectrum {1/ρ}; but such a definition
refers to zero coordinates and violates the zero-reference clause of O-L3. Step three: the
object of O-L3a is H, whose spectrum is {log n}, not {1/ρ}; from the {log n} spectral
diagram to the {1/ρ} spectral diagram, there is in the existing registration no zero-input
conversion functor. Step four: therefore the conjunction of O-L3a and O-L3b gives at
most “spectral landing asset + positivity criterion holds”, and cannot be registered as a
composition of O-L3. QED.
Applicable boundary and condition check are as follows.
First, this lemma does
not claim “there exists no zero-input conversion functor”. It only registers that, in the
existing construction and existing literature coordinates, there is no fidelity lemma for the
conversion from H to A; writing “currently unregistered” as “impossible” would exceed
the proof boundary. Second, this lemma does not claim that the Riemann Hypothesis is
false or true; it only says that even if O-L3b holds, the constructive additional clause of
O-L3 still needs independent evidence. Third, O-L3b may be weakened to the Riemann
Hypothesis, because this lemma only uses the direction “O-L3b via the Weil criterion gives
the Riemann Hypothesis”; what cannot be weakened are the zero-reference clause and the
object-type matching clause, which are exactly the source of the reverse gap. Fourth, if
in the future a functor F is registered such that F(H) is compact and σ(F(H)) = {1/ρ},
and the construction of F does not refer to zero data, then the gap in this lemma is filled,
and O-L3a and O-L3b can be upgraded to O-L3. This functor is currently unregistered,
so this lemma remains a gap registration.
Special cases and counterexample boundary are as follows.
Let A have spectrum
{1/ρ} and take zero coordinates as definition input; then O-L3b form holds but O-L3
does not. This is a boundary example of “formal spectral consistency does not preserve
fidelity to zero-reference construction”. Let H be the diagonal operator of Chapter 3;
then e−sH is a trace-class compact operator for Re s > 1, but H itself is unbounded
self-adjoint, not compact.
This shows that “semigroup compactness” cannot replace
“operator compactness”. If the compactness of e−sH is misread as compactness of H, one
would wrongly think that O-L3a has delivered the compact-operator object of O-L3. If
the truth of the Riemann Hypothesis is directly taken as completion of the zero-reference
construction, then the holding of O-L3b is misread as the holding of O-L3; this is a
zero-reference-clause counterexample.
5.4
Lemma 5.3: Object-Type Re-registration and Spectral-Diagram
Conversion Gap
Lemma 5.3 (Object-type re-registration). The object type of O-L3 is a compact
operator A, whose spectrum {1/ρ} has 0 as the only possible accumulation point; the
object type delivered by O-L3a is an unbounded self-adjoint operator H, whose spectrum
{log n} is discrete and unbounded. For Re s > 1, e−sH is trace class and hence compact;
but H itself is not compact. There is no registered zero-input conversion between the
two spectral diagrams.
The proof is in three steps.
Step one: prove the spectrum and unboundedness of H. Hen = (log n)en, where
en is the standard orthonormal basis. Each en is an eigenvector with eigenvalue log n.
The set {log n : n ≥1} is discrete and unbounded, so H is unbounded; H is a real
26


<!-- page 27 -->

diagonal operator in the standard basis, so it is self-adjoint. Step two: prove the trace-
class property of e−sH. For Re s > 1, e−sHen = n−sen. Its trace norm is ∑︁|n−s| =
∑︁n−Re s, which converges by the p-series test. Therefore e−sH is trace class; trace-class
operators are compact.
Step three: register the object-type difference.
A according
to O-L3 is compact, and the spectral point sequence {1/ρ} has 0 as the only possible
accumulation point; H is unbounded self-adjoint with spectrum {log n}. If the spectrum
of a compact operator is infinite, its only possible accumulation point is 0; the spectrum of
H is unbounded, so H is not compact. All known correspondences from {log n} to {1/ρ}
pass through zero data; a zero-input spectral-diagram conversion functor is currently
unregistered. This gap is registered as the fourth coordinate of the obstacle map. QED.
Applicable boundary and condition check are as follows. First, the trace-class property
holds only for Re s > 1; at Re s = 1, ∑︁n−1 diverges, and trace-class property cannot
be extrapolated. Second, e−sH being compact does not imply that H is compact; this is
the key boundary of object-type re-registration. Third, the compact operator A of O-L3
and the spectral diagram of H are different, and cannot be merged on the grounds that
“both are self-adjoint” or “both have discrete spectrum”. Fourth, this lemma does not
prove “there exists no spectral-diagram conversion functor”; it only registers that in the
current literature and current construction there is no zero-input conversion. Weakenable
condition: the choice between the simplified model and the Bost–Connes version does
not affect object-type registration; non-weakenable conditions: the trace-class parameter
Re s > 1, the unbounded self-adjoint type of H, the compact type of A, and the spectral-
diagram difference.
5.5
Theorem 5.4: Fidelity Supplementary Proof and Re-registration
Theorem
Theorem 5.4 (Fidelity supplementary proof and re-registration theorem). Un-
der premise P and the existing construction, the following three items hold.
First, the forward implication holds: O-L3 implies O-L3b. Second, the reverse impli-
cation gap holds: the conjunction of O-L3a and O-L3b does not constitute a sufficient
condition for O-L3; O-L3b does not reverse-fill the zero-reference construction clause and
the object-type matching clause of O-L3. Third, the millennium-grade open weight of
O-L3 is re-registered as O-L3b; O-L3a is registered as a parallel closed spectral landing
asset; O-L3 as a whole is not registered as the decomposed sum of O-L3a and O-L3b, nor
as strictly logically equivalent to O-L3b. The accurate registration formula is: the open
weight of O-L3 is equivalent to O-L3b; the constructive additional clause of O-L3 is not
reverse-filled by O-L3b.
Proof.
The first item follows directly from Lemma 5.1.
The second item follows
directly from Lemma 5.2. The third item is in two steps. Step one: if O-L3 as a whole is
identified with O-L3b, then by Lemma 5.2 there is a registered situation in which “O-L3b
holds while the zero-reference construction clause has no evidence”; therefore the overall
equality cannot hold. Step two: the closable part of O-L3 is not a component of O-L3, but
a parallel asset: O-L3a closes spectral-zeta landing and zero-reference qualification, but
its object type and spectral diagram are both different from those of O-L3; the closure of
O-L3a does not constitute a sufficient or necessary advance of O-L3, and only constitutes
the formal-premise landing of the Hilbert–P´olya program. Therefore O-L3 can only be re-
registered by “open-weight localization”, not by “decomposition and summation”. QED.
27


<!-- page 28 -->

Here “open weight” is a registration name and does not introduce a new mathematical
object. It refers to the positivity-criterion part of O-L3 that is equivalent to the Riemann
Hypothesis; this part is borne by O-L3b. The zero-reference construction clause and the
compact-operator object-type clause of O-L3 are constructive additional clauses and are
not filled by O-L3b. This name is used to avoid confusing “overall equivalence” with
“weight localization”.
Applicable boundary and condition check are as follows.
First, Theorem 5.4 is a
registration-logic conclusion, not a proof or disproof of the Riemann Hypothesis. Second,
the statement “the open weight is equivalent to O-L3b” in Theorem 5.4 depends on
the Weil-criterion equivalence in premise P; if this premise is removed, one can only
register “the open weight lies on the positivity-criterion side”, not equivalence. Third,
if in the future a zero-input spectral-diagram conversion functor F appears such that
F(H) is compact and has spectrum {1/ρ}, then O-L3a and O-L3b can be upgraded to
O-L3; the third item of Theorem 5.4 should be upgraded with the registration of that
functor. Currently this functor is unregistered. Fourth, if O-L3b is read as O-L3b form,
Theorem 5.4 degenerates into an empty equality; Definition 5.3 excludes this reading.
Fifth, the zero-reference qualification of O-L3a depends on the functional-equation route
and spectral-zeta construction of Chapter 3; the Hadamard product appears only as an
output after continuation, not as a construction input. This boundary is consistent with
the zero-reference review of Chapter 3.
Special cases and counterexample boundary are as follows. If O-L3b is replaced by
“the zero consistency of ζH = ζ”, then O-L3b automatically holds, and the open-weight
localization of Theorem 5.4 fails; this is an empty special case that must be excluded.
If the compactness of e−sH in O-L3a is misread as compactness of H, then the parallel
asset is misregistered as the compact-operator object of O-L3; this is an object-type
counterexample. If the truth of the Riemann Hypothesis is directly taken as completion
of the zero-reference construction, then the holding of O-L3b is misread as the holding
of O-L3; this is a zero-reference-clause counterexample. If “the currently unregistered
conversion functor” is written as “conversion is impossible”, this exceeds the registration
boundary; this chapter registers only the gap, not a non-existence theorem.
5.6
Fidelity Accounting Table and Obstacle-Map Interface
Fidelity accounting is registered as follows.
Object type: O-L3 is a compact operator A; O-L3a is an unbounded self-adjoint
operator H. The exponential semigroup e−sH of O-L3a is trace-class compact for Re s > 1,
but H itself is not compact.
Spectral diagram: O-L3 is {1/ρ}, with 0 as the only possible accumulation point;
O-L3a is {log n}, discrete and unbounded. There is no registered zero-input conversion
between the two spectral diagrams.
Zero-reference qualification: O-L3 requires zero-reference construction; the zero-reference
qualification of O-L3a is borne by the functional-equation route and spectral-zeta con-
struction of Chapter 3; O-L3b does not bear the zero-reference construction clause.
Relation to O-L3b: O-L3a does not advance O-L3b; O-L3b does not fill the object-
type and spectral-diagram gaps of O-L3a.
Relation to O-L3: O-L3 implies O-L3b; the conjunction of O-L3a and O-L3b does
not constitute a sufficient condition for O-L3; the open weight of O-L3 is re-registered as
28


<!-- page 29 -->

O-L3b.
Status: O-L3a is a parallel closed spectral landing asset; O-L3b is an open L4 node;
O-L3 as a whole remains open and is not registered as closed.
The obstacle-map interface is as follows. Chapter 4 registers four coordinates: spectral
rigidity, the statistics-coordinate distinction, circularity risk, and the spectral-diagram
conversion gap. Lemma 5.3 of this chapter is registered jointly with the spectral-diagram
conversion gap. The content of the fourth coordinate is: every known correspondence be-
tween the logarithmic spectrum {log n} and the reciprocal spectrum {1/ρ} passes through
zero data; the completed object of O-L3a cannot be directly rewritten as an O-L3 object.
This coordinate is a registration that current tools cannot reach, not a mathematical
theorem that “no conversion exists”. If a zero-input conversion functor is registered in
the future, the fourth coordinate should be rewritten accordingly.
5.7
Reviewable Registration Procedure
This section gives descriptions of key registration procedures; they do not depend on
external data sources and do not upgrade finite-window readings into proofs.
Procedure A (forward-implication check). Input the registered content of O-L3
and premise P. Step one: confirm the connection between the spectral-consistency clause
of O-L3 and the leverage boundary. Step two: confirm that the Weil-criterion equivalence
is cited as premise P. Step three: check whether O-L3b is fixed as the Weil positivity form
rather than O-L3b form. Step four: if O-L3b is found to be replaced by formal spectral
consistency, judge the forward-implication check invalid. This procedure only checks the
registration chain and does not prove the Weil criterion.
Procedure B (reverse-gap check). Input the construction of O-L3a and the form
of O-L3b. Step one: list the three clauses of O-L3: zero-reference construction, compact-
operator object type, spectrum {1/ρ}. Step two: check whether O-L3a provides a com-
pact operator A; the check result is that it provides H and e−sH, not A. Step three: check
whether O-L3b provides zero-reference construction; the check result is that it does not.
Step four: check whether the spectral-diagram conversion functor is registered; the check
result is that it is unregistered. Step five: if none of the three is filled, register the reverse
gap. This procedure only registers the gap and does not prove non-existence.
Procedure C (object-type check). Input H and e−sH. Step one: check whether
the spectrum of H is {log n} and unbounded. Step two: check whether the trace norm
of e−sH for Re s > 1 is ∑︁n−Re s. Step three: check whether semigroup compactness has
been miswritten as compactness of H. Step four: check whether the spectral-diagram
conversion has registered a zero-input functor. This procedure only registers object type
and does not prove that conversion exists or does not exist.
The common boundary of the above procedures is: finite windows and review proce-
dures do not bear proofs; proofs are borne by the derivations of 5.2 to 5.5. The procedures
do not involve zero locations, do not involve the Riemann Hypothesis, and do not upgrade
O-L3a to O-L3b.
29


<!-- page 30 -->

5.8
Condition Boundary, Weakenable and Non-Weakenable Con-
ditions
The strictly established parts are as follows. First, O-L3 implies O-L3b under premise P.
Second, the conjunction of O-L3a and O-L3b does not constitute a sufficient condition
for O-L3; this conclusion is a proof-theoretic gap registration. Third, O-L3a delivers
an unbounded self-adjoint operator and its trace-class exponential semigroup, not the
compact-operator object of O-L3.
Fourth, e−sH is trace-class compact for Re s > 1;
H itself is not compact.
Fifth, between the two spectral diagrams there is currently
no registered zero-input conversion. Sixth, the open weight of O-L3 is re-registered as
O-L3b; O-L3a is a parallel asset; O-L3 as a whole is not strictly equivalent to O-L3b.
Weakenable conditions are as follows. In Lemma 5.1, the zero-reference clause may
be temporarily weakened because the forward implication does not use it; compactness
may be temporarily weakened because the forward implication uses only spectral consis-
tency and the leverage boundary; O-L3b may be weakened to the Riemann Hypothesis
because Lemma 5.2 uses only the direction from O-L3b to the Riemann Hypothesis. Non-
weakenable conditions are as follows. The zero-reference clause is indispensable in the
reverse-gap analysis; object-type matching is indispensable in re-registration; the posi-
tivity form of O-L3b cannot be replaced by formal spectral consistency; the trace-class
parameter Re s > 1 cannot be extrapolated; the type difference between the compact
operator of O-L3 and the unbounded self-adjoint H cannot be merged.
5.9
Prudent Assessment and Risk Boundary
The parts certainly established are: O-L3 implies O-L3b under premise P; the conjunction
of O-L3a and O-L3b does not constitute a sufficient condition for O-L3; O-L3a delivers
an unbounded self-adjoint operator rather than a compact operator; e−sH is trace-class
compact for Re s > 1; between the two spectral diagrams there is currently no registered
zero-input conversion; the open weight of O-L3 is re-registered as O-L3b, and O-L3a
is a parallel asset.
Among the above conclusions, the first two are registration-logic
conclusions, the third and fourth are strict operator-theoretic conclusions, the fifth is a
gap registration rather than a non-existence theorem, and the sixth is a re-registration
conclusion.
The parts to be verified are: the existence of a zero-input spectral-diagram conversion
functor; the holding of the O-L3b positivity criterion; the final fixing of the test-function
class M; the complete item-by-item review of the O-L3a zero-reference qualification under
the functional-equation route. These parts are not closed in this chapter and are registered
as subsequent chapters or open L4 nodes.
The main risks are as follows. First, conceptual-slide risk: mixing O-L3b between
“formal spectral consistency” and “Weil positivity” will make the forward implication
and the empty reading appear simultaneously.
Second, overall-equality risk: writing
“the open weight is re-registered as O-L3b” as “O-L3 is strictly equivalent to O-L3b”
will conflict with the reverse implication gap. Third, object-type risk: misreading the
compactness of e−sH as compactness of H will misregister the parallel asset as an O-L3
object. Fourth, circularity risk: taking the truth of the Riemann Hypothesis directly as
completion of the zero-reference construction will make O-L3b reverse-fill O-L3 and form
a circle. Fifth, gap-upgrade risk: writing “the conversion functor is currently unregis-
tered” as “conversion is impossible” will upgrade a registration gap into a non-existence
30


<!-- page 31 -->

theorem. Sixth, premise-omission risk: after removing the literature equivalence of the
Weil criterion, “the open weight is equivalent to O-L3b” cannot hold, and one can only
register “the open weight lies on the positivity-criterion side”.
The prudent conclusion of this chapter is: O-L3 cannot be registered as the decom-
posed sum of “spectral landing plus positivity criterion”; the closable spectral landing
is a parallel asset, and the unclosable open weight lies on the Weil positivity side. Re-
registration is not turning the millennium problem into a proved proposition, but sepa-
rating the coordinates of the “construction task” and the “positivity criterion”, so that
the open weight of O-L3 obtains a reviewable position. This position does not move
forward because of the closure of O-L3a, nor is the zero-reference construction clause
automatically filled because of the truth value of the Riemann Hypothesis.
6
Machine-Check Protocol and Ledger
6.1
Protocol Responsibilities, Objects, and Boundary
This chapter registers the finite-window machine-check protocol and its ledger.
The
protocol bears only one thing: within a finite truncation window, write the truncation
readings of the spectral-zeta construction of Chapter 3 and the calibration readings of
zeros read out by continuation of Chapter 4 into reviewable, rerunnable criteria and a
ledger. The protocol does not bear mathematical proofs; the construction proof of O-
L3a in Chapter 3, the bridge form of O-L3b in Chapter 4, and the registration logic of
debt re-registration in Chapter 5 are all borne by the derivations of the corresponding
chapters. Protocol readings must not be reverse-upgraded into theorems, nor may they
replace the positivity proof of O-L3b.
This chapter fixes the following boundaries. First, machine-check readings only verify
implementation consistency and finite-window numerical behavior; they do not verify the
proof of whole-plane continuation, do not verify Weil-functional positivity, and do not
verify the Riemann Hypothesis. Second, zero data appear once in MC2 in a calibration
capacity, only to confirm evaluation points and zero-witness readings; zero coordinates do
not enter the definition of H in Chapter 3, do not enter the trace-class argument of e−sH,
do not enter the trace identity Tr(e−sH) = ζ(s), and do not enter the construction input of
the explicit-formula translation in Chapter 4. Third, the ledger history table is not silently
rewritten; new readings enter a new table, and event registration preserves the complete
chain. Fourth, coarse-reading rounding is not used as the basis for criterion comparison;
criterion comparison uses registered high-precision readings, and the precision lineage
of the readings is registered together with the readings (see 6.2 Step four). Fifth, the
readings of this chapter are parameterized finite-window numerical verification and do
not depend on external data sources.
Symbols are fixed as follows, consistent with the symbol convention (locked through-
out) of 2.1: ρ exclusively denotes a nontrivial zero; elements of the reciprocal spectrum
are written 1/ρ, and element identity is denoted ιρ := 1/ρ; σ exclusively denotes operator
spectrum; the critical-line coordinate is always written Re s = 1/2, and this chapter does
not use σ for the real-part parameter of the grid; δ exclusively denotes the truncation
31


<!-- page 32 -->

error δN(s); ψ only denotes Γ′/Γ and appears only in Appendix E.3. SN(s) = ∑︁N
n=1 n−s.
δN(s) = |ζ(s) −SN(s)|. Strict tail upper bound UN(s) =
∫︁∞
N x−s dx = N 1−s/(s −1),
s > 1. The MC1 criterion is δN(s) < UN(s). The full-precision anchor coordinate of MC2
is denoted t1 = 14.13472514173469 . . ., and the zero-witness reading is |ζ(1/2 + it1)|.
6.2
Criterion MC1: Certified Convergence of Spectral Zeta
Step one: object. The object of MC1 is the exponential-semigroup truncation of the di-
agonal operator Hen = (log n)en. For Re s > 1, e−sHen = n−sen, and the trace truncation
is SN(s) = ∑︁N
n=1 n−s. The truncation error is δN(s) = |ζ(s) −SN(s)|.
Step two: upper bound. By integral comparison, for s > 1,
ζ(s) −SN(s) =
∞
∑︂
n=N+1
n−s <
∫︂∞
N
x−s dx = N 1−s
s −1.
When s = 2, UN(2) = 1/N; when s = 4, UN(4) = 1/(3N 3). The upper bound is a strict
tail upper bound and does not depend on floating-point tail estimates.
Step three: six readings at s = 2.
Take N = 100, 500, 1000, 5000, 10000, 50000.
Registered readings are as follows. N = 100, δN(2) = 9.9501666633 × 10−3, UN(2) =
1.000 × 10−2, pass. N = 500, δN(2) = 1.9980013333 × 10−3, UN(2) = 2.000 × 10−3, pass.
N = 1000, δN(2) = 9.9950016667 × 10−4, UN(2) = 1.000 × 10−3, pass.
N = 5000,
δN(2) = 1.9998000133 × 10−4, UN(2) = 2.000 × 10−4, pass.
N = 10000, δN(2) =
9.9995000167 × 10−5, UN(2) = 1.000 × 10−4, pass. N = 50000, δN(2) = 1.9999800001 ×
10−5, UN(2) = 2.000 × 10−5, pass.
All six points satisfy δN(2) < 1/N.
The ra-
tio of δN(2) to 1/N converges stably to 1, consistent with the leading tail term in
ζ(2) −SN(2) = 1/N −1/(2N 2) + O(N −3).
Step four: cross reading at s = 4. Take N = 20000. UN(4) = 1/(3N 3) = 1/(3 × 8 ×
1012) = 4.166666 . . . × 10−14. Registered deviation δN(4) = 4.16635 × 10−14. Comparison
gives δN(4) < UN(4), and the criterion “error less than certified upper bound” passes; the
margin is about 3.1 × 10−18. Here the high-precision reading and its precision lineage are
registered: the reading is evaluated in an arbitrary-precision environment (effective digits
≥17), and double precision (16 significant digits) cannot reproduce it—the absolute error
limit of double precision near ζ(4) ≈1.0823 is about 1.2 × 10−16, higher than the margin
3.1×10−18, so double-precision evaluation is insufficient to support this comparison. The
basis of criterion comparison is the registered high-precision reading and its precision
lineage, not coarse reading. If 4.16635 × 10−14 is coarsely read to two significant digits,
one obtains 4.2 × 10−14, which superficially is not less than 4.16667 × 10−14; but the
basis of criterion comparison is the registered high-precision reading, not coarse reading.
For N = 2000, UN(4) = 1/(3 × 8 × 109) = 4.1667 × 10−11, which is not matched to a
reading of order 10−14. The ledger registers “mismatch between N and the upper-bound
exponent” as a reading-correction event, characterized as a ledger-registration-layer event,
not a mathematical residual; the precise readings enter the new table as N = 20000,
δN(4) = 4.16635 × 10−14, UN(4) = 4.16667 × 10−14.
Step five: judgment boundary. The six MC1 points and the s = 4 cross reading
passing only show that the finite-window truncation is consistent with the strict tail
upper bound. It does not prove the whole-plane continuation of the zeta function, does
not prove zero distribution, and does not prove O-L3b positivity. The trace-class property
32


<!-- page 33 -->

at s = 2 is borne by the p-series test for Re s > 1; the s = 4 cross reading is only a review
of the same criterion at another parameter point.
6.3
Criterion MC2: Double Criterion for Zeros Read Out by
Continuation
Step one: criterion one: localization.
On the line Re s = 1/2, perform a grid local-
minimum search with grid resolution 0.01. The first minimum lies between 14.13 and
14.14, coinciding with the anchor t1 within the resolution. Criterion one bears only the
localization function; its reading depends on grid resolution and does not bear the zero
witness.
Step two: criterion two: zero witness. Directly evaluate |ζ(1/2 + it1)| at the anchor
t1. The registered reading is 6.7 × 10−16. This reading is a numerical evaluation reading
and is limited by evaluation precision; this chapter does not claim that it is an exact zero,
but only registers that it is below the certification threshold of this criterion. Criterion
two does not depend on grid resolution and is the sole bearer of the zero witness.
Step three: anchor precision registration. t1 uses the full-precision coordinate 14.13472514173469 . . ..
If the six-decimal truncation 14.134725 is used, it differs from the full-precision coordi-
nate by about 1.417 × 10−7; evaluating directly at this truncation point gives |ζ(1/2 +
i · 14.134725)| ≈1.1 × 10−7, consistent with the first-order zero behavior |ζ(1/2 + it)| ≈
|ζ′(1/2+it1)|·|t−t1|. To obtain a reading of order 6.7×10−16, the evaluation point must
be the full-precision coordinate. The ledger registers “the anchor uses the full-precision
coordinate 14.13472514173469 . . .; zeros appear in a calibration capacity, uniquely once
in this criterion”. The evaluation expression in the main text is consistent with the ledger
coordinate.
Step four: pseudo-witness exclusion. A criterion-design-layer event is registered as
follows: a real-part sign zero crossing was once used as a zero witness, producing a
pseudo-witness in the interval (14.5, 14.55); there Re ζ(1/2 + it) crosses zero, but |ζ| is
not small. A zero requires both real and imaginary parts to vanish, i.e., the curve passes
through the origin; a real-part zero crossing only says the curve crosses the imaginary
axis, not that it reaches the origin. The current double criterion separates “localization”
from “witness”: criterion one locks the position, and criterion two directly evaluates the
modulus. The pseudo-witness interval produces no local minimum under criterion one; if
the grid occasionally gives a weak minimum, the modulus reading of criterion two will also
reject it. This event is characterized as a criterion-design-layer event, not a mathematical
residual.
Step five: calibration-identity audit. Zeros appear in MC2 in a calibration capacity
exactly once. The audit chain is as follows. The definition of H in Chapter 3 uses only
the standard orthonormal basis en and integer logarithms log n, not zero coordinates.
The trace-class property of e−sH uses only convergence of ∑︁n−Re s, not zero coordinates.
The trace identity Tr(e−sH) = ∑︁n−s = ζ(s) uses only diagonal eigenvalue summation,
not zero coordinates. In the explicit-formula translation of Chapter 4, the zero side enters
as the output side of the explicit formula, not as a construction input of H or τ Λ
f . The
re-registration proof of Chapter 5 uses only the registered contents of O-L3, O-L3a, and
O-L3b, not the zero coordinates of MC2. Therefore the calibration reading of MC2 does
not destroy the zero-reference qualification of O-L3a.
33


<!-- page 34 -->

6.4
Ledger
The ledger discloses before main-text explanation.
Passed items are as follows.
All
six MC1 points at s = 2 pass; the MC1 s = 4 cross reading passes at N = 20000;
the MC2 double criterion passes. Event items are as follows. One reading-correction
event: the N and upper-bound exponent of the s = 4 cross reading were mismatched;
the precise readings are registered as N = 20000, δN(4) = 4.16635 × 10−14, UN(4) =
4.16667 × 10−14; characterized as a ledger-registration-layer event, not a mathematical
residual. One criterion-design-error registration: MC2 once used a real-part sign zero
crossing as a zero witness, producing the pseudo-witness interval (14.5, 14.55); after the
current double criterion was registered, it passes; characterized as a criterion-design-
layer event, not a mathematical residual. One interpretation note: the grid minimum
amplitude 3.7 × 10−3 shrinks linearly with resolution and is first-order behavior near
a simple zero; it is not used as a precision claim in the main text; the zero witness
is borne only by criterion two. This note enters the ledger and does not appear as a
marginal note in the main text. One absent item: constant-level numerical verification
of the Weil functional is absent; the reason for absence is that the archimedean-side
contribution must be calibrated by closed-form anchors of the logarithmic derivative of
Gamma before numerical reruns are possible; the restart condition is first to review
ψ(1) = −γ, ψ(1/2) = −γ −2 ln 2, ψ(n) = −γ + Hn−1, etc., with deviations below the
certification upper bound, and then rerun; this item does not block any theorem.
Ledger discipline is as follows. First, the history table is not silently rewritten; new
readings enter a new table, and event registration preserves the complete chain. Second,
reading-correction events and criterion-design-error events are registered separately and
are not mixed as mathematical residuals. Third, the full-precision anchor coordinate,
zero calibration identity, and evaluation expression are registered consistently. Fourth,
machine-check readings do not bear proofs; MC1 does not prove continuation, MC2
does not prove the Riemann Hypothesis, and neither MC1 nor MC2 advances O-L3b.
Fifth, absent items are registered as absent, not as failed; absent items do not block the
conclusions of Chapters 3, 4, and 5.
6.5
Reviewable Procedures and Key Algorithm Descriptions
Procedure A: MC1 partial sum and tail upper bound. Input N and s > 1. Step
one: accumulate SN(s) = ∑︁N
n=1 n−s in increasing n; the summation order of a positive
series does not affect the result. Step two: compute UN(s) = N 1−s/(s −1). Step three:
compute δN(s) = |ζ(s) −SN(s)|, where ζ(s) uses standard numerical evaluation. Step
four: check δN(s) < UN(s). Step five: register N, s, δN(s), UN(s), and the judgment.
Boundary: the s = 4 cross reading must use N = 20000 matched with 1/(3N3); one
must not match N = 2000 with a reading of order 10−14; evaluation for the s = 4 cross
reading must satisfy the precision lineage registered in 6.2 Step four (arbitrary precision
≥17 significant digits).
Procedure B: MC2 grid localization and anchor evaluation. Input scanning
interval [13, 16], step 0.01, full-precision anchor t1 = 14.13472514173469 . . .. Step one:
compute |ζ(1/2 + it)| at grid points on the line Re s = 1/2, and find local-minimum
positions. Step two: check that the local-minimum position coincides with t1 within the
0.01 resolution. Step three: directly evaluate |ζ(1/2 + it1)| at t1, and register the reading
6.7 × 10−16. Step four: register the zero calibration identity: only this evaluation uses t1,
34


<!-- page 35 -->

and it does not enter construction input. Boundary: the six-digit truncation 14.134725
can only be used to illustrate first-order behavior and cannot replace the full-precision
anchor to bear the zero witness.
Procedure C: ledger registration. Input criterion number, parameter point, read-
ing, upper bound or threshold, judgment, and event type. Step one: passed items enter
the pass table. Step two: reading-correction events enter the event table, noting the
original mismatched position and the precise reading. Step three: criterion-design errors
enter the event table, noting the pseudo-witness interval and exclusion logic. Step four:
absent items enter the absence table, noting the reason for absence and restart conditions.
Step five: check that the history table has not been silently rewritten. This procedure is
a registration procedure and does not produce mathematical theorems.
6.6
Condition Boundary, Weakenable and Non-Weakenable Con-
ditions
Weakenable conditions are as follows. The strict tail upper bound of MC1 may be replaced
by any strict upper bound given by integral comparison or an explicit remainder, as long
as the upper bound matches N and s. The grid resolution of MC2 criterion one may
be adjusted, but after adjustment the resolution and localization reading must be re-
registered. The certification threshold of MC2 criterion two may be registered according
to evaluation precision, but the threshold reading must not be upgraded to an exact
zero. The tabular format of passed items in the ledger may be adjusted, but N, s, δN, UN,
judgment, and event type cannot be omitted.
Non-weakenable conditions are as follows. The condition s > 1 in MC1 cannot be
weakened; at s = 1 the tail upper bound diverges and the criterion does not apply. The
N = 20000 and 1/(3N 3) of the s = 4 cross reading must be matched; one must not use
N = 2000 with a 10−14-order reading. Criterion comparison must use registered high-
precision readings, and the precision lineage of the readings must satisfy the registration in
6.2 Step four (arbitrary precision ≥17 significant digits is reproducible; double precision
is insufficient); coarse-reading rounding cannot replace it. MC2 criterion two must use the
full-precision anchor t1 = 14.13472514173469 . . .; the six-digit truncation cannot bear a
zero witness of order 6.7×10−16. The zero calibration identity is limited to one occurrence
in MC2 and cannot enter the Chapter 3 construction, Chapter 4 translation, or Chapter 5
re-registration proof. The ledger history table cannot be silently rewritten; new readings
enter a new table. Reading-correction events and criterion-design-error events must be
registered separately and cannot be mixed as mathematical residuals. Machine-check
readings cannot be reverse-upgraded into theorems.
6.7
Prudent Assessment and Risk Boundary
The parts certainly established are as follows.
All six MC1 points at s = 2 satisfy
δN(2) < 1/N under the registered readings; the ratio of δN(2) to 1/N converges stably
to 1. The MC1 s = 4 cross reading at N = 20000 satisfies δN(4) = 4.16635 × 10−14 <
4.16667×10−14, with margin about 3.1×10−18; this comparison holds under the precision
lineage registered in 6.2 Step four. The MC2 double criterion passes with grid resolution
0.01 and full-precision anchor t1; direct evaluation at the anchor registers 6.7 × 10−16;
35


<!-- page 36 -->

six-digit truncation evaluation gives about 1.1 × 10−7, consistent with first-order zero
behavior. The pseudo-witness interval (14.5, 14.55) is excluded by the double criterion.
The zero calibration identity occurs only once, and the audit chain finds no entry into
construction input. Ledger events are characterized as registration-layer and criterion-
design-layer events, not mathematical residuals.
The parts to be verified or dependent on implementation precision are as follows.
6.7 × 10−16 is a numerical evaluation reading, and its effective digits depend on the
evaluation implementation and precision parameters; this chapter does not claim that it is
an exact zero. MC2 criterion one only guarantees localization under the scanning interval
[13, 16] and step 0.01, and does not claim a global zero search. Constant-level numerical
verification of the Weil functional is absent, and its restart depends on calibration of
closed-form anchors of the logarithmic derivative of Gamma; absence does not block the
conclusions of Chapters 3, 4, and 5. The MC1 s = 4 cross reading only verifies a finite
window and does not prove continuation.
The main risks are as follows. First, coarse-reading risk: coarsely reading 4.16635 ×
10−14 as 4.2 × 10−14 will wrongly judge the criterion as violated; the ledger compares
with high-precision readings. Second, precision-lineage risk: reproducing the s = 4 cross-
reading comparison in a double-precision environment will yield an uncertain result be-
cause the absolute error limit is higher than the margin; the precision lineage is registered
with the reading, and reruns must follow the lineage. Third, exponent-mismatch risk:
matching N = 2000 with a 10−14-order reading will give a wrong upper bound; the ledger
registers N = 20000. Fourth, anchor-precision risk: replacing the full-precision t1 with
the six-digit truncation 14.134725 will give 1.1 × 10−7 rather than 6.7 × 10−16; the ledger
fixes the full-precision coordinate. Fifth, calibration-identity misreading risk: misreading
the MC2 zero coordinate as a Chapter 3 construction input will wrongly deny the O-L3a
zero-reference qualification; the audit chain has registered that zeros appear only at the
calibration layer. Sixth, machine-check-upgrade risk: misreading MC1 or MC2 passing as
an O-L3b positivity proof or a Riemann Hypothesis proof; this chapter explicitly states
that machine checks do not bear proofs. Seventh, silent-ledger-rewrite risk: if the his-
tory table is silently rewritten, reading-correction events and criterion-design-error events
will lose reviewability; ledger discipline fixes preservation of the history table and entry
of new readings into a new table. Eighth, absent-item-misreading risk: the absence of
Weil-functional numerical verification does not block theorems, but if misread as failure,
it will wrongly lower the status of the Chapter 4 bridge form; the ledger registers it as
absent rather than failed.
7
Adjudication Record
7.1
Objects of Adjudication, Coding Discipline, and Premise
Boundaries
This section registers the debt adjudication closing the number-theoretic layer of Volume
L3. The object of adjudication is O-L3: there exists a compact operator A such that the
definition of A does not refer to zero data, and the spectrum of A is the set of reciprocals
36


<!-- page 37 -->

of nontrivial zeros {1/ρ}. This debt carries a leverage boundary: if the construction is
completed and spectral consistency holds, then the Riemann hypothesis holds; if A is
first defined by {1/ρ} and then read back, this is merely a restatement of an identity
and does not constitute an independent route. This section does not prove the Riemann
hypothesis, does not prove the Weil criterion itself, and does not upgrade the closure of
O-L3a into progress on O-L3b. This section only registers debt status, closure mode,
retention mode, and outstanding-account coordinates.
The coding discipline is fixed as follows. Volume numbers are Volume L1, Volume
L2, and Volume L3; debt numbers are O-L3, O-L3a, and O-L3b. Volume numbers and
debt numbers are two separate coding systems and must not be mixed. Volume L1 is the
carrier layer, Volume L2 is the member layer, and Volume L3 is the number-theoretic layer
closure. O-L3a is an independent spectral-landing asset, and O-L3b is the open weight
of the Weil positivity form. Whenever the terms “closed,” “parallel closure,” “retained,”
or “outstanding account” are registered, their premise coordinates must be inlined and
must not be stated bare.
This section fixes the following premises P. First, the equivalence in the Weil criterion
holds: the Riemann hypothesis is equivalent to a Weil positivity proposition on a suitable
class of test functions. Second, the Guinand–Weil explicit formula holds as a literature
input. Third, the unbounded self-adjoint operator Hen = (log n)en constructed in Sec-
tion 3 satisfies: for Re s > 1, e−sH is a trace-class operator and Tr(e−sH) = ζ(s); this
construction does not refer to zero data. Fourth, the final fixation of the test-function
class M belongs to an L4 data item; while M is not fixed, O-L3b is only a target form
and not yet a testable proposition. Fifth, Section 5 has registered: the open weight of
O-L3 is equivalent to O-L3b; the zero-reference construction clause and the object-type
matching clause of O-L3 are not retroactively supplied by O-L3b; O-L3 as a whole is not
strictly logically equivalent to O-L3b.
7.2
Step-by-Step Registration of the Adjudication Conclusion
Step one, overall status registration. O-L3 cannot be closed as a whole. The reason
is not the single item that O-L3b is unproved, but that O-L3 contains three clauses:
the zero-reference construction clause, the compact-operator object-type clause, and the
spectral-consistency clause that the spectrum is {1/ρ}. What Section 3 closed in O-L3a
is spectral zeta landing and zero-reference qualification; it did not deliver a compact-
operator object, nor did it deliver the spectrum {1/ρ}. What Section 4 fixed in O-L3b is
the Weil positivity form; it did not supply the zero-reference construction clause or the
object-type matching clause. Section 5 has registered that the conjunction of O-L3a and
O-L3b is not a sufficient condition for O-L3. Therefore O-L3 as a whole remains open.
Step two, re-registration. The millennium-level open weight of O-L3 is re-registered as
O-L3b. The precise content of this re-registration is: the part of O-L3 that is equivalent
to the Riemann hypothesis, namely the positivity criterion part, is borne by O-L3b; the
equivalence of O-L3b with the Riemann hypothesis is borne by the literature equivalence
of the Weil criterion in premise P; the bridge form of O-L3b is given in Theorem 4.1 of
Section 4, and the fidelity accounting is given in Theorem 5.4 of Section 5. Here it is
registered as “open weight equivalent to O-L3b,” not as “O-L3 as a whole equivalent to
O-L3b.” An overall equality sign would conflict with the reverse gap in Lemma 5.2 of
Section 5.
37


<!-- page 38 -->

Step three, parallel closure.
O-L3a is registered as parallel closure.
The closure
content of O-L3a is: Section 3 constructed Hen = (log n)en, where H is an unbounded
self-adjoint operator; for Re s > 1, e−sH is a trace-class operator and Tr(e−sH) = ζ(s); this
construction does not refer to zero data; the zero-reference qualification is borne by the
functional-equation route, while the Hadamard product appears only as an output after
continuation and is not a construction input. The closure of O-L3a does not constitute
a sufficient or necessary advance on O-L3. O-L3a is not a “closed part” of O-L3, but a
parallel closed spectral-landing asset. The object-type re-registration of O-L3a is found
in Lemma 5.3 of Section 5: H is an unbounded self-adjoint operator, and e−sH is a
trace-class compact operator for Re s > 1, but H itself is not a compact operator; the
compact-operator object type of O-L3 is not delivered by O-L3a.
Step four, retention. O-L3b is retained as an L4 open node. The retained content is:
the precise form of O-L3b is the Weil positivity proposition W(f ∗f ∗) ≥0 for all f ∈M;
the fixation of M, the trace-class property of τ Λ
f , the item-by-item alignment between the
Archimedean side and the zero side, and the positivity proof itself all belong to the L4
work scope. Retention is registered according to the principle of difficulty of completion:
no downgrading, no pretending to close, and no false deadline. The retention of O-L3b
does not change position because of the parallel closure of O-L3a, nor is the zero-reference
construction clause of O-L3 automatically supplied by the truth value of the Riemann
hypothesis.
Step five, obstacle-coordinate registration. The obstacle map of Section 4 registers
four coordinates: spectral rigidity, the distinction between statistics and coordinates,
circularity risk, and the spectral-diagram conversion gap. The fourth coordinate is reg-
istered together with Lemma 5.3 of Section 5: all known correspondences between the
logarithmic spectrum {log n} and the reciprocal spectrum {1/ρ} pass through zero data;
the completion of O-L3a cannot be directly rewritten as an O-L3 object. This coordinate
is a registration that the current tools cannot reach, not a mathematical theorem that
“no conversion exists.” If, in the future, a spectral-diagram conversion functor F with
no zero input is registered such that F(H) is a compact operator and its spectrum is
{1/ρ}, then O-L3a and O-L3b can be upgraded to O-L3; at present this functor is not
registered.
Step six, circularity-avoidance registration. First, O-L3b must be fixed as the Weil
positivity form and must not be read as “the continuation zeros of the spectral zeta
coincide with the zero set”; the latter automatically holds because ζH = ζ is a definitional
identity and would empty the equivalence between O-L3b and the Riemann hypothesis.
Second, the closure of O-L3a must not be registered as progress on O-L3b; the two
stand in the relation of parallel asset and open weight. Third, the truth of the Riemann
hypothesis must not be directly treated as completion of the zero-reference construction;
the validity of O-L3b does not automatically supply the zero-reference construction clause
of O-L3. Fourth, the zero side enters as the output side in the explicit-formula translation
of Section 4, not as a construction input of H in Section 3; the zero coordinate of MC2
appears only once in the capacity of calibration and does not enter the construction chain.
38


<!-- page 39 -->

7.3
Overall Status of the Closure Series and Outstanding Ac-
counts
Volume L1 closes the algebraic layer of the carrier debt. Its registration content includes
chain-complex axioms, homology computation, multiplicative-structure connection, val-
uation shadow and direct-sum decomposition, and finite-window implementation consis-
tency. The algebraic-layer conclusions of Volume L1 do not depend on the O-L3b status
of Volume L3.
Volume L2 closes the member-layer equivalence debt in the mode of falsification-to-
asset. Its closure form is split closure: the generation side is closed under Assumption
F; the S3 side is unconditionally negated by an explicit object; the S2 side is retained
as a conditional proposition and entered as outstanding account A-O2-1. The closure of
Volume L2 does not depend on the closure of O-L3a in Volume L3, nor on the positivity
proof of O-L3b.
Volume L3 completes the parallel closure of the independent spectral landing O-L3a.
The closure credentials of O-L3a are Theorem 3.1 of Section 3, the finite-window readings
of MC1 and MC2 in Section 6, and the object-type re-registration in Section 5. The
closure of O-L3a does not constitute an overall closure of O-L3.
The two core outstanding accounts are as follows. A-O2-1: Estermann witness self-
sufficiency verification, blocking level, blocking only T3b of Volume L2, and not blocking
the parallel closure of O-L3a or the retained registration of O-L3b. O-L3b: millennium-
level open node, no deadline set, with credential coordinates Theorem 4.1 of Section 4
and Theorem 5.4 of Section 5. S-1 is registered with the status line as a conditional
small debt: a general proof or literature anchor for non-unit class members σa ≥1,
effective only when Volume L2 adopts the case-splitting route and does not adopt the
standard-fact reading; it does not block the registration of O-L3a and O-L3b.
The series is registered according to the discipline of closing only and not proliferating.
The remaining debt coordinates have become explicit: O-L3b lies on the Weil positivity
side; A-O2-1 lies on the S2-side conditional proposition of Volume L2; S-1 lies on the
case-splitting route of Volume L2. The above coordinates are handed over to external
review and open-node registration.
7.4
Conditional Boundaries of the Adjudication
Weakable conditions are as follows. The presentation of O-L3a may be chosen between
the simplified model and the Bost–Connes version, provided that the spectral data are
{log n} and the trace identity holds for Re s > 1; this choice does not change the object-
type re-registration. The test-function class M of O-L3b may be chosen between the even
Schwartz class and the even compactly supported smooth class, provided that the three
terms converge, the explicit formula holds, and f ∗f ∗is closed; this choice does not change
the equivalence of the positivity criterion, but the normalization must be registered item
by item. The proof of A-O2-1 may be chosen between a sufficiency proof for Criterion S
and a checkable literature anchor, provided that the coordinates are reviewable. S-1 may
be chosen between an independent certificate page and a standard-fact reading, but the
effective condition must be inlined.
Non-weakable conditions are as follows. O-L3b must be fixed as the Weil positivity
form and must not be replaced by formal spectral consistency O-L3b form. O-L3a must
not be registered as a closed part or component of O-L3; O-L3a is a parallel asset. O-L3
39


<!-- page 40 -->

as a whole must not be registered as strictly logically equivalent to O-L3b; only open-
weight equivalence may be registered. The zero-reference qualification of O-L3a must
not be borne by the Hadamard product alone; the load-bearing wall is the functional-
equation route. The unbounded self-adjoint type of H and the trace-class compactness of
e−sH must not be merged; semigroup compactness does not imply operator compactness.
The spectral-diagram conversion gap must not be upgraded into a nonexistence theorem.
Machine-check readings must not be reverse-upgraded into an O-L3b positivity proof or
a proof of the Riemann hypothesis.
7.5
Prudent Assessment and Risk Boundaries
The parts that certainly hold are as follows. The coding of volume numbers and debt
numbers has been separated: Volume L1, Volume L2, Volume L3 and O-L3, O-L3a,
O-L3b are not mixed. O-L3 cannot be closed as a whole. O-L3a is a parallel closure,
not a closed part of O-L3. O-L3b is retained as an L4 open node. The open weight
of O-L3 is equivalent to O-L3b, while O-L3 as a whole is not strictly equivalent to O-
L3b. The object type of O-L3a is an unbounded self-adjoint operator and its trace-class
exponential semigroup, not a compact operator A. The spectral-diagram conversion gap
has been registered as the fourth coordinate of the obstacle map in Section 4. Among
the above conclusions, coding separation and status registration are registration-layer
conclusions; object type and spectral-diagram difference are strict conclusions of Lemma
5.3 of Section 5; open-weight equivalence depends on the equivalence of the Weil criterion
in premise P.
The parts to be verified or depending on premises are as follows. The positivity of
O-L3b itself is unproved; the fixation of M is incomplete; the trace-class property of
τ Λ
f on M has not been verified item by item; the alignment of constant terms between
the Archimedean side and the zero side is incomplete; the spectral-diagram conversion
functor with no zero input is not registered; the complete item-by-item review of the
zero-reference qualification of O-L3a under the functional-equation route is undertaken
by Section 3, and its self-sufficiency depends on standard facts of the functional equation;
A-O2-1 is not closed; S-1 is effective only under a specific route. The above parts are
not closed in this section and are registered as L4 open nodes or subsequent-review
coordinates.
The main risks are as follows. First, coding-mixing risk: mixing Volume L1, Volume
L2, Volume L3 with O-L3a and O-L3b will make status lines untraceable. Second, overall-
equality risk: writing “open weight equivalent to O-L3b” as “O-L3 strictly equivalent to
O-L3b” will conflict with the reverse gap in Lemma 5.2 of Section 5. Third, parallel-asset
misreading risk: registering O-L3a as a closed part of O-L3 will conceal the object-type
and spectral-diagram conversion gaps. Fourth, empty-reading risk: reading O-L3b as
formal spectral consistency will make the positivity criterion automatically hold and
lose equivalence. Fifth, circularity risk: treating the truth of the Riemann hypothesis
directly as completion of the zero-reference construction, or treating the zero side as a
construction input of H, will turn the bridge of O-L3b into a restatement of an identity.
Sixth, gap-upgrading risk: writing “the conversion functor is currently unregistered” as
“conversion is impossible” will upgrade a registration gap into a nonexistence theorem.
Seventh, premise-omission risk: after removing the literature equivalence of the Weil
criterion, “open weight equivalent to O-L3b” cannot hold, and only “open weight lies
40


<!-- page 41 -->

on the positivity-criterion side” can be registered; after removing the functional-equation
route of Section 3, the zero-reference qualification of O-L3a cannot be borne by the
Hadamard product alone.
The prudent conclusion of this section is: the adjudication form of O-L3 is “cannot
be closed as a whole; the open weight is re-registered as O-L3b; O-L3a is parallel closed;
O-L3b is retained as an L4 open node.” This adjudication does not change mathematical
truth; it only fixes debt coordinates and closure modes. Re-registration is itself an asset:
the position of the open weight is fixed, and the parallel asset and the open node are
registered separately; this position does not move forward because of the closure of O-
L3a, nor is the zero-reference construction clause automatically supplied by the truth of
the Riemann hypothesis.
8
Transfer Chain Registration and Registration Lock
8.1
Registration Objects and Registration Discipline
This section completes two registrations, both at the registration layer; it introduces no
new mathematical content and changes no proof responsibility of any theorem. First,
the bidirectional operationalized registration of the series transfer chain: consumption
registration (8.2) registers the deliverables that this volume receives from Volume L1
and Volume L2 together with their consumption points, and delivery registration (8.3)
registers the deliverables that this volume hands over to external review and L4. This
double-table paradigm inherits the consumption/delivery double-table discipline of Vol-
ume L1 Section 7.4 and the interface-description discipline of Volume L2 Appendix G;
the prose-level handover in Section 7.3 and Appendix E.6 of this volume is upgraded by
this section into operationalized double tables, and where the original registered content
agrees with this section it is not repeated, while where it disagrees this section prevails.
Second, the locking of the full-text registration items (8.4): the four registrations of sym-
bol conventions, normalization conventions, precision hierarchy, and cross-references are
consolidated into a lock table, and after locking any rewrite must synchronize the whole
table.
This section obeys a three-layer discipline: proof layer, registration layer, and open
nodes do not upgrade each other. All registrations in this section only fix coordinates
and responsibility boundaries; they do not prove any mathematical proposition and do
not close any open node.
41


<!-- page 42 -->

8.2
Consumption Registration (from Volume L1 and Volume
L2)
Previous-Volume
Deliverable
Operational
Form
Consumption Point
in This Volume
Status
Volume L1: four coordinates of the
registration dictionary (source side /
member-layer boundary / residue /
cohomology notation)
Coordinate template and naming
discipline for the four obstacle-map
coordinates
2.6, 4.5 (spectral rigidity,
statistics–coordinate distinction,
circularity risk, spectral-diagram
conversion gap)
Consumed at
coordinate
level;
coordinates
rewritten in
this volume’s
form
Volume L1: layer discipline (proof layer /
structural-layer reading / open nodes do not
upgrade each other)
Three-layer annotation and
reading discipline
The “prudent assessment”
subsections and
applicable-boundary paragraphs
throughout this volume
Inherited as
internal
discipline of
this volume
Volume L1: ledger discipline (historical tables
are not silently rewritten; new readings enter
new tables; machine checks do not bear
proof; machine checks disclosed before the
main text)
Ledger-discipline clauses
6.4, Appendix A.1
Inherited
Volume L1: D6 symbol registration (Fourier
transform convention and inversion
normalization)
Cross-volume lock reference for the
normalization convention table
4.3 normalization convention table
(Fourier convention item)
Lock reference;
no cross-volume
drift
Volume L2: T3a (non-recoverability on the
S3 side; member-layer conditions do not
imply an explicit negation of S3)
Coordinate context for the fact
that continuation-side information
cannot be self-generated from
generation-side data
2.1 premise P , 3.4 (the
functional-equation route bears the
continuation layer)
Coordinate-
level
consumption
Volume L2: S3 rigidity-layer positioning
Coordinate context for the open
weight of O-L3b
7.2 step four (retained as an L4
open node)
Coordinate-
level
consumption
Volume L2: formalization boundary of
Assumption F (Volume L2 Appendix C)
Disciplinary reference for
computability clauses
3.8 reviewable algorithm
description
Coordinate-
level
consumption
Volume L2: W0 explicit construction and
zero argument
Paradigm reference for explicit
objects bearing falsification and
criterion design excluding
pseudo-witnesses
6.3 step four (pseudo-witness
exclusion)
Paradigm
reference
Table 2: Consumption registration from Volume L1 and Volume L2.
The boundary statements are as follows. First, the proof chain of O-L3a in this volume
(3.2 to 3.5) does not operationally invoke any theorem of Volume L1 or Volume L2; this
volume’s consumption of the previous volumes is limited to the three layers of coordinates,
discipline, and paradigm, and does not consume proof content. This is the symmetric face
of the series discipline “close only, do not proliferate”: the algebraic-layer conclusions of
Volume L1 do not depend on the O-L3b status of this volume (7.3), and the independence
of this volume’s construction also does not depend on a transfer of proof burden from the
previous volumes—according to the discipline of Volume L1 Section 7.4 registration note
one, the proof burden of the previous volumes does not transfer along the transfer chain.
Second, transfer-chain breakage-risk registration: there is no operationalized dependence
between the core construction of this volume and the theorems of the previous volumes;
if in the future L4 needs to use the theorems of this volume as input, it must cite item by
item according to the coordinates of the delivery registration table in 8.3 and must not
cite unregistered paraphrases; when citing the strong assertion clauses of this volume,
their premise coordinates must be cited together (governance discipline see Appendix
E.1). Third, this volume only cites and does not modify the appendices of Volume L1
and Volume L2; the citation coordinates have been registered in Appendix E.6 and E.7.
Fourth, recipient-constraint registration: when this volume cites the strong assertion
clauses of Volume L2, it obeys the recipient constraints already entered as outstanding
accounts in Volume L2 Appendix G.2—citing T3a must not be expanded into a universal
negation on the S2 side; the witness template in Volume L2 Appendix B must not be
42


<!-- page 43 -->

cited as an already existing natural-boundary witness; citations must carry their premise
coordinates. The consumption points in Table 8.2 of this volume have been restricted
item by item to the coordinate level and the paradigm level according to these constraints.
8.3
Delivery Registration (to External Review and L4)
Deliverable of
This Volume
Operational
Form
Recipient and
Consumption Point
Status
O-L3a parallel-closure
credentials
Theorem 3.1 + registered readings of
MC1/MC2 in Section 6 + object-type
re-registration in Lemma 5.3
L4; external review
Delivered
Debt re-registration
credentials
Theorem 5.4 + step-by-step registration in
Section 7 adjudication record
External review
Delivered
Precise statement of
O-L3b
Appendix D.6 (including the 4.3
normalization convention table)
L4
Delivered; standby
coordinate until M is
fixed
Absent-item restart
package
Appendix E.2 to E.5 (calibration anchor list,
rerun steps, acceptance criteria)
L4
Delivered; absence
blocks no theorem
Outstanding-account
master table
Appendix E.1 (L2, A-O2-1, S-1, O-L3a,
O-L3b)
Subsequent volumes of
the series
Delivered
Registration lock table
8.4 (symbols, normalization, precision
hierarchy, cross-references, standby items,
literature-anchor boundary)
Subsequent volumes of
the series
Effective in this
section
Table 3: Delivery registration to external review and L4.
Transfer boundary: the deliverables of this volume are all at the coordinate level or the
certificate level and do not constitute any advance payment of conclusions of subsequent
volumes; when subsequent volumes cite this volume, they execute according to items two
and four of the boundary statements in 8.2.
8.4
Registration Lock Table
Lock one (symbols). ρ refers exclusively to nontrivial zeros; the reciprocal spectral el-
ement is written 1/ρ, and the identity designation of the element is written ιρ := 1/ρ.
σ refers exclusively to operator spectrum; the critical-line coordinate is always written
Re s = 1/2. δ refers exclusively to the truncation error δN(s). ψ refers only to Γ′/Γ,
and appears only in Appendix E.3. Lock positions: 2.1 symbol conventions, 6.1 symbol
fixation, 4.5 fourth coordinate. Subsequent sections must not introduce usages conflicting
with the lock; if a new symbol must be introduced in the future, it must enter a new
table for registration and must not rewrite this lock.
Lock two (normalization). Test functions are taken in the even class; the relation
between the prime-side symmetric sum and τ Λ
f is fixed as
∑︂
n
Λ(n)
√n
[︁
f(log n) + f(−log n)
]︁
= 2τ Λ
f ,
and the factor 2 enters the translation step; the constant term and normalization term
C(f) are merged as a whole into A(f), with W := P + A; the Fourier transform is taken
as
ˆ︁f(y) =
∫︂
f(x)e−ixy dx,
43


<!-- page 44 -->

and the inversion contains 1/(2π), consistent with the D6 registration in Volume L1
Section 7.2.5. Lock positions: 4.3 normalization convention table, Appendix D.3 to D.4.
Before M is fixed, this lock is a registration convention; when M is fixed, review item by
item and register the review results.
Lock three (precision hierarchy). The s = 4 cross-reading of MC1 is reproducible in
an arbitrary-precision environment (at least 17 significant digits), while double precision
cannot reach it; criterion comparison uses only registered high-precision readings and their
precision hierarchy, and coarse rounded readings do not participate in comparison. Lock
positions: 6.1 boundary item four, 6.2 step four, 6.6 non-weakable conditions, Appendix
A.1 ledger-discipline item five, A.2 cross-reading paragraph. Any rerun must follow the
hierarchy; new readings enter new tables.
Lock four (cross-lock of the three conditions on M).
The three conditions on M
(the three terms converge separately, the explicit formula holds, and f ∗f ∗is closed) are
mutually locked in the status lines at 4.2 condition three, Appendix D.5, and Appendix
E.1 governance-discipline item three; rewriting any one place requires synchronization of
all three places. Lock position: the registration lock sentence at the end of 4.2.
Lock five (standby items). The trace-class condition for τ Λ
f (decay or support condition
on f) is given item by item as M is fixed, and is currently in standby state and does not
constitute a premise of any theorem; the constant-level numerical verification of the Weil
functional is registered as an absent item, and restart is executed according to Appendix
E.3 to E.5; absence does not block the conclusions of Section 3, Section 4, and Section 5.
Lock positions: 4.3 applicable-boundary item one, Appendix D.4, E.2.
Lock six (literature-anchor boundary). The Bost–Connes version is a presentation
choice for the same spectral data, and the item-by-item review of its KMS-state struc-
ture does not enter the proof responsibility of this volume (3.3 has registered that its
construction input contains no zero data and that its symmetry corresponds to the arith-
metic of the ideal class group); the proof chain of this volume uses only the simplified
model. If the Bost–Connes version is used as a load-bearing element in the future, its
KMS-state structure review must be separately entered into the ledger and must not be
cited directly. Lock positions: 3.3, 8.2.
8.5
Debt Coordinate Update
Relative to the outstanding-account master table in Appendix E.1, this section neither
adds nor changes any outstanding-account number or status: O-L3b remains an L4 open
node; A-O2-1 remains at blocking level, blocking only T3b of Volume L2 and not blocking
any registration in this volume; S-1 remains a conditional small debt registered with the
status line. This section adds two registration coordinates: the transfer-chain registration
(8.2, 8.3) is closed, and the registration lock table (8.4) is effective. The series status line
of this volume is updated with this section as follows: O-L3a parallel closed; O-L3b, A-O2-
1, and S-1 entered as outstanding accounts with coordinates made explicit; bidirectional
transfer-chain registration closed, six registration locks effective; handed over to external
review.
44


<!-- page 45 -->

9
Conclusion
9.1
The Honest Form of the Leverage
The honest form of the Hilbert–P´olya-type leverage is fixed in this article: an indepen-
dent construction can land, and the spectral zeta route gives an operator that does not
refer to zero data together with its trace identity in the convergence half-plane; but the
output of the construction is the zeta function itself, and zeros are read out as output
from continuation; turning zeros into input is precisely the conjecture, and the operator-
theoretic form of the conjecture is Weil functional positivity. The fixation of this form
does not depend on the truth value of the Riemann hypothesis, nor does it treat the
closure of O-L3a as progress on O-L3b.
9.2
Debt Re-Registration and Parallel Assets
The original debt, through fidelity accounting, is proved to have all its weight on the
Weil positivity side; the spectral zeta landing is independently closed as a parallel asset.
The original debt obtains honest coordinates in the form of “re-registration” rather than
“decomposition”—re-registration is itself an asset, and the bridge is a legacy. Here “all
its weight” means: under the fixed premise P, the part of O-L3 that is equivalent to
the Riemann hypothesis, namely the positivity-criterion part, is borne by O-L3b; the
zero-reference construction clause and the compact-operator object-type clause of O-L3
are not retroactively supplied by O-L3b. Here “parallel asset” means: O-L3a delivers an
unbounded self-adjoint operator H and its trace-class exponential semigroup for Re s > 1,
not the compact-operator object of O-L3; the closure of O-L3a does not constitute a
sufficient or necessary advance on O-L3, but only the landing of a formal premise of the
Hilbert–P´olya program.
The precise content of the re-registration is as follows. First, O-L3 cannot be closed
as a whole. Second, O-L3a is a parallel closure, not a closed part of O-L3. Third, O-L3b
is retained as an L4 open node. Fourth, the open weight of O-L3 is equivalent to O-L3b,
but O-L3 as a whole is not strictly logically equivalent to O-L3b. Fifth, the spectral-
diagram conversion gap is the fourth coordinate of the obstacle map in Section 4, and is
a registration gap rather than a nonexistence theorem. Sixth, machine-check readings do
not bear proof, and neither MC1 nor MC2 advances O-L3b.
9.3
The Precise Position of the Bridge
The bridge form of O-L3b is fixed as the Weil positivity proposition: for a suitable test-
function class M, W(f ∗f ∗) ≥0 holds for all f ∈M. The weighted trace functional
τ Λ
f = Tr(MΛf(H)) bears the operatorization of the prime side; the relation between the
prime side and τ Λ
f is fixed according to the normalization convention table (factor 2, C(f)
merged into A(f), even class, Fourier convention consistent with the D6 registration in
Volume L1 Section 7.2.5); the explicit formula enters as input connecting the Archimedean
side and the zero side; the zero side is the output side and is not a construction input
of H. This bridge converts the construction problem into a well-defined positivity-proof
problem, but it does not register positivity as already established. The final fixation of
45


<!-- page 46 -->

M, the trace-class property of τ Λ
f on M, the item-by-item alignment of constant terms
and normalization, and the positivity proof itself all belong to the L4 work scope. The
position of the bridge does not move forward because of the closure of O-L3a.
9.4
Status of the Closure Series and Transfer-Chain Registra-
tion
The closure series has now completed its disciplinary mission: of the three layers of carrier
debt registered in the number-theoretic layer, two layers have been closed and one layer
is deposited in the correct posture. Volume L1 closes the algebraic layer of the carrier
debt; Volume L2 closes the member-layer equivalence debt in the form of split closure,
with its S2 side retained as a conditional proposition and entered as outstanding account
A-O2-1; Volume L3 completes the parallel closure of the independent spectral landing,
with O-L3b retained as a millennium-level open node. S-1 is registered with the status
line as a conditional small debt, effective only when Volume L2 adopts the case-splitting
route and does not adopt the standard-fact reading. All the above statuses inline their
premise coordinates and do not state “closed” or “unconditional” bare.
The handover of this volume to the series is closed by the operationalized double-table
registration in Section 8: consumption registration (8.2) fixes the coordinate-, discipline-,
and paradigm-layer deliverables that this volume receives from Volume L1 and Volume
L2, and declares that the proof chain of this volume has zero operationalized invocation
of previous-volume theorems—this is the symmetric face of the discipline “close only, do
not proliferate,” and the proof burden of previous volumes does not transfer along the
transfer chain; delivery registration (8.3) fixes the six credential coordinates that this
volume hands over to external review and L4. The six items of the registration lock
table (8.4) are effective: symbol conventions (ρ, ιρ, σ, δ, ψ), normalization conventions,
precision hierarchy (the s = 4 cross-reading of MC1 is reproducible at arbitrary precision
with at least 17 digits, while double precision cannot reach it), cross-lock of the three
conditions on M, standby-item boundary, and Bost–Connes literature-anchor boundary.
When subsequent volumes cite the strong assertion clauses of this volume, they must cite
the premise coordinates together; any rerun and new reading enter new tables according
to ledger discipline.
9.5
Prudent Assessment and Risk Boundaries
The parts that certainly hold are as follows. O-L3 cannot be closed as a whole. O-L3a is
a parallel asset, not a closed part of O-L3. O-L3b is an L4 open node. The open weight of
O-L3 is equivalent to O-L3b, while O-L3 as a whole is not strictly equivalent to O-L3b. O-
L3a delivers an unbounded self-adjoint operator and its trace-class exponential semigroup,
not a compact operator A. The spectral-diagram conversion gap has been registered as
the fourth coordinate of the obstacle map. Bidirectional transfer-chain registration is
closed, and the six registration locks are effective. Among the above conclusions, status
registration is the registration-logical conclusion of Section 5, Section 7, and Section 8;
object type and spectral-diagram difference are strict operator-theoretic conclusions of
Lemma 5.3 of Section 5; open-weight equivalence depends on the literature equivalence
of the Weil criterion in premise P.
46


<!-- page 47 -->

The parts to be verified or depending on premises are as follows. The positivity of
O-L3b is unproved. M is not fixed. The trace-class property of τ Λ
f on M has not been
verified item by item. The alignment of constant terms between the Archimedean side
and the zero side is incomplete. The spectral-diagram conversion functor with no zero
input is not registered; its existence is unproved, and its nonexistence is also unproved.
The zero-reference qualification of O-L3a depends on the functional-equation route, and
the Hadamard product appears only as output after continuation. A-O2-1 is not closed.
The above parts are not closed in this section and are registered as L4 open nodes or
subsequent-review coordinates.
The main risks are as follows. First, overall-equality risk: writing “open weight equiv-
alent to O-L3b” as “O-L3 strictly equivalent to O-L3b” will conflict with the reverse gap
in Lemma 5.2 of Section 5. Second, parallel-asset misreading risk: registering O-L3a
as a closed part of O-L3 will conceal the object-type and spectral-diagram conversion
gaps. Third, empty-reading risk: reading O-L3b as formal spectral consistency will make
the positivity criterion automatically hold and lose equivalence. Fourth, circularity risk:
treating the truth of the Riemann hypothesis directly as completion of the zero-reference
construction, or treating the zero side as a construction input of H, will turn the bridge
of O-L3b into a restatement of an identity. Fifth, gap-upgrading risk: writing “the con-
version functor is currently unregistered” as “conversion is impossible” will upgrade a
registration gap into a nonexistence theorem. Sixth, machine-check upgrading risk: mis-
reading the passing of MC1 or MC2 as an O-L3b positivity proof or a proof of the Riemann
hypothesis will cross the responsibility boundary of the machine-check protocol. Seventh,
lock-drift risk: if a single rewrite of symbols, normalization, or precision hierarchy is not
synchronized with the lock table in Section 8, cross-section citations will drift; the lock
table requires whole-table synchronized rewriting. Eighth, transfer-chain misreading risk:
misreading this volume’s coordinate-level consumption of previous volumes as theorem-
level dependence, or misreading the deliverables of this volume as advance payment of
conclusions of subsequent volumes, violates the boundary statements of Section 8.
The prudent conclusion of this section is: the re-registration of the original debt does
not turn the millennium problem into a proved proposition, but separates the coordinates
of the “construction task” and the “positivity criterion,” so that the open weight of O-L3
obtains a reviewable position. The spectral zeta landing is independently closed as a
parallel asset; the bridge is handed over as a legacy to an L4 open node; the transfer
chain and registration locks are handed over as disciplinary assets to subsequent volumes
of the series. Re-registration is itself an asset, and the bridge is a legacy.
Remark
The translation of this article was done by DeepSeek, and the mathematical modeling
and the literature review of this article were assisted by DeepSeek.
47


<!-- page 48 -->

References
[1] Hilbert, David, and George P´olya. Unpublished correspondence, 1910s. Survey an-
chor: Odlyzko, Andrew M. “The 1022-nd Zero of the Riemann Zeta Function.” In
Dynamical, Spectral, and Arithmetic Zeta Functions, edited by Michel L. Lapidus
and Machiel van Frankenhuysen, 139–144. Contemporary Mathematics 290. Provi-
dence, RI: American Mathematical Society, 2001.
[2] Bost, Jean-Benoˆıt, and Alain Connes. “Hecke Algebras, Type III Factors and Phase
Transitions with Spontaneous Symmetry Breaking in Number Theory.” Selecta
Mathematica, New Series 1, no. 3 (1995): 411–457. https://doi.org/10.1007/
BF01589495.
[3] Weil, Andr´e. “Sur les ‘formules explicites’ de la th´eorie des nombres premiers.”
Communications du S´eminaire Math´ematique de l’Universit´e de Lund, Tome
Suppl´ementaire (1952): 252–265.
[4] Hadamard, Jacques. “´Etude sur les propri´et´es des fonctions enti`eres et en partic-
ulier d’une fonction consid´er´ee par Riemann.” Journal de Math´ematiques Pures et
Appliqu´ees, 4e s´erie, 9 (1893): 171–215.
[5] Connes, Alain. “Trace Formula in Noncommutative Geometry and the Zeros of the
Riemann Zeta Function.” Selecta Mathematica, New Series 5, no. 1 (1999): 29–106.
https://doi.org/10.1007/s000290050042.
[6] Bombieri, Enrico. “Problems of the Millennium: The Riemann Hypothesis.” Clay
Mathematics Institute, 2000. https://www.claymath.org/wp-content/uploads/
2022/06/riemann.pdf.
[7] Guinand, A. P. “A Summation Formula in the Theory of Prime Numbers.” Pro-
ceedings of the London Mathematical Society, 2nd ser., 50 (1948): 107–119. https:
//doi.org/10.1112/plms/s2-50.2.107.
[8] Berry, Michael V., and Jonathan P. Keating. “H = xp and the Riemann Zeros.” In
Supersymmetry and Trace Formulae: Chaos and Disorder, edited by Igor V. Lerner,
Jonathan P. Keating, and David E. Khmelnitskii, 355–367. NATO ASI Series B:
Physics 370. New York: Kluwer Academic/Plenum, 1999.
[9] Titchmarsh, Edward C. The Theory of the Riemann Zeta-Function. 2nd ed., revised
by D. R. Heath-Brown. Oxford: Clarendon Press; New York: Oxford University
Press, 1986.
[10] von Mangoldt, Hans. “Zu Riemanns Abhandlung ‘¨Uber die Anzahl der Primzahlen
unter einer gegebenen Gr¨osse’.” Journal f¨ur die reine und angewandte Mathematik
114 (1895): 255–305. https://doi.org/10.1515/crll.1895.114.255.
[11] Hadamard, Jacques. “Sur la distribution des z´eros de la fonction ζ(s) et ses
cons´equences arithm´etiques.” Bulletin de la Soci´et´e Math´ematique de France 24
(1896): 199–220. https://doi.org/10.24033/bsmf.545.
[12] de la Vall´ee Poussin, Charles-Jean. “Recherches analytiques sur la th´eorie des nom-
bres premiers.” Annales de la Soci´et´e Scientifique de Bruxelles 20, deuxi`eme partie
(1896): 183–256.
48


<!-- page 49 -->

[13] Selberg, Atle. “Old and New Conjectures and Results about a Class of Dirichlet Se-
ries.” In Proceedings of the Amalfi Conference on Analytic Number Theory (Maiori,
1989), edited by Enrico Bombieri, Alberto Perelli, Salvatore Salerno, and Umberto
Zannier, 367–385. Salerno: Universit`a di Salerno, 1992.
[14] Kaczorowski, Jerzy, and Alberto Perelli. “The Selberg Class: A Survey.” In Number
Theory in Progress, vol. 2, Elementary and Analytic Theory of Numbers, edited by
K´alm´an Gy˝ory, Henryk Iwaniec, and Jerzy Urbanowicz, 953–992. Berlin: de Gruyter,
1999.
[15] Deninger, Christopher. “Some Analogies Between Number Theory and Dynamical
Systems on Foliated Spaces.” Documenta Mathematica, Extra Volume ICM I (1998):
163–186.
[16] Lichtenbaum, Stephen. “The Weil-´etale Topology on Schemes over Finite Fields.”
Compositio Mathematica 141, no. 3 (2005): 689–702. https://doi.org/10.1112/
S0010437X04001150.
[17] Zhou, Changzheng, and Ziqing Zhou. “The Ladder of Truncation A: A Unified Cri-
terion for Hard Truncation, Soft Truncation, and Meta-Truncation.” Zenodo, 2026.
[18] Zhou, Changzheng, and Ziqing Zhou. “The Ladder of Truncation B: The Paradigm
of Algebraic Hard Truncation.” Zenodo, 2026.
[19] Zhou, Changzheng, and Ziqing Zhou. “The Ladder of Truncation C: Spectral Gap
Preservation and Regularity Boundaries.” Zenodo, 2026.
[20] Zhou, Changzheng, and Ziqing Zhou. “The Ladder of Truncation D: An Introductory
Anatomy of Geometric Soft Truncation.” Zenodo, 2026.
[21] Zhou, Changzheng, and Ziqing Zhou. “The Ladder of Truncation E: Bookkeeping Re-
calculation of the Four-Dimensional Kakeya Combinatorial Ceiling.” Zenodo, 2026.
[22] Zhou, Changzheng, and Ziqing Zhou. “The Ladder of Truncation F: Meta Truncation
and the Three-Layer Rigid Architecture.” Zenodo, 2026.
[23] Zhou, Changzheng, and Ziqing Zhou. “The Ladder of Truncation G: Categorical
Unification.” Zenodo, 2026.
[24] Zhou, Changzheng, and Ziqing Zhou. “The Ladder of Truncation H: Residue as
Boundary.” Zenodo, 2026.
[25] Zhou, Changzheng, and Ziqing Zhou. “The Ladder of Truncation I: Application
Landscape and Open Boundaries.” Zenodo, 2026.
[26] Zhou, Changzheng, and Ziqing Zhou. “The Ladder of Truncation J: Failure of Injec-
tivity at the Budget Crossing.” Zenodo, 2026.
[27] Zhou, Changzheng, and Ziqing Zhou. “The Ladder of Truncation K: Adjoint Con-
struction of Coalescence and Splitting.” Zenodo, 2026.
[28] Zhou, Changzheng, and Ziqing Zhou. “The Ladder of Truncation L: The Riemann
Hypothesis as a Truncation Coordinate at the Number-Theoretic Layer.” Zenodo,
2026.
49


<!-- page 50 -->

[29] Zhou, Changzheng, and Ziqing Zhou. “The Ladder of Truncation M: Condi-
tional Bidirectional Theorem for Spectral Gap Closure and Singularity Formation—
Characteristic Transport Network Criterion for the Burgers Equation.” Zenodo,
2026. https://doi.org/10.5281/zenodo.23250760.
[30] Zhou, Changzheng, and Ziqing Zhou. “The Ladder of Truncation O: The Certified
Value of the Four-Dimensional Kakeya Second-Order Cauchy–Schwarz Bookkeeping
Is Exactly Two, and the Calibration of the Necessity of Third-Order Data.” Zenodo,
2026. https://doi.org/10.5281/zenodo.23258251.
[31] Zhou, Changzheng, and Ziqing Zhou. “The Ladder of Truncation P: Precision Loss of
Coarse-Grained Readings—Spectral Leakage Theorems for Markov Chain Aggrega-
tion and the Second-Order Certification Ceiling of Geometric Bookkeeping.” Zenodo,
2026. https://doi.org/10.5281/zenodo.23631561.
[32] Zhou, Changzheng, and Ziqing Zhou. “The Ladder of Truncation Q: Perturbation
Series as Truncation Coordinates—Spectral Relocation of Dyson Divergence and the
Fiber Ledger.” Zenodo, 2026. https://doi.org/10.5281/zenodo.23634736.
[33] Zhou, Changzheng, and Ziqing Zhou. “The Ladder of Truncation L1: Triangulated
Realization of Cohomological Carriers—Euler-Factor Defect Chain Complex.” Zen-
odo, 2026. https://doi.org/10.5281/zenodo.23824814.
[34] Zhou, Changzheng, and Ziqing Zhou. “The Ladder of Truncation L2: Generation-
Side Identity and Extension-Side Rupture—A Split Adjudication of the Member-
Layer Criterion and the Selberg Axiom System.” Zenodo, 2026. https://doi.org/
10.5281/zenodo.23827827.
Appendix A: Complete Machine-Check Record and
Reproducible Readings
A.1 Registration Scope and Ledger Discipline
This appendix is the base ledger of the machine-check protocol in Section 6. The main
text of Section 6 is a summary registration; this appendix is the complete readings and
event registration. Where the two disagree, this appendix prevails and triggers a ledger
correction; but the base ledger itself does not bear proof and does not upgrade finite-
window readings into theorems. The construction proof of O-L3a in Section 3, the bridge
form of O-L3b in Section 4, and the debt re-registration in Section 5 are all borne by the
corresponding sections; the readings in this appendix do not replace the above proofs.
This appendix fixes the following ledger discipline. First, historical tables are not
silently rewritten; new readings enter new tables, and old tables retain traces of mis-
match. Second, reading-correction events and criterion-design-error events are registered
separately and are not mixed as mathematical residuals. Third, the full-precision coordi-
nate of the anchor, the calibration identity of the zero, and the evaluation expression are
50


<!-- page 51 -->

registered consistently. Fourth, machine-check readings do not bear proof; MC1 does not
prove continuation, MC2 does not prove the Riemann hypothesis, and neither MC1 nor
MC2 advances O-L3b. Fifth, criterion comparison uses registered high-precision readings
and their precision hierarchy (see 6.2 step four: the s = 4 cross-reading must be repro-
ducible at arbitrary precision with at least 17 significant digits, while double precision
cannot reach it), and coarse rounded readings are not used as substitutes.
The symbols are fixed as follows. SN(s) = ∑︁N
n=1 n−s. δN(s) = |ζ(s) −SN(s)|. The
strict tail upper bound is UN(s) =
∫︁∞
N x−s dx = N 1−s/(s−1), for s > 1. The full-precision
coordinate of the MC2 anchor is denoted t1 = 14.13472514173469 . . ..
A.2 Criterion MC1: Certified Convergence of the Spectral Zeta
The object is the exponential-semigroup truncation of Hen = (log n)en. For Re s > 1,
e−sHen = n−sen, and the truncated trace is SN(s) = ∑︁N
n=1 n−s. The criterion is δN(s) <
UN(s).
Six-point readings at s = 2. Take N = 100, 500, 1000, 5000, 10000, 50000. The regis-
tration is as follows. For N = 100, δN(2) = 9.9501666633 × 10−3, UN(2) = 1.000 × 10−2,
pass. For N = 500, δN(2) = 1.9980013333 × 10−3, UN(2) = 2.000 × 10−3, pass. For
N = 1000, δN(2) = 9.9950016667 × 10−4, UN(2) = 1.000 × 10−3, pass.
For N =
5000, δN(2) = 1.9998000133 × 10−4, UN(2) = 2.000 × 10−4, pass.
For N = 10000,
δN(2) = 9.9995000167 × 10−5, UN(2) = 1.000 × 10−4, pass. For N = 50000, δN(2) =
1.9999800001 × 10−5, UN(2) = 2.000 × 10−5, pass. All six points satisfy δN(2) < 1/N.
The ratio of δN(2) to 1/N converges stably to 1, consistent with the first-order tail prin-
cipal part of ζ(2) −SN(2) = 1/N −1/(2N 2) + O(N −3).
The s = 4 cross-reading.
Take N = 20000.
Then UN(4) = 1/(3N 3) = 1/(3 ×
8 × 1012) = 4.166666 . . . × 10−14. The registered deviation is δN(4) = 4.16635 × 10−14.
Comparison gives δN(4) < UN(4), so the criterion passes; the margin is about 3.1×10−18.
Here the registered high-precision reading and its precision hierarchy are recorded: the
reading is evaluated in an arbitrary-precision environment (at least 17 significant digits),
and double precision is not reproducible (the double-precision absolute error limit is about
1.2×10−16, higher than the margin 3.1×10−18); coarse readings such as “4.2×10−14” do
not participate in comparison. If 4.16635 × 10−14 is coarsely rounded to two significant
digits, one obtains 4.2×10−14, which appears not less than 4.16667×10−14; but criterion
comparison is based on the registered high-precision reading, not the coarse reading.
The reading-correction event is registered as follows. The original registration had a
mismatch between N and the upper-bound exponent: for N = 2000, UN(4) = 4.1667 ×
10−11, which does not match a reading of order 10−14; the parameter point correspond-
ing to a reading of order 10−14 is N = 20000. The event is characterized as a ledger-
registration-layer event, not a mathematical residual. The precise reading enters a new
table as N = 20000, δN(4) = 4.16635 × 10−14, UN(4) = 4.16667 × 10−14. This event
is registered in parallel with the criterion-design-error event in Appendix B.5, and the
two have different layers: this event is a parameter mismatch between reading and upper
bound, while the B.5 event is a design error in the witness method of the criterion.
Decision boundary. The passing of the six MC1 points and the s = 4 cross-reading
only shows that the finite-window truncation is consistent with the strict tail upper
bound. It does not prove the full-plane continuation of the zeta function, does not prove
the distribution of zeros, and does not prove O-L3b positivity. The trace-class property
51


<!-- page 52 -->

at s = 2 is borne by the p-series test for Re s > 1; the s = 4 cross-reading is only a
recheck of the same criterion at another parameter point.
A.3 Criterion MC2: Dual Criteria for Reading Zeros from Con-
tinuation
Criterion one, localization. On Re s = 1/2, perform a grid local-minimum search with
grid resolution 0.01. The first minimum lies between 14.13 and 14.14, coinciding with
the anchor t1 within the resolution. Criterion one bears only the localization function;
its reading depends on grid resolution and does not bear zero witnessing.
Criterion two, zero witnessing. At the anchor t1, directly evaluate |ζ(1/2 + it1)|. The
registered reading is 6.7 × 10−16. This reading is a numerical evaluation reading and is
limited by evaluation precision; this appendix does not claim that it is an exact zero, but
only registers that it is below the certification threshold of the present criterion. Criterion
two does not depend on grid resolution and is the sole bearer of zero witnessing.
The anchor precision is registered as follows.
t1 uses the full-precision coordinate
14.13472514173469 . . .. If the six-decimal truncation 14.134725 is used, it differs from the
full-precision coordinate by about 1.417 × 10−7; direct evaluation at this truncated point
gives |ζ(1/2 + i · 14.134725)| ≈1.1 × 10−7, consistent with the first-order zero behavior
|ζ(1/2 + it)| ≈|ζ′(1/2 + it1)| · |t −t1|. To obtain a reading of order 6.7 × 10−16, the
evaluation point must be the full-precision coordinate. The ledger registers: “the anchor
uses the full-precision coordinate 14.13472514173469 . . .; the zero appears in the capacity
of calibration, and only once in this criterion.” The evaluation expression in the main
text is consistent with the ledger coordinate.
Pseudo-witness exclusion is as follows. A criterion-design-layer event is registered: a
real-part sign zero crossing was once used as a zero witness, producing a pseudo-witness
in the interval (14.5, 14.55); there Re ζ(1/2 + it) crosses zero, but |ζ| is not small. A zero
requires both real and imaginary parts to vanish simultaneously, that is, the curve passes
through the origin; a real-part zero crossing only says that the curve crosses the imaginary
axis, not that it reaches the origin. The current dual criteria separate “localization” from
“witnessing”: criterion one locks the position, and criterion two directly evaluates the
modulus. The pseudo-witness interval does not produce a local minimum under criterion
one; if the grid accidentally gives a weak local minimum, the modulus reading of criterion
two will also veto it. This event is characterized as a criterion-design-layer event, not a
mathematical residual.
Calibration-identity audit is as follows. The zero appears in MC2 in the capacity of
calibration and only once. The definition of H in Section 3 uses only the orthonormal basis
en and the integer logarithm log n, and does not use zero coordinates. The trace-class
property of e−sH uses only the convergence of ∑︁n−Re s, and does not use zero coordinates.
The trace identity Tr(e−sH) = ∑︁n−s = ζ(s) uses only the diagonal eigenvalue sum, and
does not use zero coordinates. In the explicit-formula translation of Section 4, the zero
side enters as the output side of the explicit formula, not as a construction input of H
or τ Λ
f . The re-registration proof of Section 5 uses only the registered content of O-L3, O-
L3a, and O-L3b, and does not use the zero coordinates of MC2. Therefore the calibration
reading of MC2 does not damage the zero-reference qualification of O-L3a.
52


<!-- page 53 -->

A.4 Reproducible Parameters
The MC1 partial sums are directly accumulated in increasing order of n; the summation
order of a positive-term series does not affect the result. The upper bound is given by
integral comparison and does not depend on floating-point tail estimation. The parameter
point of the s = 4 cross-reading is fixed as N = 20000, and the upper bound is fixed as
1/(3N 3); N = 2000 must not be paired with a reading of order 10−14.
The MC2 scan interval is [13, 16] with step 0.01; anchor evaluation uses standard
numerical evaluation of ζ (functional equation and convergence acceleration), and the
reading precision is higher than order 10−15. The zero appears in this criterion in the
capacity of calibration and only once, and does not enter the construction input of Section
3 or the translation input of Section 4.
A.5 Ledger Status Summary
Passed items: all six points of MC1 at s = 2 pass; the s = 4 cross-reading of MC1 passes
at N = 20000; the MC2 dual criteria pass. Event items: one reading-correction event,
the mismatch between N and the upper-bound exponent in the s = 4 cross-reading, with
the precise reading entering a new table as N = 20000, δN(4) = 4.16635×10−14, UN(4) =
4.16667 × 10−14, characterized as a ledger-registration-layer event, not a mathematical
residual; one criterion-design error, where MC2 once used a real-part sign zero crossing
as a zero witness and produced the pseudo-witness interval (14.5, 14.55), and after the
current dual criteria were registered it passes, characterized as a criterion-design-layer
event, not a mathematical residual. One interpretive note: the small grid amplitude
3.7 × 10−3 contracts linearly with resolution and is first-order behavior near a simple
zero, and is not used as a precision claim in the main text; zero witnessing is borne only
by criterion two. One absent item: the constant-level numerical verification of the Weil
functional is absent, because the Archimedean-side contribution requires calibration by
closed-form anchors of the logarithmic derivative of Gamma before numerical rerun; the
restart condition is to first recheck closed-form readings such as ψ(1) = −γ, ψ(1/2) =
−γ −2 ln 2, and ψ(n) = −γ + Hn−1, and after the deviation is below the certification
upper bound, rerun; this item blocks no theorem.
Appendix B: MC2 Criterion Revision Memorandum
and Parallel Ledger-Correction Registration
B.1 Event Registration
Event: the first version of MC2 used “real-part sign zero crossing” as a zero witness and
produced a pseudo-witness in the interval (14.5, 14.55). There Re ζ(1/2+it) crosses zero,
but |ζ| is not small. Correction: change to the dual criteria “grid minimum position
coincides with the anchor, plus direct evaluation at the anchor,” and after correction it
passes. Characterization: criterion-design-layer event, not a mathematical residual.
53


<!-- page 54 -->

B.2 Causes of the Pseudo-Witness
As a function of t, ζ(1/2 + it) is a plane curve. A zero requires both real and imaginary
parts to vanish, that is, the curve passes through the origin; a sign change of the real
part only says that the curve crosses the imaginary axis. Around t = 14.5 to 14.55 it is
the latter: the imaginary part of ζ is far from zero there, and a real-part zero crossing
does not constitute reaching the origin. Using only a sign change of Re as a witness is
equivalent to mistaking “crossing the imaginary axis” for “reaching the origin,” and will
produce pseudo-witnesses for any interval where a real-part zero crossing exists but |ζ| is
not very small.
B.3 Exclusion Logic of the Dual Criteria
Criterion one (grid-minimum localization) bears only the localization function: its reading
depends on resolution, and the amplitude contracts linearly with step size (first-order
behavior).
Criterion two (direct evaluation at the anchor) is the sole bearer of zero
witnessing: at the position locked by criterion one, directly evaluate |ζ|, with reading
6.7×10−16, independent of resolution and not replaceable by grid interpolation. The two
criteria are independent and complementary: the pseudo-witness interval (14.5, 14.55)
produces no local minimum under criterion one and is naturally excluded; if the grid
accidentally gives a weak local minimum nearby, the modulus reading of criterion two
will also veto it.
B.4 Correspondence with Standard Literature Practice
Modulus evaluation at the anchor is consistent with Riemann–Siegel-type evaluation read-
ings, namely the standard modulus criterion for verifying zeros in the literature; grid
scanning corresponds to the coarse-grid stage of large-range search. These dual criteria
introduce no new mathematical content; their value lies in separating the two functions
of “localization” and “witnessing” into two criteria with different resolution properties,
so that pseudo-witnesses cannot survive by design rather than relying on post hoc de-
bugging.
B.5 Empirical Closure
The effectiveness of this interception comes from the following: when designing the crite-
rion, the “witnessing” function was assigned to a directly reviewable reading (the mod-
ulus), rather than to the sign change of an intermediate quantity.
This principle is
downward compatible with the acceptance-criteria design of absent items and upward
supports the main-text discipline “the ledger is disclosed before the main-text explana-
tion”; it is isomorphic to the ledger discipline of Volume L1 (historical tables are not
modified; new readings enter new tables).
One parallel registration: the s = 4 cross-reading of MC1 had a ledger parameter
mismatch.
The original registration paired a reading of order 10−14 with the upper
bound 4.17 × 10−11 for N = 2000; the correct parameter point is N = 20000, with upper
bound 4.16667 × 10−14, deviation 4.16635 × 10−14, and the criterion passes. The event
54


<!-- page 55 -->

is characterized as a ledger-registration-layer event, not a mathematical residual. This
event is parallel to but different from the criterion-design-error event in B.1: B.1 is a
design error in the witness method, while this item is a parameter mismatch between
reading and upper bound. This parallel registration makes this appendix serve both as
a “criterion-correction memorandum” and as a “ledger-correction memorandum.” This
event and the s = 4 reading correction in Appendix A.2 are two registration faces of
the same event: A.2 registers the precise reading, and B.5 registers the event nature and
layer; the two statements are consistent and do not conflict.
B.6 Empirical Boundary
Criterion-design-layer events and ledger-registration-layer events are neither upgraded
into mathematical residuals nor used to reverse-lower the passing status of the six main
MC1 points and the MC2 dual criteria. The passing of the dual criteria does not prove
the Riemann hypothesis and does not prove O-L3b positivity; it only proves that within
a finite window the zero calibration reading and the localization reading agree.
The
six-decimal truncation 14.134725 cannot bear a zero witness of order 6.7 × 10−16; the
full-precision anchor t1 = 14.13472514173469 . . . is the necessary evaluation coordinate
for zero witnessing.
Appendix C: Item-by-Item Audit Checklist for Zero-
Reference Qualification
C1 Object and Method of Review
Object: all construction inputs of the O-L3a construction in Section 3. Method: item-
by-item audit, with inputs and outputs listed separately; if any link in the source chain of
an item refers to zero data, the zero-reference qualification of that construction is judged
invalid. The review is traceability-based: each item gives its source and alternative path.
Review boundary: this appendix reviews only the construction inputs of O-L3a, not the
positivity proof of O-L3b, and not the zero side of the explicit formula in Section 4; the
latter is the output side, not a construction input.
C2 Simplified Model Audit Table
Construction components and sources are as follows. Standard basis en: the canonical
orthonormal basis of ℓ2(N), pure Hilbert-space structure; contains no zero data. Spectral
values log n: integer arithmetic, values of the logarithm function on positive integers;
contain no zero data. Trace-class property of e−sH for Re s > 1: convergence of ∑︁n−Re s,
the p-series test and integral comparison, classical analysis facts; contain no zero data.
Tr(e−sH) = ∑︁n−s = ζ(s): the trace of a diagonal operator equals the eigenvalue sum,
a definitional identity; contains no zero data, and is output rather than input. Object-
type registration: H is an unbounded self-adjoint operator with spectrum {log n}; e−sH
55


<!-- page 56 -->

is a trace-class compact operator for Re s > 1; the re-registration of the original debt’s
compact-operator type is in Lemma 5.3 of Section 5; contains no zero data. Prime number
theorem: does not enter the construction input; convergence requires only the p-series
test and integral comparison, and does not require the prime number theorem.
Review conclusion: the construction inputs of the simplified model are traceable to
integer arithmetic, Hilbert-space structure, and classical convergence tests, and no zero
data enter. The prime number theorem is not listed as a construction input, consistent
with the statement in Section 3 of the main text that convergence requires only the
p-series test.
C3 Hierarchical Review of the Continuation Chain
The layers are divided as follows. Construction layer: the half-plane Re s > 1, with only
integer arithmetic and p-series convergence. Continuation layer: meromorphic continua-
tion to the whole plane. Output-presentation layer: reading out zeros of the continued
function.
Key review points are as follows. The load-bearing wall of the continuation layer
is the Riemann functional equation. The functional-equation route invokes the Gamma
function, the sine function, the power function, and the known half-plane representa-
tion of ζ(1 −s), and gives the meromorphic continuation to the whole plane; s = 1 is
the unique pole. This route does not invoke zero coordinates, zero sets, or zero count-
ing. Therefore the zero-reference qualification of the continuation layer is borne by the
functional-equation route.
The status of the Hadamard product is as follows.
The Hadamard factorization
theorem gives a product representation of the completed zeta function ξ(s).
ξ(s) is
an entire function of finite order; its zeros are the nontrivial zeros.
Writing out the
Hadamard product requires the zero set; but this set is defined by ξ, is the zero set of the
continued function, and belongs to output presentation, not construction input. Product
convergence depends on an upper bound or asymptotic for zero counting; this counting
information is derived from the growth order via the Jensen formula and standard growth
analysis, and is an output of growth analysis, not construction input. A more precise
zero-counting asymptotic can be given by the standard explicit formula, but the zero-
reference review only needs the counting upper bound derived from the growth order via
the Jensen formula, which is enough to guarantee paired convergence of the Hadamard
product.
Two statements must be strictly distinguished. Statement one: “The writing of the
Hadamard product does not pass through any zero set.” This statement does not hold;
writing the product does require the zero set as presentation data. Statement two: “The
writing of the Hadamard product does not take zero data as construction input; the zero
set is output of the continued function.” This statement holds. This appendix adopts
statement two. The load-bearing wall is the functional-equation route, which first gives
the continued function; the Hadamard product is only an output presentation form of
that continued function. If the Hadamard product is treated as construction input, the
zero-reference qualification cannot be defended; if it is treated as output presentation,
the zero-reference qualification can be defended.
The boundary between growth order and the Jensen formula is as follows. The com-
pleted zeta function ξ(s) is an entire function of finite order; from the functional equation
56


<!-- page 57 -->

and the Stirling estimate for the Gamma function one obtains that its growth order is
finite. The Jensen formula derives from the growth order a standard upper bound of
the form N(R) ≤CR log R for zero counting. This upper bound is enough to derive the
convergence of ∑︁
ρ 1/|ρ|2, and hence to guarantee paired convergence of the Hadamard
product. Here it is not claimed that the Jensen formula alone gives the precise asymp-
totic; the precise asymptotic belongs to further content of standard growth analysis. The
zero-reference review uses only the fact that “the counting upper bound is derived from
the growth order,” and does not use zero positions.
C4 Bost–Connes Version Audit
Construction inputs: the Hecke algebra of the arithmetic locally compact group, C∗-
dynamical system structure, and KMS-state conditions. The spectrum {log n} and the
partition function ζ(β) are outputs of the construction; the symmetry of the KMS state
corresponds to class field theory of GL1, and its source is the arithmetic of the ideal class
group, not zero data. Review conclusion: passes equally with the simplified model. The
Bost–Connes version does not change the trace-identity proof of the simplified model, nor
does it introduce the zero set into construction inputs. If the arithmetic symmetry of the
Bost–Connes system is misread as “requiring zero data to organize the spectrum,” this
exceeds its literature content; its spectrum is given by the Hecke-algebra representation,
and zeros are not in the construction input.
C5 Distinction of Circularity Risk
Organizing the spectrum by referring to zero data is circular for O-L3b. If the operator
spectrum is defined by zero coordinates and then zeros are read back, this is merely a
restatement of an identity; this route does not constitute an independent construction
and does not constitute an O-L3b positivity proof. The constructions audited in this
appendix (C2 to C4) contain no such reference and are clearly demarcated from circular
implementations. Circularity-avoidance registration is as follows. First, do not treat the
truth of the Riemann hypothesis as completion of the zero-reference construction; the
validity of O-L3b does not automatically supply the zero-reference construction clause of
O-L3. Second, do not treat the zero coincidence ζH = ζ as O-L3b; O-L3b must be fixed as
the Weil positivity form. Third, do not treat the closure of O-L3a as progress on O-L3b;
O-L3a is a parallel asset. Fourth, do not treat the spectral organization of the Bost–
Connes system as zero input; its spectrum is given by the Hecke-algebra representation,
and zeros are not in the construction input.
C6 Review Conclusion
The zero-reference qualification of O-L3a holds: all construction inputs are traceable to
integer arithmetic and classical analysis, and no zero data enter; zeros appear only as con-
tinuation output in criterion MC2 in the capacity of calibration and only once (Appendix
A.3/A.4). Object-type registration does not change the zero-reference qualification: the
unbounded self-adjoint type of H and the trace-class compactness of e−sH are both given
by the spectrum {log n} and p-series convergence, without reference to zero data; the
57


<!-- page 58 -->

re-registration of the original debt’s compact-operator type is in Lemma 5.3 of Section 5
and is a registration-layer conclusion, not a construction input. The prime number the-
orem does not enter the construction input; writing it into the construction input would
introduce an unnecessary and inaccurate analytic premise.
Appendix D: Derivation of the Operator-Theoretic
Form of the Weil Criterion
D.1 Goal and Boundary
Rewrite O-L3b from “constructing a magic operator” into “proving the positivity of a
concrete trace functional,” and give the precise statement of that proposition as the
registration coordinate of an L4 open node. The use of the Weil explicit formula in this
appendix is limited to the template of the target distribution form and the registration of
the operator translation; it is not claimed that formal-layer objects have been connected
to the zero side of the explicit formula; the zero side enters as the output side of the
explicit formula, not as construction input.
This appendix does not prove the Weil
criterion itself, does not prove the Riemann hypothesis, and does not register positivity
as already established.
D.2 Genealogy of the Explicit Formula
Guinand (1948): a summation formula for prime distribution, with zeros entering in sum
form. Weil (1952): the general form of the explicit formula, establishing a functional
identity among the prime side, the Archimedean side, and the zero side, and proposing a
positivity criterion. Bombieri (2000): a modern presentation of the millennium problem,
giving a positivity-equivalent form of the Riemann hypothesis. Relation among the three:
Guinand is the prototype of the concrete formula, Weil is the functional framework and
criterion, and Bombieri is the modern presentation of the criterion; symbol conventions
follow Bombieri.
D.3 Precise Form of the Weil Functional
Take an even test-function class M; the choice of M must satisfy three conditions: first,
the prime side, the Archimedean side, and the zero side converge separately; second, the
Guinand–Weil explicit formula holds on M; third, if f ∈M, then f ∗f ∗∈M, where f ∗is
conjugation-reflection. The concrete characterization of M belongs to an L4 data item;
this appendix only registers the convergence and closure conditions that M must satisfy.
For f ∈M, let P(f) be the prime-side contribution, A(f) the Archimedean-side
contribution, and Z(f) the zero-side contribution. The Guinand–Weil explicit formula
gives P(f) + A(f) = Z(f) + C(f), where C(f) is the constant term and normalization
term and may be merged into the registration of A(f). To avoid writing the explicit
58


<!-- page 59 -->

formula as an identically zero difference, this appendix does not define W as P + A −Z.
If defined that way, the explicit formula would make W identically zero and empty the
positivity criterion. Fix the Weil functional W as the quadratic-form side of the explicit
formula: W(f) := P(f) + A(f), and register W(f) = Z(f) + C(f) under the explicit
formula. The precise content of O-L3b is: for all f ∈M, W(f ∗f ∗) ≥0.
It must be explained that this is not a verbal substitution. If the Riemann hypothesis
holds and nontrivial zeros lie on the critical line, then the zero side for f∗f ∗can be written
as a nonnegative quadratic form; conversely, if W(f ∗f ∗) ≥0 holds for all f ∈M, then
zeros cannot leave the critical line, since otherwise one could construct f making the
quadratic form negative. This equivalence is the literature content of the Weil criterion
and is used as a premise, not reproved here. If M is too large, positivity becomes difficult
to prove; if M is too small, positivity is no longer equivalent to the Riemann hypothesis;
the fixation of M is L4 work scope, and this appendix does not close it.
D.4 Operator Translation: Weighted Trace Functional
The spectrum of H constructed in Section 3 is {log n}.
If one directly takes τf :=
Tr(f(H)), then τf = ∑︁
n f(log n), which is an unweighted sum on the integer side and
literally does not equal the prime side of the explicit formula. The prime side of the
explicit formula carries von Mangoldt weights and square-root normalization. Therefore
“τf after continuation equals W” cannot be treated as an automatic fact; it requires the
explicit-formula machine as a whole to enter the translation step.
Fix the arithmetic multiplier MΛ as the operator diagonal with respect to H, with
diagonal entries Λ(n)/√n, where Λ(n) is the von Mangoldt function. For f ∈M, define
the weighted trace functional τ Λ
f := Tr(MΛf(H)).
When MΛf(H) is trace class and
the sum converges absolutely, τ Λ
f = ∑︁
n Λ(n)/√n f(log n). If f is even, then f(log n) =
f(−log n), and the symmetric sum on the prime side of the explicit formula
∑︂
n
Λ(n)
√n
[︁
f(log n) + f(−log n)
]︁
equals 2τ Λ
f . The normalization factor 2 enters the translation step and does not enter the
positivity content of O-L3b. If M contains non-even functions, Mellin duality and the
symmetrization method must be registered separately; this appendix fixes the even class
to maintain symbol consistency.
The translation step is registered in three layers.
First layer, arithmetic side. The diagonal entries Λ(n)/√n of MΛ are given by integer
arithmetic and prime factorization, and contain no zero data. The spectrum log n of H
is given by integer logarithms and contains no zero data. Therefore the construction side
of τ Λ
f does not refer to zero data.
Second layer, explicit-formula side. The Guinand–Weil explicit formula connects the
prime side P(f), the Archimedean side A(f), and the zero side Z(f). For even f and
fixed normalization, P(f) = 2τ Λ
f .
The Archimedean side A(f) is contributed by the
logarithmic derivative of the Gamma factor and enters after contour shift as an output
term of the explicit formula. The zero side Z(f) enters as the output side of the explicit
formula. The explicit formula itself enters the translation step as input; “τ Λ
f equals W”
must not be treated as an automatic fact, but should be registered as the content of the
explicit-formula theorem.
59


<!-- page 60 -->

Third layer, positivity side. O-L3b requires W(f ∗f ∗) ≥0. The translation step
rewrites this requirement as:
on the fixed M, the symmetrized combination of the
weighted trace functional τ Λ
f∗f∗and the Archimedean side A(f ∗f ∗) satisfies nonnega-
tivity. Here only the rewritten form is registered, not the validity of positivity. The
positivity proof remains an L4 open node.
Therefore the operator-theoretic form of O-L3b is a well-defined problem: given M and
the normalization, τ Λ
f , A(f), and Z(f) are all defined, and the proposition “W(f ∗f ∗) ≥0
for all f ∈M” has a truth value; the construction problem has been converted into a
positivity-proof problem. Here it is registered only as a well-defined problem, not as a
standard-form problem. The explicit-formula machine enters the translation step as a
whole, and the alignment of the test-function class M is a premise for the Weil criterion
to hold; without the fixation of M, the positivity proposition has no determinate truth
value.
Applicable boundaries are as follows. First, MΛ is an unbounded multiplier; the trace-
class property of τ Λ
f requires decay or support conditions on f, and one cannot claim trace
class for all f. Second, τ Λ
f gives only the operatorization of the prime side and does not
automatically give the Archimedean side and the zero side; the latter two enter as input
through the explicit formula. Third, the normalization factor 2 and the constant term
must be registered; different normalizations change the expression of W but do not change
the equivalence of the positivity criterion, provided that they are consistent item by item.
Fourth, if the zero side Z(f) is treated as a construction input of τ Λ
f , circularity arises;
this appendix fixes Z(f) as the output side of the explicit formula. Fifth, if τ Λ
f is directly
identified with W, then the explicit formula and the alignment of the test-function class
are skipped, which is overcommitment.
D.5 Influence of the Test-Function Class
If the class is too large: positivity is difficult to prove and the criterion loses leverage. If
the class is too small: positivity is no longer equivalent to the Riemann hypothesis and
the criterion loses force. The characterization of an appropriate class is a premise for the
Weil criterion to hold and belongs to L4 work scope; it is not closed in this appendix.
This stratification is compatible with the reconcilable-criterion discipline of Volume L1:
this appendix registers the fixation of M as an L4 D1-type data item. The fixation of M
is not a verbal supplement; it determines whether W(f ∗f ∗) ≥0 has a determinate truth
value.
D.6 Handover Coordinates
Proposition to be proved: there exist a test-function class M and a normalization such
that for all f ∈M, W(f ∗f ∗) ≥0, where W(f) = P(f) + A(f); P(f) on the even class
with fixed normalization is given by the weighted trace functional τ Λ
f = Tr(MΛf(H));
A(f) is given by the Archimedean side of the explicit formula; and Z(f) enters as output
from the zero side of the explicit formula. This proposition is equivalent to the Riemann
hypothesis (literature content of the Weil criterion), and this appendix does not reprove
it; the contribution of this appendix is to give its operator-theoretic form, so that L4
work changes from “finding an operator” to “fixing the test-function class and proving
positivity.”
60


<!-- page 61 -->

Appendix E: Absent-Item Handover Document and
Outstanding-Account Master Table
E.1 Outstanding-Account Master Table
Numbers and contents are registered as follows.
L2: member-layer equivalence debt.
Status: split closed (Volume L2).
Level: not applicable.
Deadline: not applicable.
Credential/promised closing party: adjudication section and outstanding-account regis-
tration of Volume L2. A-O2-1: Estermann witness self-sufficiency verification. Status:
outstanding account, blocking level, blocking only T3b of Volume L2. Level: regular.
Deadline: registered separately according to series discipline. Credential/promised clos-
ing party: Volume L2 appendix and external review or subsequent volume. S-1: general
proof or literature anchor for non-unit class members σa ≥1. Status: outstanding ac-
count, conditional small debt, registered with the status line. Level: regular. Deadline:
not applicable. Credential/promised closing party: standard-fact reading or indepen-
dent certificate page.
O-L3a: independent operator construction (spectral zeta = ζ,
zero-reference). Status: parallel closed (Theorem 3.1 of Section 3). Level: not applica-
ble. Deadline: not applicable. Credential/promised closing party: construction proof of
Section 3, machine-check readings of Section 6, object-type re-registration of Section 5.
O-L3b: spectral consistency (Weil functional positivity). Status: outstanding account,
L4 open node. Level: L4 (millennium level). Deadline: not set. Credential/promised
closing party: precise statement in Appendix D.6, fidelity accounting in Lemmas 5.1 to
5.2 of Section 5, external review.
Governance discipline is as follows. Status-line changes must be accompanied by a
certificate page or outstanding-account coordinates; whenever the words “closed” or “un-
conditional” appear, premise coordinates (Assumption F, S-1, A-O2-1) must be inlined
and must not be stated bare; when subsequent volumes cite the strong assertion clauses
of this volume, they must cite the premise coordinates together. The “parallel closure”
of O-L3a must inline its object-type re-registration coordinate (Lemma 5.3 of Section
5) and must not be written as a “closed part” of O-L3. The “L4 open node” of O-L3b
must inline its Weil positivity form and the premise that M is not fixed, and must not
be written as “closed” or “conditionally established.”
E.2 Absent-Item Details
Item: constant-level numerical verification of the Weil functional. Reason for absence:
the Archimedean-side contribution requires calibration by closed-form anchors of the
logarithmic derivative of Gamma (the ψ function) before numerical rerun; the calibration
itself is incomplete, so the whole item is registered as absent rather than as failed. It
blocks no theorem: the bridge form of Section 4 depends on the literature equivalence of
the Weil criterion and not on this numerical verification; the re-registration of Section 5
does not depend on this numerical verification; O-L3a of Section 3 does not depend on
this numerical verification.
61


<!-- page 62 -->

E.3 Restart Conditions: Calibration Anchor List
ψ := Γ′/Γ.
Closed-form anchors: ψ(1) = −γ; ψ(1/2) = −γ −2 ln 2; ψ(n) = −γ +
Hn−1 (n a positive integer, Hn−1 the harmonic number). Pre-restart step: recheck the
numerically implemented ψ readings one by one against the above closed-form values;
after the deviation is below the certification upper bound, calibration is complete.
E.4 Rerun Step List
Step one: complete the calibration of the numerical implementation of ψ according to
E.3. Step two: for standard test functions in M (such as Gaussian-type f and its Mellin
dual), compute constant-level readings of W, separating the prime side, the Archimedean
side, and the zero side item by item. Step three: compare with theoretical values (given
by the closed-form contributions of the explicit formula). Step four: accept according to
E.5.
E.5 Acceptance Criteria
The criterion follows MC1 discipline (Appendix A.2): the deviation between the numer-
ical reading and the theoretical value is less than the strict certification upper bound
(given item by item by integral comparison or explicit remainder). If any deviation ex-
ceeds the bound, register it as a criterion-design-layer or implementation-layer event and
handle it in the manner of Appendix B, without silent correction; new readings enter
new tables, and historical tables are not modified (consistent with the ledger discipline
of Volume L1 and Volume L2).
E.6 Series Handover Interface
Receiving (from Volume L1 and Volume L2): the deliverables received by this volume
are the “member-layer boundary” row and the “source side/cohomology notation” row
of the Volume L1 alignment table; the citable items of Volume L2 (T3a, S3 positioning,
formalization boundary of Assumption F, W0 explicit construction). This volume has no
effect on the status of L2; split closure is received as is.
Handover (to external review and open-node registration): the parallel-closure creden-
tials of O-L3a (Theorem 3.1 of Section 3, machine-check readings of Section 6, object-type
re-registration of Section 5); debt re-registration credentials (Theorem 5.4 of Section 5 and
the adjudication record of Section 7); the precise statement of O-L3b (Appendix D.6);
the executable restart package for absent items (E.2 to E.5); the outstanding-account
master table (E.1).
Status of the closure series: O-L3a parallel closed; A-O2-1, S-1, and O-L3b entered
as outstanding accounts with coordinates made explicit, handed over to external review.
This volume only cites and does not modify the appendices of Volume L1 and Volume
L2; the citation coordinates have been registered in E.1 and E.6 of this appendix.
62


<!-- page 63 -->

E.7 Numbering Cross-Reference Master Table
Volume L1: carrier layer, 8 sections in the main text, Appendices A to G. Volume L2:
member layer, 9 sections in the main text, Appendices A to G. Volume L3: number-
theoretic layer closure, 9 sections in the main text (Section 8 is transfer-chain registration
and registration lock, Section 9 is conclusion), Appendices A to E. When cross-volume ta-
bles are cited, they are distinguished by volume prefix, such as “Table A-1 (Volume L3)”;
outstanding-account numbers continue the debt master table of Volume L2 Appendix E.2
(L2, A-O2-1, S-1), and this volume adds two items, O-L3a (parallel closed) and O-L3b
(L4 retained), with comparison see E.1. The machine-check criterion numbers (MC1,
MC2) are fixed by Section 6 of this volume and do not change with appendix numbering.
The actual citation coordinates of this volume to previous volumes take shape with
the transfer-chain registration of Section 8 and are registered as follows and mutually
locked: Volume L1 Section 7.4 (consumption/delivery double-table paradigm, the table
templates of 8.2 and 8.3); Volume L1 Section 7.2.5 D6 (Fourier transform convention and
inversion normalization, cross-volume lock reference for the 4.3 normalization convention
table and 8.4 Lock two); Volume L2 Appendix G (L3 interface description and recipient
constraints, item four of the 8.2 boundary statement); Volume L2 Appendix C (formaliza-
tion boundary of Assumption F, row six of the 8.2 consumption registration); Volume L2
Appendix E.2 (debt master table, continuation baseline of the E.1 outstanding-account
master table); Volume L1 Appendix A.5-style ledger discipline (inheritance source of 6.4
and Appendix A.1 ledger discipline). Whenever “Section X” or “Appendix X” appears
in the main text and appendices of this volume without a volume number, it refers to an
internal coordinate of this volume; when referring to a previous-volume coordinate, the
volume-number prefix must be present and must not be omitted.
63
