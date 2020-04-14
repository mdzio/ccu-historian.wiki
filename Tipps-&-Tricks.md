# Tipps & Tricks

## Inhaltsverzeichnis

* [Allgemeine Tipps & Tricks](#allgemeine-tipps-&-tricks)
  * [Automatische Aktualisierung des angezeigten Trends](#automatische-aktualisierung-des-angezeigten-trends)
  * [Passwort der Web-UI löschen](#passwort-der-web-ui-l%C3%B6schen)
  * [Gemeinsame Skalen für Datenpunkte](#gemeinsame-skalen-für-datenpunkte)
  * [Wiederherstellung einer defekten Datenbank](#wiederherstellung-einer-defekten-datenbank)
  * [Import von CUxD-Devlog-Dateien](#import-von-cuxd-devlog-dateien)
* [Trend-Grafiken in der Android App MQTT-Dash](MQTT-Dash)
* [Skripte](skripte)

Weitere [Tipps & Tricks sind auf der Web-Seite zum CCU-Historian](https://ccu-historian.de/index.php?n=CCU-Historian.TippsAmpTricks) zu finden. Diese werden sukzessive hier eingepflegt.

# Allgemeine Tipps & Tricks

## Automatische Aktualisierung des angezeigten Trends

Wenn der angezeigte Trend automatisch aktualisiert werden soll (z.B. alle 5 Minuten), muss in der Datei webapp/historian/trend.gy folgender Abschnitt um die Zeile `meta 'http-equiv':'refresh', content:300` ergänzt werden:

Zu ändernder Abschnitt:

```
renderer.head={
	title 'CCU-historian: Trend'
}
```

Der geänderte Abschnitt sieht dann wie folgt aus:

```
renderer.head={
	title 'CCU-historian: Trend'
	meta 'http-equiv':'refresh', content:300
}
```

Die Zahl hinter `content` gibt dabei die Zeitspanne in Sekunden an. Die Änderung kann im laufenden Betrieb vorgenommen werden. Die Änderung muss nach jedem Update des CCU-Historians erneut durchgeführt werden.

## Passwort der Web-UI löschen

Der CCU-Historian darf nicht gestartet sein. Mit `cd` in das Verzeichnis des CCU-Historians wechseln, dort wo sich auch die Datei `tool` (Linux) bzw. `tool.cmd` (Windows) befindet. Falls die Datei `tool` unter Linux als nicht ausführbar markiert ist, muss dies noch mit `chmod 775 tool` abgeändert werden. Dann muss folgendes Kommando ausgeführt werden. Es muss unter dem selben Benutzer ausgeführt werden, unter dem auch der CCU-Historian läuft:

Windows:
```
tool -e "java.util.prefs.Preferences.userRoot().node('mdz/ccuhistorian/webpages').put('password_admin', '')"
```

Linux:
```
./tool -e "java.util.prefs.Preferences.userRoot().node('mdz/ccuhistorian/webpages').put('password_admin', '')"
```

## Gemeinsame Skalen für Datenpunkte

Die Trend-Anzeige benutzt eine gemeinsame Skala für mehrere Datenpunkte genau dann, wenn Datenpunkt-Minimum, -Maximum und -Einheit gleich sind. Die Informationen werden in der Detail-Ansicht zum Datenpunkt angezeigt. Sie werden aus der CCU ausgelesen.

Die Informationen können aber nachträglich für Geräte-Datenpunkte angepasst werden:
1. Backup der Datenbank erstellen: Den CCU-Historian stoppen, `data` Verzeichnis sichern, den CCU-Historian wieder starten.
2. Historian-ID des Datenpunktes ermitteln. Sie wird auch in der Detail-Ansicht angezeigt.
3. Die Web-Bedienschnittstelle der Datenbank öffnen ([s.a. Handbuch](https://github.com/mdzio/ccu-historian/wiki#web-bedienschnittstelle)).
4. Folgenden SQL-Ausdruck ausführen: `UPDATE DATA_POINTS SET MAXIMUM=Zahl1, MINIMUM=Zahl2, UNIT='Einheit' WHERE DP_ID=Historian-ID` \
   (*Zahl1* und *Zahl2* durch das gewünschte Minimum und Maximum ersetzen. Die *Einheit* muss mit einfachen Hochkommas ' umschlossen werden.)


Bei Systemvariablen können diese Informationen über die CCU Web-GUI unter *Einstellungen* → *Systemvariablen* geändert werden.

## Wiederherstellung einer defekten Datenbank

Durch einen Hardware-Defekt oder ungeordnetem Beenden des CCU-Historian-Prozesses kann die Datenbank beschädigt werden. Beim Start erscheint beispielsweise folgende Fehlermeldung auf der Konsole und/oder in der Log-Datei: "Datei fehlerhaft beim Lesen des Datensatzes. Mögliche Lösung: Recovery Werkzeug verwenden."

Da nicht immer jede beschädigte Datenbank vollständig repariert werden kann, ist es sinnvoll regelmäßig Sicherheitskopien der Datenbank zu erstellen. Der CCU-Historian kann auch Backups automatisch erstellen ([s.a. Handbuch](https://github.com/mdzio/ccu-historian/wiki#automatisierte-erstellung-von-backups-der-datenbank)).

Die Datenbankdatei kann zwischen den unterstützten Plattformen beliebig kopiert werden, sodass die Wiederherstellung auch auf einem Desktop-Rechner durchgeführt werden kann. Es wird lediglich eine Java-Installation (mindestens Version 8) und die plattformunabhängige Distribution vom CCU-Historian (Datei `ccu-historian-*-bin.zip`) benötigt.

Ich habe eine Sitzung (unter Windows) aufgezeichnet, wie das Recovery-Werkzeug verwendet wird. Der CCU-Historian wurde für das Beispiel im Verzeichnis `d:\ccu-historian-test` entpackt. Unter Umständen muss der Dateiname `lib\h2-1.4.200.jar` bei neueren Versionen des CCU-Historians angepasst werden.

```
d:\ccu-historian-test>dir
 Verzeichnis von d:\ccu-historian-test

06.03.2018  20:32    <DIR>          .
06.03.2018  20:32    <DIR>          ..
06.03.2018  20:32             3.272 ccu-historian.config
16.01.2018  19:59            24.576 ccu-historian.exe
31.01.2018  20:32           477.717 ccu-historian.jar
31.01.2018  20:31         2.284.412 CCU-Historian_Kurzanleitung.pdf
06.03.2018  21:13    <DIR>          data
06.03.2018  20:32    <DIR>          lib
29.09.2017  22:09            33.093 LICENSE.txt
06.03.2018  20:32    <DIR>          third-party-licenses
31.01.2018  20:32                 5 VERSION.txt
06.03.2018  20:32    <DIR>          webapp
               6 Datei(en),      2.823.075 Bytes
               6 Verzeichnis(se), 61.309.284.352 Bytes frei

d:\ccu-historian-test>dir data
 Verzeichnis von d:\ccu-historian-test\data

06.03.2018  21:13    <DIR>          .
06.03.2018  21:13    <DIR>          ..
19.02.2018  21:01         3.497.984 history.mv.db
               1 Datei(en),      3.497.984 Bytes
               2 Verzeichnis(se), 61.309.284.352 Bytes frei

d:\ccu-historian-test>java -cp lib\h2-1.4.200.jar org.h2.tools.Recover -dir data -db history

d:\ccu-historian-test>dir data
 Verzeichnis von d:\ccu-historian-test\data

06.03.2018  21:14    <DIR>          .
06.03.2018  21:14    <DIR>          ..
06.03.2018  21:14         1.395.790 history.h2.sql
19.02.2018  21:01         3.497.984 history.mv.db
06.03.2018  21:14         3.697.729 history.mv.txt
               3 Datei(en),      8.591.503 Bytes
               2 Verzeichnis(se), 61.304.188.928 Bytes frei

d:\ccu-historian-test>move data\history.mv.db data\history.mv.db.backup
        1 Datei(en) verschoben.

d:\ccu-historian-test>ccu-historian -runscript data\history.h2.sql
2018-03-06 21:15:20|INFO   |CCU-Historian V2.3.1
2018-03-06 21:15:20|INFO   |(C)MDZ (info@ccu-historian.de)
2018-03-06 21:15:20|INFO   |Starting base services
2018-03-06 21:15:21|INFO   |Running script data\history.h2.sql on database
2018-03-06 21:15:23|INFO   |Script run completed
2018-03-06 21:15:23|INFO   |Stopping base services

d:\ccu-historian-test>dir data
 Verzeichnis von d:\ccu-historian-test\data

06.03.2018  21:15    <DIR>          .
06.03.2018  21:15    <DIR>          ..
06.03.2018  21:14         1.395.790 history.h2.sql
06.03.2018  21:15         1.609.728 history.mv.db
19.02.2018  21:01         3.497.984 history.mv.db.backup
06.03.2018  21:14         3.697.729 history.mv.txt
               4 Datei(en),     10.201.231 Bytes
               2 Verzeichnis(se), 61.302.579.200 Bytes frei

d:\ccu-historian-test>ccu-historian
2018-03-06 21:15:54|INFO   |CCU-Historian V2.3.1
2018-03-06 21:15:54|INFO   |(C)MDZ (info@ccu-historian.de)
2018-03-06 21:15:54|INFO   |Starting base services
2018-03-06 21:15:54|INFO   |Connecting to database
2018-03-06 21:15:55|INFO   |Starting database web server
2018-03-06 21:15:55|INFO   |Auto detected local address (please check): 192.168.0.30
2018-03-06 21:15:55|INFO   |Configured following interfaces:
2018-03-06 21:15:55|INFO   |Starting interfaces
2018-03-06 21:15:55|INFO   |Starting BIN-RPC server on port 2099
2018-03-06 21:15:55|INFO   |Starting XML-RPC server on port 2098
2018-03-06 21:15:55|INFO   |Starting historian
2018-03-06 21:15:55|INFO   |Starting web server
2018-03-06 21:15:55|INFO   |Web server port: 80
...
```

## Import von CUxD-Devlog-Dateien

PeterAC aus dem Homematic-Forum hat das [CSV-Import-Skript für CUxD-Devlog-Dateien](https://homematic-forum.de/forum/viewtopic.php?p=575266#p575266) angepasst.
