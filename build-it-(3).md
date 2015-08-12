## ignore this if you have a recent version of the pcb.

**substituting the 79L05 regulator**. (optional, rev0 only)

This is used as an offset for the CV inputs. A LM4040-5v, being somewhat less noisy, will result in better ADC performance. 


**Substituting is easy:**

first, snip off the “NC” leg of the LM4040. Then connect the two remaining pins as per the picture below (the middle pin (cathode )goes to ground, the other pin (anode) to the trace leading up the 100n cap; that’s our - 5v); then solder a 500R (ish) resistor across the remaining pad (-12v) and the anode.

![](https://farm9.staticflickr.com/8660/15670036180_fbd6342ce9_b.jpg)

when using the resistor values as indicated on the pcb, using the LM4040-5v will result in an 1.65v offset, or c. 2048 counts on the ADC; ie it’ll work as a bipolar input. If you’d prefer unipolar inputs (might be more suitable for other applications than setting the start pos/end pos in the file player), you have to substitute the four 100k input resistors with 50k (well, 49k9) as follows (or use a LM4040-10) (we’re dealing with the basic inverting op amp configuration):

![](https://farm8.staticflickr.com/7463/15670946740_691b837f1a_c.jpg)

unipolar/bipolar: 
![](https://farm8.staticflickr.com/7557/15671377279_701a17f0af_b.jpg)

[next](https://github.com/mxmxmx/eurotrash/wiki/build-it-(4))

