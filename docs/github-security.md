# GitHub security automation

This document records how OpenBar uses GitHub's native security features,
which parts live in versioned repository files, and which settings require a
repository administrator to change them in GitHub. Remote settings must not be
changed automatically by agents or local scripts; the `gh` commands below are
maintainer instructions to run deliberately when appropriate.

The user-facing reporting policy is in `.github/SECURITY.md`.

## Repository-managed configuration

| Path | Purpose |
| --- | --- |
| `.github/SECURITY.md` | Private vulnerability reporting, scope, coordinated disclosure, and advisory policy |
| `.github/ISSUE_TEMPLATE/config.yml` | Redirects security reports to Private Vulnerability Reporting while keeping blank issues enabled for ordinary bugs |
| `.github/dependabot.yml` | Dependabot version updates for the `github-actions` ecosystem, grouped for minor and patch updates |
| `.github/workflows/dependency-review.yml` | Reviews dependency changes in pull requests for high and critical vulnerabilities without imposing a license policy |
| `.github/workflows/scorecard.yml` | Runs OpenSSF Scorecard on pushes to `main` and weekly, uploading SARIF to code scanning under the `ossf-scorecard` category |
| `.github/workflows/agent-knowledge-validation.yml` | Manual agent-knowledge validation workflow |
| `.gitignore` | Prevents local build, test, and analyzer outputs from being committed accidentally |

CodeQL is not configured by a workflow file. The repository uses CodeQL
default setup managed in GitHub, currently covering `actions` and `c-cpp` with
the `none` build mode, the default query suite, a remote threat model, and a
weekly schedule. Do not add an advanced `.github/workflows/codeql.yml` while
default setup is active: switching to default setup disables an advanced
workflow and blocks conflicting CodeQL uploads. If advanced setup is ever
needed, disable default setup first and document the change here.

## Current GitHub settings and administrative actions

The following settings were read with repository administrator access. They
are not changed by repository files.

Already enabled:

- Private vulnerability reporting, secret scanning, and secret scanning push
  protection.
- Dependabot alerts (`GET /repos/daviduhden/openbar/vulnerability-alerts`
  returned `204`) and Dependabot security updates.
- Dependency graph and SPDX SBOM export.
- CodeQL default setup for `actions` and `c-cpp`.
- GitHub Actions and fork pull-request approval for first-time contributors.

Pending repository-side changes after merge:

- Dependabot version updates from `.github/dependabot.yml`.
- Dependency Review checks on pull requests.
- OpenSSF Scorecard runs and SARIF upload to code scanning.

Recommended administrative hardening:

1. Change the default `GITHUB_TOKEN` permission from write to read and stop
   workflows from approving pull requests. Every workflow in this repository
   declares its own minimal permissions.

   ```sh
   gh api --method PUT repos/daviduhden/openbar/actions/permissions/workflow \
     -f default_workflow_permissions=read \
     -F can_approve_pull_request_reviews=false
   ```

2. Require actions to be pinned to full commit SHAs. Keep `allowed_actions`
   at its current value (`all`); restricting actions to an allowlist would
   require maintaining entries for GitHub-owned and OpenSSF actions.

   ```sh
   gh api --method PUT repos/daviduhden/openbar/actions/permissions \
     -F enabled=true \
     -f allowed_actions=all \
     -F sha_pinning_required=true
   ```

3. Require approval before workflows run for all external contributors on fork
   pull requests. The current policy only requires approval for first-time
   contributors.

   ```sh
   gh api --method PUT repos/daviduhden/openbar/actions/permissions/fork-pr-contributor-approval \
     -f approval_policy=all_external_contributors
   ```

4. Enable secret scanning validity checks. GitHub currently exposes this
   setting in the repository UI under **Settings > Security and quality >
   Advanced Security > Secret Protection > Validity checks**. Validity checks
   prioritize active credentials, but they may send detected credentials to
   the issuing provider to check whether they are still valid.

5. Optionally enable non-provider secret patterns if generic secret detection
   is wanted. This can increase false positives; there are no repository-specific
   custom patterns because OpenBar does not define a custom credential format.

   ```sh
   gh api --method PATCH repos/daviduhden/openbar --input - <<'JSON'
   {
     "security_and_analysis": {
       "secret_scanning_non_provider_patterns": {
         "status": "enabled"
       }
     }
   }
   JSON
   ```

6. Protect the default branch with a repository ruleset that blocks deletion
   and force pushes while preserving an administrator bypass for the
   single-maintainer workflow. In the payload below, `actor_id` 5 is the
   built-in repository admin role. The maintainer can still edit or disable
   the ruleset if an exceptional operation is required. Do not require
   approving reviews while there is one maintainer, because self-approval is
   not possible. Required status checks and code scanning merge protection can
   be added later after the workflows have run and their check names are
   confirmed.

   ```sh
   gh api --method POST repos/daviduhden/openbar/rulesets --input - <<'JSON'
   {
     "name": "Protect main",
     "target": "branch",
     "enforcement": "active",
     "conditions": {
       "ref_name": {
         "include": ["~DEFAULT_BRANCH"],
         "exclude": []
       }
     },
     "rules": [
       {"type": "deletion"},
       {"type": "non_fast_forward"}
     ],
     "bypass_actors": [
       {
         "actor_type": "RepositoryRole",
         "actor_id": 5,
         "bypass_mode": "always"
       }
     ]
   }
   JSON
   ```

   Verify the ruleset with `gh ruleset list` and
   `gh ruleset check --default`. Add tag protection rules only when the project
   introduces a release tagging convention, and add protected deployment
   environments with required reviewers only when a release workflow needs
   them.

## Dependabot

The three Dependabot features are separate:

- **Dependabot alerts** monitor the dependency graph for known vulnerabilities
  and are enabled in repository settings.
- **Dependabot security updates** open pull requests with minimal fixes for
  alert-triggering dependencies and are enabled in repository settings.
- **Dependabot version updates** are controlled by `.github/dependabot.yml`,
  take effect after the file is merged to the default branch, and open routine
  dependency update pull requests.

The only supported ecosystem present is `github-actions`, at directory `/`,
which covers workflow files under `.github/workflows/`. There are no npm,
Docker, Cargo, Go, pip, Maven, or other package manifests. The C build depends
on OpenBSD base and Xenocara libraries rather than a package manifest.

GitHub documents that Dependabot alerts for GitHub Actions apply to semantic
version references and do not create alerts for actions pinned to commit SHAs.
The repository keeps full-SHA pins for immutable action references, so
Dependabot version updates, Dependency Review, and OpenSSF Scorecard are the
primary update and review mechanisms. Dependabot updates pinned actions and
the version comment on the same `uses:` line; keep that comment accurate and
update the pinned action table in `AGENTS.md` when changing pins manually.
Minor and patch updates are grouped into one pull request; major updates stay
separate so incompatible changes are reviewed individually. No existing
repository label is specific to dependency updates, so none is configured.

## Security advisories and private vulnerability handling

Maintainer procedure:

1. Triage new Private Vulnerability Reporting submissions in **Security and
   quality > Advisories**. The built-in reporting form collects a summary,
   details, proof of concept, and impact statement; no custom
   `VULNERABILITY_REPORT.yml` is required. Ask for missing reproduction
   details through the private advisory conversation; never move the
   discussion to a public issue.
2. Accept the report as a draft advisory when it is a valid vulnerability, or
   close it with a private explanation when it is not. Keep sensitive details
   in confidential comments when other maintainers have write access.
3. Fix the issue in a temporary private fork from the draft advisory, or in a
   private branch that is not referenced from public commits. Use neutral
   commit and branch messages that do not disclose the vulnerability. Run the
   normal host tests and, where applicable, OpenBSD/X11 verification before
   publishing.
4. Identify the affected and fixed commits, versions, or release tags. Add a
   fixed version to the advisory before publishing whenever possible. The
   project currently has no tagged releases or changelog; reference commits on
   `main` until releases exist, and update any future changelog in the same
   change as the advisory.
5. Request a CVE through the GitHub advisory interface only when authorized by
   the maintainer and appropriate for the issue. Do not request a CVE or
   publish an advisory without explicit maintainer approval.
6. Publish the advisory after the fix is available or on an agreed coordinated
   disclosure date. Publishing deletes the temporary private fork. Verify the
   advisory appears in the repository's published advisories and, when
   applicable, in the GitHub Advisory Database.

Keep vulnerability details out of public issues, pull requests, commit
messages, CI logs, artifacts, and documentation until publication. CI
workflows in this repository do not use repository secrets and must not be
given secrets to debug a security report.

## Secret scanning and exposed credentials

Secret scanning and push protection are enabled for the repository. If a
credential is exposed:

1. Revoke or rotate the credential with the issuing provider first. Removing
   it from Git history does not make a leaked credential safe.
2. Remove the secret from the working tree and replace it with an environment
   variable, a GitHub Actions secret, or an OIDC-based short-lived credential.
3. Do not rewrite Git history or dismiss alerts automatically. Coordinate any
   history cleanup and alert resolution explicitly.
4. Push protection blocks new commits containing recognized secrets. Bypasses
   should be rare, documented, and limited to non-secret false positives.

No workflow currently uses secrets. Future workflows must use GitHub Actions
secrets or environment secrets rather than committed values, request only the
permissions they need, disable credential persistence when checking out code,
and avoid printing sensitive values. `.gitignore` excludes local build, test,
and analyzer outputs from accidental commits.

## GitHub Actions hardening

- Every external action is pinned to a full-length commit SHA with a trailing
  version comment. The current pins are listed in `AGENTS.md`; verify a release
  SHA from the action's official repository before updating a pin.
- Workflows declare explicit permissions. New workflows should start with
  `permissions: {}` at the top level and grant only the permissions required
  by each job.
- Checkout steps set `persist-credentials: false`.
- Workflows set `timeout-minutes` and concurrency groups where runs can
  overlap.
- Do not use `pull_request_target` or run untrusted pull-request code with
  write tokens or secrets. Pull-request workflows in this repository use
  `pull_request` with read-only permissions.
- The Scorecard workflow sets `cache-mode: none` to block workflow cache access.
- Dependabot pull requests modify pinned workflows, so review their diffs
  before merging.

## Code scanning, SARIF, and supply chain

CodeQL default setup scans the C/C++ sources and GitHub Actions workflows. It
runs in GitHub with the `none` build mode, so it does not require the OpenBSD
toolchain on the runner. Host tests and OpenBSD builds remain local or manual;
C code analyzed by CodeQL is not host-tested by the scan.

OpenSSF Scorecard uploads SARIF to code scanning with the independent category
`ossf-scorecard`. Results stay in GitHub code scanning because
`publish_results: false`; no OIDC token or external Scorecard API publication
is used. Dependency Review runs on pull requests and fails only on high or
critical vulnerabilities by default, with license checking disabled because
the project has not defined a license policy.

The dependency graph and its SPDX 2.3 SBOM export are available from GitHub
(`gh api repos/daviduhden/openbar/dependency-graph/sbom`). The SBOM currently
describes the repository and the pinned GitHub Actions dependencies; it does
not include OpenBSD system libraries because they are outside a package
manifest ecosystem. Do not add artificial manifests or a custom SBOM that
claims inaccurate C dependencies.

Artifact attestations, build provenance, OIDC publishing, checksums, and
reproducible-build verification are not applicable while the project
publishes only source code and has no release artifact pipeline. If GitHub
Releases or binary artifacts are added later, use GitHub Artifact Attestations
and short-lived OIDC credentials in the release workflow, publish SHA-256
checksums, and document the verification command for users.

## Local validation

Run the host test suite and agent-knowledge checker after changes:

```sh
make test
make check-agent-knowledge
```

Validate workflow and YAML configuration with the available linters:

```sh
actionlint .github/workflows/*.yml
yamllint -d relaxed .github/workflows/*.yml .github/dependabot.yml \
  .github/ISSUE_TEMPLATE/config.yml
```

The relaxed `yamllint` preset still reports line-length warnings for long
`uses:` lines and GitHub's `on:` key; those warnings do not fail validation.

Older `actionlint` releases (1.7.12 and earlier) do not recognize the workflow
`cache-mode` key added to GitHub Actions in September 2026. With those
versions, verify the rest of the workflows with:

```sh
actionlint -ignore 'unexpected key "cache-mode"' .github/workflows/*.yml
```

Workflow YAML validation and `actionlint` do not prove that GitHub enables a
feature remotely or that a workflow succeeds. After changes merge, verify
scheduled and event-driven runs in the repository's Actions and Security tabs.
