Once you have built your RaspiRobotBoard, you will need to carry out a few tests, to make sure that everything is working. This tutorial leads you through setting up the software that the RaspiRobotBoard needs and using it with te Raspberry Pi.

### Install the Libraries
The RaspiRobot library itself requires two other libraries to be installed first, RPi.GPIO and Pyserial.
Enter the following commands into a Terminal session on your Raspberry Pi.

```
>sudo apt-get install python-rpi.gpio
>sudo apt-get install python-serial
```

The RaspiRobotBoard library itself requires a little bit more effort to install.

On your Raspberry Pi, issue the following command in a Terminal window:

