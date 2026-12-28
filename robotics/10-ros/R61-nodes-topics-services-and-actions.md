# R61. Nodes, topics, services and actions

Robotics course, part 10: ROS and simulation

## The idea

A node is one small program. A topic is a channel where nodes send messages all the time. A service is a quick question and answer. An action is a long job with progress, which you can cancel.

## Picture it

Topic is radio. Service is a phone call. Action is ordering food and watching the rider come.

## Good to know

- Camera pictures go on a topic.
- Reset the counter is a service.
- Drive to the kitchen is an action.
- Nodes don’t need to know each other.

## A real example

The camera node publishes. The face finder and the recorder both listen. The camera doesn’t care.

## What people get wrong

People use a service for a job that takes a minute. Use an action.

## Check questions

1. Ask: Which one is for a long job with progress?
   Answer: An action.
2. Ask: Which one is like radio?
   Answer: A topic.

## Next

R62. Simulation first
