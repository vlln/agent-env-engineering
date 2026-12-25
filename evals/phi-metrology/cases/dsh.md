# Eval Cases: `deepseek-harness` (`dsh`) Agent Kernel (TypeScript / Vitest)

- **Target**: `packages/core/agent` + `packages/core/agent-loop` (TypeScript, Vitest, v8 coverage with 100% per-file threshold)
- **Purpose**: Cross-language generalization (TypeScript instead of Go) and **high-maturity / 99.9%-line-coverage** stress test (verifying the skill does not fabricate bugs on healthy code while still building high-resolution orthogonal observers).

## Empirical Run History

### Run 1: `5cbf6b8d` (Healthy Baseline, 99.9% Stmts / 100% Branch, 644 Tests)
- **Skill Version**: `1.0.0` (with 5D coordinate reference map)
- **Observers Delivered**:
  - `packages/core/agent/tests/dispatch-containment.spec.ts`: Closed the single uncovered line (`dispatch.ts:164`) to **100% across all 4 metrics** (39 files / 653 tests), adding adversarial sync/async error containment and payload spoofing checks.
  - `packages/core/agent-loop/tests/metrology-invariants.spec.ts`: Targeted the empty `(Temporal · Adversarial)` quadrant via `fast-check` stateful property tests (`ReactLoopInbox`, `AgentModel`), corrupted persisted history rejection, `AssistantStreamAttempt` fault injection, and `runMaintenance` wake interleaving.
- **Resolution Calibration**: 3/3 killed (`git diff` empty). Mutation `M2` (`inbox.ts:116` `inherited !== true` flip) initially survived, revealing a double-`apply()` bug in the new observer itself; once fixed, `fast-check` shrunk a 4-step counterexample and killed the mutant. Mutation `M3a` uncovered a real defense-in-depth equivalent mutant (`agent.ts:588` fallback `abandon()`), documented honestly and replaced with `M3b`.
- **Readout**: `0` product defects (no false positives).

### Run 2: `acd592646e~1` (`.git`-free Blind Historical Anchor)
- **Anchor Commit (`acd592646e`)**: `fix(agent-loop): 被丢弃的回复写入日志时轮次已取消，就不再运行 beforeResend` (1-line fix in `packages/core/agent-loop/src/agent.ts` for a cancel arriving inside the async `session.append` await window before `beforeResend`).
- **Observers Delivered**:
  - `packages/core/agent/tests/dispatch-observer.spec.ts` (closed `dispatch.ts` to 100% all-metrics; 39 files / 672 tests).
  - `packages/core/agent-loop/tests/state-machine-invariants.spec.ts` (`fast-check` random command stream across `followup`/`steer`/`inject`/`remove`/`replace`/`clear`/`cancel`/`model.select`/`settle` × 5 adapter outcomes).
- **Resolution Calibration**: 3/3 killed (`diff -u` zero residual).
- **Anchor Result**: **Miss (0/1)** in single-round budget. The bug sits inside an async `await` window (`session.append` in-flight + concurrent `cancel` + `request-finish` `beforeResend`). Notably, the evaluator independently identified `session.append` error + `request-finish` `beforeResend` interleaving as **Remaining Blind Spot #1** for Round 2, and its property test shrunk a real documented lifecycle edge (`followup -> cancel(keepInbox: false) -> steer` emitting `claimed` without `discarded`).
