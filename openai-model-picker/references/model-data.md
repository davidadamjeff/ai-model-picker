# Model data

Processed 2026-11-18 from the project's saved sources. The figures below reproduce the vendor's material. Price and availability need checking when a recommendation is used.

## Choose the comparison by task

| When the user needs | What the saved evidence shows | How it can be used |
|---|---|---|
| Legal work with strict requirements for correct answers | In Harvey-LAB-AA v1.1, 11.1% were fully accepted without material hallucinations with GPT-6.2 Sol on max ($1.92 on the chart's cost axis). GPT-6.2 Astra on high reached 13.3% ($3.86) and on max 15.0% ($6.35). | Compare both model and reasoning level. The low absolute scores justify expert review for similar tasks. |
| Professional work products, e.g. spreadsheets and memos | On the vendor's internal GDPval v2, GPT-6.2 Sol on extra high and GPT-6.2 Astra on high both reached 45.0%. The chart gives 18,790 and 12,796 output tokens respectively. | With similar quality requirements, both are candidates. Calculate cost with each model's prices and the call's full token usage. An aggregate score says little about a single spreadsheet. |
| Extraction to a fixed schema | The Structured Outputs guide describes how a completed answer can follow a JSON schema. | Check support for the actual schema and measure correct field values on the same examples. Count incomplete answers and retries too. The evidence gives no model ranking for extraction quality. |

Model results and prices come from the saved [launch article](https://openai.com/index/introducing-gpt-6-2-astra-sol/) and its accompanying chart extracts, sections Harvey-LAB-AA v1.1 and GDPval v2 (internal). Chart results apply to the stated test environment.

## Calculate cost for the task

GPT-6.2 launch rates and [GPT-6.3 Astra standard rates](https://openai.com/index/introducing-gpt-6-3-astra/) checked 2026-12-16, USD per million tokens:

| Model | Regular input | Cached input, read | Output |
|---|---:|---:|---:|
| GPT-6.2 Sol | 2 | 0.10 | 10 |
| GPT-6.3 Astra | 8 | 0.40 | 40 |
| GPT-6.2 Astra | 8 | 0.40 | 40 |

For a one-off job, estimate input and output, including billed reasoning tokens. For repeated jobs, use actual usage and split input into regular input, cache reads and any billed cache writes per the current price list. Add up the cost of all attempts and divide by the number of accepted deliveries. If no delivery is accepted, report the usage and zero accepted.

For comparisons over several conversation turns, document reasoning level, prefix changes and any context compaction; they can affect how much earlier work the model reuses. Check the cache outcome in the run's statistics. Compare models on the same work material with the same acceptance criteria.

Method notes in the saved documentation: reasoning.md (reasoning tokens), prompt-caching.md (billing), keep-prefix-unchanged.md and prompt-caching-diagnostics.md (reuse), compaction.md (long runs) and structured-outputs.md (format requirements).
