# Adversarial Review Skill

Multi-perspective document review with adversarial critique. Spawn Judge, Challenger, and Fact-Checker agents to surface hidden weaknesses in documents before they matter.

## What It Does

Inspired by *My Cousin Vinny*'s cross-examination approach, this skill runs multiple AI agents in parallel — each with a different perspective:

- **Judge** — Balanced assessment, scores 1-10, highlights strengths
- **Challenger** — Aggressive critique, finds gaps, bias risks, untested assumptions
- **Fact-Checker** — Verifies claims against sources, assesses groundedness

## Quick Start

```bash
# Challenge mode (default) — Judge + Challenger
adversarial-review mode: challenge

# Verify mode — Judge + Fact-Checker
adversarial-review mode: verify

# Full mode — All three roles
adversarial-review mode: full
```

## Modes

| Mode | Roles | Use Case |
|------|-------|----------|
| `review` | Judge only | Quick assessment, routine docs |
| `challenge` | Judge + Challenger | Important content, bias detection |
| `verify` | Judge + Fact-Checker | Claims needing source verification |
| `full` | All three roles | High-stakes, external content |
| `implement` | Writer + Review loop | Creating new documents |

## Output

All roles return JSON for agent consumption:

- **P0 issues** — Critical, must fix (blocks use, false claims)
- **P1 issues** — Important, should fix (missing context)
- **P2 issues** — Minor, backlog (future improvements)

Fact-Checker adds **groundedness ratings**:

| Rating | Meaning |
|--------|---------|
| 🔒 Grounded | Primary source (court filing, official record) |
| 🔗 Chain-linked | Secondary source with clear provenance |
| 📰 Reported only | News coverage without primary source |
| ⚠️ Ungrounded | Interested party or anonymous source |

A claim can be "verified as reported" but still be "ungrounded" — the source itself may be weak.

## Usage

Use the prompts in `references/` with any LLM that can:
- Parse JSON output
- Search the web (for Fact-Checker)

### For OpenClaw Users

Copy the `adversarial-review/` folder to your skills directory:

```bash
cp -r adversarial-review ~/.openclaw/skills/
```

### For Claude, GPT, or Other Models

1. Copy the relevant prompt from `references/`
2. Paste into your model of choice
3. Provide content to review
4. Parse the JSON response

## Files

```
adversarial-review/
├── SKILL.md                    # Main skill definition
└── references/
    ├── judge-prompt.md        # Judge JSON format
    ├── challenger-prompt.md   # Challenger JSON format
    ├── fact-checker-prompt.md # Fact-Checker + groundedness
    ├── synthesis-template.md  # Human-readable output template
    └── source-provenance.md   # Detecting coordinated narratives
```

## Model Selection

**Default:** Any capable LLM (GPT-4, Claude, GLM-5, etc.) — use consistent model for all roles.

**Tip:** Use a larger model for Challenger when deeper exploration needed.

## Origin

This pattern came from a simple observation: Vinny didn't argue — he found the gaps. "How do you know the tire marks were from that car?" The prosecution had assumptions, not tested claims.

Same pattern works for documents. Structured adversarial review surfaces what single-pass reading misses.

See: [From Vinny's Courtroom to Editor's Desk](https://blog.potatolab.work/blog/from-vinnys-courtroom-to-editors-desk/) for the full story.

## License

MIT — use freely, adapt as needed.