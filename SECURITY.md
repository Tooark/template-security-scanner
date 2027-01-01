# Security Policy

## Reporting a vulnerability

The Tooark template-security-scanner maintainers take security seriously —
these templates run inside CI/CD pipelines that hold registry credentials and
report webhooks. If you believe you have found a security vulnerability in the
GitLab templates, the validation scripts, the release workflow or the CI/CD
Catalog mirror pipeline, please report it **privately** so we can address it
before public disclosure.

The GitHub Action lives in
[`Tooark/action-security-scanner`](https://github.com/Tooark/action-security-scanner);
report a vulnerability in it there.

### How to report

**Do NOT** open a public GitHub issue for security vulnerabilities.

Instead, use one of the following channels:

1. **Preferred** — GitHub Security Advisories:
   [Report a vulnerability](https://github.com/Tooark/template-security-scanner/security/advisories/new)
2. **Email** — `security@tooark.com` (PGP key available on request)

Please include:

- A description of the vulnerability and its impact
- Steps to reproduce (proof of concept if possible)
- The component version (e.g. `v1.0.0`) and how it is consumed (remote include
  or CI/CD Catalog component)
- The GitLab version, and the runner executor it was reproduced on and whether
  it is shared
- Your name / handle for credit (optional)

### What to expect

| Milestone                            | Target time                                             |
| ------------------------------------ | ------------------------------------------------------- |
| Acknowledgment of report             | Within **72 hours**                                     |
| Initial triage & severity assessment | Within **5 business days**                              |
| Fix and coordinated disclosure plan  | Within **30 days** (may be extended for complex issues) |
| Public advisory (if applicable)      | After a fixed release is published                      |

We follow the principles of
[Coordinated Vulnerability Disclosure (CVD)](https://en.wikipedia.org/wiki/Coordinated_vulnerability_disclosure).

## Supported versions

| Version | Supported |
| ------- | --------- |
| `2.x`   | ✅        |
| `1.x`   | ✅        |
| `< 1.0` | ❌        |

Security fixes land on the newest release of a supported line. The floating
`v2` and `v2.0` tags are force-moved on each release, so a pipeline pinned to
either picks the fix up automatically; a pipeline pinned to an exact patch
must be updated by hand.

## Scope

### In scope

- Command or argument injection reachable from a template input or an
  environment variable this component forwards
- Leaking a secret into the job log, the rendered pipeline configuration, an
  uploaded artifact or a report payload
- Privilege escalation on the runner beyond what the documented options imply
- Tampering with the release process: the floating tags, the catalog mirror's
  push token, or an unpinned third-party action running in this repository's CI

### Out of scope

**Vulnerabilities inside the scanner image.** Trivy, Hadolint, Betterleaks and
the `ark-tools` CLI ship in `ghcr.io/tooark/security-scanner`, built from
[`Tooark/base-images`](https://github.com/Tooark/base-images/tree/main/security-scanner).
Report those there — the private channels are the same.

**Findings the scanner reported in your own project.** A CVE, a Dockerfile
warning or a detected secret in your repository is the tool working, not a
vulnerability in this component.

**Documented behaviour of an option you enabled.** The README's
[Security notes](README.md#-security-notes) spell out the disclosure paths that
configuration can open. These are choices the consumer makes, not defects:

- `betterleaks_redact: "0"` writes detected secrets to the report in
  cleartext. The default is `100`.
- The Betterleaks report carries the plain SHA-256 of each secret, redacted or
  not, unless `BETTERLEAKS_FINGERPRINT_HMAC_KEY` is set.
- Adding `secret` to `trivy_scanners` puts Trivy's secret findings into the
  uploaded artifact, which anyone with read access to the project can download.

If you believe one of these defaults is wrong, or that a documented behaviour
is worse than documented, open an issue — or report it privately if describing
it would itself disclose a live secret.

## Hardening this component already applies

- Inputs reach the job script only as environment variables, never spliced
  into a `script:` line, so a crafted input value cannot become a command.
  `scripts/validate-templates.py` fails CI on a template that breaks this.
- Secrets travel through CI/CD variables rather than inputs, because input
  values are visible in the rendered pipeline configuration.
- `extra_args` is word-split under `set -f`, so a value such as `*` is passed
  literally instead of expanding against the files in the repository.
- Workflow tokens are scoped: `contents: read` for CI, `contents: write` only
  for the release job, `pages: write` only for the Pages job.
- The third-party `actionlint` image is pinned by digest, and Dependabot keeps
  the remaining action references current.
- The job script of every template is run against a stand-in scanner on every
  commit, and linted with ShellCheck.
- The catalog mirror hands its push token to git through a credential helper
  rather than a remote URL, keeping it out of argv and out of git's errors.

## A note on pinning

Each release force-moves `v2` and `v2.0`. Pinning either means code you have
not reviewed runs in your pipeline after the next release. `v2.0.0` is never
moved, but a GitHub tag can in principle be rewritten by anyone with push
access; a remote include pinned to a commit SHA is the only fully immutable
reference.
