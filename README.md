# OpenAI Model Picker

An agent skill that recommends **which AI model and reasoning level to use for a specific task**, weighing quality requirements, measured performance and cost. When the evidence is thin, it designs a small head-to-head trial on your own material instead of guessing.

Works with Codex and Claude Code (any agent that reads the Agent Skills `SKILL.md` format).

## What it does

- Starts from your actual task: what the deliverable is, which errors would make it unusable, and how a passing result is checked.
- Compares **across models and reasoning levels** in the first answer, not just within one model family.
- Ranks the top options in a table (with a cost-vs-score scatter plot when the data allows), names the first choice, the estimated cost with its unit, and the condition that would change the choice.
- Separates measured cost from calculated cost and from subscription limits, and states its confidence.
- Prefers your own comparable runs over vendor benchmarks, and doesn't count republished results twice.

## Install

```bash
git clone https://github.com/davidadamjeff/openai-model-picker
cp -r openai-model-picker/openai-model-picker ~/.codex/skills/     # Codex
cp -r openai-model-picker/openai-model-picker ~/.claude/skills/    # Claude Code
```

## Example

> Use $openai-model-picker to choose a model for reading order lines from 200 invoices. Every wrong amount has to be reviewed by hand.

## Keeping it current

The bundled data is dated: model results and prices were read from OpenAI's GPT-6.2 launch material on 2026-11-18. The skill tells the agent to verify current prices and availability before a firm recommendation. To add a source, follow the checklist at the end of [references/sources.md](openai-model-picker/references/sources.md).

- [Skill instructions](openai-model-picker/SKILL.md)
- [Source register](openai-model-picker/references/sources.md)
- [Model data and prices](openai-model-picker/references/model-data.md)
- [Full comparison tables](openai-model-picker/references/comparison.md)
- [Worked example: Terminal-Bench-Science](openai-model-picker/references/terminal-bench-science.md)
