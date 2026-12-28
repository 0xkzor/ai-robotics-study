# R39. Pins: in, out, analog

Robotics course, part 6: Brains and code

## The idea

A board talks through pins. An output pin can be on or off. An input pin can read on or off. Some pins read a smooth value and some can do PWM. You tell the code what each pin is before you use it.

## Picture it

Doors of a shop. Some are entrances, some exits.

## Good to know

- A pin gives only a few milliamps.
- A button needs a pull up or pull down resistor so it doesn’t float.
- Boards have pull ups inside that you can turn on.
- Some ESP32 pins are only inputs, or matter at start up.

## A real example

A button without a pull up reads on and off by itself, like a ghost is pressing it.

## What people get wrong

People connect a motor to a pin. A pin is a finger, not a muscle.

## Check questions

1. Ask: What does a pull up resistor do?
   Answer: It gives the pin a clear state when nothing presses it.
2. Ask: Can a pin drive a motor?
   Answer: No, use a driver.

## Next

R40. The robot program
