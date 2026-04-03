# Block-Sleep

A PowerShell script that prevents Windows from going to sleep while a specified application is running, by sending a keypress (F15 by default) once per minute.

## Background

When using a Windows PC as a console for other systems (via a capture card + OBS Studio), the Windows system would go to sleep because keyboard input was happening on the remote machine, not locally. This script monitors for a target process and keeps the system awake for as long as it's running (up to a configurable time limit).

## Usage

```powershell
.\Block-Sleep.ps1 obs64.exe
```

If no application name is provided, the script will prompt for one.

## Parameters

| Parameter | Description | Default |
|---|---|---|
| `AppName` | Name of the process to monitor (`.exe` optional) | Prompted if not provided |
| `TotalMinutes` | Maximum time to block sleep, in minutes | `540` (9 hours) |
| `Keystroke` | Keystroke to send to keep system awake | `{F15}` |

## How It Works

1. Waits for the specified process to appear in the process list
2. Once detected, sends the configured keystroke every 60 seconds
3. Stops when the process exits, the time limit is reached, or the time window expires
4. Progress and countdown are displayed in the PowerShell window

## Requirements

- Windows PowerShell 5.1+
- Tested on: Windows 10.0.19042, PowerShell 5.1.19041.610

## Legal

You the executor, runner, user accept all liability. This code comes with ABSOLUTELY NO WARRANTY. Redistributable under GPL v3.
