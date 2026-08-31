# 更新记录

本项目使用语义化版本。发布日期采用 `YYYY-MM-DD`。

## 0.2.0 - 2026-08-31

跨平台发布结构：

- 将 `skills/potential-map/` 明确为唯一的平台中立核心，继续遵循 Agent Skills 开放规范。
- 新增根目录 `plugin.json`，遵循 Agent Plugins 1.0 开放规范。
- 新增 `.claude-plugin/plugin.json`，供 Claude Code 原生插件加载与校验。
- 保留 `.codex-plugin/plugin.json` 与 `agents/openai.yaml` 作为 OpenAI 可选适配，不再将其描述为全平台必需文件。
- 重写 README，增加 Claude Code、Cursor、Codex、ChatGPT 与其他兼容客户端的安装边界、调用方式和兼容矩阵。
- 增加 `npx skills` 跨平台安装入口、手动安装路径和插件市场边界。
- 增加跨平台目录、版本同步与引用完整性验收项。
- 精简 README，将平台安装与发布维护细节拆分到独立文档。
- 收紧 `较强证据` 的独立性要求，避免把同一事件里的行为、结果和表扬重复计数。
- 增加低信息增益停止条件，避免为了走满四轮继续确认已有标签。

## 0.1.0 - 2026-08-31

首次公开测试版：

- 将项目名从 `experience-potential-miner` 精简为 `potential-map`，中文名统一为「潜能地图」。
- 统一中文运行规则、界面文案、参考文档与发布说明。
- 默认最多四次用户回复，每轮先提供二至四条新信号。
- 使用 `较强证据`、`可能`、`有趣线索` 区分材料覆盖度。
- 增加疲劳停止协议，禁止用“最后一个问题”继续延长访谈。
- 增加有证据门槛的职业、服务/产品、行动与收入验证路线。
- 增加标准插件清单、README、MIT License 与行为验收用例。
