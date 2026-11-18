---
name: model-evaluater
description: Rekommendera AI-modell och resonemangsnivå för en konkret arbetsuppgift utifrån kvalitetskrav, uppmätt prestation och kostnad. Använd vid modellval, jämförelse av modeller eller planering av ett litet jämförande prov på användarens egna uppgifter.
---

# Välj modell för arbetet

Utgå från arbetet som redan pågår. Identifiera leveransen, vilka fel som skulle göra den oanvändbar och hur ett godkänt resultat kan kontrolleras. Ta hänsyn till tillgängliga modeller, verktyg, indataformat, tidskrav och om kostnaden gäller API-anrop eller användarens abonnemang. Fråga bara när svaret faktiskt kan ändra valet.

1. Matcha själva arbetsmomentet och bedömningen mot [källregistret](references/kallor.md). Läs relevanta datapunkter i [modellunderlaget](references/modellval.md). Verifiera tillgång, stödda inställningar och aktuella priser före en skarp rekommendation. Utan färska uppgifter, datera antagandet och ge en preliminär bedömning.
2. Jämför kombinationer av modell och stödd resonemangsnivå. Välj den billigaste kandidat som sannolikt uppfyller kvalitetskravet. När kravet saknar siffra, beskriv vilken konkret kvalitetsvinst merkostnaden kan köpa. Ett benchmarkmedel är en ledtråd till ett prov, ingen garanti för en enskild leverans.
3. Föredra egna jämförbara körningar när de speglar arbetsmaterial, verktyg och acceptanskriterier. Väg sedan oberoende mätningar och leverantörstester efter relevans och metod. Identifiera vem som körde testet och undvik att räkna återpublicerade resultat som nya belägg.
4. Ange förstaval, skäl, uppskattad kostnad med enhet och det villkor som skulle ändra valet. Gradera tilltron som hög, måttlig eller låg och motivera med hur nära underlaget ligger uppgiften. Vid kunskapslucka, ge en testbar hypotes. Skilj uppmätt kostnad från beräknad kostnad och abonnemangets användningsgränser.

## När en provkörning kan avgöra valet

Föreslå exempelvis 5–10 representativa fall, även ett svårt fall. Bestäm godkännandekriteriet före körningen. Ge kandidaterna samma material, verktyg och omtagsbudget. Bedöm svaren utan modellnamn när mänskligt omdöme behövs. Redovisa antal godkända vid första försöket och efter omtag, totalkostnad per godkänd leverans samt granskningstid separat. Om ingen blev godkänd, ange total kostnad och noll godkända. Beskriv osäkerheten vid små skillnader. En begäran om råd räcker för att utforma provet. Betalda provkörningar eller överföring av arbetsmaterial till en ny tjänst kräver att detta ingår i uppdraget.
