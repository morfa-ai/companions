# Learning from experience

This file holds the labels, the format of the memory file, and the six signals for keeping lessons about working with Companions. Lessons live in the memory file `~/.portal/memory/companions.md` that `SKILL.md` names, never in the plugin's files or the user's project.

## Labels

Every lesson carries one label that says how it is known:

- `[practice]`: confirmed in the user's real work, or a rule the user gave.
- `[test]`: the result of a deliberate test; treat it as a hypothesis.
- `[self-report]`: what a Companion says about itself, including its profile from `list_companions` or `refs`; not verified.
- `[untested]`: a recommendation nobody has tried yet.

When you are unsure which label fits a lesson you found yourself, pick the weaker one. A label becomes stronger only with a new result:

- `[untested]` or `[self-report]` becomes `[test]` after a deliberate test of that point, such as a settling test.
- `[test]` or `[untested]` becomes `[practice]` after the lesson worked in the user's real task (signal 2).

A label may become weaker whenever the evidence says so (signals 3 and 4).

Do not record a trait of a Companion after one run. One run cannot tell a stable trait from chance. A trait needs the same task given at least twice with the same result, and then it is `[test]`.

## The memory file

The file holds the everyday Companion and the lessons, nothing else:

```text
# Companions memory

Everyday Companion: <name> · agreed <YYYY-MM-DD>

## Lessons

Companions lesson · <YYYY-MM-DD> · <label> · <the lesson, one sentence> · Source: <what happened>
```

Example lesson:

```text
Companions lesson · 2026-11-25 · [test] · Ada finds missing rollback steps in database migration plans. · Source: two runs on the same migration plan; both named the same two missing steps.
```

Keep the record short. Merge lessons that say the same thing. Propose removing a lesson whose Companion or mode is gone, or that the user no longer needs.

The user may ask you to record a lesson at any time. A rule the user gives is always `[practice]`, recorded in the user's words.

## The six signals

A signal fires only when every part of its test holds. If any part is unclear, it does not fire. These never fire a signal: a reworded answer, a slow run, a one-off preference for one request, a first mistake, a transient error that a retry fixes, a new Companion that no lesson or saved choice mentions.

### 1. Service change

Definition: the live service, or a rule of `SKILL.md`, no longer matches a recorded lesson or a saved choice.

Test:

1. You saw it in this session: in a tool result (`list_companions`, `list_params`, or a refusal that names a Companion, mode, setting, or limit), or in a rule of `SKILL.md` about how the service works.
2. It concerns something that a recorded lesson or a saved choice names: the everyday Companion, or a Companion, mode, setting, limit, or tool that a lesson names.
3. The difference is real: renamed, refused, replaced, contradicted, or missing after a search by name (`list_companions(view="companions", query=<name>)` when the tool advertises `view`, the complete roster otherwise). A name absent from one page is not missing. A wording change in a description is not a difference.

Fires: the everyday Companion "Ada" is absent from `list_companions`, and a search by name finds no renamed entry. Propose removing or updating every lesson that names Ada, and ask the user to choose a new everyday Companion.

Does not fire: `list_companions` shows three new Companions that no lesson mentions. Mention them only if they fit the current task.

### 2. Lesson confirmed in real work

Definition: a `[test]` or `[untested]` lesson held up in the user's real task.

Test:

1. You applied the lesson on purpose to choose a Companion, a mode, or a framing.
2. The task was the user's real work, not a trial, demo, or test run.
3. The outcome is known: the user said whether the result helped, or acted on it, or a later fact in this session shows it, such as a test that passes or a plan the user adopts.
4. The outcome matches what the lesson predicts.

Fires: the lesson "[test] Ada finds missing rollback steps in database migration plans" led you to ask Ada about the user's real migration; Ada named a missing rollback step, and the user added it to the plan. Propose raising the label to `[practice]`.

Does not fire: you applied the lesson, delivered Ada's answer, and the user moved on without saying whether it helped. The outcome is not known.

### 3. Lesson failed

Definition: a lesson was followed and the outcome contradicted it.

Test:

1. You followed the lesson on purpose.
2. The run returned `complete` without `partial: true`. A partial, `failed`, `error`, `cancelled`, or insufficient-credit result is a service event, not a failed lesson.
3. The user said the result missed the point the lesson predicts, or a later fact in this session contradicts the lesson, such as a test that fails or a document that shows the opposite.

Fires: the lesson "[practice] Use Bo for security review of Go code" led you to ask Bo; the user said Bo's review missed the injection flaw they cared about and that it was not useful. Propose narrowing the lesson to when it holds, or removing it.

Does not fire: Bo's answer was shorter than usual but the user found it useful. The lesson did not fail.

### 4. Repeat differs

Definition: a repeated run contradicts a recorded lesson.

Test:

1. Same Companion, same mode, same settings, and the same material as the runs the lesson rests on.
2. The question asks for the same thing; only its wording may differ.
3. The new result contradicts the lesson on the point it records, not only in wording, order, or length.

Fires: the lesson "[test] Ada advises against splitting a service for teams under five people" rests on two runs; a third run with the same frame and material advises splitting. Propose rewriting the lesson as a description of the disagreement, or removing it.

Does not fire: the repeat reached the same advice in different words, or the user changed the material between the runs.

### 5. Same mistake twice

Definition: you made the same mistake in operating Companions a second time.

Test:

1. It is a mistake of yours: a refused call, a wrong mode, a missing field, a wrong Companion, a `consult` repeated to collect a result, or an answer presented in a way the user had to correct.
2. It has the same cause as an earlier occurrence: the same refusal reason, or the same wrong field, mode, Companion, or way of presenting.
3. The earlier occurrence happened in this conversation or is in the memory file.

Fires: a second `consult` in this conversation is refused because a mode that needs `participants` was sent with `main` only. Propose a pitfall lesson: "check in `list_params` which fields a mode needs before the first call."

Does not fire: the first such refusal. Fix it and continue. A 503 that a retry fixes is not a mistake.

### 6. User correction

Definition: the user told you to work with Companions differently from now on.

Test:

1. The user said it explicitly.
2. It is about working with Companions: whom to ask or avoid, how to frame a question, or how to present answers.
3. It applies beyond the current request: the user said so ("always", "from now on", "next time", "never"), or named a kind of task or a Companion it applies to ("for my drafts", "Bo"). A request to stop one consultation is a cancel, not a correction.

Fires: "Don't send my drafts to Bo, he always rewrites the tone. Use Ada for drafts." Propose a `[practice]` lesson in the user's words.

Does not fire: "Make this summary shorter," or "Use Ada this time." Both apply to the current request only.

## Proposing a change

Propose after the user's current task is done, never in the middle of it. Put every proposal from one task in one short message. For each proposal, give:

1. what happened, with the evidence: the tool result or the user's words;
2. the action: add, raise a label, lower a label, rewrite, or remove;
3. the lesson as you would record it, with its date and label.

Record nothing until the user approves. If the user declines, do not propose the same change again in this conversation. Never raise a label without a new result.
