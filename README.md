# ai-reel-director

A Claude skill that directs viral-style AI video reels and short films from idea to post: an identity line, a proven viral mechanic, a director's brief, copy-paste prompts (character sheets, location plates, multi-shot video scenes), a generation and credit plan, fixes for bad takes, an edit plan with match cuts, and a batch-of-10 posting loop.

It works with any generator; the defaults target the Higgsfield stack (Soul Cinema, Seedream 5.5, Seedance 2.6, HappyWan), snapshot December 2026.

No process guarantees a viral video. This one raises the odds and the speed; volume does the rest.

## Install

Claude Code: copy this folder to `~/.claude/skills/ai-reel-director/`.

Claude.ai: zip the folder and upload it as a skill.

Then ask for something like "make me a viral AI reel for my bakery" or "fix this Seedance prompt, the robot looks creepy".

## What's inside

| Path | What it holds |
|---|---|
| `SKILL.md` | The workflow, modes and the Reel Pack output format |
| `references/mechanics.md` | Viral mechanics library and how to break down a reference reel |
| `references/prompt-anatomy.md` | Prompt templates and camera, lens, light and sound vocabulary |
| `references/models.md` | Model choices, resolution and credit budgeting |
| `references/fix-and-edit.md` | Common failures and fixes, the edit plan |
| `references/growth-loop.md` | Identity line, first month, batch tracking and review |
| `assets/batch-tracker.csv` | Tracker template for posted reels |
| `evals/` | 3 test cases in the `claude plugin eval` layout |

## Test results (iteration 1, 28 Dec 2026)

| Test | With skill | Without skill |
|---|---|---|
| Bakery brand reel | 8/8 | 2/8 |
| Selfie: kid astronaut dream | 8/8 | 1/8 |
| Fix a creepy robot take | 7/7 | 3/7 |

Run them yourself from this folder: `claude plugin eval . --allow-tools Write,Edit,Bash`.

## Source

The method is distilled from the live masterclass "The Only AI Video Strategy You Need In 2027" by [kaye.creatives](https://www.instagram.com/kaye.creatives) ([YouTube](https://www.youtube.com/watch?v=k8B_JP7zym8)) and her [published prompt guide](https://higgsfield.ai/ab/vkvwbb). This skill teaches the structure and thinking; it does not reproduce her prompts.
