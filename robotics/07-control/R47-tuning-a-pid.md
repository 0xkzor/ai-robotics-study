# R47. Tuning a PID

Robotics course, part 7: Control: moving well

## The idea

Set I and D to zero. Raise P until it reaches quickly and just starts to swing. Add D until the swing is gone. If a small error stays, add a tiny I. Change one number at a time.

## Picture it

Salt, then lemon, then a little sugar. Taste each time.

## Good to know

- Write every try down.
- Test with a full and a low battery.
- Limit the output, so it can’t go mad.
- Limit the I part too, so it can’t build up while stuck.

## A real example

P two, swings. P one point five and D zero point three, smooth. Write it in the notebook.

## What people get wrong

People copy numbers from the internet. Your robot has its own weight and motors.

## Check questions

1. Ask: Which one do you tune first?
   Answer: P.
2. Ask: Why not copy someone’s numbers?
   Answer: Every robot has its own weight, motors and friction.

## Next

R48. Smooth motion
