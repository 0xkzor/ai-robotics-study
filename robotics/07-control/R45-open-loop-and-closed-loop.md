# R45. Open loop and closed loop

Robotics course, part 7: Control: moving well

## The idea

Open loop means you give an order and hope. Closed loop means you measure the result and correct it. Nearly every good robot uses closed loop, also called feedback.

## Picture it

Showering with your eyes closed on an old tap, against feeling the water and turning the tap.

## Good to know

- The wanted value is called the setpoint.
- The difference is called the error.
- Feedback fixes slopes, weak batteries and wind.
- Slow feedback makes a robot shake.

## A real example

Drive for three seconds is open loop. Drive until the encoder says one metre is closed loop.

## What people get wrong

People tune open loop times for hours, then the battery gets low and it’s all wrong.

## Check questions

1. Ask: What is error in control?
   Answer: The difference between what you want and what you have.
2. Ask: What does closed loop add?
   Answer: Measuring the result and correcting it.

## Next

R46. PID in plain words
