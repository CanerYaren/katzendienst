# Auftrag für Claude Code: Katzendienst-App online bringen

In diesem Ordner liegt eine fertige Web-App (index.html, manifest, sw.js, Icons, firestore.rules,
firebase.json, README.md). Bring sie online. Erkläre jeden Schritt kurz auf Deutsch, damit meine Kinder
mitlesen können. Wo ich mich anmelden muss, sag es mir und warte. Arbeite nur in diesem Ordner,
~/BotAdam bleibt unberührt.

1. Prüfe, ob `git`, `gh` und `firebase` installiert sind. Fehlendes nach Rückfrage aus offizieller Quelle
   installieren. Homebrew ist evtl. nicht vorhanden: dann `gh` von den offiziellen GitHub-Releases (cli/cli)
   und `firebase` als Standalone-Programm für macOS von Firebase. Der Mac hat einen Intel-Prozessor.
2. GitHub: `gh auth login` (falls nötig). Git-Repo mit Branch main initialisieren, öffentliches Repo
   `katzendienst` anlegen und pushen. GitHub Pages aktivieren (Branch main, Ordner /) per `gh api`.
3. Firebase: `firebase login`. Neues Projekt mit eindeutiger ID anlegen (z. B. `katzendienst-yaren-<4 Ziffern>`,
   Anzeigename „Katzendienst“), kostenloser Spark-Tarif, keine Zahlungsdaten. Firestore-Datenbank `(default)`
   in `eur3` anlegen. Regeln aus firestore.rules deployen.
4. Web-App „Katzendienst“ im Projekt anlegen, SDK-Config holen und in index.html
   `const FIREBASE_CONFIG = null;` durch die Config ersetzen. Committen und pushen.
5. Zufälligen Familien-Code erzeugen: mindestens 24 Zeichen, nur Kleinbuchstaben, Zahlen, Bindestriche.
   NICHT committen, nur in familien-code.txt speichern (steht in .gitignore) und mir anzeigen.
6. Test: mit einem eigenen Wegwerf-Code (mind. 20 Zeichen, nicht dem Familien-Code) per curl ein Dokument
   anlegen und lesen. Prüfen, dass ein Code unter 20 Zeichen und das Auflisten von `familien` abgelehnt werden.
   Das Dokument des echten Codes NICHT anlegen, das macht die App. Danach prüfen, dass die Pages-URL lädt.
7. Zum Schluss ausgeben: Pages-URL, Projekt-ID, Familien-Code und die URL für den iPhone-Kurzbefehl:
   `https://firestore.googleapis.com/v1/projects/<PROJEKT-ID>/databases/(default)/documents/familien/<CODE>/plan/tage`
