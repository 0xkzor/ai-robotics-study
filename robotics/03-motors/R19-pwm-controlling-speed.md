# R19. PWM: controlling speed

Robotics course, part 3: Motors and movement

## The idea

PWM means pulse width modulation. You switch the power on and off very quickly. If it’s on half the time, the motor feels about half the power. The share of on time is called duty cycle.

## Picture it

Tapping a cycle pedal. Tap more often and longer, and it goes faster.

## Good to know

- Fifty percent duty is on for half the time.
- It’s also how you dim an LED.
- Hobby servos use a special pulse of about one to two milliseconds, fifty times a second.
- Very low duty may not start a motor at all.

## A real example

At twenty percent the car hums and doesn’t move. Friction wins. Start at forty, then lower it.

## What people get wrong

People think a servo’s signal sets speed. It sets the angle.

## Check questions

1. Ask: What is duty cycle?
   Answer: The share of time the power is on.
2. Ask: What does a hobby servo’s pulse set?
   Answer: The angle.

## Next

R20. Gears: trading speed for strength
