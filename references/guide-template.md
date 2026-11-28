# Setup guide template (`-guide`)

Modeled on the team's reference document `ci-cd-pipeline.md`.
A setup guide takes the reader **from nothing to a working setup**, step by step,
explaining every step in plain words along with the exact commands and screens
used in this project. It doubles as the runbook for everyday operation later.

## Tone and approach

- Practical and sequential. Each step: why it exists → what to do → expected
  result → ✅ how to check it worked.
- Assume a capable reader who is new to the tools: explain each tool and term once.
- Show the exact menus as bold paths: **Manage Jenkins → Credentials → Add**.
- Every command block has inline comments; for unfamiliar sequences add a
  "What each line does" table (Command | Plain words | Expected output).
- Be honest about progress: mark which parts were done and tested, which are
  designed but not yet run.

## Structure

```markdown
# <Topic> — Setup Guide (<Project>)

> **Audience:** <who>
> <One or two sentences: what this guide gets you from and to, with which tools.>

---

## Contents
- [0. The big picture](#0-the-big-picture)
  - [0.1 Before: …] [0.2 After: …] [0.3 Words used in this guide]
    [0.4 Our setup at a glance] [0.5 Progress tracker]
- [0.6 Groundwork: …]
- **[Part A — …](#...)**  A1 … An
- **[Part B — …](#...)**  B1 … Bn
- [C. Troubleshooting]  [D. Security notes]  [E. Quick reference]

---

## 0. The big picture
### 0.1 Before: the manual way
ASCII diagram of the old process, then "Problems with this:" bullets.
### 0.2 After: the automated way
ASCII diagram of the new process, then "In plain words:" bullets and the single
most important idea in bold.
### 0.3 Words used in this guide
Table: Word | Meaning in plain words.
### 0.4 Our setup at a glance
Table: Thing | Value (hosts, versions, URLs, repos, file names, job names).
Use `*(to be filled in)*` for unknowns. Warn about anything live that must not
be touched.
### 0.5 Progress tracker
Table: Part | Step | Status — ✅ done · ⏳ in progress · ⏸ drafted · ⬜ not started.

## 0.6 Groundwork: <prerequisites, e.g. secrets and configuration>
Things to do before anything else, and why. Where things live (ASCII tree).
Gotchas in "⚠️" subsections. A "Useful commands" block.

# Part A — <phase>
## A1. What <phase> does for us
Table: Stage/Step | What happens | Why.
## A2..An. One section per step
- Why this step.
- Numbered instructions / commands with comments.
- "Expected:" output; meaning of common wrong outputs.
- `> ` callouts for non-obvious decisions ("Why not just …?").
- ✅ Check: how to confirm it worked.
- A deliberate-failure test where it builds trust ("Prove it catches problems").

# Part B — <next phase>
If not yet executed, open with:
> Part B is the **design to build next**. The steps below have not been run yet —
> test each one before relying on it.
Same step format. Include scripts in full with a header comment (usage, what it
does, exit codes), "Test it by hand first", the everyday routine, and rollback.

## C. Troubleshooting
Table: Symptom | Cause | Fix — using the exact error messages hit in the session.
Subsections for multi-step recoveries (e.g. "Committed the wrong files").

## D. Security notes
Bullets: least privilege, where credentials live, what to rotate, how to revoke.

## E. Quick reference
Everyday commands block, credentials/IDs table (names only, never values),
addresses table.
```

## Must-haves checklist

- [ ] Before/after big picture and a terms table.
- [ ] "Setup at a glance" table and a progress tracker with honest statuses.
- [ ] Every step has expected output and a ✅ check.
- [ ] Untested parts clearly labeled as such.
- [ ] Troubleshooting table built from real errors seen.
- [ ] Credentials referenced by ID/name only — never their values.
