# Tipps & Tricks

## Inhaltsverzeichnis

* [Allgemeine Tipps & Tricks](#allgemeine-tipps-&-tricks)
* [Skripte](skripte)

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

## Passwort des Web-UI löschen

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

## Weitere Tipps & Tricks

Weitere [Tipps & Tricks sind auf der Web-Seite zum CCU-Historian](https://ccu-historian.de/index.php?n=CCU-Historian.TippsAmpTricks) zu finden. Diese werden sukzessive hier eingepflegt.