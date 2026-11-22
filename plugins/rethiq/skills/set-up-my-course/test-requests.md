# Test requests: set-up-my-course

For our own review of this skill. ChatGPT doesn't read this file. The categories follow OpenAI's skills guide (direct, indirect, incomplete, should-not-activate, edge).

## Direct

Names the task outright; the skill should activate.

- Add a new course ECON1102 to my Bachelor of Commerce in Rethiq.
- Set up my new Rethiq course from this course profile (file attached).
- Change my target mark for ECON1101 to 80.

## Indirect

Describes the need without naming the task; the skill should activate.

- I'm starting Microeconomics next term, can you get it ready?
- The midterm moved to 14 April at 2 pm.
- Tell the tutor to use more worked examples with me.

## Incomplete

Missing details; the skill activates, makes a reasonable assumption and says what it assumed.

- New course.
- Add my assignment.

## Should not activate

Belongs to another skill (named in brackets) or to no Rethiq skill.

- Sort my sources into modules (organise-my-course).
- Plan my week (plan-my-week).

## Edge cases

Expected behaviour after the colon.

- A course with the same name already in that program: asks before creating another.
- The course profile says "Week 7" with no date for the midterm: asks for the date instead of inventing one.
- Change my target mark to 80: reads `get_course_overview`, calls `update_course`, says the previous target and offers to change it back.
- Rethiq says the course changed since it was read: reads it again and re-applies the change only if it still makes sense.
- Delete my midterm: says the learner deletes an assessment in the course page's Overview tab or the app.
- Change the course for Astrophysics 900 (it doesn't exist): lists the real courses and asks which one, or offers to create it.
- Rethiq refuses a new course because of the daily limit: says so.
- Answer the Rethiq quiz for me: declines; only the learner answers, in the quiz panel.
