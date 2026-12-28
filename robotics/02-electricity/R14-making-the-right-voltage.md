# R14. Making the right voltage

Robotics course, part 2: Electricity without fear

## The idea

Parts want different voltages. A board may want three point three or five volts, and a motor twelve. A regulator or a buck converter brings the voltage down. A boost converter brings it up.

## Picture it

A gear for electricity.

## Good to know

- A linear regulator is simple but wastes the extra as heat.
- A buck converter wastes much less.
- Give motors their own supply.
- Three point three volt boards can be damaged by five volt signals.

## A real example

A twelve volt battery feeds the motors directly and a buck converter gives five volts to the brain.

## What people get wrong

People power motors from the board’s five volt pin. The board resets or dies.

## Check questions

1. Ask: What does a buck converter do?
   Answer: It lowers the voltage with little waste.
2. Ask: Why give motors their own supply?
   Answer: They pull big currents that can reset or damage the board.

## Next

R15. Mains power: a hard line
