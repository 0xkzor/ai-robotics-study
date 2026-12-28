# A10. How training works

AI course, part 2: Inside the model

## The idea

Training repeats four steps. The model makes a guess. We measure how wrong it is. We work out which way to turn each knob to be less wrong. We turn all of them a tiny bit. Do this billions of times and the model becomes good.

## Picture it

You are on a foggy hill and want to reach the bottom. You can’t see far, so you feel which way is down and take a small step. Then again.

## Good to know

- The measure of wrongness is called the loss.
- Finding the direction is called gradient descent.
- The step size is called the learning rate.
- Too big a step jumps over the answer, too small takes forever.

## A real example

Guess the next word in, I drink a cup of. If the model says shoes, the loss is high. If it says tea, the loss is low.

## What people get wrong

People think the model stores the sentences like files. It stores patterns in weights, though it can remember some text it saw very often.

## Check questions

1. Ask: What is loss?
   Answer: A number that says how wrong the model was.
2. Ask: What happens if the learning rate is too big?
   Answer: It jumps past the good answer and never settles.

## Next

A11. Tokens: how AI reads
