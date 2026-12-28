# R41. State machines

Robotics course, part 6: Brains and code

## The idea

A state machine is a list of moods and the rules for changing between them. The robot is always in one state. It makes behaviour clear and easy to fix.

## Picture it

Traffic lights. Green, yellow, red, and always in that order.

## Good to know

- Name each state.
- Write what makes it leave.
- Have a safe state for errors.
- Print the state when it changes.

## A real example

States: search, go to ball, grab, go home. If it loses the ball, back to search.

## What people get wrong

People write twenty ifs that fight each other.

## Check questions

1. Ask: How many states is the robot in at one time?
   Answer: One.
2. Ask: What state should every robot have for errors?
   Answer: A safe one, usually stop.

## Next

R42. How parts talk: serial, I2C and SPI
