# TMC Diagnostic Observer

A lightweight VS Code extension that **silently monitors** the [Test My Code (TMC)](https://www.mooc.fi/en/test-my-code) extension and surfaces diagnostics only when anomalies are detected.

## Features

- **Background monitoring** — watches TMC logs and lifecycle events without notifications in normal operation
- **Automatic diagnostics** — detects init failures, checksum mismatches, connection errors (`ECONNRESET`, `SocketError`, `other side closed`), and related patterns
- **Progress feedback** — announces steps while investigating (`Checking TMC logs…`, `Checking network connection…`)
- **Issue classification** — groups problems into ElectricEel / FakeEel / Glacial / CacheFallback categories
- **VS Code compatibility guidance** — compares your VS Code version against a configurable verified baseline
- **Incident history** — stores the last 50 diagnostic reports for trend review
- **Diagnostic cooldown** — prevents repeated panels from the same TMC failure spiraling
- **Cleanup commands** — clear old TMC disk logs, observer incident history, or in-memory session state via the Command Palette

## Quick start

### Install

**From source (development):**

```bash
cd tmc-diagnostic-observer
npm install
npm run compile
```

Press **F5** in VS Code/Cursor to launch an **Extension Development Host** with the observer loaded.

**As a VSIX package:**

```bash
npm install -g @vscode/vsce
vsce package
code --install-extension tmc-diagnostic-observer-0.1.0.vsix
```

### Requirements

Install these **before** using the observer:

- VS Code or Cursor `^1.85.0`
- [Git](https://git-scm.com/downloads) — VS Code’s built-in source control expects Git on your system. Without it you may see *“Git installation not found”* in the debug log (this comes from VS Code, not the observer, but installing Git avoids the warning and enables normal editor features).
- [Test My Code](https://marketplace.visualstudio.com/items?itemName=moocfi.test-my-code) (`moocfi.test-my-code`) installed in the **same** editor window as the observer

> **Tip:** When developing with **F5**, run TMC in the **same Extension Development Host window** where the observer is active. Each VS Code window has its own extension host and log files.

---

## How it works

### Normal mode (default)

- Runs in the background with **no notifications**
- Tracks TMC activation time, VS Code/TMC versions, and lifecycle events
- Maintains a rolling buffer of the last 100–200 TMC-related log lines
- Reads TMC output from VS Code log files (`TestMyCode.log` under `%APPDATA%\Code\logs\…`)

**Verify it is running:** open the Command Palette (`Ctrl+Shift+P`) and run **TMC Observer: Show Stability Summary**. A healthy system shows *“No incidents recorded — observer running silently.”*

On **first install**, the welcome walkthrough opens automatically with this README. You can reopen it anytime via **TMC Observer: Welcome / Readme** or by right-clicking the extension → **Welcome / Readme**. The Extensions detail view also shows this README when the extension is installed from the Marketplace.

### Diagnostic mode (triggered)

Activates when logs or behavior indicate problems such as:

- `Failed to initiate extension` / `Initializing the extension failed`
- `Something went wrong while initializing the extension`
- `Failed to initialize tmc-langs`
- `Fatal error during initialization`
- `Mismatch between CLI and checksum`
- `ENOTEMPTY` during CLI cleanup
- `ECONNRESET`, `SocketError`, or `other side closed` during download or init
- Repeated activation retries / crashes
- Language server startup failures
- Repeated timeout or handshake failures

When triggered, the observer:

1. Shows **TMC Diagnostic Observer** progress (notification + status bar)
2. Checks TMC logs and identifies the error
3. Samples network connectivity
4. Correlates versions, lifecycle events, and log context
5. Classifies the issue and opens a diagnostic panel with suggested actions
6. Enters a **cooldown period** (default 15 minutes) so the same failure does not re-trigger repeatedly

---

## Commands

Open the Command Palette (`Ctrl+Shift+P`) and search for **TMC Observer**.

### View and diagnose

| Command | What it does |
|---|---|
| **Welcome / Readme** | Opens this README in the editor preview |
| **Show Stability Summary** | Recent incident trends and whether the observer has fired recently |
| **Show Incident History** | Stored diagnostic reports (last 50) |
| **Run Diagnostics Now (Debug)** | Injects a test log line to exercise the diagnostic flow (bypasses cooldown) |

### Cleanup and maintenance

| Command | What it clears |
|---|---|
| **Clear Old TMC Log Sessions** | Old **TMC** `TestMyCode.log` session folders on disk (`%APPDATA%\Code\logs\…`); keeps the current session |
| **Clear Incident History** | Observer's **stored incident history** (extension global state) |
| **Reset Observer Session** | In-memory log buffer, lifecycle tracking, diagnostic cooldown, trigger latch, and log deduplication |

All cleanup commands ask for confirmation before deleting anything.

### What each cleanup command does *not* touch

| Command | Not cleared |
|---|---|
| **Clear Old TMC Log Sessions** | Current log session; observer incident history; TMC `globalStorage\cli` folder |
| **Clear Incident History** | In-memory session state; disk logs |
| **Reset Observer Session** | Stored incident history; disk logs |

Use **Clear Incident History** + **Reset Observer Session** together for a full observer data reset (except disk logs). Use **Clear Old TMC Log Sessions** separately to prune piled-up TMC output on disk.

---

## Error taxonomy

| Classification | Meaning |
|---|---|
| ⚡ **ElectricEelError** | Genuine network instability — connection resets, probe failures, interruptions during operation |
| 🧬 **FakeEelError** | Looks like a network problem but is often a **VS Code / TMC compatibility** or local init issue (checksum, `tmc-langs`, CLI folder). May suggest trying a verified VS Code version. |
| 🧊 **GlacialWarning** | Gradual degradation — slower startups, increasing retries over time |
| 📦 **CacheFallbackActive** | TMC appears to be running in cached/safe mode; sync may be degraded |

---

## Configuration

Open **Settings** (`Ctrl+,`) and search for **TMC Diagnostic Observer**, or edit `settings.json`:

| Setting | Default | Description |
|---|---|---|
| `tmcDiagnosticObserver.tmcExtensionId` | `moocfi.test-my-code` | TMC extension to observe |
| `tmcDiagnosticObserver.logBufferSize` | `150` | Rolling log buffer size (100–200) |
| `tmcDiagnosticObserver.networkTestUrl` | Google 204 endpoint | URL used for lightweight network checks |
| `tmcDiagnosticObserver.networkSampleCount` | `3` | HTTP samples per diagnostic run |
| `tmcDiagnosticObserver.maxKnownGoodVscodeVersion` | `1.111.0` | Highest VS Code version **verified working** with the current TMC release |
| `tmcDiagnosticObserver.diagnosticCooldownMinutes` | `15` | Minutes before another diagnostic can run after one completes |

### VS Code compatibility baseline

When TMC init fails on a **newer** VS Code than the baseline, the observer may classify the issue as **FakeEelError** and suggest downgrading to the baseline version.

- **Maintainers:** bump `maxKnownGoodVscodeVersion` when TMC ships a fix for a newer VS Code (e.g. `1.124.2`).
- Full workflow: [MAX-KNOWN-GOOD-VSCODE-VERSION.md](./MAX-KNOWN-GOOD-VSCODE-VERSION.md)

Example `settings.json`:

```json
{
  "tmcDiagnosticObserver.maxKnownGoodVscodeVersion": "1.124.2",
  "tmcDiagnosticObserver.diagnosticCooldownMinutes": 15
}
```

---

## Data storage reference

| Data | Location | Cleared by |
|---|---|---|
| TMC output logs | `%APPDATA%\Code\logs\<session>\window*\exthost\output_logging_*\1-TestMyCode.log` | **Clear Old TMC Log Sessions** |
| Observer incident history | Extension `globalState` | **Clear Incident History** |
| In-memory log buffer & cooldown | Observer runtime (RAM) | **Reset Observer Session** |
| TMC CLI binaries/cache | `%APPDATA%\Code\User\globalStorage\moocfi.test-my-code\cli` | Manual delete (not an observer command) |

To open the VS Code logs folder manually: `Win+R` → `%APPDATA%\Code\logs`

---

## Troubleshooting

| Symptom | What to check |
|---|---|
| Observer never fires | TMC and observer must be in the **same VS Code window**; confirm TMC is installed; run **Show Stability Summary** |
| Progress shows but panel is slow | Network sampling runs before the final panel; progress notifications should appear immediately |
| Panel keeps repeating | Increase `diagnosticCooldownMinutes`; run **Reset Observer Session**; same log lines may have re-triggered before cooldown existed |
| Wrong diagnosis (network vs compatibility) | Update `maxKnownGoodVscodeVersion`; see [MAX-KNOWN-GOOD-VSCODE-VERSION.md](./MAX-KNOWN-GOOD-VSCODE-VERSION.md) |
| TMC checksum / `ENOTEMPTY` | Delete `%APPDATA%\Code\User\globalStorage\moocfi.test-my-code\cli` and reload VS Code (in addition to any observer guidance) |
| Want a clean slate | **Clear Incident History** + **Reset Observer Session**; optionally **Clear Old TMC Log Sessions** for disk logs |

---

## Development

```bash
npm run compile   # build once
npm run watch     # rebuild on save
```

Press **F5** to launch the Extension Development Host.

## Architecture

```
src/
  extension.ts            — activation, orchestration, commands
  stateTracker.ts         — silent state + rolling log buffer
  logWatcher.ts           — TMC logs + lifecycle hooks
  logCleanup.ts           — old TMC session log cleanup on disk
  diagnosticTrigger.ts    — anomaly detection rules
  diagnosticChecks.ts     — network, version, correlation
  classificationEngine.ts — ElectricEel / FakeEel / etc.
  versionUtils.ts         — semver helpers for compatibility checks
  incidentStore.ts        — persistent incident history
  ui/
    diagnosticPanel.ts    — webview + notifications
    diagnosticProgress.ts — step announcements during diagnostics
    welcome.ts            — install walkthrough + README preview
```

Ensure `README.md` is packaged in the VSIX (it is not listed in `.vscodeignore`).

## Related docs

- [MAX-KNOWN-GOOD-VSCODE-VERSION.md](./MAX-KNOWN-GOOD-VSCODE-VERSION.md) — maintaining the VS Code compatibility baseline
- [TMC GitHub issues](https://github.com/rage/tmc-vscode) — upstream bug reports and version compatibility discussions
