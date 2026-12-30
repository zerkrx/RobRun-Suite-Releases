<!-- managed-by:robrun-release-bot -->
<p align="center">
  <img src="./assets/robrun-banner.svg" alt="RobRun Suite — Desktop Companion &amp; Floating Overlay Showcase" width="100%" />
</p>

<h1 align="center">
  <img src="./assets/robrun-icon.svg" alt="RobRun Suite Icon" width="28" height="28" align="absmiddle" />
  RobRun Suite Releases
</h1>

<p align="center">
  <strong>Standalone Windows Desktop Companion, Always-On-Top Overlay HUD, Grow Room Builder, Planners &amp; Map Suite for Rob Run</strong><br/>
  Zero hooks &bull; Zero memory reads &bull; Clean native .NET binary &bull; SHA-256 verified &bull; Built-in version switcher &amp; rollback
</p>

---

## Live Application Showcase (`v4.6.0`)

### 1. Desktop Hub, Unified 7-Day Wipe Timer &amp; Workstation Cards
Clean top header with **GitHub**, **Hide Overlay**, **Minimize (`—` hides Hub to System Tray)**, **Exit (`×` closes with confirmation)**, plus an integrated **7-Day Wipe Countdown** strip where **New Wipe** and **Wipe Time** work together seamlessly.

<p align="center">
  <img src="./assets/showcase-hub.svg" alt="RobRun Suite Desktop Hub &amp; Workstation Cards" width="100%" />
</p>

---

### 2. Floating Always-On-Top Overlay HUD, Quick Menu &amp; Offline Voice Control
Borderless non-activating overlay (`WS_EX_NOACTIVATE`) that floats smoothly over **Rob Run** without stealing mouse focus, paired with Compact/Full row modes, one-click timer actions, Loot highlight banners, and offline `"Hey Rob"` voice commands.

<p align="center">
  <img src="./assets/showcase-overlay.svg" alt="RobRun Suite Floating Overlay HUD &amp; Offline Voice" width="100%" />
</p>

---

### 3. Click-to-Swap `3x2` Grow Room Builder &amp; Overhauled 6-Tab Settings
Click any slot directly in the multi-table **Grow Room Builder** to swap plant tiers (`Empty -> Uncommon -> Epic -> Legendary`), toggle per-table **Fan / Pump / UV Lamp** upgrades, and manage **General / Overlay / Hotkeys / Voice / Updater / Patch Notes** with zero confusion.

<p align="center">
  <img src="./assets/showcase-growroom.svg" alt="RobRun Suite 3x2 Grow Room Builder &amp; 6-Tab Settings" width="100%" />
</p>

---

## Complete Feature Rundown

| Module | What It Gives You |
| :--- | :--- |
| **Desktop Hub &amp; Tray Companion** | Dedicated dark workspace with version badge, 1-click **GitHub** button, Hub hide-to-tray (`—`), clean full-exit confirmation (`×`), and automatic tray restore. |
| **Unified 7-Day Wipe Strip** | Live **7-Day Wipe Countdown** bar (`New Wipe` resets active timers, planners, collections, sentence &amp; shipments **and** restarts the 7-day wipe clock; `Wipe Time` lets you tune the next wipe schedule anytime). |
| **Smart Event Auto-Timers** | Timers **never** blindly restart at `00:00`. Ready timers hold highlighted until they detect your real harvest/collection event via read-only log lines, optional screen pixel region check, hotkey, or single click (`ACT` / `Restart`). |
| **Floating Always-On-Top HUD** | Borderless non-activating overlay with Full &amp; Compact modes, custom row ordering, monitor corner snapping, mic status indicator, and right-click quick menu (including **Open GitHub Releases**). |
| **1-to-1 Multi-Table Grow Room Builder** | Build up to **6 Grow Tables** (`3x2` slots each) with instant **Click-to-Swap** plant tiers, brush painting, right-click clearing, per-table **Fan (-25%) / Water Pump (-25%) / UV Lamp (+20%)**, hourly profit &amp; blueprint break-even math. |
| **Chem Lab, Contraband, Cargo, Freezer &amp; Plot Defense** | Live station duration presets (`26:05` down to `20:00`), Meth/Chem Reactor hourly yield calculator, and **December 2026 Plot Defense Barbed Wire** (`Standard` &amp; `Electrified`). |
| **Collections Scanner &amp; 3-Way Party Sync** | Scan `Alt+F` / Steam `F12` screenshots directly into your checklist, track set bonuses, export/import wipe codes, and merge collections across up to **3 party members**. |
| **43-Location Looty Bay Map &amp; Raid Decoder** | Interactive harbor map with tier filters (`S / A / B / C`), lock codes, key requirements, and breach tool/budget raid decoder. |
| **173-Node Shipments Tree &amp; Sentence Calc** | Searchable progression unlock graph with natively embedded artwork resources plus jail sentence &amp; bail calculator. |
| **Global Hotkeys &amp; Offline Voice (`System.Speech`)** | Dedicated **Hotkeys** and **Voice** tabs supporting always-listening wake words (`"Hey Rob"` / `"OK Rob"`), Push-to-Talk (`Alt+V`), spoken cycle alerts, and zero cloud calls. |

---

## Quick Start (Windows 10 / 11)

1. Open **[Releases](../../releases/latest)** and download **`RobRunSuite-vX.Y.Z-win.zip`** *(recommended)* or **`RobRunSuite.exe`**.
2. Extract to a normal user folder such as `Desktop\RobRunSuite\` or `Documents\RobRunSuite\` *(so in-app self-updates have write access without UAC elevation)*.
3. *(Optional)* Verify the SHA-256 checksum in PowerShell against **`RobRunSuite.exe.sha256`**:
   ```powershell
   Get-FileHash .\RobRunSuite.exe -Algorithm SHA256
   ```
   You can also click **Verify Local SHA-256** inside **Settings &rarr; Updater**.
4. Launch **`RobRunSuite.exe`** and set **Rob Run** to **Borderless Windowed** or **Windowed** (`Alt+Enter`) so Windows layers the floating overlay smoothly above the game.

---

## Built-In Auto-Updater, Version Switcher &amp; Rollback (`v4.6.0`)

Every release points strictly to this verified GitHub Releases channel under **Settings &rarr; Updater**:

- **Switch Version / Downgrade:** Browse published versions directly inside the app, compare release notes, verify the release's **SHA-256** hash automatically over HTTPS (`HttpWebRequest`), and install older or newer tags with one click.
- **Pin Current Version:** Enable **Pin Current Version** (automatically enabled when downgrading) or click **Skip Update** on prompts so launch update checks never force-upgrade you back onto a version you opted out of.
- **Local Version Cache:** Verified releases are cached under `%AppData%\RobRunSuite\versions\` for instant offline switching, alongside quick buttons to open the **GitHub Repo**, **Releases Page**, or **Patch Notes** tab.

---

## Easy Anti-Cheat (EAC) &amp; Rob Run ToS Safety Architecture

RobRun Suite is built strictly as a standalone, read-only user-space utility:

- **Zero** process memory reading or writing (`OpenProcess` / `ReadProcessMemory`)
- **Zero** DLL injection, DirectX/OpenGL hooks, or overlay detours
- **Zero** low-level keyboard/mouse hooks (`SetWindowsHookEx`) or `GetAsyncKeyState` polling (uses standard OS `RegisterHotKey`)
- **Zero** automated input, macros, or packet inspection
- **Zero** modification of game files

Auto-lifecycle detection checks only the public Windows process list (the same list shown in Task Manager), and Smart Event log watching reads only plain-text log lines you explicitly choose.

---

## Windows Defender, Binary Integrity &amp; SmartScreen Transparency

- **Zero Heuristic Triggers (`v4.6.0+`):** Compiled straight from clean `.NET 4.x / C# 5` source on GitHub Actions using native `.NET` manifest artwork resources (`/resource:`), standard COM `IShellLinkW` shortcuts for optional Windows startup, `HttpWebRequest` with strict `SHA-256` verification, and an embedded `asInvoker` manifest — with **zero** `.cmd`/`.bat` scripts, **zero** `WScript.Shell`, **zero** `WebClient`, and **zero** giant Base64 blob strings inside the code.
- **SmartScreen on Unsigned Releases:** Because community builds do not carry a paid Authenticode certificate, Windows SmartScreen may still prompt *"Windows protected your PC — Unknown Publisher"* right after a brand-new release goes live until reputation builds (or if an executable is downloaded loose instead of extracted from the `.zip`). Always verify the `SHA-256` hash matches **`RobRunSuite.exe.sha256`** before clicking **More info &rarr; Run anyway**.
- **If Defender Ever Flags a Brand-New Unsigned Tag in the Future:** You can submit the official GitHub Release `.exe` directly to Microsoft Security Intelligence ([WDSI File Submission](https://www.microsoft.com/en-us/wdsi/filesubmission)) as a developer false-positive review so cloud definitions whitelist the build hash globally.

---

*Compiled reproducibly via GitHub Actions (`windows-latest` / `.NET 4.x csc.exe`) with automated SHA-256 release verification.*
