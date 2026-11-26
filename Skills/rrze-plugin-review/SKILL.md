---
name: rrze-plugin-review
description: Prüft ein WordPress-Plugin gegen die RRZE-SPEC und bewertet Sicherheit, Codequalität, externe Ressourcen und Barrierefreiheit. Verwenden bei jedem Plugin-Review oder jeder Plugin-Prüfung für RRZE/FAU.
---

# RRZE Plugin Review

Prüft ein WordPress-Plugin gegen den RRZE WordPress Plugin Engineering Standard und liefert eine Ergebnisübersicht zu Sicherheit, Codequalität, externen Ressourcen und Barrierefreiheit. Bei Plugins aus dem WordPress-Verzeichnis und bei kommerziellen Plugins kommt eine Recherche zu bekannten Sicherheitslücken und zum Pflegestand hinzu.

## Grundregeln

- Melde nur Prüfungen, die tatsächlich gelaufen sind. Trenne strikt zwischen **ausgeführt** (Tools, Tests), **statisch geprüft** (Code gelesen oder per grep), **nicht geprüft / offen**.
- Nichts erfinden. Wenn Daten fehlen (z. B. kein CVE-Eintrag gefunden, Code nicht vollständig vorhanden), steht das ausdrücklich im Bericht.
- Jeder Befund nennt Datei und Zeile, und den betroffenen SPEC-Abschnitt, wenn es einen gibt.
- Code-Beispiele in Korrekturvorschlägen folgen dem K&R-Stil und kommen ohne Arrow Functions und anonyme Funktionen aus.

## Schritt 1: SPEC laden (immer)

1. Lade **immer** den aktuellen Kurzstandard:
   https://github.com/RRZE-Webteam/SPEC/blob/main/RRZE-WordPress-Plugin-LLM-Shortcut.md
   Notiere die Versionsnummer im Bericht.
2. Lade zusätzlich den vollständigen Standard, sobald einer dieser Fälle eintritt:
   https://github.com/RRZE-Webteam/SPEC/blob/main/RRZE-WordPress-Plugin.md
   - Ein Befund bewegt sich in einer Grauzone oder muss genau belegt werden.
   - Die Prüfung betrifft Details, die der Kurzstandard nur anreißt, etwa Externe Ressourcen (§24, §44.1, §45), Sicherheit (§19–§22, §25), Barrierefreiheit (§30, §55), Blöcke (§32), Assets und Build (§36–§42), Multisite und Konfiguration (§13–§18) oder den Review-Katalog (§61).
   - Bei Widersprüchen gilt immer der vollständige Standard.
   Das Dokument ist lang. Lies gezielt die Abschnitte, die du brauchst, und lies über das Seitenende hinaus weiter (Offset), falls nötig.
3. Wenn ein Abruf scheitert, etwa wegen eines Rate-Limits, versuche es noch einmal einzeln. Scheitert er wieder, sag im Bericht, welcher Standard nicht geladen werden konnte, und prüfe nicht aus dem Gedächtnis weiter, als wäre er geladen.

## Schritt 2: Plugin einordnen

Stelle fest, woher das Plugin kommt:

- **RRZE-eigen**: GitHub/GitLab `RRZE-Webteam` oder RRZE-Autoren. Volle SPEC-Prüfung.
- **WordPress-Plugin-Verzeichnis**: wordpress.org/plugins/<slug>. SPEC-Prüfung als Maßstab für die Zulassung zum RRZE-CMS, dazu Recherche (Schritt 5).
- **Kommerziell**: Freemium, Pro-Version, Lizenzserver. Wie beim Verzeichnis, zusätzlich Lizenz- und Update-Mechanismus und Calls nach Hause prüfen.

Fehlt der Quellcode, frag danach (ZIP, Repo-URL, Ordner). Ohne Code ist nur die Recherche möglich, und das wird so benannt.

## Schritt 3: Werkzeuge (falls verfügbar)

Prüfe mit `which` beziehungsweise durch einen Versuch, was vorhanden ist. Nutze nur, was tatsächlich läuft:

- `phpcs` mit WordPress Coding Standards (`--standard=WordPress`)
- `wp plugin check <slug>` (Plugin Check, SPEC §55.1)
- `npm run lint:js` / `lint:css`, falls `package.json` mit `@wordpress/scripts` vorhanden ist
- `composer audit` und `npm audit` für bekannte Lücken in Abhängigkeiten

Was nicht verfügbar ist, steht im Bericht unter „nicht ausgeführt“.

## Schritt 4: Statische Prüfung

### Sicherheit
Durchsuche den Code gezielt nach:
- `$_GET`, `$_POST`, `$_REQUEST`, `$_COOKIE`, `$_SERVER` ohne `sanitize_*` / `wp_unslash` / Validierung
- Ausgaben ohne Escaping (`echo $`, `print $`, `<?= $`), falscher Escape-Kontext (`esc_html` in Attributen, `esc_url` fehlt)
- `$wpdb->query|get_results|get_var|get_row` mit Variablen ohne `$wpdb->prepare()`
- `register_rest_route` ohne `permission_callback` oder mit `__return_true` für schreibende Routen
- `wp_ajax_` / `wp_ajax_nopriv_`, `admin_post_` ohne `check_ajax_referer` / `wp_verify_nonce` **und** `current_user_can` (SPEC: ein Nonce ist keine Berechtigung)
- `eval(`, `assert(`, `create_function`, `unserialize(` auf fremden Daten, `exec|shell_exec|system|passthru|proc_open|popen`, `include|require` mit Variablen
- Datei-Uploads und -Schreibzugriffe außerhalb von `wp_upload_dir()`, fehlende MIME- und Dateinamenprüfung
- Secrets oder API-Keys im Repo, im HTML/JS, in REST-Antworten, Logs oder Source Maps
- `file_get_contents`/`curl_*` für Remote-Abrufe statt der WordPress HTTP API, fehlende Timeouts

### Codequalität
- Struktur: Namespace, Autoloading, Wrapper-Klasse, Präfixe für Optionen, Transients und Hooks (RRZE: `rrze-`/`rrze_`, nie `wp-`/`wpds-` für eigene Tokens)
- K&R-Klammerstil, keine PHP-Arrow-Functions und anonymen Funktionen (SPEC §10, §11)
- Multisite-Fähigkeit, Aktivierung, Deinstallation, Migrationen, keine PHP-Objekte in Optionen
- Deprecated APIs, Kompatibilität mit den von RRZE betriebenen WP- und PHP-Versionen
- Build: `package.json` als Versionsquelle, `package-lock.json` committet, keine Source Maps in Produktion, `main` lauffähig ohne Build
- i18n: alle sichtbaren Strings übersetzbar, Text-Domain korrekt
- Neue inhaltsbezogene Shortcodes sind nach SPEC unzulässig, Blöcke sind Pflicht
- Wartbarkeit: toter Code, Duplikate, Fehlerbehandlung, Logging nach `wp-content/log/`

### Externe Ressourcen
- Suche nach `https?://` in `wp_enqueue_*`, `wp_register_*`, Templates, JS und CSS (`@import`, `url(`), nach `fonts.googleapis`, `fonts.gstatic`, `cdn`, `jsdelivr`, `unpkg`, `cdnjs`, `gravatar`, `google-analytics`, `gtag`, `facebook`, `youtube`, `vimeo`, `maps.google`, `recaptcha`, iframes und dynamisch erzeugten `<script>`-Elementen
- Serverseitige Requests (`wp_remote_*`): Ziel, gesendete Daten, personenbezogene Daten, Drittland, Timeout, Caching
- Telemetrie, Lizenzserver, Update-Checks, Werbe- und Upsell-Inhalte, die von außen geladen werden
- Cookies und `localStorage`/`sessionStorage`: Name, Zweck, Einwilligungspflicht
- Maßstab: Laufzeit-Ressourcen von Dritten sind nach SPEC §24 standardmäßig verboten. Sie sind nur mit Freigabe, Einwilligung oder als dokumentierter, funktional notwendiger Dienst zulässig.

### Barrierefreiheit (Ziel WCAG 2.2 AA)
- Semantisches HTML vor ARIA, native Controls
- Tastaturbedienbarkeit, sichtbarer Fokus (`outline: none` ohne Ersatz ist ein Befund)
- Labels programmatisch verknüpft, Fehlermeldungen dem Feld zugeordnet und nicht nur über Farbe
- Live-Regions für Statusmeldungen, Fokusführung bei Dialogen und Modals
- Überschriftenhierarchie, Kontraste (soweit aus CSS ableitbar), Alt-Texte
- Schriftgrößen in `rem`, nicht `px`
- Der Code allein ersetzt keinen Test im Browser: Was nur manuell oder mit axe-core prüfbar ist, kommt unter „offen“.

## Schritt 5: Recherche (nur Plugins aus dem Verzeichnis oder kommerzielle Plugins)

Suche im Web:
- **Bekannte Sicherheitslücken**: WPScan Vulnerability Database, Patchstack, Wordfence Intelligence, NVD/CVE, außerdem Sicherheitsmeldungen des Herstellers. Für jede Lücke: CVE/ID, Typ, betroffene Versionen, behoben in Version, Schweregrad (CVSS) und ob die geprüfte Version betroffen ist.
- **Pflegestand**: letzte Aktualisierung und aktuelle Version (Seite auf wordpress.org oder beim Hersteller), Changelog der letzten Releases, „Getestet bis“ (WP-Version), mindestens nötige PHP-Version, aktive Installationen, unbeantwortete Support-Threads, eventuell Schließung oder Entfernung aus dem Verzeichnis.
- **Hersteller**: Wechsel des Besitzers oder Übernahmen in letzter Zeit (Supply-Chain-Risiko), Lizenzmodell.

Grokipedia und welt.de sind als Quelle ausgeschlossen. Jede Quelle wird mit Link angegeben. Findet sich nichts, steht im Bericht „keine Einträge gefunden in: …“. Das heißt nicht automatisch, dass keine Lücke existiert.

## Schritt 6: Bericht

### Ergebnisübersicht (immer an erster Stelle)

| Bereich | Bewertung | Kurzbegründung |
|---|---|---|
| SPEC-Konformität | … | … |
| Sicherheit | … | … |
| Codequalität | … | … |
| Externe Ressourcen | … | … |
| Barrierefreiheit | … | … |
| Bekannte Lücken / Pflege (nur Verzeichnis und kommerziell) | … | … |

Bewertungsstufen: **OK** · **Mängel** (behebbar, kein Blocker) · **Kritisch** (blockiert Einsatz oder Zulassung) · **Nicht beurteilbar** (Daten fehlen, mit Grund).

Darunter eine **Gesamtempfehlung** in einem Satz: einsetzbar / einsetzbar nach Behebung von … / nicht einsetzbar.

### Details
1. Kontext: Plugin, Version, Herkunft, geprüfter Stand (Commit/Version), SPEC-Version
2. Befunde je Bereich, sortiert nach Schwere: Datei:Zeile, Problem, SPEC-Abschnitt, Korrekturvorschlag
3. Recherche-Ergebnisse mit Quellen (falls zutreffend)
4. Prüfumfang: ausgeführt / statisch geprüft / nicht geprüft oder offen
5. Annahmen und Lücken
