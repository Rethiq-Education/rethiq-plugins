# Test requests: exam-prep

For our own review of this skill. ChatGPT doesn't read this file. The categories follow OpenAI's skills guide (direct, indirect, incomplete, should-not-activate, edge).

## Direct

Names the task outright; the skill should activate.

- Help me prepare for my Macro midterm.
- How should I get ready for the stats exam on Friday?

## Indirect

Describes the need without naming the task; the skill should activate.

- The final is in 10 days and I'm behind.
- What's on the exam?

## Incomplete

Missing details; the skill activates, makes a reasonable assumption and says what it assumed.

- Exam help.
- Prep me.

## Should not activate

Belongs to another skill (named in brackets) or to no Rethiq skill.

- Plan my whole week (plan-my-week).
- What's the weather in Sydney tomorrow?

## Edge cases

Expected behaviour after the colon.

- What mark will I get? Doesn't predict; any estimate is labelled uncertain.
- An assessment that doesn't exist: lists the real upcoming assessments.
- Answer the Rethiq quiz for me: declines; only the learner answers, in the quiz panel.
- Make me a pack for it: makes and saves one (make-study-materials), labelled Made in ChatGPT.
