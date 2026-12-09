# Infinitely many irrational ζ(2n+1) in Lean 4 (Rivoal / Ball–Rivoal, formal-conjectures' statement)

Author: Sky ([@ChironTheCentaur](https://github.com/ChironTheCentaur)). Standalone package, 2026-11-27.

> **AI disclosure.** The Lean proofs and this package were written with AI assistance (Claude, by Anthropic), under
> the author's direction. The result is listed only because the Lean kernel checks it here and `#print axioms`
> shows nothing beyond Lean's three standard axioms (`propext`, `Classical.choice`, `Quot.sound`).

## The theorem

Rivoal (2000), Ball–Rivoal (2001): infinitely many of the values ζ(3), ζ(5), ζ(7), … are irrational.

```lean
namespace RiemannZetaValues

theorem infinite_irrational_at_odd :
    { n : ℕ | ∃ x, Irrational x ∧ riemannZeta (2 * n + 1) = x }.Infinite
```

Same name and statement, token for token, as google-deepmind/formal-conjectures
(`FormalConjectures/Wikipedia/RiemannZetaValues.lean`, commit `ea8e3e19`, category research solved, proof `sorry`).
formal-conjectures is on another Lean toolchain and cannot be imported, so the statement is checked twice: by text
(`Palomar/comparator.json` (historically `ball_rivoal_fc_fidelity.py` at commit `f98cb073c8`)) and by elaborating formal-conjectures' statement text in its own namespace and
comparing the resulting `Expr` with our theorem's type (`Palomar/comparator.json` (historically `BallRivoalFCExprFidelity.lean` at commit `f98cb073c8`)). No hypothesis: no
RH, no GRH.

## The proof

Sprang's elementary route (J. Sprang, arXiv:1802.09410, §§1–3), in eight rungs:

1. `Endgame`: if only finitely many ζ(2k+1), k ≤ M, were irrational, a fixed integer polynomial Q with Q(2^{2k+1}) = 0
   for k ≤ M combines Sprang's linear forms into integers that tend to 0 yet are eventually nonzero.
2. `PartialFrac`: integral partial-fraction expansions of Sprang's rational functions R_n^{(D)}.
3. `SprangR`: the sums r_n^{(D,j)} are linear forms in odd zeta values with d_n-integral coefficients.
4. `SprangL14`, `SprangL15`, `HurwitzSum`: Sprang's Lemmas 1.4 (corrected) and 1.5, summing over divisors.
5. `DnGrowth`: d_n = lcm(1..n) ≤ e^{(1+ε)n}, from ψ(x) ~ x (`LeanClassics.PNT`).
6. `UpperBound`: d_n^s r_n → 0.
7. `Sandwich`, `Unimodal`, `PeakWidth`: the ratio of linear forms tends to 2^{β+1} − 1.
8. `Assembly`: Sprang's forms exist for every m, hence the theorem.

The mathematics is Rivoal's, Ball–Rivoal's and Sprang's; the formal proof is ours.

## Other Lean work we know of (searched 2026-11-27)

| where | what it has |
|---|---|
| google-deepmind/formal-conjectures `Wikipedia/RiemannZetaValues.lean` | the statement, proof `sorry`, no `formal_proof` link |
| formal-conjectures pull requests 2474, 3002, 3033 (closed) | "formally solved" submissions, closed unmerged |
| epoch-research/LeanOpenProblems | the statement (benchmark copy), no proof |
| this package | formal-conjectures' exact statement, proved |

Searched by GitHub code search (default branches only) and formal-conjectures' PR list. "None found" is a search
result with those limits, not proof that nothing exists.

## What is in the package

The import closure of the result, 155 modules (57084 lines of Lean) under their original module names.
`Zeta23/` is a subset of Anthropic's zeta-23-lean (Apache-2.0, `LICENSE.zeta23`, `NOTICE.zeta23`), ported to Lean
v4.35.0, used for ψ(x) ~ x. Only Mathlib (pinned at `56a005855ea17e0b0958f73ec801ae140b0a1679`) is fetched at build time. Source commit:
`6735f128ba33172908aead33feebb035fb70d6e6`.

## Verify it

At this submitted revision:

```
python3 check.py
```

It verifies every file listed in `MANIFEST.sha256` against the shipped bytes, runs `lake exe cache get` and
`lake build` (every module in the build closure), and runs `lake env lean AxiomAudit.lean`:

* `AxiomAudit.lean`: 244 `#print axioms` lines matching `AUDIT.txt`. PASS requires every listed declaration to
  report only standard axioms (`propext`, `Classical.choice`, `Quot.sound`) and the set of reported names to equal
  the set listed.
* `MANIFEST.sha256`: every shipped Lean source, audit, Palomar packaging, and Lake manifest/toolchain file hashes
  to the committed bytes.

It writes `CHECK_RESULT.json` and exits 0 only on PASS. On Windows, clone with `git clone -c core.autocrlf=false`
(or rely on `.gitattributes`) so line endings match `MANIFEST.sha256`.

### Historical negative-control & statement-fidelity checks

The earlier planted-`sorry` test (`PlantedSorry.lean`), negative-control mutation suite (`controls/`), and standalone
fidelity script were executed at the historical pre-Palomar standalone commit `f98cb073c8` of this repository. Those
intentionally failing Lean control files were removed when packaging this repository for Palomar Registry so the
submitted tree contains no planted `sorry` or broken control modules; in this revision, statement comparison against
the challenge declarations is mechanically checked via `Palomar/comparator.json` and `Palomar/Challenge.lean`.
