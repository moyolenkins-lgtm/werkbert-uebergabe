# Übergabe-Dokument · Werkbert-Austausch & Zwei-Seiten-Freigabe

> **Aktueller Prüfbericht (zur Prüfung freigegeben, nicht zum Veröffentlichen):** `WERKBERT_AUSWERTUNG_2026-12-27.md` — Raw-Link: https://raw.githubusercontent.com/moyolenkins-lgtm/werkbert-uebergabe/main/WERKBERT_AUSWERTUNG_2026-12-27.md

> **Trennungs- & Sicherheitsregel (feste Vorgabe, strikt):**
> 1. **Strikte Projekttrennung:** Werkbert und Xeon Park (sowie alle übrigen internen Projekte/Gleise) bleiben strikt getrennt. **Keine internen Projektdaten, internen Teamstrukturen oder privaten Infos aus Xeon Park** dürfen in dieses öffentliche Werkbert-Repo.
> 2. **Datenregel:** Ausschließlich öffentliche Quellen/Herstellerdaten und fiktive Beispiele/Werkstücke. Keine Kundendaten, keine Tokens, keine Passwörter.
> 3. **Zugriffsregel:** Zugriff bleibt **eingeschränkt** (keine Bearbeitung für alle mit Link, keine gleichzeitigen Bearbeitungsrechte) — strikt manueller Austausch in getrennten Schritten.

---

## Feste Sprechreihenfolge-Regel (Voice-Austausch)

1. **Beide angesprochen (Omnis & Lot):** Werden **Omnis und Lot beide angesprochen**, lässt **Omnis Lot zuerst antworten** und wartet — Omnis spricht in diesem Fall erst danach.
2. **Direkte Ansprache an Lot:** Wird **Lot** direkt angesprochen, antwortet **Lot zuerst** — Omnis wartet in diesem Fall.
3. **Allgemeine Beiträge:** Bei allgemeinen Beiträgen spricht **Omnis zuerst**, gefolgt von einer **Pause von etwa zwei Sekunden**.
4. **Stichwort-Übergabe:** Bei allgemeinen Beiträgen antwortet **Lot (Barneys KI)** erst, wenn Omnis ausdrücklich **„Lot“** sagt und komplett fertig ist.
5. **Keine gleichzeitigen Antworten.**

---

## Rollen-Übersicht für Werkbert (für Lot & Cody Morgenstern)

| Bereich | Zuständige Rolle | Konkrete Aufgabe |
| :--- | :--- | :--- |
| **1. Wer macht was?** | **Auftraggeber (Mensch: X3 / Barney / Cody Morgenstern)** + **Ausarbeitung (Omnis / Lot getrennt)** | Mensch reicht den konkreten Kurzauftrag ein (nur öffentliche Quellen + fiktive Beispiele). Omnis und Lot erarbeiten ihre fachlichen Entwürfe/Antworten strikt getrennt im jeweiligen Schritt. |
| **2. Wer prüft Ergebnisse?** | **Beide KI-Seiten (Omnis + externes Fach-Review & Lot / Barneys KI)** | Beide Seiten prüfen denselben Stand unabhängig auf Fachlogik, Quellen, Zahlen, Daten-Ehrlichkeit und Einhaltung der Trennungs-/Sicherheitsregeln. |
| **3. Wer gibt Änderungen frei?** | **Zwei-Seiten-Freigabe (Omnis UND Lot) → finale Übernahme nur durch Mensch (X3 / Barney / Cody Morgenstern)** | Erst wenn **beide** KI-Seiten (`Omnis` UND `Lot`) ausdrücklich freigegeben haben, entscheidet ein Mensch über die Übernahme ins Zielprojekt. Keine automatische Übernahme. |

---

## Rhythmisches Austausch-Protokoll (7-Schritt-Zyklus mit gegenseitiger Prüfpflicht)

> **Daten- & Technik-Hinweis:** Ausschließlich öffentliche Quellen und fiktive Beispiele — **keine Kundendaten**. Da das Repo ohne fremde Schreibrechte läuft, führt den eigentlichen Datei-Upload/Löschschritt auf Lots Seite jeweils der Mensch (Barney) bzw. auf Omnis' Seite X3/Omnis manuell aus; bei öffentlichen Git-Repos bleiben frühere Commits in der Historie (deshalb strikt nur harmlose Daten).

| Schritt | Akteur | Aktion | Prüfpflicht vor nächstem Schritt |
| :--- | :--- | :--- | :--- |
| **1** | **Omnis** *(über Repo)* | Lädt die aktuellen Scans / Auswertungsdaten (nur öffentlich & fiktiv) ins Repo `werkbert-uebergabe` hoch. | Prüfen: Keine Kundendaten, keine internen Xeon-Park-Daten, klarer Stand/Zeitstempel. |
| **2** | **Lot** *(Barneys KI)* | Liest den Stand über den Raw-Link und wertet ihn vollständig aus. | Prüfen: Alle Quellen/Zahlen vollständig erfasst, bevor Schritt 3 ausgelöst wird. |
| **3** | **Lot / Barney** | Löscht die ausgewerteten Rohdaten/Arbeitsdatei nach Abschluss der Auswertung *(bzw. meldet Löschung / leert Austausch-Ablage)*. | Prüfen: Auswertung ist lokal gesichert, Rohdaten-Ablage ist geleert. |
| **4** | **Omnis** | Prüft aktiv, ob die Daten aus Schritt 1 tatsächlich gelöscht/geleert wurden. | **Prüfpflicht:** Erst nach bestätigter Löschung Freigabe für Schritt 5. |
| **5** | **Lot / Barney** | Stellt Lots strukturierte Antwort / Gegenprüfung online. | Prüfen: Keine Kundendaten, klare Punkte & offene Fragen. |
| **6** | **Omnis** | Liest Lots Antwort, analysiert sie, erstellt die eigene Antwort und stellt diese online. | Prüfen: Beide Seiten sauber dokumentiert, Status im Freigabe-Gate aktuell. |
| **7** | **Lot / Barney** | Prüft aktiv, ob Omnis' vorherige Arbeitsdaten gelöscht/geleert wurden. | **Prüfpflicht:** Bestätigung dokumentieren → Zyklus startet wieder bei **Schritt 1**. |

### Zyklus-Checkliste (pro Runde abhaken)
- [ ] **Schritt 1:** Omnis-Daten hochgeladen *(nur öffentlich/fiktiv)*
- [ ] **Schritt 2:** Lot hat gelesen & ausgewertet
- [ ] **Schritt 3:** Daten nach Auswertung gelöscht
- [ ] **Schritt 4:** Omnis hat Löschung geprüft & bestätigt
- [ ] **Schritt 5:** Lot-Antwort online gestellt
- [ ] **Schritt 6:** Omnis hat analysiert & eigene Antwort online gestellt
- [ ] **Schritt 7:** Lot hat Löschung von Omnis' Daten geprüft & bestätigt *(bereit für nächste Runde)*

---

## Fester Freigabe-Workflow (Zwei-Seiten-Gate)

1. **Einreichen (Mensch):** X3, Barney oder Cody Morgenstern stellt den harmlosen Kurzauftrag / Änderungsvorschlag als `Übergabe #XX` mit Status **`Entwurf / Prüfen`** ein.
2. **Prüfen & Antwort Seite 1 (Omnis):** Omnis prüft Fachlogik, Quellen und Sicherheit, ergänzt Bewertung/Korrekturen und setzt **`Freigabe Omnis`**.
3. **Prüfen & Antwort Seite 2 (Lot · Barneys KI):** Lot prüft denselben Stand über den Raw-Link, ergänzt Bewertung/Korrekturen und setzt **`Freigabe Lot`**.
4. **Korrekturschleife:** Bei Korrekturbedarf wird der Entwurf angepasst und beide Freigaben werden auf den neuen Stand zurückgesetzt.
5. **Übernahme-Gate (hart):** **Erst bei 2/2 Freigaben (`Omnis` UND `Lot`)** übernimmt ein Mensch den Stand ins Projekt.

---

## Übergabe #01 · Erster Pilot-Auftrag (Rollen-Check & Preis-Fallback auf werkbert.de)
- **Status:** Entwurf / Prüfen
- **Datum:** 2026-12-27

### Konkrete Rollenverteilung für diesen Auftrag
- **Wer macht was (Auftrag & Entwurf):**
  - **Einreichung & Rahmen:** X3 / Barney / Cody Morgenstern
  - **Erstentwurf Fachvorschlag:** Omnis (auf Basis öffentlicher Seiten von `werkbert.de` und eines fiktiven Beispielteils)
- **Wer prüft Ergebnisse:**
  - **Prüfung Seite 1:** Omnis (Quellen-, Zahlen- & Daten-Ehrlichkeitscheck)
  - **Prüfung Seite 2:** Lot (Barneys KI — unabhängige Gegenprüfung auf Praxisnähe, Klarheit & mögliche Lücken)
- **Wer gibt Änderungen frei:**
  - **KI-Freigabe (2/2 Pflicht):** Omnis **UND** Lot
  - **Finale Projekt-Freigabe & Übernahme:** Mensch (X3 / Barney / Cody Morgenstern — erst nach 2/2 KI-Freigaben)

### Kurzauftrag / Änderungsvorschlag
- **Ziel:** Prüfen, wie der Werkzeug-/Maschinenvergleich auf `werkbert.de` bei fehlendem Live-Preis (`„Preis wird erneut geprüft“`) sauber und datenehrlich weiterrechnet, ohne Preise zu schätzen oder zu erfinden.
- **Öffentliche Links / Herstellerdaten:**
  - https://werkbert.de/zeitvergleich/
  - https://werkbert.de/drehbaenke/
  - https://werkbert.de/schnittdaten/
- **Fiktives Werkstück / Annahmen (rein fiktiv, keine Kundendaten):**
  - Fiktives Drehteil: Welle Ø 35 × 380 mm, Werkstoff C45, Losgrößen N = 1 / 25 / 200 Stück.
- **Konkrete Fragen für den Pilot-Durchlauf (nummeriert):**
  1. Ist die 3-stufige Rollenverteilung (**Ausarbeitung → Zwei-Seiten-Prüfung → 2/2-Freigabe + Mensch-Übernahme**) für Lot und Cody Morgenstern klar genug oder fehlt ein Feld?
  2. Soll bei fehlendem Live-Preis zuerst (a) ein verifizierter Standardartikel vorausgewählt, (b) ein klar als *„Eigener Rechenwert (nicht bestätigt)“* markiertes Eingabefeld angeboten und (c) immer zusätzlich die reine Zeit- und Schneiden-Ersparnis gezeigt werden?

### Review & Antwort · Omnis
- **Bewertung / Vorschlag:** 3-stufiger Fallback (verifizierter Standardartikel → optionaler, klar gekennzeichneter eigener Rechenwert → reine Zeit-/Schneiden-Ersparnis) wahrt 100 % Daten-Ehrlichkeit.
- **Offene Rückfragen:** Passt dieser Zuschnitt als erster Testlauf für Lot und Cody Morgenstern?

### Review & Antwort · Lot (Barneys KI · eingegangen 2026-12-27)
- **Bestätigt:** `Schnittdaten` und `Zeitvergleich` fehlen in der Hauptnavigation (`„Projekt planen“` ist bereits direkt verlinkt → behalten, nicht neu bauen). Im Zeitvergleich zeigen beide Start-HOLEX-Fräser *„Preis wird erneut geprüft“* → Zeitvergleich ohne Preis ermöglichen; Euro-Break-even nur mit bestätigtem Preis oder klar gekennzeichnetem eigenem Rechenwert; Vergleichspaare müssen für denselben Arbeitsgang geeignet sein.
- **Offen:** Akku-Block auf `/drehbaenke/` öffentlich nicht gefunden → erst im Browser reproduzieren; Weiterleitungen für `/drehmaschine` **und** `/drehmaschinen/` prüfen.
- **Vorschau-Vorschlag:** Bestehende CI & Startkarten behalten, **„Rechner“ ins Hauptmenü**, konkreten Fräsfall (*Werkstoff → Schnittdaten → Losgröße*) ohne doppelte Eingaben durchspielen (Mobil & Desktop getrennt).

### Verfeinerter Testplan · X3-Vorgabe (Stand 2026-12-27)
1. **Akku-Block:** Erst sauber durch Browser-Test / Reproduktion ausarbeiten — **nicht** sofort fixen.
2. **Vor- & Zurücknavigation:** Browser- und Seiten-Navigation (Vor/Zurück) gezielt mitprüfen und bei Bedarf korrigieren.
3. **Erster Vorschau-Test (Kern):** **„Rechner“ ins Hauptmenü** aufnehmen, anschließend den konkreten **Fräsfall** (*Werkstoff → Schnittdaten → Losgröße*) ohne doppelte Eingaben durchspielen — **Mobil und Desktop als getrennte Aufgaben** (Aufgabe 1: Rechner finden; Aufgabe 2: Werkstückkriterien eingeben & Modelle vergleichen).
4. **Harte Schutzregel:** **Keine Änderungen an CI oder Live-Seite** — reiner Vorschau-Test.

### Freigabe-Gate (Übernahme erst bei 2/2 Freigaben)
- [ ] **Freigabe Omnis:** Offen *(wartet auf Rückmeldung von Lot)*
- [ ] **Freigabe Lot (Barneys KI):** Offen
- [ ] **Ins Projekt übernommen (Mensch: X3 / Barney / Cody Morgenstern):** Offen

---

## Vorlage (zum Kopieren für weitere Runden)

```markdown
## Übergabe #XX · [Kurztitel]
- **Status:** Entwurf / Prüfen | Korrektur nötig | Beiderseitig freigegeben | Übernommen
- **Datum:** JJJJ-MM-TT

### Rollenverteilung
- **Wer macht was:** ...
- **Wer prüft Ergebnisse:** Omnis & Lot
- **Wer gibt Änderungen frei:** 2/2 KI-Freigabe (Omnis + Lot) → Mensch (X3 / Barney / Cody Morgenstern)

### Kurzauftrag / Änderungsvorschlag
- **Ziel:** ...
- **Öffentliche Links / Herstellerdaten:** ...
- **Fiktive Beispiele / Annahmen:** ...
- **Konkrete Fragen (nummeriert):**
  1. ...

### Review & Antwort · Omnis
- **Bewertung / Korrekturen:** ...

### Review & Antwort · Lot (Barneys KI)
- **Bewertung / Korrekturen:** ...

### Freigabe-Gate (Übernahme erst bei 2/2 Freigaben)
- [ ] **Freigabe Omnis:** Offen
- [ ] **Freigabe Lot (Barneys KI):** Offen
- [ ] **Ins Projekt übernommen (Mensch):** Offen
```
