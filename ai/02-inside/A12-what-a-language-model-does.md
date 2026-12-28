# A12. What a language model does

AI course, part 2: Inside the model

## The idea

A large language model does one simple thing very well: it predicts the next token, then the next, then the next. To predict well across the whole internet, it had to learn grammar, facts, styles, code and some reasoning. So a simple game led to a wide skill.

## Picture it

You know when a friend starts a sentence and you can finish it? Do that with nearly everything ever written.

## Good to know

- LLM means large language model.
- It writes one token at a time.
- It chooses from a list of likely next tokens.
- After that first training it is trained more, to be helpful and follow instructions.

## A real example

Say, the capital of France is. The likely next token is Paris. The same trick, much deeper, writes a whole program.

## What people get wrong

People say it only predicts words, so it can’t think. Or they say it thinks just like us. Both are too simple. Predicting well needs real structure inside.

## Check questions

1. Ask: What does a language model predict?
   Answer: The next token.
2. Ask: Why did it learn facts and grammar?
   Answer: Because it needed them to predict text well.

## Next

A13. Transformers and attention
