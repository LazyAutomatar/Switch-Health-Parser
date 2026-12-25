# Changelog

All notable changes to the **Switch Health Parser** project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

---

## [2.4.1] - 2026-12-25

Installing this update means you agree to the new terms: https://github.com/LazyAutomatar/Switch-Health-Parser/blob/main/EULA.txt

### Changed
- **Terms for Microsoft .NET**: `EULA.txt` has a new section 8 about third-party parts and the Microsoft files in the Windows version. Every package now carries `EULA.txt` and `THIRD-PARTY-NOTICES.txt`, and the Windows ZIP starts with the terms.
- **.NET 10**: The program runs on .NET 10, which is still packed inside. Nothing else has to be installed.

### Removed
- **Unused fonts**: The PDF part brought six Microsoft Segoe WP fonts and two sample fonts along that the program never used. They are no longer in any package. PDF reports look the same.
- **Single `SwitchHealthParser.exe` download**: Windows is offered as an installer and as a ZIP, because a single file cannot carry the terms.

---

## [2.4.0] - 2026-12-25

### Added
- **Linux downloads**: The first public release with Linux files (x64 and ARM64). Earlier releases contained Windows files only.
- **Linux install without root**: `./install.sh` installs for the current user, adds a menu entry and the command `switchhealthparser`. Run it again from a newer archive to update; `uninstall.sh` removes the program and keeps saved credentials and logs. `sudo ./install.sh --system` installs for all users.

### Changed
- **New logo**: The window, the menu entry, the installer and the About page show a new logo.
- **Menu button in the title bar**: The button that folds the navigation menu now sits in the title bar, so the empty strip above the menu is gone.
- **Live SSH sessions**: The program looks for the switch prompt only at the end of an answer instead of reading the whole answer again for every new piece. Prompts and `--More--` markers that arrive in two pieces are recognized.
- **Audit rules**: Search patterns used for every line of a capture are prepared once instead of each time.

### Fixed
- **SNMP community names in reports**: Findings about SNMP communities showed the community name, so it stood in the PDF, CSV and JSON reports and on the Diagnostics page. Findings now say which community it is by its position in the running configuration. The JSON report also masks the names in the captured command output, including `snmp-server host` lines. The well-known defaults `public` and `private` are still named.
- **Zoomed window**: At some zoom levels a scroll bar appeared at the bottom although nothing was cut off.

---

## [2.3.0] - 2026-12-07

### Added
- **Unified Cross-Platform Desktop Workspace**: Full multi-page Fluent desktop experience across Windows, macOS, and Linux featuring Dashboard, Assessments, Diagnostics, Credentials, Settings, and About & System views.
- **Encrypted Credential Vault & SSH Failover**: Portable AES-256-GCM + PBKDF2-SHA256 credential vault with 12-character master password protection, quick session presets, automatic vault failover on SSH login rejection, and keyboard-interactive SSH authentication support.
- **Automatic Background Update Check & Hardened Installer**: Checks for new releases automatically on startup, displays a title-bar Update pill when an update is ready, verifies HTTPS release origin, SHA-256 checksums, and Windows PE headers, and launches silent upgrades with automatic relaunch.
- **3-Way Theme Sync & High-DPI Scaling**: Synchronized System Default, Dark, and Light theme switching across the title bar, Settings, and OS theme events, paired with automatic DPI compensation (`Ctrl +`, `Ctrl -`, `Ctrl 0`, and header zoom controls).
- **4-Card About & System View**: Displays build metadata, inline update review with release notes, developer and Buy Me a Coffee links, and expandable offline changelog history.

### Security
- **Automatic Secret Redaction & Read-Only Guard**: Redacts Type 0/5/7/8/9 passwords, enable secrets, SNMP communities, and TACACS+/RADIUS keys from finding snippets and exported diagnostics, while enforcing a strict read-only command guard (`show`, `dir`, `terminal length 0`) on live SSH sessions.
- **Terminal Capture Sanitization**: Strips ANSI escape sequences, backspace control codes, and residual paging prompts during both live SSH capture and offline log ingestion.

---

## [2.2.0] - 2026-11-18

### Added
- **Enterprise Compliance Metadata**: Added canonical `RuleId`, `ComplianceRef` (CIS Cisco IOS / DISA STIG / Cisco SAFE), `EvidenceSnippet`, and `DeviceProfile` extraction (Hostname, Model/PID, IOS Version, Serial Number, Uptime, Audit Coverage %) across PDF, CSV, and JSON outputs.
- **Enterprise Security & Compliance Rules (`SEC-*`)**:
  - `aaa new-model` enforcement (`SEC-AAA-001`) and live `show aaa servers` DEAD server detection (`SEC-AAA-002`).
  - Deprecated Type 5 (MD5) secret detection (`SEC-PWD-002`), password policy (`SEC-PWD-003`), and login brute-force lockout (`SEC-PWD-004`).
  - `ip ssh version 2` enforcement (`SEC-SSH-001`), legal login/MOTD banner verification (`SEC-BAN-001`), and legacy service checks (`service pad`, `ip bootp server`, `ip finger`, `ip source-route`, small-servers).
  - SNMP hardening: default `public`/`private` communities (`SEC-SNMP-001`), SNMPv1/v2c Read-Write (`RW`) & missing ACL checks (`SEC-SNMP-002`), and SNMPv3 `priv` encryption enforcement (`SEC-SNMP-003`).
  - VTY inbound `access-class` ACL enforcement (`SEC-VTY-002`), Console & VTY `exec-timeout 0 0` CRITICAL detection (`SEC-VTY-003`), and runtime `show ip dhcp snooping` / DAI checks.
- **Hardware, StackWise, Storage & L2/L3 Reliability Rules**:
  - StackWise member readiness (`show switch`) and half-ring interconnect detection (`show switch stack-ports`).
  - Cooling fan fault monitoring (`show env fan`), control-plane memory exhaustion (`show processes memory`), flash free space (`show file systems` / `dir flash:`), and recent reboot (<24h uptime) alerting.
  - Active parsing of `show interfaces counters errors`, `show interfaces trunk`, degraded/suspended EtherChannel member links, `show vtp password`, `show standby brief` / `show vrrp brief`, and `show archive config differences`.
  - Syslog anomaly mining (`MALLOCFAIL`, `CPUHOG`, `ERR_DISABLE`, `PSECURE_VIOLATION`, excessive link flaps), external SIEM (`logging host`), and forensic timestamps (`service timestamps log datetime`).
- **Command Normalization & Expanded Collection Suites**:
  - Added Cisco CLI abbreviation normalization (`sh run`, `sh ver`, `sh int status`, `sh int count err`, `sh env all`, `sh proc cpu`).
  - Upgraded **Minimum Enterprise Suite** to 16 commands and **Complete Enterprise SSH Suite** to 36 commands.

### Changed
- **Honest Audit Coverage & Weighted Scoring**: Unassessed domains display `N/A` and are excluded from composite weight re-normalization instead of inflating to `100% OPTIMAL`.
- **Severity-First Reporting**: Findings across desktop views, PDF, CSV, and JSON are sorted `CRITICAL -> WARNING -> INFO -> PASS`.

### Fixed
- Fixed Optical DOM false-positive warnings triggered by `High Alarm / Low Warn` column headers in `show interfaces transceiver detail`.
- Fixed Thermal Sensor false-positive alerts triggered by `Red Threshold` legend rows in `show environment all`.
- Fixed `show interfaces status` false-positive speed warnings on disconnected ports assigned to VLAN 100.
- Fixed VTY `transport input ssh telnet` bypass and `exec-timeout 0 0` bypass.
- Fixed BGP peer reporting literal `"Neighbor"` instead of actual peer IP and OSPF ignoring `INIT`/`ATTEMPT`/`DOWN` states.

---

## [2.1.1] - 2026-10-27

### Added
- **Type 7 Weak Password & Credential Security Auditing**: Flags weak reversible Cisco Type 7 and plaintext passwords across `enable password`, `username`, and `line` blocks as `CRITICAL` findings while verifying modern Type 8/9 secrets as `PASS`.

---

## [2.1.0] - 2026-10-25

### Added
- **Cross-Platform Desktop & Automated Reporting**: Added cross-platform desktop support (Windows, macOS, Linux), embedded TrueType fonts for portable PDF generation, and headless JSON/CSV/PDF report exports.

---

## [2.0.0] - 2026-10-17

### Added
- **Live SSH Assessment & Executive PDF Reporting**: Direct read-only SSH collection with enable elevation, CLI commands guide with one-click copy, and multi-page PDF audit reports.

---

## [1.0.0] - 2026-08-26

### Added
- Initial terminal capture parser and HTML health report prototype.
