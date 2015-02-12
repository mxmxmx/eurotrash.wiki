# basics:

eurotrash is a fairly simple incarnation of the pjrc ‘audio adapter’ (https://www.pjrc.com/store/teensy3_audio.html) as a eurorack module, fully compatible with the pjrc audio API (https://github.com/PaulStoffregen/Audio). 

As far as usage of the API is concerned, **the only differences pertain to the (somewhat better) codec being used - PCM5102a** not SGTL5000 (or WM8731) – the PCM5102a doesn’t need to be initialised, so you can safely ignore any code relating to the SGTL5000 part (as does the eurotrash example firmware); the only difference in pin usage concerns the spi flash IC which can be installed, its chip select is pin 13 (rev0) resp pin 15 (rev1) on the eurotrash (pin 6 on the official audio shield). 

The remaining circuitry mainly consists in what’s required to turn this into a eurorack module; being a digital module, that’s all fairly boring and generic (more info below). pin usage is as follows:

- digital inputs:		pins 0, 2

- CV inputs: 			pins A2, A3 (ADC0/ADC1)*; and A4, A5 (ADC0)

- digital outputs (eof):	pins 20, 21

- encoder left:		        pins 4, 3 (switch: 5)	
	
- encoder right: 		pins 8, 6 (switch: 15 (rev0), 13 (rev1))

- (*) either A2 or A3 might be used, alternatively, as a not-so-hifi DC coupled-audio input; the signal is centred at ~1.65 V. currently the AudioInputAnalog objects doesn't work for ADC1 (yet), however. 
 
![](https://farm8.staticflickr.com/7556/15847752621_464320a658_b.jpg)

(panel courtesy of DSC)

[next](https://github.com/mxmxmx/eurotrash/wiki/build-it-(1))