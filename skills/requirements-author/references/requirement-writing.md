# Requirement Writing Rules

## Statement form

- One requirement per row. One behavior per statement. Split "and" statements.
- Active voice. Name the actor: "The system MUST", "The pipeline MUST", "A client definition MUST".
- Testable. A reviewer can decide pass or fail from the statement alone. "Fast", "secure", "user-friendly" are not testable. Give the threshold or the observable result.
- MUST, SHOULD, MAY in capitals, per RFC 2119. Do not use SHALL, WILL, NEEDS TO, HAS TO. Use "MUST NOT" rather than "MUST never".
- Defaults, enumerations and names are copied verbatim from the source and set in backticks: `UTF-8`, `true`, `30d`.
- Explanation does not go inside the requirement text. Put it in a sentence after the table, a Definitions row, or an informative appendix.
- Cross-reference by ID in parentheses at the end: "(VAL-04, DL-02)". Never by section title alone.

## ID scheme

| Document | Family | Meaning |
|---|---|---|
| PRD | US-NNN | User story |
| PRD | PR-NNN | Product requirement |
| PRD | NFR-NN | Non-functional requirement |
| PRD | RAID-NN | Risk, assumption, issue or dependency |
| PRD | OQ-NN | Open question |
| PRD | DL-NN | Decision log entry |
| SRD | AAA-NN | Functional requirement; AAA is a 3-letter concern prefix chosen per document (API, DAT, VAL, SEC, AUD, NTF …) |
| SRD | NFR-NN | Non-functional requirement |
| SRD | ISS-NN | Conflict or gap between sources |
| SRD | OQ-NN | Open question |
| SRD | DL-NN | Decision log entry |
| SRD | AC-NN | Conformance scenario |
| BRD | BR-NNN | Business requirement. Minted only in a BRD. Categories: Functional, Non-Functional, Technical, Compliance. Priority: Must Have, Should Have, Could Have, Won't Have (this release). |
| BRD | R-NN | Risk |
| BRD | OQ-NN | Open question |
| BRD | DL-NN | Decision log entry |
| PRD / SRD | BR-NNN | Cited as the upstream trace; never minted outside a BRD |

Width: requirement-grade families use three digits (BR-001, US-001, PR-001). Tracking families use two (NFR-01, OQ-01, DL-01, ISS-01, AC-01, RAID-01, R-01, and SRD concern families such as VAL-01).

Rules that never bend:

- An ID is assigned once. It is never renumbered when rows move, and never reused after withdrawal.
- A withdrawn requirement keeps its row with the text struck or replaced by "*Withdrawn (DL-NN)*", or is listed as withdrawn in the Revision History and the decision log.
- A new ID is appended at the end of its family even if it belongs logically in the middle.
- Table and section numbers can change between versions. IDs cannot. Cross-references therefore use IDs.

## ISS versus OQ

| | ISS | OQ |
|---|---|---|
| What it is | Two sources disagree, or a source contradicts a standard, or the sources are silent on something the requirement must state and there is a defensible default | Nobody has stated a position and there is no defensible default |
| Must have | Both positions named with their sources, a recommendation, a decision owner, a blocks-handoff flag | The question, a decision owner, a blocks-handoff flag; a recommendation when one exists |
| Resolution | A DL row, the Decision and Decided columns filled, and the affected requirement text changed in the same version | Same |

An ISS or OQ is never silently resolved by picking one side in the requirement text. The author's preferred side goes in the Recommendation column.

## Decision logging

A decision changes the document in four places in the same version:

1. The ISS or OQ row: Decision and Decided columns filled.
2. A new DL row: decision, rationale, who decided, date, every affected requirement ID.
3. The affected requirement rows: text updated, or marked withdrawn.
4. The Revision History row for the version: lists the same IDs as the DL row.

If a decision cannot be traced to a person or a meeting, it is a recommendation, not a decision. Record it as the Recommendation on the ISS or OQ.

## Status lifecycle

All three documents share one lifecycle: `Draft` → `Ready for Review` → `Pending Sign-Off` → `Approved`. Terminal: `Superseded`, `Rejected`. The skill writes only `Draft`. A BRD cannot reach `Pending Sign-Off` with an open question in §14; each one is resolved or converted to an Assumption in §9 first. `Approved` freezes the document: every later change is a new version with a Revision History row and fresh sign-off.

## Release column

Define R1 and R2 in §5 in terms of a gate, not a date: "required before the first production release", "required before general availability". Mark the assignments as proposed until the implementing team agrees.

## Normative versus informative

- Normative: §7 and §8 of an SRD; §5 and §11 of a PRD. Statements there use MUST/SHOULD/MAY.
- Informative: everything else. Worked examples, catalogs, data profiles, gap analyses and background go in appendices labeled *(informative)*.
- A requirement that only exists in an appendix is a defect. Move it to §7 or §8 with an ID.

## Verification

Every requirement family maps to a verification method in §9. Methods, from strongest to weakest:

1. Automated conformance test (cite AC-IDs).
2. Pipeline or run evidence (a record the pipeline produces).
3. Artifact or token check (inspect an output).
4. Inspection (read the configuration or code).
5. Manual test with a recorded result.

A requirement whose only method is "inspection" should say what the inspector looks for. Owner and Evidence location are "TBD" when unknown. Never invent them.

## Conformance scenarios

```
**AC-NN: Title**
Verifies: ID, ID, ID
GIVEN precondition
WHEN action
THEN observable result
```

One scenario per observable behavior. A negative-path scenario for every validation rule. Each MUST in §7 with method "automated conformance test" appears in at least one `Verifies:` line.

## Prose style for the document body

Short sentences. Active voice. One instruction per sentence. No idioms. Technical names stay as written in the source. The body does not need to follow ASD-STE100 strictly, but it reads the same way.
