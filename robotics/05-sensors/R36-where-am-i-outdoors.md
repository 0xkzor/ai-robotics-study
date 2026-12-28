# R36. Where am I outdoors

Robotics course, part 5: Senses

## The idea

GPS gives a place on Earth, usually within a few metres. That’s fine for a map and bad for parking. RTK GPS uses a second fixed station and can reach a few centimetres. Indoors, GPS mostly fails.

## Picture it

Knowing your street and not your chair.

## Good to know

- It needs open sky.
- Tall buildings and trees confuse it.
- It gives position but not direction when you stand still.
- Join it with wheels and an IMU.

## A real example

A farm robot uses RTK to drive between two rows of plants.

## What people get wrong

People plan an indoor robot with GPS.

## Check questions

1. Ask: How exact is normal GPS?
   Answer: A few metres.
2. Ask: What does RTK add?
   Answer: A fixed station that brings it to a few centimetres.

## Next

R37. Joining sensors together
