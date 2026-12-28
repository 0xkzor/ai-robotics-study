# R18. Motor drivers

Robotics course, part 3: Motors and movement

## The idea

A small brain board can’t feed a motor. It can only give a little signal. A motor driver takes the signal and switches the big current from the battery. The circuit inside that lets a motor go both ways is called an H bridge.

## Picture it

You tell the driver of a truck to go. You don’t push the truck.

## Good to know

- The board gives the orders, the driver gives the muscle.
- Choose a driver for the stall current, not only the running current.
- Modern small drivers waste less heat than the old L298.
- Join the grounds.

## A real example

A motor with a two amp stall needs a driver that can take two amps or more.

## What people get wrong

People connect a motor straight to a pin and burn the board.

## Check questions

1. Ask: Why do you need a motor driver?
   Answer: The board can’t give enough current.
2. Ask: What does an H bridge allow?
   Answer: Turning the motor in both directions.

## Next

R19. PWM: controlling speed
