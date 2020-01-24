# Allgemein
Das _**KORROSTOP4.0**_ ist ein zuverlässiges, **präzises Messgerät**, das sich durch **neueste Technologie** auszeichnet. Es ist an **alle EDM Maschinen Hersteller** anpassbar und bietet mit seinen **vielen Kommunikationskanälen** volle **Integrierbarkeit** in Ihre bestehende Firmen IT. Dabei unterstützen wir nur **hoch sichere Standards**.

Für **konstante Produktqualität**, **Prozessoptimierung** und mehr **Sicherheit** ist eine laufende Analyse der Wasserqualität unumgänglich.

# Verzeichnis
* [Besondere Merkmale](#besondere-merkmale) Auflistung
* [Technische Features](#technische-features)
    * [Hardware](#hardware) Auflistung
    * [Software](#software) Auflistung
* [Physikalische Eigenschaften](#physikalische-eigenschaften) Spezifikation der physikalischen Werte von _**Korrostop4.0**_
* [Elektrische Eigenschaften](#elektrische-eigenschaften) Spezifikation der elektrischen Werte von _**Korrostop4.0**_
* [Anbindung Eigenschaften](#anbindung-eigenschaften) Spezifikation WLAN, LAN, USB
* [Messgenauigkeit und Messbereich](#messgenauigkeit-und-messbereich) Spezifikation vom Messbereich und der maximalen Abweichung
* [Anwendungen](#anwendungen) tabellarische Anwendungsfälle bzgl. Datenanbindung

> Als ideale Ergänzung zu der [_**E.KO IONISER**_ Serie](https://www.easymetal.com/produkte/eko-ioniser/) von [_**easymetal**_](https://www.easymetal.com/) empfohlen.

## Besondere Merkmale

* Kompatibel mit **allen EDM Maschinen**
* **Alle** zum Anschluss benötigten **Komponenten** sind im _**Korrostop4.0** Measuring Kit_ bzw. im _**Connect4** Connection Kit_ **enthalten**
* **Plug & Play** durch **EASY-Schnellkupplungen**
* Schneller und einfacher **Tausch des E.KO IONISER auch während des Betriebes möglich**
* **Hohe Flexibilität** und **einfache Handhabung**
* Nur **als einfaches Messgerät** zu verwenden oder als **Industrie 4.0** fähiges Gerät zur **Automatisierung** Ihrer Produktion
* Visualisierung der **Wasserqualität**, **Temperatur** und **Durchfluss**, sowie **Wasserqualität** des _**E.KO IONISER**_
* **Standalone Betrieb** oder Betrieb im **Lokalen Netzwerk** bzw. im **Internet** möglich
* **Cloud Anbindung** ist in Vorbereitung
* **Modernste Kommunikationskanäle** für Ihre **Prozessoptimierung**
* Anbindung an Ihre Automatisierung via **Netzwerk** und / oder direkt über Signalleitungen an eine **SPS**
* **Ansteuerung externer Geräte** möglich. Z.B. Warnleuchten usw. oder zur Prozessoptimierung
* Zustände und Störungen der Anlage werden **optimal überwacht** und tragen zu Ihrer **Prozessoptimierung** bei
* **Ansprechende Optik**
* Wählen Sie selbst zwischen **verschiedenen Darstellungen** der Daten
* Eine **Balkenanzeige** und ein **Ampelsystem** erleichtert die schnelle Übersicht
* Die Bedienung erfolgt bequem per resistiven **Touchscreen** oder **Drehgeber**

[Zum Verzeichnis](#verzeichnis)

# Technische Features

## Hardware
* Hohe Lebenserwartung da keine beweglichen Teile (wie z.B. Ventilator - ausgenommen Durchflusssensor)
* Resistiver **Touchscreen**
* **Drehgeber** (Dreh- und Drückbedienung)
* 1 **SD Karten Slot** (Datenlogging, Webseiten, Updates)
* Diverse **LED's**: Eine Betriebs LED, 2 LED's zur Statusanzeige und 2 LED's für die USB Datenübertragung und 2 LED's am Netzwerkstecker
* **WLAN** (selbst als **Accesspoint** und / oder **Wifi** über externen Accesspoint)
* **LAN** 10/100 Mbit (Ethernet, RJ45 Buchse)
* 2 x **SPS** Ausgang bis 70V/30mA mit zusätzlichen 5.3V/250mA Ausgang (unabgesichert)
* Externes **Steckernetzteil** (galvanisch getrennt)
* **USB - Seriell** Anschluss zur Datenabfrage (nicht für USB Sticks verwendbar)
* **Reset**taster
* Wartungstaster
* 1 x **Temperatursensor** für die Wassertemperatur
* **2 x Leitwertsensoren** (Ein- & Ausgang)
* 1 x **Durchfluss** Sensor
* **Echtzeituhr** mit SuperCap **Pufferung** (für bis zu einem Monat stromlos)
* Vorbereitung für zukünftige **E.KO IONISER** **Erkennung**
* Erweiterungsmöglichkeiten über einen **Expansionsslot** (wird nach Absprache mit _**easymetal**_ bestückt)
* Leistungsfähiger **Dual Core Prozessor** 2 mal **240MHz/16MB** RAM/EEPROM.
* **Interner Temperatursensor** zur Messung der Temperatur der Elektronik
* Simulator für Automatisierungstests und Softwareentwicklung verfügbar (nicht im Lieferumfang)

[Zum Verzeichnis](#verzeichnis)

## Software
* **Betriebssystem**: basierend auf freeRTOS
* TCP/IP Stack
* Integrierter **WEB Server** mit aktiven Seiten und Erweiterungsmöglichkeiten
* eigene Webseiten auf SD Karten - derzeit in Vorbereitung
* Integrierter **REST Server** (Zur Einbindung der Telemetrie Daten in Business Anwendungen)
* **SD Karten Logging** (bis zu 2 GB) 
* **UTC Zeit Logging**
* **Echtzeituhr** (Integration in die Betriebszeit)
* **Zeitsynchronisierung** über Internet (Integration in die Betriebszeit)
* **Zeitzonen** nach Posix Standards
* Schnellwahl von wichtigen Zeitzonen
* **automatische Sommer/Winterzeit** Umstellung
* Datum Zeit Einstellungen (Darstellung, Zeitserver, ...)
* Transparente **Hardware Prüfung** beim Start
* **Verschiedene Darstellungsmodi** der Daten: **Grafisch**, **Text** und **Zeitverlauf**
* Systemübersichten bzw. **Management Informationen**
* Exzessive **Konfigurierbarkeit**
* **Sprachen** (bis zu 12 verschiedene Sprachen werden unterstützt)
* Konfigurierbare **Alarmwerte bzw. Farbsystem **
* **Programmierbare SPS Ausgänge**
* Benutzerverwaltung mit **bis zu 6 Benutzer **
* **Rollensystem**: Setup, Benutzeradmin, Consolen (USB Seriell)
* **Einstellbarer Gerätename** zur besseren zentralen Verwaltung und Identifizierung von Geräten
* **Ablaufdemos** (zur Demonstration und zu Testzwecken)
* **Simmulator** für Software Entwickler und Prozessautmatisierer
* Anpassbar an **verschiedene _E.KO IONISER_** (automatische Erkennung in Vorbereitung)
* **Zeitintervalle** für History und Logging **einstellbar**
* Haupt- bzw. **Startbildschirm** frei wählbar / Konfigurierbar
* **Helligkeit** und Abschaltzeit des Bildschirms einstellbar
* **Kalibrieren** des Touchdisplays
* **Bedienelemente separat abschaltbar** (Touchscreen, Drehgeber, USB-Seriell Konsole - entweder Touch oder Drehgeber muss aktiv bleiben)
* **Einheiten einstellbar** (°Celsius / Fahrenheit / µSiemens/cm / Ohm)
* **Rücksetzbar** auf Auslieferungseinstellungen
* **Aktionen** über Oberfläche wie Restart, Login, Logout
* Darstellung von **internen Informationen** (Bootinformationen, SD Karten Verzeichnis, Internes EEPROM Verzeichnis, laufende Tasks)
* **Messinformationen** (Darstellung aller internen Messwerte)
* **Virtuelle Tastaturen** (Aphanumerisch, Passwort, Ganzzahl, Dezimalzahl, Datum, Zeit, IP Adresse, ...)
* **Netzwerk**: Jeder Kanal für sich Konfigurierbar (eigener Hostname oder Devicename, statische IP Adressen, Gateway, Netzmaske oder DCHP Server bzw. Client)
* **WiFi Scan** mit AP Auswahl zur einfacheren Konfiguration.
* **Textkonsole** kann über USB Serial via Terminalemulation bedient werden. Es stehen Befehle zu Datenabfrage und Systembefehle zur Verfügung

[Zum Verzeichnis](#verzeichnis)

# Physikalische Eigenschaften

Eigenschaft|Wert _1)_
-|-
Abmessungen _2)_|Breite=**235mm**, Höhe=**212mm**, Tiefe=**125mm**
Steckplatz USB Stick|Breite=**17mm**, Höhe=**38mm**, Tiefe=**23mm**
Material|**ABS, Glasfaser verstärkt** _3)_
Lagertemperatur|**5°C** bis **70°C**
Betriebstemperatur|**5°C** bis **50°C**
Luftfeuchtigkeit _4)_|**10%** bis **90%** relative Luftfeuchtigkeit
Wasseranschlüsse|**4** _5)_
Maximaler messbarer Durchfluss|**0 L/min** bis **25 L/min**
Maximaler Wasserdruck|**6 bar** (_**ToDo easymetal**_)
> 1. : Beachten Sie bitte, dass die limitierende Faktoren nicht **Korrostop4.0** vorgibt, sondern ihre EDM-Maschine und der **E.KO IONISER** bzw. deren Betriebsparameter!
> 1. : ohne Anschlüsse
> 1. : für Anschlüsse wurden diverse modernste Materialien verwendet
> 1. : Lagerung und Betrieb
> 1. : Ein-&Ausgang zu Maschine und Ein-&Ausgang zu _**E.KO IONISER**_

[Zum Verzeichnis](#verzeichnis)

# Elektrische Eigenschaften

Bereich|Eigenschaft|Wert
-|-|-
Steckernetzteil|Eingangsspannung|**230 VAC +/- 6/10 %** 
Steckernetzteil|Maximale Stromaufnahme|**300mA**
Steckernetzteil|Frequenz|**50/60 Hz**
SPS Anbindung|Kanäle|**2** (**potentialfrei**), galvanisch getrennt, max. 70V/20mA
SPS Anbindung|Schaltelement|**Optokoppler ILD213T** _1)_
SPS Anbindung|Max.Spannung|**je Kanal** bis **70V**
SPS Anbindung|Max.Strom Dauer|**je Kanal** bis **20mA**
SPS Anbindung|Max.Strom Peak|**je Kanal** bis **30mA**
> 1. : Zum Optokoppler ILD213T siehe auch [Datenblatt](https://www.vishay.com/docs/83647/ild205t.pdf))

[Zum Verzeichnis](#verzeichnis)

# Anbindung Eigenschaften

WLAN|Wert
-|-
Access Point| bis zu 4 Connections
Station| 1 Connection zu Access Point
Besonderheiten| Access Point, Station und Netzwerk Scan gleichzeitig
Besonderheiten| Wenn Station Connection fehlgeschlagen, kein Netzwerk Scan möglich
Modis|WPA / WPA2 / PSK
Standards|802.11 b/g/n (802.11n up to 150 Mbps)
Frequenzbereich|2.4 GHz ~ 2.5 GHz (2412 - 2484 MHz)

[Zum Verzeichnis](#verzeichnis)
> Die hier angeführten Werte beziehen sich auf den Betrieb der WLAN Antenne ohne Gehäuse. Je nachdem welche Komponten zwischen der WLAN Antenne und Ihrem Empfangs- Sendegerät liegen (z.B. der Bildschirm oder Wasserrohre) werden diese Werte deutlich reduziert.

WLAN Standard|Transfer|Sensitivity
-|-|-
11b|1 Mbps     |–98 dBm
11b|11 Mbps    |–89 dBm
11g|6 Mbps     |–92 dBm
11g|54 Mbps    |–74 dBm
11n|HT20, MCS0 |–91 dBm
11n|HT20, MCS7 |–71 dBm
11n|HT40, MCS0 |–89 dBm
11n|HT40, MCS7 |–69 dBm

[Zum Verzeichnis](#verzeichnis)

WLAN Standard|Transfer|Adjacent channel rejection
-|-|-
11g|6 Mbps    |31 dB
11g|54 Mbps   |14 dB
11n|HT20, MCS0|31 dB
11n|HT20, MCS7|13 dB

[Zum Verzeichnis](#verzeichnis)

LAN|Wert
-|-
Anschluss|RJ45 Buchse
Datentransfer|10 MBit / 100 MBit
Visualisierung|Link und Datentrasfer LED
Compliant with|IEEE802.3/802.3u (Fast Ethernet)
Compliant with|Compliant with ISO 802-3/IEEE 802.3 (10BASE-T)
ESD|HBM ESD Performance per JEDEC JESD22-A114 Class 3A
ESD|IEC61000-4-2 Contact Discharge ESD Performance (Note 5-5) +/-8kV
ESD|IEC61000-4-2 Air-Gap Discharge ESD Performance (Note 5-5) +/-15kV
ESD|Latch-up Performance per EIA/JESD +/-150mA

[Zum Verzeichnis](#verzeichnis)

USB Serial|Wert
-|-
Buchse|Micro-USB-B
Buchse Besonderheiten|ID-Signal an Masse
Serial Konfiguration|115200 Baud, Databits=8, Stopbit=1, Parity=NONE, Flow=XON/XOFF
Serial Terminal|VT100 POSIX kompatibel
Chip|FT231X
Treiber| siehe https://www.ftdichip.com/Drivers/D2XX.htm
Kabellänge| maximal 1200mm _1)_
USB Modus| kompatibel mit USB 2.0 Spezifikation
> 1. : USB Kabel nicht im Lieferumfang enthalten

[Zum Verzeichnis](#verzeichnis)

# Messgenauigkeit und Messbereich

Sensor|Einheit|Min|Max|Abweichung
-|-|-|-|-
Wasser Leitwert Eingang|µSiemens/cm|0,1|50,0 |**<+-5%** 
Wasser Leitwert Ausgang|µSiemens/cm|0,1|5,0 |**<+-2,5%**
Wasser Temperatur|°C|5|60|**<+-0,1** _1)_
Durchfluss|Liter/min|0|25|**< +-10%**
Wasserqualität des _**E.KO IONISER**_|%|0|100|--
> 1. : Offsetfehler < 2°C

[Zum Verzeichnis](#verzeichnis)

# Anwendungen
Access Point|WiFi|LAN|USB Serial|SPS Signal|Anwendungsfall
-|-|-|-|-|-
`X`|`-`|`-`|`-`|`-`|Messdaten Anzeige am Smartphone, Laptop, Tablett
`-`|`X`|`X`|`m`|`X`|Zentrale Überwachung im Unternehmen
`-`|`X`|`X`|`m`|`X`|Zentrale Überwachung von Heimarbeitsplatz (Firmen LAN muss entsprechend konfiguriert werden)
`-`|`X`|`X`|`m`|`X`|Einbinden in Unternehmens IT (Business Anwendungen)
`-`|`X`|`X`|`m`|`X`|Prozesssicherheit
`-`|`X`|`X`|`m`|`X`|Integration in Prozesssteuerung
`m`|`-`|`-`|`X`|`-`|Add Hoc Datenabfrage mit Laptop
`m`|`m`|`m`|`X`|`m`|Fehlersuche
`X`|`X`|`X`|`X`|`X`|Programmierung & testen von Eigenentwicklungen (hier ist USB seriell das Tool der Wahl)
`-`|`-`|`-`|`X`|`X`|Netzanbindungen nicht möglich oder unerwünscht
> Legende:
> * `-` : Nicht möglich
> * `X` : Empfohlene Möglichkeit
> * `m` : Möglich, aber nicht empfohlen 

[Zum Verzeichnis](#Verzeichnis)

