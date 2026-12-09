# 实战 Agent Skills

一组用于 AI 评估、数据应用和软件测试交付的中文 Agent Skills。每个目录可独立使用，方法配有合成示例或可复核的验收步骤。

| Skill | 适用任务 |
| --- | --- |
| [llm-evaluation-experiments](skills/llm-evaluation-experiments/SKILL.md) | 附件证据、配对实验、原始票回放和有限预算下的评估 |
| [deterministic-ai-planning](skills/deterministic-ai-planning/SKILL.md) | 报价、选品或排期的确定性计算与 AI 解释 |
| [quota-aware-data-apps](skills/quota-aware-data-apps/SKILL.md) | API 配额、离线快照、分项缓存和迟到响应 |
| [java-mutation-testing](skills/java-mutation-testing/SKILL.md) | JUnit、JaCoCo 和 PIT 的分支与存活变异补测 |
| [browser-functional-test-evidence](skills/browser-functional-test-evidence/SKILL.md) | Web 功能测试中的动态控件、窗口和截图证据 |
| [embedded-interface-validation](skills/embedded-interface-validation/SKILL.md) | 台架或模拟器的功能状态、回差、I/O 与时序验收 |
| [software-project-delivery](skills/software-project-delivery/SKILL.md) | 主张查证、匿名材料、演示证据和可运行归档 |

## 使用

在 Codex 中，把需要的整个技能目录放入目标代码库的 `.agents/skills/`，然后在该项目的聊天中用 `$技能名` 调用。例如，用 `$java-mutation-testing` 分析本模块的 PIT 报告并补测存活变异。其他支持 Agent Skills 的客户端可参考各自的安装说明。运行测试和生成交付物使用当前项目的工具与配置。

参考 [Agent Skills 格式](https://agentskills.io/specification) 和 [Codex Skills 文档](https://developers.openai.com/codex/skills)。

## 许可证

本仓库采用 [MIT 许可证](LICENSE)。
