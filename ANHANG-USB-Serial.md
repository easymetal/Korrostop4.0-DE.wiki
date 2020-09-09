> # Dieses Kapitel der Dokumentation ist noch in Arbeit. Das Feature steht jedoch vollständig zur Verfügung.

_**Korrostop4.0**_ arbeitet mit einer virtuellen seriellen Schnittstelle. Das bedeutet, dass eine klassische serielle Schnittstelle über einen USB-Anschluss simuliert wird. 

Sofern das Betriessystem den Treiber noch nicht installiert hat kann dieser von folgender Adresse bezogen werden: [D2XX Drivers]( https://www.ftdichip.com/Drivers/D2XX.htm). Die Installationsanleitungen liegen [hier]( https://www.ftdichip.com/Support/Documents/InstallGuides.htm).

Jedes _**Korrostop4.0**_ belegt einen weiteren Seriellen Port. Jedes Betriebssystem hat andere Möglichkeiten herauszufinden unter welchen Port _**Korrostop4.0**_ erreichbar ist. Unter Windows funktioniert das mit dem Konsolen Kommando `MODE`.

Die Baudrate ist `115200`, 8 Datenbits, ein Stopp Bit, Parity None, FlowControl XON/XOFF .

Es funktionieren diverse Terminalprogramme. Wir verwenden gerne [PUTTY]( https://www.putty.org/). 
