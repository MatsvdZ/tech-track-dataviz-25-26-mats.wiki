# 🎨 Visualisatie Ontwerp
Voor dit project heb ik een visualisatie ontworpen die niet alleen data toont, maar ook een verhaal vertelt over de elektrische auto's ten opzichte van fossiele brandstof auto's in Nederland. Dit betekent ook dat ik keuzes heb gemaakt op het gebied van typografie, layout, componentstructuur, kleurgebruik en grafiektypes die dit narratief zo goed mogelijk ondersteunen.

## Ontwerpkeuzes: waarom deze visualisatie zo werkt
Bij het ontwerpen van mijn dashboard heb ik steeds de volgende ontwerpcriteria gebruikt:

**✔ Storytelling first**

De visualisatie moet een logisch verhaal vertellen:

- Hoeveel voertuigen zijn er in totaal?
- Hoeveel daarvan zijn elektrisch?
- Hoe ziet de brandstofmix eruit?
- Hoe ontwikkelt die mix zich door de jaren heen?

Daarom staat de titel prominent bovenaan, gevolgd door de belangrijkste kerncijfers, en daarna steeds meer detail.

**✔ Duidelijke hiërarchie**

Van globaal naar specifiek:

- eerst totalen
- dan verdeling
- dan tijdlijn

**✔ Minimalistische layout**

Geen onnodige visuele elementen — alleen wat het verhaal ondersteunt.
Duidelijke whitespace, grid structuur, rustige kleuraccenten.

**✔ Toegankelijkheid**

De grafieken moeten ook zonder kennis van datavisualisatie te begrijpen zijn, dus:

- vaste kleuren
- legenda in tekst én visueel
- duidelijke labels
- niet te veel tegelijk op het scherm

## Figma ontwerp
**Foto's zijn niet helemaal juist qua proportie**

<img width="1728" height="1045" alt="Screenshot 2025-11-26 at 04 41 51" src="https://github.com/user-attachments/assets/7f201445-fdd1-49f9-8ebd-34895a532675" />

<img width="1728" height="883" alt="Screenshot 2025-11-26 at 04 42 06" src="https://github.com/user-attachments/assets/18eec618-f794-47a1-a294-9ed518c63cc1" />

<img width="1728" height="1015" alt="Screenshot 2025-11-26 at 04 42 47" src="https://github.com/user-attachments/assets/c17aa1e8-9b21-4be2-b373-3957d24e5cea" />

<img width="1728" height="972" alt="Screenshot 2025-11-26 at 04 43 04" src="https://github.com/user-attachments/assets/6a9d23d6-ef5e-4390-85db-e471f3688a84" />

<img width="1728" height="976" alt="Screenshot 2025-11-26 at 04 43 13" src="https://github.com/user-attachments/assets/09c5bcb2-8009-4414-b6e0-deb83d8803cb" />

Mijn Figma ontwerp vormde de basis voor de uiteindelijke layout.
Daarin heb ik o.a. uitgewerkt:

- Grid-based layout met 2 kolommen (tekst links, grafiek rechts)
- Kleurenschema
- Grote, duidelijke statistiek-kaarten bovenaan
- Een storytelling flow van boven naar beneden

## Typografie, layout en styling
**✔ Typografie**

Ik koos voor een eenvoudig, sans-serif lettertype om de data centraal te houden:

- H1: groot, bold — voor storytelling-titel
- H2: duidelijk maar minder dominant
- Bodytekst: rustig en leesbaar
- Animaties bij het laden

**✔ Layout**

De layout werkt met een consistent grid van twee kolommen:

- links: uitleg, context, storytelling
- rechts: visualisatie (grafiek)

Dit zorgt voor balans en maakt het geheel logisch en overzichtelijk.

**✔ Styling**

Ik heb kleuren bewust gekozen:

- Paars = moderne, futuristische associatie
- grijs/Wit/lichte paarstinten = fijn en mooi contrast tegen het paars
- Color accents alleen wanneer functioneel

## 📊 4. Grafiekkeuzes en waarom

Ik heb verschillende grafiekvormen gekozen die elk passen bij het type data dat ik laat zien:

**🍩 Donutchart (brandstofmix)**

Gebruikt voor de verdeling van brandstoffen.

Waarom?

Perfect voor onderdelen van een geheel
- Makkelijk leesbaar
- Helpt de gebruiker direct te zien welk aandeel elektrisch is
- Donutvorm laat ruimte in het midden en voelt moderner dan een pie chart

Ik heb ervoor gekozen om kleine brandstofcategorieën samen te voegen tot “Overig” om extreem kleine 'slices' te voorkomen.

**📈 Linechart (voertuigen per jaar)**

Waarom een tijdreeks-grafiek?

- Een linechart laat trends en ontwikkeling over tijd perfect zien, dus ook de ontwikkeling van de elektrische auto
- Makkelijk vergelijken t.o.v. een andere waarde, zoals benzine!
- Gaat om het algemene idee, niet de exacte cijfers

Screenshot van wat D3 code van de linechart:

<img width="406" height="890" alt="Screenshot 2025-11-26 at 04 45 30" src="https://github.com/user-attachments/assets/2dbe5bf2-788e-47ed-be38-d82895f5d02b" />

**📊 Statistiek-kaarten (totaal, elektrisch percentage)**

Waarom?

- De belangrijkste cijfers moeten meteen zichtbaar zijn
- Kaarten vormen een soort visuele “bovenkop” van het dashboard
- Laat het verhaal krachtig starten: Hoe staat het er nu voor, en met grote getallen

De combinatie van context + visualisatie verhoogt de begrijpelijkheid enorm en voorkomt dat de gebruiker verdwaald raakt in een dataset.

Hierdoor ontstaat een dashboard dat niet alleen data toont, maar ook een verhaal vertelt over de elektrificatie van Nederland