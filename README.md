# CaptureKnowledge

> Capture what you learned. 4 tool calls. ~950 tokens. Done.

A **Claude Code skill** that extracts session knowledge — decisions, fixes, gotchas, patterns — and appends it to a `knowledge.md` file in your project. No web research, no templates, no bloat.

## The Problem

You fix a gnarly bug. You make a key architecture decision. You discover a gotcha that will bite you again. The session ends. The knowledge vanishes.

MeetDocuments is great for full documentation — but it's 904 lines and ~5,000 tokens per run. You don't need a research engine to capture "we switched from REST to gRPC because latency."

## The Solution

```
/CaptureKnowledge fixed N+1 query using DataLoader — 40% faster response times
```

That's it. One line in, one knowledge entry out. Appended to `knowledge.md` in your project root.

## How It Works

| Step | Tool Calls | Tokens |
|------|-----------|--------|
| Parse input | 0 | ~50 |
| Read CLAUDE.md (project context) | 1 | ~300 |
| Format knowledge entry | 0 (LLM) | ~200 |
| Write to knowledge.md | 1 | ~100 |
| Git add | 1 | ~50 |
| **Total** | **~4** | **~950** |

Compare: MeetDocuments uses ~15 tool calls and ~5,000+ tokens. CaptureKnowledge is **5x leaner**.

## Usage

### Explicit capture (most common)
```
/CaptureKnowledge fixed auth middleware crash — moved passport init before auth check
/CaptureKnowledge chose Docker Compose over K8s — only 3 services on single VPS
/CaptureKnowledge redis connection pool was exhausted — increased maxRetriesPerRequest to 5
```

### Auto-capture (no arguments)
```
/CaptureKnowledge
```
Reads git log + CLAUDE.md + conversation context. Auto-generates a session summary.

### Category capture
```
/CaptureKnowledge decisions    # only decision/rationale entries
/CaptureKnowledge errors       # only error/fix entries
/CaptureKnowledge gotchas      # only surprises and edge cases
/CaptureKnowledge progress     # only what was built/completed
```

## What Gets Written

Each invocation appends one entry to `knowledge.md`:

```markdown
---

## 2026-02-15 — Fixed auth middleware initialization order

### What Happened
- Auth middleware crashed on req.user access before Passport initialized
- Moved Passport.initialize() above auth check in middleware chain

### Gotchas
- Warning: Express middleware order matters — auth checks must come AFTER passport init

### What Worked
- Reading the stack trace pointed directly to the uninitialized property

### Next Time
- [ ] Add middleware order test to catch ordering regressions

---
```

Empty sections are skipped. Titles are 8 words max. Bullets are 15 words max.

## What This Skill Does NOT Do

- No web research — knowledge comes from the session
- No template classification — one format for everything
- No Mermaid diagrams — this is a log, not a doc
- No GLOSSARY updates — use `/MeetDocuments` for that
- No git commit — stages the file, you commit when ready

## The Skill Trilogy

| Skill | When | What |
|-------|------|------|
| `/StartProjectMeet` | Project start | Scaffold everything |
| `/CaptureKnowledge` | Mid-session | Quick knowledge capture |
| `/MeetDocuments` | Deep documentation | Full research + 10 templates |

## Install

```bash
mkdir -p ~/.claude/commands
curl -o ~/.claude/commands/CaptureKnowledge.md \
  https://raw.githubusercontent.com/zeroone-dots-ai/CaptureKnowledge/main/CaptureKnowledge.md
```

Open Claude Code. Type `/CaptureKnowledge` followed by what you learned.

## License

MIT — use it, fork it, learn with it.

---

Built by [ZeroOne D.O.T.S. AI](https://zeroonedotsai.consulting)
