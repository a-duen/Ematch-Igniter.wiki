## Overview and Usage
The Power MOSFET is the component that directly controls firing the e-match.  This is the crux of the igniter circuit, and is the most important component to spec properly.  As with any n-channel MOSFET, a voltage applied at the gate pin (relative to the source pin) will “turn on” the transistor and allow current to flow from the drain to the source.

## Why do we need a  gate driver?
The function of a gate driver is to switch a device from off to on and back.  Minimizing the turn-off and turn-on times is usually the goal in order to keep the device in the active transition region for as little time as possible.  A large initial current is required to shuttle enough charge to the gate to turn on a MOSFET quickly.  After this initial current inrush (during the turn on period), only a large gate-source voltage is required to maintain the on-state of the MOSFET.

A microcontroller pin has no trouble operating logic-level MOSFETs as they are designed with a low turn on voltage (Vgs (th)) and operate at lower voltages and currents.  Higher rated power MOSFETs require turn on voltages that exceed the voltage capabilities of microcontrollers (typically a threshold gate-source voltage ~ 5V, with a fully on gate-source voltage > 7 V).  These MOSFETs also require about 0.2-0.6A (or more, depending on the MOSFET specifications) of drive current for the duration of the turn on rise time (about ~100ns), which exceeds the capabilities of microcontroller GPIO pins.

More can be read about drive circuits online or in chapter 2.11 and chapter 26 of Power Electronics: Converters, Applications, and Design 3rd Ed. by Mohan, Undeland, and Robbins (and you’ll probably redesign this entire circuit if you read this text).  https://www.powerelectronictips.com/mosfet-drivers-need/ also serves for a quick and easy overview of the problem.


## Selection Criteria
Looking at the datasheet of prospective power n-channel MOSFETs, there are a few criteria that must be met.

// INSERT TABLE HERE //

In addition to the above in the MOSFET datasheet, read the Vgs vs Id curves (ex. below) and verify the current pass through at the Vgs you are planning to operate the MOSFET at (battery voltage in this case).

// INSERT VGS VS ID CURVE HERE //
