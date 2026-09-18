# Deployment und Betrieb

Git, Wikiseiten und produktive Installation sind getrennte Zustände. Ein Push nach GitHub ändert die laufende App nicht. Für JeMa Jobs wird der produktive Stand über cPanel Mail Control mit einem prüfbaren Vorschlag und externer, zeitlich begrenzter TOTP-Freigabe bereitgestellt. Eine abgelaufene Freigabe ist kein Deployment und braucht einen neuen Vorschlag.

## Dokumentierter Produktivstand

Laut [Deployment-Nachweis](https://github.com/MLA62/JobSearch/blob/main/docs/jobsearch/DEPLOYMENT.md) wurde Version **2.4.24** am 15. September 2026 bereitgestellt. Die betroffenen `index.php`- und `assets/app.css`-Dateien wurden nach dem Deployment per SHA-256 mit dem geprüften Release verglichen. Die öffentliche Seite antwortete mit HTTP 200 und zeigte die Version sowie HSTS, CSP, `nosniff`, Frame-Schutz und eine Referrer-Policy. Das beweist Auslieferung und öffentliche Erreichbarkeit, nicht jede angemeldete Fachfunktion.

Die Version ergänzt `user_documents.is_application_relevant` mit Standardwert `0`. Der erste öffentliche Aufruf protokollierte keinen Migrationsfehler. **Eine direkte unabhängige SQL-Abfrage der JeMa-Jobs-Datenbank war damals nicht möglich:** Das im Connector konfigurierte Datenbankprofil zeigte auf eine andere Datenbank. Eine damit erstellte Sicherung ist ausdrücklich **kein** JeMa-Jobs-Backup. Dieses wichtige Abnahme- und Sicherungslimit darf in späteren Releaseberichten nicht übergangen werden.

## Vorbereitung eines Releases

1. Exakten Git-Commit, Anwendungsversion, geänderte Dateien und fachliche Datenwirkung festhalten. Lokale Tests, Generatorprüfungen und `git diff --check` ausführen.
2. Für jede Schema- oder Datenmigration die **richtige** JeMa-Jobs-Datenbank identifizieren: Connectorprofil und Datenbankname read-only verifizieren. Ohne passenden Zugriff keine Datenbanksicherung behaupten und keine risikoreiche Migration als vollständig abgenommen deklarieren.
3. Einen wiederherstellbaren Datenbank- und Dateistand sichern, wenn die Änderung ihn erfordert. Sicherungszeitpunkt, Ziel und Restoreweg dokumentieren; keine Sicherungsdateien in Git.
4. Das Uploadpaket auf die tatsächlich geänderten Dateien begrenzen. `config.php`, Storage, fremde `.htaccess`-Änderungen und private Daten nur mit eigenem explizitem Auftrag anfassen.
5. cPanel-Vorschlag mit Zielpfad, Datei-Hashes, Wirkung und Rücknahmeplan erzeugen. Externe TOTP-Freigabe abwarten; bei Ablauf neu vorschlagen. Keine Freigabe durch KI oder Umgehung der Sicherheitsstufe simulieren.
6. Nach Ausführung produktive Bytes/Hashes, Dateirechte, HTTP-Status, Sicherheitsheader und Fehlerlog kontrollieren. Danach die angemeldeten fachlichen Szenarien separat abnehmen.

## Schema, Wartung und Rücknahme

Die Anwendung führt bedingte, idempotente Runtime-Schemaerweiterungen beim Start aus. Eine hinzugefügte Spalte kann bei einem Code-Rollback bestehen bleiben, wenn die ältere Version sie ignoriert. Sie sollte nicht ohne eigene Datenbanksicherung gelöscht werden. Datenmigrationen und historische Bereinigung sind etwas anderes als DDL: Die Workflow-v6-Bestandsmigration benötigt eine eigene Vorschau, Sicherung und ausdrückliche Ausführung. Sie ist nicht automatisch Teil eines normalen Deployments und ist für den dokumentierten Stand nicht als produktiv abgeschlossen belegt.

Bei Rücknahme werden die konkret ersetzten Dateien aus dem passenden Deployment-Backup wiederhergestellt. Anschließend Dateihashes, öffentliche Antwort, Login und betroffene Fachfunktion prüfen. Nach bereits ausgeführten Datenänderungen reicht ein Code-Rollback allein womöglich nicht aus. Der Rücknahmeplan muss deshalb die Datenwirkung schon vor dem Deployment benennen.

## Betrieb und Überwachung

- **Fehlerlog:** Neue Fehlereinträge nach Release und nach angemeldeten Testaufrufen getrennt prüfen. Eine saubere öffentliche Startseite deckt private Routen nicht ab.
- **Performance:** Requestzeiten und Migrationsmarker vergleichen; eine hohe Latenz nicht automatisch als „Datenbank braucht Reorg“ diagnostizieren. Version 2.4.22 dokumentierte eine deutliche Beschleunigung des Logins nach einmaliger Wartung, was jedoch kein allgemeines Leistungsversprechen ist.
- **Kalender:** Bei Google OAuth und ICS die erwarteten Datensätze mit dem externen Zielbestand abgleichen. Ein einzelner sichtbarer Termin bestätigt keine vollständige Synchronisation.
- **Dateien:** Geschützte Dokumente und temporäre Bewerbungspakete nicht per öffentlicher Storage-URL zugänglich machen; Download über den autorisierten Handler prüfen.
- **Schlüssel:** Datenbank-, Mail-, OpenAI- und OAuth-Geheimnisse nie in Releaseberichten, Logs oder Git ausgeben. Bei einem Restore den passenden `app_key` und Dateirechte berücksichtigen.
- **Betriebsunterbruch:** Für reine Codeänderungen kann der Dienst in der Regel erreichbar bleiben; die konkrete Änderung, Schemawirkung und Restorerisiko entscheiden. Bei umfangreichen Datenmigrationen braucht es ein eigenes Zeitfenster und eine bestätigte Sicherung.

## Nachweisform für ein Release

Ein guter Nachweis nennt Version, Commit, betroffene Dateien und Hashes, lokale Tests, Daten-/Schemawirkung, tatsächliche Sicherung, Freigabe- und Ausführungsstatus, öffentliche Prüfung sowie separat die angemeldete Fachabnahme. Fehlende Prüfungen werden offen genannt. „Freigabe erfolgreich“ allein bestätigt weder Upload noch Datenbankmigration noch fachliche Korrektheit.

**Quellen:** [Deploymentprotokoll](https://github.com/MLA62/JobSearch/blob/main/docs/jobsearch/DEPLOYMENT.md), [Release 2.4.24](https://github.com/MLA62/JobSearch/blob/main/docs/jobsearch/RELEASE-2.4.24.md), [Testplan](https://github.com/MLA62/JobSearch/blob/main/docs/jobsearch/TESTING.md).
