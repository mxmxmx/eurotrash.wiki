# next, the atmega. 

You either need an ISP programmer or another arduino board; you can also use the teensy 3.1 to flash the firmware. (also to be found on github. The file is called “eurotrash_serial.ino”). If you have an isp programmer, i assume you know what you’re doing, so here’s how to do it with arduino (in very brief, there’s several tutorials on the web). You’ll also need to install the "U8glib" library -- https://code.google.com/p/u8glib/ (ie put it into your libraries folder)

The ISP header follows the conventions, and the MISO pin (1) is marked with, well, MISO:

![](http://www.kanda.com/images/avr_isp_6way_header.jpg)



**let’s assume you have an arduino nano or equivalent** (ie something w/ an atmega328). You may also need: a 10uF capacitor and a breadboard (unless you have an uno or the like), 

**Steps:**
- Go into the arduino IDE, select your board, and upload the example sketch “arduinoISP” (in file/examples)

- then run jumper wires from/to the respective pins (ISP < > arduino) (the connections can be found arduinoISP.ino file as well):

the connection is as follows:

- MISO  < > MISO (pin 12)
- SCK   < > SCK   (pin 13)
- RESET < > pin 10
- GND   < > GND
- MOSI  < > MOSI (pin 11)


leave VCC unconnected, we’ll power up the module from the psu. Next, put the 10uf cap across the GND and RESET pins of your arduino. Power up the module, and you’re ready to flash the atmega. We do it two steps:

**1) burn a bootloader.** To do so, select a suitable board in tools/boards/ : 'nano' will do (= atmega328p, 16 MHz external). In tools/programmer/ select “arduino as isp”. Then in /tools select “Burn Bootloader”. Your arduino should start to flash its LEDs and burn the bootloader. If you get an error message, check your connections and try again.
**2) Once the bootloader is there**, we can upload the firmware. The procedure is similar. Open the “eurotrash_serial.ino” file; then in files/ click “upload using programmer”. that’ll take a few seconds. 


The display should come to life now. 

(The procedure using a teensy-as-ISP is similar, but the arduinoISP sketch needs to be modified a tiny bit. See http://forum.pjrc.com/threads/23574-Teensy-3-as-AVR-ISP-programmer?p=32030&viewfull=1#post32030 )

[next](https://github.com/mxmxmx/eurotrash/wiki/SD-card)