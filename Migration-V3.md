# Migration der Datenbank von V2.9 nach V3

 Bestehende Datenbanken von V2.9 können **nicht** unverändert mit der V3 weiterverwendet werden. Die Datenbank muss deshalb migriert werden.

 Die Migration der Datenbank kann auf zwei Arten erfolgen. In jedem Fall muss der erste Schritt mit der **noch installierten Version 2.9.0** des CCU-Historians erfolgen.

## Export/Import

Hier kann die Migration der Datenbank einfach über die Web-Oberfläche des CCU-Historians erfolgen. 

**Hinweis: Allerdings ändern sich beim Import die Datenpunkt-IDs. Sofern Abfrage-URLs für Trend-Grafiken (oder für H2-HighChart) verwendet werden, müssen diese angepasst werden. Es werden auch nicht alle H2-HighChart-Einstellungen übernommen.**

1. Über die Web-Oberfläche _Werkzeuge_ → _Datenbankexport/-import_  die aktuelle Datenbank exportieren.
2. Danach die neue Version installieren.
3. Die vorhandene Datenbankdatei `history.mv.db` auf dem USB-Stick löschen (siehe unten). 
4. Über die Web-Oberfläche _Werkzeuge_ → _Datenbankexport/-import_  die Datenbank wieder importieren.

## Backup/Restore

Über die Kommandozeile kann die Datenbank per Backup/Restore migriert werden.

1. Mit dem Kommandozeilenparameter `-createscript` ([s.a. Handbuch](https://github.com/mdzio/ccu-historian/wiki#startparameter)) muss ein Backup der vorhandenen Datenbank erstellt werden.
2. Danach die neue Version installieren.
3. Die vorhandene Datenbankdatei `history.mv.db` auf dem USB-Stick löschen (siehe unten).
4. Die neue Version mit dem Kommandozeilenparameter `-runscript` starten, um das Backup zurückzuspielen. 
5. Nach Abschluss kann der CCU-Historian regulär gestartet werden.

Im [HomeMatic-Forum hat Benutzer Baxxy eine Anleitung](https://homematic-forum.de/forum/viewtopic.php?f=38&t=74028&p=717406#p717290) geschrieben, wie dies bei einem als Add-On auf einer CCU3/RasberryMatic installiertem CCU-Historian bewerkstelligt werden kann.

Bei den [Tipps & Tricks](https://github.com/mdzio/ccu-historian/wiki/CCU3-AddOn) sind weitere Hinweise zu finden, wie dies bei einer Installation als Add-On auf einer CCU3/RM erfolgen kann.

## Tipps

### Löschen der Datenbank auf dem USB-Stick

1. CCU herunterfahren und ausschalten.
2. USB-Stick von der CCU abziehen und an einem anderen Rechner anschließen.
3. Datenbank-Datei `ccu-historian/history.mv.db` umbenennen oder sichern und löschen.
4. USB-Stick wieder in die CCU einstecken und die CCU starten.

### Konvertierung der Datenbank auf einem anderen Rechner

Die Konvertierung der Datenbank kann auch auf einem anderen Rechner z.B. unter Windows erfolgen. Die Datei `history.mv.db` kann zwischen den Systemen kopiert werden. Dafür müssen beide CCU-Historian-Versionen auf dem Rechner in getrennten Verzeichnissen entpackt werden (`ccu-historian-2.9.0-bin.zip` und `ccu-historian-3.0.1-bin.zip`). In den Konfigurationsdateien (`ccu-historian.config`) sind alle `devices`-Optionen zu löschen, da keine Verbindung zu einer CCU benötigt wird. Danach kann nach einer der oben genannten Methoden vorgegangen werden.




