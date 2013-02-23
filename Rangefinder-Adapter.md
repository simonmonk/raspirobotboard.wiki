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

## Step 4. 