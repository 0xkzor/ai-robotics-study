# R49. Beyond PID

Robotics course, part 7: Control: moving well

## The idea

Harder robots need to think ahead. Feedforward adds the push you know you’ll need, like holding an arm against gravity. Model predictive control plans a few moments ahead again and again. It’s used in walking robots and cars.

## Picture it

PID looks at the road under the bonnet. Predictive control looks at the next bend.

## Good to know

- Feedforward plus PID is a strong and simple mix.
- Predictive control needs a model and computing power.
- Walking robots often join it with learning.
- Use the simplest thing that works.

## A real example

To hold a one kilo arm level you already know the torque. Give it at once and let PID fix the rest.

## What people get wrong

People jump to difficult maths before a good PID.

## Check questions

1. Ask: What does feedforward do?
   Answer: It adds the push you already know is needed.
2. Ask: What does predictive control do?
   Answer: It plans a short time ahead, again and again.

## Next

R50. Frames: whose left is it
