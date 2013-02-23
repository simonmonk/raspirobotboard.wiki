To use the Maxbotix rangefinders with the RaspiRobotBoard, you need to use an adapter, because the Serial output of the Rangefinders is inverted.

There are two ways you can do this. 

1. Use the Open Source design contained in these EAGLE files:

[rangefinder_adaptor.sch](https://github.com/simonmonk/wiki_images/blob/master/rangefinder_adaptor.sch)

[rangefinder_adaptor.brd](https://github.com/simonmonk/wiki_images/blob/master/rangefinder_adaptor.brd)

2. Build it yourself on stripboard.

The adaptor only has two components, a PNP (Note NPN will not work) transistor and a 1kΩ resistor.

Here is the schematic:

![Schematic](https://github.com/simonmonk/wiki_images/raw/master/rr_serial_schem.png)