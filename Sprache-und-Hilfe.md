# Sprache, Übersetzungen und Hilfe

JeMa Jobs unterstützt fünf Oberflächensprachen: **Deutsch (Schweiz)** `de-CH`, **Französisch (Schweiz)** `fr-CH`, **Englisch (UK)** `en-GB`, **Portugiesisch (Brasilien)** `pt-BR` und **Spanisch (Mexiko)** `es-MX`. Die Sprache der Bedienoberfläche ist von der Sprache eines Lebenslaufs, einer Bewerbung oder eines Stelleninserats unabhängig.

## Wie die Sprache gewählt wird

`normalizeLocale()` führt bekannte Sprachvarianten auf die unterstützten Codes zurück. `currentLocale()` nimmt zunächst die Sitzung, dann die gespeicherte Benutzereinstellung und schließlich Browser-/Standardwerte. Ein Wechsel über den Sprachparameter setzt die Sitzung; das Profil speichert die langfristige Präferenz. Ein Seitenwechsel oder erneutes Anmelden darf die gewählte Sprache nicht unbemerkt verlieren.

Das Umschalten übersetzt **nicht** vorhandene Stellenbeschreibungen, Firmen- und Personennamen, E-Mails, Notizen, Dateiinhalte oder selbst geschriebene Bewerbungstexte. Eine Bewerbungs- oder Dokumentsprache wird separat festgelegt. Das ist wichtig, wenn die Oberfläche beispielsweise französisch ist, ein englischer Lebenslauf zugeordnet und eine deutsche Bewerbung geschrieben wird.

## Technische Textauflösung

Die Tabellen `ui_text_keys` und `ui_text_translations` enthalten Schlüssel und freigegebene Übersetzungen. `tr(key, locale, replace)` sucht den freigegebenen Text der aktuellen Sprache, dann `de-CH`, schließlich den Schlüssel selbst; Platzhalter wie `{count}` werden eingesetzt. Sprachkataloge werden pro Request zwischengespeichert. Ein sichtbarer Raw-Key oder eine unerwartet deutsche Stelle in einer anderen Locale kann deshalb ein fehlender oder nicht freigegebener DB-Text sein, kein Inhaltsfehler des Benutzers.

Die Tabelle `ui_text_cache_versions` ist vorhandene Infrastruktur, aber nicht gleichbedeutend mit einem vollständig ausgebauten globalen Cache. `translateUiHtml()` bearbeitet historische Oberflächenbereiche nachträglich; neue Masken sollten stabile `tr()`-Schlüssel verwenden. Die Seite für eigene Datensatzübersetzungen ist keine vollständige Verwaltung aller UI-Keys.

## Zentrales Hilfesystem

[`docs/jobsearch/help/source.json`](https://github.com/MLA62/JobSearch/blob/main/docs/jobsearch/help/source.json) ist die redaktionelle Quelle für **24 stabile Themen-IDs** mit Kategorien, Seitengruppen, Links, Titeln, Kurzfassungen, Schritten und Hinweisen in allen fünf Sprachen. Die zentrale Hilfe und die kontextbezogenen Hilfefenster verwenden dieselben Themen. Eine Seitengruppe wird über ihre exakte Seiten-ID zugeordnet, nicht aus einem übersetzten oder englischen Titel erraten. Die Suche berücksichtigt Titel, Kurzfassung, Schritte und Hinweise.

Der Generator `php -n tools/build_help.php` erzeugt markierte PHP-Seeds und fünf lesbare Handbücher unter `docs/jobsearch/help/`. Die Seiten im [Hilfe-Ordner](https://github.com/MLA62/JobSearch/tree/main/docs/jobsearch/help) sind nützlich zum Lesen, aber nicht die redaktionelle Quelle. `php -n tools/build_help.php --check` meldet abweichende generierte Dateien. Änderungen in nur einer erzeugten Sprachseite würden beim nächsten Generatorlauf verloren gehen.

Beim Start oder bei einem neuen Inhaltshash übernimmt `seedReviewedHelp()` den freigegebenen Hilfe-/Kontextkatalog in einer Transaktion mit Advisory Lock und Migrationsmarker. Alte Initialseeds sollen die verwalteten Hilfetexte nicht wieder überschreiben. `localizedHelpTopics()` liest die DB-Texte für die zentrale Hilfe, `localizedContextHelpTopics()` für die jeweilige Seite.

## Redaktioneller Ablauf

1. Aktuelles Verhalten im Formular, Handler und Ergebnis kontrollieren; veraltete Hilfe nicht bloß übersetzen.
2. Das Thema und erforderliche UI-Schlüssel in `source.json` für **alle fünf** Sprachen bearbeiten. Platzhalter und Linkziele gleich halten.
3. Generator ausführen und erzeugte Änderungen prüfen. Neue Themen-IDs und Kontextzuordnungen müssen stabil bleiben.
4. `--check`, PHP-Hilfe-/Seedtests und Browser-Fixtures in fünf Sprachen durchführen. Suche, Kategorie, leere Ergebnisse, Dialog, Tastatur/Escape, Fokus und mobile Breite prüfen.
5. Nach Deployment die echte DB-Laufzeit je Locale testen. Ein deutscher Fallback darf fehlende Übersetzungen nicht als vollständig kaschieren.

## Bekannte Grenze

Die historischen UI-Texte liegen nicht vollständig als sauberer versionierter Seed vor. Für einen identischen Neuaufbau aus leerer Datenbank ist ein bereinigter Export der genehmigten UI-Kataloge nötig. Dieser Export darf keine privaten Datensatztexte oder Geheimnisse enthalten. Die fünfsprachige Hilfe ist umfassend gepflegt; daraus folgt **nicht**, dass jede ältere Beschriftung der Anwendung bereits vollständig übersetzt ist.

**Quellen:** [i18n- und Hilfekonzept](https://github.com/MLA62/JobSearch/blob/main/docs/jobsearch/DB_I18N_CONCEPT.md), [Testplan](https://github.com/MLA62/JobSearch/blob/main/docs/jobsearch/TESTING.md), [Hilfe-Quelle](https://github.com/MLA62/JobSearch/blob/main/docs/jobsearch/help/source.json).
