# Einführung

Die Software wird regelmäßig angepasst und erweitert. Um die letzten Fehlerbehebungen und Erweiterungen auf ihrem Gerät einzuspielen ist ein Update Mechanismus vorgesehen. Updates können über das Internet oder eine SD - Karte bezogen werden. Für das Update über das Internet benötigen Sie eine SD Karte zum Zwischenspeichern der Downloads. Auf der SD Karte sollten mindestens 20 MB freier Speicher vorhanden sein. 

> Siehe auch [Netzwerk](Handbuch-Konfiguration-Netzwerk) und [Netzwerkanbindung](Handbuch-Netzwerkanbindung)

> Siehe auch [SD-Karten](ANHANG-SD-Cards) im Anhang zur Beschaffenheit der Speicherkarte und zur Vorbereitung.

> **Wir empfehlen nachdrücklich, immer die aktuellen Updates einzuspielen.** 

> Das Update kann, je nach Umfang, zwischen wenigen Minuten und einer halben Stunde in Anspruch nehmen. Updates die mehr als wenige Minuten dauern werden mit einem Hinweis [Versionen](Versionen) versehen.

> Das Update erkennt aufgrund der aktuellen Version auf welche Version es updaten kann. Sollten Sie schon länger kein Update durchgeführt haben stehen möglicherweise mehrere Updates aus. In diesem Fall müssen Sie den Update Prozess wiederholen. Unter [Versionen](Versionen) finden Sie alle Updates gelistet. 

## Wie erfahren Sie von einem neuen Update? 
* Sie können dies über **Korrostop** selbst prüfen. 
* Wenn neue Versionen existieren, weist ein Aufkleber beim Tausch eines **E.KO IONISER** darauf hin. 
* Auf der [**easymetal** Webseite](https://www.easymetal.com/) und auf [GitHub](https://github.com/easymetal/Korrostop4.0-DE/) unter [Versionen](Versionen).
* Selbstverständlich ist ihr **Händler** über neue Updates informiert.

## Wie funktioniert ein Update 

Es gibt 2 Möglichkeiten:

### über das Internet
* SD - Karte einlegen als Zwischenspeicher
* Netzwerkverbindung herstellen (Internet oder Lokales Netzwerk - über Ihre hausinterne IT)
  * konfigurieren STA/LAN um den Update Server zu erreichen
* Anschließend die Daten auf die SD Karte Downloaden und installieren 
* Installieren
* Die Daten werden nach dem Update automatisch von der SD Karte gelöscht.  
* System startet 2 mal neu

### über SD - Karte ohne Internet

* SD Karte preparieren
  * SD Karte Partitionieren / Formatieren
  * Update aus Internet herunterladen, entpacken und auf die SD Karte kopieren
* Das **Korrostop** darf während dem Update Vorgang nicht per USB mit anderen Geräten verbunden sein.
* Installieren
* Die Daten werden nach dem Update automatisch von der SD Karte gelöscht.  
* System startet 2 mal neu

# Benutzerführung

## Ausgangssituation

![Bild](https://github.com/easymetal/Korrostop4.0-DE/blob/master/Images/pgUpdate0_small.jpg)
* 1 - Vorheriger Bildschirm
* 2 - Einstellung für einen firmenspezifischen Update Server und WEB Pfad. (Nur nach Abstimmung und Bereitstellung ihrer hausinternen IT)
* 3 - Speichern der obigen Einstellungen
* 4 - Information zur aktuell installierten Version
* 5 - Such nach Updates auf SD Karte und Internet starten.

## Nach Updates gesucht und gefunden

Nach anwählen auf `5 - Such nach Updates auf SD Karte und Internet starten.` erscheint folgendes:

![Bild](https://github.com/easymetal/Korrostop4.0-DE/blob/master/Images/pgUpdate1_small.jpg)
* 1 - Vorheriger Bildschirm
* 2 - Kein Update auf SD Karte
* 3 - Version SYS202002 im Internet zum Download bereit
* 4 - Starte Download

Nach `4 - Starte Download
` erscheint Folgendes - Warten Sie bitte bis der Download abgeschlossen ist.

![Bild](https://github.com/easymetal/Korrostop4.0-DE/blob/master/Images/pgUpdateA_small.jpg)

## Download der Daten abgeschlossen

Jetzt ist das System bereit zur Installation:

![Bild](https://github.com/easymetal/Korrostop4.0-DE/blob/master/Images/pgUpdate2_small.jpg)
* 1 - Update auf SD Karte ist SYS202002
* 2 - Update im Internet ist SYS202002
* 3 - Installation starten

Nach `3 - Installation starten` erscheint folgendes Bild (ähnlich dem Bootbildschirm, jedoch andere Informationen):

![Bild](https://github.com/easymetal/Korrostop4.0-DE/blob/master/Images/page%2010%20-%20github.png)

Im Anschluss folgt der reguläre Bootbildschirm. 
### Die Installation ist jetzt abgeschlossen!

## Beispiel für ein aufgetretenes Issue

Und so sieht ein Bildschirm aus, wenn Kein Update auf der SD Karte vorhanden ist, und keine Internetverbindung existiert:

![Bild](https://github.com/easymetal/Korrostop4.0-DE/blob/master/Images/pgUpdate_small.jpg)
* 1 - Information, dass kein SD Karten Update vorhanden ist
* 2 - Information, dass kein Updateserver erreichbar ist 
* 3 - weitere Informationen ...

Auf diese Art werden diverse Issues angezeigt.

