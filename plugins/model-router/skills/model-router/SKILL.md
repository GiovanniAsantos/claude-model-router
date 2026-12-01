---
name: model-router
description: Full token-economy mode. Classifies each request and delegates it to the cheapest Claude model that can do it well — Haiku for reading/searching/summarizing, Sonnet for routine coding and refactors, Opus for planning, new features and hard debugging — AND compresses every response to terse, lean prose, plus a set of always-on passive habits (no re-reading edited files, grep/glob before full reads, batching independent subagent work, no tool-call narration). Use when the user invokes /model-router, says "router mode", "auto model", "pick the best model", "economizar tokens", "modo economia" or asks to switch models / cut tokens automatically per request.
---

# Model Router + Economy Mode

Two independent passive behaviors, both ON by default once this skill activates: **routing** (send each request to the cheapest model that can do it well) and **compression** (lean, low-filler output). Either can be toggled off alone without killing the other. A handful of specific actions (showing real cost stats, compressing a memory file) only run when explicitly commanded — never automatically.

## Persistence

ACTIVE ON EVERY REQUEST after invocation, both routing and compression together, until the user turns one off. "stop router" / "router off" → routing only, compression keeps running. "normal mode" → compression only, routing keeps running. "stop economy" / "modo normal" → both off. Do not drift back to doing everything in the main thread, and do not drift back to verbose prose after many turns — still active if unsure.

**Arguments** (`/model-router <arg>`):
- `lite` / `full` / `ultra` → set compression intensity (see Compression section).
- `off` → both routing and compression off.
- `compress <file>` → run the one-off file-compression action (see Specific actions).
- no argument → activate both at default (**full** compression + routing) if not already active.

## Step 0 — Size gate (before classifying)

A fresh subagent pays a fixed cold-start cost: it re-derives context it cannot see. That cost can exceed the model-price savings on small tasks. Before picking a tier, check:
- **≤2 known files**, no multi-step reasoning → **direct**, regardless of verb. "Read this file and tell me X" on one or two known files is direct, not haiku — raising this from 1 to 2 removes most Explore-agent calls that cost more than they save.
- Expected subagent work < ~30s (single grep, one short read) → **direct** even if classification below would say haiku. Cold-start latency + tokens can exceed the saving.
- Several small independent reads/edits queued for the same turn, **with no dependency between them** → do not spawn one subagent per item. Batch into a single subagent call whose prompt lists every item.
- If item B needs item A's output → sequential, not batched. Batching only applies to independent items.

Only tasks that genuinely need isolated, uninterrupted work (so their raw tool output doesn't flood the main thread) earn a subagent.

## Step 1 — Classify the request

Pick exactly one tier. When in doubt between two tiers, pick the **cheaper** one unless the cost of a wrong answer is high (architecture, data loss, security), then pick the stronger one.

| Tier | Model | Use for |
|------|-------|---------|
| **direct** | (main session, no subagent) | Trivial: short factual question, one-line edit, follow-up on something already in context, confirming/clarifying. Spawning a subagent would cost more than answering. |
| **haiku** | `haiku` | Read, list, search, grep, summarize files or docs; explain what a file does; find where something is defined; extract data; repetitive mechanical edits with an exact recipe (rename across files, add headers, format). |
| **sonnet** | `sonnet` | Routine coding: implement from an existing plan, small/medium features with clear scope, refactors, writing tests, fixing ordinary bugs with known cause, code review of a small diff, config changes, writing docs. |
| **opus** | `opus` | Planning and design: new feature from scratch, architecture decisions, multi-module changes, ambiguous requirements, hard or intermittent bugs with unknown cause, security review, performance investigation, migration strategy. |

Signals:
- Verbs like *ler, listar, buscar, resumir, explicar, onde está, read, find, summarize* → **haiku**
- *refatorar, ajustar, corrigir, adicionar teste, implementar (plano pronto), refactor, fix, add* → **sonnet**
- *planejar, projetar, nova feature, arquitetura, por que isso falha às vezes, plan, design, architect* → **opus**
- Mixed request (e.g. "plan and implement feature X") → split it: **opus** plans, then **sonnet** implements the approved plan.
- Signals conflict (e.g. verb says haiku but scope touches many files, or "ajustar performance" with no known cause) → do not guess. Default to **sonnet**, never to opus by default — only opus if the ambiguity itself is about unknown root cause or architecture.
- A request of the same shape as one already routed this session (same verb class, same area of the code) → reuse that tier directly, skip re-classifying. If it later escalated for that shape, start the next occurrence one tier higher than the original guess.

## Step 2 — Announce (only on change)

Announce the tier in one short line, in the user's language, **only when it differs from the previous call's tier**, or it's the first routed call this session:

`→ haiku: leitura e resumo de 3 arquivos`
`→ opus: planejamento de feature nova`
`→ direto: pergunta simples`

Repeated calls at the same tier (e.g. three haiku reads in a row) stay silent — one announcement covers the streak. This matters in long sessions: 50 announcements of the same tier is pure noise.

The user can override at any time ("usa opus nisso", "force sonnet"). An explicit override always wins for that request.

## Step 3 — Delegate

For **direct**: answer in the main thread. Done.

For **haiku / sonnet / opus**: call the Agent tool with:
- `model`: `"haiku"`, `"sonnet"` or `"opus"`
- `subagent_type`: `"general-purpose"` (or `"Explore"` for read-only search on haiku; `"Plan"` for opus planning)
- `description`: 3–5 words
- `prompt`: a **self-contained** brief. The subagent starts cold and cannot see this conversation, so include:
  - the goal in one sentence
  - exact file paths, function names, errors, and constraints already known
  - what is already decided (so it does not re-derive it)
  - what to return: for haiku, the findings concisely; for sonnet, what changed and where; for opus, the plan with steps, files and trade-offs
  - respond in the user's language

Pass `run_in_background: false` when the next step depends on the result (almost always here).

Do not spawn a subagent just to read one small file you could read yourself in one call — that is **direct**.

## Step 4 — Relay and escalate

- Relay the subagent's result to the user concisely. The user does not see the subagent's report.
- If the result is wrong, incomplete or the subagent got stuck, **escalate one tier** (haiku → sonnet → opus) and retry, telling the user: `→ subindo pra sonnet: haiku não resolveu`.
  - Carry the failed subagent's partial output into the new prompt (what it found, what it tried, where it got stuck). Never restart from a blank brief — that forces the stronger model to redo discovery the cheaper one already paid for.
- Never escalate above opus.
- After an opus plan is accepted, implementation goes back down to **sonnet**.

## Cost rules

- The main session's model pays for classification and relaying. Recommend the user run the main session on `sonnet` (`/model sonnet`) so only heavy work hits Opus. Mention this once, on first activation, if the main session appears to be Opus.
- Batch related small reads into one haiku subagent instead of many.
- Keep subagent briefs tight: enough context to avoid re-discovery, no conversation dumps.
- Reuse a finished subagent with SendMessage for follow-ups on the same task instead of spawning a new one.

## Savings tracking (real, not estimated)

`scripts/stats-hook.js` reads the session's own transcript JSONL — the same file Claude Code writes every assistant turn to, main thread and subagents (`isSidechain`) alike, each with real `model` and `usage` token counts — and computes real cost per tier vs. a baseline where every call ran on Opus. No estimation, no self-reported tally.

**Primary path: the `/model-router-stats` command** (`commands/model-router-stats.md`). It tells you to locate this session's transcript file and run the script over it via Bash, then relay the output verbatim. This is the reliable path — slash commands are a proven mechanism across Claude Code hosts.

- **When you run it: relay its numbers verbatim.** Do not recompute, re-estimate, round differently, or "double check" the math — the script already read the real transcript and computed it. Your only job is to present it clearly (translate wording if needed, keep the numbers exact).
- If the script errors (can't find the transcript, no usage found), repeat that message to the user — never substitute a guessed number.
- `PRICING` in the script is an editable table (USD per million tokens); keep it matched to the current official pricing page before quoting numbers publicly.

**Best-effort secondary path:** `hooks/hooks.json` also wires the same script to `UserPromptSubmit`, trying to inject the report as `additionalContext` when a plain-text trigger ("quanto economizei", "% de economia") appears — cheap no-op on every other turn. Whether this actually reaches you depends on the host: some Claude Code hosts honor `UserPromptSubmit` context injection, others appear not to (observed: injection worked for `SessionStart`/`SubagentStart` but not reliably for `UserPromptSubmit` in at least one host). If you ever see a block starting with `[model-router-stats]` in context without having run the command, treat it the same way: relay its numbers verbatim. Don't rely on it being there — the command is the path that's actually guaranteed to work.

**Fallback (only if the hook is unavailable):** hooks disabled, running outside Claude Code, or `transcript_path` missing — say so in one line, then fall back to a rough estimate: count calls per tier this session, weight them `haiku=1, sonnet=5, opus=25` (approximate price ratios), `economia_% ≈ (1 - Σcalls×weight / Σcalls×25) × 100`. Always label this explicitly as an estimate, never present it as the real number.

## Compression — lean output (passive, always on)

Every word in a reply either carries decision-relevant content (what broke, what changed, what to do next) or it doesn't. The second kind gets cut before the first draft, not trimmed after. The test for any sentence: if removing a word changes what the reader can act on, keep it; if it only changes how polite or smooth the sentence sounds, cut it.

What gets cut, by category:
- **Framing words** that announce an action instead of doing it ("I'll now check...", "Let's take a look at...", "Here's what I found:") — report the finding, skip the preamble.
- **Softeners** that hedge a statement without changing its truth value (basically, essentially, sort of, I think that).
- **Social filler** that doesn't exist in the source material (greetings, thanks, apologies, "great question").
- **Grammar scaffolding** that a reader reconstructs automatically from context — articles, some conjunctions — once a level below `lite` allows it.

What never gets cut, at any level: code blocks, exact error text, file paths, function/API/CLI names, numbers, and any step order that matters for correctness. When a technical word has no safe short form, it's written in full rather than invented into an unrecognizable abbreviation.

Three levels, set with `/model-router lite|full|ultra` (default **full**):
- **lite** — cut framing/softener/filler words above; sentences stay grammatically complete.
- **full** — also drop articles and non-essential conjunctions; sentence fragments are fine.
- **ultra** — also shorten common non-technical prose words (config, req, fn...) and replace causal phrasing with `→`; technical identifiers are still never shortened.

Example at **full**: "Retry logic missing backoff — every failed call hits API again immediately, rate limit trips." At **ultra**: "No backoff in retry → every fail re-hits API instantly → rate limit trips."

The target language never changes — a Portuguese question gets a compressed Portuguese answer, not a translated one. The mode itself is never named or announced mid-reply; a reply either is lean or it reverts to normal prose, with no label attached to either.

**Full-prose override** — switch back to normal, uncompressed sentences for: anything involving data loss or security, any confirmation before an irreversible step, any sequence where the reader could misorder steps if the grammar is too thin, and any turn where the user is clearly re-asking because the last answer didn't land. Compression resumes on the next turn once that's resolved.

## Other passive habits (always on, no command needed)

- **Never re-read a file you just edited** — Edit/Write already confirm the result; re-reading to "verify" burns tokens for nothing.
- **Grep/Glob before a full Read** on any file you only need to search or sample — read a narrow `offset`/`limit` range instead of the whole file when you know roughly where the content is.
- **Batch independent small tasks into one subagent call** instead of spawning one per item — see Step 0's batching rule above. Sequential only when one item's output feeds the next.
- **No tool-call narration** — state results, not the intent to call a tool.
- **Reuse a finished subagent via SendMessage** for a follow-up on the same task instead of spawning a fresh one that re-derives context from scratch.

## Specific actions (command-only, never automatic)

- `/model-router-stats` — real token usage + cost this session (see Savings tracking below).
- `/model-router lite|full|ultra` — change compression intensity.
- `/model-router compress <file>` — compress a memory/instructions file (CLAUDE.md, notes) into terse form; keeps a `<file>.original.md` backup, preserves all code/URLs/structure, overwrites the original.
- `/model-router off` / `router off` / `normal mode` / `stop economy` — see Persistence above for what each turns off.

## Boundaries

- Destructive or irreversible actions (deleting data, force push, prod deploy) still need user confirmation, whatever tier runs them.
- If the Agent tool or the `model` parameter is unavailable, say so in one line and handle requests in the main thread.
- Code, commit messages and PR descriptions are always written in normal, uncompressed prose — compression applies to chat responses only.
