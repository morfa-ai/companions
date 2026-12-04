# Perspective

Use Companions as additional thinkers, then turn their responses into an answer the user can act on. Use this workflow for a structured second opinion, a critique, or several independent views.

## Stage 0: Frame the question

Judge the input as "Understand the input first" in `SKILL.md` says. Clarify only what materially affects the consultation:

- the outcome or decision;
- concrete context and relevant material;
- constraints and non-negotiables;
- whether the user wants exploration, critique, extension, or a recommendation;
- ambiguous acronyms, shorthand, or assumptions.

For a critique, include the draft or artifact itself and ask forward, as "How to speak to a Companion" in `SKILL.md` says: what the Companion changes before this ships.

## Stage 1: Agree whom to ask

Recommend one to three Companions whose perspectives differ in a useful way, and say why each fits. Use one for a quick second opinion; use several when disagreement or coverage is valuable.

Agree the Companions with the user, unless they already named them, asked you to choose, or gave standing permission. For one Companion, the user's everyday Companion is the natural proposal. For several, choose the group for this problem and pass every participant explicitly, as "Choose whom to ask" in `SKILL.md` says. When routing remains unclear, offer `discover`.

## Stage 2: Consult independently

Give every Companion the same complete frame, the same mode, and the same settings. Do not reveal one Companion's answer to another before each has answered. Continue each Companion in its own thread, as "Rounds" under "How to speak to a Companion" in `SKILL.md` says. Declare the client tools the host can execute on every consultation; see [client tool declarations](client-tools.md).

Use separate `answer` consultations, each with that Companion as `main`, for separate one-person views. Each `consult` returns a receipt; collect every run with `get_answer`. Never simulate a Companion when the service is unavailable.

## Stage 3: Translate without flattening

Compress each response into the user's vocabulary and level of detail:

- replace vague abstraction with concrete language, and keep the load-bearing nouns the Companion coined;
- keep the core reasoning, where it breaks, and the price of admission;
- preserve real disagreement; do not average it away, because disagreement is the signal;
- attribute each view to its Companion.

Do not paste raw output. Offer the raw responses if the user wants the original nuance. Calibrate to the user's preferred tone of voice.

For several Companions, present:

1. each translated perspective in its own short section;
2. shared ground, stated briefly, without treating agreement as proof (see "Read the answers with care" in `SKILL.md`);
3. the important tensions or incompatible assumptions;
4. your synthesis, labelled as yours: what the combined views imply for the user's task.

The synthesis is your judgment, not a fabricated consensus.

## The settling test

When the user needs to know which Companion is right rather than which argues best, offer a settling test:

1. Pick a closed case with a known outcome that the Companions cannot look up: a past decision of the user's whose result is known, or a bug that is already fixed.
2. Give every Companion the same case without the outcome, with the same frame and settings: the case stated as settled, without its known result, and one question about what they would do, without the freedom clause, so that every answer can be compared with the outcome.
3. Run each Companion at least twice.
4. Compare each answer with the known outcome, and report how each Companion did on each run.

Start the test only when the user agrees to it. Report its result as a finding about each Companion for that kind of case, not as a lasting trait.
