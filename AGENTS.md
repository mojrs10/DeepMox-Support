# AGENTS.md — DeepMox-Support repository instructions

## Scope and applicability

These instructions apply to every person or automated contributor working in this repository, including any AI system, regardless of provider, model, tool, identity, label, schedule, or number of contributors. They do not assume that any particular agent, worker pool, or automation system exists.

This file governs the public support and documentation repository only. It does not grant access to, or authority over, the private application source repository.

## Purpose and mandatory first steps

This is the public support, issue-tracking, and user-facing documentation repository for DeepMox. It is separate from the private application source repository `mojrs10/DeepMox`.

Before acting:

1. Read this file completely.
2. Read the relevant repository guidance: `README.md`, `CONTRIBUTING.md`, and `SECURITY.md`.
3. Inspect the applicable issue form or support document before changing its workflow or wording.
4. Check the live branch HEAD and the current contents/blob SHA of each file before editing.
5. Inspect any more-specific `AGENTS.md` files that apply to the target files.

## Repository boundaries

- Use only the two project repositories: `mojrs10/DeepMox` for private application source and `mojrs10/DeepMox-Support` for public support and documentation.
- Do not place application source code, private development notes, internal CI details, internal automation or agent instructions, unpublished release information, or secrets in this public repository.
- Application code changes belong only in the private `mojrs10/DeepMox` repository and must follow its root `AGENTS.md`.
- Use the repository's established branch and contribution workflow. Do not force-push, rewrite shared history, or merge a PR without explicit maintainer approval.

## Public information and privacy

- Assume every Issue, Discussion, comment, attachment, and committed file is publicly readable.
- Never publish passwords, Proxmox API tokens, cookies, session identifiers, private keys, recovery codes, personal data, customer data, private hostnames/IPs, network diagrams, or unredacted infrastructure details.
- When helping a reporter, ask them to redact sensitive values and provide only the minimum sanitized evidence needed to reproduce the issue.
- Do not copy diagnostic output or screenshots into public issues before checking that they contain no secrets, identifiers, private infrastructure details, or personal information.
- Do not create a public Issue, Discussion, or PR containing exploit instructions, vulnerability details, proof-of-concept code, or active security incident data.
- Security vulnerabilities must use the private reporting process described in `SECURITY.md`. If private reporting is unavailable, direct the reporter to the private contact channel identified by the maintainer; do not ask them to post details publicly.

## Issue handling

- Search for existing reports before creating or recommending a duplicate.
- Use the matching issue form: bug report, feature request, UI/UX feedback, or question.
- Keep one distinct problem or proposal per issue. Request reproducible steps, affected app version, expected/actual behaviour, and sanitized logs only where relevant.
- Be factual and neutral. Distinguish reporter observations, reproducible evidence, maintainer conclusions, and unresolved hypotheses.
- Do not present an unverified report as a confirmed defect.
- Do not promise delivery dates or imply that an open feature request is approved, scheduled, or committed to a release. An open issue is not automatically planned work.
- Do not close or relabel issues, assign work, or change milestones unless the maintainer has authorized the action or the repository workflow explicitly grants it.
- Do not ask users to test destructive operations on production systems. Recommend disposable test resources and backups where relevant.

## Documentation quality

- Keep public documentation consistent with the currently published app behaviour; verify the relevant release/source information before making version-specific claims.
- Do not disclose private roadmap items, implementation details, internal infrastructure, unpublished changes, or private repository content.
- Link to the private source repository only where the information is already intentionally public and useful to the support user.
- Preserve the repository's existing contribution, issue template, and security-reporting workflows. Avoid duplicating or contradicting `README.md`, `CONTRIBUTING.md`, `SECURITY.md`, and `docs/`.

## Safe completion

Before committing, review the complete diff for secrets, personal data, private infrastructure details, unsupported claims, and accidental application source. Make only the approved, relevant changes. Report the exact branch, commit SHA, changed paths, and checks actually performed.
