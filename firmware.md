#testing/firmware:

- once having populated the board, plug it in,without the teensy; if nothing blows, we can proceed to flashing the firmware onto the atmega and teensy. If you want to test whether you get the right voltages, **here’s a few points you want to test**:

- right after the ADP150 (at the inductor ‘L’, for instance), you should see 3v3; at teensy VIN, you should see 5v; at the test point labelled 3v3, you should see 3v3, too; you should also see  - 5v coming out of the 79L05 resp. LM4040-5


- **first, let’s test the codec is working though.** If you don’t have it already, you need to install arduino/teensyduino (https://www.pjrc.com/teensy/teensyduino.html). Make sure you install the latest version as well as the Audio API (you’ll be prompted on install to choose from several available libraries). You can also get it from github (linked above). Download the zip, unzip it and move into your arduino/libraries folder.

- Once installed, open the arduino IDE, and open the “SamplePlayer” example; plug in the teensy, and load the sketch onto the teensy. -- you have to select “Teensy 3.1” in the Tools/Boards tab first. After the upload is completed, plug in  patch-cables  into the L and R outs; press the left encoder, you should hear sound on both outputs (a cash register type sound). if not, something isn't quite right. check the DAC first -- any bridges? the op amp -- forgot to solder a pin? resistors around the op amp: wrongly orientated?

- in real life, we can’t use the official pjrc audio API (yet) unfortunately, because it doesn’t support everything we need. From the eurotrash github, you have to replace play_sd_wav.cpp and play_sd_wav.h in the Audio library folder (in your arduino libraries folder); you also need the encoder library called rotaryplus. This goes into the arduino/libraries folder as well.

- You should now be able to compile + upload the eurotrash sketch. 



[next](https://github.com/mxmxmx/eurotrash/wiki/atmega)
