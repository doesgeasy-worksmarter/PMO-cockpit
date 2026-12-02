# PMO-Cockpit für Jira – Vorgehen & Anforderungen (MVP)

Stand: 02.12.2026 · Arbeitsfassung · Quelle: [Anforderungsdokument in Claude](https://claude.ai/artifact/DvHxBv1dExBu827RUR9MTg)

> Diese Datei ist die Basis für die Umsetzung. Änderungen an Anforderungen werden hier per Pull Request gepflegt;
> IDs (z. B. `K-03`) bleiben stabil und werden in Commits, PRs und Tests referenziert.

## Produktidee

Das PMO-Cockpit (Arbeitstitel) ist ein schlankes Portfolio-Tool auf Jira Cloud, das ein PMO in unter einer Stunde einrichtet. Es zeigt alle wichtigen Projekte mit Ampel, holt wöchentliche Status-Updates mit KI-Entwurf ein, erzeugt den Bericht für den Lenkungsausschuss auf Knopfdruck und macht Ressourcen-Engpässe pro Monat sichtbar.

- **Problem:** PMOs bauen ihr Portfolio-Reporting in Excel und PowerPoint aus Jira-Daten zusammen, jede Woche von Hand. Wer wann wo überbucht ist, weiß niemand verlässlich.
- **Zielgruppe (Annahme):** Mittelständische Unternehmen im DACH-Raum mit 5–50 parallelen Projekten, einem PMO aus 1–3 Personen und Jira Cloud.
- **Lösung:** Steuerungsdaten (Ziele, Ampel, Meilensteine, Budget, Allokation) liegen im Cockpit, Umsetzungsdaten (Tickets, Fortschritt) kommen live aus Jira.
- **Abgrenzung:** BigPicture und Tempo sind mächtig, aber aufwendig in Einführung und Pflege. Atlassian Home liefert Status-Kommunikation, aber keine Kapazitätssicht und keine Portfolio-Steuerung. Der eigentliche Gegner ist Excel: Das Cockpit muss schneller sein als die Excel-Liste.

## Vorgehen

Erst das Problem bestätigen, dann bauen: Bis zum ersten Code vergehen nur drei Wochen, aber jedes Gate verhindert, dass Monate in etwas fließen, das niemand kauft.

```mermaid
flowchart TD
    P1["1 · Discovery (2 Wochen)<br/>5–10 Gespräche mit PMO-Leitungen, Wettbewerb, offene Fragen"]
    G1{{"Gate: mind. 5 PMOs bestätigen das Problem und würden testen"}}
    P2["2 · Klick-Prototyp (1 Woche)<br/>Vier Kernansichten mit Beispieldaten"]
    G2{{"Gate: 2–3 Unternehmen sagen einen Pilot mit echten Jira-Daten zu"}}
    P3["3 · MVP-Entwicklung (6–8 Wochen)<br/>Die 20 Must-Anforderungen"]
    G3{{"Gate: Sicherheitscheck bestanden, Pilotkunden eingerichtet"}}
    P4["4 · Pilot (8 Wochen)<br/>Wöchentliche Nutzung, Release alle 2 Wochen"]
    G4{{"Gate: Pilotkunden nutzen es wöchentlich und wollen zahlen"}}
    P5["5 · Markteintritt (ab Monat 5)<br/>Pentest, AV-Vertrag, Preisseite, Vertrieb"]
    P1 --> G1 --> P2 --> G2 --> P3 --> G3 --> P4 --> G4 --> P5
```

So läuft die Entwicklung mit Claude Code ab:

1. Diese Anforderungsliste ist die Spezifikation im Repository (zusammen mit `CLAUDE.md`).
2. Claude Code baut Modul für Modul: Datenmodell und Login, dann Jira-Sync, Portfolio, Status-Updates, Bericht, Kapazität.
3. Nach jedem Modul: automatische Tests, Deploy auf eine Testumgebung, Prüfung mit der Jira-Testinstanz.
4. Sicherheit, Mandantentrennung und Code-Qualität prüft ein erfahrener Entwickler mit. Diesen Teil nicht ungeprüft der KI überlassen.

## Rollen und Nutzer

| Rolle | Braucht | Macht im Tool |
| --- | --- | --- |
| PMO | Überblick über alle Projekte, Engpässe, fertige Berichte | Portfolio pflegen, Updates einfordern, Berichte erzeugen, Kapazitäten planen |
| Projektleiter | Wenig Aufwand für das Reporting | Steckbrief und Meilensteine pflegen, wöchentliches Update bestätigen, Bedarf an Ressourcen melden |
| Management / Lenkungsausschuss | Status auf einen Blick, Entscheidungsbedarf | Portfolio und Berichte lesen, Kommentare geben |
| Ressourcenverantwortliche (Linienleitung) | Wer aus meinem Team ist wann wo eingeplant | Kapazitäten und Abwesenheiten pflegen, Allokationen bestätigen |

## Funktionale Anforderungen

35 Anforderungen in 7 Modulen. Die 20 Must-Anforderungen bilden den MVP, alles andere kommt nach dem Pilot.

| ID | Modul | Anforderung | Priorität |
| --- | --- | --- | --- |
| P-01 | Portfolio | Portfolio-Liste aller Projekte mit Gesamtampel und Teilampeln (Termin, Budget, Ressourcen), Phase, Projektleiter, Enddatum | Must (MVP) |
| P-02 | Portfolio | Filtern und Gruppieren nach Programm, Bereich, Priorität, Phase, Ampel | Must (MVP) |
| P-03 | Portfolio | Portfolio-Timeline: Projekte als Balken mit Meilensteinen | Must (MVP) |
| P-04 | Portfolio | Ampel-Vorschlag aus Jira-Daten (Verzug, überfällige Meilensteine, Blocker), manuell übersteuerbar mit Begründung | Should (V1) |
| P-05 | Portfolio | Ampel-Historie und Trend pro Projekt | Should (V1) |
| P-06 | Portfolio | Priorisierung per Score (Nutzen, Dringlichkeit, Risiko) | Could (später) |
| S-01 | Steckbrief | Ziel, Nutzen, Scope, Projektleiter, Sponsor, Start, Ende, Plan-Budget | Must (MVP) |
| S-02 | Steckbrief | Meilensteine mit Plan- und Ist-Datum, optional mit Jira-Epic oder -Version verknüpft | Must (MVP) |
| S-03 | Steckbrief | Projekte ohne Jira manuell führen | Should (V1) |
| S-04 | Steckbrief | Risiken und Issues (Wahrscheinlichkeit, Auswirkung, Maßnahme, Owner) | Should (V1) |
| S-05 | Steckbrief | Entscheidungslog | Could (später) |
| U-01 | Status-Updates | Update-Rhythmus je Projekt (wöchentlich, 14-tägig) mit Erinnerung per Mail oder Teams | Must (MVP) |
| U-02 | Status-Updates | Update-Formular: Ampel, Erreichtes, nächste Schritte, Risiken, Hilfe nötig | Must (MVP) |
| U-03 | Status-Updates | KI-Entwurf des Updates aus der Jira-Aktivität der Periode; Projektleiter prüft und sendet | Must (MVP) |
| U-04 | Status-Updates | PMO-Übersicht fehlender Updates | Must (MVP) |
| R-01 | Berichte | Lenkungsausschuss-Bericht als PDF: Portfolio-Übersicht plus eine Seite je Projekt | Must (MVP) |
| R-02 | Berichte | Zeitgesteuerter Versand an einen Verteiler | Should (V1) |
| R-03 | Berichte | KI-Zusammenfassung des Portfolios: Was hat sich geändert, wo besteht Handlungsbedarf | Should (V1) |
| R-04 | Berichte | Export nach Excel und PowerPoint | Could (später) |
| K-01 | Ressourcen | Personen und Rollen mit Kapazität (FTE oder Stunden pro Woche) und groben Abwesenheiten | Must (MVP) |
| K-02 | Ressourcen | Allokation von Person oder Rolle auf ein Projekt in Prozent je Monat | Must (MVP) |
| K-03 | Ressourcen | Heatmap Auslastung Person × Monat, Überbuchung über 100 % markiert | Must (MVP) |
| K-04 | Ressourcen | Engpass-Ansicht: welche Projekte wann um dieselben Personen konkurrieren | Must (MVP) |
| K-05 | Ressourcen | Planung auf Rollenebene (Platzhalter wie „2× Backend“) vor der Namenszuordnung | Should (V1) |
| K-06 | Ressourcen | Was-wäre-wenn: Projekt verschieben und Auswirkung auf die Auslastung sehen | Could (später) |
| K-07 | Ressourcen | Plan-Ist-Abgleich mit Jira-Worklogs oder Tempo | Could (später) |
| J-01 | Jira-Integration | Verbindung zu Jira Cloud per OAuth 2.0; Zuordnung Projekt zu Jira-Spaces oder Epics per JQL | Must (MVP) |
| J-02 | Jira-Integration | Sync (stündlich und manuell) von Status, Fortschritt, Fälligkeiten | Must (MVP) |
| J-03 | Jira-Integration | Deep Links zurück nach Jira | Must (MVP) |
| J-04 | Jira-Integration | Echtzeit-Updates per Webhook | Could (später) |
| A-01 | Administration | Login per Microsoft- oder Google-Konto | Must (MVP) |
| A-02 | Administration | Rollen und Rechte: Admin, PMO, Projektleiter, Leser | Must (MVP) |
| A-03 | Administration | Mandantentrennung in der Datenbank ab Tag 1 | Must (MVP) |
| A-04 | Administration | Ampelkriterien und Zusatzfelder konfigurierbar | Should (V1) |
| A-05 | Administration | Audit-Log aller Änderungen | Should (V1) |

## Nicht-funktionale Anforderungen

Für DACH-Kunden entscheiden Datenschutz und schnelle Einrichtung über den Kauf, nicht die Feature-Anzahl.

| Bereich | Anforderung |
| --- | --- |
| Datenschutz | Hosting in der EU (z. B. Frankfurt), AV-Vertrag, nur benötigte Jira-Felder speichern (keine Kommentare, keine Anhänge) |
| KI | Verarbeitung in der EU möglich, kein Training mit Kundendaten, pro Mandant abschaltbar |
| Sicherheit | Jira-Tokens verschlüsselt, minimale OAuth-Berechtigungen (nur Lesen), Mandantentrennung per Row-Level-Security, tägliche Backups, Pentest vor Verkaufsstart |
| Performance | Portfolio mit 200 Projekten lädt in unter 2 s; Sync von 10.000 Jira-Issues in unter 5 min |
| Einrichtung | Vom ersten Login bis zum ersten Portfolio unter 60 min, ohne Beratung |
| Sprache | Deutsch und Englisch, Berichte in beiden Sprachen |
| Verfügbarkeit | 99,5 % im Monat, Statusseite |

## Datenmodell und Jira-Integration

Jira bleibt die Quelle für Umsetzung und Fortschritt, das Cockpit hält alles zur Steuerung. So muss niemand Daten doppelt pflegen, und das Tool funktioniert auch für Projekte ohne Jira.

| Entität | Kernfelder | Quelle |
| --- | --- | --- |
| Mandant | Name, Jira-Site, Einstellungen, KI an/aus | Cockpit |
| Nutzer | Name, E-Mail, Rolle | Cockpit (Login per SSO) |
| Projekt | Ziel, Nutzen, Scope, PL, Sponsor, Phase, Start, Ende, Budget, Priorität, Ampel | Cockpit |
| Jira-Verknüpfung | Projekt-ID, JQL bzw. Epic- oder Space-Keys, letzter Sync | Cockpit |
| Fortschritt | Issues gesamt/erledigt, überfällig, Blocker, Story Points | Jira (berechnet beim Sync) |
| Meilenstein | Name, Plan-Datum, Ist-Datum, optional Jira-Epic oder -Version | Cockpit, Datum optional aus Jira |
| Status-Update | Periode, Ampel, Erreichtes, Nächstes, Risiken, KI-Entwurf ja/nein | Cockpit |
| Risiko | Beschreibung, Wahrscheinlichkeit, Auswirkung, Maßnahme, Owner | Cockpit |
| Ressource | Person oder Rolle, Team, Kapazität (FTE), Abwesenheiten | Cockpit (später Import aus HR/Entra ID) |
| Allokation | Ressource, Projekt, Monat, Prozent | Cockpit |
| Bericht | Typ, Zeitraum, Empfänger, PDF | Cockpit |

Technisch liest der Sync per Jira-REST-API (Suche per JQL) nur die nötigen Felder und speichert pro Projekt verdichtete Kennzahlen. Die Rohdaten der Tickets bleiben in Jira.

## Technische Architektur

Empfehlung (noch nicht entschieden): eine eigenständige SaaS, keine Forge-App. Sie funktioniert auch für Projekte außerhalb von Jira, lässt sich frei in der EU hosten und entsteht mit einem Standard-Stack, den Claude Code sehr gut beherrscht.

```mermaid
flowchart TB
    B["Browser<br/>PMO, Projektleiter, Management"]
    subgraph C["PMO-Cockpit · EU-Hosting (z. B. Frankfurt)"]
        W["Web-App und API<br/>Next.js/TypeScript · Login Microsoft/Google · Rollen"]
        S["Sync-Worker<br/>Jira REST-API (JQL), stündlich + manuell"]
        D[("Datenbank<br/>PostgreSQL, Mandanten per RLS")]
        K["KI- und Berichtsdienst<br/>KI-Entwürfe, PDF-Berichte, Erinnerungen"]
    end
    J["Jira Cloud (extern)"]
    A["Claude API (extern)"]
    M["Mail / Teams (extern)"]
    B --> W
    W --> S
    W --> D
    W --> K
    S --> D
    K --> D
    S -- "nur Lesen (OAuth 2.0)" --> J
    K --> A
    K --> M
```

| Kriterium | Forge-App (läuft in Jira) | Eigenständige SaaS |
| --- | --- | --- |
| Vertrieb | Atlassian Marketplace eingebaut | Direktvertrieb, Marketplace später möglich |
| Projekte ohne Jira | kaum möglich | ja |
| Hosting und Daten | Atlassian-Infrastruktur mit Plattform-Limits | frei wählbar, EU, volle Kontrolle |
| Login | Jira-Konto | Microsoft- oder Google-Konto |
| Bau mit Claude Code | plattformspezifisch, mehr Einschränkungen | Standard-Web-Stack |

Vorgeschlagener Stack:

- **Web-App und API:** Next.js mit TypeScript
- **Datenbank:** PostgreSQL in der EU (z. B. Supabase oder Neon)
- **Hosting:** Vercel (Region Frankfurt) oder Hetzner
- **Login:** Microsoft Entra ID und Google über Auth.js
- **KI:** Claude API; für Verarbeitung in der EU über AWS Bedrock (Frankfurt) oder Google Vertex AI
- **PDF-Berichte:** React-PDF oder Playwright
- **Hintergrundjobs (Sync, Erinnerungen):** Job-Queue wie pg-boss oder Inngest

## Offene Fragen und Annahmen

- [ ] **Zielgruppe:** IT-PMOs mit viel Jira oder gemischte Unternehmens-PMOs mit Projekten auch außerhalb von Jira?
- [ ] **Pilot:** Gibt es ein Unternehmen (eigenes oder ein Kunde), das ab Tag 1 mit echten Daten testet?
- [ ] **Jira-Variante:** Nur Jira Cloud (Annahme) oder auch Data Center?
- [ ] **Was ist ein „Projekt“ in Jira:** ein Space, ein Epic, eine Initiative oder ein Filter?
- [ ] **Kapazität:** in Prozent/FTE pro Monat (Annahme) oder in Stunden pro Woche?
- [ ] **Entwicklung:** selbst mit Claude Code, mit einem Freelancer oder mit einem Team? Wie viel Programmiererfahrung ist da?
- [ ] **Vertrieb:** Atlassian Marketplace, direkter Vertrieb oder beides?
- [ ] **Preismodell:** pro Nutzer, pro PMO-Lizenz oder pro Anzahl Projekte?
- [ ] **Benachrichtigungen:** Microsoft Teams, Slack oder nur E-Mail?
- [ ] **Budget und Zeit:** Wie viele Stunden pro Woche und welches Budget für Hosting, Tools und Pentest?

## Nächste Schritte (2 Wochen)

Ziel: Das Problem ist bestätigt und ein klickbarer Prototyp ist von echten PMOs gesehen worden.

- [ ] Offene Fragen oben beantworten
- [ ] 5 Gespräche mit PMO-Leitungen führen: Wie reporten sie heute, was kostet es sie, was würden sie zahlen?
- [ ] Klick-Prototyp der vier Kernansichten bauen lassen (Portfolio, Projektseite mit Update, Bericht, Kapazitäts-Heatmap)
- [ ] Prototyp in den Gesprächen zeigen und die Must-Liste schärfen
- [ ] Kostenlose Jira-Cloud-Testinstanz mit Beispielprojekten anlegen
- [ ] Architektur festlegen
- [x] Eigenes GitHub-Repository für das PMO-Cockpit anlegen (getrennt von der ESG-Plattform)
