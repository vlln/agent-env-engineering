# Agent Environment Engineering — Empirical Evaluation Suites

Every skill in this repository is maintained as an evidence-backed engineering discipline rather than a static prompt collection. Each skill has its own evaluation suite under `evals/<skill-name>/` containing trigger precision queries, blind-eval protocols, and empirical case histories.

## Suites

| Skill | Status | Summary | Suite |
| :--- | :--- | :--- | :--- |
| `phi-metrology` | Verified (10 `.git`-free blind rounds across 3 repos) | Cross-repo blind benchmarks on `relay` (Go), `junegunn/fzf` (Go), and `deepseek-harness` (TypeScript), plus rule-to-evidence traceability and trigger queries. | [`phi-metrology/README.md`](phi-metrology/README.md) |
| `pareto-optimizer` | Trigger suite ready; formal blind-eval cases tracked | Trigger precision suite (`trigger-queries.yaml`) and benchmark protocol for $(L, T, S)$ compression under locked $\phi_{\text{correct}}$ invariants (e.g. `relay` O(1) checkout, `dsh` session-reopen latency). | [`pareto-optimizer/README.md`](pareto-optimizer/README.md) |

## Shared Principles

1. **`.git`-free blind snapshots**: Export historical commits via `git archive` so evaluators cannot read future fixes or commit logs.
2. **Fresh-context isolation**: Run evaluations in clean subagents restricted to the target snapshot and `/tmp/`, without hinting at target defects or optimal rewrites.
3. **Ablation discipline**: When revising any `SKILL.md` or upgrading base models, test removing candidate rules—if performance holds without a rule, delete it.
4. **End-to-end pipeline composition**: Shared benchmark repositories (`relay`, `deepseek-harness`) allow testing `phi-metrology` and `pareto-optimizer` both independently and sequentially (`phi` locks invariants → `pareto` compresses $(L, T, S)$).
