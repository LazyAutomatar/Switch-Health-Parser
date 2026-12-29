# Changelog

All notable changes to the **Switch Health Parser** project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

---

## [2.5.0] - 2026-12-29

### Security
- **Check reports from earlier versions**: Reports saved with 2.4.1 or older can still contain passwords and keys. Look through them before you pass them on, or run the audit again with this version and use the new report.
- **Passwords and keys in reports**: Many secrets stayed readable in the JSON report and on the Diagnostics page: VTP passwords, key chains, HSRP and VRRP keys, VPN keys, BGP, OSPF and IS-IS passwords, the table of `show crypto isakmp key`, NTP keys, RADIUS client keys, FTP and HTTP client passwords, Wi-Fi keys, LDAP and certificate passwords, API keys and tokens, and the second secret of an SNMP user. The password of `enable password level` also reached the CSV report. All of them are masked now, and so are logins inside addresses such as `ftp://name:password@server`. The list was checked against Cisco's own list of configuration commands, and a general rule masks what follows words such as `password` and `secret` in commands the program does not know. Masking is on at every start; the switch for it is in **Settings**.
- **Switch identity check**: Live SSH remembers the SSH key a switch shows at its first connection, per address and port. If another key appears later, the program stops before it sends a login and does not try any saved login. A message shows the old and the new fingerprint. After a replacement or a new SSH key, choose **Accept and Connect** in that message.
- **List of known switches**: The keys are kept in `known_hosts.json` in the program's data folder. If that file is damaged or cannot be read, the program says so and does not connect.
- **Enter no longer erases or deletes**: At the questions about erasing the vault and deleting a saved login, Enter and Escape both keep everything. The other button now says what it does: **Erase vault**, **Delete login**.
- **Saving a login under a name that exists**: The program asks before it replaces the saved one. Before, the old password was lost without a word.
- **Masking works at once**: Switching masking on in **Settings** also masks the command output that is already on the Diagnostics page. If an output cannot be masked, it is not shown.
- **Locking the vault**: It also empties a login on the Live SSH page that came from the vault. A login you typed yourself stays. Locking or erasing the vault also empties the form for a new login, so nobody who unlocks next finds a half-typed password. Undo (Ctrl+Z) does not bring it or the master password back.

### Added
- **macOS packages**: There is a package for Macs with an Intel processor and one for Macs with an Apple processor, for macOS 12 or newer. Nobody has tried them on a real Mac yet, and they are not notarized by Apple, so macOS may block the first start. The README says how to open the app then.
- **Your details on the PDF**: Export PDF first shows a small window for your organization, site, engineer and logo. All are optional, and they appear at the top of the first page. The program remembers them and shows them again at the next PDF, where you can change them or clear them all with one button.
- **Updates on Linux and macOS**: The app now downloads, checks and installs a new version itself, as on Windows, and starts again. On Linux this needs a copy installed with `./install.sh`. A copy of 2.4.1 or older on Linux cannot do this yet, so install 2.5.0 by hand one last time.
- **What to do when a copy cannot update itself**: An unpacked copy, one installed for all users or one in a protected folder says so, and what to do instead. Before, the **Update** button opened the About page and then nothing happened.

### Changed
- **One title bar on Linux**: The window buttons are in the app's own bar, and the second bar above it is gone.
- **Theme button**: It shows a picture and one word: System, Dark or Light. The app starts with the desktop's theme each time.
- **Empty pages**: They share one design and offer the same ways to load a capture. Buttons that did nothing are switched off or hidden.
- **A failed update keeps the old version**: The old version stays until the new one is in place, and the app says why an update was not installed. If an update was cut off, the About page says so at the next start.
- **Slow connections**: A download is no longer stopped after an hour, only when no data comes for a minute.
- **Partial captures**: Beside the score, the Dashboard and the PDF say on how many commands it rests, and both name the missing commands. The score itself is counted as before.
- **Information findings are counted**: The Dashboard and the PDF summary show their number too, so the numbers add up to the total.
- **Filter on the Diagnostics page**: The severity in force is filled, the others are outlined. A new capture starts with all findings.
- **Copy says whether it worked**: The program reads the clipboard back before it says "Copied". **Copy Remediation** now says so too. While the output is being prepared or cannot be shown, there is nothing to copy.
- **Update checks**: The size of the package is checked too, and a package made for another system or processor is refused.
- **Linux installer**: `./install.sh` keeps files of yours that lie in the program folder. It brings the old version back when it fails, and lets only one installation run at a time. `uninstall.sh` still removes the whole program folder with everything in it; your saved data lies elsewhere and stays.

### Fixed
- **Icon in the Linux menu**: The desktop shows the new icon at once, and the running window belongs to its menu entry.
- **Long update messages**: They wrap instead of running out of the page.
- **RADIUS servers reported as dead**: A healthy server gave a critical finding, because its normal output also contains the word "Dead". Only the state of the server counts now. If the server is up but the switch's own login process reports it dead (`Platform State from SMD: current DEAD`), the finding is a warning.
- **Ports blocked by spanning tree**: The audit reported zero inconsistent ports although the switch listed some. All kinds that Cisco lists are found now, including root, loop and port type.
- **VTP client and primary server**: Both passed as "safe Transparent or Off mode". They now give a warning, or a critical finding when the switch can overwrite the VLANs of others.
- **More wrong layer 2 verdicts**: MST mode was called legacy PVST. A trunk that still negotiates (`Negotiation of Trunking: On`) passed as "negotiation disabled" and is a warning now. An EtherChannel with many ports is read to its last line, so a port that is down there is found, and a Port-Channel without ports no longer passes. A VLAN interface with `no ip address` no longer counts as active. A switch that stands alone gets an information line instead of a critical finding for its two unused stack ports.
- **Empty power supply bay**: A switch with one power supply got a critical fan failure. It is now an information line about the missing second power supply.
- **Idle timeout of console and VTY lines**: A missing `exec-timeout` line was a warning that its own advice could not solve, because the switch does not show the default of 10 minutes. A missing line now counts as 10 minutes. The limit is 10 minutes instead of 15, and `exec-timeout 0 0` is still critical.
- **Passwords that start with a digit**: A readable password such as `password 4SummerPlain` on the console or VTY lines was missed, and the report said there was none. It is a critical finding now. A readable password such as `7-Eleven` is no longer called a Type 7 password, and the passwords of `enable password level` and `enable secret level` are judged by their real type.
- **DHCP snooping**: It passed as active when only its VLANs or other options were configured. It passes now only when it is switched on globally and for a VLAN. If the switch says that it works on no VLAN, that is a warning.
- **Licenses**: Any output with the word "authorized" passed, also `NOT AUTHORIZED` and a switch out of compliance. A license that is not authorized, out of compliance or whose authorization has expired is a warning now, and an expired evaluation license that is in use is critical. An expired evaluation license that nobody uses is no longer reported.
- **Directed broadcast**: The correct line `no ip directed-broadcast` gave a critical finding. It gives none now.
- **Switched-off VLAN interfaces**: A VLAN interface with `shutdown`, such as an unused Vlan1, no longer gets warnings about ICMP redirects and proxy ARP.
- **Optical values**: A value outside its limits passed when the switch printed the alarm mark behind a space (`-28.5  --`) or no mark at all. The program now reads the mark in both forms and also compares the number with the limits in the table. Low light on a port that is switched off is no fault. An output without any optical value gives no result.
- **Long lists of ports**: The Target column and the PDF named the first few of many ports and did not say so. They show six names now and end with, for example, "and 10 more". The CSV and JSON files name all of them.
- **PASS without proof, configuration and log**: A command the switch refused ("Command authorization failed", "This command is not authorized") counts as missing, not as a clean configuration. A banner that only shows after login, a port with BPDU Guard switched off, a log buffer without a size and a log that is switched off no longer pass. MAC flapping messages of Catalyst 4500 and 6500 switches are read too.
- **Empty answers in a live session**: When the switch answered a command with nothing but its prompt, the command counted as captured, and an empty log even passed. It counts as missing now and is not judged. A switch without a working trunk or without optics prints nothing for `show interfaces trunk` or `show interfaces transceiver detail`; that still counts as captured when the port list proves it. For optics that means that every port is a copper port or an empty slot.
- **Short commands and long lines**: `sh span incon` is read as `show spanning-tree inconsistentports`. Very long lines in the stack, HSRP, EtherChannel, optics, license, spanning tree and log outputs no longer stop a rule.
- **PASS without proof, ports and protocols**: Port status, trunks, error counters, inconsistent ports and HSRP groups passed when the output had only headings, or port types the program did not know. They need a row that was read now. Error counters are also read when the text lost its indentation. The root bridge of an MST instance is found, an OSPF neighbor stuck in LOADING is a fault, and an HSRP group in the Learn state is one too.
- **PASS without proof, hardware**: A failed fan in the fan table of newer switches, a yellow temperature and a reload after a crash ("Critical process … fault", or only named in the "returned to ROM" line) no longer pass. Power supplies are judged by their own lines, not by those of the fans, and each by its own state: `Fault` and `not ok` are critical, `No Response` and any state the program does not know are a warning, also when another power supply is good. A stack member that is configured but not there is a warning, and a present member without a hardware version counts as present. The line "Number of Critical alarms: 0" and the fan of an empty power supply bay are no faults.
- **Sensors of Catalyst 9000 switches**: Every sensor in `show environment all` is judged by its state: temperature, fan, power and voltage. "Minor" is a warning; "Major", "Critical" and "Shutdown" are critical. A state the program does not know is a warning and never passes, and neither does an alarm the switch counts but no line explains. The finding names the sensor. An empty power supply bay is no fault.
- **Catalyst 4500 and 6500 switches**: A temperature sensor of a Catalyst 4500 with the status `over` passed and is critical now. On a Catalyst 6500, `fan-fail: OK` and `power-output-fail: OK` were read as faults because of their names. A temperature without a state, such as `outlet temperature: 30C`, is not judged.
- **Files of two switches in one run**: They were mixed into one result under the first hostname, which could hide faults. The run now stops, names the switches and their files, and asks you to load one switch at a time. The configuration prompt and the prompt of the standby supervisor count as the same switch.
- **Large captures no longer freeze the window**: The Diagnostics page shows the first part of a long command output and says how much of it that is. **Show all** opens the rest without a wait, and **Copy all** copies the whole output. Secrets are masked in the same way in all of them.
- **Findings tables**: The finding has the widest column, and rows no longer look blank with a large zoom.
- **Commands Guide**: The list, the buttons and the copied text now have the same 37 commands. The list missed nine of them, and the copied suite missed `terminal length 0`, so a paste stopped at the first full screen. "Required" stays on one line, and the copy buttons are no longer cut off.
- **Small windows**: In a small window or with a large zoom the pages put their parts under each other instead of scrolling sideways. Only wide tables still scroll, inside themselves.
- **Settings**: The page shows the theme and zoom really in force. The default SSH port and the vault failover now reach the Assessments page.
- **Chosen theme**: It stays when the desktop changes its own while the app is open.
- **Menu in a small window**: It always shows all six pages. Settings and About, or the other four, could disappear.
- **Command output lines up on Linux**: It uses a font with letters of equal width on every system.
- **Findings tables, once more**: "WARNING" and rule IDs stay on one line. A long list of ports is shortened in the table and shown whole in the details below it, from its first port and with a scroll bar when it is long. Text on the chosen row can be read in dark and light, and the chosen finding no longer loses its details after a new capture.
- **Saved logins**: The **Delete** button is in sight at normal window width.
- **Log on the Assessments page**: It follows its newest line. A broken ZIP file is explained in plain words.
- **SSH port**: The box shows a port of five digits whole.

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
