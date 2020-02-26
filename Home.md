# Arduino-based Battery Capacity Measurement

## Schematics:
<p align="center"> 
<img src="https://raw.githubusercontent.com/Art-ut-Kia/BatCapMeas/master/Wiki%20illustrations/BCM_Sch.png">
</p>

An NPN transistor, commanded by the Arduino, switches a resistive load on the Li-ion battery. The resistive load was first set to 100 Ohms in order to discharge the 1500 mAh battery of my smartphone in about 48 hours, i.e. the autonomy of the smartphone. It came that such a duration was not handy. I then reduced the resistor to 38 Ohms (100 Ohms and 56 Ohms in parallel, plus 2 ohms to account for transistor Vce resistor). This corresponds to an about 100mA current that discharges the 1500mAh battery in about 15h.
## Wiring
The componants were assembled on a perf-board:

<p align="center"> 
<img src="https://raw.githubusercontent.com/Art-ut-Kia/BatCapMeas/master/Wiki%20illustrations/BCM_Brd.jpg" width="500">
</p>

The interconnection with the arduino is realised with a 3-wire ribbon cable. The ground is simulated by A0 arduino pin. This permits to have 3 adjacent pins to make the wiring cleaner:

<p align="center"> 
<img src="https://raw.githubusercontent.com/Art-ut-Kia/BatCapMeas/master/Wiki%20illustrations/BCM_arduinoWiring.jpg" width="500">
</p>

On the other side of the perf-board, one can see the protuding pogo contacts:

<p align="center"> 
<img src="https://raw.githubusercontent.com/Art-ut-Kia/BatCapMeas/master/Wiki%20illustrations/BCM_pogoContacts.jpg" width="300">
</p>

The operation of this capacity-meter requires to begin the measurement process with a fully-charged battery. In order to avoid to install/remove it in the smartphone, an adapter to a 18450 battery form factor was tinkered. This permits to charge the battery with a standalone Li-ion charger that I had in my drawers:

<p align="center"> 
<img src="https://raw.githubusercontent.com/Art-ut-Kia/BatCapMeas/master/Wiki%20illustrations/18450_adapter.jpg" width="500">
</p>

## Complete setup

Eventualy, the complete device looks like this:

<p align="center"> 
<img src="https://raw.githubusercontent.com/Art-ut-Kia/BatCapMeas/master/Wiki%20illustrations/BCM_overallDevice.jpg"
width="500">
</p>

Please note that the arduino is to be connected to the PC during the discharge process so that the voltage can be logged in the serial monitor of the Arduino IDE