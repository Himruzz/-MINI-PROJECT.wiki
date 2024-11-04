# Welcome to the -MINI-PROJECT##  
#iNFRARED PROXIMITY SENSOR USING LM358P IC
# INTRODUCTION :
Infrared obstacle detector circuits play a vital role in various applications where the
detection of the obstacle is necessary. These uses infrared technology to detect the
presence or absence of objects in their surroundings. The sensing component in this
circuit is IR photodiode. More amount of light falling on the IR photodiode , more
is the current flowing through it.
PROXIMITY SENSOR :
A proximity sensor is a non-contact sensor that detects the presence of an object is
termed as a proximity sensor. The object sensed by proximity sensor is termed as
a target. Depending on the type of proximity sensor, sound, light, IR radiation or
electromagnetic fields may be utilised by the sensor to detect a target.
COMPONENTS REQUIRED:
 LM358 IC
 Red LED
 5V Buzzer
 InfraRed LED PhotoDiode
 Resistors: 2 x 270Ω, 1x22kΩ
 Potentiometer: 10k Ω
 Power Supply: 9V
 Breadboard
 connecting wires
# CONNECTIONS:
First insert the LM358P IC in the breadboard. Next connect pin 4 to ground & pin
8 to positive terminal of battery.
To set the sensitivity of the receiver add a 10KΩ POT. Connect the left terminal to
ground, right terminal to positive of battery and mid terminal to pin 2 of IC. Now
connect the anode of the LED & positive of buzzer to pin 1, cathode to ground via
220 Ω resistor & also negative terminal of buzzer to ground.
Now the anode of IR LED to positive of battery & cathode to ground by using 220
Ω resistor. Connect the photodiode in reverse bias. At last connect the pin 3 of IC
and anode of photodiode. The circuit is ready to be powered up by 9V battery.




# WORKING:
When the IR LED emits light in the infrared range. The sensing component
photodiode observe the energy from the IR waves by electrons at the PN junction
of photodiode. Which causes current to flow.
When any object is brought nearer to the
IR LED-photodiode pair the IR rays from
IR LED reflects and fall on the photodiode.
Therefore voltage across the POT is
increased. Compare the voltage change
with a fixed reference voltage by using LM358P IC (comparator/op-amp). The
anode of photodiode is connected to non-inverting input of op-amp and reference
voltage is connected to inverting input of the op-
amp The op-amp functions in a way that
whenever the voltage at non-inverting input, the
o/p turns on When no object is near the IR
proximity sensor, we need LED to be turned
OFF. So we adjust the potentiometer so as to
make the voltage at inverting input more than non-inverting
https://drive.google.com/file/d/1M3PHj-pSTCrO5bdV1frsgq1vBfFKviMa/view?usp=drive_link
![](https://drive.google.com/file/d/1M3PHj-pSTCrO5bdV1frsgq1vBfFKviMa/view?usp=drive_link)![](https://drive.google.com/file/d/1M3PHj-pSTCrO5bdV1frsgq1vBfFKviMa/view?usp=drive_link)