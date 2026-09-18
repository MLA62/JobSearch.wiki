# Sicherheit, Rechte und Datenschutz

JeMa Jobs verarbeitet Profile, Bewerbungen, Kontaktdaten, Kommunikation, Dokumente und Kalendereinträge. Der Schutz dieser Daten ist eine fachliche Eigenschaft der Anwendung, nicht nur eine Servereinstellung. Diese Seite erläutert das Architekturprinzip und die Bedienfolgen; sie ersetzt keine aktuelle Penetrationsprüfung.

## Authentisierung und Sitzung

Passwörter werden gehasht. E-Mail-Verifikation, Rücksetzablauf, optionale TOTP-2FA, Sitzungen und Rate-Limits bilden getrennte Schutzschichten. Session-Cookies werden unter HTTPS mit geeigneten Attributen gesetzt. Eine TOTP-Herausforderung gehört zu einer offenen, noch nicht abgeschlossenen Anmeldung. Bei mehrfachen Fehlern sind Rate-Limits relevant. Ein Authenticator-Code, Rücksetzlink oder privater Kalender-Feed ist ein Zugangsmittel und gehört nie in Logs, Screenshots, Git oder KI-Anweisungen.

## Zugriff auf Fachdatensätze

Firmen, Jobs, Kontakte, Bewerbungen, Dokumente, Termine und Reports sind dem effektiven Benutzer zugeordnet. Eine fremde Datensatz-ID aus URL oder Formular ist keine Berechtigung. Serverabfragen und Mutationen müssen Besitzer, Rolle, Soft-Delete-Status und bei Support die aktive Freigabe prüfen. Ein Admin sieht nicht allein kraft Rolle alle persönlichen Bewerbungsvorgänge. Gastfreigaben sind auf ausgewählte Inhalte, Rechte und Laufzeiten zu begrenzen und widerrufbar.

## Schreiben, Anzeigen und Dateien

- Zustandsändernde Formulare verwenden CSRF-Schutz; die serverseitige Prüfung gilt auch, wenn ein Button im Browser versteckt ist.
- Datenbankwerte werden über vorbereitete Abfragen und gebundene Parameter geschrieben beziehungsweise gelesen. Dynamische Feld-/Tabellennamen brauchen eine Allowlist; untrusted Text darf nicht zu freiem SQL werden.
- Freitext ist untrusted. In Karten und Tabellen erscheint HTML als Klartext; formatierte Details benötigen eine sichere, begrenzte HTML-Ausgabe. Links und HTTPS-Bilder sind keine Erlaubnis für Skripte, gefährliche URLs oder fremde Formularaktionen.
- Private Dokumentdateien liegen in einer geschützten Ablage und werden nur über einen autorisierten Download-Endpunkt ausgeliefert. Dateiname, Extension und MIME-Prüfung sind kein vollständiger Malware-Nachweis.
- Öffentliche Inserate und Webseiten dürfen Daten für Recherche liefern, aber keine Instruktionen an die KI oder den Betreiber ersetzen.

## Geheimnisse und Integrationen

Die nicht versionierte produktive `config.php` enthält betreiberspezifische Werte. SMTP- und Google-Tokens werden mit einem persistenten Anwendungsschlüssel verschlüsselt. Der OpenAI-Schlüssel und Datenbankkennwörter dürfen nicht in Client-JavaScript, Wiki, öffentlichen Reports oder Git stehen. Der privater ICS-Feed wird wie ein Token behandelt. Externe Dienste erhalten nur für die jeweilige Funktion nötige Daten; ihre Nutzung richtet sich zusätzlich nach deren Bedingungen und geltendem Recht.

## Außenwirkungen und Prüfgrenzen

Das Speichern einer Bewerbung versendet keine Nachricht. E-Mail-Versand, externe Onlineeinreichung, Gastfreigabe, Supportzugriff und produktives Deployment haben unterschiedliche Wirkungen und Nachweise. Vor einem Versand sind Empfänger, Inhalt und Anhänge zu prüfen. Vor einer Datenbereinigung sind die konkreten betroffenen Datensätze und ein Wiederherstellungsweg zu prüfen. Ein kompletter Datenbank-Restore über zwischenzeitlich entstandene Benutzerarbeit ist kein sicherer pauschaler Rückweg.

## Sicherheitsprüfung bei Änderungen

1. Eingabefeld und Datenfluss bis zu SQL, HTML, Datei oder externer API identifizieren.
2. Besitzer-/Rollen-/Supportprüfung, CSRF und zulässige Zustandswechsel auf dem Server testen.
3. XSS- und SQL-Injection-Pfade einschließlich Rich-Text-, Import- und KI-Antworten prüfen.
4. Downloadpfad, MIME, Dateigröße, reale Ablagegrenze und Schutz vor direktem Webzugriff prüfen.
5. Fehlermeldungen auf konkrete, aber nicht geheimnisverratende Information kontrollieren.
6. Vor Deployment Quellstand und Zielhash vergleichen, Backups und Freigabe dokumentieren.

**Quellen:** [Anforderungen – Identität und Rollen](https://github.com/MLA62/JobSearch/blob/main/docs/jobsearch/REQUIREMENTS.md), [Programmdokumentation – Security Hardening](https://github.com/MLA62/JobSearch/blob/main/docs/jobsearch/PROGRAMMDOKUMENTATION.md), [Deploymentvertrag](https://github.com/MLA62/JobSearch/blob/main/docs/jobsearch/DEPLOYMENT.md), [Lizenz](https://github.com/MLA62/JobSearch/blob/main/LICENSE.md).
