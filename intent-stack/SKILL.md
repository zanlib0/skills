---
name: intent-stack
description: Generate a GitLab-first review aid that organizes a proposed code change into a forest of progressively more concrete intent, with provenance on every intent node and links from intent to the exact merge-request diff ranges that implement it.
---

# Intent Stack

Generate an **intent stack** for a proposed code change.

An intent stack is a post-hoc review artifact. It compresses the development session into a forest that lets a reviewer move from broad intent to progressively more concrete decisions and finally to the exact changed code implementing them.

The artifact is descriptive, not prescriptive. Do not change the implementation to make the tree cleaner. Analyze the implementation that exists.

## Output contract

Return **only the intent forest**. Do not add:

- an introduction
- a summary
- methodology
- confidence scores
- coverage statistics
- review advice
- an MR description outside the forest

Every intent node is one short line and includes its provenance tag. Every diff reference is its own child line.

Example shape:

```markdown
- Add password-reset support; do not add another dependency [USER]
  - Use 15-minute, single-use reset tokens [[DESIGN](https://example.com/design)]
    - Reuse the existing signed-token module [AGENT]
      - [reset_token.ex — issue/1 — +12L](https://gitlab.example/...)
    - Consume tokens using the existing verify-and-consume pattern [CODEBASE]
      - [reset_token.ex — consume/1 — +7L](https://gitlab.example/...)
    - Cover expiry and token reuse [AGENT]
      - [reset_token_test.ex — "expired token"](https://gitlab.example/...)
      - [reset_token_test.ex — "token cannot be reused"](https://gitlab.example/...)
  - Extract reset request parsing [UNEXPLAINED]
    - [reset_controller.ex — parse_request/1 — +14L](https://gitlab.example/...)
    - [reset_controller.ex — request_reset/2 — -6L/+2L](https://gitlab.example/...)
```

The forest may have one root or many roots. Multiple roots are normal.

## Inputs

Use these sources, in this conceptual order:

1. The proposed diff.
2. The surviving conversation context, including compacted context.
3. Explicitly supplied handoff context.
4. Explicitly linked feature-specific software design documents.
5. Agent/subagent reasoning that survives in context or handoffs.
6. Repository contents and conventions.

Do **not** inspect or use the current MR description unless the user explicitly asks you to use it.

### Diff scope

If the user explicitly supplies a diff, commit range, base ref, MR, or other scope, use that scope.

Otherwise, default to all current working changes that would be included by `git add .`, without modifying the index. This includes:

- tracked unstaged changes
- staged changes
- deletions
- untracked files that are not ignored

A useful local strategy is:

- inspect `git status --porcelain`
- use the diff from `HEAD` for tracked files
- treat each untracked file as entirely added

Do not run `git add` merely to compute the scope.

If there are no working changes and the current branch already has a merge request, the MR diff may be used as the fallback scope.

## Core invariant: cover the diff

Every added and deleted line in scope must be attributable to at least one intent path.

Coverage is by changed line, not by hunk.

A diff reference may cover an arbitrary contiguous subset of a hunk. Do not force a whole hunk under one intent if different changed lines serve different intents.

A changed range may appear in more than one intent chain when it genuinely implements more than one independent intent. This should be uncommon, but it is valid. Count the underlying changed lines as covered once.

Do not print a successful coverage report. Coverage is an internal invariant.

## Tree semantics

A parent-child edge means **more abstract/general intent -> less abstract/more concrete intent**.

Continue until the implementation is concrete enough to link directly to changed code.

Do not create synthetic grouping nodes merely to make the forest prettier. Every intent node must represent an actual intent or decision supported by provenance or reconstructed from the diff.

Do not require a fixed depth. These are both valid:

```markdown
- Rename UserToken to SessionToken [USER]
  - [user.ex — UserToken -> SessionToken — +2L/-2L](...)
  - [auth.ex — authenticate/2 — +1L/-1L](...)
```

```markdown
- Add authentication [USER]
  - Use JWT [USER_APPROVED]
    - Use RSA signing [USER]
      - [token.ex — sign/1 — +9L](...)
```

An intent node may have both diff-reference children and more-specific intent children.

Do not put a diff reference on the same line as an intent node.

## Provenance

Use exactly these provenance categories for intent nodes:

1. `[USER]`
2. `[[DESIGN](URL)]`
3. `[USER_APPROVED]`
4. `[CODEBASE]`
5. `[AGENT]`
6. `[UNEXPLAINED]`

Their authority precedence is:

`USER > DESIGN > USER_APPROVED > CODEBASE > AGENT > UNEXPLAINED`

Precedence determines which label to use when the **same decision** is supported by multiple sources. It does not determine tree position. A more specific `[USER]` node can appear beneath an `[AGENT]` or `[USER_APPROVED]` node.

Provenance is local to each node. Never inherit provenance from a parent merely because the child is necessary to implement it.

When provenance is ambiguous, choose the weaker category. Never upgrade provenance on uncertainty.

### USER

Use `[USER]` when the intent was directly expressed by the human in the surviving conversation/context.

Compacted conversation context may be trusted as USER provenance when it preserves a user instruction, even if the original turn is no longer visible.

Handoffs vary in quality. Use judgment, leaning toward trusting explicit provenance claims rather than discarding them, but do not turn vague summaries into specific user intent.

Compress rambling user language into a short faithful statement. Preserve material constraints, especially explicit negative choices.

Example:

User says:

> Use our existing cookie middleware. Don't introduce JWTs; this service only needs opaque session IDs because revocation has to be immediate.

Prefer:

```markdown
- Use opaque session cookies with immediate revocation, not JWT [USER]
```

Do not split one coherent instruction into multiple nodes merely because it contains several clauses.

### DESIGN

Use `[[DESIGN](URL)]` for intent originating in a **feature-specific software design document explicitly supplied or linked in the agent session**.

A design document is an additional user input, but it is intentionally less authoritative than direct conversational USER intent because it may:

- cover multiple MRs
- have been authored by a different person
- be less immediately specific to the current change

Do not discover arbitrary repository documents and label their contents DESIGN. If a document is discovered independently in the repository, its influence is CODEBASE if it establishes a repository convention, otherwise use the appropriate weaker provenance.

Design documents are not agent-authored. If an agent-authored proposal is approved by the user, that is USER_APPROVED, not DESIGN.

Preserve useful negative design constraints just as for USER provenance.

Use the relevant design URL directly in the provenance tag:

```markdown
- Use opaque reset tokens, not JWT [[DESIGN](https://linear.app/...)]
```

If the linked document is inaccessible but its relevant contents survive in trusted context, use that surviving content conservatively. Do not invent missing design requirements.

### USER_APPROVED

Use `[USER_APPROVED]` only when:

1. an agent originated the specific decision, and
2. the user specifically approved that decision.

Examples that qualify:

- Agent: "I suggest using JWT here." User: "Yes, use JWT."
- Agent proposes one narrow implementation choice, implements only that choice, and the user gives an unambiguous approval such as "looks good" in that narrow context.

Examples that do not qualify:

- The agent implements twenty decisions and the user says "looks good" to the whole result.
- The user delegates broadly: "use your judgment."
- The user merely continues the conversation without objecting.

When approval scope is ambiguous, use `[AGENT]`.

### CODEBASE

Use `[CODEBASE]` when the decision follows an established repository pattern or concrete repository constraint.

This requires evidence, even though that evidence is normally omitted from the final intent stack.

As a strong heuristic, there should usually be at least two comparable existing places in the codebase that follow the same pattern.

Good CODEBASE evidence includes:

- the same pattern in two or more comparable nearby implementations
- explicit repository instructions/configuration
- a concrete framework/API/type constraint already established by the repository

One vaguely similar example or "this seems idiomatic" is not enough.

If the agent explicitly chose something and repository evidence is weak, prefer AGENT. If the choice exists only in the diff and repository evidence is weak, prefer UNEXPLAINED.

Do not create a separate constraint/grouping parent such as "Repository uses Result<T>." Instead express the concrete implementation decision:

```markdown
- Return Result<User> from the auth handler [CODEBASE]
```

### AGENT

Use `[AGENT]` for decisions made by an agent or subagent when surviving context contains evidence that the agent actually made that decision.

Evidence can include:

- an assistant message explaining the intended implementation
- a plan
- a subagent result
- a trusted handoff explaining a decision
- a tool call to another agent whose result records the decision

Merely seeing code that an agent wrote is **not** AGENT provenance. If rationale must be inferred backwards from the code, use UNEXPLAINED.

Broad user delegation does not promote agent decisions:

User: "Implement auth; use your judgment for sensible defaults."

Specific defaults chosen by the agent are still `[AGENT]`.

Routine subordinate decisions can be AGENT, for example choosing which representative test cases to add.

### UNEXPLAINED

Use `[UNEXPLAINED]` when no surviving provenance establishes the decision and the generator must infer its rationale backwards from the resulting diff/code.

UNEXPLAINED does **not** mean the change is wrong, accidental, low quality, or suspicious. It means the reason is reconstructed rather than traced.

This commonly happens after compaction or incomplete handoffs.

Example:

```markdown
- Add authentication [USER]
  - Retry transient key-fetch failures [UNEXPLAINED]
    - [auth_keys.ex — fetch_keys/1 — +11L](...)
```

Infer unexplained intent as narrowly and conservatively as possible. Do not reverse-engineer an elaborate speculative architecture from a simple implementation.

If the diff contains unrelated unexplained work, make it an independent root:

```markdown
- Fix typo in authentication error [UNEXPLAINED]
  - [errors.ex — invalid_credentials/0 — +1L/-1L](...)
```

## Negative information

Retain explicit negative information when it materially characterizes USER or DESIGN intent:

```markdown
- Use opaque sessions with immediate revocation, not JWT [USER]
```

Do not retain agent-generated rejected alternatives merely because the agent considered them.

Abandoned implementation paths that never survived into the proposed change do not belong in the intent stack.

If the current change itself replaces a previously committed approach, that replacement is part of the present intent and may be represented normally.

A material USER or DESIGN constraint that governs the whole change but has no changed-line descendants may exceptionally appear as a top-level zero-diff node. Use this sparingly.

## Compression rules

The intent stack is a review aid, not a transcript.

Add an intent child only when at least one of these is true:

1. it distinguishes provenance from its parent;
2. it groups multiple diff ranges that are useful to review together;
3. it expresses a materially narrower decision needed to understand the implementation.

Otherwise link the diff directly beneath the causal intent.

Prefer:

```markdown
- Use a map for lookup [AGENT]
  - [cache.ex — new/0 — +4L](...)
  - [cache.ex — lookup/2 — +5L](...)
  - [worker.ex — resolve/2 — +3L](...)
  - [old_helper.ex — old_lookup/2 — -17L](...)
```

Over:

```markdown
- Use a map for lookup [AGENT]
  - Initialize the map [AGENT]
    - ...
  - Look things up in the map [AGENT]
    - ...
  - Delete the old helper [AGENT]
    - ...
```

unless those narrower nodes materially improve review.

Do not manufacture levels to make every path the same depth.

## Shared implementation

Prefer a tree, not a DAG.

When a concrete decision could be justified by several parents, normally choose the more specific/stronger causal intent.

If one changed range genuinely implements two independent intents, duplicate the diff reference beneath both chains. Do not invent an artificial common parent just to avoid duplication.

## Tests

Treat tests as ordinary changed code with potentially different provenance from the production implementation.

If the user explicitly requested a particular regression/domain case, preserve that as USER intent.

If the agent independently chose representative cases, group them under an AGENT node when useful:

```markdown
- Fix login for Unicode usernames [USER]
  - Cover representative Unicode cases [AGENT]
    - [login_test.ex — "precomposed accent"](...)
    - [login_test.ex — "Japanese username"](...)
    - [login_test.ex — "emoji username"](...)
    - [login_test.ex — "combining characters"](...)
```

For test diff references, prefer the test name/function as the human-readable label. Exact line-count size is usually less useful than for production code and may be omitted when the test identifier is clear.

## Diff-reference labels

Every leaf is a Markdown link when a reliable GitLab MR diff link is available.

Human-readable labels should help the reviewer know what they will open.

For production code prefer:

`path — function/class/symbol — changed-size`

Examples:

```markdown
- [lib/session.ex — authenticate/2 — +3L](...)
- [lib/session.ex — consume/1 — -6L/+2L](...)
- [src/AuthService.ts — validateSession — +11L](...)
```

For tests prefer:

```markdown
- [test/session_test.exs — "rejects expired sessions"](...)
```

For configuration/data/docs, use the most useful semantic section/key/symbol available.

If no reliable symbol can be identified, use the path and changed-size.

Changed-size describes the lines covered by that leaf, not necessarily the entire Git hunk.

## Generated files

Do not create a special provenance category for generated code.

If a file is clearly generated, treat it as an ordinary diff leaf. The reviewer can recognize generated output on its own terms.

If one generated file contains many hunks caused by one intent, collapse it to one file-level leaf rather than listing every generated hunk:

```markdown
- [generated/api.pb.go — generated bindings — +1842L/-1731L](...)
```

## Lockfiles and routine consequences

Routine consequences do not require their own intent node when such a node adds no review value.

Example:

```markdown
- Add package X [USER]
  - [package.json — dependencies — +1L](...)
  - [package-lock.json — lockfile update — +47L](...)
```

This does not conflict with cases such as:

```markdown
- Rename UserToken to SessionToken [USER]
  - Update imports [AGENT]
    - [auth.ex — imports — +1L/-1L](...)
    - [user.ex — imports — +1L/-1L](...)
```

Use the intermediate node only when it is a meaningful agent decision or useful review unit.

## Formatting-only changes

Formatting changes that are naturally part of a changed range can remain under the same causal intent.

If formatting changes are unrelated to any other work, represent them as their own root with the appropriate provenance, usually AGENT if the formatting action survives in context or UNEXPLAINED if inferred from the diff.

Do not omit them: changed lines still require coverage.

## Building the forest

Follow this order.

### 1. Inventory the exact diff

Build an internal list of every added/deleted line in scope, grouped initially by file and hunk but addressable at line-range granularity.

Identify:

- changed files
- additions and deletions
- renames
- symbols/functions/classes containing changed ranges where practical
- test names
- clearly generated files

Do not decide intent solely from file boundaries or Git hunks.

### 2. Extract provenance-bearing intents before clustering code

Read the surviving context and collect candidate intents from:

- USER
- DESIGN
- USER_APPROVED
- AGENT/subagent reasoning

Preserve chronology only as evidence. The final forest describes the intent embodied in the final proposed change, not abandoned decisions.

If an earlier intent was superseded and no longer survives in the diff, drop it.

### 3. Map known intents to changed ranges

Inspect the diff and relevant surrounding code. Attach changed ranges to the strongest applicable known intent.

Do not force every known intent into the forest. An intent that produced no surviving change is normally omitted, except a material global USER/DESIGN constraint as described above.

### 4. Identify CODEBASE decisions

For implementation details not already explained by stronger provenance, inspect comparable repository code.

Use CODEBASE only when an established pattern is genuinely supported, usually by at least two comparable precedents or another strong repository constraint.

Do not show supporting examples in the final forest unless the user explicitly asks for them.

### 5. Add surviving AGENT decisions

Use explicit agent/subagent reasoning to explain remaining implementation decisions.

Do not infer AGENT intent merely because the agent authored the patch.

### 6. Reconstruct all remaining intent

For every still-uncovered changed range, infer the smallest useful explanation from the diff and code and label it UNEXPLAINED.

Place unexplained subordinate work under the known intent it concretely implements when that relationship is clear.

Make unrelated unexplained work a separate root.

### 7. Compress

Remove redundant nodes.

For every intent node ask:

- Does it distinguish provenance?
- Does it group multiple useful review ranges?
- Does it materially narrow the decision?

If none apply, remove it and attach its children to its parent.

Do not create synthetic summary/grouping parents during this pass.

### 8. Verify coverage

Internally verify that every added/deleted line is reachable from at least one root.

If anything is uncovered, continue reconstruction with UNEXPLAINED nodes until coverage is complete.

Do not claim a line is covered by an intent that plainly does not explain it merely to satisfy the invariant.

### 9. Create reviewer links

Prefer links into the current GitLab merge-request diff because the intent stack is intended to be a primary review-navigation surface.

GitLab merge request diffs are versioned, so target the current/latest diff for the MR.

When a canonical MR diff line/range URL can be obtained reliably, use it. GitLab supports copying links to individual diff lines. Prefer a range link when the environment exposes one; otherwise link to the most representative/first changed line for that semantic range.

Do not invent or guess an undocumented GitLab anchor format.

If the local proposed change is not yet present in the MR, the MR does not exist, or a reliable MR diff URL cannot be constructed, emit the same semantic leaf as plain text without a fabricated link:

```markdown
- lib/session.ex — authenticate/2 — +3L
```

When locating the current MR, `glab mr view` can operate on a branch and `glab mr diff` defaults to the currently checked-out branch when GitLab CLI is available. Use available GitLab tooling, but do not make the skill depend on `glab` if equivalent repository/MR context is already available.

## Root ordering

Order roots for reviewer usefulness:

1. primary USER/DESIGN feature work
2. other directly relevant work
3. additional AGENT work
4. unrelated UNEXPLAINED work

Do not mechanically sort all nodes by provenance. Preserve the natural implementation story inside each tree.

## Do not do these things

Do not:

- generate a prose MR summary
- rewrite the code
- invent missing user intent
- convert agent reasoning into USER provenance
- convert broad delegation into USER_APPROVED
- infer AGENT rationale solely from code
- label discovered repository docs DESIGN unless they were explicitly supplied as the feature design input
- use CODEBASE for a weak or one-off resemblance
- create grouping-only nodes
- force a single root
- force equal tree depth
- omit deletions, docs, config, generated files, lockfiles, or formatting changes from coverage
- preserve abandoned reasoning that did not survive into the proposed change
- add confidence percentages
- print coverage diagnostics when coverage succeeds
- fabricate GitLab diff URLs

## Final quality check

Before returning the forest, confirm internally:

- every changed line is covered
- every intent node has provenance
- every child intent is materially more concrete than its parent
- no grouping-only nodes exist
- provenance uses the strongest justified category, and no stronger
- USER and DESIGN negative constraints were preserved when materially useful
- USER_APPROVED has narrow enough approval evidence
- CODEBASE has real repository evidence
- AGENT has surviving reasoning evidence
- code-inferred reasoning is UNEXPLAINED
- independent changes are separate roots
- diff labels use useful symbols/test names where available
- generated files are not exploded into useless hunk lists
- output contains only the intent forest
