# Erdős problem 1176 · Simultaneous chromatic number

**Juan Rusakiewicz Serna** · *Independent Researcher, Spain*<br>
[juan@rusakiewicz.com](mailto:juan@rusakiewicz.com) · [ORCID 0009-0005-3830-8689](https://orcid.org/0009-0005-3830-8689)

[![Palomar](https://data.palomar-registry.org/badges/PALOMAR-2026-12-25-000081.svg)](https://palomar-registry.org/entry.html?id=PALOMAR-2026-12-25-000081)

[Research draft III-C3c](1176.pdf) · [LaTeX source](1176.tex) · [Joint theorem](lean/Conjunta.lean) · [Reproducibility report](REPRODUCIBILITY.md) · [Verification runs](https://github.com/jrusakie/erdos-1176/actions/workflows/lean.yml)

**Result for review.** Assuming ZFC is consistent, the two theories $\mathrm{ZFC}+\mathrm{GCH}+Q$ and $\mathrm{ZFC}+\mathrm{GCH}+\neg Q$ are each consistent. Thus neither ZFC nor ZFC + GCH decides $Q$ under that assumption.

Here $Q$ says that every graph of chromatic number $\aleph_1$ has an $\omega_1$-edge colouring such that every countable vertex colouring has **one class spanning all edge colours**. The vertex set may be arbitrarily large.

The negative construction adds a graph on $\omega_1$ of uncountable chromatic number for which every binary edge colouring has a countable partition of the vertices into homogeneous sets. For any proposed edge colouring, mark only the edges of colour zero. Each piece of the partition misses either zero or one.

[Howe, Huffman, Kohlmeyer and Kruer, Theorem 1.1](https://hexagonmath.org/pdf/2611.00585v1) gave a negative consistency result assuming a Woodin cardinal. The construction here removes that hypothesis in the implication. The positive consistency theorem is due to [Hajnal and Komjáth, Theorem 1, pp. 91–92](https://kope.web.elte.hu/html/hajkosimult.pdf), specialized to $\kappa=\aleph_0$. This draft awaits human review and makes no claim of priority.

## Version history and review scope

| Version | What the record covers |
|---|---|
| [e892f16](https://github.com/jrusakie/erdos-1176/tree/e892f1608346d4b0fddda6e27af35d81a991b3c9) | The [original GitHub Actions run](https://github.com/jrusakie/erdos-1176/actions/runs/51138239219) and the [AI assessment marked VERIFIED](https://erdosproblemaday.com/submission/5xek6z) refer to this commit. The AI reviewer read the CI logs and §1 of the paper. It did not independently rebuild the project or review the remaining sections. |
| [c2c87bb](https://github.com/jrusakie/erdos-1176/tree/c2c87bbb45b11f3fe9b1222f989adfe6713e39c4) | Expanded the author's name. The Lean sources and verification scripts were unchanged. |
| [III-C3b](https://github.com/jrusakie/erdos-1176/tree/aebbeadb3e40f85d37f23c5462c4382b608ce089) | Adds the formal transfer, the positive direction, joint conclusions, checks and appendices. Independently rebuilt (9,007 jobs) and marked `VERIFIED` at [Erdős Problem a Day (`dxqnfr`)](https://erdosproblemaday.com/submission/dxqnfr). See the [initial run](https://github.com/jrusakie/erdos-1176/actions/runs/51486281485) and the [clean cache-free Linux run with `leanchecker --fresh`](https://github.com/jrusakie/erdos-1176/actions/runs/51800568366). |
| [III-C3c](https://github.com/jrusakie/erdos-1176/tree/b2f0c45ffa9ea683544ee1d1499414377af904cd) | Editorial revision of III-C3b. Updates the first page, PDF metadata, citation and documentation. The mathematical text, Lean sources and checks are unchanged. See the [clean cache-free Linux run with `leanchecker --fresh`](https://github.com/jrusakie/erdos-1176/actions/runs/51800571776). |
| v3 (reproducibility) | Technical reproducibility update on `main`: disables GitHub Actions build caching (`use-github-cache: false`), enables `leanchecker` in `lean-action`, runs `leanchecker --fresh` on both `Erdos1176` and `Conjunta`, adds `verify.sh --full`, and publishes [REPRODUCIBILITY.md](REPRODUCIBILITY.md). Draft III-C3c and all 105 Lean sources are unchanged. |

[Palomar v2](https://palomar-registry.org/entry.html?id=PALOMAR-2026-12-25-000081&version=2) ([v1](https://palomar-registry.org/entry.html?id=PALOMAR-2026-12-25-000081&version=1)) records three declarations from the [Lean 4.36.0 port](https://github.com/jrusakie/erdos-1176/tree/fb02e637b73398bbf8e3215ad110d60563b4a06a) (v1: [`9d1155ba`](https://github.com/jrusakie/erdos-1176/tree/9d1155ba7234311733b1338f9c63381654b9f416)). They cover the interpretation of $Q$ in `ZFSet`, the two relative consistency implications with GCH and the four nonderivability statements. Palomar v2 includes draft III-C3c and verified ORCID metadata. The instructions below apply to the Lean 4.34.1 development on this branch.

When citing the draft, include the full commit from `git rev-parse HEAD` and the [citation metadata](CITATION.cff). The [SHA-256 inventory](SHA256SUMS) covers the files of this revision except the inventory itself. It checks file identity, without establishing priority or authorship.

## What to check first

1. [Statement](lean/Erdos1176/Statement.lean) gives the [Formal Conjectures proposition](https://github.com/google-deepmind/formal-conjectures/blob/e67fd72ee1f47cc0f1056536be90f642ba124d55/FormalConjectures/ErdosProblems/1176.lean). [The comparator](checks/compare.py) pins the full local file and both upstream snapshots before comparing the excerpts. Redefining a name outside the excerpt changes the result of the check.
2. [Sentence](lean/Erdos1176/Proof/Sentence.lean) encodes $Q$ in the language of membership and equality. [Bridge](lean/Erdos1176/Proof/Bridge.lean) identifies its interpretation in Lean's universe of sets with the graph statement. [A separate specification](checks/c3/Especificacion.lean) checks the readings of $Q$, GCH and the ZFC axioms over an arbitrary membership relation. See [the proof calculus](lean/OAI/SetTheory/PartitionConsistency/Logic/Proofs.lean) and [the schemas](checks/Esquemas.lean).
3. [Godel](lean/Puente/Godel.lean) proves `Puente.main_relative_consistency` for the negative direction by interpreting constructibility and forcing. [Interfaz](lean/Interfaz.lean) handles two separate additional axioms. [Final](lean/Positiva/Final.lean) proves `Positiva.positive_relative_consistency` and combines both directions. [Conserva](lean/Positiva/Conserva.lean) treats preservation of GCH.
4. [Conjunta](lean/Conjunta.lean) checks the exact theories, gives both implications in terms of closed proofs of contradiction and derives non-derivability over ZFC. [Calculo](checks/c3/Calculo.lean) explains why the nonempty-domain condition matters. [SemanticaFinal](checks/c3/SemanticaFinal.lean) restates the joint conclusion in terms of two separate models.

The formal argument uses completeness in Lean's metatheory. It does not claim a primitive recursive transformation of derivation codes proved in weak arithmetic. The older semantic theorem [`exists_model`](lean/Erdos1176/Proof/Main.lean) is a distinct conclusion. Section 8 of the paper describes differences between the formal and paper constructions.

## Reproduce the checks

Use a clean checkout, Bash, Python 3.9 or later, Git and a [Lean toolchain manager](https://lean-lang.org/install/). Keep logs and temporary files outside the checkout. The inventory excludes `.git`, `lean/.lake` and Python bytecode cache directories. The project pins Lean and Mathlib to 4.34.1.

```bash
bash verify.sh --sources
(cd lean && lake exe cache get)
bash verify.sh
```

The first command needs no Lean installation or network. The default verification builds both directions, checks axiom reports, replays the project modules against their imports, reconstructs the [fourteen selected theorems](checks/raices.sh) from an empty kernel and checks the independent specifications. The permitted axioms are `propext`, `Classical.choice` and `Quot.sound`. A further fourteen tests check that particular proof terms fail at the intended expression after a change of type. This does not imply that the changed statements are false.

- `bash verify.sh --dual` also downloads [Lean4Lean](https://github.com/digama0/lean4lean/tree/0985461090fdbfc0d69aaf3454bbf9fc25679431), checks its archive digest, builds the second checker and compares its replay with Lean. For an existing archive set `LEAN4LEAN_ARCHIVE` to its absolute path. Both kernels must reject a deliberately ill-typed term. The [44 regression tests](checks/regression.py) use the current run's reports. They adapt the earlier review tests to the public source layout.
- `bash verify.sh --fresh` runs the default checks and replays all imports of `Erdos1176` and `Conjunta` separately from empty environments. This can take substantially longer.
- `bash verify.sh --full` combines `--dual` and `--fresh` in a single pass. The manually dispatched [Linux workflow](.github/workflows/lean.yml) builds all project modules from scratch with GitHub Actions caching disabled (`use-github-cache: false`, official Mathlib cache only), runs `leanchecker`, `axiom-audit`, `verify.sh --dual`, and `leanchecker -v --fresh` on both `Erdos1176` and `Conjunta`, and uploads a structured verification report artifact. See [REPRODUCIBILITY.md](REPRODUCIBILITY.md) for verified runs and checksums.
- Success requires a zero exit status. Inspect changes to the dependency list before revising any expected digest. Matching names alone cannot determine proof bodies. Both checkers use the same compiled inputs. The toolchain and dependency cache remain trust inputs.

## Paper and supplementary files

| Paper | Lean modules | Key question |
|---|---|---|
| §2 | [Flat](lean/Erdos1176/Proof/Flat.lean), [Fusion](lean/Erdos1176/Proof/Fusion.lean) | How can a restriction be extended without losing the tail? |
| §§3–5 | [Good](lean/Erdos1176/Proof/Good.lean), [Succ](lean/Erdos1176/Proof/Succ.lean), [Steps](lean/Erdos1176/Proof/Steps.lean), [Closed](lean/Erdos1176/Proof/Closed.lean) | Why must a countable vertex colouring produce a monochromatic edge? |
| §6 | [Stage](lean/Erdos1176/Proof/Stage.lean), [Capacity](lean/Erdos1176/Proof/Capacity.lean), [Coord](lean/Erdos1176/Proof/Coord.lean) | How does one schedule all names without a large cardinal? |
| §7 | [Omega1](lean/Erdos1176/Proof/Omega1.lean), [NotQ](lean/Erdos1176/Proof/NotQ.lean), [Final](lean/Erdos1176/Proof/Final.lean) | Why does the forcing negate the original sentence? |

The argument in §6 uses $\lambda=2^{2^{\aleph_1}}$ and the initial ordinal of size $2^\lambda$. Countably many tests separate the elements of a support. They give a uniform cover by $\lambda$ linked classes. For each pair and class, a single candidate condition suffices. All the selected conditions have supports below one stage by König's theorem. For bit zero use compatibility, and for bit one use amalgamation. This avoids any assumption on the continuum function.

[Audit](checks/Audit.lean), [Transfer](checks/Transfer.lean) and [Palette](checks/Palette.lean) check additional claims with the hypotheses stated in those files. The [smaller variant](checks/reduced/) of Appendix B replaces two modules. In a separate checkout copy Stage.lean and Capacity.lean from that directory into `lean/Erdos1176/Proof/` and copy AuditSharp.lean and NamedEdges.lean into `lean/`. In `lean/` run `lake build Erdos1176`, then `lake env lean -o .lake/build/lib/lean/AuditSharp.olean AuditSharp.lean` and `lake env lean NamedEdges.lean`. The variant is outside the default build. [PrefixTests](checks/PrefixTests.lean) formalizes the projection lemmas of Appendix C.

To rebuild the paper in a separate directory, copy `1176.tex` there and run `tectonic --untrusted 1176.tex` with a compatible bundle.

## Authorship and assistance

Juan Rusakiewicz Serna, December 2026. This draft uses AI assistance in the mathematical construction, formalization, checking and writing. Claude Opus 5.6 generated the original forcing proof and Lean development. OpenAI Codex (GPT-6) checked and revised them, supplied the bounded bookkeeping argument and prepared the exposition. For III-C3b, Claude Opus 5.6 wrote the 37 Puente modules and the six Positiva modules, contributed to Appendix C and supplied independent specifications and adversarial tests. OpenAI Codex (GPT-6.3-Astra) audited and integrated the results, developed the smaller construction, wrote supplementary arguments and checks, and prepared the revised paper and verification scripts. The provenance paragraph in §8 of the paper gives the detailed allocation. See [NOTICE](NOTICE) for third-party material and credits.
