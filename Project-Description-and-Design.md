## Project Description



## Block Diagram
[[https://github.com/stangtr/SDR_Project_TravisStefan/blob/master/Images/BlockDiagram.png]]

The signal first goes through an external USB sound card with a standard auxiliary 3-pole microphone input before going to the computer.

The control section is composed of the Arduino communicating with Quisk through the computer for tuning the oscillator to the correct frequency.


## Schematic and Design Choices
[[https://github.com/stangtr/SDR_Project_TravisStefan/blob/master/Images/NewReceiver.png]]

### Voltage Smoothing:
Using a transistor, resistor, and a capacitor we can mimic a super capacitor (with slight voltage drop) so that the input voltage is less noisy. This will be a more stable supply voltage for the op amps which results in a cleaner, more even output signal.

### Instrumentation Amplifiers
The reason we used instrumentation amplifiers because they have a low input current draw which doesn't attenuate the input signal. This means that we can have a smaller input signal from the antenna, which is ideal for using an antenna to pick up a signal to input to the board.

### Multiplexer
The multiplexer needs to be able to switch fast enough (your highest frequency divided by 4). It also need to be able to work as a de-multiplexer. Generally, this means that you need a multiplexer with analog instead of digital switching. The multiplexer switching is controlled by the output signals of the D Flip-Flop divide-by-4 circuit.

### D Flip-Flop Divide-by-4 Circuit

