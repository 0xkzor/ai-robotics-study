# R26. Joints and degrees of freedom

Robotics course, part 4: Bodies that hold together

## The idea

A degree of freedom is one way a thing can move. A door has one. Your arm has seven, not counting the hand. To put a tool at any place and any angle, a robot arm needs six.

## Picture it

A puppet. Each string is one freedom.

## Good to know

- Turning joints are called revolute.
- Sliding joints are called prismatic.
- More freedom means more reach, more cost and harder control.
- The tool at the end is called the end effector.

## A real example

A cheap learning arm often has five joints plus a gripper. It can’t reach every angle, and that’s fine.

## What people get wrong

People count the gripper as a freedom of the arm. Usually it’s counted apart.

## Check questions

1. Ask: How many freedoms does an arm need to reach any place at any angle?
   Answer: Six.
2. Ask: What is an end effector?
   Answer: The tool or gripper at the end of the arm.

## Next

R27. Grippers and hands
