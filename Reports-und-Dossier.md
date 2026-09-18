# Reports, Listenfilter und Bewerbungsdossier

Listen dienen der täglichen Arbeit; gespeicherte Reports bilden frei konfigurierte Sichten auf eigene Daten. Das Dossier fasst dagegen **eine** ausgewählte Bewerbung zusammen. Diese drei Perspektiven dürfen nicht vermischt werden.

## Listen: Karten und Tabellen

Firmen, Jobs, Bewerbungen und andere Listen können je nach Bereich als Karten oder echte Tabelle dargestellt werden. Eine Tabellenzeile steht für einen Datensatz; Detailkarten gehören nicht in Tabellenzellen. Langer Text soll umbrechen statt unleserlich abgeschnitten zu werden. HTML aus mehrzeiligen Feldern wird in kompakten Karten/Tabellen als Klartext mit Absätzen angezeigt; im Dossier kann sichere Formatierung erscheinen. Fachliche Links führen möglichst vom **Feldinhalt selbst** zum passenden Datensatz.

Spaltenkopf-Filter und Sortierungen wirken auf die jeweilige Liste. Ein Reset entfernt diese Sichtkriterien. Bei Firmen lassen sich unter **Links** Jobs, Bewerbungen und Kontakte jeweils unabhängig als „vorhanden“ oder „nicht vorhanden“ filtern; mehrere gesetzte Bedingungen gelten gleichzeitig.

## Gespeicherten Report definieren

Gespeicherte Reports stehen oben; darunter befindet sich der Editor. Wähle zunächst eine Datenbasis, dann bis zu **zwölf** fachlich auswertbare Felder als Spalten. Ihre Reihenfolge kann am Griff per Drag-and-drop geändert werden. Filter, Sortierung und Anzeigeart werden mit der Definition gespeichert. Nach Speichern muss die neue Ansicht geladen werden – eine alte Vorschau darf die Änderung nicht verdecken.

Wählbar sind fachliche Felder, IDs und lesbare Beziehungen. Interne Besitzer-, Lösch- und Dateipfadfelder sind aus Sicherheitsgründen nicht als frei auswertbare Reportspalten gedacht. Ein Beziehungspfad kann über die Stelle, Bewerbung oder den Kontakt führen; ein Vermittler ist nicht identisch mit dem Arbeitgeber, kann aber als Relation erscheinen. Für den Job-Room-Status zählt die bestätigte Erfassung, nicht bloß irgendein Ergebnistext.

## Anzeigearten und Filtertypen

Ein geöffneter Report kann zwischen **Tabelle**, **Karten**, **Liste** und **Vorschau** umschalten; bei Kalenderdaten existieren zusätzlich Tages-, Wochen- und Monatsgruppen. „Anzeigen“ ermöglicht den direkten Wechsel zwischen Tabelle und Karten. Die passenden Filter hängen vom Feldtyp ab:

| Feldart | Beispiel | Erwartete Bedienung |
| --- | --- | --- |
| Text | Firmenname, Jobtitel | „Enthält“ mit lesbarem Suchtext. |
| Datum/Zeit | `Gesendet am` | Von/bis, ohne versteckte Gleichsetzung leerer Werte mit „offen“. |
| Zahl | Pensum, Version | Minimum/Maximum. |
| Auswahl/Ja-Nein | Status, Bewerbungsrelevant | Fachlich sichtbare Option eindeutig über ihren angezeigten Wert. |

Filtern muss die Resultate tatsächlich ändern; ein optisch ausgewählter Wert ohne Wirkung ist kein erfolgreich angewendeter Filter. In Tabelle und Karten sollen dieselben fachlichen Datensätze sichtbar sein. Der PDF-Export spiegelt die gewählte Auswertung, ersetzt aber keine Prüfung der Bildschirmansicht.

## Feldbezogene Datensatzlinks

Nicht leere Firmen- und Vermittlerwerte öffnen die **jeweilige Firma**, Jobwerte den **Job**, Kontaktwerte den **Kontakt**. Andere Werte öffnen den Datensatz der Reportzeile, sofern ein geeigneter Detaildatensatz existiert. Eine ganze zusätzliche Spalte nur mit „Datensatz öffnen“ verbraucht Platz und ist nicht der gewünschte Hauptnavigationsweg. Bei einem mehrdeutigen Wert muss der zugrunde liegende konkrete Fremdschlüssel die Zieladresse bestimmen, nicht allein die sichtbare Zeichenfolge.

## Bewerbungsdossier

Das Dossier zeigt Stelle, Firma, den effektiven Kontakt, zugeordnete Unterlagen, Text, Statusverlauf und Aktivitäten der **konkreten** Bewerbung. Ein Kontakt kann für mehrere Bewerbungen tätig sein; daraus folgt nicht, dass alle seine Aktivitäten in jedem Dossier erscheinen dürfen. Das Dossier besitzt eine Web- und PDF-Ansicht. Prüfe vor Weitergabe besonders private Daten, Empfängerblock, verknüpfte Dateien und ob formatierter Text korrekt gerendert wird.

**Quellen:** [integrierte Hilfe – Auswertungen und Dossier](https://github.com/MLA62/JobSearch/blob/main/docs/jobsearch/help/de-CH.md), [Programmdokumentation – Releases 2.4.6 bis 2.4.17](https://github.com/MLA62/JobSearch/blob/main/docs/jobsearch/PROGRAMMDOKUMENTATION.md), [Schnittstelleninventar](https://github.com/MLA62/JobSearch/blob/main/docs/jobsearch/INTERFACES.md).
