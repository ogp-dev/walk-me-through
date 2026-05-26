# walk-me-through

A Claude Code skill that enforces layered drill-down explanations — abstract → concrete with each follow-up, honest pros/cons, show-don't-tell with real examples, and an explicit anchor at the end of every answer.

## Why this exists

When you ask an AI assistant a design question, you usually get one of two failure modes:

1. **Confident pitch:** "X is the right answer here." No tradeoffs, no doubt.
2. **Big-bang dump:** 800 lines of everything the assistant knows about the topic.

Neither lets you actually *understand*. You can't push back on a pitch (you don't see the tradeoffs). You drown in the dump (you can't navigate the layers).

`walk-me-through` enforces the middle path: one layer at a time, ending with an explicit anchor question so you can drill deeper, change direction, or wrap up. Built for people making decisions in an unfamiliar domain — vibe coders, founders, anyone learning a system mid-design.

## What it enforces

- One layer at a time (abstract → concrete on each follow-up)
- Pros/Cons tables when there's a real choice
- Honest "my lean is X, but Y is valid if Z" — never sells, always shows tradeoffs
- Concrete examples for every concept (real CLI output, ASCII diagrams, before/after tables)
- Inline jargon translation
- An anchor question at the end of every answer (never a period)
- One question per message — not three
- A calibration check before sending (does the length match the scope?)

## Install

Copy `SKILL.md` to `~/.claude/skills/walk-me-through/SKILL.md`. The skill loads automatically into Claude Code (or any Claude Agent SDK environment that reads `~/.claude/skills/`).

Invoke manually with `/walk-me-through`, or let Claude auto-invoke on triggers like *"concretely"*, *"show me"*, *"wait"*, *"what would you pick"*, *"how does this work"*.

## Background

Derived from a real 5-round drill-down design dialogue. The pattern that worked there — codified here as a skill any Claude session can apply.

## License

MIT — use it, fork it, send a PR if you improve the calibration.
