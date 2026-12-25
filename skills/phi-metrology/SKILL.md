---
name: phi-metrology
description: >
  Build or extend persistent, reproducible, anti-mock observers along 5
  orthogonal projections to verify implementation alignment with Spec,
  calibrated by per-dimension coverage and resolution. Use when adding
  verification guardrails, scanning test blind spots, running anti-false-green
  audits, or establishing a correctness baseline before bug fixing,
  refactoring, or Pareto optimization on any codebase (MVP or mature, single or
  multi-round).
license: MIT
metadata:
  author: vlln
  version: "1.0.0"
---

# phi-metrology

Build and calibrate persistent, anti-mock **observers** (executable tests, checks, or probes) along 5 orthogonal projections so that implementation behavior stays measurably aligned with Spec. Finding bugs is the natural readout of well-calibrated observers, not a one-off bug hunt.

## When to Use

- Adding or extending verification guardrails on an MVP or mature codebase without touching production code.
- Scanning for unverified blind spots across multiple rounds before bug fixing, refactoring, or complexity compression (`pareto-optimizer`).
- Auditing whether existing green tests are actually sensitive to real regressions (anti-false-green calibration).

## Core Principle: Orthogonal Projection

A single observation angle always has blind spots: a deviation from Spec can appear green under angle A while splitting apart under an orthogonal angle B. Coverage and resolution are **per-dimension** properties, not a single global line-coverage number.

Each observer sits at a coordinate across 5 orthogonal axes: **Static/Dynamic**, **Internal/External**, **Instant/Temporal**, **Logical/Physical**, and **Normal/Adversarial**. Most suites cluster in `(Dynamic, Internal, Instant, Logical, Normal)`. The reference map below anchors what the 5 dimensions mean in practice so you can spot empty quadrants; it is a conceptual map, not a checklist or exhaustive menu (skip axes that do not physically apply):

| Observer archetype | 5D coordinate | Typical blind spots exposed |
| :--- | :--- | :--- |
| Type checker, linter, architectural guard | `Static · Internal · Instant · Logical · Normal` | Illegal dependencies, type/boundary violations |
| Formal verification, model checking (TLA+, symbolic) | `Static · Internal · Temporal · Logical · Adversarial` | Protocol deadlocks, interleaving invariant breaks |
| Standard unit tests | `Dynamic · Internal · Instant · Logical · Normal` | Local pure logic (usually already present) |
| Black-box contract, E2E, PTY or DOM projection | `Dynamic · External · Temporal · Logical · Normal/Adv` | Spec drift, CLI/UI flows, user-visible regressions |
| Property or metamorphic differential tests | `Dynamic · External · Instant/Temp · Logical · Adversarial` | Hidden branch divergence without a hardcoded oracle |
| Fuzzing | `Dynamic · Int/Ext · Instant · Log/Phys · Adversarial` | Parser crashes, malformed inputs, boundary panics |
| Fault injection and crash-recovery loops | `Dynamic · Int/Ext · Temporal · Phys/Log · Adversarial` | Corruption or state loss across I/O errors or restarts |
| Concurrency, resource, and physical probes (`-race`, leaks, fragmented I/O) | `Dynamic · Int/Ext · Temporal · Physical · Adversarial` | Data races, lock starvation, timeouts, fd/memory leaks, framing splits |

## Workflow

### 1. Baseline Existing Observers and Spec

Read the project's Spec, README, CLI `--help`, or API schemas to establish expected behavior. Run the existing test suite with timeouts and capture baseline coverage. Treat already-covered, reliable dimensions as inherited assets so you never rebuild what already works.

### 2. Prioritize Targets Using the Risk Model

Under a finite per-round budget, rank candidate regions by **prior risk** (side-effect density, call fan-in, recent churn) multiplied by **per-dimension observation gap** (uncovered or low-resolution axes). High statement coverage under normal unit tests does not mean a high-risk module has no blind spots: if it lacks orthogonal axes such as fault injection, temporal interleavings, or external Spec checks, it remains a top-priority target.

### 3. Build or Extend Persistent Observers

Persist new observers following the repository's native test conventions so they remain runnable in future rounds. Leave production source code untouched: modifying code to make checks pass biases the observer toward weak assertions.

Anchor every assertion in external Spec or universal invariants (no crash, no deadlock, no data race, no resource leak, equivalence-preserving round-trips). Do not mirror internal implementation logic or mock internal modules; use in-memory fakes or record/replay only for uncontrollable external dependencies. Choose the concrete observer form freely to fit the project rather than defaulting only to in-process unit tests.

### 4. Calibrate Each Observer (Coverage and Resolution)

Verify each observer along its own projection axis before trusting its readout:

- **Coverage**: Measure how much of the target region and projection axis the observer actually illuminates. Distinguish truly uncovered code from out-of-process black-box execution that in-process coverage tools do not record.
- **Resolution**: Pick 2 to 3 core passing (`PASS`) assertions in the new observers and temporarily inject compilable semantic faults into the corresponding production code (for example, flipping a boundary condition or skipping cleanup). Confirm each observer shifts cleanly from `PASS` to `FAIL` with a single-command reproducer that points to the failure mechanism, then immediately restore the source files. When `.git` exists, ensure a clean working tree first and restore only modified files (avoid `git checkout .`); without `.git`, back up files to `/tmp/` first and verify zero diff with `diff -u`.

## Evidence and Verdict Rules

Apply these rules strictly because loose verdicts undermine trust in the readout:

- Run every verification command with a timeout, reusing the repository's native entry points where available.
- Assign only `PASS`, `FAIL`, or `INCONCLUSIVE`, always judging **the system against its contract**: a confirmed defect is `FAIL` (never `PASS` just because a reproducer script succeeded), and any claim without command output and exit code is `INCONCLUSIVE`.
- Classify every finding into one of four attributions: `product defect`, `spec/doc drift`, `observer gap`, or `blocked prerequisite`.

## Output

Write for a human decision-maker with the conclusion first, choosing whatever layout fits best:

1. **Observers delivered and calibrated**: list persisted observer paths, their projection axes, per-dimension coverage deltas, resolution (mutation kill) results, and confirmation of zero residual changes to production code.
2. **Measurement readout**: state clearly if zero deviations were found. For each deviation, explain the mechanism first (how it should work -> where it breaks -> user-visible impact), note architectural boundaries not required to be crossed, and give its attribution, verdict, and single-command reproducer.
3. **Remaining blind spots and lock**: hand off unaddressed high-risk blind spots (both uncovered modules and missing orthogonal axes on covered modules) for the next round, and note that calibrated observers are now locked so subsequent fixes change only production code rather than weakening assertions.

## Gotchas

- **Treating line coverage as total coverage**: skipping a high-risk core module just because normal unit tests hit 80% line coverage while orthogonal axes (fault injection, temporal recovery, external black-box) remain at 0%, or chasing easy coverage on low-risk pure functions.
- **Fixing bugs mid-run**: editing production code during measurement destroys observer independence and hides related defects.
- **Mutating already-failing tests or using syntax errors**: calibration only proves sensitivity on `PASS` observers with compilable semantic faults; syntax errors prove nothing about assertion resolution.
