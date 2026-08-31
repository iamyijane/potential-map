# 贡献与发布检查

欢迎提交 Issue 或 Pull Request。潜能地图仍处于公开测试阶段，最有价值的改进来自真实失效场景，而不是增加更多抽象标签。

## 修改原则

- 保留“最多四次用户回复先交图”的默认体验；
- 每轮先返回可见信号，再决定是否追问；
- 区分证据、推测、能量、价值边界和未知；
- 不把个人经历直接扩展成职业、产品、市场或收入结论；
- 不因单个案例不满意，把个人偏好写成所有用户都必须遵守的规则；
- 不复制 Claude、Cursor、Codex 三份运行指令。

行为修改最好同时提供：

- 一个完成脱敏的真实失效场景；
- 期望行为与当前行为的差异；
- 修改会影响的模式、证据状态或边界；
- 更新后的行为验收用例。

## 仓库结构

```text
potential-map/
├── plugin.json
├── .claude-plugin/plugin.json
├── .codex-plugin/plugin.json
├── skills/potential-map/
│   ├── SKILL.md
│   ├── agents/openai.yaml
│   └── references/
├── docs/installation.md
├── tests/behavior-cases.md
├── CHANGELOG.md
├── LICENSE
└── README.md
```

`skills/potential-map/` 是唯一的平台中立核心。平台清单只负责发现、展示与分发。

## 结构验证

安装 [`skills-ref`](https://github.com/agentskills/agentskills/tree/main/skills-ref) 后：

```bash
skills-ref validate skills/potential-map
```

在带有 OpenAI 系统 Skill 的环境中：

```bash
python3 ~/.codex/skills/.system/skill-creator/scripts/quick_validate.py skills/potential-map
python3 ~/.codex/skills/.system/plugin-creator/scripts/validate_plugin.py .
```

安装了 Claude Code CLI 时：

```bash
claude plugin validate .
```

结构校验通过不代表洞察质量已经被证明。行为变化还需要回放 [行为验收用例](tests/behavior-cases.md)。

## 版本同步

发布时保持以下版本号一致：

- `skills/potential-map/SKILL.md` 的 `metadata.version`；
- 根目录 `plugin.json`；
- `.claude-plugin/plugin.json`；
- `.codex-plugin/plugin.json`；
- `README.md` 与 `CHANGELOG.md`。

使用语义化版本：修正文案和小问题递增补丁版本；改变轮次、证据状态、输出契约或继续路线递增次版本；破坏现有调用方式递增主版本。
