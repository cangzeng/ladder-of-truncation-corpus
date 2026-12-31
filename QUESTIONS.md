# QUESTIONS.md — eighteen open items mined from the Ladder of Truncation series (30 volumes)

Source rule: every item below is lifted from a volume's **own** open-item section, and the
restart condition is the volume's own, quoted or compressed without adding a claim. Tiering is by
attack surface — what a receipt would concretely look like — not by difficulty of the subject.
Each item carries the **court** it is filed in and the reason, because the classification is part
of the mining, not an afterthought.

Counts: **18 math · 0 physics · 0 falsification**. The zero counts are structural: see README
("The classification rule").

Reading rule for every entry: a number in these volumes is an arithmetic reading under stipulated
parameters, not a measurement. A number without its parameters is not a reading.

---

## TIER-1 — receipt-shaped: a clean clone and a desktop suffice

### LT-01 (R) Closed form for a general easy set — **math**
- Locator: `R:§9.6` first; boundary `G-2`.
- The volume's own words: "It does not claim a closed form for a general easy set. The rank law and
  the affine law each cover one special family; the reachable mass of a general set can only be
  squeezed between the two sides, and the gap is non-zero at most cells."
- RECEIPT: a closed form, or an exact gap law, for the reachable mass of a general easy set on the
  two-element field, reproduced on the registered n = 3, 4, 5 enumeration fixtures; or a proof that
  no such closed form is reachable at desktop scale.
- Certificate class: `Sigma` (exact mass / trace) for the recount; `Pi` for a closed form.
- Restart condition (verbatim): "a general easy set has no closed form for its reachable mass, only
  the two-sided squeeze; the exact value of the gap is not given."
- Why math: the object is a finite family on a Boolean lattice; nothing outside the semantics is
  consulted. Refutation is a disagreeing mass or integer.

### LT-09 (E) Bias correction of the arithmetic-end distribution — **math**
- Locator: `E:App-G G-2` (Appendix D.5).
- The volume's own words: "bias correction of the arithmetic-end distribution. Norm truncation
  artifact registered but not corrected." The printed Machine Check 3 ratios are 1.386 and 1.523
  (random end versus arithmetic end, near-coplanar triples).
- RECEIPT: a bias correction by multi-height truncation extrapolation, or by replacing lattice
  directions with equidistributed points on a homogeneous space, with the corrected arithmetic-end
  reading reproduced on the registered fixtures; or a no-go showing the bias cannot be removed by
  multi-height extrapolation.
- Certificate class: `Sigma` on the corrected table; `Pi` for the no-go.
- Restart condition (verbatim): "extrapolate with multiple height truncations, or replace lattice
  directions with equidistributed points on a homogeneous space."
- Why math: a bookkeeping bias inside a stipulated lattice fixture; the printed ratios are readings
  on fixed parameters, not a measured constant. The corpus does not promote 1.386 / 1.523 to a
  universal number.

---

## TIER-2 — theorem-shaped: research-grade, bounded, and refutable in one line

### LT-02 (R) Characterization of indication degree versus mass — **math**
- Locator: `R:§9.6` third; boundary `G-4`.
- The volume's own words: "the relation between indicator degree and mass is only a
  counterexample-type judgement, with no complete characterisation theorem."
- RECEIPT: a complete characterization theorem linking indication degree and mass of an easy set, or a
  counterexample family showing no such characterization holds on the model class.
- Certificate class: `Pi`.
- Why math: a combinatorial characterization on the Boolean lattice; no interface with the world.

### LT-03 (R2) Equality class of the capture bound for r ≥ 2 — **math**
- Locator: `R2:§1` boundary one; `R2:§9.1` programme 9.1 / ledger G-1.
- The volume's own words: "the equality class of the main theorem" is not fully described for
  r ≥ 2; only a sufficient class is given.
- RECEIPT: the full equality class of the `1 − 2^{−r}` capture bound for r ≥ 2, or a proof that
  only the sufficient class is attainable; checked against the registered n = 3, 4 enumeration.
- Certificate class: `Pi`.
- Why math: an equality class of a combinatorial bound on the two-element field.

### LT-04 (R) Canonical normal form of zero-set writings — **math**
- Locator: `R:Thm 4.2`; falsification record design five.
- The volume's own words: "one zero set may have several writings"; the equality class characterises
  the zero set, not the polynomial.
- RECEIPT: a polynomial-level canonical normal form under a fixed term order so the equality class
  of zero-set writings is unique; or a proof that pseudo-products cannot be eliminated in the normal
  form.
- Certificate class: `Pi`.
- Why math: a normal-form statement over the Boolean multilinear representation.

### LT-05 (S) Algebraic characterization of losslessness — **math**
- Locator: `S:§9.4` Statement 9.4; boundary `G-2`.
- The volume's own words: "A partition with vanishing leakage can be characterised by the row sums of
  the inter-cluster weight blocks together with one rank condition, and that characterisation must
  allow a non-zero cross block."
- RECEIPT: a criterion depending only on row sums and rank, independent of eigenvectors, proved
  equivalent to vanishing leakage; compatibility with a non-zero cross block exhibited by an
  example.
- Certificate class: `Pi`.
- Why math: a spectral / linear-algebraic criterion on a finite weighted chain. Flow consistency is
  sufficient and not necessary; the row-sum reading must not be equated with losslessness.

### LT-06 (H) Existence of the realization functor Impl — **math**
- Locator: `H:§8` open problem first.
- The volume's own words: "characterization of the existence of realization functors Impl for general
  constraint networks."
- RECEIPT: a necessary and sufficient condition for Impl to exist on a general constraint network — a
  structure-preserving homomorphism from the constraint graph to the target layer graph — proved both
  directions.
- Certificate class: `Pi`.
- Why math: a categorical existence condition over a finite constraint network.

### LT-07 (H) Applicability of the residue-to-homology spectral sequence — **math**
- Locator: `H:§8` open problem second.
- The volume's own words: "the concrete mechanism by which residue spaces determine global topological
  invariants" — candidate form `E²_{p,q} = H_p(K; H̃_{q−1}(Bk*)) ⇒ H_{p+q}(L_c)`, with applicability
  conditions to be argued.
- RECEIPT: the applicability conditions of the candidate spectral sequence, or the Cone(f)
  long-exact-sequence version of the iff criterion (global homology changes if and only if the
  reduced homology of the residue is nontrivial); the E²-page statement reduced to a corollary.
- Certificate class: `Pi`.
- Why math: an algebraic-topological mechanism on the gluing / mapping-cone construction.

### LT-08 (N) Functorialization of the spectral decomposition — **math**
- Locator: `N:§8.3` fourth.
- The volume's own words: "functorialization of spectral decomposition. Formulating Theorem One as a
  natural transformation between the coalescence operator and the spectral gap reading, so that a
  change of coalescence scheme appears as a natural transformation between functors rather than
  case-by-case computation."
- RECEIPT: Theorem One written as a natural transformation; each naturality square checked block by
  block; a change of scheme represented as a natural transformation between functors.
- Certificate class: `Pi`.
- Why math: a categorical restatement of a finite-state spectral result.

### LT-10 (E) Pair-by-pair independence of the ten channels — **math**
- Locator: `E:App-G G-6` (Chapter 6, §6.2, Assumption 1).
- The volume's own words: "item-by-item argument for the independence of the ten channels.
  Operational enumeration given, independence only declared."
- RECEIPT: for each pair of channels, a correlation test or a constructive counterexample; the
  inverse-proportional influence of channel number on ε* re-quantified pair by pair.
- Certificate class: `Pi`.
- Why math: a dependence claim on a declared finite channel family; the enumeration is a stipulated
  fixture, not an observation of nature.

### LT-11 (A) Derivability of the residual-closure clause from the two axioms — **math**
- Locator: `A:§7(5b)`; also `H:§8.4(3)`.
- The volume's own words: "independent derivation of the residual-closure clause" — whether, starting
  from the two axioms (information conservation, computability) and the definitions of the
  weight-preserving operations and the faithful substructures, the clause can be independently
  derived; if not, whether it can be proved not derivable under the two axioms.
- RECEIPT: either a rigorous derivation, or a non-derivability model satisfying both axioms in which
  the closure clause fails.
- Certificate class: `Pi`.
- Why math: an independence / non-derivability statement inside a formal axiom skeleton. Before
  migration, Theorem 2′ takes the closure clause as a condition and does not take the two axioms as
  the sole premise.

### LT-12 (L) Equivalence with the Selberg axioms S1–S4 — **math**
- Locator: `L:§8.5` open problem O-L2; cross-read with `L2`.
- The volume's own words: "Condition One plus Condition Two, under the multiplicative-closure
  constraint, is exactly equivalent to Selberg axioms S1 through S4."
- RECEIPT: prove both directions — absolute convergence, finite-order continuation, functional
  equation, Euler product; explicit generator and natural boundary — or exhibit a counterexample
  showing only one implication holds.
- Certificate class: `Pi`.
- Why math: an equivalence statement under the volume's own two conditions. Boundary: this cell is
  the internal avatar; it does not claim the Riemann Hypothesis and must not be filed as an RH row.
  O-L3 / O-L3b are benchmark anchors kept out of the main rows.

### LT-13 (M) Shock-window spectral gap rate conjecture — **math**
- Locator: `M:App-E E.1`.
- The volume's own words: "Does the spectral gap λ2(t) in the shock window satisfy
  `λ2(t) = c0 + c1(t*−t)^γ + o((t*−t)^γ)`", t tending to t* from below, c0 ≥ 0, c1 > 0, γ > 0?
  Numerical readings: c0 ≈ 1.8 × 10⁻⁴, γ ≈ 0.34; the pure logarithmic fit exponent 0.14 is the
  effective slope of the six-point window, not the asymptotic exponent.
- RECEIPT: the first-order asymptotic of λ₂(t) in the shock window; the source of the plateau term
  (discrete minimum-cell h³ lower bound versus continuous structure); the universality of γ in the
  nondegenerate shock point. The degenerate case is excluded and needs separate analysis.
- Certificate class: `Pi` for the asymptotic law; `Sigma` for the computed rate table.
- Why math: an asymptotic inside the Cole–Hopf / characteristic-cell model; no instrument series, no
  sealed physical slice.

---

### LT-14 (T) Non-orthogonal merge and the generalized Schur reduction — **math**
- Locator: `T:§5.2 T-1`; `T:§7.2`.
- The volume's own words: "When the three sectors are not orthogonal, G ≠ I and one must solve
  Hx = λGx. Restart: give an exact generalized Schur reduction on the quotient by the radical and
  prove that the least eigenvalue is still computable from the three principal compressions."
- RECEIPT: an exact generalized Schur reduction on the quotient by the radical, with a proof that
  the least generalized eigenvalue is recoverable from the three principal compressions; or an
  explicit positive-definite Gram counterexample where a proposed reduction fails.
- Certificate class: `Pi`; `Sigma` for finite exact matrix checks.
- Why math: finite symmetric pencils and rational linear algebra; no interface with the world.

### LT-15 (U) Equal-channel small coupling `μ = b` — **math**
- Locator: `U:§7.2 U-1`.
- The volume's own words: "when µ = b, D − µI has a zero eigenspace, S(λ, ε) diverges as λ → b,
  and the above expansion cannot take a limit."
- RECEIPT: the leading `ε`-order of the equal-channel degeneracy by a four-block Feshbach
  elimination on `C = E_μ(A) ⊕ E^⊥` and `Z = E_μ(D) ⊕ F^⊥`, or an exact counterexample to a
  proposed coefficient formula.
- Certificate class: `Pi`. Why math: finite matrix perturbation with a singular endpoint.

### LT-16 (V) Attainable domain and representable sets for general `n` — **math**
- Locator: `V:§7.3 V-3`; `V:§6.4 Proposition 6.4`.
- The volume's own words: "given `E ⊆ F_q^n`, whether a multilinear `f` with zero set `E` exists is
  equivalent to solving a linear system with `2^n` unknown coefficients and `q^n` equations."
- RECEIPT: a decision algorithm or full classification of representable zero sets for general
  `n,q`, with an exact independent recount at `(n,q)=(3,3)` giving 6561 functions and 3280 distinct
  representable zero sets.
- Certificate class: `Pi` for the general decision; `Sigma` for the finite census.
- Why math: a finite-field linear-feasibility and coding-theory object.

### LT-17 (W) Non-field coefficients and Tor terms — **math**
- Locator: `W:§7.2 W-1`.
- The volume's own words: "If the coefficient ring is replaced by a general commutative ring R, the
  E2 page can still be defined ... but the constant-diagram formula must be replaced by the
  Künneth exact sequence, with a `Tor_1^R` term."
- RECEIPT: the chain-complex diagram over `R`, the explicit `Tor_1^R(H_p(K),H_q(B))` computation,
  and the interaction of the Tor term with `d2`; or a finite `R`-coefficient counterexample where
  the field formula fails.
- Certificate class: `Pi`. Why math: homology of finite chain complexes over a commutative ring.

### LT-18 (X) Non-regular hypergraph tight-value boundary — **math**
- Locator: `X:§6.1 X-5`.
- The volume's own words: "Theorem 3.2 gives only the sandwich between `n/r` and `m/d_min`; the
  exact fractional matching value of a non-regular hypergraph generally has no closed form and
  requires an LP solve."
- RECEIPT: an exact fractional vertex-cover value for registered non-regular 3-uniform
  hypergraphs, a closed form or a proof that the sandwich is tight only on a stated subclass.
- Certificate class: `Pi`; `Sigma` for exact rational LP readings.
- Why math: a finite rational linear program on an explicit hypergraph.

---

## What a reader should not conclude

- That these eighteen are the series' full debt. They are the cells with a stateable receipt. The
  internal open items in F, G, K, L1, L2, L3, P, Q, O, O2 are either closure-shaped bookkeeping,
 乙 partial results, or benchmark-adjacent famous problems; a cell with no receipt candidate is a
  note, not a bounty.
- That a `Sigma` receipt settles the surrounding thesis. A receipt is a row. The thesis is the
  thirty volumes.
- That the classification is the volumes' own. It is the mining's, made under the three courts'
  admission rules, and it is written down so that it can be attacked line by line.
