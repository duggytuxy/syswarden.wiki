# Deployment Tutorial

> Status: Current
> Documentation baseline: v4.02.9

This tutorial is deliberately conservative. The current baseline does not have
a completed privileged install, upgrade and rollback matrix. Perform evaluation
only on a disposable laboratory host with an out-of-band console and a tested
snapshot. Do not start on a remote-only or critical host.

## 1. Target decision

| Package family | Architectures produced by the workflow | Decision for v4.02.9 |
| :--- | :--- | :--- |
| DEB | amd64, arm64 | Laboratory evaluation after inspecting the exact release assets |
| RPM | x86_64, aarch64 | Laboratory evaluation after inspecting the exact release assets |
| APK | x86_64, aarch64 | Do not install: current binaries require glibc, while standard Alpine is musl-based |
| FreeBSD package | amd64 | Do not install: the package uses `/usr/local/syswarden/bin`, but current runtime/service code still references `/opt/syswarden` |

Distribution names and package metadata are not lifecycle evidence. A target
becomes release-qualified only after installation, service start, firewall
checks, upgrade, second restart, rollback and uninstallation have passed on the
same candidate.

## 2. Recovery prerequisites

Before any host-mutating action:

1. Use a disposable VM or take a restorable host snapshot.
2. Confirm an out-of-band console that does not depend on the protected network
   path.
3. Record the active SSH port and a separate recovery account.
4. Back up `/etc/syswarden`, `/var/lib/syswarden`, `/var/log/syswarden`, SSH
   configuration, firewall rules and relevant hardening files if they exist.
5. Record existing systemd, OpenRC or rc.d service state.
6. Confirm how the VM snapshot will be restored if the host loses networking.

Example Linux evidence capture for a laboratory host:

```bash
sudo mkdir -p /root/syswarden-preflight
sudo cp -a /etc/syswarden /root/syswarden-preflight/etc-syswarden 2>/dev/null || true
sudo nft list ruleset > /root/syswarden-preflight/nftables.before 2>/dev/null || true
sudo systemctl list-unit-files 'syswarden-*' > /root/syswarden-preflight/services.before 2>/dev/null || true
```

These files are evidence, not a complete rollback. The VM snapshot remains the
recovery mechanism for the current baseline.

## 3. Release asset verification

The package workflow is configured to publish two DEB files, two RPM files, two
APK files, one FreeBSD package and `SHA256SUMS.txt`. The release process may also
publish a source dependency SBOM and GitHub artifact attestations. Never infer
that an item exists from this page; inspect the assets attached to the exact
release.

For a maintainer-approved laboratory candidate:

1. Select exactly one package matching the operating system and architecture.
2. Download that package and `SHA256SUMS.txt` from the same release.
3. Confirm that the checksum manifest has exactly one record for the selected
   filename.
4. Verify the record before inspecting or installing the package.
5. Verify an attestation only if that exact package has a published attestation.
6. Stop if the version, architecture, checksum, attestation identity or asset
   inventory differs from the approved release report.

Do not install the current Alpine package manually with
`apk --allow-untrusted`. Starting with v4.02.9, `syswarden update` requires the
canonical `syswarden-update-manifest-v1.json` and detached Ed25519 signature,
then verifies platform metadata, size and SHA-256 again immediately before the
package manager. It uses a private temporary workspace. The historical v4.02.8
binary predates the embedded trust root, so the first upgrade
from historical v4.02.8 to v4.02.9 must use the separately verified manual
package procedure approved for that release.

## 4. Source build without installation

Building is the only non-installing procedure in this tutorial. It requires the
Go version declared by the workflows, the native build prerequisites checked by
`build.ps1`, and PowerShell. The Lot 0 environment uses the official PowerShell
7.6.4 release.

```bash
pwsh -File ./build.ps1
```

The script builds CLI, core and TUI binaries for linux/amd64, linux/arm64 and
freebsd/amd64. A successful cross-build does not show that the binary starts on
the target or that its package paths are correct.

## 5. Package installation warning

The current package post-install script runs `syswarden-cli install`
automatically. That pipeline may:

- install operating-system dependencies;
- modify SSH and host hardening;
- replace or reconfigure firewall services;
- download threat-intelligence feeds;
- create scheduled jobs;
- generate configuration and Web-TUI credentials;
- enable `syswarden-core`, `syswarden-firewall` and `syswarden-webtui` services;
- listen for Web-TUI traffic on all interfaces; and
- restart services.

Because those changes occur during package installation, there is no general
remote-host install command in this baseline tutorial. Use the approved VM
lifecycle harness and inspect the package scripts before proceeding. Do not run
`syswarden install` again after package installation unless a reviewed test
case explicitly requires it.

## 6. Configuration layout

The current modular configuration consists of:

- `/etc/syswarden/config/config.toml`;
- `/etc/syswarden/config/modules/00-core.toml`;
- `/etc/syswarden/config/modules/10-network.toml`;
- `/etc/syswarden/config/modules/20-security.toml`;
- `/etc/syswarden/config/modules/30-waap.toml`;
- `/etc/syswarden/config/modules/40-integrations.toml`; and
- `/etc/syswarden/config/modules/99-user.toml`.

Files are merged in lexical order. Keep operator overrides in `99-user.toml`.
Back up the entire configuration directory before using the interactive editor:

```bash
sudo syswarden config
```

A small parseable override example is:

```toml
[core]
ssh_port = "22"

[waap]
enforcement_mode = "audit"
bruteforce_logs = "/var/log/nginx/access.log"
bruteforce_threshold = 5
bruteforce_window_seconds = 60

[integrations.ha]
enabled = false
peer_ips = []
peer_port = 62026
token = ""

[integrations.bunkerweb]
enabled = false

[user]
webtui_password = ""
```

The `audit` WAAP mode records simulated bans instead of intentionally applying
them. It still reads application logs and can expose sensitive payloads in local
telemetry, so log access and retention need review.

## 7. Applying an existing configuration

`syswarden reload` validates the complete configuration before host mutation.
On Linux, its nftables candidate is checked and committed atomically while
preserving active dynamic bans; compatibility wrappers are idempotent and
verified. WireGuard, log forwarding, scheduled jobs and service restarts remain
separate host operations. A wrapper or later subsystem failure returns a
non-zero status and does not justify printing or assuming full reload success.

Before a laboratory reload:

```bash
sudo cp -a /etc/syswarden /root/syswarden-preflight/etc-syswarden.before-reload
sudo nft list ruleset > /root/syswarden-preflight/nftables.before-reload
sudo syswarden reload
```

Verify connectivity from the console, inspect the active ruleset and confirm
the services after the command. Restore the VM snapshot if firewall or network
state differs unexpectedly; do not rely on a second reload as a recovery plan.

## 8. User interfaces and ports

The local dashboard opens no network listener:

```bash
sudo syswarden tui
```

The Web-TUI is a separate HTTPS/WebSocket service. Its command default is
`0.0.0.0:62027`. It generates an in-memory self-signed certificate and accepts
a shared token through Basic authentication, a cookie or a legacy URL query
parameter. Prefer a loopback or management-network bind in a laboratory:

```bash
sudo syswarden web-tui --bind 127.0.0.1:62027 --token REPLACE_WITH_A_RANDOM_LAB_TOKEN
```

Do not place the token in a URL, shell history or log. The generated service
currently starts the default bind rather than the example override, so review
and isolate the service before enabling it.

## 9. High availability

HA is optional. Its default API port is TCP `62026`, and the installer schedules
a one-way `ha-sync` push every 30 minutes. The HA API requires TLS 1.3 and uses
a persistent self-signed identity. On its first enabled start, it creates
`/var/lib/syswarden/ha/server.crt` and `/var/lib/syswarden/ha/server.key`, then
reuses that identity across restarts. The generated certificate is valid for
one year. Replace the certificate and key during a controlled maintenance
window before expiry, then redistribute only the new `server.crt`. Never copy
`server.key` to a client.

The native TUI and `syswarden ha-sync` verify HA peer certificates. They use
`/etc/syswarden/ha-ca.pem` as an exclusive trust pool when that bundle exists
and otherwise use the system trust roots. For the default self-signed
deployment, transfer each peer's public `server.crt` through a trusted
out-of-band channel, verify its fingerprint, and add it to every client host's
bundle. Restart the TUI and the next `ha-sync` process after trust changes. The
peer address must match a DNS name or IP address in the certificate. A malformed
explicit bundle fails closed. Every HA route requires the bearer token, and an
empty token prevents the listener from starting.

Laboratory configuration example:

```toml
[integrations.ha]
enabled = true
peer_ips = ["192.0.2.11"]
peer_port = 62026
token = "REPLACE_WITH_A_RANDOM_SHARED_LAB_TOKEN"

[integrations.bunkerweb]
enabled = false
```

After both peers have isolated management connectivity and matching tokens,
missing local blocklist entries can be pushed to the configured peer:

```bash
sudo syswarden ha-sync
```

One invocation pushes locally known durable IP and CIDR entries that are
missing on the exact configured peer. Configure and schedule each node against
the other for bidirectional exchange, and verify both list files and kernel
sets. Requests use TLS 1.3, the bearer token, bounded timeouts and bounded
retries. Disabling BunkerWeb leaves this authenticated node-to-node exchange
available; it disables only the enriched partner TTL, batch and provenance
contract. See [BunkerWeb integration](BunkerWeb-Integration) before enabling
those extensions.

## 10. SIEM and webhook limitations

SIEM forwarding writes an rsyslog configuration. UDP and cleartext TCP modes
exist. When a CA path is supplied, the current template still selects anonymous
TLS authentication, so it does not authenticate the receiving SIEM identity.

Webhook URLs are used as operator-supplied destinations without a complete
private-network destination policy. Use only a dedicated laboratory endpoint
and avoid credentials in documentation. For example:

```toml
[integrations.webhooks]
enabled = false
discord_url = "https://example.invalid/discord-webhook"
teams_url = "https://example.invalid/teams-webhook"
slack_url = "https://example.invalid/slack-webhook"
```

## 11. Command inventory

Use `syswarden --help` and command-specific help for argument and flag details.
The current source commands are:

| Command | Current purpose or warning |
| :--- | :--- |
| `alerts` | Display alert streams |
| `allow-ssh` | Add an SSH exception; kernel port behavior still needs a privileged contract test |
| `audit` | Run a local operational diagnostic, not a regulatory assessment |
| `block` / `unblock` | Change the persistent block registry |
| `check` | Inspect one address |
| `config` / `config-get` | Edit or read modular configuration |
| `ha-sync` | Push missing local blocklist entries to configured peers |
| `install` | Run the host-mutating installation pipeline |
| `list` | Display manual registries |
| `manual` | Display the embedded operator reference |
| `migrate-config` | Convert a legacy flat configuration |
| `reload` | Reapply policy and normally restart the core |
| `revoke-ssh` | Remove an SSH exception |
| `tui` | Launch the local terminal dashboard |
| `uninstall` | Delete services, rules, configuration, state and logs |
| `unwhitelist` / `whitelist` | Change the persistent whitelist |
| `update` | Install a newer release only after verifying its signed Ed25519 update manifest, exact platform metadata, size and SHA-256; the first upgrade from historical v4.02.8 to v4.02.9 remains manual |
| `update-feeds` | Download feeds and reapply policy |
| `web-token` | Display the configured Web-TUI token. If none exists, generate and persist one and request a `syswarden-webtui.service` restart. `--rotate` persists a replacement and requests the same restart; if it fails, a running Web-TUI process may continue accepting the previous token. |
| `web-tui` | Start the network-facing dashboard |
| `whitelist-infra` | Detect and add local infrastructure addresses |

There is no `enroll` command.

## 12. Audit and removal

```bash
sudo syswarden audit
```

The audit command checks local services, files, logs and firewall observations.
Its output is an operational diagnostic and is not an ISO 27001, NIS2, CRA or
CIS certification.

`syswarden uninstall` deletes `/etc/syswarden`, state, logs, services and
SysWarden firewall tables. It also removes selected hardening files and does not
restore every earlier host setting. Do not execute it without an approved
backup, snapshot, console and data-retention decision. Restoring the VM snapshot
is the documented recovery method for this baseline.
