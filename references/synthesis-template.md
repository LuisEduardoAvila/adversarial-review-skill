# Synthesis Template

After all reviews complete, synthesize into a human-readable format.

## Required Synthesis

**CRITICAL:** Main agent MUST synthesize before delivering to user. Never send raw JSON.

1. Parse JSON from all subagent sessions
2. Create human-readable summary (NOT raw JSON)
3. Send the readable summary to the user
4. Save full JSON to `notes/adversarial-review-TIMESTAMP.json` only if needed

**Telegram limit:** Summaries should be under 4000 chars. Split into multiple messages if needed.

## Template

```markdown
## Adversarial Review: [Document Title]

### Overall Score: X/10 (range: Y-Z)

### P0 Issues (Must Fix)
1. [Issue] — [Location] — [Recommendation]

### P1 Issues (Should Fix)
1. [Issue] — [Location] — [Recommendation]

### Key Findings
- **Judge:** [Strengths and concerns]
- **Challenger:** [Gaps and risks]
- **Fact-Checker:** [Verified vs unverified claims]

### Verified Claims ✅
- [Claim] — [Source]

### Unverified/Problematic Claims ⚠️
- [Claim] — [Issue]

### Decision: PROCEED | REFINE | PIVOT
```

## Synthesis Steps

1. **Areas of agreement** — Issues all roles identified
2. **Unique findings** — What each role caught others missed
3. **Verified vs unverified** — (if Fact-Checker included)
4. **Groundedness assessment** — (if Fact-Checker included)
   - Which claims are anchored to primary evidence?
   - Which are "verified as reported" but ungrounded?
5. **Fabrication detection** — (if Fact-Checker included)
   - AI-suspect claims flagged
   - Consistency gaps between claims and evidence
6. **Priority fixes** — P0 and P1 items
7. **Overall assessment** — Score range, key concerns