# A65. Automation

AI course, part 7: Build it and put it online

## The idea

An automation has a trigger, some steps and a result. When this happens, do that. Before you trust it, decide what happens when a step fails, and what happens if it runs twice.

## Picture it

Dominoes. But you must know what happens if one doesn’t fall.

## Good to know

- Trigger: a time or an event.
- Webhook: one app tells another at once.
- Retry: try again after a wait.
- Idempotent: running twice changes nothing extra.

## A real example

When an order comes, save it in the sheet, then message me. If the same order comes twice, save it once.

## What people get wrong

People test only the happy day.

## Check questions

1. Ask: What are the parts of an automation?
   Answer: A trigger, steps and a result.
2. Ask: What does idempotent mean?
   Answer: Running it twice has the same effect as once.

## Next

A66. Small, then real
