# RDW endpoints	

In dit project werk ik met twee verschillende RDW datasets, beide via de officiële “Open Data RDW” API (Socrata / SODA API):

**1. Gekentekende voertuigen (m9d7-ebf2)**

Link: https://opendata.rdw.nl/resource/m9d7-ebf2.json

Deze dataset bevat onder andere:

- kentekens
- voertuigsoort
- datum eerste toelating
- merk
- inrichting
- massa's en afmetingen
- ect.

Deze gebruik ik voor:

- totaal aantal voertuigen (statistieken)
- voertuigen per jaar (linechart)

**2. Brandstofgegevens (8ys7-d773)

Link: https://opendata.rdw.nl/resource/8ys7-d773.json

Deze dataset bevat onder andere:

- kentekens
- brandstof omschrijving
- vermogen
- CO2 uitstoot
- WLTP informatie
- ect.

Deze gebruik ik voor:

- bepalen welke kentekens elektrisch zijn
- brandstofverdeling (donutchart)
- koppeling tussen datasets m.b.v. kenteken
- voertuigen per jaar (linechart)

# Ruwe data

De ruwe data uit de twee datasets ziet er als volgt uit:

**Gekentekende voertuigen**

<img width="1199" height="889" alt="Screenshot 2025-11-26 at 02 59 10" src="https://github.com/user-attachments/assets/4ab95c0f-a021-4492-bf8b-56eed73008c6" />

**Brandstofgegevens**

<img width="1200" height="891" alt="Screenshot 2025-11-26 at 02 59 46" src="https://github.com/user-attachments/assets/ecdcf409-0983-4331-aa0c-35ee392e0ddd" />

De ruwe data heeft een aantal problemen:

- Bevat véél velden die ik niet nodig heb
- voertuigsoorten die ik wil uitsluiten (aanhangwagens, opleggers, ect.)
- brandstoffen die te klein zijn (Alcohol, CNG, Waterstof. Er zijn hier te weinig van voor een eigen categorie)


# Data opschonen
Hieronder staat hoe ik map, filter en reduce precies toepas in mijn eigen API-routes.

## Data filtering

Omdat de RDW miljoenen rijen bevat, haal ik alleen op wat ik nodig heb. Dat doe ik op de volgende manier:

<img width="1381" height="78" alt="Screenshot 2025-11-26 at 03 22 15" src="https://github.com/user-attachments/assets/fade343d-7369-4a3e-b306-5221a6b3f326" />

Hiermee haal ik alleen voertuigen op die een een datum_eerste_toelating hebben die later is dan een bepaald jaar.

in `/api/verkoop_per_jaar` filter ik eerst voertuigen op soort:

<img width="856" height="73" alt="Screenshot 2025-11-26 at 03 24 37" src="https://github.com/user-attachments/assets/81addb66-2ca9-4f33-8c59-77a53a2480c0" />

Zo verwijder ik voertuigen die niet relevant zijn voor mijn visualisaties. 

## Opschonen
Ik haal elektrische kentekens op en zet deze in een set:

<img width="697" height="103" alt="Screenshot 2025-11-26 at 03 59 35" src="https://github.com/user-attachments/assets/7591666d-9851-4aa7-b7ce-2b50834d5d56" />

Waarom? Omdat dit sneller is dan een array bij miljoenen kentekens.

Voor mijn linechart heb ik jaren nodig. In plaats van map/filter op elk item te doen, gebruik ik een accumulator-object waarin elk jaar wordt opgebouwd:

<img width="613" height="416" alt="Screenshot 2025-11-26 at 04 02 35" src="https://github.com/user-attachments/assets/9f6725f2-761e-4155-a33a-d2c64fb02f66" />

Dit is veel efficiënter dan eerste filteren, dan mappen en dan reduceren. Hier gebeurt alles in één loop.

## Data transformeren naar visualisatie-ready formaat

Uit het telling object:

`{
  "2020": { Benzine: 123456, Elektrisch: 3456 },
  "2021": { Benzine: 120000, Elektrisch: 7000 }
}`

maak ik: 

`[
  { jaar: 2020, Benzine: 123456, Elektrisch: 3456 },
  { jaar: 2021, Benzine: 120000, Elektrisch: 7000 }
]`

Zodat D3.js er direct mee kan werken.

<img width="325" height="170" alt="Screenshot 2025-11-26 at 04 06 07" src="https://github.com/user-attachments/assets/042049fd-f0b4-4d25-9ca4-6ec7727d2f27" />

# Technische keuze (inclusief limitaties)

Mijn uiteindelijke technische keuze was: client-verzoeken niet rechtstreeks naar de RDW laten gaan, maar via eigen API-routes mét caching en parallelle data-fetching.

Deze keuze heeft grote invloed gehad op de prestaties, de betrouwbaarheid én de schaalbaarheid van mijn visualisatie.


## 🎯 Eigen API-routes met caching gebruiken i.p.v. directe RDW calls

Tijdens de het maken van mijn applicatie liep ik tegen meerdere problemen aan bij het rechtstreeks ophalen van RDW-data.

**❌ Probleem 1 — RDW API is traag bij grote datasets**

De RDW geeft maximaal 50.000 rijen per request, waardoor grotere queries meerdere pagina’s nodig hebben.
Dit zorgde voor:

- lange wachttijden
- inconsistentie tussen pagina’s
- belasting van de RDW API zelf

**❌ Probleem 2 — RDW ondersteunt geen substr() en andere functies**

Tijdens het ophalen van jaarcijfers liep ik tegen beperkingen van de RDW’s SOQL aan, waardoor queries mislukten. Hierdoor moest ik alternatieve 'extractiemethoden' (zoals `date_extract_y()`) toepassen — dit maakte mijn queries gevoeliger voor fouten.

**❌ Probleem 3 — Iedere gebruiker triggert nieuwe requests**

Zonder caching kreeg elke bezoeker:

- opnieuw een volledige paginated fetch
- soms data-inconsistenties
- soms rate-limits van RDW

Voor een datavisualisatie die meerdere grafieken tegelijk voedt, is dit niet optimaal.

## 🔍 Onderzoek: wanneer cache je, wanneer niet?
Ik heb verschillende methoden onderzocht:

| Methode                           | Voordelen                               | Nadelen |
| --------------------------------- | --------------------------------------- | -------------|
| Geen cache                        | Altijd live data                        | Traag, veel requests, soms rate-limited |
| Client-side cache (LocalStorage)  | Snel, eenvoudig                         | Niet gedeeld tussen gebruikers, vervuilt als structuur wijzigt |
| Server-side caching met TTL       | Snelle responses, minder RDW belasting  | Vereist eigen API-laag                  |
| Database caching                  | Zeer schaalbaar                         | Overkill voor dit project               |

Gezien het type project, de hoeveelheid data en de RDW-beperkingen, kwam ik tot de conclusie dat de server-side caching met TTL (Time To Live) de beste keuze was.

## 🚀 Mijn gekozen oplossing
Ik heb in SvelteKit een eigen API-infrastructuur gebouwd. Deze bestaat uit:

1️⃣ API-routes die parallel fetches uitvoeren:

<img width="683" height="176" alt="Screenshot 2025-11-26 at 02 27 51" src="https://github.com/user-attachments/assets/c9055487-de9e-46ca-8592-beb100233d91" />

Dit versnelt de load-tijd omdat alle data tegelijk wordt opgehaald. (De load tijd is nog steeds erg lang, maar al een stuk verbeterd).

2️⃣ Eigen API endpoints die:
- RDW-paginering afhandelt
- RDW-beperkingen omzeilt
- Data opschoont en structureert
- Elektrische en benzine voertuigen combineert
- Alleen nuttige data teruggeeft

Het endpoint gebruikt een zelfgeschreven paginated fetcher:

<img width="919" height="475" alt="Screenshot 2025-11-26 at 02 31 52" src="https://github.com/user-attachments/assets/f86e6c69-0ab6-4761-9503-e046f7ca28fe" />

3️⃣ Cachinglaag per datacategorie met TTL van 1 uur

<img width="833" height="51" alt="Screenshot 2025-11-26 at 02 38 11" src="https://github.com/user-attachments/assets/1e72af34-630e-4c9f-b096-530bd58b156a" />

<img width="831" height="145" alt="Screenshot 2025-11-26 at 02 38 48" src="https://github.com/user-attachments/assets/6e39df55-b62d-4136-8828-ce6286efd4a4" />

Dit maakt mijn applicatie

- sneller
- stabieler
- toekomstbestendig (makkelijk uitbreidbaar)

## Waarom is dit een vakkundige keuze?

Deze oplossing toont meerdere vormen van onderzoek en vakmanschap:

**✔ Begrip van datavolume en API-limieten**

RDW datasets zijn extreem groot, zonder smart fetching blijft je visualisatie hangen.

**✔ Onderzoek naar SOQL-beperkingen**

substr() werkt niet; door documentatie te lezen vond ik date_extract_y(), wat mijn queries wél correct maakte.

**✔ Bewuste keuze om architectuur te verbeteren**

In plaats van “poetsen aan symptoomproblemen” bouwde ik een betere infrastructuur.

**✔ Schrijven van onderhoudbare, herbruikbare code**

De paginated fetcher en cachinglaag zijn generiek en eenvoudig uitbreidbaar.

## Resultaat

Deze technische keuze heeft ervoor gezorgd dat:

- mijn data altijd consistent beschikbaar is
- de visualisaties zonder haperingen renderen
- de applicatie schaalbaar is
- de codebase overzichtelijk is
- de gebruikerservaring sterk is verbeterd

Het was dus niet alleen een technische verbetering, maar een strategische keuze die bijdraagt aan het succesvolle functioneren van de gehele datavisualisatie.