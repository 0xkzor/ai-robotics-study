# R44. Talking to a robot from your phone

Robotics course, part 6: Brains and code

## The idea

With WiFi or Bluetooth your phone can be the remote and the screen. The ESP32 can even host its own small web page with buttons. Always plan what happens when the link is lost.

## Picture it

A kite. If the string breaks, it must come down gently.

## Good to know

- WiFi has more range and speed, Bluetooth is simple and close.
- MQTT is a light way to send small messages.
- Stop the motors if no message comes for half a second.
- Put a password on it.

## A real example

Your phone’s battery dies, and the robot stops by itself. That’s a failsafe.

## What people get wrong

People forget the failsafe until the robot is in the pond.

## Check questions

1. Ask: What is a failsafe?
   Answer: A safe action when something goes wrong, like stopping when the signal is lost.
2. Ask: Which is simpler for close range?
   Answer: Bluetooth.

## Next

R45. Open loop and closed loop
