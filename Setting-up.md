## Software
We are programming the board over USB using the [Arduino IDE](http://www.arduino.cc) because of our familiarity with the language. This is accomplished via the programmer that can be found [on the esp8266 GitHub](https://github.com/esp8266/Arduino). 

We are using this software on Ubuntu Linux 14.04, since our TTL programmer (see below) does not work under Windows versions newer than 7.

### Arduino programmer settings
Most of these are covered by the esp8266 project, but some caused some Google-fu to be needed.
* Board: "Generic ESP8266 Module"
* Flash mode: "DIO"
* Flash frequency: "40MHz"
* Upload using: "Serial"
* CPU frequency: "80MHz"
* Flash size: "512K (64K SPIFFS)"
* Upload speed: "115200"
* Port: (dependent on your system configuration)
* Programmer: "AVRISP mkII"

## Hardware
The currently used board is an ESP-07 breakout board as found on [Dealextreme](http://www.dx.com/p/wi-fi-module-esp-07-esp8266-serial-wireless-with-built-in-antenna-adapter-board-for-arduino-rpi-386077#.VlCyPJf7s_t). The voltage regulator supplied with it was soldered to the board. **If you use the regulator, remove the 0 Ohm resistor that is in the centre of the board!**

To connect the board to a PC, we are using a [PL2303 USB to TTL device]() from Prolific Technology. This cable provides RX and TX at 3.3V, Vcc at 5V and a ground connection to the board.

## Basic hookup guide
Following [the esp8226 repository's guide](https://github.com/esp8266/Arduino/blob/master/doc/boards.md#minimal-hardware-setup-for-bootloading-only), our initial testing circuit was the following:

![ESP8266 basic hookup](https://github.com/dotCID/ESP8266-projects/blob/master/docs/img/ESP8266_basicHookup_schem.png)

Keep in mind here that R1, R2 and the voltage regulator (part supplied with kit, different part number than in diagram) are all on our breakout board.