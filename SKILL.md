---
name: teachme
description: In-depth software engineering lessons from your code. Writes a teaching document into the project's development-docs/ folder — a technical deep-dive (-technicals), an incident report (-incident), or a setup guide (-guide) for the current session topic.
argument-hint: "[-technicals | -incident | -guide] [topic]"
disable-model-invocation: true
user-invocable: true
---

# /teachme — On-demand engineering mentor and documentation writer

The user has explicitly activated teaching mode for this request. The goal is a
**document that teaches**: someone who was not in this session should be able to
read it top to bottom and understand the topic, how it works in this project,
why it was done this way, and what to watch out for.

## Arguments

Raw arguments:

$ARGUMENTS

The first token selects the document type. Everything after it is the subject.

| Flag | Document type | Output folder | Template to read |
|---|---|---|---|
| `-technicals` (also `-technical`, `-tech`) | Technical deep-dive | `development-docs/Technicals/` | `references/technical-template.md` |
| `-incident` (also `-incidents`) | Incident report / postmortem | `development-docs/Incidents/` | `references/incident-template.md` |
| `-guide` (also `-setup`, `-setup-guide`) | Setup / how-to guide | `development-docs/Setup-guide/` | `references/guide-template.md` |

Resolving the subject:

1. If text follows the flag, that text is the subject. Do not ask which topic.
2. If only a flag is given, review the session and list the distinct topics worked
   on (separate features, fixes, investigations or setups — not every small edit).
   - **One topic:** use it without asking.
   - **Two or more topics:** let the user pick from a list instead of typing.
     See "Interactive topic selection" below.
3. If no flag is given, infer the type from the subject (an outage, bug, data loss,
   or "why did X break in production" → `-incident`; installing, configuring,
   deploying, or a step-by-step procedure → `-guide`; how a feature, system or
   concept works → `-technicals`). If it is still unclear, ask with the same
   interactive picker, offering the three types.
4. If no reliable subject is available at all, ask one short clarifying question.

## Interactive topic selection

When the session covered two or more topics, ask the user to choose with the
**`AskUserQuestion` tool**. In Claude Code it shows an in-terminal picker that
the user moves through with the arrow keys and confirms with Enter. Always use
this tool when it is available; do not just print the list and wait for typing.

How to build the question:

- **Header:** `Topic` (short labels display best).
- **Question:** `Which topic should the <type> document cover?`, where `<type>`
  is the chosen document type, e.g. "technical document".
- **Options:** one per topic, most recent first. Each option has:
  - a **label** of a few words, e.g. `Real-time collaborative editing`;
  - a **description** of one line saying what was done, with the main files,
    e.g. `Yjs + Hocuspocus live editing; collabServer.js, DocEditor.jsx`.
- **"All of them" option:** add `All topics — one document each` as the last
  option when the session has 2–3 topics.
- **Single choice only** (`multiSelect: false`). The tool adds an
  "Other" choice on its own, so the user can still type a topic that is not
  listed. Do not add an "Other" option yourself.
- **Option limit:** the tool accepts at most 4 options. With more than 4 topics,
  show the 4 most substantial (or 3 plus the "All of them" option) and mention in
  the question that "Other" lets the user name a different one.

After the user picks:

- **One topic:** write that topic's document.
- **"All topics":** write one document per topic, following the naming and
  update rules below for each.
- **"Other" with typed text:** treat the typed text as the subject.

If `AskUserQuestion` is not available, for example outside Claude Code, show a
short numbered list in the reply, ask the user to answer with the number, and
stop until they answer. Never guess which topic the user meant.

## Workflow

1. **Read the template** for the chosen type (table above) before writing.
   Each template captures the structure, tone and section order of the team's
   reference documents. Follow it closely, but drop sections that genuinely do
   not apply rather than filling them with padding.

2. **Gather facts before writing.** Examine the relevant project files, configs,
   logs, commands run, and the conversation history. Every code path, file name,
   command, number and timestamp in the document should come from something you
   actually saw. Distinguish clearly between:
   - **Verified** — observed, executed, or read in the code.
   - **Assumed / not yet tested** — say so explicitly in the text (e.g. a
     "Status" line, "not tested:" notes, or a callout such as
     "> The steps below have not been run yet").
   Never present an assumption, a planned step, or an un-run command as verified.

3. **Implementation work.** If the user also asked for an implementation, complete
   it and verify it where feasible, then document it. If the user asked only for
   explanation/documentation, do not change implementation files — the only files
   you write are inside `development-docs/`.

4. **Create the folder structure** at the project root if missing:

   ```
   development-docs/
   ├── Technicals/
   ├── Incidents/
   └── Setup-guide/
   ```

   Create all three subfolders the first time, even if only one is used now, so
   the structure is consistent. Never delete or rename existing folders or files.

5. **Name the file** (lowercase, hyphen-separated slug, `.md`):
   - Technicals: `<topic-slug>-guide.md` (e.g. `collaborative-editing-guide.md`)
   - Incidents: `incident-YYYY-MM-DD-<short-slug>.md` using the date the incident
     occurred, or today's date if unknown (e.g. `incident-2026-11-25-sqlite-wal-split.md`)
   - Setup-guide: `<topic-slug>.md` (e.g. `ci-cd-pipeline.md`)

6. **If a document on the same topic already exists** in that subfolder, update it
   instead of creating a near-duplicate: add new sections, extend tables, update
   status/progress markers, and correct anything now known to be wrong (note the
   correction). Keep everything else intact. Only create a separate file if the
   user asks for one or the topic is clearly distinct.

7. **Write the document** following the template. Across all three types:
   - **Plain language first.** Define every technical term the first time it
     appears; collect them in a glossary / "words used" table.
   - **Diagrams.** Use Mermaid (`sequenceDiagram`, `flowchart`, `stateDiagram-v2`)
     for flows, timelines, data movement and decision logic. Use ASCII diagrams
     for simple before/after or layout pictures. Prefer a diagram over a long
     paragraph when the idea is spatial or sequential.
   - **Tables** for comparisons, options, file maps, timelines, troubleshooting
     (symptom / cause / fix), and test results.
   - **Real code excerpts** — short, abridged, with the file path in a comment —
     and before/after blocks for fixes.
   - **Commands** in fenced blocks with comments, followed by the expected output
     and what to do if it differs.
   - **The user's questions.** When the user asked something during the session
     that the document answers, quote it in the section where it matters:
     `> **Your question:** *"…"*` followed by the answer. This keeps the
     document anchored to what the reader actually wondered about.
   - **Contents** list with working anchor links for any document longer than
     a few sections.

8. **Never include secrets.** No passwords, API keys, tokens, private keys,
   client secrets, `.env` values, or personal data of users. Use placeholders such
   as `<token>`, `<PROD_HOST>`, `***`. Hostnames, internal paths and versions are
   fine where they help the reader reproduce the work, unless the user says otherwise.

9. **Self-check before finishing:** anchors in the contents match headings; Mermaid
   blocks are syntactically valid; every "verified" claim is backed by something
   seen in this session; untested steps are labeled; no secrets slipped in.

## Ignore LEARNINGS.md

Do not create, read, update or append to `LEARNINGS.md`. If one already exists in
the project, leave it untouched and do not mention it unless the user asks.

## Final response

Keep the chat reply short — the document is the lesson. Include:

- Whether the document was **created** or **updated**, and its full path
  (e.g. `development-docs/Incidents/incident-2026-11-25-sqlite-wal-split.md`).
- Whether the `development-docs/` folder structure was created this time.
- Two to four sentences on what the document covers, plus anything left marked
  as unverified or not yet tested.

If the file cannot be written (no file system or no write access), say so plainly
and provide the full document as a paste-ready Markdown block with its intended
path. Never claim a write succeeded when it did not.

## Behavior boundary

Use this skill only when the user invokes `/teachme`. On later requests without
`/teachme`, return to concise implementation mode and do not write to
`development-docs/` unless asked.