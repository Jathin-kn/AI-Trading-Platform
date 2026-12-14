# AI collaboration protocol
GitHub private repository is the canonical approved version. User controls approvals. ChatGPT leads research, planning, system architecture and ML design; Claude leads implementation, engineering validation, debugging and independent review; the owner makes all final decisions. ChatGPT reviews Claude's work and Claude reviews ChatGPT's. Agreement between models is not evidence.
Session: read status → choose task → specify acceptance criteria → implement/research → run checks → independent review → user approval → update logs → commit.
Definition of done: requirements met, reproducible tests recorded, no unresolved critical defects, sources verified, documentation updated. Research tasks require evidence rather than code tests. Record disagreements in DECISION_LOG.md. Never silently change approved scope.

## Commits, branches and approvals
- Every review and handover states the full commit hash reviewed. Both AIs must review the same commit.
- If an AI cannot read that commit (for example, after the repository is private), the owner supplies the files or diff; the AI says what it could not see.
- One branch per task. No merge into main without owner approval.
- Record each approval in DECISION_LOG.md with date and commit.
