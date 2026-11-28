# Root cause analysis: Windows Startup and Application Troubleshooting

Two incidents, reproduced in the lab and written the way you'd explain them to a customer. Times are US Central, Nov 28, 2026. Both were reproduced on a Windows 11 Enterprise Evaluation (build 26300) VM restored from the `baseline` snapshot. The tutorial with every command and screenshot is in [README.md](README.md).

---

## Case A: Slow startup after the inventory agent rollout

### Summary

After the Contoso Inventory Agent was installed, the PC showed the desktop on time but stayed busy for over a minute afterwards. Windows' own boot measurements showed total boot time rising from **31.1 s to 96.0 s**, and Windows named the agent's program, `ContosoInvAgent.exe`, as responsible for **80.6 s** of the delay. The agent runs as a Windows service and spends two minutes in its startup routine, keeping a processor core busy while it retries a license server. Disabling the service brought boot time back to **28.7 s**. The agent is disabled, not removed, so the vendor can investigate.

### Impact

- **Who:** every user of a machine with the agent installed, at every startup.
- **What:** desktop visible at about 7 s, but the machine was sluggish for about 90 s after sign-in (post-boot time 89.2 s against 22.2 s normally).
- **Data loss:** none.

### Timeline

| Time | Event |
|---|---|
| 10:35 | Healthy baseline boot recorded: ID 100, boot 31,065 ms (main path 8,865 ms, post-boot 22,200 ms). No 7000/7009/7011 events. |
| 10:41 | First reproduction attempt: a service pointing at `powershell.exe` with a sleeping script. |
| 10:42 | Reboot. SCM logs 7009 (timeout 45,000 ms) and 7000 at 10:42:30, 7 s after the OS started. Boot 29.3 s, which is **not slower**. Hypothesis rejected: the "service" never connected to the SCM and was failed quickly. See [What we got wrong first](README.md#what-we-got-wrong-first). |
| 10:55 | Second reproduction: compiled agent `ContosoInvAgent.exe` installed as an Automatic service. Reboot. |
| 10:56:00 | Agent process starts (its log) and enters its start routine. |
| 10:57:41 | Diagnostics-Performance ID 100: boot **95,997 ms**, post-boot **89,174 ms**. ID 101: `ContosoInvAgent.exe`, degradation **80,581 ms**. |
| 10:58:02 | Agent finishes its 120 s loop and reports RUNNING. No 7000/7009/7011/7022 logged. |
| 11:13–11:20 | Agent identified in msconfig (Manufacturer **Unknown**) and Autoruns (**Not Verified**, version 0.0.0.0, file created 10:55:22). |
| 11:21 | Fix: service stopped and set to Disabled. Reboot. |
| 11:24:42 | ID 100: boot **28,683 ms**, post-boot **22,200 ms**. No ID 101. Service `STOPPED`, exit code 1077 (never started). |

### Root cause

The agent's service code does slow work, retrying a license server for 120 seconds in a tight loop, **inside its start routine**, before telling Windows it's running. During that time it keeps a CPU core busy, so Windows can't reach the idle state it uses to mark the end of startup. Post-boot time grows by about the length of the loop.

**Evidence:**

- Diagnostics-Performance **ID 100**: post-boot time up from 22.2 s to 89.2 s, while main path is unchanged (8.9 s to 6.8 s). The desktop wasn't late; the time after it was.
- **ID 101** names `C:\LabCases\CaseA\ContosoInvAgent.exe` with 80,581 ms of degradation.
- The agent's own log shows its start routine running from 10:56:00 to 10:58:02.
- **Autoruns** and **msconfig** show it's the only non-Microsoft, unsigned Automatic service. Its file timestamp matches the rollout.
- Disabling it alone restores the baseline numbers.

**What it was not:** the System log had **no** 7000, 7009, 7011, or 7022 events for the slow boot. The service connected to the Service Control Manager correctly and stayed in "start pending", which Windows doesn't treat as an error. The first reproduction attempt showed the opposite case: 7000/7009 errors with **no** slowdown. Service start errors and slow boots are different symptoms, and each needs its own evidence.

### Resolution

```powershell
Stop-Service ContosoInvAgent -Force
Set-Service ContosoInvAgent -StartupType Disabled
```

(This is what [`scripts/case-a-fix.ps1`](scripts/case-a-fix.ps1) runs.) Verified after reboot: ID 100 at 28.7 s, no ID 101, service never started.

### Prevention

- **For the vendor:** report RUNNING to the SCM quickly and do slow work (network calls, retries) on a background thread afterwards, with a back-off instead of a tight loop. If start really must take longer, report progress with checkpoints and wait hints.
- **For IT:** pilot new agents on a test ring and compare Diagnostics-Performance ID 100 before and after. A jump in post-boot time is the signal. Collecting ID 100/101/103 centrally (Project 4's diagnostics script, or event forwarding) catches this across a fleet.
- **Short-term option** if the agent must stay: set it to **Automatic (Delayed Start)** so it starts after the boot settles.

---

## Case B: Inventory Viewer does nothing when launched

### Summary

Contoso Inventory Viewer stopped opening: users double-clicked it and nothing appeared. The app was crashing on launch because a file it needs, `ContosoCore.dll`, was missing from its install folder, in this case moved into a quarantine folder. Windows' crash events showed a .NET "file not found" error without naming the file. Process Monitor showed the app looking for `C:\Program Files\Contoso\InventoryViewer\ContosoCore.dll` and not finding it. Repairing the app restored the file, and it launched normally with no further crashes.

### Impact

- **Who:** every user of Contoso Inventory Viewer on the affected machine.
- **What:** the app closed immediately on every launch with no visible error. Three crashes were recorded (11:58:34, 11:58:39, 1:56:52 PM).
- **Data loss:** none. The data folder and registry configuration were unaffected.

### Timeline

| Time | Event |
|---|---|
| 11:55:55 | App installed and confirmed working: "Loaded 3 inventory items from C:\ProgramData\Contoso\Inventory". |
| 11:58 | `ContosoCore.dll` moved to `C:\LabCases\CaseB\quarantine`. Two launches, no window. |
| 11:58:34, 11:58:39 | Application log: **1026** (.NET Runtime, `System.IO.FileNotFoundException` in `Program.Run`) and **1000** (Application Error, `KERNELBASE.dll`, exception `0xe0434352`) for each launch. |
| 13:56:52 | Process Monitor capture: `CreateFile C:\Program Files\Contoso\InventoryViewer\ContosoCore.dll` → **NAME NOT FOUND**, then `ContosoCore.exe` → NAME NOT FOUND. Third crash. |
| 14:04 | Reliability Monitor: three "InventoryViewer.exe — Stopped working" entries. Details: `CLR20r3`, signature 09 `System.IO.FileNotFoundException`. No install or change recorded for the app. |
| 14:06:28 | Fix: app repaired, `ContosoCore.dll` restored. |
| 14:06–14:09 | App shows "Loaded 3 inventory items". **0** Application Error/.NET Runtime events since the repair. |

### Root cause

`InventoryViewer.exe` is built against a shared component, `ContosoCore.dll`, which the .NET runtime loads from the app's own folder the first time the app calls into it. With the DLL gone, the runtime threw `FileNotFoundException`. The app had no error handling around it, so the process terminated before it could show any window.

**Evidence:**

- **1026** identifies a .NET app terminated by an unhandled `System.IO.FileNotFoundException` in `Program.Run`, the first method that uses `ContosoCore`.
- **1000** shows exception code `0xe0434352` (unhandled .NET exception) raised in `KERNELBASE.dll`. KERNELBASE is where every such exception is raised, so it is **not** the cause.
- **Process Monitor** shows the only app-specific file the process failed to find was `ContosoCore.dll` in its install folder, immediately before it exited.
- The file was present in `C:\LabCases\CaseB\quarantine`.
- Restoring the file alone fixed it.

**Why it was hard to see:** the app shows no error, the event log doesn't name the file, and Reliability Monitor records no change, because only Windows Installer and Store installs are recorded and a quarantine or manual delete leaves no trace.

### Resolution

Repair or reinstall the app (here, [`scripts/case-b-install.ps1`](scripts/case-b-install.ps1)), which restores `ContosoCore.dll`. Verified: the app shows its normal window and no 1000/1026 events were logged after 14:06:28.

### Prevention

- **Packaging:** deploy the app as MSI or MSIX. Windows Installer can then self-repair missing files, and installs and changes appear in Reliability Monitor.
- **Antivirus:** if a security product quarantined the file, confirm it's the genuine vendor-signed file before restoring it, then work with the security team on a scoped exclusion. Don't exclude whole folders by default.
- **The app itself:** catch startup exceptions and show a clear message such as "ContosoCore.dll is missing. Please repair the application," and log the full exception, including the file name, to the event log.

---

## What this lab teaches

1. **Measure before you blame.** Case A's first attempt produced convincing 7000/7009 errors with no slowdown at all. The boot performance numbers caught it.
2. **Absence of errors isn't absence of a problem.** The real slow boot logged nothing in the System log. Case B's crash showed no error to the user.
3. **Each tool answers one question.** Event logs say *what kind* of failure. Diagnostics-Performance says *how slow* and *who*. Autoruns and msconfig say *what runs at startup*. Process Monitor says *exactly which file or key*. Reliability Monitor says *when, and what changed*.
