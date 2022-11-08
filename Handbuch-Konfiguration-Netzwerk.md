Hier finden Sie nur Informationen zur Konfiguration der Parameter, jedoch nicht zu prinzipiellen Aufbau des Netzwerks. Diese Informationen erhalten Sie unter [Netzwerkanbindung](Handbuch-Netzwerkanbindung), [Webserver](Handbuch-Webserver) und [Restserver](Handbuch-Restserver).

Die Anbindung an das Netzwerk bietet folgende Vorteile:
* Verwaltung der Geräte und der Messdaten über das Firmennetz oder über das Internet. Dash Boards oder Prozessautomatisierung oder Einbindung in ihre Business Lösung ...
* Automatische und hochpräzise Synchronisation von Uhrzeit und Datum
* Updates direkt aus dem Internet installieren

> Bedenken Sie bitte, dass Netzwerkkonfigurationen immer nur in Abstimmung mit Ihrem IT- oder Netzwerk- Administrator durchgeführt werden können.

![Bild](https://github.com/easymetal/Korrostop4.0-DE/blob/master/Images/page%2012%20-%20github.png)
* 1 - Vorheriger Bildschirm
* 2 - (De)aktivieren des kabelgebundenen Netzwerks (LAN)
* 3 - Detail Konfiguration LAN
* 4 - (De)aktivieren der Anbindung an das Firmennetz über WLAN (WIFI)
* 5 - Detail Konfiguration WIFI
* 6 - (De)aktivieren das _**Korrostop4.0**_ ein eigenes WLAN zur Verfügung stellt (ACCESS POINT)
* 7 - Detail Konfiguration ACCESS POINT
* 8 - (De)aktivieren des _**Korrostop4.0**_ WEB Servers (stellt Messdaten als WEB Seite zur Verfügung)
* 9 - (De)aktivieren des _**Korrostop4.0**_ REST Servers (stellt Messdaten über eine REST Schnittstelle über HTTP zur Verfügung)
* 10 - (De)aktivieren von selbst entworfenen WEB Seiten die auf SD-Karte gespeichert sind. (derzeit nicht verfügbar)
* 11 - Erreichbarkeit von WEB Server und REST Server (nur für IT-Admin)

> Wenn WEB Server aktiviert ist, muss auch der REST Server aktiviert werden.

### Über `* 3 - Detail Konfiguration LAN` gelangen Sie zu folgendem Bildschirm:

![Bild](https://github.com/easymetal/Korrostop4.0-DE/blob/master/Images/pgNetworkLAN_small.jpg)
* 1 - Vorheriger Bildschirm
* 2 - Hostname (Erreichbarkeit dieses Geräts über die LAN Netzwerk Schnittstelle)
* 3 - Wird hier eine IP Adresse eingegeben, wird eine fixe IP anstatt einer dynamischen (DNS Server) verwendet. **Siehe auch Hinweis gegen Ende der Seite!**
* 4 - Gateway (nur bei fixer IP Adresse)
* 5 - Netzwerk Maske (nur bei fixer IP Adresse)

### Über `* 5 - Detail Konfiguration WIFI` gelangen Sie zu folgendem Bildschirm:

![Bild](https://github.com/easymetal/Korrostop4.0-DE/blob/master/Images/network%20wifi%20-%20github.png)
* 1 - Vorheriger Bildschirm
* 2 - Hostname (Erreichbarkeit dieses Geräts über die LAN Netzwerk Schnittstelle)
* 3 - SSID (Name) Ihres WLANS
* 4 - Passwort Ihres WLANS
* 5 - Wird hier eine IP Adresse eingegeben, wird eine fixe IP anstatt einer dynamischen (DNS Server) verwendet.  **Siehe auch Hinweis gegen Ende der Seite!**
* 6 - Gateway (nur bei fixer IP Adresse)
* 7 - Netzwerk Maske (nur bei fixer IP Adresse)
* 8 - Automatisches Suchen aller erreichbaren WLANS

### Über `* 8 - Automatisches Suchen aller erreichbaren WLANS` gelangen Sie zu folgendem Bildschirm:

![Bild](https://github.com/easymetal/Korrostop4.0-DE/blob/master/Images/page%2014%20-%20github.png)
* 1 - Vorheriger Bildschirm
* 2 - Liste der gefundenen WLANS
    * 3 - Name 
    * 4 - Verschlüsselungsmethode
    * 5 - Signalstärke (z.B. hier: -83 ist weiter entfernt und mit schwächerem Signal als -64)
* 6 - Scrollt die Liste um eine Seite nach oben
* 7 - Auswahl eines WLAN und Rückkehr zum vorherigen Bildschirm (Wird in SSID übernommen)
* 8 - Scrollt die Liste um eine Seite nach unten
* 9 -  Fortlaufende Nummer
* 10 - Anzahl der WLANS in dieser Liste

### Über `* 7 - Detail Konfiguration ACCESS POINT` gelangen Sie zu folgendem Bildschirm:

![Bild](https://github.com/easymetal/Korrostop4.0-DE/blob/master/Images/network%20AP%20-%20github.png)
* 1 - Vorheriger Bildschirm
* 2 - Hostname (Erreichbarkeit dieses Geräts über den eigenen ACCESS POINT)
* 3 - SSID (Name) Ihres WLANS
* 4 - Passwort Ihres WLANS
* 5 - Verschlüsselungsmethoden des eigenen ACCESS POINT
* 6 - Wird hier eine IP Adresse eingegeben, wird eine fixe IP anstatt einer dynamischen (DNS Server) verwendet.  **Siehe auch Hinweis gegen Ende der Seite!**
* 7 - Gateway (nur bei fixer IP Adresse)
* 8 - Netzwerk Maske (nur bei fixer IP Adresse)

> **Fixe IP Adressen können im gesamten Netzwerk bei allen Computern Störungen bewirken. Die Konfiguration von fixen IP Adressen ist ausschließlich nach Freigabe durch ihre hausinterne IT gestattet!** Ausnahme: der eigene ACCESS POINT - ist eigenes Netzwerk.

> Beachten Sie bitte, dass bei Einstellung einer **fixen IP Adresse auch das Gateway und die Netzmaske** geändert werden müssen.

> **Infos zu Gerätename bzw. Hostname**
> 
> Bei Auslieferung wird die Seriennummer (Betreff IT: MAC Adresse) mit **KS4_** davor verwendet (durch leer lassen dieses Feldes).
Der Gerätename kann geändert werden. (z.B. Name der EDM-Maschine) Dieser Name wird auch für die Erreichbarkeit über das Netzwerk verwendet (Betreff IT: hostname). Ein Überschreiben des Namens ist je Netzwerkkanal möglich.
