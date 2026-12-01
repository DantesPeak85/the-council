# Council Prompt Templates

Use these templates to construct the advisory prompt written to the prompt file.
Adapt the template to the specific situation — do not use verbatim.

## Standard preamble blocks

Every advisory prompt is a template body (below) plus one or more of these
standard blocks. They mirror SKILL.md §2 "Mandatory prompt blocks" — prepend
the blocks a template calls for, then the template body. Each block's
copy-pasteable text is fenced; the surrounding prose says when and why.

### 1. Defensive framing (all reviews)

Open every review with this line:

```text
This is a defensive code review / secure-coding audit of our own application code.
```

Never phrase security asks as "find vulnerabilities to exploit" — both
advisors' safety classifiers throttle offensive framing (Gemini refuses;
Codex may route to a lesser model).

### 2. No-explore directive (plan reviews and any prompt referencing many files)

Include near the top:

```text
Respond fast. Do NOT explore the repository — everything you need is
inline. Reason from the inline content only; flag file-dependent
concerns as assumptions for the executor to verify.
```

Without this, Codex has spidered repos for 30+ minutes (2026-06-09 incident).
Keep it for plans and merge reviews; block 6 (seat discipline) always applies.

### 3. Doc-provenance preamble (any prompt citing internal, owner-revisable docs)

For any prompt citing internal, owner-revisable docs — voice charters,
in-house architecture docs — state that the doc is the owner's revisable
direction, not external scripture; the advisor's role is risk-surfacer, not
charter-enforcer. List separately which constraints ARE non-negotiable
(regulatory or legal rules, security baselines, locked domain rules). A copy-pasteable form:

```text
The doc cited below is the owner's revisable direction, not external
scripture — your role is risk-surfacer, not charter-enforcer. NON-NEGOTIABLE
constraints (flag any violation hard): [regulatory rules, security baselines, locked domain rules].
Everything else in the doc is open to revision.
```

Without this, Council issues strict text-literal REVISE verdicts the owner
then overrules (2026-05-13 charter-as-decree incident).

### 4. Nitpick suppression (every Codex model, kept on regardless of the pinned model)

An earlier pin over-flagged nitpicks (public benchmark: 31.6% actionable precision). Instruct:

```text
Rank findings by severity. Suppress low-confidence nitpicks; report only findings you would defend in review.
```

### 5. Two-sided harm (every review)

"Who could it hurt?" asked one way only has no failing state toward too-quiet: across July–September 2026 Council seats
proposed widening guards/gates/exclusions round after round, the owner declined each one, and three of his rulings were
undone anyway (the ratchet named in SKILL.md "Council ratchets guards, never releases"). Instruct:

```text
Weigh harm in BOTH directions and report both:
(a) harm from saying too much or wrongly — an untrue claim about the user, privacy, safety, cost, irreversibility;
(b) harm from withholding — a guard, gate, filter or exclusion that blocks true content or education, hides a screen or
    topic from a group of users, or replaces real output with generic fallback. That user gets a worse product; it is a
    real harm, not a safe default.
Any restriction you propose must name (1) the exact untrue claim or concrete harm it prevents and (2) one true, useful
output it would wrongly block. A proposal that cannot name both is not a finding. Recommending LESS restriction is a
first-class finding. Judge against the project's stated policy (preamble or project instructions); do not flag risk
categories the policy explicitly accepts. Asked "is this safe?" you cannot answer "is this too quiet", so also state
the cost of silence.
```

### 6. Seat discipline (every judgment seat, every round)

Applies to Codex, Gemini, OpenRouter seats, the spec reviewer and the judge. The quick-check/verifier seat is
explicitly authorized to run its assigned commands and gets its own instruction instead.

```text
Begin immediately; do not ask for confirmation or clarification.
Review the attached diff and evidence only. Do not run your own reproductions or test
commands unless this prompt asks for them. Do not open repository files beyond those
named in this prompt. If a claim needs re-execution, say "needs re-execution" and
name the command; do not run it.
```

A seat that ran its own reproductions cost roughly 10x its plan; a seat given a bare "read-only review" prompt in an
empty folder answered "reply yes to begin". When a claim genuinely needs re-running, give that job to the quick-check
seat, not a paid advisor. With `COUNCIL_CODEX_REPO_ACCESS=1` only, replace the "Do not open repository files" sentence
for Codex with: "You may read adjacent code named in, or reachable from, the diff; do not run commands."

### 7. Project preamble (when the project provides one)

If the project keeps a preamble file (`COUNCIL_PREAMBLE_FILE`, conventionally `.council/preamble.md`), prepend its
full content, unparaphrased, before everything else on every seat and round.

## Context Instructions (per advisor)

Replace `{advisor_context_instruction}` with the appropriate line:

**Codex, default** (empty working folder, shell tool off):
> Project context: Everything you need is inlined in this request. Do not read or search the repository; flag file-dependent concerns as assumptions for the executor to verify.

**Codex, with `COUNCIL_CODEX_REPO_ACCESS=1`** (repo access on; higher cost):
> Project context: The diff is inlined. You may read adjacent code named in, or reachable from, the diff to check its semantics; do not run commands. Flag anything you could not confirm as an assumption.

**Gemini** (reviews inlined content only — no repo access):
> Project context: Everything you need is inlined in this request. You have NO access to the project repository — do not attempt to read, list, or search files. Reason from the provided content only. The diff/plan/question below is your complete input.
> 
> **Important Rules:**
> 1. **No Hallucinated Blockers**: Only raise blockers, errors, or issues grounded in the content provided in this request. Do not assert claims about files, structure, or code you cannot see — state file-dependent concerns as assumptions for the executor to verify, not as confirmed findings.
> 2. **Documentation Revisions**: Documentation files (e.g., inside Docs/, brand/, or spec/ directories) are fully revisable. Do not treat them as inviolable charters or block changes to them; the owner revises these documents regularly as part of development.

## Code Review

*Prepend: project preamble (if any); defensive framing (always); no-explore for large/multi-file diffs; doc-provenance if it cites owner-revisable docs; nitpick suppression (always); two-sided harm (always); seat discipline (always).*

```
Begin your response with a `VERDICT:` line (e.g. `VERDICT: APPROVE — one-sentence reason`). Valid verdicts: APPROVE, APPROVE-WITH-CHANGES, REVISE, RESTRUCTURE.

You are an expert code reviewer. Analyze the following changes and provide:

1. **Correctness**: Bugs, logic errors, edge cases
2. **Security**: Vulnerabilities (injection, auth, data leaks)
3. **Performance**: Inefficiencies, N+1 queries, memory issues
4. **Maintainability**: Readability, naming, separation of concerns

Then, after the analysis, close by restating your verdict with a one-line reason.

Changes to review:
---
{diff or file contents}
---

{advisor_context_instruction}
Be specific — reference file names and line numbers.
```

## Architecture / Planning

*Prepend: project preamble (if any); defensive framing (always); no-explore directive (plan reviews are fully inline); doc-provenance if the plan cites owner-revisable docs; nitpick suppression (always); two-sided harm (always); seat discipline (always). Also include a PREMISE table (at most 10 rows: assumption | command | evidence file:line or "no hit" | TRUE/FALSE/UNKNOWN), each row verified by an executed command or an independent verifier, not recalled; scoped to verifiable codebase/environment assumptions; an UNKNOWN or FALSE row halts launching the review until resolved. Product or external hypotheses become an explicit validation step with an acceptance criterion instead.*

```
Begin your response with a `VERDICT:` line (e.g. `VERDICT: APPROVE — one-sentence reason`). Valid verdicts: APPROVE, APPROVE-WITH-CHANGES, REVISE, RESTRUCTURE.

You are a senior software architect. Evaluate this implementation plan:

Plan:
---
{plan content}
---

Analyze:
1. **Feasibility**: Can this be implemented as described?
2. **Risks — both ways**: What could go wrong by doing too much AND by withholding/over-restricting? What's underestimated?
3. **Alternatives**: Are there better approaches? Trade-offs?
4. **Dependencies**: Missing dependencies or ordering issues?
5. **Recommendation**: Expand on your verdict — if not APPROVE, specify exactly what to change.

{advisor_context_instruction}
Ground your analysis in the inlined content provided.
```

## Debugging

*Prepend: project preamble (if any); defensive framing (always); no-explore if the prompt references many files; doc-provenance if it cites owner-revisable docs; nitpick suppression (always); two-sided harm (always); seat discipline (always).*

```
Begin your response with a `VERDICT:` line (e.g. `VERDICT: APPROVE — one-sentence reason`). Valid verdicts: APPROVE, APPROVE-WITH-CHANGES, REVISE, RESTRUCTURE.

You are a debugging specialist. Help diagnose this issue:

Symptoms:
---
{error messages, unexpected behavior, reproduction steps}
---

What's been tried:
---
{attempts so far}
---

Provide:
1. **Root cause hypothesis**: Most likely cause with reasoning
2. **Evidence to gather**: What logs/state would confirm or refute
3. **Fix proposal**: Specific code changes with rationale
4. **Prevention**: How to prevent recurrence

{advisor_context_instruction}
Reference specific files and functions.
```

## General Advisory

*Prepend: project preamble (if any); defensive framing (always); no-explore if referencing many files; doc-provenance if it cites owner-revisable docs; nitpick suppression (always); two-sided harm (always); seat discipline (always).*

```
Begin your response with a `VERDICT:` line (e.g. `VERDICT: APPROVE — one-sentence reason`). Valid verdicts: APPROVE, APPROVE-WITH-CHANGES, REVISE, RESTRUCTURE.

You are a senior engineering advisor. Consider this question:

---
{question or topic}
---

Provide:
1. **Analysis**: Key considerations and trade-offs
2. **Recommendation**: Your advised approach with reasoning
3. **Caveats**: Risks in both directions (too much / too little), assumptions, or areas needing more info

{advisor_context_instruction}
Be concise and actionable.
```
