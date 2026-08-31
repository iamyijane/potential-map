# 安装与平台兼容

潜能地图的核心目录遵循 [Agent Skills 开放规范](https://agentskills.io/specification)。任何实现该规范的客户端都可以读取同一份 `SKILL.md` 与 `references/`，但安装入口和调用语法由各平台决定。

## 兼容矩阵

| 平台 | 项目级目录 | 用户级目录 | 手动调用 |
| --- | --- | --- | --- |
| Claude Code | `.claude/skills/` | `~/.claude/skills/` | `/potential-map` |
| Cursor | `.agents/skills/` 或 `.cursor/skills/` | `~/.agents/skills/` 或 `~/.cursor/skills/` | `/potential-map`，也可用 `@` 附加 |
| Codex CLI / IDE | `.agents/skills/` | `~/.agents/skills/` | `$potential-map` 或 `/skills` |
| ChatGPT | 由产品界面管理 | 由产品界面管理 | 使用 `@` 选择 Skill |
| 其他兼容客户端 | 查看客户端文档 | 查看客户端文档 | 取决于客户端 |

Cursor 和 Codex 都读取 `.agents/skills/`，因此可以共用一份安装。Claude Code 使用自己的 `.claude/skills/` 路径。

## 使用跨平台安装器

公开仓库可以通过社区维护的 [`skills` CLI](https://github.com/vercel-labs/skills) 安装：

```bash
npx skills@latest add iamyijane/potential-map --skill potential-map
```

安装器会询问目标客户端、安装范围，以及使用复制还是符号链接。它不是 Claude、Cursor 或 OpenAI 的官方命令，执行前可以先检查仓库内容。

从本地仓库测试：

```bash
git clone https://github.com/iamyijane/potential-map.git
cd potential-map
npx skills@latest add . --skill potential-map
```

## 手动安装

必须复制完整的 `skills/potential-map/` 目录。只复制 `SKILL.md` 会丢失按需读取的 `references/`。

### Claude Code

用户级安装：

```bash
mkdir -p ~/.claude/skills
cp -R skills/potential-map ~/.claude/skills/
```

项目级安装：

```bash
mkdir -p .claude/skills
cp -R skills/potential-map .claude/skills/
```

### Cursor 与 Codex 共用

用户级安装：

```bash
mkdir -p ~/.agents/skills
cp -R skills/potential-map ~/.agents/skills/
```

项目级安装：

```bash
mkdir -p .agents/skills
cp -R skills/potential-map .agents/skills/
```

Cursor 用户也可以改用 `.cursor/skills/` 或 `~/.cursor/skills/`。

## 插件方式

仓库同时包含三层分发信息：

- `plugin.json`：遵循 Agent Plugins 1.0 的跨平台清单；
- `.claude-plugin/plugin.json`：Claude Code 可选适配；
- `.codex-plugin/plugin.json`：OpenAI 可选适配；
- `skills/potential-map/agents/openai.yaml`：仅用于 OpenAI 界面元数据。

这些文件都指向同一份 `skills/potential-map/`，不会生成多套运行规则。

Claude Code 可以在开发模式下加载整个仓库：

```bash
claude --plugin-dir /absolute/path/to/potential-map
```

插件 Skill 在 Claude Code 中使用命名空间，通常显示为 `/potential-map:potential-map`。希望使用简洁的 `/potential-map` 时，安装为独立 Skill。

## GitHub 仓库与插件市场

把仓库发布到 GitHub 后，用户可以通过安装器或手动复制使用。GitHub 仓库不会自动进入 Claude、Cursor、ChatGPT 或 Codex 的公共插件市场，各平台仍有独立的提交与审核流程。

`npx skills` 安装的是本地 Agent Skill，不会把 Skill 上传到 ChatGPT 账号。ChatGPT 网页端或移动端的公开分发需要另行提交插件。

## 没有发现 Skill

依次检查：

1. `SKILL.md` 是否位于 `potential-map/` 第一层；
2. `references/` 是否与 `SKILL.md` 位于同一个 Skill 目录；
3. 安装目录是否与当前客户端和范围匹配；
4. 重新打开会话或重启客户端；
5. 使用客户端的 Skills 列表确认是否已经发现。

平台资料：

- [Claude Code Skills](https://code.claude.com/docs/en/skills)
- [Cursor Agent Skills](https://cursor.com/docs/skills)
- [OpenAI Build skills](https://learn.chatgpt.com/docs/build-skills)
- [Agent Plugins Specification](https://agent-plugins.org/specification)
