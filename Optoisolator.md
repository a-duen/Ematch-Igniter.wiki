## Overview and Usage
Optoisolators consist of an LED and phototransistor integrated into one package.  As the transistor is controlled with photons instead of the typical current or voltage, it allows the controlling circuit to be electrically isolated from the controlled circuit.  However, electrical isolation is not the issue that we are solving with the use of optoisolators in this circuit.  

The advantage of using optoisolators in this circuit is their ability to be switched without having to bias the base of a BJT relative to its emitter.  We can use the switching capabilities of the optoisolator at any voltage reference point in our circuit, and they will not switch off if the voltage at the emitter rises to the voltage of the battery.

## Selection Criteria
Looking at the datasheet for optoisolators, there are a few criteria that must be met.  

1. Collector-Emitter Voltage (Vceo) > maximum battery voltage
2. Minimum Current Transfer Ratio (CTR) > 50%
3. Response time -> any speed you are comfortable having it switch at, quicker is better.
