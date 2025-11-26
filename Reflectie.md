# Eindreflectie - Wat ik geleerd heb & mijn groei in de Tech Track
Tijdens de Tech Track heb ik niet alleen geleerd hoe ik een datavisualisatie maak in D3 en in Svle, maar vooral hoe ik technisch kan denken, problemen kan oplossen en een dataset kan omzetten in betekenisvol inzicht. Hieronder beschrijf ik wat goed ging, wat beter kon, en welke inzichten ik meeneem naar volgende projecten.

## ✅ Wat ik geleerd heb

**1. Werken met externe API’s (RDW)**

Ik heb geleerd hoe ik:

- een API aanspreek met fetch
- queries schrijf met de RDW-Socrata taal (SOQL)
- werk met functies zoals date_extract_y()
- pagination oplos met $limit en $offset
- API-performance verbeter via caching met TTL

**2. Data opschonen en transformeren**

Ik leerde om:

- map / filter / reduce toe te passen
- ruwe, onbruikbare data om te zetten in schone datasets
- datasets samen te voegen (bijv. kentekens ↔ brandstofdata)
- edge cases op te lossen (null waarden, ontbrekende jaren)

**3. Interactieve D3-visualisaties maken**

Ik heb geleerd hoe ik:

- scales opbouw (scaleBand, scaleLinear, scaleOrdinal)
- as-labels en transitions toevoeg
- SVG begrijp en manipuleer
- visualisaties component-based maak in Svelte

**4. Werken met Svelte en componenten**

Ik snap nu:

- hoe Svelte reactivity werkt
- hoe server-loaders en API-routes samenwerken
- hoe ik data fetch op server-niveau om CORS en vertraging te vermijden
- hoe componenten netjes in een folderstructuur samenwerken

**5. Storytelling in datavisualisatie**

Ik heb geleerd om:

- een visueel verhaal te ontwerpen
- grafieken te plaatsen in een logische flow
- tekst en visuals elkaar te laten versterken
- keuzes uit te leggen aan de gebruiker

## 😊 Wat goed ging
**✔️ Doorzettingsvermogen bij het debuggen**

Ik heb heel veel RDW-fouten gehad:
no-such-column, no-such-function, verkeerde encoding, NULL waarden…
Maar ik heb alles stap voor stap uitgezocht tot de queries stabiel werkten.

**✔️ Snel leren van Svelte**

Ik had nog niet eerder met Svelte gewerkt, maar ik kon al snel:

- components maken
- load-functies schrijven
- API-routes gebruiken


**✔️ Data-verhaal helder krijgen**

Het idee “elektrificatie in Nederland” is duidelijk, relevant en goed uit te leggen.

**✔️ Gestructureerd werken**

Door componenten + API-routes + caching werd mijn project veel overzichtelijker.

## 🤔 Wat beter kon
**❌ Te lang blijven hangen in één aanpak**

Ik probeerde eerst via client-side fetch alle RDW-data op te halen — maar dat is veel te langzaam.
Pas later besefte ik dat ik:

- server-side fetch
- caching
- gefilterde queries

moest gebruiken.

**❌ Tutorial-stijl code laten staan**

In het begin stond er veel oude code, testgrafieken, console.logs…
Ik had dat eerder moeten opschonen.

**❌ Te laat begonnen met design**

Ik focuste eerst op technische dingen, waardoor mijn visualisaties laat een design kregen.
Volgende keer begin ik eerder in Figma.

**❌ RDW-documentatie sneller en beter doorlezen**

Veel fouten waren te voorkomen geweest als ik eerder had gezien dat:

- substr() niet werkt
- datum_eerste_toelating_dt de juiste datumkolom is
- je max 50.000 records per request krijgt

## 🧠 Eigen Reflectie — Wat neem ik mee?
Tijdens dit project heb ik veel geleerd over het werken met echte, grote datasets en het bouwen van een datavisualisatie van begin tot eind. Vooral het werken met API’s, caching en het opschonen van data was soms uitdagend, maar ik merkte dat mijn begrip van dataflows en debugging daardoor enorm is gegroeid. Ik vond het prettig dat ik steeds beter overzicht kreeg over mijn projectstructuur, en dat ik uiteindelijk complexe problemen zelfstandig kon oplossen, zoals RDW-query-errors en performance-issues.

Wat goed ging, was dat ik steeds doelgericht heb gewerkt en mijn visualisaties stap voor stap heb opgebouwd. Ook vond ik dat ik sterk vooruit ben gegaan in D3 en Svelte, vooral door veel te testen, te experimenteren en fouten te analyseren. Wat beter kon, is dat ik soms te lang bleef hangen in één technische oplossing voordat ik verder keek naar alternatieven. Daarnaast had ik eerder in het project meer aandacht kunnen besteden aan het visualisatie-ontwerp en storytelling, zodat het eindresultaat nog consistenter was.

Al met al ben ik tevreden met mijn proces en het eindresultaat. Ik heb niet alleen nieuwe technische vaardigheden geleerd, maar ook beter inzicht gekregen in hoe je van ruwe data tot een betekenisvolle visualisatie komt. Het project heeft mij zelfverzekerder gemaakt in mijn vermogen om een volledige data-applicatie te bouwen, van API tot design.
