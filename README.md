<img src="assets/app.png" alt="Switch Health Parser" width="76">

# Switch Health Parser

Audit Cisco IOS and IOS-XE switches from saved CLI captures or read-only SSH sessions. Score six operational health domains, inspect CIS/STIG security and hardware findings against raw command evidence, and export PDF, CSV, and JSON reports for network engineering teams.

[![Version](https://img.shields.io/badge/version-2.5.0-0078D4.svg)](CHANGELOG.md)
[![Platform](https://img.shields.io/badge/platform-Windows%20%7C%20Linux%20%7C%20macOS-555555.svg)](#download)
[![Runtime](https://img.shields.io/badge/.NET-10.0-512BD4.svg)](https://dotnet.microsoft.com/)
[![License](https://img.shields.io/badge/license-Freeware%20EULA-brightgreen.svg)](EULA.txt)
[![Developer](https://img.shields.io/badge/developer-Yash%20Nalawde-blue.svg)](#support-and-license)

---

[Download](#download) · [Quickstart](#quickstart) · [Command Guide](#command-guide) · [Scoring & Security](#scoring-and-evidence) · [Credential Vault](#credential-vault) · [Deliverables](#deliverables) · [Changelog](CHANGELOG.md) · [Support](#support-and-license)

![Switch Health Parser Dashboard in Dark Mode showing the health score, the number of findings, the missing command of the capture and the score of each domain](assets/screenshots/dashboard-dark.png)

*Executive Dashboard in Dark Mode with an invented switch capture. Unassessed domains show `N/A` and never inflate the composite health score.*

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

> [!IMPORTANT]
> **What's New in v2.5.0** (29 December 2026)
> - **Look through reports from earlier versions:** JSON reports, and in one case CSV reports, saved with 2.4.1 or older can still contain passwords and keys that those versions did not mask. Check them before you pass them on. Version 2.5.0 masks them.
> - **Switch identity check:** live SSH stops before it sends a login when a switch shows another SSH key than last time.
> - **More accurate results:** healthy RADIUS servers and empty power supply bays no longer give a critical finding, blocked spanning tree ports are found, and files of two switches are no longer mixed into one result.
> - **Updates inside the app** on Windows, Linux and macOS. There are now macOS packages too. On Linux, update from 2.4.1 or older [by hand one last time](#updates).
> - **Your details on the PDF:** organization, site, engineer and logo.
> - [View complete release history in the Changelog](CHANGELOG.md)

---

<a id="download"></a>

## Download

All packages bring the .NET 10 runtime with them; nothing else has to be installed.

By downloading or using Switch Health Parser you agree to its [terms](EULA.txt). Licences of the parts made by others are in [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt).

| Platform | Architecture | Package | How to Start |
| :--- | :--- | :--- | :--- |
| **Windows** | x64 (Installer) | [`SwitchHealthParser_Setup.exe`](https://github.com/LazyAutomatar/Switch-Health-Parser/releases/download/v2.5.0/SwitchHealthParser_Setup.exe) | Run the setup wizard; launch **Switch Health Parser** from Start or Desktop. |
| **Windows** | x64 (Portable) | [`SwitchHealthParser-win-x64.zip`](https://github.com/LazyAutomatar/Switch-Health-Parser/releases/download/v2.5.0/SwitchHealthParser-win-x64.zip) | Extract the ZIP and run `SwitchHealthParser.exe`. |
| **Linux** | x64 | [`SwitchHealthParser-linux-x64.tar.gz`](https://github.com/LazyAutomatar/Switch-Health-Parser/releases/download/v2.5.0/SwitchHealthParser-linux-x64.tar.gz) | Extract and run `./install.sh` (see below). |
| **Linux** | ARM64 | [`SwitchHealthParser-linux-arm64.tar.gz`](https://github.com/LazyAutomatar/Switch-Health-Parser/releases/download/v2.5.0/SwitchHealthParser-linux-arm64.tar.gz) | Extract and run `./install.sh`. Built the same way, not yet tried on an ARM computer. |
| **macOS** | Apple processor (M1 or newer) | [`SwitchHealthParser-osx-arm64.zip`](https://github.com/LazyAutomatar/Switch-Health-Parser/releases/download/v2.5.0/SwitchHealthParser-osx-arm64.zip) | Extract and move the app to Applications ([see below](#install-on-macos)). Not yet tried on a real Mac. |
| **macOS** | Intel processor | [`SwitchHealthParser-osx-x64.zip`](https://github.com/LazyAutomatar/Switch-Health-Parser/releases/download/v2.5.0/SwitchHealthParser-osx-x64.zip) | Extract and move the app to Applications ([see below](#install-on-macos)). Not yet tried on a real Mac. |

> [!IMPORTANT]
> **Windows:** The Windows files of v2.5.0 are not signed with the usual certificate, so Windows may show an "unknown publisher" warning.
>
> **macOS:** Nobody has tried the macOS packages on a real Mac yet, and they are not notarized by Apple. macOS may block the first start; [Install on macOS](#install-on-macos) says how to open the app then.
>
> `update_manifest.json` in the release holds the SHA-256 checksums of the Windows installer and of the Linux and macOS packages.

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
4. To uninstall, run `~/.local/share/switch-health-parser/uninstall.sh` (or `./uninstall.sh` from the extracted folder).

> [!WARNING]
> `uninstall.sh` removes the whole program folder `~/.local/share/switch-health-parser`, also files you put there yourself. Your saved credentials, known switches, report details and logs are in `~/.config/SwitchHealthParser` and stay.

### Install on macOS

The app asks for macOS 12 or newer. Microsoft supports the .NET 10 that is packed inside only on more recent versions, so use an up-to-date macOS if you can.

1. Download the ZIP for your processor and extract it. **Apple menu → About This Mac** shows whether it is an Apple chip or Intel.
2. Move `SwitchHealthParser.app` to the **Applications** folder with Finder. Updates inside the app need this.
3. Open the app. If macOS blocks it, close the message and open **System Settings → Privacy & Security**, scroll down to **Security**, click **Open Anyway** and confirm. On macOS 12 this is under **System Preferences → Security & Privacy → General**.

If macOS says that the app is damaged and offers no **Open Anyway**, remove the download mark in Terminal and open the app again. Do this only with a file from this page:

```bash
xattr -dr com.apple.quarantine /Applications/SwitchHealthParser.app
```

### Updates

When a new release is published, an **Update** button appears in the title bar. It opens **About & System**, where **Download & Install** downloads the package, checks its size and SHA-256 checksum, installs it and starts the app again. If an update fails, the old version stays. Saved data is not touched.

| Copy | Update inside the app |
| :--- | :--- |
| **Windows**, installed with the setup wizard | Yes |
| **Windows**, extracted from the ZIP | No. Download the new ZIP, or run the installer. |
| **Linux**, installed with `./install.sh` | Yes, from 2.5.0 on. From 2.4.1 or older, extract the new archive and run `./install.sh` one last time by hand. |
| **Linux**, only extracted, or installed for all users | No. Extract the new archive and run `./install.sh`, or `sudo ./install.sh --system` for all users. |
| **macOS**, in the Applications folder | Yes, if you may change that folder. Not yet tried on a real Mac. |

A copy that cannot update itself says why, and what to do instead.

### Appearance and zoom

- **Theme:** The app starts with the theme of your desktop. The theme button in the title bar shows **System**, **Dark** or **Light** and changes it, as does **Settings**. The choice lasts until you close the app.
- **Zoom:** Use <kbd>Ctrl</kbd> + <kbd>+</kbd>, <kbd>Ctrl</kbd> + <kbd>-</kbd> and <kbd>Ctrl</kbd> + <kbd>0</kbd>, or the zoom control in the title bar.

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
   - **One switch per run:** You can load several files of the same switch together. If the files come from two or more switches, the run stops and names the switches and their files.
2. **Review Executive Health:**
   - The **Dashboard** displays the switch profile (hostname, model, OS version, serial number, minimum command coverage %), composite score, severity counts, the missing commands of a partial capture, and per-domain health bars.
3. **Inspect Findings & Remediation:**
   - Open **Diagnostics**, filter by domain or severity (`Critical`, `Warning`, `Info`, `Pass`), search by Rule ID or compliance reference, copy remediation commands, and inspect the backing CLI output.
4. **Export Deliverables:**
   - Export **PDF**, **CSV**, or **JSON** reports from **Dashboard** or **Diagnostics**.
   - **Export PDF** first asks for your organization, site, engineer and logo. All are optional, appear at the top of the first page and are remembered for the next PDF.

> [!NOTE]
> **Read-Only SSH Safety Guard:**
> Live SSH sessions strictly permit `terminal length 0`, `show ...`, and `dir ...` commands. Any configuration, write, copy, erase, or reload command is rejected before transmission.
>
> **Switch Identity Check:** The program remembers the SSH key each switch shows at its first connection, per address and port. If another key appears later, it stops before any login is sent, does not try saved logins either, and shows the old and the new fingerprint. If the switch was replaced or has a new SSH key, choose **Accept and Connect**. The first connection itself cannot be checked, because there is nothing to compare it with yet.

---

<a id="command-guide"></a>

## Command Guide

**No minimum command threshold is required to generate an audit.** Partial captures and standalone `show running-config` files are evaluated honestly, with uncaptured domains shown as `N/A`.

From **Assessments → Commands Guide**, copy either command suite in one click:

| Suite | Command Count | Coverage & Purpose |
| :--- | :---: | :--- |
| **Minimum Enterprise Suite** | **16** | `terminal length 0` plus 15 core `show` commands covering chassis version, running-config, StackWise members, environment, CPU, memory, port status, error counters, optical DOM, trunks, STP summary/inconsistent ports, VTP, logging, and NTP. |
| **Complete Enterprise Suite** | **37** | The minimum suite plus `show inventory`, `show switch stack-ports`, `show env power`/`fan`, `show file systems`, `show ip interface brief`, `show interfaces switchport`, `show vlan brief`, `show mac address-table`, `show spanning-tree active`, `show vtp password`, `show etherchannel summary`, `show cdp neighbors`, `show ip dhcp snooping`, `show access-lists`, `show license`, `show ip bgp summary`, `show ip ospf neighbor`, `show standby brief`, `show aaa servers`, and `show ntp associations`. |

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
| **CRITICAL** | `-15` pts | `-60` pts | Immediate security exposure or service-impacting fault (Type 7/plaintext passwords, HTTP enabled, VTY telnet, CRC/FCS errors, StackWise half-ring, PSU/fan failure, high CPU/memory, VTY lines without an access list or with `exec-timeout 0 0`, VTP server or client mode with a revision above 0, HSRP groups stuck in Init or Learn). |
| **WARNING** | `-5` pts | `-30` pts | Missing hardening or degraded resilience (Type 5 MD5 hashes, missing login banner, idle timeout above 10 minutes, VTP server or client mode at revision 0, Native VLAN 1 trunks, unsynchronized NTP, abnormal reload history, BGP peers that are not established, HSRP groups without a standby peer). |
| **INFO** | `-1` pt | `-10` pts | Best-practice advisories (password min-length, login brute-force throttling, DAI, an empty power supply bay, unpruned `1-4094` trunks, single NTP server). |
| **PASS** | `0` pts | — | Verified compliant control backed by captured evidence. |

$$\text{Composite Score} = \sum_{d \in \text{Assessed Domains}} \left(\text{Score}_d \times \frac{w_d}{\sum_{k \in \text{Assessed}} w_k}\right)$$

| Diagnostic Domain | Weight | Coverage Highlights |
| :--- | :---: | :--- |
| **Security & Compliance Auditing** | `25%` | CIS/STIG rules (`SEC-*`): AAA, `show aaa servers`, Type 7/plaintext/Type 5 credentials, SSHv2, login banners, legacy services, SNMPv1/v2c/v3, VTY/console timeouts & ACLs, DTP, VTP password, DHCP Snooping, DAI. |
| **Spanning Tree & Layer 2 Topology** | `20%` | Rogue Root Bridge detection, PVST vs Rapid-PVST/MST, BPDU Guard default, inconsistent ports, VTP server/client mode and revision, EtherChannel member state, syslog MAC flapping. |
| **Optical & Physical Interface Diagnostics** | `20%` | Optical DOM Rx/Tx alarms/warnings (header-safe), tabular FCS/CRC/alignment/late-collision counters, err-disabled ports, connected half-duplex/10/100 links, link flap churn. |
| **Hardware, Power & Environmental** | `15%` | StackWise member readiness & ring redundancy, PSU faults, cooling fans, thermal alarms (threshold-legend safe), CPU 5s/5m load, processor memory exhaustion, flash free space, recent reload forensics. |
| **System Management & Logging Health** | `10%` | External SIEM `logging host`, forensic datetime timestamps, syslog buffer size, `MALLOCFAIL`/`CPUHOG` anomalies, NTP sync, Smart Licensing, unsaved config drift. |
| **Routing & SVI Hardening** | `10%` | OSPF stuck adjacencies & area MD5 auth, BGP non-established peers by IP, HSRP failover groups, DHCP pool DNS checks, SVI `no ip redirects` / `no ip proxy-arp` / `no ip directed-broadcast`. |

**Health Grades:** `OPTIMAL` ($\ge 90$, $0$ Critical; `PARTIAL` if minimum command coverage $< 50\%$), `STABLE` ($\ge 75$), `DEGRADED` ($50 - 74.9$), `CRITICAL` ($< 50$).

---

<a id="credential-vault"></a>

## Encrypted Credential Vault

Store SSH logins and optional enable secrets locally in **Credentials** using a portable **AES-256-GCM** vault derived via **PBKDF2-SHA256** (600,000 iterations) with a user-defined master password (minimum 12 characters).

- **Quick Presets:** Apply any unlocked vault profile directly to **Assessments → Live SSH Audit**.
- **Automatic Failover:** When enabled, live SSH audits fall back through unlocked vault presets if primary credentials are rejected.
- **Memory Hygiene:** Locking the vault or exiting the application immediately zeroes derived key material from memory. Locking also empties a login on the Live SSH page that came from the vault.

### Masked secrets

The Diagnostics page and every exported report show `[REDACTED]` in place of a secret that the program recognizes:

| Area | What is masked |
| :--- | :--- |
| **Logins** | Enable passwords and secrets (also with a level), user passwords, console and VTY line passwords |
| **SNMP** | SNMP communities, also inside SNMP contexts and event manager actions; SNMPv3 authentication and privacy passwords |
| **AAA** | TACACS+ and RADIUS keys, also those of RADIUS clients; LDAP, 802.1X and TrustSec passwords |
| **Layer 2** | VTP passwords |
| **Routing and redundancy** | BGP, OSPF, IS-IS, LDP, MSDP, PIM and LISP passwords and keys; key chains; HSRP, VRRP and GLBP keys |
| **Time** | NTP keys |
| **VPN and Wi-Fi** | Pre-shared keys (IKEv1 and IKEv2), also in the table of `show crypto isakmp key`; certificate passwords, private keys and Wi-Fi keys |
| **Other services** | FTP and HTTP client passwords; the password in addresses such as `ftp://name:password@server`; API keys, tokens and SIM PINs |
| **Any other command** | The text after a word such as `password`, `secret` or `passphrase`. The value after `key`, if it is the last word on the line or has its encryption type in front, as in `key 7 …`. Ordinary text, such as interface descriptions, stays readable |

Masking is on at every start. If you switch it off under **Settings**, the command output on the Diagnostics page and in the JSON report is shown as captured. Look through a report before you pass it on, because no list of patterns can know every command. Reports saved with 2.4.1 or older masked fewer of these secrets.

---

<a id="deliverables"></a>

## Deliverables

| Format | Contents | Audience |
| :--- | :--- | :--- |
| **PDF** (`.pdf`) | Your organization, site, engineer and logo if you fill them in, executive scorecard, device profile, coverage summary, severity breakdown, and sorted findings with remediation guidance. | Site engineering teams, management, and change review boards. |
| **CSV** (`.csv`) | Tabular export (`RuleId`, `Severity`, `Domain`, `Component`, `Item`, `Description`, `Remediation`, `Command`, `ComplianceRef`, redacted `EvidenceSnippet`). | Spreadsheet tracking, remediation ticketing, and compliance sign-off. |
| **JSON** (`.json`) | Structured assessment payload including device profile, domain/overall scores, coverage notes, findings, and command outputs with masked secrets. | Automation pipelines, archival records, and programmatic review. |

**Export PDF** first asks what to show at the top of the first page:

| Report details | First page of the PDF |
|:---:|:---:|
| ![Window that asks for organization, site, engineer and logo before the PDF is saved](assets/screenshots/report-details-dark.png) | ![First page of a PDF report with the logo, organization, site and engineer above the summary](assets/screenshots/pdf-report.png) |

---

<a id="support-and-license"></a>

## Support and License

Switch Health Parser is distributed as **closed-source freeware** for personal and commercial use. See [LICENSE.md](LICENSE.md) and [EULA.txt](EULA.txt) for full terms.

- **Developer:** Yash Nalawde ([LinkedIn](https://www.linkedin.com/in/yash-nalawde) · [Buy Me a Coffee](https://buymeacoffee.com/yashn0303))
- **Bug Reports & Feature Requests:** [GitHub Issues](https://github.com/LazyAutomatar/Switch-Health-Parser/issues) — include the application version, operating system, and sanitized CLI excerpts when reporting an issue.
