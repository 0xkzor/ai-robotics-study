# R58. Navigation

Robotics course, part 9: Seeing and finding the way

## The idea

Navigation joins it all. A map, my place in it, a goal, a global path, and a local planner that avoids surprises. If it gets stuck, it has recovery moves.

## Picture it

Google Maps plus your own eyes.

## Good to know

- Global planner: the whole route.
- Local planner: the next few seconds.
- Costmap: areas near walls cost more.
- Recovery: back up, turn, try again, ask for help.

## A real example

A chair appears. The global route stays the same and the local planner goes round the chair.

## What people get wrong

People tune the route when the problem is bad localization.

## Check questions

1. Ask: Which planner handles a new chair?
   Answer: The local planner.
2. Ask: What is a costmap?
   Answer: A map that says which places are risky to drive.

## Next

R59. Self driving cars
