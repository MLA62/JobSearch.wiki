# Kalender, externe Synchronisierung und Job-Room

Der Kalender zeigt bewusst geplante Termine und kurze Nachweise zu ausgewählten Workflowereignissen. Er ist keine automatisch erzeugte Pendenzenliste. Job-Room ist wiederum ein eigenständiges externes Portal; dessen Erfassung wird in JeMa Jobs nur dokumentiert.

## Kalenderansichten und Termine

Verfügbar sind **Agenda**, **Tag**, **Arbeitswoche** (Montag–Freitag), **Woche** (Montag–Sonntag) und **Monat**. „Heute“ orientiert sich an der Zeitzone des Benutzers, nicht am gerade navigierten Monat. In Monats- und Wochenansichten ist der heutige Tag hervorgehoben. Der PDF-Button exportiert die aktuell gewählte Ansicht und ihr Ankerdatum; in der Agenda gelten auch die aktiven Feldfilter und die Sortierung. Ein ICS-Download exportiert einen einmaligen Stand.

Ein Nachfassen oder Bewerbungsgespräch hat ein explizites Datum und eine Uhrzeit. Die Standarddauer neuer Termine ist 30 Minuten; das Ende liegt nach dem Beginn. Mitternacht bedeutet nicht automatisch ganztags. Historische oder importierte Ganztagseinträge bleiben unterscheidbar. Verschieben und Abschließen bearbeiten denselben Termin; Löschen im Kalender storniert ihn. Wiederholte Projektionen sollen denselben Quellenbezug aktualisieren statt Dubletten zu erzeugen.

## Was **keinen** Termin erzeugt

Entwurf, Bereit, „Bewerbung senden“, „Antwort pendent“, Dokumentprüfung und Interviewvorbereitung erzeugen keinen eigenständigen Kalendereintrag. Ein Status `Bewerbungsgespräche` allein gibt noch kein Gesprächsdatum her. Tatsächlicher Versand, Zusage oder Absage können kurze transparente Nachweise ohne Alarm erzeugen. Neue Nachfassaktionen erfordern eine bewusste Terminierung.

## ICS und Google

| Weg | Eigenschaft | Konsequenz |
| --- | --- | --- |
| ICS-Download | Datei als Momentaufnahme | Aktualisiert sich nach dem Import nicht selbst. |
| Privater ICS-Feed | Abonnierbare geschützte URL | JeMa liefert aktuellen Stand; das Abrufintervall bestimmt der Kalenderanbieter. Feed-Token vertraulich behandeln. |
| Google-Abgleich | OAuth-Verbindung und ausgewählter Zielkalender | Erwartete JeMa-Termine werden abgeglichen, Änderungen und berechtigte Löschungen nachgeführt; Fehler bleiben sichtbar. |

Nach einer Google-Verbindung sind Zielkalender und Zeitpunkt/Ergebnis des letzten Abgleichs im Profil zu prüfen. **Jetzt synchronisieren** stößt einen vollständigen Abgleich an. Dieser prüft erwartete Termine im aktuell gewählten Google-Kalender und stellt dort fehlende JeMa-Termine wieder her, etwa nach einer externen Löschung oder einem Kalenderwechsel. Fremde, nicht von JeMa verwaltete Einträge dürfen nicht als JeMa-Dubletten gelöscht werden. Ein Fehler muss die betroffene Quelle benennen und sichtbar bleiben, bis der erwartete Bestand bestätigt ist.

Die gesonderte historische Workflow-Bestandsmigration ist **keine** Voraussetzung für einen laufenden Google-Abgleich. Alte erzeugte Kalenderprojektionen können durch Exportfilter ausgeblendet werden; ihre Bereinigung braucht einen eigenen geprüften Datenvorgang.

## Job-Room-Hilfe

Die Hilfe stellt nur Bewerbungen mit einem tatsächlichen Bewerbungsdatum bereit. Fehlt es, wird kein Datum aus Erfassungs- oder Änderungszeit geraten. Übertrage die Daten selbst in das externe Job-Room und setze **Im Job-Room erfasst** erst nach der wirklichen Erfassung. Das Häkchen löst keine API-Übermittlung aus. Erst danach sind Vorstellungsgespräch und Ergebnisfelder **Noch offen**, **Anstellung** oder **Absage** fachlich sinnvoll. Ein Gespräch beweist keine Anstellung.

Der Reportwert „Noch nicht im Job-Room erfasst“ ist von „Im Job-Room erfasst – Resultat: Noch offen“ zu unterscheiden. Das Ausblenden der Ergebnisfelder bei ausgeschalteter Erfassung löscht historisch gespeicherte Ergebnisse nicht. Vor einer Auswertung ist zu prüfen, ob das Bewerbungsdatum und die Erfassungsbestätigung zusammenpassen.

**Quellen:** [Workflow und Kalender](https://github.com/MLA62/JobSearch/blob/main/docs/jobsearch/WORKFLOW.md), [Programmdokumentation – Kalenderabgleich](https://github.com/MLA62/JobSearch/blob/main/docs/jobsearch/PROGRAMMDOKUMENTATION.md), [Release 2.4.23](https://github.com/MLA62/JobSearch/blob/main/docs/jobsearch/RELEASE-2.4.23.md).
