
# populating the board.

solder the ICs first, followed by resistors, caps, regulator etc; then the through hole parts. **don’t attempt to push the ISP header into the holes**, they’re too small, as i had to route some traces in between; just solder it onto the pads. the electrolytic caps, as noted, ideally should go on the bottom side (as pictured below - the exception is the centre of the teensy. this will have to be bent, unless you have one that's small enough).


here’s an image for guidance (with and without the teensy) -- note the 'precision' sockets for teensy:

![](https://farm8.staticflickr.com/7495/15670006080_5db096fcaf_h.jpg)

![](https://farm8.staticflickr.com/7503/15799324560_f8e384819a_b.jpg)


with teensy attached. note the orientation! the usb socket is facing toward the bottom of the module:

![](https://farm9.staticflickr.com/8563/15671537107_723369acbe_b.jpg)


a few parts go on the top side of the board: the inductor ("L"), the ADP150, and 2-3 caps and resistors. also two more bat54s diodes (on the right hand side of the board). the **10uF cap right above the ADP150** also might go on the top side, if subminiature enough. otherwise you can bend it to lie flat, so that it'll fit underneath the panel:

![](https://farm8.staticflickr.com/7578/15956713192_d669ec0189_z.jpg)

**the spi flash.**
If you use it, you’ll note the footprint is somewhat too small. Fortunately, those winbond ICs have fairly large pins, which can be bent to make things fit. For the parts labelled ‘FERR’, as mentioned you can use 10R or so resistors. at this point, nothing in the pjrc audio API supports it (yet), so no need to worry now. you can always install it later. (**if** your oled is removable)

[next](https://github.com/mxmxmx/eurotrash/wiki/build-it-(3))


