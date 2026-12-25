# Reproducible Verification Report · Erdős Problem 1176

This document records the clean-room public Linux verification runs for **Erdős problem 1176** (`jrusakie/erdos-1176`, branch `main`, Lean `v4.34.1`).

## Scope

This reproducibility revision (**v3**) updates only the verification workflow (`.github/workflows/lean.yml`), adds `--full` to `verify.sh`, updates `README.md` and `SHA256SUMS`, and publishes this report.

- **Mathematical text (`1176.pdf`, `1176.tex`)**: unchanged from editorial revision **III-C3c** (`b2f0c45ffa9ea683544ee1d1499414377af904cd`).
- **Lean formalization**: all **105** `.lean` files across `lean/` and `checks/` are byte-for-byte identical across `aebbeadb` (III-C3b), `b2f0c45f` (III-C3c), and this revision, with combined SHA-256 inventory digest:
  ```
  e4a9c68149d930adb9ccc51542446521f9788f20407e79a8d3fb8768e3ffc7b6
  ```
- **Palomar Registry**: [PALOMAR-2026-12-25-000081 v2](https://palomar-registry.org/entry.html?id=PALOMAR-2026-12-25-000081&version=2) (branch `palomar-1176`, commit [`fb02e637b73398bbf8e3215ad110d60563b4a06a`](https://github.com/jrusakie/erdos-1176/tree/fb02e637b73398bbf8e3215ad110d60563b4a06a), Lean `v4.36.0`, draft III-C3c) remains current and unaffected.

## Clean-room execution policy

Each public run below executed on an ephemeral GitHub-hosted `ubuntu-24.04` (`x86_64`) runner with:

1. **No GitHub Actions cache**: `use-github-cache: "false"` in `lean-action`, verified both by `test ! -e lean/.lake` prior to building and by `0` cache-restore events in the raw job logs.
2. **Official Mathlib cache only**: `use-mathlib-cache: "true"` (`https://cache.mathlib.org/mathlib4`, `8,908` decompressed files), matching independent third-party rebuilds.
3. **Full from-scratch compilation of all project modules**: all **82** local Lean modules compiled from source (`Built=82`, `Replayed=0` during the build step; `9,007` total Lake jobs, `0` errors).
4. **Explicit `leanchecker` in `lean-action`**: `leanchecker: "true"` on `OAI.SetTheory.PartitionConsistency`, `Erdos1176`, `Puente`, `Positiva`, `Interfaz`, and `Conjunta` (`82` modules).
5. **Independent axiom audit, dual-kernel replay, mutations and regressions**: `axiom-audit` on `Erdos1176` (`851` declarations) plus `verify.sh --dual` (`Check.lean`, `Joint.lean`, empty-kernel replay of all `14` root theorems over their `8,238`-constant transitive closure in both Lean and Lean4Lean, `13` independent specification modules, `14` mutation tests, and `44/44` regression tests).
6. **Empty-environment `leanchecker --fresh` on both branches**: sequential execution of `leanchecker -v --fresh Erdos1176` and `leanchecker -v --fresh Conjunta` with `LEAN_NUM_THREADS=1`.
7. **Uploaded artifacts**: each run uploads `report.json`, `REPORT.md`, environment metadata, and full verification logs (`90`-day retention).

## Verified public Linux runs

| Target revision | Commit SHA | GitHub Actions run | UTC completed | Project build | `leanchecker --fresh Erdos1176` | `leanchecker --fresh Conjunta` |
|---|---|---|---|---|---|---|
| **III-C3b** *(evaluated in [dxqnfr](https://erdosproblemaday.com/submission/dxqnfr))* | [`aebbeadb3e40f85d37f23c5462c4382b608ce089`](https://github.com/jrusakie/erdos-1176/tree/aebbeadb3e40f85d37f23c5462c4382b608ce089) | [Run 51800568366](https://github.com/jrusakie/erdos-1176/actions/runs/51800568366) | `2026-12-25T16:06:05Z` | `82/82` built from source (`0` replayed), `9,007` jobs | Exit `0` (`32:00.57`, RSS `8,726,848 KB`) | Exit `0` (`33:16.71`, RSS `8,749,552 KB`) |
| **III-C3c** *(editorial revision with ORCID)* | [`b2f0c45ffa9ea683544ee1d1499414377af904cd`](https://github.com/jrusakie/erdos-1176/tree/b2f0c45ffa9ea683544ee1d1499414377af904cd) | [Run 51800571776](https://github.com/jrusakie/erdos-1176/actions/runs/51800571776) | `2026-12-25T15:57:55Z` | `82/82` built from source (`0` replayed), `9,007` jobs | Exit `0` (`30:39.53`, RSS `8,727,028 KB`) | Exit `0` (`31:05.64`, RSS `8,753,096 KB`) |

Workflow commit used for both runs: [`5002e4a5525fed241385ec0cf6114d34b050c345`](https://github.com/jrusakie/erdos-1176/tree/5002e4a5525fed241385ec0cf6114d34b050c345).
For the latest run on `main` HEAD (including this file), see the [Lean workflow runs](https://github.com/jrusakie/erdos-1176/actions/workflows/lean.yml).

## Shared check results (identical across both runs)

- **Runner**: `github-hosted`, `Linux-7.0.0-1020-azure-x86_64-with-glibc2.39`
- **Source inventory**: `LEAN SOURCES OK 105`, `MANIFEST OK 131`, `SOURCES OK`
- **Formal Conjectures comparison**: exact match against upstream commit `e67fd72ee1f47cc0f1056536be90f642ba124d55` (`Statement.lean` SHA-256 `f96ffabb0ba25d2ed4c2bed98bc13e1629072ddbfe489ccba739700c864fadb8`)
- **`axiom-audit`**: `851` declarations under `Erdos1176`, all within `[propext, Classical.choice, Quot.sound]`
- **Empty-kernel closure replay (`ReplayCierre.lean`)**: `CLOSURE OK 8238 d6cfc424be504a0c822103ef84b613ed0575bb35bab6f0c309780d2b335dbdb6` (`0` unsafe/partial constants; axioms `[Classical.choice, Quot.sound, propext]`)
- **Lean4Lean dual-kernel replay**: `BOTH ACCEPT P -> P`, `BOTH REJECT P -> Q (declTypeMismatch)`, `Lean4Lean added 7448 declarations`, `14/14` root theorems `BOTH OK`
- **Regression suite (`checks/regression.py`)**: `44/44` expected outcomes (`0` false positives, `0` false negatives)
- **Final status**: `Verification passed.` and exit status `0` on both `leanchecker -v --fresh Erdos1176` and `leanchecker -v --fresh Conjunta`

## Pinned toolchain, checkers and Lake packages

| Component | Pinned version / commit |
|---|---|
| Lean toolchain | `leanprover/lean4:v4.34.1` (`commit 5045d0056413266e57c625dcd7c365b10e377c52`, Release) |
| `leanprover/lean-action` | `841eaf6e2f0625d0822542fb7d8c2ebde453927c` |
| `digama0/lean4lean` | `0985461090fdbfc0d69aaf3454bbf9fc25679431` (archive SHA-256 `683b446613497752d15b9f99731306d4e5ed9fb427e0c9c763a5ae787a771423`) |
| `google-deepmind/formal-conjectures` | `e67fd72ee1f47cc0f1056536be90f642ba124d55` |
| `mathlib` | `d13f23b723b8a846827a245b89c10fc7d3f11612` |
| `batteries` | `f2effa3d803fda822b1f97b806c47cf2adfbcbc2` |
| `aesop` | `355695d523e41d0554926416cba2a2b3544fbbc9` |
| `Qq` | `6a489d9af5d0c47e5b259e2e8bcdfc1811b5a259` |
| `proofwidgets` | `106ff4fafc74ef4ac99d81dbf3ab399118f497a5` |
| `importGraph` | `e928b72544873815af278d38681b31c0293588e3` |
| `LeanSearchClient` | `ddf04cf3949fa556442341e87d47f9f6e6074707` |
| `plausible` | `118aa17ee84656b8bd727fef7c458ee8c833385c` |
| `Cli` | `e92c9f15fdfacc8536f31cfb3b7ad26c3c8cd204` |

## SHA-256 digests of verified revisions

| Revision | Artifact | SHA-256 |
|---|---|---|
| All (`aebbeadb`, `b2f0c45f`, `main`) | 105 Lean source files (inventory) | `e4a9c68149d930adb9ccc51542446521f9788f20407e79a8d3fb8768e3ffc7b6` |
| All (`aebbeadb`, `b2f0c45f`, `main`) | 8,238-constant transitive closure | `d6cfc424be504a0c822103ef84b613ed0575bb35bab6f0c309780d2b335dbdb6` |
| III-C3b (`aebbeadb`) | `SHA256SUMS` (131 files) | `1658cdeb1ed718434986c58f5fec8d6593545878d0a26f4332dcd350d59b543d` |
| III-C3b (`aebbeadb`) | `1176.pdf` | `21dcf1983a7de124e08e22e98a199840761c4f173be567d606349c2a6ae82832` |
| III-C3b (`aebbeadb`) | `1176.tex` | `bb64904305ce622378dc0f193e5687682a7f43eedbb2519b861680ba9ab5466b` |
| III-C3c (`b2f0c45f` and `main`) | `1176.pdf` | `e3f12f773b8e68602e8ce44e61d943b29767c77ab6a3a7efec744f5567a5e205` |
| III-C3c (`b2f0c45f` and `main`) | `1176.tex` | `c2d7338eee7f2dbbae386f7d7178485ed262592cdc22afdb8f1cd0697efce777` |
| III-C3c (`b2f0c45f`) | `SHA256SUMS` (131 files) | `5ca3069c8f7a3cb580120ea788563c273c8dd67d08c9eebee5771b26609a9234` |

## Reproducing locally or in GitHub Actions

From a clean checkout with no pre-existing `lean/.lake`:

```bash
bash verify.sh --sources
(cd lean && lake exe cache get)
bash verify.sh --full
```

`bash verify.sh --full` executes the entire verification pipeline: manifest and Formal Conjectures checks, from-scratch build, axiom reports, Lean and Lean4Lean dual-kernel replay, mutation and regression suites, and `leanchecker -v --fresh` on both `Erdos1176` and `Conjunta`.

On GitHub Actions, trigger [`.github/workflows/lean.yml`](.github/workflows/lean.yml) via `workflow_dispatch` (leaving `target_ref` empty to verify `main`, or passing any historical commit SHA).
