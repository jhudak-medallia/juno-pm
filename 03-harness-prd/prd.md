# AI PRD · Juno

> Module 3 · Harness / AI PRD. The AI product requirements doc specifying all six harness surfaces, built with the **M3 · AI PRD Builder** (archetype and starting settings from the **M3 · Harness Architecture Decider**). Paste the tool's markdown over this file.

## Problem & user

_The user problem and who has it._

**User:** a PM at Medallia coming out of a meeting or team ceremony who needs to turn their thinking into a document (a one-pager first, then PRDs and strategy docs).

**Problem:** turning rough thinking into a crisp, well-grounded doc takes hours. Drafts drift from the team's recorded decisions and metrics, and AI drafting tools flatten every PM into the same generic voice.

**How the PM gives Juno their thinking:** in whatever form they already have it. Juno does not prescribe a format.
- **Voice:** dictate in the app, or bring a transcript from any voice-to-text tool (.txt, .vtt, .srt).
- **Text:** paste or upload notes, bullets, a rough draft, or several files at once (.txt, .md and other plain-text files).
- **Mixed:** voice and text can be combined in one request.

_____

## The harness

| Surface | Specification |
|---|---|
| 01 Context | The PM's notes (voice transcript or text, any format) · the team context file · the PM's voice profile · _more to come from the PRD Builder_ |
| 02 Tools | _the verb list_ |
| 03 Loop | _turn ceiling and escalation_ |
| 04 Memory | _what persists, at what scope_ |
| 05 Permissions | _read … · draft … · write … · send …_ |
| 06 Verification | _the check before output ships_ |

## 01 Context · Data Requirements

- **Required sources:** _name actual systems and documents, not "internal docs."_
  - **PM notes (required, any format):** the PM's thinking for this doc.
    - Accepted as a voice note (in-app dictation, or a transcript exported from any voice-to-text tool) or as text (pasted, or uploaded as one or more plain-text files).
    - No template or structure is required. Juno works out the problem, proposal and ask from whatever it gets, and ignores transcript artifacts (timestamps, speaker labels, filler words).
    - The notes are the source for the PM's intent, opinions and ask, never for facts. They are cited as `[PM notes]`.
  - **Team context file (required):** ID'd entries for strategy, decisions, metrics, customer evidence, glossary and risks. This is the only source of facts.
  - **Voice profile (optional):** the PM's style guide plus excerpts from their own docs. Style only. Without it, Juno writes in a neutral voice and says so.
  - _Other sources: to be specified with the PRD Builder._
- **Deliberate exclusions:** _what you left out, and why._
- **SLA of truth:** _how fast a change in a source becomes a change in the answer._
- **When a source is unreachable:** _fail loudly, or degrade how?_
  - **No notes:** fail loudly. Juno refuses to draft and asks for a voice note or written notes.
  - **Upload isn't plain text** (for example, Word or PDF in v1): skip that file, name it, and ask the PM to save it as text. Never draft from a partial read without saying so.

## 02 Tools · System Capabilities

- **The verb list:** _every function Juno may call, with its side-effect class (read / draft / write / send)._
- **Deliberate omissions:** _the tools you did not build, and why. Name at least one._

## 03 Loop · AI Costs & Latency

- **Turn ceiling:** _e.g. 5 turns per request._
- **Escalation trigger:** _what makes it stop and hand back to a human._
- **Latency and cost target:** _e.g. p95 under 8s, under $0.12 per task._

## 04 Memory · Data Requirements

- **What persists, at what scope:** _turn, session, user, or team._
- **Expiry:** _TTL per fact._
- **Write rules:** _who outranks the model when a human disagrees._

## 05 Permissions · AI Risks & Mitigations

| Side-effect class | Tier |
|---|---|
| read | _auto / confirm / blocked_ |
| draft | _auto / confirm / blocked_ |
| write | _auto / confirm / blocked_ |
| send | _auto / confirm / blocked_ |

**Justification:** _blast radius and recoverability for each non-obvious tier._

## 06 Verification · AI Testing & Measurement

- **The check before output ships:** _what is checked, against what bar._
- **Failure behaviour:** _what happens when the check fails. Silently dropping the output is never the answer._

## Eval plan

_Stub. Module 5 fills this in: the human eval rubric in `05-evals/human-rubric.md`, with its pass bar._

## Out of scope

_Any capability not in the verb list, and any action tiered `blocked`. Both are decisions on the record, not omissions._
