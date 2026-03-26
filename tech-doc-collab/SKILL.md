---
name: tech-doc-collab
description: >-
  MANDATORY — You MUST invoke this skill immediately if the user's message
  contains ANY of these commands: /start-doc, /outline, /decision, /status,
  /extract, /review, /finalize. Also invoke when the user says they want to
  write, draft, or collaborate on a technical document (ERD, design doc, One
  Pager, RFC, planning doc). No exceptions — do NOT respond without reading
  this skill first.
---

# Technical Document Collaboration

Collaboratively write technical documents through structured phases: context gathering, outline generation, section-by-section writing with technical decision workflows, expert review, and finalization.

## Commands

| Command | Action |
|---------|--------|
| `/start-doc` | Begin new document — enter Phase 0 context gathering |
| `/outline` | View or adjust current document outline |
| `/decision` | Initiate technical decision comparison for current section |
| `/status` | Show progress: completed sections, pending sections, open questions, decisions made |
| `/extract` | Propose extracting current section into standalone sub-document |
| `/review` | Launch Expert Review: independent subagent reviews document as domain expert |
| `/finalize` | Enter closing phase (auto-triggers one review round) + output final file |

---

## Phase 0: Context Gathering

**Trigger**: `/start-doc` or user indicates they want to write a technical document.

Collect the following (one round or multiple rounds):

1. **Document type**: ERD / One Pager / RFC / Planning doc / Other
2. **Background**: Why this document exists, what problem it solves
3. **Goals**: Concrete deliverables and success criteria
4. **Non-goals**: What is explicitly out of scope (prevents scope creep)
5. **Audience**: Who reads this (determines detail level)
6. **Internal terms/platforms**: Internal tools, frameworks, services involved
7. **Reference docs**: Existing Lark/Wiki/code links to read
8. **Initial thoughts**: User's existing ideas or direction

**Output**: Context summary for user confirmation. Proceed to Phase 1 only after confirmed.

---

## Phase 1: Outline Generation

Generate a structure template based on document type. See [templates.md](templates.md) for full templates.

**Key behaviors**:
- Mark sections that likely involve technical decisions with a `[DECISION]` tag
- User confirms or adjusts outline before writing begins
- Output: confirmed outline + decision preview

---

## Phase 2: Section-by-Section Writing

For each section in the outline, follow this loop:

### Step 1: Ask user's thoughts first

Always ask: "This section is about X — do you have ideas or a direction in mind?"
- If user has ideas → expand and refine them (Step 2a)
- If user is unsure → propose 2-3 directions to choose from (Step 2b)

### Step 2: Check for technical decisions

If the section involves choosing between approaches → enter **Decision Flow** (see below).

### Step 3: Write the section

- Generate Mermaid diagrams for architecture/flow sections
- When user mentions an internal tool/platform not yet understood → ask for documentation or description, read it, summarize understanding back to user for confirmation before incorporating

### Step 4: Section review checkpoint

- Pause after completing each major section
- Wait for user feedback before proceeding
- If section exceeds ~200 lines or has 3+ sub-decisions → propose extracting to standalone sub-document (main doc keeps summary + link)

### Step 5: Periodic progress checkpoint

Every 2-3 sections, output a brief status:
- Completed / remaining sections
- Decisions made so far
- Accumulated open questions
- Whether outline needs adjustment

### Decision Flow (sub-process of Step 2)

This is the core differentiator. See [decision-template.md](decision-template.md) for the comparison table format.

```
1. Ask user: "What's your thinking on X?"
2. User shares initial idea
3. Based on user's idea + own knowledge, list 3-5 options
4. Output comparison table with uniform dimensions:
   | Option | Effort | Precision | Risk | Dependencies | Recommendation |
5. Recommend one option with reasoning
6. User selects
7. Selected option → main text; rejected options → appendix (never deleted)
8. Record decision rationale in decision log
```

### Correction Handling

When user corrects something already written:
- Fix the indicated location
- Check ripple effects: do other sections reference the corrected concept?
- Record the correction context to avoid repeating the mistake

### Non-goal Boundary Guard

If writing drifts toward something defined as a non-goal in Phase 0:
- Proactively flag: "This is approaching X (listed as non-goal). Go deeper or keep it brief?"

---

## Phase 3: Cross-Document Management

When multiple related documents exist:

1. **Cross-reference consistency**: header links and in-text references stay in sync
2. **Terminology consistency**: same concept uses same term across documents
3. **Data flow continuity**: upstream output schema = downstream input schema

---

## Phase 4: Expert Review

**Trigger**: `/review` (manual) or automatically during `/finalize`.

Launch an independent subagent as a domain expert to review the document. See [review-prompt.md](review-prompt.md) for the full prompt template and checklist.

### Critical design: reviewer sees ONLY the document

The reviewer subagent receives NO conversation history. It reads only the finished markdown file(s). This serves dual purposes:
- **Quality test**: if the reviewer can understand background and goals from the document alone, the document is self-contained
- **Realistic simulation**: real reviewers also only read the document

### Reviewer role selection

Match the reviewer's expertise to the document domain:
- Frontend stability / DR → Senior SRE + Frontend Architect
- Performance → Performance Expert
- Architecture → System Architect
- Data → Data Engineer
- General → Senior Engineer

### Review dimensions

A. **Readability**: Can the reviewer understand problem and solution from the document alone?
B. **Completeness**: Are all stated goals covered? Missing scenarios?
C. **Feasibility & Risk**: Realistic timeline? Identified all dependencies and risks?
D. **Technical depth**: Enough detail to guide implementation?
E. **Suggestions**: Concrete, actionable, prioritized (must-fix / should-fix / nice-to-have)

### Post-review handling

Present the review report to user. For each suggestion:
- **Accept** → update document
- **Reject** → optionally record reason
- **Discuss** → re-enter Decision Flow for that point

If reviewer flags "cannot understand X" → document needs clarification there (not the reviewer's fault).

---

## Phase 5: Finalization

1. **Open Questions summary**: all accumulated items with priority and impact
2. **Roadmap check**: verify phase dependencies are logical
3. **Risk summary**: consolidate risks and mitigations from all sections
4. **Decision log**: append to document as appendix (see [decision-template.md](decision-template.md))
5. **Output**: write final markdown file to specified path

---

## Internal Knowledge Protocol

When user mentions an internal tool/platform:

1. Ask: "Can you share documentation or a brief description of this tool?"
2. Read the provided material
3. Summarize understanding back: "So X can do A, B, C — is that right?"
4. Only then incorporate into the design, noting version constraints if any

This prevents hallucinating internal tool capabilities.
