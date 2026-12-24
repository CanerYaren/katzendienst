# Katzendienst 🐱

Familien-App für den Katzendienst von Caner, Betül und Mahir – für Simba und Minos. Gebaut mit Claude (KI).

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
