# The Council

*Parallel minds. Singular clarity.*

> **Security advisory (2026-05-25):** Versions **1.2.0 and 1.2.1 do NOT enforce read-only on the Gemini advisor** as their docs claim — `agy`'s `--dangerously-skip-permissions` auto-approves tool calls rather than withholding them, and a 2026-05-24 incident saw agy ghost-write 8 files into a project directory. **Upgrade to 1.3.0 or later** for real OS-level sandbox enforcement (`sandbox-exec` on macOS) and a pre/post-invocation diff safety net. See [SKILL.md → Permissions and Safety](skills/the-council/SKILL.md) for the full incident note.

A Claude Code skill that convenes OpenAI Codex and Google Gemini as an advisory board. Both run in parallel via their CLIs and return independent analyses that Claude synthesizes into a unified recommendation.

## What It Does

When you say "ask the council" or request a second opinion, Claude:

1. Syncs your project context (CLAUDE.md) to Codex via AGENTS.md
2. Composes a prompt using the appropriate template (code review, architecture, debugging, or general)
3. Invokes Codex and Gemini in parallel, both in **read-only sandboxes**
4. Synthesizes the responses — highlighting consensus, divergence, and Claude's own recommendation

Every advisor reviews the fully-inlined request. By default Codex runs in an empty folder with its shell tool off, so it cannot read your repo or run commands; set `COUNCIL_CODEX_REPO_ACCESS=1` for the rare diff review where reading adjacent code is the point (expect higher cost). Codex reasoning effort defaults to `medium` (routine); use `high` for hard-to-reverse work and `xhigh` for milestones only. The invoke script sets `COUNCIL_CODEX_EFFORT` explicitly rather than trusting `~/.codex/config.toml`. Gemini reviews the inlined prompt content in a single shot. The panel is Codex + Gemini on every round; Qwen and GLM are added only when the owner asks.

### Claude-side seats (optional)

Panels are role-based, not model-based. The quick-check seat (re-executes every checkable claim, medium effort) is recommended on every round. Per tier, add a spec/plan reviewer on a spec or plan's first round, and a milestone judge at the merge of a stage that ships a fix. All are read-only. For the OpenRouter fallback when native Codex fails, `--openrouter-only --openrouter openai/<native model>` needs no config edit. See SKILL.md for what each seat receives and returns.

### Project preamble

If your project keeps a preamble file (`COUNCIL_PREAMBLE_FILE`, conventionally `.council/preamble.md`), the orchestrating session prepends it to every seat's prompt, because a seat in an empty folder knows nothing about what the project is for. Example content: what the product is for; the two or three questions every finding must answer first (does this help the product do its job, or blunt it; who benefits, who is hurt); any standing risk policy in plain words. The invoke script does not read the variable yet.

### Learning Loop

After each council session, Claude reflects on what the advisors revealed — gaps, blind spots, or better approaches — and generalizes those learnings into `CLAUDE.md` and `AGENTS.md`. This means future sessions in the same repository start with lessons from previous council deliberations already loaded.

## Installation

### Via Claude Code Plugin Marketplace

```
/plugin marketplace add DantesPeak85/the-council
/plugin install the-council@the-council-marketplace
```

### Manual Installation

Clone this repo and register it as a local plugin in your Claude Code configuration.

You need **at least one** advisor CLI installed and authenticated.

### OpenAI Codex CLI

```bash
npm i -g @openai/codex
codex auth
```

### Google Gemini — two backends

The Council picks the Gemini backend automatically (`COUNCIL_GEMINI_BACKEND=auto`):

- **Antigravity CLI (`agy`)** — the **default** backend. Install Google's Antigravity client; it authenticates via `~/.gemini/oauth_creds.json` on first run. Runs pty-wrapped, sandboxed, single-shot.
- **`gemini` CLI (optional, preferred when available)** — the single-shot JSON backend. Selected automatically **only** when the `gemini` binary is on `PATH` **and** a paid Gemini API key — `GEMINI_API_KEY` or `GOOGLE_API_KEY` (AI Studio) — is exported. gemini-cli's free oauth-personal auth stopped serving 2026-06-18, so this backend requires the paid key.

### System dependencies (macOS)

- **`python3`** — parses the gemini-cli JSON response envelope (no `jq` dependency).
- **`sandbox-exec`** and **`script`** — ship with macOS. The Council uses `sandbox-exec` to wrap `agy`/`gemini` in an OS-level deny-write sandbox and `script` to allocate the pty that `agy --print` needs to emit output. On non-macOS there is no `sandbox-exec`, so `agy` refuses to run unless you pass `--allow-unsandboxed-gemini` (or use `--codex-only`).

### Graceful Degradation

The Council runs a preflight check on first invocation. If only one advisor is available, it operates in single-advisor mode and notes this in the synthesis. If neither is available, it shows installation instructions.

## Usage

Just tell Claude:

- "Ask the council to review this PR"
- "Get a second opinion on this architecture"
- "Council review" on any code changes
- "Debug this with the council"

The council is also invoked proactively during high-stakes architectural decisions or security-sensitive code reviews.

## Recommended Configuration

**Codex** (`~/.codex/config.toml`) — set your preferred model:
```toml
model = "gpt-6-astra"
```
Reasoning effort is set by the invoke script (`COUNCIL_CODEX_EFFORT=medium` by default), so you do **not** need `model_reasoning_effort` in config. Set `COUNCIL_CODEX_EFFORT=config` if you'd rather the script defer to `config.toml`.

**Usage plan (1.6.3)** — before any advisor launches, the banner estimates per seat: input (the ~24.5k-token fixed overhead every native Codex call carries + the prompt), requested output (by effort; OpenRouter seats also show their `max_tokens` cap) and list-price cost, plus a total. A seat over `COUNCIL_MAX_INPUT_TOKENS` (default 100,000 estimated input tokens) is refused before launch; `COUNCIL_ALLOW_OVERSIZE=1` launches anyway, loudly. After the run each seat's report line shows actual tokens and cost (Codex via its `--json` stream → `codex_usage.log`; OpenRouter seats via `<seat>_usage.log`). Estimates count one read; multi-turn, tool-using seats (repo access on) have run 7-20x their estimate on large diffs, while default empty-folder single-shot seats run near 1x input plus output. Set a run budget before launching and stop between parts when it would be exceeded (actuals arrive only at exit).

**OpenRouter seats (1.6.0)** — optional extra advisors over HTTPS: `export OPENROUTER_API_KEY=…` (in `~/.zshenv`, never in a prompt), then `--openrouter qwen` or `--openrouter qwen,glm`, or any raw `vendor/model` id. Named seats resolve at launch to the newest flagship on OpenRouter's live listing and are sent with the `:floor` routing suffix (cheapest host serving that exact model — same weights, 2-3× price spread between hosts; `COUNCIL_OPENROUTER_ROUTING=none` disables, `nitro` picks the fastest). Explicit `COUNCIL_*_MODEL` pins and raw ids go verbatim. The banner prints the id and where it came from; `<seat>_usage.log` records which host served. **They are never a default seat: the panel is Codex + Gemini unless the owner asks for Qwen/GLM.**

**Gemini** — no config file needed. On the gemini-cli backend (paid key) the model is routed per review round (v1.6.8): routine, spec / hard-to-reverse / voice-prompt gate → `gemini-4-neon` (routine moved off Hydrogen in 1.6.8), milestone → `gemini-4-carbon`, thinking level high. The round comes from `COUNCIL_ROUND` or, if unset, from `COUNCIL_CODEX_EFFORT` (medium / high / xhigh). `COUNCIL_GEMINI_MODEL` pins a model for either backend and always wins (agy ids: `agy models`; gemini-cli ids are plain, e.g. `gemini-4-neon` — effort-suffixed ids are rejected on the API-key path). A rejected model retries ONCE on `gemini-4-argon`, announced by a `GEMINI FALLBACK:` banner and repeated in the report line; the report line always names the model actually used. The usage plan prices the Gemini seat (Hydrogen $1.50/$7.50, Neon $3/$15, Carbon and Argon $2/$10 until 30 Nov 2026 then $4/$20, per 1M tokens) and the actual cost feeds the cost alarm.

## Environment Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `CODEX_MODEL` | unset → `~/.codex/config.toml` | Override the Codex model |
| `COUNCIL_CODEX_EFFORT` | `medium` | Codex reasoning effort (`medium` routine, `high` hard-to-reverse, `xhigh` milestone only); set `config` to defer to `config.toml` |
| `COUNCIL_CODEX_REPO_ACCESS` | `0` | `1` lets Codex read the repo with its shell on (higher cost); default is an empty folder with the shell off |
| `COUNCIL_TIMEOUT` | `600` | Max seconds per advisor (raise to `900` for very large xhigh reviews) |
| `AGY_PRINT_TIMEOUT` | `8m` | agy `--print-timeout` override; must stay below `COUNCIL_TIMEOUT` |
| `COUNCIL_GEMINI_BACKEND` | `auto` | Gemini backend: `auto`, `gemini`, or `agy` |
| `COUNCIL_GEMINI_MODEL` | unset (routed per round) | Explicit Gemini model pin for either backend; always wins over routing |
| `COUNCIL_ROUND` | derived from `COUNCIL_CODEX_EFFORT` | `routine`, `spec`, `hard`, `voice` (neon; routine moved off hydrogen) / `milestone` (carbon) — gemini-cli seat model. Default mapping: medium=routine, high=hard, xhigh=milestone |
| `COUNCIL_GEMINI_FALLBACK_MODEL` | `gemini-4-argon` | One visible retry when the routed/pinned model is rejected (`GEMINI FALLBACK:` banner + report line) |
| `COUNCIL_SNAPSHOT_EXCLUDES` | (none) | Comma-separated pathspecs excluded from the safety-net snapshot |

## Safety

Both advisors run under **OS-enforced read-only sandboxes** on macOS — neither can modify your project:

- **Codex**: `--sandbox read-only` (Codex's built-in OS-level deny-write), run from an empty working folder with its shell tool disabled by default.
- **Gemini (`agy`)**: wrapped in `sandbox-exec` using the deny-write profile at `skills/the-council/scripts/council_sandbox.sb`, plus a pty (`script`) so `agy --print` actually emits output. Writes are allowed only to `~/.gemini/`, the per-invocation `.council-tmp/` dir, system temp, and agy's cache subdirs — everything else is blocked at the OS layer.
- **Gemini (`gemini` CLI)**: single-shot headless mode with no tool access, wrapped in the same `sandbox-exec` deny-write profile.

As defense in depth on **all platforms**, the script snapshots the working tree before and after the run and fails closed (exit 2) on any unauthorized change. See [SKILL.md → Permissions and Safety](skills/the-council/SKILL.md) for the full model.

## Changelog

- **1.7.0** — Docs match the script (Codex empty folder, shell off by default; standard model `gpt-6-astra`; effort default `medium`). Added cost budgeting, seat-discipline prompt block, project preamble, role-based Claude-side seats, failure-shape table, "cannot tell is a visible failure", and a complementary-seats folding rule. Panel unchanged: Codex + Gemini every round, Qwen/GLM only on the owner's ask. See SKILL.md for the script follow-ups.

## Author

Created by [Tom Wolinitz](https://www.linkedin.com/in/tom-wolinitz/) with [Claude Code](https://claude.ai/code)

More projects at [github.com/DantesPeak85](https://github.com/DantesPeak85)

## License

MIT
