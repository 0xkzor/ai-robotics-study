# R77. Robot safety

Robotics course, part 13: Working safely and seriously

## The idea

A robot doesn’t know it’s hurting you. So safety must be built in. Have a stop button that cuts the power. Keep force and speed low near people. Expect the code to fail one day.

## Picture it

A strong, blind worker who follows orders exactly.

## Good to know

- The emergency stop must cut motor power, not only ask the software.
- Lift the wheels off the table on the first test.
- Tie back hair and wear glasses when things spin.
- The main standard for factory robots, ISO 10218, was updated in 2025.

## A real example

First test of a new arm: slow speed, hand on the stop button, nobody in reach.

## What people get wrong

People test new code at full speed, with their face close to it.

## Check questions

1. Ask: What must an emergency stop do?
   Answer: Cut the power to the motors.
2. Ask: What should you do on the first test of a car robot?
   Answer: Lift its wheels off the table and go slow.

## Next

R78. Making it reliable
