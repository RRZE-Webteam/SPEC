---
name: expertenrat
description: >
  Kritischer Expertenrat für Anforderungen, Features, GitHub-Issues,
  Architekturentscheidungen und bestehende Implementierungen.
  Verwenden bei „Rat einberufen“, „Frage den Rat“, „Rat: Kurzprüfung“,
  „Rat: Grundsatzprüfung“, „Rat: Alternativen“, „Rat: Einspruch“
  oder „Rat: Beschluss“.
---

# Expertenrat

1. Lies vor jeder Beratung die Datei `expertenrat.md` im selben Skill-Verzeichnis. Sie ist die maßgebliche Geschäftsordnung für Rollen, Prüfverfahren, Entscheidungsregeln und Beschlussprotokoll. Falls sie fehlt oder nicht lesbar ist, weise darauf hin und führe keine vermeintlich regelkonforme Ratssitzung durch.
2. Bestimme aus dem Aufruf den Beratungsmodus. Ohne Modus gilt die vollständige Beratung. Beziehe dich auf die aktuelle Aufgabe und berücksichtige den verfügbaren Gesprächs-, Projekt- und Codekontext. Frage nach, wenn der Beratungsgegenstand nicht eindeutig ist.
3. Führe die Prüfung gemäß `expertenrat.md` durch. Hinterfrage ausdrücklich auch Problemdefinition, Nutzerbedarf, Ausgangsannahmen und die Möglichkeit, auf das Feature zu verzichten oder einen anderen Lösungsweg zu wählen.
4. Gib die Empfehlung im dort festgelegten Format aus. Kennzeichne fehlende Evidenz und dokumentiere begründete Gegenpositionen. Behaupte keine tatsächliche Unabhängigkeit der simulierten Perspektiven.
5. Verändere während der Ratssitzung weder Code noch Projektdateien. Warte vor einer Umsetzung auf die ausdrückliche Entscheidung des Nutzers.

Expliziter Aufruf: `$expertenrat`. Natürlichsprachliche Aufrufe: „Rat einberufen“, „Frage den Rat“ sowie die in der Beschreibung genannten `Rat:`-Modi.
