# BTG LibraryCleaner — Feature List

## Multi-Drive Scanning Engine
- **Unlimited Root Directories & Drives**: Quick-add any ready Windows drive (`C:\`, `D:\`, `E:\`, etc.), paste custom local/UNC paths, or browse multiple folders simultaneously.
- **Safe Non-Recursive-Loop Traversal**: Automatically skips reparse points, junctions, and symbolic links to prevent infinite directory recursion.
- **Granular Scan Filters**:
  - Toggle **Ignore Hidden** files & folders.
  - Toggle **Ignore System** files & folders.
  - Optional **Include Empty Folders** in exact folder duplicate detection.
  - Configurable **Minimum File Size (KB)** threshold.
- **Live Telemetry & Cancellation**: Real-time progress bar, current stage/path indicator, file & byte counters, and instant cancellation support.

## Duplicate & Conflict Analysis
- **Two-Stage Content Hashing**:
  - Stage 1: Exact file-size grouping followed by a fast 128 KB partial quick-hash (first 64 KB + last 64 KB + file length).
  - Stage 2: Full streaming **SHA-256** verification only for true candidates.
- **Exact File Duplicates**: Groups identical files across all scanned roots, sorted by wasted disk space, with per-group copy counts and size/savings breakdown.
- **Exact Folder Tree Duplicates**: Computes deterministic SHA-256 directory tree signatures from relative file paths and content hashes, automatically collapsing nested child folders when parent folders are already identical duplicates.
- **Filename Conflicts (Same Name, Different Content)**: Identifies files sharing the same filename across directories whose SHA-256 hashes differ, displaying size, last-modified timestamp, and truncated hash for each version.

## Folder Structure Comparison & Merging
- **Cross-Drive Folder Matching**: Matches directory structures across roots by identical relative path and optionally by matching folder name even when nested at different depths.
- **Side-by-Side Diff Classification**: Labels every relative file across matched folders as `IDENTICAL`, `DIFFERENT`, or `UNIQUE`, showing presence, size, and date per root.
- **Flexible Target Folder Selection**: Pick any matched folder as the merge destination or browse to a brand-new consolidated target directory.
- **Per-File & Bulk Merge Actions**:
  - *Combine Unique → Target (Move)*
  - *Combine Unique → Target (Copy)*
  - *Delete Identical Copies Outside Target*
  - *Overwrite Target Differences with Newest*
  - *Keep As Is / Reset*

## Selection & Dry-Run Proofing Architecture
- **One-Click Duplicate Strategies**: *Keep Oldest*, *Keep Newest*, *Keep Shortest Path*, *Keep First Folder*, *Keep Newest Per Conflict*, and *Clear Marks*.
- **Zero-Mutation Dry-Run Proofing**: Builds an itemized, interactive `CleanupPlan` before touching any file on disk.
- **5-Card Impact Summary**: Displays *Total Actions*, *Files to Delete*, *Folders to Delete*, *Move / Copy*, and *Space to Free*—updating live as individual actions are checked or unchecked.
- **Automated Safety Validations**:
  - **Critical Warning**: Flags any duplicate file or folder group where *all* copies are marked for deletion.
  - **Overwrite Warning**: Alerts when a merge action will overwrite an existing file at the destination.
  - **Parent-Folder Overlap Warning**: Detects file-level actions targeting items inside a folder already scheduled for deletion.
- **Dry-Run Plan Export**: Export the complete approved plan to a readable `.txt` file prior to execution.

## Permanent Execution & Audit Logging
- **Dependency-Ordered Execution**: Runs approved operations in safe order (`EnsureDirectory` → `CopyFile` → `MoveFile` → `DeleteFile` → `DeleteDirectory`).
- **Read-Only Handling**: Automatically clears `ReadOnly` file attributes before deleting or overwriting approved targets.
- **Final Confirmation Guardrails**: Displays an explicit action summary and requires secondary confirmation whenever critical warnings exist.
- **Automatic Audit Logs**: Writes a detailed UTC-timestamped execution report (succeeded/failed counts, bytes freed, and every individual operation) to `%LOCALAPPDATA%\LibraryCleaner\Logs\` with a one-click **Open Audit Log Folder** button.

## Modern WPF UI & Dual Themes
- **4-Step Guided Wizard**: *1. Scan Setup* → *2. Review & Combine* → *3. Proofing Plan* → *4. Execute & Log*.
- **Instant Dark / Light Theme Switching**: Deep obsidian neon Dark Mode and soft low-glare alabaster Light Mode with dynamic resource switching.
- **Glassmorphic Card Styling**: Rounded cards, smooth hover animations, styled toggle cards, modern DataGrids, and high-contrast status badges.

## BTG Licensing & Cryptographic Security
- **Hardware-Locked Activation**: Deterministic SHA-256 Machine HWID derived from Motherboard/SMBIOS UUID, Windows `MachineGuid`, and CPU identity with one-click **Copy HWID**.
- **Pure-Managed Ed25519 Verification**: Zero-dependency RFC 8032 Ed25519 signature verification against an out-of-order, XOR-blinded embedded public key.
- **Offline Lease Support**: Persists cryptographically signed leases at `%APPDATA%\BeardedTechnicalGroup\btg-librarycleaner\license.dat` for offline operation.
- **6-Hour Background Lease Refresh**: Automatically renews leases silently while online and immediately revokes/locks the app on HTTP 403 revocation.
- **Runtime Execution Gate**: Cryptographically verifies active license status before executing any cleanup plan.
- **Self-Service PC Deactivation**: Free a license slot directly from the **License & Updates** dialog to transfer activation to another machine.

## Automatic Updates & Single-File Distribution
- **Background Update Checks**: Polls `https://beardedtechnicalgroup.ca/downloads/LibraryCleaner/latest.yml` 8 seconds after startup and every 4 hours, plus manual **Check for Updates**.
- **SHA-512 Integrity Verification**: Verifies downloaded installers in `%LOCALAPPDATA%\BTG_LibraryCleaner\updates` against manifest SHA-512 hashes before staging.
- **One-Click Install & Restart**: Inline update banner and dialog button trigger a hidden detached PowerShell helper that waits for exit, runs Inno Setup silently (`/VERYSILENT`), and relaunches the updated app.
- **Silent Install on Exit**: Any verified staged update automatically installs cleanly when the user closes the application.
- **Self-Contained Single-File Installer**: Packaged via Inno Setup 6 (`BTG-LibraryCleaner-Setup.exe`) with LZMA2/ultra64 compression, zero runtime prerequisites, and IIS `latest.yml` + `web.config` deployment automation.
