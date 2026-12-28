# R48. Smooth motion

Robotics course, part 7: Control: moving well

## The idea

Going from zero to full speed at once makes wheels slip and arms shake. Plan the speed instead. Speed up, cruise, slow down. This is called a motion profile.

## Picture it

A good bus driver. Nobody falls.

## Good to know

- The simple one is called trapezoid, from the shape of its graph.
- Softer still is the S curve.
- Limit the acceleration, not only the speed.
- Smooth moves also save motors and battery.

## A real example

The arm reached the cup faster when it moved softer, because it stopped shaking.

## What people get wrong

People think smooth means slow.

## Check questions

1. Ask: What are the three parts of a simple motion profile?
   Answer: Speed up, cruise and slow down.
2. Ask: Why do wheels slip at the start?
   Answer: The speed jumps too suddenly.

## Next

R49. Beyond PID
