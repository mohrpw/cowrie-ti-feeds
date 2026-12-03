# cowrie-ti-feeds

Automated defensive Threat-Intelligence blocklists and DNS RPZ feeds (**TLP:CLEAR**) generated from passive SSH/Telnet honeypot telemetry.

## 1. Purpose
This repository publishes machine-readable Indicators of Compromise (IoCs) observed in active malware delivery and command-and-control (C2) infrastructure for defensive security operations, firewalling, DNS RPZ filtering, and threat research. All feeds are published under **TLP:CLEAR**.

## 2. Contents & Automatic Aging
- **Metadata only — no malware binaries:** This repository exclusively contains plain-text IoC lists and JSON metadata (`rpz.zone`, `c2_ips.txt`, `dropper_urls.txt`, `sha256.txt`, `manifest.json`). Executable payloads are never hosted or distributed here.
- **No scanner/source IPs:** Opportunistic SSH/Telnet scanner source IPs are strictly excluded; IP and domain feeds contain verified payload-delivery or C2 infrastructure only, with shared hosting/CDN infrastructure separated from blanket IP/domain blocks.
- **Automatic expiration (aging from `last_seen`):**
  - `c2_ips.txt`: **14 days**
  - `dropper_urls.txt`: **14 days**
  - `rpz.zone` (domains): **30 days**
  - `sha256.txt` (verified payload hashes): **90 days**

## 3. False Positives & Removal Requests
Some listed entries may originate from compromised third-party servers that have since been cleaned by their operators. Outdated entries expire automatically according to the aging schedule above. If you believe an active entry is a false positive or has already been remediated, please open a **GitHub Issue** in this repository with the affected indicator for expedited review and removal.

## 4. Disclaimer
All feeds and metadata are provided **"as-is"** without warranty of any kind, express or implied. Consumers are solely responsible for validating indicators against their own allowlists and operational policies before enforcing automated blocks in production firewalls or DNS resolvers.
