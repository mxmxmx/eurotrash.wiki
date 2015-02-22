# finally. 

- prepare the teensy: **you have to cut one trace**:


![](http://www.teensypi.com/wp-content/gallery/teensy3-0/teensy3_0cut.png)

- rev1 only: **you also have to remove the LED** (ie, the one connected to pin 13). snip it off with the tip of your iron.

- now that the board is fully populated, power it up (best without the teensy); if nothing blows, we can proceed to flashing the firmware onto the atmega and teensy. If you want to test whether you get the right voltages, **here’s a few points you want to test**:

- right after the ADP150 (at the inductor ‘L’, for instance), you should see 3v3; at teensy VIN, you should see 5v; at the test point labelled 3v3, you should see 3v3, too; you should also see  - 5v coming out of the 79L05 resp. LM4040-5

[next](https://github.com/mxmxmx/eurotrash/wiki/firmware)

