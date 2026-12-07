# GLR Beroeps2 – Team-Sprintkaart & Bewijs Generator

Interactieve webtool voor projectteams van **Grafisch Lyceum Rotterdam — Creative Software Developer (Beroeps2)**. Teams plannen hiermee hun sprint, koppelen elke taak aan een eigen GitHub Issue of Pull Request en genereren een A4-bewijsstuk (PDF) plus een `.json`-sprintbestand voor de volgende planningssessie.

**Live versie:** https://melvinloos.github.io/glr-beroeps2-sprintkaart/

## Werkwijze voor projectteams (Donderdag-Wissel & Kickoff)

1. **Openen** – Open de live versie via de link in Microsoft Teams Assignments.
2. **Laden** – Laad het `.json`-bestand van de vorige sprint uit het besloten MS Teams-groepskanaal van je team (bij de kickoff begin je leeg).
3. **Invullen** – Vul per teamlid de taak in en koppel die aan een uniek GitHub Issue of Pull Request op naam. Geef afwezige teamleden een zelfstandige, losgekoppelde taak.
4. **Downloaden** – Download het bijgewerkte `.json`-bestand en de A4 PDF en upload beide in het MS Teams-groepskanaal en/of de opdracht.

## AVG & Privacy-richtlijn

- **Geen server-opslag.** De tool is één statische HTML-pagina die volledig in je eigen browser draait. Ingevulde gegevens worden niet naar een server verstuurd of daar opgeslagen; er is geen database, account of tracking. Alleen de lettertypen worden extern geladen (Google Fonts).
- **Sprintbestanden bevatten persoonsgegevens.** Een gedownload `.json`-bestand en de PDF bevatten namen en studentnummers. Bewaar ze daarom uitsluitend in het besloten Microsoft Teams-groepskanaal van je team, waar alleen teamleden en docenten toegang hebben.
- **Nooit in een public GitHub-repository.** Alles in een public repository is voor iedereen op internet zichtbaar en blijft via de Git-historie vindbaar, ook na verwijderen. Zet sprintbestanden en PDF's dus nooit in een project- of portfolio-repository.
- **Vangnet in deze repository.** `.gitignore` sluit `sprint-*.json`, `Beroeps2_*.json` en `*.pdf` uit, en de deployment-workflow weigert te publiceren zodra zulke bestanden toch in de repository staan.

## Beheer & Lokaal aanpassen (voor docenten)

Alle code staat in `index.html`; er zijn geen dependencies of build-stappen.

1. **Lokaal testen** – Open `index.html` direct in de browser, of start een lokale server:

   ```bash
   python3 -m http.server 8000
   # open http://localhost:8000
   ```

2. **Syntax controleren (optioneel)** – Dezelfde JavaScript-check die de pipeline uitvoert:

   ```bash
   node -e 'const s=require("fs").readFileSync("index.html","utf8");const m=[...s.matchAll(/<script\b([^>]*)>([\s\S]*?)<\/script>/gi)].filter(x=>!/\bsrc=/.test(x[1]));require("fs").writeFileSync("/tmp/inline.js",m.map(x=>x[2]).join("\n;\n"))' && node --check /tmp/inline.js
   ```

3. **Publiceren** – Commit en push naar `main`. De workflow `.github/workflows/deploy-pages.yml` voert automatisch de *Quality & AVG Gate* uit (geen sprintdata/PDF's, geldige JavaScript) en deployt daarna alleen `index.html` naar GitHub Pages. Volg de voortgang in het tabblad **Actions**; een mislukte gate betekent dat de vorige live versie blijft staan.
