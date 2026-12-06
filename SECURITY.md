# Security Policy

## Reporting a vulnerability

Report security bugs and vulnerabilities to
**[shain.singh@owasp.org](mailto:shain.singh@owasp.org)** — or use GitHub's
private vulnerability reporting: [Report a vulnerability](https://github.com/trishula-dev/trishula/security/advisories/new).
Never open a public issue for an unreported vulnerability.

Email reports may run encrypted to the OpenPGP keys below. Include a
description of the issue, the steps to reproduce, and the affected version or
commit. The project triages reports within a few days. An accepted issue
receives a fix and a release. Practise responsible disclosure until an
advisory is published.

**Post-quantum certificate — preferred** (RFC 9980 v6: ML-DSA-65+Ed25519 signing · ML-KEM-768+X25519 encryption subkey).

- Fingerprint: `4782E4E6B734FCA0D5DA7EB134089DA2AA306113C755E8290C626905BA1E153E`
- Fetch, verify, then encrypt (the fingerprint comparison after download is
  mandatory: keyserver lookups by email are not authenticated, and
  keys.openpgp.org cannot serve v6 certificates by fingerprint URL at
  all — its by-fingerprint endpoint accepts 40-hex v4 fingerprints only):

  ```
  curl -fsSL https://keys.openpgp.org/vks/v1/by-email/shain.singh@owasp.org -o shain-singh-pq.asc
  sq inspect shain-singh-pq.asc   # fingerprint MUST match 4782E4E6… above
  sq encrypt --for-file shain-singh-pq.asc -o msg.pgp report.txt
  ```

  Do not send reports through clients that auto-fetch keys by email
  without fingerprint verification (e.g. Thunderbird's automatic mode).
  Current v6-9980-aware verifiers: Sequoia (`sq`) and RNP 0.19 prerelease
  (Thunderbird's post-quantum pilot). GnuPG cannot parse v6 certificates
  yet — use the classical key below there.

**Classical fallback** (RSA-4096, verifiable by GnuPG and all current OpenPGP tooling).

- Fingerprint: `9CB1781DC2BB28D37A0155DCAAF8226F3F4C1712`
- Fetch: <https://keys.openpgp.org/vks/v1/by-fingerprint/9CB1781DC2BB28D37A0155DCAAF8226F3F4C1712>

Both keys belong to the same maintainer; the classical key stays active while v6 support rolls out.

## Supported scope

The project is pre-alpha. Nothing deployed from the board carries
production-security status. Reports against the design documents, the eBPF
shield, the detection ladder and the operator are all in scope. A
design-level flaw found before implementation is the cheapest flaw to fix.

## Fail-open disclosure

Trishula is fail-open by default: an unavailable engine degrades to
pass-through rather than an outage. Bypass-by-failure is by design and
documented per policy. The project triages contrary reports as design
discussions, not vulnerabilities.

## Special considerations for this project

Trishula is an **inline enforcement point**: it sits in the request path and
holds kernel-level drop authority by design. Vulnerabilities in it carry high
value by nature. Test with that in mind.

- **Test only what you own.** Deploy against owned or authorised clusters and
  traffic only.
- **eBPF material is sensitive.** Treat kernel-side programs, map contents and
  the verdict records (which describe request flows) as security-relevant
  material. Nothing is committed; never paste real map dumps or verdict
  records into issues or PRs.
- **Policy bypass is a vulnerability class here.** A bug that silently skips
  the ladder verdict chain, forces fail-open beyond the declared
  `failureMode`, or drops verdict-record lines is a security bug, not a
  cosmetic one.

## How this repository maintains security hygiene

**Supply-chain and dependency integrity**

- Dependency Review checks every PR for licence and vulnerability differences
  versus its base
  ([.github/workflows/dependency-review.yml](.github/workflows/dependency-review.yml)).
- OpenSSF Scorecard runs on every change; results publish as a badge and as a
  SARIF code-scanning upload
  ([.github/workflows/scorecards.yml](.github/workflows/scorecards.yml)).
- Dependabot keeps the dependency manifests current; enable alerts in repo
  settings.

**Secret hygiene**

- Secret scanning and push protection are enabled in repo settings; blocked
  pushes carry credentials.
- Local pre-commit runs private-key detection on every change.

**Reproducibility controls**

- All commits carry a GPG or SSH signature. Unsigned commits do not merge.

**Known boundaries, stated plainly**

- The project is pre-alpha. The CI gates prove build health and parity claims,
  not production readiness. The README checklist marks what actually works.

Open a [general issue](https://github.com/trishula-dev/trishula/issues/new)
for non-sensitive questions. Security reports follow the channels above.
