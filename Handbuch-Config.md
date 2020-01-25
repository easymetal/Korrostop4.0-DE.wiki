In der Konfiguration kann eine Vielzahl an Parametern verändert werden. Beim Verlassen eines Bereiches wird ein Neustart des Systems abgefragt. Geänderte Einstellungen werden erst nach einem Neustart des Systems aktiv.

![Einstellungen](https://github.com/easymetal/Korrostop4.0-DE/blob/master/Images/pgConfig_small.jpg)
* 1 - Vorheriger Bildschirm
* 2 - **Gerätename** (Initial basiert dieser auf der Seriennummer, kann jedoch jederzeit geändert werden)
* 3 - Nächster Bildschirm 
* 4 - Aufrufe von diversen Einstellungsmöglichkeiten und Aktionen
  * 4.1 - Sprachen: Umschalten auf andere Sprachen
  * 4.2 - Datum / Zeit: Festlegen von Datum und Zeit (sofern Echtzeit nicht gesetzt ist) und Einstellung von datum- zeitspezifischen Werten 
  * 4.3 - Alarm: Schwellwerte für Ampelsystem, verhalten bei potentiell invaliden Messungen
  * 4.4 - PLC: Programmierung der SPS Steuerleitungen
  * 4.5 - Benutzerverwaltung: Verwalten von bis zu 6 Benutzern (Name und Passwort), inkl. Zuweisung der 3 möglichen Rollen
  * 4.6 - System: Gerätename, festlegen ob Messungen / Ablaufdemos oder Simulatorwerte angezeigt werden, Festlegen des **E.KO IONISER** (Autodedect/1501/1502), Intervalle für Log und History
  * 4.7 - Benutzerinterface: Festlegen des Startschirms, Anzeigehelligkeit, Zeit bis zum Ausschalten des Bildschirms, aktivieren bzw. deaktivieren von Eingabegräten, und festlegen der angezeigten Einheiten
  * 4.8 - Netzwerk: Aktivieren bzw. Deaktivieren von Netzwerkkomponenten und Netzwerkdiensten
  * 4.9 - Update: Download bzw. Durchführen eines Updates
  * 4.10 - Delivery Defaults: Wiederherstellen der Auslieferungskonfiguration
  * 4.11 - Restart: Neustart der Software (NICHT DER HARDWARE)
  * 4.12 - Login: Anmelden als Benutzer mit (weiteren) Privilegien
  * 4.13 - Logout: Abmelden des aktuellen Benutzers
  * 4.14 - Internals: Anzeige von internen Werten / Listen (Bootinfomationen vom Boolbildschirm, SD-Karten Dateiverzeichnis, Dateiverzeichnis des internen Datenspeichers, aktuell existierende Task und deren Status)
  * 4.15 - Info/Calibrate: Darstellung der internen Messwerte, also aller gemessenen Werte.

Die Bildschirme `4.1 - Sprachen`, 
`4.2 - Datum / Zeit` (sofern von Konfig aus aufgerufen), 
`4.3 - Alarm`, 
`4.4 - PLC`, 
`4.5 - Benutzerverwaltung`, 
`4.6 - System`, 
`4.7 - Benutzerinterface`, 
`4.8 - Netzwerk`, 
`4.9 - Update`, 
`4.10 - Delivery Defaults`, 
`4.11 - Restart`, 
`4.14 - Internals` 
`4.15 - Info/Calibrate`
können nur nach erfolgreicher Anmeldung aufgerufen werden, wenn der angemeldet Benutzer die Rolle `Setup` hat.

Bei allen folgenden Schirmen ist eine Aktivierung nicht mehr erforderlich [siehe Dateneingabe](Handbuch-Dateneingabe)
Beim Verlassen der folgenden Bildschirme werden Daten auf Validität geprüft. Es wird auf Fehler hingewiesen und Speichern, Verwerfen oder Abbruch abgefragt.

> **Korrostop4.0** kann, so wie es ausgeliefert wurde, verwendet werden. Es wird jedoch nachdrücklich empfohlen immer auf die Aktuelle Versionn upzudaten. Alle anderen Einstellungen sind optional. Einige Einstellungen betreffen Ihre IT Abteilung. Bitte stimmen Sie sich mit Ihrer IT Abteilung ab.