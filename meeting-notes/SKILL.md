---
name: meeting-notes
description: >
  Turn raw meeting transcripts into clean, structured meeting notes, or produce structured
  interview evaluation writeups from interview transcripts. Use this skill whenever a user
  provides a meeting transcript, conversation log, or recorded discussion and wants a summary,
  notes, or any kind of write-up from it. Also trigger when the user says things like
  "summarize this meeting", "make notes from this transcript", "what happened in this meeting",
  "turn this into meeting notes", "write up my eval", "evaluate this candidate", or uploads/pastes
  a transcript and asks what was discussed. Always use this skill — do not try to summarize
  transcripts without it.
---

# Meeting Notes Skill

Convert a raw meeting transcript into clean, structured notes.

## Step 1: Identify the Meeting Type

Read the transcript and classify it into one of these types:

- **Standup** — Short status-share meeting; people report what they did, will do, and are blocked by. Often daily. Clues: "yesterday", "today", "blocked", short rapid-fire updates from multiple people.
- **Kickoff** — First meeting for a project or initiative. Clues: "kick off", "getting started", "goals", "scope", introductions to a new effort.
- **Design Review** — Evaluating a design, spec, or proposal. Clues: feedback on mocks/specs, "design", "review", "looks like", "I think we should change".
- **Eng Technical Discussion** — Engineering problem-solving, architecture, debugging, or implementation. Clues: technical jargon, tradeoffs, system design, code references.
- **Planning** — Sprint planning, roadmap planning, prioritization. Clues: "priority", "next sprint", "quarter", "roadmap", estimation.
- **Project Deep Dive Interview** — A structured engineering interview where a candidate walks through a significant project. Clues: candidate presenting their own work, interviewer asking probing questions about decisions/tradeoffs, mention of "the project", "your role", "what would you do differently".
- **Miscellaneous** — Anything that doesn't fit the above: retrospectives, all-hands, 1:1s, etc.

## Step 2: Generate Notes by Meeting Type

### STANDUP

For each person who speaks, produce one entry. Format:

```
**[Name]:** [What they worked on]. [What they're working on next]. [Blockers, if any — omit if none.]
```

Rules:
- Only include what's explicitly stated. Do not infer or generalize.
- If someone mentions a learning, insight, or context worth noting, include it briefly, scoped to that person.
- Keep each entry to 1–3 sentences. Be terse but complete.
- If someone has no blockers, don't write "No blockers" — just leave it out.
- Format names properly (see Name Formatting section below). First name only is fine if that's all that's available.

Example output:
```
**Maya:** Finished the auth refactor and got it merged. Working on rate limiting next. Blocked on getting staging creds from DevOps.

**Raj:** Reviewed PRs and investigated the flaky test — traced it to a race condition in the test harness. Moving on to the payments integration today.

**Sam:** Was out sick. Catching up on reviews today.
```

---

### KICKOFF / DESIGN REVIEW / PLANNING / MISCELLANEOUS

Use this structure:

#### TL;DR
2–4 sentences. What was this meeting about, and what's the headline outcome or decision? Ground this entirely in what was said.

#### Learnings & Takeaways
Bullet list. Key insights, decisions, conclusions, context established, or important points of alignment/disagreement surfaced. Each bullet should be a distinct point. Do not restate the TL;DR.

#### Next Steps / Action Items / Open Questions
Bullet list, split into sub-sections only if there's a meaningful number of each:
- **Action items**: Concrete things someone committed to doing. Include owner if named.
- **Open questions**: Unresolved questions or decisions that need follow-up. Include owner if one was assigned.

---

### ENG TECHNICAL DISCUSSION

Use the same TL;DR / Learnings & Takeaways / Next Steps structure as above, plus apply these additional rules throughout:

#### Implementation Risks
When an implementation approach is discussed — whether high-level or detailed — note the risks associated with each approach that were raised. Specifically:
- Flag anything that requires further technical investigation before the approach is safe to proceed with
- Note potential "bug traps" — places where a change might propagate unexpectedly to other parts of the codebase
- If historical context was offered to explain why something behaves a certain way, include it, but frame it as explanatory context only — not as a reason to deprioritize or accept the issue

#### Strong Agreement
When the room reaches a moment of clear, enthusiastic consensus on a decision or next step — where multiple people express alignment or excitement — capture that as a confirmed next step in the action items, and note that it had strong agreement in the meeting.

---

### PROJECT DEEP DIVE INTERVIEW

Produce a structured evaluation writeup. Use paragraph breaks only — no bullet points or asterisks. Use hyphens (not em/en dashes) and straight quotes. Write each strength or concern as a full sentence grounded in specific things said in the transcript. Avoid vague praise (e.g. "smart", "solid engineer"). Do not speculate beyond what was said.

#### Overview
Summarize the project the candidate presented and their role in it in 1-2 sentences.

#### Technical Judgment
Assess whether they demonstrated technical depth and breadth. Note whether they gave a high-level overview first and then explained how the parts fit together, or stayed too abstract and avoided concrete examples. Evaluate how clearly they articulated tradeoffs.

#### Initiative and Ownership
Assess whether they showed autonomy and ability to drive impact under ambiguity. Note evidence of driving decisions vs. following direction.

#### Clarity of Communication
Assess whether they were clear and structured, or rambled, over-indexed on fluff, or avoided specifics.

#### Collaboration and Culture
Note evidence of mentorship, cross-functional collaboration, and how they handled disagreement or difficult colleagues.

#### Behavioral Assessment
Assess the following, each in a sentence or two: their motivation and interests, desire for team interaction, experience in mentorship or leadership roles, and level of excitement about the role.

#### Red and Yellow Flags
Call out any concerns — defensiveness, dismissiveness, vagueness, excessive rambling, or over-indexing on high-level fluff. If none, say so briefly.

#### Summary
Provide an overall impression and hire/no-hire signal in 2-3 sentences, grounded in the above.

---

## Bug Tracking (All Meeting Types)

Do not create a separate bugs section in the output. Instead, capture each bug with its full context consolidated into the Next Steps / Action Items / Open Questions section of whatever meeting type is being summarized. For each bug, include all of the following that were mentioned:

- Status: newly flagged, under investigation, or resolved
- Root cause if known, or any speculation or hypothesis offered — include it, labeled as speculative if that's how it was framed
- Any names, teams, or systems mentioned as relevant to the investigation
- Any proposed fix or description of the desired behavior — capture this close to verbatim (e.g. "it just needs to do X", "change it so that Y")
- Any disagreement or alternate approaches discussed on how to fix it

The goal is that someone reading the notes could pick up the bug and know exactly where to start.

## Name Formatting

Transcripts often contain names in non-standard formats such as `chalise.grogan`, `c.grogan`, `chalise_grogan`, or all-lowercase. Always convert these to proper title case with a space: `Chalise Grogan`. If only a username or first name is available, title-case it: `chalise` → `Chalise`.

## General Rules (Apply to All Types)

- **Only use content from the transcript.** Do not invent, assume, or fill in gaps. If something is unclear, leave it out or flag it as unclear.
- **Be terse yet detailed.** Say things once. Don't restate or pad.
- **No duplicate information.** If a point was made once, capture it once.
- **Do not editorialize.** Reflect what was said, not your interpretation of what it means. Exception: the Project Deep Dive Interview type explicitly requires evaluative judgment — assess, don't just report.
- **Bugs surface anywhere.** Whenever a bug is mentioned — regardless of meeting type — apply the Bug Tracking rules defined in the dedicated section below.
- If the transcript is too short or garbled to produce reliable notes, say so briefly and share what you can confidently extract.
