<html>
<body>
<!--StartFragment--><p dir="ltr">Anleitung für die Einrichtung des Arbeitsplatzes. Einmal komplett durchgehen,
danach reicht der Abschnitt "Täglicher Ablauf" am Ende.</p>

<p dir="ltr">Aufwand: ca. 30–45 Minuten.</p>

<hr>
<h2 dir="ltr">1. XAMPP installieren</h2>

<p dir="ltr"><strong>Wichtig: Es muss Version 5.6.36 sein, nicht die neueste.</strong></p>

<p dir="ltr">Der Schulrechner hat XAMPP 5.6.36 mit PHP 5.6. Wenn wir zu Hause auf PHP 8
entwickeln, läuft bei der Abgabe auf dem Schulrechner nichts mehr. Deshalb
arbeiten alle drei mit derselben Version.</p>

<p dir="ltr"><strong>Download:</strong>
<code>sourceforge.net/projects/xampp/files/XAMPP Windows/5.6.36/</code>
→ Datei <code>xampp-win32-5.6.36-0-VC11-installer.exe</code></p>

<p dir="ltr">Für 5.6 gibt es nur die 32-Bit-Variante. Die läuft auf 64-Bit-Windows
problemlos.</p>

<p dir="ltr"><strong>Installation:</strong></p>

<ol dir="ltr">
<li>Installer starten. Die UAC-Warnung mit OK bestätigen – die kommt immer.</li>
<li>Installationspfad: <strong><code>C:\xampp</code> beibehalten</strong>, nicht nach
<code>C:\Program Files (x86)</code> installieren. Dort fehlen Schreibrechte und
Apache kann keine Dateien anlegen.</li>
<li>Den Vorschlag, UAC per msconfig abzuschalten, ignorieren. Unnötig.</li>
<li>Bei den Komponenten reichen Apache, MySQL und phpMyAdmin.</li>
</ol>

<p dir="ltr" style=""><strong>Prüfen, ob es läuft:</strong></p>

<ol dir="ltr" style="">
<li>XAMPP Control Panel öffnen, bei <strong>Apache</strong> und <strong>MySQL</strong> auf Start klicken.
Beide müssen grün hinterlegt sein.</li>
<li>Im Browser <code>http://localhost/dashboard</code> aufrufen → XAMPP-Seite erscheint.</li>
<li>Im Browser <code>http://localhost/phpmyadmin</code> aufrufen → phpMyAdmin erscheint.</li>
</ol>

<p dir="ltr" style=""><strong>Wenn Apache nicht startet:</strong> Meist belegt ein anderes Programm Port 80
(Skype, IIS, VMware). Im Control Panel steht die Ursache im Log. Fix: in
<code>C:\xampp\apache\conf\httpd.conf</code> <code>Listen 80</code> auf <code>Listen 8080</code> ändern, dann
läuft alles unter <code>http://localhost:8080/</code>.</p>

<p dir="ltr" style=""><strong>PHP-Version kontrollieren:</strong> Im Control Panel neben Apache auf "Config" →
"PHP (php.ini)". Oben in der Titelzeile oder über <code>http://localhost/dashboard</code>
muss PHP 5.6.x stehen.</p>

<hr style="">
<h2 dir="ltr" style="">2. Git installieren und Repo klonen</h2>

<p dir="ltr" style=""><strong>Git installieren:</strong> <code>git-scm.com</code> → Download for Windows. Bei der
Installation alle Standardeinstellungen durchklicken.</p>

<p dir="ltr" style=""><strong>Repo klonen</strong> – Eingabeaufforderung öffnen (Windows-Taste, "cmd" eingeben):</p>

<div role="group" aria-label="Code" tabindex="0" style=""><div><div></div></div><div><pre style="color: rgb(234, 236, 240); background: transparent; font-family: var(--font-mono);"><code style="color: rgb(234, 236, 240); background: transparent; font-family: var(--font-mono); white-space: pre-wrap;">cd C:\xampp\htdocs
git clone https://github.com/HartzZFear/Mission12B.git fitfuerinfo
cd fitfuerinfo
git config user.name "DEIN-GITHUB-NAME"
git config user.email "deine@mail.de"</code></pre></div></div>

<p dir="ltr" style="">Das Projekt liegt jetzt unter <code>C:\xampp\htdocs\fitfuerinfo</code> und ist später
im Browser unter <code>http://localhost/fitfuerinfo</code> erreichbar.</p>

<p dir="ltr" style=""><strong>Nicht als ZIP herunterladen.</strong> Beim ZIP fehlt der <code>.git</code>-Ordner. Ohne den
kann man nicht committen, nicht pushen und sieht keine Änderungen der
anderen. Nur der Klon funktioniert.</p>

<hr style="">
<h2 dir="ltr" style="">3. GitHub-Zugang einrichten (Personal Access Token)</h2>

<p dir="ltr" style="">Beim ersten Push fragt Git nach Anmeldedaten. <strong>Das GitHub-Passwort
funktioniert dort nicht mehr</strong>, es wird ein Token gebraucht. Jeder erstellt
sich einen eigenen.</p>

<ol dir="ltr" style="">
<li>GitHub öffnen → Profilbild oben rechts → <strong>Settings</strong>
(Account-Settings, nicht die Repo-Settings)</li>
<li>Linke Seitenleiste ganz nach unten → <strong>Developer settings</strong></li>
<li><strong>Personal access tokens</strong> → <strong>Tokens (classic)</strong></li>
<li>Rechts oben <strong>Generate new token</strong> → <strong>Generate new token (classic)</strong></li>
<li>Ausfüllen:
<ul dir="ltr">
<li>Note: <code>Mission12B lokal</code></li>
<li>Expiration: 90 days</li>
<li>Scopes: nur den obersten Haken bei <strong><code>repo</code></strong> setzen</li>
</ul>

</li>
<li>Unten <strong>Generate token</strong></li>
<li><strong>Der Token wird nur einmal angezeigt.</strong> Sofort kopieren und sicher
ablegen. Nicht ins Repo committen, nicht in WhatsApp schicken.</li>
</ol>

<p dir="ltr" style="">Beim ersten <code>git push</code>:</p>

<ul dir="ltr" style="">
<li>Username: dein GitHub-Benutzername</li>
<li>Password: der Token (beginnt mit <code>ghp_</code>)</li>
</ul>

<p dir="ltr" style="">Windows merkt sich das danach. Falls man sich vertippt und der Push
fehlschlägt, merkt sich Windows die falschen Daten: Systemsteuerung →
Anmeldeinformationsverwaltung → Windows-Anmeldeinformationen → Eintrag
<code>git:https://github.com</code> löschen, dann neu pushen.</p>

<p dir="ltr" style=""><strong>Alternative ohne Token:</strong> GitHub Desktop installieren und einmal per
Browser einloggen. Clone, Commit und Push laufen dann per Klick. Für den
Einstieg völlig in Ordnung.</p>

<hr style="">
<h2 dir="ltr" style="">4. Datenbank einrichten</h2>

<p dir="ltr" style="">Jeder hat seine <strong>eigene lokale Datenbank</strong>. Es gibt keine zentrale DB auf
einem Rechner – das wäre bei der Abgabe auf dem Schulrechner nicht
erreichbar. Synchronisiert wird über die SQL-Dateien im Repo.</p>

<p dir="ltr" style="">Die beiden Dateien liegen nach dem Klonen bereits unter
<code>C:\xampp\htdocs\fitfuerinfo\db\</code>.</p>

<p dir="ltr" style=""><strong>Import:</strong></p>

<ol dir="ltr" style="">
<li><code>http://localhost/phpmyadmin</code> öffnen</li>
<li>Reiter <strong>Importieren</strong> → <code>db/schema.sql</code> auswählen → OK
(legt die Datenbank <code>fitfuerinfo</code> mit allen Tabellen an)</li>
<li>Links in der Baumansicht <strong><code>fitfuerinfo</code> anklicken</strong></li>
<li>Wieder <strong>Importieren</strong> → <code>db/seed.sql</code> → OK (Testdaten)</li>
</ol>

<p dir="ltr" style=""><strong>Diese Meldungen sind normal und kein Fehler:</strong></p>

<ul dir="ltr" style="">
<li><code>#1051 Unbekannte Tabelle</code> – kommt von <code>DROP TABLE IF EXISTS</code>. Bei einer
frischen DB gibt es die Tabellen noch nicht.</li>
<li><code>#1046 Keine Datenbank ausgewählt</code> – löst sich durch das <code>USE fitfuerinfo</code>
direkt danach auf.</li>
</ul>

<p dir="ltr" style=""><strong>Kontrolle:</strong> Links auf <code>fitfuerinfo</code> klicken. Es müssen <strong>neun Tabellen</strong>
da sein: <code>benutzer</code>, <code>buchung</code>, <code>kurs</code>, <code>kurs_eigentuemer</code>, <code>kurs_software</code>,
<code>raum</code>, <code>raum_bearbeiter</code>, <code>raum_software</code>, <code>software</code>.
<code>benutzer</code> hat 4 Zeilen, <code>buchung</code> hat 7.</p>

<p dir="ltr" style=""><strong>Testkonten</strong> (Passwort für alle: <code>test1</code>):</p>

<div dir="ltr" style="">
Benutzer | Rolle | aktiv
-- | -- | --
admin | admin | ja
lena | mitarbeiter | ja
markus | mitarbeiter | ja
sabine | mitarbeiter | nein

</div><!--EndFragment-->
</body>
</html>