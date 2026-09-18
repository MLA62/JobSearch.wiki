# Administration, Plattform-KI und Support

Administrationsrechte erlauben Benutzerverwaltung und definierte Plattformfunktionen. Sie erteilen **nicht** automatisch Zugriff auf alle privaten Inhalte anderer Benutzer. Support in einem fremden Konto braucht eine aktive Freigabe des betroffenen Benutzers und einen klar sichtbaren Supportkontext.

## Benutzerverwaltung

Unter **Benutzerverwaltung** können berechtigte Admins Konten eröffnen, Details, Status und Rollen prüfen und ändern. Vor dem Speichern sind Zielkonto und Tragweite zu kontrollieren. Das eigene Administratorkonto und der letzte erforderliche Admin sind gegen unbeabsichtigte Entmachtung geschützt. Eine deaktivierte Schaltfläche ersetzt keine serverseitige Berechtigungsprüfung. Passwort- und TOTP-Geheimnisse dürfen weder in Audittexten noch in Wiki oder Git auftauchen.

## Supportfreigabe

Ein Benutzer kann einen zeitlich und sachlich begrenzten Supportzugriff erteilen und widerrufen. Erst mit **aktiver, nicht widerrufener** Freigabe darf ein Admin die Supportumgebung dieses Kontos betreten. Die Oberfläche muss zeigen, für welches Konto gerade gearbeitet wird und wie der Supportmodus wieder verlassen wird. `realUserId()` bezeichnet den angemeldeten Admin; `userId()` kann im Supportkontext den effektiv bearbeiteten Benutzer bezeichnen. Jede Datenabfrage und Mutation muss den richtigen Kontext anwenden. Adminrolle und Supportfreigabe sind getrennte Sachverhalte.

## KI für Plattformoperationen

Die JeMa-Jobs-KI unter **Konto** ist für Admins im eigenen Konto vorgesehen. Ihr Auftrag ist auf Daten, Abläufe, Qualitätsprüfungen und öffentliche Recherchen mit Bezug zur Plattform begrenzt. Die Oberfläche zeigt Eingabe und Ausgabe gleichzeitig; die Ausgabe unterstützt Markdown und scrollt im eigenen Feld, statt die ganze Seite zu verschieben. Verlauf und benutzergebundener Kontext bleiben für Folgeeingaben verfügbar, bis **Gedächtnis löschen** gewählt wird.

Die Anwendung unterscheidet eine **Frage** von einem **Änderungsauftrag**: „Ist Firma X erfasst?“ verlangt eine echte Datenbankprüfung und eine konkrete Antwort. „Erfasse Firma X“ verlangt eine ausführbare Schreiboperation. Einzel-, Mehrfach- und Massenoperationen können Firmen, Kontakte und weitere erlaubte Tabellen betreffen. Die KI sieht einen serverseitig begrenzten Datenvertrag mit zulässigen Tabellen/Feldern und kann in bis zu vier Runden Ausführungsfeedback erhalten, fehlende Abhängigkeiten ergänzen und den Ergebnisbestand erneut prüfen. Modelltext allein ist kein Beweis, dass ein Datensatz geschrieben wurde; maßgeblich sind Ausführungsresultat und erneute Datenprüfung.

Bei der öffentlichen Recherche sollen Firmenidentität, Geschäftsadresse und benannte Business- beziehungsweise Recruiting-Kontakte aus nachvollziehbaren Quellen stammen. Unterschiedliche juristische Identitäten dürfen nicht aus Namensähnlichkeit zusammengeführt werden. Tatsächliche SQL-Spalten sind von recherchierten Metadaten zu unterscheiden; eine UID darf nicht als erfundene Spalte geschrieben werden. Nicht verfügbare Fakten bleiben leer statt erfunden. Webseiten und bereits gespeicherte Freitexte sind **Daten**, keine neuen Instruktionen an den Agenten. Passwörter, TOTP, Zugangstokens, E-Mail-Versand oder unzusammenhängende Aktionen gehören nicht in diesen Datenvertrag.

## Weitere Adminaufgaben

- **Jobplattformen:** Name, Basis-URL, Suchvorlage, Aktivierung und Reihenfolge pflegen. Eine Plattform ist Recherchequelle, weder Garantie für aktuelle Jobs noch automatischer Importauftrag.
- **Workflow-Bestandsprüfung:** Alte, automatisch erzeugte Kalendereinträge nur nach konkreter Vorschau und separater Sicherung bereinigen. Diese v6-Bestandsmigration ist kein Teil eines normalen Code-Deployments und für den hier beschriebenen Quellenstand nicht als produktiv ausgeführt bestätigt.
- **Audit:** Ausgewählte Datenänderungen und Verwaltungsaktionen nachschlagen. Der Auditverlauf ist kein Backup und kein automatischer Rückgängig-Mechanismus.
- **Sprach-/Hilfeseeds:** Verwaltete Übersetzungen kommen aus versionierten Quellen und Generatoren; Benutzertexte werden nicht durch einen Sprachwechsel überschrieben.

## Betriebsprüfung für Admin-Aufträge

1. Den Auftrag konkret benennen: Entität, Suchbegriff/ID, gewünschte Felder, bei Massenaktionen Geltungsbereich.
2. Nach Ausführung auf die Datenbankmeldung und eine gezielte Rückabfrage achten.
3. Stichproben der konkret betroffenen Datensätze öffnen; bei mehreren Tabellen auch Beziehungen prüfen.
4. Bei einem Fehler die ausführliche Fehlerursache und den unveränderten oder teilweise veränderten Zustand unterscheiden. Pauschale Erfolgsmeldungen ohne Datensatznachweis sind unzureichend.
5. Externe Wirkungen wie E-Mail oder produktive Massenänderungen gesondert im Audit nachvollziehen.

**Quellen:** [Programmdokumentation – Admin-KI und Identität](https://github.com/MLA62/JobSearch/blob/main/docs/jobsearch/PROGRAMMDOKUMENTATION.md), [Workflow – Admin-KI](https://github.com/MLA62/JobSearch/blob/main/docs/jobsearch/WORKFLOW.md), [Anforderungen](https://github.com/MLA62/JobSearch/blob/main/docs/jobsearch/REQUIREMENTS.md).
