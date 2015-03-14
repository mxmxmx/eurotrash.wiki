#firmware:

- **first, let’s test the codec is working.** (the following steps assume you have cut the Vusb trace on the teensy board - see previous page).

- 1) If you don’t have it already, you need to install the [Arduino software (1.6.1)](http://arduino.cc/en/Main/Software) as well as **teensyduino** 1.21 beta10 (or higher) (https://forum.pjrc.com/threads/27740-Arduino-1-6-0-any-plans-to-support-it?p=67632&viewfull=1#post67632). (NB: this is currently somewhat in a state of flux). Make sure you install the latest version as well as the Audio library (you’ll be prompted on install to choose from several available libraries). You can also get it from [github](https://github.com/PaulStoffregen/Audio) (recommended). in that case, download the zip (bottom right of the page), unzip it, and rename the folder: it should be called 'Audio' (rather than 'Audio-master'). next, move the folder into the arduino/libraries folder. (see [here](http://arduino.cc/en/Guide/Libraries) for further instructions)

- 2) Once installed, open the arduino IDE, and open the “SamplePlayer” example (in the File>Examples>Audio tab). (or use File > Examples > Audio > Synthesis > PlaySynthMusic. either will do). now plug the micro usb cable into the teensy, power up the module - on osx, a message will pop up saying "a network interface device has been detected" -, and load the sketch onto the teensy. in order to do this, **you have to select “Teensy 3.1” in the Tools>Boards tab**. also select "CPU Speed: "96MHz (overclocked)"". then push the compile/verify button (on the far left); the sketch should compile. now upload the sketch to the board (counting from the left, that's the second menu button). After the upload is completed, plug in patch-cables into both the L and R outputs; press the left encoder, you should hear sound on both outputs (a cash register type sound or, if using PlaySynthMusic, some silly melody). if not, something isn't quite right. check the DAC first -- any bridges? the op amp -- forgot to solder a pin? resistors around the op amp: wrongly orientated?

- 3) in real life, we can’t use the official pjrc audio API (yet) unfortunately, because it doesn’t support everything we need. From the eurotrash github, download the [zip](https://github.com/mxmxmx/eurotrash/archive/master.zip) and unzip it, say onto your desktop. go to the ~./eurotrash/soft/libraries folder. there's several folders in there, 'Audio' and a few others (ie these [libraries.](https://github.com/mxmxmx/eurotrash/tree/master/soft/libraries)).

- 4) move RotaryPlus into your Arduino/libraries folder, as above (see step 1); also move PlayRawFlash_13 (for rev0) or PlayRawFlash_15 (for rev1) into the libraries folder.

- 5) next, enter the ~./eurotrash/soft/libraries/Audio folder. there's two files called play_sd_wav.cpp and play_sd_wav.h (ignore the others, for the time being). you have to copy them into your **Audio library folder**, that is replace the two existing play_sd_wav files in that folder (ie the one you just put in your arduino libraries folder (in step 1)); 

- 6)  close and restart the Arduino app. from within the app, open the eurotrash_rev0.ino resp. eurotrash_rev1.ino sketch located in ~./eurotrash/soft/eurotrash/. things should look somewhat like so:

![](https://farm8.staticflickr.com/7323/16352278971_4ae027d91d_b.jpg)

- **NB: atm (until i / someone fixes SPIFIFO.h), use the rev1 sketch even with rev0 boards. just comment out the `#define REV1` at the very top and change `#include <play_rawflash15.h>` to `#include <play_rawflash13.h>`)**

- 7) You should now be able to compile + upload the eurotrash firmware. again,  **make sure you have selected “Teensy 3.1” in the Tools>Boards tab**. also select "CPU Speed: "96Mhz optimized (overclocked)"" (in Tools>CPU Speed). (see step 2). **or better yet, use "120MHz optimized (overclocked)"**. To do this, you have to edit /Applications/Arduino.app/Contents/Java/hardware/teensy/avr/boards.txt (if on OSX). just find the line where it says 120MHz and remove the # characters: `teensy31.menu.speed.120opt=120 MHz optimized (overclock)`. 
while you're at it, you may also want to change the optimization flag to -O2:
`teensy31.menu.speed.120opt.build.flags.optimize=-O2`




[next](https://github.com/mxmxmx/eurotrash/wiki/atmega)