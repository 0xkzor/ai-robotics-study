# Lab 3. Measure distance

## You need

Simulator, or an ESP32 or Uno with an ultrasonic sensor.

## Steps

1. Join power, ground, trigger and echo.
2. Send a short pulse and time the echo.
3. Work out the distance and divide by two.
4. Print it five times a second.
5. Take the average of five readings.

## It is done when

The number is within one centimetre of a ruler at ten, twenty and fifty centimetres.

## If it goes wrong

On a three point three volt board, lower the echo signal with two resistors first.
