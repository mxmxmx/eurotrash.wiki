# Final step:  The SD card. 

- Best to use a **class 10 card**; upload some wav files. Presently, the restrictions are **16 bit, 44.1KHz stereo or mono**; if stereo,  the left channel will be panned hard left; and vice versa. file **names should comply to the 8.3 standard**, meaning they shouldn’t have names containing more than 8 characters (excluding the '.wav' extension). typically, you'd also want to normalize your files. **there were reports that certain .wav editors generate file headers that are incompatible with the current API.** in this case, you'll see the track name on the display, but the file won't play. in case of doubt, use audacity to generate/re-export your wav files, which is known to work.

- format can be either Fat16 or Fat32

- Put it into the socket. Power up the board. You should see the first file name appear on the display (in the order they were put onto the SD card).

- done.

[next](https://github.com/mxmxmx/eurotrash/wiki/test)

