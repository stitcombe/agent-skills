# {Capability} — System Requirements Document (SRD)

> **Authoring instructions** (lines marked `<task>`) are guidance only. Remove every `<task>` line before the document is sent for review.
> Status values: `Draft` → `Ready for Review` → `Pending Sign-Off` → `Approved`. Terminal: `Superseded`, `Rejected`. Only a human sets `Approved`.
> Once `Approved` the document is frozen. Any change needs a version bump, a Revision History row and fresh sign-off (Approvals).
> No PHI or PII. Describe data categories, never real records.
> Sections marked **(optional)** are dropped for a short companion requirements document. Everything else stays.
> Normative text lives in §7 and §8 only. Everything else is context, verification or decision tracking. Appendix material that is not normative is labeled *informative*.

| | |
|---|---|
| **Document ID** | {INIT}-SRD-{NNN} |
| **Version** | 0.1 |
| **Status** | Draft. Handoff waits on the items marked "Blocks handoff? = Yes" in §10. |
| **Last Updated** | {YYYY-MM-DD} |
| **Author / Owner** | {Name, role, team} |
| **Initiative** | {Initiative name or slug} |
| **Related Docs** | PRD: {link or "None"} · Companion to: {parent SRD, ID and version, or "None"} |
| **Sources** | {Working notes, meeting notes, transcripts, guides, with dates} |
| **Tools Used** | {e.g., Claude Opus 5.5 — or "None"} |
| **Implementing team** | {Team} |
| **Reviewers** | {Teams or roles} |

## Approvals

<task>Each approver signs a specific version. If the document changes after sign-off, bump the version, clear Decision and Date, and re-collect approvals. If approval happened outside this document (email, Confluence, Jira), put a link or reference in the Evidence column. The skill fills roles only; names, decisions and dates are human entries.</task>

**Version under approval:** {X.Y}

| Role | Name | Decision | Date | Evidence |
|---|---|---|---|---|
| Product Manager | | {Approved / Approved with conditions / Rejected} | | {Link or reference} |
| {Implementing team} | | | | |
| {Reviewer team} | | | | |

**Conditions of approval (if any):**

- {Condition, owner, due date}

## Revision History

<task>One row per version. Name every requirement, decision and question ID the change touched, and say which IDs were withdrawn. Never delete rows.</task>

| Version | Date | Author | Change |
|---|---|---|---|
| 0.1 | {YYYY-MM-DD} | {Author} | Initial draft from {sources}. |

---

## 1. Purpose

<task>Two paragraphs. First: who implements what, and what it replaces. Second: the scale or driver that makes it necessary now.</task>

{Purpose}

## 2. Scope

### 2.1 In Scope

- {Capability or behavior}

### 2.2 Out of Scope

<task>Each exclusion names where the item is specified instead, or says it is not planned.</task>

- {Excluded item}. {Specified in / handled by / not planned.}

## 3. Definitions (optional)

| Term | Definition |
|---|---|
| **{Term}** | {Definition} |

## 4. Operating Context

### 4.1 Environments

| Environment | Code | Apply control |
|---|---|---|
| {Name} | `{code}` | {Automatic on merge / approved change request} |

### 4.2 Components

<task>Mark the component this document is implemented in as the implementation target.</task>

| Component | Role |
|---|---|
| {Component} | {Role}. **Implementation target of this document.** |
| {Component} | {Role} |

### 4.3 Assumptions

- {Assumption}

### 4.4 Dependencies

<task>Work owned outside the implementing team that must land before or alongside this document. Name the owner and the current status.</task>

| Dependency | Owner | Status |
|---|---|---|
| {Dependency} | {Owner} | {Status} |

## 5. Requirement Conventions

- **MUST** marks a mandatory requirement. **SHOULD** marks a recommended one. **MAY** marks an optional one. The key words follow RFC 2119.
- Each requirement has a unique ID. IDs are never renumbered or reused. A withdrawn requirement keeps its ID and is marked *Withdrawn*.
- The `Release` column assigns each requirement to a release. **R1** is "{definition}". **R2** is "{definition}". Assignments are proposed until the implementing team and the owner agree.

## 6. Compliance and Drivers (optional)

<task>One paragraph on the compliance context, then the driver table. A driver is a standard, RFC, security baseline, convention or prior decision that a requirement cites. Each row lists the requirement IDs whose text cites the driver.</task>

{Compliance paragraph}

**Table 6.1: Driver traceability**

| Driver | Provision | Requirement IDs | Reviewer |
|---|---|---|---|
| {Standard or document} | {Clause or rule} | {IDs} | {Team} |

## 7. Functional Requirements

<task>One subsection per ID family. A family is a 3-letter prefix for one concern (for example REG for registration, VAL for validation, SEC for secrets). Keep each row to one testable statement. Notes that explain a requirement go in a sentence after the table or in an appendix, not inside the requirement text.</task>

### 7.1 {Concern}

| ID | Requirement | Release |
|---|---|---|
| **{AAA}-01** | The system MUST {behavior}. | R1 |

### 7.2 {Concern}

| ID | Requirement | Release |
|---|---|---|
| **{BBB}-01** | The system MUST {behavior}. | R1 |

## 8. Non-Functional Requirements

<task>Categories: Idempotency, Drift detection, State protection, Sensitive handling, Scale, Auditability, Break-glass, Observability, Availability, Latency, Retention.</task>

| ID | Category | Requirement | Release |
|---|---|---|---|
| **NFR-01** | {Category} | {Statement with a measurable threshold}. | R1 |

## 9. Verification Approach

<task>Every requirement family in §7 and §8 appears in at least one row. Methods: automated conformance test, inspection, pipeline run evidence, token or artifact check, manual test with recorded result. Leave Owner and Evidence location as "TBD" when unknown; do not guess.</task>

| Requirement group | Method | Owner | Evidence location |
|---|---|---|---|
| {AAA}-01 to {AAA}-{NN} | Automated conformance test (AC-01, AC-02) | TBD | TBD |
| NFR-01 to NFR-{NN} | {Method} | TBD | TBD |

## 10. Decisions Required

<task>ISS items are conflicts or gaps between sources: two sources disagree, or a source is silent on something the requirements need. OQ items are questions nobody has answered. Every row has a recommendation when one is defensible and a decision owner. "Blocks handoff? = Yes" means the implementing team cannot start without it. When a decision is made, fill Decision and Decided here and add a DL row in §10.1.</task>

| ID | Item | Recommendation | Decision owner | Blocks handoff? | Decision | Decided |
|---|---|---|---|---|---|---|
| **ISS-01** | **{Short title}.** {The conflict: source A says X, source B says Y.} | {Recommendation} | {Owner} | {Yes / No} | | |
| **OQ-01** | {Question} | {Recommendation or blank} | {Owner} | {Yes / No} | | |

### 10.1 Decision Log

<task>One row per decision taken. List every requirement ID the decision changed, including IDs withdrawn. The Revision History entry for the same version lists the same IDs.</task>

| ID | Decision | Rationale | Decided by | Date | Affected requirements |
|---|---|---|---|---|---|
| **DL-01** | {Decision} | {Why} | {Name or role} | {YYYY-MM-DD} | {IDs} |

---

## Appendix A: Conformance Scenarios

<task>One scenario per observable behavior. The `Verifies:` line lists the requirement IDs the scenario exercises. Every §7 requirement with method "automated conformance test" in §9 appears in at least one scenario.</task>

**AC-01: {Scenario title}**
Verifies: {IDs}
GIVEN {precondition}
WHEN {action}
THEN {observable result}

## Appendix B: Traceability to Source Notes

<task>One row per source document or section. The last row is mandatory: it names every requirement the author added without a source, so reviewers can see what was inferred.</task>

| Source note | Requirement IDs |
|---|---|
| {Source document or section} | {IDs} |
| *(Added: not in source notes)* | {IDs} |

## Appendix C: {Domain detail} (informative)

<task>Optional. Catalogs, worked examples, data profiles, gap analyses. Label every part normative or informative. Remove the appendix when there is nothing to put in it.</task>
