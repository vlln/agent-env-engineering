<h1 align="center">Agent 环境工程</h1>

<p align="center">
  <strong>Agent Environment Engineering</strong> — 一套基于控制论视角与实证盲测的 Agent 工程 Skill 套件。<br/>
  用可校准的观测器构造低噪反馈（<code>h_φ</code>），在硬不变量护栏下沿帕累托前沿压缩系统复杂度（<code>Pareto</code>）。
</p>

<p align="center">
  <img src="https://badgen.net/badge/license/MIT/blue" alt="MIT" />
  <img src="https://badgen.net/badge/spec/Agent%20Skills/8257D0" alt="Agent Skills spec" />
</p>

---

## 核心框架

将 Agent 负责的软件项目建模为控制系统：$\dot{x} = f_\theta(x, u, w)$，$y = h_\phi(\dot{x}, v)$。随着 Agent Harness 趋于标准化，决定 AI Native 落地深度的是外部的**环境工程**——约束系统 $\theta$、观测与反馈投影 $\phi$、以及在 $\phi_{\text{correct}}$ 锁死前提下的复杂度压缩。详见 [`docs/theory.md`](docs/theory.md)。

## 安装

### skit（推荐）

安装全套 Skill：

```bash
skit install https://github.com/vlln/agent-env-engineering --all
```

按需安装单个 Skill：

```bash
skit install https://github.com/vlln/agent-env-engineering/tree/main/skills/phi-metrology
skit install https://github.com/vlln/agent-env-engineering/tree/main/skills/pareto-optimizer
```

### skills.sh

```bash
npx skills add vlln/agent-env-engineering
```

### 手动安装

| Agent | 命令 |
| :--- | :--- |
| **Claude Code** | `cp -r skills/* .claude/skills/` |
| **Codex** | `cp -r skills/* ~/.codex/skills/` |
| **OpenCode** | `git clone https://github.com/vlln/agent-env-engineering.git ~/.config/opencode/skills/agent-env-engineering` |

- **运行依赖**：仅依赖目标代码仓库自身的测试与构建工具链，无额外运行时依赖。
- **纯分发目录**：`skills/<name>/` 仅包含运行时加载的 `SKILL.md`，不含维护文档噪音。
- **卸载**：`skit remove phi-metrology pareto-optimizer`（或删除对应 Agent skills 目录中的文件夹）。

## Skills

| Skill | 职责 | 版本 | 设计与维护文档 |
| :--- | :--- | :---: | :--- |
| [`phi-metrology`](skills/phi-metrology/SKILL.md) | 沿 5 个正交投影构建并校准持久化、反 Mock 的观测器，按分维覆盖率与变异分辨率锁死 $\phi_{\text{correct}}$。 | `1.0.0` | [`docs/phi-metrology.md`](docs/phi-metrology.md) |
| [`pareto-optimizer`](skills/pareto-optimizer/SKILL.md) | 在不变量护栏与第一性原理下界约束下，对代码实施正交拆解与 $(L, T, S)$ 帕累托前沿优化。 | `3.0.0` | [`docs/pareto-optimizer.md`](docs/pareto-optimizer.md) |

## 理论、设计与实证测评

- 理论脉络与控制论模型：[`docs/theory.md`](docs/theory.md)
- 实证测评集与 `.git`-free 盲测协议：[`evals/README.md`](evals/README.md)

## 兼容性

| 宿主 | 状态 |
| :--- | :--- |
| Gemini Agent (custom skills) | 已验证（`phi-metrology` 完成 3 个仓库共 10 轮 `.git`-free 盲测；`pareto-optimizer` 经 `relay` / `dsh` 实战验证） |
| Claude Code / Codex / OpenCode | 遵循 Agent Skills 通用核心规范（`name` / `description` / `license` / `metadata`），未直接做宿主实测 |

## License

MIT. 详见 [LICENSE](LICENSE)。
