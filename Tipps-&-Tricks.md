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

