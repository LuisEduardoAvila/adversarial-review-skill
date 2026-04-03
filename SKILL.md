---
name: adversarial-review
description: Multi-perspective document review with adversarial critique. Use when reviewing articles, claims, frameworks, or important documents that need scrutiny. Triggers on "adversarial-review", "run adversarial", or explicit review requests. Modes: review (judge only), challenge (judge + challenger), verify (judge + fact-checker), full (all three), implement (writer + review loop).
aliases: [implement-review-fix]
---

# Adversarial Review Pattern

Multi-perspective document quality assurance with configurable roles.

## Overview

```
Review → Synthesize → (optional: Fix loop)
```

**Roles:**
- **Judge** — Balanced assessment, scores, highlights strengths
- **Challenger** — Aggressive critique, finds gaps, bias risks (Devil's Advocate)
- **Fact-Checker** — Verifies claims against external sources

## Modes

| Mode | Roles | Use Case | Invocation |
|------|-------|----------|------------|
| `review` | Judge only | Quick assessment, routine docs | `"adversarial-review mode: review"` |
| `challenge` | Judge + Challenger | Important content, bias detection | `"adversarial-review mode: challenge"` |
| `verify` | Judge + Fact-Checker | Claims needing source verification | `"adversarial-review mode: verify"` |
| `full` | Judge + Challenger + Fact-Checker | High-stakes, external content | `"adversarial-review mode: full"` |
| `implement` | Writer + Judge + Challenger + Fix loop | Creating new documents | `"adversarial-review mode: implement"` |

**Default mode:** `challenge` (Judge + Challenger) — good balance of speed and scrutiny.

## Quick Commands

### Review Mode (Judge Only)
```bash
sessions_spawn(task="Judge: Review the content. Provide: (1) score 1-10, (2) top 3 strengths, (3) issues ranked P0/P1/P2, (4) one-sentence summary. Content: [TEXT or PATH]", agentId="research", runtime="subagent")
```

### Challenge Mode (Judge + Challenger) — DEFAULT
```bash
# Spawn both in parallel
sessions_spawn(task="Judge: Balanced review. Score 1-10, strengths, P0/P1/P2 issues. Content: [TEXT or PATH]", agentId="research", runtime="subagent")
sessions_spawn(task="Challenger: Aggressive critique. Find gaps, bias risks, untested assumptions. Content: [TEXT or PATH]", agentId="research", runtime="subagent")
```

### Verify Mode (Judge + Fact-Checker)
```bash
# Spawn both in parallel
sessions_spawn(task="Judge: Balanced review. Score 1-10, strengths, P0/P1/P2 issues. Content: [TEXT or PATH]", agentId="research", runtime="subagent")
sessions_spawn(task="Fact-Checker: Verify claims against external sources. For each factual claim, search for primary sources. Rate: Verified/Partially/Unverified/Contradicted. Content: [TEXT or PATH]", agentId="research", runtime="subagent")
```

### Full Mode (All Three Roles)
```bash
# Spawn all three in parallel
sessions_spawn(task="Judge: Balanced review...", agentId="research", runtime="subagent")
sessions_spawn(task="Challenger: Aggressive critique...", agentId="research", runtime="subagent")
sessions_spawn(task="Fact-Checker: Verify claims against sources...", agentId="research", runtime="subagent")
```

## Output Format

All roles return **JSON for agent consumption**. See prompt files in `references/`:
- `references/judge-prompt.md` — Judge JSON format
- `references/challenger-prompt.md` — Challenger JSON format
- `references/fact-checker-prompt.md` — Fact-Checker JSON format

## Synthesis (CRITICAL)

**Main agent MUST synthesize before delivering to user.**

1. Parse JSON from all subagent sessions
2. Create human-readable summary using `references/synthesis-template.md`
3. Send readable summary to user (NOT raw JSON)
4. Save full JSON to `notes/adversarial-review-TIMESTAMP.json` only if needed

**Telegram limit:** Summaries must be under 4000 chars. Split into multiple messages if needed.

See `references/synthesis-template.md` for the template.

## Model Selection

**Default:** All roles use GLM-5 (`glm-5:cloud`) — fewer false positives, consistent output.

**Override:** Use Kimi (`kimi-k2.5:cloud`) for Challenger when deeper exploration needed, but note: Kimi may produce false positives on fact-checks.

```bash
sessions_spawn(task="Challenger: ...", agentId="research", runtime="subagent", model="ollama/kimi-k2.5:cloud")
```

## Priority Ranking

| Priority | Meaning | Action |
|----------|---------|--------|
| **P0** | Critical | Blocks use, false claims — must fix |
| **P1** | Important | Should fix, missing context |
| **P2** | Minor | Future improvements, backlog |

## Decision Values

| Decision | Meaning |
|----------|---------|
| `PROCEED` | No P0/P1 issues, ready for use |
| `REFINE` | P0/P1 issues found, fix and re-review |
| `PIVOT` | Fundamental issues, reconsider approach |

## Groundedness & Fabrication Ratings

**Fact-Checker assigns:**

| Rating | Meaning |
|--------|---------|
| 🔒 **Grounded** | Primary source: court filing, official transcript, public record |
| 🔗 **Chain-linked** | Secondary source citing primary source with clear provenance |
| 📰 **Reported only** | News coverage without primary source link |
| ⚠️ **Ungrounded** | Claim originates from interested party or anonymous source |
| 🤖 **AI-suspect** | Fabrication markers: generic claims, synthetic quotes, hollow references |

**Key distinction:** A claim can be "✅ Verified as reported" but still be "⚠️ Ungrounded" if the only source is the subject's own statement or anonymous leak.

## Special Cases

**Source provenance:** See `references/source-provenance.md` for detecting coordinated narratives and "reputable source" blind spots.

## Document Type → Mode

| Document Type | Mode | Typical Iterations |
|---------------|------|-------------------|
| News article | `verify` or `full` | 1 |
| Framework/spec | `challenge` or `implement` | 2-3 |
| Policy document | `full` | 2-3 |
| Technical spec | `challenge` | 1-2 |
| Important email | `review` | 1 |
| Memory/notes | None | — |

## Tips

1. **Spawn in parallel** — Judge, Challenger, Fact-Checker run simultaneously
2. **Verify after fix** — Don't skip the verification step
3. **Know when to stop** — P2s are backlog, don't perfection-cycle
4. **Fact-Checker needs web** — Verify mode requires web_search tool
5. **Parse JSON output** — All roles return JSON; parse for synthesis