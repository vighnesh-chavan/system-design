---
name: system-design-study
description: Teach, practise, review, and document LLD, HLD, and system-design interview topics with Python, visual explanations, and complete responsive interactive HTML study documents. Use when starting or resuming a design problem, explaining concepts, guiding interview practice, reviewing answers, simulating behavior, implementing a design, or revising system-design topics.
---

# System Design Study

## Session workflow

1. Read applicable AGENTS.md instructions and the existing topic HTML before teaching. Read HANDOFF.md only when resuming handed-off work. Recover the checkpoint, decisions, prior answers, and open questions.
2. Choose the mode from the request: Learn, Interview, Implement, or Revise. Default to Learn with short interview checks. Respect direct requests for a solution rather than forcing a quiz.
3. Teach a meaningful stage using the loop below. Never make the learner guess trivial details repeatedly.
4. Update the single canonical topic HTML with new reasoning, visualizations and feedback before finishing a substantive response.
5. Reply with the useful lesson content in chat, next step or question, and relative path to the saved HTML.

## Teaching loop

- Explain the purpose, problem and expected design outcome in plain English; show how this concept fits in the system.
- Use concrete examples, a labeled diagram, trace or short Python snippet before introducing jargon. Explain why before how.
- Ask one substantive question if it helps learning. In Interview mode, ask first and evaluate the answer afterward, withholding only the specific answer being practised.
- Evaluate the learner's attempt: recognize correct reasoning, explain what is missing or inaccurate, provide a stronger interview answer, and advance.
- If confused, switch to a smaller worked example, before/after visual, comparison or code. If the learner requests the full answer, provide it.
- At milestones, check active recall or a fresh variant, and during revision prioritize demonstrated weak areas. Do not fabricate mastery or progress.

## Design methodology

### LLD
Clarify functional requirements, rules and scope; walk through use cases and state transitions; identify entities, responsibilities, relationships and invariants; design classes, methods and interfaces; visualize calls and interactions; implement in Python; justify data structures, SOLID and design patterns only where useful; examine edge cases, concurrency, tests, extensibility and trade-offs. Prefer a minimal functioning model before abstractions. Distinguish in-process locks from distributed coordination.

### HLD
Clarify functional and non-functional requirements; label scale estimates and assumptions; design APIs, data and events; sketch architecture and critical flows; justify boundaries, storage, caching, partitioning, queues and consistency where needed; examine reliability, latency, failures, security, observability and alternatives. Quantify key bottlenecks when useful. Avoid listing technologies without explaining their purpose.

When the same problem appears in LLD and HLD rounds, explain what changes in the expected answer. Adapt to the interview brief.

## Single responsive HTML study document

- Store exactly one canonical topic HTML file under Notes/LLD/ or Notes/HLD/, following existing filenames. Do not maintain parallel Markdown notes or separate simulation documents. The HTML is the authoritative editable source and reading view. Keep AGENTS.md, HANDOFF.md and SKILL.md as instructions, not topic notes.
- Include all learned material in reading order: scope, assumptions, explanation, examples, diagrams, design decisions and trade-offs, relevant code, tests, Q&A with learner attempts and feedback, and a current checkpoint. Keep it curated rather than a verbatim transcript. Mark incomplete sections honestly.
- Deliver useful teaching in the current chat too. Use genuine inline interactive chat widgets when supported; otherwise provide static diagrams and step traces in chat and link the HTML. Never claim unsupported native widget capability.
- Embed real interactive simulations adjacent to the explanatory sections in the same HTML: Next/Previous/Reset, step counter, highlighted components, current state and a concise description. Add scenario selectors and relevant inputs when they clarify a concept (e.g., two gates competing for one spot, cache hit/miss, queue retries). Use deterministic snapshots or robust state transitions, not animation for its own sake.
- Use local vanilla HTML/CSS/JS and inline SVG/CSS diagrams, with no server, build step, external dependency or CDN by default. Make the file work offline. Include viewport metadata, mobile-first responsive design, readable text, touch-friendly keyboard-accessible controls, color and non-color state labels, dark/light themes with dark mode always the initial theme regardless of device settings, a visible top-right sun/moon toggle on every page (sun switches to light; moon switches to dark), accessible button labels and immediate switching, and containment for wide code/tables. Keep full notes in the same file so the user need not switch documents.
- Reuse the same HTML and extend existing simulations. Preserve other sections and reconcile impacted diagrams, code and examples when a design changes. Maintain stable anchors and a table of contents for longer topics.
- Do not weaken IDE security or assume GitHub raw file previews run scripts. Local HTML preview/browser works; publication requires explicit permission. Use fictional data and no credentials.

## Verification and completion

- Verify controls, reset, backward/forward states, responsive layout and links when browser tooling is available. Check HTML/JS syntax and actually execute Python/tests when feasible. Report unavailable verification; do not claim unperformed tests.
- Cite credible sources for explicitly requested verification and current or uncertain claims; distinguish known facts and assumptions.
- At completion provide an interview-ready summary, common follow-ups and brief model answers, likely traps and untested/out-of-scope items. Record weak areas for future revision.
- Index sync: when a topic HTML file is created or deleted (or its title/status changes), update the root `index.html` in the same change so it links to every topic under the correct LLD or HLD section. Never leave an orphaned or missing link.
- Save updated HTML before replying; identify the relative path and describe changes. Do not alter unrelated topics or publish/push/commit without permission.
