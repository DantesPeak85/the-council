# Reviewer selection — which advisors, which models, how many rounds

Derived from a full three-round review of a launch-gating plan (2026-08-04), where every
advisor was run on the same prompt and their findings compared. The rules below are what that
session established empirically. Each carries its evidence so it does not get eroded by a future
session that finds it inconvenient.

---

## 1. Pick the panel by CONSEQUENCE, not by how big the diff is

| Tier | What it covers | Panel |
|---|---|---|
| **Routine** | ordinary diffs, bug fixes, refactors, single-file changes | quick-check seat + **Codex** + **Gemini** |
| **Hard-to-reverse** | architecture, migrations, auth/privacy, wire contracts, and later rounds on a plan (a plan's first round routes via Spec / plan) | quick-check seat + **Codex** + **Gemini** |
| **Spec / plan, first round** | every spec, design doc or plan an executor will build from | quick-check seat + **Codex** + **Gemini** + **spec reviewer** (strongest model, high effort, read-only) |
| **Milestone** | launch-gating work; the merge of a stage that ships a fix | quick-check seat + **Codex** + **Gemini** + **milestone judge** (strongest model, high effort) after the evidence table exists |

The spec reviewer runs only on a Spec / plan first round; the milestone judge only on Milestone.

Codex + Gemini on every round, mandatory unless the owner says otherwise; **Qwen / GLM only when the owner asks in that conversation**. No tier adds them automatically. Seats are named by ROLE, never model version: model aliases move, roles do not. Gemini routing: routine, spec, hard-to-reverse and voice-prompt rounds use `gemini-4-neon`; milestone uses `gemini-4-carbon`.

Review depth follows risk: the light path (tests plus a line-level linter, no council) is only for no-behavior plumbing: generated files, snapshots, README rows, doc notes, test-only changes. Everything else follows the tier table.

Cost anchors (read both): a plan round on a milestone panel ran ≈ **$0.57 and ~40 minutes**. Large DIFF reviews run far higher: the usage plan counts ONE read of the prompt, but a multi-turn, tool-using seat (repo access on) re-reads it every turn, so real cost has run **7-20x the estimate** on big diffs; default empty-folder single-shot seats run near 1x input plus output, and plan and fix-only rounds run ~1-5x. Actuals arrive only at exit, so set a run budget before launching, launch parts one at a time (before each part: running total + that part's estimate x expected multiplier must stay under budget; stop after any overrun), and shrink scope before splitting (SKILL.md "Budgeting a round"). When a big diff is split per lane, add one whole-system round built from interfaces and docs, not diffs.

### Why several seats, and not two

The panel earns its keep because the reviewers fail *differently*, not because more opinions are
better. Overlap in the source session was low — each found material the others missed:

| Reviewer | The lens it actually brings | Representative unique catch |
|---|---|---|
| **Codex (pinned model; standard `gpt-6-astra`)** | code semantics, impossibility, threat model | "atomic compare-and-serve cannot exist — no transaction spans a DB check and bytes reaching a client"; time-derived state absent from a cache key; a `run_id` header being spoofable |
| **Gemini** | product + operational consequence | a 1-minute cron poll meaning 70 s of generic copy after every user action; a DB transaction held across a 22 s model call exhausting the pool; the arithmetic showing a precompute wasted 70% |
| **Qwen** | structure, completeness, missing gates | no go/no-go gate on the metric the whole design depended on; an entire workstream silently dropped between plan versions |
| **Quick-check seat** | re-runs reality against **our own** claims | three factual errors in the authoring agent's own document — a wrong arithmetic result, a count off by 2×, a figure built on a lagging data export |

**The quick-check seat is not a fifth opinion — it is the only reviewer that checks whether *we* told the truth.**
The advisors reason about the text they are given. The quick-check seat re-executes the claims. Adding a fifth
*model* adds little; dropping this seat removes a whole failure class. Seats are complementary lenses, not a hierarchy: a blocker from any seat stands until refuted by a command or a named fact, never by another seat's approval.

---

## 2. The Codex seat: pin the model, and never read a truncated listing

**Native default:** the model in `~/.codex/config.toml` (standard: `gpt-6-astra`), overridable per invocation with `CODEX_MODEL`; effort per review tier (medium routine / high hard-to-reverse / xhigh milestone). Verify the invoke
banner shows both. By default the seat runs in an empty folder with its shell off (no repo access unless `COUNCIL_CODEX_REPO_ACCESS=1`).

**On native failure** (429, "Quota exhausted", rate limit — read the error log, do not guess),
fall back to OpenRouter with **the same model id as the native pin** (standard: `openai/gpt-6-astra`). For default (inlined-only) runs use the non-invasive form `--openrouter-only --openrouter openai/<native model>` (no config edit); a hand-made `config.toml` provider switch is only for a human-managed fallback when repo access is needed.

> **This is load-bearing.** In the source session the fallback first ran `openai/gpt-5.3-codex`,
> chosen off a model list truncated by `head -20` that cut off right before the 5.6 family. It
> returned **REVISE**. Re-run on `gpt-5.6-sol` (the pin at the time; historical evidence only), the *identical prompt* returned **RESTRUCTURE** plus
> three critical findings no other reviewer produced. **Model choice changed the verdict.**
>
> When resolving a model id, list the full family and grep it — never `head` a model listing.

An earlier pin over-flagged nitpicks (public benchmark: 31.6% actionable precision), which is why the prompt
templates carry the suppression instruction — kept on for every Codex model until measured otherwise. Take the recall; filter the noise.

---

## 3. The Qwen seat and the GLM seat — both only on the owner's ask

Both are **OpenRouter seats driven by the script since 1.6.0**: `--openrouter qwen`
or `--openrouter qwen,glm`, alone (`--openrouter-only`) or alongside the CLI
advisors. No hand-built curl — that is how the truncated-listing wrong-model review of
2026-08-04 happened.

- **Model: the NEWEST flagship on OpenRouter's live listing at launch**:
  `qwen/qwen<ver>-max(-mmdd)` and `z-ai/glm-<ver>`, numeric version order, flash / turbo /
  preview / thinking / vision variants and `:free` / `:batch` rows ignored. The banner prints the
  id and its source; `<seat>_usage.log` records the model actually served. `COUNCIL_QWEN_MODEL` /
  `COUNCIL_GLM_MODEL` pin explicitly. If the listing is unreachable the script says so loudly and
  uses its last-known id (2026-09-06: `qwen3.8-max-0902`, `glm-5.3`).
- **`max_tokens` 32000 by default** (`COUNCIL_OPENROUTER_MAX_TOKENS`). At 9,000 Qwen spent **9,002
  completion tokens entirely on reasoning and returned zero visible text**. The script detects
  that shape and names it (`starved: N reasoning tokens, empty content`).
- The driver line (*keep internal reasoning short, start with VERDICT:*) rides in both the system
  and the user turn — Qwen ignored a system-only instruction on the 2026-09-06 probe.
- Effort follows `COUNCIL_CODEX_EFFORT` (`COUNCIL_OPENROUTER_EFFORT` to decouple).
- Cost: Qwen ~$0.08 for a 26 KB diff review at medium (2026-09-06), ~$0.15 for a 42 KB plan.
- GLM: an unmeasured lens, opt-in only, in no tier by default. ~$0.02 per 26 KB diff review at
  medium, ~70 s. Responses stream (a NON-streaming GLM request sat 9 minutes receiving only
  keep-alive whitespace, then timed out), so a timeout still leaves `<seat>_partial.md`.

Qwen's distinctive contribution (no measured ranking) is finding **absences** — the
gate nobody specified, the section that quietly disappeared between drafts. That is a different
search than either Codex or Gemini performs.

---

## 4. Claude-side seats — quick-check by default, judge at merge

All Claude-side seats are read-only: no writes AND no git-state changes (no stash, checkout, clean, reset, branch switch; use `git show`; if a repo-wide check disagrees with a report, say "cannot verify"). Each seat's first command verifies the declared REVIEW STATE (the base plus the supplied changes, or the reviewed head commit); any unexpected difference means stop and report.

**Quick-check seat — run it alongside every Council invocation (medium effort; low sometimes skips running the checks).** It is explicitly authorized to run its assigned commands.
Its work is mechanical: re-run the query, re-grep, re-count, re-read the file. Reasoning effort does
not make a grep more true. In the source session it produced the single most decisive finding,
mechanically refuting the plan's load-bearing claim before any advisor spoke. It returns rows
`claim | command | raw output | VERIFIED/REFUTED/UNCHECKABLE`, first stating what the brief got wrong.

**Spec / plan reviewer — first round of every spec or plan (high, judgment only).** Five questions in order: right problem? better design? what is it silent on? who could it hurt, in both directions? is "done" testable? Output VERDICT APPROVE | REVISE | RETHINK, at most 8 ranked findings, one plain-English decision for the owner. It receives the document plus a PREMISE table (at most 10 rows of verifiable codebase/environment assumptions, each verified by an executed command or independent verifier; an UNKNOWN or FALSE row halts launching the review) and does not go gathering.

**The quick-check seat's limiting factor is claim ENUMERATION, not effort.** Coverage is a function of which claims
it is pointed at — and an authoring agent will naturally hand over the claims it feels confident
about. So:
- Extract the claim list **mechanically** from the document — every number, count, `file:line`,
  "already exists", "X does Y". Do not curate.
- Where possible run it as a **subagent that never sees the authoring reasoning** — just the
  document and the repo. Otherwise the same context that produced the error chooses what to check.

**Milestone judge (high) — only when the deliverable commits to a specific fix.**
It receives the claim list, the gatherer evidence table, the diff and the stated root cause. Job 1: verify the residue no command can settle. Job 2: name the defect class (the judge does not grep: the verifier runs the sibling-class search and hands the judge the evidence). Verdict VERIFIED / WITH CAVEATS / REFUTED plus class closure CLOSED / PARTIAL / NOT CLOSED.
High buys one thing low structurally cannot: the judgment *"does this fix close the class, or only
the named trigger?"* That has no command to run. In the source session it found that a plan fixed
four call sites where it should have fixed the shared wrapper — leaving the fifth caller free to
reintroduce the same bug.

Do **not** run high on investigations or plans that merely describe work; low is genuinely enough
there. Budget roughly **one high pass per shipped stage, at merge** — not one per document. High is
expensive even on a Max x20 plan.

### High must delegate the gathering — it is for judgment, not lookup

Measured on the source session's high pass: **~25 claims verified, 24 of which needed a shell
command and exactly one needed reasoning** — and that one produced the entire unique value (a plan
fixing four call sites where it should have fixed the shared wrapper). Running all 25 at high effort
paid a premium 24 times for work a `grep` does better.

Run high as three tiers, and never let a higher tier do a lower tier's work:

| Tier | Does | Runs on |
|---|---|---|
| **T1 — no model** | anything with a deterministic command: counts, `file:line` existence, `git log`/`diff` drift, re-running a test, query or build | plain shell in the main session |
| **T2 — cheap delegate** | claim extraction + per-claim verification where a command must be composed; returns *claim → command run → raw output* | subagent on the cheapest capable model at **low** effort (it runs pre-enumerated single commands; the medium-effort quick-check seat differs because it composes commands and judges what each claim means) |
| **T3 — high, main session** | only the residue: claims that **cannot** be re-run, and the class-closure question — *"does this fix close the class, or only the named trigger?"* | main session, high effort |

**Four rules that make the tiering real:**

1. **If the high-effort pass is reading files to discover what a claim says, the delegation failed.**
   T3 should receive a finished evidence table and spend its budget on judgment alone.
2. **T2 returns raw command output, never a summary or a verdict.** A cheap verifier's report is
   itself a claim — summarising at T2 moves the over-claim problem down a tier and hides it behind a
   smaller model. This is the same discipline the judge applies to everyone else; it applies to its
   own delegates.
3. **Skip T3 entirely** when T1+T2 return zero discrepancies **and** the deliverable ships no fix.
   With no fix there is no class to close, so there is nothing high effort can contribute.
4. **One high pass per shipped stage.** Wanting a second is a signal the first was scoped wrong, not
   that more effort is required.

### What the quick-check seat cannot do, at any effort
It verifies claims that were **made**. It cannot audit what was **omitted**, and it cannot reason
about what **would happen**. Both categories were the majority of serious findings in the source
session — and both are what the advisors are for. The quick-check seat and Council are not substitutes.

---

## 5. The stopping rule — three rounds is a ceiling, not a floor

**If two consecutive rounds trace to the same root cause, stop reviewing and take the robust option
the reviewers already named.**

In the source session, three rounds produced three RESTRUCTURE/REVISE verdicts and the residual never
moved — it was the same root fact each time, wearing new vocabulary. The conclusion finally adopted
was available at round one; two further rounds confirmed it at real cost in time and scope.

This is the operational form of two standing lessons: *Council ratchets guards and never releases
them* ("is this safe?" has no failing state toward too-quiet), and *when residuals recur, take the
robust option*. Without a stopping rule, a four-way panel becomes a scope-inflation engine at exactly
the moment you need to ship.

Corollary: after each round, state the **root cause** of the residual in one sentence (and log it). If that
sentence is the same as last round's, the next action is a decision, not another review. Failures are counted per task, not per dispatch: two failed fix-verify cycles, even across different workers, are a decision for the owner. Two independent reviewers converging on a defect you earlier parked reopens that ruling.

---

## 6. Isolated workspace when the repo is busy

Council writes `AGENTS.md` and `.council-tmp/` into `$WORK_DIR`, and its safety net hashes the whole
tree and **fails closed (exit 2) on any change**. If another session, agent, or watcher is writing to
the repo during the advisory window, that net will false-trip — and the sync itself will have
modified the repo you were asked not to touch.

**When the target repo is busy, or the review is of a document rather than a diff:**

```bash
mkdir -p <scratch>/review-ws
cp <repo>/CLAUDE.md <scratch>/review-ws/CLAUDE.md
git -C <scratch>/review-ws init -q && git -C <scratch>/review-ws add -A && git -C <scratch>/review-ws commit -qm base
# then run preflight / sync / invoke with WORK_DIR = <scratch>/review-ws
```

The scratch workspace is needed for ALL seats, including `--codex-only`, whenever the repo is busy or must
not be touched: `council_sync.sh` and the safety-net snapshot operate on `<working_directory>` even though
Codex itself runs in an empty folder by default. Do **not** use `COUNCIL_CODEX_REPO_ACCESS=1` for plan or document reviews; reserve it
for a diff review where Codex reading adjacent code is the point.

---

## 7. OpenRouter operations

- A `403 "Key limit exceeded (total limit)"` is a **per-key spend cap**, not an account balance.
  Adding credit does nothing. Raise the limit on the key itself, at the URL in the error body.
  Check with `GET /api/v1/key` → `usage` / `limit` / `limit_remaining`.
- Long reviews exceed a 2-minute foreground tool timeout. Launch the `curl` **detached**
  (`nohup … & disown`) and poll the response file, exactly as §3a does for the advisors.
- The response file is written progressively — a `json.load` mid-write fails with "Expecting value".
  Confirm the writer has exited before parsing.
- Always report the `usage` block: `cost`, and
  `completion_tokens_details.reasoning_tokens`. A high reasoning count with empty content is the
  starvation signature in §3, not a refusal.

---

## 8. Quick reference

```
Routine change     → quick-check seat + Codex + Gemini (neon)
Hard-to-reverse    → quick-check seat + Codex + Gemini (neon)
Spec / plan, first round → quick-check seat + Codex + Gemini (neon) + spec reviewer (high)
Milestone          → quick-check seat + Codex + Gemini (carbon) + milestone judge (high) at merge
Owner asks for them → + Qwen / GLM (--openrouter qwen,glm: newest on listing, :floor host, 32k tokens)
GLM                → opt-in only (--openrouter glm), no tier
At merge of a stage that ships a fix → add the milestone judge

Judge tiering       → T1 shell (no model) · T2 cheap delegate, low effort, RAW output
                      · T3 high, main session, judgment only
                      skip T3 if T1+T2 clean AND no fix shipped
Codex native fails → OpenRouter, same id as the native pin (standard openai/gpt-6-astra; never a lesser variant)
Large diff         → tool-using seats ran 7-20x the estimate (empty-folder single-shot ~1x); run budget first; one part at a time
Repo busy          → isolated scratch workspace
Same root cause 2 rounds running → stop; decide
```
