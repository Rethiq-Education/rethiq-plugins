# The Rethiq component kit (show_ui)

Use `show_ui` to put an interactive screen in the Rethiq panel: a calculator, a graph the learner can move, a flowchart, a progress summary. It works in any client that shows Rethiq's panels. `describe_ui_kit` returns this grammar in short form.

Nothing the learner does in a screen is recorded as practice, a mark or mastery. For recorded checks use `show_check`.

## The screen

Call `show_ui` with one argument, **ui**:

- **version**: 2.
- **title** (optional, up to 120 characters).
- **course_id**: the course's ID. Needed for data from Rethiq and for buttons that change Rethiq data.
- **state**: starting values, as name: number, text or true/false. Inputs change them.
- **computed**: name: expression, worked out in order from state and earlier computed values.
- **children**: the components, top to bottom.

Names are lowercase letters, digits and underscores, starting with a letter. Limits: 200 components, 6 levels of nesting, 40 children per container, 40 state and 40 computed values, 60,000 bytes. An unknown component or field refuses the whole screen.

If the screen is refused, the result lists each problem with its path, for example "children[2].series[0].expr: Unknown variable "rte"". Fix those and call `show_ui` again.

## Components

Every component has **kind** and may have **id**, **title** and **when** (an expression; the component is hidden while it is false).

**Layout**
- **stack**: children, direction vertical or horizontal, gap sm, md or lg.
- **grid**: children in 1 to 4 columns (cols); one column on narrow screens.
- **card**: a rounded card with a title, text and children; tone.
- **carousel**: children shown one at a time with Previous and Next.
- **divider**.
- **popover**: a "View additional information" style disclosure: label, text, children.

**Inputs.** Each binds the state variable in **name** and shows **label**.
- **text_input**, **textarea**, **date** (placeholder).
- **slider**: min, max, step, format. The value shows beside the label.
- **select**, **segmented**, **radio**: options, each with value and label (at least two).
- **checkbox**: true or false.
- **button**: label, tone and an action (below).

**Display**
- **text**: text, with variant body, heading, caption or muted.
- **metric**: label, value, delta, format, tone and a short text.
- **progress**: label, value and max (100 unless given), format, tone.
- **badge**: label and tone, for example Completed (success), Pending (warning), Failed (danger) or Draft (neutral).
- **checklist**: items with label, detail and checked.
- **timeline**: items with label, date, detail and tone.

**Charts.** A **chart** has chart bar, line, area, pie or scatter.
- **categories**: the x labels.
- **series**: up to 8. Each has a name and one of:
  - values: numbers or expressions;
  - expr: an expression over the variable of the chart's x range;
  - points: x and y pairs, for scatter.
- **x**: var, start, end and step, which samples a series expr (up to 200 samples).
- **references**: lines (value) or bands (value to) on the x or y axis, with a label.
- Also donut (pie only), x_label, y_label, format and text.

A pie has one series. Dashed series draw dashed lines, such as a baseline. Every chart gets hover values and a Show data table.

**Plots.** A **plot** draws functions of x across x_domain [from, to]. y_domain is optional; without it the plot fits the values.
- **functions**: expr, label, dashed.
- **points**: x, y and a label, such as an equilibrium.
- **regions**: shaded between upper and lower (default the x axis) from start to end, such as consumer surplus.

Use it for maths and economics graphs.

**Diagrams.** A **diagram** has layout flow, tree, state or sequence, and direction down or right.
- **vertices**: id, label and shape: rounded, rect, cylinder (a database), diamond (a decision) or circle (a state).
- **edges**: source, to and label.

Flow, tree and state diagrams are laid out in layers with right-angled arrows. In a sequence diagram the vertices are the participants and the edges are the messages, in order.

**Also:** **equation** (LaTeX text), **table** (columns and rows; cells may hold values), **code** (text and language), **callout** (text and tone) and **image** (a citation with document_id and page_number from the learner's sources, never a URL).

**tone** is neutral, info, success, warning, danger or accent. **format** has:
- style: number, integer, percent or currency (with currency, such as AUD);
- decimals (0 to 6) and a suffix.

Percent takes a value already in percent: 7 shows as 7%.

## Values

**Expressions** can use:
- numbers, quoted text and variables;
- arithmetic: + - * / % ^ and unary minus;
- comparisons: == != < <= > >=;
- logic: && || ! and condition ? a : b;
- functions: ln, log (base 10, or a base as a second argument), exp, sqrt, abs, min, max, round (with digits), floor, ceil, sin, cos, tan, asin, acos, atan, clamp(x, low, high), if(condition, a, b) and sum(i, from, to, body) (at most 1,000 terms);
- constants: pi, e, true and false.

Nothing else is accepted: no member access, indexing, assignment or other calls. An expression is at most 500 characters.

**Templates** put values in text, table cells and action text with double braces:
- {{balance}}
- {{rate | percent:1}}
- {{total | currency:AUD:0}}
- {{x | number:2}}
- {{n | integer}}

Maths in text goes between $ signs.

## Data from Rethiq

With course_id set, a metric, progress, text, table, checklist, timeline or chart may read Rethiq data with **source**: tool, args, path and fields. The tool is one of:
- `get_mastery`, `get_course_progress`, `get_mistakes`;
- `get_teaching_context` (args: topic);
- `get_upcoming_assessments` (args: days).

The panel reads it for the learner, for the screen's course only.

- **path** picks a field of the tool's result with dots and list positions, for example progress.assessments.0.readiness or items.0.title. The value becomes the variable data; a list counts as its length.
- Tables, checklists, timelines and charts take a list at path, and **fields** names what to show from each row. A chart takes the label field first, then the value fields.

## Buttons

A button's **action** has a type:

- **followup**: sends its text as the learner's chat message when they tap it.
- **copy**: copies its text.
- **reset**: puts every control back to the starting values.

These change Rethiq data. Each needs course_id, and runs only after the learner taps and confirms a summary of the change:
- **set_tutor_notes**: text.
- **rename**: target_kind study_pack or studio_item, target_id and text.
- **feedback**: target_kind study_pack or studio_artifact, target_id and rating up or down.

A screen can't answer checks, record marks or rate flashcards.

## Example: a compound interest calculator

{"ui": {"version": 2, "title": "Compound interest", "state": {"principal": 10000, "rate": 7, "years": 20}, "computed": {"total": "principal*(1+rate/100)^years"}, "children": [
  {"kind": "grid", "cols": 2, "children": [
    {"kind": "metric", "label": "Final balance", "value": "total", "format": {"style": "currency", "decimals": 0}},
    {"kind": "metric", "label": "Total return", "value": "total - principal", "format": {"style": "currency", "decimals": 0}, "tone": "success"}]},
  {"kind": "chart", "chart": "area", "x": {"var": "y", "start": 0, "end": "years"}, "series": [
    {"name": "Balance", "expr": "principal*(1+rate/100)^y"},
    {"name": "Principal", "expr": "principal", "dashed": true}], "x_label": "Years"},
  {"kind": "slider", "name": "rate", "label": "Annual rate", "min": 0, "max": 15, "step": 0.5, "format": {"style": "percent", "decimals": 1}},
  {"kind": "slider", "name": "years", "label": "Years", "min": 1, "max": 40},
  {"kind": "button", "label": "Reset controls", "action": {"type": "reset"}}]}}
