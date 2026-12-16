# GPT-6.3 Astra

Checked 2026-12-16. OpenAI announced a staged rollout on December 11 for Plus, Pro, Business, Enterprise and Edu in ChatGPT Work and Codex. Check the current conversation’s model picker. [ChatGPT release notes](https://help.openai.com/en/articles/6825453-chatgpt-release-notes)

The [API model](https://developers.openai.com/api/docs/models/gpt-6.3-astra) is `gpt-6.3-astra`. Fixed efforts are low, medium, high, xhigh and max. Persistent mode is a separate option for long tasks in Codex and the Responses API. Omit fixed effort when using persistent reasoning and account for time and total spend. For audio and video, check client support and verify important events against timestamps.

## Terminal coding

Data from the Terminal-Bench 4.1 chart in [OpenAI’s launch article](https://openai.com/index/introducing-gpt-6-3-astra/). Keep the separate AA panel (60.6% for GPT-6.3 Astra · medium) in its own series. Terminal-Bench-Science 0.1 measures a different task.

| Model and effort | Score | USD per task |
|---|---:|---:|
| GPT-6.3 Astra · low | 49.7% | 0.68 |
| GPT-6.3 Astra · medium | 62.4% | 1.31 |
| GPT-6.3 Astra · high | 65.5% | 2.10 |
| GPT-6.3 Astra · extra high | 64.8% | 2.72 |
| GPT-6.3 Astra · max | 67.3% | 4.40 |
| GPT-6.2 Astra · low | 51.8% | 1.40 |
| GPT-6.2 Astra · medium | 59.1% | 2.21 |
| GPT-6.2 Astra · high | 61.2% | 3.20 |
| GPT-6.2 Astra · extra high | 60.9% | 3.55 |
| GPT-6.2 Astra · max | 62.4% | 4.91 |

For similar work, start with GPT-6.3 Astra · medium. GPT-6.3 Astra · high gains 3.1 percentage points for $0.79 more. GPT-6.3 Astra · extra high costs more and scores lower than GPT-6.3 Astra · high. GPT-6.3 Astra · max gains another 1.8 points for $2.30 over GPT-6.3 Astra · high. GPT-6.2 Sol is absent from this series. Use matched local trials to compare it.

## Other tasks

The same article’s overview reports these GPT-6.3 Astra results without specifying effort in the table. Use them to shortlist candidates. Keep unknown effort separate from ranked settings.

| Benchmark | Score | Reported cost (USD) |
|---|---:|---:|
| Terminal-Bench-Science 0.1 | 78.9% | 10.28 |
| Harvey Legal Agent Benchmark-AA v1.1 | 17.5% | 13.22 |
| FrontierCode-AA 2.0 | 48.4% | 7.78 |
| Vals Code Migration v1.1 | 89.6% | 46.77 |
| Vals Index v2.3 | 71.7% | 15.94 |
