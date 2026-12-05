# AI-native SDLC loop

[简体中文](README.zh-CN.md)

A small set of instructions for coding agents that fix bugs, build features, and follow up on pull requests. Give the agent a task and a stopping point. It chooses checks that fit the risk and reports what actually ran.

| Mode | Example request |
| --- | --- |
| FAST | “Fix the stale subtotal when I remove the last item in my shopping cart.” |
| STANDARD | “Add a completed-items filter to the todo app. Check the empty state.” |
| STEWARD | “Find out why CI failed on PR #42. Prepare a local fix and report the result.” |

The development loop ends with tested behavior. The PR stewardship loop tracks checks and review feedback on the current commit. The continuous improvement loop turns recurring failures into small regression tests or proposed process changes. Each issue gets at most three retries. The user controls publication, merge, and deployment.

## Install and use

For a coding agent that reads Agent Skills from a directory, clone this repository into its skills directory. For example, from the root of a project that uses Codex, run the following commands with Git installed and the destination available.

```sh
mkdir -p .agents/skills
git clone https://github.com/kuifei/ai-native-sdlc-loop.git .agents/skills/ai-native-sdlc-loop
```

Start a new agent session in that project and ask:

> Use $ai-native-sdlc-loop in FAST mode. Fix the shopping cart subtotal bug and show the test you ran.

For another compatible agent, use its documented skills directory and invocation syntax. For one-off use, point the agent at [SKILL.md](SKILL.md) in a local checkout. Instructions default to English and follow requests in Chinese. See the [worked examples](references/examples.md) for expected evidence.

## Credits and license

This independent community project draws on three Anthropic publications. The modes, retry limit, and packaging are this project's design choices. Anthropic has no affiliation with or endorsement of this project.

- Louis Claxton, [The AI-native SDLC playbook](https://claude.com/resources/articles/the-ai-native-sdlc-playbook)
- Jason Clinton, [How Anthropic secures its AI-native software development lifecycle](https://claude.com/resources/articles/how-anthropic-secures-its-ai-native-software-development-lifecycle)
- Addy Osmani, [A practical guide to shipping with Claude Code](https://claude.dev/blog/the-work-after-you-open-a-pr/)

Project files are available under the [MIT License](LICENSE).
