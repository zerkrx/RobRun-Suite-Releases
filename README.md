<!-- managed-by:robrun-release-bot -->
<p align="center">
  <img src="./assets/robrun-banner.svg" alt="RobRun Suite — Desktop Companion &amp; Floating Overlay Showcase" width="100%" />
</p>

<h1 align="center">
  <img src="./assets/robrun-icon.svg" alt="RobRun Suite Icon" width="28" height="28" align="absmiddle" />
  RobRun Suite Releases
</h1>

<p align="center">
  <strong>Standalone Windows Desktop Companion, Smart Auto-Timer HUD, Planners &amp; Map Suite for Rob Run</strong><br/>
  Zero hooks &bull; Zero memory reads &bull; SHA-256 verified &bull; Built-in version switcher &amp; rollback
</p>

---

## What RobRun Suite Does

**RobRun Suite** is a lightweight, native Windows `.NET` desktop companion and floating HUD built specifically around **Rob Run** raid wipes, cooldown stations, economy upgrades, collections, and progression tracking.

| Module | What It Gives You |
| :--- | :--- |
| **Floating Always-On-Top HUD** | Borderless non-activating overlay (`WS_EX_NOACTIVATE`) that floats cleanly over Rob Run in Borderless/Windowed mode without ever stealing mouse focus or interrupting movement. |
| **Smart Event Auto-Timers** | Timers do **not** blindly restart at `00:00`. When a timer reaches Ready (`00:00`), it stays highlighted until it detects your real harvest/collection event via read-only log/chat lines, an optional screen pixel region check, a hotkey, or a single click (`ACT` / `Restart`). |
| **1-to-1 Multi-Table Grow Room Builder** | Build up to **6 Grow Tables** (`3x2` slots each) with instant **Click-to-Swap** plant tiers (`Empty -> Uncommon -> Epic -> Legendary`), Paint Brush mode, right-click clear, per-table **Fan (-25%) / Water Pump (-25%) / UV Lamp (+20%)** toggles, hourly profit &amp; blueprint break-even math. |
| **Chem Lab, Contraband, Cargo, Freezer &amp; Plot Defense** | Live duration presets (`26:05` down to `20:00`), Meth/Chem Reactor yield &amp; hourly profit planner, **December 2026 Plot Defense Barbed Wire** (`Standard` &amp; `Electrified`), and live **7-Day Wipe Countdown** banner. |
| **Collections Scanner &amp; 3-Way Party Sync** | Scan `Alt+F` / Steam `F12` screenshots directly into your checklist, track set bonuses, export/import wipe codes, and merge progress across up to **3 party members**. |
| **43-Location Looty Bay Map &amp; Raid Decoder** | Interactive harbor map with tier filters (`S / A / B / C`), lock codes, key requirements, and breach tool/budget raid decoder. |
| **173-Node Shipments Tree &amp; Sentence Calc** | Searchable progression unlock graph plus jail sentence &amp; bail calculator. |
| **Global Hotkeys &amp; Offline Voice Commands** | Toggle timers, start/stop/reset, or control the overlay hands-free with `"Hey Rob"` / `"OK Rob"` via Windows `System.Speech` (100% offline). |

---

## Quick Start (Windows 10 / 11)

1. Open **[Releases](../../releases/latest)** and download **`RobRunSuite.exe`**.
2. *(Recommended)* Verify the download checksum in PowerShell against the matching **`RobRunSuite.exe.sha256`** asset:
   ```powershell
   Get-FileHash .\RobRunSuite.exe -Algorithm SHA256
   ```
3. Run **`RobRunSuite.exe`** (no installer or extra runtime downloads required on Windows 10/11).
4. Set **Rob Run** to **Borderless Windowed** or **Windowed** (`Alt+Enter`) so Windows renders the floating HUD smoothly above the game.

---

## Built-In Auto-Updater, Version Switcher &amp; Safe Rollback (`v4.5.0+`)

Every version of RobRun Suite includes a full **GitHub Releases Manager** under **Settings &rarr; Updates &amp; Notes**:

- **Switch Version / Downgrade:** Browse published versions directly inside the app, pick any older or newer release tag, verify its SHA-256 hash automatically, and install it with one click.
- **Pin Current Version (Prevent Force Re-Update):** Whenever you intentionally downgrade or stay on a preferred release, enable **Pin Current Version** (or click **Skip Update** on a prompt). Auto-check on launch will leave your pinned build untouched until you choose to switch.
- **Local Version Cache:** Downloaded releases are cached under `%AppData%\RobRunSuite\versions\`, making switching back to a known-good build instant.

---

## Easy Anti-Cheat (EAC) &amp; Rob Run ToS Safety Architecture

RobRun Suite is designed strictly as a standalone, read-only user-space utility:

- **Zero** process memory reading or writing
- **Zero** DLL injection, DirectX/OpenGL overlays, or overlay hooks
- **Zero** low-level keyboard/mouse hooks (`SetWindowsHookEx`) or `GetAsyncKeyState` polling (uses standard OS `RegisterHotKey`)
- **Zero** automated game input, macros, or packet inspection
- **Zero** modification of game files

Auto-lifecycle detection checks only the public Windows process list (the same list shown in Task Manager), and Smart Event log watching reads only plain-text log lines you explicitly select.

---

## Windows Defender &amp; SmartScreen Notes

- **Clean Native Binary (`v4.5.0+`):** Earlier experimental builds wrote helper `.cmd` batch scripts for self-restarts and startup entries, which could trigger Microsoft Defender's `Trojan:Script/Wacatac.H!ml` machine-learning heuristic. As of **`v4.5.0`**, all `.cmd` / `.bat` scripts and hidden `cmd.exe` calls have been **completely removed** in favor of pure native C# file replacement, an embedded application manifest (`asInvoker`), and a standard Windows `.lnk` Startup shortcut.
- **SmartScreen Prompt on New Releases:** Because releases are compiled automatically by GitHub Actions without a commercial Authenticode code-signing certificate, Windows SmartScreen may still show *"Windows protected your PC — Unknown Publisher"* when a brand-new tag is first published. Always compare the **SHA-256** hash with the release's `.sha256` file, and click **More info &rarr; Run anyway** only after verifying the checksum matches.

---

*Built with GitHub Actions (`windows-latest` / `.NET 4.x`) with full SHA-256 release verification.*
