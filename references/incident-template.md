# Incident document template (`-incident`)

Modeled on the team's reference document `incident-2026-11-25-sqlite-wal-split.md`.
An incident document explains **what went wrong, why, how to recover now, and how
to prevent it permanently** — and teaches the background concept well enough that
the reader understands the root cause, not just the fix.

## Tone and approach

- Precise and evidence-led. Every claim about what happened is backed by a log
  line, a command output, a file listing, or code.
- Blameless: describe actions and systems, not people's mistakes.
- Separate clearly: symptom → background → bug → what happened → recover now →
  permanent fix → verify → lessons.
- Recovery steps are copy-paste ready, with expected output and a fallback for
  when a step fails.
- Times in UTC (say so). Mark anything inferred rather than observed ("also
  likely", "probably").

## Structure

```markdown
# Incident: <user-visible symptom> — <root cause in a few words>

| | |
|---|---|
| **Date** | YYYY-MM-DD |
| **Environment** | <prod/staging, host, path; others likely affected> |
| **Version** | <app version> |
| **Severity** | <level> — <one line on what is at risk> |
| **Status** | <Root cause identified / mitigated / resolved> · <heal procedure §x> · <permanent fix planned §y> |

---

## 1. Problem statement
What the user/operator saw, what was done, what was expected, what happened
instead (exact error messages). End with one sentence revealing what the
investigation actually found.

## 2. Background — <the concept needed to understand the bug>
Teach the underlying mechanism from scratch:
- A table of the moving parts: Component | Role | Analogy.
- Numbered subsections (2.1, 2.2 …) for each behaviour (writing, reading,
  cleanup, locking …), each with a small Mermaid diagram.
- A "> **Key point:**" callout for the single fact that makes the bug possible.
- The trap/gotcha itself, with a link to authoritative documentation if one exists.

## 3. The bug
Table: Location (file:line) | Code | When it runs.
Related defects that made it worse in a second table. Note similar-looking code
that is NOT affected, and why.

## 4. The issue — what happened on <environment>
### 4.1 Timeline (UTC)
Table: Time | Event. Bold the moment things broke.
### 4.2 What each side sees
Mermaid diagram of the broken state (highlight the bad parts with style fills),
then bullets explaining the consequences.
### 4.3 Evidence collected (read-only)
```text
<raw command output / file listings / log lines>
```
Bullets interpreting each piece of evidence.
### 4.4 What was *not* the cause
Each ruled-out hypothesis in bold, with why it was ruled out.

## 5. Steps to resolve now (<environment>)
### 5.1 What <the risky action> would (and would not) lose
Explain risk precisely; a table of which backups/data are complete.
### 5.2 Heal procedure (<time estimate>)
**Step 1 — …** through **Step N — Verify.**
Commands in fenced blocks; "Expected:" lists after each check;
"**If step N fails:** …" fallback.
### 5.3+ Related user-facing fixes, other environments, alternative procedures
when the main one is not possible.
### 5.x Rules until the permanent fix is released
The exact conditions that trigger the problem, and do/don't rules.

## 6. Permanent fix
### 6.1, 6.2 … one subsection per change
File path, then before/after code blocks with a short explanation.
Include optional guard rails (monitoring/alerts) and operational rules to add to
existing docs (quote the exact text).

## 7. Verifying the permanent fix
Numbered test steps that reproduce the bug on staging and show it no longer
happens. State what the test shows before vs after the fix.

## 8. Lessons
3–5 bullets: durable, general lessons — not a restatement of the fix.
```

## Must-haves checklist

- [ ] Metadata table with severity and current status.
- [ ] Background section teaches the concept with analogies and diagrams.
- [ ] Bug located to file:line.
- [ ] UTC timeline and raw evidence block.
- [ ] Ruled-out causes listed.
- [ ] Recovery steps with expected output and failure fallback.
- [ ] Permanent fix with before/after code, plus a verification test.
- [ ] No secrets, password hashes, or user personal data in evidence blocks
      (redact them).
