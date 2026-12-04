---
name: brainstorm
description: Use when the user asks to brainstorm, or when creative work would materially benefit from several genuinely different directions; recommend it with a concrete reason and proceed only if the user accepts. A Companion-led brainstorm that keeps the human in control through three review checkpoints.
---

# Brainstorm

Run a human-steered brainstorm with Companions. Produce a few understandable directions, not an implementation. If the user asked to brainstorm, begin. If creative work only suggests a brainstorm would help, recommend it with a reason and continue normally if the user declines. The word "idea" alone is not a reason.

## Principles

- Keep every idea tied to the original problem.
- Generate independently before combining.
- Compress before every human review.
- Treat the user's reactions as new material.
- Prefer a few different mechanisms over many cosmetic variants.
- Preserve meaningful disagreement and live tension.
- You orchestrate. Companions are thinkers; they do not own the workflow or speak for the user.
- Calibrate to the user's preferred tone of voice.

Compression rewrites an idea so it is understandable in one reading: ordinary words, concrete behavior, an explicit connection to the problem, and the price of admission. It may remove repetition, but must not change the mechanism, strip a coined noun that carries the idea, erase a constraint, or state as settled what a thinker left open.

## Set up the brainstorm

Judge the input as the `using-companions` skill says under "Understand the input first". The whole brainstorm rests on it.

Choose meaningfully different Companions with the user and keep them for the whole brainstorm:

- **Minimal:** 2 thinkers, 1 idea each. Recommend this first.
- **Moderate:** 3 thinkers, 1–2 ideas each.
- **Extensive:** 5 thinkers, distinct ideas without a fixed quota.
- **Custom:** the user chooses both values.

Explain that the number of thinkers controls the diversity of perspectives and ideas per thinker control depth. The user approves both values and the Companions before any consultation. Every consultation names its thinkers explicitly, as `participants` (or a chosen `team_<uuid>`), plus `main` where the mode needs a lead; the server infers nothing from a saved or previous group. The `using-companions` skill says more under "Choose whom to ask".

If Companions is unavailable or no suitable thinkers exist, stop and say so. Do not silently replace them with ordinary subagents.

Declare the client tools the host can execute on every consultation, so thinkers can read the actual project instead of relying on the charter alone. See [client tool declarations](references/client-tools.md). Each `consult` returns a receipt with a `job_id`; collect every run with `get_answer`.

Write the human-facing files under:

```text
docs/companions/brainstorm/<slug>/
  00-charter.md
  01-first-ideas.md
  02-developed-ideas.md
  03-final-ideas.md
  working/              optional raw notes and traceability
```

The four numbered files must stand on their own. Keep raw output in `working/` only when useful.

## Stage 0: Charter

Draft `00-charter.md` in plain language:

- the problem and why it matters;
- what already exists and runs;
- hard constraints and what is out of scope;
- the exact point that needs new directions;
- the approved thinkers and idea counts.

**Checkpoint 1:** Show the charter and stop. Generate no ideas until the user corrects or approves the frame.

## Stage 1: Independent ideas

Write to every thinker as the `using-companions` skill says under "How to speak to a Companion": the charter's problem, context, and constraints as the ground, the relevant material as it is, and one open question about what to build or change next, with no idea count or format in the prompt. Keep the agreed number of ideas for your own selection, and when a thinker's count is above one, draw a further distinct direction with a short follow-up in the same thread. Consult them independently, so none sees another's first ideas.

Pool, deduplicate, and compress the responses into `01-first-ideas.md`. Each idea has:

- **The idea:** a complete explanation in two to four sentences;
- **How it helps:** its explicit connection to the problem;
- **Price of admission:** what you have to give up or commit to for this to work.

**Checkpoint 2:** Show the file and stop. Invite free-form reactions: useful, wrong, missing, surprising, worth combining. Append a plain-language summary of the feedback, and clarify only meaning that is uncertain.

## Stage 2: Develop and cross-pollinate

Continue each thinker in its own thread, as the `using-companions` skill says under "Rounds" of "How to speak to a Companion": a short, casual follow-up of one to three sentences on the single most alive thread of its first answer, steered by what the user reacted to. Pose at most one other thinker's strongest move as a toy ("purely for the fun of it, what if…"). Never paste the full set of idea cards into the prompt. Combining ideas is optional; do not create hybrids for their own sake.

Compress the result into `02-developed-ideas.md` with the same self-contained card structure. A reference or a lineage never substitutes for explaining the idea.

**Checkpoint 3:** Show the file and stop. Ask what should move forward, change, stay distinct, or be dropped. Summarize the user's guidance; silence about an idea is not rejection.

## Stage 3: Converge

Ask the same thinkers what would have to change first to make each remaining direction real. Judge the answers yourself for clarity, relevance, distinctness, and the price of admission. Then write `03-final-ideas.md` for someone who has read only the problem. Begin with a short restatement of the problem, and keep the smallest set that preserves genuinely different useful directions.

Each final idea includes:

- **The idea:** what changes and how it works;
- **Why it addresses the problem:** the direct connection;
- **What makes it distinct:** its different mechanism or assumption;
- **Price of admission:** what you have to give up or commit to;
- **First move:** the concrete piece to build or cut on day one to make it real.

Leave out debate logs, votes, opaque ids, unexplained metaphors, and claims of validation by agreement between Companions.

Loop only when the user asks or their feedback materially changes the problem. Return to the earliest affected checkpoint, and never continue the Companion discussion while waiting for the user.
