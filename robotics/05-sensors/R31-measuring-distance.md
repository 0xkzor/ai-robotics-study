# R31. Measuring distance

Robotics course, part 5: Senses

## The idea

Ultrasonic sensors send a sound and time the echo. Infrared ones use light, good for short range. Time of flight sensors time a tiny laser flash. Each has things it can’t see.

## Picture it

Shouting at a hill and counting until the echo.

## Good to know

- Sound travels about three hundred and forty metres a second.
- Divide by two, because it goes there and back.
- Ultrasonic is bad with soft cloth and sloped walls.
- Sunlight can disturb infrared.

## A real example

The echo comes after one thousandth of a second. Sound went thirty four centimetres, so the wall is seventeen centimetres away.

## What people get wrong

People forget to divide by two, and the robot stops too late or too early.

## Check questions

1. Ask: Why divide by two?
   Answer: The sound goes there and back.
2. Ask: What is ultrasonic bad at seeing?
   Answer: Soft cloth and sloped surfaces.

## Next

R32. Lidar
