Korrostop4.0 bietet umfangreiche Möglichkeiten und Features. Hier werden nur die wichtigsten Elemente für den täglichen Betrieb beschrieben. Weitere Informationen finden Sie unter https://github.com/easymetal/Korrostop4.0-DE/wiki.

> * Wir empfehlen das Lesen der Wiki Seiten für alle Anwender, die mehr als nur die Messwerte sehen wollen.
> * **Korrostop4.0** kann so wie es ausgeliefert wurde verwendet werden. 
> * Alle Einstellungsmöglichkeiten sind optional.
> * Es wird nachdrücklich empfohlen immer auf die aktuelle Version upzudaten. 
> * Beachten Sie bitte, dass einige der Einstellungen Angelegenheit der IT sind und stimmen sie sich diesbezüglich mit Ihrem IT Verantwortlichen ausreichend ab.
> * Bei der Auslieferung ist nur ein Benutzer angelegt. Dieser hat den Namen **korro** und das Passwort **stop**. Bitte ändern Sie nach der Inbetriebnahme die Zugangsdaten.

# Navigation und die wichtigsten Bildschirme
Sobald Korrostop4.0 am Strom hängt startet das Programm und der Bootbildschirm wird angezeigt. Beim Starten (auch booten genannt) werden Hard- und Softwarekomponenten getestet und wechseln danach sofort zur Messdatenanzeige.
Via `K5 - Touch Bildschirm` oder `K7 - Drehgeber` können sie zwischen den einzelnen Bildschirmen umschalten. Drücken Sie auf die Pfeile ![Links](https://github.com/easymetal/Korrostop4.0-DE/blob/master/Images/left.jpg) oder ![Rechts](https://github.com/easymetal/Korrostop4.0-DE/blob/master/Images/right.jpg) am Bildschirm oder drehen Sie am Drehgeber.

## Analoge Messwertdarstellung
![Datenanzeige Analog](https://github.com/easymetal/Korrostop4.0-DE/blob/master/Images/pdAnalog_small.jpg)
* 1 - Vorheriger Bildschirm
* 2 - **Gerätename** (Initial basiert dieser auf der Seriennummer, kann jederzeit geändert werden)
* 3 - Nächster Bildschirm
* 4 - **Ausgangsleitwerts** in µSiemens/cm
* 5 - **Eingangsleitwerts** in µSiemens/cm
* 6 - **Produzierte Wasserqualität** des **E.KO IONISER** in Prozent
* 7 - **Wassertemperatur** im **E.KO IONISER** (bei 1501 die ausgehende, bei 1502 und 1503 die eingehende Wassertemperatur)
* 8 - **Wasserdurchfluss** in L/min. Werte werden nur bei fließendem Wasser korrekt angezeigt!
* 9 - Gesamt durch den **E.KO IONISER** geflossenes Wasser
* 10 - Aktuelles Datum / aktuelle Uhrzeit

## Digitale Messwertdarstellung
Hier haben Sie alle wichtigen Messwerte übersichtlich dargestellt. Durch die Farbgebung (grün, gelb, rot) lässt sich auch aus größeren Entfernungen erkennen in welchem Bereich die Messwerte liegen. 

Alternativ können Sie die Messwerte textuell darstellen:

![Datenanzeige Digital](https://github.com/easymetal/Korrostop4.0-DE/blob/master/Images/pgDigital_small.jpg)
* 1 - Vorheriger Bildschirm
* 2 - **Gerätename** (Initial basiert dieser auf der Seriennummer, kann jederzeit geändert werden)
* 3 - Nächster Bildschirm
* 4 - **Ausgangsleitwerts** in µSiemens/cm
* 5 - **Eingangsleitwerts** in µSiemens/cm
* 6 - **Produzierte Wasserqualität** des **E.KO IONISER** in Prozent
* 7 - **Wassertemperatur** im **E.KO IONISER** (bei 1501 die ausgehende, bei 1502 und 1503 die eingehende Wassertemperatur)
* 8 - **Wasserdurchfluss** in L/min. Werte werden nur bei fließendem Wasser korrekt angezeigt!
* 9 - Gesamt durch den **E.KO IONISER** geflossenes Wasser
* 10 - Aktuelles Datum / aktuelle Uhrzeit
* 11 - **Minimale und Maximale Werte** des Ausgangsleitwerts. Datum und Uhrzeit der min./mx. Messwerte.

## Historie
Darstellung dom zeitlichen Verlauf von Leitwert (Eingang und Ausgang) und
Temperatur des Wassers.

![Datenanzeige zeitlicher Verlauf](https://github.com/easymetal/Korrostop4.0-DE/blob/master/Images/pgHistorie_small.jpg)
* 1 - Vorheriger Bildschirm
* 2 - **Gerätename** (Initial basiert dieser auf der Seriennummer, kann jedoch jederzeit geändert werden)
* 3 - Nächster Bildschirm
* 4 - **Start**- und **Enddatum** / -Zeit der Verlaufsanzeige
* 5 - **Leitwert Eingang**
* 6 - **Leitwert Ausgang**
* 7 - **Wassertemperatur**
* 8 - Temperaturskala
* 9 - Leitwert Skala

## About
Überblick über die wichtigsten Fakten und Einstellungen. 

![Datenanzeige zeitlicher Verlauf](https://github.com/easymetal/Korrostop4.0-DE/blob/master/Images/pgAbout_small.jpg)

* 1 - Vorheriger Bildschirm
* 2 - **Gerätename** (Initial basiert dieser auf der Seriennummer, kann jedoch jederzeit geändert werden)
* 3 - Nächster Bildschirm 
* 4 - Versions- und Seriennummer
* 5 - Status zu diversen Komponenten
* 6 - Welcher **E.KO IONISER** wird verwendet. Die Standard Einstellung ist 1501 und muss für 1502/1503 manuell am Bildschirm „KONFIGURATION“ im Bereich „System“ umgestellt werden. Zukünftig wird die Erkennung automatisch erfolgen.
* 7 - Hier kann der **QR Code** bzw. die **Adresse** angezeigt werden, um sich über einen Browser mit **Korrostop4.0** zu verbinden
* 8 - Weitere Informationen zur jeweiligen **Netzwerkverbindung**
* 9 - **Angemeldeter Benutzer** wird angezeigt (bzw. kann hier abgemeldet werden). Nur für die Änderung von Einstellungen und für erweiterte Funktionalitäten muss ein Benutzer angemeldet sein.
* 10 - Relevante **Fehler** werden hier angezeigt (Datum, Uhrzeit und Text)


# Konfiguration
Insgesamt stellt _**Korrostop4.0**_ eine Vielzahl an Einstellungen zur Konfiguration zur Verfügung. Hier können Sie Features auswählen, (de)aktivieren und über virtuelle Tastaturen Konfigurationsdaten eingeben. 

# Netzwerkanbindung und Update
Die einfache Integration in ihr Unternehmensnetzwerk, umfangreiche Einstellmöglichkeiten und ein Update Mechanismus sind einige der wichtigsten Features von _**Korrostop4.0**_. Eine Umfangreiche und laufend aktualisierte Beschreibung finden Sie auf unseren Wiki Seiten unter https://github.com/easymetal/Korrostop4.0-DE/wiki.

Die Software wird regelmäßig angepasst und erweitert. Updates können über das Internet oder eine SD - Karte bezogen werden. Wie erfahren Sie von einem neuen Update? 
* Sie können dies über **Korrostop** selbst prüfen. 
* Wenn neue Versionen existieren, weist ein Aufkleber beim Tausch eines **E.KO IONISER** darauf hin. 
* Auf der _**easymetal**_ Webseite unter https://www.easymetal.com/ und auf GitHub https://github.com/easymetal/Korrostop4.0-DE/.
* Selbstverständlich ist ihr **Händler** über neue Updates informiert.

> Wir empfehlen nachdrücklich immer die aktuellen Updates einzuspielen.