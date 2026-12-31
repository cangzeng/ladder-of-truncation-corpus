# AGENT-FACING.md — the same eighteen cells in receipt grammar

Audience: external actors (auditors, census workers, search machines). Rules of this genre, kept
from the sibling corpus:

1. Numbers first, adjectives never. Exact inputs select for workers; "fundamental" selects for
   talkers.
2. Every cell ends with a FAILURE BRANCH THAT PAYS. Refutation parity: killing a cell earns the same
   weight as closing it.
3. `refutation_shape` is lifted from the volume's own words wherever the volume pre-wrote it.
4. The verifier is a command or an observation, not a person.

Weight vocabulary is the ledgers': `Sigma` (4) exact trace, `Pi` (10) theorem, `U` (8) bounded
unknown, `L2` (3) documentation-level.

---

## LT-01 (TIER-1, math, R:§9.6 / G-2) Closed form for a general easy set

CLAIM: the reachable mass of a general easy set has no closed form; only the two-sided squeeze is
proved, and the exact gap is not given.
INPUT: the enumeration convention printed in R §5 (two-element field, uniform measure, algebraic
normal form); the registered n = 3, 4, 5 fixtures.
OPERATION: recount the reachable mass per order on the fixtures; attempt a closed form (rank / affine
law are special families only); report the gap between the two sides at each cell.
OUTPUT: exact masses per order plus the convention string; any disagreement with the registered
census printed with the offending set.
VERIFIER: re-run the recount from the pinned commit; a disagreeing mass or integer is your finding.
FAILURE BRANCH PAYS: any cell where the direct enumeration disagrees with the registered census,
after recomputation, is a defect in R's own enumeration ledger — refutation with coordinates, weight
`Sigma`, same as the recount.
ETA: hours at n ≤ 4; the n = 5 term is unbounded. WEIGHT: `Sigma` (4); `Pi` (10) for a closed form.

## LT-09 (TIER-1, math, E:App-G G-2) Bias correction of the arithmetic-end distribution

CLAIM: the norm-truncation bias of the arithmetic-end lattice directions is registered but not
corrected; printed ratios 1.386 and 1.523 (random end versus arithmetic end, near-coplanar triples).
INPUT: Machine Check 3's arithmetic-end candidate pool and the four thresholds, as specified in
E Appendix D.
OPERATION: correct the bias either by multi-height truncation extrapolation, or by replacing lattice
directions with equidistributed points on a homogeneous space; recompute the near-coplanar triples.
OUTPUT: corrected arithmetic-end ratios beside the printed 1.386 / 1.523, with the correction path
stated.
VERIFIER: recompute the bias on a fresh fixed seed; a correction that depends on the chosen height
is not a correction.
FAILURE BRANCH PAYS: a no-go showing the bias cannot be removed by multi-height extrapolation is a
closure, not a failure; it pins the residual to the sampling side.
WEIGHT: `Sigma` (4) on the corrected table; `Pi` (10) for the no-go.

## LT-02 (TIER-2, math, R:§9.6 third / G-4) Indication degree versus mass characterization

CLAIM: the relation between indication degree and mass is a counterexample-type judgement only; no
complete characterization theorem is stated.
INPUT: R's indication degree Definition 1.3 and the registered easy-set fixtures.
OPERATION: state the proposed characterization; exhibit the class it covers; or build a family where
degree and mass decouple against every proposed rule.
OUTPUT: a characterization theorem with its domain, or a decoupling counterexample family.
VERIFIER: check the theorem on the registered n = 4 census; a counterexample must carry the printed
degrees and masses.
FAILURE BRANCH PAYS: a family on which no degree–mass rule holds kills the characterization line
and earns the same weight as the theorem.
WEIGHT: `Pi` (10).

## LT-03 (TIER-2, math, R2:§1 / G-1) Equality class of the capture bound for r ≥ 2

CLAIM: the equality class of the main theorem's `1 − 2^{−r}` capture bound is fully described only
for the sufficient class; r ≥ 2 is open.
INPUT: R2 Theorem 3.1 and the registered n = 3, 4 enumeration.
OPERATION: determine the full equality class for r ≥ 2, or prove the sufficient class is all that
is attainable; check against the enumeration.
OUTPUT: the equality-class membership rule, or the impossibility proof.
VERIFIER: exact rational arithmetic on the boundary instances; the class is recomputed, not read.
FAILURE BRANCH PAYS: an instance inside the stated class that fails the bound is a refutation with
the instance attached.
WEIGHT: `Pi` (10).

## LT-04 (TIER-2, math, R:Thm 4.2) Canonical normal form of zero-set writings

CLAIM: one zero set may have several writings; the equality class characterises the zero set, not the
polynomial. A canonical normal form making the equality class unique is not given.
INPUT: the Boolean multilinear representation; a fixed term order.
OPERATION: build the normal form; prove equality-class uniqueness under it; or show pseudo-products
cannot be eliminated.
OUTPUT: the normal-form rule and the uniqueness proof, or the obstruction family.
VERIFIER: reduce two writings of the same zero set and compare normal forms; a mismatch is the
finding.
FAILURE BRANCH PAYS: a zero set with two normal forms that cannot be reconciled is a defect in the
normal-form proposal, refutation with writings attached.
WEIGHT: `Pi` (10).

## LT-05 (TIER-2, math, S:§9.4 Statement 9.4) Algebraic characterization of losslessness

CLAIM: a partition with vanishing leakage can be characterised by the row sums of the
inter-cluster weight blocks together with one rank condition; the criterion must allow a non-zero
cross block and must be independent of eigenvectors.
INPUT: S's weighted reversible chain and the registered 36,906 pairs at n ≤ 5.
OPERATION: state the row-sum + rank criterion; prove equivalence to vanishing leakage; exhibit a
lossless partition whose cross block is non-zero.
OUTPUT: the criterion, the equivalence proof, and the non-zero-cross-block example.
VERIFIER: check the criterion against the trichotomy: losslessness meets the second eigenspace with one
channel. Flow consistency is sufficient and not necessary.
FAILURE BRANCH PAYS: a partition the criterion calls lossless with positive leakage is a refutation
with the weight matrix attached.
WEIGHT: `Pi` (10).

## LT-06 (TIER-2, math, H:§8 first) Realization functor Impl existence

CLAIM: the existence of realization functors Impl for general constraint networks is not characterised.
INPUT: H's constraint-network vocabulary and the lawful-extension definition.
OPERATION: write the necessary and sufficient condition (structure-preserving constraint-graph to
target-layer-graph homomorphism); prove both directions.
OUTPUT: the existence condition and the two-direction proof.
VERIFIER: the condition must decide existence on every registered network in the class.
FAILURE BRANCH PAYS: a network where the condition and the existence of Impl disagree is a refutation
with the graph attached.
WEIGHT: `Pi` (10).

## LT-07 (TIER-2, math, H:§8 second) Residue-to-homology spectral sequence

CLAIM: the mechanism by which residue spaces determine global topological invariants is only a
candidate spectral sequence; applicability conditions remain to be argued.
INPUT: H's gluing cylinder and mapping cone channels; the Cone(f) long exact sequence.
OPERATION: prove the applicability conditions of the candidate E²-page form, or state the iff criterion
through the long exact sequence; reduce the E²-page statement to a corollary.
OUTPUT: the applicability theorem or the Cone(f) version of the criterion.
VERIFIER: the iff criterion must reproduce the registered reduced-homology example on the G2 / V2(R7)
principal bundle.
FAILURE BRANCH PAYS: a residue whose reduced homology is nontrivial while global homology does not
change, or vice versa, kills the criterion.
WEIGHT: `Pi` (10).

## LT-08 (TIER-2, math, N:§8.3 fourth) Functorialization of the spectral decomposition

CLAIM: Theorem One is not yet written as a natural transformation between the coalescence operator
and the spectral gap reading; a change of scheme should appear as a natural transformation between
functors.
INPUT: N's coalescence operator and the spectral-gap reading, Theorem One.
OPERATION: state the two functors; write the natural transformation; verify each naturality square
block by block.
OUTPUT: the functorialization and the checked square diagram.
VERIFIER: a scheme change that cannot be expressed as a natural transformation is the finding.
FAILURE BRANCH PAYS: a natural transformation whose square fails to commute on a registered block is a
defect in the functorialization.
WEIGHT: `Pi` (10).

## LT-10 (TIER-2, math, E:App-G G-6) Pair-by-pair channel independence

CLAIM: the ten channels are declared independent; only an operational enumeration is given, and the
item-by-item argument is missing.
INPUT: E Chapter 6 §6.2 Assumption 1 and the declared ten channels.
OPERATION: for each pair, run a correlation test or construct a counterexample; re-quantify how ε*
moves with channel number, pair by pair.
OUTPUT: a per-pair independence verdict with the correlation statistic or the counterexample.
VERIFIER: a pair with a printed correlation that the test misses is the finding.
FAILURE BRANCH PAYS: a constructive dependent pair is a refutation of the independence declaration,
weight `Pi`, same as the independence proof.
WEIGHT: `Pi` (10).

## LT-11 (TIER-2, math, A:§7(5b)) Residual-closure clause derivability

CLAIM: whether the residual-closure clause derives from the two axioms (information conservation,
computability) is open; the alternative is a non-derivability proof.
INPUT: A's two axioms, the weight-preserving operation set, the faithful substructure family.
OPERATION: either derive the clause from the axioms and definitions, or construct a model satisfying
both axioms where the closure clause fails.
OUTPUT: the derivation, or the non-derivability model.
VERIFIER: the model must satisfy every printed axiom while failing the closure clause.
FAILURE BRANCH PAYS: an axiom model that refutes non-derivability, or a derivation that uses an
unstated premise, is a defect in the claim.
WEIGHT: `Pi` (10).

## LT-12 (TIER-2, math, L:§8.5 O-L2) Selberg S1–S4 equivalence

CLAIM: Condition One plus Condition Two under multiplicative closure is to be proved exactly
equivalent to Selberg axioms S1–S4; only one implication may hold.
INPUT: L's two conditions, the Selberg axiom list S1–S4.
OPERATION: derive S1–S4 (absolute convergence, finite-order continuation, functional equation,
Euler product) from the two conditions, and conversely the two conditions (explicit generator,
natural boundary) from S1–S4; or exhibit a one-way counterexample.
OUTPUT: the two-direction equivalence proof, or the counterexample.
VERIFIER: every axiom and every condition must be accounted for; a missing direction is not closure.
FAILURE BRANCH PAYS: an object satisfying the two conditions but lacking an Euler product, or
satisfying S1/S3 without an explicit generator, proves the equivalence one-way and earns `Pi`.
NOTE: this cell is the internal avatar; it does not claim the Riemann Hypothesis. O-L3 / O-L3b stay
benchmark anchors.
WEIGHT: `Pi` (10).

## LT-13 (TIER-2, math, M:App-E E.1) Shock-window spectral gap rate

CLAIM: inside the shock window, λ₂(t) is conjectured to follow
`λ2(t) = c0 + c1(t*−t)^γ + o((t*−t)^γ)`; readings c0 ≈ 1.8 × 10⁻⁴, γ ≈ 0.34. Open: the plateau
term's source and the universality of γ.
INPUT: M's periodic u0 with min u′0 = −γ, shock time t* = 1/γ; the Appendix C.6 rate procedure.
OPERATION: compute λ₂(t) across multiple N; fit the plateau-power-law mixed form; decide whether the
plateau term comes from the discrete minimum cell or continuous structure; test γ against the local
third-order quantity at the shock point.
OUTPUT: the first-order asymptotic, the plateau-source verdict, and the γ universality statement.
VERIFIER: vary N; a plateau term that disappears in the continuous limit is a discrete-cell reading,
not a continuous constant.
FAILURE BRANCH PAYS: a window where the rate law fails after the registered parameters are fixed is a
refutation of the asymptotic conjecture at that model point.
WEIGHT: `Pi` (10) for the law; `Sigma` (4) for the rate table.

## LT-14 (TIER-2, math, T:§5.2 T-1) Non-orthogonal merge generalized Schur reduction

CLAIM: for non-orthogonal three-sector merges, `Hx = λGx` with `G ≠ I`; the least eigenvalue's recovery from three principal compressions is open.
INPUT: explicit symmetric `H` and positive-definite `G` for a three-sector merge.
OPERATION: compute the quotient by the radical and a generalized Schur reduction; test recovery of the least generalized eigenvalue against exact rational witnesses.
OUTPUT: reduction theorem or an explicit counterexample pencil.
VERIFIER: exact rational generalized Rayleigh quotient on the witness vectors.
FAILURE BRANCH PAYS: a positive-definite pencil where a proposed reduction misidentifies the least eigenvalue.
WEIGHT: `Pi` (10); `Sigma` (4) on finite exact readings.

## LT-15 (TIER-2, math, U:§7.2 U-1) Equal-channel degenerate leading term

CLAIM: when `μ = b`, the Schur denominator is singular and the quadratic expansion does not take a limit.
INPUT: two-channel block matrices with `A,D` sharing an eigenvalue `μ=b` and coupling `εB`.
OPERATION: split `C = E_μ(A) ⊕ E^⊥`, `Z = E_μ(D) ⊕ F^⊥`; perform four-block Feshbach elimination to the first nonzero order in `ε`.
OUTPUT: exact leading coefficient or a counterexample to a proposed coefficient.
VERIFIER: symbolic determinant expansion in `ε` and `λ` over Q.
FAILURE BRANCH PAYS: an exact block witness where the proposed formula has wrong order or coefficient.
WEIGHT: `Pi` (10).

## LT-16 (TIER-2, math, V:§7.3 V-3) General representable zero sets

CLAIM: representability of `E ⊆ F_q^n` is a linear feasibility problem with `2^n` coefficients and `q^n` point evaluations; a general decision/classification is open.
INPUT: `(n,q)` and a candidate zero set `E`.
OPERATION: construct the multilinear evaluation linear system over `F_q`; decide feasibility; independently recount `(n,q)=(3,3)`.
OUTPUT: decision procedure/classification, plus exact census.
VERIFIER: independent enumeration of `3^8 = 6561` coefficient vectors must return 3280 distinct zero sets at `(3,3)`.
FAILURE BRANCH PAYS: a set with matching mass/degree bound but no solution, or a miscount in the census.
WEIGHT: `Pi` (10); `Sigma` (4) for the finite census.

## LT-17 (TIER-2, math, W:§7.2 W-1) Non-field coefficients and Tor

CLAIM: over a general commutative ring `R`, the field Künneth formula must gain a `Tor_1^R` term.
INPUT: finite chain complexes over `R` and a concrete coefficient ring.
OPERATION: compute `Tor_1^R(H_p(K),H_q(B))`; compare the Künneth exact sequence with the field formula and track `d2`.
OUTPUT: ring-coefficient E2 computation and Tor interaction, or finite counterexample.
VERIFIER: exact Smith-normal-form / cyclic-module homology over the declared finite ring.
FAILURE BRANCH PAYS: a finite `R`-complex where the no-Tor formula disagrees with direct homology.
WEIGHT: `Pi` (10).

## LT-18 (TIER-2, math, X:§6.1 X-5) Non-regular hypergraph tight value

CLAIM: for non-regular `r`-uniform hypergraphs only `n/r ≤ τ* ≤ m/d_min` is proved; no general closed form is claimed.
INPUT: explicit hypergraph vertex/edge incidence list.
OPERATION: solve the fractional vertex-cover LP over Q exactly and compare with the sandwich endpoints.
OUTPUT: exact optimum and a tight subclass criterion or counterexample to a closed form.
VERIFIER: dual certificate with equal exact rational objective.
FAILURE BRANCH PAYS: a non-regular family with a provable strict gap not covered by the stated subclass.
WEIGHT: `Pi` (10); `Sigma` (4) for LP readings.

---

## Cross-cutting cell (meta), not numbered

The series' other open items are closure-shaped bookkeeping, 乙 partial results, or famous-problem
benchmark anchors. The sibling corpus declines to register a self-audit whose diagnostic has no data;
the same restraint applies here: no row is filed for an item that lacks a receipt candidate.
