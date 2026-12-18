## Summary
Describe the change, motivation, and linked issue or discussion.

## Change classification
- [ ] Bug fix
- [ ] Feature
- [ ] Documentation
- [ ] Tests or tooling
- [ ] Security or privacy
- [ ] AI behavior or financial decision support

## Scope and implementation
- What changed?
- What is deliberately out of scope?
- Which components, APIs, database objects, or integrations are affected?
- Does this introduce migrations, environment variables, or deployment changes? Document safe rollout and rollback.

## Validation evidence
- [ ] I ran relevant checks or documented why they could not run.
- [ ] I tested success, failure, and edge cases with synthetic data.
- [ ] I documented exact commands, results, and any unverified behavior below.

**Commands and results:**

## Financial safety, AI and fairness
- [ ] No autonomous lending approval or denial is introduced without explicitly reviewed human oversight.
- [ ] AI limitations, uncertainty and explanations are addressed where relevant.
- [ ] Fairness and potential disparate impacts were considered where relevant.
- [ ] Claims about lending terms, eligibility, or compliance are reviewed and not overstated.
- [ ] Not applicable, with explanation below.

## Security and privacy
- [ ] No API keys, service-role keys, secrets, real borrower records, or credentials are committed.
- [ ] Authentication, authorization, and least-privilege access are reviewed where affected.
- [ ] Supabase row-level security and data isolation are reviewed if database access changes.
- [ ] Logging, consent, retention, and data minimization are considered where applicable.
- [ ] Sensitive vulnerabilities are handled privately according to SECURITY.md.

## UX and accessibility
- [ ] User-facing changes are explained with sanitized screenshots or examples where helpful.
- [ ] Keyboard access, readable errors, and responsive behavior were considered where applicable.

## Risk, deployment and reviewer notes
State remaining risks, testing gaps, dependencies, rollback instructions, and review requests. Mark any unchecked items as not applicable with justification.

## Contributor confirmation
- [ ] I reviewed CONTRIBUTING.md, LICENSE, and applicable project policies.
- [ ] I have not included confidential or regulated user information.
