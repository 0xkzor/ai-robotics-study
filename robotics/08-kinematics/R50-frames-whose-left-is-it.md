# R50. Frames: whose left is it

Robotics course, part 8: The maths of moving

## The idea

Every part of a robot has its own view of the world, called a frame. The camera has one, the base has one, the gripper has one. To pick up a cup, the robot must change the cup’s place from the camera’s view into the gripper’s.

## Picture it

Two people facing each other. My left is your right.

## Good to know

- A frame is a point and three directions.
- Changing between frames is called a transform.
- Robots use x forward, y left, z up in many systems.
- Most strange arm errors are frame errors.

## A real example

The camera says the cup is thirty centimetres ahead. The camera sits ten centimetres in front of the base. So it’s forty centimetres from the base.

## What people get wrong

People mix centimetres with metres, or degrees with radians.

## Check questions

1. Ask: What is a frame?
   Answer: A point of view: a place and directions things are measured from.
2. Ask: What changes one frame into another?
   Answer: A transform.

## Next

R51. Where a wheeled robot is
