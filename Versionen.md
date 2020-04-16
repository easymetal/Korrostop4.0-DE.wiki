# Versionen Software

Version|Erscheinung|Kurzinformation|Von Version
-|-|-|-
SYS412002|28.01.2020|Erste ausgelieferte Version|SYS202001
SYS412001|23.12.2019|Initiale Version - wurde nicht ausgeliefert|\-\-\-

# Versionen Dokumentation

Version|Erscheinung|Änderungen
-|-|-
1.0 |25.01.2020|Erste publizierte Version

# Info zum Aufbau der Versionsnummer
Es gibt 4 verschiedene Teile, die unabhängig voneinander versioniert werden:
### 1. Das Gerät als Ganzes bzw. die Hardware
Derzeit aktuelle Version ist **4.0** daher auch die Bezeichnung _**Korrostop4.0**_. Diese Versionsnummer wird selten verändert, und nur dann, wenn die Hardware selbst verändert wird. Wenn das der Fall ist, kann das Korrostop4.0 nicht upgedatet werden - ein neues Gerät muss beschafft werden.

### 2. Die Software
Die Software Versionsnummer beginnt mit **SYS** für System. Derzeit aktuelle Version ist **SYS412002**. Nach **SYS** folgt die Hauptversionnummer (derzeit 4.1) also **41** (Diese Nummer ist unabhängig von der Hardware Version). Danach das Jahr zweistellig also **20**. Die letzten beiden Ziffern geben die fortlaufende Version im Jahr an, also **02**.

### 3. Die Bildschirmgestaltung
Der Bildschirm wird in der Versionierung mit **HMI** abgekürzt (für **H**uman **M**aschine **I**nterface). Die aktuelle Version ist **HMI202001**. **2020** steht für das Entstehungsdatum im Jahr 2020. **01** steht für die erste Version in diesem Jahr. Ein Update ist möglich und wird im Zuge eines Software Updates automatisch durchgeführt. Ein solches Update dauert 20 bis 30 Minuten länger als ein Update ohne Bildschirmsoftware.

### 4. Die Dokumentation
Die Dokumentation hat nur eine Haupt- und eine Unterversionsnummer. Die aktuelle Version ist **1.0**. Wir behalten uns vor kleinere Änderungen wie Tippfehler oder Formulierungen zum leichterem Verständnis nicht zu versionieren, da **GitHub** selbst alle Änderungen transparent macht. 

---

## Details zu SYS202003
Folgende Probleme wurden gelöst:
1. **Allgemein:**
i.	Start Probleme bei Netzwerk, WEB Server und SNTP Client wurden behoben. Bei einigen Geräten starteten die NET/WEB Dienste nicht. Die Startfunktion wurde überarbeitet.
ii.	Der Gerätename wurde, Aufgrund von Problemen mit einigen WLAN Routern, auf die Buchstaben, Ziffern und Minus Zeichen reduziert.
Der Standard Gerätename enthält jetzt ein Minuszeichen statt einem Unterstrich.
Bei bisher veränderten Namen werden die nicht mehr erlaubten Buchstaben automatisch ersetzt. Eine Validierung bei der Konfiguration wurde eingebaut.
iii.	Bei diversen Bildschirmen wurde die Größer / Kleiner Anzeige bei den Leitwerten korrigiert. Diese war, Abhängigkeit von den eingestellten Leitwert Einheiten, nicht korrekt.
iv.	Wenn History als Startschirm eingestellt wurde, wurde manchmal keine History angezeigt.
v.	Standalonebetrieb: Datum und Zeit kann jetzt fehlerfrei über die Oberfläche oder die Konsole geändert werden. Die Eingabe der Zeit erfolgt in der lokalen Zeit und nicht mehr als UTC Zeit.
vi.	Datum und Zeit kann nur geändert werden, wenn kein SNTP Dienst läuft (also keine Zeitsynchronisation über das Internet).
vii.	Ein Hardware Factory Reset wurde eingebaut. Durch 10 Sekunden langes Drücken von K10.3 - Taster für Service Personal wird die Konfiguration des Gerätes auf Auslieferungszustand zurückgesetzt, und neu gestartet.
viii.	Im Setup Bildschirm können die Punkte 'Language', 'Restart', 'Internals' und 'Info Calibrate' auch ohne Login aufgerufen werden.
ix.	Die Netzwerk Konfiguration wurde verändert. WiFi wurde abgeschalten sofern 'KS40DEMO' als WiFi konfiguriert war. Die Console wird eingeschalten.

2. **Technische Änderungen:**
i.	Das Management der Systemzeit (und Datum) wurde verbessert. Das Zusammenspiel der Echtzeituhr, Internet Zeitsynchronisation und der laufenden Zeit, sowie die Synchronisation der Zeitquellen, wurden geändert.
ii.	SD Card Handling wurde verbessert (interne technsiche Änderungen).
iii.	LOG Format auf SD CARD wurde um die Infos PLC1, PL2 erweitert. Ebenso um den End Off Record Marker (EOR).
iv.	Speicher Leaks beim EVAL Befehl wurden behoben (wird z.B. bei HSP WEB Seiten und bei der PLC Steuerung verwendet).
3. **Sprachen:**
i.	Der Login Screen und einige Konfigurationsbildschirme waren teilweise mit deutschsprachiger Benutzerführung. Dies wurde generell auf Englisch umgestellt.
ii.	Die 4 Hauptbildschirme stehen jetzt in Deutsch, Englisch Französisch und Italienisch zur Verfügung.
iii.	Auslieferungssprache ist jetzt Englisch (Bei Bedarf können auch andere Sprachen voreingestellt werden).
4. **WEB Seiten:**
i.	Layout der WEB Seiten wurde an das interne Layout angepasst und um den ABOUT und START Screen erweitert.
ii.	Die 4 Hauptwebseiten wurden um die Visualisierung der PLC Ausgänge und um die E.KO IONISER Information je WEB Seite erweitert.
iii.	Die Flow Information wurde auf den WEB Seiten ergänzt, ebenso die Blink Information.
iv.	Bei allen Seiten wurden Optimierungen für mobile Geräte vorgenommen
v.	Benutzerdefinierte WEB Seiten (also selbst entworfene Seiten) können in die Navigation eingefügt und gehostet werden.
vi.	WebClip Icon für das iPhone ("apple-touch-icon.png") wird unterstützt. Ebenso ein Symbol oder Logo für den Browser ("favicon.ico").
vii.	Cross Site Verwendung der Restservices, Grafiken und HTML Seiten wurden per Response Header Access-Control-Allow-Origin: * ermöglicht (und die Header: Access-Control-Expose-Headers: *, KS40V: SYS412003 und KS40DIP:...). Dadurch können WEB Services, errechnete SVG Grafiken und HTML Seiten von anderen Seiten wiederverwendet werden. Da diese Seiten für den Intranet Betrieb vorgesehen sind, und auch keine Bedenken zum Copyright oder für die Sicherheit bestehen, wurde dies ermöglicht. Aufgrund der Hardware Architektur kann der Server über Cross Site Angriffe nicht gehackt oder verändert werden! Ein Sicherheitsrisiko stellt dieses Feature für Korrostop4.0 nicht dar.
5. **REST Schnittstellen:**
i.	Die SVG Grafiken für Balkendarstellung und History auf WEB Seiten wurden verbessert und erweitert. Diese Grafiken können für Dashboards konfigurierbar abgerufen werden.
ii.	SVG Grafiken stehen auch dann zur Verfügung, wenn der WEB Server nicht eingeschalten ist, aber der REST Server schon. Dies ist interessant für eine Automatisierung.
iii.	Die WEB Services (REST / JSON Schnittstelle) wurde überarbeitet und erweitert.
6. **Console:**
i.	Die Console wurde um einen REST Befehl erweitert. Hier können (automatisierbar) REST Services und SVG Grafiken abgefragt werden (ohne über den WEB Server zu gehen).
ii.	Die Console wurde um einen CMD Befehl erweitert. Damit können einfache Batchdateien abgearbeitet werden.
iii.	Die Console wurde um einen NET Befehl erweitert. Damit können Netwerk spezifische Informationen abgefragt werden.
iv.	Ein Problem mit der Console mit zu langem Prompt wurde behoben.
v.	Konsole wurde erweitert: Laufwerksbuchstaben, Prompt, vereinheitlichen der Befehle für Dateioperationen, entfernen nicht benötigter Befehle, Farbgestaltung und Passwortschutz.
vi.	Die Konfiguration (abschalten) der Konsole wurde implementiert. Kommandozeilen Parameter wurden vereinheitlicht.

**Dauer des Updates**: Wenige Minuten je nach Geschwindigkeit der Internetverbindung.

[zurück](#Versionen-Software)

---

## Details zu SYS412002
Erste ausgelieferte Version. Siehe auch [Alle Features](Alle-Features).     
**Dauer**: Meist weniger als 3 Minuten - je nach Geschwindigkeit der Internetverbindung.

[zurück](#Versionen-Software)

---

## Details zu SYS412001
Vorabversion für Dokus. Diese Version wurde nicht ausgeliefert.

[zurück](#Versionen-Software)

---
