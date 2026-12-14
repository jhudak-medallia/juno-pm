# Prototype · Juno

> Module 2 · Prototype. The working build that tests your idea, made with your build tool of choice.

## Prototype link

- **Live prototype (claude.ai):** https://claude.ai/artifact/WhAg27hwVFv9stvhV9CcGq
  - The full working version: live drafting with Claude, and dictation.
  - It starts private, so share it from its page on claude.ai before a stranger opens it.
- **View-only demo (GitHub Pages):** https://jhudak-medallia.github.io/juno-pm/02-prototype/
  - Anyone can open it. It shows the example draft, citation chips, flags, voice profiles, and note upload.
  - Live drafting and dictation are off, because they only work inside claude.ai.
  - The page's source is [`index.html`](index.html) in this folder.

_Built with Claude Code. All inputs on the page are synthetic sample data._

## What it demonstrates

**Personalized Document Generator:** Juno turns a PM's voice note or written notes from any meeting or ceremony into a document in that PM's voice, using facts only from the team context file. This prototype starts with one-pagers.

> "When a PM records a 3-minute voice note about a new initiative, Juno drafts a one-pager using only facts from the team context file, written so that a teammate can't tell it from one that PM wrote."

- **User:** a PM coming out of a meeting or team ceremony (a roadmap sync, planning, a customer call) who needs to write it up as a document. This prototype starts with one-pagers.
- **Screen:** the PM's notes in any format (dictated, pasted, or uploaded as text files), the team context file, and the PM's voice profile on the left. The one-pager draft is on the right, and every fact links to its context-file entry.
- **Testable assumption:**
  - Shown two of the PM's real one-pagers and one Juno draft, teammates pick the Juno draft no better than chance (about 1 in 3).
  - Every factual claim traces to the context file.

**What a stranger can try in under 2 minutes:**

1. Open the link. An example draft for the sample notes (a voice note transcript) is already showing.
2. Click any citation chip (for example `EVD-014`) to see the context entry behind that fact.
3. Read the Flags. The sample notes have three planted traps:
   - **Trap fact:** a "Q3 retention target" that isn't in the context file. It is left out of the draft and flagged.
   - **Conflict:** "ship in Q1" contradicts `DEC-031`. It is flagged for the PM to resolve, and Juno doesn't pick a side.
   - **Weak evidence:** "one customer asked, so everyone wants this" is flagged and left out of the evidence.
4. Switch **My voice** from PM A to PM B and press **Draft document**. The facts stay the same and the voice changes (the voice swap test).

## Build prompt (Role · Task · Constraints · Format)

**Role:** You are building a low-fidelity, single-screen prototype of Juno, a drafting partner for a Principal PM at Medallia whose initiatives reduce time to insight in Medallia's reporting product. Juno is evidence first: it recommends, humans decide, and it never fills gaps with invented facts.

**Task:** Build one screen where a PM turns their notes into a one-pager draft. Notes can be a voice note or written text, in any format.

- **Inputs, as three tabs:**
  1. The PM's notes: dictated, pasted, or uploaded as one or more text files (.txt, .md, .vtt, .srt and similar), or a mix. No format is required.
  2. The team context file, with one ID'd entry per line (STR-, DEC-, MET-, EVD-, GLO-, RSK-).
  3. A voice profile. PM A and PM B are presets. A custom profile can be built from the PM's writing samples.
- **Draft document:** sends the three inputs to Claude with the rules from `01-prompting/skill-file.md`, then renders the result.
- **First load:** the page opens with an example draft, so a stranger sees the value without typing anything.

**Constraints:**

- **Facts:** come only from the context file. Every fact shows a citation chip that opens its entry.
- **Citation check:** the page itself checks every cited ID against the context file. Any ID that isn't there is struck through and flagged as unverified.
- **Ungrounded claims:** are left out of the draft and flagged. Conflicts are flagged without picking a side. Weak evidence is flagged and never drives a recommendation.
- **Voice profile:** controls style only.
- **Refusals:** missing notes or a missing context file means no draft. The page shows the skill file's exact refusal wording.
- **Data:** synthetic sample data only. No real customer data or PII.

**Format:**

- **The one-pager:** the skill file's sections in order (TL;DR, Problem with evidence strength, Evidence, Proposal, Why Now / Strategic Fit, Risks & Open Questions, The Ask).
- **Drafting Notes, below it:** Fact Trace table, Flags (not in context, conflicts, weak evidence), and Voice Choices.
- **Copy as markdown:** exports the draft in the skill file's markdown format.

## Check against the skill file (Lab step 4)

| Check | Result |
|---|---|
| Does it do anything Constraints rules out? | No. It takes facts only from the context file, flags ungrounded claims instead of inventing them, doesn't pick a side on conflicts, and keeps Weak evidence out of recommendations. A citation check on the page catches any ID that isn't in the context file. |
| Do the refusal conditions hold? | Yes. Missing notes or a missing context file give the skill file's refusal text. A missing voice profile gives a neutral voice, and Juno says so in the Voice Choices. |
| Does what it shows match Format? | Yes. The sections, their order, the evidence-strength label, Fact Trace, Flags and Voice Choices all match, and the markdown copy follows the skill file's template. One deliberate simplification: the byline shows "Draft by Juno · date" without the PM's name, because the sample PMs are synthetic. |

## Debrief

- **What worked:** _____
- **What broke / felt like a toy:** _____
- **What I'd change next pass:** _____
