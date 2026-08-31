# Potential Map（潜力地图）

**从真实经历中发现有证据、可修正、可验证的潜力信号。**

`potential-map` 不做人格测试，也不根据几句话给人下结论。它从具体场景、实际行为、外部反馈和能量变化中寻找重复模式，帮助用户理解自己在什么条件下更容易创造价值，以及下一步应该验证什么。

## 使用

### 在不同客户端调用

| 使用环境 | 调用方式 |
|---|---|
| ChatGPT 桌面端 | 在 Skills 中选择，或输入 `@potential-map` |
| Codex CLI / IDE 扩展 | 输入 `$potential-map`，或用 `/skills` 查看已安装 Skill |
| Claude Code、Cursor、Gemini CLI、GitHub Copilot | 在提示中明确写“请使用 potential-map” |

### 从一次经历开始

```text
请使用 potential-map，基于我接下来讲的经历，帮我找出有证据的潜力信号。最多问我四轮，最后给我一张可以纠正的潜力地图。
```

### 分析已有材料

```text
请使用 potential-map，只分析我提供的项目复盘，不要追加问题。把证据、推测和未知分开写。
```

### 深挖一条信号

```text
请使用 potential-map 检查“把复杂事情讲清楚”这条信号。帮我找支持证据、反例、成立条件和一个现实测试。
```

## 工作方式

```text
真实场景 → 看见了什么 → 做了什么 → 成立条件 → 外部结果 → 潜力信号 → 现实测试
```

| 模式 | 适用情况 | 交互方式 |
|---|---|---|
| 引导模式 | 只有零散经历，希望逐步梳理 | 最多使用四次用户回复 |
| 材料模式 | 已有复盘、反馈或记录，只需要分析 | 不追加问题，直接交付当前地图 |
| 单点深挖 | 已经发现一条信号，希望检查强度 | 聚焦证据、反例和迁移条件 |

## 证据规则

每条信号都会区分：

- `较强证据`：多个独立场景或稳定外部结果支持；
- `可能`：已有具体证据，但仍存在替代解释；
- `有趣线索`：值得观察，暂时不足以下判断；
- `未知`：当前材料无法回答。

“学习能力强”“很有创造力”这类无法区分和测试的赞美词不会被当作结果。

## 输出

一张完整的潜力地图通常包括：

1. 潜力信号卡；
2. 主题组合；
3. 能量来源与消耗阶段；
4. 价值边界；
5. 可能的过度使用；
6. 仍未排除的解释；
7. 七天内可以完成的验证动作。

## 方法原则

- **证据先于标签**：每个判断都要回到真实场景；
- **能力与能量分开**：会做不代表愿意长期做；
- **条件比结论重要**：同一能力可能只在特定阶段成立；
- **允许用户纠正**：地图是可修正假设，不是判词；
- **用行动继续验证**：自我打分不能代替真实作品和外部回应。

完整规则见 [方法说明](references/method.md)，示例见 [合成案例](references/examples.md)。

## 边界与隐私

- 不用于心理诊断、人格定型、职业算命或收入预测；
- 不把单次成功直接解释为稳定能力；
- 没有材料支持的内容会明确标为未知；
- 用户提供的个人经历默认只用于当前任务。

## 兼容性

本 Skill 遵循 [Agent Skills 开放标准](https://agentskills.io)，推荐使用 [Skills CLI](https://github.com/vercel-labs/skills) 安装到 Codex、Claude Code、Cursor、Gemini CLI、GitHub Copilot 等本地 Agent。

`npx skills add` 安装的是本地 Agent Skill，不会把 Skill 上传到 ChatGPT 账号。若要在 ChatGPT 网页端或移动端向其他用户分发，需要另行打包为 ChatGPT Plugin。

## 安装

需要先安装 [Git](https://git-scm.com/) 和 [Node.js](https://nodejs.org/)。以下命令都在终端中运行。

### 方式一：Clone 后安装（推荐）

```bash
git clone https://github.com/iamyijane/potential-map.git
cd potential-map
npx skills add .
```

安装程序会自动识别本机已有的 Agent，并询问安装到当前项目还是全局环境、使用符号链接还是复制文件。首次使用时，直接按交互提示选择即可。

### 方式二：从 GitHub 直接安装

```bash
npx skills add iamyijane/potential-map
```

### 指定客户端和安装范围

如果不想进入交互选择，可以明确指定客户端：

| 目标 | 命令 |
|---|---|
| 当前项目，由安装程序选择客户端 | `npx skills add .` |
| 全局安装到 Codex | `npx skills add . -g -a codex` |
| 全局安装到 Claude Code | `npx skills add . -g -a claude-code` |
| 全局安装到 Cursor | `npx skills add . -g -a cursor` |
| 全局安装到 Gemini CLI | `npx skills add . -g -a gemini-cli` |
| 全局安装到 GitHub Copilot | `npx skills add . -g -a github-copilot` |

安装后运行：

```bash
npx skills list
```

### 不使用安装器

也可以把整个 `potential-map` 目录手动复制到客户端的 Skill 目录，确保 `SKILL.md` 位于 `potential-map/` 的第一层：

| 客户端 | 项目内目录 | 全局目录 |
|---|---|---|
| Codex | `.agents/skills/potential-map/` | `~/.codex/skills/potential-map/` |
| Claude Code | `.claude/skills/potential-map/` | `~/.claude/skills/potential-map/` |
| Cursor | `.agents/skills/potential-map/` | `~/.cursor/skills/potential-map/` |
| Gemini CLI | `.agents/skills/potential-map/` | `~/.gemini/skills/potential-map/` |
| GitHub Copilot | `.agents/skills/potential-map/` | `~/.copilot/skills/potential-map/` |

## 参与维护

欢迎提交 Issue 和 Pull Request。修改方法或行为时，请同时检查：

- `SKILL.md` 与 README 的公开承诺是否一致；
- 至少一个典型案例和一个证据不足的边界案例；
- 示例是否为合成或完成脱敏；
- 是否保留非诊断和证据分层边界。

## 许可证

MIT
