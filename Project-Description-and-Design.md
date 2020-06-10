## Project Description

The main design focus for this receiver board is to take a signal into an antenna, throw it through a band pass filter, then a mixer with a local oscillator frequency to translate the incoming frequencies down to the 0Hz to 96kHz frequency range to be picked up by the sound card and processed by Quisk.


## Block Diagram
[[https://github.com/stangtr/SDR_Project_TravisStefan/blob/master/Images/BlockDiagram.png]]

The signal first goes through an external USB sound card with a standard auxiliary 3-pole microphone (stereo) input before going to the computer.

The control section is composed of the Arduino communicating with Quisk through the computer for tuning the oscillator to the correct frequency.


## Schematic and Design Choices
[[https://github.com/stangtr/SDR_Project_TravisStefan/blob/master/Images/NewReceiver.png]]

### Band-Pass Filter
We chose to use a third-order series-first band-pass filter (BPF) instead of a parallel-first BPF since the parallel-first BPF is more complicated for offsetting the input signal. The series-first BPF doesn't affect the input signal, so the only thing to do before the signal enters the demultiplexer is to offset it.

We designed the BPF to let only the AM radio band to pass through. The actual cutoff frequencies were 460 kHz and 1800 kHz. It follows a series-first third-order Butterworth design.

### Voltage Smoothing:
Using a transistor, resistor, and a capacitor we can mimic a super capacitor (with slight voltage drop) so that the input voltage is less noisy. This will be a more stable supply voltage for the op amps which results in a cleaner, more even output signal.

### Instrumentation Amplifiers
The reason we used instrumentation amplifiers because they have a low input current draw which doesn't attenuate the input signal. This means that we can have a smaller input signal from the antenna, which is ideal for using an antenna to pick up a signal to input to the board.

According to our LTSpice simulation, the gain is 281.

The gain for the instrumentation amplifiers is controlled by a single resistor which is easy to change out if need be, since it is a through-hole part.

### Active Low-Pass Filter (Op Amp)
This cuts off any frequencies that are above the frequency supported by our sound card.

### Multiplexer
The multiplexer needs to be able to switch fast enough. It also need to be able to work as a demultiplexer, which is how it is wired in this project. Generally, this means that you need a multiplexer with analog instead of digital switching. The multiplexer switching is controlled by the output signals of the D Flip-Flop divide-by-4 circuit, I_LO and Q_LO. The oscillator, D Flip-Flops, and multiplexer all work together as a Tayloe Mixer.

### D Flip-Flop Divide-by-4 Circuit
This circuit is a Johnson counter that divides the output clock signal of the Si5351 oscillator. The outputs I_LO and Q_LO on the schematic connect to 1Q and *2Q, respectively. These signals control the demultiplexer switching as stated above.

### Si5351 Oscillator and Crystal
This oscillator is one of the cheaper oscillators available and can use an inexpensive crystal of 25 or 27 MHz (ideally with a load capacitance of less than 12pF). It is controlled by the Arduino to send out an appropriate signal when tuning to the desired signal using Quisk.

### Reference Voltages
Ref_2.5 is the reference voltage for the instrumentation amplifiers (aka, offset for the input signal).

GND_2.5 is the offset for the signal going into the multiplexer.
