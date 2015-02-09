
- the module supports use of a 16 MB serial flash memory IC, specifically Winbond W25Q128FV (unfortunately, these are wide body SOIC whereas REV 0 boards used a regular SOIC-8 footprint. that's fixed now; however, they can be soldered no problem even onto the somewhat incorrect footprint ... you just have to bend over the legs a little bit, ie bend them towards the body of the IC. easy). as for the parts called "FER", using ~ 10-100R resistors will do. you can also use 0805 ferrites.

- as for the firmware, you'll need two additional libraries for it to compile: [PlayRawFlash13](https://github.com/mxmxmx/eurotrash/tree/master/soft/libraries/PlayRawFlash_13) and [flash_spi](https://github.com/mxmxmx/eurotrash/tree/master/soft/libraries/Audio).

- getting files onto the spi flash presently works like so: in the ['utility' folder](https://github.com/mxmxmx/eurotrash/tree/master/soft/utility), there's a file called wav2raw.c . put it in some folder and compile it using  `gcc -O2 -Wall -o wav2raw wav2raw.c` (on OSX / linux). 

- next, move your wav files to that folder, cd into that folder and simply run `/path/to/folder/wav2raw` in your terminal -- that'll convert all the wav files in that folder to u-law format files (44100 Hz) with the correct headers, extension is RAW. alternatively, run `/path/to/folder/wav2raw -16` to get regular 16 bit PCM, 44100 Hz files.

- copy those RAW files onto the SD card. that is, on the card, create in new folder called `SERFLASH` and put them there. **remember there's only 16MB on the flash, flashing will *fail* if exceeding that.**  slip the SD card back into the module.

- final step: hold the right encoder button down when powering up the module. if all went well, on the display you should see a message saying `Flash ok` followed by `Files ok`; it'll then erase the chip saying `... ERASE`; next it'll flash the files (`Flashing`); once done, it'll hopefully report `Files ok` and return to the regular file select mode.

- **in use, atm, rev0 boards can use only either memory: SD or flash; i hope to provide a fix for this soon.** to enter flash mode, push the right encoder when powering up the module. rev1 boards can use both modes simultaneously and switch between them, to enter the flash bank, simply long press the encoders. ie left for left channel, right for right channel.



