# A63. Databases

AI course, part 7: Build it and put it online

## The idea

A database is a set of tables that many people can use at the same time. Each row is one thing. Each column is one fact. Rows get an ID so tables can be joined. Rules in the database decide who can see which row.

## Picture it

A cupboard with labelled drawers and a guard.

## Good to know

- Primary key: the row’s own ID.
- Foreign key: a link to a row in another table.
- Row level security: rules for each row.
- Backups: copies for bad days.

## A real example

A bills table has amount, date and person ID. The person ID links to the people table.

## What people get wrong

People test with one user and never notice that everyone can see everything.

## Check questions

1. Ask: What is a primary key?
   Answer: The ID that belongs to one row.
2. Ask: What does row level security do?
   Answer: It decides who can see or change each row.

## Next

A64. Keeping an app safe
