
#rundown of the basic firmware + [basic] customizations

- there's three menu pages per channel, they're fully independent: `L >` (resp. `R > `) = file select, `0 >` = start pos, and `eof >` = end of file/end pos. in the file menu, turn the encoder to go through the list of files (it'll wrap around when you reach the end). click to select. you'll see a little dot indicating the selected file. 

- pushing again will take you to the "start pos" page, otherwise (ie by just turning the encoder) the "file" page remains active. pushing again will take you to the "end pos" page. pushing again, you're back in the file select menu. etc. (i've decided against displaying the CV on the display, that's mostly just confusing.)

- start pos/end pos have a resolution of "100"; that's relative to file-size, ie the larger the chosen file, the more coarse grained the resolution. you can change that by modifying line 19 in menu.ino: `const uint8_t CTRL_RESOLUTION = 100;` larger values = more resolution = more turning knobs.

- **volume**: if the output is too loud or too quiet, you can adjust the volume by adjusting the line (18 in menu.ino) where it says: `float DEFAULT_GAIN = 0.6;` applicable values are in the range: 0.0 - 1.0; a menu page for "volume" could be added easily, but the trade off (more encoder pushing) didn't seem worth it.

- other things you might want to change/experiment with: lines 128, 129 in eurotrash.ino determine the fade out/fade in time:

`const uint8_t  FADE_IN  = 20;   // fade in  (adjust to your liking)`

`const uint16_t FADE_OUT = 200;  // fade out (ditto)` 

- that's in ms. lowering these values will (as the name indicates) make the files fade in and fade out in less time (and v.v.). note the way a 'channel' works (to ensure seamless looping) is to alternate instances of the same file, ping pong style. ie, say you clock the left channel: it'll play file X each time it receives a trigger, it doesn't do play/stop/play/stop/etc but fadein instance A / fadeout instance B / fadein instance B / fadeout instance A / etc 


here's a little picture: 

![](https://farm4.staticflickr.com/3944/15407593758_fe0de0587b_z.jpg)


##display

- i've kept things as simple/primitive as possible, so this should be easy to change. the way it basically works, is the teensy sends a command character followed by the message; the atmega parses it and adds whatever the case may be: L/R/EOF/etc. if you want to add pages, it wouldn't be difficult to expand on the scheme. take a look at menu.ino and eurotrash_serial_ino. as it stands, the message length is 9 characters, reflecting the file name convention (8 + 1, the little dot). the remainders are filled in by the atmega. that could be changed, of course, too. 



