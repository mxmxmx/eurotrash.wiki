# testing/troubleshooting

- we've already tested the DAC; let's proceed to the remaining I/O. the following steps assume the firmware is running on the device.

###CV inputs:

- before everything else, calibrate the CV offset. files won't play properly otherwise. calibration is easy: with **nothing** patched into the CV inputs, power up the module **while holding the left encoder pushed down**. on the display you should first see `L > 0` and (after a second or so) something like: `L > 2047` (unlikely you'll see the exact figure) but unless it's off by more than, say, 50 counts, you're fine. `R > save?`: push the **right** encoder to save; `R > OK`. push the left encoder once more to exit the menu. power cycle the module.

- if you don't see a number 2047 +/- 50, something's not right. check the solder joints on the TL074 op amp and, if using the LM4040, whether you soldered it correctly (can you see -5V at the anode?). to further identify what/where things go wrong, in the code/arduino IDE, uncomment lines 270-275 in eurotrash.ino, ie the stuff beginning with

 `if (!ADC_cycle) Serial.println(" ||| ");` . upload the sketch again; open the serial monitor. what you **should** see is four streams of values approx. 2047. a value might flip every now and then, but not much. if some value is seriously off or fluctuating wildly, that'll be the issue. identify which ADC pin is off (the pins in question are: 16-19 or A2-A5 -- see [here](https://www.pjrc.com/teensy/pinout.html)); then trace from there (ie the misbehaving pin) to the TL074 op amp etc.

###encoders:

- rotate the left encoder: you should be able to change the file name display in the top line (assuming you have valid files on your SD card); ditto for the right encoder (bottom line). pushing the encoders should allow you change the files (a little dot will show up to indicate the active file); pushing on the active file should make the next menu page appear (start pos); etc. if you can't see any files though there are valid files (wav, name with max. 8 characters) on the card, check everything is ok with your SD card socket. 

###clock inputs:

- patch a clock signal into the left clock input. it should trigger the file. ditto for the right channel input. if not, first thing to check out are your wav files: are their names displayed correctly, but nothing is playing? if so, your headers might be a bit funny ( =  incompatible with the API). try re-exporting the files with audacity (which is 0$ and known to work); next thing to check are the npn transistors.

###clock outputs:

- patch the clock outputs into some clockable module, eg. an ADRS. then patch a clock into the left input. ideally choose a short file and clock it **once** (at any rate, make sure you don't retrigger it before it's not ended). when the file has finished playing, you should see a trigger at the EOF output. repeat for the right channel. check the LM358 and surrounding resistors if that isn't working. **NOTE that presently the EOF clock signal is sent only if the file actually has played until it reached the stop position**; if it's retriggered before that, no clock is put out. if you dislike the behaviour, it'll be easy to change in the firmware. 

###changing CV inputs to clock inputs:

- if you're willing to sacrifice the CV inputs, it's possible to change any or all the CV inputs to a digital input by just changing one resistor value. if you don't like it, you can always change it back again: recall that the CV inputs are inverting op amps, offset to half the ADC range (see the little schematic [here](https://github.com/mxmxmx/eurotrash/wiki/build-it-(3))). as explained there, if you replace the 100k with a 49k9 resistor, the offset will equal 3v3, ie cover the entire range; ie the input is effectively pulled high and can be used as a digital input (it's an inverting op amp). the teensy should be able to pull off playing the 6 files (i haven't tried this myself); but the eurotrash firmware itself probably won't scale (it's streaming two files per channel, which would mean streaming 12) and it'll be needlessly complicated for just triggering files. Obviously, too, those 6 files would have to be mixed down to stereo.


[next](https://github.com/mxmxmx/eurotrash/wiki/soft)