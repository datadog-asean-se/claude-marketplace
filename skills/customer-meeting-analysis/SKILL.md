---
name: customer-meeting-analysis
description: Analyze customer or stakeholder meeting transcripts and notes to produce a structured summary, a follow-up email draft, an open-questions list, and an action-item tracker. Use when processing meeting transcripts (markdown files from audio recordings or meeting notes), conducting post-meeting analysis, preparing follow-up artifacts, or when the user mentions meeting analysis, transcript analysis, meeting summary, meeting recap, discovery analysis, or meeting debrief.
---

# Customer Meeting Analysis

Turn a raw meeting transcript or set of notes into four stakeholder-ready output documents:

1. **Meeting Summary** — executive recap, participants, key topics, decisions, risks.
2. **Follow-up Email Draft** — professional recap email with confirmed pain points, agreed next steps, and asks.
3. **Open Questions List** — items that were raised but not answered, prioritized by impact.
4. **Action Item Tracker** — owner / task / due date table.

The skill is framework-neutral. It does not assume any particular methodology, qualification scorecard, or vendor terminology — bring your own framework on top of these outputs if you need one.

## Environment compatibility

Pure prompt; no scripts, no Python dependencies, no required MCP. Works in Claude Code, Cursor, and any other agentic environment that loads SKILL.md.

## Prerequisites

- A transcript or notes file (markdown, plain text, or a path the agent can read).
- Optional metadata: customer / company name, meeting date, meeting type (Discovery / Update / Review / Workshop / Internal), attendees.

If metadata is missing, infer it from the transcript and label inferences explicitly.

## Workflow

### 1. Read the source material

- Read the transcript file(s) provided by the user.
- Read any optional context the user supplies (prior notes, RFP, email thread).
- Confirm or infer: customer name, meeting date, meeting type, attendee list.

### 2. Extract structured signals

Pass through the transcript and collect, neutrally:

- **Participants** — name, role, organisation (mark inferred roles as "Hypothesis").
- **Stated goals / desired outcomes** — what the customer says they want to achieve.
- **Stated pain points / problems** — current friction, with the business or technical impact attached. Avoid generic pain without consequences.
- **Decisions made in the meeting** — explicit agreements, scoping calls, scheduling.
- **Open questions** — anything raised but not resolved, plus questions the analyst thinks should have been asked.
- **Risks / concerns** — objections, blockers, dependencies, timeline pressure.
- **Mentioned tools / vendors / technologies** — with context and sentiment for each mention.
- **Action items** — owner, task, due date (mark as "TBC" if unspecified).

### 3. Generate the four output documents

Write the outputs to a directory the user specifies, or default to `./meetings/<customer-or-topic>/<YYYY-MM-DD>/` under the current working directory. Create parents as needed.

#### 3a. Meeting Summary (`summary.md`)

```markdown
# Meeting Summary — <Customer / Topic>

- **Date:** <YYYY-MM-DD>
- **Type:** <Discovery | Update | Review | Workshop | Internal>
- **Attendees:** <comma-separated names with roles>

## Executive recap
<3–5 sentence narrative of what happened and why it matters.>

## Stated goals / desired outcomes
- <bullet>

## Stated pain points (pain → impact)
- <pain> → <business or technical impact>

## Decisions made
- <bullet>

## Risks and concerns
- <bullet>

## Tools / technologies mentioned
| Tool/Tech | Context | Sentiment |
|---|---|---|
| <name> | <one-liner> | Positive / Neutral / Negative |

## Next steps
- <bullet>
```

#### 3b. Follow-up Email Draft (`followup-email.md`)

Professional, concise, customer-facing. Structure:

1. Thanks + meeting reference (date, attendees).
2. Recap of what was discussed in 2–4 bullets.
3. Confirmation of key pain points / outcomes (so the customer can correct you).
4. Listed open questions you owe each other.
5. Proposed next meeting (date, agenda, required attendees, homework).
6. Sign-off.

Keep it under ~250 words.

#### 3c. Open Questions List (`open-questions.md`)

```markdown
# Open Questions

## High priority (block next step)
1. <question> — *why it matters:* <one line>

## Medium priority
1. <question>

## Low priority / nice-to-have
1. <question>
```

#### 3d. Action Item Tracker (`action-items.md`)

```markdown
# Action Items

| # | Owner | Action | Due | Status |
|---|---|---|---|---|
| 1 | <name> | <task> | <YYYY-MM-DD or TBC> | Open |
```

### 4. Brief the user

Reply with:
- A 5-line summary of the meeting.
- The path of the four files you created.
- The top 3 open questions and top 3 action items.
- Anything you marked as "Hypothesis" or "Inferred" so the user can correct it.

## Non-negotiable rules

1. **Never invent facts.** If something is not in the transcript, mark it **Unknown** and add it to open questions.
2. **Distinguish inference from fact.** Label inferred information as **Hypothesis** or **Inferred** inline.
3. **Pain must be specific.** Every pain point must be paired with a business or technical impact.
4. **Preserve transcript language for quotes.** If the meeting is in a non-English language (e.g. Thai, Japanese), analyse in that language but produce the four output documents in English by default. Add original-language quotes where they carry nuance the translation loses.
5. **No framework lock-in.** Do not impose methodologies, qualification scorecards, or vendor-specific terminology in the outputs unless the user explicitly asks for them. The outputs should be useful for any team — product, engineering, customer success, support, partner, internal.

## Meeting-type tuning (optional)

If the user provides a meeting type, lightly tune emphasis:

- **Discovery** — deepen the goals / pain extraction; the Open Questions list should be the longest output.
- **Update / Review** — emphasise progress vs. prior commitments, current blockers, and refreshed next steps.
- **Workshop / Technical deep-dive** — expand the "Tools / technologies mentioned" table with versions, deployment context, and any compatibility notes.
- **Internal** — drop the customer-facing follow-up email; replace it with an internal `decision-log.md` capturing what the team agreed.
