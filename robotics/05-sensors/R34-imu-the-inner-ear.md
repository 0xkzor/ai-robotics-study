# R34. IMU: the inner ear

Robotics course, part 5: Senses

## The idea

An IMU feels movement. The accelerometer feels gravity and pushes. The gyroscope feels turning. Some have a compass too. Together they tell which way the robot leans and turns.

## Picture it

Your inner ear. You know you’re tilting even with closed eyes.

## Good to know

- The gyroscope is smooth but slowly drifts.
- The accelerometer doesn’t drift but is shaky.
- Joining both gives a good angle.
- A compass is disturbed by motors and metal.

## A real example

Your phone turns its screen with an accelerometer. A drone stays level with an IMU.

## What people get wrong

People use only the gyroscope and after a minute the robot thinks it’s upside down.

## Check questions

1. Ask: What does a gyroscope feel?
   Answer: Turning.
2. Ask: Why join the two sensors?
   Answer: One drifts and the other is shaky. Together they’re good.

## Next

R35. Touch, force and current
