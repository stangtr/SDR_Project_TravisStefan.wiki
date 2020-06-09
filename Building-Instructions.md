# Software installation
To get the board working you will need a few pieces of software:

Python: https://www.python.org/download/releases/3.0/

Quisk: https://pypi.org/project/quisk/

The arduino will need to be flashed with the files found inside the openradio_quisk directory (inside "ArduinoCode") in the repository.

Optionally if you want to mess around with the schematic and pcb or the simulations install the following software.

### Schematic and PCB:

KiCad: https://kicad-pcb.org/

### Simulations:

LTSpice: https://www.analog.com/en/design-center/design-tools-and-calculators/ltspice-simulator.html

# Board Bring Up and Testing

1. Download test program for frequency control with Arduino
2. Test Arduino controls (using testing program)
    1.  Flash program first
    2.  Make sure IDE is working
3. Understand oscilloscope operation
4. Test USB soundcard mic input
5. Figure out number of turns on toroids for inductors
     1. For 6.2uH: 39 turns using T50-6,  45 turns using T37-6
     2. For 5.1uH: 36 turns using T50-6,  41 turns using T37-6


        1. Test for shorts after adding each component! (power to ground)
        2. Test component current draws as adding things.
6. Solder Attenuator
    1. Test attenuator capabilities
    2. Different attenuation steps (how accurate is the attenuation?)
    3. 50 ohm load on output (figure out how to attach)
7. Figure out how to solder surface mount parts (capacitors for bandpass)
8. Solder SMA connector
9. Wind wire on BPF inductor toroids
10. Solder bandpass filter
    1. Test BPF (50 ohm resistor on output)
    2. Test GND_2.5 (is the offset half of 4.3V approx.?)
11. Solder Arduino headers
12. Solder 4.3V smoothing components
    1. Test smoothing capabilities (little or no wave on output voltage?)
    2. 50 ohm resistor on output for load
13. Solder ICs and transistor (Be mindful of orientation!)
    1. Solder oscillator
        1. Test operation/communication with Arduino
    2. Solder D flip flop IC
        1. Test outputs for I_LO and Q_LO (output frequency divided by 4 of set oscillator frequency?)
    3. Solder mux (mixer)
        1. Test outputs for phase differences (0, 90, 180, 270)
        2. Input a signal into BPF to test
    4. Solder amps (instrumentation and op)
        1. Test outputs (gain similar to simulation?)
14. Solder all other components to the PCB (aux, etc.)
15. Test that there is no short from voltage supply to ground
16. Test which ground has the least noise
    1. Input ground?
    2. Arduino ground?
    3. Aux ground?
17. Test board output using computer USB soundcard mic input and integration with quisk using a small input signal at the bandpass

