## # Sensorstation

![alt text](https://github.com/Schmelzerboy/HB-UNI-Sen-WEA-Hardware-Instructions/blob/master/Sensorstation.JPG)

Die Sensorstation ist das "Herz" der Wetterstation hier ist die Platine mir dem Arduino und dem Funkmodul verbaut so wie folgende Sensoren:
- VEML6070 UV-Sensor
- BME280 Temp-/Feuchte-/Luftdrucksensor
- MAX44009 Helligkeitssensor
- AS3935 Blitzdetektor
# Allgemein
Der ganze mechanische Aufbau "Sensorstation Raster" und "Sensorstation MittelteilX6" dienen nur dazu Tropfwasser von den Sensoren zu halten. Das Teil "Sensorstation Dach BME AS" soll zusätzlich Tropfwasser von den AS3935 Blitzdetektor und BME280 Temp-/Feuchte-/Luftdrucksensor fernhalten da diese Sensoren Flach auf dem Bauteil "Sensorstation BME AS" angebracht sind!
Wichtige diese Sensoren laufen auf dem IC2 Bus. Was der IC2 Bus überhaupt nicht verträgt sind lange Leitungen, deshalb müssen die Leitungen von der Platine so kurz wie möglich gehalten werden (max. 5-6 cm)