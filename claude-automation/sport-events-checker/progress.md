# Sport Events Checker – Session Progress

## STATE (rolling — bei JEDEM Lauf zuerst lesen, am Ende aktualisieren)

> Kompaktes Gedächtnis zwischen den Läufen. Immer aktuell halten. Details der letzten
> 3 Sessions stehen darunter; alles Ältere liegt in `progress-archive.md`.

### FOKUS — 20 indexierbare Seiten (seit 2026-10-17; Limit 150→20 am 2026-10-30, höchste Priorität)
- Nur `src/data/index-focus.json` ist indexierbar (150 Events: DE 88, AT 59, ES 3) + 4 Landingpages
  (Radrennen/Triathlon × DE/AT 2027). Alle anderen Event-Seiten `noindex, follow`. Sitemap: 157 URLs.
- Pro Lauf: `node scripts/select-index-focus.mjs --report` → mind. 15 Fokus-Events mit Tiefenfeldern
  (`distances`, `entryFee`, `registrationDeadline`, `startTime`, `participantLimit`) + Beschreibung
  ≥ 120 Wörter vertiefen. Am Ende Script ohne Flags laufen lassen, JSON mit committen.
- Limit 20 **nicht** erhöhen, bis der User meldet, dass Google Seiten aus dem Set indexiert.
- Stand 10-26 (nach Konsolidierung der Läufe 10-17 bis 10-25): **65/150 Fokus-Events haben `distances[]`** (Stand 10-29).
  Schwächste im Set (zuerst vertiefen, laut `select-index-focus.mjs`): race-across-the-alps-2027,
  black-forest-ultra-gravel-2027, in-velo-veritas-korneuburg-2027, albtal-triathlon-ettlingen-2027,
  heinerman-triathlon-darmstadt-2027, rosa200-faak-am-see-2027, swimrun-rheinsberg-2027,
  allgaeu-gravel-ride-isny-2027, world-games-mountainbiking-saalbach-2027, ironman-703-alcudia-mallorca-2027.
  **Noch offen (Site-down 10-25, Re-check nächster Lauf):** ironman-703-alcudia-mallorca (ironman.com 403),
  pirker-grenzerfahrung (grenzerfahrung.vcc-pirk.de 503), harzer-radmarathon (harz-radmarathon.de PHP-500).

### Saison-Modus (seit 2026-09-16)
- **Zielsaison für Neuanlagen: 2027.** UI-Default 2027 (Toggle im Filter, localStorage + `?saison=`).
- Pro Ausgabe eigene Datei (`<slug>-2027.json`); 2026-Dateien nie umdatieren. Details: `routine-prompt.md` → „Saisonen".
- 2027-Bestand: **418 Events** (Stand 10-26; confirmed 389, confirmed:false 29). Nächste Läufe: BACKLOG-re-checks (IRONMAN/Challenge-2027-Termine, die ab Herbst/Winter 2026 gestaffelt erscheinen), `confirmed:false` → exaktes Datum nachtragen sobald offiziell, fehlende `imageUrl`/`elevationGainM` nachziehen wo offiziell belegbar.

### Kein Mengen-Limit mehr (seit 2026-09-24)
- Das 15-Events-pro-Lauf-Limit ist auf User-Wunsch aufgehoben. Qualitäts-Gate bleibt: jede neue Seite voll ausgearbeitet + offiziell verifiziert.

### Kategorie-Enums (WICHTIG beim Neuanlegen — Werte aus `src/lib/types.ts`)
- **Cycling:** Kriterium, Gran Fondo, Radmarathon, RTF, Gravel, Rundstreckenrennen, Etappenrennen, Berg, Zeitfahren. (KEIN „MTB"/„Bikepacking"/„Jedermann" — MTB-Marathons → Radmarathon; XC-Rundkurs → Rundstreckenrennen; Jedermann-Rennen → Gran Fondo; Bikepacking/Ultra → RTF.)
- **Triathlon:** Sprintdistanz, Olympische Distanz, Mitteldistanz, T100, Langdistanz, Cross-Triathlon, Aquathlon, Duathlon. (KEIN „Sprint"/„Olympisch"/„Swimrun" — Swimrun → Aquathlon; XTRI/Ultra → Langdistanz.)

### Kennzahlen (Stand: 2026-10-26, nach Konsolidierung)
- Events gesamt: **1544** | Saison 2026: 1126 | Saison 2027: **418** (confirmed 389 | confirmed:false 29)
- Letzter Lauf: 2026-12-29 (1 DTU-Neuanlage: triathlon.de CUP Königsbrunn); davor 2026-12-27 (Kurzlauf ohne Neuanlagen, DTU/ÖTRV unverändert); davor 2026-12-25 (Kurzlauf ohne Neuanlagen: DTU-Diff nur Herrenkoog+Finals MISSING, ÖTRV nur bekannte Absage, Fokus 20/20 unverändert); davor 2026-12-23 (1 DTU-Neuanlage: Schlammschlacht Osterburg 06.03.2027; Finals Stuttgart = Elite-DM, bewusst nicht angelegt); davor 2026-12-21 (1 DTU-Neuanlage: AHORN Swim & Run Friedrichroda); davor 2026-12-19 (2 Neuanlagen: Lemming Swim and Run Karlsruhe, UTTB Duathlon); davor 2026-12-17 (4 DTU-Neuanlagen: Neroman, Oelde, Aischgrund, Höchstadt); davor 2026-12-15 (2 DTU-Neuanlagen: ELE Gladbeck, Swim&Run Köln); davor 2026-12-11 (2 DTU-Neuanlagen: X-Duathlon Trier, Crosstriathlon Kirchzarten/Freiburg); davor 2026-12-09 (3 DTU-Neuanlagen: Fümmelsee, Schongau, Halle); davor 2026-12-07 (6 DTU-Neuanlagen: 7 Türme, X-Triathlon Hahnenklee, Unterallgäu, mainathlon, Swim&Run Elmshorn, Langenberg); davor 2026-12-05 (6 DTU-Neuanlagen, Ultra Triathlon Bad Radkersburg 2027 abgesagt/entfernt); davor 2026-12-03 (2 DTU-Neuanlagen Regental, Sindelfingen); davor 2026-11-29 (2 Neuanlagen Hofheim, DTU-Liste leer); davor 2026-11-27 (7 DTU-Neuanlagen); davor 2026-11-25 (8 DTU-Neuanlagen); davor 2026-11-23 (8 DTU-Neuanlagen); davor 2026-11-21 (8 DTU-Neuanlagen); davor 2026-11-19 (9 DTU-Datensätze); davor 2026-11-17 (8 DTU-Neuanlagen); davor 2026-10-31 (Fokus 12/14 vertieft, +7 neue 2027-Events); davor 2026-10-29 (s. Lauf-Summary: 11 Fokus vertieft, Build 1621 Seiten, 2027-Bestand 420); davor 2026-10-27; davor 2026-10-25 — **Fokus-Enrichment im Zentrum: 16/150 Fokus-Events mit Tiefenfeldern** (distances/entryFee/registrationDeadline/startTime/participantLimit + Beschreibung ≥120 W, alles offiziell verifiziert). **15 neue 2027-Ausgaben** (10 Roll-forward: schwarzataler-triathlon, jannersee-triathlon, xterra-austria, ferlach-aquathlon, aquathlon-fuerstenfeld, poettschinger-aquathlon, crossduathlon-steyrling, stadttriathlon-knittelfeld, challenge-peguera-mallorca, challenge-vieux-boucau; 5 neu AT: ober-grafendorfer-triathlon, hubiman, tri-x-aquathlon-kufstein, luschnouar-ironmaennli, europe-triathlon-championships-kitzbuehel). **2 Aggregatorbilder entfernt** (paradiestriathlon + woerthsee kavval). Keine Removals/Absagen, keine neuen BLACKLIST-Einträge (Cancellation-Scan ÖTRV/DTU/Challenge/IRONMAN ohne „ABGESAGT").
- Build zuletzt grün: **1614 pages**, 0 errors; Sitemap **157 URLs** (150 Fokus-Events + 4 Landing + Start/Formulare), past/noindex ausgeschlossen, neue Nicht-Fokus-Events korrekt noindex.
- Datenqualität: Fokus-Tiefenfelder sind der Hebel (16/150 erledigt). 3 Fokus-Events diesen Lauf nicht anreicherbar (Site-down: ironman-703-alcudia, pirker-grenzerfahrung, harzer-radmarathon → Re-check). missing elevationGainM/imageUrl bei vielen 2027 weiter offen (offiziell nicht publiziert bzw. IRONMAN 403-Hotlink).

### BLACKLIST — NICHT (wieder) anlegen (abgesagt/eingestellt/nicht verifizierbar)
- IRONMAN 70.3 Wiesbaden — eingestellt seit 2016, EM 2026 nach Jönköping verlegt
- IRONMAN Haugesund — 70.3 + Langdistanz beide defunct
- IRONMAN 70.3 Budapest — zuletzt 2016; nicht im IRONMAN-Europakalender
- IRONMAN Ireland (Youghal/Cork) — 2024/25 nicht ausgetragen, Rechtsstreit; keine offizielle 2026/27-Bestätigung
- Hexenturm-Radmarathon Idstein — widersprüchliche Datumsquellen, unbestätigt
- Triathlon Lac du Bouchet 2026 (FR) — Rennen fand bereits am 11.–12.07.2026 statt, kein Zukunftswert
- Desafío Doñana Sanlúcar (alte Location) — 2026 offiziell nach Matalascañas verlegt
- Granfondo Tavira (PT) — offizielle Domain löst nicht auf; nur Aggregatoren
- OstSeenRadmarathon (Schwerin, MV) — 2026 offiziell abgesagt
- FNLD GRVL (Lahti, FI) — Veranstalter pausiert 2026 offiziell
- Miriquidi Bike Challenge (Marienberg, Sachsen) — keine verifizierbare 2026/27-Ausgabe
- Kosiak Löwe (Feistritz im Rosental, Kärnten) — 2026 offiziell abgesagt
- Granfondo Alpes d'Azur (Nizza, FR) — Auftaktausgabe 27.09.2026 offiziell abgesagt
- Mürzer Oberland Naturpark Duathlon (Steiermark) — 26.09.2026 offiziell abgesagt
- IRONMAN 70.3 Knokke-Heist (BE) — „Discontinued“, ab 2027 Volldistanz IRONMAN Belgium Knokke-Heist (eigene Datei)
- Granfondo Pag Okt-2026 — Phantom (7. Ausgabe erst 15.05.2027). 2027-Datei korrekt.
- Bergzeitfahren Schmelz Lollar 2026 + Rodltal-Bergkaiser 2026 — offiziell abgesagt
- Granfondo Bratislava (SK) — „V roku 2026 si dávame pauzu"
- RideLondon 100 (GB), Velothon Wales (GB), IRONMAN 70.3 Edinburgh (GB), Challenge Lisboa (PT), Styrkeprøven Trondheim-Oslo (NO) — eingestellt/abgesagt
- Velothon Berlin — defunct (→ VeloCity, letzte ~2022)
- LadiesTri Breitenbrunn (Neusiedler See, Burgenland, AT) — 23.08.2026 ÖTRV „ABGESAGT"; Veranstalterdomain tot. Am 10-10 entfernt (war fälschlich noch im Repo; PR #13 hatte das nie auf master gebracht).
- Backwaterman SwimRun Ottenstein (Ottensteiner Stausee, Zwettl, NÖ, AT) — dauerhaft eingestellt; backwaterman.at nennt 2026 „The Last ONE". finishers.com führt Phantom „2027". Bestehende 2026-Datei ist finale Ausgabe; keine 2027-Datei anlegen. (10-11)
- Challenge Sandefjord (NO) — keine offizielle 2027-Ankündigung; 2027-Datei am 10-27 entfernt
- 2027-Pausen (keine 2027-Datei): Fichkona (wieder 2028), Montafon M3, Bayrisch Lettn, RügenChallenge, Steiraman Styrian X-treme Triathlon (steiraman.at: 2027 abgesagt, 2028 erhofft)
- Ultra Triathlon Bad Radkersburg (Steiermark, AT) — 2027 offiziell abgesagt (ultratriathlon.at, Vollsperre-Auflage), entfernt 12-05
> Regel: Wer hier steht, wird nicht neu erzeugt. Neue Absagen hier ergänzen (mit Grund).

### ZU PRÜFEN (Phantom-Verdacht / Datenfehler — vorhandene Events verifizieren)
- ✅ **krk-granfondo (HR) aufgelöst (10-09):** nicht abgesagt — krkgranfondo.com nennt nächste Ausgabe Sa 17.04.2027, Punat, 82 km. `krk-granfondo-2027.json` angelegt (confirmed). 2026-Datei war past.
- ✅ **swedeman-xtri-are (SE) aufgelöst (10-09):** nicht abgesagt — offizielle Seite swextri.com (swedeman.se tot) zeigt nächste Ausgabe XTRI „JULY 10" (Sa → 2027). `swedeman-xtri-are-2027.json` angelegt (10.07.2027, confirmed). Konflikt 10.07 vs 03.07 damit gelöst.
- ✅ **Il Lombardia GF Dublette entfernt (10-09):** `granfondo-il-lombardia-2026.json` (135 km, veraltete Como-Strecke) gelöscht; `gran-fondo-il-lombardia-bergamo-2026.json` (110 km, Bergamo-Area, Valico di Valcava — bestätigt durch gfilombardia.it) behalten. **Offen:** GF Il Lombardia **2027-Datum** nicht verifizierbar (gfilombardia.it zeigt nur 2026) → BACKLOG.
- ℹ️ **in-velo-veritas-korneuburg-2027:** Location bereits korrekt auf Schloss Marchegg (Marchfeld) umgestellt; nur Slug-Stamm „korneuburg" kosmetisch stale. Keine Aktion nötig.
- **offen — Falsche websiteUrl (2026, past, niedrige Prio):** gaisberg-vertical-salzburg-2026 (radmarathon.at generisch); loser-bergzeitfahren-altaussee-2026 (salzkammergut-trophy.at).
- **offen — Kaputte imageUrl 2026-Dateien (past, niedrige Prio):** top-race-germany-bostalsee, kulturstadttriathlon-weimar, ostseeman-gluecksburg, slovakman-226-piestany, kitzbuehel-triathlon.
- **offen — 2026-Distanzfehler (past, niedrige Prio):** hansbergland-cross-triathlon (30→18,25), thermentriathlon-fuerstenfeld, triathlon-kirchbichl, neufeld (Sprint Sa statt Fr).
- **neu (10-19) — poettschinger-triathlon:** 2027 NICHT im ÖTRV-Kalender; langjähriger Organisator nach der 35. Ausgabe 2026 zurückgetreten, kein Nachfolger/2027-Termin (meinbezirk.at). **Kein Triathlon-2027 anlegen**, bis offizielle Fortführung. Der Aquathlon läuft weiter (`poettschinger-aquathlon-2027`). Bei bestätigter Triathlon-Absage → BLACKLIST.
- **neu (10-19) — IRONMAN-2027-Termine nur Aggregator-Konsens:** `ironman-frankfurt-2027` (27.06.) und `ironman-austria-kaernten-2027` (13.06.) stehen auf confirmed:true ohne offizielle ironman.com-Bestätigung (Seite war geblockt). Bei Erreichbarkeit gegenprüfen, ggf. confirmed:false.
- **neu (10-21) — oetztaler-radmarathon-2027:** offizielle Seite HTTP 503 (blockt Datacenter-IPs), kein offizielles 2027-Datum verifizierbar → `confirmed:false` (29.08. als Schätzung). Re-check sobald oetztaler-radmarathon.com erreichbar.
- ✅ **challenge-sandefjord-2027 entfernt (10-27)** → BLACKLIST.
- **neu (10-09) — la-pyreneenne-bagneres-2027:** 2027 zieht von Bagnères-de-Bigorre nach Saint-Lary-Soulan um (Location bereits Saint-Lary); Slug-Stamm „bagneres" damit geografisch stale, bei 2028 ggf. umbenennen.

### BACKLOG (offene Aufgaben — Stand 11-29)
- **NEU 12-29:** Königsbrunn CUP 2027 angelegt; Gebühr/Limit nachtragen nach Anmeldestart 01.01.2027 (triathlon.de/pages/triathlon-de-cup-koenigsbrunn). Herrenkoog weiter ohne Organiser-Seite.
- **NEU 12-23:** Schlammschlacht Osterburg 2027 angelegt (nur DTU-Daten; cross-dua.de zeigt noch 2026 → Gebühr/Frist/Startzeit nachtragen sobald 2027 online). Herrenkoog weiter offen. Die Finals 2027 Stuttgart (Elite/U23-DM) nicht angelegt. Fokus 20/20 unverändert.
- **NEU 12-21:** Wolfurt Duathlon + Herrenkoog Triathlon: Websuche 12-21 weiter ohne Organiser-Seite → offen. Fokus 20/20 unverändert, alle mit Tiefenfeldern.
- **NEU 12-19:** UTTB Duathlon angelegt (nur Verbandsquellen). Weiter ohne Organiser-Seite (Websuche 12-19 nur Verbandskalender, keine Distanzen/Gebühren): Wolfurt Duathlon (02.05.), SUPI TRI Rechnitz (29.05., Burgenländ. Triathlonverband), Mistelbacher Aquathlon (06.06. ÖTRV vs 26.06. hdsports).
- **NEU 12-13:** ÖTRV-2027 ohne Datei: 1. Wolfurt Duathlon (02.05.), UTTB Duathlon Schützen am Gebirge (11.04., ✅ 12-19), SUPI TRI Rechnitz (29.05.), Mistelbacher Aquathlon (06.06.), Jogllandloipen Nacht & Winter Triathlon St. Jakob (09.01.), Indoor Triathlon Villach (10.04.) → Organiser-Seiten prüfen, anlegen.
- **DTU-Lückenliste weitgehend erledigt (Check 11-29).** Läufe 11-15 bis 11-27 haben 59 DE-Events aus der DTU-Liste angelegt. `dtu-calendar-diff.mjs` meldet am 11-29 nur noch 2 MISSING: **34. Hofheimer Triathlon (24.07.2027, Hofheim i. UFr.)** → ✅ 11-29 angelegt; Herrenkoog Triathlon (24.07.2027, Website „Folgt") → re-check. Das Skript ignoriert jetzt JTFO-Schulfinals, DM-Dubletten ohne Ort („Köln Triathlon DM Mitteldistanz") und Ausgaben nach der letzten Saison in `SEASONS`. neuseenMAN geklärt: offiziell 28.–30.05.2027 (neuseenman.maximalpuls.com), der DTU-Eintrag 27.05.2028 ist die Folgeausgabe; `neuseenman-ferropolis-2027` stimmt.
- **Nächste Schwerpunkte, da die DTU-Liste leer ist:** Gebühren/Fristen der 59 neuen DTU-Events nachtragen (meist „offen"), ÖTRV-Absage-Scan wieder jeden Lauf (11-23 bis 11-27 ausgelassen), Lückenliste aus der Git-History (gelöschte 2026-Dateien ohne 2027-Datei), hdsports DE/AT, Rad AT/DE.
- **NEU 11-05:** DTU-2027-Lücken ohne Datei und ohne offizielle Veranstalterseite (nur DTU-Eintrag, Websuche ergebnislos): Konstanzer Triathlon (24.04.2027), Zeller-Bäderbau Triathlon Heidenheim (09.05.2027; Veranstalter SV Mergelstetten, 2026 ausverkauft) → Organiser-Seite finden, dann anlegen. rosa200: Seite nennt 25.–26.06.2027, Start ab 06:00 (bereits im Datensatz), keine Gebühr/Distanzen/Limit publiziert.
- **NEU 10-31:** ÖTRV/DTU-Lücken abgearbeitet (7 angelegt, s. Lauf-Summary). Organiserseiten von Langau/Amstetten/Maria Enzersdorf/Parndorf nach 2027-Infos re-checken (entryFee, Deadline). riderman → SILVA NIGRA erledigt 11-01. Kaiserstuhl Cross-Duathlon 2027 re-check.
- **NEU 10-29:** ÖTRV-2027 ohne Datei: Stadttriathlon Amstetten (20.06.), Triathlon Langau (19.06.), Parndorfer Speedworld Supersprint Duathlon (10.05.), Swim Run Maria Enzersdorf (14.03.) → Organiser-Seite prüfen, `-2027` anlegen. DTU-2027 ohne Datei: Kaiserstuhl Cross-Duathlon, Hannover Wasserstadt, Waiblinger, Mühlacker, Eurawasser Trinale, Fürstenwalder Cross-Duathlon (17.04.), Vorpommern Duathlon (02.05.) u.a. (Namensabgleich nötig). challenge-barcelona-2027 (nur „Oktober 2027", confirmed:false) anlegen. ironman-703-st-poelten-2027: ÖTRV zeigt keinen Eintrag, kein offizieller Beleg → gegenprüfen, ggf. confirmed:false. IRONMAN 70.3 Vilamoura unverifiziert. Offen: 3rides-weinstrasse, shades-of-speed (Streckenwerte uneinheitlich), styroica registrationDeadline (Seite nennt 03.09.2026, wohl Tippfehler), erzgebirgstour/heilbronn/viking/kitzbuehel/ostseeman ohne 2027-Details.
- **NEU 10-27:** mussbach-triathlon angelegt (06.06.2027, tv-mussbach.de). Etape du Tour 2027: 11.07., Reg 02.11.2026, Route 22.10. enthüllt (Cluses–Les Saisies laut Medien, offizielle Parcours-Seite nicht lesbar) → anlegen sobald offiziell lesbar (Cluses 46.06/6.58, Gran Fondo). challenge-st-poelten: ÖTRV führt nun IRONMAN 70.3 St. Pölten (Wechsel prüfen). kraigerseetriathlon 2027 ohne Datum; starlim-city-triathlon-wels Domain geblockt; svsee-cross offen. Challenge-Seiten zeigen 2027-Banner → Challenge-Re-check lohnt. Prüfpunkte: bonn-triathlon Distanzen (Startseite 4,2/65/15 passt nicht zu OD/Sprint); dolomitenradrundfahrt „seit 1950“ vs. 1951; pirker-grenzerfahrung region „Sachsen“ wohl falsch + Seite 503; wendelsteinrundfahrt Seite/Bild 403; harzer-radmarathon Datum 25./26.06.2027 uneinheitlich.
- **NEU 10-25 offen:** **mussbach-triathlon-neustadt-weinstrasse-2027** NICHT angelegt — 2026-Datei nur Aggregator-Quelle (triafreunde websiteUrl + kavval-Bild), erst offizielle Veranstalterseite suchen (DTU nennt 06.06.2027). **parndorfer-speedworld-supersprint-duathlon** (ÖTRV 10.05.2027, Burgenland) — keine offizielle Veranstalterseite auffindbar, nur Aggregatoren → anlegen sobald Organiser-Seite gefunden. **etape-du-tour-2027** (letapedutourdefrance.com: 35. Ausgabe **11.07.2027** offiziell, Reg 02.11.2026) — Ort/Route erst nach TdF-2027-Präsentation; lat/lng fehlen → anlegen sobald Host-Stadt bekannt.
- **IRONMAN 2027-Termine noch nicht veröffentlicht (10-11 via ironman.com JSON-LD geprüft — alle zeigen noch ihr 2026-startDate → re-check ab Nov 2026):** 70.3 Gdynia, Kraków, Poznań, Warsaw, Hradec Králové, Poreč, Versailles, Costa Navarino, 5150 Cervia. ✅ 10-23 angelegt: 70.3 Málaga (31.10.2027), 70.3 Cascais + IRONMAN Cascais (23.10.2027). **Neuer Kandidat:** IRONMAN 70.3 Vilamoura-Algarve 03.04.2027 (nur Presse, endurance.biz) → offiziell verifizieren, dann anlegen. **Barcelona-Calella** bleibt confirmed:false (ironman.com zeigt noch 2026-10-04). **NEU 10-11 angelegt:** ironman-703-mamaia-constanta (26.09.2027, erstes IM Rumänien, Reg offen).
- **Challenge Herbst-Rennen 2027:** ✅ **10-25 angelegt** challenge-peguera-mallorca-2027 (16.10.) + challenge-vieux-boucau-2027 (02.–03.10.) — challengefamily.com/races nennt offizielle 2027-Daten. **Weiter offen (nur 2026 auf races-Seite, kein 2027):** Forte Village, Barcelona, Sanremo, Sandefjord → re-check.
- **confirmed:false 2027 (34) — exaktes Datum nachtragen sobald offiziell:** 10-11 alle re-checked, keiner mit offiziellem Exakt-Datum. woerthersee-gravel-race hat jetzt offiziell „April 18, 2027 (subject to final confirmation)" → Datum 04-18 gesetzt, bleibt confirmed:false. Weiter nur provisorisch/Monat: aarau, arheilger-muehlchen, guenzburg-cross, king-of-the-lake, lipperlandtriathlon, stadttriathlon-forchheim, triathlon-basel, zytturm, marmotte-granfondo-alpes, 4× XTERRA (xterraplanet 2027 noch nicht publiziert), allgaeu-gravel-ride-isny, carinthia200-villach, dublin-city, letape-romania/slovenia, quebrantahuesos, rosenheimer-radmarathon, swim-run-swim-laengsee, thermentriathlon-fuerstenfeld, triathlon-kirchbichl, triathlon-weiden, triatlon-kocevje, hansbergland, la-pyreneenne-bagneres, tour-of-pembrokeshire + neu 3rides-gran-fondo-weinstrasse, zugspitz-arena-gravel-triathlon. **ariegeoise-2027:** ariegeoise.com DNS weiter tot (10-11).
- **Rad AT/DE ohne offizielles 2027-Datum (10-11):** tour d'energie Göttingen (Ende Apr), brockenheroes, salt&lake-trail, velowino (Ort unklar), saarschleifen, nockbike, löwensteiner-berge, Rhön 300, Rennsteigride, Alb Extrem, Albstadt-Bike-Marathon, Hegau Gravel, Glemmride, OÖ Classics, Granitmarathon, Race Around Niederösterreich (nur 2peak-Guess), Pyramidenkogel Hero (Verdacht: evtl. Turmlauf, nicht Radrennen) — re-check Nov 2026–Feb 2027. **brezel-race NEU 10-11 angelegt** (19.09.2027, confirmed).
- **Rad EU ohne offizielles 2027-Datum:** TOUR Transalp (20.–26.06.2027 fix, Startort offen), Etape du Tour (**11.07.2027 jetzt offiziell**, aber Host-Stadt/Route erst nach TdF-2027-Präsentation → anlegen sobald Ort bekannt, s. „NEU 10-25 offen"), Haute Route Alps (keine Termine), Il Lombardia GF (Gimondi, kein 2027-Datum), The River Gravel (Bouillon BE), Les 3 Ballons (Ronchamp, Vosges), Portes du Soleil Rad (Champéry CH, ~20.06.2027 unbestätigt), GFNY Europe (Villard-de-Lans ~Mai, Grand Ballon/Vaujany/Orcières/Uppsala kein Datum). **3rides-gran-fondo-weinstrasse NEU 10-11** (confirmed:false, 10.04.).
- **Tri AT/DE/EU ohne 2027-Datum:** DTU-Kalender zeigt 2027 nur bis ~20.06 (rolling) → Herbst-2027 nächsten Lauf re-scannen. Offen: Swim and Run TV1848 Coburg (06.03.2027 DTU, Aquathlon, keine Veranstalterseite/Distanzen), Wolfsburger Crossduathlon (07.03.2027 DTU vs 28.02 hdsports, keine offizielle Seite), Grafman MD (GB, ATW-Seite CAPTCHA), Setubal (PT)/Ayia Napa (CY)/Obernai (FR)/Roadford Lake (GB). **AT-Tri re-check:** ✅ **10-25 via ÖTRV-2027 angelegt:** xterra-austria, jannersee-triathlon, schwarzataler-triathlon, poettschinger-aquathlon, ferlach-aquathlon, aquathlon-fuerstenfeld, crossduathlon-steyrling, stadttriathlon-knittelfeld + 5 neu (ober-grafendorfer-triathlon, hubiman, tri-x-aquathlon-kufstein, luschnouar-ironmaennli, europe-triathlon-championships-kitzbuehel). **Weiter offen (ÖTRV noch ohne 2027 / nur 2026):** challenge-st-poelten (zuerst!), steiraman, kraigerseetriathlon, suedkaerntner, svsee-cross, starlim-city-triathlon-wels. **NEU 10-11 angelegt:** keltenman, o-see-triathlon-uelzen, spreewald-duathlon-vetschau, vierlanden-triathlon-hamburg, infinitri-113-peniscola, zugspitz-arena-gravel-triathlon (false).
- **2027-Enrichment:** `registrationUrl` nachtragen sobald Anmeldung öffnet; elevationGainM nur wo offiziell publiziert (fast nie — in GPX/Bildern); **ALLE IRONMAN-imageUrls 403-hotlinkgeblockt** (34 richtige og:images gefunden, keine ladbar) → imageUrl bleibt bei IRONMAN offen. JS-SPA ohne og:image (dreilaendergiro, bodensee-radmarathon, neusiedlersee, wachau, allgaeu-gravel-ride, marcialonga, munich-triathlon, slovakman, ostseeman u.a.) → imageUrl offen.
- **Keine 2027-Ausgabe:** kraichgauman-crossduathlon (letzte 2026), fichkona (2028), montafon-m3, bayrisch-lettn, rügenchallenge; Backwaterman SwimRun (eingestellt, s. BLACKLIST).

### QUELLEN-STAND (zuletzt geprüft — ALLE Quellen jeden Lauf durchsuchen)
| Quelle | zuletzt |
|---|---|
| triathlon-austria.at/de/service-termine (ÖTRV; `?year=2027`) | 2026-12-29 (nur bekannte Absage) / 2026-12-27 (nur bekannte Absage) / 2026-12-25 (nur bekannte Absage) / 2026-12-19 (nur bekannte Absage) / 2026-12-17 (nur bekannte Absage) / 2026-12-13 (Seite 1, nur bekannte Absage) / 2026-12-11 (nur bekannte Absage Bad Radkersburg) / 2026-12-05 (1× ABGESAGT: Ultra Triathlon Bad Radkersburg) / 2026-11-29 (keine ABGESAGT) / 2026-11-13 (keine ABGESAGT) / 2026-11-11 (keine ABGESAGT) / 2026-11-09 (keine ABGESAGT) / 2026-11-07 (keine ABGESAGT) / 2026-11-03 (keine ABGESAGT) / 2026-11-01 (Seite 1, keine ABGESAGT) / 2026-10-29 (4 Seiten, keine ABGESAGT) / 10-25 (2027-Liste durchgegangen, keine „ABGESAGT"; 8 Roll-forwards + 5 neu AT angelegt) |
| triathlondeutschland.de / dtu-kalender.de | 2026-12-29 (diff, 3 MISSING, Königsbrunn angelegt) / 2026-12-27 (diff, 2 MISSING unverändert) / 2026-12-25 (diff, 2 MISSING Herrenkoog+Finals offen) / 2026-12-21 (diff, 3 MISSING, AHORN angelegt; Herrenkoog+Finals offen) / 2026-12-19 (diff, 3 MISSING, Lemming angelegt; Herrenkoog+Finals offen) / 2026-12-17 (diff, 6 MISSING, 4 angelegt) / 2026-12-15 (diff, 4 MISSING, 2 angelegt) / 2026-12-13 (diff, 3 MISSING, Linden angelegt) / 2026-12-11 (diff, 4 MISSING, 2 angelegt; Herrenkoog+Finals offen) / 2026-12-09 (diff, 5 MISSING, 3 angelegt) / 2026-12-07 (diff, 8 MISSING, 6 angelegt; Herrenkoog+Finals offen) / 2026-12-05 (diff, 8 MISSING, 6 angelegt) / 2026-12-03 (dtu-calendar-diff.mjs, 4 MISSING, 2 angelegt) / 2026-11-29 (dtu-calendar-diff.mjs, 2 MISSING, Hofheim angelegt) / 2026-11-27 (dtu-calendar-diff.mjs, 12 MISSING, 7 angelegt) / 2026-11-23 (dtu-calendar-diff.mjs, 21 MISSING, 8 angelegt) / 2026-11-21 (dtu-calendar-diff.mjs, 25 MISSING, 8 angelegt) / 2026-11-19 (dtu-calendar-diff.mjs, 31 MISSING, 9 angelegt) / 2026-11-17 (dtu-calendar-diff.mjs, 35 MISSING, 8 angelegt) / 2026-11-13 (Seite lieferte nur 2021-Einträge, kein Scan möglich) / 2026-11-11 (Seite 0, keine Absagen) / 2026-11-09 (Seiten 0-2, keine Absagen) / 2026-11-07 (Seite 0, keine Absagen; Konstanz/Heidenheim weiter nur DTU → BACKLOG) / 2026-11-05 (Seite 0 ab 05.11., keine Absagen; Lücken Konstanz, Heidenheim → BACKLOG) / 2026-10-29 (ab 30.10.2026, keine Absagen) / 10-25 (2027 geprüft; mussbach als Lücke erkannt — offizielle Seite fehlt, BACKLOG) |
| ironman.com | 2026-10-29 (weiter 403) / 10-27 (geblockt, erneut 403; Stand 10-25: 70.3-Euro-Rennen weiter ohne offiz. 2027-Datum → BACKLOG; alcudia-mallorca Tiefenfelder Site-down) |
| challengefamily.com/races + Race-Sites | 2026-10-29 (Forte Village 24.10.2027 offiziell, Barcelona nur Okt, Sanremo/St. Pölten kein 2027) / 10-25 (peguera-mallorca + vieux-boucau 2027-Daten offiziell → angelegt; Forte Village/Barcelona/Sanremo/Sandefjord noch kein 2027) |
| k226.com/events/events.aspx | 2026-10-25 (Discovery; keine neuen confirmten Kandidaten) |
| cycloworld.cc/de/kalender-de | 2026-10-25 (Discovery; Bestand bereits vollständig, 2027-Daten auto-gerollt=spekulativ) |
| hdsports.at/rad + hdsports.at/triathlonkalender (paginiert) | 2026-10-25 (2027 „nicht fixiert"/auto-gerollt; nur Col d'Allrath offen, marginal, nicht angelegt) |
| UCI Gran Fondo World Series | 2026-10-25 (2027-Qualifier-Liste; DE/CZ/HR/CY bereits vorhanden, nichts Neues) |
| GFNY / L'Étape-Serie / Classics (RCS, Marmotte, Haute Route) | 2026-10-25 (Etape du Tour 2027 jetzt 11.07. offiziell — Ort offen, BACKLOG; sonst keine neuen Termine) |
| Fokus-Veranstalterseiten (Tiefenfeld-Enrichment 16 Events) | 2026-10-25 (offizielle Distances/Fee/Deadline/StartTime/Limit; alle imageUrls per curl 200 geprüft) |
> Nicht erreichbar/geblockt 10-25: ironman.com (403 WebFetch + Hotlink), grenzerfahrung.vcc-pirk.de (503), harz-radmarathon.de (WordPress PHP-500), parndorfer-speedworld-duathlon (keine offizielle Seite auffindbar).

---

## Lauf 2026-12-29 — Kurzlauf: 1 DTU-Neuanlage
DTU-Diff: 3 MISSING (neu: 2. triathlon.de CUP Königsbrunn 19.09.2027) → angelegt (Ilsesee, Bayerische MD-Meisterschaft; SC Königsbrunn + triathlon.de bestätigen Termin, Anmeldung ab 01.01.2027 12 Uhr, Gebühr/Limit offen). Herrenkoog + Finals Stuttgart (Elite-DM) weiter offen/nicht angelegt. ÖTRV-2027: nur bekannte Absage. Fokus-Set 20/20 unverändert (kept 20). Discovery-Quellen nicht gescannt, Mindestziel 8 nicht erreicht. Build grün (631 Seiten).

## Lauf 2026-12-27 — Kurzlauf: keine Neuanlagen
DTU-Diff: 2 MISSING unverändert (Herrenkoog 24.07., Die Finals Stuttgart = Elite-DM); Websuche zu Herrenkoog ohne Organiser-Seite. ÖTRV-2027: nur bekannte Absage Bad Radkersburg; Wolfurt Duathlon (02.05.), SUPI TRI Rechnitz (29.05.), Mistelbacher Aquathlon (06.06.) weiter gelistet, aber ohne Organiser-Seite im BACKLOG. Fokus-Set 20/20 unverändert (kept 20). Discovery-Quellen nicht gescannt, Mindestziel 8 nicht erreicht.

## Lauf 2026-12-25 — Kurzlauf: keine Neuanlagen
DTU-Diff: 2 MISSING (Herrenkoog 24.07., Die Finals Stuttgart = Elite-DM) beide unverändert offen, keine Organiser-Seite. ÖTRV-2027: nur bekannte Absage Bad Radkersburg. Fokus-Set 20/20 unverändert (kept 20). Discovery-Quellen nicht gescannt, Mindestziel 8 nicht erreicht. Build grün.

## Lauf 2026-12-23 — Kurzlauf: 1 DTU-Neuanlage
DTU-Diff: 3 MISSING → Schlammschlacht Osterburg angelegt (06.03.2027, Crossduathlon, DTU-Daten); Herrenkoog offen; Finals Stuttgart (Elite-DM) übersprungen. Fokus-Set unverändert (20/20, kept 20).

## Lauf 2026-12-21 — Kurzlauf: 1 DTU-Neuanlage

Fokus-Set 20/20 unverändert (DE 13, AT 7), alle mit Tiefenfeldern. `dtu-calendar-diff.mjs`: 3 MISSING → 12. AHORN Berghotel Swim & Run Friedrichroda 28.02.2027 angelegt (triathlon-friedrichroda.de: Gebühren, Meldeschluss 21.02., Limit 150). Herrenkoog + Die Finals offen; Wolfurt Duathlon ohne Organiser-Seite. ÖTRV- und Discovery-Quellen nicht gescannt, Mindestziel 8 nicht erreicht. Build grün (629 Seiten).

## Lauf 2026-12-19 — Kurzlauf: 2 Neuanlagen

Fokus-Set 20/20 unverändert (kept 20). DTU-Diff: 3 MISSING → Lemming Swim and Run Karlsruhe 25.04.2027 angelegt (lemming-swim-and-run.de, Anmeldung ab 24.01.); Herrenkoog + Finals offen. ÖTRV-2027: nur bekannte Absage. UTTB Duathlon 11.04.2027 aus Verbandskalendern angelegt. Wolfurt/SUPI TRI/Mistelbach mangels Organiser-Seite im BACKLOG. Discovery-Quellen nicht gescannt, Mindestziel 8 nicht erreicht. Build grün (628 Seiten).

---

## Lauf 2026-12-17 — Kurzlauf: 4 DTU-Neuanlagen

Fokus-Set 20/20 unverändert (DE 13, AT 7). `dtu-calendar-diff.mjs`: 6 MISSING → 4 angelegt: 29. Neroman Wiesbaden 08.05.2027 (lcolympia.de bestätigt „geplanter Termin", Anmeldung ab 01.02.2027), 24. Oelder Triathlon 29.05.2027, 39. Aischgrund TRIathlon 29.08.2027, naturafit Triathlon Höchstadt 19.09.2027 (alle drei nur DTU-Daten, Vereinsseiten zeigen noch 2026; Gebühren offen, lat/lng Ortsmitte). Nicht angelegt: Herrenkoog, Die Finals Stuttgart. ÖTRV-2027-Scan: nur bekannte Absage Bad Radkersburg. Discovery-Quellen nicht gescannt, Mindestziel 8 nicht erreicht. Build grün (626 Seiten).
