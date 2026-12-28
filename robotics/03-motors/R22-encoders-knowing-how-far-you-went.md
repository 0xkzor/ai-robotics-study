# R22. Encoders: knowing how far you went

Robotics course, part 3: Motors and movement

## The idea

An encoder counts how much a shaft has turned. With it the robot knows its speed and distance. Without it the robot only hopes.

## Picture it

Counting your steps in the dark.

## Good to know

- Ticks per turn tells how fine it is.
- Distance per turn is the wheel’s edge, pi times diameter.
- Two signals together tell the direction.
- A slipping wheel still counts, so errors grow.

## A real example

A wheel of six point five centimetres rolls about twenty centimetres in one turn. Five turns is about one metre.

## What people get wrong

People give both motors the same power and expect a straight line. Two motors are never equal. Encoders fix that.

## Check questions

1. Ask: What does an encoder measure?
   Answer: How much a shaft has turned.
2. Ask: Why do errors grow?
   Answer: Wheels slip, and small errors add up.

## Next

R23. Air, liquid and soft muscles
