# Stellensuche, Schnellimport und manuelle Jobs

JeMa Jobs bietet drei Wege zu einem Jobdatensatz: manuelle Erfassung, Schnellimport einer bekannten Anzeige und profilbasierte Suche. Alle drei Wege führen letztlich zu einer **Stelle**; eine Bewerbung ist ein gesonderter Datensatz.

## Manuell erfassen

Unter **Jobs** werden Firma, vollständiger Titel, Arbeitsort, Arbeitsmodell, Pensum, Stellenart, Vertragsdauer, Befristung, Lohn samt Periode, Quell-URL, Beschreibung, Notizen, Fragen und Status gepflegt. Fehlt eine Firma, kann sie im vorgesehenen Ablauf angelegt werden. Ein Inserat kann zusätzlich als Datei hinterlegt werden. Bewahre den Originalinhalt in dessen Sprache und trenne ihn von eigenen Notizen oder einer lokalisierten Zusammenfassung.

Lange Titel und Beschreibungen dürfen in Karten und Tabellen umbrechen. HTML-formatierte Langtexte sollen dort als Klartext mit Absätzen erscheinen; in der Detail- beziehungsweise Dossieransicht kann die sichere Formatierung gerendert werden. Ein sichtbares `<p>` oder `<h2>` in einer Kartenkurzfassung ist kein gewünschtes Ergebnis.

## Schnellimport einer bekannten Anzeige

Füge eine oder mehrere direkte HTTPS-URLs oder Stellenbeschreibungen ein. Bei formatiert kopierten Webtreffern kann die App die hinter sichtbaren Linktexten gespeicherten Ziele übernehmen; reiner sichtbarer Text ohne Linkziel enthält diese Information nicht. **Vorschlag erstellen** zeigt einen modalen Fortschrittsverlauf pro Anzeige, verstrichene Zeit, Ergebnis und Fehler. Ein Importauftrag ist nicht erfüllt, wenn lediglich eine allgemeine Textantwort erscheint.

Die Anwendung analysiert die Originalausschreibung und erkannte Links zur Arbeitgeberseite. Belegte Firmen-, Adress- und Recruiting-Kontaktdaten können ergänzt werden. Wenn Anschrift oder Recruiting-Kontakt fehlen, kann zusätzliche öffentliche Recherche erfolgen; bevorzugt werden offizielle Unternehmens-, Karriere-, Impressums- und Registerseiten. Zitierte HTTPS-Quellen werden selbst abgerufen, und nur bestätigte Fakten sollen gespeichert werden. Bestehende eigene Datensätze werden gesucht; gefüllte Felder, Notizen, Bewerbungen und Dokumente werden nicht still überschrieben. Widersprüchliche Arbeitgeberzuordnungen sind ein eigenständiger Prüfpunkt.

Eine von dir manuell eingegebene Inserat-Adresse ist ein ausdrücklicher Importauftrag. Wenn allein die automatische Bestätigung der aktuellen Verfügbarkeit fehlt, soll eine lesbare Anzeige nicht deshalb verworfen werden. Das ist **nicht** dieselbe Schwelle wie bei automatisch vorgeschlagenen Suchtreffern. Bei unbestätigter Speicherung erst die Jobliste prüfen, statt denselben Import blind zu wiederholen.

## Profilbasierte Suche

Die Suchmaske startet mit Profilwerten, erlaubt aber gespeicherte individuelle Kriterien. Du wählst Quellen und Zielzahl und startest **Passende Jobs suchen**. Die App bevorzugt direkte, einzeln lesbare Originalanzeigen; Suchresultatseiten, Weiterleitungs-, Login- und generische Übersichtsseiten sind keine Originalausschreibungen. Abgelaufene, geschlossene, unlesbare, doppelte oder nicht belegbar verfügbare Kandidaten gehören nicht in die Ergebnistabelle.

Die KI bewertet aktive Kriterien anhand von Textbelegen. Die Anwendung berechnet daraus den gewichteten Match. Fehlende Angaben geben keine Punkte. Für automatische Vorschläge gelten mindestens 70 % sowie belegbare Rolle und Ort und kein harter Widerspruch zu Pensum oder Ausschlüssen. Ein bewusst schnellimportierter Job kann einen niedrigeren Match haben. Der Match ist eine Orientierung und keine Garantie, dass die Stelle noch offen oder persönlich geeignet ist.

## Grenzen und Verlauf der Suche

- Die Suche prüft höchstens 60 Anzeigen und höchstens drei Rechercherunden pro Quelle. Das ist ein Sicherheits- und Ressourcenlimit, kein Nachweis einer vollständig ausgeschöpften Jobsuche.
- Bei mehreren Quellen wird zunächst annähernd gleich verteilt; produktive Quellen können danach ungenutztes Budget erhalten. Wiederholt gesperrte Quellen ohne lesbare Anzeige werden für diesen Lauf beendet.
- Sobald ein brauchbarer Treffer vorliegt, kann **Resultate** die bisherigen Treffer öffnen und weitere Suche beenden. Die Fortschrittsanzeige bleibt bis zur bewussten Aktion sichtbar.
- Suchtreffer werden nach Match absteigend angezeigt. Ergebnislisten veralten nach 15 Minuten oder geänderten Kriterien; vor der Übernahme wird erneut geprüft.
- Eine erkennbare Lohnperiode muss aus dem Originalbeleg folgen. `/Monat`, `/Jahr` und Stundenangaben werden nicht erraten oder still umgerechnet.
- Die Debug-Datei der aktuellen Sitzung trennt Profilablehnung von Abruf-, Vertrag- und KI-Fehlern; sie enthält keine vollständigen Bewerbungs- oder Kontakttexte und wird nicht automatisch versandt.

## Übernahme eines Treffers

**Übernehmen** öffnet einen zweistufigen Dialog: Original und Firmendaten lesen, dann Datensätze speichern. Während des Lesens kann abgebrochen werden. Während der abschließenden Datenbanktransaktion ist Abbrechen gesperrt, damit kein unklarer Teilzustand entsteht. Nach Erfolg öffnet sich der Job. Prüfe Arbeitgeber, Kontakt, Quelle und Match-Begründung im gespeicherten Datensatz. Eine wiederholte Übernahme derselben eigenen Quell-URL kann belegte leere Felder ergänzen; sie soll keine Bewerbung und keine Notiz ersetzen.

## Originaldatei und PDF

Ein echter manueller PDF- oder Bild-Upload kann als Inseratdatei verwahrt werden. Ohne verfügbaren Browser-Renderer wird nicht automatisch ein originalgetreues PDF oder PNG erzeugt. Historische, aus Tabellen erzeugte PDFs sind nicht mit einer Kopie des Originalinserats gleichzusetzen.

**Quellen:** [Anforderungen – Firmen, Stellen und Kontakte](https://github.com/MLA62/JobSearch/blob/main/docs/jobsearch/REQUIREMENTS.md), [integrierte Hilfe – Stellen suchen](https://github.com/MLA62/JobSearch/blob/main/docs/jobsearch/help/de-CH.md), [Programmdokumentation](https://github.com/MLA62/JobSearch/blob/main/docs/jobsearch/PROGRAMMDOKUMENTATION.md).
