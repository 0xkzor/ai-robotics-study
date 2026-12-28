# R54. Planning a path without crashing

Robotics course, part 8: The maths of moving

## The idea

Motion planning finds a way from here to there without hitting things. Some methods draw a grid and search it, like A star. Others throw random points and join the free ones, like RRT, which is good for arms.

## Picture it

Finding a path through a crowded market.

## Good to know

- A star is good for maps.
- RRT is good when there are many joints.
- First find a path, then smooth it.
- Leave a safety gap around things.

## A real example

A vacuum uses a grid. A six joint arm uses random sampling.

## What people get wrong

People plan for the hand and forget the elbow.

## Check questions

1. Ask: Which is good for a flat map?
   Answer: A star.
2. Ask: Which is good for arms with many joints?
   Answer: RRT, or random sampling.

## Next

R55. Computer vision basics
