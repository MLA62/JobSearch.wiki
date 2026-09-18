# Firmen, Vermittler, Kontakte und Aktivitäten

Firmen bündeln Adresse, Website, Kommunikation und die Beziehungen zu Jobs, Bewerbungen und Personen. Ein Kontakt ist eine Person bei einer Firma; er kann zusätzlich mit einer Stelle oder Bewerbung verknüpft sein. Die Beziehungen sollen beim Navigieren und Auswerten sichtbar und als Links nutzbar sein.

## Firma anlegen und prüfen

Eine Firma kann Name, Anschrift, Region/Land, Telefon, E-Mail, Website, Kommentar und eine optionale Kennzeichnung als Personalvermittler besitzen. Ein Vermittler ist nicht automatisch der Arbeitgeber der Stelle. Bei Recherche und Import muss die tatsächliche juristische beziehungsweise fachliche Firma von einer Stellenplattform und einem vermittelnden Unternehmen unterschieden werden. Gleicher oder ähnlicher Name genügt nicht immer zur Zusammenführung; unterschiedliche eindeutige Identitäten dürfen nicht still verschmolzen werden.

Die Firmenansicht zeigt zugehörige Jobs, Bewerbungen und Kontakte als getrennte Beziehungen. Die Bewerbungszahl zählt aktive Bewerbungen zu aktiven Jobs dieser Firma; ein Vermittlerbezug allein ist keine Bewerbung bei diesem Unternehmen. In der Spalte **Links** sollen die drei Zähler verständlich getrennt bleiben und nicht ineinander laufen.

## Kontakte pflegen

Erfasse Vor- und Nachname, Funktion/Abteilung, E-Mail, Telefon/Mobilnummer, Sprache und gegebenenfalls Profil-Link. Ordne die Person ihrer Firma zu und, falls relevant, zusätzlich dem Job oder der Bewerbung. Ein benannter Recruiting-Kontakt aus einer Anzeige ist nicht automatisch der primäre Bewerbungskontakt, wenn im konkreten Vorgang ein anderer Kontakt ausgewählt wurde. Für den Adressblock der KI-generierten Bewerbung gilt die Priorität aus Bewerbungs-, Job- und Firmenbezug; vor dem Versand ist sie manuell zu prüfen.

Kontakte können mehreren Stellen oder Bewerbungen dienen. Diese Wiederverwendung erklärt nicht, warum Aktivitäten einer anderen Bewerbung im aktuellen Dossier auftauchen dürften: Ein Dossier muss den konkret ausgewählten Vorgang abgrenzen. Kontaktlisten sind primär nach Nachnamen geordnet.

## Kontakt-Log und E-Mail-Protokoll

Ein Logeintrag kann Kanal, Richtung, Status, Betreff, Text, Zeitpunkt, Ergebnis und zugeordnete Dateien erfassen. Er dokumentiert einen Kontaktvorgang; **er versendet keine Nachricht**. „E-Mail / Antwort erfassen“ bedeutet ebenfalls Protokollierung, nicht SMTP-Versand. Erhaltene Antworten, Telefonate und andere Aktivitäten lassen sich so am Kontakt und gegebenenfalls am Job oder der Bewerbung nachvollziehen.

Aktivitäten und Logs sind chronologisch geordnet: ältester Eintrag oben, neuester unten. Ein Zähler wie „3 Aktivitäten“ ist die Zahl der Logzeilen dieser Person. „Offen/geplant“ ist eine Teilmenge davon, nicht die Zahl ihrer Bewerbungen. Ein im alten Datensatz gespeichertes Follow-up-Feld erzeugt nicht automatisch einen neuen Termin. Soll nachgefasst werden, lege im Kalender einen ausdrücklich datierten Eintrag an.

## Beziehungen als Filter

Der Firmenlistenfilter für **Links** kann unabhängig prüfen, ob Jobs, Bewerbungen und Kontakte vorhanden oder nicht vorhanden sind. Werden mehrere Kriterien gewählt, gelten sie zusammen. Beispielsweise zeigt „Jobs vorhanden“ plus „Kontakte nicht vorhanden“ Firmen mit mindestens einer Stelle und ohne Kontakt. In Reports sind Firmen- und Vermittlerwerte selbst mit ihren jeweiligen Datensätzen verlinkt; ein zusätzlicher pauschaler Linkbutton ist nicht nötig.

## Recherche und Datenqualität

Für fehlende Anschriften und Geschäftskontakte können öffentlich zugängliche, belegbare Quellen verwendet werden. Adresse des Arbeitsorts, Firmenanschrift und private Wohnadresse sind verschiedene Daten. Eine nicht belegte Straße oder Kontaktperson darf nicht erfunden werden. Vorhandene, gefüllte Benutzerangaben sollten bei einem automatischen Import nicht still überschrieben werden; Konflikte gehören sichtbar geprüft. Leere Felder können anhand belegter Quellen ergänzt werden.

**Quellen:** [Anforderungen](https://github.com/MLA62/JobSearch/blob/main/docs/jobsearch/REQUIREMENTS.md), [Programmdokumentation – Relationen](https://github.com/MLA62/JobSearch/blob/main/docs/jobsearch/PROGRAMMDOKUMENTATION.md), [deutsche Hilfe](https://github.com/MLA62/JobSearch/blob/main/docs/jobsearch/help/de-CH.md).
