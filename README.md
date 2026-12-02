<p align="center">
  <img src="assets/btg_librarycleaner_logo.png" alt="BTG LibraryCleaner Logo" width="220" />
</p>

# BTG LibraryCleaner

![Version](https://img.shields.io/badge/version-1.0.0-00E5FF?style=for-the-badge)
![.NET](https://img.shields.io/badge/.NET-11.0%20WPF-7C3AED?style=for-the-badge)
![Platform](https://img.shields.io/badge/platform-Windows%20x64-10B981?style=for-the-badge)
![Publisher](https://img.shields.io/badge/publisher-Bearded%20Technical%20Group-1E293B?style=for-the-badge)

**BTG LibraryCleaner** is a high-speed, multi-drive duplicate file finder, folder structure comparator, and safe library merger for Windows built with **.NET 11 WPF (MVVM)**. Designed for photographers, video editors, media archivists, and power users managing large collections across local drives, external backups, and NAS shares, it pairs two-stage SHA-256 content verification with a strict **4-step dry-run proofing workflow** so nothing is ever modified on disk until you inspect and approve every single action.

---

## Screenshot Gallery

### 1. Multi-Drive Scan Setup (Dark Theme)
![Scan Setup - Dark Theme](screenshots/01-main-dark-theme.png)

### 2. Review & Combine — Exact Duplicates, Folder Diffs & Conflicts
![Duplicate Results](screenshots/02-duplicate-results.png)

### 3. Dry-Run Proofing & Action Plan with Safety Telemetry
![Action Plan & Proofing](screenshots/03-action-plan.png)

### 4. Low-Glare Light Theme
![Light Theme](screenshots/04-light-theme.png)

### 5. BTG Cryptographic License Activation
![License Activation](screenshots/05-license-activation.png)

---

## Key Capabilities

- **Two-Stage High-Speed Hashing**: Pre-filters candidates by file size and a 128 KB partial quick-hash (first 64 KB + last 64 KB) before computing full **SHA-256** content hashes—minimizing disk I/O across multi-terabyte libraries.
- **Exact File & Folder Tree Duplicates**: Detects both individual duplicate files and 100% identical directory trees across drives, automatically collapsing redundant child folders when parent trees match.
- **Matching Folder Structure Compare & Combine**: Matches folders across roots by relative path or folder name, diffs every file (`IDENTICAL`, `DIFFERENT`, `UNIQUE`), and lets you consolidate unique files into a chosen target folder via **Move**, **Copy**, **Overwrite with Newest**, or **Delete Non-Target Copies**.
- **Filename Conflict Detection**: Flags files that share the same filename across folders while containing different content, displaying size, timestamps, and truncated SHA-256 hashes side by side.
- **One-Click Selection Strategies**: Apply *Keep Oldest*, *Keep Newest*, *Keep Shortest Path*, or *Keep First Folder* across all duplicate groups in a single click.
- **Futuristic Dark & Low-Glare Light Themes**: Switch instantly between deep obsidian neon Dark Mode and soft alabaster Light Mode at any point in the workflow.

---

## Safety & Dry-Run Planning Architecture

BTG LibraryCleaner separates **Analysis**, **Planning**, and **Execution** into strictly isolated stages:

1. **Scan Setup**: Non-destructive, read-only directory traversal that automatically skips reparse points/symlinks and optionally filters hidden/system items and minimum file sizes.
2. **Review & Combine**: Mark files/folders for deletion or assign per-file merge actions—zero filesystem mutations occur during review.
3. **Proofing Plan (Dry-Run)**: `ActionPlanner` compiles every selection into an itemized, toggleable `CleanupPlan` with real-time telemetry (*Total Actions*, *Files to Delete*, *Folders to Delete*, *Move / Copy*, *Space to Free*) and automated safety checks:
   - **Critical Warnings** if *all* copies of a duplicate file or duplicate folder are marked for deletion.
   - **Overwrite Warnings** when a folder merge would overwrite an existing file at the destination.
   - **Parent-Folder Overlap Detection** when a file action falls inside a directory also scheduled for deletion.
   - **Plan Export**: Export the entire dry-run plan to a timestamped `.txt` report before executing.
4. **Execute & Audit Log**: After explicit confirmation, `PlanExecutor` executes operations in a safe dependency order (`EnsureDirectory` → `CopyFile` → `MoveFile` → `DeleteFile` → `DeleteDirectory`), clears read-only attributes where needed, and writes a complete audit log to `%LOCALAPPDATA%\LibraryCleaner\Logs\`.

---

## Installation

Download and run the self-contained Windows x64 single-file installer:

```text
BTG-LibraryCleaner-Setup.exe
```

- **No .NET runtime required**: Bundled as a self-contained single-file Windows x64 executable.
- **Per-user or system-wide install**: Defaults to per-user installation (`PrivilegesRequired=lowest`) with optional elevation.
- **Clean upgrades**: Automatically closes running instances before updating.

---

## BTG Licensing & Auto-Updates

### Licensing (`btg-librarycleaner`)
- **Hardware-Bound Activation**: Computes a deterministic SHA-256 Hardware ID (HWID) from Motherboard/SMBIOS UUID, Windows `MachineGuid`, and CPU identity.
- **Ed25519 Offline Leases**: Online activation via `https://license.beardedtechnicalgroup.ca/api/activate` issues a cryptographically signed lease stored at `%APPDATA%\BeardedTechnicalGroup\btg-librarycleaner\license.dat` and verified locally using a zero-dependency pure-managed RFC 8032 **Ed25519** verifier against an embedded public key.
- **Background Lease Refresh & Revocation**: Silently refreshes the lease every 6 hours while online; if revoked (`HTTP 403`), the local lease is deleted and the app locks back to the Activation Window.
- **Self-Service Deactivation**: Open **License & Updates** in the top bar and click **Deactivate This PC** to free your license slot for another workstation.

### Automatic Updates
- **BTG Release Feed**: Checks `https://beardedtechnicalgroup.ca/downloads/LibraryCleaner/latest.yml` 8 seconds after startup and every 4 hours thereafter (or manually via **License & Updates → Check for Updates**).
- **Cryptographic Verification**: Streams newer installers to `%LOCALAPPDATA%\BTG_LibraryCleaner\updates` and verifies **SHA-512** integrity before staging.
- **Seamless Silent Apply**: Click **Install & Restart** from the in-app banner/dialog, or let staged updates apply silently when you close the app.

---

## Tech Stack

- **Runtime & UI**: .NET 11 (`net11.0-windows`), WPF, MVVM (`ObservableObject`, `MainViewModel`, typed UI wrappers)
- **Core Engine**: Pure .NET 11 BCL (`LibraryCleaner.Core` on `net11.0`, zero third-party NuGet dependencies)
- **Cryptography**: SHA-256 file & HWID hashing, SHA-512 update verification, pure-managed RFC 8032 Ed25519 signature verification
- **Testing**: xUnit (`LibraryCleaner.Tests`)
- **Packaging**: Single-file self-contained `win-x64` publish + Inno Setup 6 (`LZMA2/ultra64`)

---

## Building from Source

### Prerequisites
- [.NET 11 SDK](https://dotnet.microsoft.com/) (Windows x64)
- [Inno Setup 6](https://jrsoftware.org/isinfo.php) (for compiling the Windows installer)

### Run Tests
```powershell
dotnet test LibraryCleaner.sln --no-restore
```

### Build Release Installer & Update Manifest
```powershell
.\build-installer.ps1
```
This runs the full test suite, publishes the self-contained single-file executable to `publish\win-x64\`, compiles `dist\BTG-LibraryCleaner-Setup.exe`, generates `dist\latest.yml` with SHA-512 integrity metadata, and copies `dist\web.config`.

### Deploy Update Feed (Internal IIS)
```powershell
.\installer\deploy-update.ps1
```

---

## Publisher

**Bearded Technical Group**  
[https://beardedtechnicalgroup.ca](https://beardedtechnicalgroup.ca)
