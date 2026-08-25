# Bounded Use Cases

> Status: Current
> Documentation baseline: v4.03.2

These scenarios are laboratory procedures, not protection or certification
claims. Start with the recovery prerequisites in the
[deployment tutorial](Deployment-Tutorial). Use Linux hosts matching one of the
three candidate packages and retain verified console access.

## 1. Observe one web log in WAAP audit mode

**Boundary:** A disposable Linux host. The application log already exists in a
format understood by `syswarden-core`.

```toml
[waap]
enforcement_mode = "audit"
bruteforce_logs = "/var/log/nginx/access.log"
bruteforce_threshold = 5
bruteforce_window_seconds = 60
modsec_logs = ""
```

Back up the configuration and nftables ruleset, then apply the candidate:

```console
sudo syswarden config validate
sudo syswarden reload
sudo syswarden alerts
```

**Expected observation:** matching log events can appear as simulated telemetry.
SysWarden reads the log after the application writes it. It does not intercept,
rewrite or sanitize the request.

**Limits:** parser compatibility, rotation, permissions, concurrency, resource
bounds and signature coverage need environment-specific tests.

**Rollback:** restore the saved configuration and validated nftables ruleset or
revert the VM snapshot.

## 2. Use the native local TUI

**Boundary:** A Linux laboratory installation with local telemetry at
`/var/lib/syswarden/ui/data.json`.

```console
sudo syswarden tui
```

**Expected observation:** the dashboard renders inside the invoking console or
SSH terminal and reads local telemetry and authenticated HA status. It opens no
listening socket. SysWarden owns no TCP 62027 listener or generated firewall
permission.

**Limits:** rendering varies with terminal dimensions and locale. Dashboard
state is observability, not kernel-state proof.

**Rollback:** exit the TUI. Viewing is not host-mutating; interactive firewall
actions are and require the separate nftables procedure.

## 3. Verify network-terminal offboarding after upgrade

**Boundary:** A disposable upgrade host with a snapshot and an inventory of
unrelated services, configuration and listeners.

**Procedure:** install the exact checksum-verified candidate package, then
verify that the package exposes no browser terminal, HTTPS or WebSocket terminal
bridge, remote PTY route, token-management command or network terminal service.
Confirm only `syswarden tui` remains as the dashboard entry point.

If an unrelated process already uses TCP 62027, record its identity before the
upgrade and prove that cleanup neither stops it nor removes its configuration.
Keep TCP 62027 blocked at the host boundary throughout the test.

**Expected observation:** verified historical SysWarden-owned remote terminal
state is removed, unrelated state is preserved and no SysWarden listener or
firewall permission remains on TCP 62027.

**Rollback:** restore the snapshot only after collecting ownership and process
evidence. A downgrade can restore an older network surface, so retain the host
boundary block and never restore retired authentication material.

## 4. Exercise a manual nftables block

**Boundary:** A disposable Linux nftables VM and a documentation-only address
that is not used for administration.

```console
sudo syswarden block 192.0.2.25
sudo syswarden check 192.0.2.25
sudo syswarden unblock 192.0.2.25
```

**Expected observation:** the persistent list and authoritative nftables set
change for the test address and return to their earlier state after removal.

**Limits:** `check` does not replace direct privileged ruleset inspection in a
complete lifecycle test.

**Rollback:** use the console to restore the saved nftables ruleset or snapshot
if any unrelated address or service is affected.

## 5. Test authenticated node-to-node HA

**Boundary:** Two isolated Linux VMs on the exact same candidate revision.

Configure each member with the other member's exact address and the same random
bearer token. Transfer public certificates through an authenticated out-of-band
channel and verify their SHA-256 fingerprints.

```toml
[integrations.ha]
enabled = true
peer_ips = ["192.0.2.11"]
peer_port = 62026
token = "replace-with-a-random-shared-lab-token"

[integrations.bunkerweb]
enabled = false
```

```console
sudo syswarden ha-sync
```

**Expected observation:** a local durable address absent from the exact peer is
added through TLS 1.3 and bearer authentication. Schedule both directions to
exercise A-to-B and B-to-A exchange. A canonical CIDR authorizes inbound
requests only and is never dialed.

**Limits:** the shared bearer token is not mutual TLS. Disabling the BunkerWeb
extension removes partner TTL and provenance capabilities but leaves secure
node-to-node HA available.

**Rollback:** disable HA on both snapshots and restore saved lists and VM state.
Do not use a remote withdrawal as the only recovery mechanism.

## 6. Exercise the BunkerWeb migration fence

**Boundary:** A complete isolated cluster plus a compatible BunkerWeb plugin
candidate. The operator can enumerate every member and external historical
writer. The plugin has a durable per-peer registry of its historical static
submissions.

Create, verify and engage one operator manifest:

```console
sudo syswarden ha-fence manifest create \
  --inventory /root/syswarden-ha-inventory.json \
  --output /root/syswarden-ha-manifest.json \
  --assert-complete
sudo syswarden ha-fence manifest verify \
  --manifest /root/syswarden-ha-manifest.json
sudo syswarden ha-fence engage \
  --manifest /root/syswarden-ha-manifest.json
```

For every member, the integrator sends a fresh unique
`X-SysWarden-HA-Challenge` to authenticated `GET /ha/status`. It accepts the
dynamic fence proof only when `state` is `active_drained`, the challenge and TLS
leaf match, and epoch, membership digest, writer digest, server instance,
generation and condition are stable.

Compare epoch and both digests as opaque, case-sensitive strings from the
operator manifest. Do not recalculate them. Send the exact live condition in
`X-SysWarden-HA-Fence-Condition` on every historical static cleanup request.

**Expected observation:** a missing, malformed or stale condition receives HTTP
428, 400 or 412 respectively and performs no mutation. HTTP 412 stops the
campaign for a fresh all-member proof and operator decision.

**Failure drills:** make one peer unavailable, change membership, rotate one
certificate, restart one node and reintroduce one historical address. Every
event must reset the observation rather than release ownership.

**Limits:** one hour of continuous absence across all declared peers is evidence
only, never proof of drain. Partial cluster views never release a claim.

**Release:** require durable writer-closure evidence and written BunkerWeb
partner confirmation against the exact frozen contract. No unexplained
partner-attributable static residue may remain.

See [BunkerWeb integration](BunkerWeb-Integration) for the complete contract.

## 7. Send SIEM data to an isolated receiver

**Boundary:** A Linux laboratory VM and a disposable rsyslog receiver.

```toml
[integrations.siem]
enabled = true
ip = "192.0.2.50"
port = "6514"
protocol = "tls"
tls_ca = "/etc/ssl/certs/ca-certificates.crt"
```

**Expected observation:** rsyslog attempts to forward selected events to the
configured receiver.

**Limits:** validate receiver identity, transport, retention and failure
behavior independently before sending sensitive data. Cleartext and UDP modes
must not be selected silently.

**Rollback:** restore rsyslog configuration and the VM snapshot, then confirm no
forwarding connection remains.

## 8. Evaluate a webhook without exposing credentials

Keep shared examples disabled and use only controlled test endpoints:

```toml
[integrations.webhooks]
enabled = false
discord_url = "https://example.invalid/discord-webhook"
teams_url = "https://example.invalid/teams-webhook"
slack_url = "https://example.invalid/slack-webhook"
```

**Limits:** operator destinations do not provide a complete private-network
destination policy. Never paste a live credential into a wiki, ticket,
configuration example or test log.

**Rollback:** disable the integration, rotate the test credential and restore
the snapshot.

## 9. Stage a fresh RHEL-compatible image root

**Boundary:** A disposable, extracted and unmounted RHEL-family 9 or newer
filesystem tree. Use the exact local RPM and SHA-256 from the candidate package
inventory. Prepare every dependency in the image recipe before this step.
Install and persistently enable the packaged Cronie `crond.service`; enable
firewalld when testing the preferred RHEL `keep` profile. Do not start either
service on the image builder. The [Deployment tutorial](Deployment-Tutorial)
contains the complete dependency, configuration, country/ASN data and
first-boot procedure.

```console
sudo extensions/rhel-image/stage-syswarden-rhel-image.sh \
  --root /srv/image-root \
  --rpm /srv/image-input/syswarden-4.03.2-1.x86_64.rpm \
  --sha256 0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef
```

**Expected observation:** exactly one RPM is installed with plugins, package
scripts and triggers disabled. The image contains a private pending marker and
one enabled first-boot unit that requires `crond.service`. No product binary,
service manager, firewall tool, kernel-policy tool, cron command, network
endpoint or process signal runs during offline staging.

**Limits:** this procedure does not create or sign an ISO and does not establish
runtime readiness. The image must complete the normal `install` and `reload`
convergence after boot. The reference profile pins `keep`, standard blocklist
choice `1`, reviewed country and ASN deny inputs, disabled remote monitor
allowlisting and disabled WireGuard. An already active firewalld frontend may be
reconciled without a service transition, while nftables remains authoritative.

**Rollback:** discard and rebuild the disposable image root if the transaction
journal reports a different artifact, altered payload, unknown state or an
incomplete RPM transaction. Do not guess at an erase or upgrade rollback.

## 10. Deferred scenarios

The following are not deployable claims for this candidate:

- any package missing native lifecycle evidence for its exact Linux family and
  architecture;
- strict GeoIP or ASN allow mode without a privileged lockout and rollback test;
- port-specific global whitelist or SSH bypass behavior without kernel evidence;
- honeyport or shadow-alert response without end-to-end packet and notification
  evidence;
- replacement of an existing inline WAF, because log-driven WAAP behavior is
  not equivalent to inline traffic enforcement;
- automatic first-hop update from historical v4.02.8, which predates the
  embedded Ed25519 trust root;
- destructive removal as a host rollback, because uninstall deletes
  configuration, data, logs, services and firewall state.

A scenario moves into the supported set only after source, compatibility,
native lifecycle, security and rollback evidence pass for the same immutable
release commit.
