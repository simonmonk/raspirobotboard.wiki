The RaspiRobotBoard comes as a kit of components that you have to assemble yourself. This means there is some soldering to be done. However, construction is pretty easy. There are no difficult surface mout components to solder. It should not take yoyu longer than half an hour to make the board.

### Step 1. Check that you have everything

![Parts spread out](https://github.com/simonmonk/wiki_images/blob/master/parts%20spread%20out.jpg?raw=true)

The following components are included in your kit:

 Part | Quantity | Description
---|---|---
R1, R2, R5 | 3 | 270Ω resistor (red, purple, brown stripes) 
R3, R4, R7, R8 | 4 | 1kΩ resistor (brown, black, red stripes) 



R6                           1         470Ω resistor (yellow, purple, brown stripes)

C1                           1         100µF capacitor

C2                           1         220µF capacitor

C3                           1         100nF capacitor (number 104)

LED 1, LED2            2         LEDs

IC1                          1         L293D (16 pins)

IC2                          1         LM2940CT-5.0 (3 pin)

IC3                          1         7406N (14 pin)

I2C, SER                 2         4-way header sockets

SW1, SW2               2         Header pins snap to 2 x 2way

OC1, OC2                2         2-way header sockets

L, R                         1         2 x 2 way screw terminals slotted together

IC1 skt                     1         14 pin IC socket

IC3 skt                     1         16 pin IC socket

6V                           1         DC power socket

GPIO socket             1         2 x 13 way socket

PCB                         1         RaspiRobotBoard PCB

Foot                         1         Rubber foot to prevent shorts



First of all, two rules when using the RaspiRobotBoard. If you break either of these rules, there is a good chance your Raspberry Pi will be damaged.

1. ALWAYS disconnect the power before you attach the RaspiRobotBoard and make sure that the RaspiRobotBoard connector is plugged squarely into both sets of pins on the connector and is the correct way around before connecting power again.

2. Never power the Raspberry Pi from both its usual miniUSB connector and by battery power from the RaspiRobotBoard. One or the other but NEVER both.
