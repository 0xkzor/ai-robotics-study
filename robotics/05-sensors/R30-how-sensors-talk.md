# R30. How sensors talk

Robotics course, part 5: Senses

## The idea

A sensor turns something real into electricity the brain can read. Digital gives yes or no. Analog gives a smooth value. The board turns analog into a number with an ADC, an analog to digital converter.

## Picture it

A light switch and a volume knob.

## Good to know

- An Arduino Uno reads analog as zero to one thousand and twenty three.
- An ESP32 can read zero to four thousand and ninety five.
- Every sensor has noise.
- Read several times and take the average.

## A real example

A light sensor reads four hundred in the room and nine hundred in the sun. You choose six hundred as the border.

## What people get wrong

People trust one reading. Take ten.

## Check questions

1. Ask: What does an ADC do?
   Answer: It turns a smooth voltage into a number.
2. Ask: How do you calm a noisy sensor?
   Answer: Take several readings and average them.

## Next

R31. Measuring distance
