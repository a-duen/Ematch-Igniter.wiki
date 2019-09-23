## A Briefer Overview
The igniter circuit, as shown below, is fired with one digital output pin from a microcontroller (in addition to the shared ground, but current paths and star grounding techniques are outside the scope of this paper).  This pin drives the LED in the optoisolator, whose photons drive the transistor in the optoisolator.  This transistor connects the battery voltage (or other suitably high voltage level) to the gate of the MOSFET, and turns on the MOSFET.  The MOSFET then “connects” the other end of the e-match to ground, and completes the current path through the e-match from the battery to ground.  With a battery voltage around 11V, approximately 5-6A will flow through the e-match.  After a short delay (~20 ms) to allow for the e-match to fire, the optoisolator (and the MOSFET by extension) should be switched off. \

The continuity of the e-match is checked by activating the continuity check optoisolator.  This serves to connect the ematch (and battery voltage behind it) to the continuity check voltage divider.  The voltage at the midpoint of the voltage divider is then read with an ADC pin on the microcontroller.  This value is compared to a calculated threshold that indicates a continuous and functional e-match.

## Off the Shelf Usage
If you are using a battery ~ 11 volts, a microcontroller operating at 3.3V and do not wish to re-spec the components for the circuit - use the resistor values shown in the schematic below, in conjunction with the following components: \
\
MOSFET - BUZ11 or IRLB8721PbF (for use with a maximum 20V battery) \
Optoisolator - LTV-8x7 (where x is the number of channels 1-4)
