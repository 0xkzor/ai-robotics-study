# A13. Transformers and attention

AI course, part 2: Inside the model

## The idea

The transformer is the design behind most language models. Its key trick is attention. For each word, attention asks which other words matter here, and looks at those more. That lets it link words that are far apart.

## Picture it

In a noisy wedding hall you can still follow one friend’s voice. You give it attention and turn the rest down.

## Good to know

- The T in GPT stands for transformer.
- It reads many words at the same time, which is why fast chips help.
- Attention links words like he and it to the right person or thing.
- Longer text means much more linking work.

## A real example

In, the trophy didn’t fit in the bag because it was too big, attention helps link it to the trophy.

## What people get wrong

People think it reads left to right like us. When reading your message, it looks at all of it together.

## Check questions

1. Ask: What does attention do?
   Answer: It finds which other words matter for this word.
2. Ask: What does the T in GPT mean?
   Answer: Transformer.

## Next

A14. Context window: the AI’s desk
