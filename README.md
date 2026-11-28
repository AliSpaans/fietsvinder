# 🚲 Fietsvinder Zuid

Web-app voor iPhone om je (Swap)fiets terug te vinden in de drukke stallingen bij station Amsterdam Zuid.

**Live:** https://alispaans.github.io/fietsvinder/

## Wat doet de app?
- **Fiets geparkeerd**: één tik → foto + GPS-locatie + tijd worden opgeslagen in de app (niet in je fotobibliotheek). Alleen de laatste plek wordt bewaard.
- **Terugvinden**: foto, afstand en een pijl (met kompas) naar je fiets, plus link naar Apple Kaarten.
- **Parkeerteller**: rond station Zuid mag een fiets max. 14 dagen staan; vanaf dag 10 waarschuwt de app.
- **Fiets weg?**: stappen voor een Swapfiets-melding, met kopieerbare tijd + locatie als bewijs.

## Installeren op iPhone
1. Open de live-link in **Safari**.
2. Deel-knop → **Zet op beginscherm**.
3. Open de app altijd via het icoon (dan blijven foto en locatie bewaard).

## Bestanden
| Bestand | Doel |
|---|---|
| `index.html` | De hele app (HTML, CSS en JavaScript) |
| `manifest.webmanifest` | Naam, kleuren en icoon voor het beginscherm |
| `icon.png`, `apple-touch-icon.png` | App-iconen |
| `CHANGELOG.md` | Wat er per versie is veranderd |

## Versiebeheer
- `main` is altijd de versie die live staat.
- Elke wijziging = één commit met een duidelijke beschrijving.
- Elke stabiele versie krijgt een **release/tag** (`v1.0.0`, `v1.1.0`, …) en een regel in `CHANGELOG.md`.
  - `v1.0.1`: kleine fix · `v1.1.0`: nieuwe functie · `v2.0.0`: grote verandering
- **Terugzetten**: bekijk de gewenste versie onder *Releases*, en zet die bestanden terug als nieuwe commit (de geschiedenis blijft dan bewaard).
