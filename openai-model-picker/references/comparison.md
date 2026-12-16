# Model and reasoning level on the same task

Selection from OpenAI's [launch material](https://openai.com/index/introducing-gpt-6-2-astra-sol/), processed 2026-11-18. All reported GPT-6.2 levels for these two charts are included. Compare rows within the same test. Differences are observed point values; the extract has no confidence intervals.

## Harvey-LAB-AA v1.1

The cost axis is in USD. The denominator is unconfirmed. Passing here requires a fully accepted answer without material hallucinations.

| Model | Reasoning effort | Cost | Share fully accepted without material hallucinations |
|---|---|---|---|
| GPT-6.2 Sol | Low | $0.25 | 3.1% |
| GPT-6.2 Sol | Balanced | $0.71 | 5.0% |
| GPT-6.2 Sol | High | $1.03 | 5.8% |
| GPT-6.2 Sol | Extra high | $1.23 | 6.1% |
| GPT-6.2 Sol | Max | $1.92 | 11.1% |
| GPT-6.2 Astra | Low | $0.86 | 2.2% |
| GPT-6.2 Astra | Balanced | $2.49 | 8.1% |
| GPT-6.2 Astra | High | $3.86 | 13.3% |
| GPT-6.2 Astra | Extra high | $4.31 | 12.8% |
| GPT-6.2 Astra | Max | $6.35 | 15.0% |

## GDPval v2 (internal)

The last column is a derived partial cost in USD at the launch price of 10 USD and 40 USD per million output tokens for GPT-6.2 Sol and GPT-6.2 Astra respectively. Input, cache and retries come on top in a working estimate.

| Model | Reasoning effort | Output tokens | Score | Output only (USD) |
|---|---|---|---|---:|
| GPT-6.2 Sol | Low | 2,006 | 23.1% | 0.0201 |
| GPT-6.2 Sol | Balanced | 4,722 | 34.8% | 0.0472 |
| GPT-6.2 Sol | High | 12,420 | 42.7% | 0.1242 |
| GPT-6.2 Sol | Extra high | 18,790 | 45.0% | 0.1879 |
| GPT-6.2 Sol | Max | 33,428 | 46.9% | 0.3343 |
| GPT-6.2 Astra | Low | 2,112 | 28.9% | 0.0845 |
| GPT-6.2 Astra | Balanced | 4,987 | 39.3% | 0.1995 |
| GPT-6.2 Astra | High | 12,796 | 45.0% | 0.5118 |
| GPT-6.2 Astra | Extra high | 19,640 | 47.8% | 0.7856 |
| GPT-6.2 Astra | Max | 35,812 | 50.4% | 1.4325 |
