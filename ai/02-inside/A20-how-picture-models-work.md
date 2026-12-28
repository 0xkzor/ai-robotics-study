# A20. How picture models work

AI course, part 2: Inside the model

## The idea

Most picture makers use diffusion. In training, the model sees pictures with noise added and learns to remove the noise. To make a picture, it starts from pure noise and cleans it step by step, guided by your words.

## Picture it

A sculptor who sees a statue inside a rough stone and slowly takes away what isn’t statue.

## Good to know

- Each step removes a bit of noise.
- Your words steer each step.
- A number called a seed sets the starting noise.
- Newer systems mix this with language models, so they write text in pictures much better.

## A real example

The same prompt with the same seed gives nearly the same picture. Change the seed, and you get a new one.

## What people get wrong

People think it cuts and pastes from other photos. It builds from noise using what it learned.

## Check questions

1. Ask: What does a diffusion model start from?
   Answer: Pure noise.
2. Ask: What does a seed do?
   Answer: It sets the starting noise, so you can repeat a result.

## Next

A21. Parameters, open models and small models
