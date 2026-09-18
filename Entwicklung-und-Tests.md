# Entwicklung und Tests

Dieses Kapitel beschreibt den dokumentierten Arbeitsweg für Änderungen an JeMa Jobs. Es ist keine Behauptung, dass jede hier genannte Prüfung beim bloßen Lesen des Wikis erneut ausgeführt wurde. Der geprüfte Quellstand des Wikis ist [`a51c858`](https://github.com/MLA62/JobSearch/commit/a51c858328b4fd88a60d69d5dcd934bd256146b3), Version 2.4.24.

## Entwicklungsumgebung

Die Webanwendung benötigt PHP 8.1 oder neuer, MariaDB/MySQL mit `utf8mb4`, einen HTTPS-fähigen Webserver und die erforderlichen PHP-Erweiterungen. Der Kern hat keine Composer-Laufzeitabhängigkeit. Die nicht versionierte `config.php` enthält die jeweilige Umgebungskonfiguration; [`public/config.example.php`](https://github.com/MLA62/JobSearch/blob/main/public/config.example.php) ist nur eine Vorlage. Lokale Tests dürfen niemals mit produktiven Zugangsdaten oder echten privaten Bewerbungsdaten in Git landen.

Die Testfamilien in [`tests/`](https://github.com/MLA62/JobSearch/tree/main/tests) verwenden überwiegend synthetische Datensätze und simulierte Datenbank- oder HTTP-Grenzen. `php -n` schaltet die lokale `php.ini` aus, damit bestimmte Tests ihren eigenen `mysqli`-Adapter verwenden können. Der reguläre Webbetrieb braucht dagegen die tatsächlich installierten Erweiterungen.

## Änderungsschritte

1. Den fachlichen Vertrag in [Anforderungen](https://github.com/MLA62/JobSearch/blob/main/docs/jobsearch/REQUIREMENTS.md), [Workflow](https://github.com/MLA62/JobSearch/blob/main/docs/jobsearch/WORKFLOW.md), [Datenmodell](https://github.com/MLA62/JobSearch/blob/main/docs/jobsearch/DATA_MODEL.md) und Quellcode abgleichen. „Soll“ und „ist implementiert“ ausdrücklich trennen.
2. Änderungen an Formular, Servervalidierung, Listen/Karten, Reports, Exporten und Hilfetexten gemeinsam betrachten. Ein neues Feld ist erst vollständig, wenn Speicherung, Bearbeitung, Besitzerprüfung und Ausgabe zusammenpassen.
3. Für eine neue DDL-Spalte Standardwert und Migration für bestehende Datensätze festlegen; keine erfundene Spalte im KI-Datenvertrag freigeben.
4. Betroffene Vertragstests und eine Regression für den konkreten Fehler hinzufügen. Bei Browserfehlern echte generierte HTML-/JS-Teile unter synthetischen HTTP-Antworten testen.
5. Referenz- und Hilfegeneratoren ausführen, wenn ihre Quellen geändert wurden. Generierte Dateien nicht isoliert von Hand korrigieren.
6. Diff auf unerwartete Dateien, Geheimnisse, personenbezogene Inhalte und Formatfehler prüfen. Danach erst committen und für eine getrennte produktive Freigabe vorbereiten.

## Lokale Kernprüfungen

Aus dem Repository-Stamm in PowerShell:

```powershell
php -n -l public/index.php
php -n -l public/config.example.php
php -n tools/build_help.php --check
php -n tools/build_reference.php --check
Get-ChildItem tests -Filter '*_test.php' | ForEach-Object {
    & php -n $_.FullName
    if ($LASTEXITCODE -ne 0) { throw $_.Name }
}
git diff --check
```

Der Hilfe-Generator liest [`docs/jobsearch/help/source.json`](https://github.com/MLA62/JobSearch/blob/main/docs/jobsearch/help/source.json) und erzeugt die Hilfe-Seiten sowie markierte PHP-Seeds. Der Referenzgenerator aktualisiert die technischen Beschreibungen. `--check` erkennt abweichende generierte Dateien, ohne die Quellen stillschweigend zu überschreiben.

## Testfamilien und Grenzen

| Familie | Was sie absichert | Was sie nicht beweist |
| --- | --- | --- |
| Workflow/Status/Kalender | Statuscode, Versandzeit, Workflowdatum, explizite Termine, ICS-/Google-Projektion | Vollständige externe Kalendersynchronisation eines produktiven Kontos |
| Import/Suche | Parser, Quellenprüfung, Deduplikation, Dialog und Transaktionsvertrag mit simulierten Antworten | Verfügbarkeit jeder externen Jobplattform oder echten Datenbankrollback |
| Dokumente | Versionen, Bewerbungsrelevanz, Besitzer- und Zuordnungsregeln | Zugriffsrechte einer konkreten Produktionsdatei ohne angemeldete Probe |
| Admin-KI | erlaubte Tabellen/Felder, Rückmeldeschleife, Datenvertrag und Fehlerbehandlung | Qualität jeder realen Recherche oder jede produktive Massenänderung |
| Hilfe/i18n | 24 Themen in fünf Sprachen, Platzhalter, Seeds, Kontextlinks | Vollständiger produktiver UI-Katalog nach Neuinstallation |
| Layout/PDF | Tabellen, Karten, Umbruch, Druckseiten und Dialoge | Alle Endgeräte und alle echten Nutzerinhalte |

Für Version 2.4.24 dokumentiert der [Release-Nachweis](https://github.com/MLA62/JobSearch/blob/main/docs/jobsearch/RELEASE-2.4.24.md) erfolgreiche 44 PHP-Testdateien, 11 Chromium-Testdateien, 4'043 Hilfe- und 1'384 Seedprüfungen. Das ist der historische Nachweis dieses Releases; nach jeder neuen Änderung sind die relevanten Tests erneut auszuführen.

## Browser-Fixtures und manuelle Abnahme

Die Chromium-Tests liegen unter `tests/*_visual.cjs` beziehungsweise thematischen Browserdateien. Für die lokalen Vorlagen kann ein PHP-Server gestartet werden:

```powershell
php -S 127.0.0.1:8128 -t .
```

In einem zweiten Terminal wird der passende Node-Test ausgeführt, z. B. `node tests/help_visual_test.cjs`. Playwright und Chromium müssen verfügbar sein; ein abweichender Modulpfad kann über `PLAYWRIGHT_MODULE` angegeben werden. Screenshots gehören in ein temporäres Testverzeichnis und müssen visuell angesehen werden. Die Fixture-Server nach dem Test stoppen.

Eine angemeldete Fachabnahme bleibt davon getrennt: zwei Benutzerkonten auf Datentrennung prüfen; Admin ohne und mit Supportfreigabe testen; neue und gelöschte Datensätze, Import-Wiederholung, Bewerbungsstatus, Versand und Dateidownload prüfen; Google-Abgleich mit Testkalender; alle fünf App-Sprachen; PDF/CSV und mobile Ansicht. Externe E-Mails nur an autorisierte Testpostfächer senden. Die Workflow-v6-Bestandsmigration nur auf einer gesicherten Testkopie mit Vorschau, Konflikt- und Wiederholungstest durchführen.

## Dokumentationspflicht

Wenn ein Verhalten geändert wird, gehören die betroffenen Fachkapitel, technische Referenz, Tests, Releasehinweise und dieses Wiki auf denselben Stand. Ein bestandener Syntaxcheck ist weder ein Produktivtest noch ein Beleg dafür, dass eine extern sichtbare Aktion wirklich stattfand. Für Fehlersuche und bekannte Grenzen siehe [Grenzen und Fehlerdiagnose](https://github.com/MLA62/JobSearch/wiki/Grenzen-und-Fehlerdiagnose).

**Quelle:** [Test- und Abnahmeplan](https://github.com/MLA62/JobSearch/blob/main/docs/jobsearch/TESTING.md).
