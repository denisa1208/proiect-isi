# DefiMap

**DefiMap** este o aplicație web GIS care arată defibrilatoarele (AED) din București și ghidează orice persoană, în mai puțin de un minut, către cel mai apropiat AED disponibil în acel moment.

Proiect realizat de echipa **Buffer Overflow** la disciplina *Ingineria Sistemelor Informatice (ISI)*, UPB – Facultatea de Automatică și Calculatoare.

> **Status:** documentația + setup-ul

## Funcționalități principale

- **Hartă AED:** defibrilatoarele din București, colorate după status și după „deschis acum”, cu filtre (deschis acum, 24/7, acces public).
- **Buton de urgență** (fără cont): localizare, cel mai apropiat AED funcțional și deschis, rută pe jos cu timp estimat, buton „Sună la 112”.
- **Raportări din comunitate:** AED-uri noi și probleme (lipsă, defect, inaccesibil, program greșit), validate de administratori.
- **Roluri:** Vizitator, Utilizator, Responsabil AED, Administrator.
- **Analiza acoperirii:** zona acoperită de fiecare AED, zonele descoperite și acoperirea pe ore (time slider).
- **Element distinctiv:** algoritm greedy de plasare optimă a AED-urilor noi, ponderat cu populația; simularea „Stop cardiac aici”; dashboard pe sectoare.

## Tehnologii

| Domeniu | Tehnologie |
| --- | --- |
| Frontend | React 18 + Vite, React Router |
| GIS | ArcGIS Maps SDK for JavaScript (`@arcgis/core`), ArcGIS Location Platform (basemap, routing) |
| Backend + bază de date | Firebase: Authentication, Cloud Firestore, Hosting |
| Date | OpenStreetMap (Overpass Turbo), rețeaua DSU „Punct de prim ajutor”, WorldPop |
| Alte biblioteci | `opening_hours`, Chart.js (`react-chartjs-2`) |

## Structura repository-ului

```
defimap/
├── docs/
│   └── uml/              # sursele .puml ale diagramelor
├── public/
│   └── data/             # aed_initial.geojson, population_grid.geojson, sectoare.geojson
├── src/
│   ├── components/       # componente React (hartă, formulare, panouri)
│   ├── pages/            # Login, Raportările mele, Panou admin, AED-urile mele, Dashboard
│   ├── services/         # serviciul de date Firebase
│   ├── map/              # straturi, simbolizare, rutare
│   └── analysis/         # zone de acoperire, algoritmul de plasare (Web Worker)
├── firestore.rules       # regulile de securitate pe roluri
├── firebase.json
└── README.md
```

*Structura va fi completată pe măsură ce avansează implementarea.*

## Rulare locală

Cerințe: Node.js 18+, un cont Firebase și un API key ArcGIS Location Platform.

```bash
git clone https://github.com/<organizație>/defimap.git
cd defimap
npm install
cp .env.example .env
npm run dev
```

Variabile din `.env`:

```
VITE_ARCGIS_API_KEY=...
VITE_FIREBASE_API_KEY=...
VITE_FIREBASE_AUTH_DOMAIN=...
VITE_FIREBASE_PROJECT_ID=...
VITE_FIREBASE_APP_ID=...
```

## Deploy

```bash
npm run build
firebase deploy
```

## Echipa

| Nume | Rol |
| --- | --- |
| Denisa-Cristina Ciobanu | Lider de echipă – hartă, date GIS și rutare |
| Dima Oana-Mihaela | Firebase, autentificare, roluri și raportări |
| Prenume Nume | Analiză spațială, algoritm de plasare și dashboard |
