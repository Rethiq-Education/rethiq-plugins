# Test requests: make-study-materials

For our own review of this skill. ChatGPT doesn't read this file. The categories follow OpenAI's skills guide (direct, indirect, incomplete, should-not-activate, edge).

## Direct

Names the task outright; the skill should activate.

- Make a Rethiq study pack from my latest lecture
- Make me a mind map of week 3 and save it to Rethiq.

## Indirect

Describes the need without naming the task; the skill should activate.

- I need revision notes for the IS-LM lecture.
- Turn my week 2 reading into flashcards.

## Incomplete

Missing details; the skill activates, makes a reasonable assumption and says what it assumed.

- Make me a pack.
- Slides please.

## Should not activate

Belongs to another skill (named in brackets) or to no Rethiq skill.

- What is the IS curve? (study-from-my-sources)
- Quiz me on my existing pack (practice-and-feedback).

## Edge cases

Expected behaviour after the colon.

- Make it longer than 600 words: keeps the summary to 600 words (Rethiq refuses more) and offers revision notes for more detail.
- Make a pack for a course that doesn't exist: lists the real courses and picks or asks.
- Save is refused with a 422: fixes the listed items and saves again, citing only retrieved passages.
- Answer the Rethiq quiz for me: declines; only the learner answers, in the quiz panel.
