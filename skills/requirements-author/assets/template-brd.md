# {Initiative Name} — Business Requirements Document (BRD)

> **Authoring instructions** (lines marked `<task>`) are guidance only. Remove every `<task>` line before the document is sent for review.
> Status values: `Draft` → `Ready for Review` → `Pending Sign-Off` → `Approved`. Terminal: `Superseded`, `Rejected`. Only a human sets `Approved`.
> Once `Approved` the document is frozen. Any change, including a gap a PRD or TDD turns up, needs a version bump, a Revision History row and fresh sign-off (Approvals).
> No PHI or PII. Describe data categories ("customer contact details"), never real records, IDs or examples.
> In regulated environments (PHI, PII) the BRD is compliance evidence for the applicable frameworks (for example SOC 2, HITRUST, HIPAA). Sections 12–15 hold the compliance, risk and decision controls.

| | |
|---|---|
| **Document ID** | {INIT}-BRD-{NNN} |
| **Version** | 0.1 |
| **Status** | Draft |
| **Last Updated** | {YYYY-MM-DD} |
| **Author / Owner** | {Name, role, team} |
| **Initiative** | {Initiative name or slug} |
| **Related Docs** | Initiative Brief: {link} · PRD: {link or "None yet"} |
| **Sources** | {Meeting notes, transcripts, working notes this draft was built from, with dates} |
| **Tools Used** | {e.g., Claude Opus 5.5 — or "None"} |
| **Compliance** | {Applicable frameworks, e.g., SOC 2, HITRUST, HIPAA — or "None"} |
| **Source of record** | {Wiki page URL, or "This file"} |

## Approvals

<task>In regulated environments this table is the change-authorization evidence for the applicable frameworks (for example SOC 2 CC8.1). Each approver signs a specific version. If the document changes after sign-off, bump the version, clear Decision and Date, and re-collect approvals. If approval happened outside this document (email, Confluence, Jira), put a link or reference in the Evidence column. The skill fills roles only; names, decisions and dates are human entries.</task>

**Version under approval:** {X.Y}

| Role | Name | Decision | Date | Evidence |
|---|---|---|---|---|
| Product Manager | | {Approved / Approved with conditions / Rejected} | | {Link or reference} |
| Business Owner / Sponsor | | | | |
| Enterprise Architecture | | | | |
| Information Security / Compliance *(required if any §12 row is Yes)* | | | | |

**Conditions of approval (if any):**

- {Condition, owner, due date}

## Revision History

<task>One row per version. Name every BR-, R-, OQ- and DL- ID the change touched. Never delete rows. After approval, every new row means fresh sign-off in Approvals.</task>

| Version | Date | Author | Change |
|---|---|---|---|
| 0.1 | {YYYY-MM-DD} | {Author} | Initial draft from {sources}. |

---

## 1. Executive Summary

<task>2 to 3 short paragraphs. Say what capability this is, why it is needed now, what the MVP or first release covers, and the business outcome it must deliver. A reader who stops here knows what they would approve.</task>

{Summary}

## 2. Business Objectives

<task>Outcome-oriented bullets. Each objective traces to one or more requirements in §11 and is measurable through §7.</task>

- {Objective}

## 3. Scope

### 3.1 In Scope

- {Capability or deliverable}

### 3.2 Out of Scope

<task>Be explicit. Mark deferred items "future consideration" so they are distinguishable from rejected items.</task>

- {Item}. {Future consideration / not planned / owned by another team.}

## 4. Stakeholders

| Role | Name | Department | Responsibilities |
|---|---|---|---|
| Product Manager | {Name} | Product | Vision, roadmap, requirements, SDLC oversight |
| Business Owner / Sponsor | {Name} | {Department} | Business justification, priority, final business approval |
| Enterprise / Solution Architect | {Name} | Enterprise Architecture | Architecture alignment, solution governance, non-functional oversight |
| Software Engineering | {Name} | Software Engineering | Solution design, build, testing, implementation |
| Information Security / Compliance | {Name} | {Department} | Compliance review where PHI, access control or audit scope is affected |
| {Persona / Business User} | {Name or TBD} | {Department} | {Responsibilities} |

## 5. Current State / Problem Statement

The current solution:

- {Pain point, gap or risk}

## 6. Future State Overview

The new solution will:

- {Capability}

## 7. Business Impact / Success Criteria

<task>Every KPI needs a baseline, a target and a time horizon. If no baseline exists yet, write "Baseline post-launch" and name who measures it.</task>

| KPI | Baseline | Target | Measured by |
|---|---|---|---|
| {KPI} | {Value or "Baseline post-launch"} | {Target and time horizon} | {e.g., monitoring dashboard, ops report} |

## 8. Dependencies

- {Team, system, contract or decision this initiative depends on}

## 9. Assumptions

<task>Include assumptions about data classification ("assets contain no PHI"). A false assumption usually forces a scope or compliance change.</task>

- {Assumption}

## 10. Constraints

- {Technical, operational, regulatory or timeline constraint}

## 11. Requirement Grid

<task>ID is BR-NNN, sequential. Never renumber or reuse an ID after review starts; mark retired rows "Withdrawn" in Notes. PRDs and work items trace to these IDs. Category: Functional | Non-Functional | Technical | Compliance. Priority: Must Have | Should Have | Could Have | Won't Have (this release). Source: Product | Stakeholder ({role}) | Feature Set | Compliance | Derived. One testable statement per row with MUST, SHOULD or MAY (RFC 2119). Acceptance detail goes in the last column.</task>

| ID | Category | Requirement | Priority | Source | Notes / Acceptance Criteria |
|---|---|---|---|---|---|
| BR-001 | Functional | The system MUST {behavior}. | Must Have | Product | {How we know it is met} |
| BR-002 | Non-Functional | The system MUST {quality attribute with measurable threshold}. | Must Have | Derived | {How we know it is met} |
| BR-003 | Compliance | The system MUST {access, audit or data-handling control}. | Must Have | Compliance | {How we know it is met} |

## 12. Compliance and Data Handling

<task>Answer every row, even when the answer is "No / N/A". This grid is what an auditor reads to confirm compliance impact was assessed before build. Any "Yes" maps to at least one Compliance requirement in §11.</task>

| Consideration | Applies? | Details / Control | Req. IDs |
|---|---|---|---|
| Stores, processes or transmits PHI | {Yes / No} | {Data categories involved; minimum-necessary justification} | {BR-NNN} |
| Stores, processes or transmits PII (non-PHI) | {Yes / No} | {Data categories involved} | {BR-NNN} |
| Changes authentication or authorization | {Yes / No} | {Roles, permissions, tenant boundaries affected} | {BR-NNN} |
| Requires audit logging of user or system actions | {Yes / No} | {Actions logged; retention} | {BR-NNN} |
| Affects multi-tenant isolation | {Yes / No} | {Tenant-scoping rules} | {BR-NNN} |
| Exposes or changes an external / client-facing API | {Yes / No} | {API standards review required} | {BR-NNN} |
| New third-party vendor or data flow | {Yes / No} | {Vendor risk review and data agreement status (e.g., BAA, DPA)} | {BR-NNN} |
| Regulatory framework or program impact | {Yes / No} | {Framework or program and obligation} | {BR-NNN} |

## 13. Risks

| ID | Risk | Likelihood | Impact | Mitigation | Owner |
|---|---|---|---|---|---|
| R-01 | {Risk} | {Low / Med / High} | {Low / Med / High} | {Mitigation} | {Name or role} |

## 14. Open Questions

<task>A question nobody has answered yet. Give a recommendation when one is defensible. "Blocks?" means the document cannot move to Pending Sign-Off until the question is resolved or converted to an Assumption in §9.</task>

| ID | Question | Recommendation | Owner | Blocks? | Resolution | Date |
|---|---|---|---|---|---|---|
| OQ-01 | {Question} | {Recommendation or blank} | {Who answers} | {Yes / No} | | |

## 15. Decisions Log

<task>One row per decision. List every ID the decision changed. The matching Revision History row lists the same IDs.</task>

| ID | Decision | Rationale | Decided by | Date | Affected IDs |
|---|---|---|---|---|---|
| DL-01 | {Decision} | {Why} | {Name or role} | {YYYY-MM-DD} | {BR-/R-/OQ- IDs} |

---

## Appendix A: Traceability to Source Notes

<task>One row per source document. The last row is mandatory: it names every requirement the author added without a source, so reviewers can see what was inferred.</task>

| Source | Date | BR- / OQ- / DL- IDs |
|---|---|---|
| {Meeting notes or transcript} | {YYYY-MM-DD} | {IDs} |
| *(Added: not in source notes)* | | {IDs} |
