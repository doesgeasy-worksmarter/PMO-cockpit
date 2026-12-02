# PMO-Cockpit für Jira – Vorgehen & Anforderungen (MVP)

Stand: 02.12.2026 · Version 2 (Grundsatzfragen geklärt) · Quelle: [Anforderungsdokument in Claude](https://claude.ai/artifact/DvHxBv1dExBu827RUR9MTg)

> Diese Datei ist die Basis für die Umsetzung. Änderungen an Anforderungen werden hier per Pull Request gepflegt;
> IDs (z. B. `K-03`) bleiben stabil und werden in Commits, PRs und Tests referenziert.

## Produktidee

Das PMO-Cockpit (Arbeitstitel) ist ein schlankes Portfolio-Tool auf Jira Cloud, das ein PMO in unter einer Stunde einrichtet. Es zeigt alle wichtigen Projekte mit Ampel, holt wöchentliche Status-Updates mit KI-Entwurf ein, erzeugt den Bericht für den Lenkungsausschuss auf Knopfdruck und macht Ressourcen-Engpässe pro Monat sichtbar.

- **Problem:** PMOs bauen ihr Portfolio-Reporting in Excel und PowerPoint aus Jira-Daten zusammen, jede Woche von Hand. Wer wann wo überbucht ist, weiß niemand verlässlich.
- **Zielgruppe:** Die Steuerungsebene in Unternehmen mit Jira Cloud (Standard): Management, PMO und Projektleiter. Im Portfolio stehen alle Jira-Spaces und zusätzlich Projekte, die nur im Cockpit angelegt werden, weil sie nicht in Jira laufen. Größe als Annahme: 5–50 parallele Projekte, ein PMO aus 1–3 Personen, Schwerpunkt DACH.
- **Lösung:** Steuerungsdaten (Ziele, Ampel, Meilensteine, Budget, Ressourcenbedarf) liegen im Cockpit, Umsetzungsdaten (Tickets, Fortschritt) kommen live aus Jira. Projekte ohne Jira werden mit denselben Feldern direkt im Cockpit geführt.
- **Abgrenzung:** BigPicture und Tempo sind mächtig, aber aufwendig in Einführung und Pflege. Atlassian Home liefert Status-Kommunikation, aber keine Kapazitätssicht und keine Portfolio-Steuerung. Der eigentliche Gegner ist Excel: Das Cockpit muss schneller sein als die Excel-Liste.

## Vorgehen

Erst das Problem bestätigen, dann bauen: Bis zum ersten Code vergehen nur drei Wochen, aber jedes Gate verhindert, dass Monate in etwas fließen, das niemand kauft.

```mermaid
flowchart TD
    P1["1 · Discovery (2 Wochen)<br/>5–10 Gespräche mit PMO-Leitungen, Entscheidung Jira-App oder eigenes Tool (technischer Test)"]
    G1{{"Gate: mind. 5 PMOs bestätigen das Problem und würden testen"}}
    P2["2 · Klick-Prototyp (1 Woche)<br/>Vier Kernansichten mit Daten aus der Jira-Testinstanz"]
    G2{{"Gate: 2–3 Unternehmen sagen einen Pilot mit echten Jira-Daten zu"}}
    P3["3 · MVP-Entwicklung (6–8 Wochen)<br/>Die 23 Must-Anforderungen"]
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
4. Weil kein Entwickler im Team ist, ersetzen feste Leitplanken das Code-Review: automatische Tests je Anforderung, bewährte Standarddienste für Login, Datenbank und Hosting statt Eigenbau, und vor dem ersten echten Kunden ein zugekaufter externer Sicherheitscheck (Pentest).

**Testumgebung:** Als Pilot dient die eigene Jira-Cloud-Instanz. Claude befüllt sie mit 8–10 Beispiel-Spaces unterschiedlicher Art (z. B. Scrum-Softwareprojekt, Kanban-Betrieb, Marketing als Business-Space, Bau- oder Infrastrukturprojekt mit Meilensteinen). So lässt sich von Anfang an testen, wie das Cockpit mit unterschiedlich aufgebauten Spaces umgeht. Echte Pilotkunden kommen in Phase 4 dazu.

## Rollen und Nutzer

| Rolle | Braucht | Macht im Tool |
| --- | --- | --- |
| PMO | Überblick über alle Projekte, Engpässe, fertige Berichte | Portfolio pflegen, Updates einfordern, Berichte erzeugen, Kapazitäten planen |
| Projektleiter | Wenig Aufwand für das Reporting | Steckbrief und Meilensteine pflegen, wöchentliches Update bestätigen, Bedarf an Ressourcen melden |
| Management / Lenkungsausschuss | Status auf einen Blick, Entscheidungsbedarf | Portfolio und Berichte lesen, Kommentare geben |
| Ressourcenverantwortliche (Linienleitung) | Wer aus meinem Team ist wann wo eingeplant | Kapazitäten und Abwesenheiten pflegen, Zuordnungen bestätigen |

## Funktionale Anforderungen

38 Anforderungen in 7 Modulen. Die 23 Must-Anforderungen bilden den MVP, alles andere kommt nach dem Pilot.

| ID | Modul | Anforderung | Priorität |
| --- | --- | --- | --- |
| P-01 | Portfolio | Portfolio-Liste aller Projekte (Jira-Spaces und manuelle Projekte) mit Gesamtampel und Teilampeln (Termin, Budget, Ressourcen), Phase, Projektleiter, Enddatum | Must (MVP) |
| P-02 | Portfolio | Filtern und Gruppieren nach Programm, Bereich, Priorität, Phase, Ampel, Herkunft (Jira oder manuell) | Must (MVP) |
| P-03 | Portfolio | Portfolio-Timeline: Projekte als Balken mit Meilensteinen | Must (MVP) |
| P-04 | Portfolio | Ampel-Vorschlag aus Jira-Daten (Verzug, überfällige Meilensteine, Blocker), manuell übersteuerbar mit Begründung | Should (V1) |
| P-05 | Portfolio | Ampel-Historie und Trend pro Projekt | Should (V1) |
| P-06 | Portfolio | Priorisierung per Score (Nutzen, Dringlichkeit, Risiko) | Could (später) |
| P-07 | Portfolio | Ebenen über den Projekten: Programme und Portfolios frei anlegen, Projekte zuordnen, Kennzahlen, Ampeln und Ressourcenbedarf auf diese Ebene verdichten | Must (MVP) |
| S-01 | Steckbrief | Ziel, Nutzen, Scope, Projektleiter, Sponsor, Start, Ende, Plan-Budget | Must (MVP) |
| S-02 | Steckbrief | Meilensteine mit Plan- und Ist-Datum, optional mit Jira-Epic oder -Version verknüpft | Must (MVP) |
| S-03 | Steckbrief | Projekte ohne Jira direkt im Cockpit anlegen und pflegen, mit denselben Feldern, Meilensteinen und Status-Updates wie Jira-Projekte | Must (MVP) |
| S-04 | Steckbrief | Risiken und Issues (Wahrscheinlichkeit, Auswirkung, Maßnahme, Owner) | Should (V1) |
| S-05 | Steckbrief | Entscheidungslog | Could (später) |
| U-01 | Status-Updates | Update-Rhythmus je Projekt (wöchentlich, 14-tägig) mit Erinnerung per E-Mail | Must (MVP) |
| U-02 | Status-Updates | Update-Formular: Ampel, Erreichtes, nächste Schritte, Risiken, Hilfe nötig | Must (MVP) |
| U-03 | Status-Updates | KI-Entwurf des Updates aus der Jira-Aktivität der Periode; Projektleiter prüft und sendet | Must (MVP) |
| U-04 | Status-Updates | PMO-Übersicht fehlender Updates | Must (MVP) |
| U-05 | Status-Updates | Erinnerungen und Zusammenfassungen zusätzlich in Microsoft Teams oder Slack | Could (später) |
| R-01 | Berichte | Lenkungsausschuss-Bericht als PDF: Portfolio-Übersicht plus eine Seite je Projekt | Must (MVP) |
| R-02 | Berichte | Zeitgesteuerter Versand per E-Mail an einen Verteiler | Should (V1) |
| R-03 | Berichte | KI-Zusammenfassung des Portfolios: Was hat sich geändert, wo besteht Handlungsbedarf | Should (V1) |
| R-04 | Berichte | Export nach Excel und PowerPoint | Could (später) |
| K-01 | Ressourcen | Personen und Rollen mit verfügbaren Personentagen pro Monat und groben Abwesenheiten | Must (MVP) |
| K-02 | Ressourcen | Ressourcenbedarf je Projekt wie im Projektantrag: Personentage je Rolle oder Person und Monat | Must (MVP) |
| K-03 | Ressourcen | Heatmap Auslastung Person bzw. Rolle × Monat (geplante gegen verfügbare Personentage), Überbuchung markiert | Must (MVP) |
| K-04 | Ressourcen | Engpass-Ansicht: welche Projekte wann um dieselben Personen oder Rollen konkurrieren | Must (MVP) |
| K-05 | Ressourcen | Bedarf auf Rollenebene später konkreten Personen zuordnen, mit Hinweis auf noch offene Zuordnungen | Should (V1) |
| K-06 | Ressourcen | Was-wäre-wenn: Projekt verschieben und Auswirkung auf die Auslastung sehen | Could (später) |
| K-07 | Ressourcen | Plan-Ist-Abgleich mit Jira-Worklogs oder Tempo | Could (später) |
| J-01 | Jira-Integration | Verbindung zu Jira Cloud (Standard); ein Jira-Space entspricht einem Projekt im Cockpit | Must (MVP) |
| J-02 | Jira-Integration | Sync (stündlich und manuell) von Status, Fortschritt, Fälligkeiten | Must (MVP) |
| J-03 | Jira-Integration | Deep Links zurück nach Jira | Must (MVP) |
| J-04 | Jira-Integration | Echtzeit-Updates per Webhook | Could (später) |
| J-05 | Jira-Integration | Abbildung je Space einstellbar: welche Vorgangstypen als Meilenstein, Arbeitspaket oder Risiko zählen und welche Status als erledigt; Vorlagen für Scrum-, Kanban- und Business-Spaces | Must (MVP) |
| A-01 | Administration | Login per Microsoft- oder Google-Konto (bei einer Jira-App: Jira-Konto) | Must (MVP) |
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
| Sicherheit | Jira-Zugriff nur lesend, Zugangsdaten verschlüsselt, Mandantentrennung in der Datenbank, tägliche Backups, externer Pentest vor dem ersten echten Kunden |
| Qualität ohne eigenes Entwicklerteam | Automatische Tests je Anforderung, Standarddienste statt Eigenbau, regelmäßige Updates der Bibliotheken, jede Änderung über Pull Request mit Testergebnis |
| Performance | Portfolio mit 200 Projekten lädt in unter 2 s; Sync von 10.000 Jira-Issues in unter 5 min |
| Einrichtung | Vom ersten Login bis zum ersten Portfolio unter 60 min, ohne Beratung |
| Sprache | Deutsch und Englisch, Berichte in beiden Sprachen |
| Benachrichtigungen | Zum Start nur E-Mail; Anbindung von Teams und Slack so vorsehen, dass sie später ohne Umbau dazukommt |
| Verfügbarkeit | 99,5 % im Monat, Statusseite |

## Datenmodell und Jira-Integration

Jira bleibt die Quelle für Umsetzung und Fortschritt, das Cockpit hält alles zur Steuerung. So muss niemand Daten doppelt pflegen, und das Tool funktioniert auch für Projekte ohne Jira.

| Entität | Kernfelder | Quelle |
| --- | --- | --- |
| Mandant | Name, Jira-Site, Einstellungen, KI an/aus | Cockpit |
| Nutzer | Name, E-Mail, Rolle | Cockpit (Login per SSO bzw. Jira-Konto) |
| Portfolio / Programm | Name, Verantwortliche, übergeordnete Ebene, zugeordnete Projekte | Cockpit |
| Projekt | Herkunft (Jira-Space oder manuell), Ziel, Nutzen, Scope, PL, Sponsor, Phase, Start, Ende, Budget, Priorität, Ampel | Cockpit; bei Jira-Projekten verknüpft mit genau einem Space |
| Space-Abbildung | Space-Key, Vorlage (Scrum, Kanban, Business), Vorgangstyp → Meilenstein / Arbeitspaket / Risiko, Status → erledigt, letzter Sync | Cockpit |
| Fortschritt | Issues gesamt/erledigt, überfällig, Blocker, Story Points | Jira (berechnet beim Sync über die Space-Abbildung) |
| Meilenstein | Name, Plan-Datum, Ist-Datum, optional Jira-Vorgang oder -Version | Cockpit, Datum optional aus Jira |
| Status-Update | Periode, Ampel, Erreichtes, Nächstes, Risiken, KI-Entwurf ja/nein | Cockpit |
| Risiko | Beschreibung, Wahrscheinlichkeit, Auswirkung, Maßnahme, Owner | Cockpit |
| Rolle | Bezeichnung (z. B. Backend, Projektleitung, Fachbereich) | Cockpit |
| Person | Name, Team, Rollen, verfügbare Personentage pro Monat, Abwesenheiten | Cockpit (später Import aus HR/Entra ID) |
| Ressourcenbedarf | Projekt, Rolle oder Person, Monat, Personentage | Cockpit (wie im Projektantrag) |
| Bericht | Typ, Zeitraum, Empfänger, PDF | Cockpit |

Technisch liest der Sync per Jira-REST-API (Suche per JQL) nur die nötigen Felder und speichert pro Projekt verdichtete Kennzahlen. Die Rohdaten der Tickets bleiben in Jira. Weil Spaces unterschiedlich aufgebaut sind, übersetzt die Space-Abbildung jeden Space in dasselbe Grundmodell (Meilensteine, Arbeitspakete, Risiken, offen/erledigt). Erst darauf bauen Ampeln und die Verdichtung auf Programm- und Portfolioebene auf.

## Technische Architektur

Offen ist noch, ob das Cockpit eine Jira-App (Forge, Vertrieb über den Atlassian Marketplace) oder ein eigenständiges Tool wird. Entschieden wird in Phase 1 nach einem technischen Test mit der eigenen Jira-Instanz. Bis dahin wird die Kernlogik (Grundmodell, Ampeln, Ressourcen) getrennt von der Jira-Anbindung gebaut, damit beide Wege offen bleiben.

Die Tendenz hat sich durch die Antworten verschoben. Da kein Entwickler im Team ist und alle Zielkunden Jira Cloud nutzen, spricht viel für eine Jira-App: Atlassian übernimmt Hosting, Login und einen Teil der Sicherheit, der Marketplace den Vertrieb. Daten der App können in Atlassians eigenem Speicher liegen, inklusive EU-Datenresidenz ([Atlassian](https://developer.atlassian.com/platform/forge/data-residency)). Dafür ist die App an Jira-Kunden gebunden und an die Grenzen der Plattform.

Variante eigenständige SaaS:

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
    M["E-Mail (extern; später Teams/Slack)"]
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

| Kriterium | Jira-App (Forge) | Eigenständige SaaS |
| --- | --- | --- |
| Vertrieb | Atlassian Marketplace eingebaut, Abrechnung über Atlassian | Direktvertrieb, eigene Abrechnung |
| Kundenkreis | nur Jira-Cloud-Kunden | auch Kunden ohne Jira |
| Projekte ohne Jira | möglich, Daten im App-Speicher (Forge SQL) | möglich |
| Betrieb und Sicherheit | Hosting, Login und Teile der Sicherheit übernimmt Atlassian | alles selbst verantwortet |
| Daten in der EU | über Atlassian-Datenresidenz | frei wählbares EU-Hosting |
| Login | Jira-Konto, nichts zu bauen | Microsoft- oder Google-Konto, selbst anzubinden |
| Gestaltung und Umfang | an Plattform-Limits gebunden (Laufzeit, Speicher, Oberfläche) | frei |
| Bau mit Claude Code | plattformspezifisch, weniger Beispiele | Standard-Web-Stack |

Stack, falls eigenständige SaaS (falls Jira-App: Forge mit TypeScript, Oberfläche als Custom UI in React, Daten in Forge SQL):

- **Web-App und API:** Next.js mit TypeScript
- **Datenbank:** PostgreSQL in der EU (z. B. Supabase oder Neon)
- **Hosting:** Vercel (Region Frankfurt) oder Hetzner
- **Login:** Microsoft Entra ID und Google über Auth.js
- **KI:** Claude API; für Verarbeitung in der EU über AWS Bedrock (Frankfurt) oder Google Vertex AI
- **PDF-Berichte:** React-PDF oder Playwright
- **Hintergrundjobs (Sync, Erinnerungen):** Job-Queue wie pg-boss oder Inngest

## Entscheidungen und offene Fragen

Sieben Grundsatzfragen sind seit 02.12.2026 geklärt, vier sind noch offen. Die Entscheidungen sind oben in Anforderungen, Datenmodell und Architektur eingearbeitet.

| Thema | Entscheidung | Wirkt auf |
| --- | --- | --- |
| Zielgruppe | Steuerungsebene: Management, PMO, Projektleiter. Jira-Projekte plus Projekte, die nur im Cockpit angelegt werden | P-01, P-02, S-03 |
| Pilot | Eigene Jira-Cloud-Instanz als Testinstanz, von Claude mit Beispiel-Spaces verschiedener Art befüllt | Vorgehen, nächste Schritte |
| Jira-Variante | Nur Jira Cloud (Standard) | J-01 |
| Projekt in Jira | Ein Space ist ein Projekt. Unterschiedlich aufgebaute Spaces werden über eine Space-Abbildung vereinheitlicht und auf Programme und Portfolios verdichtet | J-01, J-05, P-07 |
| Kapazität | Wie im Projektantrag: Personentage je Rolle oder Person und Monat | K-01 bis K-05 |
| Entwicklung | Komplett mit Claude Code, kein Entwickler im Team | Vorgehen, Qualität, Architektur |
| Benachrichtigungen | Zum Start E-Mail; Teams und Slack später | U-01, U-05 |

Noch offen:

- [ ] **Jira-App oder eigenes Tool:** Entscheidung nach technischem Test in Phase 1 (Kriterien siehe Architektur)
- [ ] **Vertrieb:** hängt an der Entscheidung oben; bei einer Jira-App läuft er über den Atlassian Marketplace
- [ ] **Preismodell:** pro Nutzer, pro PMO-Lizenz oder pro Anzahl Projekte; in den PMO-Gesprächen testen
- [ ] **Budget und Zeit:** Stunden pro Woche und Budget für Hosting, Tools und Pentest

## Nächste Schritte (2 Wochen)

Ziel: Das Problem ist bestätigt und ein klickbarer Prototyp ist von echten PMOs gesehen worden.

- [x] Grundsatzfragen beantwortet (02.12.2026)
- [x] Eigenes GitHub-Repository PMO-cockpit angelegt, getrennt von der ESG-Plattform
- [ ] Jira-Testinstanz mit 8–10 Beispiel-Spaces verschiedener Art befüllen (Scrum, Kanban, Business, Projekt mit Meilensteinen), inklusive Personen, Rollen und Personentagen
- [ ] Technischer Test: je ein Mini-Prototyp als Jira-App und als SaaS, der die Spaces liest und zu einem Portfolio zusammenführt; danach Entscheidung
- [ ] Klick-Prototyp der vier Kernansichten mit Daten aus der Testinstanz (Portfolio, Projektseite mit Update, Bericht, Kapazitäts-Heatmap)
- [ ] 5 Gespräche mit PMO-Leitungen führen, Prototyp zeigen, Preismodell testen
- [ ] Zeit- und Budgetrahmen festlegen
