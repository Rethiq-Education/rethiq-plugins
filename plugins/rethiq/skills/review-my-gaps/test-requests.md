# Test requests: review-my-gaps

For our own review of this skill. ChatGPT doesn't read this file. The categories follow OpenAI's skills guide (direct, indirect, incomplete, should-not-activate, edge).

## Direct

Names the task outright; the skill should activate.

- What am I getting wrong in my Rethiq course?
- What's due for review?

## Indirect

Describes the need without naming the task; the skill should activate.

- Where should I focus this week?
- Which topics am I weakest on?

## Incomplete

Missing details; the skill activates, makes a reasonable assumption and says what it assumed.

- Gaps?
- What should I fix?

## Should not activate

Belongs to another skill (named in brackets) or to no Rethiq skill.

- Quiz me now (practice-and-feedback).
- Explain the IS curve (study-from-my-sources).

## Edge cases

Expected behaviour after the colon.

- How sure is Rethiq that I've mastered this? Says it is an uncertain estimate from marked practice, not a grade.
- No mistakes recorded: says so and suggests practice; doesn't invent gaps.
- A course that doesn't exist: lists the real courses.
- Let me practise my mistakes: suggests `start_practice` with up to 10 practisable mistake IDs; never marks or answers for the learner.
- Answer the Rethiq quiz for me: declines; only the learner answers, in the quiz panel.
