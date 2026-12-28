# R70. AI as the robot’s planner

Robotics course, part 11: Robots that learn

## The idea

A language model can break a big request into steps, choose the robot’s ready skills and talk to people. The fast movements are done by other controllers. One slow thinker, one fast body.

## Picture it

The captain and the rowers.

## Good to know

- The planner may think once a second or slower.
- The motor control runs hundreds of times a second.
- Give the planner a list of allowed skills.
- Check each step before it moves.

## A real example

Make tea becomes: go to kitchen, find kettle, fill, switch on. Each one is a tested skill.

## What people get wrong

People connect a chatbot straight to the motors. Never do that.

## Check questions

1. Ask: Which part is fast, the planner or the motor control?
   Answer: The motor control.
2. Ask: Why give a list of allowed skills?
   Answer: So it can only do safe, tested things.

## Next

R71. Factory arms and cobots
