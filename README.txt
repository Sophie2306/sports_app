TÄGLICH BEWEGLICH 5.0 – Trainingscoach

INSTALLATION
1. In der bisherigen App unter Daten sichern eine Sicherung kopieren und aufbewahren.
2. Diese ZIP-Datei entpacken und alle App-Dateien am bisherigen Webserver-Pfad ersetzen (index.html, sw.js, manifest.webmanifest, icons/).
3. App neu laden. Bei gleicher Webadresse bleiben die lokal gespeicherten Daten normalerweise erhalten. Für die Offline-Funktion muss die App über HTTPS oder localhost bereitgestellt werden. Nach einem Update die App einmal online öffnen.
4. Falls nötig, unter Daten sichern die alte Sicherung einfügen und zweimal Wiederherstellen auswählen.

NEU IN VERSION 5.0
- Sprachansagen auf Deutsch mit optionalem erstem Ausführungshinweis und Sprechtempo.
- Vorbereitungspausen von 0 bis 30 Sekunden, standardmäßig 10 Sekunden, auch bei Seitenwechseln im geführten Training.
- Trainingsdauer 5, 7, 10, 15, 20 oder 30 Minuten aktive Übungszeit; Vorbereitung zusätzlich.
- Interaktive Körperkarte vorne/hinten und Priorisierung der ausgewählten Region.
- Eigene Routinen aus dem bestehenden Pool von 45 Übungen: Reihenfolge, Dauer, Speichern, Bearbeiten und Starten.
- Vier Messverfahren (Knee-to-Wall, Schulterflexion, Einbeinstand, Kniebeugen-Haltezeit), manuelle Werte, Verlauf und Seitenvergleich durch Umschalten.
- Schematische orange Zielregionsmarkierungen in den 3D-Animationen, einzeln oder global abschaltbar.
- Monatskalender mit Trainingstagen, Krafteinträgen und geplanten Einheiten.
- Helles, dunkles oder systemabhängiges Design.
- JSON-Sicherung zum Download/Import, CSV-Verlaufsexport. Sicherungen aus älteren Versionen bleiben importierbar.

HINWEISE
Die App speichert Daten lokal im Browser. Sichere persönliche Daten regelmäßig; JSON und CSV enthalten deine persönlichen Einträge und sind nicht verschlüsselt. Die Sprachausgabe hängt von der verfügbaren Stimme des Browsers bzw. Betriebssystems ab. Die Markierungen sind schematische Zielregionen, keine anatomische Simulation oder klinische Bewertung. Messwerte sind manuell einzugeben. Die separat gestarteten Sprint-Timer behalten ihre bisherige Funktionsweise. Die App ersetzt keine fachliche Beratung.

TESTSTATUS
JavaScript-Syntax, Planerstellung über alle sechs Zeitstufen und zehn Körperregionen, Phasenlogik mit 0–30 Sekunden Vorbereitung, Routinevalidierung, Speicherung/Neuladen der neuen Daten sowie JSON-Struktur wurden mit Node.js und einer simulierten DOM-Umgebung geprüft. Ein vollständiger visueller Browser- und Smartphone-Test war wegen blockierter Browsernavigation in der Testumgebung nicht möglich.


MUSIK-UPDATE
Trainingsmusik startet beim Training automatisch (deaktivierbar). Drei lokal synthetisierte Instrumental-Loops: Flow (100 BPM), Groove (118 BPM), Power (132 BPM). Einstellungen und 20-Sekunden-Hörprobe unter Dein Trainingsmodus. Lautstärke separat regelbar; Sprachansagen und Signaltöne senken die Musik automatisch ab. Die Musik wird ohne externe Musikdateien und ohne Internet erzeugt. Web Audio erforderlich. Musikpräferenzen sind Bestandteil der normalen Datensicherung.

UPDATE OHNE CHECK-IN
Der tägliche Check-in samt Empfehlungen und Verlauf wurde entfernt. Alte Sicherungen bleiben importierbar; Check-in-Daten werden nicht mehr übernommen oder exportiert. Alle übrigen Daten bleiben beim Update am gleichen Webserver-Pfad erhalten, sofern der Browser-Speicher erhalten bleibt.


IPHONE-MUSIK-UPDATE
Die drei ursprünglichen Beats sind jetzt als MP3 direkt in index.html eingebettet. Die Wiedergabe wird synchron beim Tippen auf Trainingsstart oder Hörprobe ausgelöst; keine OfflineAudioContext-Berechnung auf dem Handy. Auf iPhone/iPad wird die Musiklautstärke über die Gerätetasten geregelt; Ansagen und Signaltöne schalten die Musik kurz stumm statt sie über einen Software-Lautstärkeregler abzusenken. Bei unterbrochener Wiedergabe kann über Musik starten erneut freigegeben werden. Nach dem Update index.html UND sw.js hochladen und die App einmal online öffnen. Der Service-Worker-Cache wurde versioniert. Die Trainingsdaten bleiben unangetastet.
Test des iPhone-Updates: JavaScript und Service Worker syntaktisch geprüft; native MP3-Wiedergabe aller drei Stile und Start, Pause, Fortsetzen, Musik an/aus, Abbruch in Chromium mit Desktop- und iPhone-Geräteprofil erfolgreich. Kein Test auf echtem iPhone/Safari; Offline-Cache-Installation in der Testumgebung nicht geprüft.
