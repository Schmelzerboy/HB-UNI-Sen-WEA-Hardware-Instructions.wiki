# Sensorstation

![alt text](https://github.com/Schmelzerboy/HB-UNI-Sen-WEA-Hardware-Instructions/blob/master/Sensorstation.JPG)

Die Sensorstation ist das "Herz" der Wetterstation hier ist die Platine mir dem Arduino und dem Funkmodul verbaut so wie folgende Sensoren:
- VEML6070 UV-Sensor
- BME280 Temp-/Feuchte-/Luftdrucksensor
- MAX44009 Helligkeitssensor
- AS3935 Blitzdetektor
## Allgemein Hinweis
Da der Arduino mit 3,3 Volt betrieben wird ist vom Prinzip eine Batterielösung möglich. Allerdings ist Regenmodul von Stall.biz beheizt! Hier macht ein Batteriebetrieb keinen Sinn! Deshalb sollte die Station mit einem Netzteil betrieben werden. Bei Amazon / Ebay gibt ein Steckernetzteil 3V DC 600mA IP44 (für Außen geeignet). Da ich das Teil nicht kenne werde ich an dieser Stelle auch keines Empfehlen! Ich bitte das zu entschuldigen aber an 220V Installation drüfen nur Elektrofachkräfte arbeiten!
## Kaufteile
- Sechkantmuttern 8mal M8 V2A (Rostfrei)
- Gewindestangen 1mal 1m M8 V2A (Rostfrei)
- Glasdeckel Einmachglas https://www.amazon.de/Einmachglas-mit-B%C3%BCgelverschluss-Original-Bormioli/dp/B00DHF99HA/ref=pd_sbs_201_2/259-1054637-0749237?_encoding=UTF8&pd_rd_i=B00DHF99HA&pd_rd_r=30aee110-9717-4645-a934-65e2c5545d0e&pd_rd_w=Lv5tk&pd_rd_wg=4i16k&pf_rd_p=74d946ea-18de-4443-bed6-d8837f922070&pf_rd_r=NQF7FS3SX98FN7Z0XPTH&refRID=NQF7FS3SX98FN7Z0XPTH&th=1
## Mechanischer 
Der ganze mechanische Aufbau "Sensorstation Raster" und "Sensorstation MittelteilX6" dienen nur dazu Tropfwasser von den Sensoren zu halten. Das Teil "Sensorstation Dach BME AS" soll zusätzlich Tropfwasser von den AS3935 Blitzdetektor und BME280 Temp-/Feuchte-/Luftdrucksensor fernhalten da diese Sensoren Flach auf dem Bauteil "Sensorstation BME AS" angebracht sind!
Wichtige diese Sensoren laufen auf dem IC2 Bus. Was der IC2 Bus überhaupt nicht verträgt sind lange Leitungen, deshalb müssen die Leitungen von der Platine so kurz wie möglich gehalten werden (max. 5-6 cm)