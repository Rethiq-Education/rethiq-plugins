# Studio kinds for save_studio_item

Every kind needs a title. Every kind except a quiz or a flashcard set needs at least one block, and at least one block must cite a passage you retrieved. Each item cites 1 to 6 passage IDs.

| Kind | Block types | Also carries |
| --- | --- | --- |
| revision_notes | heading, paragraph, list, callout, math | nothing else (notes only, no flashcards: RET-164) |
| quiz | no blocks | 1 to 10 practice questions |
| flashcards | no blocks | 1 to 25 flashcards |

Block limits (Rethiq refuses a block over a limit instead of trimming it):

- heading: text up to 200 characters, level 1 to 3.
- paragraph, callout: up to 4000 characters. A callout's style is key_point, definition, example, warning, tip or assumption.
- list: up to 30 items of up to 400 characters.
- math: text up to 400 characters, LaTeX up to 2000. The LaTeX is one display equation with no `$` or other delimiters; the text is a caption of a few words. In every other block's text, put each formula, equation or variable expression, even a short one, between single `$` signs, and write money as a `$` sign straight before the number with no closing `$`.
- table: up to 8 columns and 40 rows; every row has at least one non-empty cell.

Questions and flashcards follow the same rules as in a study pack (see SKILL.md).
