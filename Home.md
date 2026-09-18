# JeMa Jobs – deutschsprachiges Wiki

JeMa Jobs ist ein privates, benutzergetrenntes CRM für Stellensuche und Bewerbungen. Es verbindet Suchprofil, Stellen, Firmen, Kontakte, Unterlagen, Bewerbungen, Kommunikation, Termine und Auswertungen. Dieses Wiki richtet sich sowohl an Anwenderinnen und Anwender als auch an Personen, die die Anwendung entwickeln oder betreiben.

**Dokumentationsstand:** 18. September 2026. Grundlage ist der geprüfte Repository-Stand [`a51c858`](https://github.com/MLA62/JobSearch/commit/a51c858328b4fd88a60d69d5dcd934bd256146b3), Anwendungsversion **2.4.24**. Das Wiki beschreibt diesen Stand, nicht automatisch spätere Änderungen. Die laufende Anwendung ist unter [jobs.jema.business](https://jobs.jema.business) erreichbar; ein Git-Commit allein ist kein Deployment.

## Einstieg nach Aufgabe

| Ich möchte … | Kapitel |
| --- | --- |
| mich einarbeiten und die ersten Datensätze anlegen | [Schnellstart](https://github.com/MLA62/JobSearch/wiki/Schnellstart) |
| mein Profil und meine Suchwünsche pflegen | [Konto und Profil](https://github.com/MLA62/JobSearch/wiki/Konto-und-Profil) |
| Stellen finden, importieren oder manuell erfassen | [Stellensuche und Import](https://github.com/MLA62/JobSearch/wiki/Stellensuche-und-Import) |
| Arbeitgeber, Vermittler, Personen und Aktivitäten verwalten | [Firmen und Kontakte](https://github.com/MLA62/JobSearch/wiki/Firmen-und-Kontakte) |
| eine Bewerbung vorbereiten, senden und nachverfolgen | [Bewerbungen und Workflow](https://github.com/MLA62/JobSearch/wiki/Bewerbungen-und-Workflow) |
| Lebensläufe und andere Dateien versionieren und zuordnen | [Dokumente und Versionen](https://github.com/MLA62/JobSearch/wiki/Dokumente-und-Versionen) |
| Nachfassen, Gespräche und Kalenderverbindungen pflegen | [Kalender und Job-Room](https://github.com/MLA62/JobSearch/wiki/Kalender-und-Job-Room) |
| Daten auswerten oder ein Dossier erstellen | [Reports und Dossier](https://github.com/MLA62/JobSearch/wiki/Reports-und-Dossier) |
| Benutzer verwalten oder die Admin-KI einsetzen | [Admin-KI und Support](https://github.com/MLA62/JobSearch/wiki/Admin-KI-und-Support) |

## Für Entwicklung und Betrieb

| Thema | Kapitel |
| --- | --- |
| Schutz privater Daten, Rechte und Freigaben | [Sicherheit und Datenschutz](https://github.com/MLA62/JobSearch/wiki/Sicherheit-und-Datenschutz) |
| Request, Komponenten und Integrationen | [Technische Architektur](https://github.com/MLA62/JobSearch/wiki/Technische-Architektur) |
| Tabellen, Beziehungen und Schnittstellen | [Datenmodell und Schnittstellen](https://github.com/MLA62/JobSearch/wiki/Datenmodell-und-Schnittstellen) |
| lokale Arbeit, Generatoren und Regressionen | [Entwicklung und Tests](https://github.com/MLA62/JobSearch/wiki/Entwicklung-und-Tests) |
| Freigabe, Deployment, Rücknahme und Betrieb | [Deployment und Betrieb](https://github.com/MLA62/JobSearch/wiki/Deployment-und-Betrieb) |
| fünf Oberflächensprachen und Hilfesystem | [Sprache und Hilfe](https://github.com/MLA62/JobSearch/wiki/Sprache-und-Hilfe) |
| Fehlersuche, offene Grenzen und Begriffe | [Grenzen und Fehlerdiagnose](https://github.com/MLA62/JobSearch/wiki/Grenzen-und-Fehlerdiagnose) · [Glossar](https://github.com/MLA62/JobSearch/wiki/Glossar) |

## Die wichtigsten fachlichen Unterscheidungen

- Eine **Stelle** beschreibt ein Angebot. Eine **Bewerbung** ist ein eigener Vorgang zu einer Stelle. Ein Job kann bestehen, ohne dass eine Bewerbung gesendet wurde.
- **Entwurf** und **Bereit** sind keine Versandnachweise. `Gesendet am` bezeichnet nur eine tatsächlich versendete oder extern bestätigte Einreichung.
- **Nachfassen** und jedes **Bewerbungsgespräch** sind eigene datierte Termine. Ein Status oder eine angezeigte nächste Aufgabe erzeugt nicht automatisch einen Termin.
- Eine **Dokumentzuordnung** oder ein heruntergeladenes ZIP ist noch kein Versand. Ein **Kontakt-Log-Eintrag** ist nicht automatisch eine gesendete E-Mail.
- **Im Job-Room erfasst** ist eine Bestätigung der manuellen Portalpflege; JeMa überträgt die Bewerbung nicht selbst an das externe Job-Room.
- Die **App-Sprache** übersetzt Oberflächentexte, nicht bereits gespeicherte Stellenbeschreibungen, Nachrichten oder Dokumentdateien.

## Quellen und Verbindlichkeit

Das Wiki erklärt die Bedienung und ordnet die Technik ein. Bei Detailfragen gelten die versionierten [Anforderungen](https://github.com/MLA62/JobSearch/blob/main/docs/jobsearch/REQUIREMENTS.md), der [Workflowvertrag](https://github.com/MLA62/JobSearch/blob/main/docs/jobsearch/WORKFLOW.md), die [Programmdokumentation](https://github.com/MLA62/JobSearch/blob/main/docs/jobsearch/PROGRAMMDOKUMENTATION.md), der [aktuelle Quellcode](https://github.com/MLA62/JobSearch/blob/main/public/index.php) und die [Release- und Deployment-Nachweise](https://github.com/MLA62/JobSearch/tree/main/docs/jobsearch). Anforderungen, tatsächlich implementiertes Verhalten und historische Berichte sind nicht dasselbe. Unbestätigte Live- oder Datenbankprüfungen werden als solche benannt.

**Vertraulichkeit und Lizenz:** Das Repository ist öffentlich einsehbar, die Software ist laut [LICENSE.md](https://github.com/MLA62/JobSearch/blob/main/LICENSE.md) dennoch proprietär. Dieses Wiki enthält keine produktiven Personen- oder Bewerbungsdaten, Zugangsdaten, Tokens oder Sicherungsdateien und erweitert keine Nutzungsrechte.
