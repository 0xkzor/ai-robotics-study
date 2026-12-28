# R65. Imitation learning

Robotics course, part 11: Robots that learn

## The idea

You move the robot by hand or with a second arm, and it records what it saw and what you did. Then a model learns to do the same from the camera pictures. Around fifty good examples can be enough for one simple task.

## Picture it

Holding a child’s hand while writing the first letters.

## Good to know

- The common setup is a leader arm you move and a follower arm that copies.
- Good, varied examples beat many careless ones.
- ACT is a well known method for beginners.
- It fails when it sees something very new.

## A real example

Fifty times you put the cube in the box from different places. Then it does it alone.

## What people get wrong

People record fifty identical tries. Move the cube around.

## Check questions

1. Ask: About how many examples can be enough for one simple task?
   Answer: About fifty.
2. Ask: Why vary the examples?
   Answer: So it can handle new positions.

## Next

R66. Reinforcement learning for robots
