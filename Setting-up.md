## Software
We are programming the board over USB using the [Arduino IDE](http://www.arduino.cc) because of our familiarity with the language. This is accomplished via the programmer that can be found [on the esp8266 GitHub](https://github.com/esp8266/Arduino). We are using this software on Ubuntu Linux 14.04, since our TTL programmer (see below) does not work under Windows versions newer than 7.

## Hardware
The currently used board is an ESP-07 breakout board as found on [Dealextreme](http://www.dx.com/p/wi-fi-module-esp-07-esp8266-serial-wireless-with-built-in-antenna-adapter-board-for-arduino-rpi-386077#.VlCyPJf7s_t).
To connect the board to a PC, we are using a [PL2303 USB to TTL device]() from Prolific Technology.

## Hookup guide
Following [the ESP8226 repository's guide](https://github.com/esp8266/Arduino/blob/master/doc/boards.md#minimal-hardware-setup-for-bootloading-only), our initial testing circuit was the following (keeping in mind that the GPIO15 and CH_PD resistors are on the breakout board):
!TODO: INSERT DIAGRAM HERE