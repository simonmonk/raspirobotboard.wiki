The RaspiRobotBoard comes as a kit of components that you have to assemble yourself. This means there is some soldering to be done. However, construction is pretty easy. There are no difficult surface mout components to solder. It should not take you longer than half an hour to make the board.

**First of all, two rules when using the RaspiRobotBoard. If you break either of these rules, there is a good chance your Raspberry Pi will be damaged.**

**1. ALWAYS disconnect the power before you attach the RaspiRobotBoard and make sure that the RaspiRobotBoard connector is plugged squarely into both sets of pins on the connector and is the correct way around before connecting power again.**

**2. Never power the Raspberry Pi from both its usual miniUSB connector and by battery power from the RaspiRobotBoard. One or the other but NEVER both.**

### Step 1. Check that you have everything

![Parts spread out](https://github.com/simonmonk/wiki_images/blob/master/parts%20spread%20out.jpg?raw=true)

The following components are included in your kit:

 Part | Quantity | Description
---|---|---
R1, R2, R5 | 3 | 270Ω resistor (red, purple, brown stripes) 
R3, R4, R7, R8 | 4 | 1kΩ resistor (brown, black, red stripes) 
R6 | 1  |  470Ω resistor (yellow, purple, brown stripes)
C1  | 1 | 100µF capacitor
C2 |  1  | 220µF capacitor
C3 |  1 | 100nF capacitor (number 104)
LED 1, LED2  | 2 | LEDs
IC1 |  1 | L293D (16 pins)
IC2  | 1 |  LM2940CT-5.0 (3 pin)
IC3  | 1 | 7406N (14 pin)
I2C, SER | 2 | 4-way header sockets
SW1, SW2 | 2 | Header pins snap to 2 x 2way
OC1, OC2 | 2 | 2-way header sockets
L, R  |  1  | 2 x 2 way screw terminals slotted together
6V |  1 | DC power socket
GPIO socket | 1 |  2 x 13 way socket
PCB   |  1 | RaspiRobotBoard PCB


### Step 2. Solder the GPIO Socket

Start by soldering the big GPIO socket onto the board. 

Remember that this will be on the opposite side of the board from all the other components.

Start by soldering just one pin, and make sure that the socket is level and fits tight to the PCB before you solder the rest of the pins.

![GPIO socket](https://github.com/simonmonk/wiki_images/blob/master/02%20gpio.jpg?raw=true)

When you have soldered all the connections, turn it over to see the bottom of the board. It should look like this:

![GPIO Soldered](https://github.com/simonmonk/wiki_images/blob/master/03%20gpio.jpg?raw=true)