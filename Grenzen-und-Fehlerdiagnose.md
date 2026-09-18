# Grenzen und Fehlerdiagnose

Eine Fehlermeldung ist nur nützlich, wenn sie sagt, **welcher Schritt** fehlgeschlagen ist, ob bereits Daten geändert wurden und wie der Zustand geprüft werden kann. Die folgenden Prüfpfade trennen Browserdarstellung, Anwendung, Datenbank und externe Dienste. Sie ersetzen keine Anmeldung mit einem autorisierten Testkonto und keine Einsicht in produktive Protokolle durch berechtigte Betreiber.

## Ein systematischer Prüfpfad

1. **Konkreten Vorgang festhalten:** Uhrzeit mit Zeitzone, Konto beziehungsweise Supportkontext, betroffene Datensatz-ID, Aktion, erwartetes und beobachtetes Ergebnis, Browser und App-Version. Keine Passwörter, Tokens, TOTP-Codes oder privaten Bewerbungstexte in öffentliche Tickets kopieren.
2. **Browserantwort prüfen:** Hat die Anfrage den Server erreicht? HTTP-Status, Endpunkt, Redirect, JSON-Vertrag und sichtbare Fehlermeldung vergleichen. Ein 404-HTML-Dokument darf nicht als gültiges KI-JSON behandelt werden.
3. **Persistenz prüfen:** Den betroffenen Datensatz nach erneutem Laden über seine ID öffnen. Ein Toast, ein Modelltext oder ein Buttonklick ist kein Schreibnachweis. Bei Mehrfachaktionen neu angelegte und geänderte Datensätze sowie Beziehungen zählen.
4. **Externe Wirkung prüfen:** E-Mail im autorisierten Testpostfach, Kalender im Zielkonto, Job-Room im Portal. Ein lokaler Status oder Logeintrag beweist die externe Wirkung nicht.
5. **Serverlog und Testfall:** Korrelation über die Fehlerreferenz oder Uhrzeit, konkrete Ausnahme und letzten erfolgreichen Schritt. Danach mit synthetischer Fixture einen reproduzierbaren Regressionstest ergänzen.

## Häufige Symptome

| Symptom | Mögliche Ursachen und Prüfungen |
| --- | --- |
| „KI ausführen“ leert Eingabe oder zeigt 404 | Netzwerkanfrage/Route, Antwortformat, JS-Fehler und Session/CSRF prüfen; Eingabe/Verlauf dürfen bei einem Fehler nicht still verloren gehen. |
| KI meldet Erfolg, Datensatz fehlt | Ausführungsresultat statt Modelltext lesen; erlaubte Tabelle/Felder, Besitzerkontext, Transaktion und erneute ID-Abfrage prüfen. |
| „Bewerbung vorbereiten“ kehrt zurück | Originalanalyse, Job-/Firmenbeziehung, CSRF, Redirect und Entwurfsanlage separat verfolgen; vorhandene Bewerbung und gelöschte Datensätze unterscheiden. |
| Manuelle Job-URL wird abgelehnt | Eingabe ist ein direkter Benutzerauftrag; Portalverfügbarkeit und Metadatenprüfung dürfen den Wunsch zur Anlage nicht mit unklarer Pauschalmeldung verwerfen. Roh- und bereinigte URL nachhalten. |
| Link aus Webseiten-Paste fehlt | HTML-, Plaintext- und `text/uri-list`-Kanäle der Zwischenablage vergleichen; sichere HTTP(S)-Linkziele erhalten. |
| HTML-Editor verwirft Text | HTML- und WYSIWYG-Puffer, Speichern, Autosave und Umschalten in beiden Richtungen prüfen. Im Zweifel vor Navigation sichern und erneut laden. |
| Report zeigt andere Spalten oder falsche Filter | Gespeicherte Feldauswahl/Reihenfolge, tatsächliche SQL-Projektion, Datentyp des Filters, Kartendarstellung und PDF/CSV auf denselben Reportstand prüfen. |
| Google Kalender enthält nur einige Termine | JeMa-Ereignisbestand und erwartete Projektion mit Zielkalender-ID, OAuth-Berechtigung, Sync-Fehler, Fremdereignissen und ETag-Konflikten vergleichen. |
| 2FA-Meldung trotz Login | Tatsächlichen Sessionstatus und TOTP-Validierung getrennt prüfen; niemals aus der Warnung allein „nicht eingeloggt“ folgern. |
| Dokumentversion bleibt `v1` | Neu angelegte Version, aktuelle Markierung, Dateispeicherung und Gültigkeitsintervalle als getrennte Schritte prüfen. |

## Was lokale Tests nicht nachweisen

Synthetische PHP- und Chromium-Tests prüfen Verträge und Regressionen, nicht die Qualität jeder realen OpenAI-Antwort, die aktuelle Erreichbarkeit externer Jobportale oder einen echten MariaDB-Rollback auf dem Produktivserver. Ein öffentlicher HTTP-200-Aufruf und passende Datei-Hashes bestätigen die ausgelieferten Dateien, nicht eine angemeldete Fachfunktion. Für Version 2.4.24 war zudem eine unabhängige SQL-Abnahme der neuen Dokumentspalte über den vorhandenen Connector nicht möglich; das dortige Sicherungsprofil zielte auf eine andere Datenbank. Siehe [Deployment und Betrieb](https://github.com/MLA62/JobSearch/wiki/Deployment-und-Betrieb).

Der komplette Neuaufbau aus leerer MariaDB ist noch nicht end-to-end belegt: historisches Schema und Runtime-DDL, der bereinigte UI-Sprachkatalog, private Storage-Rechte und Restore mit richtigem App-Schlüssel müssen gemeinsam getestet werden. Die historische Workflow-v6-Bestandsmigration ist nicht als produktiv ausgeführt dokumentiert. Diese Grenzen sind keine Aufforderung, produktive Daten ungesichert zu ändern.

## Daten- und Sicherheitsregeln bei der Diagnose

- Bei SQL-Fehlern nur freigegebene Tabellen- und Feldnamen verwenden; keine ungeprüften Modellvorschläge als SQL ausführen.
- HTML, Stellenanzeigen und eingefügte E-Mails als nicht vertrauenswürdige Daten behandeln. Speichern, Textvorschau und HTML-Rendering haben unterschiedliche Escaping-Regeln.
- Support im fremden Konto nur mit aktiver Freigabe. Direkte IDs und Downloads müssen dieselbe Besitzerprüfung wie Listen erfüllen.
- Such-Debugberichte sollen technische Kategorien und Zählungen enthalten, keine vollständigen Profile, E-Mails oder Zugangsdaten.
- Bei einer teilweise ausgeführten Massenaktion den tatsächlichen Commitstand und die fehlgeschlagenen Elemente konkret auflisten; nicht pauschal „nichts passiert“ oder „alles erledigt“ melden.

**Quellen:** [Testplan](https://github.com/MLA62/JobSearch/blob/main/docs/jobsearch/TESTING.md), [Deploymentnachweis](https://github.com/MLA62/JobSearch/blob/main/docs/jobsearch/DEPLOYMENT.md), [Programmdokumentation](https://github.com/MLA62/JobSearch/blob/main/docs/jobsearch/PROGRAMMDOKUMENTATION.md).
