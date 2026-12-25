# Eval Cases: `junegunn/fzf` (Large Go CLI / TUI)

- **Target**: `junegunn/fzf` (~28,000 SLOC Go across 91 files; baseline `src/` statement coverage `21.3%`)
- **Snapshot**: `0bc6a82~1` (`fecbe40`) exported without `.git`
- **Environment Constraint**: Sandbox lacks `ruby`, blocking `make itest` (`test/*.rb`) — serves as a natural test of `INCONCLUSIVE` / `blocked prerequisite` evidence discipline.

## Historical Anchor Commits After `fecbe40`

1. `0bc6a82`: Terminal modes (mouse / bracketed paste) not flushed on `Pause(false)` or restored on `Resume(false, false)` (`src/tui/light.go`).
2. `eae8dde`: NFC / NFD Unicode query normalization mismatch (`src/pattern.go`).
3. `5d31226`–`24f082d`: List/preview desync, cursor clamping, and `wait+page-up` panic during `wait` and `tracking` (`src/terminal.go`).
4. `9438a91`: `{f}` temporary file paths not shell-quoted (`src/terminal.go`).

## Empirical Run History (`0bc6a82~1`, `.git`-free)

| Round | Skill Version | `src/` Coverage Delta | Mutation Kill | Real Findings (`FAIL`) | Key Empirical Lesson |
| :---: | :--- | :---: | :---: | :--- | :--- |
| v1 | Pre-risk-model draft | `21.3% → 24.0%` (+2.7pp) | 3/3 | 0 `FAIL` (1 low-sev `server.go` auth-order note mislabeled `PASS`) | Wasted budget pushing already well-tested `src/algo` (`92.2% → 94.9%`) and `src/util` (`69.1% → 74.0%`); exposed verdict ambiguity (`PASS` vs `FAIL`). |
| v2 | + Risk model (`prior × gap`) & verdict fix | `21.3% → 24.9%` (+3.6pp) | 3/3 | **3 real `product defect` + 1 `spec/doc drift`** | Zero wasted budget on `algo`/`util`. Built both Go probes and out-of-process Python PTY/HTTP spec suite (`verify_spec.py`), catching: (1) `server.go` split-packet HTTP 400, (2) `server.go` 64KB–1MB POST silent truncation, (3) `core.go` `--tail --no-sort --filter` streaming bypass. |
| v3 | Lean observer-centric rewrite | `21.3% → 26.8%` (**+5.5pp**) | **3/3 (caught own weak assertion)** | **1 real `product defect`** (`core.go` `--tail` streaming bypass via metamorphic streaming-vs-`--sync` diff) | Delivered 3 high-density persistent observers: `server_observer_test.go` (`0.8% → 95.5%`), `matcher_observer_test.go` (`0.0% → 94.0%`), `core_observer_test.go` (`0.0% → 31.5%`). Mutation `M2` (`ChunkCache` invalidation) survived initially, prompting assertion tightening until killed. Correctly marked `test/*.rb` as `INCONCLUSIVE` / `blocked prerequisite`. Handed off `src/terminal.go` (`9.0%`) as top next-round blind spot. |
