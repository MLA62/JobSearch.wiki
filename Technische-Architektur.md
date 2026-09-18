# Technische Architektur

JeMa Jobs ist eine serverseitig gerenderte PHP-Anwendung, keine Single-Page-App. Der große Front Controller [`public/index.php`](https://github.com/MLA62/JobSearch/blob/main/public/index.php) vereint Bootstrap, bedingte Schemaerweiterungen, Authentisierung, Sprachauflösung, Fachfunktionen, GET-/POST-Routing, Exporte und HTML-Ansichten. CSS und ergänzendes JavaScript liegen unter [`public/assets/`](https://github.com/MLA62/JobSearch/tree/main/public/assets); ein Teil des Browsercodes ist derzeit inline. Der Kern benötigt keine Composer-Abhängigkeit.

## Typischer Request

1. Session und HTTPS-Cookie-Einstellungen initialisieren; nicht versionierte `config.php` laden.
2. MySQL/MariaDB über `mysqli` mit strengem Fehlermodus und `utf8mb4` verbinden; bei fehlender Konfiguration oder Datenbankverbindung mit 503 enden.
3. Bei einem neuen Release bedingte, rückwärtskompatible Schema- und Seedmigrationen unter Migrationsmarker und Advisory Lock durchführen. Das ist **nicht** die gesonderte Bereinigung historischer Workflowdaten.
4. Sprache, eingeloggten und effektiv verwendeten Benutzer sowie Berechtigungen bestimmen; freigegebene UI-Texte laden.
5. Zustandsändernde POST-Aktionen mit CSRF, Feldvalidierung und Eigentümer-/Rollenprüfung ausführen; danach redirecten.
6. GET-Maske, geschützten Download oder Export rendern. Private Dateien werden nicht als frei erreichbarer statischer Pfad ausgeliefert.

## Komponenten und Verantwortungen

| Bereich | Quelle | Verantwortung |
| --- | --- | --- |
| Front Controller | `public/index.php` | Routing, Geschäftsregeln, HTML, Exporte, Runtime-DDL. |
| Konfiguration | `public/config.example.php` als Muster; produktive `config.php` außerhalb Git | Datenbank, App-Schlüssel, Mail, KI, OAuth und Betriebsschalter. |
| Layout | `public/assets/app.css`, `layout.css`, `layout.js` | responsives Raster, Tabellen/Karten, Dialoge, Editor- und Navigationsverhalten. |
| Datenbank | `sql/jobsearch/` | Basisschema, historische DDL-Dateien, Views; ergänzende Runtime-DDL im PHP. |
| Geschützte Dateien | `public/storage/` in der Installation | Dokumente und temporäre Bewerbungspakete, nur über autorisierte Wege. |
| Hilfekatalog | `docs/jobsearch/help/source.json` | redaktionelle Quelle für fünf Sprachen und Kontext-Hilfen. |
| Generatoren | `tools/build_help.php`, `tools/build_reference.php` | PHP-Hilfeseeds, Hilfe-Markdown und technische Referenz regenerieren. |
| Regressionen | `tests/` | PHP-Vertragstests und Chromium-basierte Browser-Fixtures. |

## Datenfluss einer Bewerbung

Ein Benutzerprofil und seine Dokumente gehören dem Konto. Eine Firma hat Jobs und Kontakte. Ein Job beschreibt das Angebot und verweist auf eine Firma; die Bewerbung verweist auf den Job und kann weitere Kontakte, Dokumentzuordnungen und Termine besitzen. Statuswechsel liegen im Verlauf. Versand- und Kontaktaktivitäten sind gesondert dokumentiert. Diese Trennung verhindert, dass das bloße Speichern eines Jobs, der Download einer Datei oder das Anlegen eines Logeintrags als versendete Bewerbung erscheint.

## Integrationen

- **OpenAI/KI:** Unterstützung bei Inseratanalyse, Match, Bewerbungstexten und administrativen Plattformoperationen. Ein Modellresultat wird erst durch serverseitige Validierung und tatsächliche Transaktion zum Datensatz.
- **SMTP/IMAP:** expliziter Bewerbungsversand und optionale Ablage gesendeter Nachrichten; Logeintrag ist kein Versand.
- **Google Kalender:** OAuth-Client des Betreibers, Benutzerautorisierung und Zielkalender; erwartete JeMa-Ereignisse werden abgeglichen.
- **ICS:** einmaliger Export oder abonnierbarer privater Feed.
- **Externe Jobportale/Job-Room:** Recherche beziehungsweise manuelle Bewerbung; kein automatischer Portalversand.
- **Textextraktion:** gesondertes Extraktionsskript; für PDF wird `pdftotext` benötigt.

## Technische Schuld und Umbaugrenze

Ein Neuaufbau könnte den Front Controller in Module trennen, muss jedoch die fachlichen Verträge zu Status, Zeitstempeln, Besitzerprüfung, Dateizugriff, Übersetzung und Integrationen erhalten. Er ist nicht durch dieses Wiki beauftragt. Die vorhandenen historischen SQL-Änderungsdateien sind keine lückenlose lineare Neuinstallationsliste. Ein Aufbau aus leerer MariaDB und identischem UI-Sprachbestand ist im dokumentierten Stand nicht vollständig end-to-end geprüft. Einzelne geschützte GET-Masken prüfen den Zugriff historisch erst nach begonnenem HTML-Output; ein Umbau sollte dies vor das Rendern verlagern.

**Quellen:** [Programmdokumentation – Architektur](https://github.com/MLA62/JobSearch/blob/main/docs/jobsearch/PROGRAMMDOKUMENTATION.md), [Datenbankreferenz](https://github.com/MLA62/JobSearch/blob/main/docs/jobsearch/DATA_MODEL.md), [Schnittstelleninventar](https://github.com/MLA62/JobSearch/blob/main/docs/jobsearch/INTERFACES.md).
