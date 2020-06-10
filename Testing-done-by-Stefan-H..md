Since I found out from Travis that the oscillator IC had too much voltage connected to VCC of the oscillator IC, I hooked up the output of the signal generator directly to the clock signal of the oscillator IC. Since my signal generator was compromised in doing that, I plugged in a long thin wire into the input SMA connector of the reciever board, the testing setup looked like this:

![](https://github.com/stangtr/SDR_Project_TravisStefan/blob/master/Images/OscilloscopeImages_StefanH/TestingSetup.jpg)

With the arduino plugged into the oscilloscope USB port for power. Using my car radio, I found serveral AM radio stations I chose to look at 620kHz. To do so I set the signal generator to output a square wave with amplitude of 1.5V and an offset of 1.5V, so there is no negative voltage, at about 4 times the frequency we want to see within 10kHz of the desired frequency. 

![](https://github.com/stangtr/SDR_Project_TravisStefan/blob/master/Images/OscilloscopeImages_StefanH/SigGenOut.jpg)

I then was able to verify that the divide by 4 circuit was working properly, as shown by the picture below.

![](https://github.com/stangtr/SDR_Project_TravisStefan/blob/master/Images/OscilloscopeImages_StefanH/DivideBy4.jpg)
	
Lastly I looked at the output, I found out my op amp IC (LM358DR) was terribly soldered and needed some resoldering. After I fixed that, the output still looked terrible. At this time I am still not sure what is the cause of this. The expected output is two waveforms offset by 90<sup>o</sup>, but instead I just get noise.

![](https://github.com/stangtr/SDR_Project_TravisStefan/blob/master/Images/OscilloscopeImages_StefanH/OutputV2.jpg)