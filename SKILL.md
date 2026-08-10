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

**Give each critic a different adversarial lens — never the same prompt twice.** Two identical skeptics
inherit the same mental model of the artifact, so their objections correlate and you mistake that
correlation for corroboration. Different lenses have *different definitions of "wrong"*, which is the same
reason two vendors are used at all.

| Lens | Assigned to | Attacks |
|---|---|---|
| **Failure-Mode Hunter** | codex | How this breaks in production. Must give a concrete trigger → consequence chain, not a category of risk |
| **Premise Auditor** | agy | The *unstated assumptions* the plan rests on, and what happens when each is false. Attacks the reasoning, not the outcome |
| **Alternative Advocate** (hard gate only) | either | Opportunity cost — a simpler/cheaper approach that makes this plan unnecessary |

Each lens must also **steelman**: state what would have to be true for the plan to be correct. A critic
that only attacks is easy to dismiss; one that names its own defeat condition is not.

### The adversarial sweep — every agent runs all three personas

**On top of its lens, each agent runs the same three hostile personas** (Saboteur / New Hire / Security
Auditor, per CLAUDE.md → Adversarial Review) and reports findings under each, closing with a verdict. The
lens sets *where the critic looks first*; the personas are the floor it may not skip. Defined once as
`$ADV` below and appended to every critic prompt — so any critic added later inherits it without a second
edit.

Three rules keep this from fighting the rest of the skill. They are load-bearing; do not drop them when
editing the prompts:

1. **Shared personas manufacture false consensus — de-correlate before counting.** Both agents receive the
   same checklist, so Security Auditor will surface the same auth gap in both and Step 4 would promote it
   to "consensus". **An overlap traceable to the same persona in both agents counts as ONE finding, not
   two.** Only convergence from *different* personas, or from the lens rather than the checklist, is
   independent corroboration.
2. **`no LGTM` must not defeat the evidence gate.** The persona rule says a critic finding nothing did not
   look hard enough. That *generates* findings on demand — exactly what Step 3's evidence gate rejects. So
   a finding produced only to satisfy `no LGTM`, with no concrete trigger and no named assumption, is
   recorded `UNSUPPORTED` and **cannot drive a BLOCK**.
3. **Verdicts are inputs, not the decision.** Step 5 still escalates on the reconciled HIGH PRIORITY
   count. A critic's `BLOCK` raises its findings for scrutiny; it does not by itself halt the run.

**Neither critic needs a permission-skipping flag** — both run under their safe defaults. All flags
verified against vendor docs + live runs 2026-07-28.

```bash
A='<artifact>'

# Shared adversarial sweep — appended to EVERY critic prompt. Single-quoted and free of
# backticks/$/apostrophes: P1 and P2 are double-quoted, where a backtick would execute.
ADV='Then run your lens through all THREE hostile personas below, reporting findings under each
persona by name. A finding flagged by two or more personas escalates one severity level.
  SABOTEUR: what breaks this in production - unvalidated input, inconsistent state, swallowed
    errors, resource leaks, concurrency.
  NEW HIRE: can this be maintained in six months - opaque names, magic numbers, one unit doing
    three jobs, implicit knowledge, missing tests (new code without tests IS a finding).
  SECURITY AUDITOR: where is the vulnerability - injection, authn/authz gaps, data exposure,
    insecure defaults, secrets, dependency CVEs.
Rules: no LGTM - if a persona finds nothing, name the most fragile assumption it can see
instead, and label that one UNSUPPORTED so it is not counted as a defect. No hedging: state
each failure concretely, never "might possibly". Read whole units, not just the changed lines.
Report every section above IN FULL - the verdict never replaces the report. Then append your verdict
as the very last line, naming exactly ONE label: BLOCK if any finding is critical, otherwise CONCERNS
if two or more warnings, otherwise CLEAN. Print only the label you chose and nothing else on that
line; do not reprint the alternatives. A correctly formatted final line looks like:
VERDICT: CONCERNS'

P1="You are the FAILURE-MODE HUNTER. Attack this plan by finding how it breaks in production.
For each objection give a concrete chain: trigger -> what fails -> consequence. Reject vague
categories of risk; if you cannot name a trigger, do not raise it. Rank by severity.
Then steelman: state what would have to be true for this plan to be correct. Be direct.

$ADV

$A"

P2="You are the PREMISE AUDITOR. Do not attack the conclusion — attack the REASONING.
List the unstated assumptions this plan depends on, and for each say what happens when it is
false. Flag anything asserted without evidence, and any place the plan's stated goal does not
follow from its mechanism. Rank by how load-bearing the assumption is.
Then steelman: state what would have to be true for this plan to be correct. Be direct.

$ADV

$A"

# Critic A — codex, Failure-Mode Hunter. Default sandbox is already read-only; passed explicitly
# against config drift.
C=$(mktemp -t tri-codex.XXXXXX)
timeout 420 codex exec --skip-git-repo-check --sandbox read-only -o "$C" "$P1" </dev/null >/dev/null 2>&1
cat "$C"

# Critic B — agy (Antigravity), Premise Auditor. stream-json is REQUIRED — see the silent-empty trap.
timeout 420 agy --output-format stream-json --print-timeout 6m -p "$P2" </dev/null 2>/dev/null \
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
## [codex — Failure-Mode Hunter | agy — Premise Auditor] Feedback

### Ranked Objections (highest severity first)
1. <objection> — Severity: [HIGH | MEDIUM | LOW] — Source: [lens | SABOTEUR | NEW HIRE | SECURITY AUDITOR]
   Failure scenario: <trigger → what fails → consequence>   (Hunter)
   Assumption: <the unstated premise> → if false: <consequence>   (Auditor)
2. ...

### Adversarial sweep (one line per persona — "nothing found" is not an allowed answer)
- SABOTEUR: <finding, or most fragile assumption marked UNSUPPORTED>
- NEW HIRE: <finding, or most fragile assumption marked UNSUPPORTED>
- SECURITY AUDITOR: <finding, or most fragile assumption marked UNSUPPORTED>

### Suggested Mitigations / Alternatives
- <mitigation or alternative for each objection above>

### Steelman (the critic's own defeat condition)
- <what would have to be true for the plan to be correct>

### Points of Explicit Approval
- <what the critic endorsed or found sound>

VERDICT: [BLOCK | CONCERNS | CLEAN]
```

Fill out one such block for codex and one for agy before proceeding. **The `Source:` field is not
decoration** — Step 4 needs it to tell independent corroboration from the same persona firing twice. An
objection with no recorded source defaults to `UNSUPPORTED`.

**The evidence gate — no free pass, no manufactured findings.** An objection with **no concrete failure
scenario or named assumption** does not get to change the plan. Record it as `UNSUPPORTED` and move on.
This is deliberate: a fluent critic will always produce *something*, and acting on unfalsifiable objections
is how a review gate turns into busywork. Equally, a critic returning "no objections" has not looked hard
enough — push it once, then record the miss.

### Step 4 — Reconcile via advisor()

Read both structured summaries from Step 3 and produce a reconciled output:

1. Identify every objection that appears in **both** critics' feedback → mark **HIGH PRIORITY**.
   **Exception — the echo rule:** a persona shared by both agents contributes **one** finding, not
   consensus. Critics attribute a single objection to *several* sources (`Flagged by: SABOTEUR, SECURITY
   AUDITOR` is real codex output), so do not test for identical `Source:` lists — **collapse each shared
   persona's contribution, then ask what is left.** The objection survives as consensus only if at least
   one agent also reached it from a source the other did not share (its lens, or a persona the other did
   not flag). If collapsing the shared personas leaves nothing, score it as a single-critic objection.
2. Identify objections raised by only one critic → note as **LOW CONFIDENCE**.
3. Resolve contradictions where possible with a brief rationale; if not resolvable, label **UNRESOLVED**, note the contradiction explicitly, and surface it to the user for a judgment call before proceeding.
4. Fold in the persona verdicts: a `BLOCK` from either critic means re-examine that critic's criticals
   before ranking — but a `BLOCK` resting only on `UNSUPPORTED` findings is discarded with that noted.
5. Produce a ranked action list ordered by priority.

Do not discard minority views — note them as LOW CONFIDENCE items.

**Staleness check (added 2026-08-10):** when a critic calls a claim WRONG but the claim rests on a
passage you (or a worker) grep-verified from a *current* primary source — especially vendor docs
describing features newer than the critic's training cutoff — the fetched source wins. Score the
objection as critic training-data staleness, note the conflict, and do not let it drive a BLOCK.
(Observed live: codex flagged two grep-verified Claude Code doc passages as "likely invented"; both
were verbatim in the current docs.)

### Step 5 — Apply or escalate

| Reconciled result | Action |
|---|---|
| No HIGH PRIORITY objections | Proceed with original plan; attach reconciled notes |
| 1–2 HIGH PRIORITY objections | Revise plan to address them, then proceed |
| 3+ HIGH PRIORITY objections or UNRESOLVED conflicts | Halt, present full reconciled report to user, await explicit approval |

**Precedence:** the reconciled HIGH PRIORITY count governs this table. Persona verdicts
(`BLOCK`/`CONCERNS`/`CLEAN`) are *inputs* to that count, never a parallel escalation path — otherwise the
two systems disagree (a critic can return `CLEAN` while the other's findings reconcile to two HIGH
PRIORITY, or `BLOCK` on a single unsupported hunch). Always report both, and act on the count.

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
## codex — Failure-Mode Hunter Feedback

### Ranked Objections
1. Token revocation becomes impossible without a blocklist, reintroducing a store — Severity: HIGH — Source: lens
2. Token expiry strategy is undefined — Severity: HIGH — Source: lens

### Adversarial sweep
- SABOTEUR: admin disables an account -> the already-issued token keeps working -> compromised account stays live
- NEW HIRE: claim shape is undocumented, so every consumer re-derives it — UNSUPPORTED (no trigger named)
- SECURITY AUDITOR: a stolen token stays valid until expiry with no forced-logout path

### Suggested Mitigations / Alternatives
- Define a short-lived token TTL and design a revocation blocklist if forced logout is required
- Specify expiry policy before removing Redis

### Steelman
- Correct if no flow ever needs to invalidate a session before its TTL elapses

### Points of Explicit Approval
- Cost reduction goal is valid

VERDICT: BLOCK
```

**agy feedback (Step 3 template filled):**
```
## agy — Premise Auditor Feedback

### Ranked Objections
1. Assumes no product requirement for forced logout — if false, the whole migration reverses — Severity: HIGH — Source: lens
2. Refresh token rotation strategy is missing — Severity: MEDIUM — Source: NEW HIRE

### Adversarial sweep
- SABOTEUR: clock skew between services -> tokens expire early or late -> intermittent 401s no one can reproduce
- NEW HIRE: refresh rotation is unspecified, so each service invents its own
- SECURITY AUDITOR: a stolen token stays valid until expiry with no forced-logout path

### Suggested Mitigations / Alternatives
- Confirm the forced-logout requirement with product before removing Redis
- Add a refresh token rotation policy; pin a clock-skew tolerance

### Steelman
- Correct if forced logout is genuinely out of scope and TTLs are short enough to bound stolen-token risk

### Points of Explicit Approval
- Cost reduction goal is valid

VERDICT: CONCERNS
```

**advisor() reconciled output:**
> **HIGH PRIORITY (independent corroboration):** pre-expiry invalidation is unresolved — codex reached it
> through the failure-mode lens, agy through the premise lens. Two different lenses, so this is real
> consensus. **Echo rule applied:** "stolen token valid until expiry" appears in both agents but from the
> *same* SECURITY AUDITOR prompt → scored as **one** finding, folded into the above rather than counted as a
> second consensus item. **LOW CONFIDENCE:** refresh rotation (agy, NEW HIRE) and clock skew (agy, SABOTEUR).
> **Dropped:** codex NEW HIRE claim-shape note — UNSUPPORTED, no trigger.
> Action list: (1) confirm the forced-logout requirement, (2) define expiry policy, (3) design revocation if
> (1) is yes, (4) re-evaluate Redis removal after (1)–(3).

**Result:** 1 HIGH PRIORITY objection → revise plan, then proceed. Note codex returned `BLOCK` while the
reconciled count says revise-and-proceed: **the count governs** (Step 5 precedence), and the `BLOCK` is
reported alongside rather than treated as a halt.
