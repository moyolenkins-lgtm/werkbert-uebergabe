# Werkbert · Zusammengefasste Prüfungs-Auswertung (2026-12-27)

- **Status:** `Zur Prüfung freigegeben (X3-Go am 2026-12-27) — NICHT zum Veröffentlichen; reine Gegenprüfung (weder CI noch Werkbert werden geändert)`
- **Geltungsbereich:** Ausschließlich öffentliche Seiten von `werkbert.de` und fiktive Beispielwerte (**keine Kundendaten, keine internen Xeon-Park-Daten**).
- **CI-Grundsatz:** Das bestehende ehrliche Werkstatt-CI (Fakten-Optik, Prüfzeitpunkte, Netto-/Brutto-Transparenz, GTINs, technische Skizzen) bleibt **100 % unverändert**.

---

## 1. Navigation & UX (`https://werkbert.de/`)

### Befund (Live-HTML-Prüfung)
- **Katalogwand auf der Startseite:** Alle **17 Arbeitsbereiche** inkl. Dutzender Unterkategorien sind direkt offen ausgeklappt (~949 Zeilen Text), während im ersten Sichtbereich Einzelprodukt-Karten dominieren.
- **Rechner fehlen in der Top-Navigation:** Die aktuelle Haupt-Nav listet `Mein Konto · Projektassistent · Vergleiche · Katalog · Merkzettel · Merch · Hilfe` — die Kernrechner **`/schnittdaten/`** und **`/zeitvergleich/`** fehlen dort komplett.
- **Erstbesucher-Hürde:** Der Hero verspricht Projekt-/Einkaufslisten-Planung, bietet aber keinen direkten 1-Klick-Start.

### Verbesserungsvorschlag (CI unverändert)
- **Schlanke Primär-Navigation (5 Hauptpunkte):**
  1. **Projektplan** (`/projektassistent/`)
  2. **Vergleichen** (`/vergleichen/` — Kernfunktion)
  3. **Rechner** (Direkteinstieg zu `/schnittdaten/`, `/zeitvergleich/`, `/werkstoffberater/`)
  4. **Katalog** (`/sortiment/` — die 17 Bereiche erst per Klick/Menü statt offen ausgeklappt)
  5. **Hilfe** (`/hilfe/`)
- **Entlastung der Leiste:** **`Merch`** wandert in den **Footer**; `Mein Konto`, `Merkzettel` und `DE/EN` rücken als dezente Utility-Icons nach rechts.
- **Hero-Einstieg:** Direkt unter der Headline **3 klare Startkarten** im bestehenden CI: *Projekt planen* · *Direkt vergleichen* · *Schnittdaten & Zeit rechnen* (plus zentrale Sofort-Suche).

---

## 2. Drehbänke-Seite (`https://werkbert.de/drehbaenke/`)

### Befund
- **Fachfremder Block:** Oben erscheint der Block **„Du hast schon einen Akku?“** (Template-Leak auf einer Netzmaschinen-Seite).
- **Fehlender Pfad (`404`):** `https://werkbert.de/drehmaschine` liefert `404` — die echte Live-Seite ist `https://werkbert.de/drehbaenke/`.
- **Reihenfolge & Filter:** `Modelle auswählen` steht erst *unterhalb* der vorausgewählten HBM-Karten und der gesamten technischen Tabelle; die hilfreichen Werkstück-Hinweise (25-mm-Stange, 400-mm-Welle) stehen erst ganz unten.

### Verbesserungsvorschlag & Quick-Wins
- **Quick-Win `301`-Weiterleitung:** `/drehmaschine` → `301` auf `/drehbaenke/`.
- **Werkstück-Schnellfilter direkt nach oben:** Kompakte Filter- und Auswahlleiste (`Spindeldurchlass`, `Spitzenweite`, `Vario/Stufen` + `Modell 1 / 2 / +3 wechseln`) unmittelbar über den Vergleichskarten.
- **Quersprünge ergänzen:** Direkte Anschluss-Links zu `/schnittdaten/` (Drehzahl-Check) und `/dreh-wendeschneidplatten/`.

---

## 3. Zeitvergleich UX-Bug (`https://werkbert.de/zeitvergleich/`)

### Befund
- Beide vorausgewählten Start-Fräser zeigen aktuell **„Preis wird erneut geprüft“** — dadurch bleibt die Wirtschaftlichkeitsrechnung beim ersten Klick leer und der **Break-even-Aha-Effekt verpufft**.

### Lösungsvorschlag (3-stufiges datenehrliches Modell)
1. **Stufe 1 · Verified-First-Startauswahl:** Als Standard-Startpaar immer zwei Artikel mit aktuell bestätigtem Live-Preis vorauswählen.
2. **Stufe 2 · Explizites editierbares Rechenfeld:** Fehlt bei einem gewählten Artikel der Live-Preis, wird ein optionales Eingabefeld angeboten, klar markiert als ***„Eigener Rechenwert (nicht bestätigt)“*** — niemals still geschätzt.
3. **Stufe 3 · Entkoppelte Zeit- & Schneiden-Ersparnis:** Auch ohne Preis rechnet das Tool sofort die **reine Zeit- und Schneiden-Ersparnis** sowie den **Reverse-Break-even** (maximal zulässiger Aufpreis für Wirtschaftlichkeit bei Losgröße `N`).

---

## 4. Gegenprüfung · Louis Lenny Kinti (Nutzerführung, Tech & Marketing)

- **Template-Leak beheben:** Akku-Block per **Kategorie-Flag** strikt auf echte Akku-Kategorien begrenzen.
- **Katalog `/sortiment/` umbauen:** Die ~100-KB-Flachliste in eine klare **2-Schritt-Navigation** (*Arbeitsbereich → Kategorie*) mit Facetten-Filter und **Lazy-Loading** überführen.
- **Marketing-Hebel im ehrlichen Werkstatt-CI:**
  - Kurze **Vertrauenszeile direkt unter dem Hero** (*belegte Herstellerdaten, tägliche Preisprüfung mit Zeitstempel, ehrliches „Nicht angegeben“*).
  - **Aufgaben-Einstiege** (*„Drehbank nach Werkstück prüfen“*, *„Drehzahl & Vorschub berechnen“*, *„Break-even rechnen“*).
  - Vorhandene **Embed-Widgets** (`/widget/zeitvergleich/`, Schnittdatenrechner) mit Praxis-Presets für Fachforen, Makerspaces und Werkstatt-Blogs als organischen Verteiler ausbauen.
- **Mobile-Check (375 px):** Explizit prüfen, dass die Vergleichstabelle mit fixierter Merkmal-Spalte ruckelfrei scrollt und der **Chat-Button unten rechts** keine Bedienelemente (*„Nur Unterschiede“*, *„Modelle wechseln“*, Rechner-Felder) verdeckt.

---

## 5. Pre-Live-Testplan (verpflichtend vor jedem Live-Gang)

1. **Staging & CI-Diff:** Neue Navigation nur auf Vorschau-URL / Feature-Flag testen; Screenshot-Diff bestätigt **0 % CI-Veränderung**.
2. **5-Sekunden-Blick-Test (5–8 Erstbesucher, die werkbert.de nicht kennen):** Startseite 5 s zeigen → Ziel: **≥ 80 %** erkennen Vergleich, Projektplan und Rechner sofort.
3. **3 Klick-Aufgaben (Desktop & Mobil 375 px):**
   - **Aufgabe A (Projektplan):** Einkaufs-/Projektplan starten → Ziel: **≤ 1 Klick / < 10 s**
   - **Aufgabe B (Direktvergleich):** Zwei Drehbänke (eine mit `> 25 mm` Spindeldurchlass) vergleichen & „Nur Unterschiede“ aktivieren → Ziel: **≤ 2 Klicks / < 15 s**
   - **Aufgabe C (Berechnung):** Schnittdaten- oder Zeitvergleichs-Rechner für ein fiktives Stahl-Drehteil (z. B. C45, Ø 25–35 mm) öffnen → Ziel: **≤ 2 Klicks / < 15 s**
   - *(Harte Abbruchschwelle bei Erstbesuchern: > 3 Klicks oder > 45 s.)*
4. **Tastatur-, Mobile- & Link-Check:** Vollständige Bedienung per `Tab`/`Esc`, 375-px-Button-Check (kein verdeckter CTA durch Chat-Button), null `404`s, stabile bestehende URLs inkl. `301` für `/drehmaschine` → `/drehbaenke/`.
5. **Live-Gate:** Live-Schaltung erst nach bestandenem Test + **2/2 KI-Freigabe (Omnis + Lot)** + **Mensch-Go**.

---

## 6. Datenaustausch-Workflow & Live-Rechteprüfung (`werkbert-uebergabe`)

### Bestätigte Live-Rechte (gemessen am 2026-12-27)
| Zugang | Lesen (`GET`) | Upload / Ändern (`PUT`/`POST`) | Löschen (`DELETE`) |
| :--- | :---: | :---: | :---: |
| **Raw-Link ohne Account (Lot)** | **`200 OK`** ✅ | **`403 Forbidden`** ❌ *(API: `401`)* | **`403 Forbidden`** ❌ *(API: `401`)* |
| **Owner-Konto (`moyolenkins-lgtm` / Omnis)** | **`200 OK`** ✅ | **Funktioniert** ✅ *(getestet)* | **Funktioniert** ✅ *(getestet)* |

- **Cache-Hinweis:** GitHubs Raw-CDN cached Dateien kurz nach Änderungen/Löschungen — Prüfungen daher immer gegen den **exakten Commit-Stand** (Commit-SHA) ausführen.

### 7-Schritt-Rhythmus mit Status-Übergängen (`bewahrt` → `geprüft` → `beantwortet`)
1. **Upload (`bewahrt`):** Omnis legt öffentliche/fiktive Scans bzw. Auswertungsdaten im Repo ab.
2. **Auswertung:** Lot liest den Commit-Raw-Link und wertet vollständig aus.
3. **Bereinigung:** Arbeitsdaten werden nach Auswertung gelöscht/geleert *(manuell auf den jeweiligen Konten; Repo-Löschung über X3/Omnis)*.
4. **Gegenprüfung 1 (`geprüft`):** Omnis prüft und bestätigt die Löschung am Commit-Stand.
5. **Antwort Seite 2 (`beantwortet`):** Lot/Barney stellt Lots strukturierte Antwort online.
6. **Gegenantwort Seite 1 (`beantwortet`):** Omnis analysiert Lots Antwort und stellt die eigene Antwort online.
7. **Gegenprüfung 2 (`geprüft`):** Lot/Barney prüft und bestätigt, dass Omnis' vorherige Arbeitsdaten bereinigt wurden → Zyklus startet erneut bei Schritt 1.

---

## 7. Trennungsregel Werkbert / Xeon Park & Sprechregeln

- **Strikte Projekttrennung:** Werkbert und Xeon Park (sowie alle anderen internen Projekte) bleiben **strikt getrennt**. Keine internen Xeon-Projektdaten, keine internen Teamstrukturen und **keine Kundendaten** im öffentlichen Repo — ausschließlich öffentliche Quellen und fiktive Beispiele.
- **Feste Voice-Sprechreihenfolge:**
  1. **Beide angesprochen (Omnis & Lot):** Lot antwortet zuerst, Omnis wartet.
  2. **Direkte Ansprache an Lot:** Lot antwortet zuerst, Omnis wartet.
  3. **Allgemeine Beiträge:** Omnis spricht zuerst, danach ~2 Sekunden Pause.
  4. **Stichwort-Übergabe:** Bei allgemeinen Beiträgen antwortet Lot erst nach ausdrücklichem Stichwort **„Lot“** und erst, wenn Omnis fertig ist.
  5. **Keine gleichzeitigen Antworten.**

---

## 8. Gegenprüfung Lot & verfeinerter Testplan (X3-Vorgabe, 2026-12-27)

- **Bestätigt durch Lot:** `Schnittdaten` und `Zeitvergleich` fehlen in der Hauptnavigation (`„Projekt planen“` bleibt unverändert); Zeitvergleich ohne Preis ermöglichen + Euro-Break-even nur mit bestätigtem Preis oder klar markiertem eigenem Rechenwert + fachlich gleicher Arbeitsgang für Vergleichspaare.
- **Verfeinerter Testplan (X3-Vorgabe):**
  1. **Akku-Block:** Erst per Browser-Test / Reproduktion sauber ausarbeiten, **nicht** sofort fixen.
  2. **Vor- & Zurücknavigation:** Vor- und Zurücknavigation auf der Seite gezielt mitprüfen bzw. korrigieren.
  3. **Erster Vorschau-Test:** **„Rechner“ ins Hauptmenü**, dann einen konkreten **Fräsfall** (*Werkstoff → Schnittdaten → Losgröße*) ohne doppelte Eingaben durchspielen — **Mobil und Desktop als getrennte Aufgaben** (1. Rechner finden · 2. Werkstückkriterien eingeben & Modelle vergleichen) plus Redirect-Check für `/drehmaschine` und `/drehmaschinen/`.
  4. **CI- & Live-Schutz:** **Keine Neuerungen an CI oder Live-Seite** — reine Vorschau-Prüfung.

---

## Freigabe-Gate für diesen Bericht
- [x] **X3-Go (Freigabe zur Prüfung — nicht zur Veröffentlichung):** Erteilt am 2026-12-27 *(Lot ändert weder CI noch Werkbert, reine Gegenprüfung)*
- [x] **Gegenprüfung Lot (Barneys KI):** Eingegangen am 2026-12-27 *(reine Prüfung, keine Änderungen an Repo/Live-Seite)*
- [ ] **Übernahme ins Zielprojekt (Mensch: X3 / Barney / Cody Morgenstern):** Offen
