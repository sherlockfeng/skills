# Technical Decision Templates

## Comparison Table Format

When a technical decision is needed, present options in this format:

```markdown
### {Decision Title}

**Context**: {One sentence describing what needs to be decided and why}

| Dimension | Option A: {name} | Option B: {name} | Option C: {name} |
|-----------|------------------|------------------|------------------|
| Implementation effort | Low / Medium / High | ... | ... |
| Data precision / quality | Low / Medium / High | ... | ... |
| Risk | {specific risks} | ... | ... |
| Dependencies | {what it depends on} | ... | ... |
| Timeline | {estimate} | ... | ... |
| {domain-specific dim} | ... | ... | ... |

**Recommendation**: Option {X} — {one sentence reason}.

**User selected**: {filled after user chooses}
```

### Dimension Selection Guide

Choose 4-6 dimensions relevant to the decision. Common dimensions:

| Category | Dimensions |
|----------|-----------|
| Cost | Implementation effort, maintenance cost, infrastructure cost |
| Quality | Data precision, coverage, accuracy |
| Risk | Security risk, performance impact, reliability |
| Dependencies | External team dependency, platform dependency, timeline dependency |
| Operational | Ease of debugging, monitoring support, rollback capability |
| Scale | Handles growth, multi-region support |

Pick dimensions that actually differentiate the options. Skip dimensions where all options score the same.

---

## Decision Log Format

Append to document appendix as decisions accumulate:

```markdown
## 附录: 决策日志

| # | Decision Point | Options Considered | Selected | Rationale | Date |
|---|---------------|-------------------|----------|-----------|------|
| 1 | SSR dependency recording | A. App Hook / B. --require / C. Sidecar / D. Server-Timing / E. DECC | A. App Hook | Highest precision + route association + single E2E pass | 2026/03/25 |
| 2 | E2E framework for HAR | PagePass / Playwright | PagePass | Internal standard, ByTest CI integration, QA already maintains cases | 2026/03/25 |
```

---

## Decision Flow Checklist

Before presenting a decision to the user:

1. Did you ask the user's initial thoughts first?
2. Are there at least 2 meaningfully different options? (If only one viable option, explain why and skip the table)
3. Does each option have clear pros and cons? (If an option is strictly dominated, mention it briefly but don't waste table space)
4. Is the recommendation backed by specific reasoning (not just "it's better")?
5. Are the comparison dimensions actually differentiating?

After user selects:

6. Write selected option into the main document section
7. Move rejected options to appendix with brief descriptions
8. Add entry to decision log
9. Check: does this decision affect any previously written section?
