# AI-native SDLC loop

[English](README.md)

一套供编程智能体使用的轻量指令，适用于修复缺陷、开发功能和跟进拉取请求（PR）。给出任务和结束条件，智能体会按风险选择检查方法，并汇报实际运行结果。

| 模式 | 请求示例 |
| --- | --- |
| FAST | “购物车删除最后一件商品后，小计仍然显示旧金额。请修复。” |
| STANDARD | “给待办应用添加只看已完成事项的筛选功能，验证没有匹配项时的显示。” |
| STEWARD | “检查 PR #42 的 CI 失败原因，在本地修复并报告结果。” |

开发循环用实际测试确认行为。PR 跟进循环核对当前提交的检查结果与审查意见。持续改进循环针对反复出现的问题补回归测试，或向维护者提出流程改进建议。每个问题最多重试三次。发布、合并和部署由用户决定。

## 安装与使用

如果编程智能体支持从目录读取 Agent Skills，可将本仓库克隆到它的技能目录。以 Codex 为例，在已安装 Git 且目标目录可用的项目根目录执行以下命令。

```sh
mkdir -p .agents/skills
git clone https://github.com/kuifei/ai-native-sdlc-loop.git .agents/skills/ai-native-sdlc-loop
```

在该项目中新开一个会话，输入：

> 使用 $ai-native-sdlc-loop 的 FAST 模式，修复购物车小计错误，告诉我运行了哪个测试以及实际结果。

其他兼容智能体请使用各自文档指定的技能目录和调用方式。临时使用时，也可让智能体直接读取本地副本中的 [SKILL.md](SKILL.md)。默认使用英语，支持中文交互。[三个场景示例](references/examples.md)说明了应收集哪些证据。

## 出处与许可

本项目由社区独立维护，参考了 Anthropic 发布的三篇文章。模式划分、重试上限和项目组织方式由本项目自行设计。本项目与 Anthropic 无隶属关系，也未获其背书。

- Louis Claxton，[The AI-native SDLC playbook](https://claude.com/resources/articles/the-ai-native-sdlc-playbook)
- Jason Clinton，[How Anthropic secures its AI-native software development lifecycle](https://claude.com/resources/articles/how-anthropic-secures-its-ai-native-software-development-lifecycle)
- Addy Osmani，[A practical guide to shipping with Claude Code](https://claude.dev/blog/the-work-after-you-open-a-pr/)

项目文件采用 [MIT 许可证](LICENSE)。
