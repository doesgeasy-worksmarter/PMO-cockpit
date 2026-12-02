# PMO-Cockpit für Jira – Vorgehen & Anforderungen (MVP)

Stand: 02.12.2026 · Version 6 (Gestaltung, Mobil, Steering-Markierung) · Quelle: [Anforderungsdokument in Claude](https://claude.ai/artifact/DvHxBv1dExBu827RUR9MTg)

> Diese Datei ist die Basis für die Umsetzung. Änderungen an Anforderungen werden hier per Pull Request gepflegt;
> IDs (z. B. `K-03`) bleiben stabil und werden in Commits, PRs und Tests referenziert.

## Produktidee

Das PMO-Cockpit (Arbeitstitel) ist ein schlankes Portfolio-Tool auf Jira Cloud, das ein PMO in unter einer Stunde einrichtet. Es zeigt alle wichtigen Projekte mit Ampel, holt wöchentliche Status-Updates mit KI-Entwurf ein, erzeugt den Bericht für den Lenkungsausschuss auf Knopfdruck und macht Ressourcen-Engpässe pro Monat sichtbar.

- **Problem:** PMOs bauen ihr Portfolio-Reporting in Excel und PowerPoint aus Jira-Daten zusammen, jede Woche von Hand. Wer wann wo überbucht ist, weiß niemand verlässlich.
- **Zielgruppe:** Die Steuerungsebene in Unternehmen mit Jira Cloud (Standard): Management, PMO und Projektleiter. Im Portfolio stehen alle Jira-Spaces und zusätzlich Projekte, die nur im Cockpit angelegt werden, weil sie nicht in Jira laufen. Zwei Segmente: Mittelstand mit 5–50 parallelen Projekten (schneller Start ohne Beratung) und Großunternehmen mit Hunderten bis über 1.000 Jira-Spaces an vielen Standorten, oft ohne übergeordnete Steuerung. Schwerpunkt DACH.
- **Lösung:** Steuerungsdaten (Ziele, Ampeln, Phasen, Meilensteine, Budget, Ressourcenbedarf, Entscheidungen) liegen im Cockpit, Umsetzungsdaten (Tickets, Fortschritt) kommen live aus Jira. Projekte ohne Jira werden mit denselben Feldern direkt im Cockpit geführt.
- **Abgrenzung:** BigPicture und Tempo sind mächtig, aber aufwendig in Einführung und Pflege. Meisterplan ist ein starkes Portfolio-Tool für eigene Ressourcenmanager (ab 600 $ pro Monat für 50 Ressourcen). Atlassian Home liefert Status-Kommunikation, aber keine Portfolio-Steuerung. Microsoft hat Project Online am 30.09.2026 eingestellt; der Nachfolger Planner Premium hat Gantt und Portfolios, aber kaum Ressourcenmanagement. Dadurch suchen gerade viele PMOs eine Alternative. Viele Großunternehmen verbinden Jira mit Power BI und aktualisieren mehrmals täglich. Das zeigt den Stand, steuert aber nicht: keine Statusberichte, keine Entscheidungen, keine Ressourcenplanung. Das Cockpit ergänzt Power BI, statt es zu ersetzen (R-06): Power BI zeigt, das Cockpit steuert. Der eigentliche Gegner ist Excel: Das Cockpit muss schneller sein als die Excel-Liste.

### Positionierung und Mehrwert

**„Das Steuerungs-Cockpit für Unternehmen mit vielen Projekten: Statusberichte in 5 Minuten statt 60, Steering-Meetings fertig vorbereitet, alle Projekte in einer Sicht – ob in Jira oder nicht.“**

Gantt, Heatmap und Ampeln haben alle Tools. Der Mehrwert liegt nicht in mehr Funktionen, sondern in weniger Arbeit:

1. **Reporting fast ohne Aufwand:** Projektleiter sprechen ihren Status ein oder bestätigen einen KI-Entwurf aus Jira, statt wöchentlich PowerPoint zu bauen. Bei 20 Projektleitern sind das rund 80 Stunden im Monat. (U-02, U-03, U-06)
2. **Steering-Meeting fertig vorbereitet:** Rote Projekte, Entscheidungsbedarf und Engpässe ergeben automatisch die Agenda; Entscheidungen und Maßnahmen werden im Tool festgehalten. (O-01, E-01 bis E-03, S-05)
3. **Ein Portfolio für alle Projekte:** Jira-Projekte, Projekte ohne Jira und künftig Umsteiger aus MS Project in einer Sicht, vom Mittelstand bis zu über 1.000 Spaces an vielen Standorten, auf Deutsch, mit Daten in der EU. (P-01, S-03, I-02)

Diese drei Punkte entscheiden über Prioritäten: Was keinen davon stärkt, kommt später. Sie gelten als Annahme, bis die PMO-Gespräche sie bestätigen.

## Vorgehen

Erst das Problem bestätigen, dann bauen: Bis zum ersten Code vergehen nur drei Wochen, aber jedes Gate verhindert, dass Monate in etwas fließen, das niemand kauft.

```mermaid
flowchart TD
    P1["1 · Discovery (2 Wochen)<br/>5–10 Gespräche mit PMO-Leitungen, Positionierung und Produktform bestätigen"]
    G1{{"Gate: mind. 5 PMOs bestätigen das Problem und würden testen"}}
    P2["2 · Klick-Prototyp (1 Woche)<br/>Vier Kernansichten mit Daten aus der Jira-Testinstanz"]
    G2{{"Gate: 2–3 Unternehmen sagen einen Pilot mit echten Jira-Daten zu"}}
    P3["3 · MVP-Entwicklung (8–10 Wochen)<br/>Die 32 Must-Anforderungen: Zeitplan, Standardbericht, Budget, Heatmap"]
    G3{{"Gate: Sicherheitscheck bestanden, Pilotkunden eingerichtet"}}
    P4["4 · Pilot (8 Wochen)<br/>Wöchentliche Nutzung, Release alle 2 Wochen"]
    G4{{"Gate: Pilotkunden nutzen es wöchentlich und wollen zahlen"}}
    P5["5 · Markteintritt (ab Monat 6)<br/>Pentest, AV-Vertrag, Preisseite, Vertrieb"]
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

71 Anforderungen in 12 Modulen. Die 32 Must-Anforderungen bilden den MVP, alles andere kommt nach dem Pilot.

Leitlinie für den Umfang: Das Cockpit plant auf Steuerungsebene, also Phasen, Kernmeilensteine, Budget und Personentage. Aufgabenplanung bleibt in Jira. So wird es kein zweites MS Project, sondern die einfache Sicht darüber.

| ID | Modul | Anforderung | Priorität |
| --- | --- | --- | --- |
| P-01 | Portfolio | Portfolio-Liste aller Projekte (Jira-Spaces und manuelle Projekte) mit Gesamtampel und Teilampeln (Scope, Termin, Budget, Ressourcen), Phase, Projektleiter, Enddatum | Must (MVP) |
| P-02 | Portfolio | Filtern und Gruppieren nach Programm, Bereich, Priorität, Phase, Ampel, Herkunft (Jira oder manuell) | Must (MVP) |
| P-03 | Portfolio | Portfolio-Timeline: alle Projekte als Balken mit Phasen und Kernmeilensteinen | Must (MVP) |
| P-04 | Portfolio | Ampel-Vorschlag aus Jira-Daten (Verzug, überfällige Meilensteine, Blocker), manuell übersteuerbar mit Begründung | Should (V1) |
| P-05 | Portfolio | Ampel-Historie und Trend pro Projekt | Should (V1) |
| P-06 | Portfolio | Priorisierung per Score (Nutzen, Dringlichkeit, Risiko) | Could (später) |
| P-07 | Portfolio | Ebenen über den Projekten: Programme und Portfolios frei anlegen, Projekte zuordnen, Kennzahlen, Ampeln und Ressourcenbedarf auf diese Ebene verdichten | Must (MVP) |
| P-08 | Portfolio | Frühwarnung bei Mustern: Ampel seit drei Updates gelb, Meilenstein mehrfach verschoben, Update überfällig | Should (V1) |
| P-09 | Portfolio | KI-Assistent „Frag dein Portfolio“: Fragen in normaler Sprache, Antworten mit Verweis auf die Projekte | Could (später) |
| P-12 | Portfolio | Projekt mit einem Klick als „wichtig für das Steering“ markieren, auch am Handy; es erscheint dann automatisch im Steuerungs-Dashboard (O-01) und in der Steering-Agenda (E-02) | Must (MVP) |
| O-01 | Übersichten | Steuerungs-Dashboard für das Multiprojekt-Steering: als wichtig markierte und alle roten Projekte mit Fortschritt, kritischem Pfad, offenen Entscheidungen und Ressourcen-Engpässen auf einen Blick | Must (MVP) |
| O-02 | Übersichten | Startseite je Rolle: PMO (fehlende Updates, Konflikte), Projektleiter (meine Projekte, fällige Updates), Linienleitung (mein Team) | Should (V1) |
| O-03 | Übersichten | Mobile Nutzung: Dashboard und Projekte lesen, Status-Update abgeben, Projekt als wichtig markieren und kommentieren, am Handy genauso einfach wie am Laptop | Must (MVP) |
| G-01 | Zeitplan | Zeitplan je Projekt auf Steuerungsebene: Phasen und Kernmeilensteine als Gantt, Start und Ende per Drag-and-Drop verschieben und verlängern | Must (MVP) |
| G-02 | Zeitplan | Abhängigkeiten zwischen Phasen und Meilensteinen, auch projektübergreifend (Ende-Start, mit Puffer) | Should (V1) |
| G-03 | Zeitplan | Automatisches Umplanen: Verschiebt sich ein Termin, verschieben sich abhängige Termine mit; Vorschau der Folgen und Bestätigung vor dem Speichern | Should (V1) |
| G-04 | Zeitplan | Kritischen Pfad je Projekt und projektübergreifend hervorheben | Should (V1) |
| G-05 | Zeitplan | Basisplan speichern und Abweichung zwischen Basisplan und aktuellem Plan anzeigen | Should (V1) |
| G-06 | Zeitplan | Phasenmodell mit Gates einstellbar (z. B. Initiierung, Planung, Umsetzung, Abschluss), Checkliste je Gate | Should (V1) |
| S-01 | Steckbrief | Ziel, Nutzen, Scope, Projektleiter, Sponsor, Start, Ende, Plan-Budget | Must (MVP) |
| S-02 | Steckbrief | Meilensteine mit Plan- und Ist-Datum, optional mit Jira-Epic oder -Version verknüpft | Must (MVP) |
| S-03 | Steckbrief | Projekte ohne Jira direkt im Cockpit anlegen und pflegen, mit denselben Feldern, Meilensteinen und Status-Updates wie Jira-Projekte | Must (MVP) |
| S-04 | Steckbrief | Risiken und Issues (Wahrscheinlichkeit, Auswirkung, Maßnahme, Owner) | Should (V1) |
| S-05 | Steckbrief | Entscheidungslog je Projekt und für das Steering: Entscheidung, Datum, Gremium, Begründung, betroffene Projekte | Should (V1) |
| S-06 | Steckbrief | Change Requests: Scope-Änderung beantragen, bewerten und genehmigen, mit Wirkung auf Termin und Budget | Could (später) |
| S-07 | Steckbrief | Projektabschluss mit Zielerreichung und Lessons Learned | Could (später) |
| U-01 | Status-Updates | Update-Rhythmus je Projekt (wöchentlich, 14-tägig) mit Erinnerung per E-Mail | Must (MVP) |
| U-02 | Status-Updates | Standardisierter Statusbericht: feste Dimensionen Scope, Termin, Budget und Ressourcen mit Ampel und Kommentar, Fortschritt in %, Erreichtes, Nächstes, Risiken, Entscheidungsbedarf; vorbefüllt aus den hinterlegten Daten | Must (MVP) |
| U-03 | Status-Updates | KI-Entwurf des Updates aus der Jira-Aktivität der Periode; Projektleiter prüft und sendet | Must (MVP) |
| U-04 | Status-Updates | PMO-Übersicht fehlender Updates | Must (MVP) |
| U-05 | Status-Updates | Erinnerungen und Zusammenfassungen zusätzlich in Microsoft Teams oder Slack | Could (später) |
| U-06 | Status-Updates | Spracheingabe: Projektleiter spricht den Status ein, die KI überträgt ihn in den Standardbericht zur Prüfung | Should (V1) |
| U-07 | Status-Updates | Kommentare und @Erwähnungen an Projekten; E-Mail, wenn ein Projekt auf Rot wechselt | Should (V1) |
| E-01 | Entscheidungen und Steering | Entscheidungsbedarf aus den Status-Updates sammeln und als Liste für das Steering anzeigen | Must (MVP) |
| E-02 | Entscheidungen und Steering | Steering-Meeting: Agenda automatisch aus wichtigen und roten Projekten sowie dem Entscheidungsbedarf, Protokoll mit Entscheidungen (ins Entscheidungslog S-05) und Maßnahmen | Should (V1) |
| E-03 | Entscheidungen und Steering | Maßnahmen aus dem Steering mit Owner, Termin und Status nachverfolgen | Should (V1) |
| B-01 | Budget | Budget je Projekt manuell: Plan, Ist und Prognose; Budgetampel daraus berechnet | Must (MVP) |
| B-02 | Budget | Ist-Kosten per Excel- oder CSV-Import aktualisieren | Should (V1) |
| B-03 | Budget | SAP-Anbindung für Ist-Kosten (z. B. S/4HANA, PS/CO), Ausbaustufe 2 oder 3 | Could (später) |
| R-01 | Berichte | Lenkungsausschuss-Bericht als PDF: Portfolio-Übersicht plus eine Seite je Projekt im Standardformat (U-02) | Must (MVP) |
| R-02 | Berichte | Zeitgesteuerter Versand per E-Mail an einen Verteiler | Should (V1) |
| R-03 | Berichte | KI-Zusammenfassung des Portfolios: Was hat sich geändert, wo besteht Handlungsbedarf | Should (V1) |
| R-04 | Berichte | Export nach Excel und PowerPoint | Could (später) |
| R-05 | Berichte | Berichtsvorlage je Mandant festlegen: Logo, Abschnitte, Reihenfolge | Should (V1) |
| K-01 | Ressourcen | Personen und Rollen mit verfügbaren Personentagen pro Monat und groben Abwesenheiten | Must (MVP) |
| K-02 | Ressourcen | Ressourcenbedarf je Projekt wie im Projektantrag: Personentage je Rolle oder Person und Monat | Must (MVP) |
| K-03 | Ressourcen | Heatmap Auslastung Person bzw. Rolle × Monat (geplante gegen verfügbare Personentage), Überbuchung markiert | Must (MVP) |
| K-04 | Ressourcen | Engpass-Ansicht: welche Projekte wann um dieselben Personen oder Rollen konkurrieren | Must (MVP) |
| K-05 | Ressourcen | Bedarf auf Rollenebene später konkreten Personen zuordnen, mit Hinweis auf noch offene Zuordnungen | Should (V1) |
| K-06 | Ressourcen | Was-wäre-wenn: Projekt verschieben und Auswirkung auf die Auslastung sehen | Could (später) |
| K-07 | Ressourcen | Plan-Ist-Abgleich mit Jira-Worklogs oder Tempo | Could (später) |
| I-01 | Projektanträge | Projektantrag: Idee mit Nutzen, Kosten und Personentagen erfassen, bewerten und freigeben; freigegebene Anträge werden zu Projekten | Should (V1) |
| I-02 | Projektanträge | Bestehende Projektlisten aus Excel und MS Project importieren | Should (V1) |
| J-01 | Jira-Integration | Verbindung zu Jira Cloud (Standard); ein Jira-Space entspricht einem Projekt im Cockpit | Must (MVP) |
| J-02 | Jira-Integration | Sync (stündlich und manuell) von Status, Fortschritt, Fälligkeiten | Must (MVP) |
| J-03 | Jira-Integration | Deep Links zurück nach Jira | Must (MVP) |
| J-04 | Jira-Integration | Echtzeit-Updates per Webhook | Could (später) |
| J-05 | Jira-Integration | Abbildung je Space einstellbar: welche Vorgangstypen als Meilenstein, Arbeitspaket oder Risiko zählen und welche Status als erledigt; Vorlagen für Scrum-, Kanban- und Business-Spaces | Must (MVP) |
| A-01 | Administration | Login per Microsoft- oder Google-Konto (bei einer Jira-App: Jira-Konto) | Must (MVP) |
| A-02 | Administration | Rollen und Rechte: Admin, PMO, Projektleiter, Leser; Budgetdaten nur für berechtigte Rollen | Must (MVP) |
| A-03 | Administration | Mandantentrennung in der Datenbank ab Tag 1 | Must (MVP) |
| A-04 | Administration | Ampelkriterien und Zusatzfelder konfigurierbar | Should (V1) |
| A-05 | Administration | Audit-Log aller Änderungen | Should (V1) |

### Zusätzlich für große Portfolios

Großunternehmen haben über 1.000 Spaces an vielen Standorten. Dafür braucht es Massen-Einrichtung, Organisationsstruktur, Rechte nach Standort und eine Brücke zu Power BI.

| ID | Modul | Anforderung | Priorität |
| --- | --- | --- | --- |
| P-10 | Portfolio | Organisationsstruktur als Dimension: Gesellschaft, Standort, Bereich; Filter und Verdichtung danach | Must (MVP) |
| P-11 | Portfolio | Ansichten für sehr viele Projekte: gespeicherte Filter, Verdichtung statt endloser Listen, Timeline nach Gruppen auf- und zuklappbar | Should (V1) |
| J-06 | Jira-Integration | Inkrementeller Sync: nur seit dem letzten Abgleich geänderte Vorgänge, mehrmals täglich (z. B. alle 15 min), unter Beachtung der Jira-API-Limits | Must (MVP) |
| J-07 | Jira-Integration | Massen-Einrichtung: Regeln, welche Spaces als Projekt zählen (z. B. nach Jira-Projektkategorie, ohne archivierte oder Service-Spaces), und automatische Zuweisung der Space-Abbildung nach Kategorie | Must (MVP) |
| J-08 | Jira-Integration | Mehrere Jira-Cloud-Sites je Mandant (z. B. je Standort oder Gesellschaft) | Should (V1) |
| R-06 | Berichte | Anbindung an Power BI und andere BI-Tools: Cockpit-Daten (Ampeln, Updates, Entscheidungen, Ressourcen) als Datenquelle bereitstellen | Should (V1) |
| A-06 | Administration | Rechte nach Organisationseinheit: z. B. Standortleitung sieht nur ihren Standort, Management alles verdichtet | Should (V1) |
| A-07 | Administration | Unternehmens-Login per SAML bzw. Entra ID und automatische Nutzerverwaltung (SCIM) | Should (V1) |

## Nicht-funktionale Anforderungen

Für DACH-Kunden entscheiden Datenschutz und schnelle Einrichtung über den Kauf, nicht die Feature-Anzahl.

| Bereich | Anforderung |
| --- | --- |
| Datenschutz | Hosting in der EU (z. B. Frankfurt), AV-Vertrag, nur benötigte Jira-Felder speichern (keine Kommentare, keine Anhänge) |
| KI | Verarbeitung in der EU möglich, kein Training mit Kundendaten, pro Mandant abschaltbar |
| Sicherheit | Jira-Zugriff nur lesend, Zugangsdaten verschlüsselt, Mandantentrennung in der Datenbank, tägliche Backups, externer Pentest vor dem ersten echten Kunden |
| Qualität ohne eigenes Entwicklerteam | Automatische Tests je Anforderung, Standarddienste statt Eigenbau, regelmäßige Updates der Bibliotheken, jede Änderung über Pull Request mit Testergebnis |
| Performance | Portfolio mit 2.000 Projekten lädt in unter 3 s; erster Abgleich von 500.000 Jira-Vorgängen in unter 2 h, danach Änderungen alle 15 min |
| Skalierung | Ausgelegt für Mandanten mit über 1.000 Projekten, mehreren Jira-Sites und Tausenden Nutzern; Lasttest mit künstlich erzeugten Daten vor dem ersten Großkunden |
| Großkunden-Anforderungen | Unternehmens-Login (SAML, SCIM), Audit-Log; Nachweise wie ISO 27001 später, sobald Großkunden sie verlangen |
| Einrichtung | Mittelstand: vom ersten Login bis zum ersten Portfolio unter 60 min, ohne Beratung. Großunternehmen: Massen-Einrichtung per Regeln statt Space für Space |
| Sprache | Deutsch und Englisch, Berichte in beiden Sprachen |
| Benachrichtigungen | Zum Start nur E-Mail; Anbindung von Teams und Slack so vorsehen, dass sie später ohne Umbau dazukommt |
| Verfügbarkeit | 99,5 % im Monat, Statusseite |
| Gestaltung | Einfach, modern und wertig: klare Typografie, viel Weißraum, wenige ruhige Farben; Ampeln immer zusätzlich mit Text oder Symbol (barrierefrei); fertige, hochwertige Komponentenbibliothek statt Eigenbau; jede Kernaufgabe in höchstens drei Klicks |
| Mobil | Für das Handy gebaut, nicht nachträglich angepasst: Dashboard lesen, Status abgeben (auch per Sprache), Projekt als wichtig markieren und kommentieren ohne Einschränkung; später als App auf dem Startbildschirm installierbar |

## Datenmodell und Jira-Integration

Jira bleibt die Quelle für Umsetzung und Fortschritt, das Cockpit hält alles zur Steuerung. So muss niemand Daten doppelt pflegen, und das Tool funktioniert auch für Projekte ohne Jira.

| Entität | Kernfelder | Quelle |
| --- | --- | --- |
| Mandant | Name, Einstellungen, Berichtsvorlage, KI an/aus | Cockpit |
| Jira-Site | Mandant, Adresse, Zugang, Regeln für Massen-Einrichtung (welche Spaces zählen, Vorlage nach Kategorie), letzter Abgleich | Cockpit |
| Organisationseinheit | Typ (Gesellschaft, Standort, Bereich), Name, übergeordnete Einheit | Cockpit (später Import aus HR/Entra ID) |
| Nutzer | Name, E-Mail, Rolle, Organisationseinheiten mit Leserecht | Cockpit (Login per SSO, später SCIM) |
| Portfolio / Programm | Name, Verantwortliche, übergeordnete Ebene, zugeordnete Projekte | Cockpit |
| Projektantrag | Idee, Nutzen, Kosten, Personentage, Bewertung, Freigabestatus | Cockpit |
| Projekt | Herkunft (Jira-Space oder manuell), Organisationseinheit, Ziel, Nutzen, Scope, PL, Sponsor, Phasenmodell, Start, Ende, Priorität, Ampeln | Cockpit; bei Jira-Projekten verknüpft mit genau einem Space |
| Space-Abbildung | Site, Space-Key, Kategorie, Vorlage (Scrum, Kanban, Business), Vorgangstyp → Meilenstein / Arbeitspaket / Risiko, Status → erledigt | Cockpit |
| Fortschritt | Issues gesamt/erledigt, überfällig, Blocker, Story Points | Jira (inkrementell abgeglichen über die Space-Abbildung) |
| Phase | Projekt, Name, Start, Ende, Gate mit Checkliste | Cockpit |
| Meilenstein | Projekt, Name, Plan-Datum, Ist-Datum, optional Jira-Vorgang oder -Version | Cockpit, Datum optional aus Jira |
| Abhängigkeit | Vorgänger, Nachfolger (Phase oder Meilenstein, auch projektübergreifend), Puffer in Tagen | Cockpit |
| Basisplan | Zeitpunkt, gespeicherte Termine aller Phasen und Meilensteine | Cockpit |
| Status-Update | Periode, Ampeln Scope/Termin/Budget/Ressourcen mit Kommentar, Fortschritt %, Erreichtes, Nächstes, Risiken, Entscheidungsbedarf, Quelle (Formular, KI-Entwurf, Sprache) | Cockpit |
| Risiko | Beschreibung, Wahrscheinlichkeit, Auswirkung, Maßnahme, Owner | Cockpit |
| Entscheidung | Datum, Gremium, Inhalt, Begründung, betroffene Projekte | Cockpit (aus Status-Updates und Steering) |
| Maßnahme | Inhalt, Owner, Termin, Status, Herkunft (Steering-Meeting) | Cockpit |
| Budget | Projekt, Plan, Ist, Prognose, Stand | Cockpit (manuell, später Import aus Excel oder SAP) |
| Rolle | Bezeichnung (z. B. Backend, Projektleitung, Fachbereich) | Cockpit |
| Person | Name, Organisationseinheit, Rollen, verfügbare Personentage pro Monat, Abwesenheiten | Cockpit (später Import aus HR/Entra ID) |
| Ressourcenbedarf | Projekt, Rolle oder Person, Monat, Personentage | Cockpit (wie im Projektantrag) |
| Bericht | Typ, Zeitraum, Empfänger, PDF | Cockpit |

Technisch liest der Sync per Jira-REST-API (Suche per JQL) nur die nötigen Felder und speichert pro Projekt verdichtete Kennzahlen. Die Rohdaten der Tickets bleiben in Jira. Weil Spaces unterschiedlich aufgebaut sind, übersetzt die Space-Abbildung jeden Space in dasselbe Grundmodell (Meilensteine, Arbeitspakete, Risiken, offen/erledigt). Erst darauf bauen Ampeln und die Verdichtung auf Programm- und Portfolioebene auf.

## Technische Architektur

Empfehlung (vorläufig, endgültig nach den PMO-Gesprächen): ein eigenes Tool mit Jira als erster und bester Anbindung. Die Anforderungen gehen über Jira hinaus (Projekte ohne Jira, Import aus MS Project, später SAP), und die Umsteiger von Project Online arbeiten oft nicht oder nur teilweise mit Jira. Als Jira-App wäre das Cockpit auf Jira-Kunden beschränkt und würde direkt mit Atlassian konkurrieren, das Kapazitätsplanung und Budgets gerade selbst in Jira einführt. Dazu kommt die Größe: Bei über 1.000 Spaces stößt eine Jira-App eher an Plattformgrenzen (Laufzeit, Speicher) als ein eigenes Tool.

Ohne eigenen Entwickler gilt: fertige Dienste für Login, Datenbank und Hosting nutzen, nichts davon selbst bauen. Die Kernlogik bleibt von der Jira-Anbindung getrennt, damit weitere Quellen (MS Planner, Excel, SAP) dazukommen können. Eine kleine Jira-App kann später zusätzlich als Vertriebsweg über den Atlassian Marketplace dienen; Forge würde dabei EU-Datenresidenz unterstützen ([Atlassian](https://developer.atlassian.com/platform/forge/data-residency)).

Eigenes Tool: eine Web-App in der EU, die Jira nur liest.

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

Stack für das eigene Tool (vorläufig):

- **Web-App und API:** Next.js mit TypeScript; Oberfläche mit einer fertigen Komponentenbibliothek (z. B. shadcn/ui mit Tailwind), von Anfang an für das Handy ausgelegt
- **Datenbank:** PostgreSQL in der EU (z. B. Supabase oder Neon)
- **Hosting:** Vercel (Region Frankfurt) oder Hetzner
- **Login:** Microsoft Entra ID und Google über Auth.js
- **KI:** Claude API; für Verarbeitung in der EU über AWS Bedrock (Frankfurt) oder Google Vertex AI
- **PDF-Berichte:** React-PDF oder Playwright
- **Hintergrundjobs (Sync, Erinnerungen):** Job-Queue wie pg-boss oder Inngest

## Entscheidungen und offene Fragen

Elf Grundsatzfragen sind seit 02.12.2026 geklärt, drei sind noch offen. Die Entscheidungen sind oben in Anforderungen, Datenmodell und Architektur eingearbeitet.

| Thema | Entscheidung | Wirkt auf |
| --- | --- | --- |
| Positionierung | Drei Mehrwerte: Reporting fast ohne Aufwand, Steering fertig vorbereitet, ein Portfolio für alle Projekte. Sie steuern die Prioritäten | Produktidee, alle Module |
| Produktform | Eigenes Tool mit Jira als erster Anbindung (vorläufig, endgültig nach den PMO-Gesprächen); Jira-App später optional als Vertriebsweg | Architektur, Vertrieb |
| Zielgruppe | Steuerungsebene: Management, PMO, Projektleiter. Jira-Projekte plus Projekte, die nur im Cockpit angelegt werden. Mittelstand und Großunternehmen (über 1.000 Spaces, viele Standorte) | P-01, P-02, S-03 |
| Pilot | Eigene Jira-Cloud-Instanz als Testinstanz, von Claude mit Beispiel-Spaces verschiedener Art befüllt | Vorgehen, nächste Schritte |
| Jira-Variante | Nur Jira Cloud (Standard) | J-01 |
| Projekt in Jira | Ein Space ist ein Projekt. Unterschiedlich aufgebaute Spaces werden über eine Space-Abbildung vereinheitlicht und auf Programme und Portfolios verdichtet | J-01, J-05, P-07 |
| Kapazität | Wie im Projektantrag: Personentage je Rolle oder Person und Monat | K-01 bis K-05 |
| Entwicklung | Komplett mit Claude Code, kein Entwickler im Team | Vorgehen, Qualität, Architektur |
| Benachrichtigungen | Zum Start E-Mail; Teams und Slack später | U-01, U-05 |
| Zeitplanung | MS-Project-Funktionen vereinfacht (Gantt, Drag-and-Drop, Abhängigkeiten, Umplanen), aber nur für Phasen und Kernmeilensteine, keine Aufgabenplanung | G-01 bis G-06 |
| Budget | Zuerst manuell (Plan, Ist, Prognose), dann Excel-Import, SAP in Ausbaustufe 2 oder 3 | B-01 bis B-03 |

Noch offen:

- [ ] **Bestätigung von Produktform und Positionierung:** in den PMO-Gesprächen mit vier Prüffragen: Wie viele Stunden kostet das Reporting heute? Wie wird das Steering vorbereitet? Welcher Anteil der Projekte läuft nicht in Jira? Was würdet ihr zahlen?
- [ ] **Preismodell:** pro Nutzer, pro PMO-Lizenz oder pro Anzahl Projekte; in den Gesprächen testen
- [ ] **Budget und Zeit:** Stunden pro Woche und Budget für Hosting, Tools und Pentest

## Nächste Schritte (2 Wochen)

Ziel: Das Problem ist bestätigt und ein klickbarer Prototyp ist von echten PMOs gesehen worden.

- [x] Grundsatzfragen beantwortet, Positionierung und Produktform festgelegt (02.12.2026)
- [x] Eigenes GitHub-Repository PMO-cockpit angelegt, getrennt von der ESG-Plattform
- [ ] Gesprächsleitfaden für die PMO-Gespräche mit den vier Prüffragen erstellen
- [ ] Jira-Testinstanz mit 8–10 Beispiel-Spaces verschiedener Art befüllen (Scrum, Kanban, Business, Projekt mit Meilensteinen), inklusive Personen, Rollen und Personentagen; zusätzlich ein künstlich erzeugter Datensatz mit 1.000 Projekten an mehreren Standorten für den Lasttest
- [ ] Klick-Prototyp der vier Kernansichten mit Daten aus der Testinstanz, mit Fokus auf die drei Mehrwerte (Portfolio, Statusbericht per Sprache oder KI-Entwurf, Steering-Agenda, Kapazitäts-Heatmap)
- [ ] 5 Gespräche mit PMO-Leitungen führen, auch mit Umsteigern von Project Online und 1–2 Großunternehmen, die heute Power BI auf Jira nutzen; Prototyp zeigen, Preismodell testen
- [ ] Zeit- und Budgetrahmen festlegen
