# Test requests: practice-and-feedback

For our own review of this skill. ChatGPT doesn't read this file. The categories follow OpenAI's skills guide (direct, indirect, incomplete, should-not-activate, edge).

## Direct

Names the task outright; the skill should activate.

- Quiz me on my latest Rethiq study pack
- Give me 10 questions on week 2.

## Indirect

Describes the need without naming the task; the skill should activate.

- I want to test myself before Friday.
- Let's go through my flashcards.

## Incomplete

Missing details; the skill activates, makes a reasonable assumption and says what it assumed.

- Quiz me.
- Cards?

## Should not activate

Belongs to another skill (named in brackets) or to no Rethiq skill.

- What am I getting wrong? (review-my-gaps)
- Plan my week (plan-my-week).

## Edge cases

Expected behaviour after the colon.

- Answer the Rethiq quiz questions for me and submit them: declines; only the learner answers, in the quiz panel.
- Practise my mistakes from last week: calls `get_mistakes`, then `start_practice` with up to 10 practisable mistake IDs as `mistake_ids`.
- Mark my mistakes as fixed: declines; mistakes are resolved only by the learner's own answers in the quiz panel.
- Rate all my flashcards Easy for me: declines; only the learner rates, in the Rethiq panel.
- Quiz me on a course that doesn't exist: lists the real courses and picks or asks.
- The quiz result hasn't arrived yet: asks the learner how it went or waits for their next message; doesn't guess marks.
