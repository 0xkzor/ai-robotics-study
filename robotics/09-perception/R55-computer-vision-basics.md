# R55. Computer vision basics

Robotics course, part 9: Seeing and finding the way

## The idea

Computer vision turns pictures into facts. Classification says what is in the picture. Detection says what and where, with a box. Segmentation marks the exact pixels. Pose estimation finds the angle of the thing.

## Picture it

Dog. Dog there. This exact shape is the dog. The dog looks left.

## Good to know

- OpenCV is the classic free toolbox.
- YOLO is a famous family of fast detectors.
- Simple colour finding is often enough.
- Try it in many lights.

## A real example

To sort red and green tomatoes, first try colour. Only use AI if colour fails.

## What people get wrong

People train a big network for a job that a colour check can do.

## Check questions

1. Ask: What does detection add to classification?
   Answer: Where the thing is.
2. Ask: What marks exact pixels?
   Answer: Segmentation.

## Next

R56. Teaching a robot to see your things
