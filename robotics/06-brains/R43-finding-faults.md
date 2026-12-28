# R43. Finding faults

Robotics course, part 6: Brains and code

## The idea

Good builders aren’t people who make no mistakes. They find them fast. Check power first, then wires, then one part alone with the simplest code. Halve the problem each time.

## Picture it

The lights go out at home. You check the main switch before you open the lamp.

## Good to know

- Look, smell and touch: is something hot?
- Measure the power at the part, not at the battery.
- Test each part alone.
- Go back to the last version that worked.

## A real example

The robot resets when it starts moving. The motors pull the voltage down. Give the brain its own supply.

## What people get wrong

People change five things at once and then don’t know what fixed it.

## Check questions

1. Ask: What do you check first?
   Answer: Power.
2. Ask: The robot resets when the motors start. What’s likely?
   Answer: The motors pull the voltage down.

## Next

R44. Talking to a robot from your phone
