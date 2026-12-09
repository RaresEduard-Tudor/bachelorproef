# Bronnenlogboek

## Gebruikt in het onderzoeksidee-formulier (`documentatie/onderzoeksidee-formulier.md`)

- Vraag 1 (probleembeschrijving): LertyosbordinTrangadisaikul2026, IpeirotisZheng2025, BeckerEtAl2025.
- Vraag 2 (nood aan onderzoek): BeckerEtAl2025, IpeirotisZheng2025, BrynjolfssonEtAl2023; peer-reviewed alternatief NoyZhang2023.
- Vraag 6 (probleemdomein): LertyosbordinTrangadisaikul2026, FlechsigEtAl2021 (bib-jaar 2022), BarchardPace2011.
- Vraag 7 (oplossingsdomein): HouEtAl2026, MohammadiEtAl2025, MicrosoftDataverseMCP2026.
- Bewust niet in het formulier: IshidaEtAl2025 en KnorrEtAl2026 (medisch domein; enkel in de literatuurstudie, met het domein expliciet vermeld).

BibTeX-entries staan in `latex/voorstel/voorstel.bib`. Datum geraadpleegd: 2026-10-31.
"Geopend" = de pagina is met WebFetch opgehaald en de vermelde gegevens stonden erop.

## Geverifieerd en gebruikt in het voorstel

| Sleutel | Domein | Kerninzicht | Status | CRAAP |
|---|---|---|---|---|
| PengEtAl2023 | oplossing | Copilot-groep voltooide een programmeertaak 55,8% sneller | arXiv 2302.06590, geopend | Preprint (niet peer-reviewed in deze versie); auteurs onderzoekers bij GitHub/Microsoft, dus belang bij resultaat; enkel snelheid, één taak |
| BeckerEtAl2025 | probleem + oplossing | Ervaren OSS-ontwikkelaars 19% trager met AI; verwachtten 24% sneller | arXiv 2507.09089, geopend | Preprint; tegengewicht tegen de andere studies; specifieke context (eigen repo's) |
| BrynjolfssonEtAl2023 | oplossing | +14% productiviteit bij 5.179 supportagenten, +34% bij novices | NBER w31161, geopend | Working paper (later gepubliceerd, niet gecontroleerd); autoritair; supporttaken |
| NoyZhang2023 | oplossing | ~40% minder tijd, ~18% hogere kwaliteit bij schrijftaken (n=453) | science.org gaf 403; titel, auteurs, jaar en DOI **verified via OpenAlex** (2026-10-31). Cijfers (n=453, ~40%, ~18%) komen nog uit zoekresultaten, niet uit de tekst zelf | Peer-reviewed in Science; lees het abstract vóór indienen om de cijfers te bevestigen |
| HouEtAl2025 | oplossing | MCP-levenscyclus in 4 fasen; 16 bedreigingsscenario's, 4 aanvallerstypes | arXiv 2503.23278, geopend | Preprint (herzien 2025-10-07); relevant voor beveiliging |
| MCPSpec2026 | oplossing | JSON-RPC 2.0; hosts/clients/servers; resources, prompts, tools; toestemming vóór toolaanroep | modelcontextprotocol.io, geopend; versie 2026-07-28 | Primaire specificatie; actueel |
| MicrosoftDataverseMCP2026 | oplossing | Dataverse als MCP-server, toollijst, facturatie vanaf 15/12/2025 voor agents buiten Copilot Studio | Microsoft Learn, geopend (ms.date 2026-06-05) | Vendor-documentatie: geschikt voor technische feiten, niet voor effectclaims |
| AnthropicPricing2026 | oplossing | Prijs per miljoen invoer-/uitvoertokens verschilt per model | geopend, geen cijfers overgenomen | Vendor; prijzen wijzigen, controleer bij het meten |

### Toegevoegd op 2026-10-31 (tweede ronde, gezocht met WebSearch; Perplexity was niet actief)

| Sleutel | Domein | Kerninzicht | Status | CRAAP |
|---|---|---|---|---|
| YaoEtAl2024 | oplossing | τ-bench: beste agents slagen <50%; pass^8 <25% (retail) | arXiv 2406.12045, geopend | Preprint, veel geciteerd; Sierra-onderzoekers; simulatie, geen mensvergelijking |
| XuEtAl2024 | oplossing | TheAgentCompany: beste agent 30% autonoom; eenvoudige taken vaker, lange taken buiten bereik | arXiv 2412.14161 (v3, 2025-09-10), geopend | Preprint, 21 auteurs (CMU); ondersteunt co-promotor-verwachting over eenvoudige taken |
| DrouinEtAl2024 | oplossing | WorkArena: 33 kenniswerktaken op ServiceNow, grote kloof naar volledige automatisering | arXiv 2403.07718 (v5), geopend | Preprint; ServiceNow, dus relevant voor enterprise-platform |
| WangEtAl2026 | oplossing | MCP-Bench: 28 live MCP-servers, ~250 tools, 20 LLM's, taken blijven uitdagend | ICLR 2026-pagina geopend; geen arXiv-ID gevonden; OpenReview-forum: openreview.net/forum?id=fe8mzHwMxN | Peer-reviewed (ICLR 2026); Accenture-auteurs; MCP-specifiek |
| Jacobs1998 | probleem (methodologie) | Zelfgerapporteerde werktijd bevat meetfouten; referentieperiode doet ertoe | *Monthly Labor Review* 121(12), 42-53; titelpagina en inleiding gelezen via pdftotext, niet het volledige artikel | Peer-reviewed tijdschrift van de BLS; oud (1998), enkel gebruikt om loggen boven zelfrapportage te motiveren, niet als probleembewijs |

### Probleemdomein (derde ronde, 2026-10-31, WebSearch; Perplexity nog niet actief)

| Sleutel | Domein | Kerninzicht | Status | CRAAP |
|---|---|---|---|---|
| BarchardPace2011 | probleem | 195 deelnemers: visuele controle 2958% meer fouten dan dubbele invoer, niet beter dan enkelvoudige invoer; fouten vertekenen resultaten | *Computers in Human Behavior* 27(5), 1834-1839, DOI 10.1016/j.chb.2011.04.004; abstract gelezen via pdftotext | Peer-reviewed, gerandomiseerd experiment; ouder (2011) maar het effect (manuele invoer = fouten) is tijdloos; studenten als deelnemers |
| LacityWillcocks2016 | probleem | RPA voor routinematig backofficewerk bij O2: sneller, nauwkeuriger, jaarlijkse ROI tot 200% | *MIS Quarterly Executive* 15(1), art. 4; abstract op aisel.aisnet.org gelezen | Praktijkgericht peer-reviewed tijdschrift; één case; pagina's (21-35 volgens zoekresultaat) niet zelf gecontroleerd |
| SyedEtAl2020 | probleem | Literatuurstudie RPA: bots nabootsen gebruikersacties om werklast te verminderen; academisch onderzoek loopt achter | *Computers in Industry* 115, 103162, DOI 10.1016/j.compind.2019.103162; Utrecht-portaal gelezen | Peer-reviewed review; 10 auteurs (QUT, Utrecht) |

Niet gebruikt: van der Aalst, Bichler & Heinzl (2018), "Robotic Process Automation", *BISE* 60(4), 269-272: bibliografie bevestigd op aisel.aisnet.org, inhoud niet gelezen (Springer vroeg login).

### Controle tegen OpenAlex/arXiv (Research Desk `verify_reference` + OpenAlex-API, 2026-10-31)

Bevestigt dat titel, eerste auteur en jaar bestaan; zegt niets over de inhoud.

| Sleutel | Status | Opmerking |
|---|---|---|
| PengEtAl2023 | verified (arXiv 2302.06590) | |
| BeckerEtAl2025 | verified (arXiv 2507.09089) | laatste versie v2 |
| HouEtAl2025 | verified (arXiv 2503.23278) | laatste versie v3 |
| YaoEtAl2024 | verified (arXiv 2406.12045) | |
| XuEtAl2024 | verified (arXiv 2412.14161) | laatste versie v3 |
| DrouinEtAl2024 | verified (arXiv 2403.07718) | laatste versie v5 |
| NoyZhang2023 | verified (DOI) | |
| BarchardPace2011 | verified (DOI) | |
| SyedEtAl2020 | verified (DOI) | OpenAlex geeft 2019 (online first); nummer 115 is februari 2020, dus 2020 behouden |
| BrynjolfssonEtAl2023 | verified via OpenAlex-API | DOI 10.3386/w31161 toegevoegd aan de bib; ook op arXiv als 2304.11771 |
| Jacobs1998 | verified via OpenAlex-API | *Monthly Labor Review* 121(12), 42-53 |
| WangEtAl2026 | verified via OpenAlex-API | ook arXiv 2508.20453 (2025); de bib citeert de peer-reviewed ICLR 2026-versie |
| LacityWillcocks2016 | partial | OpenAlex kent enkel de LSE-repositoryversie (2015, met Andrew Craig als derde auteur); de gepubliceerde MISQE-versie (2016, 2 auteurs) is gezien op aisel.aisnet.org |
| MCPSpec2026, MicrosoftDataverseMCP2026, AnthropicPricing2026 | n.v.t. | webdocumentatie, niet in OpenAlex; rechtstreeks geopend |

Zoeken op titel via Research Desk liep telkens in een timeout; DOI- en arXiv-checks werkten wel.

### Vierde ronde: paper-search / OpenAlex (2026-10-31)

Gezocht via de OpenAlex-API (zelfde bron als de paper-search-plugin; het plugin-script vraagt `jq`, dat niet geïnstalleerd is). Abstracts volledig gelezen via OpenAlex; volledige teksten niet. Alle entries `verified` (DOI of arXiv-id).

| Sleutel | Domein | Kerninzicht | Status | CRAAP |
|---|---|---|---|---|
| LertyosbordinTrangadisaikul2026 | probleem + methode | Manueel overtikken is traag, duur, foutgevoelig; gecontroleerd experiment: menselijke dubbele invoer (14 afwijkingen op 2951 records) vs 4 open-weight LLM's (beste 93,95% celnauwkeurigheid) op nauwkeurigheid, kost, verifieerbaarheid | *Technologies* 14(9), 522; DOI 10.3390/technologies14090522 | Peer-reviewed (MDPI), zeer recent (aug. 2026), 0 citaties; methodisch het dichtst bij deze BP |
| KnorrEtAl2026 | probleem | Manuele data-abstractie is arbeidsintensief, duur, foutgevoelig; LLM 97,5% overeenstemming, arbitrage gaf LLM gelijk bij 10/14 variabelen | *npj Digital Medicine*; DOI 10.1038/s41746-026-03179-z | Peer-reviewed (Nature-portfolio), groot (8366 patiënten); medisch domein |
| FlechsigEtAl2021 | probleem | 19 organisaties: RPA geeft ontlasting medewerkers, kostenbesparing, efficiëntie en kwaliteit bij transactionele taken | *J. Purchasing and Supply Management* 28(1), 100718; DOI 10.1016/j.pursup.2021.100718 | Peer-reviewed, 227 citaties; online 2021, nummer 2022 (bib: 2022) |
| HouEtAl2026 (was HouEtAl2025) | oplossing | Zelfde inhoud als de arXiv-versie | Nu peer-reviewed: *ACM TOSEM* 35(10), 1-37; DOI 10.1145/3796519 | Peer-reviewed, 164 citaties; vervangt arXiv-entry |
| WangEtAl2024 | oplossing | Overzicht van opbouw, toepassingen en evaluatie van LLM-gebaseerde autonome agents | *Frontiers of Computer Science* 18(6); DOI 10.1007/s11704-024-40231-1 | Peer-reviewed survey, ~1900 citaties |
| LaskarEtAl2026 | oplossing | Terugkerende workflows uit echte support-gesprekken, MCP-compatibele mocks, 17 modellen, controle op verzonnen toolaanroepen | arXiv 2610.14346 | Preprint (okt. 2026), niet peer-reviewed; zeer relevant |
| FuEtAl2026 | oplossing (kost) | Nauwkeurigheid én tokens over 3 herhalingen; configuratie met 4,34x tokens scoorde lager dan de eenvoudigste | arXiv 2606.05670 | Preprint, niet peer-reviewed |

Niet opgenomen: Hirzel (2023), "Low-Code Programming Models", *CACM* 66(10) (abstract één zin); Cui e.a. (2024), SSRN, veldexperimenten met ontwikkelaars (geen abstract in OpenAlex; eventueel later lezen); Apress-boeken over Dataverse (Hodel 2023; Mohapatra e.a. 2024; Leung 2021; vakboeken, enkel voor technische context); Ray (2025), MCP-survey op TechRxiv (preprint); Enríquez e.a. (2020), RPA mapping study, *IEEE Access*; Zhang, Issa & Rozario (2022), RPA in accounting, *Accounting Horizons*.

### Vijfde ronde: paper-search met jq (2026-10-31)

`search.sh` + `paper.sh` (OpenAlex); abstracts volledig gelezen, volledige teksten niet. Alle entries bestaan in OpenAlex (DOI) of arXiv; `verify_reference` verified voor Ipeirotis & Zheng, Ishida e.a., Kirmayr e.a.

| Sleutel | Domein | Kerninzicht | Status | CRAAP |
|---|---|---|---|---|
| IpeirotisZheng2025 | oplossing + methode | 20 SQL-geletterde professionals: LLM-interface 31% sneller per query, maar 46% correct vs 64% met klassieke SQL; werk verschuift naar controle | arXiv 2511.14718 (v3) | Preprint (NYU); zeer relevant voor meetopzet en H1 |
| IshidaEtAl2025 | probleem | Manuele registerinvoer 5,5-17,0% fout; LLM's zonder fine-tuning beter dan bestaande manuele invoer | *npj Precision Oncology* 9(1), 366; DOI 10.1038/s41698-025-01157-4 | Peer-reviewed (Nature-portfolio); medisch domein |
| DillonEtAl2025 | oplossing | Veldexperiment 66 bedrijven, 7.137 kenniswerkers, AI geïntegreerd in bestaande apps: -2 u e-mail per week, takenpakket ongewijzigd | NBER WP 33795; DOI 10.3386/w33795 | Working paper; auteurs deels van Microsoft (belang) |
| MohammadiEtAl2025 | oplossing + methode | Taxonomie van agent-evaluatie (wat/hoe); enterprise-uitdagingen: rolgebaseerde toegang, betrouwbaarheid, compliance | KDD 2025, pp. 6129-6139; DOI 10.1145/3711896.3736570 | Peer-reviewed survey; auteurs van SAP |
| KirmayrEtAl2026 | oplossing | CAR-bench: kloof tussen af en toe en consistent slagen; <50% consistent bij dubbelzinnige verzoeken; verzinnen info | ACL 2026, pp. 40599-40618; DOI 10.18653/v1/2026.acl-long.1886 | Peer-reviewed (ACL); domein: in-car-assistent |
| DoshiEtAl2026 | oplossing (veiligheid) | Agents kunnen data lekken of kritieke records overschrijven; MCP-framework met labels voor capabilities en vertrouwelijkheid | ICSE-Companion 2026, pp. 201-205; DOI 10.1145/3786582.3786839 | Peer-reviewed (kort paper) |
| BaekEtAl2026 | oplossing (veiligheid) | Singapore- en Korea AI Safety Institute: geen van 3 agents volledig correct én veilig over 12 realistische taken | REALM 2026 (ACL-workshop), pp. 1074-1096; DOI 10.18653/2026.realm-1.75 | Workshop-paper, overheidsinstituten |

Niet opgenomen: BEAVER (arXiv 2409.02038, enterprise text-to-SQL-benchmark; preprint); text-to-SQL-surveys (*ACM Computing Surveys* 2025, DOI 10.1145/3737873; *IEEE TKDE* 2025); "Beyond pass@1" (arXiv 2603.29231); chatbot-artikels over CRM/ERP (zwakke tijdschriften).

### Links aangeleverd door Rares (2026-10-31)

| Link | Wat het is | Oordeel |
|---|---|---|
| theseus.fi/items/0c8ead71… | Finse repository van hogeschoolscripties | Niet te openen (403); titel onbekend. Scriptie = niet peer-reviewed, hooguit aanvullend |
| sciencedirect S2213846325001774 | Koprov & Starly (2025), "Industrial metaverse meets IIoT: low-code platforms…", *Manufacturing Letters* 44, 1254-1265, DOI 10.1016/j.mfglet.2025.06.145 (via Crossref) | Abstract niet leesbaar; over low-code in productie/IIoT, weinig relevant |
| arxiv 2610.30485 | Li e.a. (2026), "Why Bother Me Again? Benchmarking Personal Agent Memory for Interaction Preferences" | Geopend; over agents die te vaak bevestiging vragen; preprint; zijdelings relevant voor de assistentconditie |
| lutpub.lut.fi/handle/10024/171792 | LUT-repository (Finland) | Niet te openen (anti-bot); titel onbekend |

### Zesde ronde: onderzoekshiaat (2026-12-06)

Zoekvraag: bestaat er een studie die een LLM/MCP-agent die acties uitvoert in een bedrijfssysteem vergelijkt met manuele uitvoering op tijd, nauwkeurigheid of kost? Gezocht met Research Desk `search_works` (OpenAlex) en WebSearch. Gebruikt in sectie Onderzoekshiaat; de `\todo` daar is weg.

| Sleutel | Domein | Kerninzicht | Status | CRAAP |
|---|---|---|---|---|
| VishwakarmaEtAl2025 | oplossing | EnterpriseBench (500 taken, gesimuleerd bedrijf, o.a. CRM): mensen 70% correct maar gem. 8 min 30 s per taak vs 50 s met agent (sectie 5) | DOI 10.18653/v1/2025.emnlp-main.466, PDF gelezen (pdftotext) | Peer-reviewed (EMNLP 2025); sandbox, synthetische data, geen kosten |
| CristescuEtAl2025 | oplossing | UI-CUBE: mocks van Salesforce, SAP, Workday; eenvoudig 97,9% mens vs 67-85% agents, complex 61,2% vs 9-19% (abstract) | arXiv 2511.17131, `verify_reference` verified, HTML gelezen | Preprint; auteurs van UiPath (vendor, belang bij automatisering); geen MCP, geen kosten |
| NguyenEtAl2026 | oplossing | Multi-agent LLM vs mensen bij opzoeken van info over systemen van een 3D-printdemonstratiefabriek: beste model (Claude Sonnet 4) 94,1% vs 62,2% mensen, kortere tijd; enkel lezen; beste mensen beter dan alle modellen | DOI 10.1007/s00170-026-19467-7 (OpenAlex: auteursnaam als "Nguyen Ngoc Bach"); preprint Research Square rs-9860546 v1 gelezen, gepubliceerde versie open access | Peer-reviewed (Int J Adv Manuf Technol 2026); domein productie, enkel lezen |
| FernandesEtAl2026 | oplossing | MCP-chatbot voor blockchain-traceerbaarheid (agro-food); proof of concept bewijst technische haalbaarheid | DOI 10.1016/j.procs.2026.03.046, enkel abstract gelezen (ScienceDirect via Firecrawl) | Peer-reviewed (Procedia CS 278, 742-750); haalbaarheid, geen vergelijking met manueel werk in abstract |

Bekeken, niet gebruikt: CRM-Agent-Bench (Banerjee e.a., arXiv 2610.32004; Salesforce): agents wijzigen records in synthetische CRM, geen menselijke tijdsbaseline. CRMArena (Huang e.a., NAACL 2025) en RevOpsBench (2026): benchmarks zonder mensvergelijking, niet geopend.

### Citation-check voorstel (2026-12-06)

`research-desk:citation-check` met `verify_bibtex` (lokale reference-lookup) op 30 entries: 29 verified, 1 mismatch (NguyenEtAl2026: enkel naamvolgorde, OpenAlex "Nguyen Ngoc Bach"; zelfde paper). Webbronnen zelf geopend: MCPSpec2026 (JSON-RPC 2.0, hosts/clients/servers, resources/prompts/tools, "explicit user consent before invoking any tool", "arbitrary code execution"), MicrosoftDataverseMCP2026 (tools en clients), AnthropicPricing2026 (prijs per MTok per model). Steun per zin nagekeken tegen dit logboek en, waar nodig, het abstract van de nieuwste versie.

Aangepast na de check:
- NoyZhang2023: cijfers (n=453, -40% tijd, +18% kwaliteit) nu bevestigd via het abstract (OpenAlex).
- IpeirotisZheng2025 (v4): deelnemers zijn professionals én masterstudenten; het verschil 46% vs 64% is niet significant (p = 0,08). Beide toegevoegd in de tekst.
- FuEtAl2026: "zeven configuraties" = zes multi-agentconfiguraties + de single-agentreferentie (abstract v2); ChatEval 4,34x tokens, lagere nauwkeurigheid. Klopt.
- DoshiEtAl2026: bijzin "wat in een bedrijfscontext onaanvaardbaar is" geschrapt (niet in de notitie).
- Zin over afhankelijkheid van taak en ervaring: BrynjolfssonEtAl2023 toegevoegd naast BeckerEtAl2025.
- Datum 15 december 2025 van de Dataverse MCP-facturatie staat op de FAQ-pagina: nieuwe entry MicrosoftDataverseMCPFAQ2026 (learn.microsoft.com/.../data-platform-mcp-faq, geopend 2026-12-06).
- Gepubliceerde versies i.p.v. preprints: YaoEtAl2024 → ICLR 2025, XuEtAl2024 → NeurIPS 2025 (pp. 10291-10321, DOI 10.52202/085713-0315, alle 21 auteurs), DrouinEtAl2024 → ICML 2024 (PMLR 235). Inhoud gelezen in de arXiv-versie.
- Blijft partial: LacityWillcocks2016 (OpenAlex kent enkel de repositoryversie van 2015).

Inkorting voorstel (2026-12-06, richtlijn briefing: "3-5 pagina's"): het voorstel citeert nu 18 bronnen (6 pagina's incl. referenties). Niet meer geciteerd maar behouden in `voorstel.bib` voor de literatuurstudie van de thesis: Dillon, Doshi, Drouin, Flechsig, Fu, Hou, Ishida, Kirmayr, Knorr, Laskar, Microsoft-FAQ, Mohammadi, Peng, Syed, Wang (2024), Wang (2026).

### Zevende ronde: review van het voorstel (2026-12-09)

Aanleiding: review door Gemini (Neon) op de release-PDF; elk punt zelf nagekeken.

| Key | Domein | Wat | Bron en controle | CRAAP / opmerking |
|---|---|---|---|---|
| BrynjolfssonEtAl2023 | oplossing | Nu de gepubliceerde versie: *The Quarterly Journal of Economics* 140(2), 889-942 (2025) | Crossref op DOI 10.1093/qje/qjae044 (titel, auteurs, jaargang, pagina's) | Peer-reviewed; vervangt NBER w31161. In de tekst nu (Brynjolfsson e.a., 2025) |
| WaltheryGershuny2019 | methodologie | Zelfgeschatte (stylised) werktijd wijkt systematisch af van tijdsregistratie in dagboeken: wie lang werkt overschat, wie kort werkt onderschat (conclusie); literatuuroverzicht §2.2.1 over de overschatting | *Social Indicators Research* 144(3), 1303-1321, DOI 10.1007/s11205-019-02074-3; open access, PDF gelezen via pdftotext (§2.2.1 en conclusie) | Peer-reviewed, recenter dan Jacobs (1998); domein arbeidsstatistiek, enkel in de methodologie gebruikt |

Afgewezen: Gershuny e.a. (2019), *Sociological Methodology* 50(1), 318-349: hun vergelijking met camera's en accelerometers **ondersteunt** de nauwkeurigheid van tijdsdagboeken, dus niet bruikbaar voor de zin over meetfouten.

Preprints zonder gepubliceerde versie (OpenAlex, 2026-12-09): BeckerEtAl2025, IpeirotisZheng2025, CristescuEtAl2025. In de bib nu met `eprinttype = {arxiv}` en de arXiv-DOI (10.48550/arXiv.*); in de literatuurstudie expliciet benoemd als preprints met indicatieve cijfers.

MCPSpec2026: URL vastgezet op `https://modelcontextprotocol.io/specification/2026-07-28` (bestaat; `/latest` verwijst er nu naartoe).

Het voorstel citeert nu 19 bronnen (7 pagina's incl. referenties).

## Open: overige kandidaten (niet geopend)

Doel: een kwalitatieve bron die aantoont dat terugkerende administratieve of data-invoertaken tijd en fouten kosten. Kandidaten, **niet geopend of niet bruikbaar**:

- Vendor-enquêtes (Smartsheet, Grammarly, Zapier, QuickBooks, actiTIME): self-reported, commercieel belang, niet geschikt als hoofdbron.
- Walthery & Gershuny (2019), *Social Indicators Research*, over zelfgerapporteerde versus dagboekmeting van werkuren: enkel een zoekresultaat gezien.
- Danish computer-use study (Occupational and Environmental Medicine, 2007; 1.211 werknemers): pagina gaf 403, auteurs onbevestigd.
- Hochstein/Basili e.a. over zelfgerapporteerde en automatisch verzamelde inspanningsdata (UMD): PDF niet leesbaar via WebFetch; titel en auteurs onbevestigd. Via pdftotext in Docker te lezen: `docker run --rm -v <map>:/in:ro bpimg pdftotext /in/<bestand>.pdf -`.
- USDA SNAP-evaluatie van RPA: pagina gaf 403.

Beste eigen bron: de nulmeting bij Flowkify (fase 1) plus één van bovenstaande kandidaten na lezing. De takenlijst van de co-promotor volgt in november 2026.
