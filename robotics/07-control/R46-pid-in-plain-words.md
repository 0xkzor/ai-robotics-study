# R46. PID in plain words

Robotics course, part 7: Control: moving well

## The idea

PID is the most used controller in the world. P reacts to how wrong you are now. I reacts to error that has stayed for a long time. D reacts to how fast the error is changing, and it calms the move.

## Picture it

Parking a car. P: far away, press more. D: coming in fast, ease off. I: still a bit short after a while, creep forward.

## Good to know

- P too high makes it swing.
- I removes the last small error, but too much makes it overshoot.
- D calms swings but hates noise.
- Many robots work well with only P and D.

## A real example

A line follower with only P wiggles. Add a little D and it glides.

## What people get wrong

People start with all three. Start with P only.

## Check questions

1. Ask: Which part looks at the error now?
   Answer: P.
2. Ask: Which part calms the swinging?
   Answer: D.

## Next

R47. Tuning a PID
