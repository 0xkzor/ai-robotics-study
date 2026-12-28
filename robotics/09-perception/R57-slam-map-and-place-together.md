# R57. SLAM: map and place together

Robotics course, part 9: Seeing and finding the way

## The idea

SLAM means simultaneous localization and mapping. The robot draws a map and finds itself in it at the same time. When it sees a place again, it fixes old errors. That’s called loop closure.

## Picture it

You enter a dark house with a torch and a pencil.

## Good to know

- Lidar SLAM is steady indoors.
- Visual SLAM uses cameras.
- Long empty corridors confuse it.
- Moving people should not go into the map.

## A real example

A robot vacuum’s first slow round is SLAM. After that it knows the house.

## What people get wrong

People expect a perfect map on the first try. Drive slowly and close the loop.

## Check questions

1. Ask: What does SLAM do at the same time?
   Answer: It makes a map and finds itself in it.
2. Ask: What is loop closure?
   Answer: Seeing a known place again and correcting errors.

## Next

R58. Navigation
