# ANCHORING.md — how a register row points at this repository

Every row citing this corpus uses one form:

```text
ladder-of-truncation-corpus/<file>@<40-hex-commit-sha>:"<quote-prefix>"
```

Rules:

1. **The sha is a commit, not a branch.** `main` moves; a citation must not. If a file changes
   later, old rows keep their old sha and stay true.
2. **Quote-prefix, not line number.** Line numbers rot on the first edit; a short verbatim prefix
   (ten to twenty characters) survives and is greppable.
3. **Cross-volume references carry the volume letter:** `R:LT-01`, `H:LT-06`, `S:LT-05`, `M:LT-13`.
   The letters are the series' own file labels (A, B, C, D, E, F, F2, G, H, I, J, K, L, L1, L2, L3,
   M, N, O, O2, P, Q, R, R2, S, T, U, V, W, X), not this repository's ordering — a bare `LT-01` is ambiguous the
   moment a second volume contributes one.
4. **Two forms, one direction of strengthening.** The question anchor points at `QUESTIONS.md` /
   `AGENT-FACING.md`. A row may add a second, volume-level anchor of the form
   `attachments/text/LT-<vol>.md@<sha>:"<quote-prefix>"`, with the volume letter preserved. Adding
   is allowed; replacing the weaker anchor with the stronger one is allowed; silently dropping an
   anchor is not. `MANIFEST.txt` binds each attached PDF to its sha256.
5. **A row that cites nothing is not citing this repository.** Empty `source_anchor` is a
   registration defect, not a stylistic choice.

## Known weaknesses, stated

**The in-body "Paper X" letters are not this repository's volume letters.** The volumes were written
as a sequence and several still refer to an older paper numbering. A quote-prefix taken from an
in-body reference therefore locates a sentence, not a volume. Anchors must use the **file** letter;
where a row needs the in-body reference too, both are printed and the mismatch is recorded rather
than smoothed.

**The text track is a rendering, the PDF is the source.** `attachments/text/LT-*.md` was extracted
page by page with page markers as HTML comments; the extraction drops ligatures, hyphenation across
line breaks and mathematical glyphs. The quote-prefix survives that damage because it is short and
chosen from prose; a quote that crosses a formula does not. When a quote matters, take it from the
PDF and check `MANIFEST.txt`.

**An anchor into `QUESTIONS.md` proves the question is filed here.** It does not prove the question
is the volume's own open item — that claim rests on the mining pass. This corpus can point at the
exact PDF by sha256, but not at a page: the quote-prefix is the locator.

## Discipline

- Readings are registered, never promoted. A `measured` row in a volume is an arithmetic reading
  under stipulated parameters, not an observation of the world.
- `[Program]` means no reading has been produced. A row citing a `[Program]` item as a result has
  cited a plan.
- "not detected" is never written as "nonexistent".
- A row's status lives in a register, never here. This corpus has no status column, on purpose.
- Famous-problem registrations (RH, 3D NS, 4D Kakeya, YM, knot invariants) are benchmark anchors;
  they do not occupy main-row numbers.
