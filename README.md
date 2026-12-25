<img src="assets/app.png" alt="Switch Health Parser" width="76">

# Switch Health Parser

Audit Cisco IOS and IOS-XE switches from saved CLI captures or read-only SSH sessions. Score six operational health domains, inspect CIS/STIG security and hardware findings against raw command evidence, and export PDF, CSV, and JSON reports for network engineering teams.

[![Version](https://img.shields.io/badge/version-2.4.1-0078D4.svg)](CHANGELOG.md)
[![Platform](https://img.shields.io/badge/platform-Windows%20%7C%20Linux-555555.svg)](#download)
[![Runtime](https://img.shields.io/badge/.NET-10.0-512BD4.svg)](https://dotnet.microsoft.com/)
[![License](https://img.shields.io/badge/license-Freeware%20EULA-brightgreen.svg)](EULA.txt)
[![Developer](https://img.shields.io/badge/developer-Yash%20Nalawde-blue.svg)](#support-and-license)

---

[Download](#download) · [Quickstart](#quickstart) · [Command Guide](#command-guide) · [Scoring & Security](#scoring-and-evidence) · [Credential Vault](#credential-vault) · [Deliverables](#deliverables) · [Changelog](CHANGELOG.md) · [Support](#support-and-license)

![Switch Health Parser Dashboard in Dark Mode showing the executive health score, domain gauges, and priority findings](assets/screenshots/dashboard-dark.png)

*Executive Dashboard in Dark Mode using synthetic Catalyst switch telemetry. Unassessed domains show `N/A` and never inflate the composite health score.*

<details>
<summary><b>View Light Mode appearance</b></summary>

![Switch Health Parser Dashboard in Light Mode](assets/screenshots/dashboard-light.png)

</details>

<details>
<summary><b>View Settings and About &amp; System</b></summary>

| Dark | Light |
|:---:|:---:|
| ![Settings in Dark Mode](assets/screenshots/settings-dark.png) | ![Settings in Light Mode](assets/screenshots/settings-light.png) |
| ![About and System in Dark Mode](assets/screenshots/about-dark.png) | ![About and System in Light Mode](assets/screenshots/about-light.png) |

![About and System with developer links and expanded release changelog](assets/screenshots/about-changelog-dark.png)

</details>

> [!NOTE]
> **What's New in v2.4.1** (25 December 2026)
> - **New terms:** installing this update means you agree to the new [terms](EULA.txt). Every package now carries them, together with the licences of the parts made by others.
> - **.NET 10:** the program runs on .NET 10, which is packed inside.
> - **Unused fonts removed:** six Microsoft fonts and two sample fonts came with the PDF part. PDF reports look the same.
> - [View complete release history in the Changelog](CHANGELOG.md)

---

<a id="download"></a>

## Download

All packages bring the .NET 10 runtime with them; nothing else has to be installed.

By downloading or using Switch Health Parser you agree to its [terms](EULA.txt). Licences of the parts made by others are in [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt).

| Platform | Architecture | Package | How to Start |
| :--- | :--- | :--- | :--- |
| **Windows** | x64 (Installer) | [`SwitchHealthParser_Setup.exe`](https://github.com/LazyAutomatar/Switch-Health-Parser/releases/download/v2.4.1/SwitchHealthParser_Setup.exe) | Run the setup wizard; launch **Switch Health Parser** from Start or Desktop. |
| **Windows** | x64 (Portable) | [`SwitchHealthParser-win-x64.zip`](https://github.com/LazyAutomatar/Switch-Health-Parser/releases/download/v2.4.1/SwitchHealthParser-win-x64.zip) | Extract the ZIP and run `SwitchHealthParser.exe`. |
| **Linux** | x64 | [`SwitchHealthParser-linux-x64.tar.gz`](https://github.com/LazyAutomatar/Switch-Health-Parser/releases/download/v2.4.1/SwitchHealthParser-linux-x64.tar.gz) | Extract and run `./install.sh` (see below). |
| **Linux** | ARM64 | [`SwitchHealthParser-linux-arm64.tar.gz`](https://github.com/LazyAutomatar/Switch-Health-Parser/releases/download/v2.4.1/SwitchHealthParser-linux-arm64.tar.gz) | Extract and run `./install.sh`. Built the same way, not yet tried on an ARM computer. |

> [!IMPORTANT]
> There is no macOS download at the moment.
>
> The Windows files of v2.4.1 are not signed with the usual certificate, so Windows may show an "unknown publisher" warning. `update_manifest.json` in the release holds the SHA-256 checksum of the installer.

[Browse all releases](https://github.com/LazyAutomatar/Switch-Health-Parser/releases)

### Install on Linux

1. Download `SwitchHealthParser-linux-x64.tar.gz` from the table above.
2. Extract the archive and run the installer (no `sudo` required):
   ```bash
   tar -xzf SwitchHealthParser-linux-x64.tar.gz
   cd linux-x64
   ./install.sh
   ```
3. Start the app by running `switchhealthparser` (or `~/.local/bin/switchhealthparser` if `~/.local/bin` is not in your `PATH`), or launch **Switch Health Parser** from your applications menu.
4. To update, extract the newer archive and run `./install.sh` again; your saved credentials and logs remain untouched.
5. To uninstall without removing your saved data, run `~/.local/share/switch-health-parser/uninstall.sh` (or `./uninstall.sh` from the extracted folder).

> [!TIP]
> - **Appearance & High-DPI Scaling:** Toggle Dark, Light, or System Default under **Settings** or from the title bar. Use <kbd>Ctrl</kbd> + <kbd>+</kbd>, <kbd>Ctrl</kbd> + <kbd>-</kbd>, <kbd>Ctrl</kbd> + <kbd>0</kbd>, or the header zoom pill to adjust scaling on compact displays.
> - **Updates:** When a new release is published, an **Update** pill appears in the title bar and **About & System** shows it. On Windows the program downloads the installer, checks its SHA-256 checksum and starts it. On Linux, download the new archive and run `./install.sh` again.

---

<a id="quickstart"></a>

## Quickstart

```text
  ┌─────────────────────┐      ┌─────────────────────┐      ┌─────────────────────┐      ┌─────────────────────┐
  │ 1. Ingest / Connect │ ───► │ 2. Normalize & Audit│ ───► │ 3. Inspect Evidence │ ───► │ 4. Export Reports   │
  │ Offline Log / SSH   │      │ 6 Domains & CIS/STIG│      │ Filters & Raw CLI   │      │ PDF, CSV, JSON      │
  └─────────────────────┘      └─────────────────────┘      └─────────────────────┘      └─────────────────────┘
```

1. **Choose an Input Mode:**
   - **Live SSH Audit:** Open **Assessments → Live SSH Audit**, enter the switch IP/hostname, port (`22`), username, password, and optional enable secret (or apply a preset from **Credentials**), then click **Run Live SSH Audit**.
   - **Offline Captures:** Open **Assessments → Offline Captures**, click **Browse Files...** to select `.txt`, `.log`, `.cfg`, `.conf`, or `.zip` captures, and click **Run Offline Audit**.
2. **Review Executive Health:**
   - The **Dashboard** displays the switch profile (hostname, model, OS version, serial number, minimum command coverage %), composite score, severity counts, and per-domain health bars.
3. **Inspect Findings & Remediation:**
   - Open **Diagnostics**, filter by domain or severity (`Critical`, `Warning`, `Info`, `Pass`), search by Rule ID or compliance reference, copy remediation commands, and inspect the backing CLI output.
4. **Export Deliverables:**
   - Export publication-ready **PDF**, **CSV**, or **JSON** reports directly from **Dashboard** or **Diagnostics**.

> [!NOTE]
> **Read-Only SSH Safety Guard:**
> Live SSH sessions strictly permit `terminal length 0`, `show ...`, and `dir ...` commands. Any configuration, write, copy, erase, or reload command is rejected before transmission.

---

<a id="command-guide"></a>

## Command Guide

**No minimum command threshold is required to generate an audit.** Partial captures and standalone `show running-config` files are evaluated honestly, with uncaptured domains shown as `N/A`.

From **Assessments → Commands Guide**, copy either command suite in one click:

| Suite | Command Count | Coverage & Purpose |
| :--- | :---: | :--- |
| **Minimum Enterprise Suite** | **16** | `terminal length 0` plus 15 core `show` commands covering chassis version, running-config, StackWise members, environment, CPU, memory, port status, error counters, optical DOM, trunks, STP summary/inconsistent ports, VTP, logging, and NTP. |
| **Complete Enterprise SSH Suite** | **36** | Adds `show inventory`, `show switch stack-ports`, `show env power`/`fan`, `show file systems`, `show ip interface brief`, `show interfaces switchport`, `show vlan brief`, `show mac address-table`, `show spanning-tree active`, `show vtp password`, `show etherchannel summary`, `show cdp neighbors`, `show ip dhcp snooping`, `show access-lists`, `show license`, `show ip bgp summary`, `show ip ospf neighbor`, `show standby brief`, `show aaa servers`, and `show ntp associations`. |

```text
CORE-SW01#show version
CORE-SW01 uptime is 42 days, 6 hours, 18 minutes
Model number : C9300-48P
System serial number : FCW2240G0AB
CORE-SW01#show interfaces transceiver detail
Port      Temp    Voltage Current  Tx Power  Rx Power
--------- ------- ------- -------- --------- ---------
Gi1/0/48  34.2    3.29    18.4     -2.4      -4.1
```

> [!IMPORTANT]
> **Preserve Prompts and Unsupported Output Responses:**
> Keep device prompts (for example `SWITCH#`) and command rejection lines (such as `% Invalid input detected`) intact in saved transcripts so command normalization and coverage calculation distinguish unsupported commands from missing evidence.

---

<a id="scoring-and-evidence"></a>

## Scoring, Diagnostics, and Evidence

Each assessed domain begins at `100` points and applies tiered, capped deductions so a single noisy category cannot mask findings in other domains:

| Finding Severity | Deduction per Finding | Domain Cap | Operational Meaning |
| :--- | :---: | :---: | :--- |
| **CRITICAL** | `-15` pts | `-60` pts | Immediate security exposure or service-impacting fault (Type 7/plaintext passwords, HTTP enabled, VTY telnet, CRC/FCS errors, StackWise half-ring, PSU/fan failure, high CPU/memory). |
| **WARNING** | `-5` pts | `-30` pts | Missing hardening or degraded resilience (Type 5 MD5 hashes, missing VTY banner/ACL details, Native VLAN 1 trunks, unsynchronized NTP, abnormal reload history, BGP/FHRP peer issues). |
| **INFO** | `-1` pt | `-10` pts | Best-practice advisories (password min-length, login brute-force throttling, DAI, unpruned `1-4094` trunks, single NTP server). |
| **PASS** | `0` pts | — | Verified compliant control backed by captured evidence. |

$$\text{Composite Score} = \sum_{d \in \text{Assessed Domains}} \left(\text{Score}_d \times \frac{w_d}{\sum_{k \in \text{Assessed}} w_k}\right)$$

| Diagnostic Domain | Weight | Coverage Highlights |
| :--- | :---: | :--- |
| **Security & Compliance Auditing** | `25%` | CIS/STIG rules (`SEC-*`): AAA, `show aaa servers`, Type 7/plaintext/Type 5 credentials, SSHv2, login banners, legacy services, SNMPv1/v2c/v3, VTY/console timeouts & ACLs, DTP, DHCP Snooping, DAI. |
| **Spanning Tree & Layer 2 Topology** | `20%` | Rogue Root Bridge detection, PVST vs Rapid-PVST/MST, BPDU Guard default, inconsistent ports, VTP Server/revision/password, EtherChannel member state, syslog MAC flapping. |
| **Optical & Physical Interface Diagnostics** | `20%` | Optical DOM Rx/Tx alarms/warnings (header-safe), tabular FCS/CRC/alignment/late-collision counters, err-disabled ports, connected half-duplex/10/100 links, link flap churn. |
| **Hardware, Power & Environmental** | `15%` | StackWise member readiness & ring redundancy, PSU faults, cooling fans, thermal alarms (threshold-legend safe), CPU 5s/5m load, processor memory exhaustion, flash free space, recent reload forensics. |
| **System Management & Logging Health** | `10%` | External SIEM `logging host`, forensic datetime timestamps, syslog buffer size, `MALLOCFAIL`/`CPUHOG` anomalies, NTP sync, Smart Licensing, unsaved config drift. |
| **Routing & SVI Hardening** | `10%` | OSPF stuck adjacencies & area MD5 auth, BGP non-established peers by IP, HSRP/VRRP failover groups, DHCP pool DNS checks, SVI `no ip redirects` / `no ip proxy-arp` / `no ip directed-broadcast`. |

**Health Grades:** `OPTIMAL` ($\ge 90$, $0$ Critical; `PARTIAL` if minimum command coverage $< 50\%$), `STABLE` ($\ge 75$), `DEGRADED` ($50 - 74.9$), `CRITICAL` ($< 50$).

---

<a id="credential-vault"></a>

## Encrypted Credential Vault

Store SSH logins and optional enable secrets locally in **Credentials** using a portable **AES-256-GCM** vault derived via **PBKDF2-SHA256** (600,000 iterations) with a user-defined master password (minimum 12 characters).

- **Quick Presets:** Apply any unlocked vault profile directly to **Assessments → Live SSH Audit**.
- **Automatic Failover:** When enabled, live SSH audits fall back through unlocked vault presets if primary credentials are rejected.
- **Memory Hygiene:** Locking the vault or exiting the application immediately zeroes derived key material from memory.
- **Secret Redaction:** Evidence snippets and exported diagnostics automatically mask Type 7/plaintext passwords, enable secrets, SNMP communities, and AAA keys as `[REDACTED]`.

---

<a id="deliverables"></a>

## Deliverables

| Format | Contents | Audience |
| :--- | :--- | :--- |
| **PDF** (`.pdf`) | Executive scorecard, device profile, coverage summary, severity breakdown, and sorted findings with remediation guidance. | Site engineering teams, management, and change review boards. |
| **CSV** (`.csv`) | Tabular export (`RuleId`, `Severity`, `Domain`, `Component`, `Item`, `Description`, `Remediation`, `Command`, `ComplianceRef`, redacted `EvidenceSnippet`). | Spreadsheet tracking, remediation ticketing, and compliance sign-off. |
| **JSON** (`.json`) | Structured assessment payload including device profile, domain/overall scores, coverage notes, findings, and command outputs. | Automation pipelines, archival records, and programmatic review. |

---

<a id="support-and-license"></a>

## Support and License

Switch Health Parser is distributed as **closed-source freeware** for personal and commercial use. See [LICENSE.md](LICENSE.md) and [EULA.txt](EULA.txt) for full terms.

- **Developer:** Yash Nalawde ([LinkedIn](https://www.linkedin.com/in/yash-nalawde) · [Buy Me a Coffee](https://buymeacoffee.com/yashn0303))
- **Bug Reports & Feature Requests:** [GitHub Issues](https://github.com/LazyAutomatar/Switch-Health-Parser/issues) — include the application version, operating system, and sanitized CLI excerpts when reporting an issue.
