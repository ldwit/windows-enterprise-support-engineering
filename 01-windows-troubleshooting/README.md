# Project 1: Windows Startup and Application Troubleshooting

> **Status:** Complete

> Hit a problem along the way? See [Troubleshooting this lab](#troubleshooting-this-lab). The customer-style root cause write-ups for both cases are in [rca.md](rca.md).

Reproduce, diagnose, and fix the two most common Windows endpoint tickets: a machine that boots slowly because of a misbehaving third-party service, and an application that crashes on launch because a file it depends on is missing. Every step uses free, built-in, or Sysinternals tools.

**Tools:** Event Viewer, Diagnostics-Performance event log, msconfig, Autoruns, Process Monitor, Reliability Monitor, PowerShell 7, the in-box C# compiler (`csc.exe`)
**Lab used in this tutorial:** Windows 11 Enterprise Evaluation build 26300 in VirtualBox 7.2, restored to the `baseline` snapshot from Project 0
**Estimated time:** 2–3 hours, including two reboots of about 10 minutes each

## What you'll learn

- How to measure boot time with Windows' own boot performance events (Diagnostics-Performance ID 100), and how to find what slowed it down (ID 101).
- What Service Control Manager events 7000, 7009, and 7011 mean, and why a slow boot can leave **no** errors in the System log.
- How to find unknown, unsigned startup items with msconfig and Autoruns.
- How to read Application Error 1000 and .NET Runtime 1026 for a crashing app, and why `KERNELBASE.dll` is almost never the culprit.
- How to use Process Monitor to find a missing file when the event log only says "file not found".
- How to use Reliability Monitor to answer "what changed, and when?"

## Prerequisites

- A completed [Project 0 lab](../00-lab-environment/README.md), restored to the `baseline` snapshot.
- Sysinternals at `C:\Tools\Sysinternals` and on `PATH` (installed in Project 0).
- **Run every command in an elevated PowerShell 7 window.** Right-click **Start → Terminal (Admin)**, click **Yes**, then type `pwsh`. Several logs used here can only be read as Administrator, and a non-elevated window fails quietly (see [Troubleshooting](#troubleshooting-this-lab)).

### Getting the scripts into the VM

Each case uses scripts from [`scripts/`](scripts/). Save each one in the VM the same way as Project 0:

```powershell
New-Item -ItemType Directory -Path C:\LabSetup -Force
notepad C:\LabSetup\case-a-break.ps1     # paste the file's Raw contents, Ctrl+S
pwsh -File C:\LabSetup\case-a-break.ps1
```

| Script | What it does |
|---|---|
| [`case-a-break.ps1`](scripts/case-a-break.ps1) | Compiles and installs **Contoso Inventory Agent**, an Automatic service that hangs for 120 s in its start routine |
| [`case-a-fix.ps1`](scripts/case-a-fix.ps1) | Stops and disables the agent (`-Remove` also deletes it) |
| [`case-b-install.ps1`](scripts/case-b-install.ps1) | Compiles and installs **Contoso Inventory Viewer**, a small working app. Run it again to repair the app. |
| [`case-b-break.ps1`](scripts/case-b-break.ps1) | Breaks the app: `-Mode Dll` (default) removes its DLL, `-Mode Registry` points its config at a missing folder |

The "vendor" software is compiled on the spot with the C# compiler that ships with every copy of Windows (`C:\Windows\Microsoft.NET\Framework64\v4.0.30319\csc.exe`), so there's nothing to download and nothing closed-source.

---

## Step 0: Record a healthy baseline

You can't call a boot "slow" without a number to compare it to.

1. On the host, restore the snapshot and start the VM:

   ```bash
   VBoxManage controlvm Win11-Lab poweroff 2>/dev/null
   VBoxManage snapshot Win11-Lab restore baseline
   VBoxManage startvm Win11-Lab
   ```

2. Sign in, then **leave the VM idle for about 10 minutes.** Windows writes its boot performance event only after the boot has finished *and* the system has settled.
3. In an elevated `pwsh` window:

   ```powershell
   "== Last boot =="
   (Get-CimInstance Win32_OperatingSystem).LastBootUpTime
   "== Boot performance events (ID 100) =="
   Get-WinEvent -FilterHashtable @{LogName='Microsoft-Windows-Diagnostics-Performance/Operational'; Id=100} -MaxEvents 3 |
     ForEach-Object {
       $x = [xml]$_.ToXml(); $d = @{}
       $x.Event.EventData.Data | ForEach-Object { $d[$_.Name] = $_.'#text' }
       [pscustomobject]@{ Time = $_.TimeCreated; BootTimeMs = $d.BootTime; MainPathMs = $d.MainPathBootTime; PostBootMs = $d.BootPostBootTime }
     } | Format-Table -AutoSize
   "== Startup service errors (7000/7009/7011) =="
   Get-WinEvent -FilterHashtable @{LogName='System'; Id=7000,7009,7011; StartTime=(Get-Date).AddHours(-1)} -ErrorAction SilentlyContinue | Measure-Object | Select-Object Count
   ```

![Baseline boot time](evidence/01-baseline-boot-time.png)

**What you should see:** a row for the boot you just did, and a count of `0` startup service errors. In this lab:

| Measure | Healthy baseline | Meaning |
|---|---|---|
| `BootTimeMs` | **31,065 ms** | Total: power-on until the system is idle after sign-in |
| `MainPathMs` | **8,865 ms** | Power-on until the desktop is shown |
| `PostBootMs` | **22,200 ms** | Desktop shown until the system is idle (startup apps, services, and background work) |

**What it tells you:** this is the number every "it's slow" claim gets compared to. Older rows in the table are from earlier boots, such as the long first boot after Windows Setup, so use the row for the boot you just did.

---

## Case A: "The PC takes forever to be usable after boot"

> **Ticket:** "Since IT pushed the new inventory agent, my laptop shows the desktop quickly but then it's frozen for a minute or more. Nothing pops up. It's every single morning."

### A1. Reproduce

Run [`case-a-break.ps1`](scripts/case-a-break.ps1), then reboot:

```powershell
pwsh -File C:\LabSetup\case-a-break.ps1
Restart-Computer
```

The script compiles `C:\LabCases\CaseA\ContosoInvAgent.exe` and registers it as **Contoso Inventory Agent** (`ContosoInvAgent`), set to start automatically as LocalSystem. On start, the agent connects to the Service Control Manager (SCM) properly, then spins one CPU core for 120 seconds "retrying an unreachable license server" before it reports RUNNING. It writes `C:\LabCases\CaseA\agent.log` so you can match its behavior to the event logs.

**What you should see:**

```text
Compiled C:\LabCases\CaseA\ContosoInvAgent.exe
Created service ContosoInvAgent.
[SC] QueryServiceConfig SUCCESS

SERVICE_NAME: ContosoInvAgent
        TYPE               : 10  WIN32_OWN_PROCESS
        START_TYPE         : 2   AUTO_START
        BINARY_PATH_NAME   : "C:\LabCases\CaseA\ContosoInvAgent.exe"
        DISPLAY_NAME       : Contoso Inventory Agent
        SERVICE_START_NAME : LocalSystem
```

Sign in as soon as the sign-in screen appears, then leave the VM idle for 10 minutes.

### A2. Diagnose: measure the boot

```powershell
$boot = (Get-CimInstance Win32_OperatingSystem).LastBootUpTime
Get-WinEvent -FilterHashtable @{LogName='Microsoft-Windows-Diagnostics-Performance/Operational'; StartTime=$boot} |
  ForEach-Object {
    $x = [xml]$_.ToXml(); $d = @{}
    $x.Event.EventData.Data | ForEach-Object { $d[$_.Name] = $_.'#text' }
    [pscustomobject]@{ Time=$_.TimeCreated; Id=$_.Id; BootMs=$d.BootTime; MainPathMs=$d.MainPathBootTime; PostBootMs=$d.BootPostBootTime; Name=$d.Name; TotalMs=$d.TotalTime; DegradationMs=$d.DegradationTime }
  } | Format-Table -AutoSize
```

![Boot performance after the break](evidence/04-case-a-boot-performance.png)

**What you should see:**

| Measure | Baseline | Broken |
|---|---|---|
| Boot time (ID 100) | 31.1 s | **96.0 s** |
| Main path | 8.9 s | 6.8 s |
| Post-boot | 22.2 s | **89.2 s** |

and an **ID 101** with `DegradationMs` of about **80,000**.

**What it tells you:** the main path didn't change, so the desktop appeared on time. All of the extra minute is **post-boot**: something keeps the machine busy *after* sign-in. That matches the user's "desktop shows, then it's frozen" perfectly. The 100-series IDs in this log tell you *what kind* of thing caused the delay:

| ID | Meaning |
|---|---|
| 100 | Boot summary: total, main path, and post-boot times |
| 101 | An **application** took longer than usual to start |
| 102 | A **driver** took longer than usual to initialize |
| 103 | A **service** took longer than usual to start |
| 106–110 | Background optimizations, devices, and other delays |
| 200–203 | The same idea for **shutdown** (203 = a service slowed shutdown) |

### A3. Diagnose: find out who event 101 is blaming

```powershell
$e = Get-WinEvent -FilterHashtable @{LogName='Microsoft-Windows-Diagnostics-Performance/Operational'; Id=101; StartTime=(Get-CimInstance Win32_OperatingSystem).LastBootUpTime}
([xml]$e.ToXml()).Event.EventData.Data | Select-Object Name, '#text' | Format-Table -AutoSize
```

**What you should see:**

```text
Name               #text
----               -----
Name               ContosoInvAgent.exe
FriendlyName
Version            0.0.0.0
TotalTime          85581
DegradationTime    80581
Path               C:\LabCases\CaseA\ContosoInvAgent.exe
ProductName
CompanyName
```

In the GUI: `eventvwr.msc` → **Applications and Services Logs → Microsoft → Windows → Diagnostics-Performance → Operational**.

**What it tells you:** Windows itself names `ContosoInvAgent.exe` as the cause of 80 seconds of boot delay. The empty company and product names and the version `0.0.0.0` are a clue in their own right, because real vendor binaries nearly always carry version information. Windows logged it as 101 (an application), not 103 (a service), because it measures the *process*; you find out that the process is a service in the next step.

### A4. Diagnose: check the System log

The System log is the usual first stop for a startup problem, so check it, but notice what it *doesn't* say:

```powershell
$boot = (Get-CimInstance Win32_OperatingSystem).LastBootUpTime
Get-WinEvent -FilterHashtable @{LogName='System'; ProviderName='Service Control Manager'; StartTime=$boot} |
  Where-Object { $_.Id -in 7000,7009,7011,7022 } | Select-Object TimeCreated, Id, Message | Format-List
```

**What you should see:** nothing. In this lab, the hung agent produced **no** 7000, 7009, 7011, or 7022 events.

**What it tells you:** a service that connects to the SCM and then sits in "start pending" is waited on quietly. The SCM is only *required* to complain about specific failures:

| Event | Meaning | When you'll see it |
|---|---|---|
| **7000** | "The *X* service failed to start due to the following error" | The start attempt failed. Read the error text: 1053 means it didn't respond in time. |
| **7009** | "A timeout was reached (*N* milliseconds) while waiting for the *X* service to connect" | The process started but **never connected** to the SCM. Usually paired with 7000. |
| **7011** | "A timeout (*N* milliseconds) was reached while waiting for a transaction response from the *X* service" | The service connected but **didn't answer a control request** (start, stop, shutdown) in time. |
| **7022** | "The *X* service hung on starting" | The service stayed in start pending without updating its progress. |

So **a clean System log doesn't mean a clean boot.** The Diagnostics-Performance log is the one that measures the user's actual experience. You'll see 7000 and 7009 in action in [What we got wrong first](#what-we-got-wrong-first).

### A5. Diagnose: find the startup item (msconfig and Autoruns)

The boot events tell you *what was slow*. These tools tell you *what launches at boot*, which is how you'd find the agent on a machine where the boot events have already rolled over.

**msconfig:** run `msconfig` → **Services** tab → tick **Hide all Microsoft services**.

![msconfig Services tab](evidence/05-case-a-msconfig.png)

**What you should see:** a short list with **Contoso Inventory Agent**, Manufacturer **Unknown**, next to Oracle's signed VirtualBox service. Close msconfig with **Cancel**. Unticking a service here is a quick way to test a boot without it; it's the GUI version of the fix in A6.

**Autoruns:** run `autoruns64` as admin, then **Options → Hide Microsoft Entries**, **Options → Hide Windows Entries**, **Options → Scan Options → Verify code signatures → Rescan**, and open the **Services** tab.

![Autoruns Services tab](evidence/06-case-a-autoruns.png)

**What you should see:** `ContosoInvAgent` highlighted pink with **(Not Verified)** and no publisher, next to `VBoxService` **(Verified) Oracle America, Inc.**

**The same thing from the command line**, which is handy for pasting into a ticket:

```powershell
autorunsc64.exe -accepteula -nobanner -a s -s -m
```

```text
HKLM\System\CurrentControlSet\Services
   ContosoInvAgent
     "C:\LabCases\CaseA\ContosoInvAgent.exe"
     (Not Verified)
     0.0.0.0
     C:\LabCases\CaseA\ContosoInvAgent.exe
     11/28/2026 10:55:22 AM
```

`-a s` limits output to services, `-s` verifies signatures, and `-m` hides Microsoft entries. The file timestamp (10:55:22) is when the agent appeared on disk, which on a real ticket you'd compare to "when did this start?". An `Adobe Type Manager / atmfd.dll — File not found` entry may also appear; that's a harmless leftover from a font driver Windows removed years ago.

### A6. Fix and verify

On a customer's machine, you **disable** the agent rather than deleting it, so the vendor can still investigate and IT can re-enable it once a fixed build ships:

```powershell
pwsh -File C:\LabSetup\case-a-fix.ps1
Restart-Computer
```

![Agent disabled](evidence/09-case-a-fix-disabled.png)

**What you should see:** `Stopped and disabled ContosoInvAgent.` and `START_TYPE : 4 DISABLED`.

After the reboot, wait 10 minutes and run the A2 command again, plus `sc.exe queryex ContosoInvAgent`.

![Boot time after the fix](evidence/10-case-a-verified-boot.png)

**What you should see:**

| Measure | Baseline | Broken | Fixed |
|---|---|---|---|
| Boot time | 31.1 s | 96.0 s | **28.7 s** |
| Post-boot | 22.2 s | 89.2 s | **22.2 s** |
| ID 101 for ContosoInvAgent.exe | none | 80.6 s degradation | **none** |

The service shows `STOPPED` with `WIN32_EXIT_CODE : 1077`, which is `ERROR_SERVICE_NEVER_STARTED`: Windows didn't even try to start it. A **200** and **203** may appear too; those are about the *shutdown* before this boot (203 might name a Windows service such as AppXSvc adding about a second), which is normal.

### What we got wrong first

The first version of this lab followed the usual advice: "create a service that points at a script which sleeps for 120 seconds." The service's binary path was `powershell.exe -File inventory-agent.ps1`.

![First attempt: service pointing at powershell.exe](evidence/02-case-a-service-config.png)

It produced exactly the textbook events:

![7000 and 7009 from the first attempt](evidence/03-case-a-event-7009.png)

```text
10:42:30 AM  7000  The ContosoInvAgent service failed to start due to the following error:
                   The service did not respond to the start or control request in a timely fashion.
10:42:30 AM  7009  A timeout was reached (45000 milliseconds) while waiting for the ContosoInvAgent service to connect.
```

But the data didn't support the story:

- Boot time was **29.3 s**, no slower than the baseline, and there was no ID 101 or 103.
- The OS started at **10:42:23** (Kernel-General 12) and the SCM logged the "45000 ms" timeout at **10:42:30**, only 7 seconds later. There was no clock change (Kernel-General 1) to explain the gap.
- Afterwards, the service was `STOPPED` and no `powershell.exe` with `inventory-agent.ps1` was running.

**Conclusion:** `powershell.exe` isn't a service program; it never calls the service API to connect to the SCM. The SCM gave up on it quickly and logged the configured timeout value (45,000 ms, the default on this build, since `ServicesPipeTimeout` wasn't set) rather than how long it actually waited. The events looked right, but nothing slowed down. A real hung agent *connects* and then hangs, which is what the compiled service in A1 does.

**The lesson:** 7000 and 7009 mean "this service failed to start", **not** "this service made boot slow". Always confirm a suspected cause with the boot performance numbers before you blame it.

---

## Case B: "The app does nothing when I click it"

> **Ticket:** "Contoso Inventory Viewer worked yesterday. Today I double-click it and nothing happens. No error, nothing. I've tried it a few times."

### B1. Install a working app first

You can't diagnose "broken" without knowing what "working" looks like.

```powershell
pwsh -File C:\LabSetup\case-b-install.ps1
& 'C:\Program Files\Contoso\InventoryViewer\InventoryViewer.exe'
```

![Working app](evidence/11-case-b-working-app.png)

The script compiles two files into `C:\Program Files\Contoso\InventoryViewer\`, **`InventoryViewer.exe`** (the app) and **`ContosoCore.dll`** (a shared component it calls), and sets the registry value `HKLM\SOFTWARE\Contoso\InventoryViewer\DataFolder` to a folder with three sample `.csv` files.

**What you should see:** a message box saying **"Loaded 3 inventory items from C:\ProgramData\Contoso\Inventory"**.

### B2. Reproduce

```powershell
pwsh -File C:\LabSetup\case-b-break.ps1
& 'C:\Program Files\Contoso\InventoryViewer\InventoryViewer.exe'
Start-Sleep 5
& 'C:\Program Files\Contoso\InventoryViewer\InventoryViewer.exe'
```

The script moves `ContosoCore.dll` into `C:\LabCases\CaseB\quarantine`, the way an antivirus quarantine or a bad uninstall of a shared component would.

![Breaking the app](evidence/12-case-b-break.png)

**What you should see:** only `InventoryViewer.exe` left in the listing, and when you launch the app, **nothing**. No message box and no error. That's the user's whole report.

### B3. Diagnose: the Application log (1000 and 1026)

```powershell
Get-WinEvent -FilterHashtable @{LogName='Application'; Id=1000,1026; StartTime=(Get-Date).AddMinutes(-15)} |
  Sort-Object TimeCreated | Select-Object TimeCreated, Id, ProviderName, Message | Format-List
```

In the GUI: `eventvwr.msc` → **Windows Logs → Application → Filter Current Log…** → `1000,1026`.

![Event 1026](evidence/13-case-b-event-1026.png)

**What you should see:** one pair per launch.

```text
Id           : 1026
ProviderName : .NET Runtime
Message      : Application: InventoryViewer.exe
               Framework Version: v4.0.30319
               Description: The process was terminated due to an unhandled exception.
               Exception Info: System.IO.FileNotFoundException
                  at Program.Run(System.String)
                  at Program.Main()

Id           : 1000
ProviderName : Application Error
Message      : Faulting application name: InventoryViewer.exe, version: 0.0.0.0
               Faulting module name: KERNELBASE.dll, version: 10.0.26100.10068
               Exception code: 0xe0434352
               Faulting application path: C:\Program Files\Contoso\InventoryViewer\InventoryViewer.exe
```

**What it tells you:**

- **1026 (.NET Runtime)** says the app is a .NET app and died from an unhandled `FileNotFoundException` inside `Program.Run`. On .NET Framework 4 it does **not** say *which* file.
- **1000 (Application Error)** says the faulting module is `KERNELBASE.dll` with exception code **`0xe0434352`**. That code means "a .NET exception nobody caught", and `KERNELBASE.dll` is just where Windows raises every such exception. **Don't blame KERNELBASE.dll, and don't run `sfc /scannow` because of it.** It's the messenger, not the culprit.

So the event log tells you *what kind* of failure and *where in the code*, but not *what is missing*. That's the job of the next tool.

### B4. Diagnose: Process Monitor

1. Run `procmon64` as admin. It starts capturing immediately.
2. **Filter → Filter…**, add the rules below, clicking **Add** after each, then **OK**:
   - `Process Name` `is` `InventoryViewer.exe` → **Include**
   - `Result` `is` `NAME NOT FOUND` → **Include**

   Rules on different columns are ANDed together, so you see only "not found" results from this app.
3. Press **Ctrl+X** to clear the capture, launch the app once, wait 3 seconds, then press **Ctrl+E** to stop capturing.
4. **Filter → Highlight…** → `Path` `contains` `ContosoCore`.

![Process Monitor, filtered to NAME NOT FOUND](evidence/14-case-b-procmon-full.png)

**What you should see:** about 30 rows, and two highlighted:

```text
CreateFile  C:\Program Files\Contoso\InventoryViewer\ContosoCore.dll  NAME NOT FOUND
CreateFile  C:\Program Files\Contoso\InventoryViewer\ContosoCore.exe  NAME NOT FOUND
```

**What it tells you:** the app looked for **`ContosoCore.dll` in its own folder** (and then for a `.exe` with the same name) and didn't find it. That's the answer.

Most of the other rows are **normal noise** that you'll see on any healthy .NET app: OLE and RPC tuning keys, `InventoryViewer.exe.config`, `InventoryViewer.INI`, NativeImages folders, and SMARTLOCKER keys. To pick out the real culprit in a capture like this, look for:

- a file **the app's own code needs**, not an optional setting,
- in **the app's own folder** (or a path from its configuration),
- **just before the process exits**.

> **Tip:** a missing file in a folder that doesn't exist shows up as **PATH NOT FOUND**, not NAME NOT FOUND. The .NET loader also checks `ContosoCore\ContosoCore.dll` in a subfolder, and those rows were hidden by our filter. When hunting a missing file, include both results.

### B5. Diagnose: Reliability Monitor

Reliability Monitor is the quickest way to answer "it worked yesterday, so what changed?"

```powershell
perfmon /rel
```

![Reliability Monitor](evidence/15-case-b-reliability-monitor.png)

**What you should see:** the stability index dropping today, with a red ❌ under **Application failures** and one **"InventoryViewer.exe — Stopped working"** entry per crash. Double-click one for details:

![Problem details](evidence/16-case-b-problem-details.png)

**What it tells you:** the problem event name **`CLR20r3`** means a .NET app crashed, and **Problem Signature 09** gives the exception type, `System.IO.FileNotFoundException`. It's the same story as event 1026, in a form you can screenshot for a user.

Notice what's **missing**: the app's install doesn't appear under Informational events, but the Windows ADK installs from Project 0 do. Reliability Monitor records Windows Installer (MSI) and Store installs. A script or xcopy deployment, a manual file copy, or an antivirus quarantine leaves no trace there. That's why you still need Process Monitor.

### B6. Fix and verify

On a real machine, the fix is to **repair or reinstall** the app, which puts the shared component back. (If antivirus quarantined it, restore it from quarantine and add an exclusion only after confirming the file is legitimate.) Here, the install script is the "repair":

```powershell
pwsh -File C:\LabSetup\case-b-install.ps1
& 'C:\Program Files\Contoso\InventoryViewer\InventoryViewer.exe'

$fixed = (Get-Item 'C:\Program Files\Contoso\InventoryViewer\ContosoCore.dll').LastWriteTime
"Repaired at: $fixed"
Get-WinEvent -FilterHashtable @{LogName='Application'; Id=1000,1026; StartTime=$fixed} -ErrorAction SilentlyContinue | Measure-Object | Select-Object Count
```

![App working again after the repair](evidence/18-case-b-fixed-app.png)

![No crashes after the repair](evidence/17-case-b-fix-no-new-crashes.png)

**What you should see:** `ContosoCore.dll` back in the listing, the **"Loaded 3 inventory items…"** message box, and **`Count : 0`**: no crash events since the repair.

### Try it yourself: the bad registry key variant

The same app can also be broken through its configuration, which is common after a botched migration or a wrong Group Policy Preference:

```powershell
pwsh -File C:\LabSetup\case-b-break.ps1 -Mode Registry
```

This points `DataFolder` at `D:\ContosoData\Inventory`, which doesn't exist. This variant isn't shown in the screenshots above. Use the same steps to diagnose it: expect a 1026 with a different exception type, and in Process Monitor, filter on **PATH NOT FOUND** and look for the `D:\ContosoData` path right after a `RegQueryValue` of `DataFolder` that **succeeds**. The registry read works; the value it returns is wrong. Repair it with `case-b-install.ps1`.

---

## Root cause and prevention

| | Case A: slow boot | Case B: app crash |
|---|---|---|
| **Root cause** | A third-party Automatic service spent 120 s in its start routine, keeping a CPU core busy, which added about 80 s to post-boot time | A required DLL, `ContosoCore.dll`, was removed from the app's install folder |
| **Key evidence** | Diagnostics-Performance 100 (96.0 s against 31.1 s) and 101 naming `ContosoInvAgent.exe` | 1026 `FileNotFoundException` and Process Monitor `NAME NOT FOUND` on `ContosoCore.dll` |
| **Fix** | Disable the service; vendor fixes the start routine | Repair or reinstall the app |
| **Prevention** | Pilot agents on a test ring and compare boot ID 100 before and after; require services to report start progress and do slow work after reporting RUNNING | Deploy apps as MSI or MSIX so Repair works and Reliability Monitor records the install; exclude signed vendor folders from AV only after review |

The full write-ups, with timelines, are in [rca.md](rca.md).

## Troubleshooting this lab

| Symptom | Likely cause | What to do |
|---|---|---|
| `Get-WinEvent` returns nothing for Diagnostics-Performance, or **"Access denied for log"** / **"Attempted to perform an unauthorized operation"** | The window isn't elevated. With `-ErrorAction SilentlyContinue`, the access error is hidden and the query just looks empty. | Open **Terminal (Admin)**, run `pwsh`, and check: `([Security.Principal.WindowsPrincipal][Security.Principal.WindowsIdentity]::GetCurrent()).IsInRole([Security.Principal.WindowsBuiltInRole]::Administrator)` should be `True`. |
| No ID 100 for the boot you just did | Windows writes it only after boot *and* post-boot activity settle, usually 2–10 minutes after sign-in on a VM | Leave the VM idle and check again in a few minutes. Check that the Diagnostic Policy Service (`DPS`) is running. |
| `sc qc` in PowerShell does nothing or creates a file named `qc` | In PowerShell, `sc` is an alias for `Set-Content` | Always type **`sc.exe`**. |
| 7000/7009 appear, but the boot isn't slower | The service never connected to the SCM (for example, a service pointing at `powershell.exe`), so the SCM failed it quickly | See [What we got wrong first](#what-we-got-wrong-first). Confirm with ID 100, not with 7000/7009. |
| The 7009 timeout is 45,000 ms, not the 30,000 ms most articles mention | This build's default when `ServicesPipeTimeout` isn't set | Check with `Get-ItemProperty 'HKLM:\SYSTEM\CurrentControlSet\Control' -Name ServicesPipeTimeout`. No output means the default is in use. |
| Boot is slow but the System log has no 7000/7009/7011 | The service connected and stayed in start pending, which the SCM doesn't report as an error | Use Diagnostics-Performance IDs 100/101/103 and Autoruns. |
| `case-a-break.ps1` or `case-b-install.ps1` fails with `C# compiler not found` | .NET Framework 4.x is missing or the path differs | Check `Test-Path C:\Windows\Microsoft.NET\Framework64\v4.0.30319\csc.exe`. It's present on every supported Windows 10/11 build. |
| `case-a-break.ps1` fails at `sc.exe delete` or "marked for deletion" | The old service is still running or open in `services.msc` | Close Services and msconfig, run `sc.exe stop ContosoInvAgent`, and try again (or reboot). |
| Autoruns doesn't show ContosoInvAgent as pink | Signature verification is off | **Options → Scan Options → Verify code signatures → Rescan**. |
| `autorunsc` lists `Adobe Type Manager` / `atmfd.dll` "File not found" | Leftover registry entry for a font driver Microsoft removed | Harmless. Ignore it. |
| Event 1000 blames **KERNELBASE.dll** | Exception code `0xe0434352` means an unhandled .NET exception; KERNELBASE is only where it was raised | Read the matching **1026** and use Process Monitor. Don't run `sfc` or replace system DLLs. |
| Event 1026 says `FileNotFoundException` but not which file | .NET Framework 4 logs only the exception type and stack | Use Process Monitor filtered on `NAME NOT FOUND` (and `PATH NOT FOUND`). |
| Process Monitor shows hundreds of rows | No filter, or the filter isn't applied to this process | **Filter → Reset Filter**, then add the two rules from B4. **Ctrl+X** clears old events. |
| An "Application Error" 1000 from before this project appears | Leftover from the Project 0 build | Filter on `StartTime` or compare against the `Faulting application name`. |
| Reliability Monitor shows "Windows was not properly shut down" | A hard power-off (for example, `VBoxManage controlvm … poweroff`) | Expected in this lab. Shut down Windows normally before restoring a snapshot when you can. |

## Clean up

Shut down Windows, then restore the `baseline` snapshot on the host:

```bash
VBoxManage controlvm Win11-Lab poweroff 2>/dev/null
VBoxManage snapshot Win11-Lab restore baseline
VBoxManage startvm Win11-Lab
```

Confirm both cases are gone (elevated `pwsh`):

```powershell
"Agent service: " + [bool](Get-Service ContosoInvAgent -ErrorAction SilentlyContinue)
"Contoso app:   " + (Test-Path 'C:\Program Files\Contoso')
"Lab cases:     " + (Test-Path 'C:\LabCases')
```

![Baseline restored](evidence/19-baseline-restored.png)

All three lines should say `False`. `C:\LabSetup` is gone too, because it was created after the snapshot was taken, so save the scripts again for the next project.

## Further reading

- [Event logs: Diagnostics-Performance (boot and shutdown performance monitoring)](https://learn.microsoft.com/windows-hardware/test/wpt/windows-on-off-transition-performance-analysis)
- [Service Control Manager](https://learn.microsoft.com/windows/win32/services/service-control-manager)
- [Service status transitions and wait hints](https://learn.microsoft.com/windows/win32/services/service-status-transitions)
- [Autoruns](https://learn.microsoft.com/sysinternals/downloads/autoruns)
- [Process Monitor](https://learn.microsoft.com/sysinternals/downloads/procmon)
- [How the runtime locates assemblies (.NET Framework probing)](https://learn.microsoft.com/dotnet/framework/deployment/how-the-runtime-locates-assemblies)
- [System Configuration (msconfig) and clean boot](https://learn.microsoft.com/troubleshoot/windows-client/performance/perform-clean-boot-windows)
- [Windows Error Reporting](https://learn.microsoft.com/windows/win32/wer/windows-error-reporting)
