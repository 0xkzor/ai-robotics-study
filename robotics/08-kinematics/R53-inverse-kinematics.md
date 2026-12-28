# R53. Inverse kinematics

Robotics course, part 8: The maths of moving

## The idea

Inverse kinematics is the other way round: I want the hand here, so what angles do I need? It’s harder. There may be two answers, many answers or none.

## Picture it

Touch your nose. You can do it with your elbow high or low.

## Good to know

- Out of reach means no answer.
- Elbow up and elbow down are two answers.
- At some poses the arm loses a direction, called a singularity.
- Software such as MoveIt solves it for you.

## A real example

You say, go to this cup. The software gives six angles and the arm moves.

## What people get wrong

People forget to check that the arm won’t hit itself or the table on the way.

## Check questions

1. Ask: What does inverse kinematics find?
   Answer: The joint angles for a wanted hand position.
2. Ask: Can it have no answer?
   Answer: Yes, when the place is out of reach.

## Next

R54. Planning a path without crashing
