# Från anmälan till dom

Bygg rättsprocessens kedja i rätt ordning: brottet polisanmäls, polisen utreder, åklagaren väcker åtal, rättegången hålls i tingsrätten och domen meddelas – och till sist överklagandet. Tryck på ett steg i lådan så hamnar det i första tomma rutan, tryck på en fylld ruta för att ta tillbaka det. Tre nivåer med fyra, fem och sju steg.

![Från anmälan till dom](public/kort.png)

**Spela:** https://anmalantilldom.skolappar.org · **På Skolappar:** [skolappar.org/app/anmalantilldom](https://www.skolappar.org/app/anmalantilldom) · öppen källkod (MIT)

## Om appen

Ett brott har hänt. Vem gör vad, och i vilken ordning? I Från anmälan till dom bygger eleven kedjan från polisanmälan till dom och laga kraft, med verkliga steg och aktörer: Polisen, Åklagaren, Tingsrätten och Hovrätten.

Nivå 1 (fyra steg, första steget förankrat): Brottet polisanmäls → Förundersökning → Åklagaren väcker åtal → Huvudförhandling. Nivå 2 (fem steg, utan hjälp): Förundersökning → Åtal → Huvudförhandling → Domen meddelas → Överklagning eller laga kraft. Nivå 3 (sju steg, hela brottmålet i domstolarnas egen ordning): även försvarare och målsägandebiträde samt yttranden från Kriminalvården, socialtjänsten eller Migrationsverket.

Varje ärende är påhittat men rimligt, och kedjan är den verkliga proceduren – hämtad från Sveriges domstolars beskrivning "Det här händer i ett brottmål – Från förundersökning till dom" och från polisen.se. Källan står på startskärmen.

Rätt ordning ger en stjärna. Fel ordning kostar ingenting: steget studsar tillbaka med en förklaring, och efter två försök pulserar rätt bricka. Allt som sägs står också skrivet, så appen fungerar med ljudet avstängt. Inga konton, ingen reklam, inga länkar ut.

Lgr22, samhällskunskap åk 7–9, SH.7-9.4.4: ”Rättssystemet i Sverige och principer för rättssäkerhet.” – appen tränar ordningen och aktörerna i brottmålsprocessen, det vill säga vad rättssäkerhet betyder i praktiken från anmälan till dom.

## Läroplanen

Från anmälan till dom följer Lgr22 och tränar det här centrala innehållet:

- **Samhällskunskap, åk 7–9 – Rättigheter och rättsskipning:** Rättssystemet i Sverige och principer för rättssäkerhet. Möjliga orsaker till och konsekvenser av olika typer av kriminalitet, till exempel korruption, våldsbrott, sexualbrott och hedersrelaterat våld och förtryck. Kriminalvårdens uppgifter. (SH.7-9.4.4)

## Om Skolappar

Från anmälan till dom är en av apparna på [Skolappar](https://www.skolappar.org) – enkla pedagogiska appar som föräldrar bygger för att göra lärande tillgängligt för alla barn. Apparna följer svensk läroplan (Lgr22), är gratis att använda och är öppen källkod. Från anmälan till dom körs på [Shipholm](https://shipholm.com), som driftar appar på servrar i EU.

## Kör lokalt

Vanlig HTML, CSS och JavaScript utan byggsteg. Servera mappen med valfri webbserver:

```bash
cd public && python3 -m http.server 8080
```

## Bygg en egen app

Koppla din AI-agent (Claude, ChatGPT, Cursor med flera) till `https://www.skolappar.org/mcp`. Agenten får byggguiden, färdiga startmallar, maskoten Kotten och kontrollerna, och den skickar in den färdiga appen för granskning.

Appen kan publiceras var som helst med en publik https-adress. [Shipholm](https://shipholm.com) är gjort för det: agenten publicerar i ett steg, varje push till `main` blir en ny version och appen körs i Europa.

## Licens

Koden är öppen källkod under MIT-licensen – se [LICENSE](LICENSE).
