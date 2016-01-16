# Arbeitsschritte

Wir rechnen mit 8 Arbeitswochen.

1) CRAWLER (2 Wochen)

- Google Playstore (Janos)
- Amazon Appstore (Enrico)

2) PARSER (Svende, Lena) (3 Wochen)

- Raw-Text (HTML ohne Irrelevantes)
- Umwandlung ins XML-Format

3) QUALITY CHECK (1 Woche)

- Sprache
- Auto-Check der Qualität

4) MANUAL CHECK (1 Woche)

- manuelles Durchsehen
- Interface für manuelle Überprüfung (optional)

5) DOKUMENTATION (1 Woche)


# Mögliche Probleme

* Das HTML kann unterschiedlich strukturiert sein. Das kann zu Problemen
  beim Erstellen der XML-Struktur führen.
* Teilweise niedrige sprachliche Qualität der AGBs
* eventuelle Schwierigkeiten, Permissions zu crawlen (Javascript, PopUps)

# Vorgehen des Parsers

* lese Name der Eingabedateien, Name der Ausgabedatei, Store, Crawler, und Logging-Level über Kommandozeile (_optparse, logging_)
* Eingabedateien werden nacheinander abgearbeitet (_sqlite3_)
* falls Ausgabedatei noch nicht existiert, erstelle sie mit allen nötigen Feldern, ansonsten wird die bestehende Datenbank aktualisiert
* Felder der Eingabedatenbank: app_id, url, permissions
* Parsen der Webseiten nacheinander: HTML -> XML (_bs4_)
  * hole HTML (_urllib_)
  * beachte nur utf-8 codierte Webseiten und nur den Body
  * entferne ungewollte Tags
  * führe Split an folgenden Tags durch: h3, h2, h1, strong
  * beachte nur Paragraphen mit mehr als 10 Zeichen (zähle leere Paragraphen) und DSEs mit einer Gesamtlänge ab 100 Zeichen
* schreibe Daten in Ausgabedatenbank
  * app_id, url, permissions (aus Eingabedatenbank)
  * crawler_name, storename (Kommandezeile (optional))
  * text_crawlddate, text_raw, text_xml (Ergebnis des Parsens)
  * empty_text_count (Fehlerwert vom Parsen)
  * language, contains_keywords, text_xml_trimmed (autocheck, noch nicht integriert)

## Entfernen ungewollter Tags

* entferne Tags mit ungewolltem Namen (script, comment, footer, nav, ...)
* entferne Tags mit bestimmtem Text als Inhalt (back to top, view full policy)
* entferne tags mit bestimmten Keywords als id/class
  * entferne Tags mit Keywords menu/sidebar nur, wenn sie kurz sind