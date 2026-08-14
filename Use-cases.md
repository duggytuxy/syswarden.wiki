# Bounded Use Cases

> Status: Current
> Documentation baseline: v4.02.8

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

**Platform boundary:** Linux nftables laboratory VM. FreeBSD is excluded by the
current package/runtime path blocker.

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

**Known limits:** some current manager paths can log success without a separate
post-operation kernel proof. The `check` command is useful evidence but does not
replace direct ruleset inspection in a lifecycle test.

**Rollback:** use the console to restore the saved ruleset or VM snapshot if the
test affects any unrelated address or service.

## 5. Test the scheduled one-way HA push

**Platform boundary:** two isolated Linux laboratory VMs using the same source
version. Mixed-version promotion is excluded until its contract gate passes.

**Prerequisites:** dedicated management addresses, TCP 62026 reachability,
matching random bearer tokens, snapshots of both peers, and copied blocklists.

Example for each peer, with the other peer's documentation-only address:

```toml
[integrations.ha]
enabled = true
peer_ips = ["192.0.2.11"]
peer_port = 62026
token = "REPLACE_WITH_A_RANDOM_SHARED_LAB_TOKEN"
```

After applying the configuration in the lab, push missing local entries:

```bash
sudo syswarden ha-sync
```

**Expected observation:** a local address absent from the peer can be added to
the peer's list and kernel set. A peer-only address is not pulled back to the
local node. The automatic path runs the same one-way push every 30 minutes; it
is not immediate event delivery or bidirectional reconciliation.

**Known limits:** the separate `syswarden ha-sync` client disables peer
certificate verification. The native TUI verifies peer certificates, but this
scenario does not exercise that client. Empty tokens enable legacy IP-only
mode, `ha-sync` lacks a bounded request timeout, and unban requests omit the
bearer token. Do not classify this as mutually authenticated HA.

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

- Alpine installation, because the current binaries require the glibc
  interpreter;
- FreeBSD installation, jails, PF edge routing or storage protection, because
  package and runtime paths disagree and native lifecycle gates have not passed;
- strict GeoIP or ASN allow mode on a remotely administered host, because a
  privileged lockout and rollback test is required;
- port-specific global whitelist or SSH bypass behavior, because a privileged
  kernel contract test is still required;
- honeyport and shadow-alert response claims, because end-to-end packet and
  notification evidence is incomplete;
- replacement of an existing inline WAF or Fail2ban deployment, because
  SysWarden's log-driven behavior is not equivalent to every existing policy;
- automatic update, because downloaded packages are not verified by the current
  updater; and
- destructive removal, because the uninstall path deletes configuration, data,
  logs and firewall state and is not a host rollback.

These entries can move into executable use cases only after their source change,
compatibility tests, VM lifecycle evidence and rollback procedure are approved
for the same release.
