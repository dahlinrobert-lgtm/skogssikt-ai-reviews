# AI-granskning – UTKAST

> **SYNTETISK ENGÅNGSPILOT – INTE EN VERKLIG PROJEKTGRANSKNING.** Alla händelser, värden och exempel nedan är påhittade. Dokumentet testar endast format, filintegritet och ett avgränsat publiceringsflöde. Det är inte ett godkännande, ett verifieringsbevis, ett verkställighetsmandat eller en beskrivning av faktisk status i Skog/Skogssikt. Review-ID:t är ett lokalt förslag och är inte registrerat i GitHub.

## Uppdrag och proveniens

- **Review-ID / task-ID:** `AI-REVIEW-20261219-003-SYNTHETIC` (föreslaget, ej registrerat) / `SKOGSSIKT-DIREKT-PILOT-20261219` (lokal arbetsbeteckning, inte ett PM-ID).
- **Datum:** 2026-12-19, Europe/Stockholm.
- **AI-tjänst / redovisad modellversion:** Vibe/Mistral via den aktuella klienten. Exakt modellversion och usage är okända. Faktisk förmåga att skapa en GitHub-PR eller lägga till en fil är inte verifierad i denna pilotförberedelse.
- **Berörd repo / PM-ID / issue / PR:** Målrepo för en eventuell teknisk pilot är `dahlinrobert-lgtm/Skog`. Inget PM-ID, intake-issue, branch eller PR har skapats. Inga verkliga projektobservationer ingår.
- **Bedömd commit-SHA:** Ingen projektcommit har granskats för innehållet. Bascommit måste kontrolleras och pinnas omedelbart före ett separat godkänt publiceringsförsök; den är därför okänd här.
- **Faktiskt lästa filer/avsnitt/länkar:** `AGENTS.md`, `docs/ai-reviews/README.md`, `docs/ai-reviews/REVIEW_TEMPLATE.md` och `docs/ai-reviews/DIRECT_SUBMISSION.md` på revision `4a83e3b7020e37eb6f45c3f82a7fec4942c7c823`, endast för att utforma pilotens format och grindar. Därutöver finns endast det syntetiska underlaget i denna fil.
- **Scope, mål och uttryckliga begränsningar:** Kontrollera att en enda syntetisk Markdown-rapport kan märkas, hashas och avgränsas till exakt en fil, en unik branch, ett intake-issue och en dokumentations-PR efter separat publiceringsklarering. Piloten ska inte ändra projektstatus, backlogg, kod, källregister, rättigheter, produktion eller den separata verkliga analysen.
- **Faktisk testmiljö / testkommando / output:** Lokal Python-kontroll av UTF-8-avkodning, byteantal, SHA-256, obligatoriska rubriker, markörerna `UTKAST` och `SYNTETISK`, samt att den oberoende dispositionen är tom. Kommando: `python validate_synthetic_pilot.py` i den lokala arbetskatalogen. Output: `PASS`. Lokalt hjälpskript ingår inte i publiceringsscope. Inga projektkodstester, GitHub-skrivningar, CI-körningar eller livekontroller har utförts.
- **Känd förbrukning / kostnad:** Okänd. Ingen extern betalning eller kostnad har initierats.
- **Publiceringsklarering:** Ej given av modellen. Robert eller behörig utförare måste separat godkänna exakt fil, filhash, metadata, länkar, review-ID, bascommit, branch, filväg, issue, PR-scope, teknisk identitet, budget och giltighet. Detta fält får inte tolkas som ett godkännande.

## Syntetiskt underlag

| Fält | Fiktivt värde |
|---|---|
| Händelse-ID | `SYNTH-001` |
| Händelsetyp | `Exempelhändelse` |
| Källa | `Fiktiv källa A` |
| Observationsdatum | `2026-01-01` |
| Geometri | `SYNTHETIC-POINT-0` |
| Kundvisning | `unknown` |
| Verklig koppling | Ingen |

Värdena är avsedda att upptäcka sammanblandning med verkliga data. De får inte importeras till någon produktions- eller kundvy.

## Observationer

| ID | Observation / källhänvisning | Konsekvens/risk | Föreslagen prioritet | Rekommendation | Föreslaget verifieringstest | Evidensstatus |
|---|---|---|---|---|---|---|
| O-01 | Den syntetiska filen är uttryckligen märkt `UTKAST` och `SYNTETISK ENGÅNGSPILOT`, och dess enda händelse är `SYNTH-001` från `Fiktiv källa A`. Källa: avsnittet “Syntetiskt underlag” i denna fil. | Om märkningen tas bort kan testdata misstolkas som en verklig projektgranskning eller verklig kundhändelse. | P0 för piloten | Bevara märkningen och de fiktiva värdena oförändrade i den exakt godkända filen. | Kontrollera filhash och läs tillbaka filen; verifiera att båda märkningarna och `SYNTH-001` finns kvar. | Verifierat lokalt i det syntetiska underlaget. Ingen verklig källa eller produkt har testats. |
| O-02 | Mallen har ett separat avsnitt för oberoende disposition, och detta avsnitt är tomt i pilotfilen. Källa: `REVIEW_TEMPLATE.md` och avsnittet “Oberoende disposition” nedan. | Upphovsmodellen skulle annars kunna ge sken av självgodkännande eller färdig granskning. | P0 för piloten | Låt endast en separat granskare eller Robert fylla i dispositionen via issue-kommentar eller länkad bedömningsfil. | Kontrollera att originalfilens dispositionsfält fortfarande är omarkerade efter publicering och att ingen modellkommentar anger godkänt. | Verifierat lokalt som filegenskap; publicering och readback är planerade, inte utförda. |
| O-03 | En direkt pilot är planerad att omfatta högst en ny fil på en unik branch, ett fastställt intake-issue och en separat dokumentations-PR. Källa: `DIRECT_SUBMISSION.md`, godkännandeflöde steg 2–5. | Extra filer, kommentarer, workflow-körningar eller merge skulle överskrida pilotens mandat och försvåra granskningen. | P0 före varje skrivning | Stoppa vid dubblett, fel revision, åtkomstfel eller avvikande diff. Återlämna i stället filen privat till Robert. | Jämför bascommit, ändrade filer, filhash, PR-head och issue-länk med det separat godkända scopet; kontrollera att inga andra filer ändras. | Planerat. Ingen branch, PR, issue, kommentar, merge eller revokering har verifierats. |

## Begränsningar och nästa steg

- **Vad har inte lästs eller testats?** Inga verkliga projektdata, kunddata, källregister, produktionskod, privata dokument eller loggar har använts. Inga GitHub-skrivningar, behörighetsändringar, revokeringstester, CI-körningar eller livepubliceringar har utförts. Branchskyddet har inte verifierats fullständigt. Den aktuella GitHub-kopplingens breda rättigheter uppfyller inte i sig direktivets krav på minsta nödvändiga tekniska behörighet.
- **Vad behöver en oberoende granskare verifiera?** Att filen är syntetisk och oförändrad, att exakt bascommit och filhash används, att diffen endast innehåller den godkända filen, att issue- och PR-länkarna är korrekta samt att teknisk identitet, minsta behörighet, branchskydd och revokering fungerar före och efter piloten.
- **Eventuell konflikt med pågående PR, ändrad main eller annat uppdrag:** Okänd tills aktuell `main`, öppna `[AI-REVIEW]`-issue, incoming-katalogen och relevanta PR:ar kontrolleras omedelbart före ett separat godkänt försök. Den separata verkliga analysen med lokalt förslag `AI-REVIEW-20261219-002` ska inte återanvändas eller ändras av denna pilot.
- **Rekommenderat nästa avgränsade steg:** Robert granskar denna exakta fil och väljer antingen manuell inlämning av den syntetiska piloten eller ett separat tekniskt mandat med verifierad minsta behörighet för direktvägen. Först därefter får ett enda publiceringsförsök göras. Ingen merge eller permanent behörighetsuppgradering följer automatiskt.

## Oberoende disposition (endast separat granskare/Robert)

Fyll inte i detta avsnitt som upphovsmodell. Lägg granskning och ägarbeslut som separat issue-kommentar eller länkad bedömningsfil, inte genom att skriva över originalrapporten.

- **Intake-issue och originalrapportens pinnade referens:** Ej ifyllt.
- **Granskare / kontrolltid / bedömd revision:** Ej ifyllt.
- **Per observation: status, evidens, testutfall, motivering, kvarvarande risk eller åtgärds-PR/issue:** Ej ifyllt.
- **Ägarens beslut och eventuell godkänd överlämning:** Ej ifyllt.
- **Nästa steg / avslut:** Ej ifyllt.
