# Projectstructuur	
Voor dit project hebben we SvelteKit gebruikt, omdat:

- het een moderne en snelle framework is
- het ingebouwde routing en server endpoints heeft
- je API requests veilig server-side kunt uitvoeren
- component-based werken ideaal is voor datavisualisatie

## Svelte Setup en structuur
Aan de hand van de sveltekit documentatie heb ik mijn project opgezet, waarna ik mijn repo had gekoppeld aan GitHub en de uiteindelijke structuur er zo uit kwam te zien:

<img width="536" height="315" alt="Screenshot 2025-11-26 at 04 51 47" src="https://github.com/user-attachments/assets/e7345a7a-e527-47d9-9f87-b0bb43e67d14" />

## Componentenarchitectuur
Mijn dashboard bestaat uit drie grote databronnen:

| API-route  | Waarvoor gebruikt | Visualisatie |
| ------------- | ------------- | ------------- |
| /api/statistieken | otaal voertuigen, totaal elektrisch, percentage  | Statistieken |
| /api/brandstofverdeling | Brandstofsoorten en aantallen | Donutchart  |
| /api/verkoop_per_jaar | Voertuigen per jaar (2020+) per brandstof | Linechart  |

### 🔄 Hoe de data-flow werkt
+page.server.js haalt parallel drie API-routes op:

<img width="683" height="176" alt="Screenshot 2025-11-26 at 02 27 51" src="https://github.com/user-attachments/assets/c9055487-de9e-46ca-8592-beb100233d91" />

Die data wordt teruggegeven aan +page.svelte:

<img width="511" height="154" alt="Screenshot 2025-11-26 at 05 02 28" src="https://github.com/user-attachments/assets/00304b88-fb6d-48ce-87fb-459c53f5d956" />

In +page.svelte geef ik de data door aan componenten:

<img width="449" height="26" alt="Screenshot 2025-11-26 at 05 03 38" src="https://github.com/user-attachments/assets/68541f59-433c-4271-84bb-6bed7a0dc9f8" />

Ieder component gebruikt D3 om de grafiek te renderen.

## ⚠️ Welke problemen kwam ik tegen en hoe heb ik die opgelost?
Ik heb best wel een aantal API en renderproblemen gehad. Dit zijn er een aantal die ik moest oplossen:

### ❌ 1. RDW API accepteert geen substr()
Eeste foutmelding: `no-such-function: substr()`

Ik probeerde: `$select=substr(datum_eerste_toelating,1,4)`

RDW gebruikt Sócrata, en substr() bestaat daar niet.

**✔️ Oplossing**
Gebruik: `date_extract_y(datum_eerste_toelating_dt)`

Dit werkt perfect.

### ❌ 2. Data was te groot (50.000+ records limiet)
De RDW geeft maximaal 50k rijen per request.

Mijn eerste query haalde het hele wagenpark op, waardoor alles crasht.

**✔️ Oplossing**

Ik heb een pagination helper geschreven:

<img width="899" height="501" alt="Screenshot 2025-11-26 at 05 11 06" src="https://github.com/user-attachments/assets/da93e982-3448-4b1d-83dc-c9687cb14246" />

Hiermee haal ik data op in stukken, wat essentieel was voor /api/verkoop_per_jaar.

### ❌ 4. Performantieproblemen bij veel voertuigdata
De RDW dataset is gigantisch. Voor tellingen per jaar was dit te traag.

**✔️ Oplossing**

Gebruik een Set() voor elektrische kentekens:

<img width="678" height="26" alt="Screenshot 2025-11-26 at 05 15 39" src="https://github.com/user-attachments/assets/e4698abf-73cf-46c8-a474-b652e133043f" />

<img width="712" height="151" alt="Screenshot 2025-11-26 at 05 15 57" src="https://github.com/user-attachments/assets/4a086f6b-99cb-4798-bbf4-9587e31d6c78" />

Een Set lookup is O(1) in plaats van een array .find() (O(n)).

Dit maakte mijn verwerking sneller!

## 🧠 Wat heb ik geleerd in dit deel?

- Werken met SvelteKit endpoints is heel handig
- D3 moet je altijd na de DOM update laten renderen
- RDW Sócrata SQL is anders dan normale SQL
- Server-side caching maakt een enorm verschil
- Grote datasets moet je slim verwerken (Sets, batching, pagination)



