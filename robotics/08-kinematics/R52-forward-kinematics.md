# R52. Forward kinematics

Robotics course, part 8: The maths of moving

## The idea

Forward kinematics answers this: if I know every joint angle, where is the hand? You start at the base and add each arm piece in turn. There’s always one clear answer.

## Picture it

Follow a route: two steps, turn right, three steps. You know exactly where you end.

## Good to know

- You need the lengths and the angles.
- With two joints it’s school trigonometry.
- With six joints software does it.
- It’s the easy direction.

## A real example

Two pieces of ten centimetres, both straight: the hand is twenty centimetres away. Bend the elbow ninety degrees, and it’s about fourteen.

## What people get wrong

People measure angles from the wrong zero.

## Check questions

1. Ask: What does forward kinematics find?
   Answer: The hand’s place from the joint angles.
2. Ask: How many answers does it have?
   Answer: One.

## Next

R53. Inverse kinematics
