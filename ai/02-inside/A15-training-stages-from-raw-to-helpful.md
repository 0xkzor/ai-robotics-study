# A15. Training stages: from raw to helpful

AI course, part 2: Inside the model

## The idea

A chatbot is made in stages. First, pretraining: it reads a huge amount of text. Then fine tuning: it learns from good examples of answers. Then preference training: it learns which answers people or rules like better. Many models also practise hard problems with checkable answers.

## Picture it

School, then job training, then a manager who says do more of this and less of that.

## Good to know

- A raw model just continues text and is not a good helper.
- RLHF means reinforcement learning from human feedback.
- Reasoning models practise on problems like maths and code where the answer can be checked.
- Safety rules are taught here too.

## A real example

Ask a raw model, how do I cook rice, and it may reply with more questions, because it is only continuing a page of questions.

## What people get wrong

People think it learns from every chat live. The weights don’t change while you talk.

## Check questions

1. Ask: Name the first stage.
   Answer: Pretraining, reading a huge amount of text.
2. Ask: Does the model learn new weights while you chat?
   Answer: No.

## Next

A16. Thinking models and effort
