# Underlag för modellval

Bearbetat 2026-11-18 från projektets sparade källor. Siffrorna nedan återger leverantörens material. Pris och tillgänglighet behöver kontrolleras när en rekommendation ska användas.

## Välj jämförelse efter arbetsuppgift

| När användaren behöver | Vad det sparade underlaget visar | Hur det kan användas |
|---|---|---|
| Juridiskt arbete med strängt krav på korrekta svar | I Harvey-LAB-AA v1.1 blev 11,1 % helt godkända utan väsentliga hallucinationer med GPT-6.2 Sol på max ($1,92 på diagrammets kostnadsaxel). GPT-6.2 Astra på hög nådde 13,3 % ($3,86) och på max 15,0 % ($6,35). | Jämför både modell och resonemangsnivå. De låga absoluta resultaten motiverar sakkunnig granskning för liknande uppgifter. |
| Professionella arbetsprodukter, exempelvis kalkylblad och promemorior | På leverantörens interna GDPval v2 nådde GPT-6.2 Sol på extra hög och GPT-6.2 Astra på hög båda 45,0 %. Diagrammet anger 18 790 respektive 12 796 utdatatoken. | Vid liknande kvalitetskrav är båda kandidater. Beräkna kostnaden med respektive modells priser och hela anropets tokenförbrukning. En samlad poäng säger lite om ett enskilt kalkylblad. |
| Extraktion till ett fast schema | Guiden om Structured Outputs beskriver hur ett slutfört svar kan följa ett JSON-schema. | Kontrollera stöd för det aktuella schemat och mät korrekta fältvärden på samma exempel. Räkna även ofullständiga svar och omtag. Underlaget ger ingen modellrankning för extraktionskvalitet. |

Modellresultat och prisuppgifter kommer från den sparade [lanseringsartikeln](https://openai.com/sv-SE/index/introducing-gpt-6-2-astra-sol/) och dess medföljande diagramutdrag, avsnitten Harvey-LAB-AA v1.1 och GDPval v2 (internt). Diagrammens resultat gäller den angivna testmiljön.

## Beräkna kostnad för uppgiften

Lanseringsartikelns API-priser i USD per miljon token:

| Modell | Vanlig indata | Cachad indata, läsning | Utdata |
|---|---:|---:|---:|
| GPT-6.2 Sol | 2 | 0,10 | 10 |
| GPT-6.2 Astra | 8 | 0,40 | 40 |

För ett enstaka jobb, uppskatta mängden indata och utdata inklusive debiterade resonemangstoken. För upprepade jobb, använd faktisk förbrukning och fördela indata mellan vanlig indata, cacheläsningar och eventuella debiterade cacheskrivningar enligt aktuell prislista. Summera kostnaden för alla försök och dela med antalet godkända leveranser. Om ingen leverans godkänns, redovisa förbrukningen och noll godkända.

Vid jämförelser över flera samtalsturer, dokumentera resonemangsnivå, prefixändringar och eventuell kontextkomprimering. De kan påverka hur mycket tidigare arbete modellen återanvänder. Kontrollera cacheutfallet i körningens statistik. Jämför modellerna på samma arbetsmaterial och med samma acceptanskriterier.

Metodunderlag i den sparade dokumentationen: reasoning.md (resonemangstoken), prompt-caching.md (debitering), keep-prefix-unchanged.md och prompt-caching-diagnostics.md (återanvändning), compaction.md (långa förlopp) och structured-outputs.md (formatkrav).
