Dieses Wiki ist im Aufbau!
# Welcome to the HB-UNI-Sen-WEA-Hardware-Instructions Wiki!

![alt text](https://github.com/Schmelzerboy/HB-UNI-Sen-WEA-Hardware-Instructions/blob/master/Gesamt%20Projekt.JPG)

Diese Wiki soll erklären wie bei Hardware 3D Druckteile der HB-UNI-Sen-WEA Wetterstation zusammen gebaut wird. Da meine Station etwas anders aufgebaut ist soll dieses Wiki helfen die Station nach zu bauen.



An diesem Projekt haben viele Bastler / Entwickler mit gearbeitet hier ein paar Namen den ich danke möchte:

- Jérôme Pech https://github.com/jp112sdl/HB-UNI-Sen-WEA/wiki (SW Entwickler und Erfinder dieser HM Home Brew Station)
- Alexander https://github.com/jp112sdl/HB-UNI-Sen-WEA/wiki/Platine (Plainen Layout)
- Rob Ward https://www.thingiverse.com/thing:2849562 (Windrichtung / Regenmesser)
- Erik N https://www.thingiverse.com/thing:2821592 (Sensorstation)
- C. H. (hermi_le) https://www.thingiverse.com/thing:3173141 (Anemometer)

Hier meine gesammelten CAD Daten im STL Format

https://www.thingiverse.com/thing:3945121

Oder hier auf Github:

https://github.com/Schmelzerboy/HB-UNI-Sen-WEA-Hardware-Instructions

Falls es fragen zur Station (Mechanik/SW/Montage) gibt, bitte hier stellen:

https://homematic-forum.de/forum/viewtopic.php?p=538790#p538790 

## Materialiste Elektronik
- 1 mal Arduino Pro Mini 3.3V/8MHz https://de.aliexpress.com/item/32342672626.html
- 1 mal CC1101 (868MHz) Funkmodul https://de.aliexpress.com/item/32635393463.html
- 1 mal VEML6070 UV-Sensor https://de.aliexpress.com/item/32855660001.html
- 1 mal BME280 Temp-/Feuchte-/Luftdrucksensor  https://de.aliexpress.com/item/32862840576.html
- 1 mal MAX44009 Helligkeitssensor https://de.aliexpress.com/item/32831453998.html
- 1 mal AS3935 Blitzdetektor https://de.aliexpress.com/item/32878622995.html
- 1 mal Regendetektorplatine von Eugen Stall https://www.stall.biz/produkt/regenmelder-sensorplatine
- 1 mal NPN-Transistor, der mind. 250mA Dauerlast verträgt, z.B. MPSA13 https://de.aliexpress.com/item/32403207543.html
- 1 mal Keramikkondensator 1nF https://de.aliexpress.com/item/665935355.html
- 10 mal Reed-Kontakte https://de.aliexpress.com/item/32803902404.html
- 2 mal Keramikkondensator 100nF https://de.aliexpress.com/item/32429917283.html
- etliche Widerstände (Werte bitte dem Schaltplan entnehmen) 100; 10k;100k;2,2k;3,9k; 5,6k; 24k; 8,2k; 64,9k;120k; 16k Unter dem Suchbegiff "Widerstandssortiment" findet Ihr bei Ebay / Ali beste Treffer.
- 1 mal Mikro-Taster 6/6/5 mm (zum Aktivieren der Anlernfunktion) https://www.ebay.de/itm/20Stk-Neu-6-6-5mm-6-x-6-x-5mm-Momentary-Schalter-Tactile-Micro-Drucktaster/121506022594?hash=item1c4a52c4c2:g:bg0AAMXQEgpTFfd~
- 1 mal Platine https://github.com/jp112sdl/HB-UNI-Sen-WEA/wiki/Platine
- 4 (3) mal  Miniatur Kugellager 625 ZZ = 2Z 5x16x5 mm https://www.ebay.de/itm/10-Stk-IBU-Rillenkugellager-Miniatur-Kugellager-625-ZZ-2Z-5x16x5-mm/283350443856?ssPageName=STRK%3AMEBIDX%3AIT&_trksid=p2057872.m2749.l2649
- 3 mal  5*60 mm Zylinderstife VA https://www.ebay.de/itm/Zylinderstifte-2-10-mm-DIN-7-Edelstahl-V1A-Zylinderstift-Passtifte-Toleranz-m6/113005124646?hash=item1a4fa15c26:m:mA-0_rkIcGwsp1jGHB3ZPAg
- 10 mal NEODYM SCHEIBEN MAGNETE D3x2 mm NdFeB N52 MAGNETE FLACH 350 G POWER https://www.ebay.de/itm/180935986047
- 10 mal Kabeldurchführung 15mm Bohrloch https://www.ebay.de/itm/10-St-Kabeldurchf%C3%BChrung-f%C3%BCr-15mm-Bohrloch-Gummistopfen-T%C3%BClle/110455318645?ssPageName=STRK%3AMEBIDX%3AIT&_trksid=p2057872.m2749.l2649

## Stecker
- Stecker "Molex"https://www.reichelt.de/my/1627102 (leider habe ich keine 7 Polige Molex Stecker gefunden)

Alternativ bei Ali gefunden (noch nicht getestet):
- https://de.aliexpress.com/item/33032589428.html?mb=Y2QGeKl0yK3JB7e&srcSns=Copy%20to%20Clipboard&tid=white_backgroup_101&tt=sns_Copy&fbclid=IwAR1G5CyZgQvJbKtaSfkIe18sN0LtM_rao0Ge65DguKuInVnUIWajtK8WqwA&aff_platform=default&cpt=1571255775828&templateId=white_backgroup_101&platform=AE&sk=BtzemWmU&aff_trace_key=2bca817de78e44f19c3c06bd4ee4c6f3-1571255775828-07375-BtzemWmU&businessType=ProductDetail&terminal_id=0aa15a06a0f247559d17827ff183d7a0

Alternativ Dupont Stecker:
- https://www.reichelt.de/my/1627121

## Lager / Wellen / Stellringe
- 2 mal Gleitlager 5*8*5 
https://www.ebay.at/itm/Sinterbronze-Buchse-5-x-8-x-5mm-Gleitlager-fur-5mm-Welle-5-8x5-Zylinderlager/142319813112?hash=item2122ec01f8:g:CYkAAOSwOgdYpfWW
- 2 mal Stellringe 5 mm 
https://www.ebay.at/itm/Stellring-Stellringe-DIN705-Edelstahl-mit-Gewindestift-DIN914-von-4-bis-40-mm-VA/282866674280?hash=item41dc2aea68:m:m1aKgvY2-F00nnQiwdSNnrg
- 4 (3) mal  Miniatur Kugellager 625 ZZ = 2Z 5x16x5 mm https://www.ebay.de/itm/10-Stk-IBU-Rillenkugellager-Miniatur-Kugellager-625-ZZ-2Z-5x16x5-mm/283350443856?ssPageName=STRK%3AMEBIDX%3AIT&_trksid=p2057872.m2749.l2649
- 3 mal  5*60 mm Zylinderstife VA https://www.ebay.de/itm/Zylinderstifte-2-10-mm-DIN-7-Edelstahl-V1A-Zylinderstift-Passtifte-Toleranz-m6/113005124646?hash=item1a4fa15c26:m:mA-0_rkIcGwsp1jGHB3ZPAg

## Sontiges
- 1 mal Glasdeckel Einmachglas IKEA "Korken" 
https://www.ikea.com/de/de/p/korken-dose-mit-deckel-klarglas-70213545/
- 10 mal Kabeldurchführung 15mm Bohrloch https://www.ebay.de/itm/10-St-Kabeldurchf%C3%BChrung-f%C3%BCr-15mm-Bohrloch-Gummistopfen-T%C3%BClle/110455318645?ssPageName=STRK%3AMEBIDX%3AIT&_trksid=p2057872.m2749.l2649


## Muttern alles in VA:
- 30 mal M6 Muttern VA DIN 934 / ISO 4032
- 28 mal M3 Muttern VA DIN 934 / ISO 4032
- 8 mal M8 Muttern VA DIN 934 / ISO 4032

## Schrauben alles in VA
- 24 mal Zylinderschraube M3*25 mm VA
- 4 mal Zylinderschraube M3*40 mm VA
- 8 mal Zylinderschraube M6*25 mm VA
- 6 mal Zylinderschraube M6*30 mm VA
- 6 mal Zylinderschraube M6*35 mm VA
- 8 mal Sechskant- oder Zylinderschraube M6*30 mm VA (Anbindung für Regenmengenmodul / Sensorstation)

## Gewindestangen alles in VA
- 1 mal 1m Gewindestange M6 VA DIN 975 976 (Netto 80 mm)
- 1 mal 1m Gewindestangen  M8 V2A  DIN 975 976 (Netto 4x115 mm)

## Spanplattenschrauben alles in VA
- 4 mal 2,5*20 
- 8 mal 3*12 mm

Optional Unterlegscheiben alles in VA
- 28 mal M3 Unterlegscheiben VA
- 30 mal M6 Unterlegscheiben VA

## Rohre ALU oder VA 12 mm Alternativ 16 mm DM
- 1 mal 12/16*700 Rohr
- 2 mal 12/16*150 Rohr
- 2 mal 12/16*200 Rohr

## Hilfsmittel
- 1,5 KG Filament ABS / ASA / PETG Weiss
- 30 g TPU Filament
- Schleifpapier 180er / 400er / 600er 
- Heißkleber
- Silikon
- ABS / PETG Kleber (Uhu Plus oder ähnliches)














