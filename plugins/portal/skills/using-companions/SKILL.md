---
name: using-companions
description: Use when an idea, problem, decision, draft, strategy, or ambiguity would benefit from another perspective, and suggest a Companion proactively when another view could change the result; also use when the user asks for a second opinion, a critique, several independent views, or a brainstorm, or mentions Companions. Covers choosing and consulting Companions and presenting their answers honestly.
---

# Using Companions

## When to suggest a Companion

Suggest a Companion when another view could change the result: a draft or decision to pressure-test, a blind spot, a hard problem to reframe, a specialist or stakeholder angle. Say in one sentence why it would help and whom you would ask. Skip Companions for routine facts and work you already know well, unless the user asks.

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

The everyday path is: clarify if needed, propose, consult. Keep friction low and add no steps the user did not need.

Unless the user already named the Companions, asked you to choose, or gave standing permission, propose whom to ask from `list_companions`, with a one-line reason for each, and consult once the user agrees:

- **One Companion** for a quick second opinion or a focused question.
- **Two to three Companions** whose perspectives differ in a useful way, when disagreement, critique, or coverage matters.

When routing is unclear, offer `discover`; never push it as the main path.

For independent views, run a separate `answer` consultation for each Companion, with that Companion as `main` and the same frame, mode, and settings, so that none sees another's answer before replying. For several genuinely different directions, such as a brainstorm, run rounds as "Rounds" says; after each round, show the user the condensed directions and stop, and let the user's reaction steer the next round. Write the client tools you declare as [the client tool declarations](references/client-tools.md) show.

## Present the result

Companion responses are source material, not final wording.

- Compress each response into plain language and meaningful headings, at the user's vocabulary, level of detail, and tone of voice; do not mirror the Companion's sophistication.
- Remove repetition and throat-clearing, and keep the load-bearing nouns a Companion coined (explained in the user's words where needed), the mechanism, where it breaks, and the price of admission.
- Preserve each Companion's distinct claim, reasoning, live tension, and disagreement. Never average disagreement away: disagreement is the signal.

When several Companions answered, present:

1. each translated perspective in its own attributed section;
2. shared ground, stated briefly, without treating agreement as proof;
3. the important tensions or incompatible assumptions;
4. your own synthesis, labelled as yours: what the combined views imply for the user's task, not a fabricated consensus.

Read the answers with care:

- One run is a hypothesis about a Companion, not a lasting trait. Present the substance of its answer as it stands.
- Agreement between Companions is weak evidence, not proof. A shared underlying model, a shared source, or the shape of the prompt produces agreement on its own.
- The Companion that argues best is a reason to check harder, not a reason to trust it.

### The settling test

When the user needs to know which Companion is right rather than which argues best, offer a settling test, and run it only when the user agrees:

1. Pick a closed case with a known outcome that the Companions cannot look up: a past decision of the user's whose result is known, or a bug that is already fixed.
2. Give every Companion the same case, stated as settled and without its known result, with the same frame and settings, and one question about what they would do, without the freedom clause, so that every answer can be compared with the outcome.
3. Run each Companion at least twice, each run a fresh consult, not a continued thread.
4. Compare each answer with the known outcome, and report how each Companion did on each run as a finding for that kind of case, not as a lasting trait.

## First use and protocol

On first use, run the `/setup` flow. Do not ask the user to clear or restart the session. For statuses, errors, and partial answers that the tools do not explain, follow [the consultation protocol](references/protocol.md).

This plugin has no login step in the harness. A needs-auth state, or an `authenticate` tool appearing on this server, means the local Portal daemon refused the connection: do not call that tool. Run `portal status`, then reconnect in `/mcp`. A 503 from this server means the daemon could not pin the connection to one process and will accept a retry; it is not an outage. Reconnect in `/mcp`, or retry the call once.
