# CLAUDE.md – PMO-Cockpit

## Projekt

PMO-Cockpit: Portfolio- und Ressourcen-Cockpit auf Jira Cloud. Eigenständiges Projekt, **nicht** Teil der
ESG-Plattform – keine Dateien, Daten oder Abhängigkeiten zwischen den beiden Repositories.

Maßgeblich für Umfang und Prioritäten ist [`docs/anforderungen.md`](docs/anforderungen.md).

## Arbeitsregeln

- Sprache: Dokumentation, Commits und Oberflächentexte auf Deutsch; Code-Bezeichner auf Englisch.
- Anforderungs-IDs (z. B. `K-03`) in Commits, PRs und Tests referenzieren. IDs nie umnummerieren.
- Nur bauen, was als Must (MVP) markiert oder ausdrücklich beauftragt ist.
- `main` ist der freigegebene Stand. Arbeit auf eigenem Branch vom aktuellen `main`, ein Pull Request nach `main`.
  Übernommen (gemergt) wird nur nach ausdrücklicher Freigabe durch den Eigentümer.
- Jeder PR nennt: umgesetzte Anforderungen, wie geprüft wurde (Testergebnis ehrlich), offene Fragen.
- Neue offene Fragen in `docs/anforderungen.md` unter „Offene Fragen und Annahmen“ ergänzen.
- Keine Zugangsdaten, Tokens oder Kundendaten ins Repository.

## Grundsätze der Umsetzung

- Jira nur lesend anbinden, nur benötigte Felder speichern.
- Mandantentrennung ab dem ersten Datenbankschema.
- Hosting und Datenverarbeitung in der EU.
