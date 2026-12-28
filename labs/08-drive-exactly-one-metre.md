# Lab 8. Drive exactly one metre

## You need

The car with encoders.

## Steps

1. Measure the wheel and work out the distance for one tick.
2. Drive one metre ten times and measure.
3. Correct the wheel size in the code.
4. Keep both wheels equal with a small PID.
5. Then drive a square.

## It is done when

Within three centimetres, nine times out of ten.

## If it goes wrong

Count ticks with interrupts, or some will be missed.
