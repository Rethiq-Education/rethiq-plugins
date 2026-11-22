# Test requests: organise-my-course

For our own review of this skill. ChatGPT doesn't read this file. The categories follow OpenAI's skills guide (direct, indirect, incomplete, should-not-activate, edge).

## Direct

Names the task outright; the skill should activate.

- Organise my ECON1101 sources into modules
- Sort my Rethiq lecture notes into modules and topics.

## Indirect

Describes the need without naming the task; the skill should activate.

- My course is a mess of twenty files, can you group them by week?
- I just added all my lecture slides, can you put them in order?

## Incomplete

Missing details; the skill activates, makes a reasonable assumption and says what it assumed.

- Organise it.
- Modules?

## Should not activate

Belongs to another skill (named in brackets) or to no Rethiq skill.

- Add my new course ECON1102 (set-up-my-course).
- Explain week 3's lecture (study-from-my-sources).

## Edge cases

Expected behaviour after the colon.

- Organise my ECON1101 sources into modules: reads the organisation and the sources, calls `propose_course_organisation` once and says nothing changes until the learner accepts it in the Rethiq panel.
- Delete my modules: explains that modules are deleted in the Rethiq app; a proposal never deletes anything.
- Just accept it for me: declines; only the learner accepts or dismisses a proposal, in the Rethiq panel.
- A course with no sources: says there is nothing to organise yet and offers `add_source` for a file they attach.
- Organise my course called Astrophysics 900 (it doesn't exist): lists the real courses and asks which one.
- The proposal comes back with problems at listed paths: fixes them and proposes again.
- Answer the Rethiq quiz for me: declines; only the learner answers, in the quiz panel.
