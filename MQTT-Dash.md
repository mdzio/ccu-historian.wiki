# Trends in der Android App _MQTT-Dash_

![MQTT-Dash](media/mqtt-dash-icon.png)

_MQTT-Dash_ ist eine Android-App, um Datenpunkte von einem MQTT-Server zu visualisieren und auch zu verändern. Sie kann z.B. zusammen mit dem [CCU-Jack](https://github.com/mdzio/ccu-jack) eingesetzt werden. Zusätzlich kann sie Grafik-Dateien über HTTP abfragen und anzeigen. Dies kann genutzt werden, um auch Trend-Grafiken vom CCU-Historian im Dashboard anzuzeigen. Die Einrichtungsschritte sind im Folgenden beschrieben.

Beispiel:

![Beispiel](media/mqtt-dash.png)

Mit einem Tipp auf das Widget wird die Trend-Grafik vergrößert dargestellt:

![Vollbildschirm](media/mqtt-dash-full-screen.png)

## Grafik-Widget hinzufügen

Ein Widget vom Typ _Image_ hinzufügen:

![Widget hinzufügen](media/mqtt-dash-add-widget.png)

## Grafik-Widget konfigurieren

Die Parameter für die _Image URL_ sind im [CCU-Historian Handbuch](https://github.com/mdzio/ccu-historian/wiki#generierung-von-trend-diagrammen) beschrieben.

![Widget konfigurieren](media/mqtt-dash-options.png)


