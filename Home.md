# FitFuerInfo – Kurs‑ & Raumverwaltungssoftware
_Ein Ausbildungsprojekt im Berufskolleg für Gestaltung und Technik_

## Über das Projekt
FitFuerInfo ist eine webbasierte Verwaltungssoftware, die im Rahmen der Ausbildung zum Fachinformatiker  entwickelt wird. 

Das Projekt wird als fiktive Firmenlösung für „FitFuerInfo“ umgesetzt. Dieses entsteht in Gruppenarbeit des Berufskollegs für Gestaltung und Technik. Ziel ist es, eine vollständige, funktionsfähige Webanwendung zu planen, umzusetzen und zu dokumentieren.

## Funktionsübersicht
1. Accountverwaltung
* Systemverwalter kann Mitarbeiter anlegen/löschen
* Passwortregeln (mind. 4 Zeichen, Zahl, Kleinbuchstabe)
* Passwörter sind nur dem Nutzer bekannt
2. Kursprofile
* Mitarbeiter können eigene/zugewiesene Kursprofile erstellen, bearbeiten, löschen
* Fremde Profile sind nur lesbar
* Systemverwalter kann zusätzliche Eigentümer zuweisen
* Kursprofile enthalten u. a.:
- maximale Teilnehmerzahl
- benötigte Softwarepakete
3. Raumbuchung
* Alle Mitarbeiter können Räume einsehen und buchen
* Löschrechte/Erstellrechte: Systemverwalter
* Bearbeitungsrechte: Systemverwalter und von ihm zugewiesene Bearbeiter
* Räume enthalten:
- Anzahl der Arbeitsplätze
- installierte Software an den Arbeitsplätzen
- Automatische Prüfung: Passt der Raum zum Kursprofil?

## Technische Grundlage
FitFuerInfo basiert vollständig auf einer LAMP‑ähnlichen Umgebung:
* PHP v5.6 (VC11-Build)
... für die Backend-Logik wie Validierungen etc.
* MySQL / MariaDB
... für Datenbanktabellen, SQL Abfragen
* Apache Webserver
... für die Bereitstellung der Webseite
* Lindows
... für das Lokales Host-Betriebssystem

Die Software wird lokal über XAMPP 5.6.36 betrieben und ist damit vollständig offline nutzbar — ideal für Schulrechner und abgeschlossene Testumgebungen.

## Licensing
Dieses Projekt wird unter der MIT License veröffentlicht. Die Lizenz erlaubt eine freie Nutzung, Veränderung und Weiterverteilung der Software, solange der ursprüngliche Copyright‑Hinweis erhalten bleibt. Details zur Lizenz findest du in der Datei LICENSE.md im root-Verzeichnis des Repository.

## Contributing
FitFuerInfo ist ein Ausbildungsprojekt und wird ausschließlich innerhalb des Projektteams weiterentwickelt. Externe Beiträge, Pull Requests oder Issues werden nicht angenommen. Alle Regeln für **interne** Mitarbeit, Branch‑Strategie und Code‑Qualität sind in der Datei CONTRIBUTE.md im Repository dokumentiert.

## Repository & Wiki
* Code: `git clone https://github.com/HartzZFear/FitFuerInfo.git`
* Wiki: `git clone https://github.com/HartzZFear/FitFuerInfo.wiki.git`