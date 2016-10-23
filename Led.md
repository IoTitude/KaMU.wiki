## Summary
This class is used to control specific GPIO pins with Raspberry Pi. We used it to control one led that indicated the current state of our metering unit.

## Requirements
To use this class succesfully you will need:

- one Raspberry Pi (any model should do tested with B+ and 3B+)
- basic 5mm led (or something close enough)
- 270 ohm resistor
- some wires
- operating system on your raspberry(we used Jessie Raspbian) and some version of java (we used Java8)
- [this](http://pi4j.com/download.html) Pi4j library for java (move the library to your project folder and import it with your IDE)

## Hardware installation
Here are some pictures explaining how to correctly connect the led to gpio pin:

Pins we used highlighted red
![Imgur](http://i.imgur.com/Bw3skFV.png)

Circuit explained
![Imgur](http://i.imgur.com/bHWJI71.jpg)

Picture of everything working correctly
![Imgur](http://i.imgur.com/4xKzUsZ.jpg)

## Usage
Using this class is fairly straightforward. If you only want the led to be on or off at a time you can just call functions ledon() and ledoff()

      Led.ledon();
      Thread.sleep(1000);
      Led.ledoff();

Above would keep the led on for 1 second.

If you want a blinking led you can call function ledtoggle(interval) where interval is the amount of time led will be on and then off

     Led.ledtoggle(10000);

Above would keep the led on for 10 second the off 10 seconds and so on.
