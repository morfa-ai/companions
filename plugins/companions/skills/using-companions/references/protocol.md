# Consultation protocol

The tool descriptions and the server's working agreement cover billing, collecting a run, client-tool calls, replies, and cancelling. This file adds only what they do not say.

## Continuing a thread

Continue a Companion's thread with `messages`: the turns you already hold, ending with the next user turn, sent as given.

## Statuses

- `ambiguous`: show the candidates and retry with the intended stable id after the user or context resolves it.
- `decision`: fix the reported input problem before making a new call; there may be no job to poll.
- `failed` or `error`: explain the useful error message. Do not pretend a Companion answered.

## Errors

Remote error results use `{status: "error", http_status, body}`, where `body` is the API's error response as sent. Read the error type and message inside it: `body.details` carries `error_type` and `message`, and a framework error carries `body.detail` instead (a message string or a list of validation errors). A 422 rejection lists what the API currently accepts: relay it and adjust.

## Partial answers

A partial answer keeps status `complete` and reports `partial: true`. `failed_nodes` holds `{node, stage_id, error_type}` objects. `skipped_nodes` reports gate skips whether or not the answer is partial. Older results omit fields they do not have; do not invent a reason.
