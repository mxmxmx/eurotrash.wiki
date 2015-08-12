# Final step:  The SD card. 

- use a **class 10 card**. 

- format can be either Fat16 or Fat32. 

- put some .wav files into its top level directory. the file limit is 128 files (can be changed in the firmware), everything else will be ignored.

- presently, the file requirements/restrictions are: **16 bit, 44.1KHz stereo or mono**; if stereo, the left channel will be panned hard left; the right channel hard right. so use of mono files is preferred. file **names should comply to the 8.3 standard**, meaning they shouldn’t have names containing more than 8 characters (excluding the '.wav' extension). typically, you'd also want to normalize your files. 

- put the SD card into the socket. Power up the board. when powering up, eurotrash searches through the SD root directory for valid .wav files. if everything went ok, you should see the first file name appear on the display (in the order they were put onto the SD card).  

- **before you can use the thing, you have to calibrate the CV inputs.** see [here](https://github.com/mxmxmx/eurotrash/wiki/test)


==================================

- **there were reports (well, one report) that certain .wav editors generate file headers that are incompatible with the current API.** in this case, you'll see the track name on the display, but the file won't play. in case of doubt, use audacity to generate/re-export your wav files, which is known to work.

[next](https://github.com/mxmxmx/eurotrash/wiki/test)

