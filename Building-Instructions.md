# Software installation
To get the board working you will need a few pieces of software:

Python: https://www.python.org/download/releases/3.0/

Quisk: https://pypi.org/project/quisk/

The arduino will need to be flashed with the files found inside the openradio_quisk directory in the repository.

Optionally if you want to mess around with the schematic and pcb or the simulations install the following software.

Schematic and PCB:

KiCad: https://kicad-pcb.org/

Simulations:

LTSpice: https://www.analog.com/en/design-center/design-tools-and-calculators/ltspice-simulator.html

# Board Bring Up and Testing

1. Download test program for frequency control with Arduino
2. Test Arduino controls (using testing program)
    i.   Flash program first
    ii.  Make sure IDE is working
3. Understand oscilloscope operation
* Test USB soundcard mic input
* Figure out number of turns on toroids for inductors
*    For 6.2uH: 39 turns using T50-6,  45 turns using T37-6
*    For 5.1uH: 36 turns using T50-6,  41 turns using T37-6

*       Test for shorts after adding each component! (power to ground)
*       Test component current draws as adding things.
* Solder Attenuator
*    Test attenuator capabilities
*    Different attenuation steps (how accurate is the attenuation?)
*    50 ohm load on output (figure out how to attach)
* Figure out how to solder surface mount parts (capacitors for bandpass)
•	Solder SMA connector
•	Wind wire on BPF inductor toroids
•	Solder bandpass filter
-	Test BPF (50 resistor on output)
-	Test GND_2.5 (is the offset half of 4.3V approx.?)
•	Solder Arduino headers
•	Solder 4.3V smoothing components
-	Test smoothing capabilities (little or no wave on output voltage?)
-	50 resistor on output for load
•	Solder ICs and transistor
	Be mindful of orientation!
-	Solder oscillator
	Test operation/communication with Arduino
-	Solder D flip flop IC
	Test outputs for I_LO and Q_LO (output frequency divided by 4 of set oscillator frequency?)
-	Solder mux (mixer)
	Test outputs for phase differences (0, 90, 180, 270)
	Input a signal into BPF to test
-	Solder amps (instrumentation and op)
	Test outputs (gain similar to simulation?)
•	Solder all other components to the PCB (aux, etc.)
•	Test that there is no short from voltage supply to ground
•	Test which ground has the least noise
-	Input ground?
-	Arduino ground?
-	Aux ground?
•	Test board output using computer USB soundcard mic input and integration with quisk using a small input signal at the bandpass

