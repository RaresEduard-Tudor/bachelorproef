# Bachelorproef: MCP-assistent bij Flowkify

Bachelorproef Toegepaste Informatica (HOGENT, 2026-2027) van Rares-Eduard Tudor.

**Onderzoeksvraag:** In welke mate beïnvloedt een MCP-gebaseerde AI-assistent de snelheid, nauwkeurigheid en kosten van terugkerende taken rond tijdsregistratie, planning en projectmanagement in Dataverse, in vergelijking met manuele uitvoering?

De casus is Sara, de eigen MCP-server van Flowkify bovenop Dataverse. Het onderzoek meet zestien terugkerende taken eerst zonder assistent (nulmeting) en daarna met de assistent, en vergelijkt doorlooptijd, nauwkeurigheid en kost per correcte taak.

Promotor: Johan Decorte (HOGENT). Co-promotor: Maarten van Dun (Flowkify).

## Mappen

| Map | Inhoud |
|---|---|
| `latex/voorstel/` | Onderzoeksvoorstel (LaTeX, HOGENT-sjabloon) en `voorstel.bib` |
| `latex/bachproef/` | De bachelorproef zelf (nog het sjabloon) |
| `latex/poster/` | Poster voor de verdediging (nog het sjabloon) |
| `bronnen/bronnen.md` | Logboek van alle bronnen: wat gelezen is, CRAAP-oordeel en waar de bron gebruikt wordt |
| `documentatie/` | Richtlijnen, tijdslijn, checklists en de takenlijst van Flowkify |

## Voorstel bouwen

Vereist Docker. Vanuit `latex/`:

```bat
make_voorstel.bat
```

of in Git Bash:

```bash
docker build -t bpimg -f docker/Dockerfile .
MSYS_NO_PATHCONV=1 docker run --rm -v "$(pwd -W):/bp" bpimg sh /bp/docker/render_thesis.sh voorstel
```

De PDF komt in `latex/output/TudorRaresEduard-BPvoorstel.pdf`. Controle: het `.log`-bestand bevat geen `undefined` en geen `Overfull`. Het Dockerfile gebruikt `debian:trixie`, omdat de repositories van `bullseye` niet meer bereikbaar zijn.

Bij elke push naar `main` die iets in `latex/` wijzigt, bouwt GitHub Actions het voorstel opnieuw (`.github/workflows/voorstel-pdf.yml`). De nieuwste PDF staat onder **Releases** rechts op de repopagina, bij "Voorstel (laatste versie)". Een build met de hand starten kan onder het tabblad Actions met "Run workflow".

## Tijdslijn

| Datum | Deliverable |
|---|---|
| 11/12/2026 | Schriftelijk voorstel op Orion |
| 22/01/2027 | Finaal voorstel en intentieverklaring co-promotor |
| 01/03/2027 | Draft: inleiding, literatuurstudie, methodologie, referentielijst |
| 03/05/2027 | Finale draft |
| 28/05/2027 | Indienen: bachelorproef, PDF en extra-info/AI-formulier |

`documentatie/` bevat interne documenten van Flowkify en lesmateriaal van HOGENT. Deze repo blijft privé.
