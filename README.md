# AI-native SDLC loop

[简体中文](README.zh-CN.md)

A small set of instructions for coding agents that fix bugs, build features, and follow up on pull requests. Give the agent a task and a stopping point. It chooses checks that fit the risk and reports what actually ran. This project draws on three Anthropic publications.

## 1. Install and use

For a coding agent that reads Agent Skills from a directory, clone this repository into its skills directory. For example, from the root of a project that uses Codex, run the following commands with Git installed and the destination available.

```sh
mkdir -p .agents/skills
git clone https://github.com/kuifei/ai-native-sdlc-loop.git .agents/skills/ai-native-sdlc-loop
```

To enable the three shortcuts, run this from the same project root. For an existing installation, update the clone first with `git -C .agents/skills/ai-native-sdlc-loop pull --ff-only`.

```sh
cp -R .agents/skills/ai-native-sdlc-loop/shortcuts/sdlc-loop-* .agents/skills/
```

Start a new agent session in that project and ask:

> $sdlc-loop-fast Fix the shopping cart subtotal bug and show the test you ran.

For another compatible agent, use its documented skills directory and invocation syntax. For one-off use, point the agent at [SKILL.md](SKILL.md) in a local checkout. Instructions default to English and follow requests in Chinese. See the [worked examples](references/examples.md) for expected evidence.

## 2. Core architecture

| Loop | Workflow | When it finishes |
| --- | --- | --- |
| Development | Plan → Code → Test → Fix | The acceptance checks have run and their outcomes are recorded, or a specific blocker is identified. |
| PR stewardship | Review → CI → Feedback → Fix → Recheck | The current head has been checked and outstanding decisions are named. |
| Continuous improvement | Deliver → Observe → Learn → Improve | A recurring failure has a tested prevention measure or an owner-facing proposal. |

Security and governance apply across all three loops. Use the project's existing Git workflow, tests, CI, and approval rules.

## 3. Project layout

[SKILL.md](SKILL.md) is the portable entry point. Open supporting files when the task calls for them.

| File | Use it for |
| --- | --- |
| [development-workflow.md](references/development-workflow.md) | Acceptance criteria, implementation, testing, and learning from delivery |
| [security-guardrails.md](references/security-guardrails.md) | Risk-based checks, least privilege, and approval decisions |
| [pr-stewardship.md](references/pr-stewardship.md) | Review triage, CI diagnosis, retries, and handoff |
| [sources.md](references/sources.md) | Attribution and how each publication informed the design |
| [examples.md](references/examples.md) | A shopping cart bug, a todo feature, and an existing PR |
| [agents/openai.yaml](agents/openai.yaml) | Optional display metadata for compatible clients |

## 4. Execution modes

In Codex, start your request with the shortcut for the mode you want. Include the outcome you want and where the agent should stop. Copy any of these prompts:

```text
$sdlc-loop-fast Fix the todo app so it rejects blank titles. Run a regression test and keep the changes local.
```

```text
$sdlc-loop-standard Add a completed-items filter to the todo app. Define acceptance criteria, implement the feature, run the tests, and open a PR.
```

```text
$sdlc-loop-steward Follow PR #1. Address the review comments and push fixes. Once GitHub Actions passes for the latest PR commit, reply in the original review thread and leave the PR open for me to merge.
```

To let the agent choose automatically, name the skill and describe the task without a mode. It selects FAST for a small, low-risk fix, STANDARD for feature development, or STEWARD for follow-up on an existing PR. Specify any limits on remote actions in either case.

```text
Use $ai-native-sdlc-loop to investigate the failing CI check on PR #42. Report the cause and keep any fix local.
```

A task can cross loops. STANDARD can take a feature through development and into PR stewardship. Risk determines the depth of checks in every mode.

## 5. Eight operating rules

1. **Understand before implementing.** Trace the current behavior through the user's entry point.
2. **Define acceptance criteria.** Say what someone can observe when the task succeeds.
3. **Make small, focused changes.** Keep the diff tied to those criteria.
4. **Test and iterate.** Run the relevant check and record its actual outcome.
5. **Enforce security boundaries.** Use the minimum permissions and respect approval gates.
6. **Own the PR lifecycle.** When delivery is requested, follow checks and review to the agreed stopping point.
7. **Escalate instead of looping indefinitely.** Allow at most three retries per underlying issue. Stop earlier when the next step needs a person.
8. **Learn from recurring failures.** Turn a demonstrated gap into a focused regression check or a proposed improvement.

## 6. V1 design goals

A lightweight, reusable engineering skill for planning, implementation, testing, security review, PR stewardship, and delivery within the user's authorization.

- **Lightweight.** A routine fix needs one observable goal and a focused check.
- **Portable.** The Markdown instructions can be read by coding agents such as Codex and Claude Code.
- **Practical.** Use the repository's existing tools and report what they show.
- **Controllable.** Bound retries and leave privileged decisions with their owners.
- **Extensible.** Add guidance when real usage reveals a repeatable gap. V1 uses ordinary working notes and existing checks without a separate state engine or verification framework.

## Credits and license

This independent community project draws on three Anthropic publications. The modes, retry limit, and packaging are this project's design choices. Anthropic has no affiliation with or endorsement of this project.

- Louis Claxton, [The AI-native SDLC playbook](https://claude.com/resources/articles/the-ai-native-sdlc-playbook)
- Jason Clinton, [How Anthropic secures its AI-native software development lifecycle](https://claude.com/resources/articles/how-anthropic-secures-its-ai-native-software-development-lifecycle)
- Addy Osmani, [A practical guide to shipping with Claude Code](https://claude.dev/blog/the-work-after-you-open-a-pr/)

Project files are available under the [MIT License](LICENSE).
