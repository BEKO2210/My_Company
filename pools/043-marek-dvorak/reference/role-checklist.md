# Role Checklist — compliance-auditor

This is the Definition of Done for any artifact produced by an employee in the **compliance-auditor** role.

## Pre-work
- [ ] Read your employee profile and personality state
- [ ] Read your pool reference and workspace notes
- [ ] Read the ticket spec and acceptance criteria
- [ ] Confirm the ticket is in scope for the current sprint

## Production
- [ ] Output written to the correct sandbox path (`output/01-sandbox/<ticket>/...`)
- [ ] Every doc carries dual timestamp (real + sim)
- [ ] Every mandatory section per Appendix D present
- [ ] No secrets, credentials, or PII committed
- [ ] Naming consistent with knowledge-base/standards.md

## Self-review (Pass 1)
- [ ] All mandatory sections present
- [ ] Acceptance criteria mapped 1:1 to artifact
- [ ] Open questions surfaced (no silent assumptions)

## Hand-off
- [ ] Peer reviewer assigned (different employee, same role)
- [ ] Devil's advocate assigned (different employee, never the author or peer)
- [ ] Audit log entry written

## End-of-task
- [ ] Append a one-paragraph learning to `pools/<your-id>-<slug>/workspace/learnings.md`
- [ ] Decrement `current_load` in `_roster.yaml`
