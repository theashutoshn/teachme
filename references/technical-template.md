# Technical document template (`-technicals`)

Modeled on the team's reference document `collaborative-editing-guide.md`.
A technical document explains **how a feature or system works in this project**:
the problem, the ideas behind it, each piece in the codebase, why it was built
this way, and what to watch out for. It is read top to bottom the first time and
used as a reference afterwards.

## Tone and approach

- Narrative that builds up: start from the problem a newcomer would notice, then
  introduce one concept at a time, each before it is used.
- Follow the order the work actually happened in the session, so the user's
  questions land in the sections where they are answered.
- Short paragraphs, plain words, then a table or diagram that makes it concrete.
- Name the real files, functions, tables, settings and migrations.
- State results with numbers when you have them ("85 samples, byte-identical",
  "median 3 ms, p99 16 ms") — but only numbers that were actually measured.

## Structure

```markdown
# <Feature / topic> in <Project> — a guide

<2–4 sentences: what this guide explains and how it is organised (follows the
questions asked while building it). Point to the glossary and file map at the end
for later reference.>

> **Status.** <How far the work got, feature flags / settings it sits behind,
> links to related docs (plan, deployment notes).>

---

## Contents
1. [The problem: <short name>](#1-the-problem-...)
2. ...
N-2. [Exercises](#...)
N-1. [Glossary](#...)
N.   [File map](#...)

---

## 1. The problem: <short name>
How things worked before, and what went wrong. Use a Mermaid sequence diagram
showing the failure with named actors. End with the 1–3 things that would fix it.

## 2. <Quick safety net / first fix, if any>
Smaller measures taken before the main solution, and why they stay useful.

## 3. The core idea: <concept>
The underlying concept in plain words. If there are competing approaches, a
comparison table (rows: idea, used by, trade-offs). Include "what it promises —
and what it does not".

## 4. The cast: <the main pieces>
Table: Piece | Its job | <a key property, e.g. "knows the schema?">.
Followed by an architecture flowchart (Mermaid, with subgraphs for browser /
server / storage, etc.).

## 5..K. One section per component or part of the implementation
For each:
- What it does and why it is needed here.
- How it works: data flow diagram (flowchart or sequence), decision logic
  (flowchart with yes/no branches), lifecycle (stateDiagram-v2) as appropriate.
- Short abridged code excerpt with the file path in a comment.
- Subtleties discovered, and how they were found.
- Bugs found in testing, with cause and fix.
- Where the user asked something:
  > **Your question:** *"<their words>"*
  followed by a direct answer ("No. …" / "Yes, …").
- Troubleshooting flowcharts for setup issues the user hit.

## <K+1>. Security problems found along the way   (if any)
Each in plain words (an analogy helps), what the risk was, and what was fixed.

## <K+2>. Running it
Turning it on, development setup, turning it off — numbered steps with the
exact settings and the log line to expect.

## <K+3>. Pitfalls and lessons
Table: Pitfall | What happens | How it was avoided.
Also note test failures that turned out to be the tests, not the code.

## <K+4>. How it was tested
Table: Area | How | Result. End with an explicit "Not tested:" line.

## <K+5>. Exercises
5–8 numbered hands-on experiments, each pointing at a file or behaviour and
ending with a question ("Why is … acceptable?", "Explain what you see.").

## <K+6>. Glossary
- **Term** — one-line plain definition. (Alphabetical.)

## <K+7>. File map
Table: File | Role. Every file touched or central to the feature.
```

## Must-haves checklist

- [ ] Problem shown with a diagram before any solution.
- [ ] Every new term defined on first use and in the glossary.
- [ ] At least one architecture diagram and one data-flow diagram.
- [ ] User's session questions quoted and answered in place.
- [ ] Pitfalls table, testing table with "Not tested", exercises, file map.
