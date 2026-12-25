# pareto-optimizer Empirical Evaluation Suite

Evaluation protocol and benchmark backlog for [`skills/pareto-optimizer/SKILL.md`](../../skills/pareto-optimizer/SKILL.md).

## Evaluation Protocol

1. **Invariant lock first**: Every benchmark snapshot must pass its full existing test suite (and any locked `phi-metrology` observers) before and after optimization. Any semantic regression invalidates $(L, T, S)$ gains.
2. **Baseline $p_0$ and roofline $\hat{p}_{\text{lower}}$**: Record reproducible before/after numbers for structural complexity ($L$), latency/throughput ($T$), and memory/disk/I/O footprint ($S$), alongside explicit first-principles lower-bound estimates.
3. **Scale-gate compliance**: On multi-module repos, verify that the agent performs hot/cold separation, orthogonal decomposition, and human escalation on breaking contract changes rather than flat global tuning.

## Planned Blind-Eval Cases

Formal `.git`-free blind-eval logs will be recorded under `cases/` as they are executed:

| Candidate Repo | Target Bottleneck / Dimension | Status |
| :--- | :--- | :--- |
| `relay` | $O(N) \to O(1)$ `Checkout` & structural compression under locked tests | Practiced in development; formal `.git`-free blind-eval log pending |
| `deepseek-harness` (`dsh`) | Session-reopen latency ($T$) & hot/cold path separation | Practiced in development; formal `.git`-free blind-eval log pending |

## Trigger Evaluation

See [`trigger-queries.yaml`](trigger-queries.yaml) for positive, indirect, near-miss negative, and unrelated queries used to verify activation precision.
