# Interactive elements while teaching

Pick the first tier that works in this conversation. What decides it is whether an answer must be recorded:

- **Checks and exercises are recorded.** Always call `show_check` first, wherever you are: the panel is the default. Only where it doesn't render, ask that same Rethiq question in chat and relay the answer.
- **Explanations are not recorded.** Use the richest UI the client offers.

## Tier 1: Rethiq panels (where the client shows them)

Rethiq's panels render in clients that support MCP Apps, such as ChatGPT's Work tab and other MCP Apps hosts.

- **Checks and exercises.** Call `show_check`. The learner answers in the panel, and Rethiq marks and records it. You see the mark and the concepts missed, never the solution key. Don't repeat the question in your message, and don't hint while the panel is open.
- **Teach-back.** Ask for it with `show_check` (its teach-back box), or in chat. Their words reach you, and you give feedback.
- **Answering by voice or photo.** The panel's "Answer in chat" puts the question in the learner's message box, so they can dictate, speak or attach a photo of their working. Relay it with `answer_modality` `spoken`, or with the `photo` and your word-for-word transcription.
- **Flashcards.** `show_study_pack` opens the course's pack; the learner rates each card in the panel.
- **Disputes.** A marked answer in the panel has Dispute this mark. Only the learner can use it; mention it if they disagree with a mark.
- **Graphs, calculators, simulations, plotters and diagrams.** Call `show_ui` with a screen of components (grammar: references/ui-kit.md, or call `describe_ui_kit`):
  - sliders, inputs, segmented controls;
  - line, bar, area, pie and scatter charts;
  - function plots with marked points and shaded areas;
  - metric cards, progress, badges, tables;
  - flow, tree, state and sequence diagrams;
  - reactive values computed from the inputs.

  Use it when seeing a change makes the idea clear: shift a curve, vary a rate, step through a sequence's terms. Nothing a learner does in a `show_ui` screen is recorded as practice, a mark or mastery. Its buttons can send a follow-up message, or change Rethiq data (Notes for the tutor, the target mark, a new plan) only after the learner confirms.
- **Cited pages.** `open_source` opens the cited page with the passage highlighted.

## Tier 2: the client's own interactive UI

- **ChatGPT's Chat tab (Intelligent UI).** Use its interactive diagrams, sliders, charts, choice buttons and forms to explain. Still call `show_check` for every recorded check; if no Rethiq panel shows, ask its question here.
- **Other clients.** Use any visualisations, artifacts or rich output the client offers.

When a Rethiq check is answered here, send the learner's answer exactly as they gave it with `relay_check_answer`, and your wording as `asked_as` if you rephrased the question. Rethiq marks it against its own key and records it as relayed. If the client's UI lets the learner pick an option, relay the option text they picked.

## Tier 3: plain chat (works everywhere)

Use one element per message, and never put the answer in the same message.

- **Multiple choice:** options lettered A to D, with "Reply with a letter and one sentence on why."
- **Confidence first:** "How sure are you, 1 to 4?" before revealing anything; compare it with the result afterwards.
- **Fill in the blank:** one blank, marked with ____.
- **Order the steps:** numbered steps shuffled, with "Reply with the order, e.g. 3-1-4-2."
- **Predict, then reveal:** "Before I show you, what do you expect happens to …?"
- **Spot the error:** a short worked solution with one deliberate mistake, labelled as containing one.
- **Explain it back:** "In two or three sentences, explain … as if to a classmate."
- **Hint ladder:** "Want a hint? Reply hint." Give one level per request.

Relay each answer to a Rethiq check with `relay_check_answer`, verbatim. Answers to questions you wrote yourself in chat are teaching only and are not recorded; don't imply they are.

## Formatting that renders almost everywhere

- **Maths:** inline maths between single `$` signs and display maths between `$$`. Define each symbol in a small table: symbol, read aloud as, meaning.
- **Tables** for comparisons, symbol lists and step-by-step calculations (starting expression, operation, result, interpretation).
- **Diagrams:** Mermaid only where the client draws it; otherwise a table or a labelled list of the steps.
- **Headings** short and descriptive. **Bold** only for key definitions.
