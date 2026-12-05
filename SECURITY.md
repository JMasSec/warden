# Security Policy

<!--
  SECURITY.md: GitHub links this file from the repo's Security tab and shows
  it to anyone who starts a vulnerability report. Keep it short: where to
  report, what to include, and what happens next.
  Only promise response times you can actually keep.
-->

## Supported versions

Warden is pre-release. Only the latest commit on `main` receives security fixes.

## Reporting a vulnerability

**Please don't open a public issue for a security problem.** Issues are public, so they tell attackers about the bug before it's fixed.

Report it privately through GitHub instead:

1. Open the [Security tab](https://github.com/JMasSec/warden/security) of this repository.
2. Click **Report a vulnerability**.
3. Fill in the form. Only the maintainer can see it.

Direct link: <https://github.com/JMasSec/warden/security/advisories/new>

Please include:

- what the vulnerability is and where it is (file, endpoint or feature)
- steps to reproduce it, or a proof of concept
- the impact you think it has

## What happens next

<!-- Your call: pick times you can keep as a one-person project, and change these if needed. -->

- I'll acknowledge your report within **7 days**.
- I'll keep you updated while I work on a fix, and tell you when it's released.
- With your permission, I'll credit you in the security advisory.

## Scope

In scope: the code in this repository.

Out of scope: the intentionally vulnerable lab apps Warden scans, such as OWASP Juice Shop, DVGA and crAPI. Report issues in those to their own projects.
