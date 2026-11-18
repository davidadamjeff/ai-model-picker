# Modell och resonemang på samma uppgift

Urval ur OpenAI:s [lanseringsmaterial](https://openai.com/sv-SE/index/introducing-gpt-6-2-astra-sol/), bearbetat 2026-11-18. Alla redovisade GPT-6.2-nivåer för dessa två diagram ingår. Jämför rader inom samma test. Skillnaderna är observerade punktvärden. Osäkerhetsintervall saknas i utdraget.

## Harvey-LAB-AA v1.1

Kostnadsaxeln anges i USD. Nämnaren är obekräftad. Godkännande kräver här ett helt godkänt svar utan väsentliga hallucinationer.

| Modell | Resonemangsinsats | Kostnad | Andel helt godkända utan väsentliga hallucinationer |
|---|---|---|---|
| GPT-6.2 Sol | Låg | $0.25 | 3.1% |
| GPT-6.2 Sol | Balanserad | $0.71 | 5.0% |
| GPT-6.2 Sol | Hög | $1.03 | 5.8% |
| GPT-6.2 Sol | Extra hög | $1.23 | 6.1% |
| GPT-6.2 Sol | Max | $1.92 | 11.1% |
| GPT-6.2 Astra | Låg | $0.86 | 2.2% |
| GPT-6.2 Astra | Balanserad | $2.49 | 8.1% |
| GPT-6.2 Astra | Hög | $3.86 | 13.3% |
| GPT-6.2 Astra | Extra hög | $4.31 | 12.8% |
| GPT-6.2 Astra | Max | $6.35 | 15.0% |

## GDPval v2 (internt)

Sista kolumnen är en härledd delkostnad i USD med lanseringspriset 10 USD respektive 40 USD per miljon utdatatoken för GPT-6.2 Sol respektive GPT-6.2 Astra. Indata, cache och omtag tillkommer i en arbetskalkyl.

| Modell | Resonemangsinsats | Utdatatoken | Poäng | Enbart utdata (USD) |
|---|---|---|---|---:|
| GPT-6.2 Sol | Låg | 2,006 | 23.1% | 0.0201 |
| GPT-6.2 Sol | Balanserad | 4,722 | 34.8% | 0.0472 |
| GPT-6.2 Sol | Hög | 12,420 | 42.7% | 0.1242 |
| GPT-6.2 Sol | Extra hög | 18,790 | 45.0% | 0.1879 |
| GPT-6.2 Sol | Max | 33,428 | 46.9% | 0.3343 |
| GPT-6.2 Astra | Låg | 2,112 | 28.9% | 0.0845 |
| GPT-6.2 Astra | Balanserad | 4,987 | 39.3% | 0.1995 |
| GPT-6.2 Astra | Hög | 12,796 | 45.0% | 0.5118 |
| GPT-6.2 Astra | Extra hög | 19,640 | 47.8% | 0.7856 |
| GPT-6.2 Astra | Max | 35,812 | 50.4% | 1.4325 |
