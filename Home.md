Dieses Wiki ist im Aufbau!
# Welcome to the HB-UNI-Sen-WEA-Hardware-Instructions Wiki!

![alt text](https://github.com/Schmelzerboy/HB-UNI-Sen-WEA-Hardware-Instructions/blob/master/Gesamt%20Projekt.JPG)

Diese Wiki soll erklären wie bei Hardware 3D Druckteile der HB-UNI-Sen-WEA Wetterstation zusammen gebaut wird. Da meine Station etwas anders aufgebaut ist soll dieses Wiki helfen die Station nach zu bauen.

An diesem Projekt haben viele Bastler / Entwickler mit gearbeitet hier ein paar Namen den ich danke möchte:

- Jérôme Pecht https://github.com/jp112sdl/HB-UNI-Sen-WEA/wiki (SW Entwickler und Erfinder dieser HM Home Brew Station)
- Alexander https://github.com/jp112sdl/HB-UNI-Sen-WEA/wiki/PlatineReinert (Plainen Layout)
- Rob Ward https://www.thingiverse.com/thing:2849562 (Windrichtung / Regenmesser)
- Erik N https://www.thingiverse.com/thing:2821592 (Sensorstation)
- C. H. (hermi_le) https://www.thingiverse.com/thing:3173141 (Anemometer)

Hier meine gesammelten CAD Daten im STL- und STEP Format

https://www.thingiverse.com/thing:3766177


Materialiste:
- 1 mal Arduino Pro Mini 3.3V/8MHz https://de.aliexpress.com/item/32342672626.html
- 1 mal CC1101 (868MHz) Funkmodul https://de.aliexpress.com/item/32635393463.html
- 1 mal VEML6070 UV-Sensor https://de.aliexpress.com/item/32855660001.html
- 1 mal BME280 Temp-/Feuchte-/Luftdrucksensor https://de.aliexpress.com/item/32862840576.html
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
- 4 mal  Miniatur Kugellager 625 ZZ = 2Z 5x16x5 mm https://www.ebay.de/itm/10-Stk-IBU-Rillenkugellager-Miniatur-Kugellager-625-ZZ-2Z-5x16x5-mm/283350443856?ssPageName=STRK%3AMEBIDX%3AIT&_trksid=p2057872.m2749.l2649
- 2 mal  5*60 mm Zylinderstife VA https://www.ebay.de/itm/Zylinderstifte-2-10-mm-DIN-7-Edelstahl-V1A-Zylinderstift-Passtifte-Toleranz-m6/113005124646?hash=item1a4fa15c26:m:mA-0_rkIcGwsp1jGHB3ZPAg
- 10 mal NEODYM SCHEIBEN MAGNETE D3x2 mm NdFeB N52 MAGNETE FLACH 350 G POWER https://www.ebay.de/itm/180935986047
- 10 mal Kabeldurchführung 15mm Bohrloch https://www.ebay.de/itm/10-St-Kabeldurchf%C3%BChrung-f%C3%BCr-15mm-Bohrloch-Gummistopfen-T%C3%BClle/110455318645?ssPageName=STRK%3AMEBIDX%3AIT&_trksid=p2057872.m2749.l2649
- 1 mal Glasdeckel Einmachglas IKEA "Korken" https://www.ikea.com/de/de/p/korken-dose-mit-deckel-klarglas-70213545/
Schrauben:
- 20 mal M6 Muttern VA DIN 934 / ISO 4032
- 12 mal M3 Muttern VA DIN 934 / ISO 4032
- 8 mal M8 Muttern VA DIN 934 / ISO 4032
- 1 mal M4 Muttern VA DIN 934 / ISO 4032
- 2 mal Sechskan- oder Zylinderschraube M6*30 mm VA
- 2 mal Sechskan- oder Zylinderschraube M6*40 mm VA
- 4 mal Sechskan- oder Zylinderschraube M6*35 mm VA
- 4 mal Sechskan- oder Zylinderschraube M6*25 mm VA
- 8 mal Sechskan- oder Zylinderschraube M3*25 mm VA
- 4 mal Sechskan- oder Zylinderschraube M3*25 mm VA
- 1 mal Sechskan- oder Zylinderschraube M4*45 mm VA
- 1 mal 1m Gewindestange M6 VA DIN 975 976 
- 1 mal 1m Gewindestangen  M8 V2A  DIN 975 976 (Rostfrei)
- 2 mal ELB/8 Einlegebuchsen Herstellernummer: 87701060 https://www.shop-sis.de/87701060-murrplastik-elb-8-einlegebuchse.html
- Silikon
- ABS / PETG Kleber (Uhu Plus oder ähnliches)
- 1,5m 12mm oder 16mm Rohr VA oder ALU, ALU Rohr bekommt man im Baumarkt. VA Rohr eher beim Stahlhändler 

Optional Stecker "Molex"
- https://www.reichelt.de/my/1627102 (leider habe ich keine 7 Polige Molex Stecker gefunden)

Alternativ Dupont Stecker:
- https://www.amazon.de/Female-Female-Male-Female-Male-Male-Steckbr%C3%BCcken-Drahtbr%C3%BCcken-bunt/dp/B01EV70C78/ref=sr_1_2_sspa?__mk_de_DE=%C3%85M%C3%85%C5%BD%C3%95%C3%91&keywords=dupont+stecker+set+male&qid=1570089865&sr=8-2-spons&psc=1&spLa=ZW5jcnlwdGVkUXVhbGlmaWVyPUEzT01NRVNQVERPRTROJmVuY3J5cHRlZElkPUEwNzY0NjU1M1VPUVdHT0tCQUVISiZlbmNyeXB0ZWRBZElkPUEwOTUyNDE3TkIzTVdSMzk0VkFEJndpZGdldE5hbWU9c3BfYXRmJmFjdGlvbj1jbGlja1JlZGlyZWN0JmRvTm90TG9nQ2xpY2s9dHJ1ZQ==









