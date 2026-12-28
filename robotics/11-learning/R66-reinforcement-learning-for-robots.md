# R66. Reinforcement learning for robots

Robotics course, part 11: Robots that learn

## The idea

The robot tries things and gets points. More points for good moves. Usually it’s done in simulation with thousands of copies at once. This is how many four legged robots learned to walk so well.

## Picture it

Training a dog with treats, but with four thousand dogs at the same time.

## Good to know

- The points rule is called the reward.
- The behaviour it learns is called the policy.
- Robots cheat if the reward has a hole.
- Then you move it carefully to the real robot.

## A real example

Reward for speed only, and it learned to fall forward. That’s fast too.

## What people get wrong

People write a reward and forget to say, stay upright and be gentle.

## Check questions

1. Ask: What is a policy?
   Answer: The learned behaviour: what to do in each situation.
2. Ask: Why do robots cheat?
   Answer: Because they follow the reward exactly, even if it has a hole.

## Next

R67. Vision, language, action models
