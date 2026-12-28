# R63. From simulation to the real world

Robotics course, part 10: ROS and simulation

## The idea

What works in simulation often fails in real life. This is the sim to real gap. Floors are slippery, motors are late, light changes. A main cure is domain randomization: change everything in the simulator so the real world looks like just one more change.

## Picture it

Practise cricket on ten different pitches, and the eleventh is no surprise.

## Good to know

- Change friction, weight, light, colours and delays.
- Measure your real motors and copy them.
- Fine tune with a little real data.
- Start slow with a stop button.

## A real example

A walking robot trained on ice, sand and slopes in simulation handles a wet floor.

## What people get wrong

People make the simulator prettier. Correct physics matters more than beauty.

## Check questions

1. Ask: What is the sim to real gap?
   Answer: Things that work in simulation but fail in reality.
2. Ask: What is domain randomization?
   Answer: Changing the simulation a lot, so the robot can handle surprises.

## Next

R64. Why robots learn
