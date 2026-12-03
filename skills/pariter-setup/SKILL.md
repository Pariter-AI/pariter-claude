---
name: pariter-setup
description: Set up Pariter for the current repo, or check a change against the app's business rules. Use when the owner asks to set up Pariter, write the app's rulebook, check whether a change breaks a rule, or asks who can see whose data, who can change what, or whether totals and prices are computed right.
---

# Set up Pariter and keep the rules

Pariter keeps an app's business rules in one rulebook: each rule in plain words, linked to the line of code that
enforces it, or marked when nothing enforces it. The rulebook lives in the repo as `RULES.md` and `.pariter/rules.json`.

## Setting up a repo

1. Call the `setup` tool first and follow the next step it returns. Show the owner the steps as a short checklist.
2. Write the rulebook with `rulebook_method`, then save it with `save_rulebook`. Cite the enforcing line for every rule
   and list the rules nothing enforces, worst first. A rule with no citation is usually a real gap: tell the owner.
3. Connect GitHub with `connect_github`. The owner installs Pariter's read-only GitHub App on the one repo they pick.
4. Prove one alert with `test_break` and `check_push`. The proof runs on a throwaway test branch.

Ask the owner before committing the rulebook to the default branch. Never push to the default branch without their
word, and never call the app's live address.

## Before committing a change

If the repo has a rulebook, run `check_method` on the change before committing it, and tell the owner which rules the
change touches and whether any of them is weakened or removed.

## Answering questions about the rules

- "What are the rules?": `rules`.
- "Did a push break one?": `breaks` lists pushes in the last 30 days that broke a rule.

## What Pariter does not do

Pariter never writes to the owner's repo, never deploys the app and never touches its database. Do not describe a result
as proof that the app is safe; say which rules were checked and what was found.
