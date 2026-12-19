# Contributing

All contributions are welcome, including those created or assisted by artificial intelligence (AI).

**The use of AI is explicitly permitted**, without any requirement to disclose its use.

All changes must be appropriately tested and verified before submission, regardless of whether they were produced manually or with AI assistance.

Contributors are responsible for ensuring that their changes work as intended and do not introduce regressions.

## Reporting security issues

Do not report security vulnerabilities through public issues, pull requests, or discussions. Use [GitHub Private Vulnerability Reporting](https://github.com/daviduhden/openbar/security/advisories/new) to report vulnerabilities privately. See [`.github/SECURITY.md`](.github/SECURITY.md) for the supported scope, information to include in a report, and coordinated disclosure policy.

## Secrets and credentials

Never commit credentials, tokens, private keys, or local configuration files containing secrets. Use GitHub Actions secrets, environment secrets, or OpenID Connect instead of committed values, and see [`docs/github-security.md`](docs/github-security.md) for the repository's secret-handling and security automation procedures.
