---
description: Token-efficient knowledge capture. Extracts what you learned, decided, or fixed and appends to knowledge.md. No web research, no bloat. ~4 tool calls per run.
argument-hint: <what happened, e.g. "fixed N+1 query using DataLoader" or leave empty to auto-capture from git>
allowed-tools: [Bash, Read, Write, Edit, Glob]
---

# CaptureKnowledge — Fast Session Knowledge Capture

Capture what was learned, decided, or fixed. Append to `knowledge.md`. Done.

**Budget: 4 tool calls max. No web research. No templates. No diagrams. Just knowledge.**

Input: `$ARGUMENTS`

---

## RULES

1. **NEVER search the web** — knowledge comes from the session, not Google
2. **NEVER classify into templates** — one format for everything
3. **NEVER create Mermaid diagrams** — this is a log, not a doc
4. **NEVER update GLOSSARY or Document-md** — use `/MeetDocuments` for that
5. **NEVER commit** — just `git add`, user commits when ready
6. **ALWAYS append** — never overwrite existing knowledge.md content
7. **ALWAYS be brief** — bullet points, not paragraphs
8. **Skip empty sections** — if no gotchas were found, don't include "Gotchas Found"

---

## STEP 1: GATHER CONTEXT (max 2 tool calls)

### If $ARGUMENTS has content:
Use it directly. That's your knowledge source. Skip reading files unless you need the project name.

One quick read:
- `CLAUDE.md` (first 30 lines only — just need project name and stack)

### If $ARGUMENTS is empty:
Read context to auto-generate:
- `CLAUDE.md` (first 30 lines — project name, stack)
- Run: `git log --oneline -10 2>/dev/null; echo "---"; git diff --stat HEAD~3 2>/dev/null`

From conversation context (already in memory — FREE, no tool calls):
- What was discussed this session
- Decisions made
- Errors encountered
- Solutions applied

### If $ARGUMENTS is a category keyword:
- `decisions` → extract only decision/rationale entries from session
- `errors` → extract only error/fix entries
- `gotchas` → extract only surprises and edge cases
- `progress` → extract what was built/completed
- `all` → same as empty (full auto-capture)

---

## STEP 2: FORMAT ENTRY (zero tool calls — pure LLM)

Generate a knowledge entry. Use ONLY sections that have real content:

```markdown

---

## [YYYY-MM-DD] — [Short title: what was done in ≤8 words]

### What Happened
- [Action taken — verb first, be specific]
- [Action taken]

### Why
- **Chose [X]** over [Y] — [reason in ≤15 words]

### Gotchas
- ⚠️ [Surprise or trap] → [avoidance in ≤15 words]

### What Worked
- ✅ [Effective pattern or tool]

### Next Time
- [ ] [Action item for future sessions]

---
```

**Formatting rules:**
- Date format: `YYYY-MM-DD` (no time unless multiple entries same day)
- Title: 8 words max, starts with verb (Built, Fixed, Migrated, Configured, Debugged)
- Bullets: 15 words max each — trim ruthlessly
- Skip any section with zero entries
- No intro text, no summary text, no explanations

---

## STEP 3: WRITE (1-2 tool calls)

### If knowledge.md exists:
Append the entry to the end of the file using Edit tool.

### If knowledge.md does NOT exist:
Create it with this header + first entry:

```markdown
# Knowledge Log

> Quick-captured session knowledge. For full docs use `/MeetDocuments`.

[entry goes here]
```

### Then stage:
```bash
git add knowledge.md 2>/dev/null
```

---

## STEP 4: REPORT (zero tool calls — just output text)

```
📝 knowledge.md ← [title]
   [count] items captured | [count] action items
```

Two lines. Done. Move on.

---

## EXAMPLES

**Input:** `fixed auth middleware crash — was reading req.user before passport initialized, moved middleware order`

**Output appended to knowledge.md:**
```markdown

---

## 2026-02-15 — Fixed auth middleware initialization order

### What Happened
- Auth middleware crashed on req.user access before Passport initialized
- Moved Passport.initialize() above auth check in middleware chain

### Gotchas
- ⚠️ Express middleware order matters — auth checks must come AFTER passport init

### What Worked
- ✅ Reading the stack trace pointed directly to the uninitialized property

### Next Time
- [ ] Add middleware order test to catch ordering regressions

---
```

**Input:** (empty — auto-capture)

**Output:** Reads git log, sees 3 commits about Docker migration, generates:
```markdown

---

## 2026-02-15 — Migrated three services to Docker Compose

### What Happened
- Containerized FastAPI backend, PostgreSQL, and Redis
- Created docker-compose.yml with health checks and restart policies
- Configured .env for container environment variables

### Why
- **Chose Docker Compose** over Kubernetes — simpler for 3 services on single VPS

### Gotchas
- ⚠️ PostgreSQL container needs explicit PGDATA volume → data lost without it
- ⚠️ FastAPI must wait for postgres health check → use depends_on with condition

### Next Time
- [ ] Add nginx reverse proxy container
- [ ] Set up automated backups for postgres volume

---
```

---

Now execute for: $ARGUMENTS
