### Overview
The continuity is checked by connecting the ematch to a voltage divider.  The operation of the optoisolator completes a current path between the battery, through the e-match, and into a voltage divider.  The voltage in the voltage divider can then be read by an ADC pin on the microcontroller.  By characterizing the voltage of the e-match and transistor, one can design the voltage divider to drop the voltage below the maximum threshold of the microcontroller, and read it with the ADCs built into the microcontroller.

![](https://github.com/a-duen/Ematch-Igniter/blob/master/wiki%20images/Continuity%20Check%20Circuit.png)

### Response time
The response time of the ADC check is governed by the RC constant of the branch.  In testing, the ADC was ready to read within 20 microseconds of the continuity select pin going high.

### Threshold Checking
The resistors in the voltage divider must satisfy the following conditions:

1)  R2/(R1+R2) <= Vmicrocontroller maximum / Vbattery maximum

2)  Vbatterymax / (R1+R2+Rematch)  <  I ematch no fire

The expected Analog Digital Converter value of a continuous e-match can be found as follows:

Expected ADC value =R2/(R1+R2+Rematch) x Vbattery x ADC Resolution / Vmicrocontroller

There should be a buffer below the expected value to allow for variations in resistance (temperature, manufacturing, etc…) but not with so much slack that a bum ematch passes the continuity test.

### Limitations
The continuity check of the e-match cannot detect shorted e-matches.  The resistance between a short (negligible) and a functional ematch  (~ 1-2 Ω) is difficult to detect while both maintaining a current below the no-fire limit and reducing the check voltage in the divider below the maximum threshold of the microcontroller.
