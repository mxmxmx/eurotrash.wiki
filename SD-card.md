# Final step:  The SD card. 

- Best to use a **class 10 card**; upload some wav files. Presently, the restrictions are 16 bit, 44.1KHz stereo; file **names should comply to the 8.3 standard**, meaning they shouldn’t have names containing more than 8 characters (excluding the “.wav’ extension). 

- Put it into the socket. Power up the board. You should see the first file name appear on the display (in the order they were put onto the SD card).

- done.


##rundown of the basic firmware + [basic] customizations

- there's three menu pages per channel, they're fully independent: `L >` (resp. `R > `) = file select, `0 >` = start pos, and `eof >` = end of file/end pos. in the file menu, turn the encoder to go through the list of files (it'll wrap around when you reach the end). click to select. you'll see a little dot indicating the selected file. 
- pushing again will take you to the "start pos" page, otherwise (ie by just turning the encoder) the "file" page remains active. pushing again will take you to the "end pos" page. pushing again, you're back in the file select menu. etc. (i've decided against displaying the CV on the display, that's mostly just confusing.)
- start pos/end pos have a resolution of "100"; that's relative to file-size, ie the larger the chosen file, the more coarse grained the resolution. you can change that by modifying line 19 in menu.ino: `const uint8_t CTRL_RESOLUTION = 100;` larger values = more resolution = more turning knobs.
- other things you might want to change/experiment with: lines 128, 129 in eurotrash.ino determine the fade out/fade in time:

`const uint8_t  FADE_IN  = 20;   // fade in  (adjust to your liking)`

`const uint16_t FADE_OUT = 200;  // fade out (ditto)` 

- that's in ms. lowering these values will (as the name indicates) make the files fade in and fade out in less time (and v.v.). note the way a 'channel' works (to ensure seamless looping) is to alternate instances of the same file, ping pong style. ie, say you clock the left channel: it'll play file X each time it receives a trigger, it doesn't do play/stop/play/stop/etc but fadein instance A / fadeout instance B / fadein instance B / fadeout instance A / etc 



![](https://farm4.staticflickr.com/3944/15407593758_fe0de0587b_b.jpg)