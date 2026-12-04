---
name: using-companions
description: Use when an idea, problem, decision, draft, strategy, or ambiguity would benefit from another perspective, and suggest a Companion proactively when another view could change the result; also use when the user asks for a second opinion, a critique, or several independent views, or mentions Companions. Covers choosing and consulting Companions, running a structured perspective, presenting the answers honestly, and keeping lessons about working with Companions that the user approves. For several genuinely different creative directions, use the brainstorm skill.
---

# Using Companions

Companions are additional thinkers for everyday work. Use them where another point of view could change the result, not only for formal expert consultations. Users describe what they want and expect it to happen; they do not think in commands. This skill is the single home for how Companions work. The slash commands are thin entry points that defer to it.

## When to suggest a Companion

Suggest Companions when they bring a concrete benefit:

- pressure-testing a draft or decision;
- noticing a blind spot or hidden assumption;
- reframing a difficult problem;
- adding a relevant specialist or stakeholder perspective;
- generating genuinely different directions.

Say in one sentence why it would help and whom you would ask. Do not merely announce that a tool exists.

Skip Companions for routine facts, simple operations, or work you already know well, unless the user asks.

Pick the workflow by what the user needs:

- One opinion on one question: follow this file.
- Several independent views, a structured critique, or a decision that needs coverage: read [the perspective workflow](references/perspective.md) and follow it in full.
- Several genuinely different directions for creative work: use the `brainstorm` skill. Recommend it with a reason. The word "idea" alone is not a reason.

## Understand the input first

Everything downstream depends on the input, so judge it before you call `discover` or `consult`.

The user's input is proper when all three hold:

1. It states the outcome the user wants: a decision, a critique, a direction, an answer.
2. It contains, or points at, the actual material: the draft, the code, the document, the figures.
3. A Companion could act on it without context that only you hold.

When the input is proper, give the Companions the user's original material and words, not your summary of them. A summary keeps the claims and drops the concrete steps, and a Companion that reviews your summary is reviewing you. Keep that material as it is, and write the ground and the question around it as "How to speak to a Companion" says, with only what the Companion cannot see: expanded acronyms, constraints you know, and the exact point that needs another view.

When the input is not proper, help the user craft the message. When a missing piece would change the consultation and you cannot read it from the workspace or this conversation, ask the user one direct question for it, and keep asking until you understand the task. Then write the message as "How to speak to a Companion" says, with the original material wherever it exists. If you wrote parts of the message from your own understanding rather than from the user's words, show it to the user and let them correct it before you consult.

## How to speak to a Companion

### The register

One register, always: a colleague over a drink who owns the situation. Not a task description, not an interview, not a role-play. The Companion is the person; speak to them as them ("your company", "your product", "walk the room with me").

### The prompt shape: ground, then open

1. **Ground in one to three sentences, stated as settled.** "X runs. Y pays. The numbers are in." The ground carries the outcome, the context, and the constraints, with every acronym spelled out. No evidence lists, no sources, no qualifiers. Companions inherit the hedging reflex of the models they run on: any crack in the ground ("we believe", "early results suggest") invites them to re-litigate whether the thing works, and the run dies in audit mode. The user's material follows the ground as it is: attach it or point at it, and do not argue for it.
2. **One open question**, aimed at futures, not evaluation: "what could or should…", "what might be", "make it real". Never "assess", "validate", "check", "what's wrong with". When the user asks for a critique or a second opinion, ask it forward: "what would you change before this ships?"
3. **Freedom clause at the end:** "…or whichever question is more interesting for you." Opinionated minds do their best work on the thread they choose.

### What never goes in

- No explanation of who the Companion is, no "you are…", no role-play framing.
- No suggestions on how to answer, no requested structure, no forced perspective.
- No hedging, and no mention that hedging exists or was removed, in the prompt or in any attached document. Strip the warnings written for you, the agent, from the copy of a document that a Companion reads.
- No verdict requests. Asking a Companion "which is right" collapses the spread you paid for.

### When it audits, when it echoes

- **Audit drift**: the Companion grants the premise, then asks for validation, ratification, or more data. Do not argue, do not supply evidence. Next turn, force concrete world-building: "write the first deal", "walk the room with me", "what's hanging on the wall on day one", "who's the first stranger". Fiction and concreteness dissolve evaluation mode.
- **Noun capture**: every Companion converges on the vocabulary of the document you supplied. The first round on a document maps the document, not the space. From the second round, move follow-ups off the document's nouns and onto the Companion's own freshest noun: the thing it coined, not the thing it was handed.

### Rounds

- Run Companions as independent parallel threads, with no cross-talk, each continued in its own thread as [the consultation protocol](references/protocol.md) says.
- Follow-ups are short (one to three sentences), casual, on the single most alive thread from the last answer. Depth comes from the thread, not from longer prompts.
- One cross-pollination per cycle: pose one Companion's strongest move to a different Companion, as a toy ("purely for the fun of it").
- The condenser reads, not the orchestrator: when the host can start a subagent, let it condense each round. Collapse convergence hard, preserve divergence whole, and run a belief check every round: quote, per Companion, any hedging about the premise, any request for proof, any drift into verification. The belief check is the steering signal for the next round's register.

### The one-line version

Settled ground, one open future-question, freedom clause, zero meta; when it audits, make it build; when it echoes the document, steal its own newest noun; read with a condenser, belief-check every round.

## Choose whom to ask

`consult` never infers who answers. Every new consultation names its Companions explicitly; the API refuses a call that leaves a required field out and never fills it from a saved preference, a previous run, or a persona.

`main` is the one Companion who answers or leads; `participants` are the others. `list_params` lists every currently available mode with a one-line explanation and whether it needs `main`, `participants`, or both. Read it rather than memorising a table. A call missing a field is refused by the API, which names the field; relay that and adjust.

Entries are Companion names or `cmp_<uuid>` ids. `participants` also accepts `team_<uuid>` ids; the server expands a team to its members visible to the user. A bare name is always a Companion, never a team.

```
consult(mode="answer", main="Ada", prompt=...)
```

For an ordinary one-person question, use `mode="answer"` with `main=<the Companion>`. If the user has an everyday Companion, keep that choice in the memory file (see "Memory") and send it as `main` on each later call; do not re-ask once agreed, and never imply the choice is permanent. If none is agreed yet, propose one and agree with the user first. If the memory file names no everyday Companion and the host's own memory names one from an earlier version of this skill, propose moving it into the memory file once; after the move, the memory file decides.

When the user asks for Companions without naming one:

1. Clarify first if the input is not proper (above).
2. Call `list_companions` (free) and propose one or a few Companions, each with a one-line reason. If the tool advertises `view`, filter by the task first, `list_companions(view="companions", query=…, kind=…)`, read that one page, and continue with `next_cursor` only when the shortlist is insufficient or the user wants the full list. Otherwise call `list_companions()` and filter the complete roster yourself. Use `refs` for the full profiles of the shortlisted Companions.
3. You may also offer `discover`, which proposes a grounded setup (Companions, mode, reshaped prompt) and runs like `consult`. Suggest it; never push it as the main path.
4. Consult once the user agrees.

The everyday path is: clarify if needed, propose, consult. Keep friction low and add no steps the user did not need.

For several Companions, choose the group for this problem and pass every participant explicitly, plus `main` when the mode needs a lead. A saved everyday Companion may be one candidate, but it does not decide the group. Never reuse a previous group or team automatically; pass a `team_<uuid>` only when the user chose that team for this problem.

Continuing or cancelling a job (`get_answer`, `submit_tool_outputs`, `submit_reply`, `cancel_job`) needs no roster.

## Declare your tools

Declare, on every `consult`, the reusable client tools the host can currently execute. Companions use them to inspect files, search, and fetch resources themselves, which produces better-grounded answers. Skip declarations only when the host cannot execute any, or the question is fully self-contained. Keep the declarations in the host's normal persistent memory or configuration when supported, and reuse them. Do not assume which modes or combinations are enabled: if one is unavailable, the API rejects it and says what it accepts; relay that error. See [client tool declarations](references/client-tools.md).

## Confidential material

If the user's material is confidential and the `consult` tool takes `zdr`, ask the user, then send `zdr: "on"` on the `consult`. The account setting decides what a run may ask for; if the API refuses, relay its reason.

## Check what you remember

A remembered fact about Companions is a starting point, not the current state: the everyday Companion, a Companion's name, a mode, a lesson in the memory file. Companions are added, renamed, and retired, and modes change. The first time in a session that you rely on a remembered fact, check it with the free reads: `list_companions` for Companions, `list_params` for modes, models, settings, and limits. If the live result contradicts what you remember, follow the live result and see signal 1 under "Learn from experience".

## Present the result

Companion responses are source material, not final wording.

- Translate and compress each response into the user's language, level of detail, and preferred structure.
- Calibrate to the user's preferred tone of voice. Pitch the summary at that level instead of mirroring the Companion's sophistication, and keep the load-bearing nouns a Companion coined, explained in the user's words where needed.
- Use plain language, sentences, and meaningful headings by default.
- Preserve each Companion's distinct claim, reasoning, live tension, and disagreement. Translation must not flatten voices into consensus.
- Attribute every view. If several Companions answered, show their views separately, then add your own synthesis in a separate, labelled section.
- Offer the raw responses when the user wants nuance or detail.
- Never invent a Companion's answer when a run fails.

Compression removes repetition and throat-clearing while keeping the Companion's coined nouns, the mechanism, the hard constraint, and the price of admission.

Read the answers with care:

- One run is a hypothesis about a Companion, not a trait: what a single run showed about the Companion itself is a hypothesis. Present the substance of its answer as it stands.
- Agreement between Companions is weak evidence, not proof. A shared underlying model, a shared source, or the way the question was asked produces agreement on its own.
- The Companion that argues best is a reason to check harder, not a reason to trust it. When the user needs to know who is right, offer the settling test in [the perspective workflow](references/perspective.md).

## Memory

Portal keeps one memory file for working with Companions: `~/.portal/memory/companions.md`. Plugin updates never touch it.

- Read it the first time in a session that this skill runs. If it does not exist, nothing is recorded yet.
- It holds the user's everyday Companion and the lessons the user approved, in the format of [the learning reference](references/learning.md).
- Write to it only after the user agrees to the change. Create the file and its folder with the first approved entry.
- Read and write only this file. Never list, read, or change any other file in `~/.portal`; it holds the user's credentials.
- If the host refuses the write, tell the user once what you would have recorded, and continue without recording it.

This skill decides how the service works: tools, fields, modes, statuses. The memory decides what this user prefers: whom to ask, how to frame a question, how to present answers. When a lesson contradicts this skill on how the service works, follow this skill and propose changing the lesson.

## Learn from experience

Propose a new or changed lesson only when one of six signals fires:

1. **Service change**: a live read, a refusal, or a rule of this skill contradicts a recorded lesson or a saved choice.
2. **Lesson confirmed in real work**: a `[test]` or `[untested]` lesson was applied to the user's real task and the outcome is known.
3. **Lesson failed**: a lesson was followed and the outcome contradicted it.
4. **Repeat differs**: the same Companion, mode, and material gave a result that contradicts a recorded lesson.
5. **Same mistake twice**: you made the same mistake in operating Companions a second time.
6. **User correction**: the user told you to work with Companions differently from now on.

Before you propose, apply the signal's test in [the learning reference](references/learning.md). A signal fires only when every part of its test holds. Trivial or ambiguous events never fire one. The result of a settling test may also become a `[test]` lesson.

Record a lesson only after the user approves it. Give every lesson a date and one of the labels `[practice]`, `[test]`, `[self-report]`, or `[untested]`, defined in the learning reference. Never change a label to a stronger one without a new result. When you use a recorded lesson in advice to the user, state its label.

## First use and protocol

On first use, run the `/setup` flow: check the connection, show the roster from `list_companions` (one filtered page when the tool advertises `view`, the complete roster otherwise), explain how the system is used, and offer starting questions grounded in the user's recent work. Setup is free. Do not ask the user to clear or restart the session.

This plugin has no login step in the harness. A needs-auth state, or an `authenticate` tool appearing on this server, means the local Portal daemon refused the connection: do not call that tool. Run `portal status`, then reconnect in `/mcp`. A 503 from this server means the daemon could not pin the connection to one process and will accept a retry; it is not an outage. Reconnect in `/mcp`, or retry the call once.

Only `consult` and `discover` bill. `consult` returns a receipt with a `job_id`, never the answer: collect every run with `get_answer`, the only tool that returns content. `pending` means still running, not lost; never repeat `consult` to retrieve it. For `pending`, `requires_action`, `needs_reply`, and other states, and for cancelling a job, follow [the consultation protocol](references/protocol.md).
