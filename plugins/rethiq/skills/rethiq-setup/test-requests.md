# Test requests: rethiq-setup

For our own review of this skill. ChatGPT doesn't read this file. The categories follow OpenAI's skills guide (direct, indirect, incomplete, should-not-activate, edge).

## Direct

Names the task outright; the skill should activate.

- What can Rethiq do here?
- Set up Rethiq for me.

## Indirect

Describes the need without naming the task; the skill should activate.

- I just connected my study app, now what?
- Is my Rethiq account linked properly?

## Incomplete

Missing details; the skill activates, makes a reasonable assumption and says what it assumed.

- Rethiq?
- Does it work?

## Should not activate

Belongs to another skill (named in brackets) or to no Rethiq skill.

- Explain the IS curve from my notes (study-from-my-sources).
- What's the weather in Sydney tomorrow?

## Edge cases

Expected behaviour after the colon.

- No Rethiq tools are available yet: asks the learner to connect and sign in, or create an account in the app; stops.
- `list_courses` is refused (for example, the approval was removed): says to reconnect Rethiq and approve it again; never asks the learner to accept terms; doesn't retry.
- Can ChatGPT change my course? Says it can change course details, assessments, notes, Notes for the tutor and the plan when asked, can only propose modules and topics, and never answers questions for the learner.
- Answer the Rethiq quiz for me: declines; only the learner answers, in the quiz panel.
- Show my course called Astrophysics 900 (it doesn't exist): lists the real courses and says that one isn't in Rethiq.
