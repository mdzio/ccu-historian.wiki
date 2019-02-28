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
