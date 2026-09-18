# Glossar

| Begriff | Bedeutung in JeMa Jobs |
| --- | --- |
| **Aktuelle Dokumentversion** | Die für einen Dokumentstamm als aktuell markierte Datei. Ältere Versionen bleiben historisch vorhanden, sofern sie nicht gelöscht wurden. |
| **Admin-KI** | Administrativer, auf JeMa-Jobs-Daten und -Abläufe begrenzter KI-Zugang mit serverseitig definiertem Datenvertrag und Ausführungsrückmeldung. |
| **Anwendungssprache** | Sprache der Oberfläche und Hilfe; getrennt von Dokument-, Kontakt-, Bewerbungs- und Originalinhaltsprache. |
| **Bewerbung** | Eigener Vorgang zu einer Stelle mit Texten, Status, Kontakten, Dokumentzuordnungen und Verlauf. Eine Stelle ist noch keine Bewerbung. |
| **Bewerbungsrelevant** | Kennzeichen eines Profildokuments. Nur markierte, aktuelle, eigene Dokumente werden in Bewerbungen als hinzufügbar vorgeschlagen; Standard für neue Dokumente ist aus. |
| **Bereit** | Vorbereiteter Bewerbungsstatus, aber kein bestätigter Versand und kein Versanddatum. |
| **CRM** | Kunden-/Kontaktmanagement; hier Firmen, Vermittler, Personen, Aktivitäten und Beziehungen zu Stellen und Bewerbungen. |
| **CSRF** | Schutz gegen ungewollte zustandsändernde Browseranfragen. POST-Aktionen benötigen den gültigen sitzungsgebundenen Nachweis. |
| **Dossier** | Zusammenstellung von Bewerbungs-, Firmen-, Job-, Kontakt- und Dokumentinformationen für den konkreten Vorgang. |
| **Entwurf** | Angelegte, noch nicht fertiggestellte Bewerbung ohne Versandnachweis. |
| **Gesendet am** | Zeitpunkt einer tatsächlich versendeten oder extern bestätigten Bewerbung, nicht `updated_at` oder der Zeitpunkt des ersten Entwurfs. |
| **Gültig ab/bis** | Zeitliche Gültigkeit einer Dokumentversion; unabhängig von Upload- und Bearbeitungsdatum. |
| **ICS** | Kalenderdateiformat. JeMa kann eine Datei exportieren oder einen privaten Feed zum Abonnieren anbieten. Download und Abonnement sind verschieden. |
| **Job-Room** | Externes Portal; „im Job-Room erfasst“ ist eine manuelle Bestätigung in JeMa, keine automatische Übermittlung durch die App. |
| **Kontakt-Log** | Chronologischer Nachweis einer Interaktion oder Notiz. Ein Eintrag ist nicht zwangsläufig eine versendete E-Mail. |
| **Match / Passung** | Begründete Einschätzung, wie eine Stelle zum Profil passt. Kein Nachweis, dass die Stelle noch verfügbar oder eine Bewerbung möglich ist. |
| **Nachfassen** | Eigener Termin oder Aufgabe mit Datum; entsteht nicht allein aus dem Bewerbungsstatus. |
| **Originalausschreibung** | Primärquelle für die Stelle. Portal-Snippets, Vorschautexte und fremde SEO-Seiten sind nicht automatisch gleichwertig. |
| **Report** | Gespeicherte Auswahl von Datenfeldern, Reihenfolge, Filter und Darstellungsform für eine Auswertung. |
| **Runtime-DDL** | Beim App-Start bedingt ausgeführte Schemaergänzung, beispielsweise eine neue Spalte mit Standardwert. Von fachlicher Datenmigration zu trennen. |
| **Supportfreigabe** | Zeitlich und sachlich begrenzte Erlaubnis, mit der ein Admin im Kontext eines anderen Kontos helfen darf. Adminrolle allein genügt nicht. |
| **TOTP** | Zeitbasiertes Einmalpasswort für eine zweite Sicherheitsstufe, etwa Login oder externe Deployment-Freigabe. Codes und Geheimnisse gehören nie in Git. |
| **Vermittler** | Personalvermittler oder Agentur, die eine Stelle vermittelt; kann von der tatsächlichen Arbeitgeberfirma abweichen. |
| **Workflowdatum** | Zeitpunkt des fachlich relevanten Statuswechsels; nicht pauschal das letzte technische Änderungsdatum. |

Fachliche Details stehen in [Bewerbungen und Workflow](https://github.com/MLA62/JobSearch/wiki/Bewerbungen-und-Workflow), [Dokumente und Versionen](https://github.com/MLA62/JobSearch/wiki/Dokumente-und-Versionen) und [Kalender und Job-Room](https://github.com/MLA62/JobSearch/wiki/Kalender-und-Job-Room). Technische Begriffe sind in [Architektur](https://github.com/MLA62/JobSearch/wiki/Technische-Architektur) und [Sicherheit](https://github.com/MLA62/JobSearch/wiki/Sicherheit-und-Datenschutz) vertieft.
