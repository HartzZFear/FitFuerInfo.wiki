# Requirements
1. WindowsOS
* Windows Vista, 7, 8, 10, 11 (32‑bit kompatibel)
* Visual C++ Runtime: [vcredist_x86.exe](url)

2. Installed XAMPP v.5.6.36 (min. required Modules: Apache & MySQL)
* Download und Ausführen: [xampp-win32-5.6.36-0-VC11-installer.exe](https://sourceforge.net/projects/xampp/files/XAMPP%20Windows/5.6.36/xampp-win32-5.6.36-0-VC11-installer.exe/download)
* Installationspfad (WICHTIG!): U:/XAMPP_5.6.36
* Bei Bedarf...: [XAMPP WindowsFAQ](https://www.apachefriends.org/faq_windows.html)

# Initial Setup
Zum Initieren/Installieren der Anwendung liegt ein Powershellscript im root-Verzeichnis bereit. Dieser startet bei bedarf den MySQL- und Apache-Server im Hintergrund, verschiebt bei Bedarf die Frontend/Backend Dateien in den htdocs Ordner vom XAMPP Installationspfad und ruft SQL Befehle aus die bei Bedarf Tabellen erstellen und Dummy-Daten bereitstellen. Dieses Script muss nur einmalig pro lokaler Installation ausgeführt werden.
run `ps init.ps1`


# Start/Stop
* Zum Starten der Anwendung liegt ein Powershellscript bereit. Dieser startet bei bedarf den MySQL- und Apache-Server im Hintergrund. Alternativ können die Module auch über das XAMPP Controll Panel gestartet werden. 
run `ps ./start.ps1`

* Zum Stoppen der Anwendung liegt ebenfalls ein Powershellscript bereit. Dieser stopped bei bedarf die MySQL- und Apache-Server im Hintergrund.
Alternativ können die Module auch über das XAMPP Controll Panel gestoppt werden. 
run `ps ./stop.ps1`

