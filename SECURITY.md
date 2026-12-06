# Security Policy

This repository holds the **workshop environment setup scripts**: bash scripts for
macOS and Linux, a PowerShell script for Windows, a shared verification script,
and an agent-facing runbook (`install.md`). The scripts install runtimes, CLI
tools, and desktop apps, and they need `sudo` (macOS/Linux) or an elevated shell
(Windows).

## Supported Versions

The scripts are developed on `main` and have no versioned releases.

| Version | Supported |
|---------|-----------|
| `main` | :white_check_mark: |
| Older commits and forks | :x: |

## Reporting a Vulnerability

**Do not open a public issue for a security problem.** Report it privately:

- **GitHub Security Advisory (preferred)**:
  [Report a vulnerability](https://github.com/5throck/setup/security/advisories/new)
- **Fallback**: contact [@5throck](https://github.com/5throck) privately on GitHub.

Never include tokens, passwords, full terminal logs with credentials, or personal
paths in a report. Redact them first.

### What to include

- A description of the issue and its potential impact
- The affected script, flag, or commit
- The operating system and shell where it reproduces
- Reproduction steps or a minimal proof of concept
- Any suggested fix or mitigation

### Response timeline

| Stage | Target |
|-------|--------|
| Acknowledgement | within 48 hours |
| Initial assessment | within 7 days |
| Fix or mitigation | within 30 days for critical issues |

## Scope

In scope:

- Command or argument injection through script arguments, environment variables, or file names
- Privilege escalation beyond the documented `sudo` / Administrator need
- Unsafe temporary-file handling, symlink attacks, or TOCTOU issues in the installers
- Download or execution flaws: an installer fetched over an untrusted channel, executed without the documented on-disk step, or a verification gap the scripts claim to close
- Secret leakage into terminal output, logs, or shell history
- Destructive behavior outside the documented install scope, including unsafe `rm`/`Remove-Item` targets
- Unsafe instructions in `install.md` that could make an AI agent damage a machine or exfiltrate credentials
- Supply-chain risk in the scripts, `setup-common.ts`, `bun.lock`, or the GitHub Actions workflows

Out of scope:

- Vulnerabilities in the tools the scripts install — report them to the upstream project
- Tampering with official vendor installers or vendor infrastructure
- Running a modified fork, or edits a user makes to the scripts
- Expected behavior that requires the documented elevation, such as installing system packages
- Failures caused by an already-compromised machine or a hostile local user

## Disclosure Policy

- Please allow a reasonable window to fix the issue before public disclosure.
- We follow coordinated disclosure and will publish a GitHub Security Advisory once a fix is available.
- We credit reporters in the advisory unless anonymity is requested.

## Safe Harbor

Good-faith security research is welcome. Test only on machines you own or are
authorized to use, and do not disrupt other users. We will not pursue legal
action for research that stays within this policy and uses only the minimum
access needed to demonstrate an issue.

## Repository Security Practices

- Secret scanning, push protection, Dependabot security updates, and CodeQL code scanning are enabled.
- Installers are written to disk before execution, and their SHA-256 is printed for auditability.
- GitHub Actions are pinned and run with least-privilege `permissions`.
