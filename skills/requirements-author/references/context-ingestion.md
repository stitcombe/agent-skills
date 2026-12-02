# Context Ingestion

How to turn discovery and refinement material into a source ledger the templates can be filled from.

## Input types and what each yields

| Input | Typical shape | Mine it for |
|---|---|---|
| Raw transcript | Timestamped speaker turns, repetition, false starts | Decisions stated by a named person, disagreements, numbers, names of systems, "we need", "must", "should never", action items |
| Synthesized meeting notes | Summary, Key Decisions, Action Items | Decisions (with the names who made them), open items (Action Items with no owner or TBD due date), scope statements |
| Working notes / bullet requirements | Nested bullets with attribute lists, defaults, data types | Requirement candidates, attribute tables, defaults, enumerations, validation rules |
| As-built notes | Tables of current behavior | Requirements the implementation already meets (cite as the source), gaps between as-built and intended |
| Prior PRD / SRD / BRD | Structured sections with IDs | Existing IDs to trace to, scope boundaries to respect, decisions already taken |
| Configuration guides, runbooks | Steps and settings | Dependencies, assumptions, components, definitions |
| Standards, RFCs, security baselines | Clauses | Drivers for Table 6.1; the exact provision each requirement cites |
| Chat or email alignment threads | Back-and-forth | Decisions, who decided, date; conflicts between what was agreed and what the notes say |

## The source ledger

Build the ledger in the scratchpad before writing any template section. One row per candidate.

| Field | Content |
|---|---|
| Candidate | The statement, decision, question, scope item, dependency, assumption, definition or driver, in one sentence |
| Kind | Requirement / NFR / Decision / Open question / Conflict / Scope-in / Scope-out / Dependency / Assumption / Definition / Driver / Persona / Metric |
| Source | File name and section, or transcript timestamp, or "speaker, date" |
| Verbatim | The words the source used, when the exact wording matters (defaults, names, numbers) |
| Confidence | Stated (the source says it) / Implied (the source needs it to be true) / Added (no source; the author's inference) |

Rules:

- A candidate with Confidence = Added is never written as a requirement without appearing in the "Added: not in source notes" traceability row.
- When two sources disagree, write one row per position and one Conflict row that names both. The Conflict row becomes an ISS item.
- When a source is silent on something the requirements need (a default, an owner, a name), write an Open question row. It becomes an OQ item.
- Numbers, names and defaults are copied verbatim. Never round, rename or normalize them in the ledger. Normalize in the document, and record the normalization as a decision.
- Names of people stay in the ledger. In the document, use roles and teams unless the document already names people in its Approvals or Dependencies tables.

## Transcript handling

- Read the whole transcript before extracting. Decisions are often reversed later in the same meeting.
- The last statement on a topic is the standing position unless someone explicitly reopens it.
- A question asked and not answered is an OQ. A question answered with "let's take that offline" is an OQ with an owner.
- Hedged statements ("probably", "I think", "we could") are candidates with Confidence = Implied, not requirements.
- Action items with "TBD" owners or dates go to Dependencies or Open Questions, not into requirements.

## What a PRD needs from the ledger

Personas, narrative, user stories, product requirements, success metrics with baselines, non-goals, compliance answers, integration points, RAID items, open questions, decisions.

## What an SRD needs from the ledger

Implementing team and reviewers, environments, components, definitions, assumptions, dependencies with owners, drivers, functional requirements grouped by concern, NFRs, verification methods, conflicts (ISS), open questions (OQ), decisions (DL), conformance scenarios.

## Coverage check before drafting

- Every Key Decision in meeting notes appears in the ledger as a Decision row.
- Every Action Item appears as a Dependency, Open question or Requirement row.
- Every attribute in a working-notes attribute list appears as a Requirement row with its data type and default copied verbatim.
- Every system or repository named in the sources appears as a Component or Dependency row.
