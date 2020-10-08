# PLC Connection

PLC means *P*rogrammable *L*ogic *C*ontroller.
_**Korrostop4.0**_ supports 2 digital Outputs that can be connected to a PLC or any kind of electronic. With the [screen Config / PLC](https://github.com/easymetal/Korrostop4.0-DE/wiki/Handbuch-Konfiguration-PLC) the behaviour of this two channels can be configured. 

This Capture describes, how you can Connect and Configure 

## Hardware

### Internal Circuit

_**Korrostop4.0**_ have two potential free connections, that means four pins where you can connect your hardware.
Every connection allows a maximum of 20 milli Ampere current and 70 Volts. There are also two pins, with that are connected to the internal Power Source. They supply 5.3V with a maximum of 100 mA current. These pins are not current protected. Her you see the Schematic of the internal circuit:

![Bild](https://raw.githubusercontent.com/easymetal/Korrostop4.0-DE/master/Images/KS40_internal.JPG)

The following photo show the physical Connector:

![Bild](https://raw.githubusercontent.com/easymetal/Korrostop4.0-DE/master/Images/KS40_Connect.jpg)

### Connect LED 

![Bild](https://raw.githubusercontent.com/easymetal/Korrostop4.0-DE/master/Images/KS40_PLC_LED.jpg)

**BOM:**
* 2 x LED RED LOW POWER
* 2 x Resistor 220 Ohm / 0.125W (Red, Red, Brown and Silver or Gold)
* Some Wires

### Connect Low Power Relays

![Bild](https://raw.githubusercontent.com/easymetal/Korrostop4.0-DE/master/Images/KS40_PLC_LPR.jpg)

**BOM:**
* 2 x Diodes for removing reverse pulse
* 2 x Relay 4.4 to 5V / <=20mA (Input)
* Some Wires

### Connect Stronger Relay

![Bild](https://raw.githubusercontent.com/easymetal/Korrostop4.0-DE/master/Images/KS40_PLC_R.jpg)

**BOM:**
* 2 x Diodes for removing reverse pulse
* 2 x Relay (user defined)
* 2 x Resistor 560 Ohm / 0.125W (Green, Blue, Brown and Silver or Gold)
* 2 x Transistro NPN (user defined)
* Some Wires

### Connect Relay Moduls

![Bild](https://raw.githubusercontent.com/easymetal/Korrostop4.0-DE/master/Images/KS40_PLC_MOD.jpg)

## Configuration

There are two possibilities to configure then PLC Output:
* Bind it to the *Colour Schema*. Binding to the Colour Schema means that you can configure your system to set your output for a channel to high, if there is a specified colour for _Output_, _Input_ _Korrostop_, _Temperature_ or _Flow_.
* Bind it to *Telemetry*. Binding to Telemetry means that you can configure your system to set your output for a channel to high, if a specified value for _Output_, _Input_ _Korrostop_, _Temperature_ or _Flow_. is measured.

You can make this decision for every channel in depended.



