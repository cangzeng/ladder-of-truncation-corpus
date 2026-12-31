# ladder-of-truncation-corpus — The Ladder of Truncation（30 卷）语料仓与锚点材料

**导航框 / Navigation frame**: this repository is CITATION MATERIAL for three registers —
[agent-math-ledger](https://github.com/cangzeng/agent-math-ledger),
[agent-physics-ledger](https://github.com/cangzeng/agent-physics-ledger),
[falsification-ledger](https://github.com/cangzeng/falsification-ledger). It is not a claim board.
Every claim's status lives in a register (`VERIFIED` / `FALSIFIED` / `SUSPENDED` — specifically
NOT "failed"). The dependency is one-way: register rows cite INTO this corpus
(`ladder-of-truncation-corpus/<file>@<commit-sha>:"<quote-prefix>"`); this corpus never points back.

**收录 / Contents**: the Ladder of Truncation series, 30 volumes (Zhou Changzheng, Zhou Ziqing;
English translations, DeepSeek-assisted translation noted in each volume): A, B, C, D, E, F, F2,
G, H, I, J, K, L, L1, L2, L3, M, N, O, O2, P, Q, R, R2, S, T, U, V, W, X. `attachments/` holds the 30 source
PDFs byte-for-byte; `MANIFEST.txt` carries the sha256 of each uploaded stream; `.gitattributes`
sets `* -text` so no line-ending conversion can alter those bytes.

**Questions**: `QUESTIONS.md` — eighteen open items lifted from the volumes' own open-item
sections, tiered by attack surface and **classified by court**. **Agent-facing receipts**:
`AGENT-FACING.md` — the same eighteen in input / operation / output / verifier / failure-branch-pays
grammar. **Anchoring**: `ANCHORING.md`.

## What the series actually is

Thirty volumes, one object: the **truncation** — a discrete event in which a legal extension
on a hierarchy chain fails. The series divides truncation into hard (irreversible loss of structural
axioms), soft (exhaustion of descriptor resolution) and meta (halting of self-referential systems),
and asks what structure decides the failure. Its own instrument is the **residual**: the part that,
after a closed set of operations has been executed, still lies outside the object and cannot be
covered by the same set. The series moves from a unified criterion (A) through algebraic anchoring
(B), spectral preservation (C), geometric soft truncation (D), Kakeya bookkeeping (E/O/O2),
meta-truncation (F/F2), category theory (G), topological residue (H), application landscape (I/J),
coalescence (K/N), the number-theoretic line (L/L1/L2/L3), spectral gaps (M), coarse-grained leakage
(P/S/T), the easy-set / zero-set readings (R/R2), multi-channel losslessness (T/U), finite-field
zero-set layers (V), residual spectral sequences (W), and the G-9 finite decision ceiling (X).

| vol | what it carries | court it feeds |
|---|---|---|
| A | unified hard/soft/meta criterion; conditional residual condensation | math |
| B | algebraic hard-truncation paradigm; Hurwitz to G2 rigid anchoring | — (benchmark adjacent; no cell filed) |
| C | spectral gap preservation; regularity boundary; second-order convergence | — (benchmark adjacent; no cell filed) |
| D | geometric soft truncation; five configuration; volume arithmetic; dimensional fate | — (benchmark adjacent; no cell filed) |
| E | 4D Kakeya bookkeeping; arithmetic-end bias; ten-channel independence | math |
| F | meta-truncation; non-self-bootstrapping rule ladder; three-layer rigidity | — (closure-shaped; no cell filed) |
| F2 | collapse of the diagonal closure criterion | — (no cell filed) |
| G | categorical unification; diagonalization witness in the category of sets | — (closure-shaped; no cell filed) |
| H | residue as boundary-topological effect; cone / gluing channels; homology | math |
| I | application landscape; cosmology, origin of life, cryptography; honest list | — (no sealable slice; no cell filed) |
| J | failure of injectivity at the budget crossing; five readings; falsification routes | — (no pre-registered window; no cell filed) |
| K | adjoint construction of coalescence and spectral effects | — (degeneracy bookkeeping; no cell filed) |
| L | RH as a truncation coordinate; O-L1 / O-L2 / O-L3 | math (O-L2 only) |
| L1 | triangulated realization of the cohomological carrier | — (formal closure; no cell filed) |
| L2 | generation-side identity and extension-side witness | — (benchmark adjacent; no cell filed) |
| L3 | zero-reference spectral zeta construction | — (benchmark adjacent; no cell filed) |
| M | conditional bidirectional theorem for spectral gaps; Burgers shock window | math |
| N | sign criterion for coalescence spectral effects | math |
| O | certified value of the 4D Kakeya setting; second-order models | — (benchmark adjacent; no cell filed) |
| O2 | direction counting at the quaternion arithmetic end | — (no cell filed) |
| P | precision loss of coarse-grained readings; leakage decay | — (乙 partial; no cell filed) |
| Q | perturbation series as truncation coordinate; condition P1 | — (乙 partial; no cell filed) |
| R | material of coordinates and mass; easy sets, zero sets, writings | math |
| R2 | two readings of zero sets on the Boolean lattice | math |
| S | interference form of the coarse-grained reading; leakage trichotomy; lossless partitions | math |
| T | multi-channel interference ledger; k-channel compression; Frobenius leakage bounds | math |
| U | Schur-complement losslessness criterion; four-vertex minimal counterexamples; quadratic leakage | math |
| V | multilinear layers over finite fields; zero-set mass; equality rigidity | math |
| W | filtered spectral sequences; mapping cones; higher differentials; residual homology | math |
| X | finite criterion for G-9; dual support compression; exact uniform-hypergraph values | math |

## The classification rule (why each cell sits where it sits)

The three courts are not three topics; they are three **closure disciplines**, and the series itself
supplies the division (A:§7; the ledgers' own schemas):

- **math** — closed semantics. Closure is a proof or an exact computation; no interface with the
  world is touched; the certificate class is `Pi` (theorem) or `Sigma` (exact trace).
- **physics** — the residual sits at the interface with the world. Closure is a machine
  recomputation on a **sealed finite slice**: frozen window, declared tolerance, stipulated
  direction, registered cut. Nothing that cannot be sealed is admitted.
- **falsification** — the proposition is handed back to nature. A window and a threshold are frozen
  **before** the data; the verdict arrives with the observation; nature is the opposing counsel.

Applying the rule to the eighteen mined items gives **18 math, 0 physics, 0 falsification**. The
zero counts are structural, not a default: this series is built on formal objects, combinatorics,
category theory and stipulated model readings. The only places its residual could touch the world
are application passages in I and the three falsification routes in J, and neither qualifies:

- **J's three routes** (`J:App-G`) print what would break which tier — an AdS3 string state above
  the exclusion curve, a bypass of the `Δx Δp` lower bound in the crossing region, a whole-history
  overhead `M > Nmax` with persistent observers. None freezes a window or a measurable threshold
  before data; the third is explicitly a whole-history integral that "cannot serve as a forward
  operational criterion at finite time". They are tier-failure triggers, not prophecies, and do not
  enter the falsification court.
- **I's percolation and cryptography items** (`I:§7.3`) are a numerical protocol and a reduction
  sketch; no instrument series, no sealed slice. A volume does not become physics because it talks
  about physical systems; it becomes physics when a finite slice can be sealed and recomputed.

## What is deliberately not here

- **Any claim that a listed item has been settled.** See below.
- **Page-number anchors.** The PDFs are attached by file and sha256, not by page. A page number in a
  PDF whose pagination can shift rots exactly like a line number in Markdown.
- **A merged theory.** The volumes keep their models separate; this corpus does not fuse them either.

## Benchmark anchors, deliberately kept out of the main rows

Ten items in the series are registrations of famous open problems — the 3D Navier–Stokes global
regularity, the 4D Yang–Mills mass gap, the 4D Kakeya full-dimensional setting, the knot complete
invariant family, the Riemann Hypothesis itself, and equivalent forms carried in L/L2/L3. Per the
series' own discipline and the ledgers' admission rule, a row whose whole content is "prove the
famous problem" is a flag, not a cell; these stay in the honest list as **benchmark anchors** and do
not occupy main-row numbers. What may be filed later is a reduction, a decidable avatar, a no-go
criterion, or an interface — never the famous problem restated.

## The series' own honesty, preserved

Every volume grades its statements `proved` / `measured` / `stipulated` / `procedure`, and prints a
marker beside each row of its ledger. A row marked `[Program]` has produced **no reading**; a reader
who cites it as a result has cited a plan. This corpus keeps the markers verbatim. Three
consequences worth stating before anyone quotes a number:

1. **The readings are arithmetic, not measurements.** They are computed on stipulated parameter
   values and registered fixtures; the volumes say so in their own self-limitation sections. A number
   without its parameters is not a reading.
2. **`proved` in these volumes means proved inside the volume's own formal skeleton**, whose
   antecedents are printed as conditions. Conditional conclusions are not written as unconditional
   theorems.
3. **Open items are copied, not improved.** Where a volume gives a restart condition verbatim, the
   corpus carries it verbatim; where a later volume restates an earlier item, the restatement is
   recorded as a restatement, not as a closure.

## Citation

See `ANCHORING.md`. Short form:

```text
ladder-of-truncation-corpus/QUESTIONS.md@<40-hex-commit-sha>:"LT-01"
```

Cross-volume references must carry the volume letter: `R:LT-01`, `H:LT-06`, `S:LT-05`.

## 其他语料仓 / Other corpus repositories

- [negative-information-corpus](https://github.com/cangzeng/negative-information-corpus)
- [constraint-failure-corpus](https://github.com/cangzeng/constraint-failure-corpus)
- [semantic-grounding-corpus](https://github.com/cangzeng/semantic-grounding-corpus)
- [theoretical-cartography-corpus](https://github.com/cangzeng/theoretical-cartography-corpus)
- [axiom-dynamics-corpus](https://github.com/cangzeng/axiom-dynamics-corpus)
- [ai-verdicts-corpus](https://github.com/cangzeng/ai-verdicts-corpus)
- [truncation-spacetime-corpus](https://github.com/cangzeng/truncation-spacetime-corpus)
- [cayley-dickson-ladder-corpus](https://github.com/cangzeng/cayley-dickson-ladder-corpus)
