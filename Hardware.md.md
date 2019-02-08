# Hardware and wiring

The following hardware has been used for development and test:

* [Taranis X9D Plus](https://www.frsky-rc.com/product/taranis-x9d-plus-2/) transmitter
* [FrSky X8R](https://www.frsky-rc.com/product/x8r/) receiver
* [NVIDIA Jetson TX1 + development kit](https://developer.nvidia.com/embedded/buy/jetson-tx1-devkit-se)
* Level-shifter and signal inverter (see below):
	* [IRLML2502](https://www.infineon.com/cms/en/product/power/mosfet/20v-300v-n-channel-power-mosfet/20v-30v-n-channel-power-mosfet/irlml2502/) N-channel MOSFET
	* 1 kΩ generic resistor

## Signal inversion and 3.3 V level shifting

The SBUS – for some reason – uses _inverted signals_ compared to normal UART. So it is idle low instead of idle high. So we need to invert the signal from the receiver before connecting to the computer.

Also, the receiver outputs 5 V while the TX1's UART ports are 3.3 V only. 

Fortunately, it is easy to perform both signal inversion _and_ level-shifting with just a simple logic-level N-channel MOSFET and a resistor. The circuit is as follows:

![Level-shifting and inversion](http://jenswilly.dk/wp-content/uploads/2019/02/lvlshift_inversion.png)

**NOTE:** the GND must be connected to both the computer's GND _and_ the receiver's GND.

## UART connections

Since we're not sending anything on the SBUS, only two signals need to be connected:

1. SBUS signal wire (level-shifted and inverted, mind) → computer UART RX
2. GND → computer UART GND

On the Jetson TX1 developer kit carrier board, use connector **J17** (six-pin header next to the power-on button) – refer to the "NVIDIA Jetson TX1/TX2 Developer Kit Carrier Board" document for more info – the pinout is as follows (pin 1 is nearest the board edge):

Pin | Function | Connection
----|----|----
1 | GND | → receiver GND
2 | RTS# | -
3 | - | -
4 | RX | → level-shifter and signal inverter → receiver SBUS signal
5 | TX | -
6 | CTS# | -

The **J17** connector is connected to **UART 1** which by default is mapped to **/dev/ttyTHS2**.

