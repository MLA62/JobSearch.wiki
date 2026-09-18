# Bewerbungen und Workflow

Eine Bewerbung gehört zu einer konkreten Stelle und hat einen eigenen Lebenszyklus, eigene Texte, Unterlagen, Kontakte, Versandangaben und einen datierten Verlauf. Der Status der Stelle und der Status der Bewerbung sind getrennt. Eine Stellenkarte mit „Bewerbung vorbereiten“ beweist noch keinen Versand.

## Die sechs Standardphasen

| Code | Anzeige | Bedeutung |
| --- | --- | --- |
| `draft` | Entwurf | Bewerbung angelegt; weder Versand noch externer Einreichungsnachweis. |
| `ready` | Bereit | Texte/Unterlagen vorbereitet; angezeigte Aufgabe „Bewerbung senden“ ist kein Termin. |
| `sent` | Gesendet | Tatsächlicher Versand oder bestätigte externe Einreichung mit `Gesendet am`. |
| `interview` | Bewerbungsgespräche | Gesprächsphase; jedes Gespräch ist ein eigener Termin. |
| `accepted` | Zusage | Positives Ergebnis, als Statuswechsel protokolliert. |
| `rejected` | Absage | Negatives Ergebnis, als Statuswechsel protokolliert. |

Das ist eine fachliche Orientierung, keine starre Pflicht, jede Phase zu durchlaufen: Eine Absage kann direkt nach Versand eintreffen. Historische Codes wie `confirmed`, `assessment`, `offer`, `withdrawn` oder `closed` bleiben lesbar; sie sind keine neuen Standardoptionen und dürfen nicht ohne Prüfung umgedeutet werden.

## Vorbereitung aus einem Job

Beim Klick auf **Bewerbung vorbereiten** entsteht ein neuer Entwurf oder eine bereits aktive Bewerbung zur Stelle wird geöffnet. Gelöschte Bewerbungen bleiben gelöscht und blockieren keine neue Anlage. Vor der Textvorbereitung kann die Originalausschreibung erneut über die KI-API analysiert werden. Belegte Firmen-, Adress-, Kontakt- und Jobdaten können ergänzt werden. Ist die Analyse vorübergehend unmöglich, muss der Vorgang mit vorhandenen Angaben und editierbaren Entwürfen fortsetzbar sein; ein allgemeiner Fehler darf nicht eine ganze Bewerbung unbemerkt vereiteln.

Prüfe insbesondere, ob die Stelle dem richtigen Arbeitgeber zugeordnet ist und welcher **effektive Bewerbungskontakt** gilt. Bei einem bekannten Kontakt soll der Empfängerblock Firma, Kontakt, Straße/Hausnummer und PLZ/Ort enthalten. Fehlende Bestandteile müssen recherchiert oder sichtbar offen gelassen werden; Platzhalter wie `[Straße ergänzen]` gehören nicht in ein fertiges Schreiben.

## KI-Texte und manuelle Korrektur

Betreff, Begleit-E-Mail und Motivationsschreiben werden gemeinsam behandelt und bleiben bearbeitbar. Eine **leere KI-Instruktion** bedeutet Neuformulierung aller drei Texte aus den verfügbaren Profil-, CV-, Stellen-, Firmen- und Kontaktdaten. Eine **ausgefüllte Instruktion** beauftragt die Überarbeitung der vorhandenen Texte gemäß ihrem Wortlaut. Vor dem KI-Aufruf werden sichtbare Editorinhalte synchronisiert und ausstehende Autosaves angehalten; sonst könnten aktuelle HTML- oder WYSIWYG-Änderungen verloren gehen. Der KI-Aufruf ändert weder Status noch Versanddatum und sendet keine E-Mail.

Die Texte sollen keine nicht belegten Erfahrungen behaupten. Sie dürfen auch keine selbstschädigenden Sätze über angeblich fehlende oder unlesbare Unterlagen enthalten oder die eigentliche Begründung auf ein späteres Gespräch verschieben. Ein solcher Rücklauf soll neu erzeugt beziehungsweise vor Speicherung bereinigt werden. Bei KI-Ausfall stehen editierbare Grundentwürfe bereit. Vor dem tatsächlichen Versand ist eine persönliche Inhaltskontrolle unverzichtbar.

Mehrzeilige Felder unterstützen sichere HTML-Formatierung über einen Mini-Editor: Absätze, Fett/Kursiv, Listen, Ein-/Ausrücken, Links, HTTPS-Bilder, Tabellen, Trennlinien und Formatentfernung. Das **¶**-Werkzeug wandelt markierte Zeilen in echte Absätze um; das benachbarte **↵**-Werkzeug verbindet sie mit weichen Umbrüchen wie Shift+Enter. Änderungen in der HTML-Ansicht müssen nach dem Wechsel zu WYSIWYG und beim Speichern erhalten bleiben. Tabellen und Karten zeigen daraus Klartext, das Dossier formatierte Inhalte.

## Versand, Onlineformular und Zeitstempel

Beim SMTP-Versand prüfst du Empfänger, Betreff, Text und **sämtliche** Anhänge. Ein fehlender zugeordneter Anhang ist ein Fehler, nicht bloß ein Hinweis. Für externe Portale nutzt du URL, Unterlagen-Download oder ZIP und bestätigst die Einreichung erst, nachdem sie im fremden System tatsächlich erfolgt ist. Der Versandzeitpunkt wird in Benutzerzeit angezeigt und kann korrigiert werden; eine unverändert gespeicherte Minute soll vorhandene Sekunden nicht unbeabsichtigt verlieren.

Ein Entwurf oder bereiter Vorgang zeigt keinen künstlichen `Gesendet am`-Wert. Interview oder Ergebnis ohne belegten Versand erfinden ebenfalls keinen Versandzeitpunkt. SMTP und Datenbank sind nicht eine gemeinsame atomare Transaktion. Bei unklarem Fehler nach einem Sendeversuch zuerst Postausgang und protokollierten Zustand prüfen, bevor erneut gesendet wird.

## Verlauf und Workflowdatum

Ein echter Statuswechsel schreibt einen Verlaufseintrag mit Zeitpunkt. Reines Speichern und Autosave erzeugen keinen zusätzlichen Statuswechsel. Aktivitäten und Logs werden chronologisch gezeigt, alt oben und neu unten.

Das **Workflowdatum** ist das jüngste relevante Datum aus Erfassung, letztem Statuswechsel, tatsächlichem Versand und berücksichtigten verknüpften Terminen. Ein `updated_at` durch Autosave zählt nicht. Es kann in der Zukunft liegen und bedeutet **nicht** „nächster offener Termin“. Bewerbungstabelle, Karten, Dossier und Exporte sollen denselben Vertrag verwenden; in der Liste wird das Datum ohne Uhrzeit dargestellt.

## Nachfassen, Gespräche und Ergebnis

Lege jedes Nachfassen und jedes Gespräch bewusst mit Datum und Uhrzeit an. Eine Gesprächsphase kann mehrere Termine enthalten. Weder `draft`, `ready`, „Bewerbung senden“ noch „Antwort pendent“ erzeugen einen Kalendertermin. Gesendet/Zusage/Absage können als kurze, transparente Nachweise erscheinen, aber nicht als Alarmtermin. Der Job-Room-Status ist ein anderer Sachverhalt und darf nicht aus dem Bewerbungsstatus abgeleitet werden.

**Quellen:** [Workflowvertrag](https://github.com/MLA62/JobSearch/blob/main/docs/jobsearch/WORKFLOW.md), [Anforderungen – Bewerbung und Kalender](https://github.com/MLA62/JobSearch/blob/main/docs/jobsearch/REQUIREMENTS.md), [Programmdokumentation](https://github.com/MLA62/JobSearch/blob/main/docs/jobsearch/PROGRAMMDOKUMENTATION.md).
