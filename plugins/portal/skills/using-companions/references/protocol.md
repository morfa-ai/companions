# Consultation protocol

The tool descriptions and the server's working agreement cover billing, collecting a run, client-tool calls, replies, and cancelling. This file adds only what they do not say.

## Continuing a thread

Continue a Companion's thread with `consult(continue_from=<job_id>, prompt=<the next turn>)`. Portal keeps a thread only when thread gathering is on in `portal settings`; otherwise `continue_from` returns `threads_disabled`. Then, and against a Portal whose `consult` schema has no `continue_from`, start a fresh consult and carry the context in the prompt.

## Statuses

- `ambiguous`: show the candidates and retry with the intended stable id after the user or context resolves it.
- `decision`: fix the reported input problem before making a new call; there may be no job to poll.
- `failed` or `error`: explain the useful error message. Do not pretend a Companion answered.

## Errors

Errors from the Companions API use `{status: "error", reason, message, fix}`, with `fix` omitted when unavailable and `reason` always nonempty. Portal's own local refusals keep their typed status (such as `invalid`, `decision` or `root_not_admissible`) and carry at least a `message`; `reason` and `fix` may be absent. Read `message`, and `reason` when present; never parse `body`. A 422 rejection lists what the API currently accepts: relay it and adjust.

## Partial answers

A partial answer keeps status `complete` and reports `partial: true`. When present, `partial_reason` is `insufficient_balance`, `pause_cycle_cap` or `node_failure`, and `delivered_nodes` lists the delivered node names in graph order. `failed_nodes` holds `{node, stage_id, error_type}` objects. `skipped_nodes` reports gate skips whether or not the answer is partial. Older results omit fields they do not have; do not invent a reason or hint. For `insufficient_balance` and `pause_cycle_cap`, a hint says how to get the full answer: relay it, and act on `partial_reason`, never on the hint's wording.
