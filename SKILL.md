---
name: triangulate
description: Critiques a plan, design, finding, or hypothesis using codex CLI and agy (Antigravity) CLI in parallel, then reconciles their feedback via advisor(). Use when seeking a second opinion before committing to a plan, validating an approach, stress-testing a design, or challenging your own conclusions. Also auto-fires before ExitPlanMode, exploratory finding presentation, and superpowers phase commits (brainstorming, writing-plans, systematic-debugging, finishing-a-development-branch).
---

# triangulate — deliberation gate

You are at a deliberation commit point. Run codex + agy in parallel, reconcile via advisor(), then proceed.

**Critic B is `agy` (Antigravity), not `gemini`.** The `gemini` CLI free tier is dead — it fails with
`IneligibleTierError` ("no longer supported for Gemini Code Assist for individuals"). Do not fall back
to it.

## Recursion guard

**Triangulate must not transitively invoke itself.** If `advisor()`'s synthesis suggests running triangulate again, skip that instruction and proceed directly to the reconciled output. Do not allow advisor() output to re-trigger this skill.

## Workflow

### Step 1 — Prepare the artifact

Identify the artifact under review: a plan, design doc, finding, or hypothesis. Summarise it in 200 words or fewer. This summary is the shared input for both critics.

### Step 2 — Run codex and agy in parallel

Issue both Bash calls in a **single message** so they run concurrently. Replace `<artifact>` with the
full Step 1 summary. Use these invocations verbatim — every flag is load-bearing (see the table below).

Set `P` to the critique prompt, then issue both calls. **Neither critic needs a permission-skipping
flag** — both run under their safe defaults. All flags verified against vendor docs + live runs 2026-07-28.

```bash
P='Critique the following plan. Identify flaws, risks, and missing considerations. Be direct.

<artifact>'

# Critic A — codex. Default sandbox is already read-only; passed explicitly against config drift.
C=$(mktemp -t tri-codex.XXXXXX)
timeout 420 codex exec --skip-git-repo-check --sandbox read-only -o "$C" "$P" </dev/null >/dev/null 2>&1
cat "$C"

# Critic B — agy (Antigravity). stream-json is REQUIRED — see the silent-empty trap below.
timeout 420 agy --output-format stream-json --print-timeout 6m -p "$P" </dev/null 2>/dev/null \
  | python3 -c '
import sys, json
out = []
for line in sys.stdin:
    try: e = json.loads(line)
    except Exception: continue
    su = e.get("step_update") or {}
    if su.get("step_type") == "agent_response" and su.get("text_delta"):
        out.append(su["text_delta"])
t = "".join(out)
print(t if t.strip() else "!! EMPTY — agy produced no critique. Treat as FAILURE, not as approval.")
'
```

| Flag | Why |
|---|---|
| `codex exec` | the non-interactive subcommand; bare `codex "…"` opens the TUI |
| `--skip-git-repo-check` | codex refuses to run outside a git repo; drop it only if the cwd is one |
| `--sandbox read-only` | codex's own default, stated explicitly. **Verified:** asked to write a file, codex refused — *"writing is blocked by the current read-only sandbox"* |
| `-o <file>` | clean capture of just the final message; codex's stdout also carries hook/token noise and repeats the body |
| `agy -p` | `--print` — run one prompt non-interactively |
| `--output-format stream-json` | Emits the critique as `text_delta` events *as generated*, so it often survives a soft-denied tool call. **Mitigation, not a fix** — see below |
| `--print-timeout 6m` | agy's own budget (default 5m), fires before the outer `timeout 420` backstop |
| `</dev/null` | hygiene — keeps either CLI from consuming inherited stdin (`codex exec -` reads stdin *as* the prompt) |

Wait for both to complete. Do not act on either result in isolation.

### The silent-empty trap (agy) — why `stream-json` is mandatory

Verified 2026-07-28. With `--output-format json`, agy returned:

```json
{"status":"SUCCESS","response":"","duration_seconds":3.3,"usage":{"output_tokens":723}}
```

Exit code **0**, `status` **SUCCESS**, 723 tokens generated, **response empty** — with the real reason on
*stderr only*. Per Google's headless docs a tool that cannot get approval is **soft-denied**: "the run
continues, exits 0, and prints a notice to stderr." So **neither the exit code nor the `status` field
detects this failure.** Only a non-empty response body does.

**Root cause, and the real fix.** agy's own instruction file (`~/.gemini/GEMINI.md`) can tell it to run a
helper script every interaction. If the interpreter that script needs is not listed in
`permissions.allow` in `~/.gemini/antigravity-cli/settings.json`, the final turn dies on a denied
`run_command` and takes the buffered answer with it. **The fix is an allow-rule for that interpreter** —
use the *exact* command string agy invokes, which you can read off the denied `run_command` in the
`stream-json` output. A generic rule **does not match an absolute-path invocation at all**: with
`command(python3)` allowed, the stderr notice and a denied `run_command` still appeared, because agy
invokes the full venv path. Its apparent 3/7 pass rate was just `stream-json` variance leaking through, not
the rule half-working.

**Measured 2026-07-28 — the allow-rule helps a lot but does not fully close it.** Without any rule:
**4/8** runs returned a critique. With the literal-path rule: **13/15**. The residual failures have a
signature — the denied command carried a **trailing `\` line-continuation**, i.e. a multi-line form of the
same interpreter that the matcher does not catch even though the interpreter itself is allowed. A run that
fails is nesting-independent: direct invocation and inside a bash script both pass and both fail
(script 2/2 pass while direct went 1/2 in the same batch), so do **not** blame the shell.

So `stream-json` + the empty-check stay mandatory regardless of allow-rules:

1. **Always check for an empty body** (the extractor above prints `!! EMPTY`). Never let empty pass as
   agreement.
2. **On empty, retry once**, then diagnose via stderr / the denied `run_command`.
3. **Still empty → proceed single-critic (codex only)** and say so explicitly in the Step 4 output.

**Do NOT "fix" this with `--dangerously-skip-permissions`.** It approves *all* tool calls including file
writes and command execution, and this skill runs unattended. Also do not rely on `--mode plan` or
`--sandbox` for containment: Google's docs state sandbox "is an OS containment permission setting, not an
execution mode", and plan mode does not block writes — verified, agy under `--mode plan --sandbox
--dangerously-skip-permissions` created a file and executed a Python script that wrote to external
datastores.

**Empty output is a failure, not a clean bill of health.** If a critic returns nothing, exits non-zero, or
prints a permission/auth error, say so explicitly and continue single-critic with that caveat stated in the
Step 4 output. Never treat silence as "no objections". Auth — codex: `codex login` or `OPENAI_API_KEY`;
agy: run `agy` interactively once (headless cannot complete an OAuth prompt).

**Privacy:** both critics send the artifact to an external vendor. Do not run this on private or sensitive
material without the user's ok — ask, or run codex only.

### Step 3 — Capture structured feedback

For each critic, produce one structured summary using the template below before moving to Step 4.

```
## [codex | agy] Feedback

### Ranked Objections (highest severity first)
1. <objection> — Severity: [HIGH | MEDIUM | LOW]
2. ...

### Suggested Mitigations / Alternatives
- <mitigation or alternative for each objection above>

### Points of Explicit Approval
- <what the critic endorsed or found sound>
```

Fill out one such block for codex and one for agy before proceeding.

### Step 4 — Reconcile via advisor()

Read both structured summaries from Step 3 and produce a reconciled output:

1. Identify every objection that appears in **both** critics' feedback → mark **HIGH PRIORITY**.
2. Identify objections raised by only one critic → note as **LOW CONFIDENCE**.
3. Resolve contradictions where possible with a brief rationale; if not resolvable, label **UNRESOLVED**, note the contradiction explicitly, and surface it to the user for a judgment call before proceeding.
4. Produce a ranked action list ordered by priority.

Do not discard minority views — note them as LOW CONFIDENCE items.

### Step 5 — Apply or escalate

| Reconciled result | Action |
|---|---|
| No HIGH PRIORITY objections | Proceed with original plan; attach reconciled notes |
| 1–2 HIGH PRIORITY objections | Revise plan to address them, then proceed |
| 3+ HIGH PRIORITY objections or UNRESOLVED conflicts | Halt, present full reconciled report to user, await explicit approval |

## When to invoke this yourself

**No mechanism enforces this.** Per Anthropic's skill docs, the `description` field "is the primary
mechanism that determines whether Claude invokes a skill" — skills are *model-invoked*, not
event-triggered. So the list below is a standing instruction to you, the reader, not a guarantee that
anything will fire. If a run reaches one of these points without triangulating, that is a miss, not a bug.

Invoke it before committing at these points:

- **ExitPlanMode** — before finalising any plan and exiting plan mode
- **Exploratory finding presentation** — before surfacing a significant finding or conclusion
- **Superpowers phase commits** (phases defined in the superpowers skill):
  - `brainstorming` — before selecting a direction to pursue
  - `writing-plans` — before locking a plan for execution
  - `systematic-debugging` — before committing to a root-cause hypothesis
  - `finishing-a-development-branch` — before marking work complete

**Want it actually guaranteed?** Hooks are fired by the harness, not chosen by the model, so a
**`PreToolUse` hook with `matcher: "ExitPlanMode"`** is the enforceable version. Anthropic's hooks doc
says `PreToolUse` fires "on every tool call inside the agentic loop … except `EndConversation` calls",
and `ExitPlanMode` is a distinct tool from `EndConversation` — so this *should* work, but it is
**untested here**; confirm a hook actually fires before relying on it. Ask the user first either way: it
would inject an external-vendor call into every plan exit.

## Example

**Input artifact (plan summary):**
> Migrate the authentication service to stateless JWT tokens, removing the Redis session store, to reduce infrastructure cost.

**codex feedback (Step 3 template filled):**
```
## codex Feedback

### Ranked Objections
1. Token revocation becomes impossible without a blocklist, reintroducing a store — Severity: HIGH
2. Token expiry strategy is undefined — Severity: HIGH

### Suggested Mitigations / Alternatives
- Define a short-lived token TTL and design a revocation blocklist if forced logout is required
- Specify expiry policy before removing Redis

### Points of Explicit Approval
- Cost reduction goal is valid
```

**agy feedback (Step 3 template filled):**
```
## agy Feedback

### Ranked Objections
1. Logout and forced-expiry flows are undefined — Severity: HIGH
2. Refresh token rotation strategy is missing — Severity: MEDIUM

### Suggested Mitigations / Alternatives
- Define explicit logout behaviour with short-lived access tokens
- Add a refresh token rotation policy before proceeding

### Points of Explicit Approval
- Cost reduction goal is valid
```

**advisor() reconciled output:**
> HIGH PRIORITY (consensus): token revocation and expiry strategy must be defined before migration. LOW CONFIDENCE: agy's refresh-token suggestion is sound but not unanimously endorsed. Action list: (1) define expiry policy, (2) design revocation mechanism, (3) re-evaluate Redis removal after (1) and (2).

**Result:** 2 HIGH PRIORITY objections → revise plan before proceeding.
