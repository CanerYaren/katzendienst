# Katzendienst 🐱

Familien-App für den Katzendienst von Caner, Betül und Mahir – für Simba und Boncuk. Gebaut mit Claude (KI).

## 1. Online stellen
Im Terminal `cd ~/Katzendienst && claude`, dann: „Lies CLAUDE-CODE-AUFTRAG.md und führe den Auftrag aus.“

## 2. Auf jedem iPhone
App-Adresse in Safari öffnen → Teilen → „Zum Home-Bildschirm“. App öffnen, Familien-Code eingeben, Namen wählen.

## 3. Erinnerung um 07:00
Erst die App einmal mit dem Familien-Code öffnen, sie legt den Plan für 60 Tage an.
Dann Kurzbefehle → `+` → Name „Katzendienst“:

| # | Aktion | Einstellung |
|---|---|---|
| 1 | Datum formatieren | Aktuelles Datum, Format „Eigenes“: `yyyyMMdd` |
| 2 | URL | die Kurzbefehl-URL von Claude Code |
| 3 | Inhalte von URL abrufen | Methode GET |
| 4 | Wörterbuchwert abrufen | Wert für `fields.d[Formatiertes Datum].stringValue` aus *Inhalte der URL* |
| 5 | Variable setzen | `Wer` = Wörterbuchwert |
| 6 | Wörterbuchwert abrufen | Wert für `fields.s[Formatiertes Datum].stringValue` aus *Inhalte der URL* |
| 7 | Variable setzen | `Spruch` = Wörterbuchwert |
| 8 | Wenn | `Wer` ist `Caner` (jeder trägt den eigenen Namen ein) |
| 9 | Mitteilung anzeigen | Titel „🐱 Heute bist du dran!“, Text `Spruch` |
| 10 | Ende Wenn | |

`[Formatiertes Datum]` ist die blaue Variable aus Schritt 1, direkt hinter `d` bzw. `s` ohne Leerzeichen.

Danach Automation → `+` → Tageszeit → 07:00, täglich → Sofort ausführen → „Katzendienst“.
Der Plan reicht 60 Tage und verlängert sich, sobald jemand die App öffnet.

## 4. Mitteilung „Dienst erledigt“ um 08:00 (zweiter Kurzbefehl)
Kurzbefehle → `+` → Name „Katzendienst erledigt?“:

| # | Aktion | Einstellung |
|---|---|---|
| 1 | Datum formatieren | Aktuelles Datum, Format „Eigenes“: `yyyyMMdd` |
| 2 | URL | `https://firestore.googleapis.com/v1/projects/katzendienst-yaren-6183/databases/(default)/documents/familien/<FAMILIEN-CODE>/plan/erledigt` |
| 3 | Inhalte von URL abrufen | Methode GET |
| 4 | Wörterbuchwert abrufen | Wert für `fields.e[Formatiertes Datum].stringValue` aus *Inhalte der URL* |
| 5 | Wenn | *Wörterbuchwert* hat irgendeinen Wert |
| 6 | Mitteilung anzeigen | „🐱 [Wörterbuchwert] hat den Katzendienst gemacht.“ |
| 7 | Sonst | |
| 8 | Mitteilung anzeigen | „🐱 Der Katzendienst ist noch offen.“ |
| 9 | Ende Wenn | |

`<FAMILIEN-CODE>` nur auf dem iPhone durch den echten Code ersetzen, nie hier im Repo.
Danach Automation → `+` → Tageszeit → 08:00, täglich → Sofort ausführen → „Katzendienst erledigt?“.

Gemeint ist der Morgendienst. Der Abenddienst steht nicht in `plan/erledigt`.

## Aufgaben
- **Morgens:** Nassfutter, Trockenfutter, Wasser, Katzenklo. Freiwillig: Boncuks Augen anschauen und wenn nötig sauber machen. Der Dienst zählt auch ohne diesen Haken.
- **Abends (ab 15:00 Uhr):** Trockenfutter, Wasser, Katzenklo. Dran ist dieselbe Person wie am Morgen.
- **Einmal pro Woche (Montag bis Sonntag):** Simba und Boncuk bürsten.
- **Einmal pro Monat:** Katzenstreu wechseln und Katzentoilette reinigen; Krallen schneiden.
- Auf der Seite „Heute“ sind Morgens, Abends, Woche und Monat zugeklappt, Antippen öffnet die Aufgaben.
- Wochen- und Monatsaufgaben kann jeder erledigen. Punkte bekommt, wer zuerst abhakt.

## Spielregeln
- **Punkte nach Uhrzeit:** Morgendienst erledigt bis 07:30 = 15 Punkte, bis 09:00 = 12, später = 10. Samstag, Sonntag und in den Ferien zwei Stunden später (09:30 und 11:00). Es zählt die Schweizer Uhrzeit beim letzten Haken.
- **Weitere Punkte:** Abenddienst 10, Bürsten 10, Krallen schneiden 15, Katzenstreu und Katzentoilette 20.
- **Monatssieger:** Wer im Monat am meisten Punkte für erledigte Aufgaben hat, bekommt 5 Franken. Glücksrad und Doppelt-Joker zählen dafür nicht. Bei Gleichstand wird geteilt. Die App zeigt nur den Sieger an.
- **Einspringen:** 5 Extrapunkte dazu.
- **Ferien:** eintragen unter Plan → Einstellungen → „Ferien eintragen“.
- **Glücksrad:** einmal pro Tag, für die Person, die den Dienst gemacht hat. 12 gleich grosse Felder: 10 mit Punkten (+2 bis +10), 2 mit Joker.
- **Tausch-Joker:** gibt den heutigen Dienst ab, dafür übernimmt man den nächsten der anderen Person.
- **Doppelt-Joker:** verdoppelt die Punkte des Morgendienstes (nicht die vom Glücksrad).
- **Familienziel:** alle Punkte zusammen. Ziel und Belohnung sind unter „Punkte“ änderbar.
- **Geheime Abzeichen:** werden erst sichtbar, wenn jemand sie verdient hat.

## Daten in Firestore
- `familien/<Code>`: neu dazu `tage.dJJJJMMTT.spin`, `.double`, `.swap`, `.first`, ausserdem `pinn` (Nachrichten, höchstens 50), `ziel` und `fellTausch`. Punkte und Joker berechnet die App daraus.
- `tage.dJJJJMMTT.basis`: Punkte nach Uhrzeit (15, 12 oder 10), beim Abhaken gespeichert. Tage ohne dieses Feld zählen 10, so bleiben alte Punkte gleich.
- `tage.dJJJJMMTT.abend`: Abenddienst mit `tasks`, `complete`, `by`, `soll`, `at`, `basis`. Alles direkt unter dem Tag gehört zum Morgendienst.
- `soll` (Morgen und Abend): wer beim Abhaken laut Plan dran war. Fehlt es, gilt der Plan.
- `extra`: `wJJJJMMTT_…` (Montag der Woche) und `mJJJJMM_…` mit `by`, `at`, `punkte`.
- `ferien`: `{von, bis}` als `JJJJ-MM-TT`, beide Tage eingeschlossen.
- `familien/<Code>/plan/tage`: unverändert (`d…` Name, `s…` Spruch).
- `familien/<Code>/plan/erledigt`: `eJJJJMMTT` = wer den Dienst gemacht hat. Das Feld fehlt, solange er offen ist.
