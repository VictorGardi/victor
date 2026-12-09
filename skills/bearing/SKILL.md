---
name: bearing
description: Chart big work whose outcome isn't fully clear yet. Outcome-first and fog-tolerant. A short interview where "don't know yet" is a valid answer, then agents research and settle what they can, escalating only one-way doors. Ends with a map of vertical slices, the remaining fog, and a verdict per slice (implement, grill-adr, or to-spec). Use instead of wayfinder when the user can't answer detail questions yet.
---

Find the direction for work that is too big for one session and too foggy to specify. The user knows roughly where they want to end up, not how. Never make them invent answers to get a map: a gap that is recorded honestly beats a decision made up to fill it.

Call the Skill tool for "domain-modeling" before you start, and follow it for `GLOSSARY.md` and ADR formats. Use glossary terms in every question.

## Rules

- **"Don't know yet" is a first-class answer.** It becomes fog on the map with a note on what would make it knowable. Never push, rephrase to extract an answer, or pick a default and present it as decided.
- **The altitude rules from grill-adr.** Keep an open decision only if it is worth a question: it changes what the end user experiences, it is hard to reverse, or it is a real choice between genuine alternatives the user would want a say in. Everything else the agents decide, or it stays fog. A decision is worth an ADR only if it passes all three tests: hard to reverse, surprising without context, and a real trade-off.
- **Outcome vocabulary only** in anything the user reads. If a question mentions code, rewrite it as user-visible behaviour.
- **Look up facts yourself** (sub-agent) instead of asking.
- **Nothing lives only in chat.** Everything goes to `.scratch/<slug>/` (or the repo's usual scratch location) as it arrives, so a dropped session can resume.

## Phase 1: Fog check and outcome interview (user)

First look up what you can: how the affected area works today, existing `GLOSSARY.md` terms and ADRs. Then:

- If the way to the outcome is already clear and fits one vertical slice, there is no fog. Say so, skip the map, and recommend grill-adr or implementing directly. Stop.
- Otherwise follow the "grilling" skill's round format (numbered questions, each with your recommended answer), with these changes:
  - Ask only outcome questions the research can't answer: who is affected, what better looks like, what is clearly out, hard constraints. Soft ceiling of 3 questions in round 1.
  - Every question has an explicit "don't know yet" option.
  - If most answers are "don't know yet", stop asking. Write the brief from what you have and mark the rest as fog.
- Write a one-paragraph **outcome brief**: what the user sees and does, non-goals, how we'll know it works. State plainly which parts are not yet known. Play it back in plain words and ask the user to confirm or correct. On a correction, update and play back again. Do not continue before confirmation.

## Phase 2: Research (sub-agents)

Dispatch parallel sub-agents, as many as the problem needs:

- how the system behaves today in the affected area
- `GLOSSARY.md` terms and existing ADRs that constrain the area (flag conflicts)
- external docs or prior art, where an outside system or library is involved

Each returns facts with file or source references, not opinions. Every sub-agent prompt ends: "you cannot reach the user; return findings, never ask".

## Phase 3: Chart the map

Write `.scratch/<slug>/map.md`:

```markdown
## Outcome brief
## Slices
<!-- vertical slices toward the outcome: each with its user-visible outcome and the open decisions it needs -->
## Decisions so far
<!-- one line per settled decision: gist, decided by, link to the log entry -->
## Fog
<!-- in scope but not sharp enough to ask. Each patch: the suspected question and what would make it knowable -->
## Out of scope
<!-- ruled out of this effort, with why. Never graduates -->
```

**Fog or ticket?** The test is whether you can state the question precisely now, not whether you can answer it. If you can, it's an **open decision** (drop it if it isn't worth a question). If you can't phrase it sharply, it stays fog. Don't pre-slice fog into ticket-sized pieces.

Each open decision gets a type:

- **research**: a fact an agent can look up.
- **prototype**: a cheap, rough artifact the user reacts to, for when "how should it look or behave" is the question. Calls the "prototype" skill. Needs the user.
- **decision**: a trade-off to settle. Goes to Phase 4.
- **task**: manual work that must happen before a decision can be made. Nothing else.

Fog is never an error. A map with a lot of fog is a correct map.

## Phase 4: Agent-vs-agent resolution

You are the **interviewer**. Each round, spawn a **fresh, stateless respondent** sub-agent and give it the outcome brief, the research, the decision log so far, and this round's open decisions. Statelessness means it re-reads the log each time. The respondent's instructions:

- Answer each question from evidence. Spawn your own research sub-agents when the evidence isn't in hand.
- Tag every answer `decided` (an ADR or the user already settled it), `inferred` (reasoned from evidence, state it) or `needs-human`.
- Never agree just because the interviewer suggests an answer. Say what the evidence supports, or say `needs-human`.
- Give the strongest alternative and what it would do to the outcome.
- If the evidence can't settle it and it isn't sharp enough to ask, answer `fog` and say what would make it knowable.
- You cannot reach the user; return findings, never ask.

Each question you write has plain-words background, 2–4 options with what each does to the outcome, and your recommendation.

Interviewer rules:

- Work the frontier in rounds: ask every open decision that is unblocked. Cap at 4 rounds, or stop earlier when none remain.
- After each round, **graduate fog**: any patch the answers have made sharp becomes an open decision for the next round. Record what stays fog and why.
- Update `GLOSSARY.md` inline when a term is resolved. No implementation detail in it.
- **Escalate to the user** only when: it's a one-way door; it changes what the end user experiences; it's a product preference research can't settle; the respondent answered `needs-human`; or it conflicts with an existing ADR. Batch escalations into one round with AskUserQuestion, up to 4 per call, each with background, options with outcome impact, the respondent's answer and your recommendation. Every escalation also offers "don't know yet", which sends it back to fog.
- If interviewer and respondent still disagree after the round cap, do not pick silently: escalate it with both sides' options.
- Record each answer in the decision log as it arrives.

After the last round, spawn a fresh **checker** sub-agent. It reads the outcome brief, the slices and the decisions and returns, point by point, whether each "how we'll know it works" item is still reachable, `ok` or `blocking`. Outcome only, never technical choices. Fix or escalate blocking points before Phase 5.

## Phase 5: Output

Present all of this in chat:

1. **The map.** Slices in order, with each one's outcome in plain words.

2. **Q&A table.**

   | # | Question | Answer | Decided by | Basis |
   |---|----------|--------|------------|-------|

   `Decided by` is `user`, `respondent: decided`, `respondent: inferred` or `research`. Mark `inferred` rows with ⚠️. Ask with AskUserQuestion which rows to reopen, in pages of up to three rows plus "None on this page". Reopen, update, and ask again until no veto.

3. **Remaining fog.** Each patch with what would make it knowable and which slice it blocks. Say plainly what the user can't yet know and doesn't need to.

4. **What this means.** A short summary from the end user's side: what they can now do or will notice, what is ruled out, what could surprise them. No code terms.

5. **Verdict per slice.** Recommend one for each, with the signals that led to it:
   - **Implement right away**: one vertical slice, few areas touched, no one-way doors open, at most one ADR.
   - **Run grill-adr**: the slice has open decisions that are now sharp enough to settle, big or small. grill-adr drafts ADRs only for those that pass the ADR tests, so a slice with no ADR-worthy decision still fits.
   - **Run to-spec first**: it spans several slices, has remaining risk, or needs an agreed test seam.
   - **Wait**: it sits behind fog. Say which fog, and what resolves it.

Soft cap: if more than about six slices come out, say so. The scope is probably too big and should be split into separate maps.

Do not act on the result until the user approves.
