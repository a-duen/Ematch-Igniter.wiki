Welcome to the Ematch Igniter wiki!
# E Match Igniter User’s Guide and Overview
## Introduction
This user’s guide for the electronic e-match igniter created during the 2018/2019 SkyPilot avionics development program is written so future UBC Rocket teams do not need to create and validate new e-match igniter circuits.  This igniter circuit flew on SkyPilot in June, 2019.  While the main parachute failed to deploy during that flight (due to reasons unknown to the author of this paper as of August, 2019), the drogue parachute successfully deployed, and the circuit passed 100% of its pre-flight tests (~25 test fires).

### Firing e-matches
An e-match is ignited when sufficient current passes through the pyrotechnic tip of the match.  This current is specified in the e-match manufacturer’s documentation.  E-matches are of very low resistance (~ 1-2 Ω), so connecting one end to ground and one end to a battery of sufficient voltage ( > ~ 7 volt) is usually more than enough to fire them (as per Ohm’s law).  This will only fail to ignite the match in the case of a discharged battery or a faulty e-match.

### Electronic Control
While e-matches are not difficult to ignite, problems become apparent when you consider the requirements of an e-match ignition system.  The system needs to be electronically controlled by a microcontroller/microcomputer.  The system needs to be light to keep its weight penalty to a minimum.  The system needs to be efficient to reduce current draw on the battery system.

### Design Decisions
While a relay would work for the job, it is heavier than a MOSFET-based solution and requires a higher continuous current to fire (usually >30mA to operate the relay, versus 0 on current for the MOSFET + ~10-15mA for the opto-isolator).  A bipolar junction transistor-based solution is also possible but power electronics have been trending towards using MOSFETs since the 1980s. 

