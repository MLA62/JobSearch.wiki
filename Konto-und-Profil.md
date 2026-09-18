# Konto und Profil

Das Profil ist die Ausgangsbasis für Stellensuche, Bewerbungstexte, Sprache und Kalenderzeiten. Profilwerte sind persönliche Daten des angemeldeten Kontos; ein Sprachwechsel schreibt diese Inhalte nicht um.

## Anmeldung und Kontoschutz

JeMa Jobs kennt Registrierung, E-Mail-Verifikation, Anmeldung, Abmeldung, Passwort-Rücksetzung und optionale Zwei-Faktor-Anmeldung per TOTP-Authenticator. Rücksetzlinks werden per E-Mail zugestellt und nicht auf der Anforderungsseite angezeigt. Nach wiederholten Fehlversuchen kann der Zugriff vorübergehend gesperrt werden. Die TOTP-Einrichtung ist erst nach Bestätigung aktiv. Bei einem ungültigen Sicherheitscode ist ein frischer Code aus dem korrekten Authenticator-Eintrag und eine automatisch synchronisierte Gerätezeit zu prüfen.

Kennwörter, TOTP-Codes, Rücksetzlinks und private Kalender-Feed-Adressen gehören weder in eine KI-Anweisung noch in einen Support-Chat. Ein bereits angemeldetes Konto und eine veraltete Zwei-Faktor-Seite sind verschiedene Zustände; ein abgewiesener Code darf nicht als erfolgreiche neue Anmeldung interpretiert werden.

## Persönliche Angaben

Im Profil werden Name, E-Mail-Adresse, weitere Kontaktwege, Anschrift, Land/Region und Zeitzone gepflegt. Die Zeitzone ist für die Anzeige und Bewertung von Terminen maßgeblich. Profil-Links werden gesondert geführt. Die App-Sprache wird getrennt von Dokument- und Kontaktsprachen gespeichert.

| Gruppe | Zweck | Worauf achten? |
| --- | --- | --- |
| Identität und Erreichbarkeit | Bewerbungstexte und Rückkontakt | Nur aktuelle, selbst geprüfte Angaben verwenden. |
| Ort, Region, Land | Suche und Empfängerangaben | Wohnort nicht mit Arbeitsort oder Firmenanschrift verwechseln. |
| Zeitzone | Datum/Uhrzeit und „Heute“ | Vor allem bei Kalenderanbindung kontrollieren. |
| App-Sprache | Oberflächenbeschriftungen und Hilfe | Ändert keine eigenen Freitexte oder Dateien. |
| Sprachkenntnisse | Such-/Bewerbungskontext | Nicht mit der Sprache eines Dokuments gleichsetzen. |

## Suchwünsche

Hinterlege gewünschte Tätigkeiten und Orte, vor Ort/hybrid/remote, Stellenarten, Pensum-Minimum und -Maximum, Lohn mit Periode, Verfügbarkeit, Benefits, Ausschlüsse und gegebenenfalls Reiseanteil. Beide Pensumsgrenzen sind optional und liegen zwischen 0 und 100; bei zwei Werten gilt Minimum ≤ Maximum. Ein Lohnbetrag ohne Periode ist nicht vollständig. Ein Monatslohn wird nicht stillschweigend in einen Jahreslohn umgerechnet.

Die profilbasierte Suche übernimmt diese Werte beim ersten Aufruf. Anschließend können Suchkriterien unabhängig bearbeitet und pro Benutzer gespeichert werden. **Standardwerte aus dem Profil** überschreibt die gespeicherten Kriterien wieder bewusst mit den aktuellen Profilwerten. Das vermeidet, dass eine kleine Profiländerung eine bereits laufende oder individuell abgestimmte Suche unbemerkt umstellt.

## Dokumente und Bewerbungstexte

Lebensläufe und andere Stammdokumente haben eigene Versionen, Typen und Sprachen. Für die KI-gestützte Bewerbungsvorbereitung kann der lesbare Inhalt der aktuellen Lebenslaufversion verwendet werden, wenn der Auftrag darauf Bezug nimmt. Fehlende oder unlesbare Fakten dürfen nicht durch erfundene Erfahrungen ersetzt werden. Die Auswahlmarkierung **Bewerbungsrelevant** steuert, welche Stammdokumente in Bewerbungen vorgeschlagen werden; sie versendet nichts und fügt allein noch nichts an. Siehe [Dokumente und Versionen](https://github.com/MLA62/JobSearch/wiki/Dokumente-und-Versionen).

## E-Mail und Kalender

SMTP-Absender, Signatur und bei Bedarf IMAP-Ablage gesendeter Nachrichten sind benutzerbezogene Einstellungen. Vor produktivem E-Mail-Versand muss eine bewusst adressierte Testnachricht und anschließend jeder Empfänger, Text und Anhang geprüft werden. Die Kalenderanbindung unterscheidet einen einmaligen ICS-Download, ein privates ICS-Abonnement und Google OAuth mit ausgewähltem Zielkalender. Die private Feed-Adresse ist ein Zugangsmittel. Näheres: [Kalender und Job-Room](https://github.com/MLA62/JobSearch/wiki/Kalender-und-Job-Room).

## Profilprüfung vor einer Bewerbung

1. Namen, Kontaktwege, Wohnort und Zeitzone ansehen.
2. Gewünschte Rolle, Arbeitsort, Pensum und Lohnperiode aktualisieren.
3. Die aktuelle Lebenslaufversion und ihre Sprache kontrollieren.
4. Bei E-Mail-Bewerbung SMTP-Absender und Signatur prüfen.
5. Erst danach Stellen- und Bewerbungsdaten zusammenführen.

**Quellen:** [Anforderungen – Profil und Identität](https://github.com/MLA62/JobSearch/blob/main/docs/jobsearch/REQUIREMENTS.md), [Programmdokumentation](https://github.com/MLA62/JobSearch/blob/main/docs/jobsearch/PROGRAMMDOKUMENTATION.md), [integrierte Hilfe](https://github.com/MLA62/JobSearch/blob/main/docs/jobsearch/help/de-CH.md).
