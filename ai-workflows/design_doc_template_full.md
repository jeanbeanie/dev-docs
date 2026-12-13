# <Project Name>: Design Doc
_Author · Date · Status: Draft / In review / Approved_

## 1. Overview
The problem, who has it, and what this project does about it, in one short paragraph.

## 2. Core Features
The user-visible things v1 must do, one bullet each.

## 3. Out of Scope
What you are deliberately NOT building yet, so nobody (including your AI agents) builds it.

## 4. Constraints
Fixed limits you must work within: budget, existing code or templates, deadlines, required tools.

### Cost and Budget
Prices of paid services, usage caps, and a quick estimate showing expected use fits the budget.

## 5. Tech Stack
Languages, frameworks, libraries and hosting, with a few words on why if it isn't obvious.

## 6. Architecture / Request Flow
One arrow-chain line per main flow (browser → endpoint → steps → response). Add a diagram only if it helps.

## 7. Data Model
The core types and their fields, with comments on anything non-obvious (nullable, units, enums).

## 8. API Contract
Each endpoint: method + path, request shape, success response, and error codes with HTTP statuses.

## 9. External Service / LLM Contract
What you send to third-party services (prompts, schemas) and how you validate what comes back.

## 10. Failure Modes
Everything that can go wrong at runtime, and what the user sees for each one.

## 11. Non-Functional Requirements
Performance, limits (sizes, timeouts, rate limits), privacy/storage rules, availability. Use real numbers.

## 12. Threat and Abuse Model
Untrusted inputs, how each could be abused, and the mitigation for each. Where secrets live.

## 13. Design (UI)
Colors, themes, layout notes, key screens, and links to mockups.

## 14. Engineering Standards
Testing, lint/format, CI, accessibility target, supported screen sizes.

## 15. Done When
A concrete, checkable definition of v1 being finished (deployed where, user can do what, tests pass how).

## 16. Open Questions
Things you haven't decided yet. Find them by walking the user's journey, following the data, pushing the numbers, and checking where sections disagree.

## 17. Decisions
Choices you made and why, one line each, so future-you (and reviewers) understand the reasoning.
