# Security Policy

## Supported versions

OpenBar is developed on the `main` branch. The repository does not currently
publish tagged releases, so security fixes are applied to `main` and there are
no separate release branches or backports. Reports should be based on the
latest commit on `main`; older snapshots are not separately supported.

## Scope

In scope:

- The OpenBar source code: `openbar.c`, `config.c`, `fmt.c`, `ipc.c`,
  `widgets.c`, `net.c`, and `openbar.h`.
- Configuration discovery and parsing, widget metric collection, the network
  worker and its IPC protocol, and the `pledge(2)`/`unveil(2)` sandbox
  boundaries.
- The C23 compatibility shim in `compat/`, the build and test scripts in
  `Makefile`, `tests/`, `compat/tests/`, and `scripts/`, and the repository's
  GitHub Actions workflows and security configuration.

Out of scope:

- Vulnerabilities in OpenBSD base components, Xenocara libraries (`libX11`,
  `libXft`, `libXrender`, `fontconfig`, `freetype`), or `libtls`. Report those
  to the upstream OpenBSD or component maintainers.
- Vulnerabilities in third-party GitHub Actions. Report those to the action
  maintainers; if the issue is specific to how this repository uses an action,
  report it here privately as well.
- Modified builds, unsupported operating systems, local configuration files,
  or vulnerabilities that require an already-compromised host or X11 session.

## Reporting a vulnerability

Use [GitHub Private Vulnerability Reporting](https://github.com/daviduhden/openbar/security/advisories/new)
to report security vulnerabilities privately. Private vulnerability reporting
is enabled for this repository and is the preferred channel.

Do not open a public issue, pull request, discussion, or comment with
vulnerability details. If you cannot use the private reporting form, open a
minimal public issue asking for a private contact channel without including
any vulnerability details.

A useful report includes:

- A summary of the vulnerability and its potential impact.
- The affected component, file, function, commit, or configuration directive.
- The OpenBSD version and architecture, and any relevant X11, font, widget, or
  environment settings.
- Steps to reproduce the issue, including a minimal configuration or proof of
  concept when possible.
- Any known workaround or suggested fix.
- Whether AI tools were used to find or write up the report, if you wish to
  disclose that.

Do not include live credentials, private keys, personal data, or details of
third-party systems in a report. Test only against systems you own or are
authorized to test.

## Coordinated disclosure

Reports are handled privately through GitHub Security Advisories. The
maintainers will review the report, may ask the reporter for clarification,
and will work on validation and a fix in a private advisory or temporary
private fork. A public advisory is published after a fix is prepared or when
the maintainers decide on a coordinated disclosure date.

Please keep vulnerability details private until a fix or advisory is
published, or until a disclosure date is agreed with the maintainers. Response
and remediation timing depends on severity, maintainer availability, and the
complexity of the fix; this policy does not promise a fixed response deadline
or a security bounty.

## Security advisories

Maintainers manage reports through GitHub Security Advisories: accepting or
declining a report, collaborating privately on a fix, identifying affected and
fixed commits or versions, and publishing the advisory with credits when the
reporter agrees.

When appropriate, maintainers can request a CVE identification number through
the GitHub Security Advisory interface. CVE requests are made only with
maintainer authorization. Published advisories are listed at:

<https://github.com/daviduhden/openbar/security/advisories>

The repository currently has no tagged releases or separate changelog. Until
a release process exists, advisories should identify affected and fixed
commits on `main`; if tagged releases or a changelog are introduced later,
advisories and changelog entries must stay consistent.

## External dependencies

OpenBar depends on the OpenBSD base system, Xenocara libraries, and `libtls`,
which are supplied by OpenBSD rather than vendored in this repository. Their
security is maintained upstream. The repository vendors only the small
`compat/stdckdint.h` compatibility shim, which is maintained as part of this
project.

GitHub Actions used by the repository are pinned to full commit SHAs and
monitored for updates through Dependabot version updates and Dependency
Review. There are no package manifests, vendored package dependencies, or
runtime package managers in this repository.

## Automated security features

The repository uses GitHub's native security features:

- CodeQL default setup for C/C++ and GitHub Actions, with code scanning
  results visible under the repository's Security and quality tab.
- Dependabot alerts and Dependabot security updates, plus version updates
  configured in `.github/dependabot.yml`.
- Secret scanning and push protection for credentials.
- GitHub Private Vulnerability Reporting and repository security advisories.
- Dependency graph, dependency review on pull requests, and the dependency
  graph SPDX SBOM export.
- OpenSSF Scorecard results uploaded to code scanning.

Maintainer procedures and repository settings that require GitHub
administrative changes are documented in
[docs/github-security.md](../docs/github-security.md).
