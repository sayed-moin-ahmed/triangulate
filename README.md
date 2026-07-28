# triangulate

A Claude Code skill that stress-tests a plan, design, finding, or hypothesis by running **two
independent non-Claude critics in parallel** — OpenAI's `codex` and Google's `agy` (Antigravity) — then
reconciling their objections before you commit to anything.

Different vendors' models fail differently, so a non-Claude critic can catch a Claude-specific blind spot.
Objections raised by **both** critics are high-priority; objections raised by **one** are low-confidence
but never discarded.

```
artifact → ┬─ codex ─┐
           └─ agy  ──┴→ reconcile via advisor() → ranked action list → proceed / revise / halt
```

## Install

```bash
git clone https://github.com/sayed-moin-ahmed/triangulate.git ~/.claude/skills/triangulate
cp ~/.claude/skills/triangulate/commands/triangulate.md ~/.claude/commands/
```

The skill is then model-invoked from its `description`; `/triangulate [file | text]` is the manual override.

## Requirements

| CLI | Install | Auth |
|---|---|---|
| `codex` | `npm i -g @openai/codex` | `codex login`, or `OPENAI_API_KEY` |
| `agy` | [antigravity.google](https://antigravity.google) | run `agy` interactively once — headless cannot complete an OAuth prompt |

The skill degrades gracefully: if one critic is missing, unauthenticated, or returns nothing, it proceeds
single-critic and says so. It never treats a silent critic as agreement.

## What this skill encodes that isn't obvious

Every item below was verified against vendor docs **and** live runs (2026-07-28), because each one had
already caused a wrong invocation:

- **Neither critic needs a permission-skipping flag.** `codex exec` defaults to a **read-only** sandbox —
  asked to write a file it refuses outright. `agy` defaults to `request-review`. Reaching for
  `--dangerously-skip-permissions` grants an unattended agent file-write and command-execution rights and
  buys nothing.
- **`agy --mode plan` and `--sandbox` are not containment.** Google's docs state sandbox "is an OS
  containment permission setting, not an execution mode", and no execution mode is read-only. Confirmed
  empirically: under `--mode plan --sandbox` agy still created a file and executed a script.
- **`agy` can fail silently, and neither the exit code nor the status field detects it.** A tool it cannot
  get approval for is *soft-denied*: the run continues and exits **0**, with the reason on stderr only. In
  `--output-format json` that surfaces as `{"status":"SUCCESS","response":""}` — success, zero exit,
  tokens burned, empty body. The only reliable signal is an **empty response body**. The skill therefore
  uses `--output-format stream-json`, extracts `text_delta` events, and treats empty as a failure.
- **Skills are model-invoked, not event-triggered.** Per Anthropic's guidance the `description` field is
  the primary mechanism that decides invocation, so this skill lists *when you should invoke it* rather
  than pretending a harness fires it. The enforceable version is a `PreToolUse` hook.
- **`gemini` CLI is not a usable third critic.** Its free tier now fails with `IneligibleTierError`
  ("no longer supported for Gemini Code Assist for individuals") and Google's own message directs users to
  Antigravity. `agy` replaces it.

`SKILL.md` carries the exact invocations and the reasoning; read it before changing a flag.

## Sources

- [OpenAI — Codex non-interactive mode](https://learn.chatgpt.com/docs/non-interactive-mode)
- [Google — Antigravity CLI headless mode](https://antigravity.google/docs/cli/headless)
- [Google — Antigravity CLI execution modes](https://antigravity.google/docs/cli/modes)
- [Anthropic — Agent Skills](https://code.claude.com/docs/en/skills) · [skill-creator](https://github.com/anthropics/skills/blob/main/skills/skill-creator/SKILL.md) · [hooks](https://code.claude.com/docs/en/hooks)
