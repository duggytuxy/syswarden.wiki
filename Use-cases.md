# Bounded Use Cases

> Status: Current
> Documentation baseline: v4.02.14

These scenarios are laboratory procedures, not protection claims. Every case
states its platform boundary, prerequisites, known limits, verification and
rollback. Start from the recovery prerequisites in the
[deployment tutorial](Deployment-Tutorial).

## 1. Observe one web log in WAAP audit mode

**Platform boundary:** Linux laboratory host. The selected application log must
already exist and use a format understood by `syswarden-core`.

**Prerequisites:** VM snapshot, console access, a copied log sample with no live
credentials, and permission for the core service to read the log.

Add a bounded override:

```toml
[waap]
enforcement_mode = "audit"
bruteforce_logs = "/var/log/nginx/access.log"
bruteforce_threshold = 5
bruteforce_window_seconds = 60
modsec_logs = ""
```

Back up the configuration and active firewall rules before applying it:

```bash
sudo syswarden reload
sudo syswarden alerts
```

**Expected observation:** matching events can appear as simulated telemetry.
SysWarden reads a log after the application writes it; it does not intercept or
rewrite the request.

**Known limits:** parser compatibility, file rotation, permissions, signature
coverage, concurrency and resource bounds need environment-specific tests.

**Rollback:** restore the VM snapshot if reload changes firewall or service
state unexpectedly. Otherwise restore the saved configuration and validate the
candidate again before another reload.

## 2. Use the local TUI without a network listener

**Platform boundary:** a Linux laboratory installation with telemetry at
`/var/lib/syswarden/ui/data.json`.

```bash
sudo syswarden tui
```

**Expected observation:** the terminal dashboard reads local telemetry and the
current implementation displays a responsive layout, a 24-hour ASCII timeline
and the configured profile label. The native TUI does not open TCP port 62027.

**Known limits:** rendering varies by terminal dimensions and locale. The
dashboard is observability, not proof that a reported ban exists in the kernel.

**Rollback:** exit the TUI. No firewall change is expected from viewing the
dashboard, but interactive ban or whitelist actions are host-mutating and must
use the separate firewall scenario below.

## 3. Evaluate Web-TUI on loopback

**Platform boundary:** isolated Linux laboratory host. Do not expose this
baseline to an untrusted network.

**Prerequisites:** stop or isolate the generated `syswarden-webtui` service,
choose a random temporary token, and use an SSH tunnel or console browser.

```bash
sudo syswarden web-tui --bind 127.0.0.1:62027 --token REPLACE_WITH_A_RANDOM_LAB_TOKEN
```

**Expected observation:** an HTTPS listener appears only on loopback and starts
a local `syswarden-tui` process after authentication.

**Known limits:** the certificate is self-signed and regenerated in memory;
origin checks accept every origin; Basic authentication, cookie and legacy URL
token modes exist. The installed service currently uses the default
`0.0.0.0:62027` bind unless its service definition is separately reviewed.

**Rollback:** stop the foreground process, remove the temporary token from shell
history, confirm no listener remains, and restore the VM snapshot if a service
was enabled.

## 4. Exercise a manual block in a disposable VM

**Platform boundary:** disposable Linux nftables or FreeBSD PF laboratory VM.
On FreeBSD, start with PF disabled and an empty live ruleset unless exercising
the separately byte-bound historical v4.02.8 transition.

**Prerequisites:** console access, saved ruleset, a documentation-only test
address that is not used for administration, and a second session that can
verify the kernel state.

```bash
sudo syswarden block 192.0.2.25
sudo syswarden check 192.0.2.25
sudo syswarden unblock 192.0.2.25
```

**Expected observation:** the persistent list and relevant kernel set should
change for the test address and return to their earlier state after unblocking.

**Known limits:** the command and manager verify the requested state, but the
`check` command still does not replace direct ruleset inspection in a complete
privileged lifecycle test.

**Rollback:** use the console to restore the saved ruleset or VM snapshot if the
test affects any unrelated address or service.

## 5. Test secure HA with BunkerWeb disabled

**Platform boundary:** two isolated Linux laboratory VMs using the same source
version. Mixed-version promotion is excluded until its contract gate passes.

**Prerequisites:** dedicated management addresses, TCP 62026 reachability,
matching random bearer tokens, snapshots of both peers, copied blocklists and
an authenticated copy of each peer's public HA certificate.

Example for each peer, with the other peer's documentation-only address:

```toml
[integrations.ha]
enabled = true
peer_ips = ["192.0.2.11"]
peer_port = 62026
token = "REPLACE_WITH_A_RANDOM_SHARED_LAB_TOKEN"

[integrations.bunkerweb]
enabled = false
```

Install the peer certificates in `/etc/syswarden/ha-ca.pem` through a trusted
out-of-band channel and verify their SHA-256 fingerprints. Configure each node
with the other node's exact address; a CIDR is inbound-only and is not an
outbound synchronization destination.

After applying the configuration in the lab, push missing local entries:

```bash
sudo syswarden ha-sync
```

**Expected observation:** a local durable IP or CIDR absent from the peer is
added to the peer's list and kernel set through TLS 1.3 and bearer
authentication. Run or schedule the command on both nodes to prove A-to-B and
B-to-A exchange, then remove a test entry and verify the authenticated
withdrawal. Repeat with an entry produced by the local Layer 7 or WAAP path.
The automatic path runs one bounded push per node every 30 minutes.

**Known limits:** the shared bearer token is not mutual TLS and authorizes the
existing HA routes. Mixed-version promotion remains a separate qualification
decision. The `bunkerweb.enabled = false` gate intentionally removes partner
TTL, batch and provenance capabilities while leaving this durable node-to-node
contract operational.

**Rollback:** disable HA on both snapshots and restore the saved lists and VM
state. Do not use an HA unban as the only recovery mechanism.

## 6. Send SIEM data to an isolated receiver

**Platform boundary:** Linux laboratory VM and a disposable rsyslog receiver.

**Prerequisites:** receiver access controls, packet capture on the isolated
network, a CA test file if TLS is selected, and no sensitive production logs.

```toml
[integrations.siem]
enabled = true
ip = "192.0.2.50"
port = "6514"
protocol = "tls"
tls_ca = "/etc/ssl/certs/ca-certificates.crt"
```

**Expected observation:** rsyslog attempts to forward events to the configured
address and port.

**Known limits:** the current template selects anonymous TLS authentication, so
the receiving server identity is not authenticated by name. UDP and cleartext
TCP modes also exist. Do not send regulated or sensitive data until transport,
identity, retention and failure behavior are independently approved.

**Rollback:** restore the rsyslog configuration and VM snapshot, then confirm
that no forwarding connection remains.

## 7. Evaluate a webhook without exposing credentials

**Platform boundary:** isolated Linux laboratory VM and an endpoint controlled
for the test.

Keep the integration disabled in shared documentation:

```toml
[integrations.webhooks]
enabled = false
discord_url = "https://example.invalid/discord-webhook"
teams_url = "https://example.invalid/teams-webhook"
slack_url = "https://example.invalid/slack-webhook"
```

**Known limits:** operator-supplied destinations do not pass a complete
private-network destination policy. The setup path and alert path do not share
the same timeout behavior. Never paste a live webhook credential into a ticket,
wiki, configuration example or test log.

**Verification:** use a local controlled receiver and review destination,
timeout, response-body and retry behavior before enabling any external URL.

**Rollback:** disable the integration, rotate the test credential and restore
the VM snapshot.

## 8. Deferred scenarios

The following scenarios are intentionally not presented as deployable for this
baseline:

- any package artifact that has not passed the exact protected v4.02.14
  lifecycle for its operating system and architecture;
- FreeBSD coexistence with an arbitrary pre-existing PF policy, jails, PF edge
  routing or storage protection beyond the bounded fresh-host contract;
- strict GeoIP or ASN allow mode on a remotely administered host, because a
  privileged lockout and rollback test is required;
- port-specific global whitelist or SSH bypass behavior, because a privileged
  kernel contract test is still required;
- honeyport and shadow-alert response claims, because end-to-end packet and
  notification evidence is incomplete;
- replacement of an existing inline WAF or Fail2ban deployment, because
  SysWarden's log-driven behavior is not equivalent to every existing policy;
- automatic update from historical v4.02.8, because that binary predates the
  embedded Ed25519 trust root and its first transition to v4.02.14 must be
  performed with the separately verified manual package procedure;
- disabling the package-managed Web-TUI by configuration, because the future
  `[webtui] enabled = false` switch and conditional TCP 62027 ownership remain
  Lot 2 work; and
- destructive removal, because the uninstall path deletes configuration, data,
  logs and firewall state and is not a host rollback.

These entries can move into executable use cases only after their source change,
compatibility tests, VM lifecycle evidence and rollback procedure are approved
for the same release.
