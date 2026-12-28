# R51. Where a wheeled robot is

Robotics course, part 8: The maths of moving

## The idea

By counting wheel turns the robot can guess where it is. This is odometry. If both wheels move the same, it went straight. If the right one moves more, it turned left. Small errors add up with distance.

## Picture it

Walking blindfolded in a hall and counting steps.

## Good to know

- The pose is x, y and the angle.
- The angle error hurts the most.
- Measure wheel size and wheel distance well.
- Correct it with a camera or lidar from time to time.

## A real example

After a ten metre square the robot thinks it’s home, but it’s half a metre off.

## What people get wrong

People trust odometry for an hour.

## Check questions

1. Ask: The right wheel moves more than the left. Which way did it turn?
   Answer: Left.
2. Ask: What is a pose?
   Answer: Position and the direction it faces.

## Next

R52. Forward kinematics
