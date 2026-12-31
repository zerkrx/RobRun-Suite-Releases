<!-- managed-by:robrun-release-bot -->
<p align="center">
  <img src="./assets/robrun-banner.svg" alt="RobRun Suite — Frozen Desktop Shell &amp; Live GitHub Hub Showcase" width="100%" />
</p>

<h1 align="center">
  <img src="./assets/robrun-icon.svg" alt="RobRun Suite Icon" width="28" height="28" align="absmiddle" />
  RobRun Suite Releases
</h1>

<p align="center">
  <strong>Single-EXE Frozen Native Shell + Live GitHub Web-Bundle Updates, Always-On-Top Overlay HUD, Grow Room Builder &amp; Map Suite for Rob Run</strong><br/>
  Download <code>RobRunSuite.exe</code> once &bull; Whitelisted once &bull; Live UI/map/timer hot-updates via GitHub &bull; Zero memory hooks &bull; SHA-256 verified
</p>

---

## Live Application Showcase (`v5.0.1`)

### 1. Frozen Single-File Shell &amp; Desktop Hub Workspace
Clean 62px top header with **GitHub**, **Hide Overlay**, **Minimize (`—` hides Hub to System Tray)**, **Exit (`×` closes with confirmation)**, clickable version badge, and an integrated **7-Day Wipe Countdown** strip where **New Wipe** and **Wipe Time** work together seamlessly.

<p align="center">
  <img src="./assets/showcase-hub.svg" alt="RobRun Suite Desktop Hub &amp; Workstation Cards" width="100%" />
</p>

---

### 2. Floating Always-On-Top Overlay HUD, Quick Menu &amp; Offline Voice Control
Borderless non-activating native overlay (`WS_EX_NOACTIVATE`) that floats smoothly over **Rob Run** without stealing focus, paired with Compact/Full row modes, one-click timer actions, `Alt+F` / Steam `F12` Loot highlight banners, and offline `"Hey Rob"` `System.Speech` commands.

<p align="center">
  <img src="./assets/showcase-overlay.svg" alt="RobRun Suite Floating Overlay HUD &amp; Offline Voice" width="100%" />
</p>

---

### 3. Click-to-Swap `3x2` Grow Room Builder &amp; 6-Tab Settings
Click any slot directly in the multi-table **Grow Room Builder** to swap plant tiers (`Empty -> Uncommon -> Epic -> Legendary`), toggle per-table **Fan / Pump / UV Lamp** upgrades, and manage **General / Overlay / Hotkeys / Voice / Updater / Patch Notes** with 1-click Web-Bundle rollback.

<p align="center">
  <img src="./assets/showcase-growroom.svg" alt="RobRun Suite 3x2 Grow Room Builder &amp; 6-Tab Settings" width="100%" />
</p>

---

## How the Frozen Shell + Live GitHub Updates Architecture Works (`v5.0.1`)

Instead of recompiling and replacing `RobRunSuite.exe` on every game patch — which triggers fresh SmartScreen and Defender `!ml` flags on brand-new binaries — RobRun Suite separates native Windows capabilities from the Hub interface:

1. **Frozen Native Shell (`RobRunSuite.exe` — Download Once):**
   - Built once deterministically as a `.NET 4.8 (x64)` single-file WinForms host using **Microsoft Edge WebView2** (`https://app.robrun.local`).
   - Permanently handles the native **WS_EX_NOACTIVATE Overlay HUD**, Win32 **`RegisterHotKey`** binds, offline **`System.Speech`** voice commands + TTS alerts, **`Alt+F` / Steam `F12` Loot Highlight**, **System Tray**, and **ROB RUN Process/Log Watchers**.
   - Embedded Microsoft-signed `WebView2Loader.dll` is extracted automatically — no installer folder clutter needed.
2. **Live GitHub Web-Bundle (`RobRunSuite-Web.zip` — Updates Instantly):**
   - Every map update, timer math tweak, calculator upgrade, or patch note ships strictly as a SHA-256 verified **`RobRunSuite-Web.zip`** uploaded to GitHub Releases.
   - The frozen `RobRunSuite.exe` atomically extracts the new bundle into `%AppData%\RobRunSuite\web\` and reloads the Hub live — **without ever modifying or replacing `RobRunSuite.exe`**.

---

## Complete Feature Rundown

| Module | What It Gives You |
| :--- | :--- |
| **Frozen Desktop Shell &amp; Tray** | Single standalone `RobRunSuite.exe` featuring a 62px dark obsidian-emerald top bar, **GitHub** link, **Hide Overlay**, Tray hide (`—`), and clean confirmation exit (`×`). |
| **Unified 7-Day Wipe Strip** | Live **7-Day Wipe Countdown** bar (`New Wipe` resets timers, planners, collections, sentence &amp; shipments **and** restarts the 7-day wipe clock; `Wipe Time` tunes the next wipe schedule anytime). |
| **Smart Event Auto-Timers** | Timers **never** blindly restart at `00:00`. Ready timers hold highlighted until they detect your real harvest/collection event via read-only log lines, optional screen pixel region check, hotkey, or single click (`ACT` / `Restart`). |
| **Floating Always-On-Top HUD** | Borderless non-activating native overlay with Full &amp; Compact modes, custom row ordering, monitor corner snapping, mic indicator, and right-click quick menu. |
| **1-to-1 Multi-Table Grow Room Builder** | Build up to **6 Grow Tables** (`3x2` slots each) with instant **Click-to-Swap** plant tiers, brush painting, right-click clearing, per-table **Fan (-25%) / Water Pump (-25%) / UV Lamp (+20%)**, hourly profit &amp; blueprint break-even math. |
| **Chem Lab, Contraband, Cargo, Freezer &amp; Plot Defense** | Live station duration presets (`26:05` down to `20:00`), Meth/Chem Reactor hourly yield calculator, and **December 2026 Plot Defense Barbed Wire** (`Standard` &amp; `Electrified`). |
| **Collections Scanner &amp; 3-Way Party Sync** | Scan `Alt+F` / Steam `F12` screenshots directly into your checklist, track set bonuses, export/import wipe codes, and merge collections across up to **3 party members**. |
| **43-Location Looty Bay Map &amp; Raid Decoder** | Interactive harbor map with tier filters (`S / A / B / C`), lock codes, key requirements, and breach tool/budget raid decoder. |
| **173-Node Shipments Tree &amp; Sentence Calc** | Searchable progression unlock graph plus jail sentence &amp; bail calculator. |
| **6-Tab Settings &amp; Version Switcher** | Dedicated **General / Overlay / Hotkeys / Voice / Updater / Patch Notes** tabs locked to this GitHub channel, with **Pin Version** and instant offline/online **Web-Bundle Rollback**. |

---

## Quick Start (Windows 10 / 11)

1. Open **[Releases](../../releases/latest)** and download **`RobRunSuite.exe`** *(single file — runs cleanly from Desktop, Downloads, or any user folder)*.
   - *(Windows 10/11 already includes Microsoft Edge WebView2 Runtime; if missing on older setups, RobRun Suite prompts to install Microsoft's official WebView2 Runtime while keeping your overlay HUD & hotkeys working.)*
2. *(Optional)* Verify the SHA-256 checksum in PowerShell against **`RobRunSuite.exe.sha256`**:
   ```powershell
   Get-FileHash .\RobRunSuite.exe -Algorithm SHA256
   ```
   You can also check both your **Live Web Bundle** and **Frozen Shell** SHA-256 hashes anytime inside **Settings &rarr; Updater**.
3. Run **`RobRunSuite.exe`**. On first launch, it automatically downloads and verifies the latest **`RobRunSuite-Web.zip`** directly from this repository into `%AppData%\RobRunSuite\web\`.
4. Set **Rob Run** to **Borderless Windowed** or **Windowed** (`Alt+Enter`) so Windows layers the native floating overlay smoothly above the game.

---

## Built-In Web-Bundle Updater, Version Switcher &amp; Rollback (`v5.0.1`)

Every release points strictly to `zerkrx/RobRun-Suite-Releases` under **Settings &rarr; Updater**:

- **Zero-Binary Hot Updates:** Updating from `v5.0.1` to future `5.x` releases swaps only `%AppData%\RobRunSuite\web\`. Your **`RobRunSuite.exe` hash never changes**.
- **Switch Version / Downgrade:** Browse published versions directly inside **Settings &rarr; Updater**, verify SHA-256 automatically over HTTPS, and switch between older or newer Hub releases with one click and immediate live reload.
- **Pin Current Version:** Enable **Pin Current Version** (automatically enabled when downgrading) so background update checks never force-upgrade you off a preferred release.
- **Local Bundle Cache:** Verified **`RobRunSuite-Web-v*.zip`** bundles cache under `%AppData%\RobRunSuite\web-cache\` for instant offline switching.

---

## Windows Defender One-Time Whitelisting &amp; EAC Safety

- **Why One Frozen Binary Solves `!ml` False Positives:** Previously, every app update compiled a brand-new unsigned `.exe` with a brand-new hash, resetting Microsoft Defender cloud reputation and triggering false-positive ML alerts (`Trojan:Win32/Wacatac.B!ml`). With the **`v5.0.1` Frozen Shell**, **`RobRunSuite.exe`** is built **once** and submitted **once** for global whitelisting via [Microsoft Security Intelligence (WDSI File Submission)](https://www.microsoft.com/en-us/wdsi/filesubmission) — future Hub updates never change the `.exe`.
- **Strict Read-Only User-Space Design (EAC Safe):** **Zero** process memory reads (`OpenProcess` / `ReadProcessMemory`), **zero** DLL injection or DirectX/OpenGL hooks, **zero** `SetWindowsHookEx` / `GetAsyncKeyState` polling (standard OS `RegisterHotKey` only), and **zero** game file edits.

---

*Compiled deterministically via GitHub Actions (`.NET Framework 4.8 x64` + `Microsoft.Web.WebView2` + `ILRepack`) with automated SHA-256 verification.*
