# R42. How parts talk: serial, I2C and SPI

Robotics course, part 6: Brains and code

## The idea

Chips talk over a few wires. Serial, or UART, joins two devices. I2C joins many devices on two wires, each with its own address. SPI is faster but needs more wires. CAN is the tough one in cars and big robots.

## Picture it

A phone call, a classroom where the teacher calls names, a fast private line, and a radio in a noisy factory.

## Good to know

- Serial: cross the send and receive wires.
- I2C: two parts with the same address will clash.
- SPI: good for screens and memory cards.
- Both sides of serial need the same speed.

## A real example

Your screen and your IMU share the same two wires, because their addresses differ.

## What people get wrong

People connect send to send. Then both talk and nobody listens.

## Check questions

1. Ask: Which one uses addresses on two wires?
   Answer: I2C.
2. Ask: How do you connect two serial devices?
   Answer: Send to receive, and receive to send.

## Next

R43. Finding faults
