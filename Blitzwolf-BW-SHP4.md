I am using the UK 3pin plug version of this type of device.

This plug has one of these modules in: https://electronics.stackexchange.com/questions/404875/im-trying-to-identify-this-wifi-microcontroller-without-any-luck/404895 . It has an ESP8285 on it, and 11 pins are brought out of the edge of the card where they are soldered onto the main board.

The mainboard contains the following major functional parts:

- 10A @ 140V relay (BJ-SS-105LMF), with a 5v DC coil.
- Blue/Red bi-colour LED
- momentary tactile push button
- 1mOhm sense resistor on the Neutral pin for current sensing.
- [HLW8012](https://github.com/xoseperez/hlw8012) power sensing IC (connected to the 1mOhm resistor above)

The ES8285 module appears to have the following pins available, with apparent uses:

- 3.3v
- Gnd
- RX (button)
- TX (blue LED)
- RST
- ADC
- 04 (current sense - CF | power pulse)
- 05 (current sense - CF1 | current/voltage pulse)
- 12 (current sense - SEL | current 0 /voltage 1)
- 13 (red LED)
- 14 (relay)

Looks like they've packed them all in there.