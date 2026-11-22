# Studio kinds for save_studio_item

Every kind needs a title. Every kind except a quiz needs at least one block, and at least one block must cite a passage you retrieved. Each item cites 1 to 6 passage IDs.

| Kind | Block types | Also carries |
| --- | --- | --- |
| revision_notes | heading, paragraph, list, callout, math | 0 to 25 flashcards |
| lecture_dissection | heading, paragraph, list, callout, math | 0 to 6 practice questions |
| report | heading, paragraph, math, callout, table, mind_map | nothing else |
| mind_map | mind_map, paragraph | nothing else |
| summary_cards | cards, callout | nothing else |
| reference_table | heading, table | nothing else |
| slides | slide | nothing else |
| quiz | no blocks | 1 to 10 practice questions |

Block limits (Rethiq refuses a block over a limit instead of trimming it):

- heading: text up to 200 characters, level 1 to 3.
- paragraph, callout, slide text: up to 4000 characters. A callout's style is key_point, definition, example, warning, tip or assumption.
- list: up to 30 items of up to 400 characters.
- math: text up to 400 characters, LaTeX up to 2000.
- table: up to 8 columns and 40 rows; every row has at least one non-empty cell.
- mind_map: 2 to 60 nodes with unique IDs; each edge joins two node IDs.
- cards: up to 12 cards (title, value, detail).
- slide: up to 8 items of up to 300 characters; layout title, bullets, two_column, quote or summary.

Questions and flashcards follow the same rules as in a study pack (see SKILL.md).
