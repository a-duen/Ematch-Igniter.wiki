The pulldown resistors on many pins and gates are there to ensure that the voltage at those points do not float.  This is to make sure that the system does not inadvertently fire.  Pull up/down resistors need to be sized with a few factors in mind.  

1. Lower R values result in higher current losses
2. Lower R values provide a stronger "pull" to the voltage of the rail
3. Lower R values result in a quicker voltage response (smaller RC constant)
 
The following articles give a good overview of pull up/down resistors and what to consider when sizing them.

https://learn.sparkfun.com/tutorials/pull-up-resistors/all
http://www.ti.com/lit/an/slva485/slva485.pdf
