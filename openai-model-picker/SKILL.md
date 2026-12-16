---
name: openai-model-picker
description: Recommend an AI model and reasoning level for a concrete task based on quality requirements, measured performance and cost. Use when choosing a model, comparing models, or planning a small head-to-head trial on the user's own tasks.
---

# Pick the model for the job

Give the model's full version name and chosen reasoning level in every recommendation and comparison, for example **GPT-6.2 Astra · high**. Use the same label in every table row, chart label and sentence, even when all candidates are from the same generation. If the source has no version, write "version unknown".

Start from the work already in progress. Identify the deliverable, which errors would make it unusable, and how a passing result can be checked. Take into account the available models, tools, input format, time constraints, and whether cost means API calls or the user's subscription. Ask only when the answer could actually change the choice.

1. Check [GPT-6.3 Astra and its direct comparison with GPT-6.2 Astra](references/gpt-6-3-astra.md) when relevant. Consider newer candidates even when historical charts have more detail. Label missing effort as “effort unknown” and keep those results separate from ranked settings. Match the actual task and how it is judged against the [source register](references/sources.md). Read the relevant data points in the [model data](references/model-data.md). Verify access, supported settings and current prices before a firm recommendation. Without fresh data, date the assumption and give a preliminary assessment.
2. Compare across model boundaries in the first answer. For example, put GPT-6.2 Sol · high against GPT-6.3 Astra · medium on the same task. For legal work and professional work products, use [the full 6.2 series](references/comparison.md). Show the nearest relevant combination and its trade-off in numbers even if you then rule it out. Also look for a setting that both costs less and scores at least as high. Rank with comparable cost measures and each candidate's observed usage; a calculation with equal token counts describes only one price scenario. If comparable data is missing, name the gap and compare the candidates in a local trial when justified. Respect explicit quality requirements and budgets. When the requirement has no number, describe what concrete quality gain the extra cost can buy. A benchmark average is a hint for a trial, not a guarantee for a single delivery.
3. Prefer the user's own comparable runs when they reflect the real material, tools and acceptance criteria. Then weigh independent measurements and vendor tests by relevance and method. Identify who ran the test, and don't count republished results as new evidence.
4. Give the first choice, the reason, an estimated cost with its unit, and the condition that would change the choice. Rate confidence as high, moderate or low, justified by how close the evidence is to the task. Where knowledge is missing, give a testable hypothesis. Keep measured cost, calculated cost and subscription usage limits apart.

## Select candidates before ranking

Default selection as of 2026-12-16. A = active, R = reserve, U = phased out of default recommendations.

| Model | Low | Medium | High | Extra high | Max |
|---|---|---|---|---|---|
| GPT-6.2 Sol | A | A | A | A | A |
| GPT-6.3 Astra | A | A | A | R | A |
| GPT-6.2 Astra | U | R | R | R | R |
| GPT-6.1 Sol | R | U | U | U | U |
| GPT-6 Astra | U | U | U | U | U |

Start with available active options that meet the task requirements. Check relevant measurements for reserves too. Include a reserve when it offers a concrete advantage on this task or covers a requirement the active options miss. Briefly explain the exception. Show phased-out options only on explicit request or when the user is limited to them. These labels describe this skill’s selection policy. Evaluate unclassified models including GPT-6 Luna and GPT-6.1 Terra, and persistent mode, separately.

Filter within the same test, environment and cost measure. Drop a candidate from the ranking if another feasible choice costs less for at least the same quality or costs the same for higher quality. For uncertain results or partial costs, limit the conclusion to the observed metric. Show explicitly requested exclusions as unranked comparisons. Allow fewer than three ranked choices.

Example from [PatchBench in the November release](https://openai.com/index/introducing-gpt-6-2-astra-sol/). GPT-6.2 Sol · max scores 75.6% at $0.85. For higher quality, bring back GPT-6.2 Astra · extra high as a reserve at 79.7% for $2.45. GPT-6.2 Astra · max scores the same 79.7% at $4.18 and drops out for this test.

## Show the best-value options first

Show a scatter plot directly above the ranked Markdown table when at least two rows have comparable numeric cost and quality. Generate and embed it in the answer with an available charting tool. Use the same data as the table: cost on the x-axis and score on the y-axis, with units and test names. Label points with model and level, highlight the first choice and set comparison rows apart. Give different tests or cost units separate charts. Leave out points with unknown values but keep their rows in the table. If images aren't supported or the data is too thin, show the table directly. Normally show the three most relevant combinations, with the best choice as number 1. State the task and selection basis in a short line above the table. Use the columns **Rank | Model and level | Score | Cost | Why here?**. Spell out test name, unit and what the cost covers, ideally in the column header. When several examples have different quality measures or different winners, give each its own small table.

Use cost per accepted delivery when such measurements exist. With a quality floor, rank the combinations that clear it by comparable cost. When the user wants high performance at a reasonable cost, compare the whole cost curve without inventing a quality floor. Sort candidates by cost and identify which ones raise the best score reached. Pick as number 1 a well-justified balance point where further quality starts getting expensive. Also show a more expensive option that gives a clear lift, including across model boundaries. Look past intermediate steps with weak returns. Add a "Difference vs …" column with both score difference and extra cost against a named alternative. Show a requested but weak intermediate step as a comparison row outside the ranking. Let budget and the value of fewer errors decide what is reasonable, with no universal price limit. See [Terminal-Bench-Science](references/terminal-bench-science.md) for a worked example. Mention a nearby candidate outside the top three in one sentence if it explains the choice. If only two combinations have enough evidence, show two. Mark shared rank or uncertain order when differences can't be decided. Write missing values as "unknown". End with confidence and when it's worth switching.

## When a trial run can decide

Suggest, for example, 5–10 representative cases, including one hard case. Fix the acceptance criterion before the run. Give the candidates the same material, tools and retry budget. Judge answers blind to model name when human judgment is needed. Report the number accepted on the first attempt and after retries, total cost per accepted delivery, and review time separately. If none passed, give total cost and zero accepted. Describe the uncertainty for small differences. A request for advice is enough to design the trial. Paid trial runs, or sending work material to a new service, require that this is part of the assignment.
