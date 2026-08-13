# Enterprise Cybersecurity Use Cases

This document illustrates 15 critical enterprise deployment scenarios (Use Cases), highlighting how to configure and leverage SysWarden's military-grade capabilities (HIDS/WAAP/L2-L7) via the `syswarden config` command.

> [!WARNING]
> **Disclaimer: Environment-Specific Adaptation**  
> The IP addresses, CIDR blocks, ASNs, GeoIP country codes, and application log paths provided in these use cases are **illustrative examples**. They must be rigorously adapted and tailored to reflect the exact topology, architecture, and requirements of your specific enterprise environment. Never blindly copy-paste values into a production environment without validating them against your infrastructure map.

> [!CAUTION]
> **Risk Analysis & Business Impact Assessment (BIA)**  
> Aggressive OSI Layer 3 filtering specifically GeoIP (`SYSWARDEN_ENABLE_GEO`) and ASN Blocking (`SYSWARDEN_ENABLE_ASN`) are powerful Zero-Trust measures. However, in an enterprise environment, they **must** be preceded by a formal Risk Analysis. Blocking entire countries or cloud providers (e.g., AWS, Azure) without prior traffic study can lead to critical denial of service for legitimate partners, API integrations, or remote employees. Always map your business workflows before enforcing wide-scale L3 drops.

---

## Part 1: Core Enterprise Cybersecurity Architecture

### 1. Zero-Trust Web Defense (WAAP L7 & L3 Global Intelligence)
**Context:** You host a critical e-commerce website exposed to the internet via Nginx. You are constantly subjected to vulnerability scanners (Nuclei, SQLmap), SQL injection attempts on your payment portal, and attacks from botnets.

**SysWarden Approach:**
A combination of the hardware firewall (L3) fueled by global Threat Intelligence and the WAAP engine (L7) to intercept complex malicious payloads.

**Configuration (Modular TOML):**
```toml
# /etc/syswarden/config/modules/99-user.toml
[core]
# Tag this server in the TUI to prevent confusion
profile_name = "Edge-Proxy-Public"

[network.blocklists]
# Enable Global OSINT blocklist (1 = Standard Data-Shield feed)
list_choice = "1"

[network.geo]
# Enable GeoIP Blocking and explicitly target hostile regions
enabled = true
blocked_countries = ["ru", "cn", "kp", "ir"]

[waap]
# Enable WAAP Auto-Discovery (Zero-Config)
# Dynamically tails logs and instantly blocks L7 payloads (SQLi, XSS, LFI)
bruteforce_logs = "auto"
bruteforce_threshold = 3
```

**Execution & Best Practices:**
```bash
# Hot-reload the configuration without dropping active connections
syswarden reload
# Monitor blocked attacks live
syswarden tui
```

> [!TIP]
> **Pro Tip (Zero-Overhead)**: Massive automated scans will be destroyed by the kernel (Nftables L3) via GeoIP and OSINT before even reaching Nginx. Only "clean" requests will reach Nginx, where the WAAP (L7) will analyze the HTTP payload in real-time with 0% CPU impact.

---

### 2. Air-Gapped LAN Protection & Anti-ARP Spoofing
**Context:** You are securing a strictly internal PostgreSQL database server (LAN). It has no internet access (Air-Gapped). You fear lateral movement or Man-in-the-Middle (ARP Spoofing) attacks if another machine on the local network is compromised.

**SysWarden Approach:**
Enable LAN mode (to save RAM by disabling external OSINT downloads) and strictly lock down the Data Link Layer (L2) via ARP protection.

**Configuration (Modular TOML):**
```toml
# /etc/syswarden/config/modules/99-user.toml
[core]
# Tag this air-gapped node in the TUI
profile_name = "AirGapped-DB-Primary"

[security.l2]
# Optimize RAM/CPU for isolated servers (Disables external feeds)
lan_mode = true

# Aggressive L2 Protection
enable_l2 = true
# Enable strict ARP request limiting (hardcoded at 10/sec) to prevent ARP Spoofing
arp_protect = true
```

> [!IMPORTANT]
> In `LAN_MODE`, SysWarden intelligently bypasses its external download routines, making it perfect for highly secure environments, SCADA systems, or isolated database clusters.

---

### 3. Hardened Micro-Segmentation (Docker & Zero-Trust)
**Context:** You run multiple Docker containers (API, Redis, Node.js) on a single host. Natively, Docker alters `iptables` and often exposes internal ports to the outside world, bypassing traditional firewalls like UFW.

**SysWarden Approach:**
SysWarden integrates natively into the `DOCKER-USER` chain via Nftables. All malicious IPs are intercepted **before** Docker routing occurs.

**Configuration (Modular TOML):**
```toml
# /etc/syswarden/config/modules/99-user.toml
[core]
# Identify this specific node in the fleet
profile_name = "Docker-Swarm-Node01"

[network.blocklists]
# Critical threat intelligence for cloud servers
list_choice = "2"

[network.asn]
# Radical blocking of Anonymous IP ranges and Cloud Hosters (AWS, Azure, Tor)
enabled = true
# Example: Block AS16509 (AWS) if they have no legitimate reason to call your API
blocked_asns = ["AS16509", "AS14061"]
```

**Execution & Best Practices:**
```bash
# Permanently whitelist your administration IP
syswarden whitelist 192.168.1.100
# Immediately ban an entire attacking subnet
syswarden block 10.50.0.0/16
```

---

### 4. SOC Integration (Rsyslog JSON & Discord Webhooks)
**Context:** Your Security Operations Center (SOC) team uses an enterprise SIEM and collaborates on Discord. You require real-time telemetry of all incidents (L3 and L7) to trigger your Incident Response playbooks (SOAR).

**SysWarden Approach:**
Transmit WAAP telemetry in native JSON format via UDS (Unix Domain Socket) to Rsyslog, with TLS encryption to the SIEM, combined with instant Discord Webhook alerts.

**Configuration (Modular TOML):**
```toml
# /etc/syswarden/config/modules/40-integrations.toml
[integrations.webhooks]
# Webhook Configuration
enabled = true
discord_url = "https://discord.com/api/webhooks/your_token"

[integrations.siem]
# SIEM Integration (Syslog/JSON Transmission)
enabled = true
ip = "192.168.1.200"
port = "6514"
protocol = "tls"

# CA Certificate to force strict TLS encryption (CWE-319 Mitigation)
tls_ca = "/etc/ssl/certs/siem-ca.crt"
```

> [!TIP]
> The Rsyslog bridge will natively forward the `/var/log/syswarden/waf.json` file via the `imfile` module. Your SIEM will ingest structured logs (Action, IP, Jail, HTTP Payload) without needing complex Regex parsing.

---

### 5. High Availability Cluster (HA Sync)
**Context:** You own a Load Balancer infrastructure distributed across two nodes. If an attacker strikes Node 1, they must be banned on Node 2 instantly before they attempt to bypass defenses via DNS Round-Robin.

**SysWarden Approach:**
Activate the HA Cluster orchestrator. Nodes dynamically share the state of their memory ban tables securely over SSH.

**Configuration (Modular TOML): (On Node 1, pointing to Node 2)**
```toml
# /etc/syswarden/config/modules/40-integrations.toml
[core]
# Identify the node in the cluster
profile_name = "HA-Cluster-Node1"

[integrations.ha]
# Enable Cluster Synchronization
enabled = true
peer_ips = ["10.0.0.2"]
peer_port = 62026
```

> [!IMPORTANT]
> IPs received from the HA peer will be categorized under the special `[HA-Cluster]` Jail. This prevents infinite network synchronization loops while guaranteeing instant cross-node mitigation.

---

## Part 2: Enterprise Applications & Infrastructure

### 6. GitLab / CI-CD Pipeline Protection
**Context:** You host a self-managed GitLab instance for enterprise CI/CD. It is a high-value target for source code theft and SSH brute-force attacks on git repositories.

**SysWarden Approach:**
Monitor SSH authentication natively (port 22) and utilize WAAP L7 protection to mitigate Remote Code Execution (RCE) attempts on the GitLab web interface.

**Configuration (Modular TOML):**
```toml
# /etc/syswarden/config/modules/30-waap.toml
[core]
# Ensure SSH port is actively monitored (leave empty for auto-detect)
ssh_port = ""

[waap]
# Rapidly ban bruteforcers
bruteforce_threshold = 4
# Explicitly monitor GitLab's custom embedded Nginx logs
bruteforce_logs = "/var/log/gitlab/nginx/gitlab_access.log"
```

---

### 7. ERP / CRM Systems (e.g., Odoo, SAP)
**Context:** Your enterprise ERP contains highly sensitive financial data. It is only utilized by internal employees and should never be accessible from cloud data centers or automated scrapers.

**SysWarden Approach:**
Following a rigorous Risk Analysis verifying that no legitimate third-party API depends on these cloud networks, enforce strict ASN blocking to prevent automated scraping or corporate espionage. Explicitly whitelist your corporate subnets.

**Configuration (Modular TOML):**
```toml
# /etc/syswarden/config/modules/99-user.toml
[network.asn]
enabled = true
# Block DigitalOcean, OVH, AWS, Azure, and Google Cloud ASNs
blocked_asns = ["AS14061", "AS16276", "AS16509", "AS8075", "AS15169"]

[waap]
# Explicitly monitor the ERP's custom application logs for L7 exploits
bruteforce_logs = "/var/log/odoo/odoo-server.log /var/log/nginx/access.log"
```

**Execution & Best Practices:**
```bash
# Manually whitelist your company's VPN/Office CIDR to guarantee access
syswarden whitelist 198.51.100.0/24
```

---

### 8. Active Directory / LDAP Integrations
**Context:** You are running an exposed authentication bridge (e.g., FreeIPA or an LDAP proxy). Only specific branch offices should communicate with it.

**SysWarden Approach:**
Utilize SysWarden's strict CIDR whitelisting combined with the `Catch-All` mechanism to explicitly drop all unauthorized connection attempts silently without returning TCP RST packets.

**Execution & Best Practices:**
```bash
# Whitelist the entire branch office subnet (O(1) Kernel matching)
syswarden whitelist 10.200.0.0/16
```

---

### 9. Kubernetes Ingress Nodes (Host-Level Defense)
**Context:** You are running a Kubernetes cluster (e.g. AWS Graviton/ARM64 or standard x86_64). You want to drop massive botnets and vulnerability scanners at the Host OS level before the traffic even reaches the K8s Ingress Controller (which consumes excessive memory under heavy load).

**SysWarden Approach:**
Deploy SysWarden on the bare-metal worker nodes running the Ingress. SysWarden acts as a hyper-efficient kernel proxy shield.

**Configuration (Modular TOML):**
```toml
# /etc/syswarden/config/modules/99-user.toml
[core]
# Explicitly name the K8s node in the TUI
profile_name = "K8s-Ingress-Node"

[network.blocklists]
# Enable Data-Shield (Choice 1) to block known bad IPs instantly
list_choice = "1"

# Enable Spamhaus ASN Drop list for extra botnet protection
# Note: Spamhaus integration is managed within the network ASN module natively.

[waap]
# Explicitly monitor the Ingress controller access logs
bruteforce_logs = "/var/log/ingress-nginx/access.log"
```

---

### 10. Enterprise Mail Servers (Postfix/Dovecot)
**Context:** Your mail server is constantly hammered by dictionary attacks attempting to guess employee passwords via SMTP/IMAP.

**SysWarden Approach:**
Tail the mail logs natively. SysWarden’s engine replaces Fail2ban entirely and bans SMTP brute-forcers instantly.

**Configuration (Modular TOML):**
```toml
# /etc/syswarden/config/modules/30-waap.toml
[waap]
# Add mail logs to the monitoring queue alongside web logs
bruteforce_logs = "auto /var/log/mail.log"
bruteforce_threshold = 5
```

---

## Part 3: Web Stacks, Databases, and Developer Workflows

### 11. WordPress / CMS Hosting
**Context:** You host WordPress sites. They are plagued by `xmlrpc.php` abuse, `wp-login.php` brute-force, and malicious plugins causing SQL injections.

**SysWarden Approach:**
Zero-Config WAAP natively detects SQL injections (e.g., `union select`) and Cross-Site Scripting (XSS) in the URL payloads without breaking legitimate WordPress functionalities.

**Configuration (Modular TOML):**
```toml
# /etc/syswarden/config/modules/99-user.toml
[waap]
# Auto-discovery will find Nginx/Apache logs automatically
bruteforce_logs = "auto"

[network.blocklists]
list_choice = "1"
```

> [!TIP]
> WAAP's substring matching is significantly faster than ModSecurity. It immediately intercepts `../../wp-config.php` (LFI) attempts without requiring complex rulesets.

---

### 12. Public API Gateways (REST/GraphQL)
**Context:** You have a public-facing API. You want to prevent attackers from using tools like `sqlmap` or `zgrab` to enumerate your endpoints.

**SysWarden Approach:**
SysWarden natively detects the signatures of popular hacking tools (Nuclei, Masscan, SQLmap) within the HTTP traffic and enforces an immediate, permanent hardware ban.

**Configuration (Modular TOML):**
```toml
# /etc/syswarden/config/modules/30-waap.toml
[waap]
bruteforce_logs = "auto"
# Strict threshold to block API enumeration instantly
bruteforce_threshold = 2
```

---

### 13. Database Servers (MySQL / PostgreSQL)
**Context:** Your database is on a dedicated VPS. It should only be queried by your Web Server VPS. Any other connection attempt is inherently malicious.

**SysWarden Approach:**
Ensure the `Catch-All` rule (default behavior in SysWarden's firewall backend) silently drops all internet noise hitting closed or unprotected ports. Only explicitly whitelisted IPs will be allowed through seamlessly.

**Configuration (Modular TOML):**
```toml
# /etc/syswarden/config/modules/00-core.toml
[core]
# Hardening mode strictly secures the OS
hardening_enabled = true
```

**Execution & Best Practices:**
```bash
# Whitelist the Web Server IP via CLI
syswarden whitelist 203.0.113.50
# Check the Live Alerts to verify malicious connections are dropped
syswarden alerts
```

---

### 14. React/Vue.js Frontend with Node.js Backend
**Context:** You run a modern SPA (Single Page Application) served by Nginx, routing API requests to a Node.js backend.

**SysWarden Approach:**
SysWarden monitors the Nginx reverse proxy logs. Because the WAAP Engine parses logs asynchronously, your Node.js backend experiences zero latency overhead while remaining fully protected from L7 exploits.

**Configuration (Modular TOML):**
```toml
# /etc/syswarden/config/modules/30-waap.toml
[waap]
# Fully optimized for asynchronous web stacks
bruteforce_logs = "auto"
bruteforce_window_seconds = 120
```

---

### 15. Developer / Staging Environments
**Context:** A staging server where developers frequently trigger 404 errors while building features, or use weird payloads for testing. You don't want them getting banned accidentally.

**SysWarden Approach:**
Utilize the configuration variable `SYSWARDEN_WHITELIST_IPS` to permanently protect the corporate IP range, ensuring developers are immune to WAAP blockades during active testing.

**Configuration (Modular TOML):**
```toml
# /etc/syswarden/config/modules/99-user.toml
[network]
# Permanently whitelist the developer office IPs in the core config
whitelist_ips = ["203.0.113.100", "203.0.113.101"]

[waap]
# Increase the threshold for 404/403 errors during active development
bruteforce_threshold = 50
```

---

## Part 4: Zero-Trust Governance & Independent Whitelisting (Default-Deny)

> [!CAUTION]
> **Governance & Compliance Prerequisite**  
> Implementing a Zero-Trust Strict ALLOW policy (Default-Deny) is a radical architectural shift. A formal Risk Analysis and Business Impact Assessment (BIA) approved by the CISO/Governance Board is mandatory. By explicitly defining `SYSWARDEN_GEO_ALLOWED` or `SYSWARDEN_ASN_ALLOWED`, the firewall universally drops all other global traffic at the hardware layer. Ensure all third-party dependencies, API callbacks (e.g., Stripe, PayPal), and monitoring probes (e.g., Datadog, UptimeRobot) are securely mapped and whitelisted beforehand.

### 16. Independent National Infrastructure (Strict GeoIP Allow)
**Context:** You operate a strictly domestic governmental portal or regional utility service. Compliance (e.g., NIS2, ISO 27001) and risk analysis mandate that the service must be entirely invisible and inaccessible to foreign IP space to mitigate state-sponsored DDoS and targeted APT reconnaissance.

**SysWarden Approach:**
Enforce absolute Zero-Trust Geo-Fencing. By populating the `SYSWARDEN_GEO_ALLOWED` variable, SysWarden drops the entire world at Layer 3 with O(1) latency, permitting only traffic originating from the authorized domestic territories.

**Configuration (Modular TOML):**
```toml
# /etc/syswarden/config/modules/10-network.toml
[network.geo]
# Disable classic module to prevent redundant memory allocation
enabled = false
# Zero-Trust Strict ALLOW: Only accept traffic from France (FR) and Germany (DE)
allowed_countries = ["FR", "DE"]
```

---

### 17. B2B Financial API Lock-Down (Strict ASN Allow)
**Context:** Your enterprise exposes a high-value B2B financial API endpoint. Risk analysis dictates that this endpoint must only be queried by three specific corporate partners operating out of known, static datacenters. The public internet must be entirely blocked.

**SysWarden Approach:**
Instead of managing thousands of individual partner IPs, SysWarden restricts access exclusively to the Autonomous System Numbers (ASNs) owned by your partners. Any IP outside of these specific ASNs is violently dropped by Nftables.

**Configuration (Modular TOML):**
```toml
# /etc/syswarden/config/modules/10-network.toml
[network.asn]
# Disable classic module to prevent redundant memory allocation
enabled = false
# Zero-Trust Strict ALLOW: Only accept traffic from these specific ASNs
allowed_asns = ["AS1234", "AS5678", "AS91011"]
```

---

### 18. Hybrid Independence with L7 Enforcement (GeoIP Allow + WAAP Override)
**Context:** A regional European bank requires web traffic to be restricted strictly to EU member states (L3 Governance). However, the CISO risk assessment identifies that domestic compromised botnets (e.g., infected IoT devices within the allowed countries) could still launch SQL Injections or Brute-Force attacks against the banking portal.

**SysWarden Approach:**
SysWarden establishes the baseline perimeter by dropping all non-EU traffic via hardware Nftables (Zero-Trust L3). Simultaneously, the autonomous WAAP Engine (L7) actively monitors the allowed domestic traffic. If a whitelisted domestic IP attempts an exploit, the WAAP retains absolute independence: it intercepts the malicious payload, instantly overrides the whitelist via the `banned_ips` set, and reports the breach to the SIEM.

**Configuration (Modular TOML):**
```toml
# /etc/syswarden/config/modules/99-user.toml
[network.geo]
# L3 Hardware Lock-down (Only allow specific EU countries)
enabled = false
allowed_countries = ["FR", "DE", "IT", "ES", "BE", "LU"]

[waap]
# L7 WAAP Active Monitoring (Ensuring malicious domestic IPs are still banned)
bruteforce_logs = "auto"
bruteforce_threshold = 3
```

**Execution & Best Practices:**
```bash
# Verify the strict ALLOW deployment and L7 telemetry status
syswarden audit
```

---

## Part 3: FreeBSD 14+ Enterprise Cyber Defense Architectures

### 19. Securing Jails with Native PF (Packet Filter) Routing
**Context:** Your enterprise leverages FreeBSD 14+ Jails for high-density microservices. Unlike Linux Docker, Jails natively share or securely virtualize the network stack (VNET). You need to ensure that hostile IPs are dropped at the host level before reaching the exposed microservices running inside the Jails.

**SysWarden Approach:**
SysWarden natively hooks into the FreeBSD `pf` (Packet Filter) engine. By defining dynamic `<syswarden_blacklist>` and `<banned_ips>` tables, SysWarden blocks threats at the host OS perimeter (L3), shielding all downstream Jails without requiring complex NAT bridging or manual rule replication within each Jail.

**Configuration (Modular TOML):**
```toml
# /etc/syswarden/config/modules/99-user.toml
[network.blocklists]
# Global Threat Intel blocking for FreeBSD
list_choice = "1"

[network.geo]
enabled = true
blocked_countries = ["ru", "cn", "kp"]

[waap]
# The WAAP automatically protects exposed Jail ports (e.g., Nginx running in a Jail)
bruteforce_logs = "/var/log/nginx-jail/access.log"
bruteforce_threshold = 5
```

---

### 20. FreeBSD ZFS Storage Appliance Ransomware Shield
**Context:** A critical TrueNAS/FreeBSD storage appliance utilizing ZFS is accessible over the internal network. You need to defend the administration interface (HTTPS) and SSH access against brute-force attacks and lateral movement from potentially compromised internal segments.

**SysWarden Approach:**
By deploying SysWarden locally on the FreeBSD storage node, the Go engine continuously tails the authentication logs (`/var/log/auth.log`). Any brute-force attempts on SSH are intercepted, and the attacking IP is instantly pushed into the PF `<banned_ips>` table, effectively isolating the storage appliance from the infected subnet.

**Configuration (Modular TOML):**
```toml
# /etc/syswarden/config/modules/99-user.toml
[security.l2]
# Optimized for isolated storage arrays (no external OSINT downloads)
lan_mode = true

[core]
# Explicit FreeBSD SSH Port protection
ssh_port = "22"

[waap]
bruteforce_logs = "auto"
```

---

### 21. High-Speed BGP Router Defense (FreeBSD & FRR)
**Context:** A FreeBSD 14+ server acts as an edge router running FRRouting (FRR) using BGP. It is subjected to constant BGP hijacking attempts, SYN floods on exposed management ports, and scanning from malicious ASNs.

**SysWarden Approach:**
SysWarden directly orchestrates `pf` to enforce strict ASN blocking at the edge. The integration creates a hardware-level drop for any packets originating from blacklisted ASNs or known malicious IPs (Data-Shield) before they consume FRR routing resources. The Go engine applies these millions of CIDRs cleanly into PF tables.

**Configuration (Modular TOML):**
```toml
# /etc/syswarden/config/modules/99-user.toml
[network.asn]
# Drop hostile ASNs (e.g., known bulletproof hosters) at the edge router
enabled = true
blocked_asns = ["AS12345", "AS98765"]

[network.blocklists]
# Sync global blocklists into PF tables
list_choice = "1"
```

---

## Part 4: Insider Threat & Honeyports (Zero-Trust)

### 22. Silently Tracking Compromised Administrators (Shadow Mode)
**Context:** An internal infrastructure administrator's machine has been compromised by malware or a malicious insider. The attacker is attempting to scan the internal network, perform brute-force attacks, or exploit web vulnerabilities (L7). Because the administrator's IP is globally whitelisted (`SYSWARDEN_WHITELIST_IPS`) to prevent accidental service lockouts, traditional IDS/IPS systems might ignore or bypass their traffic.

**SysWarden Approach:**
SysWarden's native **Shadow Mode** actively monitors whitelisted IPs. Instead of enforcing a ban that would disrupt legitimate operations, any malicious L7 WAAP triggers or L3 Honeyport hits originating from the whitelisted IP will silently generate a `SHADOW-ALERT`. 

**Configuration (Modular TOML):**
```toml
# /etc/syswarden/config/modules/99-user.toml
[network]
# Whitelist the administrator subnet
whitelist_infra = true
whitelist_ips = ["10.0.50.0/24"]

[integrations.webhooks]
# Enable webhooks for silent alerting
enabled = true
slack_url = "https://hooks.slack.com/services/YOUR_WORKSPACE_ID/YOUR_CHANNEL_ID/YOUR_SECRET_TOKEN"

[security]
# Configure Honeyports to trap lateral movement scanners
honeyports = ["6379", "3306", "27017", "5432"]
```

**Execution & Best Practices:**
```bash
# The SOC monitors the live feed for ORANGE alerts
syswarden alerts
```
> [!TIP]
> The SOC immediately receives a Slack/Discord notification explicitly tagged `[SOC-ALERT] INSIDER THREAT DETECTED` and can isolate the compromised administrator's machine out-of-band without dropping critical production connections.

---

### 23. Decoy Database Traps (L3 Kernel Lures)
**Context:** You want to proactively catch unauthorized internal lateral movement targeting typical database infrastructure. 

**SysWarden Approach:**
Deploy **Honeyports** directly at the kernel perimeter (Nftables/PF) on a standard application node. By exposing fake database ports, any internal scanner (e.g., Nmap) or automated ransomware worm that touches these ports is instantly trapped.

**Configuration (Modular TOML):**
```toml
# /etc/syswarden/config/modules/20-security.toml
[security]
# Expose decoy ports for Redis, MySQL, MongoDB, and PostgreSQL
honeyports = ["6379", "3306", "27017", "5432"]
```

> [!IMPORTANT]
> If a non-whitelisted internal IP connects to these ports, they are **instantly and permanently banned** at OSI Layer 3. If a whitelisted IP connects, it triggers a **Shadow Alert**. External IPs scanning the internet are caught identically and dropped before reaching the application layer.
