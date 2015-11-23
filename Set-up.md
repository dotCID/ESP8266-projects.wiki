## Software
We are programming the board over USB using the [Arduino IDE](http://www.arduino.cc) because of our familiarity with the language. This is accomplished via the programmer that can be found [on the esp8266 GitHub](https://github.com/esp8266/Arduino).  
We are using this software on Ubuntu Linux 14.04, since our TTL programmer (see below) does not work under Windows versions newer than 7.

### Arduino programmer settings
Most of these are covered by the esp8266 project, but some caused some Google-fu to be needed.  

|Setting | Option used|
|--------|------------|
| Board | "Generic ESP8266 Module" |
| Flash mode| "DIO" |
| Flash frequency| "40MHz"|
| Upload using| "Serial" |
| CPU frequency| "80MHz" |
| Flash size| "512K (64K SPIFFS)"|
| Upload speed| "115200" |
| Port| (dependent on your system configuration)|
| Programmer| "AVRISP mkII"

## Hardware
The currently used board is an ESP-07 breakout board as found on [Dealextreme](http://www.dx.com/p/wi-fi-module-esp-07-esp8266-serial-wireless-with-built-in-antenna-adapter-board-for-arduino-rpi-386077#.VlCyPJf7s_t). The voltage regulator supplied with it was soldered to the board. **If you use the regulator, remove the 0 Ohm resistor that is in the centre of the board!**  
To connect the board to a PC, we are using a [PL2303 USB to TTL device](http://www.dx.com/p/pl2303hx-converter-usb-to-ttl-usb-to-com-cable-module-black-1m-150928#.VlDrsZf7s_s) from Prolific Technology. This cable provides RX and TX at 3.3V, Vcc at 5V and a ground connection to the board.  

The pinout of the ESP-07 is as follows (adapted from [here](https://github.com/esp8266/Arduino/blob/master/doc/boards.md#minimal-hardware-setup-for-bootloading-and-usage) ):  

| PIN   | Resistor 	  | Serial Adapter | Note               |
|-------|-----------------|----------------|--------------------|
| VCC   |                 |  VCC (5V)      | On-board converter |
| GND   | 		  |  GND           |                    |
| TX    | 		  |  RX            |                    |
| RX    | 		  |  TX            |                    |
|GPIO0  | Pull Down (GND) |                | When grounded, enter program mode; Switched between GND and floating  |
|Reset  | Pull Up (3.3V)  |                | When grounded, reset device; button to GND |
|GPIO15 | Pull Down (GND) |                | On-board           |
|CH_PD  | Pull Up (3.3V)  |                | On-board           |

## Basic hookup guide
Following [the esp8226 repository's guide](https://github.com/esp8266/Arduino/blob/master/doc/boards.md#minimal-hardware-setup-for-bootloading-only), our initial testing circuit was the following:

![ESP8266 basic hookup](https://github.com/dotCID/ESP8266-projects/blob/master/docs/img/ESP8266_basicHookup_schem.png)

Keep in mind here that R1, R2 and the voltage regulator (part supplied with kit, different part number than in diagram) are all on our breakout board. The "program mode" switch we used was a toggle switch (GND or floating), while the "reset" switch is a simple pushbutton.

## Programming
Close any open Arduino Serial windows before proceeding.  
The software that allows programming via the Arduino IDE actually flashes new firmware on to the board. In order to be able to do this, **switch the "program mode" switch to the grounded position, and keep it grounded during programming**. Since this might take some time (generally longer than Arduino) we used a toggle switch instead of a button. We recommend testing with the example sketch `File > Examples > ESP8266WiFi > WiFiScan`.   
After programming, open the Arduino Serial window and press the reset button. You should first see some gibberish (this is normal), followed by the WiFi networks the device can detect, looped every 5 seconds.

## Bugs
* The "Blink" sketch for the ESP8266 boards did not work on our board (ESP-07), but the WiFiScan sketch works fine.

## Improvements
* From our research, it seems that using an [3.3V FTDI programmer](https://www.sparkfun.com/products/9873) can activate the program mode and reset switches automatically. This has not been tested but seems to be easier.
* GPIO0 should probably switch between GND and 3.3V for added stability.