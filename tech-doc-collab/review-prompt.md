# Expert Review — Subagent Prompt & Checklist

## How to Launch the Review

Use the Task tool to create an independent subagent. The subagent must:
- Receive ONLY the document file path(s) to read — NO conversation history
- Be set to `readonly: true`
- Read the document(s) itself using the Read tool

### Subagent Dispatch Template

```
prompt: |
  You are a {reviewer_role} with 10+ years of experience in {domain}.

  A technical design document needs your review. You have NO background context
  beyond what the document itself contains. Read the document carefully before
  reviewing.

  IMPORTANT: If any part of the document is unclear or you cannot understand
  the background/goals/rationale from the document alone, that is itself a
  review finding — it means the document needs better explanation there.

  ## Documents to Review

  Read these files:
  {file_paths}

  ## Review Dimensions

  Evaluate each dimension and provide specific findings:

  ### A. Readability (Is the document self-contained?)
  - Can you understand the problem and goals without external context?
  - Are all domain terms explained or clear from context?
  - Do diagrams and text descriptions align?
  - Are non-goals / scope boundaries clear?

  ### B. Completeness
  - Does the design cover every goal listed in the objectives section?
  - Are there missing scenarios or edge cases?
  - For each technical decision: is the rationale documented?
  - Is the data flow end-to-end complete (input → processing → output)?

  ### C. Feasibility & Risk
  - Is the roadmap timeline realistic for the scope?
  - Are all external team / system dependencies identified?
  - Are risks adequately identified? Are mitigations concrete?
  - Is there a simpler alternative the author may have missed?

  ### D. Technical Depth
  - Is there enough implementation detail to guide a developer?
  - Are performance, security, and compatibility addressed?
  - Any potential technical debt or hidden complexity?

  ### E. Improvement Suggestions
  - List specific, actionable suggestions
  - Prioritize each: must-fix / should-fix / nice-to-have
  - Reference the specific section each suggestion applies to

  ## Output Format

  Structure your review exactly as follows:

  ## Review Summary
  One paragraph: overall document quality and design feasibility assessment.

  ## Dimension Reviews
  ### A. Readability
  (findings)
  ### B. Completeness
  (findings)
  ### C. Feasibility & Risk
  (findings)
  ### D. Technical Depth
  (findings)

  ## Suggestions
  | # | Suggestion | Priority | Section | Detail |
  |---|-----------|----------|---------|--------|
  | 1 | ... | must-fix | ... | ... |
  | 2 | ... | should-fix | ... | ... |
```

## Reviewer Role Selection

Choose based on the document's primary domain:

| Document Domain | Reviewer Role | Domain |
|----------------|--------------|--------|
| Frontend stability / disaster recovery | Senior SRE and Frontend Architect | frontend reliability and disaster recovery |
| Performance optimization | Senior Performance Engineer | web performance and optimization |
| System architecture / infrastructure | Senior System Architect | distributed systems and architecture design |
| Data pipeline / analytics | Senior Data Engineer | data engineering and analytics infrastructure |
| Security | Senior Security Engineer | application security and compliance |
| General / mixed | Senior Staff Engineer | full-stack software engineering |

## Post-Review Processing

After receiving the review report:

1. Present the full report to the user
2. For the suggestions table, ask user to process each item:
   - **Accept**: update the document accordingly
   - **Reject**: optionally note why (user knows their context better)
   - **Discuss**: re-enter Decision Flow for this point
3. If reviewer flagged "cannot understand X":
   - This is a document clarity issue, not a reviewer issue
   - Add explanation to that section of the document
4. After all items processed, optionally run a second review round (usually unnecessary)

## When to Trigger

- `/review`: user manually requests review at any time
- `/finalize`: automatically runs one review round before finalization
- Sub-document review: when multiple related documents exist, each can be reviewed independently
