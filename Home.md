# SysWarden Wiki

> Status: Current
> Documentation baseline: v4.02.15

This wiki describes the behavior found in the v4.02.15 source tree. It does not
classify a target as supported merely because a binary or package recipe can be
built. Installation, upgrade, restart and rollback evidence is required for
each operating-system and architecture combination.

The historical v4.02.14 source candidate failed protected qualification run
`31993252784` and was never tagged or published. Its native amd64 and ARM64
package lifecycle shards completed, but FreeBSD and nftables product behavior
was not evaluated because their harnesses stopped before trusted evidence was
established. No sealed qualification artifact, signature, tag or public Release
was created. v4.02.15 supersedes it and remains NO-GO until protected
qualification passes on the exact candidate commit.

## Documentation map

- [Deployment tutorial](Deployment-Tutorial) covers prerequisites, current
  target status, configuration, ports and lifecycle warnings.
- [Use cases](Use-cases) provides bounded laboratory scenarios with explicit
  preconditions, risks, verification and rollback guidance.
- [BunkerWeb integration](BunkerWeb-Integration) documents the authenticated
  HA API contract for temporary Layer 7 bans, container traffic and partner
  validation boundaries.
- The [source README](https://github.com/duggytuxy/syswarden/blob/main/README.md)
  provides the repository-level status and security limitations.
- The version-specific Lot 1 public security delivery report at
  `docs/reports/LOT1_PUBLIC_SECURITY_REPORT_v4.02.15.md` in the source candidate
  records its scope, evidence boundaries and current release decision.
- The [security policy](https://github.com/duggytuxy/syswarden/blob/main/SECURITY.md)
  explains how to report a vulnerability.

## Product boundary

SysWarden orchestrates host firewall rules and performs out-of-band analysis of
logs that applications or reverse proxies have already written. The WAAP
engine can request a firewall ban after detecting a matching event. It is not
an inline reverse proxy and cannot alter an HTTP request before the application
receives it.

The project contains three Go components:

- `syswarden-cli` performs privileged configuration and lifecycle operations;
- `syswarden-core` tails configured logs, evaluates events and writes
  telemetry;
- `syswarden-tui` displays local telemetry without opening a listening port.

`syswarden web-tui` is a separate network service. It listens on
`0.0.0.0:62027` by default and must not be confused with the local TUI.

The optional BunkerWeb integration uses the TLS 1.3 HA API on port `62026`.
It is disabled by default and does not require the Web-TUI, Docker socket or
direct access to SysWarden files. Disabling BunkerWeb does not disable secure
node-to-node HA.

## Current target status

| Target | Current evidence | Status for this baseline |
| :--- | :--- | :--- |
| Linux amd64 | Native build, tests and package lifecycle contracts | Protected release qualification remains mandatory |
| Linux arm64 | Cross-build, exact metadata and package lifecycle contracts | Protected native ARM64 lifecycle remains mandatory |
| Debian/Ubuntu DEB | amd64 and arm64 package contents and scripts validated | Exact final lifecycle required before release |
| RHEL-family RPM | x86_64 and aarch64 package contents and scripts validated | Exact final lifecycle required before release |
| Alpine APK | Dedicated CGO-free static x86_64 and aarch64 binaries; amd64 executes on standard Alpine musl | Exact protected x86_64 and aarch64 lifecycle required before release |
| FreeBSD package | Native `/usr/local` amd64 package, ABI 14, rc.d, PF and updater contracts | Exact protected VM lifecycle and signed updater transition required before release |

These rows describe a source candidate, not an already published Release.
Retain console access and a host snapshot because installation and firewall
changes can interrupt remote access. The future `[webtui] enabled = false`
package switch is Lot 2; v4.02.15 keeps the current Web-TUI-enabled package
behavior.

## Security and compliance language

SysWarden can produce operational evidence and apply controls that may assist a
security program. The project is not an ISO 27001, NIS2, CRA or CIS
certification. Claims about regulatory status, latency, resource use, false
positives or service coverage require a reproducible test for the exact release
and environment.

## Wiki publication model

The wiki is a separate Git repository. Candidate pages are reviewed locally,
then revalidated against the artifacts that were actually published. Only the
maintainer may approve and push the wiki update through its separate M3 gate.
The wiki history is retained; obsolete content is marked or replaced rather
than rewriting Git history.
