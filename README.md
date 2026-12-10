# LS-MasterFormat

LS-MasterFormat is an experimental removable-drive formatting and encryption GUI prototype. The repository contains an early Python/CustomTkinter implementation and a separate, unfinished PowerShell/Windows Forms experiment.

**Current status: Windows-oriented prototype. It is not a validated cross-platform formatting utility and should not be used on drives containing data you need to preserve.**

The original project concept is to simplify removable-drive preparation by combining drive discovery, filesystem formatting, and encryption selection in one interface. The checked-in implementation does not yet fulfill that complete workflow.

## Repository status

| Component | Status |
|---|---|
| Python GUI | Present; primary runnable prototype |
| Removable-drive discovery | Uses `psutil.disk_partitions(all=False)` and filters for a `removable` mount option |
| Drive selection | Single detected drive or an "All Drives" option |
| Windows formatting | Calls the Windows `format` command |
| BitLocker helper | Calls `manage-bde` on Windows |
| LUKS helper | Calls `cryptsetup` on Linux, but is not reachable through the current GUI workflow |
| FileVault helper | Calls `fdesetup enable`; this targets system FileVault, not the selected external drive |
| PowerShell GUI | Incomplete experiment; not a working alternative implementation |
| Cross-platform workflow | Not implemented |

## Python application

The primary entry point is:

```text
LS-MasterFormat.py
```

The GUI is built with CustomTkinter. It provides:

- A dropdown populated from the removable partitions reported by `psutil`.
- A **Rescan Drives** button.
- Operating-system, filesystem, and encryption selection controls.
- A **Format + Encrypt** action.
- A text output area and basic status label.
- An **All Drives** selection that processes every drive returned by the discovery function.

### Current formatting behavior

The current processing workflow only invokes the Windows formatting command. It does not dispatch formatting to Linux or macOS tools.

The filesystem selector offers NTFS, exFAT, FAT32, and ext4, but the selected value is passed to the Windows `format` command. The presence of ext4 in the GUI does not mean Windows ext4 formatting is implemented.

The workflow formats first and attempts encryption afterward. A formatting failure skips the encryption stage for that drive.

### Encryption helpers

The source includes three platform-specific helper paths:

- **BitLocker:** invokes `manage-bde` with a request to enable BitLocker and generate a recovery password.
- **LUKS:** invokes `cryptsetup luksFormat`, opens a mapper named `encrypted_drive`, and formats the mapped device as ext4.
- **FileVault:** invokes `sudo fdesetup enable`.

These helpers should not be interpreted as a completed cross-platform implementation. The GUI's processing function explicitly handles formatting only when the selected OS is Windows; for Linux or macOS it reports an unsupported OS and continues to the next drive. Consequently, the LUKS and FileVault branches are not reached through the normal GUI workflow.

The FileVault helper is especially important to distinguish: `fdesetup enable` enables FileVault for the Mac startup disk. It is not an external-volume encryption command for the selected USB drive.

## PowerShell experiment

The repository also contains:

```text
LS-MasterFormat-ps.ps1
```

This file is an early Windows Forms sketch that collects operating system, filesystem, encryption, device ID, and label inputs. It is not a functional PowerShell implementation.

The script embeds C# source through `Add-Type`, but the embedded class contains PowerShell constructs (such as `$Password`, `Read-Host`, `-or`, and PowerShell-style function calls) inside C# methods. It also references `Format-USBDrive` and `Encrypt-Drive`, which are not defined in the repository. Do not rely on this file to format or encrypt a device.

## Requirements

For the Python GUI:

- Windows environment
- Python
- `customtkinter`
- `psutil`
- Tkinter support in the Python installation

Install the Python dependencies:

```powershell
python -m pip install customtkinter psutil
```

Run the GUI from the repository directory:

```powershell
python LS-MasterFormat.py
```

The current Python entry point does not implement a privilege-elevation workflow. Operations requiring administrator permissions may fail if the process is not elevated.

## Data-loss and security warnings

**Formatting is destructive.** The application invokes a filesystem format operation before attempting encryption. Formatting the wrong device can cause data loss.

Before using or developing this prototype further:

1. Back up the target device and verify the backup.
2. Identify the target by a stable device identity and confirm its capacity and model—not only a drive letter or dropdown entry.
3. Do not use **All Drives** on a system with valuable removable or externally attached storage.
4. Test only with disposable devices or virtual disks.
5. Verify the resulting filesystem and encryption state independently before storing data on the device.
6. For BitLocker, ensure the recovery material is securely captured and independently recoverable before relying on the encrypted volume.

The current implementation has important safety gaps:

- No strong second-stage confirmation showing the exact device identity, capacity, and operation plan.
- No explicit verification that the selected filesystem is supported by the running platform.
- No robust transaction or rollback behavior if formatting succeeds but encryption fails.
- The BitLocker helper prints command output but does not provide a dedicated recovery-key storage and verification workflow.
- The LUKS helper uses a fixed mapper name and does not implement a complete lifecycle for closing, mounting, or safely recovering the encrypted volume.
- The GUI performs the processing synchronously, so long-running external commands can make the interface unresponsive.
- The drive discovery logic depends on the `removable` option reported by `psutil`; devices not reported with that option may not appear.
- The implementation does not establish that every detected device is safe to format.

This is not a forensic disk-wiping utility, a secure erase implementation, or a production-grade encryption manager.

## Recommended development priorities

A safer next iteration should separate the workflow into explicit stages:

1. **Device inventory:** enumerate physical devices and partitions, with stable identifiers, capacity, model, bus type, mount state, and system-disk protection.
2. **Platform-specific backends:** implement and test Windows, Linux, and macOS formatting independently rather than presenting unsupported options in one shared workflow.
3. **Encryption lifecycle:** implement volume-specific encryption, recovery-key handling, unlock/mount operations, and post-operation verification.
4. **Preflight validation:** validate OS, filesystem, encryption compatibility, permissions, target identity, and mounted/locked state before making changes.
5. **Destructive-operation confirmation:** require an explicit confirmation that names the exact target and summarizes the irreversible steps.
6. **Responsive execution and logging:** run external operations outside the GUI thread, stream process output safely, support cancellation where safe, and preserve structured logs.
7. **Test coverage:** use disposable virtual disks and automated tests for detection, command construction, failure handling, and post-operation verification.

## Repository layout

```text
LS-MasterFormat/
├── LS-MasterFormat.py       # Python / CustomTkinter prototype
├── LS-MasterFormat-ps.ps1   # Incomplete PowerShell / Windows Forms experiment
├── README.md
└── LICENSE
```

## License

Released under the MIT License. See [LICENSE](LICENSE) for the full license text.
