# pareto-optimizer — 设计思路与维护指南

> 本文档面向 `pareto-optimizer` 的维护者与希望理解其设计依据的读者。Agent 运行时**仅加载** [`skills/pareto-optimizer/SKILL.md`](../skills/pareto-optimizer/SKILL.md)，本文件不会随 `skit install` 分发到用户的技能目录中。

## 设计原则

1. **命名去版本号化**：从早期带版本号的 `pareto-code-optimizer-v3` 及 `pareto-code-optimizer` 收敛为 `pareto-optimizer`，版本号统一放入 frontmatter 的 `metadata.version: "3.0.0"`，保证用户通过 `skit install` 安装后的 skill 标识跨版本稳定。
2. **先压 $L$ 再调 $(T, S)$ 的 L 型轨迹**：Agent 在持续迭代中极易堆积冗余防御、过度抽象与“以后可能用得上”的状态字段。描述长度 $L$ 是静态代价——先向 Kolmogorov 复杂度（去标识符后的 AST 结构熵与跨模块导出符号数，而非失真的原始行数）压缩，消除伪需求与结构噪音，再在压缩后的切面上逼近时间 $T$ 与空间 $S$ 的第一性原理下界 $\hat{p}_{\text{lower}}$。
3. **大系统先拆解、后调优**：在多模块或强耦合仓库上直接做全局 $(L, T, S)$ 搜索会导致组合爆炸。v3 引入了显式规模门禁：先做依赖拓扑与冷热路径分离、正交接口解耦，并在遇到无覆盖语义盲区、破坏性契约变更或非支配架构分叉时向人类升级决策。
4. **与 `phi-metrology` 的严格分工**：本 Skill 假设正确性不变量 $\phi_{\text{correct}}$ 已被锁死。若目标模块缺乏可信护栏，应先运行 [`phi-metrology`](../skills/phi-metrology/SKILL.md) 校准观测器，防止优化过程出现“偷删边界条件换指标”（Spec-trimming reward hacking）。

## 版本规范

`skills/pareto-optimizer/SKILL.md` 中的 `metadata.version` 遵循语义化版本：

- **Major**：工作流结构升级（如 v3 引入大规模正交拆解与人机升级门禁）。
- **Minor**：基于实证优化案例改进下界估计、MAP 先验启发式或 Gotchas。
- **Patch**：措辞或排版修正。

当前版本：`3.0.0`。

## 变更发布前自检

在仓库根目录执行：

```bash
skit validate . --strict --json
OUT="$(mktemp -d)"
skit install . --dir "$OUT" --all
find "$OUT" -maxdepth 2 -type f | sort
```

触发词测试集与后续盲测计划见 [`evals/pareto-optimizer/README.md`](../evals/pareto-optimizer/README.md)。
