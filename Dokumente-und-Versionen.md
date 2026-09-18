# Dokumente, Versionen und Bewerbungsanhänge

JeMa Jobs unterscheidet allgemeine **Stammdokumente** im Profil und Dateien, die zu einer konkreten Bewerbung gehören. Ein Dateiupload, eine Version und eine Zuordnung sind drei verschiedene Schritte. Keine dieser Handlungen ist bereits ein Versand.

## Stammdokument anlegen

Unter **Dokumente** wählst du Datei, Dokumenttyp, Titel, tatsächliche Dokumentsprache, optionale Gültigkeit und Beschreibung. Allgemein akzeptiert die Anwendung PDF, DOC, DOCX, JPG/JPEG, PNG und TXT bis 25 MiB. Ein Dateiname ist nicht zwangsläufig der fachliche Dokumenttitel. Hochgeladene Dateien liegen unter einer benutzerbezogenen, nicht direkt öffentlichen Ablage mit zufälligem Speichernamen; Metadaten und fachliche Namen stehen in der Datenbank.

Das Ankreuzfeld **Bewerbungsrelevant** ist bei neuen Stammdokumenten **standardmäßig leer**. Ist es aktiv, erscheint das eigene, aktuelle und nicht gelöschte Dokument in der Bewerbung als hinzufügbarer Vorschlag. Es wird nicht automatisch an jede Bewerbung angehängt. Bewerbungsspezifische Uploads sind ohnehin dem jeweiligen Vorgang zugeordnet und benötigen diese Markierung nicht. Die Markierung eines Dokuments später zu entfernen löst bereits gespeicherte Zuordnungen nicht auf.

## Neue Version statt stiller Überschreibung

Wähle bei einem Dateiersatz zuerst **Neue Version von** und die aktuelle Version aus. Titel, Typ, Sprache, Beschreibung, Gültigkeitsdaten und Bewerbungsrelevanz werden in das Formular übernommen; die letzte Markierung kann vor dem Upload noch geändert werden. Die neue Datei bekommt automatisch die nächste Versionsnummer. Erst wenn Datei **und** Datenbankeintrag erfolgreich gespeichert sind, wird die alte Version als nicht aktuell markiert. Metadaten einer bestehenden Version können separat bearbeitet werden, ohne eine neue Datei hochzuladen.

Bei einer Versionsprüfung frage daher: Gehört die neue Datei zum richtigen bisherigen Dokument? Ist sie vollständig und lesbar? Stimmt die Sprache? Sind Gültigkeitsdaten und Markierung noch passend? Wurde tatsächlich eine neue aktuelle Version gespeichert, während die alte historische Version erhalten blieb? Mehrere gleichnamige Dateien sind nicht automatisch Versionen desselben fachlichen Dokuments.

## Zuordnung in einer Bewerbung

In der Bewerbung kannst du markierte aktuelle Stammdokumente auswählen und benötigte bewerbungsspezifische Dateien hochladen. Die Zuordnungstabelle führt Dokument und Bewerbung zusammen und kann Zweck sowie Reihenfolge speichern. Die tatsächlich zugeordneten Unterlagen sind separat von den bloß **vorgeschlagenen** Stammdokumenten zu lesen. Vor einem Versand ist die aktuelle Datei nochmals herunterzuladen oder im Paket zu prüfen. Ein angehaktes Vorschlagsfeld ist kein Versand- oder Anhängenachweis.

Die Anwendung bietet Einzel-Download, ZIP-Paket und zeitlich begrenzte Bereitstellung für externen Upload. Das Paket erleichtert eine Onlinebewerbung, reicht sie aber nicht ein. Bei einem E-Mail-Versand darf eine fehlende zugeordnete Datei nicht still ausgelassen werden. Für sensible Unterlagen sind Empfänger und sämtliche Anhänge unmittelbar vor der Außenwirkung zu kontrollieren.

## Sicherheit und Grenzen

Ein Download prüft Benutzer, Datensatz, Löschstatus und den realen Dateipfad innerhalb der Ablage. Direkter Webzugriff auf die Ablage wird per `.htaccess` gesperrt; ein anderer Webserver braucht gleichwertige Regeln. Dateiendung und MIME-Prüfung ersetzen keinen vollständigen Schadsoftware-Scan. Dokumentinhalt wird nur soweit technisch lesbar verarbeitet; fehlende CV-Angaben dürfen nicht erfunden werden.

**Quellen:** [Release 2.4.24](https://github.com/MLA62/JobSearch/blob/main/docs/jobsearch/RELEASE-2.4.24.md), [Programmdokumentation – Dokumente](https://github.com/MLA62/JobSearch/blob/main/docs/jobsearch/PROGRAMMDOKUMENTATION.md), [Datenbankreferenz](https://github.com/MLA62/JobSearch/blob/main/docs/jobsearch/DATA_MODEL.md).
