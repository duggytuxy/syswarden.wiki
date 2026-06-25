# Deployment Tutorial

## System Pre-requisites

> [!WARNING]
> **Deprecation Notice: Alpine Linux & Bash Scripts**  
> Alpine Linux support and the legacy Bash orchestrator scripts (`install-syswarden.sh`, `syswarden-manager.sh`) are officially deprecated in v2.00.0. SysWarden is now a fully compiled Go ecosystem. Please deploy on systems utilizing the `systemd` ecosystem (RHEL, Debian, Ubuntu, etc).

> [!IMPORTANT]
> Supported OS: *Debian 12+, Ubuntu 24.04+, RHEL 9+, Oracle Linux 10+, Fedora 43+, CentOS Stream, AlmaLinux 10+ & Rocky Linux 9+*.

Ensure your system is fully up-to-date before deploying SysWarden:

```bash
# Debian / Ubuntu
apt update && apt upgrade -y && apt install wget curl git -y

# RHEL / AlmaLinux / Rocky Linux / Fedora
dnf update -y && dnf install wget curl git -y
```

## Package Installation (.deb & .rpm) (Recommended) (sudo / root)

Install SysWarden using native packages for your distribution. This method places the `syswarden` Go binary natively in your PATH and sets up all required directories.

```bash
# Download the appropriate package for your distribution and its associated checksum file from the GitHub assets
wget https://github.com/duggytuxy/syswarden/releases/download/v2.00.0/syswarden_2.00.0_amd64.deb
# or
wget https://github.com/duggytuxy/syswarden/releases/download/v2.00.0/syswarden-2.00.0-1.x86_64.rpm

# Also download the checksum file
wget https://github.com/duggytuxy/syswarden/releases/download/v2.00.0/SHA256SUMS.txt

# Verify package integrity
sha256sum -c SHA256SUMS.txt --ignore-missing

# For Debian/Ubuntu systems
apt-get install -y ./syswarden_2.00.0_amd64.deb

# For RHEL/AlmaLinux/Rocky systems
dnf install -y ./syswarden-2.00.0-1.x86_64.rpm

# Review and tailor the embedded configuration to your infrastructure
sudo syswarden config

# The interactive wizard (or syswarden-auto.conf) allows configuring advanced parameters, for example:
# - SYSWARDEN_ENABLE_L2="y" (Enable OSI Layer 2 MAC Drop)
# - SYSWARDEN_MAC_BLACKLIST="00:1A:2B:3C:4D:5E" (Blacklist specific infected hardwares)
# - SYSWARDEN_ARP_PROTECT="y" (Enable 10req/sec ARP Flood limits)
# - SYSWARDEN_LAN_MODE="y" (Enable Local LAN Mode to save RAM by skipping global OSINT downloads)
# - SYSWARDEN_BRUTEFORCE_LOGS="/var/log/traefik/access.log" (Enable L7 WAF log parsing), etc.

# Execute the Go Orchestrator to apply policies instantly
syswarden install 
```

## Source Installation (Go 1.26+ Required)

If you wish to compile SysWarden natively from source, ensure you have Go 1.26+ installed.

```bash
# Clone the repository
git clone https://github.com/duggytuxy/syswarden.git
cd syswarden || exit

# Compile all modules (Core, CLI, TUI) via the PowerShell script
./build.ps1

# OR compile manually via the Go workspace
cd src/core/syswarden-cli && go build -o syswarden main.go
mv syswarden /usr/local/bin/
```

## Enterprise Installation (Default-Deny / SLSA Level 3)

SysWarden releases are cryptographically signed using GitHub Artifact Attestations to guarantee supply chain integrity. For environments compliant with ISO 27001 or NIS2, it is imperative to verify the binary's provenance before execution.

```bash
# 1. Download the release bundle
wget https://github.com/duggytuxy/syswarden/releases/download/v2.00.0/syswarden-release.tar.gz

# 2. Verify the cryptographic attestation using the official GitHub CLI
gh attestation verify syswarden-release.tar.gz --owner duggytuxy

# 3. If the verification is successful (exit code 0), extract the bundle and deploy
tar -xzf syswarden-release.tar.gz
```

## Unattended Installation & Configuration (CI/CD / Ansible)

You can bypass interactive installation prompts by providing a configuration file (`syswarden-auto.conf`). This is perfect for fleet management or Terraform cloud-init deployments.

```TOML
# Complete configuration example for syswarden-auto.conf
SYSWARDEN_ENTERPRISE_MODE="n"
SYSWARDEN_SSH_PORT="22"
SYSWARDEN_FIREWALL_BACKEND="nftables"
SYSWARDEN_WHITELIST_INFRA="y"
SYSWARDEN_WHITELIST_IPS="192.168.1.50 203.0.113.10"
SYSWARDEN_ENABLE_WG="y"
SYSWARDEN_WG_PORT="51820"
SYSWARDEN_WG_SUBNET="10.66.66.0/24"
SYSWARDEN_USE_DOCKER="y"
SYSWARDEN_HARDENING="n"
APPLY_CIS_L2_HARDENING="y"

# Layer 2 / Network Interface Filtering
SYSWARDEN_ENABLE_L2="y"
SYSWARDEN_MAC_BLACKLIST="00:1A:2B:3C:4D:5E"
SYSWARDEN_ARP_PROTECT="y"

# Local LAN Mode (Air-Gapped)
SYSWARDEN_LAN_MODE="n"

SYSWARDEN_LIST_CHOICE="1"
SYSWARDEN_CUSTOM_URL=""
SYSWARDEN_ENABLE_GEO="n"
# Classic mode: block these countries
SYSWARDEN_GEO_CODES="ru cn kp ir"
# Zero-Trust Strict ALLOW: if populated (e.g. "FR DE"), all other countries are blocked
SYSWARDEN_GEO_ALLOWED=""

SYSWARDEN_ENABLE_ASN="y"
# Classic mode: block these ASNs
SYSWARDEN_ASN_LIST="AS30823 AS210644"
# Zero-Trust Strict ALLOW: if populated (e.g. "AS1234"), all other ASNs are blocked
SYSWARDEN_ASN_ALLOWED=""
SYSWARDEN_USE_SPAMHAUS="y"
SYSWARDEN_ENABLE_ABUSE="y"
SYSWARDEN_ABUSE_API_KEY="your_80_char_api_key_here"
SYSWARDEN_REPORT_F2B="y"
SYSWARDEN_REPORT_FW="y"

# High-Availability Cluster Configuration
SYSWARDEN_HA_ENABLED="y"
SYSWARDEN_HA_PEER_IP="10.0.0.2"
SYSWARDEN_HA_PEER_PORT="22"
SYSWARDEN_HA_STRICT_HOST_KEY="n"

# SIEM Forwarding Configuration
SYSWARDEN_SIEM_ENABLED="y"
SYSWARDEN_SIEM_IP="192.168.1.100"
SYSWARDEN_SIEM_PORT="514"
SYSWARDEN_SIEM_PROTO="udp"
SYSWARDEN_SIEM_TLS_CA="/etc/ssl/certs/siem.pem"

# Wazuh HIDS Integration
SYSWARDEN_ENABLE_WAZUH="y"
SYSWARDEN_WAZUH_IP="10.0.0.5"
SYSWARDEN_WAZUH_NAME="web-prod-01"
SYSWARDEN_WAZUH_GROUP="default"
SYSWARDEN_WAZUH_COMM_PORT="1514"
SYSWARDEN_WAZUH_ENROLL_PORT="1515"
SYSWARDEN_SECURE_WIPE_CONF="y"
```

Pass the file as an argument to the CLI:

```bash
syswarden install --config /path/to/syswarden-auto.conf
```

## Enterprise Telemetry Dashboard Access

SysWarden v2.00.0 introduces two distinct Terminal User Interfaces (TUI) for real-time observability of the system daemon (`syswarden-core`) and WAF.

```bash
# Launch the main interactive terminal dashboard
syswarden tui

# Display real-time security alerts and blocked attacks
syswarden alerts
```

## CLI Orchestration Commands

> [!NOTE]
> All actions are now centralized in the single `syswarden` Go binary.

```bash
# Refresh Threat Intelligence feeds (IPv4 blocklist, GeoIP, ASN tables)
syswarden update-feeds

# Hot-reload the firewall backend and rules without dropping active connections
syswarden reload

# Add a trusted IP address or Subnet (CIDR) to bypass all overarching blocklists
syswarden whitelist <IP/CIDR>

# Permanently ban a specific malicious IP or Subnet across all ports
syswarden block <IP/CIDR>

# Remove an IP or Subnet from the blocklist
syswarden unblock <IP/CIDR>

# Remove an IP or Subnet from the whitelist
syswarden unwhitelist <IP/CIDR>

# Display current high-availability synchronization status
syswarden ha-sync
```

## Day 2 Operations: Real-time Rules & Exceptions

The `syswarden` binary provides state-aware control over your firewall rules. It strictly synchronizes the local configuration files, the Netfilter/nftables memory, and the Fail2ban jails simultaneously.

```bash
# 1. Global Diagnostic (Checks Kernel rules, states, and configurations)
syswarden check <IP>

# 2. Absolute VIP Whitelist (Bypasses all drops at hardware/L3 level)
syswarden whitelist <IP/CIDR>

# 3. Add Infrastructure IP addresses to selectively bypass blocklists
syswarden infra <IP>

# 4. Cloaked SSH Bypass (Allows a specific IP to dynamically bypass the VPN Guillotine/SSH drop)
syswarden allow-ssh <IP> <PORT>
syswarden revoke-ssh <IP>

# 5. List all manual overrides and persistent memory rules
syswarden list
```

## Compliance & Security Audit (`syswarden audit`)

A standalone Purple Team compliance subcommand to verify DevSecOps locks post-installation. It automatically runs phases corresponding to OS Hardening, Log Routing, Threat Intelligence, Telemetry, and Default-Deny remote access checks.

```bash
syswarden audit
```

> [!NOTE]
> The audit tool interacts directly with the `syswarden-core` daemon via Unix Domain Sockets to validate idempotency and system integrity without shell-outs.

## Native Autocompletion (TAB)

SysWarden CLI is built with `cobra` and natively supports shell auto-completion for `bash`, `zsh`, `fish`, and `powershell`.
When installing SysWarden via `.deb` or `.rpm` packages, the completion script is automatically generated and placed into `/etc/bash_completion.d/syswarden`.

You can simply type `sudo syswarden ` and press `<TAB>` to see all available commands and flags.

## Replacing Fail2ban (Native WAAP L7 Engine)

Starting with v2.01.0, SysWarden completely replaces Fail2ban. It autonomously tails your application logs (Traefik, Nginx, Apache) in a lightweight asynchronous Goroutine, parsing for HTTP 401/403/404 errors.

To enable it, simply edit your configuration using `syswarden config` and fill in the following variables:

```bash
# Space-separated list of application access logs to tail
SYSWARDEN_BRUTEFORCE_LOGS="/var/log/traefik/access.log /var/log/nginx/*.log"
# Number of authentication failures allowed before ban
SYSWARDEN_BRUTEFORCE_THRESHOLD="5"
# Sliding window in seconds for the threshold
SYSWARDEN_BRUTEFORCE_WINDOW="60"
```

Once configured, run `syswarden reload` or `syswarden install`. You can safely uninstall Fail2ban (`apt-get purge fail2ban`) as SysWarden natively tracks these attacks in-memory without any OS resource bloat.

> [!TIP]
> **Pro Tip (Zero-Config WAAP Auto-Discovery)**: 
> By default, `SYSWARDEN_BRUTEFORCE_LOGS` is set to `"auto"`. SysWarden will intelligently scan your server and automatically monitor Nginx, Apache, Caddy, Traefik, or Lighttpd logs if they exist.
> If you prefer manual configuration, you can specify exact paths separated by a **space** (e.g. `/path/to/nginx.log /path/to/apache.log`), or use the **wildcard `*`** (e.g. `/var/log/nginx/*.log`).
> If left empty (`""`), the WAAP (L7) engine sleeps completely (0% CPU usage).

## Layer 2 Protection (MAC Blacklisting & Anti-ARP Flooding)

Starting with v2.01.11, SysWarden offers robust OSI Layer 2 protection to secure virtual instances (Docker, Proxmox) and physical LAN environments. This natively operates via `nftables` using the `netdev` and `arp` families.

```bash
# Enable OSI Layer 2 MAC Drop (Ingress Hook)
SYSWARDEN_ENABLE_L2="y"

# Space-separated list of infected/malicious MAC Addresses to silently drop hardware-wide
SYSWARDEN_MAC_BLACKLIST="00:11:22:33:44:55 AA:BB:CC:DD:EE:FF"

# Activate strict ARP Flooding protection (Limits ARP requests to 10/second to prevent network poisoning without breaking HA/VRRP)
SYSWARDEN_ARP_PROTECT="y"
```

## Local LAN Mode (Air-Gapped / Zero-Trust)

If SysWarden is installed on a strictly internal, non-exposed server (e.g., inside a private VLAN without NAT Port-Forwarding), you can explicitly enable LAN Mode.

```bash
SYSWARDEN_LAN_MODE="y"

# If you have a custom blocklist hosted internally:
SYSWARDEN_LIST_CHOICE="3"
SYSWARDEN_CUSTOM_URL="https://your-internal-server.local/custom_blocklist.txt"
```

When enabled, SysWarden intelligently skips the massive downloads of public OSINT blocklists (Data-Shield, GeoIP, ASN) to heavily conserve RAM and Bandwidth. It will strictly focus on internal Zero-Trust defenses: Advanced WAAP (L7) monitoring (SQLi, XSS, Brute-force), MAC/ARP protections (L2), and processing your Custom IP Lists (defined via the `SYSWARDEN_CUSTOM_URL` above).

## Uninstallation (Scorched Earth)

Securely teardown all iptables/nftables drops, Fail2ban jails, UI Dashboards, SQLite databases, Cron jobs, and IP datasets.

> [!CAUTION]
> This is a true Scorched Earth uninstallation. It actively flushes systemd journals and log files to prevent Ghost IPs from resurrecting during future installations, while explicitly protecting your Wazuh Agents and custom WireGuard configurations.

```bash
syswarden uninstall
```
