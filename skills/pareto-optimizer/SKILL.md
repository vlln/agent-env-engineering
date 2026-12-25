---
name: pareto-optimizer
description: >
  Guide autonomous code optimization and refactoring using Pareto frontier
  search across description length (L), time complexity (T), and space
  complexity (S) under strict correctness invariants, first-principles lower
  bounds, and large-scale orthogonal decomposition gates. Use when the user
  asks to optimize code performance, compress or refactor a codebase, reduce
  latency/memory/storage overhead, perform Pareto optimization, or push code
  efficiency to its theoretical limit.
license: MIT
metadata:
  author: vlln
  version: "3.0.0"
---

# Pareto Code Optimizer

Optimize and refactor code by mapping design trade-offs onto a three-dimensional objective space: **Description Length ($L$)**, **Time Complexity ($T$)**, and **Space Complexity ($S$)**, while preserving all correctness and semantic invariants. Enforce strict architectural decomposition and human-in-the-loop escalation gates on large systems before local tuning, estimate theoretical lower bounds from first principles, and leverage architectural priors to prune dominated paths and leap toward structural optima.

## When to Use

- The user asks to optimize, speed up, shrink, or refactor a module, algorithm, or codebase.
- The user wants to push code efficiency to its limit ("make it 100x faster", "remove all bloat", "compress to the essence").
- The user requests trade-off analysis between code size/complexity, latency/throughput, and memory/disk/I/O footprint.
- The user explicitly mentions Pareto optimization, Kolmogorov compression, or multi-objective code tuning.

## Core Principles

1. **Invariants First (Non-Negotiable Gate):** Never trade correctness, edge-case handling, or implicit semantic contracts for metric gains. A candidate that violates any functional invariant is invalid regardless of $(L, T, S)$ improvements.
2. **Decompose Before Tuning on Large Systems:** Never apply flat $(L, T, S)$ search across a large, tightly coupled codebase. Enforce orthogonal decomposition, hot/cold path separation, and human escalation at ambiguous architectural boundaries before optimizing subgraphs.
3. **Anchor on First-Principles Lower Bounds:** Before tuning, estimate the theoretical physical and information-theoretic lower bound $\hat{p}_{\text{lower}} = (\hat{L}_{\min}, \hat{T}_{\min}, \hat{S}_{\min})$. Measuring the gap between $p_0$ and $\hat{p}_{\text{lower}}$ separates minor local tuning from order-of-magnitude architectural rewrites and prevents premature stopping or over-engineering.
4. **Prior-Guided Leaps Over Mechanical Grid Search:** Do not write brute-force hyperparameter sweep scripts or step blindly through a continuous grid. Use your domain knowledge and structural priors to prune dominated branches immediately and leap toward high-leverage architectural rewrites—while keeping enough exploration temperature to entertain counter-intuitive breakthroughs.
5. **Structured Entropy Over Line Count:** Measure description length ($L$) by structural information density—such as normalized AST complexity (stripped of identifier trivia), compressed token/structural volume, and cross-module exported symbol count—rather than raw line count.

## Workflow

### Step 1: Scale Gate, Orthogonal Decomposition & Invariant Lock

Before measuring or modifying code, classify system scale and enforce the appropriate entry protocol:

- **Path A — Small-Scale / Isolated Module:**
  - Identify functional specifications, boundary conditions, I/O contracts, and existing tests.
  - If test coverage is thin, construct minimal behavioral probes (or calibrate persistent observers with `phi-metrology`) to guard unquantified semantic contracts before changing code.

- **Path B — Large-Scale / Complex Multi-Module System (Mandatory Pre-Optimization Gate):**
  Do **not** jump directly into code compression or local tuning when the target spans multiple modules, cross-process boundaries, shared mutable state, or slow end-to-end test cycles. Execute these four sub-steps first:
  1. **Dependency Topology & Hot/Cold Separation:** Map the module dependency graph and execution frequency. Isolate the critical subgraph (hot path) from low-frequency control/config glue (cold path). Prune cold paths from heavy optimization.
  2. **Orthogonal Decomposition & Interface Decoupling:** Use architectural priors to break cyclic dependencies and implicit shared state. Establish explicit input/output contracts at module boundaries so high-leverage subgraphs can be optimized independently without combinatorial explosion.
  3. **Business Invariant Guards & Multi-Scale Pre-Pruning:** Encode domain rules as hard invariant assertions to rule out impossible states. Use static dependency checks, type/contract analysis, and asymptotic complexity estimates to discard dominated designs before running expensive dynamic benchmarks.
  4. **Human-in-the-Loop Escalation Gate:** Stop autonomous modification and present a concise architectural decision brief to the user whenever any of the following occur:
     - *Unquantified semantic blind spots:* Cross-module behavior relies on undocumented implicit assumptions with no automated invariant coverage.
     - *Breaking contract changes:* Achieving order-of-magnitude gains requires altering public APIs, wire formats, or persistent storage schemas.
     - *Non-dominated architectural forks:* Decomposition exposes multiple mutually non-dominated system topologies (e.g., high-throughput in-memory streaming pipeline vs. low-memory disk-spilling batch architecture) requiring strategic human choice.

### Step 2: Quantify Baseline $p_0$ & Estimate Theoretical Lower Bounds $\hat{p}_{\text{lower}}$

Within each isolated target scope, establish baseline metrics and theoretical limits:

1. **Measure Current Baseline $p_0 = (L_0, T_0, S_0)$:** Use lightweight, project-native measurements (profiler output, benchmark timing, peak RSS/disk I/O, and structural complexity/symbol counts):
   - **$L$ (Description Length):** Structural information entropy (non-redundant AST structure, branching depth, compressed core logic size, exported API surface).
   - **$T$ (Time Complexity):** Latency, throughput, algorithmic asymptotic order, and critical-path execution cost.
   - **$S$ (Space Complexity):** Peak memory allocation, cache locality, disk footprint, and I/O amplification.
2. **Estimate First-Principles Lower Bounds $\hat{p}_{\text{lower}} = (\hat{L}_{\min}, \hat{T}_{\min}, \hat{S}_{\min})$:**
   - **$\hat{L}_{\min}$ (Essential Semantic Entropy):** Strip all glue code, framework boilerplate, and redundant indirection down to the minimal independent business rules, state transitions, and external interface contracts required to express the logic.
   - **$\hat{T}_{\min}$ (Algorithmic & Hardware Roofline Bound):** Estimate the asymptotic information-reading bound (e.g., $\Omega(N)$ scan, $\Omega(N \log N)$ comparison) plus physical hardware limits (payload volume divided by memory bandwidth, I/O throughput, or minimum syscall/network round-trips).
   - **$\hat{S}_{\min}$ (Active Working Set & Net Payload Bound):** Estimate the minimum state that must reside simultaneously in memory during computation (e.g., $O(1)$ streaming state vs. active frontier size) and the minimum unpadded information payload required on disk or wire.
3. **Compute Optimization Gap Ratios:** Evaluate $(L_0 / \hat{L}_{\min}, T_0 / \hat{T}_{\min}, S_0 / \hat{S}_{\min})$. Dimensions with large gap ratios (greater than 10x) indicate structural or algorithmic waste requiring paradigm shifts rather than incremental tweaks; dimensions near 1.2x to 2x of $\hat{p}_{\text{lower}}$ are already near physical limits.

### Step 3: Formulate MAP Prior Regularization & Target Point $p^*$

Before searching, explicitly reason about the task's **Maximum A Posteriori (MAP) prior bias**, informed by both the codebase role and the Optimization Gap Ratios from Step 2, then anchor the target selection with a **proportionally fair Pareto tangent**:

1. **Determine MAP Prior Weights $(w_L, w_T, w_S)$:** Infer context-specific priors:
   - *Hot-path compute / real-time engine:* Bias heavily toward $T$ (and cache-friendly $S$), accepting higher $L$ if specialized kernels are justified.
   - *Edge / embedded / high-concurrency worker:* Bias toward $S$ (memory/I/O bounds) and $T$.
   - *Core abstraction / library / glue layer:* Bias toward minimal $L$ (low structural entropy, minimal exported symbols) to maximize maintainability and composability.
2. **Anchor on the Proportionally Fair Tangent:** Combine your MAP prior weights with a proportionally fair objective (maximizing weighted log-improvements $\sum w_i \ln(X_{i,0} / X_i)$ along the Pareto frontier). This prevents degenerate solutions where one dimension collapses at the catastrophic expense of another.

### Step 4: Execute the L-Shaped Optimization Trajectory

Follow an autonomous **L-shaped trajectory** from $p_0$ toward $p^*$, exercising judgment on when to compress, benchmark, or pivot:

1. **Phase A — Compress Toward Kolmogorov Complexity (Minimize $L$ Toward $\hat{L}_{\min}$ First):**
   - Eliminate dead code, redundant abstractions, defensive boilerplate for impossible states, and unnecessary cross-module coupling.
   - Collapse equivalent logic into canonical data structures or pure transformations.
   - Strip structural entropy until the codebase approaches its minimal algorithmic essence ($\hat{L}_{\min}$) while passing all invariant checks.
2. **Phase B — Expand & Tune Along the $(T, S)$ Frontier:**
   - Starting from the compressed, high-clarity core, introduce targeted algorithmic, memory-layout, batching, or I/O optimizations guided by your MAP priors and gap ratios.
   - **Prune aggressively, keep a spark of exploration:** Discard branches that violate hard constraints or are clearly dominated by the current Pareto lower bound, but allow bold, non-obvious architectural leaps when a large gap ratio demands a paradigm shift.
   - **Autonomous evaluation loop:** At each meaningful structural transition, run targeted verification and measurement yourself. Retain changes that advance toward $p^*$ without violating invariants; revert or pivot immediately when a hypothesis fails.
   - **Converge near physical limits:** Stop iterating on a dimension once gains diminish within a small constant factor of $\hat{p}_{\text{lower}}$ and remaining trade-offs sit cleanly on the Pareto frontier.

### Step 5: Final Invariant Audit & Trade-Off Report

Verify the final candidate $p^*$ against the full test suite and semantic contracts, then summarize:

- Architectural decomposition decisions made (for large systems) and any boundary trade-offs escalated or resolved.
- The trajectory from $p_0$ through $\hat{p}_{\text{lower}}$ to $p^*$ across $(L, T, S)$ with concrete before/after metrics and remaining gap to theoretical bounds.
- The MAP prior weights applied and why the chosen point represents a balanced Pareto trade-off.
- Any remaining theoretical bottlenecks or frontier trade-offs left for human decision.

## Gotchas

- **Flat global search on large repos:** Attempting end-to-end $(L, T, S)$ tuning across coupled modules without Step 1 Path B decomposition causes combinatorial explosion and wastes validation cycles.
- **Spec-trimming reward hacking:** Optimizing $L$ or $T$ by silently dropping unverified edge cases or loosening error handling violates Step 1. Always guard implicit contracts.
- **Line-count illusion:** Packing logic onto dense one-liners reduces line count without reducing AST structural entropy. Focus on eliminating genuine logical redundancy and symbol coupling.
- **Over-engineering near the roofline:** Spending iterations trying to squeeze another 5% out of a dimension already within 1.2x of $\hat{p}_{\text{lower}}$ wastes budget and inflates $L$ unnecessarily.
