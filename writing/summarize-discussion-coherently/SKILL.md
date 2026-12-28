---
name: summarize-discussion-coherently
description: Turn a discussion, research conversation, or scattered notes into a standalone document. Use when the user wants the reasoning and decisions synthesized, rather than a shorter recap or copyedit.
---

# Summarize Discussion Coherently

## 1. Establish the reader's context

- Identify the document's purpose, intended reader, scope, and level of abstraction from the request and discussion. Determine what a reader without the conversation needs to know to understand why the topic matters. Ask brief clarifying questions only when missing context would change the result.
- Use Diátaxis to separate explanation (understanding and rationale), how-to (completing a task), reference (looking up facts), and tutorial (learning through practice). Default to explanation for a report meant to preserve understanding unless the user asks for another format. Keep implementation details out of conceptual explanations unless the reader needs them to follow the conclusion.

## 2. Reconstruct the discussion

- Extract the current conclusions, the problem or question that prompted the discussion, and the constraints, alternatives, evidence, and trade-offs that connect them. Organize by question and outcome rather than by chronology, unless sequence itself matters.
- Distinguish agreed decisions from proposals, assumptions, and open questions. Include next steps only when supported and useful. Do not invent details to fill gaps; flag uncertainty instead.

## 3. Design the document before drafting

- Plan the reading order and what each section should help the reader understand. Establish the problem and motivation before presenting a conclusion that depends on them. For decision-oriented explanations, separate the current conclusion from the reasoning that supports it; adapt the structure to the document's purpose rather than imposing a fixed template.
- Choose the simplest representation that helps the reader understand each kind of information while planning, rather than adding visuals as decoration after drafting:
  - Mermaid for architecture, relationships, flows, or sequences.
  - Markdown tables for comparisons across common criteria or mappings.
  - Prose for context, reasoning, and trade-offs.
  - GitHub Markdown alerts (such as `> [!TIP]` and `> [!IMPORTANT]`) for key takeaways or advice when the target renderer supports them.
- Give each section a distinct role at a consistent level of abstraction. If new discussion changes the conclusion or its grounds, reconsider the outline as a whole rather than appending new findings to the old structure.

## 4. Draft and test for understanding

- Explain necessary context, keep identifiers, paths, and source links needed for understanding, verification, or action, and omit or generalize private, machine-specific, or irrelevant details. Use direct headings and concise prose; separate detailed procedures or specifications when helpful. Avoid repeating information between text and visuals or including empty boilerplate.
- Review the draft on its own: can a reader explain what prompted the discussion, what emerged from it, and why the reasoning supports that outcome? For a substantial document, use an independent reader without the original conversation if available and appropriate. Revise the structure if answers depend on missing context; verify source accuracy, relevance, abstraction, and the clarity of any visuals.
- Return the output in the requested language and format; do not create or publish a file unless the user asks for it.
