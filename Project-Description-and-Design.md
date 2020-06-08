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
