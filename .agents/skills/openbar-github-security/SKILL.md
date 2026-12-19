---
name: openbar-github-security
description: Change or review OpenBar's GitHub security policy, issue reporting links, Dependabot, Dependency Review, CodeQL default setup notes, OpenSSF Scorecard, secret scanning, and security advisory procedures. Use when editing .github/, docs/github-security.md, or repository security settings documentation.
---

# OpenBar GitHub security automation

## When to use this skill

Use this skill for changes to `.github/SECURITY.md`,
`.github/ISSUE_TEMPLATE/config.yml`, `.github/dependabot.yml`, security
workflows under `.github/workflows/`, `docs/github-security.md`,
`.gitignore` security entries, or the GitHub Actions pin table in `AGENTS.md`.
Use `openbar-regression-and-manpages` for host tests, manual pages, and
general documentation drift, and the relevant code skill for changes to
OpenBar's sandbox or networking behavior.

## Required context

Read `.github/SECURITY.md`, `.github/ISSUE_TEMPLATE/config.yml`,
`.github/dependabot.yml`, `.github/workflows/*.yml`, `docs/github-security.md`,
`.gitignore`, `CONTRIBUTING.md`, the security sections of `README.md` and
`DEVELOPMENT.md`, and the pin table in `AGENTS.md` before editing.

## Current repository configuration

| Feature | Configuration location | Notes |
| --- | --- | --- |
| Security policy | `.github/SECURITY.md` | Uses the repository owner/name and the enabled Private Vulnerability Reporting form |
| Private vulnerability reporting links | `.github/ISSUE_TEMPLATE/config.yml`, `CONTRIBUTING.md`, `README.md` | Blank issues remain enabled for ordinary bugs |
| Dependabot alerts and security updates | GitHub repository settings | Not controlled by `dependabot.yml`; already enabled remotely |
| Dependabot version updates | `.github/dependabot.yml` | Only `github-actions` at `/`; minor and patch updates grouped; major updates separate |
| Dependency Review | `.github/workflows/dependency-review.yml` | Pull requests only, read-only token, fails on high/critical vulnerabilities; license checks and external Scorecard lookups disabled; `cache-mode: none` |
| CodeQL | GitHub CodeQL default setup | Remote setting; scans `actions` and `c-cpp` with build mode `none`, default suite, weekly schedule |
| OpenSSF Scorecard | `.github/workflows/scorecard.yml` | Push to `main`, branch protection rule changes, and weekly schedule; default-branch guard; SARIF category `ossf-scorecard`; `publish_results: false`; `cache-mode: none` |
| Agent knowledge validation | `.github/workflows/agent-knowledge-validation.yml` | Manual-only `workflow_dispatch`; top-level `permissions: {}` with job-level contents read; `cache-mode: none` |
| Secret scanning and push protection | GitHub repository settings | Enabled remotely; validity checks require GitHub Secret Protection (Team/Enterprise Cloud) and are unavailable on this user-owned public repository; generic patterns are disabled; no custom patterns needed |
| Dependency graph and SBOM | GitHub repository settings | Public repository; native SPDX export includes only manifest/action dependencies |
| Artifact attestations, OIDC signing, release SBOMs | Not configured | Not applicable until the project publishes build artifacts or releases |

Remote settings are documented, not managed by repository files. Never run
administrative `gh api` mutations as part of a local change unless the user
explicitly asks; update the instructions in `docs/github-security.md` instead.

## Procedure

1. Identify whether the change is local configuration, documentation, a
   workflow change, or a remote administrative recommendation.
2. Check current official GitHub documentation and action release metadata
   before changing a feature or action pin. Do not assume a feature is
   available for all repository types or plans.
3. For a new or changed workflow:
   - Set `permissions: {}` at the top level and grant the minimum job-level
     permissions.
   - Pin every external action to a verified full commit SHA with a trailing
     `# vX.Y.Z` comment, then update the pin table in `AGENTS.md`.
   - Set `cache-mode: none` to block workflow cache access.
   - Set `persist-credentials: false` on checkout.
   - Add reasonable `timeout-minutes` and a useful concurrency group.
   - Avoid `pull_request_target`, untrusted interpolation in `run` scripts,
     and unnecessary secrets.
   - Keep the workflow event triggers narrow, guard default-branch-only jobs,
     and avoid duplicate runs.
4. For security policy or reporting changes, keep
   `.github/SECURITY.md`, `.github/ISSUE_TEMPLATE/config.yml`,
   `CONTRIBUTING.md`, and the security section of `README.md` aligned. Do not
   invent supported release versions, contact addresses, response deadlines,
   bounties, or disclosure guarantees.
5. For Dependabot changes, distinguish alerts, security updates, and version
   updates. Configure only ecosystems with real manifests. Do not add
   artificial manifests or ignore rules that hide security updates.
6. For CodeQL, keep default setup as the active mechanism. Do not add an
   advanced `.github/workflows/codeql.yml` or a CodeQL config while default
   setup is enabled.
7. For advisory, secret handling, SBOM, and administrative procedures, update
   `docs/github-security.md` and keep it consistent with the repository's
   actual remote state. Do not publish advisories, request CVEs, or change
   remote settings from automation.
8. Update the applicable agent instructions and skills as part of the same
   change; this skill owns the GitHub security configuration, so substantive
   changes here should refine it when new reusable knowledge is learned.

## Validation

Local checks that can actually be run on a development host:

```sh
actionlint -ignore 'unexpected key "cache-mode"' .github/workflows/*.yml
yamllint -d relaxed .github/workflows/*.yml .github/dependabot.yml \
  .github/ISSUE_TEMPLATE/config.yml
make test
make check-agent-knowledge
```

`actionlint` 1.7.12 and earlier do not recognize the workflow-level
`cache-mode` key added in September 2026; omit the ignore flag with newer
versions and keep the other findings active. Confirm with `git diff --check`
and inspect `git status` for unintended files. Verify action SHAs from the
official upstream repositories before accepting a Dependabot or manual pin
update.

Local validation cannot prove that a remote GitHub feature is enabled, that a
workflow runs successfully on GitHub, or that SARIF uploads appear in code
scanning. State those items as pending remote validation and do not claim a
real GitHub run was observed unless it was.

## Common problems

- Adding `.github/workflows/codeql.yml` while CodeQL default setup is active.
- Presenting GitHub Secret Protection features such as validity checks as
  available on this user-owned public repository on GitHub Free, or providing
  an administrative enablement command for a feature that may require a paid
  plan.
- Treating `.github/dependabot.yml` as enabling Dependabot alerts or security
  updates, or as proving version updates are active before it merges.
- Enabling Dependency Review license checks without a defined project license
  policy, or using `pull-request` write permissions when no PR comment is
  desired.
- Publishing Scorecard results to an external service by leaving
  `publish_results` at its default when the project wants results only in
  GitHub code scanning.
- Adding package manifests or SBOM claims for OpenBSD base libraries that are
  not managed by a repository package manifest.
- Pinning an action by tag, changing only one occurrence of a pin, or
  forgetting to update the trailing version comment and `AGENTS.md` table.
- Documenting invented email contacts, support windows, release versions, or
  response deadlines in the security policy.
- Moving vulnerability details into a public issue, pull request, commit
  message, or CI log before coordinated disclosure.
- Claiming remote settings or GitHub workflow success based only on local YAML
  linting.

## Maintenance & Continuous Learning

After using this skill to modify the repository, review this skill and the
applicable `AGENTS.md` instructions as part of the task's final synchronization
pass. Update this skill when procedures, tools, configuration, behavior, or
assumptions in its scope change; add reusable implementation knowledge and
correct guidance that proved inaccurate. Keep examples and validation commands
current, and remove obsolete or conflicting guidance. Add only knowledge that
will help future work; do not record one-off execution details or cosmetic
changes. Check referenced paths and commands, then run
`make check-agent-knowledge` (or pass `BASE_REF=<git-ref>` for a CI change range).
The checker verifies structure, changed-file coverage, and local references; a
human semantic review must still confirm relevance. Report synchronization
results and any unresolved limitation in the final summary.

## References

- `.github/SECURITY.md`
- `.github/ISSUE_TEMPLATE/config.yml`
- `.github/dependabot.yml`
- `.github/workflows/dependency-review.yml`
- `.github/workflows/scorecard.yml`
- `.github/workflows/agent-knowledge-validation.yml`
- `docs/github-security.md`
- `.gitignore`
- `CONTRIBUTING.md`
- `README.md`
- `DEVELOPMENT.md`
- `AGENTS.md`
