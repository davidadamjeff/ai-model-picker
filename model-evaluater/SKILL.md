---
name: model-evaluater
description: Rekommendera AI-modell och resonemangsnivå för en konkret arbetsuppgift utifrån kvalitetskrav, uppmätt prestation och kostnad. Använd vid modellval, jämförelse av modeller eller planering av ett litet jämförande prov på användarens egna uppgifter.
---

# Välj modell för arbetet

Utgå från arbetet som redan pågår. Identifiera leveransen, vilka fel som skulle göra den oanvändbar och hur ett godkänt resultat kan kontrolleras. Ta hänsyn till tillgängliga modeller, verktyg, indataformat, tidskrav och om kostnaden gäller API-anrop eller användarens abonnemang. Fråga bara när svaret faktiskt kan ändra valet.

1. Matcha själva arbetsmomentet och bedömningen mot [källregistret](references/kallor.md). Läs relevanta datapunkter i [modellunderlaget](references/modellval.md). Verifiera tillgång, stödda inställningar och aktuella priser före en skarp rekommendation. Utan färska uppgifter, datera antagandet och ge en preliminär bedömning.
2. Jämför över modellgränser redan i första svaret. Ställ exempelvis Sol hög/extra hög/max mot Astra låg/balanserad på samma arbetsmoment. För juridiskt arbete och professionella arbetsprodukter, använd [de fullständiga 6.2-serierna](references/jamforelse.md). Visa den närmaste relevanta kombinationen och dess avvägning i siffror även om du sedan väljer bort den. Sök även efter en inställning som både kostar mindre och får minst lika hög poäng. Rangordna med jämförbara kostnadsmått och respektive kandidats observerade förbrukning. En kalkyl med lika många token beskriver bara ett prisscenario. Om jämförbara data saknas, ange luckan och jämför kandidaterna i ett lokalt prov när det är motiverat. Välj den billigaste kandidat som sannolikt uppfyller kvalitetskravet. När kravet saknar siffra, beskriv vilken konkret kvalitetsvinst merkostnaden kan köpa. Ett benchmarkmedel är en ledtråd till ett prov, ingen garanti för en enskild leverans.
3. Föredra egna jämförbara körningar när de speglar arbetsmaterial, verktyg och acceptanskriterier. Väg sedan oberoende mätningar och leverantörstester efter relevans och metod. Identifiera vem som körde testet och undvik att räkna återpublicerade resultat som nya belägg.
4. Ange förstaval, skäl, uppskattad kostnad med enhet och det villkor som skulle ändra valet. Gradera tilltron som hög, måttlig eller låg och motivera med hur nära underlaget ligger uppgiften. Vid kunskapslucka, ge en testbar hypotes. Skilj uppmätt kostnad från beräknad kostnad och abonnemangets användningsgränser.

## Visa de mest prisvärda valen först

Börja svaret med en enkel Markdown-tabell. Visa normalt de tre mest relevanta kombinationerna, med bästa valet som nummer 1. Ange arbetsmoment och urvalsgrund i en kort rad ovanför tabellen. Använd kolumnerna **Plats | Modell och nivå | Resultat | Kostnad | Varför här?**. Skriv ut testnamn, enhet och kostnadens omfattning, gärna direkt i kolumnrubriken. När flera exempel har olika kvalitetsmått eller olika vinnare, ge varje exempel en egen liten tabell.

Använd kostnad per godkänd leverans när sådana mätningar finns. Med ett kvalitetsgolv, rangordna de kombinationer som klarar golvet efter jämförbar kostnad. Utan fast golv, motivera förstaplatsen med vilken kvalitetsvinst merkostnaden köper för användarens uppgift. Visa gärna en närliggande kandidat utanför topp tre i en kort mening om den förklarar valet. Om endast två kombinationer har tillräckligt underlag, visa två. Markera delad plats eller osäker ordning när skillnaderna inte går att avgöra. Ange saknade värden som ”okänt”. Avsluta med tilltro och när det är värt att byta.

## När en provkörning kan avgöra valet

Föreslå exempelvis 5–10 representativa fall, även ett svårt fall. Bestäm godkännandekriteriet före körningen. Ge kandidaterna samma material, verktyg och omtagsbudget. Bedöm svaren utan modellnamn när mänskligt omdöme behövs. Redovisa antal godkända vid första försöket och efter omtag, totalkostnad per godkänd leverans samt granskningstid separat. Om ingen blev godkänd, ange total kostnad och noll godkända. Beskriv osäkerheten vid små skillnader. En begäran om råd räcker för att utforma provet. Betalda provkörningar eller överföring av arbetsmaterial till en ny tjänst kräver att detta ingår i uppdraget.
