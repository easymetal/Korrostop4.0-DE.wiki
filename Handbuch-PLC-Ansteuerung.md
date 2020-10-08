# PLC Connection

PLC means *P*rogrammable *L*ogic *C*ontroller.
_**Korrostop4.0**_ supports 2 digital Outputs that can be connected to a PLC or any kind of electronic. With the [screen Config / PLC](https://github.com/easymetal/Korrostop4.0-DE/wiki/Handbuch-Konfiguration-PLC) the behaviour of this two channels can be configured. 

This Capture describes, how you can Connect and Configure this feature.

## Hardware

### Internal Circuit

_**Korrostop4.0**_ have two potential free connections, that means four pins where you can connect your hardware.
Every connection allows a maximum of 20 milli Ampere current and 70 Volts. There are also two pins, with that are connected to the internal Power Source. They supply 5.3V with a maximum of 100 mA current. These pins are not current protected. Her you see the Schematic of the internal circuit:

![Bild](https://raw.githubusercontent.com/easymetal/Korrostop4.0-DE/master/Images/KS40_internal.JPG)

The following photo show the physical Connector:

![Bild](https://raw.githubusercontent.com/easymetal/Korrostop4.0-DE/master/Images/KS40_Connect.jpg)

### Connect LED 

A small demo to show, how to connect LED to _**Korrostop4.0**_.

![Bild](https://raw.githubusercontent.com/easymetal/Korrostop4.0-DE/master/Images/KS40_PLC_LED.jpg)

**BOM:**
* 2 x LED RED LOW POWER
* 2 x Resistor 220 Ohm / 0.125W (Red, Red, Brown and Silver or Gold)
* Some Wires

### Connect Low Power Relays
If you do not need strong Relay you see here how to work with Low Power Relays.
![Bild](https://raw.githubusercontent.com/easymetal/Korrostop4.0-DE/master/Images/KS40_PLC_LPR.jpg)

**BOM:**
* 2 x Diodes for removing reverse pulse
* 2 x Relay 4.4 to 5V / <=20mA (Input)
* Some Wires

### Connect Stronger Relay

For more power, you will find this example as useful.

![Bild](https://raw.githubusercontent.com/easymetal/Korrostop4.0-DE/master/Images/KS40_PLC_R.jpg)

**BOM:**
* 2 x Diodes for removing reverse pulse
* 2 x Relay (user defined)
* 2 x Resistor 560 Ohm / 0.125W (Green, Blue, Brown and Silver or Gold)
* 2 x Transistro NPN (user defined)
* Some Wires

### Connect Relay Moduls
You also will find small modules called break out boards, that will to an excellent job for a small price.

![Bild](https://raw.githubusercontent.com/easymetal/Korrostop4.0-DE/master/Images/KS40_PLC_MOD.jpg)

### The easymetal internal training board

This is the schematic for our internal test and training board. There are some diodes and relays for testing and training. It have the look of a tiny traffic light.

![Bild](https://raw.githubusercontent.com/easymetal/Korrostop4.0-DE/master/Images/KS40_PLC_test.jpg)

![Bild](https://raw.githubusercontent.com/easymetal/Korrostop4.0-DE/master/Images/KS40_PLC_testhw.jpg)



## Configuration

There are two possibilities to configure then PLC Output:
* Bind it to the *Colour Schema*. Binding to the Colour Schema means that you can configure your system to set your output for a channel to high, if there is a specified colour for _Output_, _Input_ _Korrostop_, _Temperature_ or _Flow_.
* Bind it to *Telemetry*. Binding to Telemetry means that you can configure your system to set your output for a channel to high, if a specified value for _Output_, _Input_ _Korrostop_, _Temperature_ or _Flow_. is measured.

You can make this decision for every channel in depended.

Binding your external signal to the *Colour Schema* have the benefit, that you have straight forward rules for your colour symbolic. And it is easy to configure. The trash holds for the colour can be configured for the screen and your external signal at [Configuration / Alarm](https://github.com/easymetal/Korrostop4.0-DE/wiki/Handbuch-Konfiguration-Alarm).

If you bind your external signals to *Telemetry* you have more control to the behaviour. But it is a little bit more complex to configure it.

But both alternatives are configured with the same [screen](https://github.com/easymetal/Korrostop4.0-DE/wiki/Handbuch-Konfiguration-PLC). Enter your expression for one or both channels. If the expression is too large for text box, your can split it in to parts. Internal they are connected to one string.

## Expressions

### Color Binding

**Basic example:**

**Possible functions and operators:**

### Telemetry Bonding

**Basic example:**

**Possible functions and operators:**


