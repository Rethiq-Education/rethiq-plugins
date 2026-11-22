# Test requests: plan-my-week

For our own review of this skill. ChatGPT doesn't read this file. The categories follow OpenAI's skills guide (direct, indirect, incomplete, should-not-activate, edge).

## Direct

Names the task outright; the skill should activate.

- Plan my week around my assessments
- Make me a 14-day revision plan.

## Indirect

Describes the need without naming the task; the skill should activate.

- I've got three deadlines next week and no idea where to start.
- What's on my Rethiq plan?

## Incomplete

Missing details; the skill activates, makes a reasonable assumption and says what it assumed.

- Plan.
- Next week?

## Should not activate

Belongs to another skill (named in brackets) or to no Rethiq skill.

- How do I prepare for the Macro midterm? (exam-prep)
- Quiz me (practice-and-feedback).

## Edge cases

Expected behaviour after the colon.

- Update my plan: calls `generate_plan`, says the plan is saved and can be undone in the Rethiq app.
- Plan my next two weeks: calls `generate_plan` with `horizon_days: 14`.
- What would my week look like if I skipped Friday? Calls `propose_plan` and says it saved nothing.
- A program instead of a course: plans across the program's courses.
- A course that doesn't exist: lists the real courses.
- Answer the Rethiq quiz for me: declines; only the learner answers, in the quiz panel.
