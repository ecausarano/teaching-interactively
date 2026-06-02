# teaching-interactively

A Claude Code plugin that adds a Socratic teaching workflow for deep concept mastery.

## What it does

After implementing a feature, reviewing a PR, or exploring a new concept, trigger this skill to run a structured learning session. It won't let you move on until you've demonstrated you actually understand what was built and why.

Inspired by [ThariqS's Learn Quiz gist](https://gist.github.com/ThariqS/1389dcdff9eba4789887a2211370f06b).

## Installation

```
claude plugin install ./teaching-interactively
```

Or once published to GitHub:

```
claude plugin install ecausarano/teaching-interactively
```

## Usage

Invoke it explicitly after a Superpowers development session:

```
Let's do a learn-quiz on what we just built
```

Or trigger the skill directly:

```
/teaching-interactively
```

## Skills

- **teaching-interactively** — Socratic teaching with incremental mastery gates, active quizzing, and a session-end checklist.
