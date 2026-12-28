# R37. Joining sensors together

Robotics course, part 5: Senses

## The idea

Every sensor lies a little, each in its own way. Sensor fusion joins them so the mistakes cancel. The best known method is the Kalman filter. It guesses, measures, and trusts each one by how reliable it is.

## Picture it

Three friends tell you the time. One’s watch is always slow. You learn whom to believe.

## Good to know

- Guess first, then correct.
- Wheels are good for short times, GPS for long times.
- A complementary filter is the simple beginner version.
- Fusion can’t fix a broken sensor.

## A real example

Wheels say I moved one metre. The lidar says ninety centimetres. The filter says about ninety two.

## What people get wrong

People simply average. A good sensor should count more.

## Check questions

1. Ask: What is sensor fusion?
   Answer: Joining sensors so their mistakes cancel.
2. Ask: What does a Kalman filter do first, guess or measure?
   Answer: It guesses, then corrects with the measurement.

## Next

R38. Arduino, ESP32 and Raspberry Pi
