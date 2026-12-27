---
name: day-shift
description: Plan work with the user and turn it into issues the night shift can build unattended.
disable-model-invocation: true
argument-hint: "[idea, problem or issue number]"
---

# Day shift

The human-in-the-loop half of the work. You and the user decide what to build; `/night-shift` later builds, reviews and merges it with nobody watching. The user's attention is the scarce resource: spend it on what only they can decide.

Read the project's `## Shifts` section in `AGENTS.md` or `CLAUDE.md`. If there is none, or for any tracker command, read [PROJECT.md](../night-shift/PROJECT.md).

## 1. Open

List open `needs-info` issues: these are decisions the last night shift left for the user. Unless the user came with something urgent, settle them first. Record each answer on its issue, and swap the label back to `ready-for-agent` once nothing is left open.

Then take up what the user brought. With no topic given, show the `needs-triage` issues in one line each and ask what they want to work on.

## 2. Explore, then think together

Read the relevant code, the project's spec and related issues before asking anything. Whatever can be looked up, look up.

While the idea is still loose, contribute: offer two or three genuinely different directions with what each costs, say which you prefer, and point out what the user may not have considered. Converge when they do.

## 3. Ask only what matters

A question reaches the user only if it passes both tests:

1. **Different answers would build something noticeably different.**
2. **It is theirs to decide:**
   - intent: what this is for, who it serves, what is in and out of scope
   - domain: how the subject works, what is correct in it, what users should experience
   - significant technology: a new dependency or service, architecture that shapes later work, data formats, security, anything costly to reverse

Ask at most three at a time, the most important first, each with your recommendation and what it trades away. Stop as soon as no question passes both tests; zero questions is a fine outcome.

Decide everything else yourself (naming, code structure, test approach, edge cases with a sensible answer) and record it as an assumption.

## 4. Draft the issues

Slice the work so that each issue:
- delivers something that can be seen or verified on its own
- fits one agent's session
- can be built without further human input; work that needs a human is marked as such and gets no `ready-for-agent` label

Use this body:

```markdown
<What should be true afterwards, from the user's side, and why. A few sentences.>

Blocked by: #12, #14

## Done when
- [ ] <Observable result, checkable by someone who did not build it>

## Decided
- <Choices the user made that bind the implementation>

## Assumed
- <Choices you made. The night shift may depart from these for a good reason>

## Out of scope
- <Tempting neighbours to leave alone>
```

Leave out empty sections and the `Blocked by` line when nothing blocks it. Describe results, not file-by-file steps: a wrong technical detail here misleads the builder.

## 5. Hand off

Show the user the issue titles in build order, one line each on what it delivers, and any assumption they might plausibly disagree with. If a decision changes the project's spec, include that edit. Ask once for approval.

On approval, publish the issues with blockers first, so later ones can cite real numbers. Label them `ready-for-agent`, update the spec if agreed, and tell the user `/night-shift` is ready to run.
