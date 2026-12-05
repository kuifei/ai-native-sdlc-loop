# AI-native SDLC loop

[English](README.md)

一套供编程智能体使用的轻量指令，适用于修复缺陷、开发功能和跟进拉取请求（PR）。给出任务和结束条件，智能体会按风险选择检查方法，并汇报实际运行结果。

## 1. 安装与使用

如果编程智能体支持从目录读取 Agent Skills，可将本仓库克隆到它的技能目录。以 Codex 为例，在已安装 Git 且目标目录可用的项目根目录执行以下命令。

```sh
mkdir -p .agents/skills
git clone https://github.com/kuifei/ai-native-sdlc-loop.git .agents/skills/ai-native-sdlc-loop
```

要启用三个短指令，请在同一项目根目录执行下面的命令。如果已安装旧版，先运行 `git -C .agents/skills/ai-native-sdlc-loop pull --ff-only` 更新。

```sh
cp -R .agents/skills/ai-native-sdlc-loop/shortcuts/sdlc-loop-* .agents/skills/
```

在该项目中新开一个会话，输入：

> $sdlc-loop-fast 修复购物车小计错误，告诉我运行了哪个测试以及实际结果。

其他兼容智能体请使用各自文档指定的技能目录和调用方式。临时使用时，也可让智能体直接读取本地副本中的 [SKILL.md](SKILL.md)。默认使用英语，支持中文交互。[三个场景示例](references/examples.md)说明了应收集哪些证据。

## 2. 核心架构

| 循环 | 工作顺序 | 结束条件 |
| --- | --- | --- |
| 开发 | 规划 → 编码 → 测试 → 修复 | 已运行验收检查并记录结果，或已定位具体阻碍。 |
| PR 跟进 | 审查 → CI → 分析反馈 → 修复 → 复查 | 已核对当前提交的检查结果，并说明待决事项。 |
| 持续改进 | 交付 → 观察 → 总结 → 改进 | 已为重复故障验证一项预防措施，或向维护者提出改进建议。 |

安全与治理贯穿三个循环。各阶段沿用仓库已有的 Git 工作流、测试、CI 和审批规则。

## 3. 项目目录

[SKILL.md](SKILL.md) 是智能体读取的入口，其余文件按任务需要查阅。

| 文件 | 何时使用 |
| --- | --- |
| [development-workflow.md](references/development-workflow.md) | 明确验收标准、实现并验证功能，或从交付反馈中总结经验 |
| [security-guardrails.md](references/security-guardrails.md) | 按风险选择检查，判断所需权限及审批边界 |
| [pr-stewardship.md](references/pr-stewardship.md) | 处理审查意见、诊断 CI、判断何时重试或交接 |
| [sources.md](references/sources.md) | 查看三篇文章的出处及各自对设计的影响 |
| [examples.md](references/examples.md) | 查看购物车缺陷、待办筛选和已有 PR 三个场景 |
| [agents/openai.yaml](agents/openai.yaml) | 供兼容客户端显示名称、简介和调用示例 |

## 4. 执行模式

在 Codex 中，可以在请求开头写上对应模式的短指令，再说明要做什么、做到哪一步。下面三条指令可以直接复制：

```text
$sdlc-loop-fast 修复待办应用可以保存空白标题的问题，运行回归测试，改动保留在本地。
```

```text
$sdlc-loop-standard 给待办应用添加“只看已完成”筛选。先列出验收条件，再实现并测试，最后开 PR。
```

```text
$sdlc-loop-steward 跟进 PR #1。处理审查意见，允许推送修复。确认 GitHub Actions 通过且对应 PR 最新提交后，在原评论下回复，保留 PR 待我合并。
```

也可以只写技能名和任务，省略模式名。智能体会按任务自动选择：低风险的小修复用 FAST，功能开发用 STANDARD，跟进已有 PR 用 STEWARD。无论是否指定模式，都可以写清允许哪些远程操作。

```text
使用 $ai-native-sdlc-loop 查明 PR #42 的 CI 检查为何失败。报告原因，如需修复，改动保留在本地。
```

一次任务可以跨越多个循环。例如 STANDARD 可以从开发一路跟进到 PR 交付。三种模式均按实际风险调整验证深度。

## 5. 八条核心规则

1. **先理解，再实施。** 从用户实际操作的入口追踪现有行为。
2. **定义验收标准。** 写清任务成功后能观察到什么。
3. **保持修改聚焦。** 每一处改动都应服务于验收目标。
4. **测试并迭代。** 实际运行相关检查，记录观察到的结果。
5. **遵守安全边界。** 使用最小权限，遵守仓库审批要求。
6. **跟进 PR 全过程。** 用户要求交付时，开 PR 后继续跟进检查和审查，直到约定的结束点。
7. **限制重试，及时求助。** 同一根因最多重试三次；需要人工决策时提前停下，说明已经试过什么。
8. **从重复故障中学习。** 针对已经证实的缺口，补一项回归检查或提出改进建议。

## 6. V1 设计定位

这套可复用的轻量工程指令覆盖规划、开发、测试、安全审查、PR 跟进和交付。智能体可以在用户授权的范围内自主迭代。

- **轻量。** 日常修复只需一个可观察的目标和有针对性的检查。
- **可移植。** Codex、Claude Code 等编程智能体均可读取 Markdown 指令。
- **实用。** 复用仓库现有工具，用实际运行结果交代进展。
- **可控。** 限制重试次数，把受权限约束的决策交给负责人。
- **可扩展。** 实际使用中出现重复问题时再补充指引。V1 用普通工作记录和现有检查跟踪进度，无需独立状态引擎或验证框架。

## 出处与许可

本项目由社区独立维护，参考了 Anthropic 发布的三篇文章。模式划分、重试上限和项目组织方式由本项目自行设计。本项目与 Anthropic 无隶属关系，也未获其背书。

- Louis Claxton，[The AI-native SDLC playbook](https://claude.com/resources/articles/the-ai-native-sdlc-playbook)
- Jason Clinton，[How Anthropic secures its AI-native software development lifecycle](https://claude.com/resources/articles/how-anthropic-secures-its-ai-native-software-development-lifecycle)
- Addy Osmani，[A practical guide to shipping with Claude Code](https://claude.dev/blog/the-work-after-you-open-a-pr/)

项目文件采用 [MIT 许可证](LICENSE)。
