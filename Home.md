# SysWarden Wiki

> Status: Current
> Documentation baseline: v4.02.9

This wiki describes the behavior found in the v4.02.9 source tree. It does not
classify a target as supported merely because a binary or package recipe can be
built. Installation, upgrade, restart and rollback evidence is required for
each operating-system and architecture combination.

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
| Linux amd64 | Compile, unit tests, command snapshots and rule golden files | Privileged VM lifecycle validation is incomplete |
| Linux arm64 | Cross-build and package-recipe validation | Native lifecycle validation is incomplete |
| Debian/Ubuntu DEB | amd64 and arm64 recipes | Laboratory evaluation only until a complete lifecycle gate passes |
| RHEL-family RPM | x86_64 and aarch64 recipes | Laboratory evaluation only until a complete lifecycle gate passes |
| Alpine APK | x86_64 and aarch64 recipes | Blocked: current binaries request the glibc interpreter and do not run on standard musl-only Alpine |
| FreeBSD package | amd64 cross-build and recipe | Blocked: package and service/runtime paths disagree |

Do not deploy the current Alpine or FreeBSD packages. For every other target,
retain console access and a host snapshot because the current install and
firewall paths can interrupt remote access.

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
