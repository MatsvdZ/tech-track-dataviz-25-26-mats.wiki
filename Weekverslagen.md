## Week 1

In de eerste week van dit project begonnen we met een kickoff, waar ik helaas niet bij kon zijn. Ik heb later wel de uitleg gekregen over wat we tijdens dit project gaan doen, wat de opdracht is, hoe dit beoordeeld wordt ect. In de eerste werkgroep (waar ik dus helaas niet bij was) gingen studenten aan de slag met wat opdrachten over datasets opschonen en objecten. Ook werd er een repo aangemaakt op GitHub en kon je al je project klaarzetten. Dit heb ik allemaal wel gedaan voordat ik naar de tweede les kwam, zodat ik niet meteen al achterliep. 

In de tweede werkgroep (Waar ik dus wel bij was) gingen we echt aan de slag met programmeren, met nadruk op functioneel programmeren. Dit is nodig om data op een goede manier te kunnen opschonen en te formateren in een structuur waar je daadwerkelijk wat mee kan voor je visualisatie. Deze les hebben we ook geoefend met higher order functions zoals map, filter en reduce. Dit heb ik in eerste instantie zelf geprobeerd, maar ik kwam er niet zo goed uit, maar gelukkig gingen we na het oefenen de opdracht samen bespreken met de docenten, waardoor ik het een stuk beter begreep.
<img width="873" height="560" alt="Screenshot 2025-10-28 at 16 02 36" src="https://github.com/user-attachments/assets/628a1dd6-2729-4b22-8439-43eee3a9dbac" />
In de screenshot zie je hoe het er ongeveer uitzag nadat we het met elkaar hadden besproken.

In de derde les van de week kregen we een workshop over API's en geneste object structuur. Tijdens deze workshop werd besproken hoe data formaten en een API werkt volgens het REST model. Ik had voor dit project, project tech gehad, waardoor ik al een beetje snapte wat er allemaal uitgelegd werd.

In de laatste les van deze week gingen we aan de slag met een oefening voor het ophalen van data door de fetch API te gebruiken. We werden door de docenten begeleid hoe je dit doet met Promises en Async Await.

<img width="756" height="347" alt="Screenshot 2025-10-28 at 16 07 06" src="https://github.com/user-attachments/assets/610cbff7-56a4-433d-a7a8-989f52e280d3" />
<img width="1274" height="931" alt="Screenshot 2025-10-28 at 16 08 00" src="https://github.com/user-attachments/assets/abdbe5c9-84f5-42c7-a842-b58f2458bb19" />

Dit is hoe dat er bij mij uit kwam te zien, met de API van de RDW.

Hierna gingen we al aan de slag met onderzoek doen naar de dataset die we willen visualiseren, dit was een opdracht voor in de vakantie.

## Week 2

Tijdens de vakantie had ik een paar API's gevonden die mij interessant leken. Dat waren de RDW API, Open Brewery API en de Disney API. Na het kijken naar de documentatie en de mogelijkheden van de API's was ik eigenlijk tot de conclusie gekomen om de RDW API te gaan gebruiken. Ik zag dat je veel info over auto's en andere voertuigen op kon zoeken, waardoor ik tot het idee kwam om te kijken hoe de elektrische auto door de jaren heen is gegroeid ten opzichte van de verbrandingsmotor. Dit is natuurlijk steeds een relevanter thema, waardoor het mij interessant leek deze naast elkaar te leggen. Een andere reden dat ik de RDW API wil gebruiken, is omdat de RDW database elke dag wordt bijgewerkt, waardoor deze altijd up to date is. Dit heb ik dus tijdens de eerste les laten zien aan Laura, en zij vertelde mij dat het een heel interessant onderwerp is, en ook iets is wat zeker haalbaar zou moeten zijn. Verder heb ik tijdens deze eerste les even mijn wiki bijgewerkt en nog verder onderzoek gedaan naar de mogelijkheden om de API aan te spreken.

In de tweede les van deze week werkten we thuis. We kregen de opdracht om onze data binnen te halen via fetch en te oefenen met map/filter/reduce om de data op te schonen. Tijdens mijn onderzoek zag ik op de RDW-site dat jQuery werd gebruikt in veel voorbeeldcodes. Ik testte dit, maar merkte al snel dat dit voor mijn project niet de beste keuze was, omdat:

- jQuery niet past bij moderne frameworks zoals Svelte
- de RDW-documentatie verouderde voorbeelden gebruikt

<img width="1012" height="492" alt="Screenshot 2025-10-28 at 16 22 41" src="https://github.com/user-attachments/assets/a984c7b5-7c59-4bf8-af2d-5f7ddeef95b4" />

Ik downloade JQuery via de site, en maakte op de RDW een developer account aan, waarmee ik een app token kon maken om zo gebruik te maken van SODA3, wat ervoor zorgt dat werken met data sneller, makkelijker en betrouwbaarder maakt.

<img width="817" height="386" alt="Screenshot 2025-10-28 at 16 25 10" src="https://github.com/user-attachments/assets/8fba4fd4-8ea5-4451-8fd3-9f77ad9b6fea" />

Ook wou ik gebruik maak van de app token, en dit heb ik ook getest. Maar hier ben ik later vanaf gestapt, omdat ik besefte dat ik dit eigenlijk niet nodig had voor mijn gebruik.


## Week 3

Op de maandag begonnen we met feedback krijgen en geven aan elkaar. Ik zat samen met James en met Rafi en kreeg de volgende feedback:

- Als je niet zo zeer in gaat op de look van de grafieken, focus je dan vooral op de data die erachter zit.
- Probeer het verhaal dat je wilt vertellen echt duidelijk te maken, niet alleen visueel, maar ook textueel.

In de volgende lessen oefenden we met joins en scales in D3 via CodePen. Deze oefeningen waren heel waardevol omdat D3 veel complexer is dan je in eerste instantie denkt. Vooral het begrijpen van scales gaf me uiteindelijk veel rust, omdat alles in D3 daar om draait.

Op dinsdag hebben we geoefend met in Codepen met joins.
<img width="1728" height="935" alt="Screenshot 2025-11-05 at 12 15 51" src="https://github.com/user-attachments/assets/f897c5cb-afa9-47c2-865b-97bea01d9f35" />

Op woensdag gingen we wederom in Codepen aan de slag, maar dit keer met scales.
<img width="910" height="496" alt="Screenshot 2025-11-10 at 14 00 41" src="https://github.com/user-attachments/assets/a71368c6-474d-4d4b-8628-40305d2173c1" />

## Week 4
n deze week nam ik definitief afscheid van jQuery en besloot ik met pure fetch te werken. Ook begon ik mijn code op te splitsen in verschillende API-routes in /api/…, zodat ik nette server-side endpoints kon maken. Dit maakte mijn project ineens een stuk professioneler en schaalbaarder.

<img width="206" height="198" alt="Screenshot 2025-11-26 at 05 51 54" src="https://github.com/user-attachments/assets/4b1b8598-4194-4172-be0d-33248b155482" />

Ook heb ik deze week mijn Figma bestand gemaakt, waarin ik een redelijk idee heb gemaakt van hoe ik mijn site wil hebben. Dit ontwerp kan je terugvinden op de pagina [visualisatie & ontwerp](https://github.com/MatsvdZ/tech-track-dataviz-25-26-mats/wiki/Visualisatie%E2%80%90ontwerp)

## Week 5
Op de maandag hebben we user tests gedaan met elkaar, om zo elkaars ontwerp te testen, en om te kijken waar dit verbeterd kon worden. Ik heb mijn Figma design getest met Mohamed Ziani, die mij zeer goede feedback heeft gegeven zoals je kunt zien in het user test formulier hieronder. Het belangrijkste punt wat ik hier uit haalde was dat ik wat uitgebreider mijn verhaal moet vertellen en eventueel wat meer context, omdat deze wel handig is om de data te begrijpen. Daarom heb ik het volgende stukje tekst geschreven, die mijn visualisaties zouden moeten ondersteunen:

<img width="833" height="325" alt="Screenshot 2025-11-26 at 05 54 57" src="https://github.com/user-attachments/assets/a4417c35-319a-494e-8f3a-d5c56703c2fb" />

Dit zijn de feedback formulieren die ik heb gemaakt met Mohamed:

![IMG_1713](https://github.com/user-attachments/assets/ab3f937e-1f1b-4521-9186-0bbf27e03436)
![IMG_1714](https://github.com/user-attachments/assets/f600ecde-e865-4353-853a-fd46be8d0285)

Op dinsdag ben ik aan de slag gegaan met het coderen van mijn gemaakte design. Dit heb ik gedaan op de manier zoals ik die heb geleerd tijdens front-end development, waar we de opdracht hadden een website helemaal na te coderen. Ik heb mijn CSS opgedeeld per section waardoor alles wat je zoekt makkelijk te vinden is in de code. Ik heb ook meteen een globaal.css aangemaakt, zodat ik al mijn styling mooi op één plek heb.

<img width="1727" height="1052" alt="Screenshot 2025-11-24 at 00 08 03" src="https://github.com/user-attachments/assets/fc04e88a-63b6-4daa-80df-fe1b6b49dc70" />

Hieronder staan twee screenshots die de algemene look & feel van de website weergeven.

<img width="1728" height="960" alt="Screenshot 2025-11-19 at 14 20 36" src="https://github.com/user-attachments/assets/cb14f741-5718-416b-976f-bc883611fa04" />
<img width="1728" height="963" alt="Screenshot 2025-11-19 at 14 20 58" src="https://github.com/user-attachments/assets/9ca037a5-1aee-49e9-b112-179a0160f730" />

Op de woensdag hebben we een codereview gedaan, waarbij we feedback kregen op onze code en ook feedback moesten geven. Ik heb dit gedaan samen met Vera.

![IMG_1715](https://github.com/user-attachments/assets/1a2f56f9-84c3-4d23-aaf5-c69072c4658a)
![IMG_1716](https://github.com/user-attachments/assets/a64d7fad-75fe-4834-9259-2c1df6ceeac3)

Op basis van de feedback die ik hierop heb gekregen, ben ik van plan mijn mappen en files op te schonen, zodat de ongebruikte bestanden weg zijn, en er duidelijk te vinden is waar je naar opzoek bent. Ook ben ik van plan mijn lange functies nog op te splitsen, zodat dit niet een hele lange rits wordt, maar dit ga ik aan het einde proberen, wanneer alles werkt.

Dit is hoe het eruit is te komen zien na het opschonen: 

<img width="202" height="647" alt="Screenshot 2025-11-26 at 05 58 08" src="https://github.com/user-attachments/assets/d78f1601-4f7b-4ec1-8a9a-03209fcfda44" />

Op de donderdag heb ik gewerkt aan mijn donutchart, waarin je kunt zien wat de verdeling van de brandstoffen is in Nederland. Ik heb een mooie animatie wanneer deze voor het eerst in beeld komt, en je kan filteren door op de legenda te klikken.

<img width="480" height="398" alt="Screenshot 2025-11-21 at 13 45 40" src="https://github.com/user-attachments/assets/768c3781-ba6a-4a4d-a43e-979296a3d593" />

Ik wil wel nog wat aanpassingen maken aan het design, en mogelijk labels ect toevoegen, maar dat komt als ik de puntjes op de i ga zetten.

op de vrijdag hebben we gekeken naar hoe we onze site konden builden en deployen. Dit kon via meerdere tools, maar ik ben uiteindelijk gegaan voor Vercel. Dit was voor mij de makkelijkste manier om mijn website online te zetten, dit gebeurde dan ook vrij soepel.
 
<img width="1728" height="902" alt="Screenshot 2025-11-24 at 00 06 03" src="https://github.com/user-attachments/assets/011aded4-5745-4bf0-ae73-153dcf530b8a" />

Ook heb ik mijn charts nog bijgewerkt in D3 om ze bijpassend aan de look en feel te krijgen die ik wil, en deze zijn er als volgt uit gekomen:

<img width="382" height="339" alt="Screenshot 2025-11-26 at 05 59 06" src="https://github.com/user-attachments/assets/8246aa40-5cfa-462e-a090-6fd0eded7885" />

<img width="840" height="383" alt="Screenshot 2025-11-26 at 05 59 36" src="https://github.com/user-attachments/assets/b8640112-ab35-402e-be7e-3285e6e252ad" />

## Week 6
In de laatste paar dagen van dit project ben ik hard bezig geweest met de wiki. Ik heb netjes een structuur gemaakt die duidelijk is en waar het meeste en de belangrijkste dingen die ik tegen ben gekomen in terug te vinden zijn. Ook heb ik nog een reflectie geschreven waarin ik terugkijk op deze laatste paar weken. Deze kan je [hier](https://github.com/MatsvdZ/tech-track-dataviz-25-26-mats/wiki/Reflectie) vinden.