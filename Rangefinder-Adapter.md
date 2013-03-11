To use the Maxbotix rangefinders with the RaspiRobotBoard, you need to use an adapter, because the Serial output of the Rangefinders is inverted.

There are two ways you can do this. 

1. Use the Open Source design contained in these EAGLE files:

[rangefinder_adaptor.sch](https://github.com/simonmonk/wiki_images/blob/master/rangefinder_adaptor.sch)

[rangefinder_adaptor.brd](https://github.com/simonmonk/wiki_images/blob/master/rangefinder_adaptor.brd)

2. Build it yourself on stripboard.

The adaptor only has two components, a PNP (Note NPN will not work) transistor and a 1kΩ resistor.

Here is the schematic:

![Schematic](https://github.com/simonmonk/wiki_images/raw/master/rr_serial_schem.png)

Here is the stripboard layout:

![Stripboard](https://github.com/simonmonk/wiki_images/raw/master/rr_serial_stripboard.png)

The choice of transistor is not critical as long as it is a bipolar PNP transistor, such as the 2N2907 or BC309.

If you have not used stripboard (aka protoboard or Veroboard(TM)) before it is not hard and here are some detailed instructions to help.

## Step 1. Assemble the components
You will need:
* Stripboard 4 strips by 10 holes (cut from a bigger piece)
* Right-angle 0.1 inch pin header (4-way)
* 0.1 inch header socket (4 way)
* Transistor PNP - 2N2907 or BC309
* Resistor 1kΩ 0.25W (any power rating will do)

All of these parts can be found on eBay.

![Parts](https://github.com/simonmonk/wiki_images/raw/master/rr_serial_2.jpg)

## Step 2. Cut the board to size
Cut a piece that is 4 copper strips, each of 10 holes. Cutting with scissors tends to break the board up. I find the easiest way is to score it with a craft knife one hole bigger than you need and then break it over the ended of a table. BE CAREFUL IT CAN BE SHARP.

## Step 3. Cut the tracks where needed
Using the image below as a guide, use a drill bit (just twist it between thumb and forfinger) to cut breaks in the tracks as shown below (4 cuts).

![Cut Tracks](https://github.com/simonmonk/wiki_images/raw/master/rr_serial_1.jpg)

## Step 4. Solder the Headers
Making sure that you have the stripboard the right way around (check the stripboard diagram above) solder the pin headers to one side and the header socket to the other.

![Headers](https://github.com/simonmonk/wiki_images/raw/master/rr_serial_3.jpg)

## Step 5. Solder the Link
Cut about half of one of the resistor's leads off. You can use this to make the link that must be soldered between tracks 1 and 2 on the left of the board.

Snip off the excess wire.

![Link](https://github.com/simonmonk/wiki_images/raw/master/rr_serial_4.jpg)

## Step 6. Solder the Transistor
Make sure that you have the transistor with the curved part of its body to the left, towards the pin header and solder the three leads in place.

![Tr](https://github.com/simonmonk/wiki_images/raw/master/rr_serial_5.jpg)

## Step 7. Solder the Resistor
The resistor is soldered in vertically as shown below. It does not matter which way round the leads go.

![Resistor](https://github.com/simonmonk/wiki_images/raw/master/rr_serial_6.jpg)

That's it!

You can now attach the rangefinder to your RaspiRobotBoard.

![Done](https://github.com/simonmonk/wiki_images/raw/master/rr_serial_7.jpg)


To test it out, see the getting started tutorial. [Tutorial 01](https://github.com/simonmonk/raspirobotboard/wiki/Tutorial-01---Getting-Started)



Hello, this is Tom Bonar from MaxBotix Inc.

In 2012 we released the [HRLV-MaxSonar-EZ](http://www.maxbotix.com/Ultrasonic_Sensors/High_Resolution_Sensors.htm) sensors that have a solderable jumper pad that switch the serial output between RS232 and TTL. If the jumper pad is soldered the serial output is TTL, and if the jumper pad is not soldered the serial output is RS232.  This may be more desirable for applications in which there are space limitations where the adapter mentioned can not be used.

The HRLV-MaxSonar-EZ sensors also feature a higher noise tolerance and 1mm resolution.

Please let me know if you have any questions.

Best regards,

Tom Bonar

Technical Support


of MaxBotix Inc.

Phone: (218) 454-0766

Fax: (218) 454-0768

Email: thomas@maxbotix.com

Web: www.maxbotix.com


Follow us on Facebook at: http://www.facebook.com/pages/MaxBotix-Inc/125159384204938

Technical support and sales are subject to
the terms and conditions listed on our
website at http://www.maxbotix.com/ MaxBotix,
MaxSonar,EZ0, EZ1, EZ2, EZ3, EZ4, AE0, AE1,
AE2, AE3, AE4, WR1, WRA1, and WRLA1 are
trademarks of MaxBotix Inc.