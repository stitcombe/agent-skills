# Review Checklist

Run this on every draft and every refinement before handing the document back. Report each finding to the user with the ID or section it concerns. Do not fix scope, resolve conflicts or fill unknowns to clear a finding; those are the user's calls.

## Structure

- [ ] Every template section is present, or its removal is noted in the Revision History with a reason. (SRD: optional sections may be dropped silently for a companion document.)
- [ ] No `<task>` lines or `{placeholder}` tokens remain.
- [ ] Metadata table complete: ID, version, status, date, owner, initiative, sources.
- [ ] Status is Draft (new) or unchanged (refine). The skill never sets Approved, Pending Sign-Off or a sign-off date.
- [ ] Document refined after an approved version (Status `Approved`, or any filled approvals): version bumped, Revision History row written, Approvals "Version under approval" updated, Approvals decisions and dates cleared, user told that Status needs a human reset.
- [ ] BRD: §14 has no open question when the user intends to move to `Pending Sign-Off`. Report each open one.
- [ ] Approvals block (all three templates) has roles, a version under approval, and blank names, decisions, dates and evidence.
- [ ] Revision History has a row for this version listing every affected ID.

## Requirements

- [ ] Every requirement is one testable statement with MUST, SHOULD or MAY.
- [ ] No SHALL, WILL, "needs to", "has to", "never" in requirement text.
- [ ] No requirement text contains an explanation, example or rationale. Those live outside the table.
- [ ] No requirement exists only in an appendix or in prose.
- [ ] Every ID is unique. No ID was renumbered or reused versus the prior version.
- [ ] Withdrawn IDs are still present and marked, or listed as withdrawn in the Revision History and a DL row.
- [ ] Every cross-reference points at an ID that exists.
- [ ] Defaults, names and enumerations match the source verbatim.

## Traceability

- [ ] Every requirement has a source (US-, BR-, DL-, or a named source note), or appears in the "Added: not in source notes" row.
- [ ] Every Key Decision and Action Item in the source notes is represented (requirement, dependency, ISS, OQ or DL).
- [ ] PRD: every BR-ID in scope appears in Appendix A.
- [ ] BRD: every §12 Compliance row answered Yes maps to a `Compliance` BR row.
- [ ] SRD: every driver cited in a requirement appears in Table 6.1 (when §6 is present).

## Decisions and questions

- [ ] Every conflict between sources is an ISS row with both positions and a recommendation.
- [ ] Every unanswered question is an OQ row with a decision owner.
- [ ] No ISS or OQ was silently resolved in requirement text.
- [ ] Every ISS/OQ marked decided has a matching DL row, and the DL row lists the requirement IDs that changed.
- [ ] Items with "Blocks handoff? = Yes" are listed in the handback summary.

## Verification (SRD) and acceptance (PRD)

- [ ] Every §7 and §8 family appears in §9 with a method.
- [ ] Every "automated conformance test" method cites AC-IDs that exist.
- [ ] Every validation rule has a negative-path scenario.
- [ ] PRD: every PR- row has an acceptance signal.

## Pending sections

- [ ] PRD §7 Technical Specifications, §16 Artifacts, §17 Estimates contain only "Pending" or content with a cited source. No invented technology, estimate or artifact.
- [ ] SRD §9 Owner and Evidence location are "TBD" where unknown, not guessed.

## Compliance and data

- [ ] No PHI or PII anywhere: no patient or customer identifiers, account numbers, names paired with health data, real credentials, secrets or tokens.
- [ ] PRD §12 grid fully answered; every Yes maps to an ID.
- [ ] People's names appear only in Approvals, Dependencies owners, Decision owners and Revision History. Requirement text uses roles and teams.

## Handback summary

Report, in this order:

1. Path and version.
2. Counts: requirements (functional, NFR), user stories (PRD), ISS, OQ, DL, AC.
3. Items with "Blocks handoff? = Yes" or "Blocks? = Yes", each with its owner.
4. "Added: not in source notes" IDs, so the user can confirm or strike them.
5. Checklist findings not resolved, each with its ID or section.
