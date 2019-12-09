

![alt text](https://github.com/Schmelzerboy/HB-UNI-Sen-WEA-Hardware-Instructions/blob/master/Sensorstation_1.jpg)

## Platinendose 

![alt text](https://github.com/Schmelzerboy/HB-UNI-Sen-WEA-Hardware-Instructions/blob/master/Platinendose.jpg)
M3 Schrauben am besten einkleben damit sie nicht heraus fallen:


![alt text](https://github.com/Schmelzerboy/HB-UNI-Sen-WEA-Hardware-Instructions/blob/master/Platinendose%20Dupont.jpg)
Werden die Dupont Stecker verwendet kann man den zusätzlichen Adapter 39_1_Sensorstation Dupont Adapter aufgesetzt werden


Die Sensorstation ist das "Herz" der Wetterstation hier ist die Platine mir dem Arduino und dem Funkmodul verbaut (Platinendose) so wie folgende Sensoren:
- VEML6070 UV-Sensor
- BME280 Temp-/Feuchte-/Luftdrucksensor
- MAX44009 Helligkeitssensor
- AS3935 Blitzdetektor

## Schraubenliste für die Sensorstation:
- 4 mal M8 *120 mm Gewindestangen
- 8 mal M8 Muttern
- 1 mal M6 *80 mm Gewindestange
- 10 mal M6 Muttern
- 4 mal M3 *40 mm Zylinderschrauben 
- 4 mal M3 Muttern

## 3D Teile
- 31_Sensorsation Dichtung TPU.stl
- 32_Sensorsation Platinengrund.stl
- 33_Sensorsation TOP.stl
- 34_Sensorstation BME AS.stl
- 35_Sensorstation Dach BME AS.stl
- 36_Sensorstation Mittelteil x6.stl      
- 37_Sensorstation Raster.stl
- 38_Senssorstation Bottom.stl
- 39_Sensorstation Platinendeckel.stl

## Sonstiges
- 2 *Kabeldurchführung 15mm

## Wichtiger Hinweis
1. Diese Sensoren laufen auf dem IC2 Bus. Was der IC2 Bus überhaupt nicht verträgt sind lange Leitungen, deshalb müssen die Leitungen von der Platine so kurz wie möglich gehalten werden (max. 5-6 cm)
2. Da der Arduino mit 3,3 Volt betrieben wird ist vom Prinzip eine Batterielösung möglich. Allerdings ist das Regenmodul von Stall.biz beheizt! Hier macht ein Batteriebetrieb keinen Sinn mehr! Deshalb sollte die Station mit einem Netzteil betrieben werden. Bei Amazon / Ebay gibt ein Steckernetzteil 3V DC 600mA IP44 (für Außen geeignet). Da ich das Teil nicht kenne werde ich an dieser Stelle auch keines Empfehlen! Ich bitte das zu entschuldigen aber an 230V Installation dürfen nur Elektrofachkräfte arbeiten! Vom Prinzip her wäre es auch möglich die Heizung vom Regenmodul nicht an zu schliessen, die Funktion wäre die gleiche aber bei Schneefall funktioniert dieser Sensor dann nicht mehr.

## Montage Glasdeckel
Glasdeckel und TPU Dichtung muss absolut fest sitzen. Als Dichtung kann man alternativ Silikon verwenden, allerdings ist ist dann eine Demontage der Deckels schwierig. 
![alt text](https://github.com/Schmelzerboy/HB-UNI-Sen-WEA-Hardware-Instructions/blob/master/Glasdeckel.jpg)

Falls für die Dichtung kein Silikon verwendet wurde sollte der Decke von Innen mit Heißkleber gesichert werden. 
![alt text](https://github.com/Schmelzerboy/HB-UNI-Sen-WEA-Hardware-Instructions/blob/master/Glasdeckel%20sichern.jpg)


## Montage M8 Gewindestangen
M8 Mutter in das Teil "Sensorstation Top.STL" einpressen. Die M8 Muttern sollten fest sitzen! Die M8 Muttern kann man zusätzlich einkleben. Gewindestangen bis zu Anschlag eindrehen. Gewindestange ist mit Schraubensicherung (Schraubenkleber oder Siegellack) zu sichern.

![alt text](https://github.com/Schmelzerboy/HB-UNI-Sen-WEA-Hardware-Instructions/blob/master/Sensorstation%20Montage%20Deckel.jpg)

## Montage M6 Schrauben Sensorstation_Bottom.stl
M6 Schrauben im Teil "Sensorstation Bottom.stl" sollten gegen herausfallen mit Heißkleber gesichert werden. Die die Sensorstation später zusammen gebaut kommt man an diese Schrauben schlecht hin.  
![alt text](https://github.com/Schmelzerboy/HB-UNI-Sen-WEA-Hardware-Instructions/blob/master/Schrauben%20montage.jpg)

## Aufbau Platinendose
M6 Muttern nicht zu fest anziehen.
![alt text](https://github.com/Schmelzerboy/HB-UNI-Sen-WEA-Hardware-Instructions/blob/master/Platinendose%20Aufbau.jpg)

- zwischen den Bauteilen Sensorstation_BME_AS und Sensorstation_Dach_BME_AS sollte ein 0,5 mm Abstand sein, siehe blauer Pfeil.  
- in dem Teil Sensorstation_Platinengrund müssen die Kabelduchführungen 15 mm eingebaut werden siehe roter Pfeil
![alt text](https://github.com/Schmelzerboy/HB-UNI-Sen-WEA-Hardware-Instructions/blob/master/Dach.jpg)

## Zusammenbau Sensorstation
Teile Sensorstation Mittelteil (6 Stück) werden aufeinander gestapelt in das Sensorstation Top gelegt, danach wird das Teil Sensorstation Raster eingelegt. M8 Schrauben sind mit schraubenkleber zu sichern, Schrauben nicht auf "block" schrauben da die M8 Muttern sonst die Plastikteile zerstören. 

![alt text](https://github.com/Schmelzerboy/HB-UNI-Sen-WEA-Hardware-Instructions/blob/master/zusammwnbau%20sensorstation.jpg)

Distanzstück "44_Optional_Distanzstück.stl" auf die M8 Gewindestangen schrauben. Werden die Distanzstücke verwendet muss Gewindestange 150 mm (ohne 120 mm) lang sein .
![alt text](https://github.com/Schmelzerboy/HB-UNI-Sen-WEA-Hardware-Instructions/blob/master/optional.JPG)

Das Distanzstück soll die Montage bzw. Demontage erleichtern
![alt text](https://github.com/Schmelzerboy/HB-UNI-Sen-WEA-Hardware-Instructions/blob/master/sensorstation%20moniert%20distanz.JPG)