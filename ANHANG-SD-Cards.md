# Verwendungszweck
## Logging
In regelmäßigen Intervallen werden alle Messdaten Daten zur möglichen Auswertung auf die SD Karte geschrieben oder via Datenanbindung über das Netzwerk weiter gegeben.

## Updates
Für Updates benötigen Sie eine SD Karte. Die Dateien aus dem Internet werden auf dieser Karte gespeichert und nach erfolgreichem Update wieder gelöscht.

## Individuelle Webseiten
Der Anwender kann für den integrierten WEB Server auch eigene Seiten zur Verfügung stellen. Diese werden auf der SD Karte gespeichert.
> derzeit nicht möglich

# Unterstützte Karten
* **SDSC** **Micro** SD Karten
* Transferrate: 80 MHz
* data-bus modes: 1-bit,
* Protocols: SDIO
* Maximale Größe: bis zu 128 GB (maximal 4G)

> Der Einschub der SD Karte erfolgt mit nach rechts (zur Leiterplatte) gewandten Anschlusspins. 

# Ansprechen der SD Karte
## Über Korrostop4.0
* Einsehen des Verzeichnisses der Dateien ist möglich
* Schreiben von Logdaten
* Intern wird die SD Karte beim Update als Zwischenspeicher verwendet
* **Korrostop4.0** verwendet nur eine Datenleitung zur Datenübertragung. Die Geschwindigkeit ist daher reduziert.

> Auf die SD Karte werden keine für den Betrieb notwendigen Daten gespeichert. Aus Sicherheitsgründen verfügt das System über einen eigenen permanenten Speicher.

## Über einen Computer oder Kartenlesegerät
* Die Vorbereitung der Karte zur Verwendung durch **Korrostop4.0** muss außerhalb von **Korrostop4.0** erfolgen. Siehe folgende Texte.
* Das Auswerten der Log Daten kann außerhalb von **Korrostop4.0** erfolgen.

# Partitionen und Formatierung
## Voraussetzungen für einen erfolgreichen Betrieb in **Korrostop4.0**
* Unabhängig von der Karten Kapazität können von **Korrostop4.0** nur maximal 4 GB angesprochen werden
* Karten die größer sind müssen "partitioniert" werden
* Es wird nur eine Partition je Karte unterstützt
* Es wird nur das FAT Dateiformat unterstützt (kein FAT32, kein NTFS oder andere)
* Es werden bis zu 512 Dateien auf einer Karte unterstützt
* Unterverzeichnisse werden nicht unterstützt
* Eine einzelne Datei kann maximal 2 GB groß sein

## Aktionen um Voraussetzungen zur erreichen
* Bei Karten größer 4 GB oder Karten mit mehreren Partitionen (erkennbar an mehreren Laufwerksbuchstaben) müssen die Partitionen gelöscht werden und eine einzelne Partition mit maximal 4 GB angelegt werden
* Die eine Partition muss mit FAT formatiert werden (Standard Sektorgröße, Schnellformatierung möglich)
* SD Karten neigen dazu defekt zu werden. SD Karten sollten daher nicht zur Langzeitdatenspeicherung verwendet werden.
* Wenn Karten "defekt" sind, können diese evtl. auf einen Computer "repariert" werden
* Computer haben meist nur einen Standardkartenslot in den Mikro SD Karten nicht hineinpassen. Hierfür gibt es im Fachhandel SD Karten Adapter. 
* Es wird empfohlen SD Karten in Reserve zu lagern. (z.B. im `K11 - Abdeckung für Aufbewahrungsfach`)

### Möglichkeiten zur Initialisierung
* Fast alle aktuellen Betriebssystem verfügen über Tools, um SD Karten zu partitionieren und zu formatieren. Lesen Sie dazu die Anleitung Ihres Computers / Betriebssystems.
* Es wird eine Vielzahl an kostenlosen und kostenpflichtigen Tools angeboten, um die Handhabung zu vereinfachen oder zu verbessern. 
* Im Fachhandel werden fertige Formate angeboten. 
* Diese Aktionen werden von **Korrostop4.0** derzeit nicht unterstützt.

# Kompatible Karten / bzw. deren Anbieter
> Prinzipiell sollten Karten aller Hersteller (sofern Spezifikationskonform) funktionieren.
Nicht immer werden Spezifikationen von Herstellern vollständig einhalten. Wir haben daher einige Karten getestet:

* Diverse Karten von SanDisk: Keine Probleme festgestellt.
* Diverse Karten von Kingston: Keine Probleme festgestellt.
* Diverse Karten von Transcend microSDHC Class 10: Keine Probleme festgestellt.

![Datenanzeige Analog](https://github.com/easymetal/Korrostop4.0-DE/blob/master/Images/sdcards.jpg)