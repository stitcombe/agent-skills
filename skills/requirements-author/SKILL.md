---
name: requirements-author
description: >
  Use when the user wants a Business Requirements Document (BRD), Product Requirements Document (PRD)
  or System Requirements Document (SRD) drafted or refined from discovery context: meeting transcripts,
  meeting notes, alignment threads, working notes, bullet requirements, as-built notes, or an existing
  BRD/PRD/SRD. Trigger on "BRD", "PRD", "SRD", "SRS", "requirements doc", "business requirements",
  "write up the requirements", "turn these notes into requirements", "spec this out for Engineering",
  "update the SRD with today's decisions", "refine the PRD", or when the user pastes notes or a
  transcript and asks for requirements without naming a type.
metadata:
  author: Stephen Titcombe
  author-url: https://stitcom.be
  version: 0.1.0
  last-updated: 2026-12-01
  changelog: CHANGELOG.md
  mcp-server:
    - atlassian-mcp (optional: read Confluence pages and Jira issues as sources; publish PRDs to Confluence)
---

# Requirements Author

Drafts and refines three document types from discovery context, using the templates in `assets/`:

| Type | Audience | Purpose | Template |
|---|---|---|---|
| **BRD** | Business sponsor, stakeholders, compliance | Formal business requirements with named sign-off. Frozen once Approved. The upstream source of BR-IDs. | `assets/template-brd.md` |
| **PRD** | Product, leadership, EA | Translate a business need into product goals, user stories, product requirements and success metrics. Traces to BRD IDs. | `assets/template-prd.md` |
| **SRD** | An implementing team (Engineering, Platform, Operations) | Hand off testable MUST/SHOULD/MAY requirements with verification, decisions required and conformance scenarios. | `assets/template-srd.md` |

The templates are opinionated. The opinions that matter most: every requirement has a stable ID and a cited source; conflicts between sources become ISS items, not silent choices; decisions are logged with the IDs they changed; approvals are never written by the skill.

Read `references/requirement-writing.md` before writing any requirement row. Read `references/context-ingestion.md` before mining a transcript or notes. Run `references/review-checklist.md` before every handback.

---

## Phase 0 — Detect mode

Decide from the user's message and the files they name:

- **New draft:** no existing BRD/PRD/SRD for this scope. Go to Phase 1.
- **Refine:** an existing BRD/PRD/SRD is named or is the obvious target (same scope, same initiative). Read it fully first. Go to Phase 1, then Phase 4 instead of Phase 3.

If the user names a BRD, read it. BR-IDs are the upstream trace for a PRD.

## Phase 1 — Ingest context into a source ledger

Read every source the user provides or names. When a source is a Confluence page or a Jira issue and the Atlassian MCP is available, fetch it through the MCP rather than asking for a paste. Build the ledger in the scratchpad as described in `references/context-ingestion.md`: one row per candidate with Kind, Source, Verbatim and Confidence (Stated / Implied / Added).

Do not start drafting before the ledger exists. The ledger is what makes traceability and the "Added: not in source notes" row honest.

Stop and warn if a source contains real PHI or PII (patient or customer identifiers, account numbers, names paired with health data, credentials, secrets). Do not echo it. Requirements never need it.

## Phase 2 — Recommend the format and get approval

Always run this step, even when the user named a type. Recommend BRD, PRD or SRD from the ledger, give the rationale, and wait for the user's approval before drafting.

Signals that point to a **BRD**:

- The ledger holds a business problem, business objectives, stakeholders, current and future state, or success criteria, and no product shape yet.
- A sponsor or stakeholders must formally sign off before product definition starts.
- The scope is an initiative, not a capability.
- No BRD exists for the initiative and the user is asking for "requirements" at the start of discovery.

Signals that point to a **PRD**:

- The audience is product, leadership or EA, or the output goes to Confluence.
- The ledger holds personas, user stories, business goals, success metrics, or a BRD to trace to.
- The scope is a capability or module, not a system behavior.
- Technical choices are not yet made.

Signals that point to an **SRD**:

- A named implementing team will build from it.
- The ledger holds attribute lists, defaults, data types, validation rules, environments, components.
- The sources are working notes, as-built notes, configuration guides, or a design session.
- The requirements must be verified by tests or pipeline evidence.

Signals that point to a **companion SRD** (SRD with the optional sections dropped): the sources extend an existing SRD and the scope is one concern.

Present the recommendation with AskUserQuestion. Offer the recommended type first, the other types after it, and a short companion variant where it applies. Give one or two sentences of rationale per option. If the user named a type and the signals point the other way, say so and still offer both. Do not draft until the user picks.

## Phase 3 — Draft (new document)

1. **Target path.** Follow the location rule:
   - Inside a git repository: `<repo root>/requirements/<slug>-brd.md`, `<slug>-prd.md` or `<slug>-srd.md`. Create `requirements/` if it is missing.
   - Not in a repository (Claude chat, Cowork): the project root directory.
   Confirm the slug with the user when it is not obvious.
2. **Copy the template** from `assets/` to the target path. Fill the header. Version `0.1`. Status `Draft`. Document ID `<INIT>-BRD-NNN`, `<INIT>-PRD-NNN` or `<INIT>-SRD-NNN`. Ask for the initiative code and the next number when unknown.
3. **Fill sections from the ledger.** Follow `references/requirement-writing.md`:
   - Assign ID families. Append new IDs at the end of their family.
   - Copy defaults, names and enumerations verbatim, in backticks.
   - Every requirement cites its source. Candidates with Confidence = Added go in the "Added: not in source notes" row, or are dropped.
   - Every Conflict row becomes an ISS item with both positions and a recommendation. Every unanswered question becomes an OQ item with an owner.
   - Fill §9 Verification (SRD) for every requirement family, and Appendix A conformance scenarios for every MUST verified by automated test. Owner and Evidence location are `TBD` when unknown.
   - PRD: §7 Technical Specifications, §16 Artifacts and §17 Estimates say "Pending" unless a source supplies them.
   - BRD: one testable MUST/SHOULD/MAY statement per `BR-NNN` row with Category, Priority and Source. Answer every §12 Compliance row; a Yes maps to a `Compliance` BR row. §14 Open Questions must be empty or converted to Assumptions before the status can move to `Pending Sign-Off`; the skill records that as a finding, it does not move the status.
4. **Leave Approvals blank.** All three templates carry the same Approvals block (version under approval, roles, Evidence column, conditions). The skill fills roles only. Names, decisions, dates and evidence are human entries at the review event; in regulated environments the BRD block is the change-authorization evidence for the applicable frameworks.
5. **Remove every `<task>` line** and `{placeholder}`.
6. Go to Phase 5.

## Phase 4 — Refine (existing document)

1. Read the whole document. Note the current version, every existing ID, and the open ISS/OQ rows.
2. Map each ledger row to the document: a new requirement, a change to an existing requirement, a decision that resolves an ISS/OQ, a new ISS/OQ, a withdrawal, or a new dependency.
3. Apply the changes with these rules, which never bend:
   - Never renumber or reuse an ID. Append new IDs. Mark withdrawn IDs *Withdrawn* with the DL reference.
   - A decision changes four places in the same version: the ISS/OQ row (Decision, Decided), a new DL row with affected IDs, the affected requirement rows, and the Revision History row listing the same IDs.
   - A decision needs a person or meeting behind it. Without one it is a Recommendation on the ISS/OQ, not a DL row.
   - Update every cross-reference and table that the change touches (traceability appendices, Table 6.1, §9, conformance scenarios).
4. Bump the version (0.1 → 0.2 …). Write the Revision History row: what changed, every affected ID, every withdrawn ID.
5. Do not change Status. Do not touch Approvals.
6. **Frozen document rule.** Any document with Status `Approved` is frozen. Any change, including a gap a PRD or TDD turned up, needs a version bump, a Revision History row, and fresh sign-off. On refinement of an approved document: bump the version, write the Revision History row, set "Version under approval" in Approvals to the new version, clear the Decision and Date columns of Approvals so the new version collects its own approvals, and tell the PO that the Status must be reset by a human. Never carry an approval forward to a new version.
7. Go to Phase 5.

## Phase 5 — Gap review

Run every item in `references/review-checklist.md`. Fix structural defects (missing rows, dangling references, leftover placeholders, wording that is not testable). Do not fix scope, resolve conflicts, fill unknowns, or invent owners, estimates or technology to clear a finding. Report those to the PO.

## Phase 6 — Save, log, hand back

1. Save the document at the target path.
2. Hand back in the order the checklist's "Handback summary" gives: path and version; counts; blocking ISS/OQ items with owners; "Added: not in source notes" IDs for the PO to confirm or strike; unresolved checklist findings.

---

## Guardrails

- The skill never sets Status to Approved or Pending Sign-Off, never fills an Approvals row, and never records a sign-off date. These are human acts and compliance evidence.
- No PHI or PII in any document. Data categories only.
- No invented technical design, estimates, owners or evidence locations. Unknowns are `Pending`, `TBD`, or an OQ.
- No silent conflict resolution. Both positions go in an ISS row.
- IDs are permanent. BR-IDs are minted only in a BRD; a PRD or SRD cites them, never creates them.
- Document prose: short sentences, active voice, one requirement per sentence, technical names as written in the source.

## Common mistakes

| Mistake | Fix |
|---|---|
| Drafting before the ledger exists | Build the ledger first. Traceability cannot be reconstructed afterwards. |
| Writing the user's named type without the Phase 2 check | Always recommend and ask. The user may have said "PRD" for an Engineering handoff, or "requirements" when no BRD exists yet. |
| Editing an approved BRD in place | Version bump, Revision History row, sign-off table reset for the new version. Approval never carries forward. |
| Picking one side of a conflict in the requirement text | ISS row with both positions and a recommendation. |
| Renumbering IDs when rows move | Section and table numbers may change. IDs never do. |
| Filling PRD Technical Specifications from general knowledge | "Pending TDD". The solutioning phase fills it. |
| Treating a hedged transcript remark as a requirement | Confidence = Implied. It becomes an OQ or a SHOULD with the source cited. |
| Resolving an OQ because the answer seems obvious | Put the obvious answer in Recommendation. The owner decides. |
| Leaving explanation inside requirement text | Move it to a sentence after the table or an informative appendix. |
