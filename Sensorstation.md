# Sensorstation

![alt text](https://github.com/Schmelzerboy/HB-UNI-Sen-WEA-Hardware-Instructions/blob/master/Sensorstation.jpg)


![alt text](https://github.com/Schmelzerboy/HB-UNI-Sen-WEA-Hardware-Instructions/blob/master/Platinendose.jpg)


Die Sensorstation ist das "Herz" der Wetterstation hier ist die Platine mir dem Arduino und dem Funkmodul verbaut so wie folgende Sensoren:
- VEML6070 UV-Sensor
- BME280 Temp-/Feuchte-/Luftdrucksensor
- MAX44009 Helligkeitssensor
- AS3935 Blitzdetektor
## Wichtiger Hinweis
1. Diese Sensoren laufen auf dem IC2 Bus. Was der IC2 Bus überhaupt nicht verträgt sind lange Leitungen, deshalb müssen die Leitungen von der Platine so kurz wie möglich gehalten werden (max. 5-6 cm)
2. Da der Arduino mit 3,3 Volt betrieben wird ist vom Prinzip eine Batterielösung möglich. Allerdings ist das Regenmodul von Stall.biz beheizt! Hier macht ein Batteriebetrieb keinen Sinn mehr! Deshalb sollte die Station mit einem Netzteil betrieben werden. Bei Amazon / Ebay gibt ein Steckernetzteil 3V DC 600mA IP44 (für Außen geeignet). Da ich das Teil nicht kenne werde ich an dieser Stelle auch keines Empfehlen! Ich bitte das zu entschuldigen aber an 230V Installation dürfen nur Elektrofachkräfte arbeiten! 
