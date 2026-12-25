# phi-metrology Empirical Evaluation Suite

Every design decision in [`skills/phi-metrology/SKILL.md`](../../skills/phi-metrology/SKILL.md) is backed by controlled `.git`-free blind evaluations and ablation rounds rather than speculation. This directory preserves the benchmark cases, blind-test protocol, and empirical run history so future skill edits or base-model upgrades can be regression-tested and ablated.

## Blind-Eval Protocol

1. **`.git`-free snapshot**: Export the target historical commit via `git archive <commit> | tar -x -C <dir>` so the evaluator cannot inspect `git log`, `git show`, or later fixes.
2. **Fresh-context isolation**: Run in a clean subagent restricted strictly to the snapshot directory and `/tmp/` (for mutation backups), with no network access to commits/PRs/issues and no hints about which bugs exist.
3. **Zero-residual source check**: After mutation-based resolution calibration, restore mutated production files and verify zero diff via `diff -u` (no `git checkout .`).
4. **Ablation discipline**: When upgrading base models or revising `SKILL.md`, test removing candidate rules—if performance holds without a rule, delete it to keep the skill lean and non-overfitted.
5. **Scope boundary**: All cases target **$\phi_{\text{correct}}$** (correctness, safety, contract alignment). Complexity regressions (such as `relay` `ceb2641` O(1) `Checkout`) belong to `pareto-optimizer`.

## Cross-Repository Benchmark Matrix (Verified 2026-12-24)

| Repo | Stack & Scale | Baseline Coverage | Anchor Commit(s) | Rounds Run | Key Empirical Outcome | Case File |
| :--- | :--- | :--- | :--- | :---: | :--- | :--- |
| `relay` | Go microkernel (~1.2k SLOC) | ~79.8% | `65a47af` (before `eb06cb6`, `b6b5a4f`; also contains unfixed `toolhost` & `mailbox` bugs) | 5 (v1–v5) | Exposed P0 torn-tail corruption, P0 `mailbox` loss, P0 `toolhost` cancel starvation, `rpc` `content: null` bug, and Spec drifts; drove per-dimension coverage & risk model | [`cases/relay.md`](cases/relay.md) |
| `junegunn/fzf` | Go CLI/TUI (~28k SLOC) | 21.3% (`src/`) | `0bc6a82~1` (`fecbe40`) | 3 (v1–v3) | Caught 3 real defects (`--tail` streaming bypass, HTTP split-packet 400, >64KB POST truncation); `src/server` 0.8%→95.5%, `src/matcher` 0%→94.0%; caught own weak assertion in mutation calibration; verified `INCONCLUSIVE` on missing `ruby` | [`cases/fzf.md`](cases/fzf.md) |
| `deepseek-harness` (`dsh`) | TypeScript Agent Kernel (`packages/core/agent` + `agent-loop`, Vitest) | 99.9% Stmts / 100% Branch (644–666 tests) | `5cbf6b8d` & `acd592646e~1` | 2 | Closed `dispatch.ts` to 100% all-metrics; built `fast-check` stateful property observers on `(Temporal · Adversarial)` without false-positive bug reports; mutation calibration caught own observer bug (`apply()` double-call) | [`cases/dsh.md`](cases/dsh.md) |

## Rule-to-Evidence Traceability

| Rule / Design Choice in `SKILL.md` | Empirical Trigger |
| :--- | :--- |
| **Observers as primary deliverable (not one-off bug hunt)** | `dsh` (`5cbf6b8d`) has 0 product defects; `fzf` v1/v2 showed checklist chasing degrades observer depth. |
| **Per-dimension coverage & resolution (not global line coverage)** | `relay` v4 skipped `internal/kernel` and `ext/store` due to 60%–80% normal line coverage; fixing this in v5 immediately re-caught P0 `toolhost` cancel starvation + new `content: null` defect. |
| **Risk model (`prior risk × per-dimension gap`)** | `fzf` v1 wasted budget pushing `src/algo` (92.2%→94.9%) and `src/util` (69.1%→74.0%); v2/v3 shifted to `server.go` / `matcher.go` / `core.go` and found real defects. |
| **Compact 8-row 5D coordinate reference map** | Across 7 early rounds, agents defaulted heavily to in-process normal unit tests; anchoring the 5D quadrants with archetypes activates metamorphic differentials, stateful property tests, and fault injection without overfitting checklists. |
| **Mutation calibration (`PASS → FAIL`) on new observers** | Caught weak assertions in newly written observers on `relay` v2, `fzf` v3 (`M2` `ChunkCache`), and `dsh` (`M2` `inbox.ts` double `apply()`). |
| **3-state verdict (`PASS`/`FAIL`/`INCONCLUSIVE`) & 4-way attribution** | `fzf` v1 marked a confirmed defect as `PASS` (because the repro script ran) and lacked clean separation for missing `ruby` (`blocked prerequisite` / `INCONCLUSIVE`). |

## Trigger Evaluation

See [`trigger-queries.yaml`](trigger-queries.yaml) for positive, indirect, near-miss negative, and unrelated queries used to verify activation precision.
