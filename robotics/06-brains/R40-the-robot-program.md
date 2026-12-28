# R40. The robot program

Robotics course, part 6: Brains and code

## The idea

Robot code has two parts. Setup runs once. Loop runs forever. In the loop you read sensors, decide, and move. The loop must stay quick, because a sleeping brain can’t see a wall.

## Picture it

A guard walking the same round all night.

## Good to know

- Avoid long waits in the loop.
- Check the clock instead of using delay.
- Print values so you can see what it thinks.
- Change one thing at a time.

## A real example

A delay of two seconds means the robot is blind for two seconds.

## What people get wrong

People fill the loop with delays, and the robot hits things.

## Check questions

1. Ask: Which part runs once?
   Answer: Setup.
2. Ask: Why avoid long delays?
   Answer: The robot can’t sense or react while it waits.

## Next

R41. State machines
