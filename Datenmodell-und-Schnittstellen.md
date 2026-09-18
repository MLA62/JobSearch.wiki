# Datenmodell und Schnittstellen

Die [generierte Datenbankreferenz](https://github.com/MLA62/JobSearch/blob/main/docs/jobsearch/DATA_MODEL.md) enthält das vollständige SQL-Basisschema, historische DDL-Dateien und bedingte Runtime-Erweiterungen. Das [Schnittstelleninventar](https://github.com/MLA62/JobSearch/blob/main/docs/jobsearch/INTERFACES.md) listet GET-Seiten, Exportendpunkte, POST-Aktionen, Formfelder und Funktionssignaturen. Diese Wikiseite erläutert die Beziehungen und typische Verträge, ersetzt aber nicht die aktuelle SQL-Definition.

## Zentrale Entitäten

| Tabelle oder Gruppe | Fachlicher Inhalt | Wichtige Beziehung |
| --- | --- | --- |
| `users`, `user_preferences`, `user_profile_links`, `user_language_skills` | Konto, Suchwünsche, Links, Sprachen | Benutzer ist Eigentümer seines CRM-Bestands. |
| `companies`, `company_relationships` | Arbeitgeber, Vermittler und Beziehungen | Firma hat Jobs und Kontakte; Vermittlerrolle ist gesondert. |
| `jobs`, `job_sources`, `job_questions` | Stellenangebot, Originalquelle, Fragen | Job verweist auf Firma, nicht unmittelbar auf einen Versand. |
| `contacts`, `contact_logs`, `contact_log_documents` | Personen und dokumentierte Interaktionen | Kontakt gehört zu Firma und kann Job/Bewerbung betreffen. |
| `applications`, `application_status_history` | Bewerbung und Statusverlauf | Bewerbung verweist auf Job; Wechsel werden datiert. |
| `user_documents`, `application_documents`, `document_types` | Dateien, Versionen, Typ und Zuordnungen | Zuordnung ist vom Stammdokument und Versand getrennt. |
| `calendar_events`, `google_calendar_event_links` | explizite Termine, Projektion und externe Zuordnung | Quelle und Zielereignis müssen eindeutig bleiben. |
| `saved_reports` und Spalten-/Filter-/Sort-Tabellen | benutzerdefinierte Auswertung | Definition und Ergebnisansicht gehören dem Benutzer. |
| `roles`, `user_roles`, `support_access_grants`, `auth_tokens` | Berechtigung, Support und Authentisierung | Adminrolle ersetzt keine Supportfreigabe. |
| `ui_text_keys`, `ui_text_translations`, `app_migrations` | Oberflächentext und Laufzeitstand | stabile Sprachkeys, versionierte Migrationen. |

Weitere Tabellen betreffen E-Mail, Freigaben, Audit, Importläufe, generierte Dateien und Vorlagen. Nicht jede Tabelle ist für einen Report oder die Admin-KI frei schreibbar. Owner-, Lösch- und Speicherpfadfelder sind technische Schutz- und Identitätsfelder, keine normalen Formularoptionen.

## Relationen im Bewerbungsprozess

```text
Benutzer ── besitzt ──> Firma ── hat ──> Job ── hat ──> Bewerbung
   │                     └── hat ──> Kontakt   ├── Statusverlauf
   ├── Dokumentversionen ────────────────┐    ├── Dokumentzuordnungen
   └── Termine und Reports               └────└── Termine/Kontaktaktivitäten
```

Der Textgraph zeigt nur den fachlichen Kern. Ein Kontakt kann für mehrere Bewerbungen zuständig sein; eine Bewerbung kann einen Vermittlerbezug zusätzlich zur eigentlichen Stellenfirma haben. Bei jeder Verknüpfung sind Eigentümer und Soft-Delete-Status zu prüfen. Gelöschte Einträge sollen eine spätere neue Anlage nicht durch alte Eindeutigkeitswerte blockieren; Wiederherstellung ist kein Ersatz für korrektes Neuanlegen.

## Beispiel: Dokumentrelevanz ab 2.4.24

`user_documents.is_application_relevant` ist ein `TINYINT(1) NOT NULL DEFAULT 0`. Nur eigene, aktuelle, nicht gelöschte Profildokumente mit Wert 1 werden in der Bewerbungsmaske als hinzufügbar vorgeschlagen. Die tatsächlichen Anhänge einer Bewerbung stammen aus `application_documents`; eine nachträgliche Änderung der Vorschlagsmarkierung entfernt bestehende Beziehungen nicht. Eine neue Version übernimmt den bisherigen Wert im Formular, bleibt aber vor dem Upload änderbar. Das Feld ist auch für Dokumentreports und den Admin-KI-Datenvertrag vorgesehen.

## GET, POST und Export

Die Anwendung verwendet einen Front Controller mit `?page=...`. Beispielhafte Seiten sind `jobs`, `companies`, `contacts`, `applications`, `documents`, `calendar`, `reports`, `job_room_helper`, `admin_users` und `admin_ai`. POST-Requests tragen einen `action`-Wert, CSRF und formularspezifische Felder. Download- und Exportendpunkte können Dateien ausliefern, aber nur nach passender Autorisierung. Die exakte, aus dem Quellcode generierte Liste steht in [`INTERFACES.md`](https://github.com/MLA62/JobSearch/blob/main/docs/jobsearch/INTERFACES.md); ein dort aufgeführter technischer Endpunkt ist nicht automatisch eine frei zugängliche Bedienmaske.

## DDL und Migrationen richtig lesen

[`01_schema.sql`](https://github.com/MLA62/JobSearch/blob/main/sql/jobsearch/01_schema.sql) beschreibt die Basis. Spätere nummerierte Dateien belegen historische Ergänzungen, zum Beispiel Soft-Delete-Eindeutigkeit, Security Hardening und Dokumentrelevanz. Zusätzlich führt die Anwendung bedingte `ensureColumn`-, Index- und Seedoperationen mit Migrationsmarkern aus. Deshalb weder nur die erste SQL-Datei als vollständigen Stand ausgeben noch alle historischen ALTER-Dateien blind und mehrfach über eine produktive Datenbank laufen lassen. Vor einer Schemaänderung gehören ein identifiziertes Ziel, ein verifiziertes Backup, ein Migrationsplan und eine read-only Nachkontrolle zusammen.

**Quellen:** [`01_schema.sql`](https://github.com/MLA62/JobSearch/blob/main/sql/jobsearch/01_schema.sql), [Datenbankreferenz](https://github.com/MLA62/JobSearch/blob/main/docs/jobsearch/DATA_MODEL.md), [Schnittstelleninventar](https://github.com/MLA62/JobSearch/blob/main/docs/jobsearch/INTERFACES.md), [Release 2.4.24](https://github.com/MLA62/JobSearch/blob/main/docs/jobsearch/RELEASE-2.4.24.md).
