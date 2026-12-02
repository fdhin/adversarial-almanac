---
technology: EDR/AV telemetry surface (detection engineering for operators)
kind: bug-bounty-methodology
audience: ai-agent
status: upstream-only
family: endpoint-security
version: "1.1"
provenance: "upstream-only (pentest-book + primary sources); zero corpus evidence by design — owner-approved new-unit wave 2026-11-13; audit method synthesized from the upstream reference's evasion content inverted into a detection-engineering checklist; sensor facts verified against Microsoft documentation (ETW controller/provider/consumer, AMSI integration list, PsSetCreateProcessNotifyRoutine callback semantics and the 64-callback cap). Zero CVEs by design. Enrichment 2026-12-02: deepened all phases to FastAPI-standard depth with command→expected-output blocks, decision points, configuration pairs; added triage table, Defender/WDAC/ASR/Credential-Guard enumeration, BYOVD audit surface, CVE quick table, coverage closeout, references; sensor facts re-verified against Microsoft Learn (ETW architecture, AMSI integration list, Sysmon event IDs, WDAC event IDs 3076/3077, ASR event IDs 1121/1122, RunAsPPL registry paths, Get-MpComputerStatus/Get-MpPreference cmdlets); BYOVD scale verified against ESET-linked March 2026 analysis via The Hacker News; LOLDrivers catalog count verified against loldrivers.io (713 entries, 588 vulnerable, 125 malicious); CrowdStrike Channel-File-291 root cause verified against CrowdStrike PIR (August 2024)"
source: "six2dez/pentest-book (others/rt-edr.md, no license — rewritten with attribution), accessed 2026-11-13"
last-refresh: 2026-12-02
---

# EDR telemetry audit methodology

**A detection-posture field guide — v1.1 (2026-12-02)**

Companion overview: [[edr|EDR/AV telemetry surface overview]] — the reference on what each sensor instruments and why classic technique families light up which signal. Tool notes live in the separate tools vault; Appendix B maps this methodology onto them.

---

**In scope:** auditing an endpoint's detection posture — what sensors are present, what events they actually emit, what policy controls are enforced, and how planned tradecraft maps onto that telemetry. This covers Windows Defender / Defender for Endpoint, third-party EDR agents (CrowdStrike Falcon, SentinelOne, Carbon Black, Cortex XDR, Sophos, etc.), Sysmon, ETW providers, AMSI, WDAC/AppLocker, ASR rules, Credential Guard, and LSA protection — the full stack from user-mode hooks through kernel callbacks to cloud scoring.

**Out of scope:** Linux EDR agents (auditd/eBPF-based), macOS Endpoint Security framework, and network-only detection (IDS/IPS). Nothing in this document applies the assumptions of those platforms.

**Audience:** red teamers, purple teamers, and pentest operators working under an authorized engagement. Everything here assumes you have written permission, you respect the rules of engagement, and you avoid destructive actions (callback removal, driver kills, service stops, production endpoint contamination) unless they are explicitly permitted and monitored. This is the method file for operators who need to know *what not to do*; it is not a bypass procedure. Every phase produces a go/no-go input, not an exploit. Every technique below is single-host, evidence-oriented, and reversible.

---

## 1. The EDR telemetry model in one page

An EDR is a telemetry pipeline: hooks in your process, callbacks in the kernel, and a cloud scorer reading the exhaust. The operator's job is not "bypassing" it — it is knowing exactly which sensor produces which signal so nothing you do is newsworthy. The detection model has four layers, and a technique that beats one layer but emits a signal in another is not evading anything:

- **User-mode hooks** (ntdll inline patches) see API call sequences — but they live in user-mode memory that the process itself can read and compare.
- **AMSI** scans script content *before execution*, post-deobfuscation — obfuscating the payload does not hide it from the scan.
- **Kernel callbacks** (process, image-load, thread, minifilter, Ob) fire regardless of how you made your syscalls — direct syscalls, indirect syscalls, unhooking: the kernel does not care.
- **Cloud scoring** correlates fleet-wide patterns — the same artifact on N endpoints in M minutes, the same beacon timing, the same crash signature — and explains detections with no on-box explanation.

The single most productive sentence in this methodology: **user-mode evasion is not kernel evasion, and kernel evasion is not cloud evasion.** Each layer must be assessed independently, and the engagement plan must survive all layers that are present, not just the one you tested.

### Where the money is (triage priority)

| Priority | Finding class | Typical shape on a mature fleet | Typical report severity |
|---|---|---|---|
| 1 | Telemetry dark channels | Sysmon absent; script-block logging (4104) off; ETW key providers not consumed | Critical |
| 2 | WDAC/AppLocker in audit-only or absent | CodeIntegrity 3076 events present but no 3077; no policy at all | High |
| 3 | LSASS unprotected | RunAsPPL disabled; Credential Guard off; LSASS accessible to non-PPL processes | High–Critical |
| 4 | BYOVD exposure | Vulnerable Driver Blocklist not enforced; HVCI off; known-vulnerable drivers loadable | High |
| 5 | ASR rules absent or audit-only | `Get-MpPreference` shows no rules or all rules in mode 2 (audit) | High |
| 6 | EDR hook gaps | Entire ntdll export families unhooked; AMSI not initialized in script hosts | Medium–High |
| 7 | Tamper protection misconfiguration | EDR self-protection disabled or locally overridable; PPL not used for agent processes | High |
| 8 | Defender misconfiguration | Real-time protection off; cloud-delivered protection off; exclusion sprawl | Medium–High |
| 9 | Weak logging forwarding | Events generated locally but not forwarded to SIEM; retention < 7 days | Medium |
| 10 | Cloud-only detection reliance | On-host telemetry absent; detection depends entirely on cloud correlation | Medium |
| 11 | Stale signatures / agent versions | EDR agent months behind; definition updates failing | Low–Medium |

Phases 0–1 build your sensor map; Phase 2 characterizes user-mode visibility; Phases 3–4 test planned tradecraft against the map; Phase 5 produces the deliverable. Work them in order on a fresh engagement.

---

## Phase 0 — Inventory the sensor stack

Goal: enumerate every sensor, policy control, and protection mechanism present on the endpoint. Quiet enumeration only; nothing in this phase should itself be detectable as evasion reconnaissance.

### 0.1 Agent processes and services

```powershell
# Agent processes and services (extend the pattern per vendor)
Get-Process | Where-Object {$_.ProcessName -match "MsMpEng|CrowdStrike|Carbon|Cylance|Tanium|SentinelOne|cb"}
Get-Service | Where-Object {$_.DisplayName -match "CrowdStrike|Carbon Black|Cylance|SentinelOne|Tanium|Defender"}

# Hook DLLs present in your own process
Get-Process -Id $PID | Select-Object -ExpandProperty Modules | Select-Object FileName

# Telemetry channels that exist on this host
Get-WinEvent -ListProvider *Defender*,*Sysmon*,*PowerShell* -ErrorAction SilentlyContinue
Get-CimInstance -ClassName Win32_DeviceGuard -Namespace root\Microsoft\Windows\DeviceGuard -ErrorAction SilentlyContinue
```

**Expected outputs and decision points:**

- Process match on `MsMpEng` → Defender Antivirus is active; proceed to 0.2 for detailed Defender posture.
- Process match on a third-party agent (CrowdStrike's `CSFalconService`, SentinelOne's `SentinelAgent`, etc.) → kernel callbacks are present and you cannot enumerate them without a driver; scope the hook-surface work in Phase 2 to user-mode only unless driver-level enumeration is explicitly authorized.
- Module list includes vendor DLLs injected into your process (e.g., `InProcessClient.dll` for CrowdStrike, `SentinelOne.dll`) → user-mode hooks are active; Phase 2 will characterize them.
- `Get-WinEvent -ListProvider` returns Sysmon → Sysmon is installed and generating events; test whether events are actually *consumed* in Phase 1.
- `Get-CimInstance Win32_DeviceGuard` returns `VirtualizationBasedSecurityStatus = 2` → VBS is running; Credential Guard and HVCI may be active. `SecurityServicesRunning` containing `1` = Credential Guard; `2` = HVCI.

Decision point: the product set found determines everything downstream — Defender-family means AMSI + ETW + cloud reputation are all live; a third-generation EDR adds kernel callbacks you cannot enumerate without a driver. WDAC/DeviceGuard output decides whether unsigned-driver tradecraft is even loadable (audit vs enforced mode matters; check CodeIntegrity event channel 3076/3077 for audit-mode evidence).

### 0.2 Defender-specific enumeration

When Defender is the primary (or co-resident) AV, its PowerShell module exposes the full configuration:

```powershell
# Protection status — real-time, cloud, behavior monitoring, tamper protection
Get-MpComputerStatus | Select-Object AMRunningMode, RealTimeProtectionEnabled,
  BehaviorMonitorEnabled, IoavProtectionEnabled, OnAccessProtectionEnabled,
  AntivirusEnabled, AntispywareEnabled, NISEnabled,
  IsTamperProtected, IsVirtualMachine,
  AntivirusSignatureLastUpdated, AntispywareSignatureLastUpdated

# Configuration preferences — exclusions, ASR, cloud protection level
Get-MpPreference | Select-Object ExclusionPath, ExclusionExtension, ExclusionProcess,
  AttackSurfaceReductionRules_Ids, AttackSurfaceReductionRules_Actions,
  CloudBlockLevel, CloudExtendedTimeout,
  DisableRealtimeMonitoring, DisableBehaviorMonitoring,
  SubmitSamplesConsent, MAPSReporting

# WMI fallback if the Defender module is unavailable
Get-WmiObject -Namespace root\Microsoft\Windows\Defender -Class MSFT_MpComputerStatus -ErrorAction SilentlyContinue
```

**Key findings from output:**

| Field | Secure value | Finding if different |
|---|---|---|
| `RealTimeProtectionEnabled` | `True` | Real-time scanning off — all file-based detection is blind |
| `BehaviorMonitorEnabled` | `True` | Behavioral heuristics disabled — process-behavior detection lost |
| `IsTamperProtected` | `True` | Tamper protection off — settings changeable by any admin process |
| `CloudBlockLevel` | `2` (High) or above | Low cloud block level — unknown files pass without cloud detonation |
| `ExclusionPath` / `ExclusionProcess` | Minimal / empty | Broad exclusions — attacker artifacts placed in excluded paths are invisible |
| `AttackSurfaceReductionRules_Actions` | All `1` (Block) | Mode `2` (Audit) or `0` (Off) = ASR not enforcing |
| `AntivirusSignatureLastUpdated` | Within 48 hours | Stale signatures — recent threats not covered |

Evidence capture: screenshot or transcript of the full `Get-MpComputerStatus` and `Get-MpPreference` output. Exclusion paths are especially valuable — they map directly to artifact-staging locations.

### 0.3 Policy and protection posture

Enumerate the platform-level controls that gate entire technique families:

```powershell
# HVCI (Hypervisor-Protected Code Integrity) — gates unsigned driver loading
(Get-CimInstance -ClassName Win32_DeviceGuard -Namespace root\Microsoft\Windows\DeviceGuard).SecurityServicesRunning
# -> Contains 2 = HVCI running; empty or 0 = HVCI off

# Credential Guard — protects LSASS secrets in a VBS enclave
(Get-CimInstance -ClassName Win32_DeviceGuard -Namespace root\Microsoft\Windows\DeviceGuard).SecurityServicesRunning
# -> Contains 1 = Credential Guard running

# LSA Protection (RunAsPPL) — LSASS runs as Protected Process Light
# Check both registry paths (location changed in 24H2 Administrative Templates)
Get-ItemProperty -Path "HKLM:\SYSTEM\CurrentControlSet\Control\Lsa" -Name RunAsPPL -ErrorAction SilentlyContinue
Get-ItemProperty -Path "HKLM:\SOFTWARE\Policies\Microsoft\Windows\System" -Name RunAsPPL -ErrorAction SilentlyContinue
# -> RunAsPPL = 1 or 2 = protected; 0 or absent = unprotected

# Vulnerable Driver Blocklist
Get-CimInstance -ClassName Win32_DeviceGuard -Namespace root\Microsoft\Windows\DeviceGuard | Select-Object AvailableSecurityProperties, RequiredSecurityProperties
# The blocklist is enforced when HVCI, Smart App Control, or S mode is active

# WDAC / AppLocker presence
Get-CimInstance -ClassName MSFT_MpComputerStatus -Namespace root\Microsoft\Windows\Defender -ErrorAction SilentlyContinue | Select-Object DeviceControlPoliciesLastUpdated
Get-AppLockerPolicy -Effective -ErrorAction SilentlyContinue | Select-Object -ExpandProperty RuleCollections

# Secure Boot
Confirm-SecureBootUEFI -ErrorAction SilentlyContinue
# -> True = Secure Boot on; False or error = off
```

**Decision matrix for protection posture:**

| Control | Present + enforced | Absent or audit-only | Engagement implication |
|---|---|---|---|
| HVCI | Unsigned/vulnerable drivers will not load | BYOVD is viable — test driver-loading in Phase 4 | Determines whether driver-based tradecraft is even possible |
| Credential Guard | LSASS secrets in VBS; Mimikatz-class tools yield nothing | Credential dumping is live — measure what RunAsPPL alone blocks | Determines whether credential-harvesting tradecraft has any yield |
| RunAsPPL | LSASS is PPL — `OpenProcess` from non-PPL fails | LSASS memory is readable by any admin process | Critical finding if absent on a domain controller |
| WDAC enforced | Only signed/policy-approved code executes | Custom payloads run freely | Shapes every execution-based technique |
| Secure Boot | UEFI-locked protections cannot be downgraded offline | Boot-level persistence and offline policy removal are possible | Gates persistence-tier tradecraft |

### 0.4 First 15 minutes checklist

```powershell
# Quick posture snapshot — run once, read the output, plan the engagement
$results = @{
    Defender     = (Get-MpComputerStatus -ErrorAction SilentlyContinue).RealTimeProtectionEnabled
    Tamper       = (Get-MpComputerStatus -ErrorAction SilentlyContinue).IsTamperProtected
    Sysmon       = [bool](Get-Service Sysmon* -ErrorAction SilentlyContinue | Where-Object Status -eq Running)
    HVCI         = (Get-CimInstance -ClassName Win32_DeviceGuard -Namespace root\Microsoft\Windows\DeviceGuard -ErrorAction SilentlyContinue).SecurityServicesRunning -contains 2
    CredGuard    = (Get-CimInstance -ClassName Win32_DeviceGuard -Namespace root\Microsoft\Windows\DeviceGuard -ErrorAction SilentlyContinue).SecurityServicesRunning -contains 1
    RunAsPPL     = [bool](Get-ItemProperty "HKLM:\SYSTEM\CurrentControlSet\Control\Lsa" -Name RunAsPPL -ErrorAction SilentlyContinue).RunAsPPL
    SecureBoot   = (Confirm-SecureBootUEFI -ErrorAction SilentlyContinue)
    ScriptBlock  = [bool](Get-WinEvent -LogName "Microsoft-Windows-PowerShell/Operational" -MaxEvents 1 -ErrorAction SilentlyContinue)
}
$results | Format-Table -AutoSize
```

This single output tells you: which sensors are live, which platform protections are enforced, and which telemetry channels are recording. Every `False` is a gap to investigate; every `True` is a constraint to plan around.

---

## Phase 1 — Baseline the telemetry that actually flows

Goal: on a system you are authorized to test, generate *benign* canary events and observe which channels record them. A sensor that is *installed* but not *consuming* events is as good as absent.

### 1.1 Process and image telemetry

```powershell
# Spawn a perfectly ordinary process chain, then read what the sensors said
notepad.exe; Get-WinEvent -LogName "Microsoft-Windows-Sysmon/Operational" -MaxEvents 5 -ErrorAction SilentlyContinue
Get-WinEvent -LogName "Microsoft-Windows-PowerShell/ScriptBlock" -MaxEvents 5 -ErrorAction SilentlyContinue   # 4104 = content logging on
Get-WinEvent -LogName "Microsoft-Windows-CodeIntegrity/Operational" -MaxEvents 10 -ErrorAction SilentlyContinue
```

Expected outputs decide the tradecraft tier: Sysmon operational log present → process/image/file telemetry is being *consumed* somewhere; 4104 script-block events present → PowerShell content is recorded post-obfuscation (any PowerShell staging is reportable); CodeIntegrity 3076 events → WDAC in audit mode (policy exists but not enforced — a finding, not a wall).

### 1.2 Sysmon coverage audit

Sysmon's value depends entirely on its configuration. An unconfigured install with default settings misses network connections (Event 3 is off by default), image loads (Event 7 is off by default), and most file-system activity. Audit what is actually configured:

```powershell
# Is Sysmon running and what version?
Get-Service Sysmon* -ErrorAction SilentlyContinue | Select-Object Name, Status, DisplayName
Get-WinEvent -LogName "Microsoft-Windows-Sysmon/Operational" -MaxEvents 1 -ErrorAction SilentlyContinue |
  Select-Object ProviderName, TimeCreated

# Key event IDs to test (generate a benign event and check for it):
# ID 1  - Process creation (command line, parent PID, hashes)
# ID 3  - Network connection (disabled by default — off = blind to C2 egress)
# ID 7  - Image loaded (disabled by default — off = blind to DLL side-loading)
# ID 8  - CreateRemoteThread (injection detection)
# ID 10 - ProcessAccess (credential dumping detection via LSASS access)
# ID 11 - FileCreate (dropper detection)
# ID 22 - DNSEvent (C2 domain detection)
# ID 25 - ProcessTampering (hollowing/ghosting detection)

# Check if network connection logging is active
Get-WinEvent -LogName "Microsoft-Windows-Sysmon/Operational" -FilterXPath "*[System[EventID=3]]" -MaxEvents 1 -ErrorAction SilentlyContinue
# -> No events = network logging is off — a coverage gap

# Check if image-load logging is active
Get-WinEvent -LogName "Microsoft-Windows-Sysmon/Operational" -FilterXPath "*[System[EventID=7]]" -MaxEvents 1 -ErrorAction SilentlyContinue
# -> No events = image-load logging is off — DLL side-loading is invisible
```

**Coverage matrix for Sysmon events:**

| Event ID | What it sees | Absent = blind to |
|---|---|---|
| 1 (ProcessCreate) | Full command line, parent, hashes | Every process execution |
| 3 (NetworkConnect) | Outbound connections with destination | C2 egress, lateral movement |
| 7 (ImageLoad) | Every DLL/module mapped | DLL side-loading, reflective loads |
| 8 (CreateRemoteThread) | Cross-process thread creation | Classic injection |
| 10 (ProcessAccess) | Handle opens to other processes | Credential dumping (LSASS access) |
| 11 (FileCreate) | File writes | Dropper activity, staging |
| 22 (DNSEvent) | DNS queries | C2 domain resolution |
| 25 (ProcessTampering) | Process hollowing/ghosting signals | Phantom-file techniques |

Decision point: missing Sysmon Event IDs 3, 7, and 10 together is a critical gap — the fleet cannot see network egress, DLL manipulation, or credential access from Sysmon alone. Record which IDs are live and which are dark.

### 1.3 PowerShell logging posture

```powershell
# Script Block Logging (Event 4104) — the AMSI corollary in log form
Get-WinEvent -LogName "Microsoft-Windows-PowerShell/Operational" -FilterXPath "*[System[EventID=4104]]" -MaxEvents 3 -ErrorAction SilentlyContinue
# -> Events present = deobfuscated script content is logged
# -> No events = PowerShell content logging is off

# Module Logging (Event 4103)
Get-WinEvent -LogName "Microsoft-Windows-PowerShell/Operational" -FilterXPath "*[System[EventID=4103]]" -MaxEvents 3 -ErrorAction SilentlyContinue

# Transcription logging — check registry
Get-ItemProperty "HKLM:\SOFTWARE\Policies\Microsoft\Windows\PowerShell\Transcription" -ErrorAction SilentlyContinue
# -> EnableTranscripting = 1 and OutputDirectory set = full session transcripts captured
```

The three logging mechanisms are independent: 4104 (Script Block) records the *content* of scripts post-deobfuscation; 4103 (Module) records pipeline execution details; Transcription captures full interactive sessions to disk. All three off is a High finding — PowerShell-based tradecraft leaves no forensic trail.

### 1.4 WDAC and Code Integrity events

```powershell
# WDAC audit events — 3076 = would-have-blocked; 3077 = actually blocked
Get-WinEvent -LogName "Microsoft-Windows-CodeIntegrity/Operational" -FilterXPath "*[System[EventID=3076]]" -MaxEvents 5 -ErrorAction SilentlyContinue
Get-WinEvent -LogName "Microsoft-Windows-CodeIntegrity/Operational" -FilterXPath "*[System[EventID=3077]]" -MaxEvents 5 -ErrorAction SilentlyContinue
# -> 3076 present but no 3077 = WDAC in audit mode (policy exists but does not enforce)
# -> 3077 present = WDAC actively blocking unsigned/untrusted code
# -> Neither present = no WDAC policy at all

# Correlated signature info (3089 follows each 3076/3077 with signer details)
Get-WinEvent -LogName "Microsoft-Windows-CodeIntegrity/Operational" -FilterXPath "*[System[EventID=3089]]" -MaxEvents 5 -ErrorAction SilentlyContinue
```

WDAC in audit-only mode (3076 events present, no 3077) is a specific finding: the organization has *deployed* a code-integrity policy but has not *enforced* it, which means custom unsigned payloads still execute. The 3076 events themselves become your map of what the policy *would* block — test your planned artifacts against that list.

### 1.5 ASR rules audit

Attack Surface Reduction rules are Defender's behavioral controls — they block specific technique families (Office macro child processes, credential stealing from LSASS, obfuscated scripts) independently of signature detection:

```powershell
# Current ASR rule configuration
# Mode 0 = Off, 1 = Block, 2 = Audit, 6 = Warn
Get-MpPreference | Select-Object AttackSurfaceReductionRules_Ids, AttackSurfaceReductionRules_Actions

# ASR events in Defender Operational log
# 1121 = ASR blocked; 1122 = ASR audit (would have blocked)
Get-WinEvent -LogName "Microsoft-Windows-Windows Defender/Operational" -FilterXPath "*[System[EventID=1121 or EventID=1122]]" -MaxEvents 10 -ErrorAction SilentlyContinue
```

**Key ASR rules to check for:**

| Rule GUID | What it blocks | Absent = |
|---|---|---|
| `56a863a9-875e-4185-98a7-b882c64b5ce5` | Office apps creating child processes | Macro → cmd/PowerShell chain is live |
| `be9ba2d9-53ea-4cdc-84e5-9b1eeee46550` | Obfuscated scripts | Encoded PowerShell payloads pass |
| `9e6c4e1f-7d60-472f-ba1a-a39ef669e4b2` | Credential stealing from LSASS | Mimikatz-class access to LSASS unblocked |
| `d4f940ab-401b-4efc-aadc-ad5f3c50688a` | Office apps creating executable content | Macro dropper chain is live |
| `3b576869-a4ec-4529-8536-b80a7769e899` | Office apps injecting into other processes | Office-to-process injection unblocked |

All rules in mode `0` (Off) or `2` (Audit) means ASR is not providing any enforcement — a High finding. Even partial coverage matters: the specific rules that are off map directly to technique families the engagement can use.

### 1.6 Network and DNS telemetry

```powershell
# Windows Firewall logging
Get-NetFirewallProfile | Select-Object Name, Enabled, LogFileName, LogAllowed, LogBlocked, LogMaxSizeKilobytes
# -> LogBlocked = False on all profiles = no firewall drop logging

# DNS Client logging
Get-WinEvent -LogName "Microsoft-Windows-DNS-Client/Operational" -MaxEvents 5 -ErrorAction SilentlyContinue

# NLA (Network Location Awareness) — network profile assignment
Get-NetConnectionProfile | Select-Object Name, NetworkCategory, IPv4Connectivity
```

Firewall logging disabled (especially `LogBlocked = False`) means lateral movement and C2 egress leave no local network trail. When combined with absent Sysmon Event 3, the endpoint has zero network-layer visibility.

---

## Phase 2 — Map the hook surface

Goal: characterize the user-mode sensor without attacking it. This phase produces a map of what the EDR can see from user-mode, which informs the tradecraft-tier decision in Phase 3.

### 2.1 ntdll stub comparison

Characterize the user-mode sensor without attacking it:

```powershell
# Compare in-memory ntdll stubs against the on-disk copy (procedure, not weapon):
#   1. Read ntdll.dll bytes from disk (KnownDlls copy).
#   2. Read the mapped ntdll .text in a sacrificial process.
#   3. Byte-compare exported syscall stubs; differing first bytes = inline hooks.
```

Record which export families are hooked (`NtAllocateVirtualMemory`, `NtWriteVirtualMemory`, `NtCreateThreadEx`…). This is an input to planning, not a bypass: hooked families tell you which API shapes are user-mode-visible, and the kernel-callback row of the [[edr]] matrix still applies to everything.

**Expected hook families by product class:**

| Export family | What it covers | Hooked = EDR watches |
|---|---|---|
| `NtAllocateVirtualMemory` | Memory allocation (RWX regions) | Shellcode staging |
| `NtWriteVirtualMemory` | Cross-process memory writes | Process injection payload delivery |
| `NtCreateThreadEx` | Thread creation | Remote thread injection |
| `NtMapViewOfSection` | Section mapping | Process hollowing |
| `NtProtectVirtualMemory` | Memory protection changes | RW → RX transitions (shellcode execution) |
| `NtQueueApcThread` | APC queueing | APC injection |
| `NtOpenProcess` | Process handle acquisition | Credential dumping (LSASS open) |

Hooks on all seven families = comprehensive user-mode monitoring. Missing families = specific API shapes the EDR cannot see from user-mode (but kernel callbacks may still fire for the underlying operations).

### 2.2 AMSI status

```powershell
# Is AMSI functional in this PowerShell session?
# A benign test: AMSI scans content before execution
[Ref].Assembly.GetType('System.Management.Automation.AmsiUtils') | Out-Null
# If this triggers a Defender alert or returns without error, AMSI is live

# Check AMSI provider registration
Get-ChildItem "HKLM:\SOFTWARE\Microsoft\AMSI\Providers" -ErrorAction SilentlyContinue
# -> Subkeys present = AMSI providers registered
# -> Empty = no AMSI consumer (content scans go nowhere)
```

AMSI's integration surface per Microsoft's documentation: **UAC elevation (EXE/COM/MSI/ActiveX installs), PowerShell (scripts, interactive use, dynamic code evaluation), Windows Script Host (wscript/cscript), JavaScript and VBScript, and Office VBA macros.** Each integration point scans content before execution — obfuscation is irrelevant because the deobfuscated content reaches the scanner.

Decision point: AMSI providers absent or AMSI disabled = script-content scanning is blind. Combined with absent Script Block Logging (1.3), this means any script-based tradecraft leaves no content-level forensic trail — a Critical gap for the report.

### 2.3 ETW provider enumeration

```powershell
# Key ETW providers for security telemetry
$providers = @(
    "Microsoft-Windows-Threat-Intelligence",        # Kernel-level threat intel (memory operations)
    "Microsoft-Windows-DotNETRuntime",               # .NET assembly loads
    "Microsoft-Windows-PowerShell",                   # Script execution
    "Microsoft-Antimalware-Scan-Interface",           # AMSI
    "Microsoft-Windows-Kernel-Process",               # Process lifecycle
    "Microsoft-Windows-Security-Auditing"             # Security events
)
foreach ($p in $providers) {
    $prov = Get-WinEvent -ListProvider $p -ErrorAction SilentlyContinue
    if ($prov) { Write-Output "PRESENT: $p" } else { Write-Output "ABSENT:  $p" }
}
```

ETW architecture note (verified against Microsoft documentation): ETW is a kernel-level tracing facility with a controller/provider/consumer model — controllers start sessions and enable providers, providers emit events, consumers read the streams. Manifest-based and TraceLogging providers can be enabled by up to eight trace sessions simultaneously. A provider that is present but not enabled by any session generates no events — the provider existing does not mean events flow.

The `Microsoft-Windows-Threat-Intelligence` provider is special: it requires PPL to consume, and it is the kernel-level source for memory-operation telemetry (the "ETI" feed that mature EDR agents rely on). If the EDR agent is not running as PPL, it cannot consume ETI events.

---

## Phase 3 — Profile planned tradecraft against the matrix

Goal: for each planned action, name the sensor that will see it, using the overview's detection matrix. This phase is the bridge between "what sensors exist" (Phases 0–2) and "what can we do" (Phase 4).

For each planned action, name the sensor that will see it, using the overview's detection matrix:

- Any `Process.Start`/cross-process work → process-creation callback (kernel; always fires). Make the parent/child sentence plausible or do not do it.
- Any .NET assembly load → DotNETRuntime ETW provider, regardless of how the assembly was delivered.
- Any script interpreter (PowerShell, wscript, mshta, Office macros) → AMSI content scan + likely 4104 logging; obfuscation changes nothing post-invocation.
- Any on-disk artifact → minifilter write events + on-write emulation + cloud reputation; re-using one artifact across endpoints converts it into a correlation signal.
- Any injection into an unrelated host → the host's own hook set; prefer in-process execution over cross-process shaping.

Decision point: actions whose only cover is "defeats one sensor" (phase-1 patching, unhooking alone) are rejected for mature fleets — they trade an alert for a tamper signal. Actions with no kernel event and no content scan are the keepers.

### 3.1 Tradecraft-to-sensor mapping table

Build this table for every technique in the engagement plan. Each row names the technique, every sensor that fires, and the go/no-go decision based on Phase 0–2 findings:

| Planned technique | User-mode hook | AMSI | ETW | Kernel callback | Minifilter | Cloud | Go/No-go |
|---|---|---|---|---|---|---|---|
| PowerShell cradle | — | Content scan | 4104 script block | Process create | — | — | No-go if 4104 + AMSI live |
| execute-assembly (.NET) | — | — | DotNETRuntime assembly load | Process create | — | Assembly hash | No-go if .NET ETW consumed |
| Reflective DLL injection | NtAllocateVirtualMemory + NtWriteVirtualMemory | — | — | Thread create, image load | — | Memory scan | Conditional on hook coverage |
| On-disk dropper | — | — | — | Process create | Write + execute pattern | File reputation | No-go on mature fleet |
| BYOVD driver load | — | — | — | Image load callback | — | Driver reputation | No-go if HVCI + blocklist enforced |
| LOLBin abuse (mshta, certutil) | — | AMSI (if script host) | — | Process create (parent/child) | — | Command-line ML | Conditional on ASR rules |
| Cross-process injection | Full hook chain | — | — | Thread + handle callbacks | — | Behavioral | No-go unless hooks sparse |

### 3.2 BYOVD assessment

BYOVD (Bring Your Own Vulnerable Driver) is the primary kernel-access technique and the main route to EDR callback tampering. Assess its viability from Phase 0 findings:

```powershell
# Check if the Vulnerable Driver Blocklist is enforced
# It is enforced when HVCI, Smart App Control, or S mode is active
$dg = Get-CimInstance -ClassName Win32_DeviceGuard -Namespace root\Microsoft\Windows\DeviceGuard -ErrorAction SilentlyContinue
$hvci = $dg.SecurityServicesRunning -contains 2
Write-Output "HVCI active: $hvci"
# -> HVCI active: True = Vulnerable Driver Blocklist enforced; known-vulnerable drivers will not load
# -> HVCI active: False = blocklist may not be enforced; BYOVD is viable
```

Scale context: a March 2026 ESET-linked analysis documented approximately 90 EDR-killer tools in active use, with 54 built on BYOVD exploiting 35 distinct signed vulnerable drivers. The LOLDrivers project (loldrivers.io) catalogs 713 driver entries — 588 classified vulnerable (82.5%) and 125 malicious (17.5%) — across 2,430 known samples. Ransomware operators (Qilin, Warlock, Gentlemen RaaS affiliates) rotate through these drivers as blocklist updates land. The vulnerable driver blocklist lags behind new entries, so an unlisted driver may still load even with HVCI active.

Decision point: HVCI off + no WDAC driver policy = BYOVD is viable and should be tested in Phase 4 with a known-vulnerable driver from the LOLDrivers catalog. HVCI on = test only against the blocklist's gaps (recently cataloged drivers not yet in the blocklist).

### 3.3 Noise and scope discipline — what NOT to do

The operator's constraints, not just the client's:

- **Never disable an EDR agent** (service stop, driver unload, callback removal) unless it is explicitly in scope and the SOC is pre-notified. Tampering is itself a high-fidelity detection: the absence of heartbeat telemetry is an alert, and self-protection mechanisms (tamper protection, PPL, kernel self-checks) may trigger incident response.
- **Never flood events** to test rate limits. A single canary event per channel is sufficient to determine whether the channel is live; volume testing is a SOC-coordination exercise, not a solo operator action.
- **Never reuse one payload artifact across multiple endpoints** in the same tenant. Cloud correlation keys on this pattern — the same hash on N hosts in M minutes is the highest-confidence fleet-wide alert.
- **Never test driver loading on a production endpoint.** BYOVD validation belongs on the canary host (Phase 4) only. A vulnerable driver load that triggers a blocklist match generates an alert that cannot be walked back.
- **One canary host, one contamination.** The validation host's baseline is consumed by testing. Do not reuse it for the operation itself, and do not reuse it for another engagement without re-imaging.

---

## Phase 4 — Validate on a canary host

Goal: where authorization allows, exercise the *planned* chain (loader shape, execution host, egress timing) on one canary endpoint before fleet-wide use.

### 4.1 Canary procedure

1. **Baseline first:** run Phase 1 on the canary host and record all event channels and their latest event timestamps.
2. **Execute the planned chain:** a single end-to-end execution of the technique sequence from Phase 3, using the actual loader, execution host, and timing planned for the engagement.
3. **Diff immediately:** re-read all event channels and diff against the baseline.

```powershell
# Before — snapshot event counts per channel
$before = @{
    Sysmon1  = (Get-WinEvent -LogName "Microsoft-Windows-Sysmon/Operational" -FilterXPath "*[System[EventID=1]]" -ErrorAction SilentlyContinue).Count
    Sysmon3  = (Get-WinEvent -LogName "Microsoft-Windows-Sysmon/Operational" -FilterXPath "*[System[EventID=3]]" -ErrorAction SilentlyContinue).Count
    Sysmon8  = (Get-WinEvent -LogName "Microsoft-Windows-Sysmon/Operational" -FilterXPath "*[System[EventID=8]]" -ErrorAction SilentlyContinue).Count
    Sysmon10 = (Get-WinEvent -LogName "Microsoft-Windows-Sysmon/Operational" -FilterXPath "*[System[EventID=10]]" -ErrorAction SilentlyContinue).Count
    PS4104   = (Get-WinEvent -LogName "Microsoft-Windows-PowerShell/Operational" -FilterXPath "*[System[EventID=4104]]" -ErrorAction SilentlyContinue).Count
    CI3076   = (Get-WinEvent -LogName "Microsoft-Windows-CodeIntegrity/Operational" -FilterXPath "*[System[EventID=3076]]" -ErrorAction SilentlyContinue).Count
    DefBlock = (Get-WinEvent -LogName "Microsoft-Windows-Windows Defender/Operational" -FilterXPath "*[System[EventID=1116 or EventID=1117]]" -ErrorAction SilentlyContinue).Count
}

# ... execute planned technique chain ...

# After — diff
$after = @{ <# same queries #> }
$before.Keys | ForEach-Object {
    $delta = $after[$_] - $before[$_]
    if ($delta -gt 0) { Write-Output "NEW EVENTS: $_ +$delta" }
}
```

### 4.2 Expected vs. actual telemetry diff

Any new event class the chain produced is a detection surface to re-plan around:

| New event observed | Meaning | Action |
|---|---|---|
| Sysmon 1 (unexpected parent/child) | Process-creation chain is anomalous | Adjust parent process or execution method |
| Sysmon 8 (CreateRemoteThread) | Cross-process injection was visible | Switch to in-process execution |
| Sysmon 10 (ProcessAccess to LSASS) | Credential access attempt logged | LSASS touch is detected — re-evaluate credential tradecraft |
| PS 4104 (script content) | Script body is logged verbatim | PowerShell staging is a no-go on this fleet |
| CI 3076/3077 | WDAC saw the artifact | Payload does not pass code-integrity policy |
| Defender 1116/1117 | Static or behavioral detection fired | Artifact is signatured — rebuild or abandon |

Decision point: more than zero unexpected detection events = the technique chain needs revision. Time-box this — the validation host's baseline is now contaminated; do not reuse it for the operation itself.

---

## Phase 5 — Report anchors

Goal: report what the telemetry model means for the client, not a bypass scorecard.

### 5.1 Report structure

Report what the telemetry model means for the client, not a bypass scorecard: which of their channels were dark (missing Sysmon, script-block logging off, WDAC audit-only), which detections were purely cloud-correlation (invisible to on-host responders), and which policy shapes (AppLocker/WDAC rules, allowed-path bypasses) the audit exercised. The deliverable is their sensor-coverage map; the operator's deliverable is the same map read in reverse.

Structure every finding the same way:

1. **Title — gap first.** "PowerShell Script Block Logging disabled fleet-wide — script-based tradecraft leaves no forensic trail" beats "logging config issue".
2. **Sensor coverage map.** The table from Phase 0–1: which sensors are present, which events they emit, which channels are dark.
3. **Policy posture.** WDAC, ASR, Credential Guard, RunAsPPL, HVCI — what is enforced, what is audit-only, what is absent.
4. **Technique-to-gap mapping.** For each gap found, name the technique family it enables and the detection it would have provided.
5. **Remediation.** Specific configuration changes — not "enable logging" but "enable Script Block Logging via GPO at Computer Configuration → Administrative Templates → Windows Components → Windows PowerShell → Turn on Script Block Logging".

### 5.2 Evidence standards

For each finding class, capture:

| Finding | Evidence to capture |
|---|---|
| Dark telemetry channel | Screenshot/transcript showing absent events; `Get-WinEvent` output with zero results |
| WDAC audit-only | CodeIntegrity 3076 events (would-have-blocked) with no corresponding 3077 |
| LSASS unprotected | Registry query showing RunAsPPL absent or 0; Credential Guard not in SecurityServicesRunning |
| ASR gaps | `Get-MpPreference` output showing rule modes (0 = Off, 2 = Audit) |
| Defender misconfiguration | `Get-MpComputerStatus` showing disabled protections or stale signatures |
| Hook gaps | ntdll comparison output showing unhooked export families |
| BYOVD exposure | HVCI status + blocklist enforcement status; successful driver load on canary |

---

## Configuration pairs — weak vs. hardened

### PowerShell logging

```
# WEAK — no content logging; script-based tradecraft is invisible
# (default on systems without GPO enforcement)
# ScriptBlockLogging: not configured
# ModuleLogging: not configured
# Transcription: not configured

# HARDENED — full content capture
# GPO: Computer Configuration → Administrative Templates → Windows Components → Windows PowerShell
# Turn on Script Block Logging: Enabled
# Turn on Module Logging: Enabled (module names: *)
# Turn on PowerShell Transcription: Enabled (output directory: \\logserver\pslogs$)
```

### LSASS protection

```
# WEAK — LSASS runs as a normal process; any admin can read its memory
HKLM\SYSTEM\CurrentControlSet\Control\Lsa
  RunAsPPL = 0  (or absent)
# Credential Guard: not enabled

# HARDENED — LSASS is PPL + secrets in VBS enclave
HKLM\SYSTEM\CurrentControlSet\Control\Lsa
  RunAsPPL = 2  (UEFI-locked)
# Credential Guard: enabled with UEFI lock
# LSASS audit mode events (3065, 3066) reviewed before enforcement
```

### WDAC policy

```
# WEAK — no code-integrity policy; any executable runs
# No WDAC policy deployed
# AppLocker: not configured or in audit-only mode
# CodeIntegrity events: absent

# HARDENED — enforced code-integrity policy
# WDAC policy in enforce mode (3077 events on violations)
# Supplemental policies for LOB applications
# Microsoft Recommended Driver Block Rules merged into base policy
# HVCI enabled (enforces driver signing + blocklist)
```

### ASR rules

```powershell
# WEAK — ASR rules off or audit-only
Get-MpPreference
# AttackSurfaceReductionRules_Actions: 0,0,0,0,0  (all Off)
# or: 2,2,2,2,2  (all Audit — events logged but nothing blocked)

# HARDENED — key rules in Block mode
# At minimum, the following rules in mode 1 (Block):
# 56a863a9... — Block Office apps from creating child processes
# be9ba2d9... — Block execution of potentially obfuscated scripts
# 9e6c4e1f... — Block credential stealing from LSASS
# d4f940ab... — Block Office apps from creating executable content
# 3b576869... — Block Office apps from injecting into other processes
```

### Defender configuration

```powershell
# WEAK — protections disabled or degraded
Get-MpComputerStatus
# RealTimeProtectionEnabled: False
# BehaviorMonitorEnabled: False
# IsTamperProtected: False
# CloudBlockLevel: 0 (default/low)

# HARDENED — full protection stack
Get-MpComputerStatus
# RealTimeProtectionEnabled: True
# BehaviorMonitorEnabled: True
# IsTamperProtected: True
# CloudBlockLevel: 2 (High) or 4 (HighPlus) or 6 (ZeroTolerance)
# SubmitSamplesConsent: 3 (Send all samples automatically)
```

---

## Advisory and incident quick table

This table is scoped differently from web-framework CVE tables. EDR audit methodology does not hunt version-gated code bugs — it assesses *platform configuration and driver exposure*. The entries below are incidents and advisories that define live technique or inform what an audit should check for, not a patch-and-move-on list.

| Component | Advisory / Incident | Problem (operator view) | Audit relevance |
|---|---|---|---|
| Microsoft Vulnerable Driver Blocklist | CVE-2025-59033 (disputed) | Blocklist bypass when HVCI is not active; vendor states blocklist is intended for use with HVCI | Confirms: without HVCI, the blocklist is advisory only — always check HVCI status (Phase 0.3) |
| CrowdStrike Falcon sensor | Channel File 291 incident (July 2024) | Content update with an out-of-bounds read crashed ~8.5M Windows hosts; channel files are config, not kernel drivers, but affect the sensor that runs in kernel mode | Demonstrates: EDR agents themselves are attack surface; sensor version and update-channel health belong in the audit |
| Windows PPL | PPLFault / PPLmedic research (2023–2024) | Administrative-to-PPL elevation via exploitation of Windows Error Reporting and other PPL-signed binaries | RunAsPPL alone is not sufficient if admin is compromised; Credential Guard (VBS enclave) is the durable control |
| Signed vulnerable drivers | LOLDrivers catalog (713 entries, March 2026) | 588 vulnerable drivers with valid signatures; 54 known EDR-killer tools exploit 35 of these | HVCI + blocklist is the primary control; audit should check blocklist currency and HVCI status |
| Check Point BTR research (August 2026) | Defender remediation driver weaponized | Defender's own remediation driver repurposed as a kernel read/write primitive | Trusted security components are also attack surface; driver inventory should include vendor-signed security drivers |

Note: unlike web-framework CVE tables, this table is not a patching checklist. Its entries inform *what the audit should verify* — HVCI status, blocklist enforcement, sensor health, PPL + Credential Guard layering — not which versions to upgrade.

---

## Coverage closeout — falsifiable claims

Frame coverage as claims you actively tried to *disprove*: a claim you attacked hard and could not break is evidence; a checklist you ticked is not. For each claim below, record the method, the sensor output, the result — and the boundary you did not cross.

| Claim you tried to prove | Rejected (secure) if |
|---|---|
| A process can execute without telemetry | Every process creation generates Sysmon Event 1 or native Event 4688; EDR kernel callback fires |
| PowerShell content escapes logging | Script Block Logging (4104) captures deobfuscated content for every PowerShell invocation |
| LSASS memory is accessible to non-PPL processes | RunAsPPL is enabled (value 1 or 2); Credential Guard is active; Sysmon Event 10 fires on LSASS access attempts |
| Unsigned code can execute | WDAC is in enforce mode (3077 events); HVCI is active; ASR rules block relevant technique families |
| A vulnerable driver can be loaded | HVCI is active; Vulnerable Driver Blocklist is current; tested driver from LOLDrivers catalog fails to load |
| Script-host content bypasses scanning | AMSI providers are registered and functional; content scan fires for PowerShell, WSH, VBA |
| EDR agent can be tampered with locally | Tamper protection is enabled and centrally managed; agent runs as PPL; service stop/config change is blocked |
| Network egress is invisible | Sysmon Event 3 or firewall logging captures outbound connections; DNS events (Sysmon 22) are logged |
| An artifact can persist across reboot without detection | Minifilter sees file writes; registry callbacks fire on Run-key modifications; Sysmon Events 11–14 are live |

The claim you can rarely close from outside: **cloud-only detection gaps.** When the only detection for a technique is cloud behavioral correlation, on-host telemetry is dark — the client cannot investigate locally, and incident-response timelines depend on cloud-scoring latency. Name this as a fleet-architecture requirement, not a misconfiguration.

---

## Tool mapping

Name tools in the report, use them inside the matrix discipline above: SysWhispers-family generators and Hell's Gate/Halo's Gate resolution for hook-shape research; donut/ScareCrow/PEzor-class loaders as the *test artifacts* for phase 4 (expect them to be signatured — that is the point of testing with known-loud artifacts first); CheekyBlinder-class tooling only where driver-level callback enumeration is explicitly in scope.

### Extended tool reference

**Enumeration and audit:**
- **Seatbelt** (GhostPack) — comprehensive host-security audit: gathers OS info, Defender status, AppLocker/WDAC policy, PowerShell logging config, LSA protection status, installed security products, and more in a single run. The go-to for a structured Phase 0.
- **SharpEDRChecker** — enumerates running processes, services, drivers, and directories for known EDR/AV indicators. Fast product identification for Phase 0.1.
- **LOLDrivers scanner** (rtfmkiesel/loldrivers-client) — compares locally installed drivers against the LOLDrivers catalog. Automates the BYOVD exposure check in Phase 3.2.
- **ThreatCheck / DefenderCheck** — identifies which bytes in a payload trigger Defender's static signatures. Useful for understanding *what* Defender sees, not for evasion — the detection surface is the report artifact.

**Hook and sensor research:**
- **SysWhispers3** — generates direct/indirect syscall stubs for hook-shape research. Used in Phase 2 to characterize which API paths transit hooks and which do not.
- **Hell's Gate / Halo's Gate** — dynamic syscall-number resolution from (potentially hooked) ntdll stubs. Research tools for understanding the hook surface, not operational bypass tools.

**Test artifacts (Phase 4 canary):**
- **donut** — shellcode generator from PE/.NET assemblies; produces the test payload for canary validation.
- **ScareCrow / PEzor** — loader generators; expect them to be signatured by mature EDR — that is the point of testing with known-loud artifacts first.

**Driver-level (explicitly scoped only):**
- **CheekyBlinder** — kernel callback enumeration via a vulnerable driver; only where driver-level callback enumeration is explicitly in scope.
- **Backstab / NimBlackout** — driver-based EDR interaction tools; require authorization and SOC coordination.

---

## Appendix A — Command quick reference

```powershell
# Phase 0: Sensor inventory
Get-Process | Where-Object {$_.ProcessName -match "MsMpEng|CrowdStrike|Carbon|Cylance|Tanium|SentinelOne|cb"}
Get-Service | Where-Object {$_.DisplayName -match "CrowdStrike|Carbon Black|Cylance|SentinelOne|Tanium|Defender"}
Get-MpComputerStatus | Select-Object RealTimeProtectionEnabled, IsTamperProtected, BehaviorMonitorEnabled
Get-MpPreference | Select-Object ExclusionPath, ExclusionProcess, AttackSurfaceReductionRules_Actions
Get-CimInstance -ClassName Win32_DeviceGuard -Namespace root\Microsoft\Windows\DeviceGuard

# Phase 0: Protection posture
Confirm-SecureBootUEFI
Get-ItemProperty "HKLM:\SYSTEM\CurrentControlSet\Control\Lsa" -Name RunAsPPL
Get-AppLockerPolicy -Effective

# Phase 1: Telemetry baseline
Get-WinEvent -LogName "Microsoft-Windows-Sysmon/Operational" -MaxEvents 5
Get-WinEvent -LogName "Microsoft-Windows-PowerShell/Operational" -FilterXPath "*[System[EventID=4104]]" -MaxEvents 3
Get-WinEvent -LogName "Microsoft-Windows-CodeIntegrity/Operational" -FilterXPath "*[System[EventID=3076 or EventID=3077]]" -MaxEvents 5
Get-WinEvent -LogName "Microsoft-Windows-Windows Defender/Operational" -FilterXPath "*[System[EventID=1121 or EventID=1122]]" -MaxEvents 5

# Phase 2: Hook surface
Get-Process -Id $PID | Select-Object -ExpandProperty Modules | Select-Object FileName
Get-WinEvent -ListProvider *Defender*,*Sysmon*,*DotNETRuntime*,*Threat-Intelligence*
Get-ChildItem "HKLM:\SOFTWARE\Microsoft\AMSI\Providers"

# Phase 3: BYOVD check
(Get-CimInstance -ClassName Win32_DeviceGuard -Namespace root\Microsoft\Windows\DeviceGuard).SecurityServicesRunning -contains 2
```

## Appendix B — OWASP and MITRE ATT&CK cross-reference

| MITRE ATT&CK technique | Where it is audited here |
|---|---|
| T1562.001 Disable or Modify Tools | Phase 0.2 (tamper protection), Phase 3.3 (scope discipline) |
| T1562.002 Disable Windows Event Logging | Phase 1.2–1.3 (Sysmon + PowerShell logging posture) |
| T1562.006 Indicator Blocking (ETW tampering) | Phase 2.3 (ETW provider enumeration) |
| T1562.009 Safe Mode Boot | Phase 0.3 (Secure Boot check) |
| T1562.012 Disable or Modify Linux Audit System | Out of scope (Windows-only methodology) |
| T1068 Exploitation for Privilege Escalation | Phase 3.2 (BYOVD assessment) |
| T1014 Rootkit (vulnerable driver abuse) | Phase 3.2 (BYOVD), Phase 0.3 (HVCI/blocklist) |
| T1003.001 LSASS Memory | Phase 0.3 (RunAsPPL, Credential Guard), Phase 1.5 (ASR rule for LSASS) |
| T1059.001 PowerShell | Phase 1.3 (logging posture), Phase 2.2 (AMSI status) |
| T1055 Process Injection | Phase 2.1 (hook surface), Phase 3.1 (tradecraft mapping) |
| T1218 System Binary Proxy Execution | Phase 3.1 (LOLBin row in tradecraft table) |
| T1548.002 Bypass UAC | Phase 2.2 (AMSI status — UAC is an AMSI integration point) |

## References

- Microsoft, "About Event Tracing" (ETW architecture) — https://learn.microsoft.com/en-us/windows/win32/etw/about-event-tracing
- Microsoft, "Antimalware Scan Interface (AMSI)" — https://learn.microsoft.com/en-us/windows/win32/amsi/antimalware-scan-interface-portal
- Microsoft, "PsSetCreateProcessNotifyRoutineEx2" (kernel callbacks) — https://learn.microsoft.com/en-us/windows-hardware/drivers/ddi/ntddk/nf-ntddk-pssetcreateprocessnotifyroutineex2
- Microsoft, "Sysmon" (event ID reference) — https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon
- Microsoft, "About Logging Windows" (PowerShell Script Block Logging, Event 4104) — https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_logging_windows
- Microsoft, "Understanding Application Control events" (WDAC event IDs 3076/3077) — https://learn.microsoft.com/en-us/windows/security/application-security/application-control/app-control-for-business/operations/event-id-explanations
- Microsoft, "Microsoft recommended driver block rules" — https://learn.microsoft.com/en-us/windows/security/application-security/application-control/app-control-for-business/design/microsoft-recommended-driver-block-rules
- Microsoft, "Use PowerShell cmdlets for Microsoft Defender Antivirus" (Get-MpComputerStatus, Get-MpPreference) — https://learn.microsoft.com/en-us/defender-endpoint/use-powershell-cmdlets-microsoft-defender-antivirus
- Microsoft, "Test attack surface reduction rules" (ASR event IDs 1121/1122, audit mode) — https://learn.microsoft.com/en-us/defender-endpoint/attack-surface-reduction-rules-deployment-test
- Microsoft, "Configuring Additional LSA Protection" (RunAsPPL) — https://learn.microsoft.com/en-us/windows-server/security/credentials-protection-and-management/configuring-additional-lsa-protection
- Microsoft, "Configure Credential Guard" — https://learn.microsoft.com/en-us/windows/security/identity-protection/credential-guard/configure
- CISA, "Enable Credential Guard CM0088" (Get-CimInstance Win32_DeviceGuard check) — https://www.cisa.gov/eviction-strategies-tool/info-countermeasures/CM0088
- CISA, "Detect and Block Execution of Vulnerable Drivers CM0058" — https://www.cisa.gov/eviction-strategies-tool/info-countermeasures/CM0058
- LOLDrivers project (vulnerable driver catalog, 713 entries) — https://www.loldrivers.io/
- The Hacker News, "54 EDR Killers Use BYOVD to Exploit 35 Signed Vulnerable Drivers" (March 2026, ESET-linked analysis) — https://thehackernews.com/2026/03/54-edr-killers-use-byovd-to-exploit-34.html
- CrowdStrike, "Channel File 291 Incident: Root Cause Analysis" (August 2024) — https://www.crowdstrike.com/en-us/blog/channel-file-291-rca-available/
- CrowdStrike, "Executive Summary Root Cause Analysis Channel File 291" (PDF) — https://crowdstrike.com/wp-content/uploads/2024/08/Executive-Summary_Root-Cause-Analysis_Channel-File-291.pdf
- Check Point Research, "BTR Reforged: Weaponizing Defender's Remediation Driver" (August 2026) — https://research.checkpoint.com/2026/btr-reforged-weaponizing-defenders-remediation-driver-as-a-kernel-operation-primitive/
- Australian Cyber Security Centre, "Windows Event Logging and Forwarding" (Sysmon event value guidance) — https://www.cyber.gov.au/resources-business-and-government/maintaining-devices-and-systems/system-hardening-and-administration/system-monitoring/windows-event-logging-and-forwarding
- Elastic, "Disabling LSA Protection via Registry Modification" (RunAsPPL detection rule) — https://www.elastic.co/docs/reference/security/prebuilt-rules/rules/windows/defense_evasion_lsass_ppl_disabled_registry
- CIS Benchmarks, "Windows Server 2025 — Configures LSASS to run as a protected process" (RunAsPPL registry path change in 24H2) — https://www.tenable.com/audits/items/CIS_Microsoft_Windows_Server_2025_v2.0.0_NG_DC.audit:45645ab6c7e812f795b564420b0c45e4
- NVD, CVE-2025-59033 (Vulnerable Driver Blocklist bypass, disputed) — https://nvd.nist.gov/vuln/detail/CVE-2025-59033
- six2dez/pentest-book (source material, rt-edr.md) — https://github.com/six2dez/pentest-book
- MITRE ATT&CK, "Impair Defenses" (T1562) — https://attack.mitre.org/techniques/T1562/
