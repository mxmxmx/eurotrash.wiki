# build it - general notes.


most of this should be straightforward, but watch out for the 0805 parts. it’s easy enough the solder them the wrong way, especially around the op amps; you can follow the values printed on the pcb. one thing to watch out for though: one of the 100 ohms resistors is easily confused with 100K : 

![](https://farm9.staticflickr.com/8594/15722684513_3c11198fc9_z.jpg)

( red circle: 100R; yellow circle: pad to connect optional lm4040-3 to AREF)


**misc:**

- ‘FERR’ is for ferrite;  you can safely replace these with 10R resistors
- the resistors around the op amp (op1662) labelled ‘fb’ (feedback) and ‘grrr’ (ground)-- these determine the gain in the audio output stage. it’s a simple non-inverting amplifier, so V_out =  V_in * (1 + R_fb / R_gr). The pcm5201a puts out roughly a 6VPP signal (2.1 Vrms), so with ca. 1.7x gain you’ll get the usual 10VPP (or as per the BOM:  22k = fb , 33k = grrr).
- the sot-32 parts labelled ‘q1’, ‘q2’ are the npn resistors; the unmarked ones the bat54s diodes.
- 100n or 0.1 == 100n caps
- the two diodes right next to the 2x5 power connector are the SM5817s
- finally, the electrolytic caps should all go onto the bottom side, of course (other than indicated); sometimes fritzing acts a little strange, so i had to move them onto the top. Unless indicated otherwise, they should be 10uF. The only exception to is the 10uf cap underneath the teensy;  this can’t be tall in either direction, so best to use a low profile one, or bend it so that it’ll fit underneath the panel.
- you can ignore the parts labeled “led/pd3” and “LED_R” in the upper left corner.

- the SPI flash is optional. it's somewhat lower latency though, and not expensive, so why not. with the present firmware, the total latency when streaming from microSD is somewhere around ~ 8ms, with flash (shown below) it's roughly ~ 4ms:
 
![](https://farm6.staticflickr.com/5663/20676043082_d84cd93ed4_c.jpg)




[next](https://github.com/mxmxmx/eurotrash/wiki/build-it-(2))