## Band-Pass Filter (BPF)
I tested the BPF for frequencies from 535 kHz to 1605 kHz (the AM radio frequency range) with a 38.4 mV<sub>p-p</sub> input signal to the board. While I did not actually calculate the drop off or attenuation due to the BPF design, I observed that when comparing the input voltage to the output voltage there was no drop at the middle frequency of 1000 kHz. There was a small amount of drop at the edge frequencies, as this is what happens with a BPF designed around a specific frequency range. There was little to no signal drop in the circuitry after the BPF.

## Voltage Smoothing
I tested the difference in voltage between the “5V” pin of the Arduino and the smoothed output voltage. The Arduino’s “5V” pin had an actual output voltage of about 4.7 volts, while the voltage after the smoothing circuit was at about 4.2 volts. The 4.2 volts on the output was noticeably smoother than the input 4.7 volts when observed on the oscilloscope. One strange thing that I noticed later is that the “3.3V” of the Arduino is connected to pin 1 of the BJT, which I found to be my mistake (discussed in a closed issue) and fixed so that things will connect correctly on the next revision of the PCB when re-routed completely.

I later tested the voltage smoothing circuit after cutting the trace that connected to the "3.3V" pin of the Arduino and found the voltage to be about 4.3 volts. When looking at the signal smoothness, it seemed that the "5V" was smoother than the "4.3V" smoothed signal. This could be due to more issues with the traces for the "4.3V_S" and "3.3V" buses being connected (as discussed in a closed issue).

## Si5351 Oscillator and D Flip-Flop Divide-by-4 Circuit
Since I forgot to add the pull-up resistors in my initial schematic and PCB design, I had to add 2.2 k&#937; resistors from the 3.3 volt source to those pins. Once I had the pull-up resistors in place, I used the test program for controlling the oscillator. I probed “Clk0” and the SCL and SDA pins, but the signal was not what it was supposed to be. I had a strange waveform (shown below) that was identical on most of the pins, and the crystal also didn’t output the 25 MHz that I was expecting. These issues could have been caused by trying to solder the pins for too long and frying the IC as well as a short between two of the legs, which I noticed later.

<sup>*See the picture below of the oscillator waveform as discussed in the above paragraph.</sup>

I was under the impression that the IC was damaged from the previous testing, so my next option was to use the signal generator to output an equivalent Clk0 signal to simulate a functional Si5351 oscillator. This gave mixed results. I used the signal generator to send a signal to the Clk0 line on the board that was 1.44 MHz with a 1.5 volt amplitude and a 1.6 volt offset. After doing several tests, I found that if I removed the jumper that connected the Arduino ground to the board’s ground plane, I got signals from the divide-by-4 D Flip-Flop counter circuit on Q_LO and I_LO that I expected—360kHz on each which is 1.44 MHz divided by 4. This was the only case for which I was able to get proper signals on Q_LO and I_LO, though.

I tested Q_LO and I_LO again later, simulating a 670 kHz Clk0 signal with all of the component ground jumpers connected (aux., Arduino, signal input). I decided to see if there was a difference with the voltage smoother circuit bypass jumper connected and disconnected. I found that if the jumper was disconnected Q_LO was the Clk0 frequency divided by 3 which didn’t make sense. With the jumper connected, Q_LO was the Clk0 frequency divided by 2! This was all very strange and I was confused. I tested I_LO and found that the frequency was always the Clk0 frequency divided by 2, but the amplitude was higher with the jumper connected, which now makes a little more sense as slightly more voltage was supplied with the jumper connected.

<sup>*See below pictures of the Q_LO and I_LO frequencies/waveforms as discussed in the above paragraph.</sup>

After going through all of the work to test the divide-by-4 D Flip-Flop counter circuit as stated above, I checked again to make sure that the pins of the oscillator were not bridged with solder. I found that the SDA and SCL pins were bridged and fixed that as well as moved the other pull-up resistor to the back of the board where it was easier to make a connection. I tried to test the oscillator again, but got nothing out because there was too much load on the Arduino and it shut off the SDA and SCL signals to the Si5351 IC.

### Strange Oscillator Waveform:
[[https://github.com/stangtr/SDR_Project_TravisStefan/blob/master/Images/OscilloscopeImages_TravisS/StrangeOscillatorWaveform.jpg]]

### Q_LO, No Jumper:
[[https://github.com/stangtr/SDR_Project_TravisStefan/blob/master/Images/OscilloscopeImages_TravisS/Q_LO_NoJumper.jpg]]

### Q_LO, With Jumper:
[[https://github.com/stangtr/SDR_Project_TravisStefan/blob/master/Images/OscilloscopeImages_TravisS/Q_LO_withJumper.jpg]]

### I_LO, No Jumper:
[[https://github.com/stangtr/SDR_Project_TravisStefan/blob/master/Images/OscilloscopeImages_TravisS/I_LO_NoJumper.jpg]]

### I_LO, With Jumper:
[[https://github.com/stangtr/SDR_Project_TravisStefan/blob/master/Images/OscilloscopeImages_TravisS/I_LO_WithJumper.jpg]]


## Testing Board Currents and Voltages
Using a multi-meter, I measured all of the currents on the resistors on the board. All of these had very low current running through them—about 0.4 milliamps (mA) or less, even to almost 0. When I tested the current through the transistor it was quite high compared to the other measured current at about 16 mA from the 3.3V pin on the Arduino to pin 1 on the transistor (Yes, they were accidentally hooked directly together. More on that after this.) and the same from the 5V Arduino pin to pin 3 on the transistor. This seemed very high. My professor told me to measure the resistance from the 4.3V smoothing test point to the 3.3V pin on the Arduino and it was 0 ohms, which means that they were directly connected. I noticed this earlier on, but since I followed the connection lines when routing the PCB in KiCad I didn’t think about it too much.

As mentioned above, the 3.3V Arduino pin was connected directly to pin 1 on the transistor. When looking at the schematic, it didn’t make sense that it should be routed that way, as it was connected to a different label and therefore bus line for voltage out of the transistor. This should NOT be connected like this. I made the mistake of creating a power symbol with the name “4.3V_S” for the smoothed voltage after the smoothing circuit, which still had the 3.3V global label. That is why KiCad had me route pin 1 of the transistor to the 3.3V pin of the Arduino. (This issue was addressed in an issue that has been fixed and closed.)

### Board Pictures
[[https://github.com/stangtr/SDR_Project_TravisStefan/blob/master/Images/ReceiverTop_TravisS.jpg]]

[[https://github.com/stangtr/SDR_Project_TravisStefan/blob/master/Images/ReceiverBottom_TravisS.jpg]]