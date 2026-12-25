# phi-metrology — 设计思路与维护指南

> 本文档面向 `phi-metrology` 的维护者与希望理解其设计依据的读者。Agent 运行时**仅加载** [`skills/phi-metrology/SKILL.md`](../skills/phi-metrology/SKILL.md)，本文件不会随 `skit install` 分发到用户的技能目录中。

## 设计原则（为什么 `SKILL.md` 写成这样）

`SKILL.md` 中的每一条规则都经过了 3 个不同代码库（`relay`、`junegunn/fzf`、`deepseek-harness`）共 10 轮 `.git`-free 盲测与消融。凡是过拟合单一仓库、或会把 Agent 变成“填表机器”的规则都被刻意删去：

1. **核心交付物是观测器，而不是一次性找 Bug 报告。**
   早期草稿隐式奖励“找红灯 + 填满五段报告”，在健康代码库（如 `dsh`）或大型代码库（如 `fzf`）上容易诱发凑数或浅层扫描。将交付物定义为沿 5 个正交投影持久化的、经过校准的观测器后，“健康代码库产出 0 缺陷”（`dsh`）与“暴露真实 P0/P1 缺陷”（`relay`、`fzf`）都是明确的正向结果。
2. **覆盖率与分辨率是分维度的，而非单一的全局行覆盖率。**
   在 `relay` v4 盲测中，Agent 看到 `internal/kernel` 与 `ext/store` 已有 60%–80% 的常态单测行覆盖率就直接跳过，忽略了这两个模块在故障注入与崩溃恢复维度仍是 0%。明确区分每个投影维度各自的**覆盖率**与**分辨率（变异敏感度 `PASS → FAIL`）**后，`relay` v5 立刻重新捕获 P0 `toolhost` 取消饥饿缺陷并发现新的 `content: null` 缺陷；`fzf` v3 与 `dsh` 则在变异校准阶段直接抓出了新写观测器自身的弱断言与双调用 bug。
3. **用 8 行 5D 坐标参考图替代具体 Bug 检查清单。**
   刻意拒绝把历史 Bug 模式（如 Unicode NFC/NFD、shell 引号、`Open→Append→Reopen`）硬编码成清单以防过拟合。8 行坐标图的作用是锚定 5 个正交轴在工程里的对应形态，提醒 Agent 跳出 `(Dynamic, Internal, Instant, Logical, Normal)` 的单测舒适区，把高 Token 距离的源码缺陷投影到短 Token 距离的观测输出中。
4. **严格的三态结论与四类归因。**
   结论（`PASS` / `FAIL` / `INCONCLUSIVE`）始终针对**系统是否满足契约**：已确认缺陷必为 `FAIL`（绝不能因为复现脚本跑通了就标 `PASS`）；缺少命令证据或依赖缺失（如沙箱缺 `ruby` 无法跑 `fzf` 的 `make itest`）标 `INCONCLUSIVE`。所有发现拆分为 `product defect`、`spec/doc drift`、`observer gap`、`blocked prerequisite`。
5. **纯文本 `SKILL.md`，零内置脚本。**
   不捆绑语言相关脚本，保证在 Go、TypeScript、Python、Rust 等任意技术栈中零摩擦复用。

## 职责边界

- `phi-metrology` 负责 **$\phi_{\text{correct}}$**（正确性、安全性、契约对齐、并发与崩溃鲁棒性）。
- 算法复杂度与 $(L, T, S)$ 压缩退化归 [`pareto-optimizer`](../skills/pareto-optimizer/SKILL.md)，不混入本 Skill。

## 版本规范

`skills/phi-metrology/SKILL.md` 中的 `metadata.version` 遵循语义化版本：

- **Major**：核心模型或契约变更（如修改 5D 投影轴、三态结论或四类归因）。
- **Minor**：基于新盲测证据新增或精炼工作流步骤、坐标图或 Gotchas。
- **Patch**：措辞、排版或拼写修正。

当前版本：`1.0.0`（2026-12-24 经 `relay`、`fzf`、`dsh` 盲测验证）。

## 变更发布前自检

在仓库根目录执行：

```bash
skit validate . --strict --json
OUT="$(mktemp -d)"
skit install . --dir "$OUT" --all
find "$OUT" -maxdepth 2 -type f | sort
```

任何对 `SKILL.md` 行为逻辑的改动，都应至少在 [`evals/phi-metrology/README.md`](../evals/phi-metrology/README.md) 中的一个 `.git`-free 盲测快照上回归验证（消融原则：删掉后不掉点的规则，保持删除）。
