
- the module supports use of a 16 MB serial flash memory IC, specifically Winbond W25Q128FV (unfortunately, these are wide body SOIC whereas REV 0 boards used a regular SOIC-8 footprint. that's fixed now; however, they can be soldered no problem even onto the somewhat incorrect footprint ... you just have to bend over the legs a little bit, ie bend them towards the body of the IC. easy). as for the parts called "FER", using ~ 10-100R resistors will do. you can also use 0805 ferrites.

- to use it, we use two additional libraries: SerialFlash and 
play_serial_raw -- also see the [firmware](https://github.com/mxmxmx/eurotrash/wiki/firmware) page. the firmware tries to use the flash by default; it if can't detect one, it'll disable the second bank.

# **getting files onto the spi flash presently works like so** (remember it's only 16MB):  

- 0) if you've used the flash before (with older firmware) or use it for the first time, erase it first. atm, you can do that by using EraseEverything.ino, which comes with SerialFlash: open the arduino IDE, go to examples>SerialFlash>EraseEverything. next, make sure line #6 matches your board: 

`//#define REV1  // uncomment if using rev 1 boards` 

- compile and upload to the board; open the serial monitor. you should see a few messages coming up telling you the flash is being erased. once done (that'll take a while), upload the eurotrash_flash firmware again.

- 1) now prepare some files. these should be 16 bit 44.1kHz mono **with no header**, filenames should be 8.3 (ie max 8 characters + the filetype) and end in .RAW. easiest to use say audacity and export to RAW. (file > export > format: other uncompressed files. options: RAW (header-less), Encoding: Signed 16 bit PCM).

- 2) copy those RAW files onto the SD card next to the .wav files (ie into the top/root directory). slip the SD card back into the module.

- 3) final step: hold the right encoder button down when powering up the module. if all went well, on the display you should see a message saying `Flash ok` followed by `Files ok`; it'll then start `Flashing`, which will take a little while; once done it should report `A-ok` and return to the regular file select mode.

- 4) in actual use, the module starts up using the SD/wav bank by default; to enter the flash bank, simply long press the encoders. ie left for left channel, right for right channel. to return to SD, long-press again, etc.




