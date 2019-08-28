# Sensorstation

![alt text](https://github.com/Schmelzerboy/HB-UNI-Sen-WEA-Hardware-Instructions/blob/master/Sensorstation.JPG)

Die Sensorstation ist das "Herz" der Wetterstation hier ist die Platine mir dem Arduino und dem Funkmodul verbaut so wie folgende Sensoren:
- VEML6070 UV-Sensor
- BME280 Temp-/Feuchte-/Luftdrucksensor
- MAX44009 Helligkeitssensor
- AS3935 Blitzdetektor
## Wichtiger Hinweis
Da der Arduino mit 3,3 Volt betrieben wird ist vom Prinzip eine Batterielösung möglich. Allerdings ist das Regenmodul von Stall.biz beheizt! Hier macht ein Batteriebetrieb keinen Sinn! Deshalb sollte die Station mit einem Netzteil betrieben werden. Bei Amazon / Ebay gibt ein Steckernetzteil 3V DC 600mA IP44 (für Außen geeignet). Da ich das Teil nicht kenne werde ich an dieser Stelle auch keines Empfehlen! Ich bitte das zu entschuldigen aber an 220V Installation drüfen nur Elektrofachkräfte arbeiten! 
## Kaufteile
- Sechkantmuttern 8mal M8 V2A DIN 934 / ISO 4032 (Rostfrei)
- Gewindestangen 1m M8 V2A  DIN 975 976 (Rostfrei)
- Glasdeckel Einmachglas IKEA "Korken" https://www.ikea.com/de/de/p/korken-dose-mit-deckel-klarglas-70213545/
## Mechanischer Achtung: Ich weis nicht ob das Teil wirklich passt! Also behaltet die Rechnung wenn Ihr das Glas kauft!
Der ganze mechanische Aufbau "Sensorstation Raster" und "Sensorstation MittelteilX6" dienen nur dazu Tropfwasser von den Sensoren zu halten. Das Teil "Sensorstation Dach BME AS" soll zusätzlich Tropfwasser von den AS3935 Blitzdetektor und BME280 Temp-/Feuchte-/Luftdrucksensor fernhalten da diese Sensoren Flach auf dem Bauteil "Sensorstation BME AS" angebracht sind!
Wichtige diese Sensoren laufen auf dem IC2 Bus. Was der IC2 Bus überhaupt nicht verträgt sind lange Leitungen, deshalb müssen die Leitungen von der Platine so kurz wie möglich gehalten werden (max. 5-6 cm)