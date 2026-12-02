# {Product / Capability} — Product Requirements Document (PRD)

> **Authoring instructions** (lines marked `<task>`) are guidance only. Remove every `<task>` line before the document is sent for review.
> Status values: `Draft` → `Ready for Review` → `Pending Sign-Off` → `Approved`. Terminal: `Superseded`, `Rejected`. Only a human sets `Approved`.
> Once `Approved` the document is frozen. Any change needs a version bump, a Revision History row and fresh sign-off (Approvals).
> No PHI or PII. Describe data categories, never real records.

| | |
|---|---|
| **Document ID** | {INIT}-PRD-{NNN} |
| **Version** | 0.1 |
| **Status** | Draft |
| **Last Updated** | {YYYY-MM-DD} |
| **Author / Owner** | {Name, role, team} |
| **Initiative** | {Initiative name or slug} |
| **Related Docs** | BRD: {link}, version {X.Y} — or "None (no BRD for this scope)" · Initiative Brief: {link} |
| **Sources** | {Meeting notes, transcripts, working notes this draft was built from, with dates} |
| **Tools Used** | {e.g., Claude Opus 5.5 — or "None"} |

## Approvals

<task>Each approver signs a specific version. If the document changes after sign-off, bump the version, clear Decision and Date, and re-collect approvals. If approval happened outside this document (email, Confluence, Jira), put a link or reference in the Evidence column. The skill fills roles only; names, decisions and dates are human entries.</task>

**Version under approval:** {X.Y}

| Role | Name | Decision | Date | Evidence |
|---|---|---|---|---|
| Product Manager | | {Approved / Approved with conditions / Rejected} | | {Link or reference} |
| Enterprise Architecture | | | | |
| {Engineering lead or implementing team} | | | | |
| Information Security / Compliance *(required if any §12 row is Yes)* | | | | |

**Conditions of approval (if any):**

- {Condition, owner, due date}

## Revision History

<task>One row per version. Name every requirement, story, question and decision ID the change touched. Never delete rows. After approval, every new row means fresh sign-off in Approvals.</task>

| Version | Date | Author | Change |
|---|---|---|---|
| 0.1 | {YYYY-MM-DD} | {Author} | Initial draft from {sources}. |

---

## 1. TL;DR

<task>3 to 5 sentences. What the capability is, why now, what the first release covers, and the business outcome. A reader who stops here knows what they would approve.</task>

{Summary}

## 2. Business Problem

<task>Trace to the BRD problem statement. Cite BR-IDs where a BRD exists. State the cost of doing nothing.</task>

{Problem}

## 3. Goals

### 3.1 Business Goals

<task>Each goal names the BR-ID it serves, or "Derived" when no BRD exists.</task>

- {Goal} (BR-{NNN})

### 3.2 Product Goals

- {Goal}

### 3.3 Non-Goals

<task>Explicit exclusions. Each one says where the excluded item is handled instead, or "not planned".</task>

- {Non-goal}. {Where it is handled instead.}

## 4. Users

### 4.1 Personas

1. {Persona} — {one-line context}

### 4.2 Narrative

<task>One paragraph. The user's situation today, the friction, and what changes with this capability.</task>

{Narrative}

### 4.3 User Stories

<task>Priority uses MoSCoW: Must | Should | Could | Won't (this release). Release is R1 (first release) or R2 (later release) unless the initiative defines others. IDs are stable; never renumber or reuse. Withdrawn stories stay in the table marked Withdrawn.</task>

| ID | User Story | Traces to | Priority | Release |
|---|---|---|---|---|
| US-001 | As a {persona}, I want {action}, so that {outcome}. | BR-{NNN} | Must | R1 |

### 4.4 User Experience

- **Entry point and first-time experience:** {text}
- **Core functionality walkthrough:** {text}
- **Edge cases and advanced features:** {text}
- **Key UI/UX considerations:** {text}

## 5. Product Requirements

<task>One testable statement per row. Use MUST, SHOULD, MAY (RFC 2119). Source is a US-ID, BR-ID, decision DL-ID, or a named source note. A requirement with no source goes to §14 Open Questions instead. Acceptance signal says how a reviewer knows the requirement is met.</task>

| ID | Requirement | Source | Priority | Release | Acceptance signal |
|---|---|---|---|---|---|
| PR-001 | The system MUST {behavior}. | US-001 | Must | R1 | {Observable outcome} |

## 6. Success Metrics

<task>Each metric has a baseline, a target, and a measurement source. "Primary" is the one metric that decides whether the release worked.</task>

| Tier | Metric | Baseline | Target | Measured by |
|---|---|---|---|---|
| Primary | {Metric} | {Value or "Unknown"} | {Value} | {Source} |
| Secondary | {Metric} | {Value} | {Value} | {Source} |

## 7. Technical Specifications

<task>Filled after solutioning (ADRs, TDD). Until then write "Pending TDD" and do not invent choices.</task>

- Programming language(s): {Pending TDD}
- Frontend libraries: {Pending TDD}
- Database: {Pending TDD}
- Message queue: {Pending TDD}
- API endpoints: {Pending TDD}

## 8. Testing Specifications

<task>Keep each line as a measurable threshold or a named scope. Remove a category only when it does not apply and say why.</task>

1. Unit testing — {threshold}
2. Integration testing — {scope}
3. Performance testing — {thresholds}
4. Security testing — {scope}
5. Accessibility and compatibility testing — {standard, for example WCAG 2.1 AA}
6. Automated regression testing — {scope}
7. Disaster recovery testing — {scope}

## 9. Access Roles and Permissions

### 9.1 Scopes

| Scope | Grants | Used by |
|---|---|---|
| {scope} | {capability} | {client or role} |

### 9.2 Roles

| Role | Permissions | Tenant boundary |
|---|---|---|
| {role} | {permissions} | {scoping rule} |

## 10. Integration Points

<task>Internal service first, then external systems. Name the direction of each dependency.</task>

{Integration points}

## 11. Performance and Non-Functional Requirements

<task>Categories: Latency, Availability, Scale, Audit, Retention, Security, Idempotency, Observability.</task>

| ID | Category | Requirement | Release |
|---|---|---|---|
| NFR-01 | Latency | {Endpoint or action} MUST respond within {value} at p95. | R1 |
| NFR-02 | Availability | The service MUST meet {value} monthly uptime. | R1 |
| NFR-03 | Audit | {Actions} MUST be logged with {fields}, retained {period}. | R1 |

## 12. Compliance and Data Handling

<task>Answer every row. Any "Yes" maps to at least one PR- or NFR- ID. This grid is what an auditor reads.</task>

| Consideration | Applies? | Details / Control | Req. IDs |
|---|---|---|---|
| Stores, processes or transmits PHI | {Yes / No} | {Data categories; minimum-necessary justification} | {IDs} |
| Stores, processes or transmits PII (non-PHI) | {Yes / No} | {Data categories} | {IDs} |
| Changes authentication or authorization | {Yes / No} | {Roles, permissions, tenant boundaries affected} | {IDs} |
| Requires audit logging of user or system actions | {Yes / No} | {Actions logged; retention} | {IDs} |
| Affects multi-tenant isolation | {Yes / No} | {Tenant-scoping rules} | {IDs} |
| Exposes or changes an external / client-facing API | {Yes / No} | {API standards review required} | {IDs} |
| New third-party vendor or data flow | {Yes / No} | {Vendor risk review and data agreement status (e.g., BAA, DPA)} | {IDs} |
| Regulatory framework or program impact | {Yes / No} | {Framework or program and obligation} | {IDs} |

## 13. Risks, Assumptions, Issues, Dependencies

| ID | Type | Owner team | Description | Mitigation / Status |
|---|---|---|---|---|
| RAID-01 | {Risk / Assumption / Issue / Dependency} | {Team} | {Description} | {Mitigation or status} |

## 14. Open Questions

<task>A question nobody has answered yet. Give a recommendation when one is defensible. "Blocks?" means the document cannot move to Ready for Review until the question is resolved.</task>

| ID | Question | Recommendation | Owner | Blocks? | Resolution | Date |
|---|---|---|---|---|---|---|
| OQ-01 | {Question} | {Recommendation or blank} | {Who answers} | {Yes / No} | | |

## 15. Decisions Log

<task>One row per decision. List every ID the decision changed. The matching Revision History row lists the same IDs.</task>

| ID | Decision | Rationale | Decided by | Date | Affected IDs |
|---|---|---|---|---|---|
| DL-01 | {Decision} | {Why} | {Name or role} | {YYYY-MM-DD} | {PR-/US-/NFR-/OQ- IDs} |

## 16. Artifacts

<task>Filled during solutioning and backlog creation. Leave "Pending" until the artifact exists.</task>

- User flow diagrams: {Link or Pending}
- API documentation: {Link or Pending}
- Database schema: {Link or Pending}
- UI/UX mockups: {Link or Pending}
- Test cases: {Link or Pending}
- Work items: {Links or Pending}

## 17. Estimates

<task>Engineering estimates only. Do not estimate on the team's behalf.</task>

| Date | Point estimate | Hours estimate | Source |
|---|---|---|---|
| | | | |

---

## Appendix A: Traceability to BRD

<task>Every BR-ID in scope appears once. The last row lists product requirements with no BRD parent, so reviewers can see what was added.</task>

| BR-ID | Requirement summary | PR- / US- IDs |
|---|---|---|
| BR-{NNN} | {Summary} | {IDs} |
| *(Added: not in BRD)* | | {IDs} |

## Appendix B: Traceability to Source Notes

<task>One row per source document. The last row is mandatory: it names every requirement the author added without a source, so reviewers can see what was inferred.</task>

| Source | Date | PR- / US- / OQ- / DL- IDs |
|---|---|---|
| {Meeting notes or transcript} | {YYYY-MM-DD} | {IDs} |
| *(Added: not in source notes)* | | {IDs} |
